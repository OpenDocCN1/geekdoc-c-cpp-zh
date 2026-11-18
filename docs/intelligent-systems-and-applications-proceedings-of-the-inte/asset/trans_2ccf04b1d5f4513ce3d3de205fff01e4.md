

## Algorithm 1. Simulated_Annealing_Floorplanning [6]

```
E0 = e1, e2, e3, ..., en; (*Initial Solution*)
E = E0; (*Assume that E = e1, e2, e3, ..., ei, ..., en*)
Best = E0
T = epsilon = DeltaV / ln(p) (*Initial temperature*)
Uphill = 0; (*Number of uphill moves made at a given temperature*)
MT = 0; (*Total number of moves at a given temperature*)
T = T0;
Repeat
  MT = uphill = Reject = 0;
  Repeat
    Select_Move(M);
    Case M of
      M1: Select two adjacent operands e and ej;
          NewE = Swap(E, e, ej);
      M2: Select a nonzero length chain C of operators;
          NewE = Complement(E, C);
      M3: Done = False
          While NOT(Done) Do
            Begin
              Select two adjacent operand e and operator e(i+1);
              If (ei, e(i+1)) and (2N(i+1) - i) Then Done = TRUE;
              End;
              NewE = Swap(E, ei, e(i+1));
            End Case
            MT = MT + 1;
            DeltaCost = Cost(NewE) - Cost(E);
            If (DeltaCost < 0) OR (Random < e^(-DeltaCost)) Then
              Begin
                If (DeltaCost > 0) Then uphill = uphill + 1;
                E = NewE; (*Accept NewE*)
                If Cost(E) < Cost(Best) Then Best = E;
              End
              Else Reject = Reject + 1; (*reject the move*)
            End If
          Until (uphill > N) OR (MT > 2N)
          T = lambda * T
Until (Reject / MT > 0.95) OR (T <= epsilon) OR Out_of_Time;
End
```

## 3.2 代价函数

### 3.2.1 着色定理与干扰检查

着色定理通过在无向图 G(V, E) 上给相邻顶点标记不同颜色来工作。顶点着色判定问题是寻找一个最小整数来表示不同的顶点颜色，一个整数对应一种颜色。相应的优化问题是为冲突图中所有顶点找到所需的最少颜色数。

### Algorithm 2. 颜色干扰检查定理

```
VERTEX_COLOR(G(V,E)){
for(i= 1 to |V|){
c=1;
while( ∃ a vertex adjacent to v_i, with color c) do {
c=c+1;
}
Label v_i with color c;
}
}
```

![](img/207b1156b3e1975e9436d1783250becc_359_0.png)

### 图 2. 芯片干扰检查示例

图 2(a) 显示了芯片布局的一种状态。为了形成如图 2(c) 和 (f) 所示的干扰图，从每个芯片边界发出水平和垂直扫描。与任何其他芯片的干扰被记录并与源芯片形成连接。得到的冲突图如图 2(b) 和 (c) 所示，分别对应水平和垂直扫描。最后，通过组合图 2(b) 和 (c)，在图 2(d) 中形成一个完整的冲突图。

如算法 2 所示，在对无向图 G(V, E) 的顶点进行着色的过程中，所有点的初始颜色 c（c 表示作为正整数的颜色）相同（c = 0），如图 2(c) 所示，并依次扫描每个相邻点。首先将点扫描为颜色 1（c = 1）；如果发现该点的相邻点具有相同颜色，则在此点使用不同颜色（c = c + 1）。请注意，扫描点检查该点的所有相邻点；干扰模式确保相邻点的颜色不相同，如图 2(f) 所示。

### 3.2.2 线段树

检查两个芯片之间干扰模式的一种简单方法是通过对芯片在 x 和 y 方向上的两个线段进行穷举比较。这很容易导致与芯片数量成线性的复杂度。本研究提出了一种用于干扰检查的线段树方法，具有对数效率。首先对所有芯片的 x 和 y 坐标进行排序，并存储在线段树结构中。

主要线段树结构的构建如下：

- 1. 对顶点的所有基本矩形坐标 x、y 值进行排序（过滤重复值）并存储在数组中。数组的 x 坐标充当扫描点。
- 2. 对 y 坐标进行排序，作为构建线段树的基础。
- 3. 为了构建二叉树，使叶子节点（leaves）的 y 坐标刚好足以覆盖排序后的数组。
- 4. 二叉树中的每个节点存储由数组索引覆盖的线段编号和 y 值，如图 3 所示。

然后我们介绍插入线段并记录线段值范围的过程。在插入第二个线段时，我们检查以确定线段值是否与第一个线段干扰。在读取值时，特别要注意检查两个矩形坐标的端点是否完全重叠。如果忽略检查，则重叠点的 y 坐标数组会被读取两次，但实际上图上不会产生干扰。

示例如图 3 所示。线段 A 和 B 是通过完成叶子节点和数组的 y 坐标得到的。插入线段 A 并读取值段，如图 3 所示。然后插入线段 B，在图 3 右侧得到第二个读取值。然后我们检查 y 坐标数组；如果值大于一，则识别出干扰。然后我们在叶子节点中标记矩形和芯片 ID，并将它们添加到冲突图的拓扑中。

![](img/207b1156b3e1975e9436d1783250becc_360_0.png)

## 4. 实验结果

### 4.1 测试平台

所提算法已使用 C 语言在 PC 上实现作为测试平台。测试平台的硬件规格和软件版本如表 1 所示。

| | 名称 | 规格 |
|---|---|---|
| 硬件 | IBM Compatible | Pentium M 1.6 GHz |
| 操作系统 | Microsoft Windows XP | Microsoft Windows XP home edition |
| 编译器 | C++ 语言 | Microsoft visual C++ 6.0 |

### 4.2 测试用例与结果

本文使用三个不同的模块项目，对不同芯片输入规格下所提不同算法的实现进行了验证。表 2 中使用了三个包含不同芯片尺寸和方向的测试用例。测试用例 1 和 2 中列出了包含六个芯片的输入模块。测试用例 2 包含八个芯片模块。

本文使用模拟退火算法和归一化波兰表达式来求解面积、芯片布局和代价，获得总面积最小的最佳平面布局。最后，可以在良好计算时间下绘制出切割代价最小的直观最优结果。

本文初始化了一个晶圆输入模块规格；显示了模块在第一版布局和程序运行后的初始结果。请注意，这不是晶圆布局的最佳结果，因为第一版程序仅考虑了晶圆布局优化的总面积；未考虑晶圆切割代价。通过在第二版程序中添加图形干扰检查、着色理论、代价计算和线段树，如表 2 右侧列所示，获得了满意的结果。模拟退火算法对每个扰动函数，在每次布局后使用三位移法移动作为输入；程序运行后的图形干扰、着色理论和代价操作被用作扰动函数的结果，以获得晶圆布局切割优化。

未来工作将涵盖对 UMC、TSMC 等主要晶圆代工厂的真实工业练习进行测试。还可以包含不进行干扰检查的测试结果，以增强我们着色和线段树算法的有效性。

### 表 2. 芯片测试用例与最佳切割结果

| 测试用例 | 芯片尺寸（宽/高） | S.A. 初始条件 | S.A. 之后 |
|---|---|---|---|
| 1 | 2/3 | | |
| | 2/2 | | |
| | 1/3 | | |
| | 2/3 | | |
| | 1/2 | | |
| | 2/2 | | |
| | 性能 | 总面积：28 | 总面积：25 时间：0.813 msec |
| 2 | 3/3 | | |
| | 2/2 | | |
| | 1/3 | | |
| | 2/3 | | |
| | 1/2 | | |
| | 2/2 | | |
| | 性能 | 总面积：33 | 总面积：30 时间：0.721 msec |
| 3 | 2/3 | | |
| | 2/3 | | |
| | 2/3 | | |
| | 1/3 | | |
| | 2/4 | | |
| | 4/2 | | |
| | 1/4 | | |
| | 2/4 | | |
| | 性能 | 总面积：69 | 总面积：49 时间：0.952 msec |

## 参考文献

- 1. Gang Xue, Ruiqi Tian, David Z. Pan, Martin D.F. Wong，“面向掩模组优化的多目标平面布局器”。
- 2. Andrew B. Kahng, Ion Mandoiu, Qinke Wang, Xu Xu, Alex Z. Zelikovsky，“多项目光罩平面布局与晶圆切割”。
- 3. A.M.C. Almeida, Ernesto Q.V. Martins, Rosalia D. Rodrigues，“最优切割方向和矩形方向算法”。

