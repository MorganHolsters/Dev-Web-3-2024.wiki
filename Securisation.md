# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

### Code

Seules les personnes autorisées ont accès au code source de l'application. Il faudrait Limiter les privilèges d'accès aux dépôts de code et utiliser des solutions de contrôle d'accès telles que les gestionnaires d'identité et les contrôles d'accès basés sur les rôles.

### DB

Mécanismes d'authentification solides pour contrôler l'accès à la base de données. Seuls les utilisateurs autorisés ont accès aux données sensibles et appliquez des autorisations granulaires pour limiter l'accès aux données en fonction des besoins.

Les données sensibles sont chiffrés puis stockées dans la base de données pour les protéger contre les accès non autorisés. 

### Serveur

Configuration correcte pour minimiser les risques de failles de sécurité. Désactivation des fonctionnalités non nécessaires, application des correctifs de sécurité régulièrement et utilisation de pare-feux pour contrôler le trafic réseau.

Mettre en place des mécanismes de surveillance pour détecter les activités suspectes ou les tentatives d'intrusion sur le serveur. Journaliser les événements système et les activités des utilisateurs pour faciliter l'analyse des incidents de sécurité.

## 1.2 Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

### Code
- Injection de code
Les attaquants peuvent exploiter les failles de sécurité pour injecter du code malveillant dans l'application. Par exemple, une injection de SQL peut permettre à un attaquant d'exécuter des requêtes non autorisées sur la base de données.

- Vulnérabilités connues
Les bibliothèques tierces utilisées dans le code peuvent contenir des failles de sécurité connues. Les attaquants peuvent exploiter ces vulnérabilités pour compromettre l'application.

- Fuites d'informations sensibles 
Le code peut contenir des informations sensibles telles que des clés d'API, des identifiants de connexion ou des données utilisateur. Une mauvaise gestion de ces informations peut entraîner des fuites de données.


### DB

- Injection SQL 
Les attaquants peuvent exploiter les failles de sécurité pour injecter du code SQL malveillant dans les requêtes de la base de données, ce qui peut entraîner la divulgation ou la modification non autorisée des données.

- Fuites de données
Les bases de données peuvent être compromises en raison de configurations incorrectes, de vulnérabilités logicielles ou de pratiques de gestion des identifiants insuffisantes, entraînant ainsi des fuites de données sensibles.

- Accès non autorisé
Les attaquants peuvent tenter d'accéder directement à la base de données en contournant les contrôles d'accès, en exploitant des faiblesses dans les systèmes d'authentification ou en utilisant des techniques d'ingénierie sociale pour obtenir des informations d'identification.


### Serveur
- Déni de service (DoS) / Déni de service distribué (DDoS) 
Les attaquants peuvent tenter de submerger le serveur avec un trafic excessif, entraînant une interruption du service pour les utilisateurs légitimes.


- Exploitation des vulnérabilités du système d'exploitation ou des logiciels serveur 
Les failles dans le système d'exploitation ou dans les logiciels serveur peuvent être exploitées par des attaquants pour accéder au serveur, y exécuter du code malveillant ou le compromettre d'autres manières.

## 1.3 Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

### Code
- Validation et échappement des entrées utilisateur 
- Mises à jour régulières des dépendances 
- Gestion sécurisée des secrets et des configurations 

### DB
- Utilisation de requêtes paramétrées ou ORM 
- Chiffrement des données sensibles 
- Mise en place de contrôles d'accès appropriés 


### Serveur 
- Configuration sécurisée du serveur 
- Surveillance active des activités suspectes 
- Gestion sécurisée des identifiants et des clés 


## 1.4 Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? Quel est votre interprétation des résultats et quelles mesures ont alors été mises en place ?]

Mettre en place des outils de surveillance pour surveiller les activités de l'application, y compris les journaux d'accès, les journaux d'erreurs et les métriques de performance. 

Analyser régulièrement les journaux d'accès et d'erreurs pour détecter les tendances, les modèles de trafic anormal, les erreurs fréquentes et les tentatives d'exploitation.

Effectuer régulièrement des tests de sécurité, tels que des analyses de vulnérabilités, des tests de pénétration et des audits de sécurité, pour identifier et corriger les failles de sécurité potentielles.

Être sur que tous les logiciels, bibliothèques et composants tiers sont maintenus à jour avec les derniers correctifs de sécurité pour réduire les risques d'exploitation de vulnérabilités connues.

Appliquer des contrôles d'accès stricts et une authentification robuste pour limiter l'accès aux données sensibles et aux fonctionnalités critiques de l'application.

Concernant la surveillance et la maintenance de l'application, cela peut être pris en charge par plusieurs parties :

- Équipe de développement

- Équipe d'exploitation (DevOps) 

- Équipe de sécurité 


## 1.5 Diagramme de flux de données


# 2. Sécurisation

[Tout ce qui a été mis en place pour sécuriser l'application, le serveur, la DB, ... ]

### Code
Le repository est public ce qui est une menace mais aucun identifiant ou mot de passe n'est noté en clair

### DB
Seuls les personnes possédant les bons credentials peuvent se connecter et effectuer des opérations granulaires

Nous avons fait en sorte qu'un utilisateur ne puisse pas enregistrer le même compte pour ne pas surcharger la DB

Les mots de passe sont d'abord soumis à une fonction de hashage avant d'être enregistré dans la DB.

Les requêtes sont paramétrés. Aucun utilisateur ne peut injecter ce que bon lui semble.

### Serveur

Un utilisateur ne peut pas accéder au contenu sans s'être authentifier au préalable.

Nous utilisons les JSON Web TOken pour cela.

Un Auth Guards à été mis en place pour qu'on ne puisse pas accéder au contenu en passant pas la barre de recherche sans être authentifié.

# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

Nous avons testé en interne sans passer par des groupes extérieurs.

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

- Protection des données personnelles : Règlement Général sur la Protection des Données (RGPD) en Europe. Cela implique de recueillir le consentement des utilisateurs pour collecter, stocker et traiter leurs données personnelles, ainsi que de garantir la sécurité de ces données.

- Sécurité des transactions financières : Devoir se conformer aux normes de sécurité des données de l'industrie des cartes de paiement (PCI DSS) pour assurer la sécurité des transactions financières.

- Politique de confidentialité : Élaborer une politique de confidentialité décrivant quelles données sont collectées, comment elles sont utilisées, partagées et protégées. Cette politique doit être accessible aux utilisateurs et comprendre des informations sur les cookies, les technologies de suivi et les partenaires tiers.

- Droits des consommateurs : Respectez les droits des consommateurs, tels que le droit de rétractation pour les achats en ligne ou le droit à l'information.

- Propriété intellectuelle : L'application respecte les lois sur la propriété intellectuelle, y compris les droits d'auteur et les marques déposées.

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

Un message apparaît sur la page d'accueil indiquant que les personnes disposant d'un compte accepte que leur données soit collectées et stockées par nos soins.

Un autre message apparaît sur la page d'accueil pour informer sur le comportement à aborder (pas de publications malsaines) et des mesures prises en cas de non respect de cette consigne.

![Capture d’écran 2024-06-12 111013](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/7a3eb18d-1ae1-4947-bcf7-eee47c3e56d1)

# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]

N'ayant pas un projet abouti, il n'est pas nécessaire de se pencher sur les normes de sécurité des données de l'industrie des cartes de paiement (PCI DSS). Mais si l'on souhaite implémenter cette fonctionnalité, il sera important de les prendre en compte. 












