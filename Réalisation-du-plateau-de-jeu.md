# Réalisation du plateau de jeu
Le jeu lors des portes ouvertes se jouera en joueur contre ordinateur, pour cela il nous faut un plateau.

Pour permettre à l’ordinateur de savoir quelle carte est posée sur le plateau, nous avons décider de placer des lecteurs RFID sous les cases jouables. Les cartes auront une puce que les lecteurs pourront détecter et ensuite renvoyer un ID à l’ordinateur. 

Pour la réalisation du plateau nous avons demandé aux électroniciens quelle était la façon la plus simple pour regrouper les lecteurs et nous en sommes venu à la conclusion qu’un connecteur poser sur l’Arduino serait le plus efficace car un circuit imprimer serait trop compliqué et trop cher à réaliser. Nous avons donc pris un Arduino méga 2560 afin de pouvoir faire fonctionner les 7 lecteurs sur un seul Arduino mega 2560 car un simple Arduino uno ne permettait pas d’en lire 7 à la fois.

**Plateau :**


![Plateau de jeu](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/src/img/Plateau.png)


![Plateau de jeu avec connections](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/plateauJeuConnections.png) 


# Fonctionnement du plateau 
Les case deck et cimetière n’on pas de fonctionnalité particulière si ce n’est poser son deck et son cimetière. Pour ce qui est des cases zones de cartes, elles permettent de poser une carte afin de pouvoir soit se défendre, soit attaquer. Pour la zone d’attaque elle permet au hacker d’attaquer les défense de son adversaire, pour cela il faut simplement poser la carte sur la zone, une fois scanner une animation apparaitra à l’écran et attaquera les cartes de l’adversaire. Une fois l’animation terminée la carte peut être soit envoyée au cimetière, soit reposer sur une zone de carte. Pour la zone information sur une carte, elle permettra comme son nom l’indique d’obtenir des informations détaillées sur la carte choisie. Pour finir la carte terminer son tour permettra de passer la main à son adversaire en scannant une carte créer uniquement pour cette fonction.

# Matériel 
Pour ce qui est du matériel, nous avons acheté un Arduino Mega 2560 ainsi que des câbles permettant de relier les lecteurs rfid au connecteur branché sur l'arduino.

Les lecteurs rfid sont ceux qui ont été utilisé lors des portes ouvertes 2023, nous avons du faire des tests afin d'avoir uniquement des lecteurs fiables à 100% car certains d'entre eux ne fonctionnaient pas correctement.
 
Le plateau de jeu physique a été réalisé en collaboration avec les dessinateurs qui on pu nous faire un plateau en plexiglass afin de de permettre aux visiteurs de voir tous les branchements et toutes l'électronique présente dans le plateau.

