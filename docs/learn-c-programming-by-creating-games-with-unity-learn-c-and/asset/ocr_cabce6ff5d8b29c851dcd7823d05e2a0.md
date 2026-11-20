We use the constant variable Cube.COLOR_BLUE to define the color of this cube. This is made possible because the variable although it belongs to the class is public, which means that we can access it from anywhere. We use the constant variable Cube.COLOR_BLUE as a parameter; you may note that the variable COLOR.BLUE could have been used without the need to instantiate a new cube. We then call the method displayColor (which is public) to display the color of the cube.

You can now save your code and play the scene, and the console window should display the message saying “I am a new cube and my name is cube” followed by “My Color Number is

Constant and static variables

In the previous section, we have used constant variables to define the colors of the cubes that we have created. We could also have used static variables instead as these variables share similarities; however, they also differ in several ways:

Both static and constant variables are shared across instances of the same class.

Constant variables cannot be changed after they have been declared whereas static variable can be modified afterwards.

Constant variables cannot be set in a function, whereas static variables can.

# Using the switch case structure

In this section we will use some interesting structures to make our code more efficient.

As we have seen in the previous section, we used the function displayColor to display the color of a cube; to do so, we used a conditional