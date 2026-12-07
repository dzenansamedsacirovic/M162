
## Was ich heute gelernt habe

Heute haben wir uns mit relationalen Datenbanken und dem
Entity-Relationship-Modell beschäftigt.

Dabei haben wir gelernt, wie Datenbanken aufgebaut sind,
wie Tabellen miteinander verbunden werden und wie man
Redundanzen und Inkonsistenzen vermeiden kann.

Ausserdem haben wir verschiedene Beziehungstypen,
Kardinalitäten, Primärschlüssel, Fremdschlüssel und
Zwischentabellen kennengelernt.

---

## 1. Relationale Datenbanken

Eine relationale Datenbank speichert Daten in Tabellen,
welche miteinander in Beziehung stehen.

### Anforderungen an eine relationale Datenbank

| Anforderung | Erklärung |
|---|---|
| Einfacher Datenzugriff | Daten können einfach abgefragt werden. |
| Flexibilität | Die Datenbank kann erweitert und angepasst werden. |
| Datenschutz | Zugriffsrechte können unterschiedlich vergeben werden. |
| Datensicherheit | Schutz vor Datenverlust und Manipulation. |
| Datenkonsistenz | Die Daten enthalten keine Widersprüche. |
| Redundanzfreiheit | Informationen werden nicht unnötig mehrfach gespeichert. |
| Datenunabhängigkeit | Anwendungen sind möglichst unabhängig von der Datenstruktur. |

---

## 2. Grundbegriffe einer Datenbank

Eine Datenbank besteht aus verschiedenen Elementen.

| Begriff | Erklärung | Beispiel |
|---|---|---|
| Entität | Objekt beziehungsweise Tabelle | Personen |
| Attribut | Eigenschaft beziehungsweise Spalte | Vorname |
| Attributwert | Einzelner Wert innerhalb einer Tabelle | Felix |
| Tupel | Vollständiger Datensatz beziehungsweise Zeile | 1, Muster, Felix |
| Domäne | Zulässiger Wertebereich eines Attributs | Integer, VarChar |
| Primärschlüssel | Eindeutige Identifikation eines Datensatzes | P-Nr. |
| Fremdschlüssel | Verweis auf einen Schlüssel einer anderen Tabelle | PLZ |

### Beispiel

| P-Nr. | Name | Vorname | Jahrgang | PLZ | Ort |
|---|---|---|---|---|---|
| 1 | Muster | Felix | 2001 | 8050 | Oerlikon |
| 2 | Meier | Susi | 2004 | 5430 | Wettingen |
| 3 | Huber | Max | 2005 | 8050 | Oerlikon |
| 4 | Egger | Anna | 2003 | 8645 | Jona |

In diesem Beispiel ist Personen die Entität.

Die Spalten sind die Attribute und jede vollständige
Zeile ist ein Tupel.

Die P-Nr. dient als Primärschlüssel.

---

## 3. Redundanz und Inkonsistenz

### Redundanz

Redundanz bedeutet, dass dieselben Informationen
unnötigerweise mehrfach gespeichert werden.

Beispielsweise werden bei mehreren Personen aus Oerlikon
der Ortsname, die PLZ und der Kanton wiederholt gespeichert.

### Inkonsistenz

Inkonsistenz bedeutet, dass sich gespeicherte Informationen
widersprechen.

Ein Beispiel wäre eine Person, welche mit derselben
Personalnummer, aber unterschiedlichen Wohnorten
mehrfach in einer Tabelle vorhanden ist.

### Anomalien

Durch redundante Daten können verschiedene Probleme entstehen.

| Anomalie | Erklärung |
|---|---|
| Einfüge-Anomalie | Daten können aufgrund der Tabellenstruktur nicht korrekt eingefügt werden. |
| Änderungs-Anomalie | Eine Information wird nur an einer von mehreren Stellen geändert. |
| Lösch-Anomalie | Beim Löschen eines Datensatzes gehen weitere Informationen verloren. |
| Unklare Domänenabgrenzung | Mehrere Werte werden in einem einzelnen Feld gespeichert. |

### Lösung

Um diese Probleme zu vermeiden, können Informationen
auf mehrere Tabellen aufgeteilt werden.

Diese Tabellen werden anschliessend durch Primär- und
Fremdschlüssel miteinander verbunden.

---

## 4. ERM und ERD

### Entity-Relationship-Modell (ERM)

Das ERM beschreibt die geplante Struktur einer Datenbank.

Es beinhaltet:

- Entitäten
- Attribute
- Beziehungen
- Kardinalitäten

Es dient zur Planung einer Datenbank vor der technischen
Umsetzung.

### Entity-Relationship-Diagramm (ERD)

Das ERD stellt die Struktur einer Datenbank grafisch dar.

Dadurch wird sichtbar, welche Entitäten vorhanden sind
und wie diese miteinander verbunden werden.

Gemäss unserem Unterrichtsskript werden netzwerkförmige
Beziehungen im ERD durch Zwischentabellen aufgelöst.

---

## 5. Kardinalitäten

Kardinalitäten geben an, wie viele Datensätze einer
Entität mit einer anderen Entität verbunden sein können.

### Zehndernotation

| Zeichen | Bedeutung |
|---|---|
| 1 | Genau eine Entsprechung |
| c | Keine oder genau eine Entsprechung |
| m | Eine oder mehrere Entsprechungen |
| mc | Keine, eine oder mehrere Entsprechungen |

### Krähenfussnotation

Neben der Zehndernotation gibt es die Krähenfussnotation,
welche beispielsweise in MySQL Workbench verwendet wird.

| Zehndernotation | Minimum | Maximum |
|---|---:|---|
| 1 | 1 | 1 |
| c | 0 | 1 |
| m | 1 | Viele |
| mc | 0 | Viele |

Bei der Krähenfussnotation werden Kreise, Striche und
Krähenfüsse zur Darstellung der Kardinalitäten verwendet.

- Kreis: Keine Entsprechung möglich
- Strich: Eine Entsprechung
- Krähenfuss: Mehrere Entsprechungen

---

## 6. Beziehungstypen

Zwischen zwei Entitäten können verschiedene
Beziehungstypen bestehen.

### 1:1-Beziehung

Jeder Entität ist genau eine andere Entität zugeordnet.

Beispiel:

Person und Personalnummer innerhalb eines Unternehmens,
wenn jede Person genau eine Personalnummer besitzt.

### 1:m-Beziehung

Einer Entität können eine oder mehrere andere
Entitäten zugeordnet werden.

Beispiel:

Mutter und Kind

Eine Mutter hat mindestens ein Kind.
Jedes Kind ist genau einer Mutter zugeordnet.

### 1:mc-Beziehung

Einer Entität können keine, eine oder mehrere andere
Entitäten zugeordnet werden.

Beispiel:

Museum und Kunstwerk

Ein Museum kann keine, ein oder mehrere Kunstwerke besitzen.

### mc:mc-Beziehung

Auf beiden Seiten können keine, eine oder mehrere
Entitäten miteinander verbunden sein.

Beispiel:

Student und Professor

Ein Student kann mehrere Professoren haben.
Ein Professor kann mehrere Studenten unterrichten.

### Einteilung der Beziehungstypen

| Kategorie | Beziehungstypen |
|---|---|
| Hierarchische Beziehungen | 1:1, 1:c, 1:m, 1:mc |
| Konditionelle Beziehungen | c:c, c:m, c:mc |
| Netzwerkförmige Beziehungen | m:m, m:mc, mc:mc |

---

## 7. Primärschlüssel und Fremdschlüssel

### Primärschlüssel (Primary Key)

Ein Primärschlüssel dient zur eindeutigen Identifikation
eines Datensatzes.

Eigenschaften:

- Muss eindeutig sein.
- Darf nicht NULL sein.
- Kann aus einem oder mehreren Attributen bestehen.

### Fremdschlüssel (Foreign Key)

Ein Fremdschlüssel verweist auf einen Schlüssel
einer anderen Tabelle.

Dadurch können verschiedene Tabellen miteinander
verbunden werden.

Im Gegensatz zum Primärschlüssel darf ein Fremdschlüssel
mehrfach vorkommen.

### Beispiel

Tabelle Personen:

| P-Nr. (PK) | Name | Vorname | PLZ (FK) |
|---|---|---|---|
| 1 | Muster | Felix | 8050 |
| 2 | Meier | Susi | 5430 |
| 3 | Huber | Max | 8050 |

Tabelle Wohnort:

| PLZ (PK) | Ort | Kanton |
|---|---|---|
| 8050 | Oerlikon | Zürich |
| 5430 | Wettingen | Aargau |

Die PLZ verbindet die beiden Tabellen miteinander.

In der Tabelle Personen ist die PLZ ein Fremdschlüssel.
In der Tabelle Wohnort ist die PLZ ein Primärschlüssel.

Der Ortsname und der Kanton müssen dadurch nicht bei
jeder Person erneut gespeichert werden.

---

## 8. Netzwerkförmige Beziehungen und Zwischentabellen

Netzwerkförmige Beziehungen können in einer relationalen
Datenbank nicht direkt durch einen einzelnen Fremdschlüssel
umgesetzt werden.

Dafür wird eine Zwischentabelle benötigt.

### Beispiel: Personen und Wohnorte

Eine Person kann mehrere Wohnorte besitzen.
An einem Wohnort können mehrere Personen wohnen.

Die Beziehung wird durch die Zwischentabelle
PersonOrt aufgelöst.

### Tabelle Personen

| P-Nr. (PK) | Name | Vorname |
|---|---|---|
| 1 | Muster | Felix |
| 2 | Meier | Susi |
| 5 | Notter | Norbert |

### Zwischentabelle PersonOrt

| P-Nr. (PK/FK) | PLZ (PK/FK) |
|---|---|
| 1 | 8050 |
| 2 | 5430 |
| 5 | 8050 |
| 5 | 8304 |

### Tabelle Wohnort

| PLZ (PK) | Ort |
|---|---|
| 8050 | Oerlikon |
| 5430 | Wettingen |
| 8304 | Wallisellen |

Norbert Notter besitzt dadurch zwei Wohnorte, ohne dass
seine persönlichen Daten mehrfach gespeichert werden müssen.

### Zusammengesetzter Primärschlüssel

Ein zusammengesetzter Primärschlüssel besteht aus
mehreren Attributen.

In der Zwischentabelle PersonOrt bilden die P-Nr. und
die PLZ gemeinsam den Primärschlüssel.

Die einzelnen Werte dürfen mehrfach vorkommen.
Die Kombination der beiden Werte muss jedoch eindeutig sein.

---

## 9. Datentypen und Constraints

### Datentypen

Datentypen legen fest, welche Art von Daten in einem
Attribut gespeichert werden kann.

| Datentyp | Erklärung | Beispiel |
|---|---|---|
| Integer | Ganze Zahl | 2004 |
| VarChar | Zeichenkette mit variabler Länge | Zürich |
| Boolean | Wahrheitswert | True oder False |

### Constraints

Constraints sind Regeln, welche für Attribute einer
Datenbank festgelegt werden.

| Constraint | Erklärung |
|---|---|
| PRIMARY KEY | Identifiziert einen Datensatz eindeutig. |
| FOREIGN KEY | Verweist auf einen Schlüssel einer anderen Tabelle. |
| UNIQUE | Ein Wert oder eine Wertekombination muss eindeutig sein. |
| NOT NULL | Ein NULL-Wert ist nicht erlaubt. |

Ein Primärschlüssel erfüllt automatisch die Anforderungen
von UNIQUE und NOT NULL.

---

## 10. Tabellenbeschreibungen

Eine Tabellenbeschreibung legt fest, welche Attribute,
Datentypen und Schlüssel eine Tabelle besitzt.

### Entität: Personen

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| P-Nr. | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Vorname | VarChar | | | X | |
| Jahrgang | Integer | | | X | |
| PLZ | Integer | | X | X | |

### Entität: Wohnort

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| PLZ | Integer | X | | X | X |
| Ort | VarChar | | | X | |
| Kanton | VarChar | | | X | |

Die Tabellenbeschreibung dient als Grundlage für die
spätere Erstellung der Datenbank.

---

## 11. Aufgaben zu Kardinalitäten

Bei diesen Aufgaben sollen die Beziehungen zwischen
verschiedenen Entitäten bestimmt werden.

Mögliche Lösungen unter bestimmten Annahmen:

| Entitäten | Beziehung |
|---|---|
| Mutter – Kind | 1:m |
| CH-Frau – CH-Mann (Ehe) | c:c |
| Dozent – Lernender | mc:mc |
| CH-Bundesrat – CH-Partei | mc:c |
| Arzt – Fachgebiet | mc:m |
| Person – Personalnummer | 1:1 |
| Fussballpartie – Schiedsrichter | mc:1 |
| Person – Telefonnummer | 1:mc |
| Fahrer – Fahrzeug | mc:mc |
| CH-Bürger – CH-Pass | 1:c |

Die Kardinalitäten hängen teilweise von den
genauen Anforderungen und Annahmen ab.

### Netzwerkförmige Beziehungen

Beispiele für netzwerkförmige Beziehungen sind:

- Dozent und Lernender
- Arzt und Fachgebiet
- Fahrer und Fahrzeug

Für diese Beziehungen werden bei der Umsetzung
entsprechende Zwischentabellen benötigt.

---

## 12. Aufgabe: Buch und Autor

Bei dieser Aufgabe sollen die Entitäten Buch und Autor
mit sinnvollen Attributen ergänzt werden.

Vorgegebene Beziehung:

Buch mc:1 Autor

Ein Autor kann keine, ein oder mehrere Bücher geschrieben
haben. Jedes Buch ist in diesem Modell genau einem Autor
zugeordnet.

### Mögliche Tabellenbeschreibung: Buch

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Buch-ID | Integer | X | | X | X |
| Titel | VarChar | | | X | |
| ISBN | VarChar | | | X | X |
| Erscheinungsjahr | Integer | | | X | |
| Autor-ID | Integer | | X | X | |

### Mögliche Tabellenbeschreibung: Autor

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Autor-ID | Integer | X | | X | X |
| Vorname | VarChar | | | X | |
| Nachname | VarChar | | | X | |

Die Autor-ID dient in der Tabelle Buch als Fremdschlüssel
und verbindet die beiden Tabellen.

---

## 13. Aufgabe: Musiksammlung

Bei diesem Auftrag soll eine Datenbank für eine
Musiksammlung modelliert werden.

### Anforderungen

- Jeder Musiktitel besitzt einen Namen.
- Jeder Musiktitel besitzt einen ISRC-Code.
- Jeder Musiktitel gehört einer Musikgruppe an.
- Jeder Musiktitel gehört genau einem Genre an.
- Die Abspieldauer wird in Sekunden gespeichert.
- Musiktitel können als Favoriten gekennzeichnet werden.

### Mögliche Entitäten

| Entität | Mögliche Attribute |
|---|---|
| Musiktitel | Titel-ID, Name, ISRC, Dauer, Favorit |
| Musikgruppe | Gruppen-ID, Name |
| Musikgenre | Genre-ID, Bezeichnung |

### Beziehungen

| Entitäten | Kardinalität |
|---|---|
| Musikgruppe – Musiktitel | 1:mc |
| Musikgenre – Musiktitel | 1:mc |

### Zusatzaufgabe

Wenn ein Musiktitel von mehreren Musikern gespielt werden
kann, entsteht eine netzwerkförmige Beziehung.

Diese kann beispielsweise durch eine Zwischentabelle
MusiktitelMusiker aufgelöst werden.

---

## 14. Aufgabe: Fussballstadion

Bei diesem Auftrag soll eine Datenbank für den
Ticketservice des Fussballstadions Letziturm
modelliert werden.

### Anforderungen

- Online-Ticketvorverkauf
- Abendkasse ab 17:00 Uhr
- Benutzeraccounts ab 16 Jahren
- Vorzugspreise für städtische Besucher
- Saisonkarten
- Möglichkeit einer Stadionsperre
- Rollstuhlgängige Plätze
- Mehrere Fussballevents pro Woche
- Unterschiedliche Ticketpreise
- Vier Sektoren mit jeweils 500 Sitzplätzen
- Zwei Mannschaften und ein Schiedsrichter pro Spiel

### Mögliche Entitäten

| Entität | Funktion |
|---|---|
| Besucher | Persönliche Informationen und Benutzeraccount |
| Ticket | Informationen zur Sitzplatzreservierung |
| Sitzplatz | Sitzplatznummer und Reihe |
| Sektor | Einteilung des Stadions |
| Fussballspiel | Informationen zur Spielbegegnung |
| Mannschaft | Informationen zur Fussballmannschaft |
| Schiedsrichter | Informationen zum Schiedsrichter |
| Saisonkarte | Informationen zum Saisonabonnement |
| Stadionsperre | Verwaltung gesperrter Besucher |

Vor der Umsetzung müssen die Anforderungen genauer
analysiert und die Beziehungen zwischen den Entitäten
bestimmt werden.

Die Erstellung der eigentlichen Datenbank und das
Testen erfolgen zu einem späteren Zeitpunkt.

---

## 15. SQL und NoSQL

Neben relationalen Datenbanken gibt es auch
nichtrelationale Datenbanken.

| Eigenschaft | SQL | NoSQL |
|---|---|---|
| Datenstruktur | Relational | Nichtrelational |
| Speicherung | Tabellen | Beispielsweise Dokumente |
| Beispiele | MySQL, MariaDB, Oracle | MongoDB, CouchDB |

Bei relationalen Datenbanken können mehrere Tabellen
mithilfe eines JOIN miteinander verbunden werden.

Bei grossen Datenbeständen können aufwendige
Tabellenverknüpfungen zu Leistungseinbussen führen.

Deshalb muss abhängig von den Anforderungen entschieden
werden, welches Datenbankmodell besser geeignet ist.

---

## Fazit

Durch den heutigen Unterricht konnte ich meine Kenntnisse
über Datenbanken und Datenmodellierung erweitern.

Ich habe gelernt, wie man Entitäten, Attribute,
Primärschlüssel und Fremdschlüssel bestimmt und wie
verschiedene Tabellen miteinander verbunden werden.

Besonders wichtig war das Verständnis der Kardinalitäten
und der unterschiedlichen Beziehungstypen.

Ausserdem habe ich gelernt, wie man Redundanzen und
Inkonsistenzen durch eine saubere Tabellenstruktur
vermeiden kann und weshalb netzwerkförmige Beziehungen
mithilfe von Zwischentabellen aufgelöst werden müssen.

Ich weiss nun, wie eine relationale Datenbank vor der
eigentlichen technischen Umsetzung geplant und
modelliert werden kann.
