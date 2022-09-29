US04 : En tant qu'utilisateur, j'aimerais pouvoir me créer un compte afin de pouvoir utiliser l'application.

# Description, intérêt et objectif

La valeur de cette US est, comme son nom l'indique, de pouvoir se créer un compte afin de pouvoir utiliser l'application. 

Les données requises sont :  

* Nom d'utilisateur
* Prénom d'utilisateur
* Adresse email utilisateur
* Mot de passe

En haut de la page à droite, nous retrouvons un logo d'utilisateur sur lequel nous pouvons soit nous connecté, soit se créer un compte. En cliquant sur créer un compte, nous arrivons sur un formulaire sur lequel nous devons remplir tous les champs requis afin de finaliser l'inscription.


Une fois la tentative de création de compte envoyé, le backend vérifie en base de données si l'adresse email est déjà utilisée. Si oui, la création du compte est impossible et l'utilisateur est informé que cette adresse est déjà utilisée.

Il doit de fait par la suite renseigner une autre adresse email afin de valider son compte

# Valeur pour le client

# Critères d'acceptation
* Formulaire fonctionnel
* L'utilisateur doit pouvoir remplir le formulaire et le soumettre.
* Le formulaire soumit parvient au serveur.

## Validations fonctionnelles spécifiques à la US

* Le compte utilisateur est créé une fois le formulaire soumis et les champs valides
* En cas d'adresse email déjà utilisée, le backend vérifie si l'adresse email est déjà présente en base de données et informe l'utilisateur si c'est le cas, demandant de rentrer une autre adresse email.
* Confirmation de la création du compte lorsque ceci est réussi

## Validations génériques

# Apparence / Layout

## Emplacement

## Maquettes

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Ecriture en base de données 
* Lecture en base de données

## Utilisation de l'API

#### Description détaillée : 
En cliquant sur un bouton inscription, l'utilisateur a accès à une page contenant un formulaire avec différents champs (nom d'utilisateur, mot de passe, âge, email, etc) afin de pouvoir accéder aux différents fonctionnalités de l'application.

## Librairies

## Impact sur la DB

* La création d'un user impactera les tables liées à ce dernier : la table utilisateur qui contiendra tous les champs lié aux utilisateurs (email, nom, prénom, email)

# Découpage en tâches

* Page d'accueil frontend disponible
* Icone cliquable en haut à droite de la page d'accueil
* Formulaire accessible en cliquant sur l'icone en haut à droite et en cliquant sur "Se créer un compte"
* Vérification des champs introduits afin de s'assurer des données introduites 
* Enregistrement des données en base de données
* Confirmation de la création du compte
