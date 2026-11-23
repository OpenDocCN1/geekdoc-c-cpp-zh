+   - The initializer is the expression evaluated before the first loop is executed (usually initializing a local variable as a loop counter).
+   - The condition is the expression checked before each new iteration of the loop (this must evaluate to true for another iteration to be performed).
+   - The iterator is an expression evaluated after each iteration (usually incrementing the loop counter).

The iterations end when the condition evaluates to false.

The for loop is a so-called pretest loop because the loop condition is evaluated before the loop statements are executed, and so the contents of a loop won’t be executed at all if the loop condition is false.

The for loop is excellent for repeating a statement or a block of statements for a predetermined number of times. The following example is typical of the use of a for loop. The following code will write out all the integers from 0 to 99:

```
```csharp
for (int i = 0; i < 100; i=i+1) // This is equivalent to
{ // For i = 0 to 99 in VB.
    Console.WriteLine(i);
}
```
```

Here, you declare an int called i and initialize it to zero. This will be used as the loop counter. You then immediately test whether it is less than 100. Because this condition evaluates to true, you execute the code in the loop, displaying the value 0. You then increment the counter by one, and walk through the process again. Looping ends when i reaches 100.

Actually, the way the preceding loop is written isn’t quite how you would normally write it. C# has a shorthand for adding 1 to a variable, so instead of i = i + 1, you can simply write i++:

```
```csharp
for (int i = 0; i < 100; i++)
{
    // etc.
}
```
```

You can also make use of type inference for the iteration variable i in the preceding example. Using type inference the loop construct would be:

```
```csharp
for (var i = 0; i < 100; i++)
...
```
```

It’s not unusual to nest for loops so that an inner loop executes once completely for each iteration of an outer loop. This scheme is typically employed to loop through every element in a rectangular multidimensional array. The outermost loop loops through every row, and the inner loop loops through every column in a particular row. The following code displays rows of numbers. It also uses another Console method, Console.Write(), which does the same as Console.WriteLine() but doesn’t send a carriage return to the output.

```
```csharp
using System;

namespace Wrox
{
    class MainEntryPoint
    {
        static void Main(string[] args)
        {
            // This loop iterates through rows
            for (int i = 0; i < 100; i+=10)
            {
                // This loop iterates through columns
                for (int j = i; j < i + 10; j++)
```
```