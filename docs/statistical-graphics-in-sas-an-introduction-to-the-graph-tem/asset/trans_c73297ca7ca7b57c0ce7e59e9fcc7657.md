

![](img/73fc1b1d55e23d32ddfff31af7aa2858_28_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_28_1.png)

当您需要对结果进行更明确的控制，并且关注对数据进行详细的统计分析，而不仅仅是带拟合函数的图表时，可以使用 PROC LOESS 创建这些图。

以下数据集包含复活节岛与澳大利亚达尔文之间 168 个月期间的月平均大气压差测量值（美国国家标准与技术研究院 1998）：

```
data ENSO;
   input Pressure @@;
   Month=_N_;
   format Pressure 4.1;
   format Month 3.0;
   datalines;
12.9 11.3 10.6 11.2 10.9  7.5  7.7 11.7
... more lines ...
;

```

可以使用以下语句以两种不同的方式为这些数据计算 loess 拟合：

```
ods graphics on;

proc loess data=ENSO;
   model Pressure=Month;
   run;

proc loess data=ENSO;
   model Pressure=Month / select=AICC(global) ;
   run;

```

这些步骤的结果显示在图 1.14 和图 1.15 中。图 1.14 中的图表示局部最优，图 1.15 中的图表示全局最优。有关 loess 和此示例的更多信息，请参见“LOESS 过程”（SAS/STAT 用户指南）。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_29_0.png)

## 1.2.2 惩罚 B 样条拟合图

惩罚 B 样条拟合图由两个定量变量的散点图以及叠加的非线性拟合函数组成。惩罚 B 样条拟合函数是使用一种灵活的方法（Eilers and Marx 1996）找到的，该方法会自动选择最小化修正 AIC 准则 AICC 的平滑参数。以下步骤展示了如何制作惩罚 B 样条拟合图：

```
proc template;
   define statgraph classpbs;
      begingraph;
         entrytitle 'Penalized B-Spline Fit Function';
         layout overlay;
            scatterplot y=weight x=height;
            pbsplineplot y=weight x=height;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=classpbs;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
   title 'Penalized B-Spline Fit Function';
   pbspline y=weight x=height;
run;
```

GTL 中的 PBSPLINE 语句和 PROC SGPLOT 中的 PBSPLINE 语句会通过 Y 轴上变量 Weight 和 X 轴上变量 Height 定义的点，拟合一条使用自动选择平滑参数的平滑函数。这些步骤的结果显示在图 1.16 和图 1.17 中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_30_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_30_1.png)

当您需要对结果进行更明确的控制，并且关注对数据进行详细的统计分析，而不仅仅是带拟合函数的图表时，可以使用 PROC TRANSREG 创建这些图。

以下数据集包含复活节岛与澳大利亚达尔文之间 168 个月期间的月平均大气压差测量值（美国国家标准与技术研究院 1998）：

```
data ENSO;
   input Pressure @@;
   Month=_N_;
   format Pressure 4.1;
   format Month 3.0;
   datalines;
12.9 11.3 10.6 11.2 10.9 7.5 7.7 11.7

   ... more lines ...
   ;
```

可以使用以下语句以两种不同的方式为这些数据计算惩罚 B 样条拟合：

```
ods graphics on;

proc transreg data=enso;
   model identity(pressure) = pbspline(month) ;
   run;

proc transreg data=enso;
   model identity(pressure) = pbspline(month / sbc lambda=2 10000 range) ;
   run;
```

这些步骤的结果显示在图 1.18 和图 1.19 中。图 1.18 中的图表示全局最优，图 1.19 中的图表示局部最优。有关惩罚 B 样条和此示例的更多信息，请参见“TRANSREG 过程”（SAS/STAT 用户指南）。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_31_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_31_1.png)

## 1.2.3 分组回归拟合图

之前的示例展示了几种带有单个定量因变量和单个定量自变量的拟合图。本示例使用的模型还包含一个分类或组变量，并为每个组拟合具有单独截距和函数的模型。以下步骤为男性和女性分别生成一个三次拟合函数：

```
proc sort data=sashelp.class out=class;
  by sex;
run;

proc template;
  define statgraph classgroup;
    begingraph;
      entrytitle 'Separate Fit By Sex';
      layout overlay;
        scatterplot y=weight x=height / group=sex;
        regressionplot y=weight x=height / group=sex degree=3
          discretelegend 'reg' / title='Sex';
      endlayout;
    endgraph;
  end;
run;
```

```
proc sgrender data=class template=classgroup;
run;

proc sgplot data=class;
  title 'Separate Fit By Sex';
  reg y=weight x=height / group=sex degree=3;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_32_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_32_1.png)

结果显示在图 1.20 和图 1.21 中。SCATTERPLOT 语句和 REGRESSIONPLOT 语句中的 GROUP= 选项用于使用 ODS 样式中指定的规则显示每组观测值。使用本书默认样式 STATISTICAL 样式时，女性显示为蓝色圆点并带有蓝色实线拟合函数，男性显示为红色加号并带有红色虚线拟合函数。对每组分别进行计算。因此，输入数据集必须按组变量排序。REGRESSIONPLOT 语句使用 NAME=’reg’ 选项指定一个名称。该名称在 DISCRETELEGEND 语句中指定以生成图例。SCATTERPLOT 语句也可以提供一个名称，并可在 DISCRETELEGEND 语句中指定。但是，对于这种类型的图，拟合函数与其对应的点颜色相同，因此 REGRESSIONPLOT 语句的图例就足够了。DISCRETELEGEND 语句中的 TITLE= 选项为图例提供标题。在 PROC SGPLOT 中，带有 GROUP= 选项的 REG 语句会创建散点图、拟合函数和图例。这些图是相同的。

以下步骤制作相同的图，但这次使用 ModStyle SAS 自动调用宏来创建仅颜色样式：

```
%modstyle(parent=statistical, name=StatColor)
ods listing style=StatColor;
proc sgrender data=class template=classgroup;
run;
proc sgplot data=class;
title 'Separate Fit By Sex';
reg y=weight x=height / group=sex degree=3;
run;
```

结果显示在图 1.22 和图 1.23 中。两组的标记均为圆点，线型为实线。两个图是相同的。您也可以使用此宏为每组指定颜色、线型和标记符号。有关 ModStyle 宏的更多信息，请参见第 145 页的“全彩色样式”部分。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_33_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_33_1.png)

## 1.2.4 带置信限和预测限的回归拟合图

本示例介绍带图和系列图。带图用于以填充带的形式显示置信限。系列图是连接一系列点（例如预测值）的函数，可用于显示拟合函数。以下步骤说明了创建 ODS 图形的 SAS/STAT 过程为您自动完成了多少工作，PROC SGPLOT 为您自动完成了多少工作，以及如果您想在 PROC TEMPLATE 或 PROC SGPLOT 中通过自行指定每个图形组件来创建相同或类似的图，您需要完成多少工作。以下步骤创建带置信限和预测限的三次拟合图：

```
ods graphics on;
proc transreg data=sashelp.class;
model identity(weight) = spline(height);
output out=class clm cli p;
run;
```

```
proc sgplot data=sashelp.class;
title 'Cubic Fit';
reg y=weight x=height / degree=3 cli clm;
run;
```

第一个图由 PROC TRANSREG 自动创建，并显示在图 1.24 中。只需要 PROC 和 MODEL 语句。OUTPUT 语句及其选项创建用于后续步骤的输出数据集，但制作拟合图不需要它们。第二个图直接在 PROC SGPLOT 中创建，并显示在图 1.25 中。REG 语句中的 CLI 选项（单个预测值的置信限）生成外带（预测限），CLM 选项（平均预测值的置信限）生成内带（置信限）。

这两个图相似但不完全相同。标题不同，图例顺序不同，拟合函数的标签也不同。此外，PROC SGPLOT 自动创建更平滑的

