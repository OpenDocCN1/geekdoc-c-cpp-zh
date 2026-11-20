

此函数用于初始化我们要为 OpenGL 应用程序创建的窗口的显示模式。以下是该函数的一般声明：

```
void glutInitDisplayMode(unsigned int Mode);
```

此函数接受一个参数 Mode，用于指定我们要为窗口使用的特定模式。该函数的参数 Mode 每次采用以下常量值之一，并设置窗口的显示模式。以下是这些常量值的列表：

| 常量值 | 描述 |
| :--- | :--- |
| GLUT_RGBA | 该常量值选择 RGBA 模式窗口。 |
| GLUT_INDEX | 该常量值选择颜色索引模式窗口。 |
| GLUT_SINGLE | 该常量值选择单缓冲窗口 |
| GLUT_DOUBLE | 该常量值选择双缓冲窗口。 |
| GLUT_ACCUM | 该常量值选择带有累积缓冲区的窗口。 |
| GLUT_ALPHA | 该常量值选择带有颜色缓冲区 alpha 分量的窗口。 |
| GLUT_DEPTH | 该常量值选择带有深度缓冲区的窗口。 |
| GLUT_STEREO | 该常量值选择立体窗口。 |

## 设置窗口大小

当我们想要创建窗口并在屏幕上显示它时，首先需要指定窗口的大小。要设置窗口大小，GLUT 库提供了内置函数 glutInitWindowSize()，用于设置窗口大小。glutInitWindowSize() 函数用于以像素为单位设置窗口大小。以下是该函数的一般声明：

```
void glutInitWindowSize(int Width, int Height);
```

glutInitWindowSize() 函数接受两个参数，如 Width 和 Height。第一个参数 Width 采用整数值，用于设置窗口的宽度（以像素为单位）；第二个参数 Height 采用整数值，用于设置窗口的高度（以像素为单位）。

## 设置窗口在屏幕上的位置

当我们设置要创建的窗口大小时，还需设置其在屏幕上显示的位置或坐标。要设置窗口在屏幕上的位置或坐标，GLUT 库提供了内置函数 glutInitWindowPosition()，用于设置窗口在屏幕上的位置。以下是该函数的一般声明：

```
void glutInitWindowPosition(int XCoord, int YCoord);
```

glutInitWindowPosition() 函数接受两个参数，如 XCoord 和 YCoord。第一个参数采用整数值，用于设置窗口在屏幕上的 x 坐标或水平位置（以像素为单位）；第二个参数 YCoord 采用整数值，用于设置窗口在屏幕上的 y 坐标或垂直位置（以像素为单位）。

## 创建 OpenGL 应用程序的主窗口

当我们为 OpenGL 应用程序的主窗口设置了显示模式、大小和位置后，即可创建用于在屏幕上显示的实际窗口。要创建窗口，GLUT 库提供了内置函数 glutCreateWindow()，用于为 OpenGL 应用程序创建顶级窗口。以下是该函数的一般声明：

```
int glutCreateWindow(char *Title);
```

此函数接受单个参数 *标题*。该参数是一个字符串，用于指定窗口的标题或名称。当我们想要创建窗口时，可使用此参数为窗口指定任何用户定义的标题或名称（字符串形式）。直到进入 glutMainLoop() 后，窗口才会实际显示。

## 主循环

当我们创建窗口、设置窗口大小和位置并初始化窗口显示模式后，最后需要调用程序主循环。程序主循环是 GLUT 库的内置函数 glutMainLoop()。glutMainLoop() 函数是 GLUT 库提供的内置库函数，用于在 OpenGL 程序结束时处理程序执行期间发生的程序事件。因此，glutMainLoop() 函数也称为程序的主事件处理循环。当执行 glutMainLoop() 函数时，已创建的窗口将显示，并且程序将能够处理程序执行期间发生的事件，例如单击鼠标按钮或调整窗口大小等。以下是 glutMainLoop() 函数的一般声明：

```
void glutMainLoop(void);
```

glutMainLoop() 函数必须在每个 OpenGL 程序中只调用一次。当调用此函数时，它永远不会返回。

## 设置绘制颜色

在计算机编程语言中，当我们想要使用颜色时，不同的编程语言提供不同的绘图颜色机制。RGB 颜色机制是编程语言中最重要的颜色机制之一。RGB 颜色机制是一种重要、简单且常见的颜色机制，几乎所有编程语言都支持 RGB 颜色机制。RGB 代表红色、绿色和蓝色，是红色、绿色和蓝色颜色的组合。RGB 中的每种颜色都有一个 0 到 255 的整数值，且每种颜色都有 256 种颜色组合。当我们想要绘制一种颜色时，会使用 RGB 的颜色组合，通过红色、绿色和蓝色颜色值的整数值来创建新的用户定义颜色用于绘图。每种编程语言都为 RGB 颜色机制提供不同的内置函数或例程，并以不同方式使用 RGB 颜色机制。OpenGL 图形库提供了内置函数 glColor3f()，用于在 OpenGL 程序中绘制颜色。glColor3f() 函数使用 RGB 颜色机制，通过组合 RGB 颜色机制的三个颜色值来创建用户定义颜色。以下是 glColor3f() 函数的一般声明：

```
void glColor3f(GLfloat Red, GLfloat Green, GLfloat Blue);
```

glColor3f() 函数接受三个 float 类型的参数，如 Red、Green 和 Blue。第一个参数 Red 指定红色，第二个参数 Green 指定绿色，最后一个参数 Blue 指定蓝色。glColor3f() 函数使用 RGB 颜色机制，为每种颜色值采用 float 值。如果我们想要使用 glColor3f() 函数绘制指定颜色，则需向 glColor3f() 函数的参数传入三个 float 值，并通过红色、绿色和蓝色颜色的组合创建新的用户定义颜色。OpenGL 为每种颜色使用 0 到 1 之间的 float 值。每种颜色的最小值（即第一个值）为 0，最大值（即最终值）为 1。因此，我们可以为 glColor3f() 函数的每种颜色传入 0 到 1 之间的 float 值。以下是我们通过使用 0 到 1 之间不同 float 值的组合定义的不同颜色：

| glColor3f(0.0, 0.0, 0.0); | 黑色 |
| --- | --- |
| glColor3f(1.0, 0.0, 0.0); | 红色 |
| glColor3f(0.0, 1.0, 0.0); | 绿色 |
| glColor3f(1.0, 1.0, 0.0); | 黄色 |
| glColor3f(0.0, 0.0, 1.0); | 蓝色 |
| glColor3f(1.0, 0.0, 1.0); | 洋红色 |
| glColor3f(0.0, 1.0, 1.0); | 青色 |
| glColor3f(1.0, 1.0, 1.0); | 白色 |

## 绘制几何对象

存在不同类型的几何对象，例如点、线和多边形等。每个几何对象由一组顶点和要绘制的原始类型来描述。顶点是两条或多条直线相交的点。每个几何对象都描述为一组有序的顶点。OpenGL 图形库提供了内置函数 glVertex()，用于指定顶点。glVertex() 函数有多种变体，可接受不同类型和不同数量的参数或参数。以下是 OpenGL 图形库中 glVertex() 函数的一般形式：

```
void glVertexPD0;
```

上述函数 glVertexPD0 的声明是 OpenGL 图形库中 glVertex() 函数的一般形式。上述函数不返回任何值。glVertexPD0 函数的最后两个字符 PD 指定了 glVertex() 函数的变体。第一个字符 P 表示 glVertex() 函数的参数个数，第二个字符 D 表示参数的数据类型。例如，如果 glVertex() 函数接受两个 float 参数，则上述函数的最后两个字符将为：

```
void glVertex2f0;
```

上述函数接受两个 float 参数；同样，如果 glVertex() 函数接受两个 double 参数，则 glVertexPD() 函数将为：

```
void glVertex2d0;
```

OpenGL 图形库提供了各种 glVertex() 函数，用于绘制不同的几何对象或形状。以下是 OpenGL 图形库中一些重要且最有用的 glVertex() 函数列表：

