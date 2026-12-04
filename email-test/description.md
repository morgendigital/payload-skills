# E-Mail-Test — Versand prüfen und Ausfälle mitbekommen

Gehört zu **jedem** Projekt mit Formularmails, direkt neben
[form-submissions-email](../form-submissions-email/description.md). Dort steht, wie der
Versand aufgebaut wird — hier steht, wie man **vor dem Go-Live prüft, dass er funktioniert**,
und wie man **danach mitbekommt, dass er aufgehört hat**.

Der zweite Teil ist der wichtigere. Ein Mailfehler ist in einem sauber gebauten Projekt still:
Die Einsendung liegt in der Collection, das Formular meldet dem Besucher „danke", und im
Container-Log steht eine Zeile, die niemand liest. Der Kunde merkt es, wenn sich Wochen später
ein Bewerber beschwert.

Zwei Regeln:

1. **Der Versand wird vor dem Go-Live einmal echt getestet** — Verify *und* Versand, mit
   Anhang, an eine `@northlight.at`-Adresse.
2. **Ein Versandfehler alarmiert die Agentur über einen zweiten Anbieter.** Wenn der
   Kunden-SMTP ausfällt, kann die Warnung nicht über denselben Kanal laufen. Deshalb geht sie
   über **Resend** an **janik.halder@northlight.at**, unabhängig davon, welcher Provider im Projekt
   konfiguriert ist.

Reihenfolge: **Todo 1** Testskript → **Todo 2** Port/TLS richtig setzen → **Todo 3**
Laufzeit-Alarm über Resend → **Todo 4** Abnahme.

---

## Todo 1: Testskript — Verify und Versand getrennt

**Datei:** `src/scripts/testSmtp.ts`, Script in der `package.json`

`transporter.verify()` baut die Verbindung auf, handelt TLS aus und meldet sich an — mehr
nicht. Das ist der schnelle Durchlauf für Konfigurationsfragen und kostet den Kunden keine
Testmail. Der Versand ist der zweite Schritt und erst der beweist Zustellung.

```ts
import 'dotenv/config'
import { createSmtpTransporter } from '../lib/smtpTransporter'

async function main() {
  const transporter = createSmtpTransporter()

  try {
    await transporter.verify()
    console.log('SMTP verify: OK')
  } catch (error) {
    console.error('SMTP verify failed:', error instanceof Error ? error.message : error)
    process.exitCode = 1
    return
  }

  const to = process.argv.find((a) => a.startsWith('--send='))?.slice('--send='.length)
    ?? process.env.SMTP_TEST_TO
  if (!to) {
    console.log('Kein Empfänger: SMTP_TEST_TO setzen oder --send=… übergeben.')
    return
  }

  const info = await transporter.sendMail({
    from: process.env.MAIL_FROM_EMAIL!,
    to,
    subject: 'SMTP-Test',
    text: 'Wenn das ankommt, funktioniert der ausgehende Versand.',
  })
  console.log('Test mail sent. messageId:', info.messageId)
}

main()
```

```json
"test:smtp": "cross-env NODE_OPTIONS=--no-deprecation tsx src/scripts/testSmtp.ts"
```

```bash
pnpm test:smtp                              # nur Verbindung + Login
pnpm test:smtp --send=office@northlight.at  # echter Versand
```

Zugangsdaten kommen aus der `.env`. Für einen Durchlauf mit anderen Daten (z. B. der alte
Provider zum Gegentest) nicht die `.env` umbauen, sondern eine zweite Datei anlegen und
`dotenv` darauf zeigen lassen — `dotenv` überschreibt nichts, was schon in `process.env` steht:

```bash
DOTENV_CONFIG_PATH=./smtp-alt.env pnpm test:smtp --send=office@northlight.at
```

**Empfänger ist immer eine `@northlight.at`-Adresse**, nie der Kunde — Begründung in
[form-submissions-email](../form-submissions-email/description.md#testmails-gehen-an-northlightat--nicht-an-den-kunden):
Testbewerbungen im Kundenpostfach erzeugen Rückfragen, und eine Mail innerhalb derselben
Domäne wird intern zugestellt, ohne dass SPF/DKIM/DMARC je bewertet werden.

---

## Todo 2: Port und TLS — die Fehlermeldung sagt, welcher von beiden falsch ist

Die häufigste Ursache für „die Mails gehen nicht" ist kein Passwort, sondern eine
widersprüchliche Port/TLS-Kombination:

| Port | Verfahren | `secure` |
| ---- | --------- | -------- |
| 465 | implizites TLS — die Verbindung ist ab Byte 1 verschlüsselt | `true` |
| 587 | Klartext, dann STARTTLS-Upgrade | `false` (+ `requireTLS: true`) |
| 25 | wie 587, providerseitig oft gesperrt | `false` |

`SMTP_SECURE` sollte deshalb nicht frei neben `SMTP_PORT` stehen — der Port entscheidet, die
Env-Variable ist nur Fallback für exotische Ports:

```ts
const port = Number(process.env.SMTP_PORT ?? 587)
const secureEnv = process.env.SMTP_SECURE
const secure = port === 465 ? true : port === 587 || port === 25 ? false : secureEnv === 'true'

if (secureEnv !== undefined && (secureEnv === 'true') !== secure) {
  console.warn(`SMTP_SECURE=${secureEnv} passt nicht zu SMTP_PORT=${port}; verwende secure=${secure}.`)
}

return nodemailer.createTransport({
  host, port, secure,
  requireTLS: !secure, // auf 587 kein stiller Klartextversand
  auth: user && pass ? { user, pass } : undefined,
})
```

Ohne diese Ableitung wandert der Fehler in die Env — und dort in Dokploy, wo ihn beim nächsten
Providerwechsel niemand sieht.

### Fehlermeldungen zuordnen

| Meldung | Ursache | Fix |
| ------- | ------- | --- |
| `wrong version number` (`tls_validate_record_header`) | TLS-Handshake auf einem Klartext-Port, also `secure: true` auf 587/25 | Port entscheiden lassen (oben) |
| Timeout / kein Verbindungsaufbau auf 465 | Der Anbieter hört dort nicht — **Exchange Online kann kein 465** | Port 587 |
| `535 5.7.139 Authentication unsuccessful` | Microsoft 365: SMTP AUTH ist für das Postfach nicht freigeschaltet, Security Defaults blocken Legacy-Auth, MFA ohne App-Passwort, oder Shared Mailbox ohne Lizenz | siehe unten |
| `5.7.60 SendAsDenied` | `from` ist nicht das angemeldete Postfach und hat keine SendAs-Berechtigung | `from` = Login-Adresse, Bewerberadresse in `replyTo` |
| `550 5.7.1` / Spam-Ordner | SPF/DKIM der Absenderdomain passen nicht zum Versandweg | DNS-Records ergänzen |

Ein Ausweichport hilft nur bei der ersten und zweiten Zeile. Alles ab `535` passiert **nach**
dem TLS-Handshake — das ist eine Frage der Zugangsdaten, kein Transportproblem.

### Microsoft 365 / Exchange Online

Nur Port **587 mit STARTTLS**, 465 existiert dort nicht. SMTP AUTH ist bei allen Tenants, die
nach Anfang 2020 angelegt wurden, standardmäßig aus:

```powershell
Set-TransportConfig -SmtpClientAuthenticationDisabled $false
Set-CASMailbox -Identity postfach@kunde.tld -SmtpClientAuthenticationDisabled $false
```

**Zeitlich befristet:** Microsoft schaltet Basic Auth für SMTP AUTH zum Ende 2026 ab; neue
Tenants können es ab Januar 2027 nicht mehr aktivieren, ein endgültiges Abschaltdatum wird
2027 angekündigt. Ein Projekt, das heute auf M365-SMTP mit Benutzer/Passwort gesetzt wird,
braucht danach OAuth (XOAUTH2) oder einen anderen Versandweg — beim Kickoff ansprechen.

---

## Todo 3: Laufzeit-Alarm über Resend und Telegram — der eigentliche Punkt

**Datei:** `src/lib/email/failureAlert.ts`

Ein Testlauf beweist den Zustand von heute. Kunden ändern Passwörter, Microsoft dreht Basic
Auth ab, ein Postfach läuft voll. Deshalb meldet die App jeden fehlgeschlagenen Versand
selbst — über **Resend**, weil der reguläre Weg in genau diesem Moment kaputt ist.

**Gedrosselt**, sonst erzeugt ein defekter SMTP-Server pro Formulareinsendung eine Alarmmail:
eine Mail pro Fehlerursache und 6 Stunden. Der Zähler ist prozesslokal — nach Redeploy oder
bei mehreren Instanzen kann eine Ursache erneut alarmieren. Das ist die richtige Richtung:
lieber ein Alarm zu viel als ein verpasster.

Die Alarmmail nutzt **dasselbe React-Email-Setup wie die Formularmails** (`src/emails/…`) —
ein eigenes Template `MailFailureAlert.tsx`, aus dem `render()` HTML und Plaintext erzeugt.
Kein zweiter Mailstack für den Alarm, und die Mail ist im Postfach lesbar statt eine
Log-Zeile im Body.

```tsx
const ALERT_RECIPIENT = 'janik.halder@northlight.at'
const THROTTLE_WINDOW_MS = 6 * 60 * 60 * 1000
const lastAlertByCause = new Map<string, number>()

/** Volatile Anteile raus, damit derselbe Defekt denselben Key ergibt. */
function causeKey(message: string): string {
  return message
    .replace(/\[[^\]]*\]/g, '')                       // Server-IDs in Klammern
    .replace(/\d{4}-\d{2}-\d{2}T[\d:.]+Z?/g, '')      // Zeitstempel
    .replace(/\b[0-9A-F]{8,}\b/gi, '')                // Message-/Trace-IDs
    .replace(/\s+/g, ' ').trim().slice(0, 200)
}

export async function reportEmailFailure({ context, recipient, message }: {
  context: string; recipient: string; message: string
}): Promise<void> {
  const apiKey = process.env.ALERT_RESEND_API_KEY   // eigener Agentur-Account, siehe unten
  const from = process.env.ALERT_RESEND_FROM_EMAIL
  if (!apiKey || !from) return                        // still überspringen, nur loggen

  const key = causeKey(message)
  const last = lastAlertByCause.get(key)
  if (last !== undefined && Date.now() - last < THROTTLE_WINDOW_MS) return
  lastAlertByCause.set(key, Date.now())

  const template = (
    <MailFailureAlert
      site={site} context={context} recipient={recipient} message={message}
      smtpHost={process.env.SMTP_HOST ?? 'nicht gesetzt'}
      smtpPort={process.env.SMTP_PORT ?? '587 (Default)'}
      smtpSecure={process.env.SMTP_SECURE ?? 'nicht gesetzt'}
      throttleHours={THROTTLE_HOURS}
    />
  )
  const [html, text] = await Promise.all([render(template), render(template, { plainText: true })])

  await fetch('https://api.resend.com/emails', {
    method: 'POST',
    headers: { Authorization: `Bearer ${apiKey}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ from, to: ALERT_RECIPIENT, subject: `Mailversand gestört: ${site}`, html, text }),
  })
}
```

**Die SMTP-Konfiguration gehört in die Mail.** Host, Port und `SMTP_SECURE` im Body sparen den
Weg ins Dokploy-Log — die häufigste Ursache steht damit schon in der Warnung.

Aufgerufen wird das an **einer** Stelle — dort, wo der Versand ohnehin sein `catch` hat, nicht
in jeder Route:

```ts
} catch (error) {
  const message = error instanceof Error ? error.message : 'Unexpected email error'
  await reportEmailFailure({ context: subject, recipient: to, message })
  return { data: null, error: { message } }
}
```

Kein `await` zu vergessen: In einer Serverless-Umgebung endet die Funktion sonst, bevor der
Request draußen ist.

> Der Alarm gilt nicht nur für Mail: **[error-alerts](../error-alerts/description.md)** verallgemeinert
> ihn auf ALTCHA, Formulare, Newsletter und unbehandelte Serverfehler (eine Funktion `reportFailure`).

### Zweiter Kanal: Telegram-Bot (unabhängig von Resend)

Die Alarmmail über Resend hat eine Schwachstelle: Fällt Resend selbst aus oder lehnt es ab (der
slow-living-Befund: `403`, Absenderdomain nicht verifiziert), kommt auch der Alarm nicht an. Und ohne
`ALERT_RESEND_*` wird er still übersprungen — in slow-living fehlten die Variablen in `prod`, die
10 Fehler blieben deshalb vier Wochen unbemerkt. Darum geht der Alarm **zusätzlich über einen
Telegram-Bot** der Agentur (ein Bot für alle Projekte, ein Chat bzw. eine Gruppe der Agentur,
nie ein Kunden-Chat). Ein konfigurierter Kanal genügt; beide laufen parallel, die Drosselung gilt
gemeinsam.

```ts
const telegramToken = process.env.TELEGRAM_BOT_TOKEN
const telegramChat = process.env.TELEGRAM_CHAT_ID

const sendTelegram = async (text: string): Promise<boolean> => {
  try {
    const response = await fetch(`https://api.telegram.org/bot${telegramToken}/sendMessage`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      // Reiner Text, kein parse_mode: Fehlermeldungen enthalten Zeichen, die Markdown/HTML verschlucken
      body: JSON.stringify({ chat_id: telegramChat, text, disable_web_page_preview: true }),
    })
    if (!response.ok) console.error(`[Mail-Alarm] Telegram antwortete ${response.status}`)
    return response.ok
  } catch {
    // Der Fehler enthält die URL und damit den Bot-Token — nie den Error loggen
    console.error('[Mail-Alarm] Telegram nicht erreichbar')
    return false
  }
}

// parallel zur Resend-Mail; bei „kein Kanal hat geklappt" die Drossel-Sperre wieder lösen
const results = await Promise.all([mailAlert ? sendMail() : false, telegramAlert ? sendTelegram(text) : false])
if (!results.some(Boolean)) lastAlertByCause.delete(key)
```

Die Telegram-Nachricht ist kurz: Website, Mail-Betreff, Empfänger, Fehler und der Link auf
„Mail-Fehler" im Admin. Eingerichtet wird einmal pro Agentur:

1. Bei `@BotFather` `/newbot`, Token notieren.
2. Dem Bot (privat: `/start`; Gruppe: Bot einladen und eine Nachricht schreiben) einmal schreiben,
   dann die Chat-ID auslesen: `curl https://api.telegram.org/bot<TOKEN>/getUpdates` → `chat.id`
   (Gruppen haben eine negative ID).
3. `TELEGRAM_BOT_TOKEN` und `TELEGRAM_CHAT_ID` in Infisical `prod` jedes Projekts setzen, nie in
   `.env.example` mit Wert. Der Token ist ein Secret.

### Voraussetzungen

| Variable | Zweck |
| -------- | ----- |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | **Agentur-Bot.** Zweiter, von Resend unabhängiger Alarmkanal. Fehlen beide *und* `ALERT_RESEND_*`, wird der Alarm übersprungen — das ist ein Go-Live-Blocker, kein Normalzustand. |
| `ALERT_RESEND_API_KEY` | **Agentur-Account.** Fehlt er, wird der Alarm still übersprungen und nur geloggt — das gehört auf die Go-Live-Checkliste. |
| `ALERT_RESEND_FROM_EMAIL` | Absender auf einer **im Agentur-Account verifizierten** Domain. Eine unverifizierte Domain lässt den Alarm still scheitern. |

**Nicht `RESEND_API_KEY` wiederverwenden.** In Projekten, die Resend als regulären Mailadapter
fahren (siehe [form-submissions-email Todo 1](../form-submissions-email/description.md)), gehört
dieser Account dem Kunden — der Alarm ginge dann über sein Kontingent und seine Absenderdomain,
und beim Wechsel auf Kunden-SMTP verschwindet der Key womöglich ganz. Deshalb eigene Variablen
und **kein Fallback** auf die generischen.

Der Alarm ergänzt `mailStatus` / `mailError` auf der Einsendung (siehe
[form-submissions-email Todo 3](../form-submissions-email/description.md)) — dort steht, *welche*
Einsendung betroffen ist, die Alarmmail sagt, *dass* gerade etwas kaputt ist.

---

## Todo 4: Abnahme

Beides gehört einmal durchgespielt, sonst ist der Alarm ein ungetesteter Pfad, der genau dann
nicht funktioniert, wenn er gebraucht wird.

**Versand:** `pnpm test:smtp --send=office@northlight.at`, dann im Rohtext der Mail
`Authentication-Results` prüfen — `spf=pass` und `dkim=pass` müssen dort stehen. Danach das
echte Formular auf der Live-Seite einmal absenden, mit Anhang.

**Alarm:** Erst die Vorschau (`pnpm test:email-alert` rendert das Template, ohne zu senden),
dann der echte Pfad — `pnpm test:email-alert --send` (zeigt die konfigurierten Kanäle und löst Mail
**und** Telegram aus; Telegram-Nachricht muss ankommen) oder `SMTP_PASS` temporär verfälschen und
das Formular absenden. Die Alarmmail muss bei `janik.halder@northlight.at` liegen.

Die Drosselung gehört mitgetestet, und zwar **im selben Prozess**: Der Zähler ist prozesslokal,
zwei Skriptaufrufe sind zwei Prozesse und erzeugen zwei Mails, ohne etwas zu beweisen. Deshalb
gibt `reportEmailFailure` ein Ergebnis zurück (`sent` / `throttled` / `skipped` / `failed`) und
das Testskript ruft zweimal auf — beim zweiten Mal mit veränderter Server-ID in der Meldung,
damit auch die Normalisierung des Ursachen-Keys geprüft ist. Erwartet: `sent`, dann `throttled`.
Der Versandpfad selbst wertet den Rückgabewert nicht aus; ein fehlgeschlagener Alarm darf nichts
weiter auslösen. Direkt danach ein zweites Mal absenden → **keine** zweite Mail
(Drosselung greift). Anschließend Passwort zurücksetzen und den Versand erneut prüfen.

---

## Befunde aus frechinger (September 2026)

- **`payload run` verwirft Argumente, die nicht hinter `--` stehen.**
  `pnpm test:email --alarm` kam im Skript nicht an. Das `--` gehoert ins Script
  selbst: `"test:email": "payload run scripts/test-email.ts --"`.
- **Variablennamen:** Der Katalog in [env-infisical](../env-infisical/) fuehrte
  `ALERT_RESEND_FROM` und `ALERT_RESEND_TO`, der Code hier liest
  `ALERT_RESEND_FROM_EMAIL`, der Empfaenger steht fest im Code. Katalog angeglichen.
- **Ohne React Email im Projekt** ist der Alarm ein HTML-/Text-String — kein
  zweiter Mailstack nur dafuer.
- **Drossel mit gestubbtem `fetch` testen**, solange der Agentur-Key fehlt:
  gleiche Ursache mit anderer Server-ID → `throttled`, andere Ursache → `sent`,
  Resend lehnt ab → `failed` und der naechste Versuch darf wieder.
- **Ein fehlgeschlagener Alarm zaehlt nicht als gesendet** — den Zeitstempel
  wieder loeschen, sonst schweigt die Drossel 6 Stunden, ohne dass je eine Mail
  rausging.

## Befunde aus slow-living (Dezember 2026)

- **Resend lehnt Absender fremder Domains mit `403` ab, und das Formular merkt nichts.**
  `This API key is not authorized to send emails from <domain>` — der Key darf nur von
  Domains senden, die im selben Resend-Konto verifiziert sind. Im Projekt stand im CMS-Formular
  (`emails[].emailFrom`) fest `noreply@kundendomain.com`; die Kundendomain war nie verifiziert.
  Ergebnis: **jede Formularmail seit dem Launch schlug fehl** (10 Einsendungen in vier Wochen),
  die Einsendungen lagen sauber in der Collection, der Besucher sah „danke". Aufgefallen ist es
  nur, weil jemand in „Mail-Fehler" nachgesehen hat.
- **Der Absender im Formular schlägt `EMAIL_FROM_ADDRESS`.** Der Form Builder nimmt `emailFrom`
  aus dem CMS-Eintrag, die Env-Variable ist nur der Fallback. Wer die Env korrigiert und das
  Formular nicht, ändert nichts. Beides prüfen.
- **Regel: Solange unser Resend-Key (Agentur-Account) im Projekt hinterlegt ist, kommt jede Mail
  von einer `@northlight.at`-Adresse** (verifizierte Domain im selben Resend-Konto) — in
  `EMAIL_FROM_ADDRESS` *und* in `emailFrom` jedes Formulars. Eine Kundendomain als Absender ist
  erst erlaubt, wenn sie im Resend-Konto des Keys verifiziert ist (SPF/DKIM), sonst 403.
  Der Kundenname gehört in `EMAIL_FROM_NAME`, die Kundenadresse in `replyTo`/den Empfänger.
- **Resend-Keys vom Typ „Sending access" können `GET /domains` nicht lesen** (`401
  restricted_api_key`). Ob eine Domain verifiziert ist, lässt sich also nicht mit dem
  Projekt-Key prüfen — nur durch einen echten Versand (siehe Prüfung unten).
- **Tippfehler in der Env bleiben unbemerkt**, wenn sie vom Formular überstimmt werden
  (`slowlivinghome@` statt `slowlivinghomes@`). Erst der Versandtest mit dem *Formular* deckt es auf.
- **Nachversand ausgefallener Mails:** `mail-failures` hat keinen Mailinhalt, nur Empfänger und
  Betreff. Zum erneuten Senden die Einsendung (`form-submissions`) über Zeitstempel dem Fehler
  zuordnen, Betreff/Tabelle aus Formular und `submissionData` neu bauen, per `payload.sendEmail`
  senden und den Fehler auf „Erledigt" setzen. Wurde die Einsendung inzwischen gelöscht, ist
  die Mail nicht rekonstruierbar — Einsendungen nie löschen, solange ein offener Mail-Fehler
  dazu existiert.

### Backup-Absender: ein CMS-Eintrag darf keine Mails stilllegen

Der Absender im Formular ist redaktionell änderbar — also kann ihn jemand beim Kunden überschreiben.
Deshalb liegt **immer** eine eigene, verifizierte Adresse als Backup im Code
(`FALLBACK_FROM_ADDRESS`, Env `EMAIL_FALLBACK_FROM`, Standard eine `@northlight.at`-Adresse) und der
Adapter weicht automatisch darauf aus — Wrapper `withSenderFallback` zwischen Adapter und
`withFailureLog` (Referenz: `src/email/withSenderFallback.ts`, `senderDomains.ts` in slow-living):

1. **Vorab:** Absenderdomain nicht in `resendSenderDomains()` (northlight.at + `EMAIL_VERIFIED_DOMAINS`)
   → Mail geht sofort vom Backup-Absender raus, Warnung im Log.
2. **Nachträglich:** Resend antwortet `403 … not authorized to send emails from` (Domain eingetragen,
   aber nicht wirklich verifiziert) → genau ein zweiter Versuch vom Backup-Absender.
3. Mit Kunden-SMTP (`SMTP_HOST`) greift nichts davon, dort gilt der Kundenserver.

Die Antwortadresse (`replyTo`) bleibt unberührt. `checkForm` meldet einen abweichenden Absender nur
als **Warnung**, weil die Mail ja trotzdem rausgeht — in `pnpm check:forms` bleibt sie sichtbar.
Der Wrapper steht *innerhalb* von `withFailureLog`: ein abgefangener 403 landet nicht als Fehler in
„Mail-Fehler", sondern nur im Log — deshalb die Warnung im Log und im Check nicht überlesen.

### Prüfung: der Absender gehört zum Abnahmetest

Vor Go-Live und nach jeder Änderung an Key, Env oder Formular:

```bash
# 1. Absender prüfen: jedes Formular, jede Mail-Zeile
#    (pnpm check:forms meldet Absender, die nicht auf @northlight.at enden, solange RESEND_API_KEY gesetzt ist)
pnpm check:forms
# 2. Echter Versand über den Weg, den Besucher nehmen — eine Testmail pro Formular an northlight.at
pnpm check:forms --send
# 3. Danach „Mail-Fehler" im Admin: muss leer sein
```

`checkForm` soll bei gesetztem `RESEND_API_KEY` und fehlendem `SMTP_HOST` warnen, wenn `emailFrom` eines Formulars nicht auf `@northlight.at` endet (und der Fallback
`EMAIL_FROM_ADDRESS` ebenfalls nicht). Kundendomains, die im Resend-Konto verifiziert sind, trägt man kommagetrennt in
`EMAIL_VERIFIED_DOMAINS` ein (Referenz: `src/forms/checkForm.ts` in slow-living).
Mit Kunden-SMTP (`SMTP_HOST`) entfällt die Regel — dort
gilt die Domain des Kundenpostfachs. `--send` darf nur als bestanden gelten, wenn
`mail-failures` danach keinen neuen Eintrag hat; ein erfolgreicher Skriptdurchlauf allein
beweist nichts, weil der Form Builder Versandfehler selbst abfängt.

## Checkliste

- [ ] `test:smtp`-Script vorhanden, Verify und Versand getrennt aufrufbar.
- [ ] `secure` wird aus dem Port abgeleitet, `requireTLS` auf 587 gesetzt; widersprüchliche
      Env erzeugt eine Warnung statt eines TLS-Fehlers.
- [ ] Bei M365: SMTP AUTH für Tenant und Postfach freigeschaltet, Ablauf von Basic Auth
      (Ende 2026) im Projektprotokoll vermerkt.
- [ ] Testmail an `@northlight.at` verschickt, `spf=pass` / `dkim=pass` im Header geprüft.
- [ ] Live-Formular einmal echt abgesendet, inklusive Anhang.
- [ ] `reportEmailFailure` im `catch` des Versands, mit `await`.
- [ ] Alarmtemplate als React Email neben den Formularmails, HTML **und** Plaintext gerendert.
- [ ] `RESEND_API_KEY` und `RESEND_FROM_EMAIL` in Dokploy gesetzt, Absenderdomain in Resend
      verifiziert.
- [ ] Alarm provoziert, Mail kam an; zweiter Aufruf im selben Prozess lieferte `throttled`.
- [ ] Telegram-Kanal gesetzt (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` in Infisical `prod`) und mit
      `pnpm test:email-alert --send` geprüft; mindestens ein Alarmkanal ist in `prod` konfiguriert
      (ohne Kanal fällt ein Versandfehler wochenlang nicht auf — Befund slow-living, Dezember 2026).
- [ ] Nach jedem Providerwechsel: Verify, Testversand und Alarm erneut durchlaufen — und
      geprüft, dass kein Gate auf `SMTP_HOST` den neuen Weg aussperrt (siehe
      [form-submissions-email](../form-submissions-email/description.md#falle-nie-auf-smtp_host-gaten)).
- [ ] Backup-Absender im Adapter (`withSenderFallback`): ein nicht freigegebener Absender im CMS
      lässt die Mail vom `@northlight.at`-Backup raus, statt sie stillzulegen.
- [ ] Solange der Agentur-Resend-Key im Projekt steckt: `EMAIL_FROM_ADDRESS` **und** `emailFrom`
      jedes Formulars sind `@northlight.at`-Adressen; `pnpm check:forms --send` lief durch und
      „Mail-Fehler" ist leer (Befund slow-living, Dezember 2026).
