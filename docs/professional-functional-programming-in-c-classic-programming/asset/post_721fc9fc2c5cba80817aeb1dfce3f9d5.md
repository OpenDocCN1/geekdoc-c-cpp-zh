
The Each function is an extension method in FCSlib, which takes a delegate to call for each of the values in a sequence. Its usage signature is very similar to the Parallel.ForEach function in Microsoft’s Parallel Extensions for .NET 4.0, which might be one reason to prefer this over the language standard for loop syntax. In any case the analogy should be clear — sequences and ranges in conjunction with higher order functions perform many of the same jobs that are covered by explicit looping constructs in imperative languages.

## RESTRICTIONS

There are two types of practical restrictions on the use of sequences and ranges in C#. The first type is simply a syntactic one, since complex creation logic results in function calls that aren’t easy to read or understand anymore.

The second type also has to do with the more complex of cases, but it is performance oriented. The Fibonacci examples give an indication of this because they require a data type with two elements to be used. Construction of a sequence using the functional approach requires the previous value to be passed in as the basis of the calculation for the next value. This always involves a certain overhead, which can quickly become prohibitive when the sequence is very long, or when calculations require several values to do their work. Of course there’s the general saying about how premature optimization is usually not a good idea, but because the syntactic issues typically go hand in hand with the ones in the performance area, this forms a natural boundary for the application of functional iterators in C#.

With this in mind, the Fibonacci sequence could be written as an explicit iterator like this:

```
static IEnumerable<int> FibonacciExplicit(int max) {
    int first = 0;
    int second = 1;
    do
    {
        yield return first;
        int temp = first;
        first = second;
        second += temp;
    } while (max >>= first);
}
```

As a better alternative, you could use a different approach by creating an endless sequence implementation, and then limit it externally with the TakeWhile helper function:

```
static IEnumerable<int> FibonacciExplicit() {
    int first = 0;
    int second = 1;
    while (true) {
        yield return first;
        int temp = first;
        first = second;
        second += temp;
    }
}
...
foreach (var item in Functional.TakeWhile(x => x <= 5000, FibonacciExplicit())) {
...
}
```

This would be considered better because it is based on smaller and “cleaner” building blocks — the responsibility of the Fibonacci function is just to return the sequence numbers, while it is left to the separate helper TakeWhile to limit the sequence as needed.

It’s hard to argue that the readability is greatly improved by using a hand-coded sequence (a perfectly readable implementation requires recursion), but it is obvious that there are no temporary data structures being used in this example. There are cases where this is an important distinction; one example of this can be found in Chapter 18.

## SUMMARY

Handling of sequences in .NET is easy due to the native support for the lazy interfaces IEnumerable and IEnumerator<T>. The compiler offers special support for sequence generation since C# version 2.0, but the use of functional approaches still improves the syntax considerably. Unfortunately there’s no compiler support for “real” list comprehensions, so the syntax often remains a bit clumsy and there are limits for the applicability of sequence generation approaches.

## 14

## Constructing Functions from Functions

### WHAT'S IN THIS CHAPTER?

- Function composition
- Partially applying algorithms
- Combining function construction techniques

Function construction is an important topic in functional programming. Functions are the only existing building blocks that make up application code in pure functional languages. They are reusable elements, comparable to classes in an object oriented language. Of course, to reuse an element, whether it's a function or a class, it is necessary to be able to put pieces together to form a new creation. For this purpose, object oriented languages typically use inheritance, in all its various shapes.

In functional languages, there are two main techniques that can be used to create new functions from existing ones: partial application, which was discussed in Chapter 8, and composition, which is the topic for the next section. These techniques can also be combined, which allows programmers to maximize the reuse potential of existing functions.

### COMPOSING FUNCTIONS

The idea of composition is based on a very simple thought. Using an example of simple calculations, consider these lines of code:

```
int a = 10;
int b = a * 3;
int c = b + 27;
```

The first line assigns a value to a. The second line calculates b from a, by applying a calculation. Finally, the third line calculates c from b, again by applying a calculation. Instead of performing these calculations directly, you could create functions like this:

```
int CalcB(int a) {
    return a * 3;
}

int CalcC(int b) {
    return b + 27;
}

int a = 10;
int b = CalcB(a);
int c = CalcC(b);
```

In any real-world application, it is quite likely that you would have helper functions similar (in structure, not in the calculations themselves!) to CalcB and CalcC. Now imagine you have a particular algorithm somewhere in your application that starts with a values and needs to calculate c values from them — in other words, you're not interested in b at all. There are several things you could do now. For instance, you could create a new function CalcCFromA:

```
int CalcCFromA(int a) {
    return a * 3 + 27;
}
```

That is not a very good idea because you might need the original functions elsewhere, and of course it's generally a good guideline to separate functionality as much as possible, which leads to several small functions that each do just one thing. Instead, you could implement the function like this:

```
int CalcCFromA(int a) {
    return CalcC(CalcB(a));
}
```

This is much better, and you will see in a moment that this is very close to what composition does, too. Composition goes one step further, though, by allowing you to create the new function in the context where you really need it instead of at the class level, as the previous example steps assume. To reuse the function locally, within a particular algorithm that needs it, you could create an anonymous function instead:

```
Func<int, int> calcFromA = a => CalcC(CalcB(a));
```

FCSlib contains a helper function called compose that automates this step. Here it is:

```
public static Func<TSource, TEndResult>
Compose<TSource, TIntermediateResult, TEndResult>(
    this Func<TSource, TIntermediateResult> func1,
    Func<TIntermediateResult, TEndResult> func2) {
    return sourceParam => func2(func1(sourceParam));
}
```

In the function body, you can easily identify the line that looks exactly like the lambda expression
calcCFromA. Compose takes two functions that fit the descriptions of calcB and calcC in this
example and chains them together, returning a new function that performs the two steps in one.

Using Compose, CalcB and CalcC can be combined like this:

```
var calcCFromA = Functional.Compose<int, int, int>(CalcB, CalcC);
```

Once more, type inference in C# is unfortunately not good enough here, so you need to pass in the
type parameters explicitly for this example:

```
Func<int, int> calcB = a => a * 3;
Func<int, int> calcC = b => b + 27;
var calcCFromA = Functional.Compose(calcB, calcC);
// Alternatively:
var calcCFromA_ = calcB.Compose(calcC);
```

If the two functions are themselves lambda expressions, this is not necessary.

The most important thing when working with functional composition is to keep the types aligned
correctly. In this example, that’s quite simple because all the parameter and return types in question are
int. In the implementation in FCSlib, you can imagine a pipeline being constructed. The first function
passed into Compose (calcB) has a certain parameter type (int), which will also be the parameter
type of the resulting combined function. The result type of calcB is int, which has to match with the
parameter type of the second function passed into Compose (calcC) — again, this is int. Finally, the
result function will also have a result type of int because that’s the result type of calcC.

Functional languages often have an operator specifically for composition, which is unfortunately
impossible in C#. When reading source code in other languages, always remember that they don’t all
use the same semantics. In F#, there are two composition operators. One of them works similarly to the
C# implementation described here:

```
let calcCFromA = calcB >> calcC
```

In Haskell, on the other hand, the notion of the pipeline that works from left to right is not used, so
the example is the other way around:

```
calcCFromA = calcC . calcB
```

Both languages make it extremely easy to perform this step, but the order of combining the
functions isn’t necessarily the same as in the FCSlib C# implementation.

FCSlib has a number of overloads for the Compose function, which differ in two ways. First, the
first function in the chain can have an arbitrary number of parameters. All other functions in the
chain can only have one parameter, of course, since they need to take the value as input that has
been returned by the previous function in the chain. Second, the last function in the chain can be an
Action instead of a Func. In this case, the resulting function will be an Action as well, without an
overall return value.
