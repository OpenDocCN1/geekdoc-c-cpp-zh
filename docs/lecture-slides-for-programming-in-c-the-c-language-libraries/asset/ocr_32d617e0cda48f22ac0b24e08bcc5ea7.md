Consider the multithreaded program (with two threads) shown below, where x and y are integer variables, initially zero.

| Thread 1 Code | Thread 2 Code |
|---|---|
| x = 1; // A | y = x; // B |

Suppose that the run-time platform is such that memory operations on x are atomic so the program is data-race free.

Consider what happens when the program executes with the particular timing shown below, where operation A occurs earlier in time than operation B.

![](bbox=[0.09, 0.6, 0.94, 0.88])

The value read for x in operation B will not necessarily be 1.