Damit alles läuft, muss der Server entsprechend konfiguriert werden.

###php.ini
Pfad: `xampp\php\php.ini`  
Da es sich bei den 3D-Modellen üblicherweise um recht große Dateien handelt, sollten folgende Variablen neu gesetzt werden (am besten mit der Suchfunktion des Texteditors aufspüren):
* **memory_limit=-1** - Maximum amount of time each script may spend parsing request data (default: 128M)
* **post_max_size=2000M** - Maximum size of POST data that PHP will accept (default: 8M)
* **upload_max_filesize=2000M** - Maximum allowed size for uploaded files (default: 2M)