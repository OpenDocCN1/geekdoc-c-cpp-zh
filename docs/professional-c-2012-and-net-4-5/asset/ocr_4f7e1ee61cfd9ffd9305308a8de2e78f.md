```
case "at":
    case "de":
        language = "German";
        Break;
    }
```

One intriguing point about the switch statement in C# is that the order of the cases doesn't matter—you can even put the default case first! As a result, no two cases can be the same. This includes different constants that have the same value, so you can't, for example, do this:

```
// assume country is of type string
const string england = "uk";
const string britain = "uk";
switch(country)
{
    case england:
    case britain: // This will cause a compilation error.
        language = "English";
        break;
}
```

The previous code also shows another way in which the switch statement is different in C# compared to C++. In C#, you are allowed to use a string as the variable being tested.

# Loops

C# provides four different loops (for, while, do . . . while, and foreach) that enable you to execute a block of code repeatedly until a certain condition is met.

# The for Loop

C# for loops provide a mechanism for iterating through a loop whereby you test whether a particular condition holds true before you perform another iteration. The syntax is

```
for (initializer; condition; iterator): statement(s);
```

where:

+   The initializer is the expression evaluated before the first loop is executed (usually initializing a local variable as a loop counter).

+   The condition is the expression checked before each new iteration of the loop (this must evaluate to true for another iteration to be performed).

+   The iterator is an expression evaluated after each iteration (usually incrementing the loop counter).

The iterations end when the condition evaluates to false.

The for loop is a so-called pretest loop because the loop condition is evaluated before the loop statements are executed; therefore, the contents of the loop won't be executed at all if the loop condition is false.

The for loop is excellent for repeating a statement or a block of statements for a predetermined number of times. The following example demonstrates typical usage of a for loop. It will write out all the integers from 0 to 99:

```
for (int i = 0; i < 100; i++) // This is equivalent to
    // For i = 0 To 99 in VB.
    {
        Console.WriteLine(i);
    }
```

Here, you declare an int called i and initialize it to zero. This will be used as the loop counter. You then immediately test whether it is less than 100. Because this condition evaluates to true, you execute the code