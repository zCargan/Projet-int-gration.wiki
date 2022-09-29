US03 : En tant qu'utilisateur, j'aimerais pouvoir choisir dans la liste d'objectifs prédéfinis afin de pouvoir ajouter mes buts à mon profil.

# Description, intérêt et objectif

L'utilisateur peut interagir avec les objectifs déjà présent sur le site afin de les ajouter dans ses objectifs personnels. Une interface est mis en place pour permettre à l'utilisateur d'effectuer cet ajout. L'utilisateur pourra ainsi ajouter ce qu'il décide de pertinent dans sa liste des objectifs. L'intérêt de cette dernière est de permettre une personnalisation maximum de l'application et d'aider l'utilisateur dans ses objectifs personnels. Ceci vise le dépassement de soit à tout prix.

# Valeur pour le client

Le produit comportera de l'interactivité et permettra aux utilisateurs de pouvoir personnaliser les services offert par le site à ses besoins. 

# Critères d'acceptation

* La liste d'objectifs prédéfinis est présent sur la base de données.
* Les objectifs se charge sur la page des objectifs par défault.
* Un utilisateur peut rajouter des objectifs à son profil afin de définir de nouveaux buts.
* Une fois de nouveaux objectifs sélectionnés, ils sont enregistrés sur le profil de l'utilisateur
* L'utilisateur peut consulter sa liste d'objectifs actifs.
* L'utilisateur peut ajouter un objectif sur son profil
* Tous nouveaux objectifs est introduit en base de données
* (Les nouveaux objectifs s'ajoutent à la liste par défaut des utilisateurs) (pour plus tard)
* (Les nouveaux objectifs sont ajoutables aux profils des utilisateurs) (pour plus tard)

## Validations fonctionnelles spécifiques à la US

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

Dans le menu des objectifs, nous trouvons la possibilités d'ajouter un objectif à sa liste d'objectif en appuyant par exemple sur un bouton correspondant. Une fois appuyé l'objectif ne pourra plus être rajouter une deuxième fois à la liste des objectifs de l'utilisateur. Sur sa page personnel l'utilisateur sera affiché les différents objectifs précédemment sélectionnés. 


## Librairies

## Impact sur la DB

(* Lecture des objectifs sur la base de données) (plus tard, pour l'instant les objectifs sont affichés et la lecture sur si oui ou non il a déjà été mis dans la liste personnel de l'utilisateur sera fait plus tard)


# Découpage en tâches

1) Créer un bouton permettant d'ajouter un objectif à sa liste d'objectif
Lors de l'appuie du bouton :
2) Vérification si l'objectif n'a pas déjà été mis dans la liste des objectifs de l'utilisateur
3) Ajout de l'objectif dans la liste des objectifs de l'utilisateur