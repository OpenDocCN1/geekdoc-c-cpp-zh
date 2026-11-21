
## The syntax for declaring a delegate

```
public delegate returnType DelegateName([parameterList]);
```

## Code that declares a delegate in the ProductList class

```
public delegate void ChangeHandler(ProductList products);
```

## Code in a form that uses the delegate

```
public partial class frmProducts : Form
{
    // create the delegate and identify the method it uses
    ProductList.ChangeHandler myDelegate =
        new ProductList.ChangeHandler(PrintToConsole);

    // a method with the same signature as the delegate
    private static void PrintToConsole(ProductList products)
    {
        Console.WriteLine("The products list has changed!");
        for (int i = 0; i < products.Count; i++)
        {
            Product p = products[i];
            Console.WriteLine(p.GetDisplayText("\t"));
        }
    }

    private void frmProducts_Load(object sender, EventArgs e)
    {
        // create the argument that's required by the delegate
        ProductList products = new ProductList();

        // add products to the product list
        products.Add("BJWN", "Murach's Beginning Java with NetBeans",
            57.50m);
        products.Add("CS15", "Murach's C# 2015", 56.50m);

        // call the delegate and pass the required argument
        myDelegate(products);
    }
}
```

## Description

- A delegate is a type that can refer to methods with a specific return type and parameter list (the signature of the delegate). You define the return type and parameters when you declare the delegate.
- To use a delegate, you start by creating a delegate object and identifying the method it will use. This statement is typically coded at the class level so all the members of the class can use it. Then, you call the delegate and pass any arguments required by the method.
- A common use of delegates is to wire an event handler to an event so the event handler is called when the event is raised. For more information, see figure 13-6.

## How to define and use events

An event is a signal that a particular action has occurred on an object that's created from the class. Then, any class that uses that object can respond to the event by wiring an event handler to it. Figure 13-6 illustrates how this works using a delegate like the one in the last figure.

To define an event, you start by declaring a delegate that will be used to refer to the event handler for the event. This is done by the first statement in the ProductList class. Then, you code an event declaration as shown by the second statement. This declaration names the delegate followed by an event name. In this case, the event declaration specifies the ChangeHandler delegate and the Changed event.

Once you've declared an event, you can raise it by referring to it by name as shown in the Add method of the ProductList class. This method raises the Changed event after it adds a product to the list. Here, the this keyword is used as the parameter, which causes the ProductList object that raised the event to be passed to the event handler.

To respond to an event that's raised by a class, you use code like that shown in the second example. This code includes a method named PrintToConsole that will handle the event. Notice that this event handler accepts the ProductList parameter that will be passed by the Changed event.

To use this event handler, you start by creating an instance of the class that raises the event. In this case, an instance of the ProductList class named products is created. Then, you wire the event handler to the event. Here, the ChangeHandler delegate is used to wire the PrintToConsole event handler to the Changed event of the products list. As a result, the PrintToConsole method will be called whenever the Changed event is raised for this object.

In most cases, you'll code the statement that wires the event handler in the Load event of the form that uses it as shown here. However, you can also wire an event handler in the constructor of a class. The only restriction is that this statement must be executed before the event is raised. If the event is raised before you've wired the event handler to it, the event handler won't execute.

## The syntax for declaring an event

```
public event Delegate EventName;
```

## Code that declares and raises an event in the ProductList class

```
public class ProductList
{
    public delegate void ChangeHandler(ProductList products);
    public event ChangeHandler Changed; // declare the event

    public void Add(Product product)
    {
        products.Add(product);
        Changed(this); // raise the event
    }
    ...
}
```

## Code in a form that wires the event handler and handles the event

```
ProductList products = new ProductList();

private void frmProducts_Load(object sender, System.EventArgs e)
{
    // wire the event to the method that handles the event
    products.Changed += new ProductList.ChangeHandler(PrintToConsole);
    ...
}

// the method that handles the event
private void PrintToConsole(ProductList products)
{
    Console.WriteLine("The products list has changed!");
    for (int i = 0; i < products.Count; i++)
    {
        Product p = products[i];
        Console.WriteLine(p.GetDisplayText("\t"));
    }
}
```

## Description

- An _event_ is a signal that an action has occurred on an object that was created from the class. To create an event that can be used by other classes, the event must be declared with public access at the class level. Then, the event can be called from any properties or methods that need to raise the event.
- An event declaration specifies a delegate that will handle the event along with an event name.
- To raise the event, you refer to it by its name, and you code the arguments required by the delegate.
- To handle an event from another class, you create an instance of the class that raises the event and assign it to a class variable. Then, you declare an event handler with a signature that matches the delegate’s signature. Finally, you wire the event handler to the event in the class constructor or, if the class is a form, in the Load event handler.

## How to use anonymous methods and lambda expressions with delegates and events

When working with delegates, you can sometimes shorten and simplify your code by using an *anonymous method*, which is simply a method that doesn't have a name. This is particularly true if the method is short and it's only called from one place. Figure 13-7 shows how anonymous methods work.

The anonymous method in the first example in this figure creates an instance of the ChangeHandler delegate that you saw in figure 13-5. To do that, it uses the delegate keyword followed by the parameter list for the delegate and the anonymous method. This anonymous method performs the same task as the PrintToConsole method. Because it doesn't require a method signature, though, it doesn't take as many lines of code.

If the anonymous method doesn't require a parameter, you can also omit the parameter declaration. If the ChangeHandler delegate was defined without any parameters, for example, you could create the delegate like this:

```
ProductList.ChangeHandler myDelegate =
delegate
{
    MessageBox.Show("The products list has changed!");
};
```

C# also includes a feature similar to anonymous methods called *lambda expressions*. When you code a lambda expression, you omit the delegate keyword and include the *lambda operator*. This is illustrated by the lambda expression in the first example. This code performs the same function as the anonymous method.

The rules for coding the parameter list for a lambda expression also differ from the rules for coding the parameter list for an anonymous method. If the method requires a single parameter, for example, you can omit the parentheses as shown here. If no parameters are required, though, or if two or more parameters are required, you must include the parentheses.

Notice in this example that no data type is coded for the parameter. That's because in most cases, the type can be inferred from its use. If you code a data type, note that you must enclose the parameter list in parentheses even if the list consists of a single parameter.

You can also use anonymous methods and lambda expressions in statements that wire events. The second example in this figure shows how this works. As you can see, you use the delegate keyword to wire an anonymous function to an event, and you use the lambda operator to wire a lambda expression to an event. Once you do that, you can use a statement like the one you saw in the last figure to raise the event.
