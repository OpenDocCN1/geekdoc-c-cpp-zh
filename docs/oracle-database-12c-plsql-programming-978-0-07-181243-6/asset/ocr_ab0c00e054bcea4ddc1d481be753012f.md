Solving factorial results is a classic problem for linear recursion. The following function returns the factorial value for any number:

```
```sql
SQL> CREATE OR REPLACE FUNCTION factorial
2   ( n BINARY_DOUBLE ) RETURN BINARY_DOUBLE IS
3   BEGIN
4   IF n < 1 THEN
5   RETURN 1;
6   ELSE
7   RETURN n * factorial(n - 1);
8   END IF;
9   END factorial;
10 /
```
```

The base case is met when the IF statement resolves as true. The recursive case makes only a single call to the same function. Potentially, the recursive case can call many times until it also returns the base case value of 1. Then, it works its way back up the tree of recursive calls until an answer is found by the first call.

Fibonacci numbers are more complex to derive because they require two recursive calls for each level of recursion. A recursive program is nonlinear when it makes two or more calls that are separated by an operator. These are nonlinear for two reasons:

+   - Mathematical operators have a lower order of precedence than function calls. That means functions are always called first, before other operators perform their respective functions.

+   - Each recursive call may spawn zero or two recursive function calls. A linear recursion calls one copy at each level of the recursion, and a nonlinear recursion calls more than one copy at any level of recursion.

The following Fibonacci function maintains title case in the database thanks to the quoted identifier, which is a specialized delimiter (check Table 4-1 for delimiter details). After all, credit should be given to a great mathematician!

```
```sql
SQL> CREATE OR REPLACE FUNCTION "Fibonacci"
2   ( n BINARY_DOUBLE ) RETURN BINARY_DOUBLE IS
3   BEGIN
4   /* Set the base case. */
5   IF n < 2 THEN
6   RETURN n;
7   ELSE
8   RETURN fibonacci(n - 2) + fibonacci(n - 1);
9   END IF;
10 END "Fibonacci";
11 /
```
```

Lines 6 and 8 have RETURN statements. This really is suboptimal as a coding practice because there should only be one RETURN statement in any function. The alternative to this design would be to add a local variable to the function and then assign the results from the base or alternate case to that local variable.