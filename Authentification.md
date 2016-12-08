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


### 
L'aut