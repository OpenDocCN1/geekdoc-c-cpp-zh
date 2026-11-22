Take, for example, the loop in Figure 7-3. Here the loops are split into three chunks and executed in parallel. When each parallel strand has completed, the value of each `r` is combined together using the addition operator. You can perform reduction using different operators as well as the addition operator. Cilk Plus, OpenMP, and TBB all support reduction.

![](bbox=[0.08, 0.2, 0.9, 0.58])

# Cilk Plus Reduction

Cilk Plus provides special objects known as *reducers* to support reduction. You can find a list of reducers in Chapter 2 (Table 2-3), along with a code example in Listing 2-2, “An example of using a Cilk Plus reducer.”

# OpenMP Reduction

The following code gives an example of reduction:

```
int r = 0;
#pragma omp parallel for reduction(+:r)
for (i=0; i < 29; i++)
{
    r++;
}
```

The reduction clause causes each thread to have its own private copy of the `r` variable. The values of each private copy are combined back together using the `+` operator at the end of the `for` loop. You can use the following operators with the `reduction` clause: `+`, `-`, `*`, `&`, `|`, `^`, `&&`, `||`, max, and min.