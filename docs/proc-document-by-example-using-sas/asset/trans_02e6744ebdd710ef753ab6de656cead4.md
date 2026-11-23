

## 定义您自己的模板存储

## 模板存储组织

## 探索模板系统

## 示例：删除自动分页

## 修改模板定义

## 撤销模板更改

## 模板与文档

## 在文档列表中识别模板

## OBTEMPL 语句

## 文档保存引用，而非实际模板

## 修改 DOCUMENT 过程的模板

## 样式

## 将自定义模板分配给文档中的对象

## 自定义模板

## 使用的数据集

## 摘要

## 附录

## 参考文献

## 索引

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

