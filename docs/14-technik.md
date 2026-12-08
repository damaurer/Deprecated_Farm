# Technik

[← Übersicht](../README.md) · [← Zurück](13-wirtschaft.md)

- **Eine Datei:** `index.html`, ohne Abhängigkeiten, läuft offline. Diese README beschreibt den Stand der Datei.
- **Aufbau des JavaScript:**
  - Konstanten und Spieldaten (`ITEMS`, `CROPS`, `MACHINES`, `ROLES`, `TOOLS`, `CLUES`, `DEBRIS`, `CRAFT`, `LEVELS`, `FISH`, `ING`, `CREATIONS`, `GUESTS`, `CHAPTERS`, `BOSS_EVENTS`)
  - Hilfsfunktionen und Inventar-Logik (`Inv`)
  - `Sprites`: prozedurale Pixel-Art, die zwischengespeichert wird
  - `Sfx`: Web-Audio-Effekte
  - `Input`: Tastatur, Mausrad und Touch
  - `GameMap` und `buildMaps()`: die Gebiete Farm, Geisterstadt und Steinbruch, das Café, die Innenräume und ihre Objekte
  - `newState()`: der speicherbare Spielzustand
  - `Game`: Logik und Game-Loop
  - `Renderer`: Canvas-Zeichnen, Licht, Nebel, Wetter
  - `UI`: HUD, Dialoge und Menüs als DOM
- **Gebietswechsel:** unsichtbare Übergangsfelder am Kartenrand. Betritt die Spielfigur eines, wird sie mit kurzer Abblende in das Nachbargebiet versetzt.
- **Game-Loop:** `requestAnimationFrame`. Die Spielfläche skaliert auf die Fenstergröße, ab doppelter Größe in ganzzahligen Schritten. `imageSmoothingEnabled = false` und `image-rendering: pixelated` halten die Pixel scharf.
- **Licht:** eine eigene Dunkelheits-Ebene, aus der jede Lichtquelle per radialem Verlauf ein Loch schneidet. Darüber kommt ein additiver Farbschimmer (warm für Laternen, grün für OBELISK).
- **Speichern:** `localStorage` unter dem Schlüssel `deprecated-farm-save-v3`, automatisch beim Schlafen. Lesen und Schreiben stehen in `try/catch`. Fehlen in einem alten Spielstand Felder, werden sie mit Standardwerten ergänzt. Beete, Hindernisse (mit ihrem Gebiet) und aufgestellte Gegenstände werden mit ihren Koordinaten gespeichert. Ältere Spielstände werden an die vergrößerte Farm angepasst: Was jetzt im Fluss oder Teich läge, verschwindet, und die neuen Flächen bekommen Wildnis.
- **Sound:** generierte Effekte für Hacken, Holzhacken, Steinschlagen, umfallende Bäume, Auswerfen, Zupfen und Anbiss beim Angeln, Levelaufstieg, Gießen, Säen, Ernten, Münzen, Türen, Maschinen, Dialog-Tippen, Trinken, Schlafen, Hinweise und Gruselmomente. Der Ton startet erst nach der ersten Eingabe, wie es Browser verlangen, und lässt sich im Startmenü und im Pausemenü abschalten. Die Einstellung steht im `localStorage` unter `deprecated-farm-sound`.
- **Boss-Modus:** `toggleBoss()` blendet ein DOM-Overlay mit einem von `buildBossCalendar()` erzeugten Wochenkalender ein, hält `Game.update` an und schaltet den Ton stumm. `Sfx.muteAll(true)` trennt dabei den Master-Gain-Knoten ab (so verstummen auch laufende und schon geplante Klänge), hält den `AudioContext` mit `suspend()` an und blockiert neue Töne. `muteAll(false)` legt einen frischen Master an und setzt den Kontext fort.
- **Kapitel:** `CHAPTERS` enthält Titel, Text, Ziel und eine Bedingung je Kapitel. `checkChapter()` prüft nach Ernte, Hinweis und Café-Gast, ob das nächste Kapitel erreicht ist, und blendet es ein, sobald kein Dialog mehr offen ist.
- **Sprache:** Alle Texte sind auf Deutsch.

---

[← Übersicht](../README.md) · [← Zurück](13-wirtschaft.md)
