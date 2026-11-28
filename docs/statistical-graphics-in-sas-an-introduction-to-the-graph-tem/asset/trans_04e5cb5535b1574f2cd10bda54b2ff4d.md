

The template source statements are as follows:

```
define statgraph Stat.Factor.Graphics.ScreePlot1;
notes "Scree Plot for Extracted Eigenvalues";
BeginGraph / designheight=DefaultDesignHeight;
  Entrytitle "Scree Plot" / border=false;
  layout overlay / yaxisopts=(label="Eigenvalue" gridDisplay=auto_on)
    xaxisopts=(label="Factor" linearopts=(integer=true));
    seriesplot y=EIGENVALUE x=NUMBER / display=ALL;
  endlayout;
EndGraph;
end;
```

BEGINGRAPH 语句上的 DESIGNWIDTH=DEFAULTDESIGNHEIGHT 选项指定包含图形的外框应为正方形，其宽度等于默认图形高度。这会创建一个设计尺寸为 480 像素宽 × 480 像素高的图形。默认设计尺寸为 640 像素宽 × 480 像素高。ENTRYTITLE 语句提供图形标题，在此例中为 "Scree Plot"。BORDER=FALSE 选项指定标题不显示边框。实际上，这是默认行为，因此该选项是不必要的。但是，在 SAS 提供的模板中看到默认规范并不罕见。

The LAYOUT OVERLAY statement provides the label "Eigenvalue" for the vertical or Y axis, provides the label "Factor" for the horizontal or X axis, specifies that grid lines should be produced for the Y axis when the output style favors grids, and specifies that the X axis ticks must be integers. The LINEAROPTS= option is used for options specific to standard axes that depict a linear scaling (as opposed to LOGOPTS=, which is used for log-scale axes).

LAYOUT OVERLAY 语句为垂直轴（Y 轴）提供标签 "Eigenvalue"，为水平轴（X 轴）提供标签 "Factor"，指定当输出样式偏好网格时应为 Y 轴生成网格线，并指定 X 轴刻度必须为整数。LINEAROPTS= 选项用于特定于描绘线性缩放的标准轴的选项（与用于对数刻度轴的 LOGOPTS= 相对）。

The graph is a series plot. The Y axis column in the ODS data object is named EigenValue, and the X axis column in the ODS data object is named NUMBER (the factor number). The standard series plot display is a series of lines, but the DISPLAY=ALL option additionally displays the markers (in this case, circles) for the data values.

该图为系列图。ODS 数据对象中的 Y 轴列名为 EigenValue，X 轴列名为 NUMBER（因子编号）。标准系列图显示为一系列线条，但 DISPLAY=ALL 选项还会显示数据值的标记（在此例中为圆圈）。

Notice that the title and the axis labels are all specified directly as literal character strings in this template. You can change any of them and submit the results to SAS. From then on, until you change or delete your custom template in Work.Templat or until you end your SAS session, you will see your customization whenever you run PROC FACTOR.

请注意，此模板中的标题和轴标签均直接作为字符串指定。您可以更改其中任何一项并将结果提交给 SAS。从那时起，直到您在 Work.Templat 中更改或删除自定义模板，或结束 SAS 会话，每次运行 PROC FACTOR 时都会看到您的自定义内容。

The following example adds a PROC TEMPLATE statement and a RUN statement, changes the title and an axis label, specifies explicit tick values, and removes the grid and the unnecessary BORDER= option.

以下示例添加了 PROC TEMPLATE 语句和 RUN 语句，更改了标题和一个轴标签，指定了显式刻度值，并删除了网格和不必要的 BORDER= 选项。

```
proc template;
  define statgraph Stat.Factor.Graphics.ScreePlot1;
    notes "Scree Plot for Extracted Eigenvalues";
    BeginGraph / designheight=DefaultDesignHeight;
      Entrytitle "Eigenvalue ((=ESC){unicode Lambda} Plot)";
      layout overlay / yaxisopts=(label="Eigenvalue")
        xaxisopts=(label="Factor Number"
          linearopts=(tickvaluelist=(1 2 3 4 5 6 7 8 9 10)));
        seriesplot y=EIGENVALUE x=NUMBER / display=ALL;
      endlayout;
    EndGraph;
  end;
run;
```

The title now contains the Greek letter λ, which is specified as an escape sequence followed by a Unicode specification. The tick value list is specified in full because the GTL does not accept standard SAS shorthand lists. The only output from this step is the following log note:

标题现在包含希腊字母 λ，其指定方式为转义序列后跟 Unicode 规范。刻度值列表完整指定，因为 GTL 不接受标准 SAS 简写列表。此步骤的唯一输出是以下日志注释：

```
NOTE: STATGRAPH 'Stat.Factor.Graphics.ScreePlot1' has been saved to: WORK.TEMPLAT
```

The following step uses the new template to create a scree plot and produces Figure 4.6:

以下步骤使用新模板创建碎石图并生成图 4.6：

```
proc factor data=sashelp.cars plots(unpack)=scree;
run;
```

The following step restores the default template:

以下步骤恢复默认模板：

```
proc template;
delete Stat.Factor.Graphics.ScreePlot1;
run;
```

The only output from this step is the following log note:

此步骤的唯一输出是以下日志注释：

```
NOTE: 'Stat.Factor.Graphics.ScreePlot1' has been deleted from: WORK.TEMPLAT
```

### 图 4.7 默认箱线图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_180_0.png)

### 图 4.8 检查动态变量

![](img/73fc1b1d55e23d32ddfff31af7aa2858_180_1.png)

## 4.3 更改由动态变量设置的标题和轴标签

In the previous example, the title and both axis labels are specified directly as literal strings in the template. In this example, the procedure provides the title and axis labels at run time. The following step uses the GLIMMIX procedure to create the box plot in Figure 4.7:

在前一个示例中，标题和两个轴标签均直接作为字符串在模板中指定。在此示例中，过程在运行时提供标题和轴标签。以下步骤使用 GLIMMIX 过程创建图 4.7 中的箱线图：

```
proc glimmix data=sashelp.class plots=boxplot;
  class sex;
  model height = sex;
run;
```

The trace output for the box plot is as follows:

箱线图的跟踪输出如下：

```
Name: BoxPlot
Label: Residuals by Sex
Template: Stat.Glimmix.Graphics.BoxPlot
Path: Glimmix.Boxplots.BoxPlot
```

The following statements display the graph template for the box plot:

以下语句显示箱线图的图形模板：

```
proc template;
  source Stat.Glimmix.Graphics.BoxPlot;
run;
```

The template source statements are as follows:

模板源语句如下：

```
define statgraph Stat.Glimmix.Graphics.BoxPlot;
  dynamic _TITLE _YVAR _SHORTYLABEL;
  BeginGraph;
    entrytitle _TITLE;
    layout overlay / yaxisopts=(gridDisplay=auto_on shortlabel=_SHORTYLABEL)
    xaxisopts=(discreteopts=(tickvaluefitpolicy=rotatethin)) ;
boxplot y=_YVAR x=LEVEL / labelvar=on datalabel=OUTLABEL
primary=true freq=FREQ;
endlayout;
EndGraph;
end;
```

The procedure uses dynamic variables to provide text strings and option values to the template. In this case, the dynamic variables are a title, a variable name for the Y axis, and a short variable label for the Y axis. Note that dynamic variables cannot provide any arbitrary syntax. For example, they can provide title text and values of options, but not option names, statement names, layout names, and so on.

过程使用动态变量向模板提供文本字符串和选项值。在此例中，动态变量为标题、Y 轴的变量名和 Y 轴的短变量标签。请注意，动态变量不能提供任意语法。例如，它们可以提供标题文本和选项值，但不能提供选项名、语句名、布局名等等。

Axes can have labels and optionally short labels. The label is displayed if there is sufficient space. Otherwise, the short label is used instead. Axis labels (and short labels) can be specified in the template with a literal string, in the template through a dynamic variable, or implicitly. The axis label comes from the first source that provides a value: the LABEL= option in the template (or the SHORTLABEL= option), the data object column label, or the data object column name.

轴可以有标签，也可以有可选的短标签。如果有足够空间，则显示标签。否则，改用短标签。轴标签（及短标签）可以在模板中以字符串指定，可以在模板中通过动态变量指定，也可以隐式指定。轴标签来自第一个提供值的来源：模板中的 LABEL= 选项（或 SHORTLABEL= 选项）、数据对象列标签或数据对象列名。

As a SAS user, you cannot peek into the SAS procedure code to see how the dynamic variables, column names, and column labels are set. However, you can do a bit of detective work to learn about these things. The following steps illustrate one approach:

作为 SAS 用户，您无法查看 SAS 过程代码以了解动态变量、列名和列标签是如何设置的。但是，您可以进行一些侦查工作来了解这些内容。以下步骤说明了一种方法：

```
proc template;
  define statgraph Stat.Glimmix.Graphics.BoxPlot;
    dynamic _TITLE _YVAR _SHORTYLABEL;
    BeginGraph;
      entrytitle _TITLE;
      entrytitle "exists? " eval(exists( _yvar ) " _yvar: " _yvar;
      entrytitle "exists? " eval(exists( _shortylabel))
        "_shortylabel = " _shortylabel;
      layout overlay / yaxisopts=(gridDisplay=auto_on shortlabel=_SHORTYLABEL)
        xaxisopts=(discreteopts=(tickvaluefitpolicy=rotatethin));
      boxplot y=_YVAR x=LEVEL / labelvar=on datalabel=OUTLABEL
        primary=true freq=FREQ;
    endlayout;
  EndGraph;
end;

proc glimmix data=sashelp.class plots=boxplot;
  class sex;
  ods output boxplot=bp;
  model height = sex;
run;

proc contents p;
  ods select position;
run;
```

The graph is displayed in Figure 4.8, and the data object contents are displayed in Figure 4.9. The first graph is unmodified and simply displays the value of the _Title dynamic variable. Following that, this template is temporarily modified by adding two new ENTRYTITLE statements to report on both the existence and the value of two of the dynamic variables. The expression eval( exists( dynamic-variable )) resolves to 1 (for true) when the dynamic variable is set by the procedure and 0 (for false) when it is not set. It is not unusual for a procedure to conditionally set dynamic variables. A specification of option=dynamic is ignored when the dynamic variable does not exist. After the existence information is displayed, the value (if any) is displayed.

图形在图 4.8 中显示，数据对象内容在图 4.9 中显示。第一个图未修改，仅显示 _Title 动态变量的值。随后，通过添加两个新的 ENTRYTITLE 语句临时修改了此模板，以报告两个动态变量的存在性和值。表达式 eval( exists( dynamic-variable )) 在动态变量由过程设置时解析为 1（真），在未设置时解析为 0（假）。过程有条件地设置动态变量并不罕见。当动态变量不存在时，option=dynamic 的规范会被忽略。显示存在性信息后，会显示值（如果有）。

### 图 4.9 数据对象内容

| # | 变量 | 类型 | 长度 | 格式 | 标签 |
|---|---|---|---|---|---|
| 1 | BOX_YVAR_X_LEVEL_DATALABEL_O_Y | Num | 8 | | Residual |
| 2 | BOX_YVAR_X_LEVEL_DATALABEL_O_ST | Char | 10 | | |
| 3 | BOX_YVAR_X_LEVEL_DATALABEL_O_X | Char | 1 | | Sex |
| 4 | BOX_YVAR_X_LEVEL_DATALABEL_O_DL | Num | 8 | BEST8. | Index |
| 5 | Residual | Num | 8 | | |
| 6 | Level | Char | 1 | | Sex |
| 7 | OutLabel | Num | 8 | BEST8. | Index |

Figure 4.8 shows that the Y axis column is Residual and the short X axis label is undefined. The PROC CONTENTS information confirms that the data object has a column called Residual for the Y axis and a column called Level with a label of "Sex" for the X axis. The Y axis column name and the X axis column label become the axis labels. The contents information also displays other columns in the data object.1

图 4.8 显示 Y 轴列为 Residual，短 X 轴标签未定义。PROC CONTENTS 信息确认数据对象有一个名为 Residual 的列用于 Y 轴，以及一个名为 Level 且标签为 "Sex" 的列用于 X 轴。Y 轴列名和 X 轴列标签成为轴标签。内容信息还显示数据对象中的其他列。1

There are a number of ways that you can modify templates beyond simply adding or replacing text. For example, you can use the dynamic variables that are provided in creative ways, such as using the title as a label for the Y axis: yaxisopts=(label=title . . . ).

修改模板的方式不仅限于添加或替换文本。例如，您可以以创造性方式使用提供的动态变量，例如将标题用作 Y 轴的标签：yaxisopts=(label=title . . . )。

1 Data objects come in many varied forms. You should not expect them to be pretty or well organized for display or subsequent processing. Although you can process them in any way you choose, they are designed for input to one or more templates and very little else. On some occasions, extra columns or extra dynamic variables might be created but not used. These represent cases where the procedure writer recognized possibilities for future processing and tried to facilitate them. They might be helpful when they occur, but most data objects or templates do not have such information. This data object has a number of manufactured and verbose names. You often see names like these when the values that are plotted are statistics of some sort or are computed by ODS Graphics.

数据对象有多种多样的形式。您不应指望它们外观美观或组织良好以供显示或后续处理。尽管您可以按任意方式处理它们，但它们主要设计用于输入到一个或多个模板，除此之外用途不大。在某些情况下，可能会创建但未使用额外的列或额外的动态变量。这些代表过程编写者认识到未来处理的可能性并试图促进这些可能性的情况。它们在出现时可能有所帮助，但大多数数据对象或模板不包含此类信息。此数据对象有许多人为生成且冗长的名称。当绘制的值是某种统计量或由 ODS Graphics 计算时，您经常会看到这样的名称。

