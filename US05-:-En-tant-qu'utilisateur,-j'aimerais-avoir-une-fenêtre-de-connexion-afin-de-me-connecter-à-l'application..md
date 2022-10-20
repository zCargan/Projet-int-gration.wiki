US05 : En tant qu'utilisateur, j'aimerais avoir une fenêtre de connexion afin de me connecter à l'application.

# Description, intérêt et objectif

Grâce à cette User Story, l'utilisateur aura la possibilité de se connecter via la fenêtre de connexion. L'intérêt pour l'utilisateur est d'avoir de manière simplifier accès à la connexion.

En haut de la page à droite, nous retrouvons un logo d'utilisateur sur lequel nous pouvons soit nous connecter, soit se créer un compte. En cliquant sur "se connecter", nous arrivons sur un formulaire sur lequel nous devons remplir tous les champs requis afin de se connecter.

Les champs demandés seront :

* L'adresse email de l'utilisateur
* Le mot de passe de l'utilisateur

Une option "Mot de passe oublié?" est disponible en bas de la page du formulaire afin de pouvoir changer son mot de passe en cas d'oubli.

L'objectif est de pouvoir soit se connecter soit se créer un compte afin d'avoir accès à l'application

# Valeur pour le client

5/10 : Cette US est nécessaire pour une application finie, cependant l'application peut fonctionner sans dans un premier temps.

# Complexité de la US

7/10 : la US n'est pas très compliquée tant qu'on n'implémente pas les cookies. Ces derniers rendent la US plus compliquées.
Cette US devrait prendre 5 heures à être implémentée.

# Critères d'acceptation

* Formulaire fonctionnel
* L'utilisateur doit pouvoir remplir le formulaire et le soumettre.
* Vérification des champs introduits dans le formulaire
* Vérification des mots de passe (ils doivent tous les deux être semblables) 
* Vérification des emails (ils doivent tous les deux être semblables) 
* (email de confirmation envoyé à l'adresse email renseignée)

## Validations fonctionnelles spécifiques à la US

## Validations génériques

# Apparence / Layout

## Maquettes

![image](https://user-images.githubusercontent.com/75644069/196889819-467dcec0-bd29-43e9-b819-475f2a0aa9c4.png)

![image](https://user-images.githubusercontent.com/75644069/196889714-8e1b1588-beca-4b3d-be89-f7fff973cfb2.png)

# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Ecriture sur la base de données
* lecture sur la base de données
* La connexion à la base de données doit être établie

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
