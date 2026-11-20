

## Geometry Shader Inputs

- 每次几何着色器调用一个输入图元
- 输入图元类型由布局限定符指定，可为以下之一：
  - points, lines, lines_adjacency, triangles,
  - triangles_adjacency
- 输入顶点数由输入图元类型决定（例如，三角形为三个）
- 数组 gl_in 中元素的成员可用作每顶点输入：
  - vec4 gl_Position：顶点位置
  - float gl_PointSize：正在光栅化的点的像素宽度/高度；仅用于点图元
  - float gl_ClipDistance[]：到裁剪平面的距离
- gl_in 包含 N 个元素（索引从 0 开始），其中 N 为输入图元的顶点数
- 之前流水线阶段生成的每个着色器输入始终是数组，每个顶点一个元素
- 每图元输入：
  - gl_PrimitiveIDIn：当前输入图元的 ID
  - gl_InvocationID：当前实例

## Geometry Shader Outputs

- 生成的输出图元类型由布局限定符指定，可为以下之一：points, line_strip, triangle_strip
- 可生成零个或多个输出图元
- 可生成的最大顶点数由 max_vertices 布局限定符指定
- 每顶点输出：
  - vec4 gl_Position：顶点位置
  - float gl_PointSize：正在光栅化的点的像素宽度/高度；仅用于点图元
  - float gl_ClipDistance[]：到裁剪平面的距离
- 每图元输出：
  - vec4 gl_PrimitiveID：要传递给片元着色器的图元 ID
- 在设置完所有每顶点输出后，调用 EmitVertex 来处理顶点输出
- 调用 EmitVertex 后，输出变量的值未定义
- 调用 EndPrimitive 以标志图元结束，从而开始下一个输出图元
- 在最后一个输出图元后不需要调用 EndPrimitive

```glsl
// use version 3.30 of GLSL (core profile)
#version 330

// input primitives are triangles
layout(triangles) in;

// input variable for color
in vec3 vColor[];

// output primitives are triangle strips
// at most three vertices will be generated
layout(triangle_strip, max_vertices = 3) out;

// output variable for color
out vec3 gColor;

void main() {
    // for each vertex of input triangle...
    for (int i = 0; i < 3; ++i) {
        // set position and color of output vertex
        gl_Position = gl_in[i].gl_Position;
        gColor = vColor[i];
        // mark vertex as finished
        EmitVertex();
    }
    EndPrimitive(); // optional
}
```

## Using Shader Programs

- 着色器需要经过编译和链接才能生成可执行的着色器程序
- OpenGL 提供编译器和链接器
- 通常，程序应包含顶点着色器和片元着色器
- 生成可执行着色器程序：
  1. 通过 `glCreateProgram` 创建程序
  2. 对于程序中的每个着色器：
     1. 通过 `glCreateShader` 创建着色器
     2. 通过 `glShaderSource` 加载着色器源代码
     3. 通过 `glCompileShader` 将着色器源代码编译为目标代码，并通过 `glGetShaderiv` 检查编译状态
     4. 通过 `glAttachShader` 将着色器目标代码附加到程序
  3. 链接程序 `glLinkProgram` 并通过 `glGetProgramiv` 检查链接状态
- 当前使用的着色器程序通过 `glUseProgram` 选择
- 着色器和程序在不再需要时可通过 `glDeleteShader` 和 `glDeleteProgram` 删除

- 应用程序需要一种方式来引用着色器中的属性变量和 uniform 变量（例如，为了将数据与这些变量关联）
- 每个属性变量和 uniform 变量都有一个称为 location 的整数标识符
- location 用作明确命名着色器变量的方式
- GLSL 提供通过 `location` 布局限定符强制变量具有特定 location 的机制
- 可按名称查询变量的 location（在未使用 `location` 布局限定符时最有用）
- 在链接着色器程序之前，可通过 `glBindAttribLocation` 强制属性变量使用特定 location

- 通过 glGetAttribLocation 获取着色器变量的 location

- 示例：查询属性变量 aPosition 的 location：

```
GLuint program; // shader program ID
// ...
GLint loc = glGetAttribLocation(program,
"aPosition");
```

- 通过 glGetUniformLocation 获取 uniform 变量的 location

- 示例：查询 uniform 变量 uModelViewProjMatrix 的 location：

```
GLuint program; // shader program ID
// ...
GLint loc = glGetUniformLocation(program,
"uModelViewProjMatrix");
```

- 应用程序需要能够将着色器属性变量与数据源（即 VAO 中的 VBO 数据）关联

- 要将（VAO 中的）VBO 数据与顶点着色器中的属性变量关联，请在绑定包含属性数据的 VAO/VBO 时调用 `glVertexAttribPointer`

- `glVertexAttribPointer` 调用指定：

- 顶点属性变量的 location

- 每个顶点属性的分量数（例如，1、2、3 或 4）

- 每个分量的类型（例如，`GL_FLOAT` 或 `GL_DOUBLE`）

- 定点值是否应归一化（例如，有符号值归一化到 [-1,1]，无符号值归一化到 [0,1]）

- 数组中连续顶点属性之间的步长（即字节偏移量）

- 数组中第一个顶点属性第一个分量的偏移量

- 要启用与 VAO 关联的属性数据的使用，请在绑定包含属性数据的 VAO 时调用 `glEnableVertexAttribArray`

### Part of Vertex Shader

```
in vec3 aPosition;
```

### Part of Application Program

```
GLuint program; // program ID
GLuint vao; // VAO ID
GLuint vbo; // VBO ID
GLuint offset; // offset of data in VBO
GLsizei stride; // stride of data in VBO
// ...
GLint loc = glGetAttribLocation(program,
    "aPosition");
glBindVertexArray(vao);
glBindBuffer(GL_ARRAY_BUFFER, vbo);
glVertexAttribPointer(loc, 3, GL_FLOAT, GL_FALSE,
    stride, reinterpret_cast<GLvoid*>(offset));
glEnableVertexAttribArray(loc);
```

## Accessing Uniform Variables from Application Program

- 应用程序需要能够访问着色器中的 uniform 变量
- 应用程序只能写入 uniform 变量，因为数据单向流动（即，从应用程序到着色器）
- uniform 变量通过 location 标识
- 要修改 uniform 变量，必须知道其 location
- 通过 glUniform* 修改 uniform 变量（该函数通过 location 标识要更改的变量）
- 示例：

### Part of Shader

```
uniform float uTime;
```

### Part of Application Program

```
GLuint program; // shader program ID
// ...
GLint loc = glGetUniformLocation(program, "uTime");
glUniform1f(loc, 1.5f);
```

## Section 5.6.3

## Shader Examples

- 顶点着色器为每个顶点提供两个属性（位置和颜色）
- 希望在面上实现颜色的平滑插值
- 下面显示了由单个三角形组成的网格的渲染输出

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1394_0.png)

### Vertex Shader

```
#version 330

in vec4 aPosition; // input vertex position attribute
in vec4 aColor; // input vertex color attribute

out vec4 vColor; // output vertex color (interpolated)

// uniform variable for modelview-projection
// matrix product
uniform mat4 uModelViewProjMatrix;

void main() {
    vColor = aColor;
    gl_Position = uModelViewProjMatrix * aPosition;
}
```

### Fragment Shader

```
#version 330

in vec4 vColor; // input color (interpolated)

out vec4 fColor; // output fragment color

void main() {
    fColor = vColor;
}
```

- 使用片元着色器将三角形渲染以覆盖整个绘图区域，并将 Mandelbrot 集贴图到三角形上

- 下面显示了一些渲染结果示例

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1396_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1396_1.png)

- Mandelbrot 集：所有复数 c 的集合，使得序列 \(z_0, z_1, z_2, ...\) 不趋向于无穷大，其中

  \[
  z_n = \begin{cases} 
  z_{n-1}^2 + c & \text{if } n \ge 1 \\
  c & \text{if } n = 0 
  \end{cases}
  \]

- 将复平面中的矩形区域与图形视口关联

- 对于视口中每个像素对应的点，确定上述迭代过程中结果不变得过大（即趋向于无穷大）的步骤数

- 根据获得的迭代次数为每个像素分配颜色

