
If, instead, the goal was to know all the people who were of drinking age, however, the find operation would want all the Persons whose age was greater than or equal to 21. Because this could be any number of Persons, and all of them need to be returned, this is better returned as another array:

```
let drinkers =
    Array.filter (fun (it : Person) -> it.Age >= 21) people
```

Of course, everybody who's over 21 deserves a beer, and that's something that needs to be applied to each element in the array:

```
Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer {0}!", it.FirstName))
drinkers
```

The real power of this functional style becomes apparent when used with the pipeline operator (discussed in Chapter 13) to string each of these operations together:

```
people |> Array.filter (fun (it : Person) -> it.Age >= 21)
|> Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer, {0}!",
    it.FirstName))
```

When the filtered and iterated functions are named, the code becomes almost a natural language:

```
people |> Array.filter isADrinker |> Array.iter haveABeer
```

Or the functions involved in the filter and iter operations can be named to make it even more readable:

```
let isADrinker (ar : Person array) =
    Array.filter (fun (p : Person) -> p.Age >= 21) ar
let haveABeer (ar : Person array) =
    Array.iter (fun (p : Person) ->
        System.Console.WriteLine("Have a beer, {0}!",
        p.FirstName))
people |> isADrinker |> haveABeer
```

Of course, all these operations are equally applicable to either arrays or lists, simply by either converting the type descriptors to use Person list instead of Person array, or in some cases by omitting the type descriptor entirely and allowing F# to infer the types.

F#, like most functional languages, is without peer when working with collections this way. Most C# and VB developers, after having used LINQ for a while, discover that many of the exact same concepts built into LINQ are here in F# (and other functional languages). Even more deeply, if the budding F# programmer wants to spend a few mind-blowing moments, they should go back to their old SQL code, replace the columns with tuples and the tables with lists of tuples, and see how quickly list access and manipulation in F# using functions feels almost identical to the canonical SQL operations (SELECT, INSERT, UPDATE, DELETE).

More on using F# against a relational database is given in Chapter 19.

## SEQUENCES

A sequence, according to the formal definition of the F# language, is simply a synonym for the IEnumerable type defined in the .NET platform. As such, anytime an F# function produces an iterator across a collection, it is typically a sequence type. However, because functional languages have a rich history of using generators (functions that produce values, including functions that appear to be infinitely large or lazily computed) as the source of values to other functions, F# has a much wider suite of functions for sequence types (seq) than the .NET developer might expect.

By default, the sequence type is just a producer of values; in other words, when a sequence is obtained, the sequence itself has no sense of what values it holds and will hand back — instead, it has code internally that knows how to produce the next-expected value. For this reason, sequences are frequently thought of as lazy, meaning they do not initialize to contain all the values they will eventually produce.*

*This is not quite what functional programmers think of when they use the term lazy, but it is a related concept and will feel pretty lazy to programmers not used to the functional lingo.

By far, the easiest way to obtain a sequence is to create one, using the seq keyword and a block of code that yields a result each time the sequence is asked to produce one, as in:

```
let x = seq { for i = 1 to 10 do yield i }
```

It's important to note that the sequence will not have yet produced any values — x is simply a generator of values, and each time it is asked to generate the value, it will execute the next branch of the for construct. This means that the loop inside of the sequence isn't really a loop at all, but a sequence of executable statements — contrary to what might seem obvious, there isn't a collection of 10 integers waiting to be handed back.

This becomes more obvious when we put some obvious side effect into the sequence loop, such as:

```
let y = seq { for i = 1 to 10 do
    System.Console.WriteLine("Generating {0}", i)
    yield i }
```

When run, no such "Generating" lines appear on the screen, because as of this point, the sequence has only been created, not asked to produce a value. The Console.WriteLine action won't take place until the sequence is asked to produce a value, such as when we convert the sequence into an IEnumerable and ask it for its current value:

```
let y = seq { for i = 1 to 10 do
    System.Console.WriteLine("Generating {0}", i)
    yield i }
let yEnum = y.GetEnumerator()
if yEnum.MoveNext() then
    System.Console.WriteLine(yEnum.Current)
```

This will produce "Generating 1" to the screen as soon as MoveNext() is called, because it is at that point that the sequence is asked to produce its first value. No other value is generated, because only that particular value is needed — any future values will be waiting to be generated on demand.

Note that sequences can be "reset" at any time by obtaining a new IEnumerable from the GetEnumerator() method on the sequence, or by simply using the sequence in a different Seq module call. It is important to realize, however, that it is the `IEnumerator` that holds the “current state” of the sequence and not the sequence itself.

This means that F# can permit what other languages would consider to be “impossible” sequences, such as a sequence that never terminates. Imagine for a moment that we have a program that needs to simulate rolling three six-sided dice several times. This can be approximated by an infinite sequence generating random numbers between 3 and 18, inclusive. We can generalize the function that creates it to generate random numbers between any minimum and maximum values:

```
let randomNumberGenerator minVal maxVal =
    let randomer =
        new System.Random()
    seq {
        while (true) do
            yield (randomer.Next(maxVal - minVal) + minVal)
    }

let diceRolls = (randomNumberGenerator 3 18) |> Seq.take 6
Seq.iter
    (fun (roll : int) ->
        System.Console.WriteLine("You rolled a " +
            roll.ToString()))
diceRolls
```

(See Chapter 13 for details on writing functions.) This code uses the `Seq.take` function to obtain the first six values from the sequence, which should range between the values 3 and 18 and then takes that resulting sequence of six “die rolls” and hands that into the `Seq.iter` function for printing each roll to the console.

In Chapter 4, we saw that for loops could be initialized with range expressions that made it fairly easy to iterate through a collection of numbers in a sequential stepped format. It turns out that the range expression is a kind of sequence expression so that the expression `seq { 0 .. 2 }` produces a sequence consisting of the values 0, 1, and 2. However — the difference between this expression and the list or array examples we saw earlier is that, as discussed already, the sequence has not yet produced those values but will do so on demand.

> As a side note, this behavior of the range expression is actually open to any user-defined type, not just numeric values. Any type that defines member methods (...) and (...), as discussed in the section on defining operator methods in Chapter 8, can be used in a range expression.

Combining sequences with a “for comprehension” is a trivial and natural thing to do, as in:

```
let squares = seq { for i in 0 .. 10 -> (i, i*i) }
```

This produces a sequence of `int * int` tuples consisting of the numbers 0 through 10 and their squares; but again, the lazy nature of the sequence means that the body of the `for` loop has not yet been fired but is waiting to be asked for the first value.
