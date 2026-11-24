A hand evaluation reveals:

```
printdots 3
==> "." ++ (printdots (3 - 1))
==> "." ++ (printdots 2)
==> "." ++ ("." ++ (printdots (2 - 1)))
==> "." ++ ("." ++ (printdots 1))
==> "." ++ ("." ++ ("." ++ (printdots (1 - 1))))
==> "." ++ ("." ++ ("." ++ (printdots 0)))
==> "." ++ ("." ++ ("." ++ ("")))
==> "." ++ ("." ++ ".")
==> "." ++ "."
==> ".."
==> "."...
```

This hand evaluation illustrates the appropriateness of the name stack recursion; the arguments of all the calculations being stacked (rather like a stack of playing cards) until the terminating pattern is met.

# Exercise 2.6

Define a recursive function to add up all the integers from 1 to a given upper limit.

# 2.7.2 Accumulative recursive functions

An alternative style of recursive function is now shown. The following example plus exploits the fact that two positive numbers can be added, by successively incrementing one of them and decrementing the other until it reaches zero.

```
plus :: (num,num) -> num
plus (x,0) = x
plus (x,y) = plus (x + 1, y - 1)
```

Hand evaluating the application of plus to the tuple (2,3) gives:

```
plus (2, 3)
==> plus (2 + 1, 3 - 1)
==> plus (2 + 1, 2)
==> plus (2 + 1 + 1, 2 - 1)
==> plus (2 + 1 + 1, 1)
==> plus (2 + 1 + 1 + 1, 1 - 1)
==> plus (2 + 1 + 1 + 1, 0)
==> 2 + 1 + 1 + 1
==> 5
```