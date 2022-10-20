US02 : En tant qu'utilisateur, j'aimerais avoir accès à un liste d'objectifs prédéfinis afin de pouvoir consulter ceux déjà existants.

# Description, intérêt et objectif

Utilisateurs cibles : Futurs utilisateurs voulant créer un compte afin de commencer à utiliser l'application.

Cette user story permettra aux nouveaux utilisateurs ou personnes recherchant de nouveaux objectifs. L'intérêt de cette dernière est de pousser les utilisateurs moins motivés ou à cours d'idées de trouver de nouveaux objectifs afin de forcer le dépassement de soi. Ainsi les utilisateurs reprendront confiance en eux grâce à cette application forçant la progression et l'entraide.

# Estimation de la User Story : 

N'ayant jamais fait de Réact, nous devrons apprendre ce langage pour implémentée cette UserStory. Nous estimons cette UserStory à 4h (2h d'apprentissage et 2h d'implémentation). 

# Valeur pour le client

Cette US est la base de notre projet car celui-ci est une gestion des habitudes, nous la considérerons comme la plus importante des US pour notre client

# Critères d'acceptation

* La liste d'objectifs prédéfinis est présent sur la base de données.
* Les objectifs se charge sur la page des objectifs par défaut.

## Validations fonctionnelles spécifiques à la US
* L'utilisateur dispose d'accès à une page où les différents objectifs sont affichés

## Validations génériques
* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée
# Apparence / Layout

## Emplacement

## Maquettes

![image](https://user-images.githubusercontent.com/71380249/192482709-9bb36fa3-c6f5-4874-ba9a-add2fde4989a.png)

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Liste des objectifs présent sur la base de données
* Lecture sur la base de données

## Utilisation de l'API

#### Description détaillée : 

En étant présent sur son profil, l'utilisateur peut voir tous les objectifs disponibles et peut choisir permis ceux ci lesquels il désire ajouter à ses buts. Une croix sera disponible à coté de chaque objectif afin de les ajouter. Une fois la croix cochée, les objectifs s'ajoutent à ceux déjà présent sur le profil de l'utilisateur.

## Librairies

## Impact sur la DB

* Lecture sur la DB pour afficher les objectifs

## Erreurs possibles : 

Les erreurs possibles peut être lié à : 

- Un mauvais schéma de données en backend l'empêchant de pouvoir aller récupérer les informations sur la BD.

- mauvais accès CORS

- mauvaise API

# Découpage en tâches

1) Créer la liste des objectifs sur la base de données
2) Récupération des objectifs depuis la base de données
3) Affichage des objectifs dans la page frontend prévue à cet effet

# Découpage en tâches techniques : 

- Créer la base de données 

- Lier le backend à la base de données

- Créer une API permettant au backend d'afficher les données voulues du backend en JSON

- Développer le Frontend en récupérant le JSON renvoyer de l'API et l'intégrer dans la page frontend prévue à cet effet.