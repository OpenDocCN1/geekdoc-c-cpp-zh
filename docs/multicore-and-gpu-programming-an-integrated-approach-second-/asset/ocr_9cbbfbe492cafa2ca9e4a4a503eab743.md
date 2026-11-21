![](bbox=[0.33, 0.11, 0.75, 0.3])

FIGURE 11.17 An illustration of the optimum N-port, single-installment, block-type computation, configuration for block-cipher encryption.

insignificant relevant to the massive I/O costs incurred, and for this reason it can be safely ignored.

As the I/O for both the distribution and collection phases is done in parallel, we can apply the analysis of Section 11.3.3.1 and Eqs. (11.12) and (11.13). The reasoning is that the bulk of the communications concerns I/O operations done in parallel, and thus, the sequence of events matches the one shown in Fig. 11.17. Adapting Eqs. (11.12) and (11.13) to our particular problem means setting the parameters as follows: \(a = 1, c = 1, l_i = L\). Also given that there is no master node as far as the I/O is concerned, so that node 0 in our setting is the equivalent of worker 1 in Eqs. (11.12) and (11.13), we can simplify them to

```
(11.12) \(\Rightarrow part_i = part_0 \frac{2 \cdot l + p_0}{2 \cdot l + p_i} \frac{p_0 e_0 - p_i e_i}{L(2 \cdot l + p_i)} \quad (11.47)\)
```

and

```
(11.13) \(\Rightarrow part_0 = \frac{1 + \sum_{j=0}^{N-1} \frac{p_j e_j - p_0 e_0}{L(2l + p_j)}}{(2 \cdot l + p_0) \sum_{j=0}^{N-1} \frac{1}{(2 \cdot l + p_j)}} - 1 \quad (11.48)\)
```

It should be noted that \(l\), as measured by the ping-pong process *on the same host*, corresponds essentially to a memory-to-memory copy. This is sufficient for our testing/benchmarking purposes, as the operating system disk cache typically ends up holding the entire input file. As a result, repeated tests with the same input only read from the main memory without needing to access a secondary memory device. Special management of the disk cache (e.g., clearing it prior to every single test) should be conducted if the “communication” parameters are supposed to reflect real-life scenarios.

The implementation of Eqs. (11.47) and (11.48) is given in Listing 11.10.