Complex combined knowledge can be obtained by considering all of the single dimension sensitivities simultaneously. From the above set of results, it is recommended to further increase the weight for Classifier 3 and leave the weight for Classifier 1 nearly steady. This approach was tested by successively changing the overall weights from (0.35, 0.25, 0.40) to (0.35, 0.20, 0.45), and so on, to (0.35, 0.00, 0.65). Among these, an optimal weighting of (0.35, 0.00, 0.65) was found for Classifiers (1, 2, 3) with an overall classification accuracy of 0.89.

Important considerations when deploying or considering deploying this pattern are talled in Table 6.34.

# 6.4.6 Regional Optimization (Extended Predictive Selection)

The next pattern is also concerned with “introspective meta-algorithms,” in which the meta-algorithmic pattern may be modified based on the statistics of the input. In the Regional Optimization pattern, however, individual generators are tuned for subclasses of the overall task. As a consequence, different meta-algorithm configurations (combinations of generators and maybe even different patterns altogether) will be deployed for different subsets of the input. This is related to, and based in part upon, the Predictive Selection (Section 6.2.4) pattern. However, for this pattern, the classes of input data are not based on human-defined classes, but are instead defined so as to be separately relevant to two or more meta-algorithmic patterns.

The Regional Optimization pattern is shown in Figure 6.22. The training and run-time phases are straightforward. Training content is collected for every generator during the training phase. Training data is assigned to different classes and the appropriate meta-algorithmic patterns are

![](bbox=[0.15, 0.525, 0.85, 0.855])

Figure 6.22 Regional Optimization (third-order meta-algorithmic pattern)