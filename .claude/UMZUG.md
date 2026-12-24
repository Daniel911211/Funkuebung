# Umzug auf das gemeinsame Team – Funkuebung

**Umgestellt am 24.12.2026.** Die alten Dateien sind gelöscht und stehen im Git-Verlauf.


Stand: 2026-12-24, Branch `claude/neues-team`. Die alten Helfer sind noch da,
Verweise sind noch nicht geändert. Nach dem Umzug kann diese Datei weg.

**Wichtig:** Diesen Branch erst zusammen mit dem Löschen der alten Helfer und den
neuen Verweisen nach `main` bringen. Sonst gibt es zwei Teams nebeneinander, und
`CLAUDE.md` nennt noch die alten Namen.

## Alter Helfer → neuer Ort

| Alt (`.claude/agents/`) | Neue Rolle | Wissen steht in |
| --- | --- | --- |
| `design.md` | Designer | `.claude/TEAMWISSEN.md`, „Designer“ |
| `handbuch.md` | Doku | `.claude/TEAMWISSEN.md`, „Doku“ |
| `programmierer.md` | Entwickler | `.claude/TEAMWISSEN.md`, „Entwickler“ |
| `pruefer.md` | Prüfer | `.claude/teamwissen/pruefer.md` |
| `test.md` | Tester | `.claude/teamwissen/tester.md` |
| `uebungsdesigner.md` | Sonderrolle, bleibt | gleiche Datei, nur Namen und Verweise angepasst |

Gemeinsame Regeln (Übungsdaten, Commit-Verbot, Sicherheitsmodell, App-Block)
stehen einmal unter „Alle“. Ablauf und Einsatzregeln der Helfer stehen unter
„Teamleiter“. Für den Planer gab es keinen alten Helfer; sein Abschnitt enthält
nur Regeln aus `CLAUDE.md`, `BACKLOG.md` und `programmierer.md`.

## Weggelassen

| Was | Grund |
| --- | --- |
| Direkte Gespräche der Helfer untereinander | Die neuen Rollen sprechen nur mit dem Teamleiter. Der Inhalt (wer bekommt was) steht bei „Teamleiter“. |
| Designer setzt selbst im Code um und meldet an den Programmierer | Der neue Designer ändert keinen Code. |
| Design-Token-Namen, Button-Farben und Layout im Einzelnen (`design`, `pruefer`) | Stehen vollständig in `CLAUDE.md`, darauf wird verwiesen. |
| „1.37.0 bei Erstbefüllung“ und „Objekt mit echten Inhalten füllen“ (`handbuch`) | Überholt: Handbuch ist seit index v1.40.0 gefüllt. |
| Vorstellungstexte der Helfer, „erst CLAUDE.md lesen“, „bereit zur Prüfung“ melden | Steht in den allgemeinen Rollen oder ergibt sich aus dem Ablauf. |

Neu ergänzt: Der Tester übernimmt keine Inhalte aus `data/uebung.json` in den Bericht.

## Nach Freigabe löschen

- `.claude/agents/design.md`
- `.claude/agents/handbuch.md`
- `.claude/agents/programmierer.md`
- `.claude/agents/pruefer.md`
- `.claude/agents/test.md`

`.claude/agents/uebungsdesigner.md` bleibt.

## Verweise anpassen

| Datei, Zeile | Alt | Neu |
| --- | --- | --- |
| `CLAUDE.md` 36–38 | „Projekt-Agenten (`.claude/agents/`)“, „Feste Subagenten …“ | „Team“: gemeinsames Team aus dem Plugin `daniels-werkzeuge`, Projektwissen in `.claude/TEAMWISSEN.md` |
| `CLAUDE.md` 39–43 | `programmierer`, `design` (setzt um), `handbuch` | Entwickler; Designer (macht Vorgaben, ändert keinen Code); Doku (schreibt das eingebaute Handbuch) |
| `CLAUDE.md` 44–48 | `pruefer`, `test` | Prüfer (jeder Patch), Tester (nur auf Anforderung) |
| `CLAUDE.md` 49 | `uebungsdesigner` | bleibt, Zusatz „Sonderrolle in `.claude/agents/`“ |
| `CLAUDE.md` 51–55 | „Hauptsitzung“, „Programmierer bündelt …“, „Test-Agent“ | Teamleiter; Entwickler bündelt; Tester. Commit-Regel und Schutz von `data/uebung.json` im Wortlaut behalten |
| `index.html` 7362 | Kommentar „(Agent „handbuch“)“ | „(Rolle Doku)“. Nur Kommentar, beim nächsten regulären Patch mitnehmen |
| `BACKLOG.md` 242, 402 | „Agent `handbuch`“, „Design-Agent“ | nicht ändern: erledigte Einträge, Verlauf |

`CHANGELOG.md`, `station.html`, `elw.html` und `.claude/settings.json` nennen
keinen Helfer.

## Widersprüche und Fragen an den Nutzer

1. **Tester:** Bisher nur auf Anforderung. Das neue Team testet sonst nach jeder
   Änderung am Verhalten. Übernommen ist die alte Regel. Soll sie bleiben?
2. **Prüfer:** Bisher nach jedem Patch. Das neue Team nimmt ihn sonst nur bei
   großen Sachen. Übernommen ist die alte Regel. Soll sie bleiben?
3. **Handbuch:** Die Doku ändert sonst keinen Code. Das Handbuch steht aber in
   `index.html`. Eingetragen ist eine enge Ausnahme (nur Handbuchtext, Version,
   Kopfzeile). Einverstanden, oder soll die Doku nur den Text liefern und der
   Entwickler ihn einbauen?
4. **Commit:** Der neue Entwickler speichert sonst selbst mit git. Hier bleibt es
   beim Verbot. Einverstanden?
5. **Drehbuch mit Lösungen:** Laut alter Datei darf „die Hauptsitzung/der Nutzer“
   die Ablage im öffentlichen Repo erlauben. Soll das künftig nur der Nutzer dürfen?
6. **Begriffe in `CLAUDE.md`:** Zeile 34 sagt, das Feld heißt seit v1.35.2
   „Stationsüberschrift“. Zeile 142 und 151–152 nennen es noch „Aufgabe“. Die
   alten Helfer nutzten „Stationsüberschrift“, das ist übernommen. `CLAUDE.md`
   angleichen?
7. **Bereiche in `CLAUDE.md`:** In der Liste (Zeile 217–218) fehlt „Funkaufträge“,
   im Code steht der Bereich zwischen Lösungssatz und QR-Code-Plan. Ergänzen?
8. **Commit-Endzeile:** `CLAUDE.md` Zeile 384–385 verbietet Modellnamen in Commits.
   Bisherige Commits enthalten trotzdem welche. Was soll gelten?

## Besondere Rechte, die sich ändern

| Rolle | Bisher | Neu |
| --- | --- | --- |
| Designer | durfte Dateien ändern (Edit, Write) | keine Änderungen mehr, nur Vorgaben |
| Tester | durfte Dateien anlegen (Write, nur Scratchpad) | kein Write; Testskripte nur noch über die Befehlszeile ins Scratchpad |
| Prüfer | nur Bash, Read, Grep, Glob | alles außer Edit, Write, NotebookEdit, also auch Internet und verbundene Dienste |
| Entwickler | Bash, Read, Grep, Glob, Edit, Write | alle Werkzeuge |
| Doku | Bash, Read, Grep, Glob, Edit, Write | alle Werkzeuge |
| Übungsdesigner | Bash, Read, Grep, Glob, Write, WebFetch | unverändert |

Kein alter Helfer durfte committen oder hochladen, das bleibt so. Ein festes
Modell oder `omitClaudeMd` war nirgends eingetragen. Die engeren Werkzeuglisten
von Prüfer, Entwickler, Doku und Tester gehen verloren; Schreibverbote über die
Befehlszeile sind wie bisher nur Regeln, keine technische Sperre.
