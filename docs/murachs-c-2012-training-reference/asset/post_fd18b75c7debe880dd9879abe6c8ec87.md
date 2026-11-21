
## How to throw an argument exception

When you code properties and methods, it's often a good idea to check the arguments that are passed to the properties or methods to make sure that they are valid. Then, if an argument isn't valid, an exception should be thrown to notify the user of the class that an error has occurred. For example, when you code indexers, you may want to check to make sure the index argument falls within a valid range.

Figure 13-4 shows how argument exceptions should be handled. Here, the get accessor for the first indexer checks that the int value that's passed to it falls within a valid range. If the int value is less than zero or if it is greater than or equal to the number of products in the list, the indexer throws an exception. Otherwise, the int value is used to return the specified Product object from the product list.

The second indexer works similarly to the first indexer, but it accepts a string that specifies the product's code. To start, the get accessor checks if the string contains more than four characters. If so, the indexer throws an exception. Otherwise, a foreach loop compares the product code with the product code for each product in the list. If the product codes match, the get accessor returns the Product object from the list. Otherwise, the get accessor returns a null value.

As you learned in chapter 7, the throw statement specifies an exception object for the exception to be thrown. The .NET Framework defines the three exception classes listed in this figure as standard exceptions that you can use when validating arguments. If an argument is outside the range of values that are acceptable for a property, for example, you should throw an ArgumentOutOfRangeException. If an attempt is made to set a property to a null value and the property requires a value, you should throw an ArgumentNullException. For any other argument errors, you should throw an ArgumentException.

Notice that all three of these exceptions have a constructor that accepts a message parameter. You can use this parameter to provide an error message that indicates what is wrong with the data. However, since the ArgumentOutOfRangeException already contains an error message that describes the problem, you can just specify the name of the parameter that's out of range.

When you code a statement that uses a property or method that throws an argument exception, you might think that you should enclose the statement in a try-catch statement so you can catch any exception when it occurs. But I don't recommend that. Instead, you should validate the data before passing it to the property or method. The if statement in this figure, for example, checks the length of the product code that the user enters before it passes this product code to the second indexer. That way, the exception should never occur.

So why include the validation code in the class at all? Because if you design your classes so they're reusable, you can't always count on other programmers to validate the data they pass to the class. By including this validation code, you make the class completely self-contained.

### An indexer that checks the range and throws an argument exception

```csharp
public Product this[int i]
{
    get
    {
        if (i < 0 || i >= products.Count)
        {
            throw new ArgumentOutOfRangeException(i.ToString());
        }
        return products[i];
    }
    ...
}
```

### An indexer that validates data and throws an argument exception

```csharp
public Product this[string code]
{
    get
    {
        if (code.Length > 4)
        {
            throw new ArgumentException(
                "Maximum length of Code is 4 characters.");
        }
        foreach (Product p in products)
        {
            if (p.Code == code)
            {
                return p;
            }
        }
        return null;
    }
}
```

### Three argument exceptions

| Exception | Description |
|---|---|
| ArgumentOutOfRangeException(message) | Use when the value is outside the acceptable range of values. |
| ArgumentNullException(message) | Use when the value is null and a null value is not allowed. |
| ArgumentException(message) | Use when the value is invalid for any other reason. |

### An if statement that validates data before setting a property value

```csharp
Product p = null;
if (txtCode.Text.Length <= 4)
    p = products[txtCode.Text];
```

### Description

- If a class detects an invalid argument, it should throw one of the three argument exceptions with a message argument that describes the error.
- All of the argument exceptions are part of the System namespace.

Figure 13-4 How to throw an argument exception

## How to work with delegates and events

In addition to fields, properties, indexers, methods, and constructors, a class can also define delegates and events.

### How to define and use a delegate

A delegate can be used to specify the signature of a method that can handle an event. For example, the .NET Framework uses the EventHandler delegate to wire an event to the method that handles the event. This delegate specifies two arguments: an object that represents the sender of the event, and an EventArgs object.

If you look in the code that's generated by the Windows Form Designer for the Product Maintenance form, you can see how this works. For example, the Click event of the Exit button uses the standard EventHandler delegate to wire the btnExit_Click method like this:

```csharp
this.btnExit.Click += new System.EventHandler(this.btnExit_Click);
```

This works because the btnExit_Click method has the same signature as the EventHandler delegate:

```csharp
private void btnExit_Click(object sender, System.EventArgs e) {}
```

Although you can use the delegates defined by the .NET Framework to handle events, you sometimes need to define your own delegates as shown in figure 13-5. To start, you can define a delegate by coding the public and delegate keywords followed by the return type, the name of the delegate, and the parameter list for the method. In this figure, for example, a delegate named ChangeHandler has been defined for a method with a void return type and a single ProductList parameter. Then, you can use that delegate with any event handler that has that signature. In this figure, the PrintToConsole method has the same signature as the ChangeHandler delegate.

To use the ChangeHandler delegate, you start by creating the delegate object. This works the same as instantiating any type of object, except that you need to qualify the name of the delegate with the ProductList class because the delegate is declared in that class. You also specify the method that's used by the delegate. In this figure, that's the PrintToConsole method. Then, you can call the delegate and pass all required arguments to the delegate, which in this case is just one ProductList object. This causes all of the products in the product list to be printed to the console along with a message that indicates that the product list has changed.

When working with delegates, you can sometimes shorten and simplify your code by using an anonymous method, which is simply a method that doesn't have a name. This is particularly true if the method is short and it's only called from one place. In this figure, for example, the anonymous method performs the same task as the PrintToConsole method, but it doesn't take as many lines of code because it doesn't require a method signature. Also, if the

### The syntax for declaring a delegate

```csharp
public delegate returnType DelegateName([parameterList]);
```

### Code that declares a delegate in the ProductList class

```csharp
public delegate void ChangeHandler(ProductList products);
```

### A method with the same signature as the delegate

```csharp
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

### Code that uses a delegate

```csharp
// create the argument that's required by the delegate
ProductList products = new ProductList();
products.Add("Java", "Murach's Java Programming, 52.50m");
products.Add("C#", "Murach's C# 2012, 54.50m");

// create the delegate and identify its method
ProductList.ChangeHandler myDelegate =
    new ProductList.ChangeHandler(PrintToConsole);

// call the delegate and pass the required argument
myDelegate(products);
```

### Code that uses an anonymous method

```csharp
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

### Description

- A delegate can be used to specify the signature of a method that can handle an event. For example, the .NET Framework uses the EventHandler delegate to wire events to the methods that handle the event. This delegate specifies two arguments: an object that represents the sender of the event, and an EventArgs object.
- An anonymous method is a method without a name. When working with delegates, you can use an anonymous method instead of wiring a delegate to a named method. If the method is only called from one place, this can help simplify your code.
