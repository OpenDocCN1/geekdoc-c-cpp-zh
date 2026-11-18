![](bbox=[0.32, 0.11, 0.65, 0.23])

![](bbox=[0.32, 0.28, 0.94, 0.5])

# ## 9.8.4 Fractal Mountains

The best-known uses of fractals in computer graphics have been to generate mountains and terrain. We can generate a mountain with our tetrahedron-subdivision process by adding in a midpoint displacement. Consider one facet of the tetrahedron, as shown in Figure 9.28. First, we find the midpoints of the sides; then, we displace each midpoint, creating four new triangles. Once more, by controlling the variance of the random-number generator, we can control the roughness of the resulting object. Note that we must take great care in how the random numbers are generated if we are to create objects that are topologically correct and do not fold into themselves; see the suggested readings at the end of this chapter.

This algorithm can be applied equally well to any mesh. We can start with a flat mesh of rectangles in the x, z-plane, and subdivide each rectangle into four smaller rectangles, displacing all vertices upward (in the y-direction). Figure 9.29 shows one example of this process. Section 9.9 presents another approach that can be used for generating terrain.