# LaserBLE Plus – Community-Erweiterung für Mini-Lasergravierer

Inoffizielle Erweiterung der PC-Software „LaserBLE“ (`diao.jar`). Sie wird mit günstigen Mini-Lasergravierern ausgeliefert, etwa Geräten der Wainlux/HANLIN-Familie mit Arbeitsbereich 80 × 75 mm. 
Dieses Gerät wurd auch unter discounter-Eigenmarken wie z.B. Landi JL4 verkauft. 

Achtung!!! Dieses Gerät kommt ohne Schutzvorrichtungen und ist somit gefährlicher als andere Geräte. Du bist selbst verantwortlich für die Schutzmassenahmen (Brille, Sichtschutzgehäuse...). 
Deshalb gibt es auch zu diesem Produkt einen Produktrückruf (https://www.admin.ch/de/newnsb/g6z3Kb-6Gxw9jdl0Tvvgh).


Zum Update:
Die Erweiterung basiert auf einem AI-basierten Dekompilierung und Verbesserung. Genutzt wurde Claude Opus 5.5. Es behebt gravierende Mängel der Originalsoftware die vom Hersteller weder gepflegt noch weiter bereitgestellt wird. 
Und da ein spezifisches Protokoll, bzw. kein GCode unterstützt wird, kann auch nicht auf gängige OpenSource-Tools ausgewichen werden.


Was wurde verbesser: die Hänger im Editor, fährt Linienbilder als Vektor ab statt die ganze Fläche zu scannen und bringt einen SVG-Import mit.

> ⚠️ **Inoffiziell.** Dieses Projekt steht in keiner Verbindung zum Hersteller der Software oder der Geräte. Benutzung auf eigene Gefahr.

---

## Funktionen

### ⚡ Schneller Editor, keine Hänger mehr
| | Original | LaserBLE Plus |
|---|---|---|
| Bild einfügen (4724 × 4724 px) | 1,8 s | 0,14 s |
| Ein Bearbeitungsschritt (Verschieben, Skalieren …) | ≈ 1,8 s | ≈ 0,002 s |
| Speicher nach 3 Schritten | 560 MB | ≈ 0 MB zusätzlich |

*Gemessen auf einem schnellen Server. Auf üblichen Laptops ist das Original noch deutlich langsamer.*

**Was die Ursache war:**
- Nach jeder Mausbewegung hat die Software einen Rückgängig-Schritt angelegt. Dabei hat sie jedes Bild neu eingelesen und Pixel für Pixel umgerechnet, mit bis zu 20 Kopien im Speicher.
- Bilder blieben in voller Auflösung, auch wenn der Laser nur einen Bruchteil davon brennen kann.

**Was jetzt anders ist:**
- Rückgängig-Kopien teilen sich die Bilddaten, es wird nichts neu berechnet.
- Bilder werden beim Import auf die Auflösung des Lasers begrenzt, z. B. 1600 × 1500 px bei 80 × 75 mm und 0,05 mm/px.
- Die Graustufen-Umrechnung läuft über Pixel-Arrays statt über einzelne `getRGB`/`setRGB`-Aufrufe.

### 〰️ Neuer Modus „Linien (Vektor)“
Für Strichzeichnungen: Die schwarzen Linien eines Bildes werden auf ihre Mittellinie reduziert (Zhang-Suen-Verfahren) und als Vektor abgefahren. Der Laser scannt nicht mehr die ganze Fläche Zeile für Zeile.

| Modus | geeignet für | Laser fährt … |
|---|---|---|
| Schwarzweiß / Graustufen / Skizze | Fotos, Flächen | die ganze Fläche (Raster) |
| Kontur *(schon im Original)* | ausgefüllte Formen | die Umrisse |
| **Linien (Vektor)** *(neu)* | Strichzeichnungen | die Linien selbst |

### 🧭 Bessere Wegplanung für Vektoren
- Jede zusammenhängende Linie wird am Stück gefahren, Leerfahrten gehen zur nächstgelegenen Form.
- Es wird **innen vor außen** geschnitten: Formen, die in einer anderen liegen, kommen zuerst dran. Ausgeschnittene Teile fallen so nicht heraus, bevor alles fertig ist.
- Die Linienverfolgung läuft über ein Bit-Raster und ist dadurch vielfach schneller.

### 📐 SVG-Import
- Über **„Bild öffnen“** oder per Drag & Drop.
- Pfade, Rechtecke, Kreise, Polygone und Text werden als Schnittlinien übernommen, genau wie beim PLT/DXF-Import.
- Die echte Größe in mm wird aus `width`, `height` und `viewBox` gelesen (mm, cm, in, pt, pc, px).
- Ist eine Grafik zu groß für den Arbeitsbereich, wird sie automatisch passend verkleinert.

---

## Installation

A) Du hast LaserBLE-Schon installiert:
1. LaserBLE schließen.
2. Im Programmordner unter `bin\` die Datei `diao.jar` in **`diao_original.jar`** umbenennen. Das ist deine Sicherung.
3. Die `diao.jar` aus dem [Release](../../releases) in den Ordner `bin\` kopieren.
4. LaserBLE wie gewohnt starten. In der Titelleiste steht dann:
   `[erweitert: SVG, Linien-Modus, schneller Editor]`
**Zurück zum Original:** die neue `diao.jar` löschen und `diao_original.jar` wieder in `diao.jar` umbenennen.


   A) Du hast LaserBLE-Schon installiert:
1. Alles runterladen


**Voraussetzungen:**
- die vorhandene LaserBLE-Installation mit ihrer mitgelieferten Java-8-Laufzeit und dem Ordner `bin\lib\`
- der USB-Treiber **CH341SER** (Chip CH340/CH341), falls Windows das Gerät nicht erkennt

---

## Benutzung

| Ziel | So geht's |
|---|---|
| Schneiden / Konturen fahren | SVG, DXF oder PLT öffnen |
| Strichzeichnung als Linien | Bild öffnen, dann **„Linien (Vektor)“** |
| Ausgefüllte Form umfahren | Bild öffnen, dann **„Kontur“** |
| Foto / Fläche gravieren | Bild öffnen, dann „Schwarzweiß“ oder „Graustufen“ |

**Tipps:**
- Im Linien-Modus regelt der Regler **Kontrast**, ab welcher Helligkeit ein Strich als Linie zählt.
- Zum Schneiden mehrere Durchgänge („Anzahl“) mit voller Leistung einstellen. Mini-Laser mit wenigen Watt schaffen nur Papier, Karton und sehr dünnes Holz.
- Den ersten Lauf mit einer neuen Datei bei geringer Leistung auf Papier testen.

---

## Warum nicht LaserGRBL oder LightBurn?

Die Geräte sprechen **kein GRBL/G-Code**, sondern ein eigenes Binärprotokoll. Der komplette Auftrag (Bild plus Punktliste) wird zuerst in den Flash-Speicher des Lasers geladen und dann vom Gerät selbst abgearbeitet. LaserGRBL und LightBurn erwarten dagegen zeilenweises Streaming mit „ok“-Antworten. Deshalb können sie sich nicht verbinden.

---

## Protokoll (aus dem Programmcode abgeleitet)

> Ermittelt durch Analyse der Original-Software zur Herstellung von Interoperabilität. Keine Gewähr.

**Schnittstelle:** serieller Port (CH340, CP2102 oder Bluetooth-SPP), **921600 Baud, 8N1**. Die Software probiert alle COM-Ports mit einer Statusabfrage durch.

**Befehl vom PC an den Laser:**
```
AB | CMD | LEN_hi LEN_lo | Nutzdaten … | SUM_hi SUM_lo
```
- `LEN` ist die Gesamtlänge des Pakets.
- `SUM` ist die 16-Bit-Summe aller vorherigen Bytes, höherwertiges Byte zuerst.

**Antwort vom Laser:** Sie beginnt mit `BA` und ist 28–29 Byte lang. Darin stehen Hardware-/Firmware-Version, Arbeitsbereich, Position, Geschwindigkeit, Tiefe, Leistung, Status, Maschinentyp, Auflösung und die Nummer des **nächsten angeforderten Datenpakets**.

| CMD | Funktion |
|---|---|
| `01` | Status abfragen |
| `02` / `03` | Drehachse an / aus |
| `04` / `06` | Rahmen-Vorschau (x, y, b, h) / beenden |
| `07` / `08` / `09` | Stopp / Pause / Weiter |
| `0A` | Firmware-Update-Modus |
| `0B` | Leistung und Tiefe setzen |
| `0D` | Initialisieren |
| `10` | Gravur starten |
| `11` | Kontur-Vorschau mit Punktliste |
| `16` / `17` | 1064-nm-Modul an / aus |
| `64` | Job-Kopf: Flash löschen und Parameter übertragen |
| `65` | Datenpaket: Paketnummer (2 Byte) + 4000 Byte Daten |
| `69` | Reset |

**Ablauf eines Auftrags:**
1. Warten, bis der Laser Status „bereit“ meldet.
2. `64` senden: Paketanzahl, Bildbreite und -höhe, Leistung, Tiefe, Startposition der Vektordaten, Anzahl der Vektorpunkte und Durchgänge.
3. Der Laser fordert die Pakete selbst an: `65` mit Paket *n*, solange er *n* meldet.
4. Sind alle Pakete übertragen, startet `10` die Gravur.

**Aufbau der Nutzdaten:**
- **Raster:** 1 Bit pro Pixel, das höchste Bit zuerst, Zeilen zu je ⌈Breite/8⌉ Byte. Ein gesetztes Bit bedeutet brennen.
- **Vektor:** eine Folge von Punkten, X und Y je 16 Bit, höherwertiges Byte zuerst, in Laser-Pixeln. Benachbarte Punkte werden mit Laser an gefahren, Sprünge sind Leerfahrten.

---

## Aus dem Quellcode bauen

Das Repository enthält **nur die Änderungen** (`patches/aenderungen.diff`) und neue Dateien, keinen Originalcode.

```bash
# 1. Original-diao.jar dekompilieren (z. B. mit Vineflower)
java -jar vineflower.jar diao.jar src/

# 2. Änderungen anwenden
cd src && patch -p1 < ../patches/aenderungen.diff && cd ..

# 3. Für Java 8 kompilieren (Bibliotheken aus bin/lib der Original-Installation)
javac --release 8 -encoding UTF-8 \
      -cp "lib/kabeja-0.4.jar:lib/jSerialComm-2.6.2.jar:lib/AbsoluteLayout.jar:lib/svgSalamander-1.1.2.4.jar" \
      -d build src/examples/*.java

# 4. Klassen in die Original-jar übernehmen (alte examples/*.class ersetzen)
#    und im Manifest Class-Path um lib/svgSalamander-1.1.2.4.jar ergänzen
```

**Geänderte und neue Dateien:**

| Datei | Änderung |
|---|---|
| `Tu_pian.java` | schnelle Graustufen, Import-Begrenzung, Skelettierung |
| `Tu_yuan.java` | Rückgängig ohne Neuberechnung, Linien-Modus, neue Wegplanung |
| `jie_xi_svg.java` | **neu:** SVG-Import |
| `mainJFrame.java` | Knopf „Linien (Vektor)“, SVG im Öffnen-Dialog |
| `FileTransferHandler.java` | SVG per Drag & Drop |

**Getestet** wurde gegen einen simulierten Laser: Pakete, Prüfsummen, Längen, Paketanforderung und Startbefehl. An echter Hardware ist noch nichts getestet. Rückmeldungen dazu sind sehr willkommen!

---

## Mitmachen

Issues und Pull Requests sind willkommen, besonders:
- Testberichte mit konkretem Gerätemodell (Arbeitsbereich und Auflösung stehen in der Statusantwort)
- Beispiele für SVGs, die nicht korrekt importiert werden

---

## Sicherheit

Laser können Augen schädigen und Brände verursachen. Arbeite nur mit einer passenden Schutzbrille, lass das Gerät nie unbeaufsichtigt, sorge für Belüftung und halte einen Feuerlöscher bereit.

## Rechtliches

- Die Original-Software und alle Marken gehören ihren jeweiligen Inhabern.
- Dieses Repository veröffentlicht nur eigene Änderungen und eigenen Code, keine Kopie der Original-Software.
- Die Analyse diente ausschließlich der Interoperabilität und Fehlerbehebung.
- Verwendete Bibliotheken: jSerialComm (Apache 2.0 / LGPL), svgSalamander (LGPL / BSD), kabeja (Apache 2.0).
