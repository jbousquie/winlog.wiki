### Récupération de Winlog
Télécharger l'archive https://github.com/jbousquie/winlog/archive/master.zip et la dézipper dans le répertoire de publication Web du serveur, exemple `/var/www/html`


### Installation de la base de données
Note préalable : on utilise ici MySQL, mais n'importe quel autre SGBD peut être utilisé.   

Créer dans MySQL une base nommée `winlog` et un compte ayant tous les droits sur cette base. 
```
mysql -h host -u user -ppass winlog < winlog.sql
``` 

### Paramétrage
Copier la fichier `admin/winlog_conf_admin.php.example` en `admin/winlog_conf_admin.php` et éditer ce dernier.  
Hormis des paramètres externes (configuration CAS, par exemple), toute la configuration générale de Winlog se trouve dans cet unique fichier.  

Fichier `admin/winlog_conf_admin.php` :  

* Déclaration de l'URL de l'interface d'administration : 
```
// URL administration de Winlog
$winlog_url = "https://winlog.iut-rodez.fr/admin/";
```
On peut par exemple choisir une URL qui sera aussi exposée depuis le Web afin de pouvoir suivre l'activité depuis n'importe où.

* Déclaration de l'URL de la partie frontale : 
```
// URL serveur Winlog : URL sur laquelle les requêtes des PC clients arrivent
$server_url = "https://winlog.iut.rdz/";
```
On peut ici choisir de n'exposer cette URL que depuis le réseau des PC clients.  

* Déclaration du code partagé entre les clients et le serveur : 
```
// Code partagé entre client et serveur
$server_code = "salt"; // ne pas mettre les caractères "&" ou "=", ni la chaîne "##serverwinlog##"
```
Il s'agît d'une petite chaîne de caractères connue uniquement du serveur et de ses clients pour limiter le risque de requêtes usurpantes.  

* Déclaration du mode d'authentification : 
```
// mode d'authentification : "CAS", "simple", "LDAP"
$auth_mode = "CAS";
```
Pour l'instant, seuls les modes "simple" et "CAS" sont implémentés. Choisir initialement le mode "simple" pour vérifier le fonctionnement de Winlog après installation.  