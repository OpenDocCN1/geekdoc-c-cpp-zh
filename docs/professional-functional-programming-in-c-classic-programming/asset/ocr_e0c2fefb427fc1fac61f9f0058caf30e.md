```
second += temp;
}
...
foreach (var item in Functional.TakeWhile(x => x <= 5000, FibonacciExplicit())) {
...
}
```

This would be considered better because it is based on smaller and “cleaner” building blocks — the responsibility of the Fibonacci function is just to return the sequence numbers, while it is left to the separate helper TakeWhile to limit the sequence as needed.

It’s hard to argue that the readability is greatly improved by using a hand-coded sequence (a perfectly readable implementation requires recursion), but it is obvious that there are no temporary data structures being used in this example. There are cases where this is an important distinction; one example of this can be found in Chapter 18.

# SUMMARY

Handling of sequences in .NET is easy due to the native support for the lazy interfaces IEnumerable and IEnumerator<T>. The compiler offers special support for sequence generation since C# version 2.0, but the use of functional approaches still improves the syntax considerably. Unfortunately there’s no compiler support for “real” list comprehensions, so the syntax often remains a bit clumsy and there are limits for the applicability of sequence generation approaches.