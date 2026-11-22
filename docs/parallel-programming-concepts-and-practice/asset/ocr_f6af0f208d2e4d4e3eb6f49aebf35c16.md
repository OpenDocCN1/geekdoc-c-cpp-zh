# 6.6 TASK PARALLELISM (TREE TRAVERSAL)

Up to now, all presented OpenMP directives implemented a pretty static approach to parallelization. For example, they only work on loops with an iteration count known at least at runtime (mostly written as for-loops), and not for recursive algorithms or handling linked lists (mostly written as while-loops). To handle such use cases, there are OpenMP task directives, which are the closest mechanism to the explicit thread control and execution management explained previously in Chapter 4. They are available since OpenMP version 3.0 [9].

Tasks are basically parallel execution blocks that will be put into an execution queue and scheduled for execution by the current team of threads whenever they have idle capacities. Thus, the primarily visible aspect is task generation within the program, while task execution is performed “in the background,” hidden from the programmer. The task statements must occur within a parallel region to actually be executed by the corresponding team of threads. The task directive itself does not have an implicit barrier—there is either an implicit barrier at the end of the parallel region, or the programmer can set an explicit barrier for just the current task queue using #pragma omp taskwait, or by using the more general #pragma omp barrier.

The programmer has to pay attention that task creation is not accidentally performed in parallel without intent. This can be avoided by wrapping the task generation parts in #pragma omp single [nowait] clauses. A task directive can also contain any of the previously known data sharing attributes such as shared, private, and firstprivate. Since OpenMP version 4.0, data dependencies between different task executions can be specified using the depends modifier.

# TREE TRAVERSAL

In this example, we are going to use a (perfectly balanced) binary tree structure and perform some computationally intensive operations on the values of the nodes.

There are different ways to express such a tree data structure. One simple way is to just use an array and exploit the mathematical relations between indices of parents and children in each level of the tree. A tree of depth m can contain n = 2^m - 1 nodes. If the array representation assigns nodes in each level in a linear fashion, e.g. the root node in level 0 is at position 0, its two children in level 1 are at positions 1 and 2, and so on, there are simple formulas to calculate the indices of parents and children: parent(i) = floor(i/2), left_child(i) = 2i + 1, right_child(i) = 2(i + 1). Another way to express the tree structure is to store references (e.g. pointers) to children (and/or parents, depending on usage) within each node.

In this example, both approaches are present, since it is easier to initialize the nodes using an array and then attach the references to the child nodes.

```
#include <iostream>
#include <cstdint>
#include <cmath>

// hpc_helpers contains the TIMERSTART and TIMERSTOP macros
#include "../Include/hpc_helpers.hpp"

#define VALUE_T double
```