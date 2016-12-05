_//TODO: vervollständigen_

Die Daten sind nach dem [CIDOC Conceptual Reference Model](http://www.cidoc-crm.org/index.html) aufgebaut, einer Ontologie im Bereich des kulturellen Erbes.

Für die verschiedenen Domänen wurden folgende Konzepte entwickelt:

_alles work-in-progress_

## Dokumente/Quellmaterial

![Datenstruktur für Quellmaterial](https://dl.dropboxusercontent.com/u/57230651/github_images/DB%20Quellen.png)

Zentrales Element ist die Klasse bzw. eine Instanz der Klasse *E31 Document*, die mit all möglichen Metadaten verknüpft ist, wie z.B. Instanzen der Klassen *E55 Type* oder *E35 Title*. Das Dokument dokumentiert (*P70*) entweder ein *E36 Visual Item* im Falle von Bildern und Plänen oder ein *E33 Linguistic Item*, wenn es sich um Texte handelt. Die wiederum machen Angaben über das eigentliche, zu rekonstruierende Objekt (*E22 Man-Made Object*), welches durch das 3D-Modell repräsentiert wird. Auch Objekte, die nie existiert haben (wie bei der Rekonstruktion von Planungsentwürfen) werden zunächst über E22 abgebildet, als Verbindungsglied zwischen dem Quellmaterial und dem 3D-Modell.

Die Metadaten bzgl. der Entstehung, d.h. Autor, Datierung und Entstehungsort, werden über *E65 Creation Event* verknüpft.