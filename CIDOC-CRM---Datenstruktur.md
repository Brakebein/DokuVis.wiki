_//TODO: vervollständigen_

Die Daten sind nach dem [CIDOC Conceptual Reference Model](http://www.cidoc-crm.org/index.html) aufgebaut, einer Ontologie im Bereich des kulturellen Erbes.

Für die verschiedenen Domänen wurden folgende Konzepte entwickelt:

_work-in-progress_

## Initiale Knoten

![Initiale Knoten](https://raw.githubusercontent.com/Brakebein/DokuVis/master/docs/wiki/graph_initialnodes.png)

Jedes Projekt wird unter einer eigenen Domäne (bzw. Label) geführt. Das heißt, die Graphen der einzelnen Objekte liegen unabhängig von einander in der Datenbank vor. Das heißt auch, dass beim Anlegen eines neuen Projektes eine ganze Reihe Knoten angelegt wird, die immer wieder gebraucht werden, primär zur Typisierung, wie z.B. Quell- und Kommentartypen (daher auch fast ausschließlich *E55 Type*). Außerdem wird das Projekt als solches als Knoten angelegt (*E7 Activity*) und der Ersteller/erste Mitarbeiter des Projekts (*E21 Person*).

## Projekte und Unterprojekte

![Projekte und Unterprojekte](https://raw.githubusercontent.com/Brakebein/DokuVis/master/docs/wiki/graph_projekte.png)

Projekte werden als eine Aktivität (*E7 Activity*) interpretiert. Ebenso Unterprojekte, die dann Teil des Gesamtprojektes sind (*P9 consists of*). Informationen zum Projekt/Unterprojekt sind zur Zeit als *E62 String* über *P3 has note* verknüpft. Über *P15 was influenced by* wird die Zugehörigkeit einer Quelle (*E31 Document*) zum Unterprojekt abgebildet. Das trifft auch auf die Modellobjekte (*E22 Man-Made Object*) zu. Da wird allerdings noch jeweils ein "root"-Knoten angelegt, der immer jeweils das ganze Modell repräsentiert.

## Dokumente/Quellmaterial

![Datenstruktur für Quellmaterial](https://raw.githubusercontent.com/Brakebein/DokuVis/master/docs/wiki/graph_quellen.png)

Zentrales Element ist die Klasse bzw. eine Instanz der Klasse *E31 Document*, die mit all möglichen Metadaten verknüpft ist, wie z.B. Instanzen der Klassen *E55 Type* oder *E35 Title*. Das Dokument dokumentiert (*P70*) entweder ein *E36 Visual Item* im Falle von Bildern und Plänen oder ein *E33 Linguistic Item*, wenn es sich um Texte handelt. Die wiederum machen Angaben über das eigentliche, zu rekonstruierende Objekt (*E22 Man-Made Object*), welches durch das 3D-Modell repräsentiert wird. Auch Objekte, die nie existiert haben (wie bei der Rekonstruktion von Planungsentwürfen) werden zunächst über E22 abgebildet, als Verbindungsglied zwischen dem Quellmaterial und dem 3D-Modell.

Die Metadaten bzgl. der Entstehung werden über *E65 Creation Event* verknüpft, d.h. Autor (*E21 Person*, *E82 Actor Appellation*), Datierung (*E52 Time-Span*, *E61 Time Primitive*) und Entstehungsort (*E53 Place*, *E48 Place Name*). Die Verbindung zum Archiv wird über die Klasse *E84 Information Carrier* relealisiert. Bei einem Plan kann dies z.B. das Blatt Papier sein, auf dem die Zeichnung aufgetragen wurde. Dieses Stück Papier ist wiederum Teil einer Sammlung (*E78 Collection*), die einer Institution untersteht (*E40 Legal Body*).

Auch eine Quelle, primär Pläne, können durch eine 3D-Ebene repräsentiert werden und so im Raum verortet werden. Diese 3D-Ebene wird durch *E36 Visual Item* und *E73 Information Object* repräsentiert.

Die Referenz zu der eigentlichen Bilddatei wird mit der Klasse *E75 Conceptual Object Appellation* gespeichert.

## Kommentare

![Datenstruktur für Kommentare](https://raw.githubusercontent.com/Brakebein/DokuVis/master/docs/wiki/graph_kommentare.png)

Kommentare sind in erster Linie Texte. Zentraler Element ist dabei ein Knoten der Klasse *E33 Linguistic Object*. Der eigentliche Text wird in einem extra Knoten gespeichert (*E62 String*). Über *E65 Creation Event* wird die Verknüpfung zu Autor und Zeit sichergestellt. Die Beziehung *P129 is about* stellt die Verbindung zu dem Objekt her, worüber der Kommentar handelt. Dieses Schema kann man rekursiv anwenden, so dass man auch ein Kommentar zu einem Kommentar erstellen kann. Die Art des Kommentars wird über *E55 Type* festgesetzt.