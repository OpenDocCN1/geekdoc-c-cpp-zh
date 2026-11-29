# # Delegates

Executable code typically exists as a method belonging to a static, or instance of a struct or class. A delegate is another reference type that represents a method, similar to a function pointer in other languages. However, delegates are type-safe and secure, providing object-oriented functions.

Delegates in C# and VB.NET inherit from System.MulticastDelegate (which inherits from System.Delegate and, in turn, from System.Object). This class provides a linked list of delegates which are invoked synchronously in order (Listing 4.40).

```
```csharp
public delegate void Function();

public void WriteInformation()
{
    Debug.WriteLine("Got Here");
}

public void CallFunction()
{
    Function function = new Function(WriteInformation);
    function();
}
```
```

Listing 4.40: Declare a delegate and associate a method with it.

Parameters can be added to a delegate, which are then necessary for the invocation of the method the delegate is instantiated with, as well as the delegate itself (Listing 4.41).

```
```csharp
public delegate void Function(string info);

public void WriteInformation(string info)
{
    Debug.WriteLine(info);
}
```
```