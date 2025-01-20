# Introduction 
Cette page wiki sert de documentation technique pour le projet Hackstone des portes ouvertes 2024 de l'EMT. 
Vous y retrouver comment le programme fonctionne mais aussi, comment faire pour modifier ou ajouter des choses dans celui-ci. 

# Programme 

## Python
Le programme python fonctionne de manière à récupérer les IDs des puces coller sur les cartes grâce à des lecteurs RFID RC-522.

## Vue.js
Le programme Vue.js est séparé en plusieurs parties, une partie server qui va permettre de récupérer toutes les informations des puces au travers du programme Python, une partie PlateauDéfense et une plateauAttaque, qui vont gérer l'affichage et les comportement des cartes selon le rôle du joueur et une partie json, dans laquelle les cartes sont crées. 