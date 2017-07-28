## UML Class Diagram
![project design](http://i.imgur.com/FuXrHei.png)

User   
- will be able to follow, and be followed by other users.  
- will have a userType of either admin, or regular.  

Recipe  
- will be linked to users through a userId field  

Ingredient  
- will be linked to recipes through a recipeId field

NutritionalInformation  
- will be linked to either a recipe, or a ingredient. If it is linked to an ingredient, recipeId will be null, and ingredientId will be the id of the ingredient it is linked to, and vice versa for recipes. 

Comments
- will have both a userId (who left the comment), and a recipeId (the recipe the comment was left on)
