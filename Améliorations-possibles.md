# GUI
* La modification de la représentation d’une porte custom. C’est-à-dire de garder en mémoire le schéma de la porte sous la forme d’un circuit de portes élémentaires. Dans ce cadre-ci, il sera facile de changer le comportement de la porte en éditant le circuit qui la représente.

* Ajouter dans la version tactile (Pattern State “Smartphone_States”) le fait de pouvoir déplacer les lignes et les colonnes.

* Modifier l’affichage de la porte contrôle afin de représenter concrètement sur la scène le fait que celui-ci contrôle toutes les portes de la ligne.

* Faire une abstraction graphique pour les portes NOT, CONTROL, SWAP, HADAMAR.

# Différents modes de jeux
## Tutoriel
Pour aider l'utilisateur, un tutoriel pourrait être fait afin d’expliquer le concept de la logique quantique et des différentes actions réalisables dans l’éditeur.

## Campagne
Pour le moment nous avons un simple éditeur. Avec celui ci, il est tout à fait possible de créer un mode de jeu, on peut par exemple avoir :

* On a des inputs de départ que le joueur ne peut pas changer, et le joueur doit, grâce aux portes, obtenir un certain résultat.
* On a les inputs et les portes de placés, le joueur doit ensuite déterminer le résultat final.
## Réalisation de circuits inter-joueurs
Il serait intéressant de réaliser une structure permettant le partage de circuits / portes custom via une interface graphique.

Cela demanderai la réalisation d'une base de donnée distante ( Mode en ligne ) afin d'ajouter et d’accéder à la liste des circuits ainsi partagés.

Par exemple, une api REST hébergée sur une page perso d’élève mit à disposition par la fac ( pour debug ) serait une solution. De plus il est aussi possible d'obtenir une base de données personnelle avec la fac.

Enfin, grâce à cet [asset](https://assetstore.unity.com/packages/tools/network/http-client-79343) il sera possible d'envoyer des requêtes facilement.

# Les circuits quantiques
* En sachant que l’évaluation des circuits correspond à des opérations entre matrices, il est possible d’optimiser celui-ci par la carte graphique.

* Détecter quels sont les qubits qui sont enchevêtrés afin de pouvoir les isoler graphiquement et optimiser le calcul de l’évaluation.

* Faire l'évaluation du circuit en utilisant le calcul symbolique.

# Persistance des données
Synchroniser les données du jeu avec le compte google du Play Store permettant ainsi une meilleure persistance de progression pour les utilisateurs.

# Conception
* La reconception de l’éditeur de façon à ce que celui-ci ne concerne qu’un circuit afin de pouvoir le gérer individuellement.

* La reconception de la navigation entre les différents circuits : lorsque l’utilisateur navigue entre ses différents environnements de tests, il s’agira de changer de scène et non de changer tous les composants de la scène courante, ce qui permettrait un gain de performances.

* La reconception de la grille des tuyaux celle-ci devrait être intégrée à la scène avec le canvas afin d'avoir plus de facilité a apporter des modifications sans avoir à utiliser des procédés compliqués. 

# Effets
Ajouter des “feedback” (son, vibreur) permettant une meilleure immersion.

