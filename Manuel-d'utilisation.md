# Lancer le projet
Afin de pouvoir lancer l'application il faudra lancer Unity, aller dans Projects -> Open -> Et vous localisez le nouveau projet (le dossier "QuantumGate" du dépot github, à l'endroit ou vous avez cloné le projet)

Une fois le projet d'ouvert il faudra aller dans le dossier "00_Scenes" et déplacer dans l'onglet "Hierarchy" les scènes "Splash" et "Menu" et enfin appuyer sur le bouton play du menu Unity situé vers le haut au milieu de l'écran.

# Modifier le projet 
Concernant la modification des scripts du projet ainsi que des objets de la scène il suffit de cliquer sur le script, l'IDE de Unity s'ouvre et il n'y a pas besoin de compiler les script Unity met à jour les modifications. 

# Debugger le projet
Il arrive parfois que vous souhaitiez faire des affichages de certaines variables, l'équivalent du printf du C est Debug.Log("message"); en Unity, n'oubliez pas d'inclure using UnityEngine afin de pouvoir appeler cette fonction qui permet de générer des affichages dans la console afin de mieux comprendre ce que font certains morceaux de codes ou de corriger des erreurs. L'affichage de la console dans Unity se fait via la commande Ctrl + Shift + C.