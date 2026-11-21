> Tip The Microsoft .NET Framework documentation recommends that you preface the name of your interfaces with the capital letter I. This convention is the last vestige of Hungarian notation in C#. Incidentally, the System namespace already defines the IComparable interface as shown above.

# # Implementing an Interface

To implement an interface, you declare a class or structure that inherits from the interface and that implements all the methods specified by the interface. For example, suppose you are defining the Mammal hierarchy described in Chapter 12 but you need to specify that land-bound mammals provide a method named NumberOfLegs that returns an int the number of legs that a mammal has. (Sea-bound mammals do not implement this interface.) You could define the ILandBound interface that contains this method as follows:

```
interface ILandBound
{
    int NumberOfLegs();
}
```

You could then implement this interface in the Horse class. You inherit from the interface and provide an implementation of every method defined by the interface.

```
class Horse : ILandBound
{
    ...
    public int NumberOfLegs()
    {
        return 4;
    }
}
```

When you implement an interface, you must ensure that each method matches its corresponding interface method exactly, according to the following rules:

+   - The method names and return types match exactly.
+   - Any parameters (including ref and out keyword modifiers) match exactly.
+   - The method name is prefaced by the name of the interface. This is known as explicit interface implementation and is a good habit to cultivate.
+   - All methods implementing an interface must be publicly accessible. However, if you are using explicit interface implementation, the method should not have an access qualifier.

If there is any difference between the interface definition and its declared implementation, the class will not compile.