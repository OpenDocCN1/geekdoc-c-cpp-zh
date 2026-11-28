```
public class Program
{
    public static void Main(string[] args)
    {
        int Add(int a, int b)
        {
            return a + b;
        }

        Console.WriteLine(Add(1, 1));
        Console.WriteLine(Add(2, 2));
        Console.WriteLine(Add(3, 7));
    }
}
```

The syntax is mostly the same as you'd expect from a normal method. There are a few caveats worth mentioning. You can't specify an accessibility modifier (like `public` or `private`). Local functions are also more constrained than `private`. They are only accessible within the scope of a single method. You also can't make a local function `static`.

You can define local functions anywhere within another method. The code above defined it at the start of the method. You could alternatively define it at the end, or in the middle. No matter where you put it, you can call the method from anywhere else inside of the method just fine. So this code compiles as well:

```
void AnyMethod()
{
    int Subtract(int x, int y) { return x - y; }

    Console.WriteLine(Add(1, 2) + " + " + Subtract(6, 4)); // Outputs "3 2"
    int Add(int a, int b) { return a + b; }
}
```

This code has two local functions: a `Subtract` method at the top and an `Add` method at the bottom, with code that calls both in the middle.

But while you can place them anywhere within a method and call them from anywhere else in the method, you will be doing yourself a big favor if you pick some convention (like always putting local functions first) rather than just scattering them randomly throughout the parent method.

Local functions can be used to separate out logical chunks of a larger method without making those chunks accessible to any other part of the class. (If you want the rest of the class to be able to reuse it, make it a private method in the class instead.) A local function can be invoked repeatedly from inside the containing method, so it allows for code reuse without making it accessible beyond the method.

# Optional Parameters

Let's say you are making a method that simulates a die roll by picking a random number between 1 and the number of sides on the die. Suppose that your class contained something like this:

```
private Random random = new Random();

public int RollDie(int sides)
{
    return random.Next(sides) + 1;
}
```

It's entirely possible that 99% of the time, you're going to be passing in 6 for the `sides` parameter. It will be kind of annoying to always need to say `RollDie(6)`. C# provides a way to specify a default value for a parameter, making it optional as long as you're OK with the default. Doing this is pretty easy: