

图。每个 LAYOUT OVERLAY 块的设计方式与其在单面板显示中设计时大致相同。但是，在实践中，“未打包的图表”（在单个面板中生成的图表）与将同一图表与其他图表一起打包到显示中的图表不同，这并不罕见。

### 图 4.17 包含两个图表的面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_192_0.png)

在某些情况下，由于未打包图表中的空间增加，未打包图可能包含更多图表元素。分面图中的一个区别是标题。在此示例中，目标是拥有两个标题，每个图表一个，且没有总标题。因此，没有 ENTRYTITLE 语句。相反，有两个 ENTRY 语句，它们使用 GraphLabelText 样式元素将标题放置在每个图表的外部（上方）。默认情况下，如果没有此样式规范，文本会更小，且看起来不像其他标题。LOCATION=OUTSIDE 选项是某些模板中指定的未记录选项的一个示例。

最后的 SERIESPLOT 语句指定了 lineattrs=GraphDataDefault (pattern=dot) 选项。该语句生成的线条属性由 GraphDataDefault 样式元素控制。但是，样式的一个方面（即线条模式）被覆盖，改用虚线。PATTERN= 是 LINEATTRS= 选项中的一个选项，而不是样式元素的名称（后者是 MarkerSymbol）。由于 GraphDataDefault 是第二个叠加布局中第一个系列图的默认样式，第二个系列图中的规范确保两个系列具有相同的样式（除了一个方面），以便它们可以在图例中区分。大多数 SAS/STAT 模板不会像这样硬编码图表元素（虚线）；通常它们严格使用样式元素。但是，偶尔您会看到显式规范。例如，LOESS 和 TRANSREG 过程使用 MarkerAttrs=GraphData1 (symbol=star size=15) 规范来标记正在优化的函数的最小值。此规范生成一个大星号。像 SIZE=15 这样的数值大小是设计大小；它们可以拉伸或缩小到其他大小，同时保持宽高比。

您可以对该模板进行许多修改。您可以更改标题、轴标签、颜色、标记等。所有这些在本书的其他部分都有说明。您可以交换布局的顺序并将方差解释图放在第一位；您可以提供总标题；等等。但是，与其执行熟悉或显而易见的更改，本书的其余部分专注于理解 GTL 的其他方面以及您可能遇到的复杂模板。

## 4.7 条件模板逻辑

本示例解释了带有条件逻辑和嵌套 IF 语句的模板的布局。在确定要修改模板的哪一部分时，您可能需要了解条件模板逻辑。LIFETEST 过程的生存估计图具有长而复杂的模板，其中包含嵌套 IF 语句。我们此时假设您知道如何运行该过程并找到模板的名称。模板的一小部分如下：

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
  dynamic . . ;
BeginGraph;
  if (NSTRATA=1)
    if (EXISTS(STRATUMID))
      entrytitle "Product-Limit Survival Estimate " " for " STRATUMID;
    else
      entrytitle "Product-Limit Survival Estimate";
    endif;
  if (PLOTATRISK)
    entrytitle "with Number of Subjects at Risk" / textattrs=
      GRAPHVALUETEXT;
  endif;
  layout overlay . . ;
    . . ;
  endlayout;
  else
    entrytitle "Product-Limit Survival Estimates";
    if (EXISTS(SECONDTITLE))
      entrytitle SECONDTITLE / textattrs=GRAPHVALUETEXT;
    endif;
    layout overlay . . ;
      . . ;
    endlayout;
  endif;
EndGraph;
end;
```

即使在大部分细节被删除后以这种方式显示，此布局也令人困惑。在原始的 145 行形式中，它更加令人困惑。要理解此模板的布局，您必须仔细评估 IF、ELSE、ENDIF 结构。以下步骤显示了手动重新缩进的结构，并删除了更多细节并添加了更多空白：

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
   dynamic . . ;
   BeginGraph;
   if (NSTRATA=1)
      if (EXISTS(STRATUMID)) entrytitle . . ;
      else entrytitle . . ;
      endif;

      if (PLOTATRISK) entrytitle . . ;
      endif;

      layout overlay . . .;
         . . .
      endlayout;

   else

      entrytitle . . ;

      if (EXISTS(SECONDTITLE)) entrytitle . . ;
      endif;

      layout overlay . . .;
         . . .
      endlayout;

   endif;
   EndGraph;
end;
```

IF 和 ELSE 语句的执行方式与 DATA 步中同名语句不同。没有 DO 和 END 语句。当第一个 IF 条件为真时，第一个 IF 语句下的语句将被执行，直到控制到达相同缩进级别的 ELSE 语句。ELSE 块中的语句包括 ELSE 下方一直到相同级别的 ENDIF 语句的所有内容。在第一个 IF 块内，如果条件为真，则提供一个标题。否则，会提供一个不同的标题，并且该块以第一个 ENDIF 语句结束。

如果只有一个分层 (NSTRATA=1)，则图表由两个条件标题中的一个、随后是一个条件第二标题，以及在布局中定义的图表组成。如果有多个分层，则图表由一个无条件标题、一个条件第二标题以及在不同布局中定义的图表组成。有时，理解模板结构的最简单方法就是像这里所做的那样：复制模板并删除细节，直到只剩下整体结构的轮廓。然后利用这些知识返回来评估和修改完整的模板。

以下提供了类似的手动重新编辑和精简，这次专注于标题：

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
   dynamic . . ;
   BeginGraph;
   if (NSTRATA=1)
      if (EXISTS(STRATUMID))
      entrytitle "Product-Limit Survival Estimate" " for " STRATUMID;
      else
      entrytitle "Product-Limit Survival Estimate";
      endif;
   if (PLOTATRISK)
      entrytitle "with Number of Subjects at Risk" / textattrs=GRAPHVALUETEXT;
      endif;
   .
   .
   else
      entrytitle "Product-Limit Survival Estimates";
      if (EXISTS(SECONDTITLE))
      entrytitle SECONDTITLE / textattrs=GRAPHVALUETEXT;
      endif;
   .
   .
   endif;
   EndGraph;
end;
```

您可以看到，标题可以来自字符串、动态变量或两者兼而有之。如果您不确定输出中显示哪个标题，可以通过添加一些文本来临时显示标题，以清楚地表明是哪个。以下语句展示了如何操作：

```
entrytitle "(1) Product-Limit Survival Estimate" " for " STRATUMID;
entrytitle "(2) Product-Limit Survival Estimate";
entrytitle "(3) with Number of Subjects at Risk" / textattrs=GRAPHVALUETEXT;
entrytitle "(4) Product-Limit Survival Estimates";
entrytitle "(5) " SECONDTITLE / textattrs=GRAPHVALUETEXT;
```

如果您提交带有此类标题的完整模板，您可以清楚地看到是否使用了某个标题以及它在哪里使用。您可以将相同的技术应用于轴标签、图例标签以及模板中的任何其他文本。然后，您可以删除识别编号，修改感兴趣的文本，并提交修改后的模板。例如，您可能希望将第一个、第二个和第四个标题更改为 "Kaplan-Meier 图"。请注意，在模板中查找并更改第一个条目标题并不总是足够。

在之前的示例中，ENTRY 语句指定了样式元素 GraphLabelText，以便条目文本看起来像标题。在此模板中，ENTRYTITLE 语句指定了样式元素 GraphValueText，以便第二标题从属于第一标题行（根据样式，不那么粗或更小）。

