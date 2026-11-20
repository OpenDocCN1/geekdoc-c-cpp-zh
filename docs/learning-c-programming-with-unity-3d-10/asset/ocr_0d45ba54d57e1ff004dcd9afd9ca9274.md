```
[NonSerialized]
public int PlainOldInt;
```

Adding the attribute magically hides the value from the Inspector panel. This has two effects: first, any values assigned to the Plain Old Int variable will not be saved with the scene, and second, the value cannot be set from the editor. The variable still acts as any normal public int, only that we're not able to manipulate it from within the editor.

# 8.11.2 Custom Attributes

Beginning with a simple scenario, we can imagine that you have a main game class that handles the bulk of the behaviors and record keeping in your game. As new objects are added to a scene, it's often useful to know whether a class has a specific function or not. When we get away from using MonoBehaviour to decrease our dependency on Update (), we need a new system to keep our classes updated.

C# allows us to add a label to a function to apply additional information to each function. Once a function is labeled, another class is able to inspect a different class and find labeled functions. Once found, a function's attributes can be inspected and proper adjustments can be made to use it.

An attribute is a tag which classes can add to functions. We've used an attribute before called [Serializable], which tells Unity 3D that the variable function or class has information that needs to be saved. Then Unity 3D inspects different members of a class to keep track of what needs to be saved.

```
[serializable]
int number = 0;
```

The concept of a class being able to collect information on another object is called reflection. When using the System.Reflection class, an object is allowed to inspect another class or struct in depth. When you write code, you're able to actually look at and see another object before using it.

By reading a function like int AddInts(int a, int b), you'll be able to understand that it's a function with two arguments and an int return type. Reflection gives us the ability to read the function's arguments, return type, and its name. However, this might not be enough information to work with.

Reflection allows your code to make decisions based on attributes assigned to functions. Once your code can read these attributes, you'll be able to apply logic and make decisions on which function to use. If we were able to assign additional information to a function or field, we would be able to better scheme up new ways to make our code smarter.

Attributes need to be prepared before they are used. A custom attribute is a class that inherits from the System.Attributes class. The class itself is also labeled as a special class that is used to define custom attributes.

# 8.11.3 Finding Custom Attributes

The prepared Attributes project contains a class named MyAttribute.cs.

```
using System;
using UnityEngine;
using System.Collections;
[AttributeUsage(AttributeTargets.All)]
public class MyAttribute : Attribute
{
    public string name;
    public string Name{
        get{return this.name;}
    }
    public int number;
    public int Number
```