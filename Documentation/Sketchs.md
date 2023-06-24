# Sketchs - Folium

---

# Page principale de l’application

---
[Documentation](https://codefirst.iut.uca.fr/git/baptiste.brunet/Folium_MAUI/wiki/Documentation) ◀️ /Home/Documentation

![page principale .jpeg](Documentation/Sketchs/page_principale_.jpeg)

Cette page est la page principale de l’application, celle où l’utilisateur arrive lorsqu’il ouvre l’application. 

Elle se décompose en 4 parties principales :

- la barre de master detail à gauche
- la galerie de projets à droite
- l’aperçu du profil de l’utilisateur en haut à droite
- le logo de Folium en haut à gauche

La galerie est la partie principale de cette page, exposant les différents projets du Portofolio. Pour chaque projet, on retrouve une image l’illustrant, le nom du projet en dessous, et encore en dessous une petite description en quelques lignes résumant le projet. 

Encore plus bas, pour chaque projet, on retrouve les tags qui lui sont associés, utilisés dans le système de filtre et de tris des différents projets de l’utilisateur. 

La barre de master detail quand à elle permet tout d’abord de lister les différents projets du Portofolio. En cliquant sur le nom du projet, on accède à sa page principale. 

Sous la liste des projets existants, un bouton dépliant permet de filtrer ou trier les projets selon les tags respectifs. 

Encore en dessous, un autre bouton permet à l’utilisateur d’ajouter un nouveau projet à son Portofolio, en ajoutant une nouvelle page attitrée pour celui-ci. 
Pour finir, la barre de master detail contient un bouton de paramètres permettant de changer l’apparence de l’application ( thème clair / sombre ) et l'image de fond de la galerie.

En haut à gauche de la page, un espace est réservé pour le logo de l’application. 
Pour finir, en haut à droite de la page, au dessus de la galerie est présent un aperçu du profil de l’utilisateur, servant à l’identifier. 

En plus de sa photo de profil, de son nom et de son prénom, des boutons redirigeant vers les différents réseaux sociaux sont présents. 

Pour finir, le bouton “voir le profil” redirige vers la page de profil attitrée de l’utilisateur. 

**Déploiement du bouton “nouveau projet” :**

---

![menu nouveau projet .jpeg](Documentation/Sketchs/menu_nouveau_projet_.jpeg)

Ce bouton très important dans l’application est celui qui permet d’ajouter de nouvelles pages au Portofolio de l’utilisateur. En fonction du style de projet que l’utilisateur souhaite présenter, il a à sa disposition trois types de pages. 

La structure de ces trois types de pages est détaillée plus bas dans ce document. 

**déploiement du bouton “paramètres” :**

---

![paramètres ouverts .jpeg](Documentation/Sketchs/paramtres_ouverts_.jpeg)

ce bouton permet d’accéder à la gestion de l’apparence de l’application pour alterner entre le mode sombre et clair, à l’aide du bouton thème. 
Le bouton “Image de fond” quand à lui permet d’ajouter une image de fond qui apparaitra sous la galerie d’exposition des projets sur la page principale. 

************************************Déploiement du bouton filtrer “ :************************************

---

![filtrer ouvert .jpeg](Documentation/Sketchs/filtrer_ouvert_.jpeg)

Une fois ouvert, le bouton permet de sélectionner des tags en les cochant ou en les décochant. 

Ainsi, seul les projets ayant des tags cochés apparaitront dans la galerie. 

**Déploiement du bouton “ trier “ :**

---

![trier ouvert .jpeg](Documentation/Sketchs/trier_ouvert_.jpeg)

Ce bouton permet lui aussi de cocher des tags. En fonction de l’ordre dans lequel les tags sont cochés, les projets possédant ces tags apparaitront en priorité en haut de la galerie, par ordre croissant. 
Les projets ayant des tags n’ayant pas été cochés du tout apparaissent à la fin de la galerie. 

# Page de profil

---

![profil .jpeg](Documentation/Sketchs/profil_.jpeg)

La page de profil de l’application permet d’afficher des informations personnelles de l’utilisateur, qui ne sont pas forcément directement liées à des projets spécifiques. 

Le haut de la page est réservé à la bannière de profil choisie par l’utilisateur, sa photo de profil, son nom, son prenom et surtout une petite description de quelques lignes permettant de le présenter. 

Plus bas dans la page, sur la droite, on retrouve un encadré permettant d’exposer le parcours de l’utilisateur. Il est ainsi possible de détailler ses différentes études, formations, mais aussi expériences professionnelles, le tout classé par date, l’expérience la plus ancienne se situant en bas de la liste. 

Sous cet encadré, un autre encadré permet d’accéder au CV de l’utilisateur en cliquant dessus. 

Autre point majeur de cette page de profil, une catégorie “A propos” permet à l’utilisateur dans un texte entièrement personalisable et relativement long de se présenter, et de mettre toutes les informations qu’il jugerait nécessaire pour se faire découvrir. 

Un bouton “retour au portofolio” permet de retourner sur la page principale, tandis qu’un bouton “editer” permet de passer en mode édition pour modifier les différents éléments de la page. 

# Page de projet polyvalente

---

![projet polyvalent .jpeg](Documentation/Sketchs/projet_polyvalent_.jpeg)

Cette page est l’une des trois pages permettant d’exposer en détail un projet.

Elle se caractérise par à la fois une présence importante de texte, mais aussi d’images pour chaque bloc de texte. 

La page possède donc pour commencer une image principale illustrant le projet. En dessous de cette image est présenté en grand le nom du projet.

Un bouton “retour au portofolio” permet de retourner sur la page principale, tandis qu’un bouton “editer” permet de passer en mode édition pour modifier les différents éléments de la page.  

# Page de projet en galerie

---

![projet galerie .jpeg](Documentation/Sketchs/projet_galerie_.jpeg)

Cette page est l’une des trois pages permettant d’exposer en détail un projet.

Elle commence tout d’abord avec tout en haut l’image principale présentant le projet et le nom de celui-ci en dessous. 

Un bouton “retour au portofolio” permet de retourner sur la page principale, tandis qu’un bouton “editer” permet de passer en mode édition pour modifier les différents éléments de la page. 

Pour chaque image, il est aussi possible d’ajouter un titre ainsi qu’une très courte description de l’image. 

Le but est d’avoir une page dont le contenu principal est visuel. 

# Page de projet textuelle

---

![projet textuel .jpeg](Documentation/Sketchs/projet_textuel_.jpeg)

Cette page est l’une des trois pages permettant d’exposer en détail un projet.

La page commence par une grande image en haut de page permettant d’illustrer le projet, suivit en dessous du nom du projet. 

Un bouton “retour au portofolio” permet de retourner sur la page principale, tandis qu’un bouton “editer” permet de passer en mode édition pour modifier les différents éléments de la page. 

Pour chaque bloc de texte rajouté, on retrouve un titre et un espace pour mettre le texte.

Ce genre de page est parfaite pour présenter et détailler des projets techniques et nécessitant soit des explications poussées, soit de la documentation.

[Documentation](https://codefirst.iut.uca.fr/git/baptiste.brunet/Folium_MAUI/wiki/Documentation) ◀️ /Home/Documentation