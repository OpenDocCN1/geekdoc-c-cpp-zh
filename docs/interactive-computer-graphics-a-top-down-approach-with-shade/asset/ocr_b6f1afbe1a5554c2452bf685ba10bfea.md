What relationship is there between the angles if v is not coplanar with the other vectors?

+   5.8 Consider all the combinations of near or far viewers, near or far light sources, flat or curved surfaces, and diffuse and specular reflections. For which cases can you simplify the shading calculations? In which cases does the use of the halfway vector help? Explain your answers.

+   5.9 Construct a data structure for representing the subdivided tetrahedron. Traverse the data structure such that you can Gouraud-shade the approximation to the sphere based on subdividing the tetrahedron.

+   5.10 Repeat Exercise 5.9 but start with an icosahedron instead of a tetrahedron.

+   5.11 Construct a data structure for representing meshes of quadrilaterals. Write a program to shade the meshes represented by your data structure.

+   5.12 Write a program that does recursive subdivisions on quadrilaterals and quadrilateral meshes.

+   5.13 Consider two materials that meet along a planar boundary. Suppose that the speed of light in the two materials are v<sub>1</sub> and v<sub>2</sub>. Show that Snell’s law is a statement that light travels from a point in one material to a point in the second material in the minimum time.

+   5.14 Show that the halfway vector h is at the angle at which a surface must be oriented so that the maximum amount of reflected light reaches the viewer.

+   5.15 Although we have yet to discuss frame-buffer operations, you can start constructing a ray tracer using a single routine of the form write_pixel(x, y, color) that places the value of color (either an RGB color or an intensity) at the pixel located at (x, y) in the frame buffer. Write a pseudocode routine ray that recursively traces a cast ray. You can assume that you have a function available that will intersect a ray with an object. Consider how to limit how far the original ray will be traced.

+   5.16 If you have a pixel-writing routine available on your system, write a ray tracer that will ray-trace a scene composed of only spheres. Use the mathematical equations for the spheres rather than a polygonal approximation.

+   5.17 Add light sources and shading to the maze program in Exercise 2.23.

+   5.18 Using the sphere-generation program in Appendix A as a starting point, construct an interactive program that will allow you to position one or more light sources and to alter material properties. Use your program to try to generate images of surfaces that match familiar materials, such as various metals, plastics, and carbon.

+   5.19 As geometric data pass through the viewing pipeline, a sequence of rotations, translations, scalings, and a projection transformation is applied to the vectors that determine the cosine terms in the Phong reflection model. Which, if any, of these operations preserve(s) the angles between the vectors? What are the implications of your answer for implementation of shading?