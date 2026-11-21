```
11 aux = S[1];
12 int step=1;
13 int oldStep=0;
14 
15 while(step < k) {
16 parallel do {
17 {
18 int pos=oldStep + ID;
19 // copy the elements not to be updated
20 while(pos < k) {
21 Snew[pos] = Sold[pos];
22 pos += P;
23 }
24 // accumulate pairs of elements distance "step" apart
25 while(pos < k) {
26 Snew[pos] = Sold[pos - step] + Sold[pos];
27 pos += P;
28 }
29 }
30 }
31 barrier();
32 
33 Sold = Snew;
34 Snew = aux;
35 aux = Sold;
36 oldStep = step;
37 step = 2 * step;
38 }
39 
40 // result is in array Sold
41 }
```

In the parallel loop of lines 18–33 in Listing 2.5, each compute node identified by ID updates the partial sum of elements \(S[ID \oplus oldStep]\), etc. As long as \(N\) is a power of 2 and evenly divided by \(P\), each node is assigned the same workload.

The barrier call of line 35 ensures that all nodes will proceed to the next iteration only when everyone has finished with the `parallel do` loop.

However, a question that naturally arises given the increased complexity of the parallel algorithm is whether the parallel code can deliver a speedup larger than 1.

The while loop of lines 16–42 in Listing 2.5 is executed \(\lceil lgN \rceil\) times. In each iteration, the total number of elements of the `Snew` array that are updated is equal to \(N - oldStep\), with \(step - oldStep\) being just copies. If we assume that the cost \(t_c\) of line 30 in the above listing dominates the execution time and that \(N\) is a power of 2, we can estimate the total execution time as being equal to

\(t_{par} = t_c \left( \lceil \frac{N-1}{P} \rceil + \lceil \frac{N-2}{P} \rceil + \dots + \lceil \frac{N-2^{lgN-1}}{P} \rceil \right) = \dots\)