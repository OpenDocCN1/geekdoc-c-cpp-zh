
If more than one statement is to be executed as part of either condition, these statements need to be joined together into a block using curly braces ({ }). (This also applies to other C# constructs where statements can be joined into a block, such as the for and while loops):

```csharp
bool isZero;
if (i == 0)
{
    isZero = true;
    Console.WriteLine("i is Zero");
}
else
{
    isZero = false;
    Console.WriteLine("i is Non-zero");
}
```

If you want to, you can use an if statement without a final else statement. You can also combine else if clauses to test for multiple conditions:

```csharp
using System;

namespace Wrox
{
    class MainEntryPoint
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Type in a string");
            string input;
            input = Console.ReadLine();
            if (input == "")
            {
                Console.WriteLine("You typed in an empty string.");
            }
            else if (input.Length < 5)
            {
                Console.WriteLine("The string had less than 5 characters.");
            }
            else if (input.Length < 10)
            {
                Console.WriteLine("The string had at least 5 but less than 10 Characters.");
            }
            Console.WriteLine("The string was " + input);
        }
    }
}
```

There is no limit to how many else ifs you can add to an if clause.

You'll notice that the previous example declares a string variable called input, gets the user to enter text at the command line, feeds this into input, and then tests the length of this string variable. The code also shows how easy string manipulation can be in C#. To find the length of input, for example, use input.Length.

One point to note about if is that you don't need to use the braces if there's only one statement in the conditional branch:

```csharp
if (i == 0)   // Let's add some brackets here.
    Console.WriteLine("i is Zero");   // This will only execute if i == 0
Console.WriteLine("I can be anything");   // Will execute whatever the
                                          // value of i
```

However, for consistency, many programmers prefer to use curly braces whenever they use an if statement.

The if statements presented also illustrate some of the C# operators that cause values. Note in particular that C# uses == to compare variables for equality. Do not use = for this purpose. A single = is used to assign values.

In C#, the expression in the if clause must evaluate to a Boolean. It is not possible to test an integer (returned from a function, say) directly. You have to convert the integer that is returned to a Boolean true or false, for example, by comparing the value with zero or with null:

```csharp
if (DoSomething() == 0)
{
    // Non-zero value returned
}
else
{
    // Returned zero
}
```

## The switch Statement

The switch statement is good for selecting one branch of execution from a set of mutually exclusive ones. It takes the form of a switch argument followed by a series of case clauses. When the expression in the switch argument evaluates to one of the values beside a case clause, the code immediately following the case clause executes. This is one example where you don't need to use curly braces to join statements into blocks; instead, you mark the end of the code for each case using the break statement. You can also include a default case in the switch statement, which will execute if the expression evaluates to none of the other cases. The following switch statement tests the value of the integerA variable:

```csharp
switch (integerA)
{
    case 1:
        Console.WriteLine("integerA =1");
        break;
    case 2:
        Console.WriteLine("integerA =2");
        break;
    case 3:
        Console.WriteLine("integerA =3");
        break;
    default:
        Console.WriteLine("integerA is not 1, 2, or 3");
        break;
}
```

Note that the case values must be constant expressions; variables are not permitted.

Though the switch statement should be familiar to C and C++ programmers, C#'s switch case is a bit safer than its C++ equivalent. Specifically, it prohibits fall-through conditions in almost all cases. This means that if a case clause is fired early on in the block, later clauses cannot be fired unless you use a goto statement to mark that you want them fired, too. The compiler enforces this restriction by flagging every case clause that is not equipped with a break statement as an error similar to this:

> Control cannot fall through from one case label ("case 2:") to another

Although it is true that fall-through behavior is desirable in a limited number of situations, in the vast majority of cases, it is unintended and results in a logical error that's hard to spot. Isn't it better to code for the norm rather than for the exception?

By getting creative with goto statements, however, you can duplicate fall-through functionality in your switch cases. But, if you find yourself really wanting to, you probably should reconsider your approach.

The following code illustrates both how to use goto to simulate fall-through, and how messy the resultant code can get:

```csharp
// assume country and language are of type string
switch(country)
{
    case "America":
        CallAmericanOnlyMethod();
        goto case "Britain";
    case "France":
        Language = "French";
        goto case "Britain";
    case "Britain":
        Language = "English";
        break;
}
```

There is one exception to the no-fall-through rule, however, in that you can fall through from one case to the next if that case is empty. This allows you to treat two or more cases in an identical way (without the need for goto statements):

```csharp
switch(country)
{
    case "au":
    case "uk":
    case "us":
        Language = "English";
        break;
    case "de":
        Language = "German";
        break;
}
```

One intriguing point about the switch statement in C# is that the order of the cases doesn't matter — you can even put the default case first! As a result, no two cases can be the same. This includes different constants that have the same value, so you can't, for example, do this:

```csharp
// assume country is of type string
const string england = "uk";
const string britain = "uk";
switch(country)
{
    case england:
    case britain:    // This will cause a compilation error.
        language = "English";
        break;
}
```

The previous code also shows another way in which the switch statement is different in C# compared to C++: In C#, you are allowed to use a string as the variable being tested.

## Loops

C# provides four different loops (for, while, do ... while, and foreach) that allow you to execute a block of code repeatedly until a certain condition is met.

### The for Loop

C# for loops provide a mechanism for iterating through a loop where you test whether a particular condition holds before you perform another iteration. The syntax is:

```csharp
for (initializer; condition; iterator)
    Statement(s)
```

- The initializer is the expression evaluated before the first loop is executed (usually initializing a local variable as a loop counter).
- The condition is the expression checked before each new iteration of the loop (this must evaluate to true for another iteration to be performed).
- The iterator is an expression evaluated after each iteration (usually incrementing the loop counter).

The iterations end when the condition evaluates to false.

The for loop is a so-called pretest loop because the loop condition is evaluated before the loop statements are executed, and so the contents of a loop won't be executed at all if the loop condition is false.

The for loop is excellent for repeating a statement or a block of statements for a predetermined number of times. The following example is typical of the use of a for loop. The following code will write out all the integers from 0 to 99:

```csharp
for (int i = 0; i < 100; i=i+1) // This is equivalent to
{ // For i = 0 to 99 in VB.
    Console.WriteLine(i);
}
```

Here, you declare an int called i and initialize it to zero. This will be used as the loop counter. You then immediately test whether it is less than 100. Because this condition evaluates to true, you execute the code in the loop, displaying the value 0. You then increment the counter by one, and walk through the process again. Looping ends when i reaches 100.

Actually, the way the preceding loop is written isn't quite how you would normally write it. C# has a shorthand for adding 1 to a variable, so instead of i = i + 1, you can simply write i++:

```csharp
for (int i = 0; i < 100; i++)
{
    // etc.
}
```

You can also make use of type inference for the iteration variable i in the preceding example. Using type inference the loop construct would be:

```csharp
for (var i = 0; i < 100; i++)
...
```

It's not unusual to nest for loops so that an inner loop executes once completely for each iteration of an outer loop. This scheme is typically employed to loop through every element in a rectangular multidimensional array. The outermost loop loops through every row, and the inner loop loops through every column in a particular row. The following code displays rows of numbers. It also uses another Console method, Console.Write(), which does the same as Console.WriteLine() but doesn't send a carriage return to the output.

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
