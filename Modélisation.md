# Routes 
une route **getPizza **qui permettra d'en sélectionner une pour par exemple l'afficher sur la piazza du moment.  
-> paramètre : nom de la pizza  
-> retourne la pizza choisie et c'est caractéristique  
-> get/pizzas/:id  

une route **getAllPizza **permettant d'afficher toute les pizza  
-> paramètre : aucun  
-> retourne toute les pizzas et leurs infos  
-> get/pizzas  

une route **modifyPizza **permettant de modifier les information comme le prix, le nom, les ingrédients  
-> paramètre : prix, nom   
-> retourne les infos modifiée de la pizza  
-> put/pizzas/:id  

une route **createPizza **permettant d'ajouter une pizza au menu  
-> paramètre : prix, nom  
-> retourne les infos de la pizza  
-> post/pizzas  

une route **deletePizza **permettant de supprimer une pizza du menu  
-> paramètre : nom de la pizza  
-> retourne rien (la pizza dois disparaitre du menu)  
-> delete/pizzas/:id  

une route **patchPizza ** qui permettra de modifier juste un élément de la liste  
-> paramètre : le nom de la pizza, l'élément a modifier
-> retourne : la modification
-> patch/pizzas/:id  

Toute les mêmes routes existeront pour les ingrédients.

# Base de donnée  
contient : 2 table  
Pizzas : nom, prix, image  
Ingrédients : nom  

MCD  
<img width="787" height="357" alt="image" src="https://github.com/user-attachments/assets/23bfdac4-49bb-49e0-9e93-365a5cda83d2" />  

MLD  
<img width="841" height="293" alt="image" src="https://github.com/user-attachments/assets/230c9676-4b9c-427b-bbf6-ed1708fa63ab" />


