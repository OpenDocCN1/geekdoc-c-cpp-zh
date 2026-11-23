the techniques used to “get it right” typically rely on a very specific execution order. Lazy evaluation offers an alternative approach, which comes with its own practical considerations and the need for a different style, but also the promise of optimal efficiency gains and vastly simplified algorithms in many situations. In languages that default to non-strict, lazy evaluation, programmers need ways to trigger strict evaluation occasionally. The important thing is having a choice.

Second, in traditional functional languages execution order typically doesn’t play a big role at all. Functions have dependencies, which result in requirements for the order of evaluation. But should it be the programmer’s task to figure this out? It shouldn’t, and as this book continuously describes, the science of pure functions makes it possible to describe algorithms as a network of functions, with “connections” defined by the dependencies. In this world, being lazy is an important part of being efficient, to avoid the side effect of executing expensive computations in places where the need isn’t really clear yet.

Finally, of course, being lazy is always a virtue for a programmer — it makes you write better code if you continuously question whether there isn’t a more efficient way you could go, or whether you could get by somehow with writing even fewer lines of code.

# PASSING FUNCTIONS

A very simple approach to lazy evaluation is preferring higher order functions where possible. . Consider this piece of imperative code:

```
private static int BigCalculation() {
    Console.WriteLine("BigCalculation called");
    return 42;
}

private static void DoSomething(int a, int b) {
    Console.WriteLine("DoSomething called");
    if (a != 0)
        Console.WriteLine(b);
}
```

The function BigCalculation is meant to model a function that takes a very long time to return its result. It may actually be a calculation, or it may be a process that takes long to complete for other reasons.

The function DoSomething is entirely unconnected, it takes two parameters, a and b, and does something with b depending on a. In fact, it is not really relevant that the action depends on a; in reality it could depend on a whole number of circumstances outside the scope of the function. Imperative programming is all about the management of state, so there are typically many external details that influence the precise code path through any given function. In this example, the line of code that “does something with” is simply outputs the value on the console, which is again a placeholder for any other kind of action that requires the value of b.