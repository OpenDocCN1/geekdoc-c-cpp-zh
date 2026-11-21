the results, but it should be stressed that callback functions should refrain from using CUDA functions.20

# 6.8 Graphs

A CUDA graph is a new way of submitting work to a GPU that consists of describing the operations that need to take place, including memory transfers and kernel launches, in the form of a graph. The graph nodes correspond to the operations and the edges to their dependencies. The benefit of using a CUDA graph is that once the graph is defined, CUDA enables a number of optimizations that are not possible to be implemented otherwise. A CUDA graph can minimize the setup time required to perform a series of computations on a GPU, while maximizing the concurrency by overlapping non-competing or dependent operations. It is an optimization strategy worth considering especially for operations which are repetitive.

Working with a CUDA graph requires three steps:

+   1. **Definition**: Describing the nodes and edges connecting them.
+   2. **Instantiation**: Performing the setup work associated with launching the graph. The result of this step is an *executable graph*.
+   3. **Execution**: An executable graph can be launched into a stream like any other regular operation.

During the definition phase, one can declare the nodes and their dependencies, either separately (nodes followed by edges) or jointly. The node types supported are:

+   - kernel,
+   - host function call,
+   - memory copy,
+   - memory initialization (e.g., cudaMemset),
+   - a child graph (graphs can be nested),
+   - an empty node (placeholder for establishing dependencies).

A graph can be created in two ways:

+   **(a)** by using the graph API or
+   **(b)** by capturing a stream.

The first method is the most powerful and expressive of the two, but it also requires substantial programmer effort. The second one provides most of the graph benefits with minimum code, but because the graph is implicitly generated, it is typically suboptimal.