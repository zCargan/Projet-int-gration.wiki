US08 : En tant qu’utilisateur j’aimerai pouvoir rechercher d’autres utilisateur afin d’avoir accès à leurs profils.

# Description, intérêt et objectif

Un utilisateur pourra via une barre de recherche taper le nom d’un autre utilisateur, si celui-ci existe il pourra cliquer sur son nom et prénom et sera redirigé vers son profil.

# Valeur pour le client

Cette US est importante car elle donne la possibilité aux utilisateurs de voir le profil d’autres utilisateurs.

# Critères d'acceptation

* Une barre de recherche est présente et sera accessible par les utilisateurs connectés ou non
* Si l’utilisateur tape le nom d’un utilisateur dans la barre de recherche il verra une liste des utilisateurs inscris sous ce nom 
* Si l’utilisateur clique sur le nom d’un utilisateur présent dans la liste il sera redirigé vers une nouvelle page où se trouve le profil de l’utilisateur en question.

## Validations fonctionnelles spécifiques à la US

* La barre de recherche est présente sur la page d’accueil 
* Les bons utilisateurs s’affichent quand on tape leurs noms
* Si aucun utilisateur n’est inscrit sous ce nom, il sera noté « Aucun utilisateur présent sous ce nom »


## Validations génériques

# Apparence / Layout

## Emplacement

## Maquettes

# Dépendances techniques

## Prérequis

* Serveur backend fonctionnel.
* Base de données fonctionnel
* Liste des utilisateurs présents dans la base de données 


## Utilisation de l'API

* /user pour faire des recherches d’user

## Librairies

## Impact sur la DB

* Pas d’impact sur la DB

# Découpage en tâches
1.	Créer une barre de recherche 
2.	Créer une liste déroulante en fonction des recherches
3.	Faire en sorte que les noms dans la liste soit cliquable 
4.	Rediriger vers un profil en particulier après le clique