not used accidentally by another method for which it was not designed. This is also good practice for implementing encapsulation; the inner workings of a large method, including the helper methods that it invokes, can be kept separate from other methods. This practice reduces any dependencies between large methods; you can safely change the implementation of a large method and the helper methods that it invokes without accidentally affecting other elements of your application.

You can create helper methods by nesting them inside the large method that uses them, as shown in the next exercise. This exercise calculates factorials. You can use factorials to determine how many ways you can arrange a given number of items. The factorial of a positive integer, n, is defined in a recursive manner as n * factorial(n - 1), where the factorial of 1 is 1. For example, the factorial of 3 is 3 * factorial(2), which is in turn 2 * factorial(1), which is 1. This calculation evaluates as 3 * 2 * 1, or 6. If you have three items in a set, you can arrange them in six different ways. Similarly, if you have 4 items, you can arrange them in 24 different ways (4 * factorial(3)), and you can arrange five items in 120 different ways (5 * factorial(4)).

# To calculate factorials

+   1. Start Visual Studio 2022 if it's not already running.

+   2. Open the Factorial solution, which is in the \Microsoft Press\VCSBS\Chapter 3\Factorial folder in your Documents folder.

+   3. In Solution Explorer, in the Factorials project, double-click the file Program.cs to display the code for the program in the Code and Text Editor window.

+   4. Add the following statements shown in bold to the body of the run method, between the opening and closing braces:

```
void run()
{
    Console.Write("Please enter a positive integer: ");
    string inputValue = Console.ReadLine();
    long factorialValue = CalculateFactorial(inputValue);
    Console.WriteLine($"Factorial({inputValue}) is {factorialValue}");
}
```

This code prompts the user to enter a numeric value and then calls the CalculateFactorial function (which you will write next) with this value before displaying the result.

+   5. Add a new method named CalculateFactorial below the run method. This method should take a string parameter named input and return a long integer value, as follows:

```
long CalculateFactorial(string input)
{
}
```

+   6. In the CalculateFactorial method, after the initial opening brace, add the statement shown here in bold:

```
long CalculateFactorial(string input)
{
    int inputValue = int.Parse(input);
}
```