![](bbox=[0.11, 0.09, 0.89, 0.45])

Object reveals several functions available to every class inheriting from it. The function ToString() is used every time we use values which are not strings in the Debug.Log() function in Unity 3D. In the ZombieClass we could add an override for ToString() with a custom value.

```
public override string ToString()
{
    return "I'm a Zombie!";
}
```

Using the override we get to see the following printed out to the Unity Editor's console panel:

![](bbox=[0.32, 0.64, 0.67, 0.68])

In your own project you may want to add more useful information to the ToString() override, but this should work as a starting point.

It's useful to find functions that are already in use and update them to fit our current class. The object class was created with ToString(), which provides every object in C# to have some sort of ToString() behavior. This also means that we can override ToString() with pretty much any class we create.

# 6.13.4 What We've Learned

At this point, we've got a great deal of the basics down. We can write classes and we know how the basics of inheritance work. This is important, as we proceed to use inheriting properties and methods more and more. We've studied a bit of flow control systems using if and switch, which are indispensable statements.

We've created several classes already, but we've yet to really use classes as objects. In Chapters 7 and 8, we're going to learn the core of what OOP is all about.