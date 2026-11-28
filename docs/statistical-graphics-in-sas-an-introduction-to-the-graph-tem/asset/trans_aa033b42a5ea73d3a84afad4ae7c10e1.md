

以下步骤使用 ORIENT=HORIZONTAL 选项并创建在图 1.41 中显示的水平条形图：

```
proc template;
   define statgraph barchartparm;
  begingraph;
     entrytitle "Average Mileage by Vehicle Type";
     entryfootnote halign=left textattrs=GraphValueText
        "Error Bars Show 2 Standard Errors";
  layout overlay;
     barchartparm x=type y=mean / orient=horizontal
        datatransparency=0.75
        errorlower=eval(mean - 2 * stderr)
        errorupper=eval(mean + 2 * stderr);
  endlayout;
  endgraph;
end;
run;
```

```
proc sgrender data=mileage template=barchartparm;
run;
```

在此步骤中，指定了 DATATRANSPARENCY=0.75 选项，使条形的透明度为默认值的 75%。值范围从 0 到 1，值越接近 1，条形越接近不可见。默认值为 DATATRANSPARENCY=0。

### 图 1.42 带自定义模板的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_0.png)

### 图 1.43 带 PROC SGPLOT 的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_1.png)

### 图 1.44 带标准轴的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_2.png)

### 图 1.45 带箱端刻度的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_3.png)

## 1.4 直方图

直方图以条形形式显示表格化的频数、百分比或比例。每个条形代表定量变量的一个不重叠区间。以下步骤生成直方图并显示 Sashelp.Class 数据集中体重的分布：

```
proc template;
   define statgraph classhist;
  begingraph;
     entrytitle 'Distribution of Weight';
     layout overlay;
        histogram weight;
     endlayout;
  endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classhist;
run;
proc sgplot data=sashelp.class;
title 'Distribution of Weight';
histogram weight / showbins;
run;
```

GTL 和 PROC SGPLOT HISTOGRAM 语句都指定要显示的变量。在 PROC SGPLOT 中，SHOWBINS 选项指定使用值箱的中点来创建水平轴的刻度标记。默认情况下，刻度标记基于最小值和最大值以固定间隔创建。

结果显示在图 1.42 和图 1.43 中。两个图表相同。

以下步骤创建未分箱轴的直方图：

```
proc template;
define statgraph classhist;
begingraph;
entrytitle 'Distribution of Weight ';
layout overlay;
histogram weight / binaxis=false;
endlayout;
endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classhist;
run;
```

```
proc sgplot data=sashelp.class;
title 'Distribution of Weight';
histogram weight;
run;
```

两个图表相同，其中一个显示在图 1.44 中。刻度基于增量从最小值到最大值，所有这些都与箱宽无关。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_52_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_52_1.png)

以下步骤生成在每个箱末端带有箱标签的直方图：

```
proc template;
   define statgraph classhist;
   begingraph;
      entrytitle 'Distribution of Weight';
      layout overlay;
         histogram weight / endlabels=true;
      endlayout;
   endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classhist;
run;
```

结果显示在图 1.45 中。

前面的直方图示例为 ODS Graphics 提供原始数据以及每个数据范围中的多个观测值。ODS Graphics 执行计算并生成结果。本节其余部分仅将 PROC TEMPLATE 和 PROC SGRENDER 与 HISTOGRAMPARM 语句一起使用。该语句要求数据已汇总。您提供一个每个条形一个观测值以及需要显示的信息的数据集。使用 HISTOGRAMPARM 语句的优点是您可以精确控制数据的分组方式。您可以使用 PROC FREQ 等过程从原始数据创建此数据集。以下步骤使用 HISTOGRAM 语句生成直方图：

```
data class;
   set sashelp.class;
   w1 = round(weight - 10, 20) + 10;
   w2 = round(weight, 25);
   label w1 = 'Weight' w2 = 'Weight';
run;
```

```
proc freq data=class;
  tables w1 / out=freqs1 noprint;
  tables w2 / out=freqs2 noprint;
run;
```

```
proc template;
  define statgraph classhist;
    mvar x;
    begingraph;
      entrytitle 'Distribution of Weight';
      layout overlay;
        histogramparm x=x y=count;
      endlayout;
    endgraph;
  end;
run;
```

```
%let x = w1;
proc sgrender data=freqs1 template=classhist;
run;
```

```
%let x = w2;
proc sgrender data=freqs2 template=classhist;
run;
```

第一个 DATA 步骤创建两个新变量 W1 和 W2。变量 W1 包含每个人的体重，四舍五入后，四舍五入值之间的增量为 20。每个四舍五入值都是 10 的倍数（50、70、90 ...），但不是 20 的倍数（40、60、70 ...）。这是通过减去 10、四舍五入到最近的 20 的倍数，然后向四舍五入值加上 10 来实现的。变量 W2 包含每个人的体重，四舍五入到最近的 25 的倍数。PROC FREQ 用于对两个变量中每个体重组的值数量进行汇总。结果存储在 SAS 数据集的 Count 变量中。

HISTOGRAMPARM 语句在 Y= 选项上指定每个区间的频数变量。X= 选项指定包含区间中点的变量。在此示例中，而不是命名数据集中的变量，规范 X=X 指定宏变量 X。MVAR 语句指定在运行 PROC SGRENDER 时（或者更一般地说，在使用模板的过程运行时，而不是在运行 PROC TEMPLATE 时）检索宏变量 X 的值。请注意，宏变量在指定时不带 & 符号。因此，它们的值不会在 SAS 通常处理宏变量并执行替换时进行替换。在运行第一个 PROC SGRENDER 步骤时，宏变量 X 的值为 W1，因此 X= 规范实际上变为 X=W1。对于第二个 PROC SGRENDER 步骤，X= 规范实际上变为 X=W2。使用 MVAR 语句而不是直接规范，以便同一模板可用于生成两个图表，一个用于 W1，另一个用于 W2。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_54_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_54_1.png)

## 1.5 密度图

概率密度函数描述样本空间中每个点的概率密度。随机变量落在给定集合内的概率由该集合上的密度积分给出。常见的概率密度函数包括正态分布、卡方分布、F 分布和 Student t 分布。核密度估计是一种非参数方法，用于估计随机变量的概率密度函数。以下步骤生成直方图和核密度函数，并显示 Sashelp.Class 数据集中体重的分布：

```
proc template;
   define statgraph classhistden;
      begingraph;
         entrytitle 'Distribution of Weight';
         layout overlay;
            histogram weight;
            densityplot weight / kernel();
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=classhistden;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
   title 'Distribution of Weight';
   histogram weight / showbins;
   density weight / type=kernel;
run;
```

两个过程都有与之前一样的 HISTOGRAM 语句。在 GTL 中，DENSITYPLOT 语句使用规范 KERNEL() 创建核密度。在 PROC SGPLOT 中，DENSITY 语句使用规范 TYPE=KERNEL 创建核密度。结果显示在图 1.48 和图 1.49 中。

以下步骤生成直方图和正态密度函数，并显示 Sashelp.Class 数据集中体重的分布：

```
proc template;
define statgraph classhistden2;
    begingraph;
        entrytitle 'Distribution of Weight ';
        layout overlay;
            histogram weight;
            densityplot weight / normal();
        endlayout;
    endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classhistden2;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
    title 'Distribution of Weight';
    histogram weight / showbins;
    density weight / type=normal;
run;
```

这些步骤的结果与之前的步骤仅在密度函数的形状上有所不同，未显示。

当您希望更明确地控制结果，并且对数据进行详细统计分析而不仅仅是生成图表时，可以使用 PROC UNIVARIATE 或 PROC KDE 直接创建直方图并执行核密度估计。

以下步骤使用 PROC KDE 和 PROC UNIVARIATE 执行单变量和双变量核密度估计：

```
ods graphics on;
proc kde data=sashelp.class;
    univariate weight;
run;
```

```
proc kde data=sashelp.class;
    bivar height weight;
run;
```

