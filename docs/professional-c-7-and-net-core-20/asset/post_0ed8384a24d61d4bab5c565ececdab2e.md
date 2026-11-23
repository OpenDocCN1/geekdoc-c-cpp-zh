
The property names from the person object are inferred in the new object named captain, so the object named captain has FirstName, MiddleName, and LastName properties.

The actual type name of anonymous types is unknown; that's the name comes from. The compiler “makes up” a name for the type, but only the compiler is ever able to make use of it. Therefore, you can’t and shouldn’t plan on using any type reflection on the new objects because you won’t get consistent results.

## Methods

Note that official C# terminology makes a distinction between functions and methods. In C# terminology, the term “function member” includes not only methods, but also other nondata members of a class or struct. This includes indexers, operators, constructors, destructors, and—perhaps somewhat surprisingly—properties. These are contrasted with data members: fields, constants, and events.

## Declaring Methods

In C#, the definition of a method consists of any method modifiers (such as the method’s accessibility), followed by the type of the return value, followed by the name of the method, followed by a list of input arguments enclosed in parentheses, followed by the body of the method enclosed in curly braces:

```
[modifiers] return_type MethodName([parameters])
{
    // Method body
}
```

Each parameter consists of the name of the type of the parameter, and the name by which it can be referred in the body of the method. Also, if the method returns a value, a return statement must be used with the return value to indicate each exit point, as shown in this example:

```
public bool IsSquare(Rectangle rect)
{
    return (rect.Height == rect.Width);
}
```

If the method doesn’t return anything, specify a return type of void because you can’t omit the return type altogether; and if it takes no arguments, you still need to include an empty set of parentheses after the method name. In this case, including a return statement is optional—the method returns automatically when the closing curly brace is reached.

## Expression-Bodied Methods

If the implementation of a method consists just of one statement, C# gives a simplified syntax to method definitions: expression-bodied methods. You don’t need to write curly brackets and the return keyword with the new syntax. The operator => is used to distinguish the declaration of the left side of this operator to the implementation that is on the right side.

The following example is the same method before, IsSquare, implemented using the expression-bodied method syntax. The right side of the lambda operator defines the implementation of the method. Curly brackets and a return statement are not needed. What’s returned is the result of the statement, and the result needs to be of the same type as the method declared on the left side, which is a bool in this code snippet:

```
public bool IsSquare(Rectangle rect) => rect.Height == rect.Width;
```

## Invoking Methods

The following example illustrates the syntax for definition and instantiation of classes, and definition and invocation of methods. The class Math defines instance and static members (code file MathSample/Math.cs):

```
public class Math
{
    public int Value { get; set; }
    public int GetSquare() => Value * Value;
    public static int GetSquareOf(int x) => x * x;
    public static double GetPi() => 3.14159;
}
```

The Program class makes use of the Math class, calls static methods, and instantiates an object to invoke instance members (code file MathSample/Program.cs):

```
using System;
namespace MathSample
{
 class Program
 {
 static void Main()
 {
 // Try calling some static functions.
 Console.WriteLine($"PI is {Math.GetPi()}");
 int x = Math.GetSquareOf(5);
 Console.WriteLine($"Square of 5 is {x}");
 // Create an instance of an object
 var math = new Math(); // Instantiate a reference type
 // Call instance members
 math.Value = 30;
 Console.WriteLine($"Value field of math variable contains {math.Value}");
 Console.WriteLine($"Square of 30 is {math.GetSquare()}");
 }
 }
}
```

Running the MathSample example produces the following results:

```
PI is 3.14159
Square of 5 is 25
Value field of math variable contains 30
Square of 30 is 900
```

As you can see from the code, the Math class contains a property that contains a number, as well as a method to find the square of this number. It also contains two static methods: one to return the value of pi and one to find the square of the number passed in as a parameter.

Some features of this class are not really good examples of C# program design. For example, GetPi would usually be implemented as a const field, but following good design would mean using some concepts that have not yet been introduced.

## Method Overloading

C# supports method overloading—several versions of the method that have different signatures (that is, the same name but a different number of parameters and/or different parameter data types). To overload methods, simply declare the methods with the same name but different numbers of parameter types:

```
class ResultDisplayer
{
 public void DisplayResult(string result)
 {
 // implementation
 }
 public void DisplayResult(int result)
 {
 // implementation
 }
}
```

It's not just the parameter types that can differ; the number of parameters can differ too, as shown in the next example. One overloaded method can invoke another:

```
class MyClass
{
    public int DoSomething(int x)
    {
        return DoSomething(x, 10); // Invoke DoSomething with two parameters
    }

    public int DoSomething(int x, int y)
    {
        // implementation
    }
}
```

> NOTE: With method overloading, it is not sufficient to only differ overloads by the return type. It's also not sufficient to differ by parameter names. The number of parameters and/or types needs to differ.

## Named Arguments

Invoking methods, the variable name need not be added to the invocation. However, if you have a method signature like the following to move a rectangle

```
public void MoveAndResize(int x, int y, int width, int height)
```

and you invoke it with the following code snippet, it's not clear from the invocation what numbers are used for what:

```
r.MoveAndResize(30, 40, 20, 40);
```

You can change the invocation to make it immediately clear what the numbers mean:

```
r.MoveAndResize(x: 30, y: 40, width: 20, height: 40);
```

Any method can be invoked using named arguments. You just need to write the name of the variable followed by a colon and the value passed. The compiler gets rid of the name and creates an invocation of the method just like the variable name would not be there—so there's no difference within the compiled code. C# 7.2 allows for non-trailing named arguments. When you use earlier C# versions, you need to supply names for all arguments after the first named argument.

You can also change the order of variables this way, and the compiler rearranges it to the correct order. A big advantage you get with named arguments is shown in the next section with optional arguments.

## Optional Arguments

Parameters can also be optional. You must supply a default value for optional parameters, which must be the last ones defined:

```
public void TestMethod(int notOptionalNumber, int optionalNumber = 42)
{
    Console.WriteLine(optionalNumber + notOptionalNumber);
}
```

This method can now be invoked using one or two parameters. Passing one parameter, the compiler changes the method call to pass 42 with the second parameter.

```
TestMethod(11);
TestMethod(11, 22);
```

> NOTE: Because the compiler changes methods with optional parameters to pass the default value, the default value should never change with newer versions of the assembly. With a change of the default value in a newer version, if the caller is in a different assembly that is not recompiled, it would have the old default value. That’s why you should have optional parameters only with values that never change. In case the calling method is always recompiled when the default value changes, this is not an issue.

You can define multiple optional parameters, as shown here:

```
public void TestMethod(int n, int opt1 = 11, int opt2 = 22, int opt3 = 33)
{
    Console.WriteLine(n + opt1 + opt2 + opt3);
}
```

This way, the method can be called using 1, 2, 3, or 4 parameters. The first line of the following code leaves the optional parameters with the values 11, 22, and 33. The second line passes the first three parameters, and the last one has a value of 33:

```
TestMethod(1);
TestMethod(1, 2, 3);
```

With multiple optional parameters, the feature of named arguments shines. Using named arguments, you can pass any of the optional parameters—for example, this example passes just the last one:

```
TestMethod(1, opt3: 4);
```

> WARNING: Pay attention to versioning issues when using optional arguments. One issue is to change default values in newer versions; another issue is to change the number of arguments. It might look tempting to add another optional parameter as it is optional anyway. However, the compiler changes the calling code to fill in all the parameters, and that’s the reason earlier compiled callers fail if another parameter is added later on.

## Variable Number of Arguments

Using optional arguments, you can define a variable number of arguments. However, there’s also a different syntax that allows passing a variable number of arguments—and this syntax doesn’t have versioning issues.

Declaring the parameter of type array—the sample code uses an int array—and adding the params keyword, the method can be invoked using any number of int parameters.

```
public void AnyNumberOfArguments(params int[] data)
{
    foreach (var x in data)
    {
        Console.WriteLine(x);
    }
}
```

> NOTE: Arrays are explained in detail in Chapter 7, “Arrays.”
