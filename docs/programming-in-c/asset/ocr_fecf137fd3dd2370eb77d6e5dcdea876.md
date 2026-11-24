This is false and hence no action will be taken

```
x < a [j]
```

true and hence j = j - 1 = 1.
x < a [1] is true and hence j = 0
x, i.e., a [0] is not less than a [0]. Hence, it comes out of the while
Now, i = 1, j = 0.

Therefore, the if condition is not satisfied.

Now, since i = 1 is not less than j = 0, the do while terminates.

Now, we have i = 1, j = 0
L = 0, R = 5
L is not less than j.
But i is less than R.
Hence, the sort function is called with sort (i, R), i.e., sort (1, 5).

If you notice in the first iteration, a[0] got the least element in it. That is why we are skipping a[0] and sorting the rest.

Let us now look at what happens in the second major iteration.

# Iteration 2

L = 1, R = 5
i = 1, j = 5
(L + R) / 2 + 1 = 4
x = a [4] = 90

+   2.1 (a) While a [j] < x
+   a[1] = 20 and hence it is less than x.
+   Therefore i = 2.
+   a [2] = 70 which is less than x
+   Therefore, i = 3.
+   a[3] = 40 and less than x
+   Hence, i = 4
+   Now it stops.

+   2.1 (b) While x < a [j]
+   j = 5
+   a [5] = 30
+   x is not less than 30 and hence no action.

+   2.1 (c) i <= j is true
+   Hence, a [i] and a [j] are exchanged.
+   Hence, a [4] = 30