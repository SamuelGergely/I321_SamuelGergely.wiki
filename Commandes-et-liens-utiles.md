Pour lancer le projet : ```node app.js```

Liste des réponses http : https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status

Si vous souhaiter retirer un fichier du cache pour pouvoir ensuite l'ignorer dans le ```.gitignore``` :  
```git rm --cached .env```  
error: the following file has staged content different from both the  
file and the HEAD:  
    .env  
(use -f to force removal)  

La première commande risque de ne pas fonctionner, ajouter un ```-f``` pour "forcer" la suppresion du cache.  
```git rm --cached .env -f```