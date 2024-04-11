# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

Express.js est un framework minimaliste et flexible pour les applications web Node.js. Nous l'avons utilisé pour la création d'API RESTful en raison de sa simplicité et de sa grande flexibilité.

Notre API utilise MySQL comme base de données relationnelle, avec une connexion directe. Cela implique l'utilisation de requêtes SQL directes pour interagir avec la base de données.

Nous utilisons Express Router pour organiser les routes de l'API de manière modulaire et facilement maintenable.

Les mots de passe des utilisateurs sont hashés avant d'être stockés en base de données, ce qui protége les informations sensibles des utilisateurs.

Express-validator a été choisi pour valider les données d'entrée des utilisateurs, assurant l'intégrité des données.

## 2. Documentation de l'API
_Lien vers la doc, ou directement la documentation_

### Endpoint : GET auth/signup
Description : Affiche le formulaire d'inscription.

Méthode HTTP : GET

Paramètres : Aucun

Réponse réussie : Le formulaire d'inscription HTML.


### Endpoint : POST auth/signup
Description : Enregistre un nouvel utilisateur. 

Méthode HTTP : POST 

Paramètres : 
- name (string, obligatoire) : Le nom de l'utilisateur.
- email (string, obligatoire) : L'adresse e-mail de l'utilisateur.
- password (string, obligatoire) : Le mot de passe de l'utilisateur (minimum 8 caractères). 

Réponse réussie : Redirection vers la page de contenu principal (ici blog). 

Réponse d'erreur : Un objet JSON contenant les détails de l'erreur.


### Endpoint : POST auth/login
Description : Permet la connexion d'un utilisateur en  vérifiant les données introduits dans le formulaire avec celles stockées dans la base de données.

Méthode HTTP : POST 

Paramètres : aucun

En cas de succès, redirection vers la page Blog.

En cas d'échec, l'utilisateur reste sur la page de connexion avec ses données encodées et un message d'erreur HTTP 401 est jeté.


### Endpoint : GET post/
Description : Récupère tous les posts enregistrés dans la base de données. 

Méthode HTTP : GET 

Paramètres : Aucun 

Réponse réussie : Un tableau JSON contenant les détails de tous les posts. 

### Endpoint : POST post/
Description : ajoute les données fournies dans le formulaire de la page Blog dans un table de la DB et met à jour le forntend avec le nouveau post.

Méthode HTTP : POST

Paramètres : 
- title (string, obligatoire) : Le titre de al publication. (minimum 5 caractères)
- body (string, obligatoire) : Le contenu de la publication. (minimum 10 caractères)
- user (number, obligatoire) : L'id de l'utilisateur. 


### Endpoint : DELETE post/:id
Description: Supprime de la base de données le post correspondant à l'id rentré et met à jour le frontend.

Méthode HTTP : DELETE

Paramètres : aucun

Opération réussie : Supprime le post correspondant dans la DB et du frotend.

Opération échoué : Post inexistant ou utilisateur non authentifié, message d'erreur HTTP correspondant jeté.

## 3. Outils utilisés pour développer et tester l'API 

### Postman
Requête GET sur l'url : "http://localhost:3000/signup" pour vérifier la bonne communication

Requête POST en injectant : 
````
{
   "name" : "Jullien",
   "mail" : "julien@tets.com",
   "password" : "123456aaa"
}
````
Le tout en RAW et de type JSON.

### curl en console

Largement utilisé dans la console lors de la phase de débuggage des routes pour s'assurer qu'on puisse joindre correctement ces routes.