In practice, the first represents a matrix consisting of a vector of vectors^9. The memory space is reserved with calloc, as shown in Listing 18.6. The variables n and m represent, respectively, the number of equations and the number of unknowns. This technique overcomes the problems related to the use of multidimensional static arrays (Section 6.5) and allows us to write completely general functions.

Once the initial tableau is given, it is easy to write the algorithm, consisting of just four steps.

+   (1) A possible basis is determined.
+   (2) The value of s is determined by identifying the minimum cost coefficient. If this coefficient is positive, the optimization is concluded, otherwise the value r is determined by identifying the equation with minimum ratio b_i/a_{is}.
+   (3) The variable with index s is eliminated from the equations with index different from r.

If we define appropriate functions for each of these steps, the algorithm simply consists of the few following lines:

```
```c
do {
    s = minC(tableau[n], m);
    if (s > 0) {
        r = maxC(tableau, n, s);
        removeVariable(tableau, n, m, r, s);
    }
} while (s >= 0);
```
```

Let us discuss how these functions work. The function minC receives in input the last row of the tableau (a pointer to a double array), containing the cost coefficients. It returns the index of the coefficient with lowest value. This is an extremely simple function we do not discuss in detail. The same goes for maxC which receives the entire tableau in input, because it determines the maximum value of x_p by iterating on the equations (columns). The “core” of the program is the function removeVariable, that eliminates the variable indicated by the indexes r and s from the equations with index different from r, as in Listing 18.7. The first operation consists in copying the coefficients a_ij into the coefficients a'_ij, represented by the variable ap. On line 3 enough memory space to contain all the tableau is reserved. Next, the function copyTableau on line 4 is called, which actually copies all elements of a in ap. With the statement on line 8, the transformation (18.9) is applied to all rows with index different from