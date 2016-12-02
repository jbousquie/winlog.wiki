# Winlog

## Installation
### Pré-requis
Un serveur Linux Web avec PHP et MySQL.  
phpMyAdmin n'est pas requis mais peut être un plus pour faciliter l'administration de la base. 

Exemple avec Apache sur une distribution Debian : 
```
apt-get install apache2 php5 mysql-server php-mysql php-pear
```

Librairies PHP requises :   
* php-ldap
```
apt-get install php-ldap
```
* php-http-request2 qui s'installe via pear
```
pear install http_request2
```
### Serveur Web
Le serveur doit être réglé pour délivré du contenu encodé en UTF-8.  
Exemple Apache : fichier `/etc/apache2/conf-enabled/charset.conf`
```
AddDefaultCharset UTF-8
```



Le serveur Winlog doit être accessible sur son port 443 en `https` depuis tous les PC Windows du parc à monitorer.  
