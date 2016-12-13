## Liste des connexions WIFI du jour

Bien que les connexions WIFI n'aient rien à voir avec les connexions Windows du domaine Active Directory, Winlog peut suivre les connexions WIFI en cours.  

Le principe de collecte des sessions WIFI ouvertes ressemble à celui de collecte des sessions Windows.  
En effet, quand un utilisateur se connecte au portail Web d'authentification WIFI celui va émettre une requête http vers le frontal `http://server.winlog/wifi/`.   
Le script `index.php` situé à cet emplacement se charge alors de récupérer les informations de connexion (`username`, mais aussi adresse `IP`, `user-agent`) dès que l'authentification est validée.  

### Principe
#### Formulaire de login du portail captif
Sur le formulaire d'authentification du portail captif, on ajoute la création d'un cookie stockant le `username` sous le domaine global de l'établissement (ex : `iut-rodez.fr`) juste avant l'envoi du formulaire au serveur d'authentification.   

Exemple : 
```html
...
<body>
...
 <form action="%%AUTH_POST_URL%%" method="post" onsubmit="getU();">
...
</form>
    <script>     
      var cookieName = "winlog";      // nom du cookie
      var delay = 60;                 // délai de vie en secondes
      var date = new Date();
      date.setTime(date.getTime() + (delay * 1000));
      var expires = ";expires=" + date.toGMTString();
      
      var getU = function() {
        var el_u = document.getElementById("ft_un");
        if (el_u) {
          var cookieString = cookieName + "=" + encodeURIComponent(el_u.value) + expires + ";domain=iut-rodez.fr;path=/";
          document.cookie = cookieString;
        }
      }; 
    </script>
  </body>
</html>
```

Il convient bien évidemment de faire le même traitement sur le formulaire présenté à l'utilisateur en cas d'erreur de saisie de ses identifiants.  
Vous trouverez deux exemples `login.html` et loginFailed.html` déployés sur un FortiPortal d'un firewal Fortigate ici :   
https://github.com/jbousquie/winlog/blob/master/admin/scripts_distants/wifi/login.html   
https://github.com/jbousquie/winlog/blob/master/admin/scripts_distants/wifi/loginFailed.html   
