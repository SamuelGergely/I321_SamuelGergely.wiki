# Conception des modèles de données

## Modèle conceptuel de donnée  
<img width="691" height="351" alt="image" src="https://github.com/user-attachments/assets/6f4f4e95-b9e1-4ebc-b466-6427c086044e" />  

### Explications complémentaires  
| Valeur | Explications |  
|:---|---:|
| __xxx__ | identifiant naturel |  
| ```Ingrédients "0,n"``` | Une pizza peut avoir 0 ou plusieurs ingrédient(s) |  
| ```Pizzas "1,n"``` | Un ingrédient peut contenir 1 ou plusieurs ingrédient(s) |  

## Modèle logique de donnée  
<img width="733" height="317" alt="image" src="https://github.com/user-attachments/assets/7ae64642-1bff-47e8-b7e9-a10af05dc9c1" />  

### Explications complémentaires  
- L'association n,m a donné une table intermédiaire.  
- Les contraintes d'unicités sont respecté vis-à-vis du MCD.  
- Les types sont plus techniques, sans pour autant être les types exactes présent dans Node.js.  
- Les associations sont devenues des tables.