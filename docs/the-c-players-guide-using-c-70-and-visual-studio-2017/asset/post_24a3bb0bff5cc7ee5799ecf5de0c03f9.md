
```csharp
int a = 3;
int b = ++a; // Both 'a' and 'b' will now be 4.
int c = 3;
int d = c++; // The original value of 3 is assigned to 'd', while 'c' is now 4.
```

**a++** means, "give me the value in **a**, then increment **a**," while **++a** means, "increment **a** first, then give me the resulting value."

Using this operator to both modify a variable and return a result can be confusing. Even experienced programmers often don't readily remember the subtle differences between postfix and prefix notations without looking it up. It is more common to split the logic across two lines, which sidesteps the confusion:

```csharp
int a = 3;
a++;
int b = a;
int c = 3;
int d = c;
c++;
```

## 10 Decision Making

### In a Nutshell

- Decision making is the ability for a program to make choices and do different things conditionally.
- The **if** statement is the cornerstone of decision making in C#, and can optionally include **else** statements and **else-if** statements to create more sophisticated behavior:

  ```csharp
  if(condition)
  {
      // ...
  } else if(another condition)
  {
      // ...
  } else
  {
      // ...
  }
  ```

- In an **if** statement's condition block, you can use the operators `==`, `!=`, `<`, `>`, `<=`, and `>=` to check if something is "equal to", "not equal to", "less than", "greater than", "less than or equal to", or "greater than or equal to" the second side.
- The `!` operator reverses Boolean types.
- The operators `&&` (**and** operator) and `||` (**or** operator) allow you to check multiple things in an **if** statement.
- **if** statements can be nested.

Any program that does real work will have to make decisions. These decisions are made based on whether a particular condition holds true or not. Sections of code can run conditionally. The central piece of decision making is a special C# statement called an **if** statement. We'll start by looking at the **if** statement, along with a few related statements. Then we'll look at a variety of ways to compare two values. We'll then look at a few other special operators ("logical operators") that help us make more sophisticated conditions.

### The 'if' Statement

Imagine a simple scenario where a teacher is assigning grades and wants to know what grade a student should get based on their test score.

Grading systems vary throughout the world, but a pretty typical one is to give out the letters A, B, C, D, and F, where A represents a very high level of competence, F represents a failure, and B, C, and D represent varying levels in between.

The basic process is for the teacher to take a look at the student's score, and if it's 90 or higher, the student gets an 'A'. If they're lower than that, but still at 80 or higher, then they get a 'B', and so on, down to a failing grade. In order to figure out what grade a student should get, you need to make decisions based on some condition. We do things _conditionally_—meaning it only happens some of the time. We only give _some_ students As, while others get B's, and others fail.

As we start talking about decision making, let's go through the process of building a program that will determine a student's grade, based on their score.

Let's start at the beginning. In C#, decision making will always start with an if statement. A simple if statement can check if two things are equal, like the code below:

```csharp
if (score == 100)
{
    // Code between the curly braces is only executed when the condition in the parentheses is true.
    Console.WriteLine("Perfect score!");
}
```

That should be fairly straightforward. There are a few parts to a basic if statement. We start off by using the if keyword. Then in parentheses, we put the condition we're checking for.

There are many ways to define a condition, but for now, we simply use the == operator. The == operator is called the equality operator. It evaluates to true when the two things on each side are equal to each other.

We then use the curly braces ({ and }) to show a code block that should only be run when the condition is true—the student's score was 100, in this particular case.

So to put this in the context of a complete program, here is what this might look like in your code:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DecisionMaking
{
    class Program
    {
        static void Main(string[] args)
        {
            // Everything up here, before the if-statement will always be executed.
            int score;
            Console.WriteLine("Enter your score: ");
            string scoreAsText = Console.ReadLine();
            score = Convert.ToInt32(scoreAsText);

            if (score == 100)
            {
                // Code between the curly braces is executed when the condition is true.
                Console.WriteLine("Perfect score! You win!");
            }

            // Everything down here, after the if-statement will also always be executed.
            Console.ReadKey();
        }
    }
}
```

Remember back in Chapter 7, that I said the "=" operator doesn't mean equals, like we find in math? Neither does the equality operator ("==") that we see here, though it is much closer. In math, to say that two things are equal is an assertion that the two are exactly equivalent to each other, just written in different forms. The equality operator in C# is a little different, in that it is a check, or a query to see if two things currently have the same value. If they do, the comparison evaluates to **true**, and if not, the comparison evaluates to **false**.

### The 'else' Statement

So what if you want to do something in one case, but otherwise, do something else? For instance, what if you want to print out "You win!" if the student got 100, but "You lose!" if they didn't? That's easy to do using an **else** block immediately after the **if** block:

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

The thing to remember here (and use it to your advantage) is that one or the other block of code will be executed, but not both. If it does one, it won't do the other, but it will for sure do one of them.

### 'else if' Statements

You can also get more creative with **if** and **else**, stringing together many of them:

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

In this code, one (and only one) of the blocks will get executed, based on the score.

While most of the **if** and **else** blocks that we've looked at so far have had only one statement in them, that's not a requirement. You can have as much code inside of each set of curly braces as you want.

### Curly Braces Not Always Needed

So far, our examples have always had a block of code after the if or else statement, surrounded by curly braces. If you have exactly one statement, then you don't actually need the curly braces. So we could have written the previous code like this:

```csharp
if(score == 100)
    Console.WriteLine("Perfect score! You win!");
else if(score == 99)
    Console.WriteLine("Missed it by THAT much."); // Get Smart reference, anyone?
else if(score == 0)
    Console.WriteLine("You must have been TRYING to get that bad of a score.");
else
    Console.WriteLine("Ah, come on! That's just boring. Next time get a more interesting score.");
```

On the other hand, if you have multiple statements, you will always need the curly braces.

In a lot of cases, if it's just a single line, it can be more readable to leave off the curly braces, which have a tendency to add a lot of mental weight to the code. The code feels lighter without them.

It's important to remember one maintenance problem when you leave off the curly braces. There's a danger that as you make changes to your code later on, you might accidentally add in the new lines and forget to add the curly braces. This completely changes the way the code is executed, as shown here:

```csharp
if(score == 100)
    Console.WriteLine("Perfect score! You win!");
    Console.WriteLine("That's awesome!"); // Inadvertently executed every time.
```

Remember, whitespace doesn't matter in C#, so even though that last statement looks like it belongs in the if statement, it actually isn't there. The middle line will only be executed when the condition is met, but the last line will always be executed, because it isn't in the if statement.

Just be careful as you modify if statements so that you don't make this mistake. If you're adding a second line to the if statement, make sure you've also added in the curly braces as well.

### Relational Operators: ==, !=, <, >, <=, >=

Let's take a look at some better and more powerful ways to specify conditions. So far, we've only used the == operator to check if two things are exactly equal, but there are many others.

The == operator that we just saw is one of many relational operators, which is a fancy way of saying "an operator that compares two things." There are several others.

For instance, the != operator checks to see if two things are not equal to each other. You use this in the same way that we use ==, but it does the opposite:

```csharp
if(score != 100)
{
    // This code will be executed, as long as the score is not 100.
}
```

Then there's the > and < operators, which determine if something is greater than or less than something else. These work just like they do in math:

```csharp
if(score > 90)
{
    // This will only be executed if the score is more than 90.
    Console.WriteLine("You got an 'A'!");
}
```
