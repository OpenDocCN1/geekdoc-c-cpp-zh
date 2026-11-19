application-specific. In the case of the factorial problem, the solution of the size-n problem is n*factorial(n-1).

Sometimes, we may need to use the return values of multiple size-m problems, where 0 <= m < n (assume size-0 is the stopping condition), to construct the solution of the size-n problem.

Strictly following these steps, we can define the complete factorial function as follows:

```
int factorial(int n) { // size-n problem
    if (n == 0) // Stopping condition
        return 1; // Return value at the stopping condition
    else
        return n * factorial(n - 1); //use size-(n-1) problem's assumed
    // solution to construct size-n problem's solution
}
```

# 2.8.3 Hanoi Towers

The Hanoi Towers game is a good example used for explaining recursion. As shown in Figure 2.21, the rules of playing the game are:

+   - There are three pegs, and n successively smaller disks are initially placed on the left peg. In the example in Figure 2.21, n = 4. The objective is to move all disks to the right peg. The center peg can be used as an auxiliary holding (spare) peg.
+   - Disks may be moved from one peg to another. Only one disk may be moved at a time.
+   - The only disks that may be moved are the top disks on one of the three pegs.
+   - At no time may a larger disk may be placed on a smaller disk.

Now we follow the fantastic-four abstract approach to define a solution for the Hanoi Towers problem.

# 1. Formulate the size-n problem

We can simply formulate the size-n problem as void hanoi(int n). However, in the return value (solution), we need print how to move one disk from one peg to another in each step, and we need to name these three pegs. We could hard code the names as p1, p2, and p3; or left, center, and right. To increase the flexibility of the code, we add three parameters to the function, so that the user can pass different names into the function. Thus, we formulate the problem as

```
void hanoitowers(int n, char *left char *center char *right);
```

Notice that the function does not return a value; instead, it prints instructions (steps) for how to move n disk from the left peg, using the center peg as the auxiliary, to the right peg.