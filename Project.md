Link to project's github repository: https://github.com/daniel-chu/recipe-tracker-webdev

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
    - A recipe has a one to many relationship with ingredients
    - A recipe has a one to one relationship with its nutritional information  
* Ingredient  
    - An ingredient has a many to one relationship with recipes 
    - An ingredient has a one to one relationship with its nutritional information
* Nutritional Information  
    - An ingredient has a one to one relationship with its nutritional information 
    - A recipe has a one to one relationship with its nutritional information  
* Comments
    - A comment has a many to one relationship with recipes

### Potential User Roles

* Regular User
    - Goals  
        - Be able to search, create, and edit recipes  
        - Be able to view and edit nutritional information for those recipes  
        - Be able to comment on and rate recipes  
    - Relationships with other Users  
        - Be able to follow other users  
        - Be able to comment on recipes  
    - Relationships with Domain Objects  
        - A user can have many recipes  
        - A user can have many comments  

* Verified Recipe Posters
    - Goals  
        - Be able to post recipes to a global feed
        - Be able to create, edit, remove their own recipes  
        - Be able to get feedback on their recipes from other users  
    - Relationships with other Users  
        - Be able to follow other users  
        - Be able to comment on recipes  
    - Relationships with Domain Objects
        - A verified poster can have many posted recipes
        - A verified poster can have many comments

* Group Owners
    - Goals
        - Be able to create a group for sharing recipes
        - Be able to moderate this group
        - Be able to create, edit, remove their own recipes
    - Relationships with other Users
        - Be able to approve and remove users to groups they own
        - Be able to follow other users
    - Relationships with Domain Objects
        - A group owner can have many groups
        - A group owner can have many recipes