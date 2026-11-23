```
partial class TheBigClass: TheBigBaseClass, IBigClass, IOtherBigClass
{
    public void MethodOne()
    {
    }

    public void MethodTwo()
    {
    }
}
```

# # STATIC CLASSES

Earlier this chapter discussed static constructors and how they allowed the initialization of static member variables. If a class contains nothing but static methods and properties, the class itself can become static. A static class is functionally the same as a class with a private static constructor: An instance of the class can never be created. By using the static keyword, the compiler can verify that instance members are never accidentally added to the class. If they are, a compile error occurs. This helps guarantee that an instance is never created. The syntax for a static class looks like this:

```
static class StaticUtilities
{
    public static void HelperMethod()
    {
    }
}
```

An object of type StaticUtilities is not needed to call the HelperMethod(). The type name is used to make the call:

```
StaticUtilities.HelperMethod();
```

# # THE OBJECT CLASS

As indicated earlier, all .NET classes are ultimately derived from System.Object. In fact, if you don't specify a base class when you define a class, the compiler automatically assumes that it derives from Object. Because inheritance has not been used in this chapter, every class you have seen here is actually derived from System.Object. (As noted earlier, for structs this derivation is indirect—a struct is always derived from System.ValueType, which in turn derives from System.Object.)

The practical significance of this is that, besides the methods, properties, and so on that you define, you also have access to a number of public and protected member methods that have been defined for the Object class. These methods are available in all other classes that you define.

# # System.Object Methods

For the time being, the following list summarizes the purpose of each method; the next section provides more details about the ToString() method in particular:

+   - ToString() — A fairly basic, quick-and-easy string representation. Use it when you just want a quick idea of the contents of an object, perhaps for debugging purposes. It provides very little choice regarding how to format the data. For example, dates can, in principle, be expressed in a huge variety of different formats, but DateTime.ToString() does not offer you any choice in this regard. If you need a more sophisticated string representation—for example, one that takes into account your formatting preferences or the culture (the locale)—then you should implement the IFormattable interface (see Chapter 9).

+   - GetHashCode() — If objects are placed in a data structure known as a map (also known as a hash table or dictionary), it is used by classes that manipulate these structures to determine where to place