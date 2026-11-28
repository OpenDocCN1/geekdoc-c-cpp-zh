

![](img/73fc1b1d55e23d32ddfff31af7aa2858_188_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_188_1.png)

## 4.5 图例

本节创建带有图例的图。以下步骤运行 GLM 过程并生成残差直方图：

```
proc glm plots=diagnostics(unpack) data=sashelp.class;
   model weight = height;
   ods output residualhistogram=hr;
run;
```

```
proc contents p;
   ods select position;
run;
```

此类图表（如图 4.14 所示）在许多过程中都有使用。

残差直方图的跟踪输出如下：

名称: ResidualHistogram
标签: Residual Histogram
模板: Stat.GLM.Graphics.ResidualPlots.ResidualHistogram
路径: GLM.ANOVA.Weight.DiagnosticPlots.ResidualHistogram

以下语句显示残差直方图的图形模板：

```
proc template;
   source Stat.GLM.Graphics.ResidualHistogram;
run;
```

模板源语句如下：

```
define statgraph Stat.GLM.Graphics.ResidualHistogram;
   notes "Residual Histogram with Overlayed Normal and Kernel";
   dynamic Residual _DEPNAME;
   BeginGraph;
      entrytitle "Distribution of Residuals" " for " _DEPNAME;
      layout overlay / xaxisopts=(label="Residual")
         yaxisopts=(label="Percent");
         histogram RESIDUAL / primary=true;
         densityplot RESIDUAL / name="Normal" legendlabel="Normal"
            lineattrs=GRAPHFIT;
         densityplot RESIDUAL / kernel() name="Kernel" legendlabel="Kernel"
            lineattrs=GRAPHFIT2;
         discretelegend "Normal" "Kernel" / across=1 location=inside
            autoalign=(topright topleft top);
      endlayout;
   EndGraph;
end;
```

此图形模板创建残差直方图。直方图上方是正态密度图，两者上方是核密度图。此外，图例位于图形内部。首选位置在右上角，但如果图例与右上角的直方图或函数存在冲突，ODS Graphics 会自动将图例重新定位到左上角或顶部中心。

ENTRYTITLE 语句指定标题，标题由文本和包含因变量名称的动态变量组成。LAYOUT OVERLAY 语句指定两个轴的标签。由于此模板中的标签始终不变，因此它们直接在模板中指定。HISTOGRAM 语句从名为 Residual 的数据对象列创建直方图。它是叠加图中的主语句。主语句中的数据列确定默认轴类型和默认轴标签。默认情况下，第一个图形语句是主语句。因此，在此情况下不需要 PRIMARY= 选项。当您希望除第一个语句以外的语句控制轴时，必须指定 PRIMARY=TRUE。正态密度图的颜色、宽度和线条样式来自 GraphFit 样式元素（在此样式中为蓝色和实线），核密度图的颜色、宽度和线条样式来自 GraphFit2 样式元素（在此样式中为红色和虚线）。所有图均基于同一数据对象列 Residual，核密度图使用查找核密度的默认选项。

数据对象的内容在图 4.16 中显示。从原始输入变量 Residual 开始，HISTOGRAM 和两个 DENSITYPLOT 语句创建了另外六个变量。密度图的 X 轴和 Y 轴变量为 BIN_RESIDUAL__X 和 BIN_RESIDUAL__Y；正态密度图的变量为 NORMAL_RESIDUAL__X 和 NORMAL_RESIDUAL__Y；核密度图的变量为 KERNEL_RESIDUAL__X 和 KERNEL_RESIDUAL__Y。如果您显示从此数据对象创建的输出数据集，将看到变量的非缺失值数量不相同。例如，直方图值的数量比其他变量少得多。在此情况下，计算的密度值比原始残差多得多。数据对象通常由大小差异很大的部分构建。

### 图 4.16 残差直方图数据对象的内容

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 1 | Dependent | Char | 8 | |
| 2 | BIN_RESIDUAL_X | Num | 8 | Residual |
| 3 | BIN_RESIDUAL_Y | Num | 8 | Percent |
| 4 | NORMAL_RESIDUAL_X | Num | 8 | Residual |
| 5 | NORMAL_RESIDUAL_Y | Num | 8 | Percent |
| 6 | KERNEL_RESIDUAL_X | Num | 8 | Residual |
| 7 | KERNEL_RESIDUAL_Y | Num | 8 | Percent |
| 8 | Residual | Num | 8 | |

其余所有选项均涉及图例。离散图例由 DISCRETELEGEND 语句生成。相比之下，当点或表面颜色作为第三个变量的函数连续变化时，使用连续图例生成颜色“温度计”图例（参见第 72 页的“连续图例”部分）。图例由两个 DENSITYPLOT 语句中各自的 NAME= 选项命名的“Normal”和“Kernel”语句构建。这两个图例组件的标签来自 LEGENDLABEL= 选项。由于 ACROSS=1 选项，图例每行只有一个组件。

以下步骤通过将图例移到图形外部并删除 ACROSS= 选项来修改图形，该选项在此图中生成具有一行和两个条目的图例：

```
proc template;
   define statgraph Stat.GLM.Graphics.ResidualHistogram;
      notes "Residual Histogram with Overlaid Normal and Kernel";
      dynamic Residual _DEPNAME;
      BeginGraph;
         entrytitle "Distribution of Residuals " " for " _DEPNAME;
         layout overlay / xaxisopts=(label="Residual")
            yaxisopts=(label="Percent");
         histogram RESIDUAL / primary=true;
         densityplot RESIDUAL / name="Normal"
            legendlabel="Normal" lineattrs=GRAPHFIT;
         densityplot RESIDUAL / kernel()
            name="Kernel" legendlabel="Kernel" lineattrs=GRAPHFIT2;
         discretelegend "Normal" "Kernel";
      endGraph;
   end;
run;
```

```
proc glm plots=diagnostics (unpack) data=sashelp.class;
   model weight = height;
run;
```

结果显示在图 4.15 中。

## 4.6 栅格布局和面板

迄今为止，SAS 提供的模板很简单，因为它们生成只有一个面板的图。这些模板由一个包含一个或多个绘图语句的 LAYOUT OVERLAY 块组成。但是，许多图表在单个显示中包含两个或多个面板。例如，图 4.5 显示的碎石图默认是双面板显示的一部分。当您运行不带 UNPACK 选项的 PROC FACTOR 时会生成它，如下所示：

```
proc factor data=sashelp.cars plots=scree;
run;
```

图表显示在图 4.17 中。

跟踪输出（未显示）表明模板名为 Stat.Factor.Graphics.ScreePlot2。模板源语句的略微简化版本如下：

```
define statgraph Stat.Factor.Graphics.ScreePlot2;
notes "Scree and Proportion Variance Explained Plots";
BeginGraph / DesignHeight=360px;
layout lattice / rows=1 columns=2 columngutter=30;
layout overlay / yaxisopts=(label="Eigenvalue") gridDisplay=auto_on
xaxisopts=(label="Factor") linearopts=(include=true));
entry "Scree Plot" / textattrs=GRAPHLABELTEXT location=outside;
seriesplot y=EIGENVALUE x=NUMBER / display=ALL;
endlayout;
layout overlay / yaxisopts=(label="Proportion") gridDisplay=auto_on
xaxisopts=(label="Factor") linearopts=(integer=true));
entry "Variance Explained" / textattrs=GRAPHLABELTEXT
location=outside;
seriesplot y=PROPORTION x=NUMBER / display=ALL legendlabel=
"Proportion" name="Proportion";
seriesplot y=CUMULATIVE x=NUMBER / lineattrs=GRAPHDATADEFAULT (
pattern=dot) display=ALL Legendlabel="Cumulative" name=
"Cumulative" primary=true;
discretelegend "Cumulative" "Proportion" / across=1 border=1;
endlayout;
endlayout;
EndGraph;
end;
```

模板以 BEGINGRAPH 语句开始。大多数模板不包含整个图形区域的特定数值大小。此模板包含，以便生成的两个图表近似为正方形。在默认大小下，图表又高又窄。请注意，大小是“设计高度”而非硬编码大小。图表的设计高度为 360 像素，但可以拉伸或缩小到其他大小，同时保持宽高比。

下一层是 LAYOUT LATTICE 块，它创建具有一行两列的显示。栅格布局中经常指定行和列间距。COLUMNGUTTER=30 选项确保两列图表之间有 30 像素的间距。（默认情况下，图表之间的间距比这更近。）栅格布局内部有两个 LAYOUT OVERLAY 块，每个用于

