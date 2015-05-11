**Description** :
Retourne le nombre de membres à exclure d'une sélection prête à shooter.

**Paramètres** : 
* baseId (int)
* filterId (int)
* aExclusionsInclusions (array, [[aExclusionsInclusions array format]])

**Exemple SDK** :

<pre>
$api->shoot->countExcludedMembers(2, 12, $aMyExclusion);
</pre>
