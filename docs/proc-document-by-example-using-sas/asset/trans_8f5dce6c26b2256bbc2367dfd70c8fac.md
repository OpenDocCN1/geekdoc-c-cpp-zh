
```sas
title "Same model as #3 with more diagnostic plots";
proc reg data=cars;
model mpg = mpg_highway weight horsepower cylinders / all;
run;
quit;
ods document close;
proc document name=mylib.morecars;
list;
run;
quit;
ods html close;
```

### 输出 4.4：TEMP 文档的列表输出

## 汽车数据集的四次回归分析

| 列出的内容：\Work.Temp\ | | |
|---|---|---|
| 排序方式：插入 | | |
| 层级数：1 | | |
| Obs | 路径 | 类型 |
|---|---|---|
| 1 | Reg#1 | 目录 |
| 2 | Reg#2 | 目录 |
| 3 | Reg#3 | 目录 |
| 4 | Reg#4 | 目录 |

如果您运行任何带有路径参数的 DOCUMENT 过程语句，且未指定序列号，DOCUMENT 过程将默认使用当前序列号，在本示例中为 #4。程序 4.6 演示了省略序列号的情况。

### 程序 4.6：不带序列号的重播

```sas
ods html file="program4.6.html";
proc document name=mylib.quickstart;
list reg;
run;
replay reg;
run;
quit;
ods html close;
```

程序 4.6 生成的输出来自 reg#4 文件夹，该文件夹具有当前且也是最高的序列号。

### 输出 4.5：省略序列号的效果

### 与#3相同的模型，包含更多诊断图

### REG 过程
模型：MODEL1

| 变量 | 标签 | 截距 | MPG_Highway | 重量 | 马力 | 气缸数 | MSRP |
|---|---|---|---|---|---|---|---|
| 截距 | 截距 | 423 | 11272 | 1517810 | 91688 | 2463 | 13914978 |
| MPG_Highway | MPG（高速公路） | 11272 | 311720 | 39077514 | 2340526 | 63256 | 350978472 |
| 重量 | 重量（磅） | 1517810 | 39077514 | 5687390466 | 343255518 | 9203602 | 52703717623 |

从实际角度来看，这意味着如果您刚刚运行完代码，完全不带序列号的路径将为您提供最新的输出。

如果您想列出或重播来自序列号低于当前序列号的文件夹的输出，则必须包含序列号。程序 4.7 通过列出和重播 reg#1 文件夹的内容来演示这一原理。

### 程序 4.7：使用序列号重播文档的旧版本

```sas
proc document name=mylib.firstdoc;
list reg#1;
run;
quit;
ods html close;
```

## LEVELS= 选项

迄今所示的 LIST 语句仅生成所请求目录顶层的对象。您在上一章中已见过 LEVELS=ALL。更一般地说，如果您想查看特定数量的子文件夹层级，请使用 LEVELS= 选项。默认值为 LEVELS=1，它仅显示顶层目录，如您在输出 4.4 中所见。

层级深度是根据提供给 LIST 语句的路径的层级来计算的。程序 4.8 显示第一层级的所有子文件夹，然后显示 Univariate#1 下的所有层级。

程序 4.8 的另一个目的是创建包含图形输出的 PROC UNIVARIATE 输出。此示例将在程序 4.18 中再次使用。

### 程序 4.8：从文件夹名称开始的 Levels=1

```sas
ods html file='program4.8.sas';
/* data cars was defined in program 1.1 */
ods document name=temp2 ;
proc univariate data=cars normalest;
by origin type;
var MSRP weight horsepower;
cdfplot msrp;
run;
ods document close;
ods listing;
/* here's the real action */
proc document name=temp2;
list univariate /levels=1;
run;
list;
ods html close;
```

程序 4.8 的输出（参见输出 4.6）观赏性不强，但正因为它不够信息丰富或不够有帮助，因此值得讨论。如果文档要对您检索输出有所帮助，您就必须知道哪个输出是哪个。带编号的 BY 组列表不够友好。有几个选项可提供所需的额外细节，将在以下各节中介绍。

## 快速检查问题

输出 4.6 中显示的最高序列号是多少？快速测验的答案在本章末尾的摘要之后。

### 输出 4.6：LEVELS=1 输出不够信息丰富的情况

```text
Univariate Output

Listing of: \Mylib.Quickstart#Univariate#1
Order by: Insertion
Number of levels: 1

Obs Path Type
1 ByGroup1#1 Dir
2 ByGroup2#1 Dir
3 ByGroup3#1 Dir
4 ByGroup4#1 Dir
5 ByGroup5#1 Dir
6 ByGroup6#1 Dir
```

与 LEVELS=1 选项提供的快速概览相反，另一种极端是显示文档中的每个路径。在这种情况下，您需要的选项是 LEVELS=ALL。正如您可能还记得上一章的示例，LEVELS=ALL 输出可能非常冗长。

### 输出 4.7：列出特定路径下的整个目录树

```text
Listing of: \Work.Temp#Univariate#1
Order by: Insertion
Number of levels: All

Obs Path Type
1 \Univariate#1\ByGroup1#1 Dir
2 \Univariate#1\ByGroup1#1\MSRP#1 Dir
3 \Univariate#1\ByGroup1#1\MSRP#1\Moments#1 Table
4 \Univariate#1\ByGroup1#1\MSRP#1\BasicMeasures#1 Table
5 \Univariate#1\ByGroup1#1\MSRP#1\TestsForLocation#1 Table
6 \Univariate#1\ByGroup1#1\MSRP#1\TestsForNormality#1 Table
7 \Univariate#1\ByGroup1#1\MSRP#1\Quantiles#1 Table
8 \Univariate#1\ByGroup1#1\MSRP#1\ExtremeObs#1 Table
9 \Univariate#1\ByGroup1#1\MSRP#1\CDFPlot#1 Dir
10 \Univariate#1\ByGroup1#1\MSRP#1\CDFPlot#1\CDFPlot#1 Graph
```

输出 4.7 显示了 Univariate#1 文件夹的列表。此列表是通过提交程序 4.9 生成的。省略路径名意味着您要列出当前目录的所有子文件夹。如果您未更改当前目录（且尚未提供更改方法），则当前目录为根目录，因此省略路径名将导致列出整个文档。

### 程序 4.9：整个文档的所有层级

```sas
proc document name=temp(read);
list univariate#1 / levels=all;
run;
quit;
```

最完整的列表，显示文档的所有路径以及每个对象和文件夹的属性和标签，将 LEVELS=ALL 与 DETAILS 选项结合使用。这将在下一节中介绍。

程序 4.9 的输出并不比输出 4.8 更具指导性，因此此处省略。

您可以在 list 命令中包含多个路径名，从而仅列出您认为最感兴趣的项目。有时，您可能想显示隐藏在底部的输出。程序 4.10 使用 mylib.firstdoc 文档展示了一个示例。

### 程序 4.10：列出多个文件夹

```sas
ods html file="program4.10.html";
proc document name=mylib.firstdoc;
title "When you list pathnames separated by a comma, separate tables";
title2 "Are generated";
list freq#1 / levels=3;
run;
quit;
ods html close;
```

请注意，输出 4.8（即程序 4.10 的输出）中有四层深的文件夹。如果您使用了 LEVELS=3，这怎么可能呢？请注意，您是从 \FREQ#1 开始的，其下有三层级，这就是为什么列表中会出现具有四个组件的文件夹。LEVELS=3 是一个不错的选择，在细节和大小之间取得了平衡。随着您熟悉最常使用的 SAS 过程，您将了解哪个 LEVELS= 选项最适合列出您的输出。

### 输出 4.8：列出多个文件夹

*当您用逗号分隔路径名列出时，将生成单独的表*

| 列出的内容：Mylib.Firstdoc\Freq#1 | | |
|---|---|---|
| 排序方式：插入 | | |
| 层级数：3 | | |
| Obs | 路径 | 类型 |
|---|---|---|
| 1 | \Freq#1\Table1#1 | 目录 |
| 2 | \Freq#1\Table1#1\OneWayFreqs#1 | 表 |

| 列出的内容：\Mylib.FirstDoc\Reg#1 | | |
|---|---|---|
| 排序方式：插入 | | |
| 层级数：3 | | |
| Obs | 路径 | 类型 |
|---|---|---|
| 1 | \Reg#1\ByGroup1#1 | 目录 |
| 2 | \Reg#1\ByGroup1#1\MODEL1#1 | 目录 |
| 3 | \Reg#1\ByGroup1#1\MODEL1#1\Fit#1 | 目录 |
| 4 | \Reg#1\ByGroup1#1\MODEL1#1\ObswiseStats#1 | 目录 |
| 5 | \Reg#1\ByGroup2#1 | 目录 |
| 6 | \Reg#1\ByGroup2#1\MODEL1#1 | 目录 |
| 7 | \Reg#1\ByGroup2#1\MODEL1#1\Fit#1 | 目录 |
| 8 | \Reg#1\ByGroup2#1\MODEL1#1\ObswiseStats#1 | 目录 |
