```
```
}
// Everything down here, after the if-statement will also always be executed.
Console.ReadKey();
}
}
```

```

Remember back in Chapter 7, that I said the "=" operator doesn't mean equals, like we find in math? Neither does the equality operator ("==") that we see here, though it is much closer. In math, to say that two things are equal is an assertion that the two are exactly equivalent to each other, just written in different forms. The equality operator in C# is a little different, in that it is a check, or a query to see if two things currently have the same value. If they do, the comparison evaluates to **true**, and if not, the comparison evaluates to **false**.

# The 'else' Statement

So what if you want to do something in one case, but otherwise, do something else? For instance, what if you want to print out "You win!" if the student got 100, but "You lose!" if they didn't? That's easy to do using an **else** block immediately after the **if** block:

```
```csharp
if(score == 100)
{
    // This code gets executed when the condition is met.
    Console.WriteLine("Perfect score! You win!");
}
else
{
    // This code gets executed when it is not.
    Console.WriteLine("Not a perfect score. You lose.");
}
```
```

The thing to remember here (and use it to your advantage) is that one or the other block of code will be executed, but not both. If it does one, it won't do the other, but it will for sure do one of them.

# 'else if' Statements

You can also get more creative with **if** and **else**, stringing together many of them:

```
```csharp
if(score == 100)
{
    Console.WriteLine("Perfect score! You win!");
}
else if(score == 99)
{
    Console.WriteLine("Missed it by THAT much."); // Get Smart reference, anyone?
}
else if(score == 0)
{
    Console.WriteLine("You must have been TRYING to get that bad of a score.");
}
else
{
    Console.WriteLine("Ah, come on! That's just boring. Next time get a more interesting score.");
}
```
```

In this code, one (and only one) of the blocks will get executed, based on the score.

While most of the **if** and **else** blocks that we've looked at so far have had only one statement in them, that's not a requirement. You can have as much code inside of each set of curly braces as you want.