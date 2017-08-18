**User to user relationship**  
  1. Log in as "alice", and go to your profile (in the top right corner of the page).  
  2. Click on the "Following" tab, and you can see users that "alice" is currently following.  
  3. Click on any of the users, which will take you to their profile.  
  4. Click the Followed (will change to Unfollow on hover) button underneath their picture to unfollow the user.  
  5. Return to the "Following" tab on alice's profile to confirm the user is gone.  
  6. Go back to that user's profile page (you can get there by typing their username after /profile/ in the url bar), and follow them again.  
  7. Confirm that they show up in alice's "Following" tab again.

**Search for domain objects**
  1. You can be anonymous or logged in for this. In the search bar in the navbar at the top of the page, type in "bacon wrapped chicken". This will search by title and ingredients.  
  2. It will take you to a search results page, which will list the relevant search results in order of popularity from the API.  

**View details for domain object**  
  1. Continuing off from the search for domain object test, click on any of the search results (the first one, because it has comments on it)
  2. It will take you to a details page for that recipe, where you can see the ingredients, go to the poster's website for instructions, and view comments that users have left. You can also see the like and share buttons if you are logged in.

**User views all domain objects related to a user**
  1. Login as anyone (alice) and go to your own profile.  
  2. It will display the "Shared Recipes" tab, where you can see all the recipes you have shared. You can also click on the "Liked Recipes" tab, which will displayed the ones you have liked.  
  3. This can be replicated on other users' profiles as well.

**User views all users related to a user**
  1. Login as anyone (alice) and go to your own profile.  
  2. It will display the "Shared Recipes" tab, select the "Followers" or "Following" tab instead. This will show the users who have followed you, or the users you are following, respectively. 
  3. This can be replicated on other users' profiles as well.  

**User to domain object relationship**  
  1. Login as anyone (alice) and search for any recipe in the search bar.  
  2. Go to the results page, and you will see a "Like" and "Share" button. Click on any of these.  
  3. Now go to your profile, and click the corresponding tab (shared recipes or liked recipes), and you will see this newly liked/shared recipe in the list.
  4. Click on any recipe in the list, and then on that page, you will see buttons that will turn red and say "Unlike" or "Unshare" when you hover over them. Click on these to unlike/unshare.
  5. Return to your profile, and confirm that the recipe is no longer in the list (shared or liked, depending on what you did). 

**Domain object to domain object relationship**  
  1. Comments are stored as domain objects, so if you search for "bacon" and click the first one in the list, you will be taken to the details page where you can see comments.
  2. Type any comment in the comment box and hit Post.  
  3. You should see the comment appear below, with an x in the top right corner indicating it can be deleted.
  4. If you want, you can delete your comment. You cannot delete other users' comments unless you are logged in as an admin.

**Admin creates a user**
  1. Log in as "admin" (password is also admin).  
  2. In the top right dropdown in the navbar, there will be a new option called "admin panel". Click on that.  
  3. This will take you to the admin control panel. Click on the "create new user" button.
  4. On the create page, fill in the fields, making sure to select a role for the user (required), and click create.
  5. You will be redirected to the admin control panel again, and confirm that the new user is now in the list.

**Admin lists all users**
  1. Same steps as admin creating a user. You will see the list of users in the admin control panel on '/admin'

**Admin updates/edits a user**
  1. Get to the admin control panel as done in previous tests.
  2. Click on the edit link on the right side of any user's name.
  3. This will take you to an admin only edit user page. You can edit the user on this page, and click update.
  4. When clicking update, it will display a "updated successfully" message at the top. You can then go back to the admin control panel, or click cancel to return (changes have been saved already), and see the updated user in the admin control panel list.

**Admin removes a user**
  1. Get to the admin control panel as done in previous tests.
  2. Click on the delete link on the right side of any user's name.
  3. You will get a pop up asking if you're sure you want to delete that user.
  4. Confirm the deletion.
  5. You should see the user get deleted and automatically be removed from the list.