
public event EventHandler<ExplosionEventArgs>? ShipExploded;

Then raise the event with the current object and an appropriate EventArgs object:

```
ShipExploded?.Invoke(this, new ExplosionEventArgs(Location));
```

The observer waiting for the event would subscribe with a method matching this delegate and can use both of these arguments to make decisions:

```
private void OnShipExploded(object sender, ExplosionEventArgs args)
{
    if (sender is Ship) PlaySound("Explosion", CalculateVolume(args.Location));
    else if (sender is Asteroid) PlaySound("Pop", CalculateVolume(args.Location));
}
```

Some C# programmers prefer Action. Others prefer EventHandler. Others tend to write new delegate types and use those. Others mix and match. Any can do the job, so choose the flavor that works best for your situation.

## CUSTOM EVENT ACCESSORS

I said earlier that events are like auto-properties around an automatic delegate backing field. With properties, when you need more control than an auto-property provides, you can use a normal property and define your own getter and setter. The same can be done with events, though it is somewhat rare. You can define what subscribing and unsubscribing mean for any given event. The simplest version looks like this:

```
private Action? _shipExploded; // The backing field delegate.

public event Action ShipExploded
{
    add { _shipExploded += value; }
    remove { _shipExploded -= value; }
}
```

The add part defines what happens when something subscribes. The remove part defines what happens when something unsubscribes.

The above code does nothing that the automatic event doesn't do but opens the pathway to doing other things. For example, you could record when somebody subscribes or unsubscribes to an event. Or you could take the handler and attach it to several delegates.

With a custom event, you cannot raise the event directly. You must invoke the delegate behind the event, so that burden lands on you.

| Knowledge Check | Events | 25 XP |
|---|---|---|

Check your knowledge with the following questions:

- 1. True/False. Events allow one object to notify another when something occurs.
- 2. True/False. Any method can be attached to a specific event.
- 3. True/False. Once attached to an event, a method cannot be detached from an event.

Answers (1) True. (2) False. (3) False

## Challenge Charberry Trees 100 XP

The Island of Eventia survives by harvesting and eating the fruit of the native charberry trees. Harvesting charberry fruit requires three people and an afternoon, but two is enough to feed a family for a week. Charberry trees fruit randomly, requiring somebody to frequently check on the plants to notice one has fruited. Eventia will give you the Medallion of Events if you can help them with two things: (1) automatically notify people as soon as a tree ripens and (2) automatically harvest the fruit. Their tree looks like this:

```
CharberryTree tree = new CharberryTree();

while (true)
{
    tree.MaybeGrow();
}

public class CharberryTree
{
    private Random _random = new Random();
    public bool Ripe { get; set; }

    public void MaybeGrow()
    {
        // Only a tiny chance of ripening each time, but we try a lot!
        if (_random.NextDouble() < 0.00000001 && !Ripe)
            Ripe = true;
    }
}
```

### Objectives:

- Make a new project that includes the above code.
- Add a **Ripened** event to the **CharberryTree** class that is raised when the tree ripens.
- Make a **Notifier** class that knows about the tree **[Hint: perhaps pass it in as a constructor parameter]** and subscribes to its **Ripened** event. Attach a handler that displays something like "A charberry fruit has ripened!" to the console window.
- Make a **Harvester** class that knows about the tree **[Hint: like the notifier, this could be passed as a constructor parameter]** and subscribes to its **Ripened** event. Attach a handler that sets the tree's **Ripe** property back to false.
- Update your main method to create a tree, notifier, and harvester, and get them to work together to grow, notify, and harvest forever.

## LEVEL 38

### LAMBDA EXPRESSIONS

### Speedrun

- Lambda expressions let you define short, unnamed methods using simplified inline syntax: `x => x < 5` is equivalent to `bool LessThanFive(int x) => x < 5;`
- Multiple and zero parameters are also allowed, but require parentheses: `(x, y) => x*x + y*y` and `() => Console.WriteLine("Hello, World!");`
- Types can usually be inferred, but you can explicitly state types: `(int x) => x < 5`
- Lambdas have a statement if you need more than just an expression: `x => { bool lessThan5 = x < 5; return lessThan5; }`
- Lambda expressions can use variables that are in scope at the place where they are defined.

### LAMBDA EXPRESSION BASICS

C# provides a way to define small unnamed methods using a short syntax called a _lambda expression_. To illustrate where this could be useful, consider this method to count the number of items in an array that meet some condition. The condition is configurable, determined by a delegate:

```
public static int Count(int[] input, Func<int, bool> countFunction)
{
    int count = 0;
    foreach (int number in input)
        if (countFunction(number))
            count++;
    return count;
}
```

(In Level 42, we will see that all `IEnumerable<T>`'s have a `Count` method like this, so you do not usually have to write your own.)

We saw similar methods when we first learned about delegates in Level 36. We know we can call a method like this by passing in a named method:

```
int count = Count(numbers, IsEven);
```

But let's look at that IsEven method:

```
private static bool IsEven(int number) => number % 2 == 0;
```

That method is not long, but it has a lot of pomp and formality for a method that may only be used once. We can alternatively define a lambda expression right in the spot where it is used:

```
int count = Count(numbers, n => n % 2 == 0);
```

This lambda expression replaces the definition of IsEven entirely. You can see some similarities to methods with an expression body. They both use the => operator. This operator is sometimes called the arrow operator or the fat arrow operator but is also frequently called the lambda operator. (In fact, lambda expressions came before expression-bodied methods!)

Yet, many of the other elements of this definition are gone. No private. No static. No stated return type. No name. No parentheses around the parameters. No type list for the parameter. Plus, we used the variable name n instead of number.

A lambda expression defines a single-use method inline, right where it is needed. To prevent the code from getting ugly, everything in a lambda uses a minimalistic form:

- The accessibility level goes away because you cannot reuse a lambda expression elsewhere.
- The compiler infers the return type and parameter types from the surrounding context. Since the countFunction parameter is a Func<int, bool>, it is easy for the compiler to infer that n must be an int, and the expression must return a bool.
- The name is gone because it is a single-use method and does not need to be used again.
- The parentheses are gone just to make the code simpler.

Using the name n instead of number also makes the code shorter. Generally, more descriptive names are better, but C# programmers tend to use concise names in a lambda expression. When a variable is only used in the following few characters, the downsides of a short name are not nearly as significant as they are in a 30-line method.

We can do some pretty cool things with little code using a combination of lambda expressions and delegates. This counts the number of positive integers:

```
int positives = Count(numbers, n => n > 0);
```

This counts positive three-digit integers:

```
int threeDigitCount = Count(numbers, n => n >= 100 && n < 1000);
```

Lambda expressions are different enough from normal methods that it may require some time to adjust. But with a bit of practice, you will find them a simple but powerful tool.

### The Origin of the Name Lambda

You may be wondering why this is called a lambda expression. The name comes from lambda calculus. Lambda calculus is a type of function-oriented math—almost a mathematical programming language. The nature of lambda expressions and delegates is heavily inspired by lambda calculus. In lambda calculus, the name lambda comes from its usage of the Greek letter lambda (λ).
