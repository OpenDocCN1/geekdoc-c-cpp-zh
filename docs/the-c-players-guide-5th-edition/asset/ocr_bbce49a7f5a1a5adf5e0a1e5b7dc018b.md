```
```csharp
if (score == 100)
{
    Console.WriteLine("A+!");
    Console.WriteLine("Perfect score!");
}
```
```

Using block statements with **if** is almost more common than not. Some C# programmers prefer to use curly braces all the time, even if they only contain a single statement. They feel it adds more structure, looks more organized, and helps them avoid mistakes.

Remember, even if you indent, if you don’t use a block statement, only the next statement is guarded by the **if**. The code below does not work as you’d expect from the indentation:

```
```csharp
if (score == 100)
Console.WriteLine("A+!");
Console.WriteLine("Perfect score!"); // BUG!
```
```

The “Perfect score!” text runs every single time. If you keep making this mistake, consider always using block statements to avoid this type of bug from the get-go.

# **Blocks, Variables, and Scope**

One thing that may be surprising about block statements is that they get their own variables. Variables created within a block cannot be used outside of the block. For example, this code won’t compile:

```
```csharp
string input = Console.ReadLine();
int score = Convert.ToInt32(input);

if (score == 100)
{
    char grade = 'A';
}

Console.WriteLine(grade); // COMPILER ERROR.
```
```

The variable **grade** *no longer exists* once you get to **Console.WriteLine** on the last line. If we were to draw this situation on a code map, it would look like this:

![](bbox=[0.44, 0.87, 0.68, 1.0])