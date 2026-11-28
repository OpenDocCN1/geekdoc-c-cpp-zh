

以下步骤创建更多图表；不过，这次创建的是一个 1×3 矩阵和一个 2×2 矩阵的图表：

```
proc template;
   define statgraph compare1;
      begingraph;
         entrytitle 'Fisher Iris Data';
         layout gridded;
            scatterplotmatrix petalwidth sepallength sepalwidth /
               rowvars=(petallength);
         endlayout;
      endgraph;
   end;
end;
run;
```

```
proc sgscatter data=iris template=compare1;
run;
```

```
proc sgscatter data=iris;
   title 'Fisher Iris Data';
   compare y=petallength x=(petalwidth sepallength sepalwidth);
run;
```

```
proc template;
   define statgraph compare2;
      begingraph / designheight=defaultdesignwidth;
         entrytitle 'Fisher Iris Data';
         layout gridded;
            scatterplotmatrix sepallength sepalwidth /
               rowvars=(petallength petalwidth);
         endlayout;
      endgraph;
   end;
end;
run;
```

```
proc sgscatter data=iris template=compare2;
run;
```

```
proc sgscatter data=iris;
   title 'Fisher Iris Data';
   compare y=(petallength petalwidth) x=(sepallength sepalwidth);
run;
```

在 GTL 中，ROWVARS= 选项指定矩阵行中出现的变量，斜杠前指定的变量出现在列中。在 PROC SGSCATTER 中，Y= 选项指定矩阵行中出现的变量，X= 选项指定矩阵列中出现的变量。结果显示在图 2.3、图 2.4、图 2.5 和图 2.6 中。在所有四个图中，组件图共享每对图中共有变量的坐标轴。

这些图表不完全相同。GTL 使用一种系统，其中刻度、刻度标签和坐标轴标签在两侧交替显示。相比之下，PROC SGSCATTER 始终在左侧和底部标记坐标轴。接下来将探讨这些图表之间的差异。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_3.png)

SG 过程通过在 GTL 中编写模板，然后使用它来生成图表。PROC SGPLOT 和 PROC SGPANEL 在 PROC 语句上有一个选项，即 TMPLOUT= 选项，用于将生成的模板写入文件。您可以查看该模板，甚至可以将其用于 PROC SGRENDER 或对其进行修改。以下步骤演示了此选项：

```
proc sgscatter data=iris tmplout='template.sas';
    title 'Fisher Iris Data';
    compare y=(petallength petalwidth) x=(sepallength sepalwidth);
run;
```

生成的模板显示在图 2.7 中。很明显，带有 COMPARE 语句的 PROC SGSCATTER 创建这些图表的方法与 GTL 中的 SCATTERPLOTMATRIX 语句有很大不同。

## 图 2.7 COMPARE 语句生成的模板

```
proc template;
   define statgraph sgscatter;
   begingraph / designheight=640 designwidth=640;
   EntryTitle "Fisher Iris Data";
   layout lattice / pad=(top=5) columns=2 columnDataRange=union rowDataRange=union;
      ColumnAxes;
      ColumnAxes / displaysecondary=none;
      ColumnAxes / displaysecondary=none;
      EndColumnAxes;
      RowAxes;
      RowAxis / displaysecondary=none;
      RowAxis / displaysecondary=none;
      EndRowAxes;
      ScatterPlot X=SepalLength Y=PetalLength / primary=true;
      ScatterPlot X=SepalLength Y=PetalLength / primary=true;
      ScatterPlot X=SepalLength Y=PetalWidth / primary=true;
      ScatterPlot X=SepalWidth Y=PetalWidth / primary=true;
   endlayout;
endgraph;
end;
run;
```

如果您想创建一个图表，并且知道如何使用 SG 过程中的某个过程来创建类似您想要的图表，那么您可以使用 SG 过程生成一个模板，并将其作为起点。然后您可以对其进行修改，以获得您想要的精确结果。这可能比从头开始编写模板更容易。

以下步骤生成一个独立图表面板，每个图表都有单独且独立的坐标轴：

```
proc template;
   define statgraph scatter;
      begingraph / designheight=defaultdesignwidth;
      entrytitle "Fisher Iris Data";
      layout lattice / rows=2 columns=2 rowgutter=10 columngutter=10;
      scatterplot x=petalwidth y=petallength;
      scatterplot x=sepalwidth y=sepallength;
      scatterplot x=sepallength y=petallength;
      scatterplot x=sepalwidth y=petalwidth;
      endlayout;
   endgraph;
end;
run;

proc sgrender data=iris template=scatter;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_109_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_109_1.png)

```
ods graphics on / height=640px width=640px;

proc sgscatter data=iris;
   title 'Fisher Iris Data';
   plot petallength * petalwidth sepallength * sepalwidth
        petallength * sepallength petalwidth * sepalwidth;
run;

ods graphics on / reset=all;
```

在 GTL 中，LAYOUT LATTICE 语句用于创建多个图表的面板。这个特定面板有两行、两列和四个 SCATTERPLOT 语句。默认情况下，行和列之间没有间距。在此模板中，选项 ROWGUTTER=10 在行之间插入 10 像素，选项 COLUMNGUTTER=10 在列之间插入 10 像素。不过请注意，这里的 10 像素是相对于图表的设计大小（默认情况下为 480px × 640px，此处由于设计高度设置为默认设计宽度，因此为 640px × 640px）。如果图表被缩小，则这 10 像素会相应缩小。四个 SCATTERPLOT 语句创建四个图表。结果显示在图 2.8 中。

在 PROC SGSCATTER 中，PLOT 语句包含要绘制的每对变量列表，每对之间用星号分隔。ODS GRAPHICS 语句指定 HEIGHT=640PX，以便图表大小与图 2.8 中的图表匹配。最后的 ODS GRAPHICS 语句恢复默认高度。结果显示在图 2.9 中。两个面板是相同的。

## 图 2.10 带自定义模板的图表面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_110_0.png)

## 图 2.11 带 PROC SGSCATTER 的图表面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_110_1.png)

以下模板与用于创建图 2.8 的模板等效：

```
proc template;
   define statgraph scatter;
      begingraph;
         entrytitle "Fisher Iris Data";
         layout lattice / rows=2 columns=2 rowgutter=10 columngutter=10;
            layout overlay;
               scatterplot x=petalwidth y=petallength;
            endlayout;
            layout overlay;
               scatterplot x=sepalwidth y=sepallength;
            endlayout;
            layout overlay;
               scatterplot x=sepallength y=petallength;
            endlayout;
            layout overlay;
               scatterplot x=sepalwidth y=petalwidth;
            endlayout;
         endgraph;
      end;
   run;
```

如果您希望在每个图表中包含多个绘图语句，则需要一个 LAYOUT OVERLAY 语句来对其进行分组。以下步骤演示了这一点：

```
proc template;
   define statgraph scatter;
   begingraph / designheight=defaultdesignwidth;
      entrytitle "Fisher Iris Data";
      layout lattice / rows=2 columns=2 rowgutter=10 columngutter=10;
         layout overlay;
            scatterplot x=petalwidth y=petallength;
            ellipse x=petalwidth y=petallength / type=predicted;
            pbsplineplot x=petalwidth y=petallength;
         endlayout;
         layout overlay;
            scatterplot x=sepalwidth y=sepallength;
            ellipse x=sepalwidth y=sepallength / type=predicted;
            pbsplineplot x=sepalwidth y=sepallength;
         endlayout;
         layout overlay;
            scatterplot x=sepallength y=petallength;
            ellipse x=sepallength y=petallength / type=predicted;
            pbsplineplot x=sepallength y=petallength;
         endlayout;
         layout overlay;
            scatterplot x=sepalwidth y=petalwidth;
            ellipse x=sepalwidth y=petalwidth / type=predicted;
            pbsplineplot x=sepalwidth y=petalwidth;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=iris(where=(species=3)) template=scatter;
run;
```

```
ods graphics on / height=640px width=640px;
```

```
proc sgscatter data=iris(where=(species=3));
   title 'Fisher Iris Data';
   plot petallength * petalwidth sepallength * sepalwidth
         petallength * sepallength petalwidth * sepalwidth /
         ellipse=(type=predicted) pbspline;
run;
```

```
ods graphics on / reset=all;
```

