
where $v$ are original pixel values.

The pseudocode for a program applying a convolution-based filter is shown in Listing 2.1. To avoid handling boundary pixels (i.e., pixels on the four edges of the image) as special cases, the array holding the image data is enlarged by two rows and two columns. How these extra pixels are initialized is determined by how convolution is set to be calculated for the boundaries. For example, they can be initialized either to zero or to the value of the image pixel closest to them.

### Listing 2.1: Pseudocode for image filtering using convolution. The image is assumed to be of size IMGX $\times$ IMGY and the kernel of size $n \times n$.

```
int Img[IMGX+2][IMGY+2];
int Fil[IMGX][IMGY];
int n2 = n/2;
for (int j = -n2; j <= IMGX ; j++) {
    for (int i = -n2; i <= IMGY ; i++) {
        int newv=0;
        for (int newj=-n2 ; newj <= n2 ; ++newj)
            for (int newi = -n2; newi <= n2 ; ++newi)
                newv += Img[ j + newj + 1 ][ i + newi + 1 ] * k[n2 + newj][n2 + newi];
        Fil[j-n2][i-n2] = newv;
    }
}
```

Unrolling the first two for loops in Listing 2.1 and treating their body as a single task provides us with a task graph of size IMGX × IMGY. This is an example of domain decomposition as each task is responsible for calculating the value of a single pixel. However, only the original value of the pixel is not sufficient for the calculation. The values of the neighboring pixels are also required, producing the graph that is shown in Fig. 2.2.

$totalComm = 8 \cdot IMGX \cdot IMGY - 3 \cdot 2 \cdot (IMGX - 2) - 3 \cdot 2 \cdot (IMGY - 2) - 4 \cdot 5$
$= 8 \cdot IMGX \cdot IMGY - 6 \cdot (IMGX + IMGY) + 4.$ (2.4)

The first term accounts for the eight communications per pixel received, as in the example shown in Fig. 2.2 the red task (dark gray in print version) receives data from the eight blue tasks (light gray in print version). The last three terms are corrections for the top and bottom pixel rows [each doing three fewer communications, for a total of $3 \cdot 2 \cdot (IMGX - 2)$], the left and right pixel columns [$3 \cdot 2 \cdot (IMGY - 2)$], and the four corner pixels [$4 \cdot 5$].

Fig. 2.2 is the outcome of applying the first two steps of the PCAM methodology. The number of communication operations is obviously quite large. Grouping together tasks, as per the third phase of PCAM, aims to reduce this overhead by making required data local to a task. There are many ways that tasks can be grouped:

- 1D: group together tasks along the x- or y-axis;
- 2D: group together neighboring tasks to form rectangular groups of fixed size.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_60_0.png)

FIGURE 2.2 Task graph resulting from performing domain decomposition of the image convolution algorithm.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_60_1.png)

FIGURE 2.3 Task graph resulting from performing agglomeration on the graph of Fig. 2.2 by grouping together columns of tasks into M groups.

The sides of each group should evenly divide – if possible – the corresponding image dimension. Otherwise, the resulting groups will be unequal in terms of workload. This can in turn cause nodes to become idle while others keep computing when the mapping phase is done.

If the agglomeration is done across the x-axis, assuming that the number of groups M divides evenly the number of image columns, we get the task graph of Fig. 2.3. Here, the communication operations are reduced to just 2(M - 1), but each operation now carries IMGY pixel values. The number of groups for our simple example can match the number of available compute nodes, making the mapping stage trivial. It is also a possibility that the agglomeration is not homogenous, i.e., the groups are not identical in size, if the execution platform is not homogeneous. The possibilities are endless and are obviously driven by the problem, the data representation, and the execution platform.

## 2.3 Decomposition patterns

The most challenging and at the same time critical part of the design process is arguably the decomposition phase, i.e., determining the parts of the computation that can proceed concurrently. While the task graph approach is the most generic, it does not let developers gain from previous experience. This is where patterns come in. Mattson et al. [47] list a number of decomposition patterns (identified in their book as “algorithm structure design space patterns”) that can cover the basic ways a workload can be decomposed for eventual distribution to the nodes of a parallel/multicore platform. Fig. 2.4 shows the decision tree that leads to one of the six possible patterns.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_61_0.png)

FIGURE 2.4 Decision tree for the decomposition of an algorithm. The bottom layer lists the possible decomposition patterns.

The two categories of decomposition identified in the previous section, i.e., functional and domain decomposition, are joined by an additional one: data flow decomposition. This category of patterns is applicable when application is supposed to process a stream of data that pass through a number of processing stages. In that sense, it can be regarded as an extension of functional decomposition. The data may follow a predetermined sequence of steps leading to the use of the pipeline pattern, or they may follow irregular patterns as in the case of discrete event simulations, leading to the use of the event-flow decomposition.

The next decision step has to do with the a priori knowledge (or absence of knowledge) of the tasks that need to be executed towards the solution of a problem. A priori knowledge implies the ability to statically partition the jobs at the data or functional level (linear decomposition). In the opposite situation, run-time partitioning has to be utilized.

The following sections describe each of the six patterns in detail. It should be noted that there is no strict separation between the different decomposition patterns. A problem can in general be decomposed in several different ways. The variety of patterns allows us to think about the parallelization problem from different perspectives.

### 2.3.1 Task parallelism

Many sequential codes are structured in modules that interoperate towards the solution of a problem. As an example, let us consider the main loop of a game:

```
while(true) {
    readUserInput();
    drawScreen();
    playSounds();
    strategize();
}
```

An easy approach to parallelism would be to assign each of the individual modules to a different compute node:

```
Tasks {
    while(true) {
        readUserInput();
        barrier();
    }
}
Tasks {
    while(true) {
        drawScreen();
        barrier();
    }
}
Tasks {
    while(true) {
        playSounds();
        barrier();
    }
}
Tasks {
    while(true) {
        strategize();
        barrier();
    }
}
```

The barrier synchronization primitive is supposed to ensure that all tasks coordinate together by forcing them to wait until all complete a loop before the next iteration begins.

As long as complex dependencies do not exist between the tasks, concurrent execution is possible. This is, however, a scheme that does not scale well with the number of compute nodes, as the maximum number of nodes cannot exceed the usually limited number of tasks.

### 2.3.2 Divide-and-conquer decomposition

A large collection of sequential algorithms are elegantly expressed recursively, i.e., the solution is expressed as the combination to the solutions of smaller disjoint sub-problems.

The sequence of steps for a typical divide-and-conquer algorithm is shown below:

```
// Input: A
// Output: A
if (A is a base case)
    return solution(A);
else
    split A into N subproblems B[N];
    for (int i = 0; i < N; i++)
        B[i] = DC(B[i]); // solve each subproblem
    return mergesolution();
}
```

A simple example is the top-down mergesort algorithm, partially shown in pseudocode below:

```
// Input: array A and endpoints st, end
mergesort(A, st, end) {
    if (st == end) {
        middle = (st+end) / 2;
        mergesort(A, st, middle);
        mergesort(A, middle+1, end);
        mergelists(A, st, middle, end);
    }
}
```

The mergelists call is the one that is actually doing the sorting, but the above listing reveals how the algorithm breaks up the input into ever decreasing size pieces that it subsequently joins together once they are sorted.

It should be stressed that the dependency graph, which allows us to explore the concurrency potential, does not coincide with the function call graph, so care should be exercised when such a graph is generated. Fig. 2.5 shows the sequence of calls made by a sequential program for sorting an array of eight items. The parallelism is revealed when the dependency graph between those function calls is drawn as shown in Fig. 2.6.

In general, the divide-and-conquer pattern is governed by the dynamic generation of tasks at run-time. The generation is performed until either we reach down to a

![](img/3bb2d26f75394d1c5a3c31f11b290faf_63_0.png)

FIGURE 2.5 Call graph for a sequential execution of the top-down mergesort algorithm for an input of eight items. The circled numbers next to each node represent the call order.
