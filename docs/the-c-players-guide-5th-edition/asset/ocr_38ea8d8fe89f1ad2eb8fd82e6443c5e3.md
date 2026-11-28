# LEVEL 13

# METHODS

+   **Speedrun**
+   * Methods let you name and reuse a chunk of code: `void CountToTen() { ... }`
+   * Parameters allow a method to work with different data each time it is called: `void CountTo(int amount) { ... }`
+   * Methods can produce a result with a return value: `int GetNumber() { return 2; }`
+   * Two methods can have the same name (an overload) if their parameters are different.
+   * Some simple methods can be defined with an expression body: `int GetNumber() => 2;`
+   * Recursion is when a method calls itself.

As we have collected more programming tools for our inventory, our programs are growing bigger. We need to start learning how to begin organizing our code. C# has quite a few tools for code organization, but the first one we'll learn is called a method.

We have already been both using and creating methods already. For example, we have used Console's Writeline method and Convert's ToInt32 method. And every program we have made has also had a main method, which contains the code we have written and is the entry point for our program.

But in this level, we will look at how we can make additional methods and use them to break our code into small, focused, and reusable elements in our code.

# DEFINING A METHOD

To make a new method, we need to understand where and how to make a method. The following code illustrates one way to do it:

```
Console.WriteLine("Hello, World!");

void CountToTen()
{
    for (int current = 1; current <= 10; current++)
```