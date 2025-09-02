# Gestion du menu

## Besoin du client :
- Voir toutes les pizzas  
- Voir une pizza en particulier
- Ajouter de nouvelles pizzas
- Modifier le prix
- Modifier les ingrédients
- Modifier le nom
- Supprimer une pizza

## Routes :
| Méthodes | Route | Action | Paramètres/Corps |
| :--- | :---: | :---: | ---: |  
| GET | ```/pizzas``` | Liste toutes les pizzas disponibles | |  
| GET | ```/pizzas/{id}``` | Récupère une pizza précise | ```id``` dans l'URL |
| POST | ```/pizzas``` | Ajoute une pizza | Corps JSON : ```{ "name": "Margherita", "price": 9.5, "ingredients": [...] }```  
| PATCH | ```/pizzas/{id}``` | Modifie une pizza | ```id``` dans l'URL + JSON avec les champs à modifier |  
| DELETE | ```/pizzas/{id}``` | Supprime une pizza | ```id``` dans l'URL |