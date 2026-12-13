# Deprecated Farm – Vom Coder zum Kaffeebauer

![Startmenü](screenshots/01-startmenue.png)

**Du warst Softwareentwickler. Dann kam die KI und du wurdest *deprecated*.**

Mit der Abfindung kaufst du ein verwildertes Grundstück tief im Nebelwald. Dort rodest du Wildnis, baust echte Kaffee- und Teesorten an und verarbeitest sie in einer verlassenen Firmenwerkstatt. Im eigenen Café verkaufst du sie an andere entlassene IT-Leute. Und du fragst dich, warum in den alten Büros nachts grünes Licht brennt.

*Deprecated Farm* ist ein gemütlich-düsteres Farming-Spiel in Pixel-Art für den Browser, angelehnt an das Genre von Stardew Valley. Das ganze Spiel ist **eine einzige HTML-Datei** ohne Bibliotheken, ohne externe Bilder und ohne Sounddateien. Jede Grafik wird zur Laufzeit gezeichnet, jeder Ton mit der Web Audio API erzeugt. Das Spiel läuft offline, am Rechner und auf dem Handy.

## ▶ Spielen

- **Lokal:** `index.html` herunterladen und im Browser öffnen. Es gibt keine Installation und keinen Build.
- **Online:** https://damaurer.github.io/Deprecated_Farm/ (sobald GitHub Pages für das Repository aktiv ist)
- Gespeichert wird automatisch beim Schlafengehen, im Browser (`localStorage`).

---

## Die Geschichte

Die Kündigung kam an einem Dienstag. Die Abfindung reicht für genau ein Grundstück: **Nummer 7**, im Nebelwald, gleich neben dem verlassenen Campus der **OBELISK GmbH**. Der Makler hat dir die Schlüssel durchs Autofenster gereicht und ist nicht ausgestiegen.

Mit der Zeit merkst du, dass das kein Zufall war. In der Werkstatt liegt ein Memo über die „planmäßige Freisetzung von Fachkräften“. In einen Server-Schrank ist ein Auge aus geschweiften Klammern geritzt `{ ◉ }`. Im Archiv liegt eine Personalakte mit deinem Namen und dem Vermerk *„Subjekt wird Ertrag liefern“*. Nachts steht jemand im Nebel.

![Die Geisterstadt bei Nacht](screenshots/06-geisterstadt-nacht.png)

Die Geschichte ist in **sechs Kapitel** gegliedert: *Deprecated*, *Wurzeln schlagen*, *Café 404*, *Das Klammer-Auge*, *Akte #0451* und *Phase 3*. Jedes Kapitel beginnt mit einer eigenen Einblendung und einem Ziel. Am Ende steht ein Cliffhanger, danach läuft die Farm endlos weiter.

![Kapitel-Einblendung](screenshots/10-kapitel.png)

→ Die ganze Geschichte (mit Spoilern): [docs/01-story.md](docs/01-story.md)

---

## So spielt es sich

### 1. Roden und anbauen
Am Anfang ist das Grundstück zugewuchert. Mit Axt und Spitzhacke räumst du Bäume, Stämme, Steine und Felsen weg und bekommst dafür Holz, Stein, Fasern und Altmetall. Jedes freie Grasfeld kann ein Beet werden.

Angebaut werden echte Nutzpflanzen: **Arabica**, **Robusta**, **Teestrauch** (*Camellia sinensis*), **Guarana**, **Mate** und **Tomaten**. Jede Pflanze hat ihre eigenen Jahreszeiten. Gegossen wird von Hand, bis du dir Sprinkler bauen kannst. Je nach Boden gibt es die Ernte in den Qualitätsstufen *Beta*, *Stable* oder *LTS*.

![Die Farm](screenshots/02-farm.png)

### 2. Bauen und automatisieren
Roden, Ernten und Angeln bringen Erfahrung. Mit jedem **Farm-Level** schaltest du neue Bau-Rezepte frei: Dünger, die Vogelscheuche „Firewall“ gegen Krähen, die Sprinkler „cron“ und „cron Pro“ und am Ende den Ernte-Bot „Webhook“, der morgens selbst erntet.

![Bau-Menü](screenshots/11-bauen.png)

### 3. Fluss und Steinbruch
Quer über die Farm fließt ein Fluss. Dort angelst du echte heimische Fische, von Rotauge und Bachforelle bis zum seltenen Wels in Sommernächten. Wenn das ❗ erscheint, musst du schnell sein. Südlich der Farm liegt ein **Steinbruch** mit Kupferadern und Bergen von E-Schrott, auf denen „deprecated“ steht.

| Angeln | Steinbruch |
|---|---|
| ![Angeln am Fluss](screenshots/03-fluss-angeln.png) | ![Steinbruch](screenshots/04-steinbruch.png) |

### 4. Verarbeiten in der Werkstatt
Östlich der Farm liegt die Geisterstadt mit dem alten OBELISK-Campus. In der Werkstatt stehen fünf umgebaute Maschinen, die so arbeiten wie in echt. Kaffeekirschen gehen durch die Nassaufbereitung zu Rohkaffee, dann in den Röster und schließlich in den Siebträger zum Espresso. Teeblätter werden je nach Oxidation zu Grüntee, Oolong oder Schwarztee. Aus Guarana, Mate, Rohrzucker und Wasser entsteht ein Energydrink.

| Geisterstadt | Werkstatt |
|---|---|
| ![Geisterstadt](screenshots/05-geisterstadt.png) | ![Werkstatt](screenshots/07-werkstatt.png) |

### 5. Verkaufen im Café 404
Getränke verkaufst du in deinem eigenen Café in der alten Kantine. Ehemalige Kolleginnen und Kollegen bestellen **Kreationen**: Cappuccino, Latte Macchiato, Flat White, Chai Latte, London Fog und IT-Spezialitäten wie „Hotfix“ oder „Legacy-System“. Im Minigame gibst du die Zutaten in der richtigen Reihenfolge in die Tasse, bevor die Geduld des Gastes abläuft. Wer schnell ist und die Rezepte auswendig kann, bekommt mehr Trinkgeld und bessere Bewertungen.

| Café | Bestell-Minigame |
|---|---|
| ![Café 404](screenshots/08-cafe.png) | ![Minigame](screenshots/09-cafe-minigame.png) |

Alles andere, also Ernte, Bohnen, Fische und Rohstoffe, kommt in die Verkaufskiste neben der Hütte. Ausgezahlt wird über Nacht.

### 6. Leute einstellen und weitergraben
Die KI hat nicht nur dich ersetzt. Immer wieder suchen ehemalige Sysadmins, Entwicklerinnen, DevOps-Leute, Tester und Vertriebler Arbeit. Gegen Tageslohn gießen, ernten und verkaufen sie für dich. Nebenbei sammelst du im Tagebuch Hinweise auf das, was OBELISK wirklich vorhat.

![Tagebuch](screenshots/12-tagebuch.png)

### 7. Neu in Version 1.1: Leben in Nebelgrund
- **Rechenzentrum:** Im alten RZ der Geisterstadt warten vier Tickets. Wer die Teile bringt, bekommt Starkstrom für die Werkstatt, einen Laptop mit Intranet-Shop und Wetterbericht, ein ganzjähriges **Gewächshaus** und am Ende 1.000 € Bug-Bounty.
- **Serverkeller:** Unter dem Steinbruch geht es zehn zufällig erzeugte Ebenen hinab. Dort gibt es Kupfererz, Seltene Chips, alte Geräte für die **Legacy-Sammlung** in der Vitrine und sechs **Logdateien**, die das Mystery vertiefen.
- **Vertrauen:** Wer mit Grau und dem Team redet und Lieblingssachen schenkt, bekommt Rabatte, Boni und Hintergrundgeschichten.
- **Release-Tage:** An jedem 8. Tag einer Jahreszeit gibt es ein kleines Fest mit eigenem Minigame (Hackathon, Retro-Abend, Shutdown-Nacht, Code Freeze).
- **Außerdem:** Werkzeug-Upgrades für Axt und Spitzhacke, Farm-Level bis 5 mit Spezialisierung, Kochen am Ofen, Aufträge am Brett im Café, Wege und Deko für die Farm, Tagesform und Wetterbericht.

| Rechenzentrum | Ticket-System |
|---|---|
| ![Rechenzentrum](screenshots/16-rechenzentrum.png) | ![Tickets](screenshots/17-tickets.png) |

| Serverkeller | Release-Tag |
|---|---|
| ![Serverkeller](screenshots/18-serverkeller.png) | ![Release-Tag](screenshots/19-release-tag.png) |

→ Alles dazu: [docs/15-rechenzentrum-und-serverkeller.md](docs/15-rechenzentrum-und-serverkeller.md) und [docs/16-leben-in-nebelgrund.md](docs/16-leben-in-nebelgrund.md)

---

## Steuerung

| Taste | Aktion |
|---|---|
| WASD / Pfeiltasten | Laufen |
| E / Leertaste / Enter / Klick | Aktion: hacken, gießen, ernten, reden, Maschinen bedienen |
| 1–0 / Mausrad | Hotbar-Platz wählen |
| I / Tab | Inventar |
| J | Tagebuch mit Kapiteln und Hinweisen |
| C | Bau-Menü |
| Esc / P | Pause |
| **B** | **Boss-Modus** |

Auf dem Handy gibt es ein Steuerkreuz, einen großen E-Knopf und Menü-Knöpfe am Rand.

| Handy: Start | Handy: Farm |
|---|---|
| ![Handy Startmenü](screenshots/14-handy-start.png) | ![Handy Farm](screenshots/15-handy-farm.png) |

### Boss-Modus
Kommt jemand rein, drückst du **B**. Sofort verdeckt ein ganz unauffälliger Bürokalender das Spiel, mit Terminen wie „Retro der Retro“, „Kickoff zum Kickoff“ und „Quick Call – ‚dauert nur 5 Minuten‘“. Das Spiel steht still und der Ton ist aus. Nochmal **B** (oder ein Doppelklick) bringt dich zurück auf die Farm.

![Boss-Modus](screenshots/13-boss-modus.png)

---

## Dokumentation

Jeder Spielschritt ist ausführlich beschrieben:

| Teil | Inhalt |
|---|---|
| [Die Geschichte](docs/01-story.md) | Sechs Kapitel vom Rauswurf bis zum Cliffhanger |
| [Spielstart und Bedienung](docs/02-bedienung.md) | Startbildschirm, Steuerung, HUD, Boss-Modus |
| [Die Spielwelt](docs/03-spielwelt.md) | Farm, Geisterstadt, Steinbruch und alle Innenräume |
| [Spielablauf](docs/04-spielablauf.md) | Zeit, Energie, Wetter und der Spielkreislauf Schritt für Schritt |
| [Farm: Hindernisse, Rohstoffe und Bauen](docs/05-farm-und-bauen.md) | Roden, Rohstoffe, Farm-Level, Bau-Menü, Krähen |
| [Angeln](docs/06-angeln.md) | Angelrute, Biss-Timing, alle Fischarten |
| [Café 404 und Verkauf](docs/07-cafe-und-verkauf.md) | Bestell-Minigame, alle Kreationen, Verkaufskiste, Preise |
| [Pflanzen und Qualität](docs/08-pflanzen-und-qualitaet.md) | Alle Pflanzen und die drei Qualitätsstufen |
| [Verarbeitung in der Werkstatt](docs/09-verarbeitung.md) | Kaffee-, Tee- und Energydrink-Herstellung |
| [Händler und Mitarbeiter](docs/10-haendler-und-mitarbeiter.md) | Grau und sein Shop, ehemalige IT-Leute einstellen |
| [Inventar, Tagesende und Speichern](docs/11-inventar-und-speichern.md) | Inventar, Schlafen, Tageszusammenfassung, Pausemenü |
| [Mystery: alle Hinweise](docs/12-mystery.md) | Alle fünf Hinweise mit Fundort (Spoiler!) |
| [Wirtschaft](docs/13-wirtschaft.md) | Zahlen und Balancing |
| [Technik](docs/14-technik.md) | Aufbau der Datei, Rendering, Speichern, Sound |
| [Rechenzentrum und Serverkeller](docs/15-rechenzentrum-und-serverkeller.md) | Tickets, Gewächshaus, Keller-Ebenen, Logdateien, Legacy-Sammlung |
| [Leben in Nebelgrund](docs/16-leben-in-nebelgrund.md) | Vertrauen, Geschenke, Release-Tage, Aufträge, Kochen |
| [Wissensdatenbank Stardew Valley](docs/stardew-wissensdatenbank/README.md) | Das Vorbild verstehen: Systeme, Orte, Figuren, Feste, Stil, Designprinzipien und Hommage-Leitlinien |

## Technik in Kürze

- Eine Datei: `index.html` mit HTML, CSS und JavaScript inline. Keine Abhängigkeiten, kein CDN, kein Build.
- Prozedurale Pixel-Art auf dem Canvas, mit dynamischem Licht, Nebel, Tag-Nacht-Wechsel, Wetter und vier Jahreszeiten.
- Alle Soundeffekte werden mit der Web Audio API erzeugt. Der Ton lässt sich schon im Startmenü ausschalten.
- Tastatur, Maus und Touch werden unterstützt.
- Alle Texte sind auf Deutsch.

## Hommage

*Deprecated Farm* ist eine Hommage an *Stardew Valley* von ConcernedApe (Eric Barone). Ohne dieses wunderbare Spiel gäbe es dieses hier nicht. Wenn dir Deprecated Farm gefällt, spiel das Original. Deprecated Farm ist ein unabhängiges Fanprojekt, steht in keiner Verbindung zu ConcernedApe und verwendet keine Namen, Figuren, Grafiken, Musik oder Texte aus Stardew Valley. Wie wir das sicherstellen, steht in den [Hommage-Leitlinien](docs/stardew-wissensdatenbank/14-hommage-leitlinien.md).
