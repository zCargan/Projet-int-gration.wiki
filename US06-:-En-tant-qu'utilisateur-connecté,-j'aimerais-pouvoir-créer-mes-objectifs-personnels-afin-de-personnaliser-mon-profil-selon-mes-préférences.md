# Infos générales 

Responsable de la US : Firmin Moyen

Nombre d'heures estimées : 8H

Nombre d'heures réel : 14H

Difficulté : 6/10

Importance : 8/10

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
* Lorsque l'utilisateur connecté envoie le formulaire en appuyant sur le bouton "créer", l'objectif est créé.
* L'objectif ainsi créé est disponible dans la liste des objectifs pour tout utilisateur si cet objectif a été mis en 'public'.
* Si l'objectif créé a été mis en privé, il ne seras visible que par l'utilisateur dans sa liste des objectifs personnels.
* Après avoir envoyer le formulaire en cliquant sur le bouton "créer" s'il n'y a pas d'erreur l'utilisateur est renvoyé à la page des objectifs.
* tous les champs doivent obligatoirement etre remplis
* si l'utilisateur clique sur "valider" sans avoir tout remplis, il recevera un message d'erreur.
## Validations fonctionnelles spécifiques à la US

* Lors de la création d'un objectif celui-ci est visible dans la liste des objectifs si il est "public".
* Lors de la création d'un objectif le champ titre doit être défini sinon un message d'erreur adéquat s'affiche. 

# Apparence / Layout

## Maquettes

![image](https://user-images.githubusercontent.com/71380249/192485075-bc0bc429-bd0a-4139-b0da-c55a2266f1dd.png)

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Liste des objectifs présent par utilisateur sur le backend
* Ecrire et lecture sur la base de données
* Page des objectifs fonctionnelle

## Utilisation de l'API
- /user pour verifier si l'utilisateur est connecté 
- /objectif pour envoyer les infos vers la DB

## Librairies

## Impact sur la DB

* Modification d'un champs dans la base de données


# Découpage en tâches

1) créer un bouton "créer un objectif"
2) créer une page/formulaire pour créer un objectif
3) créer un bouton "créer" qui traite les données du formulaire et renvoie les résultats correspondants
4) Après la création de l'objectif, faire revenir l'utilisateur à la page des objectifs