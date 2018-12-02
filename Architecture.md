# Dossiers de travail
* Le dossier de travail principal est le dossier 'Asset' à la racine du projet.

* Le sous-dossier '00_Scenes' est utilisé pour stocker toutes les scènes.

* Le sous-dossier '01_Scripts' est utilisé pour organiser tous les scripts. Ce dossier est composé de sous dossier:

-Le dossier 00_Manager contient toutes les classes de gestion.
-Le dossier 01_GameModes contient toutes les classes utiles à la gestion des modes de jeux.
-Le dossier 02_Objects contient toutes les classes liées au objets Unity.
-Le dossier 03_Grid contient toutes les classes liées à la grille de jeu.
-Le dossier 04_DAO contient toutes les classes liées à la sérialisation des données utilisateurs.
-Le dossier 05_States contient toutes les classes concernant les states.
-Le sous-dossier '03_Plugins' est utilisé pour stocker toutes les librairies utilisées.

-Le sous-dossier 'Resources' est utilisé pour stocker les assets téléchargés de Unity.

# Architecture d'un Editor
![](https://github.com/flanjersi/QForQuantumTER/raw/master/wiki/UML.png?raw=true)

Editor, situé dans le dossier 00_Manager, est l'élément permettant l'édition de circuits, il contient la liste des circuits de la session et connait tous les élément graphiques nécessaires à la gestion des interactions utilisateur (ces éléments étant nombreux et fournis par Unity, ils ne sont pas représentés dans l'UML). Editor est le contexte des états qui implémentent EditorState et InputState.

GridBoard est la classe chargée de l'affichage d'un circuit, elle contient toutes les constantes décrivant les paramètres de cet affichage tel que le diamètre des tuyaux, la taille des portes et l'espacement des colonnes.

# InputController
Unity étant basée sur un design Entité-Composant la capture des éventements utilisateurs se fait principalement au niveaux des GameObject, ce qui ne convient pas aux besoin ergonomiques comme le déplacement de caméra et le zoom, nous avons dû développer un patron de conception Etat interagissant avec la [Touch API](https://docs.unity3d.com/ScriptReference/Touch.html) de Unity.

![](https://github.com/flanjersi/QForQuantumTER/raw/master/wiki/InputStates.png?raw=true)
Cet automate, encapsulé dans la classe InputController, notifie l'état courant de l'Editeur des évennements:

* Click
* Move
* DragStart
* Drag
* DragEnd
* DragCanceled
* Pinch

Les fichiers relatifs à InputController se situent dans le dossier 05_States/InputStates

# Ergonomie PC
Les états de l'Editor pour PC ou Smartphone se partageant la même interface, nous nous sommes contentés de les encapsuler dans leurs propres espaces de noms.

Dans l'initialisation d'un objet Editor, si la machine ne supporte pas les interactions tactiles on initialise l'état de départ par PC_States.DefaultState. Cette version utilise des menus contextuels (états nommés Select) disponibles via le clic droit.
![](https://github.com/flanjersi/QForQuantumTER/raw/master/wiki/PC_States.png?raw=true)

Les fichiers relatifs à l'ergonomie PC sont dans le dossier 05_States/PC_States.

# Ergonomie Smartphone
Dans le cas d'un support du tactile on initialise avec Smartphone_States.DefaultState.

![](https://github.com/flanjersi/QForQuantumTER/raw/master/wiki/Smartphone_States.png?raw=true)

Les fichiers relatifs à l'ergonomie Smartphone sont dans le dossier 05_States/Smartphone_States.
