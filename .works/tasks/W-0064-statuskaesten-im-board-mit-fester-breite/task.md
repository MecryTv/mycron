---
id: W-0064
title: Statuskästen im Board mit fester Breite
type: feature
priority: P3
status: erledigt
effort: S
risk:
created: 2026-12-01
updated: 2026-12-01
due:
completed: 2026-12-01
milestone:
branch: feature/w-0064-statuskaesten-im-board-mit
tags: [ui]
blocked_by: []
blocks: []
related: []
source: manuell
incomplete: false
---

# Statuskästen im Board mit fester Breite

## Ziel
Die Statuskästen haben unabhängig von der Aufgabenzahl immer dieselbe Breite, und ihre Beschriftung ist lesbar.

## Beschreibung
Die Statuskästen oben im Board (Flussleiste) wachsen mit der Anzahl der Aufgaben. Bei 140 erledigten Aufgaben nimmt Erledigt fast die ganze Zeile ein, Backlog und In Arbeit werden abgeschnitten („Bac…“, „In Ar…“). Gewünscht: feste Größe statt dynamisch nach Aufgabenzahl. Wahl des Nutzers: alle Kästen gleich breit über die volle Zeile, auch am Handy.

## Kontext und Problem
board.js setzt je Kasten `--w` auf die Aufgabenzahl, board.css nutzt den Wert als flex-grow. Leere Kästen (`.zero`) schrumpfen zusätzlich auf Inhaltsbreite.

## Nutzerperspektive


## Akzeptanzkriterien
- [x] Alle Statuskästen sind bei jeder Aufgabenzahl (auch 0) gleich breit und füllen zusammen die Zeile
- [x] Bei 1440 px ist keine Beschriftung abgeschnitten
- [x] Bei 390 px stehen alle Kästen in einer Zeile ohne waagrechtes Scrollen

## Umsetzungsplan
- [x] board.css: `.flow .seg` gleiche Anteile, `.zero` ohne eigene Breite, Transition auf flex-grow entfernen
- [x] board.js: `--w` entfernen
- [x] Im Browser bei 1440 und 390 px prüfen, Selbsttest laufen lassen

## Betroffene Dateien
- plugins/works/skills/works/scripts/board/board.css
- plugins/works/skills/works/scripts/board/board.js

## Designentscheidungen
- Gleich breit über die volle Zeile (Wahl des Nutzers am 2026-12-01) statt fester Pixelbreite linksbündig

Details und verworfene Alternativen: [decisions.md](decisions.md)

## Assets
![Statuskästen vorher bei 1440 px: Breite nach Aufgabenzahl, Erledigt füllt fast d](assets/2026-12-01-statuskaesten-vorher-bei-1440-px-breite-vorher.png)
Beschreibung: Statuskästen vorher bei 1440 px: Breite nach Aufgabenzahl, Erledigt füllt fast die Zeile
Art: vorher · Hinzugefügt: 2026-12-01

![Statuskästen nachher bei 1440 px: alle fünf gleich breit über die volle Zeile](assets/2026-12-01-statuskaesten-nachher-bei-1440-px-alle-nachher.png)
Beschreibung: Statuskästen nachher bei 1440 px: alle fünf gleich breit über die volle Zeile
Art: nachher · Hinzugefügt: 2026-12-01

![Statuskästen vorher bei 390 px: Breite nach Aufgabenzahl, Erledigt füllt fast di](assets/2026-12-01-statuskaesten-vorher-bei-390-px-breite-vorher.png)
Beschreibung: Statuskästen vorher bei 390 px: Breite nach Aufgabenzahl, Erledigt füllt fast die Zeile
Art: vorher · Hinzugefügt: 2026-12-01

![Statuskästen nachher bei 390 px: alle fünf gleich breit über die volle Zeile](assets/2026-12-01-statuskaesten-nachher-bei-390-px-alle-nachher.png)
Beschreibung: Statuskästen nachher bei 390 px: alle fünf gleich breit über die volle Zeile
Art: nachher · Hinzugefügt: 2026-12-01

## Offene Fragen
<!-- Fragen an den Nutzer, die Claude nicht selbst klären kann. Format: - [ ] Frage -->

## Übergabe
Abgeschlossen am 2026-12-01. Keine offene Übergabe.

## Verlauf
- 2026-12-01: Aufgabe angelegt
- 2026-12-01: Gestartet (Status: backlog → in-arbeit)
- 2026-12-01: Asset hinzugefügt: assets/2026-12-01-statuskaesten-vorher-bei-1440-px-breite-vorher.png (vorher)
- 2026-12-01: Asset hinzugefügt: assets/2026-12-01-statuskaesten-nachher-bei-1440-px-alle-nachher.png (nachher)
- 2026-12-01: Asset hinzugefügt: assets/2026-12-01-statuskaesten-vorher-bei-390-px-breite-vorher.png (vorher)
- 2026-12-01: Asset hinzugefügt: assets/2026-12-01-statuskaesten-nachher-bei-390-px-alle-nachher.png (nachher)
- 2026-12-01: Kästen bei 1880, 1440, 901, 390 und 320 px gemessen: gleich breit, keine Beschriftung abgeschnitten, kein seitliches Scrollen, auch mit sechs Spalten und vierstelliger Zahl
- 2026-12-01: Status: in-arbeit → review
- 2026-12-01: Übergabe aktualisiert
- 2026-12-01: decisions.md angelegt
- 2026-12-01: code-audit: keine Funde. Responsive-Check bei 375, 768, 1440 px hell und dunkel per Playwright (Ausweichmethode, Responsive Viewer lädt file:// nicht): keine Fehler
- 2026-12-01: Abgeschlossen (Status: review → erledigt), DoD bestätigt
