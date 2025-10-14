Projet : Molécules et Organismes – EventFreeka UI Kit
Introduction

Ce projet fait suite à la création d’un kit UI.
L’objectif est de construire des molécules et organismes à partir d’un kit UI préfait (via Bootswatch / Bootstrap), afin de réutiliser ces composants dans le projet EventFreeka.

L’exercice vise à comprendre l’Atomic Design :

Les atomes = les éléments de base (boutons, couleurs, typographie…)

Les molécules = des combinaisons d’atomes (carte, commentaire, formulaire…)

Les organismes = des ensembles plus complets (section commentaires, liste de cartes, page ressource…)

Objectif du projet

Construire une bibliothèque de composants réutilisables pour la partie utilisateur d’EventFreeka à partir d’un thème Bootswatch.

Chaque molécule ou organisme sera dans une page HTML dédiée, et le style.css sera unique et partagé entre toutes les pages.

Structure du projet
ui-kit-eventfreeka/
│
├── index.html                  → page d’accueil listant tous les composants
├── navbar.html                 → molécule : barre de navigation
├── footer.html                 → molécule : pied de page
├── authentification_form.html  → organisme : formulaire d’authentification
├── banner.html                 → molécule : bannière principale et secondaire
├── cards.html                  → molécules : cartes d’événements, utilisateurs, villes
├── cards_list.html             → organismes : liste de cartes
├── comments.html               → molécule : commentaire + organisme : section commentaires
├── presentation_ressource.html → organisme : présentation d’un événement ou utilisateur
├── presentation_element.html   → organisme : section image + texte
├── custom_organism.html        → organisme libre (au choix)
└── style.css                   → feuille de style globale

Contenu à réaliser
🔹 Molécules

Navbar

Footer

Carte de présentation

Commentaire

Organismes

Formulaire d’authentification

Liste de cartes (événements / utilisateurs)

Section de commentaires

Présentation ressource

Présentation élément (image + texte)

Organisme libre de ton choix

Outil et thème

Framework CSS : Bootstrap

Thème : choisi depuis Bootswatch

Objectif : adapter le thème choisi à l’identité visuelle d’EventFreeka

