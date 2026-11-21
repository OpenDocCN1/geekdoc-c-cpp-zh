![](bbox=[0.15, 0.1, 0.85, 0.26])

FIGURE 2.12
Gantt chart of a four-stage sorting pipeline, as described in Listing 2.8. The worst-case numbers of key comparisons per stage are shown.

The time complexity of the mergesort algorithm in lines 3 and 6 is \(O(\frac{N}{K}lg\frac{N}{K})\). The merging of the two subarrays at line 7 has a worst-case complexity of \(O(2\frac{K}{N}-1) = O(\frac{K}{N})\). A parallel execution of all the \(K\) stages would result in a timing similar to the one shown in Fig. 2.12, as the duration of the first stage would dominate the proceedings. The total execution would be proportional to the number of key comparisons performed in the parts that dominate the total time:

```
\(K\frac{N}{K}lg(\frac{N}{K}) + (K-1)(2\frac{N}{K}-1) + (K-2)(2\frac{N}{K}-1) =\)
\(Nlg(\frac{N}{K}) + (2K-3)(2\frac{N}{K}-1) \approx N \cdot lg(\frac{N}{K}). \quad (2.26)\)
```

This is admittedly a poor result as the speedup would be upper-bounded by

```
\(\text{speedup}_{max} = \frac{Nlg(N)}{Nlg(\frac{N}{K})} = log_{\frac{N}{K}}(N), \quad (2.27)\)
```

However, this is an example that is counter to a pipeline's best practices: processing long streams of data (much longer than the pipeline's length) and keeping the stages equal in duration.

# 2.3.6 Event-based coordination decomposition

The previously examined decomposition patterns share an implicit common trait: communication flow is fixed and can be taken into consideration in the design and performance evaluation of a parallel algorithm. In a number of applications though, this is not true.

It is possible that we can identify a number of tasks or groups of tasks that interact dynamically by making decisions during run-time. In such cases, communication patterns are not fixed, and neither can the execution profile (frequency, duration, and idle times) of tasks be known a priori.