# 看我做什么：演示式编程








![](img/51caaf34f55bf35295cd6b52b928f8ff_0_0.png)



# 献给我的父母


# 前言

## Alan Kay

我不知道谁最先将计算机编程与使用工具类比起来，但这一想法在 Jack Licklider 关于“人机共生”的思想中肯定是隐含的，当时他正在早期六十年代建立 ARPA IPTO 研究项目。1962 年，Ivan Sutherland 的 Sketchpad 成为至今交互计算应该是什么样子的典范——包括让最终用户能够重塑工具。

编程应该被设计成在隐喻上像写作一样，这一想法更难追溯，但你可以在 Cliff Shaw 的 JOSS 中看到它，来自同一早期时期。除了是第一种真正的“最终用户”语言，也是第一次尝试真正“用户友好”的界面之外，它还包括一种特殊的终端设计，改编自高质量的 IBM 电动打字机，在钻孔的折叠 8½ × 11 纸上以大小写印刷两种颜色，使输出成为个人笔记本的直接延伸。

模糊的术语“计算机素养”也在六十年代出现，在其最强烈的意义上，它反映了这样一种信念：计算机将更像书而不是瑞士军刀。能够在其中“阅读”和“书写”将像古腾堡之后阅读和写作变得普遍必要一样普遍必要。Dynabook 思想是这一时期的主要焦点，作为计算机将要转变成的那种东西，受工程可能性和社会必要性的驱动。

与阅读的类比最容易理解。如果“阅读”是能够理解和使用以手势形式表示的消息的技能，而该介质的惯例在作者和读者之间高度一致，那么计算机上阅读的等价物将需要发明一种用户界面语言，能够普遍地框架成千上万作者的作品，他们的兴趣将远远超出界面设计师的范围。另一方面，“书写”要求最终用户以某种方式构建他们一直在阅读的同类事物——这是一项更困难的技能。

起初，这与设计编程语言如此类似，以至于许多“交互”界面被设计出来——一些试图改进 JOSS 的对话方案，而另一些则试图构建人工智能代理，能够将建议转化为广义化的动作。McCarthy 的“咨询者”想法对每个人的想法都有巨大影响。“通过示例编程”的概念出现了——也许最早的是 Teitelman 的 PILOT 系统，他在其中试图构建一个咨询系统（使用模式匹配生产系统），能够重演 MIT 的早期人工智能论文。

Wally Feurzeig 和 Seymour Papert 对计算机“阅读”和“书写”的地位有不同的看法，就像书籍的阅读和写作一样，它不仅仅是关于获取和传递信息，而是做这些事情的行为本身扩展了一个人的视野，并增加了思考世界的新方式。换句话说，编程可能对人有益，因此应该投入一些精力来设计对儿童和成人都有教育益处的系统。

这些想法与我强烈共鸣，部分原因是我音乐、生物学和数学的背景。随时间协调的计算机过程超越了开普勒的“天体之乐”，进入“形而上学之乐”。一个非常相似的隐喻是细胞和发育生物学，它远远超越了 19 世纪科学的经典牛顿主义，进入一个更加复杂且本质上非线性的系统组织。拥有一个可以在这个新复杂性水平上阅读和书写的媒介——一个许多



"gotchas" of our civilization and science reside—seemed tremendously important. And still does.

Many such considerations eventually led to the realization that “it wasn’t a language, but an environment”, and this led directly in the early seventies to the overlapping window and pointing interface coextensive with objects that could send messages to each other and thus model any dynamic system. But the “writing” problem still remained—in part, because it was not even clear what the writing problem was.

The interface design was strongly influenced by the multiple mentality ideas of Jerome Bruner, in which the “middle” mentality, the iconic one, was the bridge between infancy and adolescence. Inspired by a few early examples—such as Paul Rovner’s AMBIT-G—we decided to concentrate our research on iconic programming. Still not knowing what it meant, we dealt with it in the traditional manner for handling very difficult problems. Namely, give them to graduate students and tell them they are easy.

The first of these was Dave Smith, and his PYGMALION became the new exemplar for what iconic programming by example might mean. A host of others from our group followed—including Alan Borning’s Thinglab, Laura Gould and Bill Finzer’s Programming By Rehearsal, Dan Halbert’s SmallStar, and Dan Ingalls’ Ariel (a later version was called FABRIK). By this time a community had formed with Henry Lieberman’s TINKER taking an important new path.

Today, we have windowed interfaces everywhere, and even a number of iconic object-construction kits. We have macro capture systems of every kind, and scripting languages. But we don’t have “end-user programming”. Nor do we have “programming by example”.

One of the problems is range. By this I mean that when we teach children English, it is not our intent to teach them a pidgin language, but to gradually reveal the whole thing: the language that Jefferson and Russell wrote in, and with a few style shifts, the language Shakespeare wrote in. In other words we want learners of English not just to be able to accomplish simple vocational goals, but to be able to aspire to the full range of expression the language makes possible. In computer terms, the range of aspiration should extend at least to the kinds of applications purchased from professionals. By comparison, systems like HyperCard offer no more than a piggin version of what is possible on the Macintosh. It doesn't qualify by my standards.

Programming by example adds yet another burden to that of end-user programming. The user's intent as expressed in examples is to be divined by the system and turned into a useful generality. Humans have a very large range of intents, and extreme context restrictions have to be invoked to recognize any but the simplest—note that the windows and other devices of the overlapping window interface serve to restrict context while giving the user the illusion of freedom. Many of the most useful PbyE systems use the highly restricted windowing environment to great advantage.

At some point we can expect to see large complex models of human common sense and goal structures—as predicted by McCarthy long ago and slowly being realized by Doug Lenat's CYC system—getting coupled to user interfaces whose goal it is to produce in the user a style of action that will permit most goals to be recognized and automatically completed. Whether this can actually be done without requiring the user to tell the system what the goal is remains to be seen. Humans are not all that great at recognizing and understanding each other's goals, but perhaps our ego-centeredness can be left out of the artificial system.

In any case, I think the most important issues regarding end-user programming and its subranch of programming by example are pedagogical and ethical. There is no question that a human with a goal wants to have the sub-goals ready made and at hand. One shouldn't have to learn about Carnot cycles of internal combustion engines—or even just hand cranking it—in order to drive an automobile. And agents that can be told goals and can go off and solve them have been valuable and sought after for as long as humanity has endured.

On the other hand, it takes a very special value system for children and adults to be able to exist as learning creatures—indeed as humans at all—in the presence of an environment that does all for them. 20th century humans that don't understand the hows and whys of their technologies are not in a position to make judgments and shape futures. At some point it is necessary to understand something about thermodynamics and waiting until then to try to learn it doesn't work. Nature's rule is "use it or lose it"—most social systems that have incorporated intelligent slaves or amanuenses have "lost it". In fact most never gained it to lose. In a technopoly in which we can make just about anything we desire, and almost everything we do can be replaced with vicarious experience, we have to decide to do the activities that make us into actualized humans. We have to decide to exercise, to not eat too much fat and sugar, to learn, to read, to explore, to experiment, to make, to love, to think. In short, to exist.

Difficulties are annoying and we like to remove them. But we have to be careful to only remove the gratuitous ones. As for the others—those whose surmounting makes us grow stronger in mind and body—we have to decide to leave those in and face them.

# Preface

This book grew out of a workshop on Programming by Demonstration that was held at Apple Computer in March, 1992. The workshop was an opportunity for current researchers to discuss their work with the pioneers in the field. David Smith demonstrated a HyperCard simulation of his Pygmalion system, which was the first system for programming by demonstration and the inspiration for the work that has followed. Henry Lieberman ported his classic Tinker system to the Macintosh so that he could give a live demonstration at the workshop. This was followed by classic videos of the early systems, live demonstrations of the newer systems, and open discussion on topics in the field.

The participants found the workshop to be very rewarding, largely because it had always been difficult to access the relevant papers, articles, books, and videotapes describing these systems. Given the recent widespread interest in end user programming, we felt that a larger audience could benefit from this material, so we decided to republish it in a book. From that original plan, a rather different book has resulted. Instead of simply republishing their original articles, most of the authors have either written completely new chapters or have updated and extended their articles.

Furthermore, we have included two additional sections in the book: Section II discusses particular aspects of programming by demonstration in greater detail, and Section III provides broader perspectives on the field.

The Appendices are particularly valuable: in addition to a chronology and a glossary, there is an extensive test suite which lists a wide variety of specific tasks that researchers feel are amenable to programming by demonstration. In addition to demonstrating the potential of PBD, this test suite can also serve as a standard for measuring the capabilities of a given system.

The March event was called the "Programming by Example Workshop". Several of the participants observed that first-time hearers were more likely to understand what this field was all about when it was termed "Programming by Demonstration", and we have therefore all modernized our vocabulary.

This book is not only intended for individuals who are actively working in the field of programming by demonstration. We have aimed to make this material accessible and interesting to a larger audience: students and researchers with an interest in end user programming, and individuals interested in user interface design and agent-based systems. It is not a book about machine learning or artificial intelligence. Rather, the focus is on ways to create the appropriate human-computer interaction so that end users can gain more control of their personal computers.

I would like to thank the External Research Group at Apple Computer for their generous support of the workshop, and Mark Miller and Rick LeFaivre of the Advanced Technology Group at Apple Computer for their continued and enthusiastic support of this book. I would also like to thank Yin Yin Wong for her help in designing the layout for this book. Finally, I would like to thank CE Software for their QuicKeys program, which allowed me to automate many of the dreary tasks involved in editing 30 chapters.

Allen Cypher




# 观看我的操作

# 简介：将编程带给最终用户

艾伦·赛弗

编程演示的动机简单而有说服力；如果用户知道如何在计算机上执行一项任务，那应该足以创建一个执行该任务的程序。不应该有必要学习像 C 或 BASIC 这样的编程语言。相反，用户应该能够指示计算机“观看我的操作”，计算机应该创建与用户操作相对应的程序。本书探讨了在尝试使这一想法变得实用时出现的各种问题。本书的第一部分描述了 18 个编程演示的计算机实现，第二部分从更一般的角度讨论了编程演示（PBD）的问题和机遇。

编程演示的第一个系统是 David C. Smith 的 PYGMALION，编写于 1975 年，但直到最近大量个人计算机“最终用户”出现，这种方法才开始引起广泛关注。在 20 世纪 60 年代，计算机用户要么自己是程序员，要么有为他们专门编写程序的程序员。这意味着用户拥有自己的自定义应用程序——专门为其任务设计的程序。大型保险公司有自己的自定义会计程序，大型企业有自定义库存程序。

随着个人计算机的出现，这一切都改变了。现在，当地的干洗店使用个人计算机配合 SalesPoint 处理销售，配合 MacDraw 制作广告。父母在家里使用个人计算机配合 Quicken 管理财务，他们的孩子则在 Word 中写文章。人们不再使用附近程序员为非常特定的任务开发的自定义应用程序，而是使用由遥远、陌生且无法联系的程序员开发的通用应用程序来处理类似于他们自己的任务。

当代计算机用户是“最终用户”，这意味着他们处于计算机编程过程的末端，与程序员相距甚远。他们使用的程序并非针对他们的特定需求而编写。创建 Quicken 的程序员不知道你周末在第二份工作上班，也不知道你为家庭开支单独记账。创建 Word 的程序员不知道你的英语老师要求在参考书目中给书名下划线。因此，最终用户必须将他们的活动映射到通用应用程序的功能中。这种映射过程不可避免地会涉及繁琐的步骤，如果最终用户就是创建该应用程序的程序员，这些步骤本可以被自动化。

每隔一周左右，我会在 Dollars and Sense（一款家庭会计程序）中记录我最新的信用卡消费。在输入任何消费之前，我必须执行以下操作：我从菜单中选择“编辑事务”命令。一个对话框要求我提供资金账户和日期范围。我在大约 20 个账户的列表中滚动以找到“MasterCard”。然后我输入当月的第一天作为“从”日期。如果这个程序是专门为我编写的，它会有一个标记为“添加 MasterCard 消费”的按钮，可以执行所有这些步骤。但由于这是一个面向数千名有不同会计需求的人的通用程序，“添加 MasterCard 消费”按钮就没有意义。因此，我不得不执行一整套动作序列，而不是只执行一个动作，因为我正在使用通用程序来执行特定任务。

![](img/51caaf34f55bf35295cd6b52b928f8ff_25_0.png)

图 1. MacWrite II 的“首选项”对话框。

# 最终用户编程

这使得个人计算机用户处于一种讽刺的境地。计算机擅长执行重复性活动是不言而喻的。那么，为什么是我们在执行所有的重复工作，而不是计算机呢？需要能够让最终用户创建他们自己的自定义命令的解决方案。实现这一目标的各种技术统称为“最终用户编程”。请注意，这些技术不必是编程本身；相反，它们需要实现目前只能通过编程才能实现的效果。最终用户编程的当前方法可以大致分为四类：首选项、脚本语言、宏录制器和编程演示。

首选项（见图 1）是应用程序设计师提供的预定义替代方案，以适应几种不同类型用户的不同需求。通过选择作为首选项提供的预定义替代方案之一，用户可以让应用程序以最适合其工作方式的方式响应。首选项必然仅限于应用程序设计师能够预见的情况，它们无法适应单个用户高度独特的需求。例如，永远不会有一个首选项选项来“在每月 1 日向所有加州客户发送发票，在 15 日向所有其他客户发送发票”。首选项的另一个局限是，在某个时候，如果选项过多，任何提供所有可想象选项的系统最终都会有数百个条目的选项表，用户很难找到并选择他们想要的选项。

由于首选项仅提供固定的替代方案，它们不够通用，不足以被视为一种编程形式。

## 脚本语言

脚本语言（见图 2）目前是最终用户编程的一种流行方法。脚本语言是一种小型、简单的编程语言，其词汇专门针对特定应用领域的对象和操作进行定制。希望这种语言对最终用户来说不会太难学习。脚本语言确实比标准的通用编程语言不那么令人生畏。例如，在 HyperCard 应用程序中，消息框位置的脚本语言描述是“the location of the message box”，而 Pascal 中的相应描述是“GlobalToLocal(messageWindow^.portBits.bounds.topLeft)”。

然而，许多标准编程困难依然存在。要让框消失，你必须使用命令 Hide the message box。如果你写 Close the message box，你会得到错误消息“Can’t close that window”。你可以写 Hide the message box 或 Hide “the message box”，但不能写 Hide the “message box”。当然，对于所有这些命令，你必须知道这个对象碰巧被称为“message box”。

图 2. HyperCard 脚本。

```
on JumpToStack
put the name of this stack into NameOfStack
go to card 1 of stack Home
doMenu “New Button”
set the style of button “New Button” to roundRect
put “on mouseUp” & return into jumpScript
put “go to ” & NameOfStack & return after jumpScript
put “end mouseUp” after jumpScript
set the script of button “New Button” to jumpScript
set the name of button “New Button” to “Go To ” & NameOfStack
choose browse tool
end JumpToStack
```

总之，脚本的基本缺陷在于它仍然是编程。也就是说，1）用户必须学习该语言的晦涩语法和词汇惯例，2）他们必须学习变量、循环和条件等标准计算机科学概念。对于相当数量的当代计算机用户，无论他们是历史系学生、房地产经纪人还是店主，学习脚本语言的门槛都太高了。

## 宏录制器

宏录制器（见图 3）为用户提供了一种记录其操作的方式。这些录制器是“观看我的操作”的基本实现。用户发出“开始录制”命令，执行一系列操作，然后发出“停止录制”命令。用户的所有操作都保存为一个序列，用户随后可以调用“重做”命令来重放整个序列。许多电子表格程序和电信程序都有内置的宏录制器。例如，电子表格用户可以自动化选择 A1 到 A15 单元格并将其复制到 E20 到 E34 单元格。电信用户可以自动化拨号上网服务、输入登录名和密码以及选择特定公告板的序列。还有一些系统范围的宏录制器。KeyWatch，在 IBM PC 上，可以检测并自动化重复的按键序列。QuickKeys，在 Macintosh 上，可以自动化鼠标选择、鼠标拖动、菜单选择和按键的序列。例如，通过记录将图标“November Advertisement”拖动到“BackUp”磁盘图标的操作，用户可以自动化制作此文档备份副本的过程。

宏录制器的主要缺陷在于它们过于机械。它们重放一系列按键和鼠标单击，而大多数重复性活动在相当高的抽象层面上是重复的。用户可能并不想选择 A1 到 A15 单元格，而是想选择本月的员工销售，如果部门有新员工加入，这些销售可能现在占据 A1 到 A16 单元格。登录上网服务后，用户可能想下载所有与湾区餐馆相关的新消息。但完成此下载所需的具体操作会随着公告板内容的日复一日变化而变化。最后，如图 4 所示，当用户记录从屏幕位置 (161, 90) 拖动到屏幕位置 (209, 201) 的命令来备份文档“May Advertisement”时，重放该精确操作可能会将文档“Phone Numbers”移动到“Price List”文件夹中，因为屏幕上的窗口和图标现在位于不同的位置。

![](img/51caaf34f55bf35295cd6b52b928f8ff_27_0.png)

图 3. 一个记录的 QuickKeys 宏，用于为 Word 文档添加页码。该宏由一个菜单选择和三次鼠标单击组成。执行“打印预览...”菜单命令会显示文档打印时的样子。第一次单击选择“页码”工具。第二次单击将页码放置在页面上的所需位置。第三次单击位于“关闭”按钮上，移除“打印预览”显示。




图 4. 重放宏可能会产生意外结果。

![](img/51caaf34f55bf35295cd6b52b928f8ff_28_0.png)

# 演示式编程

（参见图 5）是宏记录器背后思想的阐述。再次，用户指示系统“观察我所做的”，但使用演示式编程时，系统会从记录的操作中创建通用程序。与其选择 A1 到 A15 单元格，不如说，通用程序可以选择“总计”行之前的所有行。与其下载消息 1、4 和 7，不如说，通用程序可以下载所有标记为“未读”的消息。与其从一个屏幕位置拖动到另一个位置，不如说，通用程序可以复制本月的广告文档，无论其图标位于屏幕的哪个位置。

此外，通用程序可以包含迭代循环和条件分支。可以演示如何将旧地址簿中的一个地址转移到新地址簿，并让演示式编程系统转移地址簿中的所有地址。PBD 系统可以创建一个仅转移州为“CA”或“California”的地址卡片的程序。

![](img/51caaf34f55bf35295cd6b52b928f8ff_29_0.png)

图 5. Metamouse 协助用户重新定位行。

演示式编程相对于传统编程的最大优势在于，它是“用户界面中的编程”——这是 Dan Halbert 创造的术语。传统编程要求程序员将屏幕上移动对象的可视表示映射为这些操作的完全不同的文本表示。通过“用户界面中的编程”，用户只需执行操作即可引用该操作，而这是他们已经知道如何做的事情。他们在执行操作的同一环境中进行编程。使用传统编程时，他们必须学习一种第二种抽象的、技术性的和陌生的引用对象和操作的方式。

## 用户想要编程什么？

演示式编程可能满足广泛的用户编程需求。最简单的活动类型涉及对应用程序进行小的更改，以便更贴合个人需求。这些更改可能被称为微调，它们通常对应于应用程序设计师未曾预见的偏好设置。

例如，每当我在邮件程序中打开一个“包”时，程序会显示一个对话框，询问我是否要删除该包（参见图 6）。我总是想删除它，但每次都必须点击“是”。我希望我的邮件程序在不询问的情况下删除包。由于设计师没有远见包含“始终删除包？”偏好设置，我只能忍受这个烦人的功能。我希望能够记录在“删除包？”对话框中点击“是”的操作，并在对话框出现时自动运行此程序。这几乎和根本不被询问一样好。宏记录器可以记录点击“是”的操作，但无法在特定对话框出现时自动调用宏。

![](img/51caaf34f55bf35295cd6b52b928f8ff_29_1.png)

图 6. 一个长期存在的对话框。

![](img/51caaf34f55bf35295cd6b52b928f8ff_30_0.png)

图 7. 包含文本框的图形的一小部分。所有包含文本的框都需要重塑。

演示式编程最大的潜在用途可能是自动化重复性活动。用户通常需要执行迭代活动，例如在列表中间插入新条目时重新编号长列表，他们还需要执行周期性活动，例如备份最近更改的文件。一位平面设计师向我展示了一个需要自动化的任务的好例子。这位设计师负责一本大型计算机参考书，她最近决定为书中的图形使用不同的字体（参见图 7）。新字体稍大一些，因此标签——周围有框的单词——不再适合它们的框。设计师不得不重塑书中 120 多个图形中所有框的形状。她会更愿意通过演示如何重塑几个标签来创建一个程序，然后使用该程序自动重塑其余标签。

演示式编程的第三个潜在用途是构建小型应用程序。有时用户的需求足够独特，以至于商业可用的应用程序不合适。HyperCard 在满足其中一些需求方面取得了成功，但它要求用户知道如何编写程序。我认识一位程序员，他想要一个地址簿，可以为每个人保存多个地址和电话号码——例如工作地址和家庭地址。他使用 HyperCard 创建了自己的自定义地址簿（参见图 8）。如果 PBD 允许非程序员创建这样的自定义应用程序，那将太棒了。

## 什么使 PBD 变得困难？

本书致力于利用用户知道如何自己执行任务这一事实。这种能力在创建执行这些任务的程序时应该非常有帮助。但程序的内容不仅仅是记录所见。用户正在悄无声息地、不易察觉地做出决策。他们正在用眼睛搜索。他们正在阅读和理解自然语言。他们正在根据自己的目标解释界面。

![](img/51caaf34f55bf35295cd6b52b928f8ff_31_0.png)

图 8. 自定义地址簿。

## 推断意图

演示式编程面临的主要挑战是如何推断用户的意图。为了将记录的操作转换为执行该操作的程序，系统需要确定用户执行该操作的意图。当将来执行程序时，上下文会有些不同，有必要在新上下文中执行与记录操作等效的操作。Dan Halbert 将推断用户在选择特定对象时意图的过程描述为创建“数据描述”。

当用户在图 9 的邮件消息中选择“Re: meeting next week”时，用户的意图可能是：1）选择消息的主题，2）选择主题的前四个单词，3）选择第三行除第一个单词外的所有内容，4）选择任何以 Re: 开头的主题，5）选择所有与下周会议相关的主题，等等。

如果这段文本是在文字处理器中编写的备忘录，应用程序将没有关于备忘录的特殊知识。当用户选择“Re: meeting next week”时，没有迹象表明前面的单词（未被选中或以任何方式引用）对于推断选择背后的意图很重要。文字处理器不会知道 Subject: 是备忘录的重要组成部分，或者 Re: 表示回复之前备忘录的备忘录。选择

图 9. 在选择中推断意图

致：cypher
发件人：wilson
主题：Re: meeting next week
日期：1992年3月4日

阿伦 -

我下周都会出差。我们可以改期到 17 号或 18 号吗？

-比尔

很可能会被解释为“第 3 行的第 2 个到最后一个单词”，或者甚至是“字符 34 到 54”。

鉴于用户操作记录中信息匮乏，PBD 系统如何获取进行正确概括所需的额外信息？本书中描述的系统将为这个问题提供各种解决方案。例如，SmallStar 让用户从固定备选列表中选择，Eager 比较多个示例，Turvy 让用户指向相关信息，Peridot 要求用户验证其解释。

除了推断数据描述之外，PBD 系统必须进行的另一种主要推断是关于控制流的，因为重复性活动通常包含必须以不同方式处理的特殊情况。这给 PBD 系统带来了两个复杂问题。首先，单次记录只能显示多个操作路径中的一种，因此分支控制流必然要求用户多次重复该活动。其次，用户在决定执行哪个分支时所经历的过程几乎总是隐藏的心理过程，很难获取关于该决策是如何做出的信息。

本书中描述的系统为控制流问题提供了各种解决方案。例如，Tinker 让用户编写编程语言表达式以确定要遵循的路径，Metamouse 从多个示例中自动推断分支。




这本书的作者致力于赋能最终用户。这里描述的所有系统都从以用户为中心的角度来处理 PBD。指导他们工作的共同论点是，PBD 系统的成功在很大程度上取决于与系统交互的用户体验，而非用于创建用户程序的归纳算法。我希望接下来章节中提出的想法能让你感到发人深省且启发性强。

# 系统

本节介绍的十八种编程演示系统涵盖了广泛的方法、应用、受众和用户交互技术。从监控高级用户事件的系统到监控计算机屏幕像素的系统，从用于手持计算器的系统到用于格式化参考书目的系统，从面向程序员的系统到面向平面设计师的系统，从显示 LISP 代码的系统到会说英语的系统——这些实现方式多种多样。但“演示”这一共同主题出现在所有这些系统中，还有其他主题，例如录制、指导和编程。

如简介中所述，QuicKeys 和 KeyWatch 等宏记录器会记录低级用户操作并进行回放。从宏记录器汲取灵感的 PBD 系统以两种方式扩展了这种方法：它们使用高级事件，并将操作泛化以创建程序。一般来说，录制系统的设计者努力保持宏记录器的易用性。他们甚至可能希望最终用户意识不到自己正在创建程序。

另一方面，从教学隐喻汲取灵感的系统的设计者，则更愿意明确说明他们的系统正在创建程序并进行泛化。他们希望鼓励最终用户做一名好老师，并提供清晰且信息丰富的示例。这些系统使用各种技术来增加用户与 PBD 系统之间的沟通。

从传统编程汲取灵感的系统愿意向用户要求一定的技术专长。这些系统使用演示技术来克服编程中的一些困难，但可能要求用户显式添加控制流结构，例如循环和条件语句。

## 各个系统

Pygmalion（第 1 章）是第一个编程演示系统，自其创建以来的 18 年里启发了许多研究人员。它面向程序员设计，但试图让编程变得更容易。Pygmalion 不进行推理。相反，它要求用户在适当的抽象级别上指定程序。与传统编程相比，它的一大改进在于：用户通过在特定程序执行实例中操作实际值来开发程序。

Tinker（第 2 章）面向初学者程序员。它围绕“教学”隐喻设计，依赖教师提供良好示例的能力。Tinker 为演示条件语句和构建递归程序的问题提供了解决方案。

预测计算器（第 3 章）是一种类宏的计算器系统。它增加了一项创新：始终监控用户的操作——没有“录制”模式。尽管它使用的是相当简单的推理方案，但在检测模式方面却异常成功。KeyWatch 宏记录器与预测计算器非常相似，但没有推理能力。

排练世界（第 4 章）通过添加宏记录器来扩展传统编程。它用演示取代编写代码行，从而避免了许多语法和词汇方面的复杂性。它旨在供不懂编程的教育软件设计师使用。

SmallStar（第 5 章）是经典的 PBD 系统之一。它引入了“在用户界面中编程”的概念。它是第一个为当今个人计算机上常见的直接操作桌面界面设计的 PBD 系统。Halbert 引入了“数据描述”的概念，这是理解 PBD 系统如何引用用户演示中对象的关键。SmallStar 明确面向非编程受众设计。它包含一种混合文本和图标的脚本语言。

Peridot（第 6 章）是一个有影响力的系统，因为它有效地使用了推理。它启发了随后系统中推理的大量应用。它之所以成功，是因为它处理的是一个相当狭窄的领域——用户界面对象的创建——并利用了该领域典型情况的内置知识。Peridot 的另一个重要特点是，它有效地使用 PBD 在对象之间建立图形约束。例如，重塑一个矩形可以导致其中心矩形也随之重塑。

元鼠（第 7 章）将编程演示应用于图形编辑。它基于教学隐喻，并有效地使用了一个“代理”——巴西尔海龟——作为由用户教导的学生。元鼠让用户通过制作图形构造来表达他们的意图，例如创建一条线段来指示一个对象与另一个对象之间的距离。

TELS（第 8 章）是一个文本编辑系统，它生动地说明了现实世界实际上有多么混乱。即使我们认为高度重复的任务也充满了例外和特殊情况。TELS 展示了一种相当简单的方法来解决这个问题，而且出奇地有效。

Eager（第 9 章）是另一个基于宏记录器的 PBD 系统。它处理简单的重复任务，并专门设计为易于使用。Eager 颠倒了局面，向用户提供演示，突出显示对象以展示它推断了什么。

Garnet（第 10 章）是一个完整的用户界面开发环境，在其部分工具中采用了演示技术。它是 Peridot 的扩展，能够满足各种实际需求。Garnet 预示着向混合系统发展的趋势。在混合系统中，编程演示可以在最有益的地方使用，但其他技术——例如特殊用途的编辑器和对话框——可以用来弥补其弱点。

### Turvy（第 11 章）
它是基于教学隐喻的 PBD 系统的终极示例——学生实际上不是程序，而是一个人。Turvy 调查了编程演示中的经典难题：如何推断用户的意图。由于用户是在与真人交谈而不是与计算机程序交谈，用户可以用英语交流，Turvy 可以调查用户希望能够告诉他们的 PBD 系统的内容。

### Chimera（第 12 章）
它体现了一类应用，为演示技术的使用带来了更广泛的范围。Chimera 使用演示来在图形对象之间建立约束，并指定图形查找和替换，以及通过示例创建宏。

### The Geometer's Sketchpad（第 13 章）
它是一个商业应用，正在学校用于教授几何。它通过将交互式几何环境中的构造视为编程，为最终用户编程提出了一种新方法。几何画板延续了始于 Ivan Sutherland 的 Sketchpad 程序的图形约束编程趋势。

### Tourmaline（第 14 章）
它是另一个具有多个 PBD 组件的应用。专为文本格式化而设计，它有用于格式化标题、表格和参考书目的独立组件。它不同寻常之处在于，它不使用关于用户如何格式化示例文本的信息。相反，它只查看结果并从中进行推断。Tourmaline 通过利用领域知识，在没有跟踪信息的情况下取得了成功。

### History-Based Macros by Example（第 15 章）
它是第 12 章中描述的 Chimera 系统的一部分。本章重点介绍如何使用图形历史来创建宏。图形历史是宏记录范式的重要扩展，因为程序步骤的图形表示使“阅读”程序和修改它变得容易得多。这里介绍的图形历史机制是一项重要进步。它采用各种技术，使历史比简单地复制屏幕的小副本更易读。所有编程演示系统的开发者都关心如何向最终用户展示程序，而 Chimera 的图形历史就是一个答案。




Mondrian（第 16 章）允许用户在图形编辑器中向调色板添加自己的命令。它通过在用户演示程序时使用合成语音来解释其推断，为宏记录范式提供了一种新颖的扩展。Mondrian 使用分镜脚本向用户展示程序。

Triggers（第 17 章）在 PBD 系统中独树一帜，因为它操作低级数据——计算机屏幕上的像素。通过使用像素，它可以访问其他 PBD 系统无法获取的数据。Triggers 可与 Macintosh 计算机上的任何应用程序配合使用。

AIDE（第 18 章）解决了提供系统范围、与应用程序无关的工具以通过演示创建程序的问题。虽然本书中的大多数其他系统都是作为某个特定应用程序的一部分构建的，但 AIDE 提供了一个环境，使任何应用程序都可以融入通过演示编程的功能。

![](img/51caaf34f55bf35295cd6b52b928f8ff_40_0.png)

# Pygmalion：可执行电子黑板

David Canfield Smith

## 引言

Pygmalion 是早期尝试将编程过程从在编程语言中抽象地描述算法，改为具体地向机器演示算法的尝试。它引入了两个新概念：通过演示编程和图标。图标已被广泛接受。通过演示编程仍在等待一个实际系统来证明其有效性。Pygmalion 于 1975 年完成。本章是对该工作的评论。

## 人机交互

传统上，人们通过拿着一张纸（或文本编辑器的窗口）坐下来，用某种编程语言写一系列语句来指导计算机。然后他们编译这些语句，将生成的机器代码与其他运行时例程链接，并尝试执行它。几乎总是存在错误。此时，程序员进入调试-编辑-重新编译循环。他们使用任何可用的手段来追踪错误，编辑程序的源文本，重新编译，重新链接，并重新执行。几乎总是存在更多错误。事实上，修复一个错误通常会引入新错误。这个调试-编辑-重新编译循环可能会消耗用于程序的大部分时间。而且，没有人再声称可以从任何大型程序中删除所有错误。

编写静态语言语句，并穿插编译-运行-调试-编辑周期，显然是一种糟糕的沟通方式。假设两个人类试图以这种方式交互！具体来说，之所以糟糕，是因为它是：

### (a) 抽象

程序员必须在脑中构建程序执行时机器状态的模型，然后编写处理该想象状态的语句。在实践中，对于任何复杂的程序，这是不可能的。人们无法处理计算机所能处理的那么多复杂性。这的一个典型症状是边界错误：在操作中使用了未预料的值，导致错误。除以零是一个经典示例。我们必须找到一种方法，允许程序员使用具体值，而不牺牲通用性。

### (b) 非交互式

调试-编辑-重新编译循环每次修复错误都需要花费大量时间，尤其是当程序变得很大时。这种低生产率导致程序员寻求更快的机器和编译器。但这错过了重点。程序员不应该加快调试-编辑-重新编译循环，而应该消除它！一些编程语言，如 Lisp 和 Smalltalk，实际上是交互式的。可以输入一个表达式并立即得到其求值结果并看到结果。这种语言比非交互式语言更高效。

那么，为什么交互式语言没有被更广泛地使用呢？大多数是高级语言，其效率不如 C 和 FORTRAN 等低级语言。在寻求竞争优势的过程中，软件开发人员希望他们的程序尽可能快地执行，即使以更长的开发时间为代价。但这种情况可能正在改变。计算机现在足够快，在某些情况下交互式语言是实用的。几个商业应用程序已用 Lisp 编写，IBM 现在推荐在其 OS/2 操作系统下开发应用程序时使用 Smalltalk。甚至一些 C 的版本现在也包含一个解释器，用于快速开发和调试。

### (c) “弗雷格式”

对程序最清晰的表示需要在内心中的内部表示和媒介中的外部表示之间进行最少的翻译。Aaron Sloman [Sloman 71] 区分了两种数据表示：“类比”和“弗雷格式”（以谓词演算的发明者 Gottlob Frege 命名）。类比表示在结构上与其描述的事物相似；弗雷格式表示没有这种相似性。考虑以下示例：

| 值 |
|-------|
| 1.23 |
| 45.98 |
| 17.1 |
| 63.709 |
| 125.4 |

### 数组 A

![](img/51caaf34f55bf35295cd6b52b928f8ff_43_0.png)

### 三角形

![](img/51caaf34f55bf35295cd6b52b928f8ff_43_1.png)

### 美国

![](img/51caaf34f55bf35295cd6b52b928f8ff_43_2.png)

### 自行车

### 类比

### 弗雷格式

类比表示相对于弗雷格式表示的一个优势是，使用类比表示的上下文（一种“隐喻”上下文）中的结构和动作与被建模的上下文中的结构和动作具有功能相似性。可以在隐喻上下文中发现关系，这些关系在另一个上下文中也是有效的。例如，数组 A 中有五个项目；三角形有三条边；自行车有两个轮子；德克萨斯州在南部。类比表示暗示可以尝试的操作，并且应用于类比表示的操作很可能在另一个上下文中也是合法的，反之亦然。这是施乐 Star 和最终 Apple Macintosh "桌面" 用户界面设计的哲学基础；它们是物理办公室的隐喻 [Smith 82]。能够在物理办公室中将文档放入文件夹，暗示人们应该能够在计算机 "桌面" 中将文档图标放入文件夹图标，而且事实上可以。

Jerome Bruner 在其关于教育的开创性工作 [Bruner 66] 中，确定了三种思维方式，或“心智模式”：
- 行动式 - 通过做来完成学习。婴儿通过摇动拨浪鼓来了解什么是拨浪鼓。孩子通过骑自行车来学习骑自行车。
- 图像式 - 学习和思维利用图片。孩子通过看到一匹马或一匹马的图片来了解什么是马。
- 符号式 - 学习和思维通过弗雷格式符号进行。当今教育的主要目标之一是教导人们进行符号思维。

但是 Bruner 认为，学校强迫儿童在学习符号式思维时放弃其行动式和图像式思维技能是一个错误。三种思维模式在不同时间都有价值，并且通常可以结合起来解决问题。所有三种技能都应该保留。

Jacques Hadamard 在对数学家的调查 [Hadamard 45] 中发现，许多数学家和物理学家进行视觉思考，并且只不情愿地将他们的想法转化为文字以与他人交流。例如，Albert Einstein 说：“语言的词语，无论是书写还是口语，似乎在我的思维机制中不起任何作用。似乎作为思维元素的心理实体是某些符号和或多或少清晰的图像，可以“自愿”地被再现和组合……这种组合游戏似乎是富有成果的思维的基本特征——在与可以传达给他人的逻辑构建的文字或其他类型符号建立任何联系之前……上述提到的元素，就我而言，是视觉和某种肌肉类型的。常规词语或其他符号只有在次要阶段才需要费力地寻找，当


提到的联想性游戏已足够确立，并且可以随意复现。”[Hadamard 45, pp.142-3]

有些事物难以用类比方式表示，例如“昨天”或“可变长度数组”。但对于适合使用类比的概念，类比表征为问题解决提供了一种直观自然的范式，尤其是对儿童、计算机新手及其他普通人而言。并且，大量有说服力的文献表明，类比表征（尤其是视觉图像）是创造性思维的富有成效的媒介 [Arnheim 71]。

词语是弗雷格式的。然而，词语和相当原始的数据结构往往是程序员在计算机上解决问题时仅有的工具。这导致了程序员对某一主题的心智模型与计算机所能接受的内容之间存在翻译鸿沟。我认为，误解类比表征的价值，是几乎所有所谓的可视化编程语言（如 Prograph）未能在表达能力上超过线性语言的原因。即使在这些可视化语言中，数据的表征也是弗雷格式的。

面向对象编程的出现使可用的数据结构在语义上变得更加丰富。然而，大多数对象仍然是弗雷格式的。程序员仍然需要想办法将（例如）一条鱼映射为实例变量和方法，而这些在结构上与鱼毫无关系。

## (d) “白纸综合征”

毕加索曾说：“对画家来说，最可怕的东西就是白色的画布。”他最令人难忘的画作之一《戛纳工作室》描绘的就是他自己的工作室。墙壁和天花板上挂满了画作。无价的艺术作品到处堆放在一起。但房间正中央立着一架画架，上面放着一块空白画布。这恰如其分地体现了所有创造性人士面临的问题：如何开始。一块空白的编程垫对编程创造力的阻碍，正如空白画布对画家的阻碍一样。

所需要的是一种轻量级、无威胁的媒介，比如餐巾纸的背面，人们可以在上面草拟和玩弄想法。本章余下部分描述的计算机程序 Pygmalion，正是试图提供这样的媒介。Pygmalion 试图让人们在解决问题时，同时运用其行动式和图式心智以及符号式心智。

在罗马神话中，皮格马利翁是一位技艺非凡的雕塑家。在他权力的巅峰时期，他决心创作一件杰作：一座如此完美的女性雕像，以至于它会活过来。他将这座雕像命名为伽拉忒亚，它确实很美，但不幸的是，它始终只是一块石头。心碎的他向众神祈祷。维纳斯被他的作品和热情所打动，可怜他，让雕像活了过来。（在那个年代，他们能做到这一点。）

创造有生命事物的冲动在艺术家中很常见。据说，米开朗基罗曾用锤子敲击或许是有史以来最美丽的雕像《圣殇》的膝盖，因为雕像不愿对他说话。还有弗兰肯斯坦的故事。艺术家们一致报告说，在创作过程中感到兴奋，作品完成后则陷入沮丧。“因为正是在那时，画家才意识到自己画的只是一幅画。在此之前，他几乎敢于希望那幅画会活过来。”（吕西安·弗洛伊德，引自 [Gombrich 60]，第 94 页）这也是编程的诱惑所在，只不过与其他艺术形式不同，计算机程序在某种意义上确实会“活”过来。

本章所述的 Pygmalion 是一款旨在激发人们创造性思维的计算机程序 [Smith 75]。其设计基于这样一个观察：对某些人来说，黑板（如今则是白板）能显著辅助沟通。如果把两个科学家关在一个房间里，最好里面有块黑板，否则他们会难以沟通。如果有黑板，他们会立即走过去，开始草拟想法。他们的草图往往和言语、手势一样，对对话贡献颇大。为什么人们不能以同样的方式与计算机沟通呢？

Pygmalion 是一个在带有图形显示的交互式计算机上实现的二维可视化编程环境。（尽管这项工作在近二十年前就已完成，但为了可读性，我将用现在时来描述它。）它既是一种编程语言，也是一种实验想法的媒介。人与计算机之间的通信是通过称为“图标”的视觉实体来实现的，它涵盖了变量、数据结构、函数和图片等概念。图标是在显示屏上草绘的。系统的核心是一个交互式的“记忆”图标编辑器，它既执行操作，又将其记录下来以便日后重新执行。显示屏被视为一幅待编辑的图画。编程包括创建一系列显示图像，最后一幅图像包含所需信息。显示图像通过图形编辑操作进行修改。

在 Pygmalion 的方法中，程序员将程序视为一系列屏幕图像或快照，就像电影的帧一样。人们从表示初始状态的图像开始，通过编辑每个图像来生成新图像，从而将其转换为下一个图像。程序员会持续编辑，直到所需的图像出现。当观看程序执行时，这类似于观看电影。不同之处在于，取决于输入，Pygmalion 电影每次播放时都可能发生变化。一个我未实现但希望拥有的功能是能够正向和反向播放电影；这样，人们就可以从错误出发，逐步向后回溯程序，找出问题所在。

Pygmalion 编程方法有两个关键特征。

- 它依赖于编辑工件，而不是在编程语言中键入语句。编辑已被证明对人们来说很容易。今天所有使用计算机的人——超过 1 亿人——都可以使用文本和图形编辑器，但几乎没有人能“编程”。

- 屏幕图像始终包含程序数据的具体示例。这消除了因抽象而导致的一整类错误。

今天我们认识到，这些是大多数个人计算机应用程序所需的良好用户界面原则。因此，描述 Pygmalion 的一种方式是说，它试图将良好的用户界面原则引入编程过程，而不仅仅是编程结果。

另一种早期的通过编辑来指定编程的尝试是盖尔·柯里的“基于抽象演示的编程” [Curry 78]。它与 Pygmalion 类似，只不过柯里处理的不是具体值，而是为数据操作抽象符号表征（例如 "n"）。虽然这使得某些事情比在 Pygmalion 中更容易编程，但有趣的是，他在论文中报告说，他犯了上述提到的那种边界错误，因为他看不到实际值。

## 基于演示的编程示例：定义阶乘

我们将通过定义函数“阶乘”来阐释 *皮格马利翁* 的编程方式。类似 ALGOL 的定义可能是：

```
integer function factorial (integer n) =
   if n = 1 then 1
   else n * factorial(n - 1);
```

在 *皮格马利翁* 中，一个人会先选取某个数字，比如“6”，然后使用显示屏作为“黑板”来计算 factorial(6) 的答案，从而定义阶乘。在下面的插图中，为了节省空间，我不会为每个“电影帧”显示整个显示屏。相反，我经常会“放大”帧与帧之间变化的屏幕部分。然而，程序员始终看到整个屏幕：

## Pygmalion

- 菜单
- 图标
- 创建
- 修改
- 删除
- 复制
- 刷新
- 显示
- 名称
- 值
- 形状
- 主体

- 操作码
- +
- -
- *
- /
- =
- <
- >
- 和
- 或
- 非

- 控制
- ?
- 调用
- 返回
- 重复
- 完成
- 求值

- 其他
- 记住
- 常量
- 定义
- 显示
- 绘制
- 文本
- 中断

鼠标值

鼠标

已记住

Smalltalk


(旁注：本章中的屏幕截图来自Allen Cypher和我本人在Macintosh计算机上最近进行的Pygmalion HyperCard模拟。因此窗口外观与实际系统略有不同。)

Pygmalion窗口由几个部分组成：

- “menu” 区域 – 图标及图标操作的菜单（实际上是个相当杂糅的集合——今天图标会放在调色板中，操作会放在下拉菜单中）。图标位于“opcodes”和“control”标题下，操作位于“icons”和“others”标题下。这是完整的图标编辑器。
- “mouse value” 区域 – 程序员可以在此处输入一个值，它将“附加”到鼠标上。然后可以将其存入图标。
- “remembered” 区域 – 当系统“记住”时，最后执行的几个操作会显示在此处。
- “smalltalk” 区域 – 可以在此处输入并求值Smalltalk表达式。
- “mouse” 区域 – Pygmalion是在带有三键鼠标的计算机上实现的；此区域显示了不同模式下每个按钮的含义。

除了菜单，这些部分其实并不重要。正如我在结尾提到的，如果我今天重新实现这个系统，我会把它们全都去掉。但以这些作为我们的资源，让我们来定义阶乘。

在Pygmalion中用于编程的实体是我所谓的“图标”。图标是一个图形实体，既作为视觉图像又作为机器对象具有意义。图标控制计算机程序的执行，因为它们与代码和数据相关联，以及屏幕上的图像。这使得图标区别于，例如，绘图程序中的线条和矩形，后者没有这种语义。Pygmalion是图标概念的起源，该概念如今出现在个人计算机的图形用户界面中。完成论文后，我加入了施乐的“Star”计算机项目。我做的第一件事就是将Pygmalion面向程序员的图标重新塑造为面向办公的图标，代表文档、文件夹、文件柜、邮箱、电话、废纸篓等。[Smith 82]。这些图标既有数据（例如，文档图标包含文本）又有行为（例如，当文档图标被拖放到文件夹图标上时，文件夹将文档存储在文件系统中）。这一想法随后被整个个人计算机和工作站行业采纳。

为了开始，我为该函数定义一个图标：

![](img/51caaf34f55bf35295cd6b52b928f8ff_51_0.png)

我创建两个子图标来保存参数和值，然后绘制一些（粗糙的）图形来指示图标的用途：

![](img/51caaf34f55bf35295cd6b52b928f8ff_51_1.png)

最后，我使外部边框不可见：

![](img/51caaf34f55bf35295cd6b52b928f8ff_51_2.png)

我现在选择图标，调用“define”操作，并输入名称“factorial”。这将名称与图标关联。系统对新创建的函数做的第一件事是捕获屏幕状态。每次调用函数时，它都会将屏幕恢复到此状态。这样，无论调用时屏幕上有什么，函数都会以相同的方式执行。因此，在调用“define”之前，我确保清除掉四处散落的任何多余图标。定义函数时可以故意在屏幕上留下图标；这些图标充当全局变量。调用函数时，“全局”图标及其当前值会恢复到屏幕上（如果它们不存在），因此可供函数使用。

我一旦调用“define”操作，系统就会进入“记住模式”，导致我随后的每个操作都被记录在附加到图标的脚本中。因此，定义函数只需在屏幕上演示示例即可。程序是作为副作用创建的。这里我将任意计算数字“6”的阶乘值。（选择好的示例是一门艺术。既需要典型值，也需要边界情况。即使在传统编程中，选择测试用例不当也是bug的主要来源。Pygmalion并未解决这个问题。）

我将“6”输入到参数图标中：

![](img/51caaf34f55bf35295cd6b52b928f8ff_52_0.png)

只要函数的所有参数都填写完毕，系统就会立即调用它。这是一个实验，并非演示式编程固有的特性，甚至不一定是个好主意。Pygmalion中的函数即使代码未定义或不完整也可以被调用。当系统到达尚未定义的函数部分时，它会陷入陷阱，询问用户下一步该做什么。这是通过在每个代码脚本末尾放置一个“trap”操作符来实现的。当执行trap操作符时，系统重新进入“记录模式”。随后执行的每个操作都会被插入到trap之前的代码脚本中。当用户调用“done”操作表示该代码脚本已完成时，系统退出“记录模式”并移除trap操作符。否则，trap操作符将保留在那里。

阶乘现已准备好执行，因此系统调用它。由于尚未为其定义代码，它会立即陷入陷阱，询问程序员该做什么。我将阶乘图标移开，在屏幕上腾出一些空间：

## Pygmalion 演示

- menu
- icons
- create
- change
- delete
- copy
- refresh
- show
- name
- value
- shape
- body
- opcodes
- +
- -
- *
- /
- =
- <
- >
- and
- or
- not
- control
- ?
- call
- return
- repeat
- done
- eval
- others
- remember
- constant
- define
- display
- draw
- text
- break

![](img/51caaf34f55bf35295cd6b52b928f8ff_53_0.png)

- mouse value
- mouse
- remembered
- smalltalk

从现在开始，为了节省这些图片中的空间，我不会显示窗口标题或任何未直接参与所描述操作的区域。

我想测试参数是否等于1。实际上，我可以看到它不等于1；它是6。那么，为什么我还要进行测试呢？答案是Pygmalion是为程序员设计的。程序员知道函数会以不同的参数被调用，并且他们试图预测并适当处理这些参数。Pygmalion在这方面有点分裂：一方面，它试图让编程为更广泛的用户群体所用；另一方面，它依赖于只有经验丰富的程序员才擅长的那种规划。但预测并非演示式编程固有的特性。Henry Lieberman的Tinker（Lieberman 80, 81, 82）不强制用户预测未来的参数。在Tinker中，人们只编写针对当前情况的代码。当Tinker检测到当前未处理的参数时，它会要求程序员提供一个谓词，以将新情况与之前的情况区分开来。然后程序员编写代码来处理新情况。Tinker从谓词、新代码和现有代码中合成一个条件表达式。程序员永远不需要预测；他们只需对当前情况做出反应。这比Pygmalion的方法有所改进。

无论如何，我已经决定需要一个条件语句，因此我调用菜单中的“?”项。系统进入等待我指定条件图标放置位置的模式。当我单击鼠标时，图标会被放置在光标位置：

![](img/51caaf34f55bf35295cd6b52b928f8ff_55_0.png)

条件图标由三个子图标组成：一个用于谓词，两个用于保存真分支和假分支的代码。谓词图标是条件语句的“参数”；一旦它有了值，相应的分支图标就会执行。

要测试阶乘参数是否等于1，我点击菜单中的“=”项，指定图标放置位置，系统会创建一个等式测试图标：

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_0.png)

它有两个子图标来保存被测试的数据。我将“6”从阶乘的参数图标拖下来，放入左侧子图标：

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_1.png)

（在播放——“观看电影”——期间，Curry的系统对这种值拖动进行了动画处理，制作出一部相当生动的电影；这比Pygmalion有所改进，Pygmalion没有这种动画。）然后我将“1”输入到右侧子图标：

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_2.png)

等式图标现在已完全实例化，因此它执行。它被定义为用测试结果替换其内容。由于6不等于1，它将其内容替换为符号“false”：

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_3.png)





这个值，就像屏幕上任何图标中的值一样，可以用于计算的其他部分。特别是，它可以用于条件图标。我将它拖入条件图标的谓词图标。条件图标现在已完全实例化，因此它执行。符号 "false" 导致假图标被求值：

![](img/51caaf34f55bf35295cd6b52b928f8ff_57_0.png)

但是假图标尚未定义任何代码，因此它立即陷入询问我该怎么办。假图标现在变成了“记忆”图标；之前它是阶乘图标本身。所以现在我不再为阶乘图标定义代码；我正在为其条件图标的假分支定义代码。事实上，从现在开始，我执行的所有操作都将附加到条件图标的真分支或假分支上。

既然我不再需要等式测试图标，我就将其删除。我通过调用“删除”菜单项，然后单击等式图标来完成此操作。

现在我想计算 n * factorial (n-1)。我需要一个乘法图标和一个减法图标。我通过调用相应的菜单项来获取它们：

- menu
- icons
  - 创建
  - 更改
  - 删除
  - 复制
  - 刷新
  - 显示
  - 名称
  - 值
  - 形状
  - 主体
- opcodes
  - +
  - -
  - *
  - /
  - =
  - <
  - >
  - 和
  - 或
  - 非
- control
  - ?
  - 调用

![](img/51caaf34f55bf35295cd6b52b928f8ff_58_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_58_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_58_2.png)

我将阶乘的参数 (6) 拖入这些图标中每一个的左侧图标。然后我在减法器的右侧图标中输入 1：

```
[ 6 ] * [ ]
[ 6 ] - [ 1 ]
```

减法图标现在已完全实例化，因此它执行：

```
[ 6 ] * [ ]
[   5   ]
```

现在我要递归地对这个值 (5) 调用阶乘。我调用“调用”菜单项，在提示时输入“factorial”，并单击我想放置的位置。系统创建一个新的阶乘图标实例，正是我正在定义的那个！如前所述，该阶乘未完全定义对 Pygmalion 来说并无问题；它会执行已有内容，并在用完时请求更多。屏幕现在如下所示：

## menu

- icons
  - 创建
  - 更改
  - 删除
  - 复制
  - 刷新
  - 显示
  - 名称
  - 值
  - 形状
  - 主体
- opcodes
  - +
  - -
  - *
  - /
  - =
  - <
  - >
  - 和
  - 或
  - 非
- control
  - ?
  - 调用

![](img/51caaf34f55bf35295cd6b52b928f8ff_60_0.png)

我将 5 拖入阶乘的参数图标。和往常一样，由于它现在已完全实例化，它执行。但现在不再是空的，而是有相当多的代码供阶乘执行：

- 它清除屏幕并重新定位阶乘图标。
- 它创建一个条件图标。
- 它创建一个等式测试图标，填充它并对其求值。由于 5 ≠ 1，它再次求值为 false。
- 这导致条件图标的假分支再次执行。
- 这创建乘法和减法图标，填充减法图标并对其求值，生成 4。
- 它创建另一个阶乘图标实例，用 4 填充参数并对其求值。

![](img/51caaf34f55bf35295cd6b52b928f8ff_61_0.png)

如此递归下去，直到最终阶乘以 1 作为参数被调用。此时，第一次执行条件图标的真分支。但此图标尚无代码，因此它立即陷入询问我该如何操作。屏幕现在如下所示：

*在对 factorial(4) 求值之前的屏幕*

- menu
- icons
- 创建
- 更改
- 删除
- 复制
- 刷新
- 显示
- 名称
- 值
- 形状
- 主体
- opcodes
- +
- -
- *
- /
- =
- <
- >
- 和
- 或
- 非
- control
- ?
- 调用

![](img/51caaf34f55bf35295cd6b52b928f8ff_62_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_62_1.png)

真

在这种情况下，我们知道该做什么。Factorial(1) = 1。所以我在值图标中输入 1：

![](img/51caaf34f55bf35295cd6b52b928f8ff_62_2.png)

并调用“完成”菜单项。这从最后一次递归调用——factorial(1)——返回。它立即陷入询问条件图标假分支的更多指令，因为在对 factorial(1) 进行递归调用时，它仍在尝试计算 factorial(2)。屏幕现在如下所示：

![](img/51caaf34f55bf35295cd6b52b928f8ff_63_0.png)

剩下要做的就是将递归调用 factorial(1) 的值拖入乘法图标：

![](img/51caaf34f55bf35295cd6b52b928f8ff_64_0.png)

这导致它求值：

![](img/51caaf34f55bf35295cd6b52b928f8ff_64_1.png)

这就是 n*factorial (n-1)，其中 n = 2。我将此值拖入阶乘的值图标——假分支和真分支都必须计算一个值——并调用“完成”。

![](img/51caaf34f55bf35295cd6b52b928f8ff_64_2.png)

递归现在完全展开，因为它知道如何完成所需的一切，并以 factorial(6) 的值结束。参见下一页。最后，在下一页的图片中，它将屏幕恢复到函数最初调用时的状态。

## Pygmalion 演示

- menu
- icons
- 创建
- 更改
- 删除
- 复制
- 刷新
- 显示
- 名称
- 值
- 形状
- 主体
- opcodes
- +
- *
- =
- <
- >
- 和
- 或
- 非
- control
- ?
- 调用
- 返回
- 重复
- 完成
- 求值
- 其他
- 记住
- 常量
- 定义
- 显示
- 绘制
- 文本
- 中断

6 ? = 720

假
真
假

5 ? = 120

720
5

鼠标值
鼠标
已记住
smalltalk

## Pygmalion 演示

- menu
- icons
- 创建
- 更改
- 删除
- 复制
- 刷新
- 显示
- 名称
- 值
- 形状
- 主体
- opcodes
- +
- -
- *
- /
- =
- <
- >
- 和
- 或
- 非
- control
- ?
- 调用
- 返回
- 重复
- 完成
- 求值
- 其他
- 记住
- 常量
- 定义
- 显示
- 绘制
- 文本
- 中断

![](img/51caaf34f55bf35295cd6b52b928f8ff_66_0.png)

鼠标值

鼠标

已记住

smalltalk

人们有时问我，如果我今天要构建 Pygmalion，它会有什么不同？有三点我会做不同：

- 1. 我会做的最重要的改变是面向更广泛的用户群体。Pygmalion 是为特定目标受众设计的：计算机科学家。这些人已经知道如何编程，并理解变量和迭代等编程概念。我想看看这种方法是否可以应用于更广泛的受众：商人、家庭主妇、教师、儿童、普通的“街头普通人”。这需要使用这些用户概念空间中的对象和操作：而不是变量和数组，使用文档和文件夹，或汽车和卡车，或娃娃和娃娃屋，或食物和香料。或者更好的是，让用户定义自己的对象和操作。Dan Halbert 用他“用用户界面语言编程”的概念很好地捕捉了这一想法 [Halbert 84]。

- 2. Pygmalion 以及迄今为止所有随其后的编程演示系统最大的弱点是，它是一个玩具系统。只能编程简单的算法。由于内存限制，我可以执行 factorial(3)，但 factorial(4) 内存不足。（Pygmalion 是在一台没有虚拟内存的 64 K 字节计算机上实现的。）无法在其中编写编译器、国际象棋程序或会计程序，也不清楚其方法是否甚至适用于如此庞大的任务。（然而，我确实在其中实现了部分操作系统，至少在纸上是这样。）编程演示工作面临的最大挑战是构建一个实用系统，在其中可以编写非平凡的程序。

- 3. 我会更加注重用户界面。鉴于我们今天对图形用户界面的了解，大幅改进界面并不难。我会将图标放入浮动调色板中，如同 HyperCard 一样，取代占用大量屏幕空间的长菜单区域。我会将图标上的操作放入下拉菜单中。我会完全取消 Pygmalion 窗口底部的四个区域。“鼠标”区域是必要的，因为系统相当模态；我会重新设计它以使其非模态。我会更多地使用重叠窗口（在完成这项工作时尚未发明）。我会改善图形美学。借助当今的图形资源——位图屏幕、处理器性能、图形编辑器、经验丰富的位图图形艺术家——不再有任何借口让外观糟糕。好



美学是用户享受系统的重要因素，而享受对创造力至关重要。

Pygmalion 是改进编程过程的早期尝试。通过研究人们如何思考和沟通，我试图构建一个促进沟通并激发人们创造性思维能力的编程环境。虽然它从未超出玩具系统的范畴，但 Pygmalion 体现了一些至今看来仍有前景的想法：

- 它允许通过屏幕上的草图来构思想法，然后能够在新数据上重新执行这些草图。
- 它将图标作为表示和控制程序的基本实体引入。
- 编程是通过编辑草图，然后记录编辑动作来完成的。这避免了在编程语言中写下语句的抽象步骤。
- 示例数据始终是具体的，从不抽象。
- 它使用类比表示法来表示数据。这减少了心智模型与计算机数据模型之间的转换距离。
- 它将程序表示为电影。（分镜图可能更好，仿效 David Kurlander [Kurlander 88b]。）

为了让普通人也能编写计算机程序，我仍然认为必须结合这些想法中的一些。这是20世纪90年代一个值得迎接的挑战。

## Pygmalion

应用领域：自定义图形编程环境

预期用户：程序员

### 用户如何创建、执行和修改程序？

用户通过编辑计算的图形快照来创建程序。本质上，用户将显示屏视为“电子黑板”，用它来在特定的具体示例上构思算法。

Pygmalion 为标准算术、关系和布尔运算符提供图形表示。

部分指定的程序可以执行。当系统到达分支末尾时，会询问用户下一步该做什么。

程序可以修改，但随后修改后的分支的其余部分必须重新演示。

### 用途和用户

### 用户交互

推理：无推理

### 推理

示例类型：多个示例以演示条件语句的分支和递归。

程序构造：变量、循环、条件语句、递归

### 实现

机器、语言、大小、日期：Smalltalk，1975年。

## Tinker Examples

- TYPEIN and EVAL
- TYPEIN, but DON'T EVAL
- NEW EXAMPLE for function
- Give something a NAME
- Fill in an ARGUMENT
- EVALUATE something
- UNFOLD something
- COPY something
- DELETE something
- LEAVE Tinker
- RETURN a value

### Tinker: (STACK (A BLOCK (NA

### Defining (STACK (A BLOCK (:NAME

Result: #.(A BLOCK (:NAME X)), Code: FR

Result: #.(A BLOCK (:NAME Y)), Code: TO

### Tinker 块

### 'Tinker 函数

```
(DEFUN STACK (FROM TO)
  (IF (CLEARTOP? FROM)
      (MOVE-BLOCK FROM TO)
      (PROGN <STACK (ABOVE FROM)
```

表格

表格

# Tinker：面向初学者程序员的演示编程系统
Henry Lieberman

## 引言

编程是向计算机教授过程的艺术。为初学者程序员创建一个良好的编程环境，是一项可以利用人类学习与机器学习原理之间强大联系的事业。我作为教师的经验使我坚信，使用具体示例既是教师向学生解释想法的最佳方法，也是学生学习的最佳方法。为什么示例不能在编程环境中发挥更重要的作用呢？

本文介绍了 Tinker，这是一个允许初学者程序员通过提供输入数据的具体示例，并键入 Lisp 表达式或提供鼠标输入来指导系统如何处理每个示例，从而编写 Lisp 程序的系统。用户明确指示哪些对象充当示例，并可以展示多个用于说明条件过程的示例。机器记录计算步骤，并制定一个程序来处理一般情况。

Tinker 在演示编程系统中提供了一些至今仍独特的功能。作为程序员的系统，它比纯直接操作界面需要更多的编程语言知识，但因此也能提供更强大的计算能力。它可能是计算上最通用的演示编程系统，能够合成其底层 Lisp 语言中可表达的任何过程。它仍然是少数接受多个示例的系统之一，从而实现条件语句和递归。每组示例构成一个部分定义，可以通过正面或负面示例逐步增强。

> 通过示例学习是最有效的学习策略

从某些方面来说，对示例的需求是一个悖论，因为从严格的逻辑角度来看，示例并没有增加任何更多信息。如果规则精确且完整，教师对规则的展示和学生对规则的记忆“应该”就足够了。

但人们并非如此运作。教师永远无法绝对确定他们所呈现的规则是正确且完整的，学生也无法确定他们学习的全是且仅是正确的原则。具体示例既是学生也是教师检查其理解并减少对有限短期记忆依赖的一种手段。如果要学习的过程稍微复杂一些，示例应该逐步演示，以便如果在任何一点出现异常，教师或学生都会知道哪个步骤出了问题。Lawler [85] 讲述了一个关于示例式学习优越性的有力案例。一个无法可靠地在纸上进行数字加法（数字是抽象的）的孩子，在需要买东西时却能相当熟练地计算硬币的价值！

教学对教师来说也是一种学习体验。教师经常表示，教授一门学科的过程会加深他们对该学科自身的理解。“我之前以为我理解了材料，但教完之后，现在我觉得我真的理解了！”教师经常会这样说。这种理解往往在为学生阐述示例的过程中发展。良好教学的一部分要求教师设身处地为学生着想，以验证每一课是否都成功传达了预期的信息。检查抽象知识与具体示例之间的联系，有助于教师设身处地地理解学生的观点。

如果示例在教学中发挥如此重要的作用，那么教学与编程之间的类比就引导我们提出这样的问题：为什么示例不能在编程中发挥更重要的作用呢？

不幸的是，当今我们所知的编程很像死记硬背的学习情境。编程更像是让机器记忆一系列抽象规则，而不是让机器从演示的示例中学习过程。尽管机器没有忘记程序告诉它的内容的问题，但缺乏示例使得程序员作为教师的角色变得非常困难。这表明我们可以尝试开发一种新的编程方式，即通过展示示例并在这些示例上演示过程的步骤，使用良好教学的原则，将过程传达给机器。

## 通过示例学习引向演示编程

*Tinker* 是我实现的一个实验性编程环境，用于测试这样一个假设：在编程中使用示例将产生与在教学中使用示例相同类型的好处。Tinker 表现得像一个（非常迟钝的）学生，最初只是记住所展示的示例以及教师执行的步骤。

由于 Tinker 没有人类学生自动决定一个示例的哪些特征对未来示例可能相关的能力，程序员必须告诉 Tinker 示例的哪些特征很重要，哪些通常可以忽略。不过，一旦完成此操作，Tinker 就可以通过观察其在特定示例中的运行来概括一个过程。此外，像一个好学生一样，Tinker 可以逐步积累其知识。可以展示一系列示例，从说明常见情况的简单示例开始，逐步过渡到处理特殊情况的复杂过程。在每一步中，Tinker 都会向其教师展示迄今所学的内容，包括其被告知的内容对特定示例的影响，以及以 Lisp 程序的形式。程序员随后可以在进入下一步之前纠正 Tinker 的任何误解，以便在编写程序的同时进行测试，而不是事后。

在深入 Tinker 的细节之前，我想通过阐述我对面向初学者程序员的示例导向环境的兴趣如何源于我早期在 MIT 人工智能实验室与 Seymour Papert 小组合作的工作来介绍这种方法。该小组开发了教育语言 Logo，源自 AI 语言 Lisp，现在大多数 mi-

## 从“即时海龟”到“即时编程语言”





Microcomputers. Despite Logo's initial success in teaching children techniques of learning and problem solving, we found that teachers experienced some difficulty introducing Logo to younger children.

The kids had little difficulty learning about the turtle, a graphics cursor they could use to draw pictures using commands like `Forward 100` and `Right 90`. Teachers would introduce Logo to students by having them type these commands to the computer and watch the responses of the turtle. Often, the biggest hurdle was that the children were very slow at typing on a keyboard.

The following sequence of turtle commands could draw a triangle.

```
Forward 100
Right 120
Forward 100
Right 120
Forward 100
Right 120
```

But trouble came when the teachers tried to introduce the notion of procedures.

The simplest notion of a procedure is introducing a name for a group of turtle commands, using the Logo command `To`. To make a procedure that draws a Triangle, the student must say

```
To Triangle
Repeat 3 (Forward 100 Right 120)
End
```

But when the student types `Forward 100` this time, the turtle doesn't move! Why not?! Was something wrong with the computer, the student wondered? The teacher then had to patiently explain that the computer was just remembering that it was supposed to do the `Forward 100` as part of the Triangle procedure, and you couldn't actually get it to do anything until you finished the procedure (with `End`) and called it by typing Triangle. But this explanation seemed very abstract to a beginner, who was just trying to learn the concept of a procedure.

Furthermore, it seemed to require that you type everything twice! Once you performed the turtle commands that drew a triangle on the screen, why did you have to type those commands all over again just to have the computer remember them to make a Triangle procedure?

The teachers came up with a very ingenious solution to this. Around 1971, teacher Cynthia Solomon wrote *Instant Turtle*, an interface to Logo that introduced the notion of a procedure as a remembered set of turtle commands. Whenever the student typed a turtle command, it would always be remembered in a list. A new command, `Teach`, would take the current list of turtle commands, and make a procedure out of it, asking the student for a name. This new procedure was then available as another command. `Teach` in Instant Turtle was probably the first instance of a “macro recorder”, now common in spreadsheets and word processing programs.

This turned out to be an enormous success. A student could issue the turtle commands for drawing a triangle, and get the immediate feedback of seeing the triangle appear on the screen. The student could then simply do `Teach Triangle` to make a triangle procedure, without retyping the Forward and Right commands.

This is a very simple kind of “programming by demonstration”, since the triangle drawn on the screen serves as an example of what the `Triangle` procedure will do. Even if the procedure did not have arguments, a triangle drawn the next time the procedure was called still might be different, appearing at a different place on the screen or in a different orientation. Showing the computer how to draw an example triangle could be used to teach the machine how to draw triangles in general, just as showing a person an example of how to perform a procedure can help them learn that procedure.

But Instant Turtle was very limited in its expressive power, and as soon as a child gained mastery of basic turtle manipulation and the concept of a procedure, it was time to move on to full Logo. After all, Instant Turtle couldn’t define procedures with input arguments, procedures that called other Logo procedures or that called themselves recursively, or procedures that contained conditionals. But moving from Instant Turtle to full Logo loses the immediacy of defining procedures from remembered sets of interactively executed actions. Is it possible to create a programming environment as friendly as Instant Turtle, but for a language as powerful as Lisp? Could procedures be defined by demonstrating them on concrete examples, always giving the user immediate feedback, without sacrificing expressive power? This is the motivation that led to my work on Tinker.

## An Example For Tinker; Building A Stack Of Blocks

Tinker is, of course, best explained by example. The problem I will show is how to teach Tinker how to build a stack of blocks. We assume that the system already has a primitive function for moving one block onto another block. The problem is to describe how to make these moves for different configurations of blocks.

This problem is demonstrated using multiple examples. First, we start out with a simple example that defines the base case, then give a more complicated example. The first two cases are illustrated below. In Figure 1, the task is to put Block A on Block B, in Figure 2, to put Block X on Block Y. More examples can be shown later.

![](img/51caaf34f55bf35295cd6b52b928f8ff_76_0.png)

If we don't want a remembered procedure to do the same thing every time it is called, it must have some way to make a decision among alternative courses of action. To demonstrate this to Tinker, we must show several examples for the same procedure, each illustrating what happens in case each of the alternatives is chosen.

![](img/51caaf34f55bf35295cd6b52b928f8ff_76_1.png)

If a teacher shows a student several examples for the same concept that receive different treatment, the bright student will raise his or her hand and ask the teacher “How did you decide which alternative to use?”. The teacher is being asked to provide decision criteria by which a new example could be classified as being like one of the alternative examples already presented. The teacher who is trying to teach a procedure involving decision making should show students at least one example in which the decision turns out to be each of the possible alternatives. This is analogous to the programmer’s truism that a program containing a conditional must be tested with at least one example for each of the conditional branches. When more than one example is provided for a function, Tinker acts like that bright student. For each new example, it asks the user to provide a test which can distinguish the most recent example from others it already knows.

## Procedures With Arguments Can Do Something Different Each Time

Tinker takes the concept of a procedure as a remembered set of actions and generalizes this to a procedure which can be given arguments, enabling the remembered sequence of steps to do something different each time it is invoked. This involves introducing the concept of a variable, a name used to denote an object that can be different each time the procedure is used. A procedure that takes arguments is defined by presenting an example of the procedure, with a specific value for each of the arguments. Tinker creates a new variable for each argument. The user then demonstrates to Tinker how to use the arguments to perform the procedure.

## Tinker Examples

- TYPEIN and EVAL
- TYPEIN, but DON'T EVAL
- NEW EXAMPLE
- NAME something
- Fill in an ARGUMENT
- EVALUATE something
- UNFOLD something
- COPY something
- DELETE something
- LEAVE Tinker
- RETURN a value

The first two operations on Tinker's menu (see Figure 3), TYPEIN and EVAL/Don't EVAL allow the user to introduce new Lisp expressions into Tinker's Snapshot Window. The third operation designates an existing expression as a new example for a function. The remaining operations edit expressions in the snapshot window, and finally the last operation, RETURN, signals the end of a function definition.

To start defining the Stack function, we imagine that such a function had already been defined, and show Tinker how we would call it in our example. We set up the blocks world illustrated in Figure 4, and call Stack on two arguments, Block-A and Block-B. We assign the name From to Block-A and the name To to Block-B. These are the arguments to the Stack function. Thus, Block-A becomes an example of a From block, and Block-B is an example of a To block.

Figure 3. Tinker's Main Menu

The user constructs Lisp expressions in Tinker by assembling Lisp functions and arguments, like pieces of a jigsaw puzzle, in the Snapshot Window. The Snapshot Window contains a list of items, each representing a single Lisp expression and its value. Each item contains two parts: a result part, and a code part. The result is always the value of the code in the current example situation. The #, notation is Tinker's way of printing CLOS instances; in this way an instance displays its slot names and values when printed.

## Constructing Lisp Expressions In Tinker

![](img/51caaf34f55bf35295cd6b52b928f8ff_77_0.png)

Figure 4. Introducing the first example for Stack





## 演示 Stack 的最简单情况

Instant Turtle 和它的同类仅适用于图形等命令式领域，其中每条命令都是为了其副作用而执行。在 Lisp 和 Logo 等函数式语言中，表达式会返回值，一个表达式返回的值可以用作另一个函数的参数。这一概念如何融入编程演示系统？

在 Tinker 中，当一个项目被选为函数的参数时，使用其结果部分的值，但代码部分会作为函数调用代码部分的组成部分被携带。结果部分出现在每个条目的代码部分之前，以强调当条目被选为另一个函数的参数时，将使用的是结果的值。因此，Tinker 记录了 Lisp 值与生成它们的代码之间完整的依赖关系历史。

在 Tinker 中，过程作为一组被记住的动作这一概念，已从 Instant Turtle 和简单键盘宏中的简单线性列表推广到构建函数式语言表达式所需的树结构。关键思想是，一组动作产生的结果或值可以用作后续动作的输入。

初学者通常难以编程涉及嵌套函数调用的复杂表达式。他们很难在脑中记住每个子表达式的效果会是什么。Tinker 通过允许初学者逐步构建复杂表达式，在将其作为更大表达式的一部分使用之前，先在具有代表性的用例中检查每个部分的结果，从而缓解了这一问题。

现在，我们可以向 Tinker 演示如何在此示例中执行 Stack 函数。我们依赖于一个名为 Move-Block 的原始函数，它只是将一个块移到另一个块之上。我们输入函数 Move-Block 的名称，并将 Snapshot Window 的第一行和第二行作为参数选中。结果是 Block-A 被移到 Block-B 之上。

但是，Tinker 为该操作记住的代码并不是

```
(Move-Block Block-A Block-B), but instead
(Move-Block From To)
```

由于 Block-A 和 Block-B 仅作为 From 和 To 块的示例，Tinker 对代码进行泛化，以便未来对 Stack 的调用将对取代 Block-A 和 Block-B 的任何对象执行该操作。

![](img/51caaf34f55bf35295cd6b52b928f8ff_79_0.png)

图 5：执行 Move-Block 操作后

这导致 Stack 函数的一个有些平凡的定义，它只是调用 Move-Block。接下来，我们向其展示涉及块 X、Y 和 Z 的更复杂示例。在这种情况下，将 From 块移到 To 块是行不通的。我们必须教 Tinker 如何移除障碍。

## 向 Tinker 展示 Stack 的更复杂示例

我们展示示例表达式 (Stack Block-X Block-Y)，并告诉 Tinker 这是一个新示例。

我们必须小心地教 Tinker 以一种方式移除障碍，使系统能够做出适当的泛化。如果我们只是执行具体操作，

```
(Move-Block Block-Z The-Table) and
(Move-Block Block-X Block-Y),
```

Tinker 就不会学习 Block-Z 和 Block-X 之间的关系，尽管它在特定示例中确实似乎完成了任务。该过程在未来示例中将无法正确工作。

图 6. 准备向 Tinker 教授障碍。目标是将 X 堆叠在 Y 上，但 Z 挡住了路。

![](img/51caaf34f55bf35295cd6b52b928f8ff_80_0.png)

首先，我们必须向 Tinker 展示 Block-Z 有什么特别之处。每个块都响应 Above 函数，该函数要么返回其上方的块，要么在不存在时返回 NIL。我们输入 Above 函数，然后选择 Snapshot Window 中显示 Block-X 作为 From 块的那一行。Tinker 然后显示：

```
Result: #, (A 'block :name 'Z), Code: (Above From)
```

这向 Tinker 表明，我们选择 Block-Z 是因为它与 From 块（例如 Block-X）处于 Above 关系中。

> 递归过程可以自顶向下也可以自底向上定义

递归过程可以使用几种替代的演示方法来定义。教师可以先展示基础用例（最简单、最平凡的示例），然后展示递归示例（处理示例的过程取决于如何处理更简单示例的知识）。这是一种自底向上的风格。

或者，教师可以从一个复杂示例开始，展示如何将其归约为更简单的示例，再归约为更简单的示例，直到最后一个平凡示例有平凡的解决方案。这是一种自顶向下的风格。最后，无论哪种风格，都必须展示识别基础用例的测试，以展示如何确定何时停止递归。

Tinker 支持从示例构建递归函数的自顶向下和自底向上两种方法。自底向上的风格从定义一个仅处理基础用例的“错误”过程开始。递归用例的示例使用已经定义的基础用例过程，有了两个示例，就能构建一个区分它们的测试。从递归用例开始，计算会“削减”过程到更简单的用例。当达到基础用例时，可以在非平凡用例的定义中调用新示例操作。

在 Stack 示例中，我们现在希望在障碍块和对象 The-Table 上递归调用 Stack 函数。这会产生一种可能存在歧义的情况：我们是引用之前完成的 Stack 定义（自底向上风格），还是正在进行中的那个（自顶向下风格）？Tinker 处理这个微妙问题的方法是征求用户的帮助，询问哪个先前的示例与当前情况“最接近”。提出了以下问题。

- 哪个示例与 `(Stack Block-Z The-Table)` 最相似？
  - `(Stack Block-A Block-B)`
  - `(Stack Block-X Block-Y)`

我们回答说它与第一个示例相似。现在，Tinker 移除了障碍块 Block-Z 并将其放在桌子上。

![](img/51caaf34f55bf35295cd6b52b928f8ff_81_0.png)

图 7. 障碍已移除

我们通过将无障碍的 Block-X 移动到 To 块 Block-Y 来完成定义。

图 8. 障碍用例定义的结束

![](img/51caaf34f55bf35295cd6b52b928f8ff_82_0.png)

## 区分 Stack 的多个示例

现在的情况是，Tinker 有两个定义，一个用于简单情况，另一个用于障碍情况。但是，Tinker 尚未知道在将来遇到示例时如何在两种情况之间做出选择。在这种情况下，Tinker 要求用户的帮助，通过示例定义一个谓词，以决定使用哪个定义。这将生成一个条件过程。

图 9. 区分两种情况

![](img/51caaf34f55bf35295cd6b52b928f8ff_82_1.png)

Tinker 显示两个 Snapshot Window，每个显示一种情况，并要求用户定义一个将两种情况分开的表达式（参见图 9）。每个求值步骤会同时在两个窗口中显示。为了使条件作为决策规则有效，它被约束为在一种情况下求值为真，在另一种情况下求值为假。

![](img/51caaf34f55bf35295cd6b52b928f8ff_83_0.png)

图 10：递归移除障碍

谓词表达式调用函数 Cleartop?，它询问一个块其 Above 块是否为 NIL。Cleartop? 应用于 Block-A 时为真，当询问 Block-X 时为假。

Tinker 创建一个递归定义，包含一个条件表达式，如图 10 右上角窗口中包含的 Lisp 定义所示。

为了测试它，我们给它一个包含多个障碍在 From 块上的块配置，并在执行 Move-Block 操作之前多次递归调用 Stack 以消除所有障碍。

同样，我们可以向 Tinker 展示另一个示例（图 11），构建 Block 1 在 Block 2 上的堆栈，演示如何清除 To 块而不是 From 块上的障碍。

然后，Tinker 将能够自行完成一个更雄心勃勃的示例（图 12），一个 Block D 在 Block G 上的堆栈，其中 From 和 To 块上都有障碍。

![](img/51caaf34f55bf35295cd6b52b928f8ff_83_1.png)





## 选择好示例的艺术是一项重要的问题解决技能

成功的教学在很大程度上取决于选择向学生展示的好示例的艺术。编程也依赖于选择好示例的艺术，其程度在传统计算机科学教育中未得到充分重视。好示例是那些清晰阐明其试图传达的想法的示例，也就是说，了解这个想法就能使示例的解决方案成为可能。Tinker 通过基于示例的演示构建程序，遵循以下基于示例的学习原则：

要从示例中学习，有必要了解示例中哪些特征是重要的。当示例呈现给 Tinker 时，程序员指示示例中哪些常量在 Tinker 构建函数定义时应被泛化。尽管 Tinker 缺乏像人类学生那样自动判断示例中什么重要的能力，但保持具体示例与通用过程之间的紧密对应，确保了程序员的意图得到忠实捕捉。

展示一个想法与相关想法之间相似性和差异性的示例有助于澄清原则。Tinker 通过为生成的程序中的每个重要情况呈现一个示例来构建条件语句。由于条件过程是以这种方式开发的，最终程序中不会出现未经测试的代码。

![](img/51caaf34f55bf35295cd6b52b928f8ff_84_0.png)

示例序列应从简单示例开始，逐步构建到更复杂的示例和异常情况。递归和条件过程可以通过从简单的“错误”定义开始，然后添加更多示例来处理更复杂和特殊目的的情况，从而逐步开发。如我们所指出，也可以朝相反的方向进行，但必须小心告知学生更多信息即将提供。

### 表格

我希望上面展示的 Tinker 编程示例说明了 Tinker 如何通过奖励对示例的适当选择，让学生练习示例选择的艺术。由于示例在教学和学习中起着如此关键的作用，像 Tinker 这样的基于示例的编程环境应该是学习编程的更佳载体。

图 12：Tinker 然后可以执行此示例，其中障碍物出现在 From 和 To 块上

## 致谢

我要感谢 Bob Lawler 为撰写原始论文提供的鼓励，以及 Allen Cypher 为制作其当前形式提供的鼓励。这项工作的大部分最初在 MIT 人工智能实验室进行，获得 NSF、DARPA、Wang Laboratories 和 System Development Foundation 的赞助。我目前在 MIT 媒体实验室的研究由 Alenia Corp.、DARPA、Digital Equipment Corp.、Kansa Corp.、NYNEX 和 Paws, Inc. 赞助。

## Tinker

### 用途与用户
应用领域：Lisp 编程
预期用户：初学者程序员

### 用户交互
用户如何创建、执行和修改程序？
Tinker 提供一个对象列表（也称为“快照窗口”），用于列出对象及其对应的数据描述。（例如：object = Block-A；数据描述 = (Above To-Block)）
要执行一个操作，用户输入函数名，然后从 Tinker 的对象列表中选择其参数。
用户显式确定函数的参数。
Tinker 支持程序的增量开发。用户可以先演示一个简单情况，随后再演示更复杂的情况。Tinker 会提示用户提供一个用于区分这些情况的测试。
程序通过输入 Lisp 表达式来执行。通过演示定义的函数调用方式与内置 Lisp 函数相同。对象列表可以被编辑，或者生成的 Lisp 定义可以作为文本进行编辑。

### 推理
推理：
Tinker 不执行推理。它会提示用户解决任何歧义。在向函数提供参数时，用户从对象列表中选择具有适当数据描述的对象。
示例类型：使用多个示例来定义条件语句和递归程序。
程序构造：变量、条件语句、递归

### 知识
信息类型和来源：Tinker 内置了关于如何构建条件分支和递归程序的信息。

### 实现
机器、语言、大小、日期：Common Lisp、Symbolics 和 Macintosh。
约 200K 字节的源代码，6 MB 应用程序镜像，1979 年。

### 显著特点
也许是最具过程通用性的 PBD 系统，Tinker 特别值得注意的在于其能够从多个示例生成条件语句的能力。Tinker 还有一种独特的方法来处理演示过程中导致错误的表达式，而不会中断程序开发。

![](img/51caaf34f55bf35295cd6b52b928f8ff_88_0.png)

- mc: 清除内存
- mr: 从内存中检索
- m+=: 添加到内存

# 预测计算器
Ian H. Witten

### 引言

让普通用户无需学习正式编程方法即可使用计算机的某些功能的一种方式，是通过给出任务执行的示例，而不是通过过程规范来定义任务。本章总结了一份 1981 年关于电子计算器的提案，该计算器允许从按键序列的初始部分交互式地推断迭代计算 [Witten 81]。目标是构建一个部分自编程的设备。预测计算器于 1981 年在 PDP-11/40 计算机上实现。它旨在作为演示，而不是面向普通用户的实用工具，且用户界面并未完全打磨。

通过示例以操作方式定义问题的想法是在“query-by-example”数据库检索系统中提出的 [Zloof 77b]，该系统面向没有编程经验且数学知识很少的用户。要指定要检索的内容，你呈现一个应包含的项目示例。该方案说明可以构建有用的交互系统，允许用户通过示例定义非平凡任务。其优势之一是，它使用户摆脱了以人为的顺序形式思考检索问题：相反，他们可以以任何顺序指定链接、条件和约束。

### 图 1. 排序过程的跟踪

```
t:=a(0) s:=0 i:=1 ict<-1 a(i+1)<a(i) s:=i x:=a(i)
a(i):=a(i+1) a(i+1):=x i:=i+1 ict<-1 a(i+1)>a(i) i:=i+1
i<-t-1 a(i+1)<a(i) s:=i s:=x a(i):=a(i+1) a(i+1):=x
i:=i+1 ict<-1 a(i+1)<a(i) s:=i x:=a(i) a(i):=a(i+1)
a(i+1):=x i:=i+1 ict<-1 s:=0 s:=0 i:=1 ict<-1 a(i+1)>a(i)
i:=i+1 ict<-1 a(i+1)>a(i) i:=i+1 ict<-1 a(i+1)<a(i) s:=i
x:=a(i) a(i):=a(i+1) a(i+1):=x i:=i+1 ict<-1
a(i+1)>a(i) i:=i+1 ict<-1 s:=0 s:=0 i:=1 ict<-1
a(i+1)>a(i) i:=i+1 ict<-1 a(i+1)<a(i) s:=i x:=a(i)
a(i):=a(i+1) a(i+1):=x i:=i+1 ict<-1 a(i+1)<a(i) s:=i x:=a(i)
a(i):=a(i+1) a(i+1):=x i:=i+1 ict<-1 s:=0 s:=0 i:=1
i<-t-1 a(i+1)>a(i) i:=i+1 ict<-1 a(i+1)>a(i) i:=i+1
i<-t-1 a(i+1)>a(i) i:=i+1 ict<-1 a(i+1)>a(i) i:=i+1
i<-t-1 s:=0 end
Input: a(0) number of elements to be sorted, minus 1
a(1) ... a(t-1) elements to be sorted into increasing numerical order
```

相比之下，本工作探讨了机器如何从初始子序列中推断严格顺序的信息。

从跟踪中自动推断程序是另一个通过示例指定问题的领域。当特定程序执行的详细跟踪在适当的抽象级别上可用时，程序推断可以很容易。例如，(Biermann 72) 讨论了从示例计算的跟踪中推断图灵机。该问题在高于图灵机指令的层面上更有用地得到解决，(Gaines 76) 给出了图 1 中的编程语言级跟踪，作为执行简单冒泡排序的排序程序示例。图 2 中的流程图可以通过为不同语句分配不同状态并在它们之间绘制顺序链接，简单地从跟踪中推导出来。它是正确且完整的，除了从赋值“i:=1”到测试“i=t-1”的链接，该链接未被那个特定示例演示。然而，这样的跟踪不太可能无误地输入，即使如此，对于普通用户来说，生成它可能也不比为排序过程生成结构描述——一个程序——更容易。不过，跟踪在更有限的领域中可能很有用——本章将展示这一点。





图 2. 从跟踪中形成的程序

![](img/51caaf34f55bf35295cd6b52b928f8ff_91_0.png)

## 通过演示编程计算器

使用交互式计算机时，存在许多情况，很难决定是手动完成一项微小但重复的任务，还是编写程序来完成它。简单的重复算术计算常常面临这种两难。例如，为十几个 x 值绘制 y = x^(1-x) 的图，应该使用手持计算器还是编写 BASIC 程序？前者更简单、更可靠，不会超过 10 分钟。后者可能更快，但可能需要查阅手册来回忆 BASIC 语法的种种怪癖。

预测计算器是一个系统，它悄悄地“监视着用户”，形成动作序列的模型。过一段时间后，它可能能够预测下一个将要按下的键。任何无法预测的键都对应于“输入”。因此，系统最终可以表现得仿佛已为该任务明确编程，等待用户输入一个数字，并模拟适当的按键序列来计算答案。用户必须为这项服务付出代价，因为系统偶尔难免会出错；此外，还必须提供额外的键，以便接受或拒绝预测。

## 示例对话

该设备基于本章开头所示的简单、不可编程的袖珍计算器。构建了一个按键序列的自适应模型。如果任务是重复性的（例如为各种参数值计算简单函数），系统很快就会掌握该序列并自行激活按键。当预测错误时，设想了一个撤销键，使用户可以通过撤销序列中的单个步骤来纠正它（不过，如上所述，界面从未完全完成）。为了让控制权掌握在用户手中，预测会被指示，但在被接受键确认之前不会实际执行。可以想象，在对预测有足够信心后，可以切换到“自由运行”模式，但这未被实现。

图 3–5 给出了这种“自编程”计算器的示例。第一个图显示了 x e^-x 对一系列 x 值的求值。操作员按下的键以普通字体显示；系统预测的键被阴影遮盖。从第二次迭代中途开始，设备表现得仿佛已为该工作明确编程（除了需要反复按接受键或切换到自由运行模式）。它等待用户输入一个数字，并显示答案。常数 1 的预测比前面的运算符稍长，因为系统在预测数字之前需要额外确认（见下文）。只要用户在任何固定常数之前输入可变数据（人们通常都是这样做），就不会在答案达到时让计算器暂停遇到困难：每当它无法预测序列中的下一个元素时，它就会自动停止，这发生在图 3 中每个四次计算的末尾。

图 4 显示了

```
1 + \frac{\log x}{8 \log 2}
```

对各种 x 值的求值。第一行将常数 log 2 存储在内存中。

```
.1 mc m=+ /- + + 1 = exp x mr =
.2 mc m=+ /- + + 1 = exp x mr =
.3 mc m=+ /- + + 1 = exp x mr =
.4 mc m=+ /- + + 1 = exp x mr =
```

图 3. 使用自编程计算器对各种 x 值求值 x e^-x

```
2 log m+=
.0078 log / mr / 8 = + 1 =
.0156 log / mr / 8 = + 1 =
.025 log / mr / 8 = + 1 =
.03125 log / mr / 8 = + 1 =
```

图 4. 对各种 x 值求值 1 + log x / 8log2

```
45 cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 = answer = -2.69858
100 / 4000 x 180 mc undo
= cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 = undo
+ 20 + 2.69858 + undo
=
500 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
1000 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
1500 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
2000 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
2500 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
3000 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
3500 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
4000 / 4000 x 180 = cos x 2 x .9 mc m= .9 x x = + 1 - mr = log x 10 + 20 + 2.69858 =
```

图 5. 求值更复杂的表达式

求值更复杂的是

20 + 10 log [1 + a² - 2a cos 180x/4000] - 10 log [1 + a² - 2a cos 45]

对于 a=0.9，如图 5 所示。由于计算器只有一个内存位置，先计算最后一个子表达式并记下结果是明智的。此计算的结果 (-2.69858) 只需按键两次，系统就会将其视为可预测。在这个初始任务和主要重复计算之间存在一些干扰，用户不得不“撤销”三个建议。

如果做出了错误的建议，由“撤销”指示，系统在未来对该上下文进行预测时会谨慎。任何被撤销的步骤都会从系统的交互模型中擦除，不留其存在的记录。当然，用户（presumably）会在撤销后采取与预测不同的操作，在模型中产生冲突。因此，当相同的上下文再次出现时，不会向用户提供任何预测。但是，系统会在内部监控该上下文中的其自身预测，并在随后做出几个正确预测（但未向用户展示）后，最终会提出其建议。这就是图 5 中每行倒数第二个“+”需要用户按几次的原因。两个序列

```
log x 10 =
log x 10 +
```

在交互中都出现过，但第二个序列的长运行足以导致它最终被使用。

如图 5 所示，输入序列中出现的任何数字都被识别并视为一个单元。为了使跟在数字后的预测能够及时做出并有用，有必要提供一个特殊键来终止每个数字。当然，像“cos”这样的操作，尽管在图中写作三个字母，但已经对应于单个按键，因此不需要终止符。

## 建模技术

系统使用一种极其简单的方法来形成其预测。用户的输入序列由其中出现的重叠 k 元组符号集来表征，对于某个有限上下文长度 k（图 3–5 的示例中 k=4）。符号要么是数字，要么是操作键。例如，图 6 显示了为图 3 的序列存储的 4 元组。

第一行显示序列中的前四个符号，第二行显示从第二个符号开始的 4 元组，第三行从第三个符号开始，依此类推。要使用这些进行预测，每当最后输入的 k–1 个符号与存储元组开头的符号匹配时，就会预测该元组的最后一个符号。例如，如果用户输入“m+= +/- +”，这匹配第三行，因此系统将预测 1。

这种建模技术，称为“长度-k”建模 [Witten 79]，源于上下文建模技术 [Andreae 77]。事实证明，k 元组可以通过将其整理成自动机模型的形式来经济地存储，尽管在现代存储容量下这几乎没有必要。一种更强大、虽然稍微不那么节省空间的预测技术是使用 k 元组上的部分匹配，结合 trie 结构模型（例如 REACTIVE KEYBOARD [Darragh 92] 和 PPM 文本压缩方法 [Bell 90]）；这将是当今实现预测计算器的自然方式。令人惊讶的是，实际实现的这种简单建模技术在实践中表现得如此之好。

为了适应计算器情况，对建模技术进行了修改。对计算器序列的粗略分析清楚地表明，数字和运算符应该被区别对待，因为典型序列由嵌入在运算符固定模板中的不同数字组成。这条规则并非普遍适用，因为固定常数也出现在流中，以及可变输入数据。请注意，图 3 中的常数 1，图 4 中的 8 和 1，以及图 5 中的 4000、180、2、9、9、1、10、20 和 2.69858 都被系统迅速识别为可预测。

为了防止数据值的差异使长度-k 序列失效，使用了两组并行的 k 元组。一组与上面所示完全相同，而另一组将所有输入数字映射到相同的标记 <NUM>，从图 6 得出图 7。

只有当另一个模型未能产生预测时，才使用此模型的预测。例如，当图 3 的第一个预测做出时，第二行上的“+/-”，它是从元组“<NUM> mc m+= +/-”中预测出来的，因为

| .1 | mc | m+= | +/- |
|---|---|---|---|
| mc | mc+= | +/- | + |
| m+= | +/- | + | 1 |
| +/- | + | 1 | = |
| + | 1 | = | exp |
| * . . | | | |
| x | mr | = | .2 |
| mr | = | .2 | mc |
| = | .2 | mc | m+= |
| .2 | mc | m+= | +/- |
| . * . | | | |

图 6. 为图 3 的序列存储的基本模型





<NUM> mc m=+ +/-
mc m=+ + +
m+= +/ + <NUM>
+/- + <NUM> =
* <NUM> = exp
. . .
x mr = <NUM>
mr = <NUM> mc
= <NUM> mc m=
<NUM> mc m= +/-
. . .

图 7. 从图 6 构建的映射模型

实际上下文 ".2 mc m=s" 此前未出现过。此外，系统在预测数字时比预测运算符更为保守。只有当某项出现的前 n 次都正确时，才会进行预测，且 n 对运算符（n=1）和数字（n=2）设置不同。因此，元组 "m=+ +/ + 1" 不用于预测图 3 第二行中的 1，但用于第三行。

除了能够解析符号字符串中的数字并将数字与运算符区分开之外，该系统不包含任何关于计算器或计算序列的知识。例如，它会学习像 "1 1 + + 1 1 + + " 这样的无意义序列，并像对待语法上有意义的序列一样轻易地将其重复出来。（图 5 中出现的序列 "xx" 可能看起来异常；事实上，这是计算器对数字求平方的方式。）该过程完全是词法的，不识别数字模式。例如，在图 3 的序列 .1, 2, 3, ... 中，接下来应该是什么显而易见，但系统无法发现该模式。此外，它不会注意到相同输入数据的多次出现。例如，如果在没有内存的计算器上计算 x exp(1-x)，则需要输入两次 x。建模过程无法利用这种冗余。

计算器序列变化的常见来源是发现完成任务的更简单方法。例如，在图 5 的中途，有人可能决定直接输入 1.81，而不是 ".9 x x = + 1"。在当前示例中，这不太可能，因为后一序列一旦学习后就不会带来惩罚。然而，如果在交互早期就做出简化发现，可能会导致一些错误的预测。

## 结论

该系统说明了如何通过对先前交互的“历史列表”进行系统处理来预测未来的输入。历史列表不是被显式调用，而是被隐式访问，以向用户提供帮助。

尽管建模者对对话的语法或语义一无所知，但该系统却异常成功。例如，当图 3-5 中的三个简短重复问题被串联成一个输入序列时，超过 75% 的序列元素被预测，且不到 1.5% 的预测是错误的。总是有诱惑回顾性地调整系统参数以获得良好性能，当这样做时，几乎 80% 的预测是正确的，错误率低于 0.5%。

预测计算器背后的基本思想已被工程化为一种名为反应式键盘（REACTIVE KEYBOARD）的设备，它通过预测用户接下来要输入的内容来加速与计算机系统的打字通信 [Darragh 92]。显然，与计算器一样，预测并不总是正确，但它们正确的频率足以构成有用通信设备的基础。由于预测是根据用户在当前会话或之前会话中已经输入的内容自适应生成的，因此系统会适应正在输入的任何类型的文本。它已被证明对某些类型的沟通障碍人士非常有用。

## 致谢

非常高兴承认 Brian Gaines、John Cleary 以及尤其是 John Andreea 的影响和鼓励。John Darragh 在 PDP-11/40 计算机上熟练实现了预测计算器程序。

## 预测计算器

| 特性 | 说明 |
|------|------|
| **用途和用户** | 应用领域：计算器 |
| **用户交互** | 用户如何创建、执行和修改程序？用户只需使用计算器即可创建程序。没有特殊的学习模式。除了执行任务之外，唯一的用户交互是在预测器出错时按撤销。通过拒绝预测，用户迫使计算器从该上下文中学习新的预测。 |
| **推理** | 推理：保留所有四标记序列的历史记录（一个标记是数字或运算符）。每当用户输入与记录序列匹配的三个标记时，预测计算器就会预测第四个。（可以使用任何固定值代替“四”）。程序结构：可以要求用户输入任何变化的数据，但不能创建变量（例如，它不识别 "X^2 + 5X" 中的两个 X） |
| **知识** | 信息类型和来源：无语法规则。（例如，如果用户输入的内容，它会很高兴地学习序列 "1 1 + 1 1 + +"） |
| **实现** | 机器、语言、大小、日期：PDP-11/40，1982 年。 |

# 排练编程

- 舞台：
- 空舞台
- 基础剧团
- 控制剧团
- 调试剧团
- 图形剧团
- 时间剧团
- 计算器
- 转换器
- Globs
- 淘金热
- 问候
- 直方图
- 快乐兔子
- 杂乱
- 月亮兔子
- 绘图仪
- 赛道
- 谢谢

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_2.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_3.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_4.png)

基础剧团
基础剧团包含三个最常需要的表演者。第一个是文本表演者，用于显示和操作字符串。它既适用于标题，也适用于制作用户可以按下的屏幕软按钮。还有一个数字表演者，可以进行算术运算，以及一个计数器表演者，可以带前导零格式化，并可以操作 2 到 10 进制。

- 舞台 帮助 重新显示 清除 打印 退出

整个排练世界剧院，左侧显示舞台菜单，所有可用的剧团，以及关于基础剧团的描述性帮助消息。

## 排练世界：排练编程

William F. Finzer
and
Laura Gould

### 介绍

排练编程是一种可视化编程环境，非程序员可以使用它来创建教育软件。它结合了基于计算机的设计环境的许多特性与编程语言的全部功能。在这个图形环境中，重点在于可视化编程：只有可见的事物才能被操作。设计和编程过程包括在“舞台”上移动“表演者”，并通过向彼此发送“提示”来教导它们如何交互。该系统几乎完全依赖交互式图形，并允许设计师立即对其新兴产品做出反应，在开发的所有阶段向他们展示潜在用户将看到的确切内容。

该过程快速、简单且有趣；一个简单的程序可以在半小时内构建完成。最初的 18 个原始表演者集合（每个表演者响应约 70 个提示）可以扩展，因为设计师创建新的复合表演者并教导它们新的提示。

我们开展这个项目的动机是希望将编程能力交给那些了解人们如何学习的人；我们希望在教育软件设计中消除对程序员的需求。排练编程在 Smalltalk-80 编程环境中实现，并运行在一台大型、快速的个人机器上：施乐 1132 科学信息处理器（Dorado）。

### 计算机与直觉

1980 年春天，我们的注意力集中在一个我们称之为“计算机与直觉”的主题上。我们认为，新可用的高分辨率计算机图像，结合对这些图像的交互控制，构成了展示信息和概念的新媒介。

我们特别关注这种交互式计算机图形媒介对教育可能产生的影响。我们还在思考，计算机常被视为改善认知和分析技能的引擎，而由于其卓越的动态图形，其对教育的主要新贡献可能在于增强非分析性的直觉思维，这多么矛盾。

这些想法当然并不新鲜。即使在 15 年前，也有少数有远见的人提出计算机图形将对人类学习产生深远影响。正如布朗和刘易斯在 1968 年所写：“就像书籍支持人类的线性和语言思维一样，机器将支持其图形和直觉思维过程。”（参见 [Dean 68]。）同样，在 1969 年，托尼·奥廷格写道：“计算机能够通过扩展人类的理性和直觉来深刻影响科学，就像望远镜或显微镜扩展人类视力一样。”（参见 [Oettinger 69]。）现在，我们似乎既有软件也有硬件来实现这些愿景。

从这些思考中发展出了一种名为 TRIP 的系统的设计与实现，该系统试图通过操作高分辨率图片，让学生对代数应用问题有直观的理解。（参见 [Gould 82b]。）TRIP 在研究硬件（施乐 Alto）上的 Smalltalk-76 系统中实现（参见 [Ingalls 78]），设计花了大约两个月，实现花了四个月。它以工具包的形式构建，以便教师可以轻松添加新的速率-时间-距离问题；它包括一个图表检查器、一个动画包、一个表达式求值器和一个广泛的帮助系统。





计算领域的专业人士对我们能在如此短的时间内实现这样一个复杂、通用、图形化、却又强大且有用的系统印象深刻。然而，教育工作者通常对制作一个单一系统需要投入如此多的时间和精力感到震惊，并且在他们看来，结果如此有限。

在我们对 TRIP 进行了试点测试并……之后。由于没有书写，设计师参与的是一个协作性、创造性的过程，对当前制作的投入很少；因此，制作不佳可以快速轻易地被拒绝，而优秀的制作则可以被追求和改进。

## 排练隐喻

一个庞大且支持性的设计环境需要一个强有力的隐喻，使不熟悉的编程概念具有熟悉的现实世界参照物。我们的目标是让该隐喻为设计师提供指导，而不妨碍他们。

Smalltalk 是一门面向对象的语言。这意味着编程的所有基本元素——字符串、数字、复杂数据结构、控制结构和过程本身——都被视为对象。对象通过发送消息与其他对象交互。Logo 是一种只有一个对象（即海龟）的编程语言示例，可以向其发送有限数量的消息，例如 FORWARD 20。Smalltalk 有多种对象，能够响应各种各样的消息。

我们深入 Smalltalk，于是将对象-消息隐喻扩展为戏剧隐喻，其中制作的基本组件是表演者；这些表演者在舞台上通过发送提示相互交互。我们将该设计环境称为排练世界（Rehearsal World），将创建制作的过程称为排练式编程（Programming by Rehearsal）。

在排练世界中，一切皆可见；没有抽象概念，只有可见的事物才能被操纵。设计师与排练世界的几乎所有交互，都是通过（使用鼠标）选择某个表演者或向某个表演者发送提示来完成的。假设设计师有了一个创意的雏形，创建一个排练世界制作包括：

- 通过选择可用表演者的提示并观察其响应来试镜表演者，以确定哪些适合计划中的制作。如果制作涉及让学生使用图片编写故事，设计师可能会选择一个文本表演者和一个图片表演者，因为前者响应 setText: 和 readFromKeyboard 提示，而后者响应 growBy: 和 followTheMouse 提示。
- 复制所选表演者并将其放置在舞台上。
- 通过调整表演者的大小和位置直到达到所需尺寸和所需位置来安排制作位置。
- 通过向每个表演者展示其应对学生（用户）输入或其他表演者发送的提示应采取什么动作来排练制作。
- 将制作存储起来以供日后检索。

纸上的静态文字和图片无法替代与动态交互式计算机设计环境的直接体验。尽管如此，我们仍将尝试通过一个涉及两位新手设计师 Laura 和 Bill 的简单场景，传达使用排练世界的感觉。假设这些设计师对语言课程感兴趣，并希望制作某种单词游戏。我们将跟踪他们的努力，略过他们与排练世界交互的许多细节，以便了解排练式编程本身的一些设计决策。虽然一个人可以很好地同时管理鼠标和键盘，但我们将假设 Laura 负责鼠标，Bill 在键盘上打字。在以下内容中，描述设计师操作的段落已被斜体化。

## 一个场景

![](img/51caaf34f55bf35295cd6b52b928f8ff_105_0.png)

图 1. 控制面板和提示框，显示一条初始帮助消息。角落中的图标是一个橡皮擦。

Bill 和 Laura 从对排练世界的简要介绍中知道，所有表演者都聚集在剧团中，等待为制作中的角色试镜。他们还知道，排练世界包含一个帮助设施，提供关于如何进行的帮助和描述性信息。

Laura 首先从屏幕底部的控制面板中选择 HELP 按钮（参见图 1）。选择 HELP 按钮会导致“提示框”立即填充“过程帮助”，建议设计师可能想要接下来做的事情。当他们最初选择 HELP 时，出现的过程帮助消息说明，他们随时可以获得关于屏幕上所见任何事物的“描述性帮助”。

一切可见事物都能自我描述这一事实是排练世界的一个重要组成部分，也是使其对非程序员可访问的原因。

当他们询问关于 STAGES 按钮的描述性帮助时，他们了解到，如果选择 STAGES 按钮，将会显示一个剧团和制作的菜单。Laura 选择 STAGES 按钮，它向她展示了一个剧团和制作的菜单（参见本章第一页的图）。她在基础剧团中找到了一个想要试镜的文本表演者，以了解它能做什么。Laura 首先要求它描述自身，帮助系统告诉她，如果选择文本表演者，她可以编辑它显示的文本。这种编辑是文本表演者的默认操作。Laura 和 Bill 花了一分钟时间熟悉文本表演者提供的简单编辑器。

图 2. 一个基础剧团，包含一个文本、一个数字和一个计数器，以及文本表演者的类别菜单。

![](img/51caaf34f55bf35295cd6b52b928f8ff_106_0.png)



排练世界使用三键鼠标来指向屏幕上的事物。SELECT 鼠标按钮会导致表演者执行其默认操作。NAME 按钮始终会在光标处显示实体的名称；如果将此名称放入提示符框中，则会出现实体的描述。最后，MENU 按钮会为表演者弹出一个菜单，使设计师能够向其发送提示。在与完成的作品交互时，只使用 SELECT 按钮；也就是说，学生用户不需要 NAME 和 MENU 按钮。

Laura 使用 MENU 鼠标按钮查看 Text 表演者的类别菜单（参见图 2）。某些常用提示位于此菜单顶部，采用小写字母，而其他提示则分组在大写字母的类别下。大多数提示和类别由所有表演者共享。只有菜单底部的类别（**粗体**）专属于 Text 表演者。

| System Browser | | | |
|---|---|---|---|
| Rehearsal-Help | CircleView | initialize & release | magnifyXandY: |
| Rehearsal-Controllers | Picture | displaying | reflectOnAxis: |
| Rehearsal-Browsers | PictureBox View | transformation | reverse |
| Rehearsal-Graphics | PictureController | transformation points | rotateBy: |
| Rehearsal-Control | PictureView | copying | |
| Rehearsal-Edit | Position | Copying | |
| Rehearsal-Troupes | RectangleView | GET & STORE | |
| Rehearsal-Stages | RectangleView | ALTER | |
| Rehearsal-Workshop | instance | class | |
| Kernel-Objects | | | |

```
reverse
self display reverse.
self display NewPicture.
self changed.
```

图 3. 一个 Smalltalk 浏览器，显示 Rehearsal-Graphics 类别、PictureView 类、其 ALTER 类别、该类别中名为 reverse 的消息以及与该消息关联的方法。

在当前的原型形式中，排练世界包含 18 个原始表演者，每个表演者都响应一组标准的 53 个提示以及平均 15 个专属于该表演者的提示。要理解这意味着什么，想象一下拥有一千个保留字的 BASIC。如果没有层次化组织以及设计师浏览该组织的简单方法，这种复杂性将无法忍受。Smalltalk-80 系统提供一个名为 Browser（参见图 3）的窗口，其可视结构反映了系统中对象和方法的层次化组织。在排练世界中，功能围绕表演者组织，表演者被分组为剧团；每个表演者理解的提示被分组为类别。结果是，设计师一次永远不需要扫描太多信息，并且，因为层次结构中每个级别都有不同的屏幕外观，他们永远不会迷失在层次结构中的位置。

我们的新手设计师通过向 Text 表演者发送各种提示来进行排练。Laura 尝试 move 和 resize，并惊喜地发现字体发生了变化，使得文本始终适合表演者的边框。她选择 SET 类别，获得一张提示单，显示与设置文本相关的提示列表（参见图 4）。某些提示（如 setText:）接受参数，这些参数由提示旁边的参数行指示。他们使用帮助系统发现，可以将任何字符串作为 setText 提示的参数。Bill 在参数行上输入 "goodbye"。当 Laura 选择该提示时，"goodbye" 出现在 Text 表演者中。

![](img/51caaf34f55bf35295cd6b52b928f8ff_108_0.png)

图 4. Text 表演者 SET 类别的提示单。字符串 "goodbye" 已输入到其第一个提示的参数行上。

他们通过排练发现，setJumbled 提示会生成文本中字符的随机排列。他们喜欢查看单词重组后可能产生的各种古怪配置，并决定不再探索，而是将制作重组游戏作为他们的第一个设计练习。正如常发生的情况一样，与设计环境本身的交互会带来创意想法。

人们不会期望文本重组是编程语言的基本功能。遇到此类功能需求的程序员会期望编写一个简单的例程。然而，在设计环境中，我们期望能找到大量由环境实现者精心挑选的高级功能，以便设计师的注意力不会从设计任务本身被转移。

Laura 和 Bill 对他们简单制作的最初想法是使用两个 Text 表演者，一个放在舞台上方，另一个放在下方。上方的 Text 将包含要重组的单词，下方的 Text 将充当软按钮（屏幕上的一个按钮，当学生用鼠标选择它时，会导致某事发生）。在此情况下，其操作将导致上方 Text 的重组（参见图 5）。Laura 使用 copy 提示将一个 Text 表演者放置在空舞台上。

任何现有的表演者都可以被复制。因此，每个表演者都充当原型，其他表演者可以从中生成；每个新副本将与其原型具有完全相同的特征。

Laura 和 Bill 使用 resize 提示使 Text 表演者填满舞台上半部分的大部分区域，然后他们复制它，在舞台下半部分制作第二个 Text 表演者（与第一个大小完全相同）。Bill 在其中输入单词 JUMBLE，因为这是他们希望用户看到的内容。完成布局后，他们决定为每个表演者赋予一个描述其目的的助记名称：他们将表演者命名为 JumbledWord 和 JumbleButton。现在他们准备好定义下方 Text 的操作，他们希望它充当按钮。

任何表演者都可以变成按钮。通过将表演者转换为按钮，设计师可以决定当用户选择该表演者时会发生什么。每个类别菜单上的类别之一是 BUTTON；其提示单包含 becomeAButton 提示（参见图 6）。

After Laura sends the becomeAButton cue to the JumbleButton, it no longer responds to selection by providing an editor; instead, it simply flashes. It is now a soft button on the screen, but it has no action. They must show it what to do.

```
-JumbleButton- BUTTON
• becomeAButton
• codeForButtonAction: []
• performButtonAction
```

他们通过使用每个表演者都响应的 codeForButtonAction:[] 提示来做到这一点。Bill 和 Laura 理解，他们需要在方括号之间提供一段代码，以描述当用户选择 JumbleButton 时应发生的操作。他们想要的操作非常简单；他们只希望 JumbledWord 接收 setJumbled 提示。Bill 知道他不需要输入代码；相反，排练世界将“观看”他们向它展示该做什么。

每个参数行左侧有一个表示闭眼的小图标。当 Laura 选择它时，眼睛会睁开，以指示系统确实在观看。

![](img/51caaf34f55bf35295cd6b52b928f8ff_109_0.png)

图 5. 包含两个 Text 表演者的舞台，上方显示重组后的单词，下方充当用户可以选择以导致重组发生的按钮。

图 6. 名为 JumbleButton 的表演者的 BUTTON 类别提示单。参数行上的方括号指示设计师应在其中编写一些代码。

图 7. 通过观看编写的代码，指示 JumbleButton 每次被用户选择时应执行的操作。

![](img/51caaf34f55bf35295cd6b52b928f8ff_110_0.png)

学习编程语言的两个重大障碍是掌握语言的语法和学习词汇。在排练世界中，设计师很少需要知道语法或词汇，因为大部分代码编写是通过观看完成的。当眼睛睁开时，设计师排练一个表演者，系统会记录这次排练。排练世界的观看功能，结合鼠标驱动的界面，意味着设计师需要输入的代码非常少。设计师知道代码是否正确，不那么多是通过阅读它，而是通过观察舞台上产生的效果是否是所期望的。

Laura 发送 codeForButtonAction:[] 提示后立即，她可以选择新定义的按钮以查看其是否按预期行为。每次她选择 JumbleButton 时，它都会闪烁，JumbledWord 会重组其文本。

在传统编程环境中，程序员在编程模式（以输入代码为主导活动）和运行模式（进行测试）之间来回切换。在排练编程中，设计师不会感觉到从一种模式到另一种模式的任何转变。

尽管他们的制作非常简单，Laura 和 Bill 决定为其编写文档。他们已经为两个 Text 表演者赋予了适当的名称：JumbledWord 和 JumbleButton。他们使用帮助系统获取 JumbledWord 的默认注释，并将其编辑得更具体（参见图 8）。





![](img/51caaf34f55bf35295cd6b52b928f8ff_111_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_111_1.png)

Figure 8. 每个 Text 演员关联的默认注释（顶部）以及仅关联到名为 JumbledWord 的演员的编辑后注释（底部）。

当设计师创建新的制作和新的演员时，Rehearsal World 会变得更加复杂。默认的描述性帮助消息可以由设计师通过简单编辑提示框中出现的内容并选择 ACCEPT 按钮来更改。这为为制作、演员和提示提供描述性注释提供了一种快速而愉快的方法。

![](img/51caaf34f55bf35295cd6b52b928f8ff_111_2.png)

Figure 9. 一个名为 Jumble1 的舞台，带有一个菜单以及其 STORE 类别的提示单。

我们的两位设计师制作他们的第一个乱序游戏所花的时间比阅读关于它的内容还要少。尽管他们对如何使游戏更有趣且具有教育价值有一些想法，但他们决定存储目前为止已实现的内容。必须指示舞台本身来执行存储。舞台有自己的类别菜单，其中一个类别是 STORE。他们将他们的努力存储在名为 Jumble1 的名称下（参见 Figure 9）。

设计环境中提供的任何固定功能集都永远不会令人满意；设计师总会遇到该集的局限性并希望拥有更多功能。舞台理解提示这一事实暗示了 Rehearsal World 中可扩展性的一种机制：每个舞台都可以转换为新的演员，每个舞台都可以学习新的提示。需要新类型演员的设计师可以通过在舞台上聚合现有演员、向该舞台教授一些适当的新提示，并将结果转换为新的演员来构建一个。

设计师可能希望聚合演员的情况有很多：几个演员作为逻辑和空间单元在一起；一组演员将在一个制作或多个不同的制作中反复使用；一个制作非常复杂，创建新的演员允许将整个问题分解为更小的问题。

Figure 10. 一个名为 Jumble5 的改进游戏，它从 Jumble1 演变而来。

![](img/51caaf34f55bf35295cd6b52b928f8ff_112_0.png)

Bill 和 Laura 的乱序游戏经历了四次修订，直到最终变成 Figure 10 中所示的样子。这个改进的游戏包含四个 Text 演员和一个 Number 演员。底部的大 Text 仅用于向学生提供反馈。标记为“New Word”的 Text 已被转换为按钮；其按钮动作是从 List 中选择一个新的秘密单词，并在顶部的 Text 演员中以乱序形式呈现。这个演员也被转换为按钮；其按钮动作是对自身重新乱序。重新乱序的次数由旁边的 Number 演员显示。舞台中央的 Text 演员由学生编辑，学生将在那里输入答案。每次更改该 Text 时，都会导致答案与秘密单词进行核对并提供合适的反馈。它通过其更改动作来完成此操作。

当演员以某种根本方式发生变化时，例如 Number 演员更改其值或 Text 演员更改其文本，它会执行其更改动作。演员的默认更改动作是不执行任何操作，但设计师可以为任何演员定义此动作。某些其他演员有其他可能的动作：Repeater 演员有一个重复动作，List 演员有一个选择动作，Traveler 演员有一个移动动作。

在 Jumbles 游戏中，Laura 和 Bill 使用 List 演员来保存秘密单词列表。由于他们不希望用户看到 List，因此将其放置在侧台（参见 Figure 11）。

虽然所有内容都应该对设计师可见，但并非所有内容都应对制作的用户可见。侧台可以容纳等待登台的演员、像秘密单词列表这样的数据结构，或者计算中使用的临时变量。

一个非常简单的游戏随着我们的设计师实现它而成长和繁荣，随着他们对自己正在做的事情的新理解，以及尝试它的用户和其他设计师的需求和兴趣而发生变化。它变成了人们希望与之互动并从中获得对英语拼写规则基础更直观理解的真实事物。

![](img/51caaf34f55bf35295cd6b52b928f8ff_113_0.png)

Figure 11. Jumble5 游戏的侧台，显示一个 List 演员，其中当前秘密单词被选中。

## Rehearsal World 之下——通过活板门

Rehearsal World 在某些方面可以被视为可见的 Smalltalk。尽管我们最初的意图是消除在 Smalltalk 级别进行编程的需要，但讽刺的是，Rehearsal World 为初学者 Smalltalk 程序员提供了一个极佳的入口点。设计师可以穿过 Rehearsal World 的活板门；在下面，他们将找到 Smalltalk-80 编程环境的所有工具。在那里发现的一个 Rehearsal World 工具称为 Performer 工作坊。它看起来像是一个简化的 Smalltalk 浏览器，并提供了一种中级机制，用于创建新的原始演员和定义新的提示。

每种演员都有一个对应的 Smalltalk 类，它是 Performer 类的子类。Smalltalk 的继承机制允许子类继承 Performer 类的消息接口。每个制作都对应 Stage 类的一个子类。当设计师存储一个制作时，Rehearsal World 定义 Stage 类的一个新子类。有趣的是，舞台与演员非常相似，以至于 Stage 类实际上是 Performer 类的子类。

![](img/51caaf34f55bf35295cd6b52b928f8ff_114_0.png)

Figure 12. 一个舞台，上面暂时放置了一个 Debugger 演员，以便设计师可以观察每个连续动作的代码。

当设计师创建新的演员时，Rehearsal World 定义 Performer 的一个新子类，并编写该类用于布局和提示所需的适当附加方法的代码。因为 Rehearsal World 编写的代码与程序员编写的代码无法区分，所以可以在 Performer 工作坊或 Smalltalk 浏览器中检查和修改它（参见 Figure 3）。Smalltalk 有两个重要特性在 Rehearsal World 中不存在。第一是能够创建对象层次结构。在 Smalltalk 中，当构建一种新类型的对象（即类）时，通常通过定义最类似于新类的现有类的子类来构建它。这样，新类可以继承大量所需的行为。在 Rehearsal World 中，没有类的概念。想要创建与现有制作相似的新制作的设计师可以修改现有制作，并以不同的名称存储。这种方法的一个主要弱点是，对第一个制作所做的修改不会自动反映在修改后的制作中。相比之下，对 Smalltalk 类所做的修改会自动反映在其子类中。Smalltalk 与 Rehearsal World 之间的第二个区别是，在 Smalltalk 中，类与该类的实例之间存在区别。类是抽象；对象始终是某个类的实例。一个类可以有任意数量的实例。对类所做的任何更改都会立即反映在其所有实例中。在 Rehearsal World 中，没有抽象，因此也没有类。一切都是可见的。任何演员都可以作为原型，通过复制来获得新的演员。失去的是将对原件所做的更改自动反映在副本中的能力。

通常，程序越早显示出出了问题的迹象，程序员就越容易诊断问题。Rehearsal World 中的设计师发现，错误会非常快地显现出来，因为几乎所有状态信息都是可见的，并且从一个演员到另一个演员的控制流对眼睛来说相当明显。尽管如此，偶尔也会出现设计师无法轻易解释舞台上某些行为的情况。在 Programming by Rehearsal 中，帮助以另一个演员（即 Debugger 演员）的形式出现似乎是合适的（参见 Figure 12）。

## 调试

当 Debugger 放置在舞台上时，它会拦截演员执行的所有操作，显示它们的代码，并等待设计师指示它继续。由于制作的操作因此被暂停，设计师可以使用任何正常的 Rehearsal World 活动（例如打开提示单和发送提示）来调查问题的原因。可能启动的其他操作会被放置在 Debugger 的队列中以供以后执行。

Rehearsal World 一个直观上令人愉悦但不正确的模型是：每个演员都独立于其他演员进行自己的工作，除非它需要另一个演员来回答问题或做某事。演员将像现实世界中的人一样，能够独立行动但通过请求进行交互。你可能会认为，动画会很容易，因为每个演员都有自己在屏幕上移动的规则。在这个我们称之为每个演员一个进程模型的模型中，每个演员基本上都有自己的处理器供私人使用。当演员需要共享资源并协调这种共享时，麻烦就来了。多年来，已经开发出几种处理这些问题的方案。

## 动画与多进程





## 工作中的设计师

我们针对每个表演者一个进程所引入的问题所采取的解决方案是：允许每个用户操作启动一个单一的独立进程，该进程要么运行至完成，要么（如同动画一样）在无限循环中继续。在任何给定时间，单个制作中可以运行任意数量的不同进程。（除此之外，屏幕上同时可以有多个舞台，每个舞台运行自己的进程）。这一每用户操作一个进程的模型迄今已被证明既直观又强大，尽管我们认为这是一个需要进一步研究的领域。

由于Rehearsal World是一个原型系统，很少有设计师有机会尝试使用它。第一个实际使用该系统的是Joan Ross，一位来自密歇根大学的课程设计师。Joan使用Picture和Turtle表演者创建了许多有趣的制作。她帮助我们调试系统，并在为试点研究做准备的过程中了解如何在各个层面上改进它。我们花了一个月时间回应Joan根据她的经验提出的问题，然后邀请了旧金山州立大学数学系的课程设计师和教职人员Dan Fendel和Diane Resek，为期三天的访问，看看他们能在Rehearsal World中创造出什么。他们是非常有经验的设计师，熟悉交互式计算机图形的强大功能，但他们不是程序员。

我们向他们展示了系统，45分钟内Dan和Diane就接手并亲自使用了Rehearsal World。他们首先研究了我们制作的一个关于概率的简单制作，并很快提出并实现了一些改进。他们通过查看表演者的按钮动作和变化动作（无论是在舞台上还是在幕后）来了解其工作原理。到第一个下午结束时，他们已经将其转变为一个与我们最初的探索性活动只有微弱相似之处的游戏。在此过程中，他们试用了Texts、Numbers、Lists和Repeaters以发现其功能，处理了一些舞台布局问题，通过观察编写了相当多的代码，并理解了按钮动作、变化动作和重复动作。

![](img/51caaf34f55bf35295cd6b52b928f8ff_117_0.png)

第二天早上，Dan和Diane离开机器花了一个小时，用文字和铅笔进行设计。在这个设计会议过程中，他们通过讨论教学问题以及应通过何种幻想来传递这些问题，完善了他们关于分数游戏的初步想法。他们还考虑了在拟议的游戏中需要哪些Rehearsal World表演者。这个幻想涉及一个充满金粉的洞穴。他们将洞穴的天花板设想为一组不规则的钟乳石，将地面视为铺有瓷砖。学生的任务是用一把垂直的扫帚在这个洞穴中扫过，一次扫过一块地板瓷砖，试图尽可能多地收集金粉，同时绝不能让扫帚触碰天花板。扫帚会在每次移动前由学生指定的某个分数比例伸长或缩短。例如，如果学生将分数编辑为2/1，扫帚移动时就会变高两倍。

图13. GoldRush游戏及其复杂的幕后，显示幕后表演者比舞台上的更多。

他们还有其他设计标准。他们希望每次选择START按钮时游戏都能以不同的方式配置自身，并且他们还希望让设计师能够轻松指定一个简单的洞穴（带有宽阔的地板瓷砖和天花板变化很小）或一个困难的洞穴。他们希望得分以可用金粉的百分比表示；他们希望如果学生将分数设得太大且扫帚触碰天花板，会发生某种灾难。他们决定将他们的制作命名为GoldRush（见图13）。

我们认为这个描述对于一个初始项目来说相当令人难以承受，因为我们原本期望他们着手进行类似前面描述的Jumble Game水平的事情。他们没有从玩具示例开始练习，而是在只有一天经验后就着手进行一项现实世界的任务。我们担心他们选择的任务对于他们在剩下的两天内完成来说太困难了。

到午餐时间，他们已经弄清楚如何使用海龟绘制地板。他们说：“我们需要一个Floor Director来负责绘制地板，”并在幕后放置了一个标记为FloorDirector的按钮以此目的。他们使用同样的策略创建了一个CeilingDirector、一个Checker来测试扫帚是否触碰天花板，以及一个DisasterDirector来负责触碰时应发生的事情。某些表演者可以说，已经变成了可见的过程。他们自己发明了这种策略，受到Rehearsal World对按钮的强调所引导。

在这些幕后的导演旁边，他们放置了导演完成任务所需的表演者。这些表演者承担变量的角色；由于Rehearsal World中的一切都必须可见，所有变量都必须由表演者表示。通过以逻辑方式分组他们的表演者，他们可以轻松调试程序，只需选择一个按钮（如CeilingDirector），然后观察舞台上和幕后发生的情况即可。

他们的下一个任务是实现扫帚（为此他们使用了一个Rectangle）、START按钮和MOVE按钮。START按钮的动作只是导致FloorDirector和CeilingDirector执行它们的按钮动作。MOVE按钮的动作是首先移动扫帚，然后要求Checker确定扫帚是否触碰天花板。如果是，它要求DisasterDirector执行其动作。如果不是，Checker计算得分。他们甚至还没有设计灾难这点无关紧要；他们正在使用自顶向下编程技术，意识到可以稍后返回并用任何他们想要的内容替换DisasterDirector的空代码块。

到当天结束时，FloorDirector和CeilingDirector都已正常工作，他们可以将扫帚移动到洞穴中。他们开始计划想要构建到START按钮按钮动作中的随机性。

第二天，他们制作了一个可由用户编辑的分数，由两个Numbers和两个Rectangles组成，一个充当Numbers之间的线，另一个充当框架。这看起来和工作都很好，但他们很快发现，处理四个独立表演者而不是一个统一的表演者是一个巨大的缺点：每当他们决定分数大小不正确或位置不对时，就必须相应地调整大小或移动四个表演者。

因此，他们感到需要创建一个新的Fraction表演者，他们通过在一个空舞台上放置两个Numbers和一个用于中心线的Rectangle来实现这一点。由于其他表演者需要使用这个Fraction表演者的分子和分母的值，他们教会了这个舞台新的提示getNumerator、getDenominator和getValue。然后他们指示它将自身转换为一个名为Fraction的新表演者，并立即在他们的制作中使用了它。

到第三天结束时，他们有一个可运行的游戏，可以响应，他们喜欢，但仍需改进。

又花了一天时间用于添加新功能。添加了一个名为Parts的Number表演者，可由用户编辑；其变化动作是显示扫帚被分成指示的部分数量。这个额外的设计源于他们与制作的交互；如果他们完全从纸质草图工作，可能不会想到这个改进。

然后他们邀请了研究中心的其他人来玩。虽然它是为三年级学生设计的，但我们的同事发现这个游戏很有趣，很好玩。





玩。他们对游戏的质量印象深刻，尤其是设计师并非程序员，却在短短几天内实现了如此复杂的东西。

最终，我们找到了一些合适年龄的儿童作为学生；他们也喜欢玩这个游戏，并花了很多时间试图获得满分。Diane 现在计划在旧金山州立大学使用 Rehearsal World 设计作为原型重新实现 GoldRush，但将其修改为在不同硬件上运行，这些硬件可能包括彩色显示并具有不同的指针机制。

## 研究问题

我们与设计师的经验让我们相信，关于如何让非程序员也能使用计算机能力的一般想法是正确的。我们相信，交互式图形程序应该并且可以在交互式图形编程环境中构建。我们相信，对于此类程序，某种可视化、空间化的编程最终将取代当前编写文本代码行的过程。尽管如此，关于可视化编程的本质，我们仍有许多未解的问题。

Rehearsal World 的一个重要方面是一切都可见：只有可见的东西才能被操作。因此，设计师不需要像大多数编程环境那样进行抽象思考，而是始终进行具体思考，选择特定的表演者，然后选择特定的提示，再观察提示的即时效果。我们知道，该系统初始可访问性很大程度上归功于这种具体、可视化、面向对象的方法。我们不知道的是它的不足之处。

随着设计师创建越来越大、越来越复杂的制作，他们可能会发现将一切（甚至临时变量）都实例化为表演者形式很麻烦。屏幕空间和视觉复杂性方面存在问题。将一大组表演者折叠为单个新表演者的能力解决了其中一些问题，这个新表演者可以做得非常小，同时仍保留其原始功能。这不仅有助于节省空间，还有助于将制作分解为重要的部分。

虽然初学者设计师受益于具体性，但更有经验的设计师将受益于能够用更一般、更抽象的术语思考。所有表演者都响应一大组常见提示，这一事实引导他们用一般术语思考；通过操作 Lists 和 Repeaters，他们被引导用抽象术语思考。然而，构建需要访问大量数据的制作等可能仍然困难。在某种程度上，具体性可能成为障碍而非优势。我们知道，“观察”功能对初学者非常重要，使他们能够在不学习语言的情况下编写代码。但它实际上非常简单，绝不是“按示例编程”；它不采用任何概括，而只是记录表演者收到提示（可能带有参数）的文本记录。同样，如果 Rehearsal World 提供了更强大的观察功能，能够进行某种形式的按钮概括，高级设计师可能会被引导进行抽象思考而非具体思考。

在 Rehearsal World 中，按钮动作和变化动作是表达所有表演者交互的主要机制。少数表演者，如 Repeater、List 和 Traveler，还有其他特殊动作。设计师发现这些动作非常自然，到目前为止，用这些术语描述他们的需求没有困难。然而，Rehearsal World 并未为设计师提供为新表演者创建新类型动作的设施，这未来可能成为问题。

Rehearsal World 以非常自然的方式支持多进程，以至于我们的设计师在中断当前工作去做其他事情时，对这种设施的存在并不感到惊讶。然而，我们很少有设计师在制作中使用多进程的经验，并预计会出现各种概念和机械方面的困难。

设计师以过程化的方式表达动作，指示表演者在特定条件下发送提示。我们好奇设计师将如何处理基于约束的 Rehearsal World，在其中表演者之间的关系以应始终保持为真的条件来表达（例如，一个 Number 的值应始终是另一个 Number 的两倍）。我们希望从事类似设计环境的研究人员探索这些问题。

## Rehearsal World

### 用途与用户

| 应用领域 | 教育工作者的设计环境 |
| 预期用户 | 非程序员的教育软件设计师 |

### 用户交互

用户如何创建、执行和修改程序？
对象具有按钮动作和变化动作。
要指定对象的行为方式，用户可以为这些按钮和变化动作创建程序。虽然可以通过编写 Smalltalk 程序来完成，但也可以指示 Rehearsal World“观察”然后执行一个动作。系统会记录与该动作对应的 Smalltalk 代码。
通过创建新表演者和教授新提示来支持软件的增量开发。

### 推理

推理：无推理
程序构造：
支持分配在对象被单击或以某种方式更改时调用的函数。
但只能记录单个动作。无法通过演示获得任何编程构造。

### 实现

机器、语言、大小、日期：Xerox Dorado，Smalltalk-80，1984。

SmallStar 程序图标、其包含的程序以及程序中操作数的数据描述表。

![](img/51caaf34f55bf35295cd6b52b928f8ff_124_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_124_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_124_2.png)

# SmallStar：桌面隐喻中的按演示编程

Daniel C. Halbert

### 简介

SmallStar 是 Xerox Star 办公信息系统的一个可运行模拟，添加了按演示编程功能。我在 1980-1984 年期间作为博士研究的一部分开发了 SmallStar；我的动机是使用户能够对其使用的系统进行编程。

SmallStar 表明，按演示编程可以成为应用软件的一个有价值且实用的补充。在本章中，我将描述 Star 和 SmallStar 系统，以及用户如何在 SmallStar 中通过演示创建程序。SmallStar 引入了数据描述的概念，用于描述运行通过演示记录的程序时要使用的数据。我将解释数据描述的动机及其用法。我还将展示 SmallStar 如何允许通过编辑记录的程序的逐字稿来添加条件和迭代。最后，我将讨论 SmallStar 的一些用户测试，并总结这项研究的结果。

在我的原始研究中，我使用了“按示例编程”这一术语。本书使用“按演示编程”表示相同的含义，我将在本章中使用该术语。

### 按演示编程

提供按演示编程的系统满足两个关键标准：

- 用户通过使用执行任务时会发送给系统的相同命令来编写程序以完成特定任务。用户在系统的用户界面中进行编程。
- 用户通过给出程序应该做什么的示例（演示）来编写程序，使用实际数据。

当我最初开始开发 SmallStar 时，很少有软件应用程序使用按演示编程。各种文本编辑系统提供了“宏”功能来记录编辑器命令序列；Emacs [Stallman 87] 是一个很好的示例。按演示编程也曾与打字机脚本命令语言一起尝试 [Waterman 78] [Faught 80a] [Faught 80b]。然而，这些系统有限，只能记录相对简单的程序。

开创性的 Pygmalion 系统（第 1 章）和 Tinker 系统（第 2 章）展示了按演示编程更复杂的用途，说明了它如何用于通用编程系统。Pygmalion 使用一种特殊的可视语言，通过直接操作来执行操作。Tinker 使用 Lisp 作为其基础编程语言。这些系统假设用户具有一定的编程知识，并不针对任何特定应用。

我心中有不同的用户群体。我想表明，按演示编程可以被非程序员的应用软件用户广泛理解和使用。通过按演示编程，他们可以自动化日常工作中执行的重复性任务。

### Xerox Star 系统

SmallStar 基于 Xerox Star 系统。Star 是展示按演示编程实用性的理想起点：它是一个通用办公系统，提供文本和图形编辑、归档、打印、邮件、表单处理和数据库功能 [Smith 82a] [Smith 82b]。Star 也很有趣，因为它具有图形化、直接操作的用户界面；它开创了桌面隐喻和图标的使用，并率先在商业上使用鼠标作为指针设备。





![](img/51caaf34f55bf35295cd6b52b928f8ff_127_0.png)

图 1. Star 桌面。

图 1 显示了一个典型的 Star 桌面。桌面上的图标包括文档、文件夹、文件抽屉（远程文件服务器上的目录）、打印机以及收件箱和发件箱。每个图标都有一个名称。即使内容不同，两个图标也可能具有相同的名称。在图 1 中，一个文档和一个文件夹已被打开；它们的内容显示在两个窗口中。

Star 文档可以包含文本和图形、表格（带有命名列和编号行）以及字段，即文本中存储数据的命名区域。

在桌面顶部是一行消息区域，用于显示错误和信息性消息。在消息区域右侧是一个带有三条水平线的小框，指示该位置有弹出菜单可用。

四个键盘命令可应用于几乎所有 Star 对象。这些通用命令是 Move、Copy、Delete 和 Properties；它们适用于当前选定内容。要删除一些文本，需选择文本并按 Delete 键。要复制文档，用户选择文档，然后按 Copy 键。鼠标光标会变成一个小文档图标。然后用户通过在桌面上或（例如）文件夹上单击鼠标来放置副本；后一种操作会将副本插入文件夹中。

按 Properties 键会弹出一个对话框，显示当前选定内容的属性，并允许更改属性。例如，如果选定了一个段落，按 Properties 键将显示一个描述该段落页边距、行间距等的对话框。

这段描述远远无法充分体现 Star 的优点，Star 在推出时功能之丰富令人惊叹。即使在今天，其无缝集成也令人羡慕。用户不将其视为不同应用程序的集合，而是将其视为一个强大的多功能整体。

## Star 中的用户编程

Star 提供了一种名为 Cusp（Customer Programming 的缩写）的编程语言，以便用户可以自动化其特定应用程序的流程。Cusp 的命令涵盖了 Star 功能的一部分，但并非全部；某些在 Star 中可以手动完成的任务无法在 Cusp 中编程。在下面的典型 Cusp 示例中，CreditBalance 是文档中一个字段的名称。

```
IF CreditBalance > 0 THEN
MOVE THE Document WHOSE NAME IS “Please Pay” TO
THE Printer WHOSE NAME IS “Gutenberg”;
```

Cusp 程序可以放入 Cusp 按钮中，该按钮位于文档内，并在被按下时执行程序。

SmallStar 是 Star 系统部分功能的重新实现。修改 Star 以添加演示编程是不切实际的。因此，我使用 Smalltalk 编程系统构建了 Star 的简化版本。尽管 SmallStar 缺少 Star 的许多功能，但它实现或模拟了文档、文件夹、文件抽屉、打印机、文本编辑、表格和字段。SmallStar 的窗口和属性表是 Star 中相应功能的简化版本。

![](img/51caaf34f55bf35295cd6b52b928f8ff_129_0.png)

图 2. SmallStar 桌面。

图 3. 将命名文档移出文件夹的程序。

![](img/51caaf34f55bf35295cd6b52b928f8ff_130_0.png)

SmallStar 还添加了 Star 没有的功能。最值得注意的是，它有程序图标和按钮，用于保存通过演示编写的程序。图 2 显示了一个典型的 SmallStar 桌面。

## 录制程序

我设计 SmallStar 录制机制的开销要低，以便用户尽可能容易地录制一个临时程序来执行某些重复性任务。要在 SmallStar 中通过演示编写程序，用户要求系统记录其操作。用户通过打开程序图标或按钮，并在生成的窗口中按 Start Recording 命令来启动录制过程（参见图 3）。Start Recording 命令也可以从关闭的程序图标或按钮的弹出菜单中调用。启动录制后，用户执行要录制的任务的操作。任务完成后，用户调用 Stop Recording 命令。

SmallStar 不仅记录程序，还以人类可读的形式显示生成的转录文本。图 3 显示了一个包含非常简单程序的程序窗口。如果在程序录制期间窗口是打开的，SmallStar 会在执行用户操作时将其添加到程序转录文本中。

转录语言类似英语，并受 Cusp 启发。它对用户施加的非自然语言语法或语义很少。小型图形符号代表图标和其他 Star 对象，例如文本选择、表格组件等。转录语言旨在阅读，而非编写；用户不能在不调用录制机制的情况下编写程序。

SmallStar 仅记录导致状态更改的用户操作，不记录对 Star 对象的简单选择。例如，当图标被选择并删除时，SmallStar 只记录 Delete 操作，而不是先记录图标的选择，再记录 Delete。SmallStar 的早期版本确实将 Select 记录为一种操作，但 Select 操作始终对程序的运行是多余的；它们使转录文本更长，但对读者来说并不更清晰。

用户可以以简单的方式编辑生成的程序，即在程序的任何点录制新步骤，或删除现有步骤。此类编辑可能导致程序无法执行，但 SmallStar 不会尝试确保能够运行编辑后的程序。

要执行录制的程序，用户在程序窗口中按 Run，或从程序图标或按钮的弹出菜单中选择 Run。也可以使用 First Step（从头开始）和 Step（继续单步）命令对程序进行单步执行。如果程序在运行时遇到错误，它会停止，显示错误消息，并指示是哪条语句导致了错误。

## 确定用户意图

用户在通过演示创建程序时会对某些数据对象进行操作，但不一定会告诉系统如何或为何选择了该数据。用户出于以下几种原因之一选择数据对象：

- 该对象是常量：每次运行程序时都应使用同一个对象。
- 该对象是由程序中先前的操作（例如复制）创建的。
- 该对象只是程序中的占位符；它是一个参数。每次运行程序时，用户（或调用程序）都会提供要使用的对象。
- 该对象是根据其某些特征选择的。

正是最后一种可能性在提供演示编程的系统中造成了最大的麻烦。用户可以选择一个对象，但系统可能完全不知道用户为何做出该选择，因为用户未将其意图传达给系统。

在像 Star 这样的直接操作系统中进行演示编程时，这个问题尤其严重。在使用基于文本的命令语言的系统中，用户可能希望删除所有以 ".BAS" 结尾的文件，可以通过输入类似 "delete *.BAS" 的内容来实现。然而，在直接操作系统中，用户可能只是从列表中选择所有以 ".BAS" 结尾的文件并将其删除。假设列表包含文件 A.BAS、LETTER.TXT 和 A1.BAS。用户会选择 A.BAS 和 A1.BAS，然后将其删除。用户从未给出要删除文件的显式搜索模式。系统可以猜测，但模式可能是 "*.BAS"、"*.*BAS"，甚至 "A*.*"。系统无法确切知道用户的意图。

该问题可以用系统的 *intensional*（基于描述选择）和 *extensional*（基于直接引用选择）能力来表述。在使用基于文本的命令语言的系统中，用户更可能给出 intensional 规范（如 "*.BAS"），这些规范描述所需数据对象的显著特征。在直接操作系统中，用户通过指向对象以扩展方式指定大多数数据对象。

因此，在直接操作系统中通过演示录制的程序通常指定不完整。用户已选择了一些数据，但做出选择的计算（搜索、模式匹配等）是在用户脑中完成的，并未传达给系统。然而，这对用户来说似乎很自然，因为这正是用户手动执行任务时所做的。

用户必须以某种方式将缺失的 intensional 信息传达给系统。一种常见方法是使用归纳推理技术。系统检查用户的选择，并尝试得出关于用户所选数据的结论。用户可能会进行多个示例，而不仅仅是一个。系统会注意示例之间的差异和共同点，并尝试确定用户的意思（Bauer 79）[Biermann 76b]。

归纳推理可以工作良好，但如果可能的解释数量很多，用户可能需要提供许多示例。用户甚至可能无法仅通过提供示例就使其意图明确无歧义。例如，考虑上面示例中给出的文件列表。如果用户在一个示例中删除了 A.BAS，在另一个示例中删除了 A1.BAS，用户的意图仍然是模糊的，因为可以从这两个示例中推导出多种不同的搜索模式。

## 在 SmallStar 中指定意图

上面给出的示例说明了归纳推理的基本问题。系统可以猜测用户的意思，但不能确定。它无法读取



## 数据描述

在 SmallStar 中，对数据对象的一种基于意图的描述被称为 *数据描述*。数据描述是 SmallStar 中“通过示例编程”操作的基础。它们允许用户指定在运行程序时 SmallStar 应该使用哪些数据的意图。

SmallStar 程序（如图 3 所示）由操作（如 **移动** 和 **复制**）和操作数（如程序中列出的文档和文件夹）组成。操作数不直接引用数据对象，而是指向数据描述。SmallStar 程序中没有常量。每个数据对象都有一个对应的数据描述。数据描述是可编辑的；用户可以在录制程序后更改它们。

在录制程序时，系统会为每个新引用的对象创建一个数据描述。系统会为对象选择一个合理的默认描述。该选择是固定的，不会根据所给示例而改变。例如，SmallStar 始终假设图标是因其名称而被选中的。在 SmallStar 的早期版本中，用户在录制程序时必须指定选择。这被证明是分散注意力且具有侵入性的，因此我采用了在录制期间做出默认选择的当前技术。

图 3 中的程序包含对程序录制期间创建的两个不同数据描述的引用。一个描述指定名为 "Negotiations" 的文件夹；另一个是针对名为 "Treaty" 的文档。SmallStar 最初选择了按名称指定这些图标的描述。但是，用户后来可以更改这些描述，以按其他标准选择图标。

在程序录制期间，会为用户引用的所有对象创建描述，包括间接引用的对象。例如，如果用户选择文件夹中的一个文档，SmallStar 会同时为文件夹和文档创建数据描述。通往对象路径上的每个项目都会被包含，路径上的描述会被链接。因此，在图 3 中，文档的描述包含对包含它的文件夹描述的（不可见）引用。当程序运行时，SmallStar 会在名为 "Negotiations" 的文件夹内查找名为 "Treaty" 的文档。

如果对象在程序中被使用多次，则不会为该对象的每次使用创建新的数据描述。相反，对该对象的第二次及后续引用都指向同一个数据描述。如果用户选择数据描述的一个使用位置，则该描述的所有其他使用位置都会以灰色轮廓显示。在图 3 中，"Negotiations" 描述的第一次使用被选中，其其他使用位置被高亮显示。

当 SmallStar 程序运行时，它使用数据描述来查找程序所需的数据对象。第一次引用数据描述时，SmallStar 会搜索与描述匹配的对象，并记住该对象。如果多个对象匹配描述，则任意选择一个。对同一描述的后续使用会跳过搜索过程，直接使用已找到的对象。

数据描述的重用是一种基本启发式。如果用户多次引用同一个数据对象，系统会假设这些用途在意图上是相关的；它不会假设对同一对象的第二次使用是偶然的。此启发式效果很好。用户很少会为完全不同的目的引用同一个对象。但是，会出现例外，并且有办法可以绕过此启发式。例如，假设用户录制一个程序，在两台打印机上打印两份文档，并在给出示例时使用同一台打印机打印这两份文档。随后，用户可能希望使用同一程序在不同打印机上打印。用户可以编辑程序，将打印机的第二次使用更改为引用一个新的、独立的描述。相反，也有办法将两个不同的操作数合并，使它们使用同一个描述。

## 数据描述表

如前所述，用户可以在 SmallStar 创建数据描述后对其进行更改。要查看和编辑数据描述，用户选择使用该描述的程序中的一个操作数，并按下属性键。将打开一个类似于属性表的窗口，称为描述表。用户可以查看详细描述，并根据需要对其进行更改。如果

![](img/51caaf34f55bf35295cd6b52b928f8ff_135_0.png)

图 4. 文档数据描述表。

用户更改了描述，程序记录中对该描述的引用将随之改变以反映新描述。

为每种数据对象提供了多种不同类型的描述。选项在描述表中列出。某些类型的描述采用各种参数，这些参数也会列出。不适用的选项会置灰。例如，图 4 显示了一个文档的数据描述表。主要描述选项列在 Choose using 项中；它们是名称（NAME）、位置（POSITION）、提示（PROMPT）和任意（ANY）。

如果选择 NAME，系统会查找名称与 Name Pattern 参数中给出的模式匹配的文档。模式可以是简单的文本字符串（此处为 "Treaty"），也可以是 "Chapter*" 这样的模式，它将匹配任何名称以 "Chapter" 开头的文档。由于图标名称不必唯一，Version 选项通过允许用户指定日期和时间信息来进一步缩小可能性范围，以限定文档内容上次更改的时间。

如果选择 POSITION，用户可以选择文件夹中的 FIRST 或 LAST 文档。桌面上的位置定义不明确（没有标记的网格），因此仅当文档位于文件夹等容器内时，才会显示此选项。

## 图 5. 将文件夹中的第一个文档移出的程序。

![](img/51caaf34f55bf35295cd6b52b928f8ff_136_0.png)

PROMPT 要求 SmallStar 在程序运行时提示用户选择一个文档。这使得文档成为程序中的一个参数。可编辑的 Prompt 项指定提示时使用的文本。

最后，ANY 指定用户不在乎选取哪个项目。对于单个项目，这并不十分有用，但我稍后将展示如何使用此选项来指示集合迭代。

考虑使用描述表的示例。假设用户想要编写一个程序，将 "Negotiations" 文件夹中的第一个文档移出。当用户首次录制程序时，SmallStar 会录制图 3 所示的程序，该程序按名称指定文档 "Treaty"；这是默认设置。用户必须更改此描述以反映其意图。为此，用户在程序中选择 "Treaty" 的描述，打开其描述表，将描述从 NAME 更改为 POSITION，并确保 Position 设置为 FIRST。用户按下 Done 后，数据描述会更改，程序记录会更新。生成的程序如图 5 所示。

如前所述，数据描述提供了一种多示例归纳推理的简单替代方案，尤其是在多个示例不便或无法演示的系统中。在 SmallStar 的用户测试期间，我发现数据描述对用户来说很容易理解。

数据描述的一个问题是，数据对象的可能描述是从有限的可能性菜单中选择的。在 SmallStar 中，我尝试在每个描述表中涵盖多种可能性，但这些选项绝非详尽无遗。用户可能希望使用描述表未涵盖的某些描述。





绕过此问题的一种方法（在 SmallStar 中未实现）是扩展描述表，以允许指定新描述。但是，必须提供某种方法来为新类型的描述编程搜索算法。如果系统足够强大，搜索可以通过演示来编程。但这在许多系统中（包括 SmallStar）并不总是可能的。可能需要提供其他编程语言。不幸的是，用户必须学习该语言。能够在系统用户界面中通过演示进行编程的优势，将因此受到损害。

迄今为止，我一直在讨论通过演示编写直线程序。然而，计算机的大部分能力来自其重复操作并根据某些测试选择要做什么的能力。SmallStar 提供了编写执行集迭代的程序循环的功能，以及向通过演示记录的程序添加 if-then 条件的功能。在这两种情况下，用户都在程序记录后通过编辑程序，将这些内容添加到直线程序中。

## 控制结构

### 集迭代

要生成一个对一组数据对象进行迭代的程序，SmallStar 用户首先记录一个对集中单个元素进行操作的示例。当我描述数据描述的工作原理时，我说数据描述会搜索与给定描述匹配的单个数据对象。实际上，数据描述生成与描述匹配的所有对象的集合。在直线程序中，只使用集合中的第一个对象。但是，用户可以轻松地将程序转换为对匹配数据描述的所有项目进行操作。

例如，请再次考虑图 3 中的简单程序，该程序将名为“谈判”的文件夹中的单个文档移出。假设用户想要移出“谈判”文件夹中的所有文档。用户将首先记录一个仅将一个文档移出文件夹的程序。生成的程序将类似于图 3。然后，用户将编辑文档的数据描述，在描述表中选择 ANY 选项（参见图 4）。用户更改描述表后，程序将如图 6 所示。当此程序运行时，文档的数据描述将生成一个包含文件夹中所有文档的集合，因为任何和所有文档都匹配该描述。但是，在用户向程序添加循环之前，程序只会移动集合中的第一个文档。

要编辑程序以添加循环，用户选择构成循环体的语句，并从程序窗口的弹出菜单中调用“重复...”。所选语句将被包装在循环中，并且转录将被更新。添加循环后的程序如图 7 所示。

在图 7 中，循环语句已存在，但要迭代的集合尚未指定；因此有一个标记为“–在此处填写–”的空白空间。然后，用户通过在程序中选择“谈判–任意”文档描述，按下“移动”或“复制”键，并将结果放入“–在此处填写–”空间，来指示哪个描述将生成迭代集。最终程序如图 8 所示。

现在对“谈判–任意”数据描述有两个引用：一个在“重复”语句中，另一个在“移动”语句中。选择其中一个将突出显示另一个。有趣的是，没有类似于典型 for-each 构造中发现的迭代变量。例如，没有类似于“For each document D in Negotiations do Move D to the Desktop”中的“D”的变量。数据描述既替代了变量，又描述了迭代集。

![](img/51caaf34f55bf35295cd6b52b928f8ff_139_0.png)

图 6. 将任何文档移出文件夹的程序。

![](img/51caaf34f55bf35295cd6b52b928f8ff_139_1.png)

图 7. 向程序添加集迭代循环。

![](img/51caaf34f55bf35295cd6b52b928f8ff_139_2.png)

图 8. 将所有文档移出文件夹的程序。

### 条件语句

将集迭代添加到通过演示记录的程序中很容易。程序中仍然只有一条路径。条件语句更加困难。条件语句意味着程序中存在分支；程序运行时，程序的某些部分可能不会执行。这意味着在给出示例时，用户可能没有包含最终程序中的某些必要部分。

为了解决这个问题，一些通过演示编程的系统要求用户提供多个完整示例。用户记录覆盖程序中所有备选路径的不同示例，并指定在路径之间进行选择的谓词。我没有为 SmallStar 选择这种方法。相反，用户记录一个单一的直线程序，然后对其进行编辑以添加 if-then 样式的条件语句。初始示例中未记录的程序步骤会在需要时通过记录额外操作稍后添加。这省去了为备选程序路径构建和记录完整示例的工作。

考虑一个简单的示例。用户收到一份填写好的邮寄表格（图 9），该表格将打印并在邮件室中使用。

通常，物品通过四等邮件寄送。但是，如果物品重量小于一磅，则通过一等邮件寄送。用户希望编写一个程序来自动执行此策略。

为此，用户首先编写一个程序，无条件地将邮寄表格中“类别”字段中的“四等”更改为“一等”，然后打印表格。然后，用户选择应有条件执行的语句。图 10 显示了该程序，并选中了这些语句。

使用程序窗口中的弹出菜单，用户将语句包装在 if 语句中。编辑后的程序如图 11 所示。

用户尚未指定 if 语句的谓词。用户选择谓词（–在此处填写– = –在此处填写–），并打开其属性表。然后，用户选择邮寄表格中 **重量** 字段的内容并调用 **创建描述** 命令。创建的描述是“邮寄表格-重量-全部”；它指定 **重量** 字段中的所有文本。用户将此描述作为第一个操作数放入属性表中。用户将第二个操作数更改为“1”（一磅），最后将运算符从“=”更改为“<”。生成的属性表如图 12 所示。

```
Mailing Form
Close
Order #123
Eliza P. Doolittle
London, England
Weight (pounds)
0.75
Fourth-class mail
```

图 9. 邮寄表格。

```
Program
Close Start Record'g Stop Record'g 1st Step Step Run
Program
Open Mailing Form.
Delete Mailing Form Class Fourth.
Type in: 'First' at beginning of Mailing Form Class.
Close Mailing Form.
Move Mailing Form to Mailroom Printer.
```

图 10. 添加条件语句之前的邮寄表格程序。

```
Program
Close Start Record'g Stop Record'g 1st Step Step Run
Program
Open Mailing Form.
If -fill this in- do:
  Delete Mailing Form Class 'Fourth'.
  Type in: 'First' at beginning of Mailing Form Class.
Close Mailing Form.
Move Mailing Form to Mailroom Printer.
```

图 11. 邮寄表格程序。条件语句尚未填写。

图 12. 邮寄表格程序中条件语句的属性表。

![](img/51caaf34f55bf35295cd6b52b928f8ff_142_0.png)

图 13. 完成的邮寄表格程序。条件语句已指定。

![](img/51caaf34f55bf35295cd6b52b928f8ff_142_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_143_0.png)

图 14. 计算器窗口。

当用户关闭属性表时，程序会发生变化，如图 13 所示。

条件属性表仅允许进行简单比较。要构建更复杂的谓词，用户可以使用一个经过增强、带有关系运算符和布尔运算符的特殊计算器（图 14），然后使用 if 语句测试结果。

SmallStar 仅提供 if-then，不提供 if-then-else 条件语句。if-then-else 必须通过测试谓词的否定来模拟。由于一次只能记录条件语句的一个分支，用户必须在稍后记录另一个分支中的步骤。

SmallStar 对条件语句的支持是足够的，但并不完全令人满意。用户必须决定哪些程序步骤将有条件地执行。此外，在程序中记录新步骤可能需要对 SmallStar 数据对象进行额外设置。

### 其他控制结构

SmallStar 不提供 while 循环或过程调用，但两者都可以轻松添加。对于过程调用，主要问题是如何传递参数。在调用程序中，用户可以选择要传递的数据对象；在被调用程序中，数据描述表可以指定对象是过程参数。





## 用户试用

为了证明编程演示法可以被典型的 Star 用户使用，我对 SmallStar 与五名用户进行了非正式用户试用。我向每位用户演示了系统，并要求每位用户想一个通过演示来编程的任务。如果用户想不出任务，我会建议一个任务。然后每位用户都尝试为该任务录制程序。用户通常都能成功，有时只需少量指导。这些用户试用绝非受控实验，但它们既指出了 SmallStar 的成功之处，也暴露了其问题。

## 结论

创建 SmallStar 的研究对编程演示法的研究做出了若干重要贡献：

- SmallStar 表明，将复杂的编程演示法添加到功能丰富的商业软件系统中是可行的。
- 在像 Star 这样的直接操作系统中，用户通常以外延方式指定数据对象。但是，当用户通过演示编写程序时，必须向系统传达其意图。SmallStar 使用数据描述来指定这种内涵信息。本质上，Star 缺乏一种基于意图的指定对象的方法。SmallStar 通过提供数据描述添加了这种机制。这种缺陷并非 Star 所独有。其他系统在与编程演示法配合使用时可能需要类似的机制。
- 如果编程机制为用户提供了录制程序的可读静态表示，则可以通过在录制后编辑程序来添加控制结构。

有关 SmallStar 的更多信息可在我博士论文 [Halbert 84] 中找到。它详细介绍了 SmallStar 的演变过程，包括早期版本和死胡同。

SmallStar 展示了如何将复杂、实用的编程演示法添加到功能丰富的最终用户商业软件系统中。我希望未来的研究人员和软件设计师能在其工作中发现其思想和技术的用处。

## SmallStar

应用领域：办公信息系统

目标用户：非程序员的应用软件用户

### 用途和用户

### 用户如何创建、执行和修改程序？

### 用户交互

用户通过指示系统开始录制用户操作来创建程序。录制的程序以脚本语言显示，其中包含各种对象类型的图标，例如文件夹和文本选定内容。

用户可以运行程序，也可以一次一步地逐步执行。

用户可以通过删除步骤或录制新步骤来修改程序转录。SmallStar 不检查生成程序的有效性。

### 推理：

### 推理

无推理。

SmallStar 为录制期间使用的每个对象选择一个初始数据描述。该选择是固定的，不会根据示例而变化。SmallStar 可以显示一个描述表，列出对象的备选数据描述，以便用户选择合适的描述。

### 程序结构：

变量（通过数据描述）。如果一个对象在程序中出现多次，则对它的所有引用都使用相同的数据描述。

可以手动将集合迭代和条件语句添加到录制的程序中。

### 信息类型和来源：

### 知识

每种对象类型的固定合理且有用的备选数据描述集合。该集合并非详尽无遗。最可能的选择用于初始数据描述（例如，按名称选择文档）。

机器、语言、大小、日期：Xerox Dorado，Smalltalk-80，1984。

### 实现

| 项目 | 值 | 范围 |
| :--- | :--- | :--- |
| MouseWatcher0328 | NIL | (NIL NIL NIL NIL) |
| CondVb10317 | NIL | (97 212 56 36) |
| S -> CondVb10317A2 | -1 | (100 236 49 12) |
| + CondVb10317A4 | -1 | (97 212 56 12) |
| IterVb10306 | NIL | (93 176 63 84) |
| S -> IterVb10308A1 | - 星期一* | (104 248 42 12) |
| + IterVb10308A2 | - 星期二* | (100 236 49 12) |
| + IterVb10308A3 | - 星期三* | (93 224 63 12) |
| + IterVb10308A4 | - 星期四* | (97 212 56 12) |
| IterVb10308A5 | - 星期五* | (104 200 42 12) |
| + IterVb10308A6 | - 星期六* | (97 188 56 12) |
| + IterVb10308A7 | - 星期日* | (103 176 63 12) |
| S -> WhiteRect03055 | - 8 | (93 176 64 84) |
| GrayRect0304 | - 62405 | (86 169 78 88) |
| BlackRect0303 | - -1 | (71 154 78 98) |

![](img/51caaf34f55bf35295cd6b52b928f8ff_146_0.png)

DONE 32833

| | | | |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |

返回时机？

- 移除先前设置的返回
- 当活动值设置为任意值时
- 当设置为特定值时
- 当其值发生变化时
- 当变化超过阈值时
- 当交互完成时

# Peridot：通过演示创建用户界面

Brad A. Myers

### 简介

Peridot 于 1987 年完成，是最早将编程示例法与推理作为用户界面一部分的程序之一。Peridot 的成功似乎激发了许多其他编程示例法应用。本章概述了 Peridot 中使用编程示例法的情况。有许多其他文章涉及其他方面 [Myers 86b] [Myers 87a] [Myers 90b] [Myers 91e]，完整系统在一本书中有所描述 [Myers 88]。

Peridot 是一种用于创建图形化、高度交互式用户界面的实验工具。Peridot 的主要目标之一是允许非程序员创建这些界面。为了实现这一目标，Peridot 使用可视化编程、编程示例法、约束和合理推理技术。Peridot 是在作者于多伦多大学攻读博士学位期间开发的。

本文摘自文章：Brad A. Myers。“使用编程示例法、可视化编程和约束创建用户界面。”ACM 编程语言与系统事务刊。第 12 卷，第 2 期，1990 年 4 月，第 143-177 页。

Peridot 代表 Programming by Example for Real-time Interface Design Obviating Typing，是在 Xerox 1109 Dandelion 工作站上用 Interlisp-D 实现的工作原型。Peridot 可以创建多种交互技术（有时称为“小部件”），它们是用户界面的低级组件。这包括大多数类型的菜单、属性表、轻触按钮、单选按钮、滚动条、二维滚动框、百分比完成进度指示器、图形电位计、滑块、窗口的图标和标题行控件以及许多其他内容。因此，Peridot 可以创建几乎所有 Apple Macintosh 界面，以及许多新界面，例如同时使用多个输入设备的界面。Peridot 还创建了其自身的用户界面。

为高度交互式用户界面设计的两个最重要组件是图形呈现以及图形因鼠标和其他输入设备而发生变化的方式。不幸的是，以前的用户界面创建工具没有充分解决这些组件。为了让用户界面的图形部分易于指定，Peridot 允许用户界面设计师使用特殊绘图包绘制用户界面应有的外观图片。为了指定用户界面应如何与鼠标配合工作，Peridot 允许设计师移动鼠标并切换其按钮。在此过程中，Peridot 为界面及其与实际应用程序的连接生成代码。然而，生成的代码不仅仅是设计师操作的转录，因为这无法提供足够的功能。例如，弹出菜单可能设计有一组特定的字符串，但相同的代码应适用于任何字符串列表。因此，Peridot 创建参数化过程，其中界面的部分可以取决于参数的值。例如，菜单的大小可以调整为正好围绕字符串。Peridot 使用一些简单的人工智能技术来推断图形和鼠标应如何基于参数的实际值发生变化。

为了以直接操作方式 [Shneiderman 83] 创建交互技术，Peridot 要求设计师为每个参数提供示例值。例如，在创建菜单时，设计师将提供要在菜单中显示的示例字符串列表。使用编程示例法，Peridot 从给定示例中概括以创建通用过程。由于程序是使用图形



技术，Peridot 也可以被归类为可视化编程系统。约束是由系统自动维护的关系，在 Peridot 中以两种方式使用。图形约束将各种图形对象绑定在一起，因此当其中一个发生变化时，其他对象会自动更新。数据约束用于确保当任何特殊变量（称为活动值）更新时，图形对象会随之更新。

## 相关工作

由于编程用户界面既困难又昂贵，创建工具来协助这项工作的努力日益增加。有时，这些工具只是创建界面组件的低级过程库。可能存在显示菜单、屏幕按钮、滚动条等的过程。在这种情况下，该库通常称为“用户界面工具包”，其示例是 Macintosh Toolbox [Apple 85]。

一些用户界面工具还帮助创建和管理这些低级组件。这些更高级别的工具通常称为“用户界面管理系统”（UIMSs）[Myers 89a] [Olsen 87] [Pfaff 85]。许多 UIMSs 允许以图形方式指定用户界面呈现的一部分。例如，Menulay [Buxton 83] 允许设计师在屏幕上放置文本、图形电位计、标志性图片和轻量按钮，并查看应用程序运行时最终用户将看到的确切内容。Menulay 可以创建的界面本质上是一系列大部分为静态帧，其中用户可以操作的部分预先手动编程。因此，Menulay 允许不需要会编程的设计师在屏幕上布局界面。使用类似技术的现代系统包括大多数界面构建器，例如 NeXT Interface Builder。

这些系统仅限于使用图形技术来指定图片和用户界面元素的位置和大小（例如，菜单的位置以及在哪里放置哪种类型的轻量按钮），但 Peridot 是第一个允许以图形、非文本方式指定元素外观和动态行为的系统。

Peridot 通过吸纳许多可视化编程和示例编程系统的思想来支持这一点。

“可视化编程”是使用图形来创建计算机程序 [Myers 90a]。“示例编程”（按我的定义）是系统从用户提供的示例值中进行概括。许多可视化编程和基于示例的编程系统已被设计为向非程序员提供编程能力。例如，Rehearsal World（第 4 章）使用舞台的隐喻，允许用户通过连接预先存在的“角色”（由图片表示）来创建教学程序。

与 Peridot 最相关的可视化编程系统也使用示例编程。开创性的系统是 Pygmalion（第 1 章），它支持使用图标进行编程。SmallStar（第 5 章）允许最终用户对 Star 办公工作站的原型版本进行编程。编程时，用户只需进入编程模式，执行要记住的操作，然后退出编程模式。这些操作在用户已熟悉的系统实际用户界面中执行。由于系统不使用推理，用户必须区分常量和变量，并显式添加控制结构（循环和条件语句）。这是在演示完成后，通过编辑程序的文本表示来执行的。

Peridot 通过使用推理来扩展这一想法，以避免对文本程序表示的需求——系统从示例中猜测概括。许多之前试图从示例中推理的系统都不成功，因为领域太过通用。例如，一个系统 [Shaw 75] 试图从输入/输出对的示例生成 Lisp 程序。示例编程在有限领域中更成功，例如生成编辑器宏 [Nix 83] 和对图片的简单转换 [Maulsby 89a]。

Peridot 的另一个重要组件是使用约束 [Leler 88]，约束是对象和数据之间的关系，即使在对象被操作时也必须保持。Peridot 使用两种约束。图形约束将一个图形对象与另一个关联，数据约束确保图形对象与数据值具有特定关系。

![](img/51caaf34f55bf35295cd6b52b928f8ff_151_0.png)

图形约束的想法最初用于 Sketchpad [Sutherland 63]，Thinglab [Boring 79] [Boring 81] 及其后代 [Boring 86a] 扩展了 Sketchpad 的思想，以提供带约束的通用编程。Juno [Nelson 85] 添加了约束的文本视图和定义约束的图标技术。Peridot 中的约束，以及包括 Apogee [Henry 88] 和 Grow [Barth 86] 在内的一些其他系统，是单向的。这意味着对于任何属性，最多只能有一个计算其值的公式。其他系统，包括 Sketchpad、Thinglab 和 Juno 使用多向约束，这意味着属性可以有多个公式，或者约束表达式可以针对引用的任何对象求解。多向约束通常需要复杂的约束满足算法，可能无法为高度交互的用户界面足够快速地运行 [Boring 86b]，而像 Peridot 中的单向约束使用更简单的实时算法。

图 1. 使用 Peridot 创建过程时使用的窗口。顶部两个窗口显示参数和活动值，以及每个参数的示例值。大型中心窗口显示正在创建的用户界面。下方窗口显示来自 Peridot 的提示和错误消息。右侧的代码窗口是可选的，主要用于调试 Peridot 本身。设计师使用左侧的 Peridot 命令菜单获取所有命令。菜单的顶部包含最常用的命令。菜单和滚动条是使用 Peridot 创建的。

## Peridot 概述

数据约束确保图形对象与数据值具有特定关系。数据约束的一个示例是圆的直径与全局变量的值相同，因此如果设置了变量，圆的大小会发生变化。这些用于进程可视化系统 [Foley 86]，该系统受数据库管理系统 [Buneman 79] 中“触发器”和“警报器”的影响。它们也类似于 GRINS [Olsen 85] 中的“控制”值，不同之处在于它们是通过示例而非文本进行编程的，并且可以立即执行而无需等待编译。

Peridot 中的数据约束只能连接到 *活动值*。活动值类似于过程的参数，不同之处在于当它们的值发生变化时，依赖它们的图形会根据新值自动重新显示。活动值已在人工智能系统和环境中使用，例如 Steamer [Stevens 83]、KEE [Ramamoorthy 87] 和 LOOPS [Stefik 86]。

使用 Peridot 创建界面时，设计师必须首先为将由应用程序调用以使界面出现的过程命名。该过程可以有参数，用于从一次调用到另一次调用会更改但界面运行期间不会更改的界面方面，例如菜单中的字符串。约束将确保界面适当反映所提供的参数值。设计师还指定与过程关联的 *活动值*，这些值控制运行期间会更改的部分，例如鼠标悬停的特定字符串。数据约束将确保反馈图形（例如反向视频矩形）显示活动值所引用的项目。

图 1 显示了运行 Peridot 时的典型配置。顶部窗口显示过程的参数及每个参数的示例值。参数下方是过程使用的活动值。左侧菜单用于发出所有 Peridot 命令。该菜单分为两个部分，最常用的命令位于顶部。中心窗口显示生成的用户界面。底部窗口用于打印错误消息和提示设计师。右侧窗口显示 Peridot 为该过程创建的代码。该窗口主要用于调试，因为设计师无需查看或使用代码即可在 Peridot 中执行任何操作。实际上，正常的窗口配置甚至不显示此窗口，如图 2-b 所示。




在设计师创建用户界面时，Peridot 会不断尝试猜测各个部分之间如何相互关联，以及如何从示例中进行推广。因为任何推理系统偶尔都会猜错，Peridot 采用三种策略来防止错误推理。首先，Peridot 始终会在提示窗口中打印一条消息来询问设计师猜测是否正确；其次，推理结果可以立即看到并执行；第三，如果推理有误，可以撤销。

## Peridot 实际应用示例

演示使用 Peridot 创建用户界面有多简单的最佳方法是通过一个示例进行操作。这里将创建一个属性表。其他示例可在其他论文中找到 [Myers 86b] [Myers 87a] [Myers 88]，但要最直观地体会 Peridot 使用有多简单，最好是观看录像带 [Myers 87b]。

要启动 Peridot，设计师在 Peridot 标志窗口中按下鼠标按钮，Peridot 提示窗口将显示（图 2-a）。在此窗口中，设计师输入要创建的过程名称、该过程的所有参数名称和活动值，以及每个参数的示例值。示例过程将由应用程序以单个参数调用：标签列表。

```
Command: Peridot
Welcome to Peridot
Please type a name for the procedure you will create [e.g.: MyMenu] PropSheet
How many arguments do you want for PropSheet? [e.g.: 1]
Now type the name of argument # 1 for PropSheet: [e.g.: Items] Items
How will you want an example value for each argument. Remember to use parentheses if you want a list
e.g.: (Replace Move Copy) and " if you want to include a space (e.g. "Single Item").
Please type an example value for Items
[e.g.: (Replace Move Copy)] Bold Italic Strikethrough Underline Superscript Subscript Inverted)
If you want any values that can change at run time (called active values) then type them next.
You will probably want at least 1 active value to hold the return value.
How many active values do you want for PropSheet? [e.g.: 1] 1
Now type the name of active value # 1 for PropSheet: [e.g.: CurrentChoice]
```

### 图 2-b

![](img/51caaf34f55bf35295cd6b52b928f8ff_154_0.png)

Peridot 随后显示图 2-b 中的菜单和窗口，并允许设计师开始绘制图片。在图 2-b 中，设计师创建了一个灰色矩形来表示按钮的“阴影”。在 2-c 中，设计师绘制了一个黑色矩形来表示按钮的背景，Peridot 注意到该矩形似乎与灰色矩形大小相同，偏移量为恒定的 9 像素。在提示区域，它正在要求设计师确认此约束。（提示区域中提到的“N”和“WRT”是指向对象的闪烁图标。在图 2-c 中，“N”是可见的。）设计师输入 y 表示“是”，Peridot 立即将黑色矩形调整为与灰色矩形完全相同的大小（图 2-d）。如果现在更改灰色矩形的大小，黑色矩形也会随之改变大小，因为已建立一个图形约束，使两个矩形保持相同大小。

### 图 2-c

![](img/51caaf34f55bf35295cd6b52b928f8ff_155_0.png)

接下来，设计师在黑色矩形内绘制一个白色矩形（图 2-e），Peridot 正确推断该矩形应均匀嵌套在黑色矩形内。在图 2-f 中，设计师选择了参数 Items 的第一个元素，即字符串 Bold，并将其用作要显示的字符串。Peridot 推断它位于白色矩形右侧居中。为该字符串生成的代码引用的是第一个参数的第一个元素，无论该参数是什么，而不是引用常量字符串 "Bold"，以便使用参数的任何值都会显示。

### 图 2-d

- 命令
- 圆
- 编辑图片
- 编辑挂件
- 矩形
- 弧
- 三点弧
- URL-属性选择
- URL-返回选择
- URL-更改属性
- 更改字体
- 更改字体
- 设置
- 编辑
- 迭代
- 迭代
- 迭代
- 接受
- 重新接受约束
- 重新接受约束
- 重新初始化
- 刷新
- 选择
- 字符串
- 写入->过程

# 项目 - 粗体 斜体 删除线 下划线 上标 下标 反白

错误信息
黑色矩形 [BlackRect@82]（标记有 AI 键）需要设置
为正确的矩形 [GrayRect@802]（标记有 WRT），并且
偏移量为恒定的 9。
应用此规则？(是，几乎是（是但更改参数），否，退出): yes .................................... 命令已完成

### 图 2-e

- 命令
- 圆
- 编辑图片
- 编辑挂件
- 矩形
- 弧
- 三点弧
- URL-属性选择
- URL-返回选择
- URL-更改属性
- 更改字体
- 更改字体
- 设置
- 编辑
- 迭代
- 迭代
- 迭代
- 接受
- 重新接受约束
- 重新接受约束
- 重新初始化
- 刷新
- 选择
- 字符串
- 写入->过程

# 项目 - 粗体 斜体 删除线 下划线 上标 下标 反白

错误信息
白色矩形 [WhiteRect@80]（标记有 AI 键）需要设置
为正确的矩形 [BlackRect@803]（标记有
WRT），四周边框为 ±1。
应用此规则？(是，几乎是（是但更改参数），否，退出): yes .................................... 命令已完成

### 图 2-f

![](img/51caaf34f55bf35295cd6b52b928f8ff_157_0.png)

### 图 2-g

![](img/51caaf34f55bf35295cd6b52b928f8ff_157_1.png)

接下来，设计师选择迄今创建的所有对象，并指定它们应复制到新位置（图 2-g）。然后设计师编辑第二个字符串以引用参数的第二个元素（图 2-h）。此时，Peridot 注意到设计师在界面中使用了列表的前两个元素，并询问列表的其余元素是否应以相同方式显示，作为对列表中所有元素进行迭代的一部分。设计师确认此操作，其余元素立即显示（图 2-i）。为了执行此转换，Peridot 必须确定哪些图形对象应参与循环，以及它们在每个周期中应如何更改。现在，属性表的表示方面已完成。

### 图 2-h

![](img/51caaf34f55bf35295cd6b52b928f8ff_158_0.png)

### 图 2-i

项目 = (粗体 斜体 删除线 下划线 上标 下标 反白)
选定属性 = (斜体 下划线)
*鼠标*= (-99 -12 - NIL NIL NIL

- 圆
- 编辑图片
- 矩形
- 结构
- 字符串
- 字符串过程
- 字符串替换
- 更改字体
- 更改字体
- 更改字体
- 编辑
- 退出
- 图标
- 图标异常
- 鼠标异常
- 刷新！
- 刷新全部
- 重新初始化
- 选择
- 选择
- 设置光标
- 写入过程

- 粗体
- 斜体
- 删除线
- 下划线
- 上标
- 下标
- 反白

灰色矩形 (GrayRectangle)（标记有 W）和
灰色矩形 (GrayRect804Copy9846)（标记有 N）
初始值为 251，后续值将偏移
0。
这是正确的吗？(是，几乎是（是但更改参数），否) yes:
命令已完成

### 图 2-j

项目 = (粗体 斜体 删除线 下划线 上标 下标 反白)
选定属性 = (斜体 下划线)
*鼠标*= (-99 -12 - NIL NIL NIL

- 圆
- 编辑图片
- 矩形
- 结构
- 字符串
- 字符串过程
- 字符串替换
- 更改字体
- 更改字体
- 更改字体
- 编辑
- 退出
- 图标
- 图标异常
- 鼠标异常
- 刷新！
- 刷新全部
- 重新初始化
- 选择
- 选择
- 设置光标
- 写入过程

这是正确的吗？(是，几乎是（是但更改参数），否) yes:
命令已完成

图标 CheckMark (Icon8079)（标记有 H）似乎按正确顺序更改参数值（标记有 W）
应用此规则？(是，否，或退出):
命令已完成




## Figure 2-k

![](img/51caaf34f55bf35295cd6b52b928f8ff_160_0.png)

接下来，设计师将一个对勾图标居中放置在其中一个框内（Figure 2-j）。这将用于显示哪些项目被选中。为了演示这应该可以通过鼠标选择，使用了“模拟鼠标”图标（参见 Figure 2-k）。真实鼠标无法使用，因为它用于发出 Peridot 命令。模拟鼠标的鼻子放在对勾上并按下中键，并发出 MOUSEDependent 命令，这会导致 Peridot 开始猜测鼠标的依赖关系。由于此示例中只有一个活动值（Selected-Props），Peridot 推测对勾应该依赖于这个活动值。由于该活动值的示例值是一个列表，Peridot 推测允许多个项目，并且列表中的每个项目都应该出现一个对勾。如果活动值的示例值包含单个项目，那么 Peridot 会推测只允许单选。设计师被要求在提示窗口中确认这些推测。然后 Peridot 显示斜体和下划线旁边框中的对勾，因为这些是 Selected-Props 的当前值。最后，设计师被问及按下中键应该切换、设置还是清除所选对象，设计师输入 t 表示切换。用户界面现在已完成，可以使用模拟鼠标进行测试，或者将 Peridot 置于“运行模式”并使用真实鼠标。要设置函数的返回值，选择活动值并执行 Add-Return-Stmt 命令。

The PropSheet procedure that has been created can now be used outside of Peridot as part of application programs. It is parameterized as to the list of items that are displayed, so it can be called with an entirely different list of strings, even if that list has a different number of elements (Figure 2-1), and the return value will be a list of the string selected.

已创建的 PropSheet 过程现在可以作为应用程序的一部分在 Peridot 外部使用。它根据要显示的项目列表进行参数化，因此可以使用完全不同的字符串列表调用它，即使该列表的元素数量不同（Figure 2-1），返回值将是所选字符串的列表。

As shown in the example, Peridot requires that the designer provide examples of typical values for the parameters and active values of the procedure. These values are used to display the user interface while it is being designed. In addition, Peridot automatically guesses from the examples the appropriate graphical constraints and control structures, and how actions depend on the mouse.

如示例所示，Peridot 要求设计师为过程的参数和活动值提供典型值的示例。这些值在设计用户界面时用于显示界面。此外，Peridot 会自动从示例中推断出适当的图形约束和控制结构，以及操作如何依赖于鼠标。

Allowing the designer to work on example data while developing an interface with Peridot is a crucial component, and one of the primary contributors to its success. Otherwise, the designer could not see what the interface would look like. (What would be displayed while designing a menu if there was no list of strings?) The examples allow Peridot to use direct manipulation techniques so the design process is concrete, rather than abstract. The interface seems more like a drawing program, such as Apple MacDraw, than a programming system.

允许设计师在使用 Peridot 开发界面时使用示例数据工作是一个关键组成部分，也是其成功的主要贡献因素之一。否则，设计师将无法看到界面的外观。（如果没有字符串列表，在设计菜单时会显示什么？）示例允许 Peridot 使用直接操作技术，使设计过程具体而非抽象。该界面更像是一个绘图程序，例如 Apple MacDraw，而不是编程系统。

The motivation for this style is that people make fewer errors when dealing with specific examples rather than abstract ideas [Smith 75]. The programmer does not need to try to keep in mind the large and complex state of the system at each point of the computation if it is displayed on the screen. In addition, errors are usually visible immediately.

这种风格的动机是，人们在处理具体示例而非抽象概念时会犯更少的错误 [Smith 75]。如果系统状态在屏幕上显示，程序员不需要试图在计算的每个点上记住系统庞大而复杂的状态。此外，错误通常会立即显现。

This section discusses in detail how Peridot uses Programming by Example.

本节详细讨论了 Peridot 如何使用基于示例的编程。

## How examples are used

Many PBE systems require the user to provide multiple examples in order to generate code. In some cases Peridot infers code from single examples. This is possible because the designer is required to explicitly give a command to cause Peridot to perform the inferencing. For example, the designer issues the MOUSEDependent

## Figure 2-1

- [ ] 自动重复
- [ ] 边缘铃声
- [x] 键击声
- [x] XON/XOFF
- [ ] 自动换行
- [x] 新行
- [ ] 奇偶校验
- [ ] 本地回显
- [x] 屏幕保护
- [ ] 平滑滚动

command to tell Peridot to look at the mouse position and infer the generalization for the operation. For iterations, however, the designer is required to give two examples, and Peridot can therefore usually infer the need for an iteration without an explicit command from the user. For example, in Figure 2-h, Peridot guessed that an iteration was needed since there were two sets of buttons, and two elements of the parameter Items had been used.

command 来告诉 Peridot 查看鼠标位置并为操作推断概括。然而，对于迭代，设计师需要提供两个示例，因此 Peridot 通常可以在没有用户明确命令的情况下推断出迭代的必要性。例如，在 Figure 2-h 中，Peridot 推测需要迭代，因为有两组按钮，并且参数 Items 的两个元素已被使用。

Peridot also allows the designer to demonstrate conditionals that display special graphics and serve as exceptions to the normal way the mouse dependencies work. For example, some items of the menu might be shown in gray if they are illegal, and horizontal lines might replace certain items (as in Figure 3). The designer can demonstrate that special actions should happen when the mouse is over these areas. For example, the reverse video feedback rectangle in Figure 3 will not appear over the items shown in gray or over the lines. These are sometimes called “negative examples” since they show the system what not to do. The conditions under which these exceptions can happen in Peridot are fairly limited, but the graphical response that is shown for exceptions is totally under the control of the designer.

Peridot 还允许设计师演示条件语句，这些条件语句显示特殊图形，并作为鼠标依赖关系正常工作方式的例外。例如，如果菜单中的某些项目非法，可能会显示为灰色，并且水平线可能会替换某些项目（如 Figure 3 所示）。设计师可以演示当鼠标位于这些区域上时应发生特殊操作。例如，Figure 3 中的反馈黑色矩形不会出现在显示为灰色的项目或线条上方。这些有时被称为“负示例”，因为它们向系统展示了不应该做什么。在 Peridot 中，这些例外可能发生的条件相当有限，但为例外显示的图形响应完全由设计师控制。

## How inferencing is used

In order to make Peridot easier to use, it automatically guesses certain relationships. This frees the designer from having to know when and how to specify these relationships. Peridot uses simple condition-action rules [Charniak 85] to implement these guesses. This approach is called “Plausible Inferencing” or “Abduction” in the Artificial Intelligence literature. The condition part of the rules determines whether the rule seems to apply in the current context. As shown in the example, if the condition passes, then the designer is asked whether to apply the rule or not using an English message attached to the rule. If the designer answers “yes” then the action part of the rule is applied, which changes the code of the procedure to add a graphical constraint.

## 推断的使用方式

为了使 Peridot 更易于使用，它会自动推测某些关系。这使设计师无需了解何时以及如何指定这些关系。Peridot 使用简单的条件-动作规则 [Charniak 85] 来实现这些推测。这种方法在人工智能文献中被称为“合理推断”或“溯因”。规则的条件部分确定规则是否似乎适用于当前上下文。如示例所示，如果条件通过，则设计师将被问及是否应用规则，使用附加到规则上的英文消息。如果设计师回答“是”，则应用规则的动作部分，这会更改过程的代码以添加图形约束。

![](img/51caaf34f55bf35295cd6b52b928f8ff_163_0.png)

Figure 3. A menu created using Peridot. The horizontal dotted lines and the gray items are exceptions to the normal way the text is displayed. The feedback black rectangle will not appear over the gray item “Enlarge” or over the dotted lines.

Figure 3. 使用 Peridot 创建的菜单。水平虚线和灰色项目是文本显示正常方式的例外。反馈黑色矩形不会出现在灰色项目“Enlarge”上方或虚线上方。

The rules in Peridot are simple; much simpler than those used in typical artificial intelligence systems. Furthermore, there are only about 60 rules used in all of Peridot. The goal was to see if simple mechanisms would be sufficient, which seems to be true.

Peridot 中的规则很简单；比典型人工智能系统中使用的规则简单得多。此外，Peridot 总共只使用了大约 60 条规则。目标是看看简单机制是否足够，看来确实如此。

Peridot uses rule-based inferencing in four ways: to infer the graphical constraints that relate one object to another, to infer when control structures are appropriate, to differentiate variables from constants, and to infer how the mouse should affect the user interface. The complete set of rules is provided in [Myers 88].

Peridot 以四种方式使用基于规则的推断：推断一个对象与另一个对象之间的图形约束、推断何时适合使用控制结构、区分变量和常量，以及推断鼠标应如何影响用户界面。完整的规则集在 [Myers 88] 中提供。

## Inferring graphical constraints

Peridot infers how the various graphical objects are related to each other. Previous systems that have used constraints, such as Thinglab [Borning 81] and Juno [Nelson 85], have required that the constraints be explicitly specified by the user. This has made these systems difficult to use. Previous picture beautification systems, such as PED [Pavlidis 85], automatically infer a form of constraints, but these systems are not popular because they guess wrong too often, and because it is difficult to determine what the program has done and to repair any damage. One reason that Peridot is more successful is that it guesses correctly more frequently since it only needs to deal with the relationships that are typical in user interfaces, rather than all possible relationships that might be used in a general drawing. If the designer wants other relationships, they can be explicitly specified or, if they occur frequently, a programmer can easily add them to the rule set. Another reason for Peridot's success is that it assumes that guesses will occasionally be wrong. Therefore, it always reports to the designer the rule that it is planning to apply and allows the designer to confirm or prevent its application. This gives the designer confidence that the system is not mysteriously doing strange and possibly erroneous things. In addition, the results of the inferences are always immediately visible (the objects redraw themselves after every rule is applied), so the designer can view the results and see whether they were correct or not.

## 推断图形约束

Peridot 推断各种图形对象之间的关系。以前使用过约束的系统，例如 Thinglab [Borning 81] 和 Juno [Nelson 85]，都要求用户显式指定约束。这使得这些系统难以使用。以前的图片美化系统，例如 PED [Pavlidis 85]，会自动推断一种约束，但这些系统不受欢迎，因为它们经常猜错，而且很难确定程序做了什么以及修复任何损坏。Peridot 更成功的一个原因是它猜对的频率更高，因为它只需要处理用户界面中典型的关系，而不是通用绘图中可能使用的所有可能关系。如果设计师想要其他关系，可以显式指定，或者如果它们经常出现，程序员可以轻松将它们添加到规则集中。Peridot 成功的另一个原因是它假设猜测偶尔会出错。因此，它始终向设计师报告它计划应用的规则，并允许设计师确认或阻止其应用。这使设计师相信系统不是在神秘地做奇怪且可能出错的事情。此外，推断的结果始终立即可见（对象在应用每条规则后会自行重绘），因此设计师可以查看结果并查看它们是否正确。

Another benefit of inferring graphical constraints is that they allow the designer to draw the picture quickly and sloppily and then have Peridot automatically “beautify” it by enforcing the constraints. This technique seems to be faster than using gridding or explicitly specifying constraints, even though Peridot occasionally guesses wrong. The designers that have used Peridot felt that this benefit outweighed the time to answer the questions and correct the occasional erroneous inferences.

推断图形约束的另一个好处是，它们允许设计师快速且粗略地绘制图片，然后让 Peridot 通过强制执行约束自动“美化”它。这种技术似乎比使用网格或显式指定约束更快，即使 Peridot 偶尔会猜错。使用过 Peridot 的设计师认为，这一好处超过了回答问题和纠正偶尔错误推断所花费的时间。

The rules that Peridot applies are specific to the types of the objects drawn. For example, it is more likely for a string to be centered at the top of a rectangle than it is for another rectangle to be. Some of the rules specify all of the geometric properties of an object. Examples of these are that a rectangle is nested inside another rectangle with an even border all around, or that a string is centered vertically to the right of a rectangle. Other rules only constrain some of the properties of an object. For example, one rule might cause the width and left of a rect-

Peridot 应用的规则特定于所绘制对象的类型。例如，字符串居中于矩形顶部的可能性，比另一个矩形居中于顶部的可能性更大。一些规则指定对象的所有几何属性。这些规则的示例是：一个矩形嵌套在另一个矩形内部，四周有均匀的边框；或者一个字符串在矩形右侧垂直居中。其他规则只约束对象的一些属性。例如，一条规则可能会导致矩形的宽度和 left of a rect-



受另一个矩形约束的角度，另一条规则可能通过字符串约束顶部和高度。这两条规则被图 3 中的反馈黑色矩形使用。仅约束对象某些属性的其他规则是它们具有相同的大小（这不约束位置），或者一个居中于另一个内部（对大小没有约束）。一般来说，典型用户界面中发现的大多数简单关系都有约束。目前有 50 条用于推断图形约束的规则。其中，16 条是根据用户测试添加的。由于大多数附加规则是从初始用户添加的，后续用户不需要新规则，因此预计未来需要的新规则很少。

规则表达为简单的 Lisp 表达式，包含测试、约束和用于提示用户的消息字符串。测试天然内置阈值，因此用户无需精确绘制图形。当用户绘制或编辑对象时，Peridot 按顺序遍历规则并尝试每个测试。顺序由对象类型、规则的特异性（约束对象所有属性的规则首先被检查）以及哪些规则最常见来决定。[Myers 88] 显示了所有规则的顺序。

规则的消息部分是用于提示用户是否应用该规则的字符串，如上例所示。如果设计者回答“是”，则应用约束。如果约束有参数（例如对象之间应相距多远），设计者可以回答“几乎”并为参数提供新值。如果设计者回答“否”，则尝试其他规则。对于图形约束，Peridot 几乎总是在三次猜测内推断出正确规则，并且大约 80% 的时间在第一次猜测时就正确。

## 推断控制结构

Peridot 会自动猜测何时适合使用迭代等控制结构。Peridot 中这些推断的标准很简单。每当列表的前两个元素被使用时，就会推断出迭代，如示例（图 2-h）所示。要创建对活动值或参数的依赖，设计者必须在上方窗口中明确选择这些元素之一，然后指定对象的哪个属性依赖于所选元素。Peridot 会自动跟踪这些依赖关系并查找连续元素的使用情况。

当对象依赖于鼠标时，会自动推断条件控制结构，如下文所述。此外，设计者可以通过执行菜单中的命令来明确指定需要条件结构还是迭代结构。

Peridot 决定需要控制结构后，还必须确定哪些图形对象参与其中。如图 2-i 的属性表所示，迭代的每个周期中可以绘制多个图形对象（此处，黑色、白色和灰色矩形以及字符串在每个周期中重复）。为了简化判断，Peridot 要求对象在每个周期中按相同顺序绘制。显然，设计者必须小心按正确顺序创建对象，但复制命令会自动完成此操作。

当前实现中对推断迭代还有其他限制。首先，两组对象必须连续创建。这使得确定周期中包含多少个对象变得容易得多。另一个要求是，来自列表的元素必须是每个周期中绘制的最后一项。同样，这使得实现更加容易，因为它可以简单地计算两个来自列表的项目之间的项目数。如果该元素不是绘制的最后一项（例如，在图 2-h 中，如果字符串在白色矩形之前绘制），Peridot 仍然会注意到需要迭代，但无法自动识别哪些元素参与迭代。在这种情况下，会打印一条消息，要求设计者选择参与迭代的所有项目。Peridot 的用户甚至没有注意到这两项限制中的任何一项，如果适当，移除它们也不难。

## 区分变量与常量

在确定参与控制结构的对象后，Peridot 必须确定对象的哪些属性是常量，哪些会变化。例如，在图 2-i 的属性表中，Peridot 确定字符串的文本值以及矩形和字符串的 y 值应在迭代的每个周期中变化，但其余属性保持不变。其他系统发现从常量推断变量很困难，但 Peridot 的简单机制已取得成功。同样，这是由于领域有限；用户界面中的图形对象通常以简单的方式变化。

Peridot 比较每对对象并确定哪些属性会变化，哪些是常量。对于会变化的属性，Peridot 仅检测简单的差异，包括：

- 按常量变化（例如图 2-i 中矩形的 y 位置）。值之间的差异会添加到每个后续周期。
- 取决于列表的项目（例如图 2-i 中的字符串名称）。每个周期使用列表中的下一项。
- 使用对之间的约束（例如，在图 3 的菜单中，第一个字符串位于矩形顶部，因此会有特殊约束，但每个后续字符串都在前一个字符串下方）。所有第一个项目之后的项目中的约束都设置为引用上一个周期中的相应项目。

Peridot 可以通过查看属性值轻松确定使用哪一种方法。这种简单的策略使推断变得直接。如果 Peridot 检测到控制结构合理但无法计算如何更改对象，则会通知设计者。

为控制结构生成代码时的主要复杂性是确保约束引用正确的对象。当设计者创建示例图时，推断的图形约束引用特定的示例对象。然而，当这些约束泛化为迭代等控制结构时，Peridot 必须确保约束引用适当的对象。例如，在图 2-i 中，每个字符串都必须居中于正确对应矩形的右侧。为解决此问题，Peridot 在运行时执行迭代时生成对象名称，然后基于这些生成的名称构建约束。后来的 Garnet 系统（第 10 章）在约束中使用变量来解决此问题 [Vander Zanden 91a]。

自动推断图形约束也可以归类为区分变量与常量，因为具有约束的对象属性可以变化，而没有约束的对象保持其原始常量值。

## *推断鼠标操作*

Peridot 推断的另一种控制结构是鼠标应如何影响图形。这包括哪些对象应受鼠标影响，以及何时和如何变化。当设计者发出 `MOUSEDependent` 命令时，Peridot 会查看模拟鼠标下方，以确定哪些对象受影响以及鼠标应位于何处才能使操作生效（如图 2-k 所示）。

设计者通过切换模拟鼠标上按钮的状态来指定操作*何时*发生。交互可以在单次或多次按钮按下后（例如双击）开始，并且可以在按钮的按下或释放转换时开始。

接下来，Peridot 推断*哪个*对象应受鼠标影响。通常，它是模拟鼠标下方的对象（如图 2-k 所示），否则设计者可以选择作为反馈图形的适当对象或对象。

接下来，Peridot 推断对象*如何*随鼠标变化。可能性包括：

- 1) 从一组对象中选择一个或多个（例如控制属性表（图 2-k）或菜单（图 3）中选定哪些对象），
- 2) 在固定范围内移动（例如用于滚动条），
- 3) 自由移动或更改大小（例如控制窗口位置和大小），或
- 4) 原地闪烁。

Peridot 通过查看受鼠标影响的图形对象上的约束来猜测哪种情况合适。例如，图 2-j 中的对勾居中于迭代的一部分对象内，因此 Peridot 推断应从迭代中选取项目。如果对象被约束在另一个对象内移动，则 Peridot 推断它应像滚动条一样作为范围操作。否则，Peridot 推断对象应原地闪烁或自由移动。

Peridot 还需要知道交互*在哪里*操作。这通常是鼠标下方的对象（但忽略反馈对象）。然而，如果该对象是迭代的成员，Peridot 会询问用户操作



## 编辑程序

当鼠标位于迭代的 _任意_ 元素上方时，应当发生此操作。

在图 2-k 中，勾选标记交互适用于任何框，而不仅仅是演示时所用的那个示例框。如果“where”的对象不在鼠标下方，用户可以选择它。

为了确认所有这些推断，在选择 MOUSEDependent 命令后，Peridot 会向设计师提出一系列问题。一些额外问题允许设计师指定无法从演示中推断的信息。这包括此交互影响哪个活动值，以及操作是在按住鼠标按钮时持续进行（即，在按钮按下时反馈随鼠标移动，如同菜单中那样），还是仅在按钮按下时发生一次。

另一个问题决定交互是将鼠标下的项目添加到选定集中、将其移除，还是如果不存在则添加、如果存在则移除（切换）。在图 2-k 中，设计师使用了切换，这是默认值。

包括确认推断在内，创建交互需要回答大约八个问题，所有问题均以单字母回答。Peridot 几乎总是能正确猜测交互，因为每个选择的可能性很少，并且这些可能性从演示中很容易识别。

一旦所有属性都确定，就会生成代码，在运行时创建一个特殊的 "interactor" 对象。当鼠标位于正确对象上方时，该对象将等待适当的启动事件，然后适当地设置活动值，这将导致反馈移动。如果需要，设计师可以向此活动值添加应用程序通知过程或过滤器。

由于 Peridot 设计为原型工具，因此支持对界面所有部分进行轻松编辑至关重要。在编辑图形方面时，设计师只需选择图形对象，然后发出编辑命令即可。这些命令允许使用鼠标或键入属性的新值来擦除、复制或更改对象。编辑界面的图形部分就像在 Apple MacDraw 等绘图程序中更改图片一样容易。

编辑控制结构和鼠标交互更为困难，因为它们在屏幕上没有可选择的可视表示。有些系统要求用户学习动作的文本表示形式才能进行编辑（例如 SmallStar），但这并不可取。人们认为，对于非程序员来说，学习一种语言太困难了。因此，Peridot 采用更直接的技术。

在编辑控制结构时，设计师只需选择任何图形对象并发出编辑命令。如果该对象是控制结构的一部分，Peridot 会询问是希望修改控制结构本身，还是希望对控制结构的正常工作方式有所例外。

如果设计师指定应编辑控制结构本身，则 Peridot 会将显示返回到创建控制结构的原始对象。对于迭代，这是原始的两组元素；对于条件，这是原始的一个元素。例如，如果设计师决定更改图 2-i 中框的大小，Peridot 会先将显示恢复到如图 2-h 所示的状态，然后才允许进行编辑。现在，设计师可以使用所有常规编辑命令按需更改图片。编辑完成后，发出 Iteration 或 Conditional 命令以重新调用控制结构。

采用此技术有三个原因。首先，更容易确保设计师的编辑始终合理。否则，如果设计师更改了列表中的第四个项目，这意味着什么？其次，如果控制结构生成多个项目，设计师可能会进行中间编辑（例如从一组中删除对象），这会导致 Peridot 无法一致地显示控制结构。第三，当设计师执行编辑时，控制迭代或条件的列表可能恰好只有 1 或 0 个项目，在这种情况下，迭代将没有两组对象，条件将没有一组对象，因此设计师无可选择。返回到原始的两组对象允许设计师使用所有常规编辑命令，以任何想要的方式完全自由地编辑。

编辑鼠标交互更加困难，因为没有可选择的内容。Peridot 提供两种编辑交互的方式。首先，可以重新演示交互，Peridot 会询问新交互是应替换旧交互还是并行运行。并行运行经常被使用，因为提供两种不同方式来产生相同效果很常见。例如，在滚动条中，按下箭头或上下移动指示器可能会影响同一个活动值。

编辑交互的第二种方式是选择一个活动值并发出 DeleteInteractions 命令。Peridot 随后在提示窗口中打印影响该活动值的每个交互的文本描述，并询问是否应将其删除。

任何允许编辑的系统都会有一定的“粒度”，低于该粒度的项目必须从头重新输入。例如，绘图软件很少允许将矩形编辑为圆形（保留其一些属性）；相反，必须擦除矩形并改绘圆形。同样，Peridot 为鼠标交互选择的粒度是一个完整的交互。由于单个交互很小（例如，在鼠标左键在菜单项上按下时设置活动值），这不应是重大负担。复杂界面通常由许多小交互构成，每个交互定义只需几秒钟。考虑到重新指定的简便性，设计师学习额外编辑命令所增加的复杂性似乎并不合适。然而，如果未来设计师认为这显而易见，那么允许交互的各个部分（活动区域、按钮、动作、异常等）分别编辑也并非太困难。Garnet 中后来的 Lapidary 系统允许使用对话框编辑各个部分（第 10 章）。

## Peridot 评估

很难正式量化 Peridot 可以创建的用户界面范围，因为没有交互技术的全面分类法。非正式地说，通过示例更容易描述 Peridot 的范围：它可以创建几乎任何形式的菜单（单项或多项选中）、属性表、轻触按钮、单选按钮、滚动条、二维滚动框、百分比完成进度指示器、图形电位计、滑块、窗口的图标和标题行控件、动态条形图以及许多其他界面。因此，Peridot 可以创建几乎所有 Apple Macintosh 界面（除使用文本输入的部分外），以及许多新界面，例如同时使用多个输入设备的界面。例如，我的顾问询问 Peridot 是否可以制作一个菜单，其中选中时项目会来回移动（见图 4-a），以及一个窗口，在不同区域按下会导致它从不同侧增长（如 X10 uwm 窗口管理器），Peridot 能够处理这两者。Peridot 可以提供的其他有趣效果包括：按钮在按下时移动以覆盖其阴影，从而使按钮主体看起来进入屏幕中的“3-D”（见图 4-b），以及初始形式和最终形式之间的动画。

![](img/51caaf34f55bf35295cd6b52b928f8ff_172_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_172_1.png)

图 4. Peridot 中对鼠标操作的图形响应仅受设计师创造力的限制。在 (a) 中，文本项目左右移动，在 (b) 中，数字键盘按钮假装在三维空间中移动。

Peridot 不处理任何键盘输入，但 Peridot 中的想法可以扩展以处理键盘和其他类型的输入设备。就当前实现而言，Peridot 也无法处理在运行时动态创建的对象。例如，你不能使用 Peridot 来绘制或定义最终用户将从调色板创建的电路元素的行为（尽管你可以设计调色板）。同样，Peridot 不会处理树或图或其他应用程序特定数据的显示。此外，Peridot 不处理更高级别的 se-



底层用户界面元素的排序；也就是说，要在选择菜单项后使子菜单出现，必须编写 Lisp 过程。这些限制中的大部分在后来的 Lapidary 系统（第 10 章）中已被取消。

为了评估 Peridot 使用起来有多容易，进行了一次非正式实验，10 人每人使用系统约两小时。其中，5 人是有经验的程序员，5 人是有一定鼠标使用经验的非程序员。这次测试的结果令人鼓舞。在 Peridot 的指导下进行约 1 个半小时的指导教学后，受试者能够独立创建自己设计的菜单。这表明 Peridot 的一个基本目标已经实现：非程序员能够使用 Peridot 创建用户界面元素。

此外，程序员会欣赏使用 Peridot 来定义用户界面的图形部分，因为它比传统编程更快、更自然。作为一项小型非正式实验，六名专家程序员使用他们喜欢的硬件和软件环境实现了一个特定菜单。有人手动编写菜单，有人修改现有代码。结果表明，使用 Peridot 创建菜单的时间在 4 到 15 分钟之间（学习时间之后），而编程则需要 50 到 500 分钟 [Myers 88]。因此，使用 Peridot 似乎快得多。

## 结论

Peridot 使用约束、示例编程和可视化编程，允许非程序员通过演示来创建用户界面。与许多以前尝试使用这些技术的尝试不同，这些技术在 Peridot 中得到了有效使用和高效集成。图形约束和数据约束用于维护重要关系。示例编程用于从示例中自动推断这些关系，而可视化编程允许设计师以图形方式创建用户界面，并在界面发展过程中查看界面。在设计用户界面时，Peridot 创建相当高效的代码，这些代码可用于实际应用程序。因此，用户界面设计师不一定只是在进行原型设计；即使是非程序员，也可以生成实际的最终用户界面代码。

生成代码中的算法与手工创建的算法相当，且不需要任何复杂的约束满足技术。创建的过程可以具有参数和返回值，就像交互技术库中通常找到的过程一样。此外，用户界面内对应用程序的调用已适当参数化。因此，Peridot 促进结构化设计并创建结构良好的代码（与许多早期的 UIMS 不同）。Peridot 是第一个提供所有这些功能的用户界面管理系统。

Peridot 还表明，可视化编程、示例编程和约束可以成功集成到实用、有用且易于使用的系统中。

## 致谢

我要感谢 Xerox Canada, Inc. 捐赠了构建 Peridot 所用的施乐工作站和 Interlisp 环境。这项研究还部分得到了加拿大自然科学与工程研究委员会（NSERC）的资助。我还要感谢我的论文导师 Bill Buxton 的支持和好点子。

## Peridot

应用领域：图形用户界面设计环境

### 用途与用户

领域内的任务：主要是创建新小部件

预期用户：非程序员的图形用户界面设计师

### 用户如何创建、执行和修改程序？

### 用户交互

用户首先输入过程名称、参数、活动值以及每个参数的示例值来创建过程。然后用户演示：
- 1) 如何创建界面的图形表示
- 2) 界面应如何响应最终用户的鼠标操作。

程序表示为 Lisp 代码。

### 关于功能和推断的反馈：

系统用英语描述每个推断，并要求用户验证它。

### 推理：

### 推断

Peridot 有一组条件-动作规则。如果条件适用于当前上下文，系统会询问用户是否应应用该规则。如果是，则应用规则的动作部分。推断以三种方式使用：添加图形约束、检测迭代以及确定鼠标应如何影响图形。请注意，推断基于生成的图形对象，而不是操作跟踪。

示例类型：用户为图形约束提供一个示例，为列表上的迭代提供两个示例。

### 程序结构：

- 支持在对象之间建立图形约束。
- 对列表中的元素进行迭代。
- 在某些固定情况下使用条件语句。

### 信息类型和来源：

### 知识

Peridot 具有关于典型用户界面表示（例如，显示列表中的所有项目）和行为（例如，选择列表中的多个项目）的内置领域知识。

Peridot 有规则来推断：
- 1) 对象之间的图形约束，
- 2) 何时添加循环和条件语句，
- 3) 项目是常量还是变量，以及
- 4) 界面应如何响应鼠标。

机器、语言、大小、日期：Interlisp-D，Xerox 1109 DandeTiger，1987。

### 实现

基本 任务 工具 动作 自定义 测试

- 任务 1
- 任务 2
- 任务 3
- 任务 4
- 任务 5
- 任务 6
- 任务 7
- 任务 8

拖动的框，确定？

确定

# Metamouse：
用于演示编程的可教代理

David Maulsby
and
Ian H. Witten

### 引言

Metamouse 帮助绘图程序的用户自动化重复的编辑任务。自动化有助于提高精度和速度，从而使用户摆脱乏味的苦差事。Metamouse 项目的目标是使编程尽可能像编辑一样，只需极少的额外交互来澄清歧义情况。要指定一个过程，用户执行一个示例，也许绘制图形构造以使关系明确。系统将此序列推广为带有变量的程序。当用户重复序列的一部分时，Metamouse 预测其余部分并继续进行更多迭代。用户可以引入新操作，这些操作形成条件分支。用户还可以通过演示正确操作或单击替代推断的图标来纠正程序中的错误。

Metamouse 通过“教学”隐喻帮助用户表达其意图。用户教一只名为 Basil 的图形海龟。（在本章中，“Basil”指用户感知到的代理，“Metamouse”指底层系统。）要有效地教学，用户必须理解 Basil 有限的感知和推断能力。简短的“传记”（如图 1 所示）向新用户介绍了 Basil 如何通过触摸（图形构造的基础）来学习空间关系。在使用过程中，系统通过将海龟移动到每个编辑的位置并突出显示它感知的事物来显示其焦点。

教学隐喻激励使用代理、增量学习和位于数据上的反馈。代理 Basil 传达基于图形构造的任务模型，具有适当的注意力焦点和推断规则。用户逐渐理解，由于 Basil 通过触摸工作，他们必须将通常“肉眼”完成的测量表示为图形构造。系统以增量方式学习，并通过显示约束和预测操作来强制执行增量教学。Basil 在用户的数据中移动，并将其关于相关对象约束的消息或查询置于相关对象上。

本章描述了 Metamouse 的设计、实现和评估。设计决策阐述了演示编程的“可教代理”方法。实现表明，这样的系统是可能的并且能够实时响应，尽管我们选择的机制很复杂。一组用户的评估揭示了一些重要限制，这些限制使得教学 Basil 不必要地困难。

### 示例任务

用户已教 Metamouse 各种任务，例如：将对象对齐到斜线；在页面上以恒定或递增间隔排列框；以及在移动或调整大小后恢复图表中框和线之间的连接。系统的大多数方面在以下任务中说明。更多示例见 [Maulsby 89c and 92b]。

### 对条形图进行排序

Pam 已经创建了一个条形图，但希望条形从左到右高度递增。她的图表程序使这件事非常麻烦（她将不得不重新排列数据表），因此她将图表复制到绘图编辑器中，并召唤 Basil 来帮助她。她已经读过传记（图 1），并且多次使用过 Metamouse。虽然她不懂编程，但她明白 Basil 需要她绘制线条，显示框应如何相互定位。她还了解到，Basil 可以沿一个方向搜索，按顺序选择事物，无论它们在横向上如何分布。这使她相信，它可以通过向上扫描到条形的顶边，学会按从矮到高的顺序选取框。





## Basil

![](img/51caaf34f55bf35295cd6b52b928f8ff_179_0.png)

Basil 是一只乌龟，帮助你进行精确、重复的绘画。他记得你的动作，预测重复的步骤，移动对象使它们在角落、端点和中心精确接触。

要教他，从“Basil”菜单中选择“新建任务”。完成后选择“保存任务”。要中断课程，选择“小睡一下”。“醒来！”以继续。

## Tacks

当你选择或移动对象时，Basil 会在它接触其他东西的地方放置图钉，如图所示。

![](img/51caaf34f55bf35295cd6b52b928f8ff_179_1.png)

图钉的颜色显示他未来执行此操作时是否会使接触发生：

- 黑色 — 重要，务必确保发生！
- 白色 — 巧合，无需担心

如果你不同意 Basil 的猜测，点击图钉以更改其颜色。

## Tools

![](img/51caaf34f55bf35295cd6b52b928f8ff_179_2.png)

Basil 通过插拔形状来构建图片，就像 Tinker Toys 一样。

任何形状都可以用作定位事物的工具，如这里所示的线条用于间距和对齐两个正方形。

- 1. 穿过正方形绘制直线
- 2. 将第二个正方形移动到直线上
- 3. （未显示）删除直线

Basil 需要工具，因为他只学习事物如何接触，而不学习它们在远处如何相互关系。当你制作工具时，请逐步向 Basil 展示如何使用它。

## Sweep

Basil 可以学习向四个一般方向扫描对象：上、下、左、右。他的鼻子指向他前进的方向。

如果你不同意，反复点击他的龟壳以旋转他。

他将朝那个方向搜索下一个对象，就像用宽扫帚扫过一样。亲自绘制扫帚（图中的垂直线），以确定他接下来会选择哪一个。

![](img/51caaf34f55bf35295cd6b52b928f8ff_179_3.png)

- a. 初始布局
- b. 用户绘制工具
- c. 用户将直线扫到第一个方框
- d. 用户在左侧切换图钉
- e. 用户将方框拖到间隔物
- f. 用户移动间隔物
- g. 用户重复操作，Basil 预测
- h. Basil 确认方向，将直线扫到下一个方框
- i. Basil 将方框拖到间隔物
- j. Basil 处理第三个方框
- k. 循环结束
- l. 最终结果

图 2. 教 Basil 对方框进行排序。

（请注意，上述场景有点天马行空：Metamouse 只是一个实验系统，运行在一个仅用于方框和直线的非常简单的编辑器中。）图 2 展示了 Pam 教 Basil 对方框进行排序的痕迹。

作为第一步，Pam 在屏幕左侧绘制一条短直线，这是一个间隔物，她将用它来设置方框之间的距离（图 2b）。它的端点不接触任何东西，因此 Basil 推断其位置由用户设置（即它们是输入）。Pam 在方框下方绘制另一条直线：她将逐个向上扫到每个方框的顶部，按高度顺序选择它们。与间隔物一样，Basil 推断端点是输入，但 Pam 通过对话框（2b）回复，她希望 Basil 始终在同一位置绘制这条直线。然后她选中它并将其拖到其路径上的第一个方框顶部（2c）。

Basil 会在扫描线接触每个方框的位置高亮显示点。黑色图钉标记重要接触，即直线与顶点或边中点相交的地方。Metamouse 的推理规则将所有此类接触评为同样具有约束力。白色图钉表示不重要的接触，按推理规则评定。碰巧的是，相邻方框的高度正好是最短方框的两倍，因此 Basil 在其左右两侧放置了黑色图钉。Pam 明白她可以通过点击图钉来覆盖这些推断，将它们改为白色（2d）。

选中最短方框后，Pam 将其移动到间隔物（2e）。虽然方框和间隔物也接触其他对象，但 Basil 仅在它们相遇处放置一个黑色图钉，因此 Pam 知道它将此视为唯一重要的约束。最后，她将间隔物推进到对面（2f）。

当 Pam 第二次选中扫描线时，Basil 检测到重复并预测一个循环，主动提出执行下一步（2g）。她表示同意；Basil 确认搜索方向（2h）并将直线扫到下一个较短的方框。Basil 选中这个方框，而不是返回第一个方框或随机选择一个，因为它从第一个示例中推断出三件事：它应该选择之前未遇到过的方框；它应该向上扫描；它应该选择其路径上的第一个方框。

Basil 要求 Pam 在继续前批准每一步，执行所有编辑（2i,j），直到扫描线上方不再有方框。找不到另一个方框会终止循环（2k）。然后 Basil 要求 Pam 演示任务的其余部分。她移除构造工具并表示课程结束。

## Constraints, Interaction, and Learning

后来，当 Pam 从任务菜单中再次调用此程序时，Basil 会像之前一样创建扫描线和间隔物，邀请用户编辑间隔物，因为其端点是输入。然后它将执行整个排序，无论方框数量多少。只要方框最初在底部对齐，扫描线确实会按高度顺序选择它们，排序就会正确。

图片由其组成部分之间的空间关系来描述。Metamouse 不要求（可能相当复杂）的约束被显式声明，而是推断出一个过程式构造。这就是通过示例编程：程序是从执行痕迹中逐步构建的。

直接从输入和输出示例中诱导转换是一个完全无法处理的问题 [Angluin 83]。示例的效果是将转换分解为一系列更简单的转换。虽然绘画本质上是过程式的 [van Somers 84]，但从示例中诱导过程并不容易，因为典型用户并不总是构建相关的测量和关系，而是通过视觉检查来工作。此外，检查整个屏幕以寻找隐式空间关系将需要不可行数量的测试，并大大扩展假设空间。

为应对这些困难，Metamouse 将注意力集中在由动作引起的可见接触关系上，要求用户通过构建来指定复杂关系。为了帮助用户理解这种方法，我们采用了一种教学隐喻，结合了示例、提问、预测、纠正和直接教学。我们的假设是，通过教 Basil，用户将获得使用适当构造所需的洞察。该隐喻鼓励用户对系统采取有意的立场 [Dennett 87]，而不是试图理解其推理机制。

人类教师和学生之间的交互规则已被制定为“合宜条件” [van Lehn 83]。我们将其中四条应用于教 Basil：正确性（展示的示例被假定为正确）、展示工作（演示执行而不仅仅是输入和输出）、不可见对象（通过图形构造表达约束）和专注活动（消除多余动作）。为了帮助未经训练的教师遵守“展示工作”和“不可见对象”，Basil 提醒他们它是近视的，并在找不到接触约束时要求他们绘制构造。为了帮助用户遵守“正确性”和“专注活动”，Basil 一旦检测到重复就会热切地预测动作，这给用户一个早期机会来验证它所学到的内容，也最大限度地减少了用户通过意外改变动作方式来混淆 Basil 的机会。

Metamouse 系统包含基于相似性和基于解释的学习元素（关于区别的说明见 [Witten 88]）。基于相似性的学习用于查找循环和分支。正例是用户演示。负例是用户拒绝的预测。控制流由产生规则表示，其上下文（左侧）是一系列动作，其预测（右侧）是下一个动作。规则尽可能一般，具有仍能确定性预测的最短上下文。负例导致系统形成新规则并通过延长上下文来专门化旧规则。正例的效果是通过添加任何专门化都必须覆盖的案例集来“强化”一个概括规则。

基于解释的学习以两种方式使用。首先，鼓励用户通过采用构造技术来“解释”任务，以揭示隐式关系。这与传统的基于解释的学习不同，因为用户负责解释。其次，为了识别接触约束，Metamouse 应用一个简单理论，区分观察到的接触的重要性级别。这是基于解释的学习的经典用法，通过领域理论，从单个示例中选择一部分信息，以识别未来的等效情况。

## Drawing program

名为 A.Sq 的绘图程序，以《平面国》的主角命名 [Abbott 1884]，相对简单但足够丰富，可以研究通过示例编程的问题。它类似于 MacDraw [Cutter 87]，但仅提供方框和直线。与 MacDraw 不同，它具有多级撤销/重做（以防 Basil 在用户停止它之前预测了几个错误步骤）。我们预见将系统扩展到处理多边形、椭圆和样条线之间的接触约束时没有概念困难。通过对 Basil 知识库的一些补充，它还可以容纳旋转、分组和着色。




## Metamouse

Basil 菜单命令设置教学模式。开始/结束课程告诉 Basil 何时开始和停止学习。忽略/观察用户允许用户构建图形或修改图片，而不会将无关步骤放入程序中。在“教学模式”下的编辑就像正常编辑一样。

“Tasks”菜单包含用户教给 Basil 的过程名称。用户在教学时可以从此菜单中选择，以嵌入任务，尽管这样的“子程序”不会从当前过程继承任何变量（参数）。

海龟图标有三个功能。首先，它提醒用户正在进行教学。其次，它指示 Metamouse 的注意力焦点：Basil 的鼻尖接触最近一次绘制动作的坐标。第三，它允许用户在搜索时设置 Basil 的方向：每次单击外壳会使其旋转 90°。

图钉标记观察到的触摸关系（参见图 2）。黑色图钉标记重要约束；白色图钉标记偶然的触摸。如果用户不同意，她可以单击图钉更改其颜色，从而覆盖 Basil 的推断。

对话框展示系统关于搜索方向或隐式约束的假设（参见图 2）。

有几个显示选项，主要用于我们的研究。海龟图标在课程期间可以始终显示，或仅在 Basil 预测动作时显示，或根本不显示。任意颜色的图钉可以显示或隐藏。

Metamouse 学习带有循环和分支的过程，建模为一组产生式规则。每个动作计算 A.Sq 绘图命令（draw、drag 等）的 (x,y) 参数，以实现后条件触摸约束。学习过程的基本步骤为：(1) 记录动作，(2) 为对象诱导变量，(3) 识别后条件约束，(4) 将泛化动作与某个现有动作匹配或作为新类添加，(5) 更新产生式规则集，(6) 如果可能，预测下一个动作。系统还处理一些显式指令。单击图钉添加或删除触摸约束；单击 Basil 的外壳将方向约束更改 90°；单击“Place this point”对话框中的某个项目设置常量；输入或相对位置；接受预测让 Basil 继续预测；拒绝预测会使 Basil 要求演示并按上述方式处理。请注意，关于触摸或方向约束的用户指令会覆盖 Basil 的推断，即使它们与先前的示例相矛盾。

## 记录动作

系统记录用户或 Basil 执行的每个动作，以及可观察的后条件。它会忘记用户拒绝或撤销的动作。后条件包括：绝对位置、移动距离、方向，以及当前选定对象与其他对象接触的点。例如，当用户在排序任务（图 2c）中将扫描线拖动到某个盒子顶部时，Basil 会记录：

```
operator: drag
grasping: line-01.midpoint • the thing dragged, i.e. the Sweepline
postconditions:
position (145, 93) • (x,y) location of grasp point, i.e. Basil's snout
distance (145, 11) • change in x and y coordinates
heading (0x, +y) • approx. relative motion in x and y directions
touch (line-01.? : box-17.left.midpt) • leftmost box in Figure 2c
touch (line-01.? : box-17.right.midpt)
touch (line-01.? : box-42.top.left) • the box the user wants
touch (line-01.? : box-42.top.right)
touch (line-01.? : box-11.left.?) • third from left in Figure 2c
touch (line-01.? : box-11.right.?)
touch (line-01.? : box-91.left.?) • rightmost in Figure 2c
touch (line-01.? : box-91.right.?)
```

触摸关系指定接触的对象部分。问号“？”表示接触可能发生在边缘上的任何位置（Metamouse 还会记录具体位置，此处未显示）；像“top.left”这样的部分表示一个顶点。Line-01（扫描线）接触 box-42 的顶部和其他三个盒子的侧面。

```
find line L, box A, box B s.t.
touch (L,pt1 : A.mid.right)
touch (L,pt2 : B.mid.left)
```

![](img/51caaf34f55bf35295cd6b52b928f8ff_185_0.png)

- a. 步骤 1：抓取线 L，接触 A 和 B

```
find line M, box C s.t.
touch (M,pt1 : B.mid.right)
touch (M,pt2 : C.mid.left)
```

![](img/51caaf34f55bf35295cd6b52b928f8ff_185_1.png)

- b. 步骤 2：抓取线 M，接触 B 和 C

图 3。分两步教 Basil 找到一串盒子。用户选择其不同部分，以便 Basil 观察连接盒子的所有触摸。

Metamouse 不会记录对象之间的对齐或距离等空间关系，也不会记录当前选定对象以外的对象之间的触摸关系。方向是近似的：0x 表示偏离 x 轴 > 45°，+y 表示偏离正 y 轴 ≤ 45°。仅记录状态的一部分构成隐式泛化，这会影响 Metamouse 能学习的内容以及必须如何对其进行教学。例如，如果用户希望 Metamouse 学习由多个对象组成的结构，她必须引导 Basil 遍历该结构，如图 3 所示。

## 诱导变量

Metamouse 可以将相同的过程应用于不同的对象，例如在遍历集合时，因为它在触摸约束中为对象使用变量。变量具有一个值的历史栈和一个出现动作列表。每次出现都有一个选择器函数，它要么通过创建或查找对象为其分配新值，要么保持其当前值不变。

Metamouse 检查当前动作引用的每个对象，以查看它是否在之前的步骤中出现过。如果是，Metamouse 会将该步骤中的变量复制到当前步骤，并将选择器设置为保持值不变。否则，Metamouse 会创建一个新变量，其选择器为 find 或 create，具体取决于动作是选择了现有对象还是绘制了新对象。使用变量后，图 2c 中的动作现在读取如下（更改部分以粗体突出）：

```
operator: drag
grasping: Sweepline.midpoint
postconditions:
    position (145, 93)
    distance (145, 11)
    heading (0x, +y)
    touch (Sweepline.? : Box1.left.midpt)
    touch (Sweepline.? : Box1.right.midpt)
    touch (Sweepline.? : Box2.top.left)
    touch (Sweepline.? : Box2.top.right)
    touch (Sweepline.? : Box3.left)
    touch (Sweepline.? : Box3.right.?)
    touch (Sweepline.? : Box4.left.?)
    touch (Sweepline.? : Box4.right.?)
    where
    Sweepline := current value [line-01] • value unchanged
    • history of values is [line-01]
Box1 := find box [box-17] • selector 'find box' returns box-17
Box2 := find box [box-42] • and pushes it onto the history stack
Box3 := find box [box-11]
Box4 := find box [box-91]
```

变量可以被视为表示角色 [Rich 88] 或数据描述（参见第 5 章），例如“Sweepline：Basil 在上一步中抓取的对象”，或“Box2：位于 Basil 先前位置上方且在此动作先前迭代中未以这种方式被触摸的盒子”。然而，Metamouse 无法向用户说明对象的角色。

## 识别约束

Metamouse 通过区分重要的触摸关系和纯属巧合的触摸关系来泛化动作。隔离约束是一种启发式过程，相当于猜测用户的意图。一种方法是收集多个示例并选择它们共有的特征——这是基于相似性的学习。我们的方法是基于解释的：Metamouse 分析单个示例动作，检查前后保持的触摸，并根据一组规则对其重要性进行评分。评分最高的触摸被选为约束。作为该分析的结果，图 2c 中的动作如下泛化（泛化部分以粗体显示；名称“DragToBoxTop”，实际上可能类似于“G42”，标记这种新类型的动作）。

```
action: DragToBoxTop
operator: drag
grasping: Sweepline.midpoint
postconditions:
    position: (145, 93)
    distance (145, 11)
    constraint heading (0x, +y)
    constraint touch (Sweepline.? : Box1.left.midpt)
    constraint touch (Sweepline.? : Box1.right.midpt)
    constraint touch (Sweepline.? : Box2.top.left)
    constraint touch (Sweepline.? : Box2.top.right)
    touch (Sweepline.? : Box3.left.?)
    touch (Sweepline.? : Box3.right.?)
    touch (Sweepline.? : Box4.left.?)
    touch (Sweepline.? : Box4.right.?)
    where
    required Sweepline := : current value [line-01]
    required Box1 := : find box [box-17]
    Box3 := : find box [box-11]
    Box4 := : find box [box-91]
```

规则将每个触摸分配到八个重要性级别之一。最高级别是“确定性”，它指定特定的对象和接触点，从而 ex-

确切确定 Basil 应该移动的位置（上述动作中不存在这样的接触，但图 3d 中盒子与间隔块之间的接触是决定性的）。较低级别代表坐标选择中自由度的增加，例如移动一条线使其任何部分穿过某个顶点：上述约束属于此类。最低级别“平凡”按定义成立。

规则会检查接触的几个方面：首先，它是由动作产生的，还是在整个过程中一直有效（上述所有接触都是由拖动产生的）；其次，所涉及部件类型所暗示的自由度（顶点-顶点接触有 0 个自由度，顶点-边有 1 个（如示例所示），边-边有 2 个）；第三，对象是预定义的还是非预定义的（即变量保持不变，而不是由查找选择器设置，如示例所示）。

在上述情况中，四个接触获得相同的评级，因此都被视为约束。它们的变量被标记为 "required"，因为 Metamouse 在未来执行此动作时必须保持它们的更新。它将忽略其他接触和变量。如果某个必需变量（例如 Box2）具有 "find" 选择器，则方向是一个约束。如果没有接触评级高于 "平凡" 级别，或者用户未接受任何约束，则绝对位置被推断为唯一约束。在图 2d 中，Pam 接受涉及 box-42 的约束，但拒绝与 box-17 的接触，因此它们和变量 Box1 将被忽略。

偶然的接触可能会引入一个对象，该对象后来被发现是某个后续步骤中约束所必需的。当这种情况发生时，Metamouse 会将接触重新分类为约束，假设其早先出现并非偶然。（当前系统的一个弱点是，它不会向用户通知此更改，这可能会覆盖用户做出的决定。）

## 匹配动作

通过引入变量并将后置条件简化为少数约束，Metamouse 已将示例泛化；它现在代表一类相似的动作。下一步是查看它是否匹配某个已学习的类，如果是，Basil 会检测到重复并开始预测。

Metamouse 存储所有动作的历史记录，以及已学习的动作类列表和用于预测动作的一组产生规则。当 Pam 将扫描线拖动到第一个盒子时，Metamouse 已经学习了三个动作类（此处为说明而编造的助记名称）：

```
ActionClasses = (DrawSweepline, DrawSpacer, GraspSweepline)
```

系统将新动作 DragToBoxTop 与每个动作进行比较。它们必须完全匹配，但只检查操作符、约束和必需变量（cf. 知识密集型基于相似性的泛化 [Porter 90]）。操作符必须相同。如果至少一个 (x,y) 分量匹配，且另一个分量匹配、为 0 或不关心，则方向匹配；方向是 Metamouse 在多个示例上泛化的唯一特征。如果位置在小容差范围内，则位置匹配。如果对象变量和部件名称匹配，则接触约束匹配。如果重用的变量相同，则匹配；其他变量如果具有相同的选择器，则匹配。为提高速度，Metamouse 首先检查操作符；在我们的示例中，之前的三个动作都不是“拖动”，因此 DragToBoxTop 立即作为新类添加到列表中。

Metamouse 不执行部分匹配（这意味着在多个示例上泛化类）。我们在一个试点项目中测试了这个想法，发现部分匹配启发式会导致过度泛化和随之而来的错误预测，除非考虑诸如过程上下文（即前一个和后一个动作）等附加信息。另一种策略是将原始、未泛化的动作与泛化类进行匹配，令人惊讶的是，当我们测试时，该策略证明不令人满意。匹配没有考虑新动作中接触的“重要性评级”（因为确定这将等同于泛化），结果接受了许多不恰当的匹配。图 4 显示了在这种方法下可能发生的情况。帧 b 和 c 中的动作有一个共同的接触（在较低角），在 b 中很重要，但在 c 中无关紧要；然而，如果不测试重要性，c 中的接触将匹配 b 中的所有约束。

![](img/51caaf34f55bf35295cd6b52b928f8ff_189_0.png)

a. 起始位置

![](img/51caaf34f55bf35295cd6b52b928f8ff_189_1.png)

b. 将盒子移动以接触较低角

![](img/51caaf34f55bf35295cd6b52b928f8ff_189_2.png)

c. 拉伸以接触较高角

图 4. 不够严格的匹配策略可能允许动作 b 和 c 匹配。b 中相关的接触（黑色图钉）在 c 中出现（白色图钉），从这个意义上说，c 具有匹配 b 所需的所有特征。但是，接触在每个动作中扮演不同的角色，因此不应匹配它们。

| 规则 | 左侧 | → | 右侧 | 备注 |
|---|---|---|---|---|
| R0 | BeginTask | → | DrawSweepline | 未显示 |
| R1 | DrawSweepline | → | DrawSpacer | 参见图 2b |
| R3 | DrawSpacer | → | SelectSweepline | 未显示 |
| R4 | SelectSweepline | → | UserDemosNewAction | 图 2c |

由于 DragToBoxTop 不匹配任何现有动作类，它在规则 R4 中替换了 UserDemosNewAction。第一次迭代的其余步骤如下所示。

| 规则 | 左侧 | → | 右侧 | 备注 |
|---|---|---|---|---|
| R4 | SelectSweepline | → | DragToBoxTop | 参见图 2c |
| R5 | DragToBoxTop | → | SelectBox | 未显示 |
| R6 | SelectBox | → | DragBox | 图 2e |
| R7 | DragBox | → | SelectSpacer | 未显示 |
| R8 | SelectSpacer | → | DragSpacer | 图 2f |
| R9 | DragSpacer | → | UserDemosNewAction | 图 2g |

当 Pam 第二次抓住扫描线时（参见图 2g），此新动作匹配 SelectSweepline，因此 Metamouse 将规则 R9 更改为：

| 规则 | 左侧 | → | 右侧 |
|---|---|---|---|
| R9 | DragSpacer | → | SelectSweepline |

Basil 预测下一个动作是 DragToBoxTop，因为跟踪的末尾现在匹配规则 R4 的左侧。Basil 继续预测（规则 R4 到 R9 再迭代三次），直到 R4 无法触发，因为没有剩余的盒子可用于实例化其约束。然后 Pam 演示删除扫描线和间隔块。规则集的最终更改如下：

| 规则 | 左侧 | → | 右侧 |
|---|---|---|---|
| R10 | DragToBoxTop 失败 | → | DeleteSweepline |
| R11 | DeleteSweepline | → | SelectSpacer |
| R8 | DeleteBox SelectSpacer | → | DragSpacer |
| R12 | SelectSpacer | → | DeleteSpacer |

**歧视。** 规则 R10 的上下文是无法求解 DragToBoxTop 的约束。删除扫描线后，Pam 选择间隔块。这匹配规则 R8 的上下文 SelectSpacer。Metamouse 预测 DragSpacer，但从不向用户显示此预测，因为它没有效果（它已经位于最后一个已排序盒子的右侧）。当 Pam 删除间隔块时，必须修复规则，使 SelectSpacer 根据情况导致 DragSpacer 或 DeleteSpacer。Metamouse 通过对规则进行特化来保持规则的确定性，这意味着延长其上下文，仅特化到防止冲突所必需的程度。它首先尝试延长较旧的规则（基于弱启发式：如果多个事件在多次迭代中始终相继发生，则它们形成可靠的上下文）。因此，它将 R8 的上下文更改为 (DragBox SelectSpacer)，该上下文始终预测 DragSpacer 而不预测 DeleteSpacer。如果没有任何特化涵盖所有示例（例如，在某次迭代中，GrowBox 而非 DragBox 位于 SelectSpacer 之前），则 Metamouse 反而对新规则进行特化。在这种情况下，R12 将是 (DeleteSweepline SelectSpacer) → DeleteSpacer。总是至少有一个上下文可以将新规则与任何其他规则区分开来，即整个先前的历史记录。

当用户拒绝预测并演示新动作时，Metamouse 会像上面概述的那样对旧规则或新规则进行特化，以便它仅在当前上下文中预测新动作。规则特化巧妙地解决了调试问题，通过降低但不消除错误规则触发的机会。它避免询问用户是否应完全删除某个动作、该动作在当前过程状态下是否不合适，或者是否取决于 Basil 无法学习的条件测试。有缺陷的规则可能会再次触发，特别是当其上下文是整个先前跟踪且过程重新启动时。在这种情况下，Metamouse 将该规则识别为错误并将其删除是合理的。

## 求解约束

执行动作时，Metamouse 计算 Basil 将移动到的 (x,y) 坐标（因此绘制、拖动或重塑对象），以满足所有约束。约束是组合性的（分配给变量的对象选择）和数值的（对象之间的具体接触点）。解是所有对象变量的一组值以及 Basil 可以采取的可能位置范围。图 5 显示了 Basil 计算将线 A 移动到何处以同时接触线 B 和线 C 时会发生什么。最终解是通过单个约束解的交集计算得出的凸多边形。如果没有任何变量值组合能产生非空解，则不会预测该动作。否则，Basil 移动到解的中心或最接近其方向的点。求解器算法的详细描述见 [Maulsby 92b]。

## Metamouse 学习的内容

Metamouse 学习绘制、移动或调整对象大小以满足任意数量的接触约束。它还学习绝对或相对位置的常数或输入。它

![](img/51caaf34f55bf35295cd6b52b928f8ff_191_0.png)




学习产生式规则集，以模拟某些过程控制结构：条件分支；带条件退出的循环；重复固定次数的循环；嵌套循环；以及重复的非循环序列。

循环是规则的一个子集，当被追踪时形成一个回路。Metamouse 可以学习重复访问对象、绘制固定数量新对象或扫描一组相似对象的循环。Metamouse 将集合迭代等同于搜索：集合迭代基于在约束中具有“查找”选择器，这些选择器在每次迭代时以不同方式绑定变量。Metamouse 仅在首次遇到对象时才推断查找选择器（如果 Basil 之前触碰过它，则选择器为“值不变”）；因此 Metamouse 无法推断同一任务中先前使用过的对象上的集合迭代。这很不幸，因为人们自然会将任务分解为对同一事物进行多次遍历的子任务。例如，如果 Pam 想要对最初未对齐的一组箱子进行排序，她必须将对齐和排序作为两个独立任务，而不是一个任务中的两个循环。

为缓解此问题，当多个示例或用户命令需要时，Metamouse 需要将“值不变”修订为“查找”。从变量的历史堆栈中选择对象的“重新处理集合”选择器也将帮助它学习将一个循环与另一个循环配对，或将一个对象与另一个对象配对。例如，如果用户有一组连接到线条上的箱子，然后移动箱子，她稍后可能希望重新连接线条，这意味着 Basil 必须有某种方式来记住哪条线对应哪个箱子。

条件基于后置条件；Metamouse 不表示前置条件。当某个动作的约束无法求解时，Metamouse 可以学习分支，例如在退出排序任务循环时。仅基于后置条件进行分支的影响是微妙的，因为一些看似前置条件的因素（例如在搜索箱子时箱子的存在）由后置条件解释（如果没有箱子，“查找”选择器失败且动作不会被预测）。此外，一个步骤的后置条件实际上是后续步骤的前置条件。但可能会出现后置条件的特殊情况决定后续分支，而 Metamouse 无法捕捉这种情况。

重复的非循环序列是一组规则，从几个不同的规则链进入并退出到几个不同的规则链。它类似于子程序，但缺乏通常在分层语法中通过用单个符号替换子序列来实现的抽象。退出到不同链由规则表示，其上下文以链中的一个动作开始并包含整个子序列。因此，如果子序列包含任何分支结构，Metamouse 必须为每条路径学习单独的退出规则。

## 关于速度

由于 Metamouse 立即分析每个用户操作，它存在引入中断工作流程的延迟的风险。最慢的操作是：求解约束（随要更改的变量数量呈指数级增长）；查找当前对象上的触摸关系（随对象数量呈线性增长）；识别变量（随整个历史记录中的对象引用数量呈线性增长）；特化规则（受最大上下文长度限制，即历史记录长度乘以要检查的规则出现次数）；以及匹配动作（随类数量呈线性增长）。对约束进行分类需要应用少于 20 条在常数时间内执行的规则。在我们的实验中，运行在 Sparc II 工作站上，图纸包含不足十几个对象，即使在求解约束时也未观察到任何延迟。

我们进行了一项用户研究，以了解与 Metamouse 设计毫无关系的人是否真的能教会它。我们测量了在有和没有 Basil 帮助的情况下执行任务的时间，给用户进行了关于他们对系统理解程度的书面测试，并让他们填写一份“易用性”问卷。我们还录像记录了用户使用 Metamouse 工作的过程，并就他们遇到的具体问题对他们进行了访谈。结果发现，定性数据比定量数据更有用，因此我们决定在 4 名先导受试者和 3 名实验受试者后结束试验，因为到那时我们发现支持需要增强 Metamouse 的轶事证据非常压倒性。

## 实验设计

我们将实验设计为一组案例研究 [Cohen 89]，以关注个别用户在受控场景中发现的问题。所有受试者都阅读了一页手册（图 1），并按相同顺序执行相同的任务。我们从三个不同的专业群体中非随机选择了受试者。

我们要求用户每项任务至少执行三次：第一次不使用 Basil 的帮助，第二次使用，第三次再次不使用。我们比较了第二次和第三次运行的完成时间，以便练习效应会对 Metamouse 不利而非有利。我们允许用户在没有 Basil 的情况下进行多次练习运行，以便他们理解任务，并允许使用 Basil 进行多次试验——这主要是因为程序经常崩溃！一名协调员（对系统内部工作原理一无所知）帮助受试者学习任务，但不就如何教 Basil 向他们提供建议。

### 受试者

我们希望受试者代表各种潜在的 Metamouse 用户：会觉得构造非常自然的制图员；习惯于肉眼测量的平面设计师；会觉得这些技术全新的非图形计算机用户；以及会有算法洞察力的计算机程序员。结果，我们与一名平面设计师、三名程序员和三名地质学家进行了一项小型研究。地质学家引起我们的兴趣，因为他们没有绘图程序经验，多年从事等高线制图工作，这使他们倾向于不使用构造——他们几乎可以完美地通过肉眼对齐和间距对象，毫无困难。

### 任务

六项任务在图 6 中说明。所有受试者都使用面板中显示的数据。用户可以轻松完成前两项任务而无需使用构造工具，从而熟悉使用预测界面。中间两项相当困难，最后两项较容易。

- **任务 1：挤压并对齐。** 图 6a。对于每组箱子，用户必须挤压中间的一个并移动最右边的一个，使所有箱子底部对齐。构建此关系不需要创建额外对象。在用户重复一次选择后，Basil 可以预测所有步骤（例如，在用户选择第二个箱子后，Basil 会将其移动到位并继续处理第三个箱子）。

- **任务 2：煎饼。** 图 6b。任务 1 的变体，中间箱子被挤压，最右边的箱子被向上移动并挤压，使三个箱子高度相同。注释：为了说明 Basil 约束推断的“通用性”，最后一组中的第三个箱子必须被“解挤压”，因为它太薄了。不需要额外对象。Basil 可以预测对第二组和第三组的所有编辑。

- **任务 3：栅栏。** 图 6c。用户必须使所有箱子间距均匀，并保持底部对齐。用户必须创建一条构造线或一个箱子来指示它们之间所需的间隙，因为位置和移动距离在不同示例中有所不同。理想情况下，Basil 可以从第二个或第三个箱子开始预测。

![](img/51caaf34f55bf35295cd6b52b928f8ff_195_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_195_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_195_2.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_195_3.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_195_4.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_195_5.png)

- 任务 4：按高度排序。图 6d。用户必须对箱子进行排序，使其从左到右高度递增，同时保持对齐和均匀间距。不使用扫描线，用户可能需要提供两个示例，然后 Basil 才能将方向推广为向上（移动到最高箱子可能主要是向右，而移动到次高箱子则是向左）。理想情况下，Basil 可以对六个箱子中的五个进行排序。间距/对齐子任务是任务 3 的重复，但由于 Metamouse 无法推断同一组对象上的两个排序，用户必须将间距、对齐和排序合并为一个循环。

- 任务 5：楼梯。图 6e。用户必须将箱子的右下角对齐到任意导线上。这需要一条线作为过程的输入。用户可以按任何顺序选择箱子，但随后 Basil 可能会推断出“左”或“右”等方向。如果发生这种情况，它可能无法找到所有剩余箱子，直到用户提供导致其将路径推广为“任何方向”的示例。

- 任务 6：组织图。图 6f。给定一组全部通过连接线连接到另一个箱子的箱子，用户将它们移动到右侧对齐，并

图 6. 用户研究中教给 Basil 的任务。左侧面板显示初始图片；右侧显示所需结果。





## 假设与结果

我们关注的是隐喻在多大程度上能引导用户使用辅助构造对象给出适当的演示。我们也担心学习算法的特性可能会削弱隐喻的有效性。由于篇幅限制，这里仅对最重要的问题和显著结果进行简要的轶事式回顾；完整内容见 [Maulsby 91]。

### 构造

![](img/51caaf34f55bf35295cd6b52b928f8ff_196_0.png)

我们预期用户在阅读手册并观看 Basil 一两次无法推断空间关系后，会制作出合适的构造工具。大多数用户（尤其是程序员）尽管手册另有说明，仍期望 Basil 能找到恒定间距或边缘对齐等简单关系，但在他们第一次尝试教授任务 3 时立即理解了其失败。此后，除了一个人之外，所有人都始终预见到需要构造空间关系，即使在练习时他们是目测对齐或间距的。

![](img/51caaf34f55bf35295cd6b52b928f8ff_196_1.png)

用户将工具作为空间关系的类比（例如，一条线用于对齐，一个盒子作为盒子之间的间隔物），但在发明动态、过程式构造（例如，用于按高度顺序选取盒子的扫描线）方面几乎或完全没有成功。通常，非程序员对其工具失败的原因给出了更好的解释；程序员则试图猜测实现。只有一位受试者（一名程序员）制作了一个移动工具（任务 5 的扫描线）。只有一位受试者（一名地质学家）为任务 3 发明了一个有用的工具（见图 7）。用户立即制作了对齐工具，但不得不思考间距。有些人尝试仅暗示关系的工具：例如在任务 3 中，一个人在所有盒子上画了一条水平线以暗示水平间距。

![](img/51caaf34f55bf35295cd6b52b928f8ff_196_2.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_196_3.png)

### 集合迭代

如上所述，Metamouse 在遇到之前未见过的对象之前无法推断集合迭代。这一限制既不合理也不一致（循环处理的第一个东西需要是不熟悉的，其余的可能之前被触摸过）。我们认为用户对这个问题没有洞察力，甚至无法识别它，我们发现任何无法形成循环的情况都会让他们完全困惑。根据他们的评论，他们假设 Basil 可以遍历同类型的所有对象、接触特定对象的所有对象，以及形成结构的所有对象。

图 7. 用于按高度排序的三种工具版本。

人们有两种分解对多部分对象集合进行迭代的方式（van Sommers 84）：对所有对象重复（编辑一个对象的所有部分，然后是另一个）；以及对所有部分重复（编辑一个部分的所有实例，然后是另一个，依此类推）。Metamouse 只学习“对所有对象重复”，但除了少数例外，我们的用户都试图教授“对所有部分重复”。一位用户确实推测 Basil “无法记住哪些部分与哪些部分对应”在任务 6 中。

循环限制的一个不幸副作是，它惩罚了用户在构造方面所付出的努力。例如，图 7 中的楔形工具实际上阻止了自动化。因为线在最初绘制时穿过了大多数盒子，Basil 无法学会迭代选择它们：每次演示都呈现了在该初步步骤中已经遇到的对象。

### 扫描

我们预测用户会教 Basil 沿轴扫描下一个对象，如手册中所示。我们在任务 5 和 6 中发现，用户经常选择最近的对象，而不是沿轴的下一个对象。他们可能从最右边的盒子开始，将其移动到指导线上，然后选取正上方的盒子。尽管如此，他们仍然假设 Basil 会按顺序遍历整个集合。我们的受试者没有使用扫描线，也未将扫描概念转移到其他应用，例如按高度排序。

### 内在属性

我们预测用户会期望 Basil 推断高度等属性。没有一位受试者相信 Basil 知道高度。所有人都困惑于如何教它排序，因为他们认为应该找到某种方式来用触摸来表达高度，并认为这不可能。几位用户说他们宁愿给出口头命令来指定属性和关系。

### 渴望预测

我们期望用户希望 Basil 尽快预测。事实上，没有人抱怨其急切，也很少有人抱怨其错误。我们推测他们更关心发明构造所遇到的麻烦。抱怨涉及 Basil 未能预测。

### 一般观察

用户与海龟关系良好，并相信它帮助他们理解和记住 Basil 的特性。他们期望系统从一个示例中学习，但在遇到更多示例时也能继续泛化。他们相信它会记住错误的操作，但在被教导纠正后不会预测它们。没有人（包括程序员）想要查看学习到的过程的打印列表。大多数人说他们会使用像 Metamouse 这样的代理，前提是它能从错误中学习（多个示例）并接受直接的口头指令。

我们从研究中得出的一般结论是，图形构造虽然有用，但不应作为教学的唯一基础，因为很少有人对它们有强烈的直觉。系统应从多个示例中推断空间关系，提供教学工具并接受口头指令。

## 相关工作

Metamouse 与 Mondrian（第 16 章）最为相似，因为两者都从单个示例中泛化操作，使用领域知识来识别显著特征。Metamouse 在约束级别（显著性）上做出的区分比 Mondrian 更多，但尚未进行比较分析或测试来表明这是否重要。两个系统在处理变量和过程的方式上差异最大。Metamouse 仅依赖推断和用户的是/否信号；Mondrian 类似于 Tinker（第 2 章），它使能（并要求）用户识别变量并通过重新调用子过程来创建循环。

Eager（第 9 章）和 Metamouse 都对历史中的模式进行预测。Eager 发现循环模式；Metamouse 还发现分支模式。Metamouse 比 Eager 更急切，Eager 在预测前会等待整个序列重复两到三次。Metamouse 通过要求其泛化规则所选所有特征严格匹配来证明预测的合理性。Eager 不那么严格（它通过有点任意地选择一个重复特征来泛化），但其泛化集反映了应用设计师的大量领域知识。总体而言，人们会期望 Eager 做出更好的预测，但偶尔会因操作中的意外变化而错过循环。

TELS（第 8 章）采用类似于 Mondrian 的策略：用户通过在新数据上重新调用直线过程来启动泛化。这为对多个示例中的搜索模式进行泛化提供了依据，而 Metamouse 无法做到这一点。Tels 还通过在异常列表中存储负面示例来专门化模式。然而，它不形成条件分支。

Chimera（第 12 章）从多个示例中推断约束，使用候选消除 [Mitchell 82] 来隔离不变量。Metamouse 只推断由操作产生的约束——改变的触摸关系。但是，用户可以通过单击其图钉将不变触摸变为约束。

Peridot（第 6 章）和 Lapidary（第 10 章）包含许多特殊用途的约束，使它们在指定关系方面比 Metamouse 更高效。Metamouse 可以说更具可扩展性，因为其构造方法允许开放式发明。

虽然 Triggers（第 17 章）不是基于推断的，但它包含在教导像 Metamouse 这样的代理时有用的技术和设备。特别相关的是搜索窗口，指示相对于当前位置应查看的位置，以及放置在对象或位置上的标记，这些标记应被记住。

### 其他系统

在本书中省略的演示式编程系统中，与 Metamouse 最相关的是 Noddy [Andreae 85]、Office Clerk [MacDonald 87] 和 ETAR [Heise 89]。所有三个系统，如同 Metamouse 一样，都使用以被教导代理为中心的感官注意力焦点。Noddy 类似于 Basil，具有固定的内置焦点。Office Clerk 只有在用户明确告诉它时才会观察某物。ETAR 既进行自动聚焦也进行手动聚焦：它动态地聚焦于其机器人臂最近的对象，但也允许用户指定任务中使用的对象（类似于 Mondrian 宏中的参数）。当动态焦点中的对象在两次不同场合匹配时，ETAR 会检查循环。当序列不匹配时，ETAR 会查找其焦点对象集之间的差异，以用作条件测试。

## 结论

Metamouse 说明了一种演示式方法，用于编程高级机器（约束求解器）以执行重复的、条件的编辑。应用范围从生成复杂图纸，到构造性地指定受约束图形，再到生成简单的算法动画。

Metamouse 对 PBD 的方法是创造一种教导具有有限感官能力且表面上没有任务知识的代理的错觉。用户可以通过图形构造指定约束，从而使开放式编程成为可能。通过与代理交互，用户可以在不离开图形导向、直接操作工作模式的情况下覆盖其推断。

Metamouse 从单个示例中泛化单个操作。它推断鼠标光标（以及附加到它的任何东西）在每个编辑步骤后应移动到的位置上的约束。约束是触摸关系、方向、距离和位置。它推断变量和函数来设置它们的值，通过 cre-



ating. 搜索或重复使用对象。与大多数PBD系统一样，Metamouse采用知识密集型方法来概括动作。相比之下，它通过对多个示例（包括正例和负例）的纯语法匹配来推断程序结构。学习算法以产生规则的形式推断过程，其上下文为先前的动作。由于上下文长度可变，该规则集可以模拟任何确定性有限状态机。

Metamouse会在第一时间匹配动作并进行预测。这种积极性以四种方式帮助用户。首先，在执行重复操作时，他们能尽早获益。其次，他们可以立即检测并纠正错误。第三，避免了步骤顺序或所用方法的意外变化（这可能会阻止序列的匹配）。第四，用户在不查看任何形式的清单的情况下，对自己的程序建立了信心。

系统设计中的一些缺陷影响了其有效性。特别是，它无法使用多个示例来完善关于哪些约束相关或应使用哪些函数来设置变量的假设。虽然用户可以演示新动作来纠正错误，但Metamouse不一定能从中学习，因为其规则可能会像之前一样推断出相同的错误概括。另一个严重缺陷是它无法学习任务中先前遇到的对象上的迭代；因此，它往往无法找到用户认为显而易见的重复。

## 评估

鉴于Metamouse使用了交互和概括技术的混合体，评估其通用可编程性很难。会出现两个关键问题：原则上，它可以学习哪类过程（语言）？哪些任务容易教学？对表示和推理算法的分析应该能回答第一个问题，但这被不同模块之间具有特殊情况行为的复杂交互所模糊。过程归纳算法原则上可以学习任何图灵机程序，但Metamouse推断变量的方式限制了在对象被重复使用时匹配动作的能力，因此我们预计在实践中可学习的过程类别要小得多。我们只能将其描述如下：可学习的过程不包含任何这样的循环，即第一次迭代的第一步仅引用先前触碰过的对象——这是一个相当奇怪的限制！

第二个问题很难以可测试的形式提出。我们将“容易教学”理解为：对系统接受最少培训的普通计算机用户，能够在很少规划或修改的情况下设计出适当的演示。我们对两组不同背景的用户（地质学家和程序员）进行了测试，涉及各种能够调用系统所有推理能力的任务。我们在寻找一组相对于另一组可能具有的优势，以及某些任务可能带来的特殊困难。我们的用户研究表明，主要困难是上述可学习性的硬性限制，但容易教学的任务类别可能更小，因为用户认为用构造触摸来思考所有空间关系是不自然的。不过，有人可能会认为我们在“最少培训”上走得太远了（一页纸的手册，以及在受试者遇到两个最难任务之前不到10分钟的经验）。

可教性的关键在于隐喻，它鼓励用户发明自己的教学方式，同时意识到系统的局限性。在易于理解的隐喻能可靠地表示Metamouse之前，其学习系统需要一些改进。具体而言，我们提出：

- 更通用的集合模型
- 修改任何概括的能力
- 推断其他空间关系（相对大小、距离、对齐、内部和外部）
- 输出和输入口头描述的潜力。

最后，关于实现的一些说明。Metamouse是一个复杂的程序。当前版本包含11k行有文档的C++代码。学习系统的核心只有1k行，但其与应用程序的接口包括一个约束求解器（1k行）和访问状态的代码（2k行）。我们遗憾地观察到，用户遇到了许多我们遗漏的bug。构建和修复此类系统的困难证明了广泛使用模拟原型的合理性，这导致了第11章中描述的Turvy方法论。

Metamouse帮助我们探索了将机器学习系统应用于用户界面时出现的问题。其不足之处揭示了当人类和计算机代理人拥有截然不同的概念框架并试图合作时，困难的根源。其成功之处让我们有理由相信，在给定合适的计算模型、具有受限但灵活焦点的学习引擎，以及使用户保持在自身框架内同时给予他们精心引导和中介的计算机访问方法的教学方法的前提下，真正可教的界面是可能的。我们期待与Basil的后代合作。

## 致谢

加拿大自然科学及工程研究委员会和Apple Computer Inc.资助了这项研究。Valerio Franceschin和David Astels编写了第二版的代码；David Maulsby和Ken Kittlitz编写了第一版。Donna Choquette进行了实验。Friedrich Huber、Greg James、Antonija Mitrovic和Bruce MacDonald也对这项工作做出了贡献。*

## Metamouse

### 用途与用户

应用领域：图形编辑

目标用户：非程序员

### 用户交互

用户如何创建、执行和修改程序？用户打开录制模式，然后演示任务。当检测到重复时，Metamouse会提议执行动作。用户验证每个动作，并可以撤销和纠正动作。Metamouse假设用户将使用图形构造来使对象之间的关系明确化。

关于功能和推断的反馈：Metamouse显示黑色图钉以显示它猜测为重要的交点。Metamouse在学习阶段执行任务时，要求用户通过在对话框中单击是或否来确认每个动作。

### 推断

推断：Metamouse构建一组测试-动作规则来模拟用户的动作。测试检查当前上下文。Metamouse检查动作中的每个对象，看它是否出现过。如果是，则先前的出现被用作数据描述符。Metamouse接下来确定动作中哪些触摸关系是重要的。然后它将（概括后的）动作与先前的动作进行比较。如果检测到匹配，它会推断出重复并开始预测动作。

如果用户执行的动作与预期的不同，Metamouse可以生成条件分支。

示例类型：Metamouse从单个示例中概括单个动作，并从多个示例中概括循环和分支。

程序构造：变量、迭代、条件语句。

### 知识

信息类型和来源：关于图形对象的知识（例如线段的中点）。关于交点重要性的启发式规则（例如，一个矩形的角触碰另一个矩形的角非常重要）。

### 实现

机器、语言、大小、日期：11,000行有文档的C++代码（4k PBD，3k应用程序，4k用户界面），1988年。

## 图1. 重新格式化地址列表

| 姓名 | 地址 | 城市 | 邮政编码 | 电话 |
|------|------|------|----------|------|
| John Bix | 2416 22 St., N.W. | Calgary | T2M 3Y7 | 284-4981 |
| Tom Bryce | Suite 1, 2741 Banff Blvd., N.W. | Calgary | T2L 1J4 | 229-4567 |
| Brent Little | 2429 Cherokee Dr., N.W. | Calgary | T2L 2J6 | 283-5678 |
| Mike Hermann | 1604 Centre Street, N.W. | Calgary | T2M 3N6 | 234-0001 |
| Helen Binnie | 2416 22 St. | Vancouver | E2D R4T | (405) 220-6578 |
| Mark Williams | 456 45 Ave., S.E. | London | F6E Y6R | (678) 1234-9876 |
| Gordon Scott | Apt. 201, 102 Blakiston Dr., N.W. | Calgary | T2L 1J7 | 289-8880 |
| Phil Gee | 1124 Brentwood Dr., N.W. | Calgary | T2L 1J4 | 286-7000 |

- John Bix，
  2416 22 St., N.W.，
  Calgary，
  T2M 3Y7。

- Tom Bryce，
  Suite 1，
  2741 Banff Blvd., N.W.，
  Calgary，
  T2L 1J4。

- Brent Little，
  2429 Cherokee Dr.，
  N.W.，
  Calgary，
  T2L 2J6。

- Mike Hermann，
  1604 Centre Street，
  N.W.，
  Calgary，
  T2M 3N6。

- Helen Binnie，
  2416 22 St.，
  Vancouver，
  E2D R4T。

- Mark Williams，
  456 45 Ave., S.E.，
  London，
  F6E Y6R。

- Gordon Scott，
  Apt. 201，
  102 Blakiston Dr.，
  N.W.，
  Calgary，
  T2L 1J7。

- Phil Gee，
  1124 Brentwood Dr.，
  N.W.，
  Calgary，
  T2L 1J4。





# TELS：从示例中学习文本编辑任务

Ian H. Witten 和 Dan Mo

## 引言

使用交互式文本编辑器的人经常会遇到简单的重复编辑任务，这些任务手动执行既琐碎又乏味，但又难以自动化。当文本缺乏正式结构时，结构化编辑器或简单的键盘宏都无法胜任。定制程序通常不值得考虑：这些任务充满了特殊情况，会推高程序的成本，而该程序可能只使用一次。

图 1–3 说明了三项此类任务。它们都涉及重新格式化文本数据库：地址列表、一组比赛得分和参考文献。每项任务都可以使用具有宏定义功能的编辑器来完成，但这需要仔细的事先规划，并且第一次很难做对。此外，任何编程解决方案都存在过度僵化的问题——在现实中，任务是逐步定义的，并且可能会随着遇到更多示例而扩展。在实践中，人们可能通过手动编辑每个条目来完成此类任务，也许在可行时使用全局查找和替换来执行子任务。

通过示例编程似乎是解决这些问题的自然方法。与其编程任务，用户只需演示任务的示例，

### 图 2. 重新格式化简单数据库

```
Cardinals 5, Pirates 2.
Tigers 3, Red Sox 1.
Red Sox 12, Orioles 4.
Yankees 7, Mets 3.
Dodgers 8, Giants 4.
Brewers 9, Braves 3.
Phillies 2, Reds 1.
```

```
GameScore[winner 'Cardinals'; loser 'Pirates'; scores [5,2]].
GameScore[winner 'Tigers'; loser 'Red Sox'; scores [3,1]].
GameScore[winner 'Red Sox'; loser 'Orioles'; scores [12,4]].
GameScore[winner 'Yankees'; loser 'Mets'; scores [7,3]].
GameScore[winner 'Dodgers'; loser 'Giants'; scores [8,4]].
GameScore[winner 'Brewers'; loser 'Braves'; scores [9,3]].
GameScore[winner 'Phillies'; loser 'Reds'; scores [2,1]].
```

如何执行它，从中合成一个自行执行任务的程序。[Nix 84] 通过仅查看输入和输出，并寻找将输入文本块映射到相应输出块的转换，研究了将“示例”技术应用于文本编辑。虽然这对于图 2 那样严格结构化的任务（取自 Nix 的论文）效果良好，但当面对涉及规则和例外的不那么人为的转换时，如图 1 和 3 所示，它就会失效。相比之下，本文开发的方案采用过程式立场：记录编辑操作并将其概括为一个将输入转换为输出的程序。这似乎为复杂、结构松散的编辑问题提供了更好的潜力，其中可能出现许多不同的情况。

## 逐示例讲解

一种名为 TELS 的文本编辑示例编程原型方案于 1988-89 年设计并构建 [Mo 89]。为了了解系统的运行情况，请考虑图 1 的地址列表重新格式化任务。问题是获取写在单行上的姓名和地址，并重新格式化它们，使姓名、街道地址、城市和邮政编码分别位于不同行，且电话号码不出现。

要以常规方式自动化此任务，人们会为姓名和地址构建一个解析器。解析器需要知道，例如，Calgary 是一个城市；邮政编码和电话号码具有特定的格式；以及

### 图 3. 重新格式化参考文献

```
*Abi-Ezzi, S.S.
*D 1986
*T An implementer's view of PHIGS
*J Computer Graphics and Application
*V 12-23
*D January
*O
*K *
*A Ackley, D.H.
*A Hinton, G.E.
*A Sejnowski, T.J.
*D 1985
*T A learning algorithm for Boltzman machines
*J Cognitive Science
*P 147-169
*K *
*A Addis, T.R.
*A Hinton, G.E.
*D 1987
* . . .
```

```
* . . .
*T A framework for knowledge elicita
*J Proc First European Conference on
*O September
*K *
*A Allen, J.F.
*A Maintenan, J.A.
*D 1986,
*T Planning using a temporal world m
*J Artificial Intelligence
*P March
*K *
*A Allen, J.F.
*D 1983
*T Maintaining knowledge about tempo
*J Comm ACM
*V 26
*P 832-843
*O May
*D May
*K *
```

Abi-Ezzi, S.S. (1986), "PHIGS 的实现者视角", Computer Graphics and Applications, 第 12–23 页, 2 月。
Ackley, D.H., Hinton, G.E. 和 Sejnowski, T.J. (1985), "Boltzman 机器的学习算法", Cognitive Science, 第 9 卷, 第 147–169 页。
Addis, T.R. 和 Hinton, G.E. (1987), "知识获取框架", 第一届欧洲知识获取会议论文集, 9 月。
Allen, J.F. 和 Koomen, J.A. (1986), "使用时间世界模型进行规划", Artificial Intelligence, 3 月。
Allen, J.F. (1983), "关于时间实例的知识维护", Comm ACM, 第 26 卷, 第 832–843 页, 5 月。

城市的象限可以是 N.W.、S.W. 等，并且旨在构成街道地址的一部分；等等。但是，新信息和例外情况不断出现。

例如，在第二个示例中，我们发现套房号应单独占一行（示例 7 中还有公寓号）。我们发现 Banff 虽然会出现在城市列表中，也可以是街道名称的一部分。示例 5 和 6 为电话号码格式带来了新变化。示例 6 中该人的姓氏有一个错误，这不会造成任何困难，但不祥地预示着，如果示例中更关键的部分拼写错误或输入错误，可能会出现问题。

使用 TELS 时，这项工作的处理方式截然不同。用户开始编辑，向系统发出信号表明正在这样做，并以自然的方式编辑第一个块。她在 "Bix,m" 之后的位置（此处使用符号 "m" 使空格字符可见）进行选择并键入 RETURN。她在 "N.W.," 之后的位置进行选择并键入另一个，然后在 "Calgary," 之后进行选择。最后，她选择电话号码 "284-4983" 并再次键入 RETURN 以删除它并插入一个分隔空行。最后，她向系统发出信号表示示例结束。基本上，用户在每个逗号后都键入了 RETURN，但 "N.W." 是特殊的，电话号码也是。

现在 TELS 接管了。它建议在 "Bryce," 之后选择位置并插入 RETURN，用户接受了这些建议。（显示和接受建议的用户界面很简单，并不特别新颖；本文侧重于示例编程方面。）在 "Suite 1," 之后也会发生同样的情况。然后系统建议在 "2741 Banff Blvd.," 之后插入 RETURN，但用户拒绝了，将光标移至 "N.W.," 之后并键入 RETURN。示例的其余部分被正确预测，接下来的两个示例也是如此。但是，在 "Helen|Bonnie" 行上，只选择了电话号码 "(405) 220-6578" 的最后七位数字，用户不得不纠正这一点。下一行又出现问题，RETURN 被建议在 "S.E.," 之前而不是之后；用户再次进行了更正。任务的其余部分被正确执行。

本示例中的文本是我们所说的“半结构化”文本：用户可以识别地址、电话号码等，但系统没有这些概念，只能用字母、分隔符和数字等单位以及它们的组合（如单词、行和段落）来解释用户操作。这与 [Myers 91b] 的方法形成对比，后者从文档结构的内置知识出发，将编辑操作与结构元素相关联——在我们的示例中，即姓名、街道地址等元素。

## 原则

我们的工作基于五条简单的原则，这些原则部分源于一项初步实验，该实验使用了几种不同的编辑任务，所有任务都需要重新格式化半结构化信息块。向 12 名受试者展示了这些任务，并观察他们使用简单的文本编辑器进行工作。





## 采用抽象编辑模型

用户完成给定编辑任务的方式多种多样，这使得基于过程的性能模型难以奏效。例如，移动到下一段第二行末尾可能需要多次鼠标点击，具体取决于用户如何确定最终目标；或者可以通过无数种基本移动命令的组合来完成。因此，我们将编程之示范建立在一个抽象编辑模型之上，该模型提供了一小组简单的操作。例如，它包含一个单一的 select 操作，涵盖了所有点击和移动序列。许多编辑动作——例如 search-and-replace——实际上是预设的过程，在有效的编程之示范环境中可能不需要提供。

我们的编辑模型支持当前文本位置的概念，该位置可以是某个位置，也可以是一段选定的文本，并支持以下操作：

- insert 在当前位置放置文本，如果有选中文本则替换它；
- locate 允许用户指定当前位置；
- select 允许用户将一段文本指定为当前位置；
- delete 删除当前选定的文本。

在实践中，用户可能通过一系列较低级别的操作来完成上述任何操作。例如，可以使用多个 next-line 和 next-character 命令来定位位置；可以使用 mark 和 copy-region 命令来选定文本。在发生任何泛化之前，此类序列会被映射为单个操作。上述四个操作构成了一个简单的编辑器，其有用性可通过额外操作得到大幅提升。许多命令可以在不影响设计的前提下纳入编程之示范方案，例如：

- search 查找指定的文本模式并将其选中；
- cut 删除当前选定的文本并将其保存在缓冲区中；
- paste 将缓冲区的内容插入当前位置。

## 为每个编辑动作记录丰富的上下文

编辑痕迹被记录为动作和属性的序列。上述四个操作——insert、locate、select、delete——对应四种动作类型，它们是学习系统的原语。insert 和 select 具有一个记录相关文本字符串的参数。

为了恢复因忽略单个 *move* 命令的细节而丢失的信息，有必要推断出决定 *locate* 动作目标的信息。因为用户心中可能有几种不同的定位过程（例如，跳过固定数量的单词或行，定位单词或段落的开头，查找某个左侧或右侧上下文），因此记录尽可能多的相关信息是有价值的。每个动作都会记录描述其发生位置的属性。这些属性依赖于将文本分解为字符、单词、行和段落等单位的词法分解。当然，不同的应用可能需要不同的词法类别——我们并非在推广我们特定的属性选择，而是推广基于这些属性的泛化方法。

使用三种基本类型的属性。第一种通过指定前后单词来描述当前位置的局部上下文。第二种提供相对于封闭文本单位（如文件、段落或行的开头、中间或末尾）的位置信息：我们称这些为“词法”属性。与局部上下文相比，词法属性提供的信息更不局部，也少得多。第三种测量相对于先前位置的相对距离，可以用字符、单词、行和段落等单位表示。

## 从单个示例中学习

此技术旨在编辑由明确定义的文本块组成的半结构化数据库。用户在第一个块上演示过程，并在完成时通知系统。在编辑第一个块期间不会进行预测，因为预测可能不可靠。另一方面，用户没有机会在多个块上演示过程，因为这会导致任务执行的自由变化，从而加剧学习的难度。

## 出现错误时扩展程序

在实际的重复编辑任务中，后续文本块通常会偏离第一个块的格式——数据库并不表现出完全僵化、重复的结构。为了适应这种情况，用户必须能够即时扩展过程以应对新情况。这是一种对通过示范教授的程序进行在线调试的方式。

## 让用户练习

我们观察到，用户在开始时通过试错来执行重复编辑任务，并在进行一些实验后才确定合适的编辑过程。提供练习模式以发现合适的过程是有价值的。这可以简单地采取一个命令的形式，该命令将第一个文本块重置为原始状态，在每次练习尝试后调用。

在 TELS 中，编程之示范分为三个阶段：记录痕迹、将其泛化为程序，以及执行和扩展它。在简短的练习会话之后，用户会为手头的任务确定编辑策略，然后在第一个文本块上执行正常的编辑操作。这些操作会被静默记录。完成第一个块后，用户会向系统发出信号进入第二阶段，根据记录的痕迹创建初始程序。然后系统开始在下一个文本块上执行程序，生成用户可以接受或拒绝的预测。当预测被拒绝时，用户必须指示正确的操作，程序会自动扩展以适应它。

## 创建程序

创建程序涉及将痕迹（实际上是一个直线程序）泛化为包含变量和循环及分支等控制结构的过程。其思路是识别要合并为单个过程步骤的步骤，并泛化其属性。这是一个归纳过程，任何提出的解决方案在特定情况下都难免存在不足。幸运的是，编辑环境的交互性质让用户有机会纠正归纳中的不足。

### 识别要合并的步骤

为了形成循环并提高动作序列的可预测性，会合并痕迹的不同步骤。一般来说，目标是找到能够解释痕迹的最小程序。然而，程序大小与其“解释”痕迹的准确性之间存在权衡。这种权衡可以用预测的熵来表示 [Witten 91]，最佳程序是优化熵的程序。不幸的是，找到它需要枚举所有能够解释痕迹的程序，而这类程序数量庞大 [Gaines 76]。

实际系统不会尝试枚举和评估所有程序。相反，它们会形成“上下文”模型，在步骤出现在足够相似的上下文时合并相似步骤 [Witten 86]。翻译到编辑领域，这些产生了经验法则：

- 仅合并涉及相同动作的步骤；
- 在决定是否合并两个步骤时，考虑它们的邻居。

我们还通过添加规则来限制合并，以消除重叠循环但允许嵌套循环：

- 如果合并会创建进入已形成循环的分支，则不合并步骤。

第一条规则源于这样一个事实：形成的程序必须可执行，才能对用户有任何好处——诸如 insert-or-select 之类的欠指定动作无济于事。然而，参数不同的动作可以合并。例如，具有不同字符串的两个 select 动作——如图 1 前两行中的“284-4983”和“229-4567”——可以通过查找涵盖两者的正则表达式来合并，如下文所述。另外，指定不同文本的 insert 动作也可以合并：虽然这不会产生可执行的程序步骤，但可能反映出任务固有的不可预测性。

步骤涉及相同动作并不一定意味着它们在过程中扮演相同的角色。不加区别地合并步骤，即使它们匹配，也会因丢失过程中的正确上下文而降低可预测性。第二条规则强调了上下文的重要性，但并未提供决定使用多少上下文的依据。我们当前的实现不考虑上下文，但允许用户纠正由过度泛化引起的错误。

### 泛化属性和参数

与 *locate* 动作关联的属性在合并步骤时必须合并，*select* 动作的参数也是如此。机器学习文献中已识别出许多泛化数据类型的方法。我们需要泛化词法属性（文本单元的开头、中间或末尾）、数值属性（相对距离）和字符串（局部上下文）的方法。




前两个很简单。在每个单位（文件、段落、行、单词）中，“开头”和“结尾”值被概括为“极端”，而“中间”值被概括为“任意”。例如，行首和行尾被概括为行极端；如果行中也存在，则放弃行内位置约束。不同的绝对位置属性根据单词、行、段落、文件的层级进行处理。例如，由于行首意味着单词开头，如果存在前者，则丢弃后者。

数值属性仅在每个步骤的每次出现中保持不变时才会影响过程。例如，在每个第三个单词上执行步骤会导致“单词”度量保持不变。更重要的是，这些属性用于限制系统必须在其中搜索特定上下文的区域或“注意焦点”。例如，如果自上次编辑操作以来跳过的单词数和行数有所变化，但段落数保持为零，那么在寻找执行当前步骤的新上下文时，注意力将限制在当前段落。此外，这些属性的符号决定了定位新位置时的搜索方向。

### 概括字符串

字符串，例如选择操作的参数，会被概括为涵盖不同示例的字符串表达式。找到满足给定示例集的正则表达式是微不足道的，因为它最多只是示例列表。为了进一步约束问题，人们可能会寻找满足示例的最小正则表达式。这可以通过从小到大枚举所有表达式来找到，但不幸的是，这在计算上是不可行的。

相反，TELS 使用一种查找公共子序列的启发式方法来概括字符串。单个字符通过类层次结构相关联，其中包括字母、数字、标点、小写、非字母数字等类别，并且这种关系被扩展到来自同一类的连续字符串。然后识别公共子序列。例如，假设要合并字符串“Bix,a”和“W,. a”。这发生在图 1 的任务中，下面将更详细地讨论。首先识别它们的公共子序列“， a”。然后从公共子序列和第一个字符串构建模式“[letter] *,a”。方括号表示法表示该类中的一个字符，其他字符（逗号和空格）按字面解释，“*”表示重复一次或多次。但是，这与第二个字符串不匹配，因此模式被概括为“[character] *，”a”。

合并文本属性的启发式方法倾向于发现描述字符串中存在的字符类公共子序列的特定模式。例如，“299-2299”和“222-8888”的最长公共子序列是“2···22···”（其中省略号“···”代表任何字符串），但启发式方法发现的模式是“2···”。

虽然识别可合并的步骤仅提供与步骤关联的字符串的正面示例，但负面示例将来自在不同文本块上执行该过程。事实上，从跟踪形成过程后，可以通过将该过程重新应用于同一跟踪并找到因过度概括而做出错误预测的位置来发现负面示例（尽管在当前实现中实际上并未这样做）。上述方法都不处理负面示例，除了正则表达式的枚举技术。我们的临时解决方案是在遇到时将“负面示例”（或从多个负面示例概括的模式）与模式一起存储。

概括上下文属性的问题与概括选择参数的问题略有不同，因为上下文的范围定义不明确——不清楚前置上下文应向左延伸多远，也不清楚后置上下文应向右延伸多远。最简单的解决方案是选择一个构成上下文的单位，例如单词。不幸的是，这消除了发现依赖于更大上下文的规则的可能性。最好在几个不同的词汇级别上携带上下文：单词、行、句子。由于每个级别的不同示例将由字符串概括方法合并，这将允许发现任何出现的规律，无论其级别如何。然而，在当前系统中并未这样做。

## 执行和扩展程序

一旦从第一个文本块的操作跟踪创建了程序，它就会在后续块上执行。“执行”程序步骤的过程取决于涉及的特定操作。

指定插入操作的步骤可能会也可能不会指定要插入的文本。例如，如果我们要将电话号码插入类似图 1 的地址列表中，系统显然无法预测实际号码。但是，如果我们要插入区号，并且它们都相同，那么系统就能建议它们。在前一种情况下，用户只需被邀请输入文本。在后一种情况下，建议的插入将提交审批。如果未获批准，系统必须决定是将程序步骤概括为具有未指定文本的 *插入* 操作，还是创建带有新文本参数的替代步骤并将其链接到程序中。这是与从跟踪构建过程时是否合并两个跟踪步骤相同的决定，并以相同方式处理。如果用户指示 *插入* 操作不合适，系统会要求正确操作，并使用与初始过程构建相同的方法相应修改过程。

我们当前系统不支持的其他操作，如 *删除*、*剪切* 和 *粘贴*，可以以同样的方式执行，即告知用户建议的操作，等待确认，并在出错时请求正确操作。

涉及在文本中查找位置的操作情况更为复杂。文本从当前位置扫描，直到属性匹配为止。扫描方向由 *相对距离* 属性的符号指示。扫描向前延伸到末尾（或向后延伸到开头）的最小文本单元（单词、行或段落），该单元包含了此步骤的所有先前执行（即其 *相对距离* 计数为零）。匹配模式由与程序步骤关联的上下文规范给出，在 *选择* 操作的情况下则由参数给出。在扫描中，尊重先前执行中保持不变的位置词汇属性（如文件、段落或行等文本单元的开头、中间或结尾）。

如果找到满足这些约束的位置，系统会告知用户建议的位置和操作。如果操作正确但位置不正确，则请求正确位置并更新与程序文本关联的属性。如果操作不正确，则请求正确操作并修改程序。

在更新程序步骤以适应应执行的新位置时，有两种情况。如果扫描过程遗漏了正确位置，则程序步骤过于专用，必须概括，以便下次能找到正确位置。这涉及概括上下文属性（*选择* 操作的情况下为参数），以涵盖新的正面示例。但是，如果扫描找到的位置早于用户指示的位置（例如在编辑图 1 的第二行时，RETURN 被建议放在“M.W.,”之前而不是之后），则程序步骤过于一般，必须进行修改以避免将来找到不正确的位置。这涉及专用化上下文属性（*选择* 操作的情况下为参数），以抑制匹配新位置，实际上将不正确的位置视为负面示例。如果尚未匹配，可能还需要概括这些属性以确保确实匹配正确位置。

假设现在扫描未能找到满足属性值所表示约束的位置。系统不会向用户报告程序步骤无法执行，而是可以寻找属性概括版本的匹配。这可以通过三种方式实现。可以增加扫描范围，可以覆盖词汇属性，或者可以概括上下文模式。不清楚如何最好地平衡这三种可能性。无论如何，如果减弱属性约束确实允许扫描为程序步骤找到位置，系统会像以前一样建议该操作，如果接受，则会概括属性以涵盖新位置，就像用户建议的那样。

总之，每当执行程序步骤涉及在文本中查找位置时，与该步骤关联的属性都用于约束位置。可能会发生两种错误。过度概括错误会导致过程将步骤与不应匹配的位置匹配。过度专用错误会导致它错过应匹配的位置。这两种情况都通过相应地概括或专用化程序步骤的属性来处理。

第三种错误是程序结构不正确，当预测的操作实际上是不正确的（与在不正确位置预测正确操作形成对比）时会发生这种情况。过程执行被暂停，用户手动演示正确操作或一系列操作。然后系统将新的跟踪片段合并到现有程序中。




我们回到第2节讨论过的地址列表任务（图1）。图4显示了构成该任务第一个文本块编辑跟踪的一系列动作和属性，每行一个动作。涉及的动作包括键入字符串、单击以重新定位光标以及选择一段文本。图的第一行表示光标在“Bix, u.”之后的初始位置。这是一个*位置*动作，其属性已记录：本地上下文（在“Bix, u”和“2416”之间）；距离前一位置的距离——在此例中为示例的开头——以字符（10）、单词（2）和行（0）计；以及词汇属性（单词开头；行中间；段落和文件）。第二行表示该处键入的回车；以此类推。左侧一列椭圆的序列表示从示例中创建的初始“程序”，采用状态转换形式。请注意，系统在记录跟踪时会忽略多余的动作，例如连续的鼠标单击。

程序创建机制将图4的跟踪概括为图5的过程。用户不参与此概括过程：它完全在幕后进行。当节点的动作（以及适用的参数）相同时，即视为可合并。例如，T1、T3和T5是可合并的，T2、T4和T6也是如此。每当节点合并时，就会形成循环。但是，只有当合并不会导致分支进入已形成循环的主体时，可合并的节点才会实际合并。例如，图4跟踪中的步骤T8不会与图5的状态S2合并，尽管它们具有相同的动作，因为这将涉及分支进入循环。

对于*位置*动作，需要对其属性进行概括。图6显示了一个概括示例。序列概括器确定应合并跟踪元素T1、T3和T5，并将它们的属性合并为图5程序中状态S1的属性。这指定了一个“click”动作发生在“[character] *，”和“[alphabetic] **”之间，位于当前位置所在的同一行（因为“lines”中的“distance”为0），并且在单词开头。（“[character] **”和“[alphabetic] **”在图中分别缩写为“(c)”和“(a)”**。）

### 图4. 地址列表任务第一个文本块的跟踪

| 动作 | 属性 |
| :--- | :--- |
| | ...... 上下文 ...... ...... 距离 ...... ...... 位置 ...... |
| | 前 后 字符 单词 行 单词 行 段落 文件 |
| 11 单击 | Bix, # 2416 +10 +2 0 开始 中间 中间 中间 |
| 12 键入回车 | |
| 13 单击 | N.W., # Calgary +19 +4 0 开始 中间 中间 中间 |
| 14 键入回车 | |
| 15 单击 | Calgary, # T2M +9 +1 0 开始 中间 中间 中间 |
| 16 键入回车 | |
| 17 选择 '284-4983' | |
| 18 键入回车 | |

一旦根据第一个文本块上的动作跟踪创建了程序，它就会在必要时在用户协助下对后续块执行。（事实上，最好撤销修改并在第一个文本块上也重新执行该过程，既为了进行初步调试，也为了向用户展示学到了什么和没有学到什么。在本示例中，该过程在第一个块上的失败方式将与在第二个块上完全相同。）

考虑将图5的程序应用于图1的第二个块（在此例中为一行）。状态S1找到第一个逗号（在姓名之后），S2建议一个回车字符，用户接受。在找到满足S3的位置之前，先找到满足S1的位置（在“Suite#1, #”之后），因此S2建议另一个回车，也被接受。现在S1找到“Banff#Blvd.”后面的逗号，并在此处建议回车。这不是用户想要的。她拒绝了预测，并被邀请正确定位光标。

这是一个过度概括错误的示例。先前上下文“Blvd., #”和后续上下文“N.W., #”被记录为程序状态S1的负面示例。这些将阻止S1匹配具有以下任一上下文的位置：

### 图5. 从跟踪创建的程序

| 动作 | 属性 |
| :--- | :--- | :--- | :--- |
| | ...... 上下文 ...... | ...... 距离 ...... | ...... 位置 ...... | |
| | 前 后 | 字符 单词 行 | 单词 行 段落 文件 | |
| S0 启动 | | | |
| S1 单击 | [c]*,= [a]* | 0 | 开始 中间 中间 中间 |
| S2 键入回车 | | | |
| S3 选择 '284-4983' | | | |
| S4 键入回车 | | | |
| S5 停止 | | | |

将来的这些上下文。此外，用户指示的正确位置的上下文将与状态中指定的上下文合并，使用先前描述的字符串概括程序，以确保将来确实会选择正确的位置。在此例中，该位置的先前和后续上下文分别为“N.W., n”和“Calgary, n”，它们已经分别与状态中存储的模式“[character]”、“n”和“[character] *”匹配。（当前系统对用户指定的目标位置之前可能出现的其他负面示例视而不见。同样，最好撤销并重新执行程序步骤以尽早识别错误。）

程序继续正确预测“Calgary, n”后面的回车字符。这使其处于状态S2。现在它无法为S2的任何后继状态（S1和S3）识别位置。因为S3中的模式“284-4983”是特定的，所以它被临时概括为字符类层次结构上一级，即“(digit) *(op) [digit] *”，并再次寻找匹配。这确实找到了任务第二行末尾的“229-4567”，因此程序预测将选择该项目。（如果未找到匹配，模式“[digit] *(op) [digit] *”将进一步概括为“[alphanumeric] *(non-alphanumeric) [alphanumeric] *”，以此类推。）当用户接受此预测时，状态S3的选择动作将被概括为

### 图6. 将跟踪元素T1、T3和T5概括为程序步骤S1

| 动作 | 属性 |
| :--- | :--- | :--- | :--- |
| | ..... 上下文 ..... | ..... 距离 ..... | ..... 位置 ..... | |
| | 前 后 | 字符 单词 行 | 单词 行 段落 文件 | |
| T1 单击 | Bix... 2416 | +10 +2 0 | 开始 中间 中间 中间 |
| T2 单击 | N.W.,... Calgary | +19 +4 0 | 开始 中间 中间 中间 |
| T3 单击 | Calgary... T2M | +9 -1 0 | 开始 中间 中间 中间 |
| S1 单击 | [c]... [a]* | 0 | 开始 中间 中间 中间 |

为“2[digit]* -4[digit]*”，以容纳其实际应用过的两种模式。

在第三个及随后直到第五个文本块上，系统都能正确预测所有动作。然而，在“Helen&Binnie”行上，其中电话号码“(405) 220-6578”格式不同，它仅选择了“220-6578”并预测一个剪切动作。用户拒绝此动作并选择整个字符串“(405) 220-6578”。然后重新调用字符串概括算法，将先前的模式“2[digit]* -[digit]*”概括为“[character]* 2[digit]* -[digit]*”。

在第六个块上，回车被预测紧接在“S.E., a”之前，因为仅存储了“N.W., a”作为负面示例。当用户拒绝此预测并指示单击动作的正确位置时，系统将负面示例模式概括为也匹配“S.E., a”。

## 评估

该程序在图1-3的任务上进行了测试。尽管许多组件以简单的方式实现，但它在所有任务上表现良好。然而，这些任务在开发和调试程序时使用过，因此不应将其视为对程序能力的恰当测试。表1总结了结果。

在地址列表任务（图1）上，对第一个块手动执行该过程产生了8个步骤的跟踪（图4），用于形成一个6节点的过程（图5）。在第二个块上执行此过程产生了10个编辑动作，其中9个对应于用户接受的预测。位置选择和相应动作都呈现给-



| 块编号 | 执行的操作 | 接受的预测 | 调试器使用次数 | 过程中的节点 |
|---|---|---|---|---|
| 1 (跟踪) | 8 | | | 6 |
| 2 | 10 | 9 | 1 | 6 |
| 3 | 8 | 8 | 0 | 6 |
| 4 | 8 | 8 | 0 | 6 |
| 5 | 8 | 7 | 1 | 6 |
| 6 | 8 | 7 | 1 | 6 |
| 其余 | 8 | 8 | 0 | 6 |
| 1 (跟踪) | 11 | | | 13 |
| 其余 | 11 | 11 | 0 | 13 |
| 1 (跟踪) | 20 | | | 20 |
| 2 | 26 | 18 | 3 | 28 |
| 3 | 22 | 20 | 2 | 28 |
| 其余 | 20 | 20 | 0 | 28 |

所有内容一起以单个对话框的形式呈现给用户。因此，这9个预测实际上只对应了生成并被接受的5个对话框。用户总共在三个点上拒绝了系统的预测并替换为自己的预测：上文已分别描述过。

第二个任务被包含进来，是因为Nix [Nix 84]曾将其作为其基于示例的编辑系统的示例进行过研究。该跟踪立即被泛化为正确的程序。

参考文献列表任务（图3）更为复杂。第二个块与第一个块的不同之处在于：包含三位作者而不是一位，存在卷号，且没有月份。第三个块有两位作者，但没有卷号或页码。最后两个块没有引入任何新情况。尽管如此，尽管存在这种程度的变化，系统做出的绝大多数预测都证明是正确的。

执行这三项任务所付出的努力（以击键次数和鼠标点击次数计量），在使用和不使用“通过示例编程”系统的情况下进行了比较。在图1的任务中，使用该系统只需要三分之一的鼠标点击次数和三分之一的击键次数。图2的任务节省了更多，因为如果没有学习系统，固定字符“GameScore[winner=”和“;|loser=”会一遍又一遍地被输入（尽管真实用户可能会更灵活）。图3需要稍多于一半的鼠标点击次数和击键次数，因为必须使用调试器来指示系统形成分支并提供输入。当然，这些数据很大程度上取决于被编辑的块的数量，但它们大致表明了此类任务所能节省的工作量。

有人完全有理由质疑，基于击键次数和鼠标点击次数的评估是否能提供衡量“通过示例编程”系统对用户帮助的有用指标。也许，真正的问题在于用户必须投入到其动作中的思考量，而不仅仅是实际执行这些动作的机械难度。为了评估这一点，可以使用基于熵的度量来确定用户决策的信息含量 [Witten 91]。然而，这同样存在争议：诸如出错的感知后果（这将受到是否有令人满意的撤销功能的强烈影响）以及失败预测与用户对任务难点理解之间的关系等问题，在实践中可能会压倒基于统计的论证。

对“通过示例编程”系统进行真正的评估，只能通过受控的用户研究来实现。不幸的是，我们的试点实现不够健壮，无法支持与实际用户进行关于半结构化文本编辑过程方法有效性的适当人因测试。此外，测试涉及任何形式适应或学习的系统是一项重大工作，正如我们在测试用于图形化通过示例编程的METAMOUSE系统 [Maulsby 91] 和用于键盘加速的PREDICT系统 [Darragh 92] 时所发现的那样。尽管如此，这显然是未来研究的一个重要领域。

## 结论

通过示例编程是一种帮助用户处理涉及半结构化文本的重复编辑任务的有前途的方法。尽管它特别适合除了手动执行编辑别无选择的非程序员，但它对程序员也可能有用——即使是在UNIX环境中、拥有丰富软件工具的知识丰富的用户，也常常最终手动重新格式化文件。

此处采用的过程方法，即将用户操作的跟踪泛化为程序，与仅在输入和输出上运行的Nix的 [Nix 84] 那种模式匹配-替换方案相比，具有显著优势。其劣势——即跟踪令人困惑，因为用户有多种方式做同一件事——通过以下方式得到缓解：(a) 使用简单的抽象编辑模型，而不是原始的低级命令；以及 (b) 尽快形成程序，并用它向用户建议操作，从而限制任务执行中的自由变化。在连续示例上执行程序并在必要时对其进行“调试”，提供了一种自然的方式来逐步扩展它，从而避免了需要预先考虑问题定义；这与过程模型非常契合。

我们的试点实现存在诸多不足。它嵌入在一个“玩具”编辑器中，并不声称自己是一个可用的软件工具。为了获得一个可工作的原型，决定将每个组件尽可能简化。例如，在选择操作中，属性被丢弃，只关注所选文本本身；这意味着无法按上下文进行选择。更一般地说，尚未认真尝试解决不同属性所施加约束之间冲突的一般问题；这值得进一步研究。程序构建方法存在重要缺陷，因为尽管它试图禁止结构不良的程序，但节点合并策略相当简单化，过于轻易地合并节点，构建出类似意大利面条的程序，在最简单的情况之外的所有情况下都会产生异常行为。例如，如果图3中的任务扩展为包含更多不同格式的参考文献条目示例（带有出版社和出版地点的书籍、编辑文集中的论文等），程序构建方法将实际上崩溃，有用的预测将不再出现。

系统的某些部分依赖于本质上是临时性的文本词汇特征。例如，距离度量和位置指示器等属性基于将文本划分为字符、单词、行和段落。字符串泛化方法依赖于特定的字符类层次结构。这些单元的定义实际上应该对正在编辑的文本类型敏感。

尽管存在不足，试点实现已证明了通过示例编程的过程方法在重复文本编辑中的可行性。如表1所示，它在三个示例任务中提供了大量帮助，方法是在第一个文本块上学习过程的本质，并在其余块上执行该过程，只需少量调试即可。

在该领域中，用户对通过示例编程的接受度尚未得到研究。我们认为，此处采用的过程方法最有可能使系统的操作对用户尽可能透明和自然：它像人一样按顺序执行编辑操作，并寻找上下文线索来确定在哪里执行编辑操作。然而，这一信念仍有待验证。

## 致谢

本研究得到加拿大自然科学与工程研究委员会的支持。我们从Dave Maulsby和Bruce MacDonald的贡献中受益。

## TELS

### 用途与用户

应用领域：文本编辑
领域内的任务：重新格式化文本数据
预期用户：非程序员

### 用户交互

#### 用户如何创建、执行和修改程序？

用户记录任务的一个完整示例——即编辑一个文本块。当用户指示块结束时，TELS进入执行模式。系统将对其余文本块预测操作。它会逐步确认每个操作。预测操作可能涉及程序的幕后泛化。如果TELS出错，用户将被邀请进入调试阶段，这实际上会恢复到学习模式。没有程序视图。用户通过调试来修改程序。

### 推理

推理：如果参数相似，TELS会合并具有相同“操作”（插入、定位、选择或删除）的步骤，例如常数或格式相同的字符串（例如，“3023 Blakiston Dr.”和“1124 Brentwood Dr.”的格式为“[digit]* [space] [letter]* [space] Dr.”）。

示例类型：TELS从单个文本块中学习，该块可能包含某些步骤的多个示例。然后，随着用户确认或纠正后续预测，它会逐步泛化或修改构建的程序。它从多个示例中泛化字符串模式和过程。如果用户拒绝一个预测，TELS会将预测的文本选择视为负示例：在搜索时，TELS会跳过与负示例匹配的任何选择。

程序构造：变量、循环、嵌套循环和条件语句。

### 知识

#### 信息的类型和来源：

用户操作被映射为四个高级编辑命令——插入、定位、选择和删除。对于每个操作，TELS都知道选择前后的单词、选择在文档中的位置，以及选择相对于其先前位置的相对距离。TELS对字符（例如数字、字母、字符）以及行和段落中的位置具有泛化层次结构。

### 实现

机器、语言、大小、日期：Macintosh；Pascal（使用MiniEdit例程）。1988-89年。





## MESSAGE

主题：你在哪里？
发件人：JONES3

Allen，
我本以为昨天午餐能见到你。发生了什么？

![](img/51caaf34f55bf35295cd6b52b928f8ff_226_0.png)

Mike

# Eager：通过演示编程重复性任务

Allen Cypher

### 简介

当今个人电脑的一个重大问题是，用户必须手动执行许多重复性任务。如果我的部门决定每周一开会，我就得逐周查看日历，并将会议粘贴到每个周一。如果我决定重新格式化参考文献，使用双引号而不是*斜体*，我就得逐条手动更改。虽然计算机应该擅长执行重复性任务，但大多数用户无法利用这一能力，因为他们不会编程。

通过演示编程是一种可能解决此问题的技术。由于定义上，重复性任务中的大多数步骤与上一次重复相同，因此计算机程序应该能够通过记录步骤并重播它们来自动化该任务。

图 1. 在此示例中，用户制作一堆消息的主题列表。用户选择 (a) 并复制第一条消息的主题，转到列表，输入 "1." 并粘贴主题 (b)。然后用户导航到第二条消息 (c)，选择 (d) 并复制其主题，转到列表，输入 "2."，并粘贴第二个主题 (e)。在用户导航到第三条消息后，Eager 图标出现 (f)，表明 Eager 已检测到用户操作中的模式。Eager 不会立即开始执行操作；相反，它使用绿色高亮来“预期”用户接下来将要做什么。在 (f) 中，Eager 预期用户将选择第三条消息的主题，这是正确的。用户选择并复制第三个主题，转到列表，Eager 预期用户将输入 "3." (g)。在用户执行此操作后，Eager 预期用户将粘贴 (h)。用户执行粘贴，然后导航到第四条消息，这在 (i) 中被预期。此时，用户确信 Eager 能够正确执行任务，因此单击 Eager 图标 (j)。出现一个对话框，用户选择选项“完成任务” (k)。Eager 编写并执行一个程序，为用户完成任务，并自动终止 (l)。

![](img/51caaf34f55bf35295cd6b52b928f8ff_228_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_228_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_228_2.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_228_3.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_228_4.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_228_5.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_229_0.png)

- c) 转到下一条消息

![](img/51caaf34f55bf35295cd6b52b928f8ff_229_1.png)

- d) 复制第二个主题

![](img/51caaf34f55bf35295cd6b52b928f8ff_229_2.png)

- e) 预期输入 "3."

![](img/51caaf34f55bf35295cd6b52b928f8ff_229_3.png)

- f) 预期粘贴

![](img/51caaf34f55bf35295cd6b52b928f8ff_229_4.png)

- g) 完成任务

![](img/51caaf34f55bf35295cd6b52b928f8ff_229_5.png)

- h) Eager 完成

### Eager 的作用

Eager 为通过演示编程中的迭代问题提供了解决方案——即通过演示指定循环的问题。Eager 始终运行，不断查找用户执行的操作中的重复项。当它检测到迭代模式时，“Eager”图标会在屏幕上弹出。随着用户继续执行任务，Eager 通过将菜单项、按钮和文本选择变为绿色来预期每个下一个操作。当 Eager 正确时，用户的预期选择将在被选中之前以绿色高亮显示。当 Eager 不正确时，用户的选择将与高亮显示的项目不匹配，Eager 将使用实际选择来修订其程序。一旦用户确信 Eager 知道如何正确执行任务，他或她就会单击 Eager 图标，Eager 将编写并执行一个自动完成任务的程序。图 1 举例说明了 Eager 协助用户执行重复性任务。

### 用户交互

### 最小干扰

Eager 与大多数其他通过演示编程系统在与用户交互方面有所不同。一个重要的设计目标是尽可能少地干扰用户的活动。因此，Eager 的编写方式是永远不会向用户请求信息；唯一的信息来自记录用户正在进行的操作。特别是，用户不会标记示例的开始，也从不显式确认或拒绝假设——执行与预期相匹配的操作是隐式确认；执行任何其他操作是隐式拒绝。

### 表示

另一个重要的设计决定是，以用户执行这些操作所使用的同一种模式来表示操作。Macintosh 具有直接操作界面，因此 Eager 通过高亮显示对象、菜单项和文本选择来表示操作，而不是显示文本描述，例如“复制位于 20,120 的按钮”。

### 泛化

所有 PBD 系统的一个重要设计决定涉及如何将泛化呈现给用户。泛化通常代表难以解释的抽象概念。在 Eager 中，泛化通过实例化传达给用户。例如，如果用户选择按钮 1 然后选择按钮 2，Eager 会做出泛化：选择按钮 i，其中 i = 1, 2, 3, ...，并在下一次迭代中将其实例化为选择按钮 3。希望是，用户能够通过这个特定实例识别出 Eager 已检测到其操作中的模式，并且这个特定实例对他们来说比“选择按钮 i”这样的抽象描述更容易理解。

### 验证程序

当我使用标准宏工具来记录和回放一系列操作时，我有时会发现宏无法按预期执行，我无法自动化我的任务。因此，当我不确定其成功时，有时甚至不会尝试创建宏。Eager 将此类故障降至最低，因为只有在能够自动化先前步骤时，Eager 图标才会出现在屏幕上。由于 Eager 创建的泛化可能不是用户所期望的，用户可以通过观察其预期来检查 Eager 程序的正确性。这样，验证与继续手动执行任务同时进行，不会浪费任何精力。

Eager 最初在 microExplorer 上使用 LISP 编写。随后移植到 Macintosh Common Lisp。当前实现使用 C++ 编写，并在 Macintosh 计算机上作为后台应用程序运行。它通过 AppleEvents 接收其他应用程序中高级用户事件的信息。HyperCard 应用程序已被修改，以向 Eager 发送关于所有用户操作的详细信息。Resolve 电子表格应用程序也被修改，以发送用户操作——以展示将 Eager 与各种应用程序连接的可行性——但此修改远不如 HyperCard 的修改完整。

### Eager 的工作原理

### 模式匹配

每当应用程序报告新事件时，Eager 都会在历史记录中搜索以前的事件，以找到一个相似的事件。“相似”意味着 1) 命令类型相同（例如，它们都是“复制文本”命令），并且 2) 命令作用的对象符合某种规律模式（例如，星期二和星期三；按钮 #6 和按钮 #7；按钮 #6 和按钮 #6：堆栈“Rolodex”中卡 2 的字段“Address”第 4 行的最后一个单词，与堆栈“Rolodex”中卡 3 的字段“Address”第 4 行的最后一个单词）。

对于整数，Eager 搜索常数、连续整数、线性序列以及在给定容差内的线性序列（例如，50, 72, 91, ... 被识别为序列 20*i + 30，容差为 ±2）。HyperCard 传递给 Eager 的一些数字包括：卡号、按钮的屏幕坐标、文本选择的行号，以及卡名中的文本和数字。

对于文本数据，Eager 将文本解析为连续字母字符、数字、分隔符和空格的子字符串。它搜索常数、字母或数字顺序、大小写和间距的变化，以及已知序列，如星期几和罗马数字。HyperCard 传递给 Eager 的一些文本项目包括：文本选择、路径名，以及卡、按钮和字段的名称。如果用户选择了一些文本并将其替换，Eager 不仅会在新文本和旧文本之间查找模式，还会在当前迭代的新文本与以前迭代的新文本之间查找模式。

### 循环检测

当找到两个相似事件时，Eager 假设第二个事件标志着循环中第二次迭代的开始。在此之前、直到第一个相似事件的所有事件，都被视为构成循环中的第一次迭代。Eager 现在监控每个新传入事件，以查看它是否与第一次迭代中的相应事件“相似”。如果每对事件都能找到模式，Eager 就会得出结论，认为已检测到迭代循环，并且 Eager 图标会在屏幕上弹出。基于从这两次迭代中形成的泛化，Eager 实例化模式中的下一步，并指示应用程序将相应项目高亮显示为绿色。

在图 1 所示的示例中，前两个相似事件是：复制堆栈“Cali:Eager Demo:Mail Messages”中卡 2 的背景字段 1 第 1 行的第 2 到第 3 个单词（“Trial info”），以及复制堆栈“Cali:Eager Demo:Mail Messages”中卡 3 的背景字段 1 第 1 行的第 2 到第 5 个单词（“Some more good ideas”）。HyperCard 向 Eager 发送大量辅助上下文信息。例如，随上述事件发送的信息包括：卡 2 第 1 行有 3 个单词，卡 3 第 1 行有 5 个单词，Eager 利用这些信息来识别选择是从第 1 行的第 2 个单词到最后一个单词。





当用户单击 Eager 图标时，系统会用脚本语言编写一个程序并将其发送去执行。

Eager 系统能够检测应用程序中的模式，因为它处理的是高级事件，并且因为它了解其监控的应用程序的结构。例如，它不是接收到鼠标单击发生在位置 (28,142) 这样的低级信息，而是接收到单击发生在名为 "Phone" 的按钮上这样的高级信息。作为领域知识的示例，Eager 拥有关于 HyperCard 对象的知识库，其中包括堆栈中存在最后一张卡片这一事实，因此 Eager 可以推断出复制 Card 1、Card 2、... 的循环应在该堆栈的最后一张卡片被复制时终止。领域知识的另一个示例是，名为 "button-location-X" 的数字属于屏幕坐标类型，因此 Eager 使用一种相似性测试，该测试能识别容差为 4 像素以内的线性数字序列，以允许用户在屏幕上定位对象时存在不精确的情况。

Eager 为应用程序开发者指定了一种格式，用于提供其命令和对象的信息。对于每个对象，开发者可以指定用于相似性测试的测试。例如，HyperCard 卡片的相似性测试是 (OR cardNumber cardName cardID)。因此，如果 Eager 正在测试两个 Cut Card 命令是否符合迭代模式，它首先会在卡片编号中寻找模式。由于 cardNumber 被开发者指定为整数，因此使用上述针对整数的默认测试。如果开发者希望 cardNames 的优先级高于 cardNumbers，则应改为指定 (OR cardName cardNumber cardID)。

对于任何命令，开发者可以指定它取代的其他命令。当用户执行一个命令时，如果当前命令取代了之前的命令，Eager 会从历史记录中删除之前的命令。例如，在 HyperCard 中，所有导航命令和所有选择命令都取代任何先前的选择命令。因此，例如，如果用户选择了一段文本，然后又选择了另一段文本，则第一次选择会从历史记录中删除。

开发者还可以指定“链接”在一起的命令。例如，在 HyperCard 堆栈中移动到特定卡片有许多等效的方式。有命令可以移动到堆栈中的下一张、上一张、第一张和最后一张卡片，跳回上次访问的卡片，以及从最近 25 张卡片的微型显示中进行选择。为了检测用户每次导航方式不完全相同的模式，开发者指定所有这些导航命令都链接在一起。结果，Eager 会匹配任何导航序列，这些序列在其最终目的地或移动的卡片相对数量上存在模式。

值得注意的是，Apple 的 AppleEvent 架构允许记录器在应用程序执行用户操作之前和之后查询应用程序。此功能专门包含在架构中，以满足像 Eager 这样的“智能”记录器的需求。例如，如果应用程序的 Set Name 命令不包含重要的上下文信息（例如对象的先前名称），则记录器可以在用户请求名称更改和应用程序实际执行更改之间查询应用程序以获取此信息。

## 用户操作作为中级事件

用户操作与高级事件之间并不总是存在精确的对应关系——执行单个高级事件可能涉及多个用户操作。例如，高级事件“将卡片按钮 5 的样式设置为透明”由用户执行为五个操作的序列：从菜单中选择“按钮工具”，通过单击选择按钮 5，从菜单中选择“按钮信息...”，在出现的对话框中选择“透明”样式，并在对话框中单击“确定”按钮。

Eager 在查找模式时使用高级事件，在显示预期反馈时使用用户操作。Larry Tesler 创造了“中级事件”这一术语来指代用户操作。David Kosbie 关于聚合事件的章节（第 22 章）更详细地讨论了此事。

## 用户研究

为了了解初次用户对 Eager 的反应，给七名受试者布置了三项重复任务。受试者没有获得任何关于 Eager 的信息——他们只是被要求执行这三项任务。

研究表明，初次用户通常能够理解 Eager 在做什么，并能在没有指导的情况下弄清楚如何使用它。三名受试者在 Eager 图标出现在屏幕上时立即单击了它。三名受试者注意到了图标，手动执行了几个步骤，然后单击了图标。这些受试者的口头协议表明，他们能够弄清楚预期高亮显示指示了他们接下来要做什么：“……表示我一直在使用它 [最近命令]，这可能是我接下来要做的事”；“这几乎就像它在猜测我想做什么。现在我明白了”。一名受试者手动完成了所有任务，从未单击过图标。

当受试者能够在 HyperCard 中正确执行任务时（21 项任务中有 17 项），Eager 能够检测其操作中的模式，尽管不同的受试者选择了不同的执行策略，并且一些受试者在每次迭代中执行任务的方式略有不同。例如，一名受试者最初使用“下一张”按钮到达堆栈末尾，并在后续迭代中切换到使用“最后”命令。此外，一些受试者犯了并纠正了小错误，例如导航超过了所需的卡片然后退回。

该研究还指出了用户界面中的重大缺陷。最显著的发现是，当 Eager 接管时，所有受试者都不愿意放弃控制权。做出了两项更改：Eager 现在会保存它将要修改的任何堆栈的副本，以便用户可以从错误的自动化中恢复，并添加了逐步模式，在该模式下，Eager 在每个操作前暂停以等待用户确认。

有些情况下 Eager 出现得太早，因为它检测到了简单但无关紧要的模式。现在推迟图标的出现，直到完成两次完整迭代后才出现，对于极其简单的模式，它会等待三次迭代。

一些受试者没有意识到弹出在屏幕上的角色与正在以绿色高亮显示的项目有关。为了解决这个问题，图标现在也以绿色显示。

该程序的原始图标显示了一个坐在椅子上的男人。当他正确预测一次迭代时，他会开始鼓掌。一些受试者对这个角色表示困惑，因为他们看不出这个形象与自动化重复任务有什么关系。因此，图标被更改为不那么生动的猫的图像——当它接管时，猫被显示为用爪子移动鼠标。

一些受试者在图标首次出现时没有注意到它，特别是当它出现在丰富的背景上时。现在猫图标在首次出现时会有动画。

## 局限性

使用预期向用户传达抽象程序的一个局限性是，预期无法传达程序的终止条件。一个期望 PBD 系统删除当前文件夹中所有文档的用户，会震惊地发现它正在愉快地删除磁盘上的所有文档！目前，Eager 很保守，在到达 PartOf 层次结构中第一个结构的末尾时终止。询问用户是否将迭代继续到层次结构的下一级是合理的。

Eager 目前不处理条件语句、嵌套循环、分散在一段时间内的重复（例如，每次开始新信件时插入日期），或包含某些必须留给用户完成的步骤的任务。这些限制有助于约束程序必须检测的模式类型。如果 Eager 的搜索未能检测出传入事件与上一次迭代中相应事件之间的匹配，它会假设没有重复任务。事实上，正确的解释可能是程序中存在条件分支，或者存在必须留给用户的晦涩模式（例如，删除不再是朋友的人的名字）。允许这些可能性将大大增加泛化中的歧义性和模式匹配的复杂性。Eager 的成功部分归因于它只尝试自动化有限但有用的任务范围。尽管其能力有限，但它确实处理了 HyperCard 中几乎所有命令，而与之前所有仅在有限实验领域工作的 PBD 系统不同。

## 相关工作

各种“宏”程序，例如 Apple Macintosh 上的 Tempo 和 QuicKeys2，在自动化简单任务方面很有效。但是，它们的局限性在于：
- 它们只记录低级事件
- 它们无法泛化

例如，如果用户单击 MacWrite 图标，宏程序只会记录在屏幕上该特定位置单击的低级事件。如果移动了 MacWrite 图标，宏将不再正确工作。宏程序无法泛化的情况在用户在“Dear William”中选择“William”以及在“Dear Mrs. Julie”中选择“Mrs. Julie Kincaid”时得到说明。




"Kincaid"，宏程序无法在"Dear Ms. Atkins"中选择"Ms. Atkins"，因为它无法对"Dear"之后的所有单词进行概括。

通过对高级事件进行概括，演示式编程（PBD）系统超越了宏程序。这使它们能够自动化更复杂的任务。与Eager最相关的工作是David Maulsby的Metamouse（参见第7章），这是一个针对简单绘图应用程序的PBD系统。与Eager一样，Metamouse观察用户操作并编写一个概括这些操作的程序。Metamouse比Eager更强大，因为它能推断条件语句，但也更受限，因为用户必须明确指示录制开始，必须回答关于如何正确概括各个步骤的问题，并且必须批准或拒绝每个系统操作。

Eager还与Brad Myers在第6章中描述的Peridot相关。Peridot是一个用于构建用户交互设备（如菜单和滚动条）的PBD系统。在用户将列表的前几个项目放入菜单后，Peridot能够推断整个列表都应构成菜单。与Metamouse一样，Peridot要求用户确认其做出的每个推断。Peridot对我具有启发性，展示了PBD作为面向最终用户的实用工具的潜力。

预测计算器（第3章）与Eager相似，因为它会持续监控用户的操作。Barbara Staudt Lerner的Lantern [Lerner 89]自动定制系统与Eager相似，都关注尽量减少用户交互。Lantern采用了一种激进的方法，即在未经用户同意的情况下执行定制。如果检测到用户撤销其效果，它会放弃该定制。

## 未来方向

将进一步进行用户研究，以确定第一次用户研究所促使的更改是否确实成功纠正了各种问题。

第一次用户研究调查了用户首次使用Eager的体验。为了补充这些数据，将进行一项实地研究，以了解更多关于Eager常规、熟练使用的情况。最重要的是，该研究将调查用户执行Eager可以自动化的任务的频率。该研究还将调查Eager的自动化操作与用户意图不一致的频率，以及用户在这种情况下的反应。实地研究还应有助于确定Eager的熟练用户是否有当前用户界面未解决的需求。最后，值得注意的是，第一次用户研究中的三名受试者在Eager图标出现后立即点击了它，而没有遵循预期高亮显示。实地研究将能够确定一些用户在广泛使用Eager后是否仍未意识到高亮显示功能，以及一些用户是否在未先验证其预期操作的情况下仍持续调用Eager。

将Eager的交互风格应用于智能帮助是可能的。如果Eager检测到它知道快捷方式的一组命令序列，它可以引导用户完成更短的流程。如果它检测到典型常见错误的活动模式，它可以引导用户完成正确的流程。无论哪种情况，用户都会看到一般原理应用于他们特定的情况——Eager将执行实例化，他们不需要为抽象的文本描述或不熟悉领域的示例而苦思冥想。

## 摘要

Eager表明，演示式编程可以实际应用于当前程序。它为通过演示指定迭代的问题提供了解决方案。

预期技术对于实现Eager的用户交互设计目标非常重要。通过在选择项目之前将其变为绿色，预期是不显眼的，它以用户使用的模式表示操作，并且以具体方式呈现概括。

一项用户研究表明，初次用户能够在无需指导的情况下使用Eager。

## 致谢

我要感谢Shifteh Karimi进行了用户研究，Ruben Kleiman提供了MacFrames框架系统和ipc，Donn Denman进行了汇编语言编程，Yin Yin Wong设计了Eager图标，Bryan Griffin负责移植到C++，以及Steve Weyer、Harvey Lehtman、David Nagel和Larry Tesler对我的工作的支持。

## Eager

应用领域：与应用程序无关，当前应用于HyperCard

领域内的任务：重复性任务

目标用户：非程序员

## 用途与用户

用户如何创建、执行和修改程序？

程序通过简单执行重复性任务来创建。

程序通过执行Eager未高亮显示的操作来修改。

## 用户交互

关于功能和推断的反馈：

Eager使用预期高亮显示来向用户展示它是如何进行概括的。

## 推断

推断：

Eager不断将每个新事件与事件历史进行比较。如果命令具有相同的动词且每个参数都遵循某种模式，则将其匹配。典型模式包括一周中的天数和整数的线性序列。

示例类型：Eager基于多个示例进行概括

程序构造：变量。迭代：集合迭代、带计数器的迭代和直到满足条件的迭代。例如，如果一个循环在一列中创建按钮，当到达卡片底部时循环将终止。无嵌套循环。无条件语句。

## 知识

信息类型和来源：

可由开发人员扩展的模式知识库。例如，整数的线性序列以及像一周中的天数这样的常见字符串序列。

用于匹配命令参数时测试特征的应用程序知识库。例如，HyperCard的Cards按名称、数字或ID进行匹配。

## 实现

机器、语言、大小、日期：Macintosh。在microExplorer上有6000行LISP代码，移植到Macintosh Common Lisp，然后移植到15000行C++代码。描述HyperCard命令的知识库长800行。对HyperCard进行修改以使其可录制并实现预期高亮显示的代码为5000行Pascal。1990年。

# Garnet

![](img/51caaf34f55bf35295cd6b52b928f8ff_240_0.png)

## Garnet：
演示式技术的应用

Brad A. Myers

## 介绍

Garnet是一个用于X/11的全面Lisp用户界面开发环境（Display Postscript和Macintosh版本正在开发中）。它有助于创建图形化、高度交互的直接操作用户界面。Garnet包含许多高级工具，包括Gilt界面构建器[Myers 91d]、Lapidary交互式设计工具[Myers 98b]、C32电子表格系统[Myers 91a]、Jade对话框系统[Vander Zanden 90]以及更多即将推出的工具。Garnet还包含一个完整的工具包，该工具包使用约束[Vander Zanden 91a]、原型-实例对象模型和一种新的输入处理模型[Myers 90c]。该工具包还包含两个完整的小部件集，其中一个具有Motif外观和感觉。

使用Garnet创建的典型应用程序包括：类似于Macintosh MacDraw的绘图程序、专家系统和其他AI应用程序的用户界面、方框和箭头图编辑器、图形化编程语言、游戏用户界面、模拟和进程监控程序、用户界面构建工具、CAD/CAM程序等。Garnet属于公共领域，可免费获得。截至1992年秋季，全球已有超过30个项目定期使用该系统。您可以通过匿名FTP从a.gp.cs.cmu.edu获取Garnet。切换到目录/usr/garnet/garnet/并检索README文件以获取说明。或者您可以发送电子邮件至garnet@cs.cmu.edu。Garnet代表Generating an Amalgam of Realtime, Novel Editors and Toolkits。

Garnet项目的重要目标之一是允许在不使用常规编程的情况下创建用户界面的_所有_方面。特别是，我们希望允许用户_绘制_示例图片以展示用户界面的外观，然后_演示_用户界面将如何响应最终用户的输入。因此，演示式技术在Garnet中被广泛使用，主要用于各种高级工具。本章讨论了其中一些技术。关于Garnet的其他文章讨论了总体设计[Myers 90d]、组件、编程风格[Myers 92a][Myers 92e]，并且有一份完整的参考手册[Myers 92b]。

Lapidary用户界面工具允许以图形方式指定程序的图形方面[Myers 89b][Vander Zanden 91b]。“Lapidary”是指切割、抛光和雕刻宝石的工匠，在这里是Lisp-Based Assistant for Prototyping Interface Designs Allowing Remarkable Yield的缩写。此外，这些对象在运行时的行为可以使用对话框和演示来指定。特别是，Lapidary允许设计师绘制应用程序特定的图形对象图片，这些对象将在运行时由应用程序创建和维护。这包括最终用户将操作的图形实体（例如图片的组件）、显示哪些对象被选中的反馈（例如对象周围的小方框）以及动态反馈对象（例如细线方框以显示对象正在被拖动的位置）。Lapidary是Peridot（第6章）的直接后代，并扩展了Peridot的许多想法。




![](img/51caaf34f55bf35295cd6b52b928f8ff_243_0.png)

此外，与 Peridot 类似，Lapidary 支持构建和使用“小部件”（有时称为交互技术或小工具），例如菜单、滚动条、按钮和图标。因此，Lapidary 支持使用预定义的小部件库，并定义具有独特“外观和感觉”的新库。所有这些对象的运行时行为都可以以简单直接的方式使用约束和对输入设备交互响应的抽象描述来指定。Lapidary 从特定示例图片进行推广，以允许通过演示来指定图形和行为。

图 1. Lapidary 的工作区窗口 (b)，其中正在创建图形编辑器的一个节点，同时还有标准命令 (a)、对象菜单 (c) 和用于设置矩形约束的对话框 (d)。

使用 Lapidary 可以以多种不同的方式创建图形对象。如图 1 所示，标准菜单提供了常规的图形原语范围，因此可以从头开始创建对象。

## 约束

约束是 Lapidary 的一个核心特性，使其适合创建运行时应用程序图形。约束允许设计师指定图形对象与场景中其他对象之间的关系，并由系统在运行时维护该关系。如果约束是标准集合之一，则可以使用 Lapidary 菜单轻松指定（参见图 1-d）。这些菜单支持将对象在其边缘或中间连接，并带有可选偏移量。对象的大小也可以相互关联。有不同的窗口显示线条和其他一些对象的约束。使用 Peridot 的经验表明，这些简单类型的约束构成了典型用户界面所需约束的绝大部分。

有时，设计师希望使用无法通过这些简单选项创建的关系。在这种情况下，将选择“自定义”选项，并允许设计师键入任意 Common Lisp 表达式来指定约束，使用 C32 系统（下文将讨论）。

与 Peridot 不同，Lapidary 目前不尝试推断图形约束。相反，必须全部使用对话框显式指定。使用 Lapidary，我们希望专注于创建一个实用工具，以扩展可生成的界面范围，并且认为 Peridot 中的约束推断对于第一个版本来说风险太大。未来的 Garnet 工具将重新审视此问题。

为了使图形对象在运行时有用，特定约束必须推广到在运行时对象上工作，而不是在编辑器中使用的特定示例对象上。例如，在图 1 中，节点上的标签应随节点复制而变化，但仍保持居中。因此，约束需要推广到通过变量间接引用对象，而不是使用特定对象名称。为此，对对象的引用被替换为计算所需对象并将其存储在特定插槽中的表达式。约束系统随后会自动确保，每当插槽设置为不同对象时，约束都会发生变化。

重要的是要强调，Lapidary 会自动进行这些转换。用户界面设计师永远看不到任何代码。即使设计师通过键入 Lisp 代码创建了自定义约束，表达式中的引用也可以指向示例对象（通过用鼠标指向它们来选择），系统将在适当的地方将这些引用转换为通用变量。

Lapidary 从示例进行推广的另一种方式是在运行时自动复制对象。例如，为了在绘图编辑器中显示选择，设计师可能会在示例对象周围绘制一组选择手柄。但是，在运行时，可能有多个对象可供选择，因此 Lapidary 会在必要时在运行时复制选择手柄。

## 交互行为

虽然对用户界面的图形外观进行原型设计很有用，但如果还能轻松指定交互行为，则更有用。因此，Lapidary 提供了此功能。为了编辑对象的行为或向新对象添加行为，我们将多种交互行为封装为“交互器”对象 [Myers 90c]，每个对象都有自己的对话框来指定属性。例如，要更改操作菜单的鼠标按钮，只需更改对话框中指示的按钮即可。

通常，会有一个特定对象作为操作的反馈。例如，反向视频矩形可能会在菜单项上移动，以显示当前选择是哪个。在其他情况下，对象本身应更改以充当反馈。例如，菜单中当前选定的项可能会以斜体显示。另一种用途是让按钮移动以覆盖其阴影（因此看起来更“3-D”），如 Motif 和 Garnet 的外观和感觉中所示。在这种情况下，可以通过演示来显示所需更改。要通过演示指定更改，首先设计师选择将更改的对象，然后单击对话框中的一个按钮。将记住所选对象的完整当前状态。接下来，设计师以所需方式编辑对象，例如将字符串设为斜体。然后，单击另一个按钮，Lapidary 将创建一个约束，该约束将根据对象是否被选中在两个值之间进行选择。可以更改所需数量的属性，并将为所有属性创建正确的约束。

## 摘要

通过使用演示技术，Lapidary 能够让设计师交互式地创建比任何其他工具都多得多的用户界面。特别是，可以创建新的小部件和应用程序特定对象。演示技术至关重要，因为这些对象都是参数化的，并且将在运行时动态更改，因此只能绘制示例，而不是将要使用的实际对象。这些示例被推广为命名原型，应用程序随后可以在运行时对其实例化。

当 Lapidary 中的图标菜单不足以指定所需约束时，Garnet 提供 C32 电子表格程序来帮助输入更复杂的约束 [Myers 91a]。C32 也可以独立使用。它显示并允许用户编辑任何类型的对象和约束，无论它们是如何创建的：通过手动编码、使用 Lapidary 或使用 C32。C32 代表 CMU's Clever and Compelling Contribution to Computer Science in Common Lisp，它是可定制的，并以代码的完整覆盖为特征，包含丰富的创造性结构，因为它可以清晰、具体地构建复杂、正确的约束，并使用不断计算、不断变化并消除混乱的单元格列来传达这些约束。

图 2 显示了 C32 的一个典型实例。每个列包含一个单独的对象。行用插槽名称标记，例如 :left、:top、:width、:height、:visible 等。由于不同对象可以有不同的插槽，插槽名称在每个列中重复。例如，线条有端点的插槽 (:x1、:y1、:x2、:y2)，但矩形没有。此外，每个对象的显示可以单独滚动，因此每个对象都有自己的滚动条。这使得电子表格看起来有点像 Smalltalk 中的多窗格浏览器。

| 面板 1 | | 面板 2 | | 面板 3 | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| C32 : R | | C32 : LINE1 | | C32 : | |
| :Left | 10 | :X1 | 20 | :Str | |
| :Top | 10 | :Y1 | 40 | :Font | |
| :Width | 20 | :X2 | 100 | :Left | |
| :Height | 20 | :Y2 | 10 | :Top | |
| :Visible | F | :Left | F | :Width | |
| :Line-Style | OPAL:DEFAULT-LT- | :Top | 10 | :Height | |
| :Filling-Style | NIL | :Width | 81 | :Visible | |
| :Draw-Function | :COPY | :Height | 91 | :Line-Style | |
| :Window | C32 :W | :Visible | F | :Filling-Style | |
| :Parent | C32 :DEMO-AGG | :Line-Style | OPAL:BLUE-LINE | :Active | |
| :Isa | OPAL:RECTANGLE ... | :Filling-Style | NIL | :Draw-Function | |
| | | :Draw-Function | :COPY | :Window | |

![](img/51caaf34f55bf35295cd6b52b928f8ff_247_0.png)

图 2. (a) C32 正在查看三个对象 (b)。可以使用滚动条查看更多插槽或列。更改窗口大小将更改显示的插槽和对象数量（行数和列数）。如果字段值太长，则会被截断，但可以使用编辑命令滚动。“F”图标表示插槽值由公式计算得出。所有继承的插槽都以斜体显示，并标记有“I”图标。当公式被继承时，值以常规字体显示，因为它通常与原型不同。继承图标也显示在公式图标旁边，而不是值旁边。

电子表格单元格显示插槽的当前值。如果值发生更改，显示将立即更新。如果用户编辑电子表格单元格中的值，则对象的插槽将被更新。图 2 中某些插槽旁的“F”图标表示插槽值是从公式计算得出的。在图标上按下鼠标会导致约束表达式在另一个窗口中出现。表达式本身可以通过键入或其他技术进行编辑。

## 使用推理

有时，仅为了生成对对象的引用而将对象读入电子表格列并不方便。因此，一个命令会将 Garnet 窗口中任何对象的引用放入当前公式中。但是，选择图形对象并不指定应引用对象的哪个*插槽*。在一种模式下，用户必须直接键入此内容或从菜单中选择一个插槽。但是，另一种模式使用启发式方法，通过查看正在填充的插槽以及在所选对象中按下鼠标的位置，从示例中猜测插槽。例如，如果插槽是 `:left`，并且鼠标在对象的右侧按下，则引用将指向对象的右侧。对于 `:width` 插槽，



然而，同样的过程会生成对对象宽度的引用。与Peridot不同，C32不会尝试确认任何推断，而是简单地将文本插入公式中。如果猜测不正确，用户可以轻松删除文本并输入更正。

一旦创建了复杂的公式，通常需要为不同的槽或不同的对象使用略有不同的形式。例如，假设用户已构建一个约束，使对象相对于另外两个对象水平居中。现在，假设程序员还希望对象垂直居中。公式可以复制到:top槽，但所有槽引用都需要更改（:left到:top和:width到:height）。因此，当复制公式时，C32会尝试猜测是否应更改某些槽名称。这使用基于源槽和目标槽的槽名称的几条简单规则。目前，这些规则已硬编码到代码中。如果看起来应更改槽名称，系统会通过对话框询问用户，如果答案是OK，则公式会自动修改。由于这是比前一节讨论的推断槽更根本的更改，因此要求确认似乎是明智的。

## 自动泛化

另一种可能性是，公式中的引用应泛化为变量。因此，C32提供一个命令，将整个公式转换为以对象和/或槽作为参数的函数。用户可以为函数和变量选择名称。C32会泛化对象、槽或两者。

C32中的智能复制和泛化帮助用户通过示例生成正确的约束。如果没有这些辅助功能，在复制公式时忘记更改一个或多个引用是很常见的。泛化还可以帮助程序员通过促进现有公式的重用来减少代码大小。

Gilt是一个界面构建器，允许通过从调色板中选择小部件并使用鼠标将其放入窗口来交互式创建对话框和其他窗口[Myers 91d]。Gilt与许多其他界面构建器类似，包括NeXT Interface Builder、适用于Macintosh的SmethersBarnes的Prototyper等。Gilt代表Garnet界面布局工具。

示例技术已在两个地方添加到Gilt中：从示例推断图形样式，以及推断数据和依赖项的转换，以尽量减少回调过程的数量。

## Gilt中的图形样式

在大多数工具包中，小部件具有设计器可以设置的许多属性，例如颜色、字体、标签字符串、方向、大小、范围的最小值和最大值等。例如，Motif小部件集中的许多小部件都有近50个可设置的不同属性。大多数界面构建器（包括Gilt）提供“属性表”，允许设计器指定所需值。然而，查找并设置所有适当的属性可能非常困难且耗时。为了显示问题的规模，许多应用程序包含超过2000个小部件，每个小部件的属性都必须以一致的方式设置。一项研究表明，实现界面一致性是一个经常被引用的问题[Myers 92c]。

界面设计师的另一个问题是在窗口中布局小部件。当设计器使用鼠标放置小部件时，它们往往不均匀且看起来凌乱。因此，大多数构建器提供网格和对齐命令。然而，这些可能使用笨拙，并且不能确保不同的对话框具有一致的对齐（例如，标题始终位于窗口顶部居中）。

为了帮助解决这些问题，Gilt将图形制表位和图形样式的概念引入界面构建器，这些概念在[Hashimoto 92]中有更完整的描述。这些基于Microsoft Word等文本编辑器中的样式和制表位。“图形制表位”只是图形窗口中对象可以对齐的水平或垂直位置。“图形样式”是一组命名的属性，可以应用于小部件。设计器可以编辑小部件使其具有所需属性，选择它，然后基于它定义一个命名样式。属性的值和小部件的位置将与该样式名称关联。然后可以将样式应用于其他小部件。

此外，Gilt会尝试自动猜测何时应用样式，因此设计器不必这样做。通过猜测适当的属性和布局，Gilt使用户界面设计过程显著加快，因为用户可以快速且不精确地放置小部件，系统会自动将其整齐化。由于推断是基于用户定义的样式，而不是基于像早期系统Peridot和Druid[Singh 90]那样的全局默认规则，因此推断的属性和位置更有可能是正确的。

Gilt中的这些功能被归类为“示例式”，因为用户在特定小部件上通过示例定义样式，但样式会自动泛化，以便它可以适用于一组小部件类型中的任何一种。

图形样式包括一组小部件属性，以及可选的位置信息。要创建新样式，设计器使用常规属性表将小部件修改为所需外观，选择该小部件，然后发出“定义样式”命令。设计器随后必须在将出现的样式编辑窗口中键入样式名称。Gilt将小部件的当前属性与该小部件的默认值进行比较，并复制所有不同的属性。样式也可以包含位置信息。例如，设计器可能指定具有Main-Title-Style的对象应使用大号粗体字体，并位于窗口顶部居中。样式的位置信息可以相对于图形制表位停止点，也可以相对于先前创建的对象。

## 推断样式

虽然上述样式机制已经非常有用，但Gilt更进一步，尝试自动确定何时特定样式适用。样式控制窗口（图3）提供三个选项：不推断样式、在推断样式时立即应用，或提示优先模式（设计器会被询问是否应应用样式，如Peridot和Druid[Singh 90]）。如果系统通常能推断出正确的样式，则立即模式将是最高效的。

![](img/51caaf34f55bf35295cd6b52b928f8ff_251_0.png)

启用推断时，Gilt会在创建或移动小部件时尝试推断新样式。算法会查找影响与小部件相同类型的样式，如果样式具有位置组件，则检查小部件与样式位置的匹配程度。样式关联的类型包括字符串、按钮对象（包括单选按钮和复选框）、数值滑块（包括滑块和滚动条）、文本输入字段等。将创建一个所有匹配样式的列表，按从最可能到最不可能的顺序排序。

图3. 主样式控制窗口。这允许将样式读取和写入文件，并打开和关闭样式猜测。此外，所选对象的样式始终在窗口底部显示。

任何推断系统有时都会猜错。因此，提供适当的反馈非常重要，以便用户确信自己处于控制之中并知道Gilt在做什么。在立即模式下，样式列表中的第一个样式会立即应用于图形，样式名称会显示在样式控制窗口底部（图3）。小部件还会跳转到推断的位置并更改外观。如果推断的样式不正确，设计器可以点击“再试一次”按钮，这将删除猜测的样式，而是应用排序列表中的下一个样式。这可以重复，直到列表中没有更多样式为止。也可以点击“撤销”按钮以删除猜测的样式，并将小部件返回到其原始位置和属性。在提示优先模式下，所有推断样式的排序列表会在一个窗口中显示，并选中最可能的样式。如有必要，设计器可以选择不同的样式，然后点击“确定”或“取消”。定义样式时，它会立即成为推断的候选项。当多个小部件都将使用相同的样式时，这非常有用。





## Editing styles

当样式应用于小部件时，无论是显式应用还是推断应用，Gilt 都会设置适当的指针和回指针，以便如果样式被编辑，所有使用该样式的小部件都会立即更新。

样式可以通过两种方式编辑。可以显示一个属性表，显示样式属性的当前值，并且可以直接编辑。这个属性表与标准小部件的属性表格式相同。与样式关联的位置可以使用相应的对话框进行编辑。

或者，设计器可以以与创建样式相同的方式编辑样式：通过操作示例小部件。每当编辑一个已经定义为特定样式的小部件时，Gilt 会弹出一个对话框，询问编辑是否应该更改样式本身。其他替代方案是使小部件不再属于该样式，或者取消更改并将对象恢复到尝试编辑之前的外观。

将来，我们计划添加对象使用特定样式并带有例外的功能，但这是一个复杂的问题 [Johnson 88]。一些问题是是否复制属性或保留到原始样式的链接，当样式继承的样式被更改时对样式做什么，以及是将继承链接保存在样式文件中，还是将所有样式信息写入每个文件。

## Minimizing call-back procedures in Gilt

当今的常规工具包要求程序员将回调过程附加到界面中的大多数按钮、滚动条、菜单项和其他小部件上。当用户操作小部件时，系统会调用这些过程以通知应用程序用户的操作。不幸的是，实际界面包含数百或数千个小部件，因此有许多回调过程，其中大多数执行琐碎的任务，导致维护噩梦。Gilt 允许消除其中大多数过程 [Myers 91d]。用户界面设计师可以通过演示指定许多所需的操作和小部件之间的连接，因此仅在最重要的应用程序操作中才需要回调。此外，剩余的回调与小部件完全隔离，因此应用程序代码与用户界面更好地分离。

我们观察到，许多回调过程实际上用于过滤来自小部件的值并将小部件相互连接，而不是执行真正的应用程序工作。通过识别回调用于的一些常见任务，并提供处理任务的其他方法，我们能够消除对大多数回调的需求。这些任务可以分为以下几类：

- **为应用程序准备数据。** 通常，回调用于将小部件返回的值转换为应用程序想要的形式。这可能涉及转换值的类型，例如从字符串转换为枚举类型，或者可能涉及将多个小部件的值合并为单个记录结构。
- **错误检查。** 在将数据传递给应用程序之前，通常需要对其进行一些错误检查，并在出现错误时显示适当的消息。
- **准备要显示给用户的数据。** 通常还需要另一组过程来用适当的默认值设置小部件，这些默认值通常由应用程序动态确定。例如，当显示颜色对话框时，其中的小部件通常需要设置为当前选定对象的颜色。在某些情况下，甚至可能需要每次显示对话框时更改对话框中的小部件数量，例如，如果需要为每个应用程序数据值提供一个按钮。
- **内部控制。** 许多回调用于控制用户界面元素之间的连接，这些连接很少需要应用程序干预。例如，这些过程可能会在选择单选按钮时使小部件禁用（变灰），或者在另一个对话框中的按钮被点击时使一个对话框出现。

Gilt 提供了一种标准的窗口样式，允许输入过滤表达式。目标是尽量减少为实现所需转换而需要输入的代码量。因此，当设计师演示所需行为时，大部分过滤表达式会自动生成。其他部分可以通过从菜单中选择项目来输入。作为最后的手段，设计师可以输入所需的代码。如果在过滤表达式中需要调用应用程序函数，Gilt 会确保使用适当的高级参数调用该过程，而不是小部件指针或字符串标签之类的东西。因此，剩余的回调与用户界面完全隔离。

Gilt 试图自动选择适当的转换。有两种技术用于猜测什么是适当的。首先，设计师可以在导出值控制窗口底部的结果过滤值字段中输入示例值（图 4-a）。在这种情况下，Gilt 会尝试猜测一种转换，将当前未过滤的值转换为指定的值。如果没有内置转换合适，那么 Gilt 会创建一个 case 语句。然后设计师可以操作小部件使其进入不同的状态（因此更改未过滤的值），并为每个案例输入所需的过滤值。这允许任意转换（例如，将德语 "Fettdruck" 或法语 "Gras" 转换为 :BOLD）。过滤器的结果代码显示在过滤表达式窗口中。

第二种选项用于设计师将过程输入到过滤表达式中，然后选择一个小部件来为过程的参数提供值。在这里，Gilt 尝试找到适当的转换，以便小部件值将被过滤为参数所需的类型。值控制窗口将弹出以确认每个转换，并且还要求设计师在 Gilt 无法推断转换时指定转换。

用户可以通过两种方式检查过滤表达式是否达到所需结果。首先，可以操作界面来测试代码。其次，过滤表达式字段显示正在使用的 Lisp 代码。将来，我们将研究其他技术来显示非程序员可用的转换。例如，过滤表达式可能使用普通算术表达式，或者我们可能创建一种特殊的图形编程语言。

![](img/51caaf34f55bf35295cd6b52b928f8ff_255_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_255_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_255_2.png)

图 4. (a) Gilt 窗口允许设计师控制小部件值的过滤方式。当设计师演示所需行为时，Gilt 会填充许多字段。未过滤值显示小部件当前提供的值，在任何过滤之前。过滤表达式是用于过滤值的 Lisp 表达式。设计师可以点击使用对象值按钮以插入对选定对象值的引用。默认过滤器只是复制原始值。结果过滤值字段显示过滤后的最终值。可以编辑此字段以通过示例显示当前小部件的转换。(b) 显示了从菜单中选择函数并填充小部件引用后的过滤表达式。(c) 显示了出现的其他窗口，以确认对 (b) 中引用的小部件推断的转换。

对于启用和禁用小部件，使用类似的技术。最常见的依赖之一是基于其他小部件的值来启用和禁用小部件。要指定这一点，设计师可以操作一个小部件以具有适当的值，然后启用或禁用依赖小部件，Gilt 将填充更改我的启用表达式的值。在尝试为依赖槽猜测适当的控制表达式时，Gilt 了解复选框和单选按钮的开启或关闭、文本字段为空或有值、数字为零或非零。此外，如果更改我的启用窗口是针对一组可选择的项目（例如菜单或按钮面板），控制小部件可以返回一个值列表，每个元素控制一个项目。

小部件的所有其他属性都可以以与启用相同的方式控制。可以通过弹出更改我的可见窗口使小部件可见和不可见。类似的窗口控制颜色和字体等属性。

要编辑小部件的任何过滤表达式的值，设计师可以简单地选择小部件并弹出相应的控制...或更改我的...窗口。然后设计师可以编辑表达式的文本。或者，如果用户演示新的转换，这些将适当地替换现有的转换。

## Jade

Jade 仅从对话框内容列表创建对话框 [Vander Zanden 90]。它使用图形设计的通用规则以及外观和感觉特定的规则，以创建令人愉悦的呈现。当应用程序包含大量对话框（因此使用 Gilt 会不方便），或者对话框的内容预先未知，因此对话框需要动态生成（因此使用 Gilt 不可能）时，Jade 很有用。Jade 代表基于判断的自动对话框编辑器。

Jade 的演示性方面是它将自动生成从所需图片示例中控制布局的规则。正在创建一个交互式编辑器，将允许设计师向系统展示界面应该是什么样子。系统的这部分仍在开发中。





## Gestures

Garnet 包含对包括手势在内的界面的内置支持。手势界面使用鼠标经过的路径来确定命令。例如，用户可能在对象上画一个 "X" 来导致其被删除，或者 "L" 形状的运动可能意味着创建一个新矩形，而圆形运动可能意味着创建一个新圆。Garnet 中的手势机制使用一种可训练的算法 (Rubine 91a)。这意味着设计师提供所需手势的示例，系统使用统计技术将最终用户的手势与示例进行匹配，以决定最终用户正在做出哪个手势。

## Lessons Learned

与 Peridot 不同，Garnet 的目标并非专门研究演示式技术，而是创建一组可用且高效的工具来创建用户界面。然而，我们发现演示式技术对于扩展直接操作所能实现的边界非常有效。推理在我们大多数演示式系统中都有使用，但并不特别复杂。在所有情况下，只需要一两条规则来决定如何以及何时进行泛化。所有技术都是特定于应用程序且临时性的，这表明包含演示式技术的通用工具包可能没有帮助。与其他演示式界面一样，Garnet 的主要问题是如何为泛化提供适当的反馈，以便用户对此感到舒适，以及如何允许编辑。在大多数情况下，当前使用的技术只是显示推断出的 Lisp 代码，并要求用户直接编辑代码，但我们计划在未来研究更复杂的方法。

## Acknowledgments

Garnet 研究由航空电子实验室、赖特研发中心、航空系统司令部（AFSC）、美国空军、赖特-帕特森空军基地（OH 45433-6543）赞助，合同号 F33615-90-C-1465，Arpa 订单号 7597。

本文档中包含的观点和结论属于作者，不应被解释为代表美国政府的官方政策，无论是明示还是默示。

## Garnet — Lapidary, C32, Gilt

## Uses and Users

应用领域：用户界面开发环境

预期用户：主要是程序员

## User Interaction

## How does the user create, execute and modify programs?

Lapidary：对话框用于在示例对象上建立图形约束，这些约束将被泛化并应用到运行时应用程序对象。此外，示例对象可用于演示应用程序对象的属性应如何响应鼠标单击而更改。

C32：用户可以从示例槽中复制和粘贴公式，该公式将被泛化，以便适用于目标槽。

Gilt：要生成过滤器表达式，用户可以提供正确格式和数据类型的返回值示例。用户还可以演示一个小部件的某些值应如何启用或禁用另一个小部件。对于样式，将创建一个具有正确样式的示例小部件。

## Feedback about capabilities and inferences:

关于功能和推理的反馈：

Lapidary：在对话框中显示推理。

C32：对话框显示推理，用户必须点击 "OK" 按钮。

Gilt：在推断图形样式时，样式会立即应用，因此对象的外观会发生变化。此外，会显示样式名称。对于过滤器表达式，会显示推断出的 Lisp 代码。

## Inference

推理

推理：Garnet 基于领域知识应用固定启发式。请注意，推理基于生成的图形对象，而不是操作跟踪。

程序结构：变量

## Knowledge

知识

信息类型和来源：硬编码到各个程序中。

C32：将槽与对象上的物理位置关联的信息。

关于典型复制-粘贴转换的信息。

## Implementation

实现

机器、语言、大小、日期：X/11 和 Common Lisp。各种平台。1988 年至今。

# The Turvy Experience: Simulating an Instructible Interface

David Maulsby

### 简介

可教导的计算机通过被教导而非编程来获取数据描述和过程。教学需要较少的规划、分析或对计算机内部表示的理解，但它引发了如何关联、泛化和消除指令歧义的问题。人类学生与老师互动以解决这些问题；而计算机由于其更有限（且相当不同）的能力，需要针对其“认知风格”的特定帮助。可教导用户界面涉及比可编程或纯演示式界面更多（且更灵活）的交互，如果它让用户感到困惑或沮丧，就会失败。为了探索可能性和陷阱，我们让最终用户帮助我们为一个名为 Turvy 的可教导代理设计和测试交互方法。Turvy 在某些方面表现得像人类学徒，但具有原始的背景知识和有限的语言理解能力。我们希望在实施之前完善和测试想法，因此使用了“巫师奥兹”技术；Turvy 是一名隐藏在屏幕后面的研究人员。我们（即我们的用户）迅速发现了通过演示和口头提示进行教学的简单有效方法，而 Turvy 则找到了引出这些方法的方式。
图 1 显示了 Turvy 与我们的一名用户之间的示例任务和对话。

图 1。

任务 3：创建带有作者姓名和日期的标题。这项任务是最困难的任务之一，因为它涉及解析人名列表，这些列表可能包括首字母、男爵前缀（如 "van"）和特殊注释（如 "(ed.)"）。Turvy 必须学会查找主要作者的姓氏——即第一个逗号或冒号之前的单词。它可能包含小写单词（如 "van"）。日期是段落末尾句点之前的最后两位数字。在某些情况下，最后的句点缺失；Turvy 必须询问此例外情况。在两个条目中，作者姓名和首字母是颠倒的（"Michalski R. S."）；因此 Turvy 选择最后一个首字母。当用户纠正它时，Turvy 会询问为什么此情况被不同处理，用户必须教它跳过以句点结尾的单字母单词。

Turvy 解释关于语法的提示（冒号之前），但不解释关于主题内容（姓名、出版物、日期）的提示。Turvy 将提示与操作匹配，将“最后两位数字”理解为她输入的数字，而不是段落末尾的数字。

Turvy 将 Kate 的问题理解为示例已完成。Turvy 已形成初步泛化，并提出编辑第二个条目（图 1 中的 "Andreea"）。涉及重新定位光标的每个步骤都被视为模式搜索。当 Turvy 找到模式的实例时，它会执行宏，描述操作以便 Kate 验证或纠正。

### a. before editing

- Philip E. Agre: 日常生活的动态结构: 博士论文: MIT: 1988. 书籍
- John H. Andreea: 与可教导机器共同思考: Academic Press. London: 1977. 书籍
- D. Angluin, C. H. Smith: "归纳推理: 理论与方法。" Computing Surveys 3(15), 第 237-269 页: 1983 年 9 月。论文
- Michalski R. S., J. G. Carbonell, T. M. Mitchell (eds): 机器学习 II: Tioga. Palo Alto CA: 1986 书籍
- Kurt van Lehn: "发现问题解决策略。" 第 7 届国际机器学习研讨会论文集, 第 215-217 页: 1989。论文

### c. Kate's transcript

- Kate: 取姓氏，在某些情况下它位于冒号之前。
- [Kate 复制 "Agre"，将其粘贴到新段落，输入括号并设置样式。]
- 这是出版物列表。现在我们将添加日期的最后两位数字（输入 "88"）。
- 需要另一个演示吗？
- Turvy: 如果你愿意，我可以试试。
- Kate: 可以。
- Turvy: 正在查找下一段中第一个冒号之前的单词 [选取 "Andreea"]，可以吗？
- Kate: 可以。
- Turvy: [执行操作中] 复制，移至段落开头，可以吗？
- Kate: 可以。
- Turvy: 新段落，打开括号，粘贴，关闭括号，将样式更改为 "citation"，可以吗？
- Kate: 可以。

### b. after putting author, date into heading

- [Agre 88] Philip E. Agre: 日常生活的动态结构: 博士论文: MIT: 1988. 书籍
- [Andreea 77] John H. Andreea: 与可教导机器共同思考: Academic Press. London: 1977. 书籍
- [Angluin 83] D. Angluin, C. H. Smith: "归纳推理: 理论与方法。" Computing Surveys 3(15), 第 237-269 页: 1983 年 9 月。论文
- [Michalski 86] Michalski R. S., J. G. Carbonell, T. M. Mitchell (eds): 机器学习 II: Tioga. Palo Alto CA: 1986 书籍
- [van Lehn 89] Kurt van Lehn: "发现问题解决策略。" 第 7 届国际机器学习研讨会论文集, 第 215-217 页: 1989。论文



Turvy: 在空白处输入 "88"，好吗？
Kate: 不，末尾的最后两位数字。
Turvy: 请给我看看。
[Kate 选中数字。]
Turvy: 段落末尾句点前的两位数字？
Kate: 是的。
Turvy: 我可以继续吗？
Kate: 好的。

[Turvy 选中 "Smith"]
Kate: 不 – 停止。
Turvy: 请给我看看。
Kate: 我要第一位作者的姓氏。
Turvy: 我不明白 – 请给我看看。
Kate: 当有多位作者时，选择第一个 [选中并复制 "Andreae"]。它在逗号之前。
Turvy: 第一个逗号或冒号前的单词？
Kate: 是的。

[Turvy 选中 "S."]
Kate: 不。
Turvy: 请给我看看。
Kate: 在这种情况下，我要你选中第一个单词 [选中 "Michalski"]，然后继续如前。
Turvy: 你跳回了句号结尾的单词上？
Kate: 是的。
Turvy: 继续？
Kate: 好的。

[Turvy 选中 "Lehn"]
Kate: 好的，嗯，停止 [犹豫]。在这种情况下，我要你选中最后两个单词。
Turvy: 请给我看看。
[Kate 选中 "van Lehn"]
这种情况有什么不同？
Kate: 嗯 [困惑]，
Turvy: 你选中了这两个单词，为什么？
Kate: 因为这两个单词构成了他的姓氏。
Turvy: 那个单词 [高亮显示 "van "] 有什么特征是我应该寻找的吗？就是那个单词本身？
Kate: [犹豫] 在这种情况下，是的。

现在 Turvy 在日期上出了错。当 Kate 输入 "88," 时，Turvy 在最近的操作中找不到它的实例，因此假设该数字是一个常量。Turvy 总是需要一个演示来配合口头指令。在 Kate 展示正确操作后，它会回显一个新的假设。

下一个示例引入了一种新情况，即多位作者（参见图 1 中的第三个条目）。Turvy 的搜索模式是“段落中第一个冒号前的单词”，它选择最后一位作者。请注意，Turvy 出于两个原因拒绝了“任何标点符号”的泛化：句号前的单词（“E.”、“H.”）未作为示例给出；而且 Kate 说了“逗号。”

稍后，Turvy 遇到一个条目，其中姓氏恰好出现在首字母之前（“Michalski”在图 1 中）。Turvy 选中了最后一个首字母。Kate 的提示“第一个单词”无法修复该模式，因此 Turvy 提出了模式“后跟 0 个或多个以句号结尾的单词，再后跟逗号或冒号的单词”。

最后，Kate 教 Turvy 解析带有男爵前缀的姓名（“van Lehn”在图 1 中）。Turvy 在 Kate 的提示中识别出“情况，选择最后两个单词”。“情况”暗示一种新的特殊情况，或者单词的大小写。后者解释了“van Lehn”，但巫师装傻充愣。Turvy 要求提供一些能完成模式的特征：（0 或 1 个 ??）后跟（0 个或多个以句号结尾的单词）之前的第一个逗号或冒号之前的单词。

在上面呈现的对话中，Kate 的目标是让 Turvy 执行任务（直到出现需要进一步教学的新情况），而 Turvy 的目标是从 Kate 那里获取更具体的信息，关于应该寻找什么模式。通常，Kate 做一个示例，然后 Turvy 做下一个。当 Turvy 出错时，Kate 演示纠正并可能给出提示；Turvy 回显其解释。如果 Kate 的提示含糊不清，Turvy 会提出一个猜测以引出进一步的解释。这个示例会话还说明了巫师的角色，他必须根据预定义规则解释 Kate 的操作和提示，同时酌情使用自由裁量权，让 Turvy 变得更笨一点，如果这有助于收集更多实验数据的话。

## 界面构想

Turvy 扩展了通过演示进行编程的概念。它观察演示，但也邀请用户指向相关对象并给出口头提示。Turvy 还采用了比以前系统更严格、更通用的学习方法，利用领域知识从一个示例中学习，但在多个示例中寻找相似性和差异性，并将用户的提示与观察到的特征相匹配，以锁定一个泛化。它可以学习包含析取和否定的概念。虽然我们在测试 Turvy 之前并未理清学习系统的所有细节，但其大部分组件已经出现在机器学习文献中，因此我们相信它可以在不久的将来实现。

Turvy 的领域知识和语言理解相当原始。我们在参考文献编辑任务上测试了我们的模拟 Turvy，但 Turvy 对参考文献一无所知。用户必须将“姓氏”等概念作为句法模式来教导，例如“冒号前的斜体文本前的单词”。虽然一个真正的教学代理可能具有关于参考文献的内置知识，如 Turmaline（第 14 章）中那样，但用户在实际情况中将教授任意新概念，因此我们选择测试 Turvy 从零开始学习的能力。Turvy 的背景知识，即针对句法特征的模式匹配器和泛化层次结构的集合，似乎可以实现。

Turvy 在用户的连续语音中识别关键词和短语。如果用户说，“我要你找出冒号前的姓氏”，Turvy 只识别“find, before, colon”。Turvy 的英语知识可以实现为一个短语同义词典。在连续语音中识别短语是有问题的，尽管 Apple Computer 的“Casper”项目在这方面显示出前景。

## 实验

与之前系统 Metamouse（第 7 章）的经验帮助塑造了 Turvy 背后的想法。但似乎无法扩展 Metamouse 来尝试这些新想法，因为系统太大且充满了错误。此外，我们没有完整的学习系统设计，也无法实现语音识别。这些理由足以测试模拟 Turvy。但我们还有一个理由：我们不想预先确定交互，我们只是想对其施加一些现实的限制。

测试模拟而非工作原型有几个优势。首先，模拟原型实现成本非常低且易于更改。其次，可以省略各种实现细节，使用预制脚本替代计算。第三，可靠且有趣的商业应用可以作为任务环境。第四（也许最重要的是），设计师在描绘 Turvy 时，会直接参与到用户面临的问题中，因此更有可能理解它们。

在实验中，我们邀请了各种人来教 Turvy 六个参考文献编辑任务，从简单（将下划线替换为斜体）到繁重（将所有作者的名放在姓氏之后）。用户可以发明自己的教学方法和口头命令，但 Turvy 对其可以进行的推理和能识别的词汇有预定义的限制。我们想看看人们如何适应一个似乎像人类一样学习却又有着令人惊讶的局限性的代理。此外，我们想找出人们倾向于给出的指令类型中是否存在任何规律。

我们发现，用户很容易学会说 Turvy 的语言，并且不反对使用它。Turvy 的语音输出是培训他们的最重要因素。所有用户都使用了大致相同的命令和相似的措辞。用户分为两个阵营：健谈的，专注于与 Turvy 交互；安静的，专注于他们的工作。所有用户都明白了 Turvy 是增量学习的，随着新情况的出现而完善概念。因此，他们满足于给出一两个演示，然后让 Turvy 接管。很少有受试者使用指向手势来集中注意力：当 Turvy 要求他们指向特征时，他们会感到困惑。当它要求他们描述特征时，他们通常会这样做。但最好的引出技巧是提出一个猜测：用户几乎总是回答正确的特征，尽管他们没有可供选择的菜单，Turvy 也没有提到它。

为实验做准备的第一阶段是尽可能详细地定义 Turvy 的学习机制。这样做的原因是使其行为保持一致且有趣（即合理）。由于 Oz 巫师无法即时模拟 Turvy 的所有推理，我们使用模型来分析任务，然后对示例（按标准顺序给出）以及某些口头提示编写脚本响应。

在定义模型时，我们假设我们可以实现的代理将拥有与现有演示式界面（如 Peridot、Metamouse、TELS 和 Eager（参见第 6 至 9 章））差不多的背景知识，以及仅略好一些的推理机制。我们设想的学习机制利用知识引导的泛化从第一个示例形成初始理论，然后利用基于相似性的泛化在多个示例中对其进行完善（有关这些机器学习术语的定义，参见本书末尾的术语表）。口头和指向提示将用于将系统的注意力集中在特征和对象上，导致它在形成泛化时优先提出它们，并可能导致它“转移偏差”——即考虑一组不同的特征。

## Turvy 学习什么

Turvy 学习“查找&执行”程序（参见第 17 章的触发器），由以下内容组成：

- 句法模式，包括常量和变量
- 宏，应用程序事件序列
- 条件子任务，测试搜索模式并执行宏的规则
- 一个或多个条件子任务的序列
- 循环，重复序列

Turvy 有两种内置背景知识：构建程序的算法；以及关于泛化搜索和替换模式的特定于应用程序的知识。Turvy 通过将示例的观察到的特征与其背景知识或正在学习的任务模型中已有的描述进行匹配来学习。在泛化时，它将多个示例与覆盖它们的背景知识模式进行匹配。提示帮助它在替代模式中进行选择，或尝试示例未直接暗示的模式。我们逐一处理了六个任务，手动应用 Turvy 的知识来构建模型。任务 3（由 Kate 如上所教）的模型如下。





```
task CITATION-HEADINGS:
when citation user says "Make citation headings" run T3-LOOP
loop T3-LOOP: repeat (EDIT-SURNAME EDIT-DATE)
```

```
conditional EDIT-SURNAME:
if find AUTHOR-SURNAME then do MAKE-HEADING
else TurvyAllDone
```

```
conditional EDIT-DATE:
if find PUBLICATION-DATE then do HEADING-DATE
else TurvyAskUserForDemo
```

```
pattern AUTHOR-SURNAME:
Paragraph.Start SomeText (BARONIAL-PREFIX := 0 or more Word)
(SURNAME := Word)
(0 or more Word Period) /* as in "Michalski R. S." */
(Colon or Comma) /* end of the pattern */
where
Style(Paragraph) = "bibliography" and
Capitalization(BARONIAL-PREFIX) = AllLowerCase
```

```
pattern PUBLICATION-DATE:
(DATE := Digit Digit) (0 or 1 Period) Paragraph.End
```

```
macro MAKE-HEADING:
copy SURNAME demo select SURNAME, copy
locate CurrentParagraph.Start demo put-cursor-at CurrentParagraph.Start
insert "{ demo type "}"
insert SURNAME demo paste
insert Blank (DATE-LOC := ") demo type Blank "}"
insert Return demo type Return
set property ParagraphStyle of CurrentParagraph to "citation"
demo select styleMenu, select "citation"
```

```
macro HEADING-DATE:
copy DATE demo select DATE, copy
locate DATE-LOC.Start demo put-cursor-at DateLoc.Start
insert DATE demo paste
```

## Procedures

本章附录中给出了Turvy学习的过程语法。任务是在给定上下文中要执行的一系列高级操作。每个操作都是一个子任务，其上下文是任务序列加上一些显式测试。子任务有两种类型：条件语句和循环。条件语句会在数据中测试模式，并在找到模式时执行宏（一系列应用程序操作）。循环是一系列子任务，重复执行直到其中一个执行终止宏或达到给定计数。在上面的CITATION-HEADINGS任务中，顶级子任务是一个循环T3-LOOP，它重复执行两个条件语句EDIT-SURNAME和EDIT-DATE的序列。EDIT-SURNAME下的TurvyAllDone宏终止循环。

**上下文**是触发调用的模式（参见第21章）；它们由一个或多个系统事件（例如时钟达到某个时间）、应用程序事件（例如文本被粘贴）、用户命令（例如“Make citation headings”）或对数据中某个模式的选择或更改（例如用户选择一个电话号码）组成。在学习新任务时，默认上下文为空，这意味着该过程不会再次被调用。CITATION-HEADINGS任务的上下文是用户定义的命令“Make citation headings”。

在实验中，我们没有调查调用的教学。Turvy推断调用的启发式方法是基于提供任务所引用数据的事件来触发任务。例如，在Potter的“word paste”场景中（参见本书附录的测试套件），粘贴操作提供了任务操作的字符串，因此粘贴被推断为调用。用户可以通过指示其他前置条件事件或定义口头命令来替换此设置或对其进行专门化（添加条件）。

**条件语句**是一组规则，类似于“if-then-else”或Lisp cond，用于将搜索模式映射到宏。它们使Turvy能够在任务的每个步骤中处理数据中的不同特殊情况。在执行条件语句时，Turvy将每个备选搜索模式与数据中的特征进行匹配（例如“冒号前的单词”）。第一个匹配的模式会触发（类似于cond）。如果没有任何模式触发，Turvy会执行某个默认操作：要求用户提供演示、进入下一个子任务，或宣布完成。新条件语句的默认值为TurvyAskUserForDemo（参见Pygmalion，第1章）。当任务或循环结束时，最后执行的条件语句的默认值将设置为TurvyAllDone（如上面的EDIT-SURNAME所示）。

每当用户选择必须通过搜索来查找的数据（而不是可以直接推导的数据）时，Turvy就会学习一个新的条件子任务。例如，当用户选择条目末尾的两个数字时，Turvy无法将搜索模式AUTHOR-SURNAME扩展以包含它们，因此它会创建一个新的条件语句。另一方面，当用户准备将它们粘贴到标题中的括号之前时，Turvy不需要新的搜索模式来推导插入点，因此该步骤会被追加到HEADING-DATE宏中。

Turvy不断尝试进行预测，并在预测失败时学习新规则或对现有规则进行修改。Turvy将用户的演示与当前过程的子任务进行匹配。如果Turvy预测了正确的宏但选择了错误的对象（例如，它选择了"Smith"而不是"Andreae"），它会修订搜索模式。如果Turvy触发了错误的规则，它会专门化该规则的搜索模式，或者创建一个新的特殊情况规则以在更高优先级下进行测试。如果规则在应该触发时没有触发，Turvy会概括其模式。如果没有规则与当前示例匹配，Turvy会创建一个新规则。

循环是一个或多个子任务的序列，这些子任务本身可以是条件语句或循环。Turvy的循环模拟集合迭代，对搜索模式的所有实例重复（严格来说，是循环第一个子任务中的搜索模式）。循环的语法允许计数迭代和在某些特殊事件上终止，但用户可能用来教授这些控制的方法在实验中未经过测试。

Turvy不断测试重复的操作（参见Eager和Metamouse）。只有当两个子任务的搜索模式和宏都可以匹配时，才被视为相同；宏首先被检查，因为它们为匹配搜索模式提供证据，而搜索模式可能需要进行概括。

重复的操作序列意味着要么是一个循环，要么是一个子程序。默认情况下，Turvy预测一个循环（理由是Find&Do操作是粗粒度子任务）。如果它没有按预测继续，Turvy会形成一个分支。（在实验中，我们没有探索展开循环的替代方案。）如果用户在Turvy处理完所有实例之前告诉它停止重复，Turvy会询问是应基于计数还是特殊条件结束。

宏是不包含循环或条件语句的应用程序事件的直线序列。宏是参数化的，也就是说，它们在搜索模式的当前实例上操作。宏还可以设置变量，前提是它们的值可以直接计算，而无需进行模式匹配。

每个宏步骤都是所有应用程序支持的基本编辑操作之一（定位、复制、插入、删除或设置属性值），但Turvy还会记录用户演示的实际步骤，因为用户期望它能模仿这些步骤。例如，在上面的宏MAKE-HEADING中，步骤"insert SURNAME"与"(demo paste)"配对。使用更抽象的操作符（如"insert"）的原因是跟踪变量依赖关系，这使Turvy能够更严格地匹配演示序列：毕竟，任何两个"paste"操作都是相同的，但"insert SURNAME"和"insert DATE"则不同。

处理用户错误。用户可以告诉Turvy忽略他们刚刚执行或即将执行的步骤。在前一种情况下，Turvy要求用户撤销这些步骤。当用户撤销操作时，Turvy会忘记这些操作及其引用的数据。

## 文本编辑的搜索和替换模式

Turvy的模式匹配知识是特定于领域的，但领域可能非常通用，例如文本编辑、面向对象图形和数字。在实验中，Turvy使用了适合半结构化文本的通用语法模型：它没有内置的书目或人名知识。Turvy学习确定性预测用户想要选择的项目的搜索模式。它还学习描述每个宏结果的模式。潜在地，Turvy可以学习将搜索映射到替换模式的重写规则，但我们在研究中没有探索这一点。替换模式为Turvy提供证据，表明具有略微不同宏的子任务应该被匹配。

本章附录中给出了文本模式的增强BNF属性语法。模式由一个或多个由定义的分隔符界定的文本块序列组成，并可能具有特定的内容或属性，这些内容或属性在约束列表中指定（如上面的AUTHOR-SURNAME所示，遵循关键字"where"）。

分隔符是标点符号、诸如引号和括号之类的括号字符、单词、行和段落边界，以及文本格式的变化（大小写、字体、字号、文本样式、下标、段落样式）。用户选定文本中的所有标记、格式和分隔符都会被解析。如果其后有多个分隔符连在一起（例如Colon Italics），Turvy会全部记录下来。

文本块的属性包括其字符串常量、长度（可以在不同粒度下测量：字符、单词、段落）和格式。在从第一个示例学习搜索模式时，Turvy忽略属性但会记录它们，以便以后需要专门化模式时使用。




### 变量
变量指向模式中的文本块，以便 Turvy 可以相对它们重新选择或搜索。模式可以设置或测试变量。模式中任何元素序列都可以分配给变量，并且赋值可以嵌入，例如在模式 AUTHOR-SURNAME 中的 (BARONIAL-PREFIX := 0 or more Word) 和 (SURNAME := Word)。变量可以出现在宏中（例如 SURNAME，它指向实际选定和复制的文本）或属性测试中（例如 Capitalization(BARONIAL-PREFIX) = AllLowerCase）。

### 从单个示例中学习
在学习新模式时，Turvy 会解析用户选定的字符串及其邻域，查看分隔符和属性。如果模式是确定性的（即搜索该模式会选中相同的文本），则分析在此停止；否则，解析会在选区两侧向外继续。例如，在图 1 的第一个示例中，用户选择“Agre”：其模式是 Word，但这不是确定性的，因为前面还有两个 Word。因此 Turvy 向外扫描并找到两个分隔符——冒号和格式更改为斜体——所以搜索模式是 (Word Colon Italics)。Turvy 在测试分隔符之间的三段文本后放弃。如果无法构建确定性模式，它会要求用户描述或指向当前或先前示例的区别特征。Turvy 不倾向于使用字符串常量（例如“Agre”）来形成模式，只有在多个示例或用户提示证明合理时才会采用。

### 多个示例
与 Tinker（参见第 2 章）一样，Turvy 以增量方式学习，当模式与当前示例不完全匹配时，会对模式进行泛化或特化。如果搜索跳过了所需项目，Turvy 会通过删除模式任一端的属性或最外层分隔符来泛化模式。当搜索选中了用户希望跳过的内容时，Turvy 会通过添加属性或文本块及分隔符来特化模式（如构建初始模式时）。只要生成的模式覆盖相同的示例集，泛化和特化就成功；否则，Turvy 会为当前示例创建一个新模式（在机器学习术语中，一个新析取），使用上述从单个示例学习的方法。Turvy 始终通过询问用户来验证泛化、特化或新析取。

### 聚焦
用户可以给出口头提示或指向模式中要测试的项目。如果用户选择一个对象并说“看这里”，Turvy 会尝试将其包含在搜索中，如果需要，会跨越中间文本扩展模式。如果用户提到一个属性，例如“斜体”，Turvy 会将其作为分隔符或属性添加到模式中。用户建议或确认的任何内容都会被赋予特殊状态：Turvy 在泛化时不会丢弃它，除非用户指示这样做。

Turvy 不执行完整的自然语言理解；相反，它会识别关键字并将其与实际看到的示例匹配。用户可以陈述否定句（“文本不在逗号之前”）：Turvy 将“不”与下一个描述性术语关联，并检查它对示例不成立。提示可能指过去（“这个案例不同，因为之前的案例在斜体之前”）。Turvy 不会解析句子以正确关联特征；相反，它会注意到“斜体之前”适用于先前的示例但不适用于这个示例（即使用户只说“斜体之前”也是如此）。

## 交互模型
Turvy 研究的一个目标是发现教学协议，这些协议能够与 Turvy 的推理规则配合良好，同时又能屏蔽用户对推理规则细节的了解。设计交互的方法是首先提出与推理模型相关的假设指令集，然后根据与用户的经验对其进行改进。如果用户给出了假设集中的所有指令，并且参数完全实例化，那么系统可以在不进行推理的情况下学习。但我们预期用户会使用较小的指令集，并遗漏或未充分指定某些参数，因此学习将取决于用户的指令和 Turvy 的推理。

## 对话结构
我们将交互建模为用户和 Turvy 发出的一对语言，并建立从话语到响应的映射。每种语言都是一组消息，其中一些带有引用数据的参数。该模型并未完全指定协议，因为用户可以以多种方式排序和组合指令；我们希望实验能向我们展示哪些指令和组合方式最自然。我们对用户如何构建课程做了一些预测，特别是大多数人会给出一个示例，然后要求 Turvy 执行，并且大多数人不会试图预料特殊情况。这些预测基于经验，而非分析。我们决定不将 Turvy 限制为仅处理以这种方式结构化的课程，而是让用户向我们展示他们偏好的方式。

另一方面，Turvy 通过遵循一些话语规则来引导教学对话。首先，它在观察用户执行初始示例时保持沉默，而不是用关于其初始模式假设的反馈打断用户。其次，Turvy 会让用户知道它已匹配某个操作（通过说“我以前见过你这样做”），并提出执行后续步骤（“我可以试试吗？”）。第三，它在首次预测搜索模式时会描述模式并要求确认操作；在后续场合，它会静默执行。第四，当 Turvy 泛化模式以继续任务时，它会要求确认。第五，当它需要特化描述时，它会要求用户命名特征或指向对象。

## 消息
通过分析推理模型，我们识别出用户可用于指导 Turvy 学习的消息，以及 Turvy 可用于引出此类指令的消息。指令适用的基本学习操作是：(a) 开始/停止学习和执行；(b) 通过将当前示例与某个概念描述匹配来对其进行分类；(c) 识别相关特征，以构建能够区分一个类与另一个类的泛化概念描述。我们在这些操作下识别出了来自用户的 28 条潜在消息和来自 Turvy 的 30 条消息。这些消息是“通用”的（不假设特定措辞）。其中一些，例如“指示示例集之间存在关系”，似乎过于模糊和晦涩。为了缩减预测的消息集，我们只保留了那些可以用简短简单措辞表达的消息。

我们预测的消息列于表 1 中。用户的大多数消息都有 Turvy 的对应消息，因此双方都可以引导对话。交互有三大类：“控制”消息确定哪一方执行哪些操作（上述学习操作 a）；它们指示任务的结构，因此指导 Turvy 将特定的操作序列相互匹配（操作 b）。“聚焦注意”消息也指导 Turvy 尝试匹配，其中一些指示哪些特征相关（操作 c）。Turvy 向用户发送的聚焦消息是提示，用于引出有用的聚焦指令。“响应”只是对聚焦和控制消息的简短回复。

拟议的指令不假设特定措辞。因此，Turvy 可以理解给定命令的各种表述，或者更改其自身话语的措辞以适应用户。例如，Turvy 理解“执行下一个”、“再执行一个”和“试一个”表示“执行下一次迭代”。事实上，我们发现用户为命令采用了大致相同的措辞，并会模仿 Turvy 的措辞（例如“执行下一个”）。

## 表 1. 研究中使用的消息。

图例：
√ – 使用或理解无困难
1 – 仅由 1 个用户给出
R – 仅在 Turvy 提示后给出
– – 用法未区分
? – Turvy 提出的导致用户困惑的问题
空白 – 未使用。

| 来自用户的控制消息 | ... 来自 Turvy |
| :--- | :--- |
| √ 观察并学习我的操作 | √ 向我展示该做什么 |
| √ 课程结束 | √ 全部完成 |
| 执行下一步 | √ 我可以接手吗？ |
| √ 完成此示例（迭代） | √ 我可以继续吗？ |
| √ 执行下一个示例（迭代） | √ [我可以] 执行下一个吗？ |
| √ 执行所有剩余示例（迭代） | √ [我可以] 执行其余部分吗？ |
| √ 停止（你犯了错误） | |
| – 撤销 [一步或回到迭代开始] | – 撤销 [上一步]？[本次迭代]？ |
| √ 忽略我的操作（我正在修复某事） | |
| 1 让我接手 | 你接手 |
| 1 始终让我执行这些步骤 | 你想手动执行吗？ |
| **聚焦指令** | |
| 1 我正在重复之前做过的事 | √ 我见过你这样做 |
| 这与 [指示先前示例] 相似 | √ 把这当作 [描述相似项目] 吗？ |
| 此案例不同 | ? 此案例有何不同？ |
| R 看这里（这很重要） | ? 这 [描述项目] 重要吗？ |
| √ 查找 [描述项目] | √ 我应该查找 [描述项目] |
| R 我这样做（条件分支）是因为 [指向某物] 和/或列出特征 | √ 这是 [描述特征] 区分两个案例 [或新特殊案例] 的东西吗？ |
| 1 我正在改变执行此任务的方式 | 你改变了方法，为什么？ |
| **响应** | |
| R 好的 / 是 | √ 好的 / 是 |
| R 否 | √ 否 |
| R 我不知道 / 我不想讨论那个 | √ 我不知道，向我展示该做什么 |




## “奥兹巫师”方法

“奥兹巫师”是一种快速原型设计练习，适用于设计智能的、基于语音的界面 [Wilson 88]。一个人模拟系统的智能，并通过真实或模拟的计算机界面与用户交互。（该名称来源于格言，“请忽略幕后的人”，在英国此类模拟通常称为 PNAMBIC 系统。）大多数奥兹巫师实验都用于测试语音输入的使用 [Gould 81, Hauptmann 89]。一项实验使用人类专家来回应口头查询并提供建议 [Hill 88]。

Turvy 实验涉及一个从演示和口头指令中学习任务的界面。它与其他实验不同之处在于对巫师的要求：巫师必须扮演一个能够学习复杂任务但不应具备人类水平能力或文化知识的界面。关键难点在于在不显得过于智能的情况下管理大量信息；Turvy 必须看起来专注于文本的低级语法细节。

我们从一开始就意识到，尽管有正式模型，巫师也很容易走出角色。为了维持算法智能的模拟，我们决定尽量减少巫师需要处理的新信息量。因此，我们让用户在巫师准备好的数据上执行标准任务。此外，所有任务都旨在限制用户的选择：没有“输入”（数据仅被剪切、复制、粘贴），且步骤顺序可变的点很少。每个任务都事先分析过，以便巫师可以排练从示例（按标准顺序给出）中得出的推断，只有在用户给出新颖提示、尝试一些不同寻常的教学方式或犯错时，才需要即兴发挥。

为了收集更多关于用户如何描述语法特征的数据，我们让 Turvy 在提供自己的假设之前先询问用户。我们还故意让 Turvy 显得更笨一些（例如，在任务 3 和 4 中猜测“van”而不是小写）。

## 实验设置

在我们的实验中，用户在 Macintosh 电脑上使用 Microsoft Word 工作。Turvy 坐在附近（但不与用户对视），并连接了第二个键盘和鼠标到 Macintosh（参见图 2）。在某些情况下，Turvy 和用户各自拥有相同的显示屏；在其他情况下，他们查看同一个大显示屏。两种设置都允许他们同时处理文档，但将他们的物理交互限制为使用光标在屏幕上指向。我们没有使用特殊软件来中介应用程序的共享；任何参与者都可以随时抢控。一名协调员在场，帮助用户学习任务，指出错误，并引出评论。

### 图 2. 实验设置。

![](img/51caaf34f55bf35295cd6b52b928f8ff_276_0.png)

用户完成了五到六个任务，在短暂练习后教导 Turvy。受试者被告知 Turvy 通过观察学习，并且能理解一些语音，但未被告知其识别的词汇或命令类型。每个任务的说明都经过精心措辞，以避免提及用户可能需要为 Turvy 描述的低级特征。这测试了其引出有效演示和口头提示的能力。我们事先告诉用户 Turvy 不是真实系统。为了强化这种幻想，Turvy 使用简短的句子和相当刻板的语调说话，我们发现用户很快就接受了这个幻觉。他们对 Turvy 说话比对协调员更生硬，并将 Turvy 和巫师视为两个独立的实体。

## 原型设计过程

我们首先正式化了 Turvy 的推断和交互模型，以建立关于在真实系统中可能可行实现的内容的假设。我们的工作假设是用户会学习交互模型，但我们准备根据需要对其进行修改以更好地适应用户。然后我们编写了 Turvy 可以学习的任务，在某些情况下只有在用户给出明确指令时才能学习。我们选择了参考文献格式化，因为其语法复杂性和语义丰富性。为了探索交互问题，我们在数据中设置了“陷阱”，即 Turvy 会出错并与用户进行详细讨论的点。

我们通过迭代测试改进了实验和 Turvy 的交互模型。最初我们没有计划语音界面：我们让拟议的协调员充当受试者，通过菜单和键盘与 Turvy 进行预先试点。当明显我们的用户误解了菜单命令时，我们意识到不应预先确定用户的语言。此外，任务太复杂，因此我们将其进一步分解。然后我们进行了试点，四名不同专业背景（管理、心理学和超媒体设计）的人测试了 Turvy 的语音版本。经过初步犹豫后，他们轻松地组合了自己的命令。Turvy 会指向 Word 的菜单项以指示其认为重要的功能（例如，要提议“斜体”，它会拉下格式菜单并选择“/ Italic”），并为了引出功能，它会提出非常笼统的问题，如“这里有什么重要？”。这些策略让用户感到困惑；当 Turvy 描述其操作、提出情境特定的查询并提出猜测时，用户表现更好。

我们再次改进了交互模型，然后对八名受试者（三名秘书、四名计算机科学家和一名心理学学生）进行了主实验。Turvy 的行为保持不变，但当问题的措辞引起困惑时，Turvy 会重新措辞，添加或删除上下文细节。因此，交互模型在整个实验过程中进一步调整。我们从试点和实验会话中收集了访谈、音频和视频。为了佐证我们的观察和用户的陈述，我们对他们给 Turvy 的指令进行了内容分析。

为了推广结果，我们在其他任务领域（文件选择和图形编辑）进行了试点研究，分别对三名和两名用户进行了测试。

## 任务

用户教 Turvy 五到六个任务，这些任务逐步修改参考文献的格式。任务侧重于教授搜索模式而非过程构造；大多数具有相当简单的结构，例如查找和替换。这些模式涉及“标题”、“期刊与书籍”和“作者列表”等概念——这些是 Turvy 最初不理解的概念。类似的概念在后续任务中重复出现（并且必须从头开始再次教导），以查看用户是否学会了如何为 Turvy 演示或描述它们。

图示了每个任务的数据示例；原始数据在分隔线左侧，结果在右侧。

### 图 3. 任务 1：将期刊标题设为斜体。最初，期刊标题有下划线，而书籍标题为粗体。为了帮助用户，每个条目下方会出现注释，指示它是论文、书籍还是论文。Turvy 可以毫无困难地从没有口头指令的演示中学习此任务。

### a. 编辑前

Philip E. Agre: The dynamic structure of everyday life: PhD thesis: MIT: 1988. book (thesis)

John H. Andreea, Bruce A. MacDonald: Expert control for a robot body: J.IEEE Systems, Man & Cybernetics: July 1990. paper

D. Angluin, C. H. Smith: Inductive inference: theory and methods: Computing Surveys 3 (15), pp. 237-269: September 1983. paper

### b. 下划线改为斜体

Philip E. Agre: The dynamic structure of everyday life: PhD thesis: MIT: 1988. book (thesis)

John H. Andreea, Bruce A. MacDonald: Expert control for a robot body: J.IEEE Systems, Man & Cybernetics: July 1990. paper

D. Angluin, C. H. Smith: Inductive inference: theory and methods: Computing Surveys 3 (15), pp. 237-269: September 1983. paper

### 图 4. 任务 2：在论文标题周围加上引号。从 Turvy 的角度来看，标题是第一个冒号之后、另一个冒号之前的字符串，该冒号后面跟着斜体文本（期刊）。当 Turvy 遇到标题“Inductive inference: theory and methods”时，它试图将模式推广到在第二个冒号处结束。用户必须指向或提及斜体文本。为了增加另一个变数，Mitchell 论文的期刊名已设为下划线格式；Turvy 询问是否应将其视为斜体。

### a. 编辑前

John H. Andreea, Bruce A. MacDonald: Expert control for a robot body: J.IEEE Systems, Man & Cybernetics: July 1990. paper

D. Angluin, C. H. Smith: Inductive inference: theory and methods: Computing Surveys 3 (15), pp. 237-269: September 1983. paper

T. M. Mitchell: Generalization as search: Journal of Artificial Intelligence (vol 18 no 2), pp. 203-226: 1981. paper

### b. 在论文标题周围加上引号

John H. Andreea, Bruce A. MacDonald: “Expert control for a robot body:” J.IEEE Systems, Man & Cybernetics: July 1990. paper

D. Angluin, C. H. Smith: “Inductive inference: theory and methods:” Computing Surveys 3 (15), pp. 237-269: September 1983. paper

T. M. Mitchell: “Generalization as search,” Journal of Artificial Intelligence (vol 18 no 2), pp. 203-226: 1981. paper

注意：任务 3（用户将每个条目的第一作者姓氏和日期的最后两位数字放入标题中）出现在本章开头附近的图 1 中。





### a. before editing

- Philip E. Agre: **日常生活的动态结构**: 博士论文: MIT: 1988. 书
- D. Angluin, C. H. Smith: "归纳推理：理论与方法。" *计算机调查* 3(5), 第237-269页: 1983年9月. 论文
- Michalski R. S., J. G. Carbonell, T. M. Mitchell (eds): *机器学习 II*: Tioga. 帕洛阿尔托, 加利福尼亚. 1986 书
- Kurt van Lehn: "发现问题求解策略。" 机器学习第7届国际研讨会论文集, 第215-217页: 1989. 论文

### b. authors' given names after surnames

- **[Agre 88]** Philip E. Agre: **日常生活的动态结构**: 博士论文: MIT: 1988. 书
- **[Angluin 83]** D. Angluin, C. H. Smith: "归纳推理：理论与方法。" *计算机调查* 3(5), 第237-269页: 1983年9月. 论文
- **[Michalski 86]** Michalski R. S., J. G. Carbonell, T. M. Mitchell (eds): *机器学习 II*: Tioga. 帕洛阿尔托, 加利福尼亚. 1986 书
- **[van Lehn 89]** Kurt van Lehn: "发现问题求解策略。" 机器学习第7届国际研讨会论文集, 第215-217页: 1989. 论文

### Figure 5. Task 4: Put author's initials after their surnames

Turvy不记得在任务3中学到的内容，必须重新学习如何查找各种类型的姓氏；它还必须学习处理段落中所有出现的情况。当Turvy遇到第一个多于一位作者的列表（“D. Angluin, C. H. Smith”）时，它只选取“Smith”，因为这与它为单一作者学到的模式匹配。当用户纠正它时，Turvy会要求确认概括，询问“查找第一个逗号或冒号？”。最后一位作者后面跟着一个冒号。“Michalski”会造成额外的困惑，因为它看起来已经处理过了。

### a. before editing

- **[Agre 83]** Agre, Philip E.: **日常生活的动态结构**: 博士论文: MIT: 1988. 书（论文）
- **[Boring 86]** Boring, A.: "定义图形约束" ACM SIGCHI会议论文集, 第137-143页; 波士顿, 马萨诸塞州: 1986 论文
- **[Michalski 86]** Michalski R. S., J. G. Carbonell, T. M. Mitchell (eds): *机器学习 II*: Tioga. 帕洛阿尔托, 加利福尼亚. 1986 书

### b. book titles in Times Roman

- **[Agre 83]** Agre, Philip E.: **日常生活的动态结构**: 博士论文: MIT: 1988. 书（论文）
- **[Boring 86]** Boring, A.: "定义图形约束" ACM SIGCHI会议论文集, 第137-143页; 波士顿, 马萨诸塞州: 1986 论文
- **[Michalski 86]** Michalski R. S., J. G. Carbonell, T. M. Mitchell (eds): *机器学习 II*: Tioga. 帕洛阿尔托, 加利福尼亚. 1986 书

### Figure 6. Task 5: Put book titles in Times Roman font

这项微不足道的任务旨在让用户在进行最终任务之前稍作喘息。Turvy必须学习查找任何粗体文本。由于时间不够，大多数用户未对此任务进行测试。

### Figure 7. Task 6: Replace colons between items with periods

这项任务是一种查找替换操作，包含几种特殊情况。如果冒号紧邻句号，则将其删除而非替换，以避免出现双重句号。分号的处理方式与冒号相同。标题中的冒号或分号保持不变，如任务2所示。如果段落末尾没有句号，则会在段落末尾添加句号。

### a. before editing

### b. (semi)-colons changed to periods

[Agre 83] Agre, Philip E.: 日常生活的动态结构. 博士论文. MIT, 1988. 书（论文）

[Agre 83] Agre, Philip E.: 日常生活的动态结构. 博士论文. MIT, 1988. 书（论文）

[Angluin 83] Angluin, D., Smith, C.: "归纳推理：理论与方法。" 计算机调查 3(5), 第237-269页. 1983年9月. 论文

[Angluin 83] Angluin, D., Smith, C.: "归纳推理：理论与方法。" 计算机调查 3(5), 第237-269页. 1983年9月. 论文

[Boring 86] Boring, A.: "定义图形约束。" ACM SIGCHI会议论文集, 第137-143页. 波士顿, 马萨诸塞州, 1986 论文

[Boring 86] Boring, A.: "定义图形约束。" ACM SIGCHI会议论文集, 第137-143页. 波士顿, 马萨诸塞州, 1986 论文

## 假设

在设计推理和交互模型后，我们更好地掌握了各种指令的相对复杂性以及解释它们所需的上下文信息。这帮助我们形成了关于人们如何构建课程以及将使用的指令的假设。

我们有四个主要的工作假设，涉及推理和交互模型的适用性、基于语音的界面的使用以及教导代理的难易程度。

- 1. 所有用户都将使用同一小组命令，即表1中给出的命令，这是交互模型的一个子集。即使事先未被告知Turvy可能理解的指令，他们也会这样做。

- 2. 用户将学习“TurvyTalk”（Turvy用于描述搜索模式的低级术语），但仅作为听到Turvy描述事物的结果。用户将采用Turvy的措辞来表述指令。（此假设基于对话伙伴之间语言趋同的理论[Leiser 89]。）

- 3. 用户会指向除必须为编辑选择的文本范围之外的其他文本范围，以将Turvy的注意力集中在他们正在教授的搜索模式的相关上下文中。

- 4. 用户将轻松教授简单任务，并以合理的努力教授复杂任务。特别是，在复杂任务中，用户不会试图预料特殊情况，而是会在特殊情况出现时再教授它们。

我们在录像带上记录了用户与Turvy的交互，做了笔记，并在会话结束后采访了用户。我们更关注定性结果而非定量结果：当任何一名用户在教导Turvy时遇到任何困难，我们都想知道原因。为了证实用户的评论，我们对其教学会话期间的语音和手势记录进行了定量内容分析。尽管这是一个迭代原型设计过程，但我们确实对实验进行了控制。所有实验用户都在相同的数据上执行了相同的任务（1-4和6），只有两名受试者因时间不够而只执行了1-4。预试受试者在非常相似的数据上执行了这些任务。在整个实验过程中，Turvy从给定示例中做出了相同的推断，除了巫师一方的几个错误之外。Turvy的行为（特别是语音输出）在预试期间进行了改进，但在实验期间保持不变。

## 对话风格

我们观察到与Turvy交互的两种截然不同的类型。一种用户高度互健谈；另一种则不主动邀请且安静。在主要实验中，五名用户健谈，三名安静。

典型的*健谈*用户首先用语言描述任务。Turvy说：“给我看看你想要什么。”用户执行一个示例，并请Turvy尝试下一个。Turvy执行该操作，描述每个步骤并请求确认。如果没有错误，Turvy会请求许可完成其余部分。当它出错时，用户会喊道“停止”，然后可能会告诉它该怎么做。Turvy说：“给我看看你想要什么，”用户进行更正。Turvy会询问区分此情况与预测情况的特征。起初它会模糊地问：“这个示例有什么不同？”如果用户感到困惑，它会说：“你能指向文本中的某个东西吗？”如果这不起作用，它会提出一个描述。

*安静*用户会默默地完成第一个示例并进入下一个，既不邀请Turvy接手，甚至也不表明第一个示例已完成。当Turvy检测到重复时，它会打断说：“我之前见过你这样做，我可以试试吗？”用户同意，随后的对话大致与健谈用户类似，只是安静用户更有可能让Turvy跳过一个棘手的情况，而不是尝试解释它。

在会后访谈中，我们发现两种类型的用户对Turvy的推理和交互形成了相似的模型。他们认识到Turvy主要通过观察演示来学习，但它也理解口头提示。所有用户都喜欢Turvy热切的预测，因为这在错误变得难以纠正之前揭示了错误。一些健谈用户起初遇到困难，因为他们认为应该尝试预料特殊情况并向Turvy提供完整的任务描述，但他们像安静用户一样，了解到最好等待特殊情况出现。所有人都关注完整性、正确性和自主性；他们认为让Turvy无人监督将是愚蠢的。

## 命令集（假设1）

用户给出的指令类型与我们预测的高度吻合（见表1；未使用的指令注释字段为空）。

从表中可以看出，几乎所有控制指令都被使用且未造成困难。大多数用户使用了其中的大部分指令。他们使用的实际措辞变化不大，尤其是在听到Turvy提出相应问题之后——他们会省略“May I”，并将其余部分变成命令，例如“Continue”或“Do the rest。”

用于聚焦注意力的指令存在问题。用户几乎从不主动提供模糊的提示，如“我正在重复操作”、“这很相似”，甚至“看这里。”另一方面，他们会在回答Turvy的问题时提供提示。聚焦指令的措辞变化更大。

## TurvyTalk（假设2）

我们预测用户将学习使用低级语法特征来描述标题和作者姓名等用户文化概念。但我们也预测，他们只有在听到Turvy使用这些术语后才会这样做。在最初的预试会话中，Turvy没有用语言表达其操作，因此用户未接触其语言。当Turvy问他们“这个案例有什么不同”时他们遇到的困难，促使我们让Turvy在首次搜索模式时将其用语言表达。

在会后访谈中，我们询问用户Turvy理解哪些术语。他们对如此模糊的问题有些难以回答，但当我们给出具体示例时，几乎所有受试者都清楚地理解，Turvy查找并理解的是低级语法特征的描述，而不是书目概念。两名受试者认为它可能了解关于姓名和日期格式的一些内容。





为验证这些观察，我们对用户的言语进行了内容分析。我们将会话划分为15个事件，对应不同任务阶段（例如第一个示例）以及Turvy习惯性出错的点（例如任务3和4中的“Michalski”和“van...”条目）。由于数据不足，我们排除了任务5。我们统计了用户指令中引用Turvy能够理解的功能（例如“paste after the word before a colon”）的数量，并将其与涉及书目术语（例如“paste after the author's name”）的指令数量进行对比。如果单个指令同时包含两类术语，则在两个类别下均计数。我们没有统计单个指令中引用的单词或功能数量，因为这可能任意增大，并倾向于偏向更冗长的TurvyTalk；相反，我们统计了指令（如话语模型中定义的）。

![](img/51caaf34f55bf35295cd6b52b928f8ff_283_0.png)

图8显示了实验对象平均计数的摘要。虽然TurvyTalk在描述文本格式时自然占主导地位，但即使在涉及标题、姓名和日期等概念的任务中，它也逐渐占据主导地位。随着会话的进行，用户概念术语的使用逐渐减少。更有趣的是，两种语言形式结合使用的趋势，如事件4、7等：这证实了我们的非正式观察，即用户倾向于尝试在同一指令中同时使用两种语言，将其概念与Turvy的概念联系起来。

在图中，TurvyTalk的使用似乎从会话早期就开始占主导地位（即使不考虑任务1）。我们推测这是因为Turvy的口头反馈迅速训练用户模仿其语言。图9显示了针对试点组和实验组计算的TurvyTalk减去书目概念的累积平均值。运行总和除以用户概念计数非零的事件数（迄今为止）。该度量具有以下良好特性：用户概念和TurvyTalk的共现相互抵消；用户概念占主导地位的事件会因分数的突然下降而凸显；包含少量TurvyTalk但没有用户概念的事件会增加分数。分数高于零表明TurvyTalk总体占主导地位。

![](img/51caaf34f55bf35295cd6b52b928f8ff_283_1.png)

主导分数表明，实验用户比试点用户（获得的口头反馈较少）更多地使用了TurvyTalk。应强调，图表仅证实了我们的观察；由于受试者数量少且变异性高，统计推断是不合理的。

![](img/51caaf34f55bf35295cd6b52b928f8ff_284_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_284_1.png)

我们还比较了健谈用户与安静用户中TurvyTalk的主导程度。图10显示了每个事件中TurvyTalk减去用户概念计数。尽管总体上健谈受试者中TurvyTalk占主导地位更多，但请注意，当问题案例首次出现时（标题中的冒号，Michalski），健谈受试者会更深地陷入他们的“母语”中。然而，最有趣的一点或许是，在第二次出现时，他们使用了更多的TurvyTalk。

## 语音与指向（假设3）

我们希望找到的一种教学技巧是通过指向来聚焦注意力。这有非语言的优势，从而避免了如何命名某物的问题，尽管它可能信息量较少。我们几乎没有观察到指向的使用（除了任务实际步骤中的明确选择），也许是因为用户不习惯指向除选择以外的事物。在任务2（将论文标题加引号）中，两名受试者确实指向了条目下方标识其为论文或书籍的字段。我们认为收敛原则可能也适用于指向，如同适用于语音一样，这样Turvy可以教用户指向上下文项目。在试点期间，Turvy会指向上下文项目（例如作者姓氏后的冒号）并问“这是重要的吗，我应该寻找这个吗？”但用户没有理解：事实上，他们认为Turvy犯了一个错误（准备复制冒号而不是姓氏），因此我们放弃了这种技巧。当Turvy要求用户“在文本中指向某物”时，如果区分特征不是文本字符串而是属性，他们会犹豫甚至困惑。我们得出结论，Turvy应该提出功能描述。

## 任务与教学难度（假设4）

在设计演示编程系统时，最重要的目标之一是使简单任务易于教学，使复杂任务可教学。尽管我们的研究中无法包含非常复杂的任务，但从任务1（更改文本格式）到任务4（解析姓名）的难度范围相当大。简单任务（1、5）通过演示即可轻松教授。困难任务（3、4）涉及更多的口头描述，用户付出的努力也更高。用户遇到的最棘手的问题是向Turvy解释姓名“Michalski R. S.”已经处于所需格式——几乎是（它需要在姓氏后加一个逗号）。

在会话后的访谈中，所有受试者都表示，他们发现Turvy易于教学，尤其是在意识到Turvy是渐进且持续学习后，因此他们不需要预料所有特殊情况。

我们试图通过对某些言语特征进行内容分析，将用户关于教学Turvy的难易程度的印象客观化。我们将用户告诉Turvy“do the rest”的情况视为高信心指标（下面公式中的C）。正常响应被视为正对照（P）。长时间停顿或类似“umm”的词语表示犹豫（H）。关于Turvy行为含义的问题、口头结巴和困惑表示信心丧失（X）。我们统计了会话中每个20个间隔内的此类事件（再次排除了任务5）。计算“用户信心程度”度量，方法是将计数加权求和，2C + 1P - 2H - 4X，然后通过除以总数C + P + H + X进行归一化。请注意，我们制定这个公式是为了揭示交互跟踪中的问题点：我们选择了使分数偏向负面措施的权重，因此它倾向于强调任何信心的丧失。图11显示了会话中每个间隔的信心水平，对试点用户和实验用户进行了平均。用户处理更复杂模式的事件显然会引起最大焦虑，但随着会话的进行，实验组似乎受影响较小。

我们还比较了健谈用户与安静用户，如图12所示。这个图表的一个有趣特征是，两组在首次遇到棘手案例时，在略有不同的点陷入困惑。安静组在困难出现之前就失去了信心，仿佛预见到了这一点。还要注意，安静用户倾向于告诉Turvy跳过困难案例，而不是解释它。在会话结束时，两组同步，健谈受试者似乎更有信心一些。

如果我们为安静用户与健谈用户计算累进平均度量，则得到图13所示的曲线。这表明安静用户一开始就有优势，可能是因为他们专注于任务且与Turvy的交互较少。健谈用户在从任务2中回答Turvy问题的初始冲击中恢复后，信心慢慢增加。安静用户逐渐失去优势，可能是因为他们学习的TurvyTalk较少（与图10对比）。

![](img/51caaf34f55bf35295cd6b52b928f8ff_285_0.png)

图12. 健谈用户与安静用户的信心程度。

![](img/51caaf34f55bf35295cd6b52b928f8ff_285_1.png)

图13. 安静用户与健谈用户的累积平均信心。





## 一般观察

秘书和计算机科学家使用 TurvyTalk 的能力相同，但所有安静的用户都是程序员。会话结束后，大多数受试者表示，如果 Turvy 在另一个房间并通过电话连接，他们会使用更少的语音。他们说，因为知道 Turvy 是人类，所以更有信心它能理解语音。另一方面，一些用户在最初与 Turvy 交谈时显得有些尴尬，不知说什么，好像真的相信它是一台计算机。此外，大多数用户在会话期间与协调员交谈时，都将 Turvy 称为“它”。

所有实验用户和除一名试点用户外的所有试点用户都表示，如果 Turvy 是真实的，他们会使用它。他们喜欢它逐步学习的方式，也不介意回答几个问题。他们认为，完全靠自己很难提出低级语法描述。他们喜欢 Turvy 在第一次执行操作时描述动作的方式；他们没有注意到它在后续迭代中是静默工作的。

一名试点用户拒绝了可教代理的整个概念，并拒绝与 Turvy 合作。此人认为，用户必须像编写程序一样预先预料模式的所有情况。我们无法诱使用户体验 Turvy。

## 结论

## 进一步工作

鑑于 Turvy 在模拟中的持续成功，下一步是实现它或其部分，以揭示推理模型中所做假设的问题。由于 Turvy 的语音输入在一定程度上超出了当前系统的能力，界面必须更具限制性，引导用户在与特定示例明确相关的上下文中提供简单的关键字提示。在名为 Moctec 的原型中，我们已实现并开始测试系统的一部分，用于指定搜索模式，其界面采用“机制”而非拟人化隐喻 [Maulsby 92a]。

应进一步开展实验，重点关注过程结构的困难（例如，重复序列是表示带有内部分支的循环还是子程序）。Turvy 已在图形和数据库领域进行过试点测试，结果相似，但仍需进一步测试，尤其是关于替换和约束模式的教学。

实验中测试的 Turvy 版本有一些旨在获取更多实验数据的局限性；例如，Turvy 无法在后续任务中重用概念。应扩展推理和交互模型，以解决 Turvy 如何重用模式，以及用户如何命名或调用它们的问题（另见第21章）。一些关于元学习的形式也适用于 Turvy。在当前设计中，某些功能优先于其他功能；这种偏好顺序可以根据实际观察到的相关性频率进行调整。将模式中经常一起出现的功能分块，也将改善 Turvy 的推理。

## 摘要

Turvy 项目始于构建基于机器学习技术的推理模型，我们判断该模型可实现。通过分析推理的关键问题，我们设计了交互模型，即用户和 Turvy 需要相互给出的一组指令以指导推理。然后，我们使用推理模型设计和分析了一组任务，并编写了 Turvy 的行为选项。我们进行了试点会话以完善任务和 Turvy 的行为。然后，我们进行了多次实验会话，收集了视频痕迹并进行了访谈。我们对痕迹进行了内容分析，以证实用户提供的描述。

我们发现，人们可以学习与可教系统进行交流，该系统的背景知识仅涉及低级语法特征。用户通过使用社交技能、模仿 Turvy 的说话方式来学习与 Turvy 交谈。所有用户都采用了基本相同的命令，是我们预测的命令子集；此外，他们使用了相似的措辞。这两个结果表明，基于语音的界面可能既可行又可取。语音正在另一个 PBD 系统 Mondrian 中尝试（另见第16章和第24章）。

我们发现，一旦用户熟悉了 Turvy，教学的难度就与任务的难度相对应。Turvy 没有导致用户困难的特殊功能（与 Metamouse 形成对比）。

“奥兹巫师”方法被证明是快速、廉价地收集定性数据的有效方法。定量结果相当可疑，因为人口规模小且方差大，但最重要的观察结果，例如当某些特殊情况出现时用户焦虑的大幅增加，高度一致。测量结果确实与用户给出的意见一致。

也许这次经历中最重要的方面是设计师以 Turvy 为幌子所接受的“培训”。对测试用户的不适和困惑负有个人责任，这会激发深思熟虑的重新设计！

## 致谢

Apple Computer Inc. 和加拿大自然科学与工程研究委员会资助了这项研究。Apple Computer 的 Richard Mander 和 Shiftei Karimi 帮助设计了实验。Richard Mander 和 Saul Greenberg（卡尔加里大学）担任协调员。我们要感谢测试 Turvy 的人们。

## 附录：形式模型

下面给出了 Turvy 过程和文本模型的语法。记号约定如下：花括号“{ }”表示可选项，星号“*”表示多次出现，小写项或单引号括起来的项是文本常量。因此，‘|’表示花括号是文本中的文字常量。类型说明符用点括起来：例如，“•Pattern•Name”表示 Pattern 的名称，而不是 Task 或 Variable 等的名称。

### 过程

```
Task ::= task Name: {when Context} run Sequence
Context ::= [UserCommand | UserAction | SystemEvent | PatternFound | PatternUpdate]*
Sequence ::= [Loop | Conditional]*
Loop ::= loop Name: repeat ( Sequence )
{LoopCount times | until Context}
LoopCount ::= Number | UserSpecifiesCount
Conditional ::= conditional Name:
Find&Do {else Find&Do}* else TurvyDefaultAction
Find&Do ::= if find •Pattern•Name then do •Macro•Name
Macro ::= macro Name: Command {; Command}*
Command ::= Operation { (demo AppCommand"* ) }
Operation ::= [ ( locate | copy | insert | delete ) •Variable•Name ] |
set property •Property•Name of •Variable•Name to Value
TurvyDefaultAction ::= [TurvyGoTo •Conditional•Name] | TurvyAllDone |
TurvyAskUserForDemo
UserCommand ::= user says UserDefinedCommandWord
UserAction ::= user does ApplicationEvent DataSpecifier
DataSpecifier ::= DataType | DataType in •Pattern•Name !
•Variable•Name
SystemEvent ::= system event •Event•Name
PatternFound ::= pattern •Pattern•Name found
PatternUpdate ::= pattern •Pattern•Name changed
{ to match •Pattern•Name }
```

### 条件的推理规则。

当用户拒绝预测的操作（包括默认操作 TurvyAllDone）时，Turvy 会修复生成该操作的条件，泛化或特化搜索模式，并在必要时添加新分支。推理规则如下。假设用户拒绝了 Turvy 在条件 C 中执行备选方案 X。

- 1. 如果用户的演示与 X 的宏匹配但不与其搜索模式匹配，Turvy 会泛化或特化模式，以便它选择正确的对象。
- 2. 如果演示与另一条规则 R 匹配，Turvy 会特化 X 的模式，并在必要时泛化 R 的模式，以便 R 取而代之触发。如果 R 是当前任务中某个其他条件 K 中的规则，Turvy 会将 C 的默认值设置为 TurvyGoTo K（即，Turvy 应该继续执行任务的步骤 K）。
- 3. 否则，Turvy 会将新规则 N 添加到 C，并特化 X。（请注意，Turvy 不会检查 C 中的其他规则，以确保它们不会与 R 或 N 冲突触发；Turvy 会等到出现此类错误后再尝试修复。）





当没有规则触发且 Turvy 要求演示时，将应用以下规则。

- 4. 如果演示与 C 中的某个规则 R 匹配，Turvy 会概括 R 使其能够触发。
- 5. 如果演示与当前任务中其他条件 K 中的某个规则匹配，Turvy 会将 C 的默认值设置为 TurvyGoTo K。
- 6. 否则，Turvy 会向条件 C 添加一条新规则 N。

句法搜索模式的语法如下。

## Patterns

```
TextPattern ::= pattern Name: PatternExpr* {where Constraints}
PatternExpr ::= Assignment | SubPattern
Assignment ::= (" VariableName := SubPattern ")
SubPattern ::= Disjunct | CountedItem | PatternItem
Disjunct ::= PatternItem | or PatternItem*
CountedItem ::= Number {x | or more | {or |-} Number } PatternItem
PatternItem ::= DefinedItem | Token | StringConstant
DefinedItem ::= VariableName | Delimiter
Delimiter ::= Punctuation | Bracketing | Separator | FormatChange
Separator ::= WhiteSpace | StartOfLine | EndOfLine | StartOfParagraph | EndOfParagraph | StartOfDocument | EndOfDocument
Token ::= Paragraph | Line | Word | Character
Constraints ::= TestExpr (and Constraints)
TestExpr ::= Test( Variable {, Variable}* ) = Value
```

## Turvy

应用领域：通用
预期用户：最终用户

### 用途与用户

### 用户如何创建、执行和修改程序？

### 用户交互

用户至少手动执行一次任务，如有需要可给出口头解释。然后 Turvy 尝试执行任务，在需要时向用户请求帮助和解释。

Turvy 支持增量式开发——用户可以在出现新案例时修改程序。

关于功能和推断的反馈：Turvy 在首次匹配动作时会发出通知；描述搜索模式；描述概括。

### 推断

### 推理：

Turvy 创建的程序是查找与执行对（Find&Do pairs）的集合。对于文本编辑，它可以查找由分隔符界定的带样式文本块形式的模式，并可以基于附近的单词查找上下文。

示例类型：多示例、负示例。

程序构造：变量、循环、条件语句。

### 知识

### 信息类型和来源：

关于形成过程的知识

关于对象的应用特定知识（例如，文本可以具有“斜体”属性）、形成搜索和替换模式，以及应用事件所需的参数类型。

### 实现

机器、语言、大小、日期：Oz 实验，1990 年。

## Graphical History

Toggles-Grids - 1  Age Box - 2  Try Select - 1
Set Fill Color - 1  Text Input Yellow
Set Stroke Width - 1  Text Input
Set Line Color - 1  Text Input Blue  Add Line - 2

# Chimera

![](img/51caaf34f55bf35295cd6b52b928f8ff_292_0.png)

### Chimera 控制面板
基础  选择  形状
变换  获取  设置
历史  文件操作  调试
文本输入：黄色
网格：[ ]  约束：[ ]  快照
重力：[x]  首选点：[x]  对齐：[x]
重力强度：[滑块]
半径：[ ]  删除：[ ]  1/2 [ ]
斜率：添加 [ ]  删除 [ ]  0  90

## MatchTool II

![](img/51caaf34f55bf35295cd6b52b928f8ff_292_1.png)

获取  匹配  控制面板
属性  搜索  替换

## MatchTool II

![](img/51caaf34f55bf35295cd6b52b928f8ff_292_2.png)

获取  匹配  控制面板
属性  搜索  替换  搜索  是  否
对象类 [x]  曲线类型 [x]  形状 [x]
填充颜色 [x]  线条颜色 [x]  线条宽度 [x]
线条样式 [x]  线条连接 [x]  线条端点 [x]
文本字符串 [x]  文本字体 [x]  文本大小 [x]
文本形式 [x]  约束 [x]
全部更改  粒度...  对象级
形状容差：  旋转不变性：  缩放不变性：
极性：  上下文：  排除
固定：  设置：  显示
永久：  固定：  设置：
移动：  设置：  显示
应用

### 宏参数 - 2

宏操作  粒度  0 1 2 3 4 5  可编辑

### 左对齐框

固定  设置  显示
移动：  设置  显示
应用

## Chimera：基于示例的图形编辑

### David Kurlander

人类是优秀的问题解决者，但觉得重复性任务枯燥。相比之下，计算机通常需要被教导如何执行新任务，但随后它们可以在新数据上快速重复这些步骤。鉴于计算机的优势在于其重复执行任务的能力，许多计算机界面要求使用者重复交互步骤多次才能实现其预期目标，这尤其令人沮丧。通过构建可以自动化重复交互步骤的界面，我们可以利用计算机的优势，使这些目标更容易实现。

本文探讨了在用户界面中自动化重复的几种新技术。界面中的重复可以局限于特定会话，也可以更具全局性，跨越多个会话甚至多个用户。在多个会话中重复的任务往往比单个会话中遇到的任务更具一般性。因此，全局重复通常是因为界面缺乏针对常用功能的命令，而局部重复通常解决的是较不一般性的问题。此处讨论的技术解决了这两种类型的重复。通过在应用程序中融入自动化重复的新技术，应用程序设计师使应用程序更具可扩展性。可扩展性很重要，因为它使用户能够为经常执行的任务自定义应用程序，从而提高效率。有经验的用户或具有特定技术技能的用户，也可以将其知识封装成其他人可能调用的形式，从而惠及整个用户群体。

## 领域：图形编辑

由于用户界面中的重复通常是应用程序特定的，我选择主要关注一个特定领域：图形编辑。此处描述的技术是为基于对象的 2D 插图系统开发的，类似于 MacDraw 和 Adobe Illustrator，尽管其中一些技术也适用于 3D 编辑和其他领域。图形编辑器是这项研究的合适关注点，因为它们可用于许多不同的任务，例如构建技术插图、组织结构图、网络图、流程图和建筑图纸。由于这些编辑器有多种用途，因此有真正的需求允许个人为其特定任务定制系统。

图形编辑还涉及不同类型的重复，使其成为这项工作的有趣目标。通常，对一组对象的形状或图形属性进行重复更改是有帮助的。图形编辑任务有时要求以重复的方式布置对象。在单个场景或多个场景中，可能需要多次建立相同的几何关系。每当对象被操作时，某些几何关系可能需要重新建立。任意对象变换或操作可能需要应用多次。此处描述的技术有助于实现这些类型的重复。

还有许多其他原因使图形编辑成为这项研究的理想领域。由于图形编辑是一种常见的应用，许多人都很熟悉，因此此处提出的想法希望能引起广泛兴趣，并可能非常有用。通过选择其他研究人员也使用过的领域，我可以将我的方法与其他人的方法进行比较和对比。图形编辑只是涉及在电子页面上放置工件的众多任务之一。其他应用程序，如页面布局、界面编辑和 VLSI 设计也将此作为组成部分，此处描述的技术可直接应用于它们。事实上，在 Chimera 中，这些技术可用于构建界面以及插图。

在此处提出的所有新技术中，用户至少部分地通过展示示例来指示所需的重复。因此，这些方法都是基于示例或演示式的技术，用户向应用程序提供所需任务的示例，应用程序使用此规范在其他示例上执行类似任务。

或者，用户可以编写程序来执行所需的重复，但这有几个缺点。首先，这要求用户懂得编程，而许多计算机用户缺乏这项技能，特别是使用图形编辑器等基本、普及的程序的用户。其次，即使用户有编程经验，他们可能不熟悉编辑器的扩展语言或库接口。第三，编程任务与图形编辑器等应用程序中执行的任务非常不同，切换到编程思维需要进行心理上下文切换。

相比之下，使用演示式技术更接近于使用原生应用程序。演示式技术对任何已经具备使用应用程序界面技能的人都是可访问的。例如，Halbert 描述了一种演示式技术，即通过示例编程，定义为通过应用程序自身的界面来编程应用程序（第 5 章）。常规编程技能要么不必要，要么需要的更少。演示式界面还具有优势，即抽象是使用具体示例指定的，因此那些在处理抽象方面有困难的人可能会发现这些界面更易于使用。

然而，对于单个具体示例，存在许多可能的抽象或解释，因此必须有一种方法来解决这种歧义。演示式系统通常通过使用启发式方法来选择最可能的映射，或要求用户明确选择特定映射来处理此问题。此外，由于很少有演示式技术是图灵等价的，有时有些有用的抽象无法使用这种方法指定。编程仍然是指定许多复杂扩展的最简单方法，在可预见的未来也将如此。然而，有许多扩展可以在不编程的情况下表达，此处的目标是识别这些扩展的类别，并开发新的演示式技术来表达它们。





## Chimera

为了测试本章中包含的想法，我构建了 Chimera 编辑器系统。Chimera 实际上是一个编辑器框架或基底，其中嵌入了其他编辑器模式。目前 Chimera 中存在三种不同的编辑器模式：用于编辑图形、界面和文本的模式。下一节中介绍的方法已实现，使其在图形模式和界面模式下均可工作。Chimera 的图形模式和界面模式都非常完整，并广泛涵盖了此类编辑器中可能需要的原语和命令。Chimera 的图形模式可以创建和操作框、圆、椭圆、线条、文本、圆弧、Bezier 曲线、自由手绘曲线、beta 样条线和基数样条线（循环和非循环）。界面模式可以编辑窗口、命令按钮、单选按钮（互斥和非互斥）、菜单、复选框、水平和垂直滑块、应用程序画布、滚动条、标签、滚动列表、文本控件、文本编辑器、图形编辑器和迷你缓冲区。Chimera 的所有界面都是在 Chimera 中生成的。图形编辑模式和界面编辑模式各拥有约 180 个命令（其中大部分是共享的）。

以下各节介绍了五种新的基于示例的技术，用于自动化图形编辑器交互中的重复操作。这些技术包括：图形查找和替换、基于约束的查找和替换、来自多个快照的约束、可编辑的图形历史记录以及基于示例的图形宏，并附有使用示例。所有图形均由 Chimera 的 PostScript 输出生成，每个描绘技术演示的图形均由系统在真实示例上运行生成。有关此材料的更详细讨论见其他文献 [Kurlander 93]。还可获得一盘录像带，展示了这些技术在 Chimera 中的交互式演示 [Kurlander 92a]。

## 图形查找和替换

在单个插图中，形状常常重复多次。同样，许多插图包含相同的图形属性，例如特定的填充颜色或线条样式，重复多次。当需要更改其中一致属性之一时，任务可能会非常繁琐，因为这些修改需要在整个插图中进行。图形查找和替换是一种用于自动化此类任务的技术。文本编辑器的用户早已熟悉文本查找和替换的实用性，而图形查找和替换旨在成为其在图形编辑器中的类比。

图 1. 在 Chimera 中绘制的网络图。

![](img/51caaf34f55bf35295cd6b52b928f8ff_297_0.png)

图 1 显示了一个由 18 个终端、一台磁带设备、一个文件服务器和一个计算服务器组成的计算机网络的简单图表。网络管理员决定用工作站替换所有常规终端，并希望以最小的努力更新图表。一种方法是删除每个终端的绘图并用工作站绘图替换它，但这会很重复。由于艺术家没有将构成终端的所有图形原语组合在一起，并且没有预定义的终端对象，这种方法将特别繁琐。另一种方法是使用图形查找和替换。

图 2. 包含将终端绘图更改为工作站的查找和替换规范的 MatchTool 2 窗口。

![](img/51caaf34f55bf35295cd6b52b928f8ff_298_0.png)

Chimera 的图形查找和替换实用程序称为 MatchTool 2，如图 2 所示。窗口顶部有两个完全可编辑的图形画布，可以在其中绘制或复制对象。左侧窗格包含搜索对象，右侧窗格包含替换对象。与纯文本查找和替换不同，图形对象有许多属性可以参与查询并被替换修改。例如，我们可能只想搜索特定对象类或具有特定线条宽度的对象，并替换这些属性或其他属性。在查找和替换窗格下方和左侧是图形属性行，后跟复选框。第一列复选框指定搜索窗格中对象的哪些属性必须存在于每个匹配项中。在替换期间，第二列指定替换窗格中对象的哪些属性将应用于匹配项。在这里，我们在两列中几乎检查所有图形属性，因为我们想要匹配和替换所有这些属性，然后按 ChangeAll 按钮。图 3 显示了结果场景。

图 3. 应用图 2 的图形查找和替换规范后的图 1 网络图。所有终端均已替换为工作站。

![](img/51caaf34f55bf35295cd6b52b928f8ff_299_0.png)

由于查找和替换窗格包含作为规范一部分的示例对象，因此此技术是基于示例的。这些对象代表大量潜在的匹配项和替换项，而由用户显式设置的复选框列指示这些对象应如何为查找和替换规范进行泛化。请注意，这些插图包含的重复不仅限于终端和工作站的重复出现。许多对象中使用了相同的填充颜色，我们可以通过几次查找和替换迭代使插图变暗或变浅。文件柜的抽屉、中间抽屉中的文件、磁带卷上的三角形孔以及磁带机上的按钮形状都是可以使用图形查找和替换轻松修改的重复形状。事实上，图形查找和替换在此证明很有用，用于增加数字 LCD 显示屏段所组成的所有多边形的直径，因为它们在初步绘图中太窄了。如 [Kurlander 88a] 中所述，图形查找和替换还适用于许多其他应用，例如生成由图形语法产生的重复形状、填充图形模板以及使用图形 grep 实用程序在多个文件中搜索形状。

## 基于约束的查找和替换

如上一节所述，图形查找和替换缺乏一项重要功能：它可以用于查找和更改对象的完整形状，但不能更改单个几何关系。如果搜索考虑形状，则每个斜率、角度和距离都很重要。同样，在执行基于形状的替换时，替换项从替换窗格中的对象接收其完整形状。但是，有时搜索匹配几个特定几何关系的对象并更改其中一些关系很有用。例如，我们可能想要查找几乎连接的线条并将其连接。线条之间的角度对搜索不重要，长度也不重要。我们还可能希望保持某些几何关系不变，例如线条远端端点的位置。为了执行此类任务，图形查找和替换的一种扩展（称为基于约束的查找和替换）很有用。

基于约束的查找和替换规范可以在查找和替换模式中包含约束。查找模式中的约束指示每个匹配项中必须存在哪些关系，而替换模式中的约束指示在匹配项中应建立哪些关系以及哪些关系应保持不变。例如，考虑上述连接几乎连接的线条的任务。此任务的查找和替换窗格如图 4 所示，包含以 Chimera 中可视化表示的图形对象和约束。图 4a 中的查找窗格包含两条线条，其端点通过 0 英寸距离约束连接。请注意，这些端点并不遵守此约束。搜索的容差由示例提供——所有端点至少如此接近的线条对都将匹配该模式。查找模式以图形方式显示对象可以偏离指定关系多远而仍然匹配。

图 4b 中的替换模式包含两种不同类型的约束。第一个约束（也出现在查找窗格中的距离约束）指示线条应由替换项连接在一起。





![](img/51caaf34f55bf35295cd6b52b928f8ff_301_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_301_1.png)

图 4. 用于连接近似连线的基于约束的查找替换模式。(a) 查找窗格；(b) 替换窗格。

然而，在替换窗格中还有另外两个约束，标记为 c*，在执行此更改时将匹配的远端顶点固定在其原始位置。

图 5 展示了将此规则应用于 W 的粗略绘图后的结果。图 5a 中的所有线段都是近似连接的，因此在替换后变为精确连接，如图 5b 所示。基于图形和基于约束的查找替换规则都可以收集在规则集中并存档。规则可以应用于静态场景，也可以在绘制和编辑场景时动态扩展。基于约束的查找替换提供了一种在图形场景中反复建立特定几何关系的手段。如 [Kurlander 92b] 所讨论，此技术可用于多种场景转换，包括插图美化，但与其他能够进行插图美化的图形编辑器不同，Chimera 允许最终用户使用演示技术在无需编程的情况下定义美化规则。

![](img/51caaf34f55bf35295cd6b52b928f8ff_301_2.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_301_3.png)

图 5. 新规则的应用。(a) 替换前的场景；(b) 替换后的场景。

与上一示例一样，基于约束的查找替换可用于推断静态场景中特定约束的预期存在。通常，静态场景不包含足够的信息来推断所有所需的几何约束。由于这些约束控制对象之间相互移动的方式，通常通过确定场景对象移动时哪些关系保持不变来推断约束的存在，这往往更容易。另一种新技术，即来自多个快照的约束，正是这样做的。给定场景的几个有效配置或快照，此技术确定在所有快照中都满足的约束，并实例化这些约束。初始快照完全约束场景。后续快照从约束集中删除其他约束。几何约束通过自动保持场景对象之间所需的几何关系，使图形编辑更加容易。然而，使用图形编辑器的人通常很难找出需要实例化的所有有用约束。此技术使用有效场景配置的示例来自动确定这些约束。

图 6. 天平的两个快照。(a) 初始快照；(b) 后续快照。

![](img/51caaf34f55bf35295cd6b52b928f8ff_302_0.png)

例如，图 6a 显示了一个天平的绘图。完成此初始绘图后，用户按下标记为“快照”（Snapshot）的按钮，以指示此插图是场景的有效配置。接下来，用户绕其轴旋转天平的杆臂，并平移每个托盘，使它们仍然连接到杆臂上，从而生成图 6b 所示的插图。用户再次按下“快照”（Snapshot）按钮。系统计算并实例化每个快照中存在的约束。例如，底座保持固定，杆臂绕其轴旋转，托盘保持直立并连接到杆臂。到目前为止，系统推断的所有约束在图形编辑期间都被忽略了，因为约束维护已关闭。

用户打开约束，并移动天平杆臂的一端。天平的各个组件会自动重新配置，如图 7 所示，保持推断的几何关系。

在提供几个快照并操作场景对象后，用户可能会发现系统推断出了所有快照中都存在的非预期约束。如果这些不需要的约束阻止场景对象移动到所需配置，用户始终可以关闭约束，将对象移动到此新配置并拍摄另一个快照。新布局会自动成为有效配置。

通过从多个快照推断约束，Chimera 提供了一种约束规范的替代形式，以替代传统的在插图中显式实例化所有约束的声明式方法。这种约束推断的进一步示例，以及 Chimera 用于从多个快照推断约束的算法，出现在 [Kurlander 91] 中。在插图中使用约束，当需要保持对象之间的几何关系时，可以更轻松地反复更改场景元素，因此这种技术与迄今讨论的其他技术一样，解决了图形编辑任务中减少重复的问题。

![](img/51caaf34f55bf35295cd6b52b928f8ff_303_0.png)

图 7. 当移动杆臂一端时，系统生成的天平的第三个配置。

## 可编辑的图形历史记录

减少许多应用程序中重复工作的另一种方法是保存执行过程中的所有操作，并允许用户选择一组这些操作来重新执行或重做。选择要重做的操作有几种方法。有些应用程序将重做限制为最后执行的操作；其他应用程序要求这些操作在特殊的录制模式下执行。其他系统检测重复并自动提取重复的元素本身 [Cypher 91]。另一种方法是提供一个可理解的历史记录表示，用户从中选择要重做的操作序列。

文本命令历史记录易于表示——文本行可以依次一个接一个地排列。然而，图形用户界面应用程序的历史记录带来了特殊的挑战，因为颜色和线条样式等图形属性必须以用户可理解的方式表示，而位置等几何特征对于命令的解释变得重要。此处讨论的另一种技术，即可编辑的图形历史记录，是图形用户界面中命令的一种表示。

可编辑的图形历史记录使用漫画分镜隐喻来描绘图形用户界面中的命令。命令分布在一组面板中，这些面板显示界面的图形状态随时间变化。这些历史记录使用与界面相同的视觉语言，因此应用程序的用户应该能够轻松理解它们。例如，考虑图 8 中包含两个框和一个箭头的插图。其构建过程中生成的历史记录如图 9 所示。虽然图 9 似乎包含两个历史记录窗口，但该图实际上显示的是单个窗口的两次连续滚动。

第一个面板描绘了从编辑器控制面板打开网格。命令名称（Toggle-Grids）出现在第一个面板上方，面板本身显示了用于调用命令的复选框。第二个面板显示了使用 Add-Box 命令在编辑器场景中创建的一个框。

![](img/51caaf34f55bf35295cd6b52b928f8ff_304_0.png)

图 8. 一个简单的图形场景

![](img/51caaf34f55bf35295cd6b52b928f8ff_304_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_304_2.png)

图 9. 生成图 8 的可编辑图形历史记录。

在第三个面板中，选中了框，将一种颜色（黄色）键入文本输入小部件，并调用 Set-Fill-Color 命令。该面板被拆分以显示控制面板和编辑器场景的部分内容。接下来的面板显示矩形的描线宽度和线条颜色的变化，在矩形旁边添加一条线，以及在第一条线上方添加两条线以创建手绘箭头。下方的滚动窗口在其四个面板中显示将框添加到场景、将箭头拖动到框、旋转箭头使其基部与第一个框对齐，最后拉伸箭头的基部以到达第一个框。

采用多种策略使历史记录更短、更易于理解。多个相关操作合并在同一面板中。例如，图 9 的第三个面板包含两个操作：一个用于选择场景对象，另一个用于更改所选对象的填充颜色。每个面板的标签指示它代表的命令数量。我们可以将高级别面板展开为低级别面板，反之亦然。此面板展开为图 10 的第三个和第四个面板。为了使历史记录面板不那么杂乱，每个面板仅显示参与其操作的对象，加上附近的场景上下文。面板中的对象根据其在解释中的角色以特定样式呈现。默认情况下，Chimera 通过浅化颜色来弱化上下文对象，而参与操作的对象正常显示。在第一个面板中，网格复选框及其标签很重要，并且因为所有其他控制面板小部件都被弱化，所以它们非常突出。

![](img/51caaf34f55bf35295cd6b52b928f8ff_305_0.png)

图 10. 图 9 所示历史记录的开头，其中图 9 的第三个面板已展开，并选中了三个面板以供重做。





![](img/51caaf34f55bf35295cd6b52b928f8ff_306_0.png)

图 11. 在历史记录面板中原位添加的操作，用于绘制更精美的箭头。

可编辑的图形历史记录可用于查看会话中的操作，以及撤销或重做这些操作序列。例如，我们希望将设置填充颜色、描边宽度和线条颜色的命令应用到上方矩形上，这些命令原本是针对下方矩形的。我们在历史记录中找到相关面板并选中它们。在图 10 中，我们选中了第四至第六个面板。面板选中状态以黑色背景上的白色标签指示。我们未包含描绘原始矩形选择的第三个面板，因为我们希望将这些命令应用到不同的对象上。选中上方矩形后，通过执行 Redo-Selected-Panels 命令原样重放这些命令，顶部矩形会相应发生变化。

![](img/51caaf34f55bf35295cd6b52b928f8ff_306_1.png)

图 12. 图 8 所示场景，在本节所述修改之后。

可编辑的图形历史记录通过形成重做设施的接口，减少了 Chimera 中的重复操作。Chimera 还具有一种机制，可在历史记录的任何位置插入新命令，以一种更微妙的方式减少重复。历史记录可以设为可编辑，这会将每个静态面板替换为图形编辑器画布。可以编辑面板并调用命令，将这些更改传播到历史记录中。要在历史记录中间插入新命令，系统会撤销后续命令，执行新命令，然后重做旧命令。由于正在执行重做，重复操作被自动化。例如，我们使面板可编辑，并修改图 9 第一行的最后一个面板，以绘制更精美的箭头并更改箭头底部的宽度。新面板如图 11 所示。我们修改此历史记录面板，而不是直接修改编辑器场景，因为此时箭头仍与网格轴对齐，稍后更改会更加困难。将这些更改传播到历史记录会产生图 12 所示的新场景。[Kurlander 90] 对此历史记录表示法进行了更详细的阐述。

## 按示例的图形宏

上一节讨论的基本重做操作有限，因为它只能原样回放命令。在一个应用程序上下文中执行的命令序列通常缺乏在其他上下文中执行相同高级功能的通用性。通过在应用程序中演示任务来生成过程的过程称为演示编程，主要挑战之一涉及将演示的命令推广到不同的上下文中工作。另一个挑战是为这些程序提供可视化表示。Chimera 包含一个演示编程或按示例宏组件，它使用可编辑的图形历史记录作为其可视化表示，用于审查、编辑和推广程序，以及报告错误。

![](img/51caaf34f55bf35295cd6b52b928f8ff_307_0.png)

图 13. 图形历史记录，显示创建两个矩形，并将顶部矩形与底部矩形左对齐。

例如，考虑一个编辑任务，我们要将两个矩形左对齐。步骤在图 13 的图形历史记录中捕获。最初我们创建两个矩形（面板 1 和 2）。接下来，我们打开 0 度和 90 度斜率对齐线（面板 3 和 4），并选择底部矩形的左上角（面板 5）和顶部矩形的右下角（面板 6）来生成这些线。最后，我们选择顶部矩形，并将其拖动直到它与两条对齐线的适当交点对齐（面板 7）。

稍后，我们意识到这些操作通常很有用，并决定将它们封装在宏中。无需在特殊学习模式下重复操作。我们浏览历史记录，找到相关面板，并执行命令将它们转换为宏。在这里，我们选择所有面板，除了显示 Add-Box 命令的面板，因为我们希望将框作为宏的参数。宏生成器窗口出现，包含在历史记录窗口中选中的面板。

下一步，我们选择宏的参数。为此，我们使面板可编辑，这允许选择面板中的对象。我们选择每个参数的一个实例，为其命名，并调用 Make-Argument 命令。这会在历史记录开头追加参数声明面板。在这里，我们从一个面板中选择左下角的矩形，将其命名为 "fixed"，因为它不会移动，并执行 Make-Argument。我们对另一个矩形做同样的操作，但将其称为 "moved"，因为这是被平移的矩形。

![](img/51caaf34f55bf35295cd6b52b928f8ff_308_0.png)

图 14. 宏生成器窗口，包含用于将两个矩形左对齐的宏。

图 14 显示了生成的宏生成器窗口，其中包含刚刚创建的参数声明面板。

接下来，我们执行一个命令，根据内置启发式选择所有命令的默认推广。用户可以查看和更改这些推广。最后，我们选择在另一组矩形上调用此宏。宏调用窗口出现，允许我们设置和查看参数。我们在示例场景上测试此宏，它按预期工作。第 15 章讨论了可编辑的图形历史记录支持宏定义过程的许多方式。

## 协同效应

上一节讨论的技术自动化了几种不同类型的编辑器重复操作，虽然它们乍看之下可能无关，但实际上它们以协同关系组合成一个连贯的整体。图 15 是一个图，五种技术表示为节点，边表示哪些组件相互关联。左侧的边显示 Chimera 中当前相关的组件，右侧的边显示未来可能建立的其他关系。

下面列出了组件之间的现有关系：

- 基于约束的查找和替换是图形查找和替换的扩展，允许查找和更改几何关系。
- 基于约束的查找和替换从静态场景中推断约束。来自多个快照的约束推断动态场景中的约束，因为静态场景通常包含不足的信息。

![](img/51caaf34f55bf35295cd6b52b928f8ff_309_0.png)

图 15. 五种技术之间的关系。左侧边表示现有关系，右侧边表示潜在关系。

- 可编辑的图形历史记录构成了 Chimera 按示例宏功能的可视化表示。
- 图形查找为按示例宏提供了迭代构造。系统可以针对符合给定图形描述的所有对象执行宏。

接下来列出了可能链接组件的关系：

- 图形查找可由系统用于查找唯一场景对象，以充当图形历史记录面板中的地标。图形查找和替换操作也可以在图形历史记录中表示。
- 基于约束的查找和替换操作可以在图形历史记录中表示。
- 基于约束的查找和替换可用于定义宏系统可理解的更高级语义操作。例如，使用基于约束的查找和替换，我们目前可以定义一条规则来平分所有近似平分的角。当系统看到一个角正在使用低级命令进行平分时，它可以假设命令序列的一种可能推广是角平分。
- 来自多个快照的约束推断可以在图形历史记录中表示。
- 来自多个快照的约束推断可用于查找图形宏期间哪些约束是不变的，并且可以强制执行这些不变量。

组件之间的关系众多，有趣的是，如果不是因为图形查找和替换与来自多个快照的约束之间缺少边，图 15 将是一个完全图。

## 致谢

Steven Feiner 在此研究期间指导了我，并提出了许多有用的建议。Eric Bier 与我合作开发了图形查找和替换，并向我介绍了图形编辑的奇妙世界。此研究部分由 IBM Watson Research Center 的一项资助资助。





## Chimera — MatchTool 2

应用领域：图形编辑和界面编辑

预期用户：最终用户

### 用途和用户

### 用户如何创建、执行和修改程序？

### 用户交互

MatchTool 2 自动化重复的查找和替换任务。用户在查找窗格中绘制（或复制）一个有效匹配的示例，然后在替换窗格中绘制（或复制）一个展示所需更改的示例。通过设置复选框，用户指定查找和替换窗格对象的哪些属性是重要的。还可以设置其他参数，例如缩放和旋转不变性，以进一步控制查找和替换过程。

用户可以通过编辑约束来在查找和替换模式中指定相关的几何特征和公差（在 Chimera 编辑器中，对象可以用约束来描述）。

用户可以创建多个规则，并在任意时刻使其中任何子集处于活动状态。每当其查找模式的实例出现时，活动规则会自动触发。

### 关于功能和推断的反馈：

查找和替换模式在 MatchTool 2 中以图形方式定义和显示。查找和替换窗格是 Chimera 编辑器的实例，可以使用其内置的约束设施来呈现约束的图标视图。

### 推断

推断：无。用户编辑数据描述、图片和约束。

程序构造：重复的查找和替换规则。

### 知识

### 信息类型和来源：

约束类型包括距离、斜率、角度等。

### 机器、语言、大小、日期：

### 实现

Chimera 运行在 Sun Sparcstations 上，基于 PostScript 的 OpenWindows 系统下。代码是 Common Lisp、C 和 PostScript 的混合体。MatchTool 2 是 3K 行带注释的 Common Lisp 代码（不包括约束求解器）。最初的图形搜索工具建于 1987 年。约束是在 1991 年添加的。

### 显著特性

MatchTool 2 可用于对图形属性、形状和几何关系进行重复更改。它可用于创建由图形语法定义的形状，并执行最终用户定义的场景美化。

## Chimera — 来自多个快照的约束

### 用途和用户

应用领域：图形编辑和界面编辑

预期用户：最终用户

### 用户交互

### 用户如何创建、执行和修改程序？

用户创建不同配置下场景的两张或多张图片，并对它们进行“快照”。系统确定对象的哪些几何特征始终保持不变；这些特征被推断为约束。当用户将来移动场景的部分时，这些约束会自动调用。要消除一个约束，用户只需移动受约束的部分并再次拍摄快照。无需添加约束，因为系统会记住所有快照中保持成立的关系。

### 关于功能和推断的反馈：

推断的约束可以显示为附加到受影响部分的图标，并可以通过操作启用约束的对象来测试其效果。

### 推断

### 推断：

系统通过丢弃不适用于所有示例的约束来进行泛化。

### 示例类型：使用多个示例。

### 知识

### 信息类型和来源：

快照机制可以推断 Chimera 中包含的所有几何约束，这是一组基于在其他编辑器中已被证明有用的约束的集合。推断纯粹基于场景的几何，不依赖于描述图形语义的领域知识。

### 实现

### 机器、语言、大小、日期：

Chimera 运行在 Sun Sparcstations 上，基于 PostScript 的 OpenWindows 窗口系统下。代码是 Common Lisp（25K 行）、C（3K 行）和 PostScript（2K 行）的混合体。其中，用于从多个快照推断约束的代码约为 2K 行 Lisp 代码，Chimera 的其他通用约束支持为 2K 行 Lisp 和 1.5K 行 C（这些数字包括注释）。1990 年。

## 勾股定理

| 项目 | 数值 |
|------|-------|
| 正方形 a 的面积 | 0.89 平方英寸 |
| 正方形 b 的面积 | 2.13 平方英寸 |
| 正方形 a 的面积 + 正方形 b 的面积 | 3.02 平方英寸 |
| 正方形 c 的面积 | 3.02 平方英寸 |

![](img/51caaf34f55bf35295cd6b52b928f8ff_314_0.png)

## 科赫边缘草图

![](img/51caaf34f55bf35295cd6b52b928f8ff_314_1.png)

### 4/正方形（按边）

```
*Given:
1. Point [A]
2. Point [B]

*Steps:
1. Let [j] = Ray from Point [A] thru Point f
2. Let [k] = Perpendicular to Ray [j] thru P
```

## 几何画板：通过几何编程

R. Nicholas Jackiw 和 William F. Finzer

### 引言

思考关系：“克拉克是珍妮特的朋友”，“图片固定在墙上”，“米切尔山比克林曼穹顶高一百英尺”。关系知识是解决问题的关键。向计算机学习环境提供关系知识，使计算机能够成为解决问题过程中的有效伙伴。此类环境设计中的核心问题涉及如何向计算机告知与手头问题相关的关系，以及计算机如何利用这些关系。

此处考虑的一个特定问题解决领域是——欧几里得几何。在此领域中，关注的对象是点、线和圆，而此领域中的关系是空间关系；例如，“垂直于”，“在……的交点处”和“半径等于”。我们探索了以视觉和演示方式表达几何关系的过程。我们称此过程为“草图绘制”，并通过它发展出“空间编程”的概念。

## 草图中有什么？

![](img/51caaf34f55bf35295cd6b52b928f8ff_316_0.png)

图 1. 一个带有构造中线的三角形。

图 2. 原始三角形的顶点已被拖动到三个不同的位置。

此处考虑的特定应用程序是 The Geometer's Sketchpad$^1$，这是一个用于探索几何的环境，目前正在数千所高中数学课堂中使用。GSP 持续开发的主要目的是解决围绕几何学习的现实问题。令人惊讶的是，这种实用导向导致了一个理论上有趣的概念：用户通过演示进行编程。因为在 GSP 中，几何内容领域和空间编程领域之间没有区别，使用它的学生将编程视为核心活动。程序员和用户之间的区别消失了；两者合而为一——即学生。

画一个三角形。在每条边的中点处放置一个点。将中点与它们相对的顶点连接，形成中线。草图看起来类似于图 1 所示。

请注意，三条中线似乎都经过一个点。这是否总是成立？人们希望调查这一猜想——即三角形的中线在一个公共点相交——而不必从头开始绘制新草图。原始草图应体现点和线之间的所需关系，以便草图可以动态修改且关系保持不变。GSP 提供了此功能。

![](img/51caaf34f55bf35295cd6b52b928f8ff_316_1.png)

在 GSP 中绘制的三角形是一个 *示例* 三角形——无数可能三角形中的一个。三角形的边被隐式约束为在顶点处相互连接。使用菜单命令，可以显式 *构造* 每条边的中点。最后，中线被约束为始终连接顶点和相对中点，同样作为隐式关系断言

$^1$ 伊万·萨瑟兰的里程碑式程序 *Sketchpad*（Sutherland 65）对本程序产生了主题影响。*The Geometer's Sketchpad*（Jackiw 92）在本文中统称为 GSP。





通过绘制线条的行为。生成的草图的组件可以被拖动，所需的关系将保持不变。

图 2 显示将其中一个顶点拖动到几个不同点的结果。三条中线重合的猜想在每种额外情况下似乎都成立。在计算机屏幕上，动态拖动顶点时，人们会看到该猜想对大量三角形都成立。这种令人信服的视觉演示并非对猜想的证明。可能存在低于屏幕分辨率的不重合情况，或者可能存在未被检查的特殊情况三角形。在许多情况下，人们自然会想知道为什么某个特定猜想应该成立，或者去寻找反例；也就是说，人们被引入到证明或反驳猜想的过程中。

几个技术定义将有所帮助。GSP 中的所有对象都存在于依赖图中，即有向无环图。构造中的“给定”对象（如前例中的点 A、B 和 C）是“自由节点”，即没有弧指向这些节点。以某种方式受到约束的对象，例如三角形边的中点，是“依赖节点”。它们是所依赖对象的“子节点”——即它们的“父节点”。草图由一个或多个由约束系统联系在一起的对象集合组成。图 3 描绘了图 1 和图 2 构造的内部约束表示。使用 GSP 的学生对其中一些术语有了非正式的理解，尤其是自由、父节点和子节点。更重要的是，他们开始理解几何构造如何由依赖系统定义。

![](img/51caaf34f55bf35295cd6b52b928f8ff_317_0.png)

图 3. 图 1 中对象的依赖图。自由对象显示为双圆节点。除了由虚线箭头指示的约束外，所有约束均由绘制行为隐式断言。大写标签表示 GSP 点；小写标签表示线段。

## 草图即编程

在 GSP 中构建草图就是编程，其直观含义是构建一个将输入映射到输出的功能系统。草图中未受约束的元素，如前例中三角形的顶点，构成程序的输入或参数。草图各部分之间的关系，例如示例中使用的中点关系，对应于程序的产生语句。在 GSP 中，产生语言的语义由传统的欧几里得构造所支配。

GSP 系统的显著特征来自这样的认识：程序的结构——即其“源代码”——与其输出是同构的。

当学生完成上述示例中重心构造的规范（或编码）时，他或她同时也定位了一个特定的重心。通过操作三角形的顶点（程序的输入），学生生成进一步的输出。重要的是，这些操作是在与构建初始草图相同的领域中执行的，即平面几何对象领域。

程序与其输出之间的这种视觉同一性为我们定义了空间编程一词，并区分了学生在 GSP 中的活动与其他交互式约束求解系统。虽然电子表格可以通过演示来编程，如果首先在单元格中输入有效数据，然后用算术关系“编程”其他单元格，那么编程的领域和机制——指定公式——与程序的输入和输出截然分开。（当今大多数电子表格在其界面中明确了这一区别；即在单元格矩阵中直接输入和读取数据，但在指定单元格的算术产生式时进入特殊用途的模态编辑器。）相比之下，在 GSP 中，程序及其输出是相同的，因此学生的体验并未明确划分为规范和执行模式；程序员与用户之间没有明显的区别。

在图 1 的重心示例中，程序的整个结构是外骨骼式的：所有组件都同样对程序的视觉输出做出贡献。随着程序或 GSP 活动规模的增大，数据私有化和逻辑封装的需求变得越来越明显。（大规模系统最有效的工程实现是通过协调黑盒子系统。）GSP 以一种原始的方式满足这些需求，即允许构造的组件被选择性地隐藏，而不影响它们对其他对象的几何确定。图 4 显示了用于构建正方形的隐藏元素。圆确保 $\overline{AB}=\overline{AC}$。线段 $\overline{AC}$ 和 $\overline{DB}$ 被约束为垂直于 $\overline{AB}$，而线段 $\overline{CD}$ 被约束为平行于 $\overline{AB}$。这些辅助元素被隐藏，以将注意力集中在草图的重要视觉输出上，即正方形本身。

![](img/51caaf34f55bf35295cd6b52b928f8ff_319_0.png)

图 4. 正方形的构造涉及使用辅助组件——一个圆和三条线段——如左侧所示。右侧，辅助组件已被隐藏，并显示了通过拖动点 B 获得的三个正方形版本。

除了引导视觉焦点之外，草图的隐藏元素还允许合成元约束——将可见父对象与子对象关联的复合行为。图 4（圆和线段被隐藏）演示了一个元约束，它将两个独立点（A 和 B）与它们所在边的正方形关联起来。由于任何构造或构造的一部分都可以通过 Macintosh 的复制和粘贴机制复制，此处演示的正方形程序可以被复制并重复使用，以生成所有未来的正方形。在新环境中回收之前的工作，提供了一种原始形式的子程序（在此示例中：给定两个点参数并返回正方形的函数）。由于 GSP 对象既充当控制也充当数据，函数中的隐藏对象与子程序的局部作用域代码和状态相平行。2

2 不应过度推广这一类比。在 GSP 中，每次重新应用正方形函数都将构成一个独立的程序片段，与其他正方形在逻辑上自治。因此，不存在正方形的中央原型，只有许多独立的克隆体。从严格的编程术语来看，正方形更像是一个宏，而不是子程序。

通过构建和使用此类抽象的空间函数，学生可以在保持复杂度相对恒定的同时扩展潜在应用的领域。尽管构建草图的行为是指定逻辑依赖，但我们主要利用几何领域的特性来用“关系”概念取代“依赖”概念。GSP 的许多几何原语都是可逆的；也就是说，它们函数的逆函数也是一个函数。例如，正如两个端点确定线段的位置一样，线段的位置也确定其两个端点。

![](img/51caaf34f55bf35295cd6b52b928f8ff_320_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_320_1.png)

图 5. 光线追踪构造的两个视图。通过最初定义和封装一个定位单个顶点阴影投影的元约束，插图作者避免了必须处理系统（在下方揭示）的全部复杂性。

可逆原语允许学生拖动构造的子节点或依赖节点，GSP 会自动重新计算父节点的新位置。这增加了构造的灵活性，从而极大地扩展了 GSP“程序”中“输入”的概念。在构建了前向链逻辑模型后，可以反转系统的方向性，并从所需输出推理生成该输出所需的输入。如果电子表格允许此类可逆约束，用户在将公司利润编程为成本、销售和销量的函数后，可以输入所需利润，然后审查导致该利润的“输出”业务场景。





考虑通过扩展图1所示的调查来探讨可逆程序逻辑的实用性。在操纵三角形的顶点并开始对其重心提出猜想后，学生可能会问：“当三角形的重心与其外心重合时，三角形有什么特性？”在传统的正向推理编程模型中，人们必须描述一个将两个点（重心和圆心）映射到三角形的函数——这并非简单的圆规和直尺作图。在GSP中，可以通过构造一个圆，将其内接于三角形，并定位三角形的重心来逆向处理这个问题。图6 [left] 说明了这样的构造。这个三角形的重心——一个以初始圆为输入的复杂程序的逻辑输出——然后可以拖动到与圆心重合（如6 [right]所示），证明外心和重心在等边三角形中重合的事实。

![](img/51caaf34f55bf35295cd6b52b928f8ff_321_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_321_1.png)

图6 [left and right]。重心X是圆M构造的高度受限输出。作为对学生重新定位X的响应，GSP重新计算ΔABC的新位置。系统正在被逆向驱动。

GSP的许多约束在逆向时没有唯一的映射。例如，线段确定其中点，但中点并不唯一确定线段。（无数条线段共享同一个中点。）与其禁止对这些约束产物的运动，不如提供启发式选择的逆向函数。例如，给定中点上的运动，GSP会尝试保留中点父线段的长度和斜率。在上图中，交点重心上的运动被逆转为其交叉父线（中线）上的平行运动，然后受中线顶点父线（它们位于圆上）的约束而调节。由于这些启发式方法以明确定义的方式限制了搜索空间，重要的是要认识到，反向程序呈现的解决方案只是众多可能解中的一个。

![](img/51caaf34f55bf35295cd6b52b928f8ff_322_0.png)

图7。(top) A'是A和j的子项。(bottom) 如果其父项A可以被更改，则可以更改A'。

尽管如此，逆向驱动逻辑的能力极大地增强了空间程序的问题解决能力。3

允许拖动受约束对象的内部机制是拓扑排序，用于确定受变换影响的所有图节点（对象）的求值顺序。在静态状态下，表示草图的图描述了子项与其父项之间的单一几何关系，即指向子节点的弧集。图7 (top) 说明了一个子图，将点A'与点A和直线j相关联，例如，如果A'是A在镜像j中的反射，则可能出现这种情况。GSP将常规图形表示法扩展为包含可逆弧。该弧表示双向约束，既有主方向（由7 (bottom)中的深色箭头表示），也有次方向（由较浅的箭头表示）。

可逆弧的主方向指示构造的逻辑依赖关系：A'是A和j的子项。然而，在拖动过程中，如果在节点遍历中先于其任何父项遇到A'，则会考虑弧的次方向。在这种情况下，A'被拖动的自由度被推迟到A上（通过弧AA'的次方向）；也就是说，如果我们能为A找到新位置（且A本身不过度受约束），则可以拖动A'。本质上，我们正在动态（且暂时地）重新排序图，就像抖动树叶子形成新树一样，原来的叶子现在成为根。从学生的角度来看，GSP的表现就像是在同时求解其非线性约束，但速度却与线性规划解相关。

## 调试草图

在草图编程中，错误可以被视为两个或多个对象之间表达不准确或不充分的关系。错误最常发生在新手GSP学生身上，他们很容易绘制出想要的图形，但当拖动自由节点时，对象之间所需的关系就会消失。图8显示了一个有缺陷的草图，无法生成预期的正方形。虽然最初是正方形，但当作者拖动A或B时，正方形就会变形，因为用于约束AB等于AC的圆根本没有被约束为经过B。（查询工具通过给出圆的定义来揭示此问题。）该图——以及导致它的几何步骤——不是构造正方形的有效方法。

学生逐渐认识到绘图与构造之间的区别。适当的构造无论如何拖动都能保持对象之间所需的关系。同时，良好的构造在拖动组件时允许最大灵活性，以便尽可能多地探索构造的各种影响。

由于程序的所有状态都持续存在并可检查，并且草图中的所有逻辑链接都同时转换，调试草图涉及直接从错误的表现出发，沿依赖关系向后推理——朝向其原因。相比之下，在顺序编程模型中，人们会迂回地定位此类错误的源头。一旦错误输出可重现，人们就会重新执行程序，通常会在错误表现（症状）之前的任意状态设置某种形式的断点。如果此断点状态本身也被证明是错误的，人们会再次重新执行，使用更早的断点。如果初始断点状态是“干净”的，人们会将断点向前移动，更接近症状。通过这种试错过程，人们最终会接近症状的原因。相比之下，调试草图要直接得多。由于GSP不依赖顺序的单向执行模型，人们可以直接从症状推理回原因，而无需在错误源之前或错误源与症状之间浏览多余的状态。

![](img/51caaf34f55bf35295cd6b52b928f8ff_323_0.png)

图8。查询工具揭示圆I未被约束为经过点B。操作构造时，错误的性质和原因立即显而易见。

> “Prolog是一种用于解决涉及对象及其对象之间关系的问题的计算机编程语言。”（Coxsin 81）在Prolog中，作为典型的逻辑编程语言，对象之间的关系是逻辑关系；在GSP中，关系是空间的。逻辑编程和空间编程的目标都是允许探索某些关系的潜力，而不是传统编程将输入转换为输出的目标。两种编程都弱化或消除了

## 空间编程/逻辑编程

指令序列的概念。虽然空间编程与逻辑编程之间的类比并不精确，但它们极具启发性。

Prolog中的断言是通过以下事实或规则的文本陈述来做出的：

```
likes(joe,fish).
parent(joe,mary).
sister_of(X,Y) :-
    female(X),
    parent(P,X),
    parent(P,Y).
```

GSP断言是通过在构造对象时应用空间约束来做出的。以文本表示，这些约束可能如下所示：

```
Let point A be the intersection of lines x and y.
Let point B be a random point on circle 2.
Let m be the line perpendicular to segment j
through point A.
```

Prolog中的查询允许用户询问满足某些约束的方法。它们以文本形式表达，例如sister_of(S,mary)。响应以解决方案列表返回：S=jane; S=samantha。在GSP中，学生通过拖动草图的某个组件或多个组件来进行查询。学生要求程序显示所施加约束所提出问题的几何解。这些解在拖动操作期间持续显示。如果没有解，Prolog会回答"no"，而GSP会显示一个警报，解释所选对象无法拖动的原因。

Prolog和GSP都有类似的可逆关系概念。学生可以查询parent(P,mary)、parent(mary,C)甚至parent(P,C)。在GSP中，学生可以通过拖动自由节点的子项来请求解，GSP会计算父项的新位置。例如，图1所示三角形中的线段AC可以被拖动，GSP将计算点A和C的新位置。

Prolog和GSP并不完全可比。Prolog通过使用回溯，可以为给定约束提供多个解，而GSP只能提供一个。Prolog对顺序有隐式依赖——数据库中首先出现的事实和规则在搜索解时首先被使用。GSP完全不依赖指定顺序。此外，由于GSP是em-



嵌入于内容域中，它能够为诸如无法同时拖动多个受制于不可同时满足约束的对象等情况生成有意义的解释。

此处提出的许多编程问题，都由GSP的脚本设施以更传统的术语重新表述。从学生的角度来看，脚本既提供了一种将构造封装为子程序的机制，也提供了一种将特定构造推广为所有类似受约束形式的原型的方法。

可见的草图始终是图表约束所暗示的泛化构造输出的一个*示例*。在单独的视图——脚本——中，可以以语言形式检查草图的约束系统，脱离其坐标化实例化。图9说明了描述三角形中线的脚本。任何构造都可以视为草图或脚本。⁴

⁴如图所示，脚本可以通过类似于传统磁带机的控件进行交互式录制。交互式录制（以及一般的编程演示）中观察到的一个困难是，用户在录制时感到“当众出丑”；仿佛要对程序的规范且无误的演示负责。为解决此问题，GSP还允许用户从草图中事后录制脚本。使用Macintosh剪贴板机制，可以将完成的草图粘贴到脚本窗口中。因此，人们被鼓励在承诺脚本之前先构建、测试和修改——“黑客”——草图。

请注意脚本分为*已知条件*和*步骤*两部分。前一部分描述构造中逻辑上自主（不受约束）的组件；后一部分描述建立在这些已知组件之上的各种依赖关系。描述语言对应于几何教材的词汇。在任何时刻，脚本都可以“播放”到新的已知对象上，重新创建约束系统（很可能在新的坐标配置中）。“带中线的三角形”脚本以三个点作为输入，并生成一个草图，其中三个点彼此相连，并连接到对边的中点。尽管脚本和草图描述的是相同的现象——从不同角度看待构造——但脚本作为宏或子程序，对构造过程是宝贵的辅助。

尽管在理论层面上应强调草图和脚本这两种双重表现形式的等价性，但各自的界面表达明显存在差异。从静态角度看，草图完全强调输出；从动态角度看，它们强调机制，约束在转换过程中表现为类似机械连杆的结构。然而，依赖顺序或“逻辑路径”的表现形式在草图中几乎不存在：自由节点和高度受约束节点之间没有可见的区别，可逆关系（如前所述）的存在削弱了对草图对象进行单一刚性单向“存在链”分层的概念。

## GSP与过程式编程

![](img/51caaf34f55bf35295cd6b52b928f8ff_325_0.png)

图9. 图1中“带中线的三角形”的脚本。

另一方面，脚本精确描述了将某些对象归属于其他对象的依赖关系集，并将构造清晰地划分为独立对象和依赖对象；即参数和输出。正因它们避免可视化草图所代表的特定实例（或一组随时间变化的实例）中的关系，脚本不仅可以将一幅图纸推广为所有相关图纸的构造，还可以自我指称和抽象地描述自身。

在脚本中，抽象具体使用元对象来放宽由单个草图所代表的构造的强类型图像。例如，如果特定草图的一个参数是线段，而只有该线段的斜率而非其有限长度对构造的其余部分有意义，那么该草图构造的脚本表示将引用一个给定的直线对象，而不是给定的线段。在脚本播放期间，学生可以用直线、射线或线段来实例化该参数，所有这些都满足GSP对直线对象的表示。虽然这种抽象方式产生了更通用的脚本，但值得注意的是，在草图的视觉词汇中，抽象的“直线对象”并不存在。

自引用使脚本能够准确描述递归程序，为几何课堂中的许多分形家族打开了大门。“循环”按钮用于指定脚本参数（已知对象）与其输出子集（生成对象）之间的递归关系。这种关系将构造表征为自相似。在草图中呈现脚本时实际使用的递归深度由用户（和可用RAM）在播放期间确定。图10显示了一个简单分形的脚本，以及在现有三角形上播放脚本到三个递归阶段的结果。同样，脚本的语言形式——暗示无底的递归和无限的自相似性——以比草图必然近似的呈现更具分析精确性的方式表征了构造。脚本更好地描述了构造的理想原型，但草图——作为一个可无限重新加工的示例——更容易传达系统的行为。

![](img/51caaf34f55bf35295cd6b52b928f8ff_327_0.png)

图10. 西尔宾斯基垫的脚本展示了递归的使用。

## 未来方向

我们正在进行的研究集中在课堂学生构建的概念结构上，既用于模拟GSP软件的行为，也用于发展他们对“构造”的概念。尽管软件的设计试图强调几何构造的草图和脚本表示的等价性，但我们注意到两种表示的可访问性存在显著差异。年轻学生几乎完全在草图领域工作，只有在极度犹豫后才转向脚本，而年长学生在两者之间来回切换则更加流畅。

因此，我们寻求继续减少草图和脚本之间感知到的分离，以测试这种使用差异是否与软件特有的对草图的偏好有关（即：你首先面对的是草图，而不是脚本；程序是“草图本”，而不是“脚本本”）。如果不是，我们将争辩说，掌握脚本所代表的传统顺序或过程式编程模型，涉及比我们称之为空间编程的功能等效的问题解决方法固有的更高程度的认知复杂性。我们的暂定假设是，空间编程比过程式编程更直观且同样富有表现力。如果该假设被证明正确，下一个问题就变成了：还可以在哪些其他领域构想空间编程解决方案？显然，平面几何非常适合这种特定的演示约束编程形式。我们希望将空间编程的应用探索和扩展到CAD、电子表格、流程图和项目管理等领域。启发式可逆性的重要性在此至关重要，它提供了一种机制，可以将电子表格传统的线性单位成本到利润模型转变为能够回答更广泛用户查询的模型。在此背景下，应进一步探索和利用与逻辑编程的类比。Prolog实现的回溯可能应用于空间编程，因为它可以为约束集生成多个启发式确定的解决方案，而不是GSP目前提供的单一解决方案。

## 结论

整个编程演示行为都可以在一个环境中进行，其中关系系统的规范完全通过空间约束实现。如果这些约束以问题领域的语言自然表达，则可以从问题描述中推断出来，而不需要显式规范。动态转换问题——例如通过在The Geometer’s Sketchpad中拖动——会提供正确受约束的解决方案。在这样的空间编程系统中，示例即程序。





## 几何画板

应用领域：欧几里得几何

预期用户：学生

### 用途与用户

### 用户如何创建、执行和修改程序？

### 用户交互

用户通过进行几何构造来创建程序。也可以开启录制模式并给出一个几何构造示例，随后可以在不同对象的上下文中重播该示例。程序通过将对象拖动到不同配置来调试，以测试其对不同“输入”的行为。约束可以随时添加或删除。

### 程序构造：变量、带参数的过程、递归

### 推理

### 信息类型和来源：

### 知识

关于几何的知识。例如，直线、射线和线段都是“直线对象”。

机器、语言、大小、日期：1991年。

### 实现

## 图形化 UIMS 中的示例宏

Dan R. Olsen, Jr.
杨百翰大学
John R. Quince
苹果电脑公司

# 第 16 章

# 通过示例使用 AI 技术创建用户界面

布拉德·A·迈尔斯
计算机科学系
卡内基梅隆大学

### 2.1.1 文本格式化

图 19：图标题易于处理。

表 3：表格标题示例。

# 第 4 章 演示技术

从示例中学习文本编辑任务：一种过程方法

丹·H·莫
研究与开发，Willowrun Systems，加拿大卡尔加里 T2E 7N9 (403) 275-1600，电子邮件：
mo@qcs.ucalgary.ca

伊恩·H·维滕
计算机科学，卡尔加里大学，加拿大卡尔加里 T2N 1N4 (403) 220-5480，电子邮件：
ian@qcs.ucalgary.ca

## 为动态创建对象开发界面的演示技术

大卫·沃尔伯
计算机科学部
加州大学戴维斯分校
戴维斯，CA 95616-8562

吉恩·费舍尔
计算机科学系
加州理工大学
圣路易斯奥比斯波，CA 93407

## 一篇有三位作者的论文

安德鲁·韦思
贝尔通信研究
444 霍斯巷，房间 RRC 4A-542
皮斯卡特威，NJ 08854

布拉德·迈尔斯
计算机科学学院
卡内基梅隆大学
匹兹堡，PA 15213

作者三
计算机科学学院
卡内基梅隆大学
匹兹堡，PA 15213

## Tourmaline：通过示例进行文本格式化

布拉德·A·迈尔斯

### 引言

我们开发了一种文本格式化程序，它结合了即所见即所得（WYSIWYG）文本格式化程序（如 MacWrite 和 Microsoft Word）的最佳特性，与面向批处理、嵌入式命令的格式化程序（如 troff、TeX 和 Scribe）相结合。我们的格式化程序是 WYSIWYG 的，但除此之外，用户还可以使用编辑器的常规用户界面通过演示来定义样式，以描述文档的各个部分应呈现的外观。这些样式用于与嵌入式命令格式化程序中的宏相同的目的。用户不需要学习像嵌入式命令格式化程序中内置的那样复杂的编程语言。然而，他们仍然可以确保文档的所有部分外观一致，并可以同时轻松编辑所有部分的格式。

对于只想遵循预定义样式表、因此不想创建自己的样式的人来说，此编辑器的使用仍应比传统的 WYSIWYG 编辑器更容易，因为演示技术使创建表格、参考文献引用以及使用他人创建的样式变得更加容易。

某些字处理程序（如 Microsoft Word 4.0）提供“样式”机制。用户选取一段文本并发出“定义样式...”命令。这将弹出一个对话框，显示所选文本的所有属性。用户可以为这一组格式属性命名，然后将其作为一个整体应用到另一段文本上。然而，这种机制过于有限，无法解决问题，因为一个样式只代表一组*单一*的格式命令。图 1 将至少需要 3 个样式，用户必须分别创建和维护它们。（另一个例子是本书的章节标题。）此外，样式机制通常无法插入常规文本，例如单词“Chapter”，因此如果用户希望将所有标题中的“Chapter”更改为“Section”，则必须使用其他机制。

图 1. 一个章节标题，其中包含不同部分的不同格式以及固定单词“Chapter”。

![](img/51caaf34f55bf35295cd6b52b928f8ff_332_0.png)

与本书中大多数其他系统不同，通过示例进行文本格式化系统并不是从用户操作的记录中创建宏。相反，它查看最终结果（所需样式的示例），并从中推断出概括性。创建示例所使用的步骤顺序无关紧要。

此外，与 Turvy（第 11 章）和 TELS（第 8 章）等系统不同，该系统包含关于文档中典型格式的大量知识。而 Turvy 必须通过查看标点符号来获取如何在参考文献中查找作者字段的指令，通过示例进行文本格式化系统则内置了作者字段的概念，因此知道在哪里查找它。使用此领域知识使该系统中的推理更加成功，也更有可能正确。

尽管如此，该系统确实是通过示例工作的，因为它使用启发式方法从格式化的文本示例中推断出概括性。因此，读者不应假设所有“基于示例”或“基于演示”的系统都必须基于宏记录器。

演示技术在我们的文本格式化程序的多个位置中被使用。以下各部分概述了演示的使用方式。

### 设计

### 标题

用户可以键入一个示例章节或小节标题，并对其应用任何所需的格式，如图 1 所示。此示例可以包含特殊词汇，包括“Chapter”、“Section”、“SubSection”或“Appendix”（特殊词汇列表易于更改）、多种不同格式的数字（2、4.3.2、ii、II 等）、分隔符（如冒号、连字符、逗号等）、装饰（如线条和方框）以及其他文本。“其他文本”被假定为标题的参数。用户选择示例标题，并发出“保存样式”命令（参见图 2-a）。该命令提示输入名称，然后调用解析器，解析器尝试猜测示例的各个部分。如果解析中存在任何歧义或问题，系统会向用户提问。由于内容的变化性很小，示例很少出现歧义。但是，如果文本类似于“The 1st 4 Chapters of Computer Graphics”，系统会报告它感到困惑。（它不使用自然语言理解；仅使用简单的模式匹配。）

根据解析结果，系统会创建一个与提供的名称关联的模板。示例将从文档中删除，并替换为基于模板和以示例文本作为参数生成的标题。如果推理正确执行，这不会改变文本的外观，除了数字可能会更新。如果系统猜错了，用户可以使用命令撤销猜测，并提供不同的示例。系统随后将忽略第一个示例。如果用户根本无法让系统正确猜测，标准 WYSIWYG 技术仍然可用。

使用特定样式创建的每个标题都会标记有所使用的样式名称以及各个部分的信息。这些标记使用不可见文本插入文档中，因此在文件写出和检索时会被保留。

当文档写出时，所有模板都会以隐藏格式添加到文档末尾。有一个命令可仅写出样式（而不写出文档文本），因此用户可以轻松通过示例创建样式表。其他命令可用于在文档末尾使模板可见，以防用户想要将其复制到不同的文档或显式编辑它们（但我们不认为这是必要的）。

标题通常使用多级编号方案，因此例如第二章中的小节将编号为 2.1、2.2 等。当用户提供标题示例时，系统必须知道它适用于哪个级别（章位于第 1 级，小节位于第 2 级，子小节位于第 3 级，等等）。这可以由用户显式指定，或者系统将尝试使用各种启发式方法进行猜测。如果示例编号包含多个部分（例如“2.2”），则将样式分配给相应的级别。如果编号只有一个部分（例如“2”），则如果样式包含特殊词汇（例如“chapter”），则使用通常与该词关联的级别。如果无法应用这些规则中的任何一条，则假定编号位于第 1 级。当系统重新编号小节时，每当更改高级别编号时，低级别编号始终会重置为零。

创建样式后，用户可以选取一段文本并调用应用命名样式的命令（参见图 2-b）。这将使用文本作为样式的参数（章节或小节标题），并在文本周围添加模板的其他部分，例如固定词汇和编号。文本的格式也将基于样式进行更改（但应用于文本的任何显式格式命令不会被覆盖，例如，如果用户希望标题中的某个词为斜体。）标题中使用的编号将适当更新。此外，系统会查找所有其他标题并适当更新它们的编号。

不幸的是，在此实现中，无法检测用户何时删除了标题。因此，我们包含一个显式的“重新编号”命令，可以调用该命令来修复所有标题的编号。此命令在打印或保存文件之前自动运行。





图 2. 通过示例创建样式。(a) 用户输入示例，选中它，然后从弹出菜单中选择“保存样式”。系统会提示输入样式名称。稍后 (b)，用户可以选择另一段文本并将此样式应用到该文本上，从而得到 (c)。

# 第 1 章 - 简介

在 troff、Scribe 和 TeX 等文本格式化工具中，用户编写宏过程来指定所需的视觉外观。在所见即所得文本格式化工具中，例如 MacWrite 和 Microsoft Word，格式是通过直接操作文本来指定的。

## 第 1.1 节 - 定义

- 样式
- 保存样式
- 重新编号
- 应用已保存的样式

然而，由于这些系统不可编程，因此丢失了一些重要功能。例如，如果用户想要更改所有章节标题或页面标题的格式和内容，则必须逐个编辑。如果它们是由宏生成的，那么编辑宏定义即可一次性更改它们全部。

## 第 1.2 节 - 相关工作

第一个可编程的嵌入式命令文本格式化工具可能是用于 Unix 的 troff，它具有复杂的宏语言。后来的示例包括 Scribe 和 TeX。第一个所见即所得格式化工具是用于 Xerox Alto 的 Bravo

用户不必将样式应用到选定的文本上，而是可以复制并粘贴现有样式，然后编辑标题的标题部分。在这种情况下，所有章节的编号都将自动更新。

用户也可以随时编辑任何标题。如果用户只想更改参数（标题），则无需做其他事情。要更改模板的格式，用户再次调用“保存样式”命令。如果用户指定了新样式名称，则可以从旧样式创建新样式。但是，如果使用相同的名称，则系统会要求用户确认是否应修改样式模板。未来，我们还计划添加一个功能，用于处理先前定义样式的例外，例如处理恰好位于页面顶部的标题，或参数字符串过长的情况。如果确认，则系统会重新解析样式并创建新模板。使用该样式的所有现有标题都会立即更新。请注意，用户可以选择文档中的任何标题并对其进行编辑以更改样式；无需编辑特殊原型或样式表。此外，编辑可以直接在示例文本上使用标准编辑和格式化命令。

### 表格

表格一直是文档中最难格式化的部分之一。在嵌入式命令格式化工具中，需要复杂的命令。在支持表格的所见即所得编辑器中，例如 Microsoft Word 4.0，表格必须通过许多对话框、标尺和命令间接格式化和构建。

我们开发了一个表格编辑器原型，允许用户以与在纸上绘制相同的方式绘制表格：几道快速的斜线用于线条，将文本输入字段，表格即完成。线条会跳转到合适的位置，从而连接良好，文本始终在字段内对齐（参见图 3）。此外，用户可以绘制一些字段，然后为其余部分输入数据，相同的格式将被应用。使用推理来在绘图过程中自动整齐图像，并在编辑图像时保持适当的关系，这使我们的表格编辑器区别于传统的绘图工具。事实上，使用表格编辑器比使用 MacDraw 等工具要快得多，因为用户不必小心地将线条放在正确的位置。

![](img/51caaf34f55bf35295cd6b52b928f8ff_337_0.png)

如果用户希望某些线条粗一些、某些细一些，或者在某些字段周围绘制双线，可以直接绘制。并非所有字段都必须有周围的线条。如果将独立的字符串放置在图片的不同部分，系统将推断字段。

表格系统使用几条简单规则来推断表格的属性。如果线条靠得很近且相互垂直，则假设它们相连；如果行和列的大小几乎相同，则假设它们完全相同；字符串的位置将根据它们在字段中出现的位置调整为完全居中或两端对齐。如果列的右边缘靠近其中字符串的末尾，则假设列宽为其中最宽条目的宽度，行也是如此。如果编辑字符串，线条将移动。如果右边缘距离最宽字符串很远，或者最宽字符串包含显式回车符，则假设列宽固定，并在必要时在其中对文本进行换行。

图 3. 用户通过绘制示例图片来指定表格。绘制每条线和每个字符串时，它都会吸附到合适的位置。如果选中“说明”按钮，底部窗口将可见，并且它描述了最后一次推理。

由于表格通常的呈现方式有限制，因此表格的推理比传统绘图程序（如 PED [Pavlidis 85]）更有可能正确。所有线条都是水平或垂直的，线条很少悬空，字符串只允许出现在特定位置。但是，系统偶尔也会猜错。与 Peridot（第 6 章）不同，系统会立即执行推理，并提供“撤销猜测”和“再次猜测”按钮。这些按钮可用于删除推理并尝试其他猜测。这种方法更快，并且似乎是合理的，因为第一次猜测比在 Peridot 中更经常正确。关于适当反馈类型的进一步研究正在进行中。

使用示例数据创建表格后，用户可以直接使用它（如果示例数据是真实数据），或将其定义为样式。在这种情况下，系统将允许真实数据的行数和列数与示例数据不同，并根据需要复制示例格式。系统会尽量智能地处理表格中的标题，因此如果数据中似乎未提供标题，则将使用示例标题。此外，如果存在跨多列或多行的标题（如图 3 所示），系统将尝试适当地复制它们。

### 参考文献

在大多数系统中，定义参考文献的格式相当困难。在我们的编辑器中，用户可以通过提供不同类型条目应呈现的示例来指定格式。例如，要定义会议文章的格式，用户可能会提供以下示例：

> [Myers 87] B. A. Myers，“通过演示创建动态交互技术”，CHI+GI 会议论文集。多伦多，安大略省。1987 年 4 月 5-9 日，第 271-278 页。

基于此，系统可以推断所有会议论文集的格式：键应为作者的姓氏，名应缩写并按正序排列，姓名后应有句点，等等。可以提供类似的输入来定义其他类型条目（如书籍或期刊文章）的格式。

驱动参考文献的数据可以来自 Unix Refer 或 Scribe 格式的数据库，例如：

```
@InProceedings(Sketchpad,
    Key="Sutherland",
    Author="Ivan E. Sutherland",
    Title="SketchPad: A Man-Machine Graphical Communication
    System",
    BookTitle="AFIPS Spring Joint Computer Conference",
    Volume=23,
    Year=1963,
    Pages="329-346")
```

这将自动转换为：

> [Sutherland 63] | J. E. Sutherland. "SketchPad: 人机图形通信系统," AFIPS 春季联合计算机会议。1963 年。第 329-346 页。

或者，用户可以通过使用完整格式输入条目来创建参考文献数据库。拥有参考文献数据库使系统能够使用不同的格式创建参考文献，例如：

- 3. Sutherland, I. E. SketchPad：人机图形通信系统。AFIPS 春季联合计算机会议，（1963），329-346。

### 其他部分

与章节和小节标题类似，页面页眉和页脚、目录和索引条目、图片标题、项目列表，甚至普通段落的缩进和间距，都可以通过演示来指定。用户只需提供所需格式的示例，系统就会尝试猜测适当的样式信息。

由于任何推理系统有时都会猜错，因此系统提供适当的反馈非常重要，以便用户确信自己处于控制之中并知道系统在做什么。演示式格式化工具研究的一个重要组成部分是确定适当的反馈形式。





如果选中“Explain”按钮（图 3），则表格子系统中的所有推理都会报告给用户。还有可用于撤销和尝试其他猜测的按钮。在书目子系统中，会弹出一个显示推断格式的窗口。用户可以移动标签并在必要时编辑定义。然而，在标题子系统中，目前没有为用户提供反馈，尽管我们正在考虑一个类似于书目所用的窗口。未来研究将致力于评估所有反馈的最佳形式。

## 状态与未来工作

格式化程序的标题部分已实现两次。第一次使用了 Ness 语言（Hansen 90），它是 Andrew 环境中 "ez" 所见即所得文本编辑器的一部分 [Morris 86]。这是本文讨论并在图 2 中展示的版本。Ness 是一种支持文本格式化和解析的实验性解释型语言。Ness 代码可以附加到自定义菜单命令。该版本不够健壮。第二个实现称为 Tourmaline，使用 Microsoft Word for Windows，并用 WordBasic 扩展语言实现。Tourmaline 代表“Text-formatting Ought to Use and Rely on Macrostyles And Layout [Inferred Nicely by Example]”。该系统使用术语“macrostyle”来指代整个标题的复杂组合描述。Tourmaline 支持重复字段的自动布局 [Werth 92]。例如，定义样式所依据的示例可能只有一位作者（图 4-a），但下一章可能有两位作者（图 4-b）。Tourmaline 使用启发式方法解析示例标题，查找各个部分（作者、标题、所属机构等），例如：标题通常在作者之前，标题的字体通常比作者大，“Company”和“University”等词表示所属机构，不同部分通常由换行符、制表符或逗号等特殊字符分隔，等等。

表格子系统的一个原型单独使用 Garnet 环境（第 10 章）实现。之所以选择它，是因为它可以非常快速地创建表格编辑器。

## INTERCHI'93 成功投稿指南

D. Austin Henderson
施乐公司
加利福尼亚州帕洛阿尔托市郊狼山路 3333 号 94304

## 通过示例推断文本宏样式

Andrew J. Werth
贝尔通信研究公司
新泽西州皮斯卡塔威市 Hoes Lane 444 号，RRC 4A-542 室 08854
电子邮件：ajw1@navaho.cc.bellcore.com

Brad A. Myers
计算机科学学院
卡内基梅隆大学
宾夕法尼亚州匹兹堡市 15213
电子邮件：bam@cs.cmu.edu

我们现在想探讨如何让系统在更多地方使用推理。例如，如果用户输入“Chapter 5: Conclusion”，系统可能会自动猜测应将章节样式应用于它，而不是要求用户显式应用。还有可能创建一种更通用的机制，以便用户可以为文档的自定义部分创建自己的推理系统。反馈和编辑方面也需要更多工作。尽管 Tourmaline 将允许用户纠正部分的错误分类（例如，如果作者被误认为是标题），但目前无法纠正错误的格式（例如，如果用户不希望图 4 中的两位作者在同一行）。

未来工作的一个重要方面将是调查人们对该系统的反应。我们将提供各种反馈机制和各种推测级别，以确定帮助用户与干扰用户之间的正确平衡。

图 4. Tourmaline 允许样式包含多个部分。用户使用常规编辑器命令格式化示例标题，选中它，并将其定义为“macrostyle”。对于下一章，用户输入不带格式的标题文本，并将宏样式应用于它。Tourmaline 使用一种启发式方法：由于初始示例将作者居中，新的当前章节应将两位作者水平居中。

## 结论

此处描述的演示式格式化程序结合了所见即所得和嵌入式命令格式化程序的最佳特性，而且通常比两者都更易于使用。该编辑器连同其他领域的演示式系统，表明可以从用户输入的表面形式中提取有用的语义。这主要是因为这些系统在其领域内受到限制，并且要推导的语义级别有限。还需要进一步研究来确定这种技术的边界，以及用户在多大程度上愿意接受一个猜测他们正在做什么并偶尔出错的程序。然而，基于迄今的成功，我们相信演示式技术将是超越当今直接操作界面的重大进步。此处描述的演示式格式化程序将有助于探索这一激动人心的新用户界面范式。

## 致谢

该研究部分由 NSF 拨款编号 IRI-9020089、Apple Computer, Inc. 和 Siemens Corporate Research 资助。Tourmaline 的开发部分由 Bell Communications Research 资助。

演示式格式化程序的 Andrew 部分由 Richard Chung 实现。特别感谢 Fred Hansen，他帮助我们理解 Ness 系统并为我们添加了特殊功能。Tourmaline 完全由 Andrew Werth 实现。

就本章的帮助，我要感谢 Brad Vander Zanden、Brad Lincoln 和 Bernita Myers。

## Tourmaline

应用领域：文字处理器
领域内任务：文本格式化
预期用户：非程序员

### 用途与用户

**用户如何创建、执行和修改程序？**
用户创建所需样式的示例，然后指示 Tourmaline 解析该样式并将其应用到其他位置。
可以编辑样式的任何实例来修改该样式。

### 用户交互

**关于功能和推理的反馈：**
关于表格的推理会立即应用，因此用户可以查看它们是否正确。用户还可以查看每个推理的文本解释，如 Peridot 中所示。对于样式，一个对话框显示文档各部分的推断分类。

### 推理

**推理：**
基于所需样式的完成示例，而不是基于样式创建过程的历史记录。
**程序构造：** 变量。标题的单个参数。

### 知识

**信息类型和来源：**
关于典型标题、表格和书目格式的知识（例如，如何在书目中定位“author”字段）。

### 实现

**机器、语言、大小、日期：**
Microsoft Word for Windows 中的标题使用 WordBasic。表格使用 Garnet。
1990 年和 1992 年。

![](img/51caaf34f55bf35295cd6b52b928f8ff_344_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_344_1.png)

图 1. Chimera 编辑器窗口（顶部）及其图形历史记录窗口（底部），显示了向椭圆添加文本并在上方场景中创建阴影的步骤。显示反白标签的面板已被用户选中，以创建图 2 的宏。

## 基于历史的示例宏系统

David Kurlender and Steven Feiner

## 介绍

当应用程序可扩展时，整个用户社区都会受益。个人可以将其应用程序定制为他们经常遇到的任务，专家可以将其专业知识封装成较不熟练的用户可以利用的形式。通过编写宏或程序，用户可以扩展应用程序以执行原始界面中未包含的任务；然而，这通常既需要编程技能，也需要熟悉应用程序的扩展语言。具有示例宏或演示式编程组件的系统会自动生成代码，以响应用户通过应用程序自身界面演示的任务。这些系统使可扩展性的益处对整个用户社区可用。

许多应用程序，例如 GNU Emacs [Stallman 87]，都有示例宏功能，但缺乏宏的可视化表示。没有可视化表示，就无法审查构成宏的操作。当此类宏中出现错误时，必须从头开始再次演示宏。如果在没有可视化表示的宏中发生错误，



系统无法提供一条易于理解的错误消息，说明哪个步骤产生了错误。

虽然视觉叙述对于基于示例的宏功能显然很重要，但许多系统都省略了这一组件，因为如何静态显示通过应用程序图形用户界面执行的命令是个问题。我们开发了一种以可视方式表示此类命令的技术。此前我们使用一种称为可编辑图形历史的表示，来提供与图形编辑器会话中执行的命令的可视记录（第19章）。我们扩展了这项技术，以表示基于示例的宏，并支持这些宏的定义和编辑。在这里，我们介绍了一种使用可编辑图形历史作为其可视表示的基于示例的宏功能，并讨论了宏功能利用这些历史的许多方式。

本文描述的基于示例的宏系统是作为Chimera的一部分实现的，Chimera是一种具有编辑2D插图、用户界面和文本模式的编辑器系统（第12章）。目前可以在插图和用户界面编辑模式中定义宏。本文中的所有示例均由Chimera及其基于示例的宏功能的PostScript输出生成。

在下一节中，我们将讨论其他基于示例的系统如何处理表示问题。然后我们将简要描述可编辑图形历史，并在本文余下部分重点介绍它们如何支持基于示例的宏功能。

## 相关工作

由于大多数编程演示研究都处理了表示以外的问题，许多系统都忽略了这一问题。Peridot（第6章）和Metamouse（第7章）为单个程序步骤提供高亮显示或反馈，但它们一次只描绘一个步骤，对其推断的完整过程没有可视表示。更全面的图形表示将允许用户快速检查和编辑任何步骤。

在基于文本的系统中表示命令往往更容易，因为文本命令本身构成了一种方便的表示。Tinker是一种基于文本的编程演示设施，它具有构建过程所用步骤的文本审计跟踪（第2章）。要编辑演示的过程，用户可以文本编辑这些步骤或生成的LISP过程。Tweedle是一种同时具有所见即所得视图和文本代码视图的图形编辑器，允许在两个视图中生成过程[Asente 87]。但是，要编辑过程，用户必须能够理解代码视图。在MIKE UIMS中，图形宏也可以通过演示定义[Olsen 88]。在此系统中，宏大多可以在演示模式下定义和编辑，但图形命令的可视表示是文本的。

SmallStar（Star用户界面的微型版本）的一个编程演示组件为程序采用了混合文本和图标表示（第5章）。该系统使用一组预定义的图标或图形符号来表示桌面上的实体。我们的系统针对的领域更偏向图形化，因此预制图标不够用。如下一节将更深入地讨论，我们的方法是自动生成图形来表示宏中的操作。Mondrian是一种与Chimera同时开发的系统，具有相关的可视表示，但区别在于使用不可扩展的屏幕缩略图（第16章）。

迄今讨论的所有编程演示系统都有启动和停止记录事件的特殊操作。在我们的系统中，操作始终由撤销/重做机制记录。当用户意识到他们执行的一组操作通常很有用时，他们可以随时打开历史窗口，并将有趣的操作封装为宏。名为Eager的编程演示系统也从历史生成宏（第9章）。它不断监控命令流以查找重复的操作序列。当检测到重复任务时，系统会呈现反馈，指示其预期的任务，当用户对Eager的预测有信心时，他们可以让它自动生成一个泛化过程。但是，此过程没有图形表示。

在我们的图形用户界面中，命令历史使用漫画分镜隐喻以可视方式表示。界面历史中的操作分布在一系列面板中。我们将此表示称为可编辑图形历史（第19章）。图1显示了一个图形编辑器场景，以及下方添加文本和阴影到标记为GENERATOR的水平椭圆的命令的图形历史表示。

![](img/51caaf34f55bf35295cd6b52b928f8ff_347_0.png)

可编辑图形历史使用多种技术来使一系列命令更易于理解。面板是图形的，并使用与界面本身相同的视觉语言。由于系统用户已经熟悉界面的惯例，因此他们很容易解释历史。

相关命令通过模式匹配规则合并到单个面板中。这使历史更紧凑，也更容易解释，因为系统显示的是逻辑命令而不是物理命令。例如，图1历史中的第一个面板表示已向椭圆添加文本标签的命令。这两个命令将插入符（软件光标）移动到文本所需位置，然后插入字符。第二个面板更改此文本的字体，并包括对象选择和Set-Font命令。交互式详细阐述设施可用于将高级面板展开为其低级组件。

如果我们将整个屏幕缩小以适应每个面板，那么就很难看到面板所代表的更改。相反，系统仅显示参与操作的对象，以及少量场景上下文以指示操作在屏幕上的位置。图1历史中的每个面板仅包含编辑器场景或Chimera控制面板的一个子集。例如，第二个面板包括文本输入小部件，其中输入了新字体的名称，以及所选文本。历史机制仅为了提供上下文而将其他对象添加到面板中。面板中的对象根据其在解释中的角色进行渲染。目前，渲染过程通过浅化上下文对象的颜色来使其变暗。这通常使得很容易将这些对象与参与操作的对象区分开来。

## 宏定义

在Chimera中，宏定义包含两个主要阶段。在第一阶段，使用常规用户界面演示任务。此阶段的对话与常规用户交互无法区分——没有要执行的特殊命令，也没有启动和停止宏记录的特殊操作。由于人们通常在至少执行一次步骤后才考虑定义宏，因此命令可能已经演示过，无需额外重复。

在第二阶段，演示的命令序列会补充额外信息，以将此序列转换为宏。此阶段执行的命令与构成普通应用程序对话的命令不同。此阶段包括选择一组先前执行的命令以封装到宏中，为宏选择参数，将命令泛化以在其他上下文中工作，以及调试和保存宏。将宏定义分为演示步骤和泛化步骤，首先由Halbert在SmallStar中完成（第5章）。其优势在于宏的演示阶段是纯演示性的，并且某些结构（例如条件和循环）很难通过演示添加，可以在单独的非演示阶段中引入。

但是，与具有启动和停止记录宏的特殊命令的SmallStar不同，Chimera中的命令始终由撤销/重做设施记录。随时，用户都可以打开历史窗口，查看会话中执行的命令，或撤销和重做其中一些命令。他们还可以选择一组命令以合并到宏中。图1的历史显示了一组向椭圆添加文本并为椭圆构建阴影的命令。认识到阴影对于场景中的其他对象是必要的，我们现在可以从历史中提取相关面板并将其转换为宏。

首先，我们使用鼠标选择这些面板，并作为反馈，所选面板标签以反向视频显示，如图1所示。接下来执行的宏化操作接受面板选择，并在这些面板上打开一个新的宏生成器窗口。此窗口最初仅包含在图形历史中选择的那些面板。

### 参数声明

下一步，我们声明宏的参数。我们通过在面板中选择参数并为其命名来完成此操作。要选择面板的组件，我们首先必须使面板可编辑。这是通过勾选宏生成器底部的可编辑框来完成的，它将历史面板的静态图形表示替换为完全可编辑的图形画布。这些画布中的对象可以被选中和 ma-



![](img/51caaf34f55bf35295cd6b52b928f8ff_350_0.png)

图 2. 宏构建器窗口，包含用于为对象添加投影的操作。

以与常规场景中的对象相同的方式进行操作。此宏的第一个参数将是生成阴影的对象。我们在宏构建器窗口的面板中查找原始椭圆的一个实例。该椭圆出现在每个面板中，因此我们选择其中任何一个实例，通过在控制面板的文本输入小部件中键入此名称将其命名为“object”，并执行创建参数命令。

一个面板被添加到历史记录的开头，描绘参数选择。参数声明被放置在我们宏的开头，就像它们出现在传统过程的开头一样。生成的面板是图 2 中宏构建器所描绘的面板序列中的第一个。参数声明面板显示了在宏中的操作被调用之前的参数，以及额外的场景上下文。它们不仅仅是用于选择参数的面板的副本。在宏开始时不存在的场景对象，例如图 2 中第三个面板中由复制操作生成的椭圆，不是合理的参数，Chimera 不会允许将它们用于此目的。

除了选择作为宏参数的图形对象外，我们还可以选择颜色或线条样式等图形属性。要选择图形属性，我们可以从历史记录中选择显示该属性的小部件。小部件可以像任何其他图形对象一样被选择。对于此宏，我们希望投影的颜色作为第二个参数。首先，我们定位指定颜色的面板。这是图 2 中第四个面板的文本输入字段。我们选择此小部件，并将第二个参数命名为“color”。将创建一个新的参数声明面板，即图 2 中的第二个面板。

![](img/51caaf34f55bf35295cd6b52b928f8ff_351_0.png)

图 3. 一个表单，显示系统针对图 2 中最后一个面板的泛化。

请记住，我们的系统根据对象在解释中的角色为面板对象选择渲染样式。然而在图 2 中，所有对象都以通常的方式渲染。当面板变为可编辑时，我们会自动恢复到这种标准渲染，因为这些面板变成了完全可编辑的场景，用户可能希望查询或操作这些面板中对象的颜色和其他图形属性。当面板恢复到其原始不可编辑状态时，原始渲染也会随之恢复。

## 泛化

接下来，将宏操作泛化以在新上下文中工作非常重要。这种泛化可以由用户指定，也可以由系统借助内置推理引擎推断。对于每个编辑器命令，Chimera 都提供了一组不同的解释，以及用于区分每种解释可能性的启发式方法。在选择命令的默认泛化时，系统在图形状态的上下文中评估启发式方法，以生成可能意图的有序列表。用户可以查看系统的泛化，并在必要时覆盖它们。再次，图形历史记录表示作为选择面板的一种手段很有用，这次是用于选择要泛化的面板。

例如，在选择图 2 中的最后一个面板后，我们执行泛化面板命令。图 3 所示的窗口出现，包含系统在给定上下文中认为合理的各种泛化，并选中了最可能的解释。面板中包含的所有操作的泛化可以一次性查看和修改。此面板包含投影的选择，以及随后将投影平移到原始对象下方适当偏移位置的操作。在最后一个面板的上下文中，仅有一个内置的选择解释是有效的：即在此步骤中选择的对象是第三个面板中创建的对象。

泛化面板命令不需要为宏中的每个面板显式执行。可以使用另一个命令将所有面板设置或重置为其默认泛化。当宏执行时，所有从未被泛化的面板都会自动获得默认泛化。

### 泛化选择

系统对对象选择有多种可能的解释。作为 Chimera 能够执行的泛化类型的示例，我们在此列出各种选择泛化类别。对象可能出于以下各类原因被选择：

- **参数。** 该对象是宏的参数。
- **常量。** 该对象是宏中的常量。
- **组件。** 该对象是另一个对象的特定组件，或另一个对象的父对象。示例：折线的第一个顶点。
- **时间引用。** 该对象在特定宏步骤中被引用。示例：在面板 #3 中创建的对象。
- **位置。** 该对象与另一个对象共享特定的几何关系。示例：盒子的最左侧线段。

选择条件也可以以两种方式组合：

- **析取。** 出于不同原因选择的多个对象。示例：选择对象是因为它是参数 1 或参数 2。
- **组合。** 多个选择条件的组合。示例：参数 1 的第二个线段的第一个顶点。

这组选择条件绝不完整。例如，一组对象可能因为共享某个特定的图形属性（例如，相同的填充颜色）而被选中，而 Chimera 无法检测到这种意图。即使在上述类别中，还有许多其他选择条件是我们希望系统考虑的。例如，它不会提出选择对象是因为它与另一个有趣的对象重叠。

### 泛化移动

图 3 中的第二个检查表解释了系统对移动或拖动操作的泛化。有两种可能的解释符合情况：相对平移和绝对移动。在此例中，系统选择相对平移作为最可能的解释。如果拖动的对象被移动，使得插入点（软件光标）吸附到对象或交点（场景对象或对齐线的交点）上，那么这将被视为最可能的解释。这使我们能够定义执行几何构造的宏，使用由 Bier [Bier 86] 开发的吸附拖动交互技术。例如，我们可以使用此技术在 Chimera 中定义宏，用于平分角、构造线段中点和对齐形状。

### 以文本形式表示泛化

我们的宏功能将泛化表示为命令图形显示的文本补充。另一种方法可能涉及向面板添加图形符号，以使系统对命令的解释清晰。这种方法有几个缺点。如果系统已知的泛化数量庞大，则图形词汇也必须庞大。除非系统在正常编辑期间使用相同的图形约定，否则用户需要学习一种新的视觉语言才能定义宏。通过以文本形式（英文）表示泛化，我们的泛化对系统的所有用户都可访问。我们的方法与 SmallStar 的方法类似，在 SmallStar 中，泛化显示为文本数据描述（第 5 章）。

### 宏的归档与调用

宏被泛化后，可以命名、保存和调用。目前，我们在定义时保存宏及其存在的所有场景状态。这允许为宏重新创建可编辑的图形历史记录表示，用于后续编辑，该表示与宏构建期间在宏构建器窗口中最初显示的面板相同。

要调用宏，用户执行菜单命令，宏调用窗口会在屏幕上弹出。对于我们刚刚定义的投影宏，此窗口如图 4 所示。窗口包含先前声明的每个参数的条目。第一个参数“object”被分配了两个按钮：一个用于设置参数，另一个用于显示它。The sec-



图 4. 用于设置参数和调用阴影宏的窗口。

![](img/51caaf34f55bf35295cd6b52b928f8ff_354_0.png)

第二个参数“color”是属性参数，Chimera 使用不同的技术来设置和显示属性参数。对于每个属性参数，调用窗口中都包含了在原始宏演示期间用于指定该参数的小部件的副本。由于控制面板的文本输入字段最初用于指定阴影的颜色，因此将此小部件复制并添加到调用窗口中。默认情况下，该小部件包含宏演示期间为此参数指定的值。实际上，此参数被视为带有默认值的可选参数。如果用户在宏调用窗口中未更改其值，它将默认为演示期间使用的值。

## 测试与调试

无论是演示式编程还是传统编程，测试与调试阶段都是重要组成部分。在图 5 的第一行中，我们创建了四种不同的形状，在第二行中，我们将阴影宏应用于每个形状，使用列底部列出的颜色。要为圆形创建阴影，我们使用宏调用窗口中已有的深灰色默认颜色。接下来，我们将阴影颜色改为黑色，并将宏应用于由样条曲线和圆弧组成的形状。然后，将阴影颜色设置为浅灰色，将宏应用于文本，最后应用于贝塞尔曲线。

此时，我们注意到宏中存在一个错误。虽然我们期望宏为贝塞尔曲线添加浅灰色阴影，但阴影却是黑色的。为了调试宏，我们返回图 2 中的原始宏生成器窗口，并检查其中包含的命令。错误很快就变得明显。虽然我们

| 原始对象 | | | 文本 | |
|---|---|---|---|---|
| 第一次测试 | | | 文本 | |
| 第二次测试 | | | 文本 | |
| | 深灰色 | 黑色 | 浅灰色 | 浅灰色 |

图 5. 测试宏。第一行包含一组测试对象。下一行包含在这些对象上调用原始宏的结果，使用列底部命名的颜色。最后一行显示调用调试后版本的宏的结果。

我们更改了阴影的填充颜色，但从未更改过其线条颜色。再次检查此初始测试的结果后，很明显圆形的阴影也是不正确的，因为它也有一条黑色线条，但起初我们没有注意到问题，因为阴影是深色的。

图形化历史记录表示支持直接在宏或历史记录上进行原位编辑操作。当面板设置为可编辑时，可以直接在面板对象上执行新命令。这些附加命令可以通过执行 Propagate-Panel-Changes 命令，将其传播到插入点处的历史记录中。执行此命令时，系统会透明地撤销新插入操作之后的所有操作，执行这些新操作，然后重做所有已撤销的操作。如果命令是添加到历史记录而非宏中，则会根据更改更新与此历史记录对应的编辑器场景。在所有情况下，历史记录的后续面板都会重新生成，以考虑先前插入的更改。

要修复图 2 中宏的错误，我们需要添加一个 Set-Line-Color 操作。为此，我们在 Chimera 控制面板的文本输入小部件中输入深灰色，并在宏生成器窗口的第三个面板中执行 Set-Line-Color 命令（其中副本已被选中）。接下来，我们选择该面板，并执行将新插入的命令传播到历史记录中（紧随复制命令之后）的命令。生成的宏如图所示。

![](img/51caaf34f55bf35295cd6b52b928f8ff_356_0.png)

图 6. 包含向对象添加阴影操作的宏生成器窗口的最终版本。

图 6. 创建了一个额外的面板（面板 4）来表示新添加的操作，后续面板均显示带有新线条颜色的副本。

将新的 Set-Line-Color 面板添加到宏后，我们对该面板进行泛化，并再次在测试用例上执行宏。结果如图 5 最后一行所示，现在符合我们的预期。

面板也可以从历史记录或宏中删除。用户可以选择一系列面板，并执行一个命令来删除这些命令及其产生的任何影响。与命令插入一样，Chimera 必须重新构建更改后出现的面板，并考虑修改后的场景。

## 结论

我们开发了一种图形化历史记录表示，支持多种不同的宏构建方式。图形化历史记录表示允许通过示例定义新宏的人回顾他们所执行的命令。在宏定义期间未在场的其他人可以检查宏的内容。命令以图形方式显示，使用与界面本身相同的视觉语言，因此曾使用该系统进行普通编辑的人可以理解宏表示。

历史记录表示提供了一种选择操作的方法。这对于宏创建的两个不同步骤很有用。用户随时可以浏览历史记录，并为新宏挑选有用的命令。因此，Chimera 不需要额外的命令来开始和停止宏录制。稍后，用户可能希望查看或更改与一组面板关联的泛化。同样，可以使用图形化表示来选择适当的面板。

宏表示使选择参数变得非常容易。在选择使宏面板可编辑的复选框后，我们可以直接在面板中选择对象并将其转换为参数。图形属性也可以通过从宏面板中选择设置这些属性的小部件来转换为参数。

宏并不总是在第一次定义正确，而历史记录提供了一个编辑命令的界面。可以通过在可编辑面板中调用附加命令，并执行传播更改的命令来插入新命令。可以通过选择面板并删除它们来删除不需要的命令。

宏系统本身在向用户传达重要信息时，通常会引用该表示。在泛化过程中，命令的解释可能会回溯到先前时间点所做的步骤。例如，系统通常需要引用在特定面板中创建的对象，或在某个步骤中进行的测量。如果在错误类型的对象上调用宏，可能会生成运行时错误。Chimera 还使用宏表示来指示宏的哪个面板生成了错误。

总之，这些历史记录以五种不同的方式支持宏定义：

- 1. 审查宏内容
- 2. 选择操作
  - 封装到宏中
  - 设置和查看泛化
- 3. 选择参数
- 4. 编辑宏内容
  - 插入操作
  - 删除操作
- 5. 引用操作
  - 在泛化期间
  - 在错误消息中

## 未来工作

图形化历史记录表示可以以多种其他方式支持宏定义和测试。我们可以使用此表示逐步显示将宏应用于新参数的效果。通过垂直放置多个宏查看器，并对齐使相似面板一起注册，我们可以轻松比较将宏应用于不同参数集的效果，并快速找到宏生成意外结果的面板。

我们还可以使用面板在现有泛化失败时指定附加命令泛化。例如，宏中的一个步骤可能涉及将框的宽度减半。如果系统无法推断此操作的预期意图，用户可能能够向面板添加注释以明确意图。由于面板是可编辑的，用户可能能够使用直接操作技术在两个不同时间点（或面板）之间定义框宽度的时间约束。执行此操作的界面可能类似于 Chimera 用于在独立对象之间定义约束的界面。

我们的基于示例的宏功能可以通过多种基本方式进行增强。目前，当我们保存宏时，会保存所有场景状态，这使我们能够为后续编辑恢复宏的原始图形表示。这增加了宏的存储要求。我们还可以提供一个选项，自动从宏中剥离多余的场景对象。这不仅可以减少存储，还可以使图形宏表示更清晰，因为它将不包含多余对象。

我们还希望扩展 Chimera 能够进行的泛化，以便定义更多有用的基于示例的宏。循环和条件语句也将增强我们宏功能的强大性。我们已经尝试使用图形搜索和基于约束的搜索（第 12 章）作为图形宏的迭代机制，但其他机制也会有所帮助。

最后，在图形表示中提供表示宏更改的方法非常重要，以便更改可以撤销。目前，Chimera 可以为已编辑的宏面板生成历史记录，但一旦面板更改已传播到宏中，或面板已被删除，信息就会丢失。




## 致谢

Michael Elhadad 提出了改进系统的建议。Apple Computer 的“通过示例编程”研讨会成员为修订本文提供了有益的见解。这项工作部分由 IBM Watson 研究中心的一项资助赞助。

## Chimera — 基于历史的示例宏

### 用途与用户

**应用领域：** 图形编辑和界面编辑
**预期用户：** 最终用户

### 用户交互

**用户如何创建、执行和修改程序？** 用户在常规用户界面中演示一项任务。然后，用户从图形历史记录中选择一系列命令并选择参数。Chimera 将该序列概括为一个宏。
**关于功能和推断的反馈：** 为了对宏进行可视化表示，Chimera 使用可编辑的图形历史记录。在这种表示中，执行命令的效果分布在一组面板上，类似于漫画条。对这些命令的推断概括以文本形式在每个面板的对话框中表达。用户可以通过编辑这些对话框来更改概括。

### 推断

**程序构造：** 带有任意数量参数的过程调用。参数可以是图形对象、属性（例如颜色或线宽）或测量值（距离、角度或斜率）。Chimera 无法推断循环或条件语句（尽管可以显式调用图形搜索，提供一类迭代）。

### 知识

**信息类型和来源：** 对于每个编辑器命令，都有关于该命令可能概括的信息，以及用于确定其可能性的启发式方法。

### 实现

**机器、语言、大小、日期：** Chimera 运行在 Sun Sparcstations 上，基于 PostScript 的 OpenWindows 窗口系统。代码是 Common Lisp（25K 行）、C（3K 行）和 PostScript（2K 行）的混合体。其中，用于绘制可编辑图形历史记录的代码约为 2K 行 Lisp，用于生成宏的代码为另外 2K 行。1991 年。

### 显著特点

可编辑的图形历史记录表示支持宏定义过程的几个步骤：选择宏操作、编辑宏、声明参数、审查宏和理解错误消息。

## Mondrian

- 新命令
- 拱形
- 选择
- 矩形
- 移动
- 删除
- 分组
- 颜色

![](img/51caaf34f55bf35295cd6b52b928f8ff_362_0.png)

### "Arch" 的定义

- 拱形
- 矩形 矩形 矩形 删除 选择 选择 选择 分组

# Mondrian：一个可教导的图形编辑器

Henry Lieberman

### 简介

Mondrian 是一个面向对象的图形编辑器，可以通过演示编程来学习新的图形过程。用户可以在具体示例上演示一系列图形编辑命令，以说明新过程应如何工作。界面代理以符号形式记录过程的步骤。机器学习技术跟踪图形对象之间的关系以及界面操作之间的依赖关系。代理概括一个程序，该程序随后可用于“类似”的示例。概括启发式方法使其区别于只能重复精确步骤序列的常规“宏”。系统使用“分镜图”表示所有操作，分镜图描绘示例。通过将过程式编程的能力带到易于使用的图形界面，我们希望打破计算机用户和计算机程序员之间目前存在的“柏林墙”。

### 常规编程是用户与应用程序之间的“柏林墙”

 Macintosh 和 IBM PC 等微型计算机使初次使用计算机的用户能够有效地使用桌面出版和电子表格等应用程序。但是，编写计算机程序的活动对绝大多数用户来说仍然遥不可及。

虽然现代用户界面将应用领域中感兴趣的对象表示为可直接操作的图形对象，但通过添加新命令来扩展界面目前需要掌握 C 或 Lisp 等编程语言。要编写程序，程序员必须在与图形界面完全脱节的基于文本的环境中工作。图形界面与编程环境之间的障碍是一种“柏林墙”，它阻止用户对其应用程序获得完全控制。

与其在常规文本语言中编程，不如设计一个可以通过与界面本身的交互直接扩展新操作的界面。界面可以包含学习功能，记录用户交互，并将其作为定义新操作的基础。用户是教导或指导界面，而不是“编程”它。

### 将编程带给“可视化思考者”

我们的目标用户是“可视化思考者”：目前被基于文本的编程环境所排斥的平面设计师、界面设计师和多媒体设计师。首先，这个群体将提供良好的可访问性测试，因为具有视觉设计背景的人通常难以学习常规的基于文本的编程语言。尽管许多设计师现在使用图形编辑器，但随着工作变得越来越雄心勃勃，这些人需要在其定制应用程序中进行复杂的交互控制，但目前发现编程超出了他们的能力范围。

这些领域设计过程的研究表明，概念化的主要方法是生成和评论具体的视觉示例。[Vertelney 89] 报告了一项关于视觉设计和计算机科学视角在特定交互界面设计上的一次交汇的研究。随着通信媒体变得更加交互式，程序越来越多地处理图形和动态对象，编程视角和视觉视角将不可避免地融合。因此，演示编程对于我们未来交互式图形界面所需的编程与视觉视角之间的那种综合，应该特别合适。

Mondrian 是一个简单的面向对象图形编辑器，风格类似 MacDraw，其界面可以通过在具体示例上演示一系列操作来扩展新的图形原语和过程。界面代理记录步骤，并概括一个可在未来用于“类似”示例的程序。界面代理还会向用户提供关于已学习内容的反馈。

理解演示编程理念的一种方法是看出它整合了三种现有应用程序，每种应用程序都有用，但其当前形式都存在一些严重缺陷。

“宏录制器”如 Macromaker、Tempo II、HP New Wave 以及 Excel 等应用程序中包含的宏录制器，具有一种界面模式，可记录用户操作（如鼠标选择的坐标和键入内容）。这些操作可以在以后的某个时间播放，以重复一系列操作。原始操作作为示例，可以在不同数据上重复。

但这类宏很脆弱。它们通常仅限于对其定义的操作序列进行精确重复。它们对界面环境中无关紧要的细节非常敏感，例如图标和窗口的位置，有时甚至对时间也很敏感。一些作者（如本书中的 Kurlender）允许将“宏”一词用于更通用的录制程序，但当前商业“技术状态”似乎仅限于线性的、逐字记录的用户操作序列。

> 演示编程 = 宏 + 界面编辑器 + 概括

![](img/51caaf34f55bf35295cd6b52b928f8ff_365_0.png)

图 1. Macromaker

HyperCard、NeXT Interface Builder 和 Macintosh Lisp 的 Interface Tools 等界面编辑器允许图形编辑表示按钮和文本字段等界面组件的对象的位置和大小。通过图形编辑界面外观的示例来构建工作界面。但此类系统仅限于拼凑先前定义的行为组件。它们无法引入新行为，除非通过连接到用常规文本编程语言编程的代码模块。

![](img/51caaf34f55bf35295cd6b52b928f8ff_366_0.png)

人工智能中的概括技术有能力从具体示例中推断出概括的过程或描述。这些包括 Winston 的 Arch 学习程序、基于解释的概括和基于案例的推理。然而，这些程序的界面都完全依赖于示例的输入描述。人工智能错过了在图形界面领域应用机器学习的机器。机器应该通过观察与用户的示例交互，并可能从用户关于如何概括示例的建议中，学习构建界面。




![](img/51caaf34f55bf35295cd6b52b928f8ff_367_0.png)

图 3. Winston's Arch 学习程序

演示式编程结合了这些技术的优点。用户操作以符号形式记录，不依赖于屏幕坐标等细节。程序的泛化消除了宏所具有的逐字回放约束。演示式编程记录驱动界面的过程，而不仅仅是像图形界面编辑器那样编辑界面对象的属性。演示式编程将 AI 学习程序的一些泛化能力带到了图形界面中。

演示式编程将教学隐喻引入编程过程。程序员扮演教师角色，计算机扮演（非常笨拙的）学生角色。优秀的教师知道，向学生传达想法的最佳方式是通过一组呈现良好的示例，并给予足够的建议，使学生能够将自己的经验推广到未来的新示例中。既然人们通过示例教学和学习最为有效，为什么示例不能作为教会机器如何执行过程的手段呢？

## 多米诺骨牌：示例导向的图标

虽然 Mondrian 的界面与 MacDraw 等其他面向对象的图形编辑器非常相似，但一个不同寻常的方面是它的图标。每个 Mondrian 图标都是一个多米诺骨牌，由两个相连的矩形部分组成。多米诺骨牌上也标记了命令的名称，尽管仅凭图形信息本身就应能看出命令的用途。

### 矩形

![](img/51caaf34f55bf35295cd6b52b928f8ff_368_0.png)

### 移动

![](img/51caaf34f55bf35295cd6b52b928f8ff_368_1.png)

### 删除

![](img/51caaf34f55bf35295cd6b52b928f8ff_368_2.png)

图 4. Mondrian 的一些多米诺骨牌图标

多米诺骨牌是命令使用示例的可视化表示。图标的左右两侧是缩小尺寸的“前”和“后”面板，分别是命令执行前后的屏幕快照。使用这些前后图片来说明内置命令，是鼓励用户思考如何通过操作对具体示例的影响来表示操作的好方法。

例如，创建新矩形命令的图标由空白屏幕作为“前”图片，以及包含新创建矩形的屏幕作为“后”图片组成。删除命令的图标在“前”图片中显示一个可见矩形被选中，而在“后”图片中该矩形不存在。

屏幕快照的细节可以微妙地指示与命令相关的程序状态。如果更改了默认绘制颜色，多米诺骨牌“后”部分中新矩形的颜色也会相应更改以匹配。这向用户提供了反馈，表明矩形现在将使用新的默认颜色绘制。

有时屏幕快照是抽象的，而非屏幕状态的精确复制。某些方面可能被省略，另一些方面被强调，以更好地传达命令的效果。视觉抽象的示例包括放大光标以强调其位置，或将位图图像的细节替换为其轮廓以指示其大小和位置。

## 示例：学习如何绘制拱形

我将展示如何通过演示式编程扩展 Mondrian 界面的示例。最初，Mondrian 编辑器提供的唯一图形对象创建原语是创建彩色矩形。我们可以教会系统如何创建一种新的图形对象，该对象由一系列图形编辑器命令构成，当然前提是它可以用现有的图形词汇来制作。我在此选择的特定示例是教会系统如何绘制拱形，以纪念派特里克·温斯顿（Patrick Winston）的学习程序，该程序可以通过展示示例（尽管是非图形示例）来学习拱形的泛化定义。

拱原语将接受一个矩形作为其单个参数，该矩形将作为模板，拱形将在其中绘制。为指示这一点，一个示例的

![](img/51caaf34f55bf35295cd6b52b928f8ff_369_0.png)

图 5. 命名新命令

模板被选中，并选择“新建示例”图标。为正在定义的操作选择参数会指示系统查找参数对象与在演示操作过程中创建或选择的任何对象之间的关系。一个命令可以有多个参数，并且参数的顺序被认为是重要的。

在左上角是“新建命令”图标，它启动新命令的定义（见图 5）。“新建命令”图标的前后图片显示一个新的多米诺骨牌图标被添加到可用操作集中。选择“新建命令”图标会导致问号出现在后图片中（图 6）。这表明系统处于“记住模式”，正在记录用户的操作。

![](img/51caaf34f55bf35295cd6b52b928f8ff_369_1.png)

图 6. 新建命令图标

系统要求用户为新命令输入名称。然后它制作一个新的多米诺骨牌图标来表示正在定义的新命令。该图标有一个“前”图片，由调用“新建示例”操作时屏幕状态的微型副本组成，以及一个问号作为“后”图片，因为命令执行后的情况尚未知晓（参见图 7）。

![](img/51caaf34f55bf35295cd6b52b928f8ff_369_2.png)

图 7. 定义开始后不久的拱形图标

“前”图片捕获整个屏幕状态，甚至包括未指示为正在定义的命令输入参数的对象。尽管这些对象可能与操作的实际工作无关，但包含它们有助于为示例建立上下文。如果图标的视觉复杂性成为问题，这些多余对象可以轻松省略以简化图片。

命令定义开始时新操作图标的出现很重要，因为它提供了在定义过程中调用该新操作本身的机会。对新操作的调用本身被记录为其定义的一部分。这对于定义递归命令将变得至关重要，如作者的 Tinker 系统所示 [Lieberman 84, 87]。

图 8. 绘制拱形

![](img/51caaf34f55bf35295cd6b52b928f8ff_370_0.png)

现在（见图 8），我们向 Mondrian 演示如何绘制拱形。我们为拱形的每个支柱及其水平顶部绘制矩形。拱形的支柱和顶部是使用模板矩形的角作为指南绘制的。然而，我们不需要精确匹配这些点，因为 Mondrian 具有一种语义重力，可以容忍对齐中的小错误。

![](img/51caaf34f55bf35295cd6b52b928f8ff_371_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_371_1.png)

图 9. 选择构成拱形的三个矩形

我们继续定义拱形。我们不再需要原始模板矩形，因此将其删除。我们现在有三个分别的矩形构成拱形，但我们真正想要的是一个单一对象。因此在图 9 中，我们执行包含这三个矩形的多重选择，然后执行“分组”操作，将三个矩形合并为一个对象。

这结束了拱形的定义。单击“新建命令”图标会询问是否保存迄今记录的拱形定义。当我们确认时，表示拱形操作的图标的“后”图片将填充屏幕最终状态的微型图片。新定义的操作由用户为定义命令而展示的示例的前后图片组成的多米诺骨牌表示（见图 10）。

现在，我们可以像使用 Mondrian 的任何其他操作一样使用拱形操作。图 11 显示了将拱形操作应用于其他矩形的一些示例。原始中出现的轻微对齐不准确性是 re-

![](img/51caaf34f55bf35295cd6b52b928f8ff_371_2.png)

图 10. 拱形图标的最终版本





移动，并且拱元素的厚度与原始状态成比例。

![](img/51caaf34f55bf35295cd6b52b928f8ff_372_0.png)

图 11. 应用 Arch 操作前后

## 分镜图：程序代码的图形表示

许多之前的编程演示系统存在的一个问题是，如何向用户反馈系统通过记录操作所学到的内容。编程演示系统会用一种编程语言生成代码，但图形界面的用户不希望将这段代码视为新命令的定义。这段代码令人困惑，因为用户并非亲自编写了这段代码。

我们从动画和多媒体设计中借用了分镜图的概念。分镜图是移动图像状态快照的图表，时间沿水平轴排列。分镜图可以是一维的，或一维半的，半维是离散的“轨道”。在不同轨道上垂直对齐出现的事件在时间上是同步的。分镜图之所以有效，是因为它们提供了动态过程的静态视图，并帮助用户可视化事件随时间展开的方式。

程序的执行，如同动画一样，是随时间展开的一系列事件。如果事件是与图形界面的交互，这表明分镜图可以是可视化程序状态的一种有效手段。传统编程语言中程序文本真正重要的是，它提供了程序执行这一动态过程的静态描述。分镜图也可以提供这种静态视图，但以图形而非文本的方式。

Mondrian 的分镜图是屏幕状态微缩快照的序列。每个快照表示调用命令前屏幕的状态。这些分镜图可以被视为前后多米诺图标的“扩展”，以包含中间状态。通过 shift-单击图标来显示分镜图。分镜图完全由用户在交互过程中见过的图像组成，因此每个图像都作为用户在该时间点意图的视觉提醒。分镜图的每一帧都标记有所调用操作的名称及其图标的微缩版本。这意味着快照“代表”了在该上下文中使用该操作。

![](img/51caaf34f55bf35295cd6b52b928f8ff_373_0.png)

图 12. Arch 的分镜图

当将 Tinker（参见 Tinker 章节）中具有的多示例功能等安装到 Mondrian 时，分镜图将由多个轨道组成，每个展示的示例对应一个轨道。条件语句需要分支，这使得完全线性的分镜图不合适。我们打算用大多数适合浏览和编辑程序代码的操作来增强分镜图界面：分层细节级别控制、编辑器、可逆步进器、跟踪器等。

用于编程的分镜图表示出现在 [Fineblum 91] 中，用于图形编辑的则出现在 [Kurlander 90] 中。动画图标，例如“micons”[Brondmo 90] 以及 [Baeker 91] 中描述的图标，是一种动态分镜图。

应向用户提供某种反馈，说明系统如何解释用户的操作。理想情况下，这种反馈应在用户执行操作时或不久之后实时给出，以便用户轻松纠正误解。然而，我们不希望反馈具有干扰性，并将用户的注意力从绘图任务上吸引开。如果我们弹出一个窗口并逐行打印反馈，用户的注意力就会从绘图表面上分散。

语音通道非常适合提供不干扰视觉操作的反馈。Mondrian 使用语音合成软件，对系统对用户操作的解释提供连续评论。Mondrian 有一个非常简单的自然语言生成器，它会“朗读”系统生成的代码。它从与生成的抽象相关联的模板中拼接出完整的句子。Mondrian 口头描述的示例见图 13。

图 13. Mondrian 对 Arch 过程的叙述

```
Start the definition of Arch.
Draw a rectangle from the left top corner of the first argument
to a point on the first argument, and call it Rectangle 3.
Draw a rectangle from the left top corner of Rectangle 3 to a point
on the first argument, and call it Rectangle 5.
Draw a rectangle from the right top corner of Rectangle 5 to a point
on the first argument, and call it Rectangle 7.
Delete the first argument.
Make a group out of Rectangle 3 and Rectangle 5 and Rectangle 7.
End the definition of Arch.
```

拱的模板简单地称为“第一个参数”。系统会为交互过程中引入的对象生成名称。我们还将允许用户提供的名称，这些名称随后将用于系统的评论中。

我们正在考虑的另一种方法是使用采样语音，为文本中的“预制”部分使用预定义样本，并在交互过程中数字化用户对变量名称的发音。这将比当前低质量的语音合成器更易于理解。

## Mondrian 生成了什么代码？

尽管向用户展示的外部表示是图形分镜图，但泛化程序的内部表示是一个 Lisp 函数。图 14 显示了 Mondrian 为 Arch 示例生成的 Lisp 代码。

```
(DEFUN ARCH (INTERACTOR SELECTION)
  (RECTANGLE-COMMAND (LEFT-TOP (NTH 0 SELECTION)))
  (POINT-ON-OBJECT (NTH 0 SELECTION) 12/95 1)
  INTERACTOR
  'RECTANGLE-5)
(RECTANGLE-COMMAND (LEFT-TOP (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-5)))
  (POINT-ON-OBJECT (NTH 0 SELECTION) 93/95 8/51)
  INTERACTOR
  'RECTANGLE-6)
(RECTANGLE-COMMAND (POINT-ON-OBJECT (FIND-OBJECT-NAMED INTERACTOR
  'RECTANGLE-6)
  76/91
  1/14))
  (RIGHT-BOTTOM (NTH 0 SELECTION)))
  INTERACTOR
  'RECTANGLE-7)
(REMOVE-OBJECT INTERACTOR (NTH 0 SELECTION))
(GROUP-COMMAND (LIST (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-5)
  (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-6)
  (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-7))
  INTERACTOR
  'GROUP-8))
```

图 14. Arch 的 Lisp 代码

函数 ARCH 接受两个参数：表示图形编辑器的对象 [INTERACTOR] 和参数列表 [SELECTION]。它包含五个函数调用，每个调用对应于单个交互命令的动作例程，即三个 RECTANGLE、一个 DELETE 和一个 GROUP。以第一个矩形为典型案例，其左上角是第一个参数的左上角 [(LEFT-TOP (NTH 0 SELECTION))]，而其右下角是第一个参数上一个点，该点横向只占很小一部分，纵向一直到底部。

生成新对象的命令的最后一个参数是新对象的名称。当该对象随后被选为另一个命令的参数时，就会使用此名称来引用该对象，就像三个新矩形被选为最终 GROUP 命令的参数一样。

## 泛化启发法：依赖关系

Mondrian 生成的代码，除了形式之外，与手工编写可能生成的代码差别不大。具体来说，没有绝对屏幕坐标或其他常数仅仅作为交互的偶然产物出现。出现的唯一数字是表示拱组件比例的比率。

通过在 Arch 操作的输入模板中内接矩形，我们向 Mondrian 指示新绘制矩形的尺寸依赖于输入模板。Mondrian 解释用户操作的一种方式是，在绘制对象的特征与输入参数之间查找显著关系。Mondrian 假设选择输入参数是因为它们对于所需泛化具有显著性，因此涉及参数对象的关系被赋予优先级。

显著关系的选择取决于图形对象的性质。在 Mondrian 的矩形情况下，我们识别 LEFT、RIGHT、TOP、BOTTOM、CENTER、ABOVE、BELOW 等关系。特定用户操作如何被解释，取决于用户界面在给定时刻期望的输入类型。单次鼠标单击可能被解释为指示一个点、可见矩形对象之一、命令调用等，具体取决于上下文。

对于点，会记录其与角点和中心等特殊点的重合情况。位于可见矩形对象上但不在特殊位置的点，会通过其在该对象上的相对位置来记录。作为正在定义的过程输入参数的对象是重要的，其他对象则通过其与参数对象的关系（如果有的话）来表示。关注参数对象有助于防止可能发生的意外匹配。否则没有特殊关系的点或其他对象会通过绝对引用来记录；即它们的名称（如果有）或坐标。按名称引用的对象相当于传统语言中的全局变量。





系统具有一组默认的启发式方法，用于对这些关系的识别进行优先级排序。这些启发式方法通常是固定的（尽管它们在内部由面向对象协议描述，并且编程用户可以轻松扩展），以便用户在定义程序时不必担心消除欠约束关系的歧义。我们希望使教学交互尽可能快速，因此不会用消除输入歧义的查询来增加交互负担。我们设想，希望获得更多控制权的用户将通过单独的泛化编辑器界面向系统提供建议，该界面将允许交互式编辑泛化启发式方法。

与此工作最接近的是 Chimera（参见第 15 章）。Chimera 也在图形编辑器中记录用户操作，并对其进行泛化以定义新操作。Chimera 还以分镜脚本的形式向用户显示动作序列，其中包含 Mondrian 中没有的细节抑制和编辑技术。分镜脚本最初在 [Kurlander 88b] 中引入，用于记录撤销和重做操作的动作序列。

Mondrian 将多米诺骨牌用作操作的静态视觉表示，以及多米诺骨牌与分镜脚本之间的关系，这一点非常重要。多米诺骨牌的重要性在于，它们以与已有操作相同的图标形式，将新定义的操作折叠回用户界面。然后，新操作可以作为通过演示定义的另一过程的一部分进行记录，一切都出现在一致的视觉语言中。使用合成语音来反馈系统对用户操作的解释，也是 Mondrian 所独有的。

Mondrian 的泛化与 Chimera 有一些不同。最明显的区别在于提供泛化建议的顺序——Mondrian 在演示开始时提供，Chimera 在之后提供。Mondrian 这样做有几个原因：以便语音可以报告泛化结果；以便可以在多米诺骨牌中显示泛化结果；为了避免出现询问用户如何对点击和拖动进行泛化的对话框（另请参见关于语音输入的第 24 章，了解替代方案）以及为了便于添加 Tinker 的多示例功能来定义递归函数（此问题超出了本文的范围，但请参见关于 Tinker 的第 2 章）。每种风格在某些情况下或对某些用户来说可能更好。最后，Mondrian 中泛化结果的表示与 Chimera 不同。Mondrian 创建一个 Lisp 程序，而 Chimera 没有泛化结果的独立过程表示。

David Maulsby 的 Metamouse 也是一个图形编辑器，可以通过演示编程学习新过程。Mondrian 在图形操作的函数和参数结构方面有所不同。新操作会明确地作为由其参数参数化的图标操作可用，而 Metamouse 只学习单个全局过程。Metamouse 还缺少对用户可见的生成过程的任何静态描述，例如 Mondrian 的分镜脚本。

Allen Cypher 的 Eager 是一个面向 HyperCard 的通过演示编程的界面代理，它会查找重复操作并将其作为泛化候选项提出。Eager 也缺少函数和参数模型以及可见的静态表示。Brad Myers 的 Peridot 是一个由基于规则的识别过程驱动的通过演示的界面编辑器。Peridot 与 Mondrian、Metamouse 和 Chimera 的根本区别在于，它是从界面状态而不是记录的操作进行泛化的。

Mondrian 嗯，比 Eager、Peridot 和 Metamouse 少一些“热情”，因为它不会对重复操作的意图“草率下结论”。Mondrian 的可教导界面隐喻依赖于用户明确指示重复发生的位置。必须通过单击表示当前正在定义的操作的图标来指示重复操作。这在定义递归函数时尤其重要，因为函数在任何时刻都只是部分定义的，重复可能指示递归调用，也可能不指示。在激进的泛化策略（在能够正确识别操作模式的情况下更自动）与更保守的泛化策略（后者提供更大的用户控制和灵活性）之间存在权衡。

作者早先的 Tinker 系统（参见第 2 章）是一个通过演示编程系统，具有纳入多个示例以定义条件和递归过程的能力。我们打算在不久的将来将此功能引入 Mondrian。Tinker 是最通用的通过演示编程系统之一，有可能生成任何可以用 Lisp 表达的程序。

几个其他通过演示编程系统对我影响深远，包括 Laura Gould 和 Bill Finzer 的 Programming by Rehearsal 以及 Dan Halbert 的 SmallStar。引入现代通过演示编程和可视化编程系统技术的里程碑系统是 David Canfield Smith 的 Pygmalion。Chimera、Eager、Peridot、Metamouse、Tinker、Programming by Rehearsal、SmallStar 和 Pygmalion 均在本书的章节中有所描述。

MIT 媒体实验室的可见语言工作坊获得了 Alenia、Apple、DARPA、Kansa、NYNEX、Paws 和 Digital 的研究资助支持。

## 致谢

## Mondrian

### 用途与用户

| 应用领域 | 图形编辑器 |
|---|---|
| 预期用户 | 视觉思考者 |

### 用户交互

用户如何创建、执行和修改程序？

选择“新建命令”图标后，用户在示例上演示该过程。生成的过程将显示为应用程序调色板中的新图标。

关于功能和推断的反馈：

当用户执行示例时，Mondrian 使用语音描述其推断。

该过程可以作为分镜脚本查看。

### 推断

程序构造：过程调用

### 知识

信息类型和来源：

- 关于图形对象属性的信息。

- 用于对对象之间关系重要性进行排序的启发式方法。

### 实现

机器、语言、大小、日期：Macintosh，Common Lisp，约 600 KB 源代码，6 MB 映像。1991 年。

### 显著特性

Mondrian 的“多米诺骨牌”和“分镜脚本”构成了一种一致的视觉语言，用于表示内置操作和用户演示的结果。它是唯一使用自然语言反馈的 PBD 系统。

## 触发器菜单

- 挂起应用程序 cnt&opt *
- 记录触发条件 *I
- 记录触发操作 *T
- 完成触发器 *E
- 取消触发器 *.
- 应用程序中的操作 *A
- 记录像素模式 *B
- 像素模式搜索 *F
- 特定位置匹配 *M
- 一次性调用 *I
- 连续调用 *G
- 跟踪 *2
- 暂停 *3

图 1. 编程模式下的触发器，带有桌面覆盖层（显示为小点），覆盖 Macintosh 窗口。用户正在从触发器菜单中进行选择。

# Triggers：使用像素引导自动化以实现数据访问

Richard Potter

Triggers 是一个编程系统，展示了如何将简单的模式匹配应用于计算机屏幕上的像素，从而有效访问那些原本隐藏在应用程序内部且对其他通过演示编程系统不可用的数据。Triggers 通过模拟键盘和鼠标操作来调用应用程序中的算子，并通过计算机屏幕上的像素表示来访问数据。Triggers 扩展了键盘宏普及的记录/播放方式。Triggers 表明，基于像素的设备级算法是存在的、可理解的、可以轻松实现的，并且可以使编程系统在原本不可能的情况下处理数据。

### 数据访问障碍

不可访问的数据是用户编写程序来处理计算机中已存储数据时的常见障碍。对于最终用户编程来说，这一不可访问数据的障碍尤其严重，因为用户的数据通常存在于文字处理器、绘图编辑器和电子表格应用程序中，而这些应用程序的内部工作原理对用户来说是未知的。无论其编程系统使用起来多么容易，或者他们使用它的技巧多么熟练（无论是



![](img/51caaf34f55bf35295cd6b52b928f8ff_384_0.png)

图 2. 将数据与应用程序分开处理

C, PASCAL, keyboard macro, or programming by demonstration), the system is of no use if it cannot access the data of interest. This obstacle will be all the more frustrating to users when the data is clearly represented on the computer display, but cannot be accessed.
-> C、PASCAL、键盘宏或演示式编程），如果系统无法访问感兴趣的数据，则系统毫无用处。当数据清晰地显示在计算机显示器上但无法访问时，这一障碍对用户来说会更加令人沮丧。

The Triggers programming system is part of an ongoing research project to show how simple pattern matching on the pixel representations in the computer display buffer can significantly enhance a programming system's ability to access data. Because pixel representations are low-level, the algorithms that make use of this representation are different from what one would expect for a given task. Triggers demonstrates that these algorithms exist, are understandable, accomplish useful tasks, and can be easily implemented.
-> Triggers 编程系统是正在进行的研究项目的一部分，旨在展示如何通过对计算机显示缓冲区中像素表示进行简单的模式匹配，显著增强编程系统访问数据的能力。由于像素表示是低级别的，利用此表示的算法与人们对给定任务所期望的算法不同。Triggers 证明这些算法存在、可理解、能够完成有用任务，并且可以轻松实现。

Pixel-based data access seems to run counter to the widely acknowledged fact that high-level data and constructs improve programming productivity. Unfortunately, this fact has led to widespread acceptance of a conclusion that, strictly speaking, does not logically follow: that programming with low-level data and operators is inherently inefficient. This research shows that the inherent visual nature of pixels, the high degree of regularity of modern graphical user interfaces, and the user's extensive familiarity with the display content make programming at the pixel level appropriate.
-> 基于像素的数据访问似乎与广泛认可的事实相悖，即高级数据和结构能提高编程生产力。不幸的是，这一事实导致广泛接受一个严格来说并不在逻辑上必然成立的结论：即使用低级数据和操作符进行编程本质上是低效的。本研究表明，像素固有的视觉特性、现代图形用户界面的高度规则性以及用户对显示内容的广泛熟悉度，使得在像素级别进行编程是合适的。

Programming systems can process data that the user creates with applications using two main strategies. One is to process the data separately from the application (Figure 2). First the programming system must obtain a copy of the data from the application, perhaps through the file system or a paste buffer. Then the user's program processes the data. The advantage of this approach is that the programming system has a private copy of the data and can process it with much speed and flexibility.
-> 编程系统可以使用两种主要策略来处理用户通过应用程序创建的数据。一种是将数据与应用程序分开处理（图 2）。首先，编程系统必须从应用程序获取数据副本，可能通过文件系统或粘贴缓冲区。然后，用户的程序处理数据。这种方法的优势在于编程系统拥有数据的私有副本，并可以以很高的速度和灵活性处理它。

Processing data separately from the applications also has several disadvantages. One is that often the data produced by an application is so richly encoded that the user cannot justify learning how to write an algorithm sophisticated enough to process it. If the user expects to return the results of the processing back into the application for further manual processing then the algorithm must also output data in the application's coded format. Another problem is that the overhead of exporting data from the application and importing the data back into the application can undermine the benefits of automating.
-> 将数据与应用程序分开处理也有几个缺点。一个是应用程序生成的数据通常编码得非常丰富，以至于用户无法证明学习如何编写足够复杂的算法来处理它是合理的。如果用户希望将处理结果返回到应用程序中以进行进一步的手动处理，那么算法还必须以应用程序的编码格式输出数据。另一个问题是，从应用程序导出数据并将数据导回应用程序的开销可能会削弱自动化的好处。

The techniques described in this chapter are a special case of the second strategy which is to *process the data by manipulating the application*. For this strategy, the user's programming system invokes operators (features) of the application in an order that achieves the desired automation and thus processes the data indirectly. In terms of data access, this strategy merely transforms the data access problem to another form (Figure 3). Now the user's challenge is to have the programming system *invoke operators* of the application. The programming system must also be able to *access data* within the application if algorithms with conditionals and loops are to be possible.
-> 本章描述的技术是第二种策略的特例，即*通过操作应用程序来处理数据*。对于这种策略，用户的编程系统按特定顺序调用应用程序的操作符（功能），以实现所需的自动化，从而间接处理数据。就数据访问而言，这种策略仅将数据访问问题转换为另一种形式（图 3）。现在用户的挑战是让编程系统*调用应用程序的操作符*。如果要实现带有条件和循环的算法，编程系统还必须能够*访问应用程序内的数据*。

An algorithm that processes data within an application takes on a form different from that of an equivalent algorithm in a language like C. For example, two algorithms that move the top line of a buffer to the end of the buffer appear in Figure 4. Notice that the elisp algorithm avoids all the looping constructs required in the C algorithm by building on the special functionality of Emacs. In effect, the execution environment of the program has partially changed from the stacked activation records and global variables of a traditional programming language, to the document of the application.
-> 在应用程序内处理数据的算法与类似 C 语言中的等效算法形式不同。例如，图 4 中展示了两个将缓冲区顶行移动到缓冲区末尾的算法。请注意，elisp 算法通过利用 Emacs 的特殊功能，避免了 C 算法中所需的所有循环结构。实际上，程序的执行环境已部分从传统编程语言的堆栈激活记录和全局变量，变为应用程序的文档。

Because the operators and data of these algorithms often appear in the user interface of the application, algorithms take on a form that the user can *demonstrate* with the user interface of the application. Thus much of the research discussed in this book addresses the data access obstacle by embedding programming systems within applications. This body of research, however, mostly waives the logistics of how a programming system invokes operators and accesses data in an application in order to concentrate on user interface issues.
-> 由于这些算法的操作符和数据通常出现在应用程序的用户界面中，算法采用了一种用户可以使用应用程序的用户界面来*演示*的形式。因此，本书讨论的大部分研究通过将编程系统嵌入应用程序来解决数据访问障碍。然而，这一研究领域大多放弃了编程系统如何在应用程序中调用操作符和访问数据的后勤细节，以专注于用户界面问题。

## Communication protocols
-> ## 通信协议

Processing the data by manipulating the application requires that a communication protocol exist between the application and the programming system. One way to effect this protocol is to build the programming system into the application. HyperCard and Toolbook are good examples of this approach with their scripting languages. Another example is the Emacs text editor which has a built-in programming language so extensive that much of Emacs is written in its own programming language.
-> 通过操作应用程序来处理数据，要求应用程序与编程系统之间存在通信协议。实现此协议的一种方法是将编程系统构建到应用程序中。HyperCard 和 Toolbook 是这种方法的良好示例，它们使用脚本语言。另一个示例是 Emacs 文本编辑器，它拥有一个非常广泛的内置编程语言，以至于 Emacs 的大部分是用其自身的编程语言编写的。

Another way to effect this protocol is by establishing a protocol especially for interapplication communication. Any programming system and application that both follow the standard protocol can then communicate, allowing the programming system to manipulate the application. Apple Events in System 7 on the Macintosh is an effort in this direction [Apple 91]. Applications and programming systems that follow these protocols are just becoming available.
-> 实现此协议的另一种方法是建立专门用于应用程序间通信的协议。任何同时遵循标准协议的编程系统和应用程序都可以相互通信，从而允许编程系统操作应用程序。Macintosh 上的 System 7 中的 Apple Events 是这一方向的努力 [Apple 91]。遵循这些协议的应用程序和编程系统刚刚开始出现。

![](img/51caaf34f55bf35295cd6b52b928f8ff_385_0.png)

Figure 3. Processing data by manipulating the application
-> 图 3. 通过操作应用程序来处理数据

Figure 4. Two algorithms that move a line of text from the beginning of a buffer to the end. The left algorithm is in C and assumes the buffer is an array. The right algorithm is in elisp and assumes the buffer is an Emacs buffer.
-> 图 4. 两个将文本行从缓冲区开头移动到末尾的算法。左侧算法使用 C 语言，并假设缓冲区是一个数组。右侧算法使用 elisp，并假设缓冲区是一个 Emacs 缓冲区。

```
int i, out;
char temp[1000];
/* copy first line to temp buffer */
while (buffer[in] != NEWLINE) temp[i++] = buffer[in];
temp[i] = NEWLINE;
/* move rest of buffer forward */
out = i++;
while (buffer[++i] != 0) buffer[out++] = buffer[i];
/* copy line from temp buffer to end of buffer */
while (temp[++i] != NEWLINE) buffer[out++] = temp[i];
buffer[out++] = 0;
(defun top-line-to-end ()
  (beginning-of-buffer)
  (next-line 1)
  (all-region 1 (point))
  (kill-region)
  (end-of-buffer)
  (yank)
)
```

There are times when these protocols are the weak link to achieving data access. As is the case today, sometimes the standard protocols are too new and few applications follow them. Sometimes the protocol is not extensive enough to access the specific piece of data that needs to be accessed. Still, because these protocols are specially designed for interprocess communication, they represent a necessary step forward in allowing programming systems to efficiently access data within applications.
-> 有时，这些协议是实现数据访问的薄弱环节。如今天的情况一样，有时标准协议太新，很少有应用程序遵循它们。有时协议不够广泛，无法访问需要访问的特定数据。尽管如此，由于这些协议专门用于进程间通信，它们代表了允许编程系统高效访问应用程序内数据的必要进步。

## Device-level protocols
-> ## 设备级协议

An alternative to using specially established protocols is for programming systems to take advantage of a protocol that was established for other reasons. In particular, the user interface hardware devices represent an implicit communication protocol for invoking the operators and accessing the data of applications (Figure 5). These devices (i.e. the keyboard, mouse, bitmapped display, character display, touchscreen, trackball, etc.) have become standardized to the point where they follow an established protocol that is remarkably independent of the computer system or operating system. We call programming systems that use this protocol device-level programming in the user interface.
-> 使用专门建立的协议的替代方案是，编程系统利用为其他目的建立的协议。特别是，用户界面硬件设备代表了一种隐式通信协议，用于调用应用程序的操作符并访问其数据（图 5）。这些设备（即键盘、鼠标、位图显示器、字符显示器、触摸屏、轨迹球等）已标准化到遵循一个既定协议的程度，该协议与计算机系统或操作系统显著独立。我们称使用此协议的编程系统为用户界面中的设备级编程。

Many commercial systems have taken advantage of this protocol in the form of keyboard macros. Keyboard macros basically work by simulating the algorithmic actions of the user at the keyboard. In theory, any operator that the user can invoke from the keyboard can be invoked by a keyboard macro program.
-> 许多商业系统已以键盘宏的形式利用了此协议。键盘宏基本上通过模拟用户在键盘上的算法操作来工作。理论上，用户可以从键盘调用的任何操作符都可以由键盘宏程序调用。

Compared with how easy they are to implement, keyboard macro systems add a surprising amount of power. Adding merely a keystroke recorder and a playback mechanism, designers can include a significant degree of programmability into their software systems. When placed inside a functionally rich application, macros can automate some surprisingly sophisticated tasks, even though the macro mechanism itself has no domain knowledge other than that of the keyboard input stream. When implemented as part of the operating system, the utility of the keyboard macro is automatically inherited by all the applications of the operating system. Probably for these reasons, keyboard macros can be found in applications as diverse as operating systems, word processors and spreadsheets. They are a good investment. With the advent of graphical user interfaces, keyboard macros have been extended to also simulate the user's interactions with the mouse.
-> 与其实现有多容易相比，键盘宏系统增加了惊人的功能。仅添加一个按键记录器和播放机制，设计师就可以将相当程度的可编程性纳入其软件系统。当放置在功能丰富的应用程序中时，宏可以自动化一些出人意料的复杂任务，尽管宏机制本身除了键盘输入流之外没有领域知识。当作为操作系统的一部分实现时，键盘宏的实用性会自动继承到操作系统的所有应用程序中。可能正是出于这些原因，键盘宏可以在操作系统、字处理器和电子表格等多种应用程序中找到。它们是一项很好的投资。随着图形用户界面的出现，键盘宏已扩展到也能模拟用户与鼠标的交互。

Unfortunately, users often find that macros are very sensitive to the state of an application and thus too fragile. For example, the keypress “y” can have drastically different semantics depending on whether the system is accepting a file name or waiting for the response to a “yes/no” prompt. These limitations are accentuated in graphical user interfaces where time and screen location are important factors. The semantics of a mouse click can depend on time, because some user interface artifacts, like dialog boxes, can be transient. The semantics of a mouse click also change as icons and windows are moved about the computer display. These problems are so severe that purely device-level keyboard/mouse macros are practically useless for graphical user interfaces.
-> 不幸的是，用户通常发现宏对应用程序的状态非常敏感，因此过于脆弱。例如，按键“y”的语义可能因系统是正在接受文件名还是等待对“是/否”提示的响应而截然不同。这些限制在图形用户界面中更加突出，因为时间和屏幕位置是重要因素。鼠标单击的语义可能取决于时间，因为某些用户界面工件（如对话框）可能是短暂的。鼠标单击的语义也会随着图标和窗口在计算机显示器上移动而改变。这些问题非常严重，以至于纯设备级键盘/鼠标宏对图形用户界面几乎毫无用处。

Algorithms for keyboard macros are drastically different from algorithms in traditional programming languages or algorithms that control applications through formal protocols. For example, the algorithm in Figure 6 does the same line-moving task as the algorithms in Figure 4. The algorithm is simply what the user would type if accomplishing the task manually. Raw keystrokes in isolation are very cryptic and contain very little semantic content. This has led to the popular explanation that keyboard/mouse macros are limited because they interact on too low a level [Halbert 84]/[Cyper 91a].
-> 键盘宏的算法与传统编程语言中的算法或通过正式协议控制应用程序的算法截然不同。例如，图 6 中的算法执行与图 4 中算法相同的行移动任务。该算法只是用户手动完成任务时会输入的内容。孤立的原始按键非常晦涩，包含的语义内容很少。这导致了普遍的解释，即键盘/鼠标宏受限是因为它们在过低的级别上进行交互 [Halbert 84]/[Cyper 91a]。

A more telling reason for the limitations of device-level keyboard/mouse macros is that, as a programming system, their input/output is almost exclusively output. In other words, operators are invoked, but data is not accessed. Here the simulat-
-> 设备级键盘/鼠标宏受限的一个更有说服力的原因是，作为编程系统，它们的输入/输出几乎完全是输出。换句话说，会调用操作符，但不会访问数据。这里的 simulat-

![](img/51caaf34f55bf35295cd6b52b928f8ff_387_0.png)

Figure 5. Processing data by simulating the user at the user interface
-> 图 5. 通过在用户界面模拟用户来处理数据

```
^ [<^@^N^W^ [>^Y
```

Figure 6. A device-level algorithm that moves a line of text from the beginning of a buffer to the end of a buffer to the end. The buffer is assumed to be an Emacs buffer and the application to be Emacs. A particular set of key bindings is assumed.
-> 图 6. 一个设备级算法，将文本行从缓冲区开头移动到缓冲区末尾。假设缓冲区是 Emacs 缓冲区，应用程序是 Emacs。假设一组特定的键绑定。





ing of user actions breaks down because the algorithms can not observe the state of the application to decide appropriate actions. Without data access, only straight line algorithms are possible because conditionals and loops have no basis to make logical tests.

In short, keyboard macros are a mixed success in terms of overcoming the data access obstacle. They are remarkably good at directing the processing of data residing in diverse applications, but they are severely limited by a data access problem of their own. They can process the data by invoking operators in the application, but they can not access enough information to support more than the simplest of algorithms.

Researchers and commercial products have explored various ways to avoid the need for data access. The simplest has been to include time delays into macros. Rather than test for a certain condition being true, like the appearance of a dialog box, these macros simply include a time delay that hopefully ensures that the condition becomes true before playback of the macro continues.

Some macro systems have abandoned the purely device-level approach by recording information from the operating system into the macro. For example, suppose the user clicks on a check box to turn it on. Check boxes are often implemented as toggles, so a simple replay of the mouse click would toggle the setting, and not set it as the user intended. A macro system utilizing information from the operating system records that the click set a particular check box. When the macro is replayed, the macro system locates the particular check box and sets it by manipulating the operating system.

Higher-level constructs have many advantages as discussed in Chapter 22, but they also have a cost. Macros lose the simplicity that made them an easy addition to most any software system because the semantics of every operation in the user interface has to be integrated into the macro system. The complexity to the user can increase because the user must be aware of how the macro system interprets these semantics. For example, if the user actually wanted to toggle the check box, the higher-level semantics could interfere.

## 使用像素的设备级数据访问

The goal of this research is to show that a properly designed programming system can more thoroughly use the implicit device-level communication protocol defined by the user interface hardware devices. As with normal macros, the output side of the device-level protocol will be simulated keyboard and mouse actions which manipulate the applications into processing the data of interest. The key will be to find a way to make effective use of the input side of the device-level protocol which consists of the pixel data of the computer display hardware. Given these constraints, the algorithms of such a programming system will obviously take on a special form. The major questions for this research are:

- Do useful pixel-based algorithms exist?
- Can these algorithms be easily understood?
- Can these algorithms be easily implemented?
- Do they allow a programming system to process data in situations where the data would otherwise be inaccessible?

Others have researched the merits of programming systems that emphasize data in pixel form. Scott Kim noted that the pixel representations on a computer display are secondary representations of data structures hidden in the computer [Kim 88]. He asked whether the roles could be reversed and the visual pixel representation could become the primary data structure. His text editor VIEWPOINT showed that a system was possible where all state information is represented visually in pixel form. He defined the principle of visibility to encapsulate this ideal. He goes on to discuss many other elegant ideas about pixel based computing.

George Furnas created a system called BITPICT that manipulated a matrix of pixels that served as a blackboard of a production system [Furnas 91]. Each rule in the production system searches for occurrences of a small pixel pattern within the blackboard and replaces them with another pixel pattern. Using nothing but these pixel substitutions, very intuitive rule sets can visually compute the sum of pixel representations of Roman numerals. Furnas uses BITPICT as evidence that graphical deduction systems are possible that use two-dimensional graphics in the same way as symbolic deduction systems use one-dimensional sentences of symbols.

Triggers is a programming system for implementing and testing device-level algorithms. A Triggers program is an ordered set of triggers. Each trigger contains a set of condition steps and a set of action steps. Both the condition steps and the action steps are recorded in a macro-like fashion.

When a Triggers program is run, each condition is tried in turn starting with the first. When a trigger is tried, each of the condition steps are executed sequentially and act as tests which may succeed or fail. If any of the condition steps fail, then the trigger does not fire and the next trigger is tried. If there is no next trigger then the first trigger is tried again. If all the condition steps succeed then the trigger fires and all of its action steps are executed. If a trigger fires then the rest of the triggers are skipped and each trigger is tried again starting with the first.

![](img/51caaf34f55bf35295cd6b52b928f8ff_390_0.png)

Figure 7. The three special purpose markers are shown along with two general purpose markers and a rectangle. Marker#2 is the current base marker as indicated by the line cursor extending from it.

The basic design philosophy of Triggers is to model the user doing algorithmic actions. Unlike a simple keyboard macro that blindly does a sequence of actions, Triggers models the user as an agent that only does a set of actions if the state of the computer deems it appropriate. This state includes the computer display, the mouse location, and state information kept internal to Triggers. Triggers may only influence the state of the computer by the firing of a trigger.

The internal state of Triggers includes markers, rectangles, and flags. A marker stores the coordinates of a point on the computer display. There are several special purpose markers (Figure 7). The cursor marker always points to the current mouse location. The screen marker always points to the upper left corner of the computer display. The match marker points to where the last pixel pattern search found the pixel pattern. A rectangle is a pair of markers representing the upper-left and lower-right corners of a rectangular area of the computer display. Markers and rectangles are placed to specify pixel pattern tests. Flags are Boolean true/false values that allow a Triggers program to remember the truth of conditions that are no longer reflected in the display content, or that certain actions have already been taken.

The condition steps of a trigger test the value of flags, test for pixel patterns on the computer display, and to move the markers necessary to specify the pixel pattern tests. One type of pixel pattern test is the specific location match. If the specified rectangular pattern appears at a specific location, then the test succeeds, otherwise it fails. The specific location is specified as a constant offset from one of the markers.

The only other type of pixel pattern test is the *pixel pattern search*. This test searches a given rectangular area on the computer display for a rectangular pattern. The bounds of the rectangular area are specified by setting the upper-left and the lower-right corner of a rectangle a constant offset from markers. A different marker may be used for each corner (Figure 8). The search area is scanned from left to right and top to bottom until the first instance matching the pattern is found. If a match is found, the *match marker* is placed there and the test succeeds. Otherwise, the test fails. The mouse cursor is hidden during both types of pixel pattern tests so that the pixels representing the mouse cursor do not interfere.

Several tests may appear among the condition steps of a trigger. If several steps are executed before one fails, then all marker locations are reset to where they were before the trigger was tried. This ensures that only a trigger that fires changes the state of the computer. If all steps succeed then the markers are left in place so that the action steps may be specified relative to the results of pixel pattern searches.

The action steps change the state of the computer by simulating user actions and setting internal flags. Three types of user actions may be simulated. One is the clicking or double clicking of the mouse at a location specified by a constant offset from one of the markers. The second is the linear mouse drag which is specified as a mouse down at one location and mouse up at another location. The mouse is dragged in a straight line between the two locations which are both specified as a constant offset from markers. The third simulated user action is a keypress. Because these steps might irreversibly change the state of the computer, they may only appear in the action steps of a trigger.

A Triggers program is invoked by pressing a combination of keys on the Macintosh keyboard. A running Triggers program continuously tries triggers until either a special stop action is executed or the user explicitly stops the Triggers program by pressing a special key on the keyboard. For debugging, there is a one pass invocation that tries each trigger in turn until one fires or all have been tried.

One can imagine many ways to extend Triggers' functionality. Patterns of shapes other than rectangles could be made possible by including wildcard pixels. The sequence of the condition steps make conjunctions of tests easy to implement,

![](img/51caaf34f55bf35295cd6b52b928f8ff_391_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_391_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_391_2.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_391_3.png)

Figure 8. The above sequence shows the upper-left corner of the rectangle being set an offset of 14 right and 52 down from the screen marker and the lower-right corner being set an offset of 26 right and 26 down from the cursor marker.





但目前尚未提供实现析取或否定的自然方式。内部软件应充实整数、实数、字符串和像素映射。应支持非线性拖拽。可以支持更具表现力的调用。但即使功能有限，Triggers 也是一个非常有用的编程系统，并证明了在随后的示例中基于像素的数据访问的适当性。

## 示例

![](img/51caaf34f55bf35295cd6b52b928f8ff_392_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_392_1.png)

图 9. MacDraw II 中选定的文本字段以及用圆角矩形包裹的同一字段。

### 圆角矩形包裹

第一个示例是自动化在 MacDraw II 中将文本字段用圆角矩形包裹。一旦用户创建了特定大小和位置的文本字段，目标就是让编程系统创建一个略大于文本字段的圆角矩形，将其放置在围绕文本字段的位置，然后将其与文本字段分组为一个对象（图 9）。

要自动化此任务，编程系统必须以某种方式访问文本字段的大小和位置。C 语言中的算法可能具有图 10 所示的基本结构。然而，设备级算法必须模拟用户如何以算法方式手动完成任务。MacDraw II 不允许用户通过输入数字来指定圆角矩形的大小，因此设备级算法必须通过选择圆角矩形工具并拖动鼠标正确距离来创建矩形。所需要的只是一种可靠的方法，通过对像素表示进行模式匹配来确定鼠标坐标中文本字段的大小和位置。MacDraw II 方便地在选定的文本字段周围放置一个灰色边界框，因此设备级算法可以通过搜索该框的碎片来确定大小和位置。将圆角矩形包裹在文本字段周围并将两者分组在一起的完整设备级算法如图 14 所示。该算法假设文本字段已被选中，并且鼠标光标位于文本字段左上角内部且靠近该角。

可使用 Triggers 验证此设备级算法，方法是记录一个触发器，将步骤 1-5 作为条件，步骤 6-10 作为操作，这样除非找到文本字段边界框的所有边，否则触发器不会创建圆角矩形。要开始录制，用户首先选择一个示例文本字段，并按算法要求将鼠标光标放置在文本字段内部。用户随后通过按下 control 和 option

```
{
    RoundedRectangle = New(RoundedRectangle);

    RoundedRectangle->location.x = SelectedTextField->location.x - 5;
    RoundedRectangle->location.y = SelectedTextField->location.y - 5;

    RoundedRectangle->size.x = SelectedTextField.size->x + 10;
    RoundedRectangle->size.y = SelectedTextField.size->y + 10;

    MoveBackward(RoundedRectangle); /*move behind text field*/
    Group(RoundedRectangle, SelectedTextField);
}
```

图 10. 在 MacDraw II 中将圆角矩形包裹在文本字段周围的合理 C 算法。

键同时切换到编程模式。此时屏幕被桌面毯子以及漂浮在所有 Macintosh 窗口之上的特殊小部件和窗口覆盖。桌面毯子清楚地表明 Macintosh 应用程序已挂起，用户现在正在与 Triggers 交互。光标标记记住了鼠标光标的位置，以便鼠标可用于与 Triggers 交互。用户从 Triggers 菜单中选择 Record Trigger Conditions，如本章开头的图 1 所示。

![](img/51caaf34f55bf35295cd6b52b928f8ff_393_0.png)

图 11. 指定搜索区域的矩形放置在光标标记上方。

标记放置、矩形角放置、鼠标单击和鼠标拖动均记录为相对于当前基准标记的常量偏移。由于步骤 1 的搜索是相对于光标的，用户双击光标标记将其设为基准标记。线状光标从基准标记延伸并跟随鼠标位置，清楚地指示步骤是相对于哪个标记记录的。用户通过拖动矩形的角来标记光标上方的搜索区域，从而演示算法的步骤 1（图 11）。然后通过从 Triggers 菜单中选择 Record Pixel Pattern 并将选择矩形放置在文本字段边界框的一小部分周围来指定像素模式。桌面毯子消失，以免所选模式被遮挡（图 12）。通过从 Triggers 菜单中选择 Pixel Pattern Search 完成搜索。匹配标记现在位于边界框顶部（图 13）。

![](img/51caaf34f55bf35295cd6b52b928f8ff_393_1.png)

图 12. 用户指定搜索的像素模式，使其如同构成文本字段边界框一小部分的像素一样。在用户指定像素模式时，桌面毯子被移除。

![](img/51caaf34f55bf35295cd6b52b928f8ff_393_2.png)

图 13. 匹配标记指向 MacDraw II 文本字段边界框的顶部。

- 步骤 1 - 在鼠标光标上方的矩形区域内搜索文本字段边界框顶部线条（ ）的一部分。
- 步骤 2 - 在（ ）下方和左侧的区域内搜索左边缘（ ）的一部分。
- 步骤 3 - 记住（ ）的位置。
- 步骤 4 - 在（ ）右侧的区域内搜索右边缘（ ）的一部分。
- 步骤 5 - 在（ ）下方和左侧的区域内搜索底部边缘（ ）的一部分。

![](img/51caaf34f55bf35295cd6b52b928f8ff_394_0.png)

- 步骤 6 - 将鼠标单击在计算机显示器左上角下方 119 像素、右侧 18 像素的位置。这将选择圆角矩形工具。该算法假设 MacDraw II 窗口位于默认位置。更复杂的算法可以在没有此假设的情况下工作。
- 步骤 7 - 从（ ）左上方的位置开始拖动鼠标，到（ ）右下方的位置。这将绘制具有正确大小和位置的圆角矩形。
- 步骤 8 - 在按下 command 键的同时按下 "J" 键。这是 MacDraw II 将圆角矩形移至文本字段后面的命令。
- 步骤 9 - 在按下 shift 键的同时，单击（ ）右下方的位置，使文本字段在圆角矩形之外也被选中。
- 步骤 10 - 在按下 command 键的同时按下 "G" 键。这是 MacDraw II 将文本字段和圆角矩形分组为一个对象的命令。

图 14. 在 MacDraw II 中将圆角矩形包裹在文本字段周围的设备级算法。

步骤 2 的搜索是相对于上次搜索找到模式的位置来指定的，因此用户现在双击 *匹配标记* 将其设为 *基准标记*。通过放置矩形使其延伸至上一次匹配的下方和左侧来指定新的搜索区域。步骤 2 的其余部分完成方式与步骤 1 类似。

算法的步骤 3 通过将 *标记#1* 拖动到 *匹配标记* 附近的任意位置来记录，该匹配标记已由步骤 2 的搜索更新（图 15）。步骤 4 和 5 的记录方式与步骤 2 的搜索类似。此时，*标记#1* 有效地标记了文本字段的左上角，*匹配标记* 标记了右下角（图 16）。用户现在准备好记录触发器的操作步骤，并从 **Triggers 菜单** 中选择 **记录触发器操作**。

步骤 6 通过双击 *屏幕标记* 将其设为 *基准标记* 来记录。然后从 **Triggers 菜单** 中选择 **记录应用程序操作**，并移除 *桌面毯子*，表明 MacDraw II 将响应鼠标单击。用户只需单击一次圆角矩形工具（图 17），然后单击 **Triggers 菜单** 以重新激活 *桌面毯子*。

步骤 7 的鼠标按下相对于 *标记#1*，因此用户双击它将其设为 *基准标记*。鼠标释放应相对于 *匹配标记*，因此用户三击 *匹配标记* 将其设为 *鼠标释放标记*。像往常一样，*线状光标* 从 *基准标记* 跟随鼠标，但现在还有一条线从 *鼠标释放标记* 跟随。再次选择 **记录应用程序操作**，用户演示创建具有正确大小和位置的圆角矩形的鼠标拖动。用户以宏类似的方式继续演示步骤 8、9 和 10。用户通过从 **Triggers 菜单** 中选择 **完成触发器** 完成触发器。

使用当前界面，记录所有这些步骤不到三分钟，不包括制定这些步骤的时间。如果用户现在创建一个新文本字段，将光标放置在文本字段边界框内部，并运行 Triggers 程序，该字段将在不到两秒内被圆角矩形包裹并与其分组。

![](img/51caaf34f55bf35295cd6b52b928f8ff_395_0.png)

图 15. 相对于 *匹配标记* 移动 *标记#1* 有效地标记了文本字段边界框的左上角。

![](img/51caaf34f55bf35295cd6b52b928f8ff_395_1.png)

图 16. 四次像素模式搜索后，*标记#1* 和 *匹配标记* 有效地标记了文本字段的大小和位置。

![](img/51caaf34f55bf35295cd6b52b928f8ff_395_2.png)

图 17. 用户演示选择圆角矩形工具。线状光标指示屏幕标记是当前基准标记。桌面毯子已移除，表明 MacDraw II 将响应鼠标单击的录制。





## 缩短线条

第二个示例是编写一个程序，在 MacDraw II 中缩短一条线，使其端点与任意形状相交。用户应能指示一条线，并让编程系统像图 18 中的每条线那样自动缩短它。

考虑如何在 C 中自动化此任务很有趣。首先，人们可能会考虑编程系统可以乐观地访问哪些原始信息。人们很容易想象，端点和可能的线长可以被访问。线与另一个对象相交的点不太可能存在。如果程序依赖于类似 Apple Events 的协议，则不太可能包含交点等信息。C 算法可能需要在对象中搜索，并使用计算几何显式计算交点。每种类型的对象（矩形、线、多边形、椭圆等）都将是特殊情况，使算法变得复杂。

相比之下，交点以像素形式清晰地显示在屏幕上。用户可以轻松（虽然繁琐）地通过查看像素表示手动完成此任务，而无需使用计算几何。事实上，屏幕缓冲区可能是计算机中信息被显式表示的唯一位置！图 21 显示了一个设备级算法，它自动化了此任务，适用于缩短水平线的左端。该算法非常简单，以至于将此算法与其他三种情况的算法结合起来，就可以轻松构建一个处理垂直线和水平线任何端点的通用算法。

图 21 中的四步算法可以通过创建一个持续搜索所选水平线左端的触发器来使用 Triggers 进行验证。图 19 显示了步骤 1 搜索的像素模式规范。图 20 显示了步骤 3 后记录算法的状态，并显示了 Triggers 当前不具备的缩放功能的需求。Marker#1 是基准标记，如从其延伸的线光标所示。匹配标记是鼠标抬起标记，如较窄的线所示。一旦用户完成触发器的录制，就可以调用 Triggers 程序连续运行。当用户选择每条线时，触发器会自动触发并缩短线条。

- 步骤 1-在鼠标光标周围的矩形区域内搜索所选水平线的左端点（ [icon] ）。
- 步骤 2-记住 [icon] 的位置。
- 步骤 3-在包含该线及其下方像素行的两像素高区域内（相对于找到 [icon] 的位置指定）搜索第一个延伸至线下方的像素（ [icon] ）。

![](img/51caaf34f55bf35295cd6b52b928f8ff_397_0.png)

- 步骤 4-从 [icon] 右下方的位置拖动鼠标到 [icon] 右侧的位置。这通过拖动端点来缩短线条。

## 模拟浮动菜单

能够读取屏幕像素的编程系统为调用新自动化的新颖方式打开了机会。之前的 Triggers 程序以用户可以选择线条并自动调用自动化的方式展示了这一点的一个小示例。我们实现的另一个示例是在没有浮动工具板的应用程序中创建浮动工具板。工具板的位图图像可以放置在 MacDraw II 中，并可以设置触发器来查看鼠标光标是否位于这些幻象工具之上。单击位图图像会导致选择，这可以通过像素模式搜索轻松检测。另一个像素模式搜索可以确定光标位于哪个工具之上，然后触发器操作可以自动选择相应的真实工具并将鼠标返回到幻象工具板，从而模拟真正的浮动菜单（图 22）。

## 粗体文本

基于像素的算法不仅限于图形。第三个示例是将文本格式化语言的代码转换为 MacWrite II 中的 WYSIWYG 形式。例如，假设粗体文本在文本格式化语言中通过用“B”前缀的尖括号括起来的文本来表示。MacWrite II 具有

图 21. 一个设备级算法，用于查找水平线的左端点并将其缩短到第一个相交对象的边缘。

![](img/51caaf34f55bf35295cd6b52b928f8ff_397_1.png)

图 22. 一个普通的 MacDraw II 对象，可以将其制成功能性浮动菜单。

- 步骤 1-按住命令键的同时按“F”键。这是 MacWrite II 中打开查找对话框的命令。
- 步骤 2-按“B”键，然后按“<”键。这会输入 MacWrite II 要查找的文本模式。
- 步骤 3-按“enter”键。这会开始搜索。
- 步骤 4-在左上角为 (11,44)、右下角为 (580,268) 的矩形中搜索高亮“B<”的像素模式。该算法假设文档窗口具有特定的大小和位置。更复杂的算法可以在没有此假设的情况下工作。
- 步骤 5-记住高亮“B<”的位置。
- 步骤 6-在 MacWrite II 文档窗口中搜索“>”的像素模式。
- 步骤 7-在高亮“B<”的位置单击鼠标。这会选择文档窗口。
- 步骤 8-在找到“>”的位置稍微向下和向右单击鼠标。这会将文本光标放在“>”之后。
- 步骤 9-按删除键。这会从 MacWrite II 文档中删除“>”。
- 步骤 10-按住 shift 键的同时，在找到高亮“B<”的位置稍微向右和向下单击鼠标。这会选择所有要更改为粗体的文本。
- 步骤 11-按住命令键的同时按“B”键。这会将所选文本加粗。
- 步骤 12-按左箭头键。这会取消选择文本并将文本光标放在加粗文本的左边缘。
- 步骤 13-按两次删除键。这会从 MacWrite II 文档中删除“B<”。

高亮 "B<" =

![](img/51caaf34f55bf35295cd6b52b928f8ff_398_0.png)

">" =

![](img/51caaf34f55bf35295cd6b52b928f8ff_398_1.png)

图 23. 一个设备级算法，用于将 MacWrite II 中被 "B<" 和 ">" 包围的文本更改为粗体。

一个查找和替换功能，可以更改某个字符串所有出现的样式，但无法查找 "B<" 和 ">" 之间的所有文本。

图 23 显示了自动化此任务的设备级算法。该算法可以使用两个触发器实现。第一个触发器根据算法步骤 1-3 的规定操纵 MacWrite II 来搜索文本字符串 "B<"。第二个触发器等待成功搜索完成，在计算机显示器上找到高亮 "B<" 和 ">" 的像素表示，然后使用此信息将括起来的文本加粗并删除 "B<" 和 ">"，如步骤 4-13 所示。

![](img/51caaf34f55bf35295cd6b52b928f8ff_398_2.png)

图 24. 单击标志的当前状态会记录一个测试，当运行 Triggers 程序时，如果标志处于该状态（在此例中为 FALSE），则该测试将成功。标志上的标签可以由用户设置。

将文档加载到 MacWrite II 后，用户切换到编程模式并开始录制第一个触发器的条件步骤。需要一个标志来确保此触发器不会重复触发，因此用户单击其中一个标志来记录标志应为 FALSE（图 24）。然后用户将步骤 1-3 录制到触发器的操作步骤中，并再录制一个将标志状态更改为 TRUE 的步骤。

![](img/51caaf34f55bf35295cd6b52b928f8ff_399_0.png)

图 25. 匹配标记指向 MacWrite II 找到 "B<" 的位置。

算法的步骤 7-13 依赖于步骤 4-6 成功，因此步骤 4-6 作为条件步骤出现在第二个触发器中。用户通过记录标志应为 TRUE 作为第一步来开始录制第二个触发器。步骤 4-6 使用直接操作进行录制，就像之前的示例一样，并且 marker#1 用于记住位置，如步骤 5 所要求。图 25 显示了步骤 4 的搜索录制后的匹配标记。用户录制步骤 7-13，特别注意为每个操作正确设置基准标记。用户录制一个最终操作步骤，将标志设回 FALSE，并从 Triggers 菜单中选择“完成触发器”。一旦用户调用 Triggers 程序，文件中被 "B<" 和 ">" 包围的所有文本实例都将更改为粗体。

## 局限性

Triggers 采用的用户界面方法中的设备级编程存在局限性。一个局限性是设备以低级别表示数据，这些数据不直接映射到用户的目标。用户必须将这些低级构造映射到其高级目标，这本身并不是什么大问题——用户在手动完成任务时做得相当好。问题在于用户需要找到算法映射，而用户对此不太熟练。有时，设备级表示的歧义性使得算法映射变得不可能。





另一个限制是，设备级算法的运行效率低于使用高级数据结构的算法。用户界面设备 I/O 通常被优化为仅足以应对人类速度。因此，设备 I/O 瓶颈可能限制自动化所追求的潜在速度提升。设备级信息并未以最紧凑的形式表示，这导致更多低效率。例如，应用程序级别占用一个字节存储的字符，在彩色像素表示中可能占用 100 字节或更多。

设备级程序通常依赖于用户界面的表面特性，这使得它们很脆弱。例如，重新分配命令键的含义、更改字体大小或重新排序工具调色板上的工具，都可能导致现有的设备级程序失效。这使得创建足够健壮以供存档或共享的算法变得复杂。因此，适合设备级技术的机会大多局限于最终用户编程，因为其收益足以抵消这一限制。

第四个限制是只有一组用户界面设备。其后果之一是用户和编程系统必须共享这些设备。编程系统在执行任务时必须完全控制设备，因此自动化任务很难在后台执行。所有中间副作用也会显示出来，这可能会对用户造成不必要的干扰。

## 实现细节

Triggers 使用 Think C 类库实现，并作为 MultiFinder 应用程序运行。像素模式搜索算法目前使用 C 语言编写，采用暴力算法，在 Macintosh IIfx 上搜索整个 640×480 屏幕大约需要 3.5 秒。使用合适的搜索算法和汇编编码，当然可以获得更快的性能。本章介绍的前两个示例运行速度很快，因为搜索区域远小于全屏。在第三个示例中搜索 MacWrite II 窗口会导致明显延迟。模式必须是黑白的，匹配是在屏幕缓冲区的黑白副本上进行的。Triggers 通过向 Macintosh 事件队列发布用户界面事件，在后台运行时操纵其他应用程序。然而，要让 Triggers 执行鼠标拖动，需要一个特殊的操作系统扩展。

Triggers 表明，针对“在用户界面中编程”存在简单的设备级算法，并且这些算法直观且易于实现。通过在像素级别访问数据，宏程序获得了一种数据访问程度，使其适用范围更广。Triggers 表明，编程演示可以有效地添加到现有应用程序中而无需修改应用程序，并且用户可以利用此功能而无需了解其应用程序的任何底层结构。

## 结论与未来方向

Triggers 成功的关键之一是程序可以通过演示来指定。如图 6 所示，设备级算法在原始形式下可能很难理解。编程演示通过允许用户在上下文中指定其程序来克服这一限制，该上下文精确地告诉用户哪些高级操作对应于低级表示。例如，用户不需要知道圆角矩形角度工具的像素坐标，即可自动化前面介绍的“在圆角矩形中包装”示例。用户只需演示鼠标单击，编程系统就会自动记录坐标。

目前，Triggers 的用户界面允许用户通过演示创建程序。Triggers 的未来版本将改进此界面，并将演示式风格扩展到程序的调试和编辑。结果将是一个编程系统，允许用户在现有应用程序中以可视方式创建、验证和编辑执行有意义自动化的程序。

## 致谢

Apple 的资助使这项研究成为可能，为探索解决数据访问障碍的激进方案提供了自由。图书编辑的批评意见促使本章的呈现方式有了重大改进。马里兰大学人机交互实验室的成员通过他们的想法和示例任务影响了这项研究。特别感谢 Brian Johnson，他最初提出了“在圆角矩形中包装”任务，他的漫谈促成了以“设备级角度”呈现这项工作的想法。

## Triggers

应用领域：任何 Macintosh 应用程序
预期用户：研究人员

### 用户如何创建、执行和修改程序？

用户演示条件-动作规则。用户通过在计算机屏幕上勾勒 Triggers 需要定位的像素模式（位图）来记录条件。正常的宏录制用于演示动作，只是鼠标操作可以相对于像素模式位置来指定。规则可以单步执行，也可以连续触发。Triggers 的规则显示为图标。可以打开单个规则，以图标形式显示每个条件-动作步骤。规则和步骤可以通过拖动图标来重新排序。可以将其他步骤插入现有规则。可以对现有步骤进行有限修改。

### 关于功能和推断的反馈：

运行时，Triggers 可选择性地高亮显示正在搜索像素模式的屏幕区域。在任何像素模式测试期间都可以暂停执行以进行检查。高亮显示图标可提供程序执行的可视跟踪。

### 推断：无推断。

程序结构：条件-动作规则是隐式条件语句。对规则的连续尝试是隐式 while 循环。规则中的布尔标志允许更复杂的程序结构。

### 机器、语言、大小、日期：

Macintosh。基于 Think C 类库，用 12,000 行 C 源代码实现，1991 年。

通过透明访问原本封闭应用程序中的数据，Triggers 证明像素级数据访问是解决数据访问障碍的可行部分方案。虽然宏长期以来证明了模拟用户触摸的键盘和鼠标的价值，但 Triggers 证明了分析用户所见的计算机屏幕像素信息的价值。Triggers 可以轻松自动化的大量任务数量令人惊讶，这鼓励探索新的用户界面小部件和技术，使新手用户能够指定基于像素的程序。

## SP11

![](img/51caaf34f55bf35295cd6b52b928f8ff_404_0.png)

### 搜索命令

选择验证的项目：

class is Rectangle

from: outside the selection

按位置从左到右排序

OK Cancel

- 事件管理器
  - 移动
  - 调整大小
  - 选择
  - 隐藏选择
  - 移动
  - 选择
  - 移动
  - 移动
  - 选择
  - 选择
  - 移动
  - 隐藏网格
  - 取消全选
  - 选择

### SmartBrowser 工作区

```
# System Transcript

132 @ 154 corner: 223 @ 214
212 @ 146 corner: 345 @ 222
151 @ 154 corner: 263 @ 218
nil
237 @ 166 corner: 350 @ 223
255 @ 140 corner: 409 @ 222
nil
```

# AIDE 项目：与应用程序无关的演示式环境

Philippe P. Piernot
和
Marc P. Yvon

### 摘要

AIDE 项目旨在为开发者提供一个系统基础，以支持与应用程序无关的演示式编程（PBD）。AIDEWORKBENCH 允许开发者向基于 Smalltalk 的应用程序（无论是什么）添加高级宏功能，而无需从头重新实现一切。我们首先通过描述工作台的一般架构及其主要组件（高级事件、宏和“智能”事件管理器）来介绍工作台。然后，我们介绍 SP11，这是一个支持 PBD 的通用图形编辑器，已使用工作台实现。PBD 领域出现的一个主要问题是如何表达用户意图。工作台的一些特性，特别是适合处理此问题的特性，也进行了讨论。

### 简介

演示式编程允许最终用户通过演示创建参数化过程，以扩展应用程序并消除重复性任务 [Myers 92d]。许多此类系统已在各个领域实现 [Piernot 91]，包括图形绘制、文本编辑和格式化、桌面操作、用户界面创建、机器人装配任务和



## 演示式界面工作台

通用编程。此外，包含演示式方面的商业产品，例如带有自动填充功能的 Excel 4.0 或带有代理的 NewWave 4.0，正在大众市场上涌现。

尽管每个 PBD 系统都是从头开始编写的，需要繁琐的编码，但大多数这些原型共享常见组件，其中包括高级事件、跟踪记录功能和机器学习机制。AIDE 项目试图为开发者提供一个与应用程序无关的基于 Smalltalk 的环境，以便快速实现 PBD 感知应用程序。在下一节中，我们描述 AIDEWORKBENCH。然后，我们概述 SPIL，这是一个使用此工作台构建的通用面向对象图形编辑器，并给出了可以通过演示创建的宏示例。最后，我们讨论用户如何在基于 AIDE 的应用程序中表达其意图。

与应用程序用户界面的交互会生成一系列基本的鼠标和键盘操作，也称为 _低级事件_（例如 mouseMove、mouseButtonDown、keyPressed...）。直到 AppleEvent 架构出现之前，大多数应用程序直接确定其对给定传入事件流的响应，从而阻止其他应用程序与它们高效通信。例如，像 MacroMaker 这样的宏记录器控制应用程序的唯一方法是向其发送低级事件。但在新的 AppleEvent 架构中，应用程序的用户界面通过 AppleEvent 管理器向应用程序主体发送高级 AppleEvents 以供执行。这种输入处理模型对通用 PBD 系统非常有意义。确实，_高级事件_（HLE）是表示应用程序命令（例如 drawLineFrom: (17,55) to: (187,140)）的一种更丰富的方式，比相应的低级事件流（此处为：mouseButtonDown、mouseMove、mouseMove、...、mouseMove、mouseButtonUp）更丰富。HLE 更容易被学习算法操作，并且不仅仅依赖于窗口坐标（即，记录一个低级事件，例如单击文件 "foo.bar"，只有在文件图标的绝对坐标保持不变时才能再次执行）。_事件管理器_ 接收来自任何应用程序的 HLE，从而实现跨应用程序跟踪记录，并可以通过向应用程序发送 HLE 来控制它们。

AIDEWORKBENCH 旨在帮助软件开发人员将高级宏记录功能集成到他们的应用程序中。为此，开发人员必须遵循我们的输入处理模型，将 AideEvents（特定格式的 HLE）发送到 AideEvent 管理器（一个包含推理引擎的事件管理器）。

## AIDEWORKBENCH 的架构

我们的架构（参见图 1）与 AppleEvent 模型相似，即基于 AIDE 的应用程序负责将低级事件流映射到 AideEvent 并将其发送到 AideEvent 管理器。AideEvent 管理器存储 HLE，在必要时将其与其他 HLE 合并以形成更高级别的事件，检查是否应由该事件调用宏（如果是，则执行），并要求应用程序执行与其关联的命令。到这一点为止，数据流与 AppleEvent 相似。但在 AppleEvent 模型中，AppleEvent 管理器的目的是协助应用程序解析复杂的对象说明符，而 AideEvent 管理器的目标是通过泛化用户跟踪来创建程序。因此，基于 AIDE 的应用程序与 AideEvent 管理器之间的对话在教学宏或执行宏时有所不同。

在教学模式下（即正在记录宏），AideEvent 管理器要求基于 AIDE 的应用程序使用上下文信息丰富事件，即为 HLE 提供语义的信息。因此，在文字处理器中，与选择单词命令相关的上下文可能包含单词本身、它从行首和行末的位置、其样式等。然后，AideEvent 管理器查找循环并泛化 HLE。

在宏执行模式下，AideEvent 管理器从宏定义中获取泛化的 AideEvents，要求基于 AIDE 的应用程序返回此类事件的实例化（从泛化事件中获得的“常规”HLE，应用程序随后可以执行），存储它，并将其传递给基于 AIDE 的应用程序以供执行。

图 1. AideWorkbench 的架构。

![](img/51caaf34f55bf35295cd6b52b928f8ff_408_0.png)

图 1. AideWorkbench 的架构。

基于 AIDE 的应用程序与 AideEvent 管理器之间的对话通过交换 AideEvents 进行。接下来将描述这些 AideEvents、AideMacros、AideEvent 管理器和泛化过程。

### AideEvents

AideEvents 构成了我们系统的核心，因为它们传达了正在执行的命令的高级信息。AideEvent 是一个带有名称（描述关联命令）、发送方（生成它的应用程序）以及一组参数的 Smalltalk 对象，这些参数包括用于执行和撤销命令的参数，以及上下文信息（关于事件执行后应用程序状态的信息）。此外，每个事件都引用发送方类中定义的特定方法，以便执行/反转、泛化/实例化自身，或提供上下文信息。AideEvents 由应用程序中实现的触发方法向 AideEvent 管理器报告。这些方法定义在 HLE 记录之外，因为它们的目的是创建 HLE 记录。

```
AideEvent new
name: 'Resize'; "event name"
sender: aGraphicEditor; "application which generated this event"
doArgs: #(4 9 94 79); "arguments used by the doMth (new frame)"
undoArgs: #(4 9 54 29); "arguments used by the undoMth (old frame)"
contextArgs: #(90 70 9/5 7/2); "contextual information provided by the contextMth. Here, the new size and the ratio between the new size and the old size"
doMth: #resizeDo; "name of a method defined in the sender's class in charge of performing the command. In this example, resizing an object in the window"
undoMth: #resizeUndo; "name of a method defined in the sender's class responsible for reversing the command. In this case, restoring the object size"
generalizeMth: #resizeGen; "name of a method defined in the sender's class returning a generalized event by coalescing it with another one (overrides the default behavior)"
instantiateMth: #resizeInst; "name of a method defined in the sender's class returning an instantiation of a generalized event"
contextMth: #resizeCtx; "name of a method defined in the sender's class filling the contextArgs slot"
mergeMth: #resizeMrg; "name of a method defined in the sender's class that tries to merge this event with previous ones"
```

在此示例中，触发方法将测试是否单击了对象句柄，如果是，则在鼠标按钮释放前绘制橡皮筋矩形。然后，它将生成一个 HLE，其中 do/undo 参数槽将被填充，并将其发送到 AideEvent 管理器进行处理。

AideEvents 的工作方式非常简单：当它们收到来自 AideEvent 管理器的 do、undo、fillContextArgs、generalize 或 instantiate 等消息时，它们只需调用应用程序的相应方法。

此外，AideEvents 可以由其他 AideEvents 组成，从而允许多级撤销/重做并增加推理引擎的鲁棒性。聚合 HLE 的想法来自 David Kosbie 的模型（参见第 22 章）。例如，连续移动同一对象将创建一个从对象原始位置到其最后位置的“全局移动”AideEvent，并且此全局事件将包含基本移动 AideEvent。这允许用户在移动对象后调整其位置，而不会干扰推理引擎，该引擎只会考虑“全局移动”HLE。AideEvents 被执行并与更高级别的 AideEvent 合并，直到到达不可合并的事件。事件合并为更高级别事件的方式由 HLE mergeMth 槽中引用并在发送方类中定义的方法描述。我们使用与 [Kurlander 90] 中相同的正则表达式规则：

- (select)*; select "合并选择事件"
- (move)*; move "合并对同一对象操作的移动事件"
- (resize)*; resize "合并对同一对象操作的调整大小事件"
- x

### 作为用户定义 AideEvents 的 AideMacros

AideMacros 是用户定义的过程，作用于有序参数集合。我们几乎不区分 AideEvents 和 AideMacros。它们都有名称、参数，可以执行和撤销，等等。事实上，AideMacro 类被实现为 AideEvent 的子类。教学宏是通过选择“记录新宏”或“给出另一个示例”菜单选项来启动的，给出名称，在具体示例上演示宏，最后选择“停止录制”菜单项。在我们的系统中，用户可以通过在应用程序的“宏菜单”中选择宏来显式调用宏，还可以将 AideEvent 与宏关联。在最后一种情况下，每当相应的 AideEvent 被发送到事件管理器时，宏都会被触发，无论是在此 HLE 之前、之后还是代替此 HLE（而在 Kosbie 的架构中，宏可以


可由任何事件调用)。为给定宏提供多个示例跟踪的能力（使用“Give Another Example”命令）允许用户纠正一些不正确的泛化。

如同 Lieberman 的 Mondrian 系统一样，参数列表是在调用宏之前选定的对象的有序集合。然后，返回值由宏执行后的选择列表组成。因此，可以链式调用宏，参数通过选择列表传递。宏可以调用其他宏并支持递归。当宏执行时，生成的 AideEvent 会被传递给 AideEvent 管理器，后者将其存储为调用宏事件的子事件（这意味着在宏执行期间，每个 AideEvent 都会与调用宏 HLE 合并）。因此，宏调用的结果可以通过依次撤销子事件来撤销。为了防止在重做宏时重复执行，子事件会被重做而不是宏本身。我们认为撤销宏的功能至关重要。

## AideEvent 管理器

每当基于 AIDE 的应用程序接收到低级别事件时，它会检查是否可以通过使用应用程序触发方法之一来生成 HLE。如果可以，它会创建一个新的 AideEvent 实例，填充其 doArgs 和 undoArgs 槽（可能与用户交互，如 resize 命令示例所示），然后将其传递给 AideEvent 管理器。后者将传入事件存储在用户的跟踪列表中，如果可能则将其与另一个事件合并，在必要时触发宏，并将 HLE 发送回应用程序以执行。如果 AideEvent 触发了宏，则根据用户的选择，该宏会在 HLE 之前、代替或之后执行。应用程序通过执行 HLE 的 doMth 和 doArgs 槽中分别包含的名称和参数的方法来执行 HLE。然后，应用程序将控制权交给事件管理器。

当系统处于教学模式时，它有以下额外步骤（参见图 2，该图说明了基于 AIDE 的应用程序与 AideEvent 管理器之间的数据流）。首先，AideEvent 管理器向应用程序请求上下文信息（通过调用 contextMth），接收返回的丰富 HLE，然后搜索循环，并通过与先前记录的 HLE 进行比较来尝试泛化 HLE（使用默认泛化方案或事件 generalizeMth）。上下文信息起着重要作用，因为它帮助推理引擎猜测用户的意图。最后，泛化后的 HLE 存储在宏定义中，AideEvent 管理器等待其他传入的 HLE。

图 2. 教学模式下基于 AIDE 的应用程序与 AideEvent 管理器之间的对话。

![](img/51caaf34f55bf35295cd6b52b928f8ff_412_0.png)

图 3 描绘了事件管理器在宏执行模式下的行为。在这里，AideEvent 管理器从宏定义中选取一个泛化事件，将其发送到应用程序进行实例化（通过调用 instantiateMth 为参数赋值），接收返回的“常规”AideEvent，将其存储，并将其与调用宏 HLE 合并。然后，它再次将 HLE 传递给应用程序以执行，并选取另一个泛化事件，直到宏结束。

![](img/51caaf34f55bf35295cd6b52b928f8ff_413_0.png)

图 3. 宏执行模式下基于 AIDE 的应用程序与 AideEvent 管理器之间的对话。

AideEvent 管理器还提供类似 VCR 的界面（参见章节开头的图表），以便浏览用户的跟踪并跨应用程序撤销/重做命令。

## 泛化过程

在泛化跟踪以创建宏时，AideEvent 管理器首先尝试通过合并丰富的高级别事件来查找循环。如果两个事件具有相同的名称（即它们表示相同的命令）和相同的发送者，并且这不会创建退出循环的分支，则可以合并这两个事件。第二步是泛化参数——即查找变量和常量。为此，系统根据先前的参数值尝试推断各种序列。识别的序列包括数值序列（常量、线性、递增、递减）、字符串序列（公共子串、日期、月份）、点序列（由两个数值序列组成）和类序列。序列集可以轻松扩展以容纳其他对象。

推理引擎的大部分能力在于序列的处理方式，这受到 Eager [Cypher 91a] 和 Michalski 的描述符（Michalski 83）的启发。序列是通过给出其前两个值，然后添加其他值来创建的。例如，在 _线性描述符_ 的情况下，给出 4 和 9 作为第一个和第二个值将创建线性序列 4 到 9 步长 5。添加 14 作为第三个值将把此序列更新为 4 到 14 步长 5。现在，如果 15 是第四个值，序列将变成从 4 到 15 的递增序列。对于类序列，类属性是 _结构化描述符_，使用的规则是 _爬升泛化树_ 规则。此外，序列可以与其他序列匹配，从而允许在两个泛化宏跟踪之间进行泛化。例如，增量为 2 的线性序列与增量为 3 的线性序列匹配所得到的序列将是一个递增序列。此最后功能由“Give Another Example”命令使用。

以下展示了如何泛化“AideEvents”部分中定义的三个 resize HLE：

| 事件 | doArgs | undoArgs | contextArgs |
|---|---|---|---|
| resize | #(4 9 94 79) | #(4 9 54 29) | #(90 70 9/5 7/2) |
| resize | #(2 2 94 58) | #(2 2 25 18) | #(92 56 4 7/2) |
| resize | #(6 3 94 73) | #(6 3 50 23) | #(88 70 2 7/2) |
| | v v v v | v v v v | v v v v |
| resize | #(? ? 94 ?) | #(? ? ? ?) | #(? ? ? 7/2) |

泛化事件是通过将第一个事件的所有参数（doArgs、undoArgs 和 contextArgs）与第二个和第三个事件的相应参数相结合来获得的。在此例中，泛化事件的解释是：用户调整对象大小，使其右下角 x 坐标等于 94，且高度是旧高度的 7/2 倍。下面给出了一个更复杂的示例。

## 概述

SPII（即基于 Smalltalk 的预测性图形界面）是一个通用的面向对象图形编辑器，用于处理用户界面创建、技术绘图和图形编辑。在此编辑器中，用户可以通过直接操作来选择、取消选择、移动、调整大小、创建、删除、编辑和连接对象。这些对象是几何形状、界面小部件或用户自定义对象。我们将 SPII 用于一个应用程序，该应用程序包括在计算机房设置局域网，以及为卫星创建专门用于冷却电路的 CAD 程序。SPII 构建在 AIDEWORKBENCH 之上，并充分利用其宏功能。

## SPII 中的宏

图 4 说明了示教者创建星形宏，输入为当前的有序选择列表（图 4a）。任务是将列表中的第一个框连接到列表的其余框。示教者首先取消选择所有框并选择框 A，该框此前是选择列表中的第一个元素（图 4b-c）。然后，对于每个其余框（即 B、C、D），示教者依次选择框、调用 connect 命令并取消选择该框（图 4d-f）。在最后一步（图 4g）中，用户重新选择元素 B、C、D；因此，宏输出包含与输入相同的元素，这些元素在连接后保持不变。此同一宏可用于不同大小的选择列表。

表 1 显示了用户的跟踪，它是一组丰富的 HLE。步骤 0 表示记录宏之前的选择列表。对于其他步骤，我们给出事件名称、doArgs（正在操作的对象的名称）和 contextArgs。在“上下文参数”列中，索引“from beg.”和“from end”指的是正在选择或取消选择的对象的位置，起始于初始选择列表（步骤 0）的开头或结尾。select/deselect 命令还有其他上下文参数，但它们未被删除，因为在本示例中它们不重要。此类参数包括对象属性，如类、位置、颜色、大小等。在星形宏中，选择/取消选择对象的标准是它们在初始选择列表中的索引，但由于其他上下文参数，其他标准可能是名称以“.bak”结尾和/或颜色为黑色的对象。




图 4. Star 宏：将所选框中的第一个框连接到所选框中的所有其他框。

![](img/51caaf34f55bf35295cd6b52b928f8ff_416_0.png)

- a. 输入：#(A B C D) 一组有序的框

![](img/51caaf34f55bf35295cd6b52b928f8ff_416_1.png)

- b. 取消全选

![](img/51caaf34f55bf35295cd6b52b928f8ff_416_2.png)

- c. 选择 A

![](img/51caaf34f55bf35295cd6b52b928f8ff_416_3.png)

- d. 添加选择 B 连接 连接 取消选择 B

![](img/51caaf34f55bf35295cd6b52b928f8ff_416_4.png)

- e. 添加选择 C 连接 连接 取消选择 C

![](img/51caaf34f55bf35295cd6b52b928f8ff_416_5.png)

- f. 添加选择 D 连接 连接 取消选择 D

![](img/51caaf34f55bf35295cd6b52b928f8ff_416_6.png)

- g. 添加选择 B 添加选择 C 添加选择 D 输出：#(A B C D)

表 1. Star 宏的跟踪。

| 步骤 # | 图 # | 事件名称 | do 参数 | 上下文参数 |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 4a | | | #("A" "B" "C" "D") |
| 1 | 4d | 取消全选 | #() | |
| 2 | 4c | 选择 | #("A") | 1 | 4 |
| 3 | 4d | 添加选择 | #("B") | 2 | 3 |
| 4 | 4d | 连接 | #() | | |
| 5 | 4d | 取消选择 | #("B") | 2 | 3 |
| 6 | 4e | 添加选择 | #("C") | 3 | 2 |
| 7 | 4e | 连接 | #() | | |
| 8 | 4c | 取消选择 | #("C") | 3 | 2 |
| 9 | 4e | 添加选择 | #("D") | 4 | 1 |
| 10 | 4e | 连接 | #() | | |
| 11 | 4e | 取消选择 | #("D") | 4 | 1 |
| 12 | 4g | 添加选择 | #("B") | 2 | 3 |
| 13 | 4g | 添加选择 | #("C") | 3 | 2 |
| 14 | 4g | 添加选择 | #("D") | 4 | 1 |

表 2 说明了丰富 HLE 的泛化。AideEvent 管理器通过合并步骤 3/6/9、4/7/10 和 5/8/11 找到第一个循环，通过合并步骤 12/13/14 找到第二个循环。每个步骤都存储在对应跟踪的列表中，循环由子列表表示。在此示例中，列表为：

```
(Deselect All Select (AddSelect Connect Deselect) (AddSelect))
```

在后一个循环中（参见表 2 的最后一行），“从开始”上下文参数的泛化是：

- 从选择列表的第二个位置到第四个位置（从开始计算时）的对象正在被依次选择；

而“从结束”参数的泛化是：

- 从选择列表的第三个位置到第一个位置（从结束计算时）的对象正在被依次选择。

在重放此 HLE 时，通过结合两个泛化索引，AideEvent 管理器将发出事件，选择列表中位置从第二个到最后一个（从开始计算）的对象。

表 2. Star 宏跟踪的泛化。“2 to lnArgLst 1” 表示“2 to length Argument List by 1”。

| 合并的步骤 | 事件名称 | 参数列表中的索引 |
| | | 从开始 | 从结束 |
| 1 | 取消全选 | | |
| 2 | 选择 | 1 to 1 by 0 | 4 to 4 by 0 |
| 3 6 9 | 添加选择 | 2 to 4 by 1 | 3 to 1 by -1 |
| 4 7 10 | 连接 | | |
| 5 8 11 | 取消选择 | 2 to 4 by 1 | 3 to 1 by -1 |
| 12 13 14 | 添加选择 | 2 to 4 by 1 | 3 to 1 by -1 |

const: 1
2 to lnArgLst 1
2 to lnArgLst 1
2 to lnArgLst 1

第二个示例（图 5a-f）强调了如何通过调用先前定义的宏并通过选择列表传递参数来创建更复杂的宏。这里我们想要使用 Star 宏并对一组框进行迭代来创建一个完全图。此宏适用于输入不正好为 4 个的情况。

![](img/51caaf34f55bf35295cd6b52b928f8ff_419_0.png)

图 5. Complete Graph 宏从一组框创建一个完全图。

推断用户意图是编程演示中的一个关键问题。然而，有时即使提供多个示例，当前学习算法也难以做出正确推断。这就是为什么各种技术试图为用户提供指导 PBD 系统的能力。Metamouse [Maulsby 89b] 在排序对象时使用扫描线等构造工具。SmallStar [Halbert 84] 和 Leda [Mima 91] 允许用户使用数据描述机制解释如何选择目标对象，并且还允许用户显式定义控制结构。Moctec [Maulsby 92a] 允许用户通过弹出上下文菜单来关联对象。我们现在介绍用户如何利用基于 AIDE 的应用程序的一些功能来指定意图。

## 在基于 AIDE 的应用程序中指定用户意图

### 演示如何选择对象

我们决定通过提供一个默认命令来鼓励开发者在其应用程序中实现一个强大的搜索命令。使用此类工具，用户可以查找共享共同属性的对象。为此，用户必须通过在对话框中使用弹出菜单创建一个句子来向系统指定搜索模式，例如 System 7 查找器和 Kurlander 的搜索和替换 [Kurlander 92b]。在 SPI2 原型中（参见章节开头的图），第一个菜单是一个选项，用于查找满足或不满足搜索模式的对象。第二行描述搜索模式本身，由三个元素组成：一个属性（例如 name、location、size、color、class）、一个谓词（startsWith、endsWith、contains、leftOf、rightOf、topOf、bottomOf、is、=、>、isSubclassOf）和一个值。在下一行，用户指定搜索应在何处进行（在已选元素内部或在选择之外）。最后一行呈现按特定顺序对项目进行排序的选择：第一个词描述哪个属性重要，第二个词指示所需的排序类型。通过组合搜索命令的调用，可以创建相对复杂的查询（包含 and、or、not 运算符）。调用此命令时，会生成一个高级别事件。该事件传达了选择元素的原因信息。例如，为了在整个窗口中查找最小的黑色矩形，用户可以：

- 1. 取消全选
- 2. 搜索
  - 选择“验证”的项目。
  - 'class' 是 'Rectangle'
  - from: '在选择之外' "因为选择为空，
  - 按“任意顺序”在整个窗口中搜索对其进行排序"
- 3. 搜索
  - 选择“验证”的项目。
  - 'color' 是 'black'
  - from: '在选择内部' "搜索应在
  - 按“size”递增 x 对已选矩形进行排序"
- 4. 取消选择除第一个以外的所有元素
  - 选择列表中的一个

### 帮助查找控制结构

像嵌套循环、子程序调用和递归这样的结构很难推断，因此向系统提供提示非常有用。在基于 AIDE 的应用程序中，从一个宏调用另一个宏的功能允许用户 _将算法分解为更小的部分，从而减轻推理引擎的任务。例如，用户本可以在不创建 Star 宏的情况下教授完全图宏。但是示例大小会增加，推理引擎将不得不猜测嵌套循环而不是简单循环。我们还认为，“分解宏”比显式添加控制结构（如 Leda 或 SmallStar 中）更自然。

### 提供适当参数 & 限定搜索范围

但是，向命令显式提供参数有时是唯一可行的解决方案。由于事件记录机制跨应用程序工作，可以通过在一个基于 AIDE 的应用程序与另一个之间复制和粘贴来指定对象之间的复杂关系。我们计划使用工作台实现一个 SMARTCALCULATOR —— 本质上与 SmallStar 中 Halbert 的计算器相同 —— 以便用户能够创建链接对象的公式。

正如我们在“作为用户定义 AideEvent 的 AideMacro”部分所解释的，宏创建前的选择列表代表感兴趣的焦点。大部分推断都是相对于此列表进行的。这是在查找上下文信息时缩小搜索空间的一种非常方便的方法（在 SPI2 中，对象扫描是在选择列表中而不是在整个窗口中进行的）。

## 结论

将向当前仍在改进的 AIDEWORKBENCH 添加其他功能，例如条件语句、默认上下文、可视化反馈机制（如图形化历史记录 [Kurlander 90] 和预判 [Cypher 91a]）。此外，除了 SPI2 之外，另一个基于 AIDE 的应用程序 SMARTBROWSER 正在实现中。该应用程序通过为类层次浏览器（一种用于创建和删除类、定义和编辑方法的工具）提供高级宏功能来扩展 Smalltalk 编程环境。使用工作台实现不同应用程序类的新原型，将使我们能够使 AIDEWORKBENCH 尽可能通用。

## 致谢

本文所述工作主要得到法国国家科学研究中心和法国国家电信研究中心的支持。为本文提供帮助，我们谨感谢我们的论文导师 Norbert Cot，以及 Eric Ghemst 和 Isabelle Borne。我们衷心感谢 Allen Cypher 在帮助我们发展这些想法方面所发挥的关键作用。





## AIDE

应用领域：与应用无关

预期用户：非程序员

## 用途与用户

## 用户如何创建、执行和修改程序？

## 用户交互

用户打开录制并给出过程示例。每个命令都会被记录并在类似 VCR 的窗口中显示（支持无限深度撤销）。

用户可以通过搜索对话框指定数据描述。

用户可以通过提供额外示例来修改不正确的泛化。撤销可以应用于宏。

宏可以从菜单中选择或附加到高级别事件。

## 推理

### 推理：

Aide 尝试将同一类的高级别事件合并为具有泛化参数的同一类新事件。通过在两个或多个事件之间查找序列模式来检测循环。

示例类型：多个示例

程序构造：参数化过程；循环，但无嵌套循环；无条件语句。

## 知识

### 信息类型和来源：

Aide 对各种序列（文本、图形、数值）以及循环创建有一些了解。

机器、语言、大小、日期：Macintosh LC 上的 Smalltalk V，4000 行有文档的代码，1992 年。

## 实现

### 显著特性

- 支持无限撤销/重做（适用于宏）。
- 用于指定用户意图的搜索对话框。
- 得益于面向对象特性，可以轻松扩展以适应各种应用领域。
- 当前选择既用作宏参数列表，也用作返回值。

## 组件

本部分包含一系列关于 PBD 系统各种组件的简短章节。

前两章讨论“漫画分镜隐喻”的应用。第 19 章（“可编辑图形历史简史”）讨论了 Chimera 系统中使用的图形历史的演变。它提供了关于影响该系统设计的一些权衡的有趣内部视角。第 20 章（“PBD 系统中的图形表示与反馈”）描述了一种用于表示程序的可视语言，允许将抽象信息包含在显示中。对于 PBD 系统，这种抽象信息可以是系统做出的泛化。

虽然本书大部分内容涉及用户如何通过演示创建程序，但第 21 章（“PBD 调用技术”）将注意力集中在如何调用这些程序上。也就是说，计算机如何知道何时运行特定程序？

第 22 章（“基于聚合事件的系统级宏设施”）扩展了高级别事件的概念，并展示了使用高级别事件层次结构可以带来的优势。

最后两章描述了改善用户与 PBD 系统之间通信的输入技术。第 23 章（“使面向视觉的问题求解者也能进行编程”）讨论了“图形注释”作为视觉思维者的有用输入技术。第 24 章（“使用语音输入消除歧义”）讨论了语音命令如何为用户与 PBD 系统交互提供一种不那么破坏性的方式。

## 可编辑图形历史简史

David Kurlander 和 Steven Feiner

维护应用程序历史有许多一般原因：它们对撤销和重做很有用；它们允许用户查看会话中执行过的命令，并将此信息与他人共享。还有一些特定于应用的用途：例如，它们有助于在超文本文档中导航，并为修改模拟的单个步骤提供界面。在编程演示领域，历史还有其他用途。许多编程演示系统是基于跟踪而非基于效果的；也就是说，它们从命令历史中生成泛化过程，而不是对这些命令的效果进行评估。如果要允许用户通过编辑命令序列来修改或调试过程，那么就应该有一种方法来直观地表示历史。如第 15 章所讨论，命令历史还支持选择要包含在这些过程中的操作、对其进行泛化以及生成错误消息等任务。

表示图形应用程序的历史面临着特殊挑战，因为它们处理的对象可能没有易于理解的文本表示。通常，文本应用程序使用空间浏览技术来表示其历史。它们按顺序列出会话期间执行的命令，一个接一个。但是，图形应用程序中的命令可能没有文本名称，并且可能涉及无法以直观文本术语传达的图形属性和几何属性。因此，许多图形应用程序改为依赖时间重执行来传达其命令历史。此类应用程序可以在时间上向后滚动，而操作的效果会在应用程序画布上回放。本质上，这提供了会话中执行步骤的动画。时间重执行强调命令的效果，而空间浏览则关注命令本身。

时间重执行的一个缺点是它提供的上下文很少。在任何时刻，历史只代表单一时间点。编辑此类表示很困难，类似于在行编辑器中编辑文本文档。这种表示没有结构；无论命令多么琐碎，都在同一级别表示。我们开发了另一种技术，称为可编辑图形历史，它结合了空间浏览和时间重执行的方面，以表示图形交互序列而没有上述缺点。可编辑图形历史（如漫画分镜）通过一系列图形面板表示一系列事件。可编辑图形历史的示例出现在第 12 章和第 15 章。本章讨论了这种表示如何从 Chimera 编辑器中的初始实现演变为当前形式，变更的原因，以及历史未来可能如何变化。

### Chimera 中可编辑图形历史的演变

这些历史设计背后的目标之一是，应用程序的用户应该在不学习大量新视觉约定的情况下理解它们。这使我们不愿在面板中使用特殊元对象，例如用箭头表示平移，当此类对象不出现在原始界面时。相反，我们选择使用一组前后面板来解释操作。面板精确地描绘了界面的相关部分，正如它们在所表示的时间点出现的那样。为了确定前后面板对所表示的操作，用户对面板执行心智差异操作以检测变化。

图 1a 是一个编辑器场景，包含四个头的简单绘图，由图 1b 所示历史中描绘的步骤生成。面板分为成对：顶部面板显示一对所表示操作之前的场景，底部面板显示之后的场景。我们将顶部面板称为 *序幕*，将底部面板称为 *尾声*。第一个面板包括用于绘制轮廓的操作。第二个面板对添加一只眼睛，第三个添加一张嘴，第四个添加一只耳朵。第五个面板对显示头部被选中并缩放。在其余面板中，头部被复制，副本与原件并排平移，两个头部被复制，副本被平移到上方。

此历史生成于 1988 年，代表了我们在图形历史方面的最初尝试之一（Kurlander 88b）。相关操作被合并到单个面板中。例如，第一个面板包含多个 Add Line 操作，以及移动光标的操作。这使历史更短，但也使其更易于理解，因为描绘的是逻辑操作而非物理操作。默认合并程度可以根据用户的专业水平或历史使用的任务进行调整。如果需要更详细地检查面板的组件操作，可以将面板对拆分为较低级别的对。面板仅显示与其所表示操作相关的场景部分，加上一些场景上下文以显示操作执行的位置。

随着 Chimera 中生成的插图变得更加复杂，快速区分前后面板的内容也变得更加困难。我们需要一种方法来吸引人们对面板重要部分的注意，远离辅助场景上下文。为了实现这一点，我们向图形历史添加了渲染样式。在面板合成过程中，要包含在面板中的对象会被标记其包含原因，或等效地，其在解释中的角色。对于面板中的每个对象，渲染器检查对象的标记以确定应使用什么样式绘制对象。渲染样式与对象标记之间的关联可以轻松自定义。默认情况下，上下文对象通过浅化其颜色来弱化，而参与面板操作的对象则正常渲染。这代表了 1989 年的历史状态，并在 [Kurlander 90] 中进一步讨论。





图 1. 1988 年的四个头。(a) Chimera 编辑器场景：(b) 其图形化历史记录。

![](img/51caaf34f55bf35295cd6b52b928f8ff_430_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_430_1.png)

此技术在制作图 2 的历史面板时被采用，以使每个面板中的重要对象突出显示。图 2a 显示了在 Chimera 中绘制的条形图，图 2b 显示了将条形添加到图表中的步骤，以及更改框线宽度的命令。第一个面板对中创建的条形是操作的重要结果，因此按正常方式呈现，而图表的其余部分仅用于显示条形添加的位置，已被弱化。在这些及后续面板中，哪些对象对解释至关重要，哪些提供上下文，一目了然。

接下来，很明显我们需要放弃两行布局，改用单行面板。做出此决定有很多原因：

- 最重要的是，两行面板需要占用太多屏幕空间。
- 通常，序言面板中的信息对用户不重要。例如，由于 Set-Fill-Color 操作作用于所选对象，因此不需要序言面板来通过对比显示哪些对象发生了变化。
- 序言面板倾向于重复信息。由于编辑任务具有很大的一致性，一对的序言面板通常与前一对的尾言面板相同。
- 使用单行面板可加快绘制时间。
- 单行面板更直观，易于阅读。当第一次要求人们解释示例历史记录时，大多数人试图先读第一行，再读第二行。这是不正确的。（不过，有人建议我们可以将历史记录侧放）。
- 现在，不同的渲染样式可以区分重要的参与对象和上下文，因此序言面板的重要性降低了。

另一个重要决定是将历史记录从 Chimera 的图形编辑器组件移至其 UIMS 层，以便其他图形应用程序也能利用此功能。这项工作仅部分完成，但我们已经开始获得一些好处。我们的目标之一是，应用程序编写者无需额外开销即可为大多数应用程序获得合理的图形化历史记录。系统默认每个面板一项操作，除非应用程序编写者提供语法来显示相关操作应如何合并到单个面板中。

图 2. 1989 年的条形图。(a) Chimera 编辑器场景；(b) 其图形化历史记录。

![](img/51caaf34f55bf35295cd6b52b928f8ff_432_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_432_1.png)

最终，我们希望历史记录机制能够很好地推测每种面板类型中应包含哪些图形对象和小部件，而无需像现在这样提供显式规则。这些对象和小部件将是面板中操作所修改或引用的对象，UIMS 应该能够检测到这一点。但是，应用程序编写者需要能够覆盖默认设置，并显式指定每种面板的内容。为了使编写规则更加容易，Chimera 当前的规则语言可以引用基于对象的命令类层次结构。由于规则可以引用命令类，而不仅仅是单个命令，应用程序开发者可以一次为大量命令家族编写规则。

最初，历史记录的可编辑性仅体现在用户可以显式执行命令，将编辑器撤销到由任意面板表示的状态，对编辑器场景进行更改，然后重新执行被撤销的命令。此过程通常感觉间接且笨拙，因此我们添加了一个选项，将历史面板转换为完全可编辑的 Chimera 场景。现在可以直接在面板本身中进行更改，用户可以执行命令将这些更改传播到历史记录流中。

尽管我们最初开发可编辑的图形化历史记录，意图将其作为基于示例的宏的可视化表示 [Kurlander 88b]，但我们推迟了实现，直到各个面板可以变为可编辑。拥有可编辑面板使我们可以直接从面板中选择对象和属性作为宏参数，并就地编辑宏。可编辑的图形化历史记录还以许多其他方式支持基于示例的宏，如第 15 章所述。

图 3a 是在 Chimera 中绘制的明信片，图 3b 是图形化历史记录，展示了阿迪朗达克山脉是如何添加到插图中的。此处的图形化历史记录最近由 Chimera 生成（1992 年 3 月），反映了多年来我们所做的更改。请注意，面板不再分为前后两行。此外，由于历史记录机制现在部分位于 UIMS 中，系统生成显示控制面板部分的面板变得更加整洁，因为将应用程序与界面分离的目标决定了编辑器本身不应了解这些组件的外观。

图 3. 1992 年的明信片。(a) Chimera 编辑器场景；(b) 其图形化历史记录。

![](img/51caaf34f55bf35295cd6b52b928f8ff_434_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_434_1.png)

在我们的图形编辑器领域中，历史记录面板仅记录用户发起的命令。现在我们将历史记录机制移至 UIMS，历史记录还将能够记录有趣的非交互事件。以非交互为主的图形程序可能会生成图形日志，而不是交互历史记录，以记录其显示的变化状态。

尽管图片面板可以直观地表示过去执行的操作序列，但它们也可以描绘未来可能调用的序列。此类“未来”（与历史记录相对）可被系统用于自动推断可能的交互路径，向用户展示潜在步骤。它们可以作为应用程序主动教学系统的一部分，教导人们如何达到可能的目标。或者，这些“未来”可能充当一种“助力转向”，帮助专家更快地实现目标。

几个有趣的表示问题摆在面前，也可能成为未来研究的目标。研究如何在历史记录本身中清晰地表示对历史记录的更改，以及历史记录如何表示多个应用程序、会话或用户，将很有帮助。图形化历史记录可能变得非常长，可以开发其他方法来更紧凑地表示它们并便于在其中导航。

## PBD 系统中的图形化表示与反馈

Francesmary Modugno 和 Brad A. Myers

### 简介

可视化外壳或桌面是操作系统的直接操作界面。示例包括施乐星工作站和 Apple Macintosh Finder。此类界面的开发旨在向用户隐藏底层操作系统的复杂性。理想情况下，这些系统应易于使用，同时又足够强大，以允许新手和非专家用户定制系统。用户应能轻松编写程序来处理重复性任务，例如“备份当前文件夹中的所有 TEX 文件”，以及简单的转换，例如“在我的所有信件中将邮政编码 15213 更改为 15213-3890”。虽然现有的可视化外壳易于使用，但难以编程或无法编程。我们如何以与直接操作范式一样易于使用且一致的方式提供这些编程能力？

PURSUIT 可视化外壳包含一个编程演示（PBD）界面，以帮助解决此问题。在 PBD 系统中，用户在示例上执行操作，系统构建一个通用程序。此类系统使用户无需特殊编程技能即可创建通用过程。它们易于使用，因为用户像平时在界面中操作一样进行操作。不幸的是，它们存在局限性：可能会推断错误；大多



不显示推断程序的静态表示；且许多不提供编辑功能。这使得用户难以知道系统是否正确推断以及纠正任何错误。它也使得修订或更改程序变得困难。

为解决这些问题，PURSUIT 在程序编写过程中引入了一种新颖的图形化程序表示。程序在一种基于状态的可视语言中表示，其中数据对象（如文件和文件夹）表示为图标，操作由其对数据图标造成的变化表示。本章讨论了这种方法。

## 为何要表示程序？

拥有程序的静态表示有多种原因。首先，它允许用户审查程序代码并验证其是否按预期运行。它还为用户提供修改代码的机会。例如，他们可能需要纠正错误（无论是系统方面还是用户方面）；他们可能希望进一步概括程序；他们可能希望将来某个时间更新程序；或者，他们可能希望将代码作为解决类似问题的基础。

最后，在演示过程中提供程序表示可为用户提供反馈来源。PBD 系统中的反馈是系统与用户之间的通信形式。它用于向用户告知系统的推断；使用户能够验证这些推断；并从用户处获取关于要概括的示例中突出特征的指导。这种反馈可以采取多种形式：对话框（例如 SmallStar（第 5 章）中的属性表）；问答（例如 Peridot（第 6 章）和 Metamouse（第 7 章））；代码的文本表示（例如 Tinker（第 2 章）和 SmallStar（第 5 章））；更改实际界面对象的外观（例如 Eager（第 9 章）中的预期高亮）；动画（例如 Rehearsal World（第 4 章）中的排练）；以及声音（例如 Mondrian（第 16 章））。

与这些反馈形式相比，我们的方法具有多种优势。与对话框和问答风格不同，它不会造成干扰，因为用户不需要对其做出响应。与以文本语言表示的程序不同，它不要求用户学习一种与界面截然不同的新语言。与预期高亮和动画不同，它提供了可供用户检查的静态表示。因此，对正在开发的程序有一个良好的可视表示，既易于理解，又不会造成干扰，并使用户完全了解系统的推断。

## 为何使用可视语言？

使用图形化表示的一个原因是，在可视 shell 和可视语言中，感兴趣的对象都使用图片和符号表示。用户可以将对象图标在界面中的操作知识应用于其在程序中的表示的操作。

使用可视语言的另一个原因是，可视程序比文本程序更易于理解，尤其是对于短程序 [Cunniff 87]。可视语言的许多问题，例如可扩展性，在可视 shell 领域不会出现，因为用户倾向于编写的大多数程序都相对简短且简单。它们通常不超过一页长，并且通常不包含嵌套循环或嵌套条件语句 [Botzum 92]。

此处描述的语言的优势将在下文进一步讨论。

## 表示语言。

可视语言基于漫画条隐喻（第 19 章）。图标用于表示数据对象，数据对象的变化表示操作。

该语言包含两种基本数据类型：文件和文件夹。这些使用熟悉的图标表示。数据对象集通过叠加两个相同类型的图标并偏移一小段距离来表示（参见图 1）。为了允许抽象对象集，称为属性的图形结构附加到集图标上。属性约束集中的对象对某个属性（例如修改日期）具有特定值（图 2）。属性用于指示底层 PBD 系统的推断。它们还允许用户显式指定数据对象所需的属性。

每个数据对象都关联一组图形属性，例如其位置、图标外观、名称等。这些图形属性表示界面中实际对象的属性。操作通过其对数据对象图形属性造成的变化来显示。使用两个面板来表示操作：序言，包含操作发生前的数据对象；以及尾声，包含操作发生后的数据对象并显示操作对对象造成的任何变化。因此，操作的表示与用户在执行操作时在实际用户界面中看到的变化非常相似（例如图 3）。

程序是一系列串联的操作面板，以及循环和条件语句等控制结构的表示。但是，由于每个操作两个面板可能导致冗长且空间效率低下的脚本，语言生成器包含基于 Chimera（第 19 章）的启发式规则，以使程序更简洁。例如，当操作的尾声包含后续操作的序言时，两个面板可以合并为一个。另外，当操作的序言不包含有用信息时，可以省略。

表示语言与 Chimera（第 19 章）的可编辑历史记录非常相似。但是，两种语言之间存在许多显著差异。首先，Chimera 在其历史记录中使用实际屏幕图像。面板是屏幕部分的快照，突出显示重要对象。

![](img/51caaf34f55bf35295cd6b52b928f8ff_441_0.png)

图 3. 重命名 "slides talk" 操作的图形表示。第一个面板显示重命名前表示文件 slides 的图标。图标类型和颜色（此处由图标的虚线轮廓表示）用于唯一标识对象。第二个面板显示重命名操作后的同一文件图标。请注意，文件名已更改。此变化表示重命名操作。

PURSUIT 使用更抽象的表示。脚本中出现的是屏幕上出现内容的图标表示。另一个差异是特定面板内容的确定方式。在 Chimera 中，面板不仅包含操作涉及的对象，还包含附近的对象。这是为了提供上下文信息以识别感兴趣的对象所必需的。在 PURSUIT 中，面板中只描绘操作涉及的对象。这种差异可能源于两个系统领域的不同。在绘图领域，对象本身可能无法唯一标识（例如，两个正方形）。在 PURSUIT 中，对象的图标表示及其属性可以唯一标识它。领域差异也解释了两种表示的另一个差异：Chimera 历史记录必然保留空间关系。在 PURSUIT 中，这些关系不是必需的，因此被省略。最后，PURSUIT 中的脚本可以概括，并包含文本信息以传达这些概括。Chimera 只允许用户指定对象作为从历史记录派生的宏的参数。未提供概括机制。PURSUIT 与 Chimera 之间的差异以及表示语言的独特功能，将在以下示例中说明。

## 示例

假设用户定期备份 "papers" 文件夹中所有 ".tex" 文件。要备份文件，她将它们复制到 "backup" 文件夹，然后压缩副本。为了编写自动执行此操作的程序，用户在特定文件集上演示程序的操作。在演示过程中，底层 PBD 系统尝试创建程序。在程序构建过程中，其可视表示会出现。

图 4-6 显示了演示过程中正在开发的可视脚本的模拟。demon-



图 4. 复制操作。文件集图标上的属性指示系统所做的推断：所有复制的文件都采用 <n1>.tex 的命名形式。

![](img/51caaf34f55bf35295cd6b52b928f8ff_442_0.png)

图 5. 用户将副本拖动（移动）到备份文件夹后，第二个面板出现。请注意，在脚本中，副本集图标已从 "papers" 文件夹移动到 "backup" 文件夹，反映了用户在实际界面中看到的变化。

![](img/51caaf34f55bf35295cd6b52b928f8ff_442_1.png)

演示。第一个面板（图 4）在用户打开 "papers" 文件夹、选择所有要复制的文件并复制它们后出现。请注意，复制操作仅用一个面板表示。这是因为复制操作的序言提供的信息不比尾言已提供的更多。因此，第一个面板是多余的，被省略了。这是使可视化表示简洁的启发式方法的一个示例。

用户通过单击副本并将其拖动到 "backup" 文件夹来移动副本后，图 5 中的新面板出现，描绘了移动过程。仅添加一个面板来说明移动，因为复制操作的尾言包含了移动操作的序言。最后，用户选择所有副本并将其压缩。图 6 显示了完成的程序。

## 此表示的优点

可视化语言表示为程序代码提供了熟悉且具体的表示，并向用户提供即时且易于识别的反馈。它有几个优点。

![](img/51caaf34f55bf35295cd6b52b928f8ff_443_0.png)

图 6. 完成的脚本。压缩操作由副本图标的高度差以及第二和第三个面板中副本名称的差异表示。这种差异类似于用户在实际界面中会看到的真实文件图标外观的变化：在实际界面中，压缩操作用较短的图标替换文件的图标，并在其名称后附加 '.Z'。

使用图标表示数据可最大限度地减少显式变量和赋值语句的使用。这使程序更加具体。此外，数据图标在外观上与它们所代表的桌面对象非常相似。尽可能接近真实对象来表示数据的语言更易于理解 [Hutchins 86]。

同样，操作表示易于理解，因为程序中对象的变化反映了执行操作时实际桌面对象的变化。此外，以这种熟悉的方式表示操作，用户无需学习特殊的 ``代码'' 或语言来理解程序。本质上，程序成为随时间推移对数据变化的符号表示。

最后，使用属性和集合对象也有助于最大限度地减少传统控制结构（如循环和条件语句）的使用。经验表明，初学者通常难以理解这类程序结构。

## 结论

我们提出了一种可视化语言的新设计，用于在可视化 shell 领域的 PBD 系统中同时充当反馈形式和程序代码表示。该语言融合了一些使电子表格如此成功的相同认知原则：使用熟悉且具体的表示以及使用即时反馈 [Lewis 87]。对该语言的初步反应是积极的。

目前，该语言正作为 PURSUIT (Modugno 93) 接口的一部分实现。使用此原型，我们正在探索启发式方法，例如何时省略序言面板以及何时将简洁操作合并到单个面板中，以使可视化表示更加简洁。为了允许更通用的程序，我们设计了显式循环和条件语句等控制结构的表示。我们还扩展该语言以包括其他对象（如对话框、窗口和菜单）的表示。因为我们希望可视化语言包括用户可能添加到系统的实用程序的表示，我们设计了一种简单的声明式语言来指定操作的图形表示。这使可视化语言易于扩展。最后，为了允许用户更改或更新脚本，我们正在为可视化语言设计一个图形编辑器。

## 致谢

该工作由 NSF 补助金编号 IRI-9020089 支持。第一作者还获得了 Fannie 和 John Hertz 基金会的补助金资助。

## PBD 调用技术：
综述与提案

David S. Kosbie
and
Brad A. Myers

### 引言

本书的其他章节描述了各种各样的 PBD 系统。这些系统将 PBD 技术应用于宏创建、图像整理、小部件构建和通用编程等多种问题。它们共同表明 PBD 对大多数最终用户任务具有潜在的力量和相关性。虽然这些系统使用许多不同且看似不一致的范式，但大多数实际上共享一个共同结构：

- **程序创建：** 通过某种 *演示* 技术，最终用户创建一个 *程序*（或 *脚本*）。本章中“程序”一词，并非指最终用户演示的抽象过程，而是指 PBD 系统生成的具体内部表示。该程序可能永远不会显示给用户。它甚至可能没有显式的符号表示！然而，在某种程度上，它 *必须* 存在。毕竟，PBD 是通过演示进行编程，没有程序的编程又是什么？

- **程序调用：** 创建后，程序必须被 *调用*。也就是说，PBD 系统必须确定程序应被 *执行*。这通常是对最终用户显式操作的响应，但不一定如此。例如，PBD 系统可能会在推断适当时自动调用程序。尽管如此，必须存在某种调用技术 — — 否则，程序有什么用？

- 程序执行：在此最后一步中，PBD 系统必须实现其在程序创建过程中从最终用户演示中推断出的更改（即，它必须 "运行" 程序）。

迄今，研究人员主要关注程序创建。因此，尽管他们的系统展示了令人印象深刻的独特且有用的创建技术阵列，但大多数也使用简单的调用机制。一个显著的例外是 Richard Potter 关于调用的工作，无论是在他的 Triggers 系统中，还是在他关于 "Just-in-Time" 编程的概念中（第 17 和 27 章）。尽管如此，有证据表明，优先级的转变，更认真地考虑调用阶段，可能为整个 PBD 领域带来显著回报。为了说明这一点，我们提出两种新技术：

- 基于事件的通用调用；和

- 通过演示进行程序调用。

这些技术正作为 KATIE 项目 [Kosbie 93] 的一部分进行研究，应能显著增强 PBD 系统。通过回顾当前使用的技术并提出令人兴奋的新替代方案，本章旨在使研究界关注 PBD 调用的重要性。

当前系统使用的调用技术可分为基于事件的技术和非基于事件的技术。尽管大多数系统（包括几乎所有商业系统）严格使用基于事件的方法，但非基于事件的方法目前更有趣、更复杂。然而，它们是否更强大尚待确定。本节其余部分详细介绍了各种方法。

## 基于事件的技术

基于事件的调用技术响应特定事件（如按键）来调用程序。这一类实际上是许多临时技术的集合，包括响应以下情况调用程序：



- 按键：通常会保留一组键盘按键（通常是“F”键），以便用于调用程序。一旦绑定，该键即称为“热键”。

- 菜单选择：创建程序后，可以为其命名，并将其包含在可用程序的菜单中。从此菜单中选择名称将调用相应的程序。

- 对话框输入：同样，可能有一个用于管理程序调用的对话框。如果最终用户将程序名称输入到对话框的特定字段中，则会调用该程序。

- 图标选择：某些系统将程序附加到特定图标上，因此选择图标将调用程序。

- 时间：某些系统（如 HP NewWave [Fuller 89]）允许用户指定程序应被调用的特定时间。到达该时间时，系统生成的时钟事件将调用该程序。

## 非基于事件的技术

多种研究系统已超越传统的基于事件的调用技术，产生了一系列有趣的替代方案。这些方法倾向于数据驱动——系统不关注用户生成的事件，而是对底层数据结构的变化做出反应。当然，这假设系统可以访问（并了解）数据结构，并能准确检测这些结构何时何地发生变化。此类方法包括：

## 约束

基于约束的 PBD 系统在应用程序数据中存在特定关系时调用程序。例如，在 Chimera（第 12 章和 [Kurlander 92]）中，用户可以定义一个“近似切线”约束，当一条直线在某个容差范围内与圆相切时，该约束计算结果为“真”。然后，用户可以定义一个程序（当然是通过演示）来使近似切线完全与圆相切。此后，只要任意直线与任意圆之间存在“近似切线”关系，程序就会被调用（直线将变得相切，无需进一步的用户干预）。同样，Triggers（第 17 章）在屏幕像素模式满足特定用户定义的约束时调用程序。除了为程序调用推断约束之外，Garnet（第 10 章）还允许程序员使用任意 Lisp 表达式显式定义此类约束。

为什么这种方法不被视为基于事件的？简短的答案是，这些系统根本不需要观察事件流。相反，它们可以依赖数据驱动机制：例如，可以用变量所包含的约束对其进行标注。每当变量发生变化时，可以评估相关约束，如果任何约束得到满足，则可以调用其关联的程序。不过，事实是，这种方法可以由基于事件的系统模拟：对于任何给定的约束，只有某些事件可能导致约束得到满足。系统可以在所有此类事件之后评估约束。这里的关键问题是要求最终用户预先识别每个约束的所有潜在相关事件。例如，为了模拟“近似切线”约束，最终用户必须识别所有可能导致直线与圆近似相切的事件。这些包括创建、移动或调整任意直线或圆的大小，以及不太明显的事件，例如更改直线的粗细。除了繁琐之外，此过程也不可靠：遗漏任何这些事件都可能导致约束实际上已得到满足但程序未被调用的情况。可以通过在每个事件后测试每个约束来避免这种情况。然而，这极其低效。归根结底，虽然基于约束的调用可以由基于事件的方法模拟，但这些技术在本质上是不同的，应该由单独的机制处理。

## 主动值

更广泛地说，基于主动值的系统在特定变量的值发生变化时调用程序。这种方法涵盖了基于约束的方法，因为调用的程序可以设计为仅在更改后的变量现在满足某个约束时才继续执行。例如，在 Rehearsal World（第 4 章）中，最终用户可以将一个“数字演员”（即用户定义的数值变量）放置在“舞台”上，并为其定义一个“更改动作”。这样的更改动作之一将图形扫帚分成数字演员指示的部分数量。一旦定义了此更改动作，每当数字演员的值发生变化时，扫帚就会自动更新。同样，Peridot（第 6 章）将主动值应用于小部件构建领域。

## 自动化

在迄今提到的所有技术中，最终用户要么显式调用程序，要么详细说明程序应被调用的条件。无论哪种情况，最终用户在程序调用中都扮演了*主动*角色。然而，最终用户也有可能扮演*被动*角色。通过分析用户的一般使用模式，此类系统试图推断应调用推断程序的情况。利用这种方法的系统包括预测计算器（第 3 章）和 Lantern [Lerner 89]。

尽管基于事件的调用技术很普遍，但它们的能力实际上相当有限。除了时间方法之外，它们都要求每次程序调用都必须由最终用户显式启动。此外，由于这些方法是*临时性*的，它们为最终用户掌握和 PBD 系统开发者支持呈现了许多不一致的范式。为了说明这可能带来的限制，请考虑以下场景：

## 泛化基于事件的调用

Carl 是一名典型的最终用户，他对自己的文字处理器感到恼火——每当他执行“查找单词”命令时，找到的单词会被高亮显示并定位到屏幕顶部。他说，问题是他无法看到选定内容之前的行，并且总是滚动文本以将选定内容放在页面中间。为了解决这个问题，他使用现成的 PBD 系统创建了一个执行必要滚动的程序。现在，他只需要指示计算机在每次向文字处理器发出“查找单词”命令时执行此程序。此时，他停下来，困惑不解...

这个场景的要点是，*程序本身很容易创建；困难在于指定如何调用程序*。此外，尽管他希望根据某个事件的发生来调用自己的程序，但当前的基于事件的技术都无法令人满意地实现 Carl 的目标。

这些担忧促使提出了一种*泛化*的基于事件的调用方案。也就是说，与其允许程序由一系列杂乱的选定事件调用，不如允许*任何事件*调用程序。这种方法在将低级用户事件（如鼠标移动）映射为高级事件（如菜单选择）的系统中效果最好，因为后者更有可能对应用户的意图。此类系统包括 KATIE [Kosbie 93]、Apple Events [Apple 91] 和 HP NewWave [Fuller 89] 等。这不仅涵盖了当前使用的所有临时性基于事件的方法，甚至解决了 Carl 的问题：他可以让“查找单词”高级事件调用他的程序。此外，这只是更大一类问题的一个示例，包括以下任务：

- 在（删除文件的事件发生前）将文件复制到短期备份目录中；
- 在（启动应用程序的事件发生时）执行初始化序列；以及
- 在（注销的事件发生时）打印明天的日历。

虽然一些现有系统确实为少数选定的高级事件提供了这种支持，但没有一个系统针对任意高级事件提供此类支持。因此，尽管这种技术甚至没有涉及 PBD 技术可以创建的实际程序类型，但它明显将 PBD 技术的适用性扩展到了全新的一类问题。

## 通过演示进行程序调用

上一节认为，最终用户应能够指定程序应根据任意高级事件进行调用。这引出了另一个难题——用户究竟应该如何进行指定？在上面的示例中，尽管 Carl 知道他希望在每次从菜单（或键盘加速器）中选择“查找单词”时如何调用他的程序，但他仍必须将此指定给 PBD 系统。一种方法是允许用户以文本形式输入此信息。然而，这要求用户了解他执行的所有操作的内部名称和相关语法，这既不切实际，也违背了 PBD 的精神。此外，这一缺点与这些操作是否使用高级事件表示无关，因此是所有 PBD 系统的通用问题。

幸运的是，不需要文本输入：调用事件可以通过演示来指定，就像程序本身一样！也就是说，在程序创建阶段，最终用户不仅要演示程序应该做什么，还要演示它应该在什么时候做。在上面的示例中，在创建滚动文本的程序之前，Carl 将单独记录他在 se-



选择了“查找单词”命令。这种方法以直观且直截了当的方式明确解决了规范困境。

如果将PBD系统的*完整推理能力*应用于调用演示，这种方法会更具前景。例如，用户应能够演示调用事件的多个正例和负例。为了说明，假设典型图形编辑器的用户希望添加这样的行为：在红色矩形中单击鼠标时，将该矩形的颜色更改为蓝色。值得注意的是，现有的基于事件的技术都不允许这种行为，因为它们无法根据对任意对象的鼠标单击来调用程序。然而，使用这里描述的技术，用户可以分两个简单步骤添加该行为：

- 1. 演示调用事件。假设用户展示了两个正例（单击两个不同的红色矩形），然后展示了两个负例（例如，单击一个红色椭圆，然后单击一个蓝色矩形）。由此，推理引擎应能推断出适当的事件。
- 2. 演示程序。这一步很简单——前一步将“输入”限制为红色矩形，从而*使程序本身无需条件语句*。因此，也许在特殊的定义程序模式下，用户在红色矩形中单击以调用程序演示，然后仅将矩形的颜色设置为蓝色。

关于广义事件调用有许多有趣且困难的问题。本节简要提出其中几个。

## 问题

- **事件参数访问：** 被调用程序如何访问调用事件的参数？考虑备份已删除文件的示例。在被“删除文件”事件调用后，执行复制操作的程序必须引用正在被删除的实际文件，该文件是“删除文件”事件的一个参数。
- **事件修改：** 是否应该可以修改，甚至完全忽略调用事件？例如，如果由“删除文件”事件调用的程序确定该文件实际上不应被删除，则该程序应能够禁用对“删除文件”事件的进一步处理。

- **事件顺序：** 有时需要在处理调用事件之前执行程序——例如在删除文件之前复制它们——有时则需要在之后执行——例如在启动应用程序后初始化应用程序。
- **其他泛化方案：** 上述广义事件调用方案未涵盖某些情况。例如，基于一系列事件进行调用，或基于两个事件中的任意一个（或者更一般地说，基于事件的任意布尔表达式）进行调用。
- **应用于数据驱动方法：** 通过演示进行程序调用并不局限于基于事件的PBD系统。例如，基于约束系统的用户应能够演示约束，当该约束满足时会调用他们的程序。事实上，Chimera（第12章）已经支持这种行为。
- **其他领域：** 声明何时调用某个过程的一般问题并不局限于PBD领域。例如，在Office-by-Example [Zloof 77]（一种办公自动化系统）中，用户编写的程序由各种事件触发（邮件到达、定时器闹钟响起等等）。在编程语言领域，非显式方法调用至少可以追溯到Conniver [McDermott 72]提供的“模式导向调用”，并在许多现代语言中普遍存在。我们目前正在研究将更强大的调用技术应用于PBD领域的方法。
- **合适的平台：** 如前所述，这种方法在支持高级事件的平台上最为有效。此外，希望利用这些想法的应用程序开发人员可以考虑使用一种架构，该架构还提供基于当前事件的低级分发支持。此类系统的列表众多且不断增长，包括Apple Events [Apple 91]、HP NewWave [Fuller 89]、TCL [Ousterhout 90]和KATIE [Kosbie 93]。AIDE系统（第18章）也基于KATIE的工作提供了此功能。

## 工作现状

广义事件调用是KATIE项目（Kosbie 93）的一个方面。KATIE是一种改进系统范围事件宏设施的新架构，由第一作者作为其在卡内基梅隆大学的博士论文的一部分进行开发。当前工作重点是解决这里提出的各种问题，并扩展聚合事件模型（第22章）以促进这些技术。

## 结论

在详细介绍当前PBD系统中的程序调用方法后，本章提出了两种新的PBD调用技术：

- 程序应基于任何高级事件进行调用；以及
- 用户应能够以演示方式指定此事件。

尽管仍存在一些困难问题，但该提案可能显著扩展PBD技术可以解决的问题类别。这导致了本章也许最重要的结论：当前大多数程序调用技术，尤其是基于事件的技术，都是原始的、临时性的，并且现在正在限制这项激动人心的新技术的潜力。希望研究界能注意到PBD调用技术的重要性——以及其丰富的潜力。

## 致谢

本研究部分由NSF拨款编号IRI-9020089资助，部分由美国空军系统部（AFSC）航空系统部赖特研究与开发中心电子设备实验室（Wright-Patterson AFB, OH, 45433-6543）根据合同F33615-90-C-1465，Arpa订单编号7597资助。

本文档中包含的观点和结论属于作者，不应被解释为代表美国政府的官方政策，无论是明示还是默示。

## 基于聚合事件的系统范围宏设施：一项提案

David S. Kosbie 和 Brad A. Myers

### 引言

用户定义的宏在当今高度交互式图形应用程序的用户中获得了广泛的流行。这种流行证明了宏所能提供的强大功能。通过将复杂的动作序列封装为脚本，然后可以由单个事件（例如按键）调用，宏可以

- 节省时间：从脚本读取动作的速度远快于用户手动输入；
- 减少错误：脚本始终读取正确，而用户在输入重复命令时经常出错；以及
- 自主运行：长时间运行的脚本可以在没有人工操作员的情况下执行，使用户能够执行其他任务。

此外，宏实际上是由最终用户以演示方式创建的程序。因此，宏代表了PBD技术的第一个大规模商业成功。

然而，这种成功在很大程度上仅限于*特定于应用程序*的宏设施——即随特定软件包分发并与其紧密关联的宏设施。尽管如此，仍可以提出有力的论据支持一套*系统范围*（因此与应用程序无关）的宏设施。除其他优势外，这种方法允许宏包含来自多个应用程序的操作，并为开发人员支持和最终用户学习提供单一机制。系统范围宏设施的吸引力还体现在市场上此类产品数量的不断增加。不幸的是，即使是最流行的这些系统，例如Tempo II Plus [Affinity 91]和QuicKeys [CESoftware 90]，也存在严重缺陷：最重要的是，与其特定于应用程序的对照物相比，它们产生的宏不够健壮且不够直观。这些问题源于动作在执行它们的应用程序之外被记录而导致的语义细节丢失。例如，如果宏系统只记录一系列鼠标移动，它如何推断用户刚刚将文件图标拖入了回收站？

这个棘手问题导致了*高级事件*（相对于鼠标单击和按键等*低级*事件）的发展。例如，使用高级事件，一旦桌面应用程序确定文件被拖入回收站，应用程序不会实际删除文件，而是会向自身发送一个“删除文件”高级事件。该事件被传递到系统，可以在其中记录，然后发送回应用程序，最终在其中执行。这是Apple Events [Apple 91]和HP NewWave [Fuller 89]使用的基本方法，在Microsoft OLE [Petzold 91]中则程度较轻。这些架构代表了对高级事件范式的重大承诺，并且随着开发人员和最终用户开始欣赏这种方法的强大和优雅，它们正在取得越来越大的成功。

然而，本章提出，现有的高级架构还不够。基本问题是——就像它们所包含的低级宏设施一样——它们记录了事件的*扁平*历史。虽然这些事件的级别高于鼠标和键盘操作，但它们仍然被分组在*一个*级别中。这很成问题，因为人类通常执行具有丰富多级结构的任务。例如，图1描绘了一个非常高级的“编辑文件”事件，它包含一个“保存文件”事件，而该事件本身又包括指定新文件名的子任务，然后又包括编辑的子任务



![](img/51caaf34f55bf35295cd6b52b928f8ff_457_0.png)

图 1. 用户在结构丰富的高级任务（例如在编辑会话中命名文件）的上下文中执行低级事件，例如键入单词 "foo"。

对话框中的一个字符串，最终包括输入实际按键的低级子任务。如果系统的历史记录只包含一级事件，那么所有基于历史记录的支持——包括宏记录和播放、撤销、基于事件的调用（在第 21 章中描述）等等——都局限于该级别。此外，仅在历史记录中包含所有这些事件（当前系统可以做到）是不够的——系统还必须维护事件的基本结构（当前系统无法做到）。否则，系统会错误地将相同的操作（例如撤销或播放）应用于同一事件的多个级别。

基于这一推理，本章提出了聚合事件（Aggregate Events），这是一种新的应用程序事件处理模型，它将当前的高级事件范式扩展到包含任意级别的结构化历史记录。聚合事件模型是 KATIE [Kosbie 93] 的基础，KATIE 是一种用于改进系统范围基于事件的宏设施的新架构。在此模型下，应用程序将低级输入事件（例如鼠标单击）分组为更高级别的界面事件（例如菜单选择），然后将这些事件分组为更高级别的应用程序事件（例如“删除段落”），这些事件还可以分组为更高级别的事件，例如“编辑文件”。当应用程序将事件分组为更高级别的聚合事件时，该事件通过当前高级架构所使用的相同方式发送到系统调度程序。然而，额外的聚合信息将允许系统维护结构正确的历史记录。借助聚合事件，系统范围的宏设施应该能够匹配甚至超越特定于应用程序的方法的能力，并作为复杂的、演示式的最终用户编程的可行平台。

## 结构化多级历史记录的优势

这种方法的诸多优势主要源于事件历史记录与用户意图之间更好的匹配。确实，现有的高级模型正是利用了这一点——通过表示“选择文件”等事件，而不是“鼠标按下”事件，它们生成的脚本具有以下特点：

- 更健壮：记录脚本中的更高语义内容改善了在新情况下的播放（例如，当宏操作的对象在屏幕上移动时，宏可能仍能正确工作）；
- 更直观：包含“选择文件”等事件的脚本比包含鼠标和键盘操作的脚本更易于理解、阅读和编辑；以及
- 更高效：使用高级事件的宏通常播放速度更快，因为它们不需要经过中间状态（例如，应用程序可以通过直接将对象移动到新位置来处理“拖动对象”事件，而不需要实际将对象拖过每个中间点）。

然而，按照同样的逻辑，将模型扩展到更高级别的事件应该会产生更健壮、更直观、更高效的脚本。此外，保留聚合信息使历史记录的结构更贴近用户的任务结构。这反过来使用户能够将任何可用的基于历史记录的支持应用于其任务的任何级别。这种方法的其他好处包括：

- 多级撤销：当用户在执行某个复杂任务后选择“撤销”时，系统应该撤销整个任务，还是仅撤销任务的最后一步？例如，假设用户选定了一些文本，然后使用对话框设置文本的字体。如果她随后选择“撤销”，系统应该将文本的字体重置为之前的字体（通过撤销高级别“设置字体”事件），还是以最终状态重新打开对话框（通过撤销中级别“关闭字体对话框”事件）？这个问题没有绝对的答案——用户可能希望两种行为中的任何一种。聚合事件的结构化多级历史记录扩展了当前技术，使系统能够以通用的系统范围方式支持这两种选项。

- 改进的基于事件的调用：在第 21 章中，我们提议 PBD 系统应允许用户演示其程序应在何时被调用。该提议与这里提出的想法之间存在强大的协同作用——通过暴露用户任务结构的更多级别，系统使用户能更好地控制哪些类型的事件应调用用户创建的程序。

- 改进的脚本匹配：对于复杂宏，最好允许最终用户记录多个脚本，演示宏在不同情况下应如何工作。推理引擎的一个重要且困难的步骤是匹配同一宏的两个（或多个）脚本中的等效状态。聚合事件模型通过解决两个常见问题（多种调用方法和多种事件顺序）来改进脚本匹配。值得注意的是，其他技术（如预期反馈，在第 9 章中描述）可以最大限度地减少这些问题发生的情况，并且肯定会补充这里描述的技术。

- 多种调用方法问题：应用程序通常支持多种独立的方法来调用其最常用的功能。例如，文字处理器可能会通过从“格式”菜单中选择“粗体”，或者直接输入“meta-B”来使选定的文本加粗。在多个脚本中匹配这两个看似不相关的操作是一项非常困难的任务。然而，如果事件历史记录中两次都包含“使选择加粗”事件，则匹配问题将消失。

- 事件顺序问题：即使最终用户足够友善，只使用一种调用方法，脚本匹配器的问题也并未全部解决。考虑一个具有三个组件事件 A、B 和 C 的聚合事件 E。如果最终用户执行这些操作的顺序不影响结果，那么她下次记录脚本时可能会无意中改变它们的顺序。对于推理引擎来说，正确地将“...A,B,C...”与“...A,C,B...”匹配是一项相当大的挑战。然而，由于两个序列都导致相同的聚合事件，问题就简化为正确地将“...E...”与“...E...”匹配。

- 改进的错误恢复：在当前方法中，如果处理高级事件产生错误，系统可以放弃操作，或者应用一些错误恢复机制并重试处理该事件。结构化的多层聚合事件历史记录应通过更精确地指示错误发生在计算的哪个位置来帮助这些恢复机制。此外，一旦错误得到解决，系统可以利用结构化历史记录将计算重置为与错误处于同一级别的前一个事件。这些效果共同作用，应该产生更强大、更高效的错误恢复方案。

- 低级支持：在各种其他情况下，应用程序（或用户）需要访问低级事件，有时是为了帮助分析高级事件，有时是为了直接处理。由于所提议的模型将低级事件集成到结构化历史记录中，它明确支持这些行为。相关情况包括：
  - 预期反馈：在 Allen Cypher 的 Eager（第 9 章）中，系统利用包含记录操作的低级事件来确定这些操作的预期反馈的性质。
  - 手势识别：例如 Dean Rubine 的 Grandma（Rubine 91b）等系统，它们将鼠标移动转换为更高级别的手势事件，可能需要回头参考低级事件（例如，用于重新训练）。
  - 动画：考虑一位几何老师的情况，她通过记录自己沿着摆线路径拖动一个点的动作来演示摆线的形状。显然，当学生重放她的程序时，宏设施发出高级别“移动对象”事件（这会导致点从起始位置立即跳到结束位置）是不可接受的。重要的是点的路径，而此信息仅保留在低级事件中。





- 键盘映射：如今，在多个硬件平台上工作已很常见。不幸的是，这些平台通常配备不兼容的键盘，例如，一个键盘上的“Rubout”键实际上是另一个键盘上的“Delete”键。一种常见的修复方法是让最终用户映射某些键，以便系统在按键经过标准事件处理之前将其转换为其他键。这里的难点在于，声明映射的方法通常是特定于机器的，而且可能也是特定于应用程序的。通过暴露低级事件，该模型允许最终用户使用在其他地方应用的相同宏调用技术来映射键盘——例如，“Rubout”按键可以调用一个（非常简单的）宏，该宏改为发出“Delete”按键。

- 程序测试：有时程序员需要按需发出特定的低级事件序列。例如，在创建新小部件后，程序员可以使用带有低级事件的宏来对代码进行基准测试和调试。

任何实现聚合事件架构的人都面临三个主要问题：

- 结构组成；
- 粒度；和
- 所需副作用。

![](img/51caaf34f55bf35295cd6b52b928f8ff_461_0.png)

当然，还有许多其他相关问题——例如，聚合事件参数如何编码，聚合事件如何转换为人类可读的格式？然而，这些问题及其他类似问题并不特定于聚合事件，而是适用于任何高级事件架构。事实上，来自 Apple、Hewlett-Packard 和 Microsoft 的现有系统都为这些问题提供了深思熟虑的解决方案。因此，我们将讨论限制在将多层结构注入事件历史的相关问题上。

图 2. 在图形编辑器中绘制矩形后产生的简单多级结构化历史。

![](img/51caaf34f55bf35295cd6b52b928f8ff_462_0.png)

## 结构组成

创建聚合事件时的首要考虑是如何在历史中生成结构化链接。为了说明，请考虑图 2，其中图形编辑器的用户绘制了一个新矩形。她通过输入低级鼠标事件来实现这一点，这些事件映射为中级反馈事件，进而映射为高级“Draw-Rectangle”事件。这些操作产生了图 3 中所示的扁平事件流。

图 3. 图 2 中操作产生的扁平事件流。

```
Mouse-Down
Draw-Feedback
Mouse-Move
Resize-Feedback
...
Mouse-Move
Resize-Feedback
Mouse-Up
Replace-Feedback
Draw-Rectangle
```

就目前而言，此事件流几乎毫无价值——例如，重播它（如果它没有刚刚导致编辑器崩溃的话）将生成一组鼠标移动、两个反馈对象和三个新矩形！显然，我们必须对这段历史施加结构。

作为第一步，我们可以利用所有事件都通过一个共同点（即系统事件分发器）发送这一事实，从而使我们能够轻松维护一个调用

![](img/51caaf34f55bf35295cd6b52b928f8ff_463_0.png)

图 4. 调用图对图 3 的扁平历史施加了一些，但不足够的结构。

图，如图 4 所示。例如，这表明“Mouse-Down”事件处理程序发出了“Draw-Feedback”事件。有了这些信息，系统可以推断，在重播历史时，这些事件中要么包含其中一个，要么包含另一个，但不能两者都包含。不幸的是，仅靠调用图无法提供足够的结构。例如，图 4 仍然需要链接来指示“Draw-Feedback”和“Resize-Feedback”事件是“Draw-Rectangle”事件的组成部分。事实上，推断这些链接正是我们当前研究的重点。

为此，我们正在开发一套应用程序开发人员可以用来收集缺失组件链接的技术。简言之，其中一种技术基于依赖分析，应用程序提供足够的信息，使系统能够推断，例如，“Resize-Feedback”事件涵盖了先前的“Draw-Feedback”事件。将这些新链接添加到调用图中，会产生一个完整的结构，如图 5 所示。

![](img/51caaf34f55bf35295cd6b52b928f8ff_463_1.png)

图 5. 将依赖链接（本图中的水平箭头）添加到图 4 的调用图中，为事件流提供了足够的结构，以便基于历史的机制（例如撤销和宏设施）可以确定在发出其他事件时应抑制哪些事件。

正在考虑的另一种机制是聚合事件外壳。通过这种方法，当应用程序开始处理未来聚合事件的组件事件时，它会为该事件创建一个外壳。在处理组件事件的过程中，它们会被链接到外壳。例如，当图形编辑器处理“Resize-Feedback”事件时，它知道这些事件最终将成为更高级别事件的一部分，但不知道是哪个更高级别事件，因此它创建一个通用外壳来暂时声明这些反馈事件。当预期的事件（在此例中为“Draw-Rectangle”事件）最终发生时，编辑器将该事件与外壳关联。这些技术以及我们正在开发的其他技术应该简化，有时甚至消除结构组成问题。

## 粒度

下一个问题是关于聚合事件的粒度——也就是说，哪些应用程序函数调用适合作为聚合事件的候选项？包含太少将无法充分利用该架构，而包含太多则会使系统的时间和空间资源不堪重负。初步而言，我们提出了一种在 MIKE 系统 [Olsen 88] 中建议且也被 Apple Events 采纳的方案：高级事件应对应用户可能希望撤销的操作。然而，区别在于，应用程序开发人员应在多级撤销的背景下考虑这一点。未来，我们希望为解释这一指标提供更具体的指南。

## 所需副作用

聚合事件面临的最棘手问题或许就是所需副作用。回到图 2 中的示例，考虑中级反馈事件。集体而言，这些事件具有绘制、调整大小和擦除反馈对象的副作用。此外，在重播此历史时，如果系统发出高级“Draw-Rectangle”事件，中级副作用将不会发生。这正是应有的情况。然而，让我们现在假设图形编辑器如下：

- 作为其功能的一部分，“Mouse-Down”事件处理程序将全局变量“Mouse-Down-Posn”设置为单击位置；以及
- “Draw-Rectangle”事件处理程序接受一个顶点作为参数，但从全局变量“Mouse-Down-Posn”读取相对顶点。

尽管此策略似乎合理，并且在常规系统中运行良好，但在高级事件架构中会导致病态行为。如果 "Draw-Rectangle" 事件与其组件事件分开发出（如在重播此历史时可能发生的情况），"Mouse-Down" 事件永远不会发生，因此其所需副作用——设置 "Mouse-Down-Posn"——也永远不会发生。因此，"Draw-Rectangle" 将使用该变量的先前值！当然，此操作的结果定义不明确，在任何情况下都是不可接受的。

处理此情况的最简单策略是禁止其发生（即作为一项政策）。这是所有现有高级事件架构采用的策略。例如，在 Apple Events 中，应用程序开发人员被要求将其应用程序分解为用户界面组件和响应用户操作的代码。这涉及分离两部分的所有代码，然后严格通过 Apple Events 在它们之间进行通信。这一想法在 NewWave 中表现为将代码分为低级 "action processor" 和高级 "command processor"。

尽管此策略有效，但也给应用程序开发人员带来了沉重负担。我们目前正在采取两种手段来减轻该负担。首先，我们正在开发一套聚合事件友好的小部件集——基于这些小部件的应用程序将被分解，并且至少在小部件之上一级能够正确处理聚合事件。其次，我们正在开发检测所需副作用的技术，并在宏回放期间提供其（语义正确）的执行。然而，在短期内，我们将要求应用程序开发人员在小部件级别之上自行进行分解。

还有许多其他值得考虑的有趣问题。例如，应该在所提议的架构之上放置什么样的用户界面（以及程序员界面）？另外，结构化历史中链接的精确语义是什么？这种方法还能以哪些其他方式惠及 PBD 技术？我们正在积极探索这些及其他问题。

## 其他问题

聚合事件是 KATIE [Kosbie 93] 的基础，KATIE 是一种用于改进系统范围、基于事件的宏设施的新架构。KATIE 由第一作者作为其在卡内基梅隆大学的博士论文的一部分进行开发。因此，该模型目前处于 "fluid" 状态。如所述，pre-

## 工作状态




当前重点是改进聚合事件结构组合的技术。然而，我们也在其他维度上取得进展，并希望在不久的将来能够分发KATIE原型。

## 结论

本章介绍了系统级宏设施的优势，并回顾了现有方法。随后，我们提出了一种基于聚合事件的新型更强大模型。该模型通过将多级结构注入事件历史，扩展了高级事件架构（如Apple Events和HP NewWave）。通过更紧密地将事件历史与用户的任务结构相匹配，聚合事件模型产生的脚本比当前方法更加健壮、直观和高效。新模型还允许用户将任何可用的基于历史的支持（如撤销、宏录制和回放）应用于其任务的任何级别。其他好处包括改进脚本匹配和错误恢复，以及对预期反馈和手势识别的低级支持。尽管一些重要的设计问题仍然存在，但初步结果非常有希望。借助聚合事件，系统级宏设施应当能够匹配甚至超越特定于应用程序的方法的能力，并作为复杂的、演示式的最终用户编程的可行平台。

## 致谢

本研究部分由NSF拨款编号IRI-9020089资助，部分由美国空军航空系统部（AFSC）赖特研究与开发中心航电实验室，地址为赖特-帕特森空军基地，俄亥俄州，45433-6543，根据合同F33615-90-C-1465，Arpa订单第7597号资助。

本文档中包含的观点和结论均为作者个人观点，不应被解读为代表美国政府的官方政策，无论是明示还是暗示。

## 黄页广告概念结构

（一个“展示广告”）

广告商：（一个标题）

文本：Harnum Crane Service

（一个标语）

文本：18 到 100 吨液压

主体：

（一个标语）

文本：高达 240 英尺的吊臂

（一个起重机插图）

（一个“地址”）

街道：869 Woburn St

城市：Wilmington

## 黄页广告

哈纳姆起重机服务
18 到 100 吨液压
高达 240 英尺的吊臂
威尔明顿 658-5220 温彻斯特 729-9620
869 Woburn St. 威尔明顿

## 黄页列表广告

哈纳姆起重机服务
18 到 100 吨液压
高达 240 英尺的吊臂
869 Woburn St., 威尔明顿
威尔明顿....................658-5220
温彻斯特....................729-9620

## 使面向可视化问题求解者的编程变得易于使用

亨利·利伯曼

### 引言

平面设计师、建筑师、多媒体设计师、动画师以及CAD/CAM系统用户都是可视化问题求解方面的专家。迄今为止，基于计算机的图形编辑工具为这些人提供了显示和编辑其设计可视化表示的手段，但对可视化设计师所执行的问题求解过程提供的显式支持很少。一项关于可视化设计领域中知识实际如何传递的研究表明，可视化设计师高度依赖于可视化示例的生成和评论。通过演示进行编程是一种技术，它允许直接从图形示例的展示（以及对其的一些解释）构建程序。本文介绍了一个场景，说明如何使用特定的演示技术——图形标注——来传达设计的结构，以便系统能够自动执行布局任务。

平面设计师或多媒体设计师的目标通常是创建一个用于向观众传达某些信息的图形工件。设计师必须将其沟通意图编码为驻留在图形编辑器中的媒体对象的某种结构化表示。

### 表示示例设计：黄页广告

问题在于，当前一代图形编辑器仅保留设计选择的结果，即设计师所选择的媒体元素的排列。这是脆弱的，因为如果负责当前图形选择集的任何假设发生变化，该设计可能不再作为其沟通目标的解决方案有效。例如，如果屏幕或页面上的空间量发生变化，对此类变化的正确响应并非简单地拉伸或缩小设计，而是更改关于字体、宽高比或元素放置的决策。设计师必须“仿佛”新情况从一开始就存在一样重新设计工件，同时尽可能保留原始推理[不一定是原始数据]。这个过程既乏味又容易出错，计算机辅助在此可以对设计师提供真正的帮助。

在文化上，设计师习惯于直接操作设计的可视元素，而完全不习惯于以文本输入抽象概念。因此，一种可能的方法是使用具体的可视示例作为可视设计领域中抽象概念的表示。

我将使用黄页电话目录中的一则广告作为示例设计（参见图1）。这种格式称为展示广告。为了强调信息的某些方面并保持风格一致性，会对字体和位置做出微妙的决策。将这些决策从设计师传达给机器的任务，才是构建智能设计助手所面临的挑战。

知识工程师进行表示活动的一个重要组成部分是建立概念领域的结构。部分-整体层次结构指示设计组件之间的关系。继承层次结构将更具体的概念与更一般的概念联系起来。这些是以文本面向对象描述语言的术语表达的，下面给出了一个示例。

```
(defob yellow-pages-ad)
```

```
(defob graphic-ad-component () (ad-component graphic))
```

```
(defob display-ad
  ((advertiser (a 'graphic-ad-component))
   (body (a 'graphic-ad-component))
   (information (a 'graphic-ad-component))))
(yellow-pages-ad))
```

```
(defob listing-ad
  ((advertiser (a 'graphic-ad-component))
   (address (a 'graphic-ad-component))
   (phone-number (a 'graphic-ad-component))))
(yellow-pages-ad))
```

为平面设计师编写此类描述作为传达设计中概念信息的手段是有问题的。语法难以记忆，概念与图形元素之间的联系并不立即显而易见。

我们提出了一种替代方案。我们希望允许设计师通过用我们称之为*元图形*的具体图形示例进行标注，来传达关于设计的分类学知识，元图形是旨在描述编辑器中其他图形对象的图形对象。*元图形编辑器*可以区分对象级图形和元图形，无论是由用户明确指示，还是通过可视解析器（如[Lakin 87]或[Weitzman 92]中所见）。它们可以提供将知识结构附加到元图形的功能，这些结构可用于自动化设计系统。

![](img/51caaf34f55bf35295cd6b52b928f8ff_471_0.png)

图1. 黄页广告示例

### 元图形标注传达设计结构

标注是引入图片中的文本元图形标签，用作指向设计中图形元素概念功能的可视指针。在图2中，用户通过将图形标签附加到每个元素来标注黄页广告，使用图形编辑器提供的相同操作。请注意，标签本身也可以被标记，以产生多层结构。

图2. 黄页广告的元图形标注

![](img/51caaf34f55bf35295cd6b52b928f8ff_472_0.png)

元图形编辑器的任务是在设计的概念结构与基本图形元素（如线条、文本或位图）及其属性（如字体和颜色）之间建立关联。图3通过检查器[或浏览器]界面说明了我们示例广告的图形结构。




![](img/51caaf34f55bf35295cd6b52b928f8ff_473_0.png)

图 3. 黄页广告的纯图形对象结构

只需记录元图形注释中标签和线条的位置，一个非常简单的可视化解析器就能生成与注释相对应的层次结构，并在概念结构的部分与作为其示例的图形结构之间建立交叉链接。注释使设计师能够直观地验证知识结构与图形结构具有清晰的对应关系。

![](img/51caaf34f55bf35295cd6b52b928f8ff_474_0.png)

图 4. 黄页广告的概念结构

图 4 显示了从元图形注释中获得的概念结构。

## 注释与演示编程

几种演示编程系统，如作者的 Mondrian、Maulsby 的 Metamouse 和 Kurlander 的 Chimera，已被设计为在图形编辑领域运行。此类系统会记录图形编辑器中的用户操作，例如创建线条或文本，以及颜色或对齐等属性更改。为这些系统增加注释功能，将使它们能够将概念结构与图形结构关联起来。随后，同一概念结构可用于生成在视觉上截然不同的图形结构。如果对带注释的项目执行图形操作，这可以向系统指示，应在未来示例中可能接收相应注释的任何项目上执行类似操作。

在黄页中，另一种格式——分类广告——仅包含文本，不包含图形，并显示广告商名称、地址和电话号码等基本信息。字体和对齐关系指示每个组件的概念功能，就像展示广告格式中的位置关系一样。参见图 5。

哈纳姆起重机服务
18 至 100 吨液压
高达 240 英尺的臂架
869 Woburn St. Wilmington
Wilmington_______________________ 658-5220
Winchester_______________________ 729-9620

图 5. 黄页分类广告

为了教会系统如何从展示广告制作分类广告，设计师可以通过修改图形元素的属性，将哈纳姆起重机展示广告转换为上述分类广告的格式。系统会记录修改步骤，并根据注释指定的关系对其进行泛化。

例如，图 6 中对哈纳姆起重机广告中表示地址 "869 Woburn St. Wilmington" 的文本元素进行的交互式字体样式更改，将在记录的过程中表示为以下代码，

```
{setf (font-style (address display-ad)) :bold}
```

这指的是通过其在设计中的注释功能而非图形结构来引用该元素。随后，记录的过程将以展示广告作为参数，并生成类似的分类广告。我们通过用类似概念结构注释一个新广告来提供新示例（参见图 7）。我们可以通过从原始示例复制大部分注释元图形并根据需要进行调整以适应新示例，来利用我们的原始注释。

![](img/51caaf34f55bf35295cd6b52b928f8ff_475_0.png)

图 6. 对字体的交互式更改

![](img/51caaf34f55bf35295cd6b52b928f8ff_476_0.png)

图 7. 另一个展示广告的注释

此结果（图 8）是马萨诸塞州重型设备广告的概念结构，与哈纳姆起重机广告的概念结构类似。

![](img/51caaf34f55bf35295cd6b52b928f8ff_476_1.png)

图 8. 第二个展示广告的概念结构

展示广告的概念结构表示使系统能够自动生成图 9 中所示的相应分类广告。

![](img/51caaf34f55bf35295cd6b52b928f8ff_477_0.png)

图 9. 自动生成的分类广告

在用户演示过程的方式以及系统决定记录的图形操作方面，都必须格外小心。如果用户通过目测而非调用图形编辑器的居中函数来居中图形元素，系统将记录一个移动操作，并且可能无法识别居中对象的意图。此类记录的过程在后续示例中可能无法产生所需的居中效果。某些系统（如 Peridot）包含用于比较图形状态的规则，能够识别居中关系。同样，系统不应过于机械地记录操作，例如将绝对光标位置嵌入代码中。

本文提出了一个场景，说明具体的可视示例如何作为在图形编辑器中传达设计知识的一种手段。注释充当编程中变量的图形对照。能够记录用户操作并基于图形注释进行泛化的系统，可以超越当前一代图形编辑器，根据设计组件的功能提供自动生成设计替代方案的支持。演示编程系统可以帮助面向可视化的用户访问计算机的过程能力，而否则这将需要使用文本编程语言进行编程。

## 致谢

MIT 媒体实验室的可见语言工作坊获得了 Alenia、Apple、DARPA、Kansa、NYNEX、Paws 和 Digital 的研究资助支持。

## 使用语音输入消除意图歧义

Alan Turransky

### 引言

演示编程系统使用鼠标输入和 *点击* 范式作为用户交互的主要形式。在演示过程中，可以对用户的操作做出多种有效的解释。演示编程中的一个主要问题是能够消除歧义，确定用户意指其中哪种解释。大多数系统使用固定模型来确定最“合理的推断”，但不幸的是，没有保证的方法可以正确识别用户意图，或在没有进一步帮助的情况下消除歧义 [Cypher 91b]。

问题部分源于鼠标所能传达的信息有限。点击式交互风格限制了用户成功演示其意图的能力，进而导致歧义。因此，人们发明了其他指定详细信息的方法，例如对话框、弹出式菜单、重力点、网格和键盘输入。虽然这些替代方案为问题提供了解决方案，但其使用往往不自然。键盘输入要求用户放下鼠标才能打字。对话框通过强制用户在不同交互模式之间来回切换来打断用户的注意力。更糟糕的是，使用

这些次要方法也可能同样具有歧义。例如，在使用网格对齐两个对象时，系统应该推断对象位于网格单元 (X, Y)，还是相互对齐？如果选择了菜单命令，系统是否会将选择操作的动作记录为演示的一部分？

在认识到这一问题后，一些系统将采用 snap-dragging [Bier 86] 和语义重力点 [Lieberman 92b] 等交互技术来消除鼠标输入的歧义，而不是使用次要方法。在鼠标操作进行过程中可以使用的交互技术可能提供更自然、更有效的解决方案，因为它们允许用户以不干扰其主要任务的方式指示意图。

这种技术之一是语音输入。本章重点介绍了第 16 章中描述的 Mondrian 系统的一个实验性扩展。它探讨了语音输入作为一种便捷手段来消除意图歧义的潜力，方法是允许用户控制系统如何解释其鼠标操作。

### 语音输入的作用

语音输入已作为一种额外的输入机制被纳入系统。绘图和对象操作的界面工具使用鼠标调用。语音输入允许用户在当前鼠标操作进行过程中，通过发出称为语音命令的交互式音频建议 [Articulate 90] 来控制系统如何解释其操作。语音命令是关于鼠标操作应如何解释的预定义描述，并包含系统用于修改其执行的信息。

图 1. 顺序绘制和对齐操作。

![](img/51caaf34f55bf35295cd6b52b928f8ff_480_0.png)

语音输入的典型用途包括完全替代鼠标命令的任务。用户会发出语音命令来关闭窗口，而不是单击其关闭框，或以同样的方式选择菜单项和图标。虽然此类操作为鼠标交互提供了一种替代方案，但它们并未利用多模态输入设备所能容纳的全部范围。Maulsby 提出将音频作为一种工具，用于提供关于什么的口头提示


在演示过程中系统应关注的特性，在第11章描述的Turvy实验中，开始触及语音输入的潜力。

## 为什么使用语音输入？

在日常交互中，我们使用多种不同的沟通方式（Stifleman 92）。我们说话、倾听并进行手势操作。在给出路线指引时，我们用手在视觉上说明路线，同时口头描述。当前的辅助输入方法完全依赖手动交互。当用户执行操作时，他们的手已经被鼠标占用。语音输入为用户提供了一种非常自然且易于使用的沟通方式，它反映了我们正常的社交互动。

语音输入相对于对话框等辅助方法的一个强大优势，在于其能够与鼠标并行工作。使用鼠标输入时，用户受限于按顺序执行操作（图1）。相比之下，语音命令可以定义为一系列操作，并在鼠标操作进行时发出（图2）。每发出一条命令，系统便利用它来修改当前的鼠标操作，使用户能够将一般操作（如“绘制矩形”）自定义为高度具体且有意图的操作（如“在屏幕上绘制一个居中的矩形，尺寸为20像素乘200像素”）。在操作过程中可以发出多条语音命令，以描述特定部分。用户可以启动绘图操作，发出一条命令来处理对齐问题，再发出另一条命令来指示对象的尺寸。语音命令越具体，系统误解鼠标操作意图的可能性就越小。

## 使用语音输入的演示式编程示例

为例说明语音输入的使用如何消除意图歧义，请考虑以下页面布局问题。使用演示式编程系统，设计师希望以图形方式演示如何创建特定的布局样式（如图3所示），并让系统将其概括为一个函数，以便用于以相同样式格式化新文档。创建此布局的标准是：它包含三个对象，一个标题和两个标尺条；顶部标尺条和标题长度应相同；两个对象应左对齐；底部标尺条的水平位置应与标题居中，且其长度应等于200像素。

目前，Mondrian仅包含彩色矩形的绘制例程。在以下示例中，我们将假设系统的图形语言还包括文本。设计师将使用语音输入来控制演示示例时绘制的图形对象的大小和位置，并作为告知系统的一种方式，即在定义过程时应注意上述对象之间的明确几何关系。

图2. 用于调整对象大小和对齐的语音命令。

| 鼠标操作 | 描述 | 语音命令 |
|---|---|---|
| ![Intent with cursor] | 用户启动绘图操作，粗略地定位和调整对象大小。 | |
| ![Intent with line] | 用户发出语音命令，将当前正在绘制的对象的左边缘与文本的相应边缘对齐。 | Align-left |
| ![Intent with long line] | 用户发出语音命令，使对象的长度与文本的长度保持一比一的比例。 | Length-one-to-one |

首先，设计师创建标题对象"Intent"，将其选中，并告知系统演示即将开始。通过最初选中标题，系统默认将其用作“参考”点，检查其与演示过程中创建或选中的其他对象之间的关系。

接下来，设计师开始绘制顶部标尺条。由于其位置应与标题左对齐，设计师在绘制过程中发出语音命令“Align-left”（图2，顶部）。系统通过自动延长标尺条的左边缘（原本未对齐）来响应，使其与标题的相应边缘完全对齐（图2，中部）。除了对齐顶部标尺条外，设计师还希望其长度等于标题的长度。为此，设计师发出另一条语音命令“Length-one-to-one”，系统通过自动以适当尺寸完成绘图操作来响应（图2，底部）。

![](img/51caaf34f55bf35295cd6b52b928f8ff_483_0.png)

图3. 具有独特样式关系的布局。

以类似方式，创建底部标尺条。由于其水平位置应与标题居中，设计师启动绘图过程并发出语音命令“Align-center”。最后，发出最后一条语音命令“Length-200”，以适当调整底部标尺条的长度。

在向系统演示了创建此样式布局所需的关系后，设计师告知系统演示结束。

## 发出语音命令时发生了什么？

系统将语音命令的信息与鼠标操作相结合，以创建操作的描述。从鼠标中，系统知道用户正在某个位置绘制一个矩形对象。语音命令“Align-left”告诉系统，该对象的位置需要更改并与另一个对象对齐，尽管鼠标已提供了初始位置。由于标题被选为参考点，系统随后查看其位置以获取适当值，并将其应用于绘图动作，以按设计师的意图正确定位标尺条。

Mondrian内置了一组固定的启发式规则，用于推断诸如“上方”、“下方”、“左侧”、“右侧”、“居中”等空间关系，以及诸如“半长”和“一比一”等尺寸关系。然而，系统仅在给定容差值下两个参数的绘制或定位相等时才调用这些启发式规则。在演示过程中，当设计师开始绘制顶部标尺条时，其左边缘与标题边缘不够接近，系统无法识别这种关系，因此需要语音命令。

图4. 在新参数上重新应用布局函数。

## 消除用户操作的歧义

如果设计师现在使用新参数执行布局函数（图4），则除了底部标尺条外，所有对象都将根据其自身的标题对象（而非定义过程时使用的原始标题对象）来绘制其尺寸和位置。由于设计师希望底部标尺条的长度固定，因此发出了一条描述其尺寸为绝对数值（即“Length-200”）而非相对值的语音命令。如果设计师在未发出任何语音命令的情况下绘制了标尺条，默认情况下，系统会尝试将尺寸概括为相对值而非绝对值，这并非设计师所期望的。

语音输入通过修改系统对操作的解释方式来消除歧义，这迫使系统调用适当的启发式规则，就好像用户执行操作的方式会导致系统自动触发它一样。在系统记录设计师操作时，它实际上将语音命令纳入了正在定义的内部表示中。命令“Length-one-to-one”最初被翻译为“标题长度的1倍”以正确执行即时操作，随后被概括为“任何标题长度的1倍”，以便在其他类似示例中正常工作。同样，设计师发出了命令“Align-left”，以告知系统应将对象的位置视为“相对于标题对齐”，而不是某组特定坐标，从而改变了系统记住该操作的方式。在鼠标操作进行时使用语音输入，用户可以有效地控制系统如何解释和记住他们的操作。





## Problems

本章简要地说明了语音输入如何帮助通过演示编程系统消除用户意图的歧义。不幸的是，一般来说，使用这种输入方法有许多缺点。

根据其使用范围，语音输入往往会因为多种原因比其他输入方式带来更多问题。在第 11 章中描述的 Turvy 实验中，用户实际上表示他们宁愿从菜单或对话框中选择，也不愿使用语音输入，因为他们不信任语音输入设备的能力。有些系统对音频声音的识别往往很差，而对语音命令的误解对输入来说可能比菜单更糟糕，因为故障率通常更高，也比键盘输入更糟糕，因为打字有更宽容的优势。使用语音输入还涉及三个层次的解释：实际的音频声音、其英文翻译以及作为计算动作的表示。在使用丰富语音命令词汇的系统中，用户还面临着记住命令和知道允许说哪些术语的问题。

使用语音输入的另一个严重问题是，语音命令本身可能具有歧义。取决于它们被定义为做什么以及发出的顺序，它们的使用可能比其他方法产生更多的歧义。在 Mondrian 中，系统的默认行为是在参考点和其他对象之间建立关系。如果未采用此方法，用户发出语音命令“Align-left”，系统如何知道将其对齐到什么和哪里？如果用户发出两个冲突的命令，“Align-left”和“Align-center”，或者按错误的顺序发出它们，该怎么办？系统是否应该默认按顺序执行和记住这些命令？如果是这样，那么使用语音输入的优势将与现有的次要输入方法没有什么不同。

## Implementation

本工作中使用的语音输入设备是 Voice Navigator II [Articulate 90]。Voice Navigator 使用户能够通过在给出特定音频提示时触发界面动作（通常通过手动交互实现）来与 Macintosh 计算机通信。为了使用该系统，必须预先预定义包含单个用户语音录音样本的语音文件和包含显式界面动作的语言文件。由于它不是真正的语音识别，用户必须通过录制音频提示并使用随系统附带的软件将其链接到动作，来训练系统关于声音和动作之间的对应关系。

由于 Mondrian 在 Macintosh Common Lisp 环境中运行，语音命令的动作被定义为 Lisp 函数。当执行语音命令时，它们的动作被展开为低级函数调用，并发送到缓冲区，使系统能够直接复制缓冲区并对其进行求值。

## Conclusion

本章说明了语音输入如何为通过演示编程中的歧义问题提供可能的解决方案。虽然它不是一个完整的解决方案，但它可以为用户提供一种方便的机制来控制系统如何解释和执行动作，从而减少其所做的可能且合理的推断数量。随着语音命令的发出和应用，一般鼠标动作被转换为高度专业化的操作，这些操作可以成功地将用户意图传达给系统。

## Acknowledgments

作者想感谢可见语言工作坊主任 Muriel Cooper 和 Henry Lieberman 对这项工作的支持和鼓励。特别感谢 B. C. Krishna 的有益评论和讨论。MIT 的可见语言工作坊部分由 Alenia Corporation、Apple Computer Inc.、DARPA、Digital Equipment Corporation、NYNEX 和 Paws Inc. 的研究资助赞助。

## Perspectives

虽然上一节将我们的焦点缩小到 PBD 系统的特定组件，但本节退后一步，对通过演示编程提供了一些更广泛的概述。

第 25 章（“Characterizing PBD Systems”）为通过演示编程系统提供了一个通用框架，涵盖了本书中相当广泛的系统种类。这种表征应该使读者能够理解 PBD 系统的共同元素，并欣赏这些元素特定实现之间的差异。

第 26 章是对具有“Demonstrational Interfaces”的系统的概述。它不仅限于本书中的系统，并且涵盖了 PBD 作为其中一部分的某些更广泛的系统类别。本章让我们更广泛地了解演示在人机交互中的应用。

结尾章节（“Just-in-time Programming”）解释了为什么 PBD 非常适合满足最终用户编程的某些需求。

## Characterizing PBD Systems

Allen Cypher, David S. Kosbie and David Maulsby

### Introduction

在本书的介绍中，我们向读者介绍了通过演示编程的概念，说明了 PBD 是什么以及为什么它是可取的。在本章中，我们将讨论进一步，考虑 PBD 系统是如何组成的。也就是说，我们列出了区分 PBD 系统的各种显著维度。这样做的目的是双重的。首先，读者可以将本章作为评估和比较系统的框架。其次，设计者可以将本章作为展示其系统的模型，并作为界定其系统如何为该领域做出贡献的手段。第一部分各章末尾的摘要表是基于这种表征的。

我们沿以下维度表征 PBD 系统：

- **用途与用户** 应用领域是什么？用户是谁？
- **用户交互** 用户如何与 PBD 系统交互以创建、使用和修改程序？
- **推断** 鉴于从有限示例集中推断一般化程序所固有的歧义，PBD 系统如何为用户的演示选择一种解释？
- **知识** 系统在进行推断时可以使用什么信息？

本章的其余部分将详细解释这些维度。

### Uses and Users

### Application domain

有些系统，如 TELS 和 Metamouse，是为特定应用领域设计的，例如文字处理或图形编辑。有时领域相当专业：Tourmaline 包含专门为文本样式设计的 PBD 系统，而 Predictive Calculator 处理算术计算。像 Rehearsal World 这样的系统定义了自己的领域，因为它们是作为特殊用途环境的组成部分构建的。相比之下，SmallStar 在 Star 工作站的许多不同领域中工作，而 Eager、Triggers、AIDE 和 KATIE 是应用程序独立的。

### Intended audience

系统界面的设计在很大程度上受到设计师对受众概念的影响。虽然一些最早的系统是为程序员使用而设计的，但 SmallStar 和 Rehearsal World 开创了为非程序员创建系统的趋势。Mondrian 专门为视觉思考者设计。

用户的专业知识是影响设计的另一个因素。用户专业知识既可以考虑相对于应用领域，也可以考虑相对于 PBD 系统。值得注意的是，本书中的大多数系统都假设应用领域的经验，尽管 The Geometer's Sketchpad 面向几何学生，而 Tinker 面向初学者程序员。

系统在对用户对 PBD 系统本身的专业知识的期望方面也有所不同。例如，Eager 明确设计为无需培训即可使用，而大多数其他系统需要一些培训或经验。

### User Interaction

用户与 PBD 系统的交互包括创建、调用、执行、查看、调试和修改程序。高度交互的系统，如 Metamouse、TELS 和 Tinker，将程序创建与程序执行紧密交织，而类似宏的系统，如 Chimera 的 macros by example，



通常在宏创建后很久才会有单独的执行阶段。

第8章（TELS）指出，针对程序的增量开发和修改进行设计具有实际价值。考虑到我们视为“重复”的现实世界任务存在很大的不一致性，允许用户与程序之间进行持续交互非常有用，从而使创建程序与使用和修改程序之间没有明确的界限。

## 创建程序

本书中各系统的共同点在于用户通过演示来创建程序。创建程序的典型方法是打开录制器，如Pygmalion、SmallStar、Rehearsal World、Mondrian和AIDE所示。预测计算器和Eager略有不同，因为它们始终处于开启状态，并监控重复活动。Chimera拥有一个始终开启的图形历史记录，用户可以查看该历史记录以选择要转换为程序的命令。

几种系统提供了录制的替代方案。在Tourmaline中，用户向系统展示之前创建的样式。而在The Geometer’s Sketchpad中，用户通过进行几何构造来创建程序。

## 引导泛化过程

除了执行演示外，用户还与PBD系统通信以引导泛化过程。在没有推理功能的系统中，用户显式指定所有泛化。其他系统试图推断用户的意图，用户提供信息以指导推理过程。虽然用户无疑是关于用户意图的绝佳信息来源，但人机交互必须谨慎处理。直接查询可能会令人反感，而且，以用户能够理解的方式提出问题可能很困难。本书中的系统提供了多种与用户交互以创建和验证推理的方法。推理通常用于两种抽象：为对象创建数据描述，以及添加循环和条件语句等程序结构。

## 数据描述

每当用户在演示中选择一个对象时，PBD系统必须确定选择该特定对象的原因，以便在将来（在不同的上下文中）调用程序时，能够选择适当的对象。一个*数据描述*指定了如何选择适当的对象。描述可能是“上一步创建的矩形”、“当前文档中的第一个单词”，或“一个名为*发送*的按钮”。SmallStar要求用户从预定义替代方案的描述表中显式选择一个数据描述。Chimera的MatchTool 2采用类似方法，用户通过从列表中选择来指定搜索属性。AIDE提供了一个搜索对话框，在指定数据描述时为用户提供了相当大的灵活性。Chimera的按示例宏功能会推断几种可能的数据描述，并使用启发式方法选择最可能的解释，但用户可以查看描述并选择另一个。Peridot和Metamouse也会选择单一解释，但在应用前会用英语向用户询问。Eager选择单一解释，并通过在屏幕上高亮显示对象向用户展示它。Lanter [Lerner 89]选择单一解释并在不询问的情况下执行它，但随后会观察用户是否撤销该操作。

Tinker提供了一个有趣的替代方案：它向用户展示一个对象列表，该列表将对象名称与其对应的数据描述配对。用户可以按名称选择对象，同时查看Tinker将用来替代该对象的相应数据描述。

### 程序结构

本书中的系统提供了多种交互技术，用于向通过演示创建的程序添加循环和条件语句。Pygmalion有用于循环和分支的特殊命令。在SmallStar中，用户手动将循环和分支插入先前录制的程序中。预测计算器、Peridot、Metamouse、Eager、Turvy和AIDE都使用推理来自动检测对循环或条件语句的需求。它们在要求用户验证这些推理的方式上有所不同。

### 反馈

PBD系统的另一个用户界面问题是如何向用户传达对系统正在做什么以及为什么这样做的理解，以及对系统能做什么和不能做什么的理解。适当的反馈使用户能够监控系统的行为，并形成关于其运行方式的合理模型。例如，Mondrian通过合成语音向用户告知其推理。Peridot和Metamouse会就每个推理向用户询问，并要求是/否的回答。Eager界面反映了底层系统的功能，即除非Eager能够完全自动化当前任务，否则Eager图标不会出现。Metamouse显示黑色图钉以显示它猜测是重要的交点。

除了让用户更了解推理过程外，PBD系统还可以通过允许用户开启或关闭推理、指定是否希望被询问以确认推理，以及指定在系统进行推理之前希望系统有多大的把握，来给用户一些控制权。Garnet为用户提供了其中一些选项。关于反馈的进一步讨论可见第26章。

前面的讨论集中在通过演示创建程序期间的人机交互。我们现在将注意力转向与PBD系统交互的其他阶段：调用、执行、查看、修改和调试程序。

## 调用程序

用户通常希望通过从菜单中选择程序或将其附加到按钮来调用程序。Pygmalion允许用户创建新图标，Mondrian允许用户在程序的命令调色板中创建新的“多米诺骨牌”。Rehearsal World通过允许用户将程序附加到对象的更改操作、按钮操作或重复操作，提供了多种调用选项。

某些类型的自动化只有在特定情况发生时自动调用其程序时才有效。维护图形约束的系统，例如Peridot、Chimera的基于约束的查找和替换、Chimera的基于多个快照的约束、The Geometer’s Sketchpad和Garnet的Lapidary，在自动调用方面尤其有效。每当修改受约束的对象时，就会调用约束以维护关系。例如，在“组织结构图”绘图中保持一条线附加到一个框上的程序，需要在框移动时自动调用。

第21章“PBD调用技术”和第27章“即时编程”对调用进行了进一步讨论。

## 控制程序执行

PBD系统的成功很大程度上取决于用户对程序执行的控制程度。一些系统，如SmallStar，允许用户逐步执行程序。为了适应不完全统一的任务，PBD系统可能允许“用户操作”——系统将控制权转移给用户的步骤，以便用户可以手动执行一些操作。当Pygmalion、Tinker、预测计算器和Metamouse不知道该做什么时，它们都会停止并将控制权转移给用户。

如果用户能够撤销错误操作，他们也能获得对执行的控制权。Chimera和AIDE具有无限撤销功能。Eager提供保存其将要修改的任何文档的副本。

## 查看程序

用户需要能够查看其程序的原因有很多：验证创建的程序确实是他们想要的，稍后回顾以记住程序的功能，以及编辑程序以修复问题或添加其他功能。迄今为止，PBD系统在向用户展示程序的能力方面一直相当薄弱。Pygmalion将程序呈现为电影，Rehearsal World使用Smalltalk，SmallStar使用包含图标的脚本语言，Eager使用预期。Chimera提供了一个图形历史记录，以用户能够识别的形式呈现操作。第15章和第19章描述了这种图形历史记录机制。图形历史记录的一个局限性是，该表示可能不足以表达泛化：它不指定与对象关联的数据描述，并且可能不指定控制流。第20章中描述的PURSUIT系统解决了其中许多问题。

## 修改和调试程序

自定义程序在任务不断变化且特殊情况经常出现的情况下特别有用，例如办公流程。为了有效满足这一需求，PBD系统应使用户不仅能够通过演示创建程序，还能够通过演示修改程序。这可能导致一种非常自然且有效的程序创建风格，即用户演示一个处理简单需求的基本程序，然后随着程序用途的扩展和变化，逐步增加覆盖范围和复杂性。Chimera的基于多个快照的约束功能允许用户通过拍摄额外快照来添加新配置。Pygmalion、Tinker、预测计算器、Metamouse和TELS都提供某种形式的交互式开发。这方便地将调试与程序修改集成在一起。The Geometer’s Sketchpad展示了一种新颖的



调试视角：程序通过将对象拖入不同配置来调试，以测试其在不同“输入”下的行为。

通过演示修改程序的一个困难在于，程序中后续步骤可能不再有效。Pygmalion 通过允许修改程序来应对这一问题，但随后要求修改分支的其余部分重新演示。相比之下，SmallStar 和 Chimera 的宏允许任何修改，且不检查有效性。

类似 Peridot 和 Tourmaline 的系统通过查看图形或文本对象来推断程序，用户可以通过编辑屏幕上的图形或文本对象来修改程序。这允许在不需要脚本可视化表示的情况下修改程序。

## 推断

任何 PBD 系统的核心都是将特定演示转换为捕获用户行为中隐含意图的通用程序。某些系统——Pygmalion、Tinker、Rehearsal World、SmallStar 和 Triggers——不会推断用户的意图；它们要求用户显式指定适当的抽象。在 Pygmalion 中，用户必须提前规划，并在程序未来使用中将有替代路径的任何点引入条件分支。在 SmallStar 中，用户从备选列表中为对象选择适当的数据描述。

要求显式抽象的替代方案是推断用户的意图。推理引擎执行泛化所涉及的实际计算，知识库包含推理引擎在其计算中使用的信息。

## 推理引擎

第一部分的每个章节都详细描述了其推理过程。这里我们将简要总结所使用的几种方法。

Peridot 的推理引擎检查其条件-动作规则知识库。如果条件适用于当前上下文，系统会询问用户是否应应用该规则。如果是，则应用规则的动作部分，向过程添加图形约束。例如，“水平居中”规则具有一个约束，用于检查新构造的矩形是否位于另一个矩形内，以及每一边的边距是否大致相同。规则的动作部分建立一个约束，使内部矩形的边始终位于距包围矩形边的固定距离处。

预测计算器会保存输入到计算器的所有 k-标记序列的历史记录（k 是一个固定整数——在第 3 章描述的实验中，k = 4）。每当用户输入三个与先前记录的序列匹配的标记时，预测计算器会预测第四个。任何数字序列都被视为一个标记，代表一个数字，任何两个数字都可以被视为匹配，因为它们可能代表过程的输入。例如，如果用户输入“7 X 12.4 + 9.6 =”，系统将记录四标记序列“7 X 12.4 +”、“X 12.4 + 9.6”和“12.4 + 9.6 =”。如果用户后来输入“106 x 12.4”，预测计算器将把此序列与“7 X 12.4 +”匹配，并预测“ + ”。

Metamouse 单独分析用户的每个绘图操作，检查操作前后的绘图状态。假设所有操作的目标都是移动鼠标光标（以及任何附加到其上的对象），使对象以某种方式相互接触；例如，用户可能拖动一条线以接触盒子的两个顶角。Metamouse 将目标表示为所需接触的列表。它从单个示例进行泛化，因此根据规则选择接触，而不是在多个示例中查找相同接触的重复出现。规则根据精度和因果关系对接触进行排名，系统猜测排名最高的接触是预期目标。基于更精确的配合不太可能由偶然引起的理论，它给更精确的接触更高的分数。例如，由于点对点接触的自由度少于点对线接触，因此点对点接触排名更高。考虑的另一个因素是操作是否导致了接触的发生。由操作导致的接触得分高于那些无论如何都成立的接触。Metamouse 还记录历史记录，并在操作看起来具有相同目标时匹配操作。这使它能够预测循环，或（当操作不匹配时）丢弃错误推断的循环。当无法实现操作目标时，它会形成分支（和循环退出），默认采用用户演示的替代操作。

Eager 的推理引擎确定两个或多个命令是否符合规律模式。它首先检查所有命令是否具有相同的动词（例如“Cut Button”）。然后，对于命令的每个参数，它查询开发者的知识库，以了解该参数的哪些属性可用于模式。例如，Cut Button 命令的参数是一个按钮，HyperCard 知识库指出按钮的名称、编号或 ID 可用于模式。因此，如果用户剪切名为“A”的按钮，后来又剪切名为“B”的按钮，Eager 可以匹配这两个 Cut Button 命令，因为它们的名称符合模式“A, B, C, ...”。

## 推断数据描述

数据描述是用于引用对象的抽象。当 PBD 系统试图为给定对象找到合适的描述时，其推理方案确定将考虑哪些其他对象进行比较，以及这些对象的哪些属性可在模式中采用。

## 复合描述符

假设用户想要选择“所有新英格兰地区的小订单客户”。为了推断这一概念，PBD 系统可能需要识别数据描述“所有高度小于 15 像素的红色矩形”。描述此类能力的一种常见于机器学习文献的方法是，指定推理引擎是否能够推断特征的合取，甚至合取的析取（参见术语表中的“析取范式”）。在此例中，数据描述是一个合取：“类型 = 矩形 且 颜色 = 红色 且 高度 ≤ 15 的对象”。选择“所有东海岸地区的小订单客户”可能需要选择“所有高度小于 15 像素的红色、橙色或棕色矩形”，这可以描述为合取的析取。

## 推断程序构造

传统编程语言具有用于指定循环、条件语句和过程参数的特殊构造。PBD 系统需要具有相应的技术以实现可比的效果。

## 迭代

迭代构造可分为集合迭代、带计数器的迭代和直到满足条件的迭代。SmallStar、Peridot 和 Metamouse 支持集合迭代。Eager 可以推断集合迭代、带计数器的迭代以及某些“重复直到”迭代。

## 条件分支

条件语句允许程序在不同情况下执行不同的代码。传统上，通过演示来指定条件语句一直很困难，因为演示程序中每个完整路径可能很费力。Pygmalion、Tinker 和 Metamouse 通过允许用户推迟记录条件语句的“else”部分，直到该情况在程序使用过程中出现，来解决此问题。

在 Pygmalion 中，用户必须预见条件语句将在哪里出现，并在演示的该点显式指定 if-then-else 运算符。Tinker 在新演示的操作与程序中的操作不同时自动检测到条件语句的需求，然后要求用户指定一个用于区分新分支的谓词。Metamouse 在无法满足约束时检测到条件语句的需求。例如，假设 Metamouse 预测用户将拖动一条线，使其端点接触盒子的两个对角，但没有合适大小的盒子。Metamouse 会告诉用户找不到盒子，并要求新操作。然后它形成一个条件语句，先尝试查找盒子，但如果失败则执行新操作。

### 参数

当记录的过程在新上下文中被调用时，必须为程序中的各种对象建立绑定。在 Peridot 中，用户以与传统编程语言相同的方式指定过程的参数。在 Chimera 的按示例宏系统中，可以通过在其任何图形历史记录面板中选择对象的出现并为其命名来指定参数。然后，参数会在宏窗口开头的单独面板中显示。在 Mondrian 和 AIDE 中，演示开始前选择的对象构成演示的参数，选择顺序具有重要意义。

### 多个示例和负示例

某些系统（如 Chimera 的按示例宏）基于单个示例进行推断。其他系统（如 Eager 和 AIDE）则在多个示例之间进行泛化。虽然负示例在机器学习中非常有用，但对于演示来说却很棘手。例如，很难演示某个对象被选中是因为它不是红色。TELS 和 Eager 以非常有限的方式使用负示例：这些系统会做出预测，如果用户拒绝预测，则将该预测视为负示例。Turvy 说明了利用负示例的更广泛潜力：它允许未经请求的自然语言输入伴随演示，因此用户可以声明，例如，某个对象被选中是因为它不是红色。





## 保真条件

用户演示是PBD系统的一种指导形式，正如对人类学生的指导一样，既有好的示例也有不好的示例。良好的指导遵循某些“适宜性条件”[van Lehn 83]。这些是诸如“展示所有工作”等标准，如果学生要从演示中有效学习，演示应当满足这些标准。用户演示常常违反这些条件，这给推理带来了额外的困难。

### 展示所有工作

有时用户不会执行某个操作，因为当前示例碰巧已经处于所需状态。例如，一个使文本加粗和斜体的程序的演示，如果当前选中内容碰巧已经是加粗的，可能只包含“设为斜体”命令。这样的演示违反了“展示所有工作”规则，使得PBD系统难以确定生成的程序应当包含“设为加粗”命令。

### 保持一致

用户在执行任务步骤的顺序上有时会不一致，如果顺序不影响任务的执行。尽管如此，这种不一致性对推理系统来说是一个额外的挑战。此外，在存在多个可实现相同结果的命令的情况下，用户可能在不同的演示中使用不同的命令。Eager能够匹配不同的导航命令序列（即在卡片之间移动的命令），这些序列能达到相同的效果。值得注意的是，非基于痕迹的系统（如Tourmaline）完全避免了这些一致性问题。

### 正确性

用户在演示过程中有时会犯错误。大多数当前系统要求用户完美地执行演示，尽管非基于痕迹的系统在错误被更正的情况下不受错误影响。可能的补救措施包括像Chimera中的撤销命令、检测并删除错误-修正组合（参见[Lerner 89]），以及允许用户稍后从记录的演示中编辑掉错误，如Chimera的图形历史记录所示。一些机器学习算法可以接受带噪声的数据，但它们通常需要大量演示作为输入。

### 无多余活动

用户有时会执行不正确但不直接有助于任务目标的操作。例如，用户在做出适当选择之前可能会做出多余的选择，并应用-

## 利用知识消除歧义

当推理引擎进行泛化时，它通常会产生几种有效的解释，然后选择最合适的一种。解释和选择的质量取决于可应用于推理过程的知识。例如，当用户在Mondrian中构建拱门的最后一个柱子时（参见第16章），系统可能拥有关于矩形的其他属性、它相交的对象以及附近对象的信息。它可能知道：

- Rect-42（最后一个柱子）宽40像素，高120像素。
- Rect-40（第一个柱子）在Rect-42的“附近”且位于其左侧，宽40像素，高120像素，并且
- Rect-39（包围的正方形）包含Rect-42，宽120像素，高120像素。

基于这些信息，推理引擎可能会为最后一个柱子的宽度生成大量有效的描述，例如：

- "40像素",
- "其高度的1/3",
- "Rect-39宽度的1/3",
- "Rect-40的宽度",
- "倒数第二个命令中创建的对象的宽度", 和
- "Rect-40高度的1/3"。

用于指导选择最合适推理的启发式方法可能包括：

- "寻找同一对象不同部分之间的关系",
- "寻找不同对象相同部分之间的关系",
- "1/1、1/2、1/4、1/3等关系比其他关系更重要",
- "对象内部的关系比对象之间的关系更重要" 和
- "比例关系规则比对象内部关系规则更重要"。

![](img/51caaf34f55bf35295cd6b52b928f8ff_500_0.png)

这些启发式方法可用于消除歧义，并选择“Rect-42的宽度是其高度的1/3”作为最可能的推理。

## 信息类型

有几种类型的信息可以帮助推理引擎创建和选择对用户操作的解释。虽然我们只考虑用于程序创建和修改的推理（即关于数据描述和程序结构的推理），但值得注意的是，PBD系统也可以使用演示技术来推断调用。

- **关于用户操作的信息** PBD系统的主要信息来源是用户的演示。通常，每当用户执行一个操作时，该操作的描述就会被记录在历史记录列表中。该描述可以是脚本语言或内部数据表示。大多数PBD系统使用对应用程序具有语义意义的高级信息。例如：对于图形编辑器，"Create rectangle Rect-42 with upper-left: (440,30), lower-right: (480,150)"；对于文本编辑器，"Copy words 2 through 3 of line 1"。预测计算器接收低级信息：它处理按键而不是算术命令。因此，它不记录"(Add 4 1)"，而是记录"4"、"+"和"1"。Triggers的独特之处在于它使用极低级的信息——即屏幕上的位。Tourmaline处理高级信息，但它不记录用户命令，而是检查已格式化文本的最终状态。

- **关于对象属性的信息** 对用户操作的任何单一描述都必然暗示了一种特定的解释方式。由于推理涉及寻找替代解释，因此PBD系统需要能够访问有关操作及其涉及对象属性的其他信息。例如，矩形的属性值可以是“宽度：40，高度：120，颜色：绿色”，而文本选择的属性值可以是“文本：‘明天开会’，字体：Helvetica”。

- **关于上下文的信息** 除了关于操作本身的信息外，获取有关操作发生上下文的信息也很有用。上下文包括诸如环境的全局状态（例如“当前涂色颜色：红色”，“当前工具：橡皮擦”）以及与操作涉及对象“附近”的对象有关的信息（例如“选择前的文本：主题：”，“与当前对象相交的对象：Rect-39”）。PBD系统在尝试解释特定对象或事件时，所考虑的上下文信息的数量和种类各不相同。为了查找对象之间的关系，PBD系统可能会将当前命令的参数与该命令先前出现时的相应参数、先前命令中的所有对象或当前环境中附近的对象进行比较。从理论上讲，操作前后的整个环境状态都可以作为解释操作的相关上下文进行记录，但这通常不切实际。Eager允许应用程序开发人员指定在查找给定对象的模式时应使用什么上下文。Chimera使用“撤销”和“重做”来重新创建每个命令最初演示时存在的应用程序状态，从而在泛化过程中检查完整的上下文。

- 关于应用领域的信息 有关给定应用领域中典型活动的信息可以非常有助于指导泛化。例如，Peridot有一条规则，用于识别“一个矩形嵌套在另一个矩形内部，四周边距相同，除了顶部。” 这条规则对于通用图形编辑应用程序来说可能很奇怪，但由于Peridot的应用领域是用户界面的创建，该规则非常合适：窗口和菜单通常在顶部有额外空间以容纳标题。相比之下，第3章中的预测计算器几乎没有关于计算器序列的领域特定知识，因此它会学习诸如“1 1 + 1 1 + +”之类的无意义序列。

- 关于世界的常识知识 推断意图的很大一部分困难在于，用户可以将文本解释为自然语言，将图形解释为图片。世界常识知识，例如“星期一、星期二……是一周中的日子”，或“Jean Miller是某人的姓名”，可以帮助系统检测模式。

- 关于用户的信息 类似于关于应用领域的信息，关于用户的信息允许PBD系统定制其解释。例如，邮件系统可以从知道“此用户认为来自Jean Miller的消息是高优先级”，或“此用户始终将来自Jean Miller的消息归档到Miller文件夹”中受益。虽然这是当前PBD系统产生的那种信息——也就是说，它们可以创建将来自Jean Miller的消息标记为高优先级的程序，或



它将自动将 Jean Miller 的消息归档到 Miller 文件夹中——当前系统都没有将此类信息添加到其自身知识库中，以便在后续推理中使用。

- **推理知识** 所有推理系统都有某种规则，用于确定如何检测模式以及检测哪些模式。大多数系统还具有对不同模式的相对重要性进行评级的规则。规则不必以声明方式指定；它们可能隐含在实现推理引擎的程序中。

Eager 具有可扩展的声明式知识库，包含数据类型及其模式匹配谓词。例如，整数数据类型目前具有用于检测等式、增量或减量 1、线性模式以及固定误差内的线性模式的谓词。但是，Eager 检测集合迭代的能力隐含在过程式代码中。为其他类型的控制流添加识别器将需要修改程序。

Metamouse 具有用于比较不同类型交叉点重要性的启发式规则，Chimera 具有用于评估命令可能泛化可能性的启发式规则，Mondrian 具有用于对对象之间关系的重要性进行排序的启发式规则。Peridot 具有声明式规则，用于指定对象之间可能的图形约束、何时推断循环和条件语句、某个项目是常量还是变量，以及界面应如何响应鼠标。在 Peridot 中，规则顺序是硬编码且由启发式规则确定的。

## 信息来源

不仅存在多种类型的信息，而且还有多种信息来源：PBD 系统的开发者、应用程序的开发者、领域专家、最终用户和应用程序本身。AIDE 系统提供了一个框架，以便应用程序开发者可以指定有关其应用程序的信息，并且它提供了一个搜索对话框，以便最终用户可以指定数据描述。

当信息来自用户时，我们将关注用户交互。例如，Turvy 接受未经请求的建议，Chimera 从用户的构造线（用于吸附拖动）中隐式获取信息，Peridot 使用英语查询来请求确认。

## 可生成的程序

衡量 PBD 系统能力的一个有用指标是它能生成的程序类别。也可以指定系统中可用的哪些程序结构。这些包括变量（局部和全局）、参数（必需、可选、可变长度和带默认值）、返回值、类型化对象、运算符（布尔、数值和字符串）、条件语句和循环。例如，Pygmalion、Tinker 和 The Geometer's Sketchpad 可以生成递归程序。Pygmalion、Tinker、Rehearsal World、Peridot、Chimera、The Geometer's Sketchpad、Mondrian 和 AIDE 可以创建参数化过程。第 I 部分每章末尾的摘要表列出了每个系统的功能和程序结构。

由于我们最终有兴趣开发帮助最终用户的系统，因此对系统“可生成程序”的任何衡量都需要了解用户是否能够有效地演示这些程序，以及用户是否确实想要创建此类程序。希望，附录 B 中的测试套件将发展成一个涵盖广泛的现实世界任务集，最终用户希望通过编程演示来自动化这些任务。

## 描绘 PBD 的未来

PBD 系统一直是引人入胜的论文、有趣的视频和惊人实验的主题。观看计算机格式化复杂表格或整理一堆邮件消息——而无需用户编写一行代码——令人印象深刻！但是，PBD 尚未完全准备好面对广大的真实用户世界，反思原因是值得的。PBD 的两种类型——推理型和非推理型——具有互补的能力和局限性。最终用户很容易将指令输入推理系统，但他们对输出行为的控制有限。因此，推理系统被贴上不可靠的标签，它们让用户免受单调工作的潜力，被其做错事的潜力所抵消。另一方面，非推理型系统将泛化的负担放在用户身上。指导这些系统需要更多的知识、规划和努力。用户拥有更多控制权，但很容易在创建程序的过程中陷入困境。

我们期待在不久的将来看到实用的编程演示系统——这些系统在易用性和功能性之间取得了精心的平衡，并成功地将编程能力带给最终用户。

## 摘要表

第 I 部分每章末尾可以找到的摘要表基于本章中提出的描述。下一页列出了摘要表中使用的所有类别。为了节省空间，如果单个系统对某个领域没有特定评论，则会省略标题。

## 系统摘要

| 项目 | 内容 |
|------|------|
| 用途和用户 | 应用领域：<br>领域内的任务：<br>预期用户： |
| 用户交互 | 用户如何创建、执行和修改程序？<br>关于功能和推理的反馈： |
| 推理 | 推理：<br>示例类型：<br>程序结构： |
| 知识 | 信息的类型和来源： |
| 实现 | 机器、语言、大小： |
| 显著特征 | |

## 演示式界面：超越直接操作的一步

Brad A. Myers

### 引言

本书的大多数章节讨论的是通过概括用户执行操作的记录来创建程序的系统。事实上，本书的副标题是“编程演示”。但是，有许多有趣的系统是基于示例工作的，但不支持完全的“编程”。此外，许多系统不是基于用户操作的记录。我使用“演示式界面”这一术语来涵盖所有使用示例的系统，无论它们是否可以被归类为可编程的。因此，演示式界面包括演示式编程、编程示例、可教界面等（参见附录 C）。本章定义并概述了演示式界面。

在他的经典 1983 年文章中，Ben Shneiderman 引入了“直接操作”界面的概念，其中屏幕上的对象可以使用鼠标和键盘进行指向和操作 [Shneiderman 83]。这一概念在其他文章中得到了进一步研究 [Hutchins 86]。随着 1984 年 Apple Macintosh 的问世，这种界面风格变得更加流行，并且现在已被广泛接受。然而，传统直接操作界面存在一些公认的局限性。例如，在 Unix 中，用户编写参数化宏（“shell 脚本”）来执行常见和重复性任务是很常见的，但目前在 Macintosh Finder 和其他“可视化 shell”中执行此操作的实用程序相当有限。直接操作界面也不提供方便的机制来表达抽象和泛化，例如“所有类型 y 的对象”或“如果磁盘几乎已满，则执行命令 z”。因此，直接操作界面的有经验用户发现，常见的复杂高级任务执行起来比应该的难度更大。

演示式界面允许用户对具体示例对象执行操作（通常通过直接操作），同时构建抽象程序。这可以允许用户创建参数化过程和对象，而无需用户学习编程语言。使用“演示式”一词是因为用户正在使用示例值演示所需结果。

例如，假设用户想要从目录中删除所有“.ps”文件。如果用户将名为“xyz.ps”的文件拖到垃圾桶，然后又将名为“abcd.ps”的文件拖到垃圾桶，演示式系统可能会注意到类似的操作执行了两次，并弹出一个窗口询问系统是否应该继续删除其余以“.ps”结尾的文件。

除了提供编程功能外，演示式界面还可以使直接操作界面更易于使用。例如，如果系统根据先前的操作猜测用户即将执行的操作，用户可能不必执行该操作。

### 定义

本节包含与本章相关的几个定义。其他术语在附录 C 中定义。演示式界面之间存在显著差异。对系统进行分类的一种方法是根据它们是否进行猜测，以及是否支持完全编程。

演示在用户界面中有两种用法。一些演示式界面使用推理，其中系统猜测 gen-


使用启发式方法从示例中进行泛化。其他系统不会尝试推断泛化，因此要求用户明确告诉系统应对示例的哪些属性进行泛化。区分推理系统和非推理系统的一种方法是：推测性系统即使在用户没有犯错的情况下也可能提出错误的操作，而非推理系统在用户正确的情况下总会执行正确的操作（当然，假设软件中没有bug）。

使用推理属于智能界面的一般范畴。这指的是任何具有某种“智能”或AI组件的用户界面。这包括带有推理的演示式界面，但也包括其他界面，例如使用自然语言的界面。

一些演示式界面不提供完整的编程功能。程序通常定义为由计算机执行的一系列指令，因此任何执行用户操作的系统都可以被视为可编程的。但是，为了本文的目的，有必要描述系统的可编程程度。因此，术语“可编程”将用于包括处理变量、条件和迭代能力的系统。请注意，仅将界面用于输入或定义程序是不够的，因为这将包括所有文本编辑器。界面本身必须是可编程的。

提供编程功能的演示式界面称为基于示例的编程系统 [Myers 90a]。同时提供编程和推理功能的界面称为编程-by-示例系统，属于“自动编程”主题。然而，编程-with-示例系统要求程序员指定程序的所有内容（不涉及推理），但程序员可以在特定示例上开发程序。系统正常执行程序员的命令，但会将其记住以供以后重用。基于示例的编程可以与常规测试和调试区分开来，因为示例在代码开发过程中使用，而不仅仅是在代码完成后使用。（请注意，本书的其他作者将编程-by-示例定义为包括所有基于示例的编程系统，甚至所有演示式界面，如附录C中所述。）

图 1. 界面分类法。斜体所示的系统在本书的其他章节中介绍。

### 非演示式

| | 非智能 | 智能 |
|---|---|---|
| 不可编程 | • 常规直接操作界面 | • 自然语言界面 |
| 可编程 | • Unix Shell | • 程序员助手 |

### 演示式

| | 非智能 | 智能 |
|---|---|---|
| 不可编程 | • Emacs<br>• 工业机器人<br>• 宏制作工具<br>• Mondrian | • MacDraw<br>• Microsoft Word<br>• Scribe<br>• 基于示例的编辑<br>• NOTECH<br>• 预测计算器<br>• Tourmaline |
| 可编程 | • Pygmalion<br>• Rehearsal World<br>• Tinker<br>• SmallStar<br>• Tango<br>• Chimera<br>• Finzer's Sketchpad<br>• Triggers | • THESYS<br>• AUTOPROGRAMMER<br>• Peridot<br>• MetaMouse<br>• Eager<br>• Garnet<br>• KATIE<br>• AIDE<br>• PURSUIT |

## 演示式界面的动机

当然，这些区分更像是连续体而非二分法，不同的人可以争论各种系统是否智能或可编程，但我认为这些是审视系统的有用标准。图 1 显示了我使用上述定义对若干系统进行分类的观点。

由于大多数演示式界面也是直接操作界面，它们共享该风格的所有优势。正如 Shneiderman [Shneiderman 83] 所列，这些优势包括：

- 新手可以快速学习基本功能。
- 专家可以极快地完成各种任务。
- 有知识的间歇用户可以保留操作概念。
- 很少需要错误消息。
- 用户可以立即看到他们的行为是否有助于实现目标，如果不是，他们可以简单地改变活动方向。
- 用户体验到的焦虑较少，因为系统易于理解，且操作易于撤销。

此外，演示式界面可以：

- 允许以具体方式执行抽象操作。
- 在不需要任何特殊编程知识的情况下向用户提供编程功能，并且
- 比常规直接操作界面更易于使用且更高效。

这些额外优势将在以下章节中讨论。

## 以具体方式提供抽象

直接操作界面的主要特征之一是“感兴趣对象的可见性” [Shneiderman 83]，这意味着要操作的对象可以在屏幕上看到。但是，当用户试图执行的操作是一种抽象时，可能没有可显示的对象。例如，不可能让用户绘制一个通用的、抽象的菜单应该是什么样子。但是，在演示式界面中，可以使用少量示例对象来表示抽象，然后用户可以直接操作这些示例。对于菜单，用户可以对一组示例字符串进行操作，尽管生成的菜单将适用于 *any* 任意字符串集。因此，演示式界面可以通过提供可转换为抽象的可见对象来扩展直接操作的范围。

在某些情况下，抽象可以提供给用户，但大多数人处理具体示例的能力远强于处理抽象概念。与在抽象层面执行相同操作相比，在示例上解决问题时犯错更少 [Smith 81]。因此，演示式界面可能比要求用户进行抽象思考的界面更容易学习和理解。

## 编程功能

绝大多数使用计算机的人都不知道如何编写常规计算机程序。随着计算机使用量的增加，这一情况将更加普遍。但是，提供可编程性对于支持最终用户定制非常重要。供应商提供的软件很少能完全满足客户的要求，因此提供允许典型用户更改软件的功能非常可取。电子表格是一个产品在*确实*提供可编程性时可以有多成功的示例。用户为电子表格编写公式和宏，这是一种编程形式。不幸的是，对于其他类型的应用程序，目前没有自然的方式来提供编程功能。这对于直接操作应用程序尤其适用，例如绘图、CAD/CAM 和图标程序，在这些程序中，编程的唯一方法是转到常规文本语言，这要求用户学习新的和不同的技能。

演示式技术可以用于提供这些编程功能，而无需要求用户学习编程语言。使用演示式界面时，用户在系统的正常界面中操作，但除了执行通常功能外，操作还可以创建更通用的程序或模板。变量、循环、条件和其他编程功能可以由用户显式添加到生成的脚本中，也可以由系统使用推理自动添加。结果可以在多个上下文中使用。该技术已在本书描述的许多系统中成功演示。

用户会发现以这种方式创建过程比学习编程语言和编写程序更容易。众所周知，对大多数人来说，学习编程非常困难。即使是编程的基本概念，例如将要解决的问题表示为一系列步骤，也可能难以学习。但是，演示式编程克服了这些困难，因为用户交互式地创建具体问题的解决方案，而不是离线进行抽象工作。通常，使用演示式系统时，用户在其熟悉的用户界面中操作，无需学习语言语法。

## 易用性

演示式界面甚至比常规直接操作界面更易于使用。一些文本编辑器（如 Emacs）和大多数电子表格系统允许用户记录一系列命令并稍后重播。用户正在通过示例创建“宏”，因为在创建宏时，操作是在示例数据上执行的。这长期以来一直被认为是用户创建程序的一种非常有用且有效的机制，这些程序可以显著减少用户需要完成的工作量。

一些系统向此宏机制添加了推理功能，因此系统会尝试猜测宏的参数化、循环适用的位置，甚至宏可能有用的时机。这在有限领域（例如创建图形和动画）中已取得成功。

除了帮助用户避免重复操作外，演示式技术还可以用于推断对象的语义高级属性。大多数直接操作系统为用户提供少量简单直接的操作，从中可以构建所需的高级效果。但是，如果系统能够在执行复合操作时推断用户的高级意图，则可以避免用户执行多个步骤。例如，绘图软件包允许用户更改单个对象或对象组的位置和大小。但是，很少有工具可以帮助实现更高级别的效果，例如使对象均匀分布。演示式系统可能会观察用户移动前几个对象的过程，并自动推断此高级属性。

语义属性推理的另一个示例是确定应应用于对象的适当“约束”。约束是



系统维护的对象之间的关系。例如，如果一个架构系统可以推断正在放置的窗户位于建筑物的第二层，那么它可以自动确保它们保持在该层的地板和天花板之间，即使该层被编辑到不同的位置。

在大多数情况下，可以为用户提供一个命令，该命令执行系统从演示中推断出的相同操作。但是，提供推断而不是额外命令的优势在于：

- 它将显著减少命令的数量，从而使系统更易于使用和学习。
- 用户可能不具备足够的编程技术知识来适当组合命令。
- 用户可能不知道正确的高级语义属性（例如“make-evenly-spaced-horizontally”）来获得所需结果，而系统可能能够从示例中判断哪个是合适的。
- 演示式系统可以设置为始终尝试确定高级关系，但使用命令时，用户可能会忘记应用适当的命令。

当然，演示式风格也有缺点。其中一些可能通过未来的研究得到解决，但其他一些似乎是该技术的根本问题。

很明显，演示式界面有时会更难使用，因为用户可能确切地知道所需关系的名称，因此从菜单中选择它可能比通过示例演示更容易。例如，要演示当发生操作时值应该切换，您需要演示两次行为：一次是最初开启时，另一次是最初关闭时。否则，切换情况无法与始终开启或始终关闭区分开来。这可能比从菜单中的“toggle”、“set”和“clear”中选择更耗时。显然，必须小心只在适当的时候使用演示式技术，或允许用户以多种方式提供相同的命令。

如前所述，一些演示式系统试图从示例中推断概括。例如，一些系统试图猜测何时再次执行先前的操作。这可能导致系统对用户来说不够可预测。此外，任何猜测的系统有时都会出错。除了执行错误的操作之外，错误的猜测还会引起许多其他问题。首先，系统必须向用户提供关于其正在做什么的适当反馈，以便用户可以发现何时出错。这种反馈可能会侵入性并减慢正常操作。（演示式界面中的反馈将在下文详细讨论。）其次，用户必须有一种机制来中止或撤销不正确的推断。这会使界面实现起来困难得多。第三，用户可能对偶尔会做错事的界面感到不舒服。即使他们的整体生产力更高，偶尔的错误也可能削弱他们使用系统的意愿（尽管，在某种程度上，适当的反馈可以帮助用户感觉他们知道系统在做什么并且他们控制着它）。最后，如果用户未检测到错误，系统将创建一个错误的过程。当然，研究表明，电子表格的用户生成过程通常包含错误 [Brown 87]。因此，电子表格用户必须测试和调试他们编写的过程。这并没有阻止典型的电子表格用户编写过程。同样的情况可能也适用于从示例生成的过程。

其他一些问题将在后面作为研究问题进行讨论。

鉴于演示式界面的许多问题源于启发式（或“智能”）的使用，显然会出现“为什么要费心？”的问题。答案是，当今的应用程序变得如此复杂，以至于用户不可能了解计算机运行的所有方面，因此也无法给出完整的规范。如果没有所需行为的完整规范，计算机就只能“猜测”正确答案。

许多读者反对将“猜测”一词应用于计算机。例如，在CHI’91会议的一个小组讨论上，Ben Shneiderman声称，由于计算机执行的是确定性算法，因此该术语不合适 [Myers 91c]。我使用该术语是针对使用启发式的系统，

## 为什么使用启发式？

因为在用户看来，系统正在猜测他们的意图。任何具有启发式的系统有时都会生成错误的结果。对用户来说，这将导致与传统界面截然不同的界面风格，在传统界面中计算机总是“正确的”。根据这个定义，大多数人工智能系统都会猜测，字符识别器等模式识别系统也是如此。

关于计算机是否应使用启发式算法（进行猜测），存在单独的争论。在同一小组讨论中，Ben Shneiderman认为：“如果计算机执行复杂的推断，那么用户将失去控制，可预测性可能会消失，不确定性的风险会增加。”然而，本书的这一章和其他章节表明，启发式可以为用户提供其他方式可能无法实现的重要功能，设计师不应害怕使用它们。对呈现给用户的反馈给予适当关注可以克服Shneiderman提到的问题。

## 调查

接下来的各节将使用图1的分类法对各种界面进行调查。在每个部分中，系统大致按时间顺序排列。当然，许多讨论的系统在本书的其他地方有更详细的介绍。

观看演示式系统运行的录像带，可能更容易理解演示式界面与传统直接操作界面之间的差异。本书中提到的许多系统的视频，包括SmallStar、Peridot、Metamouse、Tinker、Chimera和Eager，可作为SIGGRAPH视频评论获得（如需订购，请联系ACM SIGGRAPH，c/o First Priority，PO Box 576，Itasca，IL，60143，(800) 523-5503）。

## 非演示式

尽管本书主要关于演示式系统，但根据图1的分类法对少数非演示式系统进行表征以提供背景是有用的。

非演示式、不可编程或非智能的系统是传统的用户界面，包括不可编程的命令行和大多数直接操作系统。智能、非演示式、不可编程的界面包括AI研究人员开发的大多数系统，包括自然语言理解、智能帮助等。所有允许用户在界面中编程的传统系统都归类为可编程、非智能界面。这包括Unix Shell和Emacs中嵌入的编程语言（在某些版本中称为MockLisp）。一个可以被归类为智能、可编程且非演示式的系统是程序员助手 [Rich 88]，它使用AI来帮助用户创建程序。

## 演示式，不可编程，非智能

也许最简单的演示式界面是记录用户操作并允许稍后重播的系统。例如，一些工业机器人通过移动机器人的肢体进行所需动作来进行训练。机器人随后将重复这些动作 [Tanner 79] [MacDonald 87]。

保存用户输入的按键并稍后重播的系统也被归类为演示式、不可编程和非智能。最著名的例子是Emacs文本编辑器 [Stallman 87]。在这里，用户进入编程模式，以通常方式发出若干命令，然后退出编程模式。在创建宏的过程中，命令正常执行，因此用户只需学习三个新命令即可使用宏：Start-Recording、Stop-Recording和Execute Macro，因为其余命令是编辑时每天使用的命令。要重播宏，用户将光标移动到适当的新位置并发出Execute Macro命令。许多电子表格程序也具有记录用户按键的功能，以便在用户查看宏在示例数据上执行结果的同时构建宏。

像这样的简单转录也已用于Macintosh用户界面的鼠标程序中，例如来自Apple的MacroMaker。不幸的是，它在这里不如在文本编辑器或机器人中成功，因为转录程序与特定应用程序无关，因此只能保存原始鼠标和键盘事件。例如，转录将保存诸如“鼠标按钮在位置(23,456)按下”之类的信息。该位置上存在特定图标的事实可能不会被记录。如果在创建宏后窗口和图标移动，保存的位置可能不对应正确的对象，因此宏将无法正确工作。一些程序，例如来自Affinity MicroSystems的Tempo II和来自CE Software的QuickKeys，会制作稍高级别命令的转录，但一般来说，它nec-



要轻松掌握正在运行的应用程序的特定高级知识，以使转录变得有用 [Cohn 88]。David Kosbie 的系统（第 22 章）试图克服这些问题。

Mondrian（第 16 章）被归类为不可编程且非智能的，因为它目前不包含循环、条件语句或推理。

## 演示式、不可编程、智能

智能演示式系统试图猜测用户正在做的事情。然而，这些系统进行推理的量可能会有显著差异。

图 2. 在 MacDraw 中选择对象 (a) 并执行“复制”命令后，新对象会以标准偏移量放置在原始对象旁 (b)。如果随后移动新对象 (c)，并对其执行复制命令，那么后续对象将以与第二个对象相对于第一个对象相同的偏移量相对于第二个对象放置 (d)。这是从用户示例中推断所需位置的一个简单示例。

![](img/51caaf34f55bf35295cd6b52b928f8ff_518_0.png)

有许多流行系统以非常简单的方式使用推理（启发式）。例如，Macintosh 程序 Adobe Illustrator 和 Claris MacDraw 会记住在“复制”操作后用于图形对象的变换，并猜测用户希望对新对象应用相同的变换，因此它们会自动应用（参见图 2）。这种猜测可能是不正确的，新对象甚至可能出现在屏幕外（如果初始变换很大），但大多数时候此功能对用户很有用。

## III. 研究问题

### A. 最终用户环境的愿景

- 1. 信息集成
- 2. 可塑界面
  - a. 最终用户编程
    - i. 用户程序表单
    - ii. 新用户对象是一等公民对象
    - iii. 两个好处
    - iv. 共享用户创建的对象
  - b. 集成应用程序
  - c. 环境自定义
- 3. 共享界面 (CSCW)

### B. 新工具的愿景

### C. 界面开发环境的愿景

在 Microsoft Word 4.0 中，“重新编号”命令会查看选区中的第一个段落，并查看那里是否有某种形式的数字。如果是，它将使用该数字的格式来确定所有段落开头的数字应该是什么样子（参见图 3）。例如，如果段落以“3)”开头，它将猜测段落应使用后跟括号的数字进行编号。它还会猜测多级编号，因此如果示例中主段落使用罗马数字，缩进段落使用字母，它将适当地重新编号所有级别。然而，Microsoft Word 在某些情况下会猜错。例如，在图 3 中，Word 将小写罗马数字后的标点从括号更改为句号，这可能不是用户所想的。

图 3. 在 Macintosh 的 Microsoft Word 4.0 中使用重新编号命令之前和之后。对话框中的一个选项是按“示例”重新编号。系统将查看每个段落开头的编号，并使用该格式来猜测如何重新编号该缩进级别的段落。请注意在 (b) 中，它已解释了不同级别的示例编号格式，已将数字格式化为按顺序排列，并已为没有编号的段落添加了编号。然而，它将内部部分的括号更改为句号，这可能不是所期望的。（Word 版本 5.0 行为不同，保留括号。）

从示例中推断的另一个小用途是 Scribe 文本格式化程序中的日期格式 [Reid 85]。在指定日期打印方式时，用户可以为特定日期 1952 年 3 月 8 日提供“几乎任何表示法”的示例，Scribe 将把它转换为与当前日期一起使用。例如，指定当前日期打印方式时接受的格式如下：

```
@Style(Date="03/08/52")
@Style(Date="March 8, 1952")
@Style(Date="Saturday, 8th of March")
@Style(Date="8-Mar-52")
@Style(Date="the eighth of March, nineteen fifty-two")
```

商业产品中启发式的另一个用途是，当您在许多电子表格软件包中请求图表或图形时，系统会尝试根据数据的形式猜测哪种最合适。

在研究系统中，“按示例编辑”（EBE）[Nix 85] 使用演示式技术创建文本转换（即，将 *这个* 替换为 *那个*）。系统比较两个或多个编辑操作序列的输入和生成的输出示例，以推断什么是变量，什么是常量。通常只需两三个示例即可生成正确的程序，并且有启发式方法可以从单个示例生成程序。例如，系统可以从将 @i(O.K.) 编辑为 {\sl O.K.} 然后将 @i(Boston Post) 编辑为 {\sl Boston Post} 中推断出一个程序，以将所有 @i(<text>) 出现转换为 {\sl <text>}。然后可以在文档的其他部分运行生成的程序。然而，与 Emacs 宏不同，EBE 使用文本编辑的 *结果*；而不是所使用的特定编辑操作。这里的主要推理是区分变量和常量。

普林斯顿大学的 NOTECH 文本格式化程序允许用户以纯文本输入文档，无需格式命令，并试图从文档的间距和内容中推断适当的格式，以生成吸引人的激光打印机输出 [Lipton 90]。例如，单行被假定为标题，由制表符分隔的短文本组被假定为表格，包含 Pascal 或 C 语句的文本被格式化为代码。NOTECH 是 TeX 的预处理器，并使用一组规则来解析输入。

Witten 的预测计算器（第 3 章）被归类于此，因为它试图从示例输入中推断下一步，但它不支持循环或条件语句。

Tourmaline（第 14 章）允许用户通过示例创建文本格式宏。像 Microsoft Word 这样的格式化程序提供的“样式”只查看选区的第一个字符，因此不会捕获具有多种不同格式的复杂章节标题的格式信息。然而，Tourmaline 允许用户输入该标题，选择它，并从中创建样式。

## 演示式、可编程、不智能

所有可编程的演示式系统都称为“基于示例的编程”。当没有智能时，它们称为“带示例编程”系统。

用于通用编程的演示式技术的开创性系统是 Pygmalion（第 1 章），它支持使用图标进行编程。Pygmalion 于 1975 年开发，未使用推理。用户移动图标来向系统演示计算应如何执行。

在 Rehearsal World（第 4 章）中，用户通过在屏幕上放置对象，然后显示对象之间的依赖关系来编写程序。每个对象都附带代码，用户可以通过单击代码旁边的“眼”图标，然后显示应该发生什么来演示代码的行为。没有推理。

Tinker（第 2 章）允许用户首先选择一个具体示例，然后键入在该示例上立即执行的代码。对于条件语句，Tinker 要求用户在两个示例上演示代码：一个显示每个分支。Tinker 通过递归支持迭代，但它不试图从示例中推断程序：用户直接输入代码。

SmallStar（第 5 章）允许最终用户对 Star 办公工作站桌面的原型版本进行编程。（注意，尽管 Halbert 称 SmallStar



"按示例编程"（"Programming by Example"），由于系统不使用推理（启发式），我将其标记为 *使用* 示例进行编程。）桌面，有时称为“可视化外壳”（"Visual Shell"），是一种图标界面，支持文件创建、删除、移动、复制、打印、在目录（称为文件夹）中归档等。[Smith 81]。使用 SmallStar 进行编程时，用户进入程序模式，执行要记住的操作，然后退出程序模式。这些操作在系统的实际用户界面中执行，而用户已经熟悉该界面。会生成操作的文本表示，用户可以编辑该表示以区分常量和变量，并显式添加循环和条件等控制结构。

“程序可视化”（"program visualization"）系统允许用户使用图片查看计算机程序的执行情况 [Myers 90a]。许多系统允许用户通过演示来指定所需的图片。例如，Tango 系统 [Tasko 91] 允许用户绘制将出现在动画中的对象的示例图片，然后将对象的各种属性附加到相应的程序变量和操作上。

Chimera（第 12 章）被归类为不智能，因为主要编程部分（可编辑的图形历史记录）不使用推理。如果包含来自多个快照的推断约束，那么它将移动到“智能”列。

Finzer 的 SketchPad 系统（第 13 章）（不要与 1963 年 Sutherland 著名的同名系统混淆）被归类为可编程，因为它确实支持用于相关停止条件的递归和条件。Triggers（第 7 章）包含条件机制，并且可以设置为重复执行代码片段。

## 演示式、可编程、智能

根据我的定义，既可编程又智能的演示式系统称为“按示例编程”（"programming-by-example"）系统。该领域也常被归入“自动编程”（"automatic programming"）话题下，后者在 20 世纪 70 年代初是人工智能的热门话题。自动编程是指计算机使用智能（或启发式）从某种简单规范生成程序。该领域的综述见其他文献 [Biermann 76a]。

此类最早的系统之一是“可训练图灵机”（"Trainable Turing Machine"）（Biermann 72），用户在其中提供图灵机在计算过程中的输入、输出和头移动示例，系统会算法地创建自己的有限状态控制器来处理一类“相似”的计算。THESYS 是另一种自动编程系统，试图从多个输入及其生成的输出列表示例中推断程序 [Summers 77]。另一个类似的系统 [Shaw 75] 尝试从输入/输出对示例（例如 (A B C D) => (D C C C B B A A)）生成 Lisp 程序。很明显，这类系统不太可能生成正确的程序。一般来说，从输入/输出归纳复杂函数是不可行的 [Angluin 83]。

另一种方法以 Autoprogrammer [Biermann 76b] 为例，试图使用程序执行跟踪的示例来推断通用程序。用户提供在示例数据上对过程执行一遍或多遍的所有步骤。然后，系统试图确定循环和条件语句应放置的位置，以及哪些值应为常量、哪些应为变量。作者希望这能扩大可自动推断的程序类别，但对于通用编程来说并不十分成功，因为系统经常猜错，用户需要研究生成的程序以查看它们是否正确。

在高度受限的特定领域应用推理更为成功。例如，Peridot 系统（第 6 章）允许设计师使用图形编辑器创建菜单、滚动条和按钮等用户界面组件。菜单项和滚动条指示器位置等事物的示例值允许通过直接操作构建界面。Peridot 使用推理来猜测各种图形元素如何依赖于示例参数（例如，菜单边框应足够大以容纳所有字符串），猜测何时需要迭代（例如，在演示两个位置后放置菜单的其余项），以及猜测鼠标应如何控制界面（例如，移动滚动条中的指示器）。

Metamouse（第 7 章）也基于图形编辑器，但它会观察用户在 2D 点击拖拽绘图包中创建和编辑图片，并试图从操作中概括以创建通用图形过程。如果用户似乎正在重复执行相同的编辑，系统将自动执行其余操作。推理用于识别编辑操作中的几何约束，确定条件语句和循环的适当位置，并区分变量和常量。

Eager（第 9 章）是 HyperCard 环境中的一种“智能宏”（"smart macro"）工具。HyperCard 是一款 Macintosh 程序，允许用户构建自定义的直接操作应用程序。与 Metamouse 类似，Eager 在用户执行前两三次迭代后，会推断出一个迭代程序来完成任务。虽然它不显式处理条件语句，但确实将其用作迭代的停止条件，因此 Eager 被归类为可编程。Eager 的一项创新是其向用户提供反馈的技术，以说明系统如何概括了用户的操作。Eager 通过 *预期*（anticipation）提供反馈：当它识别出模式时，会推断用户的下一个操作是什么，并使用颜色高亮显示用户下次单击鼠标的位置（例如菜单项或屏幕上的按钮），或显示用户预期接下来要输入的文本。大多数其他系统（例如 Peridot 和 Metamouse）会用文本说明用户预期要做什么。如果用户执行了预期的操作，这证实了推断；如果用户执行了不同的操作，这为 Eager 提供了一个新示例，用于确定关于如何概括用户操作的更好推断。

Garnet（第 10 章）中的各种工具扩展了 Peridot 的思想，以允许演示用户界面的其他部分。

KATIE（第 22 章）和 AIDE（第 18 章）是用于将应用程序特定信息扩展到宏记录器的架构，以便宏更有意义。它们包含循环和条件语句的自动推理。PURSUIT（第 20 章）允许最终用户在可视化外壳（文件系统的用户界面，有时称为“桌面”或“查找器”）中创建程序。它使用图形漫画条形式表示程序（受 Chimera 启发），并对循环和条件语句应放置的位置进行一些有限的推理。

## 应用领域

从调查部分可以看出，商业系统中尚未大规模使用演示式技术。然而，演示式界面可以成功地用于多种不同类型的程序。当以下一项或多项成立时，演示式界面可能适用于某个应用程序：

- 领域中存在可以在程序中表示的高级知识。
- 在某些情况下，用户反复执行相同的低级命令。
- 应用程序既有文本命令行界面，又有图形直接操作界面，并且前者中有一些类似编程的功能而后者缺少。
- 用户需要自定义程序或其输出的用户界面，并从提供的有限选项中进行概括。

以下各节将讨论一些可从演示式技术中受益的领域，包括一些已经应用该技术的领域。

## 通用编程

Pygmalion 和 THESYS 探索了将演示用于通用编程的用法。迄今为止，证据表明初学者程序员可能从演示式技术中受益，但专家程序员则不然。然而，用户界面的一个重要趋势是向不一定是程序员的最终用户提供编程功能 [Myers 92f]。电子表格公式和宏、使用 DBASE 创建的数据库程序以及 Macintosh HyperCard 脚本都是最终用户编程的形式。演示式技术可用于帮助最终用户创建成功的程序。除了在示例数据上查看程序执行以帮助调试的优势外，推理还可用于帮助猜测程序的一些属性，因此用户不需要指定它们。

## 可视化

如果演示式技术对于输入通用程序来说不够令人信服，那么它们对于可视化程序来说已被证明是有效的。Tango 及相关系统表明，允许用户绘制所需的显示内容，使创建算法动画变得容易得多。类似的技术可用于科学可视化：科学家在指定大量数据的显示时可以绘制所需的图片，而无需程序员的服务。





如果向这些系统添加了推理功能，那么系统可以猜测如何从示例图片推广到实际数据。例如，显示二叉树有多种不同的方式。系统可以允许用户绘制一个示例显示，并使用示例来选择所需的树显示类型以及该显示的适当参数。然后用户就不必理解各种布局选项和参数的含义了。

## 用于直接操作界面的宏

直接操作界面的宏记录器非常普遍，但它们需要额外的编程功能才能更有用。SmallStar系统表明，如果以适当的方式呈现，最终用户可以向宏添加控制结构和变量。未来的研究正致力于如何将这些想法应用到其他领域，以便记录更高级别的操作，而不是按键（参见第22章）。这样，即使对象移动或更改名称，宏仍然有意义。

向宏记录器添加推理功能可能允许系统猜测变量和控制结构应该放在哪里，而无需用户指定它们。Eager系统表明，可以成功地猜测迭代。系统不再要求用户选择示例对象并显式地对其进行推广，而是可能观察两个示例操作，注意到使用了不同的对象，并自动创建变量。在介绍中给出了删除".ps"文件的示例。

## 绘图软件包

示例技术已在绘图软件包中以多种不同的方式使用，几乎都涉及推理。这从猜测重复对象的位置（如MacDraw中），到从示例图纸推断程序（如Metamouse中）。

未来的研究应致力于从示例图片中推断图形属性。简单绘图软件包（如Macintosh MacDraw）的一个常见问题是，没有机制来指定图形对象之间如何相互关联。例如，一条线可能画到一个框上，但如果框移动了，它就不会保持附着。其他绘图软件包（包括Sketchpad（Sutherland 63）和Juno（Nelson 85））通过允许用户指定对象上的约束来解决了这个问题。

不幸的是，用户往往难以正确指定和理解约束。Peridot表明，如果系统知道绘图类型，系统成功猜测对象上的图形约束是可能的。这种技术可以用于更通用的绘图软件包，以便图片的部分可以被编辑，同时仍保留重要属性。据报道，Aldus的新IntelliDraw绘图程序就是这样做的。示例方法的另一个优点是，约束保证能正确创建示例图片，而当约束被显式应用时，用户可能会意外设置一个没有约束可能解的情况。

推理也可以用于帮助用户整齐地创建对象。在许多直接操作界面中，当光标移动到某些点附近时，这些点会吸引光标，这使得创建所需的图片更容易。例如，如果光标靠近一条线的端点，它会跳到正好位于端点上（仿佛受到重力吸引）。这个想法可以扩展以提供推断的重力点。例如，如果用户绘制了两个相距一定距离的对象，系统可以在距第二个对象相同距离的位置插入一个重力点，以防需要第三个对象。以类似的方式，用于计算机化“直尺”和“圆规”工具（如Snap-Dragging系统[Bier 86]）中的对齐线和圆的位置和大小，也可能从图纸中推断出来。Briar系统[Gleicher 92]使用类似的技术来构建对象，然后可以在保持其关系的同时对其进行操作。

## 文本编辑和格式化

示例技术在文本编辑和格式化中的许多应用示例已经讨论过。Emacs允许通过示例创建宏。Microsoft Word通过示例重新编号，Scribe通过示例格式化日期。NOTECH从文档的纯文本外观推断格式。Tourmaline通过示例创建样式和表格，但在这个领域还有许多进一步应用的机会。

## 用户界面开发环境

许多研究人员已将示例界面的想法应用于用户界面构建工具领域。允许设计师演示最终用户将执行的操作以及系统对这些操作的响应似乎很自然。当前的研究旨在扩展可以通过示例指定的界面部分。

上面讨论了Peridot系统，还有许多其他系统。Lapidary（第10章）允许通过示例而无需编程创建特定于应用程序的图形对象。例如，设计师可以绘制将成为图形编辑器中节点和弧的框和箭头示例。Lapidary的目标是允许使用鼠标绘制程序的*所有*图形方面，并允许通过示例而无需编程定义界面行为的大部分方面。Lapidary不使用任何推理。

Druid [Singh 90]试图在将预定义的小部件（如按钮和菜单）放置在用户界面时猜测其对齐方式。它还允许设计师演示最终用户操作的序列（例如，用户单击此按钮后，将该按钮置灰并弹出此对话框）。

Mike用户界面管理系统[Olsen 88]允许为广泛的用户界面通过示例指定宏。它不使用推理。在创建宏时，可以通过添加特殊参数然后引用该参数而不是实际对象来插入变量引用。然后系统将提示用户为该参数提供一个示例值，以用于演示的其余部分。可以通过先从菜单中选择迭代或条件的类型，然后演示控制结构内部的语句，来显式地将控制结构添加到宏中。

## 其他领域

还有许多其他领域可以从使用示例技术中受益。一种流行的视频游戏风格有许多角色，有些是好的，有些是坏的，它们以各种方式相互作用。例如，它们跳跃、行走、射击并与其他角色碰撞。示例技术可以用于创建一个“角色视频游戏构建工具包”，该工具包将允许使用绘图软件包绘制角色，然后通过示例定义它们的移动和行为。这是可行的，因为角色之间的行为和交互通常相当简单。

示例技术可能使电子表格编程更容易，通过在构建宏或将公式从一个单元格复制到另一个单元格时，自动确定哪些单元格引用应该是变量，哪些应该是常量。

一个有趣的想法是调查当用户需要关于如何完成某项任务的信息时，是否可以使用示例技术。当前的帮助系统擅长解释命令将做什么，但当用户心中有任务但不知道如何完成时，则非常糟糕。例如，用户可能想要对某些项目进行排序，或将一行对象向下移动。用户执行几个包含所需步骤的一些低级操作可能是可能的，然后系统可以尝试猜测其余适当的命令。

这项技术有许多其他可能的应用，包括创建教育软件、创建动画等。需要进一步研究来确定何时可以有利地应用示例技术。

## 示例技术的用途

通过查看上述应用领域和现有实现，我们可以识别示例技术已被使用的一些具体方式。其中许多跨越多个应用领域。示例技术已被使用的关键方式包括：

- 记录操作以创建宏或过程。Emacs、SmallStar、Metamouse和许多其他系统使用这种技术。
- 从输入和输出示例推广以创建过程。这在Editing by Example和THESYS中使用。
- 自动处理重复操作。许多示例系统尝试自动检测循环。示例包括Peridot、Eager和Metamouse。
- 整齐化图片。Peridot和Metamouse尝试检测对象的图形属性，以便可以快速而粗略地绘制它们。
- 推广图片。Peridot使用示例图片来表示一类对象。
- 确定高级别属性。在这里，系统从示例中推广以确定属性。例如，NOTECH使用这种技术来确定文本的角色。





虽然已经构建了一些使用演示技术的界面，但本书是对这项技术的首次系统研究。未来研究仍有许多重大问题有待解决。这些问题包括：

- 使用这些技术的现有系统很少，因此人们尚未相信它们是可行且有益的。未来研究应在不同应用领域创建示例系统并发布这些系统，以便许多人可以使用。这将有助于确定哪些应用最适合演示式界面。
- 如何使用演示技术并不明显。用户界面的某些方面最好通过菜单来完成，某些方面通过直接操作，某些方面通过演示，确定哪种方式最适合什么是一个有趣的挑战。如前所述，当需要呈现可以由用户直接操作的一个或多个示例所代表的抽象时，演示式界面可能很有用。
- 让系统正确猜测很困难。
- 所有推理系统有时都会猜错。用户界面设计师不愿使用可能会出错的技术。需要进行人因研究，以确定在偶尔出错的情况下，推理何时对用户有益。
- 推断出的过程可能包含错误。
- 提供适当的反馈很困难。
- 允许编辑和调试很困难。
- 演示式系统难以构建。所有现有程序都是单独且费力地手动实现的。演示式界面需要工具包和其他支持软件。

以下各节将更详细地讨论其中一些主题。

## Human Factors Experiments

已经对演示式界面进行了一些非正式的人因研究。虽然远非定论，但这些研究表明用户喜欢这种界面风格并且可以创建程序，并且值得进一步研究。

例如，实验表明，非程序员的有经验的Star用户能够使用SmallStar（第5章）创建中等复杂度的程序。Peridot（第6章）在五名非程序员和五名程序员身上进行了测试，在大约一个半小时的指导后，所有人都能够创建菜单等用户界面元素。创建具有自定义外观的菜单大约需要15分钟，而最有经验的程序员使用传统编程语言编码则需要一到八小时[Myers 88]。Peridot的用户似乎并不介意系统偶尔会猜错。

Eager系统（第9章）也经过了用户测试。系统通常能猜出用户程序中的正确循环，但用户不敢让系统继续执行其余的迭代，因为他们不确定系统会做正确的事情。一个特殊的问题是，停止标准对用户来说并不明显[Cypher 91a]。

还需要大量工作来评估何时以及如何使用演示式界面，以及如何提供反馈和其他辅助手段，以便用户能够舒适地使用它们。

## Specifying Programs Without Inferencing

当系统不使用推理时，用户必须指定泛化和控制结构，以将示例对象和操作转换为更通用的程序。如何向用户提供这些功能是一个重要问题。SmallStar发明了一种特殊用途语言，但在许多情况下，这对用户来说可能难以处理。还有哪些其他方法？

## Inferring Correctly

尝试推断用户操作的演示式界面非常难以构建。通常，需要大量的用户测试和原型设计来确定系统是否足够经常地正确推断。一个重要的设计问题是，是在单个示例后尝试猜测，还是在多个示例后尝试猜测。显然，用户只需指定一个示例更容易，但系统更有可能猜错。例如，在绘制每个图形对象后，Peridot会立即尝试猜测该对象与场景中先前对象的关系。另一方面，Eager会等待相同操作重复两次或更多次。一般来说，大多数推断循环的系统需要多个示例，而大多数从对象推断属性的系统会在对象创建时立即猜测。

即使生成的过程在示例数据上似乎能正确运行，它可能不适用于其他重要情况。看看演示的过程在实践中是否足够可靠，将会很有趣。

## Feedback in Demonstrational Interfaces

如果系统使用推理，它有时会猜错，因此一个重要的问题是如何向用户告知系统所做的推断，以便他们可以验证和纠正推断。权衡在于，是让用户相信他们知道系统在做什么并且是正确的，还是反馈常常造成的中断和效率损失。很可能，成功的系统会为界面的各个部分使用多种反馈风格。可以提供反馈的不同方式包括：

- 显示生成的代码：表示生成程序的一种流行方式是显示代码，SmallStar使用了这种技术。如果用户能够理解代码，那么他们就有一种自然的方式来检查系统的推断并编辑结果。此外，如果用户了解文本编程语言有好处，那么在演示过程中自动生成它可以帮助用户学习该语言。识别正确的代码比生成它要容易得多。然而，许多人会发现很难理解文本语言。
- 在可视化语言中显示代码。一个密切相关的想法是创建一种特殊的可视化编程语言，并以此呈现代码。可视化语言已被证明对于小型程序更容易被用户理解[Myers 90a]。Pursuit（第20章）使用了这种技术。
- 问答：Peridot、Metamouse和Druid使用了问答风格。在这里，系统使用预设的英文句子询问用户每个推断是否正确。这很容易实现，并且受到Peridot用户的喜欢，但它可能是模态的、具有破坏性的且容易出错。用户倾向于对每个问题都回答“是”（也许认为计算机最了解情况），而不是仔细阅读消息以确定推断是否真的正确。问答可以使用特殊的提示窗口来实现，消息始终出现在其中；或者，如果消息不经常出现，则使用弹出式警告框。一种变体是使用口语句子，如TURvy（第11章）和Mondrian（第24章）中所示。
- 对话框：一些系统通过在菜单或对话框（也称为属性表或表单）中设置值来向用户显示猜测的内容。用户可以查看对话框以确定做出了什么推断，并在必要时修改它。例如，如果用户正在设计项目列表的格式，系统可以创建一个对话框，显示各个部分格式的所有可能性，并将推断的选择高亮显示。如果用户满意，则可以点击“确定”按钮。如果不满意，则可以选择不同的值。此外，可能还有一个“下一个猜测”按钮，如果第一次猜测不正确，可以让系统尝试不同的猜测。SmallStar（第5章）和Tourmaline（第14章）使用了这种方法。
- **在菜单中列出所有替代方案：**当示例存在歧义时，系统可以在菜单中列出所有可能性，并允许用户选择正确的一个。列表可以排序，将系统认为最可能的项目放在顶部。Gilt（第10章）使用了这种技术。
- **重要特征高亮显示：**系统可以使用特殊的高亮显示来显示示例中哪些属性被认为很重要。例如，Metamouse在图形对象上放置不同样式的选择框（有时称为“句柄”），以显示哪些位置被认为很重要。如果系统猜错了，用户可以单击这些框来更改它们的状态。
- **预期：**Eager使用了一个相关的想法。在这里，系统认为用户将要选择的下一个菜单项或按钮会使用图标和特殊颜色进行高亮显示。如果用户看到系统猜对了操作，他或她会更有信心系统理解任务，并愿意让系统对文件的其余部分执行这些操作。
- **无反馈：**另一种可能性是直接执行推断的操作，并希望操作本身能提供足够的反馈。显然，当操作会产生可见后果（例如绘制或编辑图形）时，这种方法最成功。在这里，拥有易于使用的“撤销”功能尤其重要。Lantern [Lerner 89]使用了这种技术。另一个例子是Tourmaline（第14章）的一部分Table-Maker，它在输入表格的图形组件时立即调整（美化）它们。在绘制每条线或字符串后，它会被移动到系统猜测它应该所在的位置。

## Editing

所有演示式界面都有一个有趣的问题，即如何允许用户编辑构建的程序。当创建文本或图形程序（如SmallStar、Chimera和PURSUIT）时，可以对其进行编辑。然而，大多数演示式系统不会产生静态表示。





事实上，许多人认为每个推断出的属性或过程都足够小，以至于可以整个删除旧的并演示一个新的。但是，如果演示式系统创建复杂的过程，这将是不合适的。

一个想法是让系统像放电影一样重放演示，逐个显示用户执行的操作，然后用户可以在任何时候停止重放以指定差异。但是，编辑可能会使过程的其余部分无效，因此系统在编辑后允许重放继续时必须小心。在某些情况下，过程可能会有潜在的有害副作用（例如删除文件），因此天真的重放是不合适的。因此，某些操作将不得不被模拟或不执行。总的来说，演示式界面中的编辑是一个需要大量进一步研究的领域。

## 结论

演示式技术可以通过允许更多操作“直接”来大幅改善广泛的用户界面和应用程序。让系统从用户的操作中猜测泛化，可以进一步增强演示式界面的能力和易用性。这些技术还可以使程序的用户界面更加强大和令人兴奋，而不会增加最终用户的复杂性。然而，还需要更多研究来解决剩余问题，并最终证明演示式界面是可行且易于使用的。尽管如此，我相信这项令人兴奋的技术将是超越当今直接操作界面的重要一步。

## 致谢

这项研究部分由NSF拨款编号IRI-9020089资助，并得到Apple Computer, Inc.和Siemens Corporate Research的额外支持。

为了获得本论文的帮助，我想感谢Ben Shneiderman、Francesmary Modugno、David Maulsby、Richard Potter、Bernita Myers、Brad Vander Zanden、Andrew Mickish以及本书的编辑。

## 即时编程

Richard Potter

### 引言

其他许多章节通过介绍PBD系统及其创新，展示了演示式编程（PBD）的进展。换句话说，这些章节提出了解决方案。本章采取另一种思路，在问题的背景下讨论PBD。问题是创建一种新型编程系统，以克服用户在尝试使用当今编程系统进行即时编程时遇到的障碍。本章定义了即时编程，并确定了其中五个障碍：无法访问的数据和操作符、输入算法的努力、有限的计算通用性、调用算法的努力以及风险。即时编程推动了PBD研究，因为PBD有可能克服其中几个障碍。

即时编程是在任务期间（即用户实际试图完成任务的时间）实现算法。它可以由具有以下组件的情况来描述：

- 可能是新手用户或经验丰富的程序员的计算机用户，
- 用户正在手动完成且其完成是用户主要目标的任务，
- 任务中可能被自动化的重复子任务，从而使用户更容易完成任务，
- 用户在处理任务时构想的、将完成子任务的算法，
- 以及用户为更有效地完成任务而尝试实现该算法的行为。

简而言之，即时编程的目标是让用户通过编程来利用其任务期间的算法洞察。用户不是使用早先精心设计和实现的软件来进行自动化，而是识别一个算法，然后在需要之前立即创建软件来利用它，从而实现即时实现。

值得注意的是，用户的任务可能来自任何领域（例如图形绘制、科学可视化、文字处理等），并且算法源自用户。显然，比新手用户更有编程经验的用户能够构想出更复杂的算法。用户如何想出算法不是关注点。此外，问题陈述中没有出现解决问题的特定方法。任何编程系统都可以用于即时编程，包括C、PASCAL、键盘宏、脚本语言或PBD。PBD可能是更成功的即时编程系统的重要组成部分，但问题陈述为其他解决方案的可能性留有余地。

即时编程研究与其他PBD研究有许多共同的动机。其中最重要的是，用户经常执行计算机本可以完成的重复性或算法性子任务。我们称这些子任务为潜在计算机子任务，并将这些情况称为新的有益自动化的机会。因为自动化可以提高生产率和用户满意度，并且在

1 在本章中，“子任务”一词将被贯穿使用，以强调潜在可自动化子任务与上层任务之间的关系。

![](img/51caaf34f55bf35295cd6b52b928f8ff_537_0.png)

图1. 展示了用户面临适合即时编程的机会的两个场景。第二个场景中，用户决定应用即时编程时，编程工作与其他任务相关工作的交织情况得到了展示。

同时减少错误，人们会期望用户将潜在计算机子任务委托给计算机。用户经常不利用这些机会，这促使人们研究改进计算机的方法。即时编程研究和PBD研究断言，更易于使用的编程工具将使用户能够更好地利用新的有益自动化的机会。

然而，即时编程研究专注于使特定情况范围内的编程更容易。这些情况主要由用户在任务期间编程来定义。换句话说，用户试图为已经进行中的任务编写程序。图1总结了任务进度与用户付出的努力之间的关系。即时编程的努力付出与其他任务相关的努力分开显示。即时编程的困难源于用户在两项活动之间分配其心智资源[Cypher 86]。另一个困难是，编程所花费的时间直接增加了任务开始到完成的总时间。

适合即时编程的新的有益自动化机会在交互式计算的许多情况下出现。总会有一些重复子任务漏过预打包功能的

> 适合即时编程的子任务

应用程序，因为它们源于用户与现实世界复杂性的交互。任务期间通常是实现可以自动化这些子任务的算法的唯一可能时间。改进即时编程系统的好处将是允许用户更好地自动化这些源于其独特情况的重复子任务。

一个经典的例子是，由于用户无法控制的情况，一种格式的文档必须转换为另一种格式。当Symantec公司将其Think C类库更新到1.1版本时，就发生过这样一件小事。在1.1版本之前，矩形使用16位坐标定义，而在1.1版本中，矩形使用32位坐标定义。当我第一次使用新类库编译我的软件文档时，在软件期望表示16位矩形的变量的地方出现了类型不匹配错误。其中许多是简单的赋值语句。新类库包含一个用于将32位矩形转换为16位矩形的实用函数，因此典型的修复涉及将形式为`*inset-frame;`的行更改为`longToQDRect(&frame, inset);`的形式。还发现并修复了各种其他类型的错误。第二次当将32位矩形赋给16位矩形导致错误时，我回想起程序中有许多这样的赋值，并得出结论：随着时间的推移，我将把许多行从赋值语句转换为函数调用。它们仅在变量名称以及每个变量是否为指针（即前面带有“*”）方面有所不同。在本章剩余部分，转换其中一行将被称为行转换子任务。

因此，将此情况分解为即时编程的组件：

- **用户：**我本人
- **任务：**修改软件文档以适用于更新的类库
- **子任务：**将某些源代码行从形式更改为
- `*var1 = *var2;`





以如下形式
longToQDRect ( &var2, &var1 );
（即行转换子任务）

## 算法

- 插入前导空白
- 插入 "longToQDRect ("
- 如果第二个变量名前没有 "*"，则插入 "&"
- 插入第二个变量名
- 插入 ","
- 如果第一个变量名前没有 "*"，则插入 "&"
- 插入第一个变量名
- 插入 ")"
- 插入行的其余部分（分号 ";" 和注释，如果有）
- 删除原始行。

## 自动化尝试

我曾考虑过几种自动化该子任务的替代方案，但决定手动转换这些行。本章余下部分将解释原因。

## 五大障碍

分析当今的编程系统以了解为什么需要一种新型的编程系统来支持即时编程，这很有启发性。本节通过识别用户在使用当今编程系统进行即时编程时经常遇到的五个障碍，提出了一种以用户为中心的分析。这些障碍包括：

- 无法访问的数据和运算符，
- 输入算法所需的精力，
- 有限的计算通用性，
- 调用算法所需的精力，
- 以及风险。

这五个障碍有助于总结当今编程系统经常无效的原因，展示即时编程研究可以着手的多个领域，并为分析未来编程系统提供一份检查清单。只有一个障碍就足以阻止用户从算法洞察中获益。由于这些障碍很常见，研究人员必须解决所有五个障碍，他们的系统才能广泛有效。

### 无法访问的数据和运算符

第一个障碍是无法访问的数据和运算符。当用户的编程系统无法观察或操作自动化子任务所需的计算机关键部分时，用户就会遇到这个障碍。数据可能是其文档中的信息（例如电子表格单元格中的值），或者是用户界面小部件的状态（例如滚动条的位置）。运算符可能会更改文档（例如在文字处理器中删除一个单词），或者更改计算机的其他某些方面（例如弹出软盘或放大窗口）。这个障碍的根本原因在于，适合即时编程的子任务通常涉及处理用户在文字处理器、电子表格应用程序和绘图编辑器等应用程序中操作的数据。这些应用程序历来是封闭系统，而大多数编程系统都无法深入其中以获取数据和运算符的访问权限。数据和运算符访问如此基础，以至于仅凭这一障碍就常常会挫败通过编程来自动化繁琐子任务的尝试。

对于行转换子任务，数据访问意味着获取错误行的位置和内容，以便算法可以修改包含该行的文件部分。由于编译器报告发现错误行的方式，这些信息显然存在于程序编辑器中。编译器会在程序编辑器应用程序中自动高亮显示每个新检测到的错误行，而我通常会在那里手动编辑该行。由于程序编辑器是一个封闭应用程序，计算机上的大多数编程系统都无法访问所需信息。这对于许多版本的传统编程语言（如 C 和 PASCAL）尤其如此，这些语言通常只能访问文件系统和用户界面设备。

PBD 既直接又间接地帮助消除了数据和运算符访问障碍。PBD 仅通过激励研究就间接消除了数据和运算符访问障碍；PBD 依赖于数据和运算符访问是可能的，从而激励了类似 Apple Events 的跨应用程序通信协议的开发。PBD 通过大大便利程序中低级构造的使用，发挥了更直接的作用，这有时可以允许访问原本封闭应用程序中的数据和运算符。例如，即将出现的键盘宏解决方案通过模拟键盘上的低级用户操作来实现运算符访问。触发器（第 17 章）展示了如何使用计算机屏幕上的像素将此方法扩展到数据访问。PBD 通过提供上下文线索和反馈，使用户能够将低级数据和运算符与相应的高级含义联系起来，从而使这些解决方案变得实用。

### 输入算法所需的精力

第二个障碍是输入算法所需的精力。这个障碍包括用户必须付出的所有精神和体力，以将他们对子任务的算法理解转移到编程系统中。由于用户不可避免地会犯一些错误，用户检测和纠正这些错误所付出的精力也包括在内。但是，形成子任务算法理解所付出的精力不包括在内，因为即时编程假设用户已经拥有这种理解。

对于行转换子任务，这个障碍从未成为问题，因为仅无法访问数据和运算符这一障碍就阻止了子任务的自动化。但是，如果数据和运算符是可访问的，输入算法所需的精力将是许多编程系统中的一个严重障碍。例如，假设程序编辑器拥有与 HyperCard 的 HyperTalk 脚本语言一样广泛的脚本语言。图 2 显示了一个 HyperTalk 脚本，它将自动化行转换子任务，假设该行已被隔离在一个变量中。要使用这个 HyperTalk 脚本，用户将不得不根据他们对子任务的算法理解来创建它，并将其物理输入到脚本系统的编辑器中。仅仅输入这 1185 个字符（如果不包括注释和前导空格，则为 692 个字符）的体力劳动就可能破坏自动化的好处。因此，虽然像 HyperTalk 这样的文本编程语言对于许多目的来说是非常好的编程语言，但它们通常过于冗长，无法成为有效的即时编程语言。

减少这个障碍是 PBD 的强项。PBD 通过允许用户使用他们通常用于手动执行子任务的同一界面来输入算法，从而帮助减少输入算法所需的精力。这有助于减少体力和精神精力，因为用户通常已经非常熟练于

### 图 2. 一个自动化行转换子任务的 HyperTalk 函数，假设该行已被隔离在一个变量中

```
function convert thisline
  -- do the conversion to one line
  put offset("*",thisline) into where --find the = sign
  if where = 0 then answer "This is not an assignment statement."
  put space into char where of thisline
  -- separate the variables with a space
  put offset("*",thisline) into where2
  if where2 is not 0
    then put space before char where2 of thisline --separate the ;
  put word 1 of thisline into var1
  put word 2 of thisline into var2
  put thisline into rest
  delete word 1 to 2 of rest -- save rest of the line
  repeat until char 1 of rest is not space
    delete char 1 of rest --chew off leading blanks
  end repeat
  put "longToQDRect(" into result --start building answer
  if char 1 of var2 is "*"
    then delete char 1 of var2 -- get rid of *
    else put "&" after result -- or add &
  put var2 & "," after result -- append second variable and comma
  if char 1 of var1 is "*"
    then delete char 1 of var1 -- get rid of *
    else put "&" after result -- or add &
  put var1 & ")" after result -- append first variable and )
  put rest after result --insert ";" and comments, if any
  return result
end convert
```

使用此界面。由于用户将使用相同的界面来手动执行子任务，因此这些工件已经在短期记忆中，使用它们进行编程可能比使用文本编程语言更不分散注意力。输入算法所需的精力也减少了，因为用户界面通常针对任务进行了优化。

为了举例说明 PBD 如何大幅减少输入算法所需的精力，请考虑行转换子任务的以下部分解决方案。如果用户首先将光标放在要转换的行中第一个变量的左侧，并且两个变量都不是指针，那么图 3 中显示的 QuickKeys 宏将按要求转换该行。该宏还假设两个变量名之间正好由三个字符（" = "）分隔。仅需图 3 中显示的 33 次按键即可实现该宏。编辑器的可视反馈也有助于减少精神精力，因为它在用户演示完成子任务的低级按键时显示中间结果。





| 按键次数 | 每步按键 | 编辑器状态 |
|---|---|---|
| 1 | (开始录制) | ¶Rect16 = aRect32; |
| 14 | T longToQDRect(& | longToQDRect(&hRect16 = aRect32; |
| 1 | ¶ %shift+ - | longToQDRect(&$aRect16 = aRect32; |
| 1 | ¶ % X | longToQDRect(&| = aRect32; |
| 1 | ¶ -> | longToQDRect(&| -> aRect32; |
| 1 | ¶ -> | longToQDRect(&| = aRect32; |
| 1 | ¶ -> | longToQDRect(&| = hRect32; |
| 1 | ¶ del | longToQDRect(&h = hRect32; |
| 1 | ¶ del | longToQDRect(&| hRect32; |
| 1 | ¶ del | longToQDRect(&hRect32; |
| 1 | ¶ % -> | longToQDRect(&aRect32; |
| 2 | T % | longToQDRect(&aRect32.[; |
| 1 | ¶ % V | longToQDRect(&aRect32.SaRect16; |
| 1 | T ) | longToQDRect(&aRect32.SaRect16); |
| 1 | (停止录制) | longToQDRect(&aRect32.SaRect16); |
| 2 | (分配调用) | longToQDRect(&aRect32.SaRect16); |
| 2 | (接受并保存) | longToQDRect(&aRect32.SaRect16); |
| | 33 次按键 | |

图3. 此QuickKeys宏可部分自动化行转换子任务。输入宏所需的按键次数和编辑器的可视状态如图所示。

## 计算通用性有限

第三个障碍是计算通用性有限。当用户的算法需要其编程系统未提供的控制结构时，用户会遇到此障碍。即时编程系统具备完全图灵完备的计算通用性非常重要，因为无法预测用户可能设想有用的众多可能算法中的哪一种。在某种意义上，实现完全计算通用性很容易，因为只需要条件和循环控制结构。然而，许多编程系统为了易用性而牺牲计算通用性。尝试即时编程的用户经常面临两难困境：那些潜在上最适合即时编程的编程系统，并不提供自动化其子任务所需的计算通用性。

计算通用性有限是键盘宏的优点仅通过部分自动化行转换子任务来展示的原因。该子任务需要条件逻辑来决定每个变量是否为指针，如算法中所指定。大多数键盘宏只记录直线算法，无法完全自动化此子任务。

不幸的是，计算通用性并非PBD的优势之一。Dan Halbert在实现SmallStar时认识到这一点，并得出结论：控制结构最好通过编辑程序的静态表示来创建，而不是通过演示（第5章）。其他人使用推理将直线演示推广为具有控制结构的过程。Allen Cypher的Eager（第9章）和Brad Myers的Peridot（第6章）使用领域知识仅从直线演示中推断出具有控制结构的过程。然而，这些系统的计算通用性受到领域知识的限制。

为了使PBD系统在即时编程中广泛有效，它必须与其他技术集成以提供完全的计算通用性。有趣的方向包括为算法的每条路径提供单独示例，如Henry Lieberman的Tinker（第2章），或结合多次演示、推理和用户特殊指令，如David Maulsby的Metamouse（第7章）。

## 调用算法的努力

第四个障碍是调用算法所需的努力。此障碍包括用户为将已实现的程序投入使用所必须付出的所有努力。这包括判断自动化是否适合特定情况、记住如何调用算法，以及实际调用它所需的体力努力。用户不仅必须在任务期间实现其算法，还必须为其提供一个用户界面，以便他们能够轻松调用，从每次自动化调用中获益。

行转换子任务是许多适合即时编程的子任务的典型示例，因为每次调用获得的收益都很小。一种流行的调用策略，尤其是使用键盘宏时，是分配特定的按键。按一次键转换一行是一个令人满意的解决方案，如果仅考虑体力努力，当然不构成障碍。当任务期间情况的复杂性加上记住和正确应用自动化所需的努力超出用户注意力时，努力有时会成为障碍。按键可能难以记住，因为大多数简单按键已被应用程序占用。通常只有像control-option-"L"这样复杂的按键可用。如果出现多个适合即时编程的机会，搞清楚哪个按键对应哪个自动化可能是一项挑战。

有些情况下，即使将体力努力最小化，对于使自动化有益也至关重要。考虑许多文字处理器中的功能，它允许用户通过双击单词来选择该单词。文字处理器会自动完成将选择扩展到单词边界的繁琐子任务。手动识别这些单词边界是一个简单的子任务，因此每次使用该功能获得的收益不大。然而，单词被选择的频率非常高，因此长期来看，该功能非常有益。另一种调用策略很容易破坏这一收益。例如，即使要求用户单击单词，然后从下拉菜单中选择该功能，也可能需要太多努力。

即时编程系统应允许用户在各种调用策略中进行选择。应支持菜单选择和按键等标准调用。创建更精细调用的能力，例如双击对象以对其应用某些自动化，对于使某些高度交互式自动化值得创建非常重要。PBD技术可能可以用来演示，每当用户开始执行子任务时都应调用自动化。David Maulsby的Turvy（第11章）和Metamouse（第7章）对此如何运作提供了线索。有关调用技术的进一步讨论，请参见第21章。

## 风险

第五个障碍是风险。用户在尝试即时编程时会遇到许多风险方面。实现算法可能比预期花费更长时间。设想的算法可能无法处理子任务的未来实例。考虑到上层任务的压力和编程的内在复杂性，用户可能没有时间评估风险。考虑即时编程工作的用户可以选择继续手动工作。鉴于许多事情可能出错，用户选择此选项并不奇怪。因此，编程系统在即时编程中经常失败，因为用户选择不使用它。

考虑自动化行转换子任务的风险。存在许多可能的场景。在最佳情况下，算法可以几乎毫不费力地输入，并且每当编译器标记出需要简单转换的行时，我都可以轻松地以某种方式调用该算法。让我惊讶的是，使用新自动化的机会可能比预期的更多，使自动化的回报超出了预期。

但还有许多其他可能的场景。输入算法可能花费很长时间，也许是因为某些特殊用途函数需要在手册中查找。实现中的错误可能导致新的（无益的）自动化破坏源文件的一部分，也许太快而无法察觉。有限的数据访问可能将简单的算法变成无法实现的算法。我不确定我的软件项目中还剩下多少个32位矩形到16位矩形的赋值，因此可能太少，不足以使编程工作值得。未预见的特殊情况可能使设想的算法简单地错误。

风险是我选择不自动化行转换子任务的主要原因。使用键盘宏的部分解决方案是唯一值得考虑的解决方案，因为它是唯一拥有现成数据和操作员访问权限的方案。在过去，我使用键盘宏的尝试经常被未预见的特殊情况、将特殊情况纳入已有宏中的困难，以及宏无法控制的速度（这使得难以验证宏是否正确工作）所挫败。回顾起来，键盘宏本会很有价值，并能防止因我手动转换行时的拼写错误而导致的几次重新编译。然而，当时，表面上的风险说服我采取稳妥方式，手动转换行。

本质上，用户的风险在于手动方法可能比实现算法更有效。因此，降低风险的一种方法是允许用户并行追求两种替代方案。在理论上，尝试自动化子任务的风险将被消除，因为如果不可预见的困难使编程工作无效，用户可以回退到已进行的手动方法。

在实践中，这种方法可能无法消除风险，但可以大大降低风险。PBD可以在实现这种方法中发挥重要作用，因为它允许用户通过在实际任务数据上演示来实现算法。换句话说，用户可以在编程的同时手动完成



## Conclusion

同时处理子任务。例如，记录图 3 中的键盘宏实际上会转换其中一行，因此对完成整体任务的进展阻碍最小。

当这种技术与基于历史的技术相结合时，其潜力最大。例如，Allen Cypher 的 Eager（第 9 章）将用户的操作记录到事件历史中。当 Eager 检测到用户正在执行重复操作时，它会通过高亮显示它预期用户接下来要选择的内容来向用户指示这一点。对于某些类别的算法，用户可以几乎无风险地实现算法，因为用户不需要采取特殊操作。是否调用算法的决定仍然涉及一些风险，因为某些算法的确切行为难以预测。因此，撤销和慢动作执行等附加技术将需要扩展和完善。

即时编程需要一种新型的编程系统，因为用户在使用现有编程系统时经常会遇到至少五个障碍中的一个。使用传统编程语言时，用户可能会遇到无法访问的数据和运算符。使用脚本语言时，用户可能会遇到输入算法的麻烦。使用宏时，用户可能会遇到计算通用性有限的问题。这些系统通常会向用户引入多个障碍。特别是，风险几乎普遍是一个重大障碍。

五个障碍概述了多个研究方向。输入算法的麻烦和计算通用性有限，鼓励研究将 PBD 与确保完全图灵完备计算通用性的技术相结合的方法。调用算法的麻烦，鼓励设计不会干扰应用程序现有用户界面的灵活调用方案。无法访问的数据和运算符，鼓励建立新的通信协议或寻找利用现有协议的方法。风险，鼓励研究 PBD 技术，允许用户在不阻碍整体任务进展的前提下，尝试自动化子任务的可能性。单独研究克服每个障碍的方法，为调查和评估这些及其他更具投机性的研究方向提供了自由。

当需要生产实用的即时编程系统时，所有这些障碍都必须同时得到解决。如果需要在五个障碍中做出取舍，消除风险应获得最高优先级。如果用户无法准确评估风险，编程系统将因缺乏使用而失败。目标应该是创建一个编程系统，使用户知道在最坏的情况下，尝试即时编程不会阻碍完成任务的进展。然后，用户将能够自信地充分利用编程系统，从他们的算法洞察中获益。

PBD 有望在使有效的即时编程成为现实方面发挥重要作用。它是解决风险和输入算法麻烦最有前景的研究领域。它在调用算法的麻烦以及无法访问的数据和运算符方面起支持作用。悬而未决的问题是，PBD 与其他技术适当结合是否能产生一个消除所有障碍的编程系统。

## Acknowledgments

本研究由 Apple Computer 资助。我要感谢 Allen Cypher 鼓励对这项工作进行简化的展示，感谢 Ted Kaehler 贡献他的 HyperCard 专业知识，以及感谢 Andy Sears 提供有益的意见。

## 附录

# A 演示式编程编年史：23 年的示例

David Maulsby 和 Alan Turransky

Allen Cypher、Bill Finzer、Henry Lieberman、Brad Myers 和 Ian Witten 作出贡献

## 引言

下面的按时间顺序排列的时间表，从历史角度回顾了过去 23 年中，在演示式编程领域的诞生、成熟和发展过程中起到重要里程碑作用的系统、技术和理念。由于演示式编程借鉴了众多学科，我们还纳入了其他领域的相关工作，以便为审视这项工作提供适当的背景。这个时间表试图将演变为演示式编程的工作与其他领域进行适当的关联，揭示它们之间的众多联系。本书中提到的系统以**粗体**突出显示。其他演示式编程系统以*斜体*表示，相关的机器学习研究以<u>下划线</u>标注。

## 1970 - 1975

从示例中学习结构描述。Patrick Winston 关于从人类教师那里学习机器学习概念的早期工作 [Winston 70]。

即时海龟。Cynthia Solomon 创建了一种名为 TEACH 的“一指”LOGO 语言，用于教导儿童解决问题。一组单字母数字命令操纵图形海龟（参见 [Abelson 80]），数字用于设置默认值。系统会记住过程的步骤 [Papert 80]。

按钮盒。Radia Perlman 为机器人海龟创建了一种硬件输入设备，用于演示和教导儿童了解 LOGO 程序。与之配合使用的语言称为 TORTIS [Smith 75]。

皮格马利翁。David Canfield Smith 创建了第一个演示式编程系统。它引入了图标和混合主动性计算（按需定义条件分支）[Smith 75]。

## 1976

自动程序员。一个从跟踪中创建 Lisp 程序的系统。用户以 Lisp 脚本的形式输入多个示例，说明哪些值是常量或变量；系统匹配相似步骤。不匹配的步骤被视为分支，用户明确说明条件测试 [Biermann 76a]。

## 1977

PURR-PUSS。一个多上下文学习系统，可以被训练以响应各种输入流上的事件。系统使用将自身输出反馈到输入来记住状态 [Andrae 77]。

Thesys。一个从示例构建 Lisp 程序的系统。用户展示一个示例的一系列转换，系统生成代码，包括递归调用 [Summers 77]。

QBE。基于示例的查询。一个通过（可能是虚构的）示例来指定数据库查询的系统。用户说明字段名并给出示例值，指定哪些是常量或变量。变量用于将查询的一个阶段与另一个阶段链接起来 [Zloof 77b]。

EOM。一个通过创建动画序列来编写计算机代码的环境。它包含一种二维的指定动画脚本的方式，消除了数字规范和输入初始条件的需要 [Pangaro 77]。

## 1978

抽象演示式编程。仅包含常量的程序在具体数据上演示；包含变量的程序在代表抽象值的图标上演示。“演示式编程”一词由此提出 [Curry 78]。

EP。示例性编程。一个用于自动化向使用简单键盘输入的程序发送命令序列的系统。它会向用户询问参数的名称和值，并用变量替换示例数据。用户演示操作，并明确说明控制流程 [Waterman 78]。

Scribe。一个文本格式化程序。该系统了解许多复杂的文档类型（报告等），并可以自动构建文档的文本（包括连字符、脚注、目录、索引和参考文献）以适应这些结构。该系统还能够生成针对不同输出设备格式化的文档 [Reid 85]。

## 1979

VisiCalc。第一个商业上可用的电子表格程序 [Frankston 80]。

ID3。一种从示例中诱导 DNF（析取范式）概念的多项式算法 [Quinlan 86]。

模型推理系统。一个用于程序调试的理论框架，带有一个交互式调试器的实际实现。包含诊断算法，可以在给定程序及其行为不正确的输入的情况下，隔离出错误的过程。这些算法是交互式的，可以向程序员询问过程调用中间结果的正确性。它使用这些查询来诊断错误 [Shapiro 86]。

Tinker。一个能够实时评估用户编写的 Lisp 代码片段的系统（参见 [Brown 81]）。它将多个示例合并到条件结构中，要求用户说明测试和用例之间的区别 [Lieberman 80]。

EMACS。一个内置编程语言和宏记录器的文本编辑器 [Stallman 87]。

基于应用程序知识的推理的基于示例的编程。系统根据示例值出现的操作上下文，将其分类为常量、变量或输入 [Bauer 79]。

## 1981

## 1980

ThingLab。一个包含用于编程约束网络的图形和演示技术的系统 [Boring 81]。

Tom Mitchell 在学习系统中引入了“偏差”的概念，认为这是形成泛化所必需的 [Mitchell 80]。

Build。动态程序构建。用户编写代码片段，系统实时评估（参见 Tinker [Lieberman 81]），同时跟踪空分支或循环等“未完结部分”。用户可以随时编辑程序的任何部分 [Brown 81]。





### XPROBE.
用于机器人演示编程的实验系统（参见 NODDY [Andreae 85]）[Summers 81]。

### Autoprogramming calculator.
该系统从手持计算器的操作痕迹中推断变量，并能够预测后续步骤（参见 Reactive Keyboard [Darragh 92]）[Witten 81]。

## 1982

### PHD.
基于同态和描述的编程。用户形成用于选择数据和对集合进行迭代的查询，涉及类似于 QBE 的技术（参见 [Zloof 77]），并通过编写即时评估的代码来创建在所选数据上执行的过程（参见 Build [Brown 81]、Tinker [Lieberman 81]）[Attardi 82]。

### Generalization as search.
Tom Mitchell 形式化了泛化和特化的概念，并将学习分类为对格的有序搜索，当最大和最小描述重合时终止 [Mitchell 82]。

## 1983

“直接操作”一词被提出 [Shneiderman 83]。

### TED.
一种系统，通过在文本模式中查找常量和变量，从输入/输出示例中推断文本转换 [Nix 83]。

Kurt van Lehn 引入了“felicity conditions”的概念，教师必须满足这些条件才能成功地指导系统：
- A) 展示所有步骤
- B) 正确执行所有步骤
- C) 使不可见的对象和关系可见
- D) 每节课最多引入一个新分支
[van Lehn 83]。

### Menulay.
一种用于界面组件演示式规范的程序。设计师演示针对特定用户输入应给出的图形反馈 [Buxton 83]。

### Theory of machine learning.
Dana Angluin 和 C. H. Smith 证明，概念可以从算法演示中学习，而这些演示仅凭输入/输出对无法识别 [Angluin 83]。

## 1984

### Rehearsal World.
一种使用“剧院”隐喻的面向对象演示式编程系统（参见附录 C）。使用户能够定义新构造并演示新行为 [Gould 84]。

### SmallStar.
在具有图形用户界面的多个应用程序中使用演示式编程。该系统在脚本中使用数据描述和图标的概念。它为所选对象记录带有高级语义信息的宏，并允许用户编辑数据描述和控制结构 [Halbert 84]。

### Juno.
一种用于几何构造演示式编程的系统。图纸以过程方式表示，新的约束过程可以应用于不同的数据 [Nelson 84]。

### Trillium.
一种用于设计复印机等机器的控制/显示操作员界面的布局和逻辑交互的环境。系统中的特定项目要么是原始的，要么是复合的，复合项目由其他项目的子组件组成。系统包含所有项目描述的编辑器，并提供从示例中推断复合项目描述的简单工具 [Henderson 86]。

### Study of how people draw freehand.
P. van Sommers 确定，人们从高约束区域向外工作；这是分解计算机程序的标准方法 [van Sommers 84]。

### ThinkPad.
一种基于示例的图形编程系统。通过绘制和标记组件来定义数据结构。通过在图形上演示编辑来定义函数（更改值或数据结构）。编辑器包括数值和字符串操作，以及用于操作层次结构的命令 [Rubin 85]。

## 1985

### Reactive Keyboard.
一种基于先前输入预测键盘输入的程序 [Darragh 92]。

### NODDY.
一种机器人演示式编程原型系统。“合理的泛化”（涉及广泛搜索的推断）根据多个充分证据来源分配资源并指导搜索。包含诱导循环和分支的算法，以及诱导函数的一般（虽然通常难以处理）算法 [Andreae 85]。

## 1986

### Grow.
一种面向对象的图形界面构建器。该系统能够创建图标、添加交互性和动画，并与其他应用程序重用界面 [Barth 86]。

### MIKE.
用户界面管理系统，允许在广泛的界面上通过示例指定宏 [Olsen 86]。

### Peridot.
一种使用演示式技术创建用户界面组件的程序。该系统使用基于规则的合理推理来建议图形约束并推断活动值响应、数字范围和集合迭代 [Myers 88]。

### L.E.G.O.
一种使用演示式技术进行几何构造编程的系统（参见 Geometer’s Sketchpad [Jackiw 92]）。该系统包括通过指针定义变量的启发式方法，并能够从演示中生成参数化的 Lisp 宏 [Fuller 86]。

### Snap-dragging.
一种在图形中应用约束的演示式技术，使用启发式方法放置与可能的鼠标目标位置相关的引导线和圆，以连接附近的对象 [Bier 86]。

## 1987

### Cobweb.
一种基于示例共有特征加权计数将示例匹配到类中的算法（演示式编程中的匹配问题）[Gennari 90]。

### OfficeClerk.
一种用于邮件分类和窗口放置任务的带有隐喻学徒的可教导原型系统。用户可以通过指向示例的某些方面来“聚焦注意力” [MacDonald 87]。

### Theory of cognitive models of systems.
“物理”、“设计”和“意向”立场是对实际机制的抽象层次 [Dennett 87]。

### QuicKeys2.
一种与应用程序无关的带有语义事件处理的宏记录器（参见 Tempo II [Pence 88]）。用户编辑事件以通过绝对或相对位置选择对象，通过名称或位置选择菜单项。序列可以一步一步构建，也可以通过记录用户的操作来构建 [Negrino 92]。

B. J. Krawchuk 和 Ian Witten 开发机器学习技术，以便向用户询问关于示例的相关问题 [Krawchuk 88]。

### Microsoft Word.
一种文本编辑器，能够从用户选定的示例中定义“样式” [Young 89]。

## 1988

### Garnet.
用于创建图形、直接操作、基于鼠标的界面的用户界面开发环境 [Myers 90d]。

### Graphical search and replace.
一种用于指定、搜索和替换复杂图形搜索模式的演示式技术；UNIX 命令 "grep" 的图形形式。MatchTool2 的前身（参见 [Kurlander 92]）[Kurlander 88a]。

### Metamouse.
一种从演示中学习重复图形编辑的系统。它旨在帮助用户满足教学的 felicity conditions（参见 [van Lehn 83]）[Maulsby 89b]。

### Tels.
一种通过演示编程重复文本编辑的系统，可以推断循环和条件。通过使用“最长公共子序列”匹配，改进了 Nix 的间隙语法（参见 [Nix 83]）[Mo 89]。

### Programmer's Apprentice.
一种基于专家程序员如何创建、描述、分析和综合程序的理论来自动化编程过程的系统。该项目的总体目标是研究知识表示和推理中的基本问题 [Rich 88]。

### Tempo II.
一种与应用程序无关的带有一些语义事件处理的宏记录器（参见 QuicKeys2 [Negrino 92]）。用户可以指示它通过名称或位置选择菜单项，并能够将循环和分支编辑到宏中 [Pence 88]。

### Perplex.
一种带有电子表格界面的逻辑编程系统。用户可以从示例值开始，随着对问题理解的加深，将其替换为抽象表达式。约束是双向的，所有值都会持续更新（参见 C32 [Myers 91b]）[Spenke 89]。

### Reactive planning systems with an agent-centered sensory focus of attention.
[Agre 88]。

### Jade.
一种从高级规范自动创建对话框和其他类型窗口的系统 [Vander Zanden 90]。

### Lapidary.
该系统扩展了 Peridot（参见 [Myers 86a]），允许创建应用程序特定的图形对象，此外还可以创建新小部件 [Myers 89a]。

### Lantern.
结构化文本编辑器的自动定制。该系统使用启发式方法评估特定构造随时间的使用情况。它提出几种定制类型，包括模板、重新排序和用默认值填充。其推理机制检查备选假设，并根据置信度对其进行排序 [Lerner 89]。

## 1989

### ETAR.
机器人演示式编程。该系统使用规则来关注相关对象和关键事件。它改进了 NODDY 的（参见 [Andreae 85]）诱导控制结构的算法 [Heise 89]。

### Clint.
一种动态偏差学习系统。该系统首先尝试使用最简单的理论，并最大限度地提高向用户提问的相关性（参见 [Krawchuk 88]）[de Raedt 89]。

### Protos.
一种高度交互的基于案例的学习系统 [Porter 90]。

### NoPumpG.
图形行为在电子表格中指定（参见 C32 [Myers 91b]）[Wilde 90]。

## 1990

### Eager.
一种在 HyperCard 中通过演示编程重复任务的系统。该系统以最小的用户努力推断各种文本和数值关系来构建 [Cypher 91]。

### Turvy.
一种使用“Oz 巫师”技术模拟可教导系统的原型实验（参见附录 C）。包含一种准自然语言界面和推断文本结构的规则（Maulsby, Ch.11）。

### Tourmaline.
演示式文本格式化。基于规则的文本结构和属性推断 [Myers 91b].





- **ART.** 自适应机器人训练程序。用户编写带有部分填充控制结构的程序草图，然后给出条件测试和直线过程的示例 [Pauli 90]。

- **Bruce MacDonald 理论认为，在可扩展系统中，内置智能或广泛使用推理并不重要 [MacDonald 91]。**

- **Fumble。**一种使用可视语言通过演示创建程序的环境。它将程序表示为嵌套磁块（参见 Pygmalion），仅在需要时求值，因此用户可以创建包含抽象元素的示例。系统会根据用户提供的运行时示例值，用泛化来填充这些内容。[Lau-Kee 90]。

- **OPUS。**用户界面编辑器。图形界面的展示组件在无需显式编程的情况下，使用特殊的交互式图形符号来指定。系统能够对一组带有命名值的指定电子表格单元执行增量计算（基于一系列“单向”约束）[Hudson 90]。

- **VPL。**一种通过演示创建图像处理程序的增量交互式数据流系统 [Lau-Kee 90]。

- **NoTeX。**文本格式化程序 TeX 的预处理器。使用规则解析输入数据 [Lipton 90]。

- **ChemTrains。**一种基于图形重写规则的编程系统。用户通过绘制一张图作为搜索模式和另一张图作为其替换来定义规则（参见 MatchTool2 [Kurlander 92]）。模式是多边形及其包含关系的集合（对象 A 是否在对象 B 内部）；其他空间关系被忽略。用户可以通过在模式及其匹配的场景中插入不可见标签，强制规则按顺序触发。（参见 Triggers，第 17 章）[Bell 91]。

## 1991

- **Geometer’s Sketchpad。**一种使用“草图”隐喻的几何绘图系统（参见附录 C）。包括自动图形标记、集成脚本设施、可扩展的用户构建集以及约束的动态更新 [Jackiw 92]。

- **Constraints from multiple examples。**一种通过比较移动各个部分后的图形结构不同版本来确定场景约束的算法。不变关系被识别为约束 [Kurlander 91]。

- **Macros by Example。**用户通过从可编辑的图形历史记录中选择面板并声明参数来创建宏 [Kurlander 93]。

- **Mondrian。**一种教学式图形编辑器。用户声明参数并演示图形编辑。系统推断约束、泛化参数，并能够重用先前教授的命令 [Lieberman 92b]。

- **Triggers。**一种非推理式、与应用无关的演示编程系统，使用“查找并执行”（参见附录 C）编程模型。用户定义要查找的像素模式并演示要执行的宏。系统使用标记来记住位置，并使用标志表示程序状态（Potter，第 17 章）。

- **Gilt。**小部件的图形样式和操作响应是从界面构建器中的演示中推断出来的 [Myers 91e]。

- **LEDA。**一种带示例的可视编程原型系统。用户以图形搜索模式的形式定义新数据类型。要创建模式，用户给出一系列搜索命令，每个命令指定单个属性；它们共同形成一个合取 [Mima 91]。

- **Tango。**一种算法动画器，具有用于指定动画对象某些行为的演示技术 [Stasko 91]。

- **DEMO II。**一种通过绘制组件并使用刺激-响应演示来指定其行为来创建用户界面的系统。系统可以从一个或多个示例中推断约束 [Fisher 92]。

- **C32。**用户通过在持续更新的电子表格中给出示例值来指定约束泛化（参见 Perplex [Spenke 88]）[Myers 91b]。

## 1992

- **Instructible Unix shell。**一种能够通过使用间隙语法技术的扩展来泛化命令参数字符串（文件名等）的 shell（参见 [Nix 83]）[Baltes 92]。

- **Moctec。**一种可工作的可教界面原型。使用特征显著性和自然语言提示，从多个示例中推断搜索模式。数据描述对话框关注所给示例中共同的特征 [Maulsby 92a]。

First workshop on programming by demonstration is held March 11 - 13 at Apple Computer Inc., Cupertino, CA. Sixteen people attend to discuss the issues and development of programming by demonstration, recapping past events and achievements (Allen Cypher, organizer).

- **Rockit。**一种推断图形约束的系统 [Karsenty 92]。

Voice input is incorporated into Mondrian (See [Lieberman 92b]) to provide users with a convenient means of guiding the execution of mouse actions, allowing them to influence the system’s generalization process (Turansky, Ch. 24).

## Work In Progress

- **PbD。**演示编程的一般架构 [Sassin 92]。

- **Pursuit。**一种带有抽象图形历史记录的演示编程系统 [Modugno 93]。

- **Katie。**一种基于抽象事件的示例宏系统 [Kosbie 93]。

- **AIDE。**构建演示编程系统的工作台（Piernot，第 18 章）。

- **RAD。**通过演示获取需求。一种帮助非编程领域专家通过构建其行为动画来描述系统某些方面的系统（Zorman）。

- **Selina。**一种通过演示编码图形设计知识的系统（Turransky）。

- **Cima。**演示编程的推理机制（Maulsby）。

## Acknowledgments

作者们要感谢 Allen Cypher、Bill Finzer、Henry Lieberman、Brad Myers 和 Ian Witten 的重要贡献和美好的历史回忆。

David Maulsby 工作的卡尔加里大学计算机科学系部分由 Apple Computer Inc. 和加拿大自然科学及工程研究委员会的研究资助赞助。Alan Turransky 工作的 MIT 可见语言工作坊部分由 Alenia Corporation、Apple Computer Inc.、DARPA、Digital Equipment Corporation、NYNEX 和 Paws Inc. 的研究资助赞助。

# A Test Suite for Programming by Demonstration

Richard Potter 和 David Maulsby

### Introduction

本附录是有望发展成为 PBD 研究宝贵资源的开端。以下示例任务套件应能以两种方式帮助研究人员。其一是通过展示许多任务领域的广泛实际应用，以示例说明 PBD 设想的普遍性。其二是允许研究人员使用来自他人经验的任务来挑战他们的系统，从而推动 PBD 研究的普遍性。随着任务被贡献到套件中，以及系统在自动化这些任务方面的能力进行比较，研究人员应当能够制定一份强大的通用 PBD 能力列表。需要特别研究关注的经典问题也应随之出现。

### Showing the broad applicability of PBD

PBD 测试套件的第一个目的是展示 PBD 的广泛适用性。没有比给出一个具体、现实的例子更能说明一个想法在“现实世界”中的有用性了。因此，本附录中的许多示例都是 PBD 可能有用的现实情况。这些示例也来自许多任务领域，并强调了 PBD 不局限于任何特定任务领域的事实。PBD 不专门关于文本编辑、图形

![](img/51caaf34f55bf35295cd6b52b928f8ff_562_0.png)

PBD 扩展现有应用程序的功能以完成新任务。PBD 的贡献必须相对于基础功能进行评估，基础功能因应用程序而异，如图所示。

编辑或文件管理。它关乎扩展计算机系统的功能。

如果每个示例仅包含任务描述，那么大量多样的示例可能会错误地暗示 PBD 可以做一切。然而，PBD 并非孤立地完成任务。PBD 依赖于计算机系统的基础功能，并通过扩展基础功能来自动化任务。这种关系可以如图所示进行图形描绘。改变此描绘中的任何一个端点都会改变对 PBD 系统的要求。因此，每个示例都包括对现实基础功能的详细描述，以便可以理解 PBD 必须扩展计算机现有功能的量是合理的。

明确说明现实基础功能的另一个原因是，以免忽视 PBD 的贡献。许多示例任务在其他情况下可以在没有 PBD 的情况下自动化。例如，本章后面出现的“奇/偶页”任务，可以使用 MacWrite II 的内置功能来自动化。也许未来的 Macintosh 操作系统版本将使此功能对所有应用程序可用。明确说明现实基础功能记录了存在一种现实情况，即使用 PBD 创建该功能是可取的。

一个两难困境是，现实情况的基础功能通常太丰富，无法全部列出。例如，仅列出现实字处理器中所有可用的移动光标的方式（字符前移/后移、单词前移/后移、行首、行尾等）就可能需要几页的解释。然而，这些细节很重要，因为 PBD 系统可能依赖于此类功能的存在。本章采用折中方案，即说明一个知名应用，用户可以亲身体验对新自动化的需求。由于没有特定的应用程序可能为所有读者（甚至多年后为少数读者）所熟悉，因此最可能有用的功能也被列出。这应能让大多数读者了解 PBD 系统的要求，并或许让他们在自己的字处理器、绘图程序或其他应用程序中看到类似的示例。想要更多细节的读者仍然可以选择寻找实际系统，并亲自探索自动化任务的挑战。





## 推动 PBD 的通用性

PBD 测试套件的第二个用途是推动 PBD 研究的通用性。通用性很重要，因为 PBD 技术旨在让用户自动化那些应用程序设计者无法预测的独特重复任务。PBD 系统必须具有通用性才能处理意外情况。将他们的系统与套件中的任务进行测试，将有助于研究人员发现不同 PBD 技术的优点和局限性。

为确保通用性，一些示例任务旨在说明对任何编程系统都至关重要的通用功能。在这里，现实计算机系统的详细基础功能并不那么重要。因此，一些任务列出了 PBD 研究人员可以完整复制的简单通用基础功能。其意图是，PBD 系统应仅依赖于所述功能即可自动化该任务。

基本上，研究人员可以随意使用这些任务。例如，研究人员可能会选择一个其系统处理不好的示例，并重新设计系统以更好地处理它。在设计新的学习算法或用户界面技术时，研究人员可以浏览套件，并考虑每个任务如何挑战正在考虑的设计。如果研究人员正在开发任务分类法，他们可以测试它是否以有用的方式划分测试套件。通过改变基础功能和任务描述，研究人员可以轻松生成更多示例，这些示例可用于推动其研究的通用性。

## 识别通用 PBD 功能

我们希望测试套件的一种用途是比较不同 PBD 系统自动化套件中任务的效果。研究人员可以分析其系统是否能完成任务，或者用户需要具备什么技能以及付出多少努力。那些始终有助于成功的功能将被识别并收集到一份通用 PBD 功能的强健列表中。“在圆角矩形中包装”任务（本章后面将附带三个分析出现）是这一理念的良好示范。

一般来说，进行分析的研究人员应尽可能紧密遵循测试套件中所述的任务和基础功能。一个原因是，如果不同分析的假设相同，那么不同 PBD 技术之间的比较将更有意义。另一个原因是，通用性的主张将更有力；如果研究人员能够证明其技术无需修改即可应用于测试套件的各种具体情况，那么他们就更有能力论证其技术足够通用，能够无需修改地应用于未来的情况。例如，分析“Triggers 自动化圆角矩形包装”展示了 Triggers 无需修改即可自动化这一任务。如果 Triggers 能够持续为套件中的其他示例以及未来贡献的示例实现这一点，那么就可以提出一些通用性主张。

严格来说，很少有 PBD 系统能够*无需修改*地执行该任务，因为许多现实的基础功能包含封闭系统的应用程序。这使得大多数 PBD 技术所需的数据和操作员访问变得不可能。然而，通过使用现实基础功能中所述应用程序功能子集，在替代应用程序上自动化该任务，仍然可以提出相同的通用性主张。分析“MatchTool 2 自动化圆角矩形包装”采用了这种方法。此类演示应强烈激励应用程序开发人员允许将 PBD 技术集成到未来的应用程序中。

尽管坚持给定的基础功能和任务具有特殊价值，但分析变体也有价值。例如，“Chimera 的示例宏功能自动化圆角矩形包装”假设略有不同的基础功能——带有对齐线和捕捉拖动的绘图编辑器。一方面，这可能使比较 Chimera 的示例宏功能和其他 PBD 系统更加困难。然而，仅仅展示对齐线和捕捉拖动对 PBD 的有用性就是一个重要结果。研究 PBD 系统如何处理此类变体可以学到有趣的教训。

标准化报告将帮助研究人员将其对测试套件中任务的分析与其他研究人员的分析进行比较。以下是关于研究人员应如何报告使用其 PBD 系统自动化任务结果的建议。本章中的示例分析遵循这些建议。

首先应说明以下各项的贡献：

- 应用程序基础功能的贡献。
- PBD 系统基础功能的贡献。
- 用户的贡献。
- PBD 系统与应用程序之间所需通信协议的贡献。
- 指导任务所需的用户界面功能。

研究人员还应讨论其当前实现如何为分析增加可信度。由于大多数 PBD 技术要求 PBD 系统与应用程序紧密集成，大多数分析在某种程度上都将是假设性的。实现与其分析之间的关系可能是以下之一：

- 其实现可以按指定方式自动化该任务。
- 如果其实现根据既定规范集成到应用程序中，那么它可以按指定方式自动化该任务。
- 如果其实现已集成并包含可能的假设（例如，能够获取绘图程序中所有矩形的列表），那么它可以按指定方式自动化该任务。
- 如果以某种方式简化了任务，那么其实现可以自动化该任务。
- 如果任务被翻译为另一个领域中的等效任务，那么其实现可以自动化该任务。

本章是许多贡献示例任务和分析的研究人员共同努力的成果。特别感谢 David Kurlander，他巧妙的挑战促成了本章的重要改进。

## 致谢

## 测试套件包含的内容

测试套件的第一个版本包含 32 个示例任务和 7 个自动化系统的分析。它们按字母顺序排列，如下所列。我们邀请读者向我们不断增长的任务库贡献更多任务和分析。

- 示例任务
  - 粗体文本
  - 盒子体积问题
  - 更改参考文献格式
  - 完全图 ............ AIDE
  - 计算磁盘数量
  - 将匹配的图标复制到最后一个文件夹
  - 创建一种新的菜单
  - 方向算术
  - 绘制拱门
  - 面板移除
  - 分形雪花 ............ MatchTool 2
  - 列表操作过程
  - 邮件主题列表
  - 邮件合并
  - 自然语言处理
  - 奇/偶页
  - 大纲标题编号
  - 电话号码格式
  - Pong
  - 精确平面图
  - 重新排列页面布局
  - 重新连接天平的组件... Chimera
  - 重新格式化地址列表
  - 重复计算器操作
  - 用工作站替换终端... MatchTool 2
  - 重新路由
  - 缩短线条
  - 排序条形图
  - 姓氏
  - 单词粘贴
  - 在圆角矩形中包装............ MatchTool 2, Chimera, Triggers
  - Xs

### 粗体文本

由 Richard Potter 贡献
参见第 17 章，Triggers

### 现实基础功能

在 Macintosh 上运行的 MacWrite II

最可能有用的功能是：

- 查找字符串
- 删除字符
- 选择文本范围
- 将所选内容设为粗体
- 放置光标

### 任务描述

将一种文本格式化语言的文档导入 MacWrite II。该文本格式化语言的语法部分是将应以粗体打印的文本括在特殊标记“<B”和“>”之间。因此，给定句子

这个 B<word> 应该加粗。

格式化程序应生成打印输出

这个词应该加粗。

该任务是扫描整个 MacWrite II 文档，将特殊标记之间的文本设为粗体，然后删除特殊标记。假设特殊标记内不出现“>”。

### 有趣的方面

这是 Ben Shneiderman 编写《设计用户界面》第二版时实际完成的任务。第一版使用文本格式化语言编写，第二版使用 MacWrite II 编写。





由 William Finzer 和 Nicholas Jackiw 贡献
参见第 13 章，Geometer's Sketchpad

## 通用基础功能

- 算术运算符

## 任务描述

应从正方形纸片上剪去多大的角落，才能使由折边组成的盒子体积最大？第一幅图显示了剪去角落后的纸片。第二幅图中，我们看到纸片被折成了一个盒子。

这个问题可能出现在高中代数或几何课程中。解决此问题的一种方法是，学生尝试各种尺寸的角落，并分别计算盒子的体积。需要自动化的任务是尝试各种尺寸角落的重复过程。

## 示例数据

下表显示了学生为一张宽 1.5 英寸的纸片收集的数据。

| 尺寸（英寸） | 体积（立方英寸） |
|---|---|
| 0.1 | 0.169 |
| 0.2 | 0.242 |
| 0.3 | 0.243 |
| 0.4 | 0.196 |
| 0.22 | 0.247192 |
| 0.23 | 0.248768 |
| 0.24 | 0.249696 |
| 0.25 | 0.25 |
| 0.26 | 0.249704 |

## 有趣之处

求解数学和科学问题经常需要重复计算。学生可能会将公式输入可编程计算器或电子表格中，这些构成了问题的数学模型。对于通过示例编程，该任务的挑战在于从问题情境的一个实例——一组角落尺寸——出发，推断出尺寸与体积之间的一般关系。

![](img/51caaf34f55bf35295cd6b52b928f8ff_568_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_568_1.png)

## 更改参考文献格式

由 Brad A. Myers 贡献
参见第 14 章，Tourmaline；
另参见第 11 章，Turvy

## 实际基础功能

在 Macintosh 或 PC Windows 上运行的 Microsoft Word 4 或 5
在 Macintosh 或 NeXT 上运行的 WriteNow 3
最可能有用的功能是：

- 定位光标
- 插入/删除字符
- 选择文本范围
- 插入/删除所选文本
- 粘贴
- 将所选文本样式更改为斜体或普通文本

## 任务描述

给定一篇采用 CACM 格式的论文的参考文献，将其更改为本书使用的格式。

## 示例数据

参见第 14 章。

## 有趣之处

此任务可以使用通用编辑器中的编辑宏来完成，如 Turvy 所示，也可以使用关于参考文献结构的知识，如 Tourmaline 所示。此任务可作为比较两种方法的有趣测试用例。你会期望基于知识的方法要健壮得多且更易于使用。

由 Marc Yvon 和 Philippe Piernot 贡献

参见第 18 章，SPII/AIDE；另参见本附录中的分析

## 通用基础功能

- 对象集合
- 选择列表
- 选择对象（即添加到选择列表）
- 取消选择对象（即从选择列表中移除）
- 给定恰好包含两个对象的选择列表，连接对象

## 任务描述

任务是将每个选定对象连接到所有其他选定对象，从而形成一个完全图。

## 示例数据

参见第 18 章中的示例。

## 有趣之处

这是一个简单直观的任务，可以测试 PBD 系统形成嵌套循环并跟踪项目集合的能力。

分析：Philippe Piernot

任务：Marc Yvon 和 Philippe Piernot

参见第 18 章，SPII/AIDE；本附录中描述了该任务

以下展示了 AIDE 如何自动化“完全图”任务。在此分析中，SPII 图形编辑器提供了所述的基础功能。SPII 是使用 AIDE 工具包开发的，因此能够与 AIDE 通信。AIDE 无需修改即可完成此任务。

## 演示场景

详细场景在第 18 章中描述。

## 场景组件的贡献

- 应用程序（SPII）的基础功能
  - 用于选择、取消选择和连接对象的图形编辑器命令
  - 提供命令所影响数据的上下文信息
- PBD 系统的基础功能
  - 存储用户痕迹，并在其中查找循环和模式（序列）
  - 允许在宏内部调用另一个宏
- 用户的贡献
  - 分析任务，发明带有两个嵌套循环的算法
  - 通过记录所有步骤为每个循环创建一个宏
  - 选择宏应操作的所有对象（即其参数）
  - 在结束宏之前，选择应作为其输出的对象
- PBD 系统与应用程序之间的通信
  - 在学习时，SPII 将高级事件发送到 AIDE 事件管理器
  - 在执行时，AIDE 事件管理器将高级事件发送到 SPII
- 指导任务所需的 PBD 系统用户界面功能
  - SPII 中的“宏”菜单（开始/停止录制宏，调用宏……）
  - 用户可以选择观看操作历史记录，以便更好地了解 AIDE 正在学习的内容

## 经验教训

在 SPII 中，教学任务很直观，但用户必须正确排序选择列表中的对象；这可能是一个过于沉重的约束。显示痕迹并允许用户撤销宏已被证明非常有用。

由 Richard Potter 贡献

## 通用基础功能

- 加法、减法
- 访问整数列表的某种方式（例如链表、数组、流）

## 任务描述

假设硬盘上有一个有序文件列表，所有文件都要按相同顺序复制到软盘上。尽可能多地将文件放入每个磁盘。单个文件不得跨两个磁盘分割。

任务是计算存储给定文件集所需的软盘数量。假设每个软盘的存储容量相同。

## 示例数据

软盘大小：30 块
文件大小列表（以块为单位）：6 18 6 21 9 3 18 12 24
答案应为：[6 18 6] [21 9] [3 18] [12] [24] = 5 张磁盘。

## 有趣之处

此任务很有趣，因为在几乎任何语言中编程都很麻烦，因为有很多发生 off-by-one 错误的机会。不过，手动做起来很简单——圈出要放入每个磁盘的文件组，然后数圈数。从算法上来说棘手，但在数据上直观地演示却很容易，这项任务暗示 PBD 在主流编程中可能很有用。

当我第一次遇到这个任务时，我的反应是尝试使用 APL 编程语言寻找一个简单的解决方案。但是 APL 强大的数组运算符中没有一个能让它变得更容易。识别是否存在任何通用运算符来使自动化此任务更容易将很有趣。

## 任务变体

一个有趣且现实的变体是选择一个真实的计算机系统，计算按字母顺序复制时存储实际目录中的文件所需的软盘数量。然后，PBD 系统从操作系统访问文件大小的挑战就进入了问题。此外，有些文件可能太大，需要错误消息。

由 Dan Halbert 贡献
参见第 5 章，SmallStar

## 将匹配的图标复制到最后一个文件夹

## 通用基础功能

- 列出给定路径文件夹中的图标
- 将给定文件名和路径的图标复制到另一个路径的文件夹中

## 任务描述

将桌面上名称包含某个子字符串的所有图标复制到桌面文件夹内的最后一个文件夹中。

## 示例数据

桌面上有几个图标的名称中包含“Canyon”。将它们复制到名为 Travels 的文件夹内的最后一个文件夹（名为 Recent）中。

## 有趣之处

这是一个简单的任务，说明了 SmallStar 的几个方面，包括：

- 基于名称的模式匹配
- 循环或集合迭代的生成
- 按位置而非名称指定文件夹

由 Brad A. Myers 贡献
参见第 6 章，Peridot

## 通用基础功能

- 给定笔宽、填充模式、左上角和右下角位置绘制矩形
- 在屏幕位置使用给定字体和大小绘制字符串

## 任务描述

任务是显示一种新型菜单，其中每个项目都有自己的阴影，如图所示。将给出菜单的字符串示例列表，但系统生成的菜单代码应适用于*任何*字符串列表。请注意，这要求系统确定或被告知图形如何依赖于参数（例如，围绕菜单的矩形取决于最宽的项目和所有项目的高度）。

## 示例数据

Bach, Beethoven, Mozart, Ravel, Strauss
示例结果如图所示。

## 有趣之处

与许多其他示例不同，此处的任务是让计算机执行用户通常不会手动完成的操作。但是，显示菜单仍然是交互式计算系统中普遍存在的任务。仅给定一个用户界面软件库，用户界面开发人员可以轻松实现*标准*小部件。使此任务有趣的地方在于，它展示了通过示例编程如何赋予用户界面开发人员表现力，以创建具有*全新*外观和感觉的小部件。然而，此任务对 PBD 来说具有挑战性，因为必须有某种方法让系统确定图形如何依赖于参数（例如，围绕菜单的矩形取决于最宽的项目和所有项目的总高度）。

![](img/51caaf34f55bf35295cd6b52b928f8ff_574_0.png)

期望结果





由 Ted Kaehler 贡献

## 通用基础功能

- 加法，减法，取模

## 任务描述

构建对表示四个方向的整数进行的算术运算。假设 1 = 上，2 = 右，3 = 下，4 = 左，我们如何对方向进行加法？具体来说，如何从当前方向加上给定数量的向右（正）或向左（负）的 90° 转弯来计算新方向？我们需要两个函数，一个用于向方向添加转弯，另一个用于将方向数字转换为图形包使用的二维向量。

首先，定义一种加法，它将初始方向和若干个顺时针 90° 转弯相加，以产生新方向。

```
dir + turns = newDir
1 + 2 = 3             up + 180° = down
3 + 3 = 2             down + 270° = right
4 + 4 = 4             left + 360° = left
```

这是众所周知但令人头疼的函数

```
newDir = ((dir + turns - 1) mod 4) + 1
```

其次，定义一个函数 Vec，它从方向索引计算方向向量分量。例如，Vec(3) = (0, 1)，其中 0 表示 x 不变，y 增加 1 个单位（适用于 y 向下增加的系统）。

## 有趣的方面

方向算术出现在每个具有四个方向运动或邻接关系的程序中：国际象棋、棋盘游戏、视频游戏、街道地图问题、电子表格单元格、表格、元胞自动机等。

## 给研究人员的问题

你的系统能否在没有用户提供中间结果的情况下发现正确的取模方程？

由 Henry Lieberman 贡献
参见第 16 章，Mondrian

## 现实基础功能

在 Macintosh 上运行的 MacDraw II

最可能有用的功能是：

- 给定左上顶点和右下顶点创建圆角矩形
- 选择对象
- 删除选定对象

![](img/51caaf34f55bf35295cd6b52b928f8ff_576_0.png)

“绘制拱门”任务的边界框矩形输入

## 任务描述

从屏幕上的一个矩形开始，将其用作边界框。在边界框内绘制一个由三个矩形组成的拱门。系统应学习一种能够在任何矩形内绘制拱门的过程。列的宽度和横杆的高度将与边界框的相应尺寸成正比，且两个列将具有相同的尺寸。边界框被删除。

![](img/51caaf34f55bf35295cd6b52b928f8ff_576_1.png)

“绘制拱门”任务的输出

## 有趣的方面

这是图形编辑领域中典型的通过示例编程任务。用户希望将一系列图形构建命令打包起来，这些命令取决于用作示例参数的某个图形对象的特征。关于注意哪些图形关系（高度、宽度、颜色、相对坐标与绝对坐标，或对象之间的关系，如对齐等），有许多有趣的设计选择。关于使生成的过程具有多大通用性的设计选择，将影响它应用于另一个示例时的行为。用圆而不是正方形来制作拱门意味着什么，如果有什么意义的话？

## 任务变体

上述任务的一个有趣变体是定义一个过程，该过程接受三个矩形并将它们组装成一个拱门。

由 Henry Lieberman 贡献

## 通用基础功能

- 查询给定紧固件的状态（打开或关闭）
- 查询给定紧固件的位置（角、边、中间）
- 计算给定面板的紧固件列表
- 打开一个紧固件
- 移除一个面板
- 一个编码装配功能关系的知识库，包括（1）紧固件可以是打开或关闭状态，以及（2）面板的所有紧固件必须打开后才能移除

## 任务描述

任务是在装配中移除给定的面板，并附加条件：所有角紧固件必须在非角紧固件之前打开。

## 有趣的方面

这个任务是修复程序的一个非常简单的示例。一个能够从模拟修复的演示中获取此类程序的系统可以作为在线修复手册的知识获取工具。演示可以只针对一个面板，但 PBD 系统可以将其推广到 _任何_ 面板。此类功能也可用于训练机器人对实际设备进行修复。

一个重要的问题是，PBD 系统是否可以利用背景知识从演示中构建在该领域中有意义的推广。当所需知识量变大或 PBD 系统可能难以确定其相关性时，就会出现挑战。其他问题涉及如何获取新领域中设备和可能操作的描述，以及 PBD 过程的效率与指定这些程序的其他替代方案相比如何。

了解功能使 PBD 更加广泛有用。与模拟设备的交互是迈向虚拟现实系统通过示例编程的一步。

## 面板移除

![](img/51caaf34f55bf35295cd6b52b928f8ff_577_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_577_1.png)

所有紧固件均关闭的面板和所有紧固件均打开的面板

由 David Kurlander 贡献
参见第 12 章，Chimera；另见本附录中的分析

## 通用基础功能

- 创建和删除线条

- 定位线条端点

## 任务描述

三阶 Koch 曲线，通常简称为分形雪花，出现在图中。任务是绘制此形状——或者更确切地说，是绘制其良好近似，因为精确形状包含无限数量的线段。

![](img/51caaf34f55bf35295cd6b52b928f8ff_578_0.png)

## 有趣的方面

雪花在许多方向和尺度上包含相同的基本模式。由于需要精确定位和调整大量线条，手工绘制此形状的良好近似非常困难。此任务被引用为图形编辑器中编程接口有用的示例 [Asente 87]。

由 David Kurlander 分析
任务由 David Kurlander 提出
参见第 12 章，Chimera；另见 [Kurlander 88a]；该任务在本附录中描述

本节解释了如何使用 MatchTool 2 的图形搜索和替换设施来自动化“分形雪花”任务。未经修改的 MatchTool 2 版本可以按照指定自动化此任务，在 Chimera 绘图编辑器中。此分析假设 Chimera 仅提供任务描述中列出的基础功能。

## 演示场景

我们首先在编辑器场景中绘制一个等边三角形，使用约束、对齐线或多边形工具来使绘图精确。接下来，我们将每个线段（无论比例和方向如何）替换为由四个线段组成的特定轨迹。为了更好地近似分形雪花，我们反复调用搜索和替换。我们可以设置替换模式以保持其他图形属性不变（例如，线条颜色和线条宽度），或者可以让这些属性从示例替换对象中复制。

## 场景组件的贡献

场景组件如同在“MatchTool 2 自动化圆角矩形包裹”中所述，只不过未使用约束设施。

## 学到的教训

此示例展示了如何使用图形搜索和替换来创建由图形语法形成的形状。使用 Chimera 和图形搜索和替换，用户可以在不编程的情况下执行此任务。图形搜索和替换在典型图形编辑之外还有其他应用。它可以使用图形模板从简单的插图生成复杂的插图。此外，图形搜索在图形编辑器中的示例宏的迭代机制中很有用。





## 列表操作过程

由 Henry Lieberman 贡献

参见第 2 章，Tinker；另参见第 1 章，Pygmalion

其他参考：
Henry Lieberman 和 Carl Hewitt，"与 Tinker 的一次会话：交错进行程序测试与程序设计。" 第一届 Lisp 会议论文集，斯坦福大学，1980 年 8 月。

## 通用基础功能

以下操作的函数等价物（如 Common Lisp 中所示）：

- cons
- car
- cdr
- null
- if

## 任务描述

定义简单的列表操作原语，例如 Lisp 入门教材中出现的那些，例如：

- reverse
- append

## 示例数据

| 输入 | 输出 |
|---|---|
| `(reverse '(A B C D))` | `(D C B A)` |
| `(append '(A B) '(C D))` | `(A B C D)` |

## 有趣的方面

这些简单的过程测试 PBD 系统处理经典编程构造（包括条件语句和递归）的能力。有效地处理这些内容对于用于替代传统文本编程环境以执行简单的符号或数值编程任务，或用于其他本身并不特别图形化或演示性的领域的 PBD 系统来说，将尤为重要。

由 Allen Cypher 贡献
参见第 9 章，Eager

## 现实基础功能

运行在 Macintosh 上的 HyperCard 2.1
最可能有用的功能是：

- 转到卡片 #x
- 在字段中选择文本
- 复制和粘贴文本

## 任务描述

给定一堆邮件消息，每条消息的第一行都以“Subject: ”开头，后跟消息的主题，从堆栈中的每张卡片创建一个主题编号列表。

## 示例数据

假设你有一堆卡片，使得：
字段 "Message" 的第 1 行
卡片 1 是 "Subject: Trial info"
卡片 2 是 "Subject: Some more good ideas"
卡片 3 是 "Subject: a necessary evil..."
卡片 4 是 "Subject: Fitness Center re-opens"
卡片 5 是 "Subject: Where were you?"

结果应为字段 "Mail subjects" 中的一个列表：

- 1. 试用信息
- 2. 更多好点子
- 3. 一个必要的恶...
- 4. 健身中心重新开放
- 5. 你在哪里？

## 有趣的方面

现有的宏工具（如 Tempo II 和 QuicKeys2）无法有效自动化此任务，因为

- 主题的长度不固定（例如，它可能跨两行换行，但以行尾回车符分隔）
- 堆栈中的卡片数量不固定
- 系统必须生成 "1."、"2."、"3." 等等

由 Dan Halbert 贡献

## 现实基础功能

运行在 Macintosh 上的 Microsoft Word 4.0
最可能有用的功能是：

- 同时打开多个文件
- 复制和粘贴文本
- 按内容和位置查找字符串

## 任务描述

将一个窗口中打开的文本文件中的地址复制到另一个窗口中的格式信中，不得使用任何现有的“邮件合并”功能。每次复制后打印该信。地址由空行分隔，行数可能不固定（例如 3 行或 4 行）。格式信中有一个特定位置用于接收地址，但对如何向 PBD 系统指示该位置没有特定要求。

## 示例数据

```
Daniel C. Halbert
Digital Equipment Corp.
Cambridge MA

Allen Cypher
Advanced Technology Group
Apple Computer, Inc.
Cupertino CA
```

## 有趣的方面

这是一个简单的现实任务，我曾多次想要完成。尽管许多文字处理器都内置了“邮件合并”功能，但在简单情况下，用户使用 PBD 系统即时自动化可能比学习使用更复杂的内置功能更容易。这可以作为使 PBD 系统易于使用的设计目标。此任务也存在现实世界中的复杂情况。例如，假设打印失败？你如何清晰地报告错误？

由 Henry Lieberman 贡献
参见第 2 章，Tinker

其他参考：
Henry Lieberman，面向初学者程序员的示例导向环境，收录于《人工智能与教育》，Bob Lawler 和 Masoud Yazdani 编，Wiley，1987 年。

## 通用基础功能

与标准 Common Lisp 等价的功能

## 任务描述

实现一个解析过程，它以单词列表作为输入，并根据页边的简单上下文无关文法生成解析树作为输出。

## 示例数据

```
Input: (a spider saw the man with the telescope)
Output: (S (NP (ART a) (NOUN spider)) (VP (VERB saw) (NP (NP (ART the) (NOUN man)) (PP (P with) (NP (ART the) (NOUN telescope))))))
```

## 有趣的方面

语言学文献中充满了可用于激励和测试解析策略开发的示例句子。示例导向技术对于开发语言理解程序应该很自然，而语言理解程序的需求适用于人工智能的许多其他领域。作为“额外学分”，使用示例来演示解析过程中的中间阶段。如果你有一个针对歧义句子（如上述句子）产生多种解析的解析系统，请使用多个示例来演示如何处理歧义解析。为解析过程动画化显示树形结构。

| 规则 | 展开 |
| :--- | :--- |
| S | NP VP |
| NP | ART NOUN |
| NP | NP PP |
| PP | P NP |
| VP | VERB NP |
| VP | VERB NP PP |
| ART | the |
| ART | a |
| NOUN | telescope |
| NOUN | man |
| NOUN | spider |
| VERB | saw |
| VERB | complimented |
| VERB | with |
| P | in |

简单的上下文无关文法

由 Richard Potter 贡献

## 现实基础功能

运行在配有 System 7 和 LaserWriter 驱动程序 7.0 的 Macintosh 上的 Microsoft Word 4.0

最可能有用的功能是：

- 根据页码打印单页
- 计算文档的页数

## 任务描述

当我打印长文档时，我喜欢在纸张的两面打印。方法是先按逆序打印偶数页，然后重新将纸张放入 LaserWriter，按正序打印奇数页。使用 Microsoft Word 4.0 时，你只能打印连续的页码范围，因此需要为每一页单独发出打印命令。

任务是按逆序打印所有偶数页，并在稍后按正序打印所有奇数页。

## 有趣的方面

这是一个简单的现实任务，应该可以通过演示轻松指定。该任务足够有用，可能最终会被包含为一项功能，但该功能长期以来一直不存在，这一事实有助于证明系统应使用户能够使用 PBD 为自己创建这些功能。（有趣的是，在编写本书期间，此功能终于出现在 Microsoft Word 中。）

由 David Maulsby 贡献

## 现实基础功能

运行在 Macintosh 或 PC Windows 上的 Microsoft Word 4 或 5
运行在 Macintosh 或 NeXT 上的 WriteNow 3
只需要最基本的编辑功能（插入和删除文本）。

## 任务描述

假设你有一个带有罗马数字标题和缩进一个制表符的字母子标题的大纲。示例出现在侧边栏中。将编号转换为阿拉伯数字并对齐标题文本，如所示。请注意，标题编号以句号结尾，子标题则不以句号结尾。如果标题超过一行，后续行应缩进到与第一行相同的制表符标记。

## 有趣的方面

某些编辑器（如 EMACS）可以执行正则表达式搜索，但不会自动插入一系列数字（除非你编写系统扩展）。其他编辑器（如 MS Word）可以执行重新编号——一旦你将所有行转换为适当的样式，但这可能与文档中这些样式的其他用途冲突。

此任务为 PBD 说明的一个问题是，用户可以有几种合理的方式来演示任务。例如，用户可以（1）先处理所有主标题，然后处理所有子标题，最后缩进换行行，或者（2）逐行处理文本；在每一行，执行适当的编辑。PBD 系统应考虑到这一点。

## 此任务有许多变体：

- 执行逆操作：从阿拉伯数字转换为罗马数字和字母。
- 重新编号具有三个或更多级标题的大纲。
- 假设用户有一个罗马数字与其阿拉伯数字对应的表，以及一个大写字母与数字对应的表，因此翻译可以通过表查找完成。
- 如果标题文本包含对其他标题的引用怎么办？例如，假设项目 IV.A 是 "Demonstrating (see also III.A)"。

```
I. Introduction
II. Scenario
A. Data
B. Task
III. Representing
A. Examples
B. Concepts
C. Objects, actions and procedures
IV. Interacting
A. Demonstrating
B. Pointing
C. Naming
D. Asking
V. Conclusion

1. Introduction
2. Scenario
2.1 Data
2.2 Task
3. Representing
3.1 Examples
3.2 Concepts
3.3 Objects, actions and procedures
4. Interacting
4.1 Demonstrating
4.2 Pointing
4.3 Naming
4.4 Asking
5. Conclusion
```

"Outline heading numbers" 任务的示例数据。所需结果出现在下方线条处。





由 Ted Kaehler 贡献

## 现实基础功能

在 Macintosh 上运行的 HyperCard 2.1

最可能有用的功能是：

- 索引子字符串
- 比较字符串
- 用于重新排列字符串的其他函数

## 任务描述

获取可能采用以下任一不同格式的电话号码，并将其转换为“基本7位数字号码”，区号（参见示例数据）。当区号为415时，应使用“基本7位数字号码”格式。此标准格式随后可供自动拨号软件使用。

## 示例数据

| 输入 | 输出 | 备注 |
|---|---|---|
| 555-1212 | 555-1212 | |
| 314 555-1212 | 555-1212, 314 | |
| (314) 555-1212 | 555-1212, 314 | |
| [314] 555-1212 | 555-1212, 314 | |
| 314-555-1212 | 555-1212, 314 | |
| 1,314- 555-1212 | 555-1212, 314 | |
| 415-555-1212 | 555-1212 | — 剥除我的本地区号 |

## 有趣之处

大量特殊情况使得这项任务实际上是多个任务融合到同一个程序中。应该可以从简单情况构建复杂程序。需要有一种方式可以说：“目前进展良好，现在扩展程序以处理此情况。”

也许通过示例构建此程序的唯一方法是分小步进行。

由 Henry Lieberman 贡献
参见第2章，Tinker

其他参考：
Henry Lieberman，《通过示例制作电子游戏》，CHI '85 录像带 [SigGraph 视频评论 #12]

## 通用基础功能

- 实数和整数运算
- 返回的操纵杆位置为0到1之间的实数值
- 用于圆、线、矩形和文本的图形原语

## 任务描述

这项任务是实例化计算机游戏Pong的工件并维护其动态。游戏由一个矩形棋盘、一个球和两个球拍组成，一个在屏幕左侧，另一个在右侧。记分板列出每位玩家的姓名和得分，初始为0。球拍是一条短垂直线，其Y位置由人类玩家的操纵杆输入控制。球具有恒定速度，且其方向可因与物体碰撞而改变。当球与球拍或棋盘墙壁碰撞时，其方向会改变，遵循入射角等于反射角的规则。每位玩家都试图击打球，即移动球拍的位置，使其在球靠近时与球碰撞。如果球未击中球拍，且球击中玩家球拍后方的墙壁，则对手得分加1。此情形在图中有所说明。每得分一分后，球返回屏幕中心，并获得一个随机方向。如果一名玩家达到最高分，游戏结束。

## 有趣之处

电子游戏示例很重要，因为它将编程示例引入动态领域。这里的问题包括如何用状态转换函数来编程动态，以及如何处理交互式用户输入。以游戏的“前后”状态展示游戏对象的配置，将是通过示例编程游戏的一种直观方式。此外，电子游戏很有趣！

![](img/51caaf34f55bf35295cd6b52b928f8ff_587_0.png)

前状态。此插图显示了一种情况：玩家Henry未能击中球，球即将击中墙壁。

![](img/51caaf34f55bf35295cd6b52b928f8ff_587_1.png)

后状态。由于Henry未击中球，Richard得了一分。球返回棋盘中心以开始新一轮。

## 精确平面布局

![](img/51caaf34f55bf35295cd6b52b928f8ff_588_0.png)

空框

![](img/51caaf34f55bf35295cd6b52b928f8ff_588_1.png)

办公桌模块的初步草图

![](img/51caaf34f55bf35295cd6b52b928f8ff_588_2.png)

对齐到左上角

![](img/51caaf34f55bf35295cd6b52b928f8ff_588_3.png)

宽度为三分之一，高度相同

由 Alan Turranksy 贡献
参见第24章，语音输入；另参见第16章，Mondrian

## 现实基础功能

在 Macintosh 上运行的 Canvas 3 或 MacDraw II
在 PC 或 Macintosh 上运行的 Adobe Illustrator 3
最可能有用的功能是：

- 创建和操作（对齐、调整大小）矩形

## 任务描述

在绘制平面布局的初始阶段，建筑师通常会先勾勒设计以大致了解整体布局，然后再添加细节。矩形用于表示布局中特定对象或对象组（称为模块），例如桌子、椅子和门道。任务是精确地创建并放置一个代表桌子的模块，将其放在框的左上角。它应为框宽度的三分之一，高度与之相等，如图所示。

## 有趣之处

无论绘图内容是什么，易于使用且兼容的精确绘图输入工具都能让用户快速测试想法。在此任务中，用户需要在绘图时输入约束。理想情况下，这应无缝集成到绘制对象的过程中。从示例中推断和并发语音输入是实现此目的的两种替代技术。

由 Henry Lieberman 贡献
参见第16章，Mondrian

## 现实基础功能

在 Macintosh 上运行的 PageMaker 4.0
最可能有用的功能是：

- 选择对象（文本块）
- 重新定位对象

## 任务描述

给定报纸头版的布局，教授一条命令来交换两个不重叠、大小相等的项目块。例如，示例数据显示页面右半部分（不包括页眉）与页面左半部分（不包括页眉）互换。

## 示例数据

![](img/51caaf34f55bf35295cd6b52b928f8ff_589_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_589_1.png)

## 有趣之处

此示例代表一种经常重复的图形编辑，因此用户将受益于自动化。它对现有对象进行编辑命令操作，而不是像“绘制拱门”任务那样构建新对象。

由 David Kurlender 贡献
参见第12章，Chimera；另参见本附录中的分析

## 通用基础功能

- 旋转或平移插图的部分
- 在插图组件上放置几何约束

## 任务描述

图中显示了一个天平的图片。要改变天平臂的角度，我们需要绕支点旋转臂的两个部分，并重新连接托盘。我们希望系统在我们每次调整插图的某个组件时，自动为我们执行这些任务。

天平

![](img/51caaf34f55bf35295cd6b52b928f8ff_590_0.png)

## 有趣之处

约束可用于关联场景对象的几何属性，但要弄清楚应指定的所有约束可能很棘手。在此示例中，用户可能不会想到固定托盘绳子的长度，或固定托盘的方向为水平。

此外，此问题的解决方案应无论我们最初调整图的哪个部分都能工作。这使得使用过程式方法变得困难，因为步骤会根据首先移动的对象而有所不同。

分析：David Kurlender
任务：David Kurlender
参见第12章，Chimera；另参见[Kurlender 91]；该任务在本附录中有所描述

本节分析了Chimera如何通过从场景的多个有效配置中推断必要约束，来自动化“重新连接天平组件”任务。Chimera可以无需修改即可自动化此任务。

## Chimera自动化重新连接天平组件

## 演示场景

我们从天平图片开始，并按下按钮拍摄此初始配置的快照。接下来，我们旋转形成天平臂的各段，将托盘重新连接到臂上，并拍摄第二个快照。现在我们可以开启约束，Chimera将强制执行这些关系。本示例的插图和更详细的描述见第12章。

## 场景组件的贡献

场景的各个组件都有助于自动化此任务：

- 应用程序（Chimera）的基础功能
  - 允许用户绘制和修改插图的命令
  - 用于约束记账和求解的函数
- PBD系统的基础功能
  - 在插图的多个配置中查找不变量
  - 为这些不变量实例化约束
- 用户的贡献
  - 通过提供多个有效配置，向系统演示插图允许如何移动
  - 通过操作插图来测试推断的约束
  - 每当插图在开启约束时无法移动到所需配置时，将此配置作为额外快照提供
- PBD系统与应用程序之间的通信
  - 应用程序向PBD系统提供快照时对象的位置，以及用户用于将一个快照转换为另一个快照的变换





- PBD系统使用应用程序的API（应用程序编程接口）来添加或移除场景对象上的约束
- PBD系统用于指导任务所需的用户界面功能
  - 快照命令按钮注册场景的一个新有效配置
  - 约束切换开关允许打开（用于普通场景操作）或关闭（在为新快照配置场景时）约束

## 经验教训

约束通过在绘制和修改插图时保持对象之间所需的不变关系来促进图形编辑。由于通常很难确定应向插图添加哪些约束，研究已探讨推断约束的方法。Peridot的对象-对象推断规则（第6章）和Chimera的基于约束的查找与替换（第12章）从静态图像中推断约束。然而，了解对象之间的相对运动有所帮助，因此Chimera还可以通过检查场景的多个有效配置并确定哪些关系不变来推断约束。

Chimera在此从多个示例中推断的约束，如果没有领域知识，从天平的静态图像中将不可能推断出来。无法得知天平的臂绕支点旋转，而托盘保持直立。静态图像中没有迹象表明底座在空间中保持固定，而托盘在移动。但是，当用户被允许演示多个有效配置时，系统可以更容易地推断此类关系。

Chimera轻松完成了这项任务，但这种方法有时也有缺点。Chimera可以推断偶然约束：用户未意图的快照中的不变关系。此外，系统通常会发现冗余约束，即以不同方式多次表达的约束关系。

[Kurlander 91]中给出了从多个示例推断约束的其他几个示例。这些示例包括在台灯中推断约束，以及窗口大小调整时界面组件如何变化。

由伊恩·维滕贡献
参见第8章，TELS；另参见第14章，Tourmaline；以及第11章，Turvy

## 现实的基础功能

运行在Macintosh或PC Windows上的Microsoft Word 4或5
运行在Macintosh或NeXT上的WriteNow 3
最可能有用的功能是：

- 插入字符
- 删除字符
- 选择文本范围
- 复制，粘贴

## 任务描述

从一个地址文件开始，其中每个条目（按顺序包含姓名、地址和电话号码）出现在单行上。重新格式化它，使每个条目之间用空行分隔，姓名、街道地址、城市和邮政编码分别位于不同行，且电话号码不出现。

## 示例数据

示例请参见第8章。

## 有趣的方面

该任务简单但现实。它需要学习不同的地址格式（例如，带或不带公寓号）以及各种数字项目的格式（例如，电话号码、邮政编码）。

使用常规技术，这是一个真正困难的编程挑战（尽管存在实用工具，但它们效果不佳），它清楚地表明了需要进行增量式、示例驱动的软件开发，以及完全预先指定特定格式的困难（甚至徒劳）。

## 重复的计算器操作

由伊恩·维滕贡献

参见第3章，预测计算器

## 通用基础功能

不可编程的手持计算器，或其模拟器

最可能有用的功能是：

- 算术运算符

## 任务描述

为十几个x值计算 y = x e^(1-x)。

x的值由用户指定。计算器在每次计算后必须暂停并显示结果。

## 有趣的方面

这是一个非常简单但现实的任务。它可以从示例中推断，无需了解计算或计算器的语义。

## 任务变体

字符串可能在不同的高级函数中重复，表示子公式或变量值的重复使用。例如，在以下公式中，“1 + a^2 – 2a cos”重复了两次。

```
20 + 10 log [1 + a^2 – 2a cos 180x / 4000] – 10 log [1 + a^2 – 2a cos 45]
```

由大卫·库尔兰德贡献
参见第12章，Chimera；另参见本附录中的分析

## 通用基础功能

- 创建和删除图形对象
- 复制和粘贴图形对象

## 任务描述

用户绘制了一幅计算机网络插图，其中出现了许多相同的计算机终端图片。初始文档中的计算机终端图片没有以任何特殊方式结构化。构成终端的图形对象（折线和弧）未被分组，且绘图过程中未定义任何特殊终端对象。将网络图中所有终端图片更改为工作站。

## 有趣的方面

该任务包含两个步骤：识别和替换。首先必须识别构成终端插图的图形对象，然后用形成工作站图片的其他对象将其替换。由于用户在绘制插图时未对终端对象进行分组或分类，因此该任务变得复杂。

## MatchTool 2 自动化“将终端替换为工作站”任务

由大卫·库尔兰德分析
任务由大卫·库尔兰德提出
参见第12章，Chimera；另参见[Kurlander 88a]；该任务在本附录中有描述

本节解释了如何使用MatchTool 2的图形查找与替换功能来自动化“将终端替换为工作站”任务。未经修改的MatchTool 2版本可以在Chimera绘图编辑器中精确按指定自动化此任务。本分析假设Chimera仅提供任务描述中列出的基础功能。

## 演示场景

该场景在第12章中有描述和说明。我们将插图中构成某个计算机终端的图形对象复制到MatchTool 2的搜索窗格中。我们在替换窗格中绘制一个工作站，或从其他来源复制它。在复选框的第一列中，我们指定搜索窗格中对象的哪些属性对我们的搜索很重要，在第二列中，我们指定替换窗格中对象的哪些属性在进行替换时将应用于匹配。在此示例中，我们选择基于形状以及许多其他图形属性（如填充颜色和线宽）进行匹配和替换。

## 场景组件的贡献

场景组件与“MatchTool 2 自动化圆角矩形包裹”中所述相同，只是未使用约束设施。

## 经验教训

图形查找与替换会查找插图中匹配一组图形属性的所有对象，并更改其中一些属性。尽管构成终端的图形原语未作为终端对象在表示上分组在一起，但图形查找与替换仍可以自动化此任务，因为它可以基于形状进行匹配。

图形查找与替换是一种演示式界面，因为用户使用示例对象来指定要对更一般类执行的操作。在此，用户通过指示这些对象的哪些属性重要，显式地概括了示例。

由阿兰·图兰斯基贡献
参见第24章，语音输入；另参见本附录中的“Xs”任务

## 现实的基础功能

运行在Macintosh上的Canvas 3或MacDraw II
运行在PC或Macintosh上的Adobe Illustrator 3
最可能有用的功能是：

- 绘制和移动线条
- 绘制矩形

## 任务描述

你有一个带有若干矩形的绘图编辑器。其中几个矩形通过线条连接形成一条链。任务是重新布线，使链中最居中的矩形被替换为链中未包含的选定矩形。如果链中有偶数个矩形，程序应告知用户没有唯一的最居中矩形，并让用户选择两个最靠近中心的矩形之一。

## 有趣的方面

该任务涉及计数和跟踪连接结构。此任务的类比是在交互式地图上通过不同的连接城市重新航线航班。如果用户可以给出指令以区分链中的“中心”和“第二”，系统可以从三个城市的一个示例中学习此任务。





由 Richard Potter 贡献
参见第 17 章，触发器

## 现实基础功能

在 Macintosh 上运行的 MacDraw II

最可能有用的功能是：

- 查询绘图的对象列表
- 查询对象的类型、位置和尺寸
- 移动线条的端点

## 任务描述

在图形绘制中，有许多情况需要将线条的端点精确延伸至另一个图形对象的边缘。有时，这种关系是通过先将线条画得过长，然后将其缩短到适当长度来创建的。

任务是获取给定线条的一个端点，并将其缩短，直到它与第一个交叉对象的边缘相交（参见图示）。

## 有趣之处

这是一个现实任务，我在草拟表格时常常手动执行此操作。等到表格内容确定时，我不可避免地已经移动了大部分线条，使其错位。

该任务之所以有趣，是因为用户很容易演示，但计算起来很困难。因此，PBD 系统很难生成一个能够计算线条与对象边缘之间交点的算法。

该任务有趣的另一个原因是，交点在计算机显示器上以像素形式清晰表示。对于此任务的某些特殊情况，可以通过对该像素表示进行模式匹配来轻松计算交点。

![](img/51caaf34f55bf35295cd6b52b928f8ff_598_0.png)

一幅图以及将线条缩短至第一个交叉对象边缘后的同一幅图

由 David Maulsby 贡献
参见第 7 章，Metamouse

## 现实基础功能

- 在 Macintosh 上运行的 Canvas 3 或 MacDraw II
- 在 PC 或 Macintosh 上运行的 Adobe Illustrator 3
- 只需要基本对象（框）和功能（选择和拖动）。

## 对条形图进行排序

## 任务描述

假设你使用绘图程序根据电子表格数据绘制了一个条形图，然后使用你喜欢的绘图程序对图表进行了调整大小和装饰。将其粘贴到文字处理器文件后，你意识到如果条形按从左到右的高度递增顺序排列，文本会更清晰。与其从头开始重新使用电子表格，不如使用 PBD 和绘图程序对框进行排序。

![](img/51caaf34f55bf35295cd6b52b928f8ff_599_0.png)

该任务基于上述经验，但稍作修改，以使其对基于推理的 PBD 系统更具挑战性。图中显示了前后快照。将框排序，使高度从左到右递增。如果两个框高度相同，则较宽的一个放在右边。如果它们宽度也相同，则顺序任意。每个框之间的间距是恒定的。文本标签保持在每个框下方的相同相对位置。

![](img/51caaf34f55bf35295cd6b52b928f8ff_599_1.png)

请注意，在前快照中，按高度递增顺序排列的前四个框（P、B、D、I）顶部对齐，并以其中心均匀间距分布；这应误导基于推理的系统预测 G（均匀间距）或 E 和 S（相同高度）的顺序错误。

条形图排序的示例数据。所需结果出现在底部。

## 有趣之处

此任务说明了 PBD 系统常常忽略的数据描述问题的另一个维度——按某些属性的值对一组对象进行排序。在此情况下，存在嵌套排序（高度和宽度）。排序还引发了 PBD 用户是指定算法还是一组约束的问题。对大多数用户来说，教授冒泡排序或快速排序相当不自然且困难；更可能的情况是，用户按顺序选择几个对象，或展示如何交换两个矩形，然后让 PBD 系统完成真正的排序任务。此任务引发的另一个问题是，用户如何在不离开纯图形工作模式的情况下指定数值排序。

由 David Maulsby 贡献

参见第 11 章，Turry；另参见第 14 章，Tourmaline

## 现实基础功能

在 Macintosh 或 PC Windows 上运行的 Microsoft Word 4 或 5
在 Macintosh 或 NeXT 上运行的 WriteNow 3
只需要最基本的编辑功能（插入和删除文本）。

## 任务描述

这是 Turvy 研究中任务 3 的略有修改版本。

| Philip E. Agre. 日常生活的动态结构. 博士论文. MIT. 1988. | Agre, Philip E. 日常生活的动态结构. 博士论文. MIT. 1988. |
| :--- | :--- |
| D. Angluin, C. H. Smith. “归纳推理：理论与方法.” 《计算机调查》3 (15), 第 237-269 页. 1983. | Angluin, D. Smith, C. H. “归纳推理：理论与方法.” 《计算机调查》3 (15), 第 237-269 页. 1983. |
| L. de Raedt, M. Bruynooghe. “走向友好的概念学习者.” IJCAI 89 论文集. | de Raedt, L., Bruynooghe, M. “走向友好的概念学习者.” IJCAI 89 论文集. |
| Michalski R. S., J. G. Carbonell, T. M. Mitchell (编). 机器学习 II. Tioga. Palo Alto CA. 1986. | Michalski, R. S., Carbonell, J. G., Mitchell, T. M. (编). 机器学习 II. Tioga. Palo Alto CA. 1986. |
| Peter van Sommers. 绘图与认知. 剑桥大学出版社. 剑桥, 英国. 1984. | van Sommers, Peter. 绘图与认知. 剑桥大学出版社. 剑桥, 英国. 1984. |

“姓氏”任务的示例数据。所需结果出现在右侧。

如图所示，将作者的姓氏放在其名和首字母缩写之前。确保每个姓氏与其首字母缩写之间、每个作者与下一个作者之间都用逗号分隔。最后一位作者与标题之间应用一个句号后跟一个空格分隔（避免首字母缩写后出现双句号）。

判断作者列表在哪里结束可能很困难；作者数量可能任意。请注意，标题始终是斜体或加引号。图中显示了各种需要处理的情况。可能有一个或多个名，带有零个或多个首字母缩写。注意某些示例中最后一个姓氏后的注释“(ed)”或“(eds)”。保留男爵前缀“de”、“le”、“'”、“van”、“van der”）。在该任务的更难变体中，某些条目（示例中的“Michalski”）可能已经部分完成。

## 有趣之处

人们经常创建具有相当规则结构的文本，但编辑器无法捕捉。参考文献因规则且充满特殊情况而臭名昭著，即使使用 EndNote 和 BibTeX 等专用工具，重新格式化它们也令人沮丧。自动化此任务还因特殊情况与数据错误之间的冲突而更加复杂。它需要嵌套迭代来处理多个参考文献条目中的多个作者。这也具有挑战性，因为 PBD 系统必须在文本中保持某个可靠的参考点，而名称的各个部分正在被移动。

此任务表明，学习特殊情况而非一般模式具有优势。为名称制定一般语法是一项艰巨的任务（考虑必须包含“Tupou IV”、“Cher”、“H.D.”和“Fr. Jean-Pierre de la Roche, S.J., Ph.D.”等各异的名称）。一般化模式可能会将“H.D.”和“S.J.”归类为需要姓氏来完成的首字母缩写，但前者是某人的全名（专业名称），后者指某人的职业。“IV”不是首字母缩写的变体形式。“Cher”是一个完整的名称。学习系统过度概括太容易了，而用户预料特殊情况又太困难。

由 Richard Potter 贡献

## 现实基础功能

在 Macintosh 上运行的 Microsoft Word 4.0 最可能有用的功能是：

- 选择位置或文本范围
- 插入 / 删除字符
- 粘贴

## 任务描述

当用户选择一组单词并将其粘贴到另一个句子中时，有时需要调整新粘贴文本前后的空格数量，以确保单词之间只有一个空格分隔。标点符号引入了特殊情况，因为单词与其后的逗号或句号之间不应有空格。

任务是适当调整用户粘贴文本字符串后的空格数量。假设逗号和句号是唯一的特殊情况。粘贴的文本可能包含额外的空格，但不会包含部分单词。

## 示例数据

| 粘贴 "good" | 在第 1 个位置 | "We need more movies." |
| :--- | :--- | :--- |
| 粘贴 "good " | 在第 1 个位置 | "We need more movies." |
| 粘贴 "more good " | 在第 1 个位置 | "We need movies." |
| 粘贴 " more good " | 在第 1 个位置 | "We need movies." |
| 粘贴 "good movies " | 在第 1 个位置 | "We need more." |
| 粘贴 " good movies" | 在第 1 个位置 | "We need more." |

所有这些都应生成 “We need more good movies.”

## 有趣之处

此任务之所以有趣，是因为它是一项大多数人都能产生共鸣的简单现实任务，但又足够复杂，包含一些可能难以演示的特殊情况。Word 4.0 没有标记或书签功能，因此 PBD 系统必须以某种方式跟踪新粘贴文本的开头和结尾。





由 Richard Potter 贡献
参见第 17 章，触发器；另参见本附录中的分析

## 实际的基础功能

### 在 Macintosh 上运行的 MacDraw II

最可能有用的功能是：

- 根据左上顶点和右下顶点创建圆角矩形
- 选择对象
- 将所选对象向后移动一个位置
- 移动所选对象的控点

## 任务描述

MacDraw II 可以创建文本字段，也可以创建圆角矩形，但无法让圆角矩形的大小和位置自动调整以适应文本字段的大小和位置。

任务是创建一个略大于给定文本字段的圆角矩形，并将其放置在环绕文本字段的位置。

## 有趣的方面

一位实验室同事发现，在使用 MacDraw II 制作用户界面设计原型时，手动执行此任务非常繁琐，因此决定使用包裹在圆角矩形中的文本字段来表示按钮。

![](img/51caaf34f55bf35295cd6b52b928f8ff_603_0.png)

## MatchTool 2 自动化“圆角矩形包裹”任务

### 搜索

![](img/51caaf34f55bf35295cd6b52b928f8ff_604_0.png)

### 替换

![](img/51caaf34f55bf35295cd6b52b928f8ff_604_1.png)

显示了搜索和替换窗格的内容。为了使图形不那么杂乱，仅显示与文本和矩形右上顶点相关的约束。其他顶点上存在对称约束，总共 12 个约束。

由 David Kurlander 分析
任务由 Richard Potter 提出
参见第 12 章，Chimera；第 15 章，通过示例的宏；以及 [Kurlander 92b]；本附录中描述了该任务

## 演示场景

执行此任务时，我们使用 MatchTool 2，它在第 12 章中简要描述，在 [Kurlander 92b] 中有更详细的描述。在搜索窗格中，我们输入任意文本，并且仅在搜索列中检查对象类属性，以便场景中的任何文本字符串都被视为有效匹配。

接下来，我们将搜索窗格中的文本复制到替换窗格，并在其周围放置一个圆角矩形。当矩形首次添加到场景时，它出现在文本上方，因此我们执行一个命令来更改重叠顺序。

接下来，我们在替换窗格中为两个对象添加几何约束，以精确调整矩形相对于文本的几何形状。由于在向文本添加后续约束时文本不应移动，我们在文本的所有顶点（通常称为控点）上放置固定位置约束。接下来，我们在矩形的每个顶点与文本的对应顶点之间添加距离约束。最后，我们在矩形的每个顶点与文本的任意两个顶点之间添加角度约束。例如，我们在矩形的两个右上顶点、文本的右上顶点和文本的左上顶点之间创建一个 135 度角度约束。

此约束集合完全指定了文本与新矩形之间所需的边距和方向。我们在替换列中检查约束，以便 MatchTool 2 在替换过程中仅更改受约束的几何形状，并添加受约束到现有对象的新对象（在此例中，添加的是矩形）。

现在已定义搜索和替换模式，以匹配任何文本并在其周围放置圆角矩形。本可以选择其他几个不同但语义等价的约束集。用户可以在场景中的任何位置或特定位置调用此新定义的替换。此规则可以保存在存档中以供将来使用。

## 场景组件的贡献

场景的各种组件都有助于自动化此任务：

- 应用程序的基础功能 (Chimera)
  - 创建文本和矩形的命令
  - 创建搜索和替换示例的命令（可以在 MatchTool 的编辑器面板中绘制，或从另一个场景复制）
  - 添加和求解约束的组件（这可以由 PBD 系统提供，但位于 Chimera 中，因为它在普通编辑过程中很有用）

- PBD 系统的基础功能
  - 搜索与一组图形或几何属性匹配的对象
  - 使用新值替换指定的属性集

- 用户的贡献
  - 绘制或复制示例搜索和替换对象，可能带有约束
  - 声明这些对象的哪些属性是重要的
  - 设置搜索和替换参数以控制匹配和替换过程的细节
  - 指定搜索位置

- PBD 系统与应用程序之间的通信
  - 在搜索和替换期间，MatchTool 2 读取三个图形编辑器的显示列表：搜索窗格、替换窗格和主编辑器
  - 在替换期间，MatchTool 2 调用编辑器方法来更改主编辑器场景中对象的属性、添加新对象和删除现有对象；它还可以调用编辑器方法来添加或删除约束，并求解约束系统

- PBD 系统用于指导任务所需的用户界面功能
  - 两个图形编辑器窗格，用于包含搜索和替换示例对象
  - 两列复选框，用于指定搜索和替换对象的哪些属性是重要的
  - 各种其他小部件，用于设置搜索和替换参数

## 经验教训

与使用触发器执行此任务相比（见下文），基于约束的方法的缺点是应用程序和 PBD 扩展机制必须更紧密地耦合。然而，它具有对屏幕状态（背景颜色、屏幕上的文本位置、附近对象）不那么敏感的优势，并且可以在任何旋转下将圆角矩形放置在文本周围，方向与文本相同。

对用户来说，最困难的挑战是弄清楚在替换模式中实例化哪组约束。不需要第一次就做对，因为可以轻松地对模式进行实验，并对其进行渐进式修改。

如第 12 章所讨论，相同的一般机制可用于查找所有近似连接的线条并将其连接起来。其他地方描述的其他示例 [Kurlander 92b] 显示了此技术如何使近似与圆相切的线条精确相切，通过拼接圆弧来圆化折线的角，并美化粗略绘制的房屋插图。

由 David Kurlander 分析
任务由 Richard Potter 提出
参见第 12 章，Chimera；第 15 章，通过示例的宏；本附录中描述了该任务

## Chimera 的通过示例的宏功能自动化“圆角矩形包裹”任务

使用 Chimera 编辑器，“圆角矩形包裹”任务可以以第二种方式自动化。这种替代方法依赖于 Chimera 的通过示例的宏功能和命令序列的可编辑图形历史表示。通过示例的宏功能可以在 Chimera 中无需修改即可执行此任务，但假设的基础功能与任务描述中略有不同，因为假设了对齐线和吸附拖动功能。因此，此分析表明，如果 MacDraw II 包含具有 Chimera 通过示例的宏功能能力的 PBD 组件，并且 MacDraw II 包含对齐线和吸附拖动功能，那么它可以允许用户自动化“圆角矩形包裹”任务。

## 演示场景

最初，我们在示例上执行该任务。我们创建一个文本字符串，并选择它以生成距离对齐线。这些线是一种绘图工具，用于与吸附拖动用户界面技术 [Bier 86] 配合进行精确定位。由于我们希望框与文本之间有 1/4 英寸的边距，我们在所选文本边缘 1/4 英寸处创建一组对齐线。绘图光标被这些线吸引，更甚于多条线的交点。我们使用这些线绘制一个圆角框，从而赋予其所需的边距。接下来，我们选择框，并执行一个命令将其移动到文本下方。

完成此初始示例后的一段时间，我们意识到先前执行的步骤可以封装成一个有用的宏。我们打开一个图形历史窗口，然后查找并选择相关面板。接下来，我们执行一个命令来生成包含这些面板的宏生成器窗口。

我们希望该字符串作为宏的参数，因此我们使面板可编辑，选择该字符串，为其命名，并执行一个使其成为参数的命令。一个面板出现在宏生成器窗口的开头，显示参数声明。以类似的方式，我们从指定了 1/4 英寸边距的历史面板中选择小部件，并将此边距值也设为参数。





参数规范是将宏推广到其他上下文中的一个步骤，但可能还需要进一步推广。我们现在可以调用宏，系统会自动为每个命令假设一个最可能的推广。或者，我们可以选择面板，查看其默认推广，并更改它们。在此示例中，Chimera 在无需用户干预的情况下推断出预期的推广。

现在我们可以为宏命名、保存它，并在其他地方调用它。当宏被调用时，会生成一个窗口来提示用户输入参数。我们选择一个新字符串和边距宽度作为参数，宏在新示例上正确执行。

![](img/51caaf34f55bf35295cd6b52b928f8ff_608_0.png)

将圆角矩形包围在文本字段周围的宏的图形表示。前两个面板显示参数声明，其余面板说明宏操作。

## 场景组件的贡献

场景的各种组件有助于自动化此任务：

- 应用程序（Chimera）的基本功能
  - 创建文本和圆角矩形的命令
  - 对齐线和吸附拖动
  - 更改重叠顺序的命令
- PBD 系统的基本功能
  - 使历史记录可编辑的命令，允许将面板中的对象和值选择为参数
  - 推断最可能推广的组件
  - 用于选择推广的文本属性表
  - 用于命名、保存和调用宏的机制
- 用户的贡献
  - 在示例上执行步骤
  - 从历史记录中选择要包含在宏中的命令
  - 指定宏的参数
  - 覆盖默认推广（如有必要）
  - 命名、保存和调用宏

### PBD 系统与应用程序之间的通信

最初，宏的步骤在编辑器中演示，无需 PBD 系统干预。应用程序自身的撤销/重做组件记录表达式，以便从任何应用程序状态移动到下一个状态，并返回。PBD 系统可以结合应用程序使用这些表达式，在宏执行期间的任何时点重新创建应用程序状态的临时副本。在宏的每个步骤中，PBD 系统都会检查此应用程序状态和已执行的命令，以推断最可能的推广。

### 指导任务所需的 PBD 系统用户界面功能

PBD 系统允许用户从图形历史记录中选择要合并到宏中的命令。宏生成器窗口的面板可以设置为可编辑。这样可以更改历史记录中的命令，还可以将面板中的对象选择为参数。PBD 系统可以为每个面板生成属性表，以传达其推断的推广，并允许用户更改它（尽管此功能在此任务中未用到）。

## 经验教训

此方法的优缺点与使用基于约束的查找和替换类似：屏幕状态的细节不会干扰宏，但是扩展机制和应用程序必须更紧密地集成。

在演示任务时，我们使用了对齐线。这使得圆角矩形相对于文本的定位在 PBD 系统需要推广操作时变得明显。在此示例中，我们将对齐线用作一种工具。使用工具使意图明确的方法在第 7 章中进行了探讨。在使用 Chimera 的过程中，我们发现对齐线在宏规范中特别有用，原因有四点：

1. 它们在编辑中很有用；人们无需仅为了 PBD 而学习其用法。
2. 有几种不同类型的对齐线，按斜率、角度或距离参数化。这些参数可以作为宏的参数。例如，上面我们使用了 1/4 英寸距离线来创建此大小的边距，后来我们指定此测量值作为宏的参数之一。
3. 大多数对齐线长度无限，因此演示期间使用的工具将处理执行期间遇到的新上下文。
4. 由于对齐线是测量工具，它们可以轻松生成精确尺寸。通常，构建具有精确测量值的场景对象需要付出更多努力。

但是，对齐线不能以任何形状创建，因此它们不能始终替代场景对象作为工具。

分析者：Richard Potter
任务：Richard Potter
参见第 17 章，Triggers；
该任务在本附录中描述

以下是关于 Triggers 如何自动化“将圆角矩形包围”任务的分析。Triggers 无需修改即可自动化此任务，因为它可以通过读取 Macintosh 显示屏的像素并向 MacDraw II 发送用户界面事件来与 MacDraw 通信。分析表明，应用程序无需修改即可作为新自动化的基础，但也显示了 Triggers 用户界面可以改进的几个地方。

## 演示场景

关于用户如何使用 Triggers 编程此任务的详细场景在第 17 章中给出。基本策略是利用 MacDraw II 会用灰色框勾选选定文本字段的事实。通过搜索此框的碎片，Triggers 的像素模式匹配可以确定灰色框左上角和右下角的位置。可以使用相对于这些位置定义的鼠标操作创建大小合适的圆角矩形。

## 场景组件的贡献

场景的各种组件有助于自动化此任务：

- 应用程序的基本功能
  - 在显示的文档上创建圆角矩形，其左上角和右下角通过鼠标拖动在屏幕坐标中指定，并且
  - 在选定文本字段周围绘制灰色框
- PBD 系统的基本功能
  - 在显示器的矩形区域中搜索矩形像素模式
  - 模拟鼠标操作和按键
- 用户的贡献
  - 构思设备级算法，该算法可以将文本字段的像素表示转换为创建圆角矩形的鼠标操作
  - 显式记录算法中的所有步骤
  - 在运行 Triggers 程序之前，确保文本字段已选中且鼠标光标位于文本字段边界框内
- PBD 系统与应用程序之间的通信
  - Triggers 从计算机显示器输入像素
  - Triggers 输出按键、鼠标移动、单击和拖动，MacDraw II 将其解释为用户操作
- 指导任务所需的 PBD 系统用户界面功能
  - 像素模式匹配的规范
  - 按键、鼠标移动、单击和拖动的规范

## 经验教训

此分析中最值得注意的一点是，Triggers 可以在不修改 Triggers 或 MacDraw II 的情况下自动化此任务。

指定算法中最糟糕的部分是放置定义像素模式和搜索区域的矩形。总共需要放置八个矩形，因此任何减少放置这些矩形繁琐程度的方法都将是 Triggers 的重大改进。

设备级算法足够强健可以使用，但在多个方面存在局限性。整个文本字段必须一次性出现在屏幕上，这不是什么大问题。文本字段周围的背景必须是白色，这更成问题。此外，文本字段周围的灰色线条可能与文本字段的边界框混淆。此分析未探讨什么类别的用户可以创建如此复杂的设备级算法这一重要问题。





Contributed by David Maulsby

See also the “重新路由” task in this Appendix

## 现实的基本功能

Canvas 3 or MacDraw II running on Macintosh

Adobe Illustrator 3 running on PC or Macintosh

Only basic objects (boxes) and functions (select and set fill pattern) are needed.

## 任务描述

You have made a wallpaper design consisting of X shapes, as shown in the figure. You want to blacken all the squares on the diagonal from the upper left to lower right, except for the one at the center, which is changed to white.

## 有趣的方面

This task seems rather hard to program without PBD, unless you can make some strong assumptions about where Xs are located and how squares are spaced within them. The task may well prove difficult for PBD users to program. The PBD system must learn to identify the end of a chain of boxes, otherwise it may recolor a gray box in the opposite diagonal of another X. It must single out the center square, which is a member of two diagonal chains, or a box with four other boxes nearest to it; either of these patterns is non-trivial to derive from conventional representations of graphical objects.

## Xs

![](img/51caaf34f55bf35295cd6b52b928f8ff_613_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_613_1.png)

Sample of data for the “Xs” task. The desired result is at the bottom.

# 术语表

Brad A. Myers
和
David Maulsby

One of the subgroups at the Programming-by-Example workshop was devoted to the topic of terminology. The members of this group were:

- Brad Myers
- David C. Smith
- David Kurlander
- Richard Potter

Our charter was to try to come to agreement on definitions for the various words associated with this area. Unfortunately, we were unable to always agree on definitions, but for the most part, the list below (in alphabetical order), is a consistent set of definitions. For more discussion of the terms related to user interface software, see [Myers 89a]. For more discussion of the terms related to visual programming, see [Myers 90a].

Terms in bold are cross-references to other terms in the glossary.

**溯因推理** — reasoning from an effect to its cause. If some theory states “if A then B” (A causes B) and you know B, then by abduction you infer A. Although logically invalid, abduction proves very useful in the real world, for instance when a doctor diagnoses a disease from symptoms. Generalization is a form of abduction, where the target concept is the diagnosis and the observed attributes of examples are the symptoms. From Ian Witten.

**活动值** — Active values are variables that can hold values, but also call an associated action when the value changes. This action might update other values or graphics that depend on the value.

**应用程序** — A term used to refer to a commercially available program on a personal computer. For instance, WORD, HyperCard, and FrameMaker are “applications”.

**应用领域** — Types of application programs. For instance, word processing, page layout, and spreadsheets are “application domains”.

**自动编程** — An old term for any software system that generates code from high-level specifications. This is a category of artificial intelligence (AI) research, and includes PBE interfaces that generate programs from examples of input and output or traces of an execution.

**偏差** — A machine learning term for the means by which a learning system chooses one generalization as opposed to others. A great many generalizations may cover a given set of examples. Trivial criteria such as choosing the most specific or most general description are useless by themselves (the most specific is just the list of **正例** already observed, and the most general is the complement of the **负例** observed), so additional biases are needed for effective learning. Bias may be implicit in a learning algorithm or explicitly stated in rules. Three kinds of bias are **特征**, **语法**, and **偏好排序**. An important point about bias and PBD is that biases designed for data descriptions, actions and control flow help the system infer them more efficiently, but limit what can be learned. Nonetheless, PBD systems can learn procedures that implicitly define concepts they cannot learn explicitly.

**基于案例的学习** — A kind of similarity-based learning in which new examples are matched against standard examples, called “cases” or “exemplars,” rather than against abstract concepts. If a given example is not sufficiently like some stored case, it is remembered as a new case.

**漫画条程序** — see Graphical Histories.

**概念** — The definition of a type of objects or events. A concept has an intensional definition (a generalization that states membership criteria), and an extension (the set of its instances).

**合取范式** — Data descriptions comprising a conjunction of features (the most common form used in PBD). A system with a conjunctive bias generalizes by finding the features common to all examples.

**合取范式 (CNF)** — Data descriptions comprising a conjunction of disjunctions of features, such as “(red or blue) and (circle or triangle).”

**约束** — Relationships among objects that are declared once, and then maintained automatically by the system. For example, there might be a constraint that a line is attached to a circle, and then whenever either is moved, the system will move the other. In some systems, such as Peridot, constraints are guessed from examples.

**上下文** — Information about the state of an application at a given time. For instance: The current event is “Copy Text”. The current selection is “involvement in”, which is words 5 and 6 of line 12 of paragraph 4 of the document “Management Principles”. The word before the current selection is “maintain”. The “Page Layout View” option is currently selected. The current font is 14 pt. Times. The current time is “16:22:08 11/28/92”.

**数据描述** — An intensional (descriptive) specification for a data object. A data description describes an object by its characteristics, such as its name, location, or contents; it does not refer to the object directly. In a direct manipulation system, most objects are referenced extensionally (directly), not descriptively. When a program is recorded by demonstration in a direct manipulation system, the user's reasons for choosing various data objects are not normally communicated to the system. However, if the system provides data descriptions, the user can use them to specify how the data objects were chosen. When the recorded program is run, its data descriptions are used to find objects that match the descriptions given by the user.

**演示式界面** — Demonstrational interfaces allow the user to perform actions on concrete example objects (often, by direct manipulation), while constructing an abstract program. As defined by Myers, this includes Programming by Example and Programming with Example, as well as interfaces that do not support programming.

**演示式编程** — Creating programs using demonstrational techniques. The title of this book uses “Demonstrational Programming” to mean any demonstrational interface, as defined above.

**析取范式 (DNF)** — Data descriptions comprising a disjunction of conjunctions of features, such as “all text with (pointsize=12 and font=Times) or (pointsize=10 and font=Helvetica).” Each conjunction (in parentheses) is called a “disjunct.” This is the most general logical form of data description, because a DNF can describe any subset of the universe of objects implied by a given feature bias. The number of DNF’s is exponential and so finding the simplest DNF is intractable, but greedy polynomial learning algorithms, such as ID3 [Quinlan 86], can efficiently learn descriptions having more disjuncts than necessary.

**动态偏差** — Being able to change the bias in response to the current context, as when the user gives sufficient examples to warrant looking for relations among them, or when the user does an action or gives a verbal hint that suggests a class of features not currently being tested.





### **最终用户** — 应用程序的用户。通常，该术语意味着该人不是计算机程序员。将计算机作为日常生活或日常工作一部分的人，但对计算机本身（*本身*）不感兴趣。

### **最终用户编程（EUP）** — 当最终用户（未必学习过如何使用常规编程语言编写代码）编写计算机**程序**时。示例包括编写公式和宏的电子表格用户。另请参阅*扩展语言*。

### **基于示例的编程** — Myers 用于指代通过使用示例数据来支持编程的系统的术语。这与常规测试和调试不同，因为示例是在代码开发*期间*使用的，而不仅仅是在代码完成后使用。另一个区别是，这不包括用户编辑示例代码的系统，因为基本上所有编程都是通过编辑现有代码来完成的。其他人使用术语**按示例编程**来指代所有基于示例的编程系统。

### **示例** — 程序操作的数据，但这些数据*也*代表更广泛的数据类别。因此，重要特征在于程序对示例执行操作，并且示例可以**泛化**为变量。

### **基于解释的学习** — 通过使用背景知识来识别重要特征，将单个示例概括。有时也称为“基于解释的概括”。尽管该术语是为具有强领域理论的系统而创造的（可以从中推导出概括），但一些研究人员在谈论具有弱理论的系统时也使用它（即许多 PBD 系统使用的那种概括启发式）。

### **扩展语言** — 用户用于更改系统操作和/或用户界面的语言。例如，AutoCad 具有用于扩展的嵌入式 Lisp 语言，而适用于 Windows 的 Microsoft Word 具有嵌入式 Basic 语言。一些扩展语言使用*程序演示编程技术*，以便用户不需要学习常规编程语言。

### **特征偏差** — 机器学习术语，指系统可用于构建泛化概念的属性词汇；有时也称为“概念偏差”或“词汇偏差”。例如，图形 PBD 系统可能会形成引用对象之间触摸关系的概括，但不引用对象部分的特定 (x,y) 坐标，也不引用从中派生的特征，例如高度和宽度。其偏差仅限于对象类型和触摸关系。其他特征（例如高度）将不得不通过测试触摸关系的过程来隐式表示。

### **反馈** — 系统对用户操作的响应。在演示式界面中，通常需要反馈来向用户展示系统推理的结果，以便用户可以检查系统正在做什么。反馈可以有多种形式，包括对话框、问答、程序代码、动画和声音。

### **查找并执行** — 演示式界面，其主要机制是系统通过匹配找到合适的位置，然后在那里执行操作。出自 Maulsby 和 Potter。

### **概括** — 在演示式系统中，将使用示例创建的代码转换为抽象的过程，以便代码可以与不同的值一起使用。这包括用变量替换特定示例值、查找循环和条件语句等。概括是演示式系统的主要挑战，可以由用户执行，也可以由系统使用智能自动执行。

### **图形历史记录** — 一种图形技术，用于表示计算机程序中用户的先前操作，例如图形编辑器。由于这些显示场景之间的变化，它们有时被称为漫画条程序。“序言”是采取操作之前的场景，“结语”显示操作的结果。出自 Kurlander。

### **猜测** — 当系统使用启发式来选择选项时，用户可能会觉得计算机在猜测。有些人反对在计算机上使用“猜测”这一术语，因为计算机始终执行确定性算法。

### **启发式** — 一种使用规则选择最合适解决方案的问题解决技术。使用启发式的界面在给定相同命令时，可能会对不同数据执行不同操作。所有使用启发式的系统都被归类为智能系统。

### **推理** — 计算机尝试从示例中确定适当概括的过程。这使用启发式，也称为猜测。

### **输入-输出示例编程** — 某些基于示例的编程只查看执行的输入和输出，并从中推导出程序，这与基于跟踪的示例编程（查看用户操作的跟踪）不同。也称为“从输入/输出示例中概括”。

### **可教系统** — 智能界面，可从演示和其他指令（例如指向和口头提示）中进行概括，这些指令有助于指导或消除推理。

### **智能界面** — 当系统使用启发式或内置知识来影响其对用户输入的响应时。包括自然语言界面、专家系统和使用推理的按示例编程系统。

### **即时编程** — 用户在执行其他任务时根据需要创建程序。出自 Potter。

### **从单个示例学习** — 另见基于解释的学习。

### **从多个示例学习** — 另见基于案例的学习和基于相似性的学习。

### **学习** — Simon 将学习定义为系统中导致随时间推移在以前完成的类似任务上性能提高的变化。词典定义是通过学习、经验或教学来获取知识或技能。计算机系统是“学习”还是仅仅“诱导概括”通常是一个争论话题，因为典型的概括过程和概念表示过于简单且脆弱。Simon 的定义似乎暗示持续、累积的改进是检验标准，而词典则暗示所应用的背景知识的广度和深度以及从各种输入中学习的能力。

### **宏** — 在程序演示编程的上下文中，这通常指通过记录用户执行操作时创建的任何过程。与常规计算机科学定义不同，此处的使用不一定暗示过程的执行方式（是使用文本替换内联扩展还是作为函数调用）。

### **匹配** — 将示例归类于同一概念下。“聚类”是将示例与其他示例匹配以形成新概念。“分类”是将示例与概括匹配，以查看它们是否被其涵盖。“概括”是修改概念，使其同时匹配新示例和先前示例。“特化”是修改概念，使其不匹配负示例。

### **负示例** — 目标概括*不应*涵盖的事物。

### **新的有益自动化** — 以前由人类完成的任务现在由计算机执行。出自 Potter。

### **正示例** — 正在学习其描述的集合（数据类型）的成员；目标概括应涵盖的事物。

### **偏好排序偏差** — 机器学习术语，指根据启发式规则对备选概括进行排序，以便最可能正确的概括可能首先被尝试。偏好排序的一种简单形式是向给定上下文中观察到的特征附加显著性或频率度量；在**推理**时，系统会选择实际观察到且度量最高的特征。例如，如果用户的操作是将当前选定文本的样式更改为粗体，那么选择该文本的高度可能原因是其样式，因此在提出概括时，应优先考虑此特征而非其他特征。

### **程序可视化** — 使用图形使程序更易于理解。这与**可视化编程**不同，因为在后者中，程序是以图形方式创建的，但在程序可视化中，程序以常规的文本方式创建，随后使用图形来展示其工作原理。

### **程序** — *程序*通常定义为“由计算机执行的一系列指令”，因此任何执行用户操作的系统都可以被视为可编程的。但是，为了本书的目的，对系统的可编程性进行描述是有用的。因此，Myers 将*可编程*定义为包括处理变量、条件语句和迭代能力的系统。请注意，仅将界面用于*输入*或定义程序是不够的，因为这将包括所有文本编辑器。界面本身必须是可编程的。这一区别并不特别容易做出，并且可能会就某个特定系统是否应称为可编程存在争论。

### **程序演示编程（PBD）** — 与**按示例编程**同义。在 Myers 的术语中，与*基于示例的编程*相同。

### **直接操作编程** — 当用户可以通过直接操作屏幕上的（通常是图形的）对象来构建程序时。示例包括允许创建对话框的界面构建器、不使用脚本时的 HyperCard，以及大多数**按示例编程**系统。PDM 和 PBE 之间的区别在于，在 PDM 中，被操作的对象可能是实际组件的



该程序，而非代表更一般概念的示例。
出自 D. C. Smith。

**基于示例的编程（PBE）** — 当程序通过使用示例创建时。示例作为抽象的占位符。Myers 希望将此术语仅限于具有推理功能并允许最终用户创建真正程序的系统，但这将排除 Pygmalion 和 SmallStar，它们常被归类为 PBE（包括其作者自己），因此其他人倾向于使用更一般的定义。

**基于排练的编程** — 当通过展示其中对象应该做什么来创建程序时。与基于示例的编程类似。出自 Gould 和 Finzer。

**基于示例的程序** — 这些是不使用推理的基于示例的程序。出自 Myers。

**排练** — 参见基于排练的编程。

**脚本语言** — 一种为特定应用领域设计的编程语言。该语言包含用于引用领域中对象的名词，例如“按钮”、“单元格”和“作者”。通常，脚本语言的语法比 C 等编程语言更简单，编程结构更少。

**基于相似性的学习** — 通过寻找正例中共有且能将其与负例区分开来的特征，从多个示例中诱导出泛化规则。

**句法偏差** — 机器学习术语，用于限制概念描述中可使用的句法形式或逻辑运算符；有时也称为“逻辑偏差”。此类限制限制了需要搜索的泛化版本空间。对于数据描述而言，最重要的是合取式、合取范式和析取范式。

**目标泛化** — 系统 supposed to acquire 的正确（或近乎正确）描述。

**工具包** — 可用于创建用户界面软件的过程集合。“演示式工具包”将有助于创建演示式界面软件。

**基于跟踪的示例编程** — 一种基于示例的编程形式，其中通过保存用户在处理示例时的操作跟踪来创建程序，与输入/输出基于示例的编程相对。出自 Maulsby。

**用户界面开发环境** — 帮助创建其他软件程序用户界面的软件程序。有时这些使用演示式技术。

**用户界面管理系统（UIMS）** — 有些人使用此术语表示与用户界面开发环境相同的含义，但它实际上是指同时管理用户界面的开发和运行时操作的系统。

**版本空间** — 机器学习术语，指迄今所见示例的所有备选概念描述；即，对正例成立且对负例不成立的描述。

**可视化编程** — 通过使用图片创建程序。基于示例的程序有时使用可视化语言表示。

**可视化外壳** — 操作系统的直接操作界面。示例包括施乐 Star 界面和 Apple Macintosh 上的 Finder。有时称为“桌面”。

# Bibliography

- [Abbot 84] Abbot E., 《平面国：多维度奇谈》, Signet Classics, New York, 1984.
- [Abelson 80] Abelson H. 和 di Sessa A., 《海龟几何》, MIT Press, Cambridge, MA, 1980.
- [Abelson 87] Abelson H. 和 di Sessa A., “Boxer：可重构的计算介质,” 《计算机协会通讯》, Vol. 29, No. 9, 1987 年 9 月, pp. 859 - 868.
- [Affinity 91] Tempo II Plus, Affinity Microsystems Ltd., Boulder, CO, 1991.
- [Agre 88] Agre P., “日常生活的动态结构,” 技术报告第 1085 号, 人工智能实验室, 麻省理工学院, 1988.
- [Anderson 80] Anderson B., “未来之家的编程,” 《人机研究国际期刊》, Vol. 12, No. 4, 1980 年 5 月, pp. 341 - 365.
- [Andreae 77] Andreae J., 《与可教机器共思》, Academic Press, London, 1977.
- [Andreae 85] Andreae P., “有理由的泛化：从示例中获取程序,” 博士论文, 电气工程与计算机科学系, 麻省理工学院, 1985.
- [Angluin 83] Angluin D. 和 Smith C., “归纳推理：理论与方法,” 《ACM 计算机调查》, Vol. 3, No. 15, 1983 年 9 月, pp. 237 - 269.
- [Apple 85] Apple Computer Inc., 《Macintosh 内幕》, 第 2 卷, Addison-Wesley, Reading, MA, 1985.
- [Apple 86] Apple Computer Inc., 《Macintosh 内幕》, 第 4 卷, Addison-Wesley, Reading, MA, 1986.
- [Apple 91] Apple Computer Inc., 《Macintosh 内幕》, 第 6 卷, Addison-Wesley, Reading, MA, 1991.
- [Arent 89] Arent M., Vertelney L. 和 Lieberman H., “寻找界面的两个学科：对设计问题的反思,” 《人机交互界面设计艺术》, Laurel B. 编, Addison-Wesley, Reading, MA, 1989, pp. 45 - 55.
- [Arnheim 71] Arnheim R., 《视觉思维》, 加州大学出版社, Berkeley, CA, 1971.
- [Articulate 90] Voice Navigator: 快速入门, 说明书, Articulate Systems Inc., Cambridge, MA, 1990.
- [Asente 87] Asente P., “使用过程表示编辑图形对象,” 研究报告第 87/6 号, 西部研究实验室, 数字设备公司, 1987.
- [Attardi 82] Attardi G. 和 Simi M., “扩展基于示例的编程能力,” 《办公信息系统会议论文集》, ACM, Philadelphia, 1982 年 6 月, pp. 52 - 66.
- [Baecker 83] Baecker R. 和 Marcus A., “关于增强计算机程序源代码界面,” 《计算机与人机交互会议论文集》, San Francisco, 1983.
- [Baecker 91] Baecker R., Small I. 和 Mander R., “让图标活起来,” 《CHI '91 论文集》, ACM, New Orleans, 1991 年 5 月, pp. 1 - 6.
- [Baltes 92] Baltes J., “学习析取字符串概念的对称版本空间算法,” 研究报告第 92/468/06 号, 计算机科学系, 卡尔加里大学, 1992.
- [Bannon 83] Bannon L., Cypher A., Greenspan S. 和 Monty M., “用户活动组织的评估与分析,” 《CHI '83 论文集》, ACM, Boston, 1983 年 12 月, pp. 54-57.
- [Bareiss 89] Bareiss R., 《基于范例的知识获取》, Academic Press, San Diego, 1989.
- [Barstow 79] Barstow D., 《基于知识的程序构造》, North-Holland, New York, 1979.
- [Barth 86] Barth P., “图形界面的面向对象方法,” 《ACM 图形学事务》, Vol. 5, No. 2, 1986 年 4 月, pp. 142 - 172.
- [Bauer 79] Bauer M., “基于示例的编程,” 《人工智能》, Vol. 12, No. 1, 1979 年 5 月, pp. 1 - 21.
- [Bell 90] Bell T., Cleary J. 和 Witten I., 《文本压缩》, Prentice Hall, Englewood Cliffs, NJ, 1990.
- [Bell 91] Bell B., Rieman J. 和 Lewis C., “图形化编程系统的可用性测试：编程演练中我们遗漏的事项,” 《CHI '91 论文集》, ACM, New Orleans, 1991 年 5 月, pp. 7 - 12.
- [Bier 86] Bier E. 和 Stone M., “吸附拖拽,” 《SIGGRAPH '86 论文集》, Vol. 20, No. 4, ACM, Dallas, 1986 年 8 月, pp. 233 - 240.
- [Biermann 72] Biermann A., “关于从样本计算中推导图灵机,” 《人工智能》, Vol. 3, No. 3, 1972 年秋季, pp. 181 - 198.
- [Biermann 76a] Biermann A., “自动编程方法,” 《计算机进展》, Rubinoff M. 和 Yovitz M. 编, Academic Press, New York, 1976, pp. 1 - 63.
- [Biermann 76b] Biermann A. 和 Krishnaswamy R., “从示例计算中构建程序,” 《IEEE 软件工程事务》, Vol. SE-2, No. 3, 1976 年 9 月, pp. 141 - 153.
- [Biermann 76c] Biermann A., “正则 LISP 程序及其从示例中自动合成,” 技术报告第 CS-1976-12 号, 计算机科学系, 杜克大学, 1976.
- [Biermann 77] Biermann A. 和 Smith D., “生成 LISP 代码的产生式规则机制,” 计算机科学系, 杜克大学, Durham, North Carolina, 1977.
- [Bolt 84] Bolt R., 《人机界面》, Lifelong Learning Associates, Berkeley, California, 1984.
- [Boring 79] Boring A., “Thinglab——面向约束的仿真实验室,” 技术报告第 SSL-79-3 号, 施乐帕罗奥尔托研究中心, 1979.
- [Boring 81] Boring A., “Thinglab（面向约束的仿真实验室）的编程语言方面,” 《ACM 程序设计语言与系统事务》, Vol. 3, No. 4, 1981 年 10 月, pp. 353 - 387.
- [Boring 86a] Boring A., “图形化定义约束,” 《CHI '86 论文集》, ACM, Boston, 1986 年 4 月, pp. 137 - 143.
- [Boring 86b] Boring A. 和 Duisberg R., “基于约束的用户界面构建工具,” 《ACM 图形学事务》, Vol. 5, No. 4, 1986 年 10 月, pp. 345 - 374.





- [Botzum 92] Botzum K., "Shell 程序的实证研究," 未发表文档, Bellcore, 1992.

- [Brand 87] Brand S., 《媒体实验室：在 MIT 发明未来》, 维京企鹅公司, 纽约, 1987.

- [Brondmo 90] Brondmo H. 和 Davenport G., "创建和查看弹性查尔斯," 《超文本：技术现状》, Intellect Ltd., 牛津, 1990.

- [Brown 68] Brown D. 和 Lewis J., "概念化的过程," 教育政策中心研究笔记 EPRC-6477-9/SRI 项目 6747, 斯坦福研究所, 斯坦福大学, 1968.

- [Brown 81] Brown P., "动态程序构建," 技术报告 No. STAN-CS-81-838, 计算机科学系, 斯坦福大学, 1981.

- [Brown 87] Brown P. 和 Gould J., "人们创建电子表格的实验研究," ACM 办公信息系统事务, 第 5 卷, 第 3 期, 1987 年 7 月, 第 258-272 页.

- [Bruner 66] Bruner J., 《走向教学理论》, 哈佛大学出版社贝尔纳普分社, 麻省剑桥, 1966.

- [Buchanan 76] Buchanan B. 和 Shortliffe E., 《基于计算机的医疗咨询：斯坦福的 MYCIN 实验》, 美国爱斯爱利文出版社, 纽约, 1976.

- [Buneman 79] Buneman O. 和 Clemons E., "高效监控关系数据库," ACM 数据库系统事务, 第 4 卷, 第 3 期, 1979 年 9 月, 第 368-382 页.

- [Burstall 76] Burstall R. 和 Darlington J., "开发递归程序的变换系统," DAI 研究报告第 19 号, 爱丁堡大学, 1976.

- [Buxton 83] Buxton W., Lamb M., Sherman D. 和 Smith K., "迈向全面的用户界面管理系统," SIGGRAPH 83 论文集, 第 17 卷, 第 3 期, ACM, 底特律, 1983 年 7 月, 第 35-42 页.

- [Carbonell 90] 《机器学习：范式与方法》, Carbonell J. 编, MIT Press, 麻省剑桥, 1990.

- [CESoftware 90] QuickKeys 2, CESoftware Inc., 艾奥瓦州西得梅因, 1990.

- [Charniak 85] Charniak E. 和 McDermott D., 《人工智能导论》, Addison-Wesley, 麻省雷丁, 1985.

- [Chakravarthy 92] Chakravarthy A., Haase K. 和 Weitzman L., "面向视觉语言的统一基于内存的表示," 第十届欧洲人工智能会议论文集, ECAI, 维也纳, 1992 年 8 月, 第 769-773 页.

- [Chang 90] 《可视编程系统原理》, Chang S. 编, Prentice-Hall, 新泽西州恩格尔伍德克利夫斯, 1990.

- [Clocksin 81] Clocksin, W. 和 Mellish, C., 《Prolog 编程》, Springer-Verlag, 柏林, 1981.

- [Cohen 89] Cohen L. 和 Manion L., 《教育研究方法》, 第三版, Routledge, 伦敦, 1989.

- [Cohn 88] Cohn R., "窗口系统的可编程命令语言," 技术报告 No. CMU-CS-88-139, 计算机科学系, 卡内基梅隆大学, 1988.

- [Coyne 89] Coyne R., Rosenman M., Radford A., Balachandran M. 和 Gero J., 《基于知识的设计系统》, Addison-Wesley, 麻省雷丁, 1989.

- [Cuff 80] Cuff R., "论偶然用户," 人机研究国际期刊, 第 12 卷, 第 2 期, 1980 年 2 月, 第 163-187 页.

- [Cunniff 87] Cunniff N. 和 Taylor R., "图形与文本表示：关于新手程序理解的实证研究," 程序员实证研究：第二届研讨会, Ablex, 新泽西州诺伍德, 1987, 第 114-131 页.

- [Curry 78] Curry G., "通过抽象演示进行编程," 博士论文, 技术报告 No. 78-03-02, 华盛顿大学西雅图分校, 1978.

- [Cutter 87] Cutter M., Halpern B. 和 Spiegel J., MacDraw, Apple Computer Inc., 加利福尼亚州库比蒂诺, 1987.

- [Cypher 86] Cypher A., "用户活动的结构," 《以用户为中心的系统设计》, Norman D. 和 Draper S. 编, Lawrence Erlbaum Associates, 新泽西州希尔斯代尔, 1986, 第 243-263 页.

- [Cypher 90] Cypher A., "管理琐事," 《人机交互界面设计的艺术》, Laurel B. 编, Addison-Wesley, 麻省雷丁, 1990, 第 155-160 页.

- [Cypher 91a] Cypher A., "Eager：通过示例编程重复性任务," CHI '91 论文集, ACM, 新奥尔良, 1991 年 5 月, 第 33-39 页.

- [Cypher 91b] Cypher A., "定制应用程序," 莫斯科人机交互国际研讨会论文集, ICSTI, 莫斯科, 1991 年 8 月, 第 152-157 页.

- [Darragh 92] Darragh J. 和 Witten I., 《反应式键盘》, 剑桥大学出版社, 纽约, 1992.

- [de Raedt 89] de Raedt L. 和 Bruynooghe M., "迈向友好的概念学习者," 第十三届国际人工智能联合会议论文集, IJCAI, 罗马, 1989 年 8 月, 第 849-854 页.

- [Degen 92] Degen L., Mander R. 和 Salomon G., "使用音频：集成个人录音机和桌面计算机," CHI '92 论文集, ACM, 加利福尼亚州蒙特雷, 1992 年 5 月, 第 413-418 页.

- [Dennett 87] Dennett D., 《意向立场》, MIT Press, 麻省剑桥, 1987.

- [Faught 80a] Faught W., Waterman D., Klahr P., Rosenschein S., Gorlin D. 和 Tepper S., "EP-2：示范性编程系统原型," 研究报告 No. R-2411-ARPA, 兰德公司, 1980.

- [Faught 80b] Faught W., "示范性编程的应用," 全国计算机会议 '80 论文集, AFIPS, 加利福尼亚州安纳海姆, 1980 年 5 月, 第 459-464 页.

- [Fineblum 91] Fineblum M. 和 Lieberman H., "基于分镜的编程工具," CHI '91 短报告, ACM, 新奥尔良, 1991 年 4 月.

- [Finzer 84] Finzer W. 和 Gould L., "通过排练编程," BYTE, 第 9 卷, 第 6 期, 1984 年 6 月, 第 187-210 页.

- [Fisher 87] Fisher D., "通过概念聚类进行知识获取," 技术报告 No. 8722, 信息与计算机科学系, 加州大学欧文分校, 1987.

- [Fisher 92] Fisher G. 和 Busse D., "向演示式界面构建器添加基于规则的推理," 用户界面软件与技术研讨会论文集, ACM SIGGRAPH, 加利福尼亚州蒙特雷, 1992 年 11 月, 第 89-97 页.

- [Foley 86] Foley J. 和 McMath C., "动态过程可视化," IEEE 计算机图形学与应用, 第 6 卷, 第 2 期, 1986 年 3 月, 第 16-25 页.

- [Frankston 80] Frankston R., "VisiCalc：可见计算器," 第 73 届 Infotech 技术现状会议论文集, 苏黎世, 1980.

- [Fuller 86] Fuller N. 和 Prusinkiewicz P., "L.E.G.O. - 用于教授几何和计算机图形学的交互式图形系统," CIPS 论文集, 埃德蒙顿, 1986.

- [Fuller 88] Fuller N. 和 Prusinkiewicz P., "基于欧几里得构造的几何建模," 计算机图形学国际会议 '88 论文集, NCGA, 日内瓦, 1988 年 6 月, 第 379-391 页.

- [Fuller 89] Fuller I., "HP NewWave 环境概览," HP 期刊, 1989 年 8 月, 第 6-8 页.

- [Furnas 91] Furnas G., "理解图形界面的新图形推理模型," CHI '91 论文集, ACM, 新奥尔良, 1991 年 5 月, 第 71-78 页.

- [Gaines 76] Gaines B., "不确定性下的行为/结构变换," 人机研究国际期刊, 第 8 卷, 第 3 期, 1976 年 5 月, 第 337-365 页.

- [Gennari 90] Gennari J., Langley P. 和 Fisher D., "增量概念形成模型," 《机器学习：范式与方法》, Carbonell J. 编, MIT Press, 麻省剑桥, 1990, 第 11-61 页.

- [Gentner 83] Gentner D., "结构映射：类比的理论框架," 认知科学, 第 7 卷, 第 2 期, 1983, 第 155-170 页.

- [Gleicher 92] Gleicher M., "Briar-基于约束的绘图程序," SIGGRAPH '92 视频评论, 第 77 卷, 第 9 期, ACM, 1992.

- [Goguen 87] Goguen J., "通过通用示例进行编程," 第二届国际超级计算机会议, 第 1 卷, Kartshev L. 和 Kartshev S. 编, 国际超级计算机研究所 Inc., 纽约, 1987, 第 209-216 页.

- [Goldberg 83] Goldberg A. 和 Robson D., 《Smalltalk-80：语言及其实现》, Addison-Wesley, 麻省雷丁, 1983.

- [Goldberg 84] Goldberg A., 《Smalltalk-80：交互式编程环境》, Addison-Wesley, 麻省雷丁, 1984.

- [Gombrich 60] Gombrich E., 《艺术与幻觉》, Princeton University Press, 新泽西州普林斯顿, 1960.

- [Gould 82a] Gould J., Conti J. 和 Hovanyecz T., "使用模拟聆听打字机撰写信件," CHI '82 论文集, ACM, 马里兰州盖瑟斯堡, 1982 年 3 月, 第 367-370 页.

- [Gould 82b] Gould L. 和 Finzer, W., "TRIP 研究：一种用于动画时间-速率-距离问题的计算机系统," 人机研究国际期刊, 第 17 卷, 第 1 期, 1982 年 7 月, 第 109-126 页.

- [Gould 84] Finzer W. 和 Gould L., "通过排练编程," 研究报告 No. SCL-84-1, 施乐帕罗奥尔托研究中心, 1984.

- [Gourlay 86] Gourlay J., 《交互式音乐排版》, 俄亥俄州立大学, 俄亥俄州, 1986.

- [Green 75] Green C. 和 Barstow D., "关于自动程序综合的一些规则," 第四届国际人工智能联合会议论文集, IJCAI, 苏联第比利斯, 1975 年 9 月, 第 232-239 页.

- [Hadamard 45] Hadamard J., 《数学领域发明心理学》, Dover Publications, 纽约, 1945.

- [Halbert 80a] Halbert D., "面向非程序员的编程," 内部文档, 办公产品部, 施乐帕罗奥尔托研究中心, 1980.

- [Halbert 80b] Halbert D., "用户编程：Star 原型中的命令记录," 内部文档, 办公产品部, 施乐帕罗奥尔托研究中心, 1980.

- [Halbert 81] Halbert D., "通过示例编程的一个示例," 硕士论文, 加州大学伯克利分校, 1981.





- [Halbert 84] Halbert D., "通过示例编程," 博士论文, 加州大学伯克利分校电气工程与计算机科学系, 1984. 另见: Halbert D., "通过示例编程," 技术报告 No. OSD-T8402, 施乐公司办公系统部, 1984.

- [Hansen 90] Hansen W., "通过嵌入式程序增强文档：Ness 如何在 Andrew 工具包中扩展插入件," 计算机语言国际会议论文集, IEEE, 新奥尔良, 1990年3月, 第23-32页.

- [Hashimoto 92] Hashimoto O. 和 Myers B., "通过演示构建用户界面的图形样式," 用户界面软件与技术研讨会论文集, ACM SIGGRAPH, 蒙特雷, CA, 1992年11月, 第117-124页.

- [Hauptmann 89] Hauptmann A., "用于图形图像操作的语音和手势," CHI '89 论文集, ACM, 奥斯汀, TX, 1989年5月, 第241-245页.

- [Hayes-Roth 83] 构建专家系统, Hayes-Roth F., Waterman D. 和 Lenat D. 编, Addison-Wesley, 里丁, MA, 1983.

- [Hedrick 74] Hedrick C., "使用语义网学习产生系统的计算机程序," 博士论文, 卡内基梅隆大学工业管理学院, 1974.

- [Heise 89] Heise R., "演示而非编程：机器人任务获取中的注意力集中," 研究报告 No. 89/360/22, 卡尔加里大学计算机科学系, 1989.

- [Heise 92] Heise R., "通过示例编程机器人," 研究报告 No. 92/476/14, 卡尔加里大学计算机科学系, 1992.

- [Henderson 86] Henderson D., "Trillium 用户界面设计环境," CHI '86 论文集, ACM, 波士顿, 1986年4月, 第221-227页.

- [Henry 88] Henry T. 和 Hudson S., "在 UIMS 中使用主动数据," 用户界面软件与技术研讨会论文集, ACM SIGGRAPH, 班夫, 1988年10月, 第167-178页.

- [Hill 88] Hill W. 和 Miller J., "有理由的建议：咨询策略的半自然主义研究," CHI '88 论文集, ACM, 华盛顿特区, 1988年5月, 第185-190页.

- [Hollan 84] Hollan J., Hutchins E. 和 Weitzman L., "Steamer：一种交互式可检查的基于仿真的培训系统," AI 杂志, 第5卷, 第2期, 1984, 第15-28页.

- [Hudson 90] Hudson S. 和 Mohamed S., "灵活用户界面显示的交互式规范," ACM 信息系统事务, 第8卷, 第3期, 1990年7月, 第269-288页.

- [Hutchins 86] Hutchins E., Hollan J. 和 Norman D., "直接操作界面," 以用户为中心的系统设计：人机交互的新视角, Norman D. 和 Draper S. 编, Lawrence Erlbaum Associates, 希尔斯代尔, NJ, 1986, 第87-124页.

- [Ingalls 78] Ingalls D., "Smalltalk-76 编程系统：设计与实现," 第五届 ACM 编程语言原理研讨会记录, ACM, 图森, AZ, 1978年1月, 第9-15页.

- [Ishizaki 88] Ishizaki S., "基于示例的编程," 硕士论文, 麻省理工学院可见语言工作坊, 1988.

- [Jackiw 92] Jackiw R., 几何画板, Key Curriculum Press, 伯克利, CA, 1992.

- [Jefferson 83] Jefferson D. 和 Sowrizal H., "时间歪曲," 技术报告, 兰德公司, 1983.

- [Johnson 88] Johnson J. 和 Beach R., "文档编辑系统中的样式," IEEE 计算机, 第21卷, 第1期, 1988年1月, 第32-43页.

- [Johnson IP] Johnson W., Feather M., Harris D. 和 Benner K., "需求知识的表示与展示," IEEE 软件工程事务, 即将出版.

- [Joy 79] Joy W., C Shell 简介, 加州大学出版社, 伯克利, CA, 1979.

- [Kahan 80] Kahan W., 个人通信, 1980.

- [Kalay 87] 设计的可计算性, Kalay Y. 编, Wiley Interscience, 纽约, 1987.

- [Karimi 89] Karimi S. 和 Cypher A., "Eager：一项用户研究," 技术报告 No. 89-09, ATG 人机界面小组, 苹果电脑公司, 1989.

- [Karsenty 92] Karsenty S., Landay J. 和 Weikart C., "使用 Rockit 推断图形约束," 研究报告 No. 17, 巴黎研究实验室, 数字设备公司, 1992.

- [Kim 88] Kim S., "观点：面向视觉思维者的计算机," 博士论文, 斯坦福大学, 1988.

- [Knuth 86] Knuth D., TeX：程序, Addison-Wesley, 里丁, MA, 1986.

- [Kosbie 93] Kosbie D., "KATIE：改进系统范围事件驱动宏设施的架构," 博士论文, 卡内基梅隆大学计算机科学系, 1993.

- [Krasner 83] Krasner G., Smalltalk-80：历史片段与建议之言, Addison-Wesley, 里丁, MA, 1983.

- [Krawchuk 88] Krawchuk B. 和 Witten I., "提出正确的问题," 第五届国际机器学习会议论文集, AAAI, 安娜堡, MI, 1988年6月, 第15-21页.

- [Kurlander 88a] Kurlander D. 和 Bier E., "图形查找与替换," SIGGRAPH '88 论文集, 第22卷, 第4期, ACM, 亚特兰大, 1988年8月, 第113-120页.

- [Kurlander 88b] Kurlander D. 和 Feiner S., "可编辑的图形历史," 1988年可视化语言研讨会论文集, IEEE, 匹兹堡, 1988年10月, 第127-133页.

- [Kurlander 90] Kurlander D. 和 Feiner S., "用于浏览、撤销和重做图形界面命令的可视化语言," 可视化语言与可视化编程, Chang S. 编, Plenum Press, 纽约, 1990, 第257-275页.

- [Kurlander 91] Kurlander D. 和 Feiner S., "从多个快照中推断约束," 技术报告 No. CUCS 008-91, 哥伦比亚大学计算机科学系, 1991年5月.

- [Kurlander 92a] Kurlander D., "通过示例进行图形编辑：演示," 1992年3月. 将收录于 SIGGRAPH '93 视频评论, ACM, 1993.

- [Kurlander 92b] Kurlander D. 和 Feiner S., "交互式基于约束的查找与替换," CHI '92 论文集, ACM, 蒙特雷, CA, 1992年5月, 第609-618页.

- [Kurlander 93] Kurlander D., "通过示例进行图形编辑," 博士论文, 哥伦比亚大学计算机科学系, 1993.

- [Lau-Kee 90] Lau-Kee D., "面向非程序员的可视化和基于示例的交互式系统," 博士论文, 约克大学计算机科学系, 1990.

- [Lakin 86] Lakin F., "可视化语言的空间分析," 可视化语言, Chang S. K., Ichikawa T. 和 Ligomenedes P. 编, Plenum Press, 纽约, 1986, 第35-85页.

- [Lawler 85] Lawler B., 计算机体验与认知发展, Ellis Horwood and Sons, 纽约, 1985.

- [Leiser 89] Leiser R., "利用收敛性改进自然语言理解," 与计算机交互, 第1卷, 第3期, 1989, 第284-298页.

- [Leler 88] Leler W., 约束编程语言：其规范与生成, Addison-Wesley, 里丁, MA, 1988.

- [Lenat 78] Lenat D. 和 Harris G., "设计搜索科学发现的规则系统," 模式导向推理系统, Waterman D. 和 Hayes-Roth F. 编, Academic Press, 纽约, 1978.

- [Lerner 89] Lerner B., "用户界面的自动定制," 技术报告 No. CMU-CS-89-178, 卡内基梅隆大学计算机科学系, 1989.

- [Levitt 86] Levitt D., "Hookup," 小型计算机与艺术会议论文集, 费城, 1986.

- [Lewis 87] Lewis C. 和 Olson G., "认知原理能否降低编程门槛？" 程序员实证研究：第二届研讨会, Ablex, 诺伍德, NJ, 1987, 第248-263页.

- [Lieberman 80] Lieberman H. 和 Hewitt C., "与 Tinker 的一次会话：程序测试与程序设计的交错," 1980年 LISP 会议记录, 斯坦福大学, 帕洛奥托, CA, 1980年8月, 第90-99页.

- [Lieberman 81] Lieberman H., "Tinker：面向人工智能的基于示例的编程," 第七届国际人工智能联合会议论文集, IJCAI, 温哥华, 1981年8月, 第1060页.

- [Lieberman 82a] Lieberman H., "通过示例构建图形用户界面," Graphics Interface '82 论文集, NCGA, 多伦多, 1982年5月, 第295-302页.




- [Lieberman 82b] Lieberman H., "从用户角度设计交互系统," 交互式计算机系统集成, Degano P. 和 Sandewall E. 编, 北荷兰, 纽约, 1982, 第 45 - 59 页.

- [Lieberman 83] Lieberman H., "编写程序时测试你的程序," 程序测试研讨会论文集, ACM, 加利福尼亚州阿瓦隆, 1983 年 5 月.

- [Lieberman 84a] Lieberman H., "迈向更好的 Lisp 调试工具," 第四届 Lisp 与函数式编程会议论文集, ACM, 德克萨斯州奥斯汀, 1984 年 8 月, 第 247 - 255 页.

- [Lieberman 84b] Lieberman H., "看清你的程序在做什么," 人机研究国际期刊, 第 21 卷, 第 4 期, 1984 年 10 月, 第 311 - 331 页.

- [Lieberman 85a] Lieberman H., "菜单系统远不止屏幕所见," SIGGRAPH '85 论文集, 第 19 卷, 第 3 期, ACM, 旧金山, 1985 年 7 月, 第 181 - 189 页.

- [Lieberman 85b] Lieberman H., "通过示例制作电子游戏," SIGGRAPH '85 视频评论, 第 12 卷, 第 1 期, ACM, 1985.

- [Lieberman 87a] Lieberman H., "可逆面向对象解释器," 面向对象编程欧洲会议, Bezivin J., Hallot J., Cointe P. 和 Lieberman H. 编, Springer-Verlag, 巴黎, 1987, 第 11 - 19 页.

- [Lieberman 87b] Lieberman H., "面向初学者程序员的基于示例的环境," 人工智能与教育, Lawler R. 和 Yazdani M. 编, Ablex, 新泽西州诺伍德, 1987, 第 135 - 151 页.

- [Lieberman 88] Lieberman H., "图形设计中专家知识的传递," 内部文档, 可见语言研讨会, 麻省理工学院, 1988.

- [Lieberman 89] Lieberman H., "程序执行的三维表示," 1989 年可视化语言研讨会论文集, IEEE, 罗马, 1989 年 10 月, 第 111 - 116 页.

- [Lieberman 92a] Lieberman H., "通过示例交互式捕获设计专业知识," 东西方国际人机交流会议论文集, ICSTI, 苏联圣彼得堡, 1992 年 8 月, 第 360 - 366 页.

- [Lieberman 92b] Lieberman H., "多米诺与分镜图：超越字符串上的图标," 1992 年可视化语言研讨会论文集, IEEE, 华盛顿州西雅图, 1992 年 9 月, 第 65 - 71 页.

- [Lipton 90] Lipton R. 和 Sedgewick R., NOTECH: 无格式排版, 普林斯顿大学出版社, 新泽西州普林斯顿, 1990.

- [London 86] London R. 和 Duisberg R., "Smalltalk 中程序行为的动画化," 第一届面向对象系统、语言和应用会议论文集, ACM, 俄勒冈州波特兰, 1986 年 10 月.

- [Ludolph 88] Ludolph F., Ingalls D., Wallace S., Chow Y. 和 Doye K., "Fabrik 可视化编程环境," 面向对象系统、语言和应用会议论文集, ACM, 圣地亚哥, 1988 年 9 月, 第 176 - 190 页.

- [MacDonald 84] MacDonald B., "设计可教导的机器人," 博士论文, 电气工程系, 坎特伯雷大学, 1984.

- [MacDonald 87] MacDonald B. 和 Witten I., "非专家对计算机控制系统的编程," SMC 年度会议论文集, IEEE, 弗吉尼亚州亚历山德里亚, 1987 年 10 月, 第 432 - 437 页.

- [MacDonald 91] MacDonald B., "可教导系统," 知识获取, 第 3 卷, 1991 年 12 月, 第 381 - 420 页.

- [Mackinlay 86] Mackinlay J., "图形演示的自动设计," 博士论文, 计算机科学系, 斯坦福大学, 1986.

- [Manna 77] Manna Z. 和 Waldinger R., "递归程序系统的自动综合," ACM SIGPLAN 通讯, 第 12 卷, 第 8 期, 1977 年 8 月, 第 29 - 36 页.

- [Mathlab 83] Mathlab 小组, "MACSYMA 参考手册：第 10 版," 内部文档, 计算机科学实验室, 麻省理工学院, 1983.

- [Maulsby 89a] Maulsby D. 和 Witten I., "在直接操作环境中诱导程序," CHI '89 论文集, ACM, 德克萨斯州奥斯汀, 1989 年 4 月, 第 57 - 62 页.

- [Maulsby 89b] Maulsby D. 和 Witten I., "教鼠标如何绘图," Graphics Interface '89 论文集, NCGA, 安大略伦敦, 1989 年 6 月, 第 130 - 137 页.

- [Maulsby 89c] Maulsby D., Kittlitz K. 和 Witten I., "Metamouse：通过示例指定图形过程," SIGGRAPH '89 论文集, 第 23 卷, 第 3 期, ACM, 波士顿, 1989 年 8 月, 第 127 - 136 页.

- [Maulsby 91] Maulsby D. 和 Witten I., "Metamouse 受审：一只放纵海龟的忏悔," 研究报告 No. 91/445/29, 计算机科学系, 卡尔加里大学, 1991.

- [Maulsby 92a] Maulsby D., "可教导界面原型：Motec," CHI '92 论文集, ACM, 加利福尼亚州蒙特雷, 1992 年 5 月, 第 153 - 154 页.

- [Maulsby 92b] Maulsby D., Witten I., Kittlitz K. 和 Franceschin V., "推断图形过程：完整的 Metamouse," 人机交互, 第 7 卷, 第 1 期, 1992, 第 47 - 89 页.

- [Michalski 83] 机器学习：人工智能方法，第 1 卷, Michalski R., Carbonell J. 和 Mitchell T. 编, Morgan Kaufmann, 加利福尼亚州洛斯阿尔托斯, 1983.

- [Michalski 86] 机器学习：人工智能方法，第 2 卷, Michalski R., Carbonell J. 和 Mitchell T. 编, Morgan Kaufmann, 加利福尼亚州洛斯阿尔托斯, 1986.

- [Michalski 90] 机器学习：人工智能方法，第 3 卷, Michalski R., Carbonell J. 和 Mitchell T. 编, Morgan Kaufmann, 加利福尼亚州洛斯阿尔托斯, 1990.

- [Mima 91] Mima Y., "面向示例抽象编程的可视化编程环境," 1991 年可视化语言研讨会论文集, IEEE, 日本神户, 1991 年 10 月, 第 132 - 137 页.

- [McDermott 72] McDermott D. 和 Sussman G., "Conniver 参考手册," 研究报告 No. 259, 人工智能实验室, 麻省理工学院, 1972.

- [Mitchell 80] Mitchell T., "学习泛化中偏差的必要性," 技术报告 No. CBM-TR-117, 计算机科学系, 拉特格斯大学, 1980.

- [Mitchell 82] Mitchell T., "泛化即搜索," 人工智能, 第 18 卷, 第 2 期, 1982 年 3 月, 第 203 - 226 页.

- [Mitchell 83] Mitchell T., Utgoff P. 和 Banerji R., "通过实验学习：获取和改进问题求解启发式," 机器学习：人工智能方法，第 1 卷, Michalski R., Carbonell J. 和 Mitchell T. 编, Morgan Kaufmann, 加利福尼亚州洛斯阿尔托斯, 1983, 第 163 - 190 页.

- [Mo 89] Mo D., "从示例中学习文本编辑过程," 硕士论文, 计算机科学系, 卡尔加里大学, 1989.

- [Modugno 93] Modugno F., "Pursuit：在界面中添加编程," 博士论文, 计算机科学系, 卡内基梅隆大学, 1993.

- [Morris 86] Morris J., Satyanarayanan M., Conner M., Howard J., Rosenthal D. 和 Smith F., "Andrew：分布式个人计算环境," ACM 通讯, 第 29 卷, 第 3 期, 1986 年 3 月, 第 184 - 201 页.

- [Myers 86a] Myers B., "可视化编程、通过示例编程和程序可视化：一种分类法," CHI '86 论文集, ACM, 波士顿, 1986 年 4 月, 第 59 - 66 页.

- [Myers 86b] Myers B. 和 Buxton W., "通过演示创建高度交互和图形化的用户界面," SIGGRAPH '86 论文集, 第 20 卷, 第 4 期, ACM, 德克萨斯州达拉斯, 1986 年 8 月, 第 249 - 258 页.

- [Myers 87a] Myers B., "通过演示创建交互技术," IEEE 计算机图形学与应用, 第 7 卷, 第 9 期, 1987 年 9 月, 第 51 - 60 页.

- [Myers 87b] Myers B., "通过演示创建用户界面：Peridot 用户界面管理系统," SIGGRAPH '87 视频评论, 第 59 卷, 第 2 期, ACM, 1987.

- [Myers 88] Myers B., 通过演示创建用户界面, Academic Press, 圣地亚哥, 1988.

- [Myers 89a] Myers B., "用户界面工具：导论与综述," IEEE 软件, 第 6 卷, 第 1 期, 1989 年 1 月, 第 15 - 23 页.

- [Myers 89b] Myers B., Vander Zanden B. 和 Dannenberg R., "通过演示创建图形交互应用程序对象," 用户界面软件与技术研讨会论文集, ACM SIGGRAPH, 宾夕法尼亚州威廉斯堡, 1989 年 11 月, 第 95 - 104 页.

- [Myers 90a] Myers B., "可视化编程和程序可视化的分类法," 可视化语言与计算期刊, 第 1 卷, 第 1 期, 1990 年 3 月, 第 97 - 123 页.




- [Myers 90b] Myers B., 「使用编程示例、可视化编程和约束创建用户界面」, 《ACM 程序设计语言与系统事务》, Vol. 12, No. 2, 1990 年 4 月, pp. 143 - 177.

- [Myers 90c] Myers B., 「输入处理的新模型」, 《ACM 信息系统事务》, Vol. 8, No. 3, 1990 年 7 月, pp. 289 - 320.

- [Myers 90d] Myers B., Giuse D., Dannenberg R., Vander Zanden B., Kosbie D., Pervin E., Mickish A. 和 Marchal P., 「Garnet: 面向图形高交互式用户界面的全面支持」, 《IEEE 计算机》, Vol. 23, No. 11, 1990 年 11 月, pp. 71 - 85.

- [Myers 91a] Myers B., 「电子表格中用于指定用户界面的图形技术」, 《CHI 91 论文集》, ACM, 新奥尔良, 1991 年 4 月, pp. 243 - 249.

- [Myers 91b] Myers B., 「通过演示进行文本格式化」, 《CHI 91 论文集》, ACM, 新奥尔良, 1991 年 4 月, pp. 251 - 256.

- [Myers 91c] Myers B., Cypher A., Maulsby D., Smith D. 和 Shneiderman B., 「演示式界面：即将到来吗?」, 《CHI 91 论文集》, ACM, 新奥尔良, 1991 年 4 月, pp. 393 - 396.

- [Myers 91d] Myers B., 「将应用程序代码与工具包分离：消除回调的意大利面条」, 《用户界面软件与技术研讨会论文集》, ACM SIGGRAPH, 希尔顿黑德, 北卡罗来纳州, 1991 年 11 月, pp. 211 - 220.

- [Myers 91e] Myers B., 「使用 AI 技术通过示例创建用户界面」, 《智能用户界面》, Sullivan J. 和 Tyler S. 编, ACM 出版社, 纽约, 1991, pp. 385 - 401.

- [Myers 92a] Myers B. 和 Vander Zanden B., 「交互式设计工具快速创建环境」, 《可视化计算机：国际计算机图形学杂志》, Vol. 8, No. 2, 1992 年 2 月, pp. 94 - 116.

- [Myers 92b] Myers B., Giuse D., Dannenberg R., Vander Zanden B., Kosbie D., Marchal P., Pervin E., Mickish A., Landay J., McDaniel R. 和 Gupta V., 《Garnet 参考手册：针对 2.1 版修订》, 技术报告 CMU-CS-90-117-R3, 卡内基梅隆大学计算机科学系, 1992.

- [Myers 92c] Myers B. 和 Rosson M., 「用户界面编程调查」, 《CHI 92 论文集》, ACM, 蒙特雷, 加利福尼亚州, 1992 年 5 月, pp. 195 - 202.

- [Myers 92d] Myers B., 「演示式界面：超越直接操作的一步」, 《IEEE 计算机》, Vol. 25, No. 8, 1992 年 8 月, pp. 61 - 73.

- [Myers 92e] Myers B., Giuse D. 和 Vander Zanden B., 「原型-实例系统中的声明式编程：无需编写方法的面向对象编程」, 《面向对象编程系统、语言与应用会议论文集》, ACM, 加拿大温哥华, 不列颠哥伦比亚省, 1992 年 10 月, pp. 184 - 200.

- [Myers 92f] Myers B., Smith D. 和 Horn B., 「最终用户编程工作组报告」, 《开发用户界面的语言》, Myers B. 编, Jones and Bartlett, 波士顿, 1992, pp. 343 - 366.

- [Neal 89] Neal L., 「基于示例的编程系统」, 《CHI '89 论文集》, ACM, 奥斯汀, 德克萨斯州, 1989 年 5 月, pp. 64 - 68.

- [Negrino 92] Negrino T., 「QuicKeys2 洞察/使用指南」, 《MacWorld》, 1992 年 4 月, pp. 233 - 235.

- [Nelson 84] Nelson G., 「如何使用 Juno」, 手稿 CGN-11, 施乐帕罗奥尔托研究中心计算机科学实验室, 1984.

- [Nelson 85] Nelson G., 「Juno：一种基于约束的图形系统」, 《SIGGRAPH '85 论文集》, Vol. 19, No. 3, ACM, 旧金山, 1985 年 7 月, pp. 235 - 243.

- [Nix 83] Nix R., 「通过示例进行编辑」, 耶鲁大学计算机科学系博士论文, 1983.

- [Nix 84] Nix R., 「通过示例进行编辑」, 《编程语言原理研讨会论文集》, ACM, 盐湖城, 犹他州, 1984 年 1 月, pp. 186 - 195.

- [Nix 85] Nix R., 「通过示例进行编辑」, 《ACM 程序设计语言与系统事务》, Vol. 7, No. 4, 1985 年 10 月, pp. 600 - 621.

- [Oettinger 69] Oettinger A. 和 Marks S., 《运行吧，计算机，运行》, 哈佛大学出版社, 剑桥, 马萨诸塞州, 1969.

- [Olsen 85] Olsen D., Dempsey E. 和 Rogge R., 「用户界面管理系统中的输入输出链接」, 《SIGGRAPH '85 论文集》, Vol. 19, No. 3, ACM, 旧金山, 1985 年 7 月, pp. 191 - 197.

- [Olsen 86] Olsen D., 「MIKE：菜单交互控制环境」, 《ACM 图形学事务》, Vol. 5, No. 4, 1986 年 10 月, pp. 318 - 344.

- [Olsen 87] 「ACM SIGGRAPH 用户界面管理软件工具研讨会」, 《ACM 计算机图形学》, Vol. 21, No. 2, Olsen D. 编, 1987 年 4 月, pp. 71 - 147.

- [Olsen 88] Olsen D. 和 Dance J., 「图形化 UIMS 中的基于示例的宏」, 《IEEE 计算机图形学与应用》, Vol. 8, No. 1, 1988 年 1 月, pp. 68 - 78.

- [Ousterhout 90] Ousterhout J., 「TCL：一种可嵌入的命令语言」, 《1990 年冬季 USENIX 会议论文集》, USENIX, 华盛顿特区, 1990 年 1 月, pp. 22 - 26.

- [Pangaro 77] Pangaro P., Steinberg S., Davis J. 和 McCann B., 「EOM：一种基于图形脚本和仿真的动画系统」, 内部文档, 麻省理工学院架构机器组, 1977.

- [Papert 80] Papert S., 《心智里的计算机》, 基础图书出版社, 纽约, 1980.

- [Pauli 90] Pauli D., 「自适应机器人训练：无传感器操作的探索」, 研究报告 90/393/17, 卡尔加里大学计算机科学系, 1990.

- [Pavlidis 85] Pavlidis T. 和 Van Wyk C., 「绘图与插图自动美化工具」, 《SIGGRAPH '85 论文集》, Vol. 19, No. 3, ACM, 旧金山, 1985 年 7 月, pp. 225 - 234.

- [Pence 88] Pence J. 和 Wakefield C., 《Tempo II》, 亲和微系统公司, 博尔德, 科罗拉多州, 1988.

- [Petzold 91] Petzold C., 「Windows 3.1 - 欢迎 TrueType、OLE 和更简便的 DDE；告别实模式」, 《微软系统期刊》, Vol. 6, No. 5, 1991 年 9 月, pp. 17 - 26.

- [Piernot 91] Piernot P. 和 Yvon M., 「智能图形界面：演示式界面的案例」, 内部文档, 巴黎高等信息学院, 1991.

- [Porter 90] Porter B., Bareiss R. 和 Holte R., 「弱理论领域中的概念学习与启发式分类」, 《机器学习精选》, Shavlik J. 和 Dietterich T. 编, Morgan Kaufmann, 洛斯阿尔托斯, 加利福尼亚州, 1990, pp. 710 - 746.

- [Pfaff 85] 《用户界面管理系统》, Pfaff G. 编, Springer-Verlag, 柏林, 1985.

- [Quinlan 86] Quinlan J., 「决策树归纳」, 《机器学习》, 第 1 卷, Kluwer 学术出版社, 波士顿, 1986, pp. 81 - 106.

- [Rajan 88] Rajan T. 和 Eisenstadt M., 《透明 Prolog 机》, 米尔顿凯恩斯, 英国, 1988.

- [Ramamoorthy 87] Ramamoorthy C., Shekhar S. 和 Garg V., 「AI 程序的软件开发支持」, 《IEEE 计算机》, Vol. 20, No. 1, 1987 年 1 月, pp. 30 - 40.

- [Reid 85] Reid B. 和 Walker J., 《Scribe 用户手册》, 第四版, Unilogic 有限公司, 匹兹堡, 1985.

- [Rich 88] Rich C. 和 Waters R., 「程序员学徒：研究概览」, 《IEEE 计算机》, Vol. 21, No. 11, 1988 年 11 月, pp. 11 - 25.

- [Rubin 85] Rubin R., Golin E. 和 Reiss S., 「ThinkPad：一种用于演示式编程的图形系统」, 《IEEE 软件》, Vol. 2, No. 2, 1985 年 3 月, pp. 73 - 79.

- [Rubin 86] Rubin R., Reiss S. 和 Golin E., 「演示式编程环境的编译器方面」, 研究报告 BROWN CS-86-21, 布朗大学计算机科学系, 1986.

- [Rubin 89] Rubin R., 「通过部分求值解释演示」, 布朗大学计算机科学系, 1989.

- [Rubine 91a] Rubine D., 「通过示例指定手势」, 《SIGGRAPH '91 论文集》, Vol. 21, No. 4, ACM, 拉斯维加斯, 1991 年 7 月, pp. 329 - 337.

- [Rubine 91b] Rubine D., 「手势的自动识别」, 技术报告 CMU-CS-91-202, 卡内基梅隆大学计算机科学系, 1991.

- [Rychener 78] Rychener M. 和 Newell A., 「可教导的产生式系统：基本设计问题」, 《模式导向推理系统》, Waterman D. 和 Hayes-Roth F. 编, Academic Press, 纽约, 1978.

- [Sassin 92] Sassin M. 和 Bocionek S., 「演示式编程：面向可自定义工作站软件的基础」, 《面向专业人士的智能工作站》, Springer-Verlag, 慕尼黑, 1992 年 3 月.

- [Shapiro 86] Shapiro E., 《算法程序调试》, MIT 出版社, 剑桥, 马萨诸塞州, 1986.





- **[沙夫利克 90]** 机器学习选读，沙夫利克 J. 和 迪特里希 T. 编，摩根考夫曼出版社，美国加利福尼亚州洛斯阿尔托斯，1990年。

- **[肖 75]** 肖 D., 斯瓦特劳特 W. 和 格林 C.，“从示例中推断 Lisp 程序”，第四届国际人工智能联合会议论文集，IJCAI，苏联第比利斯，1975年9月，第 260 - 267 页。

- **[施奈德曼 83]** 施奈德曼 B.，“直接操作：超越编程语言的一步”，IEEE Computer，第 16 卷，第 8 期，1983年8月，第 57 - 69 页。

- **[舒 88]** 舒 N.，可视化编程，范诺斯特兰德莱因霍尔德出版社，纽约，1988年。

- **[锡克洛西 75]** 锡克洛西 L. 和 赛克斯 D.，“从示例中自动程序综合”，第四届国际人工智能联合会议论文集，IJCAI，苏联第比利斯，1975年9月，第 268 - 273 页。

- **[辛格 90]** 辛格 G., 科克 C. 和 甘 T.，“Druid：面向演示式快速用户界面开发的系统”，用户界面软件与技术研讨会论文集，ACM SIGGRAPH，犹他州斯诺伯德，1990年10月，第 167 - 177 页。

- **[辛格利 91]** 辛格利 M.，“Molehill：面向 Smalltalk 编程的教学系统”，CHI ’91 论文集，ACM，新奥尔良，1991年4月，第 439 - 440 页。

- **[斯洛曼 71]** 斯洛曼 A.，“哲学与人工智能之间的相互作用：直觉和非逻辑推理在智能中的作用”，第二届国际人工智能联合会议论文集，IJCAI，伦敦，1971年8月，第 270 - 278 页。

- **[史密斯 75]** 史密斯 D.，皮格马利安：用于建模和激发创造性思维的计算机程序。伯克豪斯出版社，巴塞尔，1977年。另见：史密斯 D.，“皮格马利安：一个创造性编程环境”，STAN-CS-75-499 号报告，斯坦福大学计算机科学系，1975年。

- **[史密斯 82a]** 史密斯 D., 厄比 C., 金博尔 R., 维普兰克 B. 和 哈斯莱姆 E.，“星系用户界面设计”，Byte，第 7 卷，第 4 期，1982年4月，第 242 - 282 页。

- **[史密斯 82b]** 史密斯 D., 厄比 C., 金博尔 R. 和 哈斯莱姆 E.，“星系用户界面：概述”，全国计算机会议 '82 论文集，AFIPS，休斯顿，德克萨斯州，1982年6月，第 515 - 528 页。

- **[斯彭克 89]** 斯彭克 M. 和 贝尔肯 C.，“面向逻辑编程的电子表格界面”，CHI '89 论文集，ACM，奥斯汀，德克萨斯州，1989年5月，第 75 - 80 页。

- **[斯托曼 87]** 斯托曼 R.，GNU Emacs 手册，第六版，第 18 版，自由软件基金会，马萨诸塞州剑桥，1987年。

- **[塔斯科 91]** 塔斯科 J.，“使用直接操作通过演示构建算法动画”，CHI '91 论文集，ACM，新奥尔良，1991年4月，第 307 - 314 页。

- **[斯特菲克 86]** 斯特菲克 M., 鲍布罗 D. 和 卡恩 K.，“将面向访问的编程集成到多范式环境中”，IEEE Software，第 3 卷，第 1 期，1986年1月，第 10 - 18 页。

- **[史蒂文斯 83]** 史蒂文斯 A., 罗伯茨 B. 和 斯特德 L.，“在计算机辅助教学中使用复杂图形界面”，IEEE 计算机图形与应用，第 3 卷，第 2 期，1983年3月，第 25 - 31 页。

- **[斯蒂费尔曼 92]** 斯蒂费尔曼 L.，“VoiceNotes：面向语音控制手持计算机的应用”，硕士学位论文，媒体实验室，麻省理工学院，1992年。

- **[萨默斯 77]** 萨默斯 P.，“从示例构建 LISP 程序的方法论”，*ACM期刊*，第 24 卷，第 1 期，1977年1月，第 161 - 175 页。

- **[萨默斯 81]** 萨默斯 P. 和 格罗斯曼 D.，“XPROBE：面向示例编程机器人的实验系统”，IBM RC 9082 号研究报告，IBM 研究中心，1981年。

- **[萨瑟兰 63]** 萨瑟兰 I.，“SketchPad：人机图形通信系统”，*1963 年全国计算机会议论文集*，AFIPS，华盛顿特区，1963 年春季，第 329 - 346 页。

- **[萨瑟兰 65]** 萨瑟兰 I.，“SketchPad：人机图形通信系统”，第 296 号技术报告，林肯实验室，麻省理工学院，1965年。

- **[坦纳 79]** *工业机器人——第 1 卷：基础*，坦纳 W. 编，制造工程师学会，密歇根州迪尔伯恩，1979年。

- **[范·达姆 85]** 范·达姆 A.，“BALSA - 布朗算法模拟器”，布朗大学，1985年。

- **[范·伦 83]** 范·伦 K.，“人类技能获取的适宜条件：验证基于 AI 的理论”，CIS-21 号研究报告，施乐帕罗奥尔托研究中心，1983年。

- **[范·索默斯 84]** 范·索默斯 P.，《绘画与认知》，剑桥大学出版社，马萨诸塞州剑桥，1984年。

- **[范德赞登 90]** 范德赞登 B. 和 迈尔斯 B.，“面向图形用户界面的自动化、与外观和感觉无关的对话框创建”，*CHI ’90 论文集*，ACM，西雅图，华盛顿州，1990年4月，第 27 - 34 页。

- **[范德赞登 91a]** 范德赞登 B., 迈尔斯 B., 吉斯 D. 和 斯凯克利 P.，“约束模型中指针变量的重要性”，*用户界面软件与技术研讨会论文集*，ACM SIGGRAPH，北卡罗来纳州希尔顿黑德，1991年11月，第 155 - 164 页。

- **[范德赞登 91b]** 范德赞登 B. 和 迈尔斯 B.，“通过演示创建图形交互应用程序对象：Lapidary 交互式设计工具”，SIGGRAPH '91 视频评论，第 64 卷，第 1 期，ACM，1991年。

- **[维尔 78]** 维尔 S.，“关系产物的归纳学习”，模式导向推理系统，沃特曼 D. 和 海耶斯-罗斯 F. 编，学术出版社，纽约，1978年。

- **[冯内古特 52]** 冯内古特 K.，《钢琴手》，霍尔特、莱因哈特和温斯顿出版社，纽约，1952年。

- **[沃特曼 78]** 沃特曼 D.，“RITA 中的典范编程”，模式导向推理系统，沃特曼 D. 和 海耶斯-罗斯 F. 编，学术出版社，纽约，1978年。

- **[魏茨曼 88]** 魏茨曼 L.，“Designer：基于知识的图形设计助手”，ACA-HI-017 号技术报告，人机交互实验室，微电子与计算机技术公司，1988年。

- **[韦思 92]** 韦思 A.，“Tourmaline：通过示例格式化文档标题”，硕士学位论文，信息网络研究所，卡内基梅隆大学，1992年。

- **[怀尔德 90]** 怀尔德 N. 和 路易斯 C.，“基于电子表格的交互式图形：从原型到工具”，CHI '90 论文集，ACM，西雅图，华盛顿州，1990年4月，第 153 - 159 页。

- **[威尔逊 88]** 威尔逊 J. 和 罗森伯格 D.，“面向用户界面设计的快速原型”，人机交互手册，北荷兰出版社，纽约，1988年，第 859 - 875 页。

- **[温斯顿 70]** 温斯顿 P.，“从示例中学习结构描述”，计算机视觉心理学，温斯顿 P. 编，麦格劳希尔出版社，纽约，1970年，第 157 - 209 页。

- **[维滕 79]** 维滕 I.，“行为序列的非确定性建模”，通用系统国际期刊，第 5 卷，1979年1月，第 1 - 12 页。

- **[维滕 81]** 维滕 I.，“面向普通用户的示例编程：一个案例研究”，加拿大人机通信学会第七届会议论文集，CMCCS，滑铁卢，1981年6月，第 105 - 113 页。

- **[维滕 86]** 维滕 I.，“行为序列建模：原理、实践与前景”，未来计算机系统，第 2 卷，第 1 期，1986年1月，第 55 - 81 页。

- **[维滕 88]** 维滕 I. 和 麦克唐纳 B.，“使用概念学习进行知识获取”，人机研究国际期刊，第 29 卷，第 2 期，1988年8月，第 171 - 196 页。

- **[维滕 91]** 维滕 I. 和 莫兹比 D.，“评估由示例形成的程序：一种非正式启发法”，计算机科学的新结果与新趋势，施普林格-维拉出版社，柏林，1991年，第 388 - 402 页。

- **[滕滕堡 91]** 滕滕堡 K., 魏茨曼 L. 和 塔利 J.，“面向图形语言的基于统一的语法和表格分析”，可视语言与计算期刊，第 2 卷，1991年6月，第 347 - 370 页。

- **[沃尔伯 91]** 沃尔伯 D. 和 费舍 G.，“开发具有动态创建对象的界面的演示式技术”，用户界面软件与技术研讨会论文集，ACM SIGGRAPH，北卡罗来纳州希尔顿黑德，1991年11月，第 221 - 230 页。

- **[杨 89]** 杨 M.，“掌握 Macintosh 上的 Microsoft Word”，SYBEX 公司，旧金山，1989年。

- **[齐默尔曼 87]** 齐默尔曼 T., 谢尔尼 J., 布兰查德 C., 布赖森 S. 和 哈维尔 Y.，“手势输入设备”，人机系统与图形界面会议论文集，ACM SIGCHI，多伦多，1987年4月，第 189 - 192 页。




- [Zloof 77a] Zloof M. 和 de Jong S. “业务自动化系统 (SBA)：编程语言”，《ACM 通讯》，第 20 卷，第 6 期，1977 年 6 月，第 385-396 页。
- [Zloof 77b] Zloof M. “基于示例的查询：一种数据库语言”，《IBM 系统杂志》，第 16 卷，1977 年秋季，第 324-343 页。
- [Zloof 81] Zloof M. “QBE/OBE：一种办公和业务自动化语言”，《IEEE 计算机》，第 14 卷，第 5 期，1981 年 5 月，第 13-22 页。

# 贡献者

**艾伦·赛弗**
苹果电脑公司
20525 Mariani Ave. MS: 301-3D
Cupertino, CA 95014
cypher@apple.com

**比尔·芬泽**
关键课程出版社
2512 Martin Luther King Jr. Way
Berkeley, CA 94702
wff@well.sf.ca.us

**丹尼尔·C·哈尔伯特**
数字设备公司
剑桥研究实验室
One Kendall Square, Bldg. 700
Cambridge, MA 02139
halbert@crl.dec.com

**尼古拉斯·杰基沃**
关键课程出版社
2512 Martin Luther King Jr. Way
Berkeley, CA 94702
smoke@well.sf.ca.us

**大卫·S·科斯比**
计算机科学学院
卡内基梅隆大学
5000 Forbes Avenue
Pittsburgh, PA 15213-3891
David.Kosbie@cs.cmu.edu

**大卫·库尔兰德**
微软研究院
One Microsoft Way
Redmond, WA 98052
djk@microsoft.com

**亨利·利伯曼**
媒体实验室
麻省理工学院
20 Ames St. 401B
Cambridge, Mass. 02139 USA
lieber@media.mit.edu

**大卫·莫尔斯比**
计算机科学系
卡尔加里大学
Calgary T2N 1N4 Canada
maulsby@cpsc.ucalgary.ca

**弗朗西斯玛丽·莫迪纽奥**
计算机科学学院
卡内基梅隆大学
5000 Forbes Avenue
Pittsburgh, PA 15213-3891
fmm@cs.cmu.edu

**布拉德·A·迈尔斯**
计算机科学学院
卡内基梅隆大学
5000 Forbes Avenue
Pittsburgh, PA 15213-3891
bam@a.gp.cs.cmu.edu

**菲利普·P·皮尔诺**
信息学高等研究学校
雷内·笛卡尔大学
45, Rue des Saints Pères
75006 Paris - France
piernot@eihe.iheif.fr

**理查德·波特**
研究生研究助理
计算机科学系
AV Williams Building
University of Maryland
College Park, Md 20742
potter@cs.umd.edu

**大卫·坎菲尔德·史密斯**
先进技术组
苹果电脑公司
20525 Mariani Ave. MS: 301-3D
Cupertino, CA 95014
dsmith@apple.com

**艾伦·图兰斯基**
媒体实验室
麻省理工学院
20 Ames St. E15-443
Cambridge, MA 02139
alant@media-lab.mit.edu

**伊恩·H·维滕**
计算机科学系
怀卡托大学
Private Bag 3105
Hamilton, New Zealand
ihw@waikato.ac.nz

**马克·P·伊冯**
信息学高等研究学校
雷内·笛卡尔大学
45, Rue des Saints Pères
75006 Paris - France
yvon@ehei.ehei.fr

# 索引

- 归因推理 594
- 抽象算子 248
- 抽象 20, 25, 46, 170
  - 在脚本中 304, 417
- 动作 161, 163, 240, 245
  - 执行者的 91
- 活动值 127, 594
  - 与程序调用 426
- 地址列表任务 184, 195
- 广告 448
- 代理 156, 177, 239, 341, 343
- 聚合事件 388, 433
- AIDE 383, 430, 468, 502, 548, 549
- Aldus 505
- 算法 19, 363, 365, 367, 514
- 算法洞察 172, 514, 526
- 对齐 349, 452
- 歧义 478
- Andrew 318
- 动画 25, 34, 438
- 注释 447, 451
- 预期反馈 208, 416, 437, 438
- Apogee 129
- Apple 事件 428, 430, 434, 442
  - 与应用程序分解 443
- 应用程序 481
  - 开发者 481
  - 领域 468, 480
- Arch 346
- 归档 331, 378
- 参数 53, 347, 353
  - 声明 176, 285, 327, 386, 393, 585
- 属性 163, 248, 417, 450
- 执行者试镜 82
- 自动编程 594
- 自动化 8, 155
- 自动程序员 501
- 背景知识 165, 176, 244
- 基础功能 540
  - 通用 541
  - 现实 540
- 前后面板 346, 406, 418
- 初学者程序员 49
- 行为 223
- 基准测试 439
- 柏林墙 341
- 偏差 164, 244, 594
- 参考文献 240, 242, 316
- 位图 346, 450
- BITPICT 367
- 块 54
- 自底向上 59
- 浏览器 450
- 布鲁纳, 杰罗姆 22
- 错误 19, 30, 300
- C 编程语言 20, 342, 363, 370, 374
- C32 224
- CAD/CAM 447, 490
- 计算器 67, 121
- 回调过程 230
- 注释 450
- 基于案例的
  - 学习 595
  - 推理 344
- Chimera 271-288, 323-337, 355, 405-413, 418, 425, 430, 452, 468, 472, 500, 556, 557, 568, 569, 573, 574, 582, 585
- Smalltalk 中的类层次结构 92
- 合并 247, 391, 407
- 代码部分 55
- 漫画
  - 隐喻 282, 325-336, 417
  - 程序 284-286, 323-337, 595
  - 表示 282, 325-336, 417
- 公共子序列 191, 391
- 通信协议 363
- 胜任力 178
- 复杂性 20
  - 幕后隐藏 91
- 计算普遍性 178
- 计算机图形学
  - 在教育中 80
- 概念 260, 595
- 条件-动作规则 140, 246
- 条件语句 33, 50, 53, 62, 118-121, 140, 170, 246, 351, 366, 429, 521, 558
- 合取范式 595
- Conniver 430
- 一致性 448
- 约束 162, 249
- 约束 127, 159, 165, 169, 221, 278-281, 294, 471, 568, 595, 596 与程序调用 425 来自多个快照 176, 280-281, 569 可逆 298
- 查找和替换 278-279, 336
- 构建 160, 172
  - 工具 174
- 构造 295
- 内容分析 261
- 上下文 167, 246, 385, 386, 389, 479
  - 隐喻的 21
  - 模型 161, 178, 190
- 控制结构 33, 37, 115-121, 170, 189, 244, 391, 396, 399, 421, 521
- 正确性 160, 175, 178, 509
- 卡里, 盖尔 25
- Cusp 106, 108
- 赛弗, 艾伦 28, 391, 400, 438, 522, 559
- 数据访问 162, 361, 518
- 数据描述 10, 21, 23, 24, 103, 111-115, 120, 121, 122, 165, 248, 577
  - 类比的 21, 23, 46
- 日期 498
- 调试 93, 169, 189, 196, 200, 249, 300, 332-333, 405, 439
- 决策标准 54
- 分隔符 248
- 演示错误 477
- 演示式的
  - 接口 239, 485, 596
  - 编程 19, 26, 45, 596
  - 技术 273
- 文本编辑器 499
- 依赖 56, 341
- 描述语言 449
- 描述表 112-115, 121
- 设计环境工具包 80
- 桌面 415
- 设备级
  - 算法 156, 365, 367, 370, 374, 376, 379, 589
  - 用户界面中的编程 364-379
- 对话框 162, 234, 398
- 直接操作 104, 109, 110, 122, 126, 177, 377, 392, 415, 485
- 意图消歧 458
- 析取 242
- 析取范式 596
- 展示广告 448
- 分心 177
- 领域专家 481
- 领域知识 161, 165, 176, 211, 244, 365
- 使用约束拖动 295
- 绘图软件包 504
- Druid 228, 506
- 重复 496
- 动态偏差 244, 596
- 急切 176, 244, 247, 281, 356, 391, 416, 438, 468, 470, 502, 522, 559
- 急切预测 175
- 可编辑的图形历史 281-284, 324, 325-326, 405-413
- 编辑 24, 25, 46, 147, 230, 285, 333-334, 405, 406, 511
  - 通过示例 184, 199, 201, 498
  - 模型 187, 247
- 教育软件 81
- 爱因斯坦, 阿尔伯特 22
- 引出 160, 243
- Emacs 104, 363, 495
- 最终用户 2, 481
  - 编程 3, 45, 103, 104, 155, 361, 378, 415, 436, 597
- 输入算法 19, 26, 29
- 熵 189, 200
- 尾声 407, 418
- 错误或漏洞 19, 30, 169, 240, 323, 405, 438
- 等 177
- 欧几里得 293
- 评估 150, 243
- 事件 246, 383, 384
  - 聚合 212, 435
  - 高级 211, 427, 430, 434
  - 低级 5, 434
  - 中级 212
- 示例任务 156, 255, 539
- 基于示例的编程 25, 26, 29, 487, 597
- 示例 294, 597
- Excel 343
- 异常 176
- 执行程序步骤 109, 169, 192
- 实验 151, 171, 212, 243, 508
- 用户专业知识 468
- 基于解释的泛化 344
- 基于解释的学习 161, 242, 597
- 表达能力 53
- 可扩展性 177, 272, 323
  - 通过聚合 90
- 扩展 110, 122
  - 语言 422, 597
- Ez 318
- 特征偏差 163, 248, 598
- 反馈 53, 156, 159, 162, 229, 261, 317, 324, 350, 352, 416, 510, 598
- 费纳, 史蒂文 323-337, 405-413
- 适宜性条件 160, 477
- 查找并执行 244, 598
- 芬泽, 威廉·F. 79, 293, 546
- 注意力焦点 156, 160, 191, 244, 400
- 自由变体 160, 176, 188, 201, 248
- 函数调用 353
- 富马斯, 乔治 367
- Futures 413
- Garnet 219, 426
- 通用编程 503
- 泛化 164, 209, 222, 277, 284, 286, 329-331, 345, 354, 396, 405, 598
  - 编辑器 355
  - 基于解释的 161, 165, 244
  - 理由 176
  - 知识引导的 167, 244, 249
  - 多示例 249
  - 向用户展示 208
  - 基于规则的 165, 178, 249
  - 基于相似性的 165, 167, 244, 249
- 泛化 284, 329-331, 405
  - 属性 190, 194, 195, 277
  - 字符串 191, 249




- 几何画板 294, 468, 471, 546
- 几何关系 155, 164, 174, 281
- 几何 293
- 手势 235, 243, 262, 438
- Gilt 226
- 劳拉·古尔德 79
- 语法 170, 326, 388, 409
- Grandma 438
- 平面设计 342, 447
- 图形编辑 24, 25, 46, 155, 272, 324, 325, 341, 383
- 语法 278
- grep 278
- 历史记录 281, 284, 324, 325-326, 405-413, 472, 585, 598
- 日志 25, 46, 413
- 基于示例的宏 284-286, 323-337
- 属性 274
- 查找和替换 274-278, 336, 557, 574
- 样式 227
- 制表符 227
- 模板 278
- 用户界面 324, 365
- GRINS 130
- 生长 129
- 猜测 165, 244, 493, 599
- 雅克·阿达马 22
- 丹尼尔·C·哈尔伯特 45, 398, 522, 551, 560
- 手写代码 354
- 标题 311
- 帮助设施 83
- 启发式 165, 167, 169, 246, 286, 329, 341, 355, 418, 493, 599
- 高级功能 384
    - 重要性 86
- 提示 174, 240, 249, 260
- 历史 164, 281, 325-326, 405-413
    - 扁平 434
    - 列表 74, 166, 209
    - 结构化 435
- 人机交互 468
- HyperCard 28, 45, 344, 363, 502
- 图标 19, 22, 24, 28, 46, 162, 417
- 插图美化 155, 279
- Illustrator 496
- 实现 179
- 增量式编程 30, 37, 156, 159, 243
- 归纳 160, 164, 189
- 推理 110, 114, 159, 160, 162, 165, 170, 244, 385, 399, 417, 486, 599
    - 引擎 473
- 排序程序推理 68, 156
    - 意图 9, 165, 478
    - 图灵机 68
- 输入运行时 162

- 检查器 450
- 即时海龟 53
- 可教的
    - 界面 179
    - 系统 155, 599
- 指令 160, 162, 250
- IntelliDraw 505
- 智能的
    - 设计助手 448
    - 帮助 216
    - 界面 487, 599
- 内涵 110, 111, 122
- 意图 109-111, 383, 397
- 意向立场 160
- 交互模型 250, 265
- 交互者对象 223
- 界面
    - 构建器 226
    - 设计 342
    - 编辑 272, 324
    - 工具 344
- 调用 522
    - 演示调用 424, 428
    - 基于事件 424, 437
    - 广义基于事件 424, 427
    - 宏 246, 331-332, 389
    - 非基于事件 425
    - 被动 427
    - 模式导向 430
    - 程序 30, 37, 109, 162, 246, 375, 423
- 无关操作 162, 248
- 迭代 140, 159, 161, 166, 208, 247, 336
- 迭代设计 254
- R·尼古拉斯·杰基 293, 546
- Jade 234
- Juno 129
- 即时编程 424, 513, 599
- 特德·凯勒 553, 564
- KATIE 424, 428, 430, 435, 468, 502
- KEE 130
- 键盘映射 439
- 斯科特·金 367
- 知识
    - 库 473
    - 工程师 449
    - 领域 480
    - 世界 480
- 大卫·S·科斯比 388, 423, 433
- 大卫·库尔兰德 46, 271-288, 323-337, 388, 398, 400, 405-413, 452, 556, 557, 568, 569, 573, 574, 582, 585
- Lantern 215, 427
- Lapidary 177, 220
- 布局 447
- 学习 384, 600
    - 从单个示例学习 26, 29, 156, 164, 165, 176, 249, 599
    - 从多个示例学习 161, 167, 176, 249, 599
- LEDA 398, 399
- 长度-k建模 73

- 词法属性 188, 195, 248
- 亨利·利伯曼 32, 389, 522, 554, 555, 558, 561, 565, 567
- Lisp 20, 49, 55, 219, 342, 353
- 列表广告 452
- Logo 51
    - 与Smalltalk的比较 82
- 外观与感觉 221
- LOOPS 130, 159, 366, 385, 521, 548
    - 计数 170, 247
    - 集合 247
- 低级 384
    - 数据 362, 519
- MacDraw 343, 370, 374, 496
- 机器学习 49, 341, 475
- Macintosh 22
    - Lisp 344
- 宏 53, 247, 341, 343
- 宏录制器 5, 388
- MacroMaker 343, 384, 495
- 宏 104, 303, 361, 364, 383, 385, 388, 433, 504, 600
    - 基于示例 284-286, 323-337, 585
    - 调用 286
- MacWrite 309, 375
- 匹配 391
    - 操作 166, 178, 247
- MatchTool 276, 557, 574, 582
- 大卫·L·莫尔斯比 397, 398, 452, 522, 523, 563, 577, 578, 591
- 测量用户努力 171, 199, 263
- 心智模型 160, 171, 259
- Menulay 127
- 合并跟踪步骤 166, 189, 247, 385
- 消息传递 82
- 元图形 449
- Metamouse 155, 200, 215, 243, 244, 247, 324, 356, 397, 416, 452, 470, 501, 522, 523, 577
- 隐喻 21, 45, 155, 160
- Micons 351
- Microsoft Word 309, 497
- MIKE 325, 442, 506
- Moctec 264, 398
- Mondrian 176, 265, 341, 343, 389, 416, 452, 458, 470, 471, 496, 554, 567
- Motif 223
- 鼠标 138, 177
    - 输入 49
- 电影 25, 34, 46
- 多级撤销 25, 388
- 多媒体 342, 447
- 多模态输入设备 458
- 多个示例 110, 178, 247, 249
    - 与脚本匹配 437
- 布拉德·A·迈尔斯 383, 415, 423, 433, 522, 547, 552
- 自然语言 352
- 否定 244
- 负面示例 161, 169, 192, 196, 198, 429, 600
- Ness 318
- 新的有益自动化 600
    - 机会 514
- 新命令 347
- NewWave 425, 428, 430, 434, 443

- NeXT Interface Builder 127, 227, 344
- Noddy 177
- NOTECH 498
- 编号 312
- 面向对象 341
- 面向对象语言
    - 隐喻的重要性 23, 82
- 障碍 60, 513, 525
    - 输入算法的努力 519
    - 调用算法的努力 522
    - 不可访问的数据和运算符 518
    - 有限的计算通用性 521
    - 风险 523
- 办事员 177
- 基于示例的办公 430
- OLE 434
- 过度概括 167, 169, 194, 196, 247
- 过度专用化 194, 247
- 西摩·帕佩特 51
- 部分-整体启发式 449
- 部分实现 30, 37, 264
- 模式匹配 169, 209, 246, 361
- PED 142, 316
- 执行者 82, 426
- Peridot 125, 177, 215, 228, 244, 324, 356, 416, 426, 455, 470, 471, 501, 522, 552, 570
- 巴勃罗·毕加索 23
- 菲利普·皮埃尔诺 383, 548, 549
- 像素
    - 模式搜索 369, 589
    - 表示 361
- 播放 25, 34, 248
- 指向手势 164, 243, 262
- 点 354
- 弹出菜单 126
- 正面示例 161, 246, 248, 429, 600
- 后条件 163, 248
- 潜在计算机子任务 514
- 理查德·波特 424, 545, 550, 562, 576, 580, 581, 589
- 预测 155, 159, 162, 169, 175, 176, 240, 247
- 预测计算器 67, 427, 480, 572
- 偏好对话框 3
- 偏好排序偏差 600
- 问题求解 19, 22, 23, 24, 293, 447
- 过程式方法 160, 174, 184
- 进程
    - 多个 93
- 产生规则, 388
- 程序 601
    - 创建 423
    - 编辑 24, 25, 46, 103, 109, 115, 122, 169, 422
    - 执行 424
    - 推理 155, 156, 167
    - 调用 423
    - 表示 25, 46, 284, 323-336, 416, 417
    - 跟踪 25, 34, 187, 189, 195, 196, 405
    - 可视化 25, 500, 601
- 程序推理 68
- 程序员学徒 495
- 编程 273, 485
    - 通过抽象演示 25
    - 通过演示 6, 19, 26, 45, 50, 155, 284, 323-337, 341, 379, 383, 415, 447, 601
    - 通过直接操作 601
    - 基于示例 104, 128, 273, 487, 602
    - 基于应用知识推理的示例编程 165
    - 通过排练 79, 357, 602
    - 可扩展性 79
    - 通用 503
    - 在用户界面中 7, 45, 155, 364, 379
    - 语言 350
    - 排练隐喻 82
    - 空间 293
    - 可视 23, 24, 98（附示例 487, 602）
- 程序
    - 创建 469
    - 执行 471
    - 增量创建 472
    - 调用 471
    - 修改 472
    - 呈现 472
    - 查看 472
- Prolog 301
- 序言 407, 418
- 属性 248
- 属性表 106, 131
- 原型 354
- 原型制作工具 227
- PURSUIT 415, 502
- 皮格马利翁 19, 24, 45, 46, 104, 357, 471, 499
- 基于示例的查询 67
- QuicKeys 5, 214, 434, 495, 559
- Reactive Keyboard 73, 75
- 递归 37, 41, 50, 304, 558
- 重做 281, 284, 327, 391, 405
- 正则表达式 191
- 排练 602
    - 隐喻 82
    - 世界 416, 426, 468, 499
- 记忆型编辑器 24, 29, 46
- 渲染样式 326, 407
- 重新编号 497
- 重复 271-272
- 重复的 205
- 表示 449
- 结果部分 55
- 机器人 495
- 迪恩·卢宾 438
- 规则 140, 165, 167, 246
    - 话语 251
- 显著性 165
- 采样语音 352
- Scribe 309, 498
- 脚本语言 4, 363




- 脚本 29, 30, 303
- 选择器函数 164, 170
- 自我描述
  - 作为帮助系统的一部分 84
- 自编程计算器 67
- 语义重力 348
- 半结构化文本 186, 248
- 序列建模 72, 391
- 集合迭代 170, 174, 247, 551
- 集合 174, 179
  - 有序 389
- 形状 274
- 本·舒奈德曼 545
- 短期记忆 50
- 副作用 442
- 基于相似性的学习 161, 244, 602
- 模拟鼠标 138
- 草图 23, 24, 46, 294
  - 与脚本等价 303
- 图板 129, 500
- 小栈 122, 325, 331, 357, 398, 399, 416, 468, 470, 472, 499, 522, 551
- Smalltalk-80 20, 80, 81, 107, 386
  - 类层次 92
- 大卫·坎菲尔德·史密斯 19
- 快照窗口 55
- 快照 25, 280-281
- 软件设计周期 81
- 辛西娅·所罗门 53
- 空间
  - 浏览 406
  - 编程 293, 296
- 专门化 161, 168, 176, 249
- 专门化属性 194
- 语音 258, 265, 352
  - 输入 242, 253
  - 输出 243
  - 言语汇聚 258
- 电子表格 224
  - 与空间编程的比较 296
- 星 22, 499
- 蒸汽船 130
- 分镜脚本 350
- 人们自由手绘制的研究 160
- 样式 227, 310
- 子过程 170, 247
- 子程序 24, 37, 162, 170, 247, 399
- 子任务 170, 246, 434, 514
- 调查 171, 494
- 协同效应 286-288
- 句法偏差 242, 602
- 语法 449
- 系统设计者 481
- 系统级PBD 409, 434
- 表格 314
- 制表符 227
- 塔戈 500
- 目标泛化 603
- 任务 539
  - 分解 175
- 任务时间 513
- TCL 430
- 教学 49, 345
- 特尔斯 176, 184, 244, 468, 571
- 模板 352
- Tempo II 214, 343, 434, 495, 559
- 时序重执行 406
- 测试 151, 171, 212, 243, 332-333
- TeX 309
- 文本
  - 压缩 73
  - 编辑 183, 242, 309, 505
  - 演示格式化 547
- 演示文本格式化 310
- 特西斯 501
- 物实验室 129
- 廷克 32, 49, 104, 176, 249, 324, 355, 416, 468, 472, 499, 522, 558, 561, 565
- 容忍度 167, 278
- 工具包 127, 603
- 自顶向下 59
- 图马林 318, 468
- 跟踪 166, 389, 393
- 基于跟踪的示例式编程 155, 603
- 可训练图灵机 501
- 成绩单 29, 30, 108
- 触发器 177, 244, 367, 388, 424, 425, 468, 545, 576, 581, 589
- Troff 309
- 阿兰·图兰斯基 355, 566, 575
- 海龟 52
- 特维 179, 310, 459, 523, 578
- 特维谈 258, 260
- 微调 7
- 特威德尔 325
- UIMS 127
- 撤销 284, 327, 389, 391, 405
  - 多级 161, 248, 436, 442
- Unix shell 495
- 可用性 171, 212, 262
- 用户
  - 以用户为中心 11, 239
  - 控制 213
  - 错误 248
  - 用户界面开发环境 505, 603
  - 用户界面管理系统 127
  - 用户界面管理系统 603
  - 用户界面 22, 45, 126
  - 用户研究 171, 212, 243
- 变量 24, 55, 144, 164, 189, 249, 391
  - 依赖关系 248
- 言语
  - 命令 175, 246
  - 提示 239, 249
- 版本空间 603
- 电子游戏 506
- VIEWPOINT 367
- 可视
  - 抽象 346
  - 复杂性 347
  - 语言 331, 417, 420
  - 解析器 449
  - 问题求解 447
  - 编程 23, 24, 79, 98, 128, 603
  - 表示 22, 23, 24, 25, 28, 284, 323-336, 420
  - 外壳 415, 486, 603
- 可视化 22, 24, 25, 503
- 语音
  - 命令 458
  - 输入 242, 253, 265, 566, 575
- 小部件 126, 221, 443
- 伊恩·维滕 571, 572
- 奥兹巫师 239, 242, 253
- X/11 219
- 黄页 448
- 马克·伊冯 383, 548, 549

# 相关读物

## 《编程的一件小事》
最终用户计算视角
邦妮·A·纳尔迪

借鉴对现有最终用户系统的实证研究，《编程的一件小事》探讨了必须解决的最终用户驱动的应用程序开发问题，以赋予最终用户更大的计算能力。它分析了最终用户编程的认知、社会和技术问题。特别是，它考察了任务特定编程语言、可视应用程序框架和协作工作实践对最终用户计算的重要性，目标是帮助设计者和程序员理解并更好地满足那些希望创建、定制和扩展其应用程序软件的最终用户的需求。

麻省理工学院出版社
麻省理工学院
马萨诸塞州剑桥市 02142

封面设计：阿兰·图兰斯基
