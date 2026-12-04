# Fehler-Alarm — jede Art von Fehler meldet sich, nicht nur Mail

Gehört zu **jedem** Projekt. Baut auf [email-test Todo 3](../email-test/description.md) auf und
verallgemeinert es: Dort steht der Alarm für den Mailversand, hier der **eine** Alarm für alle Quellen
— Resend/SMTP, ALTCHA, Formulare, Newsletter, unbehandelte Serverfehler.

Der Ausfallmodus aller dieser Dinge ist derselbe: **Stille.** Die Einsendung liegt in der Collection,
der Besucher sieht „danke" oder eine Formularmeldung, und im Container-Log steht eine Zeile, die
niemand liest. Befund slow-living (Dezember 2026): vier Wochen lang schlug jede Formularmail mit
`403` fehl, und der Alarm blieb stumm, weil `ALERT_RESEND_*` in `prod` fehlten.

Regeln:

1. **Eine Stelle meldet.** `reportFailure({ source, message, rows })` — jede Quelle ruft sie aus ihrem
   `catch`, keine eigene Alarmlogik pro Feature.
2. **Zwei Kanäle, beide unabhängig vom normalen Versandweg:** Telegram-Bot der Agentur (läuft auch,
   wenn Resend ausfällt) **und** Mail über den Agentur-Resend-Account (`ALERT_RESEND_*`, nie der
   Kunden-Key). Ein konfigurierter Kanal genügt. **Ohne Kanal ist das ein Go-Live-Blocker**, kein
   Normalzustand.
   Empfänger der Warnmail ist `janik.halder@northlight.at`, nicht `office@` (Vorgabe 04.12.2026).
3. **Gedrosselt je Quelle + Ursache** (6 h), beide Kanäle gemeinsam. Scheitern beide Kanäle, wird die
   Sperre wieder gelöst, sonst schweigt die Drossel, ohne dass je etwas rausging.
4. **Technische Defekte melden, keine Abwehr.** Alarm bei: fehlendem Key, Exception, Antwort ≠ 2xx
   vom Dienst. **Kein** Alarm bei: Honeypot-Treffer, ungültiger ALTCHA-Lösung, Validierungsfehler,
   Rate-Limit — das ist der Normalbetrieb, sonst ist der Alarm nach einem Tag Spam wertlos.
5. **Alarm darf nie werfen** und nie den Ablauf blockieren, der gerade scheitert (`alertSafely`).
6. **Keine Secrets, keine personenbezogenen Daten** in der Nachricht: nur `error.message` (gekürzt auf
   300 Zeichen), Pfad **ohne Query-String**, keine Formularwerte, kein Stacktrace. Der Telegram-Token
   steckt in der Request-URL — bei einem Fehler **nie** das Error-Objekt oder die URL loggen.

---

## Todo 1: Alarmmodul

**Datei:** `src/alerts/reportFailure.ts` (Referenz: slow-living)

```ts
export const alertSources = {
  altcha: 'ALTCHA', form: 'Formular', mail: 'Mailversand',
  newsletter: 'Newsletter', server: 'Serverfehler',
} as const
export type AlertSource = keyof typeof alertSources

const THROTTLE_WINDOW_MS = 6 * 60 * 60 * 1000
const lastAlertByCause = new Map<string, number>() // prozesslokal, auf ~500 Einträge begrenzt

export async function reportFailure({ source, message, rows = [], alertTo = 'janik.halder@northlight.at' }) {
  const mailAlert = Boolean(process.env.ALERT_RESEND_API_KEY && process.env.ALERT_RESEND_FROM_EMAIL)
  const telegramAlert = Boolean(process.env.TELEGRAM_BOT_TOKEN && process.env.TELEGRAM_CHAT_ID)
  if (!mailAlert && !telegramAlert) { console.error('[Alarm] kein Kanal konfiguriert'); return 'skipped' }

  const key = `${source}:${causeKey(message)}` // causeKey: Zeitstempel, IDs, [Server-IDs] raus
  if (Date.now() - (lastAlertByCause.get(key) ?? 0) < THROTTLE_WINDOW_MS) return 'throttled'
  lastAlertByCause.set(key, Date.now())

  const results = await Promise.all([
    mailAlert ? sendMail() : false,      // POST https://api.resend.com/emails
    telegramAlert ? sendTelegram() : false, // POST https://api.telegram.org/bot<TOKEN>/sendMessage
  ])
  if (results.some(Boolean)) return 'sent'
  lastAlertByCause.delete(key)
  return 'failed'
}

// Aufruf aus catch-Blöcken: wirft nie
export const alertSafely = (args) => reportFailure(args).catch(() => 'failed')
export const errorText = (e: unknown) => (e instanceof Error ? e.message : String(e)).slice(0, 300)
```

Telegram-Nachricht als **reiner Text ohne `parse_mode`** (Fehlermeldungen enthalten Zeichen, die
Markdown/HTML verschlucken), mit Website, Quelle, Fehler, den `rows` und dem Link ins Admin.
Einrichtung des Bots: [email-test, Zweiter Kanal](../email-test/description.md#zweiter-kanal-telegram-bot-unabhängig-von-resend).

## Todo 2: Quellen anschließen

| Quelle | Wo | Alarm bei |
| ------ | -- | --------- |
| `mail` | im `catch` des Mailadapters (`withFailureLog`, siehe [email-test](../email-test/description.md)) | jedem Versandfehler (Resend 4xx/5xx, SMTP) |
| `altcha` | `verifyAltcha` (Key fehlt), `GET /api/altcha` (Key fehlt, `createChallenge` wirft) | technischem Defekt — **nicht** bei ungültiger Lösung |
| `form` | `catch` der Server Action und der `payload.create`-Aufruf in `submitForm` | Exception, Einsendung nicht gespeichert |
| `newsletter` | Newsletter-Action: Env fehlt, Anbieter antwortet ≠ 2xx, Exception | alles davon |
| `server` | `instrumentation.ts` → `onRequestError` | unbehandeltem Fehler beim Rendern, im Route Handler, in einer Server Action |

Jede neue Server Action, jeder Webhook und jeder Cron/Job mit externem Dienst bekommt im `catch` einen
`alertSafely`-Aufruf — und einen Eintrag in `alertSources`.

### Unbehandelte Serverfehler: `instrumentation.ts`

```ts
import type { Instrumentation } from 'next'

export const onRequestError: Instrumentation.onRequestError = async (error, request, context) => {
  // nur Produktion und Node: im Dev gibt es genug Fehlerseiten, auf Edge laufen die Kanäle nicht
  if (process.env.NEXT_RUNTIME !== 'nodejs' || process.env.NODE_ENV !== 'production') return

  const digest = typeof error === 'object' && error !== null && 'digest' in error ? String(error.digest) : undefined
  if (digest?.startsWith('NEXT_')) return // notFound/redirect sind keine Defekte
  // Unbekannte Action-ID: Scanner oder ein Tab von vor dem letzten Deploy — kein Defekt
  if (error instanceof Error && error.message.startsWith('Failed to find Server Action')) return

  const { alertSafely, errorText } = await import('@/alerts/reportFailure')
  await alertSafely({
    source: 'server',
    message: errorText(error),
    rows: [
      ['Pfad', `${request.method} ${request.path.split('?')[0]}`], // ohne Query: kann personenbezogene Daten enthalten
      ['Route', `${context.routePath} (${context.routeType})`],
    ],
  })
}
```

Existiert im Projekt schon eine `instrumentation.ts` (z. B. der Jobs-Runner aus
[jobs-queue](../jobs-queue/description.md)), wird `onRequestError` dort **ergänzt**, nicht überschrieben.
Next liefert `error` nicht immer als Original (React verpackt Fehler beim Rendern) — die `digest`
identifiziert ihn im Log.

`Failed to find Server Action` alarmiert nicht (Befund 03.12.2026): Bots schicken POSTs mit erfundener
Action-ID auf Zufallspfade (z. B. `POST /RSC/<zufall>.txt`), und ein Tab von vor dem letzten Deploy
wirft dieselbe Meldung. Serverseitig ist beides nicht zu beheben; ohne Filter meldet sich jede Website
einzeln, weil die Drossel pro App gilt.

## Todo 3: Variablen

| Variable | Zweck |
| -------- | ----- |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Agentur-Bot, in allen Projekten derselbe, Infisical `prod`. Token ist ein Secret. |
| `ALERT_RESEND_API_KEY` / `ALERT_RESEND_FROM_EMAIL` | Agentur-Resend-Account, Absender auf einer dort **verifizierten** Domain |

Beide Paare stehen im Katalog von [env-infisical](../env-infisical/description.md) als `fest`.

## Todo 4: Abnahme

Der Alarm ist ein Pfad, der nur im Ernstfall läuft — also vorher durchspielen:

```bash
pnpm test:email-alert                  # zeigt nur die konfigurierten Kanäle
pnpm test:email-alert --send           # je Quelle ein Test-Alarm, danach derselbe erneut → muss `throttled` sein
pnpm test:email-alert --send --source=altcha
```

Der Testalarm geht an die Test-Adresse (`FORM_TEST_RECIPIENT`), nie an `office@`. Jede Quelle muss
eine Telegram-Nachricht liefern. Danach **einen echten Fehler provozieren**, mindestens je einen aus
`mail` (nicht freigegebener Absender, siehe [email-test](../email-test/description.md)) und `altcha`
(`ALTCHA_HMAC_KEY` in der Vorschau-Umgebung entfernen, Formular absenden).

## Checkliste

- [ ] `src/alerts/reportFailure.ts` mit beiden Kanälen, Drossel und `alertSafely`.
- [ ] `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` und/oder `ALERT_RESEND_*` in Infisical `prod` **und** in Dokploy gesetzt; mindestens ein Kanal.
- [ ] Mailversand, ALTCHA, Formular- und Newsletter-Actions rufen `alertSafely` im `catch`; Abwehr (Honeypot, ungültige Lösung, Rate-Limit) alarmiert **nicht**.
- [ ] `instrumentation.ts` mit `onRequestError` (Produktion, Node, ohne `NEXT_*`-Digests und ohne `Failed to find Server Action`, Pfad ohne Query).
- [ ] Keine Secrets oder Formularwerte in der Nachricht; Telegram-Fehler loggen nie URL oder Error-Objekt.
- [ ] `pnpm test:email-alert --send` durchgespielt: jede Quelle kommt an, der zweite Aufruf ist `throttled`.
- [ ] Mindestens ein echter Fehler provoziert und in Telegram angekommen.
