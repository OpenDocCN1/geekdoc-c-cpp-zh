
法线向量。

OBJ：

```
vn 0.0000 1.0000 0.0000
vn -1.0000 -0.0000 -0.0000
```

- 纹理坐标：纹理坐标使用 `vt` 关键字定义，后跟 u 和 v 坐标（以及可选的 w 坐标，用于 3D 纹理）。

OBJ：

```
vt 0.500 1
vt 1 0
```

- 面：面使用 `f` 关键字定义，后跟一系列定义多边形的顶点、纹理和法线索引。例如：

OBJ：

```
f 1/1/1 2/2/1 3/3/1
f 3/1/2 4/2/2 5/3/2
```

系列中的每个数字都对应先前定义的顶点、纹理和法线列表中的索引。索引是从 1 开始的，而不是从 0 开始（即第一个顶点是 1，而不是 0）。

## 使用 OBJ 文件时的注意事项

虽然 OBJ 文件格式简单易用，但它确实存在一些局限性。它是一种几何定义格式，因此不包含场景信息（如相机或灯光）、动画数据或高级着色或渲染属性。对于复杂的场景和动画，像 FBX 或 COLLADA 这样功能更丰富的格式可能更合适。

此外，由于 OBJ 文件是基于文本的，对于复杂模型，文件体积可能会相当大。一些程序为了效率使用二进制格式，但这些格式不是标准格式，支持程度也不如 OBJ 广泛。

总之，OBJ 文件格式是一种用于 3D 几何的有用且简单的格式。它得到广泛支持，易于理解和使用，是基本 3D 建模任务的不错选择。

## 3.13.17.1 纯 C 中的 OBJ 简化示例

### 创建 3D 立方体

在本章中，我们将探讨使用 C 编程语言创建简单 3D 盒子（或立方体）并将其保存为 OBJ 文件的过程。OBJ 文件是一种标准的 3D 图像格式，可由各种 3D 图像编辑软件导出和打开。

OBJ 文件存储关于 3D 模型的信息。这些信息包括物体顶点的位置、纹理坐标和法线。对于我们的立方体，顶点信息最为相关。

要创建 OBJ 文件，我们需要了解其结构。OBJ 文件是一个包含以下内容的纯文本文件：

1. **顶点位置**，由 `v x y z` 表示，其中 x、y 和 z 是顶点的 3D 坐标。
2. **顶点法线**，由 `vn x y z` 表示，其中 x、y 和 z 是法线的 3D 坐标。
3. **纹理坐标**，由 `vt u v w` 表示，其中 u、v 和 w 是 2D 纹理坐标。
4. **面元素**，由 `f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3 ...` 表示，其中 `v`、`vt` 和 `vn` 分别是多边形面每个角的顶点、纹理和法线索引。

下面是一个生成 3D 盒子并将其保存到 OBJ 文件的代码示例：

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

这段代码定义了 3D 盒子的顶点位置和面，并将它们写入名为 "cube.obj" 的 OBJ 文件。请注意，`cube_faces` 数组中的索引是从 1 开始的，符合 OBJ 文件格式的惯例。

运行此程序，您将创建一个表示 3D 盒子的 OBJ 文件。您可以使用任何支持 OBJ 格式的 3D 建模软件查看此文件。

### 创建 3D 球体

在本章中，我们将深入探讨如何在 C 中生成 3D 球体，然后将数据写入 OBJ 文件。

首先，我们需要在球体上生成点。我们可以通过改变方位角（θ）和极角（φ），从这些角度生成笛卡尔坐标（x, y, z）来实现这一点。我们将以网格形式生成这些点，θ 和 φ 各不相同，然后从这些点构造三角形以形成网格。让我们开始编写代码：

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

这段代码创建一个描述 3D 球体的 OBJ 文件。`write_vertices` 函数将球体的顶点写入 OBJ 文件，而 `write_faces` 函数将球体的面写入 OBJ 文件。

请注意，这是一个简单的示例，不包括写入法线或纹理坐标，具体取决于您的用例可能需要。此外，此代码不会生成完美的球体；球体的质量取决于 divisions 参数。divisions 值越高，球体看起来越好，但也会增加计算成本和生成的 OBJ 文件的大小。

这段代码适用于简单的可视化或入门 3D 编程，但对于生产级别的 3D 图形，您可能需要使用功能齐全的 3D 库或引擎。

## 3.13.17.2 使用 CGLM 库创建 OBJ

CGLM 库（C OpenGL Mathematics 的缩写）是专门为计算机图形学应用程序创建的高性能库。正如名称所示，CGLM 使用 C 语言编写，旨在为 GLM（一种流行的 C++ 图形数学库）提供 C 友好的接口。CGLM 提供了一个高效且直观的接口，用于执行计算机图形学中至关重要的操作。这包括向量和矩阵的操作，以及在 3D 空间中对对象进行缩放、旋转和平移等变换。

### 了解 CGLM 库

让我们先了解 CGLM 库为用户提供了什么。向量和矩阵是计算机图形学中最基本的实体，CGLM 为这些提供了全面的支持。

1. **向量：** CGLM 为 2D、3D 和 4D 向量提供类型和函数。例如，`vec3` 是表示 3D 向量的类型。您可以在向量之间执行加法、减法、点积和叉积等常见操作。

2. **矩阵：** 同样，CGLM 支持 2x2、3x3 和 4x4 矩阵，类型如 `mat3` 和 `mat4`。除了加法、减法和乘法等基本操作外，您还可以计算矩阵的行列式、逆矩阵和转置矩阵。

3. **变换：** CGLM 提供函数来生成缩放、旋转和平移等常见操作的变换矩阵。您还可以创建透视和正交投影矩阵。

4. **四元数：** CGLM 还支持四元数，四元数在表示 3D 空间中的旋转时非常有用。
