# Pflanzen und Qualität

[← Übersicht](../README.md) · [← Zurück](07-cafe-und-verkauf.md) · [Weiter →](09-verarbeitung.md)

## Pflanzen

Alle Pflanzen sind echte Nutzpflanzen. Die Wachstumszeiten sind fürs Spiel stark verkürzt: Ein echter Kaffeestrauch braucht 3–4 Jahre bis zur ersten Ernte. Das Spiel kommentiert das mit „Wir haben das Deployment beschleunigt“.

| Pflanze | Botanischer Name | Saatgut | Preis | Wachstum | Ernte | Danach | Jahreszeiten |
|---|---|---|---|---|---|---|---|
| **Arabica-Kaffee** | *Coffea arabica* | Arabica-Setzling | 110 € | 8 Tage | 2–3 Arabica-Kirschen | alle 3 Tage neu | Frühling, Sommer |
| **Robusta-Kaffee** | *Coffea canephora* | Robusta-Setzling | 70 € | 6 Tage | 2–3 Robusta-Kirschen | alle 3 Tage neu | Frühling, Sommer, Herbst |
| **Teestrauch** | *Camellia sinensis* | Teestrauch-Steckling | 50 € | 5 Tage | 2–3 Frische Teeblätter | alle 3 Tage neu | ganzjährig |
| **Guarana** | *Paullinia cupana* | Guarana-Samen | 15 € | 3 Tage | 1–2 Guarana-Beeren | einmalig | Frühling, Sommer, Herbst |
| **Tomate** | *Solanum lycopersicum* | Tomaten-Setzling „Release Candidate“ | 40 € | 7 Tage | 2–4 Tomaten | alle 3 Tage neu | Frühling, Sommer |
| **Mate** | *Ilex paraguariensis* | Mate-Samen | 12 € | 3 Tage | 1–2 Mate-Blätter | einmalig | Herbst, Winter, Frühling |

**Was die Sorten realistisch unterscheidet:**
- **Arabica** ist mild, aromatisch und anspruchsvoll. Sie ist mehr wert, wächst langsamer und verträgt keinen Herbst.
- **Robusta** ist robuster und kräftiger, mit etwa doppelt so viel Koffein. Sie bringt weniger Geld, wächst schneller und überlebt bis zum Winter. Robusta-Espresso gibt deshalb mehr Energie.
- **Grüntee, Oolong und Schwarztee** stammen alle vom selben Strauch, *Camellia sinensis*. Den Unterschied macht allein die Verarbeitung, vor allem der Grad der Oxidation.
- **Guarana-Samen** enthalten bis zu viermal so viel Koffein wie Kaffeebohnen. Die Früchte sehen aus wie Augen.
- **Mate** enthält Koffein und Theobromin.
- **Tomaten** brauchen Wärme und wachsen deshalb nur im Frühling und Sommer. Die Pflanze wird an einem Holzstab hochgebunden und trägt rote und noch orange Früchte. Botanisch ist die Tomate eine Beere. Sie hat kein Koffein und ist die einzige Pflanze, die nicht in die Werkstatt oder ins Café geht: Tomaten verkauft man direkt über die Verkaufskiste. Dafür sind sie günstig, tragen viel und sind ein guter Einstieg, bevor die Kaffeekette läuft.

**Saisonwechsel:** Beginnt eine neue Jahreszeit, in der eine Pflanze nicht wächst, stirbt sie ab und wird braun. Man muss sie dann weghacken. Arabica und Tomaten überleben deshalb den Herbst nicht, Robusta hält bis zum Winter durch. Mate gibt es im Sommer nicht, wer im Sommer Energydrinks herstellen will, legt also vorher einen Vorrat an.

---

## Qualität

Jede Ernte bekommt eine von drei Stufen, benannt nach Software-Releases:

| Stufe | Symbol | Preis-Faktor |
|---|---|---|
| **Beta** | – | × 1,0 |
| **Stable** | silberner ★ | × 1,25 |
| **LTS** | goldener ★ | × 1,5 |

Die Chance hängt vom **Boden-Bonus** ab, also von der Hacken-Stufe beim Umgraben (0, 1 oder 2):
- LTS: 5 % + 10 % pro Bonusstufe
- Stable: 20 % + 10 % pro Bonusstufe

Weitere Einflüsse:
- **Kompost-Dünger** im Beet: +1 Stufe. **Kompost „Turbo-Build“**: +0,5 Stufen und in 35 % der Nächte einen Tag Wachstum extra.
- Eine eingestellte **QA-Testerin** erhöht den Boden-Bonus bei jeder Ernte zusätzlich um 1,5 Stufen, ab Vertrauen „Team“ um 2,5.
- Die **Tagesform** verschiebt die LTS-Chance um bis zu ±5 %.
- Ein **Backend-Entwickler** mit Vertrauen „Team“ sortiert seine Ernte: 20 % Chance auf eine Stufe mehr.

## Das Gewächshaus
Nach TICKET-003 im Rechenzentrum öffnet die Serverhalle B. Dort wächst jede Pflanze zu jeder Jahreszeit, und nichts stirbt beim Saisonwechsel. Gießen muss man trotzdem. Siehe [Rechenzentrum und Serverkeller](15-rechenzentrum-und-serverkeller.md#serverhalle-b-das-gewächshaus).

**Beim Verarbeiten** bleibt die Qualität erhalten. Bei mehreren Zutaten zählt die niedrigste. Zuerst wird der Stapel verwendet, den man in der Hand hält, danach die Stapel mit der niedrigsten Qualität. Rohrzucker hat keine Qualität und senkt sie nicht.

---

[← Übersicht](../README.md) · [← Zurück](07-cafe-und-verkauf.md) · [Weiter →](09-verarbeitung.md)
