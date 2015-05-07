# I. Introduction

L'API Adventure Mailer vous permet d'inclure dans vos applications et sites Internet toutes les fonctionnalités proposées par la plateforme.
Il s'agit d'une API REST comprenant uniquement des requêtes HTTP POST. Plutôt que de repasser des tokens d'identification à chaque appel, l'authentification est réalisée au début et est ensuite gérée par un cookie de session qu'il faut conserver et réutiliser lors des appels suivants.

## II. URL de l'API
L'URL de l'API vous sera communiquée sur demande. Celle-ci peut varier en fonction des serveurs et réseaux sur lesquels votre compte est attribué.

## III. Format des données
* Tous les échanges se font avec un encodage utf-8.

### III-1. En entrée
* Les paramètres sont envoyés à l'API en HTTP POST standard. 2 varables doivent être envoyées à chaque appel : *core* et *action*. Ils correspondent plus ou moins à un nom de classe et un nom de méthode qu'on souhaite appeler. Les autres paramètres devront correspondre aux spécifications de la méthode demandée.

### III-2. En sortie
* La réponse HTTP peut contenir un en-tête *Set-Cookie* (notemment la demande d'authentification) qu'il faut conserver côté client et réutiliser aucours d'une même session ou jusqu'à expiration de la session (20 minutes sans appel).
* Le corps de la réponse HTTP est toujours un objet JSON qui comporte au moins 2 attributs *code* et *data*. L'attribut *code* est un entier égal à 0 si l'action s'est déroulée avec succès ou un entier

## IV. SDK
Afin de faciliter l'implémentation côté client de l'API, nous vous proposons un SDK à implémenter dans votre projets Web. 
Il n'est disponible qu'en PHP pour le moment et se télécharge sur ce dépôt. 
Le SDK permet de réaliser les appels HTTP à l'API plus facilement avec des classes qui contiennent déjà toutes les méthodes disponibles.
