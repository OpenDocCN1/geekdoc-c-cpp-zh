# The syntax for declaring a delegate

```
public delegate returnType DelegateName([parameterList]);
```

# Code that declares a delegate in the ProductList class

```
public delegate void ChangeHandler(ProductList products);
```

# A method with the same signature as the delegate

```
private static void PrintToConsole(ProductList products)
{
    Console.WriteLine("The products list has changed!");
    for (int i = 0; i < products.Count; i++)
    {
        Product p = products[i];
        Console.WriteLine(p.GetDisplayText("\t"));
    }
}
```

# Code that uses a delegate

```
// create the argument that's required by the delegate
ProductList products = new ProductList();
products.Add("Java", "Murach's Java Programming, 52.50m");
products.Add("C#12", "Murach's C# 2012, 54.50m");

// create the delegate and identify its method
ProductList.ChangeHandler myDelegate =
    new ProductList.ChangeHandler(PrintToConsole);

// call the delegate and pass the required argument
myDelegate(products);
```

# Code that uses an anonymous method

```
ProductList.ChangeHandler myDelegate =
    delegate(ProductList products)
    {
        Console.WriteLine("The products list has changed!");
        for (int i = 0; i < products.Count; i++)
        {
            Product p = products[i];
            Console.WriteLine(p.GetDisplayText("\t"));
        }
    };

myDelegate(products);
```

# Description

+   • A delegate can be used to specify the signature of a method that can handle an event. For example, the .NET Framework uses the EventHandler delegate to wire events to the methods that handle the event. This delegate specifies two arguments: an object that represents the sender of the event, and an EventArgs object.

+   • An anonymous method is a method without a name. When working with delegates, you can use an anonymous method instead of wiring a delegate to a named method. If the method is only called from one place, this can help simplify your code.