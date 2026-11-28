# Definition of problem

We want to calculate some statistic on panel data. The calculation amounts to

\(\sum_{i=1}^K f(X_i)\)

where the sum is performed across panels, and \(X_i\) is the data matrix for panel \(i\). For instance, given the example in the previous section

\(X_1 = \begin{bmatrix} 4.2 & 3.7 \\ 3.2 & 3.7 \\ 9.2 & 4.2 \end{bmatrix}\)

and \(X_2\) is a similarly constructed \(2 \times 2\) matrix.

Depending on the nature of the calculation, there will be problems for which

+   1. we want to use all the panels,
+   2. we want to use only panels for which there are two or more observations, and
+   3. we want to use the same number of observations in all the panels (balanced panels).

In addition to simple problems of the sort,

\(\sum_{i=1}^K f(X_i)\)

you may also need to deal with problems of the form,

\(\sum_{i=1}^K f(X_i, Y_i, ...)\)

That is, you may need to deal with problems where there are multiple matrices per subject.

We use the sum operator purely for illustration, although it is the most common. Your problem might be

\(F(X_1, Y_1, ..., X_2, Y_2, ...)\)

# Preparation

Before using the functions documented here, create a matrix or matrices containing the data. For illustration, it will be sufficient to create \(V\) containing all the data in our example problem: