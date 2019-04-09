## Liste des connexions WIFI du jour

Bien que les connexions WIFI n'aient rien à voir avec les connexions Windows du domaine Active Directory, Winlog peut suivre les connexions WIFI en cours.  

### Principe pour une utilisation avec un portail captif
Le principe de collecte des sessions WIFI ouvertes ressemble à celui de collecte des sessions Windows.  
En effet, quand un utilisateur se connecte au portail Web d'authentification WIFI celui va émettre une requête POST http vers le frontal `http://server.winlog/wifi/`.   
Le script `index.php` situé à cet emplacement se charge alors de récupérer les informations de connexion (`username`, mais aussi adresse `IP`, `user-agent`) dès que l'authentification est validée.  

#### Formulaire de login du portail captif
Sur le formulaire d'authentification du portail captif, on ajoute la création d'un cookie stockant le `username` sous le domaine global de l'établissement (ex : `iut-rodez.fr`) juste avant l'envoi du formulaire au serveur d'authentification.   
Ce cookie a une durée de vie très courte (1 minute) et est détruit à chaque passage sur la page.  

Exemple : 
```html
...
<body>
...
 <form action="%%AUTH_POST_URL%%" method="post" onsubmit="getU();">
...
</form>
    <script>     
      var cookieName = "winlog";      // nom du cookie
      var delay = 60;                 // délai de vie en secondes
      var date = new Date();
      date.setTime(date.getTime() + (delay * 1000));
      var expires = ";expires=" + date.toGMTString();
      
      var getU = function() {
        var el_u = document.getElementById("ft_un");
        if (el_u) {
          var cookieString = cookieName + "=" + encodeURIComponent(el_u.value) + expires + ";domain=iut-rodez.fr;path=/";
          document.cookie = cookieString;
        }
      }; 
    </script>
  </body>
</html>
```

Il convient bien évidemment de faire le même traitement sur le formulaire présenté à l'utilisateur en cas d'erreur de saisie de ses identifiants.  
Vous trouverez deux exemples `login.html` et loginFailed.html` déployés sur un FortiPortal d'un firewal Fortigate ici :   
https://github.com/jbousquie/winlog/blob/master/admin/scripts_distants/wifi/login.html   
https://github.com/jbousquie/winlog/blob/master/admin/scripts_distants/wifi/loginFailed.html   

Dès que l'authentification est réussie l'utilisateur est redirigé vers une page Web de notification qui lui donne des informations sur les usages du WIFI dans l'établissement.   
C'est cette page qui réalise alors la requête vers Winlog à partir du `username` lu dans le cookie.   

#### Page de notification de connexion au WIFI
La page peut être placée sur n'importe quel autre serveur Web de l'établissement. La seule contrainte est qu'elle soit livrée sous un nom de domaine général identique à celui d'où était livrée la page de login du portail captif.  
Ce serveur doit bien sûr pouvoir atteindre le serveur Winlog sur son port 80 ou 443.  
Exemple :  
* portail captif : `https://portail.iut-rodez.fr/`  
* page de notification : `http://warning.iut-rodez.fr/`  

La page de notification est un script php qui fait ceci : 
* récupération du `username` depuis le cookie accessible depuis tout le domaine,
* suppression immédiate du cookie,
* récupération de l'adresse IP et du user-agent du client connecté
* envoi d'une requête http avec ces données à Winlog
* affichage d'un texte de validation de l'authentification et d'information sur les usages du Wifi à l'utilisateur.  

L'exemple de script à déployer sur le serveur délivrant cette page est disponible ici : https://github.com/jbousquie/winlog/blob/master/admin/scripts_distants/wifi/index.php    
Saisissez simplement les valeurs relatives à votre déploiement dans ces variables en début de script :  
```php
// domaine établissement
$domain = "iut-rodez.fr";
// url du serveur winlog
$url_winlog = "http://winlog.iut.rdz/wifi/";
```

#### Serveur Winlog
Le serveur Winlog est par défaut prêt à recevoir les requêtes et les stocker dans la base.  
Vous devez néanmoins autoriser l'adresse IP du serveur Web présentant la page de notification (variable `$portal_message_ip`), qui se comporte alors comme un client Web du point du vue de Winlog.  
Dans `admin/winlog_admin_conf.php` :  
```php
// WIFI
// adresse IP du serveur émettant la requête de log Wifi
// $portal_message_ip est l'adresse du serveur présentant le message d'accueil du portail captif d'authentification Wifi
// $radius_server_ip est l'adresse du serveur radius utilisé par Eduroam
// Mettre une chaîne vide si le serveur concerné est absent
$portal_message_ip = "192.168.100.64";
$radius_server_ip = "";
```
### EDUROAM / Radius
Winlog peut aussi, depuis la version 1.7, collecter les connexions EDUROAM depuis un serveur Freeradius.  
Pour ceci, il convient de placer dans le répertoire `/root` du serveur Radius un script bash de collecte des connexions à partir du fichier de log de Freeradius.  
Ce script nommé `radius_notify_winlog.sh` est disponible dans le répertoire admin/scripts_distants de l'application Winlog. Ne pas oublier de le rendre exécutable : 
```bash
$ chmod +x radius_notify_winlog.sh
```
Et d'ajouter une programmation, par exemple toutes les 3 minutes, du lancement de ce script dans la crontab de root : 
```bash
$ crontab -e

# m h  dom mon dow   command
*/3 * * * *  /root/radius_notify_winlog.sh
```
Enfin, déclarer l'adresse IP du serveur Radius dans la variable `$radius_server_ip` : 
```php
// WIFI
// adresse IP du serveur émettant la requête de log Wifi
// $portal_message_ip est l'adresse du serveur présentant le message d'accueil du portail captif d'authentification Wifi
// $radius_server_ip est l'adresse du serveur radius utilisé par Eduroam
// Mettre une chaîne vide si le serveur concerné est absent
$portal_message_ip = "192.168.100.64";
$radius_server_ip = "192.168.100.67";
```
NOTE : ce script bash utilise wget qui est normalement fourni avec la distribution Linux.  
Il faut éditer ce script et saisir l'URL de collecte des connexions Wifi sur le serveur Winlog.
```bash
$ nano radius_notify_winlog.sh

winlogURL=http://winlog.iut.rdz/wifi/index.php
```