![](bbox=[0.22, 0.11, 0.85, 0.27])

FIGURE 11.11 Switching the order of nodes \( P_k \) and \( P_{k+1} \) in the distribution and collection sequences reduces their computation time, while keeping their communication time unchanged, if \( b_k(p_k+l) > b_{k+1}(p_{k+1}+l) \).

In case (a), configuration #3 is optimum for the pair of \( P_{equiv} \), \( P_{k+1} \) and we have either \( b_k(p_k+l) \le b_{k+1}(p_{k+1}+l) \), which satisfies the theorem, or \( b_k(p_k+l) > b_{k+1}(p_{k+1}+l) \). If the latter is true we can switch the order of \( P_k \) and \( P_{k+1} \) in the distribution and collection sequence and reduce the overall execution time of the part of the load that is assigned to them. As depicted in Fig. 11.11, rearranging the \( P_k \) and \( P_{k+1} \) nodes (going from the state shown in Fig. 11.11(a) to the state in Fig. 11.11(b)), communication times are unchanged (\( t_2 - t_1 \) for distribution and \( t_4 - t_3 \) for collection), but changing the configuration of the pair from – what is effectively – #4 to #3 reduces the pair’s computation time. This means that an overall redistribution of the load is possible that will reduce the overall execution time.

This can continue until we find a node \( P_x \) that satisfies \( b_X(p_X+l) \le b_{k+1}(p_{k+1}+l) \) or \( P_{k+1} \) becomes the first node in the sequence, which proves the theorem.

In case (b), configuration #4 is optimum and thus \( P_{k+1} \) should precede \( P_{equiv} \) in the sequence. If \( b_{k+1}(p_{k+1}+l) \le b_1(p_1+l) \), the theorem is satisfied. Otherwise, we can follow the same process as before but in reverse, e.g., swapping \( P_{k+1} \) and \( P_1 \) if \( b_1(p_1+l) > b_{k+1}(p_{k+1}+l) \), etc. The swapping of nodes in the sequence can only stop when the order speculated by the theorem holds, which completes the proof.

Theorem 11.3.3 allows us to derive a solution beyond the two-node case. For every pair of successive nodes \( P_i \) and \( P_{i+1} \) in the distribution/collection sequence, the following should hold:

```
\( t_{comp}^{(i)} + t_{coll}^{(i)} = t_{distr}^{(i+1)} + t_{coll}^{(i+1)} \Rightarrow \)
\( p_i \ part_{i,L} + L \ part_{i,L} = l(part_{i+1,L} + b_{i+1}) + p_{i+1} \ part_{i+1,L} \Rightarrow \)
\( part_{i+1} = part_i \ \frac{p_i+l}{p_{i+1}+l} - \frac{lb_{i+1}}{L(p_{i+1}+l)}. \quad (11.34) \)
```

Now that we have figured out the optimum sequence of the workers, we can also consider the role of the master node. If \( P_0 \) is participating in the computation, then