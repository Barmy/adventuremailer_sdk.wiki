**Description** :
Supprime le Job actuellement sélectionné s'il est planifié ou terminé.<br />
Tenter de supprimer un Job en cours d'exécution renverra une erreur.

**Paramètres** : 
aucun

**Exemple SDK** :

<pre>
$api->job->selectById('7dcba4d5-f7b7-11e4-8b91-549f35160b76');
$api->job->delete();
</pre>
