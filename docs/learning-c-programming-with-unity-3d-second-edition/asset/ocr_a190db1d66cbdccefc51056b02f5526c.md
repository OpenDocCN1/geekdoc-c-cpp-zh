```
ObjectParent parent = o as ObjectParent;
if (parent != null)
{
    Debug.Log("FoundParent:" + parent);
}
```

The addition to the loop will now look for all Parents in the scene. This oddly includes the ObjectChild since it inherited from ObjectParent, so it's counted as a ParentType. The first line Object parent = o as ObjectParent; is what is called a cast. We'll learn more about that in Section 6.5.3 again, but it's important to know how Object is the base class for all Unity Objects, and Parent is the base from which Child inherits.

![](bbox=[0.28, 0.32, 0.72, 0.38])

NOTE: You could enter Component.FindObjectsOfType(), and this will work the same as though it were called from Object or GameObjects. Inheritance is a complex topic, and right now, we're only observing how functions can be shared from the parent to children, but there's a problem when children try to share. We've used GameObject.CreatePrimitive() to make cubes and spheres. And we know Object has FindObjectsOfType, which both GameObject and Component can use because of inheritance. Therefore, does that mean Object.CreatePrimitive will work?

Actually, no; Object doesn't inherit variables from its children. In programming, parents don't learn from their kids. Suppose GameObject.CreatePrimitive() is a function found in GameObject, and GameObject and Component both inherit from Object; does that mean Component.CreatePrimitive() will work? Again, no; in C#, children don't like to share. C# is a pretty tough family, but rules are rules.

Now we have a handle on getting an ObjectChild or ObjectParent if they're in the scene. So for instance, we could add in a ParentObject parent; and when we find one in the scene we assign the Object o to the parent.

# 5.3.4.1 A Type Is Not an Object

Type, as we've mentioned, is the name given to a class of an object. Like a vowel, or noun, type refers to the classification of a thing, not the actual thing itself. Semantics is important when dealing with programming, and it's very easy to miss the meanings behind how words are used. For instance, if we need to tell a function the type of a class, we can't simply use the class's name.

```
FindObjectsOfType(Object);
```

If the function expected the type Object and not the object of Object, you'd get an error. There's a subtle difference here. The type of an object is not the object itself. However, it's difficult to say "this is the type Child" and not the "Child" class object. The two things use the same word, so it's easy to confuse. There is a function that will get the type of an object and satisfy functions that need types and not objects. And that's where typeof(Object) comes in. If we have the object Object typeof(Object), we can put Object into the typeof() function and use that function as the type of an Object and not the class Object.

Give the FindObjectsOfType() function a typeof(Object) and it returns an array with every instance of Object in the scene. We can give the ObjectFinder.cs a Player to chase after. Just so we don't get confused what version of the word Player we're looking for, we should make it tremendously clear what we're looking for.