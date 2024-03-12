# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : Cliente du projet, personne faisant la gestion de la newsletter et des rendez-vous

* Client connecté : Utilisateur ayant crée un compte, peut prendre des rendez-vous et consulter la newsletter

* Visiteur : Utilisateur n'ayant pas crée de compte, peut consulter la newsletter

# 2. EPICs

![](https://cdn.discordapp.com/attachments/1204429927768920130/1216878914085847120/bitmap_g483.png?ex=6601fdcd&is=65ef88cd&hm=f54138c094ce420e29a531d1a8e17cf2e59dbc028937162c4b001e3e7e419a1a&)

## 2.1. Gestion de compte utilisateurs

![](https://cdn.discordapp.com/attachments/1204429927768920130/1216878913569951805/bitmap_g480.png?ex=6601fdcd&is=65ef88cd&hm=aa58e13f5c4fc6d8b2c90e057bead724735279c7d0d9b1692bd1f1edfc13285a&)

Un utilisateur doit  être capable de créer un compte, de le supprimer ainsi que de modifier toutes ses informations personnelles liées à son compte.  
Un utilisateur avec un compte doit pouvoir se connecter et se déconnecter.  
Un utilisateur avec un compte doit avoir un moyen de récupérer ses accès en cas de perte de mot de passe.  
Pour la création de compte, l'utilisateur doit fournir une adresse mail valide et un mot de passe.  

<details>
<summary> liste US </summary>

- Inscription par formulaire   
En tant que nouvel utilisateur, je souhaite pouvoir m'inscrire en encodant mes informations personnelles, afin de bénéficier d'un compte utilisateur sur la plateforme voulue
 
- Inscription par Facebook  
En tant que nouvel utilisateur, je souhaite pouvoir m'inscrire via mes creditentials Facebook, afin de bénéficier d'un compte utilisateur sur la plateforme voulue
 
- Inscription par Instagram  
En tant que nouvel utilisateur, je souhaite pouvoir m'inscrire via mes creditentials Instagram, afin de bénéficier d'un compte utilisateur sur la plateforme voulue

- Ajout dans la DB d'un nouvel utilisateur  
En tant qu'admin du site, je souhaite une automatisation inscrire mon nouvel utilisateur dans ma DB, afin d'être sur d'être à jour sur le nombre de mes utilisateurs 

- Connexion si compte existant  
En tant qu'utilisateur possédant un compte valide, je souhaite pouvoir me connecter à la plateforme, afin de pouvoir bénéficier des fonctionnalités qu'elle propose

- Connexion via creditentials enregistrés  
En tant qu'utilisateur, je souhaite pouvoir me connecter sans encoder à chaque fois mes informations, afin de ne pas perdre de temps et d'accéder rapidement au site

- Enregistrement creditentials 
En tant qu'admin, je souhaite disposer d'un endroit sécurisé où seront stockés les cookies de connexion de mes utilisateurs, afin qu'ils se connectent rapidement sans qu'un tiers ne puissent intercepter leurs creditentials 

- Modification données personnelles  
En tant qu'utilisateur possédant un compte valide, je souhaite pouvoir modifier mes informations personnelles, afin d'être sur de pouvoir être contacté au bon numéro ou à la bonne adresse

- Modification dans la DB lors de modifs de données utilisateurs  
En tant qu'admin, je souhaite que lors de modifications de données personnelles chez un utilisateurs ces dernières soit immédiatment mises à jour dans ma DB afin de posséder des informations correctes sur mes utilisateurs 

- Ajout photo  
En tant qu'utilisateur, je souhaite pouvoir ajouter une photo de profil, afin de customizer mon compte et de me sentir unique

- modification photo  
En tant qu'utilisateur, je souhaite pouvoir modifier ma photo de profil, afin de customizer mon compte et de me sentir unique si la précédente ne me plaît plus

- ajout phrase  
En tant qu'utilisateur, je souhaite pouvoir ajouter une description pour mon profil, afin de customizer mon compte et de me sentir unique

- modification phrase  
En tant qu'utilisateur, je souhaite pouvoir modifier ma description de profil, afin de customizer mon compte et de me sentir unique si la précédente ne me plaît plus
 
- Déconnexion  
En tant qu'utilisateur, je souhaite pouvoir me déconnecter de mon compte, afin que quiconque possédant mon appareil puisse y accéder 

- Suppression du compte   
En tant qu'utilisateur, je souhaite pouvoir supprimer mon compte, afin de m'assurer que mon compte ne reste pas actif sans que je l'utilise 

- Suppression dans la DB de l'utilisateur ayant supprimé son compte  
En tant qu'admin, je souhaite que lors d'une suppression d'un compte utilisateur ce dernier soit automatiquement supprimé de la DB, afin de rester à jour sur le nombre d'utilisateurs 
</details>

![epic](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/71373002/fe6f9d5f-d6fe-4a25-ae47-39fbc7b51ed2)

## 2.2. Prise de rendez-vous
Un utilisateur connecté doit être capable de réserver une plage horaire disponible. Un administrateur doit être capable de définir des horaires et des jours précis.

![](![image](https://github.com/MorganHolsters/Dev-Web-3-2024/assets/64076952/83d80a39-7f65-44e5-9e9e-ce7b67315db6)

<details>
<summary> liste US </summary>

- en tant qu'utilisateur, je dois être capable de consulter les plages horaires disponibles

- en tant qu'utilisateur, je dois être capable de réserver une plage horaire

- en tant qu'utilisateur, je dois être capable de supprimer un rendez-vous pris

- en tant qu'administratrice, je dois être capable de consulter les plages horaires qui ont été réservé et par qui

- en tant qu'administratrice, je dois être avertis des annulations dans mon horaire

- en tant qu'administratrice, je dois être avertis des prise de rendez-vous

- en tant qu'administratrice, je dois être capable d'annuler un rendez-vous

- en tant qu'administratrice, je dois être capable de confirmer que le rendez-vous le rendez-vous as eu lieu

<details>

## 2.3. Management administrateur
L'administratrice du site doit pouvoir supprimer des comptes utilisateur, supprimer un rendez-vous pris et modifier les plages horaires disponibles.

<details>
<summary> liste US </summary>

- en tant qu'administratrice du site, je dois être capable de supprimer un compte utilisateur

- en tant qu'administratrice du site, je dois être capable de modifier les plages horaires disponibles

- en tant qu'administratrice du site, je dois être capable de supprimer un rendez-vous pris par un utilisateur

</details>

## 2.4. Gestion de newsletter/Blog (logan)

![](https://cdn.discordapp.com/attachments/1204429927768920130/1216878914312601800/bitmap_g484.png?ex=6601fdcd&is=65ef88cd&hm=7c4b59f6b345c8933539dc90b43bd75ce4a33b31a00e7a222cb46862cdfe1197&)

L'administratrice du site doit pouvoir rédiger et publier des articles sur la newsletter du site Web.
Les utilisateurs connectés peuvent lire les articles de la newsletter.

<details>
<summary> liste US </summary>

- en tant qu'utilisateur, je dois être capable de consulter la newsletter du site

- en tant qu'utilisateur, je dois être capable de consulter un article spécifique de la newsletter

- en tant qu'utilisateur, je souhaite pouvoir recevoir une notification en cas d'ajout d'un article

- en tant qu'administratrice du site, je dois être capable de rédiger et ajouter un nouvel article à la newsletter

- en tant qu'administratice du site, je dois être capable de supprimer un article de la newsletter

</details>

## 2.5. Gestion des badges
L'administratrice du site doit pouvoir ajouter des badges aux profils de certains utilisateurs remplissant certaines conditions ("premier cours", "newbie", "cavalier avancé", ...)

<details>
<summary> liste US </summary>

- en tant qu'administratrice, je dois être capable de créer de nouveaux badges

- en tant qu'administratrice, je dois être capable de supprimer des badges existant

- en tant qu'administratrice, je dois être capable de donner un badge à un utilisateur

- en tant qu'administratrice, je dois être capable de retirer un badge à un utilisateur

- en tant qu'utilisateur, je dois être capable de consulter les badges acquis

- en tant qu'utilisateur, je dois être capable de choisir le badge qui s'affiche à côté de mon profil

</details>

## 2.6. Notifications
L'administratrice doit recevoir un notification du site dans le cas où un rendez-vous est modifié ou supprimé.
Un utilisateur doit recevoir un notification dans le cas où un de ses rendez vous est modifié, dans le cas où il reçoit un badge ou si des informations sont publiées dans la newsletter

<details>
<summary> Liste US associées </summary>

- En tant qu'administrateur du site, je souhaite recevoir une notification en cas d'annulation d'un rendez-vous par un utilisateur, afin de ne pas me déplacer pour rien.  

- En tant qu'administrateur du site, je souhaite recevoir une notification en cas de modification d'un rendez-vous (cheval de l'utilisateur ou celui mis à disposition), afin d'adapter mon horaire et proposer la même durée de leçons pour tous mes utilisateurs.  

- En tant qu'utilisateur du site, je souhaite recevoir une notification en cas de modification d'un rendez-vous (problème d'horaire ou indisponibilité soudaine du matériel), afin de prendre au mieux mes dispositions et ne pas rester sans infomrations en cas de changements.  

- En tant qu'utilisateur du site, je souhaite recevoir une notification en cas d'obtention d'un nouveau badge, afin de connaître mes évolutionts et prouesses réalisés lors de ma séance.  

-  En tant qu'utilisateur du site, je souhaite recevoir une notification en cas de publication dans la newsletter, afin de me tenir informé des dernières actualités et réagir à ces dernières.  

</details>

## 2.7. (payement en ligne)


## Epic Morgan Holsters

# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté