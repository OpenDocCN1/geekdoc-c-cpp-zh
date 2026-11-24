
is_negative :: num -> bool
is_negative = islessthan 0

Miranda is_negative (-1)
True

- 2. lessthan is normally used as a prefix replacement for the infix operator <:

Miranda lessthan 0 (-1)
False

The partial application (lessthan 0) is interpreted as “is 0 less than some integer?”.

This kind of distinction applies to all non-commutative operators.

In general, Miranda allows both presections (for example, (1+)) and postsections (for example, (+1)). There is one important exception: it is not possible to define a postsection for the subtraction operator. This is because (-1) already has a special meaning—minus one!

## 4.2 Simple higher order functions

Higher order functions are a powerful extension to the function concept and are as easy to define and use as any other function. The rest of this section shows a number of simple higher order functions whilst the next section extends the principle to higher order functions over lists.

### 4.2.1 Function composition

The built-in operator . (pronounced “compose”) is different to previously shown built-in operators in that it takes two functions as its parameters (and hence is also a higher order function). A frequent programming practice is to apply a function to the result of another function application. For instance, using the function twice (defined in the previous section):

```
quad x = twice (twice x)
many x = twice (twice (twice (twice x)))
```

In this sort of function definition, the use of bracket pairs is tedious and can lead to errors if a bracket is either misplaced or forgotten. The operator . enables most of the brackets to be replaced:

```
quad x = (twice . twice) x
```

```
many x = (twice . twice . twice . twice) x
```

Not only is this notation easier to read but it also emphasizes the way the functions are combined. The outermost brackets are still necessary because . has a lower precedence than function application. The compose operator is specified by (f . g) x = f (g x), where the source type of the function f must be the same as the result type of the function g.

Function composition provides a further advantage beyond mere "syntactic sugar", in that it allows two functions to be combined and treated as a single function. As shown in Chapter 1, the following intuitive attempt at naming many fails because twice expects a number argument rather than a function translating a number to a number:

```
wrong_many = twice twice twice twice
```

```
type error in definition of wrong_many
cannot unify num->num with num
```

The correct version uses function composition:

```
many :: num -> num
many = twice . twice . twice . twice
```

```
Miranda many 3
48
```

The use of . is not limited to combining several instances of the same function (which itself must have identical source and target types); it can be used to combine any pair of functions that satisfy the specification given above. For example:

```
sqrt_many = sqrt . many
```

```
sqrt_dbl = sqrt . (plus 1) . twice
```

Note that in the final example (plus 1) is a monadic function (it takes just one parameter); the use of plus on its own is inappropriate for composition because it is dyadic.

### Composing operators

If an operator is to be used in a function composition then it must be used in its sectional form. For example:

```
Miranda ((+ 2) . (* 3)) 3
11
```

This rule also applies to ~ and #, which must be treated as prefix operators rather than functions:

```
Miranda ((~) . (< 3)) 4
True
```

```
Miranda ((#) . tl) [1,2,3]
2
```

### Exercise 4.1

Give the types of the following compositions:

- tl . (++ [])
- abs . fst
- code . code
- show . tl

### 4.2.2 Combinatorial functions

The following functions are similar to . in that they facilitate the use of higher order functions. These functions are known as combinators (Diller, 1988; Field and Harrison, 1988; Revesz, 1988; Turner, 1979) and, traditionally, are given single upper case letter names (which is not possible under Miranda naming rules). This text only introduces versions of the combinators B, C and K, which are of general utility. There are many more possible combinators which have mainly theoretical interest and serve as the basis for many implementations of functional languages. For more information the reader is referred to the Bibliography.

### Compose

The B combinator is the prefix equivalent of . and is defined below as the function “compose”:

```
compose = (.) || B combinator
```

The function compose can now be used in a similar way and with the same advantages as its built-in equivalent.

### Swap

The C combinator is known as “swap” and serves to exchange the arguments of a (curried) dyadic function:

```
swap ff x y = ff y x || C combinator
```

Note that the Miranda Standard Environment provides the function converse, which has the same functionality.

### Cancel

The K combinator is known as “cancel” because it always discards the second of its two arguments and returns its first argument:

```
cancel x y = x || K combinator
```

Note that the Miranda Standard Environment provides the function const, which has the same functionality as cancel.

### Exercise 4.2

Theorists claim that all of the combinators (and consequently all functions) can be written in terms of the combinator K (cancel) and the following combinator S (distribute):

```
distribute f g x = f x (g x)
```

Define the combinator identity (which returns its argument unaltered) using only the functions distribute and cancel in the function body. Provide a similar definition for a curried version of snd.

### 4.2.3 Converting uncurried functions to curried form

The user-defined functions presented in the first three chapters of this book have been defined in an uncurried format. This is a sensible format when the functions are intended to be used with all of their arguments, but it is not as flexible as the curried format. If curried versions are required then it would be possible to rewrite each function using curried notation; however, this would involve a lot of programmer effort (and consequently would be prone to programmer error). A more pragmatic approach is to write a function that will generate curried versions of uncurried functions—this function could be written once, then used as and when necessary.

This section presents a function, make_curried, which will convert any uncurried, dyadic function (that is, a function which takes a tuple with two components) to curried format. The programmer can then use this function as a template for further conversion functions as required.

The conversion function make_curried is itself in curried form and takes three parameters. The first parameter represents the uncurried function and the next two parameters represent that function's arguments. All that the function body needs to do is apply the input function to these last two parameters collected into a tuple (since an uncurried function only works on a single argument):

```
make_curried :: ((*,**) -> ***) -> * -> ** -> ***
make_curried ff x y = ff (x,y)
```

Now, given the definition:

```
maxnum :: (num,num)->num
maxnum (x, y) = x, if x > y
= y, otherwise
```

then clearly the application maxnum 1 2 will fail, as the function maxnum expects a number pair. Using make_curried gets around this problem:4

```
make_curried maxnum 2 3
==> maxnum (2, 3)
==> 3
```

Similarly, new curried versions of existing functions can be created with the minimum of programmer effort:

```
newmaxnum = make_curried maxnum
```

The function make_curried is another example of a higher order function because it expects a function as one of its parameters. In general, any function that takes a function as at least one of its parameters or returns a function, as its result is known as a higher order function.

### Exercise 4.3

Explain why make_curried cannot be generalized to work for functions with an arbitrary number of tuple components.

### Exercise 4.4

Write the function make_uncurried which will allow a curried, dyadic function to accept a tuple as its argument.

4. This is an excellent example of the fact that function application associates from the left, to give ((make_curried maxnum) 2) 3 rather than make_curried (maxnum (2, 3)) which would be an error.
