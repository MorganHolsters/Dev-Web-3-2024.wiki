# Résumé coaching 6.b
```diff
ORGANISATION DU GROUPE [A COMPLETER CI-DESSOUS]
+ Le groupe présente sur le wiki la manière dont le groupe s'organise : planification des échanges et rencontres, déroulement et timing des réunions et séances de travail, outils de communication utilisés, …
+ Le groupe applique au quotidien l'organisation décrite dans le wiki
+ L'ambiance est bonne dans le groupe et chacun a l'occasion de s'exprimer et de s'investir.


WIKI ET COACHING [A VERIFIER]
+ Le wiki est correctement complété au fur et à mesure
+ Les coachings sont bien préparés à l'avance, pour rapidement présenter les points prioritaires du jour et poser les bonnes questions
+ Le fichier de suivi est bien complété par tous les membres du groupe avant chaque coaching
+ La bibliographie est bien présentée, présente des liens intéressants et montre que les étudiants se sont bien documentés. 
+ Les ressources sont directement référencées dans le texte lorsque cela fait sens. 
+ Le groupe n'attend pas : s'il a des questions techniques, il les pose d'abord directement sur le chat.

GIT [A VERIFIER]
+ Le groupe applique concrètement le workflow git prévu

GESTIONNAIRE DE TACHES [A COMPLETER CI-DESSOUS ET VERIFIER]
+ Les colonnes du gestionnaire de tâches sont appropriées (Backlog, todo, doing, to review, Done...)
+ Les tâches dans le gestionnaire sont appropriées et dans le bon état
+ Chacun s'assigne lui-même ses tâches et les place dans les bonnes colonnes.
+ Tout travail réalisé par un étudiant se trouve bien en tant que tâche dans le gestionnaire.
+ On peut facilement faire la différence entre les US et les tâches techniques ou autres.


TEMPS [A VERIFIER]
+ Pour ce projet il est possible de savoir combien de temps a été passé sur quelles parties du projet (backend, DB, API, frontend, test, analyse, + + + réunion, formation, rédaction, ...)
+ Il est possible de savoir combien de temps chaque membre a travaillé sur le projet.

OUTILS communication, développement, partage et autres [A COMPLETER CI-DESSOUS]
+ Le groupe présente les outils qu'il utilise pour communiquer, partager des fichiers, assurer les réunions, etc…
+ Le groupe présente les outils qu'il utilise pour développer
+ Le groupe présente éventuellement d'autres outils utilisés et présente leur utilisation


QUALITE DU CODE [A COMPLETER CI-DESSOUS]
+ Un linter est connu, utilisé et maitrisé
+ Une convention de codage a été définie et documentée sur le wiki
+ Le code respecte la convention de codage, le style est uniforme
+ Le code respecte les bonnes pratiques de programmation (nommage des variables, limitation du niveau d'imbrication, etc.)
+ Le code est adéquatement documenté, éventuellement selon la programmation par contrat (pré/post conditions)
+ Le code est lisible et facilement compréhensible par un développeur non impliqué dans le projet
+ Le groupe a mis en place des reviews de code systématiques et peut le démontrer
```

# 1. Organisation du groupe

Une réunion est planifié chaque mercredi matin pour débriefer du coaching de la veille et s'organiser pour la suite.

Notre groupe utilise l'outil  Discord pour communiquer et planifier.

Plusieurs canaux ont été créés pour échanger sur différents sujets et que le tout soit structuré. 

Nous avons un canal général, un pour les planifications des réunions, un pour les changements à apportés au wiki, un pour les retours clients, un pour les retours des coachings et un dernier pour se partager des liens et ressources utiles.

Chacun à l'occasion de parler et de choisir ce qu'il a envie de faire. Aucune discorde lié à la répartition des tâches.

## Réunion 1 : 14/02
il faut organiser une réunion avec le client.  
faire des maquettes canvas pour conceptualiser le projet pour montrer au client  
mettre en place quelque chose où la clients peut définir les plages horraires disponibles sur les leçons et de permettre aux clients de réserver via le site.  
Il faut que le site web soit en format mobile en priorité.  
On va attendre la réunion client avant d'attribuer les EPICS aux membre du groupe et avant de découper les EPICS en US  

### EPICs
1. Création de comptes utilisateurs
2. Gestion de compte par les utilisateurs
3. Prise de rendez-vous
4. Mangement administrateur
5. Gestion de newsletter/Blog
(6. payement en ligne)

### Planification réunion client
on planifie une réunion client aujourd'hui pour valider les EPICS, la prochaine réunion client aura pour but de montrer des maquettes de projet (canvas)

### Planification next réunion groupe
Répartir les EPICS en étudiant et valider la découpe des EPICS en US


# 2. Ambiance dans le groupe

_[Est-ce que tout se passe bien ? Quels problèmes avez-vous rencontrés ? Comment le avez-vous résolus ? Est-ce que tout le monde a l'impression que le groupe est suffisamment organisé ? Que les autres travaillent suffisamment ? Sinon, quelles solutions aimeriez-vous mettre en place ?]_

# 3. Outils utilisés

## 3.1 Gestionnaire de tâches

Nous avons suivi les consignes de notre professeur coach. Ainsi, les tâches possèdent toutes un type et sont reprises dans une certaine EPIC.

Elles sont reprises dans les bonnes colonnes. Possèdent toutes une date de début et un temps estimé de réalisation. Les tâches finies possèdent également une date de fin et le nombre d'heures réel que cela a demandé.

Aucune personne ne désigne qui doit faire quoi. Chacun travaille sur ce qu'il veut mais communique pour que deux personnes ne travaillent pas sur la même chose.

Nous essayons de créer une branche par US. Si des US sont liées, elles peuvent se retrouver sur la même branche mais alors on créera des issues pour retrouver facilement les commits liés.

## 3.2 Gestionnaire de temps

Le groupe utilise Clockify pour mesurer le temps investi.

Cette pratique étant nouvelle pour nous, nous ne l'utilisons pas parfaitement.

Nous oublions souvent d'activer le tracking lorsque l'on commence à travailler et nous suivons uniquement le temps total passé sur le développement. Pas sur le wiki, la recherche, réunion). 


## 3.3 Outils de communication et de partage

Discord

## 3.4 Outils de développement

VsCode pour l'IDE.

Jest pour les test.

_[IDE, extensions, test, etc...]_

## 3.5 Autres outils

_[Quels autres outils ont été utilisés?  Pourquoi?]_


# 4. Qualité du code

_[Explication des conventions de codage, description des outils de "linting" et de tout ce qui a été mis en place pour s'assurer de la qualité du code produit.]_

## Express 
- Utilisation de l'indentation à 2 ou 4 espaces.
- Utilisation de noms de variables et de fonctions explicites et significatifs.
- Respect des conventions de nommage (par exemple, camelCase pour les variables, PascalCase pour les classes).
- Organisation logique des routes, middlewares et contrôleurs.

## Angular 
- Utilisation de l'indentation à 2 ou 4 espaces.
- Utilisation de noms de composants, services et variables explicites et significatifs.
- Respect des conventions de nommage Angular (par exemple, kebab-case pour les noms de fichiers de composants, camelCase pour les noms de propriétés).
- Organisation logique des modules, composants et services.