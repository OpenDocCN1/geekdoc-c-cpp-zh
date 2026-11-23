```
System.Console.WriteLine("myName = herName? {0}",
    myName.GetType().Equals(herName.GetType()))
System.Console.WriteLine("myName = cityState? {0}",
    myName.GetType().Equals(cityState.GetType()))
```

the resulting printed values will be False and True.

Accessing the individual values inside the tuple is typically done through one of three methods. First, the F# library provides functions (`fst` and `snd`) that return individual elements from inside the tuple. Second, pattern-matching can be used to extract elements from within the tuple (and is described in Chapter 6), or third, a new set of individual values can be bound based on values from inside the tuple.

The first approach uses F# library functions `fst` and `snd` ("first" and "second") to extract either the first or second element from inside the tuple value:

```
let me = ("Ted", "Neward")
let firstName = fst me
let LastName = snd me
System.Console.WriteLine("Hello, {0} {1}", firstName, lastName)
```

Each returns only that particular element, and restrictions on the `fst` and `snd` functions require that the tuple be a pair (2-element tuple). For this reason, any triple (3-element tuple) or tuple with elements beyond that will not be accessible via this approach.

The third approach uses new values to pull elements out of the tuple, as in the following:

```
let me = ("Ted", "Neward", 38, "Redmond", "WA")
let (firstName, lastName, age, city, state) = me
System.Console.WriteLine("Hello, {0} {1}", firstName, lastName)
```

This is actually short form of pattern-matching (discussed in Chapter 6) so the use of the wildcard (_) to ignore certain elements of the tuple also works:

```
let me = ("Ted", "Neward", 38, "Redmond", "WA")
let (firstName, _, _, city, _) = me
System.Console.WriteLine("Hello, {0}, how's {1}",
    firstName, city)
```

Note that any sort of name-binding can be used, so if we have an array (see the next section for more on arrays of tuples that we need to extract values from individually, we can do so using `for` again:

```
let people = [|
    ("Ted", "Neward", 38, "Redmond", "WA")
    ("Katie", "Ellison", 30, "Seattle", "WA")
    ("Mark", "Richards", 45, "Boston", "MA")
    ("Rachel", "Reese", 27, "Phoenix", "AZ")
    ("Ken", "Sipe", 43, "St Louis", "MO")
    ("Naomi", "Willson", 35, "Seattle", "WA")
|]
```

```
for (firstName, lastName, _, _, _) in people do
    System.Console.WriteLine("{0} {1}", firstName, lastName)
```

Where other .NET languages tend to use custom value types (those types that inherit from System.ValueType, also known as structs in C# or as Structures in Visual Basic), F# encourages the use