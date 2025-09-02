# Routes 
une route **getPizza **qui permettra d'en sélectionner une pour par exemple l'afficher sur la piazza du moment.  
-> paramètre : id
-> retourne la pizza choisie et c'est caractéristique  
-> get/pizzas/{id}  


une route **createPizza **permettant d'ajouter une pizza au menu  
-> paramètre : prix, nom, image, ingrédients    
-> retourne pizzas crée 
-> post/pizzas  

une route **deletePizza **permettant de supprimer une pizza du menu  
-> paramètre : nom de la pizza  
-> retourne rien (la pizza dois disparaitre du menu)  
-> delete/pizzas/{id}  

une route **patchPizza ** qui permettra de modifier juste un élément de la liste  
-> paramètre : prix, ingrédient  
-> retourne : la modification  
-> patch/pizzas/{id}    


# Base de donnée  
contient : 2 table  
Pizzas : nom, prix, image  
Ingrédients : nom  

MCD  
<img width="639" height="267" alt="image" src="https://github.com/user-attachments/assets/0f6870ce-3930-472f-baae-c4306c3698d5" />  

MLD  
<img width="665" height="228" alt="image" src="https://github.com/user-attachments/assets/96aec83c-cf10-4070-aaf7-338a81b78b34" />


