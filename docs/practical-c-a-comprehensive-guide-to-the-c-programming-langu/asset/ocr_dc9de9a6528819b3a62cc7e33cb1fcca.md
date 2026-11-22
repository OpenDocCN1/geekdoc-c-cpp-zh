# # 3.13.17.1 SIMPLIFIED EXAMPLES OF OBJ IN PLAIN C

# ## Creating a 3D cube

In this chapter, we will explore the process of creating a simple 3D box (or cube) and saving it as an OBJ file, using the C programming language. An OBJ file is a standard 3D image format that can be exported and opened by various 3D image editing software.

OBJ files store information about 3D models. The information includes the positions of the vertices of the object, the texture coordinates, and the normals. In the case of our cube, the vertex information will be most relevant.

To create an OBJ file, we need to understand its structure. An OBJ file is a plain text file containing:

+   1. **Vertex positions**, denoted by `v x y z`, where x, y, and z are the 3D coordinates of a vertex.
+   2. **Vertex normals**, denoted by `vn x y z`, where x, y, and z are the 3D coordinates of a normal.
+   3. **Texture coordinates**, denoted by `vt u v w`, where u, v, and w are the 2D texture coordinates.
+   4. **Face elements**, denoted by `f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3 ...`, where `v`, `vt`, and `vn` are the indices of the vertex, texture, and normal respectively for each corner of a polygon face.

Here's a code example that will generate a 3D box and save it to an OBJ file: