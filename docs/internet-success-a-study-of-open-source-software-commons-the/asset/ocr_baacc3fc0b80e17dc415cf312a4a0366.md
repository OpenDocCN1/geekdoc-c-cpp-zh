calculate the misclassification rate for the predicted out-of-bag observations versus the original observations. Fourth, for each tree in the forest, calculate a misclassification rate for a modified data set, where values of a particular variable have been randomly permuted among projects. Then compare the average misclassification rates for the original data sets and the ones (which include the permuted variables). The larger the difference in the misclassification rate for a variable, the more important that variable. Similarly, changes in the Gini index, used to maximize homogeneity in the dividing process, indicate relative variable importance. Variables whose values have been permuted with little effect on misclassification rates and Gini index are less significant.

# What We Discovered from Our Analysis of SF Data Alone

Three members of our research team spent almost a year preparing the data, undertaking a classification tree and VIP analysis to look at success and abandonment in, respectively, the initiation and growth stage, and then writing this chapter and the online appendixes 8.1–8.3 that explain the data along with the results. Our analysis used only the data found on SF in 2006 and the variables derived from that data as described above. We show examples of the classification tree and VIP output from the initiation stage analyses in figures 8.2 and 8.3 (respectively, classification tree and VIP),

![](bbox=[0.14, 0.53, 0.85, 0.86])

Figure 8.2 An example of an initiation stage classification tree using sampling strategy 2 (see table 8.5)