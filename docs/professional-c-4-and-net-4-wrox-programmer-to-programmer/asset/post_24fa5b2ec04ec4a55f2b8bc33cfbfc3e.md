
Each parameter consists of the name of the type of the parameter, and the name by which it can be referenced in the body of the method. Also, if the method returns a value, a return statement must be used with the return value to indicate each exit point. For example:

```
public bool IsSquare(Rectangle rect)
{
    return (rect.Height == rect.Width);
}
```

This code uses one of the .NET base classes, System.Drawing.Rectangle, which represents a rectangle.

If the method doesn't return anything, you specify a return type of void because you can't omit the return type altogether, and if it takes no arguments, you still need to include an empty set of parentheses after the method name. In this case, including a return statement is optional — the method returns automatically when the closing curly brace is reached. You should note that a method can contain as many return statements as required.

```
public bool IsPositive(int value)
{
    if (value > 0)
        return false;
    return true;
}
```

## Invoking Methods

The following example, MathTest, illustrates the syntax for definition and instantiation of classes, and definition and invocation of methods. Besides the class that contains the Main() method, it defines a class named MathTest, which contains a couple of methods and a field.

```
using System;

namespace Wrox
{
    class MainEntryPoint
    {
        static void Main()
        {
            // Try calling some static functions.
            Console.WriteLine("Pi is " + MathTest.GetPi());
            int x = MathTest.GetSquareOf(5);
            Console.WriteLine("Square of 5 is " + x);

            // Instantiate at MathTest object
            MathTest math = new MathTest(); // this is C#'s way of
            // instantiating a reference type

            // Call nonstatic methods
            math.value = 30;
            Console.WriteLine("Value of field of math variable contains " + math.value);
            Console.WriteLine("Square of 30 is " + math.GetSquare());
        }
    }

    // Define a class named MathTest on which we will call a method
    class MathTest
    {
        public int value;

        public int GetSquare()
        {
            return value*value;
        }

        public static int GetSquareOf(int x)
        {
            return x*x;
        }

        public static double GetPi()
        {
            return 3.14159;
        }
    }
}
```

Running the MathTest example produces these results:

```
Pi is 3.14159
Square of 5 is 25
Value field of math variable contains 30
Square of 30 is 900
```

As you can see from the code, the MathTest class contains a field that contains a number, as well as a method to find the square of this number. It also contains two static methods, one to return the value of pi and one to find the square of the number passed in as a parameter.

Some features of this class are not really good examples of C# program design. For example, `GetPi()` would usually be implemented as a `const` field, but following good design here would mean using some concepts that we have not yet introduced.

## Passing Parameters to Methods

In general, parameters can be passed into methods by reference or by value. When a variable is passed by reference, the called method gets the actual variable — so any changes made to the variable inside the method persist when the method exits. But, when a variable is passed by value, the called method gets an identical copy of the variable — which means any changes made are lost when the method exits. For complex data types, passing by reference is more efficient because of the large amount of data that must be copied when passing by value.

In C#, all parameters are passed by value unless you specifically say otherwise. However, you need to be careful in understanding the implications of this for reference types. Because reference type variables hold only a reference to an object, it is this reference that will be copied, not the object itself. Hence, changes made to the underlying object will persist. Value type variables, in contrast, hold the actual data, so a copy of the data itself will be passed into the method. An `int`, for instance, is passed by value to a method, and any changes that the method makes to the value of that `int` do not change the value of the original `int` object. Conversely, if an array or any other reference type, such as a class, is passed into a method, and the method uses the reference to change a value in that array, the new value is reflected in the original array object.

Here is an example, `ParameterTest.cs`, which demonstrates the following:

```
using System;

namespace Wrox
{
    class ParameterTest
    {
        static void SomeFunction(int[] ints, int i)
        {
            ints[0] = 100;
            i = 100;
        }

        public static int Main()
        {
            int i = 0;
            int[] ints = { 0, 1, 2, 4, 8 };
            // Display the original value.
            Console.WriteLine("i = {0}", i);
            Console.WriteLine("ints[0] = {0}", ints[0]);
            Console.WriteLine("Calling SomeFunction().");
            // After this method returns, ints will be changed,
            // but i will not.
            SomeFunction(ints, i);
            Console.WriteLine("i = {0}", i);
            Console.WriteLine("ints[0] = {0}", ints[0]);
            return 0;
        }
    }
}
```

code snippet ParameterTest.cs

The output of this is:

```
ParameterTest.exe
i = 0
ints[0] = 0
Calling SomeFunction ...
i = 0
ints[0] = 100
```

Notice how the value of i remains unchanged, but the value changed in ints is also changed in the original array.

The behavior of strings is different again. This is because strings are immutable (if you alter a string's value, you create an entirely new string), so strings don't display the typical reference-type behavior. Any changes made to a string within a method call won't affect the original string. This point is discussed in more detail in Chapter 9, "Strings and Regular Expressions".

## ref Parameters

As mentioned, passing variables by value is the default, but you can force value parameters to be passed by reference. To do so, use the ref keyword. If a parameter is passed to a method, and if the input argument for that method is prefixed with the ref keyword, any changes that the method makes to the variable will affect the value of the original object:

```
static void SomeFunction(int[] ints, ref int i)
{
    ints[0] = 100;
    i = 100; // The change to i will persist after SomeFunction() exits.
}
```

You will also need to add the ref keyword when you invoke the method:

```
SomeFunction(ints, ref i);
```

Finally, it is also important to understand that C# continues to apply initialization requirements to parameters passed to methods. Any variable must be initialized before it is passed into a method, whether it is passed in by value or by reference.

## out Parameters

In C-style languages, it is common for functions to be able to output more than one value from a single routine. This is accomplished using output parameters, by assigning the output values to variables that have been passed to the method by reference. Often, the starting values of the variables that are passed by reference are unimportant. Those values will be overwritten by the function, which may never even look at any previous value.

It would be convenient if you could use the same convention in C#. However, C# requires that variables be initialized with a starting value before they are referenced. Although you could initialize your input variables with meaningful values before passing them into a function that will fill them with real, meaningful ones, this practice seems at best needless and at worst confusing. However, there is a way to short-circuit the C# compiler's insistence on initial values for input arguments.

You do this with the out keyword. When a method's input argument is prefixed with out, that method can be passed a variable that has not been initialized. The variable is passed by reference, so any changes that the method makes to the variable will persist when control returns from the called method. Again, you also need to use the out keyword when you call the method, as well as when you define it:

```
static void SomeFunction(out int i)
{
    i = 100;
}

public static int Main()
{
    int i; // note how i is declared but not initialized.
    SomeFunction(out i);
    Console.WriteLine(i);
    return 0;
}
```

## Named Arguments

Typically, parameters need to be passed into a method in the same order that they are defined. Named arguments allow you to pass in parameters in any order. So for the following method:

```
string FullName(string firstName, string lastName)
{
    return firstName + " " + lastName;
}
```

The following method calls will return the same full name:

```
FullName("John", "Doe");
FullName(lastName: "Doe", firstName: "John");
```

If the method has several parameters, you can mix positional and named arguments in the same call.

## Optional Arguments

Parameters can also be optional. You must supply a default value for parameters that are optional. The optional parameter(s) must be the last ones defined as well. So the following method declaration would be incorrect:

```
void TestMethod(int optionalNumber = 10, int notOptionalNumber)
{
    System.Console.WriteLine(optionalNumber + notOptionalNumber);
}
```

For this method to work, the optionalNumber parameter would have to be defined last.
