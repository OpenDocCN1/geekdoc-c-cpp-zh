# 3.13.18.1 CREATING A 3D CUBE AS AN STL IN PLAIN C

In this chapter, we will be generating a simple 3D cube and saving it as an STL (Stereolithography) file using the C programming language. The STL file format is commonly used for 3D printing and computer-aided manufacturing (CAM).

# Understanding the STL Format

STL files can have either a binary or an ASCII representation. In this chapter, we'll use the ASCII representation for simplicity. The ASCII STL file starts with the line `solid name` where `name` is the name of the object. This is followed by any number of triangles that make up the surface of the object. Each triangle is represented by:

stl:

```
facet normal ni nj nk
outer loop
vertex v1x v1y v1z
vertex v2x v2y v2z
vertex v3x v3y v3z
endloop
endfacet
```

where `(ni, nj, nk)` are the components of the normal to the triangle, and `(v1x, v1y, v1z)`, `(v2x, v2y, v2z)`, `(v3x, v3y, v3z)` are the 3D coordinates of the vertices of the triangle. The file ends with `endsolid name`.