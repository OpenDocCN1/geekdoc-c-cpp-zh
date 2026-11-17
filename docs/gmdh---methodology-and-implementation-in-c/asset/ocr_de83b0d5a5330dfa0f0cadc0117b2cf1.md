where: \(\vec{\mathbf{z}}_j^r, j=1, 2, \dots, g+f\) are vectors of the n-dimension, i.e., particular clusterizations; \(g\) is the number of the best particular clusterizations, which are passed from iteration to iteration, \(f\) is the number of clusterizations- "neighbors" of the best particular clusterization for the \((r-1)\), \(f \le g \times 2c\) clusterizations, where \(2c\) is the number of "neighbors" for one of the best clusterizations. For example, if the best clusterization contains five clusters, then for \(c=1\) clusterizations with the number of clusters \(k=4\) and \(k=6\) are the "neighboring" clusterizations. Let us denote:

\(\bar{\mathbf{G}}^r = [\bar{\mathbf{z}}_1^r \quad \bar{\mathbf{z}}_2^r \quad \cdots \quad \bar{\mathbf{z}}_j^r], \quad \bar{\mathbf{C}}^r = [\bar{\mathbf{z}}_{g+1}^r \quad \bar{\mathbf{z}}_{g+2}^r \quad \cdots \quad \bar{\mathbf{z}}_{g+f}^r]\)

The algorithm consists of the following steps:

Step 1: We fill the matrix with particular clusterizations \(\mathbf{Z}^\circ\):

\(\hat{\mathbf{Z}}^\circ = [\bar{\mathbf{G}}^\circ \quad \bar{\mathbf{C}}^\circ]\)

To this end we conduct: sequential normalization, forming the table of interpoint distances, forming the list of points pairs, ranking in ascending order of interpoint distances, partition the initial sampling into subsamplings \(A\) and \(B\), and the generation of clusters for subsamplings \(A\) and \(B\) are taken separately (by hierarchical, agglomerate or two-sided algorithm, \(k\)-means one or ISODATA).

We select from all the generated particular clusterizations, which hold the condition (7.12), the best \(g\) using the criterion (7.6). The best selected particular clusterizations ranked in ascending order of the value (7.6) are used in forming the matrix:

\(\bar{\mathbf{G}}^\circ = [\bar{\mathbf{z}}_1^\circ \quad \bar{\mathbf{z}}_2^\circ \quad \cdots \quad \bar{\mathbf{z}}_g^\circ]\)

The number of clusters in the best clusterizations is \(k^o(1), k^o(2), \dots, k^o(g)\).

The matrix \(\bar{\mathbf{C}}^\circ\) is formed from "neighbors" of the best particular clusterizations.

Step 2: We define the operator \(R\). For specified ways of normalization, the measure of similarity between objects, partitioning of the initial set into subsets \(A\) and \(B\), and the method of forming clusters, we generate particular clusterizations under the assumption that the number of actual existing clusters is equal to:

\(k^{r-1}(g) - c, \dots, k^{r-1}(g) - 1, k^{r-1}(g), k^{r-1}(g) + 1, k^{r-1}(g) + c\)

Among all the particular clusterizations generated according to the criterion (7.6), we select the best \(g\) clusterization.