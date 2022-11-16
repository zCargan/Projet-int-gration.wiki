US03 : En tant qu'utilisateur, j'aimerais pouvoir choisir dans la liste d'objectifs prédéfinis afin de pouvoir ajouter mes buts à mon profil.

# Description, intérêt et objectif

L'utilisateur a accès dans l'onglet objectifs à la liste de ceux-ci présents dans la base de données. Sur cette page la liste des objectifs est affichée. Sur chacun d'eux un bouton "+" est présent dans le coin inférieur droit. Si l'utilisateur appuie sur ce bouton, l'objectif est ajouté à sa liste personnelle. Si un objectif se retrouve déjà dans sa liste personnelle, alors une erreur lui est renvoyée quand il appuie sur le bouton "+" de cet objectif

# Valeurs

## Valeur pour le client

Les utilisateurs pourront ajouter les objectifs prédéfinis qui les intéressent à leur profil.   

## Valeur de la US

Cette US est très importante car c'est l'essence même de notre application.

# Critères d'acceptation

* Un utilisateur peut rajouter des objectifs à son profil en cliquant sur le "+" visible sur chaque objectifs
* Si l'utilisateur essaie d'ajouter un objectif déjà présent dans sa liste personnelle, une erreur lui est renvoyée.
* Une fois de nouveaux objectifs sélectionnés, ils sont enregistrés sur le profil de l'utilisateur.

## Validations fonctionnelles spécifiques à la US

* La liste d'objectifs prédéfinis est présent sur la base de données.
* Une interface est disponible pour que l'utilisateur puisse ajouter l'objectif à ses objectifs personnels
* Lorsqu'un objectif est déjà dans la liste des objectifs de l'utilisateur, il ne peut plus le rajouter une seconde fois.
* L'objectif ajouté est présent dans la base de données de l'utilisateur

## Validations génériques

* Le taux de couverture de test de la US est supérieur à 80%
* Au moins 2 membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validé

# Apparence / Layout

## Emplacement

## Maquettes

Emplacement du bouton d'ajout d'objectif

![new obj](https://user-images.githubusercontent.com/64102236/191755511-f7d2bf2d-7f55-47ff-af1e-173fa860d70c.png)
<!-- 
 Champs demandés pour les nouveaux objectifs

 ![new obj 2](https://user-images.githubusercontent.com/64102236/191758123-55ae3007-e1cf-4a90-9c4b-b09dc91f4545.png)
-->



# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Liste des objectifs présent sur le backend

## Utilisation de l'API

* Post: http://localhost:3001/user/objectif : Ajout d'un objectif sur un compte
* Get: http://localhost:3001/objectif : Récupère tous les objectifs de la base de données
* Get: http://localhost:3001/user : Récupère les informations de l'utilisateur de la base de données

#### Description détaillée : 

Dans le menu des objectifs, nous trouvons la possibilités d'ajouter un objectif à sa liste d'objectif en appuyant sur un bouton "+" correspondant. Une fois appuyé l'objectif ne pourra plus être rajouter une deuxième fois à la liste des objectifs de l'utilisateur. 


## Librairies

## Impact sur la DB

* Lecture des objectifs sur la base de données
* Écriture sur le profil de l'utilisateur 


# Découpage en tâches

1) Créer un bouton permettant d'ajouter un objectif à sa liste d'objectif
Lors de l'appuie du bouton :
2) Vérification si l'objectif n'a pas déjà été mis dans la liste des objectifs de l'utilisateur
3) Ajout de l'objectif dans la liste des objectifs de l'utilisateur