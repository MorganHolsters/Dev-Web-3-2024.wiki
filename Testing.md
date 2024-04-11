# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

Il a été choisi de réaliser des tests unitaires car cela permet de s'assurer que chaque composant de notre application fonctionne correctement et de manière isolée. 

Les tests unitaires aide à détecter les bugs dès le début du processus de développement, ce qui facilite leur résolution et réduit les coûts associés à leur correction.

Ils garantissent que chaque composant de l'application remplit correctement sa fonction, ce qui contribue à améliorer la qualité globale du code.

Ils facilitent la maintenance de notre application en servant de documentation vivante pour le code, en décrivant comment il est censé fonctionner. 

Lorsque l'on apporte des modifications au code, les tests unitaires aident à identifier rapidement si ces modifications ont des effets indésirables sur d'autres parties.


Pour l'écriture des tests, nous avons choisi Jest qui est un framework de test JavaScript.

Jest est très simple à configurer et à utiliser, ce qui le rend accessible même pour les développeurs débutants.

Il utilise une syntaxe intuitive pour définir des tests, ce qui rend l'écriture de tests plus agréable et plus efficace.

Sa rapidité d'exécution est essentiel lorsque vous exécutez une suite de tests à chaque modification de code.

De nombreuses fonctionnalités sont intégrées, telles que le mocking, les tests asynchrones et les snapshots.


# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

### Meire Julien

J'ai utilisé Jest pour la rédaction de mes tests unitaires.

J'ai implémenté 18 tests qui couvrent le middleware servant à s'authentifier. 

Ces tests unitaires peuvent vérifier si le middleware se comporte comme prévu en simulant différentes situations, telles que la présence ou l'absence de l'en-tête d'authentification, un token valide ou invalide.

Ils peuvent valider la manière dont le middleware gère les erreurs, par exemple en vérifiant si les erreurs sont correctement propagées avec le bon code d'état HTTP.

J'ai également implémenté des tests pour les controllers d'identification et de publication.

Ces tests couvrent les cas de tentatives d'indentification ou de publication avec des données erronées, vérifie la bonne inscription ou publication avec affichage.

Des conditions pour envoyer les formulaires ont été établies, seuls des champs correctement complétés peuvent être soumis. Cela me permet de ne pas écrire de code sur la validité des données encodées.

https://github.com/MorganHolsters/Dev-Web-3-2024/blob/main/backend/middleware/testMiddleware.test.js

https://github.com/MorganHolsters/Dev-Web-3-2024/blob/main/backend/controllers/auth.test.js

https://github.com/MorganHolsters/Dev-Web-3-2024/blob/main/backend/controllers/posts.test.js
 
## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

[Idem]


## 2.3 Tests end-to-end : Bilan 

[Idem] 

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

## 4.2 Etudiant 2

## 4.3 Etudiant 3

## 4.4 Etudiant 4
