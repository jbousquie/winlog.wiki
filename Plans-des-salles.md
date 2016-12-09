## Paramétrage des plans des salles

![Plan d'une salle] (http://jerome.bousquie.fr/winlog/images/SalleEnCours.png)

### Fichiers salles
Pour que le plan d'une salle soit accessible depuis l'interface de surveillance des connexions en cours, vous devez créer un fichier portant le nom de la salle `nomSalle.php`.  
Ce fichier doit être placé dans le répertoire `admin/salles`.  
Dès qu'un fichier `nomSalle.php` existe dans le répertoire `admin/salles`, un lien vers le plan de salle apparaît sur le nom de la salle dans l'interface de surveillance des connexions en cours.  

### Contenu du fichier
Le fichier `nomSalle.php` doit contenir un ensemble d'éléments de tableaux php, ayant tous comme clé la valeur `"nomSalle"` :  

#### Fond du plan
* `$orix_salle["nomSalle"]` et `$oriy_salle["nomSalle"]` sont les coordonnées x et y (en pixels) du côté supérieur gauche du grand rectangle beige représentant le fond de la salle. L'origine (0,0) est placée dans le coin supérieur gauche de la fenêtre du navigateur, x représente la largeur, y la hauteur.  
* `$largeur_salle["nomSalle"]` et `$hauteur_salle["nomSalle"]` sont la largeur et la hauteur en pixels du grand rectangle beige représentant le fond de la salle.  

Le fond de la salle est alors dessiné.  
Il faut maintenant définir et placer les machines et les portes.  
Rien n'oblige à ce qu'un plan soit orienté d'une façon ou d'une autre, ou même qu'il représente une vue de dessus d'une salle. Il peut représenter une vue en coupe d'un bâtiment entier dans lequel chaque ligne de machines correspondent à un étage par exemple. C'est donc à vous de décider ce que vous voulez représenter et comment le faire.  

#### Contenu général du plan
Pour faciliter la mise au point du placement des rangées de machines dans le plan, on définit en premier lieu des coordonnées d'origine de tout ce qui sera placé dans la salle.  
Ces coordonnées (x, y) sont exprimées à partir du coin supérieur gauche **du fond du plan** (et pas du coin supérieur de la fenêtre du navigateur).  
Exemple : une origine (20, 10) permettra de commencer à placer tout le contenu (les rangées de machines) à partir de 20 pixels à gauche du coin supérieur gauche du fond et à partir de 10 pixels plus bas.  
Si vos machines vous semblent mal placées ensuite (trop haut, trop à droite, etc), changez juste les valeurs de l'origine et tout le contenu du plan sera déplacé sur son fond. Voyez ceci comme un calque.  

* `$orix["nomSalle"]` et `$oriy["nomSalle"]` sont les coordonnées d'origine du **contenu** du plan exprimées en pixel depuis le coin supérieur gauche du **fond du plan**.  

#### Rangées de machines
On définit en premier lieu une taille du rectangle représentant chaque machine en pixels avec les variables : 

* `$largeur["nomSalle"]` et `$hauteur["nomSalle"]`  
et on définit la taille de la police des caractères qui seront écrit dans ces rectangles avec `$police["nomSalle"]`.   
 