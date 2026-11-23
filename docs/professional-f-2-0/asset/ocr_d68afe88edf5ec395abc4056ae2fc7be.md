```
recReverse list []

> appendReverse [0 .. 100000];;
Real: 00:00:00.033, CPU: 00:00:00.031, GC gen0: 1, gen1: 0, gen2: 0
val it : int list =
[100000; 99999; 99998; 99997; 99996; 99995; 99994; 99993; 99992; 99991;
 99990; 99989; 99988; 99987; 99986; 99985; 99984; 99983; 99982; 99981; ...]
```

There's also a third issue here. A single element is repeatedly added, but append is used instead of cons. Whenever repeatedly adding a single element to a list, it's better to use the `cons` operator instead of creating a new list and appending to it; `cons` simply creates a single new list node while append contains quite a lot of logic to ensure all possible states of both lists are covered. With lists up to 100,000 elements, the impact is negligible. However, when you have millions of elements the impact becomes quite significant.

```
let recConsReverse list =
    let rec recReverse rest reversed =
        if list.IsEmpty rest then reversed
        else recReverse list.Tail (rest.Head :: reversed)
    recReverse list []

> let list = [0 .. 100000];;
Real: 00:00:00.291, CPU: 00:00:00.296, GC gen0: 7, gen1: 7, gen2: 2

> appendReverse list;;
Real: 00:00:00.345, CPU: 00:00:00.343, GC gen0: 6, gen1: 4, gen2: 1

> consReverse list;;
Real: 00:00:00.064, CPU: 00:00:00.062, GC gen0: 2, gen1: 2, gen2: 0
```

To simplify things further, you can use pattern matching syntax. This makes the two recursive cases stand out apart from each other better.

```
let patternMatchingReverse list =
    let rec recReverse rest reversed =
        match rest with
        | [] ->> reversed
        | head::tail ->> recReverse tail (head::reversed)
    recReverse list []
```

However, as in most cases, the best solution is to use the built-in list module operators as they are concise, safe, and designed with performance in mind.

```
> List.rev [0 .. 100000];;
Real: 00:00:00.015, CPU: 00:00:00.015, GC gen0: 0, gen1: 0, gen2: 0
```

When using these operators, you can be confident that the underlying implementation has been done in an intelligent way and that your code will be easy for others to understand. Also, if you take a glimpse at the F# source code, you will see that library list operations are almost all implemented