## Formulaire MACHINE

![MACHINE](http://jerome.bousquie.fr/winlog/images/MachineEnCours.png)

Le formulaire MACHINE est toujours ouvert dans un onglet séparé pour découpler son temps de réponse de l'application générale. En effet, le formulaire MACHINE essaie immédiatement de récupérer les [processus en cours](https://github.com/jbousquie/winlog/wiki/Liste-des-processus-d'une-machine-du-parc) de la machine inspectée.  

Si le PC interrogé répond à la requête, la liste des processus est affichée en bas de l'écran et les processus utilisateurs sont colorisés d'une teinte différente des processus système, ce qui permet de comprendre l'activité de l'utilisateur.  
Par ailleurs, le nom de chaque processus est un lien vers une recherche Google qui s'ouvrira dans un autre onglet afin d'arriver à déterminer à quoi le processus en question correspond.  

La liste des processus en cours est actualisée automatiquement tant que le formulaire MACHINE est ouvert à la fréquence de trois fois le délai réglé dans `winlog_admin_conf.php` pour ne pas saturer la machine distante de requêtes (ex : si délai winlog vaut 15 s, alors la liste des processus sera actualisée toutes les 45 s).  

Si vous disposez des droits requis, deux boutons s'affichent au dessus de la liste des processus, permettant d'[éteindre ou de redémarrer](https://github.com/jbousquie/winlog/wiki/Arr%C3%AAt---Reboot-d'une-machine-du-parc) la machine distante.  
Nul besoin d'attendre le résultat de cette commande (qui peut être long) si vous cliquez sur l'un de ces boutons :  vous pouvez immédiatement fermer l'onglet en cliquant sur le symbole `[X]` à côté du nom de la machine en titre.  

Le titre de la page est le nom de la machine suivi de sa salle d'appartenance entre parenthèses.  

Sous ce titre, sont présentes, dans des encadrés, les informations collectées par Winlog à chaque arrêt du système de la machine distante.  
Il arrive qu'il faille plusieurs redémarrage d'un PC pour que la GPO s'applique correctement et que le script remonte enfin ces informations. Certains cas ont été constatés de non-remontée des données à l'usage.   

Ces données sont systématiquement effacées lors d'un [rechargement intégral des machines et des salles](https://github.com/jbousquie/winlog/wiki/Initialisation-de-la-base) et ne seront alors disponibles qu'à la prochaine collecte (prochains arrêts des PC).  