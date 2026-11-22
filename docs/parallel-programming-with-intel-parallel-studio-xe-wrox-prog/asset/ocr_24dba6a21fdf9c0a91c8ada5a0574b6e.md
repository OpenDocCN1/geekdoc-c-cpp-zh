![](bbox=[0.16, 0.11, 0.63, 0.47])

FIGURE 4-7: Stride values when accessing a two-dimensional array

# Helping the Compiler to Vectorize

To ensure correct code generation, the compiler treats any assumed dependencies as though they were proven dependencies, which prevents vectorization. The compiler always assumes a dependency where it cannot prove that it is not a dependency. However, if you are certain that a loop can be safely vectorized and any dependencies ignored, the compiler can be informed in the following ways.

# Using #pragma ivdep

One way of informing the compiler that there are no dependencies within a loop is to place #pragma ivdep just before the loop. The pragma applies only to the single following loop, not all the following loops. Note that the compiler will ignore only assumed dependencies; it won't ignore any that it can prove. Use #pragma ivdep only when you know that the assumed loop dependencies are safe to ignore.

The following example will not vectorize without the ivdep keyword if the value of k is unknown, because it may well be negative:

```
#pragma ivdep
for (int i = 0; i < m; i++)
    a[i] = a[i + k] * c;
```

# Using the restrict Keyword

Another way to override assumptions concerning overlapping arrays is to use the restrict keyword on pointers when declaring them. The use of the restrict keyword in pointer declarations informs