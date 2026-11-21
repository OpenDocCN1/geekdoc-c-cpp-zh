
![](img/3bb2d26f75394d1c5a3c31f11b290faf_64_0.png)

FIGURE 2.6 Dependency graph for the function calls made by the top-down mergesort algorithm for an input of eight items. The dashed gray boxes represent possible task assignments. In our example, the maximum level of concurrency is four tasks, as the mergeSort calls for an array of size 1, return immediately, and do not represent any actual workload.

specific problem size or the number of tasks that can concurrently reaches the number of available compute nodes. This approach can be summarized in the form of pseudocode as shown below.

## Listing 2.2: Pseudocode for parallelizing a generic divide-and-conquer algorithm.

```
// Input: A
Do(A) {
  if (basecase(A)) {
    return solution(A);
  } else {
    // if problem is big enough
    split A into N subproblems B[k];
    for (int i = 0; i < N; i++) {
      Tasks[i] = newTask(Do(B[i])); // non-blocking
    }
    for (int i = 0; i < N; i++) {
      sol[i] = getTaskResult(Tasks[i]); // blocking results wait
    }
    return mergesolution(sol);
  }
}
```

In the loop of lines 8–9, non-blocking calls are made to generate N tasks that will solve the subproblems created in line 7. The execution will only block when it is time to collect the results of the child task executions (lines 11–12). It is also possible that the parent task solves one of the subproblems, generating N − 1 new tasks, instead of idling. This modification would require the change of lines 8–12 in Listing 2.2 to the following:

```
for (int i = 0; i < N - 1; ++i) {
    task[i] = newTask(Do(B[i])); // non-blocking
}
Do(B[N - 1]); // solve one of the subproblems
for (int i = 0; i < N - 1; ++i) {
    sol[i] = getTaskResult(task[i]); // blocking results wait
}
```

The actual scheduling or mapping of the tasks to the available compute nodes is another problem, which is largely platform-specific as it depends on the associated costs of migrating tasks and communicating data. Therefore, it will be examined in later chapters.

## 2.3.3 Geometric decomposition

Many algorithms involve the repetition of a sequence of steps on a collection of data. If the data are organized in linear structures such as arrays, 2D matrices, etc., then the data can be split along one or more dimensions and assigned to different tasks. Hence the name “geometric” decomposition.

If there are no dependencies between the data, we have an embarrassingly parallel problem, since all the resulting tasks can be executed in parallel, maximizing the potential speedup.

For example, let us consider the problem of simulating heat diffusion on a 2D surface. The equation that governs the temperature change of an isotropic and homogeneous medium is

$$\frac{\partial u}{\partial t} = \alpha \nabla^2 u = \alpha \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right),$$ (2.5)

where \( u = u(x, y, t) \) is the temperature as a function of space and time and \( \alpha \) is a constant related to the material’s thermal conductivity.

A simulation can be performed by dividing the surface into a discrete mesh of cells, each of size \( h \cdot h \). Each cell’s temperature can be updated over a number of time steps by using the following approximation to the Laplacian operator of Eq. (2.5):

$$u'[i, j] = u[i, j] + \delta t \cdot \frac{u[i-1, j] + u[i+1, j] + u[i, j-1] + u[i, j+1] - 4u[i, j]}{h^2},$$ (2.6)

where \( u'[i, j] \) is the new temperature and \( u[i, j] \) the old one at grid location \( [i, j] \); \( \delta t \) is the time step.

Eq. (2.6) means that in order to calculate the temperature at every time step, four neighboring values must be collected as shown in Fig. 2.7.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_66_0.png)

**FIGURE 2.7** Data dependencies for the calculation of a cell's new temperature value in the simulation of heat transfer.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_66_1.png)

**FIGURE 2.8** Geometric decomposition of the data in the simulation of heat transfer.

The geometric decomposition of this problem's data can proceed in one or two dimensions as shown in Fig. 2.8. But which one is preferable?

This is a question that can be answered only by taking into consideration the target execution platform. Fortunately, this can be accomplished without having to build and test multiple versions of the parallel program.

Let us assume that the execution platform is homogenous, with single-port, full-duplex communication links, and that the following parameters describe the problem:

- $N$: the number of cells per dimension,
- $k_{1D}$: the number of cells per division along the $x$-axis,
- $k_{2D}$: the number of cells per side of a 2D partition,
- $P$: the number of compute nodes,
- \( t_{comp} \): the processing cost per single update for a single cell,
- \( t_{comm} \): the communication cost per data item sent between two compute nodes,
- \( t_{start} \): the communication startup latency.

Then, if 1D decomposition is used, we end up with \( P = \lceil \frac{N}{k_{1D}} \rceil \) groups that are supposed to be mapped to individual nodes. For the sake of simplicity we will assume that \( k_{1D} \) divides \( N \) evenly. For each time step, each node will have to spend for execution and communication:
\( comp_{1D} = k_{1D} \cdot N \cdot t_{comp} = \frac{N^2}{P} \cdot t_{comp} \). (2.7)

\( comm_{1D} = 2 \cdot (t_{start} + t_{comm} N) \). (2.8)

The communication time is calculated based on the need to send and receive a total of four batches of \( N \) values. The full-duplex links allow for simultaneous send and receive operations to take place, hence the constant 2 in Eq. (2.8). Boundary nodes are an exception that can be ignored, since the other nodes dominate the overall execution time. The exception becomes the rule if we only have two nodes! Then, the coefficient in Eq. (2.8) is reduced from 2 to 1.

If 2D decomposition were used, each cell would be responsible for a \( k_{2D}^2 \) sized group of cells. The cells should be evenly divided between the compute nodes, hence \( k_{2D} \) should be chosen so that \( k_{2D}^2 = \frac{N^2}{P} \). Each node would have to spend for execution and communication per time step:

\( comp_{2D} = k_{2D}^2 t_{comp} = \frac{N^2}{P} t_{comp} \). (2.9)

\( comm_{2D} = 4 (t_{start} + t_{comm} \cdot k_{2D}) = 4 \left( t_{start} + t_{comm} \cdot \frac{N}{\sqrt{P}} \right) \). (2.10)

As in the 1D case, boundary nodes are an exception that can be ignored, unless we have only four nodes (\( N=4 \)). In that case, each node performs two concurrent receive and send operations (for a total of four), reducing the coefficient in Eq. (2.10) to 2.

So, if we have more than four nodes to utilize, 1D decomposition would be superior to the 2D case because of the communication overhead if
\( comm_{1D} + comp_{1D} < comm_{2D} + comp_{2D} \Rightarrow \)
\( 2 \cdot (t_{start} + t_{comm} N) + \frac{N^2}{P} \cdot t_{comp} < 4 \left( t_{start} + t_{comm} \cdot \frac{N}{\sqrt{P}} \right) + \frac{N^2}{P} t_{comp} \Rightarrow \)
\( t_{comm} N < t_{start} + 2t_{comm} \frac{N}{\sqrt{P}} \Rightarrow \)
\( t_{start} > t_{comm} N \left( 1 - \frac{2}{\sqrt{P}} \right) \). (2.11)

So, as long as the communication startup delay exceeds the threshold of Eq. (2.11), 1D decomposition is preferable, given the communication setup described above.

It should be noted that Eq. (2.6) can be also modeled as a convolution of an image with pixels representing the temperature of the cells and a 3 x 3 kernel:

$$K = \begin{vmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{vmatrix}.$$ (2.12)

The discussion of Section 2.2 would apply in this case, giving us the same results.

## 2.3.4 Recursive data decomposition

Recursive data structures such as trees, lists, or graphs cannot be partitioned in the straightforward manner of the previous section. In recursive data decomposition the data structure is decomposed into individual elements. Each element (or groups of elements) is then assigned to a separate compute node.

The process may involve a modification of the original algorithm so that concurrent operations can take place. The way of operation mimics dynamic programming, where bigger problems are solved based on the stored solutions of smaller problems.

As an example, let us consider the problem of calculating the partial sums of an array: given an input array A with N elements, calculate the partial sums S_i = \sum_{j=0}^i A_j. This is also known as the prefix-sum problem, which serves as a preprocessing component of many algorithms. The precise term is inclusive prefix-sum. The exclusive prefix-sum variant leaves out of the sum the item itself: S_i^{(excl)} = \sum_{j=0}^{i-1} A_j, with S_0 = 0. A demonstration of these two calculations is shown in Table 2.1.

Table 2.1 Example of exclusive and inclusive prefix-sum calculations.

| Input | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Exclusive prefix-sum | 0 | 1 | 3 | 6 | 10 | 15 | 21 |
| Inclusive prefix-sum | 1 | 3 | 6 | 10 | 15 | 21 | 28 |

The linear-complexity sequential algorithm for the inclusive prefix-sum is the following:
