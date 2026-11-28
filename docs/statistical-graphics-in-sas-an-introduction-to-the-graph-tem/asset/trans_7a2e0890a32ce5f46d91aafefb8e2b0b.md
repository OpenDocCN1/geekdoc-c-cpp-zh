

通过向变量的 0 倍加上一个常数来得到常数。MARKERCHARACTER= 选项指定一个用于替代符号显示的标签。该值或表达式可以是字符型或数值型，因此你可以直接指定：MarkerCharacter=Eval(ProbNorm(x))。不过，这样会产生比你需要的更多的小数位数。PUT 函数用于将概率或曲线下面积格式化为 4.3 格式。

图 1.56 在坐标轴上没有标签。这是通过在 PROC SGRENDER 步骤中指定的语句 label x='00'x y='00'x 实现的。这将两个变量的标签设置为以十六进制常数指定的空值。或者，你可以在 LAYOUT OVERLAY 语句中指定选项 xaxisOpts=(Display=(Line Ticks TickValues)) yaxisOpts=(Display=(Line Ticks TickValues))。

你还可以对该图进行其他操作。请注意，图 1.55 和图 1.56 都没有显示精确的几何形状。也就是说，两者的 Y 轴上 y = 0 都不与 X 轴对应。你可以在 LAYOUT OVERLAY 语句中指定 yAxisOpts=(OffsetMin=0) 来纠正此问题。虽然这修复了几何问题，但会使 -3 和 3 处的垂线难以看清。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_3.png)

## 1.6 箱线图

箱线图通过五数概括（最小值、二十五百分位数、中位数、七十五百分位数和最大值）显示数据组的分布。可选地，还可以显示均值和异常值。以下步骤生成按性别分组的体重垂直箱线图：

```
proc template;
   define statgraph classbox;
   begingraph;
      entrytitle 'Distribution of Weight By Sex';
      layout overlay;
         boxplot y=weight x=sex;
      endlayout;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
vbox weight / category=sex;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
vbox weight / category=sex;
run;
```

在 GTL 中，BOXPLOT 语句请求一个垂直箱线图，X= 选项命名分类变量，Y= 选项命名定量变量。在 PROC SGPLOT 中，VBOX 语句请求一个垂直箱线图，定量变量在斜杠之前指定，分类变量在 CATEGORY= 选项中指定。结果显示在图 1.57 和图 1.58 中。结果相同，只是类别顺序不同。在 GTL 中，类别按输入数据集中的顺序出现。在 PROC SGPLOT 中，类别按排序顺序出现。

以下步骤生成按性别分组的体重水平箱线图：

```
proc template;
define statgraph classbox;
begingraph;
entrytitle 'Distribution of Weight By Sex';
layout overlay;
boxplot y=weight x=sex / orient=horizontal;
endlayout;
endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
hbox weight / category=sex;
run;
```

这里的选项是前面步骤中选项的明显变体。结果显示在图 1.59 和图 1.60 中。

你也可以使用 PROC BOXPLOT 生成箱线图。以下步骤生成垂直和水平箱线图：

```
ods graphics on;
proc sort data=sashelp.class out=class;
by sex;
run;
proc boxplot data=class;
plot weight*sex;
run;
```

### 图 1.61 使用 PROC BOXPLOT 的垂直箱线图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_64_0.png)

### 图 1.62 使用 PROC BOXPLOT 的水平箱线图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_64_1.png)

```
proc boxplot data=class;
   plot weight*sex / horizontal;
run;
```

结果显示在图 1.61 和图 1.62 中。有关 PROC BOXPLOT 的更多信息，请参阅“BOXPLOT 过程”（SAS/STAT 用户指南）。

前面的箱线图示例为 ODS Graphics 或 PROC BOXPLOT 提供原始数据，并且每个组中有多个观测值。ODS Graphics 或 PROC BOXPLOT 执行计算以获取统计信息并生成结果。本节其余部分仅将 PROC TEMPLATE 和 PROC SGRENDER 与 BOXPLOTPARM 语句结合使用。该语句需要汇总数据，而不是原始数据。你提供一个数据集，每个组每个统计量包含一个观测值以及需要显示的信息。使用 BOXPLOTPARM 语句的优势是你可以对计算进行精确控制。你可以使用 PROC UNIVARIATE 等过程从原始数据创建此数据集。

以下步骤创建 BOXPLOTPARM 语句所需的输入数据集：

```
proc univariate data=sashelp.class;
   var weight;
   class sex;
   ods output quantiles=q;
run;

data q2;
   set q;
   quantile = scan(quantile, 2, ' ');
   if quantile ne ' ' ;
run;

proc print;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_65_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_65_1.png)

运行 PROC UNIVARIATE 以获取分类变量 Sex 各级别中变量 Weight 的分位数（最小值、二十五百分位数、中位数、七十五百分位数和最大值）。ODS OUTPUT 语句用于创建包含分位数信息的输出数据集。该数据集不是 BOXPLOTPARM 语句所期望的格式，因此使用 DATA 步骤将数据转换为适当的形式。在 PROC UNIVARIATE 表和 ODS 输出数据集中，有一个名为 Estimate 的变量包含分位数，还有一个名为 Quantile 的变量包含分位数标签，标签如下：100% Max、99%、95%、90%、75% Q3、50% Median、25% Q1、10%、5%、1%、0% Min。基本箱线图只需要 Max、Q3、Median、Q1 和 Min 统计量，并且只期望这些标签（即不带“n%”部分）。DATA 步骤语句 quantile = scan(quantile, 2, ' ') 仅提取由空格分隔的第二个值。这将创建 BOXPLOTPARM 语句所期望的标签。大写、小写和混合大小写值同样有效。语句 if quantile ne ' ' 丢弃标签为空的观测值，只保留标记为 Max、Q3、Median、Q1 和 Min 的值。这些值显示在图 1.65 中。其他统计量可能包括：MEAN（数据均值）、OUTLIER（位于下限和上限栅栏之外的观测值）、FAROUTLIER（位于下限和上限远栅栏之外的观测值）和 STD（标准差）。

### 图 1.65 参数化箱线图的输入

按性别分组的体重分布

| Obs | 变量名 | 性别 | 分位数 | 估计值 |
|---|---|---|---|---|
| 1 | Weight | F | Max | 112.50 |
| 2 | Weight | F | Q3 | 102.50 |
| 3 | Weight | F | Median | 90.00 |
| 4 | Weight | F | Q1 | 84.00 |
| 5 | Weight | F | Min | 50.50 |
| 6 | Weight | M | Max | 150.00 |
| 7 | Weight | M | Q3 | 128.00 |
| 8 | Weight | M | Median | 107.25 |
| 9 | Weight | M | Q1 | 85.00 |
| 10 | Weight | M | Min | 83.00 |

以下步骤生成按性别分组的体重箱线图，如图 1.63 所示：

```
proc template;
   define statgraph boxplotparm1;
      begingraph;
         entrytitle "Class Data Set Weights";
         layout overlay;
            boxplotparm y=estimate x=sex stat=quantile;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=q2 template=boxplotparm1;
run;
```

BOXPLOTPARM 语句在 Y= 选项中指定分位数和其他统计量，在 X= 选项中指定组，在 STAT= 选项中指定统计量的标签。以下步骤创建不带填充的水平箱线图并生成图 1.64：

```
proc template;
   define statgraph boxplotparm2;
      begingraph;
         entrytitle "Class Data Set Weights";
         layout overlay;
            boxplotparm y=estimate x=sex stat=quantile /
               orient=horizontal display=(median);
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=q2 template=boxplotparm2;
run;
```

选项 ORIENT=HORIZONTAL 创建水平箱线图。DISPLAY= 选项的默认值为 DISPLAY=STANDARD，这与 DISPLAY=(CAPS FILL MEAN MEDIAN OUTLIERS) 相同。选项 DISPLAY=(MEDIAN) 在框中显示中位数，而不填充框，也不显示线条上的端盖，或均值或异常值（如果已提供的话）。

