## Modes d'authentification

Winlog supporte deux modes d'authentification : "simple" et "CAS".  

### Fichier de configuration
Dans le fichier de configuration générale `winlog_admin_config.php`, choisissez le mode d'authentification souhaité dans la variable `$auth_mode` : 

* `"simple"`  
* `"CAS"`

```php
// mode d'authentification : "CAS", "simple", "LDAP"
$auth_mode = "CAS";
```

<br/>
### Mode simple
L'authentification `simple` est un système de paires compte/password stockées dans un fichier.  
Ce mécanisme ne devrait pas être utilisé en production. Il est néanmoins utile pour faire tous les réglages et la configuration lors de l'installation de Winlog.  

Pour activer ce mode, déclarez la valeur `"simple"` dans le fichier de configuration. 
```php
// mode d'authentification : "CAS", "simple", "LDAP"
$auth_mode = "simple";
```
Puis renommez le fichier `password.example.php` en `password.php` et éditez ce dernier.  
Déclarez ensuite manuellement chaque compte comme clé du tableau php `$passwords` et chaque mot de passe associé comme valeur de l'élément du tableau.  
```php
$passwords = array();
$passwords['user1'] = "password1";
$passwords['user2'] = "password2";
// etc...
```
Dès que le mode `simple` est activé, Winlog se charge de présenter un formulaire d'authentification avant d'accéder à l'interface d'administration.  
N'oubliez pas de déclarer au moins un des comptes comme administrateur pour accéder à l'interface d'administration.  
Dans le fichier `winlod_admin_conf.php` : 
```php
// Utilisateurs autorisés : les superviseurs peuvent tout voir, les administrateurs peuvent modifier
$administrateurs = array("user1");
```
<br/>

## Mode CAS
Winlog est une application CASsifiée.  
Pour que le mode `CAS` fonctionne, il est impératif d'installer au préalable la librairie `php-cas-client`
```
pear install  https://developer.jasig.org/cas-clients/php/current.tgz
```
référence : https://wiki.jasig.org/display/casc/phpcas+installation+guide  
note : https://wiki.jasig.org/display/CASC/phpCAS+requirements   

Déclarez ensuite le mode `CAS` dans le fichier de configuration `winlog_admin_conf.php` :  
```php
// mode d'authentification : "CAS", "simple", "LDAP"
$auth_mode = "CAS";
```
Puis éditez le fichier `libhome.php` dans lequel vous déclarez la localisation (URL) du serveur CAS à utiliser, sans écrire le nom du protocole (_https_) : 
```php
// Variables
$cas_server = 'cas.iut-rodez.fr';
$cas_path = '/cas';
$cas_port = 443;
```
**Note** : si le fichier `CAS.php` n'est pas installé dans le répertoire courant, pensez à changer le chemin dans le `include()` vers l'emplacement effectif de la librairie `CAS.php`
```php
// import phpCAS lib
include_once('/path/to/CAS.php');
```
N'oubliez pas de déclarer au moins un compte CAS comme administrateur pour pouvoir accéder à l'interface d'administration.   
Dans le fichier `winlod_admin_conf.php` : 
```php
// Utilisateurs autorisés : les superviseurs peuvent tout voir, les administrateurs peuvent modifier
$administrateurs = array("CAS_user1");
```
<br/>
### Mode LDAP
L'authentification LDAP est à venir dans Winlog, pas encore implémentée.  

