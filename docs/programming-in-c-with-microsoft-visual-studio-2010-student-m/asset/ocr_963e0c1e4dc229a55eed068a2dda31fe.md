# Task 2: Implement Stein's algorithm

+   1. Open the GCDAlgorithms.cs file:
+   * In Solution Explorer, double-click GCDAlgorithms.cs.

+   2. At the end of the GCDAlgorithms class, remove the TODO comment and declare a public static method called FindGCDStein. The method should accept two integer parameters called u and v, and return an integer value. Your code should resemble the following code example.

```
...
static class GCDAlgorithms
{
    ...
    public static int FindGCDStein(int u, int v)
    {
    }
    ...
}
```

+   3. In the FindGCDStein method, add the code in the following code example, which calculates and returns the GCD of the values that are specified by the parameters u and v by using Stein's algorithm. You can either type this code manually, or use the Mod03Stein code snippet.

> Note: For the purposes of this exercise, it is not necessary for you to understand this code. However, if you have time, you may like to compare this method to the algorithm that is described in the exercise scenario. Note that this code uses the left-shift (<<) and right-shift (>>) operators to perform fast multiplication and division by 2. If you left-shift an integer value by one place, the result is the same as multiplying the integer value by 2. Similarly, if you right-shift an integer value by one place, the result is the same as dividing the integer value by 2. In addition, the | operator performs a bitwise OR operation between two integer values. Consequently, if either u or v are zero, the expression u | v is a fast way of returning the value of whichever variable is non-zero, or zero if both are zero. Similarly, the & operator performs a bitwise AND operation, so the expression u & 1 is a fast way to determine whether the value of u is odd or even.

```
static public int FindGCDStein(int u, int v)
{
    int k;

    // Step 1.
```