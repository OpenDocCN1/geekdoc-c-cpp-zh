```
> let square x = x * x
let performAndAddOne func = func() + 1;;

val square : int -> int
val performAndAddOne : (unit -> int) -> int

> performAndAddOne (fun () -> square 2);;
val it : int = 5
```

The function we pass in takes no arguments and returns the square of 2. When this is passed in to performAndAddOne it is executed, 4 is returned and 1 is added to it. What is interesting about this is not what is being done, but how. The passed in function, as well as the function it is passed in to, could just as well manipulate complex binary data.

Another slightly more advanced example of this from the .NET framework would be List<T>'s generic ForEach function. ForEach takes a function and applies it to each member in a data set. Popular functional examples include map, reduce, and fold, which are discussed in Chapter 16.

Beyond the simple idea of what higher order functions are, is the much more complex idea of what they enable. Ultimately, they allow the programmer to define a program in terms of a series of discrete data transformations instead of a series of state changes. Indeed, this idea is at the core of functional programming.

In languages without higher order functions, while, do-while, for, and foreach must be implemented in the compiler. The same would go for a generalized map, reduce, and fold. Even when using a somewhat imperative style, higher order functions enable you to write these on your own.

```
> let rec forEach (func: 'a -> unit) (collection: list<'a>) =
    if (Seq.isEmpty collection) then
        ()
    else
        func (List.head collection)
        forEach func (List.tail collection)

let printNum num = printfn "%i" num

let testList = [ 0; 1; 2; 3; 4 ];;

val forEach : ('a -> unit) -> 'a list -> unit
val printNum : int -> unit
val testList : int list = [0; 1; 2; 3; 4]

> forEach printNum testList;;
0
1
2
3
4
val it : unit = ()
```