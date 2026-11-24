There are no rigid rules concerning which style to use. The best advice is to choose the definition which most closely mirrors the natural specification; however this will differ from problem to problem and from program designer to program designer. Probably the biggest danger is to be tempted to go too far with the facilities shown in this chapter:

```
guesswhat = (foldr (+) 0).(foldr ((:).(#).(:).([])) [])
```

# Exercise 4.17

A function foldfitrue which reduces only those elements of a list which satisfy a given predicate could be defined as:

```
foldfitrue :: (* -> bool) -> (* -> ** -> **) -> ** -> ** -> [*] -> **
foldfitrue pred ff default []
   = default
foldfitrue pred ff default (front : rest)
   = ff front (foldfitrue pred ff default rest), if pred front
   = foldfitrue pred ff default rest, otherwise
```

Write this function in terms of a composition of reduce and filter.

# Exercise 4.18

What is the purpose of the function guesswhat?

# 4.5 Summary

Much of the power of Miranda derives from its ability to treat functions themselves as objects to be manipulated as easily as single values and data structures; a function that either takes a function as an argument or returns a function as its result is known as a higher order function.

All the functions introduced in this chapter are higher order functions. They make extensive use of a functional programming language feature known as currying; this technique allows the programmer to express the partial application of a function to less than all of its arguments. Since a partial application is itself a function, this provides a simple and uniform mechanism for treating functions as values; they may be passed as arguments to other functions and they may be returned as the result of a function.

In order to emphasize the treatment of functions as values, a number of combinators have been introduced. These combinators are higher order functions that manipulate other functions. They may often help to simplify code by providing simple, general-purpose manipulation of functions and their arguments. In particular, functional composition encapsulates the common practice of using the result