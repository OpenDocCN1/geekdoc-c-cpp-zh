We obtain generalized eigenvectors in X and generalized eigenvalues in w and b by using

```
: geigensystemselect(A, B, range, X=., w=., b=.)

: X

      1             2
+-----------------------------+
1 |  .059442719    .02236068  |
2 |  .04472136   -.067082039  |
3 |  .04472136   .067082039   |
4 |  .059442719   -.02236068  |
+-----------------------------+

: w

      1             2
+---------------------------+
1 |  .02820603   -.170176379  |
+---------------------------+

: b

      1             2
+---------------------------+
1 |  .0141030148   .1701763791  |
+---------------------------+
```

The generalized eigenvalues have absolute values in the half-open interval (0.99, 2.1].

```
: abs(w./b)

      1        2
+-----------------------+
1 |       2        1   |
+-----------------------+
```

# Index selection

geigensystemselect() sorts the finite, generalized eigenvalues using their absolute values, in descending order; placing the infinite, generalized eigenvalues after the finite, generalized eigenvalues. There is no particular order among infinite, generalized eigenvalues.

If we want to compute only generalized eigenvalues whose ranks are index[1] through index[2] in the list of generalized eigenvalues obtained by geigensystemselect(). we can use geigensystemselect().

To compute the first two generalized eigenvalues and generalized eigenvectors in this example, we can specify

```
: index = (1, 2)

: geigensystemselect(A, B, index, X=., w=., b=.)
```

The results are

```
: X

      1             2
+-----------------------------+
1 |  .02981424   -.059628479  |
2 |  .04472136   -.059628479  |
3 |  .059442719   -.02981424   |
4 |  .01490712   -.119256959   |
+-----------------------------+
```