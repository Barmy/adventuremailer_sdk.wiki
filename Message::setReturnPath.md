**Description** :
Définit l'adresse de sender du return-path. Doit être un sender valide avec un domaine valide et possédé par ce compte.
Requiert la sélection d'un message.

**Paramètres** : 
* returnPath (string)

**Exemple SDK** :

<pre>
$message->setReturnPath('news@news.mysite.net');
</pre>
