Hopefully, you can begin to see how methods are helpful. We can bundle a pile of statements into a method and name it. Once defined, we can trust the method to do its intended job (as long as there are no bugs). It becomes a new high-level command we can run whenever we need it. We can reuse it without copying and pasting it.

# Methods Get Their Own Variables

Methods get their own set of variables to work with. This gives them their own sandbox to play in without interfering with the data of another method. Multiple methods can each use the same variable name, and they won't interfere with each other:

```
int current = Convert.ToInt32(Console.ReadLine());
CountToTen();
CountToTwenty();

void CountToTen()
{
    for (int current = 1; current <= 10; current++)
        Console.WriteLine(current);
}

void CountToTwenty()
{
    for (int current = 1; current <= 20; current++)
        Console.WriteLine(current);
}
```

CountToTen, CountToTwenty, and the main method each have a current variable, but the three variables are distinct. Each has its own memory location for the variable and will not affect the others. This separation allows you to work on one method at a time without worrying about what's happening in other methods. You don't need to keep the workings of the entire program in your head all at once.

The following code map shows this organization:

![](bbox=[0.22, 0.59, 0.77, 0.82])

Think back to Level 9, when we first introduced blocks and scope. Code in one of these elements can access everything in that code element, but also things in containing elements. That means local functions have access to the variables in the Main method:

```
string text = Console.ReadLine();

void DisplayText()
```