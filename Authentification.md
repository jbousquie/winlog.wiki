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


### simple
L'authentification `simple` est un système de paires compte/password stockées dans un fichier.  
Ce mécanisme ne devrait pas être utilisé en production. Il est néanmoins utile pour faire tous les réglages et la configuration lors de l'installation de Winlog.  
```php
// mode d'authentification : "CAS", "simple", "LDAP"
$auth_mode = "simple";
```

