# Mystery: alle Hinweise

[← Übersicht](../README.md) · [← Zurück](11-inventar-und-speichern.md) · [Weiter →](13-wirtschaft.md)

Es gibt **5 Hinweise**. Sie treiben die [sechs Kapitel der Geschichte](01-story.md) voran. Alle landen im **Tagebuch** (J). Dort stehen außerdem die erreichten Kapitel zum Nachlesen, eine „Notiz an mich selbst“ mit dem Ziel des aktuellen Kapitels, das Team und ein Spickzettel zu Pflanzen und Produktionsketten. Wo noch ein Hinweis zu finden ist, glitzert ein kleines grünes Funkeln über dem Objekt.

## Hinweis 1 – Das Memo im Werkstatt-Büro
**Wo:** Schreibtisch in der Werkstatt (Geisterstadt). **Voraussetzung:** keine.

> „INTERN – Projekt OBELISK, Phase 2: Die Freisetzung von Fachkräften verläuft planmäßig. Grundstücke im Sektor Nebelwald werden über Strohleute an Freigesetzte veräußert. Keine Fragen. – Der Vorstand.“ Statt einer Unterschrift: ein Auge aus geschweiften Klammern.

## Hinweis 2 – Das Klammer-Auge
**Wo:** Server-Schrank in der Werkstatt. **Voraussetzung:** keine.

> In den Server-Schrank ist ein Symbol geritzt: { ◉ }. Darunter: „Wir committen niemals auf main.“ Die LEDs blinken noch. Wer bezahlt hier eigentlich den Strom?

## Zwischenschritt – die Zugangskarte
Das Archiv ist verschlossen. Grau gibt dir beim „Reden“ die **Rostige Zugangskarte**, wenn zwei Bedingungen erfüllt sind:
1. Du hast Hinweis 1 gefunden.
2. Du hast insgesamt mindestens **300 €** verdient. Grau sagt dir dabei, wie viel du schon verdient hast.

Mit der Karte an der Archivtür meldet der Kartenleser „200 OK“, und die Tür ist dauerhaft offen.

## Hinweis 3 – Akte #0451
**Wo:** mittlerer Aktenschrank im Archiv (rote Markierung). **Voraussetzung:** Zugang zum Archiv.

> Eine Personalakte mit DEINEM Namen. Status: DEPRECATED. Vermerk: „Abfindung so bemessen, dass sie exakt für Grundstück 7 reicht. Subjekt wird Ertrag liefern.“ Die Aktennummer ist rot eingekreist: 0451.

Im Archiv steht auch ein **Terminal**. Es zeigt einen Login als „obelisk“ um 02:00 Uhr, einen Cronjob `ernte_ueberwachen.sh` und die Statusmeldungen „subjekt_0451_status … AKTIV“ und „Phase 3: wartet auf Freigabe“.

## Hinweis 4 – Nachricht im Nebel
**Wo:** Geisterstadt, Waldrand östlich vom Archiv. **Voraussetzung:** Hinweis 1 gefunden, ab Spieltag 3, nach 21:00 Uhr.

Nachts steht dort eine große, schwarze Gestalt mit roten Augen. Kommt man ihr näher als 6 Felder, löst sie sich mit einem unheimlichen Geräusch im Nebel auf. Zurück bleibt ein leuchtender Zettel:

> „Hör auf zu graben, #0451. Unter dem Archiv schläft Phase 3. – O.“

## Hinweis 5 – Phase 3 (Cliffhanger)
**Wo:** Keller unter dem Archiv. **Voraussetzung:** Den Code der Stahltür im Archiv kennen. Er steht in Hinweis 3.

1. Die Stahltür hat ein Tastenfeld mit vier Ziffern. Abgegriffen sind die Tasten 0, 1, 4 und 5.
2. Der richtige Code ist **0451**. Ein falscher Code zeigt „FEHLER“.
3. Danach öffnet sich die Tür, und eine Treppe führt in den Keller.
4. Auf dem Monitor erscheint das Klammer-Auge und die Botschaft an #0451 (siehe [Die Story](01-story.md#kapitel-6--phase-3)).
5. Der Bildschirm blitzt grün auf, dann folgt der Abspann **„Fortsetzung folgt …“** mit dem Hinweis, dass alle 5 Hinweise gefunden sind.
6. Der Monitor zeigt danach nur noch Rauschen, „aber die Lüfter laufen. Irgendwo rechnet etwas.“

## Was Grau zum Mystery sagt
Graus Gesprächsthemen ändern sich mit dem Fortschritt:

| Fortschritt | Was Grau sagt |
|---|---|
| Noch kein Hinweis | Das große Gebäude im Norden der Siedlung hat „viel Papier. Lies nicht alles, was du findest.“ |
| Hinweis 1, noch keine Karte | Verkaufe für 300 €, dann reden wir weiter. |
| Karte, noch nicht im Archiv | „Sie haben die Schlösser nie geändert.“ |
| Archiv gesehen | Nachts gehen Gestalten durch den Wald, östlich vom Archiv, nach 21 Uhr. |
| Hinweis 4 gefunden | „0451… Diese Zahl. Ich habe sie schon einmal gehört. Nein. Vergiss es.“ |
| Alles gefunden | „Pflanz weiter. Tu so, als wäre nichts. Sie beobachten. Ich… auch.“ |

## Logdateien

Die Logdateien sind Zusatzfunde (Fundorte in [Rechenzentrum und Serverkeller](15-rechenzentrum-und-serverkeller.md#logdateien)). Sie ändern nichts am Cliffhanger, geben aber Spuren:

1. **`auth.log`** (Ebene -3): Ein Nutzer „grau“ mit der Rolle *Facility Management* hat nachts versucht, auf `/archiv/personal` zuzugreifen. Danach wurde sein Konto gesperrt.
2. **`subjekte.csv`** (Ebene -6): Eine Liste mit IDs 0447 bis 0451. Uwe, Mira, Jana, Kevin und du, alle DEPRECATED, alle mit einem Grundstück im Nebelwald (3 bis 7). Die Gäste im Café sind also „Subjekte“ wie du.
3. **`ernte.cfg`** (Ebene -9): Phase 3 nutzt die Grundstücke 3 bis 12, Produkt Koffein, Ziel „Modell wach halten“, Intervall Vollmond.
4. **`kern.log`** (Ebene -10): Ein uralter Server, eingewachsen in Kabel, wartet auf „ernte von 0451“. Auf dem Gehäuse: „Nicht abschalten. Es merkt sich, wer es abschaltet. – O.“
5. **`restore.txt`** (TICKET-004): „Ihr seid nicht die Ersten. Ihr seid die Zwölften. Die anderen elf haben aufgehört zu fragen. Hört nicht auf. – O.“
6. **`inventar.pdf`** (volle Legacy-Sammlung): eine Inventarliste der Abteilung Facility, verantwortlich „O. Grau“.

Bei Vertrauen „Vertraut“ erzählt Grau außerdem, dass er bei OBELISK Hausmeister war, zu jedem Raum einen Schlüssel hatte außer zu einem, und deprecated wurde, als er ihn trotzdem öffnete.

## Offene Fragen für die Fortsetzung
- Wer ist „O.“? Ist es wirklich O. Grau, oder benutzt jemand seinen Namen?
- Welche Rolle spielt Grau wirklich?
- Welches Modell muss mit Koffein „wach gehalten“ werden?
- Was ist aus den anderen elf geworden?
- Was passiert in Phase 3 beim nächsten Vollmond?
- Wer zahlt Strom und Gas für die leeren Gebäude?
- Wer trägt dich nachts um 2:00 Uhr nach Hause, und warum fehlt danach Geld?
- Warum tauchen ausgerechnet auf deiner Farm immer mehr „freigesetzte“ IT-Leute auf?

---

[← Übersicht](../README.md) · [← Zurück](11-inventar-und-speichern.md) · [Weiter →](13-wirtschaft.md)
