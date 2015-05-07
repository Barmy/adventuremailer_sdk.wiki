**Description** :
Récupère la valeur du champ dont le nom est donné en paramètre pour le membre courant
Requiert la sélection d'une base
Requiert la sélection d'un membre

**Paramètres** : 
* fieldName (string)


**Exemple SDK** :

<pre>
$res = $base->getMemberFieldByName('prenom');
echo "Prénom : ".$res['data'];
</pre>
