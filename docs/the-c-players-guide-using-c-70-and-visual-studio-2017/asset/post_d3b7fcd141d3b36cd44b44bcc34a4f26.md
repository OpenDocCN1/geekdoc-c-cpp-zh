
## Multiple and Zero Parameters

Lambda expressions can have more than one parameter. To use more than one parameter, you simply list them in parentheses, separated by commas:

```csharp
(x, y) => x * x + y * y;
```

The parentheses are optional with one parameter, so in the earlier example, I’ve left them off.

This example above could have been written instead as a method like the following:

```csharp
public int HypotenuseSquared(int x, int y)
{
    return x * x + y * y;
}
```

Along the same lines, you can also have a lambda expression that has no parameters:

```csharp
() => Console.WriteLine("Hello World!")
```

## Type Inference Failures and Explicit Types

The C# compiler’s type inference is smart enough to look at most lambda expressions and figure out what variable types and return type you are working with, but in some cases, the type inference fails, and you have to fall back to explicitly stating the types in use, or the code won’t compile.

If this happens, you’ll need to explicitly put in the type of the variable, like this:

```csharp
(int x) => x % 2 == 0;
```

Using explicit types in your lambda expressions is always an option, not just when the compiler can’t infer the type. Most C# programmers will generally take advantage of type inference when possible in a lambda, but if you like the syntax better or if it makes some specific situation clearer, feel free to use a named type instead of just using type inference, even if it isn’t required.

## Statement Lambdas

As you’ve seen by now, most methods are more than one line long. While lambda expressions are particularly well suited for very short, single line methods, there will be times that you’ll want a lambda expression that is more than one line long. This complicates things a little bit, because now you’ll need to add in semicolons, curly braces, and a `return` statement, but it can still be done:

```csharp
(int x) => { bool isEven = x % 2 == 0; return isEven; }
```

The form we were using earlier is called an *expression lambda*, because it had only one expression in it. This new form is called a *statement lambda*. As a statement lambda gets longer, you should probably consider pulling it out into its own method.

## Scope in Lambda Expressions

From what we’ve seen so far, lambda expressions have basically behaved like a normal method, only embedded in the code and with a different, cleaner syntax. But now I’m going to show you something that will throw you for a loop.

Inside of a lambda expression, you can access the variables that were in scope at the location of the lambda expression. Take the following code, for example:

```csharp
int cutoffPoint = 5;
List<int> numbers = new List<int>() { 1, 7, 4, 2, 5, 3, 9, 8, 6 };
IEnumerable<int> numbersLessThanCutoff = numbers.Where(x => x < cutoffPoint);
```

If our lambda expression had been turned into a method, we wouldn't have access to that **cutoffPoint** variable. (Unless we supplied it as a parameter.) This actually adds a ton of power to the way lambda expressions can work, so it is good to know about.

(For what it's worth, anonymous methods have the same feature.)

## Expression-Bodied Members

Lambda expressions were introduced to C# in version 3.0, and as I mentioned earlier, one of the big draws to it is that the syntax is much more concise. That's great for short methods that would otherwise require a lot of overhead to define.

C# 6.0 extends this a little, allowing you to use the same expression syntax to define normal non-lambda methods within a class. For example, consider the method below:

```csharp
public int ComputeSquare(int value)
{
    return value * value;
}
```

Now that we know about lambda expressions and the syntax that goes with them, it makes sense to point out that this method could also be implemented with the same expression syntax:

```csharp
public int ComputeSquare(int value) => value * value;
```

This only works if the method can be turned into a single expression. In other words, we can use the expression lambda syntax, but not the statement lambda syntax. If we need a statement lambda, we would just write a normal method.

This syntax is not just limited to methods. Any method-like member of a type can use the same syntax. So that includes indexers, operator overloads, and properties (though this only applies to read-only properties where your expression defines the getter and the property has no setter). The following simple class shows all four of these in operation:

```csharp
public class SomeSortOfClass
{
    // These two private instance variables are used by the methods below.
    private int x;
    private int[] internalNumbers = new int[] { 1, 2, 3 };

    // Property (read-only, no setter allowed)
    public int X => x;

    // Operator overload
    public static int operator +(SomeSortOfClass a, SomeSortOfClass b) => a.X + b.X;

    // Indexer
    public int this[int index] => internalNumbers[index];

    // Normal method
    public int ComputeSquare(int value) => value * value;
}
```

## Lambdas vs. Local Functions

In all cases where you might use a lambda, you could also use a local function, which was introduced in Chapter 28. The scenarios in which you might use a lambda are also good fits for local functions, and the two can even be combined together, using an expression-bodied local function. To illustrate, consider the following three methods which are all equivalent in terms of functionality:

```csharp
public static IEnumerable<int> FindEvenNumbers1(List<int> numbers)
{
    return numbers.Where(x => x % 2 == 0); // Plain lambda expression.
}

public static IEnumerable<int> FindEvenNumbers2(List<int> numbers)
{
    bool IsEven(int number) // Local function.
    {
        return number % 2 == 0;
    }

    return numbers.Where(IsEven);
}

public static IEnumerable<int> FindEvenNumbers3(List<int> numbers)
{
    bool IsEven(int number) => number % 2 == 0; // Expression-bodied local function.
    return numbers.Where(IsEven);
}
```

Each of the three above options are functionally equivalent, but with rather different syntax. The first is a plain lambda expression. This is probably the most concise of the three, and for somebody comfortable with lambda expressions, is quite readable.

The second is a local function. It isn't nearly as concise, but has the advantage of giving a name to the functionality.

The third is a local function with an expression body. This is something of a compromise of the two.

Each of the above can be the best option in different scenarios. All have their place. Pick the one that produces the most readable code for any given situation.

> **Try It Out!**
> 
> Lambda Expressions Quiz. Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.
> 
> 1. True/False. Lambda expressions are a special type of method.
> 2. True/False. A lambda expression can be given a name.
> 3. What operator is used in lambda expressions?
> 4. Convert the following to a lambda expression: `bool IsNegative(int x) { return x < 0; }`
> 5. True/False. Lambda expressions can only have one parameter.
> 6. True/False. Lambda expressions have access to the local variables in the method they appear in.

## Query Expressions

### In a Nutshell

- Query expressions are a special type of statement in C# that allows you to extract certain pieces from a collection of data and return it in a specific format or organization.
- Query expressions are made of multiple clauses:
  - A from clause indicates the collection that is being queried.
  - A select clause indicates the specific data that is to be returned.
  - A where clause performs filtering in the query.
  - A let clause allows you to give a name to a part of a query for later reference.
  - A join clause allows you to combine multiple collections together.
  - An orderby clause allows you to choose the order of the results.
  - A group clause allows you to group or partition a set of data into related chunks.
  - An into clause continues the query when it otherwise would have terminated.
- All queries can be done using query syntax or with normal method calls instead.

A common programming task that you'll have is one where you must take a collection of data, extract certain parts, and return it in a certain shape or organized in a specific way. This data extraction and transformation is often called a query.

Here are some sample queries:

- In a real estate system, you might need to find houses that cost less than $300,000 but that also have at least two bathrooms and at least three bedrooms.
- In a project management tool, you might need to search through all tasks in a certain project to find ones assigned to people who are on a specific team.
- In a video game, you might need to find all objects in the game world within a certain distance of an explosion that can take damage.

## LINQ Queries and Declarative Programming

The syntax of C#'s query expressions is inspired by SQL, which is a database query language. C#'s query syntax is called a Language Integrated Query, or LINQ for short. It's actually quite different from a lot of the rest of C#'s syntax. Nine keywords are used for LINQ queries that aren't used elsewhere.
