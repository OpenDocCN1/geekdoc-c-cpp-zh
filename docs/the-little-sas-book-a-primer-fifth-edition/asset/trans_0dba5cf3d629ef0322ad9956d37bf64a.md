

## 以下程序

以下程序与上一节中的程序相同，只是修改了标题。首先，一个 FORMAT 过程创建了一个名为 $typ$ 的用户自定义格式。

```sas
DATA boats;
INFILE "c:\\MyRawData\\Boats.dat";
INPUT Name $ 1-12 Port $ 14-20 Locomotion $ 22-26 Type $ 28-30 Price 32-37 Length 39-41;
RUN;
* 更改标题;
PROC FORMAT;
    VALUE $typ
        'cat' = 'catamaran'
        'sch' = 'schooner'
        'yac' = 'yacht';
    PROC TABULATE DATA = boats FORMAT=DOLLAR9.2;
    CLASS Locomotion Type;
    VAR Price;
    FORMAT Type $typ.;
    TABLE Locomotion=' ALL,
        MEAN=/*按船只类型计算的平均价格*/ (Type=' ALL)
        /BOX='全日游' MISSTEXT='无';
    TITLE;
    RUN;
```

该程序不需要 ROW=FLOAT 选项，因为行维度中唯一设置为空白的变量是一个类变量。如果你在行维度中放入一个分析变量或统计关键词并将其设置为空白，那么你需要添加 ROW=FLOAT 选项以移除空单元格。输出结果如下：

| | | catamaran | schooner | yacht | 全部 |
|---|---|---|---|---|---|
| 全日游 | 按船只类型计算的平均价格 | | | | |
| power | $73.50 | 无 | $79.97 | $76.09 | |
| sail | $102.48 | $136.25 | $72.95 | $110.08 | |
| 全部 | $85.09 | $136.25 | $77.63 | $93.08 | |

该输出结果与前一节中的输出结果相同，只是有了新的标题。请注意此报告多么简洁和紧凑。

> 你还可以通过 LABEL 语句（第 4.1 节）改变变量标题，并通过 KEYLABEL 语句改变关键词标题。但是，本节中使用的 TABLE 语句方法是唯一一种可以在移除变量标题的同时不留下空白单元格的方法。

## 4.17 在 PROC TABULATE 输出中为数据单元格指定多种格式

使用 PROC TABULATE 语句中的 FORMAT= 选项，你可以轻松地为数据单元格指定格式；但你只能指定一种格式，且该格式必须应用于所有数据单元格。如果你想在表中使用多种格式，可以通过在 TABLE 语句中加入 FORMAT= 选项来实现。

要将格式应用于单个变量，请像这样将其与变量名交叉：

```text
variable-name*FORMAT=format.d
```

然后在 TABLE 语句中插入这个略显复杂的结构。

```text
TABLE Region, MEAN* (Sales*FORMAT=COMMA8.0 Profit*FORMAT=DOLLAR10.2);
```

此 TABLE 语句将 COMMA8.0 格式应用于名为 Sales 的变量，将 DOLLAR10.2 格式应用于 Profit 变量。

**示例** 这里再次是包含每艘船的名称、其母港、是帆船还是机动船、船只类型（三桅帆船、双体船或游艇）、游览价格以及船只长度的船只数据。

| | Maalea | sail | sch | 95.00 | 64 |
|---|---|---|---|---|---|
| Silent Lady | Maalea | sail | sch | 95.00 | 64 |
| America II | Maalea | sail | yac | 72.95 | 65 |
| Aloha Anai | Lahaina | sail | cat | 112.00 | 60 |
| Ocean Spirit | Maalea | power | cat | 62.00 | 65 |
| Anuenue | Maalea | sail | sch | 177.50 | 52 |
| Hana Lei | Maalea | power | cat | 88.99 | 110 |
| Leilani | Maalea | power | yac | 99.99 | 45 |
| Kalakaua | Maalea | power | cat | 69.50 | 70 |
| Reef Runner | Lahaina | power | yac | 59.95 | 50 |
| Blue Dolphin | Maalea | sail | yac | 92.95 | 65 |

假设你想在同一个报告中并排显示船只的平均价格和平均长度。对于价格使用美元符号是合理的，但对于长度则不然。在下面的程序中，格式 DOLLAR7.2 应用于变量 Price，而格式 2.0 应用于 Length。请注意，FORMAT= 选项使用星号与变量交叉。

```sas
DATA boats;
INFILE 'c:\MyRawData\Boats.dat';
INPUT Name $ 1-12 Port $ 14-20 Locomotion $ 22-26 Type $ 28-30
Price 32-37 Length 39-41;
RUN;
* 在 TABLE 语句中使用 FORMAT= 选项;
PROC TABULATE DATA = boats;
CLASS Locomotion Type;
VAR Price Length;
TABLE Locomotion ALL,
MEAN * (Price*FORMAT=DOLLAR7.2 Length*FORMAT=2.0) * (Type ALL);
TITLE '按船只类型划分的长度与价格';
RUN;
```

以下是生成的输出结果：

### 按船只类型划分的长度与价格

| 动力类型 | 平均价格 | | | | 平均长度 | | | |
|---|---|---|---|---|---|---|---|---|
| | cat | sch | yac | 全部 | cat | sch | yac | 全部 |
| power | $73.50 | | $79.97 | $76.09 | 82 | . | 48 | 68 |
| sail | $102.48 | $136.25 | $72.95 | $110.08 | 63 | 58 | 65 | 61 |
| 全部 | $85.09 | $136.25 | $77.63 | $93.08 | 74 | 58 | 53 | 65 |

请注意，Price 的值带有美元符号和小数位打印，而 Length 的值则没有这些特征。

## 4.18 使用 PROC REPORT 生成简单输出

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_150_0.png)

REPORT 过程共享 PRINT、MEANS、TABULATE 和 SORT 过程以及 DATA 步骤的功能。由于将这些功能整合到一个过程中，PROC REPORT 可能很复杂——事实上已经有关于它的整本书——但所有这些功能也带来了强大的能力。

基本 REPORT 过程的一般形式如下：

```sas
PROC REPORT NOWINDOWS;
   COLUMN variable-list;
```

在最简单的形式中，COLUMN 语句类似于 PROC PRINT 中的 VAR 语句，告诉 SAS 包含哪些变量及其顺序。如果你省略 COLUMN 语句，SAS 将默认包含数据集中的所有变量。如果你省略 NOWINDOWS 选项，SAS 将打开交互式 Report 窗口。³

**数值数据与字符数据** 从 PROC REPORT 获得的报告类型部分取决于你使用的数据类型。如果你的报告中至少包含一个字符变量，那么默认情况下，你会得到一份详细报告，每个观测值一行。另一方面，如果你的报告仅包含数值变量，那么默认情况下，PROC REPORT 将对这些变量求和。即使是日期也会被求和，因为它们是数值型的。⁴

**示例** 这里是一些关于美国国家公园和纪念碑的数据。变量包括名称、类型（NP 代表国家公园，NM 代表国家纪念碑）、区域（东部或西部）、博物馆数量（包括游客中心）以及露营地数量。

| | | | | |
|---|---|---|---|---|
| Dinosaur | NM | West | 2 | 6 |
| Ellis Island | NM | East | 1 | 0 |
| Everglades | NP | East | 5 | 2 |
| Grand Canyon | NP | West | 5 | 3 |
| Great Smoky Mountains | NP | East | 3 | 10 |
| Hawaii Volcanoes | NP | West | 2 | 2 |
| Lava Beds | NM | West | 1 | 1 |
| Statue of Liberty | NM | East | 1 | 0 |
| Theodore Roosevelt | NP | . | 2 | 2 |
| Yellowstone | NP | West | 2 | 11 |
| Yosemite | NP | West | 2 | 13 |

以下程序在 DATA 步骤中读取数据，然后运行两个报告。第一个报告没有 COLUMN 语句，因此 SAS 将使用所有变量，而第二个使用 COLUMN 语句来选择仅数值变量。

```sas
DATA natparks;
  INFILE 'c:\\MyRawData\\Parks.dat';
  INPUT Name $ 1-21 Type $ Region $ Museums Camping;
RUN;
PROC REPORT DATA = natparks NOWINDOWS;
  TITLE '包含字符和数值变量的报告';
RUN;
PROC REPORT DATA = natparks NOWINDOWS;
  COLUMN Museums Camping;
  TITLE '仅包含数值变量的报告';
RUN;
```

虽然这两个 PROC 步骤只有微小的不同，但它们生成的报告差异巨大。第一个报告几乎与 PROC PRINT 的输出相同，只是缺少 OBS 列。第二个报告，由于仅包含数值变量，进行了求和。

### 包含字符和数值变量的报告

| 名称 | 类型 | 区域 | 博物馆 | 露营 |
|---|---|---|---|---|
| Dinosaur | NM | West | 2 | 6 |
| Ellis Island | NM | East | 1 | 0 |
| Everglades | NP | East | 5 | 2 |
| Grand Canyon | NP | West | 5 | 3 |
| Great Smoky Mountains | NP | East | 3 | 10 |
| Hawaii Volcanoes | NP | West | 2 | 2 |
| Lava Beds | NM | West | 1 | 1 |
| Statue of Liberty | NM | East | 1 | 0 |
| Theodore Roosevelt | NP | West | 2 | 2 |
| Yellowstone | NP | West | 9 | 11 |
| Yosemite | NP | West | 2 | 13 |

### 仅包含数值变量的报告

| 博物馆 | 露营 |
|---|---|
| 33 | 50 |

⁸ Report 窗口是一种使用 PROC REPORT 的非编程方法。欲了解更多信息，请参阅 SAS 帮助和文档。
⁹ 你可以通过在 DEFINE 语句中为你的数值变量之一分配 DISPLAY 使用类型来覆盖此默认设置。参见下一节。

