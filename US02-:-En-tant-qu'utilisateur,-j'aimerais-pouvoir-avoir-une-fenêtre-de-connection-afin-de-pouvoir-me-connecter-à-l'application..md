US02 : En tant qu'utilisateur, j'aimerais pouvoir avoir une fenêtre de connexion afin de pouvoir me connecter à l'application.

# Description, intérêt et objectif

Grâce à cette User Story, l'utilisateur aura la possibilité de se créer un compte ou de ce connecter via la fenêtre de connexion. L'intérêt pour l'utilisateur est d'avoir de manière simplifier accès à la création de compte.

L'objectif est de pouvoir soit se connecter soit de se créer un compte afin d'avoir accès à l'application

# Valeur pour le client


Avoir accès à l'application afin de pouvoir se lancer ses objectifs

# Critères d'acceptation

* Formulaire fonctionnel
* Vérification des champs introduits dans le formulaire
* L'email soumise ne doit pas déjà être encodé en base de donnée afin de permettre la création de compte
* Le mot de passe du compte doit être suffisamment complexe 
(* email de confirmation envoyé à l'adresse email renseignée)
* L'utilisateur est au courant des champs obligatoires pour la création de leur compte
* Tous les champs obligatoires doivent être remplis afin de confirmer la création du compte
* Vérification des mots de passe (ils doivent tous les deux être semblable) 
* L'utilisateur doit pouvoir remplir le formulaire et le soumettre.
* La connexion à la base de données doit être établie
* Le formulaire soumit parvient à la base de données.
* Tous les champs sont enregistrées dans les bonnes tables de la base de données

## Validations fonctionnelles spécifiques à la US

## Validations génériques

# Apparence / Layout

## Emplacement

## Maquettes

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.

## Utilisation de l'API

#### Description détaillée : 
En cliquant sur un bouton inscription, l'utilisateur a accès à une page contenant un formulaire avec différents champs (nom d'utilisateur, mot de passe, âge, email, etc) afin de pouvoir accéder aux différents fonctionnalités de l'application.

## Librairies

## Impact sur la DB

* La création d'un user impactera les tables liées à ce dernier : 

# Découpage en tâches
