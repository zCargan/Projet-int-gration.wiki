US03 : En tant qu'utilisateur, j'aimerais pouvoir choisir dans la liste d'objectifs prédéfinis afin de pouvoir ajouter mes buts à mon profil.

# Description, intérêt et objectif

L'utilisateur a accès dans l'onglet objectifs à la liste des objectifs présents dans la base de données. Sur cette page la liste des objectifs est affichée. Sur chaque objectifs un bouton "+" est présent dans le coin supérieur gauche de cet objectifs. Si l'utilisateur appui sur ce bouton l'objectif est ajouté à sa liste d'objectifs personnels. Si un objectif se retrouve déjà dans la liste des objectifs personnels de l'utilisateur alors le bouton "+" n'est plus affiché (car l'objectif a déjà été rajouté dans la liste des objectifs personnels).

La liste des objectifs personnels d'un utilisateur se retrouve dans son profil, un onglet profil est disponible sur la bar des menus. En cliquant dessus l'utilisateur retrouvera sur son écran la liste de tout ses objectifs personnels.

# Valeur pour le client

Les clients pourront ajouter les objectifs qui les intéressent à leurs profils.   

# Critères d'acceptation

* Un utilisateur peut rajouter des objectifs à son profil en cliquant sur le "+" visible sur chaque objectifs qui ne font pas encore parti de sa liste des objectifs personnels
* Une fois de nouveaux objectifs sélectionnés, ils sont enregistrés sur le profil de l'utilisateur.
* L'utilisateur peut consulter sa liste d'objectifs personnels en allant sur son profil : une liste de tout ses objectifs sélectionnés est disponible. 

## Validations fonctionnelles spécifiques à la US

* La liste d'objectifs prédéfinis est présent sur la base de données.
* Une interface est disponible pour que l'utilisateur puisse ajouter l'objectif à ses objectifs personnels
* Les objectifs ainsi ajoutés sont visibles sur son profil.
* Lorsqu'un objectif est déjà dans la liste des objectifs de l'utilisateur il ne peut plus le rajouter une seconde fois.

## Validations génériques

* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée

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
* (écrire et)(plus tard) lecture sur la base de données

## Utilisation de l'API

#### Description détaillée : 

Dans le menu des objectifs, nous trouvons la possibilités d'ajouter un objectif à sa liste d'objectif en appuyant sur un bouton "+" correspondant. Une fois appuyé l'objectif ne pourra plus être rajouter une deuxième fois à la liste des objectifs de l'utilisateur. 
Sur la page personnel de l'utilisateur une liste de tout ses objectifs personnels est affichée. 


## Librairies

## Impact sur la DB

(* Lecture des objectifs sur la base de données) (plus tard, pour l'instant les objectifs sont affichés et la lecture sur si oui ou non il a déjà été mis dans la liste personnel de l'utilisateur sera fait plus tard)


# Découpage en tâches

1) Créer un bouton permettant d'ajouter un objectif à sa liste d'objectif
Lors de l'appuie du bouton :
2) Vérification si l'objectif n'a pas déjà été mis dans la liste des objectifs de l'utilisateur
3) Ajout de l'objectif dans la liste des objectifs de l'utilisateur
4) Création d'une page profil qui affiche la liste des objectifs personnels de l'utilisateur