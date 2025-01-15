# Manuel utilisateur
  

---

## Table des matières  
1. [Matériel nécessaire](#matériel-nécessaire) 
2. [Lancer le programme IntelliJ](#lancer-le-programme-intellij)  
3. [Lancer le programme depuis un nouvel ordinateur](#lancer-le-programme-depuis-un-nouvel-ordinateur)  
4. [Démarrer le programme PyCharm](#démarrer-le-programme-pycharm)  
5. [Afficher le jeu sur la page web](#afficher-le-jeu-sur-la-page-web)  
6. [Modifications](#modifications)  
7. [Bugs au lancement](#bugs-au-lancement)  
   - [Build de plateauAttaque, plateauDéfense et informationCarte](#build-de-plateauattaque-plateaudéfense-et-informationcarte)  
   - [Lancement du programme PyCharm](#lancement-du-programme-pycharm)  
 

---


## Matériel nécessaire  
- Un ordinateur fonctionnel avec PyCharm et IntelliJ installés 
- Un plateau de jeu  
- Un deck de cartes d’attaque et un de défense  
- Deux écrans  

---

## Lancer le programme IntelliJ  
Pour lancer le programme correctement :  
1. Démarrez l’application **IntelliJ**.  
2. Une fois dans celle-ci, lancez le fichier `server.js` en cliquant sur la flèche (assurez-vous que le texte à gauche de la flèche indique **"current file"** ou **"server.js"**).  

![Lancer programme IntelliJ](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/LancerProgramme.png)
---


## Lancer le programme depuis un nouvel ordinateur  
Pour lancer le programme sur un nouvel ordinateur :  
1. Modifiez le chemin des builds dans le fichier `package.json`.  
2. Remplacez **"C:\\Users\\admin\\IdeaProjects"** par votre chemin local jusqu’au dossier `2024-NPA-PO-Hackstone`.
3. Lorsque vous essayez de lancer les builds pour la première fois sur un nouvel ordinateur, vous aurez peut-être besoin de le faire depuis le fichier package.json, si c'est le cas, une flèche permettant de lancer le build devrait être présente à gauche de la ligne.  

Si vous placez le projet dans `IdeaProjects`, il vous suffit de remplacer **"admin"** par votre nom d’utilisateur.  

![Changer chemin builds](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/CheminBuild.png)


---

## Démarrer le programme PyCharm  
Pour lancer le programme PyCharm :  
1. Démarrez l’application.  
2. Cliquez sur la flèche en haut à droite.  

![Lancer programme PyCharm](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/LancerProgPyCharm.png)


Pour l’Arduino, seul ce programme est nécessaire. Le programme permettant de scanner et récupérer les UIDs des puces est déjà intégré dans l’Arduino et se lance automatiquement lors du branchement.  

---

## Afficher le jeu sur la page web  
Pour afficher le jeu :  
1. Ouvrez le fichier `page_accueil.html`.  
2. Cliquez sur l’icône Google.  
3. Affichez cette page en plein écran sur le grand écran en appuyant sur **F11**.  

![Lancer page d'accueil](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/LancerPageAccueil.png)

Sur un second écran :  
1. Ouvrez une autre page Google.  
2. Recherchez **localhost:3003** pour afficher la page d’information.  

**Remarque :**  
- Permettez aux visiteurs de choisir leur camp.  
- Après chaque partie, utilisez le bouton **menu** pour revenir à la page d’accueil.  
- Si un écran blanc s’affiche après le choix du camp, relancez les builds et réessayez.  

---


## Modifications  
Pour effectuer des modifications dans le programme :  
1. Réalisez les modifications souhaitées.  
2. Lancez les builds des plateaux : cliquez sur la flèche en haut à droite et sélectionnez **"build:plateauAttaque"** et **"build:plateauDefense"**.  
3. S'ils n'apparaissent pas, référez-vous au paragraphe [lancer le programme depuis un nouvel ordinateur](#lancer-le-programme-depuis-un-nouvel-ordinateur)

![Choisir build IntelliJ](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/ChoisirLancement.png)

**Remarque :**  
Chaque composant a son propre CSS. Modifier un composant n’affectera pas tous les autres.  

Lorsque les builds sont terminés, une console s'affiche en bas de l’écran. Si tout se passe bien, elle indiquera que l’opération est terminée. En cas de problème, elle affichera : **"Process finished with exit code 1"**, ce qui signifie que le programme n’a pas démarré correctement.  

![Lancer programme IntelliJ](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/ResultatBuild.png)


---

## Bugs au lancement  

### Build de plateauAttaque, plateauDéfense et informationCarte  
En cas de problème lors du lancement d’un build :  
1. Relancez le build.  
2. Si le problème persiste, vérifiez le code pour identifier d'éventuelles modifications non prévues.  

### Lancement du programme PyCharm  
Si le programme ne démarre pas :  
1. Si c’est la première tentative, relancez simplement le programme.  
2. Vérifiez que `server.js` fonctionne sur IntelliJ.  
3. Assurez-vous que `serial_port` est initialisé à **COM3** et que la prise USB est branchée à l’arrière droite du NUC.  

![Port du NUC](https://github.com/divtec-cejef/2024-NPA-PO-Hackstone/blob/Master/img_wiki/PortNUC.png)


**Conseils :**  
- Testez une carte à chaque étape pour valider le fonctionnement.  
- Si le programme s’arrête tout seul (ex. à la pause de midi), relancez-le.  
- Si un lecteur ne fonctionne pas, débranchez et rebranchez l’Arduino, puis relancez le programme.  



