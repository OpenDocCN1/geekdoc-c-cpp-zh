type as its function argument ('b). The passed in function is used to convert the input type into the output type. Were we to write this function ourselves, it would look like the following:

```
> let pf input func = func input;
val pf : 'a -> ('a -> 'b) -> 'b
> (pf);
val it : ('a -> ('a -> 'b) -> 'b) = <fun:clo@3>
```

So, in the preceding example, places is on the left side of the right side operator and so corresponds to the first ('a) in the function type signature. On the right side something slightly more complex is going on; filter is first evaluated with only one of its arguments using a language feature called partial application. This feature is discussed thoroughly in Chapter 13.

```
> List.filter (fun p -> p.Population > 5000000);
val it : Place list -> Place list = <fun:it@4-13>
```

The partially applied representation of filter takes a Place list and returns a Place list, fitting nicely into the right side ('a -> 'b) of the forward pipe operator's type signature. The operator grabs this partially applied filter function from its right side and applies the places value to it from the ('a). Just as if the filter had been called directly with the list of places, another list is returned ('b).

```
> places
|> List.filter (fun p -> p.Population > 5000000);
val it : Place list = [(Name = "New York"; Population = 9000000);
(Name = "Tokyo"; Population = 13000000);]
```

This same process is repeated each time the pipe operator is used. On the next line, the newly filtered list of places is taken from the right and a partially applied map is taken from the right. The result of applying this list of places to the mapping function is then returned.

That's it. The forward pipe operator simply changes the order you specify function and argument. The secret is in that the operator takes the value first (from its left side) and the function second (from its right). This allows the result of the previous line to be applied to a function on the current line.

This operator is one of the most commonly used in F#. As the F# compiler is single pass, having the primary argument on the previous line also means that its type can be evaluated before the function is applied to. This greatly improves type inference and so eliminates the need for type annotations in many cases.

# Backward Pipe (<|)

The backward pipe operator is used to pass arguments in to a function from the right side or next line. It is much the same as forward, except that the order of its arguments is reversed. It takes input on its right side and applies it to a function on its left.