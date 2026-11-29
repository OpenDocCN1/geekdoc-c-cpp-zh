![](bbox=[0.22, 0.12, 0.78, 0.55])

# FIGURE 7.7 Example execution DAG for summing an array.

We define the speedup on $P$ processors to be $T_1/T_P$. It is basically the ratio of how much faster the program runs given the extra processors. For example, if $T_1$ is 20s and $T_4$ is 8s, then the speedup for $P = 4$ is 2.5.

You might naively expect a speedup of 4, or more generally $P$ for $T_P$. In practice, such a perfect speedup is rare because of several issues including the overhead of creating threads and communicating answers among them, memory-hierarchy issues, and the inherent computational dependencies related to the span. In the rare case that doubling $P$ cuts the running time in half (i.e., doubles the speedup), we call it perfect linear speedup. In practice, this is not the absolute limit; one can find situations where the speedup is even greater though our simple computational model does not capture the features that could cause this.

It is important to note that reporting only $T_1 / T_P$ can be “dishonest” in the sense that it often overstates the advantages of using multiple processors. The reason is