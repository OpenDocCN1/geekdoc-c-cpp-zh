+   * *Vertex* type represents vertex in polyhedral surface

+   * actual class type to which *Vertex* corresponds depends on choice of *PolyhedronItems* template parameter for *Polyhedron_3* class

+   * depending on actual class type to which *Vertex* refers, level of functionality offered by *Vertex* class may differ (e.g., available function members may differ)

+   * *Vertex* class may contain following optional information:
+     * point (corresponding to vertex position)
+     * handle for halfedge that is incident on vertex

+   * some member functions in *Vertex* class provide access to halfedge-around-vertex circulator

+   * halfedge-around-vertex circulator may be either forward or bidirectional