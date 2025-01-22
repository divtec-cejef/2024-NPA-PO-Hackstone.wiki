# Introduction 
Cette page wiki sert de documentation technique pour le projet Hackstone des portes ouvertes 2024 de l'EMT. 
Vous y retrouver comment le programme fonctionne mais aussi, comment faire pour modifier ou ajouter des choses dans celui-ci. 

# Programme 

## Python
Le programme python fonctionne de manière à récupérer les IDs des puces coller sur les cartes grâce à des lecteurs RFID RC-522.

## Vue.js
Le programme Vue.js est séparé en plusieurs parties, une partie server qui va permettre de récupérer toutes les informations des puces au travers du programme Python, une partie PlateauDéfense et une plateauAttaque, qui vont gérer l'affichage et les comportement des cartes selon le rôle du joueur et une partie json, dans laquelle les cartes sont crées. 
### Dossier public
Le dossier public contient l'affichage complet de la page d'accueil et il crée les pages du plateau d'attaque et du plateau de défense.

### PlateauAttaque et plateauDefense
Les deux dossier fonctionne de la même manière, tous les éléments présent à l'écran sont séparé un par un et ensuite regroupé dans un composant qui va lui aussi être regroupé avec d'autre composant afin de pouvoir tout afficher avec un seul appel dans les fichier PlateauAttaque et PlateauDefense.

Voila les principaux fichiers : 
1. Case_attaquant et case_defenseur, les fichiers case_attaquant_attaque et case_defenseur_defense permettent de représenter virtuellement les cases physique du plateau de jeu, ils vont s'occuper d'afficher les cartes posé par le joueur et de déclencher des potentiels évènements à l'arrivé de certaine cartes. 
2. Les fichiers Case_X_defenseur et Case_X_Attaquant permettent l'affichages des cases, elles possèdent leurs spécificités et ont chacune leurs propre CSS. 
3. PlateauFinalDefenseur et PlateauFinalAttaquant, ils permettent de regrouper toutes les cases nécessaire au jeu afin de n'en faire qu'un seul composant à afficher.
4. PVDefenseur_defense et PVDefenseur_attaque permettent de gérer l'affichage des boucliers correspondant aux points de vie du défenseur, il possède aussi une méthode permettant de les afficher cassé lorsque le défenseur encaisse une attaque.
5. TourAttaquant_attaque et TourAttaquant_defense, ils gèrent le nombre de tour restant à l'attaquant mais aussi ils indiquent au joueur à qui est le tour et si c'est le sien, le nombre de cartes à piocher.


# Ajouter une nouvelle carte
Pour ajouter une nouvelle carte, il vous suffit de l'ajouter dans le fichier cards.json, pour que cela fonctionne, recopiez la syntaxe des autres cartes, la carte sera ajouter dans le deck de l'ordinateur autant de fois qu'elle à d'UID différent. Lorsque vous ajouter une nouvelle carte soyez sur du noms des counters, car les fautes d'orthographe vont poser problème.

## Ajouter ou modifier les capacités d'une carte 
Les capacités des cartes comme l'Anonymous ou le super-Antivirus sont gérées dans les fichiers fonctionnaliteDefense et fonctionnaliteDefense. Pour ajouter des capacités, faites une nouvelle fonction dans le fichier que vous souhaitez, et ensuite appelez la lors de l'évènement déclencheur. Si il s'agit simplement de modification, n'oubliez pas de relancer les builds afin qu'elles s'applique. 




