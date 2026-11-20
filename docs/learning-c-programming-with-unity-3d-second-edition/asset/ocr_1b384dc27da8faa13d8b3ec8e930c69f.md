This now updates so long as the left mouse button is down. To get the robot to actually move to that position we'll assign the robots `transform.position` to the result of another interpolation position with `Vector3.Lerp()` where we use the current position and the target position as values.

Now when we run the game we'll have a robot that faces the position of the mouse in the world and will move to it so long as the left mouse button is pressed.

![](bbox=[0.25, 0.2, 0.7, 0.4])

This counts as a very simple system of navigation for a character to move in a scene. This acts as our starting point. As we come across new systems we'll be able to understand more about the functions we just used and add new systems to make the robot navigate a more complex environment.

# 4.3.3 What We've Learned

We're just getting started. Our road toward zombie destruction needs a great deal of footwork and studying. Some of what we're about to get into might seem a bit mundane, but it's only the beginning.

We're learning a new language with new words and concepts. With the help of Unity 3D we're going to have a foundation on which pretty much any game can be built. Stick to it and you'll be writing lots of code in no time.

The intent of the direct input experiment is to discover how data is presented to you. In a similar fashion, systems like touch and gyro from mobile devices may present data in an unexpected format. You can't necessarily change how data is given to you, but you can change how to use the data.

# 4.4 Class Construction

The class object is the focus as a new Unity C# engineer. In the previous chapter we saw a `MousePoint` and `MoveToPoint` class, but how were these classes created? As a Unity 3D engineer all of work goes into building the contents of a class. This was mentioned in Section 3.8, but we didn't look at what's involved with writing a new class. To see the creation of a class in action, The `ClassConstruction_Scene` and the ClassConstruction script in the scene on the object of the same name.

To get our heads around what a class is, we're going to write a class declaration inside of a class. This is what is called a nested class. To write a class you start with a `class declaration`.

A class declaration is basically the keyword `class` followed by an identifier. As a reminder, an identifier is simply a word use to name any data you've created. Once a class has been declared, it's a matter of filling it with all the useful things that classes can do.