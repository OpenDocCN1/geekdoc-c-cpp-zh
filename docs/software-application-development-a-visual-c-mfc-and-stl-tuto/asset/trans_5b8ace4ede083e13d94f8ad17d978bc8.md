

```
{ // Get the device context
  CClientDC dc(this);
  // Reverse the pixel color from the original pt to the prev pt.
  // SetROP2() sets the current foreground mix mode.
  dc.SetROP2( R2_NOT ); // R2_NOT => pixel is the inverse of the screen color
  // Declare a CConnection obj in order to call DrawConnection()
  CConnection con_obj1( m_ptOrigin, m_ptPrevPos );
  con_obj1.DrawConnection( dc );
  // dc.MoveTo( m_ptOrigin );
  // dc.LineTo( m_ptPrevPos );
  // Declare a CConnection obj in order to call DrawConnection()
  // Draw the current stretch of line (but don't save it until OnButtonUp() )
  CConnection con_obj2( m_ptOrigin, point );
  con_obj2.DrawConnection( dc );
  // dc.MoveTo( m_ptOrigin );
  // dc.LineTo( point );
  // Save the current pt (point) as the prev pt ( m_ptPrevPos )
  // of the CView class.
  m_ptPrevPos = point;
}
} // DiagramEng (end)
CView::OnMouseMove( nFlags, point );
}
```

最后，在构建并运行 Expl0 应用程序后，可以绘制带有箭头的连接对象，方向可以是垂直、水平以及各种角度，如图 B.4 所示。

## B.4 摘要

基于参考文献 [1] 中的材料，进行了一项探索，以绘制带有附加箭头的连接对象，指示其方向。向文档类添加了 CConnection 类来定义连接，并向文档类添加了指向连接的指针列表“m_pListConnection”以存储连接。向 CView 派生类添加了事件处理函数，用于设置连接的点（OnButtonDown()）、显式绘制连接（OnMouseMove()）以及将连接添加到列表（OnButtonUp()）。更通用的连接绘制是从 CView 派生类的 OnDraw() 方法启动的，该方法调用 DrawConnections() 来遍历连接列表，调用 DrawConnection()。项目扩展涉及箭头几何的数学讨论、在连接末端绘制箭头以及动态绘制带有箭头的连接到鼠标光标点。

## 参考文献

- 1. Chapman, D., 21 天自学 Visual C++ 6，Sams Publishing，印第安纳波利斯，印第安纳州，1998年。
- 2. Microsoft 开发者网络库 Visual Studio 6.0，Microsoft® Visual Studio™ 6.0 开发系统，Microsoft Corporation，1998年。
- 3. Shabana, A. A., 计算动力学，第 2 版，John Wiley & Sons，纽约，2001年。

## 附录 C：NodeArcConnectivity：Win32 控制台应用程序

## C.1 简介

模型图中代数环或等效反馈回路的存在需要被检测，以确定适当的模型计算方法；如果不存在回路，则使用直接信号传播方法；如果存在回路，则采用基于同时方程的方法。使用节点-弧二进制矩阵表示模型图的块到块连接性，并分析该矩阵以确定通过图表的各种路径，这些路径从源块开始，并在输出块或循环重复块结束，表明存在代数环。

此处介绍了一个名为 NodeArcConnectivity 的 Win32 控制台应用程序，以允许开发人员探索由名为 `BuildTour()` 的函数执行的路径构建过程的控制流。打印语句清晰地显示了过程的演变，感兴趣的开发人员应使用调试器逐步执行该应用程序，以跟踪控制流并观察变量和监视窗口中指示的程序状态变化。

## C.2 示例问题

请参考图 C.1，该图显示了一个模型图，在代码中被称为“示例 3”，包含一个源块 E4；各种中间块 B1、C2、D3、F5、G6、H7 和 I8；两个反馈回路；以及两个输出块 A0 和 J9。字母和数字表示块放置在调色板上的顺序。同时使用字母和数字是为了清楚放置顺序，并防止与二进制矩阵中用于表示连接状态的“0”和“1”值混淆。

按前向方向表示的块到块连接矩阵（由连接块的现有箭头/弧的方向表示）如表 C.1 所示：“1”表示前向连接，空条目（实际代码中的“0”）表示缺少前向连接。

行 A0 和 J9 是零行，表明没有前向连接，因此这些块是输出块。块 E4 是源块，由空列表示，是算法回路检测的起点。通过图表和矩阵的各种路径，结束于输出块或循环重复块，如表 C.2 所示。

开发人员可以通过在下一节介绍的头文件“NodeArcCon.h”中将“EXAMPLE”设置为“3”来选择“示例 3”。然后在构建并运行代码后，表 C.2 中所示的路径将在输出语句中生成。

## C.3 NodeArcConnectivity 应用程序

NodeArcConnectivity Win32 控制台应用程序由两个文件组成：一个头文件和一个源文件，分别名为“NodeArcCon.h”和“NodeArcCon.cpp”，包含函数声明和定义。

![](img/6111abe16905abce988c6281cdf49178_1117_0.png)

图 C.1 带有两个反馈回路的模型的一般表示，其中字母和数字表示块放置在调色板上的顺序。

| | A0 | B1 | C2 | D3 | E4 | F5 | G6 | H7 | I8 | J9 |
|---|---|---|---|---|---|---|---|---|---|---|
| A0 | | | | | | | | | | |
| B1 | | | | | | | | 1 | | |
| C2 | 1 | | | | | | | | 1 | |
| D3 | | | | | | 1 | | | | 1 |
| E4 | | | | | | | | 1 | | |
| F5 | | 1 | 1 | | | | | | | |
| G6 | | | 1 | | | | | | | |
| H7 | | | | | | 1 | | | | |
| I8 | | | | 1 | | | | | | |
| J9 | | | | | | | | | | |

“1”表示行 i ∈[0,9] 上的块与列 j ∈[0,9] 中的块相连。空条目被视为“0”。

| 结束于输出块的路径 | 结束于循环重复块的路径 |
|---|---|
| E → H → F → C → A | E → H → F → B → H |
| E → H → F → C → I → D → J | E → H → F → C → I → D → G → C |

### C.3.1 头文件

以下介绍了“NodeArcCon.h”头文件，其中包含节点-弧路径构建函数、矩阵和向量设置函数，以及用于显示路径构建过程不断演变状态的简单整数打印函数。

```
// NodeArcCon.h
#ifndef NODE_ARC_CON_H
#define NODE_ARC_CON_H
// Static vars
const int EXAMPLE = 3; // example type used for setting up problem
// Main line fns
int main(int argc, char **argv);
int NodeArcConnectivity(void);
// Node-Arc tour building fns
int BuildTour(int **A_mat, int nrows, int ncols, int *node_vec, int n_nodes, int *tour_vec);
int CheckRepeatedEntries(int *tour, int ncols);
int FindBranchNodes(int **A, int i, int ncols, int *branch_node_vec,
int &n_branch_nodes);
int FindCurrentTourPosition(int *tour_vec, int ncols);
int NumberOfOnes(int **A, int row, int ncols);
// Setup vectors and matrices fns
void ResetTourVector(int *tour_vec, int *in_tour_vec, int ncols);
int SetProblemDimensions(int &nrows, int &ncols);
int SetConnectivityMatrix(int **matrix, int nrows, int ncols);
int DetermineInitialNodeVector(int **A, int nrows, int ncols, int *node_vec, int &n_nodes);
int SetupInitialTourVector(int *tour_vec, int ncols);
void SaveTourVector(int *tour_vec, int ncols);
// Printing fns
int PrintMatrix(int **M, int nrows, int ncols);
int PrintVector(int *v, int ncols);
#endif
// eof
```

### C.3.2 源文件

以下“NodeArcCon.cpp”源文件包含前面头文件中声明的函数的定义。NodeArcConnectivity() 函数调用五个主要函数来确定由节点-弧连接矩阵表示的节点到节点路径：(1) SetProblemDimensions() 根据问题定义的常量整数值（“EXAMPLE = 3”）设置节点-弧连接矩阵的行数和列数；(2) SetupConnectivityMatrix() 设置由表示节点到节点连接的 1 和 0 组成的连接矩阵；(3) DetermineInitialNodeVector() 构造包含模型图源节点的初始节点向量；(4) SetupInitialTourVector() 在将包含路径节点正数的路径向量中放置“1”值；(5) BuildTour() 递归构建通过节点-弧连接矩阵的所有可能路径，这些路径要么结束于输出节点，要么结束于循环重复节点，表明存在反馈回路。Kelley 和 Pohl [1] 著作中的计时函数 time() 和 strftime() 在程序中用于表示 BuildTour() 函数中“for(node)”循环的结束，以便于识别。

这些函数（按字母顺序）BuildTour()、CheckRepeatedEntries()、DetermineInitialNodeVector()、FindBranchNodes()、FindCurrentTourPosition()、NumberOfOnes()、ResetTourVector() 和 SaveTourVector() 的说明在第 19 章中在将其引入 DiagramEng 应用程序时进行了介绍，此处不再重复；以下介绍的代码是自包含的，可以作为独立且更易于理解的应用程序运行。其余函数 SetProblemDimensions()、

- NodeArcConnectivity 应用程序的 NumberOfOnes() 等同于 DiagramEng 应用程序的 NumberOfOnesOnMatrixRow()。

