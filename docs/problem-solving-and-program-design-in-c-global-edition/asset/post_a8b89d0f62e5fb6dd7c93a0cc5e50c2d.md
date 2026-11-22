
closer to simple cases so that repeated recursive calls will eventually lead to simple cases only.

In our examples of recursive functions that return a value, we have always used a local variable (or, in the case of string functions, an output parameter) into which the function result is placed by the function's decision structure. Then we have ended the function's code with a return statement. Since C permits the use of the return statement anywhere in the function code, a module like is_set from Fig. 9.20 could also have been written as follows.

```
int
is_set(const char *set)
{
    if (is_empty(set))
        return (TRUE);
    else if (is_element(set[0], &set[1]))
        return (FALSE);
    else
        return (is_set(&set[1]));
}
```

You should be aware that it is critical that every path through a nonvoid function lead to a return statement. In particular, the return statement to return the value of the recursive call to is_set is just as important as the other two return statements. However, it is easy to inadvertently omit one of these necessary return statements when a multiple return style is adopted.

The recopying of large arrays or other data structures can quickly consume all available memory. Such copying should be done inside a recursive function only when absolutely essential for data protection. If only a single copy is necessary, a nonrecursive function can be created that makes the necessary copy, passes the copy and the other arguments to the recursive function, and returns the result computed.

It is also a good idea to introduce a nonrecursive function to handle preliminaries and call the recursive function when there is error checking. Checking for errors inside a recursive function is extremely inefficient if the error is of the type that would be detected on the very first call. In such a situation, repeated checks in recursive calls are a waste of computer time.

Sometimes, it is difficult to observe the output produced when running recursive functions that you have made self-tracing as described in Section 9.2. If each recursive call generates two or more output lines and there are many recursive calls, the output will scroll down the screen more quickly than it can be read. On most systems, pressing a control character sequence (e.g., control-s) will temporarily stop output to the screen. If this is not possible, you can stop your output temporarily by printing a prompting message followed by a call to getchar. Your program will resume execution when you enter a data character.

## Chapter Review

- 1. A recursive function either calls itself or initiates a sequence of function calls in which it may be called again.
- 2. Designing a recursive solution involves identifying simple cases that have straightforward solutions and then redefining more complex cases in terms of problems that are closer to simple cases.
- 3. Recursive functions depend on the fact that for each call to a function, space is allocated on the stack for the function's parameters and local variables.

## Quick-Check Exercises

- 1. Explain the use of a stack in recursion.
- 2. Which is generally more efficient, recursion or iteration?
- 3. Which control statement do you typically find in a recursive function?

- 4. How would you improve the efficiency of the following factorial function?

```
int
fact(int n)
{
    int ans;
    if (n < 0 || n > 10) {
        printf("\nInvalid argument to fact: %d\n", n);
        ans = n;
    } else if (n == 0) {
        ans = 1;
    } else {
        ans = n * fact(n - 1);
    }
    return (ans);
}
```

- 5. When might a programmer conceptualize a problem solution using recursion but implement it using iteration?

- 6. What problem do you notice in the following recursive function? Show two possible ways to correct the problem.

```
int
trial(int a)
{
    if (a <= 1)
        return (1);
else if (a + 2 == 0)
    else
    int b = trial(a * 2);
    return b;
}
```

- 7. What is a common cause of a stack overflow error?
- 8. What can you say about a recursive algorithm that has the following form?
- `for (i = 0; i < i; i++)`
- `Perform recursive step.`

## Answers to Quick-Check Exercises

- 1. The stack is used to hold all parameter and local variable values along with the return point for each execution of a recursive function.

- 2. Iteration is generally more efficient than recursion.

- 3. if statement

- 4. Write as two functions so error checking occurs only once.

```
int
factorial(int n)
{
    int ans;
    if (n == 0)
        ans = 1;
    else
        ans = n * factorial(n - 1);
    return (ans);
}
```

```
int
fact(int n)
{
    int ans;
    if (n < 0 || n > 10) {
        printf("\nInvalid argument to fact: %d\n", n);
        ans = n;
    } else {
        ans = factorial(n);
    }
    return (ans);
}
```

- 5. When a problem's solution is much easier to conceptualize using recursion but a recursive implementation would be too inefficient.

- 6. One path through the function does not encounter a return statement. Either place a return statement in the else if return (a); or assign each result to a local variable, and place that variable in a return statement at the end of the function.

- 7. Too many recursive calls.

- 8. The recursive step is executed at least once.

## Review Questions

- 1. Why does recursion make it easier to conceptualize a solution to a problem?

- 2. Discuss the efficiency of recursive functions.

- 3. Differentiate between a simple case and a terminating condition.

- 4. Write a recursive C function that accumulates the product of the values in an n-element array.

- 5. Write a recursive C function that counts the number of vowels in a string. You may wish to call the is_element function defined in Section 9.5.

- 6. The sequence 2, 6, 18, 54, 162, ... is geometric because each term divided by its predecessor yields the same result; 3. The number 3 is the common ratio of the sequence. Write the recursive helper function check_geometric that assists function main in carrying out its purpose.

```
/**
 * Determines if an input list forms a geometric
 * sequence, a sequence in which each term is the
 * product of the previous term and the common
 * ratio. Displays the message "List forms a geometric
 * sequence" if this is the case. Otherwise, stops
 * input and prints the messages "Input halted at
 * <incorrect term value>. List does not form a
 * geometric sequence"
 */
int
main(void)
{
    double term1, term2,
        ratio;     /* common ratio of a geometric sequence
                   whose first two terms are term1 and
                   term2 */
printf("Data: \n");
scanf("%lf", &term1);
printf("%2f ", term1);
scanf("%lf", &term2);
printf("%2f ", term2);

ratio = term2 / term1;
check_geometric(ratio, term2); /* gets and checks rest of
input list, considering ratios equal if they differ
by less than .001 */

return (0);
}
```

- 7. Write a recursive function that returns the position of the last nonblank character of a string. You may assume that you are working with a disposable copy of the string.

## Programming Projects

- 1. Develop a program to count pixels (picture elements) belonging to an object in a photograph. The data are in a two-dimensional grid of cells, each of which may be empty (value 0) or filled (value 1). The filled cells that are connected form a blob (an object). Figure 9.27 shows a grid with three blobs. Included in your program a function blob_check that takes as parameters the grid and the x-y coordinates of a cell and returns as its value the number of cells in the blob to which the indicated cell belongs.

Function blob_check must test whether the cell specified by its arguments is filled. There are two simple cases: The cell (x, y) may not be on the

FIGURE 9.27
Grid with Three Blobs

![](img/e2e5ec857f54673e4aa2136a3f11f564_587_0.png)
