

![](img/a8606142bc4a7ea7790e3e66c279b754_218_0.png)

图 7.1 (a) 凸多边形和 (b) 非凸多边形的示例。

![](img/a8606142bc4a7ea7790e3e66c279b754_218_1.png)

图 7.2 (a) 点集 P 和 (b) P 的凸包。

![](img/a8606142bc4a7ea7790e3e66c279b754_218_2.png)

图 7.3 (a) 凸包过程的输入和 (b) 输出。

由于这是一个基本概念，许多算法正在被开发用于计算凸包。这些算法包括暴力法、包裹法、分治法和 quickhull。

## 7.2 计算凸包的算法

### 7.2.1 包裹算法

包裹算法 [2]，也称为 Jarvis March，是凸包算法中最简单的概念。它首先确定最左侧点作为起始当前点。换句话说，最左侧点是 x 坐标值最小的点。选择最左侧点的原因是该点绝对是凸包节点之一。被选作初始凸包节点的最左侧点称为 p。为了找到下一点 q，想象我们站在当前点 p，同时观察其余所有点。位于我们右侧最远的点将被选为下一个凸包节点或点 q。同样，当站在点 q 时，寻找下一点 r 或凸包的下一个节点也遵循相同条件。请注意，三元组 p、q 和 r 的选择点必须严格遵循逆时针方向。

一旦选择了第一个三元组，下一点 p 将用之前的 q 更新，而下一点 q 将用之前的 r 更新。下一点 r 将是距离当前点 q 最远的点，同样，三元组 p、q 和 r 遵循逆时针方向。必须重复此过程，直到到达第一个凸包节点。图 7.4 说明了使用包裹算法计算凸包的执行过程。

使用包裹算法查找凸包的算法可以总结如下：

```
Given: Set P of all points in a two-dimensional domain
Problem: To find the convex hull of P
Initialization:
p = min x; // the leftmost point
Select q; // the furthest point to the right side of current p
Select r; // the furthest point to the right side of current q
// Orientation of (p, q, r) must be counterclockwise
Process:
While (r != min x)
  Update p = q;
  Update q = r;
  Select r;
Endwhile
Output: The convex hull of P
```

### 7.2.2 Graham 扫描算法

需要确定点集中最底部的点，即 y 坐标值最小的点。这可以通过按 y 坐标升序对

![](img/a8606142bc4a7ea7790e3e66c279b754_220_0.png)

图 7.4 使用包裹算法计算凸包的执行过程。

点进行排序来实现。如果存在两个点具有相同的 y 坐标值，则将选择 x 坐标值较小的那个点。选定的最底部点将作为凸包的第一个点。其余 n - 1 个点通过围绕所选最底部点按逆时针方向按极角排序来考虑。请注意，计算实际角度效率不高；因此，围绕最底部点比较点的角度的另一种方法是使用方向。

Graham 扫描算法 [3] 遍历闭合路径并沿途移除凹点。凸包的前两个节点是排序数组中的前两个点。算法确定最近三个点组合的方向，以拒绝或接受第三个点。这些点分别表示为前一点 (p)、当前点 (c) 和下一点 (n)。如果 (p, c, n) 的方向是逆时针或左转，则接受 c。但是，如果方向不是逆时针或是右转，则需要拒绝 c。

图 7.5a 至 f 说明了使用 Graham 扫描算法计算凸包的执行过程。(a) 说明了一组七个点。(b) 中，最底部点作为锚点表示为点 p。蓝线表示按相对于所选锚点的角度递增顺序遍历所有点所形成的闭合路径。(c) 中，说明了初始的三个点集 (p, c, n)。这些点的方向是逆时针或左转；因此，点 c 被接受为凸包的第二个顶点

![](img/a8606142bc4a7ea7790e3e66c279b754_221_0.png)

图 7.5 查找凸包的 Graham 扫描算法执行过程。(a) 点，(b) p 作为锚点，(c) 初始 (p, c, n)，(d) 更新 (p, c, n)，(e) 更新 (p, c, n) 不是逆时针，(f) 更新后的 (p, c, n)，以及 (g) 凸包。

在凸包中。新的 (p, c, n) 集合被更新并确定方向，如 (d) 所示。同样，这些点的方向是逆时针；因此，点 c 被接受为凸包中的第三个顶点。

更新后的 (p, c, n) 如 (e) 所示，结果表明最近点组合的方向不是逆时针或是右转；因此，点 c 被丢弃。因此，使用前一点 p 和 c，但这次使用被丢弃点之后的下一点，即 n，如 (f) 所示。方向是逆时针；因此，点 c 被接受。重复此过程，直到所有凹点都被丢弃，只剩下被选为凸包的点。这七个点的最终凸包如 (g) 所示。

Graham 扫描算法 [3] 可以总结如下：

```
Given: Set P = {vi} of all points in a two-dimensional domain
Problem: To find the convex hull, S of P
Initialization:
Let S = {∅}
Process:
v1 = min y // the bottom-most point by comparing y-coordinates;
For i = 1 to n
    For j = 1 to n - 1
        Sort P in a polar angle around vi
    Endfor
Endfor
Add v1, v2 and v3 into S
For i = 4 to n
    If vi is "left turn"
        Add vi into S;
    Endif
Endfor
Output: The convex hull S of P
```

### 7.2.3 洋葱剥皮算法 [4]

给定平面上一组点 P = {vi}，其中 i = 1,2...n，使用任何可用技术成功计算出 P 的凸包。凸包内部的剩余点表示为 P'。重复计算 P' 的凸包的过程，直到内部不再有剩余点可用于构建凸包。这被称为 P 的洋葱剥皮，该过程会产生一系列嵌套凸包的层。图 7.6a 说明了一组 20 个随机点，图 7.6b 说明了结果的洋葱剥皮算法。与 Graham 扫描算法结合的洋葱剥皮算法可以总结如下：

```
Given: Set P = {vi} for i = 1,2...n of all points in a two-dimensional domain
Problem: To find the convex hull of P
Initialization:
Let Si = {∅}
Process:
v1 = min y // the bottom-most point by comparing y-coordinates
For i = 1 to n
    For j = 1 to n - 1
        Sort P in a polar angle around vi
    Endfor
Endfor
Add v1, v2 and v3 into S1
For i = 4 to n
    If vi is "left turn"
        Add vi into Si;
    Endif
Endfor
```

![](img/a8606142bc4a7ea7790e3e66c279b754_223_0.png)

图 7.6

(a) 点集 P 和 (b) 结果的洋葱剥皮算法。

```
c = n - |S_j|;
k = 1;
While c > 2
k++;
v1 = min y // the bottom-most point among the remaining points by comparing y-coordinates;
For i = 1 to n
For j = 1 to n - 1
Sort remaining P in a polar angle around v1;
Endfor
Endfor
Add v1, v2, and v3 into S_i;
For i = 4 to n
If v_i is "left turn"
Add v_i into S_i; //v_i is the remaining point;
Endfor
Update c = c - |S_i|;
Endwhile
Output: The layers of convex hulls S_i of P
```

### 7.2.4 Code7A：洋葱剥皮和 Graham 扫描

Code7A 是查找凸包的 Graham 扫描和洋葱剥皮算法的实现。Code7A 的输出如图 7.7 所示，该图显示了框内 30 个随机散布的节点。可以看出，图中创建了三层，并有两个剩余的内部点。单击 Compute 按钮后计算凸包。界面还允许通过 New Graph 按钮生成新图。Code7A 首先使用 Graham 扫描算法将外层创建为第一个凸包。使用洋葱剥皮算法，一旦创建了一层，将使用剩余点创建下一个凸包。创建凸包内层的此过程重复进行，直到最终剩余内部点的总数等于两个或更少。

Code7A 有两个源文件，Code7A.h 和 Code7A.cpp。在 Code7A.h 中，n 表示点的数量，该值从编辑框中获取。点由结构 Points 表示。还有三个按钮对象，分别名为 bCompute（用于 Compute）、bResult（用于 Result）和 bClear（用于 Clear）。其他重要对象和变量在表 7.1 中简要描述。

Code7A 的组织结构如图 7.8 所示。该图显示了项目中涉及的所有函数。处理从构造函数 CFP() 开始，它绘制主窗口以及 Compute、Result 和 Clear 按钮。构造函数调用 OnPaint()，它创建一组随机点并在指定的小矩形中绘制这些点。通过 OnResult() 计算并绘制凸包。通过 OnClear() 清除点和凸包。

主要引擎是 OnResult()，它应用洋葱剥皮算法和 Graham 扫描来计算一组点的凸包。该函数最初计算凸包的外层。锚点通过最低 y 坐标点来确定。点按递增极角排序，前三个

