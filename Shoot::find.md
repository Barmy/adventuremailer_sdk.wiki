**Description** :
Retourne les Shoots en cours ou terminés.<br />
Un Shoot planifié n'a pas encore d'entité Shoot lui correspondant. Ils ne seront pas visibles avec un appel à cette méthode.

**Paramètres** : 
* offset (int)
* count (int)

**Exemple SDK** :

<pre>
$api->shoot->find(0, 20);
</pre>
