US05 : En tant qu'utilisateur, j'aimerais pouvoir avoir une fenêtre de connexion afin de pouvoir me connecter à l'application.

# Description, intérêt et objectif

Grâce à cette User Story, l'utilisateur aura la possibilité de se créer un compte ou de ce connecter via la fenêtre de connexion. L'intérêt pour l'utilisateur est d'avoir de manière simplifier accès à la création de compte.

En haut de la page à droite, nous retrouvons un logo d'utilisateur sur lequel nous pouvons soit nous connecté, soit se créer un compte. En cliquant sur "se connecter", nous arrivons sur un formulaire sur lequel nous devons remplir tous les champs requis afin de se connecter.

Les champs demandés seront :

* L'adresse email de l'utilisateur
* Le mot de passe de l'utilisateur

Une option "Mot de passe oublié?" est disponible en bas de la page du formulaire afin de pouvoir changer son mot de passe en cas d'oubli.

L'objectif est de pouvoir soit se connecter soit de se créer un compte afin d'avoir accès à l'application

# Valeur pour le client


Avoir accès à l'application afin de pouvoir se lancer ses objectifs, et pouvoir définir ses buts journaliers/Hebdomadaires/mensuels

# Critères d'acceptation

* Formulaire fonctionnel
* Vérification des champs introduits dans le formulaire
* L'email soumis ne doit pas déjà être encodé en base de données afin de permettre la création de compte
* Le mot de passe du compte doit être suffisamment complexe 
* (email de confirmation envoyé à l'adresse email renseignée)
* L'utilisateur est au courant des champs obligatoires pour la création de leur compte
* Tous les champs obligatoires doivent être remplis afin de confirmer la création du compte
* Vérification des mots de passe (ils doivent tous les deux être semblables) 
* L'utilisateur doit pouvoir remplir le formulaire et le soumettre.
* La connexion à la base de données doit être établie
* Le formulaire soumit parvient à la base de données.
* Tous les champs sont enregistrés dans les bonnes tables de la base de données

## Validations fonctionnelles spécifiques à la US

## Validations génériques

# Apparence / Layout

## Emplacement

## Maquettes

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Ecriture sur la base de données
* lecture sur la base de données

## Utilisation de l'API

#### Description détaillée : 
En cliquant sur un bouton inscription, l'utilisateur a accès à une page contenant un formulaire avec différents champs (nom d'utilisateur, mot de passe, âge, email, etc) afin de pouvoir accéder aux différents fonctionnalités de l'application.

## Librairies

## Impact sur la DB

Aucune écriture ne sera effectuée sur la base de données pour cette US. Seul la vérification du mot de passe lié aux adresses emails sera effectuée

# Découpage en tâches

* Avoir accès au logo d'utilisateur en haut à droite permettant d'avoir accès au formulaire de connexion
* formulaire demandant l'adresse email et mot de passe
* vérification des identifications de connexion à l'aide de la base de données
* Confirmation de connexion une fois cette dernière essayée, avec la confirmation ou non à l'aide de la redirection vers le profil utilisateur
