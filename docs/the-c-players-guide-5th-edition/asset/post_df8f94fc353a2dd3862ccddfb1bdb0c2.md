
## Ask for Help

If everything else fails, ask for help. Maybe another programmer around you can help you sort through the issue. Or perhaps a web search will find somebody who had the same problem in the past and wrote down their solution.

**stackoverflow.com** is a programming Q&A site full of questions and answers for almost any problem you may encounter. It is a lifesaver for programmers. But fair warning: Stack Overflow has some specific rules that are aggressively enforced. If you choose to ask questions, look to see if it has been asked first, and read the site’s rules before asking.

There is a Discord server for this book with a community of others who can help you get unstuck (**csharpplayersguide.com/discord**), especially if it relates specifically to something in this book.

## COMMON COMPILER ERRORS

Let’s go through some examples with some of the more common compiler errors.

### "The name ‘x’ doesn’t exist in the current context"

This error happens when you try to use a variable that has never been created or is not in scope in the location you are trying to use.

It could be that you mistyped something. This is easy to fix: change the spelling, and you’re done. In some cases, you spelled it correctly on the line with the error but misspelled it when you declared it. You may need to go back to where the variable is declared to check.

Other times this is a scope issue. A common occurrence is declaring a variable in block scope but then attempting to use it outside of the block:

```
for (int index = 0; index < 10; index++) { /* ... */ }
```

```
index = 10; // Can't use this here. It doesn't exist after the loop.
```

Address this by declaring the variable outside the block instead:

```
int index;
for (index = 0; index < 10; index++) { /* ... */ }
// Can use index after the loop now.
```

### ") expected", "} expected", "] expected", and "; expected"

These errors tell you that your grouping symbols have gone wrong. Usually, it means you forgot to place one of these, but other times it is because you got them out of order.

Fixing this is sometimes easier said than done:

```
for (int x = 0; x < 10; x++)
{
    for (int y = 0; y < 10; y++)
    {
        // Missing curly brace here.
    MoreCode();
}
// Error shows up here.
```

Based on the vertical alignment and whitespace above, the missing curly brace belongs to the **for** loop. But since whitespace does not matter in C#, the compiler will dutifully grab the next curly brace to close the loop, and the error shows up later than you may have assumed.

Extra or missing braces and brackets can lead to many other compiler errors because the compiler thinks everything is in a different logical spot than you intended. If this shows up in a list with many other errors, try fixing this first. It may automatically fix the rest.

### Cannot convert type 'x' to 'y'

The following three data conversion errors are common:

- Cannot implicitly convert type 'x' to 'y'.
- Cannot convert type 'x' to 'y'.
- Cannot implicitly convert type 'x' to 'y'. An explicit conversion exists (are you missing a cast?)

These typically appear when you mistake a variable or expression's type for another. Make sure that everything is using the types that you expected. You may need to cast.

### "not all code paths return a value"

If a method has a non-void return type, every path out of the method must return a value. This error is the compiler telling you that there is a way out of the method that does not return something. For example:

```
int DoSomething(int a)
{
    if (a < 10) return 0;
}
```

If **a** is less than **10**, then **0** is returned. But if **a** is **10** or more, no return value is defined. Fix this by adding an appropriate return statement where the compiler marked.

### "The type or namespace name 'x' could not be found"

The compiler must be able to find a type's definition for you to use it. This error indicates that it failed to find it. This could be a typo, but the cause is often a missing **using** directive at the top of the file. Figure out the type's fully qualified name and add a **using** directive (Level 33) for that namespace. There is also typically a Quick Action available.

Alternatively, it could be that the type is in a library or package that you have not referenced. If so, add a reference to it (Level 48).

| Knowledge Check | Compiler Errors | 25 XP |
|---|---|---|

Check your knowledge with the following questions:

- 1. **True/False.** Your program can still run when it has compiler warnings.
- 2. Name three ways to help work through or reduce tricky or problematic compiler errors.

## BONUS LEVEL C

## DEBUGGING YOUR CODE

### Speedrun

- Debugging lets you take a detailed look at how your program executes, making it easier to see what is going wrong.
- Use breakpoints to suspend the execution of your program at critical points.
- When suspended, you can step forward a little (or a lot) at a time.
- In some cases, you can even edit code as it is running and resume without restarting.

Getting code to compile is only the first step of making working code. Debugging is the act of removing bugs from your program. Being good at debugging is a skill that requires practice but is valuable to learn. You may not be good at it the first time, but you will get better.

When you debug your code, you do not have to go it alone. In this level, we will focus on learning how to use a powerful tool that aids you in debugging your code: the debugger. A debugger allows you to do interactive debugging. It will enable you to pause execution, inspect your program's variables, and step through your code one line at a time to see how it is changing. The debugger can help you see the problem more clearly, making it easier to fix bugs. Once you learn how to use the debugger, you will use it daily.

### Some Broken Sample Code

Debugging large programs can be challenging. Let's start with this simple illustrative example:

```
Console.Write("Enter a number: ");
double number = Convert.ToDouble(Console.ReadLine());
double clampedNumber = Clamp(0, 10, number);
Console.WriteLine($"Clamped: {clampedNumber}");

double Clamp(double value, double min, double max) // Also see Math.Clamp.
{
    if (value < min) return min;
    if (value < max) return max;
}
return value;
}
```

This Clamp method takes a value and a range. It returns the number closest to the original value while still in the given range. Suppose our range is 0 to 10. A value of 20 should result in 10. A value of -1 should result in 0. A value of 5 should result in 5.

That was the intent, but it is not what is happening. Passing in 20 gives us 10 as expected. But -1 and 5 also return 10. Did we just create a complicated way to return only 10?

Let's debug this and find out what's going on.

### PRINT DEBUGGING

Without a debugger, you might think to use Console.WriteLine to display relevant things as the program is running. This approach is called print debugging. Even with a debugger, it has its uses. The code below adds print debugging to Clamp to see what is happening:

```
double Clamp(double value, double min, double max)
{
    Console.WriteLine($"value={value} min={min} max={max}");
    if (value < min) { Console.WriteLine("returning min"); return min; }
    if (value > max) { Console.WriteLine("returning max"); return max; }
    Console.WriteLine("returning value");
    return value;
}
```

This change may be enough to reveal the problem. Perhaps you can see it in the output below:

```
Enter a number: -1
value=0 min=10 max=-1
returning min
Clamped: 10
```

Print debugging has its uses, but it also has two drawbacks:

- 1. You must change the code. You might break other things while adding (or later removing) these statements. And if you forget to remove them, your program will have more output than you intended. Adding all of these statements also makes the code harder to read.
- 2. Your program can quickly display lots of these debug statements, producing so much data that it is hard to see the problem in the clutter.

### USING A DEBUGGER

The alternative to print debugging is to use the debugger. This tool is designed to make it easy to walk through your code a little at a time and inspect the state of everything as you go. It is usually the fastest way to figure out what is going on without changing code.

When you run your program from Visual Studio, it automatically attaches a debugger to it. (You can also run without attaching a debugger by either (a) picking the Debug > Start Without Debugging menu item, (b) pressing Ctrl + F5, or (c) picking the light green arrow next to the regular start button.)
