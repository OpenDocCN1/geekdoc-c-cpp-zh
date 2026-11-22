

## 在您的 C 代码中使用 CGLM

让我们来看一个综合示例，该示例利用 CGLM 库的各个方面。该程序为 3D 立方体编写一个 .obj 文件，对立方体顶点应用缩放和旋转变换：

C:

```c
#include <stdio.h>
#include <cglm/cglm.h>

void write_obj_file(const char *filename) {
    FILE *file = fopen(filename, "w");

    if (file == NULL) {
        printf("Error: unable to open file for writing\n");
        return;
    }

    // Vertex positions
    vec3 cube_vertices[8] = {
        {-0.5f, -0.5f, 0.5f},
        {0.5f, -0.5f, 0.5f},
        {0.5f, 0.5f, 0.5f},
        {-0.5f, 0.5f, 0.5f},
        {-0.5f, -0.5f, -0.5f},
        {0.5f, -0.5f, -0.5f},
        {0.5f, 0.5f, -0.5f},
        {-0.5f, 0.5f, -0.5f}
    };

    vec3 scale = {2.0f, 2.0f, 2.0f}; // scale factor

    // Define a rotation matrix
    mat4 rotate;
    glm_rotate_make(rotate, glm_rad(45.0f), (vec3){0.0f, 1.0f, 0.0f});
    for (int i = 0; i < 8; i++) {
        glm_vec3_mul(cube_vertices[i], scale, cube_vertices[i]);
        glm_mat4_mulv3(rotate, cube_vertices[i], 1.0f, cube_vertices[i]); // apply rotation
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
        fprintf(file, "f %d %d %d\n", cube_faces[i][0], cube_faces[i][1], cube_faces[i][2]);
    }

    fclose(file);
}

int main() {
    write_obj_file("cube.obj");
    return 0;
}
```

这段代码很好地展示了如何利用 CGLM 来创建、转换和处理 3D 对象。凭借其丰富的功能和用户友好的界面，CGLM 使得使用 C 语言进入计算机图形学的世界比以往任何时候都更容易。

## 3.13.18 STL（立体光刻）格式

STL（立体光刻）文件格式是 3D 建模、打印和计算机辅助设计（CAD）领域的基石。在本章中，我们将研究 STL 文件的组成、结构以及创建和操作它们的过程。

### 1. STL 文件的结构：

STL 文件格式的主要目的是将 3D 模型表示为一系列三角形面。每个面由一个法线向量（指示朝外方向）和三个顶点（三角形的角）定义。这种三角化表示可以模拟任何 3D 形状，尽管效率因对象的复杂性而异。

### 2. STL 文件的类型：

STL 文件有两种形式：ASCII 和二进制。两种形式携带相同的数据，但呈现方式不同。ASCII STL 文件可由人类读取，相对容易处理，但占用空间显著更大。相比之下，二进制 STL 文件更节省空间，但由于其不可读性，可能会带来额外的挑战。

### 3. STL 文件的解剖结构：

STL 文件由多个部分组成，每个部分在定义 3D 模型中发挥独特的作用。结构如下：

- a. 头部：头部占用 80 个字符，通常包含文件的元数据，例如名称或创建者。但是，这些数据并非强制要求，许多应用程序会忽略它。

- b. 面数量：头部之后是一个 4 字节整数，表示文件中包含的面（三角形）数量。

- c. 面数据：每个面由 12 个浮点数表示：3 个用于法线向量，3 个用于三角形的每个顶点。每个浮点数为 4 字节，每个面总计 48 字节。

- d. 属性字节数：每个面以 2 字节的“属性字节数”结束。在常规 STL 文件中，此属性通常为零，因为 STL 本身不支持面属性。但是，某些软件应用程序使用它来存储额外数据。

### 4. 创建 STL 文件：

创建 STL 文件涉及写入头部、指定面数量，然后记录每个面的数据。这通常以二进制形式完成以确保空间效率。在存储浮点数时，应正确处理字节序——STL 格式采用小端字节序。

### 5. 结论：

STL 格式是一种强大且简单的存储 3D 模型数据的方式。尽管它不包含某些现代格式的功能（如纹理、颜色或材质属性），但其简单性和广泛接受度使其成为一种值得理解的关键格式。

在下一章中，我们将深入探讨 STL 文件的实际应用和操作。从理解二进制文件 I/O 的细微差别到培养对 3D 数据操作的理解，我们将踏上一段富有启发性的旅程。那么，让我们继续前进！

## 3.13.18.1 在纯 C 中创建 3D 立方体作为 STL

在本章中，我们将使用 C 编程语言生成一个简单的 3D 立方体，并将其保存为 STL（立体光刻）文件。STL 文件格式通常用于 3D 打印和计算机辅助制造（CAM）。

### 了解 STL 格式

STL 文件可以是二进制或 ASCII 表示。在本章中，为了简单起见，我们将使用 ASCII 表示。ASCII STL 文件以行 `solid name` 开头，其中 `name` 是对象的名称。之后是构成对象表面的任意数量的三角形。每个三角形由以下内容表示：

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

其中 `(ni, nj, nk)` 是三角形法线的分量，`(v1x, v1y, v1z)`、`(v2x, v2y, v2z)`、`(v3x, v3y, v3z)` 是三角形顶点的 3D 坐标。文件以 `endsolid name` 结束。

### 在 STL 格式中制作 3D 立方体

立方体由 6 个正方形面组成，每个面可以分为 2 个三角形。因此，立方体可以用 12 个三角形表示。我们可以计算这些三角形的顶点和法线，并将其写入 STL 文件。

以下是如何实现的示例：

C:

```c
#include <stdio.h>

void write_stl_file(const char *filename) {
    FILE *file = fopen(filename, "w");

    if (file == NULL) {
        printf("Error: unable to open file for writing\n");
        return;
    }

    // The 8 vertices of the cube
    const float vertices[8][3] = {
        {-0.5f, -0.5f, -0.5f},
        {0.5f, -0.5f, -0.5f},
        {0.5f, 0.5f, -0.5f},
        {-0.5f, 0.5f, -0.5f},
        {-0.5f, -0.5f, 0.5f},
        {0.5f, -0.5f, 0.5f},
        {0.5f, 0.5f, 0.5f},
        {-0.5f, 0.5f, 0.5f}
    };

    // The 12 triangles that make up the cube, defined by indices into the vertices array
    const int triangles[12][3] = {
        {1, 3, 4},
        {1, 2, 3},
        {2, 6, 7},
        {2, 5, 6},
        {5, 1, 4},
        {5, 4, 8},
        {4, 3, 8},
        {3, 7, 8},
        {3, 2, 7},
        {2, 1, 5},
        {8, 7, 6},
        {8, 6, 5}
    };

    // Normals for each cube
    const float normals[6][3] = {
        {0.0f, 0.0f, -1.0f},
        {0.0f, 0.0f, 1.0f},
        {0.0f, -1.0f, 0.0f},
        {0.0f, 1.0f, 0.0f},
        {-1.0f, 0.0f, 0.0f},
        {1.0f, 0.0f, 0.0f}
    };

    // Writing to STL file
    fprintf(file, "solid cube\n");

    for (int i = 0; i < 12; i++) {
        // Write the normal for this triangle
        fprintf(file, "facet normal %f %f %f\n", normals[i / 2][0], normals[i / 2][1], normals[i / 2][2]);

        fprintf(file, "outer loop\n");

        // Write the vertices for this triangle
        for (int j = 0; j < 3; j++) {
            int vertex_index = triangles[i][j] - 1;
            fprintf(file, "vertex %f %f %f\n", vertices[vertex_index][0], vertices[vertex_index][1],
                    vertices[vertex_index][2]);
        }
        fprintf(file, "endloop\n");
        fprintf(file, "endfacet\n");
    }
    fprintf(file, "endsolid cube\n");
    fclose(file);
}

int main() {
    write_stl_file("cube.stl");
    return 0;
}
```

此示例演示了如何创建一个边长为 1 单位、以原点为中心的立方体，并将其写入 STL 文件。此示例中的法线是硬编码的，但对于更复杂的形状，通常会根据每个三角形的顶点计算法线。

您可以使用任何支持 STL 格式的 3D 查看器软件（例如 Blender 或 MeshLab）查看生成的 STL 文件。

