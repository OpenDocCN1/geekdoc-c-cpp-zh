Now, we'll take a break to put into practice what you've learned so far.

# Day 1 Self-Study

Clojure is a new language, but you'll still find a surprisingly active, and growing, community. They were among the best that I found as I researched this book.

Find:

+   - Examples using Clojure sequences

+   - The formal definition of a Clojure function

+   - A script for quickly invoking the repl in your environment

Do:

+   - Implement a function called (big st n) that returns true if a string st is longer than n characters.

+   - Write a function called (collection-type col) that returns ::list, :map, or :vector based on the type of collection col.

# 7.3 Day 2: Yoda and the Force

As a Jedi master, Yoda trained apprentices to use and understand the Force, the unifying presence between all living things. In this section, we get to the concepts fundamental to Clojure. We'll talk about sequences, the abstraction layer that unifies all Clojure collections and ties them to Java collections. We'll also look at lazy evaluation, the just-in-time strategy that computes sequence members only when you need them. And then we'll look at that mystical language feature that is the Force for all Lisps, the macro.

# Recursion with loop and recur

As you've learned in other languages in this book, functional languages depend on recursion rather than iteration. Here's a recursive program to evaluate the size of a vector:

```
```clojure
(defn size [v]
  (if (empty? v)
    0
    (inc (size (rest v)))))
```
```

```
(size [1 2 3])
```

It's not hard to understand. The size of an empty list is zero: the size of another list is one more than the size of the tail. We've seen similar solutions for other languages throughout this book.