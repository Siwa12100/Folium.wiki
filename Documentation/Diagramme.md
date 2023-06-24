# Diagramme de cas d’utilisation

---

[Documentation](https://codefirst.iut.uca.fr/git/baptiste.brunet/Folium_MAUI/wiki/Documentation) ◀️ /Home/Documentation

Le diagramme de cas d’utilisation représente les liens entre les différentes fonctionnalités de l’application. 

Voici celui lié à Folium. 

![1.png](Documentation/Diagramme/1.png)

*C’est une version générale, c’est-à-dire que nous avons pas les détails liés à chacune des branches.* 

→Décrivons un peu Folium au travers de ce diagramme :

### *Légende*

- **Les flèches noires en dur** sont les branches principales, c’est-à-dire les intéractions possibles depuis la page principale.
- **Les flèches noires en pointillés** sont les branches secondaires, elles représentent les intéractions entre un cas d'utilisation A et un cas d'utilisation B.
    - Extend : Un "use case" B pointe par une flèche de type “extend” un use case A lorsqu'il est optionnel.
    - Include : Un use case A pointe par une flèche de type "include" un use case B lorsqu'il celui-ci est un sous cas d'utilisation obligatoire.
- **Les bulles bleues** représentent les différents use case de l’application.
- **Les rectangles bleus** sont des use cases particuliers mais essentiels à la bonne utilisation de l’application.
- **La colorisation en rouge** désignera (dans les prochains diagrammes) que l’on s’intéresse à une branche en particulier.

## Les utilisateurs

---

Ici nous n’avons qu’un seul type d’utilisateur, un utilisateur. 

En effet il correspond précisément à une personne utilisant l’application Folium. Étant donné que Folium est un Portfolio, l’utilisateur n’a aucune interaction avec un administrateur ou quelque autre entité.

A ce stade là de l’application, il peut ouvrir, ajouter, modifier des projets ou encore personnaliser son profil ainsi que son interface mais il ne communiquera aucune donnée à un autre utilisateur. 

## La page principale

---

Le diagramme ci-dessus représente les différentes fonctionnalités de l’application Folium. Les branches principales sont concrètement ce que peut faire l’utilisateur via la page principale.

# Description des fonctionnalités

---

## Trier les projets

---

![2.png](Documentation/Diagramme/2.png)

L’utilisateur a la possibilité de trier ses projets via un bouton “Trier”. Il pourra les trier via plusieurs critères :

- Date de création (croissant ou décroissant)
- Ordre Alphabétique (croissant ou décroissant)
- Taille du projet (croissant ou décroissant)
- Tags

Trier revient à ranger les éléments selon l'ordre sélectionner.

## Filtrer les projets

---

![3.png](Documentation/Diagramme/3.png)

L’utilisateur pourra également faire une recherche de ses projets via un bouton “filtrer”, qui lui permettra d’afficher (ou d'effacer de l'écran) certains projets selon plusieurs critères : 

- Nature du projet (format de projet)
- Taille du projet (croissant ou décroissant)
- Tags

Trier ou filtrer les projets sont des use cases minimes et ne découlent aucun autre use case.

## Afficher la liste des projets

---

![4.png](Documentation/Diagramme/4.png)

L’utilisateur peut s’il le souhaite afficher tous les projets qu’il a précédemment créé. A noter que cette liste ne peut ne pas être au premier abord visible si l’utilisateur n’a pas assez de projets.

Il peut par la suite supprimer un projet. Il devra obligatoirement confirmer la suppression.

Il peut également créer un nouveau projet. 

## Ouvrir un projet

---

![5.png](Documentation/Diagramme/5.png)

L’utilisateur, via la page principale, peut ouvrir un projet déjà existant. A la suite de cela, il peut :

- Supprimer un projet
- Retourner au menu via le logo de l’application
- Editer un projet
    - Ajouter un titre
    - Ajouter / Supprimer des tags
    - Ajouter / Supprimer une image principale
    - Ajouter / Supprimer une image au projet
    - Ajouter / Supprimer une zone de texte au projet
    - Choisir un Format de projet
    - Enregistrer les modifications
    - Retourner au menu après avoir enregistré

On peut voir ici qu'ouvrir un projet permet d'accéder à une grande partie des use cases de l'application Folium. Ces multiples liens sont un point positif car à partir d'une option l'on peut se raccrocher aux autres et ne pas dépendre d'une l'arborescence centrée sur la page principale.

## Créer un nouveau projet

---

![6.png](Documentation/Diagramme/6.png)

A partir de la page principale, l’utilisateur peut créer un nouveau projet. A partir de celui-ci, il peut :

- Choisir un format de projet
    - Ajouter un Titre
    - Chosir un format
        - le Format graphique
            - Ajouter / Supprimer une image
        - le Format graphique & textuel (polyvalent)
            - Ajouter / Supprimer une image
            - Ajouter / Supprimer une zone de texte
        - le Format textuel
            - Ajouter / Supprimer
        - Enregistrer les mofications
        - Retourner au menu après avoir enregistrer

## Voir le profil

---

![7.png](Documentation/Diagramme/7.png)

L’utilisateur peut accéder à sa page profil depuis la page principale. Il peut depuis celle-ci :
- Voir le profil
- Retourner au menu
- Editer le profil
    - Modifier la bannière du profil
    - Ajouter / Modifier un CV
    - Modifier le nom/prénom
    - Modifier le parcours
    - Modifier le A propos
    - Ajouter des réseaux
    - Enregistrer les modifications
    - Retourner au menu après avoir enregistré

On peut remarquer, de par le nombre important de use cases, que l'utilisateur a du choix en terme de personnalisation liée à son profil.

## Paramètres

---

![8.png](Documentation/Diagramme/8.png)

L’utilisateur peut également aller dans les paramètres et ainsi personnaliser son interface, par exemple : 

- Aller dans les paramètres
    - Aller dans "Image de fond"
        - Ajouter / Supprimer une image de fond
    - Aller dans "Thèmes"
        - Activer / Désactiver le mode nuit
        - Sélectionner un thème par défaut
        - Créer un thème
            - Donner un nom de thème
                - Modifier la couleur des éléments
                    - De la barre "Master Details" (autrement dit projet)
                    - De la "Top Bar"
                - Enregistrer les modifications



## Consulter un réseau social

---

![9.png](Documentation/Diagramme/9.png)

L'utilisateur a la possibilité de consulter un de ses réseaux via les boutons liés aux réseaux tels que : Twitter, Instagram, Facebook, LinkedIn ...

[Documentation](https://codefirst.iut.uca.fr/git/baptiste.brunet/Folium_MAUI/wiki/Documentation) ◀️ /Home/Documentation