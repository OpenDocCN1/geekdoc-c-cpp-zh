```
do
{
    while (a [i] < x) i++;
    while (x < a [j]) j--;
    if (i <= j) { temp = a [i] ;
    a [i] = a[j] ;
    a [j] = temp.
    i = i + 1
    j = j - 1
    } while (i < j) ;
    if (L < j) sort (L, j) ;else
    if (i < R) sort (i, R) ;
    } else sorting completed
```

Sort is called again with different parameters at the last 2 steps, and is therefore called recursively. Hence, it is called Recursive Quick Sort.

Let us consider an example to understand the algorithm

Let the array to be sorted be called a and let it be declared as follows:

```
a [] = { 40 20 70 10 90 30 };
```

# Iteration 1

L = 0
R = 5
Therefore i = 0, j = 5
(L + R) / 2 + 1 = (0 + 5) / 2 + 1 = 3.
Therefore x = a (3) = 10
Now the do while is approached.

We execute the following:

+   1.1 (a) While a [i] < x, +++;
+   Now a [j] = a[0] = 40
+   Hence, no action is taken, and therefore i = 0.

+   1.1 (b) The next statement is
+   while (x < a [j]) j--;
+   a [j] = a[5] = 30
+   x is less than a [j] and hence j is decremented to 4.

Now again, x < a [j] is checked. Since x is less than a [j], j becomes 3.
Now no further action is taken since x is not less than a [3]. Therefore, j = 3.

+   1.1 (c) Now i <= j is checked in the if statement
+   i is less than j. Therefore a [i] and a [j] are exchanged. Now a [0] = 10, a [3] = 40.
+   i = i + 1 = 1, j = j - 1 = 2. The changed array is :
+   a [ ] = 10 20 70 40 90 30.
+   i = 1, j = 2.

Since i is not greater than j, the do while will repeat.

+   1.2 (a) x = 10, i = 1, j = 2
+   a [i] < x