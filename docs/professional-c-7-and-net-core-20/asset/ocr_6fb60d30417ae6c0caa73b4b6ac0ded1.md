> > NOTE With C# 7, the switch statement has been enhanced with pattern matching. Using pattern matching, the ordering of the cases becomes important. Read Chapter 13, “Functional Programming with C#,” for more information about the switch statement using pattern matching.

# # Loops

C# provides four different loops (for, while, do . . . while, and foreach) that enable you to execute a block of code repeatedly until a certain condition is met.

# ## The for Loop

C# for loops provide a mechanism for iterating through a loop whereby you test whether a particular condition holds true before you perform another iteration. The syntax is

+   where:
+   - The initializer is the expression evaluated before the first loop is executed (usually initializing a local variable as a loop counter).
+   - The condition is the expression checked before each new iteration of the loop (this must evaluate to true for another iteration to be performed).
+   - The iterator is an expression evaluated after each iteration (usually incrementing the loop counter).

The iterations end when the condition evaluates to false.

The for loop is a so-called pretest loop because the loop condition is evaluated before the loop statements are executed; therefore, the contents of the loop won’t be executed at all if the loop condition is false.

The for loop is excellent for repeating a statement or a block of statements for a predetermined number of times. The following example demonstrates typical usage of a for loop. It writes out all the integers from 0 to 99:

```
```csharp
for (int i = 0; i < 100; i = i + 1)
{
    Console.WriteLine(i);
}
```
```

Here, we declare an int called i and initialize it to zero. This is used as the loop counter. You then immediately test whether it is less than 100. Because this condition evaluates to true, you execute the code in the loop, displaying the value 0. You then increment the counter by one, and walk through the process again. Looping ends when i reaches 100.

Actually, the way the preceding loop is written isn’t quite how you would normally write it. C# has a shortcut for adding 1 to a variable, so instead of i = i + 1, you can simply write i++:

```
```csharp
for (int i = 0; i < 100; i++)
{
    // ...
}
```
```

You can also make use of type inference for the iteration variable i in the preceding example. Using type inference, the loop construct would be as follows:

```
```csharp
for (var i = 0; i < 100; i++)
{
    // ...
}
```
```