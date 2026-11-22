
the normal's vector.

obj:

```
vn 0.0000 1.0000 0.0000
vn -1.0000 -0.0000 -0.0000
```

- Texture Coordinates: Texture coordinates are defined using the `vt` keyword, followed by the u and v coordinates (and optionally a w coordinate, for 3D textures).

obj:

```
vt 0.500 1
vt 1 0
```

- Faces: Faces are defined using the `f` keyword followed by a series of vertex, texture and normal indices that define the polygon. For example:

obj:

```
f 1/1/1 2/2/1 3/3/1
f 3/1/2 4/2/2 5/3/2
```

Each number in the series corresponds to an index in the previously defined lists of vertices, textures and normals. The indices are 1-based, not 0-based (so the first vertex is 1, not 0).

## Considerations When Using OBJ Files

While the OBJ file format is straightforward and easy to use, it does have some limitations. It's a geometry-definition format, so it doesn't include scene information (like cameras or lights), animation data, or advanced shading or rendering attributes. For complex scenes and animations, a more feature-rich format like FBX or COLLADA may be more appropriate.

Also, because OBJ files are text-based, they can get quite large for complex models. Some programs use binary formats for efficiency, but these are not standard and not as widely supported.

In conclusion, the OBJ file format is a useful and simple format for 3D geometry. It's widely supported, easy to understand and use, and is a good choice for basic 3D modeling tasks.

## 3.13.17.1 SIMPLIFIED EXAMPLES OF OBJ IN PLAIN C

### Creating a 3D cube

In this chapter, we will explore the process of creating a simple 3D box (or cube) and saving it as an OBJ file, using the C programming language. An OBJ file is a standard 3D image format that can be exported and opened by various 3D image editing software.

OBJ files store information about 3D models. The information includes the positions of the vertices of the object, the texture coordinates, and the normals. In the case of our cube, the vertex information will be most relevant.

To create an OBJ file, we need to understand its structure. An OBJ file is a plain text file containing:

1. **Vertex positions**, denoted by `v x y z`, where x, y, and z are the 3D coordinates of a vertex.
2. **Vertex normals**, denoted by `vn x y z`, where x, y, and z are the 3D coordinates of a normal.
3. **Texture coordinates**, denoted by `vt u v w`, where u, v, and w are the 2D texture coordinates.
4. **Face elements**, denoted by `f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3 ...`, where `v`, `vt`, and `vn` are the indices of the vertex, texture, and normal respectively for each corner of a polygon face.

Here's a code example that will generate a 3D box and save it to an OBJ file:

```c
#include <stdio.h>

void write_obj_file(const char *filename) {
    FILE *file = fopen(filename, "w");

    if (file == NULL) {
        printf("Error: unable to open file for writing\n");
        return;
    }

    // Vertex positions
    const float cube_vertices[8][3] = {
        {-0.5f, -0.5f, 0.5f},
        {0.5f, -0.5f, 0.5f},
        {0.5f, 0.5f, 0.5f},
        {-0.5f, 0.5f, 0.5f},
        {-0.5f, -0.5f, -0.5f},
        {0.5f, -0.5f, -0.5f},
        {0.5f, 0.5f, -0.5f},
        {-0.5f, 0.5f, -0.5f}
    };

    for (int i = 0; i < 8; i++) {
        fprintf(file, "v %f %f %f\n", cube_vertices[i][0], cube_vertices[i][1], cube_vertices[i][2]);
    }

    // Faces
    const int cube_faces[12][3] = {
        {1, 2, 3},
        {1, 3, 4},
        {5, 8, 7},
        {5, 7, 6},
        {1, 5, 6},
        {1, 6, 2},
        {2, 6, 7},
        {2, 7, 3},
        {3, 7, 8},
        {3, 8, 4},
        {4, 8, 5},
        {4, 5, 1}
    };

    for (int i = 0; i < 12; i++) {
        fprintf(file, "%d %d %d\n", cube_faces[i][0], cube_faces[i][1], cube_faces[i][2]);
    }

    fclose(file);
}

int main() {
    write_obj_file("cube.obj");
    return 0;
}
```

This code defines the vertex positions and faces of a 3D box and writes them to an OBJ file named "cube.obj". Note that the indices in the `cube_faces` array are 1-based as per the OBJ file format convention.

By running this program, you'll create an OBJ file representing a 3D box. You can view this file with any 3D modeling software that supports the OBJ format.

### Creating a 3D Sphere

In this chapter, we will delve into how to generate a 3D sphere in C and then write the data to an OBJ file.

Firstly, we need to generate points on the sphere. We can do this by varying the azimuthal (θ) and polar (φ) angles, generating Cartesian coordinates (x, y, z) from these angles. We'll generate these points in a grid, with varying θ and φ, and then construct triangles from these points to form the mesh. Let's get started with the code:

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define PI 3.14159265358979323846

// Function to write the vertices of the sphere to the OBJ file
void write_vertices(FILE *file, double radius, int divisions) {
    double theta, phi; // Azimuthal and Polar angles
    double x, y, z; // Cartesian coordinates

    for (int i = 0; i <= divisions; i++) {
        theta = i * 1.0 / divisions * PI; // Range of theta: [0, PI]

        for (int j = 0; j < 2 * divisions; j++) {
            phi = j * 1.0 / divisions * PI; // Range of phi: [0, 2PI]

            x = radius * sin(theta) * cos(phi);
            y = radius * sin(theta) * sin(phi);
            z = radius * cos(theta);

            fprintf(file, "v %f %f %f\n", x, y, z);
        }
    }
}

// Function to write the faces of the sphere to the OBJ file
void write_faces(FILE *file, int divisions) {
    int k1, k2;

    for (int i = 0; i < divisions; i++) {
        for (int j = 0; j < 2 * divisions; j++) {
            k1 = i * (2 * divisions + 1) + j + 1;
            k2 = k1 + 2 * divisions + 1;

            fprintf(file, "f %d %d %d\n", k1, k2, k1 + 1);
            fprintf(file, "f %d %d %d\n", k1 + 1, k2, k2 + 1);
        }
    }
}

// Function to generate the OBJ file for the sphere
void generate_sphere_obj(double radius, int divisions, const char *filename) {
    FILE *file = fopen(filename, "w");

    if ((file)) {
        fprintf(stderr, "Unable to open file %s\n", filename);
        exit(1);
    }

    write_vertices(file, radius, divisions);

    // write_faces(file, divisions);

    fclose(file);
}

int main() {
    generate_sphere_obj(1.0, 40, "sphere.obj");
    return 0;
}
```

This code creates an OBJ file that describes a 3D sphere. The `write_vertices` function writes the vertices of the sphere to the OBJ file, while the `write_faces` function writes the faces of the sphere to the OBJ file.

Please note that this is a simple example and doesn't include writing normals or texture coordinates, which you might need depending on your use case. Also, this code doesn't generate a perfect sphere; the quality of the sphere depends on the divisions parameter. The higher the divisions value, the better the sphere will look, but it will also increase the computational cost and the size of the resulting OBJ file.

This code will work for simple visualizations or for getting started with 3D programming, but for production-quality 3D graphics, you might need to use a full-featured 3D library or engine.

## 3.13.17.2 CREATING OBJ WITH CGLM LIBRARY

The CGLM library (short for C OpenGL Mathematics) is a high-performance library created specifically for computer graphics applications. As the name suggests, CGLM is written in C and aims to provide a C-friendly interface for GLM, a popular graphics math library for C++. CGLM offers an efficient and intuitive interface for performing operations that are crucial in computer graphics. This includes operations on vectors and matrices, as well as transformations like scaling, rotating, and translating objects in 3D space.

### Understanding the CGLM Library

Let's start by understanding what the CGLM library provides to its users. The most fundamental entities in computer graphics are vectors and matrices, and CGLM provides comprehensive support for these.

1. **Vectors:** CGLM provides types and functions for 2D, 3D, and 4D vectors. For instance, `vec3` is a type representing a 3D vector. You can perform common operations like addition, subtraction, dot product, and cross product between vectors.

2. **Matrices:** Similarly, CGLM supports 2x2, 3x3, and 4x4 matrices with types like `mat3` and `mat4`. Apart from basic operations like addition, subtraction, and multiplication, you can also calculate the determinant, inverse, and transpose of a matrix.

3. **Transformations:** CGLM provides functions to generate transformation matrices for common operations like scaling, rotation, and translation. You can also create perspective and orthogonal projection matrices.

4. **Quaternions:** CGLM also supports quaternions, which are very useful for representing rotations in 3D space.
