# Contrôle de l'accés au Web

Si vous avez déployé dans votre organisation un filtrage des accès au Web avec Squid et SquidGuard, il vous est possible de contrôler l'accès de tous les PC d'une salle au Web avec Winlog.   

### Installation

Pour ceci, il vous faut au préalable installer un serveur Web/PHP sur votre machine Squid/SquidGuard et autoriser le serveur Winlog a accéder en tant que client à ce serveur Web.  

Ensuite, dans la configuration de SquidGuard, définissez des profils source `src` de liste d'adresses `iplist` en créant un fichier par salle, chacun contenant les adresses IP des machines de la salle concernée.  
Ajoutez un répertoire nommé `salles` sous la base de règles Squidguard. Exemple : `/var/lib/squidguard/db/salles/`  

exemple conf Squidguard : chaque fichier d'adresse IP de salle est créé dans le répertoire `/var/lib/squidguard/salles/`
```
# définition des profils
src a102   { iplist   salles/a102 }
src a103   { iplist   salles/a103 }
src a200   { iplist   salles/a200 }
src a201   { iplist   salles/a201 }
src a203   { iplist   salles/a203 }
src a205   { iplist   salles/a205 }
src a206   { iplist   salles/a206 }
src a300   { iplist   salles/a300 }
src a304   { iplist   salles/a304 }
src a306   { iplist   salles/a306 }
src b501   { iplist   salles/b501 }
```
Puis définissez une ACL Squidguard par source : 
```
acl {
        a102    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a103    { pass none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a200    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a201    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a203    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a205    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a206    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a300    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        a304    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
        b501    { pass cache none
                  redirect http://cache.iut-rodez.fr/warnings/ferme.php?ip=%a&src=%s&tgt=%t&url=%u }
}
```
ceci, évidemment, indépendamment d'autres ACL de filtrage sur les destinations par exemple.

Récupérez ensuite les fichiers `bloque_salle.php`, `bloque_salle.sh`, `debloque_salle.php`, `debloque_salle.sh`, `salles.conf`, `ferme.php` et `salles_bloquees.php` depuis https://github.com/jbousquie/winlog/tree/master/admin/scripts_distants/squid .  
Déposez les dans votre répertoire de publication du serveur Web de Squid, par exemple `/var/www/`.  
Créez un répertoire `/var/www/rep_salles/` accessible par Apache en lecture et par `root` en écriture. La liste des salles bloquées sera maintenue dans ce répertoire.   
Déplacez les deux scripts en shell `bloque_salle.sh` et `debloque_salle.sh` dans `/usr/local/bin/` et rendez les executables par le compte `root`.  

Modifiez le fichiers `salles.conf` en mettant vos identifiants de salles dans la clé du tableau et vos noms de fichiers de salles en valeurs du tableau :  
```php
<?php
$salle["a102"] = "a102";
$salle["a103"] = "a103";
$salle["a104"] = "a104";
$salle["a105"] = "a105";
$salle["a200"] = "a200";
$salle["Id_salle"] = "nom_fichier_salle_contenant_les_IP";
...
?>
```
Dans le fichier de configuration de Winlog `winlog_admin_conf.php`, définissez les URL des scripts `bloque_salle.php`, `debloque_salle.php` et `salles_bloquees.php` : 
```php
// Blocage Web des salles :
$url_bloque = "http://cache.iut-rodez.fr/salles/bloque_salle.php";
$url_debloque = "http://cache.iut-rodez.fr/salles/debloque_salle.php";
$url_salles_bloquees = "http://cache.iut-rodez.fr/salles/salles_bloquees.php";
```
<br/>

### Principe de fonctionnement
Quand un utilisateur autorisé clique sur un lien _bloque_ ou _debloque_ dans Winlog, le serveur Winlog émet une requête http contenant le nom de la salle à bloquer/débloquer vers l'URL `bloque.php` ou `debloque.php` correspondante sur le serveur Squid/Squidguard.  

Le script `(de)bloque.php` récupère l'identifiant de la salle, puis le nom du fichier correspondant dans `salles.conf` et exécute le script shell `(de)bloque.sh` avec ce nom de fichier en paramètre.  

Le script shell `(de)bloque.sh` copie (ou supprime) le fichier de liste d'adresse IP demandé du répertoire `salles` dans le répertoire de la base de filtre de SquidGuard `db/salles` et demande le rechargement de la configuration de Squid pour que la nouvelle base soit prise en compte.  
Il met aussi à jour le répertoire `rep_salles` dans lequel Winlog vient régulièrement s'informer des noms des salles bloquées.  

![blocage Web](http://jerome.bousquie.fr/winlog/images/ConnexionsEnCours.png)