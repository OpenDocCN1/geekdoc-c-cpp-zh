
## 6.9.3 Readonly

The readonly declaration allows you to change the variable only when a class is declared or as it's written when it was initialized.

```csharp
public readonly int MaxMagicPoints = 10;
public void SetMaxMagicPoints(int mp)
{
    MaxMagicPoints = mp;
}
```

![](img/c2d973d966e3bd0374c67db0671bafd0_359_0.png)

This means that a readonly variable can only be set in a variable, an initializer, or a constructor. This means that the only way to set MaxHitPoints can be with the following code:

```csharp
public BaseMonster(int maxMP)
{
    MaxMagicPoints = maxMP;
    // this is valid
}
```

By using a constructor, we can set the MaxMagicPoints once, or we can use the value when the variable is declared. Therefore, the first way MaxMagicPoints can be set is when we use the initialization line public readonly int MaxMagicPoints = 10; where we set MaxMagicPoints to 10, or in the constructor where we set the value to the (int maxMP) in the argument list. This differs from the const keyword, where we can use the initializer only to set the value of the variable MaxMagicPoints.

When you add in constructors to a base class, or a class that you're expecting other classes to inherit from, it's important to remember that each child class needs to build corresponding inheriting functions.

![](img/c2d973d966e3bd0374c67db0671bafd0_359_1.png)

A quick fix for this is to allow Visual Studio to write the required functions for you.

![](img/c2d973d966e3bd0374c67db0671bafd0_359_2.png)

You'll notice a very similar use of: base(maxMP) following the Zombie() constructor.

```csharp
public class Zombie : BaseMonster
{
    public Zombie(int maxMP) : base(maxMP)
    {
    }
}
```

There are other consequences to the inheriting from different classes. There will be more in-depth study of these effects in a later chapter when we look at functions again in Section 6.11.

These are only simple uses of the const and readonly variable declarators. Once you begin reading other programmer's code you've downloaded online or observed from team members, you'll get a better idea of the various reasons for using these keywords. It's impossible to cover every context in a single chapter.

The primary reason that we use these keywords is to prevent misunderstanding between engineers. If you have a good reason for setting a value that should never change then you'll use const. If you have a reason to make a value only change when an object is first created, then you'll use readonly. If you write code that depends on the value and assumes it's never going to change then it's good to prevent anyone from changing it.

## 6.9.4 What We've Learned

Using these keywords is quite simple, and it makes quite clear what you're allowed to do with them. Understanding what keywords mean to the accessibility of the variable, you'll gain insight into how the value is intended to be used.

Keywords const and readonly mean that the variable cannot be changed either outside of an initial declaration or as the code is written. This means that the value needs to remain unchanged for a reason. Of course, knowing that reason requires a great deal of context, so it's impossible to lay out every reason here. However, it's safe to assume someone added the declaratory keyword for a reason.

## 6.10 Namespaces

Follow along with the Namespaces_Scene and open the NameSpaces script on the game object of the same name. Classes are organized by their namespace. A namespace is a system used to sort classes and their contained functions into named groups. This helps isolate classes with the same name which would conflict without a namespace.

```csharp
/* Section namespaces protect the contents of this section *
 * from interfering with the contents of another section   */
namespace Chapter6_10_1
{
}
```

It will be problematic if programmers in the world come up with unique names for their classes and functions. Namespaces are used to control scope. By encapsulating functions and variables within a namespace, you're allowed to use names within the namespace that might already be in use in other namespaces.

### 6.10.1 A Basic Example

A namespace is basically an identifier for a group of classes and everything contained in the classes. The same rules as variable naming applies to namespace identifiers. Within that namespace, we can declare any number of classes. Starting in the Chapter6 Unity Project, we'll look at the NameSpaces_Scene and the NameSpaces.cs class in the scene on the object of the same name.

```csharp
namespace MyNamespace
{
}
```

A namespace is declared as seen above. This assigns the identifier following the key word to a new namespace. A namespace gives us a way to group objects under a unique identifier. In this case, MyNamespace.
A namespace doesn't collide with another namespace in the same scope. Instead, the contents of a namespace can collide with one another. A namespace only expands the scope of an existing namespace. Inside of a second MyNamespace, we can add in a new class with its own functions. However, to make the class available to anyone who wants to use the class in the namespace, we need to make it public.

```csharp
namespace MyNamespace
{
    public class SomeClass
    {
    }
}
```

The using directives haven't been added to any of the namespaces in the file. In the above MyNamespace SomeClass exists without access to UnityEngine functions like Debug.Log(). To enable this a directive needs to be added to the namespace.

```csharp
namespace MyNamespace
{
    /* Adds the UnityEngine library *
     * to this scope of MyNamespace */
    using UnityEngine;
    public class MyClass
    {
        public void MyFunction()
        {
            //Debug.Log() comes from UnityEngine
            Debug.Log("MyClass says Hello from MyNamespace");
        }
    }
}
```

The directives can exist at the beginning of any namespace. The scope of each directive added to a namespace is limited to the scope where it was declared. In this case, MyClass has access to Debug.Log where as the previous SomeClass does not.

As was said in an earlier chapter, we can slightly bend the rules for directives always appearing at the top of a file. The objects written in a file exists in a global unnamed namespace. The class and directives appear in the unnamed namespace and can be access globally without a directive.

```csharp
namespace MyNamespace
{
    public class AnotherClass
    {
        void SomeFunction()
        {
            global::UnityEngine.Debug.Log("Using Global");
        }
    }
}
```

NOTE: Not that this is commonly used, but `global::` can be prefixed ahead of a function or type in a declaration. This only really matters if you want to use a namespace that's already in use in a library like System, for instance. This means that if you create your own namespace System, to use libraries in the .NET system then you'd need to prefix `global::` to access them.

### 6.10.2 Directives in Namespaces

As a namespace is created the contents become accessible through directives. The previous chapter created a namespace called MyNamespace inside of a Chapter6_10_1 namespace. To access the objects in that namespace using MyNamespace can be added to any other namespace like adding using UnityEngine.

```csharp
namespace SecondNamespace
{
    using UnityEngine;
    using Chapter6_10_1.MyNamespace;
    public class UniqueClass
    {
        private Chapter6_10_1.MyNamespace.MyClass myClass;
        public void UseOtherNamespace()
        {
            myClass = new MyClass();
            myClass.MyFunction();
        }
    }
}
```

In the Chapter6_10_2 namespace we use a SecondNamespace to declare a new scope. This allows UniqueClass to access the directives present in the SecondNamespace. Here, both UnityEngine and the previous chapter's MyNamespace are accessible. The UseOtherNamespace() function in UniqueClass is allowed to instantiate a new MyClass from the Chapter6_10_1.MyNamespace scope. It should also be noted that the lighter shading of some of the directives indicate that they are not necessary. Visual Studio knows where MyClass comes from and indicates the use of unnecessary keywords by shading them lighter.

```csharp
namespace SecondNamespace
{
    using UnityEngine;
    /* Unity finds the only MonoBehaviour that matches the file name *
     * and uses this as the component to attach to the gameObject *
     * in the scene. */
    public class NameSpaces : MonoBehaviour
    {
        private void Start()
        {
            UniqueClass uniqueClass = new UniqueClass();
            uniqueClass.UseOtherNamespace();
        }
    }
}
```

By wrapping the NameSpaces: MonoBehaviour in the SecondNamespace the UniqueClass() is accessible without adding a directive. Within a namespace the objects are accessible without adding any directives.
