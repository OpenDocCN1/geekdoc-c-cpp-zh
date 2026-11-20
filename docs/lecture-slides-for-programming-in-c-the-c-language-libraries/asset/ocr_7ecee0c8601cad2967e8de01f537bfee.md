+   - Halfedge type represents halfedge in polyhedral surface
+   - actual class type to which Halfedge corresponds depends on choice of PolyhedronItems template parameter for Polyhedron_3 class
+   - depending on actual class type to which Halfedge refers, level of functionality offered by Halfedge class may differ (e.g., available function members may differ)
+   - each halfedge directly associated with one vertex and one facet, referred to as incident vertex and incident facet, respectively
+   - **incident vertex** is vertex at *terminal end* of halfedge
+   - **incident facet** is facet to *left* of halfedge

![](bbox=[0.24, 0.64, 0.86, 0.91])