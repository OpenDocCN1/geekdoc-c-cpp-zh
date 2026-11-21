
## Understanding the Optional static Modifier

Additionally, you can declare a method to be **static** or **nonstatic**. If you use the keyword modifier `static`, you indicate that a method can be called without referring to an object. Instead, you refer to the class. For example, if you have a class named PayrollApplication that contains a static method named DeductUnionDues(), you can call the method using the class name, a dot, and the method name, as in the following:

```
PayrollApplication.DeductUnionDues();
```

If you call the method from another method in the same class, you can use the class name as a prefix, although this is not required.

If you do not indicate that a method is static, it is nonstatic by default and can only be used in conjunction with an object. Static methods cannot call nonstatic methods. (However, nonstatic methods can call static ones.) When you begin to create your own class objects in the chapter Using Classes and Objects, you will write many non-static methods and your understanding of the use of these terms will become clearer. Although static and nonstatic methods (and data) can be combined in a class, for now this book will follow two rules:

- All methods you create in console-based applications will be static.
- Later in this chapter, you will learn that the methods you create in GUI applications in a Form class will be nonstatic.

## Understanding the Return Type

Every method has a **return type**, indicating what kind of value the method will return to any other method that calls it. If a method does not return a value, its return type is void. A method's return type is known more succinctly as a **method's type**. Later in this chapter, you will create methods that return values; for now, the methods will be void methods.

> When a method's return type is void, most C# programmers do not end the method with a return statement. However, you can end a void method with the following statement that indicates nothing is returned:
> return;

> You have used a return value from the ReadLine() method when you have written a statement such as inputString = Console.ReadLine();
> The fact that the ReadLine() method call can be assigned to a string means that its return type is string.

## Understanding the Method Identifier

Every method has a name that must be a legal C# identifier; that is, it must not contain spaces and must begin with a letter of the alphabet or an underscore. By convention, many programmers start method names with a verb because methods cause actions. Examples of conventional method names include DeductTax() and DisplayNetPay().

Every method name is followed by a set of parentheses. Sometimes these parentheses contain parameters, but in the simplest methods, the parentheses are empty. A parameter to a method is a variable that holds data passed to a method when it is called. The terms argument and parameter are closely related. An argument is data in a method call and a parameter receives an argument's value when the method executes.

## Creating a Simple Method

In summary, the first methods you write in console-based applications will be public, static, and void and will have empty parameter lists. Therefore, you can write the ShowWelcomeMessage() method as it is shown in Figure 7-2. According to its declaration, the method is public and static. It returns nothing, so its return type is void. Its identifier is ShowWelcomeMessage, and it receives nothing, so the parentheses are empty. The method body, consisting of three WriteLine() statements, appears within curly braces.

```
public static void ShowWelcomeMessage()
{
   Console.WriteLine("Welcome");
   Console.WriteLine("It's a pleasure to serve you");
   Console.WriteLine("Enjoy the program");
}
```

Figure 7-2 The ShowWelcomeMessage() method

You can place any statements you want within a method body, and you can declare variables within a method. When a variable is declared within a method, it is known only from that point to the end of the method; the variable is not known to other methods in the same class. A program element's scope is the segment of code in which it can be used.

You can place a method in its own file, as you will learn in the next section. You also can place a method within the file of a program that will use it, but you cannot place a method within any other method. Figure 7-3 shows the two locations where you can place the ShowWelcomeMessage() method within the HelloClass program file—before the Main() method header or after the Main() method’s closing brace.

```
using System;
public class HelloClass
{
    // The ShowWelcomeMessage() method could go here
    public static void Main()
    {
        Console.WriteLine("Hello");
    }
    // Alternatively, the ShowWelcomeMessage() method could go here
    // But it cannot go in both places
}
```

Figure 7-3 Placement of methods

If a Main() method calls the ShowWelcomeMessage() method, then you simply use the ShowWelcomeMessage() method’s name as a statement within the body of the Main() method. Figure 7-4 shows the complete program with the method call shaded, and Figure 7-5 shows the output.

```
using System;
public class HelloClass
{
    public static void Main()
    {
        ShowWelcomeMessage();
        Console.WriteLine("Hello");
    }
    public static void ShowWelcomeMessage()
    {
        Console.WriteLine("Welcome");
        Console.WriteLine("It's a pleasure to serve you");
        Console.WriteLine("Enjoy the program");
    }
}
```

Figure 7-4 HelloClass program with Main() method calling the ShowWelcomeMessage() method

The ShowWelcomeMessage() method must be static because it is called from Main(), which is also static, and no object is created to use the ShowWelcomeMessage() method.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_304_0.png)

Figure 7-5 Output of HelloClass program

When the Main() method executes, it calls the ShowWelcomeMessage() method, and then it displays “Hello.” Because the Main() method calls the ShowWelcomeMessage() method before it displays “Hello,” the three lines that make up the welcome message appear first in the output.

Each of two different classes can have its own method named ShowWelcomeMessage(). Such a method in the second class would be entirely distinct from the identically named method in the first class.

## Writing Methods with No Parameters and No Return Value

- 1. A method header must contain declared accessibility.
- 2. A method header must contain a return type.
- 3. A method header must contain an identifier.

The false statement is #1. Declaring accessibility in a method header is optional. If you do not use an access modifier, the method is private by default.

## Writing Methods That Require a Single Argument

Some methods require additional information. If a method could not receive arguments, then you would have to write an infinite number of methods to cover every possible situation. For example, when you make a dental appointment, you do not need to employ a different method for every date of the year at every possible time of day. Rather, you can supply the date and time as information to the method, and no matter what date and time you supply, the method is carried out correctly. If you design a method to triple numeric values, it makes sense that you can supply the Triple() method with an argument representing the value to be tripled, rather than having to develop a Triple1() method, a Triple2() method, and so on.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_305_0.png)

You already have used a method to which you supplied a wide variety of parameters. At any call, the System.WriteLine() method can receive any one of an infinite number of strings as a parameter—"Hello", "Goodbye", and so on. No matter what message you send to the WriteLine() method, the message will be displayed correctly.

When you write the declaration for a method that accepts a parameter, you need to include the following items within the method declaration parentheses:

- The type of the parameter
- A local identifier (name) for the parameter

For example, consider a public method named DisplaySalesTax(), which multiplies a selling price by 7% and displays the result. The method header for a usable DisplaySalesTax() method could be the following:

```
public static void DisplaySalesTax(double saleAmount)
```

You can think of the parentheses in a method declaration as a funnel into the method—data parameters listed there are “dropping in” to the method.

The parameter double saleAmount within the parentheses indicates that the DisplaySalesTax() method will receive a value of type double. Within the method, the value will be known as saleAmount. Figure 7-6 shows a complete method.

```
public static void DisplaySalesTax(double saleAmount)
{
    double tax;
    const double RATE = 0.07;
    tax = saleAmount * RATE;
    Console.WriteLine("The tax on {0} is {1}",
        saleAmount.ToString("C"), tax.ToString("C"));
}
```

Figure 7-6 The DisplaySalesTax() method
