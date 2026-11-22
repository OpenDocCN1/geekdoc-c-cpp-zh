# FIGURE 9.2 Recursive Function Multiply

```
/*
 * Performs integer multiplication using + operator.
 * Pre: m and n are defined and n > 0
 * Post: returns m * n
 */
int multiply(int m, int n)
{
   int ans;
   if (n == 1)
      ans = m; /* simple case */
   else
      ans = m + multiply(m, n - 1); /* recursive step */
   return (ans);
}
```

executes, splitting the original problem into the two simpler problems:

+   - multiply m by n-1
+   - add m to the result

The first of these problems is solved by calling multiply again with n-1 as its second argument. If the new second argument is greater than 1, there will be additional calls to function multiply.

At first, it may seem odd that we must rely on the function multiply before we have even finished writing it! However, this approach is the key to developing recursive algorithms. In order to solve a problem recursively, first we must trust our function to solve a simpler version of the problem. Then we build the solution to the whole problem on the result from the simpler version.

For now, you will have to take our word that function multiply performs as desired. We will see how to trace the execution of a recursive function in the next section.

One group of problems for which recursive solutions seem very natural are problems involving varying-length lists. Since a string is a varying-length list of characters, this chapter contains numerous examples of recursive functions that process strings.