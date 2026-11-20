
If the function expected the type player and not the object player, you'd get an error. There's a subtle difference here. The type of an object is not the object. However, it's difficult to say "this is the type Child" and not the "Child" class object. The two things use the same word, so it's easy to confuse. There is a function that will get the type of an object and satisfy functions that need types and not objects. And that's where typeof(Child) comes in. If we have the object Child typeof(Child), we can put Child into the typeof() function and use that as the type of Child and not the class Child. Give the FindObjectsOfType() function a typeof(Child) and it returns an array with every instance of Child in the scene. We can give Example.cs as a GameObject. ChildObject: to chase after. Just so we don't get confused what version of the word Player we're looking for we should make it tremendously clear what we're looking for.

## 5.3.5 != null

Add in a GameObject variable for the player at the class scope. The not null check is important. We'll find out why in Section 5.7.4, but for now we'll just observe how it's best used.

```
public class Example : MonoBehaviour
{
    public GameObject ChildObject;
    //other code...
}
```

Then, in the Start() function, we finish our code with the following:

```
void Start ()
{
    PianoCat famousCat = new PianoCat ();
    famousCat.PlayPiano ();
    famousCat.Meow ();
    Debug.Log (famousCat.Paws);
    GameObject [] gos =
    GameObject.FindGameObjectsOfType (typeof (GameObject)) as GameObject [];
    foreach (GameObject go in gos)
    {
        Debug.Log (go);
        Component comp = go.GetComponent (typeof (Child));
        if (comp != null)
        ChildObject = go;
    }
}
```

The new section is if (comp != null); our ChildObject is the game object with the go where comp is not null. Sometimes, phrases like "component is not null" are unique to how programmers often think. Their vocabulary may seem unfamiliar at first, but they will grow accustomed to it soon enough. As we start to use little tricks like "!= null" we'll start to understand why programmers often seem to use a language of their own.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_205_0.png)

We can run the game, and check the ChildObject variable. We'll see that it's Cube, and if we check, we'll find that the cube with the Child.cs attached to it is the one that we're looking for. != null is commonly used to know when something has been found. When the something is not empty, you've found what it is you're looking for. This is a useful trick to apply for many different purposes.

## 5.3.6 What We've Learned

Using data to find data is a commonplace task in programming. With Unity 3D, we have plenty of functions available which make finding objects in a scene quite easy. When monsters go chasing after players, we need to have a simple system for allowing them to find one another.

Computers don't use senses like we do. They have another view of the game that can't be compared to how we, as players, perceive the world. By searching through data, and using algorithms, the computer-controlled characters require a different set of parameters to operate.

In one sense, the computer has complete knowledge over the game world. How that world is perceived by the computer requires our instruction. A monster's ability to understand its environment depends on our code.

## 5.4 Instantiating

An important feature of C# and many C-like programming paradigms is the use of a class as a variable. When we use a class as a variable, it's created as a new object. Some of these classes are values, which means that the function itself can be used to assign to variables, and many classes are used as values. Using a class as an object which is itself a value is at the heart of object oriented programming.

To make use of a class, or object, variable, we often need to create a new instance of the class. Instantiating is basically creating space in memory for a class of a more complex data type. We do this in the same way we create a variable for a more simple data type. However, when assigning a value to the variable of this sort, we need to change things up a bit.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_206_0.png)

The Vector3 class is located in the guts of the UnityEngine library. We can also see what else the UnityEngine library has by double clicking on the UnityEngine.dll located on the Solution panel in MonoDevelop. This opens the Assembly Browser. Inside there, you'll find the UnityEngine.dll, which you can then expand to find the contents of the DLL.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_207_0.png)

Expand this again and scroll down; you will find that the contents are arranged alphabetically to make things easier to find. Expand the Vector3 class to reveal its contents; you'll find many additional objects inside of the Vector3 class.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_207_1.png)

Don't let this cacophony of information bewilder you. We only need to deal with a small portion of these objects to get started. Later on, we'll be able to browse the classes in each one of these DLLs and look for classes we can include in our code.

### 5.4.1 Class Initialization

The reason why we don't need to create an instance for an int or a bool is that they are built-in types found in the system library. We can also create our own types for our own game. Yes, we get to invent new types of data. For instance, you'll need a player type and a monster type. For these new types, we'll want to store the status of their health and possibly their ammunition. These bits of information can be any value; however, they are usually ints or floats. Of course, to store a player's location in the world, we'll want to include a Vector3, inferring that a type can contain many other non-primitive types. Eventually, everything in the game will have a class and a type of its own.

In C#, the built-in types do not need a constructor. We'll get into constructors when we start instantiating objects later in this chapter. Plain old data types (PODs) include not only the built-in types but structures and arrays as well. The term came from the C++ standards committee, and was used to describe data types that were similar between C and C++. This term can be extended to C# that shares the same POD types.

### 5.4.2 New

The new keyword is used to create a new instance of a class. Some data types that fulfill a variable, do not need the new keyword. For example, when you declare an int, you simply need to set it to a number, as in int i = 7;. This declaration creates space in memory for an int named i, and then sets the value for i to 7. However, for more complex data types, like a vector, you need to give three different float values. Unity 3D calls a 3D vector a Vector3, because there are three values stored in it: x, y, and z.

NOTE: Unity 3D also has a Vector2 and a Vector4 type. These are instantiated in the same way as a Vector3, but have more specific uses. Vector2 only has an x and y value; Vector4 has an additional vector, w after x, y, and z. Normally, in 3D space, you'd need only a Vector3, but when dealing with something called quaternions, you'll need the extra fourth number in a vector; we'll get into this a bit later on.

Remember, declaring a variable starts with the type followed by the name we're assigning to the variable. Normally, you'd start with something like Vector3 SomeVector;. Where the difference comes in is assigning a value to the variable. To do this, we start with the new keyword, followed by the Vector3's initialization.

### 5.4.3 Constructors

To follow along, we'll use the ClassObject Unity 3D project and examine the Example.cs file in MonoDevelop. Constructors add an extra, but necessary, step when using a variable type that's derived from an object class. With many classes, there are different ways in which they can be initialized with a constructor. Most initializations can be done without any parameters, as in the following example.

```
void Start ()
{
    Vector3 vector = new Vector3();
}
```

The use of a pair of parentheses after the type refers to a constructor, or a set of parameters that can be used to build the instance when it's created.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_208_0.png)
