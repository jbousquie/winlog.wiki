![trombinoscope](http://jerome.bousquie.fr/winlog/images/Trombino.png)   


Cette fonctionnalité permet d'afficher la photo de l'utilisateur chaque fois que le pointeur de la souris passe sur une zone _nom_, _prénom_ ou _username_.  
Pour activer cette fonctionnalité, il suffit de donner dans le fichier de configuration `winlog_admin_conf.php` l'URL du répertoire distant (pas forcément sur le serveur Winlog) contenant les fichiers de photos des utilisateurs.  

```php
// Trombinoscope : url du répertoire contenant les fichiers images des utilisateurs
// Laisser une chaîne vide si pas de trombinoscope disponible : 
// $trombino_url = "";
$trombino_url = "http://lamp.iut-rodez.fr/trombi/photos/2018/";
// image par défaut si pas de photo de l'utilisateur
$trombino_defaut_url = "http://lamp.iut-rodez.fr/trombi/vr_tn_IUT_Rodez.jpg";
// extension fichier image : le fichier image est de la forme username.extension
$trombino_extension_fichier = ".jpg";

```
Chaque fichier de photo d'un utilisateur doit être nommé par comme le `username` de cet utilisateur et suffixé par une extension (qui peut être vide).  
Exemple : le fichier photo de l'utilisateur _jeandupont566_ sera _jeandupont566.jpg_.  
Si le fichier photo de l'utilisateur est introuvable, alors l'image située à l'URL `$trombino_defaut_url` s'affichera à la place. Il convient donc de faire en sorte que cette image par défaut existe bien.  