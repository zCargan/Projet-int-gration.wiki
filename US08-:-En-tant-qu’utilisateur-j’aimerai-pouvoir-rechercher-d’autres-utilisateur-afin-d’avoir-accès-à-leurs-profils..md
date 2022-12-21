US08 : En tant qu’utilisateur j’aimerai pouvoir rechercher d’autres utilisateur afin d’avoir accès à leurs profils.

# Description, intérêt et objectif

Un utilisateur pourra via une barre de recherche taper le nom d’un autre utilisateur, une liste d'utilisateur existant s'afficheront en fonction des lettres frappé dans la barre de recherche ,si celui-ci existe il pourra cliquer sur son pseudo et sera redirigé vers son profil.

# Valeur pour le client

Cette US est importante car elle donne la possibilité aux utilisateurs de voir le profil d’autres utilisateurs.

# Critères d'acceptation

* Une barre de recherche est présente et sera accessible par les utilisateurs connectés ou non
* Si l’utilisateur tape le nom d’un utilisateur dans la barre de recherche il verra une liste des utilisateurs inscris sous ce nom 
* Si l’utilisateur clique sur le nom d’un utilisateur présent dans la liste il sera redirigé vers une nouvelle page où se trouve le profil de l’utilisateur en question.

## Validations fonctionnelles spécifiques à la US

* La barre de recherche est présente sur la page d’accueil 
* La liste des utilisateurs est présente dans la DB
* Les bons utilisateurs s’affichent quand on tape leurs noms
* Si aucun utilisateur n’est inscrit sous ce nom, il ne sera rien affiché.

## Validations génériques

* Le taux de couverture
* Au moins 2 membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validé 

# Dépendances techniques

## Prérequis

* Serveur backend fonctionnel.
* Base de données fonctionnel
* Liste des utilisateurs présents dans la base de données 


## Utilisation de l'API

* Get :  http://localhost:3001/user : pour faire des recherches d’user

## Librairies

## Impact sur la DB

* Lecture des users sur la base de donnée

# Découpage en tâches
1.	Créer une barre de recherche 
2.	Créer une liste déroulante en fonction des recherches
3.	Faire en sorte que les noms dans la liste soit cliquable 
4.	Rediriger vers un profil en particulier après le clique