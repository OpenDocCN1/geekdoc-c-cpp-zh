# Swap

The C combinator is known as “swap” and serves to exchange the arguments of a (curried) dyadic function:

```
swap ff x y = ff y x || C combinator
```

Note that the Miranda Standard Environment provides the function converse, which has the same functionality.

# Cancel

The K combinator is known as “cancel” because it always discards the second of its two arguments and returns its first argument:

```
cancel x y = x || K combinator
```

Note that the Miranda Standard Environment provides the function const, which has the same functionality as cancel.

# Exercise 4.2

Theoreticans claim that all of the combinators (and consequently all functions) can be written in terms of the combinator K (cancel) and the following combinator S (distribute):

```
distribute f g x = f x (g x)
```

Define the combinator identity (which returns its argument unaltered) using only the functions distribute and cancel in the function body. Provide a similar definition for a curried version of snd.

# 4.2.3 Converting uncurried functions to curried form

The user-defined functions presented in the first three chapters of this book have been defined in an uncurried format. This is a sensible format when the functions are intended to be used with all of their arguments, but it is not as flexible as the curried format. If curried versions are required then it would be possible to rewrite each function using curried notation; however, this would involve a lot of programmer effort (and consequently would be prone to programmer error). A more pragmatic approach is to write a function that will generate curried versions of uncurried functions—this function could be written once, then used as and when necessary.