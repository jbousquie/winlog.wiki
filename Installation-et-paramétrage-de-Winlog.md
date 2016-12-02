### Récupération de Winlog
Télécharger l'archive https://github.com/jbousquie/winlog/archive/master.zip et la dézipper dans le répertoire de publication Web du serveur, exemple `/var/www/html`


### Installation de la base de données
Note préalable : on utilise ici MySQL, mais n'importe quel autre SGBD peut être utilisé.   

Dans MySQL, créez une base nommée `winlog` et un compte ayant tous les droits sur cette base. 
```
mysql -h host -u user -ppass winlog < winlog.sql
``` 

### Paramétrage


### Installation sous FreeBSD avec php-fpm et Nginx

On met à jour avant de commencer
```pkg update && pkg upgrade```

Editer la configuration de nginx 
```nano /usr/local/etc/nginx/site-enabled/winlog.igh.cnrs.fr.conf```

Coller la config
```server {
listen 80;
server_name www4.igh.cnrs.fr;
index index.php index.html;
root   /usr/local/www/www4.igh.cnrs.fr;
location / {
        index  index.php index.html index.htm;
        }
location ~ \.php$ {
        include fastcgi_params;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
}```
