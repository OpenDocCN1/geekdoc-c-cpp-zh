# 22.13.4 k-DOP/k-DOP Intersection

The intersection test for a k-DOP with another k-DOP consists of only k/2 interval overlap tests. Klosowski et al. [910] have shown that, for moderate values of k, the overlap test for two k-DOPs is an order of magnitude faster than the test for two OBBs. In Figure 22.4 on page 946, a simple two-dimensional k-DOP is depicted. Note that the AABB is a special case of a 6-DOP where the normals are the positive and negative main axis directions. OBBs are also a form of 6-DOP, but this fast test can be used only when the two OBBs share the same axes.

The intersection test that follows is simple and extremely fast, inexact but conservative. If two k-DOPs, A and B (superscripted with indices A and B), are to be tested for intersection, then test all parallel pairs of slabs ($S_i^A$, $S_i^B$) for overlap, $s_i = S_i^A \cap S_i^B$ is a one-dimensional interval overlap test, which is solved with ease. This is an example of dimension reduction test, as the rules of thumb in Section 22.2.5 recommend. Here, a three-dimensional overlap test is reduced to k one-dimensional overlap tests.

If at any time $s_i = 0$ (i.e., the empty set), the BV's are disjoint and the overlap test is terminated. Otherwise, the slab overlap tests continue. If and only if all $s_i \neq 0$, $1 \le i \le k/2$, then the BVs are considered overlapping. According to the separating axis test (Section 22.2), one also needs to test an axis parallel to the cross product of one edge from each k-DOP. However, these tests are often omitted because they cost more than they give back in performance. Therefore, if the test below returns that the k-DOPs overlap, then they might actually be disjoint. Here is the pseudocode for the k-DOP/k-DOP overlap test:

```
kDOP.intersect(d_1^{A,min}, ..., d_n^{A,min}, d_1^{A,max}, ..., d_n^{A.max},
d_1^{B,min}, ..., d_n^{B,min}, d_1^{B,max}, ..., d_n^{B.max})
returns(((OVERLAP.DISJOINT));
1: for each i ∈ {1, ..., k/2}
2:   if(d_i^{B,min} > d_i^{A,max} or d_i^{A,min} > d_i^{B,max})
3:     return (DISJOINT);
4:   return (OVERLAP);
```

Note that only scalar values need to be stored with each instance of the k-DOP (the normals, n_i, are stored once for all k-DOP's since they are static). If the k-DOP's are translated by t^A and t^B, respectively, the test gets a bit more complicated. Project t^A onto the normals, n_1, e.g., p_i^A = t^A · n_i (note that this is independent of any k-DOP and therefore needs to be computed only once for each t^A or t^B) and add p_i^A to d_i^{A,min} and d_i^{A,max} in the if-statement. The same is done for t^B. In other words, a translation changes the distance of the k-DOP along each normal's direction.