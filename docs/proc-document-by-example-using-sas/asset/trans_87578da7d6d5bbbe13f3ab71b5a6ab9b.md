

- 开始
- 打开 PDF 目标
- 打开 HTML 目标
- 提供其他信息，例如输出文件名
- 运行 MEANS 过程
- 关闭目标
- PROC MEANS 输出
- 缓冲区
- 关闭 PDF 或 HTML 目标
- 将缓冲区内容转换为 PDF 文件

![](img/5e72b5a251c4c39180ac865deb58499c_54_0.png)

- 将缓冲区内容转换为 HTML 文件

![](img/5e72b5a251c4c39180ac865deb58499c_54_1.png)

## 带有 DOCUMENT 目标的 ODS

ODS DOCUMENT 目标将图 2.1 中的流程一分为二。既然您了解目标负责获取 SAS 输出并将其转换为外部格式，那么了解文档的工作原理就不难了。

当输出发送到 ODS DOCUMENT 目标时，第一部分的工作方式与图 2.1 所示相同。ODS 仍然会汇总生成输出所需的信息，但不是运行转换过程，而是将预格式化的输出作为项存储区存储。请参见图 2.2，其中项存储区表示为文件柜。

与其他目标不同，其他目标每次向其发送输出时都会生成一个新文件，而此目标允许您在多个程序过程中继续将输出累积添加到同一文档中。DOCUMENT 目标是唯一具有此属性的目标。虽然所有目标在关闭之前都会累积输出，但只有 DOCUMENT 目标在关闭后再次重新打开时仍会继续累积输出。它将新输出追加到已存储的输出中。

在第 3 章“ODS DOCUMENT 语句”中，您将学习如何修改此行为，但此描述是对 DOCUMENT 目标默认行为的正确描述。

从多个程序和不同会话中累积过程输出的功能至关重要。正是这一功能使文档在保持 SAS 过程输出易于查找和重播方面非常有用。

图 2.2: DOCUMENT 目标存储预格式化的 ODS 输出

![](img/5e72b5a251c4c39180ac865deb58499c_56_0.png)

将 SAS 输出以预格式化状态存储在项存储区中后，ODS 现在已准备好将您的输出发送到任何其他目标。

## DOCUMENT 过程的作用

图 2.3 显示了 DOCUMENT 过程的作用。它从图 2.2 结束的地方继续。从项存储区中提取预格式化输出（文件夹）后，DOCUMENT 过程将这些文件直接发送到目标。DOCUMENT 过程不执行任何分析；它只是将过程输出移交给其他目标。

在图 2.1 中由 MEANS 过程扮演的生成 ODS 输出的角色，现在由 DOCUMENT 过程扮演。与图 2.1 类似，当您关闭目标时，目标会将 ODS 输出转换为文件。重播现已完成。

图 2.3: 带有文档的 ODS - 将输出打印到目标

![](img/5e72b5a251c4c39180ac865deb58499c_57_0.png)

您不受最初编写代码时设想的目标限制。一旦将输出存储在文档中，您就可以随时将其重播到所需的任何数量的格式中。

## 使用文档的原因

将存储输出到文档的中间步骤添加进去的好处是它提供的额外灵活性。通过存储 ODS 输出以供以后重播，您可以采用“现在保存一切，稍后再担心实际输出生成细节”的理念。这种方法将使您快速上手 ODS。现在将输出存储在文档中，您以后找到适合工作的正确格式时，随时可以回来重播。使用文档，您可以尝试不同的目标、格式和样式，直到找到适合您的那个。此外，您可以根据需要多次执行此操作，而无需运行原始分析。您的输出将在那里等着您。

## 命名 ODS 输出

要开始与 SAS 交流您创建的文档，您需要了解 SAS 过程输出在文档中存储方式的一些细节。特别是，您需要知道 ODS 如何命名此输出。这一点很重要，因为此 ODS 命名约定与输出将在文档中存储的位置之间存在直接对应关系。

由 SAS 过程创建并发送到 ODS 目标的每个输出元素都必须命名。每个输出对象都会获得一个 ODS 路径。输出元素是指表格、图表、交叉表、方程式和报告。本书将这些对象称为输出对象。

此路径由用句点分隔的多个组件组成。组件的数量取决于运行过程时选择的选项。表 2.1 显示了 ODS 路径的几个示例。

表 2.1: ODS 路径示例

| 路径 |
| --- |
| Univariate.ByGroup2.Height.QQPlot.QQPlot |
| Freq.Table1.CrossTabFreqs |
| Tabulate.Report.Table |
| Sgpanel.sgpanel |

要了解 ODS 为您的输出分配的路径名，您必须首先了解如何在 ODS 生成输出时找到输出的完整 ODS 名称。为此，您使用 ODS TRACE 语句。

## ODS TRACE 语句

ODS TRACE 语句在 ODS 每次生成输出对象时，将有关该对象的所有相关信息显示到日志（或清单）中。

以下是 ODS TRACE 语句的语法：

```
ODS TRACE [ON|OFF] [/ [LABEL|EXCLUDE|LISTING] ] ;
```

以下是每个选项的描述：

- LABEL：除了更简洁的 ODS 名称外，还显示完整的标签路径。
- EXCLUDE：除了显示发送到目标的输出外，还显示使用 ODS EXCLUDE 语句排除的输出的条目。本章后面将介绍此内容。
- LISTING：将 ODS TRACE 输出发送到 LISTING 目标以及日志。

程序 2.2 展示了使用 ODS TRACE 跟踪 UNIVARIATE 过程输出的示例。

### 程序 2.2: 演示 ODS TRACE 语句

```
ods trace on / label;
ods html file="Program 2.2.html" style=minimal;
proc univariate data=class;
   var height age /histogram;
   qqplot age;
run;
ods html close;
ods trace off;
```

声明目标时，除了提供输出文件外，还可以提供 ODS STYLE。此程序使用 minimal 样式创建 HTML 文件。该样式由 SAS 提供，以黑白方式打印输出，装饰最少。当前可用的 ODS 样式列表出现在附录中。有关样式及其用法的更多信息，请参阅 Output Delivery System: The Basics and Beyond。

输出 2.1 显示了程序生成的某些表格的跟踪输出。跟踪输出与其对应的 HTML 输出并列显示。程序 2.2 的完整输出包含 17 个单独的输出对象，以这种方式说明太多了。

让我们详细查看跟踪输出的各个部分。如前所述，路径包含描述发送到目标的每个输出对象所需的所有信息。路径的最右侧组件是对象的 ODS 名称，它也列为跟踪输出的第一行。您将在创建 SELECT 和 EXCLUDE 列表时使用 ODS 名称，本章后面将介绍此内容。

首先显示的对象名为 moments。第二个名为 basicmeasures。接下来的三个对象，在您的输出中将显示为 TestsForLocation、Quantiles 和 ExtremeObs。为了节省空间，它们未在输出 2.1 中显示。路径名的最左侧是过程名称，在此示例中为 UNIVARIATE。

最后，在过程名称和 ODS 名称之间可能还有其他级别。此类级别的数量将取决于过程调用中的 BY 组、VAR 语句和其他语句。

## 输出 2.1: 带有每个输出跟踪的 SAS 过程输出

| 跟踪 |
| --- |
| 已添加输出： |
| 名称：Moments |
| 标签：Moments |
| 模板：base.univariate.Moments |
| 路径：The UNIVARIATE.Weight.Moments |
| 标签路径：'The UNIVARIATE Procedure'.'Weight'.'Moments' |

| 输出 |
| --- |
| The UNIVARIATE 过程 变量：Weight |
| Moments |
| N | 19 | 权重总和 | 19 |
| 均值 | 100.026316 | 观测值总和 | 1900.5 |
| 标准差 | 22.7739335 | 方差 | 518.652047 |
| 偏度 | 0.18335097 | 峰度 | 0.68336484 |
| 未校正 SS | 199435.75 | 校正 SS | 9335.73684 |
| 变异系数 | 22.7679419 | 均值标准误 | 5.22469867 |

| 已添加输出： |
| --- |
| 名称：BasicMeasures |
| 标签：位置和变异性的基本措施 |
| 模板：base.univariate.Measures |
| 路径：The UNIVARIATE.Weight.BasicMeasures |
| 标签路径：'The UNIVARIATE Procedure'.'Weight'.'Basic Measures of Location and Variability' |

| The SAS System The UNIVARIATE 过程 变量：Weight |
| --- |
| 基本统计措施 |
| 位置 | 变异性 |
| Mean 100.0263 | 标准差 22.77393 |
| Median 99.5000 | 方差 518.65205 |
| Mode 84.0000 | 范围 99.50000 |
| | 四分位距 28.50000 |
| 注：显示的众数是 4 个众数中最小的，计数为 2。 |

为了节省空间，跳过了几个输出对象

（续）

| 已添加输出： |
| --- |
| 名称：QQPlot |
| 标签：Q-Q 图 |
| 模板：base.univariate.Plot.QQPlot |
| 路径：The UNIVARIATE.Weight.QQPlot.DPPlot |
| 标签路径：'The UNIVARIATE Procedure'.'Weight'.'Q-Q Plot 1'.'Panel 1' |

![](img/5e72b5a251c4c39180ac865deb58499c_61_0.png)

