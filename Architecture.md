# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1
.1 Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

![orga](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/bfee39a6-2682-4f95-8c84-a6767f3732e5) 


## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

![image2](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/439c0418-0309-4c7f-ba9e-97555800768c)


## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

Un utilisateur arrivera sur la page d'accueil. 

Il aura le choix de s'inscrire comme nouveau membre ou de se connecter si il possède déjà un compte.

A ce stade, l'onglet pour accéder au contenu, la page blog, est cachée et impossible à accéder en passant par la barre de recherche.

Nous générons un JSON Web Token pour tout utilisateur, permettant de les authentifier et de s'assurer de leur connexion (appartenance aux membres).

Les informations d'inscription sont enregistrés dans une base de donnée (pour l'instant en local) avec hashage du mot de passe. 

La connexion se fait en comparant les informations fournies dans le formulaire avec les informations stockées.

Une fois la connexion validée, l'utilisateur arrive sur la page de publication ou il peut consulter tous les posts et en publier.

Un post est enregistré dans une autre table de la DB en prenant les informations du post (titre et contenu) ainsi que l'id de son auteur.

Cela permet de vérifier quel utilisateur consulte les posts et lesquels sont de sa main. Cela lui permet de supprimer ces derniers mais il ne peut toucher aux autres.

Un utilisateur peut se déconnecter, ce qui supprime son token de session et le redirige vers la page de connexion en cachant de nouveau la page Blog.
## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]


![orga2](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/e5cbe147-4b14-4bc3-9d56-1e01b7da2007)

![orga3](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/3c0a8290-df5c-4d75-a024-ecb631b26548)

![orga4](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/79e732d9-81a9-4a3f-9936-195a35ac936f)


## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

Le résultat actuel ne correspond pas aux idées de départ de notre groupe. 

Jonas qui s'est chargé des schémas, est doué pour le graphisme et a créé de très beaux résultats en adéquation avec les demandes de notre cliente.

Cependant, étant le seul (Meire Julien) à travailler sur l'implémentation, je me suis focalisé sur les fonctionnalités et non sur l'esthétique. 


### Page d'acceuil

![Capture d'écran 2024-04-11 101245](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/1e3eb9ef-a89a-4e94-968b-c734e07f9ff5)

### Page d'inscription

![Capture d'écran 2024-04-11 101306](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/99c951a7-468b-4dc4-8317-3b3f9f52f99c)

### Page de connexion

![Capture d'écran 2024-04-11 101317](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/63ead30e-6b73-47c5-999c-d7b6d44552be)

### Page de publication 

![Capture d'écran 2024-04-11 101538](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/8a89dccb-d40f-4f03-99b3-a88e585603f2)


![Capture d'écran 2024-04-11 101600](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/50d601c2-9603-45db-9af0-78185a31c3a2)

