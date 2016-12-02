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
Pour l'instant, seuls les modes `"simple"` et `"CAS"` sont implémentés. Choisir initialement le mode "simple" pour vérifier le fonctionnement de Winlog après installation.  

* Paramètres de connexion à Active Directory : 

    * Nom du serveur Active Directory
```
// Paramètres LDAP pour Active Directory
$ldap_host = "ldap_hostname_or_ip";
$ldap_port = 389;
```
Mettre entre double-quotes le nom du serveur AD ou son adresse IP : `"mon.serveur.ad"` ou `"192.168.200.200"`.   
Ce serveur doit impérativement être accessible sur le port 389 depuis le serveur Winlog, ce qui peut être testé par un simple `telnet mon.serveur.ad 389`.

* Compte ayant accès en lecture sur AD

```
$ldap_rdn = "CN=ldapview,CN=Users,DC=iut,DC=local";
$ldap_passwd ="password";
```
Le canonical name, ou CN, ainsi que son mot de passe d'un compte ayant accès en lecture aux branches déclarées ci-dessous est saisi.  
Dans cet exemple, le compte se nom `ldapview` et est rangé dans les `Users` du domaine `iut.local`.  


* Bases de recherche AD

Deux types de recherche sont réalisés dans AD : la recherche des machines et la recherches des comptes utilisateurs.  
```
$base_salles = "OU=Salles,DC=iut,DC=local";
$base_salles_personnel = "OU=Salles Admin,DC=iut,DC=local";
...
$base_enseignants = "OU=Enseignants,DC=iut,DC=local";
$base_etudiants = "OU=Etudiants,DC=iut,DC=local";
```
Une variable `$var_whatever` est déclarée par branche de recherche aussi bien pour les machines que pour les comptes.  
Il est nécessaire d'avoir au moins une branche de recherche des comptes et une branche de recherche des machines.
  
Dans cet exemple, deux branches de recherche sont déclarées pour les machines `$base_salles` et `$base_salles_personnel`, les machines des personnels et des étudiants étant rangées dans des "salles" (_OU Salles_ ou _OU Salles Admin_).  
Deux branches de recherche sont aussi déclarées pour les comptes : `$base_enseignants` et `$base_étudiants`.

Ces variables ne sont pas requises en tant que telles. Elles ne servent qu'à rendre plus lisible la déclaration des tableaux de branches de recherche : 

* `$ldap_personnes` : tableau des branches de recherche sur les comptes.
* `$ldap_machines` : tableau des branches de recherche sur les machines.

Exemple : 
```
    // tableaux de configuration requis : $ldap_personnes et $ldap_machines, utilisés par recup_salles.php
$lib_personnel = "Enseignant";          // libellé par défaut
$ldap_personnes = array(
    array("base" => $base_enseignants, "filtre" => $filtre_enseignants, "attr" => $attr_enseignants, "type" => $lib_personnel),
    array("base" => $base_etudiants,   "filtre" => $filtre_etudiants,   "attr" => $attr_etudiants,   "type" => NULL)
);

$ldap_machines = array(
    array("base" => $base_salles, "filtre" => $filtre_salles, "attr" => $attr_salles),
    array("base" => $base_salles_personnel, "filtre" => $filtre_salles, "attr" => $attr_salles)
);
```
NOTE : le tableau `$ldap_personnes` contient une clé nommée `"type"`.  
Si `"type"` est `NULL`, les comptes récupérés de cette branche seront rangés dans Winlog dans des groupes nommés comme l'`OU` contenant chaque compte.  
Si `"type"` a une valeur (string), les comptes récupérés seront rangés dans Winlog dans un groupe nommé comme la valeur de `"type"`.  




