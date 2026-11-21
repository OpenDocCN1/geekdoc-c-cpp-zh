
This method returns a tuple containing two values. These values contain the results of dividing the leftHandSide variable by the rightHandSide variable, as well as the remainder.

- 4. In the body of the method, add the code shown here in bold. This code performs the calculations and returns a tuple containing the results:

```
private (int, int) divide(int leftHandSide, int rightHandSide)
{
    expression.Text = $"{leftHandSide} / {rightHandSide}";
    int division = leftHandSide / rightHandSide;
    int remainder = leftHandSide % rightHandSide;
    return (division, remainder);
}
```

- 5. Scroll up to the calculateClick method and locate the following code near the end of the method:

```
else if (division.IsChecked.HasValue && division.IsChecked.Value)
{
    calculatedValue = divideValues(leftHandSide, rightHandSide);
    showResult(calculatedValue);
}
else if (remainder.IsChecked.HasValue && remainder.IsChecked.Value)
{
    calculatedValue = remainderValues(leftHandSide, rightHandSide);
    showResult(calculatedValue);
}
```

- 6. Delete this code. The divideValues and remainderValues methods no longer exist and have been replaced with the single divide method.

- 7. Add the following statements in place of the code you just deleted:

```
else if (division.IsChecked.HasValue && division.IsChecked.Value)
{
    int division, remainder;
    (division, remainder) = divide(leftHandSide, rightHandSide);
    result.Text = $"{division} remainder {remainder}";
}
```

This code calls the divide method. The values returned are displayed in the Result text block control.

- 8. In Solution Explorer, double-click the MainPage.xaml file to display the form in the Design View window.

- 9. Select the % Remainder option button. Then press Delete to remove it from the form. This option button is no longer required.

- 10. On the Debug menu, select Start Debugging to build and run the application.

- 11. In the Left Operand box, enter 59; in the Right Operand box, enter 13; select Division, and then select Calculate.

- 12. Verify that the Result box contains the message "4 remainder 7."

![](img/9e8943a8ec32fe260d556824a524bdf0_114_0.png)

- 13. Return to Visual Studio. On the **Debug** menu, select **Stop Debugging**.

## Applying scope

You create variables to hold values. You can create variables at various points in your applications. For example, the `calculateClick` method in the Methods project creates an `int` variable called `calculatedValue` and assigns it an initial value of 0, like this:

```
private void calculateClick(object sender, RoutedEventArgs e)
{
    int calculatedValue = 0;
    ...
}
```

This variable comes into existence at the point where it is defined, and subsequent statements in the `calculateClick` method can use it. This is an important point: A variable can be used only after it has been created. When the method has finished, this variable disappears and cannot be used elsewhere.

When a variable can be accessed at a particular location in a program, the variable is said to be in *scope* at that location. The `calculatedValue` variable has method scope; it can be accessed throughout the `calculateClick` method but not outside that method. You can also define variables with different scope—for example, you can define a variable outside a method but within a class, and this variable can be accessed by any method within that class. Such a variable is said to have *class scope*.

To put it another way, the scope of a variable is simply the region of the program in which that variable is usable. Scope applies to methods as well as variables. The scope of an identifier (of a variable or method) is linked to the location of the declaration that introduces the identifier in the program, as you will learn next.

## Defining local scope

The opening and closing braces that form the body of a method define the scope of the method. Any variables you declare inside the body of a method are scoped to that method; they disappear when the method ends and can be accessed only by code running in that method. These variables are called local variables because they are local to the method in which they are declared; they are not in scope in any other method.

The scope of local variables means that you cannot use them to share information between methods. Consider this example:

```
class Example
{
    void firstMethod()
    {
        int myVar;
        ...
    }

    void anotherMethod()
    {
        myVar = 42; // error - variable not in scope
        ...
    }
}
```

This code fails to compile because anotherMethod is trying to use the variable myVar, which is not in scope. The variable myVar is available only to statements in firstMethod that occur after the line of code that declares myVar.

## Defining class scope

The opening and closing braces that form the body of a class define the scope of that class. Any variables you declare within the body of a class (but not within a method) are scoped to that class. The proper C# term for a variable defined by a class is field. As mentioned, in contrast with local variables, you can use fields to share information between methods. Here’s an example:

```
class Example
{
    void firstMethod()
    {
        myField = 42; // ok
        ...
    }

    void anotherMethod()
    {
        myField++; // ok
        ...
    }

    int myField = 0;
}
```

The variable myField is defined in the class but outside the methods firstMethod and anotherMethod. Therefore, myField has class scope and is available for use by all methods in that class.

There is one other point to note about this example. In a method, you must declare a variable before you can use it. Fields are a little different. A method can use a field before the statement that defines the field; the C# compiler sorts out the details for you. Notwithstanding this capability of the compiler, most programmers consider it good practice to declare fields at the start of a class, before the methods that use them; it helps to aid in understanding of the data that the methods are using.

## Overloading methods

If two identifiers have the same name and are declared in the same scope, they are said to be overloaded. Often an overloaded identifier is a bug that's trapped as a compile-time error. For example, if you declare two local variables with the same name in the same method, the compiler reports an error. Similarly, if you declare two fields with the same name in the same class or two identical methods in the same class, you also get a compile-time error. This fact might seem hardly worth mentioning given that the compiler catches these errors. However, there's a way that you can overload an identifier for a method that is both useful and important.

Consider the WriteLine method of the Console class. You've already used this method for writing a string to the screen. However, when you type WriteLine in the Code and Text Editor window when writing C# code, notice that Microsoft IntelliSense gives you 18 different options!

Each version of the WriteLine method takes a different set of parameters. One version takes no parameters and simply outputs a blank line. Another version takes a bool parameter and outputs a string representation of its value (True or False). Yet another implementation takes a decimal parameter and outputs it as a string, and so on. At compile time, the compiler looks at the types of the arguments you're passing in and then arranges for your application to call the version of the method that has a matching set of parameters. Here's an example:

```
static void Main()
{
    Console.WriteLine("The answer is ");
    Console.WriteLine(42);
}
```

Overloading is primarily useful when you need to perform the same operation on different data types or varying groups of information. You can overload a method when the different implementations have different sets of parameters—that is, when they have the same name but a different number of parameters or when the types of the parameters differ. When you call a method, you supply a comma-separated list of arguments, and the number and type of the arguments are used by the compiler to select one of the overloaded methods. However, keep in mind that although you can overload the parameters of a method, you can't overload the return type of a method. In other words, you can't declare two methods with the same name that differ only in their return type. (The compiler is clever, but not that clever.)
