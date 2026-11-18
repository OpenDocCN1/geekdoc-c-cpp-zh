

C ← CR,
并在加载形式为
C ← T,
C ← S,
C ← R.

大多数系统允许我们用任意矩阵 M 加载 CTM，
C ← M，
或者对任意矩阵 M 进行后乘，
C ← CM.

虽然我们偶尔会使用设置矩阵的函数，但大多数时候我们会修改现有矩阵；也就是说，操作
C ← CR,
比操作
C ← R
更常见。

### 3.11.2 旋转、平移和缩放

在我们的应用程序和着色器中，最常应用于所有顶点的矩阵是模型视图矩阵和投影矩阵的乘积。我们可以将 CTM 视为这些矩阵的乘积（图 3.59），并通过使用所需的矩阵来单独操作每个矩阵。

使用矩阵和向量类，我们可以通过创建以下五个函数来形成旋转、平移和缩放的仿射矩阵：

```
RotateX(float angle);
RotateY(float angle);
RotateZ(float angle);
Translate(float dx, float dy, float dz);
Scale(float sx, float sy, float sz);
```

![](img/35e619ad054ed9864569136343c33f02_205_0.png)

图 3.59 模型视图矩阵和投影矩阵。

例如，RotateZ 的代码如下

```
mat4 RotateZ(const float theta)
{
    float s = M_PI/180.0*theta; //convert degrees to radians
    mat4 c;
    c[2][2] = c[3][3] = 1.0; // an identity matrix
    c[0][0] = c[1][1] = cos(s);
    c[1][0] = sin(s);
    c[0][1] = -c[1][0];
    return c;
}
```

对于旋转，角度以度指定，旋转是围绕原点的固定点进行的。在平移函数中，变量是位移向量的分量；对于缩放，变量决定沿坐标轴的缩放因子，固定点是原点。

### 3.11.3 围绕固定点旋转

在第 3.10 节中，我们展示了如何通过先将固定点移动到原点，然后围绕原点旋转，最后将固定点移回其原始位置，来执行围绕原点以外的固定点的旋转。使用第 3.11 节中的示例，以下序列设置矩阵模式，然后形成围绕通过原点和点 (1, 2, 3) 的直线进行 45 度旋转所需的矩阵，固定点为 (4, 5, 6)：

```
mat4 R, ctm;
float thetax, thetay;
const float Radians_To_Degrees = 180.0/M_PI;

thetax = Radians_To_Degrees*acos(3.0/sqrt(14.0));
thetay = Radians_To_Degrees*acos(sqrt(13.0/14.0));

R = RotateX(-thetax)*RotateY(-thetay)*RotateZ(-45.0)
    *RotateY(thetay)*RotateX(thetax);
ctm = Translate(4.0, 5.0, 6.0)*R * Translate(-4.0, -5.0, -6.0);
```

由于我们经常需要执行任意旋转，编写函数 Rotate(float theta, vec3 d) 和 Rotate(float theta, float dx, float dy, float dz) 是一个很好的练习（练习 3.31），这些函数将形成围绕向量 d = (dx, dy, dz) 方向的直线进行 theta 度旋转的任意旋转矩阵。8

### 3.11.4 变换顺序

你可能会对所需函数调用似乎出现的逆序感到困惑。OpenGL 的规则是：最后指定的变换首先被应用。稍加检查表明，这种顺序是通过将指定的仿射变换右乘到 CTM 的结果，因此既正确又合理。我们指定的操作序列是

```
C <- I,
C <- CT(4.0, 5.0, 6.0),
C <- CR(45.0, 1.0, 2.0, 3.0),
C <- CT(-4.0, -5.0, -6.0).
```

在每个步骤中，我们在现有 CTM 的末尾进行后乘，形成矩阵

```
C = T(4.0, 5.0, 6.0)R(45.0, 1.0, 2.0, 3.0)T(-4.0, -5.0, -6.0),
```

这就是我们从第 3.11 节期望的矩阵。在设置模型视图矩阵后指定的每个顶点 p 都将乘以 C，从而形成新顶点

```
q = Cp.
```

思考操作顺序还有其他方法。一种方法是从栈的角度来看。修改 CTM 类似于将矩阵压入栈中；当我们应用最终变换时，矩阵会以放入栈中的相反顺序弹出栈。这个类比是概念性的而非精确的，因为当我们使用变换函数时，矩阵会立即被修改。

## 3.12 立方体旋转

我们现在将研究如何交互式地操作颜色立方体。我们将使用在第 3.6 节中定义的立方体，并使用鼠标的三个按钮对其进行旋转。我们的程序将基于以下三个回调函数：

```
glutDisplayFunc(display);
glutIdleFunc(spinCube);
glutMouseFunc(mouse);
```

我们将研究更新显示的两种根本不同的方法。在第一种方法中，我们将在显示回调中形成一个新的模型视图矩阵，并将其应用于顶点数据以获取新的顶点位置。然后我们必须将新数据发送到 GPU。在第二种方法中，我们将模型视图矩阵发送到顶点着色器并在那里应用它。在两种情况下，鼠标和空闲回调将相同，因此让我们先来看看它们。

鼠标回调选择旋转轴，使用 0、1 和 2 分别表示围绕 x、y 和 z 轴的旋转：

```
int axis = 0;

void mouse(int button, int state, int x, int y)
{
    if(button == GLUT_LEFT_BUTTON && state == GLUT_DOWN) axis = 0;
    if(button == GLUT_MIDDLE_BUTTON && state == GLUT_DOWN) axis = 1;
    if(button == GLUT_RIGHT_BUTTON && state == GLUT_DOWN) axis = 2;
}
```

空闲回调每次将所选轴相关的角度增加 0.1 度：

```
void spinCube()
{
    theta[axis] += 0.1;
    if( theta[axis] > 360.0 ) theta[axis] -= 360.0;
    glutPostRedisplay();
}
```

### 3.12.1 在显示回调中更新

display 函数首先清除帧缓冲区和深度缓冲区，然后使用鼠标回调确定的三个角度值形成模型视图矩阵

```
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
mat4 ctm = RotateX(theta[0])*RotateY(theta[1])*RotateZ(theta[2]);
```

问题是如何应用此矩阵。假设我们像以前的示例一样，通过在初始化过程中执行 colorcube 函数来设置数据数组。因此，我们在 quad_colors 和 points 数组中为 36 个顶点提供了颜色和位置数据。我们可以使用第二个数组

```
point4 new_points[36];
```

来保存变换后的点，然后在显示回调中应用旋转

```
for(i=0; i<36; i++)
{
    new_points[i] = ctm*points[i];
}
```

但是，这些变换后的位置在 CPU 上，而不是在 GPU 上。要将它们放入管道，我们可以初始化顶点数组为 new_points 而不是 points。

```
loc = glGetAttribLocation(program, "vPosition");
glEnableVertexAttribArray(loc);
glVertexAttribPointer(loc, 4, GL_FLOAT, GL_FALSE, 0,
BUFFER_OFFSET(0));
```

然后在显示回调中将这些点发送到 GPU：

```
glBindVertexArray(abuffer);
glBindBuffer(GL_ARRAY_BUFFER, buffers[0]);
glBufferData(GL_ARRAY_BUFFER, sizeof(new_points), new_points,
GL_STATIC_DRAW);
glDrawArrays(GL_TRIANGLES, 0, N);
glSwapBuffers();
```

但是，这种方法有一个主要弱点。我们在应用程序中应用当前变换，并且每次想要更新显示时都将顶点位置发送到 GPU。因此，我们没有使用 GPU 的性能，性能取决于我们从 CPU 向 GPU 发送数据的速度。在具有复杂几何体的应用程序中，这种方法会导致性能不佳。

我们的第二种方法将是一次性将顶点数据发送到 GPU。每次更新变换矩阵时，我们都会将新的变换矩阵发送到 GPU 并在 GPU 上更新顶点位置。首先，我们必须研究如何将此类数据从 CPU 传输到 GPU。

### 3.12.2 统一变量

在给定的应用程序中，变量可能以多种方式变化。当我们将顶点属性发送到着色器时，这些属性对于图元中的每个顶点可以不同。我们可能还希望参数对于图元中的所有顶点（或者等效地，当我们执行 glDrawArrays 等函数时显示的所有顶点）保持相同。此类变量称为统一限定变量。例如，在我们当前的示例中，我们希望相同的旋转矩阵应用于 points 数组中的所有顶点。

我们设置统一变量的方式与设置顶点属性的方式非常相似。假设我们想要从应用程序将经过时间发送到顶点着色器。在应用程序中，我们可以使用 GLUT 以毫秒为单位获取经过时间

```
float etime;
etime = 0.001*glutGet(GLUT_ELAPSED_TIME);
```

在顶点着色器中，我们可能有一个相应的变量 ttime。例如，以下着色器以正弦方式变化每个顶点的 x 分量：

