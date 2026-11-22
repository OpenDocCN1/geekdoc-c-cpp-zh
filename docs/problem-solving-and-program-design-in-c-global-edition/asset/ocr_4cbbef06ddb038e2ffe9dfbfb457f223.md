# FIGURE 12.9 Conditional Compilation of Tracing printf Calls

```
/*
 * Computes an integer quotient (m/n) using subtraction
 */
int quotient(int m, int n)
{
    int ans;
    #if defined (TRACE)
    printf("Entering quotient with m = %d, n = %d\n", m, n);
    #endif
    if (n > m)
    ans = 0;
    else
    ans = 1 + quotient(m - n, n);
    #if defined (TRACE)
    printf("Leaving quotient(%d, %d) with result = %d\n", m, n, ans);
    #endif
    return (ans);
}
```

The `defined` operator evaluates to 1 if the name that is its operand is defined in the preprocessor. Such definition is the result of using the name either in a `#define` directive or in a compiler option that simulates a `#define`. Otherwise, the `defined` operator evaluates to 0.

After creating functions like the one in Fig. 12.9, one need only include the directive `#define TRACE`

somewhere in the source file prior to the function definition to “turn on” the collation of the tracing `printf` calls. It is not necessary to explicitly associate a value with `TRACE`. Remember that, as for all preprocessor directives, the `#` of the conditional compilation directives `must` be the first nonblank character on the line. The defined operator exists exclusively for application in `#if` and `#elif` directives. The `#elif` means “else if” and is used when selecting among multiple alternatives, as in Fig. 12.10.