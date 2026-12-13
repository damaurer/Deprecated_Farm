# 14 – Hommage-Leitlinien und Abgleich

[← Wissensdatenbank](README.md) · [← Zurück](13-designprinzipien.md) · [Weiter →](15-ideen.md)

*Deprecated Farm* ist eine **Hommage** an Stardew Valley. Es soll das Original **niemals ersetzen**, nicht als Kopie, nicht als kostenlose Alternative und nicht als „Stardew im Browser“. Es ist ein kleines, eigenes Spiel in einer einzigen HTML-Datei, das seine Inspiration offen zeigt.

> Hinweis: Diese Leitlinien sind eine sorgfältige Arbeitsregel für das Projekt und **keine Rechtsberatung**. Im Zweifel lieber eigener sein als näher am Vorbild.

## Grundsatz

**Ideen und Spielmechaniken sind Allgemeingut des Genres. Der konkrete Ausdruck gehört Stardew Valley.**

- Allgemein (darf man aufgreifen): Felder hacken, säen, gießen, ernten; Jahreszeiten; Energie und Tageszeit; Werkzeug-Upgrades; Verarbeitung in Maschinen; Versandkiste mit Auszahlung über Nacht; Angeln mit Geschicklichkeit; Minen; Freundschaft mit Herzen; Feste; Tagesabschluss-Bildschirm; Draufsicht in Pixel-Art.
- Geschützter Ausdruck (niemals übernehmen): Namen, Figuren, Texte, Grafiken, Musik, Karten, Logos und die unverwechselbare Gestaltung.

## Niemals übernehmen

| Bereich | Konkret |
|---|---|
| **Name und Marke** | „Stardew“ oder „Valley“ im Titel, Logo-Stil, Schriftzug, Untertitel im Stil des Originals |
| **Eigennamen** | Orte (Pelican Town, Cindersap, Calico, Ginger Island, Ferngill …), Firmen (Joja …), Wesen (Junimos …), Gegenstände mit Eigennamen (Sternfrucht/Stardrop, Prismatischer Splitter, Qi-Edelsteine …) |
| **Figuren** | Keine der Figuren aus [08 – Charaktere](08-charaktere.md), auch nicht umbenannt, umgefärbt oder mit gleicher Rolle und Geschichte (z. B. kein mürrischer Schmied, der heimlich in die Kellnerin verliebt ist; kein Zauberer im Turm; kein Großvater-Geist mit Kerzen) |
| **Grafik** | Keine Sprites, Kacheln, Porträts, Icons oder Paletten abpausen oder nachpixeln. Keine identischen Gebäude-Silhouetten (rotes Farmhaus mit gleicher Form, Gemeindezentrum, Saloon) |
| **UI-Gestaltung** | Kein Holzschild-HUD mit Sonnenuhr, keine senkrechte grün-gelbe Energieleiste mit „E“, kein identischer Holzrahmen-Inventarlook, kein senkrechtes Angel-Minispiel mit grünem Balken |
| **Musik und Klang** | Keine Melodien, Motive oder charakteristischen Soundeffekte nachbauen |
| **Texte** | Keine Dialoge, Itembeschreibungen, Briefe oder Wiki-Texte übernehmen oder übersetzen |
| **Karten** | Keine Nachbauten der Dorfkarte, der Farmkarten oder der Minen-Gestaltung (z. B. 120 Ebenen mit Aufzug alle 5) |
| **Strukturen mit Wiedererkennungswert** | Kein Gemeindezentrum mit Bündeln und Waldgeistern, keine Großvater-Bewertung, kein Konzern-Supermarkt als Gegenspieler-Laden, keine sieben Sternfrüchte, kein Festkalender mit denselben Festen |
| **Werbung** | Nicht als „Stardew Valley kostenlos“, „Stardew Klon“ oder ähnlich bewerben. Keine Screenshots oder Grafiken aus dem Original im Repository |

## Ausdrücklich erwünscht

- **Eigene Identität:** IT-Satire, KI-Entlassung, Nebelwald, Geisterstadt, Geheimgesellschaft OBELISK, Kaffee und Tee als Kernthema.
- **Eigene Namen mit IT-Witz:** „cron“-Sprinkler, „Firewall“-Vogelscheuche, „Webhook“-Ernte-Bot, Qualität „Beta/Stable/LTS“, Café 404, Boss-Modus.
- **Eigene Technik:** Alles prozedural gezeichnet und per Web Audio erzeugt. Das allein schließt kopierte Assets aus.
- **Eigene Mechaniken:** Café-Minispiel mit Rezepten, Mitarbeiter mit Tageslohn, realistische Verarbeitungsketten, Kapitelstruktur mit Mystery.
- **Offene Danksagung:** Die Inspiration klar nennen (siehe unten).
- **Kleiner Umfang:** Eine Hommage darf kleiner und fokussierter sein. Sie soll Lust aufs Original machen, nicht dessen Umfang nachbauen.

## Danksagung (Vorschlag)

Für README, Startbildschirm oder Pausemenü:

> *Deprecated Farm ist eine Hommage an Stardew Valley von ConcernedApe (Eric Barone). Ohne dieses wunderbare Spiel gäbe es dieses hier nicht. Wenn dir Deprecated Farm gefällt, spiel das Original. Deprecated Farm ist ein unabhängiges Fanprojekt und steht in keiner Verbindung zu ConcernedApe.*

Kurzform für den Startbildschirm: *„Eine Hommage an Stardew Valley von ConcernedApe. Kein offizielles Produkt.“*

## Abgleich: Was Deprecated Farm heute übernimmt (Stand Dezember 2026)

Geprüft wurden `index.html` und die Dokumentation. Im Spielcode kommt **kein** Eigenname aus Stardew Valley vor (Suche nach Stardew, Joja, Junimo, Pelican, Stardrop, Krobus, Pierre, Robin, Clint, Gus, Willy, Marnie, Qi, Iridium, Zauberer, Gemeindezentrum, Bündel: kein Treffer). Eine Danksagung im Spiel fehlt noch.

| Element in Deprecated Farm | Vorbild-Mechanik | Bewertung |
|---|---|---|
| Hacken, säen, gießen, ernten, Wachstum nur wenn gegossen | Genre-Grundlage | ✅ Allgemein |
| Tag 6:00–2:00, Energie, Schlafen speichert | Genre-Grundlage, Stardew-typisch | ✅ Allgemein |
| Jahreszeiten mit 10 statt 28 Tagen, Pflanzen sterben beim Wechsel | Stardew-typisch | ✅ Eigene Länge |
| Regen gießt automatisch | Stardew-typisch | ✅ Allgemein |
| Verwilderte Farm, Roden liefert Rohstoffe, Unkraut wächst nach | Stardew-typisch | ✅ Eigene Rohstoffe (Altmetall, E-Schrott) |
| Qualitätsstufen Beta/Stable/LTS | Drei Stufen wie normal/Silber/Gold | ✅ Eigener Name, eigene Bedeutung |
| Bau-Menü mit Sprinklern, Vogelscheuche, Dünger | Stardew-Crafting | ✅ Eigene Namen, Freischalten über Farm-Level statt fünf Skills |
| Krähen fressen Pflanzen | Stardew-typisch | ✅ Allgemein, „Firewall“ als eigene Lösung |
| Werkstatt mit Verarbeitungskette | Stardew-Maschinen | ✅ Realistische, mehrstufige Kette, eigener Ort |
| Café 404 mit Bestell-Minispiel | Kein direktes Vorbild | ✅ Eigenes Feature |
| Verkaufskiste mit Auszahlung über Nacht | Stardew-Versandkiste | ✅ Allgemein genug, Optik eigen halten |
| Getrennte Gebiete mit Übergang | Stardew-Weltaufbau | ✅ Eigene Gebiete |
| Angeln mit Biss-Timing, echte heimische Fische | Stardew-Angeln | ✅ Eigenes, einfacheres Minispiel |
| Steinbruch mit Kupfer und E-Schrott | Stardew-Steinbruch | ✅ Eigener Inhalt; Name „Steinbruch“ ist ein normales Wort |
| Händler „Grau“ am Waldrand | Wanderhändlerin bzw. Ladenbesitzer | ✅ Eigene Figur |
| Mitarbeiter mit Tageslohn | Kein direktes Vorbild | ✅ Eigenes Feature |
| Mystery-Hinweise, Tagebuch, Kapitel | Geheime Notizen, Quest-Tagebuch | ✅ Eigene Geschichte |
| Boss-Modus | Kein Vorbild | ✅ Eigenes Feature |
| Intro „Büro → Land“ | Stardew-Intro (Büro bei Joja → Farm) | ⚠️ Ähnliche Grundidee. Bleibt eigen durch KI-Entlassung, Kauf statt Erbe, Geheimgesellschaft. Keine Szene im Büro-Großraum mit Brief vom Großvater nachstellen. |
| Konzern als Hintergrund (OBELISK) | Joja | ⚠️ Ebenfalls Konzern-Motiv. Bleibt eigen, weil verborgen, mystisch, nicht als Supermarkt im Dorf. Kein Mitgliedschafts-Weg à la Joja einbauen. |

**Ergebnis:** Deprecated Farm ist heute klar als eigenständige Hommage erkennbar. Zwei Motive (Büro-Flucht, Konzern) sind verwandt und sollten bei künftigen Änderungen bewusst eigen weiterentwickelt werden. Empfohlen: eine **Danksagung** im Spiel und im README ergänzen.

## Checkliste für neue Features

Vor jedem neuen Feature kurz prüfen:

1. Hat es einen **eigenen Namen** ohne Stardew-Bezug?
2. Ist die **Optik** selbst entworfen und nicht einem Stardew-Element nachempfunden?
3. Hat es einen **IT- oder Mystery-Dreh**, der es zu unserem macht?
4. Würde jemand, der beide Spiele kennt, sagen „das ist *wie* in Stardew“ (okay, Genre) oder „das *ist* Stardew“ (nicht okay)?
5. Sind alle Texte **selbst geschrieben**?

---

[← Wissensdatenbank](README.md) · [← Zurück](13-designprinzipien.md) · [Weiter →](15-ideen.md)
