

![](img/207b1156b3e1975e9436d1783250becc_349_0.png)

LPRA的另一个阶段是生成并插入逃逸点。图2展示了在源点和目标点之间生成和插入逃逸点规则的方法。标签S、D和E分别代表源点、目标点和逃逸点。首先，在S所在的直线上生成四个名为E1到E4的逃逸点。一个点的X和Y坐标交叉将被识别为逃逸点。相同的程序也适用于D标签获得三个名为E5到E7的逃逸点的目标直线。一旦逃逸点在源点和目标点之间成功生成，将执行基于线探测路由算法的回溯模块，以找出源点和目标点之间的路由路径。

![](img/207b1156b3e1975e9436d1783250becc_349_1.png)

LPRA的图形用户界面提供两个因素和三个功能来模拟各种路由情况。一个因素称为复杂率，另一个因素即顶点数量。LPRA使用复杂率来生成由直线组成的随机路由路径。因此，复杂率的值越大，随机生成的路由路径就越多。另一方面，顶点数量代表顶点的路由。通常，芯片的引脚在用于路由的网格图模型中表示为顶点。在顶点数量中，第一个顶点设置为源点，其余为目标点。LPRA中的三个功能分别设计为随机生成路由测试用例、显示路由结果以及通过线探测算法执行路由。第一个功能不仅初始化LPRA，还根据复杂率和顶点数量生成随机直线。第二个功能以逐步方式从源点和目标点描绘路由结果。第三个功能在提供两个因素后立即显示结果。

## 3 实验结果

本节将演示两个线探测路由器示例，复杂率和顶点数量分别为200、1000和30、7。从SOC复杂性角度来看，在设计SOC生产力时，路由路径有无限可能的组合。因此，设计师可以通过LPRA中的复杂率函数来安排路由路径的复杂性。从交叉角度来看，高复杂率可能比低复杂率有更多交叉线。这意味着执行线探测路由算法时将生成更多逃逸点。因此，由于逃逸点更多，源点和目标点之间路由路径的成功率较高。为考虑灵活性和可重用性问题，LPRA中的复杂率没有任何限制，即使设计师输入100或更多。另一方面，LPRA也需要顶点数量。设计师可以在LPRA中模拟任何顶点数量，以满足SOC中逐渐增加的芯片引脚。

第一个示例将复杂率和顶点数量分别设置为200和1000。图3显示了示例1的初始化、随机生成直线和结果。由于复杂率为200，存在许多直线交叉。然而，标签A无法路由，因为它是孤岛。从图3的路由路径可以看出，所有顶点都将成功路由，但只有标签A失败。

作为示例2，复杂率设置为30，顶点数量为7。由于复杂率为30，图4显示的路由路径较少。此外，六个目标点从A到F，源点是标签S。我们观察到三个顶点A、E和F无法路由，因为它们位于孤岛中。图4展示了示例2的LPRA结果。显然，有三个顶点完全成功路由。

表1显示了100个顶点和复杂率从20到100的5个实验结果，分别在第2列和第3列显示。第4列和第5列显示孤岛数量和路由数量。最后一列表示，如果存在路由路径，则所有路由路径都在源点和目标点之间连接。

![](img/207b1156b3e1975e9436d1783250becc_351_0.png)

图3. 示例1的LPRA结果。

![](img/207b1156b3e1975e9436d1783250becc_351_1.png)

图4. 示例2的LPRA结果。

表1. 100个顶点和复杂率从20到100的实验结果

| | 复杂率 | 顶点数量 | 孤岛数量 | 路由数量 | 路由失败数量 |
|---|---|---|---|---|---|
| 案例 3 | 20 | 100 | 39 | 61 | 0 |
| 案例 4 | 40 | 100 | 36 | 64 | 0 |
| 案例 5 | 60 | 100 | 14 | 86 | 0 |
| 案例 6 | 80 | 100 | 6 | 94 | 0 |
| 案例 7 | 100 | 100 | 10 | 90 | 0 |

## 4 结论

我们提出了一种名为LPRA的路由工具，用于解决SOC上的复杂路由问题。本文演示了如何通过LPRA成功路由SOC引脚。考虑到复杂性和引脚数量的快速增加，我们在LPRA上实现了两种功能，即复杂率和顶点数量，以应用于各种SOC应用。此外，还考虑了用于说明顶点路由路径结果的GUI。为了展示LPRA的可行性，我们使用了两个示例和5个案例来显示路由结果。根据实验结果，LPRA是解决SOC路由问题的有用工具。

## 参考文献

- 1. C. Y. Lee, “An algorithm for path connections and its applications,” IRE Transactions on Electronic Computers, vol. EC-10, no. 3, pp. 346-365, September 1961.
- 2. K. Mikami and K. Tabuchi, “A computer program for optimal routing of printed circuit connections,” IFIPS Processing, vol. II-47, pp. 1475-1478, 1968.
- 3. D. W. Hightower, “A solution to the line routing problem on a continuous plane,” Proceeding of the 6th design automation workshop, 1969.
- 4. M. M. Ozdal and M. D. F. Wong, “A provably good algorithm for high performance bus routing,” IEEE/ACM International Conference on CAD (ICCAD), pp 830-837, Nov. 7-11 2004.
- 5. N. Sherwani, “Algorithm for VLSI physical design automation,” Kluwer academic publishers, 1999.
- 6. R. Lembach, R. A. Arce-Nazario, D. Eisenmenger and C. Wood, “A Diagnostic Method for Detecting and Assessing the Impact of Physical Design Optimizations on Routing,” in Proc. of the 2005 International Symposium on Physical Design (ISPD 2005), pp. 1-5, April 2005.
- 7. C.-C. Tsai, C.-C. Kuo, and T.-Y. Lee,”Post-routing double-via insertion for X-architecture clock tree yield improvement,” IEICE Transactions on Fundamentals of Electronics, Communications and Computer Sciences, vol. E94–A, no. 2, pp. 706-716, February, 2011.

## 多项目晶圆芯片色彩干扰检查切割方案

Chihhsiong Shih, Minlong Huang 和 Zhaolong Liang

东海大学计算机科学系
shihc@go.thu.edu.tw

摘要。在晶圆生产过程中，成本是一个重要因素。由于不同芯片的要求，需要不同的芯片裸片排列来生成这些芯片。
此外，本研究提出了一种适用于切割方案的放置和切割算法。除了最佳位置，本研究还考虑最佳切割，以通过减少切割方案中的切片碰撞机会来降低生产成本。放置和切割算法使用分层算法。首先，初始化不同芯片的位置以简化输入。其次，使用切片树来安排具有最小切割的芯片放置。一种结合垂直和水平冲突及着色定理的模拟退火算法用于优化晶圆平面图的放置和切割。
在着色算法（用作SA算法的目标函数）的切割冲突决策期间，比较了两种不同的方法。第一种方法考虑每个芯片的宽度和高度的枚举，以决定它们是否相互冲突。另一种方法使用线段树数据结构来减少计算时间。第二种方法不仅在运行时间上优于第一种方法，而且显示出直观合理的切割结果，以最大化芯片数量。

## 1 引言

目前晶圆制造技术已达到成熟阶段，但晶圆制造面向大规模生产。每当存在晶圆研究需求（通常用于晶圆制造原型制作）时，需求量都很小。在相同数量的掩模和晶圆下，生产成本确实很高。一种特殊合同已发展成为晶圆（MPW，多项目晶圆）系统。即在同一晶圆上放置不同尺寸的晶粒进行切割过程。MPW最大的问题是晶圆利用率（wafer utilization）。不同尺寸晶粒的不当放置往往会导致制造成本巨大损失，远高于普通晶圆切割。

