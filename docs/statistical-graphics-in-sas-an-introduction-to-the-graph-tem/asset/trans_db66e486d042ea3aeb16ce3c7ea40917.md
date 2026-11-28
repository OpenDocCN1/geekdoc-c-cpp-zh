

### 图 1.30 轮廓、填充、透明度

![](img/73fc1b1d55e23d32ddfff31af7aa2858_39_0.png)

### 图 1.31 样式元素覆盖

![](img/73fc1b1d55e23d32ddfff31af7aa2858_39_1.png)

以下步骤创建图 1.30：

```
proc template;
   define statgraph classfit3;
      begingraph;
      entrytitle 'Cubic Fit';
      layout overlay;
      modelband "cliband" / outlineattrs=GraphPredictionLimits
         display=(outline)
         datatransparency=0.5;
      modelband "clmband" / fillattrs=GraphConfidence
         datatransparency=0.5;
      scatterplot y=weight x=height;
      regressionplot y=weight x=height / degree=3
         clm="clmband" cli="cliband";
      endlayout;
   endgraph;
end;
run;

proc sgrender data=sashelp.class template=classfit3;
run;
```

图 1.30 的样式与 PROC TRANSREG 直接生成的图（如图 1.24 所示）以及 PROC SGPLOT 直接生成的图（如图 1.25 所示）相似。由于 DISPLAY=(OUTLINE) 选项，预测限显示为没有填充的轮廓。线条样式由 OutlineAttrs=GraphPredictionLimits 选项控制，该选项使用 GraphPredictionLimits 样式元素，在该样式中指定虚线。DATATRANSPARENCY=0.5 选项指定使带和轮廓的透明度为默认值的 50%。由于 DISPLAY= 选项的默认设置 DISPLAY=(FILL)，置信限显示为没有轮廓的带。填充样式由 FillAttrs=GraphConfidence 选项控制，该选项使用 GraphConfidence 样式元素。

以下步骤创建图 1.31：

```
proc template;
   define statgraph classfit4;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" /
               outlineattrs=GraphPredictionLimits (pattern=solid)
               display=(outline)
               datatransparency=0.5 ;
            modelband "clmband" /
               fillattrs=GraphConfidence (color=cx88AAAA)
               datatransparency=0.5 ;
            scatterplot y=weight x=height;
            regressionplot y=weight x=height / degree=3
               clm='clmband' cli='cliband';
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classfit4;
run;
```

这些步骤与前面的步骤类似。但是，GraphPredictionLimits 样式元素的一部分被覆盖，即线条模式。选项 OutlineAttrs=GraphPredictionLimits (Pattern=Solid) 使用 GraphPredictionLimits 元素中的所有样式元素（默认线条样式除外）来创建预测限。同样，FillAttrs=GraphConfidence (Color=cx88AAAA) 选项覆盖 GraphConfidence 样式元素的颜色。所有颜色都可以采用 CXrrggbb 形式的值指定，其中最后六个字符指定十六进制范围 00 到 FF（或十进制 0 到 255）上的 RGB（红、绿、蓝）值。HLS（色相/亮度/饱和度）颜色规范以及 SAS/GRAPH 中可用的所有其他颜色规范在 ODS Graphics 中也可用。

### 图 1.32 带 GTL 的内嵌文本

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_0.png)

### 图 1.33 带 GTL 的特殊字符

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_1.png)

### 图 1.34 带 PROC SGPLOT 的特殊字符

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_2.png)

### 图 1.35 带 GTL 的替代语法

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_3.png)

## 1.2.5 文本内嵌和特殊字符

本节展示如何将文本插入图中，包括带上标（R²）的文本和带特殊字符的希腊字母（μ̂）。该图是第 6 页“回归拟合图”部分中的三次拟合函数。以下步骤使用三次多项式模型运行 PROC TRANSREG，并创建包含回归拟合统计量（包括 R 平方和因变量均值）的 ODS 输出数据集：

```
proc transreg data=sashelp.class ss2;
   ods output fitstatistics=fs;
   model identity(weight) = spline(height) ;
run;
```

以下步骤将 R 平方存储在宏变量 R2 中，将均值存储在宏变量 Mean 中：

```
data _null_;
 set fs;
 if n_ = 1 then call symputx('R2', put(value2, 4.2), 'G');
 if n_ = 2 then call symputx('mean', put(value1, best6.), 'G');
 run;
```

R 平方值采用 4.2 格式存储，均值采用 BEST6. 格式存储。两者均存储在全局宏符号表中。这些值将在后续步骤中作为内嵌文本条目插入到图中。

以下步骤创建在左上角显示 R 平方和均值的图：

```
proc template;
 define statgraph classreg1;
  mvar r2 mean;
  begingraph;
   entrytitle 'Cubic Fit Function';
   layout overlay;
    entry halign=left 'R' {sup '2'} ' = ' r2
          ", Mean = " mean / valign=top;
    scatterplot y=weight x=height /
         regressionplot y=weight x=height / degree=3;
   endlayout;
  endgraph;
 end;
run;

proc sgrender data=sashelp.class template=classreg1;
run;
```

MVAR 语句指定两个宏变量 R2 和 Mean，以便它们可以在模板的其他部分中使用。本示例中的 ENTRY 语句在图的左上角添加一行文本，内容包括“R2”、等号、格式化的 R 平方值、逗号和空格、“Mean =”以及均值。内嵌文本条目由 ENTRY 语句上的一系列值创建，包括常量文本、特殊字符和从宏变量中检索的值。语法 ‘R’ {sup ‘2’} 展示了上标的语法。（同样，下标的语法如下：‘x’ {sub ‘i'}。）请注意，宏变量未指定与符号。因此，它们的值不会在 PROC TEMPLATE 编译模板之前立即检索；相反，值是在运行 PROC SGRENDER 时检索。这种方法使您可以创建一次模板，并针对两个统计量的不同值重复用于不同的分析。另请注意，规范 {sup ‘2’} 未出现在引号中。如果它出现在引号中，则图中将出现“{sup ‘2'}”而不是“2”。结果显示在图 1.32 中。

以下步骤将相同信息插入图中，但有两点不同：

```
proc template;
   define statgraph classreg2;
   mvar r2 mean;
   begingraph;
      entrytitle 'Cubic Fit Function';
      layout overlay /
         layout gridded / autoalign=(topleft topleft
                              bottomright bottomleft) ;
         entry 'R' (sup '2') ' = ' r2;
         entry " (*ESC*){unicode mu} (*ESC*){unicode hat} = " mean /
            textattrs=GraphValueText(family=GraphUnicodeText:FontFamily);
      endlayout;
      scatterplot y=weight x=height;
      regressionplot y=weight x=height / degree=3;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classreg2;
run;
```

此步骤的结果显示在图 1.33 中。在本示例中，文本分为两行，且均值由 "$\hat{\mu}$" 而不是 "Mean" 标记。LAYOUT GRIDDED 语句将两个 ENTRY 语句分组，使它们能够作为一个组移动和定位，彼此紧随其后。您可以在 LAYOUT 和 ENDLAYOUT 语句之间放置任意数量的 ENTRY 语句。LAYOUT GRIDDED 语句有多个选项。例如，您可以指定 OPAQUE=TRUE、BORDER=TRUE 和 BACKGROUNDCOLOR=style-reference | color 选项来创建带有背景和颜色的不透明框。在本示例中，AUTOALIGN= 选项用于指定首选位置列表。ODS Graphics 将条目放置在列表中第一个可用位置。在本示例中，右上角有数据，因此条目放置在左上角。

第二个 ENTRY 语句使用出现在引号中的规范 (*ESC*){UNICODE mu} (*ESC*) {UNICODE hat} 来指定 "$\hat{\mu}$"。特殊字符作为带有转义序列的 Unicode 字符指定。(*ESC*) 规范是一个标志，指示后面跟有特殊字符。(*ESC*) 规范的使用将在本节后面讨论。目前，只需注意 (sup '2') 规范未加引号且未转义，而 Unicode 规范加引号且已转义。TEXTATTRS= 选项指定使用包含 Unicode 字符的字体。请注意，两行的字体不同。另请注意，添加了额外空白以稍微更好地对齐每行的各个部分。

希腊字母按以下方式指定：{UNICODE letter}。小写希腊字母按名称指定（例如，ALPHA、BETA、GAMMA、... OMEGA）。大写希腊字母在名称后附加 _U 来指定（例如，ALPHA_U、BETA_U、GAMMA_U、... OMEGA_U）。其他关键字包括 BAR、BAR2、HAT、TILDE 和 PRIME。这些 Unicode 值属于名为组合（非间距）变音符号的 Unicode 范围。这意味着它们被绘制为叠加在前一个字符上，而不是在下一个位置。这些字符应始终紧跟在要覆盖的字符之后。因此，{UNICODE MU}{UNICODE HAT}（正确）不同于 {UNICODE HAT}{UNICODE MU}（顺序颠倒且不正确），也不同于 {UNICODE MU} {UNICODE HAT}（包含空格，因此也不正确）。

