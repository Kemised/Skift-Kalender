# Skiftkalenderen som app på Android (web-app)

Denne mappen er hele appen. Legg alle filene på en nettside, så kan du installere den fra Chrome.
Den får eget ikon, åpnes i eget vindu og virker uten nett. Dataene dine ligger bare på telefonen,
og ingenting sendes til nettsiden.

## Filene
- `index.html`: selve kalenderen (samme fil som «Nexans 5-skift kalender_v0.52.html»)
- `manifest.webmanifest`: navn, farge og ikoner for appen
- `sw.js`: gjør at appen virker uten nett
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`: app-ikonene

## Legg den ut gratis på GitHub Pages
1. Lag en gratis konto på github.com, hvis du ikke har en.
2. Trykk **+** og **New repository**. Gi den navnet `skiftplan`, velg **Public**, og trykk **Create repository**.
3. Trykk **uploading an existing file**, velg alle filene i denne mappen, og trykk **Commit changes**.
4. Gå til **Settings**, så **Pages**. Under **Build and deployment** velger du **Deploy from a branch**, så **main** og **/ (root)**, og trykker **Save**.
5. Etter et par minutter ligger appen på `https://BRUKERNAVNET-DITT.github.io/skiftplan/`.

## Installer på telefonen
1. Åpne adressen i Chrome.
2. Trykk **⋮** og **Installer app** (eller **Legg til på startskjermen**).

## Flytt dataene dine over
Appen har sin egen lagring, atskilt fra HTML-filen du har brukt til nå.
1. I den gamle kalenderen: Meny, **💾 Lagre sikkerhetskopi**.
2. I appen: Meny, **📂 Hent sikkerhetskopi**, og velg filen.

## Ny versjon
Last opp den nye `index.html` til samme sted på GitHub (**Add file**, **Upload files**). Appen henter
den neste gang den åpnes med nett.

## Godt å vite
- Nettsiden er offentlig, men den inneholder bare selve kalenderen. Notater, fridager og timer ligger bare på telefonen.
- Ta sikkerhetskopi av og til. Hvis du avinstallerer appen eller tømmer data for Chrome, forsvinner dataene.
- Senere kan samme nettside pakkes som Play Store-app med verktøyet PWABuilder (pwabuilder.com).
