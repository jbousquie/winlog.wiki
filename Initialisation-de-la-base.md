L'étape d'initialisation consiste à procéder à une récupération initiale des listes de comptes utilisateurs, de machines et de salles (ou groupes de machines) depuis Active Directory.  

Pour ceci, une fois authentifié avec un compte administrateur, il suffit d'aller sur l'interface d'administration `https://winlog/admin/` dans la section _Gestion_ et de cliquer successivement sur les liens : 

* _Rechargement des comptes_
* _Ajout/mise à jour de machines ou de salles_

Ces deux opérations peuvent être refaites à n'importe quel moment le cas échéant ensuite, si de nouveaux comptes ou de nouvelles machines sont insérés (ou retirés de) dans Active Directory par exemple.

Le lien : 
* _Rechargement intégral des machines et des salles_ efface complètement le contenu des tables `machines` et `salles` avant de procéder à une nouvelle récupération.   

Il n'est utile qu'en cas de changement de nom (identifiant) de machines ou de salles.  
Lorsqu'il est utilisé, toutes les informations collectées sur les machines (taille disque, marque, modèle, etc) sont perdues et ne seront remises à jour qu'au cours des prochaines collectes (redémarrage des machines).