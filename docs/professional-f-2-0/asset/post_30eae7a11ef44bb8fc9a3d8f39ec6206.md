
some delegate, and then add them to a generic collection defined to take their shared underlying type. You could then loop over this collection, applying each of these transformations to the result of the previous in turn.

The great benefit in this approach is that a series of operations can be defined dynamically at runtime. However, this methodology has a serious limitation. With this approach, each transformation must take and return the same type. A single change in type means that the processing class or delegate can’t be added to your collection.

Another approach might be to perform operations as you previously saw with pipelining. The result of each function call is passed directly into the next, which eventually ends up providing you with the result you need. The equivalent to this in object-oriented languages would be chaining the result of many static method calls.

With this approach, you’ve solved the problem of composing operations of different types. However, as each pipelining step or static method call is compiled into place and can’t be changed, you’ve given up the ability to define which operations are used at runtime.

In F#, you can have both of these properties through a feature known as function composition. The composition operators allow you to combine any two functions with compatible type signatures into one without executing either. Among many other things, this allows you to both build up a large collection of data transforming functions at runtime and use many different intermediate types.

## Forward Composition (=>)

The forward composition operator takes two functions and composes them into a single function in which the left is applied to the input first and then the right is applied to the result of that. Although simple conceptually, this operator can profoundly change what your code can do.

Take a look at how forward composition can be used in the example from forward pipelining.

```
> let findNamesOfPlacesOver5MilInUppercase =
    List.filter (fun p -> p.Population > 5000000)
    >> List.map (fun p -> p.Name.ToUpper());;

val findNamesOfPlacesOver5MilInUppercase : (Place list -> string list)

> findNamesOfPlacesOver5MilInUppercase places;

val it : string list = ["NEW YORK"; "TOKYO"]
```

Taking a deeper look at the actual composition, you see the partially applied filter and map functions are combined into a single function that takes the type of the first function as input and returns the type of the second.

```
> List.filter (fun p -> p.Population > 5000000);;

val it : (Place list -> Place list) = <fun:it@16-8>

> List.map (fun p -> p.Name.ToUpper());;

val it : (Place list -> string list) = <fun:it@17-10>
```

```
> List.filter (fun p -> p.Population > 5000000)
>> List.map (fun p -> p.Name.ToUpper());;

val it : (Place list -> string list) = <fun:it@18-15>
```

Although powerful, the forward composition operator is actually just a simple function under the hood.

```
> (>>);;

val it : (('a -> 'b) -> ('b -> 'c) -> 'a -> 'c) = <fun:it@26-16>
```

The forward composition operator takes one function on the left of type `('a -> 'b)` and another on the right of `('b -> 'c)`. It then returns another function `('a -> 'c)` that takes the same type as the first function but returns the same type as the second.

```
> let fc fun1 fun2 input = fun2 (fun1 input);;

val fc : ('a -> 'b) -> ('b -> 'c) -> 'a -> 'c
> (fc);;

val it : (('a -> 'b) -> ('b -> 'c) -> 'a -> 'c) = <fun:clo@28>
```

Internally, these two functions are combined by simply calling one inside the others. When the operator is used, the argument functions are partially applied but the input variable remains free. This allows the resulting function to be called with the expected input type at any later time.

## Backward Composition (<<)

The backward composition operator takes two functions and composes them into a single function in which the right is first applied to the input and then the left is applied to the result of that. As you might have expected, this is exactly the same as forward composition except with reversed arguments.

Take a look at how the backward composition operator can be used to make a functionally equivalent example to one shown in forward pipelining.

```
> let findNamesOfPlacesOver5MilInUppercase =
    List.map (fun p: Place -> p.Name.ToUpper())
    << List.filter (fun p: Place -> p.Population > 5000000);;
val findNamesOfPlacesOver5MilInUppercase : (Place list -> string list)
> findNamesOfPlacesOver5MilInUppercase places;;
val it : string list = ["NEW YORK"; "TOKYO"]
```

The partially applied filter and map functions are composed together. This is just as in the version from forward composition, except the argument ordering is reversed. The list of places is then passed in to this composed function and the result is returned.

As you might have suspected, the backward composition operator's signature is the same as the forward version except with reversed arguments.

```
(<<);;

val it : (('a -> 'b) -> ('c -> 'a) -> 'c -> 'b) = <fun:it@8>
```

Just the opposite of forward composition, the left side takes a function on the left of type ('a -> 'b) and on the right of ('c -> 'a). These are combined to form a new function of type ('c -> 'b) where 'c is the input type of the function on the right side, and 'b the output type of the function on the left.

```
> let fb fun1 fun2 input = fun1 (fun2 input);;

val fb : ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b
> (fb);;

val it : (('a -> 'b) -> ('c -> 'a) -> 'c -> 'b) = <fun:clo@9>
```

This is done in exactly the same way as with forward composition. The input functions on the left and right are partially applied to the operator's internal function, which is then returned. When evaluated, the input will first be applied to the function from the right and then the result of that will be applied to the function from the left.

## APPLYING PIPELINING AND COMPOSITION

The most important thing to keep in mind when building data pipelines is the input and output types of the functions involved. When data is pipelined into a function, that data must have the same signature as that function expects. Similarly, when composing two functions, the output type of the first function must match the input type of the second.

If you understand the C# or VB.NET type system, this should make perfect sense to you. You can't fit a square peg into a round hole, as they say. However, unlike in other .NET languages, F# will never automatically convert your data to a different type. This applies even to classes written in other languages. Both the upcasting and downcasting of class instances must always be explicitly stated. In addition, the different numeric types such as int and float must be explicitly converted to each other. Keeping this in mind is useful when writing any programs in F# but particularly important when using composition and pipelining.

## From Loops to Pipelining

Coming from the imperative programming world, it takes some change in perspective to move from thinking in terms of mutations in a loop to transformations in a function pipeline. The shift in perspective is one of focusing on what you want to do in discrete steps instead of how you want to do it all at the same time.

Take a look at this simple example where you are trying to decide among several vacation spots.

```
type VacationLocation =
    { Name : string; Pop : int; Density : int; Nightlife : int }
let destinations =
    [ ( Name = "New York"; Pop = 9000000; Density = 27000; Nightlife = 9 )
      ( Name = "Munich"; Pop = 13000000; Density = 4300; Nightlife = 7 )
      ( Name = "Tokyo"; Pop = 13000000; Density = 15000; Nightlife = 3 )
      ( Name = "Rome"; Pop = 2700000; Density = 5500; Nightlife = 5 ) ]
let findVacationImperative data =
    let mutable outputList = [ ]
    for i = 1 to List.length data - 1 downto 0 do
        let current = data.[i]
        let size = current.Pop / current.Density
        if current.Nightlife >= 5 &&
            size > 200 &&
            current.Density <= 8000
        then
            outputList <- List.Cons(current.Name, outputList)
    outputList;
```

![](img/1a8325e3442402ea66a50047eacf6e46_271_0.png)

Code snippet FindVacationImperative.fs

```
> findVacationImperative destinations;
val it : string list = ["Munich"; "Rome"]
```

In this imperative version, the data set is passed in, and if it passes a set of predicates, the name value of the record is added to a list. There’s a lot going on here that you shouldn’t need to think about. First, you need to explicitly build and maintain a data structure to store data in. Second, program flow must be explicitly controlled via a backward loop and an if statement. Third, all this logic is tangled together and difficult to extract in a meaningful way. If all you want to do is find the name of a city that meets some criteria, why must the movement of every chunk of data be explicitly stated? It ends up being a tangled mess.

This example is much clearer when pipelining is used. To convert to pipelining, each of the predicates in the if statement is changed into a filter statement. After being filtered, we perform the conversion to just the city name with a map. Everything else in the example can be thrown away.

```
let findVacationPipeline data =
    data
    |> List.filter (fun x -> x.Nightlife >= 5)
    |> List.filter (fun x -> x.Pop / x.Density >= 200)
```

![](img/1a8325e3442402ea66a50047eacf6e46_271_1.png)
