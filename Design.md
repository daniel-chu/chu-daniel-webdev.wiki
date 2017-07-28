## UML Class Diagram
![project design](http://i.imgur.com/FuXrHei.png)

This is designed so that all recipes will be unique to one user, so when one user decides to use and edit a recipe someone else shared, they will create their own copy. Ingredients are unique to the recipe, because people may choose different quantities, and different nutritional facts, based on brand or other small subtleties. There would be no need to reuse the ingredient objects across recipes.

**User**   
- will be able to follow, and be followed by other users.  
- will have a userType of either admin, or regular.  
- the many to many relationship of following/followed by will probably be stored using a junction table

**Recipe**  
- will be linked to users through a userId field  
- a user may have 0 - many recipes

**Ingredient**  
- will be linked to recipes through a recipeId field
- a recipe may have 1 - many ingredients

**NutritionalInformation**  
- will be linked to either a recipe, or a ingredient. If it is linked to an ingredient, recipeId will be null, and ingredientId will be the id of the ingredient it is linked to, and vice versa for recipes. 
- all recipes or ingredients can only have 1 NutritionalInformation

**Comments**
- will have both a userId (who left the comment), and a recipeId (the recipe the comment was left on)
- there may be 0 - many comments on a recipe, or 0 - many comments left by a user