# Présentation
Page permettant à un utilisateur de réinitialiser son mot de passe.

# User stories

## En tant qu'utilisateur ("élève ou enseignant"), je veux réinitialiser mon mot de passe:

Etant donné que je suis sur la page de connexion, je vois un formulaire de connexion, deux boutons ("Se connecter" et "Créer un compte") et un lien "Mot de passe oublié ?"

Quand je clique sur le lien "Mot de passe oublié ?".

Alors j'arrive sur la page de réinitialisation du mot de passe et je vois un formulaire contenant un champs "Adresse email"

## En tant qu'utilisateur ("élève ou enseignant"), je demande la réinitialisation de mon mot de passe :

Etant donné que je suis sur la page de réinitialisation du mot de passe et que je vois un formulaire contenant un champs "Adresse email"

Quand je saisis une adresse email au bon format et que je clique sur le bouton "Réinitialiser mot de passe".

Alors on me signale que ma demande de réinitialisation de mot de passe a bien été prise en compte et qu'un mail contenant un lien pour réinitialiser mon mot de passe me sera transmis.

## En tant qu'utilisateur ("élève ou enseignant"), je valide la réinitialisation de mon nouveau mot de passe :

Etant donné que je suis sur l'email de réinitialisation de mon mot de passe

Quand je clique sur le lien "Réinitialiser mon mot de passe" dans l'email

Alors j'arrive sur la page de réinitialisation de mot de passe avec un formulaire de saisie contenant les champs "Nouveau mot de passe", "Confirmer mot de passe" et un bouton "Valider"

## En tant qu'utilisateur ("élève ou enseignant"), je change mon nouveau mot de passe :

Etant donné que je suis sur la page de réinitialisation de mot de passe avec un formulaire de saisie contenant les champs "Nouveau mot de passe", "Confirmer mot de passe" au bon format (c'est-à-dire 8 caractères minimum avec au moins 1 chiffre et un symbole) et ils doivent être identiques.

Quand je remplis correctement tous ces champs, et que j'appuie sur le bouton "Valider".

Alors on me signale que mon mot de passe a été modifié et que je peux maintenant me connecter avec mon nouveau mot de passe, un bouton "Se connecter" est désormais affiché

# Cas d'utilisations

![Cas d'utilisations - Réinitialisation mot de passe](https://github.com/melacod/MelanieKlein_10_22122021/blob/main/cas-d-utilisations_reinitialisation-mdp.png)