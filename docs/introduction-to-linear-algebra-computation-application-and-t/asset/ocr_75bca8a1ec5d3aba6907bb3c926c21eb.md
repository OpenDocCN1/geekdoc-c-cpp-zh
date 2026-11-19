![](bbox=[0.1, 0.08, 0.9, 0.38])

Figure 6.12 On the left is the original data while on the right is the resulting sphered data.

# EXERCISES

+   1. Consider the following two dimensional data:

```
{ (0,0), (0,1), (1,1), (1,2), (2,3) }.
```

As was done in Example 6.6, sphere this data.

+   2. Consider the following three dimensional data:

```
{ (0,0,0), (0,1,1), (1,1,1), (1,2,1), (1,2,3) }.
```

As was done in Example 6.6, sphere this data.

+   3. Prove that for sphered data, Mahalanobis distance and Euclidean distance coincide.

# 6.7 FISHER LINEAR DISCRIMINANT FUNCTION

The Fisher LDF is one example of a linear discriminant function and has a very intuitive definition which we explain now. Consider two different classes of objects C1 and C2 each of which is represented by a data set of features. As a first step we shall project all the data in both classes onto a line thus creating univariate data P1 and P2. Figure 6.13 illustrates two classes with two possible lines (above) and their corresponding projections (below).