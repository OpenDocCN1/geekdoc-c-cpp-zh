
minimum"). The system then does all the parallelization, often using hundreds or thousands of computers to process gigabytes or terabytes of data. For this to work, the programmer must provide operations that have no side effects (since the order in which they occur is unspecified) and reduce operations that are associative (as we discussed). As parallel programmers, it is often enough for us to “write down the maps and reduces”—leaving it to systems such as the ForkJoin framework or Hadoop to do the actual scheduling of the parallelism.

## 7.3.6 DATA STRUCTURES BESIDES ARRAYS

So far we have considered only algorithms over one-dimensional arrays. Naturally, one can write parallel algorithms over any data structure, but divide-and-conquer parallelism requires that we can efficiently (ideally in O(1) time) divide the problem into smaller pieces. For arrays, dividing the problem involves only O(1) arithmetic on indices, so this works well.

While arrays are the most common data structure in parallel programming, balanced trees, such as AVL trees or B trees, also support parallel algorithms well. For example, with a binary tree, we can use a fork operation to process the left child and right child of each node in parallel. For good sequential cutoffs, it helps to have stored at each tree node the number of descendants of the node, something easy to maintain. However, for trees with guaranteed balance properties, other information—such as the height of an AVL tree node—should suffice.

Certain tree problems will not run faster with parallelism. For example, searching for an element in a balanced binary search tree takes O(log n) time with or without parallelism. However, maps and reduces over balanced trees benefit from parallelism. For example, summing the elements of a binary tree takes O(n) time sequentially, where n is the number of elements, but with a sufficiently large number of processors, the time is O(h), where h is the height of the tree. Hence, tree balance is even more important with parallel programming: for a balanced tree h = Θ(log n) compared with the worst case h = Θ(n).

For the same reason, parallel algorithms over regular linked lists are typically poor. Any problem that requires reading all n elements of a linked list takes time Ω(n) regardless of how many processors are available. (Fancier list data structures such as skip lists are better for exactly this reason—you can get to all the data in O(log n) time.) Streams of input data, such as from files, typically have the same limitation: it takes linear time to read the input, and this can be the bottleneck for the algorithm.

There can still be benefit to parallelism with such “inherently sequential” data structures and input streams. Suppose we had a map operation over a list but each operation was itself an expensive computation (e.g., decrypting a significant piece of data). If each map operation took time O(x) and the list had length n, doing each operation in a separate thread (assuming, again, no limit on the number of processors) would produce an $O(x+n)$ algorithm compared with the sequential $O(xn)$ algorithm. But for simple operations such as summing or finding a maximum element, there would be no benefit.

## 7.4 ANALYZING FORK-JOIN ALGORITHMS

As with any algorithm, a fork-join parallel algorithm should be correct and efficient. This section focuses on the latter, even though the former should always be one's first concern. For efficiency, we will focus on asymptotic bounds and analyzing algorithms that are not written in terms of a fixed number of processors. That is, just as the size of the problem $n$ will factor into the asymptotic running time, so will the number of processors $P$. The ForkJoin framework (and similar libraries in other languages) will give us an optimal expected-time bound for any $P$. This section explains what that bound is and what it means, but we will not discuss *how* the framework achieves it.

We then turn to discussing Amdahl's law, which analyzes the running time of algorithms that have both sequential parts and parallel parts. The key and disappointing upshot is that programs with even a small sequential part quickly stop getting much benefit from running with more processors.

Finally, we discuss Moore's "law" in contrast to Amdahl's law. While Moore's law is also important for understanding the progress of computing power, it is not a mathematical theorem like Amdahl's law.

### 7.4.1 WORK AND SPAN

### Defining work and span

We define $T_P$ to be the time a program/algorithm takes to run if there are $P$ processors available during its execution. For example, if a program was the only one running on a quad-core machine, we would be particularly interested in $T_4$, but we want to think about $T_P$ more generally. We will reason about the general $T_P$ in terms of $T_1$ and $T_\infty$:

- $T_1$ is called the **work**. By definition, this is how long it takes the algorithm to run on one processor. More intuitively, it is just the total of all the running time of all the pieces of the algorithm: we have to do all the work before we are finished, and there is exactly one processor (no parallelism) to do it. In terms of fork-join, we can think of $T_1$ as doing one side of the fork and then the other, though the total $T_1$ does not depend on how the work is scheduled.

- $T_\infty$ is called the **span**, though other common terms are the **critical path length** and **computational depth**. By definition, this is how long it takes the algorithm to run on an unlimited number of processors. Notice this is *not* necessarily $O(1)$ time; the algorithm still needs to do the forking and combining of results. For example, under our model of computation—where creating a new thread and adding two numbers are both $O(1)$ operations—the algorithm we developed is asymptotically optimal with $T_\infty = \Theta(\lg n)$ for an array of length $n$.

We need a more precise way of characterizing the execution of a parallel program so that we can describe and compute the work, $T_1$, and the span, $T_\infty$. We will describe a program execution as a DAG, where we have the following:

- Nodes are pieces of work the program performs. Each node will be a constant—that is, $O(1)$—amount of work that is performed sequentially. So $T_1$ is asymptotically just the number of nodes in the DAG.

- Edges represent that the source node must finish before the target node begins—that is, there is a computational dependency along the edge. This idea lets us visualize $T_\infty$ with unlimited processors, we would immediately start every node as soon as its predecessors in the graph had finished. Therefore, $T_\infty$ is just the length of the longest path in the DAG.

Figure 7.6 shows an example DAG and the longest path, which determines $T_\infty$.

If you have studied combinational hardware circuits, this model is strikingly similar to the DAGs that arise in that setting. For circuits, work is typically called the size of the circuit, (i.e., the amount of hardware), and span is typically called the depth of the circuit, (i.e., the time, in units of "gate delay," to produce an answer).

With basic fork-join divide-and-conquer parallelism, the execution DAGs are quite simple: The $O(1)$ work to set up two smaller subproblems is one node in the DAG. This node has two outgoing edges to two new nodes that start doing the two subproblems. (The fact that one subproblem might be done by the same thread

![](img/3a2b81c338fc85031426a5c50f88eb20_201_0.png)

**FIGURE 7.6** An example DAG and the path (see the thicker arrows) that determines its span.

5 A directed acyclic graph (DAG: the word "graph" here is the name for a data structure and does not mean a chart for presenting data) is a set of nodes and edges between pairs of nodes where each edge has a direction (a source that it starts from and a target that it ends at). Furthermore, the graph is acyclic, which means you cannot start at any node, follow edges from the source to the target, and get back to the starting node.
