# INSTANTIATING PROJECTILES

At this stage, we are getting familiar with Unity and creating C# scripts; we will now get to create a very simple AI object that will target our user and shoot canon balls in its direction. The workflow will be as follows; we will:

+   - Create a simple environment.
+   - Add a third-person controller.
+   - Add a canon.
+   - Instantiate canon balls frequently.
+   - Ensure that the canon is always facing the target and shoot in its direction.
+   - Detect when the canon balls have hit the player and instantiate an explosion at the location of the impact.
+   - Modify the firing rate of the canon.

So, let's get started:

+   - Switch back to Unity.
+   - Select File | New Project.

Once the project is open we will add a ground and a Third-Person Controller as follows:

+   - Create a new box (GameObject | 3D Object | Cube).
+   - Using the Move tool or the Inspector window, change the position of this object to (0,0,0).
+   - Using the Scale tool or the Inspector window, change the scale of this object to (100,1,100), this will rescale it on the x-, and z-axes.
+   - Rename this box ground.

We will then add a Third-Person Controller:

+   - Import the Characters assets by selecting Asset | Import Package | Characters.