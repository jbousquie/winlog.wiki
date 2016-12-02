### Récupération de Winlog
Télécharger l'archive https://github.com/jbousquie/winlog/archive/master.zip et la dézipper dans le répertoire de publication Web du serveur, exemple `/var/www/html`


### Installation de la base de données
Note préalable : on utilise ici MySQL, mais n'importe quel autre SGBD peut être utilisé.   

Dans MySQL, créez une base nommée `winlog` et un compte ayant tous les droits sur cette base. 
```
mysql -h host -u user -ppass winlog < winlog.sql
``` 

### Paramétrage

 ### Paramétrage sous FreeBSD avec php-fpm et Nginx
 
Editer la configuration de nginx 
```
nano /usr/local/etc/nginx/site-enabled/winlog.mondomaine.fr.conf
```
 
Coller la config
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
``
