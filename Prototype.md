Link to project's github repository: https://github.com/daniel-chu/recipeat

# Prototype

The project, currently a prototype, can be found at this [link](http://recip-eat.herokuapp.com/). You can test the relationships by following the directions below. Data is not persisted yet so do not refresh while in the middle of testing something.

### User to user relationships
A user may follow other users. There is mock data representing Alice following Bob already, but you can test this by:
1. log in as Bob (username: bob, password: bob)
2. go to Alice's profile page (#!/profile/alice)
3. click the follow button underneath the profile picture placeholder
4. go back to Bob's profile page (top right corner of the navbar), and click the "Following" tab to see "alice" in the list.
5. go back to Alice's profile page (#!/profile/alice) and click the "Followers" tab to see "bob" in the list.

### User to domain object relationships
A user may like, or share a recipe. It will display accordingly in their profile page. You can test this by:
1. log in as Alice (username: alice, password: alice)
2. use the search bar and find any food you want, and click a result
3. if you are logged in, there should be "like" and "share" buttons underneath the title/publisher. click these.
4. go to your profile (top right corner of navbar) and tab through the Liked Recipes and Shared Recipes tabs to see the recipe you just liked/shared.