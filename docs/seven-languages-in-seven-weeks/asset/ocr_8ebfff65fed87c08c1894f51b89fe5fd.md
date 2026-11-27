Remember, these functions are useful for rolling up the results of a function across a list. One of the arguments serves as an accumulator, and the other represents each item. lists:foldl takes a function, the initial value of the accumulator, and the list:

```
28> Numbers.
[1,2,3,4]
29> lists:foldl(fun(X, Sum) -> X + Sum end, 0, Numbers).
10
```

To simplify a little bit, let's break that anonymous function into a variable and make our intentions clear with better variable names:

```
32> Adder = fun(ListItem, SumSoFar) -> ListItem + SumSoFar end.
#Fun<erl_eval.12.113097538>
33> InitialSum = 0.
0
34> lists:foldl(Adder, InitialSum, Numbers).
10
```

Ah, that's better. So, we are going to keep a running sum. We're going to pass the SumSoFar and each number from Numbers into a function called Adder, one at a time. Each time, the sum will get bigger, and the lists:foldl function will remember the running total and pass it back into Adder. Ultimately, the function will return the last running sum.

So far, all you've seen are functions that work on existing lists. I haven't shown you how to build a list a piece at a time. Let's shift gears toward list building.

# Advanced List Concepts

All of the list concepts I've introduced are extensions of the ideas you've seen in the other languages. But we can get a little more sophisticated. We haven't yet talked about building lists, and we've only used pretty basic abstractions with simple code blocks.

# List Construction

On the surface, it may seem difficult to build lists without mutable state. With Ruby or Io, you would continually add items to a list. There's another way. You can return a new list with the list item added. Often, you'll add items to a list headfirst. You'll use the [H|T] construct but in the right side of a match instead. This program uses the list construction technique to double each item of a list: