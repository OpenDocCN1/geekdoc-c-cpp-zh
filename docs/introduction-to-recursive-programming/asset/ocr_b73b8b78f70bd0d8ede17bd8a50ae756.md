The base case \( T(1) \) is reached when \( n/2^i = 1 \). Thus, it occurs when \( n = 2^i \), or equivalently, when \( i = \log_2 n \). By substituting in (3.23) we obtain:

```
\( T(n) = T(1) + b \log_2 n = a + b \log_2 n \in \Theta(\log n). \)
```

Since the order of growth is logarithmic, Listing 2.9 is faster than Listing 1.1, whose order is linear. This makes intuitive sense, since the former decomposes the original problem by dividing its size by two, while the latter is based on decrementing the size of the problem by a unit. Thus, Listing 2.9 needs fewer recursive function calls in order to reach the base case.

A subtle detail about recurrence relations that stem from dividing the size of a problem by an integer constant \( k \ge 2 \) is that they should not contain a single base case for \( n = 0 \). From a mathematical point of view, it would never be reached, and we would not be able to find a value for \( i \) in the method's third step. The pitfall is that the argument of \( T(n) \) must be an integer. Thus, the fraction in \( T(n/k) \) actually corresponds to an integer division. Notice that after reaching \( T(1) \) the next expansion would correspond to \( T(0) \) instead of \( T(1/k) \). Therefore, for these recurrence relations we should include an additional base case, usually for \( n = 1 \), in order to apply the method correctly.

In the previous examples it was fairly straightforward to detect the general recursive pattern for the \( i \)-th stage of the expansion process. For the next recurrence relations the step is slightly more complex since it will involve computing sums like the ones presented in Section 3.1.4.

Consider the following recurrence relation:

```
\( T(n) = \begin{cases} a & \text{if } n = 0, \\ T(n-1) + bn + c & \text{if } n > 0. \end{cases} \quad (3.24) \)
```

The expansion process is:

```
T(n) = T(n-1) + bn + c
   = [T(n-2) + b(n-1) + c] + bn + c
   = T(n-2) + 2bn - b + 2c
   = [T(n-3) + b(n-2) + c] + 2bn - b + 2c
   = T(n-3) + 3bn - b(1 + 2) + 3c
```