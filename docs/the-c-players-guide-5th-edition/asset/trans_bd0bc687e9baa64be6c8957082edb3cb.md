

```
Console.WriteLine(current);
```

The line that says `void CountToTen()`, the curly braces, and everything inside them defines a new `CountToTen` method.

For the moment, let’s focus on that `void CountToTen()` line. This line *declares* or creates a method and establishes how to use it.

`CountToTen` is the method’s name. Like variables, you have a lot of flexibility in naming your methods, but most C# programmers will use `UpperCamelCase` for all method names.

The `void` part, before the name, is the method’s *return type*. We’ll deal with this in more depth later. For now, all we need to know is that `void` means the method does not produce a result.

Every method declaration includes a set of parentheses containing information for the method to use. `CountToTen` doesn’t need any information to do its job, so we’ve left the parentheses empty for now.

After the declaration is the method’s *body*, containing all the code that should run when called. In this case, the body is the curly braces and all statements in between. All of the code we have used in the past—loops, *ifs*, calls to `Console.WriteLine`, etc.—can all be used in any method you create.

## Local Functions

Our definition of `CountToTen` above puts it inside of the main method. The code map below illustrates this arrangement:

![](img/9ce8c0e963fe8294e46e67b61b01d03b_117_0.png)

Until now, we have only seen methods that live directly in a class. For example, `WriteLine` lives in `Console`, and `Main` lives in `Program`. This code map shows that methods can also be defined inside other methods.

Once we start making classes (Level 18), nearly all of our methods will live in a class. Until then, we can define methods inside our main method.

While we’re on the subject, let’s get precise in our terminology: C# programmers often use the words *method* and *function* synonymously. But there are some subtle differences. Formally, any reusable, callable code block is a function. A function is also a method if it is a member of a class. So technically, `Main` is a method, but `CountToTen` is not. Functions that are defined inside of other functions are known as *local functions*. So `CountToTen` is a local function, but Main is not. In casual conversation, C# programmers will use both *method* or *function* interchangeably (with *method* being more common) and only get formal or specific when the distinction matters. For example, somebody might say, "I don't think that should be a local function. I think it should be an actual method."

A local function can live anywhere within its containing method. You could put them at the top, above your other statements, at the bottom, after all your other statements, somewhere in the middle, or scattered across the method. The compiler doesn't care where they go. The compiler extracts them and gives them slightly different names behind the scenes, so it doesn't care about the ordering. Since they can go anywhere, use that to your advantage, and put them in the place that makes the code most understandable. For our main method, I feel it makes the most sense to put these after everything else, so that is what I will do in this book.

## CALLING A METHOD

Our code above defined a **CountToTen** method but didn't put it to use. Let's fix that. We've called methods before, like **Console.WriteLine**, so the syntax should be familiar:

```
CountToTen();

void CountToTen()
{
    for (int current = 1; current <= 10; current++)
    {
        Console.WriteLine(current);
    }
}
```

The most notable difference is that we didn't put a class name first, as we've done with **Console.WriteLine**. Since **CountToTen** lives in our main method, we can refer to it without any qualifiers from anywhere in the main method.

Let's take a moment to consider how this code runs. When this main method begins, it encounters the call to **CountToTen**. Your program notes where it was in the main method, jumps over to the **CountToTen** method, and runs the instructions it finds there (the **for** loop). After running the loop to completion, the flow of execution hits the end of **CountToTen**, looks back at the notes it made about where it came from, and returns to that place, resuming execution back in the main method. In this case, there are no more statements to run, and the main method ends, finishing the program.

Notably, just because the definition of **CountToTen** lives at the end of the method does not mean it will get called then. Only an actual method call will cause the end of the method to run. A definition alone is not sufficient for that.

We can, of course, call our new method more than once. Reusing code is a key reason for methods in the first place:

```
CountToTen();
CountToTen();

void CountToTen()
{
    for (int current = 1; current <= 10; current++)
    {
        Console.WriteLine(current);
    }
}
```

Hopefully, you can begin to see how methods are helpful. We can bundle a pile of statements into a method and name it. Once defined, we can trust the method to do its intended job (as long as there are no bugs). It becomes a new high-level command we can run whenever we need it. We can reuse it without copying and pasting it.

## Methods Get Their Own Variables

Methods get their own set of variables to work with. This gives them their own sandbox to play in without interfering with the data of another method. Multiple methods can each use the same variable name, and they won't interfere with each other:

```
int current = Convert.ToInt32(Console.ReadLine());
CountToTen();
CountToTwenty();

void CountToTen()
{
    for (int current = 1; current <= 10; current++)
        Console.WriteLine(current);
}

void CountToTwenty()
{
    for (int current = 1; current <= 20; current++)
        Console.WriteLine(current);
}
```

CountToTen, CountToTwenty, and the main method each have a current variable, but the three variables are distinct. Each has its own memory location for the variable and will not affect the others. This separation allows you to work on one method at a time without worrying about what's happening in other methods. You don't need to keep the workings of the entire program in your head all at once.

The following code map shows this organization:

![](img/9ce8c0e963fe8294e46e67b61b01d03b_119_0.png)

Think back to Level 9, when we first introduced blocks and scope. Code in one of these elements can access everything in that code element, but also things in containing elements. That means local functions have access to the variables in the Main method:

```
string text = Console.ReadLine();

void DisplayText()
{
Console.WriteLine(text); // DANGER!
}
```

![](img/9ce8c0e963fe8294e46e67b61b01d03b_120_0.png)

Because the scope for the `text` variable is the main method, and because that encompasses the `DisplayText` method, `DisplayText` can reach up to the main method and use its `text` variable.

There is a place for this, but it is rare. We'll talk through when this is useful in Level 34. The main problem with reaching up to these other variables is that it curtails your ability to work on each method independently since they're sharing variables. There are other tools that let us share data between methods without this problem. We'll discuss two of them (parameters and return values) later in this level.

If you're worried that you might accidentally use a variable from the containing method, you can put the `static` keyword at the front of your method definition:

```
static void CountToTen() { ... }
```

With `static` on your method, if you use a variable in the containing method, the compiler will give you an error. I won't typically do that in this book, but if you keep accidentally using variables from outside the method, you might consider using `static` as a safety precaution.

## PASSING DATA TO A METHOD

If a method needs data to do its job, it can define special variables called _parameters_ to hold this data. Unlike the variables we have seen so far, the calling method initializes these variables when the method is called. (By the way, variables that are not parameters—the kind we have been using so far—are called _local variables_.)

Parameters give methods flexibility. Earlier, we defined a `CountToTen` and a `CountToTwenty` method. With parameters, we can replace both with a single method.

Parameters are defined inside of a method's parentheses:

```
void Count(int numberToCountTo)
{
    for (int current = 1; current <= numberToCountTo; current++)
        Console.WriteLine(current);
}
```

