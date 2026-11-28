
bool stillHasShields = shields > 0;
bool stillHasArmor = armor > 0;

if (stillHasShields || stillHasArmor)
Console.WriteLine("You're still alive! Keep going!");

## NESTING IF STATEMENTS

An if statement is just another statement. That means you can put an if statement inside of another if statement. Doing so is called nesting, or you might say, “this if statement is nested inside this other one.” For example:

```
if (shields <= 0)
{
    if (armor <= 0)
    Console.WriteLine("Shields and armor at zero! You're dead!");
    else
    Console.WriteLine("Shields are gone, but armor is keeping you alive!");
}
else
{
    Console.WriteLine("You still have shields left. The world is safe.");
}
```

But if you can nest if statements once, you can do it a dozen times. An if statement in an if statement in an if statement. Occasionally, you will encounter (or write) deeply nested if statements with many layers. These can get difficult to read, and I recommend keeping them as shallow as you can. Using bool variables can help with this.

## THE CONDITIONAL OPERATOR

C# has another operator that works like an if statement but is an expression instead of a statement. It is called the conditional operator (or sometimes the ternary operator because it is the only operator in C# that takes three inputs). It operates on three different expressions: a condition to check (a bool expression), followed by two other expressions, one that should be evaluated if the condition is true and the other that should be evaluated if the condition is false. It is done by placing these three expressions before, between, and after the ? and : symbols like this:

```
condition expression ? expression if true : expression if false
```

A simple example might look like this:

```
string textToDisplay = score > 70 ? "You passed!" : "You failed.";
Console.WriteLine(textToDisplay);
```

Remember that literals and variable access are both simple expressions. While the above code uses string literals, they could have been more complex. Combining three expressions can lead to complex code, so be cautious when using this to ensure that your code stays understandable.

## Challenge Watchtower 100 XP

There are watchtowers in the region around Consolas that can alert you when an enemy is spotted. With some help from you, they can tell you which direction the enemy is from the watchtower.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_97_0.png)

### Objectives:

- Ask the user for an x value and a y value. These are coordinates of the enemy relative to the watchtower's location.

- Using the image on the right, if statements, and relational operators, display a message about what direction the enemy is coming from. For example, "The enemy is to the northwest!" or "The enemy is here!"

## Level 10

### Switches

### Speedrun

- Switches are an alternative to multi-part **if** statements.
- The statement form: `switch (number) { case 0: DoStuff(); break; case 1: DoStuff(); break; default: DoStuff(); break; }`
- The expression form: `number switch { 0 => "zero", 1 => "one", _ => "other" }`

Most **if** statements are simple: a single **if**, an **if/else**, an **if/else if**, or an **if/else if/else**. But sometimes, they end up with long chains with many possible paths to take. In these lengthy cases, it can start to look and feel like a railroad switchyard—one track splits into many to allow for grouping or categorizing railcars along the various paths, like in the image below.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_98_0.png)

This analogy isn’t a coincidence; **C#** has a `switch` concept named after this exact railroad switching analogy. They are for situations where you want to go down one of many possible pathways called *arms*, based on a single value’s properties.

Every switch could also be written with **if** and **else**. The code might be simpler for either, depending on the situation.

There are two kinds of switches in **C#**: a `switch` statement and a `switch` expression. We will introduce both here. In Level 40, we will learn about patterns, which make switches much more powerful.

## SWITCH STATEMENTS

To illustrate the mechanics of a switch, consider a menu system where the user picks the number of the menu item they want to activate, and the program performs the chosen task:

```
Avast, matey! What be ye desire?
1 – Rest
2 – Pillage the port
3 – Set sail
4 – Release the Kraken
What be the plan, Captain?
```

We will keep the mechanics simple here and just display a message in response.

The if-based version might look like this:

```
int choice = Convert.ToInt32(Console.ReadLine());

if (choice == 1)
    Console.WriteLine("Ye rest and recover your health.");
else if (choice == 2)
    Console.WriteLine("Raiding the port town get ye 50 gold doubloons.");
else if (choice == 3)
    Console.WriteLine("The wind is at your back; the open horizon ahead.");
else if (choice == 4)
    Console.WriteLine("Tis but a baby Kraken, but still eats toy boats.");
else
    Console.WriteLine("Apologies. I do not know that one.");
```

This is a candidate for a switch, and the equivalent switch statement looks like this:

```
switch (choice)
{
    case 1:
        Console.WriteLine("Ye rest and recover your health.");
        break;
    case 2:
        Console.WriteLine("Raiding the port town get ye 50 gold doubloons.");
        break;
    case 3:
        Console.WriteLine("The wind is at your back; the open horizon ahead.");
        break;
    case 4:
        Console.WriteLine("Tis but a baby Kraken, but still eats toy boats.");
        break;
    default:
        Console.WriteLine("Apologies. I do not know that one.");
        break;
}
```

This illustrates the basic structure of a switch statement. It starts with the switch keyword. A set of parentheses enclose the value that decisions are based on. Curly braces denote the beginning and end of the switch block.

Each possible path or arm of the switch statement starts with the case keyword, followed by the value to check against. This is followed by any statements that should run if this arm's condition matches. Here, in each arm, we use Console.WriteLine to print out an appropriate message. Many statements can go into each arm (no curly braces necessary).

Each arm must end with a **break** statement. The **break** signals that the flow of execution should stop where it is and resume after the switch.

The **default** keyword provides a catch-all if nothing else was a match. If the user entered a 0 or an 88, this arm is the one that would execute. Strictly speaking, **default** can go anywhere in the list and still be the default option if there is no other match. But the convention is to put it at the end, which is a good convention to follow.

Having a **default** arm is common but optional. If your situation doesn't need it, skip it.

Execution through a **switch** statement starts by determining which arm to execute—the first matching condition or **default** if there is no other matching condition. It then runs the matching arm's statements and, when finished, jumps past the end of the switch.

The above code uses an **int** in the switch's condition, but any type can be used.

### Multiple Cases for the Same Arm

While most arms in a switch statement are independent of each other, C# does allow you to include multiple **case** statements for any given arm:

```
case 1:
case 2:
    Console.WriteLine("That's a good choice!");
    break;
```

In this case, if the value was **1** or **2**, the statements in this arm will be executed.

### SWITCH EXPRESSIONS

Switches also come in an expression format as well. In expression form, each arm is an expression, and the whole switch is also an expression. Our pirate menu looks like this when written as a switch expression:

```
string response;

response = choice switch
{
    1 => "Ye rest and recover your health.",
    2 => "Raiding the port town get ye 50 gold doubloons.",
    3 => "The wind is at your back; the open horizon ahead.",
    4 => "'Tis but a baby Kraken, still eats toy boats.",
    _ => "Apologies. I do not know that one."
};

Console.WriteLine(response);
```

A switch expression has a lot in common with a switch statement structurally but also has quite a few differences. For starters, in a switch expression, the switch's target comes before the **switch** keyword instead of after.

Aside from that difference, much of the clutter has been removed or simplified to produce more streamlined code. The **case** labels are gone, replaced with just the specific value you want to check for. Each arm also has that arrow operator (**=>**), which separates the arm's condition from its expression. The **breaks** are also gone; each arm can have only one expression, so the need to indicate the end is gone.
