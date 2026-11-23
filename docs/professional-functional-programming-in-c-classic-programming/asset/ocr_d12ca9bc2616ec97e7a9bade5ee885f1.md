There is also a pair of helper functions in the Functional class that instantiate Lazy<T> for either a value or a function. The previous examples could also be written like this:

```
var lazy42 = Functional.Lazy(42);
var lazyCalc = Functional.Lazy<int>(BigCalculation);
```

Generally speaking, the advantage of the helper functions is that they can sometimes be called without explicit generic type parameters. Unfortunately, C# type inference doesn't always support this, as you can see in the BigCalculation line. Often it's just a matter of personal preference — some people find it easier to read a function call than an object instantiation when generics are being used.

A more interesting example of using Lazy<T> involves situations where it is used as the return type of a function that performs some calculation. Here are two variations of a lazy add function:

```
private static Lazy<int> LazyAdd(int x, int y) {
    return Functional.Lazy(() => x + y);
}
```

```
Func<int, Func<int, Lazy<int>>> lazyAdd =
    x => y => Functional.Lazy(() => x + y);
```

Both these cases have the same result: a function that takes two parameters and returns a Lazy<int> as its result. The Functional.Lazy helper function takes a function as a parameter, and the C# compiler makes the actual values of x and y available in a closure. So it is possible to call any of these functions for the result of an addition, but the actual calculation is delayed to the point where the Value is accessed from the Lazy<int> instance. Have a look at this more complete example:

```
private static Lazy<int> LazyAdd(int x, int y) {
    Console.WriteLine("Calling LazyAdd");
    return Functional.Lazy(() => {
        Console.WriteLine("Performing calculation");
        return x + y;
    });
}
```

...

```
Console.WriteLine("* Getting result*");
var result = LazyAdd(37, 5);
Console.WriteLine("* Accessing the result*");
Console.WriteLine(result.Value);
Console.WriteLine("* Accessing the result a second time*");
Console.WriteLine(result.Value);
```

Here, the LazyAdd method has been instrumented with a few debug statements, so you can follow the sequence of events. In the calling code, there's one step to retrieve the result from LazyAdd and a second one to evaluate the result. The output on the console is this:

+   Getting result
+   Calling LazyAdd
+   Accessing the result