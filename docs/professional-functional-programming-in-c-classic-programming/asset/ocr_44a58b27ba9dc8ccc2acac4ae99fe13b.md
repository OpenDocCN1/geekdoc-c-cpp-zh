To complete the description of the Range functionality, there is also a static non-generic class Range, which provides a number of convenience functions to construct ranges for simple data types. There are also Create functions in this class that duplicate the functionality provided by the constructors in Range<T>. As a result, ranges can always be created by a call to Range.Create, with a variety of different parameters. The class Range defines standard getNext functions for all the standard numeric data types .NET as well as char and DateTime.

Here are some examples of ranges, some of them reproducing the same content as the previous sequence examples:

```
var oneToTen = Range.Create(1, 10);

var oddNumbersFrom1To19Range =
    Range.Create(1, 19, x => x + 2);

var squaresRange =
    Range.Create(2, 10000, x => x * x);

var fibonacciRange =
    Range.Create(Tuple.Create(0, 0), Tuple.Create(0, 5000),
        x => x.Item2 == 0 ? Tuple.Create(0, 1) :
        Tuple.Create(x.Item2, x.Item1 + x.Item2),
        (one, other) => one.Item2 - other.Item2);
```

The results are mixed. The simple sequence types benefit greatly from the simplified syntax, while the example for the Fibonacci sequence looks even more complicated than previously because an end value as well as the comparison function must be specified explicitly.

Based on the ranges just defined, here are two calls to the Contains function:

```
if (oneToTen.Contains(5))
    Console.WriteLine("oneToTen contains 5");
if (oddNumbersFrom1To19Range.Contains(10))
    Console.WriteLine("oddNumbersFrom1To19Range contains 10");
```

To prove the point that was made earlier, both these conditions evaluate to True, although in the second case the number 10 is not actually part of the sequence, which contains odd numbers only. This is not considered a bug, but rather a detail of the implementation.

It is hard to leave the impression of a real revelation when describing the functionality to create sequences of values easily. At the same time, for developers who look at fully functional languages for the first time, one of the most confusing details is often the absence of many control structures that are taken for granted in imperative languages, in particular various kinds of loops. The easy availability of sequence construction expressions is one half of the explanation for this! (The other half of that explanation is recursion, described in Chapter 11.) For instance, these two loops perform the same actions:

```
Range.Create(1, 3).Each(x => Console.WriteLine(x));

for (int i = 1; i < 3; i++)
    Console.WriteLine(i);
```