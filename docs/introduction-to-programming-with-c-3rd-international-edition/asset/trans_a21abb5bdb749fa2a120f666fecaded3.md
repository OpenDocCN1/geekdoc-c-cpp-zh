

包裹一块石头。) 程序随机生成一个数字 0、1 或 2，分别代表剪刀、石头或布。程序提示用户输入一个数字 0、1 或 2，并显示一条消息，指示用户或计算机是赢、输还是平局。以下是示例运行：

```
scissor (0), rock (1), paper (2): 1
The computer is scissor. You are rock. You won
```

```
scissor (0), rock (1), paper (2): 2
The computer is paper. You are paper too. It is a draw
```

## 3.16 (计算等边三角形的面积)
编写一个程序，读取三角形的三条边，如果输入有效则计算面积。否则，显示输入无效。如果三角形的所有边都相等，则输入有效。

## 3.17 (求整数中各位数字之和)
编程练习 2.6 提示用户输入 0 到 1000 之间的整数，并显示整数中所有数字之和。编写一个程序，提示用户输入一个三位整数。如果输入有效，程序显示整数中所有数字之和；否则，显示一条消息，指示该整数不是三位数，因此无效。

## 3.18 (游戏：四个数字的乘法)
清单 3.4，SubtractionQuiz.cpp，随机生成一个减法问题。修改程序以随机生成一个包含四个小于 5 的整数的乘法问题。

## 综合

## 3.19 (几何：圆内的点？)
编写一个程序，提示用户输入一个点 (x, y)，并检查该点是否在以 (0, 0) 为圆心、半径为 10 的圆内。例如，(4, 5) 在圆内，(9, 9) 在圆外，如图 3.7a 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_133_0.png)

图 3.7 (a) 圆内和圆外的点。(b) 矩形内和外的点。

(提示：如果点到 (0, 0) 的距离小于或等于 10，则该点在圆内。计算距离的公式是 √((x2 − x1)² + (y2 − y1)²)。测试程序以覆盖所有情况。) 这里显示了两个示例运行：

```
Enter a point with two coordinates: 4 5 [Enter]
Point (4, 5) is in the circle
```

```
Enter a point with two coordinates: 9 9 [Enter]
Point (9, 9) is not in the circle
```

## 3.20 (几何：矩形内的点？)
编写一个程序，提示用户输入一个点 (x, y)，并检查该点是否在以 (0, 0) 为中心、宽度为 10、高度为 5 的矩形内。例如，(2, 2) 在矩形内，(6, 4) 在矩形外，如图 3.7b 所示。(提示：如果点到 (0, 0) 的水平距离小于或等于 10 / 2 且垂直距离小于或等于 5 / 2，则该点在矩形内。测试程序以覆盖所有情况。) 以下是两个示例运行：

```
Enter a point with two coordinates: 2 2 [Enter]
Point (2, 2) is in the rectangle
```

```
Enter a point with two coordinates: 6 4 [Enter]
Point (6, 4) is not in the rectangle
```

## 3.21 (游戏：抽一张牌)
编写一个程序，模拟从一副 52 张的牌中抽取一张牌。你的程序应显示牌的点数 (A, 2, 3, 4, 5, 6, 7, 8, 9, 10, J, Q, K) 和花色 (梅花, 方块, 红桃, 黑桃)。以下是该程序的示例运行：

```
The card you picked is Jack of Hearts
```

## 3.22 (几何：相交点)
直线 1 上的两个点分别为 (x1, y1) 和 (x2, y2)，直线 2 上的两个点分别为 (x3, y3) 和 (x4, y4)，如图 3.8a–b 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_134_0.png)

图 3.8 两直线在 (a 和 b) 中相交，两直线在 (c) 中平行。

两直线的交点可通过求解以下线性方程组得到：

```
(y1 - y2)x - (x1 - x2)y = (y1 - y2)x1 - (x1 - x2)y1
(y3 - y4)x - (x3 - x4)y = (y3 - y4)x3 - (x3 - x4)y3
```

该线性方程可使用克拉默法则求解（参见编程练习 3.3）。如果方程无解，则两直线平行（图 3.8c）。编写一个程序，提示用户输入四个点并显示交点。以下是一些示例运行：

```
Enter x1, y1, x2, y2, x3, y3, x4, y4: 2 2 5 -1.0 4.0 2.0 -1.0 -2.0 Enter
The intersecting point is at (2.88889, 1.1111)
```

```
Enter x1, y1, x2, y2, x3, y3, x4, y4: 2 2 7 6.0 4.0 2.0 -1.0 -2.0 Enter
The two lines are parallel
```

## 3.23 (几何：三角形内的点？)
假设一个直角三角形如下图所示放置在平面上。直角顶点位于 (0, 0)，另外两个点位于 (200, 0) 和 (0, 100)。编写一个程序，提示用户输入一个带有 x 和 y 坐标的点，并确定该点是否在三角形内。

![](img/ee1edca5e149dc7b6a059a942086b278_135_0.png)

以下是示例运行：

```
Enter a point's x- and y-coordinates: 100.5 25.5 Enter
The point is in the triangle
```

```
Enter a point's x- and y-coordinates: 100.5 50.5 Enter
The point is not in the triangle
```

## 3.24 (使用 && 和 || 运算符)
编写一个程序，提示用户输入一个整数，并判断它是否能同时被 5 和 6 整除，是否能被 5 或 6 整除，以及是否能被 5 或 6 整除但不能同时被两者整除。以下是该程序的示例运行：

```
Enter an integer: 10 Enter
Is 10 divisible by 5 and 6? false
Is 10 divisible by 5 or 6? true
Is 10 divisible by 5 or 6, but not both? true
```

## 3.25 (几何：两个矩形)
编写一个程序，提示用户输入两个矩形的中心 x、y 坐标、宽度和高度，并判断第二个矩形是否在第一个矩形内部或与第一个矩形重叠，如图 3.9 所示。测试程序以覆盖所有情况。

![](img/ee1edca5e149dc7b6a059a942086b278_136_0.png)

图 3.9 (a) 一个矩形在另一个矩形内部。(b) 一个矩形与另一个矩形重叠。

以下是示例运行：

```
Enter r1's center x-, y-coordinates, width, and height: 2.5 4 2.5 43
Enter r2's center x-, y-coordinates, width, and height: 1.5 5 0.5 3
r2 is inside r1
```

```
Enter r1's center x-, y-coordinates, width, and height: 1 2 3 5.5
Enter r2's center x-, y-coordinates, width, and height: 3 4 4.5 5
r2 overlaps r1
```

```
Enter r1's center x-, y-coordinates, width, and height: 1 2 3 3
Enter r2's center x-, y-coordinates, width, and height: 40 45 3.2
r2 does not overlap r1
```

## 3.26 (几何：两个圆)
编写一个程序，提示用户输入两个圆的中心坐标和半径，并判断第二个圆是否在第一个圆内部或与第一个圆重叠，如图 3.10 所示。(提示：如果两个圆心之间的距离 <= |r1 - r2|，则 circle2 在 circle1 内部；如果两个圆心之间的距离 <= r1 + r2，则 circle2 与 circle1 重叠。测试程序以覆盖所有情况。)

![](img/ee1edca5e149dc7b6a059a942086b278_136_1.png)

图 3.10 (a) 一个圆在另一个圆内部。(b) 一个圆与另一个圆重叠。

以下是示例运行：

```
Enter circle1's center x-, y-coordinates, and radius: 0.5 5.1 13 <Enter>
Enter circle2's center x-, y-coordinates, and radius: 1 1.7 4.5 <Enter>
circle2 is inside circle1
```

```
Enter circle1's center x-, y-coordinates, and radius: 3.4 5.7 5.5 <Enter>
Enter circle2's center x-, y-coordinates, and radius: 6.7 3.5 3 <Enter>
circle2 overlaps circle1
```

```
Enter circle1's center x-, y-coordinates, and radius: 3.4 5.5 1 <Enter>
Enter circle2's center x-, y-coordinates, and radius: 5.5 7.2 1 <Enter>
circle2 does not overlap circle1
```

## 3.27 (当前时间)
修改编程练习 2.8，以使用 12 小时制显示小时。以下是示例运行：

```
Enter the time zone offset to GMT: -5 <Enter>
The current time is 4:50:34 AM
```

## 3.28 (财务：货币兑换)
编写一个程序，提示用户输入从美元到人民币的汇率。提示用户输入 0 以将美元转换为人民币，输入 1 以将人民币转换为美元。提示用户输入美元或人民币金额，以分别将其转换为人民币或美元。以下是示例运行：

```
Enter the exchange rate from dollars to RMB: 6.81 <Enter>
Enter 0 to convert dollars to RMB and 1 vice versa: 0 <Enter>
Enter the dollar amount: 100 <Enter>
$100 is 681 yuan
```

```
Enter the exchange rate from dollars to RMB: 6.81 <Enter>
Enter 0 to convert dollars to RMB and 1 vice versa: 1 <Enter>
Enter the RMB amount: 10000 <Enter>
10000.0 yuan is $1468.43
```

```
Enter the exchange rate from dollars to RMB: 6.81 <Enter>
Enter 0 to convert dollars to RMB and 1 vice versa: 5 <Enter>
Incorrect input
```

