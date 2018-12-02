# Une structure adapté pour l’intégration d’un mode de jeu
Pour pouvoir intégrer un mode campagne, c’est à dire à un mode qui correspond plus à ce qu’on attend d’un jeu vidéo, nous nous sommes inspiré de l’architecture mise en place par un autre moteur de jeu concurrent, Unreal Engine 4 puisque Unity ne propose pas de classe qu’on peut dériver pour coder un jeu.

Cette architecture, une fois adapter à notre jeu ressemble à ceci :

* Une classe GameMode qui va coder les différentes règles du jeu comme par exemple le fait qu’il y a un timer, où l’objectif à réaliser.
* Une classe GameManager qui va garder en mémoire les informations utiles que l’on doit passer entre les niveaux où qu’on doit toujours avoir (par exemple, les niveaux que le joueur à déjà réussi)
* Une classe GameState (Editor dans ce projet) qui va garder en mémoire l’état d’un niveau qui est en train d’être joué, c’est à dire, les propriétés qui change au cours d’un niveau comme l’état de la grille de jeu.
Pour plus d’information sur le GameMode et le GameState d’Unreal Engine 4, voir https://docs.unrealengine.com/en-US/Gameplay/Framework/GameMode

# Gestion des actions utilisateurs
Afin de pouvoir gérer correctement les actions réalisables par l’utilisateur dans l’éditeur de circuit nous avons décidé d'utiliser le patron de conception “State”. En premier lieu celui-ci à été conçu pour gérer les événements avec des interfaces contextuelles, soit plus adapté pour une version ordinateur. Cette version contextuelle peut être utilisé pour debug facilement sur PC.

Une deuxième version, mieux adapté à l’ergonomie attendue sur smartphone, a été créée.

Dans chacune de ces versions, l’utilisateur pourra effectuer un nombre d’actions déterminé suivant son état actuel. De plus chaque élément graphique du jeu fait référence au patron de conception développé afin de s'assurer de la validité de l’action réalisée.

# Gestion de la détection des événements tactiles
Afin de répondre au besoin d’ergonomie de l’application sur plateforme mobile, nous nous sommes heurtés à la gestion d’interactions bien plus complexes que le clic:

* le pinch (pincé) permettant de zoomer/dézoomer sur la grille de jeu.
* le drag qui, se déclenchant après un appuis prolongé, est couramment associé aux déplacement d’éléments (ici les portes).
* le move qui contrairement au drag est associé au déplacement de la caméra.

# Le menu
Le menu est une scène (une scène est un unique niveau) à part entière c’est à dire qu’il est complètement dissocié de la scène où se trouve le sandbox. Unity ne proposant pas de slider nous avons dû créer le nôtre dans la classe MenuSlider. Nous avons fait en sorte qu’il n’y ait pas besoin de toucher au code pour rajouter des slides et celles çi sont automatiquement placés au bon endroit dans le slider.

![](https://github.com/flanjersi/QForQuantumTER/raw/master/wiki/MenuSlider.PNG)

Pour en rajouter une, il suffit de créer dans Unity la slide et de la rajouter en fils de l’élément qui s’appelles “Slides”. Il faut aussi rajouter une icone en fils de l’élément Icons.

# Gestion des utilisateurs
Afin de sauvegarder la progression des utilisateurs nous avons mis en place un module permettant de sérialiser les données utilisateurs.

Celui-ci comprend entre autre une classe “UserManager” permettant la gestion des utilisateurs. Les données d’un utilisateur étant regroupé dans la classe “UserData”.

Actuellement, cette classe permet l’ajout / suppression / renommage d’utilisateur et la gestion des sauvegardes des sessions de jeux de ceux-ci.

Concernant la classe “UserData”, celle-ci à été conçue le plus simplement possible afin qu’elle soit serializable, c’est-à-dire qu’elle ne contient que des propriétés public.

En dehors des objets contenus dans le module “SerialisableClass” du projet et l’objet List de l’assembly “System.Collections.Generic” aucun objet n’est utilisé et ne doit pas être utilisé dans la classe “UserData”, dans le cas contraire la sérialisation peut ne pas se faire correctement.

Nous avons donc dû créer des objets dérivé de certaines classes externes au projet afin de les rendre sérialisable.

Cela concerne notamment la sérialisation de la classe Circuit du module QCS conçu pour la gestion du quantique. En ce qui concerne la gestion de la sérialisation un objet d’accès aux données (DAO) a été développé, il permet la serialisation / deserialisation de l’objet “UserData” dans différents formats (Xml, Json).

# Les animations
Nous avons un objet, AnimationManager où se trouvent toutes les animations que nous avons codé, permettant à n’importe quelle autre objet d’appeler les animations s’y trouvant.

Il y a les animations qui permettent de déplacer des objets d’un point a à un point b ainsi que des animations permettant de fade in et fade out des objets.

En ce qui concerne les animations de fade in et out, il faut changer le shader principal des objets qu’on veut animer. En effet, on ne peut pas changer l’opacité des objets ayant le shader par défaut.

# Librairie QCS
La librairie QCS, que nous avons développée, contient plusieurs classes :

* Qubit, State et Gate qui encapsulent les représentations de qubit, d'état (système quantique) et de porte logique
* FuncTools, classe statique qui regroupe des fonctions destinées à simplifier les opérations de calcul effectuées dans la librairie par des éléments de programmation fonctionnelle
* Circuit, classe la plus importante au sein du projet, implémente une structure de données permettant de représenter un circuit logique quantique, de plus par le biais d'un patron de conception Observer, elle permet et notifier par divers evennement la modification du circuit et ainsi mettre automatique la vue à jour.
Le calcul quantique est implémenté de manière triviale, se référer à Quantum Computation and Quantum Information de Nielsen et Chuang.