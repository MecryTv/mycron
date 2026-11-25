---
id: W-0053
title: "CI rot: works Selbsttest, Schritt Selbsttest mit Browser, Selbsttest"
type: bug
priority: P4
status: erledigt
effort:
risk:
created: 2026-11-24
updated: 2026-11-25
due:
completed: 2026-11-25
milestone:
branch: fix/w-0053-ci-rot-works-selbsttest
tags: []
blocked_by: []
blocks: []
related: [W-0062, W-0060]
source: ci-watch
incomplete: false
---

# CI rot: works Selbsttest, Schritt Selbsttest mit Browser, Selbsttest

## Zusammenfassung
<!-- Ein Satz: Was geht kaputt, wo, mit welcher Auswirkung? -->

## Beschreibung
Vom CI-Wächter angelegt: CI rot für Commit 85ecc2a in MecryTv/mycron.

Rote Jobs:
- Board im Browser (Schritt Selbsttest mit Browser): https://github.com/MecryTv/mycron/actions/runs/45486887051/job/138774531223
- Node 22 auf macos-latest (Schritt Selbsttest): https://github.com/MecryTv/mycron/actions/runs/45486887051/job/138774531625

Die Fehlerstelle steht unter Logs, soweit GitHub sie herausgibt (ohne GITHUB_TOKEN nur die Annotationen). Den ganzen Log zeigen die Links.

## Reproduktion
<!-- Nummerierte Schritte, die den Fehler zuverlässig auslösen. Häufigkeit angeben (immer, manchmal, einmalig). -->
1. Browser-Job: ein Test liest config.json, während das Board sie schreibt (writeJson nicht in einem Zug), „Unexpected end of JSON input“.
2. macOS-Job: nach board --stop bleibt eine server.json, deren PID schon einem anderen Prozess gehört; der nächste Start meldet den alten Port („Belegter letzter Port nicht ausgewichen“). Beides selten, nur in der CI.

## Erwartetes Verhalten

## Tatsächliches Verhalten

## Umgebung
<!-- Version, Branch, Betriebssystem, Browser, Node-Version, Konfiguration. -->

## Logs und Fehlermeldungen
```
Process completed with exit code 1.
Selbsttest: Discord: Dialog Discord-Bot im Browser mit Reitern, Vorschau, Kanalwahl und Einrichtung (W-0038): Unexpected end of JSON input
Selbsttest: Board merkt sich seinen Port: Neustart ohne --port, belegter Port weicht aus: Belegter letzter Port nicht ausgewichen: Live-Board läuft: http://127.0.0.1:48488/
```

## Ursache
<!-- Nach der Analyse ausfüllen: Root Cause, nicht nur das Symptom. -->
Zwei Ursachen, beide inzwischen nachgewiesen: Der Browser-Job scheiterte an der halb geschriebenen Datei aus writeJson (W-0060). Der macOS-Job an einer veralteten server.json mit neu vergebener PID: Die in diesem Bug eingebaute Diagnose zeigte beim Ausliefern von W-0059 genau dieses Bild (Blocker hielt 48259, der neue Server lief richtig auf 48260, das CLI meldete 48259 aus der alten Datei), behoben mit W-0062.

## Lösung
<!-- Was wurde geändert und warum genau so? -->
Kein eigener Fix in diesem Bug: W-0060 (writeJson schreibt über eine Zwischendatei) und W-0062 (liveServer prüft über /tabs, ob hinter server.json wirklich ein works-Board steckt; waitForServer zählt nur den gestarteten Prozess). Hier dazu die Diagnose im Port-Schritt (Blocker, server.json, Ende von server.log), die bleibt. Seit W-0062 vier CI-Läufe in Folge grün (156dfc7, df433a3, 64c5833, e701d6f).

## Akzeptanzkriterien
- [x] Der Fehler lässt sich mit den Reproduktionsschritten nicht mehr auslösen
- [x] Regressionstest deckt den Fall ab oder der Verzicht ist begründet

## Betroffene Dateien

## Assets
<!-- Screenshots des Fehlers mit --kind fehler, nach dem Fix mit --kind nachher. -->

## Offene Fragen

## Übergabe
Abgeschlossen am 2026-11-25. Keine offene Übergabe.

## Verlauf
- 2026-11-24: Aufgabe angelegt
- 2026-11-25: Annotationen der beiden roten Jobs (85ecc2a) gelesen: Der Browser-Job scheiterte an „Unexpected end of JSON input“, das ist die halbe Datei aus writeJson und mit W-0060 behoben. Offen bleibt nur macOS: „Belegter letzter Port nicht ausgewichen: Live-Board läuft: http://127.0.0.1:48488/“, einmal in sechs CI-Läufen, seither grün. Lokal nicht nachzustellen; die Ursache ist aus den Annotationen nicht zu erkennen.
- 2026-11-25: Priorität: P2 → P4
- 2026-11-25: Nutzer: Diagnose in den Test einbauen (server.json und Ende von server.log bei einem Fehler) und auf P4, bis es wieder auftritt.
- 2026-11-25: Gestartet (Status: backlog → in-arbeit)
- 2026-11-25: Diagnose eingebaut (test(W-0053) auf main): Bei einem Fehler nennt der Port-Schritt Blocker-Zustand, server.json und die letzten 8 Zeilen von server.log. Aufgabe bleibt offen (P4), bis der Fehler wieder auftritt; dann die Meldung aus der CI auswerten.
- 2026-11-25: Status: in-arbeit → backlog (Grund: Diagnose eingebaut, wartet auf erneutes Auftreten)
- 2026-11-25: Übergabe aktualisiert
- 2026-11-25: Beziehung: W-0062 related
- 2026-11-25: Beziehung: related W-0060
- 2026-11-25: Akzeptanzkriterien: "Der Fehler lässt sich mit den Reproduktionsschritten nicht mehr auslösen" abgehakt
- 2026-11-25: Akzeptanzkriterien: "Regressionstest deckt den Fall ab oder der Verzicht ist begründet" abgehakt
- 2026-11-25: Abgeschlossen: Ursachen über W-0060 und W-0062 behoben; Diagnose bleibt im Test. Seit W-0062 vier grüne CI-Läufe.
- 2026-11-25: Übergabe aktualisiert
- 2026-11-25: Abgeschlossen (Status: backlog → erledigt), DoD bestätigt
