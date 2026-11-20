```
{
    public void MyFunction()
    {
        Debug.Log("hello from MyNamespace");
    }
}
}
```

This means that there's a new class called `AnotherClassInMyNamespace()` in addition to `MyClass()`. These two namespace files work together, and when the using `MyNamespace;` directive is used, it allows for both `MyClass()` and `AnotherClassInMyNamespace()` to exist side by side. No additional configuration is needed aside from using `MyNamespace`, which is required for Example .cs to see both versions of `MyNamespace`.

However, there are things to be careful about. If you add class `MyClass` inside of any other namespace `MyNamespace` files, you'll get the following error:

```
Assets/MyNamespace.cs(42,22): error CS0101: The namespace 'MyNamespace'
already contains a definition for 'MyClass'
```

The collection of namespaces acts as one. They aggregate together into a single form when compiled, so even though they are separated into two different files, they act like one.

# 6.10.7 What We've Learned

This is a simple way to allow multiple classes work together by sharing a class through a namespace. Both the player and the monster are aware of `monsterInfo`, thanks to using the `monsterInfo` found in the `Zombie` namespace. We should get used to the idea of adding multiple classes to the `Zombie` namespace to make it more useful. Things such as ammunition types and weapons should all be added as different classes under the `Zombie` namespace.

In many cases, it's useful to build a namespace for your game where you'll be creating classes and functions that need to be used throughout your project. Something like `CreateZombie()` seems like a function that will be called often. If that's the case, then it's often useful to have a namespace called `ZombieGame`; By adding using `ZombieGame`; to all of your classes, they'll all have access to the `CreateZombie()` function.

The namespace should also contain common structs that every class will need to make use of. Specifics such as a `ZombieInfo` struct could contain position, aggression level, defenses, and weapons. Character spell abilities and effects could be held in the namespace. Basically, anything you need to do often and anywhere should be kept in the namespace.

# 6.11 Functions Again

So far we've been working in either the `Start()` function or the `Update()` function because they are entry points. Because of this, they are automatically called by the engine. In a non-Unity 3D Engine program, the default entry point would be something like `public static void Main()`.

# 6.11.1 Parameter Lists

When a function is called, its identifier followed by its parameter list is added to code. Parameters are like little mail slots on the front door of a house. There might be a slot for integers, floats, and arrays. Each slot on the door, or argument in the parameter list, is a type followed by an identifier.