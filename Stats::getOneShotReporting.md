**Description** :
Renvoie un tableau reporting de stats sur les OneShot d'une période donnée.

**Paramètres** : 
* dateFrom (datetime)
* dateTo (datetime)
* aMessageId (array), *optionnel*, ne permet de ne renvoyer des stats uniquement sur le ou les campagnes e-mails automatiques de son choix.

**Exemple SDK** :

<pre>
$api->stats->getOneShotReporting('2015-02-01 00:00:00', '2015-02-07 23:59:59');
</pre>
