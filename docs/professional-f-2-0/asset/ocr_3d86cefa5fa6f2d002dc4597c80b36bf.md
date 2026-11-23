# # filter

filter takes a collection, and a predicate of that collection's contained type. It then returns a collection containing only the elements for which that predicate returns true.

```
> let names = ["Sally"; "Donny"; "Johnny"; "Josephine"; "Jose"; "Al"];
val names : string list = ["Sally"; "Donny"; "Johnny"; "Josephine"; "Jose"; "Al"]
```

```
> let joNames = List.filter (fun (name: string) -> Jo = name.Substring(0,2)) names;
val joNames : string list = ["Johnny"; "Josephine"; "Jose"]
```

As with almost the entirety of F#'s list processing functions, filter does not modify the original collection. Instead, it returns a completely new collection containing the operation's output. In this case the type inside of the filter lambda must be qualified with an annotation; this can be avoided by using the forward piping operator as discussed in Chapter 17.

The usefulness of filter might seem obvious. Think of it as the F# version of a SQL WHERE clause. It is used to cut your collection down into the subset of elements needed for your remaining computations or desired output.

# # partition

partition is similar to filter; the function you pass into it has exactly the same signature. The difference between them is that, although filter returns only the elements for which your function returned true, partition also returns the elements for which false was returned in a second collection.

```
> let numbers = [1 .. 10];;
val numbers : int list = [1; 2; 3; 4; 5; 6; 7; 8; 9; 10]
```

```
> let even, odd = List.partition (fun x -> x % 2 = 0) numbers;;
val odd : int list = [1; 3; 5; 7; 9]
val even : int list = [2; 4; 6; 8; 10]
```

In this example, the elements of the first list are partitioned into odd and even subsets. As partition returns a tuple of the two lists, the tuple assignment syntax is used to bind the results to two separate variables.

At first glance, it seems that the primary benefit of partition is that it allows you to cut your data-set into two parts with only a single pass. However, as an additional benefit to doing a multipass filter, there is no need to worry about dropped or duplicate elements. The resulting collections can