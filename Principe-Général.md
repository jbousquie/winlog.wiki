## Principe général
Winlog est une application Web de monitoring des connexions Windows (ouverture/fermeture de sessions Windows) de machines inscrites dans un domaine Windows géré par Active Directory.  
Winlog stocke dans une base de données les utilisateurs, les machines, les OU de AD choisis dans le paramétrage, ainsi que les connexions de ces utilisateurs sur ces machines.  


Winlog comprend deux interfaces : 
* la partie frontale (_front-end_) qui reçoit les requêtes des clients du parc de machines sur `https://winlog/`
* l'interface d'administration qui permet le suivi des connexions accessible sur `https://winlog/admin/`
<br/>
<br/>

Le principe de fonctionnement est le suivant :  
* Winlog récupère en une fois les informations sur les comptes, les machines et les OU (salles contenant les machines par exemple) depuis Active Directory. Cette opération peut être renouvelée à la demande dès que nécessaire.  
* Des scripts vbs exécutables sur n'importe quelle version de Windows sont initialement générés par Winlog.
* Ces scripts sont dès lors placés dans le gestionnaire de GPO de Active Directory pour être exécutés par les machines clientes du parc à l'ouverture de session, la fermeture de session ou arrêt du système.  
* Quand ils sont exécutés sur une machine du parc, ces scripts émettent une requête https vers le _front-end_ et Winlog met à jour la base de données en conséquence.
* L'interface d'administration permet de consulter l'état en cours des connexions et rafraîchit le rendu des données à une fréquence fixée.  

![Schéma de fonctionnement](http://wiki.bousquie.fr/Home/winlog/schemaWinlog.png?attredirects=0)