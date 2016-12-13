## Ma salle live

Un utilisateur _autorisé_ n'est ni un administrateur, ni un superviseur, mais un utilisateur appartenant au groupe de la valeur de la variable `$lib_personnel` dans le fichier de configuration générale.   
Exemple : les enseignants dans un IUT.  

Un utilisateur _autorisé_ se connectant à l'interface d'administration de Winlog se verra afficher un message d'interdiction d'accès à cette interface.  
Néanmoins un lien permettant de "voir les connexions Windows en cours dans sa salle" lui sera proposé.  

Ce lien permet alors d'afficher, après authentification, <b>uniquement</b> les connexions des utilisateurs de la salle depuis laquelle est faite la demande.  
L'utilisateur a alors aussi le droit de débloquer/bloquer l'accès Web de la salle dans laquelle il se trouve (y compris son poste).  
Si le lien est cliqué depuis une machine hors d'une des salles, un message d'interdiction est présenté.  

Cette fonctionnalité est utile pour les enseignants désirant par exemple tenir un devoir surveillé dans une salle informatique en interdisant l'accès au Web des étudiants et en vérifiant que tout le monde utilise ses identifiants.  




