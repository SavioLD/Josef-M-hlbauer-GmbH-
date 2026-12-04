# Mühlbauer Haustechnik – Karriereseite

Recruiting-Landingpage der **Josef Mühlbauer GmbH**, Landau a. d. Isar.
Ausgeschriebene Stellen: **Kundendienstmonteur (m/w/d)** und **Elektriker (m/w/d)**
– und ausschließlich diese beiden.

Aufbau: Hero → Kennzahlen-Karte → Stellen → Benefits → Ablauf → Mid-CTA →
Bewerbung → FAQ → Footer, im CI von Mühlbauer Haustechnik.

## Design

- **Hero:** tiefes Navy mit dezentem Raster und Lichtverlauf, links Titel,
  Lohn-Aussage und zwei CTAs, rechts eine Bildkarte mit Lohn-Kärtchen
  („bis 24,37 €/Std.") und Chip „Eigenes Firmenfahrzeug".
- **Kennzahlen-Karte** ragt aus dem Hero heraus: 24,37 € · 30 Tage ·
  38,5 Std. · 70+ Jahre (auf dem Handy 2 × 2).
- **Stellenkarten** mit Icon, Lohn-Tag, drei klar getrennten Blöcken
  (Aufgaben / Das setzen wir voraus / Das bringst du mit) und eigenem
  Bewerben-Button je Stelle.
- **Benefits** als ruhiges Raster mit Line-Icons, daneben die Firmen-Karte
  „Seit über 70 Jahren"; **Ablauf** in drei nummerierten Schritten.
- Schriften: **Maven Pro** (Überschriften, Schrift der Firmenwebsite) und
  **Inter** (Fließtext, Formular) – beide als Webfont, damit die
  Formularhöhen auf allen Geräten gleich sind.

## Inhalt

- `index.html` – die komplette Seite (self-contained, kein Build-Schritt nötig)
- `bilder/` – Logo und Fotos für die Hero-Bildkarte (siehe `bilder/HIER-BILDER-ABLEGEN.txt`)
- `.nojekyll` – sorgt dafür, dass GitHub Pages die Dateien 1:1 ausliefert

## Live schalten (GitHub Pages)

1. Repo-Settings → **Pages** → Source: **Deploy from a branch**, Branch: `main` / `/root`
2. Nach ein paar Minuten unter `https://saviold.github.io/Josef-M-hlbauer-GmbH-/` erreichbar

## CI

Farben und Schriften stecken **ausschließlich** im `:root`-Block ganz oben in
`index.html`. Dort einmal ändern – die ganze Seite zieht nach.

```css
--brand:#3366ff;      /* Mühlbauer-Blau (Topbar der Website) – Buttons   */
--brand-dark:#2452e0; /* Hover-Zustand                                   */
--brand-900:#003366;  /* Mühlbauer-Navy (Header der Website)             */
--brand-950:#01203f;  /* tiefes Navy für den Hero                        */
--ink:#1c2531; --ink-soft:#4a4e57;  /* Grautöne                         */
--f-display:"Maven Pro"  /* Überschriften – Schrift der Website          */
--f-body:"Inter"         /* Fließtext und Formular                       */
```

Alles direkt von **wärmepumpen-profi.de** (Mühlbauer Haustechnik) ausgelesen:
Navy und Blau aus Header/Topbar, die Grautöne und die Schrift aus dem
Theme-CSS. Das Rot der Website (`#cc0033`) ist bewusst nicht verwendet –
Vorgabe war ein blau-graues Design.

Logo: `bilder/Muehlbauer_Logo_376x116.png` – das Original von der Website,
unverändert (weiß, transparent). Deshalb sind Topbar, Hero und Footer navy wie
auf der Firmenwebsite. Es ist die größte Variante, die online liegt; ein SVG
oder ein größeres PNG vom Kunden wäre noch schärfer.

## Stellen pflegen

Beide Stellen stehen in **einer** Config (`var JOBS` im `<script>` am
Seitenende). Sie speist gleichzeitig:

- die Stellenkarten in der Sektion „Offene Stellen"
- die Stellenauswahl im Formular
- die **stellenspezifischen Screening-Fragen** (Ausbildung + Zusatzfrage)
- den Hero-Text bei `?stelle=…`
- die JobPosting-Structured-Data (inkl. Stundenlohn)
- die Lead-Table-Kachel (`webhook`)

Die Benefits sind bei beiden Stellen identisch und stehen deshalb **einmal**
in der Sektion „Warum Mühlbauer" – nicht noch einmal in jeder Stellenkarte.
Bekommt eine Stelle eigene Vorteile, `bieten:[…]` am `JOBS`-Eintrag setzen;
dann erscheint der Block „Das bieten wir dir" nur in dieser Karte.

```js
{ key:"kundendienstmonteur", title:"Kundendienstmonteur (m/w/d)", …
  ausbildung:"…",      // K.-o.-Kriterium im Block „Das setzen wir voraus"
  quali:[…],           // Antworten der Pflichtfrage Ausbildung (ok:true/false)
  zusatz:{ field, label, titel, hint, optionen:[…] },  // optionale Zusatzfrage
  webhook:"https://api-v2.lead-table.com/…" }
```

Der Block **„Das setzen wir voraus"** kommt aus `voraussetzungen(job)` und
enthält exakt die K.-o.-Kriterien, die das Screening prüft – die Anzeige
verlangt also nichts anderes als das Formular.

Inhalte 1:1 aus den Stellenprofilen des Kunden (Angebot AG0163, Seiten 3–4):
Aufgaben, Qualifikation, 22,25–24,37 €/Std., 38,5 Std./Woche und die
Benefits (bei beiden Stellen identisch).

## Bildmaterial

Fotos von der Mühlbauer-Website (wärmepumpen-profi.de). Die Originale liegen
unverändert in `bilder/website/`, daneben die Zuschnitte für die Seite:

| Datei | Quelle | verwendet für |
|-------|--------|---------------|
| `karte-waermepumpe.jpg` (800 × 572) / `karte-waermepumpe@2x.webp` (1600 × 1144) | `website/home_header_0404-2.jpg` (Wärmepumpe, Hero der Website), Ausschnitt um das Gerät | Hero-Bildkarte allgemein + `?stelle=elektriker` |
| `karte-gasheizung.jpg` (825 × 553) / `karte-gasheizung@2x.webp` (1100 × 738) | `website/oelheizungen_quer.jpg` (Wandgerät), Bildvermerk unten abgeschnitten | Hero-Bildkarte `?stelle=kundendienstmonteur` |
| – | `website/aquise_1106-1.jpg`, `website/Kontakt_Pop_Up.jpg` (Monteur) | Reserve |
| `Muehlbauer_Logo_376x116.png` | Original-Logo | Topbar, Footer |

Die Website-Originale sind niedrig aufgelöst (max. 2000 × 800, das
Heizungsfoto nur 550 × 400) und wirkten auf Retina-Bildschirmen weich. Deshalb
gibt es je Bild eine **doppelt aufgelöste `@2x.webp`**: mit dem
Super-Resolution-Netz EDSR (×2, OpenCV `dnn_superres`) hochgerechnet, leicht
nachgeschärft, als WebP gespeichert (~105 bzw. ~20 KB). Die Seite lädt sie bei
`devicePixelRatio > 1,3` oder Fensterbreite > 1500 px, sonst das normale JPG;
klappt die WebP nicht, fällt sie automatisch auf das JPG zurück. Zuordnung und
Bildausschnitt (`pos`) stehen in `index.html` unter `HERO_IMG`.

Die übrigen Website-Fotos sind nur 550 px breit oder haben die farbigen
Overlays der Website fest eingebrannt – für einen Hero ungeeignet.
Nutzungsrechte: Die Fotos stammen von der Kunden-Website; einige
Produktfotos dort tragen Hersteller-/Stock-Vermerke. Für Werbeanzeigen
die Rechte kurz mit dem Kunden klären.

## Stellen-Deeplinks für die Anzeige

Die Anzeige kann direkt auf eine Stelle verlinken. Die Seite textet dann den
Hero auf die Stelle, wählt sie im Formular vor und **überspringt den
Auswahl-Schritt** – aus 7 Schritten werden 6.

- `…/?stelle=kundendienstmonteur` (auch `kundendienst`, `kd-monteur`, `servicetechniker` …)
- `…/?stelle=elektriker` (auch `elektroinstallateur`, `elektroniker` …)

Ohne Parameter beginnt das Formular mit der Stellenauswahl.

## Vorfilterung (Screening)

Fünf Fragen, **eine pro Schritt**, davor die Stellenauswahl (entfällt beim
Deeplink), danach die Kontaktdaten.

| # | Frage | Kategorie | Erfüllt bei |
|---|-------|-----------|-------------|
| 1 | Ausbildung | Pflicht | **KD-Monteur:** Gesellenbrief Elektroinstallateur/Elektroniker **oder** Anlagenmechaniker SHK (inkl. Heizungsbauer, Gas-/Wasserinstallateur) · **Elektriker:** Gesellenbrief Elektroinstallateur/Elektroniker für Energie- und Gebäudetechnik |
| 2 | Zusatzfrage je Stelle | **optional** | **KD-Monteur:** Erfahrung im Heizungs-Kundendienst · **Elektriker:** Bereitschaft zur Weiterbildung zum Kundendienstmonteur |
| 3 | Führerschein | Pflicht | Klasse B vorhanden |
| 4 | Deutschkenntnisse | Pflicht | mindestens fließend (B2) |
| 5 | Wohnort / Anfahrt | Pflicht | bis 20 km um Landau a. d. Isar |

**Logik**

- **Pflichtfrage nicht erfüllt** → Bewerbung endet sofort. Freundlicher
  Abschlusshinweis, keine weiteren Schritte, **kein Lead an die Lead Table**.
  Es werden bewusst keine anderen Stellen angeboten.
- **Optionale Frage nicht erfüllt** → Bewerber kommt normal weiter, die
  Antwort wird übertragen und im Feld `nicht_erfuellt` markiert
  (z. B. „Weiterbildung zum Kundendienstmonteur").

Welche Antwort als „erfüllt" gilt, steht in der `JOBS`-Config (`ok:true`)
bzw. bei den gemeinsamen Fragen direkt am Radio-Input als `data-ok="1"`.
Eine gemeinsame Frage auf optional stellen: `pflicht:false` in `QUESTIONS`.

**Nicht abgefragt:** „Muttersprachler" aus dem Stellenprofil – das wäre ein
Merkmal der Herkunft (AGG). Abgefragt wird stattdessen das Sprachniveau
(„fließend" = B2 oder höher). „Kontaktfreudigkeit" steht als Profiltext in
der Stellenkarte, ist aber kein Formularkriterium.

**Kein Lebenslauf-Upload, keine Dateianhänge** – laut Projektvorgabe. Das
Stellenprofil nennt den Lebenslauf als Pflicht: Die Seite kommuniziert
deshalb ehrlich „Lebenslauf erst später" (FAQ: nach dem ersten Telefonat per
E-Mail nachreichen).

## Mobile Laufruhe

Beim Schrittwechsel passiert ausschließlich ein Klassenwechsel. Es gibt
**kein** `window.scrollTo`, **kein** `scrollIntoView`, **kein** `focus()`,
keinen Reload und keinen Hash-Sprung. Der Formularcontainer hat eine feste
Mindesthöhe (`--form-min` / `--form-min-mobile`: 516 px), die auch in der
Mobile-Query gesetzt bleibt.

Nachgemessen im Browser (Chromium, Touch-Emulation, Tippen per Koordinate
ohne automatisches Scrollen), beide Stellen, mit und ohne Deeplink, mit den
echten Webfonts (Maven Pro + Inter):

| Viewport | scrollY über alle Schritte | Höhe Fragenschritte | Weiter-Button | höchster Schritt (natürlich) |
|----------|----------------------------|---------------------|---------------|------------------------------|
| 360 × 640 | konstant | 516 px | fix | 508 px |
| 375 × 667 | konstant | 516 px | fix | 508 px |
| 390 × 844 (iPhone 13) | konstant | 516 px | fix | 508 px |
| 414 × 896 | konstant | 516 px | fix | 508 px |
| Desktop 1400 × 900 | konstant | 516 px | fix | 515 px |

Formularkarte inkl. Fortschritt + Topbar: 635 px – ein Schritt passt damit
auch auf einem 360 × 640-Display ohne Scrollen ins Bild.

## Lead Table

**Jede Stelle hat ihre eigene Kachel.** Die URL steht beim jeweiligen
`JOBS`-Eintrag unter `webhook`.

| Stelle | `tableID` der Kachel |
|--------|----------------------|
| Kundendienstmonteur (m/w/d) | `6b12a36f8fb98c3b28385f33` |
| Elektriker (m/w/d) | `6b12a3b9a76f70b22ce3526c` |

Beide gehören zu `customerID 6b12775ca76f70b22c91777e`.

Gesendet wird **nur** bei vollständiger, qualifizierter Bewerbung.
K.-o.-Abbrüche verlassen die Seite nie.

Payload – **jedes Feld genau einmal**, Vor- und Nachname getrennt, **kein**
kombiniertes `name`/`fullname`/`vollstaendiger_name`:

```json
{
  "vorname": "Max",
  "nachname": "Mustermann",
  "telefon": "0151 23456789",
  "email": "max@beispiel.de",
  "stelle": "Elektriker (m/w/d)",
  "qualifikation": "Gesellenbrief als Elektroinstallateur / Elektroniker für Energie- und Gebäudetechnik",
  "weiterbildung_kundendienst": "Keine Weiterbildung zum Kundendienstmonteur gewünscht",
  "fuehrerschein": "Führerschein Klasse B vorhanden",
  "deutschkenntnisse": "Fließend, ich verstehe und spreche sicher (B2)",
  "anfahrt": "Wohnort bis 10 km von Landau a. d. Isar entfernt",
  "nicht_erfuellt": "Weiterbildung zum Kundendienstmonteur",
  "datum": "04.12.2026",
  "datenschutz": "Ja (Einwilligung mit Absenden, Art. 6 Abs. 1 lit. a DSGVO)",
  "quelle": "Karriere-Landingpage Mühlbauer",
  "seite": "https://…"
}
```

Beim Kundendienstmonteur heißt das Zusatzfeld `kundendienst_erfahrung`.
Die Feldnamen folgen der Konvention der bestehenden Lead-Table-Anbindungen
derselben Agentur (ALWA, Schanbacher).

**Testeinträge (04.12.2026):** je Kachel ein Eintrag über die echte Seite
gesendet – Vorname `TEST`, Nachname `Kundendienst-Bitte-loeschen` bzw.
`Elektriker-Bitte-loeschen`, Telefon `0151 00000000`, E-Mail
`test@example.com`. Beide Kacheln antworteten mit HTTP 200 und einer
Datensatz-ID. Bitte in der Lead Table löschen.

## E-Mail-Benachrichtigung (optional)

Die Web3Forms-Anbindung ist eingebaut, aber **aus**, solange
`WEB3FORMS_KEY` in `index.html` leer ist. Für Mühlbauer gibt es noch keinen
eigenen Key – einen Key einer anderen Karriereseite nicht wiederverwenden,
sonst gehen die Bewerbungen an den falschen Empfänger.

## Noch zu prüfen

- **Adresse:** Impressum/Angebot nennen Pfarrer-Huber-Straße **36**, die
  Stellenprofile Nr. **34** – auf der Seite steht 36 (Impressum).
- **Umkreis:** Stellenprofil „15–20 km" – das Screening lässt bis 20 km zu.
- **Gehaltsstufen:** Elektriker/KD-Monteur „A-Monteur bis Systemtechniker"
  – auf der Seite steht nur die Spanne 22,25–24,37 €/Std.
- Analytics-Snippet am Seitenende (`data-website-id="josef_muehlbauer_gmbh"`)
  wie bei ALWA/Schanbacher – ID ggf. im Analytics-Tool anlegen.
- Optional: Bewerbungen statt direkt in die Lead Table zuerst in den
  Ländle Kompass (Anrufliste) leiten wie bei Schanbacher – dafür nur die
  Webhook-Adresse in `JOBS` tauschen.
