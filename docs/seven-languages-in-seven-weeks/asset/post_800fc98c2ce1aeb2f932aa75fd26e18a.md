
for Java containers, including Java collections, arrays, and strings. In general, if it supports the functions first, rest, and cons, you can wrap it in a sequence.

Earlier, when you were working with vectors, Clojure sometimes responded with a list in the console like this:

```
user=> [1 2 3]
[1 2 3]
user=> (rest [1 2 3])
(2 3)
```

Notice that we started with a vector. The result is not a list. repl actually responded with a sequence. That means we can treat all collections in a generic way. Let's look at the common sequence library. It's too rich and powerful to cover entirely in one section of a chapter, but I'll try to give you a flavor of what's available. I'm going to cover sequence functions that change, test, and create sequences, but I'm going to touch on them only briefly.

## Tests

When you want to test a sequence, you will use a function called a *predicate*. These take a test function and a sequence and return a boolean. every? returns true if the test function is true for all items in the sequence:

```
user=> (every? number? [1 2 3 :four])
false
```

So, one of the items is not a number. some is true if the test is true for any of the items in the sequence:

```
(some nil? [1 2 nil])
true
```

One of the items is nil. not-every? and not-any? are the inverses:

```
user=> (not-every? odd? [1 3 5])
false
user=> (not-any? number? [:one :two :three])
true
```

These behave exactly as you would expect. Let's shift to functions that change sequences.

More precisely, some returns the first value that is not nil or false. For example, (some first [[1]]) returns 1.

## Changing a Sequence

The sequence library has a number of functions that transform sequences in various ways. You've already seen filter. To grab only the words with a length greater than four, use this:

```
user=> (def words ["luke" "chewie" "han" "lando"])
#'user/words
user=> (filter (fn [word] (> (count word) 4)) words)
("chewie" "lando")
```

And you've already seen map, which calls a function on all the items in a collection and returns the results. You can build a sequence of squares of all items in a vector:

```
user=> (map (fn [x] (* x x)) [1 2 3 5])
(1 4 9 25)
```

The list comprehension combines maps and filters, as you saw in Erlang and Scala. Recall that a list comprehension combines multiple lists and filters, taking the possible combinations of the lists and applying the filters. First, let's take a simple case. We have a couple of lists, colors and toys:

```
user=> (def colors ["red" "blue"])
#'user/colors
user=> (def toys ["block" "car"])
#'user/toys
```

We can apply a function to all the colors with a list comprehension, similar to the way a map works:

```
user=> (for [x colors] (str "I like " x))
("I like red" "I like blue")
```

[x colors] binds x to an element from the colors list. (str "I like " x) is an arbitrary function that's applied to every x from colors. It gets more interesting when you bind for more than one list:

```
user=> (for [x colors, y toys] (str "I like " x " " y "s))
("I like red blocks" "I like red cars"
 "I like blue blocks" "I like blue cars")
```

The comprehension created every possible combination from the two lists. We can also apply a filter with the :when keyword in the bindings:

```
user=> (defn small-word? [w] (< (count w) 4))
#'user/small-word?
user=> (for [x colors, y toys, :when (small-word? y)]
         (str "I like " x " " y "s))
("I like red cars" "I like blue cars")
```

We wrote a filter called small-word?. Any word that is less than four characters is small. We applied the small-word? filter to y with :when (small-word? y). We got all possibilities of (x, y), where x is a member of colors, y is a member of toys, and the size of y is less than four characters. The code is dense but expressive. That's an ideal combination. Let's move on.

You've seen foldl, foldleft, and inject in Erlang, Scala, and Ruby. In Lisp, the equivalent is reduce. To compute a quick total or factorial, use this:

```
user=> (reduce + [1 2 3 4])
10
user=> (reduce * [1 2 3 4 5])
120
```

You can sort a list:

```
user=> (sort [3 1 2 4])
(1 2 3 4)
```

and sort on the result of a function:

```
user=> (defn abs [x] (if (< x 0) (- x) x))
#'user/abs
user=> (sort-by abs [-1 -4 3 2])
(-1 2 3 -4)
```

We define a function called abs to compute an absolute value and then use that function in our sort. These are some of the most important sequence transformation functions in Clojure. Next, we'll move on to functions that create sequences, but to do that, you're going to have to get a little lazier.

## Lazy Evaluation

In mathematics, infinite sequences of numbers are often easier to describe. In functional languages, you'd often like to have the same benefits, but you can't actually compute an infinite sequence. The answer is lazy evaluation. Using this strategy, Clojure's sequence library computes values only when they are actually consumed. In fact, most sequences are lazy. Let's walk through creating some finite sequences and move into lazy sequences.

## Finite Sequences with range

Unlike Ruby, Clojure supports ranges as functions. A range creates a sequence:

```
user=> (range 1 10)
(1 2 3 4 5 6 7 8 9)
```

Note that the upper bound is not inclusive. The sequence did not include 10. You can specify any increment:

```
user=> (range 1 10 3)
(1 4 7)
```

You don't have to specify the lower bound if there is no increment:

```
user=> (range 10)
(0 1 2 3 4 5 6 7 8 9)
```

Zero is the default lower bound. The sequences created with range are finite. What if you wanted to create a sequence with no upper bound? That would be an infinite sequence. Let's find out how.

## Infinite Sequences and take

Let's start with the most basic of infinite sequences, an infinite sequence of one repeated element. We can specify (repeat 1). If you try it in the repl, you'll get 1s until you kill the process. Clearly, we need some way to grab only a finite subset. That function is take:

```
user=> (take 3 (repeat "Use the Force, Luke"))
("Use the Force, Luke" "Use the Force, Luke" "Use the Force, Luke")
```

So, we created an infinite sequence of the repeated string "Use the Force, Luke", and then we took the first three. You can also repeat the elements in a list with cycle:

```
user=> (take 5 (cycle [:lather :rinse :repeat]))
(:lather :rinse :repeat :lather :rinse)
```

We're taking the first five elements of the cycle from the vector [:lather :rinse :repeat]. Fair enough. We can drop the first few elements of a sequence as well:

```
user=> (take 5 (drop 2 (cycle [:lather :rinse :repeat])))
(:repeat :lather :rinse :repeat :lather)
```

Working from the inside out, we again build a cycle, drop the first two, and take the first five after that. But you don't have to work inside out. You can use the new left-to-right operator (>>) to apply each function to a result:

```
user=> (->> [:lather :rinse :repeat] (cycle) (drop 2) (take 5))
(:repeat :lather :rinse :repeat :lather)
```

So, we take a vector, build a sequence with cycle, drop 2, and then take 5. Sometimes, left-to-right code is easier to read. What if you wanted to add some kind of separator between words? You'd use interpose:

```
user=> (take 5 (interpose :and (cycle [:lather :rinse :repeat])))
(:lather :and :rinse :and :repeat)
```

We're taking the keyword :and and placing it between all the elements of an infinite sequence. Think of this function like a generalized version of Ruby's join. What if you wanted an interpose that took interposing members from a sequence? That's interleave:

```
user=> (take 20 (interleave (cycle (range 2)) (cycle (range 3))))
(0 0 1 1 0 2 0 1 1 2 0 0 1 1 0 2 1 0)
```

We're interleaving two infinite sequences, (cycle (range 2)) and (cycle (range 3)). Then, we take the first 20. As you read the result, even numbers are (0 1 0 1 0 1 0 1), and odd numbers are (0 1 2 0 1 2 0 1 2 0). Beautiful.

The iterate function provides another way of creating sequences. Check out these examples:

```
user=> (take 5 (iterate inc 1))
(1 2 3 4 5)
user=> (take 5 (iterate dec 0))
(0 -1 -2 -3 -4)
```

iterate takes a function and a starting value. iterate then applies the function to the starting value, and then successive return values repeatedly. In these two examples, we called inc and dec.

Here's an example that calculates consecutive pairs in the Fibonacci sequence. Remember, each number of a sequence is the sum of the last two. Given a pair, [a,b], we can generate the next with [b, a + b]. We can generate an anonymous function to generate one pair, given the previous value, like this:

```
user=> (defn fib-pair [[a b]] [b (+ a b)])
#'user/fib-pair
user=> (fib-pair [3 5])
[5 8]
```

Next, we'll use iterate to build an infinite sequence. Don't execute this yet:

```
(iterate fib-pair [1 1])
```

We'll use map to grab the first element from all of those pairs:

```
(map first
(iterate fib-pair [1 1]))
```

That's an infinite sequence. Now, we can take the first 5:
