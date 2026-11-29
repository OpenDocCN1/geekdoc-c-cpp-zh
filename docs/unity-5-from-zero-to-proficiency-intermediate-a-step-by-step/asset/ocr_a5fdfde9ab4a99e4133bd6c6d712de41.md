# SETTING-UP THE ENVIRONMENT THROUGH SCRIPTING

This section is optional; however, it may be useful if you would like to generate environments from your script; as we have seen in the previous section, you can set-up your environment manually by creating walls and moving them in particular locations; however, there are times when you would like to generate the maze from the script; this approach has several advantages including: the possibility to create random levels, less time spent moving objects to create your maze, and the possibility to use algorithms that generate the maze automatically; so the next instructions will give you a heads-up on how this can be done.

To setup the environment, we will generate an indoor level using scripting.

We will proceed as follows:

+   - Create an array that represents the environment.
+   - Read the array.
+   - Instantiate objects based on the numbers read in the array.

So let's get started:

+   - Please create a new scene and rename it gameLevelAuto (or any other name of your choice).
+   - Create a new cube and rename it ground.
+   - Make sure that the ground scale property is (100, 1, 100) and its position (0,0,0).
+   - You can also create a material for the ground if you wish.

Next, we will create an object that will be used to instantiate the walls.

+   - Create a new cube.
+   - Rename it wall.
+   - Set its scale property to (10,2,10).
+   - You can also create and apply a blue Material to this object or use any other texture of your choice.
+   - Once this is done, you can create a prefab from this object, rename this prefab wall, and deactivate the object wall in the Hierarchy window.

Next, we will create a script that will generate our maze.