# Händler und Mitarbeiter

[← Übersicht](../README.md) · [← Zurück](09-verarbeitung.md) · [Weiter →](11-inventar-und-speichern.md)

## Der Händler und der Shop

**Grau** steht am Waldrand der Geisterstadt, jeden Tag von **7:00 bis 23:00 Uhr**. Nachts ist sein Karren mit einer Plane abgedeckt („Zurück um 7. Nicht anfassen. Ich sehe das. – G.“). Beim ersten Treffen stellt er sich mit drei Dialogseiten vor. Danach begrüßt er dich je nach Uhrzeit anders, zeigt dein Vertrauen zu ihm und bietet seine Optionen an:

### Kaufen

| Angebot | Preis | Wirkung |
|---|---|---|
| Samen und Setzlinge (1× oder 5×) | siehe Pflanzentabelle | Nur Saatgut der aktuellen Jahreszeit ist kaufbar. Sobald das Gewächshaus offen ist, gibt es alles das ganze Jahr. |
| **Rohrzucker** (1× oder 5×) | 4 € | Zutat für Energydrinks |
| **Hacke 2.0 „Typisiert“** | 300 € | 1 Energie pro Beet, Boden-Bonus +1 |
| **Hacke Pro Max** | 1.000 € | Hackt 3 Beete in einer Reihe, Boden-Bonus +2 |
| **Gießkanne 2.0** | 350 € | Fasst 25 statt 12 Wasser |
| **Gießkanne Enterprise Edition** | 1.100 € | Fasst 40 Wasser, gießt 3 Beete in einer Reihe |
| **Altmetall** (1× oder 5×) | 30 € | Für Sprinkler und Ernte-Bots, wenn die Spitzhacke nicht genug findet |
| **Axt 2.0 „Multithreaded“** | 400 € + 5 Kupfererz | Doppelte Wirkung pro Schlag |
| **Axt „Parallel Computing“** | 1.200 € + 15 Kupfererz | Dreifache Wirkung pro Schlag |
| **Spitzhacke 2.0 „Bare Metal“** | 400 € + 5 Kupfererz | Doppelte Wirkung pro Schlag |
| **Spitzhacke „Root-Zugriff“** | 1.200 € + 15 Kupfererz | Dreifache Wirkung pro Schlag |

Mit wachsendem Vertrauen gibt Grau **Stammkunden-Rabatt** auf alles: 5 % ab „Kollege“, 10 % ab „Team“, 15 % ab „Vertraut“. Zu teure Angebote sind ausgegraut.

Sobald im Rechenzentrum das Netzwerk geflickt ist (TICKET-002), kannst du auch vom Laptop in deiner Hütte bei Grau bestellen. Geliefert wird sofort per Drohne. Mehr Ackerfläche gibt es nicht zu kaufen, die musst du dir selbst roden.

### Reden
Grau gibt Story-Hinweise, die zum Fortschritt passen, und danach immer einen von sechs Spieltipps:
1. Verarbeitete Ware bringt ein Vielfaches.
2. Mate wächst nicht im Sommer, also Vorrat anlegen.
3. Arabica stirbt im Herbst, Robusta hält bis zum Winter.
4. Eine bessere Hacke bedeutet bessere Qualität.
5. Schwarztee braucht am längsten, bringt aber am meisten.
6. Robusta-Espresso ist billiger, hat aber mehr Koffein.

Ganz am Ende, wenn ihr euch vertraut, erzählt Grau, wer er früher war.

### Schenken
Hältst du etwas Verkäufliches in der Hand, wenn du mit Grau sprichst, kannst du es ihm schenken. Mehr dazu unten bei [Vertrauen](#vertrauen).

### Tschüss
Beendet das Gespräch.

---

## Mitarbeiter: ehemalige IT-Leute einstellen

Die KI hat nicht nur dich ersetzt. Ab **Tag 3** steht morgens immer wieder jemand am Weg neben deiner Hütte und sucht Arbeit. Am Tag 3 kommt garantiert jemand, danach jeden Morgen mit 35 % Wahrscheinlichkeit, solange das Team nicht voll ist. Über Bewerber erhebt sich ein kleines Ausrufezeichen. Wer an einem Tag nicht eingestellt wird, zieht am nächsten Morgen weiter.

**So funktioniert es:**
1. Mit dem Bewerber reden. Er erzählt seine Geschichte, nennt seine Fähigkeit und seinen Tageslohn.
2. **Einstellen**, **Ablehnen** oder **Später** wählen.
3. Höchstens **3 Mitarbeiter** gleichzeitig. Jede Rolle gibt es nur einmal im Team.
4. Eingestellte Leute stehen beim Brunnen. Spricht man sie an, erzählen sie von ihrer Arbeit. Man kann sie auch **entlassen**: „Du… machst mich deprecated? Ausgerechnet du?“
5. **Löhne werden jeden Morgen fällig.** Reicht das Geld nicht, kündigt die Person: „Ohne Gehalt kein Commit.“

| Rolle | Lohn pro Tag | Fähigkeit | Hintergrund |
|---|---|---|---|
| **Ex-Systemadministrator/in** | 25 € | Gießt jeden Morgen per „cron-Job“ bis zu 16 Beete (bepflanzte zuerst) | Hat 20 Jahre Server am Leben gehalten, bis ein KI-Agent „Self-Healing“ lernte |
| **Ex-Backend-Entwickler/in** | 30 € | Erntet jeden Morgen alle reifen Pflanzen. Ist das Inventar voll, landet die Ernte in der Verkaufskiste. | 15 Jahre Java, jetzt schreibt eine KI das Java |
| **Ex-DevOps-Engineer** | 35 € | Alle Maschinen arbeiten 30 % schneller | Hat Pipelines gebaut, die ihn am Ende selbst ersetzt haben |
| **Ex-QA-Tester/in** | 30 € | Deutlich bessere Chancen auf Stable- und LTS-Qualität | Hat jeden Bug gefunden, außer dem, der sie wegrationalisiert hat |
| **Ex-Vertriebler/in** | 20 € | +15 % auf alles aus der Verkaufskiste | Hat früher „KI-Transformation“ verkauft. Zu erfolgreich. |

Jede Rolle hat drei mögliche Namen, die zufällig gewählt werden. Im Tagebuch zeigt der Abschnitt „Dein Team“ alle Mitarbeiter mit Lohn und Fähigkeit.

**Abwägen:** Ein Team aus drei Leuten kostet 75–95 € pro Tag. Das lohnt sich erst, wenn genug Beete gerodet sind und die Verarbeitung läuft. Sysadmin und Backend kümmern sich auch um die Beete im Gewächshaus.

---

## Vertrauen

Statt Herzen gibt es in Nebelgrund **Vertrauen**, mit vier Stufen: **Fremd → Kollege (15) → Team (40) → Vertraut (80)**, bis höchstens 100 Punkte. Vertrauen haben Grau und jede Person in deinem Team.

- **Reden:** Das erste Gespräch am Tag bringt +3.
- **Schenken:** Einmal am Tag. Halte etwas Verkäufliches oder Ess- und Trinkbares in der Hand und sprich die Person an. Dann erscheint „Schenken: …“. Normale Geschenke bringen +4, Lieblingssachen +10 und eine eigene Antwort.
- Beim Aufstieg in eine neue Stufe gibt es eine kleine Fanfare. Das Tagebuch zeigt alle Stufen mit Balken und Lieblingssachen.
- Beim Release-Tag „Retro am Lagerfeuer“ gibt es +5 für alle.

| Person | Mag besonders | Ab „Team“ | Ab „Vertraut“ |
|---|---|---|---|
| **Grau** | Europäischer Aal, Zander, Röstkaffee Arabica | 10 % Rabatt | 15 % Rabatt und seine Geschichte |
| **Sysadmin** | Schwarztee, Röstkaffee Robusta | gießt 24 statt 16 Beete | erzählt vom Burnout, schenkt einen Sprinkler „cron Pro“ |
| **Backend** | Hotfix-Espresso (Arabica), Fischeintopf | sortiert die Ernte (20 % Chance auf eine Qualitätsstufe mehr) | erzählt von den Schulden, schenkt 5× Turbo-Kompost |
| **DevOps** | Null-Pointer-Energy, Seltener Chip | Maschinen 40 % statt 30 % schneller | erzählt von der Angst, sich wegzuautomatisieren, schenkt 2 Chips |
| **QA** | Grüntee, Cascara-Tee | noch bessere Qualität | erzählt vom Kaputtmachen und Aufbauen, schenkt 10× Dünger |
| **Vertrieb** | Oolong, Wels | +20 % statt +15 % auf die Verkaufskiste | erzählt vom Verkauf der KI, schenkt 300 € |

Vertrauen ist an den Namen gebunden. Wer gekündigt hat und später wieder eingestellt wird, kennt dich noch.

---

[← Übersicht](../README.md) · [← Zurück](09-verarbeitung.md) · [Weiter →](11-inventar-und-speichern.md)
