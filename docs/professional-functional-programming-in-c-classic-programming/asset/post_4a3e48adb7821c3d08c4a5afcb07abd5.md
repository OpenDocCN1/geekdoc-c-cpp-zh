
```csharp
Bind(l => Functional.Filter(o => o.Date > new DateTime(2010, 7, 1), l).ToLogger(
    "Got list with {0} items, filtering...", l.Count())).
    Bind(l => l.Average(o => o.Value).ToLogger(
    "Calculating average for list with remaining {0} items...", l.Count()));

Console.WriteLine("Result: " + average.Value);
Console.WriteLine(" ------- Log Output:");
Console.Write(average.LogOutput());
}
```

Starting with a list of Order objects, the sequence of steps calls Bind twice to execute first a filtering operation using Functional.Filter and second, the LINQ Average function to calculate the average order value after the date of July 1, 2010. Each of the steps calls ToLogger() with some information, which gets stored away for later evaluation with the help of the Logger Monad. The accumulated output is retrieved later from the LogOutput function — clearly separated in the demo code from the process of retrieving the actual result of the calculation. Here's the output from the demo code:

```
Result: 50.5333333333333333333333333333
------- Log Output:
Starting with a list of 6 orders
Got list with 6 items, filtering...
Calculating average for list with remaining 3 items...
```

## SYNTACTIC SUGAR

It would certainly be possible to make the Logger API a bit nicer. For a start, you could try to think of a better name for the bind operation. When designing monads, it's always advantageous to name the functions so they make sense within the context of what the monad does. Bind is just a generic name that is rarely meaningful.

On the other hand, it is unfortunately not possible to change the semantics of the API in C# — you will always have to chain calls like in the sample, pass in lambdas, and so on — things that not every programmer may find easy to read or write.

When it comes to applying monads to everyday situations, this is where languages like Haskell and even F# have big advantages, because they have special syntax. In Haskell, a chain is built using the >>= operator mentioned before, which results in a sequence that is a little easier to understand. What's more, there is also special de-sugaring support for a simple block construct: write a sequence of commands within a block encapsulated with do{ ... }, and the compiler inserts the >>= calls automatically to create the chain. F# offers the same with its workflow syntax. Both languages also have a lot of variants of the described mechanisms for added flexibility and ease of use.

In C#, such de-sugaring syntax exists only in one place, which is LINQ. The compiler understands the LINQ expression syntax and translates it into calls to extension methods (more about the details of this in Chapter 21). The C# language specification describes the query expression pattern, which summarizes all the methods that are used by the de-sugaring process performed by the compiler on behalf of LINQ. This is as close as C# gets to typeclasses, and the de-sugaring is not extensible.

## BINDING WITH SELECTMANY?

Check out the various functions made available to LINQ by the System.Linq.Enumerable class and you might notice a particular overload of the SelectMany method:

```csharp
public static IEnumerable<TResult> SelectMany<TSource, TResult>(
    this IEnumerable<TSource> source, Func<TSource, IEnumerable<TResult>> selector);
```

SelectMany is one of the methods specified in the query expression pattern, but this is not that particular overload. In fact, this overload is not documented as being used by the de-sugaring at all. You are free to call it yourself, but the compiler won't do it for you. The overload is interesting because it has the exact same signature as the monad Bind, assuming that your monad is called IEnumerable.

The following lines of code implement an operation that takes two Maybe<int> values and tries to add them — of course this will only work if both values are not empty:

```csharp
var result1 = 5.ToMaybe().
    Bind<int>(v => Maybe<int>.Empty.Bind<int>(v2 => (v + v2).ToMaybe()));
```

A SelectMany implementation with the Bind signature can be added easily to the MaybeHelpers class:

```csharp
public static Maybe<R> SelectMany<T, R>(this Maybe<T> m, Func<T, Maybe<R>> g) {
    return m.Bind(g);
}
```

As a result, it is now possible to use SelectMany instead of Bind, like this:

```csharp
var result2 = 5.ToMaybe().SelectMany<int, int>(
    v => Maybe<int>.Empty.SelectMany<int, int>(
    v2 => (v + v2).ToMaybe()));
Console.WriteLine("Result 2: " +
    (result2.HasValue ? result2.Value.ToString() : "None"));
```

This would be great if LINQ was going to translate a query expression into calls to this SelectMany overload. Unfortunately, as mentioned previously, that doesn't happen. But here's a SelectMany implementation with a different signature, which can also be implemented for the Maybe monad:

```csharp
public static Maybe<R> SelectMany<T, TCollection, R>(
    this Maybe<T> source,
    Func<T, Maybe<TCollection>> collectionSelector,
    Func<T, TCollection, R> resultSelector) {
    if (source.IsEmpty)
        return Maybe<R>.Empty;
    var x = source.Bind(collectionSelector);
    if (x.IsEmpty())
        return Maybe<R>.Empty;
    var r = resultSelector(source.Value, x.Value);
    return r.ToMaybe();
}
```

The important difference is that this is an overload used by the de-sugaring process, in the case where your query expression uses two from clauses. Like in this code:

```csharp
var result3 =
    from x in 5.ToMaybe()
    from y in Maybe<int>.Empty
    select (x + y);
Console.WriteLine("Result 3: " +
    (result3.HasValue ? result3.Value.ToString() : "None"));
```

```csharp
var result4 =
    from x in Maybe<int>.Empty
    from y in 5.ToMaybe()
    select (x + y);
Console.WriteLine("Result 4: " +
    (result4.HasValue ? result4.Value.ToString() : "None"));
```

```csharp
var result5 =
    from x in 5.ToMaybe()
    from y in 7.ToMaybe()
    select (x + y);
Console.WriteLine("Result 5: " +
    (result5.HasValue ? result5.Value.ToString() : "None"));
```

Each of these blocks executes one addition operation, which works with maybe<int> values. The first two return Maybe<int>.Empty, the final one returns a Maybe<int> with value 12. By adapting the monad pattern implementation to the mechanisms implemented by LINQ, you can make use of the standard de-sugaring process to an extent.

This doesn't take you very far. The syntax implemented for LINQ was constructed to be intuitive for the use case of querying data, and the keywords were selected to be close to SQL. This syntax doesn't lend itself particularly well to more generalized monads, and even in the demo it is a stretch. In other cases it doesn't make sense to try to squeeze a given monad into the mold given by LINQ.

## SUMMARY

Monads are an interesting topic, and this chapter gave you an understanding of what they are and how they are relevant. The fact remains that C# doesn't lend itself well to programming with monads — some concepts can be adopted, but for many purposes monads are cumbersome to use. Nevertheless, I made the decision to include this chapter because monads are such an important idea in functional programming, and the basic understanding you have gained will be useful to any further research you may do in this area.

## PART IV

## Putting Functional Programming into Action

- CHAPTER 18: Integrating Functional Programming Approaches
- CHAPTER 19: The MapReduce Pattern
- CHAPTER 20: Applied Functional Modularization
- CHAPTER 21: Existing Projects Using Functional Techniques

## Integrating Functional Programming Approaches

### WHAT'S IN THIS CHAPTER?

- Functional approaches in refactoring
- Writing new code
- Finding Likely Candidates for Functional Programming

With all the technical background sorted out in the previous parts of this book, one important challenge remains: applying all those ideas to the everyday scenarios that you face in your work.

This is somewhat similar to learning a new programming language. All programmers have done it before. The first step is to try to remember some of the unfamiliar syntax constructs, so they come readily to mind when a particular element is called for while writing code. The second step is to start thinking the way that new language works. Sometimes different languages have different philosophies. A particular solution that you can come up with quickly may work, but at the same time it may be very different from the solution a more experienced programmer of the same language would choose. In extreme cases of course, languages can differ so drastically that without the right mindset it is impossible to achieve any meaningful results.

Applying functional programming ideas to C# seems easy at first because it isn't necessary to learn the syntactical basics of a new language. The elements of the language, the tools, are familiar, so you can focus on the philosophy alone. It seems like this should be half the work, but in reality that's not always true. The problem is that there's always a way out; the fallback of the old, familiar approaches is always available. It's a temptation, and there's nothing there to enforce discipline. Those extreme cases of unfamiliar languages have that one big
