This predicate requires the first parameter to be fully instantiated. The first clause says that the factorial of 1 is 1. (The final cut is not logically necessary, but is there for efficiency: if we know that X := 1, there is no point in trying the second clause to see if X > 1.) The second clause says how to compute the factorial of any number greater than 1. Here is the fact predicate at work:

```
?- fact(5, X).
X = 120.

?- fact(20, X).
X = 2432902008176640000.

?- fact(-2, X).
false.
```

The factorial for negative numbers or for zero was not defined, so the goal fact(-2, X) fails.

# 22.3 Problem Space Search

Although Prolog can handle numeric computation, it does not really shine on such problems. As seen in Chapter 19, Prolog is particularly well suited to problems that involve searching in a logically defined space of possible solutions. This section will look at some more problems of that kind.

# The Knapsack Problem

Imagine that you are packing for a camping trip. You go to your pantry and find that it contains the following items:

| Item | Weight in Kilograms | Calories |
|---|---|---|
| bread | 4 | 9,200 |
| pasta | 2 | 4,600 |
| peanut butter | 1 | 6,700 |
| baby food | 3 | 6,900 |

Your knapsack for food can hold 4 kilograms. The items cannot be divided; each is packaged so that you must bring it all or bring none of it. Which items should you bring to maximize the number of calories you are carrying?

This is an instance of the knapsack problem, a famous and famously difficult allocation problem. Greedy methods do not work on the knapsack problem. For