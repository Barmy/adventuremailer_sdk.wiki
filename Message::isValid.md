**Description** :
Vérifie la validité du message pour son envoi : tous les champs doivent être définis et son kit mail uploadé.
Requiert la sélection d'un message.

**Paramètres** : 
aucun

**Exemple SDK** :

<pre>
if ($message->isValid()['data'] == 'true') { ... }
</pre>
