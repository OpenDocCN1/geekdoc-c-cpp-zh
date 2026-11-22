![](bbox=[0.22, 0.12, 0.79, 0.43])

FIGURE 2.15 Two different agglomeration schemes for Jacobi iteration. We start with the same partition and communication pattern (A). Method 1 agglomerates all tasks along the same row (B) and then maps several of them to processors (C). Method 2 agglomerates a square grid of tasks (D) and then maps several of them to processors (E).

+   • Method 2: Fig. 2.15(D) agglomerates several tasks within a square grid. The resulting larger tasks are mapped onto processors by combining several neighboring squares (tasks) within a rectangle in Fig. 2.15(E).

Note that the mapping step in this example is straightforward since this example features a fixed number of equal-sized tasks and structured local communication. We now compare the communication complexity of both approaches. The time required to sent n bytes between two processors is thereby specified in Eq. (2.12), where s denotes the latency (or startup time) for a communication and r the inverse of the available bandwidth.

```
T_comm(n) = s + r · n (2.12)
```

Using p processors, Eq. (2.12) yields 2(s + r · n) communication time between two processors for Method 1 while it yields 4(s + r(n/p)) for Method 2. Thus, for a large number of processors the agglomeration/mapping Method 2 is superior since the required communication time decreases with the larger p while it remains constant for Method 1.

We have included two more examples for applying Foster's parallel algorithm methodology in the exercise section 2.5 for the matrix chain ordering problem and the computation of frequent itemsets form market-basked transactions.