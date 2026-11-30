# Tracking und Cookie Banner

Diese Datei beschreibt, wie in diesem Projekt `GTM`, allgemeines Tracking und der Cookie-Banner aktuell umgesetzt sind.

## Hausstandard: Google und SalesViewer erst nach Zustimmung

**Ohne Klick im Banner geht keine Anfrage an Google, Meta oder SalesViewer raus.** Das passiert
nicht von selbst, nur weil die Skripte beim `ConsentManagerProvider` registriert sind.

### Falle: die Google-Helper laden trotzdem sofort

Gefunden im November 2026 an einer Live-Seite (Next.js 16.4, `@c15t/nextjs` 1.8.6,
`@c15t/scripts` 1.0.1), in 28 Lighthouse-Läufen ohne Banner-Klick:

- `gtm.js` (~124 KB) und `gtag/js` (~185 KB) wurden geladen.
- GA4 bekam `page_view` mit `gcs=G100` (Zustimmung verweigert), samt IP-Adresse.
- Ein direkt im Layout eingebundenes SalesViewer-Skript lief ganz am Banner vorbei.

Ursache: `googleTagManager()` und `gtag()` setzen **`alwaysLoad: true`** (Google Consent Mode,
Variante „Advanced“). `category` entscheidet dann nicht mehr, **ob** geladen wird. In 1.x hilft
auch `script: { alwaysLoad: false }` nicht, der Helper überschreibt das wieder.

### Lösung (c15t 1.x, getestet)

Das Ergebnis des Helpers überschreiben, also **nach** dem Aufruf:

```ts
type TrackingScript = ReturnType<typeof gtag>

function onlyAfterConsent(script: TrackingScript, category = script.category): TrackingScript {
  return {
    ...script,
    category,
    alwaysLoad: false,
    onDelete: (info) => {
      script.onDelete?.(info)
      // Widerruf: bereits ausgeführter Code hört erst mit einer frischen Seite auf.
      // Verzögert, damit c15t die neue Auswahl vorher speichert.
      setTimeout(() => window.location.reload(), 0)
    },
  }
}

/** Embed-Snippet des Anbieters, unverändert bis auf die ID. */
function salesViewer(id: string): TrackingScript {
  return {
    id: 'salesviewer',
    category: 'marketing',
    textContent: `(function(w,d,s,l,i){
  var g=w[l] ? '&s='+w[l]:'', f=d.getElementsByTagName(s)[0], j=d.createElement(s);
  j.async=true,j.src='https://svrdntfctn.com/stm.js?id='+i+g;
  j.referrerPolicy='no-referrer-when-downgrade';
  f.parentNode.insertBefore(j,f);
})(window,document,'script','name',${JSON.stringify(id)});`,
  }
}

function buildScripts({ gtmId, ga4Id, metaPixelId, salesViewerId }: TrackingIds) {
  const scripts: TrackingScript[] = []
  if (gtmId)
    scripts.push(
      onlyAfterConsent(googleTagManager({ id: gtmId }), { or: ['measurement', 'marketing'] }),
    )
  if (ga4Id) scripts.push(onlyAfterConsent(gtag({ id: ga4Id, category: 'measurement' })))
  if (metaPixelId) scripts.push(onlyAfterConsent(metaPixel({ pixelId: metaPixelId })))
  if (salesViewerId) scripts.push(onlyAfterConsent(salesViewer(salesViewerId)))
  return scripts.length ? { scripts } : {}
}
```

Das `<Script id="salesviewer-script">` im Layout dabei **entfernen**, sonst lädt es weiter ohne
Zustimmung.

| Dienst | Kategorie |
| --- | --- |
| GTM | `{ or: ['measurement', 'marketing'] }` (nur Analytics im Container: `'measurement'`) |
| GA4 direkt | `measurement` |
| Meta Pixel, Google Ads, SalesViewer | `marketing` |

⚠️ `category` beim GTM **muss** gesetzt werden: der Helper liefert `necessary`, und das ist immer
erlaubt.

### Neuere Versionen (nur im Paketcode nachgelesen, nicht getestet)

- **2.x** (`@c15t/scripts` 2.3.0): ebenfalls `alwaysLoad: true`, derselbe Wrapper passt.
- **3.x** (`@c15t/integrations` 3.3.0): es gibt eine offizielle Option, kein Wrapper nötig.
  Standard bleibt `'always'`.

  ```ts
  googleTagManager({ id: gtmId, loadMode: 'after-consent' }) // Kategorie: measurement oder marketing
  gtag({ id: ga4Id, category: 'measurement', loadMode: 'after-consent' })
  ```

- Ab 2.x lädt c15t beim Widerruf selbst neu (`reloadOnConsentRevoked`, Standard `true`). Das
  `onDelete` mit `reload()` aus dem Wrapper dann weglassen. In 1.8.6 fehlt das, dort braucht es ihn.

### Folgen, die man dem Kunden sagen muss

- Von Besuchern ohne Zustimmung kommen keine cookielosen Pings mehr, Google kann deren
  Conversions nicht mehr modellieren. Die Zahlen in GA4/Ads sinken.
- Tags im GTM-Container, die nicht von Google sind (Custom HTML), richten sich nicht nach dem
  Consent Mode. Mit der `or`-Bedingung braucht jedes davon eine eigene Consent-Prüfung im
  Container.
- Der Banner-Text darf nicht „Durch die Nutzung unserer Website erklären Sie sich einverstanden“
  sagen. Das passt nicht zu Opt-in.
- Eingebettete Dienste mit eigenem Tracking (YouTube, Newsroom-Widgets) laufen an `scripts`
  vorbei und müssen separat geprüft werden.

### Abnahme

Im Production-Build, Netzwerk-Tab mit Filter auf `google|svrdntfctn|facebook`, Tracker-Anfragen
im automatisierten Test lokal beantworten, damit keine Testdaten rausgehen:

| Fall | Erwartung |
| --- | --- |
| Keine Auswahl, mehrere Seiten | keine Anfrage, `window.gtag` ist `undefined` |
| Alle ablehnen, auch nach Neuladen | keine Anfrage |
| Alle akzeptieren | GTM, gtag, Pixel, SalesViewer laden ohne Neuladen; beim nächsten Besuch sofort |
| Nur `measurement` | GTM und gtag, kein Pixel, kein SalesViewer, `ad_storage: denied` |
| Nur `marketing` | GTM, Pixel, SalesViewer, kein direktes gtag, `analytics_storage: denied` |
| Widerruf | genau ein Neuladen, danach keine Anfrage |

## Zuerst: die Komponentennamen haben sich geändert (c15t v2)

Diese Datei beschreibt einen Stand mit `CookieBanner` und
`ConsentManagerDialog`. Ab **`@c15t/nextjs` 2.x** heißen sie anders. Gemessen an
frechinger (23.09.2026, `@c15t/nextjs` 2.2.1):

| Bis v1 | Ab v2 |
| --- | --- |
| `CookieBanner` | **`ConsentBanner`** |
| `ConsentManagerDialog` | **`ConsentDialog`** |
| eigener Button + `setIsPrivacyDialogOpen` + DOM-Selektor-Rückfall | **`ConsentDialogLink`** aus `@c15t/nextjs/components/consent-dialog-link` |
| `options.i18n.translations` | **`options.i18n.messages`** (plus `locale`, `detectBrowserLanguage`) |

→ Den Footer-Button nicht mehr selbst bauen. `ConsentDialogLink` ist unstyled
und nimmt `asChild`, passt sich also in vorhandenes Markup ein:

```tsx
<ConsentDialogLink asChild>
  <button type="button" className="uppercase">Cookies</button>
</ConsentDialogLink>
```

→ **Die Doku liegt im Paket.** `node_modules/@c15t/nextjs/docs/README.md` ist
der Index, darunter `frameworks/next/…` und `integrations/…`. Vor jedem Umbau
dort nachlesen statt aus dem Gedächtnis — die Namen haben sich schon einmal
geändert.

## Falle: Deutsch ist nicht dabei

`@c15t/translations` exportiert nur `.`, `./all` und `./en` — **ein einzelnes
Deutsch gibt es nicht**. Ohne eigene Strings passiert Folgendes: Titel und
Beschreibung stehen deutsch da (weil man sie überschrieben hat), die Buttons
aber auf Englisch — „Accept All", „Reject All", „Customize". Das fällt in keinem
Typecheck auf, nur im Screenshot.

`./all` wäre der naheliegende Ausweg und bündelt 30+ Sprachen in eine
einsprachige Seite. Für ein deutsches Projekt ist es weniger, die eigenen
Strings mitzugeben:

```ts
i18n: {
  locale: 'de',
  detectBrowserLanguage: false,
  messages: {
    de: {
      common: { acceptAll: 'Alle akzeptieren', rejectAll: 'Alle ablehnen',
                customize: 'Einstellungen', save: 'Auswahl speichern',
                close: 'Schließen', securedBy: 'Abgesichert durch' },
      cookieBanner: { title: …, description: … },
      consentManagerDialog: { title: …, description: … },
      consentTypes: { necessary: {…}, measurement: {…}, marketing: {…} },
      legalLinks: { privacyPolicy: …, cookiePolicy: …, termsOfService: … },
    },
  },
}
```

Die vollständige Schlüsselliste steht in der `en.cjs` des Pakets unter
`dist/translations` — kommt später ein Schlüssel dazu, erscheint er als
englischer Text.

## `hideBranding` nicht vergessen

Ohne das Prop klebt ein „Secured by c15t" auf der Seite des Kunden. Gehört an
**beide** Komponenten:

```tsx
<ConsentBanner hideBranding />
<ConsentDialog hideBranding />
```

## Kategorien: nur was wirklich vorkommt

Diese Datei listet fünf Kategorien. Das stammt aus einem Projekt mit
entsprechend vielen Diensten. c15t zeigt nur an, was in `consentCategories`
steht — eine Kategorie, die nichts steuert, ist für den Besucher Rauschen und
für den Betreiber eine Behauptung, die er nicht einlösen kann.

Für eine Seite mit GTM und Pixel reichen `['necessary', 'measurement',
'marketing']`. `necessary` ist ohnehin immer dabei.

## Überblick

Die Consent- und Tracking-Logik ist zentral in `src/providers/index.tsx` und `src/lib/tracking/push.ts` aufgebaut:

- `c15t` ist der Consent-Manager und steuert den Cookie-Banner sowie den Privacy-Dialog.
- Externe Tracking-Skripte werden im `ConsentManagerProvider` registriert.
- Eigene Tracking-Events laufen zentral über `pushTrackingEvent(...)`.
- Tracking-Events werden nur gesendet, wenn Marketing-Consent vorhanden ist.

## Cookie Banner und Consent Manager

Die Basis liegt in `src/providers/index.tsx`.

Dort wird der komplette App-Tree mit `ConsentManagerProvider` umschlossen. Der Provider ist aktuell so konfiguriert:

- `mode: 'offline'`
- `ignoreGeoLocation: true`
- definierte Kategorien:
  - `necessary`
  - `marketing`
  - `measurement`
  - `experience`
  - `functionality`

Zusätzlich werden dort auch die Texte und das UI-Theming für folgende Komponenten gesetzt:

- `CookieBanner`
- `ConsentManagerDialog`

Das bedeutet:

- Der erste Banner wird global über den Provider eingebunden.
- Das Detail-Modal zum nachträglichen Anpassen der Einwilligung ist ebenfalls global vorhanden.
- Styling und Texte liegen zentral an einer Stelle.

## Wo der Cookie-Dialog geöffnet wird

Im Footer gibt es einen eigenen Einstiegspunkt für die Cookie-Einstellungen:

- `src/Footer/FooterClient.tsx`
- `src/components/CookieBanner/CookieButton.tsx`

`CookieButton` nutzt `useConsentManager()` von `@c15t/nextjs` und öffnet den Dialog über:

```ts
consentManager.setIsPrivacyDialogOpen(true);
```

Falls diese API nicht verfügbar ist, gibt es einen Fallback, der den Customize-Button des Banners per DOM-Selektor klickt.

## Einbindung von GTM, GA4 und Meta Pixel

Die externen Tracking-Skripte werden in `src/providers/index.tsx` über `buildScripts()` vorbereitet.

Verwendete Environment-Variablen:

- `NEXT_PUBLIC_GTM_ID`
- `NEXT_PUBLIC_META_PIXEL_ID`
- `NEXT_PUBLIC_GA4_MEASUREMENT_ID`
- `NEXT_PUBLIC_GOOGLE_TAG_ID` (`GT-…`)
- `NEXT_PUBLIC_GOOGLE_ADS_ID` (`AW-…`)

⚠️ Diese Variablen **nicht** im Client-Component aus `process.env` lesen — siehe „Falle: IDs kommen
im Live-Build nicht an“ weiter unten.

Wenn die jeweiligen Variablen vorhanden sind, werden folgende Skripte registriert:

- `googleTagManager({ id: gtmId })`
- `metaPixel({ pixelId: metaPixelId })`
- `gtag({ id: ga4Id, category: 'measurement' })`

Wichtig:

- Die Skripte werden nicht manuell im Layout eingebunden.
- Sie werden dem `ConsentManagerProvider` über `options.scripts` übergeben.
- Dadurch ist die Script-Verwaltung an den Consent-Manager gekoppelt. Für die Google-Helper reicht
  das **nicht**, siehe „Hausstandard: Google und SalesViewer erst nach Zustimmung“.

## Falle: IDs kommen im Live-Build nicht an

Gefunden an neurauter-versichert.at (Next.js 16.3, `@c15t/nextjs` 2.2, Dokploy, Secrets aus
Infisical). `NEXT_PUBLIC_GTM_ID` und `NEXT_PUBLIC_META_PIXEL_ID` standen korrekt in Infisical/prod,
der Banner funktionierte, aber auch nach „Alle akzeptieren“ lud weder `gtm.js` noch `fbevents.js`.
Kein Fehler, keine Warnung.

### Ursache

Der Build lief zweistufig (`--experimental-build-mode generate-env` → `compile`, siehe
`payload-start` und `static-rendering`). Dabei wird `process.env.NEXT_PUBLIC_*` im Client-Bundle
nicht durch den Wert ersetzt, sondern durch eine Laufzeit-Abfrage auf `window`:

```js
r = window.NEXT_PUBLIC_GTM_ID, a = window.NEXT_PUBLIC_META_PIXEL_ID
```

Diese Globals setzt niemand, also ist `buildScripts()` leer und c15t registriert kein einziges
Skript. Variablen, die beim Build gar nicht da waren (z. B. GA4), bleiben als `process.env.X`
stehen und sind im Browser ebenfalls leer.

Prüfen, ohne Consent zu klicken:

```js
// Browser-Konsole auf der Live-Seite
window.NEXT_PUBLIC_GTM_ID // undefined => Tracking lädt nie
```

oder die Chunks nach der ID durchsuchen (`curl` auf die `/_next/static/chunks/*.js` aus dem HTML,
`grep GTM-`). Taucht nur `NEXT_PUBLIC_GTM_ID` als Name auf und nie `GTM-…`, ist es dieser Fall.

### Lösung: IDs zur Laufzeit auf dem Server lesen

Die Tracking-IDs nicht im Client-Component aus `process.env` lesen, sondern in einer
Server-Komponente (Providers bzw. Layout) und als Prop an den Client-Provider geben. Das
funktioniert unabhängig vom Build-Modus, und eine geänderte ID braucht nur einen Container-Neustart
statt eines Rebuilds.

```tsx
// src/providers/index.tsx — Server Component, kein 'use client'
const getTrackingIds = () => ({
  gtmId: process.env.NEXT_PUBLIC_GTM_ID,
  ga4Id: process.env.NEXT_PUBLIC_GA4_MEASUREMENT_ID,
  googleTagId: process.env.NEXT_PUBLIC_GOOGLE_TAG_ID,
  googleAdsId: process.env.NEXT_PUBLIC_GOOGLE_ADS_ID,
  metaPixelId: process.env.NEXT_PUBLIC_META_PIXEL_ID,
})

export const Providers = ({ children }: { children: React.ReactNode }) => (
  <TrackingProvider ids={getTrackingIds()}>{children}</TrackingProvider>
)
```

```tsx
// TrackingProvider.tsx — 'use client'
export const TrackingProvider = ({ children, ids }: { children: React.ReactNode; ids: TrackingIds }) => (
  <ConsentManagerProvider options={{ /* … */ scripts: buildScripts(ids) }}>
```

Die IDs sind öffentlich (stehen ohnehin im ausgelieferten HTML), sie als Prop zu serialisieren ist
unkritisch. Den `NEXT_PUBLIC_`-Präfix trotzdem behalten, damit bestehende Infisical-/Dokploy-Einträge
weiter passen.

## Mehrere Google-Tags (GA4, `GT-…`, Google Ads `AW-…`)

c15t vergibt die Script-ID aus dem Vendor-Namen. Jeder `gtag(...)`-Aufruf heißt damit `gtag` —
registriert man GA4, einen Google-Tag und Google Ads nebeneinander, überschreiben sie sich
gegenseitig. Jedem Aufruf eine eigene ID über `script.id` geben:

```ts
const add = (id: string, category: 'measurement' | 'marketing', scriptId: string) =>
  scripts.push(onlyAfterConsent(gtag({ id, category, script: { id: scriptId } })))

if (ga4Id) add(ga4Id, 'measurement', 'gtag-ga4')
if (googleTagId) add(googleTagId, 'marketing', 'gtag-google-tag')
if (googleAdsId) add(googleAdsId, 'marketing', 'gtag-google-ads')
```

Kategorien: GA4 → `measurement`, `GT-…`/`AW-…` (Ads, Conversions) → `marketing`.

Vorher mit dem Kunden bzw. der Agentur klären, ob diese Tags schon **im GTM-Container** angelegt
sind. Wenn ja, nur `NEXT_PUBLIC_GTM_ID` setzen — sonst wird doppelt gemessen. Die direkte
gtag-Einbindung ist für den Fall, dass die IDs ohne GTM-Pflege geliefert werden.

Erkennbar im Netzwerk-Tab: zwei `g/collect`-Anfragen mit `en=page_view` und derselben `tid` pro
Seitenaufruf. So gesehen in 22 von 28 Läufen auf einer Seite mit GTM **und** direktem GA4 (der
Container selbst wurde nicht eingesehen).

## Wie das allgemeine Event-Tracking funktioniert

Die zentrale Event-Pipeline liegt in `src/lib/tracking/push.ts`.

Die wichtigste Funktion ist:

```ts
pushTrackingEvent(eventName, eventData?)
```

Diese Funktion übernimmt drei Aufgaben:

1. Prüfen, ob Marketing-Consent vorhanden ist.
2. Das Event an die angebundenen Tracking-Systeme weiterreichen.
3. Optional Debug-Logs ausgeben.

## Consent-Prüfung vor jedem Tracking

Bevor ein Event gesendet wird, wird über `getMarketingConsent()` geprüft, ob Tracking erlaubt ist.

Die Prüfung ist absichtlich robust aufgebaut und liest Consent aus mehreren möglichen Quellen:

- `window.c15tStore.getState()`
- `window.c15t.hasConsent('marketing')`
- `window.c15t.has('marketing')`
- `window.c15t.preferences`
- `localStorage` mit c15t-bezogenen Keys
- Cookie-Fallbacks

Zusätzlich wird ein interner Cache `cachedMarketingConsent` verwendet, der über `initConsentCache()` gepflegt wird. Dabei wird auf Consent-Änderungen reagiert, damit nach einer nachträglichen Zustimmung direkt getrackt werden kann.

## Wohin Events gesendet werden

Wenn Consent vorhanden ist, schreibt `pushTrackingEvent(...)` das Event in mehrere Targets:

### 1. `dataLayer`

Für GTM wird immer in das globale `dataLayer` gepusht:

```ts
w.dataLayer.push({ event: eventName, ...eventData });
```

Damit kann GTM die Custom Events direkt verarbeiten.

### 2. `gtag`

Falls `gtag` vorhanden ist, wird zusätzlich gesendet an:

```ts
w.gtag("event", eventName, eventData ?? {});
```

Das ist relevant für GA4.

### 3. `fbq`

Falls Meta Pixel geladen ist, wird zusätzlich gesendet an:

```ts
fbq("trackCustom", eventName, eventData);
```

Ohne Payload wird entsprechend nur der Event-Name gesendet.

## Debugging für Tracking

In `src/lib/tracking/push.ts` gibt es einen Debug-Modus.

Debug ist aktiv, wenn eine der folgenden Bedingungen erfüllt ist:

- URL enthält `?tracking_debug=1`
- `localStorage.setItem('tracking_debug', 'true')`
- `NODE_ENV === 'development'`
- `NEXT_PUBLIC_TRACKING_DEBUG === 'true'`

Dann werden in der Konsole Informationen geloggt:

- ob ein Event wegen fehlendem Consent übersprungen wurde
- ob `dataLayer`, `gtag` und `fbq` tatsächlich angesprochen wurden

## Zentrale Event-Namen

Die Event-Namen sind zentral definiert in:

- `src/lib/tracking/events.ts`

Aktuell gibt es dort zwei Gruppen:

- `pageview`
- `click`

Beispiele:

- `pageview_home`
- `pageview_jobs`
- `anruf`
- `mail_gesendet`
- `kontaktformular_gesendet`

Der Vorteil davon ist, dass Event-Namen nicht an vielen Stellen im Code hart codiert werden.

## Pageview-Tracking

Für Seitenaufrufe gibt es die Komponente:

- `src/components/MetaPixel/PageViewTracker.tsx`

Sie bekommt einen `eventName` und sendet den Pageview genau einmal, sobald Consent vorhanden ist.

Wichtig an der Umsetzung:

- Wenn beim ersten Render noch kein Consent vorliegt, wird noch nichts gesendet.
- Sobald der User später Marketing erlaubt, reagiert `onConsentChange(...)` und der Pageview kann doch noch gesendet werden.
- Über `useRef` wird verhindert, dass derselbe Pageview mehrfach gepusht wird.

Verwendung aktuell zum Beispiel in:

- `src/app/(frontend)/[locale]/[slug]/page.tsx`
- `src/app/(frontend)/public-relations/page.tsx`

## Klick-Tracking

Das globale Klick-Tracking sitzt in:

- `src/components/MetaPixel/TrackingClickListeners.tsx`

Diese Komponente wird im Frontend-Layout eingebunden:

- `src/app/(frontend)/[locale]/layout.tsx`

Sie registriert einen globalen Click-Listener auf `document` und erkennt aktuell unter anderem:

- Klicks auf `tel:`-Links
- Klicks auf `mailto:`-Links
- Klicks auf bestimmte Buttons anhand ihres Textes

Beispiele für gemappte Button-Texte:

- `Send it`
- `Bewerbung absenden`
- `Jetzt bewerben`

Teilweise werden dabei zusätzliche Daten mitgegeben, zum Beispiel:

- `tel`
- `email`
- `jobTitle`

Die Komponente selbst ruft am Ende immer nur die zentrale Funktion `pushTrackingEvent(...)` auf. Dadurch bleibt die Tracking-Logik von der UI getrennt.

## SalesViewer

SalesViewer wird wie die anderen Dienste über `options.scripts` registriert, Kategorie
`marketing`. Code und Begründung stehen oben unter „Hausstandard: Google und SalesViewer erst nach
Zustimmung“. In älteren Projekten steht oft noch ein `next/script` im Layout, das unabhängig vom
Consent lädt. Das beim nächsten Anfassen umstellen.

## Architektur-Vorteile der aktuellen Lösung

- Consent-Management ist zentral im Provider gebündelt.
- Event-Versand läuft über genau eine zentrale Funktion.
- UI, Consent-Handling und Event-Dispatch sind sauber getrennt.
- GTM, GA4 und Meta Pixel können parallel über dieselbe Event-Pipeline bedient werden.
- Durch zentrale Event-Konstanten bleibt das Setup wartbar.

## Kurzfassung

So ist das Setup aktuell gedacht:

1. `c15t` zeigt Banner und Consent-Dialog an.
2. GTM, GA4, Meta Pixel und SalesViewer werden über den Consent-Manager registriert und laden
   **erst nach Zustimmung** (`onlyAfterConsent`).
3. Eigene Events laufen immer über `pushTrackingEvent(...)`.
4. Ohne Marketing-Consent wird nichts an `dataLayer`, `gtag` oder `fbq` gesendet.
5. Der Footer-Button öffnet den Consent-Dialog erneut, damit Nutzer ihre Auswahl ändern können.
