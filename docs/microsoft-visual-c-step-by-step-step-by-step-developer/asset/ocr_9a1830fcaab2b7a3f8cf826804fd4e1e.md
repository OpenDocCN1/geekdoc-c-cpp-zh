12. Verify that the Result box contains the message “4 remainder 7.”

![](bbox=[0.183, 0.091, 0.765, 0.393])

13. Return to Visual Studio. On the **Debug** menu, select **Stop Debugging**.

# Applying scope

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