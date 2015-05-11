**Description** :
Planifie un nouveau Shoot.

**Paramètres** : 
* internalName (string)
* type (string), 'REAL' ou 'TEST'
* messageId (int)
* baseId (int)
* filterId (int)
* sendingDate (datetime)
* aExclusionsInclusions (array, [[aExclusionsInclusions array format]]), *optionnel*
* samplingCount (int), *optionnel*, permet de faire de l'A/B testing sur un volume aléatoire de la cible, -1 par défaut
* aCustom (array, format libre), *optionnel*, permet de personnaliser le corps du message avec des variables SMARTY {$custom.xxxx}

**Exemple SDK** :

<pre>
$api->shoot->makeShoot('Mon shoot', 'REAL', 2, 12, 15, '2015-02-01 15:00:00', $aMyExclusion, -1, array('codePromo' => 'AZERTY321') );
</pre>
