# as Patterns

The `as` keyword allows us to do both extraction from a tuple and bind a new name to the original tuple at the same time:

```
let message = match t1 with
    | (x,y) as t2 ->
        x.ToString() + " * " +
        y.ToString() + " * " +
        t2.ToString()
    System.Console.WriteLine("We got {0}", message)
```

In this case, the original tuple value (t1) is not only extracted into the individual values x1 and y1, but also into the tuple value t2. This pattern-match type isn't common, at least not in this form; see the section “Beyond the Match” for details.

# List Patterns

Pattern-matching can also be used to match and extract values from lists, usually by extracting the head and the tail of the list to local values:

```
let numbers = [1; 2; 3; 4; 5]
let rec sumList ns = match ns with
    | [] -> 0
    | head :: tail -> head + sumList tail
let sum = sumList numbers
System.Console.WriteLine("Sum of numbers = {0}", sum)
```

Here the list is matched either against the empty list, or the head of the list is extracted into the local value "head" and the tail (which may be empty, if the incoming list is exactly one element long) is extracted into the local value "tail". This is an extremely common idiom in F#, particularly because of its thread-safe nature (because all state is held on the stack, rather than in a temporary variable; see Chapter 14 for more on F# and immutable state).

Note, however, that other forms of matching against the list are possible; for example the following is a more verbose way of extracting the first few values of a list:

```
let message = match numbers with
    | [] -> "List is empty!"
    | [one] ->
        "List has one item: " + one.ToString()
    | [one; two] ->
        "List has two items: " +
        one.ToString() + " " + two.ToString()
    | _ ->
        "List has more than two items"
System.Console.WriteLine(message)
```

Again, because the pattern-matching happens in a top-down fashion, the wildcard only matches if the list has three or more items in it. In general, however, because this style of list-matching has no convenient way to match against a list of arbitrary length, the preferred manner is to use the head :: tail pattern recursively.