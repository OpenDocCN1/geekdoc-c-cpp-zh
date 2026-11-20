# Geometric Streams and Coresets

> The notes for this unit are in reasonable shape but I am not done vetting them. There may be instances of slight errors or lack of clarity. I am continually polishing these notes and when I've vetted them enough, I'll remove this notice.

# 12.1 Extent Measures and Minimum Enclosing Ball

Up to this point, we have been interested in statistical computations. Our data streams have simply been "collections of tokens." We did not care about any structure amongst the tokens, because we were only concerned with functions of the token frequencies. The median and selection problems introduced some slight structure: the tokens were assumed to have a natural ordering.

Streams represent data sets. The data points in many data sets do have natural structure. In particular, many data sets are naturally geometric: they can be thought of as points in R^d, for some dimension d. This motivates a host of computational geometry problems on data streams. We shall now study a simple problem of this sort, which is in fact a representative of a broader class of problems, namely, the estimation of extent measures of point sets.

Broadly speaking, an extent measure estimates the "spread" of a collection of data points, in terms of the size of the smallest object of a particular shape that contains the collection. Here are some examples.

+   - Minimum bounding box (two variants: axis-parallel or not)
+   - Minimum enclosing ball, or MEB
+   - Minimum enclosing shell (a shell being the difference of two concentric balls)
+   - Minimum width (i.e., min distance between two parallel hyperplanes that sandwich the data)

For this lecture, we focus on the MEB problem. Our solution will introduce the key concept of a coreset, which forms the basis of numerous approximation algorithms in computational geometry, including data stream algorithms for all of the above problems.

# 12.2 Coresets and Their Properties

The idea of a coreset was first formulated in Agarwal, Har-Peled and Varadarajan [AHPV04]; the term "coreset" was not used in that work, but became popular later. The same authors have a survey [AHPV05] that is a great reference on the subject, with full historical context and a plethora of applications. Our exposition will be somewhat specialized to target the problems we are interested in.