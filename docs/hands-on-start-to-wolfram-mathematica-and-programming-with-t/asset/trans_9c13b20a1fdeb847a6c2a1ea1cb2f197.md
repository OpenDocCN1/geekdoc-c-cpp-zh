

```
Append[cleanedNewScores, {"Jill New", 90}]
```

```
{{Joe, Smith, 94}, {Jane, Smith, 88}, {Bob, Example, 82},
{New, Entry, 81}, {Michelle, Abacus, 98}, {Michael, Morrison, 95},
{Kelvin, Mischo, 96}, {Cliff, Hastings, 99}, {Jill New, 90}}
```

此新值未添加到 cleanedNewScores 的定义中，因此在对 cleanedNewScores 求值时，它不包含子列表 {Jill New, 90}。

## cleanedNewScores

```
{{Joe, Smith, 94}, {Jane, Smith, 88},
{Bob, Example, 82}, {New, Entry, 81}, {Michelle, Abacus, 98},
{Michael, Morrison, 95}, {Kelvin, Mischo, 96}, {Cliff, Hastings, 99}}
```

**AppendTo** 和 **PrependTo** 与 **Append** 和 **Prepend** 的不同之处在于，它们 *会* 覆盖原始列表。否则，**AppendTo** 和 **Append** 的语法相同，**PrependTo** 和 **Prepend** 的语法也相同。

```
AppendTo[cleanedNewScores, {"Jill", "New", 90}]
```

```
{{Joe, Smith, 94}, {Jane, Smith, 88}, {Bob, Example, 82},
{New, Entry, 81}, {Michelle, Abacus, 98}, {Michael, Morrison, 95},
{Kelvin, Mischo, 96}, {Cliff, Hastings, 99}, {Jill, New, 90}}
```

现在对变量 cleanedNewScores 求值，可验证此新元素已存储在列表中。

## cleanedNewScores

```
{{Joe, Smith, 94}, {Jane, Smith, 88}, {Bob, Example, 82},
{New, Entry, 81}, {Michelle, Abacus, 98}, {Michael, Morrison, 95},
{Kelvin, Mischo, 96}, {Cliff, Hastings, 99}, {Jill, New, 90}}
```

除了操作列表，Mathematica 还可以以多种方式操作字符串。可以提取字符串的部分内容、替换字符串的部分内容、在字符串中查找模式，或执行其他操作（例如合并两个字符串）。最后一种操作通过 **StringJoin** 实现，它会将作为参数传递给它的值合并为一个字符串。

```
StringJoin["Joe", "Smith"]
```

JoeSmith

在本章使用的示例数据集中，每个人的名和姓都作为独立元素存储。**StringJoin** 可用于将这两个元素合并为一个字符串。在两个名字之间引入了一个空白字符，以便更易于阅读。

```
StringJoin[cleanedNewScores[[1, 1]], "", cleanedNewScores[[1, 2]]]
```

Joe Smith

使用 **Table** 命令可以将此过程自动化，应用于 **cleanedNewScores** 列表的所有元素。

```
Table[StringJoin[cleanedNewScores[[i, 1]], "", cleanedNewScores[[i, 2]]],
{i, 1, Length[cleanedNewScores], 1}]
```

{Joe Smith, Jane Smith, Bob Example, New Entry, Michelle Abacus,
Michael Morrison, Kelvin Mischo, Cliff Hastings, Jill New}

> 与为迭代器的上限使用字面值不同，**Length** 命令用于确定列表中的元素数量。这样，如果 **cleanedNewScores** 采用不同值并变长，以后仍可重复使用相同的命令。

以下是使用列表操作命令的实际应用。**Part** 命令可用于仅提取每个学生的分数并创建条形图。

```
BarChart[cleanedNewScores[[All, 3]]]
```

![](img/60910083cb2403a38f4aea323205abb9_332_0.png)

如果此图表包含图例，则会更有用。**ChartLegend** 可用于添加图例，一旦使用 **Part** 从数据集中提取名，就可以将其作为选项设置传递。数据集被放置在一个父列表中；这迫使 **BarChart** 将每个元素视为独立的子列表，结果是每个条形都有不同的颜色。

```
BarChart[{cleanedNewScores[[All, 3]]}, ChartLegends -> cleanedNewScores[[All, 1]]]
```

![](img/60910083cb2403a38f4aea323205abb9_332_1.png)

## 排序与模式匹配

**Sort** 命令可用于数值数据或字符串，以对列表进行排序。在嵌套列表上使用时，第一个非列表元素用于确定排序顺序。由于 **cleanedNewScores** 中第一个位置的元素是字符串，因此结果按第一个位置字符串的字母顺序排列。

```
Sort[cleanedNewScores]
```

```
{{Bob, Example, 82}, {Cliff, Hastings, 99}, {Jane, Smith, 88},
{Jill, New, 90}, {Joe, Smith, 94}, {Kelvin, Mischo, 96},
{Michael, Morrison, 95}, {Michelle, Abacus, 98}, {New, Entry, 81}}
```

当然，如果传递一个子列表，则会根据该子列表中的数据类型进行排序。例如，可以使用 **Part** 提取所有数值，并使用 **Sort** 对结果进行排序。

```
Sort[cleanedNewScores[[All, 3]]]
```

```
{81, 82, 88, 90, 94, 95, 96, 98, 99}
```

对于嵌套列表，可以使用 **SortBy** 命令指定对列表排序时要使用的特定函数或模式。可以通过将 **Last** 作为第二个参数来指定一种模式；这将按列表最后一个位置的值对列表进行排序并返回。由于 **cleanedNewScores** 的最后一个元素是数值，因此结果按该顺序返回。

```
SortBy[cleanedNewScores, Last]
```

```
{{New, Entry, 81}, {Bob, Example, 82}, {Jane, Smith, 88},
{Jill, New, 90}, {Joe, Smith, 94}, {Michael, Morrison, 95},
{Kelvin, Mischo, 96}, {Michelle, Abacus, 98}, {Cliff, Hastings, 99}}
```

传递给 **SortBy** 的第二个参数可以是用户定义的函数。在以下示例中，名为 **sortFun** 的函数接受一个参数并返回第一个位置字符串的长度。此函数可以在用于 **SortBy** 函数之前先对单个案例进行测试。以下示例证明，列表中的第一个名字 Joe 包含三个字符。

```
sortFun[x_] := StringLength[x[[1]]]
cleanedNewScores
sortFun[cleanedNewScores[[1]]]
```

```
{{Joe, Smith, 94}, {Jane, Smith, 88}, {Bob, Example, 82},
{New, Entry, 81}, {Michelle, Abacus, 98}, {Michael, Morrison, 95},
{Kelvin, Mischo, 96}, {Cliff, Hastings, 99}, {Jill, New, 90}}
```

请记住，多个语句可以放在单个输入单元中，要么用分号分隔，要么各自占一行。在对这样的输入单元求值时，除非使用分号来抑制输出，否则会为每个命令创建一个输出单元。

将 sortFun 与 SortBy 一起使用时，每个元素都会使用此函数进行求值，而数值结果（对应于每个子列表第一个元素中的字符数量）用于对列表进行排序。以下示例展示了如何将此函数与 SortBy 一起使用，以按从最短名到最长名的顺序对列表进行排序。

```
sortFun[x_] := StringLength[x[[1]]]
cleanedNewScores;
SortBy[cleanedNewScores, sortFun]
```

```
{{Bob, Example, 82}, {Joe, Smith, 94}, {New, Entry, 81},
{Jane, Smith, 88}, {Jill, New, 90}, {Cliff, Hastings, 99},
{Kelvin, Mischo, 96}, {Michael, Morrison, 95}, {Michelle, Abacus, 98}}
```

由于存在多个长度相同的名（例如 Bob 和 Joe），SortBy 会执行额外任务，即根据每个字符串的首字母进行排序，并按字母顺序返回结果。

**Reverse** 函数按逆序返回列表。当与 **Sort** 配合使用时，这很有用，因为它允许列表按降序而非升序排序。以下示例使用 **SortBy** 和 **Last** 按考试分数升序排序，然后使用 **Reverse** 将这些结果按降序排序。

```
Reverse[SortBy[cleanedNewScores, Last]]
```

```
{{Cliff, Hastings, 99}, {Michelle, Abacus, 98},
{Kelvin, Mischo, 96}, {Michael, Morrison, 95}, {Joe, Smith, 94},
{Jill, New, 90}, {Jane, Smith, 88}, {Bob, Example, 82}, {New, Entry, 81}}
```

列表还可以通过模式匹配进行操作。像 **Cases** 这样的命令提供了一种简便方法，用于指定即时过滤器以提取匹配特定模式的数据。Wolfram 语言中的模式匹配语法使用下划线字符 _ 来表示任何表达式，但这更常用于查找匹配特定头的模式。头是表达式最基本的表示形式，可以使用 **Head** 命令找到。

```
Head[1]
```

Integer

```
Head[1.5]
```

Real

```
Head[{1, 2, 3}]
```

List

有了这个想法，**Cases** 可用于选出匹配特定类型模式的元素。例如，以下命令查找列表中的所有整数值。

```
Cases[{1, 2.5, 3.1, 4, 5.2, 6, 7.7, 8, 9, 10.3}, _Integer]
```

```
{1, 4, 6, 8, 9}
```

如果给出不同的头，例如 **Real**，则会找到所有实数值。

