![](bbox=[0.106, 0.092, 0.896, 0.403])

```
void Start ()
{
    AnotherExample aClass = new AnotherExample();
}
```

The above statement in the Start() function of Example.cs will create a new instance of the AnotherExample class we just created. Classes become accessible throughout the rest of your Unity 3D project. This allows objects and classes to send messages to one another. As soon as they are created, they are able to communicate with one another.

Classes are able to communicate with one another thanks to MonoDevelop's understanding how C# works. Once a class is created its contents can be public or private depending on how they are declared. The scope of a class and its fields are controlled by where they appear.

A class is also able to create and assign its own data. Inside of a function you can create data that's scoped to the function, or to the rest of the class. Once a class is instanced, it becomes an object that allows you to see and manipulate its instanced contents.

With these basic concepts we'll want to explore the different classes which Unity 3D and Microsoft have created to allow us to access the various abilities that are contained in the Unity 3D game engine. Accessing the classes and fields which Unity 3D has provided is quite simple, as we will see in Chapter 5.

# ## 4.5 Directives

When you start writing code in Unity 3D, or any other programming environment, you must consider what tools you have to begin with. For instance, we might consider that with the .NET (read as "dotnet") framework we get things like int, bool, float, and double. These tools are given to us by adding using System; to our code.

We also have been taking for granted the use of using UnityEngine; this function gives us another massive set of tools for working with including a ton of work that allows us to use functions and events that are triggered by the Unity 3D game engine itself.