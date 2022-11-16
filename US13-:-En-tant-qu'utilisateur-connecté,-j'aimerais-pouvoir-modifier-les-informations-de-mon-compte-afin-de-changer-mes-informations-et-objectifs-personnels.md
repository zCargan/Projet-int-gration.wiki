# Description, intérêt et objectif

L'utilisateur connecté a accès à une page "Profil" lui permettant de changer ses informations personnelles. Les informations modifiables sont le Username et l'email. L'utilisateur connecté aura aussi la possibilité de supprimer un objectif qu'il avait précédemment ajouté à son profil. 
La modification des informations personnelles se fera via l'affichage d'un popup sur lequel l'utilisateur pourra rentrer ses informations.

Pour supprimer un objectif de son profil, l'utilisateur devra cliquer sur bouton en forme de croix. 

L'utilisateur connecté aura aussi la possibilité de se déconnecter.
# Valeur pour le client

C'est une US importante pour le client car il est indispensable de pouvoir changer les informations personnelles de son compte lorsqu'on utilise une application finie.

# Critères d'acceptation

* Les informations personnelles du compte de l'utilisateur connecté s'affiche au chargement de la page profil.
* Les objectifs ajoutés à notre profil s'affiche au chargement de la page profil.
* L'utilisateur connecté a accès à un bouton modifier qui déclenche un popup.
* Le popup permet de changer son username et son email via des champs textes et de valider les modifications via un bouton.
* Un bouton en forme de croix est affichés à côté des objectifs personnelles et permet de supprimer de l'objectif associé de son profil. 

## Validations fonctionnelles spécifiques à la US

* Les informations personnelles modifiées sont changées sur la DB.
* Les objectifs supprimés de son profil ne sont plus présents sur la DB.

## Validations génériques

* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée

# Apparence / Layout

Le même style/couleurs que le reste du site.

## Emplacement

Un onglet profil se trouve dans la barre de navigation.

## Maquettes

![image](https://user-images.githubusercontent.com/75644069/202196576-22abea14-f0b0-4de5-a518-220d480c8114.png)
![image](https://user-images.githubusercontent.com/75644069/202198411-08067135-c806-4efb-b8dd-cc02dca0fa32.png)

# Dépendances techniques


## Prérequis

* Une DB User déjà créée avec des Users créés. 
* L'inscription et la connexion doivent être déjà implémentée.

## Utilisation de l'API

*

## Librairies


## Impact sur la DB


# Découpage en tâches

