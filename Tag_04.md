## Was ich heute gelernt habe

Heute haben wir uns mit der Tabellenkalkulation in Excel beschäftigt.
Dabei haben wir verschiedene Diagrammtypen kennengelernt,
Excel-Funktionen angewendet und Daten ausgewertet.

Ausserdem haben wir gelernt, wie Diagramme manipuliert werden können
und worauf man bei der Darstellung von Daten achten muss.

---

## 1. Grundlagen von Excel

Excel ist ein Tabellenkalkulationsprogramm, mit dem Daten erfasst,
berechnet, ausgewertet und grafisch dargestellt werden können.

Eine Excel-Tabelle besteht aus:

- **Spalten:** A, B, C usw.
- **Zeilen:** 1, 2, 3 usw.
- **Zellen:** A1, B2, C3 usw.
- **Zellbereichen:** beispielsweise A1:B10
- **Formeln und Funktionen:** zur automatischen Berechnung von Daten

Formeln beginnen in Excel immer mit einem Gleichheitszeichen (=).

### Beispiel

| Name | Note |
|---|---:|
| Heinz | 5.0 |
| Susi | 4.5 |
| Peter | 5.5 |
| Durchschnitt | 5.0 |

Der Durchschnitt kann mit folgender Formel berechnet werden:

`=MITTELWERT(B2:B4)`

---

## 2. Daten visualisieren

Daten können mithilfe von Diagrammen übersichtlicher dargestellt
werden.

### Vorteile von Diagrammen

- Daten werden verständlicher dargestellt.
- Zusammenhänge können schneller erkannt werden.
- Grössenverhältnisse lassen sich besser vergleichen.
- Entwicklungen über einen Zeitraum werden sichtbar.
- Informationen können besser im Gedächtnis bleiben.

Diagramme können jedoch auch manipuliert werden und dadurch
einen falschen Eindruck vermitteln.

---

## 3. Diagrammtypen

| Diagrammtyp | Verwendung |
|---|---|
| Säulendiagramm | Vergleich verschiedener Werte |
| Balkendiagramm | Vergleich mehrerer Kategorien |
| Liniendiagramm | Darstellung einer zeitlichen Entwicklung |
| Kreisdiagramm | Darstellung von Anteilen eines Ganzen |
| Ringdiagramm | Darstellung von Anteilen |
| Flächendiagramm | Darstellung von Entwicklungen und Mengen |
| Netzdiagramm | Vergleich mehrerer Eigenschaften |
| Punktdiagramm | Darstellung von Zusammenhängen |
| Kursdiagramm | Darstellung von Kursentwicklungen |
| Histogramm | Darstellung von Häufigkeiten |

### Diagramme richtig beschriften

Ein Diagramm sollte folgende Elemente enthalten:

- Aussagekräftiger Diagrammtitel
- Beschriftung der X-Achse
- Beschriftung der Y-Achse
- Masseinheiten, falls notwendig
- Legende bei mehreren Datenreihen
- Sinnvolle Skalierung der Achsen

Die Beschriftungen helfen dabei, das Diagramm richtig zu verstehen.

---

## 4. Manipulation mit Diagrammen

Diagramme können so dargestellt werden, dass bestimmte
Entwicklungen stärker oder schwächer erscheinen, als sie
tatsächlich sind.

### Aufgaben zu den acht Manipulationsbeispielen

| Fall | Manipulation | Erklärung |
|---|---|---|
| 1 | Verkürzte Y-Achse | Kleine Veränderungen wirken grösser. |
| 2 | Ausgewählter Zeitraum | Nur eine positive Entwicklung wird gezeigt. |
| 3 | Ungleichmässige Zeitabstände | Die Entwicklung wird verzerrt dargestellt. |
| 4 | Logarithmische Skalierung | Veränderungen wirken anders als bei einer linearen Skalierung. |
| 5 | Unterschiedliche Bildgrössen | Der Verkaufszuwachs erscheint übertrieben. |
| 6 | Skala ohne Nullpunkt | Kleine Unterschiede wirken besonders gross. |
| 7 | 3D-Kreisdiagramm | Anteile wirken durch die Perspektive unterschiedlich gross. |
| 8 | Korrelation und Kausalität | Zwei Entwicklungen werden fälschlicherweise als Ursache und Wirkung dargestellt. |

### Korrelation und Kausalität

- **Korrelation:** Zwei Ereignisse weisen einen statistischen
  Zusammenhang auf.
- **Kausalität:** Ein Ereignis ist die Ursache eines anderen
  Ereignisses.

Eine Korrelation bedeutet nicht automatisch, dass ein
ursächlicher Zusammenhang besteht.

---

## 5. Excel-Funktionen

Excel bietet verschiedene Funktionen, mit denen Daten
automatisch berechnet und ausgewertet werden können.

### Anzahl und Extremwerte

| Funktion | Erklärung | Beispiel |
|---|---|---|
| ANZAHL | Zählt Zellen mit Zahlen. | `=ANZAHL(A1:A10)` |
| ANZAHL2 | Zählt nicht leere Zellen. | `=ANZAHL2(A1:A10)` |
| MAX | Ermittelt den grössten Wert. | `=MAX(A1:A10)` |
| MIN | Ermittelt den kleinsten Wert. | `=MIN(A1:A10)` |
| KGRÖSSTE | Ermittelt den k-grössten Wert. | `=KGRÖSSTE(A1:A10;3)` |
| MITTELWERT | Berechnet den Durchschnitt. | `=MITTELWERT(A1:A10)` |
| RUNDEN | Rundet eine Zahl. | `=RUNDEN(A1;1)` |
| ZÄHLENWENN | Zählt Werte, die eine Bedingung erfüllen. | `=ZÄHLENWENN(A1:A10;4)` |

### Beispiel

Gegeben sind folgende Werte:

| Wert |
|---:|
| 2 |
| 4 |
| 4 |
| 5 |
| 6 |

| Funktion | Ergebnis |
|---|---:|
| ANZAHL | 5 |
| MAX | 6 |
| MIN | 2 |
| MITTELWERT | 4.2 |
| ZÄHLENWENN mit dem Wert 4 | 2 |

---

## 6. Häufigkeit und Histogramm

Die Häufigkeit gibt an, wie oft ein bestimmter Wert in einer
Datenmenge vorkommt.

### Beispiel eines Würfelexperiments

| Augenzahl | Häufigkeit |
|---:|---:|
| 1 | 4 |
| 2 | 2 |
| 3 | 3 |
| 4 | 1 |
| 5 | 4 |
| 6 | 1 |

Die Häufigkeit kann mit einem Säulendiagramm dargestellt werden.

Mit der Funktion ZÄHLENWENN lässt sich berechnen, wie oft
ein bestimmter Wert vorkommt.

`=ZÄHLENWENN(A1:A15;4)`

Diese Formel zählt, wie oft die Zahl 4 im angegebenen
Zellbereich vorkommt.

---

## 7. Arithmetischer Mittelwert

Der arithmetische Mittelwert wird auch Durchschnitt genannt.

Er wird berechnet, indem alle Werte addiert und anschliessend
durch die Anzahl der Werte geteilt werden.

### Beispiel

Noten: 4.0, 5.0, 6.0

Berechnung:

(4.0 + 5.0 + 6.0) / 3 = 5.0

In Excel kann dafür folgende Funktion verwendet werden:

`=MITTELWERT(A1:A3)`

---

## 8. Boolean und logische Operatoren

Der Datentyp Boolean kann zwei Zustände annehmen:

- WAHR (true)
- FALSCH (false)

In Excel können Bedingungen überprüft und miteinander
verknüpft werden.

### UND (AND)

Bei UND müssen beide Bedingungen erfüllt sein.

| A | B | Ergebnis |
|---|---|---|
| FALSCH | FALSCH | FALSCH |
| FALSCH | WAHR | FALSCH |
| WAHR | FALSCH | FALSCH |
| WAHR | WAHR | WAHR |

### ODER (OR)

Bei ODER muss mindestens eine Bedingung erfüllt sein.

| A | B | Ergebnis |
|---|---|---|
| FALSCH | FALSCH | FALSCH |
| FALSCH | WAHR | WAHR |
| WAHR | FALSCH | WAHR |
| WAHR | WAHR | WAHR |

### WENN-Funktion (IF)

Mit der WENN-Funktion wird eine Bedingung überprüft.

Aufbau:

`=WENN(Bedingung;Wert_wenn_wahr;Wert_wenn_falsch)`

Beispiel:

`=WENN(A1>=4;"Bestanden";"Nicht bestanden")`

Wenn die Note mindestens 4 beträgt, wird Bestanden ausgegeben.

Wenn nur ein Boolean benötigt wird, reicht folgende Formel:

`=A1>=4`

---

## 9. Auftrag 1: Parteizugehörigkeit

Bei diesem Auftrag habe ich die Parteistärken der Schweizer
Parteien mit Excel ausgewertet und grafisch dargestellt.

### Aufgabe 1

Erstellen eines Liniendiagramms über den Stärkeverlauf der SP
zwischen 1919 und 2019.

- Diagrammtyp: Liniendiagramm
- X-Achse: Jahr
- Y-Achse: Parteistärke in Prozent

### Aufgabe 2

Erstellen eines Säulendiagramms, welches die Parteistärken
aller Parteien im Jahr 2019 vergleicht.

- Diagrammtyp: Säulendiagramm
- X-Achse: Parteien
- Y-Achse: Parteistärke in Prozent

### Aufgabe 3

Erstellen eines Säulendiagramms, welches die Parteien SP und
SVP in den Jahren 1919 und 2019 vergleicht.

- Diagrammtyp: Gruppiertes Säulendiagramm
- X-Achse: Jahr
- Y-Achse: Parteistärke in Prozent
- Legende: SP und SVP

### Ergebnis

Ich habe drei verschiedene Diagramme erstellt und die
Daten entsprechend dargestellt.

Datei: `01_Parteizugehoerigkeit.xlsx`

---

## 10. Auftrag 2: Corona-Situation

Bei diesem Auftrag habe ich die Corona-Daten des Bundesamts
für Gesundheit mit dem Stand vom 13.08.2021 ausgewertet.

### Aufgabe 1: Corona-Fälle nach Kanton

Ich habe ein Säulendiagramm erstellt, welches die bestätigten
Corona-Fälle der Schweizer Kantone miteinander vergleicht.

- Tabellenblatt: COVID19 Kantone
- Datenbereich: A7:B34
- X-Achse: Kantone
- Y-Achse: Anzahl bestätigter Fälle

Liechtenstein gehört nicht zu den Schweizer Kantonen und
wurde deshalb ausgeschlossen.

### Aufgabe 2: Altersverteilung

Ich habe ein gruppiertes Säulendiagramm erstellt, welches
die Corona-Fälle der Männer und Frauen pro Altersgruppe
miteinander vergleicht.

- Tabellenblatt: COVID19 Altersverteilung
- Datenbereiche: A7:B16 und E7:E16
- X-Achse: Altersgruppen
- Y-Achse: Anzahl Fälle
- Legende: Männlich und Weiblich

### Aufgabe 3: Tägliche Fallzahlen

Ich habe ein Liniendiagramm erstellt, welches den zeitlichen
Verlauf der täglichen Corona-Fallzahlen darstellt.

- Tabellenblatt: COVID19 Zahlen
- Datenbereich: A7:B544
- X-Achse: Datum
- Y-Achse: Anzahl Fälle pro Tag

### Interpretation

**Corona-Fälle nach Kanton:**

Zürich weist die meisten bestätigten Corona-Fälle auf.
Appenzell Innerrhoden weist die wenigsten Fälle auf.

**Corona-Fälle nach Alter und Geschlecht:**

Die meisten Fälle gab es bei den 20- bis 29-Jährigen.
Bei den über 80-Jährigen wurden mehr Fälle bei Frauen
als bei Männern festgestellt.

**Verlauf der Fallzahlen:**

Die täglichen Fallzahlen schwankten stark.
Im Verlauf der Pandemie gab es mehrere Infektionswellen.

### Schlussfolgerung

Die Corona-Pandemie betraf die Kantone und Altersgruppen
unterschiedlich stark. Für einen besseren Vergleich der
Kantone sollte zusätzlich die Einwohnerzahl berücksichtigt
werden.

Datei: `02_Corona_Situation.xlsx`

---

## 11. Auftrag 3: Notenliste

Bei diesem Auftrag habe ich eine bestehende Notenliste
mit verschiedenen Excel-Funktionen ergänzt.

### Notendurchschnitt pro Lernenden

In Zelle G3 habe ich folgende Formel verwendet:

`=MITTELWERT(D3:F3)`

Die Formel wurde anschliessend bis G20 heruntergezogen.

### Zeugnisnote berechnen

Die Zeugnisnote muss auf eine halbe Note gerundet werden.

In Zelle H3:

`=RUNDEN(G3*2;0)/2`

Die Formel wurde bis H20 heruntergezogen.

Beispiele:

| Durchschnitt | Zeugnisnote |
|---:|---:|
| 4.2 | 4.0 |
| 4.3 | 4.5 |
| 4.7 | 4.5 |
| 4.8 | 5.0 |

### Bestanden oder nicht bestanden

Ein Lernender hat bestanden, wenn seine Zeugnisnote
mindestens 4.0 beträgt.

In Zelle I3:

`=H3>=4`

Die Formel wurde bis I20 heruntergezogen.

Das Ergebnis wird als Boolean ausgegeben:

- WAHR = Bestanden
- FALSCH = Nicht bestanden

### Höchste, tiefste und durchschnittliche Zeugnisnote

| Berechnung | Formel |
|---|---|
| Höchste Zeugnisnote | `=MAX(H3:H20)` |
| Tiefste Zeugnisnote | `=MIN(H3:H20)` |
| Durchschnittliche Zeugnisnote | `=RUNDEN(MITTELWERT(H3:H20);1)` |

### Häufigkeit der Zeugnisnoten

Für die Notenverteilung habe ich eine zusätzliche Tabelle
mit allen möglichen Zeugnisnoten von 1.0 bis 6.0 erstellt.

Mit folgender Formel konnte ich berechnen, wie oft eine
bestimmte Zeugnisnote vorkommt:

`=ZÄHLENWENN($H$3:$H$20;K3)`

Die Dollarzeichen ($) fixieren den Zellbereich, damit
dieser beim Herunterziehen der Formel unverändert bleibt.

### Zeugnisnotendiagramm

Aus der Häufigkeitstabelle habe ich ein Säulendiagramm
erstellt.

- Diagrammtitel: Verteilung der Zeugnisnoten
- X-Achse: Zeugnisnoten von 1.0 bis 6.0
- Y-Achse: Anzahl Lernende
- Datenbereich: K2:L13

Datei: `03_Notenliste.xlsx`

---

## 12. Abgabe der Aufträge

Für die Abgabe wurden folgende drei Excel-Dateien benötigt:

| Datei | Inhalt |
|---|---|
| 01_Parteizugehoerigkeit.xlsx | Drei Diagramme zu den Schweizer Parteien |
| 02_Corona_Situation.xlsx | Drei Diagramme, Interpretation und Schlussfolgerung |
| 03_Notenliste.xlsx | Excel-Funktionen und Zeugnisnotendiagramm |

Die drei Excel-Dateien wurden in einer ZIP-Datei
zusammengefasst.

Dateiname: `M162_Abgabe_30.11.2026.zip

---

## Fazit

Durch die heutigen Aufträge konnte ich meine Kenntnisse
in Excel erweitern. Ich habe gelernt, wie man verschiedene
Diagrammtypen erstellt, Daten auswertet und Excel-Funktionen
anwendet.

Besonders wichtig war es, die richtigen Datenbereiche
auszuwählen und die Diagramme korrekt zu beschriften.
Ausserdem habe ich gelernt, wie man mit Funktionen
Durchschnittswerte, Extremwerte und Häufigkeiten berechnet.

Ich weiss nun auch, worauf ich achten muss, damit Diagramme
Daten verständlich darstellen und keinen falschen Eindruck
vermitteln.
