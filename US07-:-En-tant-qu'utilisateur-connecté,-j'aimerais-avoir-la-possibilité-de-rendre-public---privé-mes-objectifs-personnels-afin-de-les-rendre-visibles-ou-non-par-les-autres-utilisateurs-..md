US07 : En tant qu'utilisateur connecté, j'aimerais avoir la possibilité de rendre public privé mes objectifs personnels afin de les rendre visibles ou non par les autres utilisateurs.

# Description, intérêt et objectif

Lors de la création d'un objectif un utilisateur connecté peut créer des objectifs dit privé. De ce fait ces objectifs ne sont visibles que par lui et lui seul. 
Cet U.S a comme but de pouvoir modifier cet état. De ce fait un utilisateur connecté pourra modifier l'état de ses objectifs personnels en "privé" ou en "public.

Dans sa page d'objectifs personnel sur chacun de ses objectifs créés un bouton "oeil" est mis en place afin de permettre de modifier l'état d'accessibilité de cet objectifs. En appuyant dessus l'utilisateur connecté peut passer l'objectif d'un état à l'autre. Le bouton se modifiera en circonstance, un oeil ouvert pour publique et un oeil fermé pour privé.

Features pour l'utilisateur connectés.
# Valeur pour le client

Les utilisateurs pourront modifier l'accès à leur objectifs personnels.
Valeur de la US pour l'utilisateur 3/5

# Critères d'acceptation

* Dans sa liste d'objectifs un utilisateur connecté a accès a un bouton qui permet de changer l'accès de son objectif
* Ce bouton change d'icone en fonction de l'état d'accessibilité de l'objectif : un oeil ouvert quand il est publique et un oeil fermé quand il est privé


## Validations fonctionnelles spécifiques à la US

* Lorsque le bouton est appuyé celui-ci change bien l'accessibilité de l'objectif
* Un objectif à l'état publique est visible par tous dans la liste des objectifs
* Un objectifs à l'état privé n'est visible que par l'utilisateur a qui cet objectif appartient

## Validations génériques

# Apparence / Layout

## Emplacement
Quand on clique sur le profil, l'utilisateur aura un bouton lui permettant de rendre public/privé ces objectifs.
## Maquettes

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Page des objectifs fonctionnel
* Page des objectifs personnels fonctionnel
* Mise en place de session d'utilisateur

## Complexité 

2/5

## Utilisation de l'API
Renvoyé la réponse de l'utilisateur à la DB (case coché ou non).

## Librairies

## Impact sur la DB

Lecture et écriture du champ accès d'objectifs

# Découpage en tâches

1) créer un bouton qui se modifie en fonction de l'état de l'objectif
2) Lorsqu'on appui sur celui-ci cela modifie l'état de l'objectif
3) L'ajouter dans la section profil de l'utilisateur.

## Test

Tester si le bouton renvois bien un true et un false si il est coché ou non.
Tester si la réponse est bien encodé dans la DB pour l'utilisateur.