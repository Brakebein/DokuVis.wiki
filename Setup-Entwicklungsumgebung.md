Um die Applikation lokal laufen lassen und weiterentwickeln zu können, werden folgende Tools benötigt und müssen entsprechende Einstellungen vorgenommen werden.

## Zu installierende Tools

### Serverseitige Programme
* [XAMPP](#xampp) (Apache-Distribution mit MySQL und PHP
* [Node.js](#nodejs) (serverseitiges JavaScript)
* [Neo4j](#neo4j) (Graphdatenbank)
* [ImageMagick](#imagemagick) (Bildbearbeitung über Kommandozeile)
* [Ghostscript](#ghostscript) (zum Aufteilen von Pdf-Dokumenten in einzelne Seiten)
* [Tesseract](#tesseract) (Texterkennung)
* [PDFtk Server](#pdftk-server) Server (zum Zusammenführen von Pdf-Dokumenten)
* [Swish-e](#swish-e) (Indizierung von Texten)
* [OpenCTM](#openctm) (Kompression von 3D-Daten)

### Versionskontrolle
* [Git](#git) (version control system)
* [TortoiseGit](#tortoisegit) (GUI für Git)

### Node/Bower components
Nach der Installation von [Node.js](#nodejs) steht auch der Node Package Manager `npm` zur Verfügung. Nun können all die Module und Komponenten nachgeladen werden, die nicht mit im Repository gespeichert werden.

Im Projekt-Root-Ordner folgende Befehle in der Kommandozeile ausführen:
* `npm install -g bower` - [package manager for the web](http://bower.io/)
* `bower install` - installiert alle Bower components, die in `bower.json` als Abhängigkeiten aufgelistet sind
* `npm install -g grunt-cli` - [JavaScript Task Runner](http://gruntjs.com/)
* `npm install` - installiert alle node modules, die in `package.json` aufgeführt sind

Um neue bower Komponenten zu installieren:
* `bower install <package> --save` - lädt das package herunter und fügt es als Abhängigkeit in `bower.json` hinzu
* `grunt wiredep` - injiziert die .js oder .css-Dateien in die `index.html`

Außerdem die Node-Module im `api`-Ordner (`cd api`) nachinstallieren:
* `npm install` um die Abhängigkeiten (node_modules) nachzuinstallieren
* `node server.js` um die Server-API zu starten

Damit die Konsole nicht blockiert wird, empfiehlt es sich, einen Process Manager für Node.js zu installieren:
* `npm install -g pm2` - [process manager for Node.js](http://pm2.keymetrics.io/)
* `pm2 start server.js` - startet die Server-API
* `pm2 restart server`
* `pm2 delete server`

`pm2` ist allerdings eher für den Produktionseinsatz gedacht, weshalb Konsolenausgaben auch nicht in die Konsole geschrieben werden, was bei der Entwicklung hilfreich ist, sondern in Log-Dateien.

---

## XAMPP
Bei mir aktuell installierte PHP Version 5.5.30

[Download](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.5.30/)

Damit alles läuft, muss der Server entsprechend konfiguriert werden.

###php.ini
**`xampp\php\php.ini`**  
Da es sich bei den 3D-Modellen üblicherweise um recht große Dateien handelt, sollten folgende Variablen neu gesetzt werden (am besten mit der Suchfunktion des Texteditors aufspüren):
* **`memory_limit=-1`** - Maximum amount of memory a script may consume (default: 128M)
* **`post_max_size=2000M`** - Maximum size of POST data that PHP will accept (default: 8M)
* **`upload_max_filesize=2000M`** - Maximum allowed size for uploaded files (default: 2M)

_In Zukunft soll aber alles über node.js laufen._

###Apache
Server-Konfiguration, um Verbindungen über SSL bereitzustellen und API-Aufrufe umzuleiten.

**`xampp\apache\conf\httpd.conf`**  
Folgende Zeilen auskommentieren, sofern noch nicht geschehen:
* `LoadModule proxy_module modules/mod_proxy.so`
* `LoadModule proxy_connect_module modules/mod_proxy_connect.so`
* `LoadModule proxy_html_module modules/mod_proxy_html.so`
* `LoadModule proxy_http_module modules/mod_proxy_http.so`

**`xampp\apache\conf\extra\httpd-vhosts.conf`**  
```xml
<VirtualHost *:80>
	DocumentRoot "C:/xampp/htdocs"
	ServerName localhost
</VirtualHost>

<VirtualHost *:443>
	DocumentRoot "C:/xampp/htdocs/DokuVis"
	ServerName dokuvis.local
	
	SSLEngine on
	SSLCertificateFile "conf/ssl.crt/server.crt"
	SSLCertificateKeyFile "conf/ssl.key/server.key"

	<Directory "C:/xampp/htdocs/DokuVis">
		AllowOverride All
		Order allow,deny
		allow from all
	</Directory>
	
	ProxyPass /api/ http://localhost:3000/
	ProxyPassReverse /api/ http://localhost:3000/

</VirtualHost>
```

Außerdem muss in der `hosts`-Datei (`C:\Windows\System32\drivers\etc`) die Zeile `127.0.0.1 dokuvis.local` eingefügt werden (gegebenenfalls Editor als Administrator ausführen).

Die Seite sollte dann über `https:\\dokuvis.local` erreichbar sein.

### MySQL Setup
_// TODO_

## Node.js
In Zukunft sollen alle Datenbankabfragen und serverseitigen Prozesse hierüber laufen.

[Download](https://nodejs.org/en/download/)

Weitere Instruktionen zu Node.js, `npm` und `bower` [hier](#nodebower-components)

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

In der `data/default_swish.config` müssen die Pfade angepasst werden zu den Stopwords etc.

## OpenCTM
[Download](http://openctm.sourceforge.net/?page=download)

## Git
[Download](https://git-scm.com/downloads)

## TortoiseGit
[Download](https://tortoisegit.org/download/)

TortoiseGit ist nur eins von vielen GUI Clients. Eine Übersicht über weitere gibt es [hier](https://git-scm.com/downloads/guis).