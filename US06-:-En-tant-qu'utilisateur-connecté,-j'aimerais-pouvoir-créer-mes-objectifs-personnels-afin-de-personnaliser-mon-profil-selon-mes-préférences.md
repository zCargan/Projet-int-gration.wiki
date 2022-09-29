# Description, intérêt et objectif

Ceci servira aux utilisateurs de rendre privé ses objectifs afin que tous les utilisateurs de la plateforme ne puissent pas voir quels sont ces derniers. Il est important que tous le monde se sent à l'aise avec les buts qu'il se fixe, et le moyen pour y arriver est de laisser la possibilité ou non à l'utilisateur de les montrer. Ainsi, aucune limite n'est définit quand aux objectifs que nous nous fixons, et nous pouvons donc essayer des objectifs qui nous semble impossible sans se sentir jugé. 

# Valeur pour le client

Cette US est assez importante car elle ajoute la possibilité de créer ses propres objectifs, ce qui en fait une fonctionnalité indispensable pour le client

# Critères d'acceptation

* La liste des objectifs définit par le client est présent sur son profil
* L'utilisateur disposent de la possibilité, en se rendant sur son profil, de rendre visible ou non ses objectifs
* Si un objectif est sélectionné en non-visible, seul l'utilisateur peut voir cet objectif
* Si l'utilisateur se rend dans l'onglet "Objectifs", il peut voir le bouton "Créer un objectif personnel"
* Si l'utilisateur clique sur ce bouton, il est dirigé vers une page où il peut créer son propre objectif

## Validations fonctionnelles spécifiques à la US

## Validations génériques

# Apparence / Layout

## Emplacement

## Maquettes

![image](https://user-images.githubusercontent.com/71380249/192485075-bc0bc429-bd0a-4139-b0da-c55a2266f1dd.png)

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Liste des objectifs présent par utilisateur sur le backend
* Ecrire et lecture sur la base de données

## Utilisation de l'API

#### Description détaillée : 

Quand l'utilisateur accède à son profil, ce dernier peut voir tous les objectifs auxquels ce dernier s'est inscrit. A côté de chaque objectif, un logo d'oeil est disponible afin de permettre à l'utilisateur de le rendre visible ou non par les autres utilisateurs. Une fois l'oeil coché, une variable change en base de données afin de ne pas afficher cet objectif sur l'application et par conséquent de le rendre privé pour les autres.

## Librairies

## Impact sur la DB

* Modification d'un champs dans la base de données

# Découpage en tâches

1) Lors de l'attribution d'objectifs pour des utilisateurs, ajouter un champs visible lors de la consultation de ce dernier sur notre profil.
2) Lors du cochage de l'oeil, une valeur est changée en base de données rendant la visibilité sur cet objectif impossible.