# Returning Early

A return statement on the final line of a method is common, but a return statement can occur anywhere in a method. Returning before the last line of the method is called returning early or an early exit. Returning early is especially common if you have loops and ifs in your code. The method below will repeatedly ask for a name until the user enters some actual text instead of just hitting Enter:

```
string GetUserName()
{
    while (true)
    {
        Console.Write("What is your name? ");
        string name = Console.ReadLine();
        if (name != "") // Empty string
        {
            return name;
        }
        Console.WriteLine("Let's try that again.");
    }
}
```

Whenever a return statement is reached, the flow of execution will leave the method immediately, regardless of whether it is the last line in the method or not.

While return statements can go anywhere in a method, all pathways must specify the returned value. By listing a non-void return type, you promise to produce a result. You have to deliver on that promise no matter what if statements and loops you encounter.

A method whose return type is void indicates that it does not produce or return a value. They can just run until the end of the method with no return statements. However, void methods can still return early with a simple return; statement:

```
void Count(int numberToCountTo)
{
    if (numberToCountTo < 1)
    {
        return;
    }

    for (int index = 1; index <= numberToCountTo; index++)
    {
        Console.WriteLine(index);
    }
}
```

# Multiple Return Values?

In C#, as in many programming languages, you cannot return more than one thing at a time. But this limitation sounds worse than it is. There are several ways we can work around it. We will soon see ways to pack multiple pieces of data into a single container, starting with tuples in Level 17 and classes in Level 18. Later, we will see how to make an output parameter (Level 34), which also supplies data to the calling method. While we can only technically return a single item, the tools available mean this isn't very limiting in practice.

# Method OVERLOADING

Each method you create should get a unique name that describes what it does. However, sometimes you have two methods that do essentially the same job, just with slightly different parameters. Two methods can share a name as long as their parameter lists are different. Sharing a name is called method overloading, or simply overloading, and people call the various methods by the same name overloads.