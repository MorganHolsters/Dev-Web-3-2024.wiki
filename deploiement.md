# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Heroku 

Capable de lancer le backend et le frontend sur le même serveur (en théorie). J'ai réussi à compiler et et push l'application sur le git de Heroku. Ensuite, que des problèmes. 

1) J'ai réussi à obtenir la page racine du site mais impossible d'accéder aux autres. Erreur 404

2) En voulant apporter des corrections, j'ai fait pire que mieux et maintenant je n'ai que des erreurs  
https://chevalhala-ce2e0d1120dd.herokuapp.com/

5€ par mois

## 2. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

## 3. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

A chaque push sur la branche main, un nouveau déploiement à lieu.

Le site est accessible tout le temps.

## 4. Automatisation (CI/CD)

