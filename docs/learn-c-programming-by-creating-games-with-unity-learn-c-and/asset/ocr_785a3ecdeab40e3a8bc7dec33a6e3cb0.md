Create a new Cube: GameObject | 3D Object | Rename this object Drag and drop this object to the Project window, so that it become a prefab. Delete the object that you have created in the Hierarchy view. Drag and drop the prefab called playerTemplate from the Project view to the place holder called playerCharacter for the script attached to the empty object

We are now ready to test the scene:

Play the scene Click once on the Game view and then press, successively the letters S and You should see the following messages in the Console window:

Saving complete Players Name=Patrick New Position=2,1,2 Current Score=100 Players Name=Mary New Position=5,1,1 Current Score=100

One last thing: you may not want to display all the information for all users, but instead to display information specifically for a user, using its name as a way to identify him/her.

In that case, we could easily modify our code so that we do just that: display information of a user based on its name. In the next example, we will also save the difficulty level used when the player played before.