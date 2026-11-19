

OnDraw 中的第 07 行使用文档指针访问 Point1，然后使用 Show2DPoint 在 (100,100) 处显示它。然后，第 08–11 行的 for 循环遍历 PointArray 中所有随机生成的点，并使用 Show2DPoint 显示每个点。执行后 TwoDPoints 的窗口如图 8.2 所示，其中 (100,100) 处 Point1 的单个像素清晰可见，PointArray 中的 500 个点似乎形成一个正方形。该程序不包含用户交互功能，但单击工具栏上的“新建文档”按钮将重新执行 OnNewDocument 然后执行 OnDraw，以生成并显示另外 500 个随机点（仍在同一个正方形内）。

## 8.2 二维图形类

在本节中，我们将继续开发用于二维图形演示和基本动画的类。此处开发的类将用于显示和操作二维图形。该类名为 C2DShapes，它使用上面第 8.1 节中描述的 C2DPoints 类的对象。我们将通过考虑 C2DShapes 类的成员变量来开始讨论该类：

```
int m_NumPnts
C2DPoints m_PointArray[25]
double m_xBP, m_yBP
```

在此类成员变量列表中，整型变量 m_NumPnts 定义二维图形对象所包含的点数。m_PointArray 中指定的点数组旨在相对于局部坐标系描述二维图形。我们特别使用第 8.1 节中的 C2DPoints 类来为点提供双精度坐标值和一个简单的显示函数。成员变量 m_xBP 和 m_yBP 通过指定用于描述图形的局部坐标系原点的全局坐标，来定义图形在全局坐标系中的位置。图 8.3 说明了这种情况。它显示了屏幕的全局坐标系 (x_G, y_G) 以及定义二维图形顶点的点所在的局部坐标系 (x_L, y_L)。

![](img/38091df2d0fa8b61e4b8117934be7c84_308_0.png)

图 8.2 TwoDPoints 的执行

![](img/38091df2d0fa8b61e4b8117934be7c84_309_0.png)

图 8.3 图形定义的坐标系

### C2DShapes 类的成员函数如下：

- C2DShapes()
- Adjust2DShape (int numpts, CPoint* PtPointArray)
- Show2DShapes(CDC* pDC)
- Show2DShape(CDC* pDC)
- Fill2DShape(CDC* pDC)
- Move (double Mvx, double Mvy)
- DMove (double DMvx, double DMvy)
- LRotate(double Theta)
- GRotate(double Theta, double xRotate, double yRotate)

如成员函数列表所示，该类包含一个空构造函数以及用于定义类成员变量的 Adjust2DShape 函数。还包含允许 C2DShapes 类对象显示、移动和旋转的其他函数。我们将讨论表 8.4 中所示的几个函数，并附带详细代码。所有函数的代码详情可以在示例程序文件夹 Chap82_TwoDShapes 中找到，其中文件 TwoDShapesClass.h 包含完整的类声明和函数定义。此文件的添加方式与在第 8.1 节中将 TwoDPoints.Class.h 添加到 TwoDPoints 项目的方式相同。将类声明和函数定义都放在头文件中的优势是，只需将单个文件添加到项目中即可使类可用。请注意，我们还在同一头文件中包含了 C2DPoints 类，与 C2DShapes 类一起。

表 8.4 中所示的 Adjust2DShape 函数用于定义 C2DShapes 类的成员变量。它接收图形中的点数以及描述图形的点数组指针作为参数。函数的第 03 行设置 m_NumPnts 成员变量，第 04 行和第 05 行将图形基点的初始位置设置为全局坐标系的原点。然后，第 06–10 行的 for 循环为 m_PointArray 中的成员变量赋值（请回顾，这些是具有双精度坐标值的 C2DPoints 对象）。请注意，第 08 行和第 09 行使用作为输入参数接收的指针来寻址输入图形的坐标。

表 8.4 中还显示了 Move 函数，用于定位二维图形对象。该函数非常简单。它在第 01 行接收两个坐标值作为输入参数。在第 03 行和第 04 行中，它使用这些值来设置对象的基点成员变量，从而移动其在图 8.3 所示全局坐标系中的位置。可以通过这些基点移动来实现二维对象的动画运动，就像我们在第 5.4 节的 SimpleAnimate 项目中使用“NoseTip”信息一样。DMove 函数未在表 8.4 中显示，但其操作类似，用于对基点坐标进行增量更改。

C2DShapes 类中提供了三个用于显示其二维图形对象的函数。函数 Show2DPoints 显示构成对象的各个点，函数 Show2DShape 通过使用线条连接点来绘制图形，并

### 表 8.4 C2DShapes 类中选取的函数

| 行号 | 代码 |
|------|------|
| 01 | void C2DShapes::Adjust2DShape (int numpts, CPoint* PtPointArray) |
| 02 | { |
| 03 |     m_NumPnts = numpts; |
| 04 |     m_xBP = 0; |
| 05 |     m_yBP = 0; |
| 06 |     for (int i=0; i<m_NumPnts; i++) |
| 07 |     { |
| 08 |         m_PointArray[i].m_x = (PtPointArray+i)->x; |
| 09 |         m_PointArray[i].m_y = (PtPointArray+i)->y; |
| 10 |     } |
| 11 | } |
| 01 | void C2DShapes::Move (double Mvx, double Mvy) |
| 02 | { |
| 03 |     m_xBP = Mvx; |
| 04 |     m_yBP = Mvy; |
| 05 | } |
| 01 | void C2DShapes::Show2DShape(CDC* pDC) |
| 02 | { |
| 03 |     pDC->MoveTo(int(m_xBP + m_PointArray[0].m_x), int(m_yBP + |
| 04 |         m_PointArray[0].m_y)); |
| 05 |     for (int i = 1; i < m_NumPnts; i++) |
| 06 |     { |
| 07 |         pDC->LineTo(int(m_xBP + m_PointArray[i].m_x), int(m_yBP + |
| 08 |             m_PointArray[i].m_y)); |
| 09 |     } |
| 10 |     pDC->LineTo(int(m_xBP + m_PointArray[0].m_x), int(m_yBP + |
| 11 |         m_PointArray[0].m_y)); |
| 12 | } |
| 01 | void C2DShapes::LRotate(double Theta) |
| 02 | { |
| 03 |     Theta=Theta/57.296; |
| 04 |     double SinTheta = sin(Theta);     double CosTheta = cos(Theta); |
| 05 |     for (int i=0; i<m_NumPnts; i++) |
| 06 |     { |
| 07 |         double savx = m_PointArray[i].m_x; |
| 08 |         double savy = m_PointArray[i].m_y; |
| 09 |         m_PointArray[i].m_x = savx * CosTheta - savy * SinTheta; |
| 10 |         m_PointArray[i].m_y = savx * SinTheta + savy * CosTheta; |
| 11 |     } |
| 12 | } |

函数 Fill2DShape 绘制对象并填充其内部。Show2DShape 在表 8.4 中作为示例出现。在那里，你可以在第 01 行看到，其唯一的输入参数是一个设备上下文指针，用于告诉 Show2DShape 在哪里绘制。然后，它通过使用 m_PointArray 来定义图形，并使用其基点成员变量来定位对象，从而绘制指定的二维对象。具体来说，第 03 行和第 04 行执行 MoveTo 操作以到达对象的第一个点。请注意，在此过程中，基点坐标 m_xBP 和 m_yBP 与 m_PointArray 中的坐标相加。然后，第 05–09 行的 for 循环为图形绘制线条，第 10 行和第 11 行绘制最后一条线，将其连接回第一个点以关闭多边形。

旋转所需的三角运算包含在 LRotate 和 GRotate 函数中。表 8.4 中显示了 LRotate 的代码，它执行二维对象围绕其坐标原点（即基点）的局部旋转，其中输入参数 Theta 是所需的旋转角度（以度为单位）。GRotate 函数也旋转二维对象，但它是在全局坐标系中围绕指定点执行全局旋转。图 8.4 显示了对象上特定感兴趣点的局部旋转和全局旋转之间的区别。显示为 ThetaL 的角度指的是感兴趣点在其局部坐标系内的局部旋转。显示为 ThetaG 的角度指的是感兴趣点的全局旋转，而坐标位置 xRotate, yRotate 定义了全局旋转的旋转点。

现在让我们来看看表 8.4 中所示 LRotate 函数的三角运算基础。图 8.5 在一组传统的 (X,Y) 坐标（Y 轴向上为正）中描述了这种情况。图 8.5a 显示位于 (x,y) 的点通过角度 θ 旋转到其新的坐标位置 (x',y')。我们可以通过分别考虑原点的 x 和 y 分量来找到 x' 和 y' 坐标值的表达式。图 8.5b 显示 x 分量通过 θ 旋转并得到位于 (x cos θ, x sin θ) 的点。同样，图 8.5c 显示原点的 y 分量通过角度 θ 旋转，得到位于 (-y sin θ, y cos θ) 的点。由于原点的旋转涉及两个分量

![](img/38091df2d0fa8b61e4b8117934be7c84_313_0.png)

图 8.4 局部旋转和全局旋转

