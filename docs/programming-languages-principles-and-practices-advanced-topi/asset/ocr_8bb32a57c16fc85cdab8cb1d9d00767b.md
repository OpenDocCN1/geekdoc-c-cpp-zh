(continued)

```
(4) int *y;
(5) int z;
(6) x = (int **) malloc(sizeof(int *));
(7) y = (int *) malloc(sizeof(int));
(8) z = 1;
(9) *y = 2;
(10) *x = y;
(11) **x = z;
(12) printf("%d\n", *y);
(13) z = 3;
(14) printf("%d\n", *y);
(15) **x = 4;
(16) printf("%d\n", z);
(17) return 0;
(18) )
```

7.27 Explain the reason for the two calls to malloc (lines 6 and 7) in the previous exercise. What would happen if line 6 were left out? Line 7?

7.28 Repeat Exercise 7.26 for the following code:

```
(1) #include <stdio.h>
(2) main()
(3) { int **x;
(4) int *y;
(5) int z;
(6) x = &y;
(7) y = &z;
(8) z = 1;
(9) *y = 2;
(10) **x = y;
(11) **x = z;
(12) printf("%d\n", *y);
(13) z = 3;
(14) printf("%d\n", *y);
(15) **x = 4;
(16) printf("%d\n", z);
(17) return 0;
(18) }
```

7.29 A single-assignment variable is a variable whose value can be computed at any point but that can be assigned to only once, so that it must remain constant once it is computed. Discuss the usefulness of this generalization of the idea of constant compared to constant declarations in C, C++, Java, or Ada. How does this concept relate to that of a dynamic constant, as discussed in Section 7.6?