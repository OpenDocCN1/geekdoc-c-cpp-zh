The accumulator accepted by FoldR has its parameter order changed according to the convention described before. FoldR simply swaps round the parameters with the help of a wrapper before calling FoldL, and it reverses the list so it's effectively processed from the end.

In many programming languages that are more focused on functional programming than C# is, there are other important differences between left and right folding. Most of these languages support tail recursion, which unfortunately isn't available in C#.

> There is support for tail recursion on the IL level in .NET. This is leveraged by the F# compiler, but not by the C# compiler. You can find more information about recursion in Chapter 11, if you need a refresher.

Look at the following two recursive implementations of FoldL and FoldR:

```
public static R FoldlRec<T, R> (Func<C, T, R> acc, R start,
    FCSColl.IList<T> list) (
    if (list == FCSColl.IList<T>.Empty)
    return start;
    return FoldlRec<R, R>(acc, acc(start, list.Head), list.Tail);
)

public static R FoldRRec<T, R> (Func<C, T, R> acc, R start,
    FCSColl.IList<T> list) (
    if (list == FCSColl.IList<T>.Empty)
    return start;
    return acc(list.Head, FoldRRec(acc, start, list.Tail));
)
```

This implementation is, of course, specific to the List class in FCSlib, but the main problem is the lack of tail recursion support — both these functions quickly run out of stack space when the lists get too large. Nevertheless, it is quite easy to see that the FoldlRec function would be tail recursive if C# supported it. Since it doesn't do anything after the recursive call to itself, a return into the function itself is clearly not necessary.

In languages that support tail recursion, this is a big advantage for the left folding function, because it can be implemented to benefit from tail recursion.

Finally, some languages that support lazy evaluation have a certain benefit in the case of right folding, because the laziness means that the call into the accumulator isn't actually performed before the result is "needed." As a consequence, the right folding function can be called on infinite lists — of course it can never return a result, but in contrast to the left folding function it doesn't hang in an infinite loop immediately.

As an additional illustration of the call order difference between left and right folding, here's some sample code based on the recursive implementations, which has been instrumented to output info about the order of calls: