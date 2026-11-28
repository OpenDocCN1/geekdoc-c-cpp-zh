
## Multiple and Zero Parameters

Our lambda expressions so far have all had a single parameter. Let’s talk about lambda expressions with zero or many parameters. When you have zero or multiple parameters, the parentheses come back. A lambda expression with two parameters looks like this:

```
(a, b) => a + b
```

A lambda expression with no parameters looks like this:

```
() => 4
```

These two cases require parentheses, but parentheses are always an option:

```
(n) => n % 2 == 0
```

## When Type Inference Fails

Sometimes, the compiler cannot infer the parameter types in a lambda expression. If you encounter this, you can name the types explicitly, as you might for a normal method:

```
(int n) => n % 2 == 0
```

Or:

```
(string a, string b) => a + b
```

If the compiler can’t correctly infer the return type of a method, you can write out the return type before the parentheses that contain the parameters like this:

```
bool (n) => n % 2 == 0
```

Or:

```
bool (int n) => n % 2 == 0
```

In all of these cases, parentheses are required.

## Discards

Lambdas are often used in places where the code demands certain parameters but where you may not need all of them. If so, you can use discards for those parameters with either of the following two forms:

```
(_ , _) => 1
```

```
(int _, int _) => 1
```

## LAMBDA STATEMENTS

Most of the time, when you want a simple single-use method, an expression is all you need, and lambda expressions are a good fit. You can use a lambda statement in the rare cases where a statement or several statements are required. Lambda expressions and lambda statements are both sometimes referred to by the shorter catch-all name lambda.

Making a statement lambda is simple enough. Replace the expression body with a block body:

```
Count(numbers, n => { return n % 2 == 0; });
```

Or this:

```
Count(numbers, n => { Console.WriteLine(n); return n % 2 == 0; });
```

In these cases, both the curly braces and **return** keyword (if needed) are added back in.

As your statement lambdas grow longer, you should also consider a simple private method or a local function instead. Long lambdas complicate the line of code they live in, and as they get longer, they also get more deserving of a descriptive name.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_325_0.png)

## CLOSURES

Lambdas and local functions can do something normal methods can't do. Consider this code:

```
int threshold = 3;
Count(numbers, x => x < threshold);
```

The lambda expression has one parameter: **x**. However, it can use the local variables of the method that contains it. Here, it uses **threshold**. Lambda expressions and local functions can *capture* variables from their environment. A method plus any captured variables from its environment is called a *closure*. The ability to capture variables is a mechanism that gives lambdas more power than a traditional method.

However, it is essential to note that this captures the local variables themselves, not just their values. If those variables change over time, you may be surprised by the behavior:

```
Action[] actionsToDo = new Action[10];
for (int index = 0; index < 10; index++)
    actionsToDo[index] = () => Console.WriteLine(index);
foreach (Action action in actionsToDo)
    action();
```

This stores ten **Action** delegates, each containing a delegate that refers to a lambda expression. Each one displays the contents of **index**. Like declaring any other method, the act of declaring the lambda expression does not run it immediately. In this case, it isn't run until the **foreach** loop, where the delegate executes. Each delegate captured the **index** variable. You might expect this code to display the numbers 0 through 9. In actuality, this code displays **10** ten times. By the time the lambdas run, **index** has been incremented to 10.

You can address this by storing the value in a local variable that never changes and letting the lambda capture this other variable instead:

```
for (int index = 0; index < 10; index++)
{
    int temp = index;
    actionsToDo[index] = () => Console.WriteLine(temp);
}
```

Remember that **temp**'s scope is just within the **for** loop. Each iteration through the loop will get its own variable, independent of the other passes through the loop.

As you can probably guess, the compiler is doing a lot of work behind the scenes to make captured variables and closures work. The compiler artificially extends the lifetime of those **temp** variables to allow them to stay around until the capturing delegate is cleaned up.

You can also capture variables and use closures with local functions. And remember, the methods you define with top-level statements, outside of any type, are local functions, which means such methods could technically use the variables in your main function.

While closures are very powerful, be careful about capturing variables that change over time. It almost always results in behavior you didn't intend. To prevent a lambda or local function from accidentally capturing local variables, you can add the static keyword to them, which causes any captured variables to become a compiler error:

```
Count(new int[] { 1, 2, 3 }, static n => { return n % 2 == 0; });
```

![](img/9ce8c0e963fe8294e46e67b61b01d03b_326_0.png)

## Knowledge Check Lambdas 25 XP

Check your knowledge with the following questions:

- 1. True/False. Lambda expressions are a special type of method.
- 2. True/False. You can name a lambda expression.
- 3. Convert the following to a lambda: `bool IsNegative(int x) { return x < 0; }`
- 4. True/False. Lambda expressions can only have one parameter.

Answers: (1) True. (2) False. (3) x => x < 0. (4) False.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_326_1.png)

## Challenge The Lambda Sieve 50 XP

The city of Lambdan, also on the Island of Deltia, believes that the great Numeromechanical Sieve, which you worked on in Level 36, could be made better by using lambda expressions instead of regular, named methods. If you can help them convince island leadership to make this change, they will give you the Lambda Medallion and pledge the Lambdani Fleet's assistance in the coming final battle.

## Objectives:

- Modify your The Sieve program from Level 36 to use lambda expressions for the constructor instead of named methods for each of the three filters.
- Answer this question: Does this change make the program shorter or longer?
- Answer this question: Does this change make the program easier to read or harder?

## LEVEL 39

FILES

## Speedrun

- File-related types all live in the System.IO namespace.
- File lets you read and write files: `string[] lines = File.ReadAllLines( "file.txt" ); File.WriteAllText( "file.txt", "contents" );`
- File does manipulation (create, delete, move, files); Directory does the same with directories.
- Path helps you combine parts of a file path or extract interesting elements out of it. The File class is a vital part of any file I/O.
- You can also use streams to read and write files a little at a time.
- Many file formats have a library you can reuse, so you do not have to do a lot of parsing yourself.

Many programs benefit from saving information in a file and later retrieving it. For example, you might want to save settings for a program into a configuration file. Or maybe you want to save high scores to a file so that the player's previous scores remain when you close and reopen the game.

The Base Class Library contains several classes that make this easy. We will look at how to read and write data to a file in this level.

All of the classes we discuss in this level live in the System.IO namespace. This namespace is automatically included in modern C# projects, but if you're using older code, you will need to use fully qualified names or add a `using System.IO;` directive (Level 33).

## THE FILE CLASS

The File class is the key class for working with files. It allows us to get information about a file and read and write its contents. To illustrate how the File class works, let's look at a small Message in a Bottle program, which asks the user for a message to display the next time the program runs. That message is placed in a file. When the program starts, it shows the message from before, if it can find one.

We can start by getting the text from the user. This uses only things familiar to us:
