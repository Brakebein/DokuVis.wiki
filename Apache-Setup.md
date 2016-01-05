Server-Konfiguration, um Verbindungen über SSL bereitzustellen und API-Aufrufe umzuleiten.

**`xampp\apache\conf\httpd.conf`**  
Folgende Zeilen auskommentieren, sofern noch nicht geschehen:
* `LoadModule proxy_module modules/mod_proxy.so`
* `LoadModule proxy_connect_module modules/mod_proxy_connect.so`
* `LoadModule proxy_html_module modules/mod_proxy_html.so`
* `LoadModule proxy_http_module modules/mod_proxy_http.so`

**`xampp\apache\conf\extra\httpd-vhosts.conf`**  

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