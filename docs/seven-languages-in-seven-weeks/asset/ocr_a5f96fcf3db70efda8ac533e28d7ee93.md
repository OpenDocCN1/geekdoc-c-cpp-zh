So, we built a tuple of the two items. You can also zip lists together, like this:

```
Prelude> zip ["kirk", "spock"] ["enterprise", "reliant"]
[("kirk","enterprise"),("spock","reliant")]
```

It combines the nth elements of each of the lists into a tuple.

So far, the features you've seen in Haskell have been remarkably similar to those covered in other languages. Now, we'll start working with some more advanced constructs. We'll look at advanced lists including ranges and list comprehensions.

# Generating Lists

We've already looked at a few ways to process lists with recursion. In this section, we'll look at a few options for generating new lists. In particular, we'll look at recursion, ranges, and list comprehensions.

# Recursion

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