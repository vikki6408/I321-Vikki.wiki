# Routes 
une route **getPizza **qui permettra d'en sélectionner une pour par exemple l'afficher sur la piazza du moment
-> paramètre : nom de la pizza
-> retourne la pizza choisie et c'est caractéristique

une route **getAllPizza **permettant d'afficher toute les pizza
-> paramètre : aucun
-> retourne toute les pizzas et leurs infos

une route **modifyPizza **permettant de modifier les information comme le prix, le nom, les ingrédients
-> paramètre : prix, nom et ingrédient 
-> retourne les infos modifiée de la pizza

une route **createPizza **permettant d'ajouter une pizza au menu
-> paramètre : prix, nom et ingrédient 
-> retourne les infos de la pizza

une route **deletePizza **permettant de supprimer une pizza du menu
-> paramètre : nom de la pizza
-> retourne rien (la pizza dois disparaitre du menu)

# Base de donnée
contient : 
- Nom en texte
- Prix en texte
- Ingrédient en texte
