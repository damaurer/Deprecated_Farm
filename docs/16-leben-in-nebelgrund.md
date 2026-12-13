# Leben in Nebelgrund: Intranet, Kochen, Aufträge und Release-Tage

[← Übersicht](../README.md) · [← Zurück](15-rechenzentrum-und-serverkeller.md)

Nebelgrund ist mehr als Arbeit. Es gibt einen Laptop mit Wetterbericht, einen Ofen, ein Auftragsbrett, nächtliche Überraschungen und an jedem 8. Tag einer Jahreszeit ein Fest.

## Der Laptop in der Hütte (Intranet)

Der Tisch mit dem Laptop öffnet den Gastzugang zum alten Firmen-Intranet:

| Menüpunkt | Inhalt |
|---|---|
| **Wetter** | Das Wetter für morgen, nach TICKET-002 auch für übermorgen. Der Bericht stimmt immer. Dazu der nächste Release-Tag. |
| **Tagesform** | Wie gut dein „Build“ heute läuft: 🟢 grün, 🟡 gelb, 🟠 flaky oder 🔴 rot. Die Tagesform wird jeden Morgen neu ausgewürfelt. |
| **Postfach** | Eine Mail des Tages (Recruiting-Bots, Mama, der Wetterdienst, gelegentlich jemand mit Klammer-Auge) und der aktuelle Auftrag vom Brett im Café |
| **Bei Grau bestellen** | Erst nach TICKET-002: Graus Laden aus der Ferne, Lieferung sofort |

**Was die Tagesform verändert:** gute Tagesform macht seltene Fische etwas wahrscheinlicher, verbessert die Chance auf LTS-Qualität beim Ernten und erhöht die Chance auf Chips und Altgeräte. Schlechte Tagesform tut das Gegenteil, nur etwas.

## Kochen am Ofen

Der Ofen in der Hütte hat jetzt die Option **Kochen**. Kochen kostet Spielzeit, Wasser kommt aus der Gießkanne. Gerichte geben mehr Energie als Getränke und lassen sich über die Verkaufskiste verkaufen.

| Gericht | Zutaten | Zeit | Energie | Wert |
|---|---|---|---|---|
| **Fisch vom Holzfeuer** | 1 beliebiger Fisch, 1 Holz | 30 Min. | +35 | 45 € |
| **Cascara-Tee** | 2 Arabica-Kirschen, 1 Wasser | 20 Min. | +25 | 40 € |
| **Tomatensuppe „Hot Reload“** | 3 Tomaten, 1 Wasser | 40 Min. | +40 | 55 € |
| **Fischeintopf „Pipeline“** | 1 beliebiger Fisch, 2 Tomaten, 1 Wasser | 1 Std. | +70 | 95 € |

Bei „beliebiger Fisch“ nimmt der Herd immer den billigsten. Cascara ist echter Tee aus getrockneten Kaffeekirschen-Schalen.

## Nächtliche Ereignisse

Ab Tag 4 passiert in etwa jeder vierten Nacht etwas. Die Tageszusammenfassung meldet es:

- Eine **Lieferdrohne** ohne Kennzeichen ist notgelandet. Du schlachtest sie aus (Altmetall, Kupfererz oder ein Chip).
- In ein Beet ist ein **Klammer-Auge** geritzt. Die Pflanze darin ist einen Tag weiter, als sie sein dürfte.
- **Stromausfall** in der Geisterstadt: laufende Maschinen stehen zwei Stunden still. Nach TICKET-001 passiert das nicht mehr.
- Jemand aus deinem Team hat nachts **Lichter über dem Steinbruch** gesehen.
- Vor deiner Tür steht ein **Karton mit einem Altgerät**, ohne Absender.

## Das Auftragsbrett im Café 404

Links an der Wand des Cafés hängt ein Korkbrett. Ab Tag 3 hängt dort an den meisten Morgen ein Auftrag von einem der Stammgäste.

- Gesucht wird eine Menge eines Rohstoffs, einer Ernte, eines Fisches oder einer einfachen Vorstufe, passend zur Jahreszeit. Dazu ein Grund („weil mein Therapeut sagt, ich soll etwas Echtes anfassen“).
- Der Auftrag gilt **drei Tage**. Die Belohnung liegt bei etwa dem 2,2-Fachen des Warenwerts, mindestens 40 €, und es gibt 6 EP.
- Hast du alles dabei, erscheint am Brett „Abgeben“. Die Qualität ist egal.
- Der Auftrag steht auch im Postfach des Laptops und im Tagebuch.

## Release-Tage

Am **8. Tag jeder Jahreszeit** ist in der Geisterstadt Release-Tag. Auf dem Platz neben dem Café steht dann ein Stand mit Wimpeln, daneben die Gastgeberin oder der Gastgeber. Am Vortag und am Morgen kündigt die Tageszusammenfassung das Fest an, der Laptop zeigt den nächsten Termin.

| Jahreszeit | Release-Tag | Zeit | Was passiert | Preis |
|---|---|---|---|---|
| Frühling | **Hackathon im Nebel** (Gastgeberin Lea) | 9–22 Uhr | Lea nennt drei zufällige Teile, etwa 12 Holz, 3 Tomaten und 1 Flussbarsch. Bringst du sie bis 22 Uhr, gewinnt dein Prototyp. | 300 €, 12 EP, beim ersten Mal der **Hackathon-Pokal** (Deko) |
| Sommer | **Retro am Lagerfeuer** (Gastgeberin Mira) | 18–1 Uhr | Ein Lagerfeuer brennt. Drei Retro-Fragen: Was lief gut? Was lief schlecht? Was ändern wir? Jede Antwort ist richtig. | Energie voll, +5 Vertrauen bei Grau und dem ganzen Team, 10 EP |
| Herbst | **Server-Abschaltung** (Gastgeber Herr Becker) | 10–24 Uhr | Die letzten Server gehen vom Netz, alle Bürofenster flackern. Herr Becker verkauft Restposten: Sprinkler „cron Pro“ (180 €), Seltener Chip (110 €), Lichterkette (60 €), Turbo-Kompost (40 €) und einmal ein Überraschungs-Altgerät (220 €). | Einkaufsmöglichkeit |
| Winter | **Code Freeze** (Gastgeber Uwe) | 9–20 Uhr | Nichts wird mehr geändert, außer deinem Wissen: drei Quizfragen zu Kaffee, Tee, Fischen und IT. | 20 / 80 / 160 / 300 € für 0–3 richtige, bei 3 richtigen zusätzlich ein Seltener Chip |

Jeder Release-Tag lässt sich einmal pro Jahr mitmachen.

## Spezialisierung

Mit Farm-Level 3 wählst du einmal für immer zwischen **Barista** und **Pipeline-Architekt/in**. Die Details stehen bei [Farm und Bauen](05-farm-und-bauen.md#spezialisierung-ab-farm-level-3).

## Was bewusst fehlt

Deprecated Farm ist eine Hommage an Stardew Valley und soll das Original nicht nachbauen. Deshalb gibt es keine Heirat, keine Kinder, keine Tiere, keinen Kampf und keinen Mehrspieler-Modus. Feste, Sammlung, Tickets und Keller haben eigene Namen, eigene Regeln und eigene Texte.

---

[← Übersicht](../README.md) · [← Zurück](15-rechenzentrum-und-serverkeller.md)
