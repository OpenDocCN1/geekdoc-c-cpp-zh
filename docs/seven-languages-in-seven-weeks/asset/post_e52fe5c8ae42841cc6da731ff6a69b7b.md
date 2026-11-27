
fibNthPair :: Integer -> (Integer, Integer)
fibNthPair 1 = (1, 1)
fibNthPair n = fibNextPair (fibNthPair (n - 1))

fib :: Integer -> Integer
fib = fst . fibNthPair

Said another way, we take the first element of the nth tuple. And we're done. With a little work we do for tuples, let's solve a few problems with lists.

## Traversing Lists

You've seen lists in many different languages. I'm not going to fully rehash them, but I will go over a basic recursion example and then introduce a few functions you haven't seen yet. Breaking a list into the head and tail can work in any binding, like a let statement or a pattern match:

```
let (h:t) = [1, 2, 3, 4]
*Main> h
1
*Main> t
[2,3,4]
```

We're binding the list [1,2,3,4] to (h:t). Think of this construct as the various head|tail constructs you've seen in Prolog, Erlang, and Scala. With this tool, we can do a few simple recursive definitions. Here are size and prod functions for a list:

```
Download haskell/lists.hs
module Main where
    size [] = 0
    size (h:t) = 1 + size t

    prod [] = 1
    prod (h:t) = h * prod t
```

I'm going to use Haskell's type inference to handle the types of these functions, but the intention is clear. The size of a list is 1 + the size of a tail.

```
Prelude> :load lists.hs
[1 of 1] Compiling Main
( lists.hs, interpreted )
Ok, modules loaded: Main.
*Main> size "Fascinating."
12
```

zip is a powerful way to combine lists. Here's the function in action:

```
*Main> zip ["kirk"] ["spock"]
[("kirk","spock")]
```

So, we built a tuple of the two items. You can also zip lists together, like this:

```
Prelude> zip ["kirk", "spock"] ["enterprise", "reliant"]
[("kirk","enterprise"),("spock","reliant")]
```

It combines the nth elements of each of the lists into a tuple.

So far, the features you've seen in Haskell have been remarkably similar to those covered in other languages. Now, we'll start working with some more advanced constructs. We'll look at advanced lists including ranges and list comprehensions.

## Generating Lists

We've already looked at a few ways to process lists with recursion. In this section, we'll look at a few options for generating new lists. In particular, we'll look at recursion, ranges, and list comprehensions.

## Recursion

The most basic building block for list construction is the : operator, which combines a head and tail to make a list. You've seen the operator in reverse used in pattern matching as we call a recursive function. Here's : on the left side of a let:

```
Prelude> let h:t = [1, 2, 3]
Prelude> h
1
Prelude> t
[2,3]
```

We can also use : to do construction, instead of deconstruction.

Here's how that might look:

```
Prelude> 1:[2, 3]
[1,2,3]
```

Remember, lists are homogeneous. You can't add a list to a list of integers, for example:

```
Prelude> [1]:[2, 3]
<interactive>:1:8:
    No instance for (Num [t])
    arising from the literal `3' at <interactive>:1:8
```

You could, however, add a list to a list of lists or even an empty list:

```
Prelude> [1]:[[2], [3, 4]]
[[1],[2],[3,4]]
Prelude> [1]:[]
[[1]]
```

Here's list construction in action. Let's say we wanted to create a function that returns the even numbers from a list. One way to write that function is with list construction:

```
Download haskell/all_even.hs
module Main where
allEven :: [Integer] -> [Integer]
allEven [] = []
allEven (h:t) = if even h then h:allEven t else allEven t
```

Our function takes a list of integers and returns a list of even integers. allEven for an empty list is an empty list. If there is a list, if the head is even, we add the head to allEven applied to the tail. If the head is odd, we discard it by applying allEven to the tail. No problem. Let's look at some other ways to build lists.

## Ranges and Composition

As with Ruby and Scala, Haskell includes first-class ranges and some syntactic sugar to support them. Haskell provides a simple form, consisting of the end points of a range:

```
Prelude> [1..2]
[1,2]
Prelude> [1..4]
[1,2,3,4]
```

You specify the endpoints, and Haskell computes the range. The default increment is 1. What if Haskell can't reach the endpoint with the default increment?

```
Prelude> [10..4]
[]
```

You'll get an empty list. You can specify an increment by specifying the next item in the list:

```
Prelude> [10, 8 .. 4]
[10,8,6,4]
```

You can also work in fractional numbers:

```
Prelude> [10, 9.5 .. 4]
[10.0,9.5,9.0,8.5,8.0,7.5,7.0,6.5,6.0,5.5,5.0,4.5,4.0]
```

Ranges are syntactic sugar for creating sequences. The sequences need not be bound. As with Clojure, you can take some of the elements of a sequence:

```
Prelude> take 5 [ 1 .. ]
[1,2,3,4,5]
Prelude> take 5 [0, 2 .. ]
[0,2,4,6,8]
```

We'll talk more about lazy sequence in day 2. For now, let's look at another way to automatically generate lists, the list comprehension.

## List Comprehensions

We first looked at list comprehensions in the Erlang chapter. In Haskell, a list comprehension works the same way. On the left side, you'll see an expression. On the right side, you'll see generators and filters, just as you did with Erlang. Let's look at a few examples. To double all items in a list, we do this:

```
Prelude> [ x * 2 | x <- [1, 2, 3]]
[2,4,6]
```

In English, the list comprehension means "Collect x*2 where x is taken from the list [1, 2, 3]."

As with Erlang, we can also use pattern matching within our list comprehensions. Say we had a list of points representing a polygon and wanted to flip the polygon diagonally. We could just transpose x and y, like this:

```
Prelude> [ (y, x) | (x, y) <- [(1, 2), (2, 3), (3, 1)]]
[(2,1),(3,2),(1,3)]
```

Or, to flip the polygon horizontally, we could subtract x from 4, like this:

```
Prelude> [ (4 - x, y) | (x, y) <- [(1, 2), (2, 3), (3, 1)]]
[(3,2),(2,3),(1,1)]
```

We can also compute combinations. Let's say we wanted to find all of the possible landing parties of two taken from a crew of Kirk, Spock, or McCoy:

```
Prelude> let crew = ["Kirk", "Spock", "McCoy"]
Prelude> [(a, b) | a <- crew, b <- crew]
[("Kirk","Kirk"),("Kirk","Spock"),("Kirk","McCoy"),
("Spock","Kirk"),("Spock","Spock"),("Spock","McCoy"),
("McCoy","Kirk"),("McCoy","Spock"),("McCoy","McCoy")]
```

That composition almost worked but did not remove duplicates. We can add conditions to filter the list comprehension like this:

```
Prelude> [(a, b) | a <- crew, b <- crew, a /= b]
[("Kirk","Spock"),("Kirk","McCoy"),("Spock","Kirk"),
("Spock","McCoy"),("McCoy","Kirk"),("McCoy","Spock")]
```

That is a little better, but order doesn't matter. We can do a little better by including only the options that appear in sorted order, discarding the rest:

```
Prelude> [(a, b) | a <- crew, b <- crew, a < b]
[("Kirk","Spock"),("Kirk","McCoy"),("McCoy","Spock")]
```

With a short, simple list comprehension, we have the answer. List comprehensions are a great tool for rapidly building and transforming lists.

## An Interview with Philip Wadler

Now that you've seen some of the core features of Haskell, let's see what someone from the committee that designed Haskell has to say. A theoretical computer science professor at the University of Edinburgh, Philip Wadler is an active contributor of not only Haskell but also Java and XQuery. Previously, he worked or studied at Avaya Labs, Bell Labs, Glasgow, Chalmers, Oxford, CMU, Xerox Parc, and Stanford.

Bruce Tate: Why did your team create Haskell?

Philip Wadler: In the late 1980s there were a large number of different groups creating designs and implementations of functional languages, and we realized we would be stronger working together than apart. The original goals were not modest: we wanted the language to be a foundation for research, suitable for teaching, and up to industrial uses. The entire history is covered in detail in a paper we wrote for the History of Programming Languages conference, which you can find on the Web.

Bruce Tate: What are the things you like about it the most?

Philip Wadler: I really enjoy programming with list comprehensions. It's nice to see that they've finally made their way into other languages, like Python.

Type classes provide a simple form of generic programming. You define a data type, and just by adding one keyword, derived, you can get routines to compare values, to convert values to and from strings, and so on. I find that very convenient and miss it when I'm using other languages.

Any good programming language really becomes a means of extending itself to embed other programming languages specialized to the task at hand. Haskell is particularly good as a tool for embedding other languages. Laziness, lambda expressions, monad and arrow notation, type classes, the expressive type system, and template Haskell all support extending the language in various ways.
