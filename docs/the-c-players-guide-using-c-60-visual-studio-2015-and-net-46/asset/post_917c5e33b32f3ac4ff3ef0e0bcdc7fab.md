
As we mentioned earlier in this chapter, when you put a using directive at the top of your file, you allow your code to use just the class name to access all of the types contained within a namespace.

When working with static classes, which we talked about in Chapter 18, you can also use a special type of using directive called a using static directive. A static class is one that is marked with static. This forces all of its members to be static. Static classes are primarily used for utility classes, or ones where you want to group together a bunch of related methods under a shared name. Two very common examples of this are the Console and Math classes that we've spent a lot of time talking about.

For these static classes, you can add a using directive with the static keyword for these classes, and you'll have access to its methods without even needing to name the class it belongs to:

```
using static System.Math;
using static System.Console;

namespace StaticUsingDirectives
{
    public static class Program
    {
        public static void Main(string[] args)
        {
            double x = PI;
            WriteLine(Sin(x));
            ReadKey();
        }
    }
}
```

The above code illustrates how once the using directives for a static class have been added, you can simply reference its members directly. Instead of Math.PI and Math.Sin, we can simply use PI and Sin. Instead of Console.WriteLine and Console.ReadKey, we can simply use WriteLine and ReadKey.

Like most language features, this can be a bit of a double-edged sword. It's nice to have your code that much more concise. But at the same time, you strip out meaningful information about which type each static method, property, or variable came from. It's possible to get carried away with this. Use it when the extra simplicity makes things clearer, and avoid it when it makes it more ambiguous.

## Try It Out!

Namespaces Quiz. Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.

- 1. True/False. using directives make previously inaccessible code accessible.
- 2. True/False. using directives make it so you do not need to use fully qualified names.
- 3. True/False. Two types are allowed to have the same name.
- 4. True/False. A name collision is when two types have the same name.
- 5. Name two ways to resolve a name collision.
- 6. What using directive would need to be added so that you can use System.Math's Abs (absolute value) method as Abs(x) instead of Math.Abs(x)?

Answers: (1) False. (2) True. (3) True. (4) True. (5) Use fully qualified names or aliases. (6) using static System.Math;

## Methods Revisited

### In a Nutshell

- Parameters can be made optional by providing a default value for the parameter: `public void DoSomething(int x = 6) { ... }`
- When calling a method, you can name your parameters: `DoSomethingElse(x: 4, z: 2, y:1);` When doing this, you can put the parameters in any order.
- By using the `params` keyword, methods can have a variable number of parameters.
- The `ref` and `out` keyword can be used on a method parameter to pass the actual variable, rather than just the contents of the variable, allowing the called method to modify the contents of variables in the calling method.

We first looked at methods in Chapter 15. We'll now take a second look at methods and discuss a few more advanced features, because we're ready for it now.

## Optional Parameters

Let's say you are making a method that simulates a die roll by picking a random number between 1 and the number of sides on the die. Something like this:

```
private Random random = new Random();

public int RollDie(int sides)
{
    return random.Next(sides) + 1;
}
```

It's entirely possible that 99% of the time, you're going to be passing in 6 for the `sides` parameter. It will be kind of annoying to always need to say `RollDie(6)`. C# provides a way to specify a default value for a parameter, making it optional as long as you're OK with the default. Doing this is pretty easy:

182 ■ Chapter 27 Methods Revisited

```
public int RollDie(int sides = 6)
{
    return random.Next(sides) + 1;
}
```

With this code, you can now call **RollDie()** and the value of 6 will be used, or you can still fall back to putting a value in if you would like:

```
RollDie(); // Uses the default value of 6.
RollDie(20); // Uses 20 instead of the default.
```

While you're allowed to have as many optional parameters as you want, and you can mix and match them with non-optional parameters, all optional parameters must come at the end, after all of the “normal” parameters.

## Named Parameters

Occasionally, you'll go to use a method, but you don't remember what order the parameters are in. This is especially true when the method requires several parameters of the same type. As an example, look at the method below, which takes an input value and clamps it to a particular range, returning the result:

```
public int Clamp(int value, int min, int max)
{
    if(value < min) { return min; } // Bump the value up to the min if too low.
    if(value > max) { return max; } // Move the value down to the max if too high.
    return value; // Otherwise, we're good with the original value.
}
```

When you go to use this method, you might see something that looks like this:

```
Clamp(20, 50, 100);
```

When you see this, you always need to do a little digging to figure out what's going on. Is it going to clamp the value of 100 to the range 20 to 50? Or clamp the value of 20 to the range 50 to 100?

To avoid this ambiguity, C# allows you to supply names for parameters. This is done by putting the parameter name, followed by a colon, and each variable must be assigned to only once.

```
Clamp(min: 50, max: 100, value: 20);
```

With named parameters, it is very clear what value belongs to which parameter. Furthermore, as long as the compiler can figure out where everything goes, this allows you to put the parameters in any order, making it so that you don't need to worry about the official ordering, as long as they all have a value.

When you call a method, you can use regular unnamed parameters, or named parameters, but all regular parameters must come first, and each variable must be assigned to only once.

You can also combine optional parameters with named parameters.

One side effect of this feature is that parameter names are now a part of your program's public interface. Changing a parameter's name, can break code that calls the method using named parameters.

## Variable Number of Parameters

Let's say you want to average some numbers together. It is easy to write a method to average two numbers:

```
public static double Average(int a, int b)
{
    return (a + b) / 2.0;
}
```

What if you want to average three numbers? You could write a similar method for that:

```
public static double Average(int a, int b, int c)
{
    return (a + b + c) / 3.0;
}
```

What if you wanted 5? Or 10? You can imagine that you could keep adding more and more methods, but eventually it gets out of hand.

C# provides a way to supply a variable number of parameters to a method, by using the params keyword with an array variable:

```
public static double Average(params int[] numbers)
{
    double total = 0;

    foreach (int number in numbers)
        total += number;

    return total / numbers.Length;
}
```

To the outside world, the params keyword makes it look like you can supply any number of parameters:

```
Average(2, 3);
Average(2, 5, 8);
Average(41, 49, 29, 2, -7, 18);
```

However, behind the scenes, the C# compiler will turn these into arrays to use in the method call.

It is also worth pointing out that you can directly pass in an array to this type of method:

```
int[] numbers = new int[]{ 5, 4, 3, 2, 1 };
Average(numbers);
```

You can combine a params argument with other parameters, but the params argument must be the last one, and there can be only one of them.

## The 'out' and 'ref' Keywords

Back in Chapter 16, we talked about value and reference semantics. We looked at how whenever you pass something into a method as a parameter, the contents of the variable are copied. With value types, this meant we got a complete copy of the original data. For reference types, we got a copy of the reference, which was still pointing to the same object in the heap.
