

## 第 13 章 递归查询

### 本章内容

- 了解递归处理
- 定义递归查询
- 寻找使用递归查询的方法

SQL 直到 SQL-92 为止的主要批评之一，是其无法实现 _递归处理_。许多用其他方法难以解决的重要问题，通过递归解决方案可以迎刃而解。SQL:1999 中包含的扩展允许使用递归查询——这极大地扩展了语言的能力。如果你的 SQL 实现包含递归扩展，你可以高效地解决一大类新问题。然而，由于递归不是核心 SQL 的一部分，许多当前可用的实现都不包含它。

### 什么是递归？

递归是一种在 Logo、LISP 和 C++ 等编程语言中流行多年的特性。在这些语言中，你可以定义一个 _函数_（一条或多条命令的集合），用于执行特定操作。主程序通过发出名为 _函数调用_ 的命令来调用该函数。如果函数在其操作过程中调用自身，那么你就拥有了最简单的递归形式。

在其某个函数中使用递归的简单程序，生动地说明了递归的乐趣与陷阱。以下用 C++ 编写的程序会在计算机屏幕上绘制一个螺旋。它假设绘图工具最初指向屏幕顶部，并包含三个函数：

- 函数 `line(n)` 绘制一条长度为 `n` 个单位的直线。
- 函数 `left_turn(d)` 将绘图工具逆时针旋转 `d` 度。

你可以按如下方式定义函数 spiral(segment)：

```cpp
void spiral(int segment)
{
    line(segment)
    left_turn(90)
    spiral(segment + 1)
};
```

如果从主程序调用 spiral(1)，将发生以下操作：

- spiral(1) 向屏幕顶部绘制一条长度为一个单位的直线。
- spiral(1) 向左转 90 度。
- spiral(1) 调用 spiral(2)。
- spiral(2) 向屏幕左侧绘制一条长度为两个单位的直线。
- spiral(2) 向左转 90 度。
- spiral(2) 调用 spiral(3)。
- 依此类推...

最终，程序将生成图 13-1 所示的螺旋。

![](img/53aa434bb0522d8a751315156b105fa3_301_0.png)

### 休斯顿，我们有麻烦了

好吧，好吧，这里的情况不像阿波罗 13 号飞船在前往月球途中主氧罐爆炸时那么严重。你的问题是，这个螺旋绘图程序不断调用自身并绘制越来越长的直线。它会一直这样做，直到运行它的计算机耗尽资源，并且（如果你运气好的话）在屏幕上显示一个令人讨厌的错误消息。如果你运气不好，计算机就会直接崩溃。

### 失败不是选项

前一节描述的场景展示了使用递归的危险之一。一个编写为调用自身的程序会调用自身的一个新实例——而该实例又会调用另一个实例，如此无限循环。这通常不是你想要的。（想想某个戴着巫师帽的卡通老鼠试图阻止所有那些行进的扫帚……）

为解决这个问题，程序员会在递归函数中包含一个终止条件——即对递归深度的限制——以便程序执行所需操作后优雅终止。你可以在螺旋绘图程序中加入终止条件，以节省计算机资源并防止程序员头晕目眩：

```cpp
void spiral2(int segment)
{
    if (segment <= 10)
    {
        line(segment)
        left_turn(90)
        spiral2(segment + 1)
    }
};
```

当你调用 spiral2(1) 时，它会执行，然后（递归地）调用自身，直到 segment 的值超过 10。当 segment 等于 11 时，if (segment <= 10) 构造返回 False 值，内部花括号中的代码将被跳过。控制权返回到 spiral2 的上一次调用，然后从那里一路返回到第一次调用，之后程序终止。图 13-2 显示了发生的调用和返回序列。

图 13-2：通过递归调用向下，然后再向上返回以终止。

```
call spiral2(1)
  call spiral2(2)
    call spiral2(3)
      call spiral2(4)
        call spiral2(5)
          call spiral2(6)
            call spiral2(7)
              call spiral2(8)
                call spiral2(9)
                  call spiral2(10)
                    call spiral2(11)
```

每当函数调用自身时，就会使你离发起该操作的主程序远去一层。为了让主程序继续运行，最深层的迭代必须将控制权返回给调用它的迭代。该迭代也必须同样处理，一直将控制权返回到最初调用递归函数的主程序。

> 当你事先不知道代码应重复多少次时，递归是一种反复执行代码的强大工具。它非常适合搜索树形结构，例如家谱、复杂的电子电路或多级分销网络。

### 什么是递归查询？

递归查询是功能上依赖于自身的查询。这种功能依赖的最简单形式是这样的：查询 Q1 在查询表达式的主体中涉及自身。更复杂的情况是，查询 Q1 依赖于查询 Q2，而查询 Q2 又依赖于查询 Q1。无论第一次和第二次调用同一查询之间有多少个查询，仍然存在功能依赖，并且仍然涉及递归。如果这听起来很奇怪，别担心：它的工作原理如下 . . .

### 在哪里可能会使用递归查询？

递归查询可能帮助你在处理各种问题时节省时间并减少挫败感。例如，假设你拥有一张通行证，可让你免费乘坐（虚构的）Vannevar 航空公司的任何航班。太酷了。接下来你会问：“我可以免费去哪里？”FLIGHT 表包含 Vannevar 运营的所有航班。表 13-1 显示了每个航班的航班号、出发地和目的地。

| 航班号 | 出发地 | 目的地 |
| :--- | :--- | :--- |
| 3141 | Portland | Orange County |
| 2173 | Portland | Charlotte |
| 623 | Portland | Daytona Beach |
| 5440 | Orange County | Montgomery |
| 221 | Charlotte | Memphis |
| 32 | Memphis | Champaign |
| 981 | Montgomery | Memphis |

图 13-3 在美国地图上展示了航线。

![](img/53aa434bb0522d8a751315156b105fa3_304_0.png)

**图 13-3**
Vannevar 航空公司航线图。

要开始你的度假计划，请按如下方式使用 SQL 为 FLIGHT 创建数据库表：

```sql
CREATE TABLE FLIGHT (
    FlightNo    INTEGER    NOT NULL,
    Source      CHAR (30),
    Destination CHAR (30) );
```

创建表后，你可以使用表 13-1 中的数据对其进行填充。

假设你从 Portland 出发，想去拜访在 Montgomery 的朋友。你自然会想：“如果我从 Portland 出发，通过 Vannevar 能到达哪些城市？”以及“如果我从 Montgomery 出发，通过同一家航空公司能到达哪些城市？”有些城市只需一程即可到达；有些则不行。有些可能需要两程或更多程。你可以找出通过 Vannevar 从其航线图上的任何给定城市能到达的所有城市——但如果你一次只做一个查询，你就……

### 艰难的查询方式

要想知道你想了解的内容——前提是你有时间和耐心——你可以进行一系列查询，首先以 Portland 作为起始城市：

```sql
SELECT Destination FROM FLIGHT WHERE Source = 'Portland';
```

第一个查询返回 Orange County、Charlotte 和 Daytona Beach。你的第二个查询使用这些结果中的第一个作为起点：

```sql
SELECT Destination FROM FLIGHT WHERE Source = 'Orange County';
```

第二个查询返回 Montgomery。你的第三个查询回到第一个查询的结果，并使用第二个结果作为起点：

```sql
SELECT Destination FROM FLIGHT WHERE Source = 'Charlotte';
```

第三个查询返回 Memphis。你的第四个查询回到第一个查询的结果，并使用剩余结果作为起点：

```sql
SELECT Destination FROM FLIGHT WHERE Source = 'Daytona Beach';
```

抱歉，第四个查询返回空结果，因为 Vannevar 从 Daytona Beach 没有出发航班。但第二个查询返回了另一个城市（Montgomery）作为可能的起点，因此你的第五个查询使用该结果：

```sql
SELECT Destination FROM FLIGHT WHERE Source = 'Montgomery';
```

