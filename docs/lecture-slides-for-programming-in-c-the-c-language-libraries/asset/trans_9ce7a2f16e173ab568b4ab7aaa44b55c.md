

## 当前舍入模式的影响

- 当前舍入模式影响：
- 常量表达式之外的浮点算术运算结果
- 标准库数学函数的结果（例如，sin、cos、tan、exp、log 和 sqrt）
- 浮点到浮点的隐式转换和强制转换
- 字符串转换（例如，strtod）
- 库舍入函数 nearbyint、rint 和 lrint
- 当前舍入模式不影响：
- 浮点到整数的隐式转换和强制转换（始终向零舍入）
- 常量表达式中浮点算术运算的结果（始终舍入至最近）
- 库函数 round、lround、ceil、floor 和 trunc
- 许多受当前舍入模式影响的事物的行为
- 由于某些算法可能依赖于使用特定的舍入模式，必须始终小心恢复先前的舍入模式

### 舍入模式示例

```
#include <iostream>
#include <cmath>
#include <cfenv>
#include <limits>

#pragma STDC FENV_ACCESS ON

int main() {
    std::cout.precision(std::numeric_limits<double>::max_digits10);
    int old_mode = std::fegetround();
    int modes[] = {FE_TONEAREST, FE_TOWARDZERO, FE_UPWARD, FE_DOWNWARD};
    for (auto mode : modes) {
        if (std::fesetround(mode)) {abort();}
        std::cout << std::sqrt(2.0) << '\n';
    }
    if (std::fesetround(old_mode)) {abort ();};
    std::cout << std::sqrt(2.0) << '\n';
}

/* Example output:
1.4142135623730951
1.4142135623730951
1.4142135623730952
1.4142135623730951
1.4142135623730951
*/
```

## 第 6.5.1 节

## 几何处理中的应用

### 几何谓词

- 间隔算术在几何处理中经常被使用
- 间隔算术的一个应用是高效实现精确几何谓词
- 几何谓词测试涉及点、线和平面等几何对象的少量可能性之一
- 一些基本几何谓词包括测试以下事项：
  - 点位于有向直线的哪一侧（即，二维方向测试）
  - 点位于有向平面的哪一侧（即，三维方向测试）
  - 点位于圆的哪一侧（即，内切圆测试）
  - 点位于球的哪一侧（即，内切球测试）
- 如上述的几何谓词在许多几何算法中至关重要
- 精确谓词是指必须始终产生正确结果的谓词

### 过滤几何谓词

- 确定几何谓词的结果涉及算术计算
- 如果用于计算的算术不精确，谓词可能产生错误结果
- 绝大多数算法无法容忍来自谓词的错误结果
- 不幸的是，使用精确算术成本极高
- 使用间隔算术快速确定感兴趣的数值结果的界限
- 如果从间隔算术获得的界限足以确定谓词结果，则可避免使用精确算术的高成本
- 只有在界限不足时，才使用精确算术重新计算结果
- 在实践中，间隔算术通常足以确定谓词结果，从而大幅提高效率

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1648_0.png)

- 给定 \(\mathbb{R}^2\) 中的三个点 \(a = (a_x, a_y)\)、\(b = (b_x, b_y)\) 和 \(c = (c_x, c_y)\)，确定点 \(c\) 位于通过 \(a\) 和 \(b\) 的有向直线的哪一侧
- 可以通过 \(2 \times 2\) 矩阵行列式的符号来确定
- orient2d(a, b, c) = det \(\begin{bmatrix} a_x - c_x & b_x - c_x \\ a_y - c_y & b_y - c_y \end{bmatrix}\)
- 如果 orient2d(a, b, c) 为正、负或零，则 \(c\) 分别位于通过 \(a\) 和 \(b\) 的有向直线的左侧、右侧或共线上

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1649_0.png)

- 设 a、b 和 c 为按逆时针（CCW）顺序排列的多边形的三个连续顶点
- 当且仅当对于每个 a、b、c 的选择，c 位于通过 ab 的有向直线左侧（即，orient2d(a,b,c) > 0）时，多边形是严格凸的
- 当且仅当对于每个 a、b 和 c，c 位于通过 ab 的有向直线左侧或共线上（即，orient2d(a,b,c) >= 0）时，多边形是凸的

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1650_0.png)

- 给定 \(\mathbb{R}^3\) 中的四个点 \(a = (a_x, a_y, a_z)\)、\(b = (b_x, b_y, b_z)\)、\(c = (c_x, c_y, c_z)\) 和 \(d = (d_x, d_y, d_z)\)，确定点 \(d\) 位于通过 \(a\)、\(b\) 和 \(c\) 的有向平面的哪一侧
- 可以通过 \(3 \times 3\) 矩阵行列式的符号来确定
- orient3d(a, b, c, d) = det \(\begin{bmatrix} a_x - d_x & b_x - d_x & c_x - d_x \\ a_y - d_y & b_y - d_y & c_y - d_y \\ a_z - d_z & b_z - d_z & c_z - d_z \end{bmatrix}\)
- 如果 orient3d(a, b, c, d) 为正、负或零，则 \(d\) 分别位于通过 \(a\)、\(b\) 和 \(c\) 的有向平面下方、上方或共平面上

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1651_0.png)

- 给定 \(\mathbb{R}^2\) 中的四个点 $a = (a_x, a_y)$、$b = (b_x, b_y)$、$c = (c_x, c_y)$ 和 $d = (d_x, d_y)$，确定 $d$ 是在通过 $a$、$b$ 和 $c$ 的圆内、圆外还是在圆上
- 可以通过 \(3 \times 3\) 矩阵行列式的符号来确定
- 将点 $a$、$b$、$c$ 和 $d$ 向上（在第三维度）投影到抛物面 $f(x, y) = x^2 + y^2$ 上以获得四个点（在 \(\mathbb{R}^3\) 中）$a'$、$b'$、$c'$ 和 $d'$；然后对所得四个点执行三维方向测试
- inCircle(a,b,c,d) = orient3d(a',b',c',d')，其中 $a' = (a_x, a_y, a_x^2 + a_y^2)$、$b' = (b_x, b_y, b_x^2 + b_y^2)$、$c' = (c_x, c_y, c_x^2 + c_y^2)$ 和 $d' = (d_x, d_y, d_x^2 + d_y^2)$
- 如果 inCircle(a,b,c,d) 为正、负或零，则 $d$ 分别位于通过 $a$、$b$ 和 $c$ 的圆内、圆外或在圆上

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1652_0.png)

- 给定两条线段 $ab$ 和 $cd$ 以及向量 $v$，确定与 $cd$ 的方向相比，$ab$ 的方向是更接近、较不接近还是同样接近 $v$ 的方向
- 可以通过涉及点积的计算结果来确定
- prefDir(a,b,c,d,v) = |d-c|^2 ((b-a) \cdot v)^2 - |b-a|^2 ((d-c) \cdot v)^2
- 如果 prefDir(a,b,c,d,v) 为正、负或零，则与 $cd$ 的方向相比，$ab$ 的方向分别更接近、较不接近或同样接近 $v$ 的方向

顶点集 V 的三角剖分是三角形集 T，使得：

- T 中所有三角形的顶点的并集是 V；
- T 中任何两个三角形的内部不相交；且
- T 中三角形的并集是 V 的凸包。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1653_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1653_1.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1653_2.png)

- 如果三角剖分中的每个三角形的外接圆内部不包含任何顶点，则该三角剖分被称为 Delaunay 三角剖分。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1654_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1654_1.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1654_2.png)

- Delaunay 三角剖分最大化三角剖分中所有三角形的最小内角
- 尽可能避免细长三角形
- 细长三角形通常用于插值时不理想；可能导致较大的离散化误差和较大的导数误差
- 只有在没有四个点共圆时，Delaunay 三角剖分才保证是唯一的
- 当不唯一时，存在从所有可能的 Delaunay 三角剖分集合中做出唯一选择的方案，例如：
  C. Dykken 和 M. S. Floater. 用于解决 Delaunay 三角剖分非唯一性的首选方向。
  计算几何——理论与应用，34:96–101，2006。
- Delaunay 三角剖分的对偶图是 Voronoi 图（外接圆中心变成顶点，原始顶点变成面）

