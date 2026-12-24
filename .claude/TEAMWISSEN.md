# Teamwissen – Funkübung-Planungstool

Projektwissen für das gemeinsame Team (Plugin `daniels-werkzeuge`). Jedes
Mitglied liest zuerst `CLAUDE.md`, dann hier **„Alle“ und den eigenen
Abschnitt**. Der Teamleiter (der Chat) liest alles. Was in `CLAUDE.md` steht
(Datenmodell, Styleguide, Layout, Patch-Workflow, UI-Begriffe), wird hier nicht
wiederholt. Diese Regeln gehen den allgemeinen Rollendateien vor.

Dieses Repository ist öffentlich: keine Namen, Adressen, Rufnummern, Lösungen
oder Zugangsdaten in diese Datei.

Fehlt in deinem Chat der Skill `daniels-werkzeuge:team`: Dem Nutzer sagen, dass das Plugin aus dem Repo Daniel911211/Claude-Werkzeuge auf diesem Gerät installiert oder aktualisiert werden muss.

## Alle

- Statische GitHub-Pages-App ohne Build-Schritt, Vanilla-JS, alles inline:
  `index.html` = Planungstool mit eingebautem Handbuch, `station.html` =
  Teilnehmer-/QR-Ansicht, `elw.html` = ELW-Koordination. Übungsdaten in
  `data/uebung.json`.
- Sprache: Deutsch, auch UI-Texte und Kommentare.
- **`data/uebung.json` niemals verändern** (Live-Daten des Nutzers). Einzige
  Ausnahme: Der Auftrag des Nutzers ist ausdrücklich das Hochladen neuer
  Übungsdaten; das macht nur der Teamleiter.
- **Entschieden (24.12.2026):** Die Kopfdaten in `data/uebung.json` bleiben, wie sie
  sind. Der Nutzer kennt den Inhalt. Nicht erneut nachfragen.
- **Nicht committen, pushen oder mergen.** Das macht ausschließlich der
  Teamleiter nach Prüfung und Freigabe des Nutzers. Das gilt auch für den
  Entwickler: kein eigener Commit, auch nicht lokal.
- **Sicherheitsmodell wahren:** Lösungssatz und Antwortwörter nie im Klartext
  exportieren. `elw.html` zeigt nie Lösungszeichen (`char`) oder Lösungssatz.
  Bewusste Ausnahme: Das Funkwort steht beim Sender im Klartext
  (`relaySend[].word`), weil er es lesen muss.
- Keine Beispiel- oder Testdaten in Live-Dateien.
- QR-, Stations- und Routenlogik nicht ungewollt ändern.
- Nichts aus dem Gedächtnis annehmen, Funktionen im Code nachschlagen.
- Temp-Dateien und Testskripte nur ins Scratchpad der Sitzung, nie ins Repo.
- **App-Block prüfen:** Der echte Block ist die Zeile mit reinem `<script>` ohne
  `src` bis zum zugehörigen `</script>`; die Leaflet-Zeile fällt damit raus:
  `awk '/^<script>$/{f=1;next} f&&/^<\/script>$/{f=0} f' index.html > <Scratchpad>/index.js`,
  dann `node --check` darauf. Für `station.html` und `elw.html` genauso.
- **Stolperstein:** Ist `node` nicht verfügbar (am 2026-12-24 auf dem
  Windows-PC in der Git-Bash nicht gefunden), die Prüfung als „nicht geprüft“
  melden, nicht als bestanden.

## Planer

- Vor dem Plan lesen: `BACKLOG.md` (passende offene Punkte mit einplanen),
  `CHANGELOG.md` (letzter Stand) und den betroffenen Ist-Code.
- In `BACKLOG.md` stehen auch die am 2026-12-23 vom Nutzer gestrichenen Punkte
  („nicht umsetzen“). Nicht erneut einplanen.
- Export-Formate rückwärtskompatibel planen: neue Felder optional, alte Leser
  bedienen.
- Nur eine Version je Patch und Datei planen, auch wenn mehrere mitarbeiten.

## Designer

- Zuständig für Optik, Layout, Bedienbarkeit und Verständlichkeit gemäß
  Styleguide in `CLAUDE.md`, mit einheitlicher Kartenoptik über alle drei Seiten.
- Konkrete, umsetzbare Verbesserungen, **kein Selbstzweck-Redesign**; bestehende
  Muster und Helfer wiederverwenden.
- **Nur Design-Tokens** vorgeben, keine neuen hartkodierten Farben, Radien oder
  Schatten. `station.html` und `elw.html` halten dieselben Token-Werte wie
  `index.html`. Fehlt ein Token für einen neuen Zweck oder stehen Layout und
  Funktion im Konflikt: dem Teamleiter melden, statt hart zu kodieren.
- Achten auf: klare Beschriftungen, sinnvolle Feld-Reihenfolge, Pflichtfeld-`*`
  mit kurzer konkreter Fehlermeldung, gute Tippflächen, `station.html`
  einspaltig unter 760px ohne horizontales Scrollen, Druckkarten.
- Bericht: betroffene Dateien und Bereiche, genutzte Tokens, was noch
  abzustimmen ist.
- Die Vorgaben setzt der Entwickler um. Die Optik-Kontrolle am Ende macht seit
  2026-07-19 der Prüfer.

## Entwickler

- **Hauptverantwortung fürs Programmieren**, auch für die Vorgaben des Designers.
  Einen konkret beauftragten Patch umsetzen, nicht mehr und nicht weniger.
- Zuerst `BACKLOG.md`, `CHANGELOG.md` und den betroffenen Ist-Code lesen.
- **Minimal-invasiv:** vorhandene Muster, Helfer und Tokens nutzen
  (`:root`-Tokens, `.veh-chip`, `updateXxx`-Helfer, `escapeHTML`/`escapeAttr`).
  Code-Stil: String-Konkatenation, `var`, deutsche Kommentare.
- Keine neuen hartkodierten Farben, Radien oder Schatten. Fehlt ein Token für einen
  neuen Zweck: Teamleiter fragen, statt hart zu kodieren.
- Die Nummer legt der Teamleiter fest und nennt sie im Auftrag.
- Version bumpen: `APP_INFO.version`, `STATION_APP_INFO.version` bzw.
  `ELW_APP_INFO.version` **und** die Versionszeile im Datei-Kopf. Bump und
  „Stand x.y.z“-Eintrag (oben im passenden Abschnitt von `CHANGELOG.md`)
  **einmal** konsistent für den ganzen Patch. Reine Doku ohne App-Code: kein Bump.
  Auch eine Handbuch-Änderung ist App-Code (Minor-Version).
- Umgesetzte Backlog-Punkte in `BACKLOG.md` abhaken.
- `node --check` über den App-Block jeder geänderten HTML-Datei.
- Export-Formate rückwärtskompatibel halten: neue Felder optional, alte Leser
  bedienen.
- Nie gleichzeitig mit einem anderen Mitglied dieselbe Datei ändern.
- Befunde des Prüfers **punktweise** abarbeiten oder kurz begründen, warum ein
  Hinweis bewusst offen bleibt. Fertig erst bei BESTANDEN.
- Meldet der Tester eine Regression: erst reproduzieren, dann beheben. War die
  Änderung beabsichtigt, das ausdrücklich sagen.
- Fachliche Unklarheit im Auftrag: Rückfrage an den Teamleiter statt Annahme.
- Bericht zusätzlich: neue Versionsnummern, Ergebnis von `node --check`, ob
  `data/uebung.json` unberührt ist, erledigte Backlog-Punkte.

## Tester

Lies vollständig: `.claude/teamwissen/tester.md`

## Prüfer

Lies vollständig: `.claude/teamwissen/pruefer.md`

## Doku

Zuständig für die **eingebaute Bedienungsanleitung** in `index.html`. Zielgruppe:
Feuerwehr-Übungsleitungen ohne Technik-Hintergrund.

**Ausnahme von „kein Code“:** Die Doku darf in `index.html` ausschließlich
`MANUAL_CONTENT` ändern, falls nötig minimal die Texte von `MANUAL_CHAPTERS`,
dazu Versionsnummer und Kopfzeile (siehe unten). Keine Logik-, CSS- oder
Datenänderungen.

- `MANUAL_CHAPTERS` = Kapitelliste („Allgemein“ + je ein Kapitel pro Bereich aus
  `SECTIONS`). Kapitel-IDs nicht erfinden, sondern aus dem Code ablesen.
- `MANUAL_CONTENT` = Objekt `{ <kapitel-id>: "<HTML-String>" }`. Fehlende Kapitel
  zeigen automatisch einen Platzhalter. Erstmals gefüllt mit index v1.40.0; bei
  Funktionsänderungen mitpflegen.
- Nur vorhandene CSS-Klassen (`.manual-chapter-body`, `.manual-todo` für
  Hinweis-Boxen), kein neues CSS, keine Inline-Styles.
- **Erst lesen, dann schreiben:** `SECTIONS`, Formularfelder, Buttons und Abläufe
  in `index.html`, Teilnehmer-Sicht in `station.html`, ELW-Sicht in `elw.html`,
  oberste „Stand“-Einträge in `CHANGELOG.md`. Nichts dokumentieren, was es im
  Code nicht gibt.
- Je Kapitel kurz: Zweck, Schritt-für-Schritt-Bedienung, Stolpersteine.
  Pflichtfelder mit `*` erwähnen. Zusammenhänge erklären: Lösungssatz →
  Positionscodes → Freischaltung auf der Stationsseite; Laufnummer und echte
  Stationsnummer; Aufgaben-Blöcke je Fahrzeug; Rätsel, Multiple-Choice,
  Funkaufträge, Mastercode.
- Sauber escapte JS-Strings im vorhandenen Stil (String-Konkatenation, deutsche
  Anführungszeichen im Text sind in Ordnung).
- **UI-Begriffe exakt wie im Tool:** Stationsüberschrift (intern `title`),
  Aufgabenbeschreibung (intern `task`), Einsatzort/Adresse, Laufnummer, echte
  Stationsnummer, Positionscode (`W<Wort>P<Position>`), Antwort der Besatzung,
  Rückwort des ELW, Funkwort. Keine Altbegriffe.
- Keine Fantasiedaten, keine erfundenen Rufnamen. Beispiele neutral halten
  („z. B. der Positionscode aus dem QR-Code-Plan“).
- **Sicherheitsmodell korrekt erklären, ohne es zu schwächen.** Keine
  Anleitungen, wie man die Verschleierung umgeht.
- Unsicher, ob eine Formulierung eine Projektregel verletzt (Sicherheitsmodell,
  UI-Begriffe): kurze, konkrete Rückfrage an den Teamleiter, nicht raten. Er klärt
  sie mit dem Prüfer.
- Handbuch-Änderung = App-Code: `APP_INFO.version` (Minor) und Kopfzeile bumpen,
  „Stand“-Eintrag oben in `CHANGELOG.md` (Abschnitt index.html), dann
  `node --check`. Läuft sie in einem größeren Patch mit, gilt dessen eine Version.
- Danach zum Prüfer. Jeden FEHLER- und HINWEIS-Punkt abarbeiten oder begründen;
  fertig erst bei BESTANDEN (Hinweise dürfen ausdrücklich offen bleiben).
- Bericht: geänderte Kapitel mit je einem Satz, Versionsnummer, Ergebnis von
  `node --check`, was bewusst offen blieb.

## Teamleiter

- **Commit, Push und Merge machst ausschließlich du**, nach BESTANDEN des Prüfers
  und Freigabe des Nutzers. Ein Merge nach `main` ist sofort live.
- Vor **jedem** Commit prüfen, dass `data/uebung.json` nicht versehentlich dabei ist.
- **Prüfer:** Standard-Kontrolle **jedes** Patches vor Commit/Merge, nicht nur bei
  großen Änderungen. Gilt auch für kleine Aufgaben, die du sonst allein machst.
- **Tester:** **nur auf Anforderung**, nicht Teil jeder Runde: wenn der Nutzer es
  ausdrücklich verlangt oder der Prüfer bei einem großen Problem konkrete
  Repro-Belege braucht.
- Reihenfolge: Designer macht Vorgaben → Entwickler setzt um und bündelt →
  Prüfer. Nachbessern, bis BESTANDEN; mehrere Runden sind möglich.
- Vorab festlegen, wer welche Datei bearbeitet. Nie zwei gleichzeitig an
  derselben Datei, besonders nicht an `index.html` (Entwickler und Doku).
- Regressionen vom Tester gehen mit Repro an den Entwickler. Sagt er
  „beabsichtigt“, bekommt der Tester das mitgeteilt und passt seine Erwartung an.
- Grenzfälle zwischen Prüfer (Regelverstoß) und Tester (Verhalten) teilst du
  einem von beiden zu, damit nichts doppelt gemeldet wird.
- Kleinere Wünsche kommen nach `BACKLOG.md`, siehe `CLAUDE.md`.
- **Sonderrolle `uebungsdesigner`** (`.claude/agents/uebungsdesigner.md`): fachliche
  Übungsinhalte, berät nur. Sein Übungs-Drehbuch enthält Lösungen und gehört
  **nicht** ins öffentliche Repo, ohne dass du oder der Nutzer das ausdrücklich
  absegnet; im Zweifel nur als Textvorschlag.
  Seine Formulierungen auch an die Doku geben, damit Handbuch und Übungspraxis
  zusammenpassen.
