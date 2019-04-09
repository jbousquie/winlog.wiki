## 1.7  
* Log des connexions à la console d'administration  
* Intégration du log radius pour suivre les connexions Wifi Eduroam

## 1.6
* Démon ping : toutes les machines dont les IP sont collectées sont pinguées en boucle. Une information visuelle est reportée dans l'interface Winlog.  
* Numéros de version de Winlog à 2 chiffres seulement : 1.6 (stable), 1.6.a (alpha), 1.6.b (beta), 1.6.dev (dev en cours)   

## 1.5.0
* Fonctionnalité Trombinoscope : affichage optionnel des photos des utilisateurs sur survol à la souris de leur prénom, nom ou username.  
* fix : collecte des IPs des connexions en cours, en plus de la collecte sur l'initiation d'une connexion, sur  `recup_salles()`.    

## 1.4.0
* Possibilité de démarrer des machines à distance (Wake On LAN), machine par machine ou salle par salle.  
* Possibilité de démarrer/arrêter un script distant prédéfini sur les machines.  
* fix : redémarrage/arrêt d'une machine ou d'une salle.  
* fix : rechargement des machines => mise à jour de la salle d'affectation.  

## 1.3.0
* Ajout authentification LDAP _(merci à Bertrand Calonnec de l'IUT de Brest pour sa contribution)_
* Ajout recherche et affichage des groupes dans les logs du Wifi
* Mise en gras des lignes enseignant dans le log  live du Wifi