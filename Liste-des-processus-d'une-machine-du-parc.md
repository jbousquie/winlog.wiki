## Liste des processus d'une machine

Afin de pouvoir afficher les processus en cours d'une machine du parc, Winlog doit interroger un serveur Windows dans le domaine AD.  
Sur ce serveur Windows, un serveur Web + PHP (ex : Apache 2.2) est installé.  

On déploie alors les scripts suivants du répertoire `admin/scripts_distants/windows_server` dans le répertoire de publication du serveur Web (ex : htdocs sur Apache) sur le serveur Windows :  

* `code.php`
* `lib.php`
* `teask.php`

