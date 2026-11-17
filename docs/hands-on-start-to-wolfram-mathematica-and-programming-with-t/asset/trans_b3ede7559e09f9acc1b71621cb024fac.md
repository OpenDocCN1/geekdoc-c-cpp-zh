

filter[x_] := 10^11 <= QuantityMagnitude[CountryData[x, "GDP"]] <= 10^12
listOfCountries = Select[CountryData[All], filter];
results = Table[
Tooltip[{CountryData[i, "Population"], CountryData[i, "CellularPhones"]}, i],
{i, listOfCountries}];
ListPlot[results, PlotRange -> All, ImageSize -> 300]

![](img/60910083cb2403a38f4aea323205abb9_375_0.png)

## 使用策划数据创建表格

Mathematica的TraditionalForm会自动将多维列表以二维布局显示，这通常是所需的输出。

```
TraditionalForm[{{{1, 2, 3}, {4, 5, 6}}, {{7, 8, 9}, {10, 11, 12}}, {{13, 14, 15}, {16, 17, 18}}}]
```

| {1, 2, 3} | {4, 5, 6} |
|---|---|
| {7, 8, 9} | {10, 11, 12} |
| {13, 14, 15} | {16, 17, 18} |

**TableForm**可用于可视化数据集的行和列，但**TraditionalForm**是可视化具有更多嵌套结构的列表的更好方式。

在需要更精心格式化的情况下，可以使用**Row**、**Column**和**Grid**等函数根据特定的布局指令创建输出。这些命令接受任意表达式，例如数据、字符串、列表和图形。

**Row**命令接受一组参数并将它们显示为单行。

```
Row[{"item 1", "item 2", "item 3"}]
```

item 1item 2item 3

除非另有说明，否则项目将直接相邻显示，中间没有空格。可以通过引入显式间距来调整此行为，**Spacer**命令提供了一种简单的方法来实现这一点。

```
Row[{"item 1", Spacer[20], "item 2", Spacer[5], "item 3"}]
```

item 1   item 2 item 3

如果希望元素之间有相同的间距，可以将**Spacer**命令作为第二个参数传递给**Row**，而不需要将其放在每对元素之间。

```
Row[{"item 1", "item 2", "item 3"}, Spacer[10]]
```

item 1   item 2   item 3

**Column**命令的工作方式类似，它接受一个列表并将该列表显示为一列，列表中的每个元素占据一行。

```
Column[{"item 1", "item 2", "item 3"}]
```

item 1
item 2
item 3

由于每个元素都放在单独的行中，通常不需要像**Row**那样为了可读性调整间距量。尽管如此，**Column**也接受一个可选参数来调整元素之间的间距。

```
Column[{"item 1", "item 2", "item 3"}, Spacings -> 3]
```

item 1
item 2
item 3

当需要多维布局时，可以使用**Grid**。**Grid**将嵌套列表作为其参数，其中每个子列表对应一行，子列表中的每个元素对应一列。在构建复杂的网格布局时，将这些参数按其将要显示的方式排列是一种良好做法，以便帮助跟踪内容放置位置。

```
Grid[{
 {"item 1", "item 2"},
 {"item 3", "item 4"}
 }]
```

item 1 item 2
item 3 item 4

文档中可以探索**Grid**的许多选项。一个非常常见的选项是**Frame**，它在网格中的每个元素周围绘制一个框架。

```
Grid[{
 {"item 1", "item 2"},
 {"item 3", "item 4"}
 }, Frame -> All]
```

| 项目 1 | 项目 2 |
| 项目 3 | 项目 4 |

选项**Frame -> All**适用于**Grid**、**Row**和**Column**。

虽然**Grid**是一种可用于安排各种内容的通用函数，但**TextGrid**专门用于安排字符串，带有有助于文本布局的默认换行和格式选项。

```
TextGrid[{
{"item 1", "item 2"},
{"item 3", "item 4"}
}, Frame -> All]
```

| 项目 1 | 项目 2 |
|---|---|
| 项目 3 | 项目 4 |

在构建值表时，**Grid**特别适用于创建这些值的格式良好的呈现。构建表格后，可以将表头预置为第一行显示，并可以使用**TraditionalForm**作为最终包装器来生成更美观的显示。

```
f[x_] := x^2
values = Table[{i, f[i]}, {i, 1, 10, 1}];
PrependTo[values, {"x", "x^2"}];
TraditionalForm[Grid[values, Frame -> All]]
```

| x | x^2 |
|---|---|
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |
| 6 | 36 |
| 7 | 49 |
| 8 | 64 |
| 9 | 81 |
| 10 | 100 |

在创建可视化或应用程序时，将数值、图形和字符串混合在一起通常很有用，以便用作标签或提供有关所呈现数据的其他信息。在以下示例中，**Row**命令用于创建带有用户定义标签和从**ChemicalData**查询的相应数值的输出。

```
Row[{"Molecular weight:", Spacer[10],
ChemicalData["Caffeine", "MolecularMass"]}]
```

Molecular weight:  194.191 u

函数Row和Column可以一起使用，以创建四列，这些列是化学结构、单个化学名称或文本和数据混合行的混合体。

```
TraditionalForm[Column[{
ChemicalData["Caffeine", "Name"],
Row[{"Molecular weight:", Spacer[10],
ChemicalData["Caffeine", "MolecularWeight"], Spacer[5],
ChemicalData["Caffeine", "MolecularWeight", "Units"]}],
Row[{"Boiling Point:", Spacer[10],
ChemicalData["Caffeine", "BoilingPoint"], Spacer[5],
ChemicalData["Caffeine", "BoilingPoint", "Units"]
}],
ChemicalData["Caffeine", "MoleculePlot"]
}, Frame -> All]]
```

| 咖啡因 |
|---|
| 分子量：194.191 u AtomicMassUnits |
| 沸点：— DegreesCelsius |

![](img/60910083cb2403a38f4aea323205abb9_379_0.png)

如上所述使用TraditionalForm会用短划线显示缺失数据，上述咖啡因沸点的情况即为例。

与迄今所示的其他示例一样，可以使用Manipulate使此模型更有趣。

```
Manipulate[
TraditionalForm[
Column[{
ChemicalData[chemical, "Name"],
Row[{"Molecular weight: ", Spacer[10],
ChemicalData[chemical, "MolecularWeight"], Spacer[5],
ChemicalData[chemical, "MolecularWeight", "Units"]}],
Row[{"Boiling Point: ", Spacer[10],
ChemicalData[chemical, "BoilingPoint"], Spacer[5],
ChemicalData[chemical, "BoilingPoint", "Units"]
}],
ChemicalData[chemical, "MoleculePlot"]
}, Frame -> All]],
{chemical, {"Caffeine", "Water", "Acetone", "Sucrose"}}
]
```

![](img/60910083cb2403a38f4aea323205abb9_380_0.png)

Clear用于删除本章中的所有变量和函数定义。

```
Clear[results, data, closingPrices, listOfAllCountries, popVsPhones, filter, f, values]
```

## 结论

本章概述了访问Wolfram Knowledgebase的一般过程，该知识库包含万亿条策划数据。可以使用自由格式输入以及特定的Wolfram Language命令来访问数据。数据以适合即时计算的形式提供，可用于创建可视化和构建程序。下一章将通过介绍**WolframAlpha**命令的使用来扩展这一想法，以访问更多策划数据和专用功能。

## 练习

- 1. 使用自由格式输入来查找加盐酸和硝酸所得的分子量。
- 2. 使用自由格式输入来查找美国最高海拔减去加拿大最高海拔。
- 3. 使用自由格式输入来查找1989年2月25日上午9点芝加哥（风城）的温度。
- 4. 使用自由格式输入来查找吃鸡肉三明治并喝汽水的营养价值。
- 5. 使用Wolfram Language查找化学品苯的沸点。
- 6. 使用Wolfram Language编写一个两条语句的程序，首先创建一个变量`bp`来存储苯、乙醇、氯仿、二乙胺和戊烷的沸点。抑制第一条语句的输出。使用第二条语句将沸点从低到高排序。
- 7. 使用Wolfram Language创建一个日期列表图，显示微软（股票代码：MSFT）从2000年1月1日开始的收盘股价，并添加必要的选项将点连接成一条线并向下添加填充。
- 8. 在练习7的语句基础上，创建一个交互模型，允许从西南航空（LUV）、达美航空公司（DAL）、联合航空公司（UAL）和美国航空公司（AAL）中选择股票。添加一个选项将绘图范围设置为0到80，以便快速比较所有四只股票的表现。

