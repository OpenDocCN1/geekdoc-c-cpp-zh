Think of a Controller as an invisible component. It doesn't have a mesh, or any visual representation at all, for that matter. It's like a ghost, a part of the Pawn, following it around, but really, it doesn't have a location of its own.

It does, however, have a rotation. It can be oriented in any given direction, and it can receive input that can allow it to rotate. And if the Controller can rotate, other components can inherit the Controller's rotation and orient themselves in the same direction as the Controller. That's what our Spring Arm Component is going to do.

The Character class inherits a variable called Controller , of type AController . AController is the parent class of APlayerController . The Character class gets assigned a Player Controller, an object of type APlayerController , and its value is stored in the Controller variable. Remember, since APlayerController is the child class of AController , and a pointer to a parent type can hold the value of an object of a child type.

Since we have access to the Player Controller, and we have set up our Spring Arm to use the Controller's rotation, we can now program the capability to rotate the Controller with user input. We will use the mouse to direct this movement.

We will need to add axis mappings to take mouse input. We will do this now.

# Programming Mouse Input to Rotate the Controller

In Edit -> Project Settings -> Input , we can now add two more axis mappings:

![](bbox=[0.31, 0.74, 0.69, 0.83])

Figure 7.22: Adding Turn and LookUp Axis Mappings