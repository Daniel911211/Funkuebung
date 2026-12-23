# Backlog – vorgemerkte Änderungen

Diese Datei sammelt **vorgemerkte** Änderungen, die NICHT sofort einzeln als
eigener Patch umgesetzt werden, sondern jeweils zusammen mit dem nächsten
ohnehin geplanten Patch. Versionsregel beim Umsetzen entsprechend anwenden
(APP_INFO.version bzw. STATION_APP_INFO.version + Kopf-Kommentar synchron).

---

## Offen

### [x] Routenplanung: nur Straßen als Route + immer kürzester Weg

**Status:** erledigt mit index.html v1.38.5 (2026-07-19) · Routing von OSRM auf
**Valhalla** umgestellt (`valhalla1.openstreetmap.de`, Costing „auto" mit
`use_tracks = 0`) → **Feldwege/Tracks werden gemieden**; der Luftlinien-Fallback
zeichnet **keine gerade Linie** mehr, sondern zeigt nur noch eine grobe
Luftlinien-Distanz als Schätzung + Hinweis „Straßenroute nicht berechenbar".
Hinweis: „immer kürzester Weg" wurde bewusst als „Feldwege meiden + schnellste
Straße" umgesetzt (nicht strikt `shortest`), da der öffentliche Router keinen
verlässlichen reinen Distanzmodus bietet und der ursprüngliche Auslöser (Umweg
über Feldwege) damit behoben ist. Reine Anzeige, kein Export-/Laufnummern-Change.

- **Wunsch:** Die Routenplanung soll **ausschließlich Straßen** als Route nutzen
  und **immer den kürzesten Weg** wählen.
- **Ist-Zustand (index.html ~Z. 3879, 4196–4230):** Route wird bereits per
  **OSRM-Straßenrouting** berechnet (`router.project-osrm.org`, Profil „driving",
  `overview=full`). ABER: (1) OSRM „driving" liefert die **schnellste**, nicht die
  **kürzeste** Strecke (zeit- statt distanzoptimiert). (2) Schlägt OSRM fehl, wird
  auf **Luftlinie** (gerade Linie) zurückgefallen (`mode:"air"`) – also KEINE Straße.
- **Vorab klären / Randbedingungen:**
  - **Kürzester Weg:** Der öffentliche OSRM-Demo-Server optimiert Fahrzeit; einen
    echten „kürzeste-Distanz"-Modus bietet er nicht direkt → prüfen, ob per
    Parametern/Alternativen (anderer Router/Profil) machbar, sonst als „kürzeste
    Fahrzeit" belassen und Wunsch mit dem Nutzer abgleichen.
  - **Nur Straßen:** Bei „nur Straßen" darf der **Luftlinien-Fallback** keine Route
    vortäuschen → stattdessen klare Meldung „Straßenroute nicht berechenbar" (keine
    gerade Linie als vermeintliche Route), oder Fallback nur als grobe Distanz-
    Schätzung kennzeichnen (ist teilweise schon so, aber die Linie wird gezeichnet).
  - Fair-Use des öffentlichen OSRM-Servers beachten; Routenlogik/Laufnummern nicht
    beschädigen.
- **Konkretes Beispiel (Nutzer, 2026-07-19):** Route Station 4 → Station 5 wird
  über einen **Feldweg / die „Westspange"** geführt (großer Umweg am Feldrand),
  statt direkt über die Straßen (Beethovenstraße/Mozartstraße). Ursache
  wahrscheinlich: OSRM-„driving" bezieht als Track/Feldweg getaggte Wege ein bzw.
  wählt die (vermeintlich) schnellste statt der auf Straßen kürzesten Strecke.
  Ziel: Feldwege/Tracks ausschließen (nur richtige Straßen) und die kurze
  Straßenverbindung nehmen. Prüfen, ob OSRM-Profil/Parameter das leisten
  (z. B. `exclude`, anderes Profil) oder ein anderer Routing-Ansatz nötig ist.

### [x] GPS-Standortprüfung an den Stationen (Muss)

**Status:** erledigt mit index v1.41.0 / station v1.5.0 (2026-12-23) · ursprünglich am 2026-12-23 vom Nutzer als **Muss** festgelegt (zweiter
Prüfbericht, Punkt J) · gebündelt umsetzen · Priorität: hoch · ersetzt die
frühere Fassung „später fachlich ausarbeiten"

- **Ziel:** `station.html` öffnet eine Station erst, wenn das Gerät im
  eingestellten **GPS-Radius** um den Kartenpunkt der Station ist. Vorher
  erscheint ein Hinweis, dass die Besatzung noch nicht an der Station ist.
- **Festgelegt:**
  - **Kartenpunkt und Radius je Station werden exportiert** (heute fehlt beides
    im Export; das Feld „GPS-Radius" der Routenplanung bekommt damit seine
    Funktion).
  - **Station ohne Kartenpunkt gilt als unvollständig** und stoppt den Export.
  - **Bei GPS-Problemen hilft der Mastercode** (Übungsleitung).
- **Randbedingungen / „Nicht ändern":** keine Standortdaten speichern oder
  übertragen (Prüfung nur lokal im Browser) · QR-Link bleibt
  `station.html?s=<echte-station>&fhz=<fahrzeug-id>` · Laufnummer und echte
  Stationsnummer getrennt lassen · Alt-Exporte ohne Koordinaten bleiben lesbar ·
  `CLAUDE.md` (Datenmodell, Vollständigkeit) beim Umsetzen mit anpassen.
- **Vorlage:** Repository `schnitzeljagd`, `js/station-view.js` (dort ist die
  Umkreisprüfung bereits gebaut).
- **Vorab klären:** Verhalten bei ungenauer Ortung/verweigerter Freigabe
  (Hinweistext) · Koordinaten stehen dann in der öffentlichen Datei.

### [ ] Positionscode-Liste für ELW / Übungsleitung — Druck/Export (Restpunkt)

**Status:** teilweise erledigt · Anzeige mit index.html v1.28.0 umgesetzt

- **Erledigt (v1.28.0):** Anzeige der Positionscodes je Fahrzeug/Station in den
  Fahrzeugkarten im Bereich „Lösungssatz" (Laufnummer · Station/Aufgabe ·
  Positionscode · Lösungszeichen).
- **Noch offen:** kompakte **Druck-/Export-Ansicht** der Liste (z. B. im Bereich
  „Druck / Export"), ggf. Kopieren.
- **Vorab klären:** nach Fahrzeug oder Station gruppieren? · mit Lösungszeichen
  drucken? · Kopieren/Export sinnvoll?
- **Randbedingungen:** Positionscode-Format `W<Wortnummer>P<Zeichenposition>` nicht
  ändern · Codes exakt passend zu station.html · Lösungssatz nie im Klartext in
  `data/uebung.json` · nur für ELW/Übungsleitung, nicht für Teilnehmer.

### [x] Funkaufträge: vorgegebener Funkkanal je Funkauftrag

**Status:** erledigt mit index v1.40.0 / station v1.4.0 · Auswahl je Kanalzeile getrennt nach TMO/DMO, Anzeige bei Sender **und** Empfänger auf der Stationsseite, nicht in `elw.html` (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (aus dem Prüfbericht, vom Nutzer
ausgewählt) · gebündelt mit dem nächsten Patch umsetzen · Priorität: mittel

- **Ziel:** Je Funkauftrag kann im Planungstool ein Funkkanal vorgegeben werden.
  Die Stationsseite zeigt ihn dem Sender in der Karte „Funkauftrag" mit an
  (z. B. „… per Funk an LF durchgeben, auf <Kanal>"), damit die Besatzung auch
  das Umschalten am Gerät übt.
- **Randbedingungen / „Nicht ändern":**
  - Zur Auswahl stehen **ausschließlich die Funkkanäle aus den Grunddaten der
    jeweiligen Übung** (`radioChannels`, TMO/DMO). **Keine fest hinterlegten
    Kanäle** im Code, keine Beispielwerte.
  - Kanalvorgabe ist **optional**; ohne Vorgabe bleibt die Anzeige wie bisher
    (Alt-Exporte und alte Leser kompatibel, neues Exportfeld optional).
  - Wird ein in einem Funkauftrag gewählter Kanal in den Grunddaten geändert
    oder gelöscht, muss das im Funkauftrag sichtbar werden (kein verwaister
    Kanal im Export).
  - Reine Anzeige: keine Prüfung, ob der Kanal eingehalten wurde. Funkwort-,
    Hash- und Gate-Logik sowie `from`/`to` unverändert.
- **Vorab klären:** Anzeige auch beim Empfänger und in `elw.html`? · Auswahl je
  Kanalzeile getrennt nach TMO/DMO oder ganze Zeile?

### [x] Planung: Erinnerung an die Sicherung (Planung exportieren)

**Status:** erledigt mit index v1.40.0 · gelber Knopf „Planung sichern" in der Kopfzeile (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (aus dem Prüfbericht, Punkt 3, vom
Nutzer ausgewählt) · gebündelt mit dem nächsten Patch umsetzen · Priorität: mittel

- **Ziel:** Das Planungstool erinnert an die Sicherung der Planung, wenn seit
  dem letzten „Planung exportieren" Änderungen gemacht wurden. Die Erinnerung
  führt mit einem Klick zum vorhandenen Export (Sicherungsdatei im
  Download-Ordner).
- **Randbedingungen / „Nicht ändern":**
  - **Nur die Erinnerung.** Kein automatisches Schreiben in einen gewählten
    Ordner (File System Access), keine zweite Kopie im Browser, kein Server.
  - Vorhandenen Export „Planung exportieren" und das Format der Planungsdatei
    unverändert weiterverwenden.
  - Nicht blockierend, kein Dialog bei jeder Eingabe.
  - Nur `index.html`; `data/uebung.json`, `station.html`, `elw.html` unberührt.
- **Vorab klären:** Ort und Form der Erinnerung (Kopfzeile, Übersicht oder beim
  Schließen der Seite) · Meldung bei fehlgeschlagenem Speichern im Browser mit
  aufnehmen? (im Prüfbericht Teil von Punkt 3, vom Nutzer nicht ausdrücklich
  gewählt)

### [x] Lösungssatz: Zeichen je Fahrzeug gemischt auf die Stationen verteilen

**Status:** erledigt mit index v1.40.0 / station v1.4.0 · Mischung fest je Übungstitel, Datum, Fahrzeug und Stationszahl; Stationsseite nennt den Positionscode beim Zeichen zum Mitnotieren (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 1, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: hoch

- **Ziel:** Innerhalb eines Fahrzeugs liegen die Zeichen nicht mehr in
  Routenreihenfolge (W1P1, W1P2, …), sondern gemischt auf seinen Stationen, damit
  der nächste Positionscode nicht erratbar ist. Zusätzlich **nicht blockierende
  Warnung** im Planungstool, wenn eine Station ohne Funken lösbar ist (kein
  ELW-Rückwort/Funkwort als Freigabe vor der Code-Eingabe).
- **Randbedingungen / „Nicht ändern":**
  - **Positionscode bleibt die Position des Zeichens im Lösungssatz**
    (`W<Wort>P<Position>`), Format und Erzeugung (`loesungCodeMap`) unverändert.
  - Feste Zeichenblöcke je Fahrzeug bleiben (kein Mischen über Fahrzeuge).
  - Vorgabewörter der Übungsleitung, Routenplanung, QR-Links unverändert.
  - `station.html` vergleicht weiter nur Strings; Lösungssatz nie im Klartext
    exportieren.
- **Vorab klären:** Mischung stabil halten (gleiche Planung → gleiche
  Verteilung, kein Neuwürfeln bei jedem Export) · Darstellung in der
  Lösungssatz-Übersicht.

### [x] station.html: verständliche Meldung bei Ladefehler mit „Erneut versuchen"

**Status:** erledigt mit station v1.4.0 (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 5, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Kommen die Übungsdaten nicht an, nennt die Stationsseite fehlenden
  Empfang als möglichen Grund und bietet eine Schaltfläche „Erneut versuchen".
- **Randbedingungen / „Nicht ändern":** Kein Offline-Speicher, kein
  localStorage; Gate-/Code-Logik unverändert; nur `station.html`.

### [x] Export: Abbruch bei zu kurzem Lösungssatz

**Status:** erledigt mit index v1.40.0 (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 6, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Reicht der Lösungssatz nicht für alle aktiven Fahrzeuge × Stationen,
  bricht der `data/uebung.json`-Export ab und nennt die Zahl der fehlenden
  Zeichen (analog zur `invalid-start`-Prüfung).
- **Randbedingungen / „Nicht ändern":** **Zu lange Sätze bleiben erlaubt**
  (Rest = Vorgabewörter der Übungsleitung). Vorhandene Anzeige „Fehlen: X" im
  Bereich Lösungssatz bleibt.

### [x] elw.html: einklappbare Fahrzeuge, Stand und Uhrzeiten

**Status:** erledigt mit elw v1.5.0 (2026-12-23), Entwurf vom Nutzer freigegeben · ursprünglich vorgemerkt am 2026-12-23 (Prüfbericht Punkt 8, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Fahrzeugkarten einklappbar, je Fahrzeug Stand „n von N erledigt",
  dazu Uhrzeit für „Auftrag erteilt" und „erledigt".
- **Randbedingungen / „Nicht ändern":**
  - **Vor dem Bau dem Nutzer einen Entwurf zeigen.**
  - Status weiter nur lokal (localStorage), keine Online-Übertragung.
  - Kein Lösungssatz/`char` in `elw.html`.
  - Die weiter unten vorgemerkten ELW-Wünsche (Stationsübersicht, Links/QR je
    Fahrzeug) bleiben davon unberührt.

### [x] station.html: Hell-Dunkel-Umschalter und deutlichere Beschriftungen

**Status:** erledigt mit station v1.4.0 · Wahl wird je Gerät gemerkt (`station_ansicht_v1`) (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 10, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: niedrig

- **Ziel:** Umschalter auf helle Darstellung für Übungen bei Tageslicht; kleine
  Beschriftungen (`--text-faint`) kontrastreicher.
- **Randbedingungen / „Nicht ändern":** **Dunkel bleibt Standard.** Token-Werte
  des Styleguides für die dunkle Ansicht unverändert; helle Ansicht als eigener
  Token-Satz, gedeckte Töne.
- **Vorab klären:** Merken der Wahl (die Stationsseite nutzt bisher kein
  localStorage) oder Umschalten je Seitenaufruf.

### [x] Export: Name der Übungsleitung nicht mehr exportieren

**Status:** erledigt mit index v1.40.0 (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 12, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** `meta.leader` bleibt nur in der Planung und entfällt im
  `data/uebung.json`-Export; `elw.html` zeigt ohne Namen eine Kopfkarte ohne
  Lücke.
- **Randbedingungen / „Nicht ändern":** Alt-Exporte mit `leader` bleiben
  lesbar. `CLAUDE.md` (Datenmodell) beim Umsetzen mit anpassen. Der Name bleibt
  im bisherigen Git-Verlauf stehen.

### [x] Planungstool: Knopf „Übung testen" schaltet den Export frei

**Status:** erledigt mit index v1.40.0 / station v1.4.0 · bedient die echte `station.html` im unsichtbaren Rahmen, kein doppelter Code (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 15, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: hoch – vor den übrigen Punkten

- **Ziel:** Knopf „Übung testen" im Bereich Druck/Export spielt die Übung durch
  (jedes aktive Fahrzeug, jede Station: Rätselantwort, Funkwort, Positionscode →
  Zeichen erscheint) und zeigt das Ergebnis grün oder rot als Liste. Der Export
  der Stationsdaten (`data/uebung.json`) ist **gesperrt, bis der Test bestanden
  ist**, und sperrt sich nach jeder Änderung an der Planung wieder.
- **Randbedingungen / „Nicht ändern":**
  - **„Planung exportieren" (Sicherung) bleibt immer offen.**
  - **Kein Test bei GitHub** (keine Actions/CI).
  - Derselbe Test dient bei Umbauten am Tool als Kontrolle mit einer Testübung;
    keine Testdaten in Live-Dateien.
  - Bestehende Export-Prüfungen (Vollständigkeit, `invalid-start`) bleiben.
- **Vorab klären:** Test nutzt die echte Freischaltlogik von `station.html`
  (Hash-/Code-Vergleich) – wie ohne doppelten Code einbinden?

### [x] Handbuch (`MANUAL_CONTENT`) füllen

**Status:** erledigt mit index v1.40.0 (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 20, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: niedrig – ganz zum Schluss

- **Ziel:** Die eingebaute Bedienungsanleitung des Planungstools schreiben
  (Agent `handbuch`); bisher sind alle Kapitel leer.
- **Randbedingungen:** Erst nach Umsetzung der übrigen vorgemerkten Punkte,
  damit der neue Stand beschrieben wird.

### [x] Stationsplanung: leeres Rätsel / leere Auswahlfrage gilt als unvollständig

**Status:** erledigt mit index v1.40.0 (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 21, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Ist bei Aufgabentyp Rätsel oder Multiple-Choice kein Inhalt gepflegt
  (Frage, Optionen, richtige Antwort bzw. Antwortwort), steht die Station auf
  „in Bearbeitung" und der Export stoppt (`isStationComplete`).
- **Randbedingungen / „Nicht ändern":** Gilt je Aufgaben-Block. Im Test am
  2026-12-23 bestätigt: Station mit leerem MC-Block zählte als vollständig und
  wurde ohne Aufgabe exportiert.

### [x] Routenplanung: Ort der Adresssuche wählbar

**Status:** erledigt mit index v1.40.0 (2026-12-23) · ursprünglich · vorgemerkt am 2026-12-23 (Prüfbericht Punkt 22, vom Nutzer
ausgewählt) · gebündelt umsetzen · Priorität: niedrig

- **Ziel:** Die Adresssuche in der Karte hängt nicht mehr fest „Neuhof,
  Landkreis Fulda, Hessen" an; der Ort ist wählbar (für Übungen am Rand von
  Neuhof bzw. in Nachbargemeinden).
- **Randbedingungen / „Nicht ändern":** Laut Nutzer (2026-12-23, letzte
  Fassung) hat die Auswahl **nur zwei Einträge: „Neuhof" (voreingestellt) und
  „Anderer Ort" mit Eingabefeld.** **Keine weiteren Gemeinden fest
  hinterlegen** (die zwischenzeitlich genannte Liste Flieden/Kalbach ist damit
  ersetzt).
- **Vorab klären:** Nur noch die Platzierung. Vorschlag: Auswahl neben dem
  Suchfeld in der Karte.

### [x] Planungstool: Vorschau der Stationsseite

**Status:** erledigt mit index v1.41.0 (2026-12-23) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt A,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Im Planungstool Fahrzeug und Station wählen und die Ansicht der
  Besatzung direkt aus der Planung sehen, ohne vorher zu veröffentlichen.
- **Randbedingungen / „Nicht ändern":** Ergänzt „Übung testen" (prüft das
  Freischalten), ersetzt es nicht. Darstellung muss der echten `station.html`
  entsprechen; `data/uebung.json` unberührt.

### [x] Funkaufträge an feste Stationskennung binden

**Status:** erledigt mit index v1.41.0 (2026-12-23) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt B,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: hoch

- **Ziel:** Funkaufträge hängen an der festen Kennung der Station (`id`) statt
  an der Stationsnummer und wandern beim **Löschen und Verschieben** von
  Stationen mit. Vor dem Löschen einer Station nennt das Tool die betroffenen
  Funkaufträge.
- **Randbedingungen / „Nicht ändern":** Bestehende Planungen beim Laden
  migrieren. Export (`relaySend`/`relayRecv`/`relayElw`) und QR-Logik (echte
  Stationsnummer) unverändert. Im Test am 2026-12-23 zeigte ein Funkauftrag
  nach dem Löschen von Station 1 ohne Meldung auf eine andere Station.

### [x] Stationsplanung: Zählung und Fahrzeugrouten sofort aktualisieren

**Status:** erledigt mit index v1.41.0 (2026-12-23) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt D,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Zählung „Stationen vollständig" und Liste „Automatische
  Fahrzeugrouten" nach jeder Änderung (z. B. Adresse) neu aufbauen, nicht erst
  nach dem Neuladen.

### [x] Druck/Export: Abgleich der Planung mit dem Live-Stand

**Status:** erledigt mit index v1.41.0 (2026-12-23) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt E,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Der Bereich Druck/Export liest die veröffentlichte
  `data/uebung.json` und vergleicht sie **inhaltlich** mit der Planung:
  gleich → grün, abweichend → gelb, sonst „Live-Stand nicht abrufbar".
- **Randbedingungen / „Nicht ändern":** Muss auch **nach einem Import** einer
  Planung stimmen (Vergleich über den Inhalt, nicht über einen gemerkten
  Zeitpunkt). **Lädt nichts hoch**, nur lesend. Lösungssatz weiterhin nie im
  Klartext in der Datei.

### [x] Lösungssatz: längerer Satz gilt als fertig

**Status:** erledigt mit index v1.41.0 · testweise, zurücknehmbar über `LANGER_SATZ_IST_FERTIG` (2026-12-23) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt F,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Ist der Satz länger als die Zahl der Plätze, gilt der Bereich als
  vollständig und zeigt neutral z. B. „8 Zeichen für die Übungsleitung" statt
  rot „Zu viel: 8" (stellt das Verhalten von v1.19 wieder her).
- **Randbedingungen:** **Zum Testen einbauen und schauen, wie es läuft** – so
  bauen, dass es leicht zurückgenommen werden kann. Verteilung und
  Vorgabewörter unverändert.

### [x] Stationsplanung: je Station anzeigen, was fehlt

**Status:** erledigt mit index v1.41.0 (2026-12-23), Darstellung vom Nutzer freigegeben (Liste klappt unter der Status-Pille auf) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt H,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: mittel

- **Ziel:** Bei einer unvollständigen Station steht der Grund (z. B. „Adresse
  fehlt") mit Sprung zum passenden Feld, auch wenn es in einem anderen Bereich
  liegt.
- **Randbedingungen:** **Darstellung vor dem Bau dem Nutzer zeigen.**

### [x] Funkaufträge: Erklärtext kürzen

**Status:** erledigt mit index v1.41.0 (2026-12-23) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt L,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: niedrig

- **Ziel:** Erklärtext im Bereich Funkaufträge ersetzen durch: „Der Sender
  sieht das Wort an seiner Station und funkt es. Der Empfänger gibt es ein, dann
  wird der Code frei." Der übrige Inhalt kommt ins Handbuch.

### [x] Grunddaten: „Gespeichert um …" statt Knopf „Speichern"

**Status:** erledigt mit index v1.41.0 (2026-12-23) · ursprünglich vorgemerkt am 2026-12-23 (zweiter Prüfbericht, Punkt M,
vom Nutzer ausgewählt) · gebündelt umsetzen · Priorität: niedrig

- **Ziel:** Knopf „Speichern" in den Grunddaten entfällt; stattdessen steht
  nach jeder automatischen Speicherung „Gespeichert um <Uhrzeit>".

Die Punkte C und G des zweiten Prüfberichts sind die Einträge „leeres Rätsel"
und „zu kurzer Lösungssatz" weiter oben.

### Aus dem Prüfbericht vom 2026-12-23 gestrichen (nicht umsetzen)

Vom Nutzer am 2026-12-23 abgelehnt: 2 (Schritte nach Neuladen merken),
4 (längerer Mastercode / Schutz der ELW-Ansicht), 7 (Warnung nach QR-Druck),
9 (Wartezeit bei Auswahlfragen), 11 (Hilfe beim Veröffentlichen – läuft über
„hochladen" im Chat), 13 (Zeichen zusätzlich verschlüsseln), 14 (gemeinsamen
Code zusammenlegen), 16 (Leaflet selbst ablegen), 17 (Planungstool am Handy –
geplant wird nur am PC), 18 (Sammelzettel – Besatzungen schreiben selbst mit),
Beobachtungsbogen Funkdisziplin, Musterlösung Lagemeldung.

Aus dem zweiten Prüfbericht gestrichen: I (Koordinaten von Hand eintragen),
K (Laufnummer in der Stationsauswahl der Funkaufträge – Zuordnung bleibt im
Hintergrund), N (weitere Fahrzeuge anlegen), O (Einsatzort auf der QR-Karte),
P (Prüfliste für QR-Karten).

### [ ] ELW-Koordination – Ausbauideen (Folgepunkte)

**Status:** offen · Grundseite `elw.html` erledigt (siehe „Erledigt"), Ausbau später

- **Stations-Übersicht** (je Station: welche Fahrzeuge mit Laufnummer, Adresse,
  Lagebild groß per Lightbox).
- **Link-/QR-Liste je Fahrzeug** direkt vom ELW-Gerät (station.html-Links).
- **Weitere Rollen/Aufgaben**, „damit jeder etwas zu tun hat" (offen für Ideen).
- **Randbedingungen:** kein Lösungssatz/`char` auf `elw.html` · gleiche Optik/Tokens ·
  keine Online-Übertragung · QR-/Stationslogik nicht beschädigen.

---

## Erledigt

### [x] station.html: uneinheitlicher Abstand zwischen den Karten

**Status:** erledigt mit station.html v1.3.0 (vorgemerkt am 2026-07-19).

- Die gestapelten Karten beziehen ihren Abstand jetzt aus **einer** Quelle:
  `#content` ist ein Flex-Container mit `gap:16px`; die einzelnen
  `margin-top`-Regeln (`.code-card`, `.mc-card`, `.relay-send-card`,
  `.relay-recv-card`, `.master-card`) und die `margin-bottom` der Topbar sind
  entfallen → einheitlicher Abstand (auch die zuvor regellose `.gate-card`).
  Nur Layout/Tokens, keine Logik. Design-Agent prüft die Optik nach.

### [x] Funkauftrag-Sender-Karte: Hinweis „Empfänger soll Wort notieren" ergänzen

**Status:** erledigt mit station.html v1.3.0 (vorgemerkt am 2026-07-19).

- Unter dem hervorgehobenen Funkwort der Sender-Karte steht jetzt eine gedämpfte
  Hinweiszeile (`.relay-note`, `--text-muted`): **„Weise den Empfänger an, sich
  das Wort zu notieren."** Nur sichtbarer Text; Funklogik/Gate/Datenmodell
  unverändert.

### [x] Export blocken, wenn Stationen „in Bearbeitung" sind (Adresse zählt)

**Status:** erledigt mit index.html v1.38.0 (vorgemerkt am 2026-07-19).

- Der `data/uebung.json`-Export **blockt jetzt hart** (analog `invalid-start`),
  wenn nicht alle Stationen vollständig sind – mit klarer Meldung, welche
  Stationen betroffen sind und welche ohne Einsatzort/Adresse.
- Der **Einsatzort/die Adresse** zählt nun zur Vollständigkeit
  (`isStationComplete` verlangt `deStationAddress`) → eine Station ohne Adresse
  gilt als „in Bearbeitung" und verhindert den Export (wirkt auch auf die
  Status-Pillen, gewollt). Positionscode-/Hash-/Funklogik unberührt; keine
  Beispieladressen.

### [x] Stationsplanung-Übersicht: Spalte „Aufgabenbeschreibung" → „Aufgabentyp"

**Status:** erledigt mit index.html v1.38.0 (vorgemerkt am 2026-07-19).

- Die Übersichts-Spalte zeigt statt der (bei Rätsel/MC leeren) Aufgabenbeschreibung
  jetzt den **Aufgabentyp** je Station (Text / Rätsel / Multiple-Choice; mehrere
  Blöcke zusammengefasst, z. B. „Text + Multiple-Choice"). Spaltenkopf „Aufgabentyp".
  Neuer Helfer `stationTaskTypeSummary`; die dadurch ungenutzte `stationTruncate`
  entfernt. Nur Übersicht; Detail-Editor/Datenmodell/Export unverändert.

### [x] Funkauftrag-Editor: Labels „Von"/„An" → „Sender"/„Empfänger"

**Status:** erledigt mit index.html v1.38.0 (vorgemerkt am 2026-07-19).

- Die Feld-Überschriften im Funkauftrag-Editor heißen jetzt **„Sender"** (statt
  „Von …") und **„Empfänger"** (statt „An …"); der Klammer-Zusatz ist in den
  `title` gewandert. Bereichs-Hilfetext und ELW-Hinweiszeile ziehen nach.
  Datenmodell (`from`/`to`, `role`), Export und Handler unverändert. (Handbuch
  ggf. nachziehen – Begriffe projektweit konsistent.)

### [x] Stations-Detail: Pflichtfeld „ELW zeigt Positionscode direkt" entfernen

**Status:** erledigt mit index v1.37.0 (vorgemerkt am 2026-06-09, Umsetzung vom
Nutzer freigegeben) · Branch `claude/funny-lovelace-Ljjaw`.

- **Zuschnitt:** Das Auswahlfeld (`detElwDirect` inkl. Fehlermeldung/Handler und
  der `hasRiddle`-Einblendung) ist ersatzlos aus dem Stations-Detail entfernt;
  die Pflicht-Bedingung in `isStationComplete` ist gestrichen.
- **Antworten auf die damaligen Klärungsfragen:**
  - *Datenfeld ganz raus oder nur UI?* → Nur das Eingabefeld verschwindet;
    `stations[].elwCodeDirect` bleibt intern und im Export erhalten, fest
    `false` (= Code erst nach Klick „Code anzeigen"). `normalizeStation`
    vereinheitlicht dabei auch früher gespeicherte `true`-Werte auf `false`
    (bewusster Nutzer-Entscheid, im CHANGELOG vermerkt).
  - *Verhalten in `elw.html`?* → Unverändert (kein Code-Patch dort): Code
    erscheint erst nach Klick „Code anzeigen" bzw. nach Funkwort-Eingabe;
    Alt-Exporte mit `true` funktionieren weiter.
  - *Validierung/Pflichtfeld-Logik?* → Komplett entfernt (Feld, Fehlermeldung
    `detElwDirectErr`, `syncDirectError`, Vollständigkeits-Bedingung).
- **Randbedingungen eingehalten:** kein Lösungssatz/`char` auf `elw.html` ·
  Export rückwärtskompatibel (Feld wird weiter geschrieben, konstant `false`).

### [x] Mehrere Aufgaben-Blöcke je Station (fahrzeugabhängige Aufgaben) – live

**Status:** erledigt/live am 2026-07-18 · index v1.36.0 / station v1.1.0
(elw unverändert) · Branch `claude/funny-lovelace-Ljjaw` → `main` (PR #87).

- Kartenbereich „Aufgabe" = **1..n Aufgaben-Blöcke** (`station.tasks[]`): Block 1
  mit Geltungsbereich alle/ausgewählte Fahrzeuge; bei „ausgewählte" verteilen
  weitere Blöcke („+ Weitere Aufgabe hinzufügen") die restlichen Fahrzeuge (Chips
  bieten nur unbeanspruchte Fahrzeuge an). Jeder Block eigener Aufgabentyp
  Text/Rätsel/MC (Nutzerentscheid); unzugeteilte aktive Fahrzeuge → Station
  „in Bearbeitung" + Hinweis (Nutzerentscheid), Export bleibt möglich.
- Export: Rätsel wie bisher je Zelle; NEU `cell.task`/`cell.mc` bei „ausgewählt";
  „alle"-Fall weiter über `stations[].task`/`mc` (alte Leser kompatibel,
  Ein-Block-Altdaten byte-identisch). station.html: Zelle vor Station (Fallback).
- **Vermerk:** `elwCodeDirect` bewusst **stationsglobal** geblieben (das Feld ist
  inzwischen mit index v1.37.0 aus der UI entfernt, siehe eigenen Erledigt-Punkt).
- **Offene Idee:** Vollständigkeit könnte zusätzlich verlangen, dass ein MC-Block
  ≥ 1 wohlgeformte Frage bzw. ein Rätsel-Block ≥ 1 Rätselseite hat (heute wie
  bisher ungeprüft; leere Inhalte fallen beim Export einfach weg).

### [x] Funkaufträge (Funkwort-Weitergabe zwischen Beteiligten) – live

**Status:** erledigt/live am 2026-07-18 · index v1.35.0 / station v1.0.17 /
elw v1.3.0 · Branch `claude/funny-lovelace-Ljjaw` → `main` (PR #87).

- Neuer Bereich „Funkaufträge": ein **Funkwort**, das **Von** (FHZ + Station) **An**
  (anderes FHZ + Station **oder** ELW) per Funk durchgegeben wird. Empfänger gibt es an
  seiner Station ein → **Positionscode** frei (echter Funkverkehr erzwungen).
- Export: Sender-Zelle `relaySend` (Klartext), Empfänger `relayRecv`/`relayElw` (nur
  Hash). station.html: Sender-Karte + Empfänger-Gate. elw.html: ELW-Empfänger-Gate
  (Code erst nach Eingabe des hochgefunkten Worts).
- **Bewusste Aufweichung:** das Funkwort steht im Klartext beim Sender in der Datei
  (muss er lesen) – Obfuscation-Niveau wie der Base64-Payload, der Mechanik inhärent.

### [x] Aufgabentyp Multiple-Choice + Mastercode + Detail-Überarbeitung – live

**Status:** erledigt/live am 2026-07-18 · index v1.34.0 / station v1.0.16 ·
Branch `claude/funny-lovelace-Ljjaw` → `main` (PR #87). Damit auch live:
TMO-Platzhalter „z. B. E18" → „z. B. EG18" (Vormerkung vom 2026-06-09 erledigt).

- **Multiple-Choice-Fragen** als dritter Aufgabentyp je Station (mehrere Fragen,
  Antwortmöglichkeiten + richtige Option). station.html: Fragen-Gate, alle richtig →
  Positionscode frei. Export `stations[].mc` (Optionen Klartext, richtige Option nur
  als Hash).
- **Mastercode der Übungsleitung** (Grunddaten): Override, Export `meta.masterCode`
  (nur Hash). station.html: dezenter Button „Übungsleitung" blendet das Eingabefeld
  ein (sonst verborgen) → korrekter Code zeigt das Lösungszeichen direkt.
- **Stations-Detail** in aufklappbare Abschnitte gegliedert, Hilfetexte gekürzt.
  Mit v1.35.1/v1.35.2 weiter überarbeitet: Karten „Aufgabe" + „Aufgabentyp &
  Freischaltung" zusammengeführt, eigene Karte „Notiz für die Übungsleitung",
  Pflichtfeld heißt **„Stationsüberschrift"**, Aufgabenbeschreibung nur bei
  Aufgabentyp „Text" sichtbar und nur dann exportiert.
- Platzhalter TMO-Funkkanal „z. B. E18" → „z. B. EG18" (erledigt).

### [x] Rätsel-Freischaltung (ELW↔FHZ-Funkverkehr) – live

**Status:** erledigt am 2026-06-07 · index v1.33.0 / station v1.0.15 / elw v1.2.0
(Branch `claude/funny-lovelace-Ljjaw` → `main`).

Freischalt-Rätsel sind jetzt reguläres Live-Feature, gepflegt **je Station** im
Stations-Detail (Aufgabentyp Text/Rätsel, Geltungsbereich alle/ausgewählte Fahrzeuge).
Je Seite FHZ-Rätsel (**Antwort der Besatzung**) und ELW-Rätsel (**Rückwort des ELW**),
**Freitext oder Multiple-Choice**. Gate-Logik stationsseitig (station.html prüft beide
Wörter); elw.html zeigt das ELW-Rätsel als Overlay und den Code direkt/per Klick
(`elwCodeDirect`). Zusätzlich „Lagebild ausblenden" je Station und Funkkanäle in der
QR-Druck-Kopfzeile. Antwortwörter nur als Verschleierungs-Hash exportiert.
Offene Ausbauideen (nicht umgesetzt): Mehrfachversuch/Toleranz-Feinheiten,
zeitlich begrenzte Codes.

### [x] ELW-Koordination als eigene HTML-Seite (`elw.html`)

**Status:** erledigt am 2026-06-07 · `elw.html` v1.0.0 / index.html v1.31.0

Neue lesende Schwesterseite `elw.html` für ELW/Übungsleitung: Übungskopf +
Funkkanäle + je Fahrzeug die Route nach Laufnummer (Einsatzort · Positionscode
verdeckt/„Code anzeigen" · Status „Auftrag erteilt → erledigt", lokal je Gerät).
**Kein Lösungssatz/`char`.** Dafür Export erweitert (`meta.leader`,
`meta.channels`). Ausbauideen → Abschnitt „Offen".

### [x] Stationsplanung: Feld „Kurzbeschreibung / Hinweise" umbenennen

**Status:** erledigt am 2026-06-07 · umgesetzt mit index.html v1.27.1

Label **„Kurzbeschreibung / Hinweise" → „Notiz für die Übungsleitung"** (internes
Feld `description`, nur Label + Platzhalter; Feldname/Logik unverändert).

### [x] Stationsplanung: Begriffe „Aufgabe" / „Aufgabenbeschreibung" + Pflichtfeld

**Status:** erledigt am 2026-06-07 · umgesetzt mit index.html v1.27.0 / station.html v1.0.8

Umsetzung: Tabelle/Detail-Labels umbenannt („Bezeichnung"→„Aufgabe",
„Aufgabe kurz"/„Aufgabe der Station"→„Aufgabenbeschreibung"); „Aufgabe" (intern
`title`) ist Pflichtfeld mit `*`, Inline-Fehlermeldung „Bitte eine Aufgabe
eintragen." und steuert die Vollständigkeit; „Aufgabenbeschreibung" (intern
`task`) optional. station.html zieht mit (Block „Aufgabe" oben, sofern Titel
hinterlegt; bisherige Karte heißt „Aufgabenbeschreibung"). Interne Feldnamen
unverändert (`title`/`task`), bestehende Daten bleiben erhalten.
