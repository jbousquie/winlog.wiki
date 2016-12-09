## Paramétrage des plans des salles

![Plan d'une salle] (http://jerome.bousquie.fr/winlog/images/SalleEnCours.png)

### Fichiers salles
Pour que le plan d'une salle soit accessible depuis l'interface de surveillance des connexions en cours, vous devez créer un fichier portant le nom de la salle `nomSalle.php`.  
Ce fichier doit être placé dans le répertoire `admin/salles`.  
Dès qu'un fichier `nomSalle.php` existe dans le répertoire `admin/salles`, un lien vers le plan de salle apparaît sur le nom de la salle dans l'interface de surveillance des connexions en cours.  

### Contenu du fichier
Le fichier `nomSalle.php` doit contenir un ensemble d'éléments de tableaux php, ayant tous comme clé la valeur `"nomSalle"` :  

* `$orix_salle["nomSalle"]` et `$oriy_salle["nomSalle"]` sont les coordonnées x et y (en pixels) du côté supérieur gauche du grand rectangle beige représentant le fond de la salle. L'origine (0,0) est placée dans le coin supérieur gauche de la fenêtre du navigateur, x représente la largeur, y la hauteur.  
* `$largeur_salle["nomSalle"]` et `$hauteur_salle["nomSalle"]` sont la largeur et la hauteur en pixels du grand rectangle beige représentant le fond de la salle.  

