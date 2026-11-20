
The structure of your code depends on having a consistent plan. With every new function and every new data structure, you're adding to the overall complexity of your game or software. The more people you collaborate with, the more will be the complexity, necessitating some way to stay organized and maintain some sort of consistency. Your game's chance of success is based on your code remaining consistent and stable.

An interface provides a framework that all of the child classes based on it will derive from. An interface is an organizational tool that helps us when sweeping changes are made. Say you decide that all of your zombies now need to have a new feature, for example, their arms needing to be cut off; it will help out in the end if you made an interface for building the body of the zombie when you started.

## 7.9.1 Early Planning

Using an interface should be considered early on. Adding them after many classes have already been written can turn into a nightmare if your different monsters took on a wide variety of implementations, but therein lies the strength of the interface.

An interface is a construct that helps other programmers understand what you've written. These tools are intended to provide a basis for understanding without needing to hover around the rest of your team to explain what your code does. Interfaces provide a system for constructing a class that implements your code.

When we consider why object oriented programming helps us rather than hinders us, we need to remember a few things. First, we need to think of each new class as a progressive evolutionary process to a previous class. Every fundamental change we make to our game has to be reflected on as wide a scale as possible. Second, we need to remember that every object should share as much data as possible. Finally, we need to make sure that all of our objects should be able to interact with one another as closely as possible.

To communicate this interaction and to solidify this unity between characters and properties in our game world, you need to set up some base rules. These rules are best communicated by using an interface. For an interface to make sense, we have to create a class that the rest of the objects in our game will find as their base, a common foundation for all objects in our game to share. Once we begin with some basic design patterns, we'll really understand why interfaces are important, but for now, we'll just take a look at a basic implementation.

### 7.9.1.1 A Basic Example

We'll start with the Interface project, in which we have an IThing.cs created in the Assets directory. Unlike many other classes, an interface isn't directly used in Unity 3D. The naming convention always starts with an I to indicate that the class is an interface and not necessarily an object for use in the game.

```
public interface IThing
{
    string ThingName {get; set;}
}
```

We've deleted some of the usual starting functions to create an interface. As a common practice, we prefix the interface with an uppercase I, though it's not necessary. Inside of our interface, we added an arbitrary string called ThingName. Everything needs a name, doesn't it? Of course, you can use any type inside of the interface as an example, but a string is something easy to test, so we'll start with string ThingName in our example.

The new syntax we're seeing is called an interface property, and the format we're seeing is how a property is created in an interface. Interface properties are consistent identifiers, which all classes that implement the interface will have. Often you might see this done with the following style:

```
string ThingName {get; set;}
```

This looks cleaner, so we should get used to seeing the get; set; syntax, as in the above statement. The interface property is used as a system to allow each implementation of the interface to change how the property is used. We can change how the get and set work, depending on the goal for each implementation. Interface implementations need to be made public.

Until we fully implement the IThing interface, Unity 3D will be telling us that there are some errors because Toaster doesn't implement all of IThing. This is corrected by adding in members of the interface.

This can automatically be stubbed out by selecting the Show Code Generation panel with the right click menu in MonoDevelop inside of the Toaster class. Select the member in IThing and the following template will be generated:

```
using UnityEngine;
using System.Collections;
public class Toaster : IThing
{
    public string ThingName
    {
        get
        {
            throw new System.NotImplementedException();
        }
        set
        {
            throw new System.NotImplementedException();
        }
    }
}
```

This shouldn't be the final code, but it's telling us what we need to provide to complete the implementation.

```
using UnityEngine;
using System.Collections;
public class Toaster : IThing
{
    private string ToasterName;
    public string ThingName
    {
        get
        {
            return ToasterName;
        }
        set
        {
            ToasterName = value;
        }
        //keyword value is specific to the accessor
    }
}
```

We need a private local variable specific to the class to store in the class that holds onto string name, which was supplied in the interface. In this case, we use ToasterName in the Toaster class. This isolates the local data but uses the interface property for the variable ThingName that was created in the IThing interface.

### 7.9.1.2 Using Accessors

The keyword value is used in the get; set; {} function to access the interface's variable. The get; set; statement is called an accessor statement and is used for interface implementation. The appearance of get; set; in a class implementing the interface now requires code to be complete. Finally, we can instance the object in Unity 3D by creating an Example.cs file attached to the Main Camera in the scene.

```
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    //Use this for initialization
    void Start ()
    {
        Toaster T = new Toaster(); //create a new Toaster
        T.ThingName = "Talkie."; //set the toasters name
        print(T.ThingName); //check the toasters name
    }
    //Update is called once per frame
    void Update ()
    {

    }
}
```

As an example, we create a new Toaster T, assign its name to "Talkie," and then print out the name to double check that the accessor is correctly implemented. Notice that we're not using ToasterName that was made private in the Toaster class. The use of ThingName and not ToasterName is the key reason for why interfaces are important. For every class that implements the IThing interface, we must have a system to set ThingName.

If you have programmers adding new monsters, they should be instructed to implement the IThing interface. With this rule, their code will not work unless their monster has a ThingName. If you make a rule to never check-in code that's broken, you always should confirm your code works before checking it in. Needing to implement an interface to every new object ensures that every object has a ThingName. Therefore, if we were to create a new zombie with the same interface, we'd need to do something like in the following example:

```
using UnityEngine;
using System.Collections;
public class Zombie : MonoBehaviour, IThing
{
    private string ZombieName;
    public string ThingName
    {
        get
        {
            return ZombieName;
        }
        set
        {
            ZombieName = value;
        }
    }
    //Use this for initialization
    void Start ()
    {

    }
    //Update is called once per frame
    void Update ()
    {

    }
}
```

This is a new zombie class that is based on MonoBehaviour. This means that we're creating a new ZombieGame object since we're inheriting from MonoBehaviour. We've also implemented the name
