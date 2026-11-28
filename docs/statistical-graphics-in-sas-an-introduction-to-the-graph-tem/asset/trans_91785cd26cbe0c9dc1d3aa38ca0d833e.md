

searches Sasuser.Templat for templates, and then it searches Sashelp.Tmplmst if it does not find the requested template in Sasuser.Templat. You can see the list of template stores by submitting the following statement:

```
ods path show;
```

Here are the results:

Current ODS PATH list is:

- 1. SASUSER.TEMPLAT (UPDATE)
- 2. SASHELP.TMPLMLST (READ)

With this default path, SAS always finds the templates that it provides in Sashelp.Tmplmst unless you stored a modified template in Sasuser.Templat. In that case, it finds and uses your modified template in Sasuser.Templat. To see a list of all of the templates that you have modified, submit the following statements:

```
proc template;
   list / store=sasuser.templat;
run;
```

You can delete any template that you modified (so that ODS finds the default template that SAS supplied) by specifying it on a DELETE statement, as in the following example:

```
proc template;
   delete Stat.REG.Graphics.ResidualPlot;
run;
```

ODS never deletes the template in Sashelp.Tmplmst, so you can safely run the preceding step, even if the template you specify does not exist in Sasuser.Templat. You can run the following step to delete the entire Sasuser.Templat template store of customized templates so that ODS uses only the SAS supplied templates:

```
ods path sashelp.tmplmst (read);
proc datasets library=sasuser;
   delete template(memtype=itemstor);
run;
ods path reset;
```

You can restore the default template path in either of the following equivalent ways:

```
ods path sasuser.templat (update) sashelp.tmplmst (read);
ods path reset;
```

It is good practice to delete templates that you have customized when you are done with them, so that they are not unexpectedly used later.

You can modify the path and insert a Work item store in front of the default path in either of the following equivalent ways:

```
ods path work.template(update) sasuser.template(update) sashelp.tmplmst (read) ;
ods path (prepend) work.template(update) ;
```

You can see the list of template item stores by submitting the following statement:

```
ods path show;
```

The results are as follows:

```
Current ODS PATH list is :
```

- 1. WORK.TEMPLATE (UPDATE)
- 2. SASUSER.TEMPLATE (UPDATE)
- 3. SASHELP.TMPLMST (READ)

With this path, any template that you submit is stored in Work.Template, which is deleted at the end of your SAS session.

The following statements illustrate how you can specify a permanent item store for your use and for the use of others:

```
libname mytpl 'C:\MyTemplatelibrary';
ods path (prepend) mytpl.template(update) ;
```

Now, when you run PROC TEMPLATE, SAS creates an item store in the directory you specified in the LIBNAME statement.

## A.8 修改您的图表

虽然 ODS Graphics 旨在自动创建高质量的统计图表，但偶尔您可能需要修改图表。有两种修改方式，具体取决于您想要的更改是取决于数据且即时的（针对您为论文或演示文稿准备的特定图表），还是持久的（每次运行过程时都应用于图表）。您可以使用 ODS Graphics Editor 进行即时的临时更改，它提供点击式界面。您可以通过修改特定图表的 ODS 图表模板来进行持久更改。图表模板是用图形模板语言（GTL）编写的程序，用于指定图表的布局和详细信息。

您可以使用 ODS Graphics Editor 自定义标题和标签、注释数据点、添加文本以及更改图表元素的属性。修改图表后，您可以将其保存为 PNG 图像文件或 SGE 文件，SGE 文件会保留编辑上下文。您可以使用 ODS Graphics Editor 打开 SGE 文件并恢复编辑。

在 SAS 窗口环境中，您可以调用 ODS Graphics Editor，前提是 LISTING 目标已打开，并且您已启用 ODS Graphics 以创建可编辑的图表。

## A.9 数据对象

图表由数据组件（或数据对象）、图表模板和样式模板构成。过程提供一张用于绘图的数据值和统计结果表。数据对象和模板共同构成一个输出对象，ODS 在一个或多个输出目标中显示该对象。您可以使用 ODS OUTPUT 语句从底层数据对象创建 SAS 数据集。您可以使用 PROC PRINT 和 PROC CONTENTS 显示数据集及其变量，以了解数据对象及其行和列。

## A.10 推荐阅读

有关 ODS、ODS Graphics、GTL 和 SAS/STAT 软件的更多信息，可在 Web 上查阅：

- http://support.sas.com/documentation/
- http://support.sas.com/documentation/onlinedoc/base/index.html
- http://support.sas.com/documentation/onlinedoc/graph/index.html
- http://support.sas.com/documentation/onlinedoc/stat/index.html

要了解有关 ODS 的更多信息，请参见“使用输出传递系统”(*_SAS/STAT 用户指南_*)。

要了解有关 ODS Graphics 的更多信息，请参见“使用 ODS 进行统计图形”(*_SAS/STAT 用户指南_*)。

要了解 ODS Graphics 的入门信息，请参见文档部分“ODS 统计图形入门”(*_SAS/STAT 用户指南_*)。

要查看完整的 ODS 文档，请参见 *_SAS 输出传递系统：用户指南_*。

要查看完整的 GTL 文档，请参见 *_SAS/GRAPH：图形模板语言用户指南_* 和 *_SAS/GRAPH 模板语言参考_*。

要查看有关图形编辑器的完整文档，请参见 *_SAS/GRAPH：ODS 图形编辑器用户指南_*。

要了解有关统计图形过程的信息，请参见 *_SAS/GRAPH：统计图形过程指南_*。

## 附录 B

### 了解 GTL 的一些技巧和技术

图形模板语言提供了一种强大且通用的语法来创建图表。但是，如果您是经验丰富的 SAS 程序员，您会发现，您在 SAS 其他部分中培养并派上用场的一些习惯和见解，可能不会如您预期的那样顺利迁移到 GTL。理解这一点将在您以后编写自己的模板且事情不如预期运行时提供帮助。以下示例说明了这一点。

接下来的步骤使用 PROC TEMPLATE、GTL、SG 过程和 PROC KDE。我们将先对 GTL 进行最简要的概述。大部分 GTL 和过程语法将在稍后详细说明。目前，无需担心理解完整的语法。关键部分将在需要时解释，其余部分可以稍后再看。以下用 GTL 编写的模板说明了完全功能图表模板的基本组件：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      BeginGraph;
         Layout Overlay;
            ScatterPlot x=X y=Y;
         EndLayout;
      EndGraph;
   end;
run;
```

PROC TEMPLATE 中的图表模板定义以 DEFINE STATGRAPH 语句开始，以 END 语句结束。每个图表模板中都嵌入了 BEGINGRAPH/ENDGRAPH 块，而该块中嵌入了一个或多个 LAYOUT 块。每个布局包含一个或多个用于创建图表的语句。BEGINGRAPH/ENDGRAPH 块还可以包含条目标题和条目脚注。

现在，为了更好地理解 GTL 与其他 SAS 语法之间的差异，请考虑指定不存在变量的以下步骤：

```
proc print data=sashelp.class;
   var MyMadeUpVariable;
run;
```

运行此步骤时，SAS 会生成以下错误消息：

```
ERROR: Variable MYMADEUPVARIABLE not found.
```

另请考虑以下步骤，它们也指定不存在的变量（或者更准确地说，是底层表或“数据对象”中不存在的列）：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      BeginGraph;
         layout Overlay;
            ScatterPlot x=X y=Y;
            SeriesPlot x=MyMadeUpVariable y=Y;
         EndLayout;
      EndGraph;
   end;
run;

proc kde data=sashelp.class;
   bivar height weight / plots=scatter;
run;
```

PROC KDE 是一种 SAS/STAT 过程，用于执行核密度估计，并还会生成两个名为 X 和 Y 的数据对象列的散点图，这两个列是从输入数据中创建的。它使用模板 Stat.KDE.Graphics.ScatterPlot。SAS 提供的模板中添加了 SERIESPLOT 语句。系列图的模板定义指定了一个名为 MyMadeUpVariable 的不存在的列。不会生成任何错误消息。首先，在 PROC TEMPLATE 运行时无法发出错误，因为 PROC TEMPLATE 无法查看数据对象来了解 x、y 和 MyMadeUpVariable 是否存在。其次，PROC KDE 或 ODS Graphics 不会发出错误。这是出于设计考虑。不会发出错误，是因为此模板没有问题。模板指定不存在的值是完全合法的（另一个示例见第 178 页）。发生这种情况时，图表的该部分会直接丢弃，而不会显示注释、错误或警告。模板语言旨在实现最大灵活性和通用性。此模板可用于创建散点图（当 x 和 y 都存在时）、系列图（当 MyMadeUpVariable 和 y 存在时）或两者（当 x、MyMadeUpVariable 和 y 都存在时）。不需要条件逻辑；一切都会自动发生，并且是出于设计考虑。但是，也有一个缺点。当您拼写错误名称时，可能无法获得帮助您找出问题所在的消息，因为就 SAS、ODS 和 GTL 而言，一切都没有出错。

GTL 以这种方式工作很重要。SAS 过程对每组输入数据（无论合理还是不合理）都使用图表模板。如果模板需要额外的语句和逻辑来处理每个不合理的数据集或选项组合，那么它会复杂得多。相反，不存在的变量、全为缺失值或以其他方式无效的变量会被丢弃，会生成一个合理的图表，并且过程会安静地运行，而不会显示关于发生了什么的令人困惑的消息。GTL 工作正确，并且工作合理，但当您出错时，它可能不会按您预期的方式工作。

