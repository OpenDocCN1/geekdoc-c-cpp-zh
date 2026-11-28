
Consider a scenario from the game development world. While there are many ways you can structure your game, let's say you have a game where the state of the game is represented as a collection of many starships. Suppose you declare a **Ship** struct that looks like this (being a **struct** instead of a **class** is important here):

```csharp
public struct Ship
{
    public double X { get; set; }
    public double Y { get; set; }
    public int PlayerIndex { get; set; }
}
```

And then suppose you've defined your game's current state along these lines:

```csharp
public class GameState
{
    private Ship[] ships;
    public Ship GetShip(int index) // BROKEN!
    {
        return ships[index];
    }
}
```

(Please note that I'm not saying this is the best way to organize your game's code. I'm not even suggesting it's a _good_ way. But it does serve to illustrate the point.)

What problem do you get when you attempt to use a value returned from that **GetShip** method to adjust a ship's position?

The issue goes back to the difference between value types and reference types. Note that **Ship** is a struct, which means it has value semantics. When we call **GetShip**, a **Ship** instance is returned, but it's a copy (because of the value semantics) of the intended one.

If somebody tries to modify the ship using code like this, it will fail:

```csharp
Ship ship = gameState.GetShip(2);
ship.X += 0.1;
```

Instead of modifying the one in the game state's **ships** array, we are modifying a copy.

An easy way around this is to use a **ref** return value, which passes the result back by reference, instead of by value, in a manner similar to what we saw with a **ref** parameter or an **out** parameter:

```csharp
public class GameState
{
    private Ship[] ships;
    public ref Ship GetShip(int index)
    {
        return ref ships[index];
    }
}
```

This can then be called like so:

```csharp
ref Ship ship = ref gameState.GetShip(2);
ship.X += 0.1;
```

Like before, you will need the **ref** keyword on both sides of the method (where we return the value, as well as where we store the value when it comes back). This helps establish a clear understanding that you are messing with somebody else's data—that you have a reference to something that will modify somebody else's data. If that is the intent, you're fine. If it's not the intent, the ref keyword should make that obvious very quickly.

You'll also note that the local variable that stores the returned value must also be marked with ref as well. So ref return types and ref local variables go hand-in-hand. You'll see them together frequently.

There are other options here. We could have made Ship a class instead of a struct. This would have immediately given us reference semantics in all cases. That would have probably made this particular sample simpler.

We also could have simply asked the GameState class to do the ship position change through a method instead. Something like `void GameState.MoveShip(int shipIndex, double xAmount, double yAmount)`.

Like usual, choose the one that produces the most understandable and maintainable code.

## Try It Out!

Methods Revisited Quiz. Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.

For questions 1-3, consider the following code: void DoSomething(int x, int y = 3, int z = 4) { ... }

- 1. Which parameters are optional?
- 2. What values do x, y, and z have if called with `DoSomething(1, 2);`
- 3. What values do x, y, and z have if called with the following: `DoSomething(x: 2, z: 9);`
- 4. True/False. Optional parameters must be after all the required parameters.
- 5. True/False. A parameter that has the `params` keyword must be the last parameter.
- 6. Given the method `void DoSomething(int x, params int[] numbers) { ... }` which of the following are allowed?
    - a. `DoSomething();`
    - b. `DoSomething(1);`
    - c. `DoSomething(1, 2, 3, 4, 5);`
    - d. `DoSomething(1, new int[] { 2, 3, 4, 5 });`
- 7. True/False. Parameters that are marked with `out` result in handing off the actual variable passed in, instead of just copying the contents of the variable.
- 8. True/False. Parameters that are marked with `ref` result in handing off the actual variable passed in, instead of just copying the contents of the variable.
- 9. True/False. Parameters that are marked with `out` must be initialized inside the method.
- 10. True/False. Parameters that are marked with `ref` must be initialized inside the method.

Answers: (1) y and z. (2) x=1, y=2, z=4. (3) x=2, y=3, z=9. (4) True. (5) True. (6) b, c, d. (7) True. (8) True. (9) True. (10) False.

## Returning Multiple Values

Generally speaking, methods should only return one value. Returning multiple values is a sign that the method might be doing too much and should be broken down into multiple different methods. But there are certain scenarios where multiple return values are legitimately needed.

One example of this is wanting to be able to compute both the quotient and remainder of an integer division operation. Perhaps you remember doing this in school, where 26 / 5 is 5 remainder 1. In this case, we can compute both the quotient (plain old 26 / 5, which results in 5 because of integer division) and the remainder using the % operator (26 % 5 is 1). We could make a method to compute both the quotient and the remainder as a pair.

We're going to use the problem above—the simultaneously computing the division and remainder together—as a sample for the rest of this section. But having said that, the Math class actually has a static method (`Math.DivRem`) that does this very thing. In other words, you don't need to write your own. You can reuse the existing method.

## Output Parameters

One way to return multiple values is with output parameters, as discussed in the previous section. The syntax with ref and out is kind of ugly, but it does give you an easy way to pass values back out using a parameter to do so.

```csharp
public static int DivRem(int dividend, int divisor, out int remainder)
{
    remainder = dividend % divisor;
    return dividend / divisor;
}
```

This is used like this:

```csharp
int division = DivRem(26, 5, out int remainder);
Console.WriteLine(division + " remainder " + remainder);
```

## Custom Return Type

Traditionally, return values are meant for values computed by the method, while parameters are meant for values provided to the method. So using a parameter as output goes against the conceptual pattern.

As an alternative to using output parameters, you can take multiple values and package them up into a single type (a class or struct, though this is a good fit for a struct). Perhaps something like this:

```csharp
public struct DivRemResults
{
    public int Division { get; }
    public int Remainder { get; }

    public DivRemResults(int division, int remainder) { Division = division; Remainder = remainder; }
}
```

With a custom return type, our DivRem method might look like this:

```csharp
public static DivRemResults DivRem(int divisor, int dividend)
{
    return new DivRemResults(divisor / dividend, divisor % dividend);
}
```

Our calling code would then look more like this:

```csharp
DivRemResults results = DivRem(26, 5);
Console.WriteLine(results.Division + " remainder " + results.Remainder);
```

This version uses return values and parameters more traditionally, but it does require creating a unique type (like DivRemResults) any time you do this.

## Using Tuples

A variation on the last option is to use a class (or struct) that can use generics to store these one-off classes. The .NET Platform has one such class (technically a group of similarly named classes) that can do this for you: the Tuple classes.
