Piece-wise linear approximations of the “in RAM” and “out of core” costs for each node are combined with a mixed-integer linear programming approach to produce a multi-installment delivery schedule in [46].

# 11.4 DLTlib: a library for partitioning workloads

A large number of application scenarios have been studied over the years under the prism of DLT. In the previous sections we explored two relatively straightforward cases that illustrate the analysis approach and challenges involved. In this section we present a software library that can assist in the application of the work that has been done over the years, without the need for a programmer to implement the “scary” looking equations.

Our DLTlib library incorporates only a subset of the published results, but because it is released under the GNU GPL V3 Open Source Software License, it can serve as a starting point for anyone willing to experiment and/or augment it.

DLTlib operations depend on two classes/structures: Node, which represents a computing node and contains as data members all the node-specific information needed, and class Network, which is supposed to be a container of Node instances. The Network class provides all the methods that calculate the partitioning of a load based on the problem circumstances. Node instances are connected with a parent–child relationship to form a multi-level tree, although most of the supplied methods can operate on single-level trees only.

Appendix G contains detailed information about the functionality provided by DLTlib. In this section we describe the basic steps needed for incorporating it in a project, which include the following:

+   1. Declare an instance of the Network class.
+   2. Add to the Network instance all the compute nodes that make up the parallel machine. These nodes are assumed to be organized in a tree. The first node to be inserted should be the root of the tree. The insertion requires the specification of the node-specific attributes, i.e., p_i, l_i, and ε_i.
+   3. Call a Network method to solve the partitioning problem. Any application-specific parameters (e.g., L, a, b, etc.) are passed at this point to the library.
+   4. Iterate over the Network’s collection of Node structures to query about their assigned part.

As an example we will use the problem of image registration, i.e., finding among a pool of images the one that best suits a target image (this is a common problem in medical informatics). This is an application that can be parallelized by following the map-reduce pattern (see Section 2.4.4), where the “mapping” step involves the calculation of comparison metrics between the target and each pool image, while the reduction step involves the selection of the best image. We will ignore the reduction step in our partitioning as it is typically substantially smaller in cost than the mapping step.