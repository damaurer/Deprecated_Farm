# Technik

[← Übersicht](../README.md) · [← Zurück](13-wirtschaft.md) · [Weiter →](15-rechenzentrum-und-serverkeller.md)

- **Eine Datei:** `index.html`, ohne Abhängigkeiten, läuft offline. Diese README beschreibt den Stand der Datei.
- **Aufbau des JavaScript:**
  - Konstanten und Spieldaten (`ITEMS`, `CROPS`, `MACHINES`, `ROLES`, `TOOLS`, `CLUES`, `DEBRIS`, `CRAFT`, `LEVELS`, `FISH`, `ING`, `CREATIONS`, `GUESTS`, `CHAPTERS`, `BOSS_EVENTS`) und seit Version 1.1 `COOK`, `TRUST`, `ROLE_EXTRA`, `SPECS`, `MAILS`, `TICKETS`, `FESTIVALS`, `QUIZ`, `LEGACY`, `LOGS`, `SPRINKLE`, `HARVEST_R`
  - Hilfsfunktionen und Inventar-Logik (`Inv`)
  - `Sprites`: prozedurale Pixel-Art, die zwischengespeichert wird
  - `Sfx`: Web-Audio-Effekte
  - `Input`: Tastatur, Mausrad und Touch
  - `GameMap` und `buildMaps()`: die Gebiete Farm, Geisterstadt und Steinbruch, das Café, die Innenräume (auch Rechenzentrum und Gewächshaus) und ihre Objekte. Der Serverkeller wird bei jedem Abstieg von `enterCellar()` neu erzeugt: zufällige Mauern, eine Flutfüllung mauert unerreichbare Flächen zu, danach werden Geröll, Logdatei, Kern und die versteckte Luke verteilt.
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
- **Beete auf zwei Karten:** `fieldStore(map)` liefert die Beete der Farm (`field`) oder des Gewächshauses (`gfield`). Hacken, Säen, Gießen, Ernten, Sprinkler und Ernte-Bots arbeiten über diese Funktion, aufgestellte Gegenstände merken sich ihre Karte.
- **Wetterbericht:** `forecast` hält das Wetter der nächsten zwei Tage. Beim Schlafen rückt es nach, deshalb stimmt der Bericht. `luck` ist die Tagesform zwischen -1 und 1.
- **Release-Tage:** `festToday()` und `festOpen()` steuern, ob Stand, Gastgeber und Lagerfeuer in der Geisterstadt aktiv sind. Der Fortschritt eines Fests liegt in `fest`, das an den Tag gebunden ist.
- **Kapitel:** `CHAPTERS` enthält Titel, Text, Ziel und eine Bedingung je Kapitel. `checkChapter()` prüft nach Ernte, Hinweis und Café-Gast, ob das nächste Kapitel erreicht ist, und blendet es ein, sobald kein Dialog mehr offen ist.
- **Sprache:** Alle Texte sind auf Deutsch.

---

[← Übersicht](../README.md) · [← Zurück](13-wirtschaft.md) · [Weiter →](15-rechenzentrum-und-serverkeller.md)
