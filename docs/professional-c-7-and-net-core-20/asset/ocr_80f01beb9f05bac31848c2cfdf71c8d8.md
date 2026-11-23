```
public static implicit operator Currency (uint value) =>
    new Currency(value, 0);

public static implicit operator uint (Currency value) =>
    value.dollars;
}
```

Now you can use the GetAString instance as follows (code file GetAStringDemo/Program.cs):

```
private delegate string GetAString();
private static void Main()
{
    int x = 40;
    GetAString firstStringMethod = x.ToString;
    Console.WriteLine($"{firstStringMethod()}");
    var balance = new Currency(34, 50);
    // firstStringMethod references an instance method
    firstStringMethod = balance.ToString;
    Console.WriteLine($"{firstStringMethod()}");
    // firstStringMethod references a static method
    firstStringMethod = new GetAString(Currency.GetCurrencyInit);
    Console.WriteLine($"{firstStringMethod()}");
}
```

This code shows how you can call a method via a delegate and subsequently reassign the delegate to refer to different methods on different instances of classes, even static methods or methods against instances of different types of classes, provided that the signature of each method matches the delegate definition.

When you run the application, you get the output from the different methods that are referenced by the delegate:

> String is 40
> String is 34.50
> String is $ollar

However, you still haven't seen the process of passing a delegate to another method, and nothing particularly useful has been achieved yet. It is possible to call the TestString method of int and Currency objects in a much more straightforward way than using delegates. Unfortunately, the nature of delegates requires a fairly complex example before you can really appreciate their usefulness. The next section presents two delegate examples. The first one simply uses delegates to call a couple of different operations. It illustrates how to pass methods as arguments to other methods. The second example shows how you might do something that you couldn't do a lot more simply without delegates. The second, much more complex, example presents a BubbleSorter class, which implements a method to sort arrays of objects into ascending order. This class would difficult to write without using delegates.

# Simple Delegate Example

This example defines a MathOperations class that uses a couple of static methods to perform two operations on doubles. Then you use delegates to invoke these methods. The MathOperations class looks like this (code file SimpleDelegates/MathOperations):

```
class MathOperations
{
    public static double MultiplyByTwo(double value) => value * 2;
    public static double Square(double value) => value * value;
}
```

You invoke these methods as follows (code file SimpleDelegates/Program.cs):

```
using System;
```