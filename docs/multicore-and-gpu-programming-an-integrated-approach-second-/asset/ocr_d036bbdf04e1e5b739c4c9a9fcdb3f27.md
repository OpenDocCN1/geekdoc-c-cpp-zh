```
```cpp
int y = f[i-1]; // S2
f[i] = x + y; // S3
```
```

F[1:i-2] is read during iteration $i$, but it was computed during iteration $i - 2$, which constitutes a flow dependence. Hence we have S1 $\delta^f$ S3 and S2 $\delta^f$ S3. Dependencies in this code cannot be eliminated without modifying the algorithm that computes the terms: instead of using the recursive definition, we could use a closed-form solution based on Binet's formula:

$$F_n = \frac{\varphi^n - (1 - \varphi)^n}{\sqrt{5}}$$ (8.3)

where $\varphi = \frac{1+\sqrt{5}}{2} \approx 1.161803$ is the golden ratio. This allows parallel computation of all terms, without requiring a sequence to be followed.

# 8.4.1.2 Anti-dependencies

The following sample code contains a loop-carried anti-dependence:

```
```cpp
for(int i = 0; i < N-1; i++)
{
    a[i + 1] = a[i + 1] + c;
}
```
```

We can rewrite it as:

```
```cpp
for(int i = 0; i < N-1; i++)
{
    x = a[i + 1]; // S1
    a[i + 1] = x + c; // S2
}
```
```

The location read by S1 is written to by S2 in the next iteration, thus S1 $\delta^a$ S2.

Anti-dependencies can be eliminated by providing a copy of the data that need to be read prior to their modification. The outcome for our example is as follows, with the a2 array serving as the repository for the “saved” values of the original:

```
```cpp
for(int i = 0; i < N-1; i++)
{
    a2[i] = a[i + 1];
}

#pragma omp parallel for
for(int i = 0; i < N-1; i++)
{
    a[i + 1] = a2[i] + c;
}
```
```