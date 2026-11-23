cannot be changed directly. All you have to do is create a static class and add the AddToAmount method as a static method. Here is what the code would look like:

```
namespace Wrox
{
    public static class MoneyExtension
    {
        public static void AddToAmount(this Money money, decimal amountToAdd)
        {
            money.Amount += amountToAdd;
        }
    }
}
```

Notice the parameters for the AddToAmount method. For an extension method, the first parameter is the type that is being extended preceded by the this keyword. This is what tells the compiler that this method is part of the Money type. In this example, Money is the type that is being extended. In the extension method you have access to all the public methods and properties of the type being extended.

In the main program, the AddToAmount method appears just as another method. The first parameter doesn't appear, and you do not have to do anything with it. To use the new method, you make the call just like any other method:

```
cash1.AddToAmount(100);
```

Even though the extension method is static, you use standard instance method syntax. Notice that you call AddToAmount using the cash1 instance variable and not using the type name.

If the extension method has the same name as a method in the class, the extension method will never be called. Any instance methods already in the class take precedence.

# SUMMARY

This chapter examined C# syntax for declaring and manipulating objects. You have seen how to declare static and instance fields, properties, methods, and constructors. You have also seen that C# adds some new features not present in the OOP model of some other languages—for example, static constructors provide a means of initializing static fields, whereas structs enable you to define types that do not require the use of the managed heap, which could result in performance gains. You have also seen how all types in C# derive ultimately from the type System.Object, which means that all types start with a basic set of useful methods, including ToString(). We mentioned inheritance a few times throughout this chapter, and you'll examine implementation and interface inheritance in C# in Chapter 4.