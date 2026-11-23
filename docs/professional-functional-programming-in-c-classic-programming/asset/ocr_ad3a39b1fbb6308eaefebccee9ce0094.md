The second type of function used in iterator chains is one that employs the actual content.
Performing calculations is an obvious idea because all of the examples in this chapter have used
integers. Here's a function that performs a calculation with an integer value:

```
public static int Square(int x) {
    return x * x;
}
```

With an iterator, you can easily apply the Square function to a sequence of values:

```
public static IEnumerable<int> Square(IEnumerable<int> values) {
    foreach (int val in values)
        yield return Square(val);
}
```

Using delegate types, you could make the pattern of applying a function to a sequence of ints a bit
more general purpose:

```
public static IEnumerable<int> Apply(IEnumerable<int> values,
    Func<int, int> calculation) {
    foreach (int val in values)
        yield return calculation(val);
}
```

You can introduce your own generic parameter so the Apply function works with types other than
int. For good measure, Apply<T> is also implemented as an extension method.

```
public static IEnumerable<T> Apply<T>(this IEnumerable<T> values,
    Func<T, T> calculation) {
    foreach (T val in values)
        yield return calculation(val);
}
```

The pieces all fit together. And of course a chain of such iterator functions can be as long as
you like:

```
var results = Take(10,
    EndlessListFunction() ).
    Apply(Square).
    Apply(x => x / 2);
foreach (var item in results)
    Console.WriteLine(item);
```

No overhead of any significance is introduced when the elements are chained together in this way.
The “endless” list still generates only the first 10 values in this last example — nothing more. That’s
what laziness is all about.