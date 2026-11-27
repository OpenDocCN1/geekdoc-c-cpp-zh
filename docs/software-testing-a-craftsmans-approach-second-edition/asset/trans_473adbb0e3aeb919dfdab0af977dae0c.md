

## 定义

相对于变量 v 的定义清晰路径（记为 dc-path）是 PATHS(P) 中的定义-使用路径，其初始节点和最终节点分别为 DEF (v, m) 和 USE (v, n)，且路径中没有其他节点是 v 的定义节点。

测试人员应注意这些定义如何捕捉使用存储数据值进行计算的本质。Du-路径和 dc-路径描述了数据在源语句之间的流动，从定义值的点到使用值的点。不是定义清晰的 Du-路径是潜在的问题点。

### 10.1.1 示例

我们将使用佣金问题及其程序图来阐释这些定义。接下来给出带编号的伪代码，然后是根据第 4 章讨论的过程构建的程序图。该程序计算锁、股票和桶的总销售数量的佣金。while 循环是一个经典的哨兵控制循环，其中 locks 的值为 –1 表示销售数据的结束。在 while 循环中读取数据值时累计总数。打印这些初步信息后，使用程序开头定义的常量物品价格计算销售值。然后，销售值用于在程序的条件部分计算佣金。

```
1 Program Commission (INPUT,OUTPUT)

2 Dim locks, stocks, barrels As Integer
3 Dim lockPrice, stockPrice, barrelPrice As Real
4 Dim totalLocks, totalStocks, totalBarrels As Integer
5 Dim lockSales, stockSales, barrelSales As Real
6 Dim sales, commission As Real

7 lockPrice = 45.0
8 stockPrice = 30.0
9 barrelPrice = 25.0
10 totalLocks = 0
11 totalStocks = 0
12 totalBarrels = 0

13 Input(locks)
14 While NOT(locks = -1) ' loop condition uses -1 to indicate end of data
15 Input(stocks, barrels)
16 totalLocks = totalLocks + locks
17 totalStocks = totalStocks + stocks
18 totalBarrels = totalBarrels + barrels
19 Input(locks)
20 EndWhile

21 Output("Locks sold: ", totalLocks)
22 Output("Stocks sold: ", totalStocks)
23 Output("Barrels sold: ", totalBarrels)

24 lockSales = lockPrice*totalLocks
25 stockSales = stockPrice*totalStocks
26 barrelSales = barrelPrice * totalBarrels
27 sales = lockSales + stockSales + barrelSales
28 Output("Total sales: ", sales)
29
30 If (sales > 1800.0)
31 Then
32 commission = 0.10 * 1000.0
33 commission = commission + 0.15 * 800.0
34 commission = commission + 0.20*(sales-1800.0)
35 Else If (sales > 1000.0)
36 Then
37 commission = 0.10 * 1000.0
38 commission = commission + 0.15*(sales-1000.0)
39 Else commission = 0.10 * sales
40 EndIf
41
42 Output("Commission is $", commission)
42 End Commission
```

图 10.2 显示了图 10.1 中程序图的判定-判定路径（DD-Path）图。由于佣金问题中的计算量增加，此 DD-Path 图中存在更多压缩。表 10.1 详细说明了与 DD-Path 关联的语句片段。

![](img/7c7320dd48da670d4f4cad64e5051f36_183_0.png)

图 10.1 佣金程序的程序图。

![](img/7c7320dd48da670d4f4cad64e5051f36_184_0.png)

### 图 10.2 佣金程序的 DD-Path 图。

表 10.2 列出了佣金问题中变量的定义节点和使用节点。我们将此信息与图 10.1 中的程序图结合使用，以识别各种定义-使用路径和定义清晰路径。是否应将常量和变量声明语句等不可执行语句视为定义常量，这是一个判断问题。当我们跟踪它们 du-路径上发生的情况时，此类节点并不十分有趣；但如果出了问题，包含它们可能会有帮助。由你决定。我们将把各种路径称为节点编号序列。

| DD-Path | 节点 |
|---|---|
| A | 7, 8, 9, 10, 11, 12, 13 |
| B | 14 |
| C | 15, 16, 17, 18, 19 |
| D | 20, 21, 22, 23, 24, 25, 26, 27, 28 |
| E | 29 |
| F | 30, 31, 32, 33 |
| G | 34 |
| H | 35, 36, 37 |
| I | 38 |
| J | 39 |
| K | 40 |
| L | 41, 42 |

### 表 10.2 佣金问题中变量的定义/使用节点

| 变量 | 定义于节点 | 使用于节点 |
| :--- | :--- | :--- |
| lockPrice | 7 | 24 |
| stockPrice | 8 | 25 |
| barrelPrice | 9 | 26 |
| totalLocks | 10, 16 | 16, 21, 24 |
| totalStocks | 11, 17 | 17, 22, 25 |
| totalBarrels | 12, 18 | 18, 23, 26 |
| locks | 13, 19 | 14, 16 |
| stocks | 15 | 17 |
| barrels | 15 | 18 |
| lockSales | 24 | 27 |
| stockSales | 25 | 27 |
| barrelSales | 26 | 27 |
| sales | 27 | 28, 29, 33, 34, 37, 38 |
| commission | 31, 32, 33, 36, 37, 38 | 32, 33, 37, 41 |

表 10.3 列出了佣金问题中的一些 du-路径；它们按起始节点和结束节点命名（来自图 10.1）。表 10.3 的第三列指示 du-路径是否为定义清晰。一些 du-路径是平凡的——例如，lockPrice、stockPrice 和 barrelPrice 的路径。其他路径更复杂：while 循环（节点序列 <14, 15, 16, 17, 18, 19, 20>）为 totalLocks、totalStocks 和 totalBarrels 输入并累积值。表 10.3 仅显示 totalStocks 变量的详细信息。totalStocks 的初始值定义发生在节点 11，并且首次在节点 17 使用。因此，路径 (11, 17)（由节点序列 <11, 12, 13, 14, 15, 16, 17> 组成）是定义清晰的。路径 (11, 22)（由节点序列 <11, 12, 13, 14, 15, 16, 17, 18, 19, 20>*, 21, 22> 组成）不是定义清晰的，因为 totalStocks 的值在节点 11 和（可能多次在）节点 17 定义。（while 循环后的星号是克莱尼星号表示法，既用于形式逻辑也用于正则表达式，表示零次或多次重复。）

### 表 10.3 选定的定义/使用路径

| 变量 | 路径（起始，结束）节点 | 是否定义清晰？ |
| :--- | :--- | :--- |
| lockPrice | 7, 24 | 是 |
| stockPrice | 8, 25 | 是 |
| barrelPrice | 9, 26 | 是 |
| totalStocks | 11, 17 | 是 |
| totalStocks | 11, 22 | 否 |
| totalStocks | 17, 25 | 否 |
| totalStocks | 17, 17 | 是 |
| totalStocks | 17, 22 | 否 |
| totalStocks | 17, 25 | 否 |
| locks | 13, 14 | 是 |
| locks | 19, 14 | 是 |
| locks | 13, 16 | 是 |
| locks | 19, 16 | 是 |
| sales | 27, 28 | 是 |
| sales | 27, 29 | 是 |
| sales | 27, 33 | 是 |
| sales | 27, 34 | 是 |
| sales | 27, 37 | 是 |
| sales | 27, 38 | 是 |

### 表 10.4 佣金的定义/使用路径

| 变量 | 路径（起始，结束）节点 | 可行？ | 是否定义清晰？ |
|---|---|---|---|
| commission | 31, 32 | 是 | 是 |
| commission | 31, 33 | 是 | 否 |
| commission | 31, 37 | 否 | 不适用 |
| commission | 31, 41 | 是 | 否 |
| commission | 32, 32 | 是 | 是 |
| commission | 32, 33 | 是 | 是 |
| commission | 32, 37 | 否 | 不适用 |
| commission | 32, 41 | 是 | 否 |
| commission | 33, 32 | 否 | 不适用 |
| commission | 33, 33 | 是 | 是 |
| commission | 33, 37 | 否 | 不适用 |
| commission | 33, 41 | 是 | 是 |
| commission | 36, 32 | 否 | 不适用 |
| commission | 36, 33 | 否 | 不适用 |
| commission | 36, 37 | 是 | 是 |
| commission | 36, 41 | 是 | 否 |
| commission | 37, 32 | 否 | 不适用 |
| commission | 37, 33 | 否 | 不适用 |
| commission | 37, 37 | 是 | 是 |
| commission | 37, 41 | 是 | 是 |
| commission | 38, 32 | 否 | 不适用 |
| commission | 38, 33 | 否 | 不适用 |
| commission | 38, 37 | 否 | 不适用 |
| commission | 38, 41 | 是 | 是 |

### 10.1.2 股票的 du-路径

首先，让我们看看一条简单的路径：变量 stocks 的 du-路径。我们有 DEF(stocks, 15) 和 USE(stocks, 17)，因此路径 <15, 17> 是相对于 stocks 的 du-路径。stocks 没有其他定义节点，因此，此路径也是定义清晰的。

### 10.1.3 锁的 du-路径

两个定义节点和两个使用节点使 locks 变量更有趣：我们有 DEF(locks, 13)、DEF(locks, 19)、USE(locks, 14) 和 USE(locks, 16)。这些产生四条 du-路径：

```
p1 = <13, 14>
p2 = <13, 14, 15, 16>
p3 = <19, 20, 14>
p4 = <19, 20, 14, 15, 16>
```

du-路径 p1 和 p2 指的是在节点 13 读取的 locks 的初始值：locks 在 While 语句（节点 14）中具有谓词使用；如果条件为真（如路径 p2 中），则在语句 16 处具有计算使用。其他两条 du-路径始于 While 循环末尾附近，并在循环重复时发生。如果我们将路径 p1 和 p3“扩展”以包含节点 21，

```
p1' = <13, 14, 21>
p3' = <19, 20, 14, 21>
```

那么路径 p1'、p2、p3' 和 p4 构成了 While 循环的一组非常完整的测试用例——跳过循环、开始循环、重复循环和退出循环。所有这些 du-路径都是定义清晰的。

### 10.1.4 totalLocks 的 du-路径

totalLocks 的 du-路径将引导我们找到计算的典型测试用例。有两个定义节点（DEF(totalLocks, 10) 和 DEF(totalLocks, 16)）和三个使用节点（USE(totalLocks, 16)、USE(totalLocks, 21)、USE(totalLocks, 24)），我们可能期望有六条 du-路径。让我们仔细看一下。

路径 p5 = <10, 11, 12, 13, 14, 15, 16> 是一条 du-路径，其中 totalLocks 的初始值（0）具有计算使用。此路径是定义清晰的。下一条路径有问题：p6 = <10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21>

路径 p6 忽略了 while 循环可能的重复。我们可以通过指出子路径 <16, 17, 18, 19, 20, 14, 15> 可能会被遍历多次来强调这一点。暂时忽略这一点，我们仍然有一条不是定义清晰的 du-路径。如果在节点 21（Output 语句）处 totalLocks 的值出现问题，我们应该查看中间的 DEF(totalLocks, 16) 节点。

下一条路径包含 p6；我们可以通过使用路径名称代替其对应的节点序列来显示这一点：

```
p7 = <10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24>
p7 = < p6, 22, 23, 24>
```

du-路径 p7 不是定义清晰的，因为它包含节点 16。

