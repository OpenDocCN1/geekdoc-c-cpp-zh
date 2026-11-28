

通过为插值计算预测值、置信度和预测限来工作。PROC TRANSREG 默认仅为每个观察到的 X 值计算这些值。这种差异通常仅在小型数据集（例如本示例中使用的数据集）中才会显现。

以下步骤使用 PROC TRANSREG 的输出数据集，并通过分别手动请求散点图、拟合函数、预测限和置信限（每个使用单独的语句）来生成相同的图表：

```
proc template;
   define statgraph classfit;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            bandplot limitupper=cmweight limitlower=cmweight x=height /
               connectorder=axis outlineattrs=GraphConfidence
               name='95% Confidence Limits';
            bandplot limitupper=ciweight limitlower=cilweight x=height /
               connectorder=axis display=(outline)
               outlineattrs=GraphPredictionLimits
               name='95% Prediction Limits';
            scatterplot y=weight x=height;
            seriesplot y=pweight x=height / name='Fit' legendlabel='Fit'
               connectorder=xaxis lineattrs=GraphFit;
            discretelegend 'Fit' '95% Confidence Limits'
               '95% Prediction Limits';
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=class template=classfit;
run;
```

```
proc sort data=class out=sorted;
   by height;
run;
```

```
proc sgplot data=sorted;
   title 'Cubic Fit';
   band upper=cmweight lower=cmweight x=height /
      fillattrs=GraphConfidence
      name='b1' legendlabel='95% Confidence Limits';
   band upper=ciweight lower=cilweight x=height /
      nofill lineattrs=GraphPredictionLimits
      name='b2' legendlabel='95% Prediction Limits';
   scatterplot y=weight x=height;
   series y=pweight x=height / legendlabel='Fit' lineattrs=GraphFit name='f';
   keylegend 'f' 'b1' 'b2';
run;
```

以下 GTL 语句生成置信限：

```
bandplot limitupper=cmuweight limitlower=cmlweight x=height / connectorder=axis outlineattrs=GraphConfidence name='95% Confidence Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cmlweight 和上限变量 cmuweight 之间显示一个填充的带。CONNECTORDER=AXIS 选项沿 X 轴从左到右连接数据点。OUTLINEATTRS= 选项为轮廓指定 GraphConfidence 样式元素。NAME= 选项提供语句名称，以便可以将置信限信息添加到图例中。

以下 GTL 语句生成预测限：

```
bandplot limitupper=ciuweight limitlower=cilweight x=height / connectorder=axis display=(outline) outlineattrs=GraphPredictionLimits name='95% Prediction Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cilweight 和上限变量 ciuweight 之间显示限值。CONNECTORDER=AXIS 选项沿 X 轴从左到右连接数据点。DISPLAY= 选项用于仅显示带的轮廓而不是整个带。OUTLINEATTRS= 选项为轮廓指定 GraphPredictionLimits 样式元素。NAME= 选项提供语句名称，以便可以将预测限信息添加到图例中。

以下 GTL 语句生成散点图：

```
scatterplot y=weight x=height;
```

它在 Y 轴上绘制变量 Weight，在 X 轴上绘制变量 Height。

以下 GTL 语句生成带有拟合函数的系列图：

```
seriesplot y=pweight x=height / name='Fit' legendlabel='Fit' connectorder=axis lineattrs=GraphFit;
```

预测值之前已由 PROC TRANSREG 计算，因此 SERIESPLOT 语句仅将它们连接起来以提供拟合函数。图例的标签为 'Fit'。LINEATTRS= 为拟合线指定 GraphFit 样式。与 BANDPLOT 语句一样，指定了 CONNECTORDER=AXIS 和 NAME= 选项。

以下 GTL 语句从三个命名语句生成图例：

```
discretelegend 'Fit' '95% Confidence Limits' '95% Prediction Limits';
```

结果显示在图 1.26 中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_36_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_36_1.png)

PROC SGPLOT 中的 BAND 语句要求数据集按 X 轴变量 Height 排序。因此，下一个图表的第一步是 PROC SORT。PROC SGPLOT 中的第一个绘图语句如下：

```
band upper=cmweight lower=cmlweight x=height / fillattrs=GraphConfidence name='b1' legendlabel='95% Confidence Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cmlweight 和上限变量 cmweight 之间显示一个填充的带。FILLATTRS= 选项为填充（带）指定 GraphConfidence 样式元素。NAME= 选项提供语句名称，以便可以将置信限信息添加到图例中。LEGENDLABEL= 选项提供与置信限信息一起在图例中显示的文本。

以下 PROC SGPLOT 语句生成预测限：

```
band upper=ciuweight lower=cilweight x=height / nofill lineattrs=GraphPredictionLimits name='b2' legendlabel='95% Prediction Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cilweight 和上限变量 ciuweight 之间显示限值。NOFILL 选项仅生成轮廓而不是带。LINEATTRS= 选项为轮廓指定 GraphPredictionLimits 样式元素。NAME= 选项提供语句名称，以便可以将预测限信息添加到图例中。LEGENDLABEL= 选项提供与预测限信息一起在图例中显示的文本。

以下 PROC SGPLOT 语句生成散点图：

```
scatterplot y=weight x=height;
```

它在 Y 轴上绘制变量 Weight，在 X 轴上绘制变量 Height。

以下 PROC SGPLOT 语句生成带有拟合函数的系列图：

```
series y=pweight x=height / legendlabel='Fit' lineattrs=GraphFit name='f';
```

## 图 1.28 预测限轮廓

![](img/73fc1b1d55e23d32ddfff31af7aa2858_37_0.png)

## 图 1.29 置信样式元素

![](img/73fc1b1d55e23d32ddfff31af7aa2858_37_1.png)

预测值之前已由 PROC TRANSREG 计算，因此它仅将它们连接起来以提供拟合函数。图例的标签为 'Fit'。LINEATTRS= 为拟合线指定 GraphFit 样式。与 BAND 语句一样，指定了 NAME= 选项。

以下 PROC SGPLOT 语句从三个命名语句生成图例：

```
keylegend 'f' 'b1' 'b2' ;
```

结果显示在图 1.27 中。

PROC SGPLOT 中的 REG 语句和 GTL 中的 REGPLOT 语句都接受以下选项以及许多其他选项：

- ALPHA=0.05（默认值）生成 95% 置信限和预测限。要生成 99% 置信限和预测限，请指定 ALPHA=0.01。

- CURVELABEL='string' 为回归函数指定标签。

之前的步骤使用 GTL、PROC TEMPLATE 和 PROC SGRENDER 显示由另一个过程（PROC TRANSREG）计算的回归结果。接下来的一系列步骤在 GTL、PROC TEMPLATE 和 PROC SGRENDER 内部完成所有计算并显示结果。以下示例说明了 MODELBAND 语句，以及使用和覆盖样式元素来控制置信限和预测限外观的技术。

以下步骤创建图 1.28：

```
proc template;
   define statgraph classfit1;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" / display=(outline);
            modelband "clmband";
            scatterplot y=y x=x;
            regressionplot y=y x=x / degree=3
               clm="clmband" cli="cliband";
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classfit1;
run;
```

带有 CLM="clmband" 选项的 REGRESSIONPLOT 语句根据名为 "clmband" 的 MODELBAND 语句上指定的选项显示置信限。此 MODELBAND 语句没有选项，因此会生成默认带图，该图由无轮廓的填充带组成。同样，CLM="cliband" 选项根据名为 "cliband" 的 MODELBAND 语句上指定的选项显示预测限。此 MODELBAND 语句指定要显示带的轮廓，但不填充带。语句按在模板中指定的顺序执行。先绘制预测限，然后是置信限，接着是散点图，最后是拟合函数。放置在后面的图元素可能会遮挡先前放置的图元素。因此，您不希望最后绘制带图，因为您将无法看到拟合函数和许多点。

以下步骤创建图 1.29：

```
proc template;
   define statgraph classfit2;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" / fillattrs=GraphConfidence;
            modelband "clmband" / fillattrs=GraphConfidence2;
            scatterplot y=y x=x;
            regressionplot y=y x=x / degree=3
               clm="clmband" cli="cliband";
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classfit2;
run;
```

在此示例中，FillAttrs=GraphConfidence 选项使用 GraphConfidence 样式元素来控制预测限的外观，而 FillAttrs=GraphConfidence2 选项使用 GraphConfidence2 样式元素来控制置信限的外观。

