
Multi-dimensional scaling (MDS) (Cox and Cox, 1994) and locally linear embedding (Roweis and Saul, 2000) are two other feature derivation processes.

The third method for dimensionality reduction, clustering, has been already addressed in light of k-means clustering, k-nearest neighbor (k-NN) clustering, and GMMs. As will be shown later in this chapter, a specific criterion, the F-score, can be used to decide whether or not to cluster.

Dimensionality reduction is important for several reasons. First off, in reducing the set of features on which regression, classification, and other machine learning tasks are based, it allows better compression of the data. Secondly, in reducing the correlation and/or dependency among the features, dimensionality reduction may make the system less sensitive to noise. Thirdly, dimensional reduction results in improved retrieval efficiency during querying.

## 1.6.6 Optimization and Search

Optimization is the process whereby, with a certain confidence, the best possible outcome for a system is obtained. Typically, a function of the output—for example, the cost of the system components, the cost of the processing, or the cost of correcting system errors—is to be optimized. For cost, the optimization is usually a minimization. Introductory calculus tells us that a smooth function can be effectively searched for its local optima using the gradient, or Jacobian operator. The steepest descent approach updates the vector x as follows:

```
x_{k+1} = x_k - \Delta_k \nabla f(x_k)
```

where \Delta_k is the distance to travel in the direction from x_k to x_{k+1} in order to reach a minimum. A related approach, which effectively uses the gradient descent method to create a trust region for a least squares approach, is the Levenberg–Marquardt algorithm (Levenberg, 1944). The conjugate gradient method is often a significant improvement on these methods, however, since it moves in conjugate directions sequentially—thereby avoiding consecutive small steps in the same direction.

For each of these approaches, one concern is that the gradient cannot move the vector x from the zone of a local optima. No method for searching other neighborhoods in the output space is provided. Thus, it is not unreasonable to combine such an optimization approach with a “location generator” that seeds an appropriate set of points in x to provide statistical confidence that an overall optimum has been achieved. This is illustrated in Figure 1.12, in which sufficient starting points exist to allow the finding of the overall optimum.

In later chapters of this book, first derivative approaches will largely focus on sensitivity analysis problems. However, it should be noted that the same concern applies to sensitivity analysis problems as do to the more general optimization problems. Namely, the input space must be seeded with a sufficient number of starting points to allow the overall optima to be found.

Another important machine intelligence system approach to optimization is search. The path to success is implicit in the grid pattern of seeded starting points in Figure 1.12. As the spacings between starting points, or nodes, in the grid become smaller, the odds of missing the overall optima also become smaller. Only optima with contours having effective radii of

![](img/d287117231c28448f19c5a04242ad440_34_0.png)

Figure 1.12 Example of an output space with sufficient seeding of starting points {x_i}. These are arranged in the grid (circles). The outer contours of regions for local optimization are shown in ovals. Half of the starting points belong to one of the local optima contours, and the average contour spans 1.25 of the starting points. It is highly unlikely that none of the starting points will reside inside the contour of the overall optimum.

less than 70.7% of the internode distance could be unseeded. Assuming that the grid of seeded nodes is sufficient, therefore, the optima (or near-optima) can be found through an exhaustive search of the output values for all of the nodes. This search can be augmented by gradient methods as described above to find the optima around each of the nodes.

Another important use for search in machine intelligence is in optimizing pathways. Minimum pathways are important in network, traffic, and other multi-step processes. The benchmark for optimizing pathways, as for search, is exhaustive search, in which every possible pathway is attempted. Of course, this is hugely expensive computationally, even for a massive and massively parallel computing environment. The number of possible pathways, N_pp, for an N-node set of locations is given by

```
N_pp = \frac{(N - 1)!}{2}
```

As N increases to more than a trivial problem space, the number of pathways becomes unwieldy for the exhaustive search approach. As a consequence, effective means for searching a subset of the possible pathways must be selected. In Simske and Matthews (2004), several methods for selecting the next node in a pathway were given. One was termed the “lowest remaining distance” strategy, which is also known as the greedy search approach (Marsland, 2009). This approach often results in excessive distances for the last few node–node transitions. Another approach was termed the “centroid + clockwise traversal” method, which rotates around the centroid of all the nodes to the nearest—by angular value—node from the current node. This method is readily extended to a hybrid clustering/clockwise traversal approach that effectively introduces supernodes that are internally sequential. A final method mentioned in Marsland (2009) is the hill climbing approach, in which pairs of nodes are randomly swapped to see if improvements can be made over the best current set of pathways. This approach naturally leads to genetic algorithm approaches, which are described in Section 1.7.2.

## 1.7 Artificial Intelligence

In this overview chapter, artificial intelligence approaches are collectively viewed as machine reasoning systems in which architecture of the connections is allowed to optimize without regard to a specific guiding formula or expert system rule set. Neural networks, which trade off architectural complexity with convergence speed, are overviewed first. Next, genetic algorithms are introduced and shown to be effective for searching a very large input space with a relatively small number of trials. We conclude this section with an overview of Markov methods, which are “memoryless” approaches in which the next state depends only on the current state.

### 1.7.1 Neural Networks

The term “neural network,” or more correctly, “artificial neural network” (ANN), implies a system whose architecture is inspired by one or more physiological neural networks. While this may be the case in some instances, for the general case this is not an accurate representation of how ANNs are designed.

The human cerebral cortex, for example, is largely comprised six layers of neurons, with widely different relative layer thicknesses when comparing the different cortical lobes: frontal, parietal, temporal, and occipital (Kandel, Schwartz, and Jessell, 2000). This relatively structured architecture, however, is far different from that of the hippocampus—a brain structure associated with the incorporation of memory—or that of the cerebellum, a three-layered brain region containing more than half of the brain’s neurons. The modal neuron in the brain makes thousands of synaptic connections to other neurons. These connections are characterized by the effects of released neurotransmitters on the postsynaptic neurons. These effects can be excitatory or inhibitory, synergistic or antagonistic, short-termed or long-termed, persistent or habituated, and even result in distinct effects on different postsynaptic neurons. Synaptic (and dendritic) projections can be local, into adjoining layers, or to distant brain regions. In other words, brain architecture is both complex and diverse.

Learning in the brain is also complex and diverse. The efficacy of synapses, resulting in stronger or weaker influence on the postsynaptic neuron, can be altered through changes in neurotransmitter release, changes in neurotransmitter reuptake or removal from the synapse, changes in the morphology of the synapses, and changes in the number of synapses, depending on the strength and length of the reinforcement provided for a given connection. At a more macroscopic level, brain learning is also complex and diverse. Neural pathways are often carved rather than assembled—think of Michelangelo’s David and not Picasso’s Baboon and Young. This carving not only reinforces certain behaviors or preserves certain thoughts but also removes other behaviors and thoughts. This is in fact termed neural sculpting, and this too is not a uniform process throughout the brain; for example, it creates longer-lasting information pathways in the cerebral cortex than those in the hippocampus.

Let us compare these nature-made neural networks (NNN) to the artificial ones. For this comparison, the ANN of choice will be the multi-layer perceptron, or MLP, of Rumelhart,
