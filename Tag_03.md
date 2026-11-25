# Was ich heute gelernt habe:

## Zusammenfassung

Heute habe ich im Modul 162 verschiedene Datenstrukturen und das Datenformat JSON kennengelernt. Ich habe gelernt, wie Daten organisiert, gespeichert und verarbeitet werden und welche Datenstrukturen sich für unterschiedliche Anwendungen eignen.

Zuerst haben wir Datensätze und Arrays angeschaut. Anschliessend habe ich mich selbstständig mit weiteren Datenstrukturen beschäftigt. Dazu gehörten Hashmaps, Binary Search Trees, Linked Lists, Stacks, Heaps und Queues. Danach haben wir verschiedene Aufgaben gelöst und binäre Suchbäume erstellt.

Im weiteren Verlauf habe ich gelernt, wie Daten zwischen Excel, CSV, JSON und XML ausgetauscht werden können. Zusätzlich haben wir uns mit JSON, der Verwendung in HTML und der Fetch API beschäftigt.

## Datenstrukturen

Datenstrukturen werden verwendet, um Informationen zu speichern und effizient darauf zuzugreifen.

### 1. Datensatz / Record / Tupel

Ein Datensatz besteht aus mehreren zusammengehörigen Datenfeldern.

**Beispiel:**

`(5, Hans, Wenger, 0791111111, Zürich)`

Dieser Datensatz enthält eine ID, einen Vornamen, einen Nachnamen, eine Telefonnummer und einen Wohnort.

**Merke:** Datensatz, Record und Tupel bezeichnen hier dasselbe.

### 2. Array / Feldvariable

Ein Array speichert mehrere Werte in einer geordneten Sammlung. Jedes Element besitzt einen Index.

**Beispiel:**

```text
Index:  0   1   2   3
Wert:  10  20  30  40
```

**Merke:** Der erste Index ist 0. Es gibt auch mehrdimensionale Arrays.

## Auftrag: Datenstrukturen selbstständig erarbeiten

Wir mussten die weiteren Datenstrukturen selbstständig erarbeiten und verstehen, wie sie funktionieren.

### Hashmap / Hashtabelle

Eine Hashmap speichert Daten als Schlüssel-Wert-Paare. Mithilfe einer Hashfunktion können Werte schnell gefunden werden.

**Beispiel:**

```text
Hans → 0791111111
Susi → 0792222222
```

**Vorteil:** Schneller Zugriff auf Informationen über einen Schlüssel.

### Binary Search Tree / Binärer Suchbaum

Ein binärer Suchbaum speichert Werte in einer Baumstruktur.

- Kleinere Zahlen stehen links.
- Grössere Zahlen stehen rechts.
- Der oberste Knoten heisst Root (Wurzel).
- Jeder Knoten kann maximal zwei Kinder besitzen.

**Vorteil:** Werte können bei einem gut aufgebauten Baum effizient gesucht werden.

### Linked List / Verkettete Liste

Eine Linked List besteht aus Elementen, die über Zeiger miteinander verbunden sind.

**Beispiel:**

`Hans → Susi → Fred`

**Vorteil:** Elemente können durch das Anpassen der Zeiger einfach eingefügt und entfernt werden.

**Nachteil:** Die Suche nach bestimmten Elementen kann länger dauern.

### Stack / Stapelspeicher

Ein Stack funktioniert nach dem LIFO-Prinzip.

**LIFO = Last In, First Out**

Das zuletzt eingefügte Element wird zuerst entfernt.

**Beispiel:** Ein Tellerstapel.

- `push`: Element hinzufügen.
- `pop`: Oberstes Element entfernen.

### Heap / Halde

Ein Heap ist ein vollständiger binärer Baum mit einer bestimmten Ordnungsregel.

- **Min-Heap:** Der kleinste Wert steht oben.
- **Max-Heap:** Der grösste Wert steht oben.

**Verwendung:** Sortierverfahren und Prioritätswarteschlangen.

### Priority Queue / Vorrangwarteschlange

Bei einer Priority Queue werden Elemente nach ihrer Priorität verarbeitet.

**Beispiel:** In einer Notaufnahme werden dringende Fälle zuerst behandelt.

Eine Priority Queue wird häufig mithilfe eines Heaps umgesetzt.

### FIFO / Queue / Warteschlange

FIFO bedeutet First In, First Out.

Das zuerst eingefügte Element wird zuerst entfernt.

**Beispiel:** Eine Warteschlange an der Kasse.

**Unterschied:**

- **Stack:** LIFO – zuletzt rein, zuerst raus.
- **Queue:** FIFO – zuerst rein, zuerst raus.

## Aufgaben zu Datenstrukturen

Nach dem selbstständigen Erarbeiten haben wir sieben Aufgaben zu den verschiedenen Datenstrukturen gelöst.

### Aufgabe 1: Adressliste mit mehreren 100 Datensätzen

**Frage:** Welche Datenstrukturen eignen sich, um mehrere 100 Adressen zu verwalten?

**Lösung:** Ein Array mit Datensätzen oder eine Hashmap.

**Begründung:** Ein Array kann mehrere Adressen geordnet speichern. Eine Hashmap ermöglicht die schnelle Suche nach einer Adresse anhand eines Schlüssels, beispielsweise einer ID.

### Aufgabe 2: Viele Werte mit schnellem Zugriff

**Frage:** Welche Datenstrukturen eignen sich, wenn viele Werte gespeichert werden müssen und ein schneller Zugriff wichtig ist?

**Lösung:** Hashmap oder Array.

**Begründung:** Eine Hashmap ermöglicht eine schnelle Suche über Schlüssel. Ein Array ermöglicht einen schnellen Zugriff, wenn der Index bekannt ist.

### Aufgabe 3: Sortieralgorithmus für Zahlen

**Frage:** Welche Datenstrukturen eignen sich für einen Sortieralgorithmus?

**Lösung:** Array oder Heap.

**Begründung:** In einem Array können Zahlen gespeichert, verglichen und sortiert werden. Ein Heap eignet sich beispielsweise für den Sortieralgorithmus Heapsort.

### Aufgabe 4: Überlastung bei der Modulregistrierung

**Frage:** Die Universität Zürich hatte das Problem, dass ihre Server während der Modulregistrierung überlastet waren. Mit welcher Datenstruktur kann dieses Problem gelöst werden?

**Lösung:** Queue (FIFO).

**Begründung:** Die Studierenden werden in eine Warteschlange gestellt und nacheinander zur Registrierung zugelassen. Dadurch wird die Anzahl gleichzeitiger Serverzugriffe begrenzt.

### Aufgabe 5: Binary Search Tree erstellen

**Zahlen:**

`[8, 3, 10, 1, 6, 14, 4, 7, 13]`

**Lösung:**

```text
          8
        /   \
       3     10
      / \      \
     1   6      14
        / \     /
       4   7   13
```

**Erklärung:** Die erste Zahl 8 bildet die Wurzel. Kleinere Zahlen werden links und grössere Zahlen rechts eingefügt.

### Aufgabe 6: Binary Search Tree mit anderer Reihenfolge

**Zahlen:**

`[3, 8, 10, 1, 6, 14, 4, 7, 13]`

**Lösung:**

```text
          3
        /   \
       1     8
            / \
           6   10
          / \    \
         4   7    14
                 /
                13
```

**Erklärung:** Da die erste Zahl 3 ist, wird sie zur Wurzel. Durch die andere Einfügereihenfolge entsteht eine andere Baumstruktur.

### Aufgabe 7: Balanced Binary Search Tree

**Zahlen:**

`[3, 8, 10, 1, 6, 14, 4, 7, 13]`

**Zuerst sortieren:**

`[1, 3, 4, 6, 7, 8, 10, 13, 14]`

**Lösung:**

```text
          7
        /   \
       3     10
      / \   /  \
     1   4 8    13
          \       \
           6       14
```

**Erklärung:** Die mittlere Zahl 7 wird als Wurzel verwendet. Danach werden die restlichen Zahlen möglichst gleichmässig verteilt.

**Erkenntnis:** Ein ausgeglichener Binary Search Tree ermöglicht eine effizientere Suche als ein stark einseitiger Baum.

## Weitere Erkenntnisse zu Datenstrukturen

### Hashmap und Datenbanken

Ich habe gelernt, dass Hashmaps in Datenbanken für Hash-Indizes und Hash-Joins verwendet werden können.

Hash-Indizes eignen sich besonders für exakte Suchanfragen. Für Bereichsabfragen werden häufig B-Bäume verwendet.

### Heap und Datenbankoptimierung

Heaps können bei Datenbankoperationen für Prioritätswarteschlangen und Sortierungen verwendet werden.

**Beispiel:** Bei einer Sortierung mit `ORDER BY` und einer Begrenzung mit `LIMIT` kann intern ein Heap verwendet werden.

### Linked List

Bei einer Linked List muss nicht die ganze Liste verschoben werden, wenn ein Element eingefügt oder entfernt wird. Stattdessen werden die Verbindungen angepasst.

## Excel: Datenimport und Export

Anschliessend haben wir gelernt, wie Daten zwischen verschiedenen Dateiformaten ausgetauscht werden können.

### Auftrag 1: Textdatei erstellen

**Aufgabe:** Eine Textdatei mit vier Personen erstellen.

**Lösung:**

```text
Name;Vorname;Wohnort;Körpergrösse
Gut;Susi;Zürich;1.69
von Gunten;Adi;Mönchaltorf;1.84
Bérard;Zoë;Kölliken;1.81
Dvořák;Joe;La Chaux-de-Fonds;1.67
```

Die Werte werden mit Semikolons getrennt, damit Excel die Spalten erkennen kann.

Für die Sonderzeichen ist UTF-8 besser geeignet als reines ASCII.

### Auftrag 2: Textdatei in Excel importieren

**Lösungsweg:**

1. Excel öffnen.
2. Daten → Aus Text/CSV auswählen.
3. Die Textdatei auswählen.
4. Das Semikolon als Trennzeichen einstellen.
5. Die Spalten kontrollieren und die Daten laden.

### Auftrag 3: Als CSV exportieren

**Frage:** Welche Unterschiede bestehen zwischen der Textdatei und der CSV-Datei?

**Antwort:** CSV speichert Daten in Zeilen und Spalten mit einem Trennzeichen. Im Gegensatz zu Excel werden keine Farben, Zellformatierungen oder Formeln als solche gespeichert.

### Auftrag 4: Excel in JSON umwandeln

**Beispiel:**

```json
[
  {
    "Name": "Gut",
    "Vorname": "Susi",
    "Wohnort": "Zürich",
    "Körpergrösse": 1.69
  },
  {
    "Name": "von Gunten",
    "Vorname": "Adi",
    "Wohnort": "Mönchaltorf",
    "Körpergrösse": 1.84
  }
]
```

**Frage:** Welche Unterschiede gibt es?

**Antwort:** JSON verwendet Schlüssel-Wert-Paare. Jeder Datensatz wird als Objekt gespeichert. Mehrere Objekte können sich in einem Array befinden.

### Auftrag 5: Excel in XML umwandeln

**Beispiel:**

```xml
<personen>
  <person>
    <Name>Gut</Name>
    <Vorname>Susi</Vorname>
    <Wohnort>Zürich</Wohnort>
    <Körpergrösse>1.69</Körpergrösse>
  </person>
</personen>
```

**Frage:** Welche Unterschiede gibt es?

**Antwort:** XML verwendet öffnende und schliessende Tags. Es benötigt mehr Text als JSON, um dieselben Informationen darzustellen.

## JSON – JavaScript Object Notation

JSON ist ein Datenformat zur Speicherung und Übertragung von Informationen.

Es wird häufig für APIs, Konfigurationsdateien und den Datenaustausch zwischen Programmen verwendet.

### JSON-Datentypen

| Datentyp | Beschreibung | Beispiel |
|---|---|---|
| String | Text | `"Hans"` |
| Number | Zahl | `18` |
| Boolean | Wahrheitswert | `true` |
| Array | Liste von Werten | `[10, 20, 30]` |
| Object | Schlüssel-Wert-Paare | `{"name": "Hans"}` |
| Null | Kein Wert | `null` |

### JSON-Syntax

- `{ }` kennzeichnet ein Objekt.
- `[ ]` kennzeichnet ein Array.
- `:` trennt Schlüssel und Wert.
- `,` trennt Einträge.
- Strings stehen in doppelten Anführungszeichen.
- JSON-Dateien besitzen die Endung `.json`.

**Beispiel:**

```json
{
  "name": "Hans",
  "alter": 18,
  "lernender": true,
  "hobbys": ["Fussball", "Gaming"],
  "adresse": {
    "ort": "Zürich",
    "plz": 8000
  },
  "telefon": null
}
```

**Erkenntnis:** JSON kann mehrere Objekte und Arrays ineinander verschachteln.

## JSON-Beispiel: Playlists

Wir haben ein JSON-Beispiel mit Musik-Playlists angeschaut.

Eine Playlist kann folgende Informationen enthalten:

- Besitzer
- Musikplayer
- Name der Playlist
- Zufallswiedergabe
- Tags
- Songs mit Name, Dateiname, Länge und Genre

**Beispiel:**

```json
{
  "Owner": "Felix Muster",
  "Player": "Spotify",
  "Playlists": [
    {
      "Name": "Pop",
      "Randomize": false,
      "Tags": ["cool", "hip", "pop"],
      "Songs": [
        {
          "Name": "Popsong Number 1",
          "File": "pop1.mp3",
          "Length": 4.3,
          "Genre": "Pop"
        }
      ]
    }
  ]
}
```

**Erkenntnis:** JSON eignet sich für komplexe und verschachtelte Datenstrukturen.

## JSON in HTML verwenden

Ich habe gelernt, wie strukturierte Daten mit JavaScript in einer HTML-Datei verwendet werden können.

- **HTML:** Beschreibt den Aufbau einer Webseite.
- **JavaScript:** Verarbeitet die Daten.
- `console.log()`: Gibt Informationen in der Browserkonsole aus.
- `document.write()`: Schreibt Informationen auf die Webseite.

### Auftrag: JSON in einer Webseite nutzen

**Aufgabe:** Eine Datei `myJason.html` mit zwei Unternehmen erstellen und im Browser öffnen.

**Lösung:**

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>JSON Example</title>
</head>
<body>
  <script>
    let companies = [
      {
        "name": "Muster GmbH",
        "mitarbeiter": 55,
        "ceo": "Koller",
        "Rating": 5.3
      },
      {
        "name": "Soltec GmbH",
        "mitarbeiter": 68,
        "ceo": null,
        "Rating": 4.8
      }
    ];

    console.log(companies);
    console.log(companies[0].name);
    document.write(companies[0].name);
  </script>
</body>
</html>
```

### Frage: Was passiert, wenn companies[0].name durch companies[1].name ersetzt wird?

**Lösung:** Statt Muster GmbH wird Soltec GmbH angezeigt.

**Begründung:** Arrays beginnen beim Index 0. Der Index 1 bezeichnet deshalb das zweite Unternehmen.

## JSON mit OpenWeatherMap

OpenWeatherMap stellt Wetterdaten über eine API zur Verfügung.

Die Daten werden im JSON-Format übertragen und können beispielsweise folgende Informationen enthalten:

- Ortsname
- Wetterbeschreibung
- Temperatur
- Minimale Temperatur
- Maximale Temperatur

## Fetch API

Mit `fetch()` können Daten über das Internet von einer API abgerufen werden.

**Beispiel:**

```javascript
fetch(url)
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

**Erklärung:**

- `fetch(url)` ruft die Daten ab.
- `response.json()` verarbeitet die JSON-Antwort.
- `console.log(data)` zeigt die Daten in der Konsole.
- `catch()` behandelt auftretende Fehler.

### Wetterdaten auslesen

| Ausdruck | Bedeutung |
|---|---|
| `data.name` | Ortsname |
| `data.weather[0].description` | Wetterbeschreibung |
| `data.main.temp` | Aktuelle Temperatur |
| `data.main.temp_min` | Minimale Temperatur |
| `data.main.temp_max` | Maximale Temperatur |

## Vergleich von JSON, XML und CSV

| Format | Eigenschaften | Verwendung |
|---|---|---|
| JSON | Objekte, Arrays und Schlüssel-Wert-Paare | APIs und Anwendungen |
| XML | Verschachtelte Tags | Dokumente und Konfigurationen |
| CSV | Zeilen und Spalten | Excel und Tabellen |

### JSON-Beispiel

```json
{"name": "Anna", "alter": 14}
```

### XML-Beispiel

```xml
<person>
  <name>Anna</name>
  <alter>14</alter>
</person>
```

### CSV-Beispiel

```csv
Name,Alter
Anna,14
```

**Erkenntnis:** JSON ist kompakt und unterstützt verschiedene Datentypen. XML eignet sich für komplexe Dokumentstrukturen. CSV ist besonders gut für einfache Tabellen geeignet.

## Weitere Aufträge zu JSON

### Auftrag 1: JSON-Adressdaten interpretieren

**Aufgabe:** Adressdaten generieren, in JSON umwandeln und die Datenstruktur erklären.

**Beispiellösung:**

```json
[
  {
    "name": "Müller",
    "vorname": "Anna",
    "alter": 25,
    "wohnort": "Zürich",
    "aktiv": true
  },
  {
    "name": "Meier",
    "vorname": "Lukas",
    "alter": 30,
    "wohnort": "Bern",
    "aktiv": false
  }
]
```

**Erklärung:** Jeder Datensatz ist ein eigenes Objekt. Alle Objekte befinden sich in einem Array. Die Eigenschaften bestehen aus Schlüsseln und Werten.

**Frage:** Was ist der Unterschied zu CSV?

**Antwort:** CSV verwendet Zeilen und Spalten, während JSON Daten mit Schlüssel-Wert-Paaren strukturiert.

### Auftrag 2: Steckbrief in JSON

**Aufgabe:** Vier bis fünf Steckbriefe mit verschiedenen JSON-Datentypen erstellen.

**Beispiellösung:**

```json
[
  {
    "name": "Max",
    "alter": 18,
    "lernender": true,
    "hobbys": ["Fussball", "Gaming"],
    "kontakt": {"email": "max@example.com"},
    "spitzname": null
  },
  {
    "name": "Anna",
    "alter": 17,
    "lernender": true,
    "hobbys": ["Tennis", "Lesen"],
    "kontakt": {"email": "anna@example.com"},
    "spitzname": "Anni"
  },
  {
    "name": "Lukas",
    "alter": 19,
    "lernender": false,
    "hobbys": ["Fitness", "Musik"],
    "kontakt": {"email": "lukas@example.com"},
    "spitzname": null
  },
  {
    "name": "Sara",
    "alter": 18,
    "lernender": true,
    "hobbys": ["Reisen", "Kochen"],
    "kontakt": {"email": "sara@example.com"},
    "spitzname": "Sari"
  },
  {
    "name": "David",
    "alter": 20,
    "lernender": false,
    "hobbys": ["Schwimmen", "Gaming"],
    "kontakt": {"email": "david@example.com"},
    "spitzname": null
  }
]
```

**Erkenntnis:** Die Steckbriefe enthalten die sechs JSON-Datentypen String, Number, Boolean, Array, Object und Null.

### Auftrag 3: Wetter-App mit Fetch API

**Aufgabe:** Eine Webseite erstellen, die Wetterdaten von OpenWeatherMap abruft und anzeigt.

**Lösung:**

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Wetter Zürich</title>
</head>
<body>
  <h1>Wetter in Zürich</h1>
  <p id="wetter">Daten werden geladen...</p>

  <script>
    const apiKey = "DEIN_API_KEY";

    const url =
      "https://api.openweathermap.org/data/2.5/weather" +
      "?lat=47.36667&lon=8.55" +
      "&units=metric&lang=de&appid=" + apiKey;

    fetch(url)
      .then(response => response.json())
      .then(data => {
        document.getElementById("wetter").textContent =
          data.name + ": " +
          data.weather[0].description +
          ", Temperatur: " +
          data.main.temp + " °C";
      })
      .catch(error => console.error(error));
  </script>
</body>
</html>
```

**Erklärung:** Die Webseite ruft Wetterdaten über eine API ab, verarbeitet die JSON-Antwort und zeigt die Temperatur und Wetterbeschreibung an.

Für den tatsächlichen Abruf muss ein gültiger API-Schlüssel eingesetzt werden.

### Auftrag 4: Excel-Import

**Aufgabe:** Verschiedene Textdateien in Excel importieren und die Daten korrekt aufbereiten.

**Teil a – Mannschaft.txt**

Die Datei wird mit dem Trennzeichen Tabulator importiert.

**Teil b – Fragebogen.txt**

Die Datei verwendet `|` als Trennzeichen. Dabei muss darauf geachtet werden, dass Trennzeichen innerhalb von Antworten korrekt behandelt werden.

**Teil c – Partei.txt**

Die Datei verwendet `*` als Trennzeichen. Fehlende Werte und Sonderzeichen müssen vor der Auswertung berücksichtigt werden.

**Erkenntnis:** Beim Import von Textdateien ist es wichtig, das richtige Trennzeichen und die richtige Zeichencodierung auszuwählen.

## Hilfsmittel

- **Excel:** Textdateien importieren und als CSV exportieren.
- **Notepad++:** Textdateien bearbeiten und Trennzeichen überprüfen.
- **JSON Formatter:** JSON-Daten formatieren und validieren.
- **XML Validator:** XML-Dateien überprüfen.
- **VS Code:** HTML-, JavaScript- und JSON-Dateien erstellen.
- **OpenWeatherMap:** Wetterdaten über eine API abrufen.

## Persönliche Erkenntnisse

Heute habe ich viel über die verschiedenen Datenstrukturen gelernt und verstanden, dass jede Struktur unterschiedliche Vorteile besitzt. Besonders interessant fand ich die Binary Search Trees, da ich dabei selbst Zahlen in eine Baumstruktur einordnen konnte.

Ausserdem habe ich mein Wissen über JSON erweitert und gelernt, wie Daten zwischen verschiedenen Formaten ausgetauscht werden können. Ich weiss nun auch, wie JSON in JavaScript verwendet wird und wie mit der Fetch API Daten von einer Webseite beziehungsweise einer API abgerufen werden können.

Insgesamt war es ein lehrreicher Tag, an dem ich viele neue Grundlagen zu Datenstrukturen, JSON und Datenformaten kennengelernt habe.
