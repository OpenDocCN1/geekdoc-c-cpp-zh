# FIGURE 9.9 Recursive Function multiply with Print Statements to Create Trace and Output from multiply(8, 3)

```
1.
2. /*
3.  *** Includes calls to printf to trace execution ***
4.  * Performs integer multiplication using + operator.
5.  * Pre: m and n are defined and n > 0
6.  * Post: returns m * n
7.  */
8. int
9. multiply(int m, int n)
10. {
11.    int ans;
12.    printf("Entering multiply with m = %d, n = %d\n", m, n);
13.
14.    if (n == 1)
15.       ans = m; /* simple case */
16.    else
17.       ans = m + multiply(m, n - 1); /* recursive step */
18.    printf("multiply(%d, %d) returning %d\n", m, n, ans);
19.
20.    return (ans);
21. }
22. Entering multiply with m = 8, n = 3
23. Entering multiply with m = 8, n = 2
24. Entering multiply with m = 8, n = 1
25. multiply(8, 1) returning 8
26. multiply(8, 2) returning 16
27. multiply(8, 3) returning 24
```

# EXERCISES FOR SECTION 9.2

# Self-Check

+   1. Trace the contents of stack representations of m, n, and ans for the evaluation of multiply(6, 3) whose activation frames are shown in Fig. 9.5.

+   2. Draw activation frames showing the evaluation of count( 'B', "BOB" ), assuming that count is defined as shown in Fig. 9.4.