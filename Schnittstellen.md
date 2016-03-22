![Diagramm Stand 22.03.2016 (2)](https://raw.githubusercontent.com/SECH-Tag-EEXCESS-Browser/SeCH/dev-april/tmp/Architektur%28Stand%2022.03.2016%20%282%29%29.png)
Erstellt anhand der Grafik tmp/Architektur(Stand 22.03.2016).png

## "UI" zu "SEARCH-Extrahieren"
Das UI (im Moment WebViewDelegate) übergibt zwei Strings (Interface: WebContent) an den das SEARCH-Extrahieren (SechManager). Diese zwei Strings enthalten den HTML-Head und HTML-Body der aktuellen Seite. Das SEARCH-Extrahieren erstellt ein Array mit Search-Objekten des Strings.

## "SEARCH-Extrahieren" zu "Query builden (EEXCESS)" zu "Anfrage abschicken u. empfangen"
Das Array mit den Search-Objekten (Interface: SEARCHModels) wird übergeben (TaskCTRL). Das "Anfrage abschicken u. empfangen" erhält ein Array von Search-Queries (Interface: SearchQuerys / inklusive Metadaten, welche Suchmaschine genutzt werden soll).

## "Anfrage abschicken u. empfangen" zu "Ranking"
Das "Aufbereiten der Daten" geschieht im "Anfrage abschicken u. empfangen". Ein Array aus Query-Results (Interface: SearchResults) wird dann an das Ranking übergeben.

## "Ranking" zu "UI"
Das "UI" erhält eine geranktes Array von Query-Results und stellt dieses dar.