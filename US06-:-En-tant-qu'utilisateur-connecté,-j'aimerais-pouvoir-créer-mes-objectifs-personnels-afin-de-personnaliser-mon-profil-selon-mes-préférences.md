# Description, intérêt et objectif

Dans le menu, sur la page des objectifs, un utilisateur connecté aura accès à un bouton "Créer sun objectif" qui lui permet en appuyant dessus de créer son objectif personnalisé.

Un utilisateur connecté pourra y indiquer le nom de son objectif, la description, choisir entre 3 durée ponctuelle : 'mensuel' 'journalier' 'hebdomadaire', choisir si son objectif est privé ou publique (privé = il n'y a que lui qui peut voir cet objectif, publique = tout le monde peut le voir), et rajouter une image qui représentera l'icone de l'objectifs. 

Une fois un objectif crée celui-ci se rajoute a la liste des objectifs personnels (dans son profil) de l'utilisateur et, si celui-ci est publique, à la liste des objectifs disponible pour tous. Un bouton de validation est cliquable pour valider la création de l'objectif avec les données encodées.

# Valeur pour le client

Cette US est assez importante car elle ajoute la possibilité de créer ses propres objectifs, ce qui en fait une fonctionnalité indispensable pour le client.

# Critères d'acceptation

* Si un utilisateur est connecté, un bouton "créer un objectif" existe et est fonctionnel sur la page des objectifs.
* Si l'utilisateur connecté clique sur ce bouton, il est dirigé vers une page où il peut créer son propre objectif
* Un formulaire adéquat permet à l'utilisateur de créer son objectif : titre, temps, accès, icone, description. 
* Lorsque l'utilisateur connecté envoie le formulaire, l'objectif est créé.
* L'objectif ainsi créé est disponible dans la liste des objectifs pour tout utilisateur si celui-ci est connecté,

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