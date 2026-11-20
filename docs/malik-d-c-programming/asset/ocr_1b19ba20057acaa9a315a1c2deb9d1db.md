# EXAMPLE 5-12

You can count backward using a `for` loop if the `for` loop control expressions are set correctly.

For example, consider the following `for` loop:

```
for (i = 10; i >= 1; i--)
    cout << " " << i;
cout << endl;
```

The output is:

10 9 8 7 6 5 4 3 2 1

In this `for` loop, the variable `i` is initialized to 10. After each iteration of the loop, `i` is decremented by 1. The loop continues to execute as long as `i >= 1`.

# EXAMPLE 5-13

You can increment (or decrement) the loop control variable by any fixed number. In the following `for` loop, the variable is initialized to 1; at the end of the `for` loop, `i` is incremented by 2. This `for` loop outputs the first 10 positive odd integers.

```
for (i = 1; i <= 20; i = i + 2)
    cout << " " << i;
cout << endl;
```

The output is:

1 3 5 7 9 11 13 15 17 19

# EXAMPLE 5-14

Suppose that `i` is an `int` variable.

+   1. Consider the following `for` loop:

```
for (i = 10; i <= 9; i++)
    cout << i << " ";
cout << endl;
```

In this `for` loop, the initial statement sets `i` to 10. Because initially the loop condition (`i <= 9`) is `false`, nothing happens.