## Suivi en direct des accès à la black-list SquidGuard

Si vous avez déployé dans votre organisation un filtrage des accès au Web avec Squid et SquidGuard, il vous est possible de suivre dans Winlog en temps réel qui est bloqué par SquidGuard : la ligne de la connexion tentant un accès interdit se met à clignoter de la couleur du thème bloqué (pornographie, violence, jeux, téléchargements, etc).  

Pour ceci, vous devez configurer SquidGuard afin qu'il redirige un accès filtré vers une page Web que nous nommerons dans cet exemple `interdit.php`.  
Le fichier `interdit.php` peut être servi par n'importe quel serveur Web de votre système. Il est nécessaire que ce serveur Web ait accès à Winlog sur le port 80, car il va se comporter comme un client http.  
NOTE : Le serveur Winlog doit écouter aussi sur le port 80.  

Vous devez installer sur ce serveur Web PHP et la librairie php-http-request2
```
apt-get install apache2 php libapache2-mod-php php-pear
pear install http_request2
```

<br/>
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

- elle récupère les valeurs des paramètres pour les transmettre à Winlog sur l'URL `http://winlog.iut.rdz/proxy/squid.php`,  
- elle émet une requête http GET vers Winlog en lui transmettant ces paramètres,
- elle affiche un message de filtrage du Web à l'utilisateur.

Vous trouverez un exemple d'un fichier `interdit.php` dans le dépôt github sous le chemin `winlog/admin/scripts_distants/squid/interdit.php` : https://github.com/jbousquie/winlog/blob/master/admin/scripts_distants/squid/interdit.php

La requête vers Winlog est émise par la fonction php `GetURL()` qu'il vous faudra copier dans votre page si vous l'adaptez depuis la page `interdit.php` fournie.   
N'oubliez pas d'affecter l'URL de votre propre serveur Winlog à la variable `$url_winlog`.  
```php
$url_winlog = "http://monserveur.winlog/proxy/squid.php";
```
<br/>
Exemple : 

```php
<?php
require_once 'HTTP/Request2.php';


$ip = $_GET['ip'];
$src = $_GET['src'];
$target = $_GET['tgt'];
$url = $_GET['url'];

// SECTION À COPIER DANS VOTRE PROPRE PAGE interdit.php
// ====================================================

// mettre l'URL de votre propre serveur suivie de "/proxy/squid.php"
// $url_winlog = "http://monserveur.winlog/proxy/squid";
$url_winlog = "http://winlog.iut.rdz/proxy/squid.php"; // NE PAS METTRE https à cause de la SOP IE

// Fonction GetURL() : renvoie le contenu d'une réponse à un GET http
// renvoie une string contenant le corps de la réponse http
Function GetURL($url) {
    $body = "";
    $r = new HTTP_Request2($url, HTTP_Request2::METHOD_GET);
    try {
        $response = $r->send();
        if (200 == $response->getStatus()) {
            $body = $response->getBody();
        }
    } 
    catch (HTTP_Request2_Exception $ex) {
        echo $ex->getMessage();
    }
    return $body;
};

$url_param = "$url_winlog?ip=$ip&src=$src&tgt=$target";
GetURL($url_param);
// FIN DE SECTION À COPIER
// =======================

$loi_porn = "<h3><a href=\"http://www.legifrance.gouv.fr/affichCodeArticle.do?cidTexte=LEGITEXT000006070719&idArticle=LEGIARTI000006418098&dateTexte=20090929\">Loi article 227-24</a></h3>
<p>\"Le fait soit de fabriquer, de transporter, de diffuser par quelque moyen que ce soit et quel qu'en soit le support un message à caractère <b>violent</b> ou <b>pornographique</b> ou de <b>nature à porter gravement atteinte à la dignité humaine</b>, soit de faire commerce d'un tel message, est puni de trois ans d'emprisonnement et de 75000 euros d'amende lorsque ce message est susceptible d'être vu ou perçu par un mineur.</p><p>Lorsque les infractions prévues au présent article sont soumises par la voie de la presse écrite ou audiovisuelle ou de la communication au public en ligne, les dispositions particulières des lois qui régissent ces matières sont applicables en ce qui concerne la détermination des personnes responsables.\"</p><br/><p>Rappel : il suffit <b>d'un seul mineur</b> dans l'établissement.</p>";
$msg_proxy = "<p>Vous venez d'essayer de contourner les filtres de sécurité de l'IUT.<br/>Cette démarche constitue une tentative délibérée d'enfreindre les règles de la charte Renater et de la charte informatique de l'IUT.</p><p>Cette tentative est enregistrée :</p>";
?>
<!doctype html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
</head>
<body>
<div><img src="http://cache.iut-rodez.fr/warnings/vr_tn_IUT_Rodez.jpg"></div>
<div><h1>INTERDIT !!!</h1></div>
<p>L'accès au site web <b><? echo $url; ?></b> n'est pas autorisé depuis l'IUT.</p>
<p>Ce type d'interdiction vise à limiter les abus des usages non conformes à la <a href="http://cache.iut-rodez.fr/warnings/CharteInformatique.pdf">charte informatique</a> de l'établissement et à la <a href="http://www.renater.fr/IMG/pdf/charte_fr.pdf">charte Renater</a> (Renater est l'organisme fournisseur d'accès à l'internet de l'IUT).</p>
<p>Il permet par ailleurs d'améliorer la sécurité générale du système informatique en empêchant la propagation de virus, chevaux de troie, et autres logiciels espions dans les salles informatiques qui sont l'outil de travail de tous.</p>
<p>Enfin, il limite très fortement les comportements illégaux : téléchargements illégaux, non respect de la propriété intellectuelle, diffamation en ligne, etc. Il est rappelé à ce titre que chacun est responsable <b>personnellement et pénalement</b> de ses agissements sur le réseau et que l'IUT est légalement tenu de donner à la Justice, sur simple demande, l'identité des internautes contrevenants à la Loi.</p>
<?
if ($target == "adult" or $target == "haine") { 
    echo $loi_porn 
;}

?>
</body>
</html>
```
