

```
CountryData["UnitedStates", "LifeExpectancy"]
```

78.941 yr

自由形式输入对于查找数据或执行初步计算非常有用，因为您可以立即开始使用它，而无需了解底层 Wolfram Language 的语法或结构。通常，用户会先通过自由形式输入开始使用 Mathematica，但一旦熟练程度达到一定水平，就会过渡到直接使用 Wolfram Language。

与逐个查询每个国家相比，获取按国家划分的完整预期寿命列表会高效得多。该列表可以通过定义一个新变量 `data` 来构建，该变量由国家名称和相应预期寿命的配对组成。名为 `DeleteCases` 的命令用于删除一个或多个值缺失的数据，而 `Short` 命令用于仅在屏幕上打印结果的一个子集。

```
data = DeleteCases[
Table[{i, CountryData[i, "LifeExpectancy"]}, {i, CountryData[All]}], {__Missing}];
```

```
Short[data]
```

```
{{ {Afghanistan}, 60.947 yr } , { Albania , 77.392 yr } , { Algeria , 71. yr } ,
{ American Samoa , 73.72 yr } , { Andorra , 82.51 yr } , { Angola , 51.899 yr } ,
{ Anguilla , 80.65 yr } , { Antigua and Barbuda , 75.954 yr } ,
{ Argentina , 76.305 yr } , { Armenia , 74.561 yr } , { Aruba , 75.455 yr } ,
{ Australia , 82.496 yr } , <<207>> , { Uruguay , 77.23 yr } ,
{ Uzbekistan , 68.241 yr } , { Vanuatu , 71.626 yr } , { Venezuela , 74.633 yr } ,
{ Vietnam , 75.945 yr } , { Wallis and Futuna Islands , 78.2 yr } ,
{ West Bank , 74.54 yr } , { Western Sahara , 67.764 yr } ,
{ Yemen , 63.112 yr } , { Zambia , 58.105 yr } , { Zimbabwe , 59.871 yr } }}
```

由于使用了 **Short** 命令，Mathematica 打印 << 207 >> 以指示当前结果列表中未显示 207 条数据。即使您没有显式使用 **Short**，如果结果过长，Mathematica 也可能会自动决定仅打印结果的一个子集。在这种情况下，您将获得一个对话框菜单，允许您查看更多结果或完整的结果列表。

本书中的输出格式为 **StandardForm**，这是 Mathematica 生成输出的默认样式。如果 Mathematica 中的输出与此书中的输出不匹配，很可能是 Mathematica 被配置为使用 **TraditionalForm** 而不是 **StandardForm** 来显示结果。打开 **Preferences** 菜单，选择 **Evaluation**，并确保 **StandardForm** 被设置为新输出单元格的格式类型。

将所有数据放在一个地方很有用，但筛选数据对于探索此主题可能更有用。例如，可以使用 **SortBy** 函数按预期寿命从小到大对列表进行排序。

```
Short[SortBy[data, Last]]
{{{Sierra Leone , 45.561 yr}, {Botswana , 47.572 yr}},
{{Swaziland , 49. yr}, {Lesotho , 49.446 yr}},
{{Democratic Republic of the Congo , 49.963 yr}},
{{Central African Republic , 50.179 yr}, {{Mozambique , 50.25 yr}},
{{Chad , 51.182 yr}, {{Angola , 51.899 yr}, {{Nigeria , 52.506 yr}},
{{Equatorial Guinea , 53.062 yr}, {{Burundi , 54.104 yr}},
<<207>>, {{Hong Kong , 81.86 yr}, {{San Marino , 81.97 yr}},
{{Iceland , 82.086 yr}, {{Spain , 82.1 yr}, {{Singapore , 82.322 yr}},
{{Italy , 82.385 yr}, {{Australia , 82.496 yr}, {{Andorra , 82.51 yr}},
{{Switzerland , 82.604 yr}, {{Japan , 83.58 yr}, {{Macau , 84.36 yr}}}}
```

直方图也是查找预期寿命列表中模式的有效方法。[[ ]] 符号可以通过转义序列 Esc [[ Esc 输入左括号，Esc ]] Esc 输入右括号。

```
Histogram[data[[All, 2]]]
```

![](img/60910083cb2403a38f4aea323205abb9_17_0.png)

查看更大趋势也很简单。例如，只需几个命令，就可以通过重复之前所做的操作来查看一组国家的平均预期寿命，但这次是查看国家组而不是一次性查看所有国家。然后，可以计算每组的平均预期寿命。

```
dataAfrica = DeleteCases[
Table[{i, CountryData[i, "LifeExpectancy"]}, {i, CountryData["Africa"]}], {__Missing}];
Mean[dataAfrica[[All, 2]]]

60.6803 yr
```

```
dataAsia = DeleteCases[
Table[{i, CountryData[i, "LifeExpectancy"]}, {i, CountryData["Asia"]}], {__Missing}];
Mean[dataAsia[[All, 2]]]

72.7732 yr
```

```
dataEurope = DeleteCases[
Table[{i, CountryData[i, "LifeExpectancy"]}, {i, CountryData["Europe"]}], {__Missing}];
Mean[dataEurope[[All, 2]]]

78.2237 yr
```

```
BarChart[{Mean[dataAfrica[[All, 2]]], Mean[dataAsia[[All, 2]]], Mean[dataEurope[[All, 2]]]},
ChartLabels -> {"Africa", "Asia", "Europe"}]
```

![](img/60910083cb2403a38f4aea323205abb9_18_0.png)

选择查看特定大洲按国家划分的明细同样简单。采用与之前相同的方法。

```
dataSouthAmerica = DeleteCases[
Table[{i, CountryData[i, "LifeExpectancy"]}, {i, CountryData["SouthAmerica"]}], {__Missing}];
Take[dataSouthAmerica, 3]
```

```
{{{ Argentina , 76.305 yr } , { Bolivia , 67.26 yr } , { Brazil , 73.937 yr }}}
```

```
BarChart[dataSouthAmerica[[All, 2]], ChartLabels -> dataSouthAmerica[[All, 1]],
BarOrigin -> Left]
```

![](img/60910083cb2403a38f4aea323205abb9_18_1.png)

在 Mathematica 中的探索通常会引出其他更有趣的问题。与其简单地将预期寿命可视化为大小的简单度量，不如使用其他数据来探索预期寿命与与国家相关的其他属性之间是否存在关系。例如，预期寿命与 GDP 之间可能存在关系，其可视化难度与单独可视化预期寿命数据一样容易。

```
data = Table[Tooltip[{CountryData[i, "LifeExpectancy"], CountryData[i, "GDP"]},
CountryData[i, "Name"]], {i, CountryData[]}];
ListLogLogPlot[data, AxesLabel -> {"Life Expectancy", "GDP"}]
```

![](img/60910083cb2403a38f4aea323205abb9_19_0.png)

您可能已经注意到，我们在本节开头已经定义了变量 data。当前面的命令被求值时，data 的旧定义会被丢弃，并分配新定义。对于这些示例，这种重新定义是可以的，但有时更好的做法是在需要时定义唯一的变量名，而不是回收现有变量。定义、重新定义和清除变量在第 6 章：Wolfram Language 基础中有更详细的介绍。

数据是聚集的，但没有明显的模式脱颖而出。使用同一系列命令，可以轻松探索不同的假设。与其查看 GDP 与预期寿命之间的关系，不如说婴儿死亡率分数与预期寿命可能有更直接的关系。

```
data =
Table[
Tooltip[{CountryData[i, "LifeExpectancy"], CountryData[i, "InfantMortalityFraction"]},
CountryData[i, "Name"]], {i, CountryData[]}];
ListLogLogPlot[data, AxesLabel -> {"Life Expectancy", "Infant Mortality Fraction"}]
```

![](img/60910083cb2403a38f4aea323205abb9_19_1.png)

这看起来更有趣了！将不同属性替换到上面的命令序列中很简单，但幸运的是，在 Mathematica 中以交互方式做到这一点有一个非常简单的方法，只需将一个命令加入其中。**Manipulate** 可以通过引入一些参数，从任何表达式创建交互模型；进而，Mathematica 将创建一个交互模型，显示操作这些参数的结果，为用户提供即时的实时反馈。

```
Manipulate[
 plotFn[Table[Tooltip[{CountryData[i, "LifeExpectancy"], CountryData[i, prop]},
 CountryData[i, "Name"]], {i, CountryData[All]}],
 AxesLabel -> {"Life Expectancy", prop}],
 {prop, {"InfantMortalityFraction", "GDP", "LiteracyFraction"}},
 {{plotFn, ListLogLogPlot}, {ListPlot, ListLogPlot, ListLogLogPlot}},
 SaveDefinitions -> True]
```

![](img/60910083cb2403a38f4aea323205abb9_20_0.png)

只需几个命令即可创建一个用户界面，用于读取世界各国的数据，将预期寿命与用户选择的属性进行绘图，并允许用户在三种不同类型的图表之间切换以发现趋势——对于单个表达式来说，这已经不错了！

此示例展示了 Mathematica 精髓所在的强大功能和灵活性。从简单的事物开始，快速迭代（并交互式地）叠加更多命令，轻松探索开放式主题，这很容易。Mathematica 在此方面独树一帜，得益于其自动化和集成原则，这意味着事情可以正常工作，为用户提供更多时间进行更深入的分析或提出更深入的问题。

