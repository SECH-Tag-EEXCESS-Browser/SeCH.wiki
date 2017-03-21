# Software-Architektur

Die grundlegende Architektur der ersten Prototypen basierte auf auf eine Pipelining-Struktur. Die einzelnen Teilblöcke beauftragten sich gegenseitig, es gab ein linearen Datenfluss. Trotz ihrer Vorteile, zum Beispiel die einfache Struktur und die sehr einfachen Umsetzbarkeit des "Separation of concerns"-Paradigmas [Paper von W.Dijkstra](http://www.cs.utexas.edu/users/EWD/transcriptions/EWD04xx/EWD447.html), hat sie den Nachteil, dass Parallelität nur sehr schwer zu unterstützen ist.

## Zwang zur Unterstützung von Parallelität
Im SeCH-Browser ist die Unterstützung von Parallelität für eine optimale User-Experience zwingend notwendig! So müssen beim Laden einer Seite aus dem WWW verschiedene Aktionen gestartet werden:
* Löschen der Informationen, die zur vorherigen Seite gehörten (SeCH-Links)
* Einlesen der neuen Seite
* Erkennen der SeCH-Elemente (aktuell, der SeARCH-Links) und deren Darstellung
* Auflösen der SeCH-Elemente durch Anfragen an Recommendation-Service und Suchmaschinen

Parallel zu diesem Ablauf kann der Benutzer, sobald eine Seite dargestellt wird, Interaktionen durchführen:

1. Laden einer neuen Seite durch einen Klick auf einen HTML-Link.
2. Darstellung eines SeCH-Elementes durch einen Klick auf einen SeARCH-Link. 

Das erneute Laden einer Seite führt dazu, dass ein möglicherweise noch laufender "Prozess" zur Auflösung der SeCH-Informationen gestoppt werden muss (er verwendet ja noch Informationen der vorherigen Seitenstruktur) und ein neuer Ablauf gestartet werden muss.
Da die SeCH-Elemente ja "in Echtzeit" erkannt und als spezieller Anker dargestellt werden, kann der Benutzer aktuell jederzeit, also auch bevor der Prozess der Bearbeitung der SeARCH-Links durch den SeCH-Browser abgeschlossen ist, einen SeCH-Link anklicken. Für den Fall noch nicht aufgelöster SeACH-Links ist eine entsprechende Reaktion des Systems notwendig.

Diese beiden Handlungsstränge laufen parallel ab und müssen durch eine entsprechende Software-Architektur unterstützt werden, dafür ist eine reine Pipelining-Architektur nicht zweckmäßig. Für die Umsetzung der Parallelität ist in diesem Fall eine hieratische Controller-Struktur sinnvoller.

## Grundarchitektur der Controller

![Grundarchitektur](https://github.com/SECH-Tag-EEXCESS-Browser/SeCH/blob/dev-april/tmp/Architektur/grobArchitektur.png)