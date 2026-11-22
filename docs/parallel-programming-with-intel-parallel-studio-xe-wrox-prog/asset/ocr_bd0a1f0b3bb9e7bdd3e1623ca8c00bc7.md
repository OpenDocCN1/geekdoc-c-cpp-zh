![](bbox=[0.15, 0.11, 0.82, 0.31])

# FIGURE 9-12: The new concurrency hotspot

Double-clicking the hotspot `GetPrimes$omp$parallel_for@57` in the Bottom-up page reveals that the hotspot is in a critical section in the function `GetPrimes`, as shown in Figure 9-13. Notice that the line numbers in the figure no longer match those of Listing 9-4 due to the changes made in previous sections. The `GetPrimes` function increments through every even number between a `Start` value and an `End` value, and tests to see if each number is a prime number by calling the `IsPrime` function.

![](bbox=[0.15, 0.48, 0.9, 0.67])

# FIGURE 9-13: Source code of the new concurrency hotspot

The critical section is applied to line 57, where the global variable `gNumPrimes` is incremented, and then used as an index so that the current prime (held in the variable `i`) can be stored into the global array `gPrimes`.

By now you should know what you can do to fix this — use an atomic instruction instead of the `#pragma omp critical`. By splitting the line into two lines, you can apply a `#pragma omp critical` to the incrementing of `gNumPrimes`:

```
```
// old code
56:         #pragma omp critical
57:             gPrimes[gNumPrimes++] = i;

// new code
56:         #pragma omp atomic
```
```