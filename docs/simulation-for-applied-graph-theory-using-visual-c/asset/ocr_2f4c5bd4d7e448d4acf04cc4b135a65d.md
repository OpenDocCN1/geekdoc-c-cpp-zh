having the minimum angle in the triangle as large as possible. Note that elements with a long, stretched, or skinny shape must be avoided for mesh generation. However, in some special cases, such as in the application of anisotropic simulation, elements with length and stretch are needed at some predefined area of computational domain.

# ## 7.3.1 Triangulating a Set of Points

The triangulation of a set of nodes in a plane can be defined as follows:

Let V become a finite set of nodes in a plane. A simplicial complex T is a triangulation of V such that

+   1. V is the set of nodes in T
+   2. The union of all the simplices in T is the convex hull of V

Figure 7.10 illustrates an example of triangulation of a set of nodes in a plane. The figure shows a total of 10 points where these points are the set of nodes in T such as V = {v_i} for i = 1, 2,..10. The total number of triangular elements in this example is 11 and the total number of edges is 20. Each triangular element has three nodes connected to each other as follows:

| Element 1 = [v1, v2, v4] | Element 2 = [v1, v4, v5] | Element 3 = [v1, v5, v6] |
| :--- | :--- | :--- |
| Element 4 = [v2, v4, v5] | Element 5 = [v2, v5, v6] | Element 6 = [v2, v6, v7] |
| Element 7 = [v2, v7, v8] | Element 8 = [v2, v8, v9] | Element 9 = [v2, v9, v10] |
| Element 10 = [v2, v10, v11] | Element 11 = [v2, v11, v3] | |

One of the well-known approaches to having an optimal mesh triangulation is Delaunay triangulation [1], created by Nikolaevich Delone, a Russian mathematician. He discovered the regular partitioning of the domain and the theory of Dirichlet partition or Voronoi diagram. One important criterion of Delaunay triangulation is the circumcircle properties in which it strictly sets that the nodes of a triangular element lie exactly in a circle and at the same time there will be no other nodes or points that lie in the same circle.

![](bbox=[0.35, 0.66, 0.65, 0.88])

**FIGURE 7.10** Triangulation of 10 elements for 11 random nodes.