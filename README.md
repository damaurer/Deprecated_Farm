# Deprecated Farm – Vom Coder zum Kaffeebauer

Ein gemütlich-düsteres Farming-Browsergame in Pixel-Art-Optik, angelehnt an das Genre von Stardew Valley. Das ganze Spiel ist **eine einzige HTML-Datei** (`index.html`). HTML, CSS und JavaScript stehen inline darin, es gibt keine Bibliotheken, keine CDNs und keine externen Bilder oder Sounds. Alle Grafiken werden zur Laufzeit per Canvas gezeichnet, alle Soundeffekte mit der Web Audio API erzeugt. Zum Spielen öffnet man die Datei einfach im Browser, das geht auch offline.

## Schnellstart

- `index.html` im Browser öffnen, fertig. Es gibt keine Installation und keinen Build-Schritt.
- Online spielen über GitHub Pages: https://damaurer.github.io/Deprecated_Farm/ (sobald Pages im Repository aktiviert ist).
- Steuerung: WASD oder Pfeiltasten zum Laufen, E für die Aktion, 1–0 für die Hotbar, I Inventar, J Tagebuch, C Bauen, Esc Pause. Mit B öffnet sich der Boss-Modus: ein erfundener Bürokalender verdeckt das Spiel. Auf dem Handy gibt es ein Steuerkreuz und einen Aktionsknopf.
- Der Ton lässt sich schon im Startmenü und jederzeit im Pausemenü ausschalten.

## Worum geht es?

Du warst Softwareentwickler, bis die KI deinen Job übernommen hat. Mit der Abfindung kaufst du ein verwildertes Grundstück im Nebelwald, rodest, baust Kaffee, Tee, Guarana und Mate an, verarbeitest alles in einer alten Firmenwerkstatt und verkaufst es in deinem eigenen Café an andere entlassene IT-Leute. Nebenbei findest du heraus, dass die Firma OBELISK nie verschwunden ist, und dass dein Grundstück kein Zufall war. Die Geschichte ist in sechs Kapitel gegliedert und endet mit einem Cliffhanger. Danach läuft die Farm endlos weiter.

## Dokumentation

| Teil | Inhalt |
|---|---|
| [Die Geschichte](docs/01-story.md) | Sechs Kapitel vom Rauswurf bis zum Cliffhanger |
| [Spielstart und Bedienung](docs/02-bedienung.md) | Startbildschirm, Steuerung (Tastatur, Maus, Touch), HUD |
| [Die Spielwelt](docs/03-spielwelt.md) | Farm, Geisterstadt, Steinbruch und alle Innenräume |
| [Spielablauf](docs/04-spielablauf.md) | Zeit, Energie, Wetter und der Spielkreislauf Schritt für Schritt |
| [Farm: Hindernisse, Rohstoffe und Bauen](docs/05-farm-und-bauen.md) | Roden, Rohstoffe, Farm-Level, Bau-Menü, Krähen |
| [Angeln](docs/06-angeln.md) | Angelrute, Biss-Timing, alle Fischarten |
| [Café 404 und Verkauf](docs/07-cafe-und-verkauf.md) | Café 404 mit Bestell-Minigame, Kreationen, Verkaufskiste, Preise |
| [Pflanzen und Qualität](docs/08-pflanzen-und-qualitaet.md) | Kaffee, Tee, Guarana, Mate und die drei Qualitätsstufen |
| [Verarbeitung in der Werkstatt](docs/09-verarbeitung.md) | Kaffee-, Tee- und Energydrink-Herstellung in der Werkstatt |
| [Händler und Mitarbeiter](docs/10-haendler-und-mitarbeiter.md) | Grau und sein Shop, ehemalige IT-Leute einstellen |
| [Inventar, Tagesende und Speichern](docs/11-inventar-und-speichern.md) | Inventar, Hotbar, Schlafen, Tageszusammenfassung, Pausemenü |
| [Mystery: alle Hinweise](docs/12-mystery.md) | Alle fünf Hinweise mit Fundort und Wortlaut (Spoiler!) |
| [Wirtschaft](docs/13-wirtschaft.md) | Zahlen und Balancing im Überblick |
| [Technik](docs/14-technik.md) | Aufbau der Datei, Rendering, Speichern, Sound |

Die Dokumentation beschreibt den aktuellen Stand von `index.html` und wird bei jeder Änderung am Spiel mit angepasst.
