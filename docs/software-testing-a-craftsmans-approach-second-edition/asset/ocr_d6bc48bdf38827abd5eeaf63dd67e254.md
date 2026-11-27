![](bbox=[0.31, 0.06, 0.75, 0.35])

Figure 15.8 n-connected threads.

# ## Definition

The threads T1 and T2 are:

+   0-connected if EI1 ∩ EI2 = ∅, EO1 ∩ EO2 = ∅, EI1 ∩ EO2 = ∅, and EO1 ∩ EI2 = ∅
+   1-connected if either EI ≠ ∅ or EO ≠ ∅
+   2-connected if either EI1 ∩ EO2 ≠ ∅ or EI2 ∩ EO1 ≠ ∅
+   3-connected if both EI1 ∩ EO2 ≠ ∅ and EI2 ∩ EO1 ≠ ∅

Compare this with the definition of n-connectedness in Chapter 4. There, we were concerned with relationships among pairs of nodes; here we are concerned with a relationship among threads. We can eliminate these somewhat overlapping definitions by constructing a rather elaborate directed graph in which nodes are threads from which the external inputs and outputs have been deleted, and edges connect threads according to the deleted external input and output places. Figure 15.8 shows such a graph for the composition in Figure 15.7. Notice how we see directly that the threads are 1-connected via the input place p1 and via the output places p3 and d4.

The definition of n-connectedness exactly addresses the ways in which threads can interact in the dynamic, single-processor quadrant. Only one thing is missing: just as with n-connectedness in an ordinary directed graph, the connectivity can be established by chains of threads instead of by adjacent threads as we have done here. (Imagine a call forwarding loop that involves a dozen phone subscribers in as many states.) In my personal testing experience, many of the problems described in field trouble reports were unexpected instances of 1-, 2-, or 3-connectedness among threads that were thought to be 0-connected.

The two forms of 1-connectedness among threads deserve special comment. When two threads are connected via a common input (event or data), the