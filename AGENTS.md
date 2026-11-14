# AGENTS.md — Arbeits- und Speicherablauf

Verbindliche Anweisungen für jede Arbeitseinheit („Runde") am COSMOS-Projekt.
Kurzfassung der Dokumentpflicht: **Am Ende jeder Runde wird `PROJEKT.md` aktualisiert
und mit einem Commit gespeichert.** Es gibt keinen anderen Zustandsspeicher — wer die
Runde beendet, schreibt den Stand in `PROJEKT.md`.

- Projekt: COSMOS (statische Web-App, kein Build, kein npm).
- Repo: `C:\Users\Horvat\Documents\Standardprojekt` (Windows), Branch `main`, Remote `origin`.
- Live: https://jrmyhrvt.github.io/cosmos/
- Projektstand: siehe [PROJEKT.md](./PROJEKT.md)
- **Push-Regel: Es wird nur gepusht, wenn der Nutzer es ausdrücklich befiehlt
  („push"). Bis dahin bleiben alle Commits lokal.**

---

## 1. Speicherablauf jeder Runde (verbindlich, in dieser Reihenfolge)

### Schritt 0 — Kontext laden
- `PROJEKT.md` lesen: Ziele, offene Todos, letzten Changelog-Eintrag.
- Prüfen, ob das aktuelle Ziel zu einem offenen Todo gehört.

### Schritt 1 — Arbeiten
- Nur im Repo `C:\Users\Horvat\Documents\Standardprojekt` ändern. Andere Kopien
  (älterer Mac-Klon `/Users/dario/github/cosmos`, `/Users/dario/Documents/Default
  Project/cosmos`) **nicht** anfassen.

### Schritt 2 — Verifizieren
- Arbeitsrechner ist Windows: **kein** `node`/`npm`/`deno`/`bun`. Python 3.14 ist
  über den Launcher `py` vorhanden.
- Lokaler Server: im Repo-Ordner `py -m http.server 8901` starten, dann
  `http://127.0.0.1:8901/index.html` im Browser öffnen.
- Prüfung über die Browser-Werkzeuge: **keine JS-Fehler** in der Konsole, Netzwerk
  beachten (404, fehlende Dateien), betroffene Funktion nachweislich aktiv
  (DOM-/Pixel-Messung). Screenshot bei Bedarf zur Kontrolle.
- Cachefrei laden: Query-Parameter `?cb=<zufall>` an die URL hängen oder hart neu laden.
- Headless- bzw. Software-Rendering: FPS sind dort **nicht** aussagekräftig.

### Schritt 3 — Committen (Push nur auf Befehl)
- `git status` und `git diff` prüfen, nur gewollte Dateien stagen.
- Nachricht im Repo-Stil: deutsch, ohne Umlaute, kurz, ein Thema pro Commit.
- **Nicht pushen, solange der Nutzer keinen Push-Befehl gibt.** Stattdessen
  Commit-Hash und offene Punkte melden.
- Auf Befehl: `git push origin main`.

### Schritt 4 — Live prüfen (nur nach einem Push, Pages-Deploy ~10–70 s)
- Lokalen und ausgelieferten Hash vergleichen, mit Cache-Buster (PowerShell):

  ```powershell
  curl.exe -s "https://jrmyhrvt.github.io/cosmos/<datei>?cb=$(Get-Random)" -o "$env:TEMP\cosmos-check"
  (Get-FileHash "$env:TEMP\cosmos-check" -Algorithm SHA256).Hash
  (Get-FileHash ".\<datei>" -Algorithm SHA256).Hash
  ```

  Wiederholen, bis beide Hashes identisch sind.

### Schritt 5 — PROJEKT.md aktualisieren (der eigentliche „Speicher")
- **Fortschritt:** Erledigtes nach `Erledigt` verschieben, Laufendes unter `In Arbeit`.
- **Entscheidungen:** neue Zeile mit Datum, Entscheidung, Begründung.
- **Todos:** Erledigtes abhaken, Neues ergänzen.
- **Changelog:** neue Zeile oben, Format `Datum | Commit | Änderung`.
- Zielsetzung (`Aktuelles Ziel`) an den neuen Stand anpassen.

### Schritt 6 — Doku mit speichern
- `PROJEKT.md` committen (entweder mit dem Feature-Commit oder als eigener
  `docs:`-Commit). Push erst nach Schritt 3 und nur auf Befehl.

### Schritt 7 — Abnahme
- Bei sichtbaren Änderungen (UI, Animation, Farbe) den Nutzer um **visuelle Abnahme**
  bitten. Screenshots der Browser-Werkzeuge helfen bei der Kontrolle, ersetzen die
  Sichtprüfung auf einem echten Apple-Gerät aber nicht.

**Definition of Done für eine Runde:** geändert → verifiziert (Browser-Konsole, keine
Fehler) → committet → `PROJEKT.md` aktualisiert und gespeichert → **nach Push-Befehl**
gepusht und live byte-identisch.

---

## 2. Projektfakten

- Technik: reines HTML/CSS/JavaScript (ES-Module), kein Framework, kein Bundler.
- Einstieg: `index.html`, Logik unter `js/`, Stil in `css/cosmos.css`.
- Daten: `js/api.js` (Events, u. a. permanentes ISS-Live-Event `iss-live`),
  `js/translations.js` (Texte, `SVG_ICONS`, DE/EN/ES),
  `js/glostar/glostar.js` + `js/glostar/glostarDataSpace.js` (Lexikon),
  `js/iss/issManager.js` (Globus, Himmel, ISS-Bahn).
- Arbeitsumgebung: Windows, Git, Python 3.14 (`py`); kein node/npm.
- Dev-Server lokal: `py -m http.server 8901` im Repo-Ordner,
  `http://127.0.0.1:8901/index.html`.
- Deploy: GitHub Pages aus Branch `main`, automatisch nach jedem Push (~10–70 s).

## 3. Konventionen

- Sprache im Code und in Commits: **Deutsch, ASCII** (statt Umlauten `ae/oe/ue/ss`).
- Kommentare erklären das **Warum**, nicht das Was; vorhandenen Stil weiterführen.
- Keine Secrets, Keys oder Zugangsdaten committen.
- Keine Datei auf Verdacht umbenennen oder Struktur ändern.
- Kein Build-, Lint- oder Test-Skript vorhanden — es gilt der Ablauf aus Abschnitt 1.

## 4. Was der Nutzer tun muss

- Push-Befehl geben, wenn lokale Commits live gehen sollen.
- Sichtprüfung auf iPad/Mac (der Agent sieht keine Bilder).
- Nach iOS-Caching App-Icon ggf. neu zum Home-Screen hinzufügen.
