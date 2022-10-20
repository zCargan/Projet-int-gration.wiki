US03 : En tant qu'utilisateur, j'aimerais pouvoir choisir dans la liste d'objectifs prédéfinis afin de pouvoir ajouter mes buts à mon profil.

# Description, intérêt et objectif

L'utilisateur a accès dans le menu du site à un bouton nommé "L'Habitude de ta journée". En Cliquant dessus l'utilisateur sera redirigé vers une page qui affichera l'habitude de la journée. Chaque jour à 00:00 l'habitude de la journée est remplacée par une nouvelle habitude de la journée. 

L'habitude de la journée est une page constituée d'un article. Cet article décrira une bonne habitude à prendre. Ces articles sont choisis en fonction d'un pool d'article définit par le client et les développeurs.   

# Valeur pour le client

Le site offrira chaque jour une raison d'y aller pour les utilisateurs. Effectivement, chaque jour une nouvelle exclusivité d'une durée de 24H est disponible. 

# Critères d'acceptation

* Un utilisateur peut naviguer sur le menu et appuyer sur le bouton "L'habitude de ta journée." Ce bouton amène à la page de l'habitude de la journée.
* Chaque jour à 00H00 l'article de l'habitude de la journée sera remplacé par un nouvel article.
* L'article est choisit aléatoirement dans un pool d'articles définit par les devs et le client
* Un article déjà affiché lors d'une journée ne peut pas être réaffiché par après.

## Validations fonctionnelles spécifiques à la US

* La liste des articles est prédéfinie et présente sur la base de données.
* Un champ date est mis en place dans l'objet article dans la base de données afin de garder un tracking de quand celui-ci à été publié ou non.

## Validations génériques

* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée

# Apparence / Layout

## Emplacement

## Maquettes

Libre, tant qu'elle respecte la description de l'us

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Liste des articles présent sur le backend

## Utilisation de l'API

## Librairies

## Impact sur la DB

* Lecture des articles sur la base de données
* Ecriture dans le champs date de parution des articles.



# Découpage en tâches

1) Créer un bouton dans le menu afin de pouvoir naviguer sur la page de "l'habitude de ta journée"
2) Création du layout d'un article
3) Fonctionnalité du changement d'article à 00h00
4) Vérification que l'article n'ai pas déjà été mis en ligne à une date ultérieur sur cette page.