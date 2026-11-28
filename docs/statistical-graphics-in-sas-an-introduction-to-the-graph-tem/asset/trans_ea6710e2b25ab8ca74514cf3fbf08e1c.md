
可以通过修改以下样式定义来修改二次拟合置信区间：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphConfidence2 /
         linethickness = 1px
         linesize = 4
         markersize = 7px
         markersymbol = "diamond"
         contrastcolor = GraphColors ('gcconfidence2')
         color = GraphColors ('gconfidence2');
   end;
run;
```

可以通过修改以下样式定义来修改预测线：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphPrediction /
         linethickness = 2px
         linesize = 4
         markersize = 7px
         markersymbol = "plus"
         contrastcolor = GraphColors ('gcpredict')
         color = GraphColors ('gpredict');
   end;
run;
```

可以通过修改以下样式定义来修改预测限：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphPredictionLimits /
         linethickness = 1px
         linesize = 2
         markersize = 7px
         markersymbol = "chain"
         contrastcolor = GraphColors ('gcpredictlim')
         color = GraphColors ('gpredictlim');
   end;
run;
```

可以通过修改以下样式定义来修改误差线或误差条填充：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphError /
         linethickness = 1px
         linesize = 1
         markersize = 7px
         markersymbol = "asterisk"
         contrastcolor = GraphColors('cgerror')
         color = GraphColors('gerror');
   end;
run;
```

可以通过修改以下样式定义来修改箱线图的显示选项：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBox /
         capstyle = "serif"
         connect = "mean"
         displayopts = "fill caps median mean outliers";
   end;
run;
```

可以通过修改以下样式定义来修改箱线图中位数的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBoxMedian /
         linestyle = 1
         linethickness = 1px
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改箱线图均值的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBoxMean /
         markersize = 9px
         markersymbol = "diamond"
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改箱线图须线的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBoxWhisker /
         linestyle = 1
         linethickness = 1px
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改直方图的组成：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphHistogram /
         displayopts = "fill outline";
   end;
run;
```

可以通过修改以下样式定义来修改椭圆：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphEllipse /
         displayopts = "outline";
   end;
run;
```

可以通过修改以下样式定义来修改带图：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBand /
         displayopts = "fill";
   end;
run;
```

可以通过修改以下样式定义来修改等高线图：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphContour /
         displayopts = "LabeledLineGradient";
   end;
run;
```

可以通过修改以下样式定义来修改块图：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBlock /
         color = GraphColors('gblock');
   end;
run;
```

可以通过修改以下样式定义来修改替代块图的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphAltBlock /
         color = GraphColors('gablock');
   end;
run;
```

可以通过修改以下样式定义来修改注释线：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphAnnoLine /
         linestyle = 1
         linethickness = 2px
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改注释文本：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphAnnoText /
         font = GraphFonts('GraphAnnoFont')
         color = GraphColors('gtext');
   end;
run;
```

可以通过修改以下样式规范来修改注释形状：

```
proc template;
   define style mystyle;
      class GraphAnnoShape /
         markersize = 12px
         markersymbol = "starfilled"
         linethickness = 2px
         linestyle = 1
         contrastcolor = GraphColors('gcdata')
         color = GraphColors('gdata');
      parent = styles.statistical;
   end;
run;
```

DEFAULT 样式包含其他图形样式元素以及许多非图形样式元素。您可以将 PROC TEMPLATE 与 SOURCE 语句一起使用以查看所有元素。在大多数方面，STATISTICAL、LISTING 和 ANALYSIS 样式与 DEFAULT 样式相似，但它们使用不同的颜色和字体。RTF 样式使用不同的字体和少量不同的颜色。

### 3.3 颜色和分组

本节讨论并显示颜色、GraphData_n_ 样式元素，以及如何在分组数据的图形中使用它们来显示颜色。

JOURNAL 样式是一种非颜色样式，专为用于黑白媒体（例如期刊和非彩色打印机）而设计。因此，其组颜色均为灰色的不同深浅。当红、绿、蓝分量均设置为 '00' 时，颜色为黑色；当它们均设置为 FF 时，颜色为白色；当它们以其他方式全部相同时，颜色为灰色的某个深浅。JOURNAL 样式的组颜色为：'gdata1' = CXbfbfbf，'gdata2' = CX828282，'gdata3' = CX595959，'gdata4' = CX303030，'gdata5' = CXcfcfcf，'gdata6' = CXc1c1c1，'gdata7' = CXababab，'gdata8' = CX969696，'gdata9' = CX6e6e6e，'gdata10' = CX454545，'gdata11' = CXe1e1e1，'gdata12' = CX080808，其对比颜色均为黑色 (cx000000)。JOURNAL 样式还重新定义了所有 GraphData_n_ 样式元素，使每个元素都具有不同的符号。回顾 DEFAULT 样式，并非所有 GraphData_n_ 样式元素都定义了标记。JOURNAL 样式的部分内容如下：

```
style GraphData1 from GraphData1 /
   markersymbol = "circle";
style GraphData2 from GraphData2 /
   markersymbol = "plus";
.
.
.
style GraphData12 from GraphData12 /
   markersymbol = "tack";
```

JOURNAL2 样式的完整定义如下：

```
define style Styles.Journal2;
   parent = styles.journal;
   style GraphHistogram from GraphComponent /
      displayopts = "outline";
   style GraphEllipse from GraphComponent /
      displayopts = "outline";
   style GraphBand from GraphComponent /
      displayopts = "outline";
   style GraphBox from GraphComponent /
      displayopts = "caps median mean outliers"
      connect = "mean"
      capstyle = "serif";
end;
```

它继承自 JOURNAL 样式，而 JOURNAL 样式继承自 DEFAULT 样式。它与 JOURNAL 样式的不同之处在于，JOURNAL2 样式仅为 JOURNAL 样式中填充的区域提供轮廓。

您可以使用以下程序查看 DEFAULT 样式中多个样式元素的颜色和其他属性：

```
proc format;
   value vf 5 = 'GraphValueText';
run;

data x;
   array y[20] y0 - y19;
   do x = 1 to 20; y[x] = x - 0.5; end;
   do x = 0 to 10 by 5; output; end;
   label y0 = 'GraphLabelText' x = 'GraphLabelText';
   format x y0 vf.;
run;
```
