# Go-Live-Check — finaler Funktionsrundgang vor dem Launch

**Wann:** unmittelbar vor jedem Go-Live, gegen die **Produktions-URL** nach dem Deploy —
zusätzlich zu, nicht statt [lighthouse-check](../lighthouse-check/description.md)
(Performance/SEO/A11y-Gate) und [security-check](../security-check/description.md)
(Header/CORS/Secrets/Infra). Dieser Check prüft, ob die Site **funktioniert und rechtlich
steht**: Monitoring sieht sie als gesund, Mails kommen an, der Cookie-Banner blockt Tracking
korrekt, Impressum/Datenschutz sind da und stimmen mit dem echten Setup überein, Formulare
holen eine echte Einwilligung ein, die Seite ist per Tastatur bedienbar, die
Meta-/Sitemap-Basics stehen, und die AI-Crawler kommen überhaupt durch.

Reihenfolge: **Todo 1** Health-Endpoint → **Todo 2** SMTP-Kurzcheck → **Todo 3** Cookie-Banner
funktional → **Todo 4** Impressum, Datenschutz & Formular-Einwilligung → **Todo 5**
Barrierefreiheit-Tastaturrundgang → **Todo 6** SEO → **Todo 7** Secrets & Logs → **Todo 8**
Geplantes Veröffentlichen → **Todo 9** Rundgang.

---

## Todo 1: Health-Endpoint

Dokploy prüft per Default nur, ob der Container-Port antwortet — nicht, ob die App wirklich
funktioniert. Ein Next.js-Prozess, der läuft, aber keine DB-Verbindung mehr hat, bleibt so
„healthy", während die Site überall 500er wirft. Ein eigener Health-Endpoint schließt die
Lücke und ist die Basis für externes Uptime-Monitoring.

**Datei:** `src/app/api/health/route.ts` — **im Root-`app`-Baum**, außerhalb von
`(payload)`. Gleicher Grund wie bei der Auth-Route in [keycloak](../keycloak/description.md):
liegt daneben ein `(payload)/api/[...slug]/route.ts`-Catch-all, fängt der alles ab, wofür
keine spezifischere Route existiert — `/api/health` würde sonst bei Payload landen statt beim
eigenen Handler.

```ts
// src/app/api/health/route.ts
import { NextResponse } from 'next/server'
import { getPayload } from 'payload'
import configPromise from '@payload-config'

export const dynamic = 'force-dynamic'

// Beim Build eingesetzt (next.config.ts, siehe unten) — welcher Commit hier läuft.
const commit = process.env.GIT_COMMIT_SHA || null

export async function GET() {
  try {
    const payload = await getPayload({ config: configPromise })
    // Billige Query reicht — hier geht es nur um DB-Erreichbarkeit, nicht um Daten.
    await payload.find({ collection: 'users', limit: 1, depth: 0, select: {} })

    return NextResponse.json(
      { status: 'ok', commit, timestamp: new Date().toISOString() },
      { headers: { 'Cache-Control': 'no-store' } },
    )
  } catch (error) {
    return NextResponse.json(
      { status: 'error', commit, message: error instanceof Error ? error.message : 'unknown' },
      { status: 503, headers: { 'Cache-Control': 'no-store' } },
    )
  }
}
```

### Commit im Health-Endpoint

Der Endpoint meldet zusätzlich, **welcher Commit live läuft**. Ohne das ist „ist der Fix
deployt?" nur geraten: Dokploy bestätigt beim Deploy bloß, dass es den Auftrag angenommen hat —
schlägt der Build danach fehl, läuft still die alte Version weiter. Package Checker liest das
Feld `commit` von der Live-URL, um nach einem Deploy zu bestätigen, dass der neue Commit
wirklich online ist, und um **genau die deployte Version** auf CVEs zu scannen statt des
aktuellen `main`. Fehlt das Feld, meldet er: *„The live URL reports no commit, so there is no
deployed version to scan."*

Der Commit muss **beim Build** in die App, zur Laufzeit gibt es im Container kein Git:

```ts
// next.config.ts
import { execSync } from 'node:child_process'

/** Der gebaute Commit — Env-Variable der Plattform, sonst git im Build-Kontext. */
function buildCommit(): string {
  const fromEnv = process.env.GIT_COMMIT_SHA || process.env.SOURCE_COMMIT
  if (fromEnv) return fromEnv
  try {
    return execSync('git rev-parse HEAD', { stdio: ['ignore', 'pipe', 'ignore'] })
      .toString()
      .trim()
  } catch {
    return '' // kein .git im Build — Endpoint meldet dann commit: null
  }
}

const nextConfig = {
  env: { GIT_COMMIT_SHA: buildCommit() },
  // … bestehende Konfiguration
}
```

`env` in der `next.config` wird beim Build fest in den Server-Code eingesetzt — der Wert bleibt
also der des Builds, auch wenn der Container später ohne Git läuft. Bei `withPayload(nextConfig)`
einfach mit in das bestehende Objekt.

**Nach dem ersten Deploy prüfen:** `curl -s https://<domain>/api/health` muss einen
40-stelligen Hash in `commit` zeigen, und nach dem nächsten Deploy einen anderen.
`"commit": null` heißt, der Build hatte kein `.git`: Bei Dockerfile-Builds steht `.git` oft in
der `.dockerignore` — dann entweder dort entfernen oder den Commit als Build-Argument
durchreichen (`ARG GIT_COMMIT_SHA` + `ENV GIT_COMMIT_SHA=$GIT_COMMIT_SHA` vor `next build`).

**In Package Checker:** Repo → Settings → **Live URL** = `https://<domain>/api/health` (nicht die
Startseite — die liefert HTML ohne Commit). Erkannt werden auch `sha`, `commitSha` und
`gitCommit`.

Der Commit-Hash ist keine schützenswerte Information — das Repo ist privat, der Hash allein
verrät nichts. Mehr als `status`, `commit` und `timestamp` gehört aber nicht in einen
öffentlichen Endpoint (keine Versionsnummern von Payload/Next, keine Env-Werte).

**`no-store` nicht vergessen.** Ohne den Header cacht Cloudflare/der Reverse-Proxy die letzte
Antwort — ein `200 ok` bleibt dann auch dann stehen, wenn die DB längst weg ist, und das
Monitoring meldet Grün auf einem toten Server.

**Bewusst schlank halten.** Kein `transporter.verify()` gegen den SMTP-Server im Health-Check —
das gehört in den separaten Testlauf aus [email-test](../email-test/description.md), nicht in
einen Endpoint, den Monitoring alle 30–60 s pollt. Ein kurz hängender Mailserver würde sonst den
Health-Check selbst blockieren und die App fälschlich als down melden.

**In Dokploy eintragen:** App → **Health Check Path** = `/api/health`. Ergänzend ein externer
Uptime-Monitor (z. B. UptimeRobot, Better Stack) auf dieselbe URL — Dokploys interner Check
startet nur den Container neu, meldet aber niemandem, dass etwas passiert ist.

### Konfiguration im Health-Endpoint (`checks`)

Der zweite Teil, den Package Checker liest: ein `checks`-Objekt, in dem die App über ihre
eigene Konfiguration Auskunft gibt — **nur Ja/Nein, Zahlen und Zeitpunkte, nie Werte**.
Damit fällt auf, wenn nach einem Env-Umbau in Dokploy der Mailversand oder die Uploads still
kaputt sind, lange bevor ein Kunde fragt, warum keine Formular-Mails mehr kommen.

```ts
// src/app/api/health/checks.ts
import type { Payload } from 'payload'

const set = (...names: string[]) => names.some((n) => !!process.env[n]?.trim())

/**
 * Was die Site braucht, als Ja/Nein. Kein Wert, kein Hostname, keine
 * Fehlermeldung mit Details — der Endpoint ist öffentlich.
 */
export async function healthChecks(payload: Payload) {
  const checks: Record<string, boolean | number | string | null> = {
    database: true, // die Query in route.ts ist durchgelaufen
    payloadSecret: set('PAYLOAD_SECRET'),
    serverActionsKey: set('NEXT_SERVER_ACTIONS_ENCRYPTION_KEY'),
    // Resend als Default oder Kunden-SMTP (form-submissions-email)
    email: set('RESEND_API_KEY', 'SMTP_HOST'),
  }
  // Nur wenn das Projekt @payloadcms/storage-s3 nutzt:
  checks.storage = set('S3_BUCKET') && set('S3_ACCESS_KEY_ID', 'S3_SECRET_ACCESS_KEY')

  // Mit dem Fehlerprotokoll aus email-test: offene Versandfehler zählen.
  try {
    const { totalDocs } = await payload.count({
      collection: 'mail-failures' as never,
      where: { resolved: { not_equals: true } },
    })
    checks.mailFailures = totalDocs
  } catch {
    // Collection gibt es in diesem Projekt nicht — dann einfach weglassen.
  }
  return checks
}
```

In `route.ts` nach der Datenbank-Query aufrufen und mit ausgeben:

```ts
const checks = await healthChecks(payload)
return NextResponse.json(
  { status: 'ok', commit, checks, timestamp: new Date().toISOString() },
  { headers: { 'Cache-Control': 'no-store' } },
)
```

**Das Format, das Package Checker erwartet:** `checks` auf oberster Ebene, Schlüssel aus
Buchstaben/Ziffern (max. 40 Zeichen), Werte `true`/`false`, Zahlen, kurze Strings (z. B. ein
ISO-Zeitpunkt wie `lastMailOk`) oder `null` für „nicht zutreffend“. Verschachteltes wird
ignoriert. Ein Wert, der von `true` auf `false` kippt, löst eine Benachrichtigung aus; die
Repo-Seite zeigt alle Werte unter **Configuration**, die Übersicht ein rotes „config issues“.

Bewusst **Konfiguration, nicht Funktion**: `email: true` heißt „ein Adapter ist
eingerichtet“, nicht „der SMTP-Server antwortet“ — ein `verify()` gehört nicht in einen
Endpoint, der alle 15 Minuten abgefragt wird (siehe oben). Ob Mails wirklich rausgehen, zeigt
`mailFailures` aus dem Fehlerprotokoll von [email-test](../email-test/description.md).

Ergänzend prüft Package Checker bei Payload-Sites, die mit einer Dokploy-App verknüpft sind,
die Env-Variablen direkt in Dokploy — **nur die Namen**, die Werte werden beim Einlesen
verworfen: `PAYLOAD_SECRET`, `DATABASE_URI`/`DATABASE_URL`,
`NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`, `RESEND_API_KEY` oder `SMTP_HOST` (bei Mail-Adapter oder
Form-Builder), `S3_BUCKET` + `S3_ACCESS_KEY_ID` (bei `storage-s3`), empfohlen
`NEXT_PUBLIC_SERVER_URL` und `ALERT_RESEND_API_KEY`. Das greift auch für Sites, deren
Health-Endpoint noch keine `checks` hat.

---

## Todo 2: SMTP — Kurzcheck vor dem Launch

Vollständige Anleitung inklusive Laufzeit-Alarm in
[email-test](../email-test/description.md). Für den Go-Live reicht die Abnahme aus
[email-test Todo 4](../email-test/description.md#todo-4-abnahme) einmal frisch durchgespielt:

- [ ] `pnpm test:smtp --send=office@northlight.at` — `Authentication-Results` mit `spf=pass`,
      `dkim=pass`.
- [ ] Live-Formular auf der Produktions-URL einmal echt abgeschickt, mit Anhang — und danach
      „Mail-Fehler" im Admin leer. Mit unserem Resend-Key sind `EMAIL_FROM_ADDRESS` und
      `emailFrom` jedes Formulars `@northlight.at`-Adressen (sonst 403, alle Mails fallen aus).
- [ ] `ALERT_RESEND_API_KEY` / `ALERT_RESEND_FROM_EMAIL` in Dokploy gesetzt (eigener
      Agentur-Account, **nicht** der Kunden-Key) und der Alarm einmal provoziert.
- [ ] Zusätzlich `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` (Agentur-Bot) gesetzt und
      `pnpm test:email-alert --send` ausgelöst — die Telegram-Nachricht ist angekommen. Läuft
      unabhängig von Resend und fängt auch den Fall ab, dass Resend den Absender ablehnt.
- [ ] Fehler-Alarm aus [error-alerts](../error-alerts/description.md) vollständig: Mailversand, ALTCHA,
      Formulare, Newsletter und `onRequestError` melden über Telegram/Resend; `pnpm test:email-alert --send`
      lieferte je Quelle eine Nachricht.
- [ ] Kein Gate im Code, das auf `SMTP_HOST` prüft — sonst bleibt Resend als Fallback beim
      Providerwechsel unerreichbar (siehe
      [form-submissions-email](../form-submissions-email/description.md#falle-nie-auf-smtp_host-gaten)).

---

## Todo 3: Cookie-Banner — funktional prüfen

Die Architektur (c15t, Kategorien, `pushTrackingEvent`) steht in
[tracking](../tracking/description.md) — hier geht es um den **Funktionstest kurz vor Launch**,
im **privaten Fenster** (sonst greift ein alter Consent-Cookie aus der Entwicklung):

- [ ] Erster Seitenaufruf ohne bestehenden Consent: Banner erscheint, **bevor** irgendein
      Tracking-Request rausgeht. Im Network-Tab vor dem ersten Klick prüfen, dass **keine**
      Requests an `googletagmanager.com`, `google-analytics.com`, `connect.facebook.net` o. Ä.
      liegen.
- [ ] „Alle akzeptieren" → GTM/GA4/Pixel-Requests erscheinen. „Nur notwendig"/Ablehnen → sie
      bleiben dauerhaft aus, auch nach einem Reload.
- [ ] Footer-Button (`CookieButton`, siehe tracking.md) öffnet den Dialog erneut, mit der
      **zuvor getroffenen Auswahl vorbelegt** — nicht zurückgesetzt auf Default.
- [ ] Kontrast der Banner-Buttons geprüft (der c15t-Default reißt die Grenze regelmäßig, siehe
      [lighthouse-check](../lighthouse-check/description.md#was-in-diesen-projekten-typischerweise-hochkommt)).
- [ ] Bei mehrsprachigen Projekten: Banner-Texte in jeder aktiven Sprache kontrolliert, nicht
      nur in der Default-Locale.
- [ ] **SalesViewer-Sonderfall** (falls im Projekt aktiv): Laut tracking.md lädt es aktuell
      **unabhängig vom Consent-Status**. Vor Go-Live entscheiden — entweder technisch an c15t
      koppeln, oder in der Datenschutzerklärung (Todo 4) korrekt als consent-unabhängig
      deklarieren. Beides offen zu lassen ist der eigentliche Fehler.

---

## Todo 4: Impressum, Datenschutz & Formular-Einwilligung

Diese Seiten fehlen **nicht still** wie ein Mailfehler — ein 404 auf `/impressum` ist in
AT/DE ein eigenständiges Abmahnrisiko, kein Polish-Punkt. Der Check hier ist **technisch und
auf Konsistenz mit dem echten Setup**, nicht Rechtsberatung — der Text selbst kommt von
Kund:in oder Anwalt:in.

**Technisch:**

- [ ] Beide Seiten existieren als eigene Payload-Pages (gleiches Muster wie die „Erklärung zur
      Barrierefreiheit" in [accessibility §7](../accessibility/description.md)) und sind unter
      der Produktions-URL erreichbar — direkt aufrufen, nicht nur den Link im Footer
      voraussetzen.
- [ ] Bei mehrsprachigen Projekten: für **jede** aktive Locale vorhanden, inklusive korrekt
      lokalisierter Slugs (`/en/imprint`, `/en/privacy-policy` o. Ä.) — nicht nur die
      Default-Sprache mit Platzhalter in den restlichen.
- [ ] Im Footer verlinkt, neben der „Erklärung zur Barrierefreiheit" falls BFSG-pflichtig
      (siehe [accessibility](../accessibility/description.md)).
- [ ] Nicht versehentlich per `robots.txt` oder `noindex` blockiert — beide Seiten dürfen
      auffindbar sein.

**Inhaltlich — Vollständigkeits-, kein Formulierungs-Check:**

- [ ] **Impressum** enthält die Pflichtangaben (AT: § 5 ECG + ggf. § 25 MedienG bei
      redaktionellen Inhalten wie Blog/News; DE: § 5 TMG/DDG): Firmenname/Rechtsform, Adresse,
      Vertretungsberechtigte, Firmenbuch-/Handelsregisternummer, UID, Kontakt (E-Mail **und**
      Telefon), bei reglementierten Gewerben die Aufsichtsbehörde/Kammer.
- [ ] **Datenschutzerklärung nennt die tatsächlich eingesetzten Dienste** — Abgleich gegen das
      echte Tracking-Setup aus [tracking](../tracking/description.md): GTM, GA4, Meta Pixel,
      SalesViewer (mit dem Consent-Sonderfall aus Todo 3), plus Formular-Uploads/Speicherort
      (siehe [form-submissions-email](../form-submissions-email/description.md)) und
      Hosting-Standort (Hetzner). Ein Dienst, der im Code läuft, aber im Text fehlt (oder
      umgekehrt), ist der häufigste reale Fund hier — nicht eine fehlende Klausel.
- [ ] Cookie-Kategorien im Consent-Dialog (`necessary`/`marketing`/`measurement`/
      `experience`/`functionality`, siehe tracking.md) decken sich mit den in der
      Datenschutzerklärung beschriebenen Anbietern.

**Datei-Uploads aus Formularen (Lebensläufe, Bewerbungsunterlagen):**

Volle Anleitung in
[form-submissions-email Todo 2](../form-submissions-email/description.md#todo-2-sichere-datei-collection--niemals-media).
Ein Bewerbungs-Upload unter derselben öffentlich lesbaren URL wie ein Bild aus der Bildergalerie
ist der teuerste Fund, den dieser Check machen kann — deshalb hier nochmal explizit, nicht nur
über den `security-check`-Verweis im Rundgang (Todo 9):

- [ ] Uploads liegen in einer **eigenen Collection**, nicht in `media` — `media` hängt am
      CDN/imgproxy und ist für jeden mit der URL lesbar.
- [ ] `access.read` auf dieser Collection sperrt anonyme/öffentliche Requests; eine fremde
      Bewerbungs-URL erraten reicht nicht für den Zugriff — einmal echt gegenprüfen (URL aus
      einer eigenen Testeinsendung im Inkognito-Fenster ohne Login aufrufen → **kein** Zugriff).
- [ ] Bei S3/R2 (`@payloadcms/storage-s3`): Bucket **privat**, keine Secrets in
      `NEXT_PUBLIC_*`, `disablePayloadAccessControl` nur bei bewusst öffentlichen Assets gesetzt
      (siehe [security-check](../security-check/description.md)).
- [ ] Die Datei geht wie in Todo 2 oben beschrieben **immer als Anhang mit der Mail raus** —
      der Kunde soll Bewerbungsunterlagen im Postfach haben, nicht sich ins Admin einloggen
      müssen, um an eine private URL zu kommen.

**Formular-Einwilligung (DSGVO-Checkbox):**

Jedes Formular, das personenbezogene Daten entgegennimmt (Kontakt, Bewerbung, Rückruf,
Newsletter), braucht eine eigene Einwilligung — der pauschale Hinweistext „Mit dem Absenden
stimmen Sie den Datenschutzbestimmungen zu" unter dem Button reicht nicht, wenn daneben eine
echte Checkbox stehen sollte, die aktiv angehakt werden muss.

- [ ] Checkbox vorhanden, **nicht vorausgewählt** (kein `defaultChecked`/`checked` im Markup),
      mit Link auf die echte Datenschutzerklärung von oben — nicht nur ein Fließtext-Verweis.
- [ ] Absenden **ohne** Haken schlägt serverseitig fehl, nicht nur clientseitig per
      `required`-Attribut wegklickbar. Gleicher Grund wie beim zeitbasierten Honeypot in
      [honey-pot-capcha](../honey-pot-capcha/description.md): eine rein clientseitige Prüfung
      lässt sich umgehen und schützt niemanden vor sich selbst.
- [ ] Fehlermeldung bei fehlendem Haken wird dem Feld zugeordnet und angesagt — Teil des
      „Formular leer absenden"-Tests aus
      [accessibility Punkt 4](../accessibility/description.md#6-manuelle-routine-pro-projekt-15-minuten)
      unten in Todo 5.
- [ ] Checkbox-Text benennt den Zweck der Verarbeitung (Kontaktaufnahme/Bewerbung/Newsletter),
      keine pauschale AGB-Floskel — sonst ist die Einwilligung rechtlich nicht informiert.
- [ ] Bei Newsletter-Anmeldung mit Double-Opt-In: Bestätigungsmail kommt an, Link bestätigt die
      Anmeldung tatsächlich (nicht nur UI-Zustand ohne Backend-Wirkung).

---

## Todo 5: Barrierefreiheit — Tastaturrundgang

Der volle Check inklusive Gate steht in [accessibility](../accessibility/description.md) und
ist im [lighthouse-check](../lighthouse-check/description.md)-Gate bereits als Untergrenze
enthalten. Vor Go-Live zusätzlich einmal **live** durchspielen, weil genau das automatisierte
Tools am zuverlässigsten übersehen:

- [ ] Die volle manuelle Routine aus
      [accessibility §6](../accessibility/description.md#6-manuelle-routine-pro-projekt-15-minuten)
      auf Start-, Formular- und einer Detailseite: nur Tastatur durch die Seite, Zoom 400 %,
      Screenreader-Struktur, Formular leer absenden, Alt-Texte, `prefers-reduced-motion`.
- [ ] **Pfeiltasten-Navigation in zusammengesetzten Widgets** — Dropdown-/Mobile-Menü, Tabs,
      Radio-Gruppen, Karussell/Slider, Custom-Select. WCAG erwartet dort das Arrow-Key-Pattern
      (roving `tabindex`), nicht nur einzelne Tab-Stopps durch jedes Element. Ein Menü, das sich
      nur mit `Tab` bedienen lässt, ist zwar erreichbar, verhält sich aber nicht wie erwartet —
      axe/Lighthouse melden das nicht, ein BITV-Test oder ein Screenreader-Nutzer sehr wohl.
- [ ] Cookie-Banner separat mitgetestet: komplett tastaturbedienbar, Fokus wandert beim
      Erscheinen hinein (siehe [accessibility §5.5](../accessibility/description.md) und Todo 3
      oben) — wird beim Testen erfahrungsgemäß vorher weggeklickt und dadurch übersprungen.
- [ ] Popup/Modal: mit `Escape` schließbar, Fokus geht danach dorthin zurück, wo er vor dem
      Öffnen war.

---

## Todo 6: SEO — finaler Check

Setup und Hintergründe stehen in [seo](../seo/description.md) (Fallbacks, Canonicals,
Sitemap-Pflicht pro Collection) und [seo-meta-check](../seo-meta-check/description.md)
(Meta-Defaults, OG-Bild-Auflösung, Admin-Dashboard). Vor Go-Live an einer Stichprobe
(Start, 2 Detailseiten, 1 Landingpage) gegenprüfen:

**Redirects von der alten Seite (bei Relaunch/Migration):**

Ersetzt das Projekt eine bestehende Site — gleiche oder neue Domain, neue URL-Struktur —, ist
das die Stelle, an der ohne Check am meisten verloren geht: eingesammelte Rankings, externe
Backlinks und Lesezeichen laufen ins Leere, wenn alte URLs nicht auf die passende neue
weiterleiten.

- [ ] **Alte URL-Liste vor dem Abbau der alten Site sichern** — altes `sitemap.xml`, Google
      Search Console (Abdeckung/Leistung → indexierte Seiten), Analytics-Landingpages. Danach
      ist die Liste weg.
- [ ] Jede alte URL bekommt eine gezielte Weiterleitung auf die **inhaltlich passende** neue
      Seite — nicht pauschal alles auf `/`. Eine Sammel-Weiterleitung auf die Startseite verliert
      praktisch die gesamte Linkkraft der Einzelseiten.
- [ ] Umgesetzt entweder über `redirects()` in `next.config.js` (statisch, braucht Redeploy pro
      Änderung) oder redaktionell über
      [`@payloadcms/plugin-redirects`](https://payloadcms.com/docs/plugins/redirects) (Collection,
      ohne Deployment pflegbar — sinnvoll, wenn nach Go-Live laufend 404-Funde aus der Search
      Console nachgetragen werden).
- [ ] Statuscode ist **`301`** (`permanent: true`), nicht `302` — ein temporärer Redirect
      vererbt keine Rankings.
- [ ] Stichprobe gegen die Produktions-URL, mit Redirect-Ziel:
      ```bash
      curl -sI https://domain.at/alter-pfad | grep -i "^HTTP\|^location"
      ```
      Erwartet: `HTTP/… 301` und ein `location`, das direkt auf die neue Seite zeigt — **kein**
      Redirect-Chain (alt → Zwischenstation → neu) und keine Schleife.
- [ ] Bei Domainwechsel zusätzlich in der Google Search Console die **Adressänderung**
      hinterlegen, für beide Domains (alt und neu) verifiziert.
- [ ] Alte, nicht mehr existierende URLs ohne sinnvolles Ziel liefern einen echten **404**
      (nicht `200` auf eine leere Seite) — ein Soft-404 verwirrt Crawler stärker als ein
      sauberer Fehlerstatus.

- [ ] Jede Seite hat einen **individuellen** `meta.title` (30–60 Zeichen) und
      `meta.description` (70–160 Zeichen) — kein leerer und kein doppelter Wert.
- [ ] Canonical-URL pro Seite korrekt, `/home` auf `/` normalisiert, Locale-Präfixe stimmen.
- [ ] **`/home` selbst leitet per `301` auf `/` weiter**, nicht nur der Canonical-Tag. In
      Payload rendert die Root-`page.tsx` das Dokument mit Slug `home` — `/` und `/home` liefern
      also **beide** `200` mit identischem Inhalt, solange kein echter Redirect existiert; ein
      Canonical (siehe [seo Punkt 3](../seo/description.md)) ist nur ein Hinweis an Crawler, kein
      Zwang. Kurz prüfen: `curl -sI https://domain.at/home` → erwartet `301` auf `/`, und bei
      mehreren Locales dasselbe für `/en/home` usw. Fehlt der Redirect, in `next.config.js`
      nachtragen (locale-bewusst, falls `[locale]/[slug]` genutzt wird):
      ```js
      async redirects() {
        return [{ source: '/home', destination: '/', permanent: true }]
      }
      ```
- [ ] **Kein interner Link zeigt aktiv auf `/home`.** `CMSLink` löst `home` → `/` normalerweise
      korrekt auf (siehe [advanced-link](../advanced-link/description.md#href-für-reference-und-custom)),
      aber Lexical-Rich-Text-Links laufen über eine **separate** Implementierung
      (`internalDocToHref`) — dort kann dieselbe `home`→`/`-Regel fehlen, weil sie getrennt
      gepflegt wird (siehe advanced-link.md, „Hinweis für Migration"). Stichprobe: Rich-Text mit
      einem Link auf die Startseite im Frontend anklicken/inspizieren, nicht nur den
      Block-/Nav-Link.
- [ ] OG-Bild ist **tatsächlich populiert** (1200×630), nicht überall das nie ersetzte
      Default-Bild — Ursache in der Regel der `depth`-Bug aus seo-meta-check.
**Sitemap-Vollständigkeit — in beide Richtungen prüfen:**

Volle Anleitung in [seo Abschnitt 6](../seo/description.md#6-sitemap--jede-öffentlich-geroutete-collection-braucht-ihren-eigenen-eintrag).
Der Punkt rutscht in beide Richtungen durch — neue Collection ohne Sitemap-Eintrag **und**
alte Sitemap-Route, die eine längst gelöschte Collection referenziert:

- [ ] `curl https://domain.at/robots.txt | grep -i sitemap` — jede Collection mit öffentlicher
      `[slug]`-Route hat ihren eigenen Sitemap-Eintrag, alle Locales enthalten; `<loc>`-Anzahl
      grob gegen die Zahl veröffentlichter Dokumente geprüft. `/admin` und `/api`
      ausgeschlossen, sonst **kein** `Disallow: /` auf dem Rest.
- [ ] **Rückwärts abgleichen:** alle Collections aus `payload.config.ts` mit öffentlicher
      `[slug]`-Route gegen die vorhandenen `<slug>-sitemap.xml`-Routen und die Einträge in
      `additionalSitemaps` (`next-sitemap.config.cjs`) halten — jede Collection mit Route muss
      dort auftauchen, keine darf fehlen.
- [ ] **Verwaiste Sitemap-Routen nach dem Entfernen einer Collection:** wurde eine Collection
      aus dem Projekt gelöscht oder umbenannt, bleibt ihre `<slug>-sitemap.xml`-Route und der
      `additionalSitemaps`-Eintrag oft stehen — die Route crasht dann beim `payload.find` gegen
      einen unbekannten Collection-Slug, oder liefert leer weiter, während `robots.txt` sie
      weiter bewirbt. Jeden Eintrag aus `additionalSitemaps` einzeln aufrufen und prüfen, dass
      er `200` mit echtem Inhalt liefert, nicht `404`/`500`.
- [ ] `grep -rn "revalidateTag('.*-sitemap')" src/` gegen die tatsächlich existierenden
      Sitemap-Routen halten — ein Tag ohne zugehörige Route (der `posts-sitemap`-Fund aus
      seo.md) zeigt, dass beim Kopieren einer Collection der Sitemap-Teil vergessen wurde, oder
      dass eine Collection entfernt wurde, ohne den Revalidate-Hook aufzuräumen.
- [ ] **Sonstige neue Seiten/Blocks außerhalb des üblichen Collection-Rasters** (z. B.
      Landingpages über eine eigene Route, ein neues Blog-artiges Feature, eine zusätzliche
      Sprache) sind mit im Sitemap-Abgleich, nicht nur `pages` und `posts` — diese werden beim
      schnellen Feature-Bau am ehesten vergessen, weil sie nicht über den normalen
      Collection-Workflow laufen.
- [ ] `Media.alt` auf den Stichprobenseiten gesetzt, keine leeren Alt-Texte.
- [ ] Blur-Platzhalter: Stichprobenseite mit „Slow 3G“ laden — jedes Foto erscheint in seinen
      eigenen Farben, nicht in einheitlichem Grau. Fehlt er bei älteren Medien, den Backfill aus
      [media-blur-placeholder](../media-blur-placeholder/description.md) laufen lassen.
- [ ] Falls im Projekt vorhanden: `/admin/seo-check`-Dashboard einmal durchlaufen lassen, offene
      Findings vor Go-Live abgearbeitet oder bewusst akzeptiert.
- [ ] OG-Tags mit **Facebook Sharing Debugger** und **LinkedIn Post Inspector** gegengeprüft —
      beide cachen, nach Fixes Re-Scrape auslösen.
- [ ] `metadataBase` gesetzt, `<html lang>` korrekt, genau ein `<h1>` pro Seite.

**AI-Search-Zugang (GEO):**

Hintergrund und Umsetzung in [geo](../geo/description.md). Vor Go-Live zählt nur, ob die
Retrieval-Bots **durchkommen** — der Rest ist Inhaltsarbeit und kein Launch-Blocker:

```bash
# 200 = Bot kommt durch, 403/503 = am Edge geblockt (robots.txt ist dann irrelevant)
for ua in "OAI-SearchBot" "Claude-SearchBot" "PerplexityBot" "ChatGPT-User"; do
  printf '%-18s %s\n' "$ua" "$(curl -s -o /dev/null -w '%{http_code}' -A "$ua" https://domain.at/)"
done
```

- [ ] Alle vier Retrieval-Bots liefern `200`. Bei `403`/`503` **zuerst in Cloudflare**
      (Security → Bots) nachsehen — „Bot Fight Mode" und die verwaltete AI-Scraper-Regel blocken
      vor der robots.txt, und die Seite ist dann in ChatGPT/Perplexity schlicht nicht zitierbar.
      Derselbe Mechanismus, der in [lighthouse-check](../lighthouse-check/description.md) den
      Score verfälscht.
- [ ] `curl -s https://domain.at/robots.txt` — **eine** Quelle (entweder `next-sitemap` oder
      `app/robots.ts`, nie beides), Retrieval-Bots nicht per `Disallow` ausgesperrt, und die
      `Content-Signal`-Zeile entspricht der **dokumentierten Kundenentscheidung** zu
      `ai-train` (nicht dem Default, der zufällig übrig geblieben ist).
- [ ] Falls im Projekt vorhanden: `/llms.txt` liefert `200` mit kuratiertem Inhalt (keine
      Entwürfe, keine Dubletten), pro Locale eine eigene Datei; die verlinkten `.md`-Routen
      antworten mit `Content-Type: text/markdown` **und** `Vary: Accept`.
- [ ] Falls im Projekt vorhanden: Markdown-Vorschau einer Landingpage im Admin gegenlesen —
      leerer oder halber Text heißt, dass Blocks ohne `toMarkdown`-Eintrag ausgeliefert werden.
- [ ] JSON-LD gegen zwei echte URLs geprüft (**Rich Results Test** für die Typen mit Rich
      Result, **Schema Markup Validator** für den Rest): `Organization`/`LocalBusiness` mit
      `sameAs` und Adresse deckungsgleich zum Impressum, `@id`-Verweise lösen auf, `inLanguage`
      pro Locale, `dateModified` passt zum sichtbaren Datum, kein doppeltes `Organization`-Objekt
      aus Layout **und** Block. FAQ-Markup darf bleiben, liefert seit 05/2026 aber kein Rich
      Result mehr — falls dem Kunden das mal verkauft wurde, jetzt sagen.
- [ ] Bei Jobs-/Stellen-Collections: `JobPosting` hat `validThrough`, und **abgelaufene oder
      besetzte Stellen sind aus Seite, Sitemap und Schema raus** — weiter ausgelieferte
      Alt-Anzeigen sind einer der wenigen Fälle mit manueller Maßnahme.
- [ ] GA4-Kanalgruppe für AI-Quellen (`openai`, `chatgpt`, `perplexity`, `gemini`, `claude`,
      `copilot`) steht **vor** dem Launch — rückwirkend lässt sie sich nicht anlegen. Dem Kunden
      dabei sagen, dass 35–70 % der AI-Klicks ohne Referrer als „Direct" ankommen.

---

## Todo 7: Secrets & Logs — Exposure-Check

[security-check §4](../security-check/description.md#4-environment-variables-absichern) und
[§11](../security-check/description.md#11-logging--error-handling) sind Guidance für die
**Entwicklung** (nicht committen, Fehler nicht an den Client leaken). Hier geht es um die
**Verifikation gegen die live laufende Produktions-URL** — sicherstellen, dass davon auch
wirklich nichts durchgerutscht ist:

- [ ] `.env`-Dateien nicht öffentlich erreichbar (falscher `public/`-Pfad oder
      Reverse-Proxy-Fehlkonfiguration):
      ```bash
      curl -sI https://domain.at/.env
      curl -sI https://domain.at/.env.local
      curl -sI https://domain.at/.env.production
      ```
      Erwartet: **`404`** bei jedem Aufruf, nie `200`.
- [ ] `.git`-Verzeichnis nicht erreichbar (relevant, falls je per Datei-Copy statt
      Build-Artefakt deployed wurde):
      ```bash
      curl -sI https://domain.at/.git/config
      ```
      Erwartet: `404`.
- [ ] Source Maps in Produktion deaktiviert (Next.js-Default) oder, falls bewusst aktiv, ohne
      Secrets/interne Pfade im gemappten Code:
      ```bash
      curl -sI https://domain.at/_next/static/chunks/main.js.map
      ```
      Erwartet bei Default-Konfiguration: `404`.
- [ ] `NODE_ENV=production` gesetzt (siehe [security-check
      §13](../security-check/description.md#13-deployment-checkliste-dokploy--hetzner)) — eine
      API-Route mit ungültigem Payload liefert die generische Fehlermeldung, **keinen** Next.js
      Dev-Overlay-Stack-Trace, keinen Env-Dump, keine internen Dateipfade:
      ```bash
      curl -s https://domain.at/api/irgendein-endpoint -X POST -d '{}' -H 'Content-Type: application/json'
      ```
- [ ] Keine vergessenen Debug-/Log-Endpoints öffentlich erreichbar (`/api/debug`, `/api/logs`
      o. Ä.):
      ```bash
      grep -rn "app/api" src --include="route.ts" | grep -iE "debug|log[s]?/"
      ```
      Jeden Treffer einzeln gegen die Produktions-URL aufrufen und prüfen, dass er nicht ohne
      Auth erreichbar ist.
- [ ] `X-Powered-By`-Header deaktiviert, kein unnötiges internes Detail im Response-Header:
      ```js
      // next.config.js
      module.exports = { poweredByHeader: false }
      ```
- [ ] Bei Repo-Übergabe oder wenn das Repository öffentlich/für den Kunden sichtbar wird: Git-
      **Historie**, nicht nur den aktuellen Stand, auf versehentlich committete Secrets scannen
      — ein Secret, das mal committet und später wieder entfernt wurde, steht trotzdem noch in
      der Historie:
      ```bash
      npx -y gitleaks detect --source . -v
      ```

---

## Todo 8: Geplantes Veröffentlichen — läuft die Queue wirklich?

Jede Collection mit `versions.drafts.schedulePublish: true` zeigt im Admin „Veröffentlichung
planen". Das legt nur einen Job in `payload-jobs` an. Ob jemand ihn zum Termin ausführt, prüft
Payload nicht: Ohne Runner bleibt der Beitrag Entwurf, ohne Fehler, ohne Log, und der Termin
verstreicht. Bei DAWI ging so am 01.12.2026 um 12:00 ein Beitrag nicht online — und die Termine
davor waren ebenfalls nie gelaufen: der vom 01.09. blieb Entwurf, der vom 01.11. wurde am Tag
darauf von Hand veröffentlicht. Hintergrund, Runner-Varianten und Betrieb in
[jobs-queue](../jobs-queue/description.md); hier geht es um die **Abnahme gegen die Produktion**.

Nur nötig, wenn im Projekt `schedulePublish` aktiv ist (`grep -rn "schedulePublish" src/`).

- [ ] **Runner festgelegt und im Repo bzw. in Dokploy nachweisbar:** Dokploy Schedule Job
      ([jobs-queue §2](../jobs-queue/description.md)) oder Runner im App-Prozess
      ([jobs-queue §2a](../jobs-queue/description.md)). „Das macht Payload schon" gibt es nicht.
- [ ] **Ein echter Termin auf der Produktions-URL:** einen vollständigen Testbeitrag (alle
      Pflichtfelder gefüllt, Titel mit „[TEST]", nirgends verlinkt) anlegen, im Admin unter
      *Veröffentlichen → Veröffentlichung planen* auf **in 3–5 Minuten** setzen und abwarten.
      Erwartet nach Termin plus Takt des Runners: Status `published`, die Detailseite liefert
      `200`, der Beitrag steht **ohne weiteres Zutun** in der Übersichtsseite (das beweist, dass
      `revalidatePath` im Job-Lauf gegriffen hat) und der Job ist aus `payload-jobs` verschwunden.
      Danach den Testbeitrag löschen.
- [ ] **Queue enthält keine Altlasten:** keine überfälligen Jobs ohne Versuch, keine mit
      `hasError`. Beides heißt, dass der Runner fehlt oder ein Termin still gescheitert ist:
      ```js
      // mongosh
      db.getCollection('payload-jobs').find(
        { completedAt: null, $or: [{ waitUntil: { $lt: new Date() } }, { hasError: true }] },
        { taskSlug: 1, waitUntil: 1, totalTried: 1, hasError: 1 },
      )
      ```
      ```sql
      -- Postgres
      select task_slug, wait_until, total_tried, has_error from payload_jobs
      where completed_at is null and (wait_until < now() or has_error);
      ```
- [ ] **Redaktion ist informiert:** Ein Termin gilt nur für **vollständige** Entwürfe — ist beim
      Termin ein Pflichtfeld leer, scheitert der Job einmal und lautlos, das Dokument bleibt
      Entwurf. Und: Online geht es erst mit dem nächsten Takt des Runners, nicht auf die Sekunde.

---

## Todo 9: Rundgang

- [ ] `curl -I https://domain.at` — HTTPS aktiv, Security-Header vorhanden (siehe
      [security-check](../security-check/description.md)).
- [ ] Eigene, gebrandete 404-Seite — nicht Next.js-Default.
- [ ] Payload-Admin: Default-Passwort geändert (siehe
      [security-check §13](../security-check/description.md)).
- [ ] **Keine Template-Reste im Admin**: kein „Welcome to your dashboard"-Block, kein
      Payload-Branding im Browser-Tab, keine Demo-Inhalte und Demo-Benutzer; die Login-Seite
      trägt den eigenen Text (Marke + Support-Adresse), nicht den des Templates,
      siehe [payload-start Todo 5](../payload-start/description.md).
- [ ] **Seed-Route ist weg, nicht nur der Link:**
      `curl -s -o /dev/null -w '%{http_code}' https://domain.at/next/seed` liefert `404`. Der
      Endpoint legt Demo-Inhalte an und räumt dafür Collections auf — in einem laufenden
      Kundenprojekt ist das ein Knopf, der Redaktionsarbeit löscht.
- [ ] [lighthouse-check](../lighthouse-check/description.md)-Gate bestanden (SEO-Score darin
      ist die Kurzform von Todo 6, ersetzt es aber nicht).

---

## Checkliste

- [ ] `/api/health` liegt im Root-`app`-Baum, prüft DB-Erreichbarkeit, sendet `no-store`, ist
      in Dokploy als Health Check Path eingetragen — plus externer Uptime-Monitor.
- [ ] `/api/health` meldet den laufenden Commit (`commit` ist ein Hash, nicht `null`) und ist
      in Package Checker als Live URL des Repos eingetragen.
- [ ] `/api/health` liefert `checks` (mindestens `email`, `payloadSecret`, `serverActionsKey`,
      bei S3 `storage`) — alle `true`, keine Werte im Klartext; in Package Checker zeigt die
      Repo-Seite unter **Configuration** nichts Rotes.
- [ ] SMTP-Kurzcheck aus Todo 2 frisch gegen die Produktions-URL durchgespielt.
- [ ] Cookie-Banner blockt Tracking bis zur Zustimmung, Footer-Button funktioniert, Kontrast
      geprüft, SalesViewer-Sonderfall entschieden.
- [ ] Impressum und Datenschutz erreichbar, verlinkt, für alle Locales vorhanden und inhaltlich
      deckungsgleich mit dem echten Tracking-/Formular-/Hosting-Setup.
- [ ] Bewerbungs-/Formular-Uploads liegen in einer eigenen, zugriffsgeschützten Collection
      (nie `media`), Bucket privat bei S3/R2, fremde URL ohne Login gegengeprüft.
- [ ] Formulare mit personenbezogenen Daten haben eine nicht vorausgewählte, serverseitig
      geprüfte DSGVO-Einwilligungs-Checkbox mit Link auf die Datenschutzerklärung.
- [ ] Barrierefreiheits-Tastaturrundgang aus Todo 5 gemacht, inklusive Pfeiltasten-Navigation
      in zusammengesetzten Widgets und Cookie-Banner.
- [ ] SEO-Stichprobe aus Todo 6 geprüft: Meta-Titel/-Description individuell, OG-Bild populiert,
      `/admin/seo-check`-Findings abgearbeitet.
- [ ] Sitemap in beide Richtungen abgeglichen: keine Collection mit `[slug]`-Route fehlt, keine
      Sitemap-Route/`revalidateTag` verweist noch auf eine gelöschte oder umbenannte Collection.
- [ ] AI-Search-Zugang aus Todo 6 geprüft: `OAI-SearchBot`/`Claude-SearchBot`/`PerplexityBot`/
      `ChatGPT-User` bekommen `200` (nicht am Cloudflare-Edge geblockt), `Content-Signal`
      entspricht der Kundenentscheidung, `/llms.txt` und `.md`-Routen antworten korrekt.
- [ ] `/home` leitet per `301` auf `/` weiter (nicht nur Canonical), für alle Locales; kein
      interner bzw. Rich-Text-Link zeigt noch aktiv auf `/home`.
- [ ] Bei Relaunch/Migration: alte URLs vor Abbau der Altsite gesichert, gezielt (nicht auf `/`)
      per `301` weitergeleitet, stichprobenartig mit `curl -I` gegengeprüft, kein 404 vergessen.
- [ ] Secrets & Logs aus Todo 7 gegen die Produktions-URL geprüft: `.env`/`.git`/Source Maps
      nicht erreichbar, keine Stack-Traces/Env-Dumps in Fehler-Responses, keine offenen
      Debug-Endpoints, Git-Historie bei Repo-Übergabe gescannt.
- [ ] Admin ist übergabefertig: keine Template-Reste, Seed-Route entfernt (404), eigenes
      Favicon und Titel-Suffix, eigener Login-Text statt des Template-Hinweises,
      Demo-Inhalte und Demo-Benutzer gelöscht.
- [ ] Geplantes Veröffentlichen aus Todo 8 mit einem echten Termin auf der Produktions-URL
      durchgespielt: Dokument kommt von selbst online, Listen aktualisieren sich, `payload-jobs`
      enthält keine überfälligen oder fehlgeschlagenen Einträge.
- [ ] Rundgang aus Todo 9 abgehakt.
