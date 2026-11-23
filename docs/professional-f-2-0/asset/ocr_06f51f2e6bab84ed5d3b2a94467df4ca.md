If, instead, the goal was to know all the people who were of drinking age, however, the find operation would want all the Persons whose age was greater or equal than 21. Because this could be any number of Persons, and all of them need to be returned, this is better returned as another array:

```
let drinkers =
    Array.filter (fun (it : Person) -> it.Age > 21) people
```

Of course, everybody who's over 21 deserves a beer, and that's something that needs to be applied to each element in the array:

```
Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer (0)!", it.FirstName))
drinkers
```

The real power of this functional style becomes apparent when used with the pipeline operator (discussed in Chapter 13) to string each of these operations together:

```
people |> Array.filter (fun (it : Person) -> it.Age > 21)
|> Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer, (0)!",
    it.FirstName))
```

When the filtered and iterated functions are named, the code becomes almost a natural language:

```
people |> Array.filter isADrinker |> Array.iter haveABeer
```

Or the functions involved in the filter and iter operations can be named to make it even more readable:

```
let isADrinker (ar : Person array) =
    Array.filter (fun (p : Person) -> p.Age > 21) ar
let haveABeer (ar : Person array) =
    Array.iter (fun (p : Person) ->
        System.Console.WriteLine("Have a beer, (0)!",
        p.FirstName))
ar
people |> isADrinker |> haveABeer
```

Of course, all these operations are equally applicable to either arrays or lists, simply by either converting the type descriptors to use Person list instead of Person array, or in some cases by omitting the type descriptor entirely and allowing F# to infer the types.

F#, like most functional languages, is without peer when working with collections this way. Most C# and VB developers, after having used LINQ for a while, discover that many of the exact same concepts built into LINQ are here in F# (and other functional languages). Even more deeply, if the budding F# programmer wants to spend a few mind-blowing moments, they should go back to their old SQL code, replace the columns with tuples and the tables with lists of tuples, and see how quickly list access and manipulation in F# using functions feels almost identical to the canonical SQL operations (SELECT, INSERT, UPDATE, DELETE).

More on using F# against a relational database is given in Chapter 19.