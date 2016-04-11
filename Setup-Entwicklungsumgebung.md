Um die Applikation lokal laufen lassen und weiterentwickeln zu können, werden folgende Tools benötigt und müssen entsprechende Einstellungen vorgenommen werden.

## Zu installierende Tools

### Serverseitige Programme

* [XAMPP](## XAMPP) (Apache-Distribution mit MySQL und PHP
* [Neo4j](## Neo4j) (Graphdatenbank)
* [ImageMagick](## ImageMagick) (Bildbearbeitung über Kommandozeile)
* [Ghostscript](## Ghostscript) (zum Aufteilen von Pdf-Dokumenten in einzelne Seiten)
* [Tesseract](## Tesseract) (Texterkennung)
* [PDFtk Server](## PDFtk Server) Server (zum Zusammenführen von Pdf-Dokumenten)
* [Swish-e](## Swish-e) (Indizierung von Texten)
* [OpenCTM](## OpenCTM) (Kompression von 3D-Daten)

Weitere Instruktionen

## XAMPP
Bei mir aktuell installierte PHP Version 5.5.30

[Download](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.5.30/)

## Neo4j
Aktuelle Version: Neo4j 2.3.3

[Download](http://neo4j.com/download/other-releases/) (am besten die Zip-Version, die dann über die `Neo4j.bat` ausgeführt wird)

In der `conf/neo4j-server.properties` kann das Verzeichnis für die Datenbank geändert werden: `org.neo4j.server.database.location=data/dokuvis.db`

Beim ersten Starten der Datenbank muss im Browser (`localhost:7474/browser`) das Passwort gesetzt werden.

## ImageMagick
Bei mir installierte Version: 6.9.2-4-Q16-x64 (dürfte aber eigentlich egal sein, welche Version)

[Download](http://www.imagemagick.org/script/binary-releases.php#windows) (soweit ich weiß, sollte es eine dll-Version sein und nicht static)

## Ghostscript
[Download](http://ghostscript.com/download/gsdnld.html)

## Tesseract
[Download](https://github.com/tesseract-ocr/tesseract/wiki)

Wichtig sind auch die Trainingsdaten für die verschiedenen Sprachen.

## PDFtk Server
Wird aktuell nicht verwendet. Muss ich prüfen, ob das nicht wieder ganz weg kann.

[Download](https://www.pdflabs.com/tools/pdftk-server/)

## Swish-e
Wird aktuell verwendet, wird aber offenbar nicht mehr weiterentwickelt. Was hat [Apache Solr](http://lucene.apache.org/solr/) zu bieten? Wie funktioniert es?

[Download](http://swish-e.org/download/index.html)

## OpenCTM
[Download](http://openctm.sourceforge.net/?page=download)