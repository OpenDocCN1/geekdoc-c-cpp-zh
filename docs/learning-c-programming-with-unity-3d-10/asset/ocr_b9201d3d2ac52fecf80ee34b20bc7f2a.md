All of these classes, functions, and events are stored in software called a library. Basically, this is code that has been written to enable your code to communicate with Unity 3D. These resources provide a gigantic foundation to build your game on. Much of the difficult math and data management functions in relation to Unity 3D have been written for you.

Knowing what they are and how they are used is important. It’s likely knowing what tools you have in your toolbox. In Chapter 5, we’ll go over their basic use and how to find out more about what they offer.

Directives provide the connection between your class and a selected library. Many hundreds of classes, written by the programmers who created Unity 3D, allow you to communicate between the player, the characters, and every other object in the game. In short, a library is software for your software.

```
using UnityEngine;
using System.Collections;
```

In the first two lines of the class we had Unity 3D prepare for us are the directives we needed to get started. The connection between Unity 3D and your code is made, in part, by using directives. A directive makes calls to outside or external resources called libraries.

The libraries that the directives call upon are connected to compiled code. Unity 3D is also connected to the libraries that your code uses. The connection is made by identifying the name of the library after the keyword using is entered.

Libraries live in paths, like a file in a folder on your computer, only they are compiled into a few tightly bundled binary files.

> NOTE: The initialization DLL refers to dynamically linked library that is a complete set of software compiled ahead of time for your use. Pretty much every software released these days include many different DLLs that allow the software to be updated and modified by only updating the DLLs they come with. Often some DLLs are located in your computer’s operating system’s directory but depending on the software involved it too will bring along its own DLLs.

The first line, using UnityEngine, pulls all of the resources that deal with specific Unity 3D function calls. For instance, moving an object, playing sounds, and activating particle systems are found inside of the UnityEngine library. The functions necessary for making bullets and magic spells work are built into UnityEngine.

As the resources that make up your game are imported into Unity 3D they’re made available to your code. The libraries provided by Unity 3D expose all of the imported assets in such a way that they can be found like files on your computer.

The programmers at Unity 3D have taken on the bulk of these complex tasks for you, so you don’t have to deal with all of the physics and PhD-level science of rendering 3D graphics. The keyword using is how we tell C# that we’re going to ask for a specific library to access.

Many other programming languages do the same thing; for instance, Python uses the statement import module to do the same thing; JavaScript is more wordy, by requiring a path like src = “otherscripts/externalLibrary.js” to access external code.

C++ and C both do the same as C# with the keyword using to access external libraries. In the end, your code has the ability to work with preexisting code stored in nicely packaged libraries. For Unity 3D, this is pretty much necessary.

# 4.5.1 Libraries

Libraries are collections of classes and data that have been bundled into a convenient package with Unity 3D. You can consider them to be similar to a compiled application. A library contains classes that are all accessible through the dot operator, like the classes we wrote in Chapter 3. Inside of MonoDevelop you can take a look at some of the other libraries we can use.