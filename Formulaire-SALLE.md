## Formulaire SALLE

![SALLE](http://jerome.bousquie.fr/winlog/images/SalleEnCours.png)

Si un fichier de [plan de salle a été créé](https://github.com/jbousquie/winlog/wiki/Plans-des-salles) pour cette salle, le formulaire SALLE représente l'ensemble des machines déclarées et disposées comme défini dans le fichier.  
La position des machines, des portes, la perspective et l'orientation du plan sont décidées arbitrairement par la personne qui a réalisée le paramétrage du fichier de plan. Il n'y a donc pas de règle de représentation imposée par Winlog.  

Seules les machines déclarées dans le fichier du plan sont représentées, même si la salle (ou groupe de machines) d'affectation dans Active Directory contient plus de machines que celles du plan.  

Chacune des machines représentées se voit affectée un code couleur correspondant aux seuils de nombre de jours de non-utilisation (pas de connexion), soit par défaut : 

- jaune : pour 10 jours au moins sans connexion,
- orange : pour 20 jours au moins sans connexion,
- rouge : à partir de 30 jours sans connexion.  
- vert : si une machine a répondu récemment au ping _(optionnel, voir ["Démon ping"](https://github.com/jbousquie/winlog/wiki/D%C3%A9mon-Ping))_.

Cette information permet de détecter rapidement si des machines ne sont pas utilisées pour une raison ou une autre (système HS, réseau débranché, souris manquante ...) en l'absence de remontée des utilisateurs.  

Note: si toutes les machines d'une salle ne sont pas déclarées dans le plan, on peut avoir une couleur différente sur la [page générale des connexions en cours](https://github.com/jbousquie/winlog/wiki/Suivi-des-connexions-en-cours) et sur la page du plan, simplement parce qu'une machine non représentée dans le plan mais pourtant affectée dans cette salle pourrait n'être pas utilisée depuis un temps suffisamment long.  

Les machines ayant des connexions en cours sont représentées en bleu avec le nom de l'utilisateur connecté.  
L'adresse IP de la machine s'affiche une fois qu'elle a été collectée, lors d'une première connexion par exemple. Cette information est perdue, jusqu'à la prochaine collecte, si on procède à un [rechargement intégral](https://github.com/jbousquie/winlog/wiki/Initialisation-de-la-base) des machines et des salles.  

Le nom de chaque machine est un lien vers le [formulaire de la machine](https://github.com/jbousquie/winlog/wiki/Formulaire-MACHINE).  

Les utilisateurs autorisées disposent de deux boutons leur permettant soit d'éteindre, soit de [redémarrer toutes les machines de la salle](https://github.com/jbousquie/winlog/wiki/Arr%C3%AAt---Reboot-d'une-machine-du-parc) si la fonctionnalité est implémentée dans votre déploiement de Winlog.  
Ceci n'éteint ou ne redémarre que les machines du plan et pas toutes les machines de la salle, si la salle (groupe AD) contient plus de machines que celles représentées dans le plan.  

Éteindre ou rebooter toute une salle peut prendre un certain temps et le résultat de la commande peut induire un délai non négligeable dans le navigateur si on souhaite, par exemple, revenir au menu général. Il est donc conseillé dans ce cas d'ouvrir la page du plan d'une salle dans un onglet séparé, de cliquer sur le bouton "éteindre" ou "reboot", puis simplement de fermer aussitôt l'onglet sans attendre le résultat, l'ordre étant tout de même transmis aux machines.  



