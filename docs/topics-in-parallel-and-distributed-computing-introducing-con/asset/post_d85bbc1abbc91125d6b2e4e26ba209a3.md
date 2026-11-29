
```
T_1 = S + (1 - S) = 1,
T_P = S + (1 - S)/P.
```

Notice all we have assumed is that the parallel portion (1 - S) runs in time (1 - S)/P. Then, the speedup, by definition, is

```
T_1/T_P = 1/(S + (1 - S)/P),
```

which is Amdahl's law. As a corollary, the parallelism is just the simplified equation as P goes to \(\infty\):

```
T_1/T_\infty = 1/S.
```

The equations may look innocuous until you start plugging in values. For example, if 33% of a program is sequential, then 1 billion processors can achieve a speedup of at most 3. That is just common sense: they cannot speed up one-third of the program, so even if the rest of the program runs "instantly," the speedup is only 3.

The "problem" is when we expect to get twice the performance from twice the computational resources. If those extra resources are processors, this works only if most of the execution time is spent running parallel computations. Adding a second or third processor can often provide significant speedup, but as the number of processors grows, the benefit quickly diminishes.

Recall that from 1980 to 2005 the processing speed of desktop computers doubled approximately every 18 months. Therefore, 12 years or so was long enough to buy a new computer and have it run an old program 100 times faster. Now suppose that instead in 12 years we have 256 processors rather than one processor but all the processors have the same speed. What percentage of a program would have to be perfectly parallelizable in order to get a speedup of 100? Perhaps a speedup of 100 given 256 cores seems easy? Plugging the data into Amdahl's law, we find need

```
100 \le 1/(S + (1 - S)/256).
```

Solving for S reveals that at most 0.61% of the program can be sequential. Given depressing results such as these—and there are many (hopefully you will draw some possible-speedup plots as homework exercises)—it is tempting to give up on parallelism as a means to performance improvement. While you should never forget Amdahl's law, you should also not entirely despair. Parallelism should provide real speedup for performance-critical parts of programs. You just do not get to speed up *all* of your code by buying a faster computer. More specifically, there are two common work-arounds to the fact of life that is Amdahl's law:

- 1. We can find new parallel algorithms. Given enough processors, it is worth parallelizing something (reducing span) even if it means more total computation (increasing work). Amdahl's law says that as the number of processors grows, span is more important than work. This is often described as “scalability matters more than performance,” where “scalability” means additional processors improves execution time and “performance” means run-time on a small number of processors. In short, large amounts of parallelism can change your algorithmic choices.

- 2. We can use the parallelism to solve new or bigger problems rather than solving the same problem faster. For example, suppose the parallel part of a program is $O(n^2)$ and the sequential part is $O(n)$. As we increase the number of processors, we can increase $n$ with only a small increase in the running time. One area where parallelism is very successful is computer graphics (animated movies, video games, etc.). Compared with years ago, it is not so much that computers are rendering the same scenes faster; it is that they are rendering more impressive scenes with more pixels and more accurate images. In short, parallelism can enable new things (provided those things are parallelizable of course) even if the old things are limited by Amdahl’s law.

### 7.4.3 COMPARING AMDAHL’S LAW AND MOORE’S LAW

There is another “law” relevant to computing speed and the number of processors available on a chip. Moore’s law, named after its inventor, Gordon Moore, states that the number of transistors per unit area on a chip doubles roughly every 18 months. That increased transistor density used to lead to faster processors; now it is leading to more processors.

Moore’s law is an observation about the semiconductor industry that has held for decades. The fact that it has held for so long is entirely about empirical evidence—people look at the chips that are sold and see that they obey this law. Actually, for many years it has been a self-fulfilling prophecy: chip manufacturers expect themselves to continue Moore’s law, and they find a way to achieve technological innovation at this pace. There is no inherent mathematical theorem underlying it. Yet we expect the number of processors to increase exponentially for the foreseeable future.

On the other hand, Amdahl’s law is an irrefutable fact of algebra.

## 7.5 FANCIER FORK-JOIN ALGORITHMS: PREFIX, PACK, SORT

This section presents a few more sophisticated parallel algorithms. The intention is to demonstrate (a) sometimes problems that seem inherently sequential turn out to have efficient parallel algorithms, (b) we can use parallel-algorithm techniques as building blocks for other larger parallel algorithms, and (c) we can use asymptotic complexity to help decide when one parallel algorithm is better than another. The study of parallel algorithms could take an entire course, so we will pick just a few examples that represent some of the many key parallel-programming patterns.

As is common when studying algorithms, we will not show full Java implementations. It should be clear at this point that one could code up the algorithms using the ForkJoin framework even if it may not be entirely easy to implement more sophisticated techniques.

### 7.5.1 PARALLEL PREFIX SUM

Consider this problem: given an array of n integers input, produce an array of n integers output, where output[i] is the sum of the first i elements of input. In other words, we are computing the sum of every prefix of the input array and returning all the results. This is called the prefix-sum problem. Figure 7.8 shows an example input and output. A Θ(n) sequential solution is trivial:

```
int[] prefix_sum(int[] input) {
    int[] output = new int[input.length];
    output[0] = input[0];
    for(int i=1; i < input.length; i++)
        output[i] = output[i-1] + input[i];
    return output;
}
```

It is not at all obvious that a good parallel algorithm—say, one with Θ(log n) span—exists. After all, it seems we need output[i-1] to compute output[i]. If so, the span will be Θ(n). Just as a parallel reduction uses a totally different algorithm than the straightforward sequential approach, there is also an efficient parallel algorithm for the prefix-sum problem. Like many clever data structures and algorithms, it is not something most people are likely to discover on their own, but it is a useful technique to know.

The algorithm works in two passes. We will call the first pass the “up” pass because it builds a binary tree from bottom to top. We first describe the resulting

![](img/3a2b81c338fc85031426a5c50f88eb20_208_0.png)

**FIGURE 7.8** Example input and output for computing a prefix sum. Notice the sum of the first five elements is 52.

6. It is common to distinguish the inclusive sum (the first i elements) from the exclusive sum (the first i - 1 elements); we will assume inclusive sums are desired.

![](img/3a2b81c338fc85031426a5c50f88eb20_209_0.png)

**FIGURE 7.9** Example of the first pass of the parallel prefix-sum algorithm: the overall result (bottom right) is a binary tree where each node holds the sum of a range of elements of the input. Each node holds the index range for which it holds the sum (two numbers for the two end points) and the sum of that range. At the lowest level, we write r for range and s for sum just for formatting purposes. The frontmost field is used in the second pass. We can build this tree bottom-up with $\Theta(n)$ work and $\Theta(\log n)$ span because a node's sum is just the sum of its children.

- Every node holds the sum of the integers for some range of the input array.
- The root of the tree holds the sum for the entire range [0, n).$^7$
- A node's left child holds the sum for the left half of the node's range, and the node's right child holds the sum for the right half of the node's range. For example, the root's left child is for the range [0, n/2), and the root's right child is for the range [n/2, n).
- Conceptually, the leaves of the tree hold the sum for one-element ranges. So there are n leaves. In practice, we would use a sequential cutoff and have the leaves store the sum for a range of, say, approximately 500 elements.
