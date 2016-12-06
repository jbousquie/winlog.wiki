##Suivi en direct des accès à la black-list SquidGuard

Si vous avez déployé dans votre organisation un filtrage des accès au Web avec Squid et SquidGuard, il vous est possible de suivre dans Winlog en temps réel qui est bloqué par SquidGuard.  

Pour ceci, vous devez configurer SquidGuard afin qu'il redirige un accès filtré vers une page Web que nous nommerons dans cet exemple `interdit.php`.  
La redirection vers `interdit.php` doit en outre passer en paramètres l'adresse IP qui a émis la requête filtrée _(ip_val)_, la source de la requête dans les ACL SquidGuard _(src_val)_, la destination (cible) dans les ACL SquidGuard _(tgt_val)_ et l'URL qui a tentée d'être accédée _(url_val)_ , sous la forme :  
`interdit.php?ip=ip_val&src=src_val&tgt=tgt_val&url=url_val`

Exemple de configuration d'un ACL de  SquidGuard : 
```
etudiants {
   pass  derogations  !in-addr !adult !haine !manga !controle !hacking !jeu !tricheur !warez !telechargement !blog !audio-video !proxies !custom_iut any
   redirect http://cache.iut-rodez.fr/warnings/interdit.php?ip=%a&src=%s&tgt=%t&url=%u
}
```

La page `interdit.php` fait alors trois choses : 
1 - elle récupère les valeurs des paramètres pour les transmettre à Winlog sur l'URL `http://winlog.iut.rdz/proxy/squid.php`
2 - elle affiche un message de filtrage du Web à l'utilisateur
3 - elle ajoute une iframe invisible dans la page, cette iframe se charge d'émettre la requête avec les paramètres vers Winlog.


