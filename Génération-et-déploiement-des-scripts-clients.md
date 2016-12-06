## Génération des scripts VBS  

Dans le menu principal de la console d'administration, cliquer sur le lien "Génération des fichiers VBS".  

Trois fichiers VBScript peuvent être générés :  
* logon.vbs : ce script est exécuté à l'ouverture de la session Windows. Il crée une ligne de connexion dans la base Winlog.  
* logout.vbs : ce script est exécuté à la fermeture de la session Windows. Il met à jour la ligne de connexion ouverte dans la base.  
* matos.vbs : ce script est exécuté à l'arrêt du système. Il remonte des informations relative au système et au matériel du PC dans la base.  