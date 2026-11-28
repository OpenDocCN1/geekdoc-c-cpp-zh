# Lambdas vs. Local Functions

In all cases where you might use a lambda, you could also use a local function, which was introduced in Chapter 28. The scenarios in which you might use a lambda are also good fits for local functions, and the two can even be combined together, using an expression-bodied local function. To illustrate, consider the following three methods which are all equivalent in terms of functionality:

```
public static IEnumerable<int> FindEvenNumbers1(List<int> numbers)
{
    return numbers.Where(x => x % 2 == 0); // Plain lambda expression.
}

public static IEnumerable<int> FindEvenNumbers2(List<int> numbers)
{
    bool IsEven(int number) => // Local function.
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