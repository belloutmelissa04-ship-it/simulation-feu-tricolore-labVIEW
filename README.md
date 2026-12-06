# Simulation d'un feu tricolore avec LabVIEW

## Présentation du projet

Ce projet consiste à développer une application sous LabVIEW permettant de simuler le fonctionnement d'un feu tricolore à l'aide d'une machine à états (State Machine).

L'architecture repose sur une boucle While, une structure Case, un Enum et un registre à décalage permettant de mémoriser et de gérer l'état courant du système.

## Fonctionnement

L'application comporte plusieurs états :

- **INIT** : initialise le système et démarre le cycle.
- **ROUGE** : allume le feu rouge.
- **ROUGE_ORANGE** : allume simultanément les feux rouge et orange.
- **VERT** : allume le feu vert pendant une durée définie.
- **ORANGE** : allume le feu orange avant le retour à l'état ROUGE.
- **STOP** : arrête proprement l'exécution du programme.

## Fonctionnalités

- Gestion des différents états du feu tricolore.
- Temporisation pour contrôler la durée de chaque état.
- Bouton STOP pour arrêter l'application.
- Bouton PIÉTON simulant une demande de traversée.
- Gestion des transitions entre les différents états.

## Outils et concepts utilisés

- LabVIEW
- While Loop
- Case Structure
- Enum
- Shift Register
- State Machine

## Type de projet

Projet universitaire en Électronique, Électrotechnique et Automatique (EEA).
