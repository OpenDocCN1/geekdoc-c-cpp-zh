
## Abstract Classes and Functions

C# allows both classes and functions to be declared as abstract. An abstract class cannot be instantiated, whereas an abstract function does not have an implementation, and must be overridden in any non-abstract derived class. Obviously, an abstract function is automatically virtual (although you don't need to supply the virtual keyword; and doing so results in a syntax error). If any class contains any abstract functions, that class is also abstract and must be declared as such:

```csharp
abstract class Building
{
    public abstract decimal CalculateHeatingCost(); // abstract method
}
```

> NOTE C++ developers should note the slightly different terminology. In C++, abstract functions are often described as pure virtual; in the C# world, the only correct term to use is abstract.

## Sealed Classes and Methods

C# allows classes and methods to be declared as sealed. In the case of a class, this means you can't inherit from that class. In the case of a method, this means you can't override that method.

```csharp
sealed class FinalClass
{
    // etc
}

class DerivedClass: FinalClass // wrong. Will give compilation error
{
    // etc
}
```

The most likely situation in which you'll mark a class or method as sealed is if the class or method is internal to the operation of the library, class, or other classes that you are writing, to ensure that any attempt to override some of its functionality will lead to instability in the code. You might also mark a class or method as sealed for commercial reasons, in order to prevent a third party from extending your classes in a manner that is contrary to the licensing agreements. In general, however, be careful about marking a class or member as sealed, because by doing so you are severely restricting how it can be used. Even if you don't think it would be useful to inherit from a class or override a particular member of it, it's still possible that at some point in the future someone will encounter a situation you hadn't anticipated in which it is useful to do so. The .NET base class library frequently uses sealed classes to make these classes inaccessible to third-party developers who might want to derive their own classes from them. For example, string is a sealed class.

Declaring a method as sealed serves a purpose similar to that for a class:

```csharp
class MyClass: MyClassBase
{
    public sealed override void FinalMethod()
    {
        // etc.
    }
}

class DerivedClass: MyClass
{
    public override void FinalMethod() // wrong. Will give compilation error
    {
    }
}
```

In order to use the sealed keyword on a method or property, it must have first been overridden from a base class. If you do not want a method or property in a base class overridden, then don’t mark it as virtual.

## Constructors of Derived Classes

Chapter 3 discusses how constructors can be applied to individual classes. An interesting question arises as to what happens when you start defining your own constructors for classes that are part of a hierarchy, inherited from other classes that may also have custom constructors.

Assume that you have not defined any explicit constructors for any of your classes. This means that the compiler supplies default zeroing-out constructors for all your classes. There is actually quite a lot going on under the hood when that happens, but the compiler is able to arrange so that things work out nicely throughout the class hierarchy and every field in every class is initialized to whatever its default value is.

When you add a constructor of your own, however, you are effectively taking control of construction. This happens at the level of the class where you define the constructor, but it doesn’t stop there. You don’t inadvertently do anything to prevent construction of derived classes from taking place smoothly.

You might be wondering why there is any special problem with derived classes. The reason is that when you create an instance of a derived class, more than one constructor is at work. The constructor of the class you instantiate isn’t by itself sufficient to initialize the class—the constructors of the base classes must also be called. That’s why we’ve been talking about construction through the hierarchy.

To understand why base class constructors must be called, you’re going to develop an example based on a cell phone company called MortimorePhones. The example contains an abstract base class, GenericCustomer, which represents any customer. There is also a (non-abstract) class Nevermore60Customer, which represents any customer on a particular rate called the Nevermore60 rate. All customers are charged at a fixed rate per minute, but there is a surcharge, the first few minutes of the customer’s call time are charged at a higher rate, necessitating the need for the field highCostMinutesUsed, which details how many of these higher-cost minutes each customer has used. The class definitions look like this:

```csharp
abstract class GenericCustomer
{
    private string name;
    // Lots of other methods etc.
}
class Nevermore60Customer : GenericCustomer
{
    private uint highCostMinutesUsed;
    // other methods etc.
}
```

Don’t worry about what other methods might be implemented in these classes because we are concentrating solely on the construction process here. If you download the sample code for this chapter, you’ll find that the class definitions include only the constructors.

Take a look at what happens when you use the new operator to instantiate a Nevermore60Customer:

```csharp
GenericCustomer customer = new Nevermore60Customer();
```

Clearly, both of the member fields name and highCostMinutesUsed must be initialized when customer is instantiated. If you don’t supply constructors of your own, but rely simply on the default constructors, then you’d expect name to be initialized to the null reference, and highCostMinutesUsed initialized to zero. Let’s look in a bit more detail at how this actually happens.

The highCostMinutesUsed field presents no problem: The default Nevermore60Customer constructor supplied by the compiler initializes this field to zero.

What about name? Looking at the class definitions, it’s clear that the Nevermore60Customer constructor can’t initialize this value. This field is declared as private, which means that derived classes don’t have access to it. Therefore, the default Nevermore60Customer constructor won't know that this field exists. The only code items that have that knowledge are other members of GenericCustomer. Therefore, if name is going to be initialized, that must be done by a constructor in GenericCustomer. No matter how big your class hierarchy is, this same reasoning applies right down to the ultimate base class, System.Object.

Now that you have an understanding of the issues involved, you can look at what actually happens whenever a derived class is instantiated. Assuming that default constructors are used throughout, the compiler first grabs the constructor of the class it is trying to instantiate, in this case Nevermore60Customer. The first thing that the default Nevermore60Customer constructor does is attempt to run the default constructor for the immediate base class, GenericCustomer. The GenericCustomer constructor attempts to run the constructor for its immediate base class, System.Object; but System.Object doesn't have any base classes, so its constructor just executes and returns control to the GenericCustomer constructor. That constructor now executes, initializing name to null, before returning control to the Nevermore60Customer constructor. That constructor in turn executes, initializing HighCostMinutesUsed to zero, and exits. At this point, the Nevermore60Customer instance has been successfully constructed and initialized.

The net result of all this is that the constructors are called in order of System.Object first, and then progress down the hierarchy until the compiler reaches the class being instantiated. Notice that in this process, each constructor handles initialization of the fields in its own class. That's how it should normally work, and when you start adding your own constructors you should try to stick to that principle.

Note the order in which this happens. It's always the base class constructors that are called first. This means there are no problems with a constructor for a derived class invoking any base class methods, properties, and any other members to which it has access, because it can be confident that the base class has already been constructed and its fields initialized. It also means that if the derived class doesn't like the way that the base class has been initialized, it can change the initial values of the data, provided that it has access to do so. However, good programming practice almost invariably means you'll try to prevent that situation from occurring if possible, and you will trust the base class constructor to deal with its own fields.

Now that you know how the process of construction works, you can start fiddling with it by adding your own constructors.

### Adding a Constructor in a Hierarchy

This section takes the easiest case first and demonstrates what happens if you simply replace the default constructor somewhere in the hierarchy with another constructor that takes no parameters. Suppose that you decide that you want everyone's name to be initially set to the string "<no name>" instead of to the null reference. You'd modify the code in GenericCustomer like this:

```csharp
public abstract class GenericCustomer
{
    private string name;
    public GenericCustomer()
    : base() // We could omit this line without affecting the compiled code.
    {
        name = "no name";
    }
}
```

Adding this code will work fine. Nevermore60Customer still has its default constructor, so the sequence of events described earlier will proceed as before, except that the compiler uses the custom GenericCustomer constructor instead of generating a default one, so the name field is always initialized to "no name" as required.

Notice that in your constructor you've added a call to the base class constructor before the GenericCustomer constructor is executed, using a syntax similar to that used earlier when you saw how to get different overloads of constructors to call each other. The only difference is that this time you use the base keyword instead of this to indicate that's a constructor to the base class, rather than a constructor to the current class, you want to call. There are no parameters in the brackets after the base keyword—that's important because it means you are not passing any parameters to the base constructor,
