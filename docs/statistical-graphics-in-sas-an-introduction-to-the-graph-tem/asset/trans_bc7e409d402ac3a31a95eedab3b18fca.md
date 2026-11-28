

![](img/73fc1b1d55e23d32ddfff31af7aa2858_201_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_201_1.png)

## 4.9 BY 组

当使用一个或多个 BY 变量运行 SAS 过程时，SAS 在输出的每个页面顶部提供 BY 组信息（例如，“Sex=F”和“Sex=M”）。此信息不会出现在每个表和每个图中；它只出现在每个页面上。如果您需要在每个图上显示 BY 组信息，则需要修改模板。例如，您可以添加以下语句：

```
mvar byline;
entryfootnote halign=left textattrs=graphvaluetext byline;
```

当将这些语句添加到模板时，宏变量 ByLine 的值将显示为左对齐的脚注。脚注的大小、字体和外观来自 GraphValuetext 样式元素，该元素用于刻度和图例标签。由于使用了宏变量，您可以只修改一次模板，然后为每个 BY 组重复使用它。要使用该模板，您必须识别每个 BY 组，提取 BY 变量名称和值，将它们存储在宏变量中，并仅针对相关的 BY 组运行过程。您可以使用宏和宏 DO 循环来自动化此过程。ModTmplt 宏会为您完成所有这些操作。

以下步骤使用 BY 语句运行 PROC GLM，并为每个组生成单独的拟合图：

```
proc sort data=sashelp.class out=class;
by sex;
run;

proc glm data=class;
model weight = height;
by sex;
ods select fitplot;
run;
```

此步骤的图形结果未显示，但第一个 BY 组的跟踪输出如下：

```
Output Added:

Name:      FitPlot
Label:     Fit Plot
Template:  Stat.GLM.Graphics.Fit
Path:      GLM.ByGroup1.ANOVA.Weight.FitPlot
----------------
```

以下步骤显示拟合图的模板：

```
proc template;
   source Stat.GLM.Graphics.Fit;
run;
```

结果如下：

```
link Stat.GLM.Graphics.Fit to Common.Zreg.Graphics.Fit;
```

有些模板只是指向其他模板的链接。GLM 模板是指向其他过程共享的公共模板的链接。您有两种选择。您可以复制公共模板，将名称更改为与 GLM 模板匹配，然后对其进行修改。或者，您可以直接修改公共模板。本示例采用前一种方法。以下步骤显示公共模板：

```
proc template;
   source Common.Zreg.Graphics.Fit;
run;
```

结果的部分内容如下：

```
define statgraph Common.Zreg.Graphics.Fit;
   dynamic _PREDLABEL _CONFLABEL _DEPLABEL _DEPNAME _INDLABEL
      _SHORTIDLABEL _OBSNUM Y _XVAR _UCL _LCL _UCLM _LCLM _TITLE
      _Y_OBS _XVAR_OBS _PREDICTED _UCL_OBS _LCL_OBS _UCLM_OBS
      _LCLM_OBS _FREQ _WEIGHT _ID1 _ID2 _ID3 _ID4 _ID5;
   BeginGraph;
      entrytitle _TITLE " for " _DEPNAME;
      ...
   EndGraph;
end;
```

您可以按如下方式创建 GLM 模板：

```
proc template;
   define statgraph Stat.GLM.Graphics.Fit;
   dynamic _PREDLABEL _CONFLABEL _DEPLABEL _DEPNAME _INDLABEL
      _SHORTIDLABEL _OBSNUM Y _XVAR _UCL _LCL _UCLM _LCLM _TITLE
      _Y_OBS _XVAR_OBS _PREDICTED _UCL_OBS _LCL_OBS _UCLM_OBS
      _LCLM_OBS _FREQ _WEIGHT _ID1 _ID2 _ID3 _ID4 _ID5;
   BeginGraph;
      entrytitle _TITLE " for " _DEPNAME;
      .
      .
      .
   EndGraph;
end;
run;
```

以下步骤将 MVAR 和 ENTRYFOOTNOTE 语句添加到模板中，并针对每个 BY 组运行两次 PROC GLM：

```
%macro mygraph;
   proc glm data=_bydata;
      model weight = height;
      ods select fitplot;
%mend;
```

```
%modtmplt (by=sex, data=class, template=Stat.GLM.Graphics.Fit)
```

结果显示在图 4.19 和图 4.20 中。ModTmplt 宏要求您提供一个名为 MyGraph 的 SAS 宏，其中包含需要运行的 SAS 过程。请注意，BY 和 RUN 语句 _未_ 在 MyGraph 宏中指定。ModTmplt 宏会构建并提供它们。还请注意，您必须在 MyGraph 宏的过程调用中使用 DATA= BYDATA 选项（数据集名称以两个下划线开头），并在 ModTmplt 宏的 DATA= 选项中指定实际输入数据集。ModTmplt 宏一次使用一个 BY 组的信息构建 _BYDATA 数据集。如果有多个 BY 变量，请在 BY= 选项中指定其他 BY 变量。如果有更多 BY 组，则无需更改任何内容。

您可以按如下方式在标题而不是脚注中显示 BY 组信息：

```
%modtmplt (by=sex, data=class, statement=entrytitle,
   template=Stat.GLM.Graphics.Fit)
```

此步骤的结果未显示。此步骤添加带有 BY 信息的第二行标题。还有其他宏选项可用。有关更多信息和选项，请参见 Kuhfeld (2009)。该宏在脚注而不是标题中显示 BY 行，因为大多数图表已经有标题，而很少有脚注。与在标题中相比，BY 行在脚注中不那么突兀。

## 4.10 参考文献

Kuhfeld, W. F. (2009), “在 SAS 9.2 中修改 ODS 统计图形模板,” http://support.sas.com/rnd/app/papers/modtmplt.pdf.

## 附录 A

### ODS 图形简介

### 目录

| 节 | 描述 | 页码 |
|---|---|---|
| A.1 | ODS 目标 | 188 |
| A.2 | 访问单个图形 | 188 |
| A.3 | 指定图形的大小和分辨率 | 189 |
| A.4 | PLOTS= 选项 | 189 |
| A.5 | 在 SAS 窗口环境中查看图形 | 191 |
| A.6 | 确定图形名称和标签 | 191 |
| A.7 | 默认模板存储和 ODS 路径 | 191 |
| A.8 | 修改图形 | 193 |
| A.9 | 数据对象 | 194 |
| A.10 | 推荐阅读 | 194 |

通过指定以下语句调用 ODS 图形：

```
ods graphics on;
```

ODS 图形对所有过程步骤保持有效，直到您使用以下语句将其关闭：

```
ods graphics off;
```

一旦调用了 ODS 图形，使用过程创建图形输出就像创建表格输出一样简单。您可以按如下方式控制输出：

- ODS 目标语句（例如 ODS HTML 或 ODS RTF）指定图形显示位置。
- ODS SELECT 和 ODS EXCLUDE 语句从输出中选择和排除图形。
- ODS OUTPUT 语句从用于创建图的数据对象创建 SAS 数据集。
- 过程选项指定要创建哪些图。对于每个过程，这些选项在过程章节的语法部分中有说明。通常，您使用 PLOTS= 选项来控制所有图。可用图在 ODS 图形部分中列出，该部分位于每个过程章节的详细信息部分中。许多图默认生成。
- ODS 样式控制所有图和表的一般外观和一致性。
- ODS 模板控制每个图的布局和细节。

### A.1 ODS 目标

ODS 可以将图形和表发送到多个不同的目标，包括 RTF（富文本格式）、HTML（超文本标记语言）、LISTING（SAS LISTING 目标）、DOCUMENT（ODS 文档）和 PDF（可移植文档格式）。您使用 ODS 语句打开目标，如以下示例所示：

```
ods html body='b.htm';
ods rtf;
ods listing;
ods document name=MyDoc(write);
ods pdf file='contour.pdf';
```

您可以单独关闭目标或一次性全部关闭，如以下示例所示：

```
ods html close;
ods rtf close;
ods listing close;
ods document close;
ods pdf close;
ods _all_ close;
```

对于大多数 ODS 目标（例如 HTML、RTF 和 PDF），图形和表在输出中集成，您使用适当的查看器（例如用于 HTML 的 Web 浏览器）查看输出。但是，默认的 LISTING 目标不同。如果在 SAS 窗口环境中使用 LISTING 目标，您可以通过单击结果窗口中的图标来单独查看图形。此操作会调用主机相关的图形查看器（例如 Windows 上的 Microsoft Photo Editor）。使用 ODS 图形生成的图形不会与图窗口中的传统图形一起显示。

如果在 SAS 窗口环境中并且您更喜欢查看集成输出，则应指定 HTML 或 RTF 等目标。同时，您可以通过关闭 LISTING 目标来防止输出窗口出现，如以下语句所示：

```
ods listing close;
ods html;
```

每个打开的目标都会创建一个图。打开新目标时，应关闭不需要的所有目标。关闭目标可以使作业运行得更快且占用资源更少，因为生成的图更少。

### A.2 访问单个图形

如果您正在撰写论文或创建演示文稿，则需要单独访问图形。根据 ODS 目标，有多种方法可以做到这一点。三种特别有用的方法如下：

- 如果您正在查看 RTF 输出，可以直接从查看器中将图形复制并粘贴到 Microsoft Word 文档或 Microsoft PowerPoint 幻灯片中。

