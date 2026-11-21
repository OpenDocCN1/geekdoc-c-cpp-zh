# »TWO TRUTHS AND A LIE: ACCUMULATING TOTALS

+   1. When totals are accumulated, it is added to a variable that represents the total.
+   2. A variable used to hold a total must be set to 0 before it is used to accumulate a total.
+   3. The C++ compiler will not allow you to accumulate totals in an uninitialized variable.

This answer is false. When totals are accumulated, any value might be added to a variable that represents the total. For example, if you total scores in ten events, then a score is added to a total variable on each run through a loop. Totals are not always accumulating totals; they are counters. If you use a counter as a total, then a variable on each run through a loop.

# IMPROVING LOOP PERFORMANCE

Whether you decide to use a while, for, or do-while loop in an application, you can improve loop performance by making sure the loop does not include unnecessary operations or statements. For example, suppose a loop should execute while x is less than the sum of two integers, a and b. The loop could be written as:

```
while (x < a + b)
// loop body
```

If this loop executes 1000 times, then the expression a + b is calculated 1000 times. Instead, if you use the following code, the results are the same, but the arithmetic is performed only once:

```
int sum = a + b;
while (x < sum)
// loop body
```

Of course, if a or b is altered in the loop body, then a new sum must be calculated with every loop iteration. However, if the sum of a and b is fixed prior to the start of the loop, then writing the code the second way is far more efficient.

As another example, suppose you need a temporary variable within a loop to use for some calculation. The loop could be written as follows:

```
while x < LIMIT)
{
    int tempTotal = a + b;
    // more statements here
}
```

When you declare a variable like tempTotal within a loop, it exists only for the duration of the loop; that is, it exists only until the loop's closing brace. Each time the loop