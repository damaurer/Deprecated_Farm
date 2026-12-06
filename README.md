# Deprecated Farm – Vom Coder zum Kaffeebauer

Ein gemütlich-düsteres Farming-Browsergame in Pixel-Art-Optik, angelehnt an das Genre von Stardew Valley. Das ganze Spiel ist **eine einzige HTML-Datei** (`index.html`). HTML, CSS und JavaScript stehen inline darin, es gibt keine Bibliotheken, keine CDNs und keine externen Bilder oder Sounds. Alle Grafiken werden zur Laufzeit per Canvas gezeichnet, alle Soundeffekte mit der Web Audio API erzeugt. Zum Spielen öffnet man die Datei einfach im Browser, das geht auch offline.

---

## Inhalt

1. [Die Story](#die-story)
2. [Spielstart und Bedienung](#spielstart-und-bedienung)
3. [Die Spielwelt: drei Gebiete](#die-spielwelt-drei-gebiete)
4. [Zeit, Energie und Wetter](#zeit-energie-und-wetter)
5. [Schritt für Schritt: der Spielkreislauf](#schritt-für-schritt-der-spielkreislauf)
6. [Hindernisse, Rohstoffe und Bauen](#hindernisse-rohstoffe-und-bauen)
7. [Angeln](#angeln)
8. [Café 404: Getränke verkaufen](#café-404-getränke-verkaufen)
9. [Pflanzen](#pflanzen)
10. [Qualität](#qualität)
11. [Verarbeitung in der Werkstatt](#verarbeitung-in-der-werkstatt)
12. [Verkauf](#verkauf)
13. [Der Händler und der Shop](#der-händler-und-der-shop)
14. [Mitarbeiter: ehemalige IT-Leute einstellen](#mitarbeiter-ehemalige-it-leute-einstellen)
15. [Inventar und Hotbar](#inventar-und-hotbar)
16. [Tagesende, Schlafen und Speichern](#tagesende-schlafen-und-speichern)
17. [Der Mystery-Strang: alle Hinweise](#der-mystery-strang-alle-hinweise)
18. [Wirtschaft: Zahlen im Überblick](#wirtschaft-zahlen-im-überblick)
19. [Technik](#technik)

---

## Die Story

Du warst Softwareentwickler. Dann kam die KI und hat deinen Job übernommen. Du wurdest **„deprecated“**.

Mit deiner Abfindung kaufst du ein verwildertes Grundstück tief in einem dunklen, nebligen Wald: **Grundstück 7**. Dort stehen eine kleine Holzhütte und jede Menge Wildnis: Bäume, umgestürzte Stämme, Felsbrocken, Steine und Unkraut. Alles, was du anbauen willst, musst du dir erst freiräumen. Quer über das Grundstück fließt ein breiter Fluss, im Süden liegt ein alter Steinbruch, auf dem die OBELISK GmbH offenbar ihre ausgemusterte Hardware entsorgt hat. Östlich deiner Farm führt ein Weg über eine Holzbrücke in eine verlassene Firmensiedlung: den **OBELISK-Campus Nebelgrund**. Die Einheimischen nennen ihn nur „die Geisterstadt“. Dort stehen zwei alte Bürogebäude und mehrere verfallene Mitarbeiterhäuser der **OBELISK GmbH**. Über diese Firma spricht niemand gern. Dein Plan ist ein Neustart als Bauer: Kaffee, Tee und Energydrinks statt Sprints und Stand-ups.

Eine Frage lässt dich aber nicht los: **Warum brennt nachts grünes Licht in den Büros?**

Am Waldrand der Geisterstadt steht **Grau**, ein Händler im Kapuzenmantel mit leuchtenden Augen. Er verkauft dir alles, was du brauchst, und sagt zur Begrüßung: „Ich habe dich erwartet. Ich erwarte alle.“ Er warnt dich: Wenn du nachts Licht in den alten Büros siehst, „dann hast du dich getäuscht“.

Du bist nicht der Einzige, den die KI ersetzt hat. Mit der Zeit tauchen auf deiner Farm **weitere ehemalige IT-Leute** auf: Sysadmins, Entwicklerinnen, DevOps-Engineers, Tester, Vertriebler. Sie suchen Arbeit, und du kannst sie einstellen.

Beim Arbeiten findest du nach und nach heraus, dass OBELISK nie verschwunden ist. Die Firma ist eine Geheimgesellschaft, die Entlassungen durch KI gezielt plant („Projekt OBELISK, Phase 2: Freisetzung von Fachkräften“). Die Entlassenen bekommen über Strohleute genau diese Grundstücke im Nebelwald verkauft. In einer Personalakte findest du deinen eigenen Namen als **Subjekt #0451**: Deine Abfindung war „so bemessen, dass sie exakt für Grundstück 7 reicht“. Die Gesellschaft erwartet von dir „Ertrag“.

Am Ende führt dich die Spur in einen Keller unter dem Archiv. Dort begrüßt dich ein Monitor mit dem Klammer-Auge `{ ◉ }`:

> HALLO, #0451. WIR HABEN DICH ERWARTET.
> DEINE ENTLASSUNG WAR KEIN FEHLER. DEIN GRUNDSTÜCK WAR KEIN ZUFALL. DEINE ERNTE WIRD BEREITS ERWARTET.
> PHASE 3 BEGINNT MIT DEM NÄCHSTEN VOLLMOND. BITTE ARBEITE NORMAL WEITER.

Der Bildschirm erlischt, über dir fällt eine Tür ins Schloss, und es heißt **„Fortsetzung folgt …“**. Das ist der Cliffhanger von Version 1. Danach läuft die Farm endlos weiter.

---

## Spielstart und Bedienung

### Startbildschirm
- Titel „~~Deprecated~~ Farm“ (das Wort „Deprecated“ ist durchgestrichen wie eine veraltete API), darunter „Vom Coder zum Kaffeebauer“ und ein kurzer Intro-Text zur Story.
- **Neues Spiel**: Gibt es schon einen Spielstand, fragt der Knopf erst „Spielstand überschreiben?“. Ein zweiter Klick startet neu.
- **Fortsetzen**: Ist nur aktiv, wenn ein Spielstand existiert.
- Im Hintergrund schwenkt die Kamera nachts durch die neblige Geisterstadt.

### Einführung (Tag 1)
Ein neues Spiel beginnt in deiner Hütte. Fünf Dialogseiten erklären die Ausgangslage und die Grundlagen: Hindernisse mit Axt und Spitzhacke wegräumen, hacken, säen, gießen, Gießkanne füllen, Verkaufskiste, der Weg in die Geisterstadt, Werkstatt, Händler, Café, Speichern beim Schlafen und das Tagesende um 2:00 Uhr.

### Steuerung

| Eingabe | Aktion |
|---|---|
| WASD / Pfeiltasten | Laufen |
| E / Leertaste / Enter / Linksklick | Aktion: Werkzeug benutzen, ernten, reden, Maschinen bedienen, Türen öffnen |
| 1–9, 0 / Mausrad | Hotbar-Platz wählen |
| I / Tab | Inventar |
| J | Tagebuch |
| B | Bau-Menü |
| Esc / P | Pausemenü mit Steuerungsübersicht |
| Handy | Virtuelles Steuerkreuz links, E-Knopf rechts, Hotbar antippen, Knöpfe 🎒 📓 🔨 ☰ oben rechts. Dialoge antippen zum Weiterblättern. |

**Wie die Aktion funktioniert:** Vor der Spielfigur ist immer ein Zielfeld markiert. Unten am Bildschirm zeigt ein Hinweis, was E dort gerade tun würde, zum Beispiel „E: Hacken“, „E: Ernten“, „→ Zur Geisterstadt“ oder „Guarana: noch 2 Tag(e) – durstig!“. Für die Aktion gilt diese Reihenfolge:
1. Steht auf dem Zielfeld eine **reife Pflanze**, wird sie geerntet, egal was du in der Hand hältst.
2. Steht dort ein **Objekt** (Maschine, Kiste, Tür, Person, Hindernis, Sprinkler …), wird damit interagiert. Bei Hindernissen schlägt man mit dem passenden Werkzeug zu.
3. Sonst wird das **gehaltene Item** benutzt: Hacke, Gießkanne, Samen, Dünger, ein Bau-Gegenstand zum Aufstellen oder ein Getränk zum Trinken.

Türen öffnen sich auch, wenn man einfach dagegen läuft. Den Übergang zwischen den Gebieten betritt man, indem man über den Weg aus dem Bild läuft.

### HUD
- Oben links: Jahreszeit, Tag, Jahr, Wetter und aktueller Ort.
- Oben rechts: Uhrzeit, Geld und Energieleiste (rot unter 25 %).
- Unten: Hotbar mit 10 Plätzen, Stückzahl, Qualitätsstern und Wasserstand der Gießkanne.
- Kurze Meldungen (Toasts) erscheinen am oberen Rand. Über der Spielwelt schweben Texte wie „+2 Arabica-Kirschen ★LTS“.

---

## Die Spielwelt: drei Gebiete

Wie in Stardew Valley ist die Welt in **getrennte Gebiete** aufgeteilt. Läuft man auf dem Weg aus dem Bild, wechselt man mit einer kurzen Abblende ins Nachbargebiet.

### Gebiet 1: Grundstück 7 – die Farm (56 × 40 Felder)
Hier wird angebaut und geangelt. Ringsum steht dichter Wald, von Norden nach Süden fließt ein breiter Fluss quer über das Grundstück.

| Ort | Lage | Funktion |
|---|---|---|
| **Deine Hütte** | Nordwesten | Hier steht dein Bett. Abends leuchten die Fenster warm, aus dem Schornstein steigt Rauch. |
| **Verkaufskiste** | rechts neben der Hütte | Ware einlegen, ausgezahlt wird über Nacht |
| **Wildnis** | überall | Bäume, Baumstümpfe, umgestürzte Stämme, Steine, Felsbrocken und Unkraut. Jedes freie Grasfeld kann ein Beet werden. Rund um die Hütte ist es beim Start schon frei. |
| **Brunnen** | östlich der Hütte am Weg | Gießkanne auffüllen |
| **Fluss** | Osten, von Nord nach Süd | Vier Felder breit, mit Strömung. Gießkanne auffüllen und angeln (Forelle, Zander, Wels …) |
| **Holzbrücke** | wo der Weg den Fluss kreuzt | Der einzige Weg über den Fluss zur Geisterstadt |
| **Teich** | Südwesten | Gießkanne auffüllen und angeln (Karpfen …) |
| **Bewerber-Platz** | am Weg neben der Hütte | Hier warten Leute, die Arbeit suchen |
| **Mitarbeiter** | beim Brunnen | Eingestellte Leute stehen hier und erzählen von ihrer Arbeit |
| **Wegweiser** | Ostrand | „→ OBELISK-Campus Nebelgrund“, darunter mit Kreide: „Geisterstadt“ |
| **Ausgang Ost** | am Weg hinter der Brücke | Führt in die Geisterstadt |
| **Weg nach Süden** | Mitte der Farm, mit Schild „↓ Steinbruch“ | Führt in den Steinbruch |

### Gebiet 2: Geisterstadt Nebelgrund (40 × 30 Felder)
Die verlassene Firmensiedlung der OBELISK GmbH.

| Ort | Lage | Funktion |
|---|---|---|
| **Ortsschild** | Eingang im Westen | „Einwohner: 0. Stand: nach dem KI-Rollout.“ |
| **Werkstatt** (Bürogebäude A) | Norden | Drinnen stehen die fünf Verarbeitungsmaschinen und zwei Hinweise |
| **Archiv** (Bürogebäude B) | Südosten | Anfangs mit Kartenleser verschlossen („403 – ZUGRIFF VERWEIGERT“) |
| **Mitarbeiterhaus** | Norden | Vernagelt. Zettel an der Tür: „Bitte Badge tragen.“ |
| **Café 404** (ehemalige Kantine) | Westen, am Weg | Dein Café. Hier verkaufst du Kaffee, Tee und Energydrinks an Gäste. Tagsüber leuchten die Fenster, außerhalb der Öffnungszeiten hängt ein „ZU“-Schild an der Tür. |
| **Ehemaliger Kreativraum** | Süden | Tischkicker-Gerippe und ein Sitzsack, der langsam zu Moos wird |
| **Grau, der Händler** | Waldrand im Südwesten | Hat einen Karren mit gestreiftem Dach und eine Laterne |
| **Laternen** | 5 Stück an den Wegen | Gehen abends von selbst an |
| **Ausgang West** | am Weg | Führt zurück zur Farm |

Auf beiden Karten wachsen am Waldrand **Leuchtpilze**, die nachts türkis schimmern.

### Gebiet 3: Steinbruch Nebelgrund (40 × 30 Felder)
Südlich der Farm, über den Weg in der Mitte erreichbar. Ein grauer Kessel aus Schotter, umgeben von Felswänden. Hier wächst nichts, dafür gibt es Rohstoffe.

| Ort | Funktion |
|---|---|
| **Geröll** | Steine, Felsbrocken, **Kupferadern** und **E-Schrott-Haufen** (siehe [Hindernisse](#hindernisse)). Abgebautes Geröll kommt nachts teilweise wieder: Fällt der Bestand unter 75, gehen bis zu 14 neue Brocken ab. |
| **Baggersee** | Wasser im Südosten: Gießkanne füllen und angeln (zählt wie ein Teich) |
| **Blechschild** | „OBELISK GmbH – Entsorgungsfläche 3. Hardware ohne Asset-Tag hier abladen.“ |
| **Zwei Schrotthaufen** | Ausgemusterte Server und Laptops. Zettel: „Training abgeschlossen. Kann weg.“ Auf jedem Laptop steht mit Edding „deprecated“. Die Gehäuse sind noch warm … |
| **Ausgang Nord** | Zurück zur Farm |

### Innenräume
- **Hütte**: Bett, Tisch mit Laptop, Bücherregal, Fenster, Ofen, Teppich, Kaktus.
- **Werkstatt** (ehemaliges Großraumbüro): Nassaufbereitung, Trommelröster, Siebträger, Teemanufaktur, Abfüllanlage, Notiz-Board mit der ganzen Produktionskette, Server-Schrank mit blinkenden LEDs, Schreibtisch mit Memo, Wasserspender, Drucker („PC LOAD LETTER“), vertrockneter Büro-Ficus.
- **Café 404** (ehemalige Kantine): lange Holztheke mit Lücke rechts, Siebträger, Tassenregal, Karte an der Wand, zwei Tische, Teppich, Ficus.
- **Archiv**: drei Aktenschränke, Terminal, ein leuchtendes Symbol am Boden, eine Stahltür mit Tastenfeld.
- **Keller**: Kabel am Boden und ein großer Monitor mit dem Klammer-Auge.

Fast jedes Objekt hat einen eigenen, meist humorvollen Text, zum Beispiel:
- Laptop: „Alle Mails von Recruitern, alle für ‚Prompt Whisperer (m/w/d)‘“
- Kaktus: „Dein einziges stabiles Deployment“
- Regal: „Auf jedem Cover ein Tier, das du nie wieder sehen wirst“

---

## Zeit, Energie und Wetter

### Zeit
- Ein Tag beginnt um **06:00** und endet spätestens um **02:00** nachts.
- 1 Echtzeitsekunde entspricht 1,6 Spielminuten, ein ganzer Tag dauert also etwa 12,5 Minuten.
- In Menüs und Dialogen bleibt die Zeit stehen.

### Tag und Nacht
- Morgens zwischen 6:00 und 7:30 ist es noch dämmrig und neblig.
- Ab 17:30 wird es dunkel, ab 21:00 ist tiefe Nacht.
- Nachts leuchten Laternen, die Hüttenfenster und die Leuchtpilze. Die Bürogebäude der Geisterstadt leuchten unheimlich grün, manche Fenster flackern. Die Spielfigur hat einen kleinen Lichtkegel.
- Es gibt immer leichten Nebel in zwei Ebenen, die sich gegeneinander verschieben.

### Jahreszeiten
- Frühling, Sommer, Herbst und Winter dauern **je 10 Tage**. Ein Jahr hat 40 Tage, danach geht es endlos weiter.
- Gras und Bäume ändern ihre Farbe: Im Herbst wird das Laub orange, im Winter liegt Schnee.

### Wetter
Ab Tag 3 wird das Wetter jeden Morgen neu ausgewürfelt:
- Frühling bis Herbst: 20 % Regen, 20 % dichter Nebel, sonst klar.
- Winter: 35 % Schnee, 25 % Nebel, sonst klar.
- **Regen gießt automatisch alle Beete**, auch solche, die man an diesem Tag neu hackt.

### Energie
- Maximal 100 Energiepunkte.
- Angeln kostet 3 Energie pro Auswurf.
- Hacken kostet 2 Energie pro Beet, mit der verbesserten Hacke nur 1. Gießen kostet 1 pro Gießvorgang. Jeder Schlag mit Axt oder Spitzhacke kostet 2, Unkraut ausreißen 1. Säen und Ernten kosten nichts.
- Bei zu wenig Energie erscheint die Meldung „Dein Akku ist leer“.
- Energie gibt es nur durch Schlafen oder durch das Trinken eigener Produkte (siehe unten).

---

## Schritt für Schritt: der Spielkreislauf

### Schritt 1 – Platz schaffen und Boden hacken
Erst räumst du Hindernisse weg (siehe [Hindernisse, Rohstoffe und Bauen](#hindernisse-rohstoffe-und-bauen)). Dann Hacke wählen (Taste 1), vor ein freies Grasfeld stellen und E drücken.
- Das Beet wird umgegraben und erscheint als dunkle, gefurchte Erde.
- Der Boden merkt sich die Stufe deiner Hacke. Das bestimmt später die **Qualität** der Ernte.
- Mit der Hacke räumst du auch abgestorbene Pflanzen weg.
- Mögliche Fehlermeldungen: „Da liegt ein Hindernis im Weg. Erst wegräumen.“, „Da wächst schon etwas“, „Schon gehackt“, „Hier kann man nicht hacken“ (Weg, Wasser, Wald).

### Schritt 2 – Säen
Samen oder Setzling wählen und auf ein gehacktes, leeres Beet E drücken.
- Gesät werden kann nur, wenn die Pflanze **in der aktuellen Jahreszeit wächst**. Sonst erscheint zum Beispiel „Mate wächst nicht im Sommer“.

### Schritt 3 – Gießen
Gießkanne wählen (Taste 2) und auf ein gehacktes Beet E drücken. Das Beet wird dunkler.
- Jedes Beet verbraucht 1 Wasser. Die Gießkanne fasst anfangs 12 Wasser.
- **Auffüllen** am Brunnen, am Teich, am Fluss, am Baggersee oder am Wasserspender in der Werkstatt.
- **Pflanzen wachsen nur in Nächten, nach denen sie an dem Tag gegossen waren.** Jeden Morgen trocknen alle Beete wieder aus, außer es regnet.

### Schritt 4 – Wachsen lassen
Jede gegossene Pflanze wächst über Nacht um einen Tag. Die Wachstumsstufen sieht man direkt am Beet: Saatkorn, Keimling, kleine Pflanze, große Pflanze und schließlich die reife Pflanze mit Früchten, die leicht glitzert.

### Schritt 5 – Ernten
Auf eine reife Pflanze E drücken.
- Jede Ernte bringt 1–3 Stück, je nach Pflanze. Die Qualität wird ausgewürfelt (siehe [Qualität](#qualität)).
- **Guarana und Mate** verschwinden nach der Ernte, das Beet bleibt gehackt.
- **Kaffee und Tee** bleiben stehen und tragen alle 3 Tage erneut.
- Ist das Inventar voll, erscheint „Inventar voll!“ und die Pflanze bleibt stehen.

### Schritt 6 – In die Geisterstadt gehen
Auf dem Weg nach Osten aus der Farm laufen. In der Geisterstadt liegen Werkstatt, Archiv und der Händler.

### Schritt 7 – Verarbeiten
Die Ernte in die Werkstatt bringen, die passende Zutat in die Hand nehmen und die Maschine benutzen. Die Maschine arbeitet in Spielzeit (1 bis 12 Stunden). Ist sie fertig, piept sie und das Produkt schwebt über ihr. Mit E holt man es ab. Kaffee durchläuft drei Maschinen hintereinander. Details unter [Verarbeitung](#verarbeitung-in-der-werkstatt).

### Schritt 8 – Verkaufen
- **Getränke** (Espresso, Grüntee, Oolong, Schwarztee, Energydrink) verkaufst du nur im **Café 404** in der Geisterstadt. Dort bereitest du für Gäste Kreationen zu und kassierst sofort (siehe [Café 404](#café-404-getränke-verkaufen)).
- **Alles andere** (Ernte, Bohnen, Fische, Rohstoffe) legst du auf der Farm in die Verkaufskiste. Ausgezahlt wird über Nacht.

### Schritt 9 – Aufrüsten und Leute einstellen
Mit dem Geld beim Händler Grau mehr Samen, Rohrzucker, Altmetall, eine bessere Hacke oder eine größere Gießkanne kaufen. Mit Rohstoffen im Bau-Menü (B) Sprinkler, Vogelscheuchen, Dünger und Ernte-Bots bauen. Wartet ein Bewerber an der Farm, kann man ihn einstellen.

### Schritt 10 – Schlafen
Ins Bett gehen. Der Tag endet, die Tageszusammenfassung erscheint, und das Spiel wird gespeichert. Am nächsten Morgen geht es mit Schritt 1 oder 3 weiter.

Nebenbei erkundet man die Geisterstadt und findet die Mystery-Hinweise.

---

## Hindernisse, Rohstoffe und Bauen

Wie in Stardew Valley ist das Grundstück am Anfang zugewuchert. Wer mehr anbauen will, rodet. Was man dabei findet, wird zu Baumaterial, und daraus baut man Gegenstände, die die Farm automatisieren.

### Hindernisse

Auf der Farm:

| Hindernis | Werkzeug | Schläge | Ergibt |
|---|---|---|---|
| **Baum** | Axt | 5 | 4–6 Holz, danach bleibt ein Baumstumpf stehen |
| **Baumstumpf** | Axt | 3 | 2–3 Holz |
| **Umgestürzter Baum** (2 Felder breit) | Axt | 6 | 7–10 Holz |
| **Stein** | Spitzhacke | 2 | 1–2 Stein, mit 15 % Chance 1 Altmetall |
| **Felsbrocken** | Spitzhacke | 6 | 5–7 Stein und 1–3 Altmetall |
| **Unkraut** | jedes Werkzeug oder die leere Hand | 1 | 1–2 Pflanzenfasern |

Im Steinbruch gibt es Steine und Felsbrocken wie oben und zusätzlich:

| Hindernis | Werkzeug | Schläge | Ergibt |
|---|---|---|---|
| **Kupferader** (grün-orange Flecken) | Spitzhacke | 5 | 2–4 Kupfererz und 1–2 Stein |
| **E-Schrott-Haufen** (alte Platinen, Kabel, Gehäuse) | Spitzhacke | 3 | 2–4 Altmetall |

- Jeder Schlag kostet 2 Energie, Unkraut 1. Das Hindernis wackelt, Splitter fliegen, und über angeschlagenen Hindernissen zeigt ein kleiner Balken, wie viel noch fehlt.
- Mit dem falschen Werkzeug passiert nichts. Der Hinweis unten sagt, was man braucht, etwa „Felsbrocken – braucht Spitzhacke“.
- **Altmetall (E-Schrott)** sind alte Platinen und Kupferdraht, die jemand auf dem Grundstück vergraben hat. Wer, verrät das Spiel nicht.
- **Die Wildnis wächst nach:** Jede Nacht tauchen 3–6 neue Hindernisse auf (meist Unkraut und Steine, manchmal ein Stumpf oder ein junger Baum), aber nie auf Beeten, Wegen oder direkt an der Hütte.
- Rohstoffe kann man auch verkaufen: Holz und Stein 2 €, Fasern 1 €, Altmetall 10 €, Kupfererz 8 €. Beim Händler kostet Altmetall 30 €.

### Farm-Level: Rezepte nach und nach freischalten
Am Anfang kennst du nur die einfachen Rezepte. Für Arbeit auf der Farm bekommst du **Erfahrungspunkte (EP)**, und mit jedem Farm-Level kommt ein neues Bau-Rezept dazu.

| Tätigkeit | EP |
|---|---|
| Unkraut ausreißen | 1 |
| Stein oder Baumstumpf wegräumen | 2 |
| Baum, umgestürzten Stamm, Felsbrocken, Kupferader oder E-Schrott-Haufen wegräumen | 4 |
| Eine Pflanze von Hand ernten | 3 |
| Einen Fisch fangen | 3 |

| Farm-Level | ab EP | Neu freigeschaltet |
|---|---|---|
| 0 | 0 | Kompost-Dünger, Vogelscheuche „Firewall“ |
| 1 | 40 | Sprinkler „cron“ |
| 2 | 150 | Sprinkler „cron Pro“ |
| 3 | 350 | Ernte-Bot „Webhook“ |

Beim Aufstieg ertönt eine kleine Fanfare, ein Hinweis nennt das neue Rezept, und die Tageszusammenfassung erwähnt es noch einmal. Im Bau-Menü stehen oben das aktuelle Level und die EP bis zum nächsten. Gesperrte Rezepte sind abgedunkelt, mit Schloss und „Wird mit Farm-Level X freigeschaltet“.

### Bau-Menü (B oder 🔨)

| Gegenstand | Material | Wirkung |
|---|---|---|
| **Kompost-Dünger** (2 Stück) | 3 Fasern, 1 Holz | Auf ein gehacktes Beet streuen. Der Boden-Bonus steigt dauerhaft um 1, das heißt bessere Qualität. |
| **Vogelscheuche „Firewall“** | 15 Holz, 10 Fasern, 1 Altmetall | Schützt alle Pflanzen im Umkreis von 6 Feldern vor Krähen |
| **Sprinkler „cron“** (ab Level 1) | 2 Altmetall, 6 Stein, 2 Holz | Gießt jeden Morgen die 4 angrenzenden Beete (oben, unten, links, rechts) |
| **Sprinkler „cron Pro“** (ab Level 2) | 5 Altmetall, 3 Kupfererz, 10 Stein, 5 Holz | Gießt jeden Morgen alle 8 umliegenden Beete |
| **Ernte-Bot „Webhook“** (ab Level 3) | 10 Altmetall, 6 Kupfererz, 15 Holz, 10 Stein | Erntet jeden Morgen alle reifen Pflanzen im 5 × 5-Bereich um sich herum. Die Ernte landet im Inventar, bei Platzmangel in der Verkaufskiste. |

- Fehlende Materialien sind rot markiert, der Bauen-Knopf ist dann ausgegraut.
- **Aufstellen:** den Gegenstand in die Hand nehmen und E auf ein freies Grasfeld drücken (nicht auf ein Beet).
- **Abbauen:** mit Axt oder Spitzhacke auf den Gegenstand schlagen, oder E drücken und „Abbauen“ wählen. Er kommt zurück ins Inventar.
- Sprinkler spritzen morgens sichtbar Wasser, der Ernte-Bot blinkt mit grünen Augen und rotem Signallicht.

### Krähen
Ab Tag 5 kommen Krähen, sobald mindestens 8 Pflanzen wachsen. In 45 % der Nächte frisst eine Krähe eine Pflanze, die nicht im Schutzbereich einer Vogelscheuche steht. Die Tageszusammenfassung meldet das.

---

## Angeln

Mit der **Angelrute** (Startausrüstung, Taste 5) kann man überall dort fischen, wo Wasser ist: im Fluss, im Teich und im Baggersee des Steinbruchs.

1. Rute in die Hand nehmen, vor das Wasser stellen. Der Hinweis zeigt „E: Angeln (Fluss)“ oder „E: Angeln (Teich)“.
2. E drücken: Die Schnur fliegt, die rot-weiße Pose schwimmt im Wasser. Das kostet 3 Energie. Solange die Schnur im Wasser ist, bleibt die Figur stehen.
3. Warten. Manchmal **zupft** ein Fisch nur kurz (leises Pling, die Pose zuckt). Wer jetzt einholt, hat zu früh angeschlagen.
4. Beim echten **Biss** taucht die Pose ab, ein ❗ erscheint über dem Kopf, und es klingt deutlich. Jetzt hat man gut eine halbe Sekunde, um E zu drücken.
5. Zu spät: „Der Fisch hat den Köder geklaut und ist weg.“ Zu früh: „Nichts dran.“

### Fische
Alles echte heimische Süßwasserarten. Welche beißen, hängt von Gewässer, Jahreszeit und Uhrzeit ab. „Nachts“ heißt ab 20:00 Uhr bis 6:00 Uhr. Bei Regen beißen seltene Fische doppelt so oft.

| Fisch | Preis | Wo | Wann | Häufigkeit |
|---|---|---|---|---|
| Rotauge | 12 € | Fluss, Teich | immer | sehr häufig |
| Flussbarsch | 20 € | Fluss, Teich | immer | häufig |
| Karpfen | 28 € | Teich | Frühling bis Herbst | häufig |
| Bachforelle | 35 € | Fluss | Frühling bis Herbst | mittel |
| Hecht | 55 € | Fluss, Teich | Herbst, Winter, Frühling | selten |
| Europäischer Aal | 48 € | Fluss, Teich | Sommer und Herbst, nachts | selten |
| Zander | 60 € | Fluss | ganzjährig, nachts | selten |
| Wels | 120 € | Fluss | Sommer, nachts | sehr selten |

In 8 % der Fälle hängt statt eines Fisches Müll am Haken: ein **verheddertes LAN-Kabel** (1 €) oder ein **versunkener Router**, der 1 Altmetall bringt. Fische verkauft man über die Verkaufskiste, und jeder Fisch gibt 3 EP.

---

## Café 404: Getränke verkaufen

Die alte OBELISK-Kantine im Westen der Geisterstadt machst du als **Café 404** wieder auf. Hier verkaufst du Espresso, Tee und Energydrinks, aber nicht als Flasche über den Tresen: Die Gäste bestellen **Kreationen**, die du an der Theke zusammenstellst.

### Ablauf
1. **Öffnungszeiten:** 8:00 bis 20:00 Uhr. Beim Betreten zeigt ein Hinweis die aktuelle Bewertung. Ist geschlossen oder hast du kein einziges Getränk dabei, kommt niemand.
2. **Gäste kommen:** Solange du im Café bist, tritt alle 14–30 Spielminuten jemand an die Theke, höchstens drei gleichzeitig. Bei guter Bewertung kommen sie öfter. Gäste bestellen nur, was du mit deinem Inventar auch zubereiten kannst. Über ihnen schwebt eine Tasse, die rot wird, wenn sie ungeduldig werden. Nach 150 Spielminuten gehen sie.
3. **Bestellung annehmen:** von hinter der Theke (durch die Lücke rechts) oder von vorne den Gast ansprechen. Es öffnet sich das Minigame. Die Spielzeit steht still, solange das Minigame offen ist.
4. **Zubereiten:** Zutaten in der **richtigen Reihenfolge** in die Tasse geben. Die Tasse füllt sich sichtbar von unten nach oben mit farbigen Schichten. Oben läuft der **Geduldsbalken** ab (gut 20–40 Sekunden, je nach Rezept).
   - **Aus dem Inventar:** Espresso Arabica, Espresso Robusta, Grüntee, Oolong, Schwarztee, Energydrink. Die Zahl zeigt, wie viele du noch hast.
   - **Von der Theke (gratis):** heißes Wasser, warme Milch, Milchschaum, Eiswürfel, Tonic Water, Zitrone, Honig, Rohrzucker-Sirup, Vanillesirup, Chai-Gewürz.
   - **Ausleeren** kostet ein Zehntel der Geduld. **Ablehnen** schickt den Gast weg.
5. **Servieren:** Stimmt alles, wird abgerechnet. Produkte werden erst jetzt aus dem Inventar genommen, immer die beste Qualität zuerst.

### Rezepte lernen
Die ersten **zwei Male** liegt bei jeder Kreation ein **Rezeptzettel** dabei. Danach musst du sie auswendig können. Man kann spicken, bekommt dann aber höchstens 4 Sterne. An der Wand hängt eine **Karte** mit allen Kreationen.

### Die Kreationen

| Kreation | Zutaten in Einfüll-Reihenfolge | Hintergrund |
|---|---|---|
| Espresso | Espresso | |
| Doppio | Espresso, Espresso | doppelter Espresso |
| Americano | Espresso, heißes Wasser | Wasser zuerst wäre ein „Long Black“ |
| Cappuccino | Espresso, warme Milch, Milchschaum | |
| Latte Macchiato | warme Milch, Milchschaum, Espresso | Der Espresso wird durch den Schaum gegossen, dadurch entstehen die Schichten |
| Flat White | Espresso, Espresso, warme Milch | Doppio mit wenig, fein geschäumter Milch |
| Espresso Tonic | Eiswürfel, Tonic Water, Espresso | Espresso obendrauf, damit er nicht überschäumt |
| Grüntee mit Honig | Grüntee, Honig | |
| Oolong pur | Oolong | |
| Chai Latte | Schwarztee, Chai-Gewürz, warme Milch, Milchschaum | |
| London Fog | Schwarztee, Vanillesirup, Milchschaum | Earl-Grey-Latte aus Vancouver |
| Eistee Zitrone | Eiswürfel, Schwarztee, Zitrone, Rohrzucker-Sirup | |
| Energy on the Rocks | Eiswürfel, Energydrink | |
| Legacy-System | Schwarztee, warme Milch, Zucker-Sirup | „Läuft seit Jahren, keiner weiß warum.“ |
| Hotfix | Eiswürfel, Energydrink, Espresso | „Es ist Freitag, 16:55.“ |
| Deadline | Espresso, Espresso, Energydrink | „Nein, ich will nicht darüber reden.“ |

„Espresso“ heißt: Arabica oder Robusta. Manche Gäste sagen aber ausdrücklich **„Aber nur mit Arabica!“**. Bekommen sie Robusta, gibt es kein Trinkgeld und zwei Sterne weniger.

### Preis, Trinkgeld und Bewertung
- **Preis** = Warenwert der verwendeten Produkte (mit Qualitätsaufschlag) × 1,4 + 5 € pro Theken-Zutat. Ein Cappuccino mit Arabica-Espresso bringt so 136 € statt 90 € in der Verkaufskiste.
- **Trinkgeld:** bis zu 30 % obendrauf. Es hängt davon ab, wie viel Geduld noch übrig ist, und von der Bewertung des Cafés.
- **Sterne pro Gast:** 5 bei schnellem Servieren (mehr als 60 % Geduld übrig), 4 bei mittlerem Tempo, sonst 3. Höchstens 4 nach dem Spicken. Falsches Getränk: 1 Stern, kein Geld. Geduld abgelaufen: 1 Stern. Zu lange in der Schlange gewartet: 2 Sterne.
- **Bewertung des Cafés:** Durchschnitt der letzten 10 Gäste (startet bei 3 Sternen). Eine gute Bewertung bringt mehr Gäste und mehr Trinkgeld.
- Jeder bediente Gast bringt 2 EP. Die Tageszusammenfassung meldet Gäste, Einnahmen und Bewertung des Vortags.

### Die Gäste
Ehemalige Kolleginnen und Kollegen aus der IT, darunter Jana (Scrum Master), Kevin (Werkstudent), Dr. Ahrens (CTO a. D.), Mehmet (Data Scientist), Lea (Prompt Engineer), Jonas (Blockchain, immer noch) und Uwe (COBOL-Entwickler). Jede Kreation hat ihren eigenen Bestellsatz, zum Beispiel: „Einen Flat White. Doppelter Espresso, wenig Milch. Ich war mal in Melbourne. Remote.“

### Einrichtung
Siebträgermaschine („zieht nur noch Milchschaum“), Tassenregal mit Firmentassen („I survived the migration“ … und eine trägt deinen Namen), Kreidetafel mit der Karte, zwei Tische mit eingeritztem Code, ein Teppich und der unvermeidliche Büro-Ficus.

---

## Pflanzen

Alle Pflanzen sind echte Nutzpflanzen. Die Wachstumszeiten sind fürs Spiel stark verkürzt: Ein echter Kaffeestrauch braucht 3–4 Jahre bis zur ersten Ernte. Das Spiel kommentiert das mit „Wir haben das Deployment beschleunigt“.

| Pflanze | Botanischer Name | Saatgut | Preis | Wachstum | Ernte | Danach | Jahreszeiten |
|---|---|---|---|---|---|---|---|
| **Arabica-Kaffee** | *Coffea arabica* | Arabica-Setzling | 110 € | 8 Tage | 2–3 Arabica-Kirschen | alle 3 Tage neu | Frühling, Sommer |
| **Robusta-Kaffee** | *Coffea canephora* | Robusta-Setzling | 70 € | 6 Tage | 2–3 Robusta-Kirschen | alle 3 Tage neu | Frühling, Sommer, Herbst |
| **Teestrauch** | *Camellia sinensis* | Teestrauch-Steckling | 50 € | 5 Tage | 2–3 Frische Teeblätter | alle 3 Tage neu | ganzjährig |
| **Guarana** | *Paullinia cupana* | Guarana-Samen | 15 € | 3 Tage | 1–2 Guarana-Beeren | einmalig | Frühling, Sommer, Herbst |
| **Mate** | *Ilex paraguariensis* | Mate-Samen | 12 € | 3 Tage | 1–2 Mate-Blätter | einmalig | Herbst, Winter, Frühling |

**Was die Sorten realistisch unterscheidet:**
- **Arabica** ist mild, aromatisch und anspruchsvoll. Sie ist mehr wert, wächst langsamer und verträgt keinen Herbst.
- **Robusta** ist robuster und kräftiger, mit etwa doppelt so viel Koffein. Sie bringt weniger Geld, wächst schneller und überlebt bis zum Winter. Robusta-Espresso gibt deshalb mehr Energie.
- **Grüntee, Oolong und Schwarztee** stammen alle vom selben Strauch, *Camellia sinensis*. Den Unterschied macht allein die Verarbeitung, vor allem der Grad der Oxidation.
- **Guarana-Samen** enthalten bis zu viermal so viel Koffein wie Kaffeebohnen. Die Früchte sehen aus wie Augen.
- **Mate** enthält Koffein und Theobromin.

**Saisonwechsel:** Beginnt eine neue Jahreszeit, in der eine Pflanze nicht wächst, stirbt sie ab und wird braun. Man muss sie dann weghacken. Arabica überlebt deshalb den Herbst nicht, Robusta hält bis zum Winter durch. Mate gibt es im Sommer nicht, wer im Sommer Energydrinks herstellen will, legt also vorher einen Vorrat an.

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

Eine eingestellte **QA-Testerin** erhöht den Boden-Bonus bei jeder Ernte zusätzlich um 1,5 Stufen.

**Beim Verarbeiten** bleibt die Qualität erhalten. Bei mehreren Zutaten zählt die niedrigste. Zuerst wird der Stapel verwendet, den man in der Hand hält, danach die Stapel mit der niedrigsten Qualität. Rohrzucker hat keine Qualität und senkt sie nicht.

---

## Verarbeitung in der Werkstatt

Die Werkstatt im Bürogebäude A hat fünf umgebaute Maschinen. So bedient man sie: die Zutat in die Hand nehmen und E drücken. Jeder Durchgang verarbeitet **bis zu 5 Portionen auf einmal**, so viele, wie Zutaten und Wasser vorhanden sind. Wasser kommt aus der Gießkanne, Rohrzucker vom Händler.

### Kaffee: drei Stationen wie in echt

| Station | Maschine | Rezept | Dauer | Ergebnis |
|---|---|---|---|---|
| 1. Aufbereitung | **Nassaufbereitung „Sanitizer“** | 2 Kaffeekirschen + 1 Wasser: entpulpen, fermentieren, waschen, trocknen | 6 Std. | Rohkaffee (grüne Bohnen) |
| 2. Rösten | **Trommelröster „Build-Server“** | 1 Rohkaffee: Arabica bei rund 210 °C, Robusta bei rund 220 °C | 3 Std. | Röstkaffee „Legacy“ |
| 3. Extraktion | **Siebträger „Hotfix“** | 1 Röstkaffee + 1 Wasser: mahlen, tampen, bei 9 bar extrahieren | 1 Std. | Hotfix-Espresso |

Das gilt für Arabica und Robusta gleichermaßen. Die Sorte bleibt in jedem Schritt erhalten.

### Tee: eine Pflanze, drei Teesorten

Hält man Teeblätter an die **Teemanufaktur „Cache“**, fragt sie, welcher Tee entstehen soll:

| Teesorte | Verarbeitung | Dauer | Preis |
|---|---|---|---|
| **Grüntee „Green Build“** | dämpfen, rollen, trocknen (nicht oxidiert) | 4 Std. | 38 € |
| **Oolong „Half-Merged“** | welken, rollen, halb oxidieren, trocknen | 8 Std. | 50 € |
| **Schwarztee „Stacktrace Black“** | welken, rollen, voll oxidieren, trocknen | 12 Std. | 58 € |

Jede Sorte braucht 3 Teeblätter pro Portion. Je länger die Oxidation, desto wertvoller der Tee.

### Energydrink

**Abfüllanlage „Pipeline“:** 1 Guarana + 1 Mate + 1 Rohrzucker + 1 Wasser. Koffein aus Guarana und Mate extrahieren, Rohrzuckersirup mischen, Zitronensäure zugeben, karbonisieren, abfüllen. Das dauert 6 Std. und ergibt **Null-Pointer-Energy**.

### Was die Maschinen anzeigen
- **Arbeitet:** Fortschrittsbalken, dazu je nach Maschine Wasserbewegung, eine glühende Heizung mit Rauch, ein laufender Espresso, drehende Lüfter oder steigende grüne Flüssigkeit.
- **Fertig:** Die grüne LED blinkt, das Produkt schwebt über der Maschine.
- **Leer und ohne passende Zutat in der Hand:** Die Maschine zeigt ihre Rezepte mit allen Verarbeitungsschritten. Das Notiz-Board an der Wand listet die ganze Produktionskette auf.
- **Etwas fehlt:** Meldungen wie „Dir fehlt: 1× Rohrzucker. Rohrzucker gibt es beim Händler.“ oder „Nicht genug Wasser in der Gießkanne“.

Maschinen laufen auch über Nacht weiter: Beim Schlafen wird die Zeit bis 6:00 Uhr vorgespult.

### Getränke trinken
Hält man ein Getränk und zielt auf nichts Passendes, trinkt man es:

| Getränk | Energie |
|---|---|
| Grüntee | +15 |
| Oolong | +20 |
| Schwarztee | +25 |
| Hotfix-Espresso (Arabica) | +30 |
| Hotfix-Espresso (Robusta) | +45 (mehr Koffein) |
| Null-Pointer-Energy | +50 |

Das ist die einzige Energiequelle außer Schlaf. Man muss also abwägen: verkaufen oder selbst trinken.

---

## Verkauf

- **Getränke nimmt die Verkaufskiste nicht an.** Wer es versucht, bekommt den Hinweis: „Getränke verkaufst du frisch zubereitet im Café 404 in der Geisterstadt (8–20 Uhr). Dort bringen sie deutlich mehr.“ Die Preise in der Tabelle unten sind bei Getränken der **Warenwert**, mit dem das Café rechnet.
- **Verkaufskiste:** Das Produkt halten und E auf die Kiste drücken. Der ganze Stapel wird eingelegt und mit Preis angezeigt.
- Mit leeren Händen (oder einem Werkzeug) zeigt die Kiste ihren Inhalt und den erwarteten Erlös. Mit „Letztes zurücknehmen“ holt man den zuletzt eingelegten Stapel wieder heraus.
- Ist etwas in der Kiste, sieht man ein rotes und ein grünes Item herausschauen.
- Die **Auszahlung erfolgt über Nacht** und steht in der Tageszusammenfassung.

### Verkaufspreise (Beta-Qualität)

| Produkt | Preis |
|---|---|
| Mate-Blätter | 8 € |
| Robusta-Kirschen | 9 € |
| Frische Teeblätter | 10 € |
| Guarana-Beeren | 10 € |
| Arabica-Kirschen | 14 € |
| Rohkaffee Robusta | 20 € |
| Rohkaffee Arabica | 32 € |
| Röstkaffee Robusta | 34 € |
| Grüntee | 38 € |
| Oolong | 50 € |
| Röstkaffee Arabica | 52 € |
| Null-Pointer-Energy | 55 € |
| Schwarztee | 58 € |
| Hotfix-Espresso (Robusta) | 62 € |
| Hotfix-Espresso (Arabica) | 90 € |

Samen, Rohrzucker, Werkzeuge und die Zugangskarte kann man nicht verkaufen.

---

## Der Händler und der Shop

**Grau** steht am Waldrand der Geisterstadt. Beim ersten Treffen stellt er sich mit drei Dialogseiten vor. Danach begrüßt er dich je nach Uhrzeit anders und bietet drei Optionen an:

### Kaufen

| Angebot | Preis | Wirkung |
|---|---|---|
| Samen und Setzlinge (1× oder 5×) | siehe Pflanzentabelle | Nur Saatgut der aktuellen Jahreszeit ist kaufbar |
| **Rohrzucker** (1× oder 5×) | 4 € | Zutat für Energydrinks |
| **Hacke 2.0 „Typisiert“** | 300 € | 1 Energie pro Beet, Boden-Bonus +1 |
| **Hacke Pro Max** | 1.000 € | Hackt 3 Beete in einer Reihe, Boden-Bonus +2 |
| **Gießkanne 2.0** | 350 € | Fasst 25 statt 12 Wasser |
| **Gießkanne Enterprise Edition** | 1.100 € | Fasst 40 Wasser, gießt 3 Beete in einer Reihe |
| **Altmetall** (1× oder 5×) | 30 € | Für Sprinkler und Ernte-Bots, wenn die Spitzhacke nicht genug findet |

Zu teure Angebote sind ausgegraut. Mehr Ackerfläche gibt es nicht zu kaufen, die musst du dir selbst roden.

### Reden
Grau gibt Story-Hinweise, die zum Fortschritt passen, und danach immer einen von sechs Spieltipps:
1. Verarbeitete Ware bringt ein Vielfaches.
2. Mate wächst nicht im Sommer, also Vorrat anlegen.
3. Arabica stirbt im Herbst, Robusta hält bis zum Winter.
4. Eine bessere Hacke bedeutet bessere Qualität.
5. Schwarztee braucht am längsten, bringt aber am meisten.
6. Robusta-Espresso ist billiger, hat aber mehr Koffein.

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

**Abwägen:** Ein Team aus drei Leuten kostet 75–95 € pro Tag. Das lohnt sich erst, wenn genug Beete gerodet sind und die Verarbeitung läuft.

---

## Inventar und Hotbar

- **24 Plätze.** Die erste Reihe (Plätze 1–10) ist die Hotbar.
- Gleiche Items mit gleicher Qualität stapeln sich bis 99. Werkzeuge und die Zugangskarte stapeln sich nicht.
- Im **Inventar** (I) klickt oder tippt man zwei Felder nacheinander an, um sie zu tauschen.
- Unten im Inventar steht eine Detailansicht mit Name, Qualität, Beschreibung und Stückwert, dazu die aktuellen Werkzeugstufen und die Zahl deiner Beete.
- **Startausrüstung:** Hacke, Gießkanne (voll), Axt, Spitzhacke, Angelrute, 6 Guarana-Samen, 6 Mate-Samen, 3 Rohrzucker und 120 €.

---

## Tagesende, Schlafen und Speichern

### Ins Bett gehen
E auf das Bett, dann „Schlafen“ bestätigen. Danach passiert in dieser Reihenfolge:
1. Die Maschinen laufen bis 6:00 Uhr weiter.
2. Die Verkaufskiste wird ausgezahlt, mit Vertriebs-Bonus, falls jemand aus dem Vertrieb im Team ist.
3. Gegossene Pflanzen wachsen um einen Tag.
4. Der neue Tag beginnt. Bei einem Saisonwechsel sterben unpassende Pflanzen ab.
5. Das Wetter wird ausgewürfelt. Regen gießt alle Beete.
6. Die Farm-Automatik läuft: Krähen (falls keine Vogelscheuche schützt), Sprinkler gießen, Ernte-Bots ernten, auf der Farm wachsen neue Hindernisse nach, und im Steinbruch geht neues Geröll ab. Ein Levelaufstieg vom Vortag wird gemeldet.
7. Die Mitarbeiter bekommen ihren Lohn und erledigen ihre Morgenarbeit: ernten, gießen.
8. Vielleicht steht ein neuer Bewerber am Weg.
9. Die Energie wird aufgefüllt: 100 % bei Schlafen vor Mitternacht, 75 % danach.
10. Du wachst in der Hütte auf.
11. Das **Spiel wird automatisch gespeichert**.

### Tageszusammenfassung
Sie zeigt:
- die verkauften Waren mit Einzelpreisen, Vertriebs-Bonus und Summe
- den neuen Tag mit Wetter und Geld
- wie viele Pflanzen gewachsen sind
- besondere Ereignisse: Saisonwechsel, Regen, Löhne, Ernte und Gießen durch das Team, neue Bewerber, Mystery-Andeutungen
- ob das Speichern geklappt hat

### Zusammenbruch um 2:00 Uhr
Wer bis 2:00 Uhr wach bleibt, bricht zusammen („Watchdog-Neustart“, „Kernel-Panic“). Jemand bringt dich nach Hause. Du startest am nächsten Tag mit nur 50 % Energie, und es **fehlen 10 % deines Geldes**, höchstens 150 €. Wer dich getragen hat und wohin das Geld verschwunden ist, bleibt offen.

### Pausemenü (Esc)
- Steuerungsübersicht und Kurzerklärung
- Knöpfe: Weiterspielen, Tagebuch, Sound an/aus, Hauptmenü
- Fortschritt seit dem letzten Schlafen geht beim Verlassen verloren.

---

## Der Mystery-Strang: alle Hinweise

Es gibt **5 Hinweise**. Alle landen im **Tagebuch** (J). Dort stehen außerdem eine „Notiz an mich selbst“ mit dem nächsten Schritt, das Team und ein Spickzettel zu Pflanzen und Produktionsketten. Wo noch ein Hinweis zu finden ist, glitzert ein kleines grünes Funkeln über dem Objekt.

### Hinweis 1 – Das Memo im Werkstatt-Büro
**Wo:** Schreibtisch in der Werkstatt (Geisterstadt). **Voraussetzung:** keine.

> „INTERN – Projekt OBELISK, Phase 2: Die Freisetzung von Fachkräften verläuft planmäßig. Grundstücke im Sektor Nebelwald werden über Strohleute an Freigesetzte veräußert. Keine Fragen. – Der Vorstand.“ Statt einer Unterschrift: ein Auge aus geschweiften Klammern.

### Hinweis 2 – Das Klammer-Auge
**Wo:** Server-Schrank in der Werkstatt. **Voraussetzung:** keine.

> In den Server-Schrank ist ein Symbol geritzt: { ◉ }. Darunter: „Wir committen niemals auf main.“ Die LEDs blinken noch. Wer bezahlt hier eigentlich den Strom?

### Zwischenschritt – die Zugangskarte
Das Archiv ist verschlossen. Grau gibt dir beim „Reden“ die **Rostige Zugangskarte**, wenn zwei Bedingungen erfüllt sind:
1. Du hast Hinweis 1 gefunden.
2. Du hast insgesamt mindestens **300 €** verdient. Grau sagt dir dabei, wie viel du schon verdient hast.

Mit der Karte an der Archivtür meldet der Kartenleser „200 OK“, und die Tür ist dauerhaft offen.

### Hinweis 3 – Akte #0451
**Wo:** mittlerer Aktenschrank im Archiv (rote Markierung). **Voraussetzung:** Zugang zum Archiv.

> Eine Personalakte mit DEINEM Namen. Status: DEPRECATED. Vermerk: „Abfindung so bemessen, dass sie exakt für Grundstück 7 reicht. Subjekt wird Ertrag liefern.“ Die Aktennummer ist rot eingekreist: 0451.

Im Archiv steht auch ein **Terminal**. Es zeigt einen Login als „obelisk“ um 02:00 Uhr, einen Cronjob `ernte_ueberwachen.sh` und die Statusmeldungen „subjekt_0451_status … AKTIV“ und „Phase 3: wartet auf Freigabe“.

### Hinweis 4 – Nachricht im Nebel
**Wo:** Geisterstadt, Waldrand östlich vom Archiv. **Voraussetzung:** Hinweis 1 gefunden, ab Spieltag 3, nach 21:00 Uhr.

Nachts steht dort eine große, schwarze Gestalt mit roten Augen. Kommt man ihr näher als 6 Felder, löst sie sich mit einem unheimlichen Geräusch im Nebel auf. Zurück bleibt ein leuchtender Zettel:

> „Hör auf zu graben, #0451. Unter dem Archiv schläft Phase 3. – O.“

### Hinweis 5 – Phase 3 (Cliffhanger)
**Wo:** Keller unter dem Archiv. **Voraussetzung:** Den Code der Stahltür im Archiv kennen. Er steht in Hinweis 3.

1. Die Stahltür hat ein Tastenfeld mit vier Ziffern. Abgegriffen sind die Tasten 0, 1, 4 und 5.
2. Der richtige Code ist **0451**. Ein falscher Code zeigt „FEHLER“.
3. Danach öffnet sich die Tür, und eine Treppe führt in den Keller.
4. Auf dem Monitor erscheint das Klammer-Auge und die Botschaft an #0451 (siehe [Die Story](#die-story)).
5. Der Bildschirm blitzt grün auf, dann folgt der Abspann **„Fortsetzung folgt …“** mit dem Hinweis, dass alle 5 Hinweise gefunden sind.
6. Der Monitor zeigt danach nur noch Rauschen, „aber die Lüfter laufen. Irgendwo rechnet etwas.“

### Was Grau zum Mystery sagt
Graus Gesprächsthemen ändern sich mit dem Fortschritt:

| Fortschritt | Was Grau sagt |
|---|---|
| Noch kein Hinweis | Das große Gebäude im Norden der Siedlung hat „viel Papier. Lies nicht alles, was du findest.“ |
| Hinweis 1, noch keine Karte | Verkaufe für 300 €, dann reden wir weiter. |
| Karte, noch nicht im Archiv | „Sie haben die Schlösser nie geändert.“ |
| Archiv gesehen | Nachts gehen Gestalten durch den Wald, östlich vom Archiv, nach 21 Uhr. |
| Hinweis 4 gefunden | „0451… Diese Zahl. Ich habe sie schon einmal gehört. Nein. Vergiss es.“ |
| Alles gefunden | „Pflanz weiter. Tu so, als wäre nichts. Sie beobachten. Ich… auch.“ |

### Offene Fragen für die Fortsetzung
- Wer ist „O.“?
- Welche Rolle spielt Grau wirklich?
- Was passiert in Phase 3 beim nächsten Vollmond?
- Wer zahlt Strom und Gas für die leeren Gebäude?
- Wer trägt dich nachts um 2:00 Uhr nach Hause, und warum fehlt danach Geld?
- Warum tauchen ausgerechnet auf deiner Farm immer mehr „freigesetzte“ IT-Leute auf?

---

## Wirtschaft: Zahlen im Überblick

Die Wirtschaft ist bewusst knapp kalkuliert. Sie zwingt zum Planen:
- **Start:** 120 €, 12 Samen für genau 12 Beete und 3 Rohrzucker für die ersten drei Energydrinks. Die Gießkanne reicht mit 12 Wasser genau für einmal Gießen. Wasser wird außerdem zum Waschen der Kaffeekirschen, für Espresso und für Energydrinks gebraucht.
- **Wertschöpfung durch Verarbeitung:**
  - 2 Arabica-Kirschen bringen roh 28 €, als Espresso 90 € Warenwert und als Cappuccino im Café 136 € plus Trinkgeld.
  - 3 Teeblätter bringen roh 30 €, als Schwarztee 58 €.
  - Guarana, Mate und Zucker kosten zusammen 22 € Warenwert, als Energydrink bringen sie 55 €.
- **Engpässe:** Jede Maschine schafft höchstens 5 Portionen pro Durchgang. Die Kaffeekette braucht drei Maschinen hintereinander. Energie gibt es nur durch Schlaf oder Trinken der eigenen Produkte.
- **Laufende Kosten:** Mitarbeiter kosten 20–35 € pro Tag.
- **Jahreszeiten-Planung:** Arabica früh im Frühling pflanzen, Mate vor dem Sommer bevorraten, Robusta als Herbst-Kaffee, Tee läuft das ganze Jahr.
- **Langfristige Ziele:** Upgrades bis 1.100 €, die ganze Farm roden und mit Sprinklern und Ernte-Bots automatisieren. Altmetall ist dabei der knappe Rohstoff.

---

## Technik

- **Eine Datei:** `index.html`, ohne Abhängigkeiten, läuft offline. Diese README beschreibt den Stand der Datei.
- **Aufbau des JavaScript:**
  - Konstanten und Spieldaten (`ITEMS`, `CROPS`, `MACHINES`, `ROLES`, `TOOLS`, `CLUES`, `DEBRIS`, `CRAFT`, `LEVELS`, `FISH`, `ING`, `CREATIONS`, `GUESTS`)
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
- **Sound:** generierte Effekte für Hacken, Holzhacken, Steinschlagen, umfallende Bäume, Auswerfen, Zupfen und Anbiss beim Angeln, Levelaufstieg, Gießen, Säen, Ernten, Münzen, Türen, Maschinen, Dialog-Tippen, Trinken, Schlafen, Hinweise und Gruselmomente. Der Ton startet erst nach der ersten Eingabe, wie es Browser verlangen, und lässt sich im Pausemenü abschalten.
- **Sprache:** Alle Texte sind auf Deutsch.
