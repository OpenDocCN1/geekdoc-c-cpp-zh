# 可维护的 JavaScript






![](img/b5952fb0eafff982c42c2013b569fa4e_0_0.png)



作者 Nicholas Zakas 在完成从独立黑客到团队球员的个人历程后，作为 Yahoo! 的前端技术负责人汇编了这套最佳实践集。他还包含了其他行业权威推荐的规则。使用这些技巧和方法，帮助你的团队搁置个人偏好，以更高水平运作。


Nicholas C. Zakas 是一名前端顾问、作者和演讲者。他在 Yahoo! 工作了近五年，期间担任 Yahoo! 主页的前端技术负责人，并为 YUI 库做出了贡献。他是《高性能 JavaScript》（O'Reilly）和《Web 开发者专业 JavaScript》（Wrox）的作者。

> "本书是编写面向未来的 JavaScript 的不可或缺指南，尤其是在团队环境中。"
> —Ryan Grove
> Yahoo! YUI 工程师

> "Nicholas 设法将他 10 多年的经验精华浓缩在 200 页易读的内容中。这是我希望每位开发者和计算机科学学生都能尽早阅读的书。无论你的经验水平如何，本书的每一页都会让你成为一名更好的开发者，一个令人愉快的合作伙伴。"
> —Lea Verou
> Web 设计师 & 开发者

### Nicholas C. Zakas





## 简介

Web 开发的专业化之路充满艰辛，因为我们起步各不相同。即使最终进入 Yahoo! 等大公司工作的人，也是不经意间独自开始，自学摸索。或许你曾是小公司里的“网络人员”，几乎可以为所欲为。当大公司开始挖掘此前未被发现的这批资源时，大量黑客进入了企业环境，却遭遇了各种限制。不再是小规模战斗中的孤军奋战，所有这些自学成才、自主指导的个人都必须学会如何在团队环境中工作。

我学习 JavaScript 的方式与 20 世纪 90 年代末的许多人一样：我是自学的。因为 JavaScript 当时还很新，教育资源匮乏，我和许多其他开发者一样，通过自行探索 Internet Explorer 和 Netscape Navigator 的复杂细节来学习。我实验、理论化，再次实验，直到发现事物的运作方式。幸运的是，这种好奇心和勤奋为我带来了第一份工作。

在我职业生涯的头五年里，我是“JavaScript 人员”。在我最初的两家公司中，没有人能在我 JavaScript 及 Web 开发方面的知识深度上与我匹敌。所有问题，从非常简单到非常困难，最终都落到我桌上，由我独自解决。作为刚毕业的年轻人，这既令人振奋又令人恐惧，因为我没有人可以交换想法，也没有人可以在卡住时寻求帮助。我尽我所能，知道我是唯一能做到的人。

在那五年里，我磨练了自己的技艺。我提出了一些符合我自己和我工作流程的做事方式。我不必担心别人对我的代码有什么看法，因为没有人有足够的知识来代码审查或修复我写的东西。我是一个纯粹意义上的黑客：我按自己想要的方式编写代码，绝不听从更改。

在我职业生涯的第六年，我换了工作，最终加入了一个团队，每个人都被期望为项目的所有方面贡献代码。不再能专注于 JavaScript 和 Web 开发，我发现自己大部分时间都在编写服务器端代码和 SQL 查询。与此同时，传统上专注于后端的开发人员被迫编写 Web 代码。这次经历真正让我开眼界：我过去编写代码的方式与团队其他人的编写方式不同，而这是一个问题。

我很快意识到，要在团队中更有效，我就必须开始按照团队其他人的方式编写代码。服务器端代码和 SQL 于我来说有点陌生，所以我采纳了周围那些懂行的人的模式。同时，我开始与其他工程师讨论为 HTML、CSS 和 JavaScript 采用编码模式。我甚至将 JavaScript 代码检查加入构建过程以强制执行我们的标准——这是该公司首次对 Web 代码进行测试。很快，团队就像一台润滑良好的机器一样运转。

2006 年我到 Yahoo! 时，带着一个关于事情应该如何运作的特定想法。我发现那完全是另一回事。我工作的第一个团队 My Yahoo! 团队比我之前工作过的任何团队都要大得多。那里已经有了一些准则，我有很多东西要学。新技术、新流程和新工具每天都向我展示。我不知所措，只好安排一些时间来了解这个新环境，并从同事那里吸收尽可能多的知识。

几个月后，我开始发现问题。我终于习惯的流程并不总是奏效。有很多人以不同的方式做事，这导致了错误。我的经理注意到这一趋势，有一天把我叫到一边，说他想让我负责清理我们的开发工作。他的话至今仍激励着我：“当你编写代码时，事情就能运行——它们很少有错误。我希望每个人都能像你一样编写代码。”就这样，我着手为 My Yahoo! 前端开发团队增加一些结构。

我在 My Yahoo! 团队的工作最终导致我被选为 2008 年 Yahoo! 主页重新设计的前端技术负责人。这次任务真正考验了我的组织能力和代码质量技能，因为我们有超过 20 名前端工程师使用同一份代码。经过几个月的学习和调整，团队达到了如此高的生产力和质量水平，以至于许多人感到惊讶。不仅所有代码无论由谁编写都显得非常相似，而且大多数开发人员都能快速切换到他人的工作来修复错误或实现新功能。作为一个工程团队，在几年内我们所取得的成就至今仍是我职业生涯的亮点之一。

正是在 Yahoo! 工作期间，在大型团队中工作，我积累了本书中讨论的技巧和技术。这些主题突出了我如何从一个总是按自己的方式行事的黑客，转变为一名软件工程师，一名为了让团队能以更高水平运作而放弃了一部分自我的团队成员。而这正是本书的主旨：如何作为团队的一部分编写 JavaScript。

开发者常常不理解的一个残酷真相是，我们大部分时间都在*维护*代码。很少有机会打开文本编辑器从头开始编写代码。大多数时候，你是在已有代码的基础上进行构建。以可维护的方式编写代码可以让你，以及将来会在你的



在你之后编写代码，以便轻松接上代码中断的地方。我过去总是告诉雅虎的同事：“当你来上班时，你不是为自己编写代码，而是为后来的人编写代码。”

本书是关于 JavaScript 代码约定的集合和讨论。作为最受欢迎的代码约定文档之一，《Java 编程语言代码约定》列出了代码约定重要的以下原因：

- 软件生命周期中百分之八十的成本用于维护。
- 几乎没有任何软件能由原始作者在其整个生命周期内进行维护。
- 代码约定提高了软件的可读性，使工程师能够更快速、更彻底地理解新代码。
- 如果你将源代码作为产品交付，你需要确保它像你创建的任何其他产品一样包装良好且整洁。

这一推理在今天依然成立。本书讨论的约定旨在帮助你和你的团队以最有效的方式编写 JavaScript。

既然你在阅读本书，很可能对其中包含的建议持开放态度。请记住，这些技术确实是针对多开发者环境而设计的，其中许多工程师都在处理同一段代码。身为团队一员意味着做出的决定不是最有利于你个人，而是最有利于整个团队。而这有时意味着牺牲你的偏好、你的想法和你的自我。作为回报，你将获得一支能够成就大事的高效团队，我希望本书能助你一臂之力。

## 本书使用的约定

本书使用以下排版约定：

**斜体** 表示新术语、URL、电子邮件地址、文件名和文件扩展名。

**等宽** 用于程序清单，以及在段落中引用变量或函数名、数据库、数据类型、环境变量、语句和关键字等程序元素。

**加粗等宽** 显示用户应逐字输入的命令或其他文本。

**斜体等宽** 显示应替换为用户提供的值或由上下文确定的值的文本。

![](img/b5952fb0eafff982c42c2013b569fa4e_14_0.png)

此图标表示提示、建议或一般注释。

![](img/b5952fb0eafff982c42c2013b569fa4e_14_1.png)

此图标表示警告或注意事项。

## 使用代码示例

本书旨在帮助你完成工作。一般来说，你可以将本书中的代码用于你的程序和文档中。除非你要复制大量代码，否则无需联系我们获取许可。例如，编写一个使用本书中多段代码的程序不需要许可。出售或分发包含 O'Reilly 图书示例的 CD-ROM 需要许可。引用本书并引用示例代码来回答问题不需要许可。将本书中的大量示例代码纳入你产品的文档中需要许可。

我们感谢，但不要求，署名。署名通常包括标题、作者、出版社和 ISBN。例如：“《可维护的 JavaScript》作者 尼古拉斯·扎卡斯（O'Reilly）。版权 2012 尼古拉斯·扎卡斯，ISBN 978-1-449-32768-2。”

如果你认为使用代码示例超出合理使用或上述许可范围，欢迎随时通过 permissions@oreilly.com 联系我们。

## Safari® Books Online

Safari Books Online (www.safaribooksonline.com) 是一个按需数字图书馆，提供来自技术和商业领域世界领先作者的图书和视频形式的专家内容。

技术专业人员、软件开发人员、网页设计师以及商业和创意专业人士将 Safari Books Online 作为研究、问题解决、学习和认证培训的主要资源。

Safari Books Online 为组织、政府机构和个人提供多种产品组合和定价计划。订阅者可以在一个完全可搜索的数据库中访问来自 O'Reilly Media、Prentice Hall Professional、Addison-Wesley Professional、Microsoft Press、Sams、Que、Peachpit Press、Focal Press、Cisco Press、John Wiley & Sons、Syngress、Morgan Kaufmann、IBM Redbooks、Packt、Adobe Press、FT Press、Apress、Manning、New Riders、McGraw-Hill、Jones & Bartlett、Course Technology 以及数十家其他出版社的数千本书籍、培训视频和预出版手稿。有关 Safari Books Online 的更多信息，请访问我们的网站。

## 如何联系我们

请将有关本书的意见和问题发送给出版社：

- O'Reilly Media, Inc.
- 1005 Gravenstein Highway North
- 塞巴斯托波尔，加利福尼亚州 95472
- 800-998-9938（美国或加拿大）
- 707-829-0515（国际或本地）
- 707-829-0104（传真）

我们为本书设有网页，其中列出了勘误、示例及任何其他信息。你可以通过以下网址访问该页面：

http://oreil.ly/maintainable_js

如需就本书发表评论或提出技术问题，请发送电子邮件至：bookquestions@oreilly.com

有关我们图书、课程、会议和新闻的更多信息，请访问我们的网站 http://www.oreilly.com。

在 Facebook 上找到我们：http://facebook.com/oreilly

在 Twitter 上关注我们：http://twitter.com/oreillymedia

在 YouTube 上观看我们：http://www.youtube.com/oreillymedia

# 第一部分

## 风格指南

> “程序是为了让人类阅读而编写的，仅附带让计算机执行。” ——唐纳德·克努斯

当团队第一次组建时，每个人都会带着自己关于代码应该如何编写的想法。毕竟，每个团队成员都来自不同的背景。有些人可能来自一人工作室，在那里他们可以随心所欲；另一些人可能曾在不同的团队中，那些团队有他们喜欢（或讨厌）的特定做事方式。每个人都对代码应该如何编写有自己的看法，这通常与该个人亲自编写代码的方式一致。建立风格指南应始终在流程中尽早进行。

![](img/b5952fb0eafff982c42c2013b569fa4e_18_0.png)

“风格指南”和“代码约定”这两个术语经常混用。风格指南是一种针对文件内代码布局的代码约定。代码约定还可以包括编程实践、文件和目录布局以及注释。本书实际上是关于 JavaScript 代码约定的集合和讨论。

### 为什么需要风格指南？

制定风格指南通常是一个比预期更耗时的过程。每个人都有自己的看法，而且当你每天要花八个小时编写代码时，所有程序员都希望以自己感到舒适的方式进行。这需要团队内部做出一些妥协，并需要一位强有力的领导者来推动讨论向前发展。一旦制定完成，风格指南就能让团队以更高的水平协作，因为所有代码看起来都一样。

让所有代码看起来都一样对团队来说至关重要，因为它允许：

- 任何开发人员可以处理任何文件，无论是谁编写的。无需花费时间重新格式化或解读文件的逻辑，因为它看起来和其他文件一样。如果你曾经打开一个文件，在开始工作前立即修复所有缩进，那么你就能理解在大型项目中，一致性所带来的时间节省。
- 错误变得更加明显。如果所有代码看起来都一样，而你遇到一些不一样的代码，那么你很可能发现了一个问题。

难怪世界各地的大公司都会在内部或公开发布风格指南。

风格指南是个人化的东西，必须在团队内部制定才能有效。本书这一部分列出了制定 JavaScript 代码约定时建议关注的重点领域。在某些情况下，不可能告诉你某条指南比另一条更好，因为有些仅仅是个人偏好的问题。与其试图将我的偏好强加给你，本章将强调你的风格指南中应涵盖的重要方面。我的个人 JavaScript 代码风格指南收录于附录 A。

### 有用的工具

制定编码指南已经够困难了——强制执行它们则是另一回事。在团队中达成一致并进行代码审查可以让你走上正轨，但每个人都会偶尔出错。工具可以帮助所有人保持进度。有两个非常有用的风格指南工具：JSLint 和 JSHint。

JSLint 由 道格拉斯·克罗克福德 编写，作为 JavaScript 的通用代码质量工具。它最初是一个用于查找常见问题 JavaScript 模式的简单实用程序。多年来，它已发展成为一个不仅能发现潜在错误，还能警告代码中样式问题的工具。

克罗克福德在三篇不同的文章中阐述了他关于 JavaScript 风格的想法：

- “JavaScript 风格要素，第 1 部分”涵盖基本模式和语法。
- “JavaScript 风格要素，第 2 部分”涵盖常见的 JavaScript 惯用法。
- “JavaScript 编程语言代码约定”是一个更详尽的资源，重点介绍了前两部分的内容，并补充了更小的风格指南。

JSLint 现在直接包含了克罗克福德的许多风格偏好，而且通常无法关闭它们。因此，JSLint 是一个不错的工具——前提是你同意克罗克福德的风格指南。

JSHint 是 JSLint 的一个分支，由 安东·科瓦廖夫 维护。JSHint 的目标是为 JavaScript 提供一个更具可定制性的代码质量和风格指南工具。除了语法错误之外，可以在 JSHint 中关闭几乎所有警告，从而让你完全自定义收到的关于代码的消息。





Kovalyov鼓励通过GitHub上的源代码仓库参与和贡献JSHint。

将这些工具之一集成到构建流程中，是开始强制执行代码规范以及捕获JavaScript代码中潜在错误的好方法。

## 基本格式

风格指南的核心是基本格式规则。这些规则从高层面上规定代码的编写方式。类似于学校用于教写字的横线纸，基本格式规则引导开发者以特定风格编写代码。这些规则通常包含你可能未曾考虑过的语法信息，但每一条对于创建连贯的代码都至关重要。

### 缩进级别

关于JavaScript风格指南（实际上也是大多数语言的风格指南）的首要决定是如何处理缩进。这是一个争论可以持续数小时的话题；缩进对软件工程师来说几乎就像宗教一样。然而，提前建立缩进指南非常重要，以免开发者在开始工作前陷入重新缩进每个打开文件的经典问题。请看下面这个文件（缩进已故意更改以供演示）：

```
if (wl && wl.length) {
    for (i = 0, l = wl.length; i < l; ++i) {
        p = wl[i];
        type = Y.Lang.type(p);
        if (s.hasOwnProperty(p)) {
            if (merge && type == 'object') {
        Y.mix(r[p], s[p]);
    } else if (ov || !(p in r)) {
        r[p] = s[p];
    }
}
}
```

快速浏览这段代码很困难。缩进不统一，因此看起来`else`适用于第一行的`if`语句。然而，仔细检查后会发现，`else`实际上适用于第5行的`if`语句。最可能的原因是几位不同开发者的缩进风格混合。这正是缩进指南存在的原因。正确缩进后，这段代码就容易理解多了：

```
if (wl && wl.length) {
    for (i = 0, l = wl.length; i < l; ++i) {
        p = wl[i];
        type = Y.Lang.type(p);
        if (s.hasOwnProperty(p)) {
            if (merge && type == 'object') {
                Y.mix(r[p], s[p]);
            } else if (ov || !(p in r)) {
                r[p] = s[p];
            }
        }
    }
}
```

确保正确缩进是第一步——这段特定的代码还有其他可维护性问题，将在本章后面讨论。

与大多数风格指南一样，关于如何在代码中实现缩进并没有普遍认可的方案。存在两种观点：

### 使用制表符进行缩进

每个缩进级别由一个制表符表示。因此，一级缩进是一个制表符，二级缩进是两个制表符，以此类推。这种方法有两个主要优点。首先，制表符与缩进级别之间存在一对一映射，这很合理。其次，文本编辑器可以配置为以不同大小显示制表符，因此喜欢较小缩进的开发者可以按此配置编辑器，喜欢较大缩进的开发者也可以按自己的方式工作。使用制表符缩进的主要缺点是不同系统对其解释不同。你可能会发现，在一个编辑器或系统中打开文件的效果与在另一个中截然不同，这对追求一致性的人来说可能令人沮丧。有些人认为，这些差异导致每个开发者以不同方式看待同一段代码，而这不是团队应该运作的方式。

### 使用空格进行缩进

每个缩进级别由多个空格字符组成。在这种思路下，有三种流行方法：每级缩进两个空格、四个空格和八个空格。这些方法都可以追溯到各种编程语言的风格指南。在实践中，许多团队选择四空格缩进作为折中方案，以平衡喜欢两个空格和喜欢八个空格的人。使用空格缩进的主要优点是，文件在所有编辑器和所有系统中都得到完全相同的处理。文本编辑器可以配置为在按下Tab键时插入空格。这意味着所有开发者看到的代码视图都相同。使用空格缩进的主要缺点是，单个开发者很容易因文本编辑器配置错误而造成格式问题。

尽管有人可能认为某种缩进方法优于另一种，但这最终归结为团队内部的偏好问题。作为参考，以下是几个风格指南中的缩进指南：

- jQuery核心风格指南规定缩进为制表符。
- Douglas Crockford的《JavaScript编程语言代码规范》规定缩进为四个空格。
- SproutCore风格指南规定缩进为两个空格。
- Google JavaScript风格指南规定缩进为两个空格。
- Dojo风格指南规定缩进为制表符。

我建议每个缩进级别使用四个空格。如果你决定让Tab键插入空格，许多文本编辑器都将此级别作为默认设置。我发现两个空格无法为我的眼睛提供足够的视觉区分。

![](img/b5952fb0eafff982c42c2013b569fa4e_24_0.png)

> 尽管选择制表符还是空格是个人偏好，但绝不能混合使用。这样做会导致糟糕的文件布局，并需要清理工作，就像本节中第一个示例所示。

## 语句终止

JavaScript中一个有趣且最令人困惑的方面是，语句可以用换行符或分号终止。这与其他类C语言（如C++和Java）的传统不同，后者要求使用分号。因此，以下两个示例都是有效的JavaScript。

```javascript
// Valid
var name = "Nicholas";
function sayName() {
    alert(name);
}
```

```javascript
// Valid but not recommended
var name = "Nicholas"
function sayName() {
    alert(name)
}
```

在JavaScript中，省略分号之所以可行，是因为一种称为自动分号插入（ASI）的机制。ASI会查找代码中适合插入分号的位置，如果未找到则插入一个。在许多情况下，ASI猜测正确且不会出现问题。然而，ASI的规则复杂且难以记住，这就是为什么我建议使用分号。请考虑以下示例：

```
// Original Code
function getData() {
  return
  {
    title: "Maintainable JavaScript",
    author: "Nicholas C. Zakas"
  }
}
```

```
// The way the parser sees it
function getData() {
  return;
  {
    title: "Maintainable JavaScript",
    author: "Nicholas C. Zakas"
  }
}
```

在这个示例中，函数getData()旨在返回一个包含一些数据的对象。然而，return后的换行符会导致插入分号，从而导致函数返回undefined。可以通过将左花括号移到与return同一行来修复该函数。

```
// Works correctly, even without semicolons
function getData() {
  return
  {
    title: "Maintainable JavaScript",
    author: "Nicholas C. Zakas"
  }
}
```

ASI可能适用于多种场景，我发现限制ASI有助于减少错误。这些错误通常是由于误解ASI的工作原理，并假设会插入分号而实际上不会插入所致。我发现许多开发者，尤其是经验不足的开发者，使用分号比省略分号更容易。

Douglas Crockford的《JavaScript编程语言代码规范》（以下简称“Crockford代码规范”）、jQuery核心风格指南、Google JavaScript风格指南和Dojo风格指南都建议使用分号。JSLint和JSHint在缺少分号时都会默认发出警告。

## 行长度

与缩进话题密切相关的是行长度。开发者发现，在行长到需要水平滚动的代码上工作很困难。即使在当今大尺寸显示器的时代，保持合理的行长度也能大大提高开发者的生产力。许多语言的代码规范文档规定，代码行不应超过80个字符。这个长度源于文本编辑器



曾经最多只有 80 列用于显示文本，因此较长的行可能会以意想不到的方式换行，或者从编辑器侧面消失。如今的文本编辑器比 20 年前的要先进得多，但 80 个字符的行长度仍然非常流行。以下是一些常见的行长度建议：

- 1. 《Java 编程语言代码约定》为源代码指定 80 个字符的行长度，为文档指定 70 个字符。
- 2. 《面向贡献者的 Android 代码风格指南》指定 100 个字符的行长度。
- 3. 《非官方 Ruby 用法指南》指定 80 个字符的行长度。
- 4. 《Python 风格指南》指定 79 个字符的行长度。

行长度在 JavaScript 风格指南中较少见，但 Crockford 的代码约定指定了 80 个字符的行长度。我也倾向于将行长度保持在 80 个字符。

## 换行

当一行达到最大字符长度时，必须手动拆分为两行。换行通常在运算符之后进行，下一行缩进两级。例如（缩进为四个空格）：

```
// Good: Break after operator, following line indented two levels
callAFunction(document, element, window, "some string value", true, 123,
    navigator);
```

```
// Bad: Following line indented only one level
callAFunction(document, element, window, "some string value", true, 123,
navigator);
```

```
// Bad: Break before operator
callAFunction(document, element, window, "some string value", true, 123
, navigator);
```

在此示例中，逗号是一个运算符，因此应放在前一行的最后。这种位置很重要，因为 ASI 机制在某些情况下可能会在行尾结束一条语句。通过始终以运算符结尾，ASI 不会发挥作用并引入可能的错误。

语句也应使用相同的换行模式：

```
if (isLeapYear && isFebruary && day == 29 && isYourBirthday &&
    noPlans) {
    waitAnotherFourYears();
}
```

在此处，if 语句的控制条件在 && 运算符之后拆分到第二行。请注意，if 语句的主体仍然只缩进一级，以便于阅读。

此规则有一个例外。当为变量赋值时，换行的行应紧跟在赋值的第一部分下方。例如：

```
var result = something + anotherThing + yetAnotherThing + somethingElse + anotherSomethingElse;
```

此代码将变量 anotherSomethingElse 与第一行上的 something 对齐，确保可读性并为换行的行提供上下文。

## 空行

代码风格中一个常被忽视的方面是空行的使用。一般来说，代码应该看起来像一系列段落，而不是一连串连续的文本块。应使用空行将相关的代码行与不相关的代码行分开。第 5 页前一节“缩进级别”中的示例非常适合添加一些额外的空行以提高可读性。以下是原始示例：

```
if (wl && wl.length) {
    for (i = 0, l = wl.length; i < l; ++i) {
        p = wl[i];
        type = V.Lang.type(p);
        if (s.hasOwnProperty(p)) {
            if (merge && type == 'object') {
                V.mix(r[p], s[p]);
            } else if (ov || !(p in r)) {
                r[p] = s[p];
            }
        }
    }
}
```

以下是插入几个空行后重写的示例：

```
if (wl && wl.length) {

    for (i = 0, l = wl.length; i < l; ++i) {

        p = wl[i];
        type = V.Lang.type(p);

        if (s.hasOwnProperty(p)) {

            if (merge && type == 'object') {
                V.mix(r[p], s[p]);
            } else if (ov || !(p in r)) {
                r[p] = s[p];
            }
        }
    }
}
```

此示例遵循的准则是在每个流程控制语句（如 if 和 for）之前添加一个空行。这样做可以让你更轻松地阅读语句。

一般来说，添加空行也是个好主意：

- 方法之间
- 方法中的局部变量与其第一条语句之间
- 多行或单行注释之前
- 方法内部逻辑部分之间，以提高可读性

主要的风格指南都没有关于空行的具体建议，尽管 Crockford 的代码约定确实建议谨慎使用它们。

## 命名

> “计算机科学中只有两个难题：缓存失效和命名事物。” —— Phil Karlton

你编写的大部分代码都涉及变量和函数，因此为这些变量和函数确定命名规范对于全面理解代码非常重要。JavaScript 的核心 ECMAScript 采用一种称为驼峰命名法的约定编写。驼峰命名以小写字母开头，每个后续单词以大写字母开头。例如：

```
var thisIsMyName;
var anotherVariable;
var aVeryLongVariableName;
```

一般来说，你应始终使用遵循所用核心语言的命名规范，因此驼峰命名法是大多数 JavaScript 开发者命名变量和函数的方式。Google JavaScript 风格指南、SproutCore 风格指南和 Dojo 风格指南都在大多数情况下指定使用驼峰命名法。

即使采用了驼峰命名法这一通用命名规范，通常也会指定一些更具体的命名风格。

![](img/b5952fb0eafff982c42c2013b569fa4e_28_0.png)

另一种称为匈牙利命名法的表示法在 2000 年左右的 JavaScript 中很流行。这种表示法涉及在名称开头加上变量类型标识符，例如字符串的 sName 和整数的 iCount。这种风格现在已不再受欢迎，也没有任何主要风格指南推荐。

## 变量和函数

变量名始终使用驼峰命名法，并应以名词开头。以名词开头有助于将变量与函数区分开来，函数应以动词开头。以下是一些示例：

```
// Good
var count = 10;
var myName = "Nicholas";
var found = true;
```

```
// Bad: Easily confused with functions
var getCount = 10;
var isFound = true;
```

```
// Good
function getName() {
    return myName;
}
```

```
// Bad: Easily confused with variable
function getName() {
    return myName;
}
```

变量命名更多是一门艺术而非科学，但一般来说，你应尽量使变量名尽可能简短以表达要点。尽量让变量名指示其值的数据类型。例如，count、length 和 size 等名称暗示数据类型为数字，而 name、title 和 message 等名称暗示数据类型为字符串。i、j 和 k 等单字符变量名通常保留用于循环。使用暗示数据类型的名称可以让其他人以及你自己更容易理解代码。

应避免使用无意义的名称。foo、bar 和 temp 等名称，尽管是开发者工具箱的一部分，但并未为变量赋予任何含义。在不了解所有上下文的情况下，另一名开发者无法理解变量的用途。

对于函数和方法名称，第一个词应始终是动词，该动词有一些常见的约定：

| 动词 | 含义 |
| --- | --- |
| can | 函数返回布尔值 |
| has | 函数返回布尔值 |
| is | 函数返回布尔值 |
| get | 函数返回非布尔值 |
| set | 函数用于保存值 |

将这些约定作为起点可以使代码更易读。以下是一些示例：

```
if (isEnabled()) {
    setName("Nicholas");
}
```

```
if (getName() == "Nicholas") {
    doSomething();
}
```

尽管没有任何流行的风格指南在函数名称方面深入到这种细节程度，但这些是 JavaScript 开发者中的约定俗成标准，可以在许多流行库中找到。

![](img/b5952fb0eafff982c42c2013b569fa4e_30_0.png)

jQuery 显然不遵循函数的此命名约定，部分原因是 jQuery 中方法的使用方式，因为许多方法既充当 getter 又充当 setter。例如，$("body").attr("class") 返回 class 属性的值，而 $("body").attr("class", "selected") 设置 class 属性的值。尽管如此，我仍建议为函数名称使用动词。

## 常量

在 ECMAScript 6 之前，JavaScript 没有正式的常量概念。然而，这并没有阻止开发者定义用作常量的变量。为了区分普通变量（旨在具有变化值的变量）和常量（初始化为某个值且永不改变的变量），演化出了一种常见的命名约定。该约定源自 C 语言，使用全大写字母并用下划线分隔单词，例如：

```
var MAX_COUNT = 10;
var URL = "http://www.nczonline.net/";
```

请记住，这些只是使用不同命名约定的变量，因此仍然可能覆盖这些值。使用这种截然不同的约定，普通变量和常量很容易区分。请考虑以下示例：

```
if (count < MAX_COUNT) {
    doSomething();
}
```

在此代码中，很容易看出 count 是可能变化的变量，而 MAX_COUNT 是旨在永不改变的变量。这种约定为底层代码增加了另一层语义。

Google JavaScript 风格指南、SproutCore 风格指南和 Dojo 风格指南都指定常量应以这种方式格式化（Dojo 风格指南还允许将常量指定为 Pascal 大小写；参见下一节）。

## 构造函数

JavaScript 构造函数只是通过 new 运算符用于创建对象的函数。该语言包含许多内置构造函数，例如 Object 和 RegExp，开发者可以添加自己的构造函数来创建新类型。与



other naming conventions, constructors follow the native language, so constructors are formatted using Pascal case.

其他命名约定中，构造函数遵循原生语言，因此构造函数使用 Pascal 大小写格式。

Pascal case is the same as camel case except that the initial letter is uppercase. So instead of `anotherName`, you would use `AnotherName`. Doing so helps to differentiate constructors from both variables and nonconstructor functions. Constructor names also are typically nouns, as they are used to create instances of a type. Here are some examples:

Pascal 大小写与驼峰大小写相同，只是首字母大写。因此，你应使用 `AnotherName` 而不是 `anotherName`。这样做有助于将构造函数与变量和非构造函数区分开来。构造函数名称通常也是名词，因为它们用于创建类型的实例。以下是一些示例：

```
// Good
constructor Person(name) {
    this.name = name;
}
```

```
Person.prototype.sayName = function() {
    alert(this.name);
};
```

```
var me = new Person("Nicholas");
```

Following this convention also makes it easier to spot errors later. You know that functions whose names are nouns in Pascal case must be preceded by the `new` operator. Consider the following:

遵循此约定也能更容易地在以后发现错误。你知道，名称是 Pascal 大小写名词的函数必须由 `new` 运算符前置。请考虑以下内容：

var me = Person("Nicholas");
var you = getPerson("Michael");

Here, line 1 should jump out at you as a problem to you, but line 2 looks okay according to the conventions already laid out in this chapter.

在这里，第 1 行应该让你立即看出这是一个问题，但根据本章已阐述的约定，第 2 行看起来没问题。

Crockford's Code Conventions, the Google JavaScript Style Guide, and the Dojo Style Guide all recommend this practice. JSLint will warn if a constructor is found without an initial uppercase letter or if a constructor function is used without the `new` operator. JSHint will warn if a constructor is found without an initial uppercase letter only if you add the special `newcap` option.

Crockford 代码约定、Google JavaScript 风格指南和 Dojo 风格指南都推荐这种做法。如果发现构造函数没有大写字母开头，或者构造函数未使用 `new` 运算符，JSLint 会发出警告。只有在添加特殊 `newcap` 选项的情况下，JSHint 才会在发现构造函数没有大写字母开头时发出警告。

## Literal Values

## 字面量值

JavaScript has several types of primitive literal values: strings, numbers, booleans, `null`, and `undefined`. There are also object literals and array literals. Of these, only booleans are self-explanatory in their use. All of the other types require a little bit of thought as to how they should be used for optimum clarity.

JavaScript 有几种原始字面量值类型：字符串、数字、布尔值、`null` 和 `undefined`。还有对象字面量和数组字面量。其中，只有布尔值在使用上是不言自明的。其他所有类型都需要稍加思考，以确定如何使用才能达到最佳清晰度。

## Strings

## 字符串

Strings are unique in JavaScript, in that they can be indicated by either double quotes or single quotes. For example:

字符串在 JavaScript 中是独特的，因为它们可以用双引号或单引号表示。例如：

```
// Valid JavaScript
var name = "Nicholas says, \"Hi.\"";
```

```
// Also valid JavaScript
var name = "Nicholas says, \"Hi\"";
```

Unlike other languages such as Java and PHP, there is absolutely no functional difference between using double quotes and single quotes for strings. They behave exactly the same, except that the string delimiter must be escaped. So in this example, in the string using double quotes, we had to escape the double quote characters, and in the string using single quotes, we did not. What matters is that you pick a single style and stick with it throughout the code base.

与 Java 和 PHP 等其他语言不同，在字符串中使用双引号和单引号绝对没有功能差异。它们的行为完全相同，只是字符串分隔符必须转义。因此，在此示例中，在使用双引号的字符串中，我们必须转义双引号字符，而在使用单引号的字符串中，则不需要。重要的是，你要选择一种风格并在整个代码库中始终如一地使用它。

Crockford's Code Conventions and the jQuery Core Style Guide both specify the use of double quotes for strings. The Google JavaScript Style Guide specifies the use of single quotes for strings. I prefer using double quotes, because I tend to switch back and forth between writing Java and JavaScript frequently. Because Java uses only double quotes for strings, I find it easier to switch between contexts by maintaining that convention in JavaScript. This sort of issue should always be a consideration when developing conventions: do what makes it easiest for engineers to do their jobs.

Crockford 代码约定和 jQuery 核心风格指南都规定字符串使用双引号。Google JavaScript 风格指南规定字符串使用单引号。我更喜欢使用双引号，因为我经常在编写 Java 和 JavaScript 之间切换。由于 Java 仅对字符串使用双引号，我发现通过在 JavaScript 中保持该约定，在上下文之间切换更容易。在制定约定时，这类问题应始终予以考虑：做让工程师工作最轻松的事情。

Another aspect of strings is the hidden ability to create multiline strings. This feature was never specified as part of the JavaScript language but still works in all engines:

字符串的另一个方面是隐藏的创建多行字符串的能力。此功能从未作为 JavaScript 语言的一部分指定，但在所有引擎中仍然有效：

```
// Bad
var longString = "Here's the story, of a man \\
 named Brady.";
```

Although this is technically invalid JavaScript syntax, it effectively creates a multiline string in code. This technique is generally frowned upon because it relies on a language quirk rather than a language feature, and it is explicitly forbidden in the Google JavaScript Style Guide. Instead of using multiline strings, split the string into multiple strings and concatenate them together:

虽然这在技术上是无效的 JavaScript 语法，但它实际上在代码中创建了一个多行字符串。这种技术通常不被推荐，因为它依赖于语言的怪癖而非语言特性，并且在 Google JavaScript 风格指南中被明确禁止。不要使用多行字符串，而是将字符串拆分为多个字符串并将它们连接在一起：

```
// Good
var longString = "Here's the story, of a man " +
    "named Brady.";
```

## Numbers

## 数字

The number type is unique to JavaScript, because all types of numbers—integers and floats—are stored in the same data type. There are also several literal formats for numbers to represent various numeric formats. Most formats are fine to use, but some are quite problematic:

数字类型在 JavaScript 中是独特的，因为所有类型的数字——整数和浮点数——都存储在同一数据类型中。还有几种数字字面量格式用于表示各种数值格式。大多数格式可以使用，但有些格式相当有问题：

```
// Integer
var count = 10;
```

```
// Decimal
var price = 10.0;
var price = 10.00;
```

```
// Bad Decimal: Hanging decimal point
var price = 10.;
```

```
// Bad Decimal: Leading decimal point
var price = .1;
```

```
// Bad: Octal (base 8) is deprecated
var num = 010;
```

```
// Hexadecimal (base 16)
var num = 0xA2;
```

```
// E-notation
var num = 1e23;
```

The first two problematic numeric formats are the hanging decimal point, such as 10., and the leading decimal point, such as .1. Each format has the same problem: it's hard to know if the omission of values before or after the decimal point are intentional. It could very well be that the developer mistyped the value. It's a good idea to always include digits before and after the decimal point to avoid any confusion. These two formats are explicitly forbidden in the Dojo Style Guide. Both JSLint and JSHint warn when one of these two patterns is found.

前两种有问题的数字格式是悬浮小数点（如 10.）和前导小数点（如 .1）。每种格式都有同样的问题：难以判断小数点前后省略值是否有意。很有可能是开发人员输入错误。最好始终在小数点前后都包含数字，以避免任何混淆。Dojo 风格指南明确禁止这两种格式。JSLint 和 JSHint 在发现这两种模式之一时都会发出警告。

The last problematic numeric format is the octal format. JavaScript's support of octal numbers has long been a source of error and confusion. The literal number 010 doesn't represent 10; it represents 8 in octal. Most developers aren't familiar with octal format, and there's rarely a reason to use it, so the best approach is to disallow octal literals in code. Although not called out in any of the popular style guides, both JSLint and JSHint will warn when they come across an octal literal.

最后一种有问题的数字格式是八进制格式。JavaScript 对八进制数的支持长期以来一直是错误和混淆的根源。字面量数字 010 不表示 10；在八进制中它表示 8。大多数开发人员不熟悉八进制格式，而且很少有理由使用它，因此最好的方法是在代码中禁止八进制字面量。尽管没有任何流行的风格指南明确指出这一点，但 JSLint 和 JSHint 在遇到八进制字面量时都会发出警告。

## Null

## 空值

The special value null is often misunderstood and confused with undefined. This value should be used in just a few cases:

特殊值 null 经常被误解并与 undefined 混淆。此值应仅在少数几种情况下使用：

- To initialize a variable that may later be assigned an object value
- 为可能稍后被赋予对象值的变量进行初始化
- To compare against an initialized variable that may or may not have an object value
- 与可能或可能没有对象值的已初始化变量进行比较
- To pass into a function where an object is expected
- 传递给期望对象的函数
- To return from a function where an object is expected
- 从期望对象的函数中返回

There are also some cases in which null should not be used:

也有一些不应使用 null 的情况：

- Do not use null to test whether an argument was supplied.
- 不要使用 null 来测试是否提供了参数。
- Do not test an uninitialized variable for the value null.
- 不要测试未初始化变量的值是否为 null。

Here are some examples:

以下是一些示例：

```
// Good
var person = null;
```

```
// Good
function getPerson() {
    if (condition) {
        return new Person("Nicholas");
    } else {
        return null;
    }
}
```

```
// Good
var person = getPerson();
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing against uninitialized variable
var person;
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing to see whether an argument was passed
function doSomething(arg1, arg2, arg3, arg4) {
    if (arg1 !== null) {
        doSomethingElse();
    }
}
```

The best way to think about null is as a placeholder for an object. These rules are not covered by any major style guide but are important for overall maintainability.

思考 null 的最佳方式是将其视为对象的占位符。这些规则未被任何主要风格指南涵盖，但对整体可维护性很重要。

![](img/b5952fb0eafff982c42c2013b569fa4e_34_0.png)

A longer discussion around the pitfalls of null is found in Chapter 8.

关于 null 陷阱的更长讨论见第 8 章。

## Undefined

## 未定义值

The special value undefined is frequently confused with null. Part of the confusion is that null === undefined is true. However, these two values have two very different uses. Variables that are not initialized have an initial value of undefined, which essentially means the variable is waiting to have a real value. For example:

特殊值 undefined 经常与 null 混淆。部分混淆在于 null === undefined 为 true。然而，这两个值有两种非常不同的用途。未初始化的变量具有初始值 undefined，这基本上意味着变量正在等待一个真实值。例如：

```
// Bad
var person;
console.log(person === undefined); // true
```

Despite this working, I recommend avoiding the use of undefined in code. This value is frequently confused with the typeof operator returning the string "undefined" for a value. In fact, the behavior is quite confusing, because typeof will return the string "undefined" both for variables whose value is undefined and for undeclared variables. Example:

尽管这有效，但我建议避免在代码中使用 undefined。此值经常与 typeof 运算符为值返回字符串 "undefined" 混淆。事实上，这种行为非常令人困惑，因为 typeof 对于值为 undefined 的变量和未声明的变量都会返回字符串 "undefined"。示例：

```
// foo is not declared
var person;
console.log(typeof person); // "undefined"
console.log(typeof foo); // "undefined"
```

In this example, both person and foo cause typeof to return "undefined" even though they behave very different in almost every other way (trying to use foo in a statement will cause an error, but using person will not).

在此示例中，person 和 foo 都会导致 typeof 返回 "undefined"，尽管它们在几乎所有其他方面的行为都非常不同（在语句中尝试使用 foo 会导致错误，但使用 person 不会）。

By avoiding the use of the special value undefined, you effectively keep the meaning of typeof returning "undefined" to a single case: when a variable hasn't been declared. If you're using a variable that may or may not be assigned an object value later on, initialize it to null:

通过避免使用特殊值 undefined，你实际上将 typeof 返回 "undefined" 的含义限制在单一情况：即变量未声明时。如果你正在使用一个可能或可能不会稍后被赋予对象值的变量，请将其初始化为 null：

```
// Good
var person = null;
console.log(person == null); // true
```

Setting a variable to null typically indicates your intent for that variable; it should eventually contain an object. The typeof operator returns "object" for a null value, so it can be differentiated from undefined.

将变量设置为 null 通常表明你对该变量的意图；它最终应包含一个对象。typeof 运算符对 null 值返回 "object"，因此可以将其与 undefined 区分开。

## Object Literals

## 对象字面量

Object literals are a popular way to create new objects with a specific set of properties, as opposed to explicitly creating a new instance of Object and then adding properties. For example, this pattern is rarely used:

对象字面量是创建具有特定属性集的新对象的流行方式，而不是显式创建 Object 的新实例然后添加属性。例如，这种模式很少使用：

```
// Bad
var book = new Object();
book.title = "Maintainable JavaScript";
book.author = "Nicholas C. Zakas";
```

Object literals allow you to specify all of the properties within two curly braces. Literals effectively perform the same tasks as their nonliteral counterparts, just with more compact syntax.

对象字面量允许你在两个花括号内指定所有属性。字面量实际上执行与其非字面量对应物相同的任务，只是语法更紧凑。

When defining object literals, it's typical to include the opening brace on the first line, then each property-value pair on its own line, indented one level, then the closing brace on its own line. For example:

定义对象字面量时，通常在第一行包含左花括号，然后每个属性-值对各占一行并缩进一级，最后右花括号单独占一行。例如：

```
// Good
var book = {
    title: "Maintainable JavaScript",
    author: "Nicholas C. Zakas"
};
```

This is the format most commonly seen in open source JavaScript code. Though it's not commonly documented, the Google JavaScript Style Guide does recommend this format. Crockford's Code Conventions recommends using object literals over the Object constructor but does not specify a particular format.

这是开源 JavaScript 代码中最常见的格式。尽管通常不予记录，但 Google JavaScript 风格指南确实推荐这种格式。Crockford 代码约定推荐使用对象字面量而非 Object 构造函数，但不指定特定格式。





## 数组字面量

数组字面量，与对象字面量一样，是定义 JavaScript 数组的一种更紧凑的方式。显式使用 `Array` 构造函数，如本示例所示，通常不被推荐：

```
// Bad
var colors = new Array("red", "green", "blue");
var numbers = new Array(1, 2, 3, 4);
```

与使用 `Array` 构造函数不同，你可以使用两个方括号并包含数组的初始成员：

```
// Good
var colors = [ "red", "green", "blue" ];
var numbers = [ 1, 2, 3, 4 ];
```

这种模式在 JavaScript 中广泛使用且非常常见。它也得到 Google JavaScript 风格指南和 Crockford 代码规范的推荐。

注释通常是编码中最不受欢迎的部分。它们与文档危险地接近，而文档正是任何开发者都不想花时间去做的事情。然而，注释对于代码的整体可维护性至关重要。打开一个没有任何注释的文件可能看起来像是一场有趣的冒险，但当有截止日期需要满足时，这项任务就会变成酷刑。适当编写的注释有助于讲述代码的故事，让其他开发者能够进入故事的某个部分，而无需听完开头。风格指南并不总是涵盖注释风格，但我认为它们足够重要，值得拥有自己的章节。

JavaScript 支持两种不同类型的注释：单行注释和多行注释。

## 单行注释

单行注释通过使用两个斜杠创建，并在行尾结束：

```
// Single-line comment
```

许多人喜欢在两个斜杠后加一个空格以区分注释文本。单行注释有三种用法：

- 独占一行，解释注释后面的行。该行前面应始终有一个空行。注释应与后面的行处于相同的缩进级别。
- 作为代码行末尾的尾随注释。代码和注释之间应至少有一个缩进级别。注释不应超过最大行长度。如果超过了，则将注释移至代码行上方。
- 用于注释掉大段代码（许多编辑器会自动注释掉多行）。

除非你要注释掉大段代码，否则不应在连续行上使用单行注释。当需要长注释文本时，应使用多行注释。

以下是一些示例：

```
// Good
// if (condition) {
    // if you made it here, then all security checks passed
    // allowed();
}

// Bad: No empty line preceding comment
if (condition) {
    // if you made it here, then all security checks passed
    // allowed();
}

// Bad: Wrong indentation
if (condition) {
    // if you made it here, then all security checks passed
    allowed();
}

// Good
var result = something + somethingElse; // somethingElse will never be null

// Bad: Not enough space between code and comment
var result = something + somethingElse;// somethingElse will never be null

// Good
// if (condition) {
    // doSomething();
    //
    // thenDoSomethingElse();
// }

// Bad: This should be a multiline comment
// What you want to do is determine whether the condition is true
// and only then allow the user in. The condition is calculated
// from several different functions and may change during the
// lifetime of the session.
if (condition) {
    // if you made it here, then all security checks passed
    allowed();
}
```

## 多行注释

多行 /* 注释能够跨越多行。它们以 /* 开始，以 */ 结束。多行注释不需要跨越多行；这个选择由你决定。以下都是有效的多行注释：

```
/* My comment */

/* Another comment.
   This one goes to two lines. */

/*
   Yet another comment.
   Also goes to a second line.
*/
```

虽然所有这些注释在技术上都是有效的，但我更喜欢 Java 风格的多行注释模式。Java 风格是至少有三行：一行用于 /*，一行或多行以 * 开头并与上一行的 * 对齐，最后一行用于 */。生成的注释如下所示：

```
/*
 * Yet another comment.
 * Also goes to a second line.
 */
```

结果是一个更易读的注释，在左侧以星号对齐。NetBeans 和 Eclipse 等 IDE 会自动为你插入这些前导星号。

多行注释始终紧跟在其描述的代码之前。与单行注释一样，多行注释前面应有一个空行，并且应与所描述的代码处于相同的缩进级别。以下是一些示例：

```
// Good
if (condition) {

    /*
     * if you made it here,
     * then all security checks passed
     */
    allowed();
}
```

```
// Bad: No empty line preceding comment
if (condition) {
    /*
     * if you made it here,
     * then all security checks passed
     */
    allowed();
}
```

```
// Bad: Missing a space after asterisk
if (condition) {
/*
* if you made it here,
* then all security checks passed
*/
allowed();
}
```

```
// Bad: Wrong indentation
if (condition) {
/*
* if you made it here,
* then all security checks passed
*/
allowed();
}
```

```
// Bad: Don't use multiline comments for trailing comments
var result = something + somethingElse; /*somethingElse will never be null*/
```

## 使用注释

何时添加注释一直是开发者之间争论不休的话题。一般指导原则是：当某事不明确时添加注释，当代码本身显而易见时则不添加注释。例如，本示例中的注释并未为代码增加任何理解：

```
// Bad
var count = 10;
```

仅从代码就可以看出 count 正在被初始化。注释完全没有增加任何价值。另一方面，如果值 10 具有某种你无法仅通过查看代码就知道的特殊含义，那么注释就会非常有用：

```
// Good
// Changing this value will make it rain frogs
var count = 10;
```

虽然通过更改 count 的值来让青蛙下雨听起来难以置信，但这是一个好注释的示例，因为它告诉了你原本不会知道的事情。想象一下，如果你更改了值，然后开始下青蛙雨……你会多么困惑……全都因为缺少了注释。

因此，一般规则是在注释能澄清代码的地方添加注释。

## 难以理解的代码

难以理解的代码应始终添加注释。根据代码的功能，你可以使用一个多行注释、多个单行注释，或两者的某种组合。关键是让其他人理解代码的目的。例如，以下是 YUI 库 Y.mix() 方法中的一些代码：

```
// Good

if (mode) {

    /*

     * In mode 2 (prototype to prototype and object to object), we recurse

     * once to do the proto to proto mix. The object to object mix will be

     * handled later on.

     */

    if (mode == 2) {

        Y.mix(receiver.prototype, supplier.prototype, overwrite,

                whitelist, 0, merge);

    }

}

/*

 * Depending on which mode is specified, we may be copying from or to

 * the prototypes of the supplier and receiver.

 *

 * from = mode == 1 | mode == 3 ? supplier.prototype : supplier;

 * to   = mode == 1 | mode == 4 ? receiver.prototype : receiver;

 */

/* If either the supplier or receiver doesn't actually have a

 * prototype property, then we could end up with an undefined from

 * or to. If that happens, we abort and return the receiver.

 */

if (!([from | to]) {

    return receiver;

}

} else {

    from = supplier;

    to = receiver;

}
```

Y.mix() 方法使用常量来确定如何继续。mode 参数相当于其中一个常量，但仅从数值很难理解每个常量的含义。代码注释良好，因为它解释了原本看起来是复杂决策的内容。

## 潜在的作者错误

另一个适合添加注释的好时机是代码看起来有错误时。团队经常会被那些发现一些看起来有问题的代码并试图修复它的好心开发者所困扰。但代码并不是问题的根源，因此“修复”它实际上会创建一个需要追踪的问题。每当你重写


代码可能在其他开发者看来不正确，请务必添加注释。以下是来自 YUI 的另一个示例：

```
while (element && element === element[axis])) { // NOTE: assignment
    if ((all || element[TAG_NAME]) &&
        (!fn || fn(element)) {
        return element;
    }
}
```

在这种情况下，开发者在 while 循环的控制条件中使用了赋值运算符。这不是标准做法，通常会被代码检查工具标记为问题。如果你不熟悉这段代码，并且在没有注释的情况下遇到这一行，很容易认为这是一个错误，而作者本意是使用相等运算符 == 而不是赋值运算符 =。该行末尾的注释表明使用赋值运算符是有意为之。现在，任何后来阅读代码的开发者都不太可能做出错误的“修复”。

## 浏览器特定的 Hack

JavaScript 开发者常被迫使用低效、不优雅甚至十分粗糙的代码，以使旧版浏览器能正确运行。这种行为实际上是一种特殊的潜在作者错误：代码如果不明显地执行浏览器特定操作，可能会被误认为是错误。以下是 YUI 库中 Y.DOM.contains() 方法的示例：

```
var ret = false;

if ( !needle || !element || !needle[NODE_TYPE] || !element[NODE_TYPE] ) {
    ret = false;
} else if (element.contains) {
    // IE & Safari contains() fail
    // if needle is not an ELEMENT_NODE
    if (needle.nodeType !== 1 || !element.contains(needle) === 1) {
        ret = element.contains(needle);
    } else {
        ret = Y.DOM.bruteContains(element, needle);
    }
} else if (element[COMPARE_DOCUMENT_POSITION]) { // gecko
    if (element == needle || !!(element[COMPARE_DOCUMENT_POSITION](needle) & 16)) {
        ret = true;
    }
}

return ret;
```

这段代码的第 6 行有一条非常重要的注释。尽管 Internet Explorer 和 Safari 都原生包含 contains() 方法，但如果 needle 不是元素，该方法会失败。因此，只有在浏览器是 Opera 或 needle 是元素（nodeType 为 1）时才应使用该方法。关于浏览器的注释，以及为什么需要 if 语句，不仅确保将来没有人会意外更改它，还允许作者日后重新审视这段代码，并意识到可能是时候验证较新版本的 Internet Explorer 和 Safari 是否存在相同问题了。

## 文档注释

文档注释在技术上并非 JavaScript 的一部分，但却是一种非常普遍的做法。文档注释可能有多种格式，但最流行的是与 Javadoc 文档格式匹配的形式：以多行注释开头，开头多一个星号（/**），后跟描述，再后跟一个或多个由 @ 符号标记的属性。以下是 YUI 的示例：

```
/**
 * Returns a new object containing all of the properties of all the supplied
 * objects. The properties from later objects will overwrite those in earlier
 * objects.
Passing in a single object will create a shallow copy of it. For a deep copy,
use `clone()`.
@method merge
@param {Object} objects* One or more objects to merge.
@return {Object} A new merged object.
*/
var merge = function () {
    var args = arguments,
        i = 0,
        len = args.length,
        result = {};
    for (; i < len; ++i) {
        Y.mix(result, args[i], true);
    }
    return result;
};
```

YUI 库使用其自身的工具 YUIDoc 从这些注释生成文档。然而，该格式与与库无关的 JSDoc Toolkit 几乎完全相同，后者广泛用于开源项目以及 Google 内部。YUIDoc 与 JSDoc Toolkit 之间的关键区别在于，YUIDoc 在文档注释中同时支持 HTML 和 Markdown，而 JSDoc Toolkit 仅支持 HTML。

强烈建议你在 JavaScript 中使用文档生成器。注释的格式应与你使用的工具匹配，但 JavaDoc 风格的文档注释在许多文档生成器中都得到良好支持。使用文档注释时，你应确保记录以下内容：

- *所有方法*
  请务必包含方法的描述、预期参数和可能的返回值。

- *所有构造函数*
  注释应包含自定义类型的用途和预期参数。

- *所有带有文档方法的对象*
  如果对象具有一个或多个带有文档注释的方法，那么它也必须被记录，以便正确生成文档。

当然，确切的注释格式以及注释的使用方式，最终将由你选择的文档生成器决定。

## 语句和表达式

在 JavaScript 中，if 和 for 等语句有两种用法：用于多行包含内容时使用花括号，或用于单行包含内容时不使用花括号。例如：

```
// Bad, though technically valid JavaScript
if(condition)
    doSomething();

// Bad, though technically valid JavaScript
if(condition) doSomething();

// Good
if (condition) {
    doSomething();
}

// Bad, though technically valid JavaScript
if (condition) { doSomething(); }
```

前两种形式（即不使用花括号的 if 语句）在 Crockford 的代码规范、jQuery 核心风格指南、SproutCore 风格指南和 Dojo 风格指南中均被明确禁止。省略花括号在 JSLint 和 JSHint 中也会默认生成警告。

绝大多数 JavaScript 开发者都同意，块语句应始终使用花括号，并且应始终占据多行而非单行。这是因为省略花括号会造成混淆。请考虑以下代码：

```
if (condition)
    doSomething();
    doSomethingElse();
```

在这段代码中，很难判断作者的意图。这里明显存在一个错误，但无法知道错误是缩进错误（最后一行不应缩进）还是缺少花括号，因为第 2 行和第 3 行都需要在 if 语句内执行。添加花括号能更容易发现错误。以下是另外两个带有错误的示例：

```
if (condition) {
    doSomething();
}
doSomethingElse();

if (condition) {
doSomethingElse();
}
```

在这两个示例中，代码错误都很明显，因为两者都有明显的缩进错误。花括号能让你非常快速地确定作者的意图，并做出适当的更改，而无需担心改变代码逻辑。

所有块语句都应使用花括号，包括：

- if
- for
- while
- do...while
- try...catch...finally

## 花括号对齐

与块语句相关的第二个主题是花括号的对齐。花括号对齐有两种主要风格。第一种是将左花括号放在块语句开始的同一行，如以下示例所示：

```
if (condition) {
    doSomething();
} else {
    doSomethingElse();
}
```

JavaScript 从 Java 继承了这种风格，该风格在《Java 编程语言代码规范》中有记载。这种风格现在也出现在 Crockford 的代码规范、jQuery 核心风格指南、SproutCore 风格指南、Google JavaScript 风格指南和 Dojo 风格指南中。

第二种花括号对齐风格将左花括号放在块语句开始的下一行，如以下示例所示：

```
if (condition)
{
    doSomething();
}
else
{
    doSomethingElse();
}
```

这种风格由 C# 推广开来，因为 Visual Studio 强制执行这种对齐方式。没有主要的 JavaScript 指南推荐这种风格，Google JavaScript 风格指南明确禁止这种风格，原因是担心自动分号插入错误。我的建议是使用前一种花括号对齐格式。

## 块语句间距

块语句第一行周围的间距也是个人偏好的问题。块语句间距有三种主要风格。第一种是语句名、左圆括号和左花括号之间不加空格：

```
if(condition){
    doSomething();
}
```

一些程序员偏好这种风格，因为它更紧凑，尽管也有人抱怨紧凑性反而会妨碍可读性。Dojo 风格指南推荐这种风格。

第二种风格是在左圆括号前和右圆括号后加上空格，例如：

```
if (condition) {
    doSomething();
}
```

一些程序员偏好这种风格，因为它使语句类型和条件更易读。这是 Crockford 的代码规范和 Google JavaScript 风格指南推荐的风格。

第三种风格在左圆括号后和右圆括号前加上空格，如下所示：

```
if ( condition ) {
    doSomething();
}
```

这是 jQuery 核心风格指南规定的风格，因为它使语句的所有方面都非常清晰且易读。

我偏好第二种风格，因为它在第一种和第三种风格之间是一个不错的折中方案。

## switch 语句

开发者对 switch 语句往往爱恨交织。关于如何使用 switch 语句以及如何格式化它们，存在不同的看法。这种差异部分源于 switch 语句的血统，它起源于 C 语言，通过 Java 进入 JavaScript，但语法并不完全相同。




尽管语法相似，JavaScript 的 switch 语句与其他语言的行为不同：switch 语句中可以使用任何类型的值，任何表达式都可以作为有效的 case。其他语言分别要求使用原始值和常量。

## 缩进

JavaScript 开发者之间对 switch 语句的缩进存在争议。许多人使用 Java 风格格式化 switch 语句，如下所示：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    case "third":
        // code
        break;
    default:
        // code
}
```

此格式的独特之处在于：

- 每个 case 语句相对于 switch 关键字缩进一级。
- 从第二个 case 语句开始，每个 case 语句前后各有一个空行。

使用这种风格时，switch 语句的格式很少包含在样式指南中，主要原因是许多编辑器会自动使用这种格式。

虽然这是我偏好的格式，但 Crockford 的代码规范和 Dojo 样式指南都推荐略有不同的格式：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    case "third":
        // code
        break;
    default:
        // code
}
```

此格式与前一种格式的主要区别在于 `case` 关键字与 `switch` 关键字对齐在同一列。还要注意，语句的各部分之间没有空行。JSLint 默认期望 `switch` 语句使用这种缩进格式，如果 `case` 未与 `switch` 对齐，则会发出警告。该选项也可以通过“容忍混乱的空白”选项打开和关闭。如果包含额外的空行，JSLint 不会发出警告。

与编码风格的其他方面一样，此选择完全取决于个人偏好。

## 贯穿（Fall-through）

另一个常见的争论来源是，从一个 `case` 贯穿到另一个 `case` 是否是可接受的做法。在 `case` 结尾意外省略 `break` 是非常常见的错误来源，因此 Douglas Crockford 主张每个 `case` 应该以 `break`、`return` 或 `throw` 结尾，毫无例外。当一个 `case` 贯穿到另一个 `case` 时，JSLint 会发出警告。

我同意那些认为贯穿是一种可接受的编程方法的人，只要它被明确指示，例如：

```
switch(condition) {
    // obvious fall through
    case "first":
    case "second":
        // code
        break;

    case "third":
        // code

    /* falls through*/
    default:
        // code
}
```

这个 `switch` 语句有两个明显的贯穿。第一个 `case` 贯穿到第二个，这被认为是一种可接受的做法（即使是 JSLint 也是如此），因为仅针对第一个 `case` 没有要运行的语句，并且两个 `case` 语句之间没有额外的行分隔。

第二个例子是 `case "third"`，它贯穿到 `default` 处理程序。这个贯穿用注释标记，以指示开发者的意图。在此代码中，很明显该 `case` 是有意贯穿而不是错误。JSHint 通常在 `case` 贯穿时发出警告，除非你包含此注释，在这种情况下警告被关闭，因为你已表明这不是错误。

Crockford 的代码规范完全禁止 switch 语句中的贯穿。jQuery 核心样式指南提到其代码中使用了贯穿，Dojo 样式指南给出了一个贯穿注释的示例。我的建议是允许贯穿，只要使用注释来表明贯穿是有意的。

## default

关于 switch 的另一个争议点是是否需要 default case。有些人认为即使默认操作是不执行任何操作，也应始终包含 default，如下所示：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    default:
        // do nothing
}
```

你可能会发现遵循此模式的开源 JavaScript 代码，包含 default 并只留下注释说明那里不应该发生任何事情。尽管没有样式指南对此有明确规定，Douglas Crockford 的《JavaScript 编程语言代码规范》和 Dojo 样式指南都将 default 作为其标准 switch 语句格式的一部分。

我的偏好是当没有默认操作时省略 default，并使用注释进行标注，如本示例所示：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    } // no default
```

这样，代码作者的意图就很明确，即不应该有默认操作，并且通过不包含额外不必要的语法来节省一些字节。

## with 语句

with 语句改变了包含上下文对变量的解释方式。它允许访问特定对象的属性和方法，就好像它们是局部变量和函数一样，完全省略对象标识符。with 的意图是减少开发者在近距离使用多个对象成员时需要输入的内容。例如：

```javascript
var book = {
    title: "Maintainable JavaScript",
    author: "Nicholas C. Zakas"
};
var message = "The book is ";
with (book) {
    message += title + " by " + author;
}
```

在此代码中，with 语句用于增强花括号内的标识符解析，允许将 book 的属性访问为变量。问题是很难说清 title 和 author 来自哪里。不清楚这些是 book 的属性，而 message 是局部变量。这种困惑实际上远远超出了开发者范围，JavaScript 引擎和压缩器被迫跳过此部分的优化，以免猜错。

with 语句在严格模式下实际上是被禁止的，会导致语法错误，表明 ECMAScript 委员会认为不应再使用 with。Crockford 的代码规范和 Google JavaScript 样式指南都禁止使用 with。我强烈建议避免使用 with 语句，因为它阻止你轻松地将严格模式应用到代码中（这是我推荐的做法）。

## for 循环

有两种 for 循环：JavaScript 从 C 和 Java 继承的传统 for 循环，以及遍历对象属性的 for-in 循环。这两个循环虽然相似，但有两种非常不同的用途。传统 for 循环通常用于遍历数组的成员，例如：

```javascript
var values = [1, 2, 3, 4, 5, 6, 7],
    i, len;
for (i=0, len=values.length; i < len; i++) {
    process(values[i]);
}
```

修改循环进行方式有两种（除了使用 return 或 throw 语句）。第一种是使用 break 语句。使用 break 会导致循环立即退出，即使循环尚未完成所有迭代也不会继续运行。例如：

```javascript
var values = [ 1, 2, 3, 4, 5, 6, 7 ],
    i, len;

for (i=0, len=values.length; i < len; i++) {
    if (i == 2) {
        break; // no more iterations
        process(values[i]);
    }
}
```

此循环体将执行两次，然后在第三次执行 process() 之前退出，即使 values 数组包含三个以上的项目。

修改循环进行方式的第二种方法是使用 continue。continue 语句会立即退出循环；但是，循环将继续下一次迭代。示例如下：

```javascript
var values = [ 1, 2, 3, 4, 5, 6, 7 ],
    i, len;

for (i=0, len=values.length; i < len; i++) {
    if (i == 2) {
        continue; // skip just this iteration
    }
    process(values[i]);
}
```

此循环体执行两次，跳过第三次，并从第四次迭代开始。然后循环将继续直到最后一次迭代，除非受到其他干扰。

Crockford 的代码规范禁止使用 continue。他的观点是，使用 continue 的代码可以更好地使用条件来编写。例如，前面的示例可以重写为：

```javascript
var values = [ 1, 2, 3, 4, 5, 6, 7 ],
    i, len;

for (i=0, len=values.length; i < len; i++) {
    if (i != 2) {
        process(values[i]);
    }
}
```

Crockford 认为这种模式更易于开发者理解且不易出错。Dojo 样式指南明确指出，continue 和 break 都可以使用。我的建议是尽可能避免使用 continue，但没有理由完全禁止它。代码的可读性应决定其用法。

使用 continue 时，JSLint 会发出警告。使用 continue 时，JSHint 不会发出警告。





## for-in 循环

for-in 循环用于遍历对象的属性。循环不是定义控制条件，而是有条不紊地遍历每个命名的对象属性，并将属性名返回到一个变量中，如下所示：

```
var prop;

for (prop in object) {
    console.log("Property name is " + prop);
    console.log("Property value is " + object[prop]);
}
```

for-in 的一个问题是，它不仅返回实例属性，还返回从原型继承的属性。因此，在遍历自身对象的属性时，你可能会得到意想不到的结果。出于这个原因，最好使用 hasOwnProperty() 将 for-in 循环过滤为仅包含实例属性。示例如下：

```
var prop;

for (prop in object) {
    if (object.hasOwnProperty(prop)) {
        console.log("Property name is " + prop);
        console.log("Property value is " + object[prop]);
    }
}
```

Crockford 的代码规范要求所有 for-in 循环都使用 hasOwnProperty()。默认情况下，JSLint 和 JSHint 都会在 for-in 循环缺少对 hasOwnProperty() 的调用时发出警告（两者都允许关闭此选项）。我的建议是，除非你有意查找原型链，否则始终在 for-in 循环中使用 hasOwnProperty()，在这种情况下，应通过注释加以说明，例如：

```
var prop;

for (prop in object) { // include prototype properties
    console.log("Property name is " + prop);
    console.log("Property value is " + object[prop]);
}
```

与 for-in 循环相关的另一个关注点是其与对象的用法。一个常见的错误是使用 for-in 遍历数组的成员，如下例所示：

```
// Bad
var values = [ 1, 2, 3, 4, 5, 6, 7],
    i;

for (i in values) {
    process(items[i]);
}
```

由于可能导致潜在错误，Crockford 的代码规范和 Google JavaScript 风格指南都不允许这种做法。请记住，`for-in` 遍历的是实例和原型上的对象键，因此不仅限于数组中数值索引的属性。`for-in` 循环绝不应以这种方式使用。

## 变量、函数和运算符

任何 JavaScript 程序的核心都是你编写的用于完成任务的函数。在函数内部，变量和运算符用于移动位并使事情发生。这就是为什么，在掌握 JavaScript 的基本格式后，决定如何使用函数、变量和运算符以降低复杂性并提高可读性非常重要。

### 变量声明

变量声明是通过使用 var 语句完成的。JavaScript 允许在脚本中多次使用 var 语句，并且几乎可以在任何位置使用。这种用法会为开发人员创造有趣的认知问题，因为无论 var 语句在代码中实际出现在哪里，所有 var 语句都会被提升到包含函数的顶部。例如：

```
function doSomething() {
    var result = 10 + value;
    var value = 10;
    return result;
}
```

在这段代码中，变量 value 在声明之前使用是完全有效的，尽管这会导致 result 具有特殊值 NaN。要理解原因，你需要知道 JavaScript 引擎会将这段代码更改为：

```
function doSomething() {
    var result;
    var value;

    result = 10 + value;
    value = 10;

    return result;
}
```

两个 var 语句被提升到函数顶部；初始化随后发生。当变量 value 在第 6 行被使用时，它具有特殊值 undefined，因此 result 变为 NaN（不是数字）。只有在该值最终被赋值为 10 之后，情况才会改变。

开发人员容易忽略变量声明提升的一个领域是 for 语句，其中变量作为初始化的一部分声明：

```
function doSomethingWithItems(items) {
    for (var i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

JavaScript 在 ECMAScript 5 之前没有块级变量声明的概念，因此这段代码实际上等同于以下代码：

```
function doSomethingWithItems(items) {
    var i, len;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

变量声明提升意味着在函数中任何位置定义变量与在函数顶部声明它是相同的。因此，一种流行的风格是将所有变量都声明在函数顶部，而不是分散在各处。简而言之，你最终编写的代码与 JavaScript 引擎解释它的方式相似。

我的建议是将局部变量定义为函数中的第一条语句。Crockford 的代码规范、SproutCore 风格指南和 Dojo 风格指南都推荐这种方法：

```
function doSomethingWithItems(items) {
    var i, len;
    var value = 10;
    var result = value + 10;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

Crockford 还建议在函数顶部使用单个 var 语句：

```
function doSomethingWithItems(items) {
    var i, len,
        value = 10,
        result = value + 10;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

Dojo 风格指南仅在变量彼此相关时才允许合并 var 语句。

我个人的偏好是将所有 var 语句合并，每行一个已初始化的变量。等号应对齐。对于未初始化的变量，它们应出现在最后，如下例所示：

```
function doSomethingWithItems(items) {
    var value = 10,
        result = value + 10,
        i,
        len;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

至少，我建议合并 var 语句，因为这样做可以使代码更小，因此下载速度更快。

### 函数声明

函数声明（就像变量声明一样）会被 JavaScript 引擎提升。因此，在声明函数之前就可以在代码中使用它：

```
// Bad
doSomething();

function doSomething() {
    alert("Hello world!");
}
```

这种方法之所以有效，是因为 JavaScript 引擎将代码解释为如下形式：

```
// Bad
function doSomething() {
    alert("Hello world!");
}

doSomething();
```

由于这种行为，建议 JavaScript 函数始终在使用之前声明。这种设计出现在 Crockford 的代码规范中。Crockford 还建议将局部函数放在包含函数中的变量声明之后立即出现，如下所示：

```
function doSomethingWithItems(items) {
    var i, len,
        value = 10,
        result = value + 10;

    function doSomething(item) {
        // do something
    }

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

当函数在声明之前被使用时，JSLint 和 JSHint 都会发出警告。

此外，函数声明绝不应出现在块语句内部。例如，这段代码的行为不会如预期：

```
// Bad
if (condition) {
    function doSomething() {
        alert("Hi!");
    }
} else {
    function doSomething() {
        alert("Yo!");
    }
}
```

这在不同浏览器中的工作方式会有所不同。大多数浏览器会自动采用第二个声明而不评估 condition；Firefox 会评估 condition 并使用相应的函数声明。这是 ECMAScript 规范中的一个灰色区域，因此应避免。函数声明应仅在条件语句之外使用。Google JavaScript 风格指南明确禁止这种模式。

### 函数调用间距

几乎普遍推荐的函数调用样式是函数名和左括号之间没有空格，这样做是为了将其与块语句区分开。例如：

```
// Good
doSomething(item);
```



```
// Bad: Looks like a block statement
doSomething( item );

// Block statement for comparison
while (item) {
  // do something
}
```

Crockford's Code Conventions 明确指出了这一点。Dojo Style Guide、SproutCore Style Guide 和 Google JavaScript Style Guide 通过代码示例隐式推荐这种风格。

The jQuery Core Style Guide 进一步规定，在左括号之后和右括号之前应包含一个额外的空格，例如：

```
// jQuery-style
doSomething( item );
```

此处的意图是使参数更易于阅读。jQuery Core Style Guide 还列出了这种风格的一些例外，具体涉及传递单个参数的函数，该参数可以是对象字面量、数组字面量、函数表达式或字符串。因此，以下示例均仍被视为有效：

```
// jQuery exceptions
doSomething(function() {});
doSomething({ "item": item });
doSomething([ item ]);
doSomething("Hi!");
```

一般来说，拥有多个例外的风格并不好，因为它们可能会让开发者感到困惑。

## 立即调用函数

JavaScript 允许你声明匿名函数——即没有正式名称的函数——并将这些函数赋值给变量或属性。例如：

```
var doSomething = function() {
  // function body
};
```

此类匿名函数也可以通过在末尾添加括号来立即调用，以将值返回给变量：

```
// Bad
var value = function() {
  // function body
  return {
    message: "Hi!"
  }
}();
```

在前面的示例中，`value` 最终被赋值为一个对象，因为该函数被立即调用。这种模式的问题在于，它看起来非常像将匿名函数赋值给变量。直到你到达最后一行并看到括号之前，你都不知道情况并非如此。这种混淆会阻碍你代码的可读性。

为了使立即调用函数变得显而易见，请在函数周围添加括号，如本示例所示：

```
// Good
var value = (function() {
  // function body

  return {
    message: "Hi"
  };
})();
```

这段代码现在在第一行有一个信号，即左括号，表明函数正在被立即调用。添加括号完全不会改变代码的行为。Crockford's Code Conventions 推荐这种模式，当括号缺失时，JSLint 会发出警告。

## 严格模式

ECMAScript 5 引入了 *严格模式*，这是一种改变 JavaScript 执行和解析方式的方法，旨在减少错误。要将脚本置于严格模式，请使用以下 pragma：

> "use strict";

虽然这看起来像是一个未赋值给变量的字符串，但 ECMAScript 5 JavaScript 引擎将其视为切换到严格模式的命令。该 pragma 在全局和单个函数内部（局部）均有效。然而，通常建议（尽管在任何流行的风格指南中均未记录）避免将 "use strict" 放置在全局作用域中。原因是严格模式适用于单个文件中的所有代码，因此如果你正在合并 11 个文件，其中一个文件启用了全局严格模式，那么所有文件都将被置于严格模式。由于严格模式在略有不同的规则下运行，与非严格模式相比，其他文件中出现错误的可能性很高。出于这个原因，最好避免将 "use strict" 放置在全局作用域中。

以下是一些示例：

```
// Bad - global strict mode
"use strict";

function doSomething() {
  // code
}
```

```
// Good
function doSomething() {
    "use strict";
}
// code
```

如果你希望严格模式适用于多个函数，而无需多次编写 "use strict"，请使用立即调用函数：

```
// Good
(function() {
    "use strict";
    function doSomething() {
    // code
    }
    function doSomethingElse() {
    // code
    }
})();
```

在这个示例中，doSomething() 和 doSomethingElse() 都在严格模式下运行，因为它们包含在指定了 "use strict" 的立即调用函数中。

当在函数外部发现 "use strict" 时，JSLint 和 JSHint 都会发出警告。两者还默认期望所有函数都指定了 "use strict"；这在两个工具中都可以关闭。我建议尽可能在所有地方使用严格模式，以限制常见错误。

## 相等性

由于类型强制转换，JavaScript 中的相等性比较很棘手。类型强制转换会导致特定类型的变量自动转换为另一种类型，以便特定操作成功，这可能会导致一些意外结果。

类型强制转换发生的主要领域之一是使用相等运算符 == 和 !=。当比较的两个值不是相同的数据类型时，这两个运算符会导致类型强制转换（当它们是相同的数据类型时，不会发生强制转换）。代码可能并不总是按你预期的方式运行，这种情况有很多。

如果将数字与字符串进行比较，字符串首先会被转换为数字，然后进行比较。一些示例：

```
// The number 5 and string 5
console.log(5 == "5"); // true

// The number 25 and hexadecimal string 25
console.log(25 == "0x19"); // true
```

执行类型强制转换时，字符串会被转换为数字，就像使用 Number() 转换函数一样。因为 Number() 理解十六进制格式，所以它会在比较发生之前，将看起来像十六进制数的字符串转换为十进制等效值。

如果将布尔值与数字进行比较，则布尔值会在比较之前转换为数字。false 值变为 0，true 变为 1。例如：

```
// The number 1 and true
console.log(1 == true); // true

// The number 0 and false
console.log(0 == false); // true

// The number 2 and true
console.log(2 == true); // false
```

如果其中一个值是对象，而另一个不是，则会调用对象的 valueOf() 方法以获取用于比较的原始值。如果未定义 valueOf()，则改为调用 toString()。此后，比较将继续遵循之前讨论的关于混合类型比较的规则。例如：

```
var object = {
toString: function () {
return "0x19";
}
};

console.log(object == 25); // true
```

该对象被视为等于数字 25，因为其 toString() 方法返回了十六进制字符串 "0x19"，该字符串随后被转换为数字，然后与 25 进行比较。

类型强制转换的最后一种情况发生在 null 和 undefined 之间。这两个特殊值仅根据 ECMAScript 标准的字面意思被视为等效：

```
console.log(null == undefined); // true
```

由于类型强制转换，建议完全避免使用 == 和 !=；相反，应使用 === 和 !==。这些运算符在不进行类型强制转换的情况下执行比较。因此，如果两个值没有相同的数据类型，它们会自动被视为不相等，这使得你的比较语句始终以更一致的方式执行比较。请考虑 == 和 === 在几种情况下的区别：

```
// The number 5 and string 5
console.log(5 == "5"); // true
console.log(5 === "5"); // false

// The number 25 and hexadecimal string 25
console.log(25 == "0x19"); // true
console.log(25 === "0x19"); // false
```

```
// The number 1 and true
console.log(1 === true); // false
console.log(1 == true); // true
```

```
// The number 0 and false
console.log(0 === false); // false
console.log(0 == false); // true
```

```
// The number 2 and true
console.log(2 === true); // false
console.log(2 == true); // false
```

```
var object = {
 toString: function() {
 return "0x19";
 }
};
```

```
// An object and 25
console.log(object == 25); // true
console.log(object === 25); // false
```

```
// Null and undefined
console.log(null === undefined); // false
console.log(null == undefined); // true
```

Crockford's Code Conventions、jQuery Core Style Guide 和 SproutCore Style Guide 都推荐使用 === 和 !==。Crockford 的指南建议始终使用，但特别针对与 false 值（那些会被强制转换为 false 的值，例如 0、空字符串、null 和 undefined）进行比较。jQuery Core Style Guide 仅在意图同时测试 null 和 undefined 时，才允许将 == 用于与 null 的比较。我建议始终不例外地使用 === 和 !==。

JSLint 默认会警告所有 == 和 != 的用法。JSHint 默认会在将 == 和 != 用于与 false 值比较时发出警告。你可以通过添加 eqeqeq 选项来启用对所有 == 和 != 用法的警告。

## eval()

eval() 函数接受一段 JavaScript 代码字符串并执行它。此函数允许开发者下载额外的 JavaScript 代码，或即时生成 JavaScript 代码，然后执行它。例如：

```
eval("alert('Hi!')");
var count = 10;
var number = eval("5 + count");
console.log(count); // 15
```



eval() 函数不是在 JavaScript 内部执行 JavaScript 字符串的唯一方式。也可以使用 Function 构造函数以及 setTimeout() 和 setInterval() 来实现。以下是一些示例：

```
var myFunc = new Function("alert('Hi!')");
setTimeout("document.body.style.background='red'", 50);
setInterval("document.title = 'It is now ' + (new Date())", 1000);
```

大多数 JavaScript 社区认为所有这些都是不良实践。虽然 eval() 有时会在 JavaScript 库中使用（主要与 JSON 相关），但其他三种用法很少，甚至从不使用。一个很好的通用准则是永远不要使用 Function，并且仅在没有其他选项时才使用 eval()。setTimeout() 和 setInterval() 都可以使用，但应该使用函数而不是字符串：

```
setTimeout(function() {
    document.body.style.background='red';
}, 50);
setInterval(function() {
    document.title = 'It is now ' + (new Date());
}, 1000);
```

Crockford 的代码规范禁止使用 eval() 和 Function，以及在与字符串一起使用时禁止使用 setTimeout() 和 setInterval()。jQuery 核心样式指南禁止使用 eval()，除非在某个位置用作 JSON 解析回退。Google JavaScript 样式指南仅允许使用 eval() 将 Ajax 响应转换为 JavaScript 值。

JSLint 和 JSHint 默认会警告使用 eval()、Function、setTimeout() 和 setInterval()。

![](img/b5952fb0eafff982c42c2013b569fa4e_65_0.png)

## 原始包装类型

JavaScript 一个鲜为人知且常被误解的方面是该语言对原始包装类型的依赖。有三种原始包装类型：String、Boolean 和 Number。这些类型中的每一种都作为全局作用域中的构造函数存在，并且每一种都代表其各自原始类型的对象形式。原始包装类型的主要用途是使原始值表现得像对象，例如：

```
var name = "Nicholas";
console.log(name.toUpperCase());
```

尽管 `name` 是一个字符串，它是原始类型，因此不是对象，但你仍然可以使用诸如 `toUpperCase()` 之类的方法，就好像字符串是对象一样。之所以可以这样使用，是因为 JavaScript 引擎在幕后为该语句创建了一个 `String` 类型的新实例。之后，它会被销毁，并在需要时创建另一个。你可以尝试向字符串添加属性来测试此行为：

```
var name = "Nicholas";
name.author = true;
console.log(name.author);    // undefined
```

第二行之后，`author` 属性就消失了。这是因为表示字符串的临时 `String` 对象在第 2 行执行后被销毁，并为第 3 行创建了一个新的 `String` 对象。你也可以自己创建这些对象：

```
// Bad
var name = new String("Nicholas");
var author = new Boolean(true);
var count = new Number(10);
```

虽然可以使用这些原始包装类型，但我强烈建议避免使用它们。开发人员往往会困惑自己是在处理对象还是原始值，从而导致错误。没有理由自己创建这些对象。

Google JavaScript 样式指南禁止使用原始包装类型。如果你尝试使用 `String`、`Number` 或 `Boolean` 创建新对象，JSLint 和 JSHint 都会发出警告。

## 编程实践

> “构建软件设计有两种方法：一种是使其简单到显然没有缺陷，另一种是使其复杂到没有明显缺陷。” —C.A.R. Hoare，1980 年 ACM 图灵奖讲座

本书的第一部分介绍了 JavaScript 的样式指南。样式指南旨在使代码无论由谁编写都看起来相同。样式指南未涵盖的是如何解决常见问题。这就是编程实践的用武之地。

编程实践是另一种代码规范。与关注代码外观的样式指南不同，编程实践关注代码的结果。你可以将编程实践视为食谱——它们帮助开发人员以这种方式编写代码，即最终结果已经预先确定。如果你曾经使用过诸如模型-视图-控制器（MVC）中的观察者模式之类的设计模式，那么你已经熟悉编程实践了。设计模式是解决与软件组织相关的特定问题的编程实践。

本节中的编程实践涵盖非常小的问题。有些人可能将这些实践视为设计模式，但大多数是改善代码整体质量的简单技巧。

JSLint 和 JSHint 除了样式问题外，还包含一些针对编程实践的警告。强烈建议你在 JavaScript 开发中使用其中一种工具，以确保标记出小的和难以发现的问题。

## UI 层的松耦合

在 Web 开发中，用户界面（UI）由三个协同工作的独立层定义：

- HTML 用于定义页面的数据和语义。
- CSS 用于设置页面样式，创建视觉区分。
- JavaScript 用于为页面添加行为，使其更具交互性。

这些 UI 层通常被描绘为 HTML 在底层，CSS 和 JavaScript 层在其上，如图 5-1 所示。

![](img/b5952fb0eafff982c42c2013b569fa4e_70_0.png)

图 5-1. Web 用户界面的层

但实际上，CSS 和 JavaScript 更像是兄弟关系，而不是 JavaScript 依赖于 CSS。可以有只包含 HTML 和 CSS 而没有 JavaScript 的页面，也可以有只包含 HTML 和 JavaScript 而没有 CSS 的页面。我更倾向于将这三层之间的关系视为图 5-2 所示。

将 CSS 和 JavaScript 视为整体 Web 用户界面中地位相同，可以带来更多可能性并消除依赖。例如，JavaScript 不应该依赖 CSS 才能正确运行——它应该能够独立于 CSS 运行，即使两者之间存在一些交互。

![](img/b5952fb0eafff982c42c2013b569fa4e_71_0.png)

图 5-2. Web 用户界面的更新层

## 什么是松耦合？

许多设计模式实际上是解决紧耦合问题的方案。如果两个组件紧密耦合，意味着一个组件直接了解另一个组件，以至于对一个组件的更改通常需要对另一个组件进行更改。例如，假设你有一个名为 error 的 CSS 类，它在整个网站中使用，并嵌入在 HTML 中。如果有一天你决定 error 不是该类的正确名称，并想将其更改为 warning，那么你不仅需要编辑 CSS，还需要编辑所有使用该类的 HTML。HTML 与 CSS 紧密耦合。这只是一个简单的例子。想象一下，当一个系统有几十个或几百个组件时会是多么糟糕的情况。

当你能够对单个组件进行更改而无需更改其他组件时，就实现了松耦合。松耦合对于大型系统的可维护性至关重要，这些系统由不止一个人负责代码的开发和维护。你绝对希望开发人员能够在代码的一个区域进行更改，而不会破坏其他开发人员在代码不同区域所做的工作。

松耦合是通过限制每个组件对更大系统的了解来实现的。本质上，每个组件都需要尽可能“笨”以确保松耦合。组件知道得越少，整个系统通常就越好。

需要牢记一件事：协同工作的组件之间不存在完全没有耦合的情况。在任何系统中，组件之间必然会共享一些知识才能完成工作。这没关系。目标是确保一个组件的更改不需要定期在多个位置进行更改。

松耦合的 Web UI 更容易调试。文本或结构问题只需查看 HTML 即可解决。当出现样式问题时，你知道问题



而修复将在 CSS 中完成。最后，如果存在行为问题，你可以直接转到 JavaScript 来解决问题。这种能力是可维护 Web 界面的关键部分。

## 将 JavaScript 移出 CSS

Internet Explorer 8 及更早版本中有一个功能，有些人喜欢，许多人讨厌：CSS 表达式。CSS 表达式允许你将 JavaScript 直接插入 CSS 中，直接在 CSS 代码内执行计算或其他功能。例如，以下代码将元素的宽度设置为与浏览器宽度匹配：

```
/* Bad */
body {
    width: expression(document.body.offsetWidth + "px");
}
```

CSS 表达式包含在特殊的 expression() 函数中，该函数接受任何 JavaScript 代码。CSS 表达式会被浏览器频繁重新求值，并被认为对性能不佳，甚至被列入 Steve Souders 的书《高性能网站构建指南》(High Performance Web Sites) 中作为应避免的事项（规则 7：避免 CSS 表达式）。

除了性能问题之外，在 CSS 中嵌入 JavaScript 是一场维护噩梦，而我对此有亲身经历。2005 年，有一个 JavaScript 错误被分配给我，从一开始就让我困惑不解。它只在 Internet Explorer 中发生，并且仅在浏览器窗口被调整大小几次时才发生。那时，Internet Explorer 最好的 JavaScript 调试器是 Visual Studio，但它未能定位问题的根源。我花了一整天时间设置断点并插入 alert() 语句，试图弄清楚发生了什么。

到一天结束时，我不得不接受我最不喜欢的调试方法：系统性地删除代码。我逐个文件地删除 JavaScript，并尝试重现问题。我很快就感到沮丧，于是直接从页面中删除了所有 JavaScript。错误仍然存在。我难以置信地看着电脑屏幕。页面上没有任何 JavaScript，怎么会出现 JavaScript 错误——这怎么可能呢？

直到今天，我仍然不确定是什么最终促使我去查看 CSS。那时我甚至不确定自己在寻找什么。我只是从 CSS 的顶部开始，慢慢向下滚动，看是否有什么会引起我的注意。最后，我看到了导致问题的 CSS 表达式。当我删除它时，JavaScript 错误消失了。

这次经历促使我制定了本章中的规则。我花了一整天时间在 JavaScript 中查找 JavaScript 错误，而它实际上在 CSS 中。实际错误甚至并不难解决，但在我（合理地）不期望找到它的系统部分中追踪错误，却耗费了大量时间。

幸运的是，Internet Explorer 9 删除了对 CSS 表达式的支持，但旧版 Internet Explorer 在全世界仍在使用。尽管使用 CSS 表达式来弥补这些旧浏览器缺失的某些功能很诱人，但请抵制这种诱惑，为自己节省大量时间和精力。将 JavaScript 移出你的 CSS。

## 将 CSS 移出 JavaScript

保持 CSS 与 JavaScript 之间这种清晰的分离有时可能具有挑战性。这两种语言配合得相当好，因此在 JavaScript 中操作样式数据很诱人。脚本化样式更改最流行的方式是使用任何 DOM 元素上的 style 属性。style 属性是一个对象，包含允许你读取和更改 CSS 属性的属性。例如，你可以这样将元素的文本颜色更改为红色：

```
// Bad
element.style.color = "red";
```

实际上，使用 style 更改多个属性的大段代码很常见，例如：

```
// Bad
element.style.color = "red";
element.style.left = "10px";
element.style.top = "100px";
element.style.visibility = "visible";
```

这种方法有问题，因为样式信息现在位于 JavaScript 中，而不是 CSS 中。当出现样式问题时，你应该能够直接转到 CSS 来查找和解决问题。在耗尽所有其他可能性之前，你不会停下来考虑样式信息在 JavaScript 中。

开发者使用 style 对象的另一种方式是通过 cssText 属性设置整个 CSS 字符串，如以下示例所示：

```
// Bad
element.style.cssText = "color: red; left: 10px; top: 100px; visibility: hidden";
```

使用 cssText 属性只是一次性设置多个 CSS 属性的快捷方式。这种模式与设置单个属性有相同的问题：将样式信息保存在 JavaScript 中是一个维护问题。

将 CSS 移出 JavaScript 意味着所有样式信息仍然保存在 CSS 中。当 JavaScript 需要更改元素的样式时，最好的方法是操作 CSS 类。例如，要在页面上显示一个对话框，请在 CSS 中定义一个类，如下所示：

```
.reveal {
    color: red;
    left: 100px;
    top: 100px;
    visibility: visible;
}
```

然后，在 JavaScript 中，将类添加到相关元素：

```
// Good - Native
element.className += " reveal";

// Good - HTML5
element.classList.add("reveal");

// Good - YUI
Y.one(element).addClass("reveal");

// Good - jQuery
$(element).addClass("reveal");

// Good - Dojo
dojo.addClass(element, "reveal");
```

将 CSS 类名视为 CSS 和 JavaScript 之间的通信机制。JavaScript 可以在页面生命周期内自由地从元素添加和删除类名。类应用的样式在 CSS 代码中定义。这些样式可以在 CSS 中随时更改，而无需更新 JavaScript。JavaScript 不应该直接操作样式，以便与 CSS 保持松散耦合。

![](img/b5952fb0eafff982c42c2013b569fa4e_74_0.png)

有一种情况可以使用 style 属性：当你需要将页面上的元素相对于另一个元素或页面本身的大小进行定位时。这种计算无法在 CSS 中完成，因此可以使用 style.top、style.left、style.bottom 和 style.right 来正确定位元素。元素的 CSS 类应具有合理的默认值，然后在脚本中覆盖。

## 将 JavaScript 移出 HTML

当人们学习 JavaScript 时，首先要做的事情之一就是开始将其嵌入 HTML 中。有很多方法可以做到这一点。第一种是使用 on 属性（例如 onclick）来分配事件处理程序：

```
<!-- Bad -->
<button onclick="doSomething()" id="action-btn">Click Me!</button>
```

这是 2000 年左右大多数带有 JavaScript 的网站的编码方式。HTML 中充斥着 onclick 和其他作为元素属性的事件处理程序。尽管此代码在大多数情况下都能工作，但它代表了两个 UI 层（HTML 和 JavaScript）之间的紧密耦合，因此存在几个问题。

首先，doSomething() 函数在单击按钮时必须可用。2000 年左右开发网站的人对这个问题非常熟悉。doSomething() 的代码可能从外部文件加载，也可能出现在 HTML 文件的后面。无论哪种情况，用户都有可能在函数可用之前单击按钮并导致 JavaScript 错误。生成的错误消息可能会弹出到用户面前，或导致按钮看起来没有任何反应。这两种情况都不理想。

第二个问题是维护问题。如果你想更改 doSomething() 的名称会怎样？如果按钮单击时现在应该调用不同的函数会怎样？在这两种情况下，你都需要同时更改 JavaScript 和 HTML；这正是紧密耦合代码的本质。

大部分（如果不是全部）JavaScript 应该包含在外部文件中，并通过 <script> 元素包含在页面中。不应在 HTML 中使用 on 属性来附加事件处理程序。相反，应在外部脚本加载后，使用 JavaScript 方法来添加事件处理程序。对于符合 DOM Level 2 的浏览器，你可以使用以下代码实现与前面示例相同的行为：

```
function doSomething() {
  // code
}

var btn = document.getElementById("action-btn");
btn.addEventListener("click", doSomething, false);
```

这种方法的优点是，函数 doSomething() 与附加事件处理程序的代码定义在同一个文件中。如果函数名需要更改，只需编辑一个文件；如果按钮单击时应该做其他事情，仍然只需去一个地方进行更改。

Internet Explorer 8 及更早版本不支持 addEventListener()，因此你可能需要一个函数来规范这种差异：

```
function addListener(target, type, handler) {
  if (target.addEventListener) {
    target.addEventListener(type, handler, false);
  } else if (target.attachEvent) {
    target.attachEvent("on" + type, handler);
  } else {
    target["on" + type] = handler;
  }
}
```

此函数能够在任何浏览器中为元素添加事件处理程序，甚至可以回退到 DOM Level 0 方法，即将处理程序分配给对象的 on 属性（此步骤仅对非常旧的浏览器（如 Netscape 4）是必要的，但覆盖所有情况总是好的）。此方法的用法如下：

```
function doSomething() {
  // code
}

var btn = document.getElementById("action-btn");
addListener(btn, "click", doSomething);
```





如果你使用的是 JavaScript 库，应该使用该库提供的方法为元素添加事件处理程序。以下是一些流行库的常见示例：

```
// YUI
Y.one("#action-button").on("click", doSomething);
```

```
// jQuery
$("#action-button").on("click", doSomething);
```

```
// Dojo
var btn = dojo.byId("action-button");
dojo.connect(btn, "click", doSomething);
```

在 HTML 中嵌入 JavaScript 的另一种方式是使用带有内联代码的 `<script>` 元素：

```
// Bad
<script>
doSomething();
</script>
```

最好将所有 JavaScript 放在外部文件中，并将内联 JavaScript 代码排除在 HTML 之外。采用这种方法的部分原因是有助于调试。当发生 JavaScript 错误时，你的第一反应通常是开始翻阅 JavaScript 文件以查找问题。如果 JavaScript 位于 HTML 中，那将是工作流程的中断。你首先需要确定 JavaScript 是在 JavaScript 文件中（理应如此）还是在 HTML 中。只有之后才能开始调试。

这一点可能看起来微不足道，尤其是考虑到当今出色的 Web 开发工具，但它实际上是维护拼图中重要的一环。可预测性能带来更快的调试和开发，而知道（而不是猜测）从哪里开始修复 Bug，才是更快解决问题和提升整体代码质量的关键。

## 将 HTML 排除在 JavaScript 之外

正如最好将 JavaScript 排除在 HTML 之外一样，也最好将 HTML 排除在 JavaScript 之外。如前所述，当需要调试文本或结构问题时，你希望能够直接查看 HTML 来开始调试。在我职业生涯中多次遇到此类问题难以追踪，因为我正在查看 HTML，而实际问题却深埋在 JavaScript 内部。

HTML 经常因使用 `innerHTML` 属性而出现在 JavaScript 中，例如：

```
// Bad
var div = document.getElementById("my-div");
div.innerHTML = "<h3>Error!</h3><p>Invalid e-mail address.</p>";
```

在 JavaScript 中嵌入 HTML 字符串是一种不良实践，原因有很多。首先，如前所述，这会使追踪文本和结构问题变得复杂。调试感知到的标记问题的典型方法是先查看浏览器检查器中的 DOM 树，然后查看页面的 HTML 源代码以找出差异。当 JavaScript 执行更多简单的 DOM 操作时，追踪这些问题会变得更加棘手。

这种方法的第二个问题是可维护性。如果你需要更改文本或标记，你希望能够去一个地方：即管理 HTML 的地方。这可能位于 PHP 代码、JSP 文件中，甚至是 Mustache 或 Handlebars 等模板。无论使用何种机制，你都希望所有标记都位于同一位置，以便轻松更新。嵌入在 JavaScript 中的标记不太容易更改，因为这出乎意料。当大部分标记都位于模板文件目录中时，你为什么会想到去 JavaScript 中进行标记更改呢？

编辑标记比编辑 JavaScript 要不容易出错得多。将 HTML 放入 JavaScript 中，使问题变得复杂。JavaScript 字符串需要正确转义引号字符，这意味着标记需要与模板中略有不同的语法。

由于大多数 Web 应用程序本质上非常动态，并且 JavaScript 经常用于在页面生命周期内更改 UI，因此使用 JavaScript 在页面上插入或以其他方式操作标记绝对是必要的。有几种方法可以以松耦合的方式实现这一点。

## 替代方案 #1：从服务器加载

第一种方法是保持模板远程，并使用 XMLHttpRequest 对象检索额外的标记。这种方法对于单页应用程序比多页应用程序更方便。例如，点击应该弹出新对话框的链接可能如下所示：

```
function loadDialog(name, oncomplete) {
  var xhr = new XMLHttpRequest();
  xhr.open("get", "/" + dialogPath + "/" + name, true);
  xhr.onreadystatechange = function() {
    if (xhr.readyState == 4 && xhr.status == 200) {
      var div = document.getElementById("dlg-holder");
      div.innerHTML = xhr.responseText;
      oncomplete();
    } // handle error
  };
  xhr.send(null);
}
```

因此，与其在 JavaScript 中嵌入 HTML 字符串，不如使用 JavaScript 从服务器请求该字符串，这样标记可以在注入页面之前以最合适的方式呈现。JavaScript 库通过允许你将远程标记直接加载到 DOM 元素中，使这一过程变得更加容易。YUI 和 jQuery 都有用于实现此目的的简单 API：

```
// YUI
function loadDialog(name, oncomplete) {
    Y.one("#dlg-holder").load("/js/dialog/" + name, oncomplete);
}
```

```
// jQuery
function loadDialog(name, oncomplete) {
    $("#dlg-holder").load("/js/dialog/" + name, oncomplete);
}
```

使用远程调用来注入标记在需要向页面注入大量 HTML 时也很有用。出于性能原因，通常不建议将大量未使用的标记保留在内存或 DOM 中。对于较小的标记块，你可能需要考虑客户端模板。

## 替代方案 #2：简单的客户端模板

客户端模板是带有插槽的标记片段，必须由 JavaScript 填充才能完整。例如，用于向列表添加项目的模板可能如下所示：

```
<li><a href="%s">%s</a></li>
```

此模板带有 %s 占位符，用于插入文本的区域（这与 C 语言中 sprintf() 的格式相同）。其意图是让 JavaScript 在将结果注入 DOM 之前用真实数据替换这些占位符。以下是配合使用的函数：

```
function sprintt(text) {
    var i, args=arguments;
    return text.replace( /%s/g, function() {
        return (i < args.length) ? args[i++] : "";
    });
}
```

```
// usage
var result = sprintt(templateText, "item/4", "fourth item");
```

将模板文本放入 JavaScript 是此过程的重要部分。自然，你不希望模板文本嵌入 JavaScript 中，就像不希望标记嵌入其中一样。模板通常与其他标记定义在同一区域，并通过直接嵌入 HTML 页面来使其对 JavaScript 可访问，这有两种方式。第一种是将模板作为 HTML 注释包含。注释与元素和文本一样也是 DOM 节点，因此可以使用 JavaScript 查询并提取其内容。例如：

```
<ul id="mylist"><!--<li id="item"><a href="%s">%s</a></li>-->
<li><a href="/item/1">First item</a></li>
<li><a href="/item/2">Second item</a></li>
<li><a href="/item/3">Third item</a></li>
</ul>
```

注释被放置在其将被使用的列表的第一个子节点中，以便处于正确的使用上下文中。以下 JavaScript 从注释中检索模板文本：

```
var mylist = document.getElementById("mylist"),
templateFirst = mylist.firstChild.nodeValue;
```

检索模板文本后，只需将其格式化并插入 DOM。以下函数完成所有这些操作：

```
function addItem(url, text) {
    var mylist = document.getElementById("mylist"),
    templateText = mylist.firstChild.nodeValue,
    result = sprint(template, url, text);
    div.innerHTML = result;
    mylist.insertAdjacentHTML("beforeend", result);
}
// usage
addItem("/item/4/", "Fourth item");
```

此方法使用给定信息处理模板文本，然后使用 insertAdjacentHTML() 注入生成的 HTML。此步骤将 HTML 字符串转换为 DOM 节点，并将其作为子节点追加到 <ul>。

将模板嵌入 HTML 页面的第二种方法是使用带有自定义 type 属性的 <script> 元素。浏览器默认假设 <script> 元素中的代码是 JavaScript，但你可以通过指定浏览器无法理解的 type 来告诉它这不是 JavaScript。例如：

```
<script type="text/x-my-template" id="list-item">
<li><a href="%s">%s</a></li>
</script>
```

然后可以使用 <script> 元素的 text 属性检索模板文本：

```
var script = document.getElementById("list-item"),
templateText = script.text;
```

addItem() 函数将更改为：

```
function addItem(url, text) {
    var mylist = document.getElementById("mylist"),
    script = document.getElementById("list-item"),
    templateText = script.text,
    result = sprint(template, url, text),
    div = document.createElement("div");
```





div.innerHTML = result.replace(/^\s*/, "");
list.appendChild(div.firstChild);
}
// usage
addItem("/item/4", "Fourth item");

这个版本函数的一个变化是去除模板中可能存在的任何前导空白。这些额外的空白之所以出现，是因为模板位于开头 `<script>` 标签的下一行。原样注入模板会导致在 `<div>` 内部创建一个空白文本节点，而该文本节点最终会被添加到列表中，而不是 `<li>`。

## 替代方案 #3：复杂的客户端模板

上一节中使用的模板格式非常简单，且不进行任何转义。为了获得更健壮的模板功能，你可以考虑使用 Handlebars 之类的解决方案。Handlebars 是一个完整的客户端模板系统，专为在浏览器中与 JavaScript 协同工作而设计。

Handlebars 模板使用双大括号来表示占位符。以下是上一节中模板的 Handlebars 版本：

```
<li><a href="{{url}}">{{text}}</a></li>
```

Handlebars 模板中的占位符是有名称的，因此它们对应 JavaScript 中的命名值。Handlebars 建议使用类型为 `text/x-handlebars-template` 的 `<script>` 元素将模板嵌入 HTML 页面中：

```
<script type="text/x-handlebars-template" id="list-item">
<li><a href="{{url}}">{{text}}</a></li>
</script>
```

要使用该模板，你首先必须在页面中引入 Handlebars JavaScript 库，该库会创建一个名为 Handlebars 的全局变量，用于将模板文本编译为函数：

```
var script = document.getElementById("list-item"),
    templateText = script.text,
    template = Handlebars.compile(script.text);
```

变量 template 现在包含一个函数，执行时会返回格式化后的字符串。你只需传入一个包含 name 和 url 属性的对象即可：

```
var result = template({
    text: "Fourth item",
    url: "/item/4"
});
```

在格式化结果的过程中，参数会自动进行 HTML 转义，从而防止安全问题，并确保简单文本值不会破坏你的标记。例如，字符 "&" 会自动转义为 &amp;。

## 将所有内容整合到一个函数中：

```
function addItem(url, text) {
    var mylist = document.getElementById("mylist"),
    script = document.getElementById("list-item"),
    templateText = script.text,
    template = Handlebars.compile(script.text),
    div = document.createElement("div"),
    result;

    result = template({
        text: text,
        url: url
    });

    div.innerHTML = result;
    mylist.appendChild(div.firstChild);
}

// usage
addItem("/item/4", "Fourth item");
```

这个简单的示例并未真正展示 Handlebars 的灵活性。除了简单的占位符替换之外，Handlebars 还允许你在模板中加入简单的逻辑和循环。

假设你想渲染整个列表，而不是单个项目，但只在有实际可渲染项目时才执行。你可以创建一个如下所示的 Handlebars 模板：

```
{{#if items}}
    <ul>
    {{#each items}}
        <li><a href="{{url}}">{{text}}</a></li>
    {{/each}}
    </ul>
{{/if}}
```

{{#if}} 块助手会阻止包含的标记被渲染，除非 items 数组中至少有一个项目。然后 {{#each}} 块助手会遍历数组中的每个项目。因此，你将模板编译为函数，然后传入一个带有 items 属性的对象，如下例所示：

```
// return an empty string
var result = template({
    items: []
});

// return HTML for a list with two items
var result = template({
    items: [
        {
            text: "First item",
            url: "/item/1"
        },
        {
            text: "Second item",
            url: "/item/2"
        }
    ]
});
```

Handlebars 还有其他块助手——所有这些都旨在将强大的模板功能带到 JavaScript 中。

## 避免全局变量

JavaScript 执行环境在很多方面都很独特。其中一种体现就是全局变量和函数的使用。默认的 JavaScript 执行环境实际上是由脚本执行开始时可用的各种全局变量定义的。所有这些都被认为定义在 *全局对象* 上，这是一个神秘的对象，代表脚本的最外层上下文。

在浏览器中，*window* 对象通常被重载为全局对象，因此在全局作用域中声明的任何变量或函数都会成为 *window* 对象的属性。例如：

```
var color = "red"

function sayColor() {
    alert(color);
}

console.log(window.color);    // "red"
console.log(typeof window.sayColor); // "function"
```

在代码中，定义了全局变量 *color* 和全局函数 *sayColor()*。两者都会作为属性添加到 *window* 对象中，即使没有显式设置。

## 全局变量的问题

创建全局变量通常被视为不良实践，在团队开发环境中尤其成问题。全局变量会为未来的代码带来多个非平凡的维护问题。全局变量越多，由于几种常见问题的可能性增加，引入错误的可能性就越大。

### 命名冲突

随着脚本中全局变量和函数数量的增加，命名冲突的可能性也随之增加，你意外使用已声明变量的几率也随之增大。最易于维护的代码是所有变量都在本地定义的代码。

例如，考虑前一示例中的 sayColor() 函数。该函数依赖全局变量 color 才能正常工作。如果 sayColor() 定义在与 color 不同的文件中，则很难追踪：

```
function sayColor() {
    alert(color);    // Bad: where'd this come from?
}
```

此外，如果 color 在多个位置被定义，sayColor() 的结果可能会因该函数与其他代码的引入方式而异。

全局环境是定义原生 JavaScript 对象的地方，通过将自己的名称添加到该作用域中，你可能会选择一个日后由浏览器原生提供的名称。例如，color 绝对不是一个安全的全局变量名。它只是一个没有任何限定词的普通名词，因此与即将推出的原生 API 或其他开发者的工作发生冲突的可能性相当大。

### 代码脆弱性

依赖全局变量的函数与环境紧密耦合。如果环境发生变化，该函数很可能会出错。在前一示例中，如果全局变量 color 不再存在，sayColor() 方法会抛出错误。这意味着对全局环境的任何更改都可能导致整个代码出错。此外，全局变量可以随时被任何函数修改，使其值的可靠性备受怀疑。如果将 color 作为参数传入，前一示例中的函数将更易于维护：

```
function sayColor(color) {
    alert(color);
}
```

此版本的函数没有全局依赖，因此不会受到全局环境变化的影响。由于 color 现在是一个命名参数，关键在于向函数传入有效值。其他更改不会影响该函数完成任务的能力。

定义函数时，最好尽可能将数据保留在函数内部。任何可以在函数内定义的内容都应如此编写；任何来自函数外部的数据都应作为参数传入。这样做可以将函数与周围环境隔离，使你可以在不相互影响的情况下对任一方进行更改。

### 测试困难

我在我的第一个大型 Web 应用程序中尝试实现一些单元测试。我在大部分核心框架构建完成后加入了团队，并试图更好地了解一切如何运作，以便创建一些测试。我沮丧地发现，创建测试将是一个极其困难的过程，因为整个框架依赖于几个全局变量的存在才能正常工作。

任何依赖全局变量才能工作的函数，都要求你重建整个全局环境才能正确测试该函数。实际上，这意味着你不仅在管理一个全局环境中的更改，还在管理两个全局环境中的更改：生产环境和测试环境。再加上保持两者同步的成本，你就有了一个不易理清的维护噩梦的开端。

确保你的函数不依赖全局变量，可以提高代码的可测试性。当然，你的函数可能依赖于原生于 JavaScript 的全局变量，例如 Date、Array 等等。由于 JavaScript 引擎的原因，这些始终是全局环境的一部分。你的函数始终可以假设某些全局变量会存在。但是，不要让你的函数依赖于你引入的全局变量，以确保最佳的可测试性。

### 意外全局变量

JavaScript 更阴险的方面之一是其意外创建全局变量的能力。当你给一个在 var 语句中未先前定义的变量赋值时，JavaScript 会自动创建一个全局变量。例如：

```
function doSomething() {
    var count = 10;
    title = "Maintainable JavaScript"; // Bad: global
}
```

这段代码代表了一种非常常见的编码错误，意外引入了一个全局变量。作者可能想使用单个 var 语句声明两个变量，但意外在第一个变量后使用了分号而不是逗号。结果是将 title 创建为全局变量。

当你试图创建一个与全局变量同名的局部变量时，问题会更加严重。例如，名为 count 的全局变量会被前一示例中的局部变量 count 遮蔽。然后该函数只能访问局部 count，除非使用 window.count 显式访问全局变量。这种安排实际上是可以接受的。

意外省略 var 语句可能意味着你在不知不觉中更改了现有全局变量的值。请考虑以下内容：



```javascript
function doSomething() {
    var count = 10;
    name = "Nicholas"; // Bad: global
}
```

在这个示例中，错误更加严重，因为 name 默认实际上是 window 的一个属性。当 window.name 属性最常与框架或内联框架一起使用，以及链接在点击时如何定向到特定框架或选项卡显示时，无意中更改 name 可能会影响站点中链接的导航方式。

一个好的经验法则是始终使用 var 定义变量，即使它们是全局变量。这种方式比在某些情况下省略 var 要不容易出错得多。

## 避免意外全局变量

JavaScript 默认不会在你意外创建全局变量时发出警告。这时 JSLint 和 JSHint 等工具就派上用场了。如果你给之前未声明的变量赋值，这两个工具都会警告你。例如：

```
foo = 10;
```

JSLint 和 JSHint 都会发出警告“foo 未定义”，以告知你变量 foo 从未使用 var 语句声明。

JSLint 和 JSHint 也足够智能，能够注意到你是否在意外更改某些全局变量的值。在覆盖 name 值的示例中，JSLint 和 JSHint 会警告该变量是只读的。实际上，该变量并非只读；然而，它应该被视为只读，因为更改原生全局变量几乎总会导致错误。如果你尝试给 window 和 document 等其他全局变量赋值，也会发出相同的警告。

严格模式（Strict mode）改变了 JavaScript 解析和执行的一些规则，为这个问题提供了解决方案。通过在函数顶部添加“use strict”，你指示 JavaScript 引擎在执行代码前应用更严格的错误处理和语法检查。这些变化之一是能够检测对未声明变量的赋值。当这种情况发生时，JavaScript 引擎会抛出错误。例如：

```
"use strict";
foo = 10; // ReferenceError: foo is not defined
```

如果你在支持严格模式的环境中尝试运行此代码（Internet Explorer 10+、Firefox 4+、Safari 5.1+、Opera 12+ 或 Chrome），第二行会抛出一条消息为“foo 未定义”的 ReferenceError。

开启严格模式会改变大量 JavaScript 行为，因此如果你在处理旧代码，请谨慎使用。对于新代码，最好始终使用严格模式，以避免意外全局变量以及严格模式能捕获的其他常见编程错误。

## 单一全局对象方法

到此你可能会想，“有可能编写不引入任何全局变量的 JavaScript 吗？”虽然通过一些巧妙的模式在技术上可行，但这种方法从长远来看通常不可行或难以维护。当 JavaScript 由团队开发时，通常意味着多个文件会在各种场景下加载，而使这段分散代码能够通信的唯一方法，是有一个所有代码都可以依赖的存在。最好的方法是尽可能缩小全局足迹，通过约定只创建一个全局对象。

所有流行的 JavaScript 库都采用单一全局对象方法：

- YUI 定义一个单一的 YUI 全局对象。
- jQuery 实际上定义了两个全局变量，$ 和 jQuery。后者仅在与其他也使用 $ 的库一起在页面上使用时才为兼容性而添加。
- Dojo 定义一个单一的 dojo 全局对象。
- Closure 库定义一个单一的 goog 全局对象。

单一全局对象方法的思路是创建一个具有唯一名称（不太可能被原生 API 使用）的单一全局对象，然后将所有功能都挂载到这个全局对象上。因此，与其创建多个全局变量，不如让每个潜在的全局变量都成为你这个单一全局对象的属性。例如，假设我想为本书中的每个章节创建一个对象，代码可能如下所示：

```
function Book(title) {
    this.title = title;
    this.page = 1;
}

Book.prototype.turnPage = function(direction) {
    this.page += direction;
};

var Chapter1 = new Book("Introduction to Style Guidelines");
var Chapter2 = new Book("Basic Formatting");
var Chapter3 = new Book("Comments");
```

这段代码创建了四个全局变量：Book、Chapter1、Chapter2 和 Chapter3。单一全局对象方法则是创建一个单一全局对象，并将每个变量挂载到其上：

```
var MaintainableJS = {};

MaintainableJS.Book = function(title) {
    this.title = title;
    this.page = 1;
};

MaintainableJS.Book.prototype.turnPage = function(direction) {
    this.page += direction;
};

MaintainableJS.Chapter1 = new MaintainableJS.Book("Introduction to Style Guidelines");
MaintainableJS.Chapter2 = new MaintainableJS.Book("Basic Formatting");
MaintainableJS.Chapter3 = new MaintainableJS.Book("Comments");
```

这段代码只有一个全局变量 MaintainableJS，所有其他信息都挂载到其上。只要团队中的每个人都知道这个单一全局对象，就可以轻松地继续向其添加属性，并避免全局污染。

## 命名空间

你的单一全局对象同样可能开始被污染。大多数采用单一全局对象方法的项目也具有命名空间的概念。命名空间仅仅是全局对象上一个属性下的功能逻辑分组。例如，YUI 几乎完全是使用命名空间设置的。Y.DOM 下的所有内容都是与 DOM 操作相关的方法，Y.Event 下的所有内容都与事件有关，以此类推。

将功能分组到命名空间中，可以为你的单一全局对象带来一些秩序，并让团队成员了解新功能应放在哪里，以及在哪里查找现有功能。我在 Yahoo! 工作时，有一个不成文的约定：每个站点都会将其自己的命名空间添加到 Y 对象中，用于其所有功能，因此 My Yahoo! 使用 Y.My，Mail 使用 Y.Mail，以此类推。这种设计使团队可以相互使用对方的代码，而无需担心命名冲突。

你可以在 JavaScript 中轻松使用对象创建自己的命名空间，如下所示：

```
var ZakasBooks = {};
// namespace for this book
ZakasBooks.MaintainableJavaScript = {};
// namespace for another book
ZakasBooks.HighPerformanceJavaScript = {}
```

一个常见的约定是，每个文件通过在全局对象上创建一个新对象来声明自己的命名空间。在这种情况下，前面的示例模式工作正常。

也有每个文件只是向命名空间添加内容的情况；在这种情况下，你可能需要更多保证来确保命名空间已存在。这时，一个以非破坏方式处理命名空间的全局对象就很有用了。实现此目的的基本模式如下：

```
var YourGlobal = {
    namespace: function(ns) {
        var parts = ns.split("."),
            object = this,
            i, len;

        for (i = 0, len = parts.length; i < len; i++) {
            if (object[parts[i]]) {
                object[parts[i]] = {};
            }
            object = object[parts[i]];
        }
        return object;
    }
};
```

变量 YourGlobal 实际上可以有任何名称。重要的是 namespace() 方法，它根据传入的字符串以非破坏方式创建命名空间，并返回对命名空间对象的引用。基本用法：

```
/*
 * Creates both YourGlobal.Books and YourGlobal.Books.MaintainableJavaScript.
 * Neither exists before hand, so each is created from scratch.
 */
YourGlobal.namespace("Books.MaintainableJavaScript");

// you can now start using the namespace
YourGlobal.Books.MaintainableJavaScript.author = "Nicholas C. Zakas";

/*
 * Leaves YourGlobal.Books alone and adds HighPerformanceJavaScript to it.
 * This leaves YourGlobal.Books.MaintainableJavaScript intact.
 */
YourGlobal.namespace("Books.HighPerformanceJavaScript");

// still a valid reference
console.log(YourGlobal.Books.MaintainableJavaScript.author);

// You can also start adding new properties right off the method call
YourGlobal.namespace("Books").NewBook = {};
```

在你的单一全局对象上使用 namespace() 方法，让开发人员可以自由地假设命名空间已存在。这样，每个文件可以先调用 namespace() 来声明开发人员使用的命名空间，知道如果命名空间已存在，他们不会破坏它。这种方法还使开发人员免于在使用前检查命名空间是否存在这一繁琐任务。

![](img/b5952fb0eafff982c42c2013b569fa4e_90_0.png)

与代码的其他部分一样，请务必围绕命名空间定义一些约定。它们应该像 YUI 那样以大写字母开头吗？还是像 Dojo 那样全部小写？这是一个偏好问题，但提前定义这些选择可以让团队更有效地使用单一全局对象方法。





## 模块

开发者增强单一全局方法的另一种方式是使用 *模块*。模块是一段通用功能，不会创建新的全局变量或命名空间。相反，所有代码都在单个函数中执行，该函数负责执行任务或发布接口。模块可以选择带有名称和模块依赖列表。

模块并非 JavaScript 的正式组成部分。没有模块语法（至少在 ECMAScript 6 之前没有），但有一些创建模块的常见模式。最常见的两种类型是 YUI 模块和 Asynchronous Module Definition (AMD) 模块。

### YUI 模块

YUI 模块正如你所料，是用于创建可与 YUI JavaScript 库协作的新模块的方式。模块的概念在 YUI 3 中被正式化，并采用以下形式：

```
YUI.add("module-name", function(Y) {
    // module body
}, "version", { requires: [ "dependency1", "dependency2" ] });
```

通过调用 YUI.add() 并传入模块名称、要执行的函数（称为 *工厂函数*）以及可选的依赖列表来添加 YUI 模块。模块体是放置该模块所有代码的位置。Y 参数是 YUI 的一个实例，其中包含所有所需的依赖项。YUI 的惯例是将模块功能作为每个模块内部的命名空间添加，例如：

```
YUI.add("my-books", function(Y) {
    // Add a namespace
    Y.namespace("Books.MaintainableJavaScript");
    Y.Books.MaintainableJavaScript.author = "Nicholas C. Zakas";
    Y.Books.MaintainableJavaScript.version = "1.0.0";
}, "1.0.0", { requires: [ "dependency1", "dependency2" ] });
```

同样，依赖项表示为传入的 Y 对象上的命名空间。因此，YUI 实际上将命名空间与模块的概念结合起来，为整体方法提供灵活性。

通过 YUI().use() 方法使用你的模块，并传入一个或多个模块名称以加载。

```
YUI().use("my-books", "another-module", function(Y) {
    console.log(Y.Books.MaintainableJavaScript.author);
});
```

此代码首先加载名为 "my-books" 和 "another-module" 的模块，确保每个模块的依赖项均已完全加载。然后按指定的模块顺序执行模块体。最后，执行传递给 YUI().use() 的回调函数。传入的 Y 对象包含已加载模块对其所做的所有更改，因此你的应用程序代码已准备好执行。

有关 YUI 模块的更多信息，请参阅 http://yuilibrary.com/yuidocs/yui/ 的文档。

## Asynchronous Module Definition (AMD) 模块

AMD 模块与 YUI 模块有很多共同点。你指定模块名称、依赖项以及在依赖项加载后要执行的工厂函数。这些全部传递给全局 define() 函数，顺序为名称、依赖项，然后是工厂函数。AMD 模块与 YUI 模块之间的主要区别在于，每个依赖项都作为单独的参数传递给工厂函数。例如：

```
define("module-name", [ "dependency1", "dependency2" ],
    function(dependency1, dependency2) {
        // module body
    }
);
```

因此，每个命名依赖项最终都会创建一个对象并将其传递给工厂函数。这样一来，AMD 试图避免跨模块的命名空间中可能出现的命名冲突。与在 YUI 模块中创建新命名空间不同，AMD 模块预期从工厂函数返回其公共接口，例如：

```
define("my-books", [ "dependency1", "dependency2" ],
    function(dependency1, dependency2) {
        var Books = {};
        Books.MaintainableJavaScript = {
            author: "Nicholas C. Zakas"
        };
        return Books;
    }
);
```

AMD 模块也可以是匿名的，并完全省略模块名称。假设模块加载器可以通过 JavaScript 文件名推断模块名称。因此，如果你有一个名为 my-books.js 的文件，并且你的模块将仅通过模块加载器加载，则可以按如下方式定义模块：

```
define(["dependency1", "dependency2"],
    function(dependency1, dependency2) {
        var Books = {};
        Books.MaintainableJavaScript = {
            author: "Nicholas C. Zakas"
        };
        return Books;
    });
```

AMD 模块有多种定义模块的选项。有关更多信息，请参阅 https://github.com/amdjs/amdjs-api/wiki/AMD 的 AMD 规范。

要使用 AMD 模块，需要使用兼容的模块加载器。Dojo 的标准模块加载器支持加载 AMD 模块，因此你可以这样加载模块 "my-books"：

```
// load AMD module in Dojo
var books = dojo.require("my-books");
console.log(books.MaintainableJavaScript.author);
```

Dojo 还将自身作为名为 "dojo" 的 AMD 模块公开，因此它可以加载到其他 AMD 模块中。

另一个模块加载器是 RequireJS。RequireJS 添加了另一个名为 require() 的全局函数，负责加载指定的依赖项，然后执行回调函数。例如：

```
// load AMD module with RequireJS
require(["my-book"], function(books) {
    console.log(books.MaintainableJavaScript.author);
});
```

调用 require() 时，依赖项会立即开始下载，一旦所有这些依赖项都已加载，回调就会立即执行（类似于 YUI().use()）。

RequireJS 模块加载器内置了大量逻辑，以简化模块的加载。这些逻辑包括名称到目录的映射以及国际化选项。jQuery 和 Dojo 都能够使用 RequireJS 来加载 AMD 模块。

## 零全局方法

可以将 JavaScript 注入页面而不创建任何全局变量。这种方法相当有限，因此仅在某些非常特定的情况下有用。最常见的情况是完全独立的脚本，不需要被任何其他脚本访问。这种情况可能发生在所有必要脚本合并到一个文件中，或者脚本很小且被插入到不应干扰的页面中时。最常见的用例是创建书签小程序。

书签小程序的独特之处在于，它们不知道页面上会有什么，也不希望页面知道它们的存在。最终结果是需要零全局脚本嵌入，这通过使用立即调用函数并将所有脚本放在函数内部来实现。例如：

```javascript
(function(win) {
    var doc = win.document;
    // declare other variables here
    // other code goes here
}(window));
```

这个立即调用的函数传入 `window` 对象，因此脚本无需直接访问任何全局变量。在函数内部，`doc` 变量保存对 `document` 对象的引用。只要函数不直接修改 `window` 或 `doc`，并且所有变量都使用 `var` 关键字声明，该脚本就不会向页面注入任何全局变量。你可以通过将函数置于严格模式（针对支持它的浏览器）来进一步避免创建全局变量：

```javascript
(function(win) {
    "use strict";
    var doc = win.document;
    // declare other variables here
    // other code goes here
}(window));
```

这个函数包装器现在可用于不想创建任何全局对象的脚本。如前所述，此模式用途有限。页面上需要被其他脚本使用的任何脚本都不能使用零全局方法。在运行时必须扩展或修改的脚本也不能使用零全局方法。但是，如果你有一个不需要与页面上任何其他脚本交互的小脚本，零全局方法值得牢记。





事件处理是任何 JavaScript 应用程序的重要组成部分。所有 JavaScript 都通过事件与 UI 绑定，因此大多数 Web 开发者花费大量时间来编写和修改事件处理程序。不幸的是，自该语言首次推出以来，JavaScript 编程的这一领域也一直未得到太多关注。即使开发者开始在 JavaScript 中采用更传统的架构概念，事件处理也是那些变化甚微的领域之一。大多数事件处理代码与事件环境（事件触发时开发者可用的内容）紧密耦合，因此可维护性较差。

## 经典用法

大多数开发者都熟悉在事件触发时传递给事件处理程序的事件对象。事件对象包含与事件相关的所有信息，包括事件目标以及基于事件类型的其他数据。鼠标事件在事件对象上暴露额外的位置信息，键盘事件暴露已按键的信息，触摸事件暴露触摸的位置和持续时间信息。提供所有这些信息是为了让 UI 能够做出适当的反应。

然而，在许多情况下，你最终只使用事件对象中很小一部分信息。请考虑以下示例：

```
// Bad
function handleClick(event) {
    var popup = document.getElementById("popup");
    popup.style.left = event.clientX + "px";
    popup.style.top = event.clientY + "px";
    popup.className = "reveal";
}

// addListener() from Chapter 7
addListener(element, "click", handleClick);
```

这段代码仅使用了事件对象的两个属性：clientX 和 clientY。这些属性用于在向用户显示元素之前在页面上定位该元素。虽然这段代码看起来相对简单且没有问题，但由于它所带来的限制，实际上在代码中使用这是一种不良模式。

## 规则 #1：分离应用程序逻辑

前一个示例的第一个问题是事件处理程序包含应用程序逻辑。应用程序逻辑是与应用程序相关而非与用户操作相关的功能。在前一个示例中，应用程序逻辑是在特定位置显示弹出窗口。虽然当用户单击特定元素时应该发生此操作，但情况并不总是如此。

将应用程序逻辑与任何事件处理程序分开始终是最好的做法，因为相同的逻辑未来可能需要由不同的操作触发。例如，你稍后可能决定当用户将光标移动到元素上方或键盘上按下特定键时显示弹出窗口。然后你可能会不小心将代码复制到第二个或第三个事件处理程序中，将同一个事件处理程序附加到多个事件上。

将应用程序逻辑保留在事件处理程序中的另一个缺点是测试方面。测试需要直接触发功能，而无需经历实际让某人单击元素以获得反应的开销。通过将应用程序逻辑放在事件处理程序中，测试的唯一方法是触发事件。这通常不是测试的最佳方式，尽管某些测试框架能够模拟事件。最好是通过简单的函数调用来触发功能。

你应始终将应用程序逻辑与事件处理代码分开。重构前一个示例的第一步是将弹出窗口处理代码移动到其自己的函数中，该函数可能位于你为应用程序定义的单个全局对象上。事件处理程序也应位于同一个全局对象上，因此你最终会得到两个方法：

```
// Better - separate application logic
var MyApplication = {
    handleClick: function(event){
        this.showPopup(event);
    },

    showPopup: function(event){
        var popup = document.getElementById("popup");
        popup.style.left = event.clientX + "px";
        popup.style.top = event.clientY + "px";
        popup.className = "reveal";
    }
};
```

```
addListener(element, "click", function(event) {
    MyApplication.handleClick(event);
});
```

MyApplication.showPopup() 方法现在包含了先前在事件处理程序中包含的所有应用程序逻辑。MyApplication.handleClick() 方法现在除了调用 MyApplication.showPopup() 之外什么也不做。将应用程序逻辑分离后，无需依赖特定事件触发，即可更轻松地从应用程序中的多个点触发相同的功能。但这只是解开此事件处理代码的第一步。

## 规则 #2：不要到处传递事件对象

在分离出应用程序逻辑后，前一个示例的下一个问题是事件对象被到处传递。它从匿名事件处理程序传递到 MyApplication.handleClick()，然后传递到 MyApplication.showPopup()。如前所述，事件对象可能包含关于事件的数十个额外信息片段，而此代码仅使用其中两个。

出于以下原因，应用程序逻辑绝不应依赖事件对象才能正常工作：

- 方法接口使得实际需要哪些数据片段变得不清楚。良好的 API 在其期望和依赖方面是透明的；将事件对象作为参数传递不会让你了解它正在使用哪些数据片段。
- 因此，你需要重新创建一个事件对象才能测试该方法。因此，你需要知道该方法正在使用什么，才能为测试编写合适的存根。

这些问题在大型 Web 应用程序中都是不希望看到的。缺乏清晰度是导致错误的原因。

最佳方法是让事件处理程序使用事件对象来处理事件，然后将所需数据交给应用程序逻辑。例如，MyApplication.showPopup() 方法只需要两个数据：x 坐标和 y 坐标。然后应重写该方法以接受这些参数：

```
// Good
var MyApplication = {
    handleClick: function(event) {
        this.showPopup(event.clientX, event.clientY);
    },
    showPopup: function(x, y) {
        var popup = document.getElementById("popup");
        popup.style.left = x + "px";
        popup.style.top = y + "px";
        popup.className = "reveal";
    }
};

addListener(element, "click", function(event) {
    MyApplication.handleClick(event); // this is okay
});
```

在此重写的代码中，MyApplication.handleClick() 现在将 x 坐标和 y 坐标传递给 MyApplication.showPopup()，而不是传递整个事件对象。MyApplication.showPopup() 期望传入什么非常清楚，并且从测试或代码中的其他位置直接调用该逻辑也非常容易，例如：

```
// Great victory!
MyApplication.showPopup(10, 10);
```

处理事件时，最好让事件处理程序成为唯一接触事件对象的函数。事件处理程序应在使用事件对象完成所有必要操作后，再将任务委托给某些应用程序逻辑。因此，阻止默认操作或停止事件冒泡等操作应严格在事件处理程序中完成，如下所示：

```
// Good
var MyApplication = {
    handleClick: function(event) {
        // assume DOM Level 2 events support
        event.preventDefault();
        event.stopPropagation();

        // pass to application logic
        this.showPopup(event.clientX, event.clientY);
    },

    showPopup: function(x, y) {
        var popup = document.getElementById("popup");
        popup.style.left = x + "px";
        popup.style.top = y + "px";
        popup.className = "reveal";
    }
};

addListener(element, "click", function(event) {
    MyApplication.handleClick(event); // this is okay
});
```

在此代码中，MyApplication.handleClick() 是定义的事件处理程序，因此它在将数据传递给应用程序逻辑之前调用 event.preventDefault() 和 event.stopPropagation()，这正是事件处理程序与应用程序之间关系应有的工作方式。由于应用程序逻辑不再依赖 event，因此在多个位置使用相同的逻辑以及编写测试都很容易。





## 避免空值比较

在 JavaScript 中，一种常见且仍有问题的模式是将变量与 null 进行比较，推测目的是判断变量是否已填入适当的值。例如：

```
var Controller = {
    process: function(items) {
        if (items == null) { // Bad
            items.sort();
            items.forEach(function(item) {
                // do something
            });
        }
    };
};
```

这里，process() 方法显然期望 items 是一个数组，从使用 sort() 和 forEach() 可以看出。这段代码的意图很明确：除非 items 参数包含一个数组，否则不要继续处理。这种方法的问题在于，与 null 比较并不能真正防止未来的错误。items 的值可能是 1，或者是一个字符串，或者是某个随机对象。所有这些在技术上都不等于 null，因此一旦 sort() 执行，process() 方法就会失败。

仅将变量与 null 比较通常无法提供足够的信息来判断是否可以安全地继续。幸运的是，JavaScript 提供了多种方法来确定变量的真实值。

## 检测原始值

JavaScript 中有五种原始类型：string、number、boolean、null 和 undefined。如果你期望一个值是字符串、数字、布尔值或 undefined，那么 typeof 运算符是你的最佳选择。typeof 运算符作用于变量，并返回一个表示值类型的字符串：

- 对于字符串，typeof 返回 "string"。
- 对于数字，typeof 返回 "number"。
- 对于布尔值，typeof 返回 "boolean"。
- 对于 undefined，typeof 返回 "undefined"。

typeof 的基本语法如下：

```
typeof variable
```

你也可能会看到 typeof 以这种方式使用：

```
typeof(variable)
```

虽然这是有效的 JavaScript 语法，但这种模式让 typeof 看起来像是一个函数而不是运算符。因此，推荐使用不带括号的模式。

使用 typeof 检测这四种原始值类型是防御性编程的最安全方式。以下是一些示例：

```
// detect a string
if (typeof name === "string") {
    anotherName = name.substring(3);
}
```

```
// detect a number
if (typeof count === "number") {
    updateCount(count);
}
```

```
// detect a boolean
if (typeof found === "boolean" && found) {
    message("Found!");
}
```

```
// detect undefined
if (typeof MyApp === "undefined") {
    MyApp = {};
    // code
}
```

typeof 运算符还有一个独特之处：它可以用于未声明的变量而不会抛出错误。未声明的变量和值为 undefined 的变量在使用 typeof 时都会返回 "undefined"。

最后一种原始类型 null，通常不应该进行测试。如前所述，仅与 null 比较通常无法提供足够的信息来判断值是否符合预期。有一个例外：如果预期值之一实际上是 null，那么直接测试 null 是可以的。比较应使用 === 或 !== 与 null 进行。例如：

```
// If you must test for null, this is the way to do it
var element = document.getElementById("my-div");
if (element !== null) {
    element.className = "found";
}
```

如果给定的 DOM 元素未找到，document.getElementById() 完全有可能返回 null。该方法会返回 null 或一个元素。因为 null 是预期结果之一，所以使用 == 测试它是可以的。

运行 typeof null 会返回 "object"，因此这是一种测试 null 值的低效方式。如果必须测试 null，请使用恒等运算符（===）或不恒等运算符（!==）。

## 检测引用值

引用值也称为对象。在 JavaScript 中，任何不是原始值的值肯定都是引用值。有几种内置的引用类型，例如 Object、Array、Date 和 Error，仅举几例。typeof 运算符对于引用值用处不大，因为它对任何类型的对象都返回 "object"：

```
console.log(typeof {});         // "object"
console.log(typeof []);         // "object"
console.log(typeof new Date()); // "object"
console.log(typeof new RegExp()); // "object"
```

使用 typeof 检测对象的另一个缺点是，typeof 对 null 值也返回 "object"：

```
console.log(typeof null); // "object"
```

这个特性已被认定为规范中的严重错误，它阻止了使用 typeof 准确检测 null。

`instanceof` 运算符是检测特定引用类型值的最佳方式。instanceof 的基本语法为：

```
value instanceof constructor
```

以下是一些示例：

```
// detect a Date
if (value instanceof Date) {
    console.log(value.getFullYear());
}
```

```
// detect a RegExp
if (value instanceof RegExp) {
    if (value.test("anotherValue")) {
        console.log("Matches");
    }
}
```

```
// detect an Error
if (value instanceof Error) {
    throw value;
}
```

`instanceof` 的一个有趣特性是，它不仅检查用于创建对象的构造函数，还检查原型链。原型链包含用于定义对象的继承模式的信息。例如，每个对象默认都继承自 `Object`，因此每个对象对 `value instanceof Object` 都返回 true。例如：

```
var now = new Date();

console.log(now instanceof Object); // true
console.log(now instanceof Date); // true
```

由于这种行为，当你期望特定类型的对象时，使用 `value instanceof Object` 通常不够好。

`instanceof` 运算符也适用于你自己定义的自定义类型。例如：

```
function Person(name) {
    this.name = name;
}
```

```
var me = new Person("Nicholas");

console.log(me instanceof Object); // true
console.log(me instanceof Person); // true
```

这个示例创建了一个自定义 `Person` 类型。`me` 变量是 `Person` 的实例，因此 `me instanceof Person` 为 true。如前所述，所有对象也被视为 `Object` 的实例，因此 `me instanceof Object` 也为 true。

`instanceof` 运算符是 JavaScript 中检测自定义类型的唯一好方法。它也适用于几乎所有内置的 JavaScript 类型。但是，有一个严重的限制。

假设一个来自一个浏览器帧（帧 A）的对象被传递到另一个帧（帧 B）。两个帧都定义了构造函数 `Person`。如果帧 A 中的对象是帧 A 中 `Person` 的实例，则适用以下规则：

```
// true
frameAPersonInstance instanceof frameAPerson

// false
frameAPersonInstance instanceof frameBPerson
```

因为每个帧都有自己的 `Person` 副本，所以它只被视为该帧的 `Person` 副本的实例，即使两个定义可能相同。

这个问题不仅对自定义类型是个问题，也对两个非常重要的内置类型是个问题：函数和数组。对于这两种类型，你根本不应该使用 instanceof。

## 检测函数

函数在 JavaScript 中从技术上讲是引用类型，并且从技术上讲也有一个 Function 构造函数，每个函数都是其实例。例如：

```
function myFunc() {}
// Bad
console.log(myFunc instanceof Function); // true
```

但是，这种方法在跨帧时不起作用，因为每个帧都有自己的 Function 构造函数。幸运的是，typeof 运算符也适用于函数，返回 "function"：

```
function myFunc() {}
// Good
console.log(typeof myFunc === "function"); // true
```

使用 typeof 是检测函数的最佳方式，因为它也适用于跨帧。

typeof 的函数检测有一个限制。在 Internet Explorer 8 及更早版本中，任何作为 DOM 一部分的函数（例如 document.getElementById()）在使用 typeof 时会返回 "object" 而不是 "function"。例如：

```
// Internet Explorer 8 and earlier
console.log(typeof document.getElementById); // "object"
console.log(typeof document.createElement); // "object"
console.log(typeof document.getElementsByTagName); // "object"
```

这个特性源于浏览器实现 DOM 的方式。简而言之，Internet Explorer 的这些早期版本没有将 DOM 作为原生 JavaScript 函数实现，这导致原生 typeof 运算符将这些函数识别为对象。由于 DOM 定义得非常好，开发者通常使用 in 运算符来测试 DOM 功能，理解对象成员的存在意味着它是一个函数，如下所示：

```
// detect DOM method
if ("querySelectorAll" in document) {
    images = document.querySelectorAll("img");
}
```

这段代码检查 querySelectorAll 是否在 document 中定义，如果是，则继续使用该函数。虽然不理想，但如果你需要支持 Internet Explorer 8 及更早版本，这是检查 DOM 方法是否存在的最安全方式。在所有其他情况下，typeof 运算符都是在 JavaScript 中检测函数的最佳方式。





## 检测数组

在框架之间传递数组是 JavaScript 中最初的跨框架问题之一。开发者很快发现，在这些情况下 `instanceof Array` 并不总能产生适当的结果。如前所述，每个框架都有自己的 `Array` 构造函数，因此一个框架中的实例在另一个框架中不被识别。Douglas Crockford 首先建议执行一些 _鸭子类型_，测试 `sort()` 方法的存在：

```javascript
// Duck typing arrays
function isArray(value) {
    return typeof value.sort === "function";
}
```

这种检测依赖于这样一个事实：数组是唯一具有 `sort()` 方法的对象类型。当然，当传入任何具有 `sort()` 方法的对象时，这个版本的 `isArray()` 也会返回 true。

为了在 JavaScript 中准确检测数组类型，进行了大量研究；最终，Juriy Zaytsev（又名 Kangax）提出了一个优雅的解决方案：

```javascript
function isArray(value) {
    return Object.prototype.toString.call(value) === "[object Array]";
}
```

Kangax 发现，在给定值上调用原生 `toString()` 方法在所有浏览器中都会产生一个标准字符串。对于数组，该字符串为 "[object Array]"，并且无论数组来自哪个框架，此调用都有效。Kangax 的方法迅速流行起来，现在大多数 JavaScript 库都实现了该方法。

![](img/b5952fb0eafff982c42c2013b569fa4e_105_0.png)

> 这种方法通常用于识别原生对象，而不是开发者定义的对象。例如，使用此技术，原生 JSON 对象返回 '[object JSON]'。

从那时起，ECMAScript 5 正式将 `Array.isArray()` 引入 JavaScript。此方法的唯一目的是准确确定一个值是否为数组。与 Kangax 的函数一样，`Array.isArray()` 适用于跨框架传递的值，因此许多 JavaScript 库现在实现了类似此方法的方法：

```javascript
function isArray(value) {
    if (typeof Array.isArray === "function") {
        return Array.isArray(value);
    } else {
        return Object.prototype.toString.call(value) === "[object Array]";
    }
}
```

`Array.isArray()` 方法在 Internet Explorer 9+、Firefox 4+、Safari 5+、Opera 10.5+ 和 Chrome 中已实现。

## 检测属性

开发者通常使用 null（以及 undefined）的另一种情况是，当试图确定某个属性是否存在于对象中时。例如：

```javascript
// Bad: Checking falsiness
if (object[propertyName]) {
    // do something
}
```

```javascript
// Bad: Compare against null
if (object[propertyName] != null) {
    // do something
}
```

```javascript
// Bad: Compare against undefined
if (object[propertyName] != undefined) {
    // do something
}
```

这些示例中的每一个实际上都在检查给定名称的属性的值，而不是检查给定名称的属性是否存在，这在处理 0、""（空字符串）、false、null 和 undefined 等假值时可能导致错误。毕竟，这些都是属性的有效值。例如，如果属性正在跟踪一个数字，其值很可能是零。在这种情况下，第一个示例可能会导致 bug。同样，如果属性值可能是 null 或 undefined，所有三个示例都可能导致 bug。

检测属性存在的最佳方法是使用 in 运算符。in 运算符仅检查命名属性的存在而不读取其值，从而避免与本节前面的语句产生歧义。如果属性既存在于实例上，又从对象的原型继承，in 运算符返回 true。例如：

```javascript
var object = {
    count: 0,
    related: null
};
```

```javascript
// Good
if ("count" in object) {
    // this executes
}
```

```javascript
// Bad: Checking falsy values
if (object["count"]) {
    // this doesn't execute
}
```

```javascript
// Good
if ("related" in object) {
    // this executes
}
```

```javascript
// Bad: Checking against null
if (object["related"] == null) {
  // doesn't execute
}
```

如果你只想检查对象实例上属性的存在，则使用 hasOwnProperty() 方法。所有从 Object 继承的 JavaScript 对象都有此方法，当属性存在于实例上时（如果属性仅存在于原型上，则返回 false），它返回 true。请记住，Internet Explorer 8 及更早版本中的 DOM 对象不从 Object 继承，因此没有此属性。这意味着你需要在对潜在 DOM 对象使用 hasOwnProperty() 之前检查其存在（如果你知道该对象不是来自 DOM，可以省略此步骤）。

```javascript
// Good for all non-DOM objects
if (object.hasOwnProperty("related")) {
  //this executes
}

// Good when you're not sure
if ("hasOwnProperty" in object && object.hasOwnProperty("related")) {
  //this executes
}
```

由于 Internet Explorer 8 及更早版本的存在，我倾向于在可能的情况下使用 in 运算符，只有在需要确定实例属性时才使用 hasOwnProperty()。

每当你想要检查属性的存在时，请务必使用 in 运算符或 hasOwnProperty()。这样做可以避免很多 bug。

![](img/b5952fb0eafff982c42c2013b569fa4e_107_0.png)

当然，如果你想专门检查 null 或 undefined 的值，请使用第 1 章中的指南。

## 将配置数据与代码分离

代码只不过是为计算机执行定义一组指令。数据经常被这些指令传递和修改，最终产生结果。问题在于当数据必须更改时。每次编辑源代码时都有引入错误的风险，仅为了更改某个数据值而编辑代码，为本不应影响周围指令的事情引入了不必要的风险。设计良好的应用程序将重要数据保留在主源代码之外，以确保无忧编辑。

### 什么是配置数据？

配置数据是应用程序中的任何硬编码值。请考虑以下示例：

```javascript
// Configuration data embedded in code
function validate(value) {
    if (!value) {
        alert('Invalid value');
        location.href = "/errors/invalid.php";
    }
}

function toggleSelected(element) {
    if (hasClass(element, "selected")) {
        removeClass(element, "selected");
    } else {
        addClass(element, "selected");
    }
}
```

这段代码中有三个配置数据。第一个字符串是 "Invalid value"，显示给用户。作为 UI 字符串，它很可能会频繁更改。第二个是 URL /errors/invalid.php。随着开发进展，由于架构决策，URL 倾向于更改。第三个是 CSS 类名 “selected”。这个类名被使用了三次，这意味着类名更改需要在三个不同的位置进行更改，增加了遗漏其中一处的可能性。

这些都被视为配置数据，因为它们是未来可能更改的硬编码值。以下都是配置数据的示例：

- URL
- 在 UI 中显示的字符串
- 重复的唯一值
- 设置（即，每页项目数）
- 任何可能更改的值

关于配置数据需要记住的关键点是它会更改，你不希望因为有人改变了主页上要显示的消息而修改 JavaScript 源代码。

### 外部化配置数据

将配置数据与代码分离的第一步是外部化配置数据，这意味着将数据从 JavaScript 代码中间移出。以下是配置数据外部化后的先前示例：

```javascript
// Configuration data externalized
var config = {
    MSG_INVALID_VALUE: "Invalid value",
    URL_INVALID: "/errors/invalid.php",
    CSS_SELECTED: "selected"
};

function validate(value) {
    if (!value) {
        alert(config.MSG_INVALID_VALUE);
        location.href = config.URL_INVALID;
    }
}

function toggleSelected(element) {
    if (hasClass(element, config.CSS_SELECTED)) {
        removeClass(element, config.CSS_SELECTED);
    } else {
        addClass(element, config.CSS_SELECTED);
    }
}
```

此示例将所有配置数据存储在 config 对象中。config 的每个属性保存一个数据，每个属性名都有一个前缀，指示数据类型（MSG 表示 UI 消息，URL 表示 URL，CSS 表示类名）。命名


惯例当然是个人偏好的问题。这段代码的重要部分在于，所有配置数据都已从函数中移除，并由 config 对象中的占位符替换。

将配置数据外部化意味着任何人都可以进入并进行更改，而不会在应用程序逻辑中引入错误。这也意味着整个 config 对象可以移动到其自己的文件中，因此编辑操作远离使用数据的代码。

## 存储配置数据

配置数据最好存储在单独的文件中，以便在其与应用程序逻辑之间创建清晰的分离。一个良好的起点是为配置数据准备一个单独的 JavaScript 文件。一旦配置数据位于单独的文件中，就为管理该数据打开了更多可能性。一个值得考虑的选项是将配置数据移动到非 JavaScript 文件中。

即使你正在编写 JavaScript 应用程序，JavaScript 也不是存储配置数据的好方法。这是因为语法仍然是编程语言的语法，因此你需要确保没有引入语法错误。如果最终将 JavaScript 文件连接在一起，单行中的语法错误就会破坏整个应用程序。配置数据真正属于那些难以格式错误的文件，一旦你有了那个文件，将配置数据自动转换为 JavaScript 格式就微不足道了。

我最喜欢的配置数据格式之一是 Java 属性文件。Java 属性文件是简单的名称-值对，每个对占一行（除非你输入多行序列），形式为 name=value。等号周围是否有空格无关紧要，因此即使是这种语法也不难写对。注释通过在行前加 # 字符来表示。以下是一个示例：

```
# URL Strings
MSG_INVALID_VALUE = Invalid value

# URLs
URL_INVALID = /errors/invalid.php

# CSS Classes
CSS_SELECTED = selected
```

这个属性文件包含与前一个示例中 config 对象相同的属性。注意文件布局有多简单。没有带引号的字符串，这意味着你不必担心正确的转义或忘记关闭字符串。也没有分号或逗号需要担心。你可以简单地输入数据，完全不必担心 JavaScript 语法。

下一步是将此文件转换为 JavaScript 可用的内容。通常希望配置数据采用三种格式。第一种是 JSON，当将数据嵌入到另一个文件或设置从服务器检索数据时很有用。例如：

```
{"MSG_INVALID_VALUE":"Invalid value","URL_INVALID":"/errors/invalid.php",
"CSS_SELECTED":"selected"}
```

第二种是 JSONP（带填充的 JSON），它将 JSON 结构包装在函数中返回：

```
myfunc({"MSG_INVALID_VALUE":"Invalid value","URL_INVALID":"/errors/invalid.php",
"CSS_SELECTED":"selected"});
```

因为 JSONP 是有效的 JavaScript，你可以将此代码连接到其他文件中，以便它们可以访问数据。

最后一种选项是纯 JavaScript，即将 JSON 对象分配给变量以供以后使用，例如：

```
var config={"MSG_INVALID_VALUE":"Invalid value","URL_INVALID":"/errors/invalid.php",
"CSS_SELECTED":"selected"};
```

与 JSONP 类似，纯 JavaScript 版本一旦生成，就可以轻松地与其他 JavaScript 文件合并。

对于这些常见用例，我创建了一个名为 Props2Js 的工具，它读取 Java 属性文件并将数据输出为这三种格式之一。Props2Js 是免费开源的，可在 https://github.com/nzakas/props2js/ 上获得。它的工作原理如下：

```
java -jar props2js-0.1.0.jar --to jsonp --name myfunc
--output result.js source.properties
```

--to 选项指定输出格式，可以是“js”、“json”或“jsonp”。--name 选项指定变量名（用于“js”）或函数名（用于“jsonp”）；对于“json”，此选项被忽略。--output 选项指定要写入数据的文件。因此，这一行将名为 source.properties 的 Java 属性文件作为输入，并将带有回调函数 myfunc 的 JSONP 输出到名为 result.js 的文件中。

使用类似 Props2Js 的工具可以让你将配置数据保存在更简单的文件格式中，然后轻松地将配置数据转换为以后可供 JavaScript 使用的格式。

## 抛出你自己的错误

年轻时，编程语言中最让我困惑的部分是创建错误的能力。我第一次看到 Java 中的 throw 运算符时，反应是：“嗯，这很愚蠢；为什么你会想要导致错误呢？”错误是我的敌人——是我试图避免的东西——所以导致错误的能力似乎是语言中一个无用且危险的方面。我认为在 JavaScript 中包含相同的运算符很愚蠢，而 JavaScript 是一种人们一开始就不理解的语言。现在，经验丰富之后，我非常赞成抛出自己的错误。

在 JavaScript 中抛出错误是一门艺术。需要时间来摸索代码中哪些适当的部分应该抛出错误。不过，一旦你弄明白了这一点，就会发现调试时间会减少，对代码的满意度会提高。

### 错误的本质

在编程中，当发生意外情况时就会出现错误。也许错误的值被传递给了函数，或者数学运算有无效的操作数。编程语言定义了一组基本规则，一旦偏离这些规则就会导致错误，以便开发者可以修复代码。如果不抛出并报告错误，调试几乎是不可能的。如果一切都静默失败，你需要很长时间才能注意到问题的存在，更不用说隔离和修复它了。错误是开发者的朋友，而非敌人。

错误的问题在于它们往往会在意想不到的地方和意想不到的时间出现。更糟糕的是，默认错误消息通常过于简略，无法真正解释出了什么问题。JavaScript 错误消息臭名昭著地缺乏信息且晦涩难懂（尤其是在旧版 Internet Explorer 中），这只会加剧问题。想象一下，如果错误弹出一条消息说：“此函数失败是因为它发生了。”瞬间，你的调试任务就变得更容易了。这就是抛出自己的错误的优势。

将错误视为内置的失败情况很有帮助。在代码的特定点计划失败，总是比预料到处处可能失败更容易。这不仅在代码中，而且在产品设计中都是非常常见的做法。汽车制造有缓冲区，即车架中设计为在撞击时以可预测方式坍塌的区域。了解车架在碰撞时的反应——具体来说，哪些部分会失效——使制造商能够确保乘客安全。你的代码可以以同样的方式构建。

## 在 JavaScript 中抛出错误

由于 Web 调试的复杂性，在 JavaScript 中抛出错误可以说比在任何其他语言中都更有价值。你可以通过使用 throw 运算符并提供要抛出的对象来抛出错误。可以抛出任何类型的对象；但是，Error 对象是最典型的使用对象：

```
throw new Error("Something bad happened.")
```

内置 Error 类型在所有 JavaScript 实现中都可用，构造函数接受一个参数，即错误消息。以这种方式抛出错误时，如果错误未通过 try-catch 语句捕获，浏览器会以典型方式显示 message 的值。大多数浏览器现在都有控制台，每当发生错误时，错误信息都会输出到控制台。换句话说，你抛出的任何错误都与你未抛出的错误一样处理。

经验不足的开发者有时会仅提供一个字符串来抛出错误，例如：

```
// Bad
throw "message";
```

这样做会导致抛出错误，但并非所有浏览器都按你预期的方式响应。Firefox、Opera 和 Chrome 各自显示“未捕获的异常”消息，然后包含消息字符串。Safari 和 Internet Explorer 只是抛出“未捕获的异常”错误，根本不提供消息字符串，这对调试目的来说不太有用。

当然，你可以抛出任何想要的数据类型。没有规则禁止特定的数据类型：

```
throw { name: "Nicholas" };
throw true;
throw 12345;
throw new Date();
```

唯一需要记住的是，如果未通过 try-catch 语句捕获，抛出任何值都会导致错误。Firefox、Opera 和 Chrome 都会对抛出的值调用 String() 以显示合理的错误消息。Safari 和 Internet Explorer 不会。让所有浏览器都显示自定义错误消息的唯一可靠方法是使用 Error 对象。





## 抛出错误的优势

抛出自己的错误允许你提供浏览器将显示的确切文本。你不仅可以包含行号和列号，还可以包含成功调试问题所需的任何信息。我建议你始终在错误消息中包含函数名以及函数失败的原因。考虑以下函数：

```
function getDivs(element) {
    return element.getElementsByTagName("div");
}
```

此函数的目的是检索 element 的所有后代 <div> 元素。与 DOM 交互的函数经常会收到 null 值，而本应是 DOM 元素。如果将 null 传递给此函数会发生什么？你会得到诸如“object expected”之类的晦涩错误消息。然后你需要查看执行堆栈才能实际定位问题的来源。通过抛出错误，调试变得容易得多：

```
function getDivs(element) {
    if (element && element.getElementsByTagName) {
        return element.getElementsByTagName("div");
    } else {
        throw new Error("getDivs(): Argument must be a DOM element.");
    }
}
```

现在 getDivs() 会抛出错误，每当 element 不符合继续条件时，就会抛出一个非常明确说明问题的错误。如果此错误出现在浏览器控制台中，你会立即知道从哪里开始调试，并且最可能的原因是某个时刻检索 DOM 元素的调用返回了 null。

我喜欢将抛出错误视为为自己留下便利贴，说明某事失败的原因。

## 何时抛出错误

了解如何抛出错误只是方程式的一部分；了解何时抛出错误是另一部分。因为 JavaScript 没有类型或参数检查，许多开发人员错误地认为他们不应该为每个函数实现这种检查。这样做是不切实际的，并可能对脚本的整体性能产生不利影响。考虑这个函数，它试图实施过度严格的类型检查：

```
// Bad: Too much error checking
function addClass(element, className) {
  if (!(element || typeof element.className !== "string")) {
    throw new Error("addClass(): First argument must be a DOM element.");
  }

  if (typeof className !== "string") {
    throw new Error("addClass(): Second argument must be a string.");
  }

  element.className += " " + className;
}
```

此函数只是向给定元素添加 CSS 类；然而，函数的大部分内容都用于错误检查。尽管在每个函数中检查每个参数（模仿静态类型语言）可能很诱人，但在 JavaScript 中这样做往往是过度的。关键是识别代码中可能以特定方式失败的部分，并且只在那里抛出错误。简而言之，只在错误已经会发生的地方抛出错误。

前一个示例中错误最可能的原因是将 null 引用传递给函数。如果第二个参数是 null、数字或布尔值，则不会抛出错误，因为 JavaScript 会将值强制转换为字符串。这可能意味着 DOM 元素的显示结果不符合预期，但这当然不算严重错误。因此，我只会检查 DOM 元素，如下所示：

```
// Good
function addClass(element, className) {
  if (!(element || typeof element.className !== "string")) {
    throw new Error("addClass(): First argument must be a DOM element.");
  }

  element.className += " " + className;
}
```

如果函数只会由已知实体调用，则错误检查可能是不必要的（私有函数就是这种情况）；如果你无法提前识别函数将被调用的所有位置，那么你可能需要一些错误检查，并且更有可能从抛出自己的错误中受益。抛出错误的最佳位置是实用函数，例如 addClass() 函数，它是脚本环境的一般部分，可能在许多地方使用，这正是 JavaScript 库的情况。

所有 JavaScript 库都应该从其公共接口为已知错误条件抛出错误。jQuery、YUI 和 Dojo 等大型库无法预测你何时何地会调用它们的函数。它们的工作就是告诉你何时在做愚蠢的事情，因为你不应该为了弄清楚出了什么问题而调试库代码。错误的调用堆栈应该在库的接口处终止，而不应更深。没有什么比看到错误深入库中 12 个函数更糟糕的了；库开发人员有责任防止这种情况发生。

私有 JavaScript 库也是如此。许多 Web 应用程序都有自己的专有 JavaScript 库，要么与知名公共选项一起构建，要么代替它们构建。库的目标是让开发人员的生活更轻松，方法是提供远离肮脏实现细节的抽象。抛出错误有助于将那些肮脏的实现细节安全地隐藏在开发人员之外。

抛出错误的一些良好经验法则：

- 一旦你修复了难以调试的错误，尝试添加一两个自定义错误，以便在问题再次发生时能更轻松地解决它。
- 如果你在编写代码并想，“我希望 [something] 不会发生——那会真的搞乱这段代码”，那么当那个 something 发生时抛出一个错误。
- 如果你在编写将由你不认识的人使用的代码，请考虑他们可能会如何错误地使用该函数，并在这些情况下抛出错误。

请记住，目标不是防止错误——而是让错误在发生时更容易调试。

## try-catch 语句

JavaScript 提供 try-catch 语句，能够在错误由浏览器处理之前拦截抛出的错误。可能导致错误的代码位于 try 块中，处理错误的代码放入 catch 块。例如：

```
try {
  somethingThatMightCauseAnError();
} catch (ex) {
  handleError(ex);
}
```

当 try 块中发生错误时，执行立即停止并跳转到 catch 块，其中提供错误对象。你可以检查此对象以确定从错误中恢复的最佳行动方案。

还可以添加 finally 子句。finally 子句包含无论是否发生错误都将执行的代码。例如：

```
try {
  somethingThatMightCauseAnError();
} catch (ex) {
  handleError(ex);
} finally {
  continueDoingOtherStuff();
}
```

在某些情况下，finally 子句有点棘手。例如，如果 try 子句包含 return 语句，则直到 finally 被求值后才会实际返回。由于这种棘手性，finally 很少使用，但如果有必要，它是错误处理的强大工具。

## 抛出还是 try-catch？

通常，开发人员难以判断是应该抛出错误还是使用 try-catch 捕获错误。错误只应在应用程序堆栈的最深处抛出，如前面讨论的那样，这通常意味着 JavaScript 库。任何处理应用程序特定逻辑的代码都应该具有错误处理能力，因此应该捕获从较低级别组件抛出的错误。

应用程序逻辑始终知道它为何调用特定函数，因此最适合处理错误。永远不要有 catch 子句为空的 try-catch 语句；你应该始终以某种方式处理错误。例如，永远不要这样做：

```
// Bad
try {
    somethingThatMightCauseAnError();
} catch (ex) {
    // noop
}
```

如果你知道错误可能发生，那么你也应该知道如何从该错误中恢复。你从错误中恢复的方式在开发模式下可能与实际投入生产的内容不同，这没关系。重要的是你实际上在处理错误，而不是只是忽略它。

## 错误类型

ECMA-262 指定七种错误对象类型。这些类型由 JavaScript 引擎在发生各种错误条件时使用，也可以手动创建：

- **Error**：所有错误的基类型。引擎永远不会实际抛出。
- **EvalError**：在通过 eval() 执行代码时发生错误时抛出。
- **RangeError**：当数字超出其范围时抛出——例如，尝试创建包含 -20 个项目的数组（new Array(-20)）。这些错误在正常执行期间很少发生。
- **ReferenceError**：当期望对象但不可用时抛出——例如，尝试在 null 引用上调用方法。
- **SyntaxError**：当传递给 eval() 的代码有语法错误时抛出。





### 类型错误 (TypeError)

当变量的类型出乎意料时抛出——例如，`new 10` 或 `true` 中的 `"prop"`。

### URI 错误 (URIError)

当格式不正确的 URI 字符串传入 `encodeURI`、`encodeURIComponent`、`decodeURI` 或 `decodeURIComponent` 时抛出。

了解存在不同类型的错误可以使处理它们更加容易。所有错误类型都继承自 `Error`，因此使用 `instanceof Error` 检查类型不会提供任何有用信息。通过检查更具体的错误类型，你可以获得更健壮的错误处理：

```
try {
  // something that causes an error
} catch (ex) {
  if (ex instanceof TypeError) {
    // handle the error
  } else if (ex instanceof ReferenceError) {
    // handle the error
  } else {
    // handle all others
  }
}
```

如果你抛出自己的错误，并且抛出的数据类型不是错误，那么你可以更容易地区分自己的错误和浏览器抛出的错误。然而，抛出实际的 `Error` 对象而不是其他对象类型有几个优势。

首先，如前所述，错误消息将在浏览器的正常错误处理机制中显示。其次，浏览器在抛出 `Error` 对象时会附加额外信息。这些信息因浏览器而异，但它们为错误提供了上下文信息，例如行号和列号，在某些浏览器中还有堆栈和源信息。当然，如果你只是使用 `Error` 构造函数，就会失去区分自己的错误和浏览器抛出的错误的能力。

解决方案是创建继承自 `Error` 的自定义错误类型。这样做既可以提供额外信息，又能将你的错误与浏览器抛出的错误区分开来。你可以使用以下模式创建自定义错误类型：

```
function MyError(message) {
  this.message = message;
}

MyError.prototype = new Error();
```

这段代码有两个重要部分：`message` 属性，浏览器需要知道实际的错误字符串；以及将原型设置为 Error 的实例，这向 JavaScript 引擎标识该对象为错误。现在你可以抛出 MyError 的实例，浏览器会像对待原生错误一样响应：

```
throw new MyError("hello world");
```

这种方法的唯一警告是 Internet Explorer 8 及更早版本不会显示错误消息。相反，你会看到通用的“Exception thrown but not caught”错误消息。这种方法的巨大优势是自定义错误对象允许你专门测试自己的错误：

```
try {
    // something that causes an error
} catch (ex) {
    if (ex instanceof MyError) {
        // handle my own errors
    } else {
        // handle all others
    }
}
```

如果你总是捕获抛出的任何错误，那么 Internet Explorer 的这个小缺陷不应该太重要。在具有适当错误处理的系统中，这种方法的好处巨大。这种方法为确定给定错误的正确处理方案提供了更多灵活性和信息。

## 不要修改你不拥有的对象

JavaScript 的一个独特之处是没有什么是神圣的。默认情况下，你可以修改任何能够接触到的对象。无论该对象是开发者定义的还是默认执行环境的一部分，只要你能访问它，就有可能修改它。在单开发者项目中这不是问题，因为唯一控制所有代码的人始终知道正在修改什么。然而，在多开发者项目中，随意修改对象是一个大问题。

### 你拥有什么？

当你的代码创建对象时，你就拥有该对象。创建对象的代码不一定由你编写，但只要是你负责维护的代码，你就拥有该对象。例如，YUI 团队拥有 YUI 对象，Dojo 团队拥有 dojo 对象。尽管最初编写定义对象代码的人可能不再参与其中，但相应的团队仍然是这些对象的所有者。

在项目中使用 JavaScript 库时，你不会自动成为其对象的所有者。在多开发者项目中，每个人都假设库对象按文档所述工作。如果你使用 YUI 并修改 YUI 对象，那么你就在为团队设置陷阱。总有人会掉进去，并引起问题。

请记住，如果你的代码没有创建该对象，那么它就不是你可以修改的，这包括：

- 原生对象（Object、Array 等）
- DOM 对象（例如，document）
- 浏览器对象模型（BOM）对象（例如，window）
- 库对象

所有这些对象都是项目执行环境的一部分。你可以按原样使用这些组件或创建新功能；你不应该修改已有的内容。

### 规则

企业软件需要一致且可靠的执行环境才能维护。在其他语言中，你将现有对象视为用于完成任务的库。在 JavaScript 中，你可能将现有对象视为可以随心所欲的游乐场。你应该像对待实用工具库一样对待现有的 JavaScript 对象：

- 不要覆盖方法。
- 不要添加新方法。
- 不要删除现有方法。

当你是项目中唯一工作的人时，很容易进行这类修改，因为你了解并预期它们。但在大型项目中与团队合作时，做出这样的更改会造成大量混乱和时间浪费。

### 不要覆盖方法

JavaScript 中最糟糕的做法之一是覆盖你不拥有的对象上的方法，这正是我在 My Yahoo! 团队工作时遇到问题的原因。不幸的是，JavaScript 使得覆盖现有方法变得非常容易。即使是最受尊敬的方法，document.getElementById()，也可以轻易被覆盖：

```
// Bad
document.getElementById = function() {
    return null;   // talk about confusing
};
```

没有任何东西能阻止你像本示例那样覆盖 DOM 方法。更糟的是，页面上的任何脚本都能覆盖任何其他脚本的方法。因此，任何脚本都可以将 document.getElementById() 覆盖为始终返回 null，这反过来会导致依赖此方法的 JavaScript 库和其他代码失败。你也完全失去了原始功能，无法找回。

你可能还会看到这样的模式：

```
// Bad
document._originalGetElementById = document.getElementById;
document.getElementById = function(id) {
    if (id == "window") {
        return window;
    } else {
        return document._originalGetElementById(id);
    }
};
```

在此示例中，原始 document.getElementById() 的指针存储在 document._originalGetElementById() 中，以便日后使用。然后，document.getElementById() 被覆盖为包含新方法。新方法在某些情况下可能会调用原始方法，但在一种情况下不会。这种覆盖加回退模式至少和原始模式一样糟糕，甚至更糟，因为有时 document.getElementById() 表现符合预期，有时则不然。

我有亲身经历处理有人覆盖现有对象方法后的后果。这发生在我在 My Yahoo! 团队工作期间，因为有人覆盖了 YUI 2 YAHOO.util.Event.stopEvent() 方法以做其他事情。追踪这个问题花了几天时间，因为我们都假设该方法一直在做它一直做的事，所以一旦在调试器中遇到它，我们就从未进入该方法。一旦我们发现被覆盖的方法，我们也发现了其他错误，因为同一方法在其他地方按其原始预期用途被使用——但当然它没有那样表现。解决这个问题简直是一团糟，在大型项目中浪费了大量时间和金钱。

### 不要添加新方法

在 JavaScript 中，向现有对象添加新方法非常简单。你只需将函数赋值给现有对象即可使其成为方法，从而允许修改各种对象：

```
// Bad - adding method to DOM object
document.sayImAwesome = function() {
    alert("You're awesome!");
};
```

```
// Bad - adding method to native object
Array.prototype.reverseSort = function() {
    return this.sort().reverse();
};
```

```
// Bad - adding method to library object
YAHOO.something = function() {
    // code
};
```

几乎没有什么能阻止你向遇到的任何对象添加方法。向你不拥有的对象添加方法的大问题是你可能会遇到命名冲突。仅仅因为一个对象现在没有某个方法，并不意味着将来不会有。更糟的是，如果将来的原生方法与你的方法表现不同，那么你就会面临维护噩梦。

从 Prototype JavaScript 库的历史中吸取教训。Prototype 因修改各种 JavaScript 对象而闻名。它向 DOM 和原生


随心所欲地操作对象；事实上，该库的大部分是作为现有对象的扩展定义的，而不是创建自己的对象。Prototype 开发者将该库视为填补 JavaScript 缺口的一种方式。在 1.6 版本之前，Prototype 实现了一个名为 document.getElementsByClassName() 的方法。你可能认识这个方法，因为它在 HTML5 中被正式定义，以标准化 Prototype 的方法。

Prototype 的 document.getElementsByClassName() 方法返回包含指定 CSS 类的元素数组。Prototype 还在数组上有一个方法，即 Array.prototype.each()，它遍历数组并对每个项执行一个函数。这导致开发者编写如下代码：

```javascript
document.getElementsByClassName("selected").each(doSomething);
```

这段代码在 HTML5 标准化该方法且浏览器开始原生实现之前都没有问题。Prototype 团队知道原生的 document.getElementsByClassName() 即将到来，因此他们进行了类似于以下的防御性编码：

```javascript
if (document.getElementsByClassName) {
  document.getElementsByClassName = function(classes) {
    // non-native implementation
  };
}
```

因此，Prototype 仅在 document.getElementsByClassName() 不存在时才对其进行定义。本以为问题就这样结束了，但有一个重要事实。HTML5 的 document.getElementsByClassName() 不返回数组，因此 each() 方法不存在。原生 DOM 方法使用一种名为 NodeList 的专用集合类型，而 document.getElementsByClassName() 返回了一个 NodeList，以与其他 DOM 方法保持一致。

由于 NodeList 原生或通过 Prototype 添加都没有 each() 方法，因此在具有 document.getElementsByClassName() 原生实现的浏览器中执行 each() 会导致 JavaScript 错误。最终结果是 Prototype 的用户不得不同时升级库代码和自己的代码——这简直是维护噩梦。

吸取 Prototype 的教训。你无法准确预测 JavaScript 未来将如何变化。随着标准的演进，它们常常从 Prototype 等 JavaScript 库中汲取灵感，以确定下一代功能。事实上，ECMAScript 5 中定义了一个原生的 Array.prototype.forEach() 方法，其工作方式与 Prototype 的 each() 方法非常相似。问题是，你不知道官方功能将与原有功能有何不同，即使是细微的差异也可能引发大问题。

大多数 JavaScript 库都具有插件架构，允许你安全地向库中添加新功能。如果你想修改库，创建插件是做到这一点的最佳且最易于维护的方式。

## 不要删除方法

删除 JavaScript 方法与添加方法一样容易。当然，重写方法是删除现有方法的一种形式。消除方法的最简单方式是将其名称设置为 null：

```javascript
// Bad - eliminating a DOM method
document.getElementById = null;
```

将方法设置为 null 可确保其无法被调用，无论其是如何定义的。如果方法定义在对象实例上（而非对象原型上），则也可以使用 delete 运算符将其删除：

```javascript
var person = {
  name: "Nicholas"
};
delete person.name;
console.log(person.name); // undefined
```

此示例从 person 对象中删除 name 属性。delete 运算符仅适用于实例属性和方法。如果在原型属性或方法上使用 delete，则无效。例如：

```javascript
// No effect
delete document.getElementById;
console.log(document.getElementById("myelement")); // still works
```

由于 document.getElementById() 是原型方法，无法使用 delete 将其删除。但是，如前面的示例所示，仍可将其设置为 null 以防止访问。

不言而喻，删除已存在的方法是一种不良实践。开发者不仅依赖该方法的存在，而且可能已经有代码在使用该方法。删除正在使用的方法会导致运行时错误。如果你的团队不应使用某个特定方法，应通过文档或静态代码分析将其标记为弃用。删除方法应是绝对的最后手段。

不删除方法对于你拥有的对象来说，实际上也是一种良好实践。从库或原生对象中删除方法非常困难，因为有第三方代码依赖该功能。在许多情况下，库和浏览器不得不长期保留有缺陷或不完整的方法，因为删除它们会导致无数网站出错。

## 更好的方法

修改你不拥有的对象是解决某些问题的方法。这通常不是自然而然发生的；而是因为开发者遇到了可以通过对象修改解决的问题。然而，几乎任何给定问题都有不止一种解决方案。大部分计算机科学知识都是通过解决 Java 等静态类型语言中的问题而演化出来的。有许多方法，称为设计模式，可以在不直接修改现有对象的情况下扩展它们。

在 JavaScript 之外，对象增强最常见的形式是继承。如果存在一种对象能够完成你想要的大部分功能，那么你可以从它继承并添加额外功能。JavaScript 中有两种基本形式的继承：基于对象和基于类型。

JavaScript 中仍然存在一些显著的继承限制。首先，从 DOM 或 BOM 对象继承目前尚不可行。其次，由于数字索引与 length 属性之间的复杂关系，从 Array 继承也并不完全可行。

## 基于对象的继承

在基于对象的继承（通常称为原型继承）中，一个对象在不调用构造函数的情况下从另一个对象继承。ECMAScript 5 的 Object.create() 方法是一个对象从另一个对象继承的最简单方式。例如：

```javascript
var person = {
    name: "Nicholas",
    sayName: function() {
        alert(this.name);
    }
};

var myPerson = Object.create(person);

myPerson.sayName(); // pops up "Nicholas"
```

此示例创建一个名为 myPerson 的新对象，该对象从 person 继承。继承通过将 myPerson 的原型设置为 person 来实现。之后，myPerson 可以访问 person 上的相同属性和方法，直到定义了同名的新属性或方法。例如，定义 myPerson.sayName() 会自动切断对 person.sayName() 的访问：

```javascript
myPerson.sayName = function() {
    alert("Anonymous");
};
```

```javascript
myPerson.sayName(); // pops up "Anonymous"
person.sayName(); // pops up "Nicholas"
```

Object.create() 方法允许你指定第二个参数，即包含要添加到新对象的额外属性和方法的对象。例如：

```javascript
var myPerson = Object.create(person, {
    name: {
        value: "Greg"
    }
});
```

```javascript
myPerson.sayName(); // pops up "Greg"
person.sayName(); // pops up "Nicholas"
```

在此示例中，myPerson 具有其自己的 name 值，因此调用 sayName() 会显示 "Greg" 而不是 "Nicholas"。

以这种方式创建新对象后，你可以完全自由地按自己的意愿修改新对象。毕竟，你是新对象的所有者，因此可以自由添加新方法、重写现有方法，甚至在新对象上删除方法（或者更确切地说，只是防止访问它们）。

## 基于类型的继承

基于类型的继承与基于对象的继承的工作方式类似，都依赖原型从现有对象继承。然而，基于类型的继承使用构造函数而不是对象，这意味着你需要访问要从中继承的对象的构造函数。你之前在这本书中已经看到了基于类型的继承示例：

```javascript
function MyError(message) {
    this.message = message;
}
```

```javascript
MyError.prototype = new Error();
```

在此示例中，MyError 类型从 Error 继承，Error 被称为超类型。它通过将 Error 的新实例分配给 MyError.prototype 来实现这一点。之后，每个 MyError 实例都从 Error 继承其属性和方法，并且现在可以与 instanceof 一起使用：


var error = new MyError("Something bad happened.");
console.log(error instanceof Error); // true
console.log(error instanceof MyError); // true

基于类型的继承最好与开发者定义的构造函数一起使用，而不是与 JavaScript 中原生存在的构造函数一起使用。此外，基于类型的继承通常需要两个步骤：原型继承，然后是构造函数继承。构造函数继承是指使用新创建对象的 this 值调用超类型构造函数。例如：

```
function Person(name) {
    this.name = name;
}
```

```
function Author(name) {
    Person.call(this, name); // inherit constructor
}
```

```
Author.prototype = new Person();
```

在这段代码中，Author 类型继承自 Person。属性 name 实际上由 Person 类型管理，因此 Person.call(this, name) 允许 Person 构造函数继续定义该属性。Person 构造函数在 this 上运行，this 就是新的 Author 对象。因此，name 最终被定义在新的 Author 对象上。

与基于对象的继承一样，基于类型的继承让你在创建新对象时拥有灵活性。定义一个类型可以让你拥有同一对象的多个实例，它们都继承自一个共同的超类型。你的新类型应该定义你想要使用的精确属性和方法，这些属性和方法可以与超类型完全不同。

## 外观模式

外观模式是一种流行的设计模式，它为现有对象创建一个新接口。外观是一个完全新的对象，它在幕后与现有对象协同工作。外观有时也被称为包装器，因为它们用不同的接口包装现有对象。如果继承不适用于你的用例，那么创建外观是下一步的合理选择。

Both jQuery and YUI use facades for their DOM interfaces. As mentioned previously, you can’t inherit from DOM objects, so the only option for safely adding new functionality is to create a facade. Here’s an example DOM object wrapper:

```
function DOMWrapper(element) {
    this.element = element;
}
```

```
DOMWrapper.prototype.addClass = function(className) {
    this.element.className += " " + className;
};
```

```
DOMWrapper.prototype.remove = function() {
    this.element.parentNode.removeChild(this.element);
};

// Usage
var wrapper = new DOMWrapper(document.getElementById("my-div"));

// add a CSS class
wrapper.addClass("selected");

// remove the element
wrapper.remove();
```

DOMWrapper 类型期望将一个 DOM 元素传递给其构造函数。该元素被存储起来，以便以后引用，并且定义了在该元素上工作的方法。addClass() 方法是为尚未实现 HTML5 classlist 属性的元素添加 CSS 类的简便方法。remove() 方法封装了从 DOM 中移除元素的操作，消除了开发者访问元素父节点的需要。

外观非常适合可维护的 JavaScript，因为你对接口拥有完全控制权。你可以允许或禁止访问底层对象的任何属性或方法，从而有效地过滤对该对象的访问。你还可以添加比现有方法更简单的新方法（就像本示例中的情况一样）。如果底层对象以任何方式发生变化，你可以对外观进行更改，使你的应用程序继续工作。

![](img/b5952fb0eafff982c42c2013b569fa4e_128_0.png)

## 关于 Polyfills 的说明

当 ECMAScript 5 和 HTML5 功能开始在浏览器中实现时，JavaScript polyfills（也称为 shims）变得流行起来。Polyfill 实现了在较新浏览器中已明确定义并原生实现的功能。例如，ECMAScript 5 为数组添加了 forEach() 方法。该方法可以使用 ECMAScript 3 实现，因此旧浏览器可以像使用较新浏览器一样使用 forEach()。Polyfill 的关键在于它们以完全兼容的方式实现原生功能。由于该功能在某些浏览器中存在，因此可以测试不同情况是否以符合标准的方式处理。

Polyfills often add new methods to objects they don't own to achieve their end goal. I'm not a fan of polyfills, but I do understand why people use them. Polyfills are marginally safer than other types of object modification, because the native implementation already exists and can be worked with. Polyfills add new methods only when the native one isn't present and the nonnative version behaves the same as the native one.

Polyfill 通常会向它们不拥有的对象添加新方法以实现其最终目标。我并不喜欢 Polyfill，但我理解人们为什么使用它们。Polyfill 比其他类型的对象修改稍微安全一些，因为原生实现已经存在并且可以与之协作。Polyfill 仅在原生方法不存在且非原生版本与原生版本行为相同时才添加新方法。

The advantage of polyfills is that you can easily remove them when you're supporting only browsers with the native functionality. If you choose to use a polyfill, do your due diligence. Make sure the functionality matches the native version as closely as possible and double-check that the library has unit tests to verify the functionality. The disadvantage of polyfills is that they may not accurately implement the missing functionality, and then you end up with more problems rather than fewer.

Polyfill 的优势在于，当你只支持具有原生功能的浏览器时，可以轻松地将其移除。如果你选择使用 Polyfill，请务必尽职调查。确保功能尽可能与原生版本匹配，并再次检查库是否有单元测试来验证功能。Polyfill 的劣势在于它们可能无法准确实现缺失的功能，然后你最终会得到更多问题而不是更少问题。

For best maintainability, avoid polyfills and instead create a facade over existing native functionality. This approach gives you the most flexibility, which is especially important when native implementations have bugs. In that case, you never want to use the native API directly, because you can't insulate yourself from the implementation bugs.

为了获得最佳可维护性，请避免使用 Polyfill，而是在现有原生功能之上创建一个外观。这种方法为你提供了最大的灵活性，这在原生实现存在 bug 时尤其重要。在这种情况下，你永远不想直接使用原生 API，因为你无法使自己免受实现 bug 的影响。

## 防止修改

ECMAScript 5 引入了几种防止对象修改的方法。理解此功能很重要，因为现在可以锁定对象，以确保没有人（无论是意外还是故意）更改他们不应该更改的功能。此功能在 Internet Explorer 9+、Firefox 4+、Safari 5.1+、Opera 12+ 和 Chrome 中受支持。防止修改有三个级别：

- **防止扩展**
  不能向对象添加新属性或方法，但现有属性或方法可以被修改或删除。

- **密封**
  与防止扩展相同，此外还防止删除现有属性和方法。

- **冻结**
  与密封相同，此外还防止修改现有属性和方法（所有字段均为只读）。

每种锁定类型都有两个方法：一个执行操作的方法和一个确认操作已执行的方法。对于防止扩展，使用 Object.preventExtensions() 和 Object.isExtensible()：

```
var person = {
    name: "Nicholas"
};

// lock down the object
Object.preventExtensions(person);

console.log(Object.isExtensible(person)); // false

person.age = 25; // fails silently unless in strict mode
```

在这个示例中，person 被锁定以防止扩展，因此 Object.isExtensible() 为 false。尝试分配新属性或方法将在非严格模式下静默失败。在严格模式下，任何尝试向不可扩展对象添加新属性或方法的操作都会导致错误。

To seal an object, use Object.seal(). You can determine whether an object is sealed using Object.isSealed():

```
// lock down the object
Object.seal(person);
console.log(Object.isExtensible(person)); // false
console.log(Object.isSealed(person)); // true
delete person.name; // fails silently unless in strict mode
person.age = 25; // fails silently unless in strict mode
```

要密封对象，请使用 Object.seal()。你可以使用 Object.isSealed() 来确定对象是否已被密封：

当对象被密封时，其现有属性和方法无法被删除，因此尝试删除 name 将在非严格模式下静默失败。在严格模式下，尝试删除属性或方法会导致错误。密封对象也是不可扩展的，因此 Object.isExtensible() 返回 false。

To freeze an object, use Object.freeze(). You can determine whether an object is frozen using Object.isFrozen():

```
// lock down the object
Object.freeze(person);
console.log(Object.isExtensible(person)); // false
console.log(Object.isSealed(person)); // true
console.log(Object.isFrozen(person)); // true
person.name = "Greg"; // fails silently unless in strict mode
person.age = 25; // fails silently unless in strict mode
delete person.name; // fails silently unless in strict mode
```

要冻结对象，请使用 Object.freeze()。你可以使用 Object.isFrozen() 来确定对象是否已被冻结：

Frozen objects are considered both nonextensible and sealed, so Object.isExtensible() returns false and Object.isSealed() returns true for all frozen objects. The big difference between frozen objects and sealed objects is that you cannot modify any existing properties or methods. Any attempt to do so fails silently in non-strict mode and throws an error in strict mode.

冻结对象被认为既不可扩展又已被密封，因此对于所有冻结对象，Object.isExtensible() 返回 false，Object.isSealed() 返回 true。冻结对象与密封对象之间的重大区别在于，你无法修改任何现有属性或方法。任何此类尝试都会在非严格模式下静默失败，并在严格模式下抛出错误。

Preventing modification using these ECMAScript 5 methods is an excellent way to ensure that your objects aren’t modified without your knowledge. If you’re a library author, you may want to lock down certain parts of the core library to make sure they’re not accidentally changed to or from where extensions are allowed to live. If you’re an application developer, lock down any parts of the application that shouldn’t change. In both cases, using one of the lock-down methods should happen only after you’ve

使用这些 ECMAScript 5 方法防止修改是确保对象不会在你不知情的情况下被修改的绝佳方式。如果你是库作者，你可能希望锁定核心库的某些部分，以确保它们不会被意外更改，从而改变扩展允许所在的位置。如果你是应用程序开发者，请锁定不应更改的应用程序的任何部分。在这两种情况下，使用锁定方法之一应该只在你已



完全定义了所有对象功能。一旦对象被锁定，就无法恢复。

如果你决定防止对象被修改，我强烈建议使用严格模式。在非严格模式下，尝试修改不可修改的对象总是会静默失败，这在调试时可能非常令人沮丧。使用严格模式，同样的尝试会抛出错误，并使修改无法工作的原因更加明显。

![](img/b5952fb0eafff982c42c2013b569fa4e_131_0.png)

很可能在未来，原生JavaScript和DOM对象都将使用此ECMAScript 5功能内置一些防止修改的保护。

## 浏览器检测

浏览器检测一直是Web开发中一个备受关注的话题。这场争夺比JavaScript浏览器检测早出现几年，始于Netscape Navigator的推出，这是第一款真正流行且广泛使用的Web浏览器。Netscape Navigator 2.0远远领先于其他任何可用的Web浏览器，以至于网站在返回任何有用内容之前都开始查找其特定的用户代理字符串。这迫使其他浏览器厂商（尤其是Microsoft）在其用户代理字符串中加入内容，以绕过这种形式的浏览器检测。

### 用户代理检测

最早的浏览器检测形式是用户代理检测，这是一个服务器（后来还有客户端）查看用户代理字符串并确定浏览器的过程。在那个时期，服务器会根据用户代理字符串定期阻止某些浏览器查看网站上的任何内容。受益最大的浏览器是Netscape Navigator。Netscape无疑是功能最强大的浏览器，因此网站将其作为唯一能够正确显示网站的浏览器来定位。Netscape的用户代理字符串如下所示：

```
Mozilla/2.0 (Win95; I)
```

当Internet Explorer最初发布时，它基本上被迫复制Netscape用户代理字符串的很大一部分，以确保服务器会将网站提供给这个新浏览器。由于大多数用户代理检测是通过查找"Mozilla"然后获取斜杠后的版本号来完成的，因此Internet Explorer的用户代理字符串是：

```
Mozilla/2.0 (compatible; MSIE 3.0; Windows 95)
```

Internet Explorer的推出现在意味着每个人的用户代理字符串检测都将这个新浏览器识别为Netscape。这开启了新浏览器部分复制现有浏览器用户代理字符串的趋势，这一趋势一直持续到Chrome的发布，Chrome的用户代理字符串包含Safari字符串的部分，而Safari字符串又包含Firefox字符串的部分，Firefox字符串又包含Netscape字符串的部分。

时光来到2005年，JavaScript开始变得流行起来。浏览器的用户代理字符串（即向服务器报告的同一字符串）可以通过JavaScript中的navigator.userAgent访问。用户代理字符串检测进入了网页，JavaScript进行的用户代理字符串检测与服务器相同，例如：

```
// Bad
if (navigator.userAgent.indexOf("MSIE") > -1) {
  // it's Internet Explorer
} else {
  // it's not
}
```

随着越来越多的网站在JavaScript中采用用户代理检测，一组新的网站开始在浏览器中失效。近十年前服务器遇到的同一问题以JavaScript的形式重新出现。

最大的问题是，由于浏览器之间相互模仿以确保兼容性，用户代理字符串解析很困难。每种新浏览器都需要更新用户代理检测代码，而从浏览器发布到修改后的代码部署之间的时间差，可能会导致无数用户获得糟糕的体验。

这并不是说没有有效使用用户代理字符串的方法。有编写良好的库（无论是JavaScript还是服务器端）提供了相当不错的检测机制。不幸的是，这些库也需要不断更新，因为浏览器在不断发展，新浏览器不断发布。这种整体方法从长远来看是不可维护的。

用户代理检测在JavaScript中确定正确行动方案时应始终是最后的选择。如果你选择用户代理检测，那么最安全的做法是仅检测旧版浏览器。例如，如果你需要做一些特殊处理来让代码在Internet Explorer 8及更早版本中工作，那么你应该检测Internet Explorer 8及更早版本，而不是尝试检测Internet Explorer 9及更高版本，例如：

```
if (isInternetExplorer8orEarlier) {
  // handle IE8 and earlier
} else {
  // handle all other browsers
}
```

在这种情况下，你的优势在于Internet Explorer 8及更早版本的用户代理字符串是众所周知的且不会改变。即使你的代码继续运行到Internet Explorer 25的发布，该代码很可能在无需进一步修改的情况下继续工作。相反情况不成立——如果你尝试检测Internet Explorer 9及更高版本，你将不得不不断更新代码。

![](img/b5952fb0eafff982c42c2013b569fa4e_134_0.png)

浏览器并不总是报告其原始用户代理字符串。几乎所有Web浏览器都很少提供用户代理切换功能。开发人员经常对此感到担忧，因此即使在用户代理检测是唯一选择时，也不会采用它，因为“你永远无法确定”。我的建议是不要担心用户代理伪造。如果用户足够精通以切换其用户代理字符串，那么她也足够精通以理解这样做可能会以不可预见的方式导致网站失效。如果浏览器自称是Firefox但表现不像Firefox，那不是你的错。试图猜测报告的用户代理字符串没有意义。

## 特性检测

开发人员转向一种称为特性检测的技术，以寻求一种更合理的基于浏览器的条件处理方法。特性检测通过测试特定浏览器特性并仅在存在时使用它来工作。因此，与其这样做：

```
// Bad
if (navigator.userAgent.indexOf("MSIE 7") > -1) {
// do something
}
```

你应该这样做：

```
// Good
if (document.getElementById) {
// do something
}
```

这两种方法之间存在区别。第一种是按名称和版本测试特定浏览器；第二种是测试特定特性，即document.getElementById。因此，用户代理嗅探会得知正在使用的确切浏览器和版本（或至少是浏览器报告的版本），而特性检测则确定给定对象或方法是否可用。请注意，这两者是完全不同的结果。

因为特性检测不依赖于对正在使用哪种浏览器的了解，而仅依赖于哪些特性可用，因此确保在新浏览器中支持变得微不足道。例如，当DOM还很年轻时，并非所有浏览器都支持document.getElementById()，因此有很多代码如下所示：

```
// Good
function getById (id) {
    var element = null;

    if (document.getElementById) { // DOM
        element = document.getElementById(id);
    } else if (document.all) { // IE
        element = document.all[id];
    } else if (document.layers) { // Netscape < 4
        element = document.layers[id];
    }

    return element;
}
```

这是特性检测的良好且适当的用法，因为代码测试一个特性，如果存在则使用它。对`document.getElementById()`的测试排在第一位，因为它是基于标准的解决方案。之后是两个特定于浏览器的解决方案。如果这些特性都不可用，则该方法简单地返回null。这个函数最好的地方在于，当Internet Explorer 5和Netscape 6发布并支持`document.getElementById()`时，这段代码不需要更改。

前一个示例说明了良好特性检测的几个重要部分：
- 1. 测试标准解决方案
- 2. 测试特定于浏览器的解决方案
- 3. 如果没有可用解决方案，提供逻辑回退

同样的方法今天也用于浏览器在规范最终确定期间实验性实现的前沿特性。例如，`requestAnimationFrame()`方法在2011年底正在最终确定，当时几个浏览器已经使用厂商前缀实现了自己的版本。

`requestAnimationFrame()`的正确特性检测如下所示：

```
// Good
function setAnimation (callback) {
    if (window.requestAnimationFrame) {
        return requestAnimationFrame(callback); // standard
    } else if (window.mozRequestAnimationFrame) { // Firefox
        return window.mozRequestAnimationFrame(callback);
    } else if (window.webkitRequestAnimationFrame) { // WebKit
        return webkitRequestAnimationFrame(callback);
    } else if (window.oRequestAnimationFrame) { // Opera
        return window.oRequestAnimationFrame(callback);
    } else if (window.msRequestAnimationFrame) { // IE
        return window.msRequestAnimationFrame(callback);
    }
    return setTimeout(callback, 0);
}





这段代码首先会查找标准的 `requestAnimationFrame()` 方法，只有在找不到时才会继续查找特定于浏览器的实现。对于不支持的浏览器，最后的选择是改用 `setTimeout()`。同样，即使浏览器后来改用基于标准的实现，这段代码也无需更新。

## 避免特征推断

特征检测的一种不当用法称为特征推断。特征推断试图在仅验证一个特征存在的情况下使用多个特征。一个特征的存在是通过另一个特征的存在来推断的。问题在于，推断是一种假设而非事实，这可能导致维护问题。例如，下面是一些使用特征推断的旧代码：

```javascript
// Bad - uses feature inference
function getById (id) {
    var element = null;

    if (document.getElementsByTagName) {    // DOM
        element = document.getElementById(id);    // DOM
    } else if (window.ActiveXObject) {    // IE
        element = document.all[id];
    } else {    // Netscape < 4
        element = document.layers[id];
    }

    return element;
}
```

这个函数是特征推断的最糟糕例子。这里做出了几个推断：

- 如果存在 `document.getElementsByTagName()`，则 `document.getElementById()` 也存在。本质上，这个假设是根据一个 DOM 方法的存在来推断所有 DOM 方法都可用。
- 如果存在 `window.ActiveXObject`，则 `document.all` 也存在。这个推断基本上是说 `window.ActiveXObject` 仅存在于 Internet Explorer 中，而 `document.all` 也仅存在于 Internet Explorer 中，所以如果你知道其中一个存在，那么另一个也一定存在。事实上，某些版本的 Opera 支持 `document.all`。
- 如果这两个推断都不成立，那么它一定是 Netscape Navigator 4 或更早版本。这并不完全正确。

你不能根据另一个特征的存在来推断某个特征的存在。两个特征之间的关系最多是牵强的，最坏的情况是偶然的。这就像说，“如果它看起来像鸭子，那么它一定会像鸭子一样呱呱叫。”

## 避免浏览器推断

不知从何时起，许多 Web 开发者对用户代理检测和特征检测之间的区别感到困惑。代码开始被编写得类似于这样：

```javascript
// Bad
if (document.all) { // IE
  id = document.uniqueID;
} else {
  id = Math.random();
}
```

这段代码的问题是，对 `document.all` 的测试被用作对 Internet Explorer 的隐式检查。一旦已知浏览器是 Internet Explorer，假设就认为可以安全地使用 `document.uniqueID`，这是 IE 特有的。然而，你测试的只是 `document.all` 是否存在，而不是浏览器是否是 Internet Explorer。仅仅因为 `document.all` 存在，并不意味着 `document.uniqueID` 也可用。存在一个错误的暗示，可能导致代码中断。

为了更清晰地说明这个问题，开发者开始将这样的代码：

```javascript
var isIE = navigator.userAgent.indexOf("MSIE") > -1;
```

替换为这样的代码：

```javascript
// Bad
var isIE = !!document.all;
```

做出此更改表明对“不要使用用户代理检测”的误解。你不是在查找特定的浏览器，而是在查找一个特征，然后试图推断它是特定的浏览器，这同样糟糕。这被称为 _浏览器推断_，是一种非常糟糕的做法。

不知从何时起，开发者意识到 `document.all` 实际上并不是确定浏览器是否为 Internet Explorer 的最佳方式。之前的代码被更具体的代码取代，例如：

```javascript
// Bad
var isIE = !!document.all && document.uniqueID;
```

这种方法属于“太聪明”的编程范畴。你试图通过描述越来越多的识别特征来过度识别某个东西。更糟糕的是，没有什么能阻止其他浏览器实现相同的功能，这最终会导致这段代码返回不可靠的结果。

浏览器推断甚至进入了一些 JavaScript 库。以下片段来自 MooTools 1.1.2：

```javascript
// from MooTools 1.1.2
if (window.ActiveXObject) {
  (window.ie = window[window.XMLHttpRequest ? 'ie7' : 'ie6'] = true);
} else if (document.childNodes && document.all && !Navigator.taintEnabled)
    window.webkit = window[window.xpath ? 'webkit420' : 'webkit419'] = true;
else if (document.getBoxObjectFor != null || window.mozInnerScreenX != null)
    window.gecko = true;
```

这段代码试图根据浏览器推断来确定正在使用哪个浏览器。这段代码有几个问题：

- Internet Explorer 8 支持 `window.ActiveXObject` 和 `window.XMLHttpRequest`，会被识别为 Internet Explorer 7。
- 任何实现 `document.childNodes` 的浏览器，如果尚未被识别为 Internet Explorer，很可能会被报告为 WebKit。
- 被识别的 WebKit 版本数量远远不够，而且 WebKit 422 及更高版本又会被错误地报告为 WebKit 420。
- 没有针对 Opera 的检查，因此 Opera 要么会被错误地报告为其他浏览器之一，要么根本不会被检测到。
- 每当发布新浏览器时，这段代码都需要更新。

浏览器推断代码的问题数量相当令人生畏，尤其是最后一个问题。对于每个新浏览器版本，MooTools 都必须更新这段代码，并尽快推送给所有用户以避免代码中断。这从长远来看是不可维护的。

要理解为什么浏览器推断不起作用，你只需回想高中数学课，逻辑语句通常在那里教授。逻辑语句由假设（p）和结论（q）组成，形式为“如果 p，那么 q”。你可以尝试改变语句形式来确定真理。有三种改变语句的方法：

- 逆命题：如果 q，那么 p
- 否命题：如果非 p，那么非 q
- 对偶命题：如果非 q，那么非 p

语句的各种形式之间有两个重要关系。如果原语句为真，则对偶命题也为真。例如，如果原语句是“如果它是汽车，那么它有轮子”（这是真的），那么对偶命题“如果它没有轮子，那么它不是汽车”也是真的。

第二个关系是逆命题和否命题之间的关系，所以如果一个为真，另一个也必须为真。这在逻辑上是合理的，因为逆命题和否命题之间的关系与原语句和对偶命题之间的关系相同。

也许比这两个关系更重要的是那些不存在的关系。如果原语句为真，则不能保证逆命题为真。这就是基于特征的浏览器检测失效的地方。考虑这个真实的陈述。“如果它是 Internet Explorer，那么实现了 `document.all`。”对偶命题“如果未实现 `document.all`，那么它不是 Internet Explorer”也是真的。逆命题“如果实现了 `document.all`，那么它是 Internet Explorer”并不完全正确（某些版本的 Opera 实现了它）。基于特征的检测假设逆命题总是成立，而实际上不存在这样的关系。

在结论中添加更多部分也没有帮助。再次考虑陈述，“如果它是汽车，那么它有轮子。”逆命题显然是错误的。“如果它有轮子，那么它是汽车。”你可以尝试使其更精确：“如果它是汽车，那么它有轮子且需要燃料。”检查逆命题：“如果它有轮子且需要燃料，那么它是汽车。”也不正确，因为飞机符合这个描述。再试一次：“如果它是汽车，那么它有轮子、需要燃料且使用两个车轴。”同样，逆命题不会成立。

问题根植于人类语言：很难用一系列单一的方面来定义整体。我们有“汽车”这个词，因为它隐含了许多方面，否则你必须列出这些方面来识别你开车去上班的那辆东西。通过命名越来越多的特征来识别浏览器，正是同样的问题。你会接近，但永远不会是可靠的分类。

MooTools 自己和他们的用户选择基于特征的浏览器检测，把自己和用户逼入了绝境。Mozilla 自 Firefox 3 起就警告说，`getBoxObjectFor()` 方法已弃用，并将在未来版本中删除。因为 MooTools 依赖此方法来确定浏览器是否基于 Gecko，Mozilla 在 Firefox 3.6 中删除该方法意味着任何运行旧版 MooTools 的人都可能受到影响。这一情况促使 MooTools 发出呼吁，升级到最新版本，其中该问题被“修复”。解释如下：

> 我们彻底改造了基于用户代理字符串的浏览器检测。由于潜在问题，这已成为 JavaScript 库中的标准做法，正如 Firefox 3.6 所展示的那样。随着浏览器越来越接近，通过查看特征来区分它们将变得更加困难和危险。从现在起，浏览器检测只会在无法避免的情况下使用，以期提供人们期望从一流 JavaScript 框架中获得的跨浏览器一致体验。

## 应该使用什么？

特征推断和浏览器推断都是非常糟糕的做法，应不惜一切代价避免。直接的特征检测是最佳实践，在几乎所有情况下，这正是你需要的。通常，你只需要知道在使用某个特征之前是否已实现它。不要试图推断特征之间的关系，因为你最终会得到假阳性或假阴性。

我不会说永远不要使用用户代理检测，因为我确实相信存在有效的用例。如果你正在考虑用户代理嗅探，请记住这一点：唯一安全的做法是针对特定浏览器的旧版本。你绝不应该针对最新的浏览器版本或未来版本。





## Automation

> "我……很少有比花一整天时间给电脑编程，让它自动完成一项否则需要我亲手花上好十秒钟才能做完的任务时更开心的了。" ——道格拉斯·亚当斯，《最后生还机会》

2000年之前，Web开发者通常直接将JavaScript文件连同注释一起，以源代码控制中的相同形式放置到Web服务器上。如果源代码控制中有10个文件，那么服务器上也有10个文件。这种镜像方式（即本地和服务器上的内容完全相同）允许快速更改。此外，这催生了“查看源代码”时代，许多Web开发者通过访问网站并查看页面源代码及其JavaScript来学习。

当然，与今天的标准相比，那时网站上的JavaScript数量仍然相当少。过去，单个开发者编写一百行JavaScript代码是常态，而如今的现代Web应用程序通常有成千上万行JavaScript，由十几个或更多开发者修改。不用说，旧的做法已经不再适用。

所有大型（以及许多小型）Web应用程序都依赖自动化来处理其JavaScript文件。自动化在Web应用程序栈的其他部分中很常见，但直到2005年才开始广泛用于JavaScript。将JavaScript加入整体Web应用程序自动化系统是保持可维护性的重要步骤，可让你拥有与系统其他部分相同类型的保障措施。

### 优点和缺点

使用自动化构建系统处理JavaScript的优点如下：

- 源代码控制中的代码不必与投入生产的内容镜像一致，因此你可以随意设置源代码控制，而无需担心它是否针对服务器使用进行了优化。

- 可以自动执行静态分析以查找错误。

- 部署前，JavaScript可以以多种方式处理，包括文件合并和压缩。

- 测试是自动化的，因此可以轻松识别问题。

- 自动部署到生产服务器很容易。

- 你可以轻松快速地重新运行常见任务。

使用此类自动化也存在一些缺点：

- 开发者在开发环境中进行更改时可能需要运行本地构建。一些开发者很难适应这一步骤，因为他们已经习惯于进行更改并只需刷新浏览器。

- 部署到生产环境的代码与正在编辑的代码不尽相同，这使得生产环境中的bug更难追踪。

- 技术能力较弱的开发者可能难以使用构建系统。

根据我的经验，部署自动化的优点远大于缺点。即使是那些讨厌在更改后需要运行本地构建的开发者，一旦意识到系统的优点，也往往会改变看法。

## 文件和目录结构

在设置构建系统之前，第一步是确定文件和目录的布局。这种结构在很大程度上受项目类型的影响。如果项目是一个独立的JavaScript库，你可能希望的结构与包含网站所有文件的项目所需的结构不同。

### 最佳实践

无论项目类型如何，以下几种最佳实践适用于JavaScript文件和目录结构：

- **每个文件一个对象**

  每个JavaScript文件应仅包含一个JavaScript对象的代码。这种模式在其他编程语言中很常见，通常使维护更容易。拥有多个单对象文件可以减少多人同时处理同一文件的风险。尽管当今的源代码控制系统在合并两个不同人员的更改方面非常出色，但合并冲突仍然会发生。文件越少，合并冲突的可能性就越大。每个文件保持一个JavaScript对象可以最大限度地降低这种风险。

- **在目录中分组相关文件**

  如果你有多个相关对象，请将所有这些文件放入一个目录中。例如，你可能有多个包含创建单个模块代码的文件。为该模块创建一个专门包含所有文件的目录是有意义的。分组相关文件有助于开发者轻松定位功能。

- **将第三方代码分开保存**

  任何不是由你编写或维护的代码（例如JavaScript库）都应保存在源代码控制的独立部分中。事实上，理想的设置根本不检入JavaScript库，而是直接从内容分发网络（CDN）加载它。如果无法做到，将文件保存在源代码控制中的单独目录是最佳方法。

### 确定构建位置

构建后的JavaScript文件位置应是一个完全独立的目录，且不检入源代码控制。网站应配置为使用此构建位置而不是源目录。不检入构建后的文件很重要，因为这些文件是构建系统的产物，这些产物在最终部署前可能会被多人或多个系统重新创建多次。部署应触发一个构建，以创建要部署的最终产物。

### 将测试代码保持在附近

你的JavaScript测试代码也应检入源代码控制，并位于可预测的位置。这使开发者能够轻松注意到何时缺少测试。

如果你正在处理的JavaScript是较大网站或Web应用程序的一部分，而不是独立的JavaScript项目，那么文件和目录结构会略有不同。整体目录结构通常由所使用的服务器端框架决定。尽管整体目录结构因项目而异，但你无疑会有一个专门用于JavaScript的子目录。这个子目录可能被称为scripts或javascript，但几乎总是有一个专门用于JavaScript文件的单一目录。在该目录中，有几种常见的布局。

### 基本布局

一种流行的布局风格是在JavaScript目录中设置三个主要目录：

- **build**

  用于最终构建的文件。理想情况下，不应检入。

- **src**

  用于所有源文件。包含用于分组文件的子目录。

- **test 或 tests**

  用于所有测试文件。通常包含一些与src镜像的子目录结构或文件结构。

CSS Lint是我管理的一个项目，采用了这种方法的变体。请参见图13-1。

![](img/b5952fb0eafff982c42c2013b569fa4e_146_0.png)

图13-1. CSS Lint目录结构

对于CSS Lint，构建目录永远不会被检入；但是，发布目录始终包含最新的稳定版本。src目录有几个子目录，将相关功能分组在一起。tests目录镜像src的目录结构，因此src/core/CSSLint.js的测试位于tests/core/CSSLint.js。

jQuery也采用这种布局的一种形式。唯一的区别是，jQuery将所有源文件直接放入`src`目录，而不是为每个文件设置子目录。子目录保留用于核心功能的扩展和资源。测试目录随后包含与其测试的源文件同名的文件。因此，`src/ajax.js`由`tests/ajax.js`进行测试（请参见图13-2）。

Dojo采用与jQuery类似的形式。Dojo的重大区别在于没有顶级`src`目录。相反，顶级包含源文件以及用于核心功能的扩展和资源的子目录。有一个顶级tests目录，它镜像顶级目录本身的布局，因此`date.js`由`tests/date.js`进行测试（请参见图13-3）。

YUI 3使用原始布局的修改版本。`src`的每个子目录代表一个单一的YUI模块，每个模块至少有四个子目录：

- **docs**

  用于文档

- **js**

  用于JavaScript源文件

- **meta**

  用于模块元数据

- **tests**

  用于模块测试

YUI中的测试可能是HTML文件或JavaScript文件，因此`tests`中包含的内容因模块而异。通常，至少有一个同名文件



![](img/b5952fb0eafff982c42c2013b569fa4e_147_0.png)

## 图 13-2. jQuery 目录结构

作为源文件，因此 js/arraysort.js 由 tests/arraysort.html 或 tests/arraysort.js 进行测试。参见图 13-4。

## 图 13-3. Dojo 目录结构

```
dojo
  _base
  firebug
  cldr
  color
  date
  dnd
  fx
  io
  nls
  resources
  rpc
  selector
  store
  tests
AdapterRegistry.js
aspect.js
back.js
behavior.js
cache.js
colors.js
config.js
cookie.js
cldr/nls.js
date.js
DeferredList.js
dojo.js
dojo.profile.js
dojo
  base
  firebug
  cldr
  color
  date
  dnd
  fx
  io
  nls
  resources
  store
  tests
  _base
  cache
  color
  data
  dnd
  html
  io
  nls
  resources
  store
  uacss
  uacss
  window
```

## 图 13-4. YUI 3 目录结构

```
yui3
  build
  sandbox
src
  anim
  app
  arraysort
    array
      querystring.js
    meta
  tests
    arraysort.html
    build.properties
    builder.js
    HISTORY.md
    README.md
async-queue
```

您选择的布局样式在很大程度上取决于您的开发和构建流程。应对其进行优化，以限制构建时间，并让开发人员轻松知道新文件应放置在哪里。

构建工具的选择通常取决于将使用它的开发人员熟悉的工具。我个人最喜欢的 JavaScript 构建系统工具是 Ant。Ant 最初是为 Java 项目创建的构建工具，但其易于使用的 XML 语法和内置任务使其也成为 JavaScript 的绝佳选择。在我撰写本书之前进行的一项非正式调查中，Ant 是用于 JavaScript 的最常被提及的构建工具，尽管最近引入了较新的构建工具。如果您发现 Ant 不太适合您，附录 B 中列出了几种替代方案。

本书专注于使用 Ant 的 JavaScript 构建系统，但讨论的所有工具和技术也可以应用于其他构建系统。

## 安装

Ant 运行需要 Java，因此请确保系统上已安装 Java。如果您使用的是 Mac OS X，则 Ant 已默认安装；对于 Ubuntu，请运行 `sudo apt-get install ant` 来安装 Ant。对于其他操作系统，请按照 http://ant.apache.org/manual/install.html 中的说明进行操作。

## 构建文件

Ant 的主构建文件是 build.xml。当 Ant 在命令行上运行时，它会在当前目录中查找此文件，因此最好将 build.xml 放在项目的根目录中。您不需要将所有构建相关信息都保留在此文件中，但 build.xml 必须存在，Ant 才能正常工作。

如您所料，build.xml 是一个包含如何执行构建的说明的 XML 文件。Ant 构建系统有三个基本部分：

**任务**
进程中的单个步骤，例如运行程序或复制文件

**目标**
将任务按顺序分组的命名分组

**项目**
所有目标的命名容器

构建系统的每个部分都由一个 XML 元素表示。以下是一个示例 `build.xml` 文件：

```xml
<project name="maintainablejs" default="hello">
    <target name="hello">
        <echo>hello world!</echo>
    </target>
</project>
```

每个 `build.xml` 文件都以表示整个项目的 `<project>` 元素开头。`name` 属性是必需的，用于唯一标识此项目。`default` 属性指定在未显式提供目标时要执行的默认目标。

此文件包含一个由 `<target>` 元素表示的目标。此处 `name` 属性也是必需的。`<echo>` 元素表示 echo 任务，它将封闭的文本输出到控制台。您可以在目标中拥有任意数量的任务，并在项目中拥有任意数量的目标。

![](img/b5952fb0eafff982c42c2013b569fa4e_151_0.png)

### 运行构建

有了 `build.xml` 文件后，在该目录中打开命令提示符并键入：

```
`ant`
```

默认情况下，Ant 将读取 `build.xml` 文件和 `<project>` 的 `default` 属性，以确定要执行哪个目标。如果您使用上一示例中的 `build.xml` 文件运行 `ant`，它将执行 `hello` 目标。您可以选择直接在命令行上指定要运行的目标：

```
`ant hello`
```

在命令行上指定目标名称时，Ant 不再使用默认目标。

在这两种情况下，您将看到类似于以下内容的控制台输出：

```
Buildfile: /home/nicholas/tmp/build.xml

hello:
    [echo] Hello world!

BUILD SUCCESSFUL
Total time: 0 seconds
```

输出始终以正在使用的构建文件作为第一行。之后，您将看到正在执行的目标，后跟正在执行的任务列表。任务名称用方括号括起来；任何输出都显示在右侧。您还将看到一条大写字母消息，指示构建是否成功，后跟构建所花费的时间。这些项目在确定构建错误原因时都很有帮助。

## 目标依赖项

每个目标可以选择指定依赖项——在当前目标执行之前必须运行且必须成功的其他目标。依赖项使用 `depends` 属性指定，该属性是要首先执行的目标的逗号分隔有序列表。以下是一个示例：

```
<project name="maintainablejs" default="hello">
    <target name="hello">
        <echo>Hello world!</echo>
    </target>

    <target name="goodbye" depends="hello">
        <echo>Goodbye!</echo>
    </target>
</project>
```

在此 `build.xml` 文件中，目标 `goodbye` 依赖于目标 `hello`。因此，运行 `ant goodbye` 会产生以下输出：

```
Buildfile: /home/nicholas/tmp/build.xml

hello:
    [echo] Hello world!

goodbye:
    [echo] Goodbye!

BUILD SUCCESSFUL
Total time: 0 seconds
```

从输出中可以看出，`hello` 目标在 `goodbye` 目标之前执行，并且两者都成功了。

在大多数构建文件中，有一小部分您会频繁使用的目标。大多数目标都是单个步骤，旨在由按特定顺序执行多个目标的汇总目标使用。

## 属性

Ant 属性类似于 JavaScript 中的变量，因为它们是可在构建脚本执行过程中更改和操作的数据的通用容器。属性使用 `<property>` 元素定义：

```
<project name="maintainables">
    <property name="version" value="0.1.0" />
</project>
```

每个 `<property>` 元素都需要 name 和 value 属性。您可以稍后使用 `${version}` 引用该属性，例如：

版本是 ${version}

执行此 Ant 脚本时，输出如下：

```
Buildfile: /home/nicholas/tmp/build.xml
version:
    [echo] Version is 0.1.0

BUILD SUCCESSFUL
Total time: 0 seconds
```

每当您想要将属性值插入任务时，都会使用特殊的 `${}` 语法。

属性也可以定义在 Java 属性文件中并直接加载到 Ant。例如，假设您有一个名为 build.properties 的属性文件，包含以下内容：

```
version = 0.1.0
copyright = Copyright 2012 Nicholas C. Zakas. All rights reserved.
```

您可以使用 `<loadproperties>` 元素并使用 srcfile 属性指定文件名，将这些属性导入 Ant 脚本：

```
<project name="maintainables" default="version">
    <loadproperties srcfile="build.properties" />
    <target name="version">
        <echo>Version is ${version}</echo>
    </target>
</project>
```

使用 `<loadproperties>` 加载的属性以与在 build.xml 中显式定义的属性相同的方式访问。对于大量属性，或需要在多个 Ant 脚本之间共享的属性，最好将它们放在单独的 Java 属性文件中。

至少，最好声明几个可在整个项目中使用的属性，例如：

- **src.dir** 根源代码位置
- **build.dir** 构建文件应存放的位置
- **lib.dir** 依赖项位置

在本书的其余部分，您将看到这些属性在 Ant 任务中被使用。请务必在项目中适当定义它们。

## Buildr

Buildr (https://github.com/nzakas/buildr) 是一个旨在以更简单的语法收集常见前端相关 Ant 任务的项目。有大量可用于处理 JavaScript 文件的工具，但它们的工作方式略有不同。Buildr 将所有这些不同的工具封装在可用于 Ant 脚本的任务中。

要使用 Buildr，您必须先获取源代码副本。一旦您在计算机上拥有目录结构，就可以使用此命令导入所有任务：

```
<import file="/path/to/buildr/buildr.xml"/>
```

此命令允许您的 build.xml 文件使用 Buildr 中定义的所有自定义任务。以下章节将向您展示如何从头创建 Ant 任务以及如何使用 Buildr 任务。





由于 JavaScript 在部署前不需要编译，Web 开发人员没有额外的编译步骤来识别错误。JavaScript 代码验证器通过对 JavaScript 代码进行静态分析，在一定程度上填补了这一空白。你在本书前面已经了解了 JSLint 和 JSHint。在本章中，你将学习如何将 JSHint 集成到构建系统中，以自动分析和验证 JavaScript 代码。

本章使用 JSHint，因为它附带了适合与 Rhino 一起运行的预构建命令行文件。截至撰写本文时，JSLint 没有预构建的命令行文件，尽管一些第三方已经编写了包含 JSLint 命令行控件的实用程序。

## 查找文件

验证文件的第一步是定位文件。为此目的有两个不同的任务：`<fileset>` 和 `<filelist>`。当你想要基于模式包含大量文件时，使用 `<fileset>` 任务。将 `dir` 属性指定为要查找的目录，然后使用 `includes` 和文件名模式，例如：

```
<fileset dir="./src" includes="**/*.js" />
```

此文件集包含 `src` 目录中的所有 JavaScript 文件。你还可以选择指定要排除的文件模式：

```
<fileset dir="./src" includes="**/*.js" excludes="**/*-test.js" />
```

此文件集包含所有 JavaScript 文件，但以 `-test.js` 结尾的文件除外。这是排除与源文件位于同一目录中的单元测试文件的常见做法。

`<filelist>` 任务的工作方式类似，但你必须显式列出要包含的文件。当你想要检索特定文件集的引用时，最适合使用此任务。`<fileset>` 元素也期望一个用于目录的 `dir`。`files` 属性包含逗号分隔的文件列表。例如：

```
<filelist dir="..." files="core/core.js" />
```

在实践中，你最终会比 `<filelist>` 更频繁地使用 `<fileset>`，因为你更有可能处理大量文件组，而不是特定的命名文件。

## 任务

`<apply>` 任务用于在 Ant 目标中对一组文件执行命令行实用程序。由于 JSHint 是用 JavaScript 编写的，你需要使用 Rhino 命令行 JavaScript 引擎来执行它。从 http://www.mozilla.org/rhino 下载最新的 Rhino 版本，并将 `js.jar` 文件放入依赖文件夹（`lib.dir`）。

要在命令行上运行 JSHint，请键入以下内容：

```
java -jar js.jar jshint.js [options] [list of files]
```

例如：

```
java -jar js.jar jshint.js curly=true,noempty=true core/core.js
```

`<apply>` 任务允许你使用 `<arg>` 元素重新创建命令行条目。使用 `<arg>` 有两种方式：为文件或目录引用指定 `path` 属性，或为纯文本指定 `line` 属性。你可以将命令行格式分解为以下部分：

- **java**: 要执行的程序，由 `<apply>` 的 `executable` 属性指定
- **-jar**: java 的一个选项，由 `<arg>` 的 `line` 属性表示
- **jshint.js**: 主 JSHint 文件，由 `<arg>` 的 `path` 属性表示
- **curly=true,noempty=true**: 选项，由 `<arg>` 的 `line` 属性表示
- **core/core.js**: 要验证的文件，由 `<arg>` 的 `path` 属性表示

基于此，你可以快速为此实用程序创建一个 Ant 骨架：

```
<target name="validate">
    <apply executable="java">
        <arg line="-jar" />
        <arg path="js.jar" />
        <arg path="jshint.js" />
        <arg
            line="curly=true,forin=true,latedef=true,noempty=true,undef=true,rhino=false"
        />
        <arg path="core/core.js" />
    </apply>
</target>
```

虽然这种方法有效，但你实际上应该对一组 JavaScript 文件运行 JSHint，而不是对单个文件。`apply` 任务通过允许你指定 `<fileset>`，然后使用 `<srcfile>` 元素将其包含在命令行的特定位置，使此步骤变得容易。例如，以下目标验证源目录中的所有 JavaScript 文件：

```
<target name="validate">
    <apply executable="java">
        <fileset dir="${src.dir}" includes="**/*.js" />
        <arg line="-jar" />
        <arg path="js.jar" />
        <arg path="${jslint.js}" />
        <arg />
        <arg line="curly=true,forin=true,latedef=true,noempty=true,undef=true,rhino=false" />
        <srcfile/>
    </apply>
</target>
```

此 Ant 目标现在对 `<fileset>` 元素指定的每个文件执行 JSHint。你可以通过以下方式运行目标：

- ant validate

## 改进目标

虽然 validate 目标工作良好，但可以进行一些改进。首先，当前版本会对每个文件运行一次 JSHint。因此，如果有三个 JavaScript 文件，这相当于运行以下内容：

- `java -jar js.jar jshint.js curly=true,noempty=true first.js`
- `java -jar js.jar jshint.js curly=true,noempty=true second.js`
- `java -jar js.jar jshint.js curly=true,noempty=true third.js`

运行 Java 时存在一些开销，具体来说是 Java 虚拟机（JVM）的创建和销毁。此任务会为目标增加大量时间。

JSHint 命令行脚本实际上接受多个文件，因此完全可以使用一个 JVM 来检查每个文件。幸运的是，`<apply>` 任务使传入所有文件名变得容易。你只需将 `parallel` 属性设置为 `true`。

```
<target name="validate">
    <apply executable="java" parallel="true">
        <fileset dir="${src.dir}" includes="**/*.js" />
        <arg line="-jar" />
        <arg path="js.jar" />
        <arg path="${jslint.js}" />
        <arg
            line="curly=true,forin=true,latedef=true,noempty=true,undef=true,rhino=false"
        />
        <srcfile/>
    </apply>
</target>
```

通过添加一个属性，validate 目标现在一次性将所有文件传递到命令行（用空格分隔）。这样做允许 JSHint 使用一个 JVM 读取和验证所有文件，并显著提高目标速度。

对 validate 目标的最后一个改进是，如果验证失败，则构建失败。添加此步骤通常是个好主意，因为它可以确保开发人员意识到问题。validate 目标的当前版本会将验证失败输出到命令行，但任何后续任务都将继续执行，可能导致失败消息滚出屏幕。

你可以通过将 `failonerror` 属性设置为 `"true"` 来强制 `<apply>` 导致构建失败：

```
<target name="validate">
    <apply executable="java" failonerror="true" parallel="true">
        <fileset dir="${src.dir}" includes="**/*.js" />
        <arg line="-jar" />
        <arg path="${js.jar}" />
        <arg path="${jslint.js}" />
        <srcfile/>
        <arg value="${jslint.options}" />
        <arg line="curly=true,forin=true,latedef=true,noempty=true,undef=true,rhino=false" />
    </apply>
</target>
```

validate 目标的此版本将在 `<apply>` 执行期间发生错误时导致构建失败。错误是可执行文件返回的任何非零退出代码。因为 JSHint 在发生验证错误时返回 1，所以它会导致构建失败。

## 其他改进

改进 validate 任务的最后一步是将三个数据项外部化：

- `js.jar` 的位置
- `jshint.js` 的位置
- 命令行选项

由于这些可能会在未来更改，最好将它们表示为属性，并将其包含在属性文件或 `build.xml` 文件的顶部。以下是示例属性文件：

```
src.dir = ./src
lib.dir = ./lib
rhino = ${lib.dir}/js.jar
jshint = ${lib.dir}/jshint.js

jshint.options = curly=true,forin=true,latedef=true,noempty=true,undef=true\
,rhino=false
```

然后你可以从 validate 目标引用这些属性：

```
<target name="validate">
  <apply executable="java" failonerror="true" parallel="true">
    <fileset dir="${src.dir}" includes="**/*.js" />
    <arg line="-jar" />
    <arg path="${jshint}" />
    <arg value="--config" />
    <arg path="${jshint.options}" />
    <arg line="--${srcfile}" />
    <srcfile/>
  </apply>
</target>
```

通过此更改，你可以轻松更新文件位置和 JSHint 选项，而无需返回到目标中。

## Buildr 任务

Buildr 有一个 `<jshint>` 任务，它抽象了运行 JSHint 所需的大部分配置。如前一章所述导入 `build.xml` 文件后，通过传入任意数量的 `<fileset>` 元素来使用 `<jshint>` 任务：

```
<target name="validate">
  <jshint>
    <fileset dir="${src.dir}" includes="**/*.js" />
  </jshint>
</target>
```

你还可以通过使用 `options` 属性更改默认选项：

```
<target name="validate">
  <jshint options="${jshint.options}">
    <fileset dir="${src.dir}" includes="**/*.js" />
  </jshint>
</target>
```

最终结果与使用上一节中的目标完全相同。




## 合并与烘焙

如果你已正确设置 JavaScript 文件，使每个文件包含一个对象，那么你很可能有几十个 JavaScript 文件。在部署到生产环境之前，最好将文件合并，以便页面上的 HTTP 请求更少。具体合并多少个文件以及哪些文件应合并在一起，是特定于项目的决定。无论如何，Ant 提供了一种简单的方法来合并多个文件。

### 任务

`<concat>` 任务是 Ant 中最简单的任务之一。你只需指定包含目标文件名的 destfile 属性，然后包含任意数量的 `<fileset>` 和 `<filelist>` 元素。在最简单的情况下，你可以有一个如下所示的 target：

```
<target name="concatenate">
    <concat destfile="${build.dir}/build.js">
        <fileset dir="${src.dir}" includes="**/*.js" />
    </concat>
</target>
```

此 target 将源目录中的所有 JavaScript 文件合并为构建目录中名为 build.js 的单个文件。请记住，文件按其在文件系统中出现的顺序（按字母顺序）合并。如果你需要更具体的顺序，则需要显式指定，例如：

```
<target name="concatenate">
    <concat destfile="${build.dir}/build.js">
        <filelist dir="${src.dir}" files="first.js,second.js" />
        <fileset dir="${src.dir}" includes="**/*.js" excludes="first.js,second.js" />
    </concat>
</target>
```

此版本的 target 确保 first.js 是添加到最终文件中的第一个文件，second.js 紧随其后。请记住，你可以使用任意数量的 `<fileset>` 和 `<filelist>` 元素，因此你可以按任何可以想象的顺序进行合并。

![](img/b5952fb0eafff982c42c2013b569fa4e_163_0.png)

尽管可以使用 Ant 创建复杂的合并方案，但最好限制特殊情况。将文件名保留在构建脚本之外是可维护性的好主意。尽可能使用 `<fileset>` 元素。

### 行结束符

合并文件会带来一系列挑战。最棘手的问题之一是处理文件的最后一行。如果文件的最后一行没有换行符，那么将该文件与另一个文件合并可能会导致语法错误。通过将 fixlastline 属性设置为 "yes"，`<concat>` 任务会在最后一行不存在换行符时自动添加一个：

```
<target name="concatenate">
    <concat destfile="${build.dir}/build.js" fixlastline="yes">
        <filelist dir="${src.dir}" files="first.js,second.js" />
        <fileset dir="${src.dir}" includes="**/*.js" excludes="first.js,second.js" />
    </concat>
</target>
```

为 JavaScript 始终将 fixlastline 设置为 "yes" 是个好主意，因为换行符是有效的语句结束标记。

修复最后一行很有用，但你如何知道使用哪个行结束标记？如果你的源文件由不同操作系统上的人编辑，你可能希望确保构建文件的一致性。`<concat>` 任务有一个可选的 eol 属性，用于指定使用哪些行结束标记。默认值是系统的默认值（Windows 为 "\r\n"，Unix 为 "\n"，Mac OS X 为 "\r"）。你可以选择其中任何一个值，合并文件中的所有行结束符都会自动切换到该格式：

```
<target name="concatenate">
    <concat destfile="${build.dir}/build.js" fixlastline="yes" eol="\n">
        <filelist dir="${src.dir}" files="first.js,second.js" />
        <fileset dir="${src.dir}" includes="**/*.js" excludes="first.js,second.js" />
    </concat>
</target>
```

此 target 将所有行结束标记更改为 Unix 风格，这是 JavaScript 文件的推荐格式，因为它具有最佳的跨平台兼容性（并且大多数 Web 服务器运行在 Unix 变体上）。

### 页眉和页脚

`<concat>` 任务还具有将纯文本预置和追加到结果文件的便捷功能。此功能允许你将可能无法以其他方式获得的信息片段插入文件。例如，我倾向于将构建时间插入文件，以便更容易跟踪错误。为此，我首先在文件顶部定义一个 `<stamp>` 元素：

```
<stamp>
    <format property="build.time"
        pattern="WWW d, yyyy hh:mm:ss"
        locale="en,US"/>
</stamp>
```

当 Ant 执行 build.xml 文件时，此代码会创建一个新的时间戳。生成的日期字符串存储在名为 build.time 的属性中。pattern 属性是日期时间格式字符串。然后，我可以使用 `<header>` 元素将此信息添加到构建的文件中：

```
<target name="concatenate">
    <concat destfile="${build.dir}/build.js" fixlastline="yes" eol="lf">
        <header>/* Build Time: ${build.time} */</header>
        <filelist dir="${src.dir}" files="first.js,second.js" />
        <filelist dir="${src.dir}" includes="**/*.js" excludes="first.js,second.js"/>
    </concat>
</target>
```

此新版本的 concatenate target 在文件顶部插入包含构建时间的注释。生成的文件第一行采用以下格式：
/* Build Time: May 25, 2012 03:20:45 */

还有一个 `<footer>` 元素可用于在文件底部添加其他文本。例如，此版本的 concatenate 将构建时间放在底部：

```
<target name="concatenate">
    <concat destfile="${build.dir}/build.js" fixlastline="yes" eol="lf">
        <filelist dir="${src.dir}" files="first.js,second.js" />
        <filelist dir="${src.dir}" includes="**/*.js" excludes="first.js,second.js"/>
        <footer>/* Build Time: ${build.time} */</footer>
    </concat>
</target>
```

你可以同时使用 `<header>` 和 `<footer>`，也可以只使用其中一个。

## 烘焙文件

烘焙是指在将文件视为可部署之前对其进行的最终处理。很多时候，此步骤涉及向文件中添加其他文本，或将现有文本替换为其他内容。如前示例中插入构建时间，是一种烘焙。其他常见任务包括自动包含许可证信息和插入版本信息。两者都可以使用 Ant 非常轻松地完成。

许多项目在源代码控制的某个位置包含一个许可证文件。许可证文件是分开的，因为它可能独立于代码更改。在将文件推送到生产环境之前，自动将许可证信息插入文件顶部非常有用。你可能会使用 `<fileset>` 元素插入许可证文件，但这意味着许可证文件必须采用 JavaScript 的属性注释格式。更简单的方法是让许可证文件保持纯文本，并在其周围添加注释。你可以使用 `<loadfile>` 任务从任何文件加载文本：

```
<loadfile property="license" srcfile="license.txt" />
```

此代码从 `license.txt` 加载文本并将其存储在名为 `license` 的属性中。一旦它在属性中，你可以使用 `<header>` 元素将文本作为注释插入：

```
<target name="concatenate">
    <concat destfile="${build.dir}/build.js" fixlastline="yes" eol="lf">
        <header trimleading="yes">/*!
        ${license}
        *
        * Build time: ${build.time} */
        </header>
        <fileset dir="${src.dir}" files="first.js,second.js" />
        <fileset dir="${src.dir}" includes="**/*.js" excludes="first.js,second.js" />
    </concat>
</target>
```

许可证以多行 JavaScript 注释的形式插入，其首字符为感叹号，这告诉代码压缩工具（参见第 17 章）该注释很重要且不应删除。`<header>` 元素还将 `trimleading` 设置为 "yes"。此属性指定应删除 `<header>` 内每行的前导空白。这样，最终文件中的所有文本都对齐到第一列。

烘焙的另一部分是替换文件中的某些文本，使用 `<replaceRegexp>` 任务可以非常轻松地完成。此任务会系统地遍历任意数量的文件，并使用正则表达式替换值。例如，我倾向于在源文件中使用标记 `@VERSION@` 来指示应插入版本号的位置。例如，你可能在 JavaScript 文件中有以下内容：


var MyProject = {
  version: "@VERSION@"
};

可以使用以下方式将 @VERSION@ 替换为实际的版本号：

```
<replaceregexp match="@VERSION@" replace="${version}" flags="g" byline="true">
  <fileset dir="${build.dir}" includes="**/*" />
</replaceregexp>
```

<replaceregexp> 任务从 match 属性中获取正则表达式，并将其替换为 replace 属性中的文本。使用 flags 属性指定正则表达式标志，例如 g、i 和 n，而 byline 指示正则表达式是否只匹配单行。然后，你可以指定任意数量的文件来进行此替换。

由于 <replaceregexp> 不会创建新文件，请务必在构建后的文件上运行它，如以下示例所示：

```
<target name="concatenate">
  <concat destfile="${build.dir}/build.js" fixlastline="yes" eol="lf">
    <filelist dir="${src.dir}" files="first.js,second.js" />
    <fileset dir="${src.dir}" includes="**/*.js" excludes="first.js,second.js" />
  </concat>
  <echo>Build Time: ${build.time}</echo>
  <replaceregexp match="@VERSION@" replace="${version}" flags="g" byline="true">
    <fileset dir="${build.dir}" includes="**/*" />
  </replaceregexp>
</target>
```

这段代码会将所有构建后文件中的 @VERSION@ 实例替换为 version 属性。虽然此处替换是在 concatenate 目标中进行的，但你可能还希望为烘焙（baking）设置一个单独的目标，例如：

```
<target name="bake">
  <replaceregexp match="@VERSION@" replace="${version}" flags="g" byline="true">
    <fileset dir="${build.dir}" includes="**/*" />
  </replaceregexp>
</target>
```

当烘焙步骤不涉及 <concat> 任务，并且不一定总是作为构建过程的一部分执行时，将其分离出来是有意义的。

## 最小化与压缩

在构建后的文件经过验证、合并和烘焙后，就该让这些文件尽可能小了。此步骤通过两个过程完成：最小化和压缩。最小化是指消除不必要的空白、删除注释，并对文件进行一些处理，使其尽可能小。压缩使用特定的压缩方法（例如 gzip）进一步缩小文件。最小化文件与压缩文件的区别在于：最小化文件仍然是普通文本，可以像往常一样编辑和加载（尽管会有些麻烦，因为所有格式都已删除），而压缩文件无法阅读，必须解压缩后才能在网页中使用。当今的浏览器会自动解压缩响应中带有 Content-Encoding: gzip 标头的任何压缩文件。

### 最小化

最小化 JavaScript 文件并不复杂，但如果使用不安全的过程，可能会导致错误或无效语法。因此，最好使用在进行更改之前实际解析 JavaScript 的最小化工具。解析器知道什么是有效语法，并能更轻松地创建有效语法。三种最流行的解析型最小化工具是：

### YUI Compressor

YUI Compressor 常被认为是推广基于解析器的最小化工具（而非基于正则表达式的最小化工具）的功臣，它最初由 Julien Lecomte 编写（现由 YUI 团队维护）；它会删除注释和额外的空白，并将局部变量名替换为单字符或双字符名称，以节省更多空间。YUI Compressor 将语法和运行时安全视为最高优先级，因此在可能出现错误的情况下（例如使用 eval() 或 with）会关闭变量替换。从 http://yuilibrary.com/projects/yui compressor 下载。

### Closure Compiler

一种基于解析器的最小化工具，致力于让代码尽可能小。Closure Compiler 最小化工具由 Google 工程师编写和维护；它会删除注释和额外的空白，执行变量替换，还会检查代码以寻找优化方法。例如，它可以检测到某个函数未被使用并将其直接删除。它还可以检测到某个函数仅被使用一次并将其内联。因此，Closure Compiler 最适合一次性对所有 JavaScript 代码进行处理。从 http://code.google.com/closure/compiler/ 下载。

### UglifyJS

UglifyJS 被认为是第一个基于 Node.js 的 JavaScript 最小化工具，它使用基于 JavaScript 的解析器，并用 JavaScript 编写。由 Mihai Bazon 编写，UglifyJS 会删除注释和额外的空白，替换变量名，合并 var 语句，并在过程中执行其他优化。从 https://github.com/mishoo/UglifyJS 下载或使用 npm 安装。

究竟使用哪个最小化工具取决于个人偏好。有些人偏好 YUI Compressor，因为它专注于确保生成的代码不包含错误，并且优化简单。其他人偏好 Closure Compiler，因为它生成的文件通常比 YUI Compressor 更小。还有人偏好 UglifyJS，因为它不依赖 Java，产生的语法错误比 Closure Compiler 少，同时也能生成尽可能小的结果。

### 使用 YUI Compressor 进行最小化

YUI Compressor 作为可执行 JAR 文件提供，应放置在项目的依赖文件夹中（在本示例中，该文件夹称为 lib.dir）。有几个命令行选项，但最重要的是：

- **--disable-optimizations** 关闭微优化，例如将 obj["prop"] 改为 obj.prop
- **--line-break** <column> 指定在给定列处换行，而不是生成单行输出
- **--nomunge** 关闭局部变量名替换
- **--preserve-semi** 关闭删除不必要的分号

决定使用哪些选项后，将它们放入 Java 属性文件中，如以下示例所示：

```
src.dir = ./src
lib.dir = ./lib
yuicompressor = ${lib.dir}/yuicompressor.jar
yuicompressor.options = --preserve-semi
```

接下来，创建一个用于最小化的目标。与验证一样，首先查看命令行语法很有帮助。要在命令行上运行 YUI Compressor，请键入以下内容：

```
java -jar yuicompressor.jar [options] [file] -o [outputfile]
```

例如：

```
java -jar yuicompressor.jar --preserve-semi core/core.js -o core/core-min.js
```

此命令在 `core/core.js` 上运行 YUI Compressor，并将结果输出到 `core/core-min.js`。在最小化文件时，向文件名追加 `-min` 是一种常见做法，因此目标也这样做。`<apply>` 任务再次是要使用的任务，目标如下：

```
<target name="minify">
    <apply executable="java" failonerror="true">
        <fileset dir="${build.dir}">
            <include name="**/*.js"/>
        </fileset>
        <mapper type="glob" from="*.js" to="${build.dir}/*-min.js"/>
        <arg line="-jar"/>
        <arg path="${yuicompressor}"/>
        <arg line="${yuicompressor.options}"/>
        <srcfile/>
        <arg line="-o"/>
        <targetfile/>
    </apply>
</target>
```

此目标与书中前面的 `validate` 目标非常相似。它首先将可执行文件指定为 `java`，然后指示命令应在构建目录中的所有 JavaScript 文件上运行。这些文件逐个准备就绪，并置于 `<srcfile/>` 的位置。下一行使用 `<mapper>` 任务来转换文件名。它获取任何 `<srcfile/>` 并向文件名追加 `-min`。因此 `core.js` 变为 `core-min.js`，此值用于替代 `<targetfile/>` 元素。其余的 `<arg>` 元素不言自明。

`minify` 任务设计用于在将文件构建到构建目录后使用，但可以轻松修改为在任何目录中运行。

![](img/b5952fb0eafff982c42c2013b569fa4e_171_0.png)

YUI Compressor 还包含一个 CSS 最小化工具。如果将 CSS 文件传递给 YUI Compressor，它会自动切换到 CSS 模式。

Buildr 具有一个 <yuicompressor> 任务，它封装了所有这些功能。有属性可启用每个命令行选项（属性名与命令行选项相同，只是去掉前导 --），此外还有一个必需的 outputdir 属性，用于指示应将最小化文件放置在何处。以下是示例：

```
<target name="minify">
    <yuicompressor outputdir="${build.dir}" preserve-semi="true">
        <fileset dir="${build.dir}" includes="*.js" />
    </yuicompressor>
</target>
```

<yuicompressor> 任务会自动为其创建的所有文件添加 -min 后缀。你可以包含一个或多个元素以一次性最小化所有内容。

### 使用 Closure Compiler 进行最小化

Closure Compiler 也是一个可执行 JAR 文件，需要放置在依赖文件夹中。Closure Compiler 的命令行选项比 YUI Compressor 多得多，其中许多选项仅供直接使用 Closure JavaScript 库的人使用。最重要的选项是 --compilation_level，它决定对 JavaScript 文件进行多少处理。选项如下：

- **WHITESPACE_ONLY**: 仅删除不必要的空白和注释。其他优化已关闭。
- **SIMPLE_OPTIMIZATIONS**: Closure Compiler 的默认设置。此设置删除不必要的空白和注释，同时将局部变量重命名为更短的名称。即使存在 eval() 和 with，重命名也会发生，因此如果存在其中任何一个，可能会导致运行时错误。
- **ADVANCED_OPTIMIZATIONS**: 对代码执行所有可能的优化。请谨慎使用，因为这可能会引入运行时或语法错误。

决定使用哪些选项后，将它们放入 Java 属性文件中，例如：

```
src.dir = ./src
lib.dir = ./lib

closure = ${lib.dir}/compiler.jar

closure.options = --compilation_level SIMPLE_OPTIMIZATIONS
```





要在命令行上运行 Closure Compiler，请键入以下内容：

```
java -jar compiler.jar [options] --js [file] --js_output_file [outputfile]
```

例如：

```
java -jar compiler.jar --compilation_level SIMPLE_OPTIMIZATIONS --js core/core.js --js_output_file core/core-min.js
```

此命令在 `core/core.js` 上运行 Closure Compiler，并将结果输出到 `core/core-min.js`。Ant 目标基本上与 YUI Compressor 使用的目标相同：

```
<target name="minify">
  <apply executable="java" failonerror="true">
    <fileset dir="${build.dir}" includes="**/*.js"/>
    <mapper type="glob" from="*.js" to="${build.dir}/*-min.js"/>
    <arg line="-jar"/>
    <arg path="${closure}"/>
    <arg line="${closure.options}"/>
    <arg line="-js"/>
    <srcfile/>
    <arg line="-js_output_file"/>
    <targetfile/>
  </apply>
</target>
```

除了更改 JAR 文件路径和命令行选项外，此目标与 minify 目标几乎完全相同。最终结果相同：构建目录中的每个 JavaScript 文件都会被缩小，并输出到带有 `-min` 后缀的第二个文件中。

Build 具有一个 `<closure>` 任务，它封装了所有这些功能。你可以使用 `compilation-level` 属性设置编译级别。与 `yuicompressor` 任务一样，`outputdir` 属性是必需的，并指示缩小后的文件应放置的位置。示例如下：

```
<target name="minify">
  <closure outputdir="${build.dir}" compilation-level="SIMPLE_OPTIMIZATIONS">
    <fileset dir="${build.dir}" includes="**/*.js" />
  </closure>
</target>
```

`<closure>` 任务会自动将 `-min` 后缀添加到它创建的所有文件中。你可以包含一个或多个元素以一次性缩小所有内容。

## 使用 UglifyJS 进行缩小

UglifyJS 最常通过 npm（Node.js 包管理器）在命令行上使用。在安装 UglifyJS 之前，你必须先安装 Node.js 和 npm，安装命令如下：

```
sudo npm install -g uglify-js
```

UglifyJS 命令行界面也有大量选项。但是，最常用的是：

- `--beautify`: 对代码进行美化而非缩小它
- `--no-mangle`: 关闭函数和变量名替换
- `--no-mangle-functions`: 仅关闭函数名替换
- `--no-dead-code`: 启用删除不可达代码

UglifyJS 在命令行上的基本格式是：

```
uglifyjs [options] -o [outputfile] [file]
```

例如：

```
uglifyjs --no-mangle-functions -o core/core-min.js core/core.js
```

此命令在 core/core.js 上运行 UglifyJS，并将结果输出到 core/core-min.js。重要的是，原始文件必须放在所有其他选项之后。

与其他缩小工具一样，最好将首选选项放入属性文件中，如下所示：

```
src.dir = ./src
lib.dir = ./lib
uglifyjs = uglifyjs
uglifyjs.options = --no-mangle-functions
```

UglifyJS 的 Ant 目标比其他目标稍微简单一些，因为它是一个独立的可执行文件。不要将 <apply> 的 executable 属性设置为 Java，而应将其设置为 uglifyjs。然后像往常一样传递其他信息：

```
<target name="minify">
<apply executable="uglifyjs" failonerror="true">
<fileset dir="${build.dir}" includes="**/*.js"/>
<mapper type="glob" from="*.js" to="${build.dir}/*.min.js"/>
<arg line="${uglifyjs.options}"/>
<arg line="-o"/>
<targetfile>
<srcfile/>
</apply>
</target>
```

`minify` 目标与本章中其他目标具有相同的基本格式，并产生类似的结果。构建目录中的所有文件都会被缩小，并放置到带有 `-min` 后缀的文件中。

Builder 具有一个 `uglifyjs` 任务，可简化 UglifyJS 的使用。每个命令行选项都可作为属性可用（不带前导 --），与其他缩小任务一样，`outputdir` 属性是必需的。示例如下：

```
<target name="minify">
    <uglifyjs outputdir="${build.dir}" no-mangle-functions="true">
        <fileset dir="${build.dir}" includes="*.js" />
    </uglifyjs>
</target>
```

`uglifyjs` 任务的工作方式与其他任务相同：`-min` 会自动添加到缩小后的文件名中，并且你可以指定任意数量的 `<fileset>` 元素。

## 压缩

JavaScript 文件的缩小是部署前的第一步。第二步是在传输过程中将文件压缩得尽可能小。本章中提到的缩小工具都不对 JavaScript 执行压缩（即使 YUI Compressor 也只执行缩小）。压缩通常发生在过程的后期，要么在运行时使用 Web 服务器上的 HTTP 压缩，要么在构建时进行。

### 运行时压缩

大多数 Web 服务器都能够对文件执行运行时压缩。在实践中，此类压缩通常仅针对基于文本的文件（如 JavaScript、HTML 和 CSS）进行。现代浏览器都支持 HTTP 压缩，并会在请求中发送一个 HTTP 头，指示支持的压缩类型。例如：

> Accept-Encoding: gzip, deflate

当服务器在请求中看到此 HTTP 头时，它知道浏览器能够解压使用 gzip 或 deflate 压缩的文件。当服务器发送响应时，它会设置一个指示所用压缩类型的头，例如：

> Content-Encoding: gzip

此头告诉浏览器，响应体已被 gzip 压缩，在使用前必须解压。

Apache 2 是最流行的 Web 服务器之一，它将 HTTP 压缩作为 mod_deflate 模块内置。该模块默认启用，并会自动压缩 JavaScript、HTML、CSS 和 XML 文件。如果你使用的是 Apache 2，那么无需进行任何进一步配置即可压缩 JavaScript 文件。

Nginx 是另一个流行的 Web 服务器，它也使用 gzip 内置了 HTTP 压缩。JavaScript、HTML、CSS 和 XML 文件的压缩也默认启用。如果你使用的是 Nginx，则无需进一步配置即可为 JavaScript 启用压缩。

![](img/b5952fb0eafff982c42c2013b569fa4e_175_0.png)

Internet Explorer 6 及更早版本在某些情况下存在 HTTP 压缩问题。如果需要，Apache 2 和 Nginx 允许你为这些浏览器关闭 HTTP 压缩。由于微软从 2012 年开始自动将所有人从 Internet Explorer 6 升级到 Internet Explorer 8，这不再应该是大问题。

### 构建时压缩

如果你希望在没有任何服务器干预的情况下自行分发压缩文件，可以选择在构建时压缩 JavaScript 文件。jQuery 构建了主 JavaScript 文件的 gzip 版本，并从 `http://jquery.com` 提供下载。由于 Ant 的 `<gzip>` 任务，gzip 是在构建时执行压缩的最简单方法。

`<gzip>` 任务仅适用于单个文件。你将 `src` 属性指定为要压缩的文件名，将 `destfile` 属性指定为输出文件。例如：

```xml
<gzip src="${build.dir}/build.js" destfile="${build.dir}/build.js.gz"/>
```

此任务对 build.js 文件进行 gzip 压缩，并将结果输出到 build.js.gz。如果你只需要对单个文件进行 gzip 压缩，当然可以这样使用 gzip。例如：

```xml
<target name="compress">
    <gzip src="${build.dir}/build.js" destfile="${build.dir}/build.js.gz"/>
</target>
```

在这种情况下，文件名应存储在属性中，以便日后轻松更改。

要在不显式设置文件名的情况下对多个文件进行 gzip 压缩，需要一点创造力。Ant 没有原生的遍历文件列表的方法。但是，可以在 Ant 内部使用 JavaScript 来提供此行为。

Ant 的 `<script>` 任务允许你使用多种语言编写脚本，JavaScript 只是其中一种。要指定使用的语言为 JavaScript，请将 `language` 属性设置为 "javascript"。之后，用 CDATA 分隔符括起来 `<script>` 元素的内容，如下所示：


添加 CDATA 分隔符可确保您无需担心脚本内字符的转义问题。

`<script>` 任务中的 JavaScript 在与 Rhino 默认环境类似的环境中执行。您可以访问 Java 对象，并通过使用 `importPackage()` 函数导入更多对象。还有一个 project 对象，它引用 build.xml 中表示的整个项目。您可以使用 `project.getProperty()` 读取属性，并使用 `project.createTask()` 创建新任务。将这些部分组合在一起，您可以创建一个 `compress` 目标，用于压缩 `build` 目录中的所有文件：

```
<target name="compress">
    <!-- store filenames in a property delimited by -->
    <pathconvert pathsep=";" property="compress.jsfiles">
        <fileset dir="${build.dir}" includes="*.js"/>
    </pathconvert>
</target>
```

```
<script language="javascript"><![CDATA[
importPackage(java.io);

<!-- get the property and convert to an array-->
var files = project.getProperty("compress.jsfiles").split(";"),
    gzip,
    i,
    len;

for (i=0, len=files.length; i < len; i++) {
    // create new gzip task
    gzip = project.createTask("gzip");
    gzip.setSrc(new File(files[i]));
    gzip.setDest(new File(files[i].replace(".js", ".js-gz")));
    gzip.perform();
}
]]></script>
```

`compress` 目标的第一部分将 <fileset> 转换为一个属性。属性 `compress.jsfiles` 被填充为一个字符串，其中文件名由分号分隔。在 <script> 任务中，第一行导入 java.io 包，以便 File 类可用。接下来，读取 `compress.jsfiles` 属性并用分号拆分，使 files 成为文件名数组。

之后，使用 for 循环遍历文件名。对于每个文件名，使用 `project.createTask("gzip")` 创建一个新的 <gzip> 任务。然后 gzip 变量包含表示该任务的 Java 对象。每个属性都有设置其值的方法和获取其值的方法，因此使用 `setSrc()` 设置 `src` 属性，使用 `setDestfile()` 设置 `destfile` 属性。两个属性都表示文件，因此有必要传递 File 的实例而不是文件名。通过在文件名上使用 JavaScript `replace()` 方法，将输出文件设置为具有 `.js.gz` 扩展名。最后一步是调用 `perform()`，它实际执行该任务。

此版本的 `compress` 目标不依赖于预先知道文件名，因此更适合一般用途。

有一个 Builder <gzipall> 任务，允许您压缩多个文件：

```
<target name="gzipall" compress="">
<gzipall>
    <fileset dir="${build.dir}" includes="**/*.min.js" />
</gzipall>
</target>
```

使用 <gzipall>，将创建一个 gzipped 文件，文件名后附加 `.gz`。

![](img/b5952fb0eafff982c42c2013b569fa4e_177_0.png)

如果您打算自己提供压缩文件，仍然需要配置 Web 服务器以发送 Content-Encoding: gzip 标头，以便浏览器可以正确使用该文件。

所有工程师都宁愿编写代码而不愿编写文档，这正是从代码自动生成文档的工具如此受欢迎的原因。这一趋势始于 Javadoc，该工具可为 Java 自动创建文档，并延续到 JavaScript 等其他语言。

有大量（且不断增长）的文档生成器可用于 JavaScript。有些是适用于任何语言的通用文档生成器；有些则是 JavaScript 特定的。与压缩工具一样，选择文档生成器更多是一种偏好问题。本章介绍了几种流行的选择；还有更多选择。有关完整的替代方案列表，请参见附录 B。

## JSDoc Toolkit

JSDoc Toolkit 可能是最常用的 JavaScript 文档生成器。作为 2011 年发布的原始 JSDoc 的演进版本，JSDoc Toolkit 被 Google 和 SpruntCore 使用，并常被认为开创了编写 JavaScript 特定文档生成器的趋势。它使用与 Javadoc 相同的基本语法，带有特殊的多行注释来指示文档信息。例如：

```
/**
 * @namespace The main application object.
 */
var MyApplication = {

/**
 * Adds two numbers together.
 * @param {int} num1 The first number.
 * @param {int} num2 The second number.
 * @returns {int} The sum of the two numbers.
 * @static
 */
add: function (num1, num2) {
    return num1 + num2;
}
}
```

在 JSDoc 中，任何没有可调用构造函数的对象都被视为命名空间。因此 MyApplication 是一个命名空间，并由 @namespace 标记及其描述指示。方法 MyApplication.add() 有两个参数，由 @param 指定，后跟预期数据类型、参数名和描述。该方法返回一个结果，因此 @return 标记指示预期数据类型并描述返回值。@static 标记表示该方法不需要实例化对象即可使用。

当 JSDoc Toolkit 处理 JavaScript 文件时，它既查看 JavaScript 代码，也查看文档注释，以创建基于 HTML 的文档。有关完整语法信息，请参见 http://code.google.com/p/jsdoc-toolkit/wiki/。

JSDoc Toolkit 几乎完全用 JavaScript 编写，并使用自定义 Rhino 启动器 JAR 文件 (`jsrun.jar`) 来执行：

```
java -jar jsrun.jar app/run.js [file] [-t=[templates]] -d=[directory] [options]
```

`app/run.js` 文件是 JSDoc 工具包的主可执行文件。您可以传入任意数量的 JavaScript 文件进行文档化。`-t` 标志指定要使用的模板（默认情况下，您可以使用随 JSDoc Toolkit 提供的模板），`-d` 指定输出目录。例如：

```
java -jar jsrun.jar app/run.js core/core.js -t=templates/jsdoc -d=/out
```

此命令使用 templates/jsdoc/ 中的模板为 core/core.js 创建文档，并将最终 HTML 文档输出到 `out` 目录。因为您需要多次使用 JSDoc Toolkit 目录（用于 `jsrun.jar`、`app/run.js` 和默认模板），因此最好将此信息保存在属性中，如下所示：

```
src.dir = /src
lib.dir = /lib
jsdoc.dir = ${lib.dir}/jsdoc-toolkit
jsdoc.jar = ${jsdoc.dir}/jsrun.jar
jsdoc.run = ${jsdoc.dir}/app/run.js
jsdoc.templates = ${jsdoc.dir}/templates
jsdoc.output = /docs
```

生成文档的目标如下：

```
<target name="document">
    <apply executable="java" failonerror="true" parallel="true">
        <fileset dir="${jsdoc.dir}" includes="**/*.js" />
        <arg line="-jar" />
        <arg path="${jsdoc.run}" />
        <arg path="${jsdoc.run}" />
        <arg line="-t=${jsdoc.templates}" />
        <arg line="-d=${jsdoc.output}" />
    </apply>
</target>
```

由于构建的文件已剥离所有注释，因此 `document` 目标在源文件上生成文档。与 `validate` 目标类似，`<apply>` 任务将 `parallel` 设置为 `"true"`，以便所有文件一次性传递到命令行。其余部分只是指定不同选项的 `<arg>` 元素。默认情况下，文档生成到顶级 `docs` 目录中，但您可能希望根据目录结构更改该位置。

JSDoc 的 Buildr 任务是 `<jsdoc>`，并具有必需的 `outputdir` 属性。还有一个可选的 `templates` 属性（如果您不想使用默认模板）。例如：

```
<target name="document">
    <jsdoc outputdir="${jsdoc.output}">
        <fileset dir="${src.dir}" includes="**/*.js" />
    </jsdoc>
</target>
```

此目标的功能与前一版本相同，但更清楚地说明了它在做什么。

## YUI Doc

YUI Doc 的原始版本是用 Python 编写的，并被 YUI 库使用了几年。最近，创建了一个新的 JavaScript 版本，它理解相同的语法。这是生成 [YUI 库官网](http://yuilibrary.com) 上文档的工具。语法与 JSDoc 非常相似，因为它基于 Javadoc 风格的注释。最大的区别是 YUI Doc 要求您在文档注释中命名属性和方法，而 JSDoc 可以通过查看 JavaScript 代码来推断名称。例如：

```
/**
 * The main application object.
 * @class MyApplication
 * @static
 */
var MyApplication = {

    /**
     * Adds two numbers together.
     * @param num1 {int} Num The first number.
     * @param num2 {int} Num2 The second number.
     * @returns {int} The sum of the two numbers.
     * @method add
     */
    add: function (num1, num2) {
        return num1 + num2;
    }
};




在 YUI Doc 术语中，MyApplication 是一个类，尽管它没有构造函数。类描述是第一行，而 @class MyApplication 将对象标识为类。由于没有构造函数，@static 标记表示 MyApplication 是一个对象，并且所有方法都以静态方式访问。MyApplication.add() 方法的语法与 JSDoc 非常相似，主要区别在于 @method 标记指示方法名称。

YUI Doc 使用 JavaScript 编写并在 Node.js 上运行。可以使用 npm 进行安装，方法如下：

```
sudo npm install -g yuidoc
```

YUI Doc 的命令行比 JSDoc 更简单：

```
yuidoc [options] [directory]+ -o [directory]
```

例如：

```
yuidoc ./src -o ./docs
```

此命令会递归遍历 src 目录并解析找到的所有 JavaScript 文件。生成的 HTML 文档将放在 docs 目录中。尽管 YUI Doc 有命令行选项，但要开始使用并非必需。YUI Doc 的属性很简单：

```
src.dir = ./src
lib.dir = ./lib
yuidoc = yuidoc
yuidoc.output = ./docs
```

你可能会好奇 yuidoc = yuidoc 有什么价值，因为这看起来是多余的。始终最好将应用程序路径作为属性保留，因为路径和文件名随时间推移往往会发生变化。尽管它们现在相同，但无法保证将来仍然如此。当事情发生变化时，你希望能够快速更改属性文件，而不是在 build.xml 中查找可执行文件的设置位置。

由于 YUI Doc 期望传入一个或多个目录而不是文件，因此当只有一个源目录时，目标变得非常简单：

```
<target name="document">
    <exec executable="yuidoc" failonerror="true">
        <arg path="${src.dir}"/>
        <arg line="-o "/>
        <arg path="${yuidoc.output}"/>
    </exec>
</target>
```

此目标使用 <exec> 而不是 <apply>，因为只传入了一个目录。<exec> 任务的功能与 <apply> 类似，只是它不需要 <srcfile> 元素。<arg> 元素构建完整的命令行。

Builder <yuidoc> 任务封装了此功能，并具有两个必需属性 inputdir 和 outputdir，分别用于指定 JavaScript 文件的位置以及生成文档的位置。例如：

```
<target name="document">
    <yuidoc inputdir="${src.dir}" outputdir="${yuidoc.output}"/>
</target>
```

<yuidoc> 任务假设你已经安装了 YUI Doc。

## 自动化测试

测试 JavaScript 长期以来一直是开发人员的痛点。你希望快速且轻松地测试 JavaScript，但需要测试的浏览器太多。最初的解决方案是在所有浏览器中进行手动测试，这意味着创建一个 HTML 文件并在各种浏览器中手动加载它以确保其正常工作。虽然功能可行，但这种方法对于实际使用来说太慢了。

下一波 JavaScript 测试侧重于通过模拟浏览器环境来进行命令行测试。曾多次尝试使用 Rhino 和虚假浏览器环境在命令行上进行 JavaScript 测试。一些公司甚至开发了可加载的浏览器配置文件，承诺实现跨浏览器测试。不幸的是，这些模拟的浏览器环境并未奏效。试图手动重建真正独特的环境会导致不一致：你的测试可能在“假 Firefox”中通过，但在实际浏览器中失败。

最近，已尝试使用实际浏览器进行测试。这种方法通常涉及使用 HTML 文件启动测试，然后让应用程序在不同浏览器中加载该文件。本章提到的许多工具仍在开发中，但它们都为集成基于浏览器的 JavaScript 测试提供了良好的起点。

## YUI Test Selenium 驱动程序

YUI Test 是 YUI 库的单元测试框架。YUI Test 的最新版本不仅仅是一个简单的测试库。除了移除对核心 YUI 库的依赖外，YUI Test 还支持一套实用工具来辅助 JavaScript 测试。这些工具之一称为 YUI Test Selenium 驱动程序，旨在与 Selenium 配合使用以实现轻松的浏览器测试。

Selenium 是一个能够启动浏览器并在其中运行命令的服务器。最初旨在供 QA 工程师编写功能测试时使用，Selenium 因其与浏览器交互的便捷性而成为 JavaScript 测试的热门选择。

### 设置 Selenium 服务器

YUI Test Selenium 驱动程序与 Selenium 服务器协作，在各种浏览器上运行 JavaScript 测试并返回结果。第一步是设置你的 Selenium 服务器（如果你还没有一个）。Selenium 使用 Java 编写，因此可以在任何安装了 Java 的地方运行。从 http://seleniumhq.org/download 下载最新的 Selenium 服务器。

要运行 Selenium 服务器，请进入包含下载文件的目录并运行：

```
java -jar selenium-server-standalone-x.y.z.jar
```

服务器需要花费几分钟进行设置，然后即可准备好接收命令。

### 设置 YUI Test Selenium 驱动程序

设置 YUI Test Selenium 驱动程序有三个步骤：

- 1. 下载 YUI Test 的最新版本。
- 2. 将 yuitest-selenium-driver.jar 放在你的依赖目录中。
- 3. 将 selenium-java-client-driver.jar 从 YUI Test lib 目录复制到 Java 运行时环境 (JRE) 的 lib/ext 目录中。

完成这些步骤后，现在可以使用 YUI Test Selenium 驱动程序运行测试了。

### 使用 YUI Test Selenium 驱动程序

YUI Test Selenium 驱动程序使用 HTML 文件进行测试。即使你的测试位于独立的 JavaScript 文件中，也必须将它们包含在一个 HTML 文件中，该文件在页面加载时自动运行测试。以下是示例测试页面：

```
<!DOCTYPE html>
<html>
<head>
<title>YUI Test</title>
<!-- include YUI Test Library -->
<script src="yuitest.js"></script>
<!-- include your test files -->
<script src="tests1.js"></script>
<script src="tests2.js"></script>
</head>
<body>
<script>
YUITest.TestRunner.run();
</script>
</body>
</html>
```

每个 JavaScript 测试文件都应通过 YUITest.TestRunner.add() 将其测试添加到 YUI Test。这样，测试在完全加载后即可自动运行。

假设此 HTML 文件位于 http://www.example.com/tests.html 的服务器上，你可以使用以下命令运行测试：

```
java -jar yuitest-selenium-driver.jar [options] [url]+
```

例如：

```
java -jar yuitest-selenium-driver.jar http://www.example.com/tests.html
```

此命令在 Firefox（Selenium 的默认浏览器）中运行给定文件，并假设 Selenium 服务器正在 localhost:4444（默认 Selenium 端口）上运行。你可以通过添加一些选项来更改 Selenium 的位置：

```
java -jar yuitest-selenium-driver.jar --host testing.example.com --port 9000 http://www.example.com/tests.html
```

此命令在 testing.example.com:9000 的 Selenium 服务器上使用 Firefox 运行给定文件。你也可以使用 Selenium ID 指定其他浏览器：

```
java -jar yuitest-selenium-driver.jar --browsers "*firefox,*iexplore" http://www.example.com/tests.html
```

此命令同时在 Firefox 和 Internet Explorer 中运行测试。-c-browsers 选项将这些选项直接传递给 Selenium，因此必须指定有效的 Selenium 浏览器。如果指定的 Selenium 服务器上没有给定的浏览器，将发生错误。

虽然可以在命令行上传递测试 URL，但大多数开发人员改用测试配置 XML 文件。XML 文件的格式如下：

```
<?xml version="1.0"?>
<yuitest>
    <tests base="http://www.example.com/tests/" timeout="10000">
        <url>test/core/url</url>
        <url timeout="30000">test/util/url</url>
        <url>test/view/ui/url</url>
    </tests>
</yuitest>
```

<tests> 元素用于为每个测试指定基路径和默认超时值。然后，每个 <url> 元素指定测试页面的相对路径。通过指定 -tests 选项，告诉 YUI Test Selenium 驱动程序使用 XML 文件而不是命令行：

```
java -jar yuitest-selenium-driver.jar --tests tests.xml
```

YUI Test Selenium 驱动程序随后会遍历每个测试，在每个指定的浏览器上运行它们，并返回所有结果。





有一个 `-erroronfail` 选项，表示当测试失败时 YUI Test Selenium Driver 应以非零退出码退出。最好指定此选项，以便在测试失败时构建会停止而不是继续。

### Ant 目标

创建 Ant 目标时，首先在属性文件中指定关键数据：

```
src.dir = ./src
lib.dir = /lib
tests.dir = /tests

yuitestselenium = ${lib.dir}/yuitest-selenium-driver.jar

yuitestselenium.host = testing.example.com
yuitestselenium.port = 4444
yuitestselenium.tests = ${lib.dir}/tests.xml
yuitestselenium.browsers = *firefox
```

Ant 目标使用 `<exec>` 任务来运行 YUI Test Selenium Driver 并传入相关信息：

```
<target name="test">
    <exec executable="java" failonerror="true">
        <arg line="-jar"/>
        <arg line="${yuitestselenium}"/>
        <arg line="-host ${yuitestselenium.host}"/>
        <arg line="-port ${yuitestselenium.port}"/>
        <arg line="-browsers ${yuitestselenium.browsers}"/>
        <arg line="-tests ${yuitestselenium.tests}"/>
        <arg line="-erroronfail"/>
    </exec>
</target>
```

如果 Selenium Server 未运行，或者测试超时，或者指定的浏览器不存在，测试目标将会失败。在运行测试之前，检查所有这些条件非常重要。

`<yuitest-selenium>` 任务封装了所有这些功能。`-erroronfail` 标志始终会被传入，其他选项则作为属性可用：

```
<target name="test">
    <yuitest-selenium host="${yuitestselenium.host}"
        port="${yuitestselenium.port}" browsers="${yuitestselenium.browsers}"
        tests="${yuitestselenium.tests}"/>
</target>
```

对于 `<yuitest-selenium>`，`tests` 属性是必需的；所有其他属性均为可选。

## Yeti

Yeti 是另一个专为与 YUI Test 配合使用而设计的工具。与 YUI Test Selenium Driver 不同，Yeti 是一个完全独立的解决方案，使用 JavaScript 编写并在 Node.js 上运行。Yeti 要求你有一个能自动执行测试的 HTML 文件，因此你可以使用与 YUI Test Selenium Driver 一起使用的相同 HTML 文件。

可以通过 npm 安装 Yeti：

```
sudo npm install -g yeti
```

运行 Yeti 只需在命令行中传入 HTML 文件即可：

```
yeti test.html
```

该命令默认在 Firefox 或 Safari 上运行所有测试（取决于平台），并将结果输出到命令行。如果本地正在运行 Yeti 服务器，则该命令还会在所有连接的浏览器上运行测试并报告所有结果。

由于 Yeti 非常简单，Ant 目标在属性文件中只需要很少的配置：

```
src.dir = ./src
lib.dir = ./lib
tests.dir = ./tests

yeti = yeti
```

Ant 目标本身也非常简单：

```
<target name="test">
	<apply executable="yeti" failonerror="true" parallel="true">
		<fileset dir="${tests.dir}" includes="**/*.html" />
		<srcfile/>
	</apply>
</target>
```

该目标使用 `<apply>` 任务将测试目录中找到的所有 HTML 文件传递给 Yeti。结果会输出到屏幕上，如果有错误，构建将会失败。

构建 `<yeti>` 任务使使用 Yeti 变得更加简单：

```
<target name="test">
	<yeti>
		<fileset dir="${tests.dir}" includes="**/*.html" />
	</yeti>
</target>
```

请记住，`<yeti>` 任务要求你在执行构建脚本的计算机上已经安装了 Yeti。

## PhantomJS

PhantomJS 是 WebKit 的无头版本，WebKit 是驱动 Safari 和 Chrome 的渲染引擎。因此，它的行为与这些浏览器非常相似（尽管不完全相同），并允许你在不实际打开浏览器的情况下进行真正的浏览器测试。PhantomJS 自带脚本，可用于在两个不同的 JavaScript 测试框架 Jasmine 和 QUnit 中运行测试。

PhantomJS 不仅仅是一个浏览器——它也是该浏览器的脚本环境。运行 Jasmine 和 QUnit 的脚本是随 PhantomJS 附带的一组脚本的一部分。这两个脚本都要求你使用所用框架的适当 HTML 页面模板。

### 安装与用法

如果你使用 Ubuntu，可以使用 apt-get 进行安装：

```
$ sudo add-apt-repository ppa:jerome-etienne/neop
$ sudo apt-get update
$ sudo apt-get install phantomjs
```

如果你在 Mac OS X 上使用 Homebrew，也可以通过以下命令安装 PhantomJS：

```
brew install phantomjs
```

对于其他平台，从 http://code.google.com/p/phantomjs/downloads/list 下载适用于你平台的最新可执行文件。将整个 PhantomJS 目录放在易于访问的位置（你的依赖目录或其他位置）。运行 Jasmine 和 QUnit 测试的脚本位于 examples 目录中。

![](img/b5952fb0eafff982c42c2013b569fa4e_189_0.png)

如果你是使用 Homebrew 或 apt-get 安装的，则需要从 PhantomJS 仓库下载运行 Jasmine 和 QUnit 测试所需的文件，因为默认情况下这些文件未包含在内。

PhantomJS 在命令行中以以下格式运行 Jasmine 和 QUnit 测试：

```
phantomjs [driver] [HTML file]
```

例如，要运行 QUnit：

```
phantomjs examples/run-qunit.js tests.html
```

要运行 Jasmine：

```
phantomjs examples/run-jasmine.js tests.html
```

结果会输出到命令行。

### Ant 目标

与 Yeti 类似，PhantomJS 的 Ant 目标也非常简单。只需跟踪几个属性：

```
src.dir = ./src
lib.dir = ./lib
tests.dir = ./tests

phantomjs = phantomjs
phantomjs.driver = ${lib.dir}/phantomjs/examples/run-qunit.js
phantomjs.tests = tests.html
```

由于 PhantomJS 测试运行器一次只支持传入一个文件，Ant 目标使用 `<exec>` 而不是 `<apply>`：

```
<target name="test">
    <exec executable="phantomjs" failonerror="true">
        <arg path="${phantomjs.driver}"/>
        <arg path="${tests.dir}/${phantomjs.tests}"/>
    </exec>
</target>
```

测试目标只是将两个路径传递给可执行文件，如果出错则会失败。

构建 `<phantomjs>` 任务允许你使用略有不同的语法执行相同的操作：

```
<target name="test">
    <phantomjs driver="${phantomjs.driver}">
        <fileset dir="${tests.dir}" includes="*.html" />
    </phantomjs>
</target>
```

`driver` 属性是必需的，用于指定测试所使用的 PhantomJS 驱动程序。`<phantomjs>` 任务期望存在一个或多个 `<fileset>` 元素来指定要运行的测试。否则，其行为与前面的测试目标相同。

## JsTestDriver

JsTestDriver 是由 Google 工程师编写的命令行实用程序。与 Selenium 和 Yeti 类似，JsTestDriver 与已安装的浏览器配合使用来运行测试。JsTestDriver 还拥有自己的 JavaScript 测试框架，因此默认情况下你必须使用该库编写测试。有一个 QUnit 适配器可用于在 JsTestDriver 中执行基于 QUnit 的测试，如果你愿意，也可以编写自己的适配器。

### 安装与用法

JsTestDriver 使用 Java 编写，因此你必须先下载最新的 JAR 文件并将其放入依赖目录。JsTestDriver 最常见的模式是在开发机器上手动将浏览器连接到 JsTestDriver 服务器来运行。配置信息（包括要作为测试执行的文件）包含在一个如下所示的 YAML 文件中：

```
server: http://localhost:4224

load:
- tests/*.js
```

第一行指示应设置 JsTestDriver 服务器的位置，load 部分指示要加载哪些 JavaScript 文件进行测试。

对于构建系统，JsTestDriver 提供了一个命令，可在收集测试结果的同时自动启动和停止浏览器。格式如下：

```
java -jar JsTestDriver.jar --port [port] --browser [browsers] --config [file]
--tests all --testOutput [directory]
```

例如：

```
java -jar JsTestDriver.jar --port 4224 --browser firefox,iexplore
--config conf/conf.yml --tests all --testOutput /results
```

该命令在 Firefox 和 Internet Explorer 上运行 conf/conf.yml 中指定的所有测试，并将结果输出到 results。`--browsers` 选项要求提供浏览器可执行文件的路径，因此此示例假设 `firefox` 和 `iexplore` 都可以在不使用完整路径的情况下直接执行。

### Ant 目标

为 JsTestDriver 创建目标需要跟踪几个关键信息：

```
src.dir = ./src
lib.dir = ./lib
tests.dir = ./tests

jstestdriver = ${lib.dir}/JsTestDriver.jar
jstestdriver.port = 4224
jstestdriver.browser = firefox,iexplore
jstestdriver.config = conf/conf.yml
jstestdriver.output = /results
```

JsTestDriver 的 Ant 目标与 YUI Test Selenium Driver 的目标非常相似：

```
<target name="test">
<exec executable="java" failonerror="true">
<arg line="-jar"/>
<arg path="${jstestdriver}"/>
</exec>
</target>
```





```xml
<arg line="-port ${jstestdriver.port}"/>
<arg line="-browser ${jstestdriver.browser}"/>
<arg line="-conf"/>
<arg path="${jstestdriver.config}"/>
<arg line="-tests all"/>
<arg line="-testOutput"/>
<arg path="${jstestdriver.output}"/>
</exec>
</target>
```

按当前配置，此 Ant 目标将在 Firefox 和 Internet Explorer 上运行配置文件中指定的所有测试。

构建器 <jstestdriver> 任务使使用 JsTestDriver 更加简单。有两个必需属性：outputdir 用于结果位置，config 用于配置文件位置。所有其他命令行选项也作为属性存在。以下示例与上一个示例目标等效：

```xml
<target name="test">
    <jstestdriver config="${jstestdriver.config}"
        outputdir="${jstestdriver.output}"
        tests="all" port="${jstestdriver.port}"
        browser="${jstestdriver.browser}"/>
</target>
```

## 把各部分组合在一起

前面关于构建系统的章节专注于创建构建系统的小片段，创建一个可以稍后轻松组合的实用程序库。本章专注于将系统组装成针对 JavaScript 的端到端解决方案。对于最终系统，您可能具有更复杂的功能，并可能选择使用诸如 Buildr 之类的捆绑任务集，但所有构建系统仍然有一些常见的功能片段。

### 缺失的部分

在组装构建系统之前，还有几个缺失的小步骤。第一步是创建 _build_ 目录。由于该目录是临时的（且不会被检入），构建系统负责创建它。`<mkdir>` Ant 任务可以轻松处理此问题：

```xml
<target name="init">
    <mkdir dir="${build.dir}"/>
</target>
```

init 目标只做一件事：创建一个位置来存放文件，以便所有构建的文件都有目录可放。其他任务（例如 `concat`）可能会在目录不存在时创建此目录。但是，最好明确说明构建过程的每个步骤，以确保任务或目标的重新排序不会导致错误。

第二个缺失的部分是清理 _build_ 目录。在构建之间，您希望删除所有文件并从头开始。最快的方法是使用 `<delete>` 任务直接删除 _build_ 目录：

```xml
<target name="clean">
    <delete dir="${build.dir}"/>
</target>
```

clean 目标会删除 _build_ 目录，因此您可以确定获得最新文件。

## 规划构建

要以正确的顺序组装构建系统的各个部分，有助于考虑您的开发流程以及需要的不同构建类型。项目只有一种构建类型的情况非常罕见，通常至少有三种：

### 开发构建

开发构建由开发人员在工作时运行。此构建应尽可能快，以免中断开发人员的工作效率。一般来说，您希望防止意外错误，并使代码处于良好的测试状态，以便开发人员可以将其加载到浏览器中进行实际测试。此构建应不超过 15 秒，因此您需要仔细选择要执行的操作。如果您正在开发 Web 应用程序，可能希望有一个独立的 JavaScript 开发构建，可以独立于整个 Web 应用程序构建运行。这也是典型的默认构建。

### 集成构建

一种按固定计划运行的自动化构建。这些构建有时会针对每次提交运行，但在大型项目中，它们通常每隔几分钟运行一次。集成构建负责发现整个系统中的问题。由于它是自动化的，此构建完成所需时间可能更长，但必须尽可能彻底。在某些情况下，集成构建是在将更改推送到生产环境之前的最后一道防线。

### 发布构建

一种仅在推送到生产环境之前按需运行的构建。此构建的工作主要是将代码放入最终形式以便部署。理论上，如果集成构建完成了它的工作，那么发布构建就不应该有错误。但实际上并非总是如此。发布构建可能负责一些在部署前也可能导致错误的其他任务。

当然，根据您的开发流程，您的项目可能有更多构建类型。

您的 build.xml 应始终如下所示：

```xml
<project name="yourapp" default="build.dev">
  <!-- import properties -->
  <loadproperties srcfile="yourapp.properties" />

  <!--- define or import utility targets here -->

  <!--- initialization and cleanup -->
  <target name="init">
    <mkdir dir="${build.dir}"/>
  </target>
  <target name="clean">
    <delete dir="${build.dir}"/>
  </target>

  <!-- main builds -->
  <target name="build.dev">
  </target>

  <target name="build.int">
  </target>

  <target name="build.release">
  </target>

</project>
```

请务必先导入属性文件，以获取目标所需的所有数据。然后，包含或导入实用程序目标，例如前面构建系统章节中创建的目标。有时，将实用程序目标保存在一个或多个单独的 XML 文件中很有帮助，但最终由您决定。之后，`init` 和 `clean` 目标完成了实用程序目标。最后一部分包含每种构建类型的目标。

## 开发构建

开发构建非常重要，因为它影响每位开发人员的工作流程。一般来说，开发构建的目标是尽快将代码放入开发环境，同时仍执行一些基本检查。大多数开发构建只做两件事：验证代码，然后连接文件。由于开发人员需要完整的源代码进行调试，此时无需压缩代码。以下是 `build.dev` 目标的样子：

```xml
<project name="yourapp" default="build.dev">

    <!-- omitted for clarity -->

    <!-- main builds -->
    <target name="build.dev" depends="clean,init,validate,concatenate">
    </target>

</project>
```

所有主要构建目标都应该这么简单，因为它们只是按特定顺序将其他目标连接在一起。`build.dev` 目标指定它依赖于 `clean`、`init`、`validate` 和 `concatenate` 目标才能工作。因此，运行 `ant build.dev` 将运行这四个目标且不做其他任何事。如前所述，您应始终确保从新构建的文件开始，因此请务必先删除旧文件。由于 `concatenate` 目标还将构建的文件放入正确的目录，`build.dev` 目标即告完成，并应使所有代码准备就绪可供使用。

这是可选的，但您可能希望在开发构建中包含测试，或者让开发人员自行单独运行 ant test。请记住，测试需要更多时间，因为需要设置和拆除浏览器实例。

![](img/b5952fb0eafff982c42c2013b569fa4e_197_0.png)

## 集成构建

集成构建作为持续集成（CI）系统的一部分自动运行，因此有更多步骤需要完成。由于此构建是防止错误的主要防线，应尽可能包含更多验证和测试。至少，它应该执行开发构建的所有操作，外加单元测试。这也是放置文档生成的好位置，以便其他开发人员可以查看代码中所做的更改。以下是一个示例：

```xml
<project name="myapp" default="build.dev">
<!-- omitted for clarity -->
<!-- main builds -->
<target name="build.int" depends="build.dev,minify,test,document">
</target>
</project>
```

build.int 目标首先运行 build.dev 以完成代码的验证和连接。接下来，代码被压缩，然后进行测试，最后生成文档。如果此构建失败，应促使 CI 系统适当报告问题。有些系统会发送电子邮件，其他系统会对稳定性仪表板进行可视化更改。无论如何，集成构建失败都是需要尽快处理的问题，以免阻塞其他开发人员。

![](img/b5952fb0eafff982c42c2013b569fa4e_197_1.png)

您可能希望将文档生成放在其自己的自动化构建中。原因是文档生成失败不一定意味着代码有问题。可能是文档生成器出于某些原因损坏了。再次强调，这很大程度上取决于您的开发流程，以及您认为什么足够重要，需要在继续之前停下来修复。

## 发布构建

发布构建是开发过程的终点线。正是此构建确保代码适合生产环境。当代码到达发布构建时，它应该已经过自动和手动验证和测试，因此大部分已经准备就绪。在某些情况下，发布构建只需要烘录文件，插入版权、版本号或其他相关元数据。以下是一个示例：



```
<project name="yourapp" default="build.dev">
<!-- omitted for clarity -->
<!-- main builds -->
<target name="build.release" depends="build.int,bake">
</target>
</project>
```

**build.release** 目标仅运行集成构建，然后对文件进行烘焙。你可能还希望发布构建能够处理将文件部署到服务器。在 JavaScript 的情况下，这通常作为更大的 Web 应用程序或项目部署构建过程的一部分来完成，而不是作为发布构建的一部分。不过，你完全可以包含一个任务来上传文件到服务器或执行其他分发任务。

![](img/b5952fb0eafff982c42c2013b569fa4e_198_0.png)

发布构建的另一个选择是，直接获取集成构建的输出并在部署前对其进行烘焙。这样做可以节省时间，并且（假设集成构建中没有错误）确保你部署的正是经过测试的完全相同的代码。再次强调，此选择非常依赖于具体项目，因此请务必与你的团队讨论。

## 使用 CI 系统

仅使用构建系统是创建可维护项目的一个良好第一步。下一步是将你的构建系统集成到 CI 系统中。CI 系统会根据某些操作或定期间隔自动运行构建。例如，你可能每小时运行一次构建，以将所有最新签入的文件部署到集成环境。如果失败，它可能会向开发人员发送电子邮件，要求他们修复任何问题。拥有 CI 系统是任何优秀软件项目的重要组成部分。幸运的是，有一些优秀的免费 CI 资源。

## Jenkins

Jenkins 是最广泛使用的 CI 系统之一。它是一个基于 Java 的 Web 应用程序，旨在管理多个构建。它默认与多个源代码控制仓库集成，并可以通过广泛的插件库支持几乎任何其他仓库。Jenkins 原生支持 Ant 以及 shell 脚本，这意味着你可以在 Jenkins 中重用任何现有的构建脚本。

设置 Jenkins 非常简单；只需下载最新的 WAR 文件并启动它：

```
java -jar jenkins.war
```

Jenkins 会启动一个可通过 http://localhost:8080/ 访问的 Web 服务器。在 Web 浏览器中导航到该位置，你就可以开始创建构建作业了。

作业是一组要执行的构建步骤。单击“新作业”链接来创建你的第一个作业。下一页会要求你选择要创建的作业类型。如果你只是将 Ant 用作构建系统，则选择“构建自由风格软件项目”。创建新作业后，你将被带到配置页面。

配置页面上有一些基本选项，但真正有趣的部分从页面下方开始，即“构建触发器”部分。这是你决定构建运行频率的地方。它可以在另一个构建完成后触发，按定时计划触发，或基于源代码控制的签入触发。对于主要的集成构建，你可能希望基于签入来触发构建，因此最后一个选项效果很好。“轮询 SCM”意味着 Jenkins 将轮询你的源代码控制系统（如前一部分中指定）。轮询格式与在 Linux 系统上设置 cron 作业的格式相同，因此 @hourly 适用于每小时检查一次源代码控制（参见图 20-1）。

![](img/b5952fb0eafff982c42c2013b569fa4e_199_0.png)

图 20-1. Jenkins 构建触发器

接下来，你设置作业以执行一个或多个 Ant 目标。为此，单击“添加构建步骤”按钮以显示选项下拉菜单。选择“调用 Ant”。页面上会出现一个新的构建步骤，要求你指定要执行的 Ant 目标（参见图 20-2）。

如果你将 Jenkins 与源代码控制一起使用，它会自动在根目录中找到 build.xml 文件，因此你只需指定 Ant 目标名称。例如，如果你设置集成构建，则在文本框中输入 build.int，如图 20-3 所示。

如果你在项目根目录中没有使用 build.xml 文件，或者没有将 Jenkins 与源代码控制一起使用，则单击“高级”按钮，你可以手动指定 build.xml 文件的路径。

![](img/b5952fb0eafff982c42c2013b569fa4e_200_0.png)

![](img/b5952fb0eafff982c42c2013b569fa4e_200_1.png)

之后，你可以指定在构建失败时发送电子邮件。Jenkins 允许你指定应始终用于此通知的电子邮件地址，以及向破坏构建的提交者发送电子邮件（使用源代码控制检索电子邮件地址）。构建未成功时始终发送电子邮件是个好主意（参见图 20-4）。

设置完电子邮件通知后，单击页面底部的“保存”以保存构建作业。你的构建作业现在将每小时执行一次；不过，你可以随时通过进入 Jenkins 并单击“立即构建”链接手动运行构建。

这只是对 Jenkins 和持续集成强大功能的简要介绍。使用 Jenkins 你可以做很多很多事情，例如跟踪单元测试结果、发布构建日志、设置依赖构建等。Jenkins 网站是了解各种可用选项的绝佳资源。

![](img/b5952fb0eafff982c42c2013b569fa4e_201_0.png)

图 20-4. 配置电子邮件通知

## 其他 CI 系统

CI 是一个热门的研究领域，因此不断有新解决方案涌现。以下是一些你可能想考虑的其他免费 CI 系统：

- **Continuum** 一个 Apache 项目，用于 CI，旨在与 Ant 和 Maven 配合使用。可在 http://continuum.apache.org 获取。
- **BuildBot** 一个面向工程师的基于 Python 的构建系统。可在 http://trac.buildbot.net 获取。
- **Cruise Control** 另一个基于 Java 的构建系统，作为 Web 应用程序运行。Ruby 和 .NET 移植版本也存在。可在 http://cruisecontrol.sourceforge.net 获取。
- **Gradle** 在 Ant 和 Maven 之上使用基于 Groovy 的语言进行 CI。对于非程序员来说稍微有点难使用。可在 http://www.gradle.org 获取。

# JavaScript 代码风格指南

编程语言风格指南对于软件的长期可维护性很重要。本指南基于 Java 编程语言代码约定和 Douglas Crockford 的 JavaScript 编程语言代码约定。由于我的个人经验和偏好，已做出一些修改。

### 缩进

每个缩进级别由四个空格组成。不要使用制表符。

```
// Good
if (true) {
    doSomething();
}
```

### 行长度

每行不应超过 80 个字符。如果一行超过 80 个字符，则应在运算符（逗号、加号等）之后换行。下一行应缩进两级（八个字符）。

```
// Good
doSomething(argument1, argument2, argument3, argument4,
    argument5);

// Bad: 以下行仅缩进四个空格
doSomething(argument1, argument2, argument3, argument4,
argument5);

// Bad: 在运算符之前换行
doSomething(argument1, argument2, argument3, argument4
    , argument5);
```

## 原始字面量

字符串应始终使用双引号（绝不使用单引号），并且应始终出现在单行上。绝不要使用斜杠在字符串中创建新行。

```
// Good
var name = "Nicholas";

// Bad: 单引号
var name = 'Nicholas';

// Bad: 换行到第二行
var longString = "Here's the story, of a man \
named Brady.";
```

数字应写为十进制整数、e-记法整数、十六进制整数，或小数点前后至少各有一位数字的浮点小数。绝不要使用八进制字面量。

```
// Good
var count = 10;

// Good
var price = 10.0;
var price = 10.00;

// Good
var num = 0xA2;

// Good
var num = 1e23;

// Bad: 悬空小数点
var price = 10.;

// Bad: 前导小数点
var price = .1;

// Bad: 八进制（基数 8）已弃用
var num = 010;
```

特殊值 null 应仅在以下情况下使用：

- 用于初始化以后可能会被赋予对象值的变量
- 用于与可能或可能没有对象值的已初始化变量进行比较
- 用于传递给期望对象的函数
- 用于从期望对象的函数返回

示例：

```
// Good
var person = null;

// Good
```



```
function getPerson() {
    if (condition) {
        return new Person("Nicholas");
    } else {
        return null;
    }
}
```

```
// Good
var person = getPerson();
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing against uninitialized variable
var person;
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing to see if an argument was passed
function doSomething(arg1, arg2, arg3, arg4) {
    if (arg1 !== null) {
        doSomethingElse();
    }
}
```

永远不要使用特殊值 undefined。要查看变量是否已定义，请使用 typeof 运算符：

```
// Good
if (typeof variable == "undefined") {
    // do something
}
```

```
// Bad: Using undefined literal
if (variable == undefined) {
    // do something
}
```

## 运算符间距

具有两个操作数的运算符前后必须各有一个空格，以使表达式清晰。运算符包括赋值运算符和逻辑运算符。

```
// Good
var found = (values[i] == item);
```

```
// Good
if (found && (count > 10)) {
    doSomething();
}
```

```
// Good
for (i = 0; i < count; i++) {
    process(i);
}
// Bad: Missing spaces
var found = (values[i]===item);
// Bad: Missing spaces
if (found&&(count>10)) {
    doSomething();
}
// Bad: Missing spaces
for (i=0; i<count; i++) {
    process(i);
}
```

## 括号间距

使用括号时，左括号后或右括号前不应有空格。

```
// Good
var found = (values[i] === item);

// Good
if (found && (count > 10)) {
    doSomething();
}

// Good
for (i = 0; i < count; i++) {
    process(i);
}

// Bad: Extra space after opening paren
var found = ( values[i] === item);

// Bad: Extra space before closing paren
if (found && (count > 10) ) {
    doSomething();
}

// Bad: Extra space around argument
for (i = 0; i < count; i++) {
    process( i );
}
```

## 对象字面量

对象字面量应采用以下格式：

- 左大括号应与包含语句位于同一行。
- 每个属性-值对应缩进一级，第一个属性应出现在左大括号之后的下一行。
- 每个属性-值对应应有未加引号的属性名，后跟冒号（冒号前无空格），后跟值。
- 如果值是函数，它应在属性名下换行，并且函数前后应各有一个空行。
- 可以插入其他空行以对相关属性进行分组或以其他方式提高可读性。
- 右大括号应单独占一行。

## 示例：

```
// Good
var object = {
    key1: value1,
    key2: value2,
    func: function() {
        // do something
    },
    key3: value3
};
```

```
// Bad: Improper indentation
var object = {
    key1: value1,
    key2: value2
};
```

```
// Bad: Missing blank lines around function
var object = {
    key1: value1,
    key2: value2,
    func: function() {
        // do something
    },
    key3: value3
};
```

当对象字面量作为参数传递给函数时，左大括号应与值为变量时的情况相同（位于同一行）。之前列出的所有其他格式规则仍然适用。

```
// Good
doSomething({
    key1: value1,
    key2: value2
});
// Bad: All on one line
doSomething({ key1: value1, key2: value2 });
```

## 注释

应频繁使用注释来帮助他人理解代码。在以下情况使用注释：

- 代码难以理解。
- 代码可能被误认为是错误。
- 必需但不明显的浏览器特定代码。
- 对象、方法或属性需要生成文档（使用适当的文档注释）。

## 单行注释

单行注释应用于记录一行代码或一组相关代码行。单行注释可用于三种方式：

- 单独一行，描述其下方的代码
- 行末，描述其前面的代码
- 多行，用于注释掉代码段

当位于单独一行时，单行注释应与其描述的代码处于相同的缩进级别，并应前面有一个空行。切勿在连续行上使用多个单行注释；应改用多行注释。

```
// Good
if (condition){
    // if you made it here, then all security checks passed
    allowed();
}
```

```
// Bad: No empty line preceding comment
if (condition){
    // if you made it here, then all security checks passed
    allowed();
}
```

```
// Bad: Wrong indentation
if (condition){
    // if you made it here, then all security checks passed
    allowed();
}
```

```
// Bad: this should be a multiline comment
// What you want to do is determine if the condition is true
// and only then allow the user in. The condition is calculated
// using several different functions and may change during the
// lifetime of the session.
if (condition) {
    // if you made it here, then all security checks passed
    allowed();
}
```

对于行末的单行注释，确保代码结束与注释开始之间至少有一个缩进级别：

```
// Good
var result = something + somethingElse; // somethingElse will never be null

// Bad: Not enough space between code and comment
var result = something + somethingElse;// somethingElse will never be null
```

只有在连续行上注释掉大段代码时，才允许有多个单行注释。多行注释不应为此目的使用：

```
// Good
// if (condition){
//     doSomething();
//     thenDoSomethingElse();
// }
```

## 多行注释

多行注释应用于记录需要更多解释的代码。每个多行注释应至少有三行：

- 第一行仅包含 `/*` 注释开始符。此行不允许有其他文本。
- 下一行或多行有一个与第一行中的 `*` 对齐的 `*`。这些行允许有文本。
- 最后一行有与前面行对齐的 `*/` 注释结束符。此行不允许有其他文本。

多行注释的第一行应与其描述的代码处于相同的缩进级别。每个后续行应有相同的缩进加一个空格（以正确对齐 `*` 字符）。每个多行注释前应有一个空行。

```
// Good
if (condition){
/*
 * if you made it here,
 * then all security checks passed
 * allowed*/;
}
```

```
// Bad: No empty line preceding comment
if (condition){
/*
 * if you made it here,
 * then all security checks passed
 * allowed*/;
}
```

```
// Bad: Missing a space after asterisk
if (condition){
/*
 *if you made it here,
 *then all security checks passed
 * allowed*/;
}
```

```
// Bad: Wrong indentation
if (condition){
/*
 * if you made it here,
 * then all security checks passed
 * allowed*/;
}
```

```
// Bad: Don't use multi-line comments for trailing comments
var result = something + somethingElse; /*somethingElse will never be null*/
```

## 注释标注

注释可用于用其他信息标注代码片段。这些标注采用单个单词后跟冒号的形式。可接受的标注有：

- TODO
  表示代码尚未完成。应包含有关下一步骤的信息。

## HACK

表示代码正在使用捷径。应包含使用该捷径的原因信息。这也可能表明最好想出更好的方法来解决问题。

## XXX

表示代码有问题，应尽快修复。

## FIXME

表示代码有问题，应尽快修复。比 XXX 重要性低。

## REVIEW

表示代码需要审查以进行潜在更改。

这些标注可与单行注释或多行注释一起使用，并应遵循与常规注释类型相同的格式规则。

## 示例：

```
// Good
// TODO: I'd like to find a way to make this faster
doSomething();
```

```
// Good
/*
 * HACK: Have to do this for IE. I plan on revisiting in
 * the future when I have more time. This probably should
 * get replaced before v1.2.
 */
if (document.all) {
    doSomething();
}
```

```
// Good
// REVIEW: Is there a better way to do this?
if (document.all) {
    doSomething();
}
```

```
// Bad: Annotation spacing is incorrect
// TODO : I'd like to find a way to make this faster
doSomething();
```

```
// Bad: Comment should be at the same indentation as code
// REVIEW: Is there a better way to do this?
if (document.all) {
    doSomething();
}
```





## Variable Declarations

所有变量在使用前都应声明。变量声明应在函数开头使用单个 var 语句进行，每行一个变量。第一行之后的所有行应缩进一级，以便变量名对齐。变量在声明时应初始化（如果适用），且等号应保持一致的缩进级别。已初始化的变量应排在前面，未初始化的变量排在后面。

```
// Good
var
    count = 10,
    name = "Nicholas",
    found = false,
    empty;
```

```
// Bad: Improper initialization alignment
var count = 10,
    name = "Nicholas",
    found = false,
    empty;
```

```
// Bad: Incorrect indentation
var count = 10,
    name = "Nicholas",
    found = false,
    empty;
```

```
// Bad: Multiple declarations on one line
var count = 10, name = "Nicholas",
    found = false, empty;
```

```
// Bad: Uninitialized variables first
var
    count = 10,
    name = "Nicholas",
    found = false;
    empty;
```

```
// Bad: Multiple var statements
var count = 10,
    name = "Nicholas";
var found = false,
    empty;
```

始终声明变量。不应使用隐式全局变量。

## Function Declarations

函数应在使用前声明。当函数不是方法（即未附加到对象上）时，应使用函数声明格式定义（而不是函数表达式格式或使用 Function 构造函数）。函数名与左括号之间不应有空格。右括号与左花括号之间应有一个空格。左花括号应与 function 关键字在同一行。左括号后不应有空格，右括号前不应有空格。命名参数在逗号后应有一个空格，但逗号前不应有空格。函数体应缩进一级。

```
// Good
function doSomething(arg1, arg2) {
    return arg1 + arg2;
}
```

```
// Bad: Improper spacing of first line
function doSomething(arg1, arg2){
    return arg1 + arg2;
}
```

```
// Bad: Function expression
var doSomething = function(arg1, arg2) {
    return arg1 + arg2;
};
```

```
// Bad: Left brace on wrong line
function doSomething(arg1, arg2)
{
    return arg1 + arg2;
}
```

```
// Bad: Using Function constructor
var doSomething = new Function("arg1", "arg2", "return arg1 + arg2");
```

在其他函数内部声明的函数应紧跟在 var 语句之后。

```
// Good
function outer() {
    var count = 10,
        name = "Nicholas",
        found = false;

    function inner() {
        // code
    }

    // code that uses inner()
}
```

```
// Bad: Inner function declared before variables
function outer() {
    function inner() {
        // code
    }
}
```

```
}
var count = 10,
    name = "Nicholas",
    found = false,
    empty;
// code that uses inner()
}
```

匿名函数可用于对象方法的赋值或作为其他函数的参数。function 关键字与左括号之间不应有空格。

```
// Good
object.method = function() {
    // code
};

// Bad: Incorrect spacing
object.method = function () {
    // code
};
```

立即调用的函数应将整个函数调用用括号括起来。

```
// Good
var value = (function() {
    // function body
    return {
        message: "Hi"
    };
})();

// Bad: No parentheses around function call
var value = function() {
    // function body
    return {
        message: "Hi"
    };
}();

// Bad: Improper parentheses placement
var value = (function() {
    // function body
    return {
        message: "Hi"
    };
});
```

## Naming

应注意正确命名变量和函数。名称应仅限于字母数字字符，在某些情况下还可以使用下划线字符。任何名称中都不要使用美元符号 ($) 或反斜杠 (\\) 字符。

变量名应采用驼峰格式，首字母小写，每个后续单词的首字母大写。变量名的第一个单词应为名词（而非动词），以避免与函数混淆。变量名中不要使用下划线。

```
// Good
var accountNumber = "8401-1";

// Bad: Begins with uppercase letter
var AccountNumber = "8401-1";

// Bad: Begins with verb
var getAccountNumber = "8401-1";

// Bad: Uses underscore
var account_number = "8401-1";
```

函数名也应采用驼峰格式。函数名的第一个单词应为动词（而非名词），以避免与变量混淆。函数名中不要使用下划线。

```
// Good
function doSomething() {
  // code
}

// Bad: Begins with uppercase letter
function DoSomething() {
  // code
}

// Bad: Begins with noun
function car() {
  // code
}

// Bad: Uses underscores
function do_something() {
  // code
}
```

构造函数（即与 new 运算符一起用于创建新对象的函数）应采用驼峰格式，但必须以大写字母开头。构造函数名应以非动词开头，因为 new 是创建对象实例的动作。

```
// Good
function MyObject() {
}
// code

// Bad: Begins with lowercase letter
function myobject() {
}
// code

// Bad: Uses underscores
function My_Object() {
}
// code

// Bad: Begins with verb
function getMyObject() {
}
// code
```

充当常量（值不会更改）的变量应使用全大写字母格式化，单词之间用单个下划线分隔。

```
// Good
var TOTAL_COUNT = 10;

// Bad: Camel case
var totalCount = 10;

// Bad: Mixed case
var total_COUNT = 10;
```

对象属性遵循与变量相同的命名约定。对象方法遵循与函数相同的命名约定。如果属性或方法旨在私有，则应以下划线字符开头。

```
// Good
var object = {
  _count: 10,

  _getCount: function () {
    return this._count;
  }
};
```

## Strict Mode

严格模式应仅在函数内部使用，绝不要在全局使用。

```
// Bad: Global strict mode
'use strict';

function doSomething() {
}
// code
```

```
// Good
function doSomething() {
 "use strict";
 // code
}
```

如果要让严格模式应用于多个函数而无需多次编写 "use strict"，请使用立即调用函数：

```
// Good
(function() {
 "use strict";
 function doSomething() {
 // code
 }
 function doSomethingElse() {
 // code
 }
}());
```

## Assignments

为变量赋值时，对包含比较的右侧表达式使用括号。

```
// Good
var flag = (i < count);
// Bad: Missing parentheses
var flag = i < count;
```

## Equality Operators

使用 === 和 !== 而不是 == 和 !=，以避免类型强制转换错误。

```
// Good
var same = (a === b);
// Bad: Using ==
var same = (a == b);
```

## Ternary Operator

三元运算符应仅用于条件赋值，绝不要用作 if 语句的快捷方式。

```
// Good
var value = condition ? value1 : value2;

// Bad: no assignment, should be an if statement
condition ? doSomething() : doSomethingElse();
```

## Statements

### Simple Statements

每行最多包含一条语句。所有简单语句都应以分号 (;) 结尾。

```
// Good
count++;
a = b;
```

```
// Bad: Multiple statements on one line
count++; a = b;
```

### return Statement

带有值的 return 语句不应使用括号，除非括号能以某种方式使返回值更明显。示例：

```
return;

return collection.size();

return (size > 0 ? size : defaultSize);
```

### Compound Statements

复合语句是用花括号括起来的语句列表。

- 括起来的语句应比复合语句多缩进一级。
- 左花括号应位于开始复合语句的行末；右花括号应另起一行，并缩进到复合语句的开头。
- 当语句是控制结构（如 if 或 for 语句）的一部分时，应对所有语句（甚至单条语句）使用花括号。此约定使添加语句更加容易，而不会因忘记添加花括号而意外引入错误。
- 以语句开始关键字（如 if）后应跟一个空格，且左花括号前应有一个空格。





## if 语句

if 类语句应采用以下形式：

```
if (condition) {
 statements
}

if (condition) {
 statements
} else {
 statements
}

if (condition) {
 statements
} else if (condition) {
 statements
} else {
 statements
}
```

if 语句的任何部分都不允许省略花括号。

```
// Good
if (condition) {
 doSomething();
}

// Bad: Improper spacing
if (condition){
 doSomething();
}

// Bad: Missing braces
if (condition)
 doSomething();

// Bad: All on one line
if (condition) { doSomething(); }

// Bad: All on one line without braces
if (condition) doSomething();
```

## for 语句

for 类语句应采用以下形式：

```
for (initialization; condition; update) {
 statements
}

for (variable in object) {
 statements
}
```

不应在 `for` 语句的初始化部分声明变量。

```
// Good
var i,
    len;

for (i=0, len=10; i < len; i++) {
  // code
}
```

```
// Bad: Variables declared during initialization
for (var i=0, len=10; i < len; i++) {
  // code
}
```

```
// Bad: Variables declared during initialization
for (var prop in object) {
  // code
}
```

使用 `for-in` 语句时，请仔细检查是否需要使用 `hasOwnProperty()` 来过滤对象成员。

## while 语句

`while` 类语句应采用以下形式：

```
while (condition) {
  statements
}
```

## do 语句

`do` 类语句应采用以下形式：

```
do {
  statements
} while (condition);
```

请注意，分号是该语句的最后部分。`while` 关键字前后应有空格。

## switch 语句

`switch` 类语句应采用以下形式：

```
switch (expression) {
  case expression:
    statements

  default:
    statements
}
```

每个 case 在 switch 下缩进一级。第一个 case 之后的每个 case（包括 default）前应有一个空行。

每组语句（default 除外）应以 break、return、throw 或表示 fall-through 的注释结尾。

```
// Good
switch (value) {
    case 1:
        /* falls through */
    case 2:
        doSomething();
        break;
    case 3:
        return true;
    default:
        throw new Error("This shouldn't happen.");
}
```

如果 switch 没有 default case，则应使用注释说明。

```
// Good
switch (value) {
    case 1:
        /* falls through */
    case 2:
        doSomething();
        break;
    case 3:
        return true;
}
// no default
```

## try 语句

try 类语句应采用以下形式：

```
try {
    statements
} catch (variable) {
    statements
}

try {
    statements
} catch (variable) {
    statements
} finally {
    statements
}
```

## 空白

空行通过分隔逻辑相关的代码部分来提高可读性。

以下情况应始终使用两个空行：

- 源文件的各个部分之间
- 类和接口定义之间

以下情况应始终使用一个空行：

- 方法之间
- 方法中的局部变量与其第一条语句之间
- 多行或单行注释之前
- 方法内部的逻辑部分之间，以提高可读性

以下情况应使用空格：

- 关键字后跟括号时，应用空格分隔。
- 参数列表中的逗号后应出现空格。
- 除点（.）外，所有二元运算符都应与其操作数用空格分隔。空格绝不应将一元运算符（如一元减号、递增（++）和递减（--））与其操作数分隔。
- for 语句中的表达式应用空格分隔。

### 应避免的事项

- 切勿使用基本包装类型（如 String）来创建新对象。
- 切勿使用 eval()。
- 切勿使用 with 语句。该语句在严格模式下不可用，且未来 ECMAScript 版本中可能也不会可用。

## 构建工具

虽然许多构建工具并非专门针对 JavaScript，但它们在管理大型 JavaScript 项目时仍然非常有用：

- **Ant**
  我用于 JavaScript 项目的首选构建工具。基于 Java 的构建系统。

- **Buildy**
  基于 Node.js 的构建系统，内置支持与 JavaScript 和 CSS 相关的任务。

- **Gmake**
  一款较老的构建工具，在 Unix 爱好者中仍然很受欢迎。jQuery 使用 Gmake。

- **Grunt**
  基于 Node.js 的构建系统，内置支持 JavaScript 相关任务，如缩小和连接。

- **Jammmit**
  基于 Ruby 的资源打包工具，处理缩小、验证等。

- **Jasy**
  基于 Python 的构建系统。

- **Rake**
  用 Ruby 编写的与 Gmake 类似的实用程序。使用 Sass（一种流行的 CSS 预处理器）的项目倾向于使用 Rake。

- **Sprockets**
  基于 Rack 的构建系统。

## 文档生成器

文档生成器从源代码中的注释创建文档：

### Docco

一种并排文档生成器，将文档与代码并排显示。使用 CoffeeScript 编写。

### Dojo 文档工具

Dojo 的官方文档生成器。使用 PHP 编写。

### JoDoc

一种使用 Markdown 语法的 JavaScript 文档生成器。使用 JavaScript 编写。

### JSToolKit

基于 Java 的文档生成器。最常用的文档生成器之一。

### Natural Docs

一种通用文档生成器，适用于多种语言。使用 Perl 编写。

### NDoc

PDoc 的 JavaScript 移植版。

### PDoc

Prototype 的官方文档生成器。使用 Ruby 编写。

### YUI Doc

YUI 文档生成器。使用 JavaScript 编写。

## 代码检查工具

代码检查工具可帮助识别代码中有问题的样式和模式：

### JSLint

Douglas Crockford 的代码质量工具。

### JSHint

JSLint 的一个分支，具有更多可配置选项。

## 缩小工具

缩小工具通过删除不必要的注释和空格（并可能执行其他代码优化）来使 JavaScript 文件更小。

### Closure Compiler

Google 的基于 Java 的 JavaScript 缩小工具。

### UglifyJS

基于 Node.js 的 JavaScript 缩小工具。

### YUI Compressor

基于 Java 的 JavaScript 和 CSS 缩小工具。

## 测试工具

测试工具允许你编写和执行测试，以验证代码的行为：

### Jasmine

一种行为驱动的 JavaScript 测试框架。

### JsTestDriver

Google 的单元测试框架，包括自动化浏览器测试。

### PhantomJS

一种专为测试设计的无头 WebKit 浏览器。默认可与 QUnit 和 Jasmine 一起使用，也可通过驱动程序系统与其他框架一起使用。

### QUnit

jQuery 单元测试框架。

### Selenium

一种可用于浏览器测试的功能测试框架。

### Yeti

一种用于浏览器中 JavaScript 测试的测试框架。

### YUI Test

YUI 单元测试框架。

- 符号
- != 运算符，45
- == 运算符，46, 84
- === 运算符，45
- !== 运算符，46, 84

- A
  - Adams, Douglas，125
  - addClass() 函数，98
  - addEventListener() 函数，58
  - addItem() 函数，62
  - AMD（异步模块定义）
    - 模块，75–76
  - Android 代码风格指南（面向贡献者），9
  - 匿名函数，43
  - Ant 构建工具
    - 简介，133
    - 烘焙文件，148–149
    - 构建时压缩，158
    - build.xml 文件，133–134
    - 构建项目，137
    - 连接，145
    - 创建构建目录，177
    - 安装，133
    - 属性，136
    - 运行构建，134
    - 目标依赖，135
  - Apache Web 服务器，158
  - 应用程序逻辑，80
  - <%= %> 任务
    - 简介，140
    - 可执行属性，156
    - fallbackerror 属性，142
  - 并行属性，141, 163
  - YUI Compressor 与之，153
  - 数组字面量
    - 简介，19
    - 方括号与之，19
  - Array 对象
    - forEach() 方法，106, 111
    - isArray() 方法，88
    - length 属性，108
  - Array 引用类型，85, 88
  - ASI（自动分号插入），7, 9
  - 异步模块定义（AMD）
    - 模块，75–76
  - 自动化测试
    - 简介，167
    - JsTestDriver 实用程序，173–175
    - PhantomJS 引擎，172–173
    - Yeti 工具，171
    - YUI Test Selenium Server，167–170
  - 自动分号插入（ASI），7, 9
  - 自动化
    - 优缺点，125
    - Ant 构建工具，133–137
    - 组装最终系统，177–184
    - 自动化测试，167–175
    - 烘焙文件，148–149
    - 代码验证，139–143
    - 压缩过程，157–160
    - 连接，145–147
    - 文档生成器，161–165
    - 文件和目录结构，127–132
    - 缩小过程，151–157
- B
  - 烘焙文件，148–149





# B

- 空行
  - 关于，204
- case 语句，32
  - 格式化规则，10
  - 多行注释和，23
- 块语句
  - 大括号对齐，30
  - 花括号和，29
  - 早期返回和，31
- BOM (Byte Order Mark)，103
- 书签，77
- 布尔值
  - 作为原始类型，48, 83
  - typeof 运算符和，84
- 大括号（参见花括号）
- break 语句，35
- 浏览器检测
  - 关于，115
  - 浏览器推断和，120–122
  - 特性检测，117–119
  - 特性推断和，119
  - 用户代理检测，115–116
- 浏览器推断，120–122
- 浏览器对象模型 (BOM)，103
- 浏览器
  - addEventListener() 函数，58
  - Array.isArray() 方法，88
  - 注释浏览器特定的 hack，26, 190
  - 压缩和，158
  - CSS 表达式，55
  - 检测函数，87
  - 错误处理，96
  - Handlebars 模板系统，63
  - message 属性，101
  - Polyfill 和，111
  - 防止对象修改，112
  - <script> 元素和，62
  - window 对象和，67
  - YUI Test Selenium Server 和，169
- 构建目录，128, 177
- 构建系统，133
  - （另请参见 Ant 构建工具）
  - 构建目录和，177
- 构建工具，204
  - CI 系统和，181–184
  - 规划构建，178–181
- 构建压缩，158–160
- build.xml 文件
  - 关于，133–134
  - BuildDir 工具和，137
  - 示例，178
  - Jenkins CI 系统和，182
  - 运行，134
  - 目标依赖，135
- Buildr CI 系统，184
- Build 属性
  - 关于，137
  - <close> 任务，155
  - <gzipall> 任务，160
  - <jsdoc> 任务，163
  - <jshint> 任务，143
  - <jstestdriver> 任务，175
  - <phantomjs> 任务，173
  - <uglify> 任务，157
  - <yet> 任务，171
  - <yuicompressor> 任务，154
  - <yudo> 任务，165
  - <yuitest-selenium> 任务，170

# C

- 驼峰命名约定，11
- case 语句
  - 默认，34
  - 贯穿，33
  - 缩进，32
  - 周围行，32
- CDN (Content Delivery Network)，127
- CI 系统
  - 关于，181
  - BuildBot，184
  - Continuum，184
  - Gradle，184
  - Jenkins，181–184
- 客户端模板，61
- Closure Compiler，152, 154–155
- Closure Library，71, 154
- <close> 任务，155
- 《Java 编程语言代码约定》
  - 关于，xi
  - 大括号对齐，30
  - 行长度，9, 185
- 《JavaScript 编程语言代码约定》
  - 关于，2
  - 数组字面量，19
  - 空行，11, 204
  - 块语句间距，31
  - 大括号对齐，30
  - continue 语句，36
  - 默认 case 语句，34
  - 相等运算符，47, 199
  - eval() 函数，48, 204
  - switch 语句贯穿，34
  - for-in 循环，38
  - 函数调用间距，43
  - 函数声明，42, 194
  - hasOwnProperty() 方法，37
  - 立即调用约定，44
  - 缩进级别，7, 185
  - 行长度，9, 185
  - 命名约定，14, 197
  - 对象字面量，18, 189
  - 字符串引号，15
  - 语句终止，8
  - 语句和花括号，29
  - switch 语句格式，32
  - 变量声明，40, 194
  - with 语句，35, 204
- 注释
  - 用于注释代码，192
  - 空行和，11
  - 浏览器特定的 hack 和，26, 190
  - 难以理解的代码和，25, 190
  - do...while，27, 190
  - 多行，23, 27, 191
  - 潜在作者错误和，25, 190
  - 单行，21-22, 190
  - 使用注意事项，24-27
- 压缩语句，200
- 压缩过程
  - 关于，157
  - 构建时，158-160
  - 运行时，157
- <concat> 任务
  - 关于，145
  - eol 属性，146
  - fixlastline 属性，146
  - 页眉和页脚，147
- 连接文件
  - 关于，145-147
  - 处理最后一行，146
- config 对象
  - 关于，92
  - 属性文件和，93
- 配置数据
  - 关于，91
  - 外部化，92
  - 存储，93-94
- 常量
  - 关于，13
  - 命名约定，13, 198
- 构造函数
  - 关于，13
  - 命名约定，13, 197
- 内容分发网络 (CDN)，127
- continue 语句，36
- Continuum CI 系统，184
- 道格拉斯·克罗克福德，2
  - （另请参见《JavaScript 编程语言代码约定》）
- 鸭子类型，88
- JSLint 工具，2
- CSS
  - 将 JavaScript 保留在 CSS 之外，55
  - 将 CSS 保留在 JavaScript 之外，56
- CSS 层
  - 关于，53
  - 将 JavaScript 保留在 CSS 之外，55
  - 松耦合，54
- CSS Lint 项目，128
- cssText 属性，56
- 花括号
  - 对齐，30
  - 对象字面量和，18
  - 语句和，29

# D

- Date 引用类型，85
- 小数点
  - 悬挂，16
  - 先导，16
- define() 函数，75
- delete 运算符，107
- <delete> 任务，177
- 设计模式
  - 关于，108
  - 外观模式，110
  - 观察者模式，51
  - 紧耦合和，54
- 开发构建，178, 179
- 目录结构
  - 基本布局，128-132
  - 最佳实践，127
  - docs 子目录，129, 164
- do...while 语句，30, 202
- document 对象
  - all 属性，119, 120, 121
  - childNodes 属性，121
  - getElementById() 方法，85, 104, 107, 117, 119
  - getElementsByClassName() 方法，106
  - getElementsByTagName() 方法，119
  - getElementByTagName()
  - uniqueID 属性，120
- 文档生成器
  - 关于，27, 161
  - 更多信息，206
  - JSDoc Toolkit，161-163
  - YUI Doc，163-165
- Dojo 风格指南
  - 块语句间距，31
  - 大括号对齐，30
  - continue 语句，36
  - 小数点，16
  - 默认 case 语句，34
  - switch 语句贯穿，34
  - 函数调用间距，43
  - 缩进级别，7
  - 命名约定，13, 14
  - 语句终止，8
  - 语句和花括号，29
  - 空白语句格式，32
  - 变量声明，40
- Dojo 工具包
  - 错误处理，98
  - 文件和目录结构，129
  - 模块加载器，76
  - 单一全局方法，71
- DOMWrapper 对象
  - addClass() 方法，111
  - classList 属性，111
  - remove() 方法，111
  - doSomething() 函数，57
- 鸭子类型，88

# E

- <echo> 元素，134
- ECMA-262 规范，100
- ECMAScript
  - Array.isArray() 方法，88
  - 驼峰命名约定，11
  - 函数声明，42
  - 模块和，74
  - Polyfill 和，111
  - 防止修改，112
  - 严格模式，44, 48
  - 类型强制转换，46
  - with 语句，35
- 相等运算符，45-47, 199
- Error 对象
  - 关于，96, 100
  - message 属性，101
  - type 属性，100-102
- Error 引用类型，85, 96
- 错误，抛出（参见抛出错误）
- eval() 函数
  - 关于，47, 204
  - 严格模式和，48
- EvalError 对象，100
- 事件处理
  - 关于，79
  - 应用程序逻辑规则，80
  - onclick 属性，57
  - 传递 event 对象，81-82
  - 使用注意事项，79
- event 对象
  - 关于，79
  - clientX 属性，80
  - clientY 属性，80
  - 传递，81-82
- <exec> 任务，164, 170, 173
- expression() 函数，55

# F

- 外观模式，110
- 外观，110
- 工厂函数，74
- 特性检测
  - 关于，117-119
  - 浏览器推断和，120-122
  - 特性推断和，119
  - 建议使用，123
- 特性推断
  - 关于，119
  - 使用注意事项，122
- 文件和目录结构
  - 基本布局，128-132
  - 最佳实践，127
- <fileset> 任务
  - 烘焙文件，148
  - 连接文件，145
  - 连接到属性中，159
  - 查找文件，139, 141
  - <jshint> 任务和，143
  - <phantomjs> 任务和，173
- 文件
  - 烘焙，148–149
  - 压缩过程，157–160
  - 连接，145–147
  - 查找，139
  - 许可证，148
  - 缩小过程，151–157
- FIXME 注释，193
- <footer> 元素，147
- for 语句
  - 关于，35, 201
  - break 语句和，35
  - continue 语句和，36
  - 花括号和，30
  - 变量声明和，40
- for-in 语句
  - 关于，35, 37
  - hasOwnProperty() 方法和，37
- 格式化规则
  - 空行，10, 204
  - 函数调用间距，42
  - 缩进级别，5–7, 185
  - 换行，9
  - 行长度，8, 185
  - 字面量值，14–19
  - 命名约定，11–14
  - 语句终止，7–8
- 函数调用，间距，42
- Function 构造函数，48, 87
- 函数，41
  - （另请参见全局变量和函数；特定函数）
  - 声明，41–42, 194
  - 定义，68
  - 检测，87
  - 工厂，74
  - 立即调用，43
  - 命名约定，11–13, 197
  - new 运算符和，14
  - with 语句和，33

# G

- 全局对象，67
- 全局变量和函数
  - 关于，67
  - 代码脆弱性，68
  - 意外创建，69–70
  - 命名冲突，68
  - 单一全局方法，71–76
  - 问题，67–69
  - 测试困难，69
  - var 语句方法，76
- Google JavaScript 风格指南
  - 数组字面量，19
  - 块语句间距，31
  - 大括号对齐，30
  - eval() 函数，48
  - for-in 循环，38
  - 函数调用间距，43
  - 函数声明，42
  - 缩进级别，7
  - 多行字符串，15
  - 命名约定，11, 13, 14
  - 对象字面量，18
  - 原始包装类型，49
  - 字符串引号，15
  - 语句终止，8
  - with 语句，35
- Gradle CI 系统，184
- <gzip> 任务
  - 关于，158
  - destfile 属性，158
  - src 属性，158
- <gzipall> 任务，160

# H

- Hack 注释，193
- Handlebars 模板系统，63
- 悬挂小数点，16
- <header> 元素
  - 关于，147
  - trailing 属性，148
- C.A.R. Hoare，51
- HTML 层
  - 关于，53
  - 将 JavaScript 保留在 HTML 之外，57–59
  - 将 HTML 保留在 JavaScript 之外，59
  - 松耦合，54
- 匈牙利命名法，11



# I

### if 语句
- 关于, 201
- 花括号和, 30

### 立即函数调用
- 关于, 43
- 严格模式, 44

### importPackage() 函数
- 159

### in 运算符
- 89–90

### 缩进级别
- 关于, 5, 185
- case 语句, 32
- 行换行和, 9
- 行长度和, 8, 185
- 空格, 6
- 风格指南参考, 7
- switch 语句, 32
- 制表符, 6

### 继承
- 已弃用, 108
- 原型式, 108
- 基于类型的, 109

### innerHTML 属性
- 59

### insertAdjacentHTML() 函数
- 62

### 安装
- Ant 构建工具, 133
- JsTestDriver 实用工具, 174
- PhantomJS 引擎, 172

### instanceof 运算符
- 85–87

### 集成构建工具
- 178, 180

# J

### Jasmine 测试
- 172

### Java 属性文件
- 93

### JavaScript 层
- 关于, 53
- 将 CSS 排除在 JavaScript 层之外, 56
- 将 HTML 排除在 JavaScript 层之外, 59
- 将 JavaScript 层排除在 CSS 之外, 55
- 将 JavaScript 层排除在 HTML 之外, 57–59
- 松耦合, 54

### Jenkins CI 系统
- 181–183

### jQuery
- 错误处理, 98
- 外观模式和, 110
- 文件和目录结构, 129
- 从服务器加载, 61
- 模块加载器, 76
- 命名约定, 13
- 单全局变量方法, 71

### jQuery 核心风格指南
- 块语句间距, 31
- 花括号对齐, 30
- 相等运算符, 47
- eval() 函数, 48
- switch 语句贯穿, 34
- 函数调用间距, 43
- 缩进, 43
- 函数调用间距, 7
- 字符串引号, 15
- 语句终止, 8
- 语句和花括号, 29

### js 子目录
- 129

### <jsdoc> 标签
- 关于, 163
- outputdir 属性, 163
- templates 属性, 163

### JSDoc Toolkit
- 27, 161–163

### <jsHint> 任务
- 关于, 143
- options 属性, 143

### JSHint 工具
- 关于, 206
- 意外全局变量, 70
- continue 语句, 36
- 花括号, 16
- 相等运算符, 47
- eval() 函数, 48
- 函数声明, 42
- hasOwnProperty() 方法, 37
- 集成到构建系统, 139
- 命名约定, 14
- newcap 选项, 14
- 八进制数, 16
- 原始包装类型, 49
- 编程实践, 51
- 语句终止, 8
- 语句和花括号, 29
- 严格模式, 45

### JSLint 工具
- 关于, 2, 206
- 意外全局变量, 70
- continue 语句, 36
- 小数点, 16
- 相等运算符, 47
- eval() 函数, 48
- 函数声明, 42
- hasOwnProperty() 方法, 37
- 立即函数调用, 44
- 命名约定, 14
- 八进制数, 16
- 原始包装类型, 49
- 编程实践, 51
- 语句终止, 8
- 语句和花括号, 29
- 严格模式, 45
- switch 语句, 33

### JSON (带填充的 JSON)
- 94

### <jstestdriver> 任务
- 关于, 175
- config 属性, 175
- outputdir 属性, 175

### JstestDriver 实用工具
- 173–175

# L

### 前导小数点
- 16

### Leconte, Julien
- 151

### 许可证文件
- 148

### 行格式化规则
- 空行, 10, 204
- case 语句, 32
- 行换行, 9
- 行长度, 8, 185
- 多行注释和, 23

### 字面量值
- 关于, 14
- 数组字面量, 19
- null, 16, 18
- 数字, 15
- 对象字面量, 18
- 字符串, 14
- undefined, 17

### <loadfile> 任务
- 148

### <loadproperties> 元素
- 136

### 松耦合
- 意外全局变量和, 69
- 空行和, 11
- 定义, 40
- with 语句和, 35

### UI 层松耦合
- 关于, 53–55
- 将 CSS 排除在 JavaScript 之外, 56
- 将 HTML 排除在 JavaScript 之外, 59
- 将 JavaScript 排除在 CSS 之外, 55
- 将 JavaScript 排除在 HTML 之外, 57–59

# M

### <mapper> 任务
- 153

### meta 子目录
- 129

### 方法
- 添加, 105–106
- 空行和, 11
- 命名约定, 12
- 重写, 104
- 移除, 107
- 设置为 null, 107
- with 语句和, 35

### 压缩过程
- 关于, 151
- Closure Compiler, 152, 154–155
- 支持的工具, 206
- UglifyJS 压缩机, 152, 156–157
- YUI Compressor, 151–154

### <mkdir> 任务
- 177

### 修改对象
- 添加对象, 105–106
- 更好的方法, 108–111
- 对象所有权和, 103
- 重写方法和, 104
- Polyfill 和, 111
- 防止, 112–114
- 移除方法, 107
- 规则概述, 104

### 模块
- 关于, 74
- AMD, 75–76
- 创建, 74
- 单全局变量方法, 74–75
- YUI, 74

### mod_dir.deflate 模块
- 158

### MooTools
- 120

### 多行注释
- 23, 27, 191

### 多行字符串
- 15

# N

### 命名空间
- 关于, 72
- 创建, 72
- 单全局变量方法, 72–73
- YUI 模块和, 74

### 命名冲突
- 68

### 命名约定
- 关于, 11, 197
- 常量, 13

### 构造函数
- 13

### 函数
- 11–13

### 变量
- 11–13

### navigator.userAgent 属性
- 116

### new 运算符
- 14

### 换行符，用于终止语句
- 7

### NodeList 集合类型
- 106

### null 特殊值
- 关于, 16
- 作为比较, 83–90
- 作为原始类型, 83, 186
- 将方法设置为, 107
- 测试, 84
- 类型强制转换和, 46
- typeof 运算符和, 18, 85

### Number() 转换函数
- 46

### 数字
- 关于, 15
- 小数点和, 16
- 八进制格式, 16
- 作为原始类型, 48, 83, 186
- typeof 运算符和, 84

# O

### 对象字面量
- 关于, 18, 189
- 花括号和, 18

### Object 对象
- create() 方法, 108
- freeze() 方法, 113
- hasOwnProperty() 方法, 37, 90
- isExtensible() 方法, 112
- isFrozen() 方法, 113
- isSealed() 方法, 113
- preventExtension() 方法, 112
- seal() 方法, 113
- toString() 方法, 46, 88
- valueOf() 方法, 46

### 对象属性
- 关于, 103
- 检测, 89–90
- for-in 循环和, 35, 37
- 命名约定, 198
- with 语句和, 35

### Object 引用类型
- 85

### 基于对象的继承
- 108

### 对象
- 85
- (另见 修改对象)
- 关于, 85
- 检测数组, 88
- 检测函数, 87
- 检测引用值, 85–87
- 密封, 113

### 观察者模式
- 51

### 八进制数
- 16

### 单全局页面方法
- 关于, 77
- AMD 模块, 75–76
- 模块, 74–75
- 命名空间, 72–73
- YUI 模块, 74

### 运算符
- 相等, 45–47, 199
- 行换行和, 9
- 间距, 187
- 三元, 199

### 重写方法
- 104

# P

### 括号
- 43, 188

### 解析压缩机
- 151–157

### Pascal 大小写约定
- 14

### PhantomJS 引擎
- 172–173

### <phantomjs> 任务
- 173

### 规划构建
- 178–181

### Polyfill (垫片)
- 111

### 原始类型
- 关于, 48, 186
- 检测, 83–85

### 编程实践
- 关于, 51
- 避免全局变量, 67–77
- 避免 null 比较, 83–90
- 浏览器检测, 115–123
- 事件处理, 79–82
- UI 层松耦合, 53
- 修改对象, 103–114
- 将表现数据与代码分离, 91–94
- 抛出我们的错误, 95–102

### <project> 元素
- default 属性, 134
- name 属性, 134

### project 对象 (Ant)
- 关于, 159
- createTask() 方法, 159
- getProperty() 方法, 159
- 属性 (另见 对象属性)

### <property> 元素
- 关于, 136
- name 属性, 136
- value 属性, 136

### Props2.js 工具
- 94

### 原型继承
- 108

### Prototype 库
- 105

### setInterval() 函数
- 48

### setTimeout() 函数
- 48, 119

### 垫片 (Polyfill)
- 111

### 单行注释
- 21–22, 190

### Souder, Steve
- 55

### 缩进级别的空格
- 6

### 间距规则
- 块语句, 31
- 函数调用, 42
- 运算符, 187
- 括号, 188
- 空白字符, 204

# Q

### QUnit 测试
- 172

### 引号
- 15

# R

### RangeError 对象
- 100

### 引用值
- 关于, 85
- 检测, 85–87
- 检测数组, 88
- 检测函数, 87

### ReferenceError 对象
- 70, 100

### 发布构建
- 178, 180

### <replaceexp> 任务
- 关于, 148
- hyline 属性, 149
- flags 属性, 149
- match 属性, 149
- replace 属性, 149
- require 属性, 76

### RhinoScript 引擎加载器
- 76

### return 语句
- 200

### REVIEW 注释
- 193

### Rhino 引擎
- 140

### 运行时压缩
- 157

# S

### <script> 元素
- 在 HTML 中嵌入 JavaScript, 58, 59
- language 属性, 158
- text 属性, 62
- type 属性, 62, 63

### 脚本
- 脚本中的命名冲突, 68
- PhantomJS 引擎支持, 172
- 严格模式, 44
- 零全局变量方法, 76

### 分号
- 用于终止语句, 7
- 变量声明和, 69

### SproutCore 风格指南
- 花括号对齐, 30
- 相等运算符, 47
- 函数调用间距, 43
- 缩进级别, 7
- 命名约定, 11, 13
- 语句和花括号, 29
- 变量声明, 40

### 方括号，数组字面量和
- 19

### src 目录
- 128, 139, 164

### <script> 元素
- 141, 153

### 语句
- 关于, 200
- 空行和, 11
- 块语句, 31
- 花括号对齐, 30
- 复合语句, 200
- 花括号和, 29
- 终止, 7

### 存储配置数据
- 93–94

### 严格模式
- 关于, 198
- 避免意外全局变量, 70
- 立即函数调用, 44
- 防止对象修改, 114
- with 语句和, 35

### String.toUpperCase() 方法
- 49

### 字符串
- 关于, 14
- 多行, 15
- 作为原始类型, 48, 83, 186
- 引号和, 15
- typeof 运算符和, 84

### 风格指南
- 关于, 1
- 基本格式, 5–19





- 注释, 21–28, 190
- 函数, 41–48
- 运算符, 45–47
- 原始包装类型, 48
- 语句和表达式, 29–38
- 有用工具, 2
- 变量, 39–41
- style 对象, 36
- switch 语句
  - 关于, 31, 202
  - 默认, 34
  - 贯穿, 33
  - 缩进, 32
- SyntaxError 对象, 100

# T
- 制表符缩进级别, 6
- <target> 元素
  - depends 属性, 135
  - name 属性, 134
- <target:file> 元素, 153
- 客户端模板, 61
- 三元运算符, 199
- 终止语句, 7
- test 目录, 128
- 测试
  - 自动化, 167–175
  - 事件处理和, 80
  - 全局变量和函数, 69
  - 针对 null 特殊值, 84
  - 针对 sort() 方法, 88
  - 支持的工具, 207
  - YUI Test Selenium Server 和, 168–170
- <tests> 元素, 169
- tests 子目录, 129
- throw 运算符, 95, 96
- 抛出错误
  - 关于, 95–96
  - 优点, 97
  - 确定何时, 97–99
  - 错误类型, 100–102
  - 经验法则, 99
  - try-catch 语句和, 99
- 时间戳, 147
- TODO 注释, 192
- try-catch 语句
  - 关于, 203
  - 花括号和, 30
  - 错误处理和, 96, 99–100
- 类型强制转换, 45–47
- 基于类型的继承, 109
- TypeError 对象, 101
- typeof 运算符
  - 基本语法, 84
  - 检测函数和值, 87
  - 检测引用值, 85
  - null 特殊值和, 18, 85
  - 原始类型和, 83–85
  - undefined 特殊值和, 17, 84, 187

# U
- UglifyJS 压缩机, 152, 156–157
- <uglifyjs> 任务
  - 关于, 157
  - outputdir 属性, 157
- UI 库, 53
- undefined 特殊值
  - 关于, 17
  - 作为原始类型, 83, 187
  - 作为原始值, 46
  - typeof 运算符和, 17, 84, 187
- 非侵入式 Ruby 用法指南, 9
- URIError 对象, 101
- <url> 元素, 169
- 用户代理检测
  - 关于, 115–116
  - 浏览器推断和, 120–122
  - 使用时的注意事项, 122

# V
- 验证
  - <apply> 任务和, 140
  - 查找文件, 139
  - 改进, 141–143
- var 语句
  - 关于, 39–41
  - 意外全局变量和, 69
  - 变量声明提升, 40
- 变量, 39
  - （另参见全局变量和函数）
  - 为变量赋值, 199
  - 避免 null 比较, 83–90
  - 空行和, 11
  - 声明, 39–41, 69, 194
  - 行折行和, 10
  - 命名约定, 11–13, 197
  - 类型强制转换和, 45–47

# W
- while 语句
  - 关于, 202
  - 花括号和, 30
- 空白字符, 204
- window 对象
  - ActiveXObject 属性, 119, 121
  - name 属性, 70
  - 浏览器中的重载, 67
  - requestAnimationFrame() 方法, 118
- XMLHttpRequest 属性, 121
- with 语句
  - 关于, 204
  - 严格模式和, 35
- 包装器, 110

# X
- XMLHttpRequest 对象, 60
- XXX 注释, 193

# Y
- <yeti> 任务, 171
- Yeti 工具, 171
- YUI 类
  - add() 方法, 74
  - use() 方法, 74
- YUI 压缩机, 151–154
- YUI Doc, 163–165
- YUI 库
  - 注释浏览器特定的 hack, 26
  - 注释难以理解的代码, 25
  - 注释潜在的作者错误, 26
  - 错误处理, 98
  - 外观模式和, 110
  - 文件和目录结构, 129
  - 从...加载, 61
  - 命名文件夹, 72
  - 单全局方法, 71
  - YUI Doc 和, 163
  - YUI 模块, 74
  - YUIDoc 工具, 27
- YUI 模块, 74
- YUI Test Selenium Server
  - 关于, 167
  - 创建 Ant 目标, 170
  - 设置, 168
  - 使用注意事项, 168–170
- <yuicompressor> 任务
  - 关于, 154
  - outputdir 属性, 154
- <yuidoc> 任务
  - 关于, 165
  - inputdir 属性, 165
  - outputdir 属性, 165
- YUIDoc 工具, 27
- <yuitest> 任务, 170

# Z
- 扎采夫，尤里, 88
- 零全局方法, 76

# 关于作者

Nicholas C. Zakas 是前端顾问、作者和演讲者。他在 Yahoo! 工作了近五年，担任 Yahoo! 主页的前端技术负责人，并为 YUI 库做出了贡献。他是《面向 Web 开发者的专业 JavaScript》（Wrox, 2012）、《专业 Ajax》（Wrox, 2007）和《高性能 JavaScript》（O'Reilly, 2010）的作者。Nicholas 是开发最佳实践的坚定倡导者，包括渐进增强、可访问性、性能、可扩展性和可维护性。他定期在 http://www.nczonline.net/ 上发布博客，并可通过 Twitter @slicknet 找到。

# 版权页

《可维护 JavaScript》封面上的动物是希腊龟。

希腊龟（Testudo graeca），也称为刺腿龟，目前被划分为至少 20 个已知亚种，因此在体型、体重和颜色上差异很大。它们栖息于北非、南欧和西南亚地区，倾向于偏好炎热干旱的区域；然而，它们也可以出现在山地草原和海滨沙丘上。它们的遗传丰富性使分类变得困难，这在很大程度上源于它们的杂交；不同群体的龟常常交配，产生颜色和体型差异很大的后代。因此，识别特定标本的最佳方法之一是知道它来自哪里。

希腊龟的体长从 8 英寸到约 12 英寸不等。它们大腿上的“刺”是指尾部两侧的两个小结节，一般来说，它们的甲壳（即上壳）呈长方形。它们还通常具有前腿上的大鳞片；脊椎和肋骨板上的斑点，腹面有一个较大的深色斑点；以及尾部周围未分割的上壳。

希腊龟的交配本能在冬眠后立即被激活。在产卵前一两周，龟会在其栖息地周围活动——挖掘、品尝和嗅泥土——以寻找理想的产卵区域。在产卵前一两天，雌性希腊龟会变得具有攻击性，以在群体中确立优势地位，从而使其卵不受打扰。它们的平均寿命为 50 年。

封面图片来自《Cassell’s Natural History》。封面字体是 Adobe ITC Garamond。正文字体是 Linotype Birka；标题字体是 Adobe Myriad Condensed；代码字体是 LucasFont 的 TheSansMonoCondensed。

