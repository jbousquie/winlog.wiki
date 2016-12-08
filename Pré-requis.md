## Platerforme et pré-requis
Un serveur Linux Web avec PHP et MySQL.  
phpMyAdmin n'est pas requis mais peut être un plus pour faciliter l'administration de la base. 

Exemple avec Apache 2.4.10 sur une distribution Debian : 
```
apt-get install apache2 php libapache2-mod-php mysql-server php-mysql php-pear
```

Librairies PHP requises :   
* php-ldap
```
apt-get install php-ldap
```
* php-http-request2 qui s'installe via pear, pour le client Web optionnel _([cf bas de page](https://github.com/jbousquie/winlog/wiki/Pr%C3%A9-requis#client-web-optionnel))_
```
pear install http_request2
```
### Serveur Winlog

#### Serveur Web
Le serveur doit être réglé pour délivré du contenu encodé en UTF-8.  
Exemple Apache : fichier `/etc/apache2/conf-enabled/charset.conf`
```
AddDefaultCharset UTF-8
```
Le serveur Winlog doit être accessible directement (sans passer par un proxy intermédiaire) sur son port 443 en `https` depuis tous les PC Windows du parc à monitorer.  
Le certificat peut être auto-signé.  
**Note importante** : Votre serveur Web peut avoir par défaut des versions des librairies SSL/TLS bien plus récentes que celles des anciens Windows (Windows XP, Vista) si vous devez encore en monitorer. Il vous faudra alors faire le choix soit d'installer les anciennes versions de SSL sur votre serveur Web, soit de ne pas chiffrer le trafic entre les PC et Winlog (non recommandé).  


**Exemple avec Apache 2.4** **:**    
fichier `/etc/apache2/sites-enabled/default-ssl.conf`
```
<IfModule mod_ssl.c>
        <VirtualHost _default_:443>
                ServerAdmin webmaster@localhost

                DocumentRoot /var/www/html
                SSLEngine on
                SSLCertificateFile      /etc/ssl/certs/ssl-cert-snakeoil.pem
                SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
               
                <FilesMatch "\.(cgi|shtml|phtml|php)$">
                                SSLOptions +StdEnvVars
                </FilesMatch>
                <Directory /usr/lib/cgi-bin>
                                SSLOptions +StdEnvVars
                </Directory>

                BrowserMatch "MSIE [2-6]" \
                                nokeepalive ssl-unclean-shutdown \
                                downgrade-1.0 force-response-1.0
        </VirtualHost>
</IfModule>
```

**Autre exemple, avec FreeBSD avec php-fpm et Nginx**

On met à jour avant de commencer :   
```pkg update && pkg upgrade```

Editer la configuration de nginx   
```
nano /usr/local/etc/nginx/site-enabled/winlog.mondomaine.fr.conf
```

Coller la configuration :  
```
server {
listen 80;
server_name winlog.mondomaine.fr;
index index.php index.html;
location ~ \.php$ {
         fastcgi_pass   127.0.0.1:9000;
         fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
         }
}
}
```

<br/>
<br/>
#### Accès LDAP
Le serveur doit avoir un accès au serveur Active Directory sur son port 389.

<br/>
<br/>
#### Client Web (optionnel)
Le serveur Winlog se comporte comme client Web pour le blocage de l'accès au Web ou pour le start/reboot des PC monitorés .  
Cette fonctionnalité est optionnelle.  
Elle requiert, si on souhaite l'activer, de disposer : 
* d'un serveur Windows sur le domaine sur lequel on installera un Apache+PHP local pour le start/reboot/liste des processus des machines,
* d'un serveur Squid/SquidGuard filtrant l'accès Web du parc, sur lequel on installera aussi un serveur Apache+PHP local pour le blocage de l'accès Web.

On peut bien sûr choisir de ne déployer qu'une des deux fonctionnalités, ou même aucune.    
Si on choisit l'une ou l'autre, ou les deux, il faudra donner des accès sur le port ad hoc de chacun des serveurs Web (celui sur le serveur Windows et celui sur le serveur Squid/SquidGuard) au serveur Winlog qui se comportera comme un client Web.  
