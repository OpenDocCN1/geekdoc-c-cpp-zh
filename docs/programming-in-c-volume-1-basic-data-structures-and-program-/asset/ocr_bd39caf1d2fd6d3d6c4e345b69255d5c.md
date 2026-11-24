# 2.5.1.8 Summary of algorithm design procedures

Having considered the above cases, we have a comprehensive algorithm. Recall our design process and there are the following key steps:

+   1. Let n = 5: consider the process starting from a normal case.
+   2. S = 1, T = 1: determine initial values in algorithm.
+   3. T > n: determine the terminating condition of the algorithm.
+   4. n = 0, n = 1: consider corner cases.
+   5. n < 0: consider error handling.

In this example, we considered corner cases and error handling after we had set up the basic flow. It is clearer to solve problems step by step like we just did. Algorithm design cannot be done all at once. It is a process of improvement. Good algorithms cannot be created without effort and refinement. This is also true for problem-solving.

# 2.5.2 Algorithm analysis: Starting from corner cases

We designed our n! algorithm starting from normal cases in the last section. In fact, we may also look at corner cases first as shown in the example given further.

# 2.5.2.1 Problem description

# Neighboring zone problem

An n*m matrix is divided into t rectangle zones, each represented by a number between 1 and t. Cells in the same zone are all represented by the number of that zone. As can be seen from Figure 2.36, a 6*8 matrix is divided into eight zones labeled as 1 to 8. We say that two zones are neighbors if they share an edge. For example, zone 5 has six neighbors, namely, zones 1, 2, 3, 6, 7, and 8, whereas zone 4 is not its neighbor. Please design an algorithm to find all neighbors of zone k.

![](bbox=[0.172, 0.705, 0.893, 0.845])

Figure 2.36: Neighboring zone problem.