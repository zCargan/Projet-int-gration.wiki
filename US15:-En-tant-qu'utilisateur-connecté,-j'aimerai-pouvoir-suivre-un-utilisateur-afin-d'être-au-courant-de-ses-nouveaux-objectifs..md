US15 : En tant qu'utilisateur connecté, j'aimerais pouvoir suivre un utilisateur afin d'être au courant de ses nouveaux objectifs.

# Description, intérêt et objectif

Lorsque l'utilisateur ira sur le profil d'un autre utilisateur, il pourra suivre l'utilisateur en cliquant sur le bouton "Suivre" présent sur le profil.

Les activités de l'utilisateur suivi seront présent sur la page accueil.

# Valeur pour le client

Cette US à une valeur moyenne pour le client.

# Critères d'acceptation

* Un utilisateur peut aller sur le profil d'un autre utilisateur.
* Le bouton "Suivre" est présent sur le profil recherché.
* En cliquant dessus le bouton se transforme en "Ne plus suivre"


## Validations fonctionnelles spécifiques à la US

* Quand l'utilisateur clique sur "Suivre"? L'utilisateur suivi est rajouté dans la liste "userFollow" de l'utilisateur dans la base de donnée.

## Validations génériques

* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée

# Apparence / Layout

## Emplacement

# Dépendances techniques

## Prérequis

* Serveur backend fonctionnel.
* Base de données fonctionnel.
* Liste des users présent dans la DB

## Utilisation de l'API

## Librairies

## Impact sur la DB

* Lecture des users
* Ecriture dans le followUser des utilisateurs

# Découpage en tâches

1) Créer un bouton "Suivre" présent sur le profil utilisateur.


 
