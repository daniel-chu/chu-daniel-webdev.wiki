### APIs
* Food2Fork for Recipes
* Nutrionix for Nutritional Information

### Description
Many recipe sites do not have nutritional information to go along with their recipes and ingredients, and those that do, do not offer the ability to switch out items and view the updated nutritional information.

This project will aim to create a website that will be used to store recipes that can be customized, along with their nutritional information. These recipes will be able to be shared and commented on by other users. Users will be able to either create new recipes, or search for existing ones through the use of APIs.

After selecting/creating a recipe, the instructions will be stored, as well as the ingredients for that recipe. The user will then be taken through the ingredient list, with each ingredient being searched automatically with the Nutrionix API to retrieve nutritional information. They can choose the best match for the ingredient, and then save that information for that ingredient. They will also be offered the option to enter custom nutritional info if they cannot find a good match. The app will then sum up all the ingredients and give the whole recipe nutrition information that can be easily viewed/accessed later on.

Users will also have the option to switch out ingredients, adjust the nutritional information, and save the edited recipe. Upon switching an ingredient, the user will be taken through the same process of automatically searching the ingredient, and being able to select the most accurate result.

There will be a social aspect to the web application as well, where users may share recipes they like with other users, and follow other users and see what recipes they are using and creating. They may also rate and leave comments on recipes, such as what they thought about the recipe, things that could be improved, alternative ingredients, etc. 

### Potential Domain Objects

* Recipe  
    - A recipe will have a one to many relationship with ingredients  
    - A recipe will have a one to one relationship with its nutritional information  
* Ingredient  
    - A recipe will have a one to many relationship with ingredients  
    - An ingredient will have a one to one relationship with nutritional information for that ingredient  
* Nutritional Information  
    - An ingredient will have a one to one relationship with nutritional information for that ingredient  
    - A recipe will have a one to one relationship with its nutritional information  
