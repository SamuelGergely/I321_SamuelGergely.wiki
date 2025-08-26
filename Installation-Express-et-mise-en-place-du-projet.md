## Installation d'express et premiers pas

## Création du projet et installation express
https://expressjs.com/en/starter/installing.html
Pour commencer, il faut créer un dossier vide pour le projet avec soit la commande ```mkdir [Nom de l'app]``` ou en créant un dossier depuis l'explorateur de fichier.

Ensuite il faut lancer la première commande : ```npm init```, ceci créera un fichier "package.json" qui contiendra toutes les dépendances que vous aurez utilisez sur le projet et qui permettra à n'importe qui de simplement cloner le projet et lancez la commande ```npm install``` pour tout installer.

Ensuite installer Express avec ```npm install express```.

<img width="316.5" height="423.5" alt="image" src="https://github.com/user-attachments/assets/9f54e47f-d209-4333-8ff7-287e61610889" />

## Création squelette de l'app

Ensuite, il faut lancez la commande ```npx express-generator```, celle ci va créer automatiquement la structure de base de votre app.

<img width="430.5" height="318" alt="image" src="https://github.com/user-attachments/assets/d5b5d674-1014-4483-86b7-ac7a3d2ee79c" />


<img width="634" height="297" alt="image" src="https://github.com/user-attachments/assets/c848170b-cc0a-4f8c-8a79-f7fc5b4e324f" />

## Adaptation du squelette
À partir du squelette initialement généré, il vous faut modifier votre  architecture pour qu'il ressemble à ce qui suit.  

```
|  .env  
|  .gitignore  
|  app.js  
|  package-lock.json  
|  package.json  
|  server.js  
|--controllers  
|     - users.js
|--routes  
|     - users.js  
|--middleware  
|     - errorHandler.js  
|-¬routes  
```
