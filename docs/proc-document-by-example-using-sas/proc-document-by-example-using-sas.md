# SAS PROC DOCUMENT 示例







献给我的家人和 Scott Hecht，
他们不懈的支持使
本书得以出版。


## 通过 SAS 图书加速您的 SAS 知识

## 关于本书

## 目的

本书的目的是让 SAS 从业人员了解那些能让管理 SAS 输出更加轻松的功能。DOCUMENT 过程已是 Output Delivery System 的一部分相当长一段时间了，虽然并不困难，但需要得到更广泛的宣传。PROC DOCUMENT 是所有级别的 SAS 程序员都应利用的基本工具。本书旨在向您展示如何快速入门，并在需要时学习更高级的功能。

## 本书适合您吗？

如果您创建 SAS 输出，并希望有机会重新呈现它或将其与其他 SAS 输出重新组合，而无需重新运行创建该输出的原始分析代码，那么本书适合您。

## 先决条件

本书假设您通过代码访问 SAS 系统，并且熟悉 DATA 步骤编程。它还假设您具有 Output Delivery System (ODS) 的基本经验，至少知道如何将 SAS 过程输出发送到 ODS 目标。本书定义了有效使用 DOCUMENT 过程所需的 ODS 技术方面。第 4 章中关于 WHERE= 选项的内容与 WHERE= 数据集选项进行了类比。熟悉该内容也会有所帮助。本书引用了几个 SAS/STAT 过程，但仅用于演示各种 SAS 过程输出。了解它们的作用对于理解 PROC DOCUMENT 的讨论并不关键。

## 本书范围

演示了 SAS 9.3 中的所有 DOCUMENT 过程语句，以及理解和应用示例所需的 ODS 必要术语和概念。

## 本书使用的输出和图形

本书使用的输出来自 PDF 和 HTML 目标。这些是标准 ODS 的一部分。图形输出由 ODS Statistical Graphics 生成，包括 SGPLOT 和 SGPANEL 过程。

## 作者页面

您可以在 support.sas.com/tuchman 访问本书的作者页面。有关与本书相关的功能，请查找本书的封面图像。封面图像下方的链接将带您前往免费章节、示例代码和数据、评论、更新等。

## 示例代码和数据

本书使用两个 ODS 文档作为示例的来源。您可以仅使用本书中的代码以及作为 SASHELP 库一部分随 SAS 提供的数据集来构建这些文档。用于构建示例文档的 ODS DOCUMENT 语句也存储在单独的部分中。这应该使重建任一文档以开始特定章节时应具有的状态变得更加容易。

您可以通过链接到其作者页面 support.sas.com/tuchman 来访问本书包含的示例代码和数据。

有关提供示例代码和数据的所有图书的字母列表，请参见 support.sas.com/bookcode。选择标题以显示图书的示例代码。

如果无法通过网站访问代码，请发送电子邮件至 saspress@sas.com。

## 其他资源

SAS 提供丰富的资源，帮助您提升 SAS 技能，探索并充分发挥 SAS 软件的强大功能。无论您身处专业还是学术环境，我们都有学习产品可帮助您最大限度地利用 SAS 投资。

| 图书商店 | support.sas.com/publishing/ |
| 培训 | support.sas.com/training/ |
| 认证 | support.sas.com/certify/ |
| 高等教育资源 | support.sas.com/learn/ |
| SAS OnDemand for Academics | support.sas.com/ondemand/ |
| 知识库 | support.sas.com/resources/ |
| 支持 | support.sas.com/techsup/ |
| 学习中心 | support.sas.com/learn/ |
| 社区 | support.sas.com/community/ |
| SAS 论坛 | communities.sas.com/index.jspa |
| 用户社区 Wiki | www.sascommunity.org/wiki/Main_Page |

## 评论或问题

如果您对本书有任何评论或问题，可以通过以下方式联系作者：

邮寄：SAS Institute Inc.
SAS Press
收件人：Michael Tuchman
SAS Campus Drive
Cary, NC 27513

电子邮件：saspress@sas.com

传真：(919) 677-4444

请在通信中注明本书的标题。

## SAS 图书报告

通过订阅 SAS 图书报告月度电子通讯，接收有关所有新 SAS 出版物的最新信息。请访问 support.sas.com/subscribe。

## 关于作者

![](img/5e72b5a251c4c39180ac865deb58499c_24_0.png)

Michael Tuchman 是 Accolade, Inc. 的高级统计学家，该公司是专业健康助理服务的领先提供商。Tuchman 自 1999 年起就是 SAS 用户，他运用自己在 SAS 方面的丰富知识来了解客户如何使用医疗保健，最终使他们能够从医疗保健系统中获得更多价值。在加入 Accolade 之前，他曾在 SDI Health（现属 IMS Health）工作，在那里他挖掘医疗保健数据以发现患者行为模式。在加入 SDI 之前，他在 Aetna 的健康信息学部开发了预测模型。Tuchman 获得了麻省理工学院的学士学位，以及北卡罗来纳大学教堂山分校的数学硕士学位。

有关此作者的更多信息，请访问他的作者页面 support.sas.com/tuchman。在那里，您可以下载免费章节、访问示例代码和数据、阅读最新评论、获取更新等。

## 致谢

我感谢所有为本书的完成付出努力的人。就文本本身而言，许多人对本材料的多个草稿提供了富有洞察力的反馈。PROC DOCUMENT 开发团队的 David Kelley 和 Bari Lawhorn 是关于我应强调文档设施哪些功能的宝贵信息的持续来源。我同样感谢所有 SAS 技术审稿人，他们的评论使本书更加出色，其中包括 Mary Harding、Mike Kalt、Kathryn McLawhorn、Chevelle Parker、Kevin Smith 和 Cynthia Zender。除了提供文学支持外，David 和 Bari 还提供了关于 PROC DOCUMENT 的技术支持。

感谢那些在撰写本书初稿期间提供额外反馈和支持的人。Vicki Boykis 免费对本书的几个早期章节提供了反馈。尽管自审阅这些草稿以来，材料的组织已发生翻天覆地的变化，但她对第 1 章叙事流程的建议依然明显。

有一个人值得特别提及，那就是 Scott Hecht。Scott 担任本书的外部审稿人。除了履行这一职责外，他在我将每一章提交给 SAS Press 之前都进行了审阅。如果仅此而已，我将不胜感激，但当我想要探索新材料或思考撰写技术书籍所带来的组织和逻辑挑战时，他也是我会去咨询的人。我特别感谢他建议我们在第一章中包含快速入门指南。Scott 充当了缪斯、编辑和朋友。每位作者都应该像我一样幸运，身边有这样的人。

关于本书的外观，我想感谢 Caroline Brickley 出色的校对工作以及她对文本提出的众多有益建议，我也期待在未来的作品中应用这些建议。我还想感谢 Candy Farrell 对本书进行格式化并进行所有文本更正。我感谢平面设计师 Jennifer Dilley 和 Marchelina Waugh，他们为文本和封面提供了视觉组织。

如果没有营销团队在传播方面的努力，本书将只是一摞纸。特别是，我感谢 Stacey Hamilton 和 Aimee Rodriguez 协调本书的营销工作，并感谢 Shelley Goodin 关于正确使用社交媒体的指导，这对于当今技术传播的传播至关重要。

新作者不仅要了解观点的最佳呈现方式，还要了解手稿出版的流程。我的开发编辑 John West 向我解释了所有这些内容，并在手稿从草稿形式走向最终提交的过程中不断鼓励我。尽管偶尔会错过截止日期，他也是耐心的典范。我也要感谢 SAS Press 总编辑 Mary Beth Steinbach，她使整个流程顺利进行。我的获稿编辑 Shelley Sessoms 在我提交书籍提案时一直鼓励我且友好。

此外，当然，要给我的家人一个大大的拥抱，感谢他们支持我众多的“地下室周末”。





# 第 1 章：简介和快速入门指南

- ODS 文档是什么？
- ODS 文档之前的生活
- 有了 ODS 文档的生活
- 为什么使用 ODS 文档？
  - 为什么不使用办公软件管理变更？
- 快速入门指南
- 文件位置
- 数据
- 将输出保存到 ODS 文档
- 重播输出
- 子集输出
- 管理输出
- 更改标题和脚注
- 使用文件夹
- 删除和覆盖文档内容
- 尚未涵盖的内容
- 摘要

## ODS 文档是什么？

ODS 代表输出传递系统（Output Delivery System），是一种用于生成多种格式 SAS 输出的系统，例如 HTML、PDF、XML、LaTeX 以及许多其他格式。

ODS 文档连同 DOCUMENT 过程，构成了一种设施，使您能够存储 ODS 输出并在以后重新打印。本章的目的是向您展示这种能力为何如此强大。

要了解使用 DOCUMENT 过程有多么容易，请查看本章快速入门指南中的示例。

无需重新运行 SAS 代码即可重现输出的能力是文档设施的核心。要了解为什么这很有用，请考虑以下两个场景。

## ODS 文档之前的生活

假设您的老板想要上周结果的摘要，用于公司内联网站点，并希望使用公司的样式标准进行显示。要重现此输出，您尝试查找用于创建原始结果的分析数据集。您可能需要在许多同名数据集中搜索，才能找到正确的那个。然后，您需要查找创建已发布结果的代码版本。您希望这是您代码的最新版本，但可能不是。虽然您可以重新运行该过程，但您担心花费宝贵的时间重复现有工作。

您的老板来到您的隔间，询问您是否准备好了。“再等几分钟，”您怯生生地回答，希望自己早点准备好。

## 有了 ODS 文档的生活

现在，想象一下这个场景：当您最初运行 SAS 程序时，您有先见之明，将所有过程和图形输出保存到 ODS 文档中。您这样做是因为知道您可能需要在未来访问相同的输出，而无需重新运行 SAS 程序。毕竟，更改表格中的格式或对图形外观进行一些更改，不会改变任何底层数据；这纯粹是外观上的更改。

回到故事线，现在当您的老板要求您以不同格式提供之前的结果时，您可以直接前往您的 ODS 文档。使用 ODS HTML 目标，将 CSSSTYLE= 选项设置为最新的公司样式表，您调用 DOCUMENT 过程。无论您的原始结果是两周前还是两年前生成的，您都可以重新创建所有原始结果。此外，ODS 文档中的输出对象可以加上标签和日期，因此您知道自己拥有正确的输出，无需猜测。

您的老板来到您的隔间，看到屏幕上已经显示了所需的结果。您脸上有笑容，您老板的脸上也有笑容，每个人都幸福地生活在一起。

## 为什么使用 ODS 文档？

随着项目的增长，ODS 文档设施为您提供了一种方法，可以方便地将 SAS 过程输出、图形和数据集全部存储在一个位置，即 ODS 文档中。

如第二个场景所示，以下是您可以使用 ODS 文档设施做的一些事情：

- 以与最初存储时不同的顺序重播输出
- 按日期、描述或输出类型搜索和筛选 ODS 文档
- 立即将这些结果转换为专业样式的 ODS 输出
- 为您的输出添加注释
- 更改标题、脚注，并创建额外的注释性评论

当然，所有这一切都完成了——伴随着即将熟悉的重复语句——无需重新运行生成输出的原始代码。

当您希望向外部客户、供应商、第三方等提供输出，并且他们必须确信您的结果以最初生成时的状态存储在文档中时，ODS 文档设施是一个绝佳的工具。这对于金融和制药行业的审计或监管提交尤其重要。

## 为什么不使用办公软件管理变更？

您也可以通过将 SAS 输出剪切并粘贴到商业办公软件（例如 Microsoft Office 或 Open Office）来管理输出。如果您选择使用第三方软件操作输出以修改结果的外观，您可能会在交付的工作与 SAS 输出之间创建版本控制问题。但是，如果您使用 ODS 文档设施，您可以为输出加上日期和标签，跟踪多个版本，并搜索满足特定条件的输出，所有这些都在熟悉的 SAS 环境中完成。

## 快速入门指南

到现在为止，您应该已经相信了 DOCUMENT 过程的价值，并准备好开始使用它。以下一系列示例向您展示了如何开始使用 ODS 文档设施。您将学习如何创建文档、重播文档，以及创建目录并自定义输出在文档中出现的顺序。

试图用几个精心挑选的示例来涵盖大量内容，必然会带来一些限制。为了保持讨论简短，一些规则例外和一些细微差别被推迟到相应章节。

## 文件位置

由于各个文件系统不同，本快速入门指南中的文件名在文件路径中不包含目录名。为了使文件更容易找到，请将文件保存到您自己选择的目录中，并将此目录包含在文件路径中。您将在快速入门示例中看到这样的写法：

```
...file "cars.html"
```

当您看到此内容时，请改为写：

```
file "your-favorite-path-for-saving-files/cars.html";
```

此外，您还应该定义一个名为 MYLIB 的永久库来存储您的 ODS 文档，并确保此定义在会话之间保持。

## 数据

使用的数据集是 SASHELP.CARS，排除包含 TYPE='Hybrid' 的三个观测值。

程序 1.1：设置数据

```
libname mylib "mylib-library-directory-name";
proc sort data=sashelp.cars out=WORK.cars;
/* nothing against Hybrids, I promise! */
where upcase(type) ne 'HYBRID';
by origin type;
run;
```

## 将输出保存到 ODS 文档

保存文档就像在代码之前放置 ODS DOCUMENT NAME= 语句，并在末尾放置 ODS DOCUMENT CLOSE 语句一样简单。NAME= 后面的参数是您计划保存输出的文档的名称。您必须始终提供此参数。

程序 1.2 假设不存在名为 mylib.quickstart 的文档。如果存在，请更改 MYLIB 库的定义，以免覆盖或弄乱任何现有工作。

程序 1.2 中的 ODS DOCUMENT 语句是打开 ODS 目标的示例。ODS 目标通常接收输出，并以特定文件格式生成该输出的一个版本。然后，此格式由另一个应用程序（例如 Web 浏览器、PDF 阅读器、字处理器或其他能够读取输出文件的程序）显示。但是，当您将输出发送到 ODS 文档时，文档不会显示，而是保存在称为 SAS 项存储的特殊文件中。您不是使用第三方应用程序读取输出文件，而是使用 DOCUMENT 过程读取它。

程序 1.2：将输出保存到 ODS 文档

```
ods document name=mylib.quickstart;
proc contents data=cars;
run;
proc univariate data=cars;
by origin type;
run;
proc means nmiss mean max min data=cars;
class origin type;
run;
ods document close;
```

如果您想将其他输出发送到文档，请使用与程序 1.3 中所示相同的技术运行另一块代码。新输出将放在末尾，在现有输出之后。

程序 1.3：将其他输出添加到 ODS 文档

```
ods document name=mylib.quickstart;
proc freq data=sasuser.cars;
table origin * type / list;
run;
ods document close;
```

请注意，此程序将 FREQ 过程的输出添加到文档的末尾。如果您想将其添加到文档的开头怎么办？您可以使用 MOVE TO 语句将文件夹移动到文档中的任何位置，这将在第 6 章“管理文件夹”中讨论。

此时，您应该有一个包含 CONTENTS、UNIVARIATE 和 FREQ 过程输出的文档。下一步是使用 DOCUMENT 过程将输出发送到另一个目标。这称为重播。





## 重播输出

程序 1.4 是 PROC DOCUMENT 用法中最简洁且最实用的示例。DOCUMENT 过程实际上归结为以下基本语法：

```
proc document name=replay;run; quit;
```

其余部分只是细节。在本节中，请记住，所有对 DOCUMENT 过程的调用都必须包含 NAME= 参数。

## 请记住使用 RUN 语句！

在开始之前，还应提出使用 DOCUMENT 过程的另一个重要方面：RUN 语句非常重要。此外，与其他交互式过程（如 SQL 过程和 REG 过程）一样，DOCUMENT 过程必须由 QUIT 语句终止。

```
Program 1.4: Replaying the Output to the HTML Destination
ods html file="program_1_4.html";
proc document name=myLib.quickstart;
replay;
run;
quit;
ods html close;
```

输出显示为输出 1.1。一旦输出保存到文档中，您可以随意打印任意次，采用任意形式。

## 输出 1.1: 将输出重播为 HTML

![](img/5e72b5a251c4c39180ac865deb58499c_36_0.png)

程序 1.5 将与程序 1.4 相同的输出发送到 PDF 文件。

```
Program 1.5: Replaying the Output to a PDF File
ods pdf file="program1_5.pdf";
proc document name=mylib.quickstart;
replay;
run;
quit;
ods pdf close;
```

输出 1.2 显示相同的输出，但为 PDF 格式。请注意，您不必重新运行原始代码（程序 1.1）即可以不同文件格式创建此相同输出的演示文稿。

## 输出 1.2: PDF 输出摘录

UNIVARIATE 过程
变量: MSRP
原产地=亚洲 类型=SUV

| | 矩 | | |
|---|---|---|---|
| N | 25 | 权重和 | 25 |
| 均值 | 29569 | 观测值和 | 739225 |
| 标准差 | 11842.546 | 方差 | 14024595 |
| 偏度 | 1.51941545 | 峰度 | 2.366336 |
| 未校正 SS | 25224E10 | 校正 SS | 3365901476 |
| 变异系数 | 40.050546 | 均值标准误 | 2368.50919 |

基本统计量

| 位置 | | 变异性 | |
|---|---|---|---|
| 均值 | 29569.00 | 标准差 | 11843 |
| 中位数 | 27566.00 | 方差 | 140245895 |
| 众数 | | 极差 | 47637 |
| | | 四分位距 | 13391 |

位置检验: Mu0=0

| 检验 | 统计量 | | p 值 |
|---|---|---|---|
| Student's t | t | 12.4922 | Pr > \|t\| <.0001 |
| 符号检验 | M | 12.5 | Pr >= \|M\| <.0001 |
| 符号秩 S | S | 162.5 | Pr >= \|S\| <.0001 |

您还可以以不同的样式重播输出，如程序 1.6 所示。随 SAS 9.3 提供的样式完整列表载于附录。您也可以编写自己的样式，它们将与 REPLAY 语句配合使用，但编写自定义样式超出了本书的范围。

## 程序 1.6: 以不同的样式重播输出

```
ods html file="fancy.html" style=rsvp;
proc document name=mylib.quickstart;
replay;
run;
quit;
```

除了使用不同字体和不同背景颜色外，这与程序 1.5 的输出相同，因此未予插图。将相同输出打印到不同目标和不同样式正是 DOCUMENT 过程的存在理由。

## 输出子集

能够以不同格式重播输出非常强大，但即使是中型项目的输出量也可能变得非常大。您需要一种只重播所需内容的方法。程序 1.7 演示了如何仅重播 UNIVARIATE 过程的输出。

程序 1.8 演示了简单版本的 WHERE= 子句，用于从演示中排除输出。WHERE= 子句在第 4 章“使用 DOCUMENT 过程列出文档”以及第 5 章“REPLAY 语句”中有更详细的介绍。

输出由每个 SAS 过程存储在文档中。每个过程都存储在以过程命名的文件夹中。如果每个过程对应一个文件夹，每个文件夹对应一个名称，您可能会想知道是否可以在同一文档中拥有多个同名过程文件夹。SAS 将通过自动序列编号系统为您将它们分开。univariate 后面的字符 #1 指的是第一个名为 univariate 的文件夹。在此例中，它是唯一的。如果有更多，您将这些输出称为 univariate/2、univariate/3，依此类推。

```
Program 1.7: Restricting the Replay to Include Only UNIVARIATE Procedure Output
ods html file="program_1.7.html" style=statdoc;
proc document name=myLib.quickstart;
replay univariate/1;
run;
quit;
ods html close;
```

您不仅可以将输出限制为特定过程，还可以从输出中删除特定表格。在程序 1.8 中，文档重播中未显示极端观测值表格。它们被排除是因为，尽管对 SAS 程序员有用，但在向客户展示的报告中可能并不有用。

输出子集是通过 WHERE= 选项完成的，其工作方式与 DATA 步中的 WHERE= 选项相同。从 DOCUMENT 过程子集输出的几种方法之一是使用特殊文档变量。本快速入门指南将讨论其中一个变量。您可以根据 _labelpath_（众多特殊文档变量之一）的值搜索文档。这些特殊变量在第 4 章中介绍。字符 ?^ 表示不包含。

```
Program 1.8: Excluding Extreme Observation Output
ods html file="program_1.8.html" style=statdoc;
proc document name=myLib.quickstart;
replay univariate(where=(_labelpath_ ?^ 'Extreme Observations'));
run;
quit;
ods html close;
```

程序 1.8 的输出与输出 1.7 相同，只是不存在极端观测值表格。如果您使用 BY 组变量创建了输出，也可以使用这些变量对输出进行子集，如程序 1.9 所示。BY 组变量不需要下划线，因为它们是普通数据集变量。

```
Program 1.9: Replaying Output Using BY-Group Variables
ods html file="program_1.9.html" style=statdoc;
proc document name=myLib.quickstart;
replay univariate(where=(origin='Asia'));
run;
quit;
ods html close;
```

与标准 WHERE= 选项一样，子句可以使用 AND、OR 和 NOT 等逻辑运算符组合。程序 1.10 展示了 WHERE 选项的最后一个版本，并引入了另一个特殊文档变量：_Name_ 变量。每个 ODS 对象都有一个名称，您将在第 2 章“ODS DOCUMENT 目标”中了解更多关于如何记住输出名称的内容。本快速入门指南关注的两个对象是程序 1.8 中的 ExtremeObs，以及在程序 1.10 中演示的 Moments。

## ? 运算符表示包含。

```
Program 1.10: Subsetting with Multiple Conditions
ods html file="program_1.10.html" style=htmlblue;
proc document name=mylib.quickstart;
replay univariate(where=(_labelpath_ ? 'MPG' and _name_ = 'Moments' and
type='SUV'));
run;
quit;
ods html close;
```

这是一个回顾并查看您使用 DOCUMENT 过程所取得成就的好地方。输出 1.3 包含同一表格（矩表）的多个版本。由于所有表格都具有相同的结构，因此可以轻松地将其作为一组进行审查。能够按 SAS 默认顺序保存输出，但根据对您重要的内容重播任何选择的输出，这是非常强大的功能。这是 DOCUMENT 过程的一个非常强大的功能。通过使用带有 WHERE= 语句的子集，您现在可以创建没有 DOCUMENT 过程将非常难以生成的输出。最后，由于存储在文档中的原始输出未更改，您下次可以按不同顺序重播它。

输出 1.3 显示 UNIVARIATE 过程的输出，但仅限于 MPG_HIGHWAY 和 MPG_CITY，并且仅限于矩表。

## 输出 1.3: 高速公路和城市油耗输出

| SAS 系统 | | | | SAS 系统 | | | |
|---|---|---|---|---|---|---|---|
| UNIVARIATE 过程 | | | | UNIVARIATE 过程 | | | |
| 变量: MPG_City (MPG (城市)) | | | | 变量: MPG_Highway (MPG (高速公路)) | | | |
| 原产地=亚洲 类型=SUV | | | | 原产地=亚洲 类型=SUV | | | |
| 矩 | | | | 矩 | | | |
| N | 25 | 权重和 | 25 | N | 25 | 权重和 | 25 |
| 均值 | 17.32 | 观测值和 | 433 | 均值 | 21.68 | 观测值和 | 542 |
| 标准差 | 2.76465791 | 方差 | 7.64333333 | 标准差 | 3.0098339 | 方差 | 9.06 |
| 偏度 | 0.12662092 | 峰度 | -0.8227381 | 偏度 | 0.16534859 | 峰度 | -0.8422186 |
| 未校正 SS | 7683 | 校正 SS | 183.44 | 未校正 SS | 11968 | 校正 SS | 217.44 |
| 变异系数 | 15.9622281 | 均值标准误 | 0.55293158 | 变异系数 | 13.8836872 | 均值标准误 | 0.60199568 |





## 管理输出

Although the primary function of the DOCUMENT procedure is replaying output without re-running the original analysis, another important function that it provides is the ability to manage your output. This section of the quickstart guide begins with learning a document’s contents, and displaying a table of contents using the LIST statement.

虽然 DOCUMENT 过程的主要功能是在不重新运行原始分析的情况下重播输出，但它提供的另一个重要功能是管理输出的能力。本快速入门指南的这一部分从了解文档的内容开始，并使用 LIST 语句显示目录。

### Program 1.11: Creating a Summary Table of Contents

### 程序 1.11：创建摘要目录

```
proc document name=mylib.quickstart;
list; * one line for each proc *
run;
quit;
```

### Output 1.4: High Level Overview of the Document

### 输出 1.4：文档的高级概览

| Listing of: Mylib.Quickstart\ |
|---|
| Order by: Insertion |
| Number of levels: 1 |

| Obs | Path | Type |
|---|---|---|
| 1 | Contents#1 | 目录 |
| 2 | Univariate#1 | 目录 |
| 3 | Means#1 | 目录 |
| 4 | Freq#1 | 目录 |

The ODS document item store actually contains a complete directory structure, and there are multiple levels of directories in a typical one. To see the entire directory tree, use the LEVELS=ALL option, which shows all levels down to the procedure output level. The DETAILS option shows additional fields, such as when the output was created. For more information about the fields shown in the DETAILS statement, see Chapter 4, “Listing the Documents Using the DOCUMENT Procedure” as well as Chapter 10, “Working with Links” and Chapter 11, “Working with Templates.”

ODS 文档项存储实际上包含完整的目录结构，典型的文档中有多个目录层级。要查看完整的目录树，请使用 LEVELS=ALL 选项，它会显示一直到过程输出层级的所有层级。DETAILS 选项显示其他字段，例如输出的创建时间。有关 DETAILS 语句中显示的字段的更多信息，请参见第 4 章“使用 DOCUMENT 过程列出文档”以及第 10 章“使用链接”和第 11 章“使用模板”。

### Program 1.12: Creating a More Detailed Listing

### 程序 1.12：创建更详细的列表

```
proc document name=mylib.quickstart;
list /levels=all details;
quit;
```

Output 1.5 shows the results. Here are a few features worth noting. The listing shows every element that is stored in the document. The actual output that you would see if you replayed the document is listed as type TABLE. TABLE is one of several types of output objects that can be stored in the document. Each entry for a table also shows its size and its full path. The list also shows every directory and subdirectory, along with a descriptive label. If you look at the full path for an output object, such as observation #10, the last entry in the path is the ODS name of the object. You can see the familiar moments object along with the ExtremeObs that were featured in Program 1.10 and Program 1.8, respectively.

输出 1.5 显示了结果。以下是几个值得注意的特点。该列表显示存储在文档中的每个元素。如果重播文档，您将看到的实际输出被列为类型 TABLE。TABLE 是可以存储在文档中的多种输出对象类型之一。表的每个条目还显示其大小和完整路径。列表还显示每个目录和子目录，并附带描述性标签。如果查看输出对象（例如观测值 #10）的完整路径，路径中的最后一项是该对象的 ODS 名称。您可以看到熟悉的 moments 对象，以及分别在程序 1.10 和程序 1.8 中介绍的 ExtremeObs。

### Output 1.5: The Detailed Listing with All Levels Shown

### 输出 1.5：显示所有层级的详细列表

| Obs | Path | Type | Size in Bytes | Label |
|---|---|---|---|---|
| 1 | \\Contents#1 | 目录 | | 内容过程 |
| 2 | \\Contents#1\\DataSet#1 | 目录 | | WORK.CARS |
| 3 | \\Contents#1\\DataSet#1\\Attributes#1 | 表 | 716 | 属性 |
| 4 | \\Contents#1\\DataSet#1\\EngineHost#1 | 表 | 563 | 引擎/主机信息 |
| 5 | \\Contents#1\\DataSet#1\\Variables#1 | 表 | 557 | 变量 |
| 6 | \\Contents#1\\DataSet#1\\Sortedby#1 | 表 | 309 | 排序依据 |
| 7 | \\Univariate#1 | 目录 | | 单变量过程 |
| 8 | \\Univariate#1\\ByGroup#1 | 目录 | | 原产地=Asia 类型=SUV |
| 9 | \\Univariate#1\\ByGroup#1\\MSRP#1 | 目录 | | MSRP |
| 10 | \\Univariate#1\\ByGroup#1\\MSRP#1\\Moments#1 | 表 | 613 | 矩 |
| 11 | \\Univariate#1\\ByGroup#1\\MSRP#1\\BasicMeasures#1 | 表 | 522 | 位置和变异性的基本措施 |
| 12 | \\Univariate#1\\ByGroup#1\\MSRP#1\\TestsForLocation#1 | 表 | 574 | 位置检验 |
| 13 | \\Univariate#1\\ByGroup#1\\MSRP#1\\Quantiles#1 | 表 | 597 | 分位数 |
| 14 | \\Univariate#1\\ByGroup#1\\MSRP#1\\ExtremeObs#1 | 表 | 408 | 极端观测值 |

## Changing Titles and Footnotes

## 更改标题和脚注

If you notice in the detailed listing, you see directories and output objects. Output objects include TABLE and GRAPH objects, although there are other kinds as well. Everything that is discussed for these two types of output carries over to the others. For the record, there are also the following types of output that can be stored in a document.

在详细列表中，您会注意到目录和输出对象。输出对象包括 TABLE 和 GRAPH 对象，当然还有其他类型。针对这两种输出类型讨论的所有内容均适用于其他类型。为方便记录，还可以将以下类型的输出存储在文档中。

- REPORT
- CROSSTAB
- EQUATION

Output objects have their own titles and footnotes that can be changed with the OBTITLE and OBFOOTN statement. Program 1.13 shows how to change a title. Once changed, that title stays stored with the document until it is changed again. When you replay, the title that is stored with the object usually takes precedence over the active SAS title. (This behavior can be overruled. This is covered in Chapter 5, “The REPLAY Statement.” See the discussion on the ACTIVETITLE option.)

输出对象有自己的标题和脚注，可以使用 OBTITLE 和 OBFOOTN 语句进行更改。程序 1.13 演示了如何更改标题。更改后，该标题将一直与文档一起存储，直到再次更改。重播时，与对象一起存储的标题通常优先于当前的 SAS 标题。（可以覆盖此行为。这在第 5 章“REPLAY 语句”中介绍。请参阅 ACTIVETITLE 选项的讨论。）

### Program 1.13: Changing a Title and Replaying It

### 程序 1.13：更改标题并重播

```
proc document name=mylib.quickstart;
obtitle \Univariate\By Group #1\MSRP\#1Moments\#1 "Manufacturer's
Suggested Retail Price";
replay \Univariate\By Group #1\MSRP\#1Moments\#1;
run;
quit;
```

In this example, in order to get the object name into the statement, the author cut and pasted the pathname directly from the output window. Seeing how output objects can be rather long, it won’t surprise you to know that there are easier and shorter ways to specify output objects. However, cutting and pasting is reasonable if you are changing only one or two output objects at a time. Some of these other methods will be discussed in Chapter 6, “Managing Folders” and Chapter 7, “Customizing Output.” Output 1.6 shows the output with the new title in place.

在此示例中，为了将对象名称放入语句中，作者直接从输出窗口剪切并粘贴了路径。既然输出对象可能相当长，您不会惊讶地发现，有更简单、更短的方法来指定输出对象。但是，如果一次只更改一两个输出对象，剪切和粘贴是合理的。这些其他方法中的一些将在第 6 章“管理文件夹”和第 7 章“自定义输出”中讨论。输出 1.6 显示了应用新标题后的输出。

![](img/5e72b5a251c4c39180ac865deb58499c_42_0.png)

## Using Folders

## 使用文件夹

You can create your own folders and subfolders using the MAKE statement, and then instruct the DOCUMENT destination to save your output to your new directory. Program 1.14 shows the creation of a new directory, and saving output to it.

您可以使用 MAKE 语句创建自己的文件夹和子文件夹，然后指示 DOCUMENT 目标将输出保存到新目录中。程序 1.14 演示了如何创建新目录并将输出保存到其中。

### Program 1.14: Saving Output to a User-created Directory

### 程序 1.14：将输出保存到用户创建的目录

```
proc document name=mylib.quickstart;
make summaries;
run;
quit;
ods document name=mylib.quickstart dir=(path=summaries);
proc report nwd data=cars;
column origin type msrp;
define origin / group order=data;
define type / group order=data;
define msrp / analysis mean;
run;
ods document close;
/* now open the document for viewing */
proc document name=mylib.quickstart;
list summaries; /* omitting sequence no defaults to highest */
run;
quit;
```

Output 1.7 shows how the document now appears, with the summaries#1 directory and the output for the REPORT procedure inside that. There are three levels to this directory, and the actual table is at the third level. Sometimes you need to look carefully at the document produced so that you can find your output. It might be structured differently than you expect at first.

输出 1.7 显示了文档当前的外观，其中包含 summaries#1 目录以及该目录内的 REPORT 过程输出。此目录有三个层级，实际表位于第三个层级。有时您需要仔细查看生成的文档，以便找到输出。它的结构可能与您最初预期的不同。

### Output 1.7: Showing Folder for REPORT Procedure Nested in Summaries#1

### 输出 1.7：显示嵌套在 Summaries#1 中的 REPORT 过程文件夹

| Listing of: \MyLib.Quickstart\summaries#1 |
|---|
| Order by: Insertion |
| Number of levels: All |

| Obs | Path | Type | Size in Bytes | Label |
|---|---|---|---|---|
| 1 | \summaries#1\Report#1 | 目录 | | 报表过程 |
| 2 | \summaries#1\Report#1\Report#1 | 目录 | | 详细和/或汇总报表 |
| 3 | \summaries#1\Report#1\Report#1\Report#1 | 表 | 1406 | |

If you want to replay the report, and only the report, any of the following three commands shown in Program 1.15 would help. Program 1.15 also features several statements used in the same DOCUMENT procedure call. Each is separated by a RUN statement. The second REPLAY statement omits the sequence number #1. If omitted, the sequence number will default to the most recent version of the output.

如果您只想重播报表，程序 1.15 中显示的以下三个命令中的任何一个都有帮助。程序 1.15 还展示了在同一 DOCUMENT 过程调用中使用的多个语句。每个语句由 RUN 语句分隔。第二个 REPLAY 语句省略了序列号 #1。如果省略，序列号将默认为输出的最新版本。

### Program 1.15: Replaying the Report

### 程序 1.15：重播报表

```
proc document name=mylib.quickstart;
replay summaries#1;
replay;
run;
replay Summaries#1\Report; /* Report becomes Report#1 */
run;
replay Summaries#1\Report#1\Report#1;
run;
quit;
```

When you are searching on the value of the path, the search is case sensitive. However, the pathname itself is case insensitive.

在按路径值搜索时，搜索区分大小写。但是，路径本身不区分大小写。

Thus, the following statement will still replay correctly.

因此，以下语句仍可正确重播。

```
replay summaries#1 report#1 report#1;
run;
```

By contrast, when you compare the _PATH_ variable to a string constant, as in Program 1.10, the string must match exactly, including case.

相比之下，当将 _PATH_ 变量与字符串常量进行比较时（如程序 1.10 所示），字符串必须完全匹配，包括大小写。





## 删除和覆盖文档内容

程序 1.16 演示了如何清除整个文档。此代码中的新理念是 *WRITE 访问模式*。文档目标的默认行为是在 UPDATE 访问模式下打开文档。这会导致新输出被放置在文档中任何现有输出之后。WRITE 访问模式在写入前打开文档并清除其内容。

```
Program 1.16: Starting Over
ods document name=mylib.quickstart(write);
<different, newer sas code >
ods document close;
```

文档 mylib.quickstart 现在将仅包含新 SAS 代码主体的结果。程序 1.1 中的原始分析将不再可检索。

程序 1.17 演示了如何使用 DOCUMENT 过程删除文档。DELETE 语句不会给你任何后悔的机会，因此在执行之前请确保确实要删除。尽管如此，有时文档可能会变得难以管理，删除并重新开始可能是最佳选择，如程序 1.16 所示。不过，通常有比删除你辛勤成果更好的替代方案，第 6 章“管理文件夹”讨论了其中一些替代方案，例如将不需要的工作归档到另一个文档或文件夹中。

调用 DOCUMENT 过程时，必须有一个当前文档，即使在使用 DELETE 命令删除当前文档时也是如此，如程序 1.17 所示。

```
Program 1.17: Deleting a Document
proc document name=dontdoit;
delete dontdoit;
run;
quit;
```

### 尚未涵盖的内容？

既然你已经学会了如何创建文档、存储输出和重播输出，你可能会想知道还剩下什么可学。其余章节将向你展示如何完善快速入门指南中介绍的基本技能，例如：

- 了解在重播文档部分时有条件子集的更多方法
- 使用带定位选项的 MOVE TO 语句更改输出重播顺序
- 在文档中存储多个同名过程
- 为输出加标签，以便你知道输出集的用途及其内容
- 在重播文档之前更改标题和脚注
- 向工作中添加重播时显示的文本注释
- 通过更改用于创建原始输出的 ODS 模板进行许多修改

### 摘要

ODS 文档设施维护了输出的持续日志，你可以随时重播而无需重新运行原始分析。这种方法有几个优势。通过推迟打印和更改布局及外观的任务，你可以专注于主要工作。当需要展示输出时，你可以尝试各种目标、输出格式和样式选项，而无需对原始代码进行任何更改或重新运行。

# 第 2 章：ODS DOCUMENT 目标

- 简介
- 约定
- 输出传递系统 (ODS) 是什么？
- ODS 目标的定义
- 没有文档设施的 ODS
- 带有 DOCUMENT 目标的 ODS
- DOCUMENT 过程的作用
- 使用文档的原因
- 命名 ODS 输出
- ODS TRACE 语句
- 确定存储 ODS 输出的目录
- 项目存储的实现细节
- 使用 SELECT 和 EXCLUDE 列表控制输出
- 摘要

## 简介

第 1 章的快速入门指南概述了存储和重播 ODS 输出的整个过程。在接下来的章节中，目标是更详细地介绍过程的每个部分，以帮助你更智能地使用 ODS 文档设施的功能。本章回答以下问题：

- 什么是 ODS 目标？
- DOCUMENT 目标在 ODS 中的作用是什么？
- DOCUMENT 目标如何存储你的输出？
- DOCUMENT 目标中还存储了什么？
- 你如何控制哪些 SAS 过程输出存储在文档中？

本章简要概述了 ODS 的主要部分及其工作原理。它还描述了 ODS DOCUMENT 目标作为中间点的特殊作用，用于保存 SAS 过程输出，直到你需要打印它。

## 约定

在讨论任何 ODS 目标时，本书使用全大写，例如 OUTPUT 目标或 DOCUMENT 目标。在讨论实际保存数据的特定文件时，约定是使用普通名词，例如文档。

本章以及本书其余部分都提到 SAS 过程输出。你可能已经熟悉 DATA 步骤中的 ODS。本书使用“SAS 过程输出”短语也指代该类型输出。在不会引起混淆的上下文中，本书有时简单地称其为输出。

## 什么是输出传递系统 (ODS)？

在提出“什么是目标？”这个问题之前，你需要简要了解输出传递系统 (ODS)。ODS 的创建目的是以多种文件格式显示 SAS 输出，包括 HTML、RTF 和 PDF，以及传统的等宽输出。

## ODS 目标的定义

你可以将 ODS 目标视为将 SAS 输出转换为可打印输出的程序。*可打印输出*一词是指用户可以在 SAS 外部使用熟悉的应用程序读取的文件。此熟悉的应用程序可以是 Web 浏览器、电子表格、PDF 阅读器或其他程序。

有些文本也将文件称为*目标*。这位作者更倾向于将目标视为生成可打印输出的*程序*。理由是：程序可以通过选项进行配置并执行操作，而文件只是存储设备上的一组比特。

有许多 ODS 目标，或简称为*目标*，以满足各种通信需求。以下是一些更常见目标的描述。

- HTML：此目标生成超文本标记语言 (HTML) 格式的输出，适合在 Web 浏览器中查看。在 SAS 9.3 中，它是 SAS 窗口环境的默认目标。
- RTF：此目标创建富文本格式 (RTF) 的输出，可以在 Microsoft Word 或 Microsoft WordPad 中查看。
- PDF：此目标生成可移植文档格式 (PDF) 的输出，可以使用 Adobe Acrobat Reader 查看。
- OUTPUT：此目标将输出发送到 SAS 数据集。与 DOCUMENT 目标一样，这是由 SAS 控制的目标。你可以说 SAS 本身就是此目标内容的查看器。
- LISTING：此目标生成等宽 (Courier 类型) 字体的输出。LISTING 输出仍然可用，但从 SAS 9.3 开始，窗口环境中的默认输出目标是 HTML。这意味着较新的 SAS 用户可能整个职业生涯都看不到 SAS LISTING 输出，但它仍然提供以保持向后兼容性。

还有更多 ODS 目标，新目标正在不断开发中。

## 没有文档设施的 ODS

为了了解 ODS 文档设施在 ODS 中的作用，你首先需要了解没有文档设施时 ODS 的工作原理。以下示例程序对此进行了说明。

使用 ODS 创建输出包含三个步骤：打开一个或多个目标、使用 SAS 过程创建输出以及关闭目标。关闭目标会触发目标将其过程输出副本转换为最终输出形式。最终输出允许没有 SAS 的用户查看文件。在程序 2.1 中，此输出采用 PDF 文件和 HTML 文件的形式。

尽管程序 2.1 非常简单，但它确实说明了所有 ODS 必须具备的几个重要方面。此外，关于程序 2.1 工作原理的描述旨在作为一个模型。它不是 ODS 工作原理的技术精确描述，但应该足以帮助你了解 ODS 文档设施如何与 ODS 的其余部分交互。

```
Program 2.1: Sending SAS Output to an ODS Destination
ods html file="curious.html";
ods pdf file="curious.pdf";
title "MPG";
proc means data=sashelp.cars;
   var mpg highway;
run;
ods pdf close;
ods html close;
```

- 1. 前两行打开两个目标。你可以打开任意数量的目标。两个足以用于此演示。目标是程序，在获得继续权限后，会将 MEANS 过程输出转换为外部格式。目前，目标将等待直到收到继续信号。
- 2. 与此同时，MEANS 过程生成表格（以及根据提供的其他参数，可能是图形）输出，ODS 将其以表格数据的中间形式存储。为了本示例的目的，请接受所有 ODS 输出（即使是图形输出）都表示为表格数据这一简化假设。
- 3. RUN 语句至关重要。它向 ODS 发出信号，将前面的 MEANS 语句打包、执行，并将输出发送到文件区域。此时，这个秘密缓冲区包含将被称为预格式化输出的内容。这是具有另一个目标创建外部文件所需所有信息的输出。这些信息将包括数据表本身和格式化说明。
- 4. CLOSE 语句关闭文件。此时，PDF 和 HTML 文件将内存中存储的输出转换为最终格式，并将结果发送到磁盘文件。此外，文件对操作系统可见。在关闭文件之前，待处理的输出只是在内存中等待。简而言之，在关闭目标之前，什么都不会发生。其他程序的过程输出会继续在目标的缓冲区中累积，直到目标关闭。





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





## 确定ODS输出存储的目录

ODS根据路径将SAS输出存储在嵌套文件夹系列中。需要记住的是，每次TRACE输出内容时，它都在告诉你“这是我计划在文档中存储此输出的位置”。当将SAS输出保存到ODS目标时，不需要使用ODS TRACE语句。但是，在了解ODS如何设置输出路径之前，这样做非常有帮助。

例如，请参考输出2.1中的以下ODS输出对象路径名：

```
Univariate.Weight.Moments
```

它将存储在文档中的以下路径：

```
\Univariate#1\Weight#1\Moments#1
```

井号（#）后面的数字称为序列号。序列号用于区分从多次运行的SAS程序生成的输出。本主题将在下一章中更详细地介绍。

接下来需要确定文件夹Univariate将存储在哪里。位置可能会有所不同，但如果未提供更多信息，默认是将文件夹存储在文档的顶层。因此，moments输出将存储在文档中的以下地址或路径：

```
\Univariate#1\Weight#1\Moments#1
```

## 项存储的实现细节

除了根据路径名以目录结构存储SAS输出外，SAS还会存储有关输出的其他信息。例如，SAS必须存储显示输出所需的任何格式信息，以及（如果适用）表模板。要理解DOCUMENT目标，不需要了解表模板的任何内容；你只需要知道ODS必须将一些格式信息作为将SAS过程输出保存到项存储的一部分来存储。

ODS文档不可移植，因为底层项存储文件格式依赖于操作系统。操作系统一词也比你想象的更严格。例如，64位Windows被视为与32位Windows不同的操作系统。因此，运行相同操作系统的队友只有在运行完全相同的操作系统时，才能相互读取对方的文档。但是，文档在版本之间是向上可移植的。因此，在SAS 9.2中创建的文档在SAS 9.3中仍然可读。

还有一个ODS主题不太容易归入其他章节，但它涉及文档中存储哪些数据。如果你不希望文档存储所有SAS过程输出，下一节将会引起你的兴趣。

## 使用SELECT和EXCLUDE列表控制输出

SELECT和EXCLUDE列表是另一种适用于所有目标的ODS功能，DOCUMENT目标也不例外。本节展示了如何限制ODS发送到DOCUMENT目标的输出。为了简洁起见，本节仅涵盖足够使用SELECT和EXCLUDE与DOCUMENT目标的信息。

你可以将SELECT和EXCLUDE语句与DOCUMENT目标以外的其他目标一起使用，也可以将它们用于整个ODS。虽然本章不涵盖这些操作，但有必要提供一些关于ODS SELECT和EXCLUDE列表的一般提示：

- 尽量避免在同一程序中同时使用SELECT和EXCLUDE列表。通常，你只需要其中一个。虽然同时使用两者并未被禁止，但可能会令人困惑。有关SELECT和EXCLUDE交互作用的更多信息，请参阅SAS帮助和文档。
- 除非你知道它们交互作用的规则，否则尽量避免同时使用目标特定的EXCLUDE列表和全局ODS EXCLUDE列表。

这些提示纯粹是作者的个人意见，你不应将其视为这些语句的“正确”用法。

以下是ODS SELECT和EXCLUDE语句的语法。

```
ODS (destination) [SELECT|EXCLUDE](name-list);
```

ODS SHOW命令恰如其分地显示了目标的选择和排除状态。如果发现缺少输出，请运行ODS show命令以确保将正确的输出发送到目标。

```
ODS (destination) SHOW;
```

ODS SELECT语句的作用是将名称添加到称为SELECT列表的列表中。每个目标都维护自己的SELECT列表。请参考程序2.3中的代码，它管理PDF目标的SELECT列表。

程序2.3：选择要保存到文档的输出

```
ods document name=sample;  1
ods document select moments.extremeobs;  2
ods document show;
ods document close;
ods document name=mylib.firstdoc;  3
ods document show;
ods document close;
```

- 必须打开目标才能使用其SELECT和EXCLUDE列表。
- 此语句告诉系统，DOCUMENT目标仅接受Moments和extremeobs对象。这意味着，无论过程如何，任何其他表名称的输出都将从ODS文档sample中省略。

3 这些设置仅适用于名为sample的ODS文档。如ODS文档MYLIB.FIRSTDOC的选择列表所示，第一个ODS文档的ODS SELECT列表不会影响其他ODS文档的ODS SELECT列表。因此，使用目标特定的SELECT和EXCLUDE列表比使用OVERALL列表更安全。

### 输出2.2：包含DOCUMENT目标和OVERALL的状态

```
18  ods document name=sample;
19  ods document select moments extremeobs;
20  ods document show;
Current DOCUMENT select list is:
1. moments
2. extremeobs
21  ods document close;
22  ods document name=mylib.firstdoc;
23  ods document show;
Current DOCUMENT select list is set to default value (ALL).
Current OVERALL select list is: ALL
24  ods document close;
```

未涵盖的一个主题是SELECT和EXCLUDE之间的交互作用。如果你有兴趣同时使用这两者，它们交互作用的规则在SAS帮助和文档中有所介绍。弱化这一点的一个原因是，当充分利用文档时，无需记住此类规则。

事实上，你可能会发现避免使用SELECT和EXCLUDE，直接将所有内容保存到文档中更容易。在第5章“REPLAY语句”中，你将学习如何使用条件逻辑仅选择所需的输出。你将获得子集化的所有好处，而无需担心是否排除了以后可能需要的内容。当使用SELECT或EXCLUDE来限制保存的内容时，除非重新运行分析代码，否则无法恢复它。

## 摘要

本章定义了ODS目标，即获取SAS过程输出并创建HTML或PDF文件等外部文件的程序。然后你了解了DOCUMENT目标如何将ODS输出存储在稍后可以重播的状态中。DOCUMENT目标将此输出存储在称为项存储的文件中，该项存储内包含一个目录系统。当需要重播输出时，DOCUMENT过程通过将SAS输出发送到第三方目标来完成挂起的输出过程。以这种方式挂起ODS输出的目的是为了获得灵活性。你现在可以为相同的输出创建多种不同的文件格式，而无需重新运行分析。

ODS DOCUMENT为保存到项存储的每个输出分配一个路径名。ODS将输出的ODS路径名转换为存储位置。为了更容易记住名称，请使用ODS TRACE语句显示ODS生成的每个输出对象的路径。

学习将ODS DOCUMENT目标作为首批目标之一的原因之一是，你可以“先存储，后学习”。随着你学习更多命令和目标，随着你对ODS越来越熟练，可以随时将输出重播到这些新目标。





# 第 3 章：ODS DOCUMENT 语句

- 引言
- ODS DOCUMENT 语句
- NAME= 选项
  - 示例：在顶层存储输出
  - 将 ODS TRACE 输出与 ODS 文档路径进行比较
- DIR= 选项
  - 路径名的行为
- CATALOG= 选项
- 使用访问选项（写入和更新）
- 示例：回顾您的进度
- 摘要

## 引言

现在您已了解上一章中介绍的 ODS 文档的概念和布局，下一步是讨论更改 ODS DOCUMENT 目标行为的其他方法。本章的目标是向您展示如何使用 DOCUMENT 语句打开和关闭 DOCUMENT 目标，以及如何将 SAS 输出定向到特定文件夹中存储。

您还可以使用 DOCUMENT 语句在目标仍然打开时更改其某些行为方面。本章还讨论了写入和更新访问模式之间的关键区别。更新模式是默认模式。每次打开 DOCUMENT 目标时，它都会累积 SAS 输出而不删除现有输出。写入访问模式在发送输出到文件夹之前会删除文件夹中的任何内容。

## ODS DOCUMENT 语句

通过 ODS DOCUMENT 目标打开 ODS 文档以接收输出的语法如下：

ODS DOCUMENT 语句的语法

```
ODS DOCUMENT
NAME=<libref.>member-name <(access-option)> |
DIR=(<PATH=path<(access-option)> <LABEL="label">> ) |
<CATALOG=permanent-catalog | _NULL_>;
ODS DOCUMENT action;
```

## NAME= 选项

NAME= 选项指定 ODS 文档所在或将要位于的 SAS 库名和成员名。打开文档时需要 NAME 选项。您通过运行带有 NAME= 选项的 ODS DOCUMENT 语句来打开 DOCUMENT 目标。

在本章中，您将创建一个名为 mylib.firstdoc 的文档。

## 示例：在顶层存储输出

您使用 NAME= 选项打开 ODS DOCUMENT 语句。一旦文档打开并等待接收输出，第一步就是将一些数据存储在其中。您可以使用任何创建输出的 SAS 过程代码，包括 DATA 步中的 ODS。DATA 步中的 ODS 被归类为 SAS 过程代码；系统将 DATA 步中的 ODS 视为由 DATASTEP 过程生成。一旦打开文档，它就会将输出插入默认文件夹。一个示例将使此更清晰。

本讨论中使用的数据集是按 SEX 排序的 SASHELP.CLASS。程序 3.1 演示了如何将输出添加到文档中。

```
Program 3.1: Adding Output to a Document
/* The sort procedure just creates data, and no ODS output. */
/* The sort can be run before or after the ODS Document statement.*/
ods trace on; ①
ods document name=mylib.firstdoc;
proc sort data=sashelp.class out=class;
by sex;
run;
proc univariate data=class;
by sex;
var height age;
run;
proc freq data=class;
table sex;
run;
ods document close; ②
```

- ① 随着您向文档添加更多输出，查看 ODS 文档中的路径位置与 ODS 输出的路径之间的对应关系将很有帮助。运行 UNIVARIATE 和 FREQ 过程会将这些过程的输出添加到文档中。您可以将任何 SAS 过程输出放入文档中，以及 DATA 步中 ODS 的输出。

- ② 请记住关闭文档。如果保持打开状态，文档会在您可能已经忘记打开它很久之后继续累积输出。大型文档会对系统造成 I/O 负担并导致其运行速度变慢。因此，请务必关闭文档。

运行程序 3.1 后，您将拥有一个文档，其输出存储在文件夹系统中，如显示 3.1 所示。

### 显示 3.1：MYLIB.FIRSTDOC 的文件夹结构视图

![](img/5e72b5a251c4c39180ac865deb58499c_72_0.png)

在 ODS 文档的默认行为中，输出按创建顺序添加到文档中。变量 SEX 的 BY 组按字母顺序存储：首先是 SEX=F，然后是 SEX=M 的输出。（为节省空间，SEX=M 的输出未展开。）

查看文档中存储的文件夹和输出的另一种方法是使用 DOCUMENT 过程中的 LIST 语句。虽然您将在第 4 章“使用 DOCUMENT 过程列出文档”中阅读 LIST 语句的完整讨论，但您已在快速入门指南中见过足够的 LIST 语句，因此程序 3.2 应该不难理解。

```
proc document name=mylib.firstdoc;
ods html file="program3_2.html";
list /levels=all;
run;
quit;
ods html close;
```

程序 3.2 生成的文档结构如输出 3.1a 所示，它展示了输出在项存储中的实际排列方式。它是与显示 3.1 中所示概念图相对应的布局。输出 3.1a 还展示了文档作为嵌套文件夹的布局，由 TYPE=DIR 表示，一直到最底层。在文件夹层次结构的最底层，您可以找到实际存储的过程输出，由 TABLE 或 GRAPH 表示（或者可能是其他，但 TABLE 和 GRAPH 对本书中的示例来说已足够）。

输出 3.1a：文档树结构的另一种视图

| 列出：\Mylib.Firstdoc\ | | |
| 按：插入顺序 | | |
| 层级数：全部 | | |
| 观察数 | 路径 | 类型 |
| 1 | \Univariate#1 | 目录 |
| 2 | \Univariate#1\ByGroup1#1 | 目录 |
| 3 | \Univariate#1\ByGroup1#1\Height#1 | 目录 |
| 4 | \Univariate#1\ByGroup1#1\Height#1\Moments#1 | 表 |
| 5 | \Univariate#1\ByGroup1#1\Height#1\BasicMeasures#1 | 表 |
| 6 | \Univariate#1\ByGroup1#1\Height#1\TestsForLocation#1 | 表 |
| 7 | \Univariate#1\ByGroup1#1\Height#1\Quantiles#1 | 表 |
| 8 | \Univariate#1\ByGroup1#1\Height#1\ExtremeObs#1 | 表 |
| 9 | \Univariate#1\ByGroup1#1\Age#1 | 目录 |
| 10 | \Univariate#1\ByGroup1#1\Age#1\Moments#1 | 表 |
| 11 | \Univariate#1\ByGroup1#1\Age#1\BasicMeasures#1 | 表 |
| 12 | \Univariate#1\ByGroup1#1\Age#1\TestsForLocation#1 | 表 |
| 13 | \Univariate#1\ByGroup1#1\Age#1\Quantiles#1 | 表 |
| 14 | \Univariate#1\ByGroup1#1\Age#1\ExtremeObs#1 | 表 |

## 将 ODS TRACE 输出与 ODS 文档路径进行比较

路径名称是根据 ODS 路径选择的，ODS TRACE 设置为 ON 时，该路径始终显示在日志中。输出 3.1a 中观察 4 对应的跟踪如输出 3.1b 所示。

输出 3.1b：ODS TRACE 输出

```
Output Added:
Name:      Moments
Label:     Moments
Template:  base.univariate.Moments
Path:      Univariate.ByGroup1.Height.Moments
---------------------------------------
```

比较输出 3.1a 和输出 3.1b。路径名与文档路径之间存在直接对应关系。唯一的区别是点已更改为反斜杠，并添加了自动序列号。您将在第 4 章中了解序列编号系统的工作原理。为了查看您的文档，只需注意它们是路径的一部分。请注意，输出 3.1a 中的所有观察的序列号均等于 #1。

在默认行为中，SAS 输出被添加到文档的顶层。每个 SAS 过程都有自己的文件夹，按创建顺序插入文档中。每个输出的路径名基于 ODS 输出路径。

现在您已保存文档，可能希望重播它以确保重播正常工作。标准代码如程序 3.3 所示：

程序 3.3：确保输出仍然存在

```
proc document name=mylib.firstdoc;
replay;
run;
quit;
```

此程序的输出有几页长，未显示，但与程序 3.1 的输出相同。存储和重播 ODS 统计图形与表格输出一样容易。

## DIR= 选项

您不仅限于将输出存储在文档的顶层。通常，您会预先知道希望将 SAS 输出存储在哪个文件夹中。DIR= 选项使使用 DOCUMENT 语句将 SAS 输出分配到特定文件夹变得容易。

为刷新您的记忆，以下是 DIR= 选项的语法：

```
DIR=(PATH=path<(access-option)> <LABEL="label"> )
```

程序 3.4 演示了如何选择另一个文件夹，在此示例中为 March2012 文件夹，来存储您的工作。

```
Program 3.4: Saving Output to a Custom Folder
ods trace on;
ods document name=mylib.seconddoc dir=(path=march2012);
proc univariate data=class;
by sex;
var height age;
run;
proc freq data=class;
table sex;
run;
ods document close;
proc document name=mylib.seconddoc;
list / levels=all;
run;
quit;
```

此程序的输出显示文件夹布局。它与显示 3.1 所示相同，只是现在文件夹存储在 March2012 文件夹中，而不是顶层文件夹中。

显示 3.2 显示布局。存储 UNIVARIATE 过程输出的文件夹内容与显示 3.1 相同，有一个例外：这些相同的文件夹现在作为 March2012 文件夹的子文件夹存储。此技术的一个应用是，如果您需要生成月度报告，DIR= 选项使在单个文档中保持相关 SAS 输出井井有条变得容易。

![](img/5e72b5a251c4c39180ac865deb58499c_75_0.png)

DIR= 选项的一个应用是允许您反复更改目录，而无需关闭并重新打开 DOCUMENT 目标。程序 3.5 展示了对数据集进行微型分析的大纲，并创建三个目录：快照表、图形和分析。您使用 DIR= 选项调用 DOCUMENT 语句以更改当前文件夹，以便每个输出都进入您认为最合适的文件夹。

```
Program 3.5: Creating Multiple Directories Using the ODS DOCUMENT Statement
ods document name=sample_doc dir=(path=snapshot_tables label="Get Counts by categories");
proc freq data=work.cars;
```





```
run;
/* same document open, but change directory only */
ods document dir=(path=graphs);

proc sgplot data=work.cars;
by origin type;
scatter x=horsepower y=msrp;
run;

ods document dir=(path="analysis" label="Exploratory Analysis - Initial");
proc univariate data=work.cars;
run;
ods document close;

proc document name=sample_doc;
list / levels=1;
run;
quit;
```

## 路径名的行为

在第 2 章“ODS DOCUMENT 目标”中，你学习了如何从 ODS TRACE 语句读取路径名和对象名。你了解到 ODS TRACE 路径名与 ODS 文档路径之间存在直接对应关系。

使用 DIR= 选项时，唯一需要的修改是，保存到该路径下的输出现在是相对于 DIR 选项中指定的 DIR 进行的。一个示例将使这一点变得清晰。

### 程序 3.6：指定 DIR= 时确定存储位置

```
ods trace on;
ods document name=mylib.firstdoc
dir(path=special
    label="All analysis pertaining to SASHELP.AIR");
title 'Air Pollution Summary Report';
proc means data=sashelp.air;
run;
ods document close;
```

- 指示 DOCUMENT 目标使用名为 special 的文件夹来存储 MEANS 过程发送到该目标的所有输出。

ODS TRACE 语句显示生成了以下项目：

| | |
|---|---|
| 输出添加： | |
| 名称 | Summary |
| 标签 | Summary statistics |
| 模板 | base.summary |
| 路径 | Means.Summary |

使用第 2 章的方法，ODS 路径 Means.Summary 将在文档中存储为 means\1\summary\1。由于使用了 DIR= 选项，基础文件夹现在是 special\1，因此 DOCUMENT 目标将把 MEANS 过程的输出存储在以下位置：

```
\Special\1\Means\1\Summary\1
```

如果没有 DIR= 选项，它将存储在以下路径：

```
\Means\1\Summary\1
```

## LABEL= 选项

如果使用 DIR= 选项将 SAS 输出发送到特定文件夹，则 LABEL= 选项允许你为该文件夹提供标签。程序 3.7 执行与程序 3.4 相同的任务。在此版本中，你添加了一个更具描述性的标签。

### 程序 3.7：为文件夹添加描述性标签

```
ods document name=mylib.anotherdoc
dir(path='\March 2012' label='March 2012 Reporting');
/* CODE */
ods document close;
```

ODS DOCUMENT 语句还可以为整个文档应用标签。在 DIR= 选项中，将 PATH= 选项留空，但仍使用 LABEL= 选项指定标签，如程序 3.8 所示。

### 程序 3.8：创建带有自定义标签的文档

```
ods trace on;
ods html file="program3.8.html";
ods document name=my_lib.lastore(write)
dir(label="Analysis for 2004 Model Cars");
proc univariate data=cars;
by type;
var weight msp;
run;
proc freq data=cars;
table origin * type / list;
run;
ods document close;
proc document name=my_lib.lastore;
list / levels=all;
run;
quit;
ods html close;
```

与其他示例一样，带有标签的文档视图如显示 3.3 所示。

### 显示 3.3：带有自定义文档标签的文档

![](img/5e72b5a251c4c39180ac865deb58499c_78_0.png)

## CATALOG= 选项

由于 CATALOG 选项需要更深入的 SAS/GRAPH 软件知识，你可以在附录中阅读更多相关内容。基本思想是，如果你想重播 SAS/GRAPH 输出，在某些情况下，你可能需要管理图形目录。REPLAY 语句将使用该目录来重播图形。但是，使用 ODS 统计图形时，你可以将图形输出视为任何其他类型的 SAS 输出，而无需学习处理图形的特殊命令。

## 使用访问选项（写入和更新）

到目前为止，你一直在使用向文档添加输出的默认模式。如你从第 2 章中回忆的那样，文档会累积输出，并且即使在多次关闭和打开后仍会继续这样做。这种访问类型有一个名称；它称为更新模式。因为更新模式是默认模式，所以你不需要指定它，也不需要知道自己正在使用它。

写入访问模式会使文档看起来就像每次打开 DOCUMENT 目标时都在写入一个新文档。ODS 使用“write”一词的方式与计算领域中的一般用法略有不同。你或许可以将其视为名为“覆盖”。使用写入访问选项打开文档将清除整个 ODS 文档的所有数据。如果应用于文件夹而不是整个文档，它将仅清除该文件夹。一些示例将使这一点变得清晰。程序 3.9 至 3.11 提供了这些示例。

查看差异的一种方法是重新提交程序 3.1。由于程序 3.1 在更新访问模式下打开目标，生成的文档现在包含每种类型的两个输出。显示 3.4 说明了使用更新模式将 SAS 过程输出保存到文档时的文档内容。使用更新模式是默认行为，也是你大多数时候想要使用的行为，因为它不会破坏工作。

![](img/5e72b5a251c4c39180ac865deb58499c_80_0.png)

如果你想从头重建文档，请使用写入访问模式来清除 mylib.firstdoc 文档。程序 3.9 显示了使用写入访问模式的程序 3.1 的 DOCUMENT 语句。程序的其余部分与程序 3.1 相同。

### 程序 3.9：使用写入访问模式

```
ods document name=mylib.firstdoc(write);
/* rest of code is identical to program 3.1 */;
```

ODS DOCUMENT 语句指示系统擦除整个文档，并开始将 SAS 输出插入到空文档中。这是写入访问模式的一个有用用途。当你想要确保文档仅包含特定代码块的 SAS 输出时，写入访问模式是一个不错的选择。但要小心：清空文档时绝对没有任何警告。

程序 3.10 是这一想法的另一个示例。如果你运行此代码，则不需要担心文档中已有什么内容。结果将始终相同。在此示例中，这是来自 TABULATE 过程的单个表格。

```
ods document name=mylib.outtab(write);
/* some output */
proc tabulate data=sashelp.cars;
class origin;
table origin,n=5; /* width=5, no dec. places */
run;
ods document close;
```

写入访问模式也可用于清除单个文件夹以进行重写。程序 3.11 展示了如何使用更新后的报告覆盖一个月的报告数据。

### 程序 3.11：清除子文件夹中的所有 SAS 输出

```
ods document name=reports.monthly(write)
dir=(path="march2012" label="New March Reports");
/* new report code goes here */
ods document close;
```

在大多数情况下，使用更新模式更好。更新模式符合大多数人的预期，即文档应归档输出，并在过程中保留内容。程序 3.11 的一个破坏性较小的版本如下所示，即程序 3.12。

### 程序 3.12：将新工作与旧工作一起保存

```
ods document name=reports.monthly
dir=(path="march2012.new_reports" label="New March Reports");
/* code to create modified report */
ods document close;
```

更新模式旨在用于大多数日常实际工作，因为它不会破坏工作。如果你不想再次看到某些输出，有多种方法可以将该输出从文档重播中排除。这些内容将在第 5 章“REPLAY 语句”中介绍。

## 示例：回顾你的进度

要检查文档是否正确组装，你可以通过关闭 SAS 会话、重新打开它并执行以下 DOCUMENT 过程代码来检查你的工作。但是，除非你想让自己确信文档确实持久存在，否则实际上没有必要这样做。程序 3.13 再次说明，一旦输出被存储，你就可以将其重播到任何 ODS 目标，而无需重新运行原始分析。

### 程序 3.13：检查文档

```
ods listing; /* opens the once proud destination */
proc document name=mylib.firstdoc;
replay;
run;
quit;
```

你应该看到与程序 3.3 中相同的程序 3.9 输出，尽管你通过将输出从 DOCUMENT 目标发送到 LISTING 目标来选择了不同的外观。输出 3.2 显示了输出的摘录。为了节省空间，某些分页符已被抑制。你将在第 7 章“自定义输出”中学习如何自己执行此操作。

### 输出 3.2：发送到 LISTING 目标的存储输出版本

![](img/5e72b5a251c4c39180ac865deb58499c_82_0.png)





## UNIVARIATE 过程
变量: Height

### SEX=F

| N | 9 | 权重总和 | 9 |
|---|---|---|---|
| 均值 | 60.5888889 | 观测值总和 | 545.3 |
| 标准差 | 5.01832752 | 方差 | 25.1836111 |
| 偏度 | -0.7238643 | 峰度 | -0.3464949 |
| 未校正平方和 | 33240.59 | 校正平方和 | 201.468889 |
| 变异系数 | 8.28258714 | 均值标准误 | 1.67277584 |

### 基本统计量

| 位置 | | 变异性 | |
|---|---|---|---|
| 均值 | 60.58889 | 标准差 | 5.01833 |
| 中位数 | 62.50000 | 方差 | 25.18361 |
| 众数 | . | 范围 | 15.20000 |
| | | 四分位距 | 7.80000 |

### 位置检验: Mu0=0

| 检验 | -统计量- | ----p 值----- |
|---|---|---|

## 摘要

ODS DOCUMENT 语句打开一个 DOCUMENT 目标以收集 SAS 输出。您可以使用两种访问模式之一将 SAS 输出保存到现有文档中：更新模式（默认模式）将输出添加到现有文档，而写入模式会清除文档并将输出添加到空文档中。您还可以使用这两种模式打开文档中的特定路径。

ODS 文档可以被视为一系列文件夹，每个 SAS 过程对应一个文件夹。文件夹可以有子文件夹，输出根据 ODS 路径名以层次结构组织。您还可以使用 DIR= 选项创建自己的文件夹。

此外，您可以多次运行过程，并将输出存储在同一文档中。文档通过序列编号系统实现此功能，以确保每个路径都是唯一的。最后，使用 CLOSE 语句关闭文档。

# 第 4 章：使用 DOCUMENT 过程列出文档

- 简介
- DOCUMENT 过程
- 术语
- 目录表示法
- 根级目录
- 当前目录
- 调用 DOCUMENT 过程
- NAME= 选项
- LABEL= 选项
- 交互式运行文档过程
- 访问模式
- LIST 语句
- LIST 语句的简单调用
- 序列号
- LEVELS= 选项
- 使用 DETAILS= 选项
- ORDER= 选项
- BYGROUPS 选项
- 警告：BYGROUPS 选项可能不显示任何输出
- 使用 WHERE= 子句有条件地查看文档
- WHERE 变量
- 示例
- 间奏
- 调试 WHERE= 子句
- WHERE= 子句和 ODS 名称
- 与 ODS SELECT 和 EXCLUDE 语句的比较
- _LABELPATH_ - 自担风险 DETAILS 选项不
- SETLABEL 语句
- 重要：标签不是标题
- 摘要

## 简介

本章介绍如何查看 ODS 文档的内容并使列表易于阅读。文档可以作为项目演进过程中的日志。因此，使 LIST 本身可读是重播的重要前提。

要查看发送到 ODS 文档的输出，需要使用 DOCUMENT 过程。上一章介绍了如何创建文档并存储 SAS 过程输出。在第一章中，您学习了 LIST 语句的简化版本，用于帮助您验证过程输出是否按预期存储。

本章进一步讨论了如何启动 DOCUMENT 过程，并对 LIST 语句中可用的选项进行了更完整的讨论。

从 SAS 9.2 开始，您可以使用 WHERE= 子句限制列表中显示的文档。这类似于 WHERE= 数据集选项允许您对数据集行进行子集化。

## DOCUMENT 过程

LIST 语句让您首次详细了解 DOCUMENT 过程，尽管它在示例中一直很常见。文档的结构在前几章中也已介绍。本节介绍理解和有效使用 LIST 和 SETLABEL 语句所需的术语和表示法。

您也可以使用图形用户界面与文档交互。本书重点介绍使用代码访问 DOCUMENT 过程。但是，您可能希望查看 GUI。您可以在参考文献中引用的 Andrew Karp 的论文中找到出色的讨论。

## 术语

术语 *文件夹* 和 *目录* 根据讨论上下文的自然性互换使用。

## 目录表示法

本书中使用以下表示法：

- ^ (一个插入符号) 当前目录。本章和下一章中，此目录将保持为根目录，直到讨论更改目录的语句为止。
- ^^ (两个插入符号) 当前目录的父目录。本章不需要此目录，因为当前目录始终是根目录。

## 根级目录

文档树的顶层称为根，类似于 Windows 或 UNIX 文件系统的根目录。例如，大多数 Windows 系统上的 C:\ 目录和 UNIX 系统上的斜杠 (/) 也称为根目录或顶级目录。

启动 DOCUMENT 过程时，默认目录是此根级目录。根目录可以用字符串 \ 或 \libname.memname\ 引用。如果要列出根目录的子目录，不需要列出初始反斜杠。因此，您可以提交以下任何命令以获取顶级目录的列表。

```
list ;
list \ ;
list * ; /* if no change of directory has been made */
list \mylib.firstdoc;
```

其中，第一种形式最简洁。第二种和第三种在需要提供路径名时很有用，例如与 WHERE= 子句一起使用。WHERE= 子句将在本章后面讨论。第二种形式指定顶级目录，第三种形式指定当前目录。这是根目录，前提是您未更改目录。启动 DOCUMENT 过程时，第二种和第三种形式相同。根目录的第四种表达式称为绝对路径名。在复制或移动文档时，此形式很有用。本章将使用前三种形式的示例，绝对路径名及其相关示例在第 6 章“管理文件夹”中介绍。

## 当前目录

启动 DOCUMENT 过程时，当前目录设置为顶级或根目录。这可以更改，但在接下来的几章中，当前目录将保持为顶级目录，直到在第 6 章中介绍更多文档管理语句。

## 调用 DOCUMENT 过程

本章的第一个目标是展示如何启动 DOCUMENT 过程并获取存储在该文档中的所有输出列表。

DOCUMENT 过程语句的语法如下：

```
PROC DOCUMENT options;
```

PROC DOCUMENT 语句有以下选项：

```
NAME=memname.libname(access option)
LABEL=quoted text
```

DOCUMENT 过程（如同其功能表亲 ODS DOCUMENT 语句）也具有 NAME= 和 LABEL= 选项，其功能在 DOCUMENT 过程中的作用类似。

## NAME= 选项

NAME= 选项指定在 DOCUMENT 过程中发出的语句的当前文档。所有 DOCUMENT 过程语句都需要当前文档。唯一例外是 DOC 语句。如果未提供，大多数 DOCUMENT 过程语句将返回错误，如显示 4.1 所示。请注意，在提交的代码中，提交 LIST 语句时没有当前文档。

### 显示 4.1: 没有当前文档的 LIST 语句

```
1 proc document;
2 LIST;
3 RUN;

ERROR: You have not specified a current document.
4 QUIT;

NOTE: PROCEDURE DOCUMENT used (Total process time):
 real time 0.00 seconds
 cpu time 0.00 seconds
```

您可以通过使用 NAME= 选项或提供绝对路径名来指定当前文档，如下面的程序所示：

```
proc document;
/* mylib.firstdoc temporarily becomes the current doc */
libref mylib.firstdoc;
run;
```

提供当前文档更容易，这样您就不必为每个命令输入绝对路径名。

与某些将最后使用的 DATA 集作为默认参数的 SAS 过程不同，DOCUMENT 过程中当前文档没有此类默认值。因此，请记住提供当前文档。

NAME= 选项的语法如下：

```
NAME=<libref.>member-name(access option)
```

程序 4.1 展示了 DOCUMENT 过程的一个简单但有用的应用：即列出和重播文档。这提供了目录以及重播的输出。

### 程序 4.1: 使用 NAME= 选项启动 DOCUMENT 过程

```
proc document name=mylib.firstdoc;
/* update is the default access mode */
list /details; /* details option needed to see labels */;
run;
replay;
run;
quit;
```

此程序输出的列表部分显示在输出 4.1 中。为了使表格适合页面，省略了一些列。您的输出可能有更多列。

### 输出 4.1: 带标签的文档 mylib.firstdoc 视图





| Obs | Path | Type | Size in Bytes | Created | Modified | Symbolic Link | Template | Label | Page Break |
|---|---|---|---|---|---|---|---|---|---|
| 1 | \Univariate#1 | 目录 | | 14AUG2012:05:45:01 | 14AUG2012:05:45:02 | | | 单变量过程 | |
| 2 | \Freq#1 | 目录 | | 14AUG2012:05:45:02 | 14AUG2012:05:45:02 | | | 频数过程 | |
| 3 | \special#1 | 目录 | | 14AUG2012:05:45:02 | 14AUG2012:05:45:02 | | | 所有涉及 SASHELP.AIR 的分析 | |

NAME= 选项提供您要管理的当前文档的名称。如果您输入的文档名称尚不存在，则会使用该名称创建一个空文档，并且该空文档将成为当前文档。

## LABEL= 选项

LABEL= 选项是为文档添加描述性标签的几种方法之一。本章介绍的其他两种方法分别在根目录中使用 SETLABEL 语句，以及在 DOC 语句中使用 LABEL= 选项。您将在本章后面看到其他两种方法的示例。以下是 LABEL= 语句选项的语法：

```
LABEL="label-text" | 'label-text'
```

回到文档标记的问题，程序 4.2 演示了如何重新标记现有文档。

```
Program 4.2: Relabeling an Existing Document
proc document name=mylib.firstdoc label="Let's call this the
SASHELP.CLASS analysis, part 1";
doc lib=mylib;
run;
quit;
```

此 DOC 语句将生成 LIB= 选项指定的库中所有文档的列表。有关 DOC 语句的完整讨论，请参见第 6 章“管理文件夹”中的“使用 DOC 语句浏览文档集合”。输出 4.2 显示了库中的现有文档，以及新应用于 MYLIB.FIRSTDOC 的标签。

## 输出 4.2：验证标签是否成功应用

### 已应用标签的文档列表

| Obs | Name | Label |
|---|---|---|
| 1 | Mylib.Firstdoc | 让我们将此称为 SASHELP.CLASS 分析，第 1 部分。 |
| 2 | Mylib.Quickstart | |

## 交互式运行文档过程

DOCUMENT 过程以交互方式运行。这意味着，在执行该过程时，DOCUMENT 过程假设您将提交多个语句。对您的代码最重要的影响是，您必须提交 RUN 语句，以便 DOCUMENT 过程接受您的语句。然后，它将处理自上一个 RUN 语句或自过程启动以来发出的所有语句。两个 RUN 语句之间（或 DOCUMENT 过程语句与 RUN 语句之间）存在的代码称为 RUN 组。此定义也适用于其他过程。它不仅限于 DOCUMENT 过程。

本章中的每个示例都编写为可作为独立单元运行。但是，不必像本章程序中指示的那样频繁提交 PROC DOCUMENT 和 QUIT 语句。附录中展示了在交互式环境中提交语句时 DOCUMENT 过程的示例。无论您是以交互方式运行代码，还是将代码提交到远程服务器，都应了解 RUN 组。在 DOCUMENT 过程运行期间，您提交的任何代码都将被视为 DOCUMENT 过程代码，直到遇到 QUIT 语句。RUN 组将在示例中出现时予以指出。如果在每个命令后执行 RUN 语句，则可以确保所有语句都已执行。

## 访问模式

PROC DOCUMENT 语句具有您在上一章中了解的两种访问模式，以及读取模式。

读取模式可能是列出和重播现有工作最安全的模式。尽管您受到限制，无法对标题或文档属性进行任何更改，但您也可以放心，因为知道自己无法更改文档。

写入访问模式用于创建新文档，或清空文档并重新开始。记住此模式的一种方法是将其视为覆盖模式。当您可能希望从头开始时，写入模式非常有用。

更新访问模式是默认访问模式。它允许您更改文档的结构、复制文件夹，以及添加注释和标注以及设置子目录的标签。

## LIST 语句

以下是 LIST 命令的语法：

```
LIST path1,path2,...,pathn / options;
```

本章介绍了以下选项：

- LEVELS=n|ALL
- BYGROUPS
- DETAILS
- ORDER=DATE|INSERT|ALPHA

还有一个 FOLLOW 选项，将在第 10 章“使用链接”中介绍。

## LIST 语句的简单调用

程序 4.3 说明了在文档中可能使用的 LIST 语句选项的最简单用法。该程序使用在第 3 章“ODS DOCUMENT 目标”中程序 3.1 和 3.4 创建的文档。

```
Program 4.3: Top-Level List of a Document
title "Simple Listing of MYLIB.FIRSTDOC";
proc document name=mylib.firstdoc;
list;
run;
quit;
```

输出是所有文件夹的列表，每个过程一个文件夹，如输出 4.3 所示。

## 输出 4.3：简单 LIST 语句的输出

| MYLIB.FIRSTDOC 的简单列表 |
| --- |
| 列出的内容：Mylib.Firstdoc\ |
| 排序方式：插入顺序 |
| 层级数：1 |
| Obs | Path | Type |
| 1 | Univariate#1 | 目录 |
| 2 | Freq#1 | 目录 |
| 3 | special#1 | 目录 |

回到 LIST 语句的输出，请注意，每个 SAS 过程都存储在其自己的目录中，并且 REG 过程的输出有两个目录。原因是第 3 章“ODS DOCUMENT 语句”中的原始程序执行了两次 REG 过程。每个过程除了目录中显示的路径名之外，后面还有一个序列号，以使其唯一。另请注意，正在列出的目录名称位于输出的顶部。

## 序列号

序列号在上一章中已简要提及，现在需要更详细地讨论。ODS 文档会为每个路径名组件附加一个序列号，以确保路径名保持唯一。这样，ODS 文档就可以存储多个同名文件夹，如程序 4.4 所示。

```
Program 4.4: Illustrating Sequence Numbers
ods document name=mylib.firstdoc;
/* re-run program 3.1 again if necessary */
proc reg data=class;
   by sex;
   model weight = age height;
   run;
   quit;
proc reg data=class;
   model weight = age height sex;
   run;
   quit;
ods document close;
```

在此程序中，第一个 reg 条目 reg#1 被分配序列号 #1。第二个文件夹（保存 REG 过程的输出）reg#2 被分配序列号 #2。每次在 ODS 将存储过程输出的文件夹中运行与现有文件同名的过程时，序列号都会增加。

除非删除所有同名条目，否则序列号永远不会被重复使用。在这种情况下，序列计数器将恢复为 1。由于您在本章中不会删除任何内容，因此此现象的相应示例推迟到第 6 章“管理文件夹”。

程序 4.5 创建另一个示例文档，其中包含 REG 过程输出的多个副本。无需了解这些过程中的代码旨在做什么；只需理解这可能代表一种常见场景即可。

```
Program 4.5: Several Folders Might Have the Same Name
ods document name=mylib.morecars;
ods html file="program4_5.html";
libname mylib "c:\users\Michael\DocumentBook";
proc sort data=sashelp.cars out=work.cars;
/* nothing against Hybrids, I promise! */
   where upcase(type) ne 'HYBRID';
   by origin type;
   run;
title "Explore inverse relationship between weight and mileage";
   data cars;
   set cars;
   invw = 1/weight;
   run;
proc reg data=cars;
   model mpg_highway = invw;
   run;
   quit;
title "Are people paying more for high mileage?";
proc reg data=cars;
   model msp = mpg_highway;
   run;
   quit;
title "Maybe it's something else";
proc reg data=cars;
   model msp = mpg_highway weight horsepower cylinders;
   run;
   quit;
```




```sas
title "Same model as #3 with more diagnostic plots";
proc reg data=cars;
model mpg = mpg_highway weight horsepower cylinders / all;
run;
quit;
ods document close;
proc document name=mylib.morecars;
list;
run;
quit;
ods html close;
```

### 输出 4.4：TEMP 文档的列表输出

## 汽车数据集的四次回归分析

| 列出的内容：\Work.Temp\ | | |
|---|---|---|
| 排序方式：插入 | | |
| 层级数：1 | | |
| Obs | 路径 | 类型 |
|---|---|---|
| 1 | Reg#1 | 目录 |
| 2 | Reg#2 | 目录 |
| 3 | Reg#3 | 目录 |
| 4 | Reg#4 | 目录 |

如果您运行任何带有路径参数的 DOCUMENT 过程语句，且未指定序列号，DOCUMENT 过程将默认使用当前序列号，在本示例中为 #4。程序 4.6 演示了省略序列号的情况。

### 程序 4.6：不带序列号的重播

```sas
ods html file="program4.6.html";
proc document name=mylib.quickstart;
list reg;
run;
replay reg;
run;
quit;
ods html close;
```

程序 4.6 生成的输出来自 reg#4 文件夹，该文件夹具有当前且也是最高的序列号。

### 输出 4.5：省略序列号的效果

### 与#3相同的模型，包含更多诊断图

### REG 过程
模型：MODEL1

| 变量 | 标签 | 截距 | MPG_Highway | 重量 | 马力 | 气缸数 | MSRP |
|---|---|---|---|---|---|---|---|
| 截距 | 截距 | 423 | 11272 | 1517810 | 91688 | 2463 | 13914978 |
| MPG_Highway | MPG（高速公路） | 11272 | 311720 | 39077514 | 2340526 | 63256 | 350978472 |
| 重量 | 重量（磅） | 1517810 | 39077514 | 5687390466 | 343255518 | 9203602 | 52703717623 |

从实际角度来看，这意味着如果您刚刚运行完代码，完全不带序列号的路径将为您提供最新的输出。

如果您想列出或重播来自序列号低于当前序列号的文件夹的输出，则必须包含序列号。程序 4.7 通过列出和重播 reg#1 文件夹的内容来演示这一原理。

### 程序 4.7：使用序列号重播文档的旧版本

```sas
proc document name=mylib.firstdoc;
list reg#1;
run;
quit;
ods html close;
```

## LEVELS= 选项

迄今所示的 LIST 语句仅生成所请求目录顶层的对象。您在上一章中已见过 LEVELS=ALL。更一般地说，如果您想查看特定数量的子文件夹层级，请使用 LEVELS= 选项。默认值为 LEVELS=1，它仅显示顶层目录，如您在输出 4.4 中所见。

层级深度是根据提供给 LIST 语句的路径的层级来计算的。程序 4.8 显示第一层级的所有子文件夹，然后显示 Univariate#1 下的所有层级。

程序 4.8 的另一个目的是创建包含图形输出的 PROC UNIVARIATE 输出。此示例将在程序 4.18 中再次使用。

### 程序 4.8：从文件夹名称开始的 Levels=1

```sas
ods html file='program4.8.sas';
/* data cars was defined in program 1.1 */
ods document name=temp2 ;
proc univariate data=cars normalest;
by origin type;
var MSRP weight horsepower;
cdfplot msrp;
run;
ods document close;
ods listing;
/* here's the real action */
proc document name=temp2;
list univariate /levels=1;
run;
list;
ods html close;
```

程序 4.8 的输出（参见输出 4.6）观赏性不强，但正因为它不够信息丰富或不够有帮助，因此值得讨论。如果文档要对您检索输出有所帮助，您就必须知道哪个输出是哪个。带编号的 BY 组列表不够友好。有几个选项可提供所需的额外细节，将在以下各节中介绍。

## 快速检查问题

输出 4.6 中显示的最高序列号是多少？快速测验的答案在本章末尾的摘要之后。

### 输出 4.6：LEVELS=1 输出不够信息丰富的情况

```text
Univariate Output

Listing of: \Mylib.Quickstart#Univariate#1
Order by: Insertion
Number of levels: 1

Obs Path Type
1 ByGroup1#1 Dir
2 ByGroup2#1 Dir
3 ByGroup3#1 Dir
4 ByGroup4#1 Dir
5 ByGroup5#1 Dir
6 ByGroup6#1 Dir
```

与 LEVELS=1 选项提供的快速概览相反，另一种极端是显示文档中的每个路径。在这种情况下，您需要的选项是 LEVELS=ALL。正如您可能还记得上一章的示例，LEVELS=ALL 输出可能非常冗长。

### 输出 4.7：列出特定路径下的整个目录树

```text
Listing of: \Work.Temp#Univariate#1
Order by: Insertion
Number of levels: All

Obs Path Type
1 \Univariate#1\ByGroup1#1 Dir
2 \Univariate#1\ByGroup1#1\MSRP#1 Dir
3 \Univariate#1\ByGroup1#1\MSRP#1\Moments#1 Table
4 \Univariate#1\ByGroup1#1\MSRP#1\BasicMeasures#1 Table
5 \Univariate#1\ByGroup1#1\MSRP#1\TestsForLocation#1 Table
6 \Univariate#1\ByGroup1#1\MSRP#1\TestsForNormality#1 Table
7 \Univariate#1\ByGroup1#1\MSRP#1\Quantiles#1 Table
8 \Univariate#1\ByGroup1#1\MSRP#1\ExtremeObs#1 Table
9 \Univariate#1\ByGroup1#1\MSRP#1\CDFPlot#1 Dir
10 \Univariate#1\ByGroup1#1\MSRP#1\CDFPlot#1\CDFPlot#1 Graph
```

输出 4.7 显示了 Univariate#1 文件夹的列表。此列表是通过提交程序 4.9 生成的。省略路径名意味着您要列出当前目录的所有子文件夹。如果您未更改当前目录（且尚未提供更改方法），则当前目录为根目录，因此省略路径名将导致列出整个文档。

### 程序 4.9：整个文档的所有层级

```sas
proc document name=temp(read);
list univariate#1 / levels=all;
run;
quit;
```

最完整的列表，显示文档的所有路径以及每个对象和文件夹的属性和标签，将 LEVELS=ALL 与 DETAILS 选项结合使用。这将在下一节中介绍。

程序 4.9 的输出并不比输出 4.8 更具指导性，因此此处省略。

您可以在 list 命令中包含多个路径名，从而仅列出您认为最感兴趣的项目。有时，您可能想显示隐藏在底部的输出。程序 4.10 使用 mylib.firstdoc 文档展示了一个示例。

### 程序 4.10：列出多个文件夹

```sas
ods html file="program4.10.html";
proc document name=mylib.firstdoc;
title "When you list pathnames separated by a comma, separate tables";
title2 "Are generated";
list freq#1 / levels=3;
run;
quit;
ods html close;
```

请注意，输出 4.8（即程序 4.10 的输出）中有四层深的文件夹。如果您使用了 LEVELS=3，这怎么可能呢？请注意，您是从 \FREQ#1 开始的，其下有三层级，这就是为什么列表中会出现具有四个组件的文件夹。LEVELS=3 是一个不错的选择，在细节和大小之间取得了平衡。随着您熟悉最常使用的 SAS 过程，您将了解哪个 LEVELS= 选项最适合列出您的输出。

### 输出 4.8：列出多个文件夹

*当您用逗号分隔路径名列出时，将生成单独的表*

| 列出的内容：Mylib.Firstdoc\Freq#1 | | |
|---|---|---|
| 排序方式：插入 | | |
| 层级数：3 | | |
| Obs | 路径 | 类型 |
|---|---|---|
| 1 | \Freq#1\Table1#1 | 目录 |
| 2 | \Freq#1\Table1#1\OneWayFreqs#1 | 表 |

| 列出的内容：\Mylib.FirstDoc\Reg#1 | | |
|---|---|---|
| 排序方式：插入 | | |
| 层级数：3 | | |
| Obs | 路径 | 类型 |
|---|---|---|
| 1 | \Reg#1\ByGroup1#1 | 目录 |
| 2 | \Reg#1\ByGroup1#1\MODEL1#1 | 目录 |
| 3 | \Reg#1\ByGroup1#1\MODEL1#1\Fit#1 | 目录 |
| 4 | \Reg#1\ByGroup1#1\MODEL1#1\ObswiseStats#1 | 目录 |
| 5 | \Reg#1\ByGroup2#1 | 目录 |
| 6 | \Reg#1\ByGroup2#1\MODEL1#1 | 目录 |
| 7 | \Reg#1\ByGroup2#1\MODEL1#1\Fit#1 | 目录 |
| 8 | \Reg#1\ByGroup2#1\MODEL1#1\ObswiseStats#1 | 目录 |




## 使用 DETAILS= 选项

您可以通过在 LIST 语句中使用 DETAILS 选项来查看存储的 SAS 输出的其他属性。其中一些详细信息尚未讨论。对于这些信息，也给出了相应的章节。除了 OBS 列（其含义应不言自明）之外，详细列表中各列的描述如下。由于某些列背后的概念将在后面的章节中讨论，因此目前这些列可能不相关。

回顾输出 4.4 中的列表。它没有帮助，因为它不包含关于文件夹内容的读者友好型描述。DETAILS 选项可以弥补这一不足，因为过程提供的默认标签可能有助于回忆文件夹的内容。程序 4.11 演示了与程序 4.6 中相同的 LIST 语句，并使用了 DETAILS 选项。

```
Program 4.11: A Detail Listing of the Univariate Tree, at the Highest Folder Level
ods html file="baobab.html";
title "Simple Detail More Listing";
proc document name=my-lib.more.results(update);
list univariate# / levels=1 details;
run;
quit;
ods html close;
```

输出 4.9 显示了列表。请注意比简单列表中多出的列。

## 输出 4.9：详细列表

![](img/5e72b5a251c4c39180ac865deb58499c_107_0.png)

表 4.1 概述了各列的含义。OBS 和 SIZE in BYTES 的含义应不言自明。在表 4.1 中，输出对象（因此具有自己的标题和脚注等其他属性）的对象已着色。

## 表 4.1：DETAIL 列表输出中各列的含义

| 路径 | 对象的路径名，相对于列表顶部列出的当前文件夹。 |
|------|-----------------------------------------------------------------------------------------------------|
| 类型 | 对象的类型。可能的类型包括： |
| DIR | 目录 |
| TABLE | 输出表 |
| GRAPH | 图形 |
| LINK | 符号链接（在第 10 章“使用链接”中介绍。） |
| REPORT | REPORT 过程的报告表 |
| NOTE | 自由浮动文本注释。（在第 7 章“自定义输出”中介绍。） |
| EQUATION | 专用输出对象。 |
| CROSSTAB | CROSSTAB 类型仅适用于 PROC FREQ TABLE 语句生成的输出对象。 |
| 创建和修改 | 创建和修改此对象的 SAS 日期时间值。 |
| 符号链接 | 如果是链接，则为链接指向的实际对象的路径名。链接在第 10 章中讨论。对于本章中的示例，此列将为空白。 |
| 模板 | 如果输出对象使用 ODS 模板来控制其外观，则在此处提及。模板在第 11 章“使用模板”中讨论。您无需关心模板即可有效使用 DOCUMENT 过程。 |

DETAILS 选项不仅限于 LEVELS=ALL 的情况。它可以与任何级别的列表结合使用。输出 4.7 显示每个文件夹及其默认标签。可以访问此标签使文档列表更易读。某些字段（例如 template）为空白，因为它们适用于输出对象，而不适用于文件夹。

## ORDER= 选项

默认顺序是按条目添加到文档的顺序列出文档。可以通过使用 ORDER=INSERT 指定此顺序，也可以完全省略 ORDER 选项。INSERT 是默认值。

ORDER=ALPHA 按路径名按字母顺序显示列表。在输出文件夹中查找特定过程时，此选项特别有用。例如，如果按字母顺序显示路径，则更容易查看 fit\weight 输出。

ORDER=DATE 按创建日期按升序显示。

对于前五章中概述的示例，ORDER=DATE 生成的输出与 ORDER=INSERT 等效，因为输出是按创建顺序插入的。如果通过 MOVE 或 COPY 语句更改默认顺序，这两种顺序可能不同。

程序 4.12 显示了一些选项。没有使用降序的选项。ORDER 始终是升序。

顺便提一下，程序 4.12 为每个 LIST 语句输出使用不同的标题。此方法有效，因为 DOCUMENT 过程是交互式的，并且可以支持多个 RUN 组。这也意味着您可以为每个 RUN 组添加不同的标题。这并非 DOCUMENT 过程特有的功能，而是 RUN 组的一般功能。

```
Program 4.12: Possibilities for the ORDER= Option
ods html file="program 4.12.html";
proc document name=temp;
title "Alpha Order";
list /levels=1 details order=alpha;
run;
title "Insert Order";
list /levels=1 details order=insert;
run;
title "Date Order";
list /levels=1 details order=date;
run;
quit;
ods html close;
```

## BYGROUPS 选项

您已学习如何以不同详细级别创建列表，从最低详细级别的文件夹顶级列表，一直到每个路径及其每个详细信息的完整列表。在此过程中，您了解到添加 DETAILS 选项可以帮助您理解文档的内容。

BYGROUPS 是另一个使审阅输出更轻松的选项。顾名思义，仅在使用 BY 组处理来创建存储在文档中的 SAS 输出时才可用。当将 BYGROUPS 选项添加到 LIST 语句时，系统会为每个 BY 组变量添加一个额外列。

仅当列出包含输出对象的目录树级别时，使用 BYGROUPS 选项才会生成输出。因此，为确保捕获所有输出，最安全的做法是将其与 LEVELS=ALL 选项结合使用。

```
Program 4.13: Entire Document Listing Including BY-Group Variables
ods html file="program4_13.html";
proc document name=mylib.morecars(read); 1
title "Univariate Output";
list univariate /levels=all bygroups; 2
run;
quit;
ods html close;
```

- 程序 4.13 说明以只读模式运行 DOCUMENT 过程。这确保不会意外修改任何内容。在运行 LIST 和 REPLAY 操作时，这是一个有用的选项。

- BYGROUPS 选项指示 LIST 语句显示携带 BY 组信息的输出对象。使用 BYGROUPS 选项时，仅显示输出对象。请回顾，输出对象可以是 TABLE、GRAPH、CROSSTAB、REPORT 或 EQUATION 类型。只需识别输出对象即可。本书中的大多数示例将涵盖 TABLE 和 GRAPH。就 DOCUMENT 过程而言，处理一个输出对象与处理任何其他对象一样容易。生成 BY 组的代码是程序 3.4 中的第一个 REG 过程。

输出 4.10 显示输出对象及其 BY 组变量。这使得识别和检索相关输出变得非常容易。

## 输出 4.10：显示输出对象的 BY 组变量

| Obs | 路径 | 类型 | 源 | 类型 |
|---|---|---|---|---|
| 1 | \Univariate#1\ByGroup#1\1MSRP#1\Moments#1 | 表 | 亚洲 | SUV |
| 2 | \Univariate#1\ByGroup#1\1MSRP#1\BasicMeasures#1 | 表 | 亚洲 | SUV |
| 3 | \Univariate#1\ByGroup#1\1MSRP#1\TestsForLocation#1 | 表 | 亚洲 | SUV |
| 4 | \Univariate#1\ByGroup#1\1MSRP#1\TestsForNormality#1 | 表 | 亚洲 | SUV |
| 5 | \Univariate#1\ByGroup#1\1MSRP#1\Quantiles#1 | 表 | 亚洲 | SUV |
| 6 | \Univariate#1\ByGroup#1\1MSRP#1\ExtremeObs#1 | 表 | 亚洲 | SUV |
| 7 | \Univariate#1\ByGroup#1\1MSRP#1\CDFPlot#1\CDFPlot#1 | 图形 | 亚洲 | SUV |
| 8 | \Univariate#1\ByGroup#1\1Weight#1\Moments#1 | 表 | 亚洲 | SUV |
| 9 | \Univariate#1\ByGroup#1\1Weight#1\BasicMeasures#1 | 表 | 亚洲 | SUV |
| 10 | \Univariate#1\ByGroup#1\1Weight#1\TestsForLocation#1 | 表 | 亚洲 | SUV |
| 11 | \Univariate#1\ByGroup#1\1Weight#1\TestsForNormality#1 | 表 | 亚洲 | SUV |
| 12 | \Univariate#1\ByGroup#1\1Weight#1\Quantiles#1 | 表 | 亚洲 | SUV |

相比之下，程序 4.14 显示不带 BYGROUPS 选项的相同列表。

```
Program 4.14: Without the BYGROUPS Option
proc document name=mylib.firstdoc;
ods html file="example4_14.html";
title "No By Groups in listing";
list univariate / levels=all;
run;
```

这将生成输出 4.11（摘录）。尽管文档仍保留 BY 组信息，但输出 4.9 不提供用于澄清的列。为确保您的列表显示 BY 组变量，请使用 BYGROUPS 和 DETAILS 选项中的一个或两者。两者的区别在于，BYGROUPS 仅显示输出对象，并将每个 BY 组放在表格的单独列中。DETAILS 选项将 BY 组显示为单个文本字段，如输出 4.7 所示。

## 输出 4.11：不带 BYGROUPS 选项显示分组输出

| Obs | 路径 | 类型 |
|---|---|---|
| 1 | \Univariate#1\ByGroup#1# | 目录 |
| 2 | \Univariate#1\ByGroup#1\1MSRP#1 | 目录 |
| 3 | \Univariate#1\ByGroup#1\1MSRP#1\Moments#1 | 表 |
| 4 | \Univariate#1\ByGroup#1\1MSRP#1\BasicMeasures#1 | 表 |





## 警告：BYGROUPS 选项可能不显示输出

![](img/5e72b5a251c4c39180ac865deb58499c_112_0.png)

如果所选路径中没有携带 BY 组的输出对象，使用 BYGROUPS 选项将不会产生任何输出。因此，如果您的文档程序没有产生任何输出，请验证您是否使用了 LEVELS=ALL 并省略 BYGROUPS 选项。如果重新插入该选项导致输出消失，那么您就找到了问题所在。

```
Program 4.15: No Output
/* write access mode ensures that you start with an empty document */
ods document name=explore(write);
proc univariate data=sashelp.retail;
run;
ods document close;
proc document name=explore;
list /levels=all details bygroups;
run;
quit;
```

在此示例中，DOCUMENT 过程代码不产生输出，因为没有使用 BY 组变量创建的输出对象。

如果文档中有些输出对象带有 BY 组，有些没有，则 LIST 语句将仅列出带有 BY 组的对象，如程序 4.16 所示。

```
Program 4.16: Only Output with BY-Groups is shown
ods html file="program4_16.html";
proc document name=mylib.firstdoc;
list /bygroups levels=all;
run;
ods html close;
```

输出摘录如输出 4.12 所示。LIST 语句未列出 FREQ 过程的任何对象，这些对象确实使用了 BY 组变量。

### 输出 4.12：列出带有 BY 组的输出对象（摘录）

无 FREQ 过程输出

| 观察数 | 路径 | 类型 |
| --- | --- | --- |
| 18 | Univariate#1\ByGroup#2\1\Age#1\TestsForLocation#1 | Table M |
| 19 | Univariate#1\ByGroup#2\1\Age#1\Quantiles#1 | Table M |
| 20 | Univariate#1\ByGroup#2\1\Age#1\ExtremeObs#1 | Table M |

列出的：Mylib.Firstdoc  
排序方式：插入  
层级数：全部

| 观察数 | 路径 | 类型 | 性别 |
| --- | --- | --- | --- |
| 1 | Reg#1\ByGroup#1\1\MODEL1#1\Fit#1\Weight#1\NObs#1 | Table | F |
| 2 | Reg#1\ByGroup#1\1\MODEL1#1\Fit#1\Weight#1\ANOVA#1 | Table | F |
| 3 | Reg#1\ByGroup#1\1\MODEL1#1\Fit#1\Weight#1\FitStatistics#1 | Table | F |

## 使用 WHERE= 子句有条件地查看文档

DOCUMENT 过程的 WHERE 语句（SAS 9.2 中的新增功能）使管理大型文档列表以及重播文档变得更加容易。您可以有条件地控制将列出目录树的哪些子集。WHERE 语句使用与 SAS DATA 步中的 WHERE 语句类似的语法。WHERE 子句可以应用于 LIST 语句中的目录。它们也可能应用于 REPLAY、COPY TO、DELETE 和 MOVE TO 语句。

## WHERE 变量

| 变量 | 描述 |
| --- | --- |
| _CDATE_ | 创建日期 |
| _CDATETIME_ | 创建日期/时间 |
| _CTIME_ | 创建时间 |
| _LABELPATH_ | 路径名，LABEL 格式 |
| _LABEL_ | 对象标签 |
| _MDATE_, _MDATETIME_, _MTIME_ | 类似于 Cdate 变量，但涵盖修改时间。 |
| _NAME_ | 当前条目的名称。名称是路径名中最右边的条目。 |
| _PATH_ | 当前条目的路径名 |
| _SEQNO_ | 当前条目的序列号 |
| _TYPE_ | 对象类型：TABLE 或 DIRECTORY |
| _MAX_ | 参见第 5 章，“REPLAY 语句”。 |
| _MIN_ | 参见第 5 章，“REPLAY 语句”。 |
| _OBS_ | 观察编号 |
| Variable name | 变量名。输出对象中的任何变量名都可以使用。 |

_MAX_、_MIN_、_OBS_ 和变量名关键字将在第 5 章“REPLAY 语句”中讨论。

## 示例

程序 4.17 演示了如何查找与变量 Height 相关的所有分析。在此示例中，只有 univariate#1 文件夹包含变量 Height 的路径。请注意，在所有这些示例中，都需要插入显式路径名，因为 WHERE 选项需要一个路径。还要注意，问号 (?) 是包含运算符。此外，插入符 (^) 位于 LIST 语句和选项之间，不表示否定。在此上下文中，它表示当前目录。

当使用 WHERE= 子句从当前目录开始搜索时，必须提供路径。您不能将路径留空以默认使用当前目录。因此，如果您想将当前目录用作 WHERE= 子句的基路径，则必须包含当前目录的标记。此标记是插入符。

### 程序 4.17：使用 WHERE= 选项选择输出的示例

```
ods html file="program4_17.html";
proc document name=mylib.quickstart(read);
/* searching for a path name */
title "LIST 1: Output Objects Pertaining to Vehicle Weight";
list ^(where(_path_ ? "Weight")) / levels=all;
run;

title "LIST 2: Listing of Tables";
list ^(where(_type_ = "Table")) / levels=all;
run;

title "LIST 3: All Tables and Graphs";
list ^(where(_type_ in ("Table","Graph"))) / levels=all bygroups;
run;

title "LIST 4: Using BY-Group variable as a search parameter";
list ^(where(_type_ = "Table" and Origin="Asia")) / levels=all
   bygroups;
run;
quit;
ods html close;
```

输出 4.13 显示了 LIST 1 的输出。其他输出在概念上类似。使用 LIST 语句和 WHERE 语句，您可以创建许多有用的输出组合列表。在下一章“REPLAY 语句”中重播实际输出时，这些列表可以充当目录。LIST 语句也可用作输出的预览器。有了目录，您可以更有信心地确保您的报告将包含您想要的精确展示内容，且不包含其他内容。

输出 4.13 显示了 LIST 3 的表格。

### 输出 4.13：使用 WHERE 子句获取表格子集的结果

LIST 1：与车辆重量相关的输出对象

列出的：MyLib.Quickstart(where=(_path_ contains 'Weight'))  
排序方式：插入  
层级数：全部

| 观察数 | 路径 | 类型 |
| --- | --- | --- |
| 1 | \Univariate#1\ByGroup#1\Weight#1 | Dir |
| 2 | \Univariate#1\ByGroup#1\Weight#1\Moments#1 | Table |
| 3 | \Univariate#1\ByGroup#1\Weight#1\BasicMeasures#1 | Table |
| 4 | \Univariate#1\ByGroup#1\Weight#1\TestsForLocation#1 | Table |
| 5 | \Univariate#1\ByGroup#1\Weight#1\Quantiles#1 | Table |
| 6 | \Univariate#1\ByGroup#1\Weight#1\ExtremeObs#1 | Table |
| 7 | \Univariate#1\ByGroup#2\Weight#1 | Dir |
| 8 | \Univariate#1\ByGroup#2\Weight#1\Moments#1 | Table |
| 9 | \Univariate#1\ByGroup#2\Weight#1\BasicMeasures#1 | Table |

## 插曲

在深入 WHERE= 语句之前，是时候停下来看看，如果没有 DOCUMENT 过程，您所完成的工作将非常困难。您已将所有输出存储在文档中，而不是立即打印出来，您可能想知道为什么要多此一举。希望，程序 4.15 已经让您相信这种方法的优点。DOCUMENT 过程允许您提取感兴趣的输出列表，即使 SAS 未存储它们或未将它们相邻打印。此外，您可以随时获取此列表（以及伴随的图表），而无需重新运行原始分析。使用 WHERE= 语句，您可以随时调用所有输出，并按任何子集或任何顺序打印。

在下一章中，这个完全相同的 WHERE= 子句（稍作修改）将允许您重播文档中的所有图表。

您可以使用任何路径作为搜索的起点。程序 4.18 演示了如何获取 TEMP2 文档中 UNIVARIATE 文件夹内所有 CDFPLOT 对象的列表。TEMP2 文档在程序 4.8 中定义。

### 程序 4.18：使用特定路径

```
ods html file="program_4.18.html";
title "Using SAS statements to Find Cumulative Distribution Plots";
proc document name=temp2;
   list univariate#1(where=(_name_='CDFPlot')) / levels=all bygroups;
   run;
quit;
ods html close;
```

输出 4.14 是符合条件的所有图表的列表。它也是一个有用的目录，因为列出了所有 BY 组，因此您知道哪个图表是哪个。

### 输出 4.14：使用 WHERE= 选项查找特定展示项

![](img/5e72b5a251c4c39180ac865deb58499c_117_0.png)





## 调试 WHERE= 子句

如前所述，如果从带有 BYGROUP 选项的 LIST 语句中删除 LEVELS=ALL 选项，该语句可能不产生任何输出。同样，在使用 WHERE= 子句时，使用 LEVELS=ALL 选项更安全，以便将整个文档包含在搜索中。

在程序 4.19 中，用户希望列出 WORK.CARS 中与 WEIGHT 变量相关的所有目录（此数据集由快速入门指南中的程序 1.1 生成）。

```
Program 4.19: When WHERE= Statements Fail
proc document name=mylib.quickstart;
/* type here refers to a data set variable, NOT the document variable object type. */
/* the lack of underscore means data set variables */
/* list unrestricted where=(type='Weight'); */
run;
quit;
```

程序 4.20 不产生任何输出。要查看问题，请删除 WHERE= 子句以查看列出的路径名的不受限制目录。程序 4.20 演示了这一点。

```
Program 4.20: Debug by Removing the WHERE= Clause
proc document name=mylib.quickstart;
list unrestricted /levels=1;
run;
```

| 调试 |
|---|
| 列出的内容: Mylib.Quickstart\Univariate#1 |
| 排序方式: 插入 |
| 层级数: 1 |
| 观察数 | 路径 | 类型 |
| 1 | ByGroup#1 | 目录 |
| 2 | ByGroup#2#1 | 目录 |
| 3 | ByGroup#3#1 | 目录 |
| 4 | ByGroup#4#1 | 目录 |
| 5 | ByGroup#5#1 | 目录 |
| 6 | ByGroup#6#1 | 目录 |

如果没有 WHERE= 子句，LIST 语句显示此级别没有输出对象，因此无可测试的内容。数据集变量仅可在输出对象上的 WHERE 子句中进行测试。

如果您想获取与变量 WEIGHT 相关的所有输出对象列表，一种方法是使用程序 4.21。

```
Program 4.21: Corrected Version
proc document name=mylib.quickstart;
list unrestricted where=(upcase(_path_) ? 'WEIGHT') / levels=all;
run;
quit;
```

另一种思考方式是，_path_ 变量仅会创建到 LEVELS= 命令指定的深度，而 LEVELS=1 未指定足够深的层级以查看任何输出对象。

使用 WHERE= 语句时需谨慎。为确保子句搜索整个文档树，通常明智的做是将 LEVELS=ALL 与 WHERE= 子句结合使用。

## WHERE= 子句与 ODS 名称

在第 2 章中，您了解到 ODS 创建的每个对象都有一个名称。此 ODS 名称位于每个路径的最右侧部分，可以直接进行测试，而无需对整个路径使用 Contains 运算符。程序 4.22 列出所有名为或包含标记 FitStatistics 或 ParameterEstimates 的条目。

```
Program 4.22: Two Equivalent Ways of Searching for an Output Object
proc document name=mylib.firstdoc;
/* tomahawk */
list reg2 / where=(_NAME_ in ('FitStatistics','ParameterEstimates'));
/* tomahawk */
list reg2 / where=(_path ? 'FitStatistics' || _path ? 'ParameterEstimates'));
run;
quit;
```

在此代码中测试 _NAME_ 时，您实际上只是在测试路径名的最右侧组件。上述两种版本均可找到名为 FitStatistics 和 ParameterEstimates 的输出对象。但是，直接测试 _NAME_ 在语法上更简单。

## 与 ODS SELECT 和 EXCLUDE 语句的比较

程序 4.20 展示了另一种选择和排除输出的方法。回顾第 3 章“ODS DOCUMENT 语句”中提到的以下语句：

```
ODS DOCUMENT SELECT fitstatistics parameterestimates;
```

在运行 REG 过程时，如果在开放代码中执行此语句，它将限制输出到文档，并且只有 ODS 名称为 FitStatistics 或 ParameterEstimates 的输出才会被存储。REG 过程运行后，您必须记住重置 SELECT 和 EXCLUDE 列表，以确保包含其他过程的所有输出。

与其承受记住哪些 SELECT 和 EXCLUDE 列表生效的负担，不如直接将所有输出保存到文档，然后稍后使用 WHERE= 语句限制输出？使用 WHERE= 子句的重放会产生相同的输出，且不会丢失任何工作。

## _LABELPATH_ - 自行承担风险

_LABELPATH_ 文档变量非常实用，但请注意其在不同区域设置内部及之间的局限性。

ODS 文档对区域设置敏感。如果在单个区域设置中创建和重放文档，这不应构成问题。但是，如果将文档传递给另一区域设置的团队成员，他们可能无法始终可靠地在其上进行搜索。

如《Output Delivery System: The Basics and Beyond》中所述，_LABELPATH_ 中的标签可能因国家和区域设置而异。例如，UNIVARIATE 过程的 moments 对象在法语中会有一个名称，在中文中会有另一个名称。但是，moments 的 ODS 名称无论区域设置如何均为英文。因此，作者建议，如果您计划与不同区域设置的 SAS 用户共享文档，请使用 _PATH_ 进行子集化，而不是使用 _LABELPATH_。_LABEL_ 变量将在本章后面介绍 SETLABEL 语句的部分中讨论。程序 4.23 演示了在 _LABELPATH_ 变量上进行子集化。

```
Program 4.23: Searching on _LABELPATH_
ods document name=explorer(write);
/* write mode used because the aim is to start
from scratch with an empty document */
proc univariate data=sashelp.retail;
run;
ods document close;
proc document name=explore;
list ^(where=(_labelpath_ ? "The Univariate Procedure"));
run;
quit;
```

避免在标签上搜索的原因是，标签在不同区域设置中不保证相同。但是，如果阅读文档的所有人都在同一国家，那么应该问题不大。

有关更多信息和 WHERE= 子句处理的示例，请参阅 ODS 文档技巧表，该技巧表出现在 SAS 支持网站的知识库聚焦领域部分中。技巧表还提供了用于 WHERE= 子句处理的所有特殊文档变量的完整列表。

## SETLABEL 语句

现在您已经学会了如何使用 WHERE 语句在大型文档列表中导航，但这只赢得了一半的战斗。另一半是记住最初为什么保存输出！SETLABEL 可以通过为您提供空间来添加关于创建输出文件夹的原因，或一个报告的输出可能与另一个报告的输出有何不同的注释，从而提供帮助。

SETLABEL 语句通过提供描述性标签使您的列表更易于阅读。标签遵循 SAS 其他区域中标签的相同规则。长度限制为 256 个字符。

由 SETLABEL 语句创建的标签可以通过使用 _LABEL_ 文档变量作为 WHERE= 选项语句的输入。

### SETLABEL 语句的语法

```
SETLABEL path quoted-string;
```

引用的字符串可以是单引号或双引号，因此如果需要，可以使用宏变量替换。

下面的程序 4.24 分配了一些更具描述性的标签并显示列表。

```
Program 4.24: Assigning Labels
ods html file='program4_24.html';
proc document name=mylib.firstdoc;
setlabel reg1 'Model is weight = height + error, by sex ';
setlabel reg2 'Same Model as Reg1 but includes all tables';
list / details _levels=1;
run;
ods html close;
```

- 必须使用 DETAILS 选项才能在列表中查看标签。为简洁起见，输出中省略了一些列。如果您想知道如何修改文档列表中显示的列，请注意宏 %thin_list 会创建类似于输出 4.16 中的详细列表。%restore_list 恢复原始列。这些宏的代码包含在本书作者页面的示例代码和数据中。

使用 DOCUMENT 过程而不是电子表格文件等外部方法来管理输出的一个原因是，大多数操作系统不会自动提供目录或单个输出的标签。

输出 4.16: 带标签的文档详细列表





## 标记目录

列出：\Mylib.Firstdoc\
排序方式：插入
级别数：1

| 路径 | 类型 | 字节大小 | 模板 | 标签 |
|---|---|---|---|---|
| \Univariate#1 | 目录 | | | 单变量过程 |
| \Freq#1 | 目录 | | | 频数过程 |
| \special#1 | 目录 | | | 与 SASHELP.AIR 相关的所有分析 |
| \Reg#1 | 目录 | | | 模型为 weight = height + error，按性别分组 |
| \Reg#2 | 目录 | | | 与 Reg#1 相同的模型，不按性别分组 |

## 使用 SETLABEL= 标记整个文档

程序 4.25 演示了 SETLABEL 也可以标记整个文档，就像 DOC 语句中的 LABEL= 选项或 PROC DOCUMENT 语句中的 LABEL= 选项一样。

## 绝对路径名和相对路径名

本示例还介绍了绝对路径名。绝对路径名只是一个反斜杠，后跟文档名，再后跟该文档内的路径名。绝对路径名 \mylib.firstdoc\ 指定 MYLIB.FIRSTDOC 的根目录。如果当前文档由 DOCUMENT 过程的 NAME= 选项指定，则根目录可以写为 \。简而言之，任何以反斜杠开头的路径都是绝对路径名。

相对路径名没有前导反斜杠。因此，它是相对于当前目录进行解释的。如果当前目录是 \snapshot#1，相对路径是 reports#1，则等效的绝对路径名是 \snapshot#1\reports#1。

绝对路径名的一个应用是标记文档，即使它不是当前文档或不存在当前文档。

## 程序 4.25：SETLABEL 也可以将文档整体标记

```
ods html file='program_4.25.html';
proc document ;
/* no current document needed for this example */
/* setlabel \mylib.firstdoc\ First Document : Analysis of SASHELP.CLASS; */
setlabel \mylib.quickstart\ Quick Start : Analysis of SASHELP.CARS;
doc;
run;
quit;
ods html close;
```

## 重要：标签不是标题

![](img/5e72b5a251c4c39180ac865deb58499c_125_0.png)

标签是元数据。不要混淆对象标签（即使用 SETLABEL 创建的标签）与 SAS TITLE_n 语句中的标题。这些标签永远不会出现在 TITLE_n 标题中。

虽然路径标签（或简称标签）是元数据，但它们可以在某些显示元数据的文件格式中出现。一个示例是 PDF 目标。在这种情况下，标签可以作为 PDF 内位置的书签出现。

您可以根据使用 SETLABEL 语句创建的标签进行搜索。如程序 4.26 所示，编写 WHERE 子句以搜索文档：

```
Program 4.26: Searching by Label
ods html file="program4_26.html";
proc document name=mylib.firstdoc;
setlabel first _First Attempt;
list ^(where=(_label_="First Attempt"));
run;
quit;
```

您可能会发现这比搜索 ODS 名称更容易，因为标签可以反映您的偏好或您团队的命名约定。

## 输出 4.17：带有特定标签的所有对象

![](img/5e72b5a251c4c39180ac865deb58499c_125_1.png)

该列表仅显示名为 First Attempt 的文件夹。这不包括其子文件夹。出于设计考虑，文件夹的标签绝不会以任何方式影响其子文件夹的标签。程序 4.27 所示的 FREQ#1 文件夹的详细列表证明了这一点。

```
Program 4.27: Labels of Folders and Subfolders are Independent of One Another
/* program 4.27 */
ods html file="program4_26.html";
title "Labels do not cascade";
proc document name=mylib.firstdoc;
setlabel first _First Attempt;
list ^(where=(_path_ ? 'Freq'))/levels=all details;
run;
quit;
ods html close;
```

输出 4.18 显示了 LIST 语句的输出。

列出：\MyLib.Firstdoc(where=(_path_ contains 'Freq'))
排序方式：插入
级别数：全部

| 路径 | 类型 | 字节大小 | 模板 | 标签 |
|---|---|---|---|---|
| \Freq#1 | 目录 | | | 首次尝试 |
| \Freq#1\Table1#1 | 目录 | | | 表：性别 |
| \Freq#1\Table1#1\OneWayFreqs#1 | 表 | 423 | Base.Freq.OneWayFreqs | 单向频数 |

能够创建自己的标签并使用 WHERE= 选项搜索它们，为组织 SAS 过程输出提供了一个强大的工具。

## 摘要

本章向您展示了如何调用 DOCUMENT 过程以查看其中存储了哪些 SAS 输出。作者认为，管理存储的 SAS 输出与重播它同样重要。输出应该易于查找，并且无需重播也应同样容易确定存储输出的含义和目的。如果您的打印输出将近一千页长，proc document:replay.run.quit; 这句口诀对您帮助不大。

因此，有必要管理打印输出的大小。这的前提是能够列出您计划打印的输出。这就是为什么 LIST 章节出现在 REPLAY 章节之前的原因。

您可以通过多种方式管理列表的大小。您可以仅列出特定文件夹。您可以通过使用 WHERE 语句来选择文件夹位置的子集。最后，您可以使用 LEVELS= 选项控制要显示的文件夹级别数。

您可以使用文档列表来预览您最终将重播的输出，也可以打印 LIST 语句的输出以用作目录，并将其作为报告的一部分。

最后，如果没有一些易于阅读的标签，带有 ODS 名称和许多序列号的列表将难以阅读。SETLABEL 命令将标记任何路径。您必须使用 DETAILS 选项才能在文档列表中查看标签。

LIST 语句将证明对于预览将要重播的内容很有用。您将在下一章中了解 REPLAY 命令。

快速检查答案：所有序列号都是 #1。序列号在井号（#）之后。井号之前的任何数字都是文件夹名称的一部分。例如，BYGROUP31415#1 的名称为 BYGROUP31415，序列号为 1。

# 第 5 章：REPLAY 语句

- 简介
- 重播工作原理
- REPLAY 语句语法
- 重播到所有打开的目标
  - DEST= 选项
- 重播到多个目标
- 按不同顺序重播
  - LEVELS= 选项
- 使用 ACTIVETITLE 和 ACTIVEFOOTN 选项覆盖标题
- 使用 WHERE= 子句重播
- 重播输出对象的子集
- 示例：重新排序 BY 分组的输出
- 使用临时格式重播输出
- 临时格式还是永久格式？
- 摘要

## 简介

REPLAY 语句以多种样式和布局重新创建您的原始输出。REPLAY 语句将文档项存储中的输出发送到 ODS 目标，而无需重新运行原始 SAS 分析。

虽然 SAS 格式及其与文档重播的交互并非 REPLAY 讨论的核心部分，但本章对此进行了探讨，因为用户关心输出重播是否与原始输出忠实一致。格式是该讨论的重要组成部分。文档存储临时格式，并在每次重播文档时在 WORK 库中重建它们。

值得再次强调的是，尽管有各种花哨的功能，使用 DOCUMENT 过程也很简单，如下所示：

```
"proc document; replay; run; quit."
```

## 重播工作原理

为了重播输出对象，ODS 必须组装多个要素。构想重播过程的一种方法是使用图 5.1 中的模型。确实，有少数 SAS 过程不完全遵循此模型。然而，重点是构想一个大多数时间都有效的过程，以便您可以看到每个方面的作用。例如，格式并非字面上与输出对象一起存储。重播输出的外观取决于两个广泛因素：文档本身中存储的内容以及当前 SAS 会话中指定的内容。

从输出对象开始，该模型显示每个输出对象由以表格格式存储的数据组成：使用的模板、标题、脚注、分页符和 SAS 格式。模板可以与文档一起内部存储，也可以存储在 SAS 的单独部分中。ODS 文档存储预格式化数据。也就是说，它存储不带图 5.1 右侧框中样式元素的数据。

图 5.1：REPLAY 重建输出所需的信息

![](img/5e72b5a251c4c39180ac865deb58499c_130_0.png)

预格式化数据就像冻干蔬菜。我感谢 Cynthia Zender 提供以下生动的类比：将其变成精致菜肴取决于您从冰箱中取出时向其中添加了什么。冰箱是您的文档，香料和额外成分是您的样式元素。您可以简单地解冻并上菜；这对应于直接重播。 nevertheless，您也可以添加其他酱汁，或将其与其他菜肴结合。这对应于模板和样式在重播时如何增加文档的外观。

成功以所需外观重播文档的关键在于了解输出的哪些元素存储在文档本身中，哪些元素基于重播时的系统状态。为了填充创建格式化输出所需的详细信息，ODS 使用在执行 REPLAY 语句时生效的模板和样式。通常，对于文档的初学者用户，这些设置与最初将输出发送到 DOCUMENT 目标时使用的设置相同。因此，输出将如同



如果直接打印到目标，也是如此。

例如，您可以使用 FORMAT 过程语句来更改活动格式。有关临时格式的内容请参见本章后面的章节。或者，您可以通过编辑过程模板的列语句来从表中删除一列。

本章展示了通过更改格式并指定不同的样式来更改重播输出外观的示例。修改过程的模板是一个更高级的示例，推迟到第 11 章“使用模板”中介绍。如果您不修改模板和样式，输出将以最初创建时的样子重播。

## REPLAY 语句语法

以下是 REPLAY 语句的语法：

```
REPLAY pathname1 [(where-expression)],
pathname2(where-expression) ,
pathname3(where-expression) , ...
/ options
```

REPLAY 语句具有以下选项：

```
DEST=destination | (destination1 destination2 ...destination)
LEVELS=N|ALL
[ACTIVEFOOTN | ACTFOOTN ]
[ACTIVETITLE | ACTITLE];
```

每个选项将逐一讨论。

## 重播到所有打开的目标

如果您尚未构建 MYLIB.FIRSTDOC 文档，可以先运行程序 3.1，再运行程序 3.4 来创建它。合并后的程序可在本书的 SAS Press 作者页面上找到，网址为 support.sas.com/tuchman。您已经使用不带参数的 REPLAY 语句查看了整个文档的重播。因此，本章的第一个示例向您展示了如何选择单个对象进行重播。

```
Program 3.1: Default Behavior of the REPLAY Statement Is to Replay to all Open Destinations
ods pdf file="programs_1_pdf";
ods html(id=bluesh) file="programs_1.html"
    NEWFILE=NONE;
newfile=none style=htmlblue 1 2
ods html(id=serious) file="chap5_simple.html" style=statistical;
ods tagsets.excelxp file="chap5.xmt";
ods listing close;
proc document name=mylib.firstdoc(read); 3
replay univariate#1 by group 1#1 height moments; 4
run; 5
quit;
ods _all_ close; 6
```

此示例同时打开了多个目标。ODS 文档允许您在不重新运行原始代码的情况下，尝试不同的目标和样式。此示例还包含两个同时打开的 HTML 目标，每个目标都有不同的设置。

- 1 NEWFILE=NONE 将所有输出发送到指定的 HTML 文件，而不尝试为每个过程创建单独的文件。

STYLE= 语句以 HTML 样式作为参数。您可以编写自己的样式，也可以使用 SAS 提供的样式。为了专注于文档而非 ODS 样式代码，讨论仅限于随 SAS 标准安装提供的样式。如果您精通 ODS 并了解如何编写自己的样式，并能确保您的样式正确放置在 ODS PATH 上，请随时使用它们来代替标准 SAS 样式。自定义样式将增强您使用 ODS 文档的能力。

在此示例中，请注意，更改单个关键字（尤其是 STYLE= 选项后的样式名称）可以增强文档的外观。当然，使用样式不需要 ODS 文档。但是，ODS 文档设施使您更容易尝试多种样式，以找到适合您消息的呈现语句。

本书提到的 ODS 样式列在附录中。

- 2 此语句完成了该程序中所有 ODS 目标的打开。此处使用的 ODS 目标包括两个 HTML 文件（各带有自己的样式）、一个 PDF 目标，以及一个使用 TAGSETS.EXCELXP 目标的电子表格目标。您可以同时打开同一 ODS 目标的两个不同版本，前提是它们通过此 ID= 语句加以区分。请注意，ID= 值不带引号。

- 3 以只读模式打开文档 mylib.firstdoc。这禁止对文档进行任何更改。

REPLAY 语句现在将把所有输出重播到所有打开的目标。请注意，DOCUMENT 过程能够使用同一个表，为不同目标创建同样输出的不同样式版本。

RUN 语句至关重要。如果没有 RUN 语句，示例将不产生任何输出！要创建输出，DOCUMENT 过程需要一个完整的 RUN 组。RUN 组已在上一章中讨论过。

```
ods document> File=file;
proc document;
list;
run;

replay;
run; /* both run statements are needed */
/* ODS Document close;
```

ODS_ALL_CLOSE; 语句关闭所有输出，并替代三个单独的 CLOSE 语句。如果需要，请在代码之后提交 ODS LISTING 语句以重新打开列表目标。

输出 5.1 显示了结果。

### 输出 5.1：单个表的多种呈现方式

![](img/5e72b5a251c4c39180ac865deb58499c_134_0.png)

![](img/5e72b5a251c4c39180ac865deb58499c_134_1.png)

![](img/5e72b5a251c4c39180ac865deb58499c_134_2.png)

![](img/5e72b5a251c4c39180ac865deb58499c_134_3.png)

电子表格

HTML 的 HTMLBlue 样式

![](img/5e72b5a251c4c39180ac865deb58499c_134_4.png)

HTML 的统计样式

## DEST= 选项

当您希望更精细地控制将哪些输出发送到哪个目标时，请使用 DEST= 选项。请参考以下示例，该示例以 MYLIB.FIRSTDOC 作为示例文档，展示了 DEST 选项。它展示了如何将相同的输出呈现为不同的输出格式。

## 重播到多个目标

如果您使用 DEST= 选项，而不是将输出打印到所有可用目标，则可以通过将多个目标用括号括起来并用空格分隔，为相同的输出指定多个目标。例如，程序 5.2 将 REG 过程的输出发送到 XML 电子表格和 HTML 目标。这是一个很好的时机来提及，如果您的输出中包含图表，但您的目标不显示图表，则 OUTPUT 目标将忽略它，并等待下一个可以显示的对象。

### 程序 5.2：说明不同的输出格式

```
/* some ODS destinations as program 5.1 */
proc document name=mylib.firstdoc;
replay reg / dest=(tags.excelp html(d=blush));
run;
quit;
```

### 输出 5.2：从多个可能打开的目标中指定两个目标

![](img/5e72b5a251c4c39180ac865deb58499c_136_0.png)

如果目标已打开但未向其发送任何输出，您可能会在日志中看到如显示 5.1 所示的警告。在此示例中，PDF 目标已打开但未接收到任何输出。但是，在此示例中，您的 RUN 组没有问题。

### 显示 5.1：日志警告

```
3657
3658  ods _all_ close;
NOTE: ODS PDF printed no output.
      (This sometimes results from failing to place a RUN statement before the ODS PDF CLOSE
      statement.)
```

## 按不同顺序重播

REPLAY 语句允许在单个命令中将输出发送到多个路径名。例如，您可以使用此方法重新排序或子集化输出。程序 5.3 展示了文档重播，并以不同于存储时的顺序播放信息。

```
Program 5.3: Changing the Order of Replay
ods pdf file='program5_3.pdf';
proc document name=mylib.quickstart;
replay sgpanel, means / dest=pdf;
run;
quit;
ods pdf close;
```

输出现在显示 CONTENTS 过程的变量列表打印在 MEANS 过程之后，尽管它在文档中存储的位置较早。

![](img/5e72b5a251c4c39180ac865deb58499c_137_0.png)

| # | 变量 | 类型 | 长度 | 格式 | 标签 |
|---|---|---|---|---|---|
| 9 | Cylinders | Num | 8 | | |
| 5 | DriveTrain | Char | 5 | | |
| 8 | EngineSize | Num | 8 | | 引擎大小 (L) |
| 10 | Horsepower | Num | 8 | | |
| 7 | Invoice | Num | 8 | DOLLAR8. | |

## LEVELS= 选项

在学习 MOVE 选项后，LEVELS= 选项会变得更有用。

因此，您将在第 6 章“管理文件夹”中看到 LEVELS 语句的示例，该章节将在讨论 COPY TO 和 MOVE TO 语句之后。

本章涵盖常规打印文件夹中所有输出，这是最常见的应用。对于大多数重播应用，只需了解 LEVELS=ALL（即默认值）即可。





## 使用 ACTIVETITLE 和 ACTIVEFOOTN 选项覆盖标题

ACTIVETITLE 和 ACTIVEFOOTN 选项指示 SAS 使用当前 TITLE 和 FOOTNOTE 语句中的标题和脚注，而不是存储在 ODS 文档中的输出所带的标题和脚注。

在讨论使用 OBANOTE 语句对输出进行注释后，这些选项将变得更加有用。本章未显示示例，但在第 7 章“自定义输出”中有所介绍。

## 使用 WHERE= 子句重播

与 LIST 语句类似，在指定文档路径以对 ODS 输出进行子集化时，可以使用 WHERE= 选项。WHERE= 选项的语法在第 4 章“使用 DOCUMENT 过程列出文档”中已讨论。要指定感兴趣的路径，该章还列出了由前导和尾随下划线字符的特殊文档变量。您可以使用这些 WHERE= 子句为 REPLAY 语句选择输出。程序 5.4 演示了如何在路径名上组合 REPLAY 和 WHERE 选项。

```
Program 5.4: Replaying Using the WHERE Option
ods html(id=serious file) program5_4.html style=analysis;
ods pdf file="program5_4.pdf";
ods tagsets.excelxp file="program5_4.xml";
proc document name=mylib.firstdoc(read);
replay reg / dest=tags=excelbp;
run;

replay univariate(where=(_name_ = 'Moments'))
/ dest=html;
run;

replay univariate(where=(_path_ ? 'Height'))
/ dest=html;
run;

replay reg where=(sex='F') / dest=pdf;
run;
quit;
ods _all_ close;
```

请注意，与根本没有 WHERE 选项相比，这样可以更好地控制哪些输出发送到哪些目标。

在程序 5.4 中，REG 过程的输出被发送到电子表格目标，UNIVARIATE 过程的 Moments 输出被发送到 ID=blush 的 HTML 目标，Height 变量的输出被专门发送到 ID=serious 的 HTML 目标，而限制为 Sex=F 的 REG 过程输出被发送到 PDF 目标。请注意 WHERE 选项中 BY 变量 SEX 的用法。仅可在 WHERE 选项中使用原始分析中作为 BY 变量的一个变量。

此规则有个例外。如果要重播的对象是单个输出对象，则可以使用该输出对象中的任何变量作为 WHERE= 选项中的变量。本章后面的程序 5.8 演示了这一点。

## 重播输出对象的子集

SAS 9.3 通过允许重播输出对象的任何部分，扩展了 WHERE= 选项的适用范围。新关键字如下：_MIN_、_MAX_ 和 _OBS_。这些关键字仅用于 WHERE= 表达式。这些新关键字在表 5.1 中定义。此外，这些关键字仅可用于输出对象的 WHERE= 选项。

### 表 5.1：行子集变量

| 变量 | 说明 |
|---|---|
| _MIN_ | 第一个观测值的同义词，即输出中按显示顺序的顶行。_MIN_ 始终等于 1。 |
| _MAX_ | 输出对象中的观测值数量。 |
| _OBS_ | 指要打印的观测值编号。 |
| 变量名 | 存储输出表中的变量名。例如，用于生成输出表的 BY 组变量属于此类别。 |

直观指南可能会使此更清晰。显示 5.2 在实际表格的上下文中展示了这些定义。

### 显示 5.2：行子集示例

![](img/5e72b5a251c4c39180ac865deb58499c_141_0.png)

基本上，对输出对象的行进行子集化可以完全类似于您习惯用于对 SAS 表进行子集化的方式。但是请注意，不支持删除列。要使用此技术，您需要引用输出对象，而不是目录。在程序 5.4 中，要重播的输出对象是 UNIVARIATE 过程的 Height 分位数。有几种方法可以获取这些路径名；对于短作业，最简单的方法可能是使用 LIST 语句，然后将结果剪切并粘贴到代码中。

程序 5.5 演示了如何获取这些路径名。

```
Program 5.5: Replaying the First Row of an Output Object
proc document name=mylib.firstdoc;
title "Replaying Part of an ODS Table";
replay univariate1#bygroup1#Height#1#quantiles
(where=(_obs_ = 1)) / activate;
replay univariate1#bygroup2#Height#1#quantiles
(where=(_obs_ = 1));
run;
quit;
```

这将打印 SEX=F 和 SEX=M 的高度分位数表的第一行。分位数表的布局方式是最大值为第一行，因此它打印最大值。输出 5.4 显示了此效果。

### 输出 5.4：重播第一行

![](img/5e72b5a251c4c39180ac865deb58499c_142_0.png)

如果您不想记住完整的路径名，也可以尝试使用 WHERE= 选项列出路径，如程序 5.6 所示。严格来说，程序 5.6 应该放在 LIST 语句的讨论中，但在重播时，一个常见问题是确保您有有效的对象可重播。使用 LIST 语句可帮助您精确定位文档将重播的内容，当您将 LIST 语句替换为 REPLAY 语句时。暂时，您可以从 LIST 输出中剪切并粘贴，以在 DOCUMENT 过程代码中使用路径名。

### 程序 5.6：重播哪个路径？

```
ods html file=program_5.6.html;
proc document name=my_lib.firstdoc;
title 'Replaying Part of an ODS Table.';
list where=(where=(upcase( path ) ? 'HEIGHT' and upcase( name ) = 'QUANTILES' and upcase( type )='TABLE')) / levels=all bygroups;
run;
quit;
ods html close;
```

ODS 路径名区分大小写；使用 UPCASE 函数可以消除搜索时的顾虑。

### 输出 5.5：使用 LIST 语句获取输出对象的路径

| 列出的内容：MyLib.FirstDoc.Univariate#1(where=(UPCASE(_path_) contains 'HEIGHT' and (UPCASE(_name_)='QUANTILES') and (UPCASE(_type_)='TABLE'))) |
|---|
| 排序方式：插入 |
| 级别数：全部 |
| Obs | 路径 | 类型 | 性别 |
|---|---|---|---|
| 1 | \Univariate#1\ByGroup1\#1\Height#1\Quantiles#1 | 表 | F |
| 2 | \Univariate#1\ByGroup2\#1\Height#1\Quantiles#1 | 表 | M |

程序 5.7 展示了如何在 WHERE= 子句中使用 _OBS_、_MAX_ 和 _MIN_ 来打印表格的最后五行的另一个示例。

```
Program 5.7: Replaying the Last Five Rows of a SAS Table
proc document name=mylib.firstdoc;
title 'Replaying Part of an ODS Table';
replay univariate#1\bygroup1#1\height#1\quantiles#1 (where=(_obs_ >= _max_ - 5));
run;
quit;
```

### 输出 5.6：输出对象的最后五行

UNIVARIATE 过程
变量：Height

性别=F

| 分位数 | 估计值 |
|---|---|
| 50% 中位数 | 62.5 |
| 25% Q1 | 56.5 |
| 10% | 51.3 |
| 5% | 51.3 |
| 1% | 51.3 |
| 0% 最小值 | 51.3 |

## 重播 MEANS 表的部分内容

在程序 5.8 中，PROC MEANS 输出的行被选择性地重播。虽然此示例将使用 OUTPUT 目标再次介绍，但此处也有介绍。此方法很方便，因为当您只想创建输出的子集时，不必经过创建其他 SAS 文件的步骤。此功能是 SAS 9.3 中的新功能。为求多样化，此示例演示了 PDF 输出，尽管此功能与所有目标均等效。

### 程序 5.8：重播输出表的一部分

```
ods pdf file="programs\8.pdf";
proc document name=mylib.quickstart;
replay means\summary(where=(type='SUV'));
run;
quit;
ods pdf close;
```

输出 5.7 中的 PDF 输出显示，仅生成与 SUV 相关的输出。请注意，程序 5.8 使用了“type=SUV”。在此示例中，变量 TYPE 指输出表中名为 type 的变量。有一个名为 _TYPE_ 的 ODS 文档变量，也可以在 WHERE 语句中使用。

### 输出 5.7：输出 MEANS 过程输出的子集

| 原产地 | 类型 | 观测数 | 变量 | 标签 | 缺失数 | 平均值 | 最大值 | 最小值 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 亚洲 | SUV | 25 | MSRP | | 0 | 29569.00 | 64800.00 | 17163.00 |
| | | | Invoice | | 0 | 26916.48 | 56455.00 | 16949.00 |
| | | | EngineSize | 发动机大小 (L) | 0 | 3.4720000 | 5.6000000 | 2.0000000 |
| | | | Cylinders | | 0 | 6.0000000 | 8.0000000 | 4.0000000 |
| | | | Horsepower | | 0 | 214.1600000 | 325.0000000 | 130.0000000 |
| | | | MPG_City | MPG (城市) | 0 | 17.3200000 | 22.0000000 | 13.0000000 |
| | | | MPG_Highway | MPG (高速公路) | 0 | 21.6800000 | 27.0000000 | 17.0000000 |
| | | | Weight | 重量 (LBS) | 0 | 4108.04 | 5590.00 | 3020.00 |
| | | | Wheelbase | 轴距 (IN) | 0 | 108.0400000 | 129.000000 | 98.0000000 |
| | | | Length | 长度 (IN) | 0 | 184.8400000 | 208.0000000 | 163.0000000 |
| 欧洲 | SUV | 10 | MSRP | | 0 | 48346.00 | 76870.00 | 25995.00 |
| | | | Invoice | | 0 | 44291.30 | 71540.00 | 23969.00 |
| | | | EngineSize | 发动机大小 (L) | 0 | 3.9500000 | 5.0000000 | 2.5000000 |
| | | | Cylinders | | 0 | 7.2000000 | 8.0000000 | 6.0000000 |
| | | | Horsepower | | 0 | 263.1000000 | 340.0000000 | 174.0000000 |

## 重播输出对象部分需要谨慎

在 REPLAY 语句中使用 WHERE= 选项对输出对象进行子集化的方法，在您自己将表导入文档时效果最佳。如果您彻底了解 ODS 用于存储输出的底层表格格式，此技术也能为您带来好处。通常，ODS 以与打印输出不相似的布局存储信息。请考虑程序 5.9，它将 MEANS 过程的输出添加到文档中。

### 程序 5.9：过程代码的存储方式可能与其显示方式不同

```
ods document name=mylib.firstdoc;
proc means data=sashelp.class;
class sex;
run;
ods document close;
ods html file=program5_9.html;
proc document name=mylib.firstdoc;
setlabel means#1 'Demonstration of Subsetting from Chapter 5';
run;
ods output summary=example;
replay means\summary(where=(_obs_ = 1));
run;
ods output close;
quit;
```





proc print data=example;
run;
ods html close;

未指定 WHERE= 选项的输出如 Output 5.8 所示。

### Output 5.8: 如何重播此表格的部分内容?

| 性别 | 观测数 | 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|
| F | 9 | Age | 9 | 13.2222222 | 1.3944334 | 11.0000000 | 15.0000000 |
| | | Height | 9 | 60.5888889 | 5.0183275 | 51.3000000 | 66.5000000 |
| | | Weight | 9 | 90.1111111 | 19.3839137 | 50.5000000 | 112.5000000 |
| M | 10 | Age | 10 | 13.4000000 | 1.6465452 | 11.0000000 | 16.0000000 |
| | | Height | 10 | 63.9100000 | 4.9379370 | 57.3000000 | 72.0000000 |
| | | Weight | 10 | 108.9500000 | 22.7271864 | 83.0000000 | 150.0000000 |

虽然此表看似有 6 行 8 列，但内部表并非以这种方式存储。共有两个观测值，一个对应 Sex='F'，另一个对应 Sex='M'。因此，Program 5.9 的输出实际上只是 Sex="F" 的块。此外，此处列出的变量并非单独存储在某一行中，而是作为列存储。因此，无法使用 _MIN_、_MAX_ 或 _OBS_ 关键字对表进行子集化，以便仅获取 variable='Height' 的信息。

故事的寓意很简单：只有在你创建了表格，或对 SAS 用于存储表格输出的布局非常熟悉时，才使用这些变量。你需要能够指定适当的行。对于某些应用，通过 OUTPUT 目标将数据发送到数据集是更自然的方法。如果表格无法通过常见名称的变量（如 TYPE）轻松寻址，则尤其如此。OUTPUT 目标在第 8 章“导出到数据集”中介绍。

## 示例：重新排序 BY 分组的输出

在之前的示例中，你学习了如何将 SAS 输出保存到 ODS 目标并稍后重播。但这些示例中的大部分实际上涉及可以在不使用 DOCUMENT 过程的情况下一步完成的操作。如果没有 Document Facility，尝试下一个示例相当具有挑战性。

为了体会现在保存输出、稍后消化和打印所固有的强大功能，请考虑以下内容，这是 SAS 知识库中一篇文章的简化版本。我们的版本省略了 COPY 语句，因为它尚未介绍。

在迄今构建的示例文档中，你已经看到 SAS 将输出存储在 ODS 文档中，每个过程的输出都在其自己的文件夹中。有时，按 BY 变量分组列出所有输出更可取。默认顺序是先按过程，再按 BY 组分组。如果没有 DOCUMENT 过程，要收集变量 SEX='M' 的所有输出，你需要逐个阅读每个过程，并将结果复制粘贴到报告中。这是一个容易出错的过程。更紧凑的方法是 Program 5.10，它先打印 SEX='F' 的所有输出，然后打印 SEX='M' 的所有输出。

### Program 5.10: 跨 BY 组重新排序输出

```
ods html file="programs_5.10.html";
proc document name=mylib.firstdoc;
replay ^(where=(sex='F')) ;
replay ^(where=(sex='M')) ;
run;
quit;
ods html close;
```

要使用 WHERE 语句重播顶级目录，必须显式列出该目录。插入符号 (^) 表示当前目录，即 DOCUMENT 过程启动时的根目录。

试试在没有 DOCUMENT 过程的情况下做到这一点！

## 使用临时格式重播输出

只要模板和样式未被更改，重播的输出将与原始代码生成的输出完全一致。但是，如果输出需要特定格式才能正确显示，则需要小心。请考虑以下示例，该示例使用临时格式保存并重播文档。

使用临时格式创建输出时，它们会与数据一起保存到文档本身中。但是，它们是 *不可见* 保存的，用户无法在文档树中显式访问它们。

Program 5.11 演示了文档重播期间格式的管理方式。

### Program 5.11: 使用临时格式保存文档

```
proc format;
value $dummy 'F'='I'
'M'='O';
run;
ods document name=mylib.smaller(write);
proc sql;
select sex format=$dummy.,name,age,height
from sashelp.class
order by name;
quit;
ods document close;
```

### Output 5.9: 部分列表

### SAS 系统

| 性别 | 姓名 | 年龄 | 身高 |
|---|---|---|---|
| O | Alfred | 14 | 69 |
| I | Alice | 13 | 56.5 |
| I | Barbara | 13 | 65.3 |
| I | Carol | 14 | 62.8 |
| O | Henry | 14 | 63.5 |
| O | James | 12 | 57.3 |

在此示例中，使用写入模式以确保文档中只有一个对象。

关闭 SAS 并重新打开它，以便不再定义临时格式 $dummy.。然后运行 Program 5.12 中的重播代码。或者，如果你知道如何操作，只需从格式目录中删除临时格式即可。

### Program 5.12: 使用临时格式重播文档

```
proc document name=mylib.smaller;
replay;
run;
quit;
```

重播文档 mylib.smaller 时，Display 5.3 所示消息会出现在日志文件中。请注意使用了写入访问模式。如果你想确保文档中唯一的输出是你刚刚运行的代码生成的输出，这对于小示例很有用。

### Display 5.3: 显示从文档解压格式的日志

![](img/5e72b5a251c4c39180ac865deb58499c_148_0.png)

如果当前 WORK 库中已存在名为 $dummy 的格式，则 REPLAY 语句将覆盖它。因此，在管理这些不可见格式时必须小心。无法通过 LIST 语句或其他方法查看这些格式，因为它们存储在文档内部。它们仅在重播时才变得可见。

## 临时格式还是永久格式?

虽然 ODS 文档会保留临时格式，但你应仔细考虑是否要在保存到 ODS 文档的工作中使用临时格式或永久格式。

临时格式的优势在于它们会为你存储在 ODS 文档中。如果其他人接手你的文档，他们不必去查找所需的格式。正确的临时格式将在当前 SAS 会话中重建，并用于所有重播。

相比之下，永久格式不会存储在文档中。因此，在使用 REPLAY 语句时，为了正确生成输出，你必须告知用户定义的格式在文档外部的存储位置。不过，这并不困难。SAS 有出色的格式通信方法，包括格式目录。FORMAT 过程提供 FMTLIB 语句，可轻松显示每个格式的含义。格式还可以通过 CNTLOUT 数据集共享。有关 FORMAT 过程的 SAS 文档以及用于列出格式目录中格式的 CATALOG 过程，请参阅 SAS 文档。

Program 5.12 展示了文档如何隐式存储临时格式，并在重播表格时重新定义它们。

## 使用永久格式的示例

Program 5.13 显示了与 5.12 相同的程序，但使用永久格式。SAS 格式本身是一个单独的主题，已有大量相关著作。如果你不熟悉永久格式的基础知识，SAS 帮助和文档以及 SAS 语言参考：概念是很好的起点。

Program 5.13 展示了如何更改格式以更改重播的外观。当你将工作存储在永久格式中时，更改此格式的值会更改第二次重播的外观。此示例还演示了使用 WHERE=(_OBS_ < 3) 来保持输出简短，以便插图适合页面。

### Program 5.13: 使用永久格式

```
/* Let SAS know that you want to search for formats in MYLIB
before WORK. This gives the permanent format precedence */
options fmtsearch=(mylib library work);
ods html style=highcontrast;
proc format lib=mylib; /* specify LIB= to make format permanent */
value $dummy 'F'='I'
'M'='O';
run;
/* same as program 5.8 */
ods document name=mylib.smaller(write);
proc sql;
select sex format=$dummy.,name,age,height
from sashelp.class
order by name;
quit;
ods document close;
/* first replay */
title 'With original value of MYLIB.DUMMY format';
proc document name=mylib.smaller;
replay sql_results(where=(_obs_ < 3)) / active title;
run;
quit;
```





```sas
/* reformat */
proc format lib=my.lib;
value $dummy F='1:F' M='0:M';
run;
/* second replay */
title 'With new format';
proc document name=mylib.smaller;
replay sql#1\sql_results(where=(_obs_ < 3)) / activetitle;
run;
quit;
```

## 输出 5.10：通过更改格式更改重播

### 使用 MYLIB.DUMMY 格式的原始值

| 性别 | 姓名 | 年龄 | 身高 |
|---|---|---|---|
| 0 | Alfred | 14 | 69 |
| 1 | Alice | 13 | 56.5 |

### 使用新格式

| 性别 | 姓名 | 年龄 | 身高 |
|---|---|---|---|
| 0:M | Alfred | 14 | 69 |
| 1:F | Alice | 13 | 56.5 |

永久格式方法的优点在于，您可以在重播时更改永久格式的定义。这一原则在更改格式 $DUMMY 的简单示例中得到了体现，该格式现在存储在 MYLIB 中。您也可以更改临时格式的定义，但如果您关闭一个会话并在稍后启动另一个会话，重播将继续使用存储在文档中的格式版本。

## 摘要

REPLAY 语句重播您输出的一部分，也可以重播至今已存储的所有内容。单独使用 REPLAY 语句会打印出收集到的全部输出。

与 LIST 语句类似，由 REPLAY 语句生成的输出可以使用 WHERE= 选项有条件地进行子集筛选。WHERE= 选项使用特殊变量，如第 4 章“使用 DOCUMENT 过程列出文档”中所述。本章新增了 _MIN_、_MAX_、_OBS_ 和观察变量名，使您能够重播输出对象的任何行子集。此功能是 SAS 9.3 中的新功能。

重播文档时，SAS 会重新安装将对象保存到 ODS DOCUMENT 目标时生效的任何临时格式。永久格式不会保存到文档中。

相同的输出可以以多种格式打印，例如 PDF、HTML 或 LISTING 等，而且无需重新运行原始分析。

所示示例还表明，您可以重新排列 SAS 通常用于呈现结果的顺序；在此示例中，结果按 BY 组顺序打印，甚至跨过程也是如此。试试不使用 DOCUMENT 过程做到这一点！

# 第 6 章：管理文件夹

- 简介
- ODS 文档文件夹的不同之处
- 绝对路径名
- 相对路径名
- 定位参数
- 当 TO 参数需要序列号时
- WHERE= 子句和目录
- MAKE 语句
- DIR 语句
- RENAME TO 语句
- 重命名文档
- 关于重命名输出对象的警告
- COPY TO 语句
- 一个常见错误
- 使用 LEVELS= 选项进行复制
- MOVE TO 语句
- 使用 DOC 语句浏览文档集合
- LIBRARY= 选项
- NAME= 选项
- DELETE 语句
- 警告：您无法删除当前目录
- HIDE 语句
- 扩展示例
- 使用 LEVELS= 选项进行重播
- 列出系统中的每个文档
- %alldocs 宏参数说明
- 通过图形用户界面管理 ODS 文档。
- 摘要

## 简介

本章概述了 DOCUMENT 过程提供的所有文件夹操作。重构文档可以使重播更轻松。例如，您可以将所有相关输出放入单个文件夹中，以便为报告重播整个单元既快速又简单。

在本章中，您将看到与导航文件系统一章典型的操作。有可用于复制、移动、删除和重命名文件夹和对象的语句。一个重要的区别是对象的顺序很重要，因为 DOCUMENT 过程必须按顺序重播文件夹。与重播顺序相关，还介绍了 HIDE 和 UNHIDE 语句。这些语句防止文档的某个部分被重播。

除了管理文档中的文件夹外，您还需要一些语句来整体管理文档集合。为此，有 DOC 语句。DOC 语句可能看起来像第 3 章“The ODS DOCUMENT Statement”中 ODS DOCUMENT 语句的缩写，但请勿将两者混淆。它们完全不同。DOC 语句是 DOCUMENT 过程的一部分。

本章以两个扩展示例结束，应用了本章和前面章节中讨论的所有技术。

## ODS 文档文件夹的不同之处

如在第 3 章“The ODS DOCUMENT Statement”中所见，SAS 输出根据过程名称排列在文件夹和子文件夹中。您可以创建自己的文件夹。用于操作文件夹的语句与您在其他地方学过的类似文件导航语句完全类似。但是，就文档而言，存在几个重要的区别。

## 绝对路径名

绝对路径名的语法如下：

```
\<libname>.<memname>\<path>
```

例如，\MYLIB.FIRSTDOC\univariate#1\ 指定了 MYLIB.FIRSTDOC 文档中路径 \univariate#1\ 的绝对路径名。在处理涉及非当前文档中路径的语句时，需要使用绝对路径名。如果源路径和目标路径都在当前文档中，则无需使用绝对路径名。在讨论 SASEDOC 引擎时，第 8 章“导出到数据集”中也介绍了绝对路径名。

## 相对路径名

为了减少输入量，许多示例使用相对路径名。DOCUMENT 过程使用路径名的方式与大多数其他计算环境中文件夹的工作方式一致。相对路径名根据当前位置指定路径。相对路径名的特征是*不*以反斜杠开头，而绝对路径名*始终*以反斜杠开头。

相对路径名采用以下两种形式之一：

```
<folder-1>\<folder-2>\...\folder-m
<folder-1>\<folder-2>\...\folder-m \<object>
```

为了查找和重播对象，DOCUMENT 过程会将当前位置的路径名与相对路径名连接起来。

本章中多处给出了相对路径名的示例，仅在*绝对*必要时才使用绝对路径名。

## 定位参数

移动文档文件夹和对象的语句不仅需要目标路径，还需要路径中的位置。使用 DOCUMENT 过程时，您正在为重播安排输出，而重播需要特定顺序。在管理输出时，您必须牢记所需的重播顺序。因此，您必须指定顺序或接受默认顺序。您可以通过在目标文件夹末尾插入本章介绍的语句的结果来完成此操作。

以下语句需要定位参数。斜体语句将在后面的章节中介绍。

```
COPY TO
MOVE TO
LINK TO
IMPORT TO
```

以下定位参数可用：

```
BEFORE=path
AFTER=path
FIRST
LAST
```

指定位置可能有多种方法。如果文件夹为空，FIRST 和 LAST 相同。同样，如果您想将对象放在第三个位置，可以将其放在第二个之后或第三个之前。

关于文件操作的部分提供了这些定位参数的示例。第 8 章“导出到数据集”和第 10 章“使用链接”提供了更多示例。

## 当 TO 参数需要序列号时

如果要将对象放入现有文件夹，TO 参数可能需要序列号。否则，DOCUMENT 过程会创建带有新序列号的新文件夹。这是省略序列号默认为最高可用序列号规则的一个例外。下一节的程序中提供了此示例。

在确立初步概念后，是时候开始使用管理输出的语句了。





## WHERE= 子句和目录

本章中的语句也支持 WHERE= 子句，但请注意 SAS Output Delivery System: 用户指南中的以下警告：

对于 REPLAY 语句，WHERE= 选项适用于目录和输出对象。对于以下语句，WHERE= 选项仅适用于目录：

- COPY TO
- DELETE
- LIST
- MOVE TO

关于目录管理命令中的 WHERE= 子句：这些命令中的目标路径名是所提供的路径名。即使 WHERE= 子句似乎暗示只有子目录会受到命令影响，这仍然成立。您将在程序 6.26 和 6.27 中看到示例。

## MAKE 语句

MAKE 语句在提供的路径中的特定位置创建一个新的空文件夹。

### MAKE 语句的语法

```
MAKE path <, path-2, ...path-n> </ position-argument>;
```

MAKE 语句的一些应用包括创建包含特定类型所有输出的文档。例如，文档可能包含所有图表、所有 TABULATE 过程输出、所有 1996 年的输出以及与项目最终输出相关的所有展品。在接下来的示例中，您将创建一些空文件夹，并使用本章中的其他一些语句向其中添加内容。

使用文件夹而不是将所有内容放在顶级或根文件夹中的一个重要优势是，更容易将相关输出作为一个单元进行操作。

MAKE 语句最简单的用法是在当前路径的末尾创建一个文件夹。当未提供选项时，这就是其行为。在程序 6.1 中，名为 graphs_only 的文件夹被放置在当前路径的末尾，当调用 DOCUMENT 过程时，当前路径设置为根文件夹。

### 程序 6.1：在当前路径末尾创建子文件夹

```
proc document name=mylib.quickstart;
make graphs_only;
* You could also have written the MAKE statement */
/* using the equivalent forms * /
* make 'graphs_only';
* make mylib.firstdoc.graphs_only;
title 'New Folders at End';
list;
run;
quit;
```

如果您希望输出位于当前路径的开头，请使用 / FIRST 选项。程序 6.2 展示了使用 / FIRST 选项在当前路径开头创建文件夹。

提到的等效形式分别使用完整路径名和绝对路径名。这些形式比指定同一目录所需的要长。但是，它们可以出现在宏程序中，或在其他自动生成代码的应用程序中，例如本章末尾的程序 6.35。

### 程序 6.2：在当前路径开头创建子文件夹

```
proc document name=mylib.quickstart;
make us_only / first;
make europe_only / after=us_only;
make asia_only / after=europe_only;
title 'New Folders at Front';
list;
run;
quit;
```

您不仅限于在顶级创建文件夹。您还可以像程序 6.3 所示为任何文件夹创建子文件夹。

在新项目开始时，一项常见任务是检查数据集并评估其是否适合您的目的。您运行的报告可能非常庞大；如果有人询问，您可能需要保存它们并快速回答问题。如果发生这种情况，您可能没有时间重新运行创建报告的分析。DOCUMENT 过程非常适合此类任务。程序 6.3 展示了一个这样的文件夹。您可能有其他构想来构建文件夹，以便最佳访问您的输出。代码中的反斜杠是行 continuation 符。它不打算成为标签的一部分。

### 程序 6.3：在下方路径中创建子文件夹

```
proc document name=new(write);
   make dataquality;
   setlabel dataquality 'Basic reports to assess a new data set \
      such as Freqs, Missing Values, Means';
   make dataquality histograms;
   make dataquality character_vars;
   list / details levels=3;
   run;
   quit;
```

生成的文档显示在输出 6.1 中。为了使输出适合页面，省略了一些列。如果您想了解此操作方法，请参见第 11 章，“使用模板”。

### 输出 6.1：具有多个层级文件夹的空文档

![](img/5e72b5a251c4c39180ac865deb58499c_161_0.png)

文件夹已就位，您可能想知道如何将输出存储到新文件夹中。有几种方法。在将代码发送到 ODS DOCUMENT 目标后，您可以使用 MOVE TO 语句来自定义输出的顺序。这在程序 6.13 中通过使用 COPY TO 和 MOVE TO 语句进行了演示。

在某些应用程序中，在开始工作之前设置文件夹结构很有帮助。例如，一家制药公司可能会像程序 6.4 所示将产品开发工作组织到文件夹中。

### 程序 6.4：在开始工作前设置文档

```
proc document name=mylib.drugs;
   make new_cardiac_drug;
   make cardiac_drug\marketing_surveys;
   make cardiac_drug\clinical_trials;
   make cardiac_drug\clinical_trials\pt_recruitment;
   make new_cholesterol_drug;
   /* etc */
   run;
```

当需要用过程输出填充文档时，请在 ODS DOCUMENT 语句中使用 DIR= 选项，此处作为复习介绍。

### 程序 6.5：使用 DIR= 选项填充文件夹

```
ods document name=mylib.drugs dir=(new_cardiac_drug\marketing_surveys);
/* sas code */
ods document close;
```

## DIR 语句

DIR 语句更改当前文件夹。调用 DOCUMENT 过程时，默认文件夹是根文件夹。与将所有内容存储在根目录相比，将项目存储在文件夹中使文档管理变得容易得多。这是因为移动文件夹更容易，但根目录按定义无法移动。

### DIR 语句的语法

```
DIR <pathname>;
```

如果省略路径名，DIR 语句会将当前路径的绝对路径名打印到打开的 ODS 目标。

DIR 语句更像是更改目录，而不是类似于 DOS 环境中的 DIR。请记住，LIST 语句用于列出它们。程序 6.6 演示了使用相对路径名进行文件夹导航的示例。请记住，两个插入符号 (^^) 表示父文件夹。为了让您看到每个 DIR 语句的效果，每个语句后面都跟着一个没有路径名的 DIR 语句。通常，您不需要像程序 6.6 那样频繁打印当前文件夹。

### 程序 6.6：导航文件夹

```
ods html style=htmlblue;
ods noprint;
options nolyline;
proc document name=mylib.quickstart;

dir univariate;
dir bygroup#1; /* Origin=Asia, type=Hybrid */
dir;
title "Asian Car Wheelbase Data (in inches)";
replay wheelbase/basicmeasures;
run;

title;
dir ^^; /* navigate up to parent folder */
dir; /* show current folder */
run;

title "For SUVs, now... ";
dir bygroup#2; /* Origin=Asia, type=SUV */
dir; /* show folder again */
replay wheelbase/basicmeasures;
run;

/* in one statement, navigate to bygroup3#1; */
dir ^^^bygroup3;
run;

quit;
ods html close;
```

输出的相关部分显示在输出 6.2 中，已为节省空间进行了编辑。请注意文件夹如何出现在要打印的项目上方。这可以使对象在以后更容易找到。

### 输出 6.2：显示导航语句的结果

### 亚洲汽车轴距数据（英寸）

```
Mylib.Quickstart\Univariate#1\ByGroup#1
```

### SAS 系统

| 位置 | | 变异性 | |
|---|---|---|---|
| 均值 | 101.3333 | 标准差 | 5.68624 |
| 中位数 | 103.00000 | 方差 | 32.33333 |
| 众数 | . | 范围 | 11.00000 |
| | | 四分位距 | 11.00000 |

```
Mylib.Quickstart\Univariate#1
```

### 现在针对 SUV...

```
Mylib.Quickstart\Univariate#1\ByGroup#2\1
```

### SAS 系统

| 位置 | | 变异性 | |
|---|---|---|---|
| 均值 | 108.0400 | 标准差 | 7.06800 |

现在您可以创建自己的文件夹。您可能希望重命名它们，甚至重命名 SAS 自动创建的文件夹。





## RENAME TO 语句

RENAME TO 语句可重命名任何文件夹或输出对象。您也可以重命名文档本身。

RENAME TO 语句的语法

```
RENAME path-1 TO path-2
```

## 重命名文档

RENAME 语句的第一个示例，程序 6.7，演示了如何重命名整个文档。即使您没有名为 MYLIB.BIGGER 的文档，此程序也会运行。回顾第 4 章“使用 DOCUMENT 过程列出文档”中提到，PROC DOCUMENT 语句在文档不存在时会创建一个新文档。

```
Program 6.7: Renaming a Document
proc document name=mylib.bigger;
rename mylib.bigger TO Mylib.atomic;
run;
```

RENAME 语句的常见用例是：当您可能有同一文件夹的多个序列号，但希望用不同的名称来记住它们时。

随着项目规模扩大，您会更频繁地需要重命名文件夹。在文档中，您可以重新标记文件夹，如程序 6.8 所示。

```
Program 6.8: Renaming a Folder
ods html file="program6.8.html" newfile=none;
proc document name=show(write);
make folder;
make folder;
make folder/subfolder;
make folder/subfolder; /* will make subfolder#2 */
/* move into folder */
setlabel subfolder#1 "Will you remember what 'subfolder#1' contains?";
setlabel subfolder#1 "Will you remember what 'subfolder#1' contains?";
dir ^^;
title "Before";
list / details levels=2;
run;
proc document name=show(update);
title "After Rename";
rename folder#1 to retail_report ;
setlabel retail_report "Logistics Reports by Region, 2010-2013";
dir retail_report;
rename subfolder#1 to east_region;
setlabel east_region "East Region Reports";
rename subfolder#2 to west_region;
setlabel west_region "West Region Reports";
dir ^^; /* go to parent directory */
list / details levels=2;
run;
quit;
ods html close;
```

在这个小型实验文档 work.show 中，创建了一个文件夹和两个子文件夹。输出 6.3 显示了 RENAME 语句前后两个 LIST 语句的输出。

请注意，第二个 MAKE 语句与第一个相同。这会创建一个同名但带有新序列号的文件夹。虽然您不太可能故意创建两个同名的不同文件夹，但这种情况可能会发生。例如，您可能希望多次运行相同的代码，每次都做微小的修改。

输出 6.3：RENAME 语句前后的输出

| 前 |
|---|
| Work: Show 的列表 |
| 插入顺序 |
| 数量 = 2 |

| 路径名 | 类型 | 大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页 |
|---|---|---|---|---|---|---|---|---|
| sales_2010 | 目录 | | 13AUG2012 11:56:54 | 13AUG2012 11:56:54 | | | | |
| sales_2011 | 目录 | | 13AUG2012 11:56:54 | 13AUG2012 11:56:54 | | | | |
| sales_2010#1 | 目录 | | 13AUG2012 11:56:54 | 13AUG2012 11:56:54 | | | 您还记得子文件夹 #1 包含什么吗？ | |

| 重命名后 |
|---|
| Work: Show 的列表 |
| 插入顺序 |
| 数量 = 2 |

| 路径名 | 类型 | 大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页 |
|---|---|---|---|---|---|---|---|---|
| sales_report | 目录 | | 13AUG2012 11:56:54 | 13AUG2012 11:56:54 | | | 按地区划分的物流报告，2010 年 | |
| sales_report#1 | 目录 | | 13AUG2012 11:56:54 | 13AUG2012 11:56:54 | | | 东区报告 | |
| sales_report#2 | 目录 | | 13AUG2012 11:56:54 | 13AUG2012 11:56:54 | | | 西区报告 | |

程序 6.9 完成了使文档列表更易于阅读的过程。路径名与内容相关，描述性标签填充了详细信息。

### 程序 6.9：使您的文档列表更易于阅读

```
proc document name=show(update);
   rename folder to Cardiac_Drugs;
   dir Cardiac_Drugs;
   rename subfolder#1 to sales_2010;
   rename subfolder#2 to sales_2011;
   setlabel sales_2010 'A0, Much better';
   DIR ^^;
   title "After";
   list / detail levels=all;
   run;
   quit;
   ods html close;
```

重命名文件夹后，序列编号将从 #1 重新开始。在 RENAME 语句的 TO 位置放置序列编号是多余的。输出 6.4 中的日志摘录显示了将标记行更改为 ".TO sales_2010#1" 时的错误消息。

### 输出 6.4：日志错误消息

```
675   rename folder to Cardiac_Drugs;
676   dir Cardiac_Drugs;
677
678   rename subfolder#1 to sales_2010#1;
                                              --
                                              22
                                              200
NOTE: The previous statement has been deleted.
ERROR 22-322: Expecting :.
ERROR 200-322: The symbol is not recognized and will be ignored.
```

### 关于重命名输出对象的警告

重命名文档和文件夹后，下一步逻辑上似乎是重命名输出对象。虽然从技术上讲是允许的，但就本章目的而言，最好不要动输出对象。使用 SAS 过程的输出时，重命名会打破这些表格的标准名称与您的工作之间的关联。例如，如果您将 ParameterEstimates#1 对象重命名为更短的名称（如 Params#1），查看您文档的人可能不会意识到您的对象 Params#1 实际上是 REG 过程的 ParameterEstimates#1 输出。失去这种关联，他们可能无法辨别输出的来源，也无法充分使用这些表格的标准名称。

不要重命名输出对象的最重要原因是标准名称有详细文档，而阅读您代码的人需要费更多努力才能辨别您重命名表格的用途。因此，建议您仅重命名自己创建的文档和文件夹，不要动 SAS 创建的文件夹。

## COPY TO 语句

MAKE 和 DIR 语句是自定义文件组织的一步，它们的工作方式与其他文件系统中的类似命令相同。COPY TO 语句是几个需要定位参数的语句中的第一个。下面显示了复制语句的语法。

COPY TO 语句的语法

```
COPY path <(where-expression)> <, path-2<(where-expression-2)>> <, ...path-n<(where-expression-n)>> TO path </option(s)>;
```

还有一个原则可以帮助您记住 TO 关键字左右两侧的角色区别。

如果 PROC DOCUMENT 语句接受多个逗号分隔的条目，那么其中一个或多个条目可以是 *项目存储库.成员* 名称。这对 TO 左侧的 COPY 和 MOVE 成立。这也对第 10 章“使用链接”中讨论的 LINK TO 语句成立。程序 6.10 演示了备份文档这一至关重要的任务。

```
Program 6.10: Backing Up a Document
proc document name=mylib backup(write);
copy mylib.firstdoc to ^;
run;
quit;
```

DOCUMENT 过程需要一个当前文档，因此它会创建一个空文档来接收 MYLIB.FIRSTDOC 的内容。COPY TO 语句将整个文档复制到当前文件夹。如果您想将所有内容复制到子文件夹而不是根文件夹，请使用程序 6.11，它结合了 MAKE、DIR 和 COPY TO 语句。

```
Program 6.11: Backing Up a Document to a Subfolder
ods html file="program6_11.html";
proc document name=try(write) label="WORK.TRY: Backup of MYLIB.FIRSTDOC";
make old_stuff;
setlabel old_stuff "Original Document used to write book";
dir old_stuff;
copy mylib.firstdoc to ^;
run;
list / levels=2 details;
quit;
ods html close;
```

输出 6.5 显示了新文档，其中 MYLIB.FIRSTDOC 的文件夹结构和内容已完整复制。

输出 6.5：MYLIB.FIRSTDOC 的备份

| 列出: \Work.Try\old_stuff#1 | | |
| 排序方式: 插入 | | |
| 层级数: 2 | | |
| 观测值 | 路径 | 类型 |
| 1 | \old_stuff#1\Univariate#1 | 目录 |
| 2 | \old_stuff#1\Univariate#1\ByGroup#1 | 目录 |
| 3 | \old_stuff#1\Univariate#1\ByGroup#2\1 | 目录 |
| 4 | \old_stuff#1\Freq#1 | 目录 |
| 5 | \old_stuff#1\Freq#1\Table#1 | 目录 |
| 6 | \old_stuff#1\Freq#2 | 目录 |
| 7 | \old_stuff#1\Freq#2\ByGroup#1 | 目录 |
| 8 | \old_stuff#1\Freq#2\ByGroup#2\1 | 目录 |
| 9 | \old_stuff#1\Freq#2\2 | 目录 |
| 10 | \old_stuff#1\Freq#2\2\ByGroup#1 | 目录 |
| 11 | \old_stuff#1\Freq#2\2\ByGroup#2\1 | 目录 |

您可以以这种方式存储多个备份，每个备份使用一个文件夹。这将减少您需要管理的独立文档数量，因为您将为每个备份使用一个文件夹，而不是一个文档。

程序 6.12 显示了将一个文档中的文件夹发送到另一个文档的另一种方法。与创建空文档作为当前文档不同，此方法使用源文档作为当前文档，然后将其发送到目标。这称为复制的出站样式，与前一个示例的入站样式相对。由于目标位于当前文档之外，因此必须是绝对路径名。

### 程序 6.12：将文件夹从一个文档发送到另一个文档

```
proc document name=mylib.again(write) label='Copy Examples';
quit;
proc document name=mylib.firstdoc;
copy ^ to ^mylib.again^;
run;
quit;
```

在程序 6.12 中，对 DOCUMENT 过程的第一次调用展示了创建新空文档的多种方法之一。然后，此示例中的主文档步骤将文档 mylib.firstdoc 设置为当前文档，并将当前文件夹作为文档 mylib.again 的子文件夹发送出去。

如果您计划处理两个或多个文档，并且需要频繁切换当前文档，您可能会发现使用 DOC 语句并仅调用一次 DOCUMENT 过程更容易。本章后面关于 DOC 语句的部分将对此进行说明。





## 一个常见错误

COPY TO 语句允许使用 WHERE= 选项语句，就像 REPLAY 语句一样。它们在此处的工作方式完全相同；所有变量（包括下划线变量和 BY 组变量，如果适用）都可以在 WHERE= 语句中使用。

如果在同一文档内进行复制，请小心不要将源设置为目标文件夹的祖先。虽然你不太可能故意这样做，但在处理顶级文件夹时，很容易犯这种错误。程序 6.13 演示了此错误。

```
Program 6.13: Attempting to Copy a Folder to a Subfolder of Itself
proc document name=mylib.firstdoc;
   make graphs_only;
  * problem *
  copy where=(_type_ = (Graph)) to graphs_only;
  /* OK - source path (univariate) is not an ancestor to
     destination graphs_only*/
  copy univariate#1(where=(_type_='Graph')) to graphs_only#1;
  quit;
```

虽然看起来我们似乎只在传输文件而不是文件夹，但 SAS 会生成一条错误消息：

![](img/5e72b5a251c4c39180ac865deb58499c_171_0.png)

发生此错误是因为 ^ 文件夹是 make_graph 文件夹的祖先。

有时你可能希望将文档中的输出复制到同一文档中的新文件夹。但这样做会违反源路径不能是目标路径祖先的规则。如何解决此问题？一种预防措施是从一开始就养成将输出存储在子文件夹中的习惯，如程序 6.14 所示。

使用第 3 章中的示例，如果程序 3.1 按以下方式编写，那么将信息从文件夹 chapter3#1 移动到文件夹 graphs_only#1 将变得容易，因为源路径 \chapter3 不再是祖先路径“graphics_dir”的目标。

```
Program 6.14: Storing Output In a Subfolder
ods document name=mylib.betterdoc path=(dir^chapter3 label='Redone');
* code from program 3.1 */
ods document close;
```

将每次代码运行存储在单独文件夹中的另一个好处是，管理变得更加容易，因为你可以为每个文件夹赋予其自己的描述性标签。然后，可以将文件夹作为一个独立单元进行复制、移动、删除或一般管理，而不会无意中影响你的其他分析。

另一种可能性是在另一个文档中创建目标文件夹，如程序 6.15 所示。然后，源文件夹和目标文件夹之间就不会有冲突。

```
Program 6.15: Creating the Target Folder in Another Document
proc document name=mylib.allgraphs(write);
   label='Graphics Objects from Mylib.firstdoc';
   graphics_dir;
   run;
copy mylib.firstdoc(where=(_type_='Graph')) to graphics_dir#1;
run;
quit;
```

如果需要，你可以随后将 `graphics_dir` 文件夹复制回原始文档，或者决定将新文件夹作为新文档的一部分单独维护。程序 6.16 演示了将文件夹复制到文档 mylib.firstdoc 的根级目录。

### 程序 6.16：复制到根级目录

```
proc document name=mylib.allgraphs(read);
copy graphics_dir to mylib.firstdoc /levels=all;
run;
quit;
```

COPY TO 语句还接受其作为参数的所有源路径名上的 WHERE= 选项。源路径名是 TO 语句之前的那些路径名。程序 6.17 创建一个仅包含图表的文档。仅包含输出对象的文件（这包括第 10 章“使用链接”中讨论的链接）在创建自定义报告时可能很有用。

### 程序 6.17：使用 WHERE= 选项根据条件有选择地复制

```
title 'Backup using a WHERE statement';
proc document name=sasuser.archive(write);
list mylib.firstdoc / details;
run;

make january;
make february;
make march;

copy mylib.firstdoc(where=(_cdate_ >'01Mar2012'd)) to march#1;
run;
list / levels=2;
run;
quit;
```

### 输出 6.6：基于日期的有条件复制

![](img/5e72b5a251c4c39180ac865deb58499c_172_0.png)

你还可以从当前文档复制到外部文档。程序 6.18 显示了此版本的 COPY 语句。

### 程序 6.18：COPY 的目标位于当前文档之外

```
title 'Outbound Style:';
proc document name=mylib.firstdoc;
copy ^(where=(_cdate_ >'01Mar2012'd)) to sasuser.archive\march#1;
run;
quit;
```

你可以在文档内部以及文档之间进行复制。程序 6.19 创建与 UNIVARIATE 过程相关的所有表对象的副本。本节其余示例的重点是将文档中的文件夹复制到当前文档中的另一个文件夹。

### 程序 6.19：将文件夹复制到当前路径

```
ods html file='program_6.19.html';
proc document name=mylib.firstdoc;
copy univariate#1 to / ^last;
setlabel univariate#2 'Copy of Univariate Folder';
list / details;
run;
quit;
ods html close;
```

### 输出 6.7：创建文件夹的副本

| Obs | 路径 | 类型 | 字节大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | \Univariate#1 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 单变量过程 | |
| 2 | \Freq#1 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 频数过程 | |
| 3 | \Reg#1 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 回归过程 | |
| 4 | \Reg#2 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 回归过程 | |
| 5 | \Univariate#2 | 目录 | | 11APR2012:21:20:03 | 11APR2012:21:20:03 | | | 单变量文件夹的副本 | |

程序 6.20 的输出可能不是你所期望的，但如果你理解程序 6.19 的工作原理，解释就会更加直接。

### 程序 6.20：将文件夹中的对象复制到当前路径

```
ods html file='program_6.20.html';
proc document name=mylib.firstdoc;
copy univariate#1(where=(_type_ = 'Table')) to / levels=all;
setlabel univariate#3 'Output Objects from Univariate Only.';
No Subfolders (seqno=#3);
run;
list;
run;
quit;
ods html close;
```

理解此 COPY 语句的工作原理至关重要。它在根目录中创建 Univariate#1 文件夹的一个版本，将其命名为 univariate#3，并将输出对象放入此目录。如果你想象输出会像显示 6.2 那样，将输出对象直接放在根目录下，那你就错了。要了解原因，最好想象一下没有 WHERE 子句的 COPY TO 语句。

```
COPY univariate#1 to ^ / first;
```

你以前见过这个。这正是程序 6.16 中的 COPY TO 语句。在那种情况下，目录结构看起来像显示 6.2 也不足为奇。

### 显示 6.2：有条件复制的实际工作原理

![](img/5e72b5a251c4c39180ac865deb58499c_174_0.png)

有了这个设置，应该更清楚 univariate#1 文件夹被复制到当前目录。由于当前目录中已经存在名为 univariate#1 和 univariate#2 的文件夹，系统必须创建一个序列号更高的新文件夹。这将是 univariate#3。

在带有 WHERE= 子句的 COPY TO 语句之后，文档将具有相同的结构，但文件夹 univariate#3 将仅包含满足 WHERE= 子句的对象。与此讨论相关的清单部分显示在输出 6.8 中。Univariate#3 具有扁平结构，由 UNIVARIATE 过程的所有表组成。这种类型的文件夹有一些优势，将在程序 6.34 和下一章中进一步探讨。使用它们不是强制性的。

### 输出 6.8：UNIVARIATE 过程输出

| Obs | 路径 | 类型 |
|---|---|---|
| 12 | \Univariate#2\ByGroup#1 | 目录 |
| 13 | \Univariate#2\ByGroup#1 | 目录 |
| 14 | \Univariate#3 | 目录 |
| 15 | \Univariate#3\Moments#1 | 表 |
| 16 | \Univariate#3\BasicMeasures#1 | 表 |
| 17 | \Univariate#3\TestsForLocation#1 | 表 |
| 18 | \Univariate#3\Quantiles#1 | 表 |
| 19 | \Univariate#3\ExtremeObs#1 | 表 |
| 20 | \Univariate#3\Moments#2 | 表 |
| 21 | \Univariate#3\BasicMeasures#2 | 表 |
| 22 | \Univariate#3\TestsForLocation#2 | 表 |
| 23 | \Univariate#3\Quantiles#2 | 表 |




- Mylib.Firstdoc
- 矩
- 位置和变异性的基本措施
- 位置检验
- 分位数
- 以及其他输出对象，等等
- UNIVARIATE 过程
- FREQ 过程
- REG 过程
- REG 过程

将过多内容放在根目录中并无好处。根目录无法移动或删除。要管理希望作为一组处理的对象，请将它们放在各自的文件夹中。

换个角度思考这个问题。使用 COPY TO 时，就像你带着文件夹（充当行李箱）去度假。你会把这个行李箱带到目的地，即使你限制了其中的内容（例如使用 WHERE 子句）。到达目的地后，COPY TO 语句不会为你解包。

## 使用 LEVELS= 选项进行复制

出于一致性考虑，任何可以合理采用 LEVELS= 选项的 DOCUMENT 语句都会支持该选项。采用 LEVELS= 选项的语句包括本章讨论的 COPY TO 和 MOVE TO 语句，以及前几章讨论的 LIST 和 REPLAY 语句。作为复制的最后一个示例，您将复制文档的整体“大局”文件夹结构，而不包含任何输出对象。当项目相当标准且仅项目之间的细节不同时，这种方法很有用。Mylib.trial 代表一个虚构临床试验的文档。假设随着时间的推移，每个文件夹中将存储大量 SAS 过程输出。（这并非旨在代表或推荐实际的临床试验做法。）

### 显示 6.4：使用 LEVELS= 选项进行复制

![](img/5e72b5a251c4c39180ac865deb58499c_176_0.png)

程序 6.21 将仅复制前两个层级的文件夹，而将输出留在原始文档中。

## 程序 6.21：使用 LEVELS= 选项进行复制

```
proc document name=mylib.trial(write);
   make phaseI;
   make phaseIDosageRangeTests;
   make phaseII;
   make phaseIIefficacy;
   make PhaseIIsideEffects;
   make PhaseIIsideEffects/scratchpad;
   make PhaseIIAdverse;
   make PhaseIII;
   make phaseIIIefficacy;
   make phaseIIIsideEffects;
   make phaseIIIAdditionalInfo;
   make phaseIV;
   make phaseIVPhysicians;
   make phaseIVRecruitment;
   make phaseIIRecruitment;
   make informedConsent;
   make phaseIsCostData;
   make ClosedSites;
run;
quit;
```

```
proc document name=newtrial;
copy mylib.trial to ^ /levels=2;
run;
```

输出显示，第 3 级目录 phaseIIsideEffects/scratchpad 未包含在文档 newtrial 中。

## MOVE TO 语句

关于复制文件夹和对象的所有讨论同样适用于 MOVE TO 语句。但是请记住，原始对象是被移动而不是复制。关键点是允许使用 WHERE= 子句，并且不能将目录移动到其自身的子目录中。源不能是目标的祖先。可以假设该讨论成立，而无需重复类似的示例。

MOVE TO 语句还有另一个应用，这是本节的重点，并且通常在其他文件导航系统中不会出现。具体来说，由于在 DOCUMENT 过程中顺序很重要，您可以使用 MOVE TO 语句重新排序单个目录中的对象。

使用上面的 WORK.SHOW 文档，程序 6.22 添加了两个新文件夹。由于没有定位参数，它们会被添加到文件夹的末尾。MOVE TO 语句将 2011 文件夹移到 cardiac_drug 文件夹的开头。

## 程序 6.22：使用 MOVE TO 语句管理文件顺序

```
proc document name=mylib.drugs;
   make cardiac_drug;
   dir cardiac_drug;
   make sales_2011,sales_2010,sales_2009,sales_2008;
   move sales_2011 to ^/first;
   list;
   run;
   quit;
```

输出 6.9 显示新文件夹具有新的序列号。由于在执行该语句之前文件中已存在 SALES_2011#1，因此序列号必须递增。

### 输出 6.9：按降序记录的文档

列出的内容：\Work.Show\Cardiac_Drugs*1
排序方式：插入
层级数：1

| 观测数 | 路径 | 类型 |
|---|---|---|
| 1 | sales_2011#2 | 目录 |
| 2 | sales_2010#1 | 目录 |
| 3 | sales_2009#1 | 目录 |
| 4 | sales_2008#1 | 目录 |

当然，您可以将文件夹移动到文档中的其他位置。在程序 6.23 中，将创建一个新文件夹来存放 MYLIB.FIRSTDOC 中存储的输出，并创建另一个新文件夹来存储后续输出。这是一种在不被新工作覆盖的同时保留旧工作的好方法。

## 程序 6.23：将输出移动到子文件夹

```
proc document name=mylib.doccopy(write);
   copy mylib.firstdoc to ^.
   make new_stuff;
   setlabel new_stuff 'Material for Second Edition';
   make old_stuff;
   setlabel old_stuff 'Material from First Edition';
   move univariate#1, freq#1, reg#2 to _old_stuff;
run;
quit;
```

1 此行会创建新文档 mylib.doccopy，如果该文档已存在，则删除其所有内容。然后它会复制 mylib.firstdoc 的内容，并将其放置在当前文件夹（即根目录）中。仅在初次使用 MOVE TO 语句时才需要此操作，最好使用文档的副本进行操作。一旦您熟悉 MOVE TO 的功能，就可以停止在代码中添加此安全措施。

2 此 MOVE TO 语句将三个文件夹移动到文件夹 _old_stuff#1 中。现在它们不会妨碍新工作，但仍可访问。请注意，也可以通过单个命令复制到目标 _new_stuff#1 来实现相同的文件结构。但是，复制的目的仅仅是为了在文档中提供一些材料，以便演示 MOVE TO 语句。

## 使用 DOC 语句浏览文档集合

LIST 语句提供关于单个文档的详细信息，但有时您可能需要列出所有已创建的文档。DOC 语句功能多样。它可以列出系统上的所有文档，或库中的所有文档。它还可以为文档分配标签。此外，它可以在不关闭 DOCUMENT 过程的情况下更改当前文档名称。

但需要再次强调，DOC 语句不应与第 3 章中的 ODS DOCUMENT 语句混淆。

### DOC 命令的语法

```
DOC <options<access-option(s)>>;
You can use the following options.
NAME=;
LIBRARY=;
CLOSE;
```

所有参数均为可选；但是，只有在使用 NAME= 选项时，LABEL 才有意义。访问模式与第 3 章“The ODS DOCUMENT Statement”中描述的完全相同。

最简单的情况是不带任何参数提交 DOC 语句。这样做会列出当前会话中可用的所有文档。

## 程序 6.24：显示会话中可用的所有文档列表

```
proc document
doc;
run;
quit;
```

输出显示在输出 6.10 中。如果您已经创建了一些自己的文档，则输出可能会略有不同。这些文档也会出现在此列表中。

这些文档中有许多没有标签。因此，除非对每个文档运行 LIST 语句，否则很难知道这些文档包含的内容。

### 输出 6.10：所有可用文档

### 所有文档

| 观测数 | 名称 | 标签 |
|---|---|---|
| 1 | Mylib.Backup | |
| 2 | Mylib.Firstdoc | |
| 3 | Mylib.Graph | |
| 4 | Mylib.Lastone | 2004 年型汽车分析 |
| 5 | Mylib.Quickstart | |
| 6 | Mylib.Seconddoc | |

由于本书的目的是帮助您管理输出，下一步是改善这一情况。

## LIBRARY= 选项

LIBRARY= 选项（也可别名为 LIB=）会生成指定库中文档的列表。由于其功能与不带选项的 DOC 语句非常相似，因此未提供其他示例。此命令的一个有用用途是列出 WORK 库中的所有文档。为了避免在会话关闭时丢失这些文档，必须将这些文档复制到永久项存储中。

## 程序 6.25：列出临时文档

```
ods html file='program6_25.html';
title 'Temporary';
proc document;
doc lib=work;
run;
quit;
ods html close;
```

输出 6.11 显示为本章创建的临时文档。您的系统中可能还有其他文档。

### 输出 6.11：WORK 库中所有文档的列表

### 临时

### 文档

| 观测数 | 名称 | 标签 |
|---|---|---|
| 1 | Work.Chap7 | |
| 2 | Work.Firstdoc | 用于演示破坏性操作的 MYLIB.FIRSTDOC 的临时副本 |





## NAME= 选项

NAME= 选项以适当的访问模式打开文档，并使该文档成为当前文档。将 DOC 与 NAME= 选项一起使用，与执行以下语句完全等价：

```
proc document name=;
```

因此，两个 NAME= 选项的目的相同。用法上的区别在于，使用 DOC 语句时，您可以在不停止 DOCUMENT 过程的情况下更改当前文档。除此便利功能外，功能上没有区别。程序 6.23 说明了在一次 DOCUMENT 过程运行期间使用两个不同的当前文档。即使在一次 DOCUMENT 过程调用中处理多个文档，任何时候也只能有一个文档是当前文档。如果这些文档中有任何一个不存在，DOCUMENT 过程将创建它们。程序 6.26 提供了创建新文档（或一次创建多个）的另一种方法。

### 程序 6.26：DOC NAME= 打开文档

```
ods html file='program6_26.html';
proc document;
title "Quick Start Document from Chapter 1";
doc name=mylib.quickstart label="Analysis of SASUSER.CARS";
list;
run;
doc close;
title "Firstdoc Document from Chapter 3";
doc name=mylib.firstdoc;
list;
run;
doc close;
title "All Documents in all libraries, Showing Labels";
doc ;
quit;
run;
ods html close;
```

### 输出 6.12：在一次 DOCUMENT 过程调用中使用多个文档

| 第一个文档：第 1 章快速入门文档 |
|---|
| 列出：MyLib.Quickstart(where(_seqno_=1)) |
| 排序方式：插入 |
| 层级数：1 |
| 观测数 | 路径 | 类型 |
|---|---|---|
| 1 | Contents#1 | 目录 |
| 2 | Univariate#1 | 目录 |
| 3 | Means#1 | 目录 |

| 第二个文档：第 3 章文档 |
|---|
| 列出：MyLib.Firstdoc(where(_seqno_=1)) |
| 排序方式：插入 |
| 层级数：1 |
| 观测数 | 路径 | 类型 |
|---|---|---|
| 1 | Univariate#1 | 目录 |
| 2 | Freq#1 | 目录 |
| 3 | Reg#1 | 目录 |

| 无当前文档：所有文档，显示标签 |
|---|
| 文档 |
| 观测数 | 名称 | 标签 |
|---|---|---|
| 1 | MyLib.Backup | |
| 2 | MyLib.Chap7 | |
| 3 | MyLib.Doccopy | |
| 4 | MyLib.Firstcopy | |
| 5 | MyLib.Firstdoc | |

可以对此表中的每个文档执行代码。例如，可以为输出 6.12 中显示的每个文档提交 LIST 语句。本章“列出系统中的每个文档”一节中说明了此技术。

## DELETE 语句

在讨论完 DOC 语句后，本章回到文件夹管理。接下来讨论的语句是 DELETE 语句。

### DELETE 语句的语法

```
DELETE path<(where-expression)> <, path-2<(where-expression-2)>>
<, ...path-n<(where-expression-n)>> </ LEVELS= ALL | value>;
```

在尝试本节中的代码之前，如果尚未这样做，请使用程序 6.12 将 MYLIB.FIRSTDOC 的备份副本制作到 WORK.FIRSTDOC。

从 SAS 9.3 开始，DOCUMENT 过程中的 DELETE 语句可以删除整个文档以及文档中的文件夹。要删除整个文档，请使用不带反斜杠的 LIBNAME.MEMNAME 格式，如程序 6.27 所示。

### 程序 6.27：SAS 9.3 前后删除整个文档

```
proc document;
/* 9.3 and later */
delete <document name>;
doc;
run;
quit;

/*prior to 9.3 you have to do this */
proc datasets lib=mylib memtype=itemstor;
delete mylib.hb;
quit;
```

由于 DELETE 语句可能在不提示的情况下擦除数月的工作，因此在尝试之前最好先进行备份。

## 警告：无法删除当前目录

如果忘记当前是哪个目录，在使用 WHERE= 子句时可能会遇到陷阱。WHERE= 子句在系统搜索树以选择对象时不会更改当前目录。例如，在程序 6.28 中，当前目录在整个操作过程中仍然是 univariate#1 目录（由插入符号表示）。因此，delete 语句是非法的，因为系统认为您正在尝试删除 univariate#1 目录。

### 程序 6.28：尝试删除当前目录

```
proc document name=work.firstdoc(write)
label="Temporary Copy of MYLIB.FIRSTDOC to demonstrate destructive operations";
copy mylib.firstdoc to ^;
run;
dir univariate#1;
delete ^(where=(_path ? '^Age')) /levels=all;
run;
quit;
```

- 该技术在重要数据的副本而非原始数据上进行演示。此行将 mylib.firstdoc 文件夹的副本带入根级别。
- 如果要确保仅使用 AGE 关键字，请使用路径名组件分隔符 \ 字符。否则，您可能会删除包含任何含有音节 -age 的单词的路径，例如 storage。这可能不是您想要的。

修复程序 6.28 的一种方法是将目标目录设置为当前目录以外的目录。程序 6.29 说明了需要进行的更改。该程序使用 MYLIB.FIRSTDOC 的副本以避免问题。原始程序的意图是删除与变量 AGE 相关的所有 UNIVARIATE 过程输出。

### 程序 6.29：修正版本

```
proc document name=work.firstdoc(write) label="Temporary Copy of MYLIB.FIRSTDOC to demonstrate destructive operations";
copy mylib.firstdoc to ^;
run;
/* current directory is root */
list ^(where=(_path ? '^Age')) /levels=all;
run;
delete univariate(where=(_path ? '^Age')) /levels=all;
run;
list /levels=all;
run;
quit;
```

输出 6.13 显示，与 AGE 变量相关的文件夹确实已被删除。

### 输出 6.13：使用 WHERE= 子句进行删除

| 观测数 | 路径 | 类型 |
|---|---|---|
| 1 | \Univariate#1 | 目录 |
| 2 | \Univariate#1\ByGroup#1 | 目录 |
| 3 | \Univariate#1\ByGroup#1\Height#1 | 目录 |
| 4 | \Univariate#1\ByGroup#1\Height#1\Moments#1 | 表格 |
| 5 | \Univariate#1\ByGroup#1\Height#1\BasicMeasures#1 | 表格 |
| 6 | \Univariate#1\ByGroup#1\Height#1\TestsForLocation#1 | 表格 |
| 7 | \Univariate#1\ByGroup#1\Height#1\Quantiles#1 | 表格 |
| 8 | \Univariate#1\ByGroup#1\Height#1\ExtremeObs#1 | 表格 |
| 9 | \Univariate#1\ByGroup#2 | 目录 |
| 10 | \Univariate#1\ByGroup#2\Height#1 | 目录 |
| 11 | \Univariate#1\ByGroup#2\Height#1\Moments#1 | 表格 |
| 12 | \Univariate#1\ByGroup#2\Height#1\BasicMeasures#1 | 表格 |
| 13 | \Univariate#1\ByGroup#2\Height#1\TestsForLocation#1 | 表格 |
| 14 | \Univariate#1\ByGroup#2\Height#1\Quantiles#1 | 表格 |
| 15 | \Univariate#1\ByGroup#2\Height#1\ExtremeObs#1 | 表格 |

## HIDE 语句

由于 DELETE 语句可能在没有任何警告的情况下擦除大量工作，因此讨论替代方案是有价值的。DELETE 语句的一种替代方案是 HIDE 语句。HIDE 语句将文件夹排除在使用 REPLAY 语句创建的任何输出之外，该语句在上一章中介绍。

### HIDE 语句的语法

```
HIDE path <, path-2, ...path-n>;
```

如果删除某物的唯一原因是您不希望在重播期间看到它，请考虑使用 HIDE 语句。当您隐藏文件夹时，所有子文件夹也会被隐藏。隐藏的文件夹在 LIST 语句输出的类型列中用星号表示，如程序 6.30 所示。

### 程序 6.30：隐藏及其对 LIST 语句的影响

```
ods pdf file='program6_30.pdf';
proc document name=mylib.firstdoc;
hide reg#2;
list / levels=2;
run;
quit;
ods pdf close;
```

### 输出 6.14：用户隐藏的条目

| 列出：\\Mylib.Firstdoc\\ |
|---|
| 排序方式：插入 |
| 层级数：2 |
| 观测数 | 路径 | 类型 |
|---|---|---|
| 1 | \\Univariate#1 | 目录 |
| 2 | \\Univariate#1\\ByGroup#1 | 目录 |
| 3 | \\Univariate#1\\ByGroup#2 | 目录 |
| 4 | \\Freq#1 | 目录 |
| 5 | \\Freq#1\\Table1#1 | 目录 |
| 6 | \\Reg#1 | 目录 |
| 7 | \\Reg#1\\ByGroup1#1 | 目录 |
| 8 | \\Reg#1\\ByGroup2#1 | 目录 |
| 9 | \\Reg#2 | 目录* |
| 10 | \\Reg#2\\MODEL1#1 | 目录* |

* 表示用户隐藏的条目。

如果您隐藏子文件夹，父级文件夹中不会显示该文件夹的部分输出不会重播的任何迹象。如果您担心隐藏的输出，请使用 / LEVELS=ALL 选项执行 LIST 语句以发现任何隐藏对象。程序 6.31 显示如何隐藏您可能不再积极分析或展示的一些输出。在程序 6.31 中，此输出是 SEX=F 的 AGE UNIVARIATE 输出。

### 程序 6.31：隐藏子文件夹

```
ods pdf file='program6_31.pdf';
proc document name=mylib.firstdoc;
hide univariate#1\bygroup#1\age#1;
list / levels=all;
run;
quit;
ods pdf close;
```

输出 6.15 通过在对象类型后加上星号来显示隐藏的文件夹。Univariate#1 文件夹可以被视为部分隐藏，因为其中一部分隐藏在重播之外。

### 输出 6.15：隐藏的子文件夹

| 观测数 | 路径 | 类型 |
|---|---|---|
| 1 | \Univariate#1 | 目录 |
| 2 | \Univariate#1\ByGroup#1 | 目录 |
| 3 | \Univariate#1\ByGroup#1\Height#1 | 目录 |
| 4 | \Univariate#1\ByGroup#1\Height#1\Moments#1 | 表格 |
| 5 | \Univariate#1\ByGroup#1\Height#1\BasicMeasures#1 | 表格 |
| 6 | \Univariate#1\ByGroup#1\Height#1\TestsForLocation#1 | 表格 |
| 7 | \Univariate#1\ByGroup#1\Height#1\Quantiles#1 | 表格 |
| 8 | \Univariate#1\ByGroup#1\Height#1\ExtremeObs#1 | 表格 |
| 9 | \Univariate#1\ByGroup#1\Age#1 | 目录* |
| 10 | \Univariate#1\ByGroup#1\Age#1\Moments#1 | 表格* |
| 11 | \Univariate#1\ByGroup#1\Age#1\BasicMeasures#1 | 表格* |
| 12 | \Univariate#1\ByGroup#1\Age#1\TestsForLocation#1 | 表格* |
| 13 | \Univariate#1\ByGroup#1\Age#1\Quantiles#1 | 表格* |
| 14 | \Univariate#1\ByGroup#1\Age#1\ExtremeObs#1 | 表格* |

UNHIDE 语句使文件夹及其内容对重播过程可见。程序 6.32 将整个文档 mylib.firstdoc 恢复到未隐藏状态。

### 程序 6.32：取消隐藏文件夹

```
ods pdf file='program6_32.pdf';
proc document name=mylib.firstdoc;
unhide univariate#1\bygroup#1\age#1;
unhide reg#2;
list reg#2.univariate#1 / levels=3;
run;
quit;
ods pdf close;
```

输出 6.16 显示了两个恢复的文件夹中的一个。

### 输出 6.16：取消隐藏文件夹





列出：\MyLib.FirstDoc\Reg#2
排序方式：插入
级别数：3

| 序号 | 路径 | 类型 |
|---|---|---|
| 1 | \Reg#2\MODEL1#1 | 目录 |
| 2 | \Reg#2\MODEL1#1\Fit#1 | 目录 |
| 3 | \Reg#2\MODEL1#1\Fit#1\Weight#1 | 目录 |
| 4 | \Reg#2\MODEL1#1\ObswiseStats#1 | 目录 |
| 5 | \Reg#2\MODEL1#1\ObswiseStats#1\Weight#1 | 目录 |

隐藏状态是文件夹身份的永久组成部分。如果复制或移动隐藏文件夹，它在目标位置仍将保持隐藏文件夹，如程序 6.33 所示。

## 程序 6.33：隐藏文件夹的副本仍保持隐藏

```
ods html file="program_6.33.html";
proc document name=mylib.firstdoc;
hide reg#2;
copy reg#2 to mylib.chap7\a;
run;
quit;

proc document name=mylib.chap7;
list / levels=2;
run;
quit;
ods html close;
```

在程序 6.33 中，无需对 DOCUMENT 过程进行两次单独调用。使用 DOC 语句，您将学习一种在不必退出并重新启动 DOCUMENT 过程的情况下更改当前文档的方法。

## 输出 6.17：隐藏文件夹的副本仍保持隐藏

列出：\MyLib.Chap7\
排序方式：插入
级别数：2

| 序号 | 路径 | 类型 |
|---|---|---|
| 1 | \example#1 | 目录 |
| 2 | \example#1\Reg#1 | 目录 |
| 3 | \a#1 | 目录* |
| 4 | \a#1\MODEL1#1 | 目录* |

* 表示用户隐藏的条目。

请注意，COPY TO 语句的目标需要绝对路径名，因为目标位于当前文档之外。

## 扩展示例

接下来介绍的两个示例展示了使用文档设施管理命令的优势。第一个示例结合了 DOC 语句和 LIST 语句，以呈现整个文档集合的更详细概述。第二个示例结合了 SETLABEL 语句和 COPY TO 语句，以修改将出现在 HTML 框架文件或 PDF 文件中的目录。

## 带 LEVELS= 选项的重播

由于本章主要涉及文件夹管理，本节将重点介绍文件夹管理的一个应用。在第 5 章“The REPLAY Statement”中，您曾被承诺一个带有 LEVELS= 选项的 REPLAY 语句的有意义示例。现在您可以创建一个主要由输出对象组成的文件夹，并将它们放置在文档所需的级别上，是时候了解一种相当有创意的方法来控制目录的显示方式了。

在 Bari Lawhorn 的 SAS Global Forum 2011 会议论文中，她展示了如何通过修改文档结构来更改 ODS 输出中的书签。此处展示的程序是一个简单的应用，而该论文则超越了 DOCUMENT 过程，探讨了自定义目录的主题。她使用类似的方法，利用 DOCUMENT 过程来自定义 PDF 文件的目录。该论文还介绍了关于目录的一些有趣事实，超出了文档所能影响的范围。本节深受该论文影响，并经许可在此使用。

考虑创建一个包含项目中所有图形输出的 PDF 文件的任务。程序 6.34 可以胜任此工作。

```
Program 6.34: Displaying All Plots in a Project
title 'All Graphics';
ods pdf file="allplots.pdf";
proc document name=mylib.firstdoc;
replay /(where=(_type_='Graphic'));
run;
quit;
ods pdf close;
```

输出 6.18 显示结果。

## 输出 6.18：源自标签路径的目录

![](img/5e72b5a251c4c39180ac865deb58499c_192_0.png)

通过将输出重新组织为结构更扁平的第二个文档，目录也变得更加扁平，并且可能更易于阅读。

```
Program 6.35: Setup of a Document Where REPLAY with LEVELS=1 Is Useful
ods pdf file="program6_35.pdf";
proc document name=mylib.firstcopy(write);
copy mylib.firstdoc(where=(_type_='Graph')) to ^;
run;
list / levels=1;
run;
quit;
ods pdf close;
```

以写入模式打开文档。当您希望确保 ODS 文档中存在的唯一 SAS 过程输出是本程序生成的过程输出时，写入访问模式很有帮助。

以下是条件复制。请注意使用绝对路径名；当源位于另一个文档中时，这是必要的。

一个常见的错误是省略文档特殊变量中的一个下划线。如果这样做，WHERE= 子句将被设置为 NULL，您将没有任何输出。

文档设置完成后，结构如输出 6.19 所示。

## 输出 6.19：输出对象位于顶级的文档

列出：\Mylib.Firstcopy\
排序方式：插入
级别数：1

| 序号 | 路径 | 类型 |
|---|---|---|
| 1 | FreqPlot#1 | Graph |
| 2 | CumFreqPlot#1 | Graph |
| 3 | DiagnosticsPanel#1 | Graph |
| 4 | ResidualPlot#1 | Graph |
| 5 | FitPlot#1 | Graph |

程序 6.36 包含一些 SETLABEL 语句，以提供更具描述性的标签。为了保持代码简短，仅更改了少数标签。

```
Program 6.36: LEVELS=1 Output
ods pdf file="flatterplots.pdf";
proc document name=mylib.firstcopy;
setlabel freqplot#1 "Bar Plot of Distribution of Variable SEX";
setlabel cumfreqplot#1 "Cumulative Plot of Variable Sex";
setlabel diagnosticspanel#1 "Regression Diagnostics for Weight vs. Height, no BY grouping";
setlabel residualplot#1 "Residuals for Weight vs. Height";
setlabel fitplot#1 "Fit Plots for Weight vs. Height";
replay / levels=1;
run;
quit;
ods pdf close;
```

- 变量 SEX 分布的条形图
- 变量性别的累积图
- 体重与身高的回归诊断，无 BY 分组
- 体重与身高的残差
- 体重与身高的拟合图

在作者看来，这更容易遵循，尽管对一个用户有视觉帮助的东西可能对另一个用户没有帮助。使用此技术时，您不限于一级文件夹深度。程序 6.37 举例说明了如何使用此技术设置两级目录。

## 程序 6.37：设置两级输出层次结构

```
ods file=program6_37.pdf;
proc document name=mylib.lev2copy(write);
copy \mylib.firstdoc.freq(where=(_type_='Graph')) to ^;
copy \mylib.firstdoc.reg(where=(_type_='Graph')) to ^;
setlabel freq#1 'Frequency Distributions';
setlabel reg#1 'Linear Model of Height vs. Weight';
replay / levels=2;
run;
quit;
ods pdf close;
```

输出 6.21 显示输出。这里有两个文件夹，每个文件夹都有一级输出。

## 输出 6.21：管理标签路径的另一个示例

- 频率分布
  - 频率图
  - 累积频率图
- 体重与身高的线性模型
  - 拟合诊断
  - 身高
  - 拟合图

这些示例展示了如何自定义输出在目录中出现的级别。您可以通过复制（或移动）它，使其出现在文档所需的文件夹级别上。当然，如果您不喜欢标签，SETLABEL 命令可以为您的目录添加进一步的自定义。

为什么这有效？首先，对象的路径是其元数据的一部分，LABEL 路径也是如此，目录正是基于 LABEL 路径。因此，在标签路径可见的应用程序中，输出的布局会受到影响。以下是输出路径可见的两个示例：PDF 文件的自动书签和 HTML 输出中的框架文件。此外，在任何基于输出路径创建目录的目标中，路径都可能可见。

## 列出系统中的每个文档

本节内容较为超前，且稍微高级一些。它假设您对 OUTPUT 目标和一些宏编程有一定了解。然而，前六章所呈现的材料足以理解 %alldocs 宏的结果。您可以从此书在 support.sas.com/tuchman 上的作者页面下载此程序。

程序 6.38 创建一个实用程序，用于显示系统中或特定库中的所有文档列表，具体取决于 LIB= 选项。此总列表后面跟着每个文档的列表。DOC 语句打印系统中所有文档的枚举。对于任何文档，代码 'LIST 'docname'' 将列出文档的顶级文件夹。

此程序比您迄今所见的其他程序更复杂。然而，由于这样做很有用，因此在此处介绍。此程序中展示的技术在您需要管理更多文档时将变得更加有用。此示例旨在快速回答这个问题：“我们在这组文档中到底存储了什么？”

该程序首先获取系统中所有文档的列表，并将此输出存储在数据集中。该数据集的每个元素都是文档的名称。使用此文档名称数据集，DATA 步骤构建由数据集中的信息驱动的 PROC DOCUMENT 代码。为实现此目的，DATA 步骤使用 CALL EXECUTE 例程。CALL EXECUTE 构建一段代码，该代码在 DATA 步骤终止后立即执行。有关详细信息，请参阅 SAS Functions and CALL Routines: Reference。





## %alldocs 宏参数说明

- Levels= 显示每个文档列表的层数。默认值为 1。

- LIB= 指定查找文档位置的库引用。如果省略库引用，则该宏列出系统中的每个文档。

```
Program 6.38: %alldocs Macro
%macro alldocs(levels=1,lib=);
%* prints a level 1 listing of all documents in the system;
%**************************************************;
%* invoke proc document to get table of all the documents
%* which will be stored in the table DOCLIST
%**************************************************;
proc document;
title "All Documents";
ods output documents=doclist;
ods trace on;
doc %if(&lib ne )%then lib=&lib.; ;
doc close;
run;
output close;
quit;
%**************************************************;
%* build a new document procedure call consisting of a
%* LIST statement for each line in the data set DOCLIST
%**************************************************;
data _null_;
length command $512;
set doclist end=noreof;
* call proc document before beginning work /*
if _n_ = 1 then do;
call execute('proc document;');
end;
* each line of the data set generates a RUN group of */
* statements to build a listing with a simple title /*
command=cats('list ',name,'/',levels='&levels.;');
call execute ("Title 'Listing of ",name,""");
call execute(command);
call execute('run;');
* finish up by closing the document /*
if noreof then call execute('run; quit;');
run;
* once the run is executed, the newly built PROC DOCUMENT
%* code will spring to life;
%mend;
options mprint ;
ods html file='listings.html' options(pagebreak='no');
%alldocs()
ods html close;
```

### 输出 6.22：所有文档及其列表，合并

| 文档 |
|---|
| Obs | 名称 | 标签 |
| 1 | MyLib.Backup | |
| 2 | MyLib.Firstcopy | |
| 3 | MyLib.Firstdoc | |
| 4 | MyLib.Graph | |
| 5 | MyLib.Lastone | 2004 型汽车分析 |
| 6 | MyLib.Quickstart | |
| 7 | MyLib.Seconddoc | |
| 8 | Sasuser.Archive | |

| 列表：MyLib.Backup |
|---|
| 排序方式：插入 |
| 层数：1 |
| Obs | 路径 | 类型 |
| 1 | example#1 | 目录 |
| 2 | Univariate#1 | 目录 |
| 3 | Freq#1 | 目录 |
| 4 | Reg#1 | 目录 |

输出将继续列出 DOCUMENTS 表中的每个文档，LEVELS 设置为 1，提供会话中每个文档的概览。其余输出未显示。

## 通过图形用户界面管理 ODS 文档

Base SAS 环境提供了一个图形用户界面，用于执行本章中的一些文件管理语句。您可以使用该图形用户界面创建新文档、新文件夹，并完成其他任务。

本节介绍如何使用图形用户界面。由于 Andrew Karp 的论文以及 Kevin D. Smith 的论文中已有详细介绍，此处仅简要比较功能。

### 表 6.1：GUI 与代码功能比较

| 功能 | GUI | 代码 |
| :--- | :--- | :--- |
| 重命名为 | 是 | 是 |
| 复制到 | 是 | 是 |
| 创建 | 是 | 是 |
| 删除 | 是 | 是 |
| 设置标签 | 仅在首次创建对象时可用 | 是 |
| 链接（参见第 10 章，使用链接） | 否 | 是 |
| 隐藏 | 是 | 是 |
| 注释（参见第 7 章，自定义输出） | 否 | 是 |
| 重播 | 是 | 是 |
| WHERE= 子句 | 否 | 是 |

图形用户界面还包含一个代码生成器。这是学习一些语法的绝佳方式。

## 摘要

本章介绍了文件夹管理语句及选项，用于自定义输出的存储顺序，并由此影响其重播顺序。使 DOCUMENT 过程独具特色的两个功能是 WHERE= 选项、LEVELS= 选项以及定位选项。

本章还介绍了两种文档管理方法。一种涉及将文档复制为较扁平的格式，以创建更整洁的目录。最后一个示例创建了一个报告，该报告包含系统中所有文档的表，随后是每个文档的列表。

# 第 7 章：自定义输出

- 简介
- 本章使用的文档
- ODS 文档中的输出对象
- 上下文简介
  - 示例：上下文引用图
- OBPAGE 语句
  - OBPAGE 语句在某些过程中可能被忽略。
- OBTITLE 语句
  - SHOW 选项。
- OBSTITLE 语句
  - 使用 #BYVAL 和 #BYVAR 变量值构建自定义副标题
  - 示例：使用 #BYLINE 变量值
- 对象注释：OBANOTE 和 OBBNOTE 语句
- 文档注释
  - 使用 TEXT 语句添加注释
  - 使用 DOCUMENT 过程的 NOTE 语句添加注释
  - 文档注释与对象注释的比较
- 示例文档的最终版本
- 摘要

## 简介

文档设施允许您自定义文档中的多个注释和脚注级别。您可以更改最初与输出一起存储的标题和脚注，也可以添加其他注释。执行此操作的语句结构与全局 SAS TITLE 和 FOOTNOTE 语句类似，您应该对此很熟悉。文档为每个输出对象存储其自身的注释列表，称为 *上下文*。本章定义了此术语，并展示了标题和脚注如何成为输出对象上下文的一部分。

还有您可以创建的注释，它们不与任何输出对象相关联，而是用于注释整个过程。例如，您可以使用这类注释来提供标记报告片段之间过渡的评论。

## 本章使用的文档

本章使用文档 CHAPTER7，该文档由程序 7.1 生成。

### 程序 7.1：示例报告的数据

```
proc document name=mylib.chap7(write);
make example;
copy mylib.firstdoc.reg#1(where=
(_name_ in (ParameterEstimates,'FitPlot')))
to example#1;
run;
list / levels=all details by groups;
run;
quit;
```

该程序以写入访问模式创建文档，因此在此示例中，您无需担心早先输出更改序列号。

WHERE= 子句的构建旨在捕获输出 7.1 中列出的四个输出对象。LIST 语句的 DETAILS 选项和 BYGROUPS 选项（在第 4 章“使用 DOCUMENT 过程列出文档”中介绍）创建一个列表，显示分页符和 BY 组的名称。

### 输出 7.1：示例报告的四个表

| 序号 | 路径 | 类型 | 字节大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页 | 性别 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | \example#1\Reg#1 \ParameterEstimates#1 | 表格 | 291 | 08APR2012:22:53:13 | 08APR2012:22:53:13 | | Stat.REG.ParameterEstimates | 参数估计 | | F |
| 2 | \example#1\Reg#1\FitPlot#1 | 图表 | 672 | 08APR2012:22:53:13 | 08APR2012:22:53:13 | | Stat.REG.Graphics.Fit | 拟合图 | | F |
| 3 | \example#1\Reg#1 \ParameterEstimates#2 | 表格 | 291 | 08APR2012:22:53:13 | 08APR2012:22:53:13 | | Stat.REG.ParameterEstimates | 参数估计 | | M |
| 4 | \example#1\Reg#1\FitPlot#2 | 图表 | 728 | 08APR2012:22:53:13 | 08APR2012:22:53:13 | | Stat.REG.Graphics.Fit | 拟合图 | | M |

## ODS 文档中的输出对象

以 OB 开头的 DOCUMENT 过程语句，例如 OBANOTE、OBFOOTN、OBTITLE 等，仅适用于输出对象。因此，有必要回顾输出对象的定义。*输出对象* 是以下类型的对象之一：GRAPH、TABLE、EQUATION、CROSSTAB 和 REPORT。存储在文档中但 *不是* 输出对象的项目包括 LINK、NOTE 和 DIR。随着 DOCUMENT 过程的不断发展，可能还有其他项目。此处的讨论侧重于 TABLE 和 GRAPH 对象，假设本章介绍的概念同样适用于其他对象。

### 程序 7.2：仅关注输出对象

```
proc document name=mylib.firstdoc;
   list reg#(where=(_type_ not in ('Dir','Link','Note')) / levels=all;
run;
quit;
```

请记住，LEVELS=ALL 选项是必需的。否则，该选项将仅显示存储在当前路径中的输出对象。通常，这并非所有输出，甚至可能不产生任何输出。因此，当您关注输出对象时，请使用 LEVELS=ALL 选项。输出 7.2 显示存储在 reg1 文件夹中的输出对象列表。

### 输出 7.2：部分输出对象

| 序号 | 路径 | 类型 |
|---|---|---|
| 1 | \Reg#1\ByGroup1#1\MODEL1#1\Fit#1\Weight#1\NObs#1 | 表格 |
| 2 | \Reg#1\ByGroup1#1\MODEL1#1\Fit#1\Weight#1\ANOVA#1 | 表格 |
| 3 | \Reg#1\ByGroup1#1\MODEL1#1\Fit#1\Weight#1\FitStatistics#1 | 表格 |
| 4 | \Reg#1\ByGroup1#1\MODEL1#1\Fit#1\Weight#1\ParameterEstimates#1 | 表格 |
| 5 | \Reg#1\ByGroup1#1\MODEL1#1\Obswise Stats#1\Weight#1\DiagnosticPlots#1\DiagnosticsPanel#1 | 图表 |
| 6 | \Reg#1\ByGroup1#1\MODEL1#1\Obswise Stats#1\Weight#1\ResidualPlots#1\ResidualPlot#1 | 图表 |
| 7 | \Reg#1\ByGroup1#1\MODEL1#1\Obswise Stats#1\Weight#1\FitPlot#1 | 图表 |
| 8 | \Reg#1\ByGroup2#1\MODEL1#1\Fit#1\Weight#1\NObs#1 | 表格 |
| 9 | \Reg#1\ByGroup2#1\MODEL1#1\Fit#1\Weight#1\ANOVA#1 | 表格 |
| 10 | \Reg#1\ByGroup2#1\MODEL1#1\Fit#1\Weight#1\FitStatistics#1 | 表格 |
| 11 | \Reg#1\ByGroup2#1\MODEL1#1\Fit#1\Weight#1\ParameterEstimates#1 | 表格 |
| 12 | \Reg#1\ByGroup2#1\MODEL1#1\Obswise Stats#1\Weight#1\DiagnosticPlots#1\DiagnosticsPanel#1 | 图表 |
| 13 | \Reg#1\ByGroup2#1\MODEL1#1\Obswise Stats#1\Weight#1\ResidualPlots#1\ResidualPlot#1 | 图表 |
| 14 | \Reg#1\ByGroup2#1\MODEL1#1\Obswise Stats#1\Weight#1\FitPlot#1 | 图表 |






## 关于上下文的介绍

你已经知道，ODS Document Facility 会保存 SAS 过程输出以供重放，而无需重新运行原始分析。不过，你可能还想保存关于该数据的任何评论或值得注意的观察内容。你很可能希望在输出中包含标题、副标题和脚注，以及各种类型的注释。此输出连同你的解释，统称为 _上下文_。运行原始代码时生效的任何 SAS TITLE 和 FOOTNOTE 值都会作为输出对象的一部分保存。本章中描述的语句使你能够修改这些值以及添加其他注释。ODS 还提供后置注释和前置注释，为你提供额外的机会向输出添加文本说明。所有这些上下文元素都由 DOCUMENT 过程作为输出对象的组成部分存储。

应纳入此次讨论的上下文的另一个方面是 BY 行。你可以使用特殊命令 #BYVALn 和 #BYVARn 抑制正常的 SAS BY 行，并自定义 BY 组信息的显示方式。示例将在本章后面出现。

表 7.1 说明了对象上下文的顺序。

表 7.1：文档上下文

| 内容 |
| --- |
| 对象前的分页符，使用 OBPAGE 语句 |
| 标题，使用 OBTITLE 语句 |
| 副标题，使用 OBSTITLE 语句 |
| 前置注释，使用 OBBNOTE 语句 |
| 输出表、图形或报告 |
| 后置注释，使用 OBANOTE 语句 |
| 脚注，使用 OBFOOTN 语句 |
| 对象后的分页符，也使用 OBPAGE 语句 |

上下文的每个方面都由特定的 DOCUMENT 过程语句控制。部分上下文基于 SAS 过程输出最初保存到文档时生效的 TITLE 和 FOOTNOTE 选项提供。

修改上下文的语句按从外到内的顺序介绍。在讨论中存在明显对称性的地方，例如前置注释与后置注释之间的对称性，仅详细介绍一个语句。

## 示例：上下文参考图表

在深入语句之前，你可能希望拥有每个上下文元素的可用副本。为了方便参考，程序 7.3 显示了你可用的所有与上下文相关的语句。你可以保留此程序的输出作为自己的参考，以帮助你记住上下文语句及其位置。

## 程序 7.3：对象上下文

```
ods html file='program_7.3.html';
proc document name=example;
/* copy some output to the current directory */
copy mylib.first.documentivariate\by\group lheight to ^;
dir height;
/* main work starts here */
/* main moments Main Title (OBTITLE1 or OBTITLE); */
obtitle2 moments "Second Main Title (OBTITLE2)";
obtitle moments "Subtitle (OBTITLE) or OBSTITLE). A non-null value
blanks out PROCTITLE name - e.g. " The UNIVARIATE Procedure")";
obstitle2 moments "A second subtitle (OBSTITLE2)";
obstitle3 moments "Next comes the BYLINE | just=l;
obbnote moments "First Before Note (OBBNOTE1)";
obbnote2 moments "Second Before Note (OBBNOTE2)";
obanote moments "First After note (OBANOTE) ";
obanote2 moments "Second After Note (OBANOTE2)";
obanote3 moments "";
obanote4 moments "";
obanote10 moments "Tenth After Note (OBANOTE10) can have up to ten of
each kind of note, just like SAS Titles and Footnotes)";
obfoot moments "First Footnote (OBFOOTN)";
obfootn2 moments "Second Footnote (OBFOOTN2)";
replay moments;
run;
quit;
ods html close;
```

输出 7.3 中的信息与表 7.1 中呈现的信息相同。这种格式的优势在于，当你需要参考上下文元素时，可以保存此 SAS 代码并将其打印出来。

有了这个基本图表，你现在可以跟随本章余下部分对每个上下文项目的讨论。重点在于选取几个输出对象并添加上下文，调整分页符，使其成为一个连贯的整体。

## 输出 7.3：文档上下文

### 主标题 (OBTITLE1 或 OBTITLE)
第二主标题 (OBTITLE2)

### 副标题 (OBTITLE)（非空值会清空 PROCTITLE 名称 - 例如 ' The UNIVARIATE Procedure'）
第二个副标题 (OBSTITLE2)

### 接下来是 BY 行
Sex=F

### 第一个前置注释 (OBBNOTE1)
第二个前置注释 (OBBNOTE2)

| | 矩 | | |
|---|---|---|---|
| N | 9 | 权重和 | 9 |
| 均值 | 60.5888889 | 观测值和 | 545.3 |
| 标准差 | 5.0183275 | 方差 | 25.1836111 |

### 第一个后置注释 (OBANOTE)
第二个后置注释 (OBANOTE2)

### 第一个脚注 (OBFOOTN)
第二个脚注 (OBFOOTN2)

要开始扩展示例，请返回到你在程序 7.1 中创建的文档 mylib.chap7。
考虑将 example#1 文件夹重放到 PDF 目标。

## 程序 7.4：扩展示例文件夹的 REPLAY 语句

```
ods pdf file="program7_4.pdf";
proc document name=mylib.chap7;
replay example#1;
run;
quit;
ods pdf close;
```

输出 7.4 显示了重放的输出。分页符需要调整；理想情况下，每页应有一个图形和一个表。随着本章的推进，此输出将包含更多细节，使其可作为报告阅读。

## 输出 7.4：起始重放

### Fit Y=X1
REG 过程
模型：MODEL1
因变量：WEIGHT

### 方差分析

| 源 | DF | 平方和 | 均方 | F 值 | Pr > F |
|---|---|---|---|---|---|
| 模型 | 1 | 5056.4 | 5056.4 | 74.68 | <.0001 |
| 误差 | 18 | 1219.8 | 67.77 | | |
| 校正后的总计 | 19 | 6276.2 | | | |

![](img/5e72b5a251c4c39180ac865deb58499c_207_0.png)

### 参数估计

| 变量 | DF | 参数估计 | 标准误 | t 值 | Pr > |t| |
|---|---|---|---|---|---|
| 截距 | 1 | -143.0 | 33.5 | -4.27 | 0.0004 |
| Height | 1 | 3.9 | 0.4 | 8.64 | <.0001 |

### Fit Y=X1
REG 过程
模型：MODEL2
因变量：WEIGHT

![](img/5e72b5a251c4c39180ac865deb58499c_207_1.png)

## OBPAGE 语句

使用 DOCUMENT 过程可控制的上下文图中最外层元素是分页符的位置。这可能非常重要，特别是对于 PDF 文件，如果你不希望每个表单独占一页，尤其是当表较小时。程序 7.5 演示了如何删除分页符，但在此之前必须先定义 OBPAGE 语句语法。

每个输出对象可以关联两个分页符，一个是 beforepagebreak，一个是 afterpagebreak。无需重放即可查看分页符的位置。如果你使用 DETAILS 选项，LIST 语句将包含此信息，如程序 7.1 之后所述。你也可以使用 OBPAGE 语句删除分页符。

### OBPAGE 语句的语法

```
OBPAGE output-object </AFTER> <DELETE>;
```

AFTER 选项指示 OBPAGE 语句使用对象后的分页符，DELETE 选项删除分页符。带有 DETAILS 选项的 LIST 语句可以显示文档中的所有分页符。DELETE 选项删除前页分页符或后页分页符，但不能同时删除两者。

如承诺，程序 7.5 演示了如何删除分页符。TABULATE 过程的语句不一定代表呈现此数据的最佳方式；它们旨在演示管理分页符。在下一章中，你将看到如何将这三个表合并为一个表。

## 程序 7.5：删除分页符

```
ods document name=mylib.tabulate_test(write);
proc tabulate data=sashelp.class;
var weight height age;
table weight*mean,
      height*mean,
      age*mean;
run;
ods document close;
ods pdf file="program7_5.pdf";
proc document name=mylib.tabulate_test;
dir tabulate/report;
list / details; ①
obpag table//2 / delete; ②
obpag table//3 / delete;
setlabel table1 'Height Mean'; ③
setlabel table2 'Age Mean';
setlabel table3 'Weight Mean';
replay;
run;
quit;
ods pdf close;
```

LIST 语句 ① 输出的最右列显示每个表前都有分页符，如输出 7.5a 所示。OBPAGE 语句 ② 删除分页符。输出 7.5b 显示小表都在同一页上。作为额外措施，③ 标签已更改为使其更具描述性。





## 输出 7.5a：显示分页的详细列表（部分列已省略）

| Obs | 路径 | 类型 | 标签 | 分页 |
|---|---|---|---|---|
| 1 | \Tabulate#1 | 目录 | Tabulate 过程 | |
| 2 | \Tabulate#1\Report#1 | 目录 | 交叉汇总报告 | |
| 3 | \Tabulate#1\Report#1\Table#1 | 表格 | 表 1 | 之前 |
| 4 | \Tabulate#1\Report#1\Table#2 | 表格 | 表 2 | 之前 |
| 5 | \Tabulate#1\Report#1\Table#3 | 表格 | 表 3 | 之前 |

![](img/5e72b5a251c4c39180ac865deb58499c_209_0.png)

一个对象之前和之后最多只能各有一个分页。多次运行 OBPAGE 不会创建额外的空白页。

程序 7.6 展示了更多分页示例，这次包括分页后的情况。

## 程序 7.6：列出分页

```
ods html file='pbtest.html';
title "Page Breaks";
proc document name=example(write);
copy mylib.first.document#1#1 bygroup1^height to ^;
copy mylib.first.document#1#1 bygroup2^height to ^;
run;

dir height#1;
obpage moments / after;
obpage basicmeasures;
dir ^^;
dir
list; /levels=all details;
run;
replay;
num;
quit;
ods html close;
```

- 在对象之后添加分页。OBPage_object_ 会插入分页前分页。
- 第二条 OBPAGE 语句在 BasicMeasures 对象开头插入一个分页。这两个分页会合并为一个，您可以通过重播文档自行验证。

## 输出 7.6：更多分页

| Obs | 路径 | 类型 | 字节大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Weight#1 | 目录 | | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | | Height | |
| 2 | Weight#1Moments#1 | 表格 | 619 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Moments | 矩 | 之前和之后 |
| 3 | Weight#1\Weight#1Measures#1 | 表格 | 526 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Measures | 位置和变异性的基本措施 | 之前 |
| 4 | Weight#1\TestsForLocation#1 | 表格 | 578 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Location | 位置检验 | |
| 5 | Weight#1Quantiles#1 | 表格 | 601 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Quantiles | 分位数 | |
| 6 | Weight#1ExtremeObs#1 | 表格 | 412 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate ExtObs | 极端观测值 | |
| 7 | Weight#2 | 目录 | | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | | Height | |
| 8 | Weight#2Moments#1 | 表格 | 621 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Moments | 矩 | 之前 |
| 9 | Weight#2\Weight#2Measures#1 | 表格 | 526 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Measures | 位置和变异性的基本措施 | |
| 10 | Weight#2\TestsForLocation#1 | 表格 | 578 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Location | 位置检验 | |
| 11 | Weight#2Quantiles#1 | 表格 | 601 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Quantiles | 分位数 | |
| 12 | Weight#2ExtremeObs#1 | 表格 | 412 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate ExtObs | 极端观测值 | |

## 在某些过程中，OBPAGE 语句可能会被忽略

如果过程的模板中有其自己的 NEWPAGE 语句，则该语句会替换文档中的分页指令。在这种情况下，必须通过编辑模板来禁用 NEWPAGE 属性。模板在第 11 章“使用模板”中介绍。但是，由于 SQL 过程非常流行，这里以及模板章节中都对其进行了说明。SQL 过程的分页问题在第 11 章中得到解决。

## 程序 7.7：调整分页

```
Program 7.7: Adjusting the Pagination
ods pdf file="program 7.7.pdf";
proc document name=my.lib.chap7;
title 'Replay #1 - Paging';
dir example\eg;
obpage parameterestimates;
run;
replay / activetitle;
run;
quit;
ods pdf close;
```

ACTIVETITLE 选项确保 TITLE 语句显示为此示例设置的标题，而不是将对象保存到文档时生效的标题。

## 输出 7.7：示例报告的修改后分页

![](img/5e72b5a251c4c39180ac865deb58499c_211_0.png)

## OB TITLE 语句

OB TITLE 语句修改保存的输出对象的标题。保存对象的标题是对象首次发送到 ODS DOCUMENT 目标时 TITLE<n> 的值。

### OB TITLE 语句的语法

```
OB TITLE<n> path [ <text> | SHOW]
```

与 TITLE 语句一样，n 的默认值为 1，如果省略 TEXT 参数，则保存的标题设置为空。同样，与全局 TITLE 语句一样，如果设置空标题，还会擦除所有编号更高的标题。程序 7.8 演示了如何为名为 Parameterestimates 的输出对象添加一些标题。

### 文本大小限制

```
<n> can go as high as 10 for the OB TITLE, OBSTITLE, OBANOTE, OBBNOTE, and OBFOOTN statements.
The text string may have no more than 32,767 characters.
```

说明 SHOW 选项的示例从第 7.11 程序之后的专门章节开始。

## 程序 7.8：设置示例报告中的标题

```
ods pdf file="program7_8.pdf";
proc document name=my.lib.chap7;
title Replay #2;
list example\by\groups;
run;
dir example\reg;
obpage parameterestimates;
OB TITLE1 parameterestimates#1 "Parameter Estimates";
OB TITLE2 parameterestimates#1 "Basic Model, no interactions";
OB TITLE3 parameterestimates#1 "Normal Error Assumed";
replay;
run;
quit;
ods pdf close;
```

- 此程序的第一条语句是 LIST 语句，用于提醒您文件夹中 BY 组的排序方式。当然，BY 行也会传达相同的信息。
- OB TITLE 语句创建更新后的标题。对象的标题显示为输出 7.8。这些语句仅更新了一个对象的标题——即 SEX=F 的 parameterestimates 对象。

## 输出 7.8：更新标题

参数估计
基本模型，无交互作用
假设正态误差

REG 过程
模型：MODEL1
因变量：Weight
Sex=F

| 变量 | DF | 参数估计 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 截距 | 1 | -117.36980 | 41.04734 | -2.86 | 0.0244 |
| Height | 1 | 3.42441 | 0.67542 | 5.07 | 0.0014 |

Weight 的拟合图

如果如程序 7.9 所示使用 OB TITLE2 语句擦除第二个标题，则第三个标题也会被擦除，如输出 7.9 所示。

```
Program 7.9: Deleting Titles
ods pdf file="program_7_9.pdf";
options nodate;
proc document name=mylib.chap7;
dir example\reg;
OB TITLE2 parameterestimates#1;
run;
replay;
run;
quit;
ods pdf close;
```

如果希望第二个标题为空白，以显示第一个和第三个标题之间的垂直间距，请在定义编号更高的标题之前将其设置为空白，如程序 7.10 所示。

```
Program 7.10: Blank Titles
ods pdf file="program_7_10.pdf";
options nodate;
proc document name=mylib.chap7;
title Replay #2;
dir example\reg;
OB TITLE1 parameterestimates#1 "Parameter Estimates";
setlabel parameterestimates#1 "Parameters: Sex=F";
OB TITLE2 parameterestimates#1;
OB TITLE3 parameterestimates#1 "Normal Error Assumed";
replay;
run;
quit;
ods pdf close;
```

## 输出 7.9：空白第二个标题

![](img/5e72b5a251c4c39180ac865deb58499c_213_0.png)

如果您希望在不更改文档的情况下一次性更改标题，可以使用 TITLE<n> 语句设置标题，然后使用带有 / ACTIVETITLE 选项的 REPLAY 语句。此选项在第 5 章“REPLAY 语句”中曾被提及，但未附有示例。现在是演示此选项的时候了。在 REPLAY 语句中使用 / ACTIVETITLE 选项时，将使用当前 SAS 标题替代存储的标题。程序 7.11 显示了打印 SEX=M 的图时的活动标题。

```
Program 7.11: The ACTIVETITLE Option Uses Global SAS TITLE Values for Replay
ods pdf file="program_7.11.pdf";
options nodate;
proc document name=mylib.chap7;
   title1 'Replay #3: Demonstrating the Active Title';
   title2 'Fit Plot for Sex=M only';
   dir examples\reg;
   replay fitplotreg / activetitle;
   replay;
   quit;
ods pdf close;
```

## 输出 7.10：当前 SAS 标题

![](img/5e72b5a251c4c39180ac865deb58499c_214_0.png)





## SHOW 选项

SHOW 选项是 SAS 9.3 中的新增功能，它将输出对象上下文的表格发送到所有打开的目标。您可能已经熟悉 SAS 窗口环境中的 TITLE 和 FOOTNOTE 语句。这些语句显示一个包含当前系统标题和脚注值的窗口。这些语句的屏幕截图显示在显示 7.1 中。

### 显示 7.1：TITLE 和 FOOTNOTE 窗口

![](img/5e72b5a251c4c39180ac865deb58499c_215_0.png)

SHOW 选项的工作方式类似，打印与对象关联的标题列表。OBTITLE 语句中的 SHOW 选项与 TITLE 窗口之间的一个区别在于，SHOW 选项只是打印其表格，而 TITLE 语句打开一个交互式窗口。截至 SAS 9.3，无法交互式更改标题。程序 7.12 说明了在两个打开的目标中使用 SHOW 选项。

尽管 SHOW 选项打印的标题表没有交互性，但 SHOW 选项作为编辑对象标题的一种方式仍然非常有用。您可以将标题剪切并粘贴到新的 OBTITLE 语句中，然后重新运行它们。

要使用 SHOW 选项，请使用 OBTITLE 语句，用 SHOW 关键字替换标题文本。程序 7.12 演示了 SHOW 选项如何应用于对象标题。

### 程序 7.12：OBTITLE 的 SHOW 选项

```
footnote 'Created &sysdate. by &sysuserid.';
title 'The OBTitle list as a TABLE using the SHOW option';
ods html file='program_7.12.html' style=listing;
proc document name=example;
    dir;
    obtitle show;
run;
ods html close;
```

### 输出 7.11：将标题提取到表中

### *使用 SHOW 选项将 OBTITLES 作为表格*

| 上下文：\Work.Example\Height#1\Moments#1 |
|---|
| 类型：标题 |
| 编号 | 文本 |
| 1 | 主标题 (OBTITLE1 或 OBTITLE) |
| 2 | 第二主标题 (OBTITLE2) |

*由 Michael 于 22APR12 创建*

此表的一个应用是，您可以将当前的 OBTITLE 值剪切并粘贴到新的 OBTITLE 语句中，然后重新运行 OBTITLE 语句。

## OBSFOOTN 语句

OBSFOOTN 语句的工作方式与 Base SAS 中的 FOOTNOTEn 语句类似。ACTIVEFOOTN 选项对脚注的作用方式与 ACTIVETITLE 对标题的作用方式相同。OBFOOTN 脚注中空白标题的规则与 OBTITLES 完全相同。因此，未为对象脚注提供其他示例。

## OBSTITLE 语句

对象副标题的工作方式与标题类似。有几个值得注意的细微差别。您可以调整副标题的对齐方式。另一个区别是没有影响副标题的 SAS 全局语句。

### OBSTITLE 语句的语法

```
OBSTITLE<=n> output-object <'text'> <SHOW>/< JUST= LEFT | CENTER | RIGHT>;
```

默认情况下，第一个 SUBTITLE 行是显示“过程名 PROCEDURE”的行。这称为过程行，人们通常希望从最终报告中省略它。虽然 ODS NOPROCTITLE 选项可以删除带有过程名的行，但一旦输出存储在文档中，更改 ODS NOPROCTITLE 或 PROCTITLE 选项将不再影响重播。

回到 MYLIB.CHAP7 文档，程序 7.13 演示了如何从打印输出中删除“REG 过程”行。此外，它还对标题进行了一些其他整理，使最终外观更加统一。

### 程序 7.13：自定义标题和副标题

```
ods pdf file=program7_13.pdf;
proc document name=mylib.chap7;
   dir example\reg;
   obtitle parameterestimates#1 "SASHELP.CLASS Analysis";
   setlabel parameterestimates#1 "Table 1: Parameter Estimates";
   obtitle2 parameterestimates#1 "Table 1: Parameter Estimates";
   obtitle1 parameterestimates#1 ""; /* could put it back */
   obtitle2 parameterestimates#1 "Model: MODEL1";
   obtitle3 parameterestimates#1 "Dependent Variable: Weight";
   obtitle parameterestimates#1 show;
   replay parameterestimates#1;
   run;
   quit;
ods pdf close;
```

输出 7.12 显示过程行不再存在，但可以通过将其放回标记行的引号之间轻松恢复。

### 输出 7.12：示例报告中修订后的第一个表

### SASHELP.CLASS 分析

#### 表 1：参数估计

模型：MODEL1
因变量：Weight

性别=F

| 变量 | DF | 参数估计 | 标准误差 | t 值 | Pr > |t| |
|---|---|---|---|---|---|
| 截距 | 1 | -117.36980 | 41.04734 | -2.86 | 0.0244 |
| Height | 1 | 3.42441 | 0.67542 | 5.07 | 0.0014 |

## 使用 #BYVAL 和 #BYVAR 变量值构建自定义副标题

到目前为止，您可以使用标准文本字符串来增强标题和脚注等上下文。如果在原始分析中使用了 BY 组变量，这些变量也会与对象一起存储。因此，BY 变量和 BY 值可以用于所有上下文字符串。

每个上下文项目（例如脚注或标题）都接受一个文本参数。如果提供带引号的字符串，可以使用关键字 #BYVAL 和 #BYVAR 将 BY 组信息包含在对象上下文中。当然，这些符号仅在输出对象作为 BY 组处理的一部分创建时才有效。这些符号与同名的全局符号类似。

如果有多个 BY 变量，符号 n 表示执行原始 BY 组时变量的顺序。

作为具体示例，请考虑第 1 章“简介和快速入门指南”中的分析。该分析中的 UNIVARIATE 过程使用了 BY ORIGIN TYPE 语句。因此，表 7.2 显示了在使用 BYVAR 和 BYVAL 变量值时系统会将哪些字符串插入到您的文本中。

### 表 7.2：BYVAR 和 BYVAL

| #BYVAR1 | ORIGIN |
| #BYVAL1 | 当前对象的 ORIGIN 值 |
| #BYVAR2 | TYPE |
| #BYVAL2 | TYPE 的值 |
| #BYLINE | -----ORIGIN=... TYPE=...------ |

程序 7.14 使用存储输出的 BY 组信息，用自定义字符串替换标准 SAS BY 行。包含了增强的 HTML 目标，以显示 HTML 和 PDF 都有内容文件。

### 程序 7.14：在文本中使用 #BYVAL 和 #BYVAR 变量值

```
options nodate nonumber;
ods html file="program_7_14.html";
options nobyline; 1
ods html file="program_7_14.html"
contents="program_7_14_ch4.html"
frame="program7_14_frame.html";
proc document name=mylib.quickstart;
dir univariate;
DIR BYGROUP#10=%MPG_HIGHWAY.* USA SUV*/
obtitle moments "SUV Analysis";
obtitle2 moments "Table 2 : Fuel Economy";
obtitle1 moments "#BYVAL2 from #BYVAL1" / just=l;
obtitle2 moments "For this table, BYVAR1=#BYVAR1 and BYVAR2=#BYVAR2"
/ just=l;
replay moments;
list / levels=1 details; 3
run;
run;
quit;
ods html close;
```

如果您计划使用 #BYVAL、#BYVAR 或 #BYLINE 变量值，您可能会发现关闭默认 BY 行后输出会更简洁。

- ② 您可以在单引号或双引号字符串中使用这些 ‘#BY’ 替换。
- ③ 要跟踪哪个是 BYVAR1 而哪个是 BYVAR2，您可以将测试输出放入代码中，或者打印带有标签的目录。使用 BY 组时，SAS 会将标签设置为 BY 行，以帮助您记住对应关系。

## 示例：使用 #BYLINE 变量值

还有一个 #BYLINE 变量值，它模仿全局 BYLINE 选项的外观。如果原始输出是在设置 OPTIONS NOBYLINE 时运行的，可以使用 #BYLINE 来恢复 BY 行。

要仅打印男性的参数并包含传统的 SAS BY 行，请在迄今使用的 PROC DOCUMENT 块中执行以下操作。

### 程序 7.15：在标题中使用 #BYLINE

```
Program 7.15: Using #BYLINE in a Title
ods listing;
options byline;
proc document name=mylib.chap7;
dir example\reg;
obtitle parameterestimates#2 "Plot of Weight vs. height";
obtitle2 parameterestimates#2 "#BYLINE";
replay parameterestimates#2;
run;
quit;
```

这将生成输出 7.13。

### 输出 7.13：恢复 BY 行

Weight vs. height 的图表          性别=M          11:37 星期日，2012 年 4 月 22 日

             参数估计

| 变量 | DF | 参数估计 | 标准误差 | t 值 | Pr > |t| |
|---|---|---|---|---|---|
| 截距 | 1 | -141.10102 | 54.91776 | -2.57 | 0.0332 |
| Height | 1 | 3.91255 | 0.85700 | 4.57 | 0.0018 |





## 对象注释：OBANOTE 和 OBBNOTE 语句

到目前为止，所有上下文语句都与 SAS 全局语句（如 TITLE 和 FOOTNOTE）有直接对应项。例如，您已了解到 OBTITLE<n> 语句是 DOCUMENT 过程对全局 TITLE<n> 语句的版本。

相比之下，对象注释由 DOCUMENT 过程唯一创建和维护，而非由任何全局 SAS 语句创建。

对象注释分为两种类型：由 OBBNOTE 语句创建的前注释（before-notes）和由 OBANOTE 语句涵盖的后注释（after-notes）。针对 OBBNOTE 讨论的所有内容同样适用于 OBANOTE 语句。因此，本节仅讨论前注释。

后注释与输出对象一起存储。如表 7.1 所示，它们位于对象之后、脚注之前。与本章中描述的其他类型的注释相比，使用对象注释的优势在于，它们始终独立于分页设置出现。相比之下，对象标题有时会被分页隐藏。

与其他上下文项目一样，删除一个项目也会删除所有从属于它（编号更高）的项目。还有一个 SHOW 选项，用于打印当前上下文的状态。

```
OBANOTE <n> output-object <'text'> <SHOW> / JUST= LEFT | CENTER | RIGHT;
```

这也对称适用于 OBBNOTE 语句。程序 7.16 对迄今在文档 mylib.chap7 中开发的输出进行了另一项增强。

```
Program 7.16: Enhancement to MYLIB.CHAP7 Document Output
ods pdf file="program_7.16.pdf";
proc document name=mylib.chap7;
   dir example\reg;
   title "Slope Comparison";
   footnote "Exhibit printed on &SYSDATE.";
   obpage parameterestimates/1 / afterdelete;
   obpage parameterestimates/2 / delete;
   obnote parameterestimates#1 "Females";
   obnote parameterestimates#2 "Males";
   obnote parameterestimates#2 "Notice that in this class, males gain 3.9 lbs
   per additional inch of ";
   obnote 2 parameterestimates#2 "height as compared with 3.4 lb/in. for
   females";
   obnote 4 parameterestimates#2 "Comments here, meant to illustrate the
   OBANOTE statement, are not / just= ";
   obnote 5 parameterestimates#2 "intended to illustrate or recommend proper
   statistical procedure / just=";
   replay parameterestimates/1,parameterestimates/2 / activetitle;
   run;
ods pdf close;
```

输出 7.14：将相似表格并排放置便于比较

### 斜率比较

模型：MODELL  
因变量：Weight

女性

| 变量 | DF | 参数估计 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 截距 | 1 | -117.50690 | 41.09734 | -2.86 | 0.0244 |
| 身高 | 1 | 3.42441 | 0.67542 | 5.07 | 0.0014 |

男性

| 变量 | DF | 参数估计 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 截距 | 1 | -141.10102 | 54.91776 | -2.57 | 0.0332 |
| 身高 | 1 | 3.91255 | 0.85700 | 4.57 | 0.0018 |

请注意，在这个班级中，男性每增加一英寸身高体重增加 3.9 磅，而女性为 3.4 磅。

此处的评论旨在说明 OBANOTE 语句，并非旨在说明或推荐适当的统计程序。

使用 ACTIVETITLE 选项是因为该标题是为此次打印创建的，不会与文档一起存储。OBPAGE 语句确保表格之间没有分页。有些人可能会发现，当表格在同一页上时，比较起来更容易。当普通标题会被隐藏或普通标题会显得突兀时，前注释（OBBNOTES）可充当替代表格标题。其用途仅受您想象力的限制。

迄今讨论的语句展示了如何在不重新运行原始分析的情况下更改输出的上下文。通过管理分页和注释，您不仅可以保存输出，还可以保存对输出的讨论，并可以将可比的输出在页面上更紧凑地排列在一起。这对于比较和对比相似分析的结果尤其有用。

## 文档注释

本章迄今展示的增强功能和注释功能围绕输出对象展开。还有另一种方式可以通过添加对输出的讨论来自定义输出。这些被称为注释，与迄今讨论的对象注释（object-notes）形成对比。对象注释是输出对象的一部分。它们不需要单独管理。另一方面，注释本身就是对象（但不被视为输出对象）。

注释只是一行文本。重播文档时，注释会出现。向文档添加文档注释有两种方法。第一种方法使用 ODS TEXT 语句，可在原始分析时执行。第二种方法使用 DOCUMENT 过程的 NOTE 语句，也可以在任何时间执行。文档注释可以移动或复制，因此您可以灵活地决定它们显示的位置。

您很可能已经见过此类注释。SAS 使用它们来向用户说明计算的进展情况。示例包括“估计可能存在偏差”或“聚类终止，因为没有聚类满足进一步拆分的条件”。但是，您可以自由添加自己的注释。

### 使用 TEXT 语句添加注释

为了在计算过程中向 DOCUMENT 目标添加注释，请在运行原始代码时指定文本。此方法的优势在于，您可以访问与应用程序相关的所有宏变量。其中一些变量在重播时可能不可用。

ODS TEXT 语句的语法

```
ODS TEXT =<text string in single or double quotation marks>\
```

ODS TEXT 语句在 ODS 文档之外也有应用。有关更多信息，请参阅 SAS 帮助和文档。

程序 7.17 说明了如何使用 ODS TEXT 报告查询返回了多少项。

程序 7.17：向文档添加注释

```
ods document name=mylib.new(write);
title "Reporting on Progress of Computation";
proc sql;
    create table economy as
    select * from sashelp.cars
    where mpg_highway > 35;
    quit;
%let rowCnt=&sqlobs;
/* create a text string conditional on # of observations */
%macro noteln();
%if &n < 30 %then "Result returned fewer than 30 entries (N=&n.). You may
have too small a sample to make useful inferences";
%else "Population (N=&n.).";
%mend;
%let text = %noteln(&rowCnt);
/* create note whose text depends on the SQL procedure output */
proc univariate data=economy;
    var mpg_highway mpg;
    run;
ods document close;
proc document name=mylib.new;
    replay;
    run;
    quit;
ods html close;
```

输出 7.15 显示了文本输出，它出现在 UNIVARIATE 过程输出之前。如果您知道如何使用 TEMPLATE 过程并了解一些关于样式的知识，可以调整注释的文本样式。由于样式控制在文档之外进行，一旦您学习了适当的 ODS STYLE 技术，就可以随时使用更新后的样式重播文档，从而更改注释的外观。但是，文档本身无需执行任何操作。

输出 7.15：与 SAS 过程输出交错的注释

### 报告计算进度

返回的条目少于 30 个（N=24）。您可能存在样本量较小的问题

| N | 24 |
|---|---|
| 均值 | 40.916667 |
| 标准差 | 6.93395343 |
| 偏度 | 2.42323567 |
| 未校正 SS | 41286 |
| 变异系数 | 16.9465257 |
| 权重和 | 24 |
| 观测值和 | 982 |
| 方差 | 48.0797101 |
| 峰度 | 6.86456491 |
| 校正 SS | 1105.83333 |
| 均值标准误 | 1.41538732 |

| 位置 | 变异性 |
|---|---|
| 均值 40.91667 | 标准差 6.93395 |
| 中位数 38.00000 | 方差 48.07971 |
| 众数 36.00000 | 极差 30.00000 |
| | 四分位距 6.00000 |

注：显示的众数是计数为 5 的 2 个众数中较小的一个。

您可以通过运行 LIST 语句查看创建的注释，如程序 7.18 所示。文档注释的类型为 'Note'。

### 程序 7.18：列表中的文档注释外观

```
ods html file="program_7.18.html";
proc document name=mylib.new;
list / levels=all;
run;
quit;
ods html close;
```

### 输出 7.16：列表中的 NOTE 外观

### 报告计算进度

| 列出：Mylib.New |
|---|
| 排序方式：插入 |
| 级别数：全部 |
| 序号 路径 类型 |
| 1 \Text#1 注释 |
| 2 \Univariate#1 目录 |





## 使用 DOCUMENT 过程的 NOTE 语句添加注释

您还可以在 DOCUMENT 过程中添加注释。无需重新运行原始分析即可完成此操作。

### NOTE 语句的语法

```
NOTE PATH text / positioning argument,
```

查看输出后，您可能会发现结果中的模式，或希望引起注意的值得注意的比较。将这些想法存储在文档中，它们可以与结果一起保存。此后，每次重播时，您都会看到您的注释。

### 程序 7.19：插入和定位注释

```
ods pdf file="program7_19.pdf";
proc document name=mylib.chap7;
   dir example;
   note mynote="Please consider the environment when printing this document" /
      first just=1;
   replay reg;
   run;
quit;
ods pdf close;
```

输出 7.17 显示了带有注释的重播。

### 输出 7.17：文档顶部位置带有 NOTE 的文档重播

![](img/5e72b5a251c4c39180ac865deb58499c_227_0.png)

如果您不再想保留注释，可以将其删除或隐藏。程序 7.20 演示了隐藏。删除的工作方式类似，无需单独示例。

### 程序 7.20：使用 HIDE 语句从重播中排除注释

```
ods html file="program7_20.html";
proc document name=mylib.new;
   dir univariate\mpg_highway;
   hide table#1;
   run;
   replay;
   run;
   quit;
ods html close;
```

输出 7.18 显示的重播不再显示该注释，但仍会继续显示 SAS 生成的注释，“The MODE...” 这实际上是一个后置注释，可以使用 OBANOTE 语句进行操作。

### 输出 7.18：隐藏注释

![](img/5e72b5a251c4c39180ac865deb58499c_228_0.png)

本节的要点是，虽然 ODS TEXT= 在程序运行时将注释发送到文档很合适，但 NOTE 语句允许您在程序运行后记录想法，而无需重新运行原始分析。

此数据的一个值得注意的方面是，似乎有一辆异常汽车每加仑油可行驶近 70 英里。程序 7.21 向您展示了如何对此事实做注释。在撰写本书时，美国汽油价格为每加仑 4 美元。对高里程的兴趣正在高涨！

```
Program 7.21: Inserting Your Own Notes
ods html file="program7_21.html";
proc document name=mylib.new;
   dir concatenate\mpg\highway#1;
   note iwanthiscar "Apparently there is a car that
   gets 66 miles to the gallon" /before=extreobs;
   note iwanthis "Need to come back to investigate further. Outlier, or money saver?" /after=iwanthiscar#1;
   replay;
   run;
   quit;
   ods html close;
```

此程序除了演示注释外，还是一个回顾注释序号工作方式的好机会。如果您正在创建新注释，不能使用序号。如果使用，SAS 会发出错误消息 iwanthis#1 是无效路径。为了创建新注释，您需要在不使用序号的情况下进行。一旦新注释插入目录，您可以将其路径作为定位参数，与任何其他路径一样使用。

没有必要为两个注释使用相同的名称。作者这样做是为了避免文档中散布太多不同的文本注释名称。但是，注释的路径名是必需的。

文档相关部分的重播显示为输出 7.19。

### 输出 7.19：带有注释的极端观察值

显然有一辆汽车每加仑油可行驶 66 英里

需要稍后返回进一步调查。异常值，还是省钱之选？

| 极端观察值 | | | |
|---|---|---|---|
| 最低 | | 最高 | |
| 值 | 观察值 | 值 | 观察值 |
| 36 | 23 | 44 | 10 |
| 36 | 14 | 46 | 24 |
| 36 | 6 | 51 | 7 |
| 36 | 5 | 51 | 16 |
| 36 | 4 | 66 | 8 |

展品于 14APR12 打印

注释的字体与 ODS TEXT= 的字体不同，尽管它们都作为文档中的注释存储。

如果您熟悉 ODS STYLES 并想了解详细信息，了解 ODS TEXT= 注释的样式为 UserText，而使用 PROC DOCUMENT 创建的注释的样式为 Note，这可能会有所帮助。

## 文档注释与对象注释的比较

本章介绍了两种类型的注释，文档注释和 OBANOTES（以及其对称的表亲 OBBNOTES），但您何时可能更喜欢 *文档注释*？

- 当您希望在两个展品之间放置文本，但不希望文本与特定表格关联时。您可能已经在未意识到的情况下见过注释。当输出保存到 DOCUMENT 目标时，关于分析进度的一般评论（例如“估计已收敛”）会实现为注释。
- 当您感觉可能希望将讨论移动到重播序列的不同位置，例如从对象之后移动到之前时。通过使用对象注释很难做到这一点。
- 当您希望目录仅包含注释，重播时这些注释将作为一段文本播放（尽管可能需要一些格式调整）时。

使用 NOTE 语句创建的文档注释具有自己的路径，并且支持文件管理语句。

### 您何时可能更喜欢 *对象注释*？

- 当注释文本仅在特定表格的上下文中才有意义时。
- 当您确定希望文本始终随对象一起，无论对象被复制或移动到何处时。

## 示例文档的最终版本

程序 7.22 添加了其余标签并调整了一些标题。现在，示例报告已准备就绪，可以单独打印，也可以剪切并粘贴到标准书面报告中。

```
Program 7.22: Final Report
ods pdf file='Final Changes.pdf';
ods html file='final changes.html';
proc document name=myLib.chap7;
dir example\eg;
setlabel ^ "Height Weight study for SASHELP.CLASS Data," 1
obtitle parameterestimates#2
obpage parameterestimates#2;
obtitle parameterestimates#2;
obanote 4 parameterestimates#2 "Comments here, mean SOLELY to
illustrate the OBANOTE statement are not";
obanote 5 parameterestimates#2 "intended to illustrate or recommend
generally accepted statistical procedure." 3
/* get the bookmarks right */
setlabel parameterestimates#1 "Table 1: Weight vs. Height for Females";
setlabel footplot#1 "Graph 1: Line of Best Fit (Females)";
setlabel parameterestimates#2 "Table 2: Weight vs. Height for Males";
setlabel footplot#2 "Graph 2: Line of Best Fit (Males)"; 4
run;
replay;
run;
run;
quit;
ods pdf close;
ods html close;
```

- 1. 设置标签使书签部分更易于阅读。主文件夹 example#1 和主文件夹 reg#1 均设置了标签。这些标签将重点从文件夹的内容转移到其用途上。
- 2. 在 SEX=M 的表格和图表之前插入页面可将其区分开来，并使 parameterestimates#2 的标题在页面上可见。由于大部分介绍材料已打印在第一页上，第二个标题仅限于重新打印 BY 行。
- 3. 如果需要更改任何上下文项目的措辞，可以通过在现有对象上提交另一个 OBANOTE、OBBNOTE、OBTITLE、OBSTITLE 或 OBFOOTN 语句来更新文本。
- 4. 同样，设置标签使文档列表和书签（出现时）更易于阅读。脚注不是文档的一部分；它是活动脚注。以活动脚注的方式这样做更容易，因此您不需要将其添加到每个对象。

输出 7.20 显示了所有更改的结果。

### 输出 7.20：示例文档的最终版本

### 书签

- SASHELP.CLASS 数据的身高体重研究
- 表 1：女性体重 vs 身高
- 图 1：女性最佳拟合线
- 表 2：男性体重 vs 身高
- 图 2：男性最佳拟合线

### 目标文件

SASHELP.CLASS 分析
表 1：参数估计
模型：MODEL1
因变量：Weight
排序

| 变量 | 参数估计 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|
| 截距 | -141.0989 | 40.6074 | -3.48 | 0.0044 |
| 身高 | 3.4246 | 0.9744 | 3.51 | 0.0040 |

![](img/5e72b5a251c4c39180ac865deb58499c_232_0.png)

### Sex=M

| 变量 | 参数估计 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|
| 截距 | -141.0989 | 40.6074 | -3.48 | 0.0044 |
| 身高 | 3.4246 | 0.9744 | 3.51 | 0.0040 |

注意：模型语句中的 t 检验检验的是 H0: beta=0 而不是 H0: beta=1。身高以英寸为单位，截距为 5 英寸。要检验 H0: beta=1，请使用 ESTIMATE 语句。ESTIMATE 语句的置信限和 p 值被认为是公认的统计程序。

![](img/5e72b5a251c4c39180ac865deb58499c_232_1.png)

这是本章中逐步开发的自定义报告。此时，您不仅可以在不重新运行的情况下将 SAS 过程输出进行基本重播到多个目标，还可以构建没有文档就难以构建的自定义报告。这是一个强大的工具集，可用于在不重新运行原始分析的情况下创建和管理输出。当然，您现在可以将其打印到支持图形的任何目标。





## 摘要

本章展示了如何更改与输出对象相关的不同类型的样式、脚注和对象注释。输出的这些方面称为 *上下文*。除了对象注释，DOCUMENT 过程还允许文档注释，这些注释不绑定到任何特定的输出对象。

# 第 8 章：导出到数据集

- 简介
- 将 ODS OUTPUT 目标与文档设施相结合的威力
- ODS OUTPUT 目标
- ODS OUTPUT 语句
- 不带文档的 ODS OUTPUT 目标
- 带文档的 ODS OUTPUT 目标
- 从文档中合并数据集
  - 合并 OUTPUT 和 DOCUMENT 目标
- ODS OUTPUT 与 DOCUMENT 过程的数据集
  - 简单列表输出
  - 文档数据列表的内容
  - 使用 CALL EXECUTE 有条件地执行 DOCUMENT 过程
- SASEDOC 引擎
  - 访问输出目录
  - SASEDOC 引擎的应用
  - SASEDOC 引擎与序列号
- 摘要

## 简介

ODS 文档输出可以转换为 SAS 数据集。借助将输出对象导出到数据集的功能，您可以使用传统的 DATA 步骤操作来创建额外的输出，并从旧报告构建新报告，同时确信您的新报告将与过去的报告保持一致。

例如，如果您收到一份包含一些表格的文档，并且想要基于这些表格中的数据创建一个图表，请使用 ODS OUTPUT 目标将表格提取到数据集中。然后，编写 SAS ODS 图形代码来构建图表。相反，SAS 图表可以转换为表格，然后可用于注释图表，或转换为讨论图表的文本。

回顾 ODS OUTPUT 目标后，您将学习如何使用 ODS OUTPUT 目标创建一个将两个独立表格中的分析合并在一起的数据集。

SASEDOC LIBNAME 引擎提供了另一种访问存储在文档中的 ODS 输出的方式。在本章末尾，将对这两种方法进行比较和对比。

## 将 ODS OUTPUT 目标与文档设施相结合的威力

将 DOCUMENT 过程的输出发送到 OUTPUT 目标是一个强大的工具，因为您可以轻松地将存储在文档中的给定过程的所有输出收集到单个数据集中。即使输出分散在多个目录中，甚至分散在多个文档中，此方法也有效。

在进入下一个示例之前，请花点时间考虑一下，使用 ODS 输出和 DOCUMENT 过程合并数据集如何能让您的生活更轻松。以下是一些说明两个目标协同工作的更多场景：

- 您有几个图表想要合并为一个图表。如果您的图表是使用保存图表中数据的 SAS 选项保存的，您可以恢复两个系列，并将它们合并为一个新图表，而无需关闭 SAS 会话。如果您只是将数据保存为位图，则无法做到这一点。

- 您已运行多个分析，现在希望为每个分析获取汇总统计信息。如果输出保存在名为 FitStatistics 的路径中，REPLAY 语句将允许您将每个 FitStatistics 表导出到单个数据集中。将这种易于管理的方式与在各种电子表格中查找过去几周的数据，然后将其剪切并粘贴到新表格中的繁琐工作进行对比。

- 为简洁起见，提供的示例演示了如何从单个 UNIVARIATE 过程创建 SAS 数据集输出。为了设想可能性，请想象仅根据存储的输出，将本季度的结果与多个之前季度的结果合并。如果查找原始数据集不切实际或不可能怎么办？幸运的是，如果您已将结果保存在 ODS 文档中，这种比较非常简单。

- 您希望获取最近十个季度的销售报告。如果每个季度的报告都存储在同一文档中，REPLAY 语句可以将它们全部放入单个数据集中。事实上，即使报告存储在不同的文档中，这也是成立的。

## ODS OUTPUT 目标

本节讨论 ODS OUTPUT 目标。这对某些读者来说可能是复习，但提出此讨论是因为本书不假设读者具有 ODS OUTPUT 经验。

第一个示例使用示例程序说明概念。这些插图将程序与 ODS 的不同方面联系起来。

## ODS OUTPUT 语句

以下是 ODS OUTPUT 语句的语法：

```
ODS OUTPUT data-set-definition(s);
```

以下是 data-set-definition 的语法：

```
output-object-specification(<MATCH_ALL >) = data set;
```

目前，输出对象规范将简单地是 ODS 名称。请回顾，所有 ODS 输出都有一个名称，如第 2 章“ODS DOCUMENT 目标”中所述。有几篇文章和书籍全面讨论了 ODS OUTPUT 目标的每个选项。请参阅《Output Delivery System: The Basics and Beyond》或《Output Delivery System: User’s Guide: Second Edition》。

## 不带文档的 ODS OUTPUT 目标

定义 ODS OUTPUT 语句后，是时候使用程序和图示来说明该过程了。

ODS OUTPUT 目标将 SAS 输出发送到数据集。OUTPUT 目标为您想要保存的每种对象类型要求一个单独的数据集名称。这意味着您需要知道要发送到 OUTPUT 目标的每个输出的 ODS 名称。您还需要决定将存储该数据的数据集的名称。

```
Program 8.1: Saving Objects to Data Sets Using the OUTPUT Destination
ods output quantiles=distrs
    basicmeasures=summaries;
proc univariate data=sashelp.cars;
    where type ^= 'SUV';
    var mpg_highway;
    run;
ods output close;
```

ODS OUTPUT 语句告诉目标在目标打开期间获取它看到的每个 quantiles 对象，并将该数据插入到数据集 distrs 中。同样，ODS 将所有 BasicMeasures 表格输出保存到名为 Summaries 的单个数据集中。当目标关闭时，将创建数据集。该过程如图 8.1 所示。

### Figure 8.1: The OUTPUT Destination without the Document

![](img/5e72b5a251c4c39180ac865deb58499c_239_0.png)

| 分位数 | 估计值 |
|---|---|
| 100% 最大值 | 27.0000 |
| 99% | 27.0000 |
| 95% | 27.0000 |
| 90% | 26.0000 |
| 75% Q3 | 24.0000 |
| 50% 中位数 | 21.0000 |
| 25% Q1 | 19.0000 |
| 10% | 17.0000 |
| 5% | 17.0000 |
| 1% | 17.0000 |
| 0% 最小值 | 17.0000 |

| 位置 | 变异性 |
|---|---|
| 均值 21.68000 | 标准差 3.00998 |
| 中位数 21.00000 | 方差 9.06000 |
| 众数 19.00000 | 极差 10.00000 |
| | 四分位距 5.00000 |

如果在 ODS OUTPUT 目标打开期间提交多个 UNIVARIATE 过程，则创建的数据集还将包括该过程输出中的 basicmeasures 和 quantiles 输出。

```
Program 8.2: Combining Output
*/ from Program 8.1 */
proc sort data=sashelp.cars out=WORK.cars;
where upcase(type) ne 'HYBRID';
by origin type;
run;
ods output basicmeasures=b quantiles=q;
proc univariate data=cars;
by origin type;
var mpg_highway mpg_city;
run;
```

输出 8.1 显示了 basicmeasures 和 quantiles 对象如何合并到单个数据集中。
由于数据集由多个对象组成，您需要一种方法来确定数据集各部分的来源。如果在原始分析中使用了 BY 组，则 BY 组变量位于数据集中。其他确定输出内容的变量，例如 VAR 语句中使用的变量，也会包含在内。

如果在程序 8.1 之后立即运行程序 8.2，则您的原始输出不会丢失。
程序 8.2 将输出对象保存到与程序 8.1 不同的名称中。

### 表 8.1：程序 8.1 和 8.2 创建的数据集

| 数据集名称 | 内容 |
| :--- | :--- |
| WORK.DISTRS | Quantiles 输出 (SUV,MPG,HIGHWAY) |
| WORK.SUMMARIES | Basicmeasures 输出 |
| WORK.B | 所有 BY 组的 Basicmeasures 输出 |
| WORK.Q | 所有 BY 组的 Quantiles 输出 |

只要您选择的名称与先前的名称不冲突，您的输出就不会被覆盖。

### Output 8.1: Combined BasicMeasures Output

| 观测值 | 来源 | 类型 | 变量名 | 位置度量 | 位置值 | 变量度量 | 变量值 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 亚洲 | SUV | MPG_City | 均值 | 17.32000 | 标准差 | 2.76466 |
| 2 | 亚洲 | SUV | MPG_City | 中位数 | 17.00000 | 方差 | 7.64333 |
| 3 | 亚洲 | SUV | MPG_City | 众数 | 17.00000 | 极差 | 9.00000 |
| 4 | 亚洲 | SUV | MPG_City | | _ | 四分位距 | 4.00000 |
| 5 | 亚洲 | SUV | MPG_Highway | 均值 | 21.68000 | 标准差 | 3.00998 |
| 6 | 亚洲 | SUV | MPG_Highway | 中位数 | 21.00000 | 方差 | 9.06000 |
| 7 | 亚洲 | SUV | MPG_Highway | 众数 | 19.00000 | 极差 | 10.00000 |
| 8 | 亚洲 | SUV | MPG_Highway | | _ | 四分位距 | 5.00000 |
| 9 | 亚洲 | 轿车 | MPG_City | 均值 | 22.84043 | 标准差 | 4.93899 |
| 10 | 亚洲 | 轿车 | MPG_City | 中位数 | 21.00000 | 方差 | 24.39362 |
| 11 | 亚洲 | 轿车 | MPG_City | 众数 | 18.00000 | 极差 | 20.00000 |
| 12 | 亚洲 | 轿车 | MPG_City | | _ | 四分位距 | 7.00000 |

### Output 8.2: The Quantiles Output





## 使用 OUTPUT 目标合并数据集

| Obs | Origin | Type | VarName | Quantile | Estimate |
|---|---|---|---|---|---|
| 1 | Asia | SUV | MPG_Highway | 100% 最大值 | 27.0 |
| 2 | Asia | SUV | MPG_Highway | 99% | 27.0 |
| 3 | Asia | SUV | MPG_Highway | 95% | 27.0 |
| 4 | Asia | SUV | MPG_Highway | 90% | 26.0 |
| 5 | Asia | SUV | MPG_Highway | 75% Q3 | 24.0 |
| 6 | Asia | SUV | MPG_Highway | 50% 中位数 | 21.0 |
| 7 | Asia | SUV | MPG_Highway | 25% Q1 | 19.0 |
| 8 | Asia | SUV | MPG_Highway | 10% | 17.0 |
| 9 | Asia | SUV | MPG_Highway | 5% | 17.0 |
| 10 | Asia | SUV | MPG_Highway | 1% | 17.0 |
| 11 | Asia | SUV | MPG_Highway | 0% 最小值 | 17.0 |
| 12 | Asia | SUV | MPG_City | 100% 最大值 | 22.0 |
| 13 | Asia | SUV | MPG_City | 99% | 22.0 |
| 14 | Asia | SUV | MPG_City | 95% | 22.0 |
| 15 | Asia | SUV | MPG_City | 90% | 21.0 |

虽然超出了本章的范围，但 ODS OUTPUT 目标还有其他可供探索的选项，例如控制输出是保存到单个大型数据集还是多个较小的数据集。

## 与文档一起使用的 ODS OUTPUT 目标

当您使用 REPLAY 语句将存储在文档中的过程输出发送到 OUTPUT 目标时，ODS OUTPUT 目标可以创建与将过程输出直接发送到 OUTPUT 目标时所创建的相同数据集。

程序 8.3 演示了涉及文档时的工作流程。与第 2 章，“ODS DOCUMENT 目标”中的讨论类似，将 SAS 过程输出保存到文档中涉及一个中间步骤。

### 程序 8.3：共同使用 ODS OUTPUT 和 ODS DOCUMENT

```
ods output quantiles=q
    basic.measures=b;
proc document name=my.lib.quickstart;
    replay / dest=output;
    run;
    quit;
ods output close;
```

程序 8.3 不会生成可打印的输出。不过，它确实会创建作为输出 8.3 摘录的两个数据集。

### 输出 8.3a：将 Basic.Measures WORK.B 输出重播到数据集

| Type | VarName | Measure of Location | Value of Measure of Location | Measure of Variability | Value of Measure of Variability |
|---|---|---|---|---|---|
| SUV | MSRP | 均值 | 29569.0 | 标准差 | 11843 |
| SUV | MSRP | 中位数 | 27560.0 | 方差 | ******** |
| SUV | MSRP | 众数 | . | 极差 | 47637 |
| SUV | MSRP | | - | 四分位距 | 13391 |
| SUV | Invoice | 均值 | 26916.5 | 标准差 | 9965 |
| SUV | Invoice | 中位数 | 24843.0 | 方差 | 99294671 |
| SUV | Invoice | 众数 | . | 极差 | 39506 |
| SUV | Invoice | | - | 四分位距 | 11554 |

### 输出 8.3b：将 Quantiles WORK.Q 输出到数据集

| Origin | Type | VarName | Quantile | Estimate |
|---|---|---|---|---|
| 亚洲 | SUV | MSRP | 100% 最大值 | 64800 |
| 亚洲 | SUV | MSRP | 99% | 64800 |
| 亚洲 | SUV | MSRP | 95% | 54765 |
| 亚洲 | SUV | MSRP | 90% | 45700 |
| 亚洲 | SUV | MSRP | 75% Q3 | 33840 |
| 亚洲 | SUV | MSRP | 50% 中位数 | 27560 |
| 亚洲 | SUV | MSRP | 25% Q1 | 20449 |
| 亚洲 | SUV | MSRP | 10% | 18892 |
| 亚洲 | SUV | MSRP | 5% | 18690 |
| 亚洲 | SUV | MSRP | 1% | 17163 |
| 亚洲 | SUV | MSRP | 0% 最小值 | 17163 |
| 亚洲 | SUV | Invoice | 100% 最大值 | 56455 |
| 亚洲 | SUV | Invoice | 99% | 56455 |

图 8.2 展示了该程序背后的流程。与程序 8.1 类似，程序 8.3 中的 ODS OUTPUT 语句 1 声明了哪些 ODS 输出将转换为数据集，这取决于 ODS 名称以及将保存该输出的 SAS 数据集的名称。

REPLAY 语句现在使用 / DEST=OUTPUT 2 选项将输出定向到数据 OUTPUT 目标。创建的文件名称位于 ODS 输出语句中。输出数据集 *不* 名为 output。OUTPUT 目标正在幕后等待其正在侦听的特定输出对象。严格来说，没有必要包含此选项，因为 DOCUMENT 过程会将输出发送到所有打开的目标。在此示例中，只有 OUTPUT 目标是我们关心的。因此，使用 DEST=OUTPUT 选项时，只有 OUTPUT 目标接收输出。

在完成写入后，关闭任何目标始终是良好的做法。OUTPUT 目标也不例外。3

图 8.2 与图 8.1 的区别在于，UNIVARIATE 过程输出已被 DOCUMENT 过程中的 REPLAY 语句所取代。

### 图 8.2：与文档一起使用的 ODS

| 列出的内容： | MyLib.Quickstart\\outreplay#1 |
| 排序依据： | 插入顺序 |
| 层级数量： | 全部 |
| 路径 | 类型 |
| outreplay#1\\Univariate#1 | 目录 |
| outreplay#1\\Univariate#1\\MPG_Highway#1 | 目录 |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\Moments#1 | 表 |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\BasicMeasures#1 | 表 |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\TestsForLocation#1 | 表 |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\Quantiles#1 | 表 |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\ExtremeObs#1 | 表 |

REPLAY/DEST=OUTPUT

输出目标正在等待生成 BasicMeasures 和 Quantiles 输出对象。

| Quantile | Estimate |
|---|---|
| 100% 最大值 | 27.0000 |
| 99% | 27.0000 |
| 95% | 27.0000 |
| 90% | 26.0000 |
| 75% Q3 | 24.0000 |
| 50% 中位数 | 21.0000 |
| 25% Q1 | 19.0000 |
| 10% | 17.0000 |
| 5% | 17.0000 |
| 1% | 17.0000 |
| 0% 最小值 | 17.0000 |

| 位置 | | 变异性 | |
|---|---|---|---|
| 均值 | 21.68000 | 标准差 | 3.00998 |
| 中位数 | 21.00000 | 方差 | 9.06000 |
| 众数 | 19.00000 | 极差 | 10.00000 |
| | | 四分位距 | 5.00000 |

## 从文档合并数据集

现在您已经了解如何从存储在文档中的过程输出创建数据集，您还应该意识到，您可以对这些数据集执行与 DATA 步骤代码相同的任何操作。

没有 ODS 文档，以下情况将难以实现。假设本分析的原始数据集 WORK.CARS 丢失了。此外，如果您没有实际方法来恢复原始数据集或运行原始分析代码，该怎么办？现在，如果您被要求比较通常保存在单独表格中的数据，该怎么办？例如，不同国家和类型汽车的每加仑英里数（Miles per Gallon）的中位数如何比较？使用 ODS 文档，这很容易。您可以将文档对象重播到 OUTPUT 目标数据集，并提取与中位数相关的记录。程序 8.4 演示了如何执行此操作：

```
Program 8.4: Combining Reports Using the OUTPUT Destination
ods output basics=b quantiles=q moments=m;
title "Combining Data Sets using the OUTPUT Destination";
proc document name=myLib.quickstart;
replay univariate (where=(_path_ ^? 'MPG')) / dest=output ;
run;
quit;
ods output close;
```

输出 8.4 显示了每个表的摘录。一旦 OUTPUT 目标以表格形式创建您的数据，您就可以将它们合并为新的展示内容。本节中其余的程序说明了一个应用程序，您可以想象许多其他应用程序。尽管 moments 对象未再次使用，但它被保留下来，因为它经常包含有用的参考信息，例如每个类别中的汽车数量。

### 输出 8.4：用于构建合并展示内容的输出表

### 矩

| Obs | Origin | Type | VarName | Label1 | cValue1 | nValue1 | Label2 | cValue2 | nValue2 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 亚洲 | SUV | MPG_City | N | 25 | 25.000000 | 权重总和 | 25 | 25.000000 |
| 2 | 亚洲 | SUV | MPG_City | 均值 | 17.32 | 17.320000 | 观测值总和 | 433 | 433.000000 |
| 3 | 亚洲 | SUV | MPG_City | 标准差 | 2.76465791 | 2.764658 | 方差 | 7.64333333 | 7.643333 |
| 4 | 亚洲 | SUV | MPG_City | 偏度 | 0.12662092 | 0.126621 | 峰度 | -0.8227381 | -0.822738 |
| 5 | 亚洲 | SUV | MPG_City | 未校正平方和 | 7683 | 7683.000000 | 校正平方和 | 183.44 | 183.440000 |
| 6 | 亚洲 | SUV | MPG_City | 变异系数 | 15.9622281 | 15.962228 | 均值标准误 | 0.55293158 | 0.552932 |

### 基本度量

| Obs | Origin | Type | VarName | LocMeasure | LocValue | VarMeasure | VarValue |
|---|---|---|---|---|---|---|---|
| 1 | 亚洲 | SUV | MPG_City | 均值 | 17.32000 | 标准差 | 2.76466 |
| 2 | 亚洲 | SUV | MPG_City | 中位数 | 17.00000 | 方差 | 7.64333 |
| 3 | 亚洲 | SUV | MPG_City | 众数 | 17.00000 | 极差 | 9.00000 |
| 4 | 亚洲 | SUV | MPG_City | | | 四分位距 | 4.00000 |
| 5 | 亚洲 | SUV | MPG_Highway | 均值 | 21.68000 | 标准差 | 3.00998 |




| 观测数 | 来源 | 类型 | 变量名 | 分位数 | 估计值 |
|---|---|---|---|---|---|
| 1 | 亚洲 | SUV | MPG_City | 100% 最大值 | 22.0 |
| 2 | 亚洲 | SUV | MPG_City | 99% | 22.0 |
| 3 | 亚洲 | SUV | MPG_City | 95% | 22.0 |
| 4 | 亚洲 | SUV | MPG_City | 90% | 21.0 |
| 5 | 亚洲 | SUV | MPG_City | 75% Q3 | 19.0 |
| 6 | 亚洲 | SUV | MPG_City | 50% 中位数 | 17.0 |
| 7 | 亚洲 | SUV | MPG_City | 25% Q1 | 15.0 |
| 8 | 亚洲 | SUV | MPG_City | 10% | 13.0 |
| 9 | 亚洲 | SUV | MPG_City | 5% | 13.0 |
| 10 | 亚洲 | SUV | MPG_City | 1% | 13.0 |
| 11 | 亚洲 | SUV | MPG_City | 0% 最小值 | 13.0 |

## 程序 8.5：重塑数据

程序 8.5 重塑并排序数据，以便按国家比较变量。该程序将 type 重命名为 vehicle_type，以使变量名称更具体。

```
data medians;
   length mileage_type $8; /* to avoid truncation */
   set q;
   where quantile='50% Median';
   mileage_Type=substr(varname,5); /* remove MPG_ */
   drop varname;
   rename type=vehicle_type; /* to clarify variable names */
run;

proc sort data=medians;
   by mileage_type vehicle_type origin;
run;
```

medians 数据集如输出 8.5 所示。

## 输出 8.5：重塑后的数据

| 观测数 | 里程类型 | 车辆类型 | 来源 | 估计值 |
|---|---|---|---|---|
| 1 | 城市 | SUV | 亚洲 | 17.0 |
| 2 | 城市 | SUV | 欧洲 | 14.5 |
| 3 | 城市 | SUV | 美国 | 15.0 |
| 4 | 城市 | 轿车 | 亚洲 | 21.0 |
| 5 | 城市 | 轿车 | 欧洲 | 19.0 |
| 6 | 城市 | 轿车 | 美国 | 20.0 |
| 7 | 城市 | 运动车 | 亚洲 | 20.0 |
| 8 | 城市 | 运动车 | 欧洲 | 18.0 |
| 9 | 城市 | 运动车 | 美国 | 17.0 |
| 10 | 城市 | 卡车 | 亚洲 | 16.5 |
| 11 | 城市 | 卡车 | 美国 | 15.5 |
| 12 | 城市 | 旅行车 | 亚洲 | 21.0 |
| 13 | 城市 | 旅行车 | 欧洲 | 19.0 |
| 14 | 城市 | 旅行车 | 美国 | 22.0 |
| 15 | 高速公路 | SUV | 亚洲 | 21.0 |
| 16 | 高速公路 | SUV | 欧洲 | 19.0 |

程序 8.6 基于 medians 数据构建组合图，延续此扩展示例。

```
Program 8.6: Building a Graph from Reshaped Data
ods html file="program8_6.html";
options device=png;
proc sgpanel data=medians;
   panelby vehicle_type mileage_type / layout=lattice columns=2;
   vbar origin / response=estimate datalabel=estimate;
   run;
ods html close;
```

如果您想使此图表更加复杂（例如，通过包含 SGPANEL 过程的其他功能），您随时可以这样做。文档设施使尝试输出外观变得更加容易，因为您的输出始终在等待您，可通过 REPLAY 语句使用。

## 输出 8.6：图表摘要

![](img/5e72b5a251c4c39180ac865deb58499c_248_0.png)

要进行其他注释，您可以将此图表放回文档中，并使用所有注释技术为文档提供额外上下文，例如更新的脚注、脚注、后注或文档注释。

程序 8.7 展示了如何创建这些新展品，存储在 mylib.quickstart 的自有文件夹中。尽管此程序本质上是带有不同标题信息的程序 8.6，但它作为现有材料的复习而包含在内。添加了标签，以使 LIST 语句的输出更易读，而前注和后注都为图形输出提供了额外见解。此外，此输出始终可在 new_exhibits 文件夹中供您随时重播。现在，除了单纯的“输出”之外，您拥有了结合数据与见解的演示文稿。您可以轻松将此演示文稿的重播（方便地存储在单独文件夹中）添加到您向观众展示的输出中。

```
Program 8.7: Output Stored and Annotated
ods html file="program 8.7.html";
ods graphics / width=3.5in height=3in;
proc document name=mylib.quickstart;
dir new_exhibits;
dir sgpanel;
setlabel sgpanel#1 'SUV and Sedan';
setlabel sgpanel#2 'Sports and Truck';
setlabel sgpanel#3 'Wagons';
list / details;
obtain sgpanel#1 'Analyses of City MPG by Origin and Type';
obtain sgpanel#2 'Notice that USA has lowest MPG in City Mileage for Sports Cars';
obanote sgpanel#3' Notice that USA has highest MPG in City Mileage for Wagons';
run;
replay;
run;
quit;
ods html close;
```

## 输出 8.7：显示添加到图表的注释的列表和修订后的输出

### 本示例中的图表列表

| 列出的对象: Mylib.Quickstart_new_exhibits#1Sgpanel#1 |
| 排序方式: 插入 |
| 层级数: 1 |
| 观测数 | 路径 | 类型 | 标签 | 分页 |
|---|---|---|---|---|
| 1 | \new_exhibits#1Sgpanel#1SGPanel#1 | 图表 | SUV 和轿车 | 之前 |
| 2 | \new_exhibits#1Sgpanel#1SGPanel#2 | 图表 | 运动车和卡车 | |
| 3 | \new_exhibits#1Sgpanel#1SGPanel#3 | 图表 | 旅行车 | |

![](img/5e72b5a251c4c39180ac865deb58499c_249_0.png)

注意，美国在城市里程中对运动车的 MPG 最低。

![](img/5e72b5a251c4c39180ac865deb58499c_249_1.png)

注意，美国在城市里程中对旅行车的 MPG 最高。

## 合并 OUTPUT 和 DOCUMENT 目标

到目前为止，本章的一个主要主题一直是：将文档重播到 OUTPUT 目标，有可能以强大的新方式合并输出。回顾如下：

- 1. 使用 REPLAY 语句，将输出发送到 OUTPUT 目标。这将创建可在 DATA 步骤中使用的表。
- 2. 使用 DATA 步骤编程重塑输出数据。
- 3. 创建新输出，如果需要，可将其存回文档中。

此过程可以将输出汇总到单个表中，即使这些输出是在不同时间重播的。

将此过程与没有文档设施的替代方案进行对比。首先，您需要在输出中搜索想要的两个表。然后，需要将它们重新导入 SAS 数据集。当然，您还没有完成。由于已导入外部数据，您还有额外的数据清理步骤。然后，最后，完成这些工作后，继续进行额外分析。

更好的做是，您可以直接从文档重播到数据集，始终将数据保持在 SAS 格式中，只需花费最少的时间和精力。

## ODS OUTPUT 和 DOCUMENT 过程的数据集

由于本章的主题是在 ODS 文档对象和 SAS 数据集之间进行转换，值得指出的是，DOCUMENT 过程的 LIST 语句的输出本身可以通过 OUTPUT 目标转换为 SAS 数据集。

本节介绍了此技术的两个应用：修订列表输出以创建目录，以及编写代码以遍历此列表。

## 简单列表输出

LIST 语句的 ODS 输出对象具有 ODS 名称属性。要将顶级列表导出到数据集，请使用类似于程序 8.8 的代码。

```
Program 8.8: Outputting LIST Data to a Data Set
ods listing close;
proc document name=mylib.firstdoc;
ods output properties=simple; ①
list / details;
run; ②
ods output close;
quit;
```

- ① 在这种情况下，ODS OUTPUT 语句使此 LIST 语句的输出进入 SAS 数据集 work.simple。为避免 ODS OUTPUT 目标尝试捕获其他文档语句的输出，ODS OUTPUT 语句紧密地包围在 LIST 语句周围。
- ② 请记住至关重要的 RUN 语句。如果没有此语句，您可能会看到类似这样的错误消息：
- 错误：输出目标未激活

如果您看到这样的消息，可能会感到惊讶，因为 ODS OUTPUT 语句确实已经执行。但是，OUTPUT 目标所做的只是在每个 RUN 组结束时将输出添加到 SAS 数据集。如果省略最后的 RUN 语句，OUTPUT 目标将看不到该 RUN 组的输出。当执行 CLOSE 语句时，目标不再处于活动状态，因此不再向其发送任何输出。




## 文档数据列表的内容

程序 8.9 演示了如何创建文档的详细列表，以及 BY 组变量。

### 程序 8.9：将文档作为数据集的完整列表

```
%let docname=mylib.firstdoc;
%let outds=detail;
proc document name=&docname.;
ods output properties=&outds.;
list / levels=all bygroups details;
run;
ods output close;
proc contents data=&outds. Varnum;
run;
```

### 输出 8.8：文档 LIST/DETAILS 命令输出到数据集

| # | 变量 | 类型 | 长度 | 格式 |
|---|---|---|---|---|
| 1 | 路径 | 字符型 | 512 | |
| 2 | 类型 | 字符型 | 9 | |
| 3 | 大小 | 数值型 | 8 | 12. |
| 4 | 创建时间 | 数值型 | 8 | DATETIME19. |
| 5 | 修改时间 | 数值型 | 8 | DATETIME19. |
| 6 | 符号链接 | 字符型 | 512 | |
| 7 | 标签 | 字符型 | 256 | |
| 8 | 模板 | 字符型 | 512 | |
| 9 | 分页符 | 数值型 | 8 | |
| 10 | 性别 | 字符型 | 1 | |

其中大部分内容的说明已在第 4 章“使用 DOCUMENT 过程列出文档”中讨论过。你在上一章中已见过 Pagebreak。Symlink 将在第 10 章“使用链接”中讨论。SEX 是一个 BY 组变量。BY 组变量出现在列表的最后，因为它们随文档而变化。

### 程序 8.10：显示输出数据集

```
proc print data=detail(obs=3);
id path;
var type size created label/ full output would be very wide*/;
run;
```

数据集的前三行显示为输出 8.9。

### 输出 8.9：作为数据集的文档列表

| 路径 | 类型 | 大小 | 创建时间 | 标签 |
|---|---|---|---|---|
| \Univariate#1\ByGroup1#1\Height#1\Moments#1 | 表 | 619 | 14APR2012:17:47:01 | 矩 |
| \Univariate#1\ByGroup1#1\Height#1\BasicMeasures#1 | 表 | 526 | 14APR2012:17:47:01 | 位置和变异性的基本措施 |
| \Univariate#1\ByGroup1#1\Height#1\TestsForLocation#1 | 表 | 578 | 14APR2012:17:47:01 | 位置检验 |

## 使用 CALL EXECUTE 有条件地执行 DOCUMENT 过程

你可以使用列表数据集（如输出 8.7 所示），来演示如何为文档列表的每个元素执行 SAS 代码。

当然，你可以使用 CALL EXECUTE 例程编写与 DOCUMENT 过程无关的通用数据驱动代码。但是，本书的重点是使用文档列表作为这种技术输入的便利性。

此程序试图解决的问题是，DOCUMENT 过程会为某些输出自动提供标签。虽然这些标签准确地描述了输出的性质，但它们可能过于简略，无法帮助你记住最初创建和存储输出的原因。例如，文档会自动为 UNIVARIATE 过程的 Quantiles 输出分配标签“Quantiles”。如果标签包含更多细节会更好。此程序基于对象路径中的信息，为对象的标签添加一些细节。

该技术使用 CALL EXECUTE 设施，为每个路径满足特定条件的输出对象调用 DOCUMENT 过程语句。除了路径之外，你还可以使用其他变量来构建条件语句。输出 8.8 包含完整列表。

CALL EXECUTE 例程构建一组代码语句，这些语句在数据集完成后执行。该列表按先进先出（FIFO）顺序构建。当 DATA 步骤终止时，CALL EXECUTE 例程会解析所需的宏变量，然后执行代码。

本示例中的程序使用从 LIST 语句输出生成并存储在数据集中的数据集。回到手头的示例，请注意，此类操作的过程是定义一个宏来执行工作，然后安排在数据集循环的每个步骤中调用该宏。

### 程序 8.11：为所有符合条件的输出对象构建自定义标签

```
%macro doclist(dname=,outds=);
   proc document name=&docname;
      ods output properties=&outds;
   list / levels=bygroups details;
   run;
   ods output close;
   quit;
%mend;
%doclist(docname=mylib.firstdoc,outds=docdata)
%macro setlbl(doc=,obj=,lbl=);
   proc document name=&doc;
      setlabel obj=&obj lbl=&lbl;
   quit;
%mend setlbl;
options mprint mlogic;
   data _null_;
   length command $500;
   set docdata;
   if index(path,'Quant') then do;
      /* build the command */
      /* variable is in third position on the path */
      var=scan(path,3,'.');
      /* strip out sequence number */
      pdpos=index(var,'#');
      var=substr(var,1,pdpos-1);
      /* build the label of the listing components */
      mylbl=catt('Quantiles for ',
      var;
      sex=sex;
      Report = put(today(),year4.);
      command=cats("%setlb(doc=mylib.firstdoc, obj=",
      path, ', lbl="', mylbl, '");');
      put 'executing' command;
      call execute(command);
   end;
   run;

ods html file=newlibs.html;
proc document name=mylib.firstdoc;
list ^(where=(_name_ = "Quantiles")) / details;
run;
quit;
ods html close;
```

- 1 编写此数据驱动程序的第一步是创建驱动数据集。在此例中，它是作为数据集生成的文档列表，如程序 8.7 所示。在本示例中，相同的代码被编写为一个宏。不必将此步骤作为宏来执行，但如果你发现此技术有用，那么将其保存在宏库中会很有帮助。运行此代码后，数据集 docdata 将包含文档的列表。

- 2 构建数据集后，下一步是基于它创建代码。本示例的代码编写一个宏来调用 DOCUMENT 过程，运行命令，然后终止。在此示例中，该宏名为 %setlb，代表“set label”。对该宏的命名没有限制。它是一个普通的 SAS 宏。

   当程序最终由 CALL EXECUTE 运行时，数据集 detail 中的每一行都会对应一次 DOCUMENT 过程调用。如果你担心多次调用 DOCUMENT 过程，之所以这样做，是为了尽可能保持 %setlb 宏和数据集设计的简单性。在实践中，几次额外的 PROC DOCUMENT 调用带来的开销通常是可以接受的。

   如果在 CALL EXECUTE 例程调用中使用宏语言语句，宏的参数可以来自全局环境。作为替代方案，它们可以来自详细文档列表的数据集变量，如输出 8.10 所示。在此示例中，宏将路径和一个作为标签的文本字符串作为参数。传递给宏时，该文本字符串应包含引号。

- 3 请注意，要描述文档的各个部分（如路径或创建日期），不需要下划线。当这些特殊文档变量出现在 DOCUMENT 过程代码中时，需要下划线；但当它们用作 DATA 步骤变量时，则不需要。使用这种数据驱动方法的一个优点是，所有熟悉的 DATA 步骤字符串函数都可用。本示例展示了一些字符变量函数，用于从原始 PROC UNIVARIATE 调用中提取 VAR 语句中使用的变量。Perl 正则表达式也是测试和解析路径的一种可能方法。

- 4 必须将提交给 CALL EXECUTE 的任何代码构建为字符串。这就是为什么 %setlb 的调用被构建为字符串。该字符串将发送给 CALL EXECUTE 例程，并且宏将在条件为真的每一行上运行一次。

变量 command 的最终组合值显示在程序 8.11 的第三个代码块中。

```
%setlb(doc=mylib.firstdoc, path=univariate#1\ByGroup#1\Age#1\Quantiles#1, lbl="Quantiles for Age, Sex=F, reporting year 2011");
```

发送给 CALL EXECUTE 的任何字符串都必须与在开放代码中输入时完全一致。这包括（如果需要）字符串末尾的分号。

- 5 CALL EXECUTE 例程将单个字符串作为参数。该字符串可以是字面量，也可以存储在变量中，然后传递变量名。在此例中，该字符串是步骤 4 中的宏命令。

最后，为了显示标签已更改，最后一块代码重新运行 DOCUMENT 过程以获取新列表。生成 DOCUMENT 过程代码以更新文档的技术是必要的，因为更改 docpath 数据集不会影响原始文档。

### 输出 8.10：重新标记的文档。请注意，标签现在已自定义以匹配路径

| 观测值 | 路径 | 类型 | 字节大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页符 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | \Univariate#1\ByGroup#1\Height#1\Quantiles#1 | 表 | 601 | 04DEC2011:17:10:39 | 04DEC2011:17:10:39 | | base univariate 分位数 | 身高的分位数：性别 = F 报告年份 2011 | |
| 2 | \Univariate#1\ByGroup#1\Age#1\Quantiles#1 | 表 | 597 | 04DEC2011:17:10:39 | 04DEC2011:17:10:39 | | base univariate 分位数 | 年龄的分位数，性别 = F 报告年份 2011 | |

总结来说，第一步是使用 PROC DOCUMENT 和 ODS OUTPUT 目标创建包含文档列表的数据集。然后，将此数据集输入 DATA 步骤，对其进行分析，基于列表数据集构建命令，并通过宏和 CALL EXECUTE 例程执行该命令。





## SASEDOC 引擎

除了 ODS OUTPUT= 语句，还有另一种方法可以将文档条目转换为 SAS 数据集，即通过 SASEDOC LIBNAME 引擎。*引擎* 是底层软件，可让 SAS 将外部数据对象视为 SAS 库来查看。示例包括 ACCESS LIBNAME 引擎，它将 Microsoft Access 数据库视为库。某些引擎（例如 ORACLE 引擎）需要购买额外的许可证。在授权 Base SAS 时，SASEDOC 已包含在内。

此处感兴趣的示例是 SASEDOC 引擎，它将 ODS 文档中的文件夹视为 SAS 库。同样，存储在该文件夹中的任何输出对象都会以该库中的数据集形式呈现给 SASEDOC。示例将在后面介绍。

关于 SASEDOC 引擎有几点警告。首先，使用该引擎创建的库是 *只读* 的。其次，变量名称可能与您预期的不符，因为这是为系统方便而内部格式化的，而不是为您方便。最后，LIBNAME 语句中引用的文档路径名必须包含 LIBNAME 语句中使用的文件夹顶层上的输出对象。

本文作者认为，SASEDOC 应谨慎使用。原因是 ODS OUTPUT 目标可以提取与实际问题中数据实际使用方式更匹配的数据。ODS OUTPUT 目标能够识别对象的模板，而 SASEDOC 并未设计用于处理此功能。

## 访问输出目录

要使用 SASEDOC LIBNAME 引擎，必须选择包含至少一个输出对象的文件夹。这是 SASEDOC 适用的唯一目录类型。这些输出对象必须位于第一级，以便简单列表即可捕获它们。SASEDOC 不会进入超过一级的目录。

使用 SASEDOC 引擎声明库名的语法如下：

```
LIBNAME library-name SASEDOC absolute-path-name(<options>);
```

### 程序 8.13：访问输出目录

```
libname univ SASEDOC '\mylib.firstdoc\Univariate#1\By Group1#1\Height#1';
```

LIBNAME 语句创建名为 univ 的库引用，指向路径名 '\mylib.firstdoc\Univariate#1\By Group1#1\Height#1'。此类长路径名通常直接从 LIST 语句输出中剪切并粘贴。下面的日志条目显示成功。

### 显示 8.1：库已分配

```
1412 libname univ SASEDOC '\mylib.firstdoc\Univariate#1\By Group1#1\Height#1';
NOTE: Libref UNIV was successfully assigned as follows:
Engine: SASEDOC
Physical Name: \Mylib.Firstdoc\Univariate#1\ByGroup#1\Height#1
```

库成功分配后，您可以像使用任何其他库一样，将其作为 SAS 过程或 DATA 步骤的输入。例如，DATASETS 过程会查看文档中的此目录并显示成员列表。在此情况下，成员是存储在那里的输出对象。UNIV 库可以像任何其他 SAS 库一样访问，尽管处于只读模式。

### 程序 8.14：查看 UNIV 库

```
proc datasets lib=univ;
quit;
```

### 输出 8.11：结果

## SAS 系统

### 目录

| 库引用 | UNIV |
| :--- | :--- |
| 引擎 | SASEDOC |
| 物理名称 | MyLib.FirstDoc.Univariate#1\ByGroup1#1\Height#1 |
| 创建时间 | 14APR12:17:47:01 |
| 最后修改时间 | 14APR12:17:47:01 |
| 标签 | Height |

| # | 名称 | 成员类型 | 大小 | 最后修改时间 | 标签 |
|---|---|---|---|---|---|
| 1 | BASICMEASURES | DATA | 526 | 14Apr12:17:47:00 | 位置和变异性的基本措施 |
| 2 | EXTREMEOBS | DATA | 412 | 14Apr12:17:47:01 | 极端观测值 |
| 3 | MOMENTS | DATA | 619 | 14Apr12:17:47:00 | 矩 |
| 4 | QUANTILES | DATA | 601 | 14Apr12:17:47:01 | 分位数 |
| 5 | TESTSFORLOCATION | DATA | 578 | 14Apr12:17:47:01 | 位置检验 |

如果未定义库引用 mylib，或出于其他原因（例如路径元素拼写错误或序列号不正确）导致路径无效，您将看到失败错误消息，指出 LIBNAME 语句中存在错误。错误消息不会告诉您哪里格式不正确。

### 程序 8.15：通过 SASEDOC LIBNAME 引擎访问 ODS 输出

```
title 'Using the SASEDOC Engine';
proc print data=univ.moments;
run;
ods html close;
```

例如，PRINT 过程会将文档对象视为数据集 univ.moments 来访问它。

PRINT 过程的输出显示在输出 8.12 中。

### 输出 8.12：数据集 UNIVMoments

| 观测值 | 标签1 | cValue1 | nValue1 | 标签2 | cValue2 | nValue2 |
|---|---|---|---|---|---|---|
| 1 | N | 9 | 9.000 | 权重总和 | 9 | 9.000 |
| 2 | 均值 | 60.5888889 | 60.589 | 观测值总和 | 545.3 | 545.300 |
| 3 | 标准差 | 5.01832752 | 5.018 | 方差 | 25.1836111 | 25.184 |
| 4 | 偏度 | -0.7238643 | -0.724 | 峰度 | -0.3464949 | -0.346 |
| 5 | 未校正 SS | 33240.59 | 33240.590 | 校正 SS | 201.46889 | 201.469 |
| 6 | 变异系数 | 8.28258714 | 8.283 | 均值标准误 | 1.67277584 | 1.673 |

与 OUTPUT 目标一样，LABEL1 或 nVALUE1 等变量的名称是基于 SAS 计划使用的输出模板命名的。这些名称不一定符合您命名和安排数据的偏好。请务必始终仔细检查通过 ODS 输出数据集或 SASEDOC 创建的变量名称。

SASEDOC 引擎的一个缺点是它可能缺少您需要的上下文。

## SASEDOC 引擎的应用

当您想要查看文档内容（特别是使用 DEVICE=JAVAIMG、JAVA、ACTXIMG 或 ACTIVEX 选项保存的图形）时，SASEDOC 效果很好。

首先，让我们看看程序 8.16 如何创建图形并将其保存在文档中。

### 程序 8.16：将图形对象保存并调用为表

```
footnote1 "data: sashelp.shoes";
title1 "Compare Sales By Region";
goptions device=actximg;
ods document name=oldgraphstest(write);

proc gchart data=sashelp.shoes;
   pie region / sumvar=sales;
   run;
   quit;
ods document close;
```

图形显示为输出 8.13（灰色阴影）。

### 输出 8.13：原始图形

![](img/5e72b5a251c4c39180ac865deb58499c_260_0.png)

要确定文档 work.oldgraphstest 中饼图位置的路径引用，需要显示文档的列表。假设已完成此操作，下一步是使用 SASEDOC 引擎创建库。路径名必须是绝对路径名，包括文档名一直到包含输出对象的路径。程序 8.17 创建库，并通过调用 DATASETS 过程验证该库是否包含数据集。

### 程序 8.17：将文档视为 SAS 库

```
libname oldgraph SASEDOC 'work.oldgraphstest\chart';
ods html file="program 8.17.html";
proc datasets lib=oldgraph;
quit;
ods html close;
```

输出 8.14 显示该库包含一个名为 gchart 的数据集。

### 输出 8.14：\WORK.OLDGRAPHTEST\GCHART 作为库

### 按区域比较销售额

| 目录 |
|---|
| 库引用 | OLDGRAPH |
| 引擎 | SASEDOC |
| 物理名称 | Work.Oldgraphstest\Gchart#1 |
| 创建时间 | 27APR12:12:26:15 |
| 最后修改时间 | 27APR12:12:26:15 |
| 标签 | Gchart 过程 |

| # | 名称 | 成员类型 | 大小 | 最后修改时间 | 标签 |
|---|---|---|---|---|---|
| 1 | GCHART | DATA | 950 | 27Apr12:12:26:15 | 区域的饼图 |

数据：SASHELP.SHOES

现在，您可以使用 OLDGRAPH.GCHART 数据集。请记住，它是只读的。程序 8.18 显示了如何将其重建为表。数据集中仅包含构建此图形所需的数据。

### 程序 8.18：以表格形式打印图表

```
ods html file="program8_18.html";
proc print data=oldgraph.gchart;
format _Freq_ 5.; /* these are double underscores */
var region sales _freq_ /style={font-size=5};
run;
ods html close;
```

### 输出 8.15：以表格形式返回的图形

### 按区域比较销售额

| 观测值 | 区域 | 销售额 | _FREQ_ |
|---|---|---|---|
| 1 | Africa | $2,342,588 | 56 |
| 2 | Asia | $460,231 | 14 |
| 3 | Canada | $4,255,712 | 37 |
| 4 | Central America/Caribbean | $3,657,753 | 32 |
| 5 | Eastern Europe | $2,394,940 | 31 |
| 6 | Middle East | $5,631,779 | 24 |
| 7 | Pacific | $2,296,794 | 45 |
| 8 | South America | $2,434,783 | 54 |
| 9 | United States | $5,503,986 | 40 |
| 10 | Western Europe | $4,873,000 | 62 |

数据：SASHELP.SHOES

将数据恢复为表格格式后，您可以使用不同的参数和选项重建此图形，而无需重新运行原始分析。

程序 8.19 将相同的数据呈现为垂直条形图。重点是，您现在可以继续尝试选项，直到输出完全符合您的要求，并且同样无需访问原始分析。





```
Program 8.19: Re-Rendering a Graph
ods html file="program_8.19.html";
proc gchart data=oldgraph.gchart;
var region / sumvar=sales;
run;
quit;
ods html close;
```

### 输出 8.16: 相同数据的不同表示

![](img/5e72b5a251c4c39180ac865deb58499c_262_0.png)

SASEDOC LIBNAME 引擎为您提供了与 ODS OUTPUT 语句相同的许多功能，可用于从文档中存储的输出创建数据集。唯一的缺点是，您需要为每个需要数据的输出目录设置一个单独的库。

```
Program 8.20: An Empty Library Because There Are No Output Objects
proc datasets lib=nothing;
quit;
```

### 输出 8.17: 空库警告

```
740  libname nothing sasdoc '\mylib\quickstart\univariate';
NOTE: Libref NOTHING was successfully assigned as follows:
      Engine:        SASEDOC
      Physical Name: \mylib\quickstart\univariate#1
741  proc datasets lib=nothing;
Directory
Libref          NOTHING
Engine          SASEDOC
Physical Name   \mylib\quickstart\univariate#1
Created         27APR12:10:15:40
Last Modified   27APR12:10:15:45
WARNING: No matching members in directory. The Univariate Procedure
742  quit;
```

所涉及的目录包含多个子文件夹，每个 BY 组输出对应一个。即使您深入到适当的层级会看到输出对象，当前层级也没有任何对象。因此，该库中没有数据集。

## SASEDOC 引擎和序列号

SASEDOC 引擎会创建文档路径中数据集的视图，但仅包含最新的序列号。如果您需要查看较早的序列号，请使用 DOC_SEQNO= 选项。DOC_SEQNO 的示例将在稍后介绍。

创建需要使用 DOC_SEQNO 的情况有点棘手。通常，如果您完全依赖由 SAS 过程创建的文件夹，则很少会遇到需要使用 DOC_SEQNO 的情况。

程序 8.7 展示了一个文件夹如何包含多个同名输出对象，从而需要多个序列号的示例。路径 new_exhibits\sgpanel 包含三个名为 sgpanel 的图表。DOC_SEQNO 选项对于查看所有图表是必需的。

### 输出 8.18: SASHELP.CARS 中的图表示例

列表: \\Mylib.Quickstart\\new_exhibits\\#1\\Sgpanel#1  
排序方式: 插入  
级别数: 1  

| Obs | 路径 | 类型 |
|---|---|---|
| 1 | SGPanel#1 | 图表 |
| 2 | SGPanel#2 | 图表 |
| 3 | SGPanel#3 | 图表 |

程序 8.21 创建与此目录对应的 SASEDOC 库。

### 程序 8.21: 查看仅具有一个 ODS 名称的目录

```
libname graphme sasdoc 'mylib.quickstart\\new_exhibits\\sgpanel';
proc datasets lib=graphme;
quit;
ods html close;
```

在输出 8.19 中，只有一个名为 SGPANEL 的数据集，尽管目录中有三个对象。数据集 SGPANEL 的标签显示，这是针对 VEHICLE_TYPE=WAGON 的图表。

### 输出 8.19: GRAPHME 库的 SASEDOC 视图

| 目录 |
|---|
| 库引用 | GRAPHME |
| 引擎 | SASEDOC |
| 物理名称 | \\Mylib.Quickstart\\new_exhibits#1\\Sgpanel#1 |
| 创建时间 | 27APR12:11:31:08 |
| 上次修改时间 | 27APR12:11:31:09 |
| 标签 | Sgpanel 过程 |

| # | 名称 | 成员类型 | 大小 | 上次修改时间 | 标签 |
|---|---|---|---|---|---|
| 1 | SGPANEL | DATA | 3100 | 27Apr12:11:31:08 | Wagons |

您可以在任何接受数据集选项的命令中使用 DOC_SEQNO 选项，以查看对应于其他版本的数据集。程序 8.22 展示了 PRINT 过程的示例。但是，在这种情况下，所有三个图表在内部实际上存储为同一个表。程序 8.22 访问输出对象 sgpanel 的 sgpanel#2 版本。

### 程序 8.22: 访问 SGPANEL 表的其他版本

```
ods html file="program8_22.html";
proc print data=graphme.sgpanel(doc_seqno=2);
run;
ods html close;
```

### 输出 8.20: 表格包含足够用于所有三个图表的数据

| Obs | 类型 | 传动系统 | 产地 | MPG_Highway |
|---|---|---|---|---|
| 17 | Sports | Highway | Europe | 26.0 |
| 18 | Sports | Highway | USA | 25.0 |
| 19 | Truck | City | Asia | 16.5 |
| 20 | Truck | City | USA | 15.5 |
| 21 | Truck | Highway | Asia | 19.5 |
| 22 | Truck | Highway | USA | 19.5 |
| 23 | Wagon | City | Asia | 21.0 |
| 24 | Wagon | City | Europe | 19.0 |
| 25 | Wagon | City | USA | 22.0 |
| 26 | Wagon | Highway | Asia | 28.0 |
| 27 | Wagon | Highway | Europe | 26.5 |
| 28 | Wagon | Highway | USA | 30.0 |

SQL 过程提供了一个常见情况，此时需要 DOC_SEQNO 才能查看目录中的所有项目。程序 8.23 显示，当单个 SQL 过程调用中有多个查询时，可能会出现多个序列号。

### 程序 8.23: 需要 DOC_SEQNO 的文档

```
ods document name=mylib.queries(write);
proc sql;
title Result 1: 'USA';
select *
from sashelp.cars
where origin='USA';
title 'Result 2: MPG by Origin';
select origin,mean(mpg_highway)
from sashelp.cars
group by origin;
title Result 3: 'High Mileage Cars';
select *
from sashelp.cars
where mpg_highway > 25;
quit;
ods document close;
proc document name=mylib.queries;
list sql;
run;
quit;
```

### 输出 8.21: 需要 DOC_SEQNO 的文档

![](img/5e72b5a251c4c39180ac865deb58499c_267_0.png)

程序 8.24 设置 SASEDOC 引擎并打印第二个查询。

### 程序 8.24: 使用 DOC_SEQNO 选项打印的三个表

```
libname s sasdoc 'mylib.queries\sql';
title 'Second Table';
proc print data=s.sql_results(doc_seqno=2);
run;
```

输出如下。

### 输出 8.22: 使用 DOC_SEQNO 选项打印第二个查询

| Obs | 产地 | mean_mpg |
|---|---|---|
| 1 | Asia | 28.266 |
| 2 | Europe | 26.008 |
| 3 | USA | 26.014 |

当您使用 OUTPUT 目标时，通常更容易收集输出，同时仍保留有关输出来源的信息。例如，您已经看到，如果使用 BY 组，则发送到 OUTPUT 目标的生成表将包括 BY 组变量。这使得进行进一步分析更加容易，因为 BY 组让您对所报告的每个统计量的来源和含义有所了解。程序 8.25 展示了此有用功能的另一个示例。

OUTPUT 目标能够使用较少代码创建单个表，并且管理一个表比管理许多小表更容易。作者推荐使用 OUTPUT 目标而非 SASEDOC LIBNAME 引擎，但出于完整性考虑，仍介绍了有关 SASEDOC 的信息。

### 程序 8.25: 返回 OUTPUT 目标

```
ods output parameterestimates=pe;
proc document name=mylib.firstdoc;
replay / dest=output;
run;
quit;
proc print data=pc;
run;
ods output close;
```

如果您偏好多个表，始终可以使用 DATA 步骤代码来拆分表。有关如何重新配置 OUTPUT 目标以生成多个数据集而不是单个大数据集的信息，请参阅 SAS ODS 用户指南（特别是“ODS OUTPUT 语句”和“语言语句字典”）。在输出 8.23 中，Sex 的缺失值对应于没有 BY 组的分析，该分析存储在绝对路径名 mylib.firstdoc.REG#2 中。

### 输出 8.23: 通过 OUTPUT 目标合并 REG 表

| Obs | 性别 | 模型 | 因变量 | 变量 | DF | 估计值 | 标准误 |
|---|---|---|---|---|---|---|---|
| 1 | F | MODEL1 | Weight | Intercept | 1 | -117.36980 | 41.04734 |
| 2 | F | MODEL1 | Weight | Height | 1 | 3.42441 | 0.67542 |
| 3 | F | MODEL1 | Weight | Intercept | 1 | -141.10102 | 54.91776 |
| 4 | M | MODEL1 | Weight | Height | 1 | 3.91255 | 0.85700 |
| 5 | M | MODEL1 | Weight | Intercept | 1 | -143.02692 | 32.27459 |
| 6 | M | MODEL1 | Weight | Height | 1 | 3.89903 | 0.51609 |

## 摘要

ODS OUTPUT 语句和 SASEDOC 引擎都提供了将项目存储中的数据作为常规数据集访问的方法。

ODS OUTPUT 语句将数据直接导出到新数据集中，然后可以像任何其他数据集一样使用它。ODS OUTPUT 语句能够将给定类型的所有输出汇总到同一数据集中。此功能通过使存储在项目存储不同位置的结果之间的比较更加容易，从而带来新的洞察。

SASEDOC 引擎提供了一种从项目存储中的输出对象创建数据集的替代方法。SASEDOC 引擎对于重建图表特别有用，但仅当这些图表使用特定图形设备保存时才适用。





# 第 9 章：将数据导入文档

- 概述
- 文档并非 SAS 库
- IMPORT 语句
- 示例数据
- 导入数据集
- 导入文本文件
- 将数据及其模板导入文档
- 摘要

## 概述

在上一章中，您了解了如何将存储在文档中的 SAS 过程输出导出到 SAS 数据集。在本章中，您将学习如何将 SAS 数据集作为输出对象导入文档。您还将学习如何导入图形段目录 (GRSEG)。最后，您将学习如何将文本文件直接导入文档。此功能是 SAS 9.3 中的新功能。这使得将每个程序日志及其输出一起存储变得方便。当您将日志与输出一起存储时，您就使其他人更容易审查和理解您的工作。

在其他情况下，导入可能很有用：在撰写报告的过程中，您可能需要引用数据的来源。在报告开头打印一个小型摘要表作为报告介绍的一部分可能很有用。通过将数据集导入存储相关展品的目录中，您可以轻松地重播该表，以及同一文件夹中的其他支持展品。

有关导入 GRSEG 条目的信息，请参见本书的附录。

## 文档并非 SAS 库

在考虑是否将数据集导入文档时，请牢记 ODS 文档的目的：一起重播相关的插图，以便有效地表达观点（当然，不重新运行原始分析）。因此，即使不考虑性能问题，将大型表格存储在文档中也是不明智的，因为重播输出时可能会生成庞大的文件。请记住：文档并非旨在替代 SAS 库。此外，文档不会在文档中存储原始数据集名称，尽管您可以始终使用 SETLABEL 命令手动为导入的数据集添加标签。

## IMPORT 语句

以下是 IMPORT 语句的语法：

```
IMPORT DATA=data-set-name | GRSEG = Graphics segment entry | TEXTFILE= TO path/
positioning argument;
```

必须使用 DATA=、GRSEG= 或 TEXTFILE= 来导入相应的对象。导入 GRSEG 条目将在附录中介绍。

## 示例数据

作为将数据集导入文档的第一个示例，请考虑需要包含在报告中的小型参考表的情况。程序 9.1 展示了如何通过存储项目中使用的数据集名称来使项目文档更加轻松。当人们重播文档时，他们可以看到此表以及您重播的其他输出。这样的表有助于让其他人了解用于创建分析的关键数据集。存储在文档中的其他有用示例可能是一个解释您使用的代码含义的表。

```
Program 9.1: A Reference Table for Importing into a Document
data setsused;
   label dsname = 'Data Set Name' comment = 'Description';
   length dsname $31 comment $60;
   infile datalines truncover;
   input dsname &$30. comment &$60.;
   datalines;
sashelp.fitness   Fitness Data
sashelp.snacks   Promotion Effectiveness Data for Snacks
sashelp.classfit   Fitness Data for the SASHELP.CLASS folks!
   ;
   run;

ods html style=htmlblue;
title 'Data Sets Used for This Project';
proc print data=sasused noobs;
run;
```

输出 9.1：小型参考表

| 数据集 | 注释 |
|---|---|
| sashelp.fitness | 健身数据 |
| sashelp.snacks | 零食促销效果数据 |
| sashelp.classfit | SASHELP.CLASS 人群的健身数据 |
| sashelp.cars | 汽车里程数据 |

## 导入数据集

程序 9.2 将数据集导入文档 MYLIB.CARS，如第 1 章“介绍和快速入门指南”中所示，将数据集插入到文档末尾的默认位置。

```
Program 9.2: Importing a Data Set into MYLIB.CARS
ods html file="program_9_2.html";
proc document name=mylib.quickstart;
   make reference_tables;
   setlabel reference_tables "Useful lookup table";
   import DATA=sasuser.tblused;
   run;
setlabel reference "Exhibit 1: Tables used in Analysis";
title;
list / details;
run;
quit;
ods html close;
```

每个 DOCUMENT 语句都必须包含一个路径参数，在本例中为 \tblused1。必须强调的是，提供路径没有默认值，并且它与导入的文件名或 SAS 文件句柄不同。由于未给出定位参数，数据集将插入到当前文件夹的最后一个位置。因为重播文档时顺序很重要，您必须指定一个位置参数（或接受默认值，即将其放在文件夹末尾）。

为路径选择一个易于记忆和易于输入的名称很有帮助，但它不必与数据集名称相同。请记住，您可以使用 SETLABEL 语句为所导入表格的性质提供额外文档。

程序 9.2 的输出显示了带有已导入表集的文档列表。一旦数据被导入，文档就会将其视为任何其他类型为表的输出对象。就实际目的而言，文档不在乎这个表曾经是一个 SAS 数据集。您现在可以对导入的表执行任何可以对任何其他输出对象执行的操作。

### 输出 9.2：带有已导入表集的文档

| 列出: \Mylib.Quickstart\ |
|---|
| 排序方式: 插入 |
| 层级数: 1 |

| Obs | 路径 | 类型 | 字节大小 | 标签 |
|---|---|---|---|---|
| 1 | \Contents#1 | 目录 | | 内容过程 |
| 2 | \Univariate#1 | 目录 | | 单变量过程 |
| 3 | \Means#1 | 目录 | | 均值过程 |
| 4 | \reference#1 | 表 | 344 | 分析中使用的表格展品 1 |

```
Program 9.3: Viewing the Table
ods html file='program_9.3.html';
proc document name=mylib.quickstart;
replay reference_tables.obsissued:
run;
quit;
ods html close;
```

如输出 9.3 所示，结果与原始表几乎相同，但有一个区别。尽管使用 NOOBS 选项打印了数据集以抑制观察编号，但它们仍然存在。这不是一个错误。为什么 OBS 列会出现在这里？数据集使用模板 BASE.DOCUMENT.TABLE 在文档中维护，该模板包含观察编号 (obs) 列。要删除这些观察编号，需要知道如何修改模板，这在第 11 章“使用模板”中介绍。

## 导入文本文件

从 SAS 9.3 开始，您可以将文本文件直接导入文档。此外，您可以打印带有其他上下文（例如标题）的文本文件。它们使用一种特殊模式打印，该模式看起来有点像 SAS LISTING 输出，使用等宽字体。

例如，程序 9.4 展示了如何通过 PRINTTO 过程将 SAS 日志文件保存到外部文件，然后将其导入文档。后续示例中概述的一个可能应用展示了如何将生成某些输出的日志存储在文档中靠近该输出的位置。此程序假设 SAT 分数数据集已读入 WORK 库。完成此操作的 DATA 步骤代码位于本书的作者页面上，也可在《使用 Base SAS 软件的逐步编程》中找到。

由于此演示导入 SAS 日志，程序 9.4 运行一些示例分析以创建日志和文档。PRINTTO 过程将日志文件重定向到外部文件。

```
Program 9.4: Creating a Log and a Document
filename mylog 'program9_4.log'; * point to log file */
proc printto log=mylog new; * route log to file */
run;
ods document name=mylib.write(dir=(path=summaries label='Routine Summaries'));
/* some summary data-checking code */
proc means data=sat_scores mean nmiss max min;
class gender year test;
var satScore;
run;
proc freq data=sat_scores;
tables gender year test;
run;
ods document close;
proc printto;
run;
filename mylog clear; * deassign file to make sure its unlocked */
```

显示 9.1 是一个日志，显示程序 9.4 中的 PRINTTO 语句已完成，因此日志已存储在文档中。

### 显示 9.1：将日志导出到文件

```
388 filename mylog 'program9_5.log'; /* point to log file */
389 proc printto log=mylog; * route log to file */
390 run;
NOTE: PROCEDURE PRINTTO used (Total process time):
real time 0.00 seconds
cpu time 0.00 seconds
404 filename mylog clear;
NOTE: Fileref MYLOG has been deassigned.
```

现在日志已作为文件可用，您可以将其导入文档。程序 9.5 捕获日志。ODS HTML 语句中的 NEWFILE=NONE 行使所有输出保留在同一页面上。

```
Program 9.5: Capturing the Log
ods html file='program9_5.html' newfile=none;
proc print name=mylib.sat;
make logs;
```


```
import textfile=\mylog to log\example;
run;
list /levels=all;
list;
replay logs;
run;
quit;
ods html close;
```

### 输出 9.3：文档列表和打印输出中的文本文件

| 列出的内容：\Mylib.Sat\ |
|---|
| 排序方式：插入 |
| 级别数量：全部 |

| 序号 | 路径 | 类型 |
|---|---|---|
| 1 | \summaries#1 | 目录 |
| 2 | \logs#1 | 目录 |
| 3 | \logs#1example#1 | 批次 |

```
NOTE: PROCEDURE PRINTTO used (Total process time):
      real time           0.00 seconds
      cpu time            0.01 seconds

462  ods document name=mylib.sat(write) dir=(path=\summaries label='Routine Summaries');
463  /* some summary data/checking code */
464  proc means data=sat_scores mean nmiss max min;
465    class gender year test;
466    var satScore;
467  run;
468

NOTE: There were 108 observations read from the data set WORK.SAT_SCORES.
NOTE: PROCEDURE MEANS used (Total process time):
      real time           0.03 seconds
      cpu time            0.03 seconds

469  proc freq data=sat_scores;
470    table gender year test;
471  run;

NOTE: There were 108 observations read from the data set WORK.SAT_SCORES.
NOTE: PROCEDURE FREQ used (Total process time):
      real time           0.05 seconds
      cpu time            0.01 seconds

472  ods document close;
473  proc printto;
```

请注意，导入的日志是一种我们之前未遇到过的对象类型，即批次对象。批次类型只是另一种输出对象类型。事实上，您可以在重新打印之前为其添加标题、脚注以及对象注释，如程序 9.6 所示。

能够将日志与代码一起存储，可增强您记录工作的能力。即使分析数据集不再可用，您保存到文档中的日志越多，就越容易记住代码运行时的确切条件。

### 程序 9.6：为日志添加一些文档

```
ods html file="program9.6.html";
proc document name=mylib.sat;
dir logs;
odtitle example "This is the log for the SAT Scores analysis, run on
April 30, 2012";
replay;
run;
quit;
ods html close;
```

### 输出 9.4：带有标题的日志

```
**This is the log for the SAT Scores analysis, run on April 30, 2012**

NOTE: PROCEDURE PRINTTO used (Total process time):
      real time           0.00 seconds
      cpu time            0.01 seconds

462   ods document name=mylib.sat(write) dir=(path=\summaries label='Routine Summaries');
463   /* some summary data/checking code */
464   proc means data=sat_scores mean nmiss max min;
465

466   class gender year test;
```

## 将数据及其模板导入文档

您可能希望导入一个表格，并指示系统在重放时使用特定模板。在 SAS 9.3 中，IMPORT 语句不提供导入带有特定模板的表格的选项。关于如何执行此操作的讨论包含在第 11 章“使用模板”中。

## 摘要

SAS 9.3 的一项新功能是能够直接将文本文件导入文档。这一功能的一个有用应用是能够将日志文件存储在文档中。尽管示例使用了日志文件（日志文件是项目文档过程的重要组成部分），但您可以导入任何文本文件。导入的表格被视为输出对象（类型为 TABLE）。您可以为导入的表格提供一些上下文，例如标题和脚注、副标题、前后注释。这样可以轻松地将表格与一些文本一起重放。

您使用 IMPORT 语句导入小型数据集，这些数据集可以直接重放。尽管没有正式限制，但设计理念是允许重放说明性表格，而不是替代 SAS 库。

# 第 10 章：使用链接

- 简介
- 创建链接
- 源和目标
- 重放链接
- LIST 语句的 FOLLOW 选项
- 孤立链接
- 使用链接进行文档管理
- 使用链接修改 PDF 书签
- 硬链接
- 摘要

## 简介

在第 6 章“管理文件夹”中，您了解了如何通过将报告所需的相关输出对象、注释和子文件夹集合复制到各自的文件夹中，从 SAS 过程输出创建自定义报告。

尽管复制是一种不错的方法，但有时您不希望仅为了以不同顺序存储输出而创建对象的第二个副本。链接结合了复制的许多优点，但无需您管理同一输出的多个版本。

在定义链接概念后，本章从 LINK TO 语句的使用入手，并包含多个示例，演示创建完全由链接组成的文件夹或文档的实用性。

本章最后讨论了硬链接，硬链接结合了创建快捷方式的能力和通过快捷方式实际修改链接对象的能力。

## 创建链接

让我们直接开始创建链接。第一种链接类型，也是您可能最常使用的一种，是符号链接，或称为 *软链接*。这两个同义词用于定义对对象的间接引用。间接引用是指用对象的位置来替代对象本身。该对象可以位于与链接相同的文档中的其他位置，也可以位于另一个文档中。您可能已经有一些使用链接的经验；Windows 和 Macintosh 操作系统上的应用程序快捷方式的工作方式与链接类似。文档中的链接是存储在其他位置的内容的别名。

始终一致地使用链接术语非常重要：当您链接到另一个对象时，被链接的数据称为 *源*。链接本身称为 *目标*。

不出所料，您使用 LINK TO 语句创建链接。

LINK TO 语句的语法

```
LINK <source-object> TO pathname /<HARD> <LABEL> <positioning-argument>
```

请注意其与 COPY TO 语句的相似之处。除了稍后讨论的 HARD 选项外，两者的外观和工作方式相似。程序 10.1 在 MYLIB.FIRSTDOC 中创建指向文件夹的链接。在此示例中，链接本身存储在 MYLIB.FIRSTDOC 中，尽管没有要求源数据必须与链接位于同一文档中。

### 程序 10.1：创建符号链接

```
ods html file=program10_1.html style=defaultbigger;
proc document name=mylib.firstdoc;
make link_folder;
dir link_folder;
run;
run reg/bygroup \1model1\fit1 obsstats\weight to firstlink;
list /reg details;
run;
quit;
ods html close;
```

如输出 10.1 所示的列表显示，路径 `link_folder\firstlink` 现在是 `reg#1\bygroup\1model1\fit1 obsstats\weight` 的快捷方式。

### 输出 10.1：显示链接的列表

| 列出的内容：Mylib.Firstdoc\link_folder#1 |
|---|
| 排序方式：插入 |
| 级别数量：1 |

| 序号 | 路径 | 类型 | 字节大小 | 符号链接 | 模板 | 标签 | 分页符 |
|---|---|---|---|---|---|---|---|
| 1 | \link_folder#1\firstlink#1 | 链接 | 55 | \Reg#1\Bygroup\1Model1\Fit1 \Obsstats\Weight | | | |

## 源和目标

程序 10.1 的结果可用于说明重要术语。链接在 *源* 数据集和 *目标链接* 之间建立对应关系。在此示例中，Firstlink#1 是目标，文件夹 `reg#1/bygroup/model1/fit1/obsstats/weight` 是 *源数据*。

为了帮助您记住哪个是哪个，请记住 LINK TO 语句的结构与 COPY TO 语句相同。回顾第 6 章“管理文件夹”中 COPY TO 语句的基本语法。

```
COPY source-data TO target-path;
```

使用 LINK TO 语句时，源的作用与其在 COPY 语句中的作用相同。*目标链接* 仍然在 COPY TO 语句中发挥类似的作用。但是，它不保存源的副本，而仅保存其路径的记录。您将在以下程序中看到 *源* 和 *目标* 术语的更具体用法示例。




## 重播链接

一旦创建链接，您就可以像重播任何其他对象一样重播它，如程序 10.2 所示。

```
Program 10.2: Replaying Links
ods html file="program10_2.html" style=default;
proc document name=mylib.firstdoc;
title "Replaying the Link";
dir link_folder;
replay firstlink1 / levels=all activetitle;
run;
quit;
ods html close;
```

输出 10.2 显示了重播的文件夹。您可以使用软链接为其他用户提供输出的只读视图。软链接中的源数据无法通过链接进行修改。

## 输出 10.2：重播链接

![](img/5e72b5a251c4c39180ac865deb58499c_286_0.png)

## LIST 语句的 FOLLOW 选项

输出 10.1 展示了链接通常在列表中的显示方式。不过，您也可以选择查看链接所指向的实际源文档。第 4 章“使用 DOCUMENT 过程列出文档”中介绍的 LIST 语句，包含一个在该章中未讨论的选项。在 LIST 语句中，FOLLOW 选项通过跟随所有链接来创建列表，打印源的文件夹结构，仿佛它是当前文档的一部分。这有助于理解重播链接时将重播什么内容。程序 10.3 展示了 FOLLOW 选项。

```
Program 10.3: Following a Link
ods html file="program10_3.html";
proc document name=mylib.softly;
list /levels=all follow;
run;
quit;
ods document close;
```

输出 10.3 显示，文件夹 \univariate#1\bygroup4#1 的内容显示得仿佛它们存储在目录 linkdir#1 中。

## 输出 10.3：带有 FOLLOW 选项的 LIST 语句

| 列出的内容：\Mylib.Softly\ | |
| 排序方式：Insertion | |
| 层级数：All | |
| 序号 | 路径 | 类型 |
|---|---|---|
| 1 | \linkdir#1 | 目录 |
| 2 | \Univariate#1\ByGroup4#1 | 目录 |
| 3 | \Univariate#1\ByGroup4#1\MSRP#1 | 目录 |
| 4 | \Univariate#1\ByGroup4#1\MSRP#1\Moments#1 | 表格 |
| 5 | \Univariate#1\ByGroup4#1\MSRP#1\BasicMeasures#1 | 表格 |
| 6 | \Univariate#1\ByGroup4#1\MSRP#1\TestsForLocation#1 | 表格 |
| 7 | \Univariate#1\ByGroup4#1\MSRP#1\Quantiles#1 | 表格 |
| 8 | \Univariate#1\ByGroup4#1\MSRP#1\ExtremeObs#1 | 表格 |

## 孤立链接

FOLLOW 选项提醒您，必须有一个有效的源可供跟随。如果您创建了一个错误的链接，ODS 不会报错。出于设计考虑，ODS 在创建软链接时不会尝试对其进行验证。

程序 10.4 和显示 10.1 展示了一个已创建的错误链接。LIST 语句本身运行无误。当您重播错误链接时，会标记警告。

```
Program 10.4: It Is Possible to Create a Soft Link to Nowhere
ods listing;
proc document name=badlink;
   make linkdir; /* not necessary but helpful. If problems exist, they are isolated to one folder */
   dir linkdir;
   link \mylib.firstdoc\univariate#1 to badlink;
   list / details;
   run;
   quit;
```

### 显示 10.1：错误链接和警告消息

```
1193  ods listing;
1194  proc document name=badlink;
1195  *make \linkdir; /* not necessary but helpful. If problems exist, they are isolated to one
1196  ! folder */
1197  dir linkdir;
1198  link \mylib.firstdoc\univariate#1 to badlink;
1199  list / details;
1200  replay;
1201  run;

WARNING: Invalid document path: \Work.BadLink\Linkdir#3\BadLink#1.
1201  quit;
```

| 列出的内容：\Work.BadLink\Linkdir#4 |
| 排序方式：Insertion |
| 层级数：1 |
| 序号 | 路径 | 类型 | 字节大小 | 符号链接 |
|---|---|---|---|---|
| 1 | \Linkdir#4\badlink#1 | 链接 | 21 | \mylib.firstdoc\univariate#1 |

检查链接的完整性是您的责任。如果您创建了一个文档，其中 \mylib.firstdoc\univariate#1 是有效路径，则该程序随后将无错误地重播。

## 使用链接进行文档管理

在第 6 章“管理文件夹”中，您了解到将输出对象重新组织为更扁平的文件夹结构会更改随 PDF 和 HTML 输出一起提供的书签框架的外观。在本书中，介绍了 PDF 书签，但阐述同样适用于 HTML 文件。有关 HTML 书签文件的更多信息，请参阅《输出传递系统：基础与进阶》第 3 章“HTML 输出”中名为“生成目录”的部分。

第 6 章中的示例使用了 COPY TO 语句，使用 LINK TO 语句同样可以很好地完成。而且与复制您想要打印的每个输出对象相比，使用 LINK TO 语句不会使文档大小显著增加。

在不打扰原始文档的情况下安排输出的一种方法是创建一个完全由指向第一个文档的链接组成的第二个文档。程序 10.5 通过在 mylib.quickstart 文档中创建指向四个输出对象的链接来说明此过程。当然，您可以创建指向文件夹以及输出对象的链接。

```
Program 10.5: Document of Links
ods html file="program10_5.html";
title "A Directory of Links as a Starting Point for a Report on Trucks";
proc document name=softly(write);
list mylib.quickstart.univariate#1 / levels=1 details;
/* to get a list of what the BY-groups mean */
make linkdir;
setlabel linkdir "Truck Comparison";
dir linkdir;
link 'mylib.quickstart\Univariate#1\By Group#4#1' to asia_truck/ first label;
link 'mylib.quickstart\Univariate#1\By Group#3#1' to usa_truck;
run;
dir ^^;
run;
list / details levels=2;
run;
quit;
```

为了帮助识别哪个 BY 组文件夹存储哪个 BY 组输出，程序的第 1 行会生成文档列表以供参考。接下来，2 程序创建一个文件夹来保存链接，并使用读者友好的标签对其进行标记。给您创建的任何文件夹添加标签通常是良好的做法。这使您的文档成为输出的可读日志。

文件夹 linkdir#1 将保存指向两组 SAS 过程输出的快捷方式：第一组用于 ORIGIN=ASIA，第二组用于 ORIGIN=USA。两者均适用于车辆类型 =TRUCK。每次重播此内容时，您都将看到这两项分析。此程序的亮点是两个 LINK TO 语句，3 和 4。第一个语句指定在文件夹 linkdir#1 中创建链接。该链接将包含对象 mylib.quickstart\Univariate#1\By Group#4#1 的路径。FIRST 选项指定新链接将放置在文件夹的顶部位置。LABEL 选项指示系统将源对象的标签传递过来，并将其用作链接的标签。

第二个 LINK TO 语句 4 省略了 LABEL 选项，仅为了演示。如果未给出定位参数，默认位置为 LAST，因此指向 USA Truck 输出的链接将出现在 ASIA 链接之后。

最后一部分显示目录的外观。DIR ^^ 语句 5 将当前目录设置回 LINKDIR#1 文件夹的父目录，即根级别。输出显示每个创建的链接的源和目标。

第一个链接 3 具有源对象的标签，第二个标签为空。为了巩固源和目标的概念，在此示例中，路径 \linkdir#1\asia_truck#1 是目标，\mylib.quickstart\Univariate#1\ByGroup#4#1 是源。第二个链接 4 也是如此。

即使您使用 LABEL 选项创建链接，也可以随时使用 SETLABEL 语句更改它。这样做不会影响链接的源数据或其标签。

### 输出 10.4：由指向另一文档的链接组成的文档

列出的内容：'Work.Softly\
排序方式：Insertion
层级数：2

| 路径 | 类型 | 字节大小 | 模板 | 标签 |
|---|---|---|---|---|
| \linkdir#1 | 目录 | | | 卡车比较 |
| \linkdir#1\asia_truck#1 | 链接 | 32 | | Origin=Asia Type=Truck |
| \linkdir#1\usa_truck#1 | 链接 | 33 | | |

程序 10.6 显示 REPLAY 语句适用于链接并重现源文档的输出。

### 程序 10.6：重现源文档的输出

```
ods html file="program10_6.html" style=defaultbigger;
proc document name=softly;
replay linkdir; /* or just replay if there is only this one folder */
run;
quit;
```

输出量很大，且与第 1 章“介绍和快速入门指南”中的内容相似，因此省略。不过，它确实说明了一种简短便捷的方法来重播您感兴趣的特定输出集。在此示例中，该输出是 USA 和 Asia 之间卡车数据的比较。虽然可以使用 WHERE= 选项实现类似结果，但使用链接更紧凑，因此更容易指定一组相关输出。当不熟悉您的项目的人需要审查输出时，他们可以快速关注相关输出，因为所有输出都存储在一个方便标记的文件夹中。由于它们是链接，您可以创建输出组，而无需为想要的每个输出制作副本。





## 使用链接修改 PDF 书签

回顾第 6 章，有些目标会创建书签文件。在 DOCUMENT 的上下文中，当你重播一个对象时，ODS 会根据每个输出对象的标签路径为该对象创建关联的书签。书签是层级组织的，书签文件也是如此。为了在不产生过度嵌套（这可能使书签更难阅读）的情况下显示书签。第 6 章的示例向你展示了，创建更扁平的文件结构会产生更易读的书签。那些示例使用 COPY TO 语句来实现这一点。查看输出 6.22 以了解这些结果。

使用 COPY TO 语句引发一个问题：为什么要创建副本只是为了打印东西？此外，每当有多个某物时，你就有输出版本控制问题的风险。

在本节中，你将使用类似于第 6 章中的技术来创建链接文档，而不是副本。特别是，你将使用 mylib.firstdoc 中的图表来创建带有书签的图表 PDF。此示例演示了如何使用链接，你可以按任何所需顺序查看重播的输出，而无需修改源数据，并且只需很少的额外存储空间。

程序 10.7 创建链接文档，并将简化的标签打印到 PDF 书签文件

```
Program 10.7: Modifying Bookmarks of PDF Files Using Links
proc document name=mylib.links(write);
make linksdir=links;
****************************;
link "mylib.firstdoc.Reg#1\By Group #1\MODEL #1\ObswiseStats #1\Weight #1\";
DiagnosticsPlots\DiagnosticsPanel#1\to graph=Fit_F;
setlabel graph_Fit_F "Fit Diagnostics for Sex= F";
****************************;
link "mylib.firstdoc.Reg#1\By Group #1\MODEL #1\ObswiseStats #1\Weight #1\";
FitPlots #1\to graph=Fit_F;
setlabel graph_Fit_F "Fit Plot for Sex= F";
****************************;
link "mylib.firstdoc.Reg#1\By Group #2\MODEL #1\ObswiseStats #1\Weight #1\";
DiagnosticsPlots\DiagnosticsPanel#1\to graph=Fit_M;
setlabel graph_Fit_M "Fit Diagnostics for Sex= M";
****************************;
link "mylib.firstdoc.Reg#1\By Group #2\MODEL #1\ObswiseStats #1\Weight #1\";
FitPlots #1\to graph=Fit_M;
setlabel graph_Fit_M "Fit Plot for Sex= M";
****************************;
replay; run;
quit;
```

尽管此程序中的链接很长，但只有四个。如果你有更多路径要链接，你可以使用 CALL EXECUTE 技术，例如在第 6 章“管理文件夹”和第 8 章“导出到数据集”中讨论过的技术，从路径文件创建数据驱动的 SAS 代码。另一种方法是使用 LIST 语句，并将所需路径复制粘贴到你的程序中。

输出 10.5 显示 PDF 文件的摘录。在摘录中，请注意更扁平、更易读的书签。书签易读是因为标签路径相对于当前目录只有一个级别。

因此，链接允许你尝试输出的不同排列，直到找到最有效的排列，而无需修改源数据。

## 输出 10.5：使用链接而不是副本制作的缩短书签

![](img/5e72b5a251c4c39180ac865deb58499c_292_0.png)

## 硬链接

到目前为止，你一直在使用软链接或符号链接。回顾一下，*软链接*是对象的地址。相比之下，*硬链接*是指向同一文档中输出对象的直接指针。它与底层对象无法区分。本质上，硬链接只是文件系统中对象的附加名称。（存储 ODS 对象的项存储是一个自包含的文件系统）。硬链接的关键属性使其有用，即能够使用更方便的路径名来更改输出对象。为什么这有用？回顾一下，输出对象通常位于目录树的最底层，输出对象的路径名可能非常长。你可以使用硬链接，通过在更方便的位置创建硬链接，来更轻松地对经常使用的输出进行代码更改。

程序 10.8 演示了这一点。请注意，通过顶层的快捷方式 minirt#1 来管理对象比在目录中导航要容易得多。

```
Program 10.8: Using a Hard Link to Change an Object's Context
ods html file="Program10_8.html";
options nobyline;
proc document name=my_lib.quickstart;
link "/report/by group/#1#1/wheelbase/#1#basicmeasures/#1"
to mylib.hard;
setlabel minirt "usa trucks";
oblabel minirt#1 "Table 1";
obtitle minirt#1;
obannotate minirt#1 "This is the Univariate Output for #byval1 #byval2";
replay minirt#1;
run;
quit;
ods html close;
```

## 输出 10.6：程序 10.8 的结果

| Table 1 | | | |
|---|---|---|---|
| **基本统计量** | | | |
| 位置 | 变异性 | | |
| 均值 | 108.2857 | 标准差 | 4.88925 |
| 中位数 | 109.0000 | 方差 | 23.90476 |
| 众数 | 109.0000 | 范围 | 14.00000 |
| 四分位距 | 9.00000 | | |
| *这是美国旅行车的单变量输出* | | | |

硬链接的定义指出，硬链接是对象的附加名称。从具体意义上讲，这意味着使用硬链接时，如果你更改目标，你会更改作为链接源的输出对象，反之亦然。硬链接会对文件系统的结构进行永久性内部更改。为了防止损坏项存储的文件系统，文档设施仅允许对输出对象以及使用 NOTE 语句创建的文档注释创建硬链接，不允许对文件夹创建硬链接。

程序 10.9 显示了硬链接在被修改时的行为的另一个示例。

### 程序 10.9：硬链接就是底层对象

```
ods html file="Program10_9.html" style=defaultbigger;
proc document name=mylib.quickstart;
list; /* default is levels=1 */
run;
quit;
ods html close;
```

输出 10.7 显示，尽管使用了 LINK TO 语句，列表中没有显示类型为 'Link' 的对象，就像默认软链接的情况那样。

## 输出 10.7：程序 10.9 的结果

### 硬链接与输出对象完全相同

列表：\Mylib.Quickstart\
排序方式：插入
级别数：1

| 路径 | 类型 |
|---|---|
| Contents#1 | Dir |
| Univariate#1 | Dir |
| Means#1 | Dir |
| Freq#1 | Dir |
| minirt#1 | Table |

你已经看到了硬链接和软链接的一些具体示例，因此此时详细讨论硬链接和软链接之间的区别是有帮助的。一个可能有助于理解区别的比喻是：与家人一起旅行时，在机场看好你的包。有关详细信息，请参见图 10.1。任何旅行者都知道，许多包看起来都一样，有人可能会拿走你的包。因此，你的三个孩子（作为硬链接的类比）同意把手放在你的行李箱上。只要存在至少一个硬链接，就总有一只手放在包上，没有人会拿走它。

## 图 10.1：硬链接和软链接说明

每个“硬链接”就像你的一位家人触摸包一样。只要有一只手触摸包，它就被认领，没有人会错误地拿走它。

![](img/5e72b5a251c4c39180ac865deb58499c_295_0.png)

软链接只是一个“会留意包”的承诺。

你的旅行伙伴，扮演软链接的角色，同意留意包，但仅此而已。旅行伙伴可能会离包走得更远（从而链接到更远的对象，甚至对象集合）。但这种自由是有代价的——即如果没有硬链接，即使伙伴仔细看着，也有人可能会拿走包的风险更大。总之，你可以将硬链接视为直接的物理连接，将软链接视为从其他地方检索某物的承诺。

通过类比推理，硬链接有两个重要限制：

- 硬链接只能创建到输出对象，不能创建到文件夹。
- 硬链接只能创建到同一文档中的对象。

下表总结了硬链接和软链接的功能：

## 表 10.1：硬链接与软链接对比

| 功能 | 硬链接 | 软链接 |
|---|---|---|
| 使用适当语句在链接中更改标题、副标题、对象注释和脚注 | 是 | 否 |
| 链接到另一文档中的路径 | 否 | 是 |
| 链接到同一目录中由 NOTE 语句创建的输出对象或文档注释 | 是 | 是 |
| 链接到目录 | 否 | 是 |


| 接受 WHERE 子句以打印部分输出 | 仅适用于对输出对象有效的变量。一般情况下不成立。 | 否 |
| :--- | :--- | :--- |
| 可能存在孤立链接吗？ | 否（删除一个硬链接会使其他链接保持完好） | 链接可能会孤立。 |

最后一行值得评论。问题的关键在于 *delete* 一词。删除对象的精确含义是删除指向它的 *所有* 硬链接。因此，如果一个对象有多个硬链接（原始对象也算作其中一个链接），则该对象仍然存在。即使你删除了创建的第一个链接，这也是成立的。在系统看来，所有硬链接都是平等的，因此即使原始路径被删除，对象仍然存在。但是，必须通过其新路径来访问它。

要亲自验证这一点，请运行 Program 10.10。该程序创建一个对象及其硬链接。然后，代码删除源对象。但是，重放时，对象仍然存在，尽管现在只能通过路径 *newer_obj* 访问。请记住，每个硬链接都是提箱上的一个把手。即使原始把手已经移开，文件仍然存在物理连接，因此仍然可以管理。

```
Program 10.10: Deleting the Source Does Not Affect the Target of a Hard Link
title 'Deleting the source object must not delete a HARD link';
proc document name=hard_link test(write);
copy 'mylib.firstdoc.univariate by group l'height'moments to orig_object;
run;
link orig_object to newer_obj / hard;
run;
title newer_obj 'The Table is still present';
list;
run;
delete orig_object;
run;
list;
run;
replay:
run;
quit;
```

输出 10.8 显示表格仍然存在链接，并且表格仍然可以重放。实际上，Program 10.10 只是一种绕道创建 RENAME TO 语句的方法，如下所示：

```
RENAME orig_object TO newer_obj
```

这就是为什么我们说硬链接基本上是同一对象的另一个名称，而不是快捷方式。事实上，大多数不创建副本的文件操作都（不可见地）使用硬链接来完成工作。但是，对于您这个最终用户来说，重要的方面是能够对一个对象提交语句，并使您的更改出现在另一个对象中。

输出 10.8：删除源对象不会删除硬链接的目标

## 删除源文档不会删除硬链接

| 链接到 \\192.168.1.100\\link_test |
| --- |
| 插入顺序 |
| 级别数：1 |
| 名称 | 类型 |
| --- | --- |
| link_test\\abcd | 表 |
| name_test\\abcd | 表 |

| 链接到 \\192.168.1.100\\link_test |
| --- |
| 插入顺序 |
| 级别数：1 |
| 名称 | 类型 |
| --- | --- |
| name_test\\abcd | 表 |

表格仍然存在

不适当过程
变量：Height
已指定

| 成员 |
| --- |
| N | 0 | 权重和 | 0 |

## 摘要

链接允许您为经常访问的对象创建别名。这样可以更方便地管理您喜爱的输出选项，而无需在每次想要修改它们时都搜索目录结构。您还可以通过创建完全由链接组成的文件夹来生成报告。此类文件夹很小，但它们可以传达其目的并重放大量相关数据，同时只需占用很少的空间。

软链接是指向其他文件夹或对象的快捷方式。源可以是输出对象或文件夹，但不能是另一个文档。LIST 语句中的 FOLLOW 选项可让您知道重放链接时将重放什么内容。但是，请记住，列出的对象是影子，因为它们出现在列表中，但并未存储在正在列出的文档中。

硬链接根本不是链接；在列表中，它们显示为输出对象。硬链接只能从输出对象或文档注释（如第 7 章“自定义输出”中所述）作为源进行链接，且这些源必须位于同一文档中。想象一下，如果数据存储在一个房间里，硬链接就是通往该房间的一扇门，这可能会有所帮助。

通常，软链接更可取，并符合大多数用户对快捷方式的看法。软链接可跨文档边界工作。但是，硬链接的一个优势是它们允许您修改源。特别是，您可以更改标题和脚注，如果源具有非常长的路径，您可以将其视为位于更短路径上的对象来进行操作。

# 第 11 章：使用模板

- 简介
- 什么是模板？
- 术语
- 模板存储
- 模板搜索路径
- 模板访问模式
- 本章示例的更新文档
- 定义您自己的模板存储
- 模板存储组织
- 探索模板系统
- 示例：删除自动分页
- 修改模板定义
- 撤销模板更改
- 模板与文档
- 在文档列表中识别模板
- OBTEMPL 语句
- 文档保存引用，而非实际模板
- 修改 DOCUMENT 过程的模板
- 样式
- 将自定义模板分配给文档中的对象
- 自定义模板
- 使用的数据集
- 摘要

## 简介

本书基于这样一个前提展开：如果您使用文档存储 SAS 过程输出，则可以以多种不同的方式重放输出，而无需更改存储的输出，也无需重新运行原始分析。在前面的章节中，这是通过将相同的输出重放到不同目标来实现的。本章解释了如何使用 ODS 表和图形模板（*模板* 简称）以及 ODS 样式模板（*样式* 简称，尽管它们也是模板）来更改输出的外观。

在介绍模板的功能之后，本章首先介绍如何设置个人模板存储。设置模板存储后，您将探索如何对 SAS 提供的模板进行简单更改。然后，通过使用 OBTEMPL 语句，探索并更改与您自身文档输出相关的模板。

本章对模板的处理侧重于那些强调通过对模板进行简单更改来实现文档输出重放的主题。因此，一些与 TEMPLATE 过程相关的重要但更专业的主题（例如从头开始设计用户定义的表模板）未予涵盖。

## 什么是模板？

模板是描述 ODS 对象应如何在页面上呈现的说明。模板包括列、标题、样式和数据格式，以及单元格间距、表格边框、单元格边框和背景颜色等总体特征。有关可从模板控制的内容列表，请参阅 *SAS 9.3 输出传递系统用户指南，第二版* 中关于列和表属性的章节。

本章涉及三种类型的模板。按重要性排序，它们是：表模板、图形模板和样式模板。例如，表模板包含列和标题的描述。还有关于分页和单元格间距等属性的描述。表模板可以包含对 ODS 样式的引用。在本章中，除非另行说明，术语 *模板* 本身指 ODS 表模板。

图形模板包含如何使用图形元素（如折线图和柱状图、插图、坐标轴、图例和其他图形元素）构建图形的描述。图形模板使用图形模板语言 (GTL) 编写，这是一个过于高级、在此不予讨论的主题。但是，需要知道的是，ODS 统计图形也受模板控制。如果您学习 GTL，可以通过修改其关联的 GTL 模板，将本章的技术应用于更改文档中存储的图形的外观。

注意：如前一段所述，插图是图中包含有关所绘制数据汇总信息的文本框。显示 11.1 展示了一个示例。要了解有关图形模板元素的更多信息，请参阅 Warren Kuhfeld 的书 *SAS 中的统计图形：图形模板语言和统计图形过程简介*，以及 *SAS 9.3 图形模板语言：用户指南*。

### 显示 11.1：插图示例

![](img/5e72b5a251c4c39180ac865deb58499c_301_0.png)




## Terminology

以下术语对于深入了解 ODS 模板是必不可少的。

## Template Store

模板存储区是包含模板定义集合的文件。与 ODS 文档一样，模板存储区也是一个项存储区。在其中，模板按目录结构保存。

## Template Search Path

模板搜索路径是 ODS 搜索特定模板名称时所查找的模板存储区的有序列表。

## Template Access Mode

与文档一样，您可以以三种模式之一访问模板存储区：只读、更新和写入。它们的含义与文档访问模式相同。要更改模板定义，模板搜索路径上必须至少有一个具有更新访问模式的模板存储区。

您很快将在示例中看到这些术语的用法，在处理完一些额外的初步工作之后，包括使用适合本章内容的内容来增强我们的示例文档。

## Updated Document for Examples in This Chapter

在深入本章之前，Program 11.1 通过 IMPORT TO 语句将一些 SQL 过程输出以及一个 SAS 数据集添加到文档 mylib.firstdoc 中。

```
Program 11.1: ODS Output for SQL Examples
ods document name=mylib.firstdoc(update);
proc sql;
select *
from sashelp.class
order by name;
select *
from sashelp.cars;
quit;
ods document close;
/* from Program 9.2 */
data testset;
data dsname = 'Data Set Name' comment = 'Description';
length dsname $31 comment $60;
infile datalines truncover;
input dsname &$30. comment &$60.;
datalines;
sashelp.fitness Fitness input */
sashelp.fitness Fitness Data
sashelp.snacks Promotion Effectiveness Data for Snacks
sashelp.classfit Fitness Data for the SASHELP.CLASS folks!
run;
/* add a table */
/* there are TWO spaces between the data elements in the DATALINES stmt. */
proc document name=mylib.firstdoc;
import data-set=used to retlib/ first;
run;
setlabel retflb 'Example of Imported Table';
quit;
```

## Defining Your Own Template Store

本章的重点是修改 SAS 模板以更改输出的外观。为此且不干扰现有环境，有必要设置一个模板存储区来保存您自己的个人模板。更改模板是一个全局更改，更改会一直保留，直到模板从模板存储区中被删除，或者模板存储区本身从路径中被移除。模板存储区通过修改模板搜索路径来管理。模板搜索路径由 ODS PATH 语句控制。

```
ODS PATH <(APPEND) | (PREPEND) | (REMOVE)> location(s);
ODS PATH <(SHOW|VERIFY|RESET)>;
```

为了通过示例展示这些语句，Program 11.2 创建了一个模板存储区 mylib.tmpstr，用于保存本章示例运行的结果。请注意，创建模板不需要特殊语句。只需将名称放在路径中，如果它尚不存在作为模板存储区，则会自动创建。

```
Program 11.2: Defining a New Program Store
ods path reset;
ods path(prepend) mylib.tmplstr(update);
ods path show;
```

这个简单的程序概述了围绕模板的一些重要概念。创建模板存储区不需要特殊语句。在本章中，示例专用 Update 模式。

![](img/5e72b5a251c4c39180ac865deb58499c_307_0.png)

模板搜索路径是一个有序列表。当程序需要模板定义时，ODS 将按照路径确定的顺序进行搜索，直到找到名称匹配的模板。默认搜索路径在 Display 11.3 中显示，它们的含义和用法摘要在 Table 11.1 中显示。

要移除您的模板存储区（以及任何其他存储区）并返回默认值，请使用 RESET 路径参数。这将把模板搜索路径恢复到其默认值。

```
Program 11.3: Restoring Template Arguments
ods path reset;
ods path show;
```

Display 11.3: The Default Search Path

```
Current ODS PATH list is:
1. SASUSER.TEMPLAT(UPDATE)
2. SASHELP.TMPLMST(READ)
```

默认搜索路径有一个可更新的模板存储区 sasuser.templat 和一个只读模板存储区 sashelp.tmplmst。在您彻底了解更改模板对整个系统可能产生的影响之前，最好将新模板定义保存在与 Display 11.2 中不同的模板存储区中。这样，如果您犯了错误，可以轻松地从模板搜索路径中移除有故障的模板。在继续示例之前，有必要将新模板 mylib.templstr 恢复到模板搜索路径中。您可以重新提交 Program 11.1，或提交 Program 11.4 中的语句。

```
Program 11.4: Adding a Template to the Search Path
ods path(prepend) mylib.templstr;
ods path show;
```

输出与 Program 11.2 相同。

现在您知道如何为个人模板创建模板存储区，并可以恢复默认值，您已准备好修改用于存储 SAS 过程输出的模板。首先，您将使用模板更改 SQL 输出的外观。

## Template Store Organization

模板存储区的良好做法是按照 Table 11.1 所示进行组织：

| Filename | Description |
|---|---|
| SASHELP.TMPLMST | 默认 SAS 模板。必须在路径中，否则 ODS 无法生成输出。 |
| SASUSER.TEMPLAT | 本地默认值，由系统管理员维护。主要在安装时更改，以反映贵组织的一般样式偏好。 |
| Other template stores | 应用程序或项目特定的模板。 |

## Exploring the Template System

关于更改表格或图形模板的许多重要内容，无需参考 Document Facility 即可讨论。文档仍然很有用，因为您可以在文档中已存储的输出上测试模板更改，直到您对模板如何使输出呈现感到满意为止。在本节中，您将学习如何通过更改模板来更改过程输出的外观。更改将是次要的，但很有用。您将移除 SQL 过程表格之间的自动分页。

除少数例外情况外，SAS 过程生成的每个输出对象都与一个模板关联，您可以通过更改其模板来更改输出的外观（包括文档重播）。这是一个四步过程：获取所需模板的名称，获取模板的源代码，修改适当的列和属性，最后使用 TEMPLATE 过程重新提交代码以将模板存储在可更新的模板存储区中。

您已经在文档中使用 ODS TRACE 语句来确定输出的路径。请记住，它也显示模板，如 Program 11.5 所示。

```
Program 11.5: Determining the Name of a Template Using ODS TRACE
ods html file="program11_5.html";
ods trace on;
proc document name=mylib.firstdoc;
    replay sqls1_results;
    run;
quit;
ods trace off;
ods html close;
```

Display 11.4 显示的日志表明，与此输出关联的模板是 Base.SQL。模板名称可以是任意数量的单词，用句点连接。以这种层次方式表示模板名称类似于文档路径，后者使用反斜杠分隔组件。两者都确定了项目在各自项存储区中的位置。

![](img/5e72b5a251c4c39180ac865deb58499c_310_0.png)

要获取模板源代码，请运行 Program 11.6。然后，将生成的文本复制到文本编辑器中。提取源代码的程序要求您运行 TEMPLATE 过程（尚未讨论）。但是，示例中的重要行将会被解释。PROC TEMPLATE 语句之后的第一条语句是 SOURCE 语句。SOURCE 语句输出定义模板的文本文件，如 TEMPLATE 过程的语法所示。

```
Program 11.6: Obtaining Template Source
filename example 'sql_template.sas';
proc template;
```


source Base.SQL / file=example;
run;
quit;
filename example clear;

TEMPLATE 过程负责管理模板，就像 DOCUMENT 过程负责管理文档一样。SOURCE 语句将感兴趣的模板源发送到文件句柄 example 指向的文件。生成的代码（也可以使用 TEMPLATE 过程提交）如输出 11.1 所示。如果您特别关注存储在文档中的对象的源，可以使用 DOCUMENT 过程的 OBTEMPL 语句获取表源。OBTEMPL 语句的示例将在本章后面讨论。

## 输出 11.1：Base.SQL 模板源

```
define table Base.SQL;
   notes "PROC SQL Output";
   dynamic wmax flowmin flowmax ds;
   column obsno character flowcharacter numeric;

   define obsno;
      define header t;
         text_label_;
         def_split;
      end;
      header = t;
      space = 2;
      format = 6.0;
      just = r;
      style = RowHeader;
      id;
      generic;
   end;

   define character;
      define header t;
         text_label_;
         def_split;
      end;
      header = t;
      width_max = wmax;
      space = 2;
      just = l;
      generic;
   end;

   define flowcharacter;
      define header t;
         text_label_;
         def_split;
      end;
      header = t;
      width_max = flowmax;
      width = flowmin;
      space = 2;
      just = l;
      flow;
      generic;
   end;

   define numeric;
      define header t;
         text_label_;
         def_split;
      end;
      header = t;
      width_max = wmax;
      space = 2;
      format = best8.3;
      just = r;
      generic;
   end;
   double_space = ds;
   newpage;
   underline;
   order = data;
   wrap;
   wrap_space;
   data_format_override;
end;
NOTE: Path 'Base.SQL' is in: SASHELP.TMPLMST.
run;
NOTE: PROCEDURE TEMPLATE used (Total process time):
real time 2.37 seconds
cpu time 0.71 seconds
```

## 模板代码讨论

对整个模板进行技术详细且准确的描述将相当冗长。有关许多关键字的详细信息，请参阅参考文献。特别是，您可以在 Kevin D. Smith 的 SAS 全球论坛论文“PROC TEMPLATE Tables from Scratch”（SGF 论文 221-2007）中找到更多详细信息。《输出传递系统：基础与进阶》（Output Delivery System: The Basics and Beyond）在第 10 章“使用 DATA 步骤创建自定义报告”中涵盖了此材料。请参阅该处关于“使用 DATA 步骤创建自定义表模板”的讨论。

本章的重点在于阅读模板并进行一些较简单的外观更改。不要忘记，Document 功能使学习 ODS 的所有阶段变得更容易。您现在可以保存输出并使用默认模板重播，然后在学习更高级的技术后再次重播。

输出 11.1 顶部部分中最重要的行是 COLUMN 语句。COLUMN 语句列出了模板系统期望在表中看到的变量。模板更下方是 DEFINE COLUMN 语句，其中包含列的属性。属性是决定列显示方式的语句。第一个此类部分定义了观察编号列的属性。随后是 COLUMN 语句中定义的大多数列的定义。不必为每个列都提供定义，但大多数模板都有。

虽然本章对模板的简要介绍并非旨在替代对该主题的深入讨论，但通用列的概念足够重要，值得简要提及。模板中的列可以定义为通用列。通用列可以存储许多变量的值。相比之下，非通用列仅当数据表的列与模板列具有完全相同的名称时才会打印该列。SQL 提供两个通用列——一个用于字符变量，一个用于数值变量。模板的内部代码会确定哪些数据进入哪个通用列。

模板最后为整个模板提供了一些属性。更改这些属性通常能提供有用的“快速修复”模板更改。

表模板定义中的许多行通过打开或关闭输出的某些功能来工作，例如：

| Newpage | Wrap_space |
|---|---|
| Underline | Data_format_override |

其他行负责设置参数，例如：

| Format=6.0 | Header=T |
|---|---|

既然您已将模板代码保存在文件中，并且大致知道在哪里进行更改，下一步就是实际编辑该文件。为了专注于模板更改过程，本章仅涉及相当无害的更改。下一更改是移除每个表格前的自动分页符。

## 示例：移除自动分页符

SQL 过程会自动在表格之间提供分页符。自动分页符会覆盖文档列表所暗示的分页状态。程序 11.7 显示，输出对象 sql_results#1 或 sql_results#2 之后没有分页符。

```
Program 11.7: SQL Automatically Breaks Pages before Printing Tables
ods listing;
ods html file="program11_7.html";
proc document name=mylib.firstdoc;
dir sql;
list / details;
run;
replay sql_results#1(where=(_obs_ >15)); /* last few lines */
sql_results#2(where=(_obs_ <5)); /* first few lines */
run;
quit;
ods listing close;
ods html close;
```

输出 11.2 显示了文档列表。分页列表明，对象 sql_results #2 之前没有分页符，sql_results #1 之后也没有分页符。因此，根据文档列表，这两个 sql_results 对象应在同一页上打印。不幸的是，由于前面讨论的模板行为，它们并非如此。

为了回顾，程序 11.6 中的 REPLAY 语句使用了第 5 章“REPLAY 语句”中讨论的 _OBS_ 特殊变量。请回顾，_OBS_ 变量用于限制打印输出对象的哪些观测值。在此程序中，它用于在输出 11.3 中节省一些空间。

## 输出 11.2：显示已删除分页的 SQL#1 目录列表

| 路径 | 类型 | 字节大小 | 模板 | 标签 | 分页 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| \SQL#1\SQL_Results#1 | 表 | 549 | Base.SQL | 查询结果 | |
| \SQL#1\SQL_Results#2 | 表 | 22231 | Base.SQL | 查询结果 | |

## 输出 11.3：SQL 输出仍然包含分页符

## 分页符示例

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Robert | M | 12 | 64.8 | 128 |
| Ronald | M | 15 | 67 | 133 |
| Thomas | M | 11 | 57.5 | 85 |
| William | M | 15 | 66.5 | 112 |

根据文档的列表，上面不应该有分页符

| 制造商 | 型号 | 类型 | 产地 | 驱动类型 | 建议零售价 | 发票价 | 发动机容积 (L) | 气缸 |
|---|---|---|---|---|---|---|---|---|
| Acura | MDX | SUV | 亚洲 | 全轮 | $36,945 | $33,337 | 3.5 | |
| Acura | RSX Type S 2dr | 轿车 | 亚洲 | 前驱 | $23,820 | $21,761 | 2 | |
| Acura | TSX 4dr | 轿车 | 亚洲 | 前驱 | $26,990 | $24,647 | 2.4 | |
| Acura | TL 4dr | 轿车 | 亚洲 | 前驱 | $33,195 | $30,299 | 3.2 | |

从输出 11.1 中的 Base SQL 模板源开始，您可以通过编辑写有 newpage 的行并将其更改为 NEWPAGE=OFF 来创建新模板。程序 11.8 启动模板过程以进行更改并显示关键特性。为了节省空间，下面的程序 11.8 仅显示模板中需要更改的相关行。此外，您需要确保代码开头有 PROC TEMPLATE 语句，结尾有 RUN 语句。

```
Program 11.8: Changing an Object's Template
proc template;
   define table Base.SQL;
      double_space = ds;
      <some missing lines>
      underline;
      order=data;
      newpage = OFF;/* <-- this is the changed line */
      gap_space =
      data_format_override;
   end;
run;
```

您也可以使用 TEMPLATE 过程的 EDIT 语句进行更改。如果对模板进行少量更改，这种方法可能更易于阅读。程序 11.8 中所示的更改可以使用 EDIT 语句编写，如程序 11.9 所示。

```
Program 11.9: Changing an Object's Template via the EDIT Statement
ods listing;
proc template;
   edit Base.SQL;
      newpage=OFF;
   end;
source Base.SQL;
run;
```




无论你选择以何种方式修改模板——是直接通过 EDIT 语句，还是分两步运行 SOURCE 语句，然后在文本编辑器中编辑生成的文件——都要牢记模板的存储位置以及更改的管理方式。这是下一节的主题。

重新运行程序 11.6 时，分页符应该会消失。只要模板存储 MYLIB.TEMPSTR 在模板搜索路径上，SQL 过程输出就不再会在每个表之前自动生成新页面。

## 修改模板定义

在观察了实际示例之后，现在是时候重新审视查找并将模板应用于 ODS 输出的过程的概念视图了。了解更改模板定义时会发生什么非常重要。此讨论同样适用于图形模板、表模板和样式。如果你的更改似乎未生效，或者你想撤销更改，在采取行动之前必须了解两件事：这些更改存储在哪里，以及它们如何影响 ODS 输出的外观。ODS PATH 语句确定 ODS 搜索可用模板的位置。

当你编辑或更改 SAS 提供的模板（例如 Base.SQL）时，你并不是在更改 SAS 提供的默认只读副本。相反，你是在搜索路径上优先于其他版本。你创建了一个优先于原始模板的新定义，但原始模板仍然存在。图 11.1 显示，当 ODS PATH 设置为显示 11.1 中的值时，ODS 会搜索 Base.SQL 的定义。

图 11.1：在 ODS PATH 中搜索模板

![](img/5e72b5a251c4c39180ac865deb58499c_317_0.png)

图 11.1 演示了 ODS 如何使用模板搜索路径。当 ODS 找到路径中 Base.SQL 模板的第一个副本时，它会将该版本设置为“官方” Base.SQL 表。如果未找到名为 BASE.SQL 的模板，它会继续搜索 SASUSER.TEMPLAT。如果在那里也未找到名为 BASE.SQL 的模板，它会移动到 SASHELP.TMPLMST。SASHELP.TMPLMST 包含 SAS 过程的默认模板版本。它是只读的，因此从实际目的来看，任何使用模板的 SAS 过程都能保证找到模板。

系统对修改使用的搜索顺序与搜索时相同。也就是说，ODS 会转到搜索路径上第一个可更新（灰色）的模板存储，并写入新模板。日志中的一条条目会告诉你模板存储在哪里，如程序 11.8 的日志所示：

```
NOTE: End;
NOTE: Overwriting existing template/link: Base.SQL
NOTE: TABLE 'Base.SQL' has been saved to: MYLIB.TEMPSTR
18772
```

模板更新后，SQL 过程将按照你重新定义的模板运行。在你从模板存储 mylib.tempstr 中删除模板 BASE.SQL 或从模板搜索路径中移除该模板存储之前，它不会在 SQL 过程的 *任何* 运行之间自动插入新的分页符。

## 撤销模板更改

你可以通过从模板存储中删除模板，或从模板搜索路径中移除模板存储来回滚对模板的更改。程序 11.10 演示了如何从模板存储中删除模板 BASE.SQL。最佳做法是仅删除单个模板（示例：base.sql），而不是整个目录（示例：base）。

### 程序 11.10：从模板存储中删除模板

```
ods path reset;
ods path (prepend) mylib.tempstr(update);
ods path show;
proc template;
delete base.sql;
run;
```

```
2741 delete base.sql;
NOTE: 'base.sql' has been deleted from: MYLIB.TEMPSTR
```

- 虽然并非严格必要，但第一组语句在删除前会重新建立模板搜索路径。这提供了一定的安全性，确保确实正在删除正确的模板版本。

- TEMPLATE 过程代码会删除模板。请注意，没有选项可指定受影响的模板存储。请记住，系统会按顺序搜索模板搜索路径，直到找到符合条件的模板。BASE.SQL 模板将从模板 mylib.tempstr 中删除。

如果你想恢复你的模板版本，可以重新提交在程序 11.6 中创建的文件。要从模板搜索路径中移除模板，请遵循程序 11.11 的示例。

### 程序 11.11：从模板搜索路径中移除模板

```
ods path (remove) mylib.tempstr;
ods path show;
```

你可以通过提交以下语句，将模板搜索路径恢复为默认值，从而对所有用户创建的更改进行更全面的回滚：

```
ODS PATH RESET;
```

语句 mylib.tempstr 以及任何其他用户定义的模板存储都将从路径中移除，任何更改都将恢复为默认值（假设你未对 SASUSER.TEMPLAT 进行更改）。

## 模板与文档

既然你已经了解了编辑模板的一般基础知识，本章的其余部分将重点介绍模板对文档的影响。对于文档列表中带有模板名称的对象，模板并不存储在文档本身中。只存储模板的名称。

你已经在实际操作中见过这种现象。通过更改 BASE.SQL 模板，你也更改了从文档重放时所有 SQL 过程输出的显示方式（以及过程直接生成的所有 SQL 过程输出）。

## 在文档列表中识别模板

在 DOCUMENT 过程中，带有 DETAILS 选项的 LIST 语句将包含一列，显示与每个使用模板的输出对象关联的模板名称。程序 11.12 提供了这样的列表。

```
Program 11.12: Some Output Objects and their Templates
ods html file="program11_12.html";
proc document name=mylib.firstdoc;
list univariates#1ByGroup#1\heights#1 / details;
run;
quit;
ods html close;
```

输出 11.4 省略了与此讨论无关的列，但你的输出将包含其他列。

### 输出 11.4：文档列表，强调模板

| Obs | 路径 | 类型 | 字节大小 | 模板 |
|---|---|---|---|---|
| 1 | \Univariate#1 | 目录 | | |
| 2 | \Univariate#1\ByGroup#1 | 目录 | | |
| 3 | \Univariate#1\ByGroup#1\Height#1 | 目录 | | |
| 4 | \Univariate#1\ByGroup#1\Height#1\Moments#1 | 表 | 619 | base.univariate.Moments |
| 5 | \Univariate#1\ByGroup#1\Height#1\BasicMeasures#1 | 表 | 526 | base.univariate.Measures |
| 6 | \Univariate#1\ByGroup#1\Height#1\TestsForLocation#1 | 表 | 578 | base.univariate.Location |
| 7 | \Univariate#1\ByGroup#1\Height#1\Quantiles#1 | 表 | 601 | base.univariate.Quantiles |
| 8 | \Univariate#1\ByGroup#1\Height#1\ExtremeObs#1 | 表 | 412 | base.univariate.ExtObs |

阴影和加粗效果是使用本章后面讨论的“修改 DOCUMENT 过程的模板”部分中的技术实现的。

## OBTEMPL 语句

到目前为止，你的模板技能包括创建新的模板存储以及查找用于显示输出对象的模板。在处理存储在文档中的 ODS 输出时，另一个可用的工具是 DOCUMENT 过程本身的 OBTEMPL 语句。

OBTEMPL 语句（SAS 9.3 新增）提供了一种打印任何对象模板源代码列表的另一种方法，前提是该对象具有可见模板。OBTEMPL 语句省去了你在模板存储中查找模板源的工作。在交互式运行 DOCUMENT 过程时，这尤其有用。在这种情况下，你可以读取模板源，而无需停止 DOCUMENT 过程。

### OBTEMPL 语句的语法

```
OBTEMPL output-object;
```

程序 11.13 中显示的 Base.SQL 模板展示了熟悉的 SQL 模板。请注意，该模板已反映 NEWPAGE=OFF 更改。请记住，Base.SQL 模板（如同所有其他模板一样）并不存储在文档本身中。系统会发现需要 Base.SQL，并根据模板搜索路径提取第一个可用定义，反编译模板并打印其源代码。

```
Program 11.13: Extracting the Template for SQL Procedure Output
title "The SQL Template";
ods html file='sql_template.html';
proc document name=mylib.firstdoc;
obtemplate sqlsql_results;
run;
quit;
ods html close;
```

模板现已保存到 ODS HTML 语句中指定的文件。你是否在想如何预先知道要指定路径 sqlsql_results？回顾第 2 章“ODS DOCUMENT 目标”，在运行原始分析时，可以从 ODS TRACE 语句中获取路径。显示 11.4 提供了这样的跟踪，其中第四行提到了路径 SQLSQL_RESULTS。了解对象路径的另一种方法是通过经验。随着你将更多输出保存到文档，你将熟悉你喜爱的 SAS 过程如何命名其输出，从而知道这些对象将存储在什么路径中。

OBTEMPL 语句的一个好特性是它会创建 ODS 输出，可以发送到任何目标。此外，该列表包含 PROC TEMPLATE 语句，而 TEMPLATE 过程的 SOURCE 语句会创建发送到日志的列表，该列表没有 PROC TEMPLATE 语句或尾随的 RUN 语句。





## 文档保存的是引用，而非实际模板

OBTEMPL 语句会在模板搜索路径中创建首个命名模板的源版本。具体来说，它不会从文档本身提取模板定义。你已经学习过如何更改 BASE.SQL 模板以修改分页，而无需对文档本身做任何更改。这种行为旨在体现 ODS 的一项积极特性。值得查看更多示例，因此程序 11.14 展示了如何更改 UNIVARIATE 过程的输出。该程序展示了如何以 SAS 格式 8.4 显示 Quantiles 输出。（宽度为 8 个字符，显示四位小数。）它还更改了分位数列的背景颜色。

```
Program 11.4: Modifying PROC UNIVARIATE Output
ods html file=program11_14.html;
proc template;
  edit base.univariate.quantiles;
    define Estimate;
      header = "Estimate";
      space = 4;
      format = 8.4;
      style={background=darkgrey foreground=white};
    end;
  end;
  run;
  proc document name=mylib.firstdoc(read);
    obtemplate univariate\by group1 height quantiles;
    replay univariate\by group1 height quantiles;
    run;
  quit;
  ods html close;
```

输出 11.5 中显示的打印摘录，仍然反映了对 base.moments.quantiles 模板的最新更改。这些更改如下图所示（圈出部分）。

## 输出 11.5：OBTEMPL 始终反映对模板所做的最新更改

```
define Quantile;
  header = "Quantile";
  glue = 2;
  space = 4;
  style = Rowheader;
  id;
end;

define Estimate;
  header = "Estimate";
  format = 8.4;
  space = 4;
  style = {
    color = white
    backgroundcolor = darkgrey
  };
end;
```

分位数对象的重播显示为输出 11.6。

## 输出 11.6：增强的分位数输出

## The UNIVARIATE Procedure
Variable: Height

Sex=F

| 分位数（定义 5） |
|---|---|
| 分位数 | 估计值 |
| 100% 最大值 | 66.5000 |
| 99% | 66.5000 |
| 95% | 66.5000 |
| 90% | 66.5000 |
| 75% Q3 | 64.3000 |
| 50% 中位数 | 62.5000 |
| 25% Q1 | 56.5000 |
| 10% | 51.3000 |
| 5% | 51.3000 |
| 1% | 51.3000 |
| 0% 最小值 | 51.3000 |

作为通过更改模板来更改重播的最后一个示例，程序 11.15 展示了模板修改过程，这次针对的是 MEANS 过程的输出。

## 程序 11.15：进行和撤销模板更改

```
ods html file='program11_15.html';
proc template;
   edit base.summary;
      cellstyle mod_(row_2)=0 as {background=purple foreground=white},
         mod_(row_2)=1 as data; /* default */
   end;
run;
*
%macro replayit;
   proc document name=mylib.quickstart;
      replay means;
      quit;
   %mend;
*
%replayit
   proc template;
      delete base.summary;
   run;
*
/* ods path(remove) mylib.tempmstr; */
%replayit
ods html close;
```

- 该程序首先重新定义 MEANS 过程使用的模板 base.summary。

- 你可以通过多种方法确定相关模板的名称。你可以参考 SAS HELP and Documentation: ODS User's Guide 运行 ODS TRACE 语句（未显示），或者在要修改的对象上运行 OBTEMPL 语句。

```
proc document name=mylib.quickstart;
obtemplate means/summary;
run;
quit;
```

CELLSTYLE AS 语句是有条件地设置模板单元格属性的标准方法。在此模板中，偶数行现在显示为紫色。这种特定组合经常在 SAS 全球论坛论文中作为创建交替颜色行的方法来介绍。例如，可参阅 Kevin Smith 的论文“The TEMPLATE Procedure Styles: Evolution and Revolution” SUGI-31, Paper 053-31，以获取更多 CELLSTYLE AS 示例。有关更多示例，请参阅 Output Delivery System User's Guide。

- 文档重播位于宏内，因为程序需要执行代码两次：一次在模板更改后，另一次在模板被删除后。

- 如果不再需要使用修改后的模板，最好将其从路径中移除。因此，在你不再需要这些更改后，它们不会一直保留。你可以使用以下语句从路径中移除其模板存储：

```
ods path(remove) mylib.tempmstr;
```

程序删除模板后，请注意，MEANS 过程重播的输出已恢复为默认值。注意：如果在运行此代码之前已重新定义模板 MEANS.SUMMARY，则你可能在 SASUSER.TEMPLAT 中有一个模板版本。在这种情况下，你会看到输出恢复为该模板的输出。

输出 11.7 显示了修改后的重播。

## 输出 11.7：更改 MEANS 过程输出

| 来源 | 类型 | 观测数 | 变量 | 标签 | 缺失数 | 均值 | 最大值 | 最小值 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 亚洲 | SUV | 25 | MSRP | | 0 | 29569.00 | 64800.00 | 17163.00 |
| | | | Invoice | | 0 | 29616.48 | 56455.00 | 16949.00 |
| | | | EngineSize | 引擎大小 (L) | 0 | 3.4720000 | 5.6000000 | 2.0000000 |
| | | | Cylinders | | 0 | 6.0000000 | 8.0000000 | 4.0000000 |
| | | | Horsepower | | 0 | 214.1600000 | 325.0000000 | 130.0000000 |
| | | | MPG_City | MPG (城市) | 0 | 17.3200000 | 22.0000000 | 13.0000000 |
| | | | MPG_Highway | MPG (高速) | 0 | 21.6800000 | 27.0000000 | 17.0000000 |
| | | | Weight | 重量 (LBS) | 0 | 4108.04 | 5590.00 | 3020.00 |
| | | | Wheelbase | 轴距 (IN) | 0 | 108.4040000 | 129.0000000 | 98.0000000 |
| | | | Length | 长度 (IN) | 0 | 184.8400000 | 208.0000000 | 163.0000000 |
| | 轿车 | 94 | MSRP | | 0 | 22763.97 | 55750.00 | 10280.00 |
| | | | Invoice | | 0 | 20788.31 | 48583.00 | 9675.00 |
| | | | EngineSize | 引擎大小 (L) | 0 | 2.6478723 | 4.5000000 | 1.5000000 |
| | | | Cylinders | | 0 | 5.0425532 | 8.0000000 | 4.0000000 |
| | | | Horsepower | | 0 | 181.9767234 | 304.0000000 | 103.0000000 |
| | | | MPG_City | MPG (城市) | 0 | 22.8404255 | 36.0000000 | 16.0000000 |
| | | | MPG_Highway | MPG (高速) | 0 | 29.9606851 | 44.0000000 | 22.0000000 |
| | | | Weight | 重量 (LBS) | 0 | 3161.37 | 4802.00 | 2035.00 |
| | | | Wheelbase | 轴距 (IN) | 0 | 105.6489362 | 124.0000000 | 93.0000000 |
| | | | Length | 长度 (IN) | 0 | 184.0106383 | 204.0000000 | 154.0000000 |
| | 跑车 | 17 | MSRP | | 0 | 32510.65 | 89765.00 | 18739.00 |
| | | | Invoice | | 0 | 29620.94 | 79978.00 | 17101.00 |
| | | | EngineSize | 引擎大小 (L) | 0 | 2.4529412 | 4.3000000 | 1.3000000 |

恢复默认值的输出显示，base.summary 模板中已更改的单元格样式已恢复为默认模板。

## 输出 11.8：输出已恢复为默认外观

| 来源 | 类型 | 观测数 | 变量 | 标签 | 缺失数 | 均值 | 最大值 | 最小值 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 亚洲 | SUV | 25 | MSRP | | 0 | 29569.00 | 64800.00 | 17163.00 |
| | | | Invoice | | 0 | 29616.48 | 56455.00 | 16949.00 |
| | | | EngineSize | 引擎大小 (L) | 0 | 3.4720000 | 5.6000000 | 2.0000000 |
| | | | Cylinders | | 0 | 6.0000000 | 8.0000000 | 4.0000000 |
| | | | Horsepower | | 0 | 214.1600000 | 325.0000000 | 130.0000000 |
| | | | MPG_City | MPG (城市) | 0 | 17.3200000 | 22.0000000 | 13.0000000 |
| | | | MPG_Highway | MPG (高速) | 0 | 21.6800000 | 27.0000000 | 17.0000000 |
| | | | Weight | 重量 (LBS) | 0 | 4108.04 | 5590.00 | 3020.00 |
| | | | Wheelbase | 轴距 (IN) | 0 | 108.4040000 | 129.0000000 | 98.0000000 |
| | | | Length | 长度 (IN) | 0 | 184.8400000 | 208.0000000 | 163.0000000 |
| | 轿车 | 94 | MSRP | | 0 | 22763.97 | 55750.00 | 10280.00 |
| | | | Invoice | | 0 | 20788.31 | 48583.00 | 9675.00 |
| | | | EngineSize | 引擎大小 (L) | 0 | 2.6478723 | 4.5000000 | 1.5000000 |
| | | | Cylinders | | 0 | 5.0425532 | 8.0000000 | 4.0000000 |
| | | | Horsepower | | 0 | 181.9767234 | 304.0000000 | 103.0000000 |
| | | | MPG_City | MPG (城市) | 0 | 22.8404255 | 36.0000000 | 16.0000000 |
| | | | MPG_Highway | MPG (高速) | 0 | 29.9606851 | 44.0000000 | 22.0000000 |
| | | | Weight | 重量 (LBS) | 0 | 3161.37 | 4802.00 | 2035.00 |
| | | | Wheelbase | 轴距 (IN) | 0 | 105.6489362 | 124.0000000 | 93.0000000 |
| | | | Length | 长度 (IN) | 0 | 184.0106383 | 204.0000000 | 154.0000000 |

你现在已经看到两个使用 TEMPLATE 过程更改重播外观的示例。你已更改 SQL 过程中的分页，并更改了交替行的颜色。也许这两个示例已经激发了你通过修改模板来改进输出外观的兴趣。





## 修改 DOCUMENT 过程的模板

除了更改重播输出外，您还可以使用表模板来修改 DOCUMENT 过程 LIST 语句的输出。您已经看到过几个 LIST 语句输出的示例，其中一些列被删除或高亮显示，本节展示了这些效果是如何创建的。

相关模板名为 base.document.props。程序 11.16 演示了如何获取 base.document.props 的模板源代码。您可以将日志内容复制到文本编辑器中进行修改，或在 TEMPLATE 过程中使用 EDIT 语句。为了保持程序简短，本章其余示例均使用 EDIT 语句进行模板更改。

### 程序 11.16：DOCUMENT 过程列表的模板源代码

```
ods html file='doctempl.html';
proc template;
source base.document.props;
run;
ods html close;
```

要禁止打印某列，请不要删除该列的 COLUMN 语句。这样做有多方面的不利之处。主要原因是，这可能会中断依赖于列名存在的 ODS 代码。

相反，请逐个检查每个列定义，并根据需要更改任何属性。要在模板中禁止打印任何列，请在列的 DEFINE 块中使用 PRINT=OFF 属性语句。第一个示例已为您显示，如程序 11.17 所示。

### 程序 11.17：禁止显示 OBS 列

```
Proc template;
edit base.document.props;
define obs;
print=off;
end;
end;
```

### 输出 11.9：详细列表和新输出格式

| 路径 | 类型 | 字节大小 | 创建时间 | |
|---|---|---|---|---|
| \Univariate#1 | Dir | | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1 | Dir | | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1 | Dir | | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1\Moments#1 | Table | 619 | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1\BasicMeasures#1 | Table | 526 | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1... | Table | 578 | 05MAY2012:18:16:24 | 05MA |

作为自定义 LIST 语句输出的最后一个演示，程序 11.18 演示了如何创建类似于输出 11.4 中的文档列表。

### 程序 11.18：在文档列表中高亮显示列

```
Proc template;
edit base.document.props;
define created;
print=off; /* repeat for all other columns to be turned off */
end;
define template;
style = data {
    color = black
    background=lightgrey
    font_weight=bold
};
end;
end; /* of edit */
run;
```

## 样式

您已经了解更改目标以及更改模板如何改变文档重播的外观。还有另一个因素，您已经在 ODS 目标语句中见过它。STYLE= 选项控制所有模板共有的字体、颜色、线条样式和其他外观因素

```
proc template;
list styles;
run;
```

使用文档功能，您可以用多种不同的样式重播输出，直到找到合适的样式。程序 11.19 显示了以两种不同样式（Ocean 和 Statistical）打印的文档对象。

### 程序 11.19：以两种不同样式显示相同输出

```
ods html(id=html1) file="program11_19a.html" style=ocean;
ods html(id=html2) file="program11_19b.html" style=statistical;
proc document name=mylib.firstdoc;
replay univar=group\2 height=quantiles
/ dest=(html(id=html1) html(id=html2));
run;
quit;
ods html(id=html1) close;
ods html(id=html2) close;
```

程序 11.19 不仅演示了如何以不同样式打印，还演示了如何重播同时打开的两个 HTML 目标。无需使用 DEST= 选项，因为 REPLAY 语句已向所有打开的目标打印。但是，出于审查目的提供了 DEST= 选项。

输出已省略，因为它与书中众多分位数输出大体相似。只有字体和颜色不同。

与 ODS 中的其他每个元素一样，使用样式时，您随时可以在了解更多 ODS 知识后，以更高级的方式重新返回并重播输出。文档允许您这种灵活性，将输出存储在预格式化状态中，直到您准备好使用最新、最强大的 ODS 技术重播它。

## 将自定义模板分配给文档中的对象

本节稍微高级一些，因为它假设读者了解 DATA 步骤中的 ODS，但本书并未假设读者具备此知识。但是，如果您足够了解以编写自己的模板，那么您可能已经知道如何在 DATA 步骤中使用 ODS。本节展示了如何将带有从头编写的自定义模板的表导入文档。

## 自定义模板

程序 11.20 中的法语主题模板是用于演示如何导入带有自定义模板的表的表模板。

### 程序 11.20：自定义模板

```
proc template;
  define user tables.tricolor;
    columns blue white red;
    define blue;
      style='{background=blue color=white}';
      generic;
    end;
    define white;
      style='{background=white color=black}';
      generic;
    end;
    define red;
      style='{background=red color=white}';
      generic;
    end;
  end; /* of table definition */
run;
```

## 使用的数据集

使用的数据集是 YOGURT，即一家公开交易的乳制品公司每周股价的图表。数据集中的每一行都与一周的交易相关联。变量为 DT（交易周开始）、OPEN（本周开盘价）和 CLOSE（本周收盘价）。实际股价为虚构值。

要将模板分配给数据集，必须在文档打开时在 DATA 步骤中使用 ODS。请注意，PUT _ODS_ 语句中使用的列必须与 FILE PRINT ODS 语句中声明的模板匹配，否则您可能会发现输出中缺少列。

### 程序 11.21：在带有自定义模板的数据集中使用 ODS

```
ods document name=import_test(write);
ods html file="ohno.html";
data _null_;
set yogurt;
file print ods=(template="user.tables.tricolor"
columns=[blue=dt (generic=on)
white=open (generic=on)
red=close (generic=on));
put _ods_;
run;
proc datasets;
ods document close;
proc document name=import_test;
dir datastep;
rename fileprint#1 to weekly_prices;
setlabel weekly_prices 'For first half of 2012 through May 4';
list / details;
list;
run;
replay;
quit;
ods html close;
```

除了导入数据外，为文档添加标签并重命名 fileprint 对象也是良好做法。DATASTEP 过程输出的实际路径可能会有所不同。它始终以单词 'fileprint' 开头，但数字可能会因您在会话中已运行的 DATA 步骤 ODS 程序数量而异。因此，检查列表很重要。如果您在运行此程序之前已在 DATA 步骤中使用过 ODS，则您的对象可能名为 fileprint#1。通常最好尽快将 fileprint 对象重命名为更容易记住的名称。

列表显示为输出 11.8。表已连同模板 user.tables.tricolor 一起导入。

### 输出 11.10：带有用户定义模板的表的列表和重播

| 路径 | 类型 | 字节大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 |
|---|---|---|---|---|---|---|---|
| \Datastep#1\weekly_prices#1 | Table | 541 | 06MAY2012:21:59:03 | 06MAY2012:21:59:03 | | user.tables.tricolor | 2012 年上半年至 5 月 4 日 |

| dt | open | close |
|---|---|---|
| 05/04/2012 | 18.447 | 18.07 |
| 04/27/2012 | 18.187 | 18.46 |
| 04/20/2012 | 17.472 | 17.615 |
| 04/13/2012 | 17.329 | 17.199 |
| 04/06/2012 | 18.083 | 17.42 |
| 03/30/2012 | 17.992 | 18.044 |
| 03/23/2012 | 17.888 | 17.654 |
| 03/16/2012 | 18.005 | 18.148 |

如果您想进一步增强模板，可以这样做，重播将自动反映您的更改，因为模板位于模板存储区中，而不是文档本身。在将模板与 ODS 文档结合使用时，无需重新运行 DATA 步骤中的 ODS。只需更改模板并重播输出即可。

如果您计划对表格进行更复杂的重新设计，使用 OUTPUT 目标将表导出到数据集，然后使用 DATA 步骤代码、新模板、新格式或上述所有内容来重塑和重新格式化表格可能更容易。

### 程序 11.22：将 weekly_prices 对象输出到数据集

```
ods output weekly_prices=tmp_prices; ①
proc datasets name=import_test;
   dir dataset;
   replay / dest=output;
   run;
   quit;
ods output close;
```

- ① 请回顾第 8 章“导出到数据集”中，OUTPUT 目标需要 ODS 对象名称和 SAS 数据集名称。由于对象 FILEPRINT1#1 已重命名为 WEEKLY_PRICES#1，ODS OUTPUT 语句必须将 NAME= 选项指定为 WEEKLY_PRICES。

有关其他模板属性的详细信息，请参阅本章中众多模板参考之一。文档功能和模板是一对强大的组合，因为文档功能允许您将样式决策存储或推迟到以后。相反，使用文档，可以轻松测试对模板的更改，而无需重新运行生成输出的任何原始分析。





## 摘要

虽然表模板不属于文档设施的一部分，但它们为您提供了另一种工具，用于修改存储在文档中的输出的外观。模板由 TEMPLATE 过程控制和创建。在定义一个临时模板存储区来保存您的新模板后，您使用它来对特定 SAS 过程的输出进行更改。DOCUMENT 过程将生成反映这些更改模板的输出。因此，当您对模板进行更改时，这些更改将体现在所有未来的重播中。

带有所有选项的 LIST 语句可以生成非常宽的输出。您可以通过编辑 DOCUMENT 过程的 LIST 语句模板来纠正此问题，以使输出更简洁或突出所需的列。

所有这些想法也适用于您使用 DATA 步中的 ODS 自行开发的模板。

# 附录：随 SAS 提供的样式列表

- 简介
- 随 SAS 提供的样式列表
- SAS/GRAPH 输出和文档
- 使用 SAS/GRAPH 代码将图形添加到文档
- 直接从目录导入图形
- 在交互模式下运行 DOCUMENT 过程
- 模板和样式
- defaultbigger 样式
- 酸奶数据集
- SAT 分数数据集

## 简介

在本附录中，程序和表格根据引用章节进行标记。这样可以更轻松地返回到该章节，以巩固所显示的概念。

如果第 1 章引用了附录中的某个项目，则在附录中将其标记为“1A”，其中“A”代表附录。

## 随 SAS 提供的样式列表

输出 1A.1 显示了随 SAS 提供的样式列表。您可以在大多数 ODS 目标的 STYLE= 选项中使用这些样式名称。您可以使用程序 1A.1 生成样式列表。如果您定义了自己的样式，它们将在 SAS 样式之外列出。

使用任何样式时，请注意某些输出设备可能不支持该样式的某些功能。

```
Program 1A.1: Listing All Styles Available
ods html file="a1.html" style=big;
title "Styles";
proc template;
list styles;
run;
ods html close;
```

输出 1A.1：随 SAS 提供的默认样式

| Analysis | Astronomy | Banker |
| :--- | :--- | :--- |
| BarretsBlue | Curve | Default |
| Dtree | EGDefault | Education |
| Electronics | Festival | FestivalPrinter |
| Gantt | Gears | Harvest |
| HighContrast | Htmlblue | Htmlbluecml |
| Journal | Journal2 | Journal3 |
| Listing | Magnify | Meadow |
| MeadowPrinter | Minimal | Money |
| Monospace | Netdraw | NoFontDefault |
| Normal | NormalPrinter | Ocean |
| Plateau | Printer | Rsvp |
| Rtf | Sasweb | Science |
| Seaside | SeasidePrinter | Sketch |
| Solutions | Statdoc | Statistical |
| Torn | Watercolor | blockPrint |
| fancyPrinter | grayscalePrinter | monochromePrinter |
| sasdocPrinter | | |

## SAS/GRAPH 输出和文档

SAS 包含多种图形产品，各有特长。正文中的示例侧重于其中两种：ODS Graphics 和 ODS Statistical Graphics。这些图形格式在存储到文档时，包含重建图形所需的原始分析数据。这使得可以重播图形，并从分析数据创建数据集。作为原始 SAS 图形产品之一，SAS/GRAPH 此前未与文档一起讨论。现在将弥补这一情况。

SAS/GRAPH 的输出存储在称为图形目录的文件中，这些目录由称为图形段（或 GRSEG）的图形列表组成。每个 GRSEG 代表一个图形。在典型会话中，此目录称为 WORK.GRSEG，初学者用户无需了解其存在，直到有必要将图形保存到永久位置为止。

本附录介绍了重播存储在图形目录中的 GRSEG 输出的两种方法。您可以使用 ODS DOCUMENT 语句并提交新的 SAS/GRAPH 代码，也可以使用 DOCUMENT 过程的 IMPORT TO 语句直接从先前创建的图形目录中导入选定的图形。对于这两种方法，需要重申的是，图形本身并未存储在文档中。（本节也提到了例外情况。不论例外情况如何，就 SAS/GRAPH 输出而言，文档本身中仅存储一个引用标记。因此，在重播时，必须能够访问底层图形目录。

## 使用 SAS/GRAPH 代码将图形添加到文档

ODS DOCUMENT 语句的 CATALOG=graphics-catalog 选项指示 DOCUMENT 目标将其打开期间生成的所有图形输出复制到永久图形目录中。这相当于在每个图形过程中使用 GOUT=graphics_catalog 选项，但更方便。

要开始使用示例，您需要一个永久图形目录。程序 3A.1 创建一个简单的条形图，并将其存储在图形目录 sasuser.mygraph 中。

```
Program 3A.1: Adding SAS/GRAPH Output to a Document
options device=png
ods document name=sasuser.graphdoc(write) cat=sasuser.grstuff;
proc gchart data=sashelp.class;
   vbar age / discrete;
run;
quit;
ods document close;
proc document name=sasuser.graphdoc;
   list / levels=all;
run;
quit;
```

在文档打开期间，无需指定 NAME=。文档名称将默认为打开的文档的名称。

第一行指定图形将写入 PNG 文件 1。CAT= 选项 2 指定文档打开期间生成的所有图形将复制到图形目录 sasuser.grstuff 中。

文档的列表显示了图形的存在情况，如输出 3A.1 所示。如果您在同一会话中运行了其他 SAS/GRAPH 示例，则 GCHART 后面（但在 '#' 符号之前）的数字可能不同。这是一个指出只有 '#' 符号后面的数字是文档序列号的好时机。左侧的数字是图形名称的一部分。SAS/GRAPH 为对象命名的方式如下：如果在同一会话中运行多个 GCHART 过程，则生成的第一个对象名为 GCHART，然后是 GCHART1、GCHART2 等等。在以下内容中，我们正在使用的图形名为 GCHART1。您的输出将仅在单词 'GCHART' 后面的数字（或没有数字）方面有所不同。

| 列出的内容: \Sasuser.Graphics\ |
| 排序方式: Insertion |
| 层级数: 3 |

| 序号 | 路径 | 类型 |
| --- | --- | --- |
| 1 | \Gchart#1 | 目录 |
| 2 | \Gchart#1\GCHART1#1 | 图形 |

虽然输出类型为 'Graph'，但它不是自给自足的图形。也就是说，您只能在图形目录的帮助下重播它。程序 3A.2 显示，只要永久图形目录 sasuser.grstuff 仍然存在，文档就会在新的 SAS 会话中正确重播。

## 程序 3A.2：重播存储在图形目录中的图形

```
proc document name=sasuser.graphdoc;
replay gchart;
run;
ods output close;
quit;
```

输出 3A.2 显示了重播的图形。您也可以使用 GREPLAY 过程直接从目录重播 GRSEG。但是，一旦呈现为 GRSEG，除非重新运行原始分析，否则无法更改图形元素（如条形颜色或间距）的外观。这种练习不符合本书的精神。

## 输出 3A.2：重播存储在目录中的图形

![](img/5e72b5a251c4c39180ac865deb58499c_341_0.png)

虽然无法更改图形本身，但您可以为这些图形添加标题、副标题和后注，如第 7 章“自定义输出”中所述。要查看标题，您需要在 ODS <destination> 语句上使用 NOGTITLE 选项。您还可以使用第 6 章“管理文件夹”中的文件管理命令。本节的最后一个示例显示了带有一些注释的图形。对于宏变量 &objname 的值，请使用输出 3A.3 底行中显示的当前图形对象的名称。

## 程序 3A.3：向图形添加标题和注释

```
ods html file="replay_cat.html" nogtitle;
%let objname=gchart1;
proc document name=sasuser.graphdoc;
list / levels=all;
run;

dir gchart1;
odtitle &objname. "catalog graphics";
obstitle &objname. "appendix 3";
obstitle2 &objname. "another subtitle";
/* obannot also possible */
replay &objname.;
run;
quit;
ods html close;
```





图表及其添加的标题和副标题如输出 3A.3 所示。

## 输出 3A.3：使用 PROC DOCUMENT 替换的 SAS/GRAPH 对象

![](img/5e72b5a251c4c39180ac865deb58499c_342_0.png)

在文档仍然打开的情况下，可以更改或关闭活动图形目录。以下代码片段演示了如何执行此操作。

```
ods document catalog=sasuser.different; /* change the active catalog */
ods document catalog=_null_; /* turn off copying */
```

如果未提供目录选项，或将目录更改为 _NULL_，则所有图形输出都将复制到 WORK.GRSEG。尽管 DOCUMENT 目标仍照常保存输出，但 REPLAY 语句仅在当前会话中有效。

## 程序 3A.4：更改活动目录

```
ods html file='sasuser.catalog.html';
options device=png;
ods document name=sasuser.nullcat(write cat=sasuser.grstuff;
proc gchart data=sashelp.class;
vbar age / discrete;
run;
ods document cat=_null_; */
proc gplot data=sashelp.cars;
plot mpg_highway * mpg_city;
run;
quit;
ods document close;
proc document name=sasuser.nullcat;
list / levels=all;
run;
quit;
ods html close;
```

此示例中的重要行是标记的行。所有图形目录条目将不再复制到永久目录，因此 GPLOT 过程的输出将保存在 WORK.GRSEG 中，而不会保存到其他位置。重新启动系统后，您将无法重播 GPLOT 输出。

如果要在当前会话之外重播 SAS/GRAPH 输出，必须执行以下两项操作之一：

- 始终使用 CATALOG= 选项以确保图形复制到永久目录。
- 在 GOPTIONS 语句中使用下面列出的 DEVICE 类型之一。这将以表格格式在文档中存储图形，重播时不需要图形目录。这些是本节介绍中提到的例外情况。

```
goptions device=java|javaimg|activex|actximg
```

## 直接从目录导入图形

如果图形目录已存在，可以将其 GRSEG 导入到文档中。这能让您享受使用 DOCUMENT 过程所带来的输出管理的一些优势。例如，您还可以使用第 6 章“管理文件夹”中的语句在文档中移动图形，以创建最合适的图形、表格和文本顺序，从而最有效地传达您的想法。

要导入图形，请使用第 9 章“将数据导入文档”中介绍的 IMPORT TO 语句。本节展示了 GRSEG 选项的用法，该选项在该章中未讨论。

程序 3A.5 演示了如何从目录 sasuser.grstuff 将图表 gchart1 导入到文档中。

## 程序 3A.5：从图形目录导入图表到文档

```
proc document name=mylib.graphics_example;
   make report_folder; ①
   dir report_folder;

import grseg=sasuser.grstuff.gchart1 ② to agegraph; ③
run;

list / levels=all; ④
run;
quit;
```

无需将图形保存到其自己的文件夹中；这只是良好做法。当对象位于文件夹中时，它们更易于操作。标记为 ① 的 MAKE 语句创建一个文件夹来存储图形输出，DIR 语句使此目录成为当前目录。GRSEG 选项要求以图形目录中的图形段（GRSEG）作为其参数。这是通过三级目录项规范 sasuser.grstuff.gchart1 指定的。② 前两个段指定目录（sasuser.grstuff），最右侧段指定要导入的目录项（gchart1）。您可以导入任意数量的对象，但每个 IMPORT TO 语句只允许一个图形。该语句中的“TO”部分需要一个文档路径。图形将保存在名为 agegraph 的相对路径中，它是 graphics_folder 的子文件夹。③ LIST 语句生成顶级（由单个反斜杠表示）的列表，并使用所有级别，由 /LEVELS=ALL 选项 ④ 表示。最终文档如输出 3A.4 所示。未显示重播，因为输出将与输出 3A.3 相同。

## 输出 3A.4：带有导入图形段（GRSEG）的文档

## SAS 系统

| 列出的内容：\Mylib.Graphics_example\ | | |
|---|---|---|
| 排序方式：插入 | | |
| 级别数：全部 | | |
| Obs | 路径 | 类型 |
| 1 | \graphics_folder#1 | 目录 |
| 2 | \graphics_folder#1\agegraph#1 | 图形 |

在从图形目录导入 SAS/GRAPH 过程输出的两种方法中，都需要重申：图形本身并未存储在文档中。您必须在会话中定义目录（在此例中为 sasuser.grstuff），并加载文档中引用的 GRSEG，文档才能重播。

## 在交互模式下运行 DOCUMENT 过程

在交互式环境中运行时，您可能会发现只需提交一次 PROC DOCUMENT 语句，然后以交互模式运行其余示例会更容易。这意味着您不需要为本章或其余章节中的每个示例重新提交 PROC DOCUMENT 语句和 QUIT 语句。

程序 4A.1 演示了如何从 SAS 的窗口环境启动 DOCUMENT 过程。如果您在 UNIX 或 Linux 环境中运行 SAS，仍可在该环境的窗口管理器中访问类似的窗口环境。请参阅适用于您操作系统的 SAS 配套指南。

```
Program 4A.1: Starting the DOCUMENT Procedure Interactively
proc document name=mylib.quickstart;
```

结果是，窗口现在会通知您 DOCUMENT 过程正在等待您的命令。

## 显示 4A.1：PROC DOCUMENT 正在运行

![](img/5e72b5a251c4c39180ac865deb58499c_346_0.png)

没有 RUN 语句。显示 4A.1 表明系统现在正在等待进一步命令。

程序 4A.2 演示了在 DOCUMENT 过程运行时提交命令的工作方式。该程序由单个运行组组成。无需 PROC DOCUMENT 语句，因为它已经在运行。

```
Program 4A.2: Submit this only if the DOCUMENT Procedure Is already Running
ods html style=minimal file='program4A_2_listing.html';
list /details;
run;
ods html close;
```

程序 4A.3 演示了如何重播文档。该程序还显示，在 DOCUMENT 过程运行期间，您可以打开和关闭其他 ODS 目标。

```
Program 4A.3: Replay A Section of the Document
ods html file='program4A_3.html';
replay summaries;
run;
ods html close;
```

在 DOCUMENT 过程运行期间，您可以提交多个命令，每个命令将输出发送到可能不同的 ODS 目标。

虽然始终使用 RUN 语句非常重要，但在交互式环境中运行时，过程将处于侦听状态等待 RUN 语句。

最后，程序 4A.4 终止该过程。

## 程序 4A.4：以交互方式结束文档过程

```
quit;
```

退出过程后，您将在 SAS 日志中看到过程已运行的特征消息。当然，您的‘真实时间’会有所不同。

## 输出 4A.1：过程不再运行的指示

```
NOTE: PROCEDURE DOCUMENT used (Total process time):
          real time       16:39.05
          cpu time        6.27 seconds
```

在交互模式下运行 DOCUMENT 过程时，您可以继续向其发出命令，直到决定终止。无需为每组命令不断重复调用 DOCUMENT 过程、退出并重新调用的循环。

## 模板和样式

第 11 章展示了更改模板也会影响引用该模板的任何文档输出。演示程序的数据集以及第 11 章中使用的 defaultbigger 样式均包含在此处。

## defaultbigger 样式

```
prototype template;
define style defaultbigger;
parent=styles.htmlblue;
class fonts
"Fonts used in the default style" /
TitleFont2 = ("<sans-serif>, Helvetica, sans-serif",5,bold italic)
TitleFont = ("<sans-serif>, Helvetica, sans-serif",6,bold italic)
"StrongFont" = ("<sans-serif>, Helvetica, sans-serif",5,bold)
EmphasisFont = ("<sans-serif>, Helvetica, sans-serif",4,italic)
FixedEmphasisFont = ("<monospace>, Courier, monospace",3,italic)
FixedStrongFont = ("<monospace>, Courier, monospace",3,bold)
FixedHeadingFont = ("<monospace>, Courier, monospace",3)
BatchFixedFont = ("SAS Monospace",<monospace>, Courier, monospace",3)
FixedFont = ("<monospace>, Courier",3)
headingEmphasisFont = ("<sans-serif>, Helvetica,
sans-serif",5,bold italic)
headingFont = ("<sans-serif>, Helvetica,
sans-serif",5,bold)
docFont = ("<sans-serif>, Helvetica, sans-serif",5);
end;
run;
```



## 酸奶数据集

```sas
data yogurt;
attrib dt format=mmddyy10. informat=mmddyy.;
infile datalines;
input dt open close ;
datalines;
04/29/2012 18.447 18.07
04/22/2012 18.187 18.46
04/15/2012 17.472 17.615
04/08/2012 17.329 17.199
03/01/2012 18.083 17.42
03/25/2012 17.992 18.044
03/18/2012 17.888 17.654
03/11/2012 18.005 18.148
03/04/2012 17.758 17.836
02/26/2012 17.549 17.498
02/19/2012 17.397 17.397
02/12/2012 16.666 17.108
02/05/2012 16.458 16.666
01/29/2012 16.029 16.744
01/22/2012 16.003 16.25
01/15/2012 15.678 16.12
;
run;
```

## SAT 分数数据集

如文中所述，构建 work.sat_scores 的 DATA 步骤代码也可以通过在 SAS 支持网站上搜索“Sat Scores Data Set”在网上找到。本书付印时，该代码的 URL 为

http://support.sas.com/documentation/cdl/en/bases/58133/HTML/default/viewer.htm#a001372196

只需复制并粘贴文本以下载它。副本也可在作者的网页上找到，网址为

http://support.sas.com/publishing/authors/tuchman.html

```sas
data sat_scores;
input Test $ Gender $ Year SATScore @@;
datalines;
Verbal m 1972 531 Verbal f 1972 529
Verbal m 1973 523 Verbal f 1973 521
Verbal m 1974 524 Verbal f 1974 520
Verbal m 1975 515 Verbal f 1975 509
Verbal m 1976 511 Verbal f 1976 508
Verbal m 1977 509 Verbal f 1977 505
Verbal m 1978 511 Verbal f 1978 503
Verbal m 1979 509 Verbal f 1979 501
Verbal m 1980 506 Verbal f 1980 498
Verbal m 1981 508 Verbal f 1981 496
Verbal m 1982 509 Verbal f 1982 499
Verbal m 1983 508 Verbal f 1983 498
Verbal m 1984 511 Verbal f 1984 498
Verbal m 1985 515 Verbal f 1985 503
Verbal m 1986 514 Verbal f 1986 503
Verbal m 1987 515 Verbal f 1987 504
Verbal m 1987 512 Verbal f 1987 502
Verbal m 1988 512 Verbal f 1988 499
Verbal m 1989 510 Verbal f 1989 498
Verbal m 1990 505 Verbal f 1990 496
Verbal m 1991 503 Verbal f 1991 495
Verbal m 1992 504 Verbal f 1992 496
Verbal m 1993 504 Verbal f 1993 497
Verbal m 1994 501 Verbal f 1994 497
Verbal m 1995 505 Verbal f 1995 502
Verbal m 1996 507 Verbal f 1996 503
Verbal m 1997 507 Verbal f 1997 503
Verbal m 1998 509 Verbal f 1998 502
Math m 1972 525 Math f 1972 489
Math m 1973 525 Math f 1973 489
Math m 1974 524 Math f 1974 488
Math m 1975 518 Math f 1975 479
Math m 1976 520 Math f 1976 475
Math m 1977 520 Math f 1977 474
Math m 1978 517 Math f 1978 474
Math m 1979 516 Math f 1979 473
Math m 1980 515 Math f 1980 473
Math m 1981 516 Math f 1981 473
Math m 1982 516 Math f 1982 473
Math m 1983 516 Math f 1983 474
Math m 1984 518 Math f 1984 478
Math m 1985 522 Math f 1985 480
Math m 1986 524 Math f 1986 479
Math m 1987 523 Math f 1987 481
Math m 1988 521 Math f 1988 483
Math m 1989 523 Math f 1989 482
Math m 1990 521 Math f 1990 483
Math m 1991 520 Math f 1991 482
Math m 1992 521 Math f 1992 484
Math m 1993 524 Math f 1993 484
Math m 1994 523 Math f 1994 487
Math m 1995 525 Math f 1995 490
Math m 1996 527 Math f 1996 492
Math m 1997 530 Math f 1997 494
Math m 1998 531 Math f 1998 496
;
```

# 参考文献

Haworth, Lauren E., Cynthia L. Zender, and Michele M. Burlew. 2009. 输出传递系统：基础与进阶. Cary, NC: SAS Institute Inc.

Karp, Andrew H. 2007. “PROC DOCUMENT 初探.” SAS 全球论坛 2007 会议论文集. Cary, NC: SAS Institute Inc. 可于 http://www2.sas.com/proceedings/forum2007/224-2007.pdf 查阅.

Lawhorn, Bari. 2011. “让他们有目可睹：转换 PDF 文件的目录.” SAS 全球论坛 2011 会议论文集. Cary, NC: SAS Institute Inc. 可于 http://support.sas.com/resources/papers/proceedings11/252-2011.pdf 查阅.

SAS Institute Inc. 2012. SAS 9.3 函数和 CALL 子例程：参考. Cary, NC: SAS Institute Inc.

SAS Institute Inc. 2012. SAS 9.3 语言参考：概念. 第 2 版. Cary, NC: SAS Institute Inc. 可于 http://support.sas.com/documentation/cdl/en/lrcon/65287/PDF/default/lrcon.pdf 查阅

SAS Institute Inc. 2012. SAS 9.3 输出传递系统用户指南. 第 2 版. Cary, NC: SAS Institute Inc. 可于 http://support.sas.com/documentation/cdl/en/odsug/65308/PDF/default/odsug.pdf 查阅.

SAS Institute Inc. 2012. Base SAS 软件逐步编程. Cary, NC: SAS Institute Inc.

SAS Institute Inc. 2011. SAS 9.3 图形模板语言用户指南. Cary, NC: SAS Institute Inc.

SAS Institute Inc. 2009. “创建 Plants 数据集.” SAS 9.2 输出传递系统：用户指南. Cary, NC: SAS Institute Inc. 可于 http://support.sas.com/documentation/cdl/en/odsug/61723/HTML/default/viewer.htm#a002915 查阅

SAS Institute Inc. 2009. SAS 知识库样例 36505：“基于 BY 变量值组织输出：PROC DOCUMENT 或宏.” Cary, NC: SAS Institute Inc. 可于 http://support.sas.com/kb/36/505.html 查阅.

Smith, Kevin, D. 2007. “从零开始学输出传递系统 (ODS).” Cary, NC: SAS Institute Inc. 可于 http://support.sas.com/rnd/base/ods/scratch/index.html 查阅.

Zender, Cynthia L. 2005. “TABLE 模板和 DATA _NULL 的威力.” 第 30 届 SAS 用户组国际会议论文集. Cary, NC: SAS Institute Inc. 可于 http://www2.sas.com/proceedings/sugi30/088-30.pdf 查阅.

# 索引

- A
- absolute pathnames
- 绝对路径名
- about 47, 76, 104
- 关于 47, 76, 104
- DIR statement and 110
- DIR 语句和 110
- access modes
- 访问模式
- DOCUMENT procedure 51
- DOCUMENT 过程 51
- for templates 237
- 用于模板 237
- ODS DOCUMENT statement 15, 40-42
- ODS DOCUMENT 语句 15, 40-42
- ACTIVEFOOTN option, REPLAY statement (DOCUMENT) 83, 89, 161
- ACTIVEFOOTN 选项，REPLAY 语句 (DOCUMENT) 83, 89, 161
- ACTIVETITLE option, REPLAY statement (DOCUMENT)
- ACTIVETITLE 选项，REPLAY 语句 (DOCUMENT)
- about 83, 155
- 关于 83, 155
- changing titles with 158
- 使用它更改标题 158
- overriding titles with 89
- 使用它覆盖标题 89
- temporary titles and 167
- 临时标题和 167
- AFTER option, OBPAGE statement (DOCUMENT) 152
- AFTER 选项，OBPAGE 语句 (DOCUMENT) 152
- AFTER= option (positioning argument) 106
- AFTER= 选项（定位参数）106
- %alldocs macro 141-142
- %alldocs 宏 141-142
- AND logical operator 9
- AND 逻辑运算符 9
- annotations, adding 189
- 注释，添加 189
- arguments, positioning
- 参数，定位
- about 105-106
- 关于 105-106
- importing data sets 213
- 导入数据集 213
- sequence numbers and 106
- 序列号和 106
- attributes (template) 155, 236, 243-244
- 属性（模板）155, 236, 243-244
- automatic page breaks 244-246
- 自动分页 244-246

- B
- backing up documents 115-116
- 备份文档 115-116
- BASE.SQL template 247-251
- BASE.SQL 模板 247-251
- BEFORE= option (positioning argument) 106
- BEFORE= 选项（定位参数）106
- bookmarks (PDF) 227-228
- 书签 (PDF) 227-228
- BY-group variables
- BY 组变量
- building custom subtitles 163-164
- 构建自定义副标题 163-164
- BYGROUPS option and 65
- BYGROUPS 选项和 65
- listing documents as data sets 193
- 将文档列为数据集 193
- reordering output 95-96
- 重新排序输出 95-96
- replaying output using 9
- 使用它重播输出 9
- storing in alphabetical order 34
- 按字母顺序存储 34
- BY line 148, 163
- BY 行 148, 163
- BYGROUPS option, LIST statement (DOCUMENT)
- BYGROUPS 选项，LIST 语句 (DOCUMENT)
- about 52, 63-64
- 关于 52, 63-64
- BY-group variables and 65
- BY 组变量和 65
- LEVELS= option 64
- LEVELS= 选项 64
- output objects and 64-65
- 输出对象和 64-65
- troubleshooting no output 66-67
- 无输出故障排除 66-67
- BYLINE system option 164
- BYLINE 系统选项 164
- #BYLINE variable 164
- #BYLINE 变量 164
- #BYVAL variable 163-164
- #BYVAL 变量 163-164
- #BYVAR variable 163-164
- #BYVAR 变量 163-164
- C
- CALL EXECUTE routine 141, 227
- CALL EXECUTE 例程 141, 227
- caret (^) 110, 225
- 插入符号 (^) 110, 225
- CATALOG= option, ODS DOCUMENT statement 40
- CATALOG= 选项，ODS DOCUMENT 语句 40
- CATALOG procedure 98
- CATALOG 过程 98
- _CDATE_ special document variable 68
- _CDATE_ 特殊文档变量 68
- _CDATETIME_ special document variable 68
- _CDATETIME_ 特殊文档变量 68
- CELLSTYLE AS statement, TEMPLATE procedure 254
- CELLSTYLE AS 语句，TEMPLATE 过程 254
- CLOSE action, ODS DOCUMENT statement 4
- CLOSE 操作，ODS DOCUMENT 语句 4
- COLUMN statement, DEFINE TABLE statement (TEMPLATE) 243, 256
- COLUMN 语句，DEFINE TABLE 语句 (TEMPLATE) 243, 256
- concatenating pathnames 105
- 连接路径名 105
- conditions
- 条件
- selectively copying based on 119
- 基于它有选择地复制 119
- subsetting multiple 9
- 多个子集 9
- viewing documents based on 67-68
- 基于它查看文档 67-68
- contains (?) special document variable 9
- 包含 (?) 特殊文档变量 9
- context
- 上下文
- about 148
- 关于 148
- annotating 189
- 注释 189
- hard links changing 229
- 更改硬链接 229
- usage example 148-151
- 用法示例 148-151
- context reference chart 148-150
- 上下文参考图表 148-150
- COPY TO statement, DOCUMENT procedure
- COPY TO 语句，DOCUMENT 过程
- changing ORDER= option and 63
- 更改 ORDER= 选项和 63
- customizing order of output 109
- 自定义输出顺序 109
- GUI support 143
- GUI 支持 143
- LEVEL= option 123–124
- LEVEL= 选项 123–124
- managing folders with 115–124
- 使用它管理文件夹 115–124
- modifying PDF bookmarks using links 227–228
- 使用链接修改 PDF 书签 227–228
- positioning argument 105
- 定位参数 105
- WHERE= clause and 67, 106, 117–123
- WHERE= 子句和 67, 106, 117–123
- copying
- 复制
- folders and subfolders 115–118
- 文件夹和子文件夹 115–118
- output objects 121
- 输出对象 121
- selectively based on conditions 119
- 基于条件有选择地 119
- CROSSTAB output object
- CROSSTAB 输出对象
- about 12, 62, 64
- 关于 12, 62, 64
- in ODS documents 147
- 在 ODS 文档中 147
- CSSSTYLE= option, ODS HTML statement 2
- CSSSTYLE= 选项，ODS HTML 语句 2
- _CTIME_ special document variable 68
- _CTIME_ 特殊文档变量 68
- current directory 47, 130, 225
- 当前目录 47, 130, 225
- current document 15, 48, 120
- 当前文档 15, 48, 120
- current path 107–108, 120–121
- 当前路径 107–108, 120–121
- customizing output
- 自定义输出
- context and 148–151
- 上下文和 148–151
- customizing order of 109
- 自定义顺序 109
- document notes 167–174
- 文档注释 167–174
- example document 174–176
- 示例文档 174–176
- output objects in ODS documents 146–147
- ODS 文档中的输出对象 146–147
- with OBANOTE statement 165–167
- 使用 OBANOTE 语句 165–167
- with OBBNOTE statement 165–167
- 使用 OBBNOTE 语句 165–167
- with OBPAGE statement 151–155
- 使用 OBPAGE 语句 151–155
- with OBSFOOTN statement 161
- 使用 OBSFOOTN 语句 161
- with OBSTITLE statement 161–165
- 使用 OBSTITLE 语句 161–165
- with OBTITLE statement 156–161
- 使用 OBTITLE 语句 156–161
- D
- data
- 数据
- importing to documents 211–218
- 导入到文档 211–218
- preformatted 82
- 预格式化 82
- setting up 4
- 设置 4
- DATA= option, IMPORT statement 212
- DATA= 选项，IMPORT 语句 212
- data sets
- 数据集
- combining 178, 186–191
- 合并 178, 186–191
- converting ODS documents to 177–178, 192–197
- 将 ODS 文档转换为 177–178, 192–197




- 显示 193
- 文档列表为 193–194
- 导入 213–214
- SASEDOC 引擎和 197–209
- 将输出发送到 179–185
- DATASETS 过程 198, 201, 260
- 调试 WHERE= 子句 71–73
- DEFINE COLUMN 语句, TEMPLATE 过程 243
- DEFINE TABLE 语句, TEMPLATE 过程
  - COLUMN 语句 243, 256
  - NEWPAGE= 选项 246
- DELETE 选项, OBPAGE 语句 (DOCUMENT) 152
- DELETE 语句, DOCUMENT 过程
  - 关于 15, 129–132
  - 有条件地查看文档 67–68
  - GUI 支持 143
  - WHERE= 子句和 106
- 删除
  - 当前目录 130–132
  - 文档 15, 41–42
  - 模板 248–249
- DEST= 选项, REPLAY 语句 (DOCUMENT)
  - 关于 83, 86
  - 使用它定向输出 184–185
  - 以不同顺序重播 88
  - 重播到多个目标 87
- 目标
  - 另请参阅特定目标
- DETAILS 选项, LIST 语句 (DOCUMENT)
  - 关于 11, 52, 59–62
  - BY 组变量和 65
  - 在文档列表中识别模板 249
  - LEVELS= 选项和 62
  - 分页信息 151–152
  - SETLABELS 语句和 75
- DEVICE= 系统选项 200
- DIR 对象 62, 147
- DIR= 选项, ODS DOCUMENT 语句 36–40, 109

- DIR 语句, DOCUMENT 过程 110–111, 225
- 目录
  - 另请参阅文件夹
- DOC 语句, DOCUMENT 过程 关于 126–127
  - 浏览 ODS 文档集合 126–129
  - LIBRARY= 选项 127–128
  - 列出系统中所有文档 140–141
  - NAME= 选项 128–129
  - ODS DOCUMENT 语句和 104, 126
- DOC_SEQNO 数据集选项 205–208
- DOCUMENT 目标 关于 19
  - 创建文件夹示例 13
  - 确定输出存储位置 27
  - 导出到数据集 191
  - 项目存储的实现详细信息 28
  - 命名输出 24
  - ODS TRACE 语句 25–27
  - OUTPUT 目标和 183–185, 191
  - SELECT 和 EXCLUDE 列表 28–30
  - 与 ODS 一起 21–24
- 文档设施 关于 1–3
  - 从重塑数据构建图形 188
  - 更改标题和脚注 12–13
  - 创建文件夹 13–15
  - 删除和覆盖文档内容 15
  - 文件位置 3–4
  - 硬链接和 229
  - 管理输出 10–12
  - 没有 ODS 的 19–21
  - OUTPUT 目标和 178–179
  - 重播输出 5–7
  - 设置数据 4
  - 分段输出 8–10
- 文档注释
  - 关于 167
  - 使用 NOTE 语句添加 170–173
  - 使用 TEXT 语句添加 167–170
  - 注释 189
  - 插入 172–173
  - 与对象注释相比 173–174
  - 使用 LIST 语句查看 169

## DOCUMENT 过程

另请参阅 COPY TO 语句, DOCUMENT 过程
另请参阅 DELETE 语句, DOCUMENT 过程
另请参阅 LINK TO 语句, DOCUMENT 过程
另请参阅 LIST 语句, DOCUMENT 过程
另请参阅 MOVE TO 语句, DOCUMENT 过程
另请参阅 REPLAY 语句, DOCUMENT 过程

- 关于 1
- 访问模式 51
- CALL EXECUTE 例程和 194–197
- 检查文档组装 42–43
- DIR 语句 110–111, 225
- DOC 语句 104, 126–129, 140–141
- HIDE 语句 132–136, 143, 171–172
- IMPORT TO 语句 105
- 调用 47–50
- LABEL= 选项 48, 50
- MAKE 语句 13, 107–109, 143
- NAME= 选项 5–7, 48–49
- NOTE 语句 143, 170–173
- OBANOTE 语句 148, 165–167, 173
- OBBNOTE 语句 148, 165–167
- OBFOOTN 语句 12, 148, 161
- OBPAGE 语句 148, 151–155
- OBSFOOTN 语句 161
- OBSTITLE 语句 148, 161–165
- OBTEMPL 语句 242, 250–254
- OBTITLE 语句 12–13, 148, 156–161
- 路径名和 105, 213–214

## DOCUMENT 过程（续）

- 定位参数 105–106, 213
- QUIT 语句 5
- 读取文件 4–5
- RENAME TO 语句 112–115, 143, 233
- 作用 23–24
- RUN 语句和 5, 14
- 交互式运行 50–51
- 将输出发送到目标 5, 178
- 序列号和 55
- SETLABEL 语句 50, 75–79, 143, 214
- UNHIDE 语句 134–135
- 用法示例 68–74
- WHERE= 子句和 67–68, 143
- 文档
  - 另请参阅 ODS 文档
  - 不包含特殊文档变量 8

## E

- EDIT 语句, TEMPLATE 过程 246
- 引擎, SASEDOC
  - 另请参阅 SASEDOC 引擎
- EQUATION 输出对象
  - 关于 12, 62, 64
  - 在 ODS 文档中 147
- EXCLUDE 列表 28–30
- EXCLUDED 选项, ODS TRACE 语句 25
- 导出到数据集
  - 关于 177–178
  - DOCUMENT 目标和 191
  - OUTPUT 目标和 178–197
  - SASEDOC 引擎和 197–209

## F

- FIFO (先进先出) 194
- 文件
  - 识别位置 3–4
  - 导入 215–218
  - 读取 4–5
- 先进先出 (FIFO) 194
- FIRST 选项 (定位参数)
  - 关于 106
  - MAKE 语句 (DOCUMENT) 107–108
- FMTLIB 语句, FORMAT 过程 98
- 文件夹
  - 访问其中的输出 198–200
  - 将输出分配到特定 36–38
  - 将文档备份到 115–116
  - 复制其中的输出对象 121
  - 复制到子文件夹 117–118
  - 创建 13–15
  - 创建副本 120
  - 创建多个 38
  - 当前目录 47, 130, 225
  - 确定输出存储位置 27
  - 隐藏 133
  - 入站复制样式 115–116
  - 标签注意事项 78–79
  - 列出多个 59–60
  - 嵌套 35
  - 出站复制样式 115–116
  - 重命名 112–114
  - 重新排序其中的对象 124–126
  - 根级目录 47, 118–119
  - 序列号和 53–54
  - 在子文件夹中存储输出 118
  - WHERE= 子句和 106
- FOLLOW 选项, LIST 语句 (DOCUMENT) 222–223
- FOOTNOTE 语句 89, 159–160, 165
- 脚注
  - 注释 189
  - 更改 12–13
- FORMAT 过程
  - 关于 83
  - FMTLIB 语句 98
- 格式
  - 永久 98–100
  - 临时 96–100
- 格式目录 98
- FREQ 过程 5

## G

- GRAPH 输出对象
  - 关于 12, 62, 64
  - 在 ODS 文档中 146
  - 用法示例 35
- 图形模板语言 (GTL) 236
- 图形模板 236
- 图形用户界面 (GUI) 143
- 图形对象 200–202
- 图形, 重新呈现 203–204
- GRSEG= 选项, IMPORT 语句 212
- GTL (图形模板语言) 236
- GUI (图形用户界面) 143

## H

- 硬链接 228–233
- HARD 选项, LINK TO 语句 (DOCUMENT) 220, 230
- 井号 (#) 27
- 隐藏对象, 揭示 133
- HIDE 语句, DOCUMENT 过程
  - 132–136, 143, 171–172
- HTML 目标
  - 关于 19
  - 构建自定义副标题 163
  - 使用链接管理文档 224
  - 重播输出到 5–6, 87, 89

## I

- ID= 选项, ODS HTML 语句 89
- IMPORT 语句
  - 关于 212–213
  - DATA= 选项 212
  - GRSEG= 选项 212
  - TEXTFILE= 选项 212
- IMPORT TO 语句, DOCUMENT 过程 105
- 将数据导入文档
  - 关于 211–213
  - 导入数据集 213–214
  - 导入模板 218
- 导入文本文件 215–218
- 复制文件夹的入站样式 115–116
- 项目存储
  - 关于 4, 21–22
  - 实现详细信息 28

## L

- LABEL 选项, LINK TO 语句 (DOCUMENT) 225
- LABEL 选项, ODS TRACE 语句 25
- LABEL= 选项
  - DOCUMENT 过程 48, 50
  - ODS DOCUMENT 语句 37, 39–40
- _LABEL_ 特殊文档变量 68, 74–75
- _LABELPATH_ 特殊文档变量 8, 68, 74
- 标签
  - 添加到输出 189
  - 构建自定义 195–196
  - 文档和 76–77
  - 与标题相比 77–79
- LAST 选项 (定位参数) 106
- LEVELS= 选项, COPY TO 语句 (DOCUMENT) 123–124
- LEVELS= 选项, LIST 语句 (DOCUMENT)
  - 关于 11, 52, 56–60
  - BYGROUPS 选项和 64
  - 使用它复制 123–124
  - DETAILS 选项和 62
  - 排查无输出问题 66–67
  - 揭示隐藏对象 133
  - WHERE= 子句和 71–73
- LEVELS= 选项, MOVE TO 语句 (DOCUMENT) 123–124
- LEVELS= 选项, REPLAY 语句 (DOCUMENT)
  - 关于 83, 88
  - 使用它复制 123–124
  - 用法示例 136–140
- LIBNAME 语句 199
- LIBNAME.MEMNAME 格式 130
- LIBRARY= 选项, DOC 语句 (DOCUMENT) 127–128
- LINK 对象 62, 147
- LINK TO 语句, DOCUMENT 过程
  - 关于 115, 220–221
  - 图形用户界面和 143
  - HARD 选项 220, 230
  - LABEL 选项 225
  - 使用链接管理文档 224–226
  - 定位参数和 105
- 链接
  - 创建 220–221
  - 使用它进行文档管理 224–228
  - 硬 228–233
  - 修改 PDF 书签 227–228
  - 孤立 223–224
  - 重播 221–222
  - 软 220, 222, 228–232
- LIST 语句, DOCUMENT 过程
  - 另请参阅 DETAILS 选项, LIST 语句 (DOCUMENT)
  - 另请参阅 LEVELS= 选项, LIST 语句 (DOCUMENT)
  - 关于 51–52
  - BYGROUPS 选项 52, 63–67
  - FOLLOW 选项 222–223
  - HIDE 语句和 132–133
  - 调用 52–53
  - 标记输出 189
  - 管理输出示例 10
  - 使用链接修改 PDF 书签 227
  - 修改模板 256–258
  - ORDER= 选项 52, 62–63
  - OUTPUT 目标转换输出 192–197
  - 序列号 53–56
  - 查看文档内容 34–35
  - 使用它查看注释 169
  - WHERE= 子句和 67, 106
- 列表
  - 系统中所有文档 140–141
  - 可用文档 126–128
  - 多个文件夹 59–60
  - 模板 249–250
  - 临时文档 127





- LISTING 目标
  - 关于 19
  - 检查文档组装 42–43
  - ODS TRACE 语句和 25
  - LISTING 选项，ODS TRACE 语句 25
- 逻辑运算符 9
- 日志
  - 向日志添加文档 217–218
  - 捕获 216–217
  - 创建 215–216

## M
- MAKE 语句，DOCUMENT 过程
  - 关于 13, 107–109
  - FIRST 选项 107–108
  - GUI 支持 143
- 管理文件夹
  - 关于 104
  - 用于 ODS 文档 104–106, 143
  - 用法示例 136–142
  - WHERE= 子句在 106
  - 与 COPY TO 语句 115–124
  - 与 DELETE 语句 129–132
  - 与 DIR 语句 110–111
  - 与 DOC 语句 126–127
  - 与 HIDE 语句 132–136
  - 与 MAKE 语句 107–109
  - 与 MOVE TO 语句 124–126
  - 与 RENAME TO 语句 112–115
- 管理输出 10–12
- _MAX_ 特殊文档变量 68, 90
- _MDATE_ 特殊文档变量 68
- _MDATETIME_ 特殊文档变量 68
- _MIN_ 特殊文档变量 68, 90
- MOVE TO 语句，DOCUMENT 过程
  - 关于 5
  - 更改 ORDER= 选项和 63
  - 自定义输出顺序 109
  - LEVEL= 选项 123–124
  - 使用 MOVE TO 语句管理文件夹 124–126
  - 定位参数 105
  - WHERE= 子句和 67, 106
- _MTIME_ 特殊文档变量 68

## N
- NAME= 选项
  - DOC 语句 (DOCUMENT) 128–129
  - DOCUMENT 过程 5–7, 48–49
  - ODS DOCUMENT 语句 4, 32–36
- _NAME_ 特殊文档变量 68
- 命名 ODS 输出 24
- 嵌套文件夹 35
- NEWFILE= 选项，ODS HTML 语句 84
- NEWPAGE= 选项，DEFINE TABLE 语句 (TEMPLATE) 246
- NOBYLINE 系统选项 164
- NOOBS 系统选项 214
- NOT 逻辑运算符 9
- NOTE 对象 62, 147
- NOTE 语句，DOCUMENT 过程 143, 170–173
- 注释
  - 另请参阅 文档注释

## O
- OBANOTE 语句，DOCUMENT 过程
  - 关于 148, 165–167
  - 与文档注释相比 173
  - SHOW 选项 165
- OBBNOTE 语句，DOCUMENT 过程
  - 关于 148, 165–167
  - SHOW 选项 165
- OBFOOTN 语句，DOCUMENT 过程 12, 148, 161
- OBPAGE 语句，DOCUMENT 过程
  - 关于 151–154
  - AFTER 选项 152
  - DELETE 选项 152
  - 文档上下文 148
  - 忽略 155
- _OBS_ 特殊文档变量 68, 90, 245
- 排除观测值 8–9, 245
- OBSFOOTN 语句，DOCUMENT 过程 161
- OBSTITLE 语句，DOCUMENT 过程 148, 161–165
- OBTEMPL 语句，DOCUMENT 过程 242, 250–254
- OBTITLE 语句，DOCUMENT 过程
  - 关于 12–13, 156–161
  - 文档上下文 148
  - SHOW 选项 156, 159–160
- ODS (输出传递系统)
  - 关于 1
  - 与 DOCUMENT 目标 21–24
  - 无 Document Facility 19–21
- ODS _ALL_ CLOSE; 语句 85
- ODS 目标
  - 关于 4, 18–19
  - 检查文档组装 42–43
  - 发送输出到 20–21, 24
- ODS DOCUMENT 目标
  - 另请参阅 DOCUMENT 目标
- ODS Document Facility
  - 另请参阅 Document Facility
- ODS DOCUMENT 语句
  - 关于 31–32
  - 访问模式 15, 40–42
  - 访问选项在 40–42
  - CATALOG= 选项 40
  - CLOSE 操作 4
  - DIR= 选项 36–40, 109
  - DOC 语句和 104, 126
  - LABEL 选项 37, 39–40
  - NAME= 选项 4, 32–36
  - PATH= 选项 39
- ODS 文档
  - 关于 1–2
  - 向 ODS 文档添加输出 33–34
  - 为 ODS 文档中的对象分配自定义模板 258–261
  - 备份 115–116
  - 浏览 ODS 文档集合 126–129
  - 检查 ODS 文档组装 42–43
  - 从 ODS 文档合并数据集 186–191
  - 有条件地查看 67–68
  - 上下文示例 148
  - 转换为数据集 177–178, 192–197
  - 当前文档 15, 48, 120
  - 删除 15, 41–42
  - 向 ODS 文档导入数据 211–218
  - 标记 76–77
  - 链接和 224–228
  - 列出所有 140–141
  - 列出可用的 126–128
  - 列出内容 192–194
  - 为 ODS 文档管理文件夹 104–106, 143
  - 通过 GUI 管理 143
  - 打开 128–129
  - ODS 文档中的输出对象 146–147
  - 覆盖 15, 51
  - 预格式化数据和 82
  - 使用 ODS 文档的原因 24
  - 重新标记 50
  - 重命名 112
  - 重新排序 BY 分组的输出 96
  - 将输出重播到所有打开的目标 84–86
  - SAS 库和 211–212
  - 将输出保存到 ODS 文档 4–5
  - 序列号 27, 53–56
  - 特殊文档变量和 67–68, 74
  - 模板和 249–256
  - 更新 40–42
  - 将 ODS 文档视为库 201–202
  - WHERE= 子句和 117–123
  - 写入 40–42
- ODS EXCLUDE 语句 25, 29–30, 73–74
- ODS HTML 语句
  - CSSSTYLE= 选项 2
  - ID= 选项 89
  - NEWFILE= 选项 84
  - STYLE= 选项 84–85
  - 模板示例 251
- ODS 名称 (对象) 11, 73
- ODS NOPROCTITLE 语句 161
- ODS 输出
  - 另请参阅 输出
- ODS OUTPUT 语句
  - 关于 179
  - CLOSE 操作 192
  - 将文档转换为数据集 192–197
  - SASEDOC 引擎和 204
  - 用法示例 183–185
- ODS PATH 语句 238–239, 247
- ODS 路径
  - 关于 24, 38–40
  - 绝对路径名 47
  - 当前路径 107–108, 120–121
  - 确定重播的路径 92
  - ODS TRACE 语句比较 36
  - 序列号和 55
- ODS PROCTITLE 语句 161
- ODS SELECT 语句 29–30, 73–74
- ODS SHOW 命令 29
- ODS 样式 25
- ODS TEXT 语句 167–170
- ODS TRACE 语句
  - 关于 24–27
  - 确定模板名称 241, 254
  - 确定输出存储位置 27
  - EXCLUDED 选项 25
  - 标识路径 251
  - LABEL 选项 25
  - LISTING 选项 25
  - ODS 路径比较 36
  - ON 选项 36
  - ON 选项，ODS TRACE 语句 36
  - 打开文档 128–129
  - 操作系统 28
- OR 逻辑运算符 9
- ORDER= 选项，LIST 语句 (DOCUMENT) 52, 62–63
- 孤立链接 223–224
- 复制文件夹的外发样式 115–116
- 输出
  - 另请参阅 自定义输出
  - 另请参阅 重播输出
  - 使用 SASEDOC 引擎访问 198–200
  - 添加到文档 33–34
  - BYGROUPS 选项和 66–67
  - 确定输出存储位置 27
  - 管理 10–12
  - 重新排序 BY 分组的输出 95–96
  - 将输出保存到 ODS 文档 4–5
  - 发送到 DOCUMENT 目标 21–24
  - 发送到 ODS 目标 20–21, 24
  - 序列号在 27
  - 在顶级存储 32–35
  - 在子文件夹中存储 118
  - 子集化 8–10
  - 输出的两级层次结构 139–140
- 输出传递系统
  - 另请参阅 ODS (输出传递系统)
- 输出传递系统 (ODS)
  - 与 DOCUMENT 目标 21–24
  - 无 Document Facility 19–21
- OUTPUT 目标
  - 关于 19, 179
  - 从文档合并数据集 186
  - 转换 LIST 语句输出 192–197
  - DOCUMENT 目标和 183–185, 191
  - Document Facility 和 178–179
  - 列出系统中的所有文档 140–141
  - 重播到多个目标 87
  - 将输出发送到数据集 179–182
- 输出对象
  - 关于 11–12, 24, 62, 64
  - 在顶级 138–139
  - BYGROUPS 选项和 64–65
  - 复制 121
  - 硬链接到 229
  - 在 ODS 文档中 146–147
  - LEVELS= 选项和 147
  - 分页符和 151–154
  - 重命名 114–115
  - 重播行 91–95
  - 重播子集 90–95
  - 将注意力限制在 147
  - 模板和 241
  - 故障排除 66–67
  - WHERE= 子句和 106
- OVERALL 列表 29–30
- 覆盖模式 51
- 覆盖文档内容 15, 51

## P
- 分页符
  - 输出对象和 151–154
  - 删除自动 244–246
- PATH= 选项，ODS DOCUMENT 语句 39
- _PATH_ 特殊文档变量 68, 74
- PDF 目标
  - 关于 19
  - 构建自定义副标题 163
  - 使用链接管理文档 224
  - 使用链接修改书签 227–228
  - 将输出重播到 6–7, 87
- 句号 (.) 241
- 永久格式 98–100
- 定位参数
  - 关于 105–106
  - 导入数据集 213
  - 序列号和 106
- 预格式化数据 82
- PRINT 过程 199
- PRINTTO 过程 215

## Q
- 快速入门指南
  - 更改标题和脚注 12–13
  - 创建文件夹 13–15
  - 删除和覆盖文档内容 15
  - 文件位置 3–4
  - 管理输出 10–12
  - 重播输出 5–7
  - 设置数据 4
  - 子集化输出 8–10
- QUIT 语句，DOCUMENT 过程 5

## R
- 重新呈现图形 203–204
- 读取访问模式
  - DOCUMENT 过程 51
  - 用于模板 237
- 重新标记文档 50
- 相对路径名 76, 105
- RENAME TO 语句，DOCUMENT 过程 112–115, 143, 233
- 重命名
  - 文档 112
  - 文件夹 112–114
  - 输出对象 114–115
- 重新排序
  - BY 分组的输出 95–96
  - 目录中的对象 124–126
- REPLAY 语句，DOCUMENT 过程
  - 另请参阅 ACTIVETITLE 选项，REPLAY 语句 (DOCUMENT)
  - 关于 7, 81–83
  - ACTIVEFOOTN 选项 83, 89, 161
  - 从重塑数据构建图形 188
  - CATALOG= 选项，ODS DOCUMENT 语句和 40
  - 合并数据集 178
  - DEST= 选项 83, 86–88, 184–185
  - 扩展示例文件夹 150–151
  - GUI 支持 143
  - LEVELS= 选项 83, 88, 123–124, 136–140
  - 重新排序 BY 分组的输出 95–96
  - 将输出重播到所有打开的目标 84–86





- 使用临时格式重播输出 96–100
- 重播报告 14–15
- 重播输出对象的子集 90–95
- 将输出发送到 OUTPUT 目标 183–185, 191
- WHERE= 子句及 89–90, 106
- 重播链接 221–222
- 重播输出
  - 关于 5–7
  - 更改标题及 13
  - 确定重播路径 92
  - 按不同顺序 88
  - 重播报告 14–15
  - 输出对象的行 91–95
  - 表格的行 92–95
  - 到所有打开的目标 84–86
  - 到多个目标 87
  - WHERE= 子句及 89–90
  - 与输出对象的子集 90–95
  - 与临时格式 96–100
  - 不带序列号 55–56
- REPORT 输出对象
  - 关于 12, 62, 64
  - 在 ODS 文档中 147
- REPORT 过程 14
- %restore_list 宏 75
- 根级目录 47, 118–119
- RTF 目标 19
- RUN 组 51, 63, 85
- RUN 语句
  - DOCUMENT 过程及 5, 14
  - 重要性 192
  - REPLAY 语句及 85
  - RUN 组及 50–51, 85

## S
- SAS 项目存储
  - 另见 项目存储
- SAS 库，文档及 211–212
- SASEDOC 引擎
  - 关于 197–198
  - 访问输出目录 198–200
  - 应用 200–205
  - 序列号及 205–209
- SASHELP.TMPLMLST 模板 247
- SASUSER.TEMPLAT 模板 247, 249, 254
- 将输出保存到 ODS 文档 4–5
- SELECT 列表 28–30
- _SEQNO_ 特殊文档变量 68
- 序列号 27, 53–56
  - 定位参数及 106
  - SASEDOC 引擎及 205–209
- SETLABEL 语句，DOCUMENT 过程
  - 关于 50, 75–79, 214
  - 图形用户界面及 143
- SGPANEL 过程 188
- SHOW 选项
  - OBANOTE 语句 (DOCUMENT) 165
  - OBBNOTE 语句 (DOCUMENT) 165
  - OBTITLE 语句 (DOCUMENT) 156, 159–160
- 软链接 220, 222, 228–232
- 源 (链接) 220–221, 232–233
- SOURCE 语句，TEMPLATE 过程 241–242, 246, 251
- 特殊文档变量
  - 关于 74
  - 包含 9
  - 不包含 8
  - 子集输出对象 90
  - 下划线及 138
  - WHERE= 子句及 67–68
- SQL 过程 155
- STYLE= 选项，ODS HTML 语句 84–85
- 样式模板 235–236, 258
- 子集输出 8–10
- 符号链接 220–221

## T
- 目录 10–11, 137
- TABLE 输出对象
  - 关于 11–12, 62, 64
  - 在 ODS 文档中 146
  - 用法示例 35
  - 表模板 28, 235–236
- 表格
  - 之间的分页 244–246
  - 将图表打印为 202–203
  - 调用图形对象为 201–202
  - 重播行 92–95
  - 将图形对象保存为 201–202
  - 查看 214
- TAGSETS.EXCELXP 目标 85
- 目标 (链接) 220–221, 232–233
- 模板访问模式 237
- TEMPLATE 过程
  - 关于 168
  - CELLSTYLE AS 语句 254
  - DEFINE COLUMN 语句 243
  - DEFINE TABLE 语句 243, 246, 256
  - 删除模板 248–249
  - EDIT 语句 246
  - SOURCE 语句 241–242, 246, 251
  - 模板搜索路径 237–240, 247–248
- 模板存储
  - 关于 237
  - 定义 238–240
  - 组织 240
  - 从中删除模板 249
- 模板
  - 关于 236–237, 240–241
  - 支持的访问模式 237
  - 其他信息 243
  - 分配给文档中的对象 258–261
  - 中的列 243–244
  - 删除 248–249
  - 确定名称 241, 254
  - 图形 236
  - 在文档列表中标识 249–250
  - 导入 218
  - 修改 256–258
  - 修改定义 247–248
  - OBTEMPL 语句及 250–254
  - ODS 文档及 249–256
  - 输出对象及 241
  - 删除自动分页 244–246
  - 删除格式模板存储 249
  - 恢复参数 239–240
  - 样式 235–236, 258
  - 表格 233, 235–236
  - 撤销更改 248–249, 253–254
- 临时文档，列表 127
- 临时格式，使用重播输出 96–100
- 文本文件，导入 215–218
- TEXTFILE= 选项，IMPORT 语句 212
- %thin_list 宏 75
- TITLE 语句 89, 159–160, 165
- 标题
  - 空白 157–158
  - 构建自定义副标题 163–164
  - 更改 12–13
  - 与标签相比 77–79
- TYPE= 数据集选项 35
- _TYPE_ 特殊文档变量 68

## U
- 下划线 (_) 138
- UNHIDE 语句，DOCUMENT 过程 134–135
- 更新访问模式
  - DOCUMENT 过程 51
  - 用于模板 237
  - ODS DOCUMENT 语句 15, 40–42
  - 在其中重新运行代码 114
- 更新文档 40–42

## W
- WHERE= 子句
  - 常见错误 117–123
  - 调试 71–73
  - GUI 支持 143
  - 在管理文件夹中 106
  - ODS 名称及 73
  - 重播输出及 89–90, 106
  - 特殊文档变量及 90
  - 指定目录与 47
  - 子集输出 8–9, 67–68
  - 用法示例 70–73
- WORK 库 127–128
- 写入访问模式
  - DOCUMENT 过程 51
  - 用于模板 237
  - ODS DOCUMENT 语句 15, 40–41
  - 写入文档 40–42

## Symbols
- _ (下划线) 138
- . (句点) 241
- # (井号) 27
- ^ (插入符号) 110, 225
- !? (不包含) 特殊文档变量 8
- ? (包含) 特殊文档变量 9

## 使用 SAS 图书加速您的 SAS® 知识。

![](img/5e72b5a251c4c39180ac865deb58499c_377_0.png)

访问 SAS Press 作者页面，了解我们的作者及其图书，下载免费章节，获取示例代码和数据，等等。

浏览我们的完整目录，找到最适合您的其他图书。

订阅我们的月度电子通讯，获取有关新图书、文档和技巧的最新信息——直接发送到您的邮箱。

浏览和搜索按发行版本和产品分类的免费 SAS 文档。

电子邮件：sasbook@sas.com

致电：800-727-3228

![](img/5e72b5a251c4c39180ac865deb58499c_378_0.png)

洞察力量。

