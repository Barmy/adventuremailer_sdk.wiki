**Description** :
Retourne le numéro du champ personnalisé correspondant au nom donné en paramètre
Requiert la sélection d'une base

**Paramètres** : 
* fieldName (string)

**Exemple SDK** :

<pre>
$res = $base->getFieldNumberByName('adresse');
$fieldNumber = $res['data'];
</pre>
