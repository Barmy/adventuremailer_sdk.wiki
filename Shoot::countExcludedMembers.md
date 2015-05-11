**Description** :
Retourne le nombre de membres à exclure d'une sélection prête à shooter.

**Paramètres** : 
* baseId (int)
* filterId (int)
* aExclusionsInclusions (array)

aExclusionsInclusions permet de faire un ciblage sur les destinataires, ouvreurs ou cliqueurs de campagnes précédentes. Il permet également d'excluse des destinataires, ouvreurs, cliqueurs de campagnes précédentes pour réaliser des relances. Les clés inexistantes au tableau seront ajoutées automatiquement sans inclusion / sans exclusion, mais il ne doit pas contenir de clés différentes de celles-ci :
<pre>
$aMyExclusion = array(
	'inclusions' => array(
		'shoots' => array(
			'members' => array(),
			'openers' => array(),
			'clickers' => array(),
		),
		'oneShotMessages' => array(
			'members' => array(),
			'openers' => array(),
			'clickers' => array(),
		),
	),
	'exclusions' => array(
		'shoots' => array(
			// exclusion des destinataires des shoots 21, 12 et 33
			'members' => array(21, 12, 33),
			// exclusion des ouvreurs du shoot 74
			'openers' => array(74),
			'clickers' => array(),
		),
		'oneShotMessages' => array(
			'members' => array(),
			'openers' => array(),
			'clickers' => array(),
		),
	),
);
</pre>

**Exemple SDK** :

<pre>
$api->shoot->countExcludedMembers(2, 12, $aMyExclusion);
</pre>
