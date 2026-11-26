# # Chapter 16
Polygonal Techniques

> > It is indeed wonderful that so simple a figure
> as the triangle is so inexhaustible."
> > —Leopold Crelle

Up to this point, we have assumed that the model we rendered is available in exactly
the format we need, and with just the right amount of detail. In reality, we are
rarely so lucky. Modelers and data capture devices have their own particular quirks
and limitations, giving rise to ambiguities and errors within the data set, and so
within renderings. Often trade-offs are made among storage size, rendering efficiency,
and quality of the results. In this chapter we discuss a variety of problems that are
encountered within polygonal data sets, along with some of the fixes and workarounds
for these problems. We then cover techniques to efficiently render and store polygonal
models.

The overarching goals for polygonal representation in interactive computer graphics
are visual accuracy and speed. "Accuracy" is a term that depends upon the context.
For example, an engineer wants to examine and modify a machine part at interactive
rates and requires that every bevel and chamfer on the object be visible at every
moment. Compare this to a game, where if the frame rate is high enough, minor
errors or inaccuracies in a given frame are allowable, since they may not occur where
attention is focused, or may disappear in the next frame. In interactive graphics work
it is important to know what the boundaries are to the problem being solved, since
these determine what sorts of techniques can be applied.

The areas covered in this chapter are tessellation, consolidation, optimization,
simplification, and compression. Polygons can arrive in many different forms and usually
have to be split into more tractable primitives, such as triangles or quadrilaterals.
This process is called triangulation, or more generally, tessellation.1 Consolidation
is our term for the process that encompasses merging separate polygons into a mesh
structure, as well as deriving new data, such as normals, for surface shading. Op-
timization means ordering the polygonal data in a mesh so it will render more rapidly.
Simplification is taking a mesh and removing insignificant features within it. Com-

1 "Tessellation," with doubled l's, is probably the most frequently misspelled word in computer
graphics, with "frustum" a close second.