# Spielstart und Bedienung

[← Übersicht](../README.md) · [← Zurück](01-story.md) · [Weiter →](03-spielwelt.md)

## Startbildschirm
- Titel „~~Deprecated~~ Farm“ (das Wort „Deprecated“ ist durchgestrichen wie eine veraltete API), darunter „Vom Coder zum Kaffeebauer“ und ein kurzer Intro-Text zur Story.
- **Neues Spiel**: Gibt es schon einen Spielstand, fragt der Knopf erst „Spielstand überschreiben?“. Ein zweiter Klick startet neu.
- **Fortsetzen**: Ist nur aktiv, wenn ein Spielstand existiert.
- **🔊 Sound: an / 🔇 Sound: aus**: schaltet den Ton schon vor dem Spielstart ab. Die Einstellung wird im Browser gemerkt und gilt auch beim nächsten Besuch. Im Pausemenü lässt sie sich ebenfalls umschalten.
- Im Hintergrund schwenkt die Kamera nachts durch die neblige Geisterstadt.

## Einführung (Tag 1)
Ein neues Spiel beginnt in deiner Hütte. Fünf Dialogseiten erklären die Ausgangslage und die Grundlagen: Hindernisse mit Axt und Spitzhacke wegräumen, hacken, säen, gießen, Gießkanne füllen, Verkaufskiste, der Weg in die Geisterstadt, Werkstatt, Händler, Café, Speichern beim Schlafen und das Tagesende um 2:00 Uhr. Danach erscheint die Einblendung **„Kapitel 1 von 6 – Deprecated“** mit dem ersten Ziel (siehe [Die Geschichte](01-story.md)).

## Steuerung

| Eingabe | Aktion |
|---|---|
| WASD / Pfeiltasten | Laufen |
| E / Leertaste / Enter / Linksklick | Aktion: Werkzeug benutzen, ernten, reden, Maschinen bedienen, Türen öffnen |
| 1–9, 0 / Mausrad | Hotbar-Platz wählen |
| I / Tab | Inventar |
| J | Tagebuch mit Kapiteln, Hinweisen, Team und Spickzettel |
| B | Bau-Menü |
| Esc / P | Pausemenü mit Steuerungsübersicht |
| Handy | Virtuelles Steuerkreuz links, E-Knopf rechts, Hotbar antippen, Knöpfe 🎒 📓 🔨 ☰ oben rechts. Dialoge antippen zum Weiterblättern. |

**Wie die Aktion funktioniert:** Vor der Spielfigur ist immer ein Zielfeld markiert. Unten am Bildschirm zeigt ein Hinweis, was E dort gerade tun würde, zum Beispiel „E: Hacken“, „E: Ernten“, „→ Zur Geisterstadt“ oder „Guarana: noch 2 Tag(e) – durstig!“. Für die Aktion gilt diese Reihenfolge:
1. Steht auf dem Zielfeld eine **reife Pflanze**, wird sie geerntet, egal was du in der Hand hältst.
2. Steht dort ein **Objekt** (Maschine, Kiste, Tür, Person, Hindernis, Sprinkler …), wird damit interagiert. Bei Hindernissen schlägt man mit dem passenden Werkzeug zu.
3. Sonst wird das **gehaltene Item** benutzt: Hacke, Gießkanne, Samen, Dünger, ein Bau-Gegenstand zum Aufstellen oder ein Getränk zum Trinken.

Türen öffnen sich auch, wenn man einfach dagegen läuft. Den Übergang zwischen den Gebieten betritt man, indem man über den Weg aus dem Bild läuft.

## HUD
- Oben links: Jahreszeit, Tag, Jahr, Wetter und aktueller Ort.
- Oben rechts: Uhrzeit, Geld und Energieleiste (rot unter 25 %).
- Unten: Hotbar mit 10 Plätzen, Stückzahl, Qualitätsstern und Wasserstand der Gießkanne.
- Kurze Meldungen (Toasts) erscheinen am oberen Rand. Über der Spielwelt schweben Texte wie „+2 Arabica-Kirschen ★LTS“.

---

[← Übersicht](../README.md) · [← Zurück](01-story.md) · [Weiter →](03-spielwelt.md)
