
```csharp
class GetSetWithEvent
{
    private int privateInt;
    public int publicInt
    {
        get
        {
            return privateInt;
        }
        set
        {
            if (value <= 0)
            {
                privateInt = 0;
            }
            else
            {
                privateInt = value;
                if (IntSetEvent != null)
                {
                    IntSetEvent(privateInt);
                }
            }
        }
    }
    public delegate void SetIntEventHandler(int i);
    public event SetIntEventHandler IntSetEvent;
}
```

```csharp
void UseGetSetWithEvent()
{
    GetSetWithEvent getset = new GetSetWithEvent();
    getset.IntSetEvent += OnIntSet;
    getset.publicInt = 7;
    getset.publicInt = -13;
}
```

```csharp
void OnIntSet(int i)
{
    Debug.Log("OnIntSet Called: " + i);
}
```

The above code instances the new class and then adds the OnIntSet() function to the getset.IntSetEvent inside of the GetSetWithEvent class. Once the value is set on the following line, we get the following output from the Console:

![](img/c2d973d966e3bd0374c67db0671bafd0_474_0.png)

This is a very useful result of setting a value. Looking closer at how the event is raised brings us some ideas about what this event can be used for.

```csharp
if (IntSetEvent != null)
{
    IntSetEvent(privateInt);
}
```

When the event is raised, we're passing in the value of the `privateInt`. This means that anytime `privateInt` is set, we're passing the new value to the event. Therefore, if `privateInt` is set to 7, the event is raised knowing the new value 7. If the value is set to a negative value, then the event is raised again with a value of 0. Once a proper accessor to a protected variable has been created, we're able to do a few more tricks with our new setup.

## 7.5.3 Read-Only Accessor

When writing a class, it's often a good idea to prevent some values from getting set inadvertently. It's not possible to set a variable if its value has been calculated by a function. In these cases, we need to make that variable a read only accessor.

```csharp
class GetSetReadOnly
{
    public int Int;
    // Read only value
    public int doubleInt
    {
        get
        {
            return Int * 2;
        }
    }
}
```

The above code in the `GetSetReadOnly` class has a simple system to get a value that's two times the `Int` value. Notice too that there's no `set` included in the accessor. If we try to set `doubleInt` with something like `doubleInt = 2;`, we get the following error:

![](img/c2d973d966e3bd0374c67db0671bafd0_475_0.png)

By omitting `set`, we've turned `doubleInt` into a read-only variable. This has a similar effect to the variable as the `readonly` accessor. The difference is that the class can still make changes internally to the value after the class has been initialized.

```csharp
GetSetReadOnly getset = new GetSetReadOnly();
getset.Int = 7;
Debug.Log("getset.doubleInt: " + getset.doubleInt);
```

This set of code produces the following output:

![](img/c2d973d966e3bd0374c67db0671bafd0_476_0.png)

These examples with get;set; should expand to quite a variety of useful tricks. We can guard the internal value from bad values. We can raise events when a value is changed. And we can make the value read-only by omitting set; from the accessor.

## 7.5.4 Simplification

We have several options for getting information from a class. With accessors, we are spared the use of parentheses when we ask for a value from a class or struct.

```csharp
struct AccessorStruct
{
    private int privateInt;
    public int publicInt
    {
        get
        {
            return privateInt;
        }
        set
        {
            privateInt = value;
        }
    }
    public int GetInt()
    {
        return privateInt;
    }
    public void SetInt(int i)
    {
        privateInt = i;
    }
}
```

We have a couple of options here with the above struct. We can set the value of the privateInt variable in the struct by the accessor or a pair of functions. We can set the value of privateInt to 3 with SetInt(3); or publicInt = 3. How does this look in practice:

```csharp
AccessorStruct accessorStruct = new AccessorStruct();
accessorStruct.publicInt = 3;
Debug.Log("accessorStruct.publicInt: " + accessorStruct.publicInt);
// accessorStruct.publicInt: 3
accessorStruct.SetInt(7);
Debug.Log("accessorStruct.GetInt(): " + accessorStruct.GetInt());
// accessorStruct.GetInt(): 7
```

The simplicity of `publicInt = 3`, means quite a lot. It's a notation that we're used to seeing; however, by the nature of the accessor, we have a great deal of control over what can be done in the accessor's logic.

## 7.5.5 What We've Learned

Accessors are useful for so many reasons. They provide functionality that has already been covered quite a lot, though in a simpler system. There are many powers which the accessor provides us. We'll be exploring some of the other tricks that make coding easier.

Many tricks in C# are made to make your work easier. Convenience offers more than just simplicity. If a trick makes things easier, then you're allowed to make more important decisions. Rather than dwelling on function names and parameters, you're allowed to focus on game play. After all, if you're making a game, the last thing you want to do is spend all your time rewriting code.

## 7.6 Base Classes: Another Look

When we begin to use inheritance and add keywords such as `virtual` and `override` onto functions, we begin to add many new layers of complexity onto the use of a class. How we write these class members greatly depends on how we want them to be used.

Depending on who you work with, you might find yourself seeing your code being used in unexpected ways. Often this is the case when you've written functions that have similar-sounding identifiers. Perhaps even misusing function names can be the cause of a great deal of confusion.

It's up to you to keep your code organized to begin with; however, given tight deadlines and poor sleeping habits, this can't always be the case. You can add descriptive comments, but these are all too often ignored. Your best option is to just disallow other code from seeing the variables and functions at all and prevent bugs from sneaking in.

This topic brings into question why any of these techniques is necessary. Inheritance is a system in which you can write a base class and have variations of that class extend functionality. The intent is to make a system that allows for a common set of base-level functions sharable. Based on what's been written, you make additions to, or variations of, that functionality.

To begin we'll look at building up some classes not derived or based on MonoBehaviour. This makes them regular C# classes outside of the influence of the normal `Update()` and `Start()` behaviors which we commonly see in most C# classes in Unity 3D.

The Unity 3D `MonoBehaviour` is not an abstract class, which means that we cannot make an abstract class based on it. An abstract class determines the necessary collections of data that every derived class will need to implement and use. To see how a base class can be used to do some work for us, we'll look at the BaseClassesAnotherLook script in the BaseClassesAnotherLook_Scene attached to the game object of the same name.

### 7.6.1 Generalization—Base Classes

Generalization allows us to make some wide-use cases for a class and then allow for more specific cases later. In general, if you were working on a game with a compendium of monsters there would still be plenty of shared attributes. If our behavior was nothing more than moving forward and turning left or right, we can add some variables that allow for this and name them appropriately.

A good base class will include some primitive variables, but at the same time provide a system for building up the types of behaviors we'll want. This is almost like writing code before it's written, but at least you can jump between classes and make changes when necessary. For our next behavior, we want some generic shapes driven by two numbers: a forward speed and a turn speed. Aside from that, the objects should have a very minimal set of instructions to prevent any unnecessary meddling in their activity.
