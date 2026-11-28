

![](img/73fc1b1d55e23d32ddfff31af7aa2858_67_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_67_1.png)

## 1.7 系列图

系列图是两个定量变量的图形显示，其中点通过直线段连接，且通常不单独显示点。当点彼此靠近时，结果看起来可以是一条平滑曲线。系列图用于显示回归拟合函数和随时间变化的趋势。以下步骤为三只股票中的每一只生成系列图：

```
proc template;
   define statgraph seriesplot;
   begingraph;
      entrytitle 'Stock Trends';
      layout overlay;
         seriesplot x=date y=close / group=stock name='stocks';
         discretelegend 'stocks' / title='Stock';
      endlayout;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.stocks template=seriesplot;
run;
```

```
proc sgplot data=sashelp.stocks;
   title 'Stock Trends';
   series x=date y=close / group=stock;
run;
```

GTL中的SERIESPLOT语句和PROC SGPLOT中的SERIES语句连接X轴上X=Date变量和Y轴上Y=Close变量的数据点，针对分类GROUP=Stock变量中的每个值。SERIESPLOT语句被命名，以便生成标题为'Stock'的图例。在PROC SGPLOT中，图例会自动生成。结果显示在图1.66和图1.67中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_68_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_68_1.png)

## 1.8 点图

点图显示从定量变量计算出的每个分类或分组变量水平的汇总统计量。以下步骤展示了生成点图的两种方法：

```
proc means data=sashelp.class noprint nway;
   var height;
   class age;
   output out=class mean=height lclm=lower uclm=upper;
   label height = 'Height (Mean)';
run;

proc template;
   define statgraph dotplot;
      begingraph;
         entrytitle 'Average Height By Age';
         layout overlay / yaxisopts=(type=discrete griddisplay=on
            reverse=true);
         scatterplot y=age x=height / errorlower=lower xerrorupper=upper
            markerattrs=(symbol=circlefilled) name='dot';
         legendlabel='Height (Mean), 95% Confidence Limits';
         discretelegend 'dot';
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=class template=dotplot;
run;
```

```
proc sgplot data=sashelp.class;
   title 'Average Height By Age';
   dot age / response=height stat=mean limits=both;
run;
```

在PROC SGPLOT中，DOT语句用于为斜杠前指定的变量Age的各个水平生成RESPONSE=Height变量的点图。每个年龄显示平均身高，以及两个方向的置信限。结果显示在图1.69中。

GTL没有点图语句；但是，一旦数据用PROC MEANS处理过，SCATTERPLOT语句就拥有所有所需的选项。PROC MEANS用于创建输出数据集，其中包含每个年龄组的平均身高和另外两个变量。变量Lower包含置信区间的下限，变量Upper包含置信区间的上限。此外，还为平均身高提供了标签，与PROC SGPLOT自动生成的标签一致。LAYOUT OVERLAY语句选项YAXISOPTS=(TYPE=DISCRETE)指定X轴是离散的（而默认轴是线性的）。YAXISOPTS=(REVERSE=TRUE)选项反转Y轴，使得沿Y轴垂直向上移动时值递减而非递增。

SCATTERPLOT语句用于显示分类变量Y=Age各水平的响应变量X=Height。误差棒绘制在XERRLOWER=Lower变量的值到XERRUPPER=Upper变量的值的范围内。由于选项MARKERATTRS=(SYMBOL=CIRCLEFILLED)，均值显示为实心填充圆。该语句被命名，以便可以生成图例。提供了一个图例标签，与PROC SGPLOT自动显示的图例标签匹配。结果显示在图1.68中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_70_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_70_1.png)

## 1.9 椭圆

当数据服从双变量正态分布时，可以计算并显示总体均值的置信椭圆或新观测值的预测椭圆。区域椭圆是总体中预测新观测值的一个区域。它还近似包含指定百分比总体的一个区域。椭圆指示两个标准化变量之间的相关性。以下步骤生成带有95%预测椭圆的散点图：

```
proc template;
   define statgraph ellipse;
   begingraph;
      entrytitle 'Prediction Ellipse';
      layout overlay;
         scatterplot x=height y=weight;
         ellipse x=height y=weight / type=predicted
            legendlabel='95% Prediction Ellipse' name='ellipse';
         discretelegend 'ellipse' / location=inside
            halign=right valign=bottom;
      endlayout;
   endgraph;
end;
run;

proc sgrender data=sashelp.class template=ellipse;
run;

proc sgplot data=sashelp.class;
   title 'Prediction Ellipse';
   scatter x=height y=weight;
   ellipse x=height y=weight;
   keylegend / location=inside position=bottomright;
run;
```

在GTL中，SCATTERPLOT语句用于显示分类变量Y=Weight各水平的响应变量X=Height。ELLIPSE语句用于显示95%预测椭圆。ELLIPSE语句被命名，以便它可以出现在图例中，并提供了图例标签。DISCRETELEGEND语句将图例放在图内，水平位于右侧，垂直位于底部。

在PROC SGPLOT中，SCATTER语句用于显示分类变量Y=Weight各水平的响应变量X=Height。ELLIPSE语句用于显示95%预测椭圆。KEYLEGEND语句用于将图例放在图内的右下角。结果显示在图1.70和图1.71中。

两个图的区别在于，PROC SGPLOT默认将散点图和椭圆的信息都放在图例中。然而，图模板仅将椭圆信息放在图中。以下步骤生成的图与使用GTL生成的图完全相同：

```
proc sgplot data=sashelp.class;
 title 'Prediction Ellipse';
 scatter x=height y=weight;
 ellipse x=height y=weight / name='e';
 keylegend 'e' / location=inside position=bottomright;
 run;
```

由于KEYLEGEND语句中只指定了一个语句名称，因此图中仅出现椭圆的图例。此步骤的结果未显示。

前面的椭圆示例为ODS Graphics提供原始数据，ODS Graphics执行计算并生成结果。本节其余部分仅将PROC TEMPLATE和PROC SGRENDER与ELLIPSEPARM语句一起使用。ELLIPSEPARM语句要求您提供绘制每个椭圆所需的所有参数。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_72_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_72_1.png)

以下步骤使用ELLIPSEPARM语句生成一些椭圆，仅为了说明椭圆是如何定义的以及该语句如何工作：

```
data x;
   major = 0.5;
   minor = 0.25;
   input slope x y;
   l = slope;
datalines;
-1.00  -1  -1
-0.75  -1  0
-0.50  -1  1
-0.25   0  1
 0.00   1  1
 0.25   1  0
 0.50   1 -1
 0.75   0 -1
 1.00   0  0
;
proc template;
   define statgraph ellipse;
      begingraph;
         layout overlayequated / equatetype=square;
            scatterplot x=x y=y / markercharacter=l;
            ellipseparm semimajor=major semiminor=minor slope=slope
               xorigin=x yorigin=y;
         endlayout;
      endgraph;
   end;
run;
proc sgrender data=x template=ellipse;
run;
```

