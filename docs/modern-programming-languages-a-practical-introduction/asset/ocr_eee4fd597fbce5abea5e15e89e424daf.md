If you look at how ML reports the types of the data constructors, you will see that while `PlusInf` and `MinusInf` look like constants of type `exint`, `Value` is a function that takes an int and returns an exint.

```
- PlusInf;
val it = PlusInf : exint
- MinusInf;
val it = MinusInf : exint
- Value;
val it = fn : int -> exint
- Value 3;
val it = Value 3 : exint
```

Although each Value contains an int, it cannot be treated as an int. For example, if we try to add one Value to another, we get an error:

```
- val x = Value 5;
val x = Value 5 : exint
- x + x;
Error: overloaded variable not defined at type
symbol: +
type: exint
```

So how can we get the wrapped-up int out of a Value? It's simple—by pattern matching. We can treat (Value x) as a pattern that not only matches a Value, but also binds the variable x to the integer inside it. Remember that pattern matching is used in many different places in ML: in val definitions, in case expressions, and most commonly in pattern-matching function definitions. Here we use a pattern in the val definition to extract the integer from the previous variable x:

```
- val (Value y) = x;
val y = 5 : int
```

That definition used a nonexhaustive pattern; it worked only because the variable x was bound to a Value, not a PlusInf or a MinusInf. In other contexts we might need to use an exhaustive pattern to cover all three possibilities for an exint. For example, this val definition uses an exhaustive pattern as part of a case expression to convert each exint into a string:

```
- val s = case x of
=     PlusInf => "infinity" |
=     MinusInf => "-infinity" |
=     Value y => Int.toString y;
val s = "5" : string
```

Int.toString is a predefined function that takes an int parameter and returns the corresponding string.