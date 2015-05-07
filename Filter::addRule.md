**Description** :
Ajoute une règle au segment. Ne fonctionne que après avoir utilisé newFilter.
La règle pourra être combinée à d'autres règles avec des opérateurs AND ou OR pour former une requête SQL.

**Paramètres** : 
* field (string)
* operator (string)
* value (string)

**Exemple SDK** :

<pre>
$filter->addRule('email', 'LIKE', '%@gmail.com');
</pre>
