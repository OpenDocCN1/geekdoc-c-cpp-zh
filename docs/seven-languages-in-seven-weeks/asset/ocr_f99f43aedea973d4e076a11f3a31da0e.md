```
fibNthPair :: Integer -> (Integer, Integer)
fibNthPair 1 = (1, 1)
fibNthPair n = fibNextPair (fibNthPair (n - 1))

fib :: Integer -> Integer
fib = fst . fibNthPair
```

Said another way, we take the first element of the nth tuple. And we're done. With a little work we do for tuples, let's solve a few problems with lists.

# Traversing Lists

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
[('kirk','spock')]
```