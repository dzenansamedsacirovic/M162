
# Was ich heute gelernt habe:

## Zusammenfassung

Heute habe ich im Modul 162 gelernt, wie Computer Zahlen und Texte speichern. Ich kenne die Zahlensysteme Binär, Dezimal und Hexadezimal und kann einfache Zahlen umrechnen.

Ausserdem habe ich die Datentypen INT, LONG, FLOAT, DOUBLE, BOOLEAN, CHAR und STRING kennengelernt. Ich weiss, wofür sie verwendet werden und weshalb sie unterschiedlich viel Speicher benötigen.

Zusätzlich habe ich gelernt, wie Zeichen mit ASCII und Unicode dargestellt werden und worin sich UTF-8 und UTF-16 unterscheiden.

## Bits und Bytes

Ein Computer speichert Daten als Nullen und Einsen.

- **Bit:** Kleinste Informationseinheit, entweder 0 oder 1.
- **Byte:** Besteht aus 8 Bits.
- **8 Bit:** Können 256 verschiedene Kombinationen darstellen.

**Beispiel:** `01000001` kann als Zahl 65 oder als Buchstabe A interpretiert werden.

## Wie interpretiert ein Computer Daten?

Ein Computer speichert Bilder, Texte und Zahlen als Bits. Das Programm bestimmt, wie diese Daten interpretiert werden.

### Auftrag: JPG-Datei in TXT umbenennen

**Frage: Was passiert, wenn eine JPG-Datei in TXT umbenannt und geöffnet wird?**

Normalerweise öffnet sich ein Texteditor und zeigt unlesbare Zeichen an.

**Warum?** Die Bilddaten sind noch vorhanden, werden aber als Text interpretiert. Die Dateiendung beeinflusst, welches Programm geöffnet wird.

## Zahlensysteme

| Zahlensystem | Basis | Zeichen | Verwendung |
|---|---|---|---|
| Dezimal (DEZ) | 10 | 0–9 | Alltag |
| Binär (BIN) | 2 | 0 und 1 | Computer |
| Hexadezimal (HEX) | 16 | 0–9 und A–F | MAC- und IPv6-Adressen |

### Binärsystem

Im Binärsystem hat jede Stelle von rechts nach links den doppelten Wert.

| Stelle | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|---|---|

**Beispiel:** `1011` = 8 + 2 + 1 = 11.

### Hexadezimalsystem

HEX verwendet 16 Zeichen. Die Buchstaben A bis F stehen für die Zahlen 10 bis 15.

| HEX | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| Dezimal | 10 | 11 | 12 | 13 | 14 | 15 |

**Merke:** 4 Bits entsprechen einer HEX-Ziffer.

**Beispiel:** `1011 0111` = B7.

## Aufträge: Zahlenumwandlung (Unsigned)

### Frage 1: Wandle die Dezimalzahl 27 in ihr binäres Unsigned-Äquivalent um.

**Lösungsweg:** Wir zerlegen 27 in die passenden Binär-Stellenwerte.

27 = 16 + 8 + 2 + 1

An diesen Stellen steht eine 1, an allen anderen eine 0.

**Lösung:** `00011011`

### Frage 2: Welchem Dezimalwert entspricht Unsigned 1001'0011B?

**Lösungsweg:** Wir addieren die Stellenwerte, bei denen eine 1 steht.

128 + 16 + 2 + 1 = 147

**Lösung:** 147

### Frage 3: Welchem hexadezimalen Wert entspricht Unsigned 1011'0111B?

**Lösungsweg:** Wir teilen die Zahl in Vierergruppen auf.

- `1011` = 11 = B
- `0111` = 7

**Lösung:** B7

### Frage 4: Das letzte Oktett einer IP-Adresse lautet in HEX 3D. Welchem Binärwert entspricht dies?

**Lösungsweg:** Jede HEX-Ziffer wird in 4 Bits umgewandelt.

- 3 = `0011`
- D = 13 = `1101`

**Lösung:** `00111101`

## Signed und Unsigned

**Unsigned:** Speichert nur positive ganze Zahlen und die Null.

**Signed:** Speichert auch negative ganze Zahlen.

| 8-Bit-Datentyp | Wertebereich |
|---|---|
| Unsigned | 0 bis 255 |
| Signed | -128 bis +127 |

Bei Signed wird normalerweise das Zweierkomplement verwendet. Das erste Bit besitzt dabei eine negative Wertigkeit.

### Frage 1: Wandle die Dezimalzahl 27 in ihr binäres 8-Bit-Signed-Äquivalent um.

27 = 16 + 8 + 2 + 1

Da 27 positiv ist, beginnt die Darstellung mit 0.

**Lösung:** `00011011`

### Frage 2: Welchem Dezimalwert entspricht Signed 1001'0011B?

**Lösungsweg:** Bei 8-Bit-Signed hat das erste Bit den Wert -128.

-128 + 16 + 2 + 1 = -109

**Lösung:** -109

## Datentypen

Ein Datentyp bestimmt, welche Art von Daten gespeichert werden kann.

### INTEGER (INT)

Speichert **ganze Zahlen ohne Nachkommastellen**.

**Beispiele:** -5, 0, 18, 100.

**Verwendung:** Alter, Anzahl Personen oder Stockwerke.

In Java benötigt INT 4 Byte (32 Bit).

### LONG INTEGER (LONG)

Speichert ebenfalls ganze Zahlen, kann aber **grössere Zahlen als INT** darstellen.

**Beispiel:** 5'000'000'000.

In Java benötigt LONG 8 Byte (64 Bit).

**Unterschied:** INT braucht weniger Speicher, LONG hat einen grösseren Wertebereich.

### FLOAT

Speichert **Zahlen mit Nachkommastellen**.

**Beispiele:** 1.5, 3.14, -2.75.

**Verwendung:** Gewicht, Temperatur und Messwerte.

FLOAT benötigt normalerweise 4 Byte (32 Bit). Manche Zahlen werden nur ungefähr gespeichert.

### DOUBLE

Funktioniert ähnlich wie FLOAT, besitzt aber eine **höhere Genauigkeit**.

DOUBLE benötigt normalerweise 8 Byte (64 Bit).

**Unterschied:** DOUBLE kann mehr signifikante Ziffern speichern als FLOAT.

### BOOLEAN

Speichert nur zwei mögliche Werte:

- `true` = wahr
- `false` = falsch

**Beispiel:** Ist ein Benutzer angemeldet?

### CHAR

Speichert ein einzelnes Zeichen.

**Beispiele:** `'A'`, `'7'`, `'?'`.

### STRING

Speichert mehrere Zeichen als Text.

**Beispiele:** `"Hallo"`, `"Zürich"`.

### Vergleich der Datentypen

| Datentyp | Speichert | Beispiel |
|---|---|---|
| INT | Ganze Zahlen | 25 |
| LONG | Grosse ganze Zahlen | 5'000'000'000 |
| FLOAT | Kommazahlen | 3.14 |
| DOUBLE | Genauere Kommazahlen | 3.1415926535 |
| BOOLEAN | Wahr/Falsch | true |
| CHAR | Ein Zeichen | A |
| STRING | Text | Hallo |

*Die genannten Speichergrössen für INT und LONG beziehen sich auf Java.*

### Auftrag: Welcher Datentyp eignet sich?

| Aufgabe | Datentyp | Warum? |
|---|---|---|
| Ameisen zählen | Unsigned INTEGER | Keine negativen Anzahlen |
| Etagen zählen | Signed INTEGER | Untergeschosse können negativ sein |
| Geburtstagstorten teilen | FLOAT | Bruchteile möglich |
| Text schreiben | STRING | Mehrere Zeichen |
| Go oder NoGo | BOOLEAN | Zwei Zustände |

## Aufträge: Datentypen und Wertebereiche

### Frage 1: Welchen Wertebereich umfasst ein 16-Bit-Unsigned-Integer?

**Lösungsweg:** Unsigned beginnt bei 0.

2^16 = 65'536 mögliche Werte.

**Lösung:** 0 bis 65'535.

### Frage 2: Welchen Wertebereich umfasst ein 16-Bit-Signed-Integer?

**Lösungsweg:** Signed erlaubt auch negative Zahlen.

2^15 = 32'768

**Lösung:** -32'768 bis +32'767.

### Frage 3: Wie viele Zeichen sind bei einem 8-Bit-Character möglich?

**Lösungsweg:** Jedes Bit verdoppelt die Anzahl Kombinationen.

2^8 = 256

**Lösung:** 256 verschiedene Codes.

### Frage 4: Wie viele Bits benötigt man mindestens für die Zahlen 0 bis 999'999?

**Lösungsweg:** Wir benötigen 1'000'000 verschiedene Werte.

- 2^19 = 524'288 → zu wenig
- 2^20 = 1'048'576 → ausreichend

**Lösung:** 20 Bit.

### Frage 5: Wie viele Bits benötigt man mindestens für die Zahlen -999 bis +999?

**Lösungsweg:** Da negative Zahlen vorkommen, verwenden wir Signed.

- 10 Bit: -512 bis +511 → zu wenig
- 11 Bit: -1024 bis +1023 → ausreichend

**Lösung:** 11 Bit.

### Frage 6: Eine Variable speichert Werte von 0 bis 999 mit 16 Bit. Wie gross ist die Redundanz?

**Lösungsweg:** Für 0 bis 999 reichen 10 Bit, denn 2^10 = 1024.

16 - 10 = 6

**Lösung:** 6 Bit Redundanz, also 37,5 % der gespeicherten Bits.

### Frage 7: Normalisiere die Binärzahl 101101B.

**Lösungsweg:** Bei der Normalisierung verschieben wir das Komma so, dass davor genau eine 1 steht.

`101101,0` → `1,01101`

Das Komma wurde fünf Stellen verschoben. Deshalb multiplizieren wir mit 2^5.

**Lösung:** `1,01101 × 2^5`

### Frage 8: Ein 32-Bit-FLOAT enthält 300'000'000 und wird um 1 erhöht. Welcher Wert wird gespeichert?

**Lösungsweg:** FLOAT kann grosse Zahlen nicht mehr in Einerschritten darstellen. Bei dieser Zahl beträgt der Abstand zwischen darstellbaren Werten 32.

Eine Erhöhung um 1 ist zu klein und wird weggerundet.

**Lösung:** 300'000'000 bleibt gespeichert.

### Frage 9: Wie viel Speicher benötigen 100'000 Boolean-Werte theoretisch und bei einer Speicherung mit 1 Byte pro Boolean?

**Lösungsweg:**

Theoretisch benötigt jeder Boolean 1 Bit:

100'000 / 8 = 12'500 Byte

Bei 1 Byte pro Boolean:

100'000 × 1 = 100'000 Byte

**Lösung:** Theoretisch 12'500 Byte, tatsächlich 100'000 Byte.

### Frage 10: Eine Datenbank speichert bei 5 Millionen Datensätzen den Wochentag als 4-Byte-Integer. Ist das sinnvoll?

**Lösungsweg:**

Mit 4 Byte:

5'000'000 × 4 = 20 MB

Da nur die Werte 1 bis 7 vorkommen, reicht ein Datentyp mit 1 Byte.

5'000'000 × 1 = 5 MB

**Lösung:** Ein kleinerer Datentyp spart 15 MB. Ein 4-Byte-Integer ist hier unnötig gross.

## ASCII und Unicode

### ASCII

ASCII ist eine Zeichencodierung, die Buchstaben und Sonderzeichen bestimmten Zahlen zuordnet.

ASCII verwendet ursprünglich 7 Bit und ermöglicht 128 Codes.

**Beispiel:** Der Buchstabe A hat den Dezimalwert 65.

**Problem:** Umlaute wie ä, ö und ü fehlen im ursprünglichen ASCII.

### ISO-8859

ISO-8859 bezeichnet verschiedene 8-Bit-Zeichencodierungen für unterschiedliche Sprachen.

**Beispiel:** ISO-8859-1 enthält Zeichen für westeuropäische Sprachen.

Das Problem ist, dass nicht alle Sprachen mit derselben Tabelle dargestellt werden können.

### Unicode

Unicode ordnet Zeichen aus vielen Sprachen eindeutige Codepunkte zu.

**Beispiele:**

| Zeichen | Unicode |
|---|---|
| A | U+0041 |
| ä | U+00E4 |
| € | U+20AC |
| ® | U+00AE |

Unicode bestimmt den Codepunkt. UTF-8 und UTF-16 bestimmen, wie dieser als Bytes gespeichert wird.

## UTF-8 und UTF-16

### UTF-8

UTF-8 speichert Unicode-Zeichen mit 1 bis 4 Byte.

**Beispiele:**
- A = 1 Byte
- ä = 2 Byte
- € = 3 Byte

UTF-8 wird häufig für Webseiten und Textdateien verwendet.

### UTF-16

UTF-16 benötigt 2 oder 4 Byte pro Unicode-Zeichen.

**Beispiele:**
- A = 2 Byte
- € = 2 Byte
- Bestimmte Emojis = 4 Byte

### Vergleich

| Eigenschaft | UTF-8 | UTF-16 |
|---|---|---|
| Speicher | 1–4 Byte | 2 oder 4 Byte |
| ASCII-kompatibel | Ja | Nein |
| Byteorder wichtig | Nein | Ja |

## Byteorder

Die Byteorder bestimmt, in welcher Reihenfolge die Bytes gespeichert werden.

**Beispiel:** Das Eurozeichen hat den Code U+20AC.

- **Big Endian:** `20 AC` – höherwertiges Byte zuerst.
- **Little Endian:** `AC 20` – niederwertiges Byte zuerst.

### Byte Order Mark (BOM)

Die BOM kann am Anfang einer Datei angeben, welche Byteorder verwendet wird.

| UTF-16-Variante | BOM |
|---|---|
| Big Endian | FE FF |
| Little Endian | FF FE |

### Auftrag: Vergleiche die Speicherung von €URO.

| Codierung | HEX-Darstellung |
|---|---|
| Windows-1252 | 80 55 52 4F |
| UTF-8 | E2 82 AC 55 52 4F |
| UTF-16 BE mit BOM | FE FF 20 AC 00 55 00 52 00 4F |
| UTF-16 LE mit BOM | FF FE AC 20 55 00 52 00 4F 00 |

**Erkenntnis:** Der Text bleibt gleich, aber die gespeicherten Bytes unterscheiden sich.

## Aufträge zu Unicode

### Frage 1: Wo werden UTF-8 und UTF-16 eingesetzt?

**Antwort:** UTF-8 wird häufig bei Webseiten und Textdateien verwendet. UTF-16 kommt unter anderem in bestimmten Programmiersprachen und Windows-Schnittstellen vor.

### Frage 2: Was bedeutet die Byteorder bei UTF-16?

**Antwort:** Sie bestimmt die Reihenfolge der Bytes.

Big Endian speichert das höherwertige Byte zuerst, Little Endian das niederwertige.

### Frage 3: Was bedeutet Abwärtskompatibilität bei UTF-8? Gibt es diese auch bei UTF-16?

**Antwort:** Die ersten 128 Zeichen sind bei UTF-8 genauso codiert wie bei ASCII. Deshalb ist UTF-8 zu ASCII abwärtskompatibel.

UTF-16 besitzt diese direkte Byte-Kompatibilität nicht.

### Frage 4: Wie unterscheidet sich der Speicherbedarf bei ISO-8859, UTF-8 und UTF-16 für deutsche und englische Texte?

| Codierung | Speicherbedarf |
|---|---|
| ISO-8859 | 1 Byte pro Zeichen |
| UTF-8 | Meist 1 Byte, Umlaute 2 Byte |
| UTF-16 | Meist 2 Byte pro Zeichen |

**Antwort:** UTF-8 ist bei normalen deutschen und englischen Texten meistens platzsparender als UTF-16.

### Frage 5: Wann benötigt ein UTF-16-Zeichen 4 Byte?

**Antwort:** Wenn das Zeichen ausserhalb der Basic Multilingual Plane liegt. Es wird dann mit zwei 16-Bit-Codeeinheiten gespeichert.

**Beispiel:** Bestimmte Emojis.

### Frage 6: Wie kann man in Word ein Zeichen eingeben, dessen Unicode-Code man kennt?

**Lösungsweg:**

1. Unicode-Code eingeben, beispielsweise `20AC`.
2. `Alt + X` drücken.
3. Word wandelt den Code in € um.

### Frage 7: Welches Problem kann beim Einfügen des Violinschlüssels in Word auftreten?

**Antwort:** Der Violinschlüssel hat den Unicode-Code U+1D11E und benötigt in UTF-16 vier Byte.

Wenn die verwendete Schriftart das Zeichen nicht unterstützt, erscheint möglicherweise ein leeres Kästchen.

### Frage 8: Wie lautet der UTF-8-Bitcode für das Zeichen ®?

**Lösungsweg:**

Der Unicode-Code ist U+00AE.

In Binär: `10101110`

Für UTF-8 werden 11 Nutzbits benötigt:

`00010 101110`

Diese werden in das Zweibyte-Format `110xxxxx 10xxxxxx` eingesetzt.

**Lösung:**

- HEX: `C2 AE`
- Binär: `11000010 10101110`

## Hilfsmittel

- **Windows-Taschenrechner:** Zahlen im Programmierer-Modus zwischen BIN, DEZ und HEX umrechnen.
- **HexEd.it:** Dateien auf Byteebene untersuchen.
- **Notepad++:** Texte in verschiedenen Zeichencodierungen speichern und vergleichen.
