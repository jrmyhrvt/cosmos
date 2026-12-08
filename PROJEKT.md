# COSMOS — Projektstatus

Statische Web-App (iPad/Mac) mit Startfenster, Live-Events, History, GloStar-Lexikon
und ISS-Live-Globus. Kein Build, kein npm. Auslieferung über GitHub Pages.

- Live: https://jrmyhrvt.github.io/cosmos/
- Repo: `C:\Users\Horvat\Documents\Standardprojekt` (Branch `main`)
- Verbindlicher Arbeitsablauf: siehe [AGENTS.md](./AGENTS.md)

---

## Ziele

### Produktziele
- Übersichtliche, ruhige Oberfläche für Weltraum-Ereignisse (live, geplant, Vergangenheit).
- GloStar: verständliches Lexikon mit Grafiken, Icons und Verlinkungen.
- ISS-Ansicht: echte Position, Länder-Überflug, ein Globus mit realistischer Anmutung.
- Läuft flüssig auf iPad und Mac, ohne Framework und ohne Build-Schritt.

### Aktuelles Ziel
- **ISS-Globus: NASA-Modell fest auf dem ISS-Punkt** — die freie Detailansicht ist
  entfernt; das Modell liegt direkt im Kugelfenster, wächst ohne Deckel genau mit
  der Erde mit (bei normaler Ansicht nur der rote Punkt), lässt sich ab greifbarer
  Größe drehen und **nicht** mehr selbst zoomen oder verschieben. Der Globus reicht
  jetzt bis Zoom 150, das Modell wird dabei in echter Auflösung gerendert. Die
  Dreh-Empfindlichkeit folgt auf allen Stufen dem Zoom (`0,35 / zoom`, kein
  Plateau), damit sich die Erde in jeder Tiefe gleich anfühlt. Es fehlt die
  visuelle Abnahme (Größe, Helligkeit, Ausrichtung, Drehen auf dem iPad).

---

## Fortschritt

### Erledigt
- GloStar-Lexikon auf **144 Einträge** erweitert (96 neu, DE/EN/ES, 5 neue Icons).
- GloStar-Suchfeld mit **X-Knopf** zum Leeren.
- Startfenster: Wort **COSMOS** aus Sternen, mit beschleunigendem Weg, Abbremsen und
  Hineinschweben.
- App-Icon als vierzackiger Funkel-Stern (Favicon, Apple-Touch-Icon, Manifest).
- ISS-Globus: **Sternenhimmel** hinter der Erde, drag-gekoppelt und schnell mitdrehend.
- ISS-Globus: **Milchstraße** als dichteres Sternband entlang eines geneigten
  Abschnitts der galaktischen Ebene.
- ISS-Globus: **echtes NASA-3D-Modell** (glTF, `model-viewer`) **ersetzt das
  gezeichnete Modell** — es liegt als Overlay über dem Kugel-Canvas, wandert mit
  der Station um die Erde und skaliert mit dem Kugelradius. Das gezeichnete
  Modell ist ersatzlos entfallen (kein Notnagel), das NASA-Modell lädt sofort
  beim Öffnen der ISS-Seite.
- ISS-Globus: **freie 3D-Detailansicht entfernt**. Das Modell sitzt jetzt fest auf
  dem ISS-Punkt und in korrekter Größe (DPR-Fehler behoben), heller und mit
  neutraler Umgebungsbeleuchtung; ab Zoom 6 lässt es sich direkt im Globus drehen.
  Roter Punkt und „ISS"-Label treten ab voller Einblendung zurück.
- ISS-Globus: **Modellgröße folgt jetzt dem Erd-Zoom** statt einer festen
  Bildschirmgröße (`radius · zoom · ISS_MODELL_ANTEIL`, Deckel entfernt). Unter
  12 CSS-Pixeln bleibt nur der rote Punkt, ab 42 Pixeln übernimmt das Modell die
  Drehgeste. Zoomen und Verschieben im Modellviereck sind gesperrt
  (`disable-zoom`, `disable-pan`), die Größe kommt aus `getDimensions()`.
- ISS-Globus: **Zoom bis 150** (vorher 50), die Station ist bei maximalem Zoom rund
  400 px groß. Das `model-viewer`-Element wächst dafür in Stufen (300 → 480 → 768
  px), damit das Modell nicht aus einem 300-px-Bild hochskaliert wird. Auf der
  ISS-Kugel hebt Hineinzoomen die Zentrierung auf die Station nicht mehr auf.
- ISS-Globus: **Drehen folgt auf allen Stufen dem Zoom**: `max(0,0018, 0,35 / zoom)`
  ohne Plateau. Die alte Untergrenze `0,012` bildete zwischen Zoom 29 und 50 ein
  Plateau (bei 50 doppelt so schnell wie der Finger); die neue Untergrenze greift
  erst bei Zoom 194, also hinter der Zoomgrenze 150. Gemessen: 100 px Ziehen
  entsprechen auf jeder Stufe 1,26-mal der sichtbaren Kappenhöhe.
- Ganztägige Termine: Ersatzfenster **24 Stunden** statt 24 Minuten — im
  Kalender-Export (DTEND ist exklusiv) waren solche Termine dadurch unsichtbar.
- ISS-Fixes, Kalender-Export (floating), Sternstrahlen-Symmetrie.

### In Arbeit
- ISS-Globus: Größe, Helligkeit und Ausrichtung des NASA-Modells werden nach
  visueller Rückmeldung justiert (aktuell `ISS_MODELL_ANTEIL = 0.01`, rund 585-fach
  über dem echten Maßstab von 109 m zu 6371 km Erdradius).
- ISS-Hintergrundhimmel: Dichte, Breite und Lage des Milchstraßen-Bandes werden nach
  visueller Rückmeldung justiert.

### Offen / Ideen
- TLE-Frischepolitik: Warnung oder Abbruch bei veralteten ISS-Daten.
- ISS-Globus jenseits von Zoom ~80: die feinste Karte (0,02°) zeigt Stufen. Eine
  vierte Detailstufe bräuchte eine neue Datei aus Natural Earth 10m (feiner als
  0,02°) und ~3 MB mehr.

---

## Entscheidungen

| Datum      | Entscheidung | Begründung |
|------------|--------------|------------|
| 2026-10-03 | Milchstraße nicht als gezeichnete Linie/Ring, sondern als **dichtere Sternansammlung** entlang eines Band-Abschnitts. | Ein gezeichneter Großkreis wirkt wie ein geschlossener Ring; echte Milchstraße ist eine Sternverdichtung. |
| 2026-10-03 | Himmel nur in der **ISS-Ansicht** (`instance.showIss`), nicht auf dem GloStar-Globus. | Thematisch gehört der Sternenhimmel zur ISS-Live-Ansicht. |
| 2026-10-03 | Himmel dreht **nur beim Ziehen** (kein Auto-Rotate), Faktor `STERN_DREH = 3.5`. | „Extrem schnell" gewünscht; kein Springen beim automatischen Zentrieren auf ein Land. |
| 2026-10-03 | Himmelskörper als **Punkte auf einer Himmelskugel** (manuelle Orthographisch-Projektion, nur vordere Halbkugel). | Sterne müssen von der Erdscheibe verdeckt werden und beim Drehen korrekt wandern. |
| 2026-10-03 | NASA-3D-Modell nur in der **ISS-Detailansicht** (`model-viewer`), nicht im Globus; Skript und 44-MB-Modell werden erst dort geladen. | Der Globus bleibt leicht und dependency-frei; das schwere Modell landet nur auf einer Seite. NASA erlaubt per CORS nur die eigene Domain, daher liegt die `.glb` im Repo. |
| 2026-10-04 | Weltkarte fuer **Globus und Laendersuche aus einer Datei** (`assets/world/laender-50m.json`, Natural Earth 50m, pro Ring auf 0,08 Grad vereinfacht, kleine Inseln unveraendert). Davor: Globus 110m, Suche 50m aus dem Netz. | 110m liess Daenemark, Italien, Portugal oder Grossbritannien nur als Klumpen erkennen - genau die Kuesten, an denen man Ueberfluge ablesen will. Das Original (3 MB, ~140 Felder je Land) ist fuer jeden Frame zu teuer; 0,02 Grad kostet auf dem Globus ein Drittel Bildrate, 0,08 Grad ist der beste Kompromiss. |
| 2026-10-04 | Beim Zeichnen des Globus nur Laender nehmen, deren Huellkugel den sichtbaren Ausschnitt erreicht (`globeHuelle`, `sichtbarerSchnitt`, `imSichtkreis`; Fenster ueber die Leinwandecke, nicht ueber den Kugelradius). | Der Kugel-Canvas ist 1350x419 px, der Globus nur 188 px Radius: ab Zoom 2 fallen sonst fast alle Laender weg, ohne dass etwas zu sehen ist - beim Hineinzoomen kostet die Projektion sonst weiter Punkte fuer Laender ausserhalb des Bildes. |
| 2026-10-04 | `tools/weltkarte.py` als Generator der Weltkarte: **Ringlaufrichtung wie im Natural-Earth-Original erhalten** (bei Vorzeichenwechsel umdrehen) und Ringe, die sich beim Vereinfachen selbst schneiden, durch feinere Vereinfachung (Toleranz halbieren) statt durch den kompletten Originalring entschaerfen. | Nach dem Vereinfachen war die ganze Erde weiss: d3 fuellt mit der Nonzero-Regel, ein Ring mit falscher Laufrichtung zeichnet die Komplementflaeche (z. B. Marshall Islands). Alle Ringe auf CCW zu zwingen war noch schlechter, Natural Earth nutzt gemischte Laufrichtungen. |
| 2026-10-04 | Zwei Detailstufen aus derselben Quelle: **Vollansicht zeichnet `laender-grob.json`** (0,5 Grad, Ringe unter 0,2 Grad raus, 15.371 Punkte, 7,6 ms je Bild), **ab Zoom 1.6 die feine 50m-Karte** (0,08 Grad, 26.473 Punkte, 14,9 ms je Bild). Die Laendersuche nutzt weiter die feine Karte. | Die feine Karte kostet beim Drehen die halbe Bildrate (33 statt 60 fps), auf dem rund 300-Px-Globus der Vollansicht ist der Unterschied aber nicht zu sehen - beide Stufen ergeben fuer die sichtbare Halbkugel dieselbe Landflaeche (16 Prozent). Sobald hineingezoomt wird, zaehlen die Kuestenlinien, und dort filtert der Sichtkreis die feine Karte auf wenige Laender: Ziehen bleibt bei 60 fps (Zoom 2), bei Zoom 4 sind es 52 fps. |
| 2026-10-05 | Dritte Detailstufe: **ab Zoom 8 `laender-fein.json`** aus Natural Earth 10m (0,02 Grad, 258 Laender, 183.574 Punkte, 3,0 MB), erst dann per `fetch` nachgeladen. Beim Zeichnen wird zusaetzlich auf den sichtbaren Ausschnitt zugeschnitten (`sichtbaresFenster`/`clipRing`, Sutherland-Hodgman). Liegt ein Pol in der Sicht, faellt das Zuschneiden weg. | Bei Zoom 8+ liegen die Kuesten der 50m-Karte drei bis vier Pixel daneben, ab Zoom 12 sieht man die Stufen. Ohne Zuschneiden kostet die feine Karte ueber Mitteleuropa rund 410 ms je Bild, mit Zuschneiden 14 ms bei Zoom 8 und 6 ms bei Zoom 14 (vorher/nachher pixelweise verglichen: 0 Unterschiede). Ein Laengen-/Breiten-Rechteck ist am Pol unbrauchbar, weil die sichtbare Laenge dort ueber 180 Grad laeuft und ein Rechteck die hohen Breiten abschneidet (Island, Norwegen, England wurden schwarz). |
| 2026-10-03 | Das NASA-Modell wird **Overlay über dem Kugel-Canvas** und ersetzt dort das gezeichnete Modell (Position wie `issPoint`, Größe = `radius · ISS_MODELL_ANTEIL · Hüllkugel-Faktor`). Kein Notnagel, Laden sofort beim Öffnen der ISS-Seite. | Der Nutzer wollte das echte Modell *in der Weltkugel*, nicht als eigene Karte darüber — und nichts soll mehr zusätzlich gezeichnet werden. Ohne Positions-Rechnung hinge es als Bildschirm-Tafel in der Luft; die Größe folgt so dem Zoom. Der Hüllkugel-Faktor kommt aus `getBounds()`, weil `model-viewer` die Kamera auf die Hüllkugel, nicht auf die längste Kante legt. |
| 2026-10-17 | **Globus-Zoom bis 50** (`GLOBE_ZOOM_MIN`/`GLOBE_ZOOM_MAX`); ISS-Modellgröße jetzt `radius · zoom · ISS_MODELL_ANTEIL · Hüllkugel-Faktor` (der Zoom-Faktor fehlte). | Der Nutzer wollte deutlich näher an die Station heran. Die höhere Zoomgrenze und der mitwachsende Faktor lassen das Modell beim Hineinzoomen bis über den Bildschirm wachsen. |
| 2026-10-17 | **Freie Vollbild-Ansicht der Station** (neues `js/iss/issDetailView.js`, `model-viewer` mit `camera-controls`, Öffnen per Knopf auf der ISS-Seite; Zurück per Knopf, Esc und Wischgeste). | Vorbild war NASA Eyes: die Station soll frei umkreisbar und bis in jedes Detail zoombar sein. Auf dem Globus ist das Modell fest im Bild verankert und lässt sich nicht umkreisen. |
| 2026-10-17 | **Wischgeste nach links = eine Ebene zurück** (offene Detailseite bzw. 3D-Ansicht schließen, sonst Startansicht), kein Browser-`history.back()`. Wischen auf Kugel, Modell und Bedienelementen wird ignoriert. | COSMOS ist eine einzige Seite mit Tabs und eigenen Detailseiten – der Browser-Verlauf kennt diese Ebenen nicht, `history.back()` verließ die Seite statt zurückzugehen. |
| 2026-11-14 | **Freie 3D-Detailansicht entfernt**: das NASA-Modell liegt fest auf dem ISS-Punkt im Kugelfenster (`setzeModell`), Größe gedeckelt auf 50 % der kürzeren Fensterseite, ab Zoom 6 mit `camera-controls` direkt drehbar; roter Punkt und Label ab Modellanteil 0,6 ausgeblendet. | Der Nutzer wollte die Station im echten ISS-Fenster sehen, nicht auf einer zweiten Seite. Der frühere Versatz und die Übergröße kamen vom DPR-Fehler: Punkt und Radius rechnen in Gerätepixeln, CSS-Transforms in CSS-Pixeln (auf iPad/Retina doppelt so groß und seitlich versetzt). |
| 2026-11-14 | Arbeitsumgebung ist **Windows** (`C:\Users\Horvat\Documents\Standardprojekt`): Verifikation per `py -m http.server 8901` und Browser-Konsole statt jsc/CDP. **Push nur auf ausdrücklichen Befehl** des Nutzers, bis dahin bleiben Commits lokal. | Der alte Ablauf setzte einen Mac mit JavaScriptCore und CDP-Harness voraus; beides gibt es hier nicht. Pushen erst nach Freigabe, damit jede Änderung vor dem Live-Deploy abgenommen werden kann. |
| 2026-12-05 | **Größe des ISS-Modells hängt allein am Erd-Zoom**: `radius · zoom · ISS_MODELL_ANTEIL` ohne Deckel, `ISS_MODELL_ANTEIL = 0.01`. Sichtbar erst ab 12 CSS-Pixeln (darunter nur der rote Punkt), Einblendung bis 18, Drehgeste ab 42 Pixeln. **Kein eigenes Zoomen/Verschieben** im Modellviereck (`disable-zoom`, `disable-pan`), Modellmaß aus `getDimensions()`. | Der Nutzer wollte die Station wie einen echten Punkt auf der Erde: bei normaler Ansicht nur ein roter Punkt, erst im tiefen Zoom ein Modell, das mit der Kugel mitwächst — und keine zweite, unabhängige Zoom-Ebene. Das echte Verhältnis (109 m zu 6371 km) wäre selbst bei maximalem Zoom nur ein Bruchteil eines Pixels groß; 0.01 entspricht rund 64 km. `getBounds()` gibt es in `model-viewer` 4.3.1 nicht, der alte Aufruf fiel immer auf den Notfallwert zurück. |
| 2026-12-08 | **Dreh-Empfindlichkeit durchgehend `max(0,0018, 0,35 / zoom)`**, kein Plateau mehr. Die Untergrenze `0,012` (ab Zoom 29) entfällt; `0,0018` greift erst bei Zoom 194, also hinter der Zoomgrenze 150. | Die reine 50er-Drosselung ließ Zoom 29–50 doppelt so schnell wie den Finger (Plateau). Der Nutzer fand genau eine Stufe (Zoom 1) noch nicht perfekt, die tiefen Stufen dagegen richtig. Ohne Plateau ist das Verhältnis Ziehen zu sichtbarem Ausschnitt auf allen Stufen konstant 1,26; bei Zoom 1 lag es vorher bei 0,89 (zu träge) und ist damit ebenfalls angeglichen. |
| 2026-12-05 | **Globus-Zoom bis 150** (`GLOBE_ZOOM_MAX`), die Sichtweite reicht dann rund 90 km. Das `model-viewer`-Element wächst in Stufen 300 → 480 → 768 px (Faktor 1,6, Herunterschalten erst bei 15 % Luft), die Anzeigegröße bleibt exakt bei `radius · zoom · ISS_MODELL_ANTEIL`; auf der ISS-Kugel setzt Hineinzoomen `userMoved` nicht mehr. | Der Nutzer wollte „ein bisschen näher" an die Station. Bei 150 ist sie rund 400 px groß (Fensterhöhe ~460 px). Ein hochskaliertes 300-px-Bild wäre dort unscharf, deshalb echte Renderauflösung; ohne `userMoved`-Fix wandert die Station in wenigen Sekunden aus dem engen Bild. Weiter hinein lohnt nicht, weil die feinste Karte (0,02°) nur noch Stufen zeigt. |

---

## Todos

- [ ] ISS-Himmel visuell abnehmen: Dichte, Breite und Verlauf des Milchstraßen-Bandes.
- [ ] NASA-Modell **im Globus** visuell abnehmen: Größe beim Hineinzoomen bis Zoom
  150, Schärfe der Textur, Helligkeit, Ausrichtung, Drehen ohne Zoom (iPad/Retina).
- [ ] Dreh-Gefühl über alle Stufen 1–150 auf dem iPad abnehmen (jetzt konstant 1,26× der sichtbaren Kappenhöhe).
- [ ] ISS-Globus mit 50m-Kuestenlinien **visuell abnehmen**: Konturen, Bildrate beim Drehen auf dem iPad.
- [ ] Dritte Stufe (`laender-fein.json`, ab Zoom 8) auf dem iPad abnehmen: Konturen, einmaliger Nachlade-Ruckler, 60 fps.
- [ ] TLE-Frischepolitik festlegen und umsetzen.

---

## Changelog

Neueste Einträge oben. Format: `Datum | Commit | Änderung`.

| Datum      | Commit    | Änderung |
|------------|-----------|----------|
| 2026-12-08 | `233e684` | ISS: Dreh-Empfindlichkeit durchgehend `0,35 / zoom` (Untergrenze 0,0018 statt 0,012) - kein Plateau mehr, 100 px = 1,26x sichtbare Kapphoehe auf allen Stufen. |
| 2026-12-08 | `5060e01` | ISS: Drehen ab Zoom 50 gedrosselt (`(50 / zoom)^1.5`) - durch `233e684` ersetzt. |
| 2026-12-05 | `ad576bd` | ISS: Globus-Zoom bis 150, Modell waechst in Stufen (300/480/768 px) in echter Aufloesung, Hineinzoomen hebt die ISS-Zentrierung nicht mehr auf. |
| 2026-12-05 | `af9de12` | ISS: Modell waechst mit dem Erd-Zoom (kein Deckel, `ISS_MODELL_ANTEIL = 0.01`), unter 12 px nur roter Punkt, Drehen ab 42 px, kein eigenes Zoomen/Verschieben; Groesse aus `getDimensions()`. |
| 2026-11-14 | `5565c95` | Docs: PROJEKT.md zum ISS-Modell im Globus nachgezogen. |
| 2026-11-14 | `9b9c690` | ISS: freie 3D-Detailansicht entfernt; Modell fest auf dem ISS-Punkt, DPR-Fix, Groessendeckel, hellere Darstellung, ab Zoom 6 drehbar. |
| 2026-11-14 | `b81ae8d` | AGENTS.md auf Windows-Arbeitsplatz umgestellt (Python-Server, Browser-Konsole statt jsc/CDP), Push nur auf ausdruecklichen Befehl. |
| 2026-10-17 | `216f0a0` | ISS: freie 3D-Ansicht der Station wie bei NASA Eyes – drehen und bis ins Detail zoomen, Zurück per Knopf, Esc und Wischgeste. |
| 2026-10-17 | `8f96cb0` | ISS: Globus-Zoom bis 50, Modell wächst mit dem Zoom; Wischgeste nach links geht eine Ebene zurück (in-app statt Browser-Verlauf). |
| 2026-10-05 | `40490b1` | ISS-Globus: dritte Detailstufe ab Zoom 8 aus Natural Earth 10m (0,02 Grad), sichtbares Fenster mit Clipping (Sutherland-Hodgman), Polschutz und feinere Länderumrandung aus 10m. |
| 2026-10-04 | `aa4bcdd` | ISS-Globus: grobe Detailstufe fuer die Vollansicht, feine 50m-Karte ab Zoom 1.6 - Ziehen wieder mit 60 fps. |
| 2026-10-04 | `d5311b7` | ISS-Globus: weisse Erde behoben (Ringlaufrichtung beim Vereinfachen). |
| 2026-10-04 | `d542c66` | ISS-Globus: Natural Earth 50m statt 110m, lokal als eine Datei fuer Globus und Laendersuche; Sichtkreis-Filter beim Zeichnen. |
| 2026-10-03 | `59d8890` | ISS-Globus: gezeichnetes 3D-Modell entfernt, NASA-Modell lädt sofort. |
| 2026-10-03 | `0468bf1` | NASA-3D-Modell ersetzt das gezeichnete Modell im Globus (Overlay, laden ab Zoom 2.2). |
| 2026-10-03 | `7a73e3f` | Ganztägige Termine: Ersatzfenster 24 Stunden statt 24 Minuten. |
| 2026-10-03 | `0b399d7` | ISS-Detailseite: echtes NASA-3D-Modell der Station (glTF, model-viewer). |
| 2026-10-03 | `39ac700` | ISS-Globus: Milchstraße als dichteres Sternband statt Ring. |
| 2026-10-03 | `88845fc` | ISS-Globus: Milchstraßen-Nebelband hinter der Erde (Ring-Fassung, ersetzt). |
| 2026-10-03 | `cf07332` | ISS-Globus: schwacher Sternenhimmel hinter der Erde. |
| 2026-10-03 | `79ba9cd` | Startfenster: Wort-Sterne beschleunigen sichtbar und schweben gebremst in COSMOS. |
| 2026-10-03 | `62993e1` | GloStar: X-Knopf rechts im Suchfeld löscht die Eingabe. |
| 2026-10-03 | `18cd1a0` | GloStar: Lexikon auf 144 Einträge erweitert (96 neu, DE/EN/ES, 5 neue Icons). |
| 2026-10-03 | `76d0cd6` | App-Icon: vierzackiger Funkel-Stern statt fünfzackigem Stern. |
| 2026-10-03 | `1c2db14` | App-Icon: weißer Stern auf Schwarz als Favicon, Apple-Touch-Icon und Manifest. |
| 2026-10-03 | `95c26d0` | Startfenster: COSMOS-Sterne fliegen vom Wortzentrum in alle Richtungen weg. |
| 2026-10-03 | `6706eae` | Startfenster: COSMOS-Sterne fliegen beim Ansichtswechsel nach außen weg. |
| 2026-10-03 | `1f8bb78` | Startfenster: COSMOS bildet sich aus eigenem Sternvorrat, Hintergrund bleibt erhalten. |
| 2026-10-03 | `d1b5539` | Startfenster: Wort heller und im Vordergrund, sanfter Übergang, responsiv. |
| 2026-10-03 | `711c76e` | Startfenster: Wort COSMOS dichter und heller aus mehr Sternen. |
| 2026-10-03 | `63a2202` | Startfenster: Hintergrundsterne fliegen zusammen und bilden COSMOS. |
| 2026-10-03 | `e1fa1ec` | Startfenster: Wort COSMOS aus vielen einzelnen Sternen. |
