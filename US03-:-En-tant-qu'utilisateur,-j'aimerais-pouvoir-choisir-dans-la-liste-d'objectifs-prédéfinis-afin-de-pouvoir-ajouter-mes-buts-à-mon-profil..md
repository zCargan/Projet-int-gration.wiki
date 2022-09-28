US03 : En tant qu'utilisateur, j'aimerais pouvoir choisir dans la liste d'objectifs prédéfinis afin de pouvoir ajouter mes buts à mon profil.

# Description, intérêt et objectif

L'utilisateur peut interagir avec les objectifs déjà présent sur le site afin de les ajouter dans ses objectifs personnel. Une interface est mis en place pour permettre à l'utilisateur d'effectuer cet ajout. L'utilisateur pourra ainsi ajouter ce qu'il décide de pertinent dans sa liste des objectifs. L'intérêt de cette dernière est de permettre une personnalisation maximum de l'application et d'aider l'utilisateur dans ses objectifs personnel. Ceci vise le dépassement de soit à tout prix.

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

Emplacement du bouton de création des nouveaux objectifs

![new obj](https://user-images.githubusercontent.com/64102236/191755511-f7d2bf2d-7f55-47ff-af1e-173fa860d70c.png)

Champs demandés pour les nouveaux objectifs

![new obj 2](https://user-images.githubusercontent.com/64102236/191758123-55ae3007-e1cf-4a90-9c4b-b09dc91f4545.png)



# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Liste des objectifs présent sur le backend
* écrire et lecture sur la base de données

## Utilisation de l'API

#### Description détaillée : 

Dans le menu des objectifs, nous trouvons la possibilités de créer un nouvel objectif (voir maquette). Une fois sur cette page, nous introduisons tous les champs demandés afin que ce dernier objectifs s'ajoutent à la liste de tous les objectifs déjà disponible.

Une fois tous les champs remplis (et donc validés), nous consultons la liste des mots interdit afin de voir si aucun objectifs malsaint ou déplacer n'a été encoder dans le formulaire. Si rien n'est à signalé, tous les champs de ce dernier est enregistré dans la base de données et disponible chez tous les utilisateurs afin de personnalisé son profil.


## Librairies

## Impact sur la DB

* Ajout d'objectifs dans la table des objectifs de la base de données

# Découpage en tâches

1) Récupérer les champs du formulaire en backend avant de les transmettre à la base de données.
2) Vérifier les champs du formulaire afin de vérifier qu'ils soient bien conformes à nos attentes.
3) Préparer la requête afin d'introduire les champs dans la base de données.
4) Les données du nouvel objectif sont bien introduit dans les champs de la table en base de données
5) Le nouvel objectif est disponible par tous le monde dans l'onglet "Objectif"