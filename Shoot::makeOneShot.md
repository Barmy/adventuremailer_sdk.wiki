**Description** :
Déclenche immédiatement un nouvel e-mail automatique.

**Paramètres** : 
* messageId (int)
* email (string)
* aCustom (array, format libre), *optionnel*, permet de personnaliser le corps du message avec des variables SMARTY {$custom.xxxx}

**Exemple SDK** :

<pre>
$api->shoot->makeOneShoot(23, 'someuser@domain.tld', array('codePromo' => 'AZERTY321') );
</pre>
