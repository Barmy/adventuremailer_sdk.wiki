**Description** :

Génère la requête SQL avec les règles créées auparavant.

Des numéros sont attribués aux règles créées avec addRule. Ces numéros sont repris ici dans l'expression. 

Il est possible par exemple de former des expressions du type : 

(1) AND (2)

(((1) AND (2)) OR (3))

etc...

**Paramètres** : 
* expression (string)

**Exemple SDK** :

<pre>
$filter->makeQuery('(((1) AND (2)) OR (3))');
</pre>
