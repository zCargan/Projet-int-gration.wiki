US04 : En tant qu'utilisateur, j'aimerais pouvoir me créer un compte afin d'utiliser l'application.

# Description, intérêt et objectif

La valeur de cette US est, comme son nom l'indique, de pouvoir se créer un compte afin d'utiliser l'application. 

Les données requises sont :  

* Pseudonyme
* Adresse email utilisateur
* Mot de passe
* Confirmation du mot de passe

Dans le menu du site, nous retrouvons un endroit afin d'arriver sur un menu ou nous pouvons soit nous créer un compte, soit se connecter à un déjà existant.


Une fois la tentative de création de compte envoyé, le backend vérifie en base de données si l'adresse email et le nom d'utilisateur est déjà utilisée. Si oui, la création du compte est impossible et l'utilisateur est informé que cette adresse ou le nom d'utilisateur est déjà utilisé est déjà utilisée.

Il doit de fait par la suite renseigner une autre adresse email ou choisir un autre nom d'utilisateur afin de valider son compte

# Valeur pour le client

# Critères d'acceptation
* Formulaire fonctionnel
* L'utilisateur doit pouvoir remplir le formulaire et le soumettre.
* Le formulaire soumit parvient au serveur.

## Validations fonctionnelles spécifiques à la US

* Le compte utilisateur est créé une fois le formulaire soumis et les champs valides
* En cas d'adresse email déjà utilisée, le backend vérifie si l'adresse email est déjà présente en base de données et informe l'utilisateur si c'est le cas, demandant de rentrer une autre adresse email.
* En cas de nom d'utilisateur déjà utilisée, le backend vérifie si le nom d'utilisateur est déjà présente en base de données et informe l'utilisateur si c'est le cas, demandant de rentrer une autre nom d'utilisateur.
* Vérification sur la complexité du mot de passe
* Vérifier que les deux mots de passe rentré (mot de passe et confirmation du mot de passe) soient bien les même
* Confirmation de la création du compte lorsque ceci est réussi

## Validations génériques

* Le taux de couverture de test de la US est supérieur à 80%
* Au moins 2 membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validé


# Dépendances techniques

## Prérequis

* serveur backend fonctionnel.
* Base de données fonctionnel.
* Ecriture en base de données 
* Lecture en base de données

## Utilisation de l'API

#### Description détaillée : 
En cliquant sur un bouton inscription, l'utilisateur a accès à une page contenant un formulaire avec différents champs (nom d'utilisateur, mot de passe, âge, email, etc) afin de pouvoir accéder aux différents fonctionnalités de l'application.

3 routes sont nécessaire :  

* Une pour vérifier si le nom d'utilisateur est disponible

* Une pour vérifier si l'adresse email est disponible

* Une pour la création du compte

## Librairies

## Impact sur la DB

* La création d'un user impactera les tables liées à ce dernier : la table utilisateur qui contiendra tous les champs lié aux utilisateurs (email, nom, prénom, email)

# Découpage en tâches

* Page d'accueil frontend disponible
* Menu de navigation disponible
* Formulaire accessible en cliquant sur le bouton sign up
* Vérification des champs introduits afin de s'assurer des données introduites 
* Enregistrement des données en base de données
* Confirmation de la création du compte
