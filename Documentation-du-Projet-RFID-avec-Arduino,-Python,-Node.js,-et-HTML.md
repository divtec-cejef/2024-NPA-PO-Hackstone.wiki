# Documentation du Projet RFID avec Arduino, Python, Node.js, et HTML
## Description Générale
Ce projet permet de lire des cartes RFID à l'aide d'un lecteur RFID connecté à un Arduino. Les données lues par l'Arduino sont transmises à un script Python via le port série. Le script Python envoie ensuite ces données à un serveur Node.js en utilisant Socket.IO. Le serveur Node.js, à son tour, envoie les données à une application web HTML/CSS/JavaScript qui affiche les informations des cartes scannées. Les informations des cartes sont stockées dans un fichier JSON.

## Schéma de Fonctionnement
![Shéma de fonctionnement ](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/sh%C3%A9ma-fonctionnement-lecteurRFID.png)
## Fonctionnement des Composants
### Arduino
L'Arduino est configuré pour lire les données des cartes RFID via un lecteur RFID. Lorsque la carte RFID est scannée, l'Arduino lit l'UID (identifiant unique) de la carte et l'envoie via le port série.

### Script Python
Le script Python écoute le port série pour les données envoyées par l'Arduino. Lorsque les données sont reçues, le script extrait l'UID de la carte et l'ID du lecteur, puis les envoie au serveur Node.js en utilisant Socket.IO.

Socket.IO : Socket.IO est une bibliothèque qui permet une communication en temps réel entre le serveur et le client. Elle utilise les websockets pour maintenir une connexion bidirectionnelle permanente, mais peut également utiliser d'autres techniques de transport si nécessaire.

### Serveur Node.js
Le serveur Node.js reçoit les données RFID via Socket.IO. Lorsqu'une donnée est reçue, le serveur lit un fichier JSON pour trouver les informations correspondantes à l'UID de la carte scannée. Ensuite, il envoie les informations pertinentes au frontend via Socket.IO.

Express.js : Express.js est un framework web pour Node.js qui permet de créer et gérer facilement des serveurs HTTP.

Socket.IO sur le serveur : Le serveur Node.js utilise Socket.IO pour recevoir les messages du script Python et pour envoyer les informations aux clients connectés (navigateurs web).

### Fichier JSON
Les informations des cartes RFID, telles que l'UID, le nom, la description, l'image, le type, et le niveau, sont stockées dans un fichier JSON. Ce fichier est lu par le serveur Node.js pour trouver les informations correspondantes à chaque UID reçu.

### Frontend HTML/CSS/JavaScript
L'application web frontend reçoit les informations des cartes via Socket.IO depuis le serveur Node.js. Les informations reçues sont utilisées pour mettre à jour l'interface utilisateur et afficher les détails des cartes scannées.

Socket.IO sur le client : Le frontend utilise Socket.IO pour se connecter au serveur Node.js et écouter les messages. Lorsque le serveur envoie des informations sur une carte scannée, le frontend met à jour l'interface utilisateur en conséquence.

## Exemple de Scénario d'Utilisation
Scannage de la carte : Une carte RFID est scannée par le lecteur connecté à l'Arduino.

Envoi des données : L'Arduino envoie l'UID de la carte scannée et l'ID du lecteur via le port série.

Lecture des données par Python : Le script Python lit les données du port série, extrait l'UID et l'ID du lecteur, et envoie ces informations au serveur Node.js en utilisant Socket.IO.

Traitement par Node.js : Le serveur Node.js reçoit les données, recherche l'UID dans le fichier JSON pour trouver les informations correspondantes à la carte, et envoie ces informations au frontend via Socket.IO.

Affichage sur le frontend : Le frontend reçoit les informations de la carte scannée et met à jour l'interface utilisateur pour afficher les détails de la carte. Si le lecteur 7 scanne une carte, une superposition avec les détails de la carte s'affiche.
## Conclusion
Ce projet montre comment intégrer plusieurs technologies pour créer une application interactive qui lit les cartes RFID et affiche les informations en temps réel. L'utilisation de Socket.IO permet une communication efficace et en temps réel entre le serveur et le client, tandis que les technologies web standards (HTML, CSS, JavaScript) sont utilisées pour créer une interface utilisateur intuitive.