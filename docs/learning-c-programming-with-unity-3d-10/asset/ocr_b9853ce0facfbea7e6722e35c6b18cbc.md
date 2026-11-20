When it comes to learning about the nuts and bolts of programming, you're basically learning about how your computer thinks, or in more general terms, how your computer does what it is told. Somewhere along the way you'll realize how unintelligent your computer is and how smart good programmers are.

Programming is basically writing detailed instructions on what to do and when. A big part of programming is figuring out where to put information; we'll call this data management. Then you use logic to determine what to do with the data. Programming logic is organized into algorithms found in statements organized into functions.

Unity 3D provides a complete set of tools to create characters and objects that your can interact with. These assets all live in the project directory as many separate files or entities that you can control through code. Unity 3D provides scene files, 3D models, particle systems for explosions, fire, and other special effects; and tools to create and edit all of these things. It is largely up to you to learn these different systems on your own, but this book covers the code part of things.

# 1.5 What Is Programming?

It's all about writing code. Programming is a process in which we organize data and use logic to do something with those data. The data are everything a computer can store; they can range from numbers to zombie characters in a video game. You do this by writing text into files called source code. Source code written into text files replaces punch cards used by the computing machines half a century ago.

When data are combined with logic and then written into a single file, they're called a class. Classes are also data, and as such can be managed with more logic. Classes are used to create objects in the computer's memory and can be duplicated to have a life of their own. Classes are used to build objects. Each piece of data within the class becomes a part of that object.

Different chunks of data inside of a class are called class members. Class members can also be chunks of logic called functions or methods. If that is not clear right now, don't worry we'll go into detail on that in Chapter 2.

In a game with a horde of zombies, each zombie is duplicated or instantiated from a zombie class. Each zombie has unique values for each attribute or data element in the class. This means hit points, and locations are unique for each duplicate zombie object. Objects created from a class are called instances.

Similar to families, objects can inherit properties from one another. The child sometimes called a subclass inherits attributes from its parent. For instance, the child created from a zombie may inherit the parent's hunger for brains. To be useful, the child zombie can also add new objects and change the objects it inherited from its parent class. As a result, now the child zombie might have tentacles that the parent didn't have.

Objects talk to each other through events and messages. Shooting at zombies can create an event, or in programmer terms, it "raises" an event. The bullet impact event tells the zombie class to then take necessary steps when hit by a bullet. Events command the class to take actions on its data, which is where functions come in.

Functions, also known as methods, are sections of logic that act on data. They allow your class to create additional events and talk to yet more objects. As the player presses the trigger and moves the joystick around, yet more events can be raised and messages can be sent. Events and messages allow the player to interact with your world; logic events and objects together build your game.

# 1.5.1 What Does C# Look Like?

A game in Unity 3D is made up of many different C# files. Each file can be referred to as a "class" and end with the .cs file extension (which stands for C Sharp). This isn't a class like those that are taught. It is more akin to biology in which classes are categories that define different groups of organisms.