# JavaScript：从新手到忍者：JavaScript 终极初学者指南







## 关于达伦·琼斯

达伦·琼斯自千禧年以来一直从事编程和构建网站。他于 2013 年撰写了《Jump Start Sinatra》，随后为 SitePoint Premium 制作了《Getting Started With Ruby》视频教程。他还为 SitePoint 网站撰写了多篇文章。

Node.js 发布后，他开始更频繁地使用 JavaScript。他热爱这门语言的强大和灵活，以及围绕其发展起来的惊人生态系统。目前他正在使用 React 和 Redux 开发一个交互式在线数学测验。

他出生在曼彻斯特市，至今仍住在那里，在那里他教授数学并享受打水球。

## 关于 SitePoint

SitePoint 专门为 Web 专业人士出版有趣、实用且易于理解的内容。访问 http://www.sitepoint.com/ 以访问我们的博客、图书、通讯、文章和社区论坛。您将找到关于 JavaScript、PHP、Ruby、移动开发、设计等方面的大量信息。

致海伦——感谢你始终陪伴在我身边。

## 前言

在本书第一版的前言中，我谈到了 JavaScript 的普遍性及其指数级增长。随着第二版的出版，这一趋势丝毫没有放缓的迹象。事实上，有一种被称为“JavaScript 疲劳”的新现象，用来描述不断涌现的新 JavaScript 工具和方法论所带来的持续冲击。在我看来，这不应被视为负面现象，它只是表明 JavaScript 的生态土壤肥沃，这将意味着新工具和新库的列表将不断扩大。其中大多数有助于推动语言向前发展并使其更好，最终这些想法会进入官方语言。现在 JavaScript 每年都有计划发布的新版本。而且，随着时间的推移，每一个新版本发布后，语言都变得更加强大和成熟，能够构建复杂的应用程序。它仍然不完美，但一直在变得更好。

在写这第二版的一半时，我在某处读到，关于 JavaScript 编程的印刷书籍是没有意义的，因为它们在出版时就已经过时了。一方面，我可以理解这一点。本书第一版没有使用 ES6 语法，当时这似乎是个好主意，因为它刚刚成为标准，几乎没有浏览器支持它。但 ES6 由于 Node.js 而迅速获得关注，Babel 等工具绕过了对浏览器支持的需求。这意味着第一版中的一些代码在出版后几乎立即就显得过时了。在这一版中，我试图通过使用语言最新的语法，并删除大部分对浏览器支持的引用来避免这种情况。另一方面，这并不重要，因为，尽管 JavaScript 世界发展迅速，编程的基本原则不会改变。本书既是关于学习编程，也是关于学习 JavaScript，和第一版一样，它将教你基本的编程原则。其实现方式可能会改变，但基本理论保持不变。我认为 JavaScript 是学习这些技术的绝佳语言选择，特别是因为它非常易于访问——你可以在浏览器中运行程序，而无需安装任何特殊软件！





现在学习 JavaScript 编程是一个激动人心的时刻，而且学习永远不嫌迟。事实上，如果你刚开始学习，你很幸运，因为你可以忽略它过去的所有包袱，专注于它如今成为的这门激动人心的语言。无论你处于什么水平，我希望你能从本书中有所收获，并享受在 Web 语言中编程的乐趣！

本书的目的是向你介绍使用 JavaScript 语言进行编程，最终帮助你成长为一名 JavaScript 忍者。

现在学习 JavaScript 是一个激动人心的时刻，它终于摆脱了早期作为用于在网页上产生令人尴尬效果的基本脚本语言的名声。今天，JavaScript 被用于开发专业且强大的 Web 应用程序。现代浏览器现在能够以闪电般的速度运行 JavaScript 代码，Node.js 通过促进其在其他环境中的使用，帮助革新了它。这导致构建 JavaScript 应用程序采用了更加专业和结构化的方法，如今它被视为一门成熟的编程语言。简而言之，JavaScript 已经长大了。

JavaScript 拥有许多酷炫的特性，使其与其他语言脱颖而出，例如回调、一等函数、原型继承和闭包。其基于事件的模型也使其成为现代 Web 应用开发的绝佳选择。不过，JavaScript 的杀手锏是每种语言都羡慕的东西——它的 *无处不在*。JavaScript 几乎无处不在；任何能访问浏览器的人都可以使用它。而且随着它在浏览器环境之外变得越来越容易获得，这一情况每年都在增加。这意味着 JavaScript 的影响力巨大：它已经是 GitHub 上最流行的语言。我只能看到 JavaScript 在未来会变得更加流行，因为它将成为物联网的首选语言——帮助控制家用电器，甚至编程机器人。

不过，在我说得太过兴奋之前，我应该指出 JavaScript 远非完美。它缺少一些重要的编程结构，例如模块和私有函数，这些在许多现代编程语言中被视为标准。然而，它也是一种难以置信的灵活语言，其中许多缺陷可以使用它提供的工具来填补。此外，许多库应运而生，帮助扩展 JavaScript，使其现在能够发挥全部潜力。

本书从基础开始，假设你没有编程或 JavaScript 知识，但会快速入门，深入涵盖所有主要主题，例如函数、对象和 DOM 操作。

在涵盖基础之后，随后会介绍更高级的主题，例如错误处理和测试、函数式编程和 OOP。过去几年 JavaScript 世界出现了一些激动人心的新发展，例如 Ajax、HTML5 API 和任务运行器，这些内容在书的最后部分进行了介绍。书中还有一个实用项目，用于构建测验应用程序，该项目贯穿全书并在每章末尾开发。我以现代浏览器开发为宗旨编写，因此在示例中始终尝试使用最新的方法。话虽如此，我也尝试承认某些功能可能在旧版浏览器中无法工作，或者需要变通方案。

前路漫漫——确切地说，共 16 章。但请记住，每个忍者的旅程都始于一页（或者差不多是这样）。所以，翻过页面，让我们开始吧！

## 谁应该阅读本书

本书适合初级 Web 设计师和开发人员。假设你具备一些 HTML 和 CSS 知识，但不需要之前的编程经验。

## 本书使用的约定

你会注意到，我们在全书中使用了某些排版和布局样式来表示不同类型的信息。请留意以下项目。

## 代码示例

本书中的代码使用等宽字体显示，如下所示：

```
<h1>A Perfect Summer's Day</h1>
<p>It was a lovely day for a walk in the park. The birds were singing.</p>
```

有些代码行应该在一行中输入，但由于页面限制，我们不得不将它们换行。↩ 表示仅出于格式目的存在的换行符，应予以忽略：

```
URL.open("http://www.sitepoint.com/responsive-web-design-real-user-testing/?responsive1");
```

### 提示、注释和警告

> **嘿，你！**
> 提示提供有用的小指南。

> **咳，打扰一下……**
> 注释是与手头主题相关但并非关键的有用旁白。将它们视为额外的信息小贴士。

> **小心！**
> 警告突出显示沿途可能会绊倒你的任何陷阱。

### 补充材料

- https://github.com/spbooks/jsninja2 包含本书的代码存档。
- https://www.sitepoint.com/community/ 是 SitePoint 的论坛，用于获取任何棘手 Web 问题的帮助。
- books@sitepoint.com 是我们的电子邮件地址，如果您需要联系我们报告问题或出于任何其他原因，请使用此地址。

# 第 1 章

## Hello, JavaScript

在本章中，我们将介绍 **JavaScript** 语言，并设置编程环境。我们还将开始一些编程，并编写几个 JavaScript 程序！

本章将涵盖以下内容：

- 什么是编程？
- JavaScript 的历史
- 在 JavaScript 中编程所需的工具
- 安装 Node.js
- 控制台中的 JavaScript
- Hello, world！你的第一个 JavaScript 程序
- Web 浏览器中的 JavaScript
- 优雅降级和渐进增强
- 更复杂的 JavaScript 程序
- 项目 - 我们将开始一个测验项目，该项目将贯穿全书开发

## 编程

**编程**是关于让计算机做你想要的事情。计算机程序基本上是一系列指令，告诉你的计算机如何执行任务。不幸的是，计算机不说我们的语言——它们只使用 1 和 0。最早的计算机是使用穿孔卡编程的，一个孔代表 1，没有孔代表 0。

最早的计算机程序是用 **机器码** 和 **汇编语言** 编写的。这些是 **低级编程语言**，与计算机硬件密切相关。这意味着它们可能是难以编程的语言，因为它们涉及编写与计算机架构紧密相关的抽象代码。但是，如果速度非常重要，那么使用机器码或汇编语言编写可能是最佳选择。

**高级编程语言**另一方面，允许使用抽象，使代码更易于人类阅读和编写。程序是用 C、C++ 或 Java 等语言编写的，然后编译成机器码并执行。使用这些语言编写的程序非常快，使高级语言适合编写游戏和对速度有要求的专业商业软件。大多数原生应用也是用高级语言编写的。

**脚本语言**也是高级语言，但它们是解释执行的，这意味着它们在运行时被翻译成机器码。这通常使它们比编译语言慢，尽管解释器变得越来越复杂，并且越来越模糊了编译语言和解释语言之间的界限。

## JavaScript

本书将学习的语言是 JavaScript，通常被称为 Web 语言。

几乎所有 Web 浏览器都可以运行 JavaScript，使其成为世界上最流行的编程语言之一。它的入门门槛很低——你只需要一个文本编辑器和一个 Web 浏览器就可以进行 JavaScript 编程。虽然上手容易，但 JavaScript 可能是一门难以掌握的语言，因为它有一些独特的特性和有趣的怪癖。不过，一旦你掌握了它，你会发现它是一种非常灵活且富有表现力的语言，可以创建一些强大的应用程序。

JavaScript 是一种高级脚本语言，在运行时被解释和编译。这意味着它需要一个负责解释程序并运行它的引擎。最常见的 JavaScript 引擎存在于 Firefox、Chrome 或 Safari 等浏览器中，尽管可以使用 Google V8 等引擎在没有浏览器的情况下运行 JavaScript。许多现代 JavaScript 引擎使用即时（JIT）解释过程，这大大加快了编译速度，使程序运行更快。

JavaScript 也是一种动态语言，因此程序的元素在运行时可以改变，并且它可以在运行时在后台做很多事情（例如类型检查，我们将在后面介绍）——这些是像 C++ 这样的编译语言会在编译时完成的事情。

## JavaScript 的历史

万维网最初是一组由超链接连接的页面。用户很快希望与这些页面进行更多交互，因此 Netscape（一家早期浏览器供应商）要求其员工 Brendan Eich 为其 Navigator 浏览器开发一种新语言。由于当时 Netscape 与 Microsoft 之间竞争激烈，这需要快速完成。

Eich 仅用 10 天就创建了一个原型脚本语言。为此，他从其他语言中借鉴了各种元素，包括 AWK、Java、Perl、



Scheme、HyperTalk 和 Self。这是一项令人印象深刻的成就，但在争先恐后地抢占市场的过程中，许多怪癖和错误最终进入了该语言，这些问题从未得到完全解决。

这种新语言最初被称为 Mocha，但后来改名为 LiveScript，随后又仓促重新品牌化为 JavaScript，以便能从当时 Sun Microsystems 的 Java 语言所吸引的关注中获益。这个名称经常引起一些混淆，JavaScript 常被视为 Java 的轻量级版本。然而，这两种语言并无关联——尽管 JavaScript 在语法上与 Java 有一些相似之处。

JavaScript 于 1995 年首次在 Netscape Navigator 浏览器的第 2 版中亮相。次年，Microsoft 通过逆向工程 JavaScript 创建了自己的版本，称其为 JScript，以避免与拥有 Java 商标的 Sun Microsystems 发生版权问题。JScript 随 Internet Explorer 浏览器第 3 版一起发布，与 JavaScript 几乎完全相同——它甚至包含了所有相同的错误和怪癖——但它确实有一些仅限 Internet Explorer 的额外功能。Microsoft 同时还随 Internet Explorer 附带了另一种名为 VBScript 的脚本语言。

JavaScript（以及 JScript）立即变得流行。它的入门门槛低，相对容易学习，这导致其在制作动态且更具交互性的网页方面的使用量激增。不幸的是，其低门槛也是一种诅咒——许多人现在编写代码片段却不了解自己在做什么。代码现在可以轻松复制粘贴，并且经常被错误使用，导致网络上出现了大量糟糕的示例。

JavaScript 还经常被用来创建烦人的弹出式广告，以及用于浏览器嗅探（检测用于查看网页的浏览器的过程）。它开始获得负面声誉。

## 浏览器大战

当 Netscape Navigator 4 和 Internet Explorer 4 发布时，JavaScript 已经变得非常流行。Microsoft 开始大肆宣传“动态 HTML”（简称 DHTML）这一术语，指使用 JavaScript 使 HTML 更具交互性和动态性。为了利用这一流行度，Netscape 和 Microsoft 都试图添加新的专有功能，这导致使用了不同的语法。这种添加新功能的军备竞赛被称为“浏览器大战”。不幸的是，其负面影响是程序员必须为每个浏览器编写两个版本的代码才能实现相同的结果。专业程序员常常将 JavaScript 视为玩具语言，不适合任何严肃的编程，但这种批评是不公平的——问题不在于语言本身，而在于它的使用方式。

最终，Microsoft 赢得了浏览器大战，Internet Explorer 成为主导浏览器。标准支持也有所增加，这在很大程度上得益于 Web Standards Project（WaSP）的努力。开发者和浏览器供应商开始合作，并采纳由 World Wide Web Consortium（W3C）和 ECMA 制定的标准。

开源网络浏览器 Firefox 于 2002 年首次亮相，Apple 于 2003 年推出了 Safari 浏览器。两者都具有强大的标准支持，这意味着开发者能够使用 JavaScript 制作出在不同浏览器中表现一致的更好的 Web 应用程序。

## Web 2.0

2005 年，Google Maps、Flickr 和 Gmail 等网站开始出现，并证明了 JavaScript 能够创建外观和行为类似原生桌面应用程序的富互联网应用程序。大约在同一时间，Jesse James Garrett 创造了 Ajax 这一术语，即 Asynchronous JavaScript And XML 的缩写。这描述了一种在后台从服务器获取数据并仅更新网页相关部分的技术，无需完全重新加载页面，使用户能够继续与页面的其余部分进行交互。这为用户创造了更无缝的体验，并在许多 Web 2.0 应用程序中被广泛使用。结果，专业程序员开始更加关注 JavaScript，它开始被视为一种强大且灵活的编程语言，能够制作高质量的 Web 应用程序。

## 标准

随着 JavaScript 被用于更复杂的应用程序，并且浏览器采纳了标准，JavaScript 的格局发生了变化。一场新的浏览器大战开始了，但这一次是关于哪个浏览器能最符合标准。此外，还有竞争旨在提高内置于不同浏览器中的 JavaScript 引擎的速度。这始于 2008 年，当时 Google 的工程师开发了 V8 引擎以在 Chrome 浏览器中运行。它比之前的 JavaScript 引擎快得多，并预示着另一场军备竞赛，其他浏览器供应商通过提高其引擎速度来回应。JavaScript 现在在现代浏览器中运行速度快得多，改进的速度丝毫没有放缓的迹象。

## HTML5

HTML5 是最新的 HTML 规范，尽管它实际上更多是一个涵盖 Web 上所有最新技术的统称。这包括 HTML、CSS3 以及大量使用 JavaScript 与网页交互的 API。这些内容将在 [第 10 章] 中更详细地介绍。

HTML5 于 2014 年最终确定，下一版本 5.1 的建议于 2016 年底提出¹。它迅速成为 Web 开发的主导标准。JavaScript 是其某些更有趣方面工作方式的关键特性。

## Node.js

2009 年，Ryan Dahl 开发了 Node.js（通常简称为 Node），它允许使用 JavaScript 编写服务器端应用程序。Node 基于 Google 的 V8 引擎，允许创建完全使用 JavaScript 编写的快速且强大的实时 Web 应用程序。它还催生了许多根本不使用浏览器的应用程序和 JavaScript 库。Node.js 已被证明非常受欢迎，其使用量仍在增长。这增加了人们对 JavaScript 的兴趣和使用，因为它开始出现在 Web 之外的许多环境中。

Node 的流行催生了一种名为同构 JavaScript（Isomorphic JavaScript）的有趣发展。这涉及拥有相同的 JavaScript 代码，可以在客户端或服务器端运行：如果浏览器无法运行代码，则可以在服务器上运行并下载，或者如果服务器不可用，代码可以在客户端上运行。

## JavaScript 版本

1996 年，Netscape 和 Sun Microsystems 决定在 European Computer Manufacturers Association 的帮助下标准化该语言，该协会将托管该标准。这种标准化语言被称为 ECMAScript，以避免侵犯 Sun 的 Java 商标。这造成了更多混淆，但最终 ECMAScript 用于指代规范，而 JavaScript（过去和现在）用于指代语言本身。

在理想世界中，ECMAScript 标准应意味着所有 JavaScript 引擎以相同的方式解释程序。但是，规范在某些地方可能难以解释，因此 JavaScript 的实现可能因引擎而异。这就是为什么某些 Web 浏览器在运行 JavaScript 程序时表现不同的原因。JavaScript 也是 ECMAScript 的超集，因为它通常包含额外的非标准功能，例如 alert() 函数。

负责维护 ECMAScript 的工作组被称为 Technical Committee 39，或 TC-39。它由 Apple、Google、Microsoft 和 Mozilla 等所有主要浏览器供应商的代表组成，以及受邀专家和其他对 Web 开发感兴趣的公司的代表组成。他们定期开会决定语言将如何发展。

当 JavaScript 于 1997 年由 TC-39 标准化时，该规范被称为 ECMAScript 第 1 版。第 2 版一年后随之而来，但未对语言做出任何重大更改。1999 年，ECMAScript 第 3 版于 1999 年 12 月发布，并添加了各种新功能。





ECMAScript 4版本的开发因TC-39成员对语言发展方向的分歧而陷入困境。一些成员认为该语言需要进行许多重大变更以使其更加健壮，而另一些成员则认为只需进行小幅更改。提出了许多新功能，但常常被认为过于雄心勃勃或在浏览器中实现困难。经过多年无进展后，版本4最终被放弃，工作组跳过了该版本，直接开始开发版本5。大家一致认为需要一个精简的、可以实际实现的规范，并于2009年12月最终发布。ECMAScript 5版本为语言添加了许多新功能，但远不如命运多舛的版本4那么雄心勃勃。尽管如此，其中一些功能花了很长时间才被浏览器JavaScript引擎完全支持。

ES5发布后，开始着手制定一套代号为“Harmony”的新标准。Harmony的构想是勾勒出JavaScript下一个版本中所有理想的功能。这又花了六年时间，但最终这些功能中的大部分进入了ECMAScript 6版本，尽管其中一些被推迟到了版本7或更晚。

2015年，TC-39决定采用新方法，每年发布一次新规范，版本以发布年份命名。这意味着只有已批准的功能才会进入当年的规范。因此，ECMAScript 6版本于2015年6月发布时更名为ECMAScript 2015，并为语言添加了一些重大新功能。计划是每年6月发布一个新版本，使语言随着新功能以更渐进的方式添加而缓慢演变，而不是每隔五年左右进行一次大幅增加。这意味着ES2015可能是JavaScript中拥有如此多新功能并对语言进行重大更改的最后一个版本。事实上，版本7（即ECMAScript 2016）于2016年6月发布，仅为前一个版本添加了两个新功能。

在本书中，我们将ES2015称为ES6，因为这是它最常见的称呼。代码示例将使用最新的语法，并附注说明某个特定功能是由哪个版本的ECMAScript引入的。

我们还假设你使用的是现代浏览器（尽量更新到你最喜欢的浏览器的最新版本）。2

## JavaScript的未来

对JavaScript来说，这是一个激动人心的时代，因为它被用于越来越多超越简单让网页交互的应用程序。单页应用程序（SPAs）的使用大幅增加，它们在浏览器中运行并大量依赖JavaScript。这些应用的下一个迭代是渐进式Web应用（PWAs），它们使用Web技术创建在移动设备上表现得像原生应用的应用程序，但无需从应用商店安装。大量使用JavaScript的HTML5游戏也变得越来越流行，尤其是随着浏览器图形能力的不断提升。

JavaScript和HTML5技术可用于开发浏览器扩展、Windows桌面小部件和Chrome OS应用程序。许多与Web无关的应用程序也将JavaScript作为其脚本语言。它可以用于为PDF文档添加交互性、与数据库交互，甚至控制家用电器！

JavaScript似乎确实前景光明。有许多更多令人兴奋的新功能正在讨论中，希望它们能进入JavaScript的未来版本，并帮助使其成为一种更强大、更具表现力的语言。随着Web平台不断发展和成熟，其用途超越浏览器不断增长，JavaScript必将继续成为未来技术发展的核心部分。

## 忍者编程环境

如果你要成为一名JavaScript程序员，你将需要一些工具。仅使用浏览器就可以编写和运行JavaScript程序，但为了充分利用本书，你需要一个用于编写和编辑程序的文本编辑器以及一个用于运行程序的JavaScript引擎。这意味着你需要一个现代的、最新的浏览器，以及最新版本Node的安装。

2. 你可以查看一张图表，了解哪些功能已在不同浏览器中实现，网址为 http://kangax.github.io/compat-table/es2016plus/。

我有点担心在书的开头就建议安装Node，因为我们还在讲解JavaScript的基础知识。但经过深思熟虑后，我认为出于以下原因，这样做是最好的：

- 1. 许多在线教程要求你安装Node。我认为如果不安装Node就让你无法跟随这些教程，对你并无好处。
- 2. Node允许你使用语言中的大部分最新功能，而其中一些功能在浏览器中无法工作。
- 3. 你将能够使用npm（Node包管理器）安装大量各种工具和代码库，它目前是世界上最大的代码仓库。
- 4. Node可以用于安装Babel³，Babel是一个转译器，可将用最新版本JavaScript编写的代码转换为可在大多数浏览器中运行的代码。

如果你现在不想安装Node（或出于任何原因无法安装），那么仍然可以运行本书中的大多数代码示例。还有许多在线选项可让你使用最新版本的JavaScript。

## 安装Node

安装Node有两种选择：安装程序或Node版本管理器。

## Node安装程序

如果你使用Windows或Mac OS，可以使用Node安装程序⁴来完成所有安装工作——你只需下载它并按照说明操作即可。

## Node版本管理器

另一种选择是使用Node版本管理器（nvm）。使用nvm的一个优势是它允许你安装多个版本的Node，并轻松快速地将安装更新到最新版本。不幸的是，nvm不支持Windows，但可以在Mac或Linux上安装。要下载和安装nvm，只需按照以下概述的两步流程操作：

## 命令行

如果你不熟悉从命令行运行应用程序和工具，那么不用担心，这并不困难。起初可能会觉得奇怪，但过一段时间，你就会很快想知道自己以前是如何没有它而应对的！

在Mac OS上，你可以在“应用程序 > 实用工具 > 终端”中找到它，或使用聚光灯搜索“终端”。将命令输入此窗口并按Return键运行它。

在Windows上，你可以在“开始”菜单中输入cmd来访问它。

如果你使用Linux，我假设你已经熟悉打开和使用命令行！

## 步骤1：安装构建工具

如果你使用Mac，需要运行以下命令安装Xcode命令行工具：

```
xcode-select --install
```

如果你使用Linux，需要安装“build-essential”软件包。可以在基于Debian的发行版上运行以下命令完成（其他发行版请使用你选择的包管理器）：

```
sudo apt-get update
sudo apt-get install build-essential
```

## 步骤2：安装nvm

要安装nvm，只需运行以下命令：

```
curl -o- \
 https://raw.githubusercontent.com/creationix/nvm/v0.31.0/\
 install.sh \
 | bash
```

nvm安装完成后，在安装Node之前，你需要重新加载shell。在Mac OS上可以使用以下命令：

```
. ~/.bash_profile
```

或者在Linux上使用以下命令：

```
. ~/.bashrc
```

现在你可以使用以下命令安装最新版本的Node：

```
nvm install node
```

你可能需要等待一段时间才能完成所有下载和安装，但完成后，可以输入以下命令检查一切是否正常工作：

```
node -v
```

这将返回已安装的Node版本号。

你可以使用nvm安装多个不同版本的Node，并使用它在不同版本之间切换。5.

5. 你可以通过阅读 https://www.sitepoint.com/quick-tip-multiple-versions-node-nvm/ 了解更多信息。





## 控制台中的 JavaScript

控制台是一个用于实验和测试代码片段的有用工具。它允许你输入代码，然后在你按下 Enter 键后显示输出。这与包含许多同时被解释的代码行的完整 JavaScript 程序不同。控制台让你在输入每一行代码时即可看到结果，非常适合尝试小段代码。我们将经常使用控制台来演示本书中的许多示例。

使用控制台有三种可用选项：

- 如果你安装了 Node，可以使用 REPL（代表 Read Eval Print Loop，读取-求值-打印循环）。它允许你在控制台中编写 JavaScript 然后输出结果。要启动 REPL，你只需打开终端提示符并输入命令 node。

这将显示类似下面截图所示的提示符：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_31_0.png)

### 1-1. REPL

要退出 REPL，只需按住 Ctrl 键并按两次 C。

- 另一个选项是使用浏览器自带的 JavaScript 控制台。你可以通过打开浏览器并按 F12（Mac 上按 Command + Option + I）打开开发者工具，然后点击 Console 选项卡来访问控制台。它应该看起来类似下面的截图：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_32_0.png)

### 1-2. 浏览器控制台

- 最后一个选项是使用 ES6 Console⁶ 网站。这允许你直接在浏览器中输入 JavaScript 命令并查看结果。它还允许你使用 ES6 编写代码，并查看其转译为 ES5 后的样子。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_33_0.png)

### 1-3. ES6 Console

## 文本编辑器

使用 JavaScript 编程的最大好处之一是，你不需要任何花哨且昂贵的程序来编写代码——只需一个简单的文本编辑器。

你操作系统自带的默认文本编辑器（例如 Windows 上的 Notepad）完全可以使用，不过你可能希望升级到一个面向编程的文本编辑器。这些编辑器提供代码高亮、代码补全和文件浏览等额外功能，且不会占用过多系统资源。有很多不错的免费选项可供选择，包括 Atom 文本编辑器^7 和 Brackets^8（后者实际上是使用 JavaScript 构建的！）。

另一个选择是使用集成开发环境（IDE）。这些通常比文本编辑器功能更多，但对于小型项目来说可能被认为过于复杂。Microsoft Visual Studio 的社区版是一个不错的选择，而且也是免费使用的。

7. https://atom.io/
8. http://brackets.io/

## 在线选项

CodePen、JSFiddle 和 JS Bin 都是在线服务，允许你输入 HTML、CSS 和 JavaScript 代码并查看结果。它们甚至允许你在 JavaScript 和 CSS 上使用预处理器。这意味着你可以使用最新版本的 JavaScript 编写代码，即使你的浏览器不支持它，代码仍然可以运行。它们还允许你将所有创作保存在云端。

本书中的许多示例已保存在 CodePen 上，因此你可以查看代码，并保存自己的副本进行实验。

## 你的第一个 JavaScript 程序

关于 JavaScript 就聊这些吧！让我们来写你的第一个程序。

学习编程语言时，从 "Hello world!" 程序开始是一种传统。这是一个简单的程序，输出 "Hello world!" 这句话来宣告你进入编程世界。我们将遵循这一传统，在 JavaScript 中编写一个 "Hello world!" 程序。它将是一条语句，将 "Hello world!" 这句话记录到控制台中。

要开始，你需要打开你偏好的控制台（Node REPL、浏览器控制台或网页版 ES6 Console）。控制台打开后，你只需输入以下代码：

```javascript
console.log('Hello world!');
```

然后按 Enter 键。如果一切顺利，你应该会看到显示 'Hello world!' 的输出；类似下面的截图。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_35_0.png)

### 1-4 "Hello, world!"

恭喜，你刚刚写出了第一个 JavaScript 程序！它可能看起来不怎么样，但一位智者曾说过，每个忍者程序员的旅程都始于一行代码（或者差不多是这样！）。

## 浏览器中的 JavaScript

JavaScript 是一种解释型语言，需要一个宿主环境来运行。由于其起源，JavaScript 运行的主要环境是浏览器，尽管它也可以在其他环境中运行；例如，我们刚才编写的第一个程序是在 Node REPL 中运行的。Node 也可以用于在服务器上运行 JavaScript。JavaScript 最常见的用途仍然是使网页具有交互性。因此，在继续之前，我们应该先了解网页的组成。

## 网页的三层

几乎所有网页都由三个关键要素组成——HTML、CSS 和 JavaScript。HTML 用于标记内容。CSS 是表现层，JavaScript 添加交互性。

每一层都建立在上一层之上。网页应该只使用 HTML 层就能正常工作——事实上，许多网站会庆祝“裸体日”14，这时它们会从网站中移除 CSS 层。仅使用 HTML 层的网站将处于最纯粹的形式，看起来非常老派，但仍应完全功能正常。

> ### 保持这些层分离
> 
> 将每一层的关注点分开被广泛认为是最佳实践，因此每一层只负责一件事。将它们全部混在一起会导致非常复杂的页面，所有代码都混杂在一个文件中，造成“标签汤”或“代码意大利面”。这曾经是制作网站的标准方式，网络上仍然有很多这样做的示例。

## 不干扰式 JavaScript

最初使用 JavaScript 时，它被设计为直接插入 HTML 代码中，如下面这个示例所示，点击按钮时会显示一条消息：

```html
<button id="button" href="#" onclick="alert('Hello World')">Click Me</button>
```

这使得难以看出发生了什么，因为 JavaScript 代码与 HTML 混在一起。这也意味着代码与 HTML 紧密耦合，因此 HTML 的任何更改都需要同时更改 JavaScript 代码，以防止其出错。

可以通过将 JavaScript 代码放在其自己的 <script> 标签中，使其与 HTML 的其余部分分离。以下代码将实现与上面相同的结果：

```html
<script>
const btn = document.getElementById('link')
btn.addEventListener('click', function() {
    alert('Hello World!');
});
</script>
```

这样更好，因为所有 JavaScript 都在一个地方，即两个 script 标签之间，而不是与 HTML 标签混在一起。

我们可以更进一步，将 JavaScript 代码完全与 HTML 和 CSS 分离，放在其自己的文件中。可以使用 script 标签中的 src 属性来指定要链接的文件：

```html
<script src="main.js"></script>
```

然后，JavaScript 代码将放置在与 HTML 文档同一目录下名为 main.js 的文件中。将 JavaScript 代码完全分开的这一概念是不干扰式 JavaScript15 的核心原则之一。

同样，CSS 也应该保存在单独的文件中，这样网页中唯一的代码就是实际的 HTML，以及指向 CSS 和 JavaScript 文件的链接。这通常被认为是最佳实践，也是本书将采用的方法。

## 自闭合标签

如果你使用过 XML 或 XHTML，可能遇到过自闭合标签，例如这个 script 标签：

```html
<script src="main.js" />
```

这些在 HTML5 中将无法工作，因此应避免使用。

你可能会看到一些使用 language 属性的旧版代码：

```html
<script src="main.js" language="javascript"></script>
```

在 HTML5 中这是不必要的，但它仍然可以工作。

## 优雅降级与渐进增强

**优雅降级**是构建网站的过程，使其在使用 JavaScript 的现代浏览器中效果最佳，但在旧版浏览器中，或者当 JavaScript 或其一些功能不可用时，仍能以合理的标准工作。一个例子是高清（HD）广播节目——它们在高清电视上效果最好，但在标准电视上仍然可以工作；只是画质会较差。这些节目甚至可以在黑白电视上工作。

**渐进增强**是从零开始构建网页的过程，具备基本功能级别，然后在浏览器支持时添加额外的增强功能。如果你遵循三层原则，这应该感觉很自然，即 JavaScript 层增强网页，而不是页面不可或缺的必要元素。一个例子可能是电话公司，它们提供基本的电话呼叫服务，但如果你的电话支持，还会提供来电等待和来电显示等额外服务。

每当你向网页添加 JavaScript 时，都应该始终考虑你想要采取的方法。你是想先添加大量突破边界的惊人效果，然后确保对于那些……的体验能够优雅降级


谁可能没有最新最棒的浏览器？或者你想先构建一个在大多数浏览器上都能正常工作的功能网站，然后使用 JavaScript 增强体验？这两种方法相似，但有细微差别。16

## 你的第二个 JavaScript 程序

我们将以一个可在浏览器中运行的第二个 JavaScript 程序来结束本章。这个示例比前一个更复杂，包含许多将在后续章节中更深入讲解的概念，所以如果此时你还不完全理解，也不用担心！其目的是向你展示 JavaScript 的能力，并介绍一些即将在后续章节中讲解的重要概念。

我们将遵循前面提到的非侵入式 JavaScript 做法，将 JavaScript 代码放在单独的文件中。首先创建一个名为 rainbow 的文件夹。在该文件夹内创建一个名为 rainbow.html 的文件和另一个名为 main.js 的文件。

先从 HTML 开始。打开 rainbow.html 并输入以下代码：

```html
<head>
<meta charset='utf-8'>
<title>I Can Click A Rainbow</title>
</head>
<body>
<button id='button'>click me</button>
<script src='main.js'></script>
</body>
</html>
```

这个文件是一个相当标准的 HTML5 页面，包含一个 ID 为 button 的按钮。ID 属性对于 JavaScript 来说非常有用，可作为钩子来访问页面上的不同元素。底部有一个 script 标签，链接到我们的 JavaScript 文件。

现在来看 JavaScript。打开 main.js 并输入以下代码：

```javascript
const btn = document.getElementById('button');

const rainbow =
['red', 'orange', 'yellow', 'green', 'blue', 'rebeccapurple', 'violet'];

function change() {
document.body.style.background =
rainbow[Math.floor(7*Math.random())];
}
btn.addEventListener('click', change);
```

在 JavaScript 代码中，我们的第一个任务是创建一个名为 btn 的变量（我们在第 2 章中介绍变量）。

然后我们使用 document.getElementById 函数来查找 ID 为 btn 的 HTML 元素（查找 HTML 元素在第 6 章中介绍）。然后将其赋值给 btn 变量。

现在我们创建另一个名为 rainbow 的变量。一个包含不同颜色字符串列表的数组被赋值给 rainbow 变量（我们在第 2 章中介绍字符串和变量，在第 3 章中介绍数组）。

然后我们创建一个名为 change 的函数（我们在第 4 章中介绍函数）。这会将 body 元素的背景色设置为彩虹颜色之一（修改页面样式将在第 6 章中介绍）。这涉及使用内置的 Math 对象选择一个随机数（在第 5 章中介绍），并从 rainbow 数组中选择对应的颜色。

最后，我们创建一个事件处理程序，用于检测按钮何时被点击。当这种情况发生时，它会调用我们刚刚定义的 change 函数（事件处理程序在第 7 章中介绍）。

在你喜欢的浏览器中打开 rainbow.html，尝试点击几次按钮。如果一切正常，背景应该会变成彩虹的每种颜色，如下面的截图所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_41_0.png)

1-5. 我可以点击彩虹

如果你想快速尝试，可以在 CodePen17 上查看代码。不过，为了获得一些实践经验，我建议你也花时间创建这些文件，亲手编写代码，并在浏览器中运行一下。18

## 不要“破坏 Web”

JavaScript 语言发展中的一个重要概念是它必须保持向后兼容。也就是说，所有旧代码在由运行新规范的引擎解释时，必须以相同的方式工作（这有点像说 PlayStation 4 仍然必须能够运行为 PlayStation 1、2 和 3 创建的游戏）。这是为了防止 JavaScript 通过做出剧烈更改来“破坏 Web”，这会导致某些网站上的旧代码在现代浏览器中无法按预期运行。

17. http://codepen.io/daz4126/pen/VPRdGa
18. rebeccapurple 是十六进制代码 #663399 的颜色的官方名称。它以网页设计师 Eric Meyer 的女儿命名，她不幸在年仅六岁时去世。这是她最喜欢的颜色，并作为对她的纪念被添加到 CSS 颜色的官方列表中。

因此，JavaScript 的新版本无法做到语言早期版本不可能实现的事情。唯一改变的是用于实现特定功能的表示法，以使其更易于编写。这被称为语法糖，因为它允许现有代码以更优雅、更简洁的方式编写。

由于所有版本的 JavaScript 都保持向后兼容，我们可以使用转译器将一种版本的 JavaScript 代码转换为另一种版本。例如，你可以使用最新版本的 JavaScript 编写代码，然后将其转译为第 5 版代码，该代码几乎可以在任何浏览器中运行。

每年发布一个新版本的 ECMAScript 意味着浏览器在实现最新功能时很可能始终略有滞后（他们在这方面变得更快了，但大多数浏览器支持 ES6 模块仍然花了两年时间）。这意味着，如果你想使用最新的编码技术，可能最终不得不依赖使用转译器，例如 Babel19。

如果你发现某些代码在浏览器中无法运行，可以将以下链接添加到 HTML 文档中：

```html
<script
 src="https://unpkg.com/babel-standalone@6/babel.min.js"></script>
```

请注意，此链接需要放在任何需要转译的 JavaScript 之前。

你还必须将任何指向 JavaScript 文件的链接中的 type 属性更改为 text/babel。例如，上面示例中指向 JavaScript 文件的链接将更改为：

```html
<script type="text/babel"
 src="main.js"></script>
```

这不是最佳的长期解决方案，因为它要求浏览器在运行时转译所有代码，尽管用于尝试代码没问题。更好的解决方案是将代码转译作为构建过程的一部分，这将在第 15 章中介绍。

许多在线编辑器，例如 CodePen20、Babel REPL21 和 JS Fiddle22，允许你在浏览器中转译代码。23

## 项目：Quiz Ninja

在整本书中，我们将构建一个名为“Quiz Ninja”的示例应用程序。这是一个测验应用程序，目标是让玩家回答关于超级英雄真实姓名的问题。测验应用程序将在浏览器中运行，并使用本书中涵盖的许多概念。在每章结束时，我们将使用该章涵盖的技能来进一步开发该应用程序。

该应用程序将遵循三个独立的 Web 层和非侵入式 JavaScript 的原则。因此，我们需要将 HTML、CSS 和 JavaScript 放在单独的文件中。现在让我们创建这些文件。

创建一个名为 quiz 的文件夹，并在其中创建以下文件：

- index.html
- main.js
- styles.css

将以下代码添加到 index.html：

20 http://codepen.io
21 https://babeljs.io/repl
22 https://jsfiddle.net
23 ECMAScript 6 兼容性表（http://kangax.github.io/compat-table/es6/）还包含有关各种转译器中已实现哪些功能的最新信息。

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name='description' content='A JavaScript Quiz Game'>
<title>Quiz Ninja</title>
<link rel='stylesheet' href='styles.css'>
</head>
<body>
<section class='dojo'>
<div class='quiz-body'>
<header>
<h1>Quiz Ninja!</h1>
</header>
</div>
</section>
<script src="main.js"></script>
</body>
</html>
```

这是一个标准的 HTML5 布局，页面顶部有一个简单的标题。随着应用程序在后续章节中的发展，我们将向页面添加更多内容。

现在是时候为页面设置样式了。将以下代码添加到 styles.css 文件中：

```css
@import url('https://fonts.googleapis.com/css?family=Baloo+Da|Roboto');
body{
background: #5F1C1C;
font-family: 'Roboto', sans-serif;
}
.dojo{
background: url(https://cdn.rawgit.com/alexmwalker/Gacbe904d0f9e6e5e99fd758a25e1b2a5/raw/9c8131eb2bccc1e3839a5a5114cb16b5dc74daf04/dojo.svg)
)
```



```css
~ no-repeat;
width: 100%;
height: 800px;
background-size: 100% auto;
padding-top: 10px;
}
.quiz-body{
background: rgba(255,255,255,1);
margin: 150px 33%;
padding: 10px 20px 50px 20px;
-webkit-box-shadow: 4px 4px 11px 3px rgba(0,0,0,0.3);
-moz-box-shadow: 4px 4px 11px 3px rgba(0,0,0,0.3);
box-shadow: 4px 4px 11px 3px rgba(0,0,0,0.3);
}
h1{
color: #611BBD;
font-family: 'Baloo Da', cursive;
font-weight: 900;
text-align: center;
font-size: 48px;
margin: 0;
}
button {
color: #ffffff;
background-color: #611BD;
border-color: #130269;
border-radius: 4px;
margin: 0.2em 0;
display: block;
width: 100%;
font-size: 24px;
}
#question {
font-size: 24px;
}
#result{
color: #fff;
margin: 0.2em 0;
width: 100%
text-align: center;
}
.correct {
	background-color: #0c0;
}
.wrong {
	color: #fff;
	background-color: #c00;
}
```

此文件涵盖了整个项目中将使用的所有样式，因此一开始有许多样式并未使用，但这意味着我们不需要在本书中再次编辑此文件。

最后，我们将使用 JavaScript 添加一些交互性。将以下代码放入 main.js 文件中：

```
alert('Welcome to Quiz Ninja!');
```

第一行使用 alert() 函数，在浏览器的对话框中向玩家显示欢迎消息。虽然 alert 实际上并不是官方 ECMAScript 规范的一部分，但所有浏览器都将其用作显示消息的方式。

要试试看，请在您喜欢的浏览器中打开 index.html 文件。您应该会看到欢迎消息警告框，如下面的截图所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_47_0.png)

- 1-6. "Hello, world!"

您也可以在 CodePen 上查看实时示例<sup>24</sup>。

这为我们的项目提供了一个良好的坚实起点，我们可以在本书过程中随着 JavaScript 知识的深入在此基础上进行构建。

## 章节总结

- JavaScript 由 Netscape 员工 Brendan Eich 于 1995 年创建。
- 它迅速流行起来，并很快被认为是 Web 的语言。
- 浏览器大战给 JavaScript 带来了许多问题，并导致大量难以维护的碎片化代码。
- Ajax 的出现及其在 Web 2.0 应用（如 Gmail 和 Google Maps）中的使用，推动了 JavaScript 的复兴。
- JavaScript 的主要环境是浏览器，但也可以在其他环境中使用。
- 编写 JavaScript 只需要一个浏览器，但推荐使用好的文本编辑器或 IDE 并安装 Node。
- 优雅降级和渐进增强是确保用户即使缺少某些要求也能获得不错体验的过程。
- 非侵入式 JavaScript 是指将 JavaScript 功能与 HTML 内容和 CSS 样式分开。
- JavaScript 的每个新版本都必须与旧版本兼容。
- 可以使用转译器将一种版本的 JavaScript 代码转换为另一种版本。它们通常用于将语言的最新版本转换为大多数浏览器都能运行的旧版本。

在下一章中，我们将开始学习一些编程基础知识——让我们开始吧，忍者！

# 第 2 章

## 编程基础

在上一章中，我们介绍了 JavaScript，然后设置了编程环境。我们甚至用几个 JavaScript 程序动手实践了一把。在本章中，我们将深入探讨 JavaScript 的工作原理，并编写更多程序。

本章将涵盖以下主题：

- 注释良好的代码的重要性
- JavaScript 语法——表达式、语句、分号和空白
- 原始数据类型
- 字符串——字符串字面量、字符串属性和方法
- 声明和分配常量和变量
- 数字——十进制、十六进制、八进制、二进制和指数形式、Infinity 和 NaN
- 算术运算，例如 +、-、*、/ 和 %
- Undefined 和 null
- 布尔值——真值和假值
- 逻辑运算符——AND、OR 和 NOT
- 我们的项目——我们将设置一些问答变量，并使用警告框显示它们

## 注释

在成为 JavaScript 忍者的旅程中，我们的第一项任务是学习如何在 JavaScript 中编写注释。这似乎是一个奇怪的起点，因为在编程中，注释是语言会忽略的一段代码——它什么也不做。尽管如此，注释非常重要：注释良好的代码是忍者程序员的标志。它使任何阅读您代码的人都更容易理解发生了什么，这包括您自己！相信我，几周后您回来阅读代码时，会庆幸自己添加了注释。您不需要写一篇论文，只需写足够的内容，使代码的用途清晰明了即可。

在 JavaScript 中有两种类型的注释：

- 以 // 开头并在行尾结束的单行注释：

```
// this is a short comment
```

- 以 /* 开头并以 */ 结尾的多行注释：

```
/* This is a longer comment
anything here will be ignored
```

```
/* This is a useful place to put notes */
*/
```

在代码中编写注释是良好的做法。甚至有一些实用程序可以获取您的注释并从中生成文档，例如 JSDoc Toolkit<sup>1</sup>、Docco<sup>2</sup> 和 YUIDoc<sup>3</sup>。您将在本书的代码中看到大量注释。

## JavaScript 语法

JavaScript 使用的语法被称为 C 风格语法，因为它与 C 编程语言相似。

JavaScript 程序由一系列语句组成。每个语句以新行或分号结尾。

以下是两个语句的示例，每个语句占一行：

```
const message = 'Hello World!'
alert(message)
```

此示例也可以按以下方式编写，在每个语句末尾使用分号：

```
const message = 'Hello World!';alert(message);
```

实际上不需要使用分号来终止语句，因为 JavaScript 解释器使用一种称为自动分号插入（ASI）的过程。这将尝试为您在行尾放置分号。但是，这可能会出错，并导致许多自动化服务（例如代码压缩器和验证器）无法正常工作。

出于这个原因，最佳实践是将两者结合起来，每个语句写在新行上，并以分号终止，如下所示：

```
const message = 'Hello World!';
alert(message);
```

块是一系列语句，它们被收集在花括号内：

```
{
// this is a block containing 2 statements
const message = 'Hello!';
alert(message);
}
```

块不需要以分号终止。

空白（例如空格、制表符和新行）用于分隔每个语句的不同部分。您可以使用所需的任意空白来格式化代码，使其整洁易读。示例包括使用空格缩进嵌套代码，以及使用多行分隔代码块。

## 保留字

以下单词保留供 JavaScript 语言使用，不能用于命名变量（或后面章节中出现的函数参数和对象属性）：

```
abstract, await, boolean, break, byte, case, catch, char,
class, const, continue, debugger, default, delete, do,
double, else, enum, export, extends, false, final, finally,
float, for, function, goto, if, implements, import, in,
instanceof, int, interface, let, long, native, new, null,
package, private, protected, public, return, short, static,
super, switch, synchronized, this, throw, throws, transient,
true, try, typeof, var, volatile, void, while, with, yield
```

这些单词被保留是因为其中许多由语言本身使用，您将在本书后面遇到它们。

但是，有些保留字并未由语言使用；只能假设它们原本计划在某个时间点使用，但从未使用过。还有一些单词 _并非_ 保留字，但本应是保留字，因为它们是语言的重要组成部分：

```
undefined, NaN, Infinity
```

这些内容将在本章后面介绍，应该将其视为保留字，在命名变量时避免使用，尽管 JavaScript 可能允许您这样做。

## 原始数据类型

JavaScript 有七种不同的数据类型。其中六种是 _原始数据类型_，如下所示：

- 字符串
- 符号<sup>4</sup>
- 数字
- 布尔值
- 未定义
- 空值





除上述列出的原始数据类型之外的任何值都是对象。
这些包括数组、函数和对象字面量，将在后续章节中讨论。

JavaScript 有一个名为 typeof 的特殊运算符，用于查找值的类型。

以下是不同值类型的一些示例：

```
typeof 'hello'
<< 'string'

typeof 10
<< 'number'

typeof true
<< 'boolean'

typeof { ninja: 'turtle' }
<< 'object'

typeof [ 1, 2, 3 ]
<< 'object'
```

运算符对值执行操作，该值称为操作数。一元运算符只需要一个操作数；例如：

```
typeof 'hello'
```

运算符是 typeof，字符串 'hello' 是操作数。

二元运算符需要两个操作数；例如：

```
3 + 5
```

运算符是 +，数字 3 和 5 是操作数。

还有一个需要三个操作数的三元运算符，将在下一章中介绍。

## 变量

变量在编程语言中用于引用存储在内存中的值。

### 声明和赋值

变量在使用前必须声明。从 ES6 开始，JavaScript 使用关键字 const 和 let 来声明变量。当变量不会被重新赋值为另一个值时，使用关键字 const；而如果变量在程序后面可能会被重新赋值，则使用 let。

要向常量或变量赋值，我们使用 = 运算符。

此示例展示了如何声明一个名为 name 的变量，并将字符串字面量 'Alexa' 赋值给它：

```javascript
const name = 'Alexa'; // This won't be assigned to another
=> string
```

此示例展示了如何声明变量 score 并将其赋值为数字字面量 0：

```javascript
let score = 0; // This value may change during the program
```

要查看变量的值，只需在控制台中输入它并按回车键。

```javascript
name
<- 'Alexa'
```

常量 name 现在的值是字符串字面量 Alexa，因此它的行为将完全相同。对 name 的任何引用都将如同你输入了该字符串字面量：

```
typeof name;
<< 'string'
```

这是处理长字符串或表达式的一种有用方法，因为它省去了我们反复输入它们的麻烦。

你甚至可以通过用逗号分隔它们来同时声明和赋值多个变量：

```
let x = 3, y = 4, z = 5;
```

使用 let 关键字声明的变量可以在程序后面的某个时间点重新赋值为另一个值。只需将其设置为新值即可。例如，我们将 score 变量更新为值 5，如下所示：

```
score = 5;
```

相比之下，使用 const 意味着你不能将变量重新赋值为另一个值。这意味着如果变量被赋值为原始数据类型，则该值不能更改，如果你尝试更改，将导致错误：

```
const name = 'Alexa';
name = 'Siri';
<< TypeError: Assignment to constant variable.
```

如果变量引用的是非原始数据类型，例如数组、函数或对象，那么使用 const 也不会使其不可变。这意味着对象内部的底层数据*可以*更改（称为**变异**对象）。我们可以在下面的示例中看到这一点：

```javascript
const name = { value: 'Alexa' }; // an object
name.value = 'Siri'; // change the value
<- 'Siri'
```

如果你不太理解本示例中使用的表示法，请不要担心。我们将在第 5 章中介绍它。需要注意的是，变量 name 引用的对象的 value 属性已从 Alexa 更改为 Siri。

这突出了一个重要点。即使你使用 const 声明变量，非原始数据类型在程序后面仍然可能被变异。

使用 const 可以防止你将变量重新赋值给另一个对象，因为这会产生错误，如下所示：

```javascript
// declare object
const name = { value: 'Alexa' };

// attempt to reassign to another object
name = { value: 'Siri' }
<- TypeError: Assignment to constant variable.
```

使用 const 可能看起来是一种限制，但实际上，如果变量的赋值不能更改，它有助于使你的程序更具可预测性。出于这个原因，你应该尽量使用 const 来声明大多数变量。这有助于避免由赋值的意外更改引起的任何错误。

## var 发生了什么？

在 ES6 之前的 JavaScript 版本中，变量是使用关键字 var 声明的。以下代码展示了如何声明一个名为 number 的变量并将其赋值为 2：

```
var number = 2;
```

这与使用 let 的工作方式大致相同。主要区别在于，使用 let 和 const 声明的变量具有块级作用域，将在下面更详细地讨论。它们还防止你通过赋值来覆盖任何内置方法（这通常不被推荐），而使用 var 则不会。

那么，为什么要在 ES6 中引入新关键字 let 呢？为什么不直接更改 var 的行为呢？

请记住，JavaScript 语言的核心原则之一是必须保持向后兼容性。这意味着 var 的行为必须保持一致，因此不能在 ES6 中随意更改。出于这个原因，引入了新关键字 let。

不过，你应该了解 var，因为你会在网络上的旧代码示例中经常看到它被用来声明变量。

## 作用域

使用 const 和 let 声明变量意味着它们是块级作用域的，因此它们的值仅存在于声明它们的块内。

作用域是编程中的一个重要概念。它指的是常量或变量在程序中可访问的位置。程序中经常提到的两种常见作用域是：全局作用域和局部作用域。

### 全局作用域

在块之外声明的任何变量都被认为具有全局作用域。这意味着它在程序中任何地方都可访问。虽然这乍看之下似乎是个好主意，但不被视为良好实践。忍者程序员会尽量将全局变量的数量降到最低，因为任何同名变量都会发生冲突并可能相互覆盖彼此的值。这看起来可能不太可能发生，但在大型程序中当你忘记自己使用了哪些变量时，这种情况却非常常见。还有些约定是在不同情况下使用相同的变量名。在团队中编写代码时，或者如果你使用的代码库可能与你自己的某些代码使用相同的变量名时，这也可能成为问题。

### 局部作用域

在 ES6 中，块可以用于创建局部作用域。这意味着使用 let 或 const 在块内定义的任何变量仅在该块内可用，而不能在该块外访问。这被称为具有局部作用域，因为变量仅在块的局部区域可见。

如果不使用 let 或 const，变量将具有全局作用域并在块外可用。以下示例可以证明这一点，其中变量 a 可以根据它是在块内还是块外定义而拥有两个不同的值：

```
const a = 1;
{ const a = 3; a; }
<< 3
```

现在检查块外 a 的值：

```
a;
<< 1
```

在示例中，a 最初在块外全局定义并赋值为 1。这意味着它具有全局作用域，在块内和块外都可用。但随后 a 在局部块内使用 let 定义。这使其在块内具有局部作用域，值为 3，但在块外保留值 1。就所有实际目的而言，这两个 a 变量是不同的变量。

这里有另一个示例，我们定义一个全局变量，然后从块内将其覆盖：

```
let b = 2;
{ b = 4; b; }
<< 4
```

现在检查块外 b 的值：

```
b;
<< 4
```

在此示例中，b 在块外全局定义并赋值为 2。然后我们在块内将 b 的值重新赋值为 4，但没有使用 let。这意味着它仍然引用块外的全局变量，因此 b 的值在块内和块外是相同的，并且在全局被覆盖为值 4。

在下一个示例中，我们将从块内创建一个全局变量，该变量随后仍可从块外访问：

```
{ c = 5; c; }
<< 5
```

现在检查块外 c 的值：

```
c;
<< 5
```

在此示例中，c 在块内定义，但因为没有使用 let 或 const，它具有全局作用域，并且在块外也可用。





在上一个示例中，我们将在块内创建一个局部变量 d，该变量在块外不可访问：

```
{ const d = 6; d; }
<< 6
```

现在检查块外 d 的值：

```
d;
<< ReferenceError: d is not defined
```

在本示例中，d 在块内定义，但由于使用了 const，因此它具有局部作用域，且仅在块内可访问。当我们尝试在块外记录 d 的值时，会导致错误，因为 d 未在全局定义。

使用 let 或 const 声明变量可确保它们具有块作用域，并且始终使用它们来声明变量是一种良好实践。一般来说，如果代码中的值不太可能更改，则应使用 const 声明它，而 let 仅应用于存储在程序运行期间需要重新赋值的值。

## 命名常量和变量

命名常量和变量时，应尽量为其赋予能描述变量含义的合理名称；因此，answer 是比 x 更好的变量名。

常量和变量名可以由任何大写或小写字母、下划线 _ 或美元符号 $ 开头。它们也可以包含数字，但不能以数字开头。

以下是一些有效示例：

```
$name
_answer
firstName
last_name
address_line1
```

## 变量命名

以下划线开头的变量通常指私有属性和方法，因此最好不要在自己的变量名中遵循此约定。$ 字符也被流行的 jQuery 库使用，因此在变量名中使用它也可能会引起问题。

常量和变量名区分大小写，因此 ANSWER 与 Answer 和 answer 不同。

为常量和变量名使用多个单词时，有两种约定：

驼峰命名法以小写字母开头，然后每个新单词的首字母大写：

```
firstNameAndLastName
```

下划线命名法使用下划线分隔每个新单词：

```
first_name_and_last_name
```

JavaScript 的内置函数使用驼峰命名法，这可能是在代码中命名常量和变量时应遵循的最佳约定。最重要的是保持一致性。

## 直接赋值和按引用赋值

当你将原始值赋给变量时，所做的任何更改都会直接作用于该值：

```
const a = 1;
let b = a; // a = 1, b = 1
b = 2; // a = 1, b = 2
```

在上述示例中，a 引用原始数字 1。然后我们将 b 赋为与 a 相同的值。此时 a 和 b 的值均为 1。然后我们将 2 重新赋给 b，但 a 的值仍为 1。

但如果你将非原始值赋给变量，则是按引用进行的，因此随后所做的任何更改都会影响对该对象的所有引用：

```
const c = { value: 1 };
let d = c; // c.value = 1, d.value = 1
d.value = 2; // c.value = 2, d.value = 2
```

在上述示例中，对 d 的 value 属性的更改也会导致 c 的 value 属性发生变化。这是因为变量 c 和 d 都引用同一个对象，因此对其中任何一个的更改都会影响另一个。

## 字符串

字符串是字符的集合，例如字母和符号。我们可以通过在引号内写入一组字符来创建字符串字面量，如下所示：

```
'hello'
```

## 使用构造函数

你也可以使用以下构造函数创建字符串对象：

```
new String('hello')
<< (String: 'hello')
```

这将创建一个与字符串字面量 hello 相同的新字符串，尽管它会被归类为对象而非原始数据类型。出于这个原因，更倾向于使用字符串字面量表示法，更不用说使用字面量需要敲击的键更少了！

相同的字符串字面量也可以使用单引号创建：

```
'hello'
```

如果要在字符串字面量中使用双引号，则需要使用单引号将字符串括起来。如果要在字符串中使用撇号，则需要使用双引号将字符串括起来，否则撇号会终止字符串，导致错误：

```
'It's me' // causes an error
"It's me" // this works
```

另一种选择是转义引号。在撇号前放置一个反斜杠，使其在字符串内显示为撇号，而不是终止字符串：

```
'It\'s me'
```

### 反斜杠

反斜杠用于转义字符串中的特殊字符，例如：

- 单引号 \'
- 双引号 \"
- 行尾 \n
- 回车 \r
- 制表符 \t

如果要实际写入反斜杠，需要用另一个反斜杠对其进行转义：

```
"This is a backslash \\"
<< "This is a backslash \"
```

### 字符串属性和方法

原始数据类型和对象都有属性和方法。属性是关于对象或值的信息，而方法则对对象或值执行操作——要么更改它，要么告诉我们关于它的某些信息。

### 包装对象

从技术上讲，只有对象才有属性和方法。JavaScript 通过为原始数据类型创建包装对象来克服这一限制。这一切都在后台发生，因此就所有实际目的而言，原始数据类型似乎也具有属性和方法。

我们可以使用点表示法访问字符串的属性。这涉及写入一个点，后跟我们感兴趣的属性。例如，每个字符串都有一个 length 属性，用于告诉我们字符串中有多少个字符：

```
const name = 'Alexa'; // declare and assign a variable
<< 'Alexa'
```

```
name.length; // retrieve the name variable's length property
<< 5
```

如你所见，这告诉我们 name 常量中存储的字符串包含五个字符。

## 良好习惯

你可能已经注意到，我们在上面使用 const 关键字来声明变量。我们还在每行末尾使用了分号。严格来说，对于这些简短示例并非真正需要，但这是一种良好实践，我们将在本书的所有示例中都这样做。我鼓励你也这样做，以养成良好的习惯。相信我，到本书后面我们编写更大、更复杂的应用程序时，这会很有用。

访问原始数据类型属性的另一种表示法是方括号：

```
name['length']; // note the property name is in quote marks
<< 5
```

通常更常用点表示法，因为它需要敲击的键更少，尽管在本书后面我们会遇到一些情况，此时方括号表示法更可取。

原始数据类型的所有属性都是不可变的，这意味着它们无法更改。你可以尝试，但你的努力将是徒劳的：

```
name.length;
<< 5
name.length = 7; // try to change the length
<< 7
name.length; // check to see if it's changed
<< 5
```

方法是原始数据类型或对象可以执行的操作。要调用方法，我们使用点运算符 (.)，后跟方法名，然后是括号（这是区分属性和方法的有用方法——方法以括号结尾）。例如，我们可以使用 `toUpperCase()` 方法将字符串写成全大写字母：

```
name.toUpperCase();
<< 'ALEXA'
```

或者使用 `toLowerCase()` 方法，它会将我的名字写成全小写字母：

```
name.toLowerCase();
<< 'alexa'
```

如果想知道某个位置的字符是什么，可以使用 `charAt()` 方法：

```
name.charAt(1);
<< 'l'
```

这告诉我们字符 l 位于位置 1。如果你认为应该是 A，那是因为第一个字母被归类为位置 0（你会发现编程中计数通常从零开始！）。

如果要查找某个字符或子字符串在字符串中出现的位置，可以使用 `indexOf()` 方法：



```
name.indexOf('A');
<< 0
```

如果字符在字符串中不出现，将返回 -1：

```
name.indexOf('z');
<< -1
```

如果我们想要查找字符或子字符串的最后一次出现，可以使用 lastIndexOf() 方法：

```
name.lastIndexOf('a');
<< 4
```

如果我们只想知道字符串是否包含某个字符，那么 ES2016 提供了有用的 includes() 方法：

```
name.includes('a');
<< true
name.includes('z');
<< false
```

ES6 添加了一些方法来检查字符串是否以特定字符开头或结尾。

要检查字符串是否以某个字符开头，可以使用 startsWith() 方法。不过要注意，它区分大小写：

```
name.startsWith('A');
<< true
name.startsWith('a');
<< false
```

我们可以使用类似的 endsWith() 方法来检查字符串是否以特定字符结尾：

```
name.endsWith('A');
<< false

name.endsWith('a');
<< true
```

concat() 方法可用于将两个或多个字符串连接在一起：

```
'JavaScript'.concat('Ninja');
<< 'JavaScriptNinja'

'Hello'.concat(' ', 'World', '!');
<< 'Hello World!'
```

字符串连接的快捷方式是使用 + 运算符将两个字符串相加：

```
'Java' + 'Script' + ' ' + 'Ninja';
<< 'JavaScript Ninja'
```

trim() 方法将删除字符串开头和结尾的任何空白字符：

```
'   Hello World   '.trim(); // the space in the middle
// will be preserved
<< 'Hello World'

' \t\t JavaScript Ninja! \r\n'.trim(); // escaped tabs and
// carriage returns are also removed
<< 'JavaScript Ninja'
```

ES6 还引入了 repeat() 方法，它会将字符串重复指定的次数：

```
'Hello'.repeat(2);
<< 'HelloHello'
```

## 模板字面量

模板字面量是 ES6 引入的一种特殊字符串类型。模板字面量使用反引号字符 ` 来定界字符串，如下示例所示：

```
`Hello!` ;
```

这样做的优点是可以在字符串中同时使用两种类型的引号：

```
`She said, "It's Me!"`
```

它们还允许插值 JavaScript 代码。这意味着可以将 JavaScript 表达式插入字符串中，结果将显示在字符串输出中，如下示例所示：

```
const name = 'Siri';
`Hello ${ name }!`;
<< 'Hello Siri!'
```

```
const age = 39;
`I will be ${ age + 1 } next year`;
<< 'I will be 40 next year'
```

JavaScript 表达式放在带有 $ 字符的花括号内。然后对其进行求值，结果将作为字符串输出返回。

模板字面量还可以包含换行符，它们都将转换为换行符（\n）：

```
`This is the start ...

... and this is the end`
<< 'This is the start ...\n\n\n... and this is the
end'
```

如果要在模板字面量中放置反引号，则需要以通常方式对其进行转义，即使用反斜杠：

```
`This character, \`, is a backtick`
<< 'This character, `, is a backtick'
```

## 超能力字符串

模板字面量可以被视为超能力字符串，因为它们的行为与普通字符串字面量相同，但具有字符串插值的额外功能。因此，在 ES6 代码中看到使用反引号创建 *所有* 字符串并不罕见。

## 符号

符号作为 ES6 中的一种新原始值引入。它们可用于创建唯一值，这有助于避免任何命名冲突。

符号是唯一没有字面量形式的原始值。创建它们的唯一方法是使用 Symbol() 函数：

```
const uniqueID = Symbol();
```

建议在括号内添加符号的描述：

```
const uniqueID = Symbol('this is a unique ID');
```

因为符号是原始值，typeof 运算符应返回 symbol 类型：

```
typeof uniqueID;
<< 'symbol'
```

描述充当符号的字符串表示形式，并用于在控制台中记录符号，这对于调试很有用：

```
console.log(uniqueID);
<< Symbol(this is a unique ID)
```

可以使用 String() 函数手动访问描述：

```
String(uniqueID)
<< 'Symbol(this is a unique ID) '
```

如果在创建符号时使用 for() 方法，则两个变量可以指向同一个符号：

```
```javascript
const A = Symbol.for('shared symbol');
const B = Symbol.for('shared symbol');
```
```

现在变量 A 和 B 都指向内存中的同一个符号。在这种情况下，描述 shared symbol 也充当符号的共享标识符。

符号的主要用例是作为对象属性键，这将在第 5 章中介绍。符号的唯一性意味着，如果属性名是符号，则任何属性名称都不可能相互冲突。5

## 数字

数字可以是整数（整数，如 3）或浮点数（通常简称为“小数”或“浮点数”，如 3.14159）。以下是数字字面量的几个示例：

```
```javascript
typeof 42; // integer
<< 'number'

typeof 3.14159; // floating point decimal
<< 'number'
```
```

如上示例所示，JavaScript 不区分整数和浮点小数——它们都被赋予 number 类型，这与大多数其他编程语言的做法不同。这种行为在 ECMAScript 规范中有规定，但 ES6 提供了一个名为 Number.isInteger() 的实用方法，可用于检查数字是否为整数：

```
```javascript
Number.isInteger(42);
<< true
```
```

```
Number.isInteger(3.142);
<< false
```

## 数字的构造函数

与字符串一样，数字也有构造函数：

```
new Number(3)
<< [Number: 3]
```

这比直接写数字 3（称为数字字面量）要冗长得多，因此建议继续使用数字字面量。

## 八进制和十六进制数字

如果数字以 0x 开头，则被视为十六进制（基数 16）表示法：

```
0xAF; // A represents 10, F represents 15
<< 175
```

十六进制或“hex”数字常用于 Web 上的颜色代码⁶。

ES6 现在支持八进制字面量：如果数字以零开头，后跟字母 o，则被视为八进制（基数 8）表示法：

```
0o47; // 4 eights and 7 units
<< 39
```

ES6 还支持二进制字面量：如果数字以零开头，后跟字母 b，则被视为二进制（基数 2）表示法：

```
0b1010; // 1 eight, 0 fours, 1 two and 0 units
<< 10
```

## 指数表示法

数字也可以用指数表示法表示，这是“乘以 10 的 n 次方”的简写（你可能听说过这被称为“科学计数法”或“标准形式”）。以下是一些示例：

```
1e6; // means 1 multiplied by 10 to the power 6 (a million)
<< 1000000
2E3; // 2 multiplied by 10^3 (two thousand)
<< 2000
```

可以使用负指数值来创建小数值：

```
2.5e-3; // means 2.5 multiplied by 10 to the power -3
<< 0.0025
```

## 数字方法

数字也有一些内置方法，但在对整数数字字面量使用点表示法时需要小心，因为 JavaScript 会将点与小数点混淆。不过不用担心，有几种方法可以处理这个问题，我们将使用 toExponential() 方法来演示；该方法以指数表示法返回数字的字符串形式。

使用两个点：

```
5..toExponential();
<< "5e+0"
```

在点前加一个空格：

```
5 .toExponential(); << "5e+0"
```

始终将整数写成小数形式：

```
5.0.toExponential(); << "5e+0"
```

将整数放在括号中：

```
(5).toExponential(); << "5e+0"
```

将数字赋给常量：

```
const number = 5;
<< 5
number.toExponential();
<< "5e+0"
```

现在让我们来看看另外几个数字方法。

toFixed() 方法将数字四舍五入到固定的小数位数：

```
const PI = 3.1415926;
<< undefined
PI.toFixed(3); // only one dot is needed when using
// constants or variables
```



```
<< "3.142"
```

请注意，该值作为字符串返回，而不是数字。

toPrecision() 方法将数字四舍五入到固定数位的有效数字，结果同样作为字符串返回（并且通常使用指数记数法）：

```
325678..toPrecision(2);
<< "3.3e+5"
2.459.toPrecision(2);
<< "2.5"
```

## 算术运算

JavaScript 中可以执行所有常见的算术运算。

### 加法：

```
5 + 4.3;
<< 9.3
```

### 减法：

```
6 - 11;
<< -5
```

### 乘法：

```
6 * 7;
<< 42
```

### 除法：

```
3/7;
<< 0.42857142857142855
```

### 幂运算：

```
2**3; // introduced in ES2017
<< 8
```

你也可以使用 % 运算符计算除法的余数：

```
23%6; // the same as asking "what is the remainder when 23 is divided by 6"
<< 5
```

这与模运算类似，但不完全相同。这是因为结果始终与第一个数字的符号相同：

```
-4%3; // -4 modulo 3 would be 2
<< -1
```

## 更改变量的值

如果变量已被赋予数值，可以使用以下操作增加其值：

```
let points = 0; // initialize points score to zero
<< 0
points = points + 10;
<< 10
```

这将使 points 变量中保存的值增加 10。

这样做的简写形式是使用复合赋值运算符 +=

```
points += 10;
<< 20
```

前一节中的所有运算符都有对应的复合赋值运算符：

```
points -= 5; // decreases points by 5
<< 15
points *= 2; // doubles points
<< 30
points /= 3; // divides value of points by 3
<< 10
points %= 7; // changes the value of points to the remainder
// if its current value is divided by 7
<< 3
```

### 递增值

如果只想将值递增 1，可以使用 ++ 运算符。它可以放在变量前面或后面：

```
let points = 5;
points++
<< 6
```

那么将 ++ 运算符放在变量前面或后面有什么区别呢？主要区别在于操作返回的值。这两种操作都会将 points 变量的值增加 1，但 points++ 会先返回原始值，然后再增加 1；而 ++points 会先增加 1，然后返回新值：

```
points++; // will return 6, then increase points to 7
<< 6
++points; // will increase points to 8, then return it
<< 8
```

还有一个 -- 运算符，工作方式相同：

```
points--; // returns 8, but has decreased points to 7
<< 8
--points; // decreases points to 6, then returns that value
<< 6
```

## 无穷大

Infinity 是 JavaScript 中的一个特殊错误值，用于表示语言无法处理的任何过大的数字。JavaScript 可以处理的最大数字是 1.7976931348623157e+308：

```
1e308; // 1 with 308 zeroes!
<< 1e308
2e308; // too big!
<< Infinity
```

还有一个 -Infinity 值，用于低于 -1.7976931348623157e+308 的负数：

```
-1e309;
<< -Infinity
```

Infinity 的值也可以通过除以零获得：

```
1/0;
<< Infinity
```

JavaScript 可以处理的最小数字是 5e-324。低于此值的任何内容都会求值为 5e-324 或零：

```
5e-324; // zero point (324 zeros) five
<< 5e-324

3e-325;
<< 5e-324

2e-325;
<< 0
```

## NaN

NaN 是一个错误值，是 "Not a Number" 的缩写。当尝试执行某个操作且结果不是数值时使用它，例如，如果你尝试将字符串乘以数字：

```
'hello' * 5;
<< NaN
```

然而，typeof 运算符返回的结果颇具讽刺意味：

```
typeof NaN; // when is a number not a number?!!?
<< 'number'
```

## 检查值是否为数字

你可以使用 Number.isFinite() 方法检查一个值是否是可用的数字。如果该值是数字，且不是 Infinity、-Infinity 或 NaN，则返回 true：

```
Number.isFinite(1/0);
<< false

Number.isFinite(-Infinity);
<< false

Number.isFinite(NaN);
<< false

Number.isFinite(42);
<< true
```

## 类型强制转换

当运算符的操作数类型不同时，会发生类型强制转换。在这种情况下，JavaScript 会尝试将一个操作数转换为另一个操作数类型的等效值。例如，如果你尝试将字符串和数字相乘，JavaScript 会尝试将字符串强制转换为数字：

```
'2' * 8;
<< 16
```

这可能看起来很有用，但该过程并不总是逻辑或一致的，并可能引起很多混淆。例如，如果你尝试将字符串和数字相加，JavaScript 会将数字转换为字符串，然后将两个字符串连接在一起：

```
'2' + 8;
<< '28'
```

这会使你在代码中发现类型错误变得困难。最好的方法是尽可能明确你正在使用的值的类型。如果你需要更改类型，请手动完成，而不是依赖类型强制转换来为你完成。

## JavaScript 是弱类型语言

JavaScript 被称为 **弱类型** 或 **松散类型** 语言。这意味着在声明变量时，你不需要显式指定变量的数据类型。这可能导致代码中出现意外行为和难以查找的错误，特别是在后台发生类型强制转换时。

像 Java 或 Swift 这样的 **强类型** 语言要求在声明变量时指定变量的类型。尝试使用错误的数据类型会导致错误。

TypeScript 是由 Microsoft 维护的 JavaScript 开源超集。它提供了在声明变量时显式指定变量类型的选项，实际上使其成为 JavaScript 的强类型版本。它还添加了一些额外功能，旨在使在 JavaScript 中构建大型应用程序更加容易。程序使用 TypeScript 编写，然后转译为 JavaScript。

## 在字符串和数字之间转换

我们可以使用多种方法将数字转换为字符串，反之亦然。

### 将字符串转换为数字

将字符串转换为数字的最佳方法是使用 Number 方法。这将把数字的字符串形式转换为实际数字：

```
Number('23');
<< 23
```

这是将字符串转换为数字的首选方法，因为它避免了后台的类型强制转换。转换也是显式的，并清楚地表明正在做什么。

如果字符串无法转换为数字，则返回 NaN：

```
Number('hello');
<< NaN
```

还有一些技巧可以用来将字符串转换为数字，它们使用类型强制转换。例如，我们可以将数值字符串乘以 1，这会将其强制转换为数字：

```
const answer = '5' * 1;
<< 5
typeof answer;
<< "number"
```

另一个技巧是简单地在其前面放置 + 运算符：

```
const answer = +'5';
<< 5
typeof answer;
<< 'number'
```

这些方法非常 hacky，不推荐使用，但你可能会在代码示例中不时看到它们。

### 将数字转换为字符串

将数字转换为字符串的首选方法是使用 String 函数：

```
String(3);
<< '3'
```

你也可以通过“添加”一个空字符串来使用类型强制转换，但这不推荐：

```
3 + '';
<< '3'
```

另一个选项是使用 toString() 方法：

```
10..toString();
<< '10'
```

这也可以用来更改数字的进制。例如，如果你想将数字 10 写成二进制（基数为二），可以这样写：

```
10..toString(2);
<< '1010'
```

你可以进制到 36，但在基数 10 之后，字母用于表示数字：

```
28101..toString(36) // a million in base 36
<< 'lol'
```

### 解析数字

还有一个名为 parseInt() 的有用函数，可用于将数值的字符串表示形式转换回数字。你可以指定要转换的数字的基数，例如：

```
parseInt('1010',2); // converts from binary, back to decimal
<< 10

parseInt('omg',36);
<< 31912

parseInt('23',10);
<< 23
```

如果字符串以数字开头，parseInt 函数将使用该数字并忽略之后的任何字母：

```
const address = '221B Baker Street';
parseInt(address, 10)
<< 221
```

这与 Number 函数不同，后者返回 NaN：

```
Number(address);
<< NaN
```

如果将 parseInt 与小数一起使用，它将删除小数点后的所有内容：



parseInt('2.4', 10);
<< 2

请注意，不要认为这会将数字四舍五入到最接近的整数；它只是删除小数点后的部分，如本示例所示：

```
parseInt('2.9', 10);
<< 2
```

还有名为 parseFloat() 的类似函数，可将字符串转换为浮点小数：

```
parseFloat('2.9', 10);
<< 2.9
```

## Undefined

Undefined 是未赋值变量的值。我们在本章前面已经看到过它的用法，当时变量在未赋值的情况下被声明。如果对象的属性不存在或函数缺少参数，也可能出现这种情况。基本上，这是 JavaScript 表达“我找不到此值的值”的方式。

## Null

Null 表示“无值”。可以将其视为 JavaScript 使用的占位符，用来表达“这里应该有一个值，但目前没有。”

如果这让你想起了 undefined，那是因为它们都是“非值”值，意味着它们相似，但行为略有不同。例如，如果你尝试对它们进行求和：

```
10 + null; // null behaves like zero
<< 10

10 + undefined; // undefined is not a number
<< NaN
```

null 被强制转换为 0，从而使求和成为可能，而 undefined 被强制转换为 NaN，使得求和无法执行。

一般来说，值倾向于由 JavaScript 设置为 undefined，而值通常由程序员手动设置为 null。

## Booleans

只有两个布尔值：true 和 false。它们以英国数学家乔治·布尔（George Boole）命名，他曾从事代数逻辑领域的工作。布尔值是构成计算机程序的逻辑语句的基础。JavaScript 中的每个值都有一个布尔值，且大多数值都为 true（这些值称为 truthy 值）。

要查找某事物的布尔值，可以像这样使用 Boolean 函数：

```
Boolean('hello');
<< true

Boolean(42);
<< true

Boolean(0);
<< false
```

只有 9 个值始终为 false，这些值称为 falsy 值：

- "" // 双引号空字符串字面量
- '' // 单引号空字符串字面量
- `` ` `` // 空模板字面量
- 0
- -0 // JavaScript 认为其与 0 不同！
- NaN
- false
- null
- undefined

## Truthy? Falsy?

空字符串和零被视为 falsy 这一事实有时会带来问题，尤其是因为大多数其他编程语言的行为方式不同。出于这个原因，忍者程序员在处理可能为零的数字或空字符串时需要格外小心。

## Logical Operators

逻辑运算符可用于任何原始值或对象。结果取决于值是被视为 truthy 还是 falsy。

### ! (Logical NOT)

将 ! 运算符放在值前面会将其转换为布尔值并返回相反的值。因此 truthy 值将返回 false，falsy 值将返回 true。这称为否定：

```
!true; // negating true returns false
<< false

!0; // 0 is falsy, so negating it returns true
<< true
```

可以使用双重否定 (!!) 来判断值是 truthy 还是 falsy（这是使用我们之前使用的 Boolean 函数的快捷方式，因为你实际上是在否定否定）：

```
!!'';
<< false

!!"hello";
<< true

!!3;
<< true

!!NaN;
<< false

!!"false";
<< true

!!'0';
<< true
```

### && (Logical AND)

想象一家夜总会，只有穿鞋 *和* 年满 18 岁的人才能进入。这是逻辑 AND 条件的示例：任何进入夜总会的人都必须在被允许进入之前同时满足两个条件。

逻辑 AND 运算符作用于两个或多个值（操作数），并且只有当所有操作数都是 truthy 时才会求值为 true。如果所有值都为 true，则返回的值是最后一个 truthy 值；如果至少有一个值为 false，则返回第一个 falsy 值：

```
'shoes' && 18; // both values are truthy
<< 18

'shoes' && 0; // returns 0 because it is falsy
<< 0
```

### || (Logical OR)

现在想象夜总会放宽了规则，允许穿鞋 *或* 年满 18 岁的人进入。这意味着他们只需满足一条规则即可被允许进入。这是逻辑 OR 条件的示例。

逻辑 OR 运算符也作用于两个或多个操作数，但如果 *任何* 操作数为 true，则求值为 true，因此只有当两个操作数都是 falsy 时才会求值为 false。如果有任何值为 true，则返回的值是 *第一个* truthy 值；如果所有值都为 false，则返回 *最后一个* falsy 值：

```
'shoes' || 0;
<< 'shoes'

NaN || undefined; // both NaN and undefined are falsy, so
// undefined will be returned
<< undefined
```

## Lazy Evaluation

还记得去夜总会的人必须穿鞋 *和* 年满 21 岁的规则吗？如果保安发现某人没穿鞋，那就没必要要求其出示身份证来检查年龄了，反正他们也进不去。

规则放宽后，穿鞋 *或* 年满 18 岁的人可以进入。如果有人穿鞋到达，保安就无需检查其年龄，因为只需满足一个条件即可。

这些是惰性求值的示例——你只检查满足条件所需的最少数量的标准。JavaScript 在处理逻辑 AND 和 OR 运算符时也会执行类似任务并使用惰性求值。这意味着一旦结果明确，它就会停止对任何后续操作数的求值。

例如，对于逻辑 AND 表达式为 true，所有操作数都必须为 true；如果其中任何一个为 false，就没有必要检查后续操作数，因为结果仍然是 false。同样，对于逻辑 OR 为 true，只有一个操作数需要为 true；因此，一旦某个操作数被求值为 true，结果就会作为 true 返回，任何后续操作数都不会被检查，因为结果已无关紧要。

当操作数用于赋值时，可以看到这种用法的示例。你必须意识到，有些赋值可能不会发生，因为 JavaScript 不会费心去对所有操作数求值。

下面的示例中可以看到这一点：

```
let a = 0; // declare the variable a and assign the value of 0
<< 0

false && (a = 1); // (a = 1) is truthy, but it won't be evaluated, since the first operand is false
<< false

a // the value of a is still 0
<< 0

false || (a = 1); // this will evaluate both operands, so a will be assigned the value of 1, which is returned
<< 1
```

## Bitwise Operators

位运算符作用于 32 位整数操作数。这些是用二进制（基数为二）编写的数字，由仅由 0 和 1 组成的 32 位数字构成。以下是一些示例：

```
5 is written as 00000000000000000000000000000101
100 is written as 00000000000000000000000001100100
15 is written as 00000000000000000000000000000111
```

JavaScript 会将与位运算符一起使用的任何值转换为 32 位整数，然后执行操作。然后它将其转换回基数为 10 的整数以显示返回值。

位运算符通常仅用于低级编程任务或需要多个开关状态的应用程序。它们不太可能被频繁使用，但此处为了完整性而包含。

### Bitwise NOT

位非运算符 ~ 会将数字转换为 32 位整数，然后将所有 1 更改为 0，将所有 0 更改为 1。然后它将新值作为整数返回。

例如，2476 可以表示为：

```
00000000000000000000001001010100
```

它将更改为：

```
11111111111111111111110110101011
```

这是 4294964819，但结果实际上使用负值，如代码所示：

```
~2476;
<< -2477
```

这意味着在大多数情况下，此运算符将返回一个整数，该整数与原始操作数相加得到 -1。

### Bitwise AND

位与运算符 & 会将两个数字都转换为二进制，并返回一个数字，该数字在二进制中对两个操作数的相应位都为 1 的每个位置都有 1。以下是示例：

```
12 & 10; // in binary this is 1100 & 1010, so only
// the first digit is 1 in both cases. This returns 1000, which
// is 8 in binary
<< 8
```

### Bitwise OR

还有位或运算符 |，它会将两个数字都转换为二进制，并返回一个数字，该数字在二进制中对任一操作数的相应位为 1 的每个位置都有 1。以下是示例：

```
12 | 10; // in binary this is 1100 | 1010, so the first
// 3 digits contain a 1, returning 1110, which is 14 in binary
<< 14
```

### Bitwise XOR

另一种操作是位异或运算符 ^，代表“异或”（eXclusive OR）。它会将两个数字都转换为二进制，并返回一个数字，该数字在二进制中对任一操作数的相应位为 1 但不同时为 1 的每个位置都有 1。以下是示例：

```
12 ^ 10; // in binary this is 1100 ^ 1010, so only the
// second and third digits are exclusively 1s, so 0110 is
// returned, which is 6 in binary
<< 6
```





> **不要使用 ^ 来表示指数**
>
> ^ 字符常被用作指数的非正式表示法，因此在 JavaScript 编程时要小心不要错误地使用它。例如 2^3 不会返回 8。有一个专门的 Math 方法用于此操作，将在第 5 章中介绍，而 ES2016 引入了指数运算符 **，允许你将其写为 2**3。

当使用非整数值时，如果任一操作数为真值，则结果为 1；如果两个操作数均为真值或均为假值，则结果为 0：

```
1 ^ 0; // The first operand is truthy
<< 1

true ^ true; // if both operands are true then the result is
-> false
<< 0
```

## 位移运算符

位移运算符 << 和 >> 会将二进制表示向右或向左移动指定的位数，这实际上相当于将数字乘以或除以 2 的幂：

```
3 << 1; // multiply by 2
<< 6

16 >> 1; // divide by 2
<< 8

5 << 3; multiply by 2 cubed (8)
<< 40
```

有关位运算符的更多信息，可在 Mozilla Developer Network 上找到。10

## 比较

在编程时，我们经常需要比较值。JavaScript 提供了多种比较两个值的方法。

### 相等

还记得之前给变量赋值时吗？我们使用了 = 运算符，这看起来是测试两个值是否相等的合理选择。

不幸的是，我们不能使用它，因为它用于给变量赋值。例如，假设我们有一个名为 answer 的变量，想检查它是否等于 5，我们可能会尝试这样做：

```
const answer = 5;
<< 5
```

我们实际做的是将值 5 赋给变量 answer，实际上覆盖了之前的值！

检查相等的正确方法是使用双等号运算符 ==（称为“弱相等”）或三等号运算符 ===（称为“强相等”）。

### 弱相等

我们可以使用弱相等（或宽松相等）运算符 == 来检查 answer 是否实际上等于 5，如下所示：

```
answer == 5;
<< true
```

这看起来工作正常，但使用弱相等时不幸的是存在一些小问题：

```
answer == "5";
<< true
```

如你所见，当我们检查变量 answer 是否等于字符串 "5" 时，JavaScript 返回 true，但实际上 answer 等于数字 5。这是一个重要的区别，但当使用弱不等时，JavaScript 不会考虑数据类型，并在进行比较时尝试将两个值强制转换为相同类型。这可能会导致一些非常奇怪的结果：

```
"" == 0;
<< true

"" == "0";
<< false

false == "0";
<< true

"1" == true;
<< true

"2" == true;
<< false

"true" == true;
<< false

null == undefined;
<< true
```

如你所见，使用弱相等运算符时，一些实际上不相等的值往往会被报告为相等。

### 强相等

强相等（或严格相等）运算符 === 用于测试相等，但仅当且仅当两者数据类型相同时才返回 true：

```
answer === 5;
<< true
answer === '5';
<< false
null === undefined;
<< false
```

如你所见，强相等报告变量 answer 是数字 5，而不是字符串 "5"。它还正确地报告 null 和 undefined 是两个不同的值。

### 强相等的一个特例

强相等产生的唯一奇怪结果是：

```
NaN == NaN;
<< false
```

NaN 是 JavaScript 中唯一不等于自身的值！为了处理这种情况，有一个名为 Number.isNaN() 的特殊 Number 方法来测试它：

```
Number.isNaN(NaN);
<< true

Number.isNaN(5);
<< false
```

Number.isNaN() 方法是 ES6 中的新方法，用于替换全局 isNaN() 方法。这个旧方法有个不幸的特性：它不仅会将 NaN 本身报告为 NaN，还会将字符串报告为 NaN，如下例所示：

```
isNaN('hello');
<< true
```

这是因为我们的老对头——类型强制转换！该函数首先尝试将字符串转换为数字，而不包含数字的字符串会被转换为 NaN：

```
Number('hello');
<< NaN
```

因此，检查一个值是否为 NaN 时应始终使用新的 Number.isNaN() 方法。

JavaScript 忍者在测试两个值是否相等时应始终使用强相等。这将避免由 JavaScript 的类型强制转换引起的问题。

如果你想检查由字符串表示的数字是否等于一个数字，你应该显式地将其转换为数字，而不是依赖后台发生的类型强制转换：

```
Number('5') == 5
<< true
```

在检查表单中输入的值时，这会很有用，因为这些值通常总是作为字符串提交。

### 不相等

我们可以使用不相等运算符来检查两个值是否*不*相等。有弱不相等运算符 != 和强不相等运算符 !==。它们的工作方式与弱相等和强相等运算符类似：

```
16 != '16'; // type coercion makes these equal
<< false

16 !== '16';
<< true
```

与相等一样，忍者程序员应使用强不相等运算符，因为这将提供不受类型强制转换影响的更可靠结果。

### 大于和小于

我们可以使用 > 运算符来检查一个值是否大于另一个值：

```
8 > 4;
<< true
```

你也可以以类似的方式使用“小于”< 运算符：

```
8 < 4;
<< false
```

如果你想检查一个值是否*大于或等于*另一个值，可以使用 >= 运算符：

```
8 >= 4;
<< true
8 >= 8;
<< true
```

但要小心，相等性测试的工作方式与弱相等运算符相同：

```
8 >= '8';
<< true
```

如你所见，类型强制转换意味着字符串可能与数字混淆。不幸的是，没有“强”大于或等于运算符，因此避免类型强制转换的替代方法是将大于运算符、逻辑 OR 和强相等组合使用：

```
8 > 8 || 8 === 8;
<< true
8 > '8' || 8 === '8';
<< false
```

还有一个类似的“小于或等于”运算符：

```
-1 <= 1;
<< true
-1 <= -1;
<< true
```

这些运算符也可用于字符串，字符串将按字母顺序排列，以检查一个字符串是否“小于”另一个字符串：

```javascript
'apples' < 'bananas';
>> true
```

不过要小心，结果区分大小写，大写字母被认为“小于”小写字母：

```javascript
'apples' < 'Bananas';
>> false
```

## Quiz 忍者项目

既然我们已经学完本章，是时候在我们的 Quiz 忍者项目中实践所学内容了。

由于本章我们一直在学习 JavaScript，我们将在 main.js 文件中添加一些代码。打开该文件并添加以下行：

```javascript
const question = "What is Superman's real name?"
const answer = prompt(question);
alert(`You answered ${answer}`);
```

现在让我们逐行查看这段代码，看看发生了什么：

```javascript
const question = "What is Superman's real name?";
```

这声明了一个名为 question 的变量，并将字符串 What is Superman's real name? 赋给它。

接下来，我们需要使用提示对话框询问 question 变量中存储的问题：

```
const answer = prompt(question);
```

提示对话框允许玩家输入响应，然后将其存储在被赋值的变量中，在此例中为 answer。

最后，我们使用警告对话框显示玩家的答案，使用字符串插值将 answer 的值插入在警告框中显示的模板字面量中：

```
alert(`You answered ${answer}`);
```

这会向玩家显示他们提供的答案。在下一章中，我们将探讨如何检查答案是否正确。

在浏览器中打开 index.html 文件来尝试玩这个测验。它应该看起来有点像下面的截图。





![](img/e25e4472c1fc278a7ec6b680e8bc627d_104_0.png)

### 2-1. 让我们来玩 Quiz Ninja！

你也可以在 CodePen 11 上查看实时示例。

这是使用提示框和警告对话框，以及用于存储响应的变量来与用户创建交互性的一个好示例。

## 章节总结

- 注释会被程序忽略，但能让你的程序更易于阅读和理解
- 数据类型是所有 JavaScript 程序的基本构建块。
- 有六种原始数据类型：字符串、符号、数字、布尔值、undefined 和 null。
- 非原始数据类型，例如数组、函数和对象，它们的类型都是 object。
- 变量指向存储在内存中的值，并使用 const 或 let 关键字声明。
- 值使用 = 运算符赋给变量。
- 字符串和数字具有各种属性和方法，可提供关于它们的信息。
- 符号是唯一的、不可变的值。
- 布尔值要么是 true，要么是 false。
- JavaScript 中只有七个值为 false，这些值被称为 falsy 值。
- 数据类型可以转换为其他数据类型。
- 类型强制转换是指 JavaScript 尝试将值转换为另一种数据类型以执行操作。
- 逻辑运算符可用于检查复合语句是否为 true 或 false。
- 值可以相互比较，以查看它们是否相等、大于或小于其他值。

在下一章中，我们将探讨数据结构、逻辑和循环。

# 第 3 章

## 数组、逻辑和循环

在本章中，我们将探讨 JavaScript 中用于存储值列表的一些数据结构。这些被称为数组、集合和映射。我们还将探讨允许我们控制程序流程的逻辑语句，以及允许我们反复执行代码块的循环。

本章将涵盖以下主题：

- 数组字面量
- 向数组添加和删除值
- 数组方法
- 集合
- 映射
- if 和 else 语句
- switch 语句
- while 循环
- do ... while 循环
- for 循环
- 遍历集合
- 项目 — 我们将使用数组、循环和逻辑在测验中提出多个问题

## 数组

数组是有序的值列表。要创建数组字面量，只需写一对方括号：

```
const myArray = [];
<< []
```

你也可以使用数组构造函数：

```
const myArray = new Array();
<< []
```

这两者都会生成一个空数组对象，但出于各种原因¹，最好坚持使用数组字面量……而且它们需要敲击的字符更少！

数组不是原始值，而是一个特殊的内置对象，当我们使用 typeof 运算符时可以看到：

1. http://stackoverflow.com/questions/885156/whats-wrong-with-var-x-new-array

```
typeof []
<< 'object'
```

你可以在 SitePoint 2 上阅读更多关于创建和操作数组的内容。

### 初始化数组

我们可以使用以下代码创建一个名为 heroes 的空数组字面量：

```
const heroes = [];
```

我们可以使用以下代码查找 heroes 数组中元素 0 的值：

```
heroes[0]
<< undefined
```

要访问数组中的特定值，我们在方括号中写出其在数组中的位置（这称为其索引）。如果数组中的元素为空，则返回 undefined。

### 向数组添加值

要将字符串 Superman 放入 heroes 数组的第一个元素中，我们可以将其赋给元素 0，如下所示：

```
heroes[0] = 'Superman';
```

数组中的每个项都可以像变量一样处理。你可以使用赋值运算符 = 更改值。例如，我们可以将 heroes 数组中第一个项的值更改为 Batman：

```
heroes[0] = 'Batman';
```

我们可以通过将值赋给其他索引来向数组添加更多值：

```
heroes[1] = 'Wonder Woman';
heroes[2] = 'Flash';
```

我们可以使用索引表示法向 heroes 数组的任何位置添加新项：

```
heroes[5] = 'Aquaman';
```

我们可以通过在控制台中键入其名称来查看 heroes 数组：

```
heroes;
<< [ 'Batman', 'Wonder Woman', 'Flash', undefined,
undefined, 'Aquaman' ]
```

这里我们可以看到，第六项（索引为 5）已被字符串 Aquaman 填充。这使得数组比之前更长，因此数组中所有其他未使用的槽位都由值 undefined 填充。

### 创建数组字面量

我们可以使用方括号创建一个已包含一些初始值的数组字面量，因此无需逐个添加值。这是一个示例：

```
const avengers = ['Captain America', 'Iron Man', 'Thor',
'Hulk'];
<< [ 'Captain America', 'Iron Man', 'Thor', 'Hulk' ]
```

你甚至不需要在数组中使用相同类型的项。这个数组包含各种不同的数据类型，以及一个空数组对象：

```
const mixedArray = [ null, 1, [], 'two', true ];
```

### 从数组中删除值

delete 运算符会从数组中删除一个项：

```
delete avengers[3];
<< true
```

如果我们查看 avengers 数组，可以看到第四个条目 'Hulk'（索引为 3）确实已被删除……但它已被值 undefined 替换：

```
avengers;
<< [ 'Captain America', 'Iron Man', 'Thor', undefined ]
```

要注意这一点，因为它甚至可能让经验丰富的程序员感到困惑。位置 3（Hulk）中的值已从数组中删除，但它所占用的空间仍然存在并包含值 undefined。这意味着数组仍然具有相同数量的元素，该位置仍可作为索引引用，但它只会返回 undefined：

```
avengers[3];
<< undefined
```

### 数组解构

数组解构是将值从数组中取出并将其作为单独值呈现的概念。

解构允许我们同时使用数组赋予多个值：

```
const [x,y] = [1,2];
```

尽管赋值是使用数组进行的，但每个单独变量在数组之外独立存在。我们可以通过检查每个变量的值来看到这一点：

```
x
<< 1
y
<< 2
```

解构还为我们提供了一种交换两个变量值的整洁方法：

```
[x,y] = [y,x];
x
<< 2
y
<< 1
```

在 ES6 之前，必须使用临时变量才能达到相同的结果：

```
const temp = x;
x = y;
y = temp;
```

你可以在 SitePoint 3 上阅读更多关于解构的内容。

### 数组属性和方法

数组是 JavaScript 忍者工具箱中的强大武器，并具有一些有用的方法。为了演示这些方法，我们将使用与之前创建的类似的 avengers 数组。你需要通过在控制台中输入以下内容来创建对它的引用：

```
const avengers = ['Captain America', 'Iron Man', 'Thor',
'Hulk', 'Hawkeye', 'Black Widow'];
```

要查找数组的长度，我们可以使用 length 属性：

```
avengers.length;
<< 6
```

length 属性可以作为索引的一部分来查找数组中的最后一项：

```
avengers[avengers.length - 1];
<< 'Black Widow'
```

请注意，我们需要从 length 属性中减去 1。这是因为索引从 0 开始，因此数组中的最后一项的索引将比数组的长度少 1。

length 属性是可变的，这意味着你可以手动更改它：

```
avengers.length = 8;
<< 8

avengers
<< ['Captain America', 'Iron Man', 'Thor', 'Hulk',
'Hawkeye', 'Black Widow', undefined, undefined]
```

如你所见，如果你使数组变长，额外的槽位将用 undefined 填充：

```
avengers.length = 3
<< 3

avengers
<< [ 'Captain America', 'Iron Man', 'Thor' ]
```

如果你使数组比当前长度更短，所有额外元素将被完全删除。

### Pop、Push、Shift 和 Unshift

要从数组中删除最后一项，我们可以使用 pop() 方法：

```
avengers.pop();
<< 'Thor'
```

该方法返回数组的最后一项，但数组不再包含该项。如果我们查看 avengers 数组，将看到它不再包含字符串 Thor：

```
avengers
<< [ 'Captain America', 'Iron Man' ]
```

shift() 方法的工作方式与 pop() 方法类似，但它删除数组中的第一项：

```
avengers.shift();
<< 'Captain America'
```

push() 方法将新值追加到数组末尾。




avengers.push('Thor');
// => 2

返回值是数组的新长度：

unshift() 方法与 push() 方法类似，但此方法将新项追加到数组的开头：

```javascript
avengers.unshift('Captain America');
// => 3
```

## 合并数组

concat() 方法可用于将一个数组与一个或多个数组合并：

```javascript
avengers.concat(['Hulk', 'Hawkeye', 'Black Widow']);
// => ['Captain America', 'Iron Man', 'Thor', 'Hulk',
// => 'Hawkeye', 'Black Widow']
```

请注意，这不会更改 avengers 数组，它只是创建一个合并两个数组的另一个数组。您可以使用赋值将 avengers 数组更新为此新数组：

```javascript
avengers = avengers.concat(['Hulk', 'Hawkeye', 'Black Widow']);
// => ['Captain America', 'Iron Man', 'Thor', 'Hulk',
// => 'Hawkeye', 'Black Widow']
```

现在，如果我们检查 avengers 数组的值，可以看到它现在包含字符串“Hulk”、“Hawkeye”和“Black Widow”：

```javascript
avengers
// => ['Captain America', 'Iron Man', 'Thor', 'Hulk',
// => 'Hawkeye', 'Black Widow']
```

另一种方法是使用 ES6 中添加的新扩展运算符。扩展运算符是三个点 ...，放置在数组前面，效果是展开该数组的元素。这可以用于展开两个数组的元素并将它们放在一起到一个新数组中，如下所示：

```javascript
avengers = [ ...avengers, ...['Hulk', 'Hawkeye', 'Black Widow'] ];
// => ['Captain America', 'Iron Man', 'Thor', 'Hulk',
// => 'Hawkeye', 'Black Widow']
```

在上面的示例中，扩展运算符用于 avengers 数组以及新数组字面量。这会展开每个数组中的所有值，从而允许将它们放入新数组中。

## join() 方法

join() 方法可用于将数组转换为由数组中所有项组成的字符串，项之间用逗号分隔：

```javascript
avengers.join();
// => 'Captain America, Iron Man, Thor, Hulk, Hawkeye,
// => Black Widow'
```

您可以通过在括号内放置其他分隔符来选择非逗号分隔符。让我们尝试使用和号：

```javascript
avengers.join(' & ');
// => 'Captain America & Iron Man & Thor &
// => Hulk & Hawkeye & Black Widow'
```

## 切片与拼接

slice() 方法创建一个子数组，实际上是从原始数组中切出一个切片，从一个位置开始到另一个位置结束。例如，如果我们想查找数组中的第 3 个和第 4 个项，将使用以下代码：

```javascript
avengers.slice(2, 4) // starts at the third item (index of 2)
// => and finishes at the fourth (the item with index 4 is not
// => included)
// => [ 'Thor', 'Hulk' ]
```

请注意，此操作是非破坏性的——数组中并未实际移除任何项，如我们查看 avengers 数组所见：

```javascript
avengers
// => [ 'Captain America', 'Iron Man', 'Thor', 'Hulk',
// => 'Hawkeye', 'Black Widow' ]
```

splice() 方法从数组中移除项，然后在原位置插入新项。例如，以下代码移除字符串 HulK 并将其替换为 Scarlett Witch：

```javascript
avengers.splice(3, 1, 'Scarlett Witch');
// => [ 'Hulk' ]
```

这是一个破坏性操作，因为它更改了数组的值，如下所示：

```javascript
avengers
// => ['Captain America', 'Iron Man', 'Thor', 'Scarlet
// => Witch', 'Hawkeye', 'Black Widow']
```

括号中的第一个数字告诉我们开始拼接的索引。在示例中，我们从索引 3 开始，即数组中的第四个项（Hulk）。第二个数字告诉我们要从数组中移除多少项。在示例中，这只是一项。此后的每个值都会插入到数组中其他项被移除的同一位置。在此示例中，字符串 Scarlett Witch 从第四个项开始插入到数组中。请注意，splice() 方法将从数组中移除的项作为子数组返回。因此，在示例中，它返回了数组 ['Hulk']。

splice() 方法还可用于在特定索引处向数组插入值而不移除任何项，只需指定移除零项即可：

```javascript
avengers.splice(4,0,'Quicksilver');
// => []
```

请注意，返回了一个空数组（因为未移除任何内容），但新值 Quicksilver 已插入到位置 4，如我们查看 avengers 数组所见：

```javascript
avengers
// => ['Captain America','Iron Man', 'Thor', 'Scarlet
// => Witch', 'Quicksilver', 'Hawkeye', 'Black Widow']
```

splice() 方法是一个特别灵活的方法，因为它可用于向数组插入或移除值。但请注意，splice() 是一个破坏性方法，这意味着它会永久更改数组。

我们之前看到，可以使用 delete 运算符从数组中移除一项。不幸的是，这会在其位置留下 undefined 值。如果您想完全移除一个值，可以使用 splice() 方法，长度为 1，且不指定要添加的任何值：

```javascript
avengers.splice(2,1); // will remove the item at index 2
// => (i.e. the third item in the array)
// => [ 'Thor' ]
```

如您所见，被移除的值将作为包含该值的数组返回。

如果我们现在查看 avengers 数组，可以看到字符串 Thor 已被完全移除：

```javascript
avengers;
// => ['Captain America', 'Iron Man', 'Scarlet Witch',
// => 'Quicksilver', 'Hawkeye', 'Black Widow']
```

## 反转

可以使用 reverse() 方法反转数组的顺序：

```javascript
avengers.reverse();
// => ['Black Widow', 'Hawkeye', 'Quicksilver', 'Scarlet
// => Witch', 'Iron Man', 'Captain America']
```

请注意，这会永久更改数组的顺序。

## 排序

可以使用 sort() 方法对数组进行排序：

```javascript
avengers.sort();
// => ['Black Widow', 'Captain America', 'Hawkeye', 'Iron
// => Man', 'Quicksilver', 'Scarlet Witch']
```

对于 String 对象，默认按字母顺序排序。请注意，这也会永久更改数组的顺序。

## 数字按字母顺序排序

数字也按字母顺序排序（即按第一个数字，而不是按数值排序），因此在尝试对数字数组排序时，9 会排在 10 之后：

```javascript
[5, 9, 10].sort();
// => [10, 5, 9]
```

可以使用回调来修复此问题，回调是一个作为参数传递给 sort() 方法的函数。

我们将在第 4 章中介绍如何做到这一点。

## 查找值是否在数组中

可以使用 indexOf() 方法查找数组中某个值的第一次出现，从而判断数组是否包含特定值。如果该项在数组中，它将返回该项第一次出现的索引：

```javascript
avengers.indexOf('Iron Man');
// => 3
```

如果该项不在数组中，它将返回 -1：

```javascript
avengers.indexOf('Thor');
// => -1
```

ES6 还引入了 includes() 方法。这将根据数组是否包含特定元素返回一个布尔值：

```javascript
avengers.includes('Iron Man');
// => true

avengers.includes('Thor');
// => false
```

您还可以添加一个额外参数，指示从哪个索引开始搜索：

```javascript
avengers.includes('Black Widow', 1); // will start the search from the second element in the array
// => false
```

## 多维数组

您甚至可以拥有一个数组的数组，称为多维数组。例如，这可以用于创建坐标系：

```javascript
const coordinates = [[1,3],[4,2]];
// => [[1,3],[4,2]]
```

要访问多维数组中的值，我们使用两个索引：一个用于引用项在外部数组中的位置，另一个用于引用其在内部数组中的位置：

```javascript
coordinates[0][0]; // The first value of the first array
// => 1

coordinates[1][0]; // The first value of the second array
// => 4

coordinates[0][1]; // The second value of the first array
// => 3

coordinates[1][1]; // The second value of the second array
// => 2
```

我们之前遇到的扩展运算符可用于扁平化多维数组。扁平化数组涉及移除所有嵌套数组，使所有值都在数组的同一级别。下面是一个扁平化数组的示例：

```javascript
const summer = ['Jun', 'Jul', 'Aug'];
const winter = ['Dec', 'Jan', 'Feb'];
const nested = [ summer, winter ];
// => [ [ 'Jun', 'Jul', 'Aug' ], [ 'Dec', 'Jan', 'Feb' ] ]

const flat = [...summer, ...winter];
// => [ 'Jun', 'Jul', 'Aug', 'Dec', 'Jan', 'Feb' ]
```

关于创建和操作数组的摘要可在 SitePoint⁴ 上找到。

## 集合

集合在 ES6 中被引入规范。集合是一个表示唯一值集合的数据结构，因此不能包含任何重复值。它们在概念上类似于数学集合⁵，尽管（至少目前）它们不包含数学集合运算，如并集、交集和笛卡尔积。

集合提供了一种有用的方式来跟踪数据，而无需检查是否有任何值被重复。检查特定值是否在集合中也很快且容易，如果使用数组，这可能是一个缓慢的操作。




## 创建集合

空集合是使用 new 运算符和 Set() 构造函数创建的：

```
const list = new Set();
```

编写本文时，没有用于创建集合的字面量表示法。

## 向集合添加值

可以使用 add 方法将值放入集合：

```
list.add(1);
<< Set { 1 }
```

通过重复调用 add() 方法可以向集合添加多个项目：

```
list.add(2).add(3).add(4);
<< Set { 1, 2, 3, 4 }
```

如果尝试添加集合中已包含的值，则该操作将被简单地忽略：

```
list.add(1);
<< Set { 1, 2, 3, 4 }
```

可以通过将多个值放在作为参数提供的数组中，一次性将多个值添加到集合：

```
const numbers = new Set([1, 2, 3]);
```

要查看集合的内容，只需输入引用它的变量名：

```
numbers
<< Set { 1, 2, 3 }
```

如果数组中有重复值，则它们在集合中只会出现一次：

```
const moreNumbers = new Set([7, 7, 7, 7, 7, 8, 8, 8, 9, 9]);
moreNumbers
<< Set { 7, 8, 9 }
```

这提供了一种在单个操作中从数组中消除任何重复值的便捷方式。

如果将字符串用作参数，则每个字符将作为单独的元素添加，重复字符将被忽略：

```
const letters = new Set('hello');
letters
<< Set { 'h', 'e', 'l', 'o' }
```

如果要添加单独的单词，需要使用 add() 方法：

```
const words = new
=> Set().add('the').add('quick').add('brown').add('fox')
words
<< Set { 'the', 'quick', 'brown', 'fox' }
```

所有非原始值，例如数组和对象，都被视为唯一值，即使它们包含相同的值。乍一看，这似乎允许重复值出现在集合中：

```
const arrays = new Set().add([1]).add([1]);

arrays
<< Set { [1], [1] }
```

这两个数组看起来可能相同，但被视为不同的对象。可以通过以下严格相等测试来查看：

```
[1] === [1];
<< false
```

向集合添加值时不使用类型强制转换，因此即使数字 2 已经是集合的元素，字符串 "2" 也会作为新条目添加：

```
const mixedTypes = new Set().add(2).add('2');

mixedTypes
<< Set { 2, '2' }
```

## 集合方法

可以使用 size() 方法查找集合中的值的数量：

```
const jla = new
=> Set().add('Superman').add('Batman').add('Wonder Woman');

jla
<< Set { 'Superman', 'Batman', 'Wonder Woman' }

jla.size();
<< 3
```

可以使用 has() 方法检查值是否在集合中。这将返回 true 或 false 的布尔值：

```
jla.has('Superman');
<< true

jla.has('Green Lantern');
<< false
```

集合使用的 has() 方法是一种非常高效的操作，比使用 includes() 或 indexOf() 方法检查值是否在数组中要快得多。

集合没有用于检查单个条目的索引表示法，因此你不能像这样查找集合中第一个元素的值：

```
jla[0]
<< undefined
```

## 从集合中删除值

可以使用 delete() 方法从集合中删除值。如果值已从集合中删除，则返回 true；如果值不在集合中且无法删除，则返回 false：

```
jla.delete('Superman');
<< true

jla.delete('Flash');
<< false
```

可以使用 clear() 方法从集合中删除所有值：

```
jla.clear();
```

```
jla
<< Set {}
jla.size
<< 0
```

## 将集合转换为数组

可以通过将集合连同 **展开运算符** 直接放在数组字面量中来将集合转换为数组。

为演示这一点，首先我们将创建一个包含三个项目的集合：

```
const shoppingSet = new
=> Set().add('Apples').add('Bananas').add('Beans');
shoppingSet
=> Set { 'Apples', 'Bananas', 'Beans' }
```

然后我们将其转换为数组：

```
const shoppingArray = [...shoppingSet]
shoppingArray
<< [ 'Apples', 'Bananas', 'Beans' ]
```

也可以使用 Array.from() 方法将集合转换为数组。以下代码将实现与使用上述展开运算符相同的结果：

```
const shoppingSet = new
=> Set().add('Apples').add('Bananas').add('Beans');
const shoppingArray = Array.from(shoppingSet);
```

通过将展开运算符的这种用法与将数组传递给 new Set() 构造函数的功能相结合，我们现在有一种方便的方法来创建删除任何重复值的数组副本：

```
const duplicate = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 9];
<< [ 3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 9 ]
const nonDuplicate = [...new Set(repeatedArray)];
<< [ 3, 1, 4, 5, 9, 2, 6 ]
```

## 弱集

当对象被添加到集合时，只要集合存在，它们就会被存储在那里，即使对原始对象的引用被删除。这在技术上称为对象被阻止垃圾回收，这可能导致内存泄漏。可以在以下示例中看到：

```
let array = [1, 2, 3];
const strong = new Set().add(array);
array = null; // remove reference to the original
strong
<< Set { [1, 2, 3] }
```

数组仍然存在于集合中，我们可以使用展开运算符获取数组的原始值：

```
array = [...strong][0];
array
<< [ 1, 2, 3 ]
```

## 内存泄漏

当程序保留对内存中无法再访问的值的引用时，就会发生内存泄漏。这意味着内存被用于存储程序不再需要的值，实际上浪费了系统资源。

内存泄漏会通过逐渐减少可用的总内存来引起问题，这可能导致程序甚至整个系统运行得更慢。

大多数现代编程语言（包括 JavaScript）都采用各种动态内存管理技术，例如垃圾回收，这是自动从内存中删除程序不再需要的项目的过程。有些语言，例如 C++，要求程序员手动管理内存，在项目用完后从内存中删除它们。

弱集通过垃圾回收任何对“已死对象”（即原始引用已被删除的对象）的引用来避免这种情况。

创建弱集的方法与创建集合相同，使用 new 运算符和 WeakSet() 构造函数：

```
const weak = new WeakSet();
```

只能将非原始数据类型添加到弱集中。尝试添加原始值将抛出类型错误：

```
weak.add(2)
<< TypeError: Invalid value used in weak set
```

除了这些限制之外，弱集的行为与常规集合相同，并具有以相同方式工作的 has()、add() 和 delete() 方法。

在下一个示例中，我们可以看到如果将数组添加到弱集中会发生什么：

```
const array = [1, 2, 3];
weak.add(array);
<< WeakSet {}
```

因为弱映射使用对对象的弱引用，所以它们无法访问包含的值列表。这使得示例中的返回值看起来像是弱集为空，但实际上并非如此。

我们可以使用 has() 方法确认它确实包含该数组对象：

```
weak.has(array);
<< true
```

我们可以使用 delete() 方法从弱集中删除数组：

```
weak.delete(array);
<< true
```

并再次使用 has() 方法检查它是否已被删除：

```
weak.has(array);
<< false
```

## 映射

映射是 ES6 规范中引入的另一种数据结构。它们是保存键值对列表的便捷方式，类似于其他编程语言中的“哈希”、“哈希表”或“字典”。

乍一看，映射似乎与 JavaScript 对象（第 5 章介绍）相似，但它们有一些显著的差异：

- 对象仅限于使用字符串作为键值，而映射可以使用任何数据类型作为键。
- 没有高效的方法来查找对象具有多少个键值对，而使用映射的 size 属性可以轻松做到这一点。
- 对象具有可调用的方法（参见第 5 章）和可用于创建继承链的原型（参见第 12 章），而映射仅专注于键值对的存储和检索。
- 对象的属性值可以直接访问，而映射限制你使用 get() 方法来检索任何值。

## 创建映射

可以使用 new 运算符和 Map() 构造函数创建空映射对象：

```
```javascript
const romanNumerals = new Map();
```
```

编写本文时，没有用于创建映射的字面量表示法。

## 向映射添加条目

可以使用 set() 方法将键值对添加到映射中。第一个值是键，第二个值是值：

```
```javascript
romanNumerals.set(1, 'I');
<< Map { 1 => 'I' }
```
```

返回值显示使用“哈希火箭”符号（=>）将键连接到值的映射。

可以通过一次性反复调用 set() 方法向集合添加多个项目：





## Map Methods

映射有点像字典，你可以根据键来查找值。要查找值，可以使用 get() 方法：

```
romanNumerals.get(4);
<< 'IV'
```

has() 方法可用于检查特定键是否存在于映射中。这将返回 true 或 false 的布尔值：

```
romanNumerals.has(5);
<< true

romanNumerals.has(10);
<< false
```

可以使用嵌套数组作为参数来创建包含多个值的映射：

```
const heroes = new Map([
['Clark Kent', 'Superman'],
['Bruce Wayne', 'Batman']
]);
```

可以通过查询 size 属性来查找映射中键值对的数量：

```
heroes.size
<< 2
```

## Removing Entries From Maps

delete() 方法可用于从映射中删除键值对。
如果值被删除，则返回布尔值 true；如果值不在映射中，则返回 false。要删除特定值，需要在括号中指定键：

```
heroes.delete('Clark Kent');
<< true

heroes.size
<< 1
```

clear() 方法将删除映射中的所有键值对：

```
heroes.clear();

heroes.size;
<< 0
```

## Converting Maps to Arrays

映射可以转换为键值对的嵌套数组，方式与集合类似；可以使用展开运算符：

```
[...romanNumerals]
<< [ [ 1, 'I' ], [ 2, 'II' ], [ 3, 'III' ], [ 4, 'IV' ], [ 5, 'V' ] ]
```

... 或使用 Array.from() 方法：

```
Array.from(romanNumerals)
<< [ [ 1, 'I' ], [ 2, 'II' ], [ 3, 'III' ], [ 4, 'IV' ], [ 5, 'V' ] ]
```

## Weak Maps

弱映射的工作方式与弱集相同。它们与映射相同，只是它们的键不能是原始类型，并且当对原始对象的引用被删除时，垃圾回收器会自动删除任何无效条目。

要创建弱映射，需要使用 new 运算符和 WeakMap() 构造函数：

```
const weak = new WeakMap();
```

弱映射可以像普通映射一样使用 has()、get()、set() 和 delete() 方法。

弱映射和集合有助于优化内存使用并避免内存泄漏，但它们也有局限性，即无法访问其常规对应物拥有的所有方法。例如，你不能使用 size() 方法来查看它们包含多少条目。使用哪种取决于你打算将它们用于什么用途。

## Logic

在本节中，我们将开始探讨逻辑条件，这些条件允许你根据某些操作的结果运行不同的代码块，从而控制程序的流程。

## if Statements

if 语句具有以下结构：

```
if (condition) {
// code to run if condition is true
}
```

只有当括号中的条件为 true 时，块内的代码才会运行。如果条件不是布尔值，它将根据其是 truthy 还是 falsy 转换为布尔值（参见第 2 章）。

下面是一个示例，只有当 age 变量的值小于 18 时才会显示警告消息：

```
const age = 23;
if (age < 18) {
console.log('Sorry, you are not old enough to play');
}
```

尝试将 age 变量的值更改为低于 18 的值，就像这段代码中那样，警告框就会显示。

```
const age = 12;
if (age < 18) {
console.log('Sorry, you are not old enough to play');
}
```

## else Statements

else 关键字可用于添加一个替代代码块，在条件为 false 时运行。if ... else 语句如下所示：

```
if (condition) {
// code to run if condition is true
} else {
// code to run if condition is false
}
```

例如，我们可以使用以下代码测试一个数字是偶数还是奇数：

```
const n = 12;
if (n%2 === 0) {
console.log('n is an even number');
} else {
console.log('n is an odd number');
}
<< 'n is an even number'
```

这使用了我们在上一章中遇到的 % 运算符，用于检查将变量 n 除以 2 时的余数。所有偶数除以 2 都没有余数，因此我们可以测试 n%2 是否等于零；如果是，n 必须是偶数。如果 n 不是偶数，那么它必须是奇数。

## Ternary Operator

编写 if ... else 语句的简写方法是使用三元运算符 ?，它采用以下格式的三个操作数：

```
condition ? (//code to run if condition is true) : (//code
to run if condition is false)
```

下面是使用三元运算符重写的测试变量 n 是奇数还是偶数的示例：

```
const n = 5;
n%2 === 0 ? console.log('n is an even number') :
console.log('n is an odd number');
<< 'n is an odd number'
```

我们可以将三元运算符放在模板字符串内，使示例更简短：

```
console.log('n is a ${(n%2 === 0) ? 'even' : 'odd'} number');
```

这将评估三元运算符，并将结果直接放入随后在控制台中记录的模板字符串中。

三元运算符可以使你的代码更简洁，但也可能使其更难以阅读，因此在使用前请仔细考虑。

## Switch Statements

你实际上可以将大量的 if 和 else 语句串联起来，构建一个逻辑决策树：

```
if (number === 4) {
console.log('You rolled a four');
} else if (number === 5) {
console.log('You rolled a five');
} else if(number === 6){
console.log('You rolled a six');
} else {
console.log('You rolled a number less than four');
}
```

当有大量条件需要测试时，可以使用 switch 运算符使代码更易于遵循。上面的示例可以使用 switch 语句重写，如下所示：

```
switch (number) {
case 4:
console.log('You rolled a four');
break;
case 5:
console.log('You rolled a five');
break;
case 6:
console.log('You rolled a six');
break;
default:
console.log('You rolled a number less than four');
break;
}
```

要比较的值放在 switch 运算符后面的括号中。然后为每个可能出现的值（上面示例中的 4、5 和 6）使用 case 关键字。每个 case 语句后面是如果发生该情况需要运行的代码。

重要的是要用 break 关键字结束每个 case 块，因为这会停止执行更多的 case 块。如果没有 break 语句，程序会“贯穿”并继续评估后续的 case 块。这有时是故意实现的，但这是一种技巧，可能会令人困惑。出于这个原因，应该避免——忍者程序员总是用 break 结束 case 块！

default 关键字用于末尾，用于在没有任何 case 为 true 时需要运行的任何代码。

## Loops

循环会根据某些条件反复运行一段代码。

## while Loops

我们将首先看看 while 循环。当某个条件为 true 时，它会反复运行一段代码，并采用以下结构：

```
while (condition) {
  // do something
}
```

下面是一个示例，它将从 10 开始倒计时，每次都会记录一首著名歌曲中的一行：

```
let bottles = 10;
while (bottles > 0) {
  console.log(`There were ${bottles} green bottles, hanging on
    a wall. And if one green bottle should accidentally fall,
    there'd be ${bottles-1} green bottles hanging on the wall`);
  bottles--;
}
```

我们首先声明一个名为 bottles 的变量。循环中使用的任何变量都必须在循环运行之前初始化，否则在提及它们时会出错。

循环从 while 关键字开始，后跟一个条件和一个代码块。示例中的条件是 bottles 变量的值必须大于零。这基本上意味着“只要瓶子数量大于零，就继续重复代码块”。

代码块使用 alert 函数显示关于瓶子数量的消息，然后使用递减运算符将 bottles 变量减一。

下面是编写同一循环的更简洁方法，它将递增移至条件中：



let bottles = 11;
while ( --bottles ) {
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall` );
}

这段代码之所以有效，是因为只要 bottles 变量为真，循环就会继续，并且在每次循环之前，bottles 变量的值都会减 1。当 bottles 变量达到 0 时，它不再为真（请记住 0 是一个 falsy 值），因此循环将停止。请注意，你必须从多一个瓶子（11）开始，因为即使在第一个代码块运行之前，它也会先减 1。

## 无限循环

确保 while 循环中的条件在某个时刻会被满足非常重要，否则你的代码可能会陷入无限循环，从而可能导致程序崩溃。

请看下面的循环：

```
let n = 1;
while (n>0) {
  console.log('Hello');
  n++;
}
```

这个循环会一直运行，因为变量 n _总是_ 会大于零。当这种情况发生时，大多数浏览器会警告你有一个运行缓慢的脚本，并给你停止它的选项。如果没有，你可以通过关闭标签页或重启浏览器来终止进程。显然，你希望避免这种情况发生；尤其是面向公众的代码时。

## do ... while 循环

do ... while 循环与 while 循环类似。唯一的区别是条件位于代码块之后：

```
do {
do something
} while(condition)
```

这意味着无论条件为真还是假，代码块都会至少运行一次。

下面是我们之前看到的同一个示例，改写为 do ... while 循环：

```
let bottles = 10;
do {
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall`);
  bottles--;
} while (bottles > 0)
```

## for 循环

for 循环可能是 JavaScript 中最常用的循环类型，其形式如下：

```
for (initialization ; condition ; after) { do something }
```

初始化代码在循环开始前运行，通常用于初始化循环中使用的任何变量。条件必须满足，循环才能继续。后置代码是在每次循环迭代后执行的操作，通常用于递增某种计数器。

下面是用 for 循环编写的绿色瓶子示例：

```
for (let bottles = 10 ; bottles > 0 ; bottles--) {
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall`);
}
```

for 循环的每个部分都是可选的，代码可以写成：

```
let bottles = 10; // bottles is initialized here instead
for ( ; bottles > 0 ; ) { // empty initialization and
increment
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall`);
  bottles--; // increment moved into code block
}
```

如你所见，可以使用 while 循环、do ... while 循环或 for 循环来达到相同的结果。for 循环被认为更清晰，因为循环的所有细节（初始化、条件和递增）都显示在同一位置，并保留在实际代码块之外。

## 嵌套 for 循环

你可以将一个循环放在另一个循环内部来创建嵌套循环。它会有一个内层循环，在外层循环的下一步发生之前，内层循环会完全运行完毕。

下面是一个生成 12 x 12 乘法表的示例：

```
for(let i=1 ; i<13 ; i++){
  for(let j=1 ; j<13 ; j++){
    console.log(`${j} multiplied by ${i} is ${i*j}`);
  }
}
```

外层循环从 i=1 计数到 i=12。对于外层循环的每次迭代，内层循环从 j=1 计数到 j=12。这意味着它在第一次迭代时以 i = 1 和 j = 1 开始，产生以下输出并记录到控制台：

<< 1 multiplied by 1 is 1

在下一次迭代中，我们仍在内层循环内，因此 i 保持为 1，但 j 递增到 2，得到：

<< 1 multiplied by 2 is 2

j 会继续增加，直到达到 12。之后，我们离开内层循环并返回外层循环，其中 i 增加到 2。然后我们重新进入内层循环，j 被重置回 1 并再次开始计数到 12。这会持续到最后一次迭代产生以下行：

<< 12 multiplied by 12 is 144

## 遍历数组

可以使用 for 循环遍历数组中的每个值。如果我们使用之前的 avengers 数组示例，可以创建一个 for 循环，使用以下循环将数组中的每个项输出到控制台：

```
for(let i=0, max=avengers.length; i < max; i++){
console.log(avengers[i]);
}
<< 'Black Widow'
<< 'Captain America'
<< 'Hawkeye'
<< 'Iron Man'
<< 'Quicksilver'
<< 'Scarlet Witch'
```

在这个示例中有几点需要注意。数组索引从零开始编号，因此请确保 `for` 循环中初始计数器的值也从零开始。我们希望循环继续直到达到数组的长度；这可以在 `for` 循环的初始化部分设置为变量 max，然后条件变为 `i < max`。这比使用 `i < avengers.length` 更可取，因为否则在每次循环迭代后都必须重新计算 avengers 数组的长度。这听起来可能不那么重要，但在使用大型数组时，它会对程序的速度产生很大影响。

ES6 为数组引入了一个改进的迭代器函数，称为 `for`-of 循环，它使用略有不同的语法：

```
for(const value of avengers) {
console.log(value);
}
<< 'Black Widow'
<< 'Captain America'
<< 'Hawkeye'
<< 'Iron Man'
<< 'Quicksilver'
<< 'Scarlet Witch'
```

这用一个变量（上面示例中的 `value`）替换了 `for` 循环的所有设置，该变量表示数组中每个元素的值。请注意，此变量需要使用 `const` 声明。

## 遍历集合

集合是 **可枚举** 的，这意味着它们具有允许你遍历集合中每个值的方法。循环将按照值添加到集合中的 _相同顺序_ 遍历每个值。为了演示这一点，我们将使用之前创建的字母集合：

```
const letters = new Set('hello');
```

我们可以使用 for-of 循环遍历集合中的每个值，如下所示：

```
for(const letter of letters) {
  console.log(letter);
}
<< h
e
l
o
```

请注意，弱集是 **不可枚举** 的，因此无法以这种方式遍历它们。

## 遍历映射

映射也是可枚举的，因此也可以以类似于集合的方式遍历映射。循环将按照键值对添加到映射中的相同顺序遍历每个键值对。例如，让我们使用之前创建的 romanNumerals 映射：

```
const romanNumerals = new Map();
romanNumerals.set(1, 'I').set(2, 'II').set(3, 'III').set(4, 'IV')
  .set(5, 'V');
romanNumerals
<< Map { 1 => 'I', 2 => 'II', 3 => 'III', 4 => 'IV', 5 => 'V' }
```

每个映射对象都有一个 keys() 方法，允许我们使用以下 for-of 循环遍历每个键：

```
for(const key of romanNumerals.keys()) {
  console.log(key);
}
<< 1
2
3
4
5
```

还有一个 values() 方法，允许我们以类似的方式遍历值：

```
for(const value of romanNumerals.values()) {
  console.log(value);
}
<< I
II
III
IV
V
```

如果你想同时访问键和值，可以使用 entries() 方法：

```
for(const [key,value] of romanNumerals.entries()) {
  console.log(`${key} in Roman numerals is ${value}`);
}
<< 1 in Roman numerals is I
2 in Roman numerals is II
3 in Roman numerals is III





```
4 in Roman numerals is IV
5 in Roman numerals is V
```

请注意，弱映射也是**不可枚举的**，因此无法使用上面显示的任何方法遍历它们。

## Quiz Ninja 项目

现在我们已到达本章末尾，是时候运用所学知识，为我们的 Quiz Ninja 项目添加一些功能了。

我们将首先创建一个名为 quiz 的数组，其中包含所有问题和答案。quiz 中的每个元素将是一个嵌套数组，其第一个元素是问题，第二个元素是答案。打开 main.js 并在顶部添加以下代码：

```javascript
const quiz = [
 ["What is Superman's real name?", "Clark Kent"],
 ["What is Wonder Woman's real name?", "Diana Prince"],
 ["What is Batman's real name?", "Bruce Wayne"]
];
```

接下来，我们将创建并初始化一个名为 score 的变量，以跟踪玩家给出了多少个正确答案：

```javascript
let score = 0 // initialize score
```

然后我们将使用 for-of 循环遍历数组，将变量 question 和 answer 分配给映射中的每个键和值。

循环首先使用提示对话框提出问题，允许玩家输入存储在名为 response 的变量中的答案。然后我们可以将其与存储为 answer 的实际答案进行比较：

```javascript
for(const [question,answer] of quiz){
const response = prompt(question);
if(response === answer){
alert('Correct!');
score++;
} else {
alert('Wrong! The correct answer was ${answer}');
}
}
```

然后使用 if...else 块来检查答案是否正确。如果正确，将显示一个警告对话框表明答案正确，并使用 score++ 将分数加 1。否则，如果答案错误，警告对话框会通知玩家，并告知他们正确答案。

当循环遍历完数组中的每个问题后，它会跳出块，并通过显示另一个警告对话框来结束，通知玩家游戏结束，并告诉他们答对了多少个问题。这使用模板字面量来显示分数：

```javascript
// At the end of the game, report the player's score
alert('Game Over, you scored ${score} point${score !== 1 ?
's' : ''}');
```

请注意，在此模板字面量的末尾，我们使用三元运算符来检查分数是否不等于 1。如果为真，则字母“s”会附加到单词“point”的末尾以使其变为复数。这是一个巧妙的技巧，有时甚至在专业网站上也会被忽略。

尝试在浏览器中打开 index.html 文件来玩这个测验。它应该看起来像下面的屏幕截图所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_148_0.png)

3-1. Quiz Ninja 分数

您还可以在 CodePen⁶ 上查看实时示例。

我们的测验现在感觉更像是一个实际程序，并展示了我们在本章中学习的数组、逻辑和循环等概念的强大功能。

## 章节摘要

- 数组是值的有序列表
- 多维数组是包含其他数组的数组
- 数组有许多可用于操作数组中项目的方法
- Set 是 ES6 中的新特性，是非重复值的有序列表
- Map 是 ES6 中的新特性，是键值对的有序列表
- 我们可以使用 if 和 else 语句来控制代码流程
- switch 语句可以用来代替多个 if 和 else 语句
- while 循环和 do...while 循环可用于在条件仍为真时重复执行一段代码
- for 循环的工作方式与 while 循环类似，但语法不同
- for-of 循环可用于遍历数组
- Set 和 Map 是可枚举的，因此也可以使用 for-of 循环遍历

6. http://codepen.io/daz4126/pen/XRyMje

在下一章中，我们将学习关于函数的所有内容，函数是 JavaScript 语言的基本组成部分。

# 第 4 章

## 函数

函数是一段可以通过名称引用的代码，几乎就像一个小型、自包含的微型程序。函数可以帮助减少重复，并使代码更易于遵循。

在本章中，我们将涵盖以下主题：

- 定义函数——函数声明、函数表达式、Function() 构造函数和新的箭头语法
- 调用函数
- 返回值
- 参数和实参
- 提升——变量和函数
- 回调——作为参数的函数
- 项目——我们将使用函数使 Quiz Ninja 代码更易于遵循

在 JavaScript 中，函数被视为一等对象。这意味着它们的行为与语言中的所有其他原始数据类型和对象相同。它们可以赋值给变量，存储在数组中，甚至可以由另一个函数返回。

这使得函数成为 JavaScript 语言中非常重要且强大的部分，其许多功能都依赖于函数。完全理解函数是 JavaScript 忍者的必备技能。

## 定义函数

在 JavaScript 中有多种定义函数的方法。下面将介绍三种最常见的方法。ES6 引入了一种新的定义函数的方法，即所谓的“箭头”表示法。这将在本章后面介绍。

### 函数声明

要定义函数字面量，可以使用函数声明：

```javascript
function hello(){
console.log('Hello World!');
}
```

它以 function 关键字开头，后跟函数名（在此示例中名为 'hello'），然后是括号。随后是一个包含函数代码的块。

这被称为命名函数，因为函数有一个名字：'hello'。

### 函数表达式

定义函数字面量的另一种方法是创建函数表达式。这将一个匿名函数赋值给变量：

```javascript
const goodbye = function(){
console.log('Goodbye World!');
};
```

此示例中的函数称为匿名函数，因为它没有名称；它只是被创建，然后赋值给变量 goodbye。或者，我们可以创建一个命名函数表达式：

```javascript
const goodbye = function bye(){
console.log('Goodbye World!');
};
```

此函数的名称是 bye，并且已赋值给变量 goodbye。

另请注意，示例以分号结尾。这完成了赋值语句，而普通函数声明以块结尾（块末尾不需要分号）。

### 每个函数都有名称

所有函数都有一个名为 name 的只读属性，可以这样访问：

```javascript
hello.name
<< 'hello'
```

name 属性实际上不是 ECMAScript 标准的一部分，尽管大多数 JavaScript 引擎都支持它并在内部使用它。

在大多数浏览器中，匿名函数的 name 属性为空字符串，尽管某些版本的 Internet Explorer 使用 undefined。

name 属性在调试代码时很有用，因为函数的名称将用于指示哪些函数正在引起问题。

### Function() 构造函数

也可以使用构造函数 Function() 来声明函数。函数体作为字符串输入，如本示例所示：

```javascript
const hi = new Function('console.log("Hi World!");');
```

不建议以这种方式声明函数，因为将函数体放在字符串中会带来许多问题。即使在这个简单的示例中，我们也必须为 console.log 方法使用不同的引号，与用于定义函数体本身的引号不同。以这种方式创建的函数也在全局作用域中创建，无论它们实际声明在哪里。这可能导致一些奇怪和意外的行为。

忍者程序员应始终使用函数字面量、函数声明或函数表达式来声明函数。这两种创建函数的方式相似，尽管有一些细微差别将在本章后面介绍。有些人更喜欢函数声明，因为它们类似于其他语言中声明函数的方式。其他人更喜欢函数表达式，因为这清楚地表明函数只是赋值给变量的另一个值，而不是语言的特殊功能。无论您使用函数



声明或函数表达式往往是个人偏好的问题，但无论你选择做什么，都要保持一致！

## 调用函数

调用函数就是运行函数体内的代码。要调用函数，只需输入其名称，后跟括号。这就是我们调用 hello 函数的方式：

```
hello();
<< 'Hello world!'
```

函数可以通过输入其名称后跟括号来反复调用。这是使用函数的一个优点——无需编写重复的代码块。另一个优点是所有功能都保存在同一位置。因此，如果你想更改其中一部分，只需更新函数声明中的那一段代码即可。这被称为 DRY 原则，代表 Don't Repeat Yourself。

> **保持代码 DRY**
> Don't Repeat Yourself，即 DRY，是编程的一项原则，规定程序的每个部分都应只编写一次。这可以避免重复，并意味着无需保持多段代码同步更新。

如果已将函数赋值给变量，则需要在变量后放置括号以将其作为函数调用：

```
goodbye();
<< 'Goodbye World!'
```

请记住：调用函数需要括号——无论是通过名称还是通过其赋值给的变量引用。如果省略括号，你只是引用函数本身，而不是调用它，如下所示：

```
goodbye;
<< [Function: goodbye]
```

返回的仅是变量 goodbye 指向的函数定义，而非运行代码。如果你想将函数赋值给另一个变量，这会很有用，如下所示：

```
seeya = goodbye;
<< [Function: goodbye]
```

现在变量 seeya 也指向名为 bye 的函数，并可用于调用它：

```
seeya();
<< 'Goodbye World!'
```

## 返回值

所有函数都会返回一个值，可使用 return 语句（位于 return 关键字之后）来指定。未显式返回任何内容的函数（如我们迄今看到的所有示例）默认会返回 undefined。

本示例中的函数将返回字符串 'Howdy World!'：

```
function howdy(){
return 'Howdy World!';
}
```

这意味着我们现在可以将函数调用赋值给变量，该变量的值将是该函数的返回值：

```
const message = howdy();
<< 'Howdy World!'
```

变量 message 现在指向 howdy() 函数的返回值，即字符串 Howdy World!。乍看之下这似乎微不足道（也就是说，为什么不直接将变量赋值为字符串呢？），但我们可以创建一个更复杂的函数，其返回值取决于某些条件。这样，我们就可以根据这些条件为 message 变量赋予不同的值。

## 形参和实参

形参和实参是经常混用的术语，用于表示作为函数输入提供的值。不过，两者之间存在细微差别：函数所需的任何形参都在函数定义时设置。调用函数时，会为其提供实参。

要查看使用形参的函数示例，我们将创建一个计算平方的函数。在以下示例中，square 函数接受一个形参 x，即要计算平方的数字。在函数体中，形参名称充当一个变量，等于调用函数时提供的值。如你所见，它会乘以自身，并由函数返回结果：

```
function square(x){
return x*x;
}
```

调用此函数时，需要提供一个实参，即要计算平方的数字：

```
square(4.5);
<< 20.25
```

定义函数时可以使用任意数量的形参。例如，以下函数计算任意三个数字的平均值：

```
function mean(a,b,c){
return (a+b+c)/3;
}
```

```
mean(1, 3, 6);
<< 3.3333333333333335
```

## 舍入误差

你可能注意到，上一个示例的答案略有不正确（它应该只是 3.3 循环小数，末尾没有 5）。这凸显了在 JavaScript（或者说任何计算机上的计算）中进行除法运算时的一个问题。问题的根源在于计算机在后台使用二进制，因此难以表示分母不是 2 的幂的分数。这意味着某些除法计算通常会有轻微的舍入误差。这通常不会造成问题，但你应该意识到这一点。

如果在调用函数时未将形参作为实参提供，函数仍会被调用，但该形参将被赋值为 undefined。如果我们尝试只用两个实参调用 mean 函数，可以看到它返回 NaN，因为函数无法对 undefined 执行所需操作：

```
mean(1,2)
<< NaN
```

如果在调用函数时提供了过多实参，函数将正常工作，多余的实参将被忽略（尽管可以使用下一节讨论的 arguments 对象访问它们）：

```
mean(1,2,3,4,5); // will only find the mean of 1,2 and 3
<< 2
```

ES6 还使创建**默认形参**成为可能，这些形参会为未作为实参提供的任何形参使用默认值。本章稍后将介绍此内容。

### 可变数量的实参

如上述示例所示，可以向函数输入任意数量的实参，即使只使用其中一些。有时我们不知道会输入多少个实参。例如，我们可以改进 mean() 函数，允许用户计算任意数量值的平均值，而不仅限于 3 个。

每个函数都有一个名为 arguments 的特殊变量。这是一个类数组对象，包含调用函数时传递给函数的每个实参。我们可以创建一个名为 arguments() 的简单函数，它将返回 arguments 对象，以便我们查看其包含的内容：

```
function arguments(){
return arguments;
}
```

现在让我们调用几次 arguments() 函数以查看结果：

```
arguments('hello', NaN);
<< { '0': 'hello', '1': NaN }

arguments(1,2,3,4,5);
<< { '0': 1, '1': 2, '2': 3, '3': 4, '4': 5 }
```

如你所见，返回的 arguments 对象包含输入的每个值。然后可以使用索引表示法（如同处理数组一样）访问这些值，因此第一个实参可通过 arguments[0] 访问。

问题是 arguments 不是数组。它具有 length 属性，你可以使用索引表示法读取和写入每个元素，但它没有 slice()、join() 和 forEach() 等数组方法。有一种方法可以“借用”数组的方法，但这很笨拙且没有必要。

一个更好的选择是使用 rest 运算符。它在 ES6 中引入，可用于处理多个实参，通过创建一个在函数体内可用的实参数组。

要使用 rest 运算符，只需在函数声明的最后一个形参前放置三个点。这样就会将所有输入的实参收集到一个数组中。例如，以下函数将可以访问所有输入实参的数组：

```
function rest(...args){
return args;
}
```

args 形参是一个真正的数组，可以访问相同的方法。例如，我们可以使用 for-of 循环遍历作为实参给出的每个值：

```
function rest(...args){
for(arg of args){
console.log(arg);
}
}
rest(2,4,6,8);
<< 2
4
6
8
```

## 改进的平均值函数

我们可以使用 rest 形参来改进 mean() 函数，使其接受任意数量的值：

```
function mean(...values) {
 let total = 0;
 for (const value of values) {
 total += value;
 }
 return total/values.length;
}
```

这会将所有输入的实参收集到一个名为 values 的数组中。然后我们可以遍历此数组并累加所有值。变量 total 用于保持运行总数，+= 运算符用于将下一个值加到总数上。在函数末尾，我们返回总数除以输入的实参数量，这通过调用 values 数组的 length 属性来获取。让我们看看是否有效：

```
mean(2,8,13,11,4,2);
<< 6.666666666666667
```

## 默认形参

ES6 引入了一种方便的方法来为函数指定默认形参。如果未提供实参，函数将使用这些值。





当它被调用时。要指定默认参数，只需在函数定义中为其赋予默认值：

```javascript
function hello(name='World') {
console.log(`Hello ${name}!`);
}
```

现在如果我们不带参数调用此函数，它将使用 World 作为 name 参数：

```
hello();
<< 'Hello World!'
```

我们可以通过指定自己的参数来覆盖默认值：

```
hello('Universe');
<< 'Hello Universe!'
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_161_0.png)

## ES6 之前

ES6 之前为参数赋予默认值的方法是在函数体中使用类似下面的一行代码：

```
name = name || 'World';
```

这使用逻辑 OR 运算符来检查 `name` 参数是否具有 truthy 值。如果是，则表示向函数提供了参数，`name` 将保持该值。如果没有提供参数，`name` 的值将是 undefined，它是 falsy 的，因此将采用 `World` 的值。这种方法仍然被经常使用，但它确实有一个陷阱，即依赖于 `undefined` 是 falsy。不幸的是，这并不是唯一的 falsy 值。然而，如果 `name` 参数本意是要是一个 falsy 值，例如 `0`，它将不会被使用，值仍会被设置为默认值 `World`。出于这个原因，你应尽可能坚持使用 ES6 声明默认参数的方法。

默认参数应始终放在非默认参数之后，否则无论如何都必须输入默认值。考虑下面用于计算商店折扣价格的函数：

```javascript
function discount(price, amount=10) {
return price*(100-amount)/100;
}
```

此函数接受两个参数：商品价格和要应用的折扣百分比。商店最常见的折扣是 10%，因此将其作为默认值提供。这意味着在大多数情况下可以省略 amount 参数，并且仍会应用 10% 的折扣：

```
discount(20) // standard discount of 10%
<< 18
```

如果应用不同的折扣，可以提供 amount 参数：

```
discount(15, 20) // discount of 20%
<< 12
```

然而，如果参数顺序颠倒，这将无法工作：

```javascript
function discount(amount=10, price) {
return price*(100-amount)/100;
}
```

现在如果我们尝试只用一个参数使用该函数，函数将无法工作，因为 price 未设置：

```
discount(20); // this sets amount = 20, but doesn't provide a value for price
<< NaN
```

然而，如果输入两个值，它将工作：

```
discount(10,20);
<< 18
```

这在某种程度上违背了设置默认参数的初衷！这里要记住的金科玉律是始终将默认参数放在 *所有其他参数之后*。

## 箭头函数

ES6 引入了一种称为 **箭头** 语法的新函数声明语法。这些语法通过使用更少冗长的语法，使声明函数变得更加简洁。

箭头函数可以通过箭头符号 => 来识别，这也赋予了它们名称。参数位于箭头之前，函数主体位于箭头之后。箭头函数始终是匿名的，因此如果要引用它们，必须将其赋值给变量。例如，我们之前编写的 **square** 函数可以这样写：

```
const square = x => x*x;
```

与其他声明函数的方式相比，箭头函数有许多优势：

- 它们比普通函数声明简洁得多。
- 单个参数不需要放入括号中。
- 如果函数体只有一行，则不需要将其放在块中。
- 如果 return 语句是函数体中唯一的语句，则不需要 return 关键字。

它们不将自己的 this 值绑定到函数（我们将在本书后面介绍对象时了解为什么这是一个特别有用的属性）。

在上面的 square 示例中，参数 x 不需要放入括号，因为它是唯一的参数。多个参数需要放在括号内，例如，下面的函数将两个数字相加：

```
const add = (x, y) => x + y;
```

如果函数不需要任何参数，则必须在箭头之前放一对空括号：

```
const hello = () => alert('Hello World!');
```

在所有示例中，函数主体都只有一行，因此不需要将其放在块中或显式使用 return 关键字。

较长的函数仍然需要花括号来界定函数体，并在末尾使用 return 关键字，如这个（相当简单的）计税函数所示：

```
const tax = (salary) => {
  const taxable = salary - 8000;
  const lowerRate = 0.25 * taxable;
  taxable = taxable - 20000;
  const higherRate = 0.4 * taxable;
  return lowerRate + higherRate;
}
```

如你所见，一旦函数体超过一行，许多优势就会丧失。

箭头函数非常适合短小的匿名函数，你将在本书后面经常看到它们的使用。

## 函数提升

提升是 JavaScript 解释器的一种行为，即将所有变量和函数声明移动到当前作用域的顶部，无论它们在哪里定义。

使用函数声明定义的函数会自动提升，这意味着它们可以在定义之前被调用。例如，在下面的代码中，函数 hoist() 可以在实际定义之前被调用：

```
// function is invoked at the start of the code
hoist();

// ...
// ... lots more code here
// ...

// function definition is at the end of the code
function hoist(){
console.log('Hoist Me!');
}
```

这非常有用，因为这意味着所有函数定义可以放在一起，可能放在程序末尾，而不是必须在使用前定义每个函数。

## 变量提升

使用 var 关键字的变量声明会自动移动到当前作用域的顶部。但是，变量赋值不会被提升。这意味着在函数末尾赋值的变量，在赋值之前其值将是 undefined：

```
console.log(name); // will return undefined before assignment

// variable is defined here
var name = 'Alexa';
```

```
console.log(name); // will return 'Alexa' after assignment
```

变量提升可能会造成相当大的混淆，并且还依赖于使用 var 声明变量。如果你尝试在使用 const 和 let 声明之前引用变量，将会抛出错误。更好的做法是在块的开头使用 const 和 let 声明任何变量，这样就不需要提升了。

函数表达式（将匿名函数赋值给变量）的提升方式与变量类似。因此，如果使用 var 声明，则声明会被提升，但实际函数不会。这意味着函数不能在代码中出现之前被调用：

```
// the variable helloExpression has a value of undefined, so
// the function cannot be invoked
helloExpression(); // throws an error

// the function declaration can be invoked before it is
// declared
helloDeclaration(); // returns 'hello'

// assign function expression to a variable
var helloExpression = function() {
  console.log('hello')
}

// declare function declaration
function helloDeclaration() {
  console.log('hello')
}

// The function expression can only be invoked after
// assignment
helloExpression(); // returns 'hello'
```

这是定义函数字面量的两种方式之间的主要区别，可能会影响你使用哪一种的决定。有些人喜欢使用函数表达式，因为这要求你在使用之前定义所有函数并将其赋值给变量。

提升最初可能是一个难以理解的概念——你可以在 SitePoint² 上阅读更多相关内容。

## 回调函数

还记得本章开头我们说过 JavaScript 中的函数是一等对象，因此它们的行为与其他任何对象完全相同吗？这意味着函数也可以作为参数传递给另一个函数。作为参数传递给另一个函数的函数称为回调函数。

下面是一个名为 sing() 的基本示例，它接受歌曲名称：

```
function sing(song) {
console.log( `I'm singing along to ${song}` );
}

sing( 'Let It Go' )
<< 'I'm singing along to Let It Go'
```

我们可以通过添加回调参数使 sing() 函数更加灵活：

```
function sing(song,callback) {
console.log( `I'm singing along to ${song}.` );
callback();
}
```

回调作为参数提供，然后在函数体内被调用。




## 但是如果函数未作为参数提供呢？

实际上没有什么可以将参数定义为回调，所以如果函数未作为参数提供，这段代码将无法工作。可以使用以下代码检查参数是否为函数：

```
if(typeof(callback) === 'function'){
callback();
}
```

只有在参数是函数时，这段代码才会尝试调用回调。

现在我们可以创建另一个名为 dance() 的函数，它可以用作回调：

```
function dance() {
console.log("I'm moving my body to the groove.");
}
```

在这些示例中，我们只是向控制台记录一条简单的消息，但从实际角度来看，这些函数可以用于做任何事情。

现在我们可以调用 sing 函数，也可以在唱歌的同时跳舞：

```
sing('Let It Go',dance);
```

```
I'm singing along to Let It Go.
I'm moving my body to the groove.
```

请注意，回调 dance 作为参数传递时没有括号。这是因为该参数只是对函数的引用。实际回调在函数体中被调用，此时使用了括号。

好吧，在这些示例中，dance() 函数实际上什么也不做，只是向控制台记录另一条消息，但希望这能向你展示，回调可以根据作为参数提供的回调函数，与 sing() 函数做非常不同的事情，从而使其成为一个更灵活的函数。

函数还可以将匿名函数作为回调。例如，假设我们想调用 sing() 函数，并且在唱歌时倒立，但我们没有 standOnHead() 函数。我们可以编写一个匿名函数来代替：

```
sing('Let It Go', ()=>{ console.log("I'm standing on my head.");});
```

```
I'm singing along to Let It Go.
I'm standing on my head.
```

这仅对一次性任务真的有用。通常最好将函数分开并命名，以便重复使用。对长函数定义使用这种方法也不是个好主意，因为回调从哪里开始、到哪里结束可能会令人困惑。命名函数也更容易识别代码中错误的来源。在此示例中，由于我们只需要一个单行匿名函数，因此它非常适合使用箭头表示法。

回调在许多 JavaScript 函数中被广泛使用，我们在书的后面会看到更多。事实上，这里有一个实际示例，解决了我们在上一章中遇到的问题：

## 使用回调对数组进行排序

在上一章中，我们看到数组有一个 sort() 方法，它将数组中的项目按字母顺序排序。这对于字符串没问题，但你可能记得，它对数字效果不佳：

```
[1,3,12,5,23,18,7].sort();
```

```
[ 1, 12, 18, 23, 3, 5, 7 ]
```

这是因为数字被转换为字符串，然后按字母顺序排列。

那么如何对数值数组进行排序呢？答案是向 sort() 方法提供一个回调函数，告诉它如何比较两个值 a 和 b。回调函数应返回以下内容：

- 如果 a 在 b 之前，则返回负值
- 如果 a 和 b 相等，则返回 0
- 如果 a 在 b 之后，则返回正值

下面是一个可用作回调来对数字进行排序的数值函数示例：

```
function numerically(a,b){
return a-b;
}
```

这只是简单地相减两个正在比较的数字，结果要么是负数（如果 b 大于 a），要么是零（如果 a 和 b 相同），要么是正数（如果 a 大于 b）。

现在可以将此函数作为回调用于 sort() 方法，以正确对数字数组进行排序：

```
[1,3,12,5,23,18,7].sort(numerically);
```

```
[1, 3, 5, 7, 12, 18, 23]
```

好多了！

## 溢出错误

在某些罕见情况下，如果数组包含一些非常大的负数，可能会发生溢出错误，a-b 的结果会小于 JavaScript 能够处理的最小数字。如果是这种情况，可以改用以下函数作为回调：

```
function numerically (a,b) {
if (a < b) {
return -1;
} else if (a> b) {
return 1;
} else {
return 0;
}
}
```

## 数组迭代器

数组有许多利用回调来使其更灵活的方法。

## 使用箭头函数

你会注意到，在这些示例中，箭头函数经常用于声明回调。这是因为它们是短函数，通常只占一行，因此非常适合使用箭头表示法。

### forEach()

在上一章中，我们看到可以使用 for 循环遍历数组中的每个值，如下所示：

```
const colors = ['Red', 'Green', 'Blue']
for(let i = 0, max = colors.length ; i < max ; i++ ) {
console.log(`Color at position ${i} is ${colors[i]}`);
}
```

```
Color at position 0 is Red
Color at position 1 is Green
Color at position 2 is Blue
```

另一种方法是使用 forEach() 方法。它将遍历数组，并使用每个值作为参数调用回调函数。回调函数接受三个参数，第一个表示数组中的值，第二个表示当前索引，第三个表示正在调用回调的数组。上面的示例可以写成：

```
colors.forEach( (color,index) =>
 console.log(`Color at position ${index} is ${color}`) );
```

```
Color at position 0 is Red
Color at position 1 is Green
Color at position 2 is Blue
```

## map()

map() 方法与 forEach() 方法非常相似。它也遍历数组，并将回调函数作为参数，在数组的每个项目上调用。这通常用于处理以数组形式从数据库返回的数据，例如向纯文本添加 HTML 标签。区别在于，它返回一个新数组，用回调函数的返回值替换每个值。例如，我们可以使用之前编写的 square 函数作为 map() 方法的回调，对数组中的每个数字进行平方：

```
[1,2,3].map( square )
```

```
[1, 4, 9]
```

匿名函数也可以用作回调。此示例将使数组中的所有数字翻倍：

```
[1,2,3].map( x => 2 * x);
```

```
[ 2,4,6 ]
```

下一个示例将数组中的每个项目放在段落 HTML 标签内，并转换为大写：

```
['red', 'green', 'blue'].map( color => '<p>' + color.toUpperCase() + '</p>' );
```

```
[ '<p>RED</p>', '<p>GREEN</p>', '<p>BLUE</p>' ]
```

请注意，在此示例和前一个示例中，匿名函数接受一个参数 color，它指代数组中的项目。此回调还可以接受两个额外参数——第二个参数指代数组中的索引号，第三个参数指代数组本身。回调通常只使用第一个索引参数，但下一个示例展示了三个参数都被使用：

```
['red', 'green', 'blue'].map( (color, index, array) =>
  `Element ${index} is ${color}. There are ${array.length} items in total.` );
```

```
[ 'Element 0 is red. There are 3 items in total.',
  'Element 1 is green. There are 3 items in total.',
  'Element 2 is blue. There are 3 items in total.' ]
```

## Reduce()

reduce() 方法是另一个遍历数组中每个值的方法，但这次它会累积地组合每个结果，只返回一个单一值。回调函数用于描述如何将数组中的每个值与运行总计组合。这通常用于计算从数组中存储的数据得出的平均值等统计信息。它通常接受两个参数。第一个参数表示迄今所有计算的累积值，第二个参数表示数组中的当前值。下面的示例展示了如何对数字数组求和：

```
[1,2,3,4,5].reduce( (acc,val) => acc + val );
```

```
15
```

在上面的示例中，acc 的值初始为 1（数组中的第一个项目），然后跟踪累积总计。数组中的下一个项目随后被添加到这个运行总计中，依此类推，直到数组中的每个项目都被相加并返回结果。

reduce() 方法在回调之后还接受第二个参数，即累加器 acc 的初始值。例如，我们可以对数组中的数字求和，但从 10 开始，而不是从 0 开始：

```
[1,2,3,4,5].reduce( (acc,val) => acc + val,10); // <--- second parameter of 10 here
```

```
25
```

另一个示例可以是计算句子中单词的平均长度：

```
const sentence = 'The quick brown fox jumped over the lazy dog'
```

```
'The quick brown fox jumped over the lazy dog'
```

可以使用 split() 方法将句子转换为数组：

```
[ 'The', 'quick', 'brown', 'fox', 'jumped', 'over', 'the', 'lazy', 'dog']
```

现在我们可以使用 reduce() 函数来计算句子中的字母总数，方法是从 0 开始计数，并在每个步骤中加上每个单词的长度：


```
const total = words.reduce( (acc,word) => acc +
  word.length,0 );
<< 36
```

一个简单的除法运算告诉我们平均单词长度：

```
const average = total/words.length;
<< 4
```

## filter() 方法

filter() 方法返回一个新数组，该数组仅包含原始数组中作为回调函数参数传递后返回 true 的项。例如，我们可以使用以下代码将数字数组筛选为仅包含偶数：

```
const numbers = [ 2, 7, 6, 5, 11, 23, 12 ]
numbers.filter(x => x%2 === 0 ); // this returns true if
=> the number is even
<< [ 2, 6, 12 ]
```

filter() 方法提供了一种从数组中查找所有真值的有用方法：

```
const array = [ 0, 1, '0', false, true, 'hello' ];
array.filter(Boolean);
<< [ 1, '0', true, 'hello' ]
```

这利用了 Boolean() 函数会返回值的布尔表示这一事实，因此只有真值会返回 true 并被 filter() 方法返回。

要查找所有假值，可以使用以下过滤器：

```
array.filter(x => !x);
[ 0, false ]
```

这使用了非运算符 ! 来返回值的布尔表示的补集。这意味着任何假值都会返回 true 并被 filter 返回。

还有其他使用回调的数组方法值得探索，例如 reduceRight()、every()、find() 和 some()。有关它们的更多信息可以在 Mozilla Developer Network³ 上找到。

## 将迭代器链式调用

各种迭代器函数可以组合使用，对存储在数组中的数据进行强大的转换。这是通过一种称为将方法链式调用的过程实现的。

链式调用之所以有效，是因为迭代器函数返回一个数组，这意味着另一个迭代器函数可以链接到末尾，并应用于新数组。

例如，我们可以使用 map() 方法对数组中的每个数字求平方，然后在末尾链式调用 reduce() 方法将结果相加，从而计算平方数之和：

```
[1,2,3].map( x => x*x ).reduce((acc,x) => acc + x );
<< 14
```

另一个更复杂的示例可以用于获取订单数组，使用 map() 对它们应用销售税，然后使用 reduce() 计算总额：

```
const sales = [ 100, 230, 55];
totalAfterTaxSales = sales.map( (amount) => amount * 1.15 ).reduce( (acc,val) => acc + val );
<< 442.75
```

SitePoint⁴ 上有关于将迭代器链式调用的一些很好的示例。

## 改进 mean() 函数

本章前面我们创建了一个 mean() 函数，用于计算任意数量参数的平均值。我们可以通过使用 reduce() 方法将所有提供的值相加来改进它：

```
function mean(array) {
const total = array.reduce((a, b) => a + b);
return total/array.length;
}
```

我们的下一项改进是将回调作为最后一个参数，指定在计算平均值之前要应用于所有数字的函数。这将允许我们计算诸如所有数字翻倍或平方后的平均值等内容。

以下是接受回调的改进函数的代码：

```
function mean(array,callback) {
if (callback) {
array.map( callback );
}
const total = array.reduce((a, b) => a + b);
return total/array.length;
}
```

此代码与我们之前的 `mean()` 函数类似，只是在以下 `if` 块中，我们检查是否提供了回调。如果提供了，则在将值添加到总数之前先应用回调；否则，总数仅使用作为第一个参数给出的数组中的值来计算：

让我们试着使用它：

```
mean([2,5,7,11,4]); // this should just calculate the mean
<< 5.8
```

现在让我们使用匿名箭头函数在计算平均值之前将所有数字翻倍：

```
mean([2,5,7,11,4], x => 2*x);
<< 11.6
```

这相当于计算 2*2、2*5、2*7、2*11 和 2*4 的平均值。

最后，让我们使用本章前面编写的 square 函数作为回调，在计算平均值之前对所有数字求平方：

```
mean([2,5,7,11,4],square);
<< 43
```

这相当于计算 2²、5²、7²、11² 和 4² 的平均值。

希望这些示例有助于展示使用回调如何使函数更强大、更灵活。

## Quiz Ninja 项目

现在我们对函数有了良好的理解，将尝试重构 Quiz Ninja 项目的代码，使其使用函数来描述程序的主要部分。重构是在不改变代码行为的情况下，改进代码结构和可维护性的过程。

我们要做的是用函数替换一些代码块。这将使代码更易于遵循和维护，因为如果我们想更改功能，只需更改相关函数内的代码即可。

打开 main.js 文件，并用以下代码替换所有代码：

```
const quiz = [
 ["What is Superman's real name?","Clark Kent"],
 ["What is Wonder Woman's real name?","Diana Prince"],
 ["What is Batman's real name?","Bruce Wayne"]
];

function start(quiz){
 let score = 0;

 // main game loop
 for(const [question,answer] of quiz){
 const response = ask(question);
 check(response,answer);
 }
 // end of main game loop

gameOver();

 // function declarations
 function ask(question){
 return prompt(question);
 }

function check(response,answer){
if(response === answer){
    alert('Correct!');
    score++;
} else {
    alert('Wrong! The correct answer was ${answer}');
    }
}

function gameOver(){
    alert('Game Over, you scored ${score} point${score === 1 ? 's' : ''}');
    }

start(quiz);
```

此代码的第一部分保持不变——我们创建一个问题和答案的映射，并将其存储在 quiz 变量中。

接下来我们创建一个名为 play() 的函数。这是包含游戏所有步骤的主游戏函数。该函数还包含若干有助于描述游戏运行方式的函数。它首先将名为 score 的变量初始化为 0。

之后，它遍历 quiz 数组，并为每个问题调用 ask() 函数。然后，我们调用 check() 函数来检查玩家的回答是否正确。在遍历完 quiz 数组中的每个问题后，游戏结束，因此会调用 gameOver() 函数。

这展示了如何通过将代码抽象为命名描述性的独立函数来简化代码。另一个好处是，它允许我们在以后更改函数内容。例如，如果我们决定更改检查问题的方式，只需编辑 check() 函数即可。

ask()、check() 和 gameOver() 函数定义在 play() 函数体的末尾。它们需要作为嵌套函数放置在 play() 函数内部，因为这使它们可以访问 play() 函数作用域内定义的任何变量。由于它们使用函数声明定义，因此会被提升，所以可以在调用后定义。

ask() 函数接受一个 question 参数。函数名和参数名的这种组合用于使代码非常具有描述性——它几乎读起来像一个英语句子：“提出问题。”它使用提示对话框，并返回玩家输入的文本，然后将其保存在名为 answer 的变量中。

check() 函数写在 ask() 函数之后，有两个参数：response 和 answer。函数名和参数名的这种组合再次使代码读起来更像英语句子。以这种方式命名函数意味着我们不需要使用注释来解释代码的作用——它是自解释的。

此函数使用与上一章相同的逻辑来检查玩家输入的答案是否与映射中存储的答案相同。如果是，则将分数增加 1；如果不是，则显示一个警告对话框来告诉他们答案应该是什么。

当所有问题都已询问，所有答案都已检查后，循环终止，并调用 gameover() 函数。这使用警告对话框来提供关于有多少个问题回答正确的反馈，使用与上一章相同的代码。

文件末尾有一行重要代码：

```
start(quiz);
```

这会使用 quiz 变量作为参数调用 start() 函数。这是实际启动测验所必需的！

做出这些更改后，通过在浏览器中打开 index.html 文件来尝试玩测验。

在玩游戏时，您可能会注意到测验的功能没有任何变化。这是重构代码的一个示例——应用程序的功能保持不变，但底层代码变得更加灵活、更易于维护，并且由于使用了函数，可读性和描述性也大大增强。我们将大部分内部游戏逻辑抽象化到



独立的函数，这意味着我们可以通过更新相关函数来更改测验不同方面的机制。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_182_0.png)

## 4-1. 测验忍者

您可以在 CodePen⁵ 上查看实时示例。

我希望这能帮助演示，命名描述性的函数如何使您的代码更加灵活、易于维护、可重用且更易于阅读。

## 章节摘要

- 函数是头等对象，其行为与其他值相同。

函数字面量可以使用 `function` 声明定义，也可以通过将匿名函数赋值给变量来创建 `function expression`。

所有函数都会返回一个值。如果未明确说明，函数将返回 `undefined`。

形参是写在函数声明括号中的值，可以在函数体内像变量一样使用。

实参是在调用函数时提供给函数的值。

`arguments` 变量是一个类数组对象，允许使用索引表示法访问提供给函数的每个实参。

可以使用 rest 运算符将多个实参作为数组访问。

可以通过将默认值赋给形参，为函数提供默认实参。

箭头函数是 ES6 中一种新的简写表示法，可用于编写匿名函数。

函数声明可以在定义之前调用，因为它们会被提升到作用域顶部，但函数表达式必须在定义之后才能调用。

`callback` 是作为实参提供给另一个函数的函数。

JavaScript 中除了原始数据类型之外的一切都是对象——这将是我们下一章的主题。

# 第 5 章

## 对象

JavaScript 中的一切要么是我们在第 2 章中遇到的六种原始数据类型之一（字符串、数字、布尔值、符号、undefined 和 null），要么是对象。我们实际上已经遇到过一些对象了；第 3 章中的数组和第 4 章中的函数都是对象，尽管这些是语言内置的对象。在本章中，我们将探讨用户定义的对象，以及其他一些内置对象。

在本章中，我们将涵盖以下主题：

- 对象字面量
- 向对象添加属性
- 对象方法
- JSON
- Math 对象
- Date 对象
- RegExp 对象
- 项目 — 我们将创建测验和问题对象，并提出随机问题

## 对象字面量

JavaScript 中的对象是一组相关值和函数的自包含集合。它们充当命名属性的集合，这些属性映射到任何 JavaScript 值，例如字符串、数字、布尔值、数组和函数。如果属性的值是一个函数，则它被称为 **方法**。

思考对象的一种方式是将其视为字典，你查找属性名并看到一个值。它就像一个值的数据库（事实上，有些数据库使用 JavaScript 对象来存储信息）。JavaScript 对象类似于其他编程语言中的哈希或关联数组（甚至是 JavaScript `map`）。然而，它们要灵活得多，因为可以用来封装可在整个程序中重复使用的代码。它们还可以以类似于面向对象语言的方式从其他对象继承属性（我们将在 **第 11 章** 中介绍如何做到这一点）。

对象通常用于将任何相关信息和功能保存在同一位置。例如，如果你编写了查找正方形周长和面积的函数，你可能希望将它们分组为同一对象的方法，该对象还包含一个 `length` 属性。

### 一个超人示例

对象字面量是通过将所有属性和方法包裹在花括号 {} 中直接在语言中创建的对象。对象字面量是 JavaScript 语言的一个显著特征，因为它们允许在无需定义类的情况下快速创建对象。它们还提供了一种有用的代码组织方式，而不会污染全局命名空间。

这是一个描述超人的对象字面量示例：

```
const superman = {
  name: 'Superman',
  'real name': 'Clark Kent',
  height: 75,
  weight: 235,
  hero: true,
  villain: false,
  allies: ['Batman', 'Supergirl', 'Superboy'],
  fly() {
    return 'Up, up and away!';
  }
};
```

每个属性都是一个键值对，用逗号分隔。在示例中，第一个属性名为 name，其值为 Superman，而 fly() 属性是一个方法，因为其值是一个函数，由其后的括号表示。如果在此之后还有更多方法，它们也将用逗号分隔。

如果属性名不遵循第 2 章中描述的变量命名规则，则需要加引号。上面示例中的属性 real name 需要加引号，因为它包含一个空格。

### 不同的命名约定

使用不遵循变量命名规则的属性名和方法名非常少见。在实际应用中，“real name”属性很可能实际上被命名为 real_name 或 realName。

程序运行时，所有对象都是可变的。这意味着其属性和方法可以被更改或删除，并且可以向对象添加新属性和新方法，即使它是使用 const 声明的。

## 创建对象

要创建对象字面量，只需输入一对花括号。以下示例创建一个空对象并将其赋值给变量 spiderman：

```
const spiderman = {};
```

也可以使用构造函数创建对象。此示例也将创建一个空对象：

```
const spiderman = new Object();
```

然而，不推荐这种方法，对象字面量表示法是创建对象的首选方式。显而易见的原因是，它需要的输入更少，并提供了一种在一条语句中初始化对象及其属性的简洁方式。

ES6 提供了一种创建对象的简写方法，如果属性键与属性值所赋值的变量名相同：

```
const name = 'Iron Man';
const realName = 'Tony Stark';

// long way
const ironMan = { name: name, realName: realName };

// short ES6 way
const ironMan = { name, realName };
```

## 访问属性

您可以使用之前章节中已见过的点表示法访问对象的属性。这将返回该属性的值，如下示例所示：

```
superman.name
<< 'Superman'
```

您还可以使用括号表示法访问对象的属性——属性由方括号内的字符串表示，因此需要放在单引号或双引号中：

```
superman['name']
<< 'Superman'
```

点表示法更常见，但括号表示法有几个优点：它是访问不遵循变量命名规则的非标准属性名和方法名的唯一方式。它还允许您求值表达式并将其用作属性键：

```
superman["real" + " " + "name"] // the property is built
=> using string concatenation
<< "Clark Kent"
```

如果您尝试访问不存在的属性，将返回 undefined：

```
superman.city
<< undefined
```

## 计算属性

ES6 引入了创建具有计算属性键的对象的功能。这意味着可以将 JavaScript 代码放在方括号内，属性键将是该代码的返回值。这可以在下面的示例中看到，其中 + 运算符用于连接字符串 catch 和 phrase：

```
const hulk = { name: 'Hulk', ['catch' + 'Phrase']: 'Hulk Smash!' };
```

如果我们查看 hulk 对象，可以看到属性键名为 catchPhrase：

```
<< { name: 'Hulk', catchPhrase: 'Hulk Smash!' }
```

属性的值一直以来都可以是 JavaScript 表达式。在下面的示例中，三元运算符用于根据 bewitched 变量的值为 hero 属性返回 true 或 false 值：

```
const bewitched = true;
const captainBritain = { name: 'Captain Britain', hero: bewitched ? false : true };

captainBritain
<< { name: 'Captain Britain', hero: false }
```

新的 Symbol 数据类型也可以用作计算属性键：

```
const name = Symbol('name');

const supergirl = { [name]: 'Supergirl' };
```


可以使用方括号表示法访问属性：

```
supergirl[name];
<< 'Supergirl'
```

如果使用方括号表示法，可以使用符号作为键向对象添加新属性：

```
const realName = Symbol('real name');
supergirl[realName] = 'Kara Danvers';
<< 'Kara Danvers'
```

用于属性键的符号不仅限于由单个对象使用 - 任何其他对象都可以重复使用它们：

```
const daredevil = { [name]: 'Daredevil', [realName]: 'Matt Murdock' };
```

每个符号都有一个唯一值，这意味着将它们用作属性键可以避免任何命名冲突，如果您错误地为两个不同的属性键使用相同的值。在迄今为止看到的示例中，这可能不太可能发生，但如果您正在处理具有大量属性的对象，或者其他开发人员也在处理代码，则可能会出现问题。

## 调用方法

调用对象的方法时，也可以使用点表示法或方括号表示法。调用方法与调用函数相同，因此需要在方法名后放置括号：

```
superman.fly()
<< 'Up, up and away!'
```

```
superman['fly']()
<< 'Up, up and away!'
```

## 检查属性或方法是否存在

可以使用 `in` 运算符检查对象是否具有特定属性。例如，我们可以使用以下代码检查 `superman` 对象是否具有名为 `city` 的属性：

```
'city' in superman;
<< false
```

或者，您也可以检查属性或方法是否不返回 `undefined`：

```
superman.city !== undefined;
<< false
```

另一种方法是使用 `hasOwnProperty()` 方法。如前所述，对象可以从其他对象继承属性，因此所有对象都有一个名为 `hasOwnProperty()` 的方法。这可以用于检查对象是否具有其自身的属性，而不是从其他对象继承的属性：

```
superman.hasOwnProperty('city');
<< false
superman.hasOwnProperty('name');
<< true
```

此方法将 *仅* 返回属于该特定对象的任何属性，而使用 `in` 或 `!== undefined` 将返回 true，即使该属性是从其他对象继承的（继承将在第 12 章中介绍）。

## 查找对象的所有属性

可以使用 `for in` 循环遍历对象的所有属性和方法。例如，要将 superman 对象的所有属性记录到控制台，可以使用：

```
for(const key in superman) {
  console.log(key + ": " + superman[key]);
}
<< "name: Superman"
<< "real name: Clark Kent"
<< "height: 75"
<< "weight: 235"
<< "hero: true"
<< "villain: false"
<< "allies: Batman,Supergirl,Superboy"
<< "fly: function (){"
  console.log("Up, up and away!");
}
```

在此示例中，我们创建一个名为 key 的变量。然后遍历 superman 对象的属性，使用 key 记录属性名，并使用 superman[key] 查找每个属性的值。

为了确保仅返回对象的自身属性，可以先实现一个快速检查：

```
for(const key in superman) {
if(superman.hasOwnProperty(key)){
console.log(key + ": " + superman[key]);
}
}
```

以下方法将仅遍历对象的自身属性，因此不需要检查以确保忽略继承的属性。

Object.keys() 方法将返回作为参数提供的任何对象的所有键的数组。然后可以遍历此数组以访问对象的所有键：

```
for(const key of Object.keys(superman)) {
  console.log(key);
}
<< name
real name
height
weight
hero
villain
allies
fly
```

ES2017 还添加了 Object.values()，其工作方式相同，但返回对象所有值的数组：

```
for(const value of Object.values(superman)) {
  console.log(value);
}
<< Superman
Clark Kent
75
235
true
false
[ 'Batman', 'Supergirl', 'Superboy' ]
[Function: fly]
```

Object.entries() 也是 ES2017 的一部分，并返回键值对数组。这些键值对以数组形式返回，但可以使用以下表示法进行解构并单独访问：

```
for(const [key,value] of Object.entries(superman)) {
console.log(`${key}: ${value}`);
}
<< name: Superman
real name: Clark Kent
height: 75
weight: 235
hero: true
villain: false
allies: [ 'Batman', 'Supergirl', 'Superboy' ]
fly: [Function: fly]
```

## 添加属性

可以在程序中随时向对象添加新属性和方法。只需将值分配给新属性即可。例如，如果我们想向 superman 对象添加一个新的 city 属性，可以这样做：

```
superman.city = 'Metropolis';
<< 'Metropolis'
```

现在如果我们查看 superman 对象，可以看到它有一个 city 属性：

```
superman
<< { name: 'Superman',
'real name': 'Clark Kent',
height: 75,
weight: 235,
hero: true,
villain: false,
allies: [ 'Batman', 'Supergirl', 'Superboy' ],
fly: [Function: fly]
city: 'Metropolis' }
```

需要注意的是，属性不一定总是按输入顺序出现。对象不是像数组、集或映射那样的有序列表，因此您绝不应该依赖属性按特定顺序排列。

## 更改属性

可以随时使用赋值更改对象属性的值。例如，我们可以像这样更改 "real name" 属性的值：

```
superman['real name'] = 'Kal-El';
<< 'Kal-El'
```

可以通过查看对象来检查更新是否已生效：

```
superman
<< { 'allies': ['Batman', 'Supergirl', 'Superboy'],
  'city': 'Metropolis', 'fly': function () {
  console.log('Up, up and away!');
  }, "height": 75, 'hero': true, 'name': 'Superman', 'real name': 'Kal-El', 'villain': false, 'weight': 235 }
```

## 删除属性

可以使用 `delete` 运算符从对象中删除任何属性。例如，如果我们想从 superman 对象中删除 `fly` 方法，可以输入以下内容：

```
delete superman.fly
<< true
```

现在如果我们查看 superman 对象，可以看到超人已失去飞行能力：

```
superman
<< { 'allies': [ 'Batman', 'Supergirl', 'Superboy' ],
  'city': 'Metropolis', 'real name': 'Kal-El', 'villain': false,
  'weight': 235 }
```

## 嵌套对象

对象甚至可以包含其他对象。这些称为嵌套对象。以下是一个包含其他对象列表的对象示例。它已分配给变量 jla：

```
const jla = {
superman: { realName: 'Clark Kent' },
batman: { realName: 'Bruce Wayne' },
wonderWoman: { realName: 'Diana Prince' },
flash: { realName: 'Barry Allen' },
aquaman: { realName: 'Arthur Curry' },
}
```

可以按顺序引用每个属性名，使用点表示法或方括号表示法来访问嵌套对象中的值：

```
jla.wonderWoman.realName
<< "Diana Prince"
jla['flash']['realName']
<< "Barry Allen"
```

甚至可以混合使用不同的表示法：

```
jla.aquaman['realName']
<< "Arthur Curry"
```

## 对象按引用复制

需要理解的一个重要概念是，对象是按引用分配的。这意味着如果将变量分配给已存在的对象，它将简单地指向内存中完全相同的空间。因此，使用任何引用所做的更改都会影响同一个对象。

在以下示例中，我们创建一个名为 thor 的新对象来代表强大的索尔，并制作一个名为 cloneThor 的副本：

```
const thor = { name: 'Thor'
// more properties here
};

const cloneThor = thor;
```

变量 cloneThor 现在拥有与 thor 对象完全相同的属性。问题是，我们并没有创建 thor 的副本对象；变量 cloneThor 和 thor 都引用完全相同的对象！

如果我们更改 cloneThor 的 name 属性，可以看到这一点：

```
cloneThor.name = 'Clor';
```

现在如果我们检查 thor 对象的 name 属性值，会发现一个问题：

```
thor.name
<< 'Clor'
```

更改 cloneThor 的 name 属性也导致 thor 的 name 属性发生变化。这是因为变量 thor 和 cloneThor 都指向内存中的同一个对象。对任何变量所做的更改都会影响另一个变量。

当使用原始值而不是对象时，不会发生这种情况，如以下示例所示：

```
a = 1;
b = a;
```




此时，a 和 b 的值都将为 1，但如果更改 b 的值，不会影响 a 的值：

```
b = 2;
// check the value of a hasn't changed
a
<< 1
```

## 作为函数参数的对象

对象字面量可以作为参数传递给函数。当参数数量较多时，这很有用，因为它允许按名称和任意顺序提供参数。这意味着在调用函数时，您不必记住输入参数的顺序。

以下示例展示了如何使用名为 greet() 的函数来实现这一点。该函数接受三个参数：

```
function greet({greeting,name,age}) {
  return `${greeting}! My name is ${name} and I am ${age}
  years old.`;
}
```

以下是函数的使用示例。请注意，参数对象中属性的顺序与作为函数参数提供的对象中列出的顺序不同：

```
greet({ greeting: 'What's up dude', age: 10, name: 'Bart'
});
<< 'What's up dude! My name is Bart and I am 10 years
old.'
```

我们可以使用赋值为某些参数提供默认值，就像我们在上一章中看到的那样。在以下示例中，greeting 和 age 参数现在有默认值，但 name 参数仍然必须作为参数提供，否则它将被设置为 undefined：

```
function greet({greeting='Hello', name, age=18}) {
  return `${greeting}! My name is ${name} and I am ${age} years old.`;
}
```

如果省略 greeting 参数，它将被设置为 Hello，但默认值也可以被覆盖，就像我们在下面的示例中对 age 值所做的那样：

```
greet({ name: 'Lisa', age: 8 });
<< 'Hello! My name is Lisa and I am 8 years old.'
```

这种技术被称为使用 **命名参数**，当函数有大量可选参数时经常使用。

## this

关键字 this 指的是它所在的对象。它可以在方法内部用于访问对象的属性。

为了演示 this 的用法，我们将创建一个 dice 对象，它有一个 sides 属性和一个 roll() 方法，该方法返回 1 到边数之间的数字。

以下是创建 dice 对象的代码：

```
const dice = {
  sides: 6,
  roll() {
    return Math.floor(this.sides * Math.random()) + 1;
  }
}
```

这个对象有一个 sides 属性和一个 roll() 方法。在 roll() 方法内部，我们使用 this.sides 来引用对象 sides 属性的值。

我们还使用 Math 对象的 random() 和 floor() 方法来返回 1 到边数之间的数字。

让我们试试看：

```
dice.roll();
<< 5

dice.roll();
<< 3
```

如果我们想更改边数，只需修改 sides 属性即可：

```
dice.sides = 20;
<< 20
```

现在 roll() 方法将返回 1 到 20 之间的随机数，而无需修改它：

```
dice.roll();
<< 12

dice.roll();
<< 18
```

## 命名空间

当共享相同作用域的代码为不同目的使用相同的变量名或函数名时，就会发生命名冲突。这可能看起来不太可能，但想象一下，如果你有大量随时间创建的代码，你可能会在没有意识到的情况下重复使用变量名。如果你使用其他开发者的代码库或在团队中处理代码，这个问题就更可能发生，因为你可能会为函数选择与团队其他成员相同的名称。

解决此问题的一个方法是使用 **对象字面量模式** 为相关函数组创建命名空间。具体做法是创建一个作为命名空间的对象字面量，然后将任何值添加为该对象的属性，将任何函数添加为方法。

例如，在上一章中，我们创建了一些用于计算平方和求平均值的函数。其中一个函数名为 `square()`。这是一个相当通用的名称，想象一下，也可能存在一个用于使用 Canvas API 绘制正方形的 `square()` 函数（这在 **第 14 章** 中介绍），这并不牵强。为了防止这种情况发生，我们可以将所有函数放在一个对象中，从而为它们创建一个命名空间。在下面的示例中，命名空间是 `myMaths`，即包含函数的对象所赋值给的变量名：

```
const myMaths = {
  square(x) {
    return x * x;
  },
  mean(array, callback) {
    if (callback) {
      array.map(callback);
    }
    const total = array.reduce((a, b) => a + b);
    return total / array.length;
  }
};
```

现在，这些函数在调用时需要加上命名空间前缀：

```
myMaths.square(3)
<< 9

myMaths.mean([1,2,3])
<< 2
```

这样可以避免与任何其他名为 square() 的函数发生冲突，因为它们也将在自己的命名空间中定义。例如，使用 canvas API 绘制正方形的函数可能是 myCanvas.square()。

## 内置对象

我们已经看到了 JavaScript 中包含的两个主要内置对象：数组和函数。JavaScript 还有许多其他可以从程序任何位置访问的内置全局对象。它们提供了许多有用的属性和方法，我们将在本节中介绍。

## JSON

JavaScript 对象表示法（JSON）由 Douglas Crockford 于 2001 年发明。它是一种非常流行的轻量级数据存储格式，大量服务使用它进行数据序列化和配置。它常用于在 Web 服务之间交换信息，Twitter、Facebook 和 Trello 等网站也使用它来共享信息。JSON 的优点在于它在人类可读性和机器可读性之间取得了平衡。

JSON 是我们刚刚看到的对象字面量表示法的字符串表示。但是，有几个关键区别：

- 属性名称必须用双引号括起来
- 允许的值为双引号字符串、数字、true、false、null、数组和对象
- 函数不是允许的值

下面显示了披风斗士的 JSON 字符串表示：

```
const batman = {"name": "Batman","real name": "Bruce Wayne","height": 74, "weight": 210, "hero": true, "villain": false, "allies": ["Robin","Batgirl","Superman"]};
```

JSON 作为数据存储格式越来越流行，许多编程语言现在都有专门用于解析和生成它的库。自 ECMAScript 5 以来，有一个全局 JSON 对象，它具有允许在 JavaScript 中执行此操作的方法。

parse() 方法采用 JSON 格式的数据字符串并返回一个 JavaScript 对象：

```
JSON.parse(batman);
<< { name: 'Batman',
'real name': 'Bruce Wayne',
height: 74,
weight: 210,
hero: true,
villain: false,
allies: [ 'Robin', 'Batgirl', 'Superman' ] }
```

stringify() 方法则相反，它采用 JavaScript 对象并返回 JSON 数据字符串，如示例所示：

```
const wonderWoman = {
  name: 'Wonder Woman',
  'real name': 'Diana Prince',
  height: 72,
  weight: 165,
  hero: true,
  villain: false,
  allies: [ 'Wonder Girl', 'Donna Troy', 'Superman' ],
  lasso: function() {
    console.log('You will tell the truth!');
  }
}

JSON.stringify(wonderWoman);
<< '{"name":"Wonder Woman","real name":"Diana Prince","height":72,"weight":165,"hero":true,"villain":false,"allies":["Wonder Girl","Donna Troy","Superman"]}'
```

请注意，lasso 方法会被 stringify() 方法简单地忽略。

您还可以添加一个 space 参数，它会在每个键值对之间添加新行，这在浏览器中显示结果时很有用：

```
JSON.stringify(wonderWoman, null, " ");
<< '{\n"name": "Wonder Woman",\n "real name": "Diana\n Prince",\n "height": 72,\n "weight": 165,\n "hero": true,\n "villain": false,\n "allies": [\n "Wonder Girl",\n "Donna\n Troy",\n "Superman"\n ]\n}'
```

这些方法在使用 Ajax 请求向 Web 服务器发送数据和从 Web 服务器接收数据时特别有用（参见第 13 章），或者在使用 localStorage 在用户机器上存储数据时（参见第 14 章）也很有用。JSON 数据在不同服务之间很容易交换，因为大多数语言和协议都能将数据解释为文本字符串——并且只需将其存储为基本文本文件。

## Math 对象

Math 对象是一个内置对象，具有表示数学常数的多个属性，以及执行多种常见数学运算的方法。

Math 对象的所有属性和方法都是不可变的，无法更改。

## 数学常数

Math 对象有八个属性，表示一组常用的数学常数。请注意，它们都以大写字母命名，这是常量值的命名惯例：



Math.PI // 圆周长与直径之比
<< 3.141592653589793

Math.SQRT2 // 2的平方根
<< 1.4142135623730951

Math.SQRT1_2 // 2的平方根的倒数
<< 0.7071067811865476

Math.E // 欧拉常数
<< 2.718281828459045

Math.LN2 // 2的自然对数
<< 0.6931471805599453

Math.LN10 // 10的自然对数
<< 2.302585092994046

Math.LOG2E // 欧拉常数的以2为底的对数
<< 1.4426950408889634

Math.LOG10E // 欧拉常数的以10为底的对数
<< 0.4342944819032518

## 数学方法

Math对象还拥有多种方法，用于执行各种有用的数学运算。

## 绝对值

Math.abs()方法返回一个数的绝对值。因此，如果该数是正数，它将保持不变；如果是负数，它将变为正数：

```
Math.abs(3);
<< 3
```

```
Math.abs(-4.6);
<< 4.6
```

## 舍入方法

Math.ceil()方法将数字向上舍入到下一个整数，如果已经是整数则保持不变：

```
Math.ceil(4.2);
<< 5

Math.ceil(8);
<< 8

Math.ceil(-4.2);
<< -4
```

Math.floor()方法将数字向下舍入到下一个整数，如果已经是整数则保持不变：

```
Math.floor(4.2);
<< 4

Math.floor(8);
<< 8

Math.floor(-4.2);
<< -5
```

Math.round()方法将数字四舍五入到最接近的整数：

```
Math.round(4.5);
<< 5

Math.round(4.499);
<< 4

Math.round(-4.2);
<< -4
```

ES6还引入了Math.trunc()方法，它返回数字的整数部分——即在小数点处截断：

```
Math.trunc(4.9);
<< 4

Math.trunc(-4.2);
<< -4
```

## 幂和根

Math.exp()方法将数字提升到欧拉常数的幂：

```
Math.exp(1); // This is Euler's constant
<< 2.718281828459045

Math.exp(0); // Any number to the power of 0 is 1
<< 1

Math.exp(-3);
<< 0.049787068367863944
```

Math.pow()方法将任何数字（第一个参数）提升到另一个数字（第二个参数）的幂：

```
Math.pow(3, 2); // 3 squared
<< 9

Math.pow(4.5, 0); // Any number to the power of 0 is 1
<< 1

Math.pow(27, 1/3); // A nice way to do cube roots
<< 3
```

Math.sqrt()方法返回数字的正平方根：

```
Math.sqrt(121);
<< 11

Math.sqrt(2); // same as Math.SQRT2
<< 1.4142135623730951

Math.sqrt(-1); // imaginary numbers aren't supported!
<< NaN
```

Math.cbrt()方法在ES6中引入，返回数字的立方根：

```
Math.cbrt(8);
<< 2

Math.cbrt(-1000);
<< -10
```

Math.hypot()方法也在ES6中引入。它返回所有参数平方和的平方根。这可以用于计算直角三角形的斜边：

```
Math.hypot(3,4); // returns the square root of 3 squared + 4 squared
<< 5

Math.hypot(2,3,6); // more than 2 arguments can be used
<< 7
```

## 对数方法

Math.log()方法返回数字的自然对数：

```
Math.log(Math.E); // Natural logs have a base of Euler's constant
<< 1

Math.log(1); // log of 1 is zero
<< 0

Math.log(0); // You can't take the log of zero
<< -Infinity

Math.log(-2); // You can't take logs of negative numbers
<< NaN
```

ES6中添加了以2和10为底的对数：

```
Math.log2(8); // 8 is 2 to the power of 3
<< 3

Math.log10(1000000); // 1 million is 10 to the power 6
<< 6
```

## 最大值和最小值方法

Math.max()方法返回其参数中的最大数字：

```
Math.max(1,2,3);
<< 3

Math.max(Math.PI, Math.SQRT2, Math.E);
<< 3.141592653589793
```

而Math.min()方法不出所料地返回给定参数中的最小数字：

```
Math.min(1,2,3);
<< 1

Math.min(Math.PI, Math.SQRT2, Math.E);
<< 1.4142135623730951
```

## 三角函数

Math对象还拥有标准的三角函数，在处理几何对象时非常有用。这些函数的所有角度都以弧度为单位。

> **弧度**
> 
> 弧度是角度测量的标准单位，等于圆心对应于所张弧的角度。

## 舍入误差

如果你需要这些计算的精确答案，请小心，因为后台的舍入误差意味着返回值通常略有不准确。下面的示例中突出显示了一些此类误差。处理浮点小数时，这是可以预期的。计算机在处理小数分数时会遇到很多麻烦（因为它们使用二进制），答案可能因平台而异。另一个问题是，使用Math.PI得到的π值仅精确到16位有效数字，这会影响整体精度。这些问题也取决于实现，这意味着它们依赖于运行它们的JavaScript引擎和操作系统，而不是语言本身！因此，在同一操作系统上使用不同的网页浏览器，或在不同的操作系统上使用相同的网页浏览器，可能会得到略有不同的答案！这些舍入误差对大多数Web应用程序来说不应该是大问题。每当执行任何计算时，请确保你的程序不依赖于精确答案，而是具有一定的容错度。如果你发现需要更高的精度，可以考虑使用decimal.js库²。

2. https://github.com/MikeMcI/decimal.js/

Math.sin()返回角度的正弦：

```
Math.sin(Math.PI/6); // this calculation contains rounding errors, it should be 0.5
<< 0.49999999999999994
```

Math.cos()返回角度的余弦：

```
Math.cos(Math.PI/6);
<< 0.8660254037844387
```

Math.tan()返回角度的正切：

```
Math.tan(Math.PI/4); // another rounding error, this should be 1
<< 0.9999999999999999

Math.tan(Math.PI/2); // this should be NaN or Infinity
<< 16331778728383844
```

Math.asin()返回数字的反正弦。结果是一个角度：

```
Math.asin(1);
<< 1.5707963267948966
```

Math.acos()返回数字的反余弦。结果是一个角度：

```
Math.acos(0.5);
<< 1.0471975511965976
```

Math.atan()返回数字的反正切。结果是一个角度：

```
Math.atan(Math.sqrt(3)); // Same as Math.PI/3
<< 1.0471975511965976
```

ES6还添加了双曲函数sinh()、cosh()和tanh()的方法，以及它们的反函数：

```
Math.sinh(1);
<< 1.1752011936438014

Math.asinh(1.1752011936438014);
<< 1

Math.cosh(0);
<< 1

Math.acosh(1);
<< 0

Math.tanh(10);
<< 0.99999999958776927

Math.atanh(0.99999999958776927); // rounding error here
<< 9.999999995520374
```

## 随机数

Math.random()方法用于生成随机数，在编写程序时非常有用。调用该方法将生成0（包含）到1（不包含）之间的数字，如下所示：

```
Math.random();
<< 0.7881970851344265
```

要生成0到另一个数字之间的随机数，可以将该值乘以该数字。以下代码生成0到6之间的随机数：

```
6 * Math.random();
<< 4.580981240354013
```

如果要生成随机整数，可以使用之前看到的Math.floor()方法来删除返回值的小数部分。以下代码生成0到5之间的随机整数（永远不会是6，因为它总是向下舍入）：

```
Math.floor(6 * Math.random());
<< 4
```

尝试编写一个在两个值之间生成随机数的函数是一个有用的练习。

## Date对象

Date对象包含日期和时间的信息。每个对象代表时间中的一个特定时刻。

### 构造函数

构造函数用于使用new运算符创建新的日期对象：

```
const today = new Date();
```

变量today现在指向一个Date对象。要查看日期是什么，我们使用所有对象都有的toString()方法：

```
today.toString();
<< 'Tue Feb 14 2017 16:35:18 GMT+0000 (GMT)'
```

如果未提供参数，日期将默认为当前日期和时间。可以通过将日期作为参数提供给构造函数来创建任何日期的Date对象。这可以以多种形式写成字符串：

```
const christmas = new Date('2017 12 25');
christmas.toString();
<< 'Mon Dec 25 2017 00:00:00 GMT+0000 (GMT)'

const chanukah = new Date('12 December 2017');
// First day of Chanukah
```



```
chanukah.toString();
<< 'Tue Dec 12 2017 00:00:00 GMT+0000 (GMT)'

const eid = new Date('Sunday, June 25, 2017');
// Eid-al-Fitr
eid.toString();
<< 'Sun Jun 25 2017 00:00:00 GMT+0100 (BST)'
```

正如你所见，传递给 Date 构造函数的字符串可以有多种格式。不过，为了更一致，最好将日期的每个信息作为单独的参数提供。可提供的参数如下：

```
new Date(year,month,day,hour,minutes,seconds,milliseconds)
```

这是一个示例：

```
const solstice = new Date(2017, 5, 21);
// Summer Solstice
solstice.toString();
<< 'Wed Jun 21 2017 00:00:00 GMT+0100 (BST)'
```

请记住，计算机程序从零开始计数，因此一月是 0，二月是 1，依此类推，直到十二月为 11。

另一种方法是使用时间戳，即表示自纪元（1970 年 1 月 1 日）以来的毫秒数的单个整数参数：

```
const diwali = new Date(1508367600000);
diwali.toString();
<< 'Thu Oct 19 2017 00:00:00 GMT+0100 (BST)'
```

## 纪元

纪元是 1970 年 1 月 1 日。这是一个任意日期，在编程中用作测量日期的时间参考点。这允许将日期表示为自纪元以来的秒数的整数。这会产生一个非常大的数字，并且在 2038 年存在一个潜在问题，届时自纪元以来的秒数将大于 2,147,483,647，这是许多计算机作为有符号 32 位整数能够处理的最大值。幸运的是，此问题不会影响 JavaScript 日期，因为它使用浮点数而不是整数，因此可以处理更大的值。

## Getter 方法

日期对象的属性无法直接查看或更改。相反，它们有一系列称为 Getter 方法的方法，用于返回有关日期对象的信息，例如月份和年份。

创建日期对象后，它将可以访问所有 Getter 方法。大多数方法都有两个版本——一个返回本地时间的信息，另一个使用协调世界时 (UTC)。getTime()、getTimezoneOffset() 和 getYear() 方法没有 UTC 等效方法。

## UTC

UTC 是世界调节时钟的主要时间标准。它于 1960 年正式制定，与格林威治标准时间 (GMT) 大致相同。主要区别在于 UTC 是由科学界定义的标准，而 GMT 不是。

getDay() 和 getUTCDay() 方法用于查找日期对象所在的星期几。它返回一个数字，从星期天的 0 开始，到星期六的 6：

```
diwali.getDay(); // it's on a Thursday
<< 4
```

getDate() 和 getUTCDate() 方法返回日期对象的月份中的日期（请注意，这些值从 1 开始计数，而不是 0，因此它们返回实际的月份日期）：

```
diwali.getDate(); // it's on the 19th
<< 19
```

getMonth() 和 getUTCMonth() 方法可用于查找日期对象的月份。它返回一个整数，但请记住从 0 开始计数；因此一月是 0，二月是 1，依此类推，直到十二月为 11：

```
diwali.getMonth(); // it's in October
<< 9
```

getFullYear() 和 getUTCFullYear() 方法返回日期对象的年份。还有一个 getYear() 方法，但它不符合 Y2K 标准，因此不应使用：

```
diwali.getYear(); // broken for years after 2000
<< 117
diwali.getFullYear(); // use this instead
<< 2017
```

还有 getHours()、getUTCHours()、getMinutes()、getUTCMinutes()、getSeconds()、getUTCSeconds()、getMilliseconds() 和 getUTCMilliseconds() 方法，用于返回午夜以来的小时、分钟、秒和毫秒。

getTime() 方法返回表示自纪元以来的毫秒数的时间戳：

```
diwali.getTime();
<< 1508367600000
```

这对于按固定时间量递增日期很有用。例如，一天可以表示为 1000 * 60 * 60 * 24 毫秒：

```
const christmasEve = new Date(christmas.getTime() - 1000 * 60 * 60 * 24) // one day before Christmas
christmasEve.toString();
<< "Fri Dec 26 2014 00:00:00 GMT+0000 (GMT)"
```

getTimezoneOffset() 方法返回计算机本地时间与 UTC 之间的分钟差。例如，我的时区目前与 UTC 相同，因此它返回 0：

```
new Date().getTimezoneOffset();
<< 0
```

## Setter 方法

前一节中介绍的大多数 Getter 方法都有对应的 Setter 方法。这些方法可用于更改 Date 对象中保存的日期值。每个方法都接受一个表示要更新到的值的参数。这些方法返回更新后的日期对象的时间戳。

例如，我们可以更改 diwali 变量中存储的日期值，使其包含 2018 年排灯节的日期，即 2018 年 11 月 7 日星期三：

```
diwali.setDate(7);
<< 1507330800000
```

```
diwali.setMonth(10); // November is month 10
<< 1510012800000
diwali.setFullYear(2018);
<< 1541548800000
```

请注意，这些函数返回的值是表示自纪元以来的毫秒数的时间戳。要查看实际日期，我们需要使用 toString() 方法：

```
diwali.toString();
<< 'Wed Nov 07 2018 00:00:00 GMT+0000 (GMT)'
```

还有 setHours()、setUTCHours()、setMinutes()、setUTCMinutes()、setSeconds()、setUTCSeconds()、setMilliseconds() 和 setUTCMilliseconds() 方法，可用于编辑 Date 对象的时间部分。

或者，如果你知道日期的时间戳，可以使用 setTime() 方法：

```
diwali.setTime(1447200000000);
<< 1541548800000
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_219_0.png)

## RegExp 对象

正则表达式（或简称 RegExp）是一种可用于搜索字符串中与模式匹配内容的模式。常见用途是“查找和替换”类型的操作。例如，假设你要查找任何以 "ing" 结尾的单词，可以使用正则表达式 /[a-zA-Z]+ing$/ 。

如果这个例子看起来有点令人困惑，不用担心，随着本节的深入，它会变得清晰。正则表达式看起来可能有点奇怪；事实上，它们有点像一门黑暗的艺术，足以写满一整本书！不过，在操作文本字符串时，它们确实很有用，因此我们将在此介绍一些基础知识，并建议你在读完本书后进行进一步阅读。

以下是一些供好奇者参考的资源：

- 在线正则表达式测试器
- 正则表达式 101
- Jeffrey Fried 编著的《精通正则表达式》
- 正则表达式信息

## 创建正则表达式

创建正则表达式有两种方法。第一种也是推荐的方法是使用我们已经见过的字面量表示法，即将正则表达式写在正斜杠之间：

```
const pattern = /[a-zA-Z]+ing$/;
```

或者，可以使用 new 运算符和构造函数创建 RegExp 对象的新实例：

```
const pattern = new RegExp( '[a-zA-Z]+ing' );
```

请注意，在最后一个示例中，反斜杠字符需要使用两次。

使用字面量正则表达式输入更少，但使用构造函数也有优势，因为它允许你使用字符串创建正则表达式，这在正则表达式来自用户输入（例如表单）时很有用。构造函数还允许你使用变量创建正则表达式：

```
const language = 'JavaScript';
const pattern = new RegExp(language);
```

## RegExp 方法

创建正则表达式对象后，可以使用 test() 方法查看字符串（作为参数传递给该方法）是否与正则表达式模式匹配。如果模式在字符串中，则返回 true，否则返回 false。

下面可以看到 test() 方法的示例，使用我们之前创建的同一模式来测试单词是否以 "ing" 结尾：

```
pattern.test(' joke ');
<< false

pattern.test(' joking ');
<< true

pattern.test(' jokingly ');
<< false
```

exec() 方法的工作方式与 test() 方法相同，但它不返回 true 或 false，而是返回一个包含找到的第一个匹配项的数组，如果没有匹配项则返回 null：



```
pattern.exec('joke');
<< null

pattern.exec('joking');
<< [ 'joking', index: 0, input: 'joking' ]
```

## 基本正则表达式

在最基本的层面上，正则表达式只是一串字符，因此以下内容将匹配字符串 "JavaScript"：

```
const pattern = /JavaScript/;
<< /JavaScript/
```

## 字符组

字符组可以放在方括号内。这个字符组表示方括号内的任意一个字符。例如，以下正则表达式匹配任何元音字母：

```
const vowels = /[aeiou]/
<< /[aeiou]/
```

字符序列也可以通过在第一个和最后一个字符之间放置连字符 [-] 来表示；例如，所有大写字母可以表示为：

```
/[A-Z]/
```

数字 0-9 可以表示为：

```
/[0-9]/
```

如果在带括号的字符序列开头放置 ^ 字符，它会否定该序列，因此以下正则表达式表示任何*不是*大写字母的字符：

```
/[^A-Z]/
```

这些组可以与字母结合，形成更复杂的模式。例如，以下正则表达式表示字母 J（小写或大写），后跟一个元音字母，后跟一个小写 v，后跟一个元音字母：

```
pattern = /[Jj][aeiou]v[aeiou]/;
<< /[Jj][aeiou]v[aeiou]/

pattern.test('JavaScript');
<< true

pattern.test('jive');
<< true

pattern.test('hello');
<< false
```

## 正则表达式属性

正则表达式是对象，并具有以下属性：

- 全局属性使模式返回所有匹配项。默认情况下，模式只查找第一个匹配项。

- 忽略大小写属性使模式不区分大小写。默认情况下，它们区分大小写。

- 多行属性使模式支持多行。默认情况下，模式会在行尾停止。

以下标志可以放在正则表达式字面量之后以更改默认属性：

- g 将全局属性设置为 true

- i 将忽略大小写属性设置为 true

- m 将多行属性设置为 true

例如，以下正则表达式将匹配 "JavaScript" 或 "Javascript"，因为忽略大小写属性设置为 true：

```
pattern = /java/i
<< /java/i

pattern.test('JavaScript');
<< true
```

这些属性可以使用点表示法检查，但一旦创建了正则表达式，就无法更新，如以下示例所示：

```
pattern = /java/i
<< /java/i

pattern.ignoreCase // checking it is true
<< true

pattern.ignoreCase = false // this won't work
<< false

pattern.ignoreCase // has it changed? Nope!
<< true
```

将忽略大小写属性更改为 false 的唯一方法是重新定义正则表达式：

```
pattern = /java/
<< /java/
```

## 特殊字符

在正则表达式中，有许多字符具有特殊含义，通常称为元字符：

- . 匹配任何字符，但换行符除外

- \w 匹配任何单词字符，相当于 [A-Za-z0-9_]

- \W 匹配任何非单词字符，相当于 [^A-Za-z0-9_]

- \d 匹配任何数字字符，相当于 [0-9]

- \D 匹配任何非数字字符，相当于 [^0-9]

- \s 匹配任何空白字符，相当于 [ \t\r\n\f]

- \S 匹配任何非空白字符，相当于 [^ \t\r\n\f]

## 修饰符

修饰符可以放在标记之后，以处理该标记的多个出现：

- ? 使正则表达式中的前一个标记可选

- * 匹配前一个标记的一次或多次出现

- + 匹配前一个标记的一次或多次出现

- {n} 匹配前一个标记的 n 次出现

- {n,} 至少匹配模式的 n 次出现

- {,m} 最多匹配前一个标记的 m 次出现

- {n,m} 至少匹配 n 次且最多匹配 m 次前一个标记的出现

- ^ 标记字符串中第一个字符之前的位置

- $ 标记字符串中最后一个字符之后的位置

任何特殊字符或修饰符都可以使用反斜杠转义。因此，如果要匹配问号 ?，则需要使用正则表达式 /\?/。

例如，以下正则表达式将匹配以 J 开头，后跟一个或多个元音字母，然后是任何字母或数字并以 ing 结尾的内容：

```
pattern = /J[aeiou]+\w+ing$/
<< /J[aeiou]+\w+ing/
```

如我们所见，它现在匹配单词 'Joking' 和 'Jeering'：

```
pattern.test('Joking');
<< true

pattern.test('Jeering');
<< true
```

## 贪婪和惰性修饰符

上面的所有修饰符都是贪婪的，这意味着它们会匹配尽可能长的字符串。可以通过在修饰符后添加额外的 ? 将其转换为匹配尽可能短字符串的惰性修饰符。

例如，考虑字符串 abracadabra：

```
const word = 'abracadabra';
```

贪婪模式 /a.+a/ 将返回整个字符串，因为它是匹配 a、后跟众多字符并以 a 结尾的模式的最长字符串：

```
const greedyPattern = /a.+a/;
greedyPattern.exec(word);
<< [ 'abracadabra', index: 0, input: 'abracadabra' ]
```

惰性模式 /a.+?a/ 将 + 修饰符更改为 +?。这将只返回字符串 'abra'，因为这是匹配 a 后跟一些字符并以 a 结尾的模式的最短字符串。

```
const lazyPattern = /a.+?a/;
lazyPattern.exec(word);
<< [ 'abra', index: 0, input: 'abracadabra' ]
```

## 实际示例

如果我们要查找 PDF 文件并有一个文件名列表，可以使用此正则表达式来查找它们（当然，假设它们具有 .pdf 扩展名）：

```
const pdf = /.*\.pdf$/;
```

这将查找零次或多次的任意字符，后跟一个转义的句点，后跟必须位于字符串末尾的字母 pdf：

```
pdf.test('chapter5.pdf');
<< true
```

```
pdf.test('report.doc');
<< false
```

## 字符串方法

有许多字符串方法接受正则表达式作为参数。

我们在第 2 章中看到的 split() 方法也可以接受正则表达式，用于将字符串拆分为数组的独立元素。以下示例使用正则表达式，每次出现一个或多个空白字符时拆分字符串：

```
'Hello World!'.split(/\s+/); //
<< ['Hello', 'World!']
```

match() 方法返回所有匹配项的数组。默认情况下，只返回第一个：

```
'JavaScript'.match(/[aeiou]/); // return the first vowel
<< ['a']
```

可以使用 g 标志返回所有匹配项：

```
'JavaScript'.match(/[aeiou]/g); // return an array of all
the vowels
<< ['a', 'a', 'i']
```

search() 方法返回第一个匹配项的位置：

```
"I'm learning JavaScript".search(/java/i);
<< 13
```

如果没有匹配项，则返回 -1：

```
"I'm learning JavaScript".search(/ruby/i);
<< -1
```

replace() 方法将任何匹配项替换为另一个字符串。以下示例将所有元音字母替换为 '*' 字符：

```
'JavaScript'.replace(/[aeiou]/ig, '*');
<< 'J*v*Scr*pt'
```

## 匹配组

可以通过将子模式放在括号内在正则表达式中创建子模式。这些称为捕获组。对这些的任何匹配项都将存储在匹配项数组中。

每个捕获组根据其在模式中出现的位置编号。例如，第一个捕获组将编号为 1，第二个为 2，依此类推。匹配项还将存储在特殊的预定义变量 $1、$2 等中。

为了演示这一点，这里有一个示例，它搜索字符串并将任何 HTML 锚标记替换为 Markdown^9 表示法：

```
const link = "<a href='https://www.sitepoint.com'
title='Oh Yeah!'>Awesome Web Resources</a>"
const mdLink = link.replace(/<a
```

9. https://daringfireball.net/projects/markdown/





-> href='(.*)'.*>(.*)<\/a>g, "[$2]($1)");
mdLink
<- [精彩 Web 资源](https://www.sitepoint.com)

该示例包含两个捕获组——第一个捕获 href 属性内的任何文本并将其存储在变量 $1 中，第二个捕获锚点标签内的文本并将其存储在变量 $2 中。然后可以使用这些匹配项使用 Markdown 创建链接。

## Quiz Ninja 项目

现在是时候再次审视我们的 Quiz Ninja 项目了。我们将把问题作为对象存储在数组中。打开 main.js 并在文件顶部输入以下内容：

```
const quiz = [
  { name: "Superman", realName: "Clark Kent" },
  { name: "Wonder Woman", realName: "Diana Prince" },
  { name: "Batman", realName: "Bruce Wayne" },
];
```

数组中的每个元素都包含我们测验中使用的超级英雄的信息。这些对象取代了我们在前几章中使用的嵌套数组，并具有 name 和 realName 属性，这些属性将用于形成问题和答案。

现在我们将对上一章中创建的函数进行命名空间处理。我们通过将它们放入名为 game 的对象中来实现这一点，该对象将作为命名空间。这意味着对象外部对函数的任何外部引用都需要替换为 game.function()，对象内部则替换为 this.function()。

在问题数组下方添加以下代码：

```
const game = {
start(quiz){
this.questions = [...quiz];
this.score = 0;
// main game loop
for(const question of this.questions){
this.question = question;
this.ask();
}
// end of main game loop
this.gameOver();
},
ask(){
const question = `What is ${this.question.name}'s real
name?`;
const response = prompt(question);
this.check(response);
},
check(response){
const answer = this.question.realName;
if(response === answer){
alert(`Correct!`);
this.score++;
} else {
alert(`Wrong! The correct answer was ${answer}`);
}
},
gameOver(){
alert(`Game Over, you scored ${this.score} point${this.score
!== 1 ? 's' : ''}`);
}
}
```

之后，我们必须编辑启动游戏的函数，使其包含命名空间：

```
game.start(quiz);
```

保存这些更改，然后再试着玩一次游戏。同样，我们并没有实际添加任何功能，但通过将所有函数放入一个对象中，我们使代码更加有条理。这将使在后续章节中扩展功能变得更加容易。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_232_0.png)

5-1. Quiz Ninja

您可以在 CodePen 上查看实时示例¹⁰。

10. https://codepen.io/daz4126/pen/GExXBJ

## 章节总结

- 对象是放在花括号 { } 内的键值对集合。
- 对象具有可以是任何 JavaScript 值的属性。如果它是函数，则称为 *方法*。
- 对象的属性和方法可以使用点表示法或方括号表示法访问。
- 对象是可变的，这意味着它们的属性和方法可以被更改或删除。
- 对象可以用作函数的参数，这允许以任何顺序输入参数，或省略参数。
- 可以通过将对象放在对象中来创建嵌套对象。
- JSON 是一种便携式数据格式，使用 JavaScript 对象字面量来交换信息。
- `Math` 对象提供对多个数学常数的访问。
- `Math` 对象可用于执行数学计算。
- `Date` 对象可用于创建日期对象。
- 创建 `Date` 对象后，可以使用 getter 方法访问有关该日期的信息。
- 创建 `Date` 对象后，可以使用 setter 方法更改有关该日期的信息。
- `RegExp` 对象可用于创建正则表达式。

现在我们已到达本书第一部分的结尾，您应该对 JavaScript 编程语言基础有很好的掌握。但 JavaScript 最初是为在浏览器中使用而设计的，因此在下一章中，我们将探讨如何使用 JavaScript 与网页进行交互。

# 第 6 章

## 文档对象模型

文档对象模型 (DOM) 允许您访问网页元素，并通过添加和删除元素、更改元素的顺序、内容和属性，甚至更改其样式来实现与页面的交互。

在本章中，我们将涵盖以下主题：

- DOM 简介
- 获取元素 —getElementById, getElementsByClassName, getElementsByTagName, querySelector 和 querySelectorAll
- 导航 DOM
- 获取和设置元素的属性
- 通过创建动态标记来更新 DOM
- 更改元素的 CSS
- 我们的项目 — 我们将动态地将每个问题插入 HTML 中

## 文档对象模型

### 什么是 DOM？

文档对象模型，简称 DOM，将 HTML 文档表示为形成树状结构的连接节点网络。

DOM 将网页上的一切都视为节点。HTML 标签、这些标签内的文本以及标签的属性都是节点。HTML 标签是根节点，文档的其他每个部分都是此节点的子节点。

请参阅以下 HTML 示例：

```
<p class='warning'>Something has gone
← <em>very</em> wrong!</p>
```

这可以表示为下面所示的树形图。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_236_0.png)

6-1. DOM 树

DOM 实际上并不是 JavaScript 的一部分，因为它是 *与语言无关* 的（尽管 JavaScript 是迄今为止与其最常一起使用的语言）。这意味着它可以用于任何编程语言，而不仅仅是 JavaScript。我们可以使用 JavaScript 通过一个名为 `document` 的特殊内置对象来访问和修改网页的不同部分。

### DOM 的历史

在 Web 早期，Netscape 和 Microsoft 等浏览器厂商开发了自己访问和修改网页部分的不同方式。起初，他们倾向于关注图像、链接和表单等常见页面元素——这被称为动态 HTML (DHTML)。这些方法被称为 DOM 级 0，或旧版 DOM。其中一些更常见的方法，例如用于选择图像和表单的方法，仍可在当前 DOM 中使用。

万维网联盟 (W3C) 开始标准化该过程，并于 1998 年创建了 DOM 级 1。这引入了一个完整的网页模型，允许导航其每个部分。

DOM 级 2 规范于 2000 年发布，引入了流行的 getElementById() 方法，这使得访问网页上的特定元素变得容易得多。DOM 级 3 规范于 2004 年发布，从那以后 W3C 已放弃使用级别。DOM 规范作为活跃标准¹开发。

尽管进行了标准化，但浏览器并不总是一致地实现 DOM，因此在过去很难为其编程。幸运的是，自 Internet Explorer 8 以来，DOM 支持已变得更加一致，现代浏览器现在实现了当前的 DOM 级 3。它们还在每次更新中实现更多新的 DOM 级 4 功能。

### 示例网页

为了说明本章中涵盖的 DOM 概念，我们将使用一个包含标题和三个段落元素的基本网页。将以下代码保存为名为 heroes.html 的文件：

```
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Justice League</title>
</head>
<body>
<header>
<h1 id="title">Justice League</h1>
</header>
<ul id="roster">
<li class='hero'>Superman</li>
<li class='villain hero' id='bats'>Batman</li>
<li class='hero'>Wonder Woman</li>
</ul>
</body>
</html>
```

下面是带有 roster 类的 <ul> 元素的节点树图：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_238_0.png)

> **那些额外的文本节点是怎么回事？**
>
> 此图中似乎有一些额外的 #text 节点，即使在没有文本的地方也是如此。这是因为 DOM 还将 HTML 文档中的任何空白存储为文本节点。

由于我们使用的是浏览器，跟随本章示例的最佳方法是使用网页浏览器内置的控制台（我们在第一章中讨论过如何使用它）。这将允许您输入与网页元素交互的命令并查看结果。下面的屏幕截图显示了打开控制台的页面。





![](img/e25e4472c1fc278a7ec6b680e8bc627d_239_0.png)

## 6-3. 使用控制台

### 控制台快捷方式

以下是一些有用的快捷方式，可帮助你在使用控制台时加快速度：

- 按下 TAB 键会自动补全任何方法，并应显示可能方法的列表
- 按下向上箭头键将选择之前输入的命令

### 获取元素

DOM 提供了多种方法，允许我们访问页面上的任何元素。这些方法将返回一个节点对象或一个节点列表，后者是类数组对象。这些对象随后可以分配给变量并进行检查或修改。

例如，我们可以通过在浏览器控制台中输入以下代码来访问网页的 body 元素，并将其分配给变量 body：

```
const body = document.body;
```

现在我们有了对 body 元素的引用，可以检查其类型：

```
typeof body;
<< "object";
```

这是一个特殊的 Node 对象，带有许多属性和方法，我们可以使用它们来查找关于 body 元素的信息或修改它。

例如，我们可以使用 nodeType 属性来查找节点的类型：

```
body.nodeType;
<< 1
```

所有节点都有一个数字代码来表示其类型。这些代码在下表中汇总。

| 代码 | 类型 |
|------|------|
| 1 | 元素 |
| 2 | 属性 |
| 3 | 文本 |
| 8 | 注释 |
| 9 | body |

表中未涵盖其他类型，但这些类型不用于 HTML 文档。如表所示，代码 1 确认 body 是一个元素节点。

我们还可以使用 nodeName 属性来查找元素的名称：

```
body.nodeName;
<< "BODY"
```

请注意，元素名称以大写字母返回。

这是对浏览器中显示内容的实时引用。你可以通过将光标悬停在控制台中的引用上，并在主视口中看到它被高亮显示，如下图所示：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_241_0.png)

## 6-4. 高亮显示引用

### 旧版 DOM 快捷方法

有一些来自 DOM Level 0 的方法，仍可用于访问常用元素。这些方法包括：

- Document.body 返回网页的 body 元素。
- Document.images 返回文档中所有图像的节点列表。
- Document.links 返回所有带有 href 属性的 <a> 元素和 <area> 元素的节点列表。
- Document.anchors 返回所有带有 name 属性的 <a> 元素的节点列表。
- Document.forms 返回文档中所有表单的节点列表。在我们在第 8 章介绍表单时将使用它。

### 并非真正的数组

节点列表是类数组对象，但它们不是数组。你可以使用索引表示法访问每个项目。例如，`document.images[0]` 将返回文档中所有图像节点列表中的第一个图像。

它们还有一个 `length` 属性，可以使用 `for` 循环遍历每个元素，如下所示：

```
for (let i = 0; i < document.images.length ; i++) {
  // do something with each image using document.images[i]
}
```

节点列表没有其他数组方法，如 slice、splice 和 join。不过，ES6 使将节点列表转换为数组变得非常容易。你可以使用 Array.from() 方法：

```
const imageArray = Array.from(document.images);
```

或者你可以使用展开运算符：

```
const imageArray = [...document.images];
```

一旦节点列表被转换为数组，你就可以在其上使用所有数组方法。

### 通过 ID 获取元素

getElementById() 方法名副其实。它返回一个引用，指向作为参数给定的具有唯一 id 属性的元素。例如，我们可以通过在控制台中编写以下代码来获取 heroes.html 页面中 id 为 title 的 <h1> 标题元素的引用：

```
const h1 = document.getElementById('title');
```

每个 id 属性都应该仅对应一个元素（请确保遵循此规则——HTML 解析器不强制执行此规则，但如果代码中有多个元素具有相同的 ID，可能会发生奇怪的事情）。此方法将返回一个引用，指向作为参数提供的 ID 的唯一元素。因此，它是在文档中查找元素的一种非常快速的方法。它还得到所有主要浏览器的支持，可能是访问网页上元素最常用的方法。

如果不存在提供的 ID 的元素，则返回 null。

### 通过标签名获取元素

getElementsByTagName() 将返回一个实时节点列表，包含所有作为参数提供的标签名的元素。例如，我们可以使用以下代码获取文档中的所有列表项（HTML 标签为 <li>）：

```
const listItems = document.getElementsByTagName('li');
```

由于这是一个节点列表，我们可以使用索引表示法来查找列表中的每个单独段落：

```
listItems[0];
<< <li class='hero'>Superman</li>
listItems[1];
<< <li class='vigilante hero' id='bats'>Batman</li>
listItems[2];
<< <li class="hero">Wonder Woman</li>
```

如果文档中没有给定标签名的元素，则返回一个空节点列表。

### 通过类名获取元素

getElementsByClassName() 将返回一个实时节点列表，包含所有作为参数提供的类名的元素。例如，我们可以使用以下代码返回所有带有 hero 类的元素集合：

```
const heroes = document.getElementsByClassName('hero');
```

请注意，在这种情况下，返回的集合与我们之前查找所有列表项时返回的集合完全相同。

页面上有三个元素具有 hero 类名，我们可以通过查询 length 属性来测试：

```
heroes.length;
<< 3
```

请注意，如果没有给定类的元素，仍然会返回一个 HTML 集合，但其长度为 0：

```
document.getElementsByClassName('villain').length;
<< 0
```

document.getElementsByClassName 在所有主要现代浏览器中都受支持，但仅在 Internet Explorer 9 及更高版本中受支持。

### 查询选择器

document.querySelector() 方法允许你使用 CSS 表示法查找文档中与作为参数提供的 CSS 选择器匹配的第一个元素。如果没有元素匹配，它将返回 null。

document.querySelectorAll() 方法也使用 CSS 表示法，但返回文档中与 CSS 查询选择器匹配的所有元素的节点列表。如果没有元素匹配，它将返回一个空节点列表。

这两者都是非常强大的方法，可以模拟讨论过的所有方法，并允许对返回哪些元素节点进行更精细的控制。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_245_0.png)

例如，以下代码可以用来代替 document.getElementById()：

```
document.querySelector('#bats');
<< <li class="vigilante hero" id="bats">Batman</li>
```

而以下代码可以用来代替 document.getElementsByClassName：

```
document.querySelectorAll('.hero');
<< NodeList [<li class="hero">, <li id="bats">, <li class="hero">]
```

请注意，这不是一个 *live* 节点列表。有关实时节点列表的更多详细信息，请参见本章后面的部分。

CSS 查询选择器是指定页面上非常精确项目的一种强大方式。例如，CSS 伪选择器也可用于定位特定元素。以下代码例如，将仅返回文档中的最后一个列表项：

```
const wonderWoman = document.querySelector('li:last-child');
```

`querySelector()` 方法可以在 *任何* 元素上调用，而不仅仅是在 `document` 上。例如，我们可以使用以下代码获对 `<ul>` 元素的引用：

```
const ul = document.querySelector('ul#roster');
```

现在我们可以在这个元素上使用 `querySelector()` 方法，来查找 id 为 'bats' 的 `<li>` 元素：

```
const batman = ul.querySelector('li#bats')
```

所有现代浏览器都支持这些方法，Internet Explorer 从第 8 版开始也支持。Internet Explorer 第 8 版仅理解 CSS2.1 选择器（因为这是它支持的最高 CSS 级别），因此复杂的 CSS3 表示法，如 `ul ~ p:empty`（查找同时也是 `<ul>` 元素兄弟节点的任何空 `<p>` 元素）将无法工作。





## jQuery

jQuery 是一个流行的 JavaScript 框架，它使得使用 CSS 样式语法在页面上查找元素变得非常容易。它在后台尽可能使用 document.querySelectorAll()。例如，jQuery 代码 `$('#ul#roster').find('li#bats');` 基本上与我们之前的示例做的是同一件事：

```
const ul = document.querySelector('ul#roster');
ul.querySelector('li#bats')
```

## 在 DOM 树中导航

节点对象拥有许多用于在文档树中导航的属性和方法。一旦你获得了对某个元素的引用，就可以沿着文档树查找其他节点。让我们关注示例中文档树的特定部分。每个节点与 Batman 节点的关系如下所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_247_0.png)

6-5: 超级英雄 DOM 树

childNodes 属性是相关节点的所有子节点的列表。以下示例将返回 id 属性为 roster 的元素的所有子节点：

```
const heroes = document.getElementById('roster');
```

```
heroes.childNodes
<< NodeList [#text " "
, <li class="hero">, #text " "
, <li id="bats">, #text " "
, <li class="hero">, #text " "
, <li class="hero">, #text " "
```

请注意，childNodes 属性返回元素的*所有*子节点。这将包括任何文本节点，并且由于空格被视为文本节点，此集合中通常会有空文本节点。

children 属性仅返回该节点的*元素*子节点，因此会忽略任何文本节点。请注意，这仅从 Internet Explorer 9 版本开始支持。

```
heroes.children // this will only contain list items
<< HTMLCollection [ <li class="hero">, <li id="bats">, <li class="hero">, <li class="hero"> ] (4)
heroes.children.length
<< 3
```

firstChild 属性返回节点的第一个子节点：

```
heroes.firstChild
<< #text " "
```

而 lastChild 属性返回节点的最后一个子节点：

```
heroes.lastChild
<< #text " "
```

使用这些属性时要小心——第一个或最后一个子节点通常可能是文本节点，即使它只是由一些空格生成的空字符串（在上面的两个示例中都可以看到）。

例如，你可能期望 <ul> 元素的第一个子节点是 <li> 元素，最后一个子节点也是 <li> 元素，但实际上它们都是文本节点，由 <ul> 和 <li> 标签之间的空格字符生成：

parentNode 属性返回元素的父节点。以下代码返回 roster 节点，因为它是 wonderWoman 节点的父节点：

```
const wonderWoman = document.querySelector('ul#roster li:last-child');
wonderWoman.parentNode
<< <ul id="roster">...</ul>
```

nextSibling 属性返回同一父节点的下一个相邻节点。如果该节点是该父节点的最后一个子节点，则返回 null：

```
wonderWoman.nextSibling
<< #text " "
```

previousSibling 属性返回前一个相邻节点。如果该节点是该父节点的第一个子节点，则返回 null：

```
wonderWoman.previousSibling
<< #text " "
```

再次说明，这些方法查找的是下一个和前一个节点，而不是元素，因此它们通常会返回一个空白文本节点，如上面的示例所示。

使用这些属性可以让你在整个文档树中导航。

## 查找节点的值

查找元素中包含的文本实际上比听起来更棘手。例如，变量 wonderWoman 有一个包含以下 HTML 的 DOM 节点：

```
<li class="hero">Wonder Woman</li>
```

它显然包含文本 Wonder Woman，但这保存在一个文本节点中，该文本节点是 <li> 元素节点的第一个子节点：

```
const textNode = wonderWoman.firstChild;
<< "Wonder Woman"
```

现在我们有了对文本节点的引用，可以使用 nodeValue 方法查找其中包含的文本：

```
textNode.nodeValue;
<< "Wonder Woman"
```

我们也可以使用 textContent 属性查找此值。这将以字符串形式返回元素的文本内容：

```
wonderWoman.textContent
<< "Wonder Woman"
```

请注意，Internet Explorer 8 版本不支持 textContent 属性，但拥有 innerText 属性，其工作方式类似。

## 获取和设置属性

所有 HTML 元素都有许多可能的属性，例如 class、id、src 和 href。DOM 拥有众多 getter 和 setter 方法，可用于查看、添加、删除或修改这些属性的任何值。

### 获取元素的属性

getAttribute() 方法返回作为参数提供的属性的值：

```
wonderWoman.getAttribute('class');
<< "hero"
```

如果元素没有给定属性，则返回 null：

```
wonderWoman.getAttribute('src');
<< null
```

### 设置元素的属性

setAttribute 可以更改元素属性的值。它接受两个参数：你想要更改的属性，以及该属性的新值。

例如，如果我们想要将 wonderWoman 变量中元素的 class 更改为 villain，可以使用以下代码：

```
wonderWoman.setAttribute('class', 'villain');
<< undefined
```

```
wonderWoman.getAttribute('class');
<< "villain"
```

如果元素没有某个属性，可以使用 setAttribute 方法将其添加到元素中。例如，我们可以为 wonderWoman 元素添加一个 id 为 amazon：

```
wonderWoman.setAttribute('id', 'amazon');
wonderWoman.getAttribute('id');
<< 'amazon'
```

### 点表示法

旧版 DOM 允许使用点表示法访问属性，如下所示：

```
wonderWoman.id;
<< 'amazon'
```

现在如果我们查看 wonderWoman 变量，可以看到更改已生效，因为这是对元素的实时引用：

```
wonderWoman
<< <li class="villain" id="amazon">Wonder Woman</li>
```

此表示法仍然受支持，尽管某些属性名称（如 class 和 for）是 JavaScript 中的保留字，因此我们需要改用 className 和 htmlFor。

## 元素的类

### className 属性

正如我们所见，可以使用 setAttribute() 方法修改元素的类名。还有一个 className 属性，允许直接设置元素的类。此外，它还可用于查找 class 属性的值：

```
wonderWoman.className;
<< "villain"
```

我们可以使用以下代码将类改回 hero：

```
wonderWoman.className = 'hero'
<< "hero"
```

> ### 更新 className 时要小心
> 
> 通过赋值更改元素的 className 属性将覆盖元素上已设置的所有其他类。
> 
> 可以通过改用 classList 属性来避免此问题。

### classList 属性

classList 属性是元素拥有的所有类的列表。它拥有一些方法，使修改元素的类变得更加容易。它在所有现代浏览器以及 Internet Explorer 10 版本及以上中受支持。

add 方法可用于向元素添加类，而不会覆盖已存在的任何类。例如，我们可以为 wonderWoman 元素添加一个 warrior 类：

```
wonderWoman.classList.add('warrior');
```

现在我们可以检查它是否已添加：

```
wonderWoman.className;
<< 'hero warrior'
```

remove 方法将从元素中移除特定类。例如，我们可以使用以下代码移除 warrior 类：

```
wonderWoman.classList.remove('warrior');
```

toggle 是一个特别有用的方法，如果元素没有该类则会添加它，如果元素已有该类则会移除它。如果添加了类则返回 true，如果移除了类则返回 false。例如：

```
wonderWoman.classList.toggle('hero'); // will remove the
'hero' class
<< false

wonderWoman.classList.toggle('sport'); // will add the
'hero' class back
<< true
```

contains 方法将检查元素是否具有特定类：

```
wonderWoman.classList.contains('hero');
<< true
```

```
wonderWoman.classList.contains('villain');
<< false
```





## classList 和旧版本的 IE

不幸的是，classList 属性仅适用于 Internet Explorer 10 及以上版本，因此如果你想支持旧版本的 Internet Explorer，可以创建一个函数，向元素添加一个额外的类，而不仅仅是替换当前类。addClass 函数将元素和要添加的新类名作为参数。它使用一个简单的 if 块来检查元素 className 属性的值是否为真。如果是，它会将新类追加到当前类的末尾；否则，它会简单地将新类设置为元素的类：

```
function addClass(element,newClass){
if (element.className) {
element.className = element.className + ' ' + newClass;
} else {
element.className = newClass;
}
return element.className;
}
```

让我们在 wonderWoman 元素上测试一下，该元素已经有一个 hero 类：

```
addClass(wonderWoman,'warrior');
<< "hero warrior"
```

## 创建动态标记

迄今为止，我们已经了解了如何访问网页的不同元素并获取它们的信息。我们还了解了如何更改元素的属性。在本节中，我们将学习如何创建新元素并将其添加到页面，以及编辑已存在的元素并删除任何不需要的元素。

## 创建元素

document 对象有一个 createElement() 方法，它以标签名作为参数并返回该元素。例如，我们可以通过在控制台中编写以下内容，在内存中创建一个作为 DOM 片段的新列表项：

```
const flash = document.createElement('li');
```

目前，此元素为空。要添加一些内容，我们需要创建一个文本节点。

## 创建文本节点

可以使用 document.createTextNode() 方法创建文本节点。它接受一个参数，即包含要放入节点的文本的字符串。让我们创建要放入新元素的文本：

```
const flashText = document.createTextNode('Flash');
```

现在我们有了一个元素节点和一个文本节点，但它们尚未链接在一起——我们需要将文本节点追加到段落节点。

## 追加节点

每个节点对象都有一个 appendChild() 方法，它会将另一个节点（作为参数传入）作为子节点添加。我们希望新创建的文本节点成为列表元素节点的子节点。这意味着是 flash 对象调用该方法，并将 flashText 作为其参数：

```
flash.appendChild(flashText);
```

现在我们有一个包含所需文本的 <li> 元素。因此，每次想要创建带有文本内容的新元素时，要遵循的过程如下：

- 1. 创建元素节点
- 2. 创建文本节点
- 3. 将文本节点追加到元素节点

可以通过每个元素对象都有的 textContent 属性来简化此过程。它会将文本节点添加到元素中，而无需追加，因此上面的代码可以写成如下形式：

```
const flash = document.createElement('li');
flash.textContent = 'Flash';
```

尽管这将步骤从三个减少到了两个，但仍可能变得重复，因此编写一个函数来简化此过程很有用。这就是我们接下来要做的。

## 创建元素的函数

当我们创建新的列表项元素时，我们只指定了标签类型和其中的文本。这些将构成我们函数的参数。然后函数将执行我们用于创建新元素的两个步骤，并返回该元素：

```
function createElement (tag,text) {
const el = document.createElement(tag);
el.textContent = text;
return el
}
```

让我们通过创建另一个新的列表项元素来试一下：

```
const aquaman = createElement('li','Aquaman');
```

现在我们可以用一行代码而不是三行代码来创建新元素。是时候将这些新元素添加到我们的示例页面中了。

## 将元素添加到页面

我们已经了解了 appendChild() 方法。它可以在节点上调用以添加新子节点。新节点将始终添加到任何现有子节点的末尾。以下示例将我们上面创建的 flash 元素添加到 <ul> 元素的末尾，如下所示：

```
heroes.appendChild(flash);
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_258_0.png)

6-6. 追加子节点

appendChild 方法很有用，因为你通常希望将新元素添加到列表底部。但是，如果你想将新元素放置在两个现有元素之间呢？

insertBefore() 方法会在标记中将新元素放置在另一个元素之前。重要的是，此方法是在父节点上调用的。它接受两个参数：第一个是要添加的新节点，第二个是你希望它放置在其前面的节点（有用的想法是参数的顺序就是它们在标记中出现的顺序）。例如，我们可以使用以下代码行将之前创建的 aquaman 元素放置在 wonderWoman 元素之前：

```
heroes.insertBefore(aquaman, wonderWoman);
```

这将产生如下所示的输出。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_259_0.png)

6-7. 在前插入

appendChild() 和 insertBefore() 方法也可用于移动 DOM 中已存在的标记。这是因为对单个 DOM 元素的引用在页面中只能存在一次，因此如果你使用多个插入和追加，只有最后一个会生效。如果一个元素需要在文档中的几个不同位置出现，则在每次插入前都需要对其进行克隆。

这可以通过在 wonderWoman 元素上使用 appendChild() 方法来体现。由于它已经存在，它只是将其位置移动到 <ul> 元素的末尾，如下所示：

```
heroes.appendChild(wonderWoman);
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_260_0.png)

6-8. 移动现有节点

有些令人恼火的是，没有 insertAfter() 方法，因此你需要确保可以访问正确的元素，以将元素放置在你想要的精确位置。

## 从页面中移除元素

可以使用 removeChild() 方法从页面中移除元素。此方法在父节点上调用，并有一个参数，即要移除的节点。它返回对已移除节点的引用。例如，如果我们想移除 aquaman 元素，将使用以下代码：

```
heroes.removeChild(aquaman);
<< <li>Aquaman</li>
```

如下所示，它已被移除。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_261_0.png)

6-9. 移除子节点

因为我们对元素有引用，所以如果需要，可以轻松地将其放回文档中：

```
heroes.appendChild(aquaman);
```

## 替换页面上的元素

replaceChild() 方法可用于用一个节点替换另一个节点。它在父节点上调用，并有两个参数：新节点和要替换的节点。例如，如果我们想更改构成页面标题的 <h1> 标签的内容，可以用新文本节点替换文本节点，如下所示：

```
const h1 = document.getElementById('title');
const oldText = h1.firstChild;
const newText = document.createTextNode('Justice League of America');
```

```
h1.replaceChild(newText, oldText);
```

下图显示文本现已更改为“Justice League of America”。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_262_0.png)

6-10. 替换元素

## innerHTML

innerHTML 元素属性作为 HTML5 的一部分进行了标准化，尽管它已得到所有主要浏览器的支持。它将元素的所有子元素作为 HTML 字符串返回。如果元素包含许多其他元素，则会返回所有原始 HTML。在以下示例中，我们可以看到 id 为 roster 的 <ul> 元素内部包含的所有 HTML：

```
heroes.innerHTML = `
<li class="hero">Superman</li>
<li class="vigilante hero" id="bats">Batman</li>
`;
```



<li class="hero">神奇女侠</li>

innerHTML属性也是可写的，可以用于在元素内部放置一段HTML。这会将字符串中包含的原始HTML替换掉节点的所有子节点。这省去了你创建新文本节点的麻烦，因为过程是自动完成并插入DOM的。它也比使用标准DOM方法快得多。例如，我们之前修改过的标题文本可以用一行代码更改：

```
h1.innerHTML = 'Suicide Squad';
```

innerHTML属性的威力在你想向文档中插入大量HTML时会更加明显。与其单独创建每个元素和文本节点，不如直接将原始HTML作为字符串输入。相关节点会自动添加到DOM树中。例如，我们可以更改<ul>元素中包含的所有内容：

```
heroes.innerHTML = '<li>Harley Quinn</li><li>Deadshot</li><li>Killer Croc</li><li>Enchantress</li><li>Captain Boomerang</li><li>Katana</li><li>Slipknot</li>';
```

这将移除<ul>元素的所有子元素，并用提供的HTML字符串替换它们，如下所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_264_0.png)

6-11. innerHTML属性

> ### 使用innerHTML插入的脚本不会运行
>
> 为防止通过`innerHTML`向页面添加恶意内容，`<script>`标签内的任何代码都不会执行。

## 实时集合

由`document.getElementsByClassName()`和`document.getElementsByTagName()`方法返回的节点列表是实时集合，会随页面变化自动更新。例如，如果添加了带有类`hero`的新元素，或移除了现有元素，节点列表会自动更新，无需再次调用该方法。因此，出于性能原因不鼓励使用它，但它很有用。

要查看示例，请再次重新加载页面以将DOM重置为原始状态。让我们看看`<ul>`元素中有多少个元素：

```
const heroes = document.getElementById( 'roster' );
```

```
const list = heroes.children;
list.length
<< 3
```

现在移除蝙蝠侠元素：

```
const batman = document.getElementById('bats');
<< undefined
heroes.removeChild(batman);
list.length;
<< 2
```

在集合中按索引引用元素时也需要小心，因为添加或移除标记时索引可能会改变。例如，wonderWoman元素最初可以通过以下代码访问：

```
heroes.children[2];
<< undefined
```

但现在它指向undefined，因为集合中索引2的位置没有内容；这是因为蝙蝠侠元素已从DOM中动态移除，这意味着节点列表中剩余元素的索引现在会发生变化。

## 更新CSS

每个元素节点都有一个style属性。它可以用于动态修改网页上任何元素的呈现方式。

要查看示例，请再次重新加载页面以重置DOM。我们可以使用以下代码为超人元素添加红色边框：

```
const heroes = document.getElementById('roster');
const superman = heroes.children[0];

superman.style.border = "red 2px solid";
<< "red 2px solid"
```

## 驼峰命名属性

任何由连字符分隔的CSS属性名都必须使用camelCase表示法编写，即删除连字符并将下一个字母大写，因为连字符不是属性名中的合法字符。

例如，CSS属性background-color变为backgroundColor。我们可以使用以下代码将超人背景颜色改为绿色：

```
superman.style.backgroundColor = 'blue';
<< "blue"
```

或者，我们在第5章中看到的括号表示法也可以使用，这意味着CSS属性可以作为字符串提供，不需要camelCase表示法：

```
superman.style['background color'] = 'blue';
<< "blue"
```

你可以在下方看到此更改。

## 正义联盟

- 超人
- 蝙蝠侠
- 神奇女侠

6-12. 更改样式

## 消失术

一个特别有用的CSS属性是`display`属性。它可以用于根据需要使页面上的元素消失和重新出现：

你可以使用以下代码隐藏超人元素：

```
superman.style.display = 'none';
<< "none"
```

你可以在下方看到效果。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_268_0.png)

6-13. 隐藏元素

可以通过将display属性改回block来使元素重新出现：

```
superman.style.display = 'block';
<< "block"
```

## 检查样式属性

style属性也可以用于查看元素上设置了哪些CSS样式，但不幸的是，它仅适用于内联样式和使用JavaScript设置的样式。这意味着它排除了外部样式表中的样式，而外部样式表是设置样式最常见的方式。

有一个名为getComputedStyle()的函数，可以检索作为参数传入的元素的所有样式信息。这是一个只读属性，因此仅用于查找元素样式的信息。

例如，如果你想获取应用于超人元素的所有样式，可以使用以下代码：

```
getComputedStyle(superman);
<< CSSStyleDeclaration {0: "alt", 1:
=> "animation-delay", 2: "animation-direction", 3:
"animation-duration", 4: "animation-fill-mode", 5:
"animation-iteration-count", 6: "animation-name", 7:
"animation-play-state", 8: "animation-timing-function", 9:
"background-attachment", ...}
```

如你所见，它返回一个对象（更具体地说，是一个CSSStyleDeclaration对象），其中包含应用于该元素的所有CSS样式的属性-值对列表。在此示例中，有超过200个，尽管CSSStyleDeclaration对象具有一些内置方法来帮助提取信息。例如，如果我想了解元素的color属性，可以在控制台中使用以下代码：

```
getComputedStyle(superman).getPropertyCSSValue('color').cssText
<< "rgb(0, 0, 0)"
```

这告诉我们文本颜色是rgb(0, 0, 0)，即黑色。

你可以在Mozilla开发者网络上阅读更多关于getComputedStyle()函数3和CSSStyleDeclaration 4对象的内容。

> ### 这在某些浏览器中会导致错误
>
> 某些浏览器（如Chrome）不允许访问CSSStyleDeclaration对象的方法，例如getPropertyCSSValue()，因此尝试使用它们会导致错误。

## 谨慎使用

虽然这样即时编辑元素样式可能看起来很有用，但更好的做法是动态更改元素的类，并将每个类的相关样式保存在单独的样式表中。

例如，如果你想在超人元素周围添加红色边框（出于某种原因突出显示它），可以使用我们之前看到的方法：

```
superman.style.border = 'red 2px solid';
```

更好的替代方案是添加一个名为highlighted的类：

```
superman.classList.add('highlighted');
```

然后在单独的样式表文件中添加以下CSS：

```
.highlighted{
border: red 2px solid;
}
```

如果后来决定更改高亮元素的外观，这样做会提供更多灵活性。只需在CSS层面进行更改，而无需在JavaScript代码中查找。然而，有时你可能无法访问样式表或其类，在这种情况下，你将不得不使用JavaScript动态更改CSS。

## Quiz Ninja 项目

既然我们已经了解了文档对象模型，就可以开始添加一些动态标记来显示测验中的问题了。这意味着我们不再需要那么多警告对话框。





# Chapter 7

## 事件

首先要做的是通过将 index.html 更新为以下内容，在 HTML 中添加一些空的 `<div>` 元素：

```html
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<meta name='description' content='A JavaScript Quiz Game'>
<!-- Game -->
<title>Quiz Ninja</title>
<link rel='stylesheet' href='styles.css'>
</head>
<body>
<section class='dojo'>
<div class='quiz-body'>
<header>
<div id='score'>Score:
<strong>0</strong>/<strong>5</strong></div>
<h1>Quiz Ninja!</h1>
</header>
<div id='question'></div>
<div id='result'></div>
<div id='info'></div>
</div>
</section>
<script src='main.js'></script>
</body>
```

我们添加了四个 `<div>` 元素，用于显示问题并提供关于用户是否正确回答问题的反馈。我们还在 `<header>` 内添加了一个 `<div>` 元素，可在游戏进行时用于显示得分。

这些元素的 ID 属性将充当钩子，使我们能够使用 `document.getElementById()` 方法轻松访问该元素。这些内容将放在名为 view 的对象中，因为它们都与视图相关。在 main.js 文件的开头（问题数组之后）添加以下代码：

```javascript
// View Object
const view = {
score: document.querySelector('#score strong'),
question: document.getElementById('question'),
result: document.getElementById('result'),
info: document.getElementById('info'),
render(target, content, attributes) {
for(const key in attributes) {
target.setAttribute(key, attributes[key]);
}
target.innerHTML = content;
}
};
```

这使用 document.querySelector() 方法来访问我们需要的元素并将其分配给变量。例如，id 为 question 的 div 可以在 JavaScript 代码中使用 view.question 访问。

我们还添加了一个名为 render() 的辅助函数，可用于更新页面上元素的内容。该函数有三个参数：第一个是显示内容的元素，第二个是要更新的内容，最后一个是可添加到元素的任何 HTML 属性对象。

该函数会遍历作为第三个参数提供的任何属性，并使用 setAttribute() 方法将其更新为提供的值。然后它使用 innerHTML 属性使用提供的内容更新 HTML。

现在我们需要更新游戏对象中的一些函数，以便更新 HTML。

目前我们仍需要继续使用对话框，因为如果没有它们，JavaScript 将不会停止运行，游戏将无法进行。不过别担心，我们很快就不再需要它们了。

我们将在显示信息的同时更新 HTML。这意味着需要更新以下方法：

```javascript
ask(){
const question = 'What is ${this.question.name}'s real name?';
view.render(view.question,question);
const response = prompt(question);
this.check(response);
},
check(response) {
const answer = this.question.realName;
if(response === answer){
view.render(view.result,'Correct!',{'class':'correct'});
alert('Correct!');
this.score++;
view.render(view.score,this.score);
} else {
view.render(view.result,'Wrong! The correct answer was ${answer}',{'class':'wrong'});
alert('Wrong! The correct answer was ${answer}');
},
}
gameOver(){
view.render(view.info,'Game Over, you scored ${this.score} point${this.score === 1 ? 's' : ''}');
}
```

在大多数情况下，我们在每个 alert() 或 prompt() 对话框显示相同信息的地方都放置了对 view.render() 的调用。我们还使用了 view.render() 方法来更新得分（如果玩家获得任何积分）。

不幸的是，如果你在浏览器中打开 index.html 尝试玩这个测验，直到所有对话框都显示完毕后才会注意到很大的区别。你会注意到 HTML 也在后台更新，如下面的截图所示：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_274_0.png)

6-14. 当前测验

这肯定开始看起来更好了，尽管如果能在整个游戏过程中都看到 HTML 更新的结果就更好了。不过别担心，因为我们很快就不再使用提示了。

我们利用 DOM 知识动态更新页面上的标记。我们还继续将任何与视图相关的属性和方法保存在单独的对象中，以保持代码的有序性。

你可以在 CodePen⁵ 上查看实时示例。

## 章节摘要

5. https://codepen.io/daz4126/pen/LLdjwv

文档对象模型（DOM）是将 HTML 页面表示为节点树的一种方式。

document.getElementById()、document.getElementsByClassName()、document.getElementsByTagName() 和 document.querySelector() 可用于访问页面上的元素。

parentNode()、previousSibling()、nextSibling()、childNodes() 和 children() 方法可用于在 DOM 树中导航。

元素的属性可以使用 getAttribute() 方法访问，并使用 setAttribute() 方法更新。

createElement() 和 createTextNode() 方法可用于即时创建动态标记。

可以使用 appendChild() 和 insertBefore() 方法将标记添加到页面。

可以使用 replaceChild() 方法替换元素，并使用 removeChild() 方法删除元素。

innerHTML 属性可用于将原始 HTML 直接插入 DOM。

可以通过访问 style 属性来更改元素的 CSS 属性。

现在我们已经学习了如何导航和动态更新网页的标记，是时候开始与它进行交互了。在下一章中，我们将介绍 JavaScript 语言的一个基本部分：事件。

# Chapter 7

## 事件

我们在上一章中了解到，DOM 是一个接口，允许你使用 JavaScript 与网页进行交互。事件是 DOM 的另一部分，它们提供了网页与用户交互之间的链接。每当用户与网页交互时（例如单击链接、按键或移动鼠标），都会发生一个事件，我们的程序可以检测并响应该事件。

在本章中，我们将介绍以下主题：

- 事件简介
- 添加事件监听器
- 事件对象
- 鼠标、键盘和触摸事件
- 移除事件监听器
- 阻止默认行为
- 事件传播
- 项目 – 我们将添加一个可单击以启动游戏的开始按钮

### 事件监听器

想象一下，你正在等待一封非常重要的电子邮件，需要在邮件一到达就立即采取行动，但你也有一些 JavaScript 编程要做。你可以每隔几分钟检查一次电子邮件，看消息是否到达，但这会对你开发下一个杀手级应用的进度造成很多中断。更不用说你可能无法在消息到达的那一刻检查电子邮件，因此可能为时已晚，无法采取行动。显而易见的答案是设置一个通知，一旦电子邮件到达就会弹出。你可以放心地编程，而不必不断检查电子邮件的干扰，因为一旦电子邮件到达，你就会听到令人满意的提示音。

JavaScript 中的事件监听器的工作方式大致相同。它们就像设置一个通知，在发生某事时提醒你。程序不需要不断检查是否发生了事件，事件监听器会在事件发生时通知它，程序然后可以做出适当响应。这样，程序在等待事件发生时可以继续处理其他任务。

例如，假设在你的程序中，当用户单击页面时你希望发生某事。检查用户是否单击的代码可能如下示例所示（JavaScript 实际上并非如此工作，因此此代码无法正常工作，尽管这是某些编程语言的工作方式）：

```javascript
if (click) {
doSomething();
} else {
// carry on with rest of the program
```




这种方法的问题是，程序必须不断返回到这个 if 块来检查点击是否发生。这有点像每隔几分钟就要查看一次电子邮件。这被称为编程中的阻塞式方法，因为检查点击会阻止程序的其余部分运行。

另一方面，JavaScript 使用非阻塞式方法，利用事件监听器来监听页面上的任何点击。每次点击页面时，都会调用回调函数。因此，程序在等待点击事件发生的同时，可以继续处理其余代码。

以下代码可用于向文档附加事件监听器，当用户在页面上任何位置点击时触发：

```
document.body.addEventListener("click", doSomething);
```

事件监听器添加到页面上的元素中，是我们在上一章中遇到的 DOM 的一部分。在上面的示例中，事件监听器已添加到文档的 body 元素。当页面的任何部分被点击时，它将调用函数 doSomething()。在此之前，程序将继续运行其余代码。

### 点击事件

当用户使用鼠标点击、按下 Enter 键或轻触屏幕时，会发生点击事件，这使其成为一个非常有用的通用事件，涵盖多种交互类型。

## 内联事件处理程序

浏览器中处理事件的原始方法是使用直接添加到标记中的内联属性。以下示例向段落元素添加了一个 onclick 事件处理程序：

```
<p onclick="console.log('You Clicked Me!')">Click Me</p>
```

当用户点击段落时，引号内的 JavaScript 代码将被运行。这种方法在现代浏览器中仍然有效，但出于多种原因不推荐使用：

- JavaScript 代码与 HTML 标记混合在一起，违背了非侵入式 JavaScript 的概念，该概念主张 JavaScript 代码应保留在 HTML 之外。
- 每个事件类型只能向元素附加一个事件处理程序。
- 事件处理程序的代码隐藏在标记中，使得难以找到这些事件的声明位置。
- JavaScript 代码必须以字符串形式输入，因此在使用撇号和引号时需要小心。

出于这些原因，最好避免使用内联事件处理程序，这里仅为了完整性而包含它们，以防你在网上的一些代码示例中看到它们。

## 较旧的事件处理程序

另一种方法是使用所有节点对象都具有的事件处理程序属性。这些属性可以分配给一个函数，当事件发生时将调用该函数。以下示例会在点击页面时向控制台记录一条消息：

```
document.onclick = function (){ console.log('You clicked on the page!'); }
```

这种方法是对内联事件处理程序的改进，因为它将 JavaScript 保留在 HTML 标记之外。它也得到了良好支持，几乎在所有浏览器中都可用。不幸的是，它仍然有每个事件只能使用一个函数的限制。

## 使用事件监听器

处理事件的推荐方法，也是当前标准，是使用事件监听器。它们在 DOM 级别 2 中概述，允许多个函数独立地附加到不同的事件。它们在所有现代浏览器中都受支持，尽管仅从 Internet Explorer 9 版本开始支持。

addEventListener() 方法在节点对象上调用，即应用事件监听器的节点。例如，此代码将向文档的 body 附加一个事件监听器：

```
document.body.addEventListener('click', doSomething);
```

addEventListener() 方法也可以在没有节点的情况下调用，在这种情况下，它应用于全局对象，通常是整个浏览器窗口。

第一个参数是事件类型，第二个参数是事件发生时调用的回调函数。还有一个第三个参数，我们将在本章后面介绍。

在下一个示例中，我们向整个页面添加一个点击事件监听器（因为调用 addEventListener 方法时前面没有节点引用），并将匿名函数用作回调：

```
addEventListener('click', () => alert('You Clicked!'));
```

或者，可以声明一个命名函数，然后在事件监听器中引用它：

```
function doSomething() {
alert('You Clicked!');
}
```

addEventListener('click', doSomething);

请注意，当函数用作事件监听器的参数时，函数名后不应放置括号；否则，函数实际上会在设置事件监听器时被调用，而不是在事件发生时调用！

## 旧版 IE 中的支持

所有现代浏览器现在都支持这些事件监听器。不幸的是，情况并非一直如此，旧版 Internet Explorer（8 版本及以下）使用不同的语法。如果你需要支持这些浏览器（如果你需要，我同情你！），John Resig 有一个简单的解决方案，用于创建跨浏览器的添加和删除事件函数。1

## 示例代码

要测试本章中的示例，请创建一个名为 events.html 的文件，其中包含以下 HTML 代码。这包括一些段落元素，我们将在本章中向它们附加事件监听器：

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Events Examples</title>
<style>
p {
    width: 200px;
    height: 200px;
    margin: 10px;
    background-color: #ccc;
    float: left;
}
.highlight {
    background-color: red;
}
</style>
</head>
<body>
<p id='click'>Click On Me</p>
<p id='dbClick'>Double Click On Me</p>
<p id='mouse'>Hover On Me</p>
<script src="main.js"></script>
</body>
</html>
```

现在将以下代码添加到与 events.html 保存在同一文件夹中的名为 main.js 的文件：

```
function doSomething(){
console.log('Something Happened!');
}
addEventListener('click', doSomething);
```

现在尝试在打开控制台的浏览器中打开 events.html，然后点击页面上的任何位置。你应该在控制台中看到以下消息：

```
<< Something Happened!
```

## 事件对象

每当事件处理程序由事件触发时，就会调用回调函数。此函数会自动接收一个事件对象作为参数，其中包含有关事件的信息。

要查看此示例，请将 main.js 文件中的 `doSomething()` 函数更改为以下内容：

```
function doSomething(event){
 console.log(event.type);
 }
```

现在在浏览器中刷新 events.html 页面，然后再次尝试点击。每次点击时，你应该在控制台中看到以下内容：

```
<< click
```

在示例中，`type` 属性用于告诉我们记录的事件类型是点击事件。

### 参数命名

参数不必命名为 `event`。它可以使用任何合法的变量名，尽管将其命名为 `event` 可以使代码更易于阅读。许多开发者通常将其缩写为 `e`。

### 事件类型

`type` 属性返回发生的事件类型，例如前面示例中的 `click`。不同类型的事件将在下一节中讨论。

### 事件目标

`target` 属性返回触发事件的节点的引用。如果将 `doSomething()` 函数更改为以下内容，它将在控制台中显示一条消息，告诉我们点击了哪个节点：

```
function doSomething(event){
console.log(event.target);
}
```

例如，如果你点击其中一个段落，控制台中应该会出现类似以下的内容：

```
<< <p id='click'>Click On Me</p>
```

### 事件坐标

有多种方法可以找到鼠标事件发生的位置。

screenX 和 screenY 属性显示事件发生位置相对于屏幕左侧和顶部的像素数。

clientX 和 clientY 属性显示事件发生位置相对于正在使用的客户端（通常是浏览器窗口）左侧和顶部的像素数。

pageX 和 pageY 属性显示事件发生位置在文档中相对于左侧和顶部的像素数。此属性会考虑页面是否已滚动。

所有这些事件属性都相似，但又有细微差别。它们对于找出点击发生的位置或鼠标光标的位置很有用。要查看这些属性返回的坐标，请将 doSomething() 函数更改为以下内容：

```
function doSomething(event){
console.log(`screen: ${event.screenX},${event.screenY}`,
`page: (${event.pageX},${event.pageY}), client:
(${event.clientX},${event.clientY})`)
}
```




## 事件类型

有多种类型的事件，从视频播放结束到资源下载完成不等。你可以在 Mozilla 开发者网络（Mozilla Developer Network）的 Events 页面上查看完整列表。²

在本节中，我们将重点介绍使用鼠标、键盘和触摸时发生的一些更常见的事件。

### 鼠标事件

我们已经看到，当鼠标按钮被点击时会发生 click 事件。还有 mousedown 和 mouseup 事件。这两个事件都在 click 事件触发之前发生。

要查看此操作，请删除 main.js 中的所有代码，并用以下代码替换：

```
const clickParagraph = document.getElementById('click');

clickParagraph.addEventListener('click', () =>
  console.log('click');
);
clickParagraph.addEventListener('mousedown', () =>
  console.log('down');
);
clickParagraph.addEventListener('mouseup', () =>
  console.log('up');
);
```

尝试在页面上任意位置点击，你应该会看到以下顺序触发所有三个事件：

```
<< mousedown
mouseup
click
```

还有 dblclick 事件，当用户双击附加了事件监听器的元素时会发生。要查看此示例，我们将向示例中的第二个段落（ID 为 dblclick）附加一个事件监听器。将以下代码添加到 main.js：

```
const dblclickParagraph =
  document.getElementById('dblclick');
dblclickParagraph.addEventListener('dblclick', highlight);

function highlight(event){
  event.target.classList.toggle('highlight');
}
```

现在，如果你双击第二个段落，当 highlight 类被切换开关时，它应该会改变颜色。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_286_0.png)

### 在同一元素上使用 click 和 doubleclick

> 在同一元素上同时附加 click 和 doubleclick 事件时应非常谨慎。这是因为无法判断点击是 doubleclick 的第一次点击还是仅一次单击。这意味着 doubleclick 事件将始终导致 click 事件触发。

当鼠标指针放置在附加了事件监听器的元素上方时会发生 mouseover 事件，而当鼠标指针移离元素时会发生 mouseout 事件。此示例同时使用 mouseover 和 mouseout 事件，当鼠标指针悬停在第三个段落（ID 为 mouse）上时更改其颜色，并在指针移离段落时恢复原色：

```
const mouseParagraph = document.getElementById('mouse');
mouseParagraph.addEventListener('mouseover', highlight);
mouseParagraph.addEventListener('mouseout', highlight);
```

只要鼠标移动就会发生 mouseover 事件。只有当光标位于应用该事件的元素上方时才会发生。以下代码行会在鼠标移过第三个段落时在控制台中创建一条日志：

```
mouseParagraph.addEventListener('mousemove', () => console.log('You Moved!'));
```

### 键盘事件

用户按下按键时会发生三个事件：keydown、keypress 和 keyup。当用户按下按键时，事件按此顺序发生。它们不绑定到任何特定按键，尽管关于按下了哪个按键的信息是事件对象的一个属性。

- 1. keydown 事件在按下按键时发生，如果按键被按住，将继续发生。
- 2. keypress 事件在 keydown 事件之后、keyup 事件之前发生。keypress 事件仅对产生字符输入的按键（加上 Delete 键）发生。这意味着它是查找键盘上按下了哪个字符的最可靠方法。
- 3. keyup 事件在释放按键时发生。

要理解这些事件之间的差异，区分键盘上的物理按键和屏幕上出现的字符很重要。keydown 事件是按下按键的动作，而 keypress 事件是在屏幕上输入字符的动作。

要查看此示例，请将以下内容添加到 main.js：

```
addEventListener('keydown', highlight);
```

现在刷新页面并尝试按下一个按键。整个文档应该会改变颜色，因为事件监听器已应用于整个文档。如果你按住一个按键，事件将继续触发，在页面上产生迷幻效果。

要查看 keyup 事件的工作情况，请添加使用匿名箭头函数在控制台中显示按键释放准确时间的代码：

```
addEventListener('keyup', (event) => console.log('You stopped pressing the key on ${new Date}'));
```

这些键盘事件中的每一个都有一个 key 属性，它返回按下的按键的打印表示（如果有的话）。

要查看此操作，请将以下代码添加到 main.js：

```
addEventListener('keypress', (event) => console.log('You pressed the ${event.key} character'));
```

现在，当你按下一个按键时，你应该在控制台中看到类似这样的消息：

> << 你按下了 j 字符

![](img/e25e4472c1fc278a7ec6b680e8bc627d_288_0.png)

### 支持旧版浏览器

key 属性在现代浏览器中支持良好，但如果你需要支持旧版浏览器，那么像 keycode.js 这样的库会很有用，因为它会规范化返回的按键代码。jQuery 库也有一个 which 属性可以做到这一点。

### 修饰键

按下 Shift、Ctrl、Alt 和 meta（Mac 上的 Cmd）等修饰键会触发 keydown 和 keyup 事件，但不会触发 keypress 事件，因为它们在屏幕上不会产生任何字符。

修饰键的名称仍然由 key 属性返回。要查看此情况，请修改我们刚才用于监听 keydown 事件的事件监听器：

```
addEventListener('keydown', (event) => console.log('You pressed the ${event.key} character'));

```

现在尝试按下一个修饰键：

> << "你按下了 Control 字符"

所有事件对象还包含在按键事件发生时是否按住了修饰键的信息。ShiftKey、ctrlKey、altKey 和 metaKey 都是事件对象的属性，如果相关按键被按下，则返回 true。例如，以下代码将检查用户是否在按住 Ctrl 键的同时按下了 C 键：

```
addEventListener('keydown', (event) => {
if (event.key === 'c' && event.ctrlKey) {
console.log('Action canceled!');
}
});
```

以下代码检查在单击鼠标时是否按住了 Shift 键：

```
addEventListener('click', (event) => {
if (event.shiftKey) {
console.log('A Shifty Click!');
} });
```

### 修改默认行为

修饰键在浏览器或操作系统中通常已经被赋予了用途。虽然可以在浏览器中阻止默认行为（见本章后面），但这样做不被视为最佳实践。

### 触摸事件

许多现代设备现在支持触摸事件。这些事件用于智能手机和平板电脑，以及触摸屏显示器、卫星导航仪和触控板。触摸事件通常由手指触发，但也可以由触控笔或身体的其他部分触发。有许多触摸事件涵盖了多种触摸交互类型。

同时支持鼠标事件和触摸事件很重要，以便也支持非触摸设备。如今有如此多不同的设备，你不能依赖用户仅使用触摸或鼠标。事实上，某些设备（例如触摸屏笔记本电脑）同时支持鼠标和触摸交互。

touchstart 事件在用户最初触摸表面时发生。

### 使用 touchstart 事件

使用 touchstart 事件时要小心，因为用户一触摸屏幕它就会触发。用户可能触摸屏幕是因为想要放大或滑动，而 touchstart 事件监听器可能会阻止他们这样做。click 事件通常是一个更安全的选择，因为屏幕被触摸时它仍然会触发，但会有 300ms 的轻微延迟，让用户有时间使用设备执行另一个操作。在触摸事件的上下文中，click 事件可以被视为一个“轻点”。

touchend 事件在用户停止触摸表面时发生：



addEventListener('touchend', () => console.log('Touch stopped'));

The touchmove event occurs after a user has touched the screen then moves around without leaving. It will continue to occur as long as the user is still touching the screen, even if they leave the element to which the event listener is attached.

The touchenter event occurs when a user has already started touching the surface, but then passes over the element to which the event listener is attached.

The touchleave event occurs when the user is still touching the surface, but leaves the element to which the event listener is attached.

The touchcancel event occurs when a touch event is interrupted, such as a user's finger moving outside the document window, or too many fingers being used at once. A pop-up dialog will also cancel a touch event.

## 关于滑动？

There are no "swipe" events. These need to be created by using a combination of touchstart, touchmove, and touchleave events that monitor the distance and direction moved from start to finish of a touch event.

There were proposals for gesture events that may be supported in the future, but it seems they are not scheduled to be part of the specification anytime soon.

If you need to implement gestures, it's probably a good idea to use a library such as Hammer.js<sup>5</sup> or zingtouch<sup>6</sup> that makes events such as swipe, pinch and rotate easy to implement.

5. http://hammerjs.github.io/
6. https://zingchart.github.io/zingtouch/

## 触摸事件属性

Because it's possible to touch a surface many times at once, touch event objects have a property called touches. This is a list of touch objects that represents all the touches taking place on that device. It has a length property that tells you how many *touch points* (usually the user's fingers, but could be a stylus) are in contact with the surface. Each touch object in the list can be accessed using index notation. For example, if a user touches the screen with two fingers, `events.touches.length` would return 2. The first touch object can be accessed using `events.touches[0]` and the second using `events.touches[1]`.

Each touch object has a number of properties, many similar to the event object, such as `touch.screenX` and `touch.screenY` to find the coordinates of the touch point. They have other properties such as `touch.radiusX` and `touch.radiusY`, which give an indication of the area covered by the touch, and `touch.force`, which returns the amount of pressure being applied by the touch as a value between 0 and 1.

Each touch object has a `touch.identifier` property, a unique ID that can be used to ensure you are dealing with the same touch.

> **谨慎使用触摸事件**
> 
> 触摸事件复杂且难以实现。上述提到的许多属性和方法仍被标记为实验性，且在浏览器中未被广泛实现。

### 移除事件监听器

An event listener can be removed using the `removeEventListener()` method. To see an example, add this line to `events.html`:

```
<p id="once">A One Time Thing...</p>
```

Now add the following code to `main.js`:

```
const onceParagraph = document.getElementById('once');
onceParagraph.addEventListener('click', remove);

function remove(event) {
  console.log('Enjoy this while it lasts!');
  onceParagraph.style.backgroundColor = 'pink';
  onceParagraph.removeEventListener('click', remove);
}
```

This adds a click event listener to a paragraph element, but then removes it in the callback function named remove. This means it will only be called once (try clicking on it again and nothing happens).

> **使用匿名函数**
> 
> 请注意，如果你打算稍后移除它，就不应该将匿名函数作为 `addEventListener()` 的参数。这是因为 `removeEventListener()` 的参数中需要对同一函数名的引用。

## 阻止默认行为

Some elements have default behavior associated with certain events. For example, when a user clicks on a link, the browser redirects to the address in the href attribute and a form is submitted when the user clicks on the Submit button.

preventDefault() is a method of the event object that can be used inside the callback function to stop the default behavior happening. To see an example, add the following line to the events.html file:

```
<p>
<a id="broken" href="https://sitepoint.com">Broken Link</a>
</p>
```

Then add the following event listener inside the main.js file:

```
const brokenLink = document.getElementById('broken');
brokenLink.addEventListener('click', (event) => {
  event.preventDefault();
  console.log('Broken Link!');
});
```

This will stop the page redirecting to the page specified in the href attribute, and show a message in the console instead.

> ### 在使用 preventDefault() 之前仔细考虑
> 
> 在使用 preventDefault() 更改默认行为之前，请务必仔细考虑。用户会期望某些行为，阻止它们可能会引起混淆。
> 
> 某些事件不允许阻止默认行为。这因浏览器而异，但每个事件对象都有一个名为 cancelable 的属性，如果无法阻止，则返回 false。
> 
> 你也可以通过检查 defaultPrevented 属性来查看默认行为是否已被阻止。

## 事件传播

When you click on an element, you are actually clicking on all the elements it's nested inside of. To illustrate this, add the following piece of HTML to the events.html file:

```
<ul id='list'>
<li>one</li>
<li>two</li>
<li>three</li>
</ul>
```

If you click on one of the <li> elements, you're also clicking on the <ul>, <body> and <html> elements. An event is said to propagate as it moves from one element to another.

Event propagation is the order that the events fire on each element. There are two forms of event propagation: bubbling and capturing.

Bubbling is when the event fires on the element clicked on first, then bubbles up the document tree, firing an event on each parent element until it reaches the root node.

Capturing starts by firing an event on the root element, then propagates downwards, firing an event on each child element until it reaches the target element that was clicked on.

### 捕获与冒泡

The capturing model was originally implemented by Netscape, and the bubbling model was implemented in Microsoft browsers back in the bad old days of the Browser Wars. The W3C sensibly came down in the middle and allowed developers to decide which method they prefer to use.

### 冒泡

The default behavior is bubbling, which we can see happen if we add the following code to main.js:

```
ulElement = document.getElementById('list');
liElement = document.querySelector('#list li');

ulElement.addEventListener('click', (event) =>
  console.log('Clicked on ul') );

liElement.addEventListener('click', (event) =>
  console.log('Clicked on li') );
```

Now try clicking on the first <li> element in the list. There should be a message in the console saying "Clicked on li" because this was the target element. The event then bubbles up to the parent <ul> element and displays a message in the console saying "Clicked on ul". The event will continue to bubble all the way to the root HTML element, but nothing will happen because none of the other elements had event listeners attached to them.

If you clicked on the second or third <li> elements in the list you will only see the message "Clicked on ul". This is because, even though these elements don't have an event listener attached to them, the click still bubbles up and is captured by the <ul> element that does have an event listener attached.

### 捕获

The addEventListener() method has a third parameter, which is a boolean value that specifies whether capturing should be used or not. It defaults to false, which is why bubbling happens by default. There may be instances when you would rather capture the events instead; for example, you might want events on outer elements to fire before any events fire on the element that was actually clicked on.

To implement capturing instead, change the code to the following:

```
ulElement.addEventListener('click', (event) =>
  console.log('Clicked on ul'), true);

liElement.addEventListener('click', (event) =>
  console.log('Clicked on li'), true);
```

Now if you click on the first list item, "Clicked on ul" will be logged to the console first. The events then propagate downwards to the child <li> element, so "Clicked on li" is logged to the console next.

If you want the event to both capture and bubble, you must set a separate event handler for both cases, like so:

```
// capturing

ulElement.addEventListener('click', (event) =>
  console.log('Clicked on ul'), true);
```





## 停止冒泡阶段

可以通过将 event.stopPropagation() 方法添加到回调函数中来停止冒泡阶段的发生。在以下示例中，事件将无法传播，因为第三个参数为 false，这会停止捕获，并且调用了 event.stopPropagation() 方法，这会停止冒泡：

```
liElement.addEventListener('click', (event) => {
  console.log('clicked on li');
  event.stopPropagation();
}, false);
```

现在点击第一个 <li> 元素只会记录一条消息，因为点击事件不会传播到 <ul> 元素。

> 小心不要阻止其他事件监听器触发
>
> 使用 stopPropagation() 方法停止冒泡阶段发生时要非常谨慎。链上更远的元素可能附加了其他事件监听器，结果可能不会触发。

你可以在 SitePoint 上阅读更多关于事件传播的内容。

## 事件委托

事件委托可用于将事件监听器附加到父元素，以捕获由其子元素触发的事件。

让我们看看示例中的列表项：

```
<ul id="list">
<li>one</li>
<li>two</li>
<li>three</li>
</ul>
```

如果我们想为所有 <li> 标签附加事件监听器，以便在点击时高亮显示，则需要更多代码来为每个元素添加单独的事件监听器。在这种情况下，差别不大，但想象一下如果你有一个包含 100 个元素的列表！

更好的方法是将事件监听器附加到父 <ul> 元素，然后使用 target 属性来识别被点击的元素。将以下内容添加到 main.js 以查看此操作（请记住 highlight() 函数使用了 target 属性）：

```
ulElement.addEventListener('click', highlight);
```

现在点击任何列表项都会高亮显示该列表项，就好像它是点击事件的目标一样。

如果你正在动态地向 DOM 添加额外的列表元素，这是一种有用的方法。任何作为 <ul> 元素子元素的新列表元素都会自动继承此事件监听器，从而省去了每次添加新列表项时都要添加事件监听器的麻烦。

## Quiz Ninja 项目

既然我们已经到达了本章的结尾，是时候为我们的 Quiz Ninja 项目添加一些事件了。我们将添加一个可以点击以开始游戏的按钮。

首先，将此行代码添加到 index.html，位于闭合 </body> 标签之前：

```
<button id='start'>Click to Start</button>
```

这将向标记中添加一个按钮。现在我们需要在 main.js 中获取对它的引用。将以下属性行添加到 view 对象：

```
start: document.getElementById('start'),
```

现在我们需要将 'click' 事件监听器附加到按钮上，以便在点击按钮时开始游戏。将以下代码添加到 main.js 的末尾：

```
view.start.addEventListener('click', () => {
  game.start(quiz, false);
});
```

我们还将添加几个实用函数，用于显示和隐藏页面上的元素。这些函数也放在 view 对象中，因为它们仅涉及视图：

```
show(element) {
  element.style.display = 'block';
},
hide(element) {
  element.style.display = 'none';
}
```

它们的工作原理是简单地将 style.display 属性更改为 none 以隐藏元素，更改为 block 以显示元素。

我们可以使用这些函数在游戏进行时让开始按钮消失，然后在游戏结束后重新出现。将以下代码行添加到 game.start() 方法：

```
view.hide(view.start);
```

然后将以下行添加到 game.gameOver() 方法：

```
view.show(view.start);
```

就这样——希望你可以看到，添加带有自身事件监听器的开始按钮并不太难；尤其是因为它调用的函数已经编写好了。打开 index.html 并尝试玩一下游戏。它应该看起来类似于下面。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_301_0.png)

7-1. 我们的开始按钮

你可以在 CodePen 上查看实时示例。

8. https://codepen.io/daz4126/pen/LLdJvw

## 章节摘要

- 当用户与网页交互时会发生事件。
- 事件监听器附加到元素上，然后在事件发生时调用回调函数。
- 事件对象作为参数传递给回调函数，包含与事件相关的许多属性和方法。
- 有多种类型的事件，包括鼠标事件、键盘事件和触摸事件。
- 可以使用 removeEventListener 方法移除事件。
- 可以使用 preventDefault() 函数阻止元素的默认行为。
- 事件传播是事件在每个元素上触发的顺序。
- 事件委托是将事件监听器添加到父元素，以捕获发生在其子元素上的事件。

在下一章中，我们将探讨如何使用表单向浏览器输入信息，并使用事件处理这些信息。

# 第 8 章

## 表单

表单是与网页交互的一种非常常见的方法。表单是 Google 主页的主要组成部分，我们大多数人每天都使用表单登录自己喜欢的网站。在本章中，我们将探讨如何使用表单与 JavaScript 程序进行交互。

在本章中，我们将涵盖以下主题：

- 表单控件
- 访问表单元素
- 表单属性和方法
- 表单事件
- 提交表单
- 从表单中检索和更改值
- 表单验证
- 我们的项目 — 添加用于回答问题的表单。

## 表单

表单由一个 `<form>` 元素组成，该元素包含输入字段、选择菜单和按钮等表单控件。这些输入字段可以填充信息，在表单提交后进行处理。

传统上，提交表单时，表单会被发送到服务器，使用 PHP 或 Ruby 等后端语言处理信息。现在，在将表单发送到服务器之前，使用 JavaScript 在前端处理表单中的信息是可能的，并且越来越常见，这也是本章将重点关注的内容。

每个表单控件都有一个可以在 HTML 代码中指定的初始值。这个值可以通过用户输入信息或与表单界面交互（例如使用滑块增加或减少值）来更改。该值也可以使用 JavaScript 动态更改。

> **表单 UX**
>
> 在涉及表单时，有许多可用性和可访问性注意事项需要牢记，例如使用正确且语义化的标记、使表单可通过键盘访问以及使用 WAI-ARIA 标签。其中大部分超出了本书的范围，因为我们将重点放在如何使用 JavaScript 与表单进行交互。
>
> 如果你想了解更多关于如何设计可访问且能提升用户体验的表单，那么阅读 Jessica Enders 所著的 *设计用户体验：表单* 非常值得一读。

### 搜索示例

我们将从一个简单的表单示例开始，该表单包含一个输入字段和一个提交搜索查询的按钮，与 Google 使用的类似。此示例不使用任何样式；你只需创建一个名为 search.html 的文件，其中包含以下代码：

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Search</title>
</head>
<body>
<form name='search' action='/search'>
<input name='searchInput'>
<button type='submit'>Search</button>
</form>
<script src='main.js'></script>
</body>
</html>
```

此表单的 name 属性为 search，包含两个控件：一个用于输入搜索短语的输入字段，以及一个用于提交表单的按钮。表单也可以通过按 Enter 键提交。

action 属性是表单将被提交到的 URL，以便在服务器端进行处理。输入字段还有一个名为 searchInput 的 name 属性，用于访问其中的信息。

你还应该创建一个名为 main.js 的文件来放置 JavaScript。这可以保存在与 search.html 相同的目录中。

### 访问表单元素

旧版 DOM 有一个名为 document.forms 的有用属性，它返回文档中所有表单的 HTML 集合，按它们在文档中出现的顺序排列。




标记。尽管我们的示例中只有一个表单，但仍会返回一个集合，因此我们必须使用索引表示法来返回第一个（也是唯一的）表单对象，如下所示：

```
const form = document.forms[0];
```

这相当于使用我们在第6章中学到的以下方法：

```
const form = document.getElementsByTagName('form')[0];
```

与使用数值索引不同，我们可以使用name属性来标识表单：

```
const form = document.forms.search;
```

然而，以这种方式引用元素时需小心。如果表单的名称与document.forms对象的任何属性或方法相同（例如submit），则将引用该属性或方法，而不是<form>元素。这种情况不太可能发生，因为document.forms对象没有太多属性或方法，但这是需要注意的一点。为避免这种情况，可以使用方括号表示法（如果表单的name属性包含任何无效字符，例如空格或连字符，也需要使用方括号表示法）：

```
const form = document.forms['search'];
```

表单对象还有一个名为elements的方法，它返回表单中包含的所有元素的HTML集合。在此示例中，表单包含两个控件：一个input元素和一个button元素：

```
const [input, button] = form.elements;
```

我们还可以使用控件的name属性来访问表单控件，就像访问表单对象的属性一样。例如，输入字段的name属性为searchInput，可以使用以下代码访问：

```
const input = form.searchInput;
```

也可以使用方括号表示法（同样，如果与现有属性和方法名存在命名冲突，或者name是无效的变量名，这很有用）：

```
const input = form['searchInput'];
```

## 表单属性和方法

表单对象拥有许多可用于与表单交互的有用属性和方法。

form.submit()方法会自动提交表单。请注意，使用此方法提交表单不会触发表单提交事件（该事件将在下一节中介绍）。

用户可以使用type属性为submit的按钮或input元素手动提交表单，甚至可以使用type属性为image的input元素：

```
<button type='submit'>Submit</button>
<input type='submit' value='Submit'>
<input type='image' src='button.png'>
```

form.reset()方法会将所有表单控件重置为HTML中指定的初始值。

也可以使用type属性为reset的按钮来完成此操作，而无需额外的脚本：

```
<button type="reset">Reset</button>
```

## 重置按钮

重置按钮通常被认为对可用性不佳，因为它们太容易被点击，从而擦除已输入的所有数据。因此，在表单中使用重置按钮之前请三思而后行。

form.action属性可用于设置表单的action属性，以便将其发送到不同的URL在服务器上进行处理：

```
form.action = '/an/other.url';
```

## 表单事件

表单会触发许多与上一章讨论的类似事件。其中一些事件仅适用于表单。

当元素获得焦点时会发生focus事件。对于<input>元素，这是指光标被放置在元素内部时（无论是通过点击或轻触它，还是使用键盘导航到它）。要查看示例，请将以下代码添加到main.js：

```
const input = form.elements.searchInput;

input.addEventListener('focus', () => alert('focused'),
  false);
```

在浏览器中打开search.html，并将光标放在输入字段内。您应该会看到类似下面截图中的警告对话框。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_309_0.png)

8-1. 我们的警告对话框

当用户将焦点从表单元素移开时会发生blur事件。将以下内容添加到main.js，重新加载页面，然后将光标从搜索框移开：

```
input.addEventListener('blur', () => alert('blurred'), false);
```

当用户更改表单元素后将焦点移开时会发生change事件。因此，如果用户单击输入字段但未做任何更改，然后单击其他位置，change事件不会触发，但blur事件会触发。

将以下代码添加到main.js并重新加载页面。您会注意到，只有在实际更改搜索框中的值，然后将光标移开时，才会显示警告消息“changed”：

```
input.addEventListener('change', () => alert('changed'), false);
```

请注意，blur事件也会触发，但在change事件之后。

## 提交表单

最重要的表单事件可能是submit事件，它在表单提交时发生。通常，这会将表单内容发送到服务器进行处理，但我们可以通过添加submit事件监听器来使用JavaScript在表单发送前拦截它。将以下代码添加到main.js文件中：

```
const form = document.forms['search'];
form.addEventListener('submit', search, false);

function search() {
alert('Form Submitted');
}
```

现在重新加载页面并单击Submit按钮。您应该会看到显示“Form Submitted”的警告对话框。单击“确定”后，浏览器会尝试加载一个不存在的页面（URL应以类似.../search?searchInput=hello的内容结尾）。这是因为事件触发时，我们的search()函数被调用，显示了警告对话框。然后表单被提交到action属性中提供的URL进行处理，但在此示例中，URL不是真实的URL，因此无法访问。本书不涵盖后端处理，因此我们将此保留为虚拟URL，并专注于使用JavaScript处理信息。

我们实际上可以使用上一章中看到的preventDefault()方法，完全阻止表单提交到该URL。将以下行添加到search函数中：

```
function search(event) {
alert('Form Submitted');
event.preventDefault();
}
```

现在重新加载search.html并尝试提交表单。您会发现警告对话框仍然出现，但单击“确定”后，表单不会尝试将自身提交到虚拟URL。

## 从表单中检索和更改值

文本输入元素对象具有一个value属性，可用于检索字段中的文本。

我们可以使用它来报告用户搜索了什么。将search()函数编辑为以下内容：

```
function search(event) {
alert(`You Searched for: ${input.value}`);
event.preventDefault();
}
```

请注意，在此示例中，input是我们在main.js文件开头定义的变量，它指向表单中的input元素，但它可以命名为任何名称。

现在刷新页面，在搜索框中输入一些文本，您应该会看到类似下面截图中的场景：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_311_0.png)

8-2 报告用户搜索的内容

也可以使用JavaScript设置值。将以下代码行添加到main.js文件中：

```
input.value = 'Search Here';
```

现在刷新页面，您应该会看到字符串“Search Here”显示在输入字段中。

此方法的问题是，当用户单击字段内部时，文本仍保留在字段中，因此用户在输入自己的文本之前必须先将其删除。可以使用focus和blur事件处理程序轻松解决此问题。将以下内容添加到main.js：

```
input.addEventListener('focus', function(){
if (input.value === 'Search Here') {
input.value = '';
}
}, false);

input.addEventListener('blur', function(){
if (input.value === '') {
input.value = 'Search Here';
}
}, false);
```

现在，当用户单击输入字段内部时（focus事件），默认文本将消失；如果用户将字段留空并单击其他位置（blur事件），默认文本将重新出现。



## placeholder 属性

现代浏览器可以使用 HTML 标记中的 `placeholder` 属性实现类似功能。只需在 `search.html` 中将输入字段更改为以下内容：

```
<input type='text' name='search-box' placeholder='Search → Here'>
```

其行为略有不同，因为占位符文本并不是输入字段的实际值，因此如果用户未填写，它不会作为字段的值被提交。

## 表单控件

在之前的搜索示例中，我们只使用了 `input` 和 `button` 表单控件。但还有其他控件可以帮助我们使网页更具交互性。

一些常见的表单控件类型包括：

- <input> 字段，包括文本、密码、复选框、单选按钮和文件上传
- <select> 菜单用于选项下拉列表
- <textarea> 元素用于较长的文本输入
- <button> 元素用于提交和重置表单

为了演示所有这些 HTML 表单控件，我们将创建一个包含所有这些元素的另一个表单。回到第 5 章，我们创建了一个 superman 对象，它拥有与钢铁之侠相关的许多属性。我们将设计一个表单，允许用户在浏览器中输入所有这些详细信息，因此我们将创建一个类似的 hero 对象来描述超级英雄（或反派）。

创建一个新项目文件夹，在名为 `hero.html` 的文件中包含以下代码：

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Hero Form</title>
</head>
<body>
<form id="hero">
<label for="heroName">Name:</label>
<input type="text" id="heroName" name="heroName"
autofocus placeholder="Your Super Hero Name" maxlength="32">
</label>
<button type="submit">Submit</button>
</form>
<script src="main.js"></script>
</body>
</html>
```

我们将从一个基本表单开始，它与之前的搜索示例非常相似，包含一个文本输入字段和一个提交表单的按钮。

## HTML5 中的新属性

input 元素包含 HTML5 引入的一些新属性。

autofocus 属性在页面加载时将焦点赋予该元素。它相当于在 main.js 中放置以下 JavaScript 代码行：

```
document.forms.hero.heroName.focus();
```

placeholder 属性会在用户输入文本之前，将提供的值插入到输入字段中。这对于在表单中放置填写提示非常有用。

maxlength 属性将限制字段中可输入的字符数为给定值（在此例中为 32）。

有许多新属性可以用来使表单更加用户友好。所有新表单元素的良好汇总可以在 SitePoint² 上找到。

我们还需要一个名为 main.js 的文件，保存在与 hero.html 相同的文件夹中。在这个文件中，让我们先将表单分配给一个变量，然后为表单提交添加一个事件监听器：

```
const form = document.forms['hero'];
form.addEventListener('submit', makeHero, false);
```

当表单提交时，事件监听器将调用 makeHero() 函数。该函数将根据表单中提供的信息返回一个对象。让我们通过将此代码添加到 main.js 来实现该函数：

```
function makeHero(event) {
  event.preventDefault(); // prevent the form from being submitted
  const hero = {}; // create an empty object
  hero.name = form.heroName.value; // create a name property based on the input field's value
  alert(JSON.stringify(hero)); // convert object to JSON string and display in alert dialog
  return hero;
}
```

此函数使用 event.preventDefault() 方法阻止表单被提交。然后我们创建一个名为 hero 的局部变量，并将其赋值为一个空对象字面量。然后我们将用表单中的属性来扩展此对象，尽管目前我们只有 name 属性。

一旦创建了 hero 对象，它可能会被函数返回，然后在程序的其他部分使用。由于这只是为了演示目的，我们简单地使用 JSON.stringify() 方法将 hero 对象转换为 JSON 字符串，并在警告对话框中显示它。

在浏览器中打开 hero.html 并输入超级英雄的名称，您应该会看到类似下面的屏幕截图。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_316_0.png)

8-3. 输入我们英雄的名称

现在我们知道代码可以工作了，让我们来看看其他一些表单控件类型。

## 输入字段

输入字段是最常见的表单控件类型，但您很快就会看到，输入字段有几个类别：

### 文本输入字段

输入字段的默认类型是 text，用于输入一小段文本，例如用户名。在我们的示例中，我们使用文本输入字段来输入超级英雄的名称。type='text' 属性不是必需的（在搜索示例中我们没有使用它，因为 text 是默认值），但建议使用它，因为它使字段的预期用途明确化，有助于维护、可读性和未来兼容性。

此字段的初始值可以在 HTML 中使用 value 属性设置。

例如，您可以在慈善页面上预填建议捐款金额，如下所示：

```
<label for='donation-amount'>Enter amount to donate:
<input type='text' id='donation-amount'
name='donationAmount' value='10'>
</label>
```

### 密码输入字段

input type='password' 用于输入密码或秘密信息。它的工作方式与 type='text' 的输入字段相同，只是输入时字符会被隐藏，因此无法在屏幕上读取。

为了看看实际效果，我们将向 hero 对象添加一个 realName 属性。显然，超级英雄的真实姓名是秘密信息，因此在输入时需要隐藏起来，避免被他人窥探。在 hero.html 的表单中添加以下行（在提交按钮之前）：

```
<label for='realName'>Real Name:
<input type='password' name='realName'
id='realName'></label>
```

要处理此信息，我们在 main.js 的 makeHero() 函数中添加以下行：

```
hero.realName = form.realName.value;
```

如您所见，密码输入字段的值的访问方式与文本输入字段完全相同，都使用 value 属性。

### 复选框输入字段

复选框是使用 type='checkbox' 的输入字段创建的。它们用于选择不同的选项，可以被选中（true）或保持未选中（false）。用户可以从列表中选择多个复选框。

我们将使用复选框来添加超级英雄可以拥有的能力列表。在 hero.html 的表单中添加以下代码行：

```
<p>Super Powers:</p>
<label for='flight'>Flight:
<input type='checkbox' id='flight' value='Flight'
name='powers'>
</label>
<label for='strength'>Super Strength:
<input type='checkbox' id='strength' value='Strength'
name='powers'>
</label>
<label for='speed'>Super Speed:
<input type='checkbox' id='speed' value='Super Speed'
name='powers'>
</label>
<label for='energy'>Energy Blasts:
<input type='checkbox' id='energy' value='Energy Blasts'
name='powers'>
</label>
<label for='telekinesis'>Telekinesis:
<input type='checkbox' id='telekinesis'
value='Telekinesis' name='powers'>
</label>
```

请注意，所有复选框元素都有相同的 'name' 属性，值为 'powers'。这意味着它们可以作为 HTML 集合访问，如下所示：

```
form.powers;
```

然后我们可以使用 `for` 循环遍历此集合，以查看每个复选框是否被选中。复选框对象有一个 `checked` 属性，告诉我们它是否被选中。它是一个布尔属性，因此只能有 `true` 或 `false` 值。`value` 属性用于设置如果复选框被选中可以使用的能力名称。将以下代码添加到 `main.js` 的 `makeHero()` 函数中：

```
hero.powers = [];
for (let i=0; i < form.powers.length; i++) {
  if (form.powers[i].checked) {
    hero.powers.push(form.powers[i].value);
  }
}
```

这为我们的 hero 对象创建了一个初始为空数组的 `powers` 属性。然后我们遍历每个复选框，查看它在表单中是否被选中。如果是，我们使用 `push` 方法将复选框的 `value` 属性添加到 `powers` 数组中。

我们可以使用第 4 章中看到的数组迭代器将此代码重构为更简洁的形式。以下代码将达到相同的结果：

```
hero.powers = [...form.powers].filter(box =>
  box.checked).map(box => box.value);
```

这使用展开运算符将节点列表转换为数组。然后这允许我们使用 `filter()` 方法，该方法返回仅包含被选中的复选框的数组（这是因为它们的 `checked` 属性为真值）。然后我们在末尾链式调用 `map()` 方法，它将数组中的每个复选框替换为其 `value` 属性。然后返回此数组并存储在 `hero.powers` 变量中。

请注意，可以通过将复选框的 `checked` 属性设置为 `true` 来使用 JavaScript 将其设置为 true。例如，我们可以使用以下代码行使能力列表中的第一个复选框显示为选中状态：


```javascript
document.forms.hero.powers[0].checked = true;
```

复选框也可以使用 HTML 中的 `checked` 属性来设置初始选中状态：

```html
<input type='checkbox' value='Flight' name='powers' checked>
```

## 单选按钮输入字段

单选按钮是使用 `type='radio'` 的输入字段创建的。与复选框一样，它们允许用户将选项设置为 true，但它们提供互斥的选项选择，因此一次只能选择一个选项。

这种互斥选项的类型可以是超级英雄是英雄还是反派……甚至是反英雄（你知道的，那些无法决定是好是坏的人！）。将此行代码添加到 hero.html 中的表单：

```html
<p>What type of hero are you?</p>
<label for='hero'>Hero:
<input type='radio' name='category' value='Hero' id='hero'>
</label>
<label for='villain'>Villain:
<input type='radio' name='category' value='Villain' id='villain'>
</label>
<label for='anti-hero'>Anti-Hero:
<input type='radio' name='category' value='Antihero' id='anti-hero'>
</label>
```

所有这些单选按钮都有相同的 `name` 属性 `category`。这用于将它们分组在一起——在具有相同 `name` 属性的组中，只能选中一个单选按钮。这也意味着我们可以使用同名属性来访问该组中所有单选按钮的 HTML 集合——如下面这行代码所示：

```javascript
form.category;
```

如果在表单提交后检查此数组，它将类似于以下示例：

```javascript
[input, input, input, value: "Antihero"]
```

所选单选按钮的值存储在 `form.category.value` 中（在此示例中为 Antihero）。这意味着我们可以通过将以下代码添加到 main.js 中的 `makeHero()` 函数，为 hero 对象分配 `category` 属性：

```javascript
hero.category = form.category.value;
```

每个单选按钮都有一个 `checked` 属性，它根据是否被选中返回布尔值 `true` 和 `false`。可以使用 JavaScript 将 `checked` 属性更改为 `true`，但由于一次只能选中一个单选按钮，所有具有相同 `name` 属性的其他按钮都会更改为 `false`。因此，以下代码行将选中反英雄单选按钮，但英雄和反派单选按钮将被取消选中：

```javascript
form.type[2].checked = true;
```

单选按钮也可以使用 HTML 中的 `checked` 属性来设置初始选中状态：

```html
<input type='radio' name='type' value='Villain' checked>
```

## 隐藏输入字段

隐藏字段可以使用 `type='hidden'` 的输入字段创建。这些字段不会由浏览器显示，但具有 `value` 属性，可以包含随表单提交的信息。它们通常用于发送设置或用户已提供的信息等信息。请注意，这些字段中的信息绝非秘密，因为它在 HTML 中可见，因此不应用于敏感数据。隐藏输入字段的值可以像任何其他输入字段一样使用 JavaScript 更改。

## 文件输入字段

文件输入字段可以使用 `type='file'` 的输入字段创建。这些字段用于上传文件，大多数浏览器会提供浏览按钮或类似控件，允许用户从其文件系统中选择文件。

## 其他输入类型

HTML5 包含许多新的输入类型，例如 `number`、`tel` 和 `color`。随着浏览器开始支持这些类型，它们将根据输入类型实现不同的用户界面元素。因此，`number` 字段可能使用滑块，而 `date` 字段将显示日历。它们还会自动验证，因此如果没有有效的电子邮件地址，`email` 输入字段将显示错误消息。

让我们向表单添加一个 `number` 类型的输入字段，以便输入英雄的年龄。将以下内容添加到 hero.html：

```html
<label for='age'>Age:
<input type='number' id='age' name='age' min=0 step=1></label>
```

`number` 输入字段还具有可选的 `min` 和 `max` 属性，可用于限制给定的输入。`step` 属性用于指定每次点击时值的变化量。大多数现代浏览器会在输入字段旁边添加控件，以便可以增加或减少值，如下所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_323_0.png)

8-4. 使用 number 输入字段指定英雄的年龄

我们还需要一些 JavaScript 来处理年龄信息。将以下行添加到 main.js 中的 `makeHero()` 函数：

```javascript
hero.age = form.age.value;
```

这些新的输入类型尚未得到支持，但好消息是你可以立即开始使用它们，因为它们仍然可以工作；如果浏览器不支持特定类型，它将只显示一个普通文本输入字段。

## 选择下拉列表

选择下拉列表可用于从值列表中选择一个或多个选项。如果要选择多个选项，则需要 `multiple` 属性。我们将在示例中使用它来选择英雄运营的城市。将以下代码行添加到 hero.html 中的表单：

```html
<label for="City">Base of Operations:
<select name="city" id="city">
<option value=""> Choose a City</option>
<option value="Metropolis">Metropolis</option>
<option value="Gotham City">Gotham City</option>
<option value="Keystone City">Keystone City</option>
<option value="Coast City">Coast City</option>
<option value="Star City">Star City</option>
</select>
</label>
```

请注意，`selected` 属性可用于在 HTML 中设置初始值。在此示例中，提供教学消息“Choose a City”的空选项具有此属性，因此页面加载时会显示它。

`select` 元素的 `name` 属性用于在 JavaScript 中作为 form 对象的属性来访问它：

```javascript
form.city;
```

如果只选择了一项，这将返回对该选择的引用；否则将返回包含每个选择的集合。

每个选择对象都有一个 `value` 属性，等于所选 `<option>` 标记的 `value` 属性。将以下代码添加到 `makeHero()` 函数以设置 `city` 属性：

```javascript
hero.city = form.city.value;
```

也可以使用 `selectedIndex` 属性找出所选选项的索引。例如，如果用户从菜单中选择了“Gotham City”，则 `form.city.selectedIndex` 将返回 2，因为它是列表中的第三个选项。然后可以使用此索引来访问所选选项中包含的实际文本：

```javascript
form.city.options[form.city.selectedIndex].text
```

从上面的示例中，应该清楚你可以使用索引表示法访问任何选项的文本。例如，以下代码返回第一个选项的文本：

```javascript
form.city.options[0].text
<< "Choose a City"
```

## 文本区域

`<textarea>` 元素用于输入多行的长文本，例如评论或博客文章。它们的工作方式与输入字段非常相似。我们使用 `name` 属性来访问它们，并使用 `value` 属性来查看输入了什么文本。

例如，我们可以向表单添加一个文本区域，以便输入超级英雄的起源故事。将以下代码行添加到 hero.html 中的表单：

```html
<label for='origin'>Origin Story:
<textarea id='origin' name='origin' rows='20' cols='60'></textarea>
</label>
```

输入到此文本区域中的文本现在可以通过将以下代码行放置到 main.js 中的 `makeHero()` 函数，作为 hero 对象的属性添加：

```javascript
hero.origin = form.origin.value;
```

也可以直接更改表单中的值：

```javascript
form.origin.value = 'Born as Kal-El on the planet Krypton...';
```

文本区域的初始值可以在 HTML 中通过将文本放在开始和结束标记之间来设置：

```html
<textarea name='origin' rows='20' cols='60'>Born as Kal-El on the planet Krypton...</textarea>
```

## 按钮

我们已经使用按钮来提交表单，但有不同类型的按钮。默认类型是 `submit`，这就是为什么我们在章节开头的搜索示例中不必指定 `type` 的原因。我们已经看到的另一种类型是 `reset`，它将把所有表单字段重置为初始设置。让我们通过将以下行添加到 hero.html 中的提交按钮之前，为我们的示例添加一个重置按钮：

```html
<button type="reset">Reset</button>
```

现在尝试填写部分表单并按下重置按钮；所有表单字段都应该被清除。请记住：出于可用性原因，这 _不_ 是推荐的良好做法！

另一种类型是 `button`。它不需要位于 `form` 元素内，也没有默认行为。它只是创建一个可点击的按钮，可以向其附加事件监听器：



```
<button type='button'>Click Me</button>
```

还有一种 'menu' 类型，可以与 <menu>、<menuitem> 和 <li> 标签结合使用，在点击时创建下拉菜单，尽管目前对此的支持还比较零散。

## 我需要英雄！

既然我们的示例表单已完成，不妨试着填写它并点击提交按钮。你应该会看到类似下面的屏幕截图。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_327_0.png)

### 8-5. 英雄 JSON

我们已成功从表单输入创建了一个 JavaScript 对象，该对象可用于程序的其余部分。在本示例中，我们使用了 JSON.stringify() 方法将对象转换为对象的 JSON 表示，然后可以将其存储在数据库中或导出到外部 Web 服务。

## 表单验证

表单验证是检查用户是否正确将信息输入到表单中的过程。发生的验证类型示例包括确保：

- 必填字段已完成
- 电子邮件地址有效
- 当需要数值数据时输入了数字
- 密码至少为最小字符数

验证可以使用 JavaScript 在客户端进行，也可以在服务器端进行。建议同时使用客户端和服务器端验证。不应依赖 JavaScript 在将数据保存到数据库之前验证任何数据。这是因为用户可能会修改 JavaScript 代码并绕过验证规则。完全绕过前端并将任意数据发送到应用程序后端也非常容易。出于这些原因，JavaScript 验证应在提交表单之前通过提供任何错误的反馈来增强填写表单时的用户体验。然后，在数据最终保存到数据库之前，应在服务器上进行更多验证作为备份。话虽如此，即使数据将在服务器端再次验证，在客户端进行验证仍然很有用。这是因为这将确保发送到服务器的数据更有效，有助于减少将表单来回发送到服务器以进行更正所需的 HTTP 请求数量。

HTML5 拥有自己的验证 API 可供使用，尽管目前尚未获得所有浏览器的完全支持。它生成的错误消息在不同浏览器中可能看起来不一致，且难以设置样式。

该 API 的工作原理是简单地向表单字段添加相关属性。例如，如果某个字段是必须填写的必填字段，你只需向该字段添加 required 属性，浏览器就会处理其余事项。

要查看此示例的实际效果，请在我们的英雄表单中向 heroName 字段添加 required 属性：

```
<input type='text' id='heroName' name='heroName'
autofocus placeholder='Your Super Hero Name' maxlength=32
required>
```

现在刷新页面并将名称字段留空。当你点击另一个字段时，你会注意到空名称字段被高亮显示，因为它是必填字段。

也可以使用 JavaScript 实现自定义表单验证。例如，假设我们想排除任何以 "X" 开头的超级英雄名称。这不是标准的验证形式，因此我们必须编写自己的验证。将此代码添加到 main.js 以查看自定义验证示例：

```
form.addEventListener('submit', validate, false);
function validate(event) {
const firstLetter = form.heroName.value[0];
if (firstLetter.toUpperCase() === 'X') {
event.preventDefault();
alert('Your name is not allowed to start with X!');
}
}
```

我们首先使用索引表示法查找名称字段中输入值的第一个字母（请记住，索引 0 表示字符串中的第一个字母）。然后它检查第一个字母是否等于字符串字面量 X，如果是，则向用户发出警告。它还使用 preventDefault() 方法阻止表单提交。否则，它返回 true，这意味着表单将正常提交。

如果你刷新页面并在名称字段中输入以 'X' 开头的名称，然后尝试提交表单，你应该会收到如下屏幕截图所示的错误警告对话框。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_330_0.png)

## 8-6. 验证错误警告对话框

我们可以通过提供即时反馈而不是等待表单提交来进一步提高表单的可用性。这可以通过将事件监听器直接添加到输入字段来实现，当用户按下键时会触发（使用 keyup 事件）。然后可以将反馈插入到输入字段的 label 元素中，并添加 error 类以提供更直接的反馈。将以下代码添加到 main.js：

```
const label = form.querySelector('label');
const error = document.createElement('div');
error.classList.add('error');
error.textContent = 'Your name is not allowed to start with X.';
label.append(error);

function validateInline() {
  const heroName = this.value.toUpperCase();

  if(heroName.startsWith('X')){
      error.style.display = 'block';
  } else {
      error.style.display = 'none';
  }
}
```

为了使此技术起作用，我们实际上会在 JavaScript 文件中向 HTML 添加错误消息，无论是否发生错误。以上面的前五行所示，使用 DOM 创建一个包含错误消息并带有 error 类的 <div> 元素。然后使用 append() 方法将其添加到 <label> 元素。这里的诀窍是，该元素最初不可见，因为它以 display: none; 样式声明开始。当 keyup 事件触发时，这将动态更新。

每次触发事件时都会调用 validateInline() 函数。我们首先将变量 heroName 赋值为输入字段中输入的值，但也对其应用了 toUpperCase() 方法。这样我们就可以检查它是否以“x”或“X”开头，而无需分别检查两者。

然后我们使用 if-else 块使用 startsWith() 方法检查是否发生了错误，该方法将返回字符串的第一个字母。如果它以“X”开头，则我们将错误元素的样式更改为 display: block，这将使其可见。

如果没有错误，则会运行 else 块中的代码，因此它将错误元素的样式重置为 display: none，使错误消失。

为了使此技术起作用，我们需要向错误元素添加一些自定义样式，以确保它最初不可见，并使消息突出显示。将以下 <style> 块添加到 hero.html 的 <head> 部分中：

```
<style>
.error{
    background: #f99;
    border: #900 1px solid;
    display: none;
}
</style>
```

> **出于简单性考虑，我们不使用外部 CSS 文件**
> 
> 将任何样式放在外部 CSS 文件中会更好，但出于本示例的目的，将其直接放入 HTML 文件中更容易。

现在，如果你刷新页面并尝试输入以“X”开头的名称，当你尝试移动到另一个字段时，应该会在输入字段上方看到错误消息。如下屏幕截图所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_332_0.png)

## 8-7. 显示内联错误消息

## 这是一个特定且可能不切实际的示例

这是一个非常具体的内联表单验证示例——检查输入字段是否以字母“X”开头，并且仅应用于一个元素。

在实际应用程序中，你可能最终需要根据各种不同的规则验证许多不同的元素。如果是这种情况，编写一些更通用的 addError() 和 removeError() 函数来处理你可能想要应用于表单中各种元素的不同类型的验证是有意义的。

## 禁用提交按钮

另一种有助于可用性的有用技术是，如果表单中存在错误，则禁用提交按钮。如果提交按钮被禁用，则单击它时不会采取任何操作。大多数浏览器还会以较浅的颜色显示它，以指示它无法单击。这防止用户提交包含任何错误的表单。

可以通过向 <input> 元素添加 disabled 属性来禁用提交按钮：

```
<button type='submit' id='submit' disabled>Submit</button>
```

这可以使用 <button> 元素的 disabled 属性以编程方式更改。如果输入字段为空，以下函数将禁用按钮：

```
function disableSubmit(event) {
 if(event.target.value == ""){
 document.getElementById('submit').disabled = true;
 } else {
 document.getElementById('submit').disabled = false;
 }
 }
```





我们可以通过添加以下事件处理程序将此应用于 heroName 字段，该处理程序将在每次按键时触发：

```
form.heroName.addEventListener( 'keyup',disableSubmit,false );
```

## Quiz Ninja 项目

现在我们将在 Quiz Ninja 游戏中使用表单，以便玩家可以在不使用提示对话框的情况下输入答案。我们的第一项任务是在 HTML 中添加一个 ID 为 response 的表单元素。这放在 index.html 文件的 question 和 result <div> 元素之间：

```
<form id='response'>
<input name='answer' type='text'>
<button type='submit'>Submit Answer</button>
</form>
```

现在我们在 JavaScript 中添加对表单的引用。将以下代码行作为 main.js 中 view 对象的属性添加：

```
response: document.querySelector( '#response' )
```

下一项任务是移除我们一直用于遍历每个问题的 for-of 循环。这是因为提示对话框会暂停程序的执行并等待玩家输入答案。如果我们使用表单来输入答案，就不会发生这种情况，因此程序会直接遍历每个问题，而不给玩家回答的机会！

相反，我们将使用 pop() 方法一次从 this.questions 数组中移除一个问题。从 main.js 中的 game.start() 方法中移除主游戏循环代码，使其如下所示：

```
start(quiz){
  this.score = 0;
  this.questions = [...quiz];
  this.ask();
}
```

这与之前一样设置了测验，但它也会调用 game.ask() 方法，从而提出第一个问题。

接下来，我们需要更改 game.ask() 方法，使其如下所示：

```
ask(name){
  if(this.questions.length > 0) {
    this.question = this.questions.pop();
    const question = `What is ${this.question.name}'s real
    name?`;
    view.render(view.question,question);
  } else {
    this.gameOver();
  }
}
```

这会检查 this.questions 数组的 length 属性，以查看是否还有要提出的问题。如果有，则使用 pop() 方法移除数组的最后一个元素并将其赋值给 this.question。我们使用与之前相同的方法在 HTML 中呈现问题。

接下来，我们需要添加一个在提交表单时触发的事件处理程序。将以下代码行添加到 main.js 的底部：

```
view.response.addEventListener('submit', (event) =>
  game.check(event), false);
view.hide(view.response);
```

这将调用用于检查玩家提交的答案是否正确的 `game.check()` 方法。我们需要更新此方法，使其带有事件对象作为参数。然后我们可以使用 `event.preventDefault()` 方法防止表单实际提交：

```
check(event){
    event.preventDefault();
    const response = view.response.answer.value;
    const answer = this.question.realName;
    if(response == answer){
        view.render(view.result,'Correct!',{'class':'correct'});
        this.score++;
        view.render(view.score,this.score);
    } else {
        view.render(view.result,`Wrong! The correct answer was
        ${answer}`,{'class':'wrong'});
        this.ask();
    }
}
```

我们可以通过查询 `view.response.answer.value`（即存储在 `<input>` 字段中的值）来获取提交的答案。然后我们将其赋值给变量 `response`，并使用与之前完全相同的代码来处理玩家答案正确或错误的结果。

我们还需要在方法末尾调用 `game.ask()` 函数，以便在当前问题被回答和检查后提出下一个问题。

玩家现在可以使用表单而不是提示对话框来输入答案，但许多元素在不需要时也会显示。例如，页面加载时会显示表单，尽管没有问题可回答。为了解决这个问题，我们可以创建一些辅助函数，在游戏开始和结束时更新视图。

第一个辅助函数是 `view.setup()`，它将在游戏开始时用于设置视图。将以下方法添加到 `view` 对象：

```
setup(){
    this.show(this.question);
    this.show(this.response);
    this.show(this.result);
    this.hide(this.start);
    this.render(this.score,game.score);
    this.render(this.result,'');
    this.render(this.info,'');
    this.resetForm();
}
```

此函数使用我们在上一章中创建的 view.show() 和 view.hide() 方法，使 question、response 和 result <div> 元素可见并隐藏开始按钮。它还使用 view.render() 方法将 result 和 info 元素中的任何 HTML 内容重置为空字符串。这将防止它们显示上一轮游戏的任何消息。它还会调用 view.resetForm() 方法。这也需要添加到 view 对象：

```
resetForm(){
    this.response.answer.value = '';
    this.response.answer.focus();
}
```

此方法将输入字段重置为空字段并将其聚焦，这改善了可用性，因为这意味着玩家可以专注于回答下一个问题。

在每个问题之后这样做会很有用，因此请在 game.check() 方法的末尾添加对此方法的调用：

```
check(event){
    event.preventDefault();
    const response = view.response.answer.value;
    const answer = this.question.realName;
    if(response === answer){
        view.render(view.result, 'Correct!', {'class' : 'correct'});
        this.score++;
        view.render(view.score,this.score);
    } else {
        view.render(view.result,'Wrong! The correct answer was
${answer}',{'class' : 'wrong'});
    }
    view.resetForm();
    this.ask();
}
```

view.setup() 方法需要在每个游戏开始时调用，因此需要将其添加到 game.start() 方法中：

```
start(quiz){
    this.score = 0;
    this.questions = [...quiz];
    view.setup();
    this.ask();
}
```

另一个辅助方法是 view.teardown()。它在游戏结束时调用，负责隐藏不需要的任何元素并再次使开始按钮可见。将以下方法添加到 view 对象：

```
teardown(){
    this.hide(this.question);
    this.hide(this.response);
    this.show(this.start);
}
```

该方法需要在游戏结束时调用，因此我们需要将其放置在 game.gameOver() 方法中：

```
gameOver(){
    view.render(view.info, 'Game Over, you scored ${this.score} point${this.score === 1 ? 's' : ''}');
    view.teardown();
}
```

这应该会让游戏看起来更加专业，只有在相关时间才会显示作为游戏一部分所需的元素。让我们通过打开 index.html 并尝试一下来看看效果。如果一切按计划进行，它应该看起来类似于下面的截图。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_339_0.png)

您可以在 CodePen³ 上查看实时示例。

我们的测验现在正在逐渐成形，没有所有那些警告和提示对话框，看起来专业多了。

## 章节摘要

- 表单是用于向浏览器输入数据的主要方法。
- 表单具有各种控件，用于输入不同类型的信息。
- HTML5 拥有大量新的输入类型，这些类型开始在现代浏览器中实现。
- `document.forms` 将返回页面上所有表单的 HTML 集合。
- `form.elements` 将返回表单中包含的所有元素的 HTML 集合。
- 表单具有 focus、blur 和 change 事件，这些事件在用户与表单交互时触发。
- 表单还具有 submit 事件，可用于在表单提交前拦截它。
- 输入到表单中的信息可以使用表单控件的 value 属性来读取或更新。
- HTML5 表单验证 API 可用于自动验证表单，但仅限于基本级别，因此可能需要自定义验证脚本。

在下一章中，我们将了解 window 对象。





# Chapter 9

# 第 9 章

## Window 对象

Every JavaScript environment has a **global object**. Any variables that are created in the global scope are actually properties of this object, and any functions are methods of it. In a browser environment the global object is the **window object**, which represents the browser window that contains a web page.

每个 JavaScript 环境都有一个**全局对象**。在全局作用域中创建的任何变量实际上都是这个对象的属性，任何函数都是它的方法。在浏览器环境中，全局对象是**window 对象**，它代表包含网页的浏览器窗口。

In this chapter, we'll cover these topics:

本章将介绍以下主题：

- The Browser Object Model
- 浏览器对象模型
- Finding out browser information
- 获取浏览器信息
- Browser history
- 浏览器历史记录
- Controlling windows
- 控制窗口
- Cookies
- Cookie
- Timing functions
- 定时函数
- Our project — we'll add a countdown timer to our quiz
- 我们的项目 — 我们将为测验添加一个倒计时定时器

## 浏览器对象模型

The Browser Object Model (or BOM for short) is a collection of properties and methods that contain information about the browser and computer screen. For example, we can find out which browser is being used to view a page (though this method is unreliable). We can also find out the dimensions of the screen it is viewed on, and which pages have been visited before the current page. It can also be used for the rather dubious practice of creating pop-up windows, if you're into annoying your users.

浏览器对象模型（简称 BOM）是一组包含浏览器和计算机屏幕信息的属性和方法的集合。例如，我们可以找出用于查看页面的浏览器（尽管此方法不可靠）。我们还可以找出查看页面的屏幕尺寸，以及当前页面之前访问过的页面。它还可以用于相当可疑的做法，即创建弹出窗口，如果你喜欢惹恼用户的话。

There is no official standard for the BOM, although there are a number of properties and methods that are supported by all the major browsers, making a sort of de facto standard. These properties and methods are made available through the window object. Every browser window, tab, popup, frame, and iframe has a window object.

BOM 没有官方标准，尽管所有主要浏览器都支持许多属性和方法，形成了一种事实标准。这些属性和方法通过 window 对象提供。每个浏览器窗口、标签页、弹出窗口、帧和 iframe 都有一个 window 对象。

> ### BOM 仅在浏览器环境中有意义
> 
> Remember that JavaScript can be run in different environments. The BOM only makes sense in a browser environment. This means that other environments (such as Node.js) probably won't have a `window` object, although they will still have a global object; for example, Node.js has an object called `global`.
>
> 请记住，JavaScript 可以在不同环境中运行。BOM 仅在浏览器环境中有意义。这意味着其他环境（例如 Node.js）可能没有 `window` 对象，尽管它们仍然会有全局对象；例如，Node.js 有一个名为 `global` 的对象。
>
> If you don't know the name of the global object, you can also refer to it using the keyword `this` in the global scope. The following code provides a quick way of assigning the variable `global` to the global object:
>
> 如果你不知道全局对象的名称，也可以在全局作用域中使用关键字 `this` 来引用它。以下代码提供了一种快速方法，将变量 `global` 赋值给全局对象：
>
> ```
> // from within the global scope
> const global = this;
> ```

## 全局变量

All the way back in Chapter 2, we introduced the concept of global variables. These are variables that are created without using the const, let or var keywords. Global variables can be accessed in all parts of the program.

早在第 2 章，我们就介绍了全局变量的概念。这些变量是在不使用 const、let 或 var 关键字的情况下创建的。全局变量可以在程序的所有部分中访问。

Global variables are actual properties of a global object. In a browser environment, the global object is the window object. This means that any global variable created is actually a property of the window object, as can be seen in the example below:

全局变量是全局对象的实际属性。在浏览器环境中，全局对象是 window 对象。这意味着创建的任何全局变量实际上都是 window 对象的属性，如下例所示：

```
x = 6; // global variable created
<< 6
window.x // same variable can be accessed as a property of
-> the window object
<< 6
// both variables are exactly the same
window.x === x;
<< true
```

In general, you should refer to global variables without using the window object; it's less typing and your code will be more portable between environments. An exception is if you need to check whether a global variable has been defined. For example, the following code will throw a ReferenceError if x has not been defined:

通常，你应该不使用 window 对象来引用全局变量；这样输入更少，代码在不同环境之间也更具可移植性。例外情况是，如果你需要检查全局变量是否已定义。例如，如果 x 未定义，以下代码将抛出 ReferenceError：

```
if (x) {
// do something
}
```

However, if the variable is accessed as a property of the window object, then the code will still work, as window.x will simply return false, meaning the block of code will not be evaluated:

但是，如果变量作为 window 对象的属性来访问，代码仍然可以工作，因为 window.x 只会返回 false，这意味着代码块不会被求值：

```
if (window.x) {
// do something
}
```

Some functions we've already met, such as `parseInt()` and `isNaN()`, are actually methods of the global object, which in a browser environment makes them methods of the `window` object:

我们已经遇到的一些函数，例如 `parseInt()` 和 `isNaN()`，实际上是全局对象的方法，在浏览器环境中，它们是 `window` 对象的方法：

```
window.parseInt(4.2);
<< 4

window.isNaN(4.2);
<< false
```

Like variables, it's customary to omit accessing them through the `window` object.

与变量一样，通常省略通过 `window` 对象来访问它们。

> > **ES6 中的更改**
> >
> > ES6 made `parseInt()` and `isNaN()` methods of the `Number` object, so they can both be called using the following code:
> >
> > ES6 将 `parseInt()` 和 `isNaN()` 设为 `Number` 对象的方法，因此可以使用以下代码调用它们：
> >
> > ```
> > Number.parseInt(4.2);
> > << 4
> >
> > Number.isNaN(4.2);
> > << false
> > ```

## 对话框

In Chapter 1, we introduced three functions that produced dialogs in the browsers: `alert()`, `confirm()` and `prompt()`. These are not part of the ECMAScript standard, although all major browsers support them as methods of the `window` object.

在第 1 章，我们介绍了三个在浏览器中生成对话框的函数：`alert()`、`confirm()` 和 `prompt()`。这些不属于 ECMAScript 标准，尽管所有主要浏览器都将它们作为 `window` 对象的方法支持。

The window.alert() method will pause the execution of the program and display a message in a dialog box. The message is provided as an argument to the method, and undefined is always returned:

window.alert() 方法会暂停程序的执行并在对话框中显示一条消息。消息作为参数提供给该方法，并且始终返回 undefined：

```
window.alert('Hello');
<< undefined
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_345_0.png)

### 9-1. 警告对话框

The window.confirm() method will stop the execution of the program and display a confirmation dialog that shows the message provided as an argument, and giving the options of OK or Cancel. It returns the boolean values of true if the user clicks OK, and false if the user clicks Cancel:

window.confirm() 方法会停止程序的执行并显示一个确认对话框，该对话框显示作为参数提供的消息，并提供“确定”或“取消”选项。如果用户单击“确定”，则返回布尔值 true；如果用户单击“取消”，则返回 false：

```
window.confirm('Do you wish to continue?');
<< undefined
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_346_0.png)

### 9-2. 确认对话框

The window.prompt() method will stop the execution of the program. It displays a dialog that shows a message provided as an argument, as well as an input field that allows the user to enter text. This text is then returned as a string when the user clicks OK. If the user clicks Cancel, null is returned:

window.prompt() 方法会停止程序的执行。它显示一个对话框，该对话框显示作为参数提供的消息，以及一个允许用户输入文本的输入字段。当用户单击“确定”时，此文本将作为字符串返回。如果用户单击“取消”，则返回 null：

```
window.prompt('Please enter your name:');
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_347_0.png)

### 9-3. 提示对话框

### 谨慎使用

It's worth reiterating again that these methods will stop the execution of a program in its tracks. This means that everything will stop processing at the point the method is called, until the user clicks 'OK' or 'Cancel'. This can cause problems if the program needs to process something else at the same time or the program is waiting for a callback function.

值得再次强调的是，这些方法会立即停止程序的执行。这意味着在调用方法的点处，所有处理都会停止，直到用户单击“确定”或“取消”。如果程序需要同时处理其他内容，或者程序正在等待回调函数，这可能会导致问题。

There are some occasions when this functionality can be used as an advantage, for example, a `window.confirm()` dialog can be used as a final check to see if a user wants to delete a resource. This will stop the program from going ahead and deleting the resource while the user decides what to do.

在某些情况下，此功能可以作为优势使用，例如，`window.confirm()` 对话框可以作为最终检查，查看用户是否想要删除资源。这将防止程序在用户决定做什么之前继续删除资源。

It's also worth keeping in mind that most browsers allow users to disable any dialogs from repeatedly appearing, meaning they are not a feature to be relied upon.

还值得记住的是，大多数浏览器允许用户禁用任何对话框重复出现，这意味着它们不是可以依赖的功能。

## 浏览器信息

The window object has a number of properties and methods that provide information about the user's browser.

window 对象具有许多属性和方法，可提供有关用户浏览器的信息。

### 哪个浏览器？

The window object has a navigator property that returns a reference to the Navigator object. The Navigator object contains information about the browser being used. Its userAgent property will return information about the browser and operating system being used. For example, if I run the following line of code, it shows that I am using Safari version 10 on Mac OS:

window 对象有一个 navigator 属性，它返回对 Navigator 对象的引用。Navigator 对象包含有关正在使用的浏览器的信息。其 userAgent 属性将返回有关正在使用的浏览器和操作系统的信息。例如，如果我运行以下代码行，它显示我正在 Mac OS 上使用 Safari 版本 10：

```
window.navigator.userAgent
<< "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_3)
-> AppleWebKit/602.4.8 (KHTML, like Gecko) Version/10.0.3
-> Safari/602.4.8"
```

Don't rely on this information though, as it can be modified by a user to masquerade as a different browser. It can also be difficult to make any sense of the string returned, because all browsers pretend to be others to some degree. For example, every browser will include the string 'Mozilla' in its userAgent property, for reasons of legacy Netscape compatibility. The userAgent property has been deprecated from the official specification, but it remains well supported in all major browsers.

但是，不要依赖此信息，因为用户可以修改它来伪装成不同的浏览器。返回的字符串也可能难以理解，因为所有浏览器在某种程度上都会伪装成其他浏览器。例如，每个浏览器都会在其 userAgent 属性中包含字符串 'Mozilla'，原因是出于与旧版 Netscape 的兼容性。userAgent 属性已从官方规范中弃用，但它在所有主要浏览器中仍然得到很好的支持。

### 位置，位置，位置

The window.location property is an object that contains information about the URL of the current page. It contains a number of properties that provide information about different fragments of the URL.

window.location 属性是一个包含当前页面 URL 信息的对象。它包含许多属性，可提供有关 URL 不同片段的信息。

The href property returns the full URL as a string:

href 属性以字符串形式返回完整的 URL：

```
window.location.href
<< "https://www.sitepoint.com/premium/books/
javascript-novice-to-ninja"
```

This property (as well as most of the others in this section) is a read/write property, which means it can also be changed by assignment. If this is done, the page will be reloaded using the new property. For example, entering the following line into the browser console will redirect the page to the SitePoint JavaScript channel:

此属性（以及本节中的大多数其他属性）是读/写属性，这意味着它也可以通过赋值来更改。如果这样做，页面将使用新属性重新加载。例如，将以下行输入到浏览器控制台中将把页面重定向到 SitePoint JavaScript 频道：

```
window.location.href = 'https://www.sitepoint.com/javascript/'
<< 'https://www.sitepoint.com/javascript/'
```

The protocol property returns a string describing the protocol used (such as http, https, pop2, ftp etc.). Note that there is a colon (:) at the end:

protocol 属性返回描述所使用协议的字符串（例如 http、https、pop2、ftp 等）。请注意末尾有一个冒号（:）：

```
window.location.protocol
<< "https:"
```

The host property returns a string describing the domain of the current URL and the port number (this is often omitted if the default port 80 is used):

host 属性返回描述当前 URL 的域和端口号的字符串（如果使用默认端口 80，则通常省略）：

```
window.location.host
<< "www.sitepoint.com"
```

The hostname property returns a string describing the domain of the current URL:

hostname 属性返回描述当前 URL 的域的字符串：

```
window.location.hostname
<< "www.sitepoint.com"
```

The port property returns a string describing the port number, although it will return an empty string if the port is not explicitly stated in the URL:

port 属性返回描述端口号的字符串，尽管如果 URL 中未明确指定端口，它将返回空字符串：

```
window.location.port
<< ""
```





pathname 属性返回紧跟在域名后面的路径字符串：

```
window.location.pathname
<< "/premium/books/javascript-novice-to-ninja"
```

search 属性返回一个以 "?" 开头并后跟查询字符串参数的字符串。如果没有查询字符串参数，则返回空字符串。这是我在 SitePoint 上搜索 'JavaScript' 时得到的结果：

```
window.location.search
<< "?q=javascript&limit=24&offset=0&page=1&content_types[]=All&slugs[]=all&states[]=available&amp;order="
```

hash 属性返回一个以 "#" 开头并后跟片段标识符的字符串。如果没有片段标识符，则返回空字符串：

```
window.location.hash
<< ""
```

origin 属性返回一个显示当前页面来源的协议和域名的字符串。该属性是只读的，因此无法更改：

```
window.location.origin
<< "https://www.sitepoint.com"
```

window.location 对象还具有以下方法：

- reload() 方法可用于强制重新加载当前页面。如果给定参数为 true，它将强制浏览器从服务器重新加载页面，而不是使用缓存页面。

- assign() 方法可用于加载作为参数提供的 URL 的另一个资源，例如：

```
window.location.assign('https://www.sitepoint.com/')
```

- replace() 方法与 assign() 方法几乎相同，只是当前页面不会存储在会话历史记录中，因此用户无法使用后退按钮导航回该页面。

- toString() 方法返回包含完整 URL 的字符串：

```
window.location.toString();
<< "https://www.sitepoint.com/javascript/"
```

## 浏览器历史记录

window.history 属性可用于访问当前浏览器会话中任何先前访问过的页面的信息。请勿将其与新的 HTML5 History API 混淆。1

window.history.length 属性显示在到达当前页面之前访问了多少个页面。

window.history.go() 方法可用于转到特定页面，其中 0 表示当前页面：

```
window.history.go(1); // goes forward 1 page
window.history.go(0); // reloads the current page
window.history.go(-1); // goes back 1 page
```

还有 window.history.forward() 和 window.history.back() 方法，可分别用于向前和向后导航一页，就像使用浏览器的前进和后退按钮一样。

## 控制窗口

可以使用 window.open() 方法打开一个新窗口。它将要打开的页面的 URL 作为第一个参数，窗口标题作为第二个参数，属性列表作为第三个参数。这也可以赋值给一个变量，以便稍后在代码中引用该窗口：

```
const popup = window.open('https://sitepoint.com', 'SitePoint', 'width=400,height=400,resizable=yes');
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_352_0.png)

9-4. 一个弹出窗口

close() 方法可用于关闭窗口，前提是你对它有引用：

```
popup.close();
```

还可以使用 window.moveTo() 方法移动窗口。它接受两个参数，即窗口要移动到的屏幕的 X 和 Y 坐标：

```
window.moveTo(0,0); // will move the window to the top-left corner of the screen
```

可以使用 window.resizeTo() 方法调整窗口大小。它接受两个参数，指定调整大小后的窗口的宽度和高度：

```
window.resizeTo(600,400);
```

## 烦人的弹出窗口

这些方法在很大程度上导致 JavaScript 名声不好，因为它们被用于创建通常包含侵入性广告的烦人弹出窗口。从可用性角度来看，调整或移动用户的窗口也是个坏主意。

许多浏览器会阻止弹出窗口，并在某些情况下禁止调用其中一些方法。例如，如果打开多个标签页，则无法调整窗口大小。你也无法移动或调整不是使用 window.open() 创建的窗口的大小。

使用这些方法很少有意义，因此在使用之前请三思而后行。几乎总会有更好的替代方案，而忍者程序员会努力寻找它。

## 屏幕信息

window.screen 对象包含浏览器显示所在屏幕的信息。你可以分别使用 height 和 width 属性以像素为单位查找屏幕的高度和宽度：

```
window.screen.height << 1024
```

```
window.screen.width
<< 1280
```

availHeight 和 availWidth 可用于查找屏幕的高度和宽度，不包括任何操作系统菜单：

```
window.screen.availWidth
<< 1280

window.screen.availHeight
<< 995
```

colorDepth 属性可用于查找用户显示器的颜色位深度，尽管除了收集用户统计数据之外，这样做的用例很少：

```
window.screen.colorDepth;
<< 24
```

## 在移动设备上更有用

Screen 对象在移动设备上有更多用途。它还允许你执行诸如关闭设备屏幕、检测方向变化或将其锁定在特定方向等操作。

## 谨慎使用

前一节中介绍的许多方法和属性在过去曾被滥用于可疑活动，例如用户代理嗅探，或检测屏幕尺寸以决定是否显示某些元素。这些做法（幸运的是）现在已被更好的做法所取代，例如媒体查询和特性检测，将在下一章中介绍。

## Document 对象

每个 window 对象都包含一个 document 对象。该对象具有处理加载到窗口中的页面的属性和方法。在第 6 章中，我们介绍了文档对象模型以及用于操作页面上项目的属性和方法。document 对象包含一些值得查看的其他方法。

```
document.write()
```

write() 方法只是将一段文本写入页面。如果页面已经加载，它将完全替换当前文档：

```
document.write('Hello, world!');
```

这将用字符串 'Hello, world!' 替换整个文档。可以在字符串中包含 HTML，这将成为 DOM 树的一部分。例如，以下代码片段将创建一个 <h1> 标签节点和一个子文本节点：

```
document.write('<h1>Hello, world!</h1>');
```

document.write() 方法还可以在文档内的 <script> 标签中使用，以将字符串注入到标记中。这不会覆盖页面上的其余 HTML。以下示例将文本 "Hello, world!" 放在 <h1> 标签内，页面的其余部分将正常显示：

```
<h1>
<script>document.write("Hello, world!")</script>
</h1>
```

document.write() 的使用备受诟病，因为它只能通过在 HTML 文档中混合 JavaScript 来实际使用。它仍然有一些极少数合法的用途，但忍者程序员几乎永远不需要使用它。

## Cookie

Cookie 是保存在用户计算机本地的小文件。它们由 Netscape 发明，作为绕过 HTTP 是无状态协议的一种方法。这意味着浏览器不会记住一次请求到下一次请求的任何内容。因此，每次用户访问页面时，都不会记住任何先前访问的信息。Cookie 可以通过存储可在请求之间检索的信息来绕过此问题。

Cookie 的一个限制是，它们只能由设置它们的同一域名的网页读取。这是为了防止网站能够访问用户的信息，例如他们访问过的其他网站。Cookie 还限制最多存储 4KB 的数据，尽管每个域允许 20 个 Cookie，这可以累积相当多的数据。

Cookie 可用于个性化用户的浏览体验、存储用户偏好、跟踪用户选择（例如购物车）、身份验证和跟踪用户。近年来，出于跟踪目的使用 Cookie 受到了很多诟病。在许多情况下，它们用于数据存储的用途开始被新的 HTML5 localStorage API 所取代，因为它允许存储更多数据。这在第 14 章中介绍。Cookie 仍然用于保留状态信息（例如用户是否已登录），因为它们在每个 HTTP 请求中在客户端和服务器之间传递。

Cookie 采用文本文件的形式，包含由分号分隔的名称/值对列表。例如，Cookie 文件可能包含以下信息：

```
"name=Superman; hero=true; city=Metropolis"
```





![](img/e25e4472c1fc278a7ec6b680e8bc627d_357_0.png)

## EU Cookie 指令

欧盟 Cookie 指令是一项立法，要求位于欧盟国家的网站在设置任何 Cookie 之前先征得许可。然而，未来这一要求可能会成为全球浏览器设置的一部分，而不是由每个单独的网站承担征得设置 Cookie 许可的责任。

## 创建 Cookie

要创建 Cookie，请使用 document.cookie 属性将其分配给 JavaScript 的“Cookie 存储”，如下所示：

```
document.cookie = 'name=Superman';
<< "name=Superman"
```

document.cookie 属性表现为一种特殊的字符串。向其分配另一个 Cookie 不会覆盖整个属性，而只是将其追加到字符串末尾。因此，我们可以通过将更多 Cookie 分配给 document.cookie 来添加它们：

```
document.cookie = 'hero=true';
<< "hero=true"
document.cookie = 'city=Metropolis';
<< "city=Metropolis"
```

## 更改 Cookie 值

Cookie 的值可以通过使用相同的名称但不同的值重新分配给 document.cookie 来更改。以下代码将更新上一节中设置的两个 Cookie 的值：

```
document.cookie = 'name=Batman'
<< "name=Batman"
document.cookie = 'city=Gotham'
<< "city=Gotham"
```

## 读取 Cookie

要查看 Cookie 存储的当前内容，只需输入 `document.cookie`：

```
document.cookie:
<< "name=Batman; hero=true; city=Gotham"
```

我们可以使用 split 方法将字符串拆分为包含每个名称/值对的数组，然后使用 `for of` 循环遍历该数组：

```
const cookies = document.cookie.split('; ');
for (crumb of cookies){
  const [key, value] = crumb.split('=');
  console.log(`The value of ${key} is ${value}`);
}
<< The value of name is Batman
The value of hero is true
The value of city is Gotham
```

要查看 Cookie 在实际网站中的使用示例，可以访问几乎任何网站，打开浏览器控制台，然后输入 `document.cookie`。

## Cookie 过期日期

Cookie 默认是会话 Cookie。这意味着它们会在浏览器会话结束后被删除（当用户关闭浏览器标签页或窗口时）。可以通过在设置 Cookie 时在末尾添加 "; expires=date" 来使 Cookie 持久化——即超出浏览器会话仍然有效，其中 date 是 UTC 字符串格式 Day, DD-Mon-YYYY HH:MM:SS GMT 的日期值。以下示例设置了一个在一天后过期的 Cookie：

```
const expiryDate = new Date();
const tomorrow = expiryDate.getTime() + 1000 * 60 * 60 * 24;
expiryDate.setTime(tomorrow);

document.cookie = 'name=Batman; expires=${
  expiryDate.toUTCString()}';
```

另一种方法是设置 max-age 值。它以秒为单位取值，但在 Internet Explorer 10 之前的版本中不受支持：

```
document.cookie = 'name=Batman; max-age=86400' // 86400 secs
// = 1 day
```

> **不要依赖 Cookie 过期**
>
> 包含敏感信息的应用程序不应依赖使用这些方法使 Cookie 过期。在崩溃后使用“会话恢复”功能时，浏览器有时会保留本应已过期的 Cookie 中存储的信息。

## Cookie 的路径和域

默认情况下，Cookie 只能由设置该文件的同一目录和域中的页面读取。这是出于安全考虑，以限制对 Cookie 的访问。

可以更改路径，以便根目录中的任何页面都可以读取 Cookie。设置 Cookie 时，只需在末尾添加字符串 '; path=/' 即可：

```
document.cookie = 'name=Batman; path=/'
```

也可以通过在 Cookie 末尾添加 "; domain=domainName" 来设置域：

```
document.cookie = 'name=Batman; domain=sitepoint.com';
```

无论如何，Cookie 只能由创建它的域读取，但这样做将允许 sitepoint.com 的所有子域（例如 javascript.sitepoint.com 和 books.sitepoint.com）读取它。

## 安全 Cookie

在 Cookie 末尾添加字符串 '; secure' 可确保其仅通过安全的 HTTPS 网络传输：

```
document.cookie = 'name=Batman; secure';
```

## 删除 Cookie

要删除 Cookie，需要将其过期时间设置为过去的时间：

```
document.cookie = 'name=Batman; expires=Thu, 01 Jan 1970 00:00:01 GMT';
```

如果 Cookie 是会话 Cookie，则在关闭标签页或窗口时它会过期。

## 笨拙的 Cookie

JavaScript 的 Cookie 处理非常基础，而且也相当麻烦。许多开发者使用 Cookies.js² 或 jsCookie³ 等库。你甚至可以尝试开发自己的一组函数，以使处理 Cookie 更加容易。

- 2. https://github.com/ScottHamper/Cookies
- 3. https://github.com/js-cookie/js-cookie

## setTimeout()

window 对象提供了一些有用的方法来安排函数的执行，以及以固定间隔重复执行函数。

window.setTimeout() 方法将函数回调作为其第一个参数，将毫秒数作为其第二个参数。尝试在控制台中输入以下示例。它应该在三秒后（即 3000 毫秒）显示一个警告对话框：

```
window.setTimeout(() => alert("Time's Up!"), 3000);
<< 4
```

请注意，该方法返回一个整数。这是用于引用特定超时的 ID。还可以使用 window.clearTimeout() 方法取消超时。尝试再次调用代码，并记下返回的数字：

```
window.setTimeout(() => alert("Time's Up!"), 3000);
<< 5
```

现在在警告弹出之前快速输入以下代码，确保输入先前返回的数字（在你的情况中可能不是 5！）：

```
window.clearTimeout(5);
<< undefined
```

如果你足够快并且使用了正确的 ID，则警告被阻止发生。

## setInterval()

window.setInterval() 方法的工作方式与 window.setTimeout() 类似，区别在于它会在每给定的毫秒数后重复调用回调函数。

前一个示例使用了匿名函数，但也可以像这样使用命名函数：

```
function chant(){ console.log('Beetlejuice'); }
```

现在我们可以设置间隔并将其分配给一个变量：

```
const summon = window.setInterval(chant,1000);
<< 6
```

这应该每秒（1,000 毫秒）在控制台中显示消息“Beetlejuice”。

要停止此操作，可以使用 window.clearInterval() 方法并将变量 repeat 作为参数（这是因为 window.setInterval() 方法返回其 ID，因此它将被分配给变量 repeat）：

```
window.clearInterval(summon);
```

## 使用 this 关键字

在使用这些定时方法中的任何一个时，如果方法使用了 this 关键字，请小心。this 的绑定被设置为 window 对象，而不是方法所属的对象，因此可能会产生一些意外结果：

```
const person = {
name: 'Superman',
introduce() {
console.log(`Hi, I'm ${this.name}`);
}
};

setTimeout(person.introduce, 50);
<< Hi, I'm
```

在上面的示例中，this.name 的值为 undefined，因为代码正在查找名为 name 的 window 对象属性，而该属性不存在。

有办法将 this 绑定到对象上，这些内容将在第 12 章中讨论。

## 动画

setTimeout() 和 setInterval() 方法可用于为网页上的元素制作动画。例如，让我们创建一个显示彩色正方形并使其旋转的网页。创建一个名为“animation”的文件夹，其中包含名为 index.html、styles.css 和 main.js 的文件。将以下代码放入 index.html 中：

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Animation Example</title>
<link rel='stylesheet' href='styles.css'>
</head>
<body>
<div id='square'></div>
```





<script src="main.js"></script>
</body>
</html>

这会在页面上放置一个ID为'square'的div。

接下来，添加以下 styles.css：

```
#square {
margin: 100px;
width: 100px;
height: 100px;
background: #d16;
}
```

这将设置div的位置、尺寸和颜色。现在来制作动画——将以下代码添加到 main.js：

```
const squareElement = document.getElementById('square');
let angle = 0;

setInterval( () => {
angle = (angle + 2) % 360;
squareElement.style.transform = `rotate(${angle}deg)`
}, 1000/60);
```

这段代码获取我们square div的引用，然后将名为angle的变量设置为0。接着我们使用setInterval()方法将angle的值增加2（我们还使用%运算符，使其在360时重置为0），然后设置transform CSS3属性以旋转该角度。第二个参数是1000/60，相当于每秒60帧的帧速率。

在浏览器中打开 animation.html，你应该能看到一个旋转的正方形，不过它可能相当慢且不够流畅。在window.requestAnimationFrame()方法出现之前，这是使用JavaScript实现动画的唯一方式。

### requestAnimationFrame

window对象的此方法与window.setInterval()方法的工作方式大致相同，尽管它有一些改进以优化其性能。这些改进包括充分利用浏览器内置的图形处理能力，以及在标签页非活动状态时不运行动画，从而实现更流畅的性能。它在所有主要浏览器中都受支持，包括Internet Explorer 10及更高版本。将main.js中的代码更改为以下内容：

```
const squareElement = document.getElementById('square');
let angle = 0;

function rotate() {
  angle = (angle + 2)%360;
  squareElement.style.transform = `rotate(${(angle)}deg)`;
  window.requestAnimationFrame(rotate);
}

const id = requestAnimationFrame(rotate);
```

这与之前的代码类似，但这次我们将旋转代码放在一个名为rotate的函数内。该函数的最后一行使用window.requestAnimationFrame()方法，并将rotate()函数作为参数传入。这将递归调用rotate()函数。无法使用requestAnimationFrame()设置帧速率；它通常为每秒60帧，尽管它针对所使用的设备进行了优化。

要启动动画，我们需要调用requestAnimationFrame()方法，并将rotate()函数作为参数传入。这将返回一个唯一ID，可使用window.cancelAnimationFrame()方法停止动画：

```
cancelAnimationFrame(id);
```

刷新animation.html页面，你应该会注意到动画比之前快得多且更流畅，如下所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_366_0.png)

## 9-5. 浏览器中的动画

## 考虑改用CSS

旋转动画示例演示了如何在浏览器中使用JavaScript执行动画。它也可以使用纯CSS动画实现，只需在styles.css中添加以下样式规则：

```
#square {
    margin: 100px;
    width: 100px;
    height: 100px;
    background: #cc0;
    animation: spin 4s linear infinite;
}

@keyframes spin { from { transform:rotate(0deg); } to { transform:rotate(3600deg); } }
```

一般来说，对于任何动画效果，通常使用CSS更好，尽管有时JavaScript可能是更好的解决方案。

## Quiz Ninja 项目

我们现在要添加一个计时器，为测验增加“限时挑战”元素。我们将使用window对象的setInterval()方法来添加时间限制。首先，我们要在HTML中为计时器添加一个元素。更新index.html文件中的<header>，以包含额外的id为timer的<div>元素：

```
<header>
    <h1>Quiz Ninja!</h1>
    <div id='timer'>Time:
        <strong>20</strong></div>
    <div id='score'>Score:
        <strong>0</strong></div>
</header>
```

我们将使用此ID，在main.js文件中将此元素的引用作为view对象的一个属性添加进去：

```
timer: document.querySelector('#timer strong')
```

接下来，我们需要将以下代码添加到game.start()方法中：

```
this.secondsRemaining = 20;
this.timer = setInterval( this.countdown , 1000 );
```

这将game对象的一个名为secondsRemaining的属性初始化为20。它用于以秒为单位测量游戏将持续多久。下一行设置一个间隔，每秒（1000毫秒）调用一次名为countdown()的方法。需要将此方法添加到game对象中：

```
countdown() {
  game.secondsRemaining--;
  view.render(view.timer, game.secondsRemaining);
  if(game.secondsRemaining < 0) {
    game.gameOver();
  }
}
```

此函数使用--运算符将我们之前初始化的secondsRemaining变量减1，然后调用view.render()方法，以便在标题中显示剩余秒数。最后，我们检查时间是否已低于零，如果是，则调用gameOver()函数，因为时间已用完！

最后，我们必须在game.gameOver()方法的末尾添加一行代码，以便在游戏结束时移除间隔，否则它将继续倒计时超过零！为了防止这种情况，我们将以下代码行放在gameOver()函数内的任何位置：

```
gameOver(){
  view.render(view.info, 'Game Over, you scored ${this.score} point${this.score === 1 ? 's' : ''}');
  view.teardown();
  clearInterval(this.timer);
}
```

现在尝试在浏览器中打开index.html来玩这个游戏，看看在限时挑战的额外压力下你表现如何。

你可以在CodePen⁴上查看实时示例。

## 章节总结

- window对象是浏览器中的全局对象。
- 全局变量实际上是浏览器环境中window对象的属性。
- alert、confirm()和prompt()都是window对象的方法，会打开暂停程序执行的对话框。
- window.navigator对象提供关于用户浏览器和操作系统的信息，尽管它可能不可靠。
- window.location对象提供当前页面URL的信息。
- window.history对象保存会话中已访问页面的信息。
- 你可以打开、关闭、调整大小和移动窗口（不过，这并不意味着你应该这样做！）。
- window.screen对象提供关于用户屏幕的信息。
- document.write()是向文档写入文本的过时方法，应避免使用。
- Cookie可以使用`document.cookie`属性在请求之间存储小段信息。
- `window.setTimeout()`方法可用于在设定的时间后调用函数。可以使用`clearTimeout()`方法将其取消。
- `window.setInterval()`方法可用于重复调用函数。可以使用`clearInterval()`方法将其停止。
- `window.requestAnimationFrame()`方法可用于利用浏览器内置的图形功能生成流畅且优化的动画。可以使用`cancelAnimationFrame()`方法将其取消。

在下一章中，我们将探讨如何在JavaScript中处理错误和编写测试。

# 第 10 章

## 测试与调试

错误和缺陷是编程中的常态——它们始终存在。忍者程序员会尽一切努力将错误发生率降到最低，并寻找方法快速识别和处理它们。

在本章中，我们将涵盖以下主题：

- 错误、异常和警告
- 测试与调试的重要性
- 严格模式
- 浏览器中的调试
- 错误对象
- 抛出异常
- 异常处理
- 测试框架
- 我们的项目——我们将向Quiz Ninja应用程序添加一些日志消息和测试

## 错误、异常和警告

当程序出错时会导致错误。它们通常由以下原因之一引起：

- 系统错误——程序正在与之交互的系统或外部设备出现问题。
- 程序员错误——程序包含错误的语法或有缺陷的逻辑；甚至可能只是一个拼写错误。
- 用户错误——用户输入了程序无法处理的错误数据。

作为程序员，我们通常对外部系统的工作方式影响甚微，因此修复系统错误的根本原因可能很困难。尽管如此，我们仍应了解它们，并尝试通过绕过它们引起的任何问题来降低其影响。程序员错误是我们的责任，因此我们必须确保将其降到最低并及时修复。我们还应尝试通过预测可能引发错误的任何交互来限制用户错误，并确保以不影响用户体验的方式处理它们。甚至可以认为，用户错误实际上也是程序员错误，因为程序应设计成防止用户犯错。

## 异常

异常是一种错误，它会产生一个返回值，程序随后可以使用该值来处理错误。例如，尝试调用一个方法，该方法是

不存在的变量会导致引用错误并抛出异常，如下例所示，当我们尝试调用神话中的 unicorn() 函数时：

```
unicorn();
<< ReferenceError: unicorn is not defined
```

## 堆栈跟踪

异常也会生成堆栈跟踪。这是一系列导致错误发生点的函数或方法调用。导致错误的通常不仅仅是单个函数或方法调用。堆栈跟踪会从错误发生点开始逆向追溯，以找出启动该序列的原始函数或方法。下例展示了堆栈跟踪如何帮助你找到错误的源头：

```
function three(){ unicorn(); }
function two(){ three(); }
function one(){ two(); }
one();

<< index.html:13 Uncaught ReferenceError: unicorn is
not defined
    at three (index.html:13)
    at two (index.html:17)
    at one (index.html:21)
    at index.html:24
```

在此示例中，我们有三个函数：函数 one() 调用函数 two()，然后由函数 two() 调用函数 three()。函数 three() 随后调用不存在的 unicorn() 函数并导致错误。我们可以使用堆栈跟踪逆向查看，发现此错误最初是由调用函数 one() 造成的。

## 警告

如果代码中存在不足以导致程序崩溃的错误，可能会出现警告。这意味着程序在出现警告后将继续运行。这听起来可能不错，但可能会带来问题，因为产生警告的问题可能导致程序继续错误运行。

可能导致警告的一个错误示例是给未声明的变量赋值：

```
pi = 3.142;
<< JavaScript Warning: assignment to undeclared
variable
```

请注意，并非所有浏览器都会对上述示例中的代码显示警告，因此如果你尝试运行，可能看不到警告。

警告和异常在不同环境中显示方式不同。某些浏览器会在浏览器窗口角落显示一个小图标，以指示发生了异常或警告。其他浏览器则需要打开控制台才能查看任何警告或异常。

当浏览器中发生运行时错误时，HTML 仍然会显示，但 JavaScript 代码将在后台停止工作，起初这并不总是显而易见。如果发生警告，JavaScript 将继续运行（尽管可能运行不正确）。

## 测试与调试的重要性

在错误处理方面，JavaScript 是一种相当宽容的语言；直到 ECMAScript 3 版本才实现异常。它不会提醒用户程序中出现了错误，而是在后台静默失败，有时情况仍然如此。起初这似乎是个好主意，但错误可能会产生无人察觉的意外或错误结果，或者在后台潜伏很长时间，然后导致程序轰然崩溃。静默失败使得错误难以发现，且更难追踪。

出于这个原因，忍者程序员应确保其编写的代码在开发环境中失败得“响亮”，以便任何错误都能被快速识别和修复。在生产环境中，忍者程序员应尽量让代码优雅地失败（尽管不能完全静默——我们仍需知道存在错误），以尽可能不影响用户体验。这通过确保捕获并处理异常，并对代码进行严格测试来实现。

## 严格模式

ECMAScript 5 引入了严格模式，该模式会产生更多异常和警告，并禁止使用一些已弃用的功能。这是因为严格模式将以前仅被视为“糟糕风格”的编码习惯视为实际错误。

增加错误发生的可能性起初可能看起来是个坏主意，但尽早发现错误，远比让它们在以后造成问题要好得多。在严格模式下编写代码也有助于提高代码的清晰度和速度，因为它遵循约定，并且如果使用任何糟糕的编码习惯，会抛出异常。

不使用严格模式通常被称为“糟糕模式”，因为它对糟糕的编程习惯很宽容。严格模式鼓励编写更高质量的 JavaScript，以符合忍者程序员的标准，因此推荐使用。

严格模式只需将以下字符串添加到 JavaScript 文件的第一行：

```
'use strict';
```

任何使用严格模式的 JavaScript 引擎都会识别此字符串。如果引擎不支持严格模式，该字符串将被简单地忽略。

要查看其效果，如果在严格模式下尝试给未声明的变量赋值，你会得到一个异常，而不是警告：

```
'use strict';

e = 2.718;
<< ReferenceError: e is not defined
```

你甚至可以通过在函数内添加该行来按函数使用严格模式。严格模式将仅应用于该函数内的内容：

```
function strictly() {
'use strict';
// function code goes here
}
```

事实上，调用严格模式的推荐方式是将所有代码放入自调用函数中（将在第 12 章中更详细介绍），如下所示：

```
(function() {
'use strict';
// All your code would go inside this function
})();
```

在文件开头放置 'use strict' 将强制对文件中的所有 JavaScript 启用严格模式。如果你使用他人代码，无法保证他们使用了严格模式编码。这种技术将确保只有你的代码被强制使用严格模式。

### 模块与 'use strict'

ES6 引入了 JavaScript 模块（将在第 15 章中介绍）。这些是默认处于严格模式下的自包含代码片段，因此不需要 'use strict' 声明。

### 代码检查工具

除了使用严格模式之外，还可以使用 JSLint、JSHint 和 ESLint 等代码检查工具来测试 JavaScript 代码的质量。它们旨在突出显示任何糟糕的编程习惯或语法错误，如果不遵循某些样式约定（例如代码缩进方式），它们会发出警告。它们可能非常不近人情，并使用一些主观的编码约定，例如不使用 ++ 和 -- 自增运算符（JSLint 的情况）。代码检查工具也有助于强制执行编程风格指南。在团队合作时，这特别有用，因为它确保每个人都遵循相同的约定。

可以将代码检查工具作为文本编辑器插件添加；这样在你输入时会突出显示任何糟糕的代码。另一个选项是使用在线代码检查工具，允许你直接粘贴到页面上以获取反馈。另一个选项是使用 npm 在计算机上安装代码检查软件。然后可以将其作为工作流程的一部分运行。

通过代码检查测试并不能保证你的代码正确，但这意味着代码会更加一致，且不太可能出现问题。

### 特性检测

在 JavaScript 中编程可能是一个移动目标，因为它使用的 API 处于不断变化的状态。而且，作为 HTML5 规范的一部分，不断有新的 API 在开发中（这些内容将在第 14 章中介绍）。浏览器厂商不断为这些新功能添加支持，但并不总能跟上。更糟糕的是，某些浏览器会支持某些功能，而其他浏览器则不会。你也不能总是依赖用户使用最新的浏览器。

确定浏览器对某功能支持情况的推荐方法是使用特性检测。这是通过使用 if 语句来检查对象或方法是否存在，然后再尝试实际调用该方法来完成的。例如，假设我们想要使用闪亮的新 holoDeck API（据我所知，这实际上并不存在……尚未），我们会将任何方法调用包装在以下 if 块中：

```
if (window.holoDeck) {
virtualReality.activate();
}
```

这样可以确保如果浏览器不支持该方法，不会发生错误，因为引用不存在的对象（如 window.virtualReality）会返回 undefined。由于它是一个 falsy 值，if 块不会运行，但在 if 块之外调用方法 virtualReality.activate() 会导致抛出异常。特性检测保证仅在方法实际存在时才调用它，如果方法不存在，则会优雅地失败，而不会抛出任何异常。

Modernizr 是一个提供实现特性检测的简便方法的库，Can I Use 是另一个有用的资源，用于检查不同浏览器中当前支持哪些功能。

检查浏览器支持的“老派”方法被称为浏览器嗅探。这涉及使用上一章中遇到的 window.navigator.userAgent 属性返回的字符串来识别用户的浏览器。然后可以为该浏览器使用相关方法。然而，不推荐这种方法，因为用户代理字符串可能并不准确。此外，考虑到你可能要开发的大量功能，以及许多浏览器对这些功能支持情况的变化性，这种方法将极难实现和维护。

## 浏览器中的调试

调试是找出代码中错误发生位置并处理它们的过程。在许多情况下，错误发生的位置并不


它始终位于其源头，因此你需要运行程序以查看其执行不同阶段的情况。在这样做时，创建所谓的断点可能很有用，断点会停止代码的进度，并允许我们查看程序中该点处不同变量的值。在浏览器中调试 JavaScript 代码有多种选择。

## 可靠的警报

最基本的调试形式是在代码的某些点使用 alert() 方法显示对话框。因为 alert() 会在点击 OK 之前停止程序运行，所以它允许我们在代码中有效地设置断点，以便检查该点处变量的值是否符合我们的预期。请看下面检查人员年龄是否合适的示例：

```
function amIOldEnough(age){
if (age = 12) {
alert(age);
return 'No, sorry.';
} else if (age < 18) {
return 'Only if you are accompanied by an adult.';
}
else {
return 'Yep, come on in!';
}
}
```

if 块内的 alert 方法将允许我们查看该点处 age 变量的值。点击 OK 后，我们可以检查函数是否返回了正确的消息。

如果你尝试上面的示例，会发现代码中有一个错误：

```
amIOldEnough(21)
<< 'No, sorry.'
```

传入参数 21 应该返回字符串 Yep, come on in!，但它却返回了 No, sorry.。如果你运行了示例，就会看到警报消息显示变量 age 的值为 12，尽管函数传入的参数是 21。仔细检查后会发现，犯了一个经典错误。我们不是在检查 age 的值是否等于 12，而是不小心将 12 赋值给了它！要检查相等性，应该使用 === 而不是 =，因为 = 会给变量赋值（即使在 if 块内也是如此）。

实际上，我们希望对所有小于 12 的 age 值返回消息 No, sorry.，因此可以将代码更新如下：

```
function amIOldEnough(age){
if (age < 12) {
alert(age);
return 'No, sorry.';
} else if (age < 18) {
return 'Only if you are accompanied by an adult.';
}
else {
return 'Yep, come on in!';
}
}
```

再试一次，它就按预期工作了：

```
amIOldEnough(21)
<< 'Yep, come on in!'
```

过去使用警报进行调试是唯一的选择，但自那时起 JavaScript 开发已有所进步，如今不鼓励将其用于调试目的。

## 使用控制台

大多数现代 JavaScript 环境都有一个 console 对象，它提供多种用于记录信息和调试的方法。它并非 ECMAScript 规范的正式组成部分，但在所有主要浏览器和 Node.js 中都得到了良好支持。

- 我们已经见过并使用了 console.log() 方法。它可以用于在程序的不同阶段记录变量的值，尽管它不会像 alert() 那样实际停止程序的执行。例如，我们可以在 amIOldEnough() 函数中添加一些 console.log() 语句，以记录函数中的位置以及 age 变量的值：

```
function amIOldEnough(age){
console.log(age);
if (age < 12) {
console.log(`In the if with ${age}`);
return 'No, sorry.';
} else if (age < 18) {
console.log(`In the else-if with ${age}`);
return 'Only if you are accompanied by an adult.';
} else {
console.log(`In the else with ${age}`);
return 'Yep, come on in!';
}
}
```

- console.trace() 方法会在控制台中记录交互式堆栈跟踪。这将显示代码运行过程中在异常发生之前被调用的函数。

## 调试工具

大多数现代浏览器也都有调试工具，允许你在代码中设置断点，在特定点暂停执行。然后你可以查看这些点处所有变量的值并对其进行修改。在追踪错误时，这非常有用。以下是各主要浏览器调试器文档的链接：

- Firefox
- Edge
- Chrome
- Safari

最有用的命令之一是 debugger 关键字。它会在代码中创建一个断点，暂停代码执行，并允许你查看程序当前运行到的位置。你还可以将鼠标悬停在任何变量上，查看该点处变量的值。然后可以通过单击播放按钮重新启动程序。

下面的示例展示了如何在 amIOldEnough() 函数中使用 debugger 命令。如果你将下面的代码输入到浏览器的控制台中，然后调用 amIOldEnough() 函数，浏览器的调试工具将自动启动，你可以通过将鼠标悬停在变量上来查看 age 变量的值：

```
function amIOldEnough(age){
debugger;
if (age < 12) {
debugger;
return 'No, sorry.';
} else if (age < 18) {
debugger;
return 'Only if you are accompanied by an adult.';
} else {
debugger;
return 'Yep, come on in!';
}
}
amIOldEnough(16);
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_383_0.png)

10-1. 使用调试工具

> **发布前移除调试代码**
> 
> 请记住，在发布任何代码之前移除对 debugger 命令的所有引用，否则当人们尝试使用程序时，程序看起来会冻结！

## 错误对象

当发生异常时，错误对象可以由主机环境创建，也可以在代码中使用构造函数创建，如下所示：

```
const error = new Error();
```

这个构造函数接受一个用作错误消息的参数：

```
const error = new Error('Oops, something went wrong');
```

还有七个用于特定错误的错误对象：

- EvalError 在当前的 ECMAScript 规范中未使用，仅为了向后兼容而保留。它曾用于在使用全局 eval() 函数时识别错误。

- 当数字超出允许的值范围时，会抛出 RangeError。

- 当引用不存在的项目时，会抛出 ReferenceError。例如，调用未定义的函数。

- 当代码语法有误时，会抛出 SyntaxError。

- 当使用的值类型有误时，会抛出 TypeError；例如，期望数字时却使用了字符串。

- 当编码或解码 URI 出现问题时，会抛出 URIError。

- InternalError 是一种非标准错误，当 JavaScript 引擎中发生错误时会抛出。常见原因是递归过多。

这些错误对象也可以用作构造函数来创建自定义错误对象：

```
const error = new TypeError('You need to use numbers in this function');
```

所有错误对象都有许多属性，但它们在不同浏览器中的使用往往不一致。通常安全可用的属性只有：

- name 属性以字符串形式返回所使用的错误构造函数的名称，例如 "Error" 或 "ReferenceError"。

- message 属性返回错误的描述，应作为参数提供给 Error 构造函数。

- stack 属性将返回该错误的堆栈跟踪。这是一个非标准属性，不建议在生产环境中使用。

## 抛出异常

到目前为止，我们看到的是 JavaScript 引擎在发生错误时自动抛出的错误。也可以使用 throw 语句抛出自己的异常。这样可以将代码中的任何问题暴露并处理，而不是让它们在后台悄然潜伏。

throw 语句可以应用于任何 JavaScript 表达式，导致程序执行停止。例如，以下所有代码行都会导致程序停止：

```
throw 2;
throw 'Up';
throw { toys: 'out of pram' };
```

不过，最佳实践是抛出一个错误对象。然后可以在 catch 块中捕获它，本章后面将介绍：

```
throw new Error('Something has gone badly wrong!');
```

例如，让我们编写一个名为 squareRoot() 的函数来查找数字的平方根。可以使用 Math.sqrt() 方法来实现，但对于负数参数它会返回 NaN。这并不完全正确（答案应该是虚数，但 JavaScript 不支持虚数）。如果用户尝试使用负数参数，我们的函数将抛出一个错误：

```
function squareRoot(number) {
'use strict';
if (number < 0) {
throw new RangeError('You can't find the square root of negative numbers')
}
return Math.sqrt(number);
};
```





让我们来试一下：

```
squareRoot(121);
<< 11

squareRoot(-1);
<< RangeError: You can't find the square root of
negative numbers
```

## 异常处理

当发生异常时，程序会随错误消息终止。在开发中这很理想，因为它让我们能够识别并修复错误。但在生产环境中，程序看起来就像崩溃了，这对忍者程序员来说并不体面。

通过捕获错误，可以优雅地处理异常。任何错误都可以对用户隐藏，但仍可被识别。然后我们可以适当地处理错误——甚至可以忽略它——并保持程序运行。

### try、catch 和 finally

如果我们怀疑一段代码会导致异常，可以将其包装在 try 块中。这会正常运行块内的代码，但如果发生异常，它会将抛出的错误对象传递给 catch 块。下面是一个使用我们之前 squareRoot() 函数的简单示例：

```
function imaginarySquareRoot(number) {
    'use strict';
    try {
        return String(squareRoot(number));
    } catch(error) {
        return squareRoot(-number)+'i';
    }
}
```

只有在 try 块中抛出异常时，catch 块内的代码才会运行。错误对象会自动作为参数传递给 catch 块。这使我们能够查询错误的 name、message 和 stack 属性，并适当地处理它。在这里，我们实际上返回一个虚数的字符串表示：

```
imaginarySquareRoot(-49) // no error message shown
<< '7i'
```

可以在 catch 块之后添加一个 finally 块。无论是否发生异常，它都会在 try 或 catch 块之后始终执行。如果你希望某段代码在两种情况下都运行，这很有用。我们可以利用这一点来修改 imaginarySquareRoot() 函数，使其在返回答案之前添加 "+" 或 "-"：

```
function imaginarySquareRoot(number) {
  'use strict';
  let answer;
  try {
    answer = String(squareRoot(number));
  } catch(error) {
    answer = squareRoot(-number)+"i";
  } finally {
    return '+' + answer;
  }
}
```

## 测试

测试是编程中经常被忽视的重要部分。编写好的测试意味着你的代码在开发过程中会更不脆弱，并且任何错误都能尽早被发现。

测试可以简单地是一个测试一段代码是否按预期运行的函数。例如，我们可以使用以下函数来测试我们之前编写的 squareRoot() 函数是否返回正确答案：

```
function itSquareRoots4() {
return squareRoot(4) === 2;
}
```

这里我们将 squareRoot(4) 的结果与数字 2 进行比较。如果我们的函数按预期工作，这将返回 true，而它确实如此：

```
itSquareRoots4();
<< true
```

这绝不是对函数的彻底测试——函数返回 2 可能只是个偶然，而且这可能是它能正常工作的唯一值。不过，它确实演示了如何为任何编写的函数开始实现测试。

## 测试驱动开发

测试驱动开发（TDD）是在编写任何实际代码之前编写测试的过程。显然，这些测试最初会失败，因为没有代码可测试。下一步是编写一些代码来使测试通过。之后，代码会被重构，以使其更快、更易读，并消除任何重复。代码在每个阶段都会持续测试，以确保其继续正常工作。每次实现新功能时，都应该以小的增量方式遵循此过程，从而产生以下工作流程：

- 1. 编写测试（最初会失败）
- 2. 编写代码以通过测试
- 3. 重构代码
- 4. 测试重构后的代码
- 5. 为新功能编写更多测试

这通常被称为 TDD 的“红-绿-重构”周期，因为失败的测试通常显示为红色，而通过的测试显示为绿色。

测试驱动开发被认为是最佳实践，但在现实中，你会发现大多数开发者在编写测试时倾向于更务实。TDD 思维很难始终使用，归根结底，有测试总比没有测试好。事实上，即使是最优秀的程序员也不总是使用 TDD10，并且对此不予道歉。本章中我们介绍了一个示例，但不会在本书其余部分的大多数示例中使用它，因为这会使书过于冗长！

## 测试框架

可以编写自己的测试，就像我们之前看到的 itSquareRoots4() 测试函数一样，但这可能是一个繁琐的过程。测试框架提供了一种结构来编写有意义的测试并运行它们。JavaScript 有大量可用的框架，但我们将重点关注 Jest 框架。

### Jest

Jest11 是一个由 Facebook 创建的 TDD 框架，最近获得了很大的流行度。它通过为常见的测试断言提供辅助方法，使创建和运行测试变得容易。

要使用 Jest，首先需要使用 npm 安装它。在终端中输入以下命令：

```
npm install -g jest
```

这应该会全局安装 Jest。要检查一切是否正常，尝试运行以下命令以检查已安装的版本号：

10. http://david.heinemeierhansson.com/2014/tdd-is-dead-long-live-testing.html
11. https://facebook.github.io/jest/

```
jest -v
<< v19.0.2
```

你的安装中版本号可能不同，但如果它返回一个值，则表示 Jest 已正确安装。

接下来我们将创建一个示例测试来查看它是否有效。让我们编写一个测试来查看我们之前的 squareRoot() 函数是否有效。创建一个名为 squareRoot.test.js 的文件并添加以下代码：

```
function squareRoot(number) {
  'use strict';
  if (number < 0) {
    throw new RangeError("You can't find the square root of
negative numbers")
  }
  return Math.sqrt(number);
};

test('square root of 4 is 2', () => {
  expect(squareRoot(4)).toBe(2);
});
```

此文件包含我们正在测试的 squareRoot() 函数，以及一个 test() 函数。test() 函数的第一个参数是一个描述我们正在测试内容的字符串，在这里是 'square root of 4 is 2'。第二个参数是一个匿名函数，其中包含一个名为 expect() 的函数，它将我们正在测试的函数作为参数，并返回一个期望对象。期望对象有一系列称为匹配器的方法。在上面的示例中，匹配器是 toBe()，它测试我们的 squareRoot() 函数返回的值是否与提供的参数值相同（在这里是 2）。这些匹配器的命名方式使其读起来像英语句子，从而更易于理解（即使对于非程序员），并且提供的反馈更有意义。上面的示例几乎读作 'expect the square root of 4 to be 2'。重要的是要认识到，归根结底，这些只是函数，因此它们的行为与 JavaScript 中的任何其他函数完全相同。这意味着任何有效的 JavaScript 代码都可以在测试函数中运行。

要运行此测试，只需导航到包含 squareRoot.test.js 文件的文件夹并输入以下命令：

```
jest -c {}
```

这将运行该文件夹中所有以 “test.js” 结尾的文件。末尾的 -c {} 标志是 “configuration” 的缩写。我们不需要任何额外配置，因此只需将其作为空对象传递。

如果一切正常，它应该产生以下输出：

```
<< PASS ./squareRoot.test.js
√ square root of 4 is 2 (2ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        2.996s
```

太好了！这告诉我们有 1 个测试，并且仅用了 2 毫秒就通过了！

## 数值运算

为了演示 TDD 过程，我们将尝试创建一个名为 “Number Cruncher” 的小型库，其中将包含一些对数字进行操作的函数。我们将尝试实现的第一个函数将称为 factorsOf()。它将接受一个数字作为参数，并返回该数字的所有因数12作为数组。

12. 一个数的因数（或除数）是任何能整除该数且不留余数的整数。例如，6 的因数是 1、2、3 和 6。





既然我们在进行TDD，我们需要先编写测试，因此创建一个名为 numberCruncher.test.js 的文件并添加以下代码：

```
test('factors of 12', () => {
expect(factorsOf(12)).toEqual([1,2,3,4,6,12]);
});
```

> ### toEqual() 的用法
> 
> 我们在此测试中使用了 toEqual() 匹配器。这是因为我们正在测试一个数组：

这个测试表明，当 12 作为参数提供时，我们的 factorsOf() 函数应返回一个包含 12 的所有因数的数组，且按顺序排列。如果我们运行此测试，可以看到它惨遭失败：

```
jest -c {}
<< FAIL ./numberCruncher.test.js
• factors of 12

  ReferenceError: factorsOf is not defined

at Object.<anonymous>.test
↳ (numberCruncher.test.js:2:10)
↳ at process._tickCallback
↳ (internal/process/next_tick.js:103:7)

✕ factors of 12 (6ms)

Test Suites: 1 failed, 1 total
Tests:       1 failed, 1 total
Snapshots:   0 total
Time:        1.424s
```

好吧，你期待什么呢？我们还没有写任何代码！让我们尝试编写 factorsOf() 函数。将以下内容添加到 numberCruncher.test.js 文件的顶部：

```
'use strict';

function factorsOf(n) {
  const factors = [];

  for (let i=1; i < n ; i++) {
    if (n/i === Math.floor(n/i)){
      factors.push(i);
    }
  }

  return factors;
}
```

此函数创建一个名为 factors 的局部变量并将其初始化为空数组。然后它遍历从 1 到 n（作为参数给出的数字）的每个整数值，如果该数是因数，则使用 push() 方法将其添加到因数数组中。我们通过查看 n 除以整数 1 时结果是否为没有余数的整数来测试它是否为因数（这是因数的定义）。

> ### 这并不完全现实
> 为了使本示例更简单，我们将代码放在与测试相同的文件中，但在实际中，您通常会将它们保存在单独的文件中。

再次运行测试：

```
jest -c {}
<< FAIL ./numberCruncher.test.js
• factors of 12

expect(received).toBe(expected)

Expected value to be (using ===):
[1, 2, 3, 4, 6, 12]
Received:
[1, 2, 3, 4, 6]

Difference:
- Expected
+ Received

@@ -2,7 +2,6 @@
1,
2,
3,
4,
6,
6,
- 12,
]

at Object.<anonymous>.test
-> (numberCruncher.test.js:14:25)
at process._tickCallback
-> (internal/process/next_tick.js:103:7)

X factors of 12 (12ms)

Test Suites: 1 failed, 1 total
Tests: 1 failed, 1 total
Snapshots:   0 total
Time:        0.801s, estimated 1s
Ran all test suites.
```

哎呀，它仍然失败了。这次，失败消息更具体一些。它说它期望数组 [1,2,3,4,6,12]，但收到了数组 [1,2,3,4,6]——最后一个数字 12 缺失。查看我们的代码，这是因为循环仅在 i < n 时继续。我们需要 i 一直运行到包含 n，只需对代码进行微小调整：

```
function factorsOf(n) {
const factors = [];
for (let i = 1; i <= n ; i++) { // change on this line
if (n/i === Math.floor(n/i)){
factors.push(i);
}
}
return factors;
}
```

现在，如果您再次运行测试，应该会看到一条确认测试已通过的消息：

```
jest -c {}
<< PASS ./numberCruncher.test.js
√ factors of 12 (7ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        3.012s
Ran all test suites.
```

我们的测试通过了，但这并不意味着我们可以就此停止。TDD 循环中还有一个步骤：重构。

有几个地方可以整理代码。首先，我们只应测试到数字的平方根为止的因数，因为如果 i 是因数，那么 n/i 也将是因数。例如，如果您要查找 36 的因数，当我们测试 2 是否为因数时，会发现它能被 36 整除 18 次。这意味着 2 是因数，但也意味着 18 也是因数。因此，我们将开始成对查找因数，其中一个低于数字的平方根，另一个高于数字的平方根。这将大幅减少 for 循环的步骤数。

其次，测试 i 是否为 n 的因数可以使用 % 运算符更简洁地编写。如果 i 是 n 的因数，那么 n%i 将等于 0，因为没有余数。

我们还需要在函数末尾对数组进行排序，因为因数不再按顺序添加。我们可以使用第 4 章中看到的带回调函数的 sort() 方法来实现这一点。

让我们将 numberCruncher.test.js 中的代码重构为以下内容：

```
function factorsOf(n) {
    const factors = [];
    for (let i = 1, max = Math.sqrt(n); i <= max; i++) {
        if (n%i === 0){
            factors.push(i,n/i);
        }
    }
    return factors.sort((a,b) => a - b);
}
```

再次运行测试以确认它仍然通过：

```
jest -c {}
<< PASS ./numberCruncher.test.js
✓ factors of 12 (8ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        1.615s
Ran all test suites.
```

现在我们的测试已通过，代码也已重构，是时候添加更多功能了。让我们编写另一个名为 isPrime() 的函数，如果数字是质数则返回 true，否则返回 false。让我们先在 numberCruncher.test.js 文件末尾为此编写几个新测试：

```
test('2 is prime', () => {
 expect(isPrime(2)).toBe(true);
});

test('10 is not prime', () => {
 expect(isPrime(10)).not.toBe(true);
});
```

第一个测试检查当提供质数（2）作为参数时是否返回 true，另一个测试检查当给出非质数（10）作为参数时是否不返回 true。这些测试使用 toBe() 匹配器来检查结果是否为 true。请注意使用 not 匹配器进行否定的巧妙用法（尽管我们可能应该检查它是否为 false，因为如果返回的不是 true，此测试将通过）。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_397_0.png)

如果您再次运行测试，将看到我们的新测试失败，而因数测试仍然通过：

```
jest -c {}
<< FAIL ./numberCruncher.test.js
• 2 is prime

ReferenceError: isPrime is not defined

at Object.<anonymous>.test
↪ (numberCruncher.test.js:18:10)
at process._tickCallback
↪ (internal/process/next_tick.js:103:7)

• 10 is not prime

ReferenceError: isPrime is not defined

at Object.<anonymous>.test
✓ (numberCruncher.test.js:22:10)
↳ at process._tickCallback
↳ (internal/process/next_tick.js:103:7)

✓ factors of 12 (4ms)
✕ 2 is prime (1ms)
✕ 10 is not prime (1ms)

Test Suites: 1 failed, 1 total
Tests: 2 failed, 1 passed, 3 total
Snapshots:   0 total
Time:        0.812s, estimated 1s
Ran all test suites.
```

这是可以预料的，因为我们尚未为它们编写任何代码。

我们最好编写 isPrime() 函数。这将使用 factorsOf() 函数，并检查 factorsOf() 函数返回的数组中的因数数量是否为 2。这是因为所有质数都恰好有两个因数。将以下代码添加到 numberCruncher.test.js 文件的底部：

```
function isPrime(n) {
  return factorsOf(n).length === 2;
}
```

现在，如果我们再次运行测试，可以看到我们的三个测试都已通过：

```
jest -c {}
<< PASS ./numberCruncher.test.js
✓ factors of 12 (6ms)
✓ 2 is prime (1ms)
✓ 10 is not prime (1ms)

Test Suites: 1 passed, 1 total
Tests: 3 passed, 3 total
Snapshots:   0 total
Time:        2.853s
Ran all test suites.
```

我们的函数库正在壮大！下一步是再次重构代码。目前代码有点脆弱，因为两个函数都接受负数和非整数值，而这些都不是质数。它们还允许提供非数值参数。事实证明，如果将这些值传递给 `factorsOf()` 函数，它会静默失败并返回空数组。最好抛出异常以指示使用了不正确的参数。让我们创建一些测试来检查是否会发生这种情况。将以下测试添加到 `numberCruncher.test.js` 文件中：

```
it('should throw an exception for non-numerical data', () => {
expect(() => factorsOf('twelve')).toThrow();
});

it('should throw an exception for negative numbers', () => {
expect(() => factorsOf(-2)).toThrow();
});

it('should throw an exception for non-integer numbers', () => {
expect(() => factorsOf(3.14159)).toThrow();
});
```

这些测试都使用 `toThrow()` 方法来检查如果输入了错误的数据作为参数，是否抛出了异常。

顺便提一下，我们可以添加一些额外测试，使 `isPrime()` 函数也能处理任何不正确的参数。在这些情况下，不需要抛出异常；非数值数据、负数和非整数都不是质数，所以


该函数只需返回 false。将以下代码添加到 numberCruncher.test.js 文件的底部：

```
test('non-numerical data returns not prime', () => {
expect(isPrime('two')).toBe(false);
});

test('non-integer numbers return not prime', () => {
expect(isPrime(1.2)).toBe(false);
});

test('negative numbers return not prime', () => {
expect(isPrime(-1)).toBe(false);
});
```

如果你再次运行测试，你会看到 factorsOf() 函数的新测试按预期失败，但 isPrime() 函数的新测试竟然通过了。这是个幸运的意外，因为 factorsOf() 函数返回了一个空数组，而空数组的长度恰好不是 2，因此函数无论如何都会返回 false。

让我们尝试通过在 factorsOf() 函数中抛出一些异常来使所有测试通过。将 numberCruncher.test.js 中的 factorsOf() 函数更改为以下内容：

```
function factorsOf(n) {
if(Number.isNaN(Number(n))) {
throw new RangeError('Argument Error: Value must be an integer');
}

if(n < 0) {
throw new RangeError('Argument Error: Number must be positive');
}

if(!Number.isInteger(n)) {
throw new RangeError('Argument Error: Number must be an integer');
}

const factors = [];
for (let i = 1, max = Math.sqrt(n); i <= max ; i++) {
    if (n%i === 0) {
        factors.push(i,n/i);
    }
}
return factors.sort((a,b) => a - b);
}
```

现在该函数会检查是否将负数或非整数作为参数提供，并在两种情况下都抛出异常。让我们再次运行测试：

```
jest -c{
<< FAIL ./numberCruncher.test.js
• non-numerical data returns not prime
RangeError: Argument Error: Value must be an integer
at factorsOf (numberCruncher.test.js:5:11)
at isPrime (numberCruncher.test.js:23:10)
at Object.<anonymous>.test (numberCruncher.test.js:57:10)
• non-integer numbers return not prime
RangeError: Argument Error: Number must be an integer
at factorsOf (numberCruncher.test.js:11:11)
at isPrime (numberCruncher.test.js:23:10)
at Object.<anonymous>.test (numberCruncher.test.js:61:10)
• negative numbers return not prime
RangeError: Argument Error: Number must be positive
at factorsOf (numberCruncher.test.js:8:11)
at isPrime (numberCruncher.test.js:23:10)
at Object.<anonymous>.<test> (numberCruncher.test.js:65:10)

✓ Returns factors of 12 (4ms)
✓ 2 is prime (1ms)
✓ 10 is not prime
✓ Exception for non-numerical data
✓ Exception for negative numbers (1ms)
✓ Exception for non-integer numbers
✗ Non-numerical data returns not prime (2ms)
✗ Non-integer numbers return not prime
✗ Negative numbers return not prime (1ms)

Test Suites: 1 failed, 1 total
Tests: 3 failed, 6 passed, 9 total
Snapshots: 0 total
Time: 3.516s
Ran all test suites.
```

哦不！我们对 `factorsOf()` 函数的测试全都通过了……但异常导致 `isPrime()` 函数出错并使测试失败。我们需要添加代码来处理在 `isPrime()` 函数内部调用 `factorsOf()` 函数时可能抛出的任何异常。这听起来正是 try 和 catch 块该做的事！将 `numberCruncher.test.js` 文件中的 `isPrime()` 函数更改为以下内容：

```
function isPrime(n) {
try {
return factorsOf(n).length === 2;
} catch(error) {
return false;
}
}
```

现在我们已将原始代码放入 try 块中，因此如果 `factorsOf()` 抛出异常，我们可以将其传递给 catch 块并处理错误。我们在这里所要做的就是，如果抛出错误，则简单地返回 `false`。

现在我们将再次运行测试，希望你会看到以下消息：

```
jest -c{}
<< PASS ./numberCruncher.test.js
✓ Returns factors of 12 (4ms)
✓ 2 is prime (1ms)
✓ 10 is not prime
✓ Exception for non-numerical data (1ms)
✓ Exception for negative numbers
✓ Exception for non-integer numbers (1ms)
✓ Non-numerical data returns not prime
✓ Non-integer numbers return not prime (1ms)
✓ Negative numbers return not prime

Test Suites: 1 passed, 1 total
Tests: 9 passed, 9 total
Snapshots: 0 total
Time: 2.381s
Ran all test suites.
```

太好了！我们的所有测试现在都通过了。我们就到此为止，但希望这能展示如何使用 TDD 通过失败、通过和重构循环以小步骤不断添加功能。

## Quiz Ninja 项目

我们现在将使用 `console.log()` 方法来记录某些重要函数被调用时的情况。这将有助于使 Quiz Ninja 项目中的代码更易于调试。游戏中的主要函数都是 `game` 对象的方法：`game.start()`、`game.ask()`、`game.check(event)` 和 `game.gameOver()`。将以下代码行添加到相关函数的开头：

```
console.log('start() invoked');
console.log('ask() invoked');
console.log('check(event) invoked');
console.log('gameOver() invoked');
```

这些声明会在每个方法被调用时在控制台中记录一条消息，因此我们可以看到程序在运行时的位置。不过，这对玩家没有任何影响，因为我们只是在使用控制台。

尝试在浏览器中打开控制台的情况下玩游戏。当程序运行时，你应该能在控制台中看到记录的消息，如下面的屏幕截图所示：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_404_0.png)

10-2. 在打开控制台的情况下玩 Quiz Ninja

你可以在 CodePen14 上查看实时示例。

## 章节总结

- 代码中的错误是不可避免的，最好尽早而非尽晚地发现它们。
- 可以使用字符串 "use strict" 将 JavaScript 放入严格模式。这可以用于整个文件或仅单个函数。
- 可以使用 linting 工具来确保你的代码遵循良好实践和约定。
- 功能检测可以在调用方法之前检查是否支持该方法，从而帮助避免抛出异常。
- 控制台和浏览器内置的调试工具可用于交互式查找和修复代码中的错误。
- 可以使用 throw 语句抛出异常。
- 发生异常时会创建一个错误对象。
- 任何放在 try 块中的代码在发生异常时都会将任何错误对象传递给 catch 块。无论是否发生异常，finally 块中的任何代码都会运行。
- 测试驱动开发是编写失败测试，然后编写通过测试的代码，然后在实现每个新功能时重构代码的实践。
- 可以使用 Jest 框架来测试你的代码。

在下一章中，我们将把对函数的理解提升到一个新水平，并尝试在 JavaScript 中使用一些函数式编程技术。

# 第 11 章

## 进一步了解函数

我们在第 4 章中介绍过函数，但那时才刚刚入门。在 JavaScript 中，函数是一等对象，这意味着它们可以像其他任何值一样被传递。它们可以拥有自己的属性和方法，还可以将其他函数作为参数，并被其他函数返回。这使得它们在 JavaScript 中是一个非常灵活的工具，有各种技术和模式可用于使代码更清晰。

在本章中，我们将涵盖以下主题：

- 函数属性和方法
- 立即调用的函数表达式
- 自定义函数
- 递归函数
- 回调
- Promise
- 异步函数
- 返回函数的函数
- 闭包
- 函数式编程简介
- 柯里化
- 项目 — 使用本章中的技术改进一些函数

### 函数属性和方法

函数是一等对象这一事实意味着它们本身可以拥有属性和方法。例如，所有函数都有一个 length 属性，它返回函数的参数数量。

让我们以我们在第 4 章中编写的 square() 函数为例：

```
function square(x) {
  return x*x;
}
```

如果我们查询 length 属性，可以看到它接受一个参数：

square.length
<< 1




## call() 和 apply() 方法

call() 方法可用于将函数内 this 的值设置为作为第一个参数提供的对象。

在以下示例中，sayHello() 函数引用了一个名为 this 的未指定对象，该对象具有一个名为 name 的属性：

```
function sayHello(){
  return `Hello, my name is ${this.name}`;
}
```

我们可以创建一些具有 name 属性的对象，然后使用 call() 方法调用 sayHello() 函数，将每个对象作为参数提供。这样，函数中 this 将采用该对象的值：

```
const clark = { name: 'Clark' };
const bruce = { name: 'Bruce' };

sayHello.call(clark);
<< 'Hello, my name is Clark'

sayHello.call(bruce);
<< 'Hello, my name is Bruce'
```

如果被调用的函数需要任何参数，则需要在第一个参数（始终是 this 的值）之后将其作为参数提供。例如，让我们更新 sayHello() 函数，以提供一个作为参数传递的更通用的问候语：

```
function sayHello(greeting='Hello'){
  return `${greeting}, my name is ${this.name}`;
}

sayHello.call(clark, 'How do you do');
<< 'How do you do, my name is Clark'

sayHello.call(bruce);
<< 'Hello, my name is Bruce'
```

如果函数体中未将对象作为 `this` 引用，仍可以使用 `call()` 方法调用它，但需要将 `null` 作为其第一个参数。例如，我们可以使用 `call()` 方法调用 `square()` 函数，如下所示：

```
square.call(null, 4)
<< 16
```

`apply()` 方法的工作方式相同，区别在于函数的参数作为数组提供，即使只有一个参数：

```
square.apply(null, [4])
<< 16
```

如果用作参数的数据已经是数组形式，这可能很有用，尽管在 ES6 中并不真正需要，因为可以使用展开运算符将数组值拆分为单独的参数。

这是两个强大的方法，因为它们允许编写不绑定到特定对象（作为该对象的方法）的通用函数。这使得函数的使用方式更加灵活。

## 自定义属性

没有什么能阻止你以与向 JavaScript 中任何对象添加属性相同的方式向函数添加自己的属性。例如，你可以向函数添加一个 `description` 属性来描述它的功能：

```
square.description = 'Squares a number that is provided as an argument'
<< 'Squares a number that is provided as an argument'
```

## 记忆化

此功能的一个有用特性是它提供结果缓存，即 **记忆化**。

如果函数计算返回值需要一些时间，我们可以将结果保存在缓存属性中。然后，如果以后再次使用相同的参数，我们可以从缓存中返回值，而无需重新计算结果。例如，假设对数字求平方是一项耗时的昂贵计算操作。我们可以重写 square() 函数，使其将每个结果保存在作为函数属性的缓存对象中：

```
function square(x){
  square.cache = square.cache || {};
  if (!square.cache[x]) {
    square.cache[x] = x*x;
  }
  return square.cache[x]
}
```

如果我们尝试多次调用该函数，可以看到缓存对象存储了结果：

```
square(3);
<< 9
square(-11);
<< 121
square.cache;
<< {"3": 9, "-11": 121}
```

## 立即调用的函数表达式

立即调用的函数表达式（或 IIFE，发音为“iffy”）是一个匿名函数，顾名思义，它在定义后立即被调用。这很容易实现：在函数定义末尾放置括号（记住我们使用括号来调用函数）。函数还必须转换为表达式，方法是将整个声明放在括号内，如本示例所示：

```
(function(){
const temp = 'World';
console.log(`Hello ${temp}`);
})();
<< 'Hello World'
```

IIFE 是执行任务的一种有用方式，同时将任何变量封装在函数作用域内。这意味着全局命名空间不会被大量变量名污染。

### 临时变量

一旦变量被声明，就无法将其从作用域中删除。如果变量只是暂时需要，而它在代码后面仍然可用，可能会造成混淆。更糟糕的是，变量名可能与另一段代码（例如外部 JavaScript 库）冲突，导致错误。将任何使用临时变量的代码放在 IIFE 内部，可以确保它仅在 IIFE 调用期间可用，然后将消失。以下示例使用 IIFE 交换两个全局变量 a 和 b 的值。此过程需要使用一个名为 temp 的临时变量，该变量仅在 IIFE 调用期间存在：

```
let a = 1;
let b = 2;
(() => {
const temp = a;
a = b;
b = temp;
})();

a;
<< 2

b;
<< 1

console.log(temp);
<< Error: 'temp is not defined'
```

这表明函数调用后变量 `temp` 不存在。

请注意，在 ES6 中交换两个变量的值不需要此技术，可以使用解构，如下所示：

```
let [a,b] = [1,2];
[a,b] = [b,a];

a;
<< 2

b;
<< 1
```

## 初始化代码

IIFE 可用于设置不再需要的任何初始化代码。由于代码只运行一次，无需创建可重用的命名函数，所有变量也都是临时的。IIFE 将被调用一次，并在页面加载时设置任何变量、对象和事件处理程序。以下示例向控制台记录欢迎消息，然后消除组装消息所用的所有临时变量：

```
(function() {
const name = 'Peter Parker'; // This might be obtained from a cookie in reality
const days = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const date = new Date(); today = days[date.getDay()];
console.log(`Welcome back ${name}. Today is ${today}`);
})();
<< 'Welcome back Peter Parker. Today is Tuesday'
```

请注意，在 ES6 中，只需将代码放在块内即可实现大部分功能。这是因为使用 const 或 let 时，变量具有块作用域，而在早期版本的 JavaScript 中，只有函数维护变量的作用域。上述示例使用以下代码同样有效：

```
{
const name = 'Peter Parker'; // This might be obtained from a cookie in reality
const days = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const date = new Date(); today = days[date.getDay()];
console.log(`Welcome back ${name}. Today is ${today}`);
}
<< 'Welcome back Peter Parker. Today is Tuesday'
```

## 安全使用严格模式

在上一章中，我们讨论了使用严格模式来避免任何不规范的编码习惯。仅将 'use strict' 放在文件开头的问题之一是，它会对文件中的所有 JavaScript 强制执行严格模式，如果你使用他人的代码，无法保证他们也使用了严格模式。

为避免这种情况，使用严格模式的推荐方法是将所有代码放在 IIFE 内部，如下所示：

```
(function() {
'use strict';

// All your code would go inside this function
})();
```

这确保了仅 IIFE 内部的代码被强制使用严格模式。

## 创建自包含代码块

IIFE 可用于将一段代码封装在其自身的私有作用域内，以免干扰程序的其他部分。以这种方式使用 IIFE 意味着代码可以单独添加或删除。示例展示了两个块 A 和 B，它们能够相互独立地运行代码：

```
(function() {
// block A
const name = 'Block A';
console.log(`Hello from ${name}`);
})();

(function() {
// block B
const name = 'Block B';
console.log(`Hello from ${name}`);
})();

<< Hello from Block A
 Hello from Block B
```



请注意，两个代码块都包含一个名为 name 的变量，但模块之间不会相互干扰。这是一种将程序部分分离为离散部分的有用方法，尤其是用于测试目的。

同样，在 ES6 中，只需将代码的不同部分放入块中即可实现这一点。ES6 还支持一种更强大的模块模式，将在第 15 章中介绍。

## 自定义并重写自身的函数

JavaScript 的动态特性意味着函数不仅可以调用自身，还可以定义自身，甚至重新定义自身。这是通过将匿名函数赋值给与函数同名的变量来实现的。

请考虑以下函数：

```
function party(){
console.log('Wow this is amazing!');
party = function(){
console.log('Been there, got the T-Shirt');
}
}
```

这会在控制台记录一条消息，然后重新定义自身以在控制台记录另一条消息。当函数被调用一次后，它的行为就好像是这样定义的：

```
function party() {
console.log('Been there, got the T-Shirt');
}
```

第一次之后每次调用函数时，都会记录消息“Been there, got the T-Shirt”：

```
party();
<< 'Wow this is amazing!'

party();
<< 'Been there, got the T-Shirt'

party();
<< 'Been there, got the T-Shirt'
```

如果函数也被赋值给另一个变量，该变量将保留原始函数定义且不会被重写。这是因为原始函数被赋值给一个变量，然后在函数内部，一个与函数同名的变量被赋值给另一个函数。如果我们创建一个名为 beachParty 的变量，在 party() 函数第一次被调用和重新定义之前将其赋值给 party() 函数，就可以看到这种情况的示例：

```
function party(){
  console.log('Wow this is amazing!');
  party = function(){
    console.log('Been there, got the T-Shirt');
  }
}

const beachParty = party; // note that the party function has not been invoked

beachParty(); // the party() function has now been redefined, even though it hasn't been called explicitly
<< 'Wow this is amazing!'

party();
<< 'Been there, got the T-Shirt'

beachParty(); // but this function hasn't been redefined
<< 'Wow this is amazing!'

beachParty(); // no matter how many times this is called it will remain the same
<< "Wow this is amazing!"
```

## 丢失属性

如果函数之前设置了任何属性，当函数重新定义自身时，这些属性将丢失。在前面的示例中，我们可以设置一个 `music` 属性，并查看函数被调用并重新定义后它不再存在：

```
function party() {
  console.log('Wow this is amazing!');
  party = function() {
    console.log('Been there, got the T-Shirt');
  }
}

party.music = 'Classical Jazz'; // set a property of the function

party();
<< "Wow this is amazing!"

party.music; // function has now been redefined, so the property doesn't exist
<< undefined
```

这被称为**惰性定义模式**，通常在首次调用时需要一些初始化代码时使用。这意味着初始化可以在首次调用时完成，然后函数可以被重新定义为你希望它在每次后续调用时的样子。

## 初始化时分支

这种技术可以与我们在上一章讨论的特性检测结合使用，创建能够重写自身的函数，称为初始化时分支。这使得函数能够在浏览器中更有效地工作，并避免每次调用时都检查特性。

让我们以我们虚构的 unicorn 对象为例，它尚未在所有浏览器中获得完全支持。在上一章中，我们探讨了如何使用特性检测来检查是否支持它。现在我们可以更进一步：我们可以根据是否支持某些方法来定义函数。这意味着我们只需要在函数首次被调用时检查支持情况：

```
function ride(){
  if (window.unicorn) {
    ride = function(){
    // some code that uses the brand new and sparkly unicorn methods
    return 'Riding on a unicorn is the best!';
    }
  } else {
    ride = function(){
    // some code that uses the older pony methods
    return 'Riding on a pony is still pretty good';
    }
  }
  return ride();
}
```

在检查 `window.unicorn` 对象是否存在（通过检查它是否为真值）后，我们根据结果重写了 `ride()` 函数。在函数末尾，我们再次调用它，以便现在调用重写后的函数并返回相关值。需要注意的是，函数第一次会被调用两次，尽管每次后续调用都会变得更高效。让我们来看看它是如何工作的：

```
ride(); // the function rewrites itself, then calls itself
<< 'Riding on a pony is still pretty good'
```

函数被调用后，会根据浏览器的功能进行重写。我们可以通过在不调用函数的情况下检查它来验证这一点：

```
ride
<< function ride() {
return 'Riding on a pony is still pretty good';
}
```

这是一种有用的模式，可在函数首次被调用时对其进行初始化，以针对所使用的浏览器进行优化。

## 递归函数

递归函数是指在满足某个条件之前会调用自身的函数。在涉及迭代过程时，它是一个有用的工具。一个常见的例子是计算数字阶乘¹的函数：

```
function factorial(n) {
if (n === 0) {
return 1;
} else {
return n * factorial(n - 1);
}
}
```

如果将 0 作为参数提供，该函数将返回 1（0 的阶乘是 1），否则它将把参数乘以用参数减 1 调用自身的结果。函数将继续调用自身，直到参数为 0 并返回 1。这将导致 1、2、3 以及直到原始参数的所有数字相乘。

数学世界中的另一个例子是 Collatz 猜想²。这是一个简单易述但至今尚未解决的问题。它涉及取任何正整数并遵循以下规则：

- 如果数字是偶数，将其除以二
- 如果数字是奇数，将其乘以三并加一

例如，如果我们从数字 18 开始，将得到以下序列：

18, 9, 28, 14, 7, 22, 11, 34, 17, 52, 26, 13, 40, 20, 10, 5, 16, 8, 4, 2, 1, 4, 2, 1, ...

如你所见，序列在末尾陷入循环，循环经过“4,2,1”。Collatz 猜想指出，每个正整数都将创建一个以此循环结束的序列。这已针对高达 5 x 2^60 的所有数字进行了验证，但没有证明它对于高于此的所有整数都会继续成立。为了测试该猜想，我们可以编写一个使用递归的函数，不断调用自身直到达到值 1（因为我们希望我们的函数避免在末尾陷入递归循环！）：

```
function collatz(n, sequence=[n]) {
if (n === 1) {
return `Sequence took ${sequence.length} steps. It was ${sequence}`;
}

if (n%2 === 0) {
n = n/2;
} else {
n = 3*n + 1;
}

return collatz(n, [...sequence,n]);
}
```

此函数接受一个数字作为参数，以及另一个名为 sequence 的参数，其默认值为包含第一个参数的数组。第二个参数仅在函数递归调用自身时使用。

函数首先测试 n 是否等于 1。如果是，函数将返回一条消息，说明用了多少步。如果尚未达到 1，它会检查 n 的值是偶数（在这种情况下将其除以 2）还是奇数（在这种情况下将其乘以 3 然后加 1）。然后函数调用自身，并提供



作为参数的 n 的新值和新序列。新序列通过将旧序列和 n 的值放入一个新数组中，并对旧序列应用展开运算符来构建。

让我们看看数字 18 会发生什么：

```
collatz(18);
<< 'Sequence took 21 steps. It was
~> 18,9,28,14,7,22,11,34,17,52,26,13,40,20,10,5,16,8,4,2,1'
```

如你所见，它用了 21 步，但最终以 1 结束。

试着使用这个函数，看看你能否找到一个大于 5 x 2^nth 且不以 1 结尾的值——如果你做到了，你就会出名！

## 回调

我们在第 4 章中介绍了回调。你会记得，它们是作为参数传递给其他函数，然后在被传递到的函数内部被调用的函数。

## 事件驱动的异步编程

回调可用于促进事件驱动的异步编程。JavaScript 是一个单线程环境，这意味着同一时间只会处理一段代码。这看起来可能是一种限制，但可以使用非阻塞技术来确保程序继续运行。与其等待事件发生，不如创建一个在事件发生时被调用的回调。这意味着代码可以按无序方式运行，或者异步运行。事件可以是 DOM 事件，例如我们在第 7 章中查看的 click 和 keyPress，但也可以是文件下载完成、数据库返回的数据或复杂操作的结果等事件。通过使用回调，我们确保等待这些任务完成不会阻塞程序其他部分的执行。任务完成后，回调将在返回到程序其余部分之前被调用。

下面是一个名为 `wait()` 的函数示例，它接受一个回调。为了模拟需要一段时间才能完成的操作，我们可以使用 `setTimeout()` 函数在给定秒数后调用回调：

```
function wait(message, callback, seconds){
setTimeout(callback,seconds * 1000);
console.log(message);
}
```

现在让我们创建一个要使用的回调函数：

```
function selfDestruct(){
console.log('BOOOOM!');
}
```

如果我们调用 `wait()` 函数然后向控制台记录一条消息，我们可以看到 JavaScript 是如何异步工作的：

```
wait('This tape will self-destruct in five seconds ... ',
⇒ selfDestruct, 5);
console.log('Hmmm, should I accept this mission or not ...
⇒ ?');
<< 'This tape will self-destruct in five seconds ... '
<< 'Hmmm, should I accept this mission or not ... ?'
<< 'BOOOOM!'
```

当调用 `wait()` 函数时，其中的任何代码都会运行，因此会显示消息“This tape will self-destruct in five seconds ... ”。`setTimeout()` 函数是异步的，这意味着作为参数提供的回调会被放在栈顶，一旦程序的其余部分运行完毕，该栈就会被清除。这意味着控制权被交还给程序，程序的下一行代码会运行，显示消息“Hmmm, should I accept this mission or not ... ?”。然后，五秒后，从栈中取出回调并调用它。这表明 `setTimeout()` 函数没有阻塞程序的其余部分运行。这被称为 JavaScript 事件循环。

不过，请记住，JavaScript 仍然是单线程的，因此同一时间只能发生一个任务。如果一个事件只需要很短的时间才能发生，它仍然必须等到程序的其他部分执行完毕后才会调用回调。例如，让我们看看如果将等待时间设置为零秒会发生什么：

```
wait('This tape will self-destruct immediately ... ', 
↳ selfDestruct, 0);
console.log("Hmmm, should I accept this mission or not ...
↳ ?");
<< 'This tape will self-destruct immediately ... '
<< "Hmmm, should I accept this mission or not ... ?"
<< 'BOOOOM!'
```

请注意，尽管等待时间设置为零秒，wait() 函数中的回调仍然最后被调用。我们原本期望回调能立即被调用，但回调总是必须等待当前执行栈完成后才会被调用。在这种情况下，当前执行栈是函数的其余部分以及控制台中已输入的代码。这些代码执行完毕后，回调会在将控制权交还给主程序之前被调用。

## 回调地狱

JavaScript 中异步编程使用量的增加意味着越来越多的回调被使用。这可能会导致混乱且令人困惑的“意大利面条代码”。这是指在同一个函数中使用多个回调，导致大量难以理解的嵌套块。

回调地狱是用来指代这团乱麻代码的术语。为了说明这一点，假设我们编写了一个需要完成以下任务的游戏：

- 用户登录并返回用户对象
- 然后使用用户 ID 从服务器获取玩家信息
- 然后根据玩家信息加载游戏

所有这些操作都是异步的，因此可以编写为使用回调的函数，每个任务完成后调用回调。

代码可能如下面的片段所示：

```
login(userName, function(error, user) {
    if(error) {
        throw error;
    } else {
        getPlayerInfo(user.id, function(error,info){
            if(error){
                throw error;
            } else {
                loadGame(info, function(error,game) {
                    if(error){
                        throw error;
                    } else {
                        // code to run game
                    }
                });
            }
        });
    }
});
```

你可能已经注意到，上面的示例中并没有多少实际代码。该示例仅显示从一个函数到另一个函数的流程，但由于大量嵌套的 if-else 语句，它仍然显得极其复杂。实际上，为了实现 login()、getPlayerInfo() 和 loadGame() 函数的实际功能，会有更多代码。

### 错误优先回调

上面的代码示例使用了由 Node.js 推广的错误优先回调风格。在这种编程模式中，回调有两个参数。第一个是错误参数，如果在完成操作时出错，则提供一个错误对象。第二个参数是操作返回的任何数据，可以在回调体中使用。

### Promise

一个 **Promise** 表示异步操作的未来结果。Promise 并没有做回调无法实现的事情，但它们有助于简化过程，并避免使用多个回调可能导致的晦涩代码。

### Promise 生命周期

创建 Promise 时，它会调用一个异步操作，并被认为处于 _挂起_ 状态。在操作进行期间，它保持在此状态。在这个阶段，Promise 被认为是 _未解决_。一旦操作完成，Promise 被认为已 _已解决_。已 settled 的 Promise 可能会产生两种不同的结果：

- 已解决 — 异步操作已成功完成。
- 已拒绝 — 异步操作未按预期工作、未成功完成或导致错误。

这两种结果都会返回任何相关数据，你可以根据 Promise 的结果采取适当的操作。

### 超级 Promise

想象一下，如果一个可疑的角色给你一颗红色药丸，并承诺如果你服用它，你就会成为超级英雄。作为一个爱冒险的人，你吞下药丸并等待看看会发生什么。你目前处于 Promise 的 pending 阶段，等待看看结果会是什么。

突然，你发现自己拥有子弹时间般的躲避子弹的能力！Promise 已经 resolved，现在你需要去使用你新获得的能力。

但如果什么都没发生，你会拒绝这个 Promise，并警告人们有个陌生人在四处分发红色药丸并编造荒诞的故事。

这个场景为 Promise 的各个阶段增添了漫画书般的色彩。在等待操作结果（服用药丸）时，存在 pending 阶段。然后，一旦 Promise 已 settled，你就会以适当的方式处理结果——如果 Promise 已 resolved，则使用你的超能力；如果没有成功，则处理任何问题。

《汉堡派对的 Promise³》是 Mariko Kosaka 的一篇精彩文章，它通过将 Promise 与点汉堡进行比较来解释 Promise 的概念！

### 创建 Promise

使用构造函数创建 Promise。它接受一个名为执行器的函数作为参数。执行器初始化 Promise 并启动异步操作。它还接受两个函数作为参数：如果操作成功，则调用 resolve() 函数；如果操作失败，则调用 reject() 函数。Promise 的一般布局如下面的代码所示：

```
const promise = new Promise((resolve, reject) => {
  // initialization code goes here
  if (success) {
    resolve(value);
  } else {
    reject(error);
  }
});
```





## 一个骰子示例

让我们看一个使用第5章创建的dice对象的promise示例：

```javascript
const dice = {
    sides: 6,
    roll() {
    return Math.floor(this.sides * Math.random()) + 1;
    }
}
```

现在让我们创建一个promise，它使用dice.roll()方法作为异步操作，并将掷出1视为失败，任何其他数字视为成功：

```javascript
const promise = new Promise((resolve, reject) => {
    const n = dice.roll();
    setTimeout(() => {
    (n > 1) ? resolve(n) : reject(n);
    }, n * 1000);
});
```

这会创建一个名为promise的变量，保存对promise的引用。promise调用roll()方法并将返回值存储在名为n的变量中。接下来，我们使用if-else块来指定成功（掷出大于1的任何数字）和失败（掷出1）的条件。我们在第9章中遇到的setTimeout()方法用于根据掷出的数字添加短暂延迟。这是为了模拟异步操作完成所需的时间。

请注意，resolve()和reject()函数都返回n变量的值。这在处理promise完成后的结果时很有用。

## 处理已完成的 Promise

一旦promise已完成，就可以使用`then()`方法来处理结果。该方法接受两个参数。第一个是_完成函数_，在promise被resolve时调用。从`resolve()`函数返回的任何数据都会传递给这个函数。第二个参数是拒绝函数，如果promise被reject则调用。与完成函数类似，拒绝函数接收从`reject()`函数返回的任何数据。

在我们的骰子示例中，两个函数都将接收掷出的数字的值。让我们看看如何处理它：

```javascript
promise.then(
  result => console.log(`Yes! I rolled a ${result}`),
  result => console.log(`Drat! ... I rolled a ${result}`)
);
```

第一个参数只是一个函数，它向控制台记录一条庆祝消息，说明掷出的数字（这作为变量`result`传递给`then()`方法）。第二个参数记录一条恼怒的消息，并再次说明掷出的数字。

或者，可以使用`catch()`方法来指定操作失败时该做什么：

```javascript
promise.catch(result => console.log(`Drat! ... I rolled a ${result}`));
```

`then()`和`catch()`方法可以链式调用，以形成对如何处理promise结果的简洁描述：

```javascript
promise.then(result => console.log(`I rolled a ${result}`))
  .catch(result => console.log(`Drat! ... I rolled a ${result}`));
```

要尝试这段代码，请将以下代码粘贴到浏览器控制台中，或在启用ES6/Babel的JS Bin中使用⁴：

```javascript
const dice = {
    sides: 6,
    roll() {
    return Math.floor(this.sides * Math.random()) + 1;
    }
};

console.log('Before the roll');

const roll = new Promise((resolve, reject) => {
    const n = dice.roll();
    if (n > 1) {
    setTimeout(() => resolve(n), n * 200);
    } else {
    setTimeout(() => reject(n), n * 200);
    }
});

roll.then(result => console.log(`I rolled a ${result}`))
  .catch(result => console.log(`Drat! ... I rolled a ${result}`));

console.log('After the roll');
```

当你按下“Run”按钮时，应该在控制台中看到以下输出：

```
before promise
promise pending...
after promise
```

然后应该会有一个暂停，在promise被resolve之后，跟随结果消息：

```
Drat! ... I rolled a 1
```

控制台中的消息也让我们了解JavaScript的异步特性。请注意，最后一条消息“after promise”显示在已完成promise的结果_之前_。这表明语言将在promise被resolve时继续处理其余代码，然后再回来处理promise的结果。

## 链式调用多个 Promises

当需要一个接一个地执行多个异步任务时，Promises的优势就体现出来了。如果每个执行异步操作的函数都返回一个promise，我们可以将then()方法链式调用在一起，形成易于阅读的顺序代码。每个promise只有在前一个promise完成后才会开始。

例如，之前产生回调地狱的玩家登录游戏的操作，可以使用promise以更优雅的方式编写：

```javascript
login(userName)
  .then(user => getPlayerInfo(user.id))
  .then(info => loadGame(info))
  .catch(error => { throw error; });
```

语言的一些新增功能返回promise，你将在本书后面看到更多使用示例。

## 异步函数

异步函数被添加到ES2017规范中。这些函数由async关键字修饰，允许你像编写同步代码一样编写异步代码。这是通过在异步函数前使用await运算符实现的。这将函数的返回值包装在一个promise中，然后可以将其赋值给变量。在promise被resolve之前，不会执行下一行代码。

下面的示例展示了如何将loadGame()函数编写为异步函数：

```javascript
async function loadGame(userName) {
    try {
        const user = await login(userName);
        const info = await getPlayerInfo(user.id);
        // load the game using the returned info
    }
    catch (error) {
        throw error;
    }
}
```

在示例中，loadGame函数由async关键字修饰，意味着该函数将以异步方式运行。然后我们将过程的每个步骤包装在try块中，以便捕获任何错误。在这个块内，我们可以按预期处理的顺序编写每个步骤，因此我们首先将变量user赋值为login()函数的返回值。await运算符将确保在login()函数返回用户对象之前，不会执行下一行代码。getPlayerInfo()函数也由await运算符修饰。一旦该函数返回结果，它将被赋值给变量info，然后可以用来加载实际游戏。catch块用于处理可能发生的任何错误。

## 泛化函数

回调可用于构建更泛化的函数。与其编写大量特定函数，不如编写一个接受回调的函数。例如，让我们创建一个函数，它返回两个作为参数提供的值a和b之间的随机整数，或者如果只提供1个参数，它将返回1和所提供参数之间的随机整数：

```javascript
function random(a, b = 1) {
    // if only 1 argument is provided, we need to swap the
    // values of a and b
    if (b === 1) {
    [a, b] = [b, a];
    }
    return Math.floor((b - a + 1) * Math.random()) + a;
}

random(6);
// << 4

random(10, 20);
// << 13
```

这是一个抽象的示例，因为它将所有逻辑整洁地封装在函数内部。

我们可以重构这个函数，通过添加回调参数使其更通用，以便在返回随机数之前对其进行计算：

```javascript
function random(a, b, callback) {
    if (b === undefined) b = a, a = 1; // if only one argument
    // is supplied, assume the lower limit is 1
    const result = Math.floor((b - a + 1) * Math.random()) + a;
    if (callback) {
    result = callback(result);
    }
    return result;
}
```

现在我们有了一个函数，可以使用回调添加更多灵活性。

例如，我们可以使用本章前面的square()函数来生成1到100之间的随机平方数：

```javascript
function square(n) {
    return n * n;
}
random(1, 10, square);
// << 49
```

或者生成2到10之间的随机偶数：

```javascript
random(1, 5, (n) => 2 * n);
// << 8
```

请注意，在最后一个示例中，回调是一个匿名函数，它作为random()函数的参数之一内联定义。

## 返回函数的函数

我们刚刚看到，函数可以接受另一个函数作为参数（回调），但它们也可以返回一个函数。

下面的示例展示了一个名为returnHello()的函数，它返回一条“Hello World”消息：

```javascript
function returnHello() {
    console.log('returnHello() called');
    return function() {
    console.log('Hello World!');
    }
}
```





当调用 `returnHello()` 函数时，它会向控制台记录一条消息，然后返回另一个函数：

```
returnHello()
<< returnHello() called
```

要使用返回的函数，我们需要将其赋值给一个变量：

```
const hello = returnHello();
<< returnHello() called
```

现在我们可以通过在分配给它的变量后放置括号来调用“Hello World”函数：

```
hello()
<< Hello World!
```

这可能看起来有点没意义，但让我们现在进一步使用这种技术来创建一个通用的“greeter”函数，它将特定的问候语作为参数，然后返回一个更具体的问候函数：

```
function greeter(greeting = 'Hello') {
return function() {
console.log(greeting);
}
}

const englishGreeter = greeter();
englishGreeter();
<< Hello

const frenchGreeter = greeter('Bonjour');
frenchGreeter();
<< Bonjour
```

```
const germanGreeter = greeter('Guten Tag');
germanGreeter();
<< Guten Tag
```

## 闭包

闭包是 JavaScript 最强大的特性之一，但起初可能难以理解。

## 函数作用域

回到第 2 章，我们看到，如果使用 const 或 let 关键字，变量的值仅在创建它的块内可用。如果使用 var 关键字，这也适用于函数体。

在以下示例中，有两个变量：outside，它在整个程序中都可用；inside，它仅在函数内可用：

```
const outside = 'In the global scope';
function fn() {
  const inside = 'In the function scope';
}

outside
<< 'In the global scope'

inside
<< ReferenceError: inside is not defined
```

看起来我们无法在函数作用域之外访问变量 inside。

这是因为变量 `inside` 仅在函数活动时保持“活跃”。一旦函数被调用，其作用域内的任何变量引用都会被删除。

然而，事实证明，我们可以访问创建它的函数之外的变量，并在函数被调用后访问。

闭包是对在另一个函数作用域内创建的变量的引用，但随后被保持活跃并在程序的其他部分使用。

创建闭包的关键原则之一是，在另一个函数内声明的“内部”函数，可以完全访问其声明所在函数（即“外部”函数）作用域内声明的所有变量。以下示例可以说明这一点：

```javascript
function outer() {
  const outside = 'Outside!';
  function inner() {
    const inside = 'Inside!';
    console.log(inside);
    console.log(outside);
  }
}
console.log(outside);
inner();
}
```

outer() 函数只能访问其作用域内声明的变量 outside。然而，inner() 函数可以访问其作用域内声明的变量 inside，还可以访问在其作用域之外声明但从 outer() 函数内部访问的变量 outside。

当我们调用 outer() 函数时可以看到这一点：

```
outer()
<< Outside!
Inside!
```

```
Outside!
```

这意味着，每当在另一个函数内定义函数时，内部函数将可以访问外部函数作用域内声明的任何变量。

## 返回函数

如上面示例所示，在另一个函数内声明的函数可以访问外部函数作用域内声明的任何变量。

当内部函数由外部函数返回时，就会形成闭包，从而保持对封闭函数内声明的任何变量的访问。

```
function outer() {
const outside = 'Outside!';
function inner() {
const inside = 'Inside!';
console.log(outside);
console.log(inside);
}
return inner;
}
```

现在我们可以将变量赋值为 outer() 函数的返回值：

```
const closure = outer();
```

变量 closure 现在指向由 outer() 函数返回的 inner() 函数。

这之所以是闭包，是因为它现在可以访问 outer() 和 inner() 函数内创建的变量，如我们调用它时所见：

```
closure();
<< Outside!
Inside!
```

这一点很重要，因为变量 outside 应该仅在 outer() 函数运行时存在。然而，即使 outer() 已被调用，闭包仍保持对该变量的访问。

闭包不仅可以访问变量的值，还可以在最初声明它的函数被调用很久之后更改变量的值。

## 实际示例

当一个函数返回另一个函数，而该函数保持对原始函数作用域内创建的任何变量的访问时，就会形成闭包。在以下示例中，两个变量 a 和 b 在 closure() 函数的作用域内创建。随后返回一个匿名箭头函数，即使在 closure() 函数被调用后，它仍保持对变量 a 和 b 的访问：

```
function closure() {
const a = 1.8;
const b = 32;
return c => c * a + b;
}
```

现在我们可以通过调用 closure() 函数并将返回值赋给名为 toFahrenheit 的变量来创建一个新函数：

```
const toFahrenheit = closure();
```

然后可以使用自己的参数调用这个新函数，但原始函数中 a 和 b 的值仍然保持“活跃”：

```
toFahrenheit(30);
<< 86
```

## 计数器示例

闭包不仅可以访问父函数作用域内声明的变量，还可以更改这些变量的值。这使我们能够做诸如创建 counter() 函数之类的事情，如下面的示例所示：

```
function counter(start){
let i = start;
return function() {
return i++;
}
}
```

该函数使用变量 i 开始计数。然后返回一个使用闭包的函数，该闭包捕获并保持对 i 值的访问。该函数还能更改 i 的值，因此每次调用时都会将 i 递增 1。原始函数中定义的变量 i 的引用通过闭包在新函数中保持。

我们可以通过将 counter() 函数的返回值赋给一个变量来创建一个计数器：

```
const count = counter(1);
```

变量 count 现在指向一个函数，该函数可以完全访问在 counter() 函数作用域内创建的变量 i。每次调用 count() 函数时，它都会返回 i 的值，然后将其递增 1：

```
count();
<< 1
```

```
count();
<< 2
```

## 生成器

ES6 引入了对生成器的支持。这些是用于生成维护值状态的迭代器的特殊函数。

要定义生成器函数，在函数声明后放置星号符号（*），如下所示：

```
function* exampleGenerator() {
 // code for the generator goes here
}
```

调用生成器函数实际上不会运行函数中的任何代码；它返回一个 Generator 对象，可用于创建实现 next() 方法的迭代器，每次调用 next() 方法时都会返回一个值。

例如，我们可以使用以下代码创建一个生成器来生成斐波那契风格的数字序列（一个以两个数字开始，下一个数字由前两个数字相加得到的序列）：

```
function* fibonacci(a,b) {
 let [ prev,current ] = [ a,b ];
 while(true) {
 [prev, current] = [current, prev + current];
 yield current;
 }
}
```

代码首先初始化序列的前两个值，这些值作为参数提供给函数。然后使用一个 while 循环，由于其条件为 true（显然始终为真），该循环将无限期继续。每次调用迭代器的 next() 方法时，循环内的代码都会运行，下一个值通过将前两个值相加来计算。

生成器函数使用特殊的 yield 关键字来返回值。yield 和 return 关键字的区别在于，使用 yield 时，返回值的状态会在下次调用 yield 时被记住。因此，斐波那契序列中的当前值将被存储以供以后使用。循环在每个 yield 语句后暂停执行，直到再次调用 next() 方法。

要基于此函数创建生成器对象，我们只需将变量赋值为该函数，并为其提供两个起始数字作为参数：

```
const sequence = fibonacci(1,1);
```

生成器对象现在存储在 sequence 变量中。它继承一个名为 next() 的方法，然后用于获取 yield 命令生成的下一个值：

```
sequence.next();
<< 2

sequence.next();
<< 3

sequence.next();
<< 5
```

也可以遍历生成器以多次调用它：

```
for (n of sequence) {
    // stop the sequence after it reaches 100
    if (n > 10) break;
    console.log(n);
}
```



}
<< 8
<< 13
<< 21
<< 34
<< 55
<< 89

请注意，该序列是从使用 next() 方法生成的最后一个值继续的。这是因为生成器在程序生命周期内会保持其状态。

## 函数式编程

函数式编程近年来势头强劲，拥有众多拥趸。纯函数式语言（如 Clojure、Scala 和 Erlang）的流行，激发了对函数式编程技术的持续兴趣。由于函数是一等对象，JavaScript 一直支持函数式编程风格。将函数作为参数传递、从其他函数中返回函数，以及使用匿名函数和闭包，这些都是 JavaScript 擅长的函数式编程基本要素。

函数式编程是一种编程范式。其他编程范式的示例包括面向对象编程和过程式编程。JavaScript 是一种多范式语言，这意味着它可以用多种范式（有时甚至是混合范式）进行编程。这种灵活性是该语言的一个吸引人的特性，但也使得采用特定的编码风格变得更加困难，因为语言并未强制执行这些原则。像 Haskell 这样纯粹的函数式语言，对遵循函数式编程原则要严格得多。

## 纯函数

函数式编程的一个关键方面是使用纯函数。纯函数是遵循以下规则的函数：

- 1) 纯函数的返回值应仅取决于作为参数提供的值。它不依赖于程序中其他位置的值。
- 2) 没有副作用。纯函数不会更改程序中其他位置的任何值或数据。它只进行非破坏性数据转换并返回新值，而不是更改任何底层数据。
- 3) 引用透明性。给定相同的参数，纯函数将始终返回相同的结果。

为了遵循这些规则，任何纯函数都必须具备：

- 至少一个参数；否则返回值必须依赖于函数参数以外的内容，违反第一条规则
- 一个返回值；否则该函数就没有意义（除非它更改了程序中的其他内容——在这种情况下，它违反了“没有副作用”规则）。

纯函数有助于使函数式编程代码比其他编程风格更简洁、更可预测。引用透明性使纯函数易于测试，因为可以依赖它们在提供相同参数时返回相同的值。另一个好处是，任何返回值都可以缓存，因为它们始终相同（参见上文关于记忆化（Memoization）的部分）。没有任何副作用往往会减少代码中可能潜入的错误数量，因为没有意外的依赖项，它们仅依赖于作为参数提供的值。

以下示例展示了一个纯函数，它将作为参数提供的字符串反向输出：

```
function reverse(string) {
return string.split('').reverse().join('');
}
```

该函数不会更改参数的实际值，它只是返回另一个字符串，该字符串恰好是参数的反向形式：

```
const message = 'Hello JavaScript';
reverse(message);
<< 'tpircSavaJ olleH'

message // hasn't changed
<< 'Hello JavaScript'
```

这是非破坏性数据转换的一个示例，因为变量 message 中存储的值在作为参数传递给函数后保持不变。

需要注意的是，使用 const 声明变量有助于避免破坏性数据转换。这是因为使用 const 赋予原始值的任何变量都不能更改（尽管使用 const 赋予非原始对象的变量仍然可以被修改，因此这不是一个完整的解决方案）。

让我们来看看如何不编写纯函数。下一个示例展示了一个不纯函数，它返回两个值相加的结果：

```
let number = 42;
let result = 0;

function impureAdd(x) {
  result = number + x;
}

impureAdd(10);
result;
<< 52
```

函数 impureAdd() 是一个不纯函数，因为它违反了上述规则。它需要在函数外部定义的值 number，它具有更改 result 值的副作用，并且如果变量 number 的值不同，它将返回不同的值。

以下是一个实现相同结果的纯函数示例：

```javascript
const number = 42;

function pureAdd(x, y) {
return x + y;
}

result = pureAdd(number, 10);
<< 52
```

该函数需要它相加的两个参数，因此变量 number 必须作为参数传递给它。该函数没有副作用，它只是返回两个数字相加的结果。然后将此返回值赋给变量 result，而不是由函数更新变量的值。给定相同的输入，此函数也将始终返回相同的值。

函数式编程使用纯函数作为程序的构建块。函数执行一系列操作，而不更改任何数据的状态。每个函数形成一个抽象，该抽象应执行单一任务，同时将其实现细节封装在函数体内。这意味着程序成为基于纯函数返回值的一系列表达式。重点在于使用**函数组合**将纯函数组合在一起以完成更复杂的任务。

通过仅执行单一任务，纯函数更加灵活，因为它们可以用作许多不同情况的构建块，而不是与某个特定操作紧密耦合。它们还有助于使代码更模块化，因为每个函数都可以在不干扰其他函数的情况下进行改进或替换。这使得用另一个函数替换一个函数变得容易，以改进行为、稍作修改，甚至完全更改它。

例如，我们可以使用在 [第 4 章] 中创建的 square() 函数：

```javascript
function square(x){
return x*x;
}
```

然后可以使用此函数创建一个 hypotenuse() 函数，该函数返回直角三角形斜边的长度。⁵ 给定其他两边的长度作为参数：

```javascript
function hypotenuse(a,b) {
return Math.sqrt(square(a) + square(b));
}

hypotenuse(3,4);
<< 5
```

hypotenuse() 函数使用 square() 函数对数字进行平方，而不是将 a*a 和 b*b 硬编码到函数中。这意味着，如果我们找到一种更优的平方数字的方法，我们只需改进 square() 函数的实现。或者，如果我们找到一种不依赖于对数字进行平方的计算斜边的替代方法（无论这有多不可能！），我们可以简单地用另一个函数替换 square() 函数。

为了进一步说明这一点，我们可以创建另一个名为 sum() 的函数，它接受一个数组作为参数，以及一个回调函数。回调函数使用 map() 方法转换数组中每个项的值。然后使用 reduce() 方法查找数组中所有项的总和：

5. 斜边是直角三角形中最长的边。其长度可以使用公式 a² + b² = c² 来求得，该公式通常称为勾股定理。

```
function sum(array, callback) {
if(callback) {
array = array.map(callback);
}
return array.reduce((a,b) => a + b );
}
```

回调函数使该函数更加灵活，因为它允许在求和之前对数组中的所有数字进行转换。这意味着它可以用于查找数字数组的总和：

```
sum([1,2,3]); // returns 1 + 2 + 3
<< 6
```

或者，我们可以在数字平方后求和，方法是将 square() 函数作为回调添加：

```
sum([1,2,3], square); // returns 1^2 + 2^2 + 3^2
<< 14
```

sum() 函数还可以用于创建一个 mean() 函数，该函数计算数字数组的平均值：

```
function mean(array) {
return sum(array)/array.length;
}
mean([1,2,3]);
<< 2
```





我们现在可以使用 sum()、square() 和 mean() 函数作为构建块，来构建一个 variance() 函数，用于计算一组数字的方差：

```
function variance(array) {
    return sum(array,square)/array.length - square(mean(array))
}

variance([1,2,3])
<< 0.6666666666666666
```

通过将每个功能片段分离为独立的函数，我们能够组合出更复杂的函数。这些函数也可用于创建需要均值、求和或方差的更多函数。

## 高阶函数

高阶函数是指接受另一个函数作为参数、或返回另一个函数作为结果、或两者兼具的函数。

闭包在高阶函数中被广泛使用，因为它们允许我们创建一个通用函数，该函数可以根据其参数返回更具体的函数。这是通过在函数的参数周围创建一个闭包来实现的，该闭包使参数在返回的函数中保持“活跃”。例如，考虑以下 multiplier() 函数：

```
function multiplier(x){
    return function(y){
        return x*y;
    }
}
```

multiplier() 函数返回另一个函数，该函数将参数 x 困在闭包中。然后，返回的函数可以使用它。

我们现在可以使用这个通用的 multiplier() 函数来创建更具体的函数，如下例所示：

```
doubler = multiplier(2);
```

这将创建一个名为 doubler() 的新函数，它将一个参数乘以传递给 multiplier() 函数的参数（在此例中为 2）。最终结果是一个 doubler() 函数，它将其参数乘以 2：

```
doubler(10);
<< 20
```

multiplier() 函数是高阶函数的一个示例。这意味着我们可以使用不同的参数来构建其他更具体的函数。例如，参数 3 可用于创建一个 tripler() 函数，它将其参数乘以 3：

```
tripler = multiplier(3);
tripler(10);
<< 30
```

这是函数式编程的核心原则之一：它允许使用通用高阶函数根据特定参数返回更具体的函数。

这里有另一个示例，我们创建一个高阶 power() 函数。它返回第二个函数，用于计算给定参数的幂。为了进行此计算，第二个函数使用闭包来保持对传递给 power() 函数的初始参数的引用：

```
function power(x) {
return function(power) {
return Math.pow(x,power);
}
}
```

现在我们可以创建一些更具体的函数，使用这个高阶通用函数来构建它们。例如，我们可以实现一个 twoExp() 函数，它返回 2 的幂，如下所示：

```
twoExp = power(2);
<< function (power) {
return Math.pow(x,power);
}
twoExp(5);
<< 32
```

我们还可以创建另一个名为 tenExp() 的函数，它返回 10 的幂：

```
tenExp = power(10);
<< function (power) {
return Math.pow(x,power);
}
tenExp(6);
<< 1000000
```

当高阶函数返回另一个函数时，我们可以使用一个巧妙的技巧来创建匿名返回函数，并立即使用双括号用一个值调用它。以下示例将计算 3 的 5 次幂：

```
power(3)(5);
<< 243
```

之所以有效，是因为 power(3) 返回一个函数，我们立即通过在末尾添加括号将参数 5 传递给它。

## 柯里化

**柯里化**是一个涉及函数部分应用的过程。它以逻辑学家 Haskell Curry⁷ 命名——不是那种辛辣食物——就像编程语言 Haskell 那样。他对 Moses Schönfinkel 一篇论文的工作促成了这种编程技术的发展。

当并非所有参数都已提供给函数时，该函数被称为已柯里化，因此它返回另一个函数，该函数保留已提供的参数，并期望原始函数调用时省略的其余参数。只有在所有预期参数最终都已提供后，才会返回最终结果。

柯里化依赖于能够返回部分应用函数的高阶函数。所有已柯里化的函数都是高阶函数，因为它们返回一个函数，但并非所有高阶函数都是已柯里化的。

上面的 power() 函数是一个可柯里化的高阶函数示例，因为它期望两个参数，但如果只提供一个参数，它将返回另一个已柯里化的函数。

柯里化允许你将单个函数转换为一系列函数。如果你发现自己经常用相同的参数调用函数，这很有用。例如，以下 multiplier() 函数是一个通用函数，返回作为参数提供的两个数字的乘积：

```
function multiplier(x,y) {
    return x * y;
}
```

此函数的基本用法可以是使用 0.22 和 400 作为参数，计算 400 英镑销售额的 22% 税率：

```
const tax = multiplier(0.22,400);
<< 88
```

我们可以通过在开头添加一些代码来使此函数更有用，这些代码允许它被柯里化，以便在只提供一个参数时返回另一个函数：

```
function multiplier(x,y) {
 if (y === undefined) {
 return function(z) {
 return x * z;
 }
 } else {
 return x * y;
 }
}
```

现在，如果你发现自己经常使用相同的 22% 税率计算税款，你可以通过仅提供 0.22 作为参数来创建一个新的已柯里化函数：

```
calcTax = multiplier(0.22);
<< function (z){
 return x * z;
 }
```

然后可以使用这个新函数来计算税款，而不需要将 0.22 作为参数：

```
calcTax(400);
<< 88
```

通过对更通用的 multiplier() 函数进行柯里化，我们创建了一个新的、更具体的函数 calcTax()，它更易于使用。

## 通用柯里化函数

在上一个示例中，我们对 multiplier() 函数进行了硬编码，以便它可以被柯里化。可以使用 curry() 函数来处理任何函数并允许其部分应用。curry 函数如下：

```
function curry(func, ...oldArgs) {
return function(...newArgs) {
const allArgs = [...oldArgs, ...newArgs];
return func(...allArgs);
}
}
```

此函数接受一个函数作为其第一个参数，该函数存储为 func。剩余运算符用于将所有其他参数收集为 ...oldArgs。这些是第一个参数（即函数）的参数。然后它返回一个函数，该函数接受一些存储在变量 ...newArgs 中的新参数。然后使用展开运算符将这些参数与 ...oldArgs 合并在一起。此函数的返回值是通过调用原始函数获得的，该函数通过对 func 的闭包访问，并传递合并后的参数 ...allArgs。

现在让我们创建一个通用的 divider() 函数，它返回其两个参数相除的结果：

```
const divider = (x,y) => x/y;
```

如果我们测试一下，可以看到它确实返回其两个参数的商：

```
divider(10,5);
<< 2
```

我们现在可以使用 curry() 函数来创建一个更具体的函数，用于查找数字的倒数：

```
const reciprocal = curry(divider,1);
```

这将创建一个名为 reciprocal() 的新函数，它基本上是 divider() 函数，第一个参数设置为 1。如果我们测试一下，可以看到它确实找到了所提供参数的倒数：

```
reciprocal(2);
<< 0.5
```

此示例展示了柯里化如何使用通用函数作为构建块来创建更具体的函数。

## 实践函数式编程

函数式编程的拥护者对其益处往往颇为偏执。但即使只采纳其一些原则，例如尽可能保持函数纯净，并将状态更改降至最低，也有助于提高你的编程水平。

关于函数式编程还有很多可以学习的内容。通过查看 SitePoint^10 上发布的众多文章，了解更多信息。




## Quiz Ninja 项目

我们的测验进展得不错，但总是按相同顺序回答问题有点乏味。让我们使用本章创建的 `random()` 函数来打乱一下顺序。我们可以用它让问题随机出现，而不是按照它们在数组中出现的顺序来提问。我们将通过打乱我们从中选择问题的问题数组来实现这一点。因为 `pop()` 方法始终删除数组中的最后一个元素，这意味着所选问题将始终是随机选出的。

我们的第一项任务是在 main.js 顶部附近添加 `random()` 函数：

```javascript
function random(a, b = 1) {
// if only 1 argument is provided, we need to swap the
// values of a and b
if (b == 1) {
    [a, b] = [b, a];
}
return Math.floor((b - a + 1) * Math.random()) + a;
}
```

现在我们需要创建一个 `shuffle()` 函数。它将接受一个数组并更改每个元素的位置。在 `random()` 函数下方添加以下函数声明：

```javascript
function shuffle(array) {
for (let i = array.length; i; i--) {
    let j = random(i) - 1;
    [array[i - 1], array[j]] = [array[j], array[i - 1]];
}
}
```

该函数使用 for 循环，从后往前遍历数组，为每个元素选择一个随机元素进行交换。这确保了数组被完全打乱。

现在我们有了这些函数，可以用它们来随机选择一个问题。我们只需要更新 game.ask() 方法，添加一行代码，在使用 `pop()` 方法选择问题之前，先在 game.questions 数组上调用 `shuffle()` 函数。这可以通过将 game.ask() 函数更新为以下内容来实现：

```javascript
ask(name) {
  console.log('ask() invoked');
  if (this.questions.length > 0) {
    shuffle(this.questions);
    this.question = this.questions.pop();
    const question = `What is ${this.question.name}'s real name?`;
    view.render(view.question, question);
  }
}
```

在浏览器中打开 index.html 来试玩一下游戏。现在问题以随机顺序出现，`random()` 和 `shuffle()` 函数让游戏变得更有趣了：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_457_0.png)

11-1. Quiz Ninja 上的随机问题

你可以在 CodePen 11 上查看实时示例。

## 章节总结

- 函数具有 length 等内置属性，但可以添加自定义属性。
- 所有函数都有 call() 和 apply() 方法，可以调用一个函数，并将 this 的值绑定到作为参数提供的对象。
- 立即调用的函数表达式（IIFE）是用括号括起来并后跟双括号的函数，因此会被立即调用。它们对于变量命名空间和设置默认值很有用。
- 函数能够根据某些条件在函数体内动态重新定义自身。
- 递归函数会不断调用自身，直到满足某个条件。
- 回调是作为参数提供给另一个函数的函数。
- 回调经常用于异步编程，作为事件循环的一部分。这意味着程序可以在单线程中继续运行，同时等待另一个任务完成。
- 可以使用 Promise 代替回调来按顺序处理多个异步操作。它们还提供了更好的错误处理机制。
- 返回其他函数的函数称为高阶函数。
- 闭包是指保留对变量的引用，使该变量在其最初定义所在的函数作用域之外仍然可用。
- 生成器是通过在 `function` 关键字后放置星号（*）来创建的。
- 生成器函数将返回一个迭代器对象，该对象提供一个 `next()` 方法，用于返回生成器函数中定义的序列中的下一个值。
- 函数式编程涉及将过程分解为可作为一系列函数应用的步骤。
- 纯函数是不依赖于被调用时所在代码的状态、没有副作用，并且在给定相同参数时始终返回相同结果的函数（引用透明度）。
- 柯里化或偏函数应用是一次将一个参数应用到函数上的过程。在所有参数都被使用之前，会返回一个新函数。

# 第 12 章

## JavaScript 中的面向对象编程

面向对象编程（OOP，即面向对象编程）是一种编程风格，涉及将代码分解为具有属性和方法的对象。这种方法的好处是将相关代码片段封装在对象中，这些对象在程序生命周期内保持状态。根据需要，对象还可以重复使用或轻松修改。JavaScript 显然支持对象，如在第 5 章中所见，因此它也支持面向对象编程风格。在本章中，我们将探讨什么是面向对象编程以及如何在 JavaScript 中实现它。

在本章中，我们将涵盖以下主题：

- OOP 简介
- 构造函数
- 在 JavaScript 中使用类
- 原型
- 公共方法和私有方法
- 继承
- 从对象创建对象
- 向内置对象添加方法
- 混入
- 函数链
- this 和 that
- 从原型借用方法
- 我们的项目 — 以 OOP 方式创建问题

## 面向对象编程

面向对象编程常用于对现实世界中的对象进行建模。OOP 中有三个主要概念：封装、多态和继承。我将使用我的榨汁机来说明这些概念如何在编程环境中应用，因为榨汁机可以被视为一个对象。这是一台很棒的机器，每天早上为我制作新鲜果汁。从很多方面来说，我的榨汁机可以被视为一个对象，因为它具有速度和容量等属性，还具有可以执行的方法或操作，例如榨汁、开启和关闭。

### 封装

当我使用榨汁机时，我把水果放进机器，按下“开启”按钮，果汁就出来了。我完全不知道它是如何工作的——只知道它会发出很大的噪音！这演示了封装的概念：内部工作原理被隐藏在对象内部，只有基本功能暴露给最终用户，例如“开启”按钮。在 OOP 中，这涉及将所有编程逻辑保存在对象内部，并提供方法来实现功能，而外部世界不需要知道它是如何完成的。

### 多态

我的榨汁机不是我唯一拥有“开启”按钮的电器，尽管每个电器的开启按钮工作方式略有不同。我的榨汁机还与厨房里的其他电器使用同一个电源插座。我还可以放入各种类型的水果，它仍然可以榨汁。这些示例演示了多态的概念：相同的过程可以用于不同的对象。在 OOP 中，这意味着各种对象可以共享相同的方法，但也可以用更具体的实现来覆盖共享方法。

### 继承

我真的很想要比我榨汁机更高级的下一款型号，因为它可以处理更多类型的水果，而且安静一些。尽管它有这些额外功能，我确信内部使用了许多与我的榨汁机相同的部件。这演示了继承的概念：获取一个对象的特性，然后添加一些新功能。在 OOP 中，这意味着我们可以获取一个已存在的对象并继承其所有属性和方法。然后我们可以通过添加新属性和方法来改进其功能。

### 类

许多面向对象语言，例如 Java 和 Ruby，被称为基于类的语言。这是因为它们使用类来定义对象的蓝图。然后将对象作为该类的实例创建，并继承类的所有属性和方法。在我的榨汁机示例中，榨汁机类将代表榨汁机的设计，生产线上制造的每台榨汁机都是该类的实例。




ES6 之前，JavaScript 没有类，而是使用将实际对象作为创建更多对象蓝图的概念。这被称为 **基于原型的** 语言。在榨汁机示例中，这可能涉及构建一个实际的原型榨汁机，然后使用这个原型作为制作所有其他榨汁机的基础。基于原型的榨汁机能够做原型能做的一切，有些甚至能做更多。尽管 ES6 现在支持类，但它在后台仍然使用这种基于原型的继承模型。

## 构造函数

在本书前面的 <u>对象章节</u> 中，我们了解到可以使用对象字面量表示法创建新对象。在本章末尾，我们创建了一个骰子对象：

```
const dice = {
 sides: 6,
 roll() {
 return Math.floor(this.sides * Math.random() + 1)
 }
}
```

创建对象的另一种方法是使用 _构造函数_。

这是一个定义对象属性和方法的函数。以下是将骰子示例重写为构造函数的代码：

```
const Dice = function(sides=6){
 this.sides = sides;
 this.roll = function() {
 return Math.floor(this.sides * Math.random() + 1)
 }
}
```

关键字 `this` 用于表示构造函数将返回的对象。在前面的示例中，我们使用它将 sides 属性设置为传递给构造函数的参数，如果未提供参数，则设置为 6。它还添加了一个名为 roll() 的方法，该方法返回从 1 到骰子面数的随机数。

现在可以使用 `new` 运算符创建骰子构造函数的实例。

```
const redDice = new Dice();
<< Dice { sides: 6, roll: [Function] }
```

## 无需括号时

使用构造函数实例化新对象时，不需要括号。以下代码也能达到相同结果：

```
const redDice = new Dice;
```

但是，如果需要提供默认参数，则需要括号。

例如，如果我们想创建另一个具有四个面的 Dice 对象，则需要将 4 作为参数添加，如下所示：

```
const whiteDice = new Dice(4);
```

这将返回一个分配给变量 redDice 的对象，该对象被认为是 Dice 构造函数的实例。我们可以使用 `instanceof` 运算符来确认这一点：

```
redDice instanceof Dice
<< true
```

使用此函数创建的每个新对象都将继承函数中定义的属性和方法。这意味着 redDice 将具有 sides 属性和 roll() 方法：

```
redDice.sides
<< 6
```

```
redDice.roll()
<< 4
```

### 内置构造函数

JavaScript 包含许多内置构造函数，例如 Object、Array 和 Function，可以使用它们来创建对象、数组和函数，而不是使用字面量。

创建新对象的最简单方法是使用字面量语法：

```javascript
const literalObject = {};
<< {}
```

也可以使用 Object 构造函数：

```javascript
constructedObject = new Object();
<< {}
```

字面量仍然被视为 Object 构造函数的实例：

```javascript
literalObject instanceof Object;
<< true
```

同样，创建数组的最简单方法是使用字面量语法，如下所示：

```javascript
const literalArray = [1,2,3];
<< [1, 2, 3]
```

但另一种方法是使用 Array 构造函数：

```javascript
constructedArray = new Array(1,2,3);
<< [1, 2, 3]
```

但是，Array 构造函数关于所提供参数的行为有些奇怪。如果只给出一个参数，它不会创建一个以该参数作为第一个元素的数组，如你所期望的那样。相反，它设置数组的 length 属性，并返回一个充满 undefined 的数组！

```javascript
new Array(5); // you might expect [5]
<< [undefined, undefined, undefined, undefined,
   undefined]
```

如果将浮点小数作为参数提供，则会抛出错误，因为数组的长度必须是整数：

```
new Array(2.5);
<< RangeError: Invalid array length
```

这种行为是另一个始终建议使用字面量创建数组的原因。

## ES6 类声明

在 ES6 之前，构造函数是实现类似类行为的唯一方法。

ES6 引入了新的类声明语法，它与构造函数的作用完全相同，但看起来更像是在基于类的编程语言中编写类。以下是使用类声明的骰子示例：

```
class Dice {
 constructor(sides=6) {
 this.sides = sides;
 }

 roll() {
 return Math.floor(this.sides * Math.random() + 1)
 }
}
```

## 构造函数首字母大写

按照惯例，构造函数或类声明的名称首字母大写，这是基于类的编程语言中类所使用的惯例。

要创建 Dice 类的实例，再次使用 `new` 运算符：

```
const blueDice = new Dice(20);
<< Dice { sides: 20 }
```

变量 blueDice 现在包含 Dice 类的一个实例，其行为与 redDice 对象完全相同：

```
blueDice instanceof Dice
<< true
blueDice.sides
<< 20
blueDice.roll()
<< 13
```

类声明语法的工作方式与构造函数语法完全相同，因为它实际上只是在后台以相同方式实现的语法糖。

与构造函数语法相比，ES6 类声明更可取，因为它们更简洁、更易读，并且类定义中的所有代码都隐式处于严格模式，因此不需要 'use strict' 语句。使用 ES6 类声明还可以避免与构造函数相关的许多陷阱。例如，尝试在不使用 `new` 运算符的情况下调用类构造函数时会抛出错误，而使用构造函数做同样的事情可能会导致许多难以追踪的问题：

```
// Using constructor function - noDice is just set to
// undefined without any warning
const noDice = Dice();
noDice
<< undefined
// Using class - an error is thrown
const noDice = Dice();
<< TypeError: Class constructor Dice cannot be invoked
```

### 不使用 `new`

## constructor 属性

所有对象都有一个 constructor 属性，该属性返回创建它的构造函数：

```
blueDice.constructor
<< [Function: Dice]
```

当使用对象字面量创建新对象时，我们可以看到在后台正在使用 Object 构造函数：

```
const literalObject = {};
<< {}
literalObject.constructor
<< [Function: Object]
```

我们可以使用 constructor 属性来实例化对象的副本，而无需直接引用实际的构造函数或类声明。例如，如果我们想制作 redDice 对象的另一个副本，但不知道其构造函数的名称，可以使用以下代码：

```
const greenDice = new redDice.constructor(10);
greenDice instanceof Dice
<< true
```

## 静态方法

`static` 关键字可以在类声明中用于创建静态方法。在其他编程语言中，这些方法有时被称为类方法。静态方法由类直接调用，而不是由类的实例调用。

例如，Dice 类可以有一个方法：

```
class Dice {
  constructor(sides=6) {
    this.sides = sides;
  }

  roll() {
    return Math.floor(this.sides * Math.random() + 1)
  }

  static description() {
    return 'A way of choosing random numbers'
  }
}
```

此方法从 Dice 类调用，如下所示：

```
Dice.description()
<< 'A way of choosing random numbers'
```

类的实例无法使用静态方法。因此，在我们的示例中，Dice 的实例（例如 redDice 和 blueDice）无法调用静态 description() 方法：

```
redDice.description
<< TypeError: redDice.description is not a function
```



## 原型继承

JavaScript 使用原型继承模型。这意味着每个类都有一个由类的每个实例共享的原型属性。因此，类的原型的任何属性或方法都可以被该类实例化的每个对象访问。

要了解此工作原理，让我们创建一个用于创建忍者神龟的类：

```
class Turtle {
constructor(name) {
this.name = name;
this.weapon = 'hands';
}
sayHi() {
return `Hi dude, my name is ${this.name}`;
}
attack() {
return `Feel the power of my ${this.weapon}!`;
}
}
```

然后可以使用它来创建新的龟实例：

```
const leo = new Turtle('Leonardo');
<< Turtle { name: 'Leonardo' }
```

变量 leo 指向 Turtle 类的一个实例。它有一个 name 属性和一个引用 name 属性的 sayHi() 方法：

```
leo.name;
<< 'Leonardo'
leo.sayHi();
<< 'Hi dude, my name is Leonardo'
```

## 原型属性

创建类时，通常会将默认属性和方法添加到类声明中。但是，如果在类创建后想要为其添加额外的方法和属性，该怎么办呢？事实证明，你仍然可以使用类的原型属性来实现这一点。如果你无法访问类声明，但仍想为类添加属性和方法，这将特别有用。

所有类和构造函数都有一个返回对象的原型属性：

```
Turtle.prototype;
<< Turtle {}
```

Turtle 类的所有实例都共享其原型的所有属性和方法。这意味着它们可以调用原型的任何方法并访问其任何属性。由于原型只是一个对象，我们可以通过赋值添加新属性：

```
Turtle.prototype.weapon = 'Hands';
<< 'Hands'
```

我们也可以以类似的方式向原型添加方法：

```
Turtle.prototype.attack = function(){
return `Feel the power of my ${this.weapon}`;
}
<< [Function]
```

现在，如果我们创建一个新的 Turtle 实例，可以看到它从 Turtle.prototype 对象继承了 weapon 属性和 attack() 方法，同时还从类声明中获得了 name 属性和 sayHi() 方法：

```
const raph = new Turtle('Raphael');

raph.name
<< 'Raphael'

raph.sayHi()
<< 'Hi dude, my name is Raphael'

raph.weapon
<< 'Hands'

raph.attack()
<< 'Feel the power of my Hands!'
```

请注意，原型 attack() 方法中引用了 this.weapon，并且当实例调用 attack() 方法时，它使用的是实例的 weapon 属性。这是因为原型中的 this 始终指向实际调用该方法的实例。

## 查找原型

查找对象原型有多种方法。一种方法是通过构造函数的原型属性：

```
raph.constructor.prototype;
<< Turtle { attack: [Function], weapon: 'Hands' }
```

另一种方法是使用 Object.getPrototypeOf() 方法，该方法将对象作为参数：

```
Object.getPrototypeOf(raph);
<< Turtle { attack: [Function], weapon: 'Hands' }
```

许多 JavaScript 引擎还支持非标准的 `__proto__` 属性。这被称为 dunder proto，是“double underscore proto”的缩写：

```
raph.__proto__
<< Turtle { attack: [Function], weapon: 'Hands' }
```

`__proto__` 属性在 ES6 中被正式标准化，因为大多数浏览器已经实现了它，并且许多 JavaScript 库已经在使用它。它不被视为官方规范的一部分，建议改用 `getPrototypeOf()`。

`__proto__` 属性也可以通过赋值用于设置对象的原型，但其用法已被弃用，改为使用 `setPrototypeOf()` 方法。

每个对象还有一个 `isPrototypeOf()` 方法，它返回一个布尔值以检查它是否是某个实例的原型：

```
Turtle.prototype.isPrototypeOf(raph)
<< true
```

## 自有属性和原型属性

在前面的示例中，对象 raph 有一个从类声明继承的 name 属性，以及一个从原型属性继承的 weapon 属性。对象 raph 可以访问这两个属性，但 name 属性被视为其自有属性，而 weapon 属性是从原型继承的。每个对象都有一个 `hasOwnProperty()` 方法，可用于检查某个属性是其自有属性还是从原型继承的：

```
raph.hasOwnProperty('name');
<< true

raph.hasOwnProperty('weapon');
<< false
```

那么，对象的自有属性和原型属性有什么区别呢？原型属性由 Turtle 类的每个实例共享。这意味着它们都会有一个 weapon 属性，并且值始终相同。如果我们创建另一个 Turtle 类的实例，会看到它也继承了值为 "Hands" 的 weapon 属性：

```
const don = new Turtle('Donatello');
<< Turtle { name: 'Donatello' }

don.weapon;
<< 'Hands'
```

Turtle 类的每个实例查询 weapon 属性时，都会返回 "Hands"。这个值对所有实例都相同，并且只存在于一个地方——作为原型的一个属性。这意味着它在内存中只存在一处，比每个实例都有自己的值更高效。这对于任何相同的属性都特别有用。

## 原型是动态的！

原型对象是动态的，因此如果向原型添加新属性或方法，其类的任何实例都会自动继承新属性和方法，即使该实例已经创建。例如，raph 对象有一个从 Turtle.prototype 继承的 weapon 属性和 attack() 方法。但是，在我们将这些添加到原型之前创建的 leo 对象也可以访问它们：

```
leo.weapon;
<< 'Hands'
leo.attack();
<< 'Feel the power of my Hands!'
```

如果我们现在更改原型的 weapon 属性值，这将体现在 Turtle 类的所有实例中：

```
Turtle.prototype.weapon = 'Feet';
<< 'Feet'
leo.attack();
<< 'Feel the power of my Feet!'
raph.attack();
<< 'Feel the power of my Feet!'
don.attack();
<< 'Feel the power of my Feet!'
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_475_0.png)

## 覆盖原型

如果使用类声明，则无法通过将其赋值给新对象字面量来覆盖原型：

```
Turtle.prototype = {}
<< {}
```

尽管看起来原型已被重新赋值给空对象字面量，但我们可以看到它实际上并未更改：

```
Turtle.prototype
<< Turtle { attack: [Function], weapon: 'Feet' }
```

如果使用构造函数，则可以这样做，但如果意外重新定义原型，可能会引起很多麻烦。这是因为任何已经创建的实例都将保留旧原型的属性和方法，但不会收到随后添加到重新定义的原型中的任何新属性和方法。

这就是建议使用类声明而不是构造函数的另一个原因。

## 覆盖原型属性

对象实例可以通过简单地为其赋予新值来覆盖从原型继承的任何属性或方法。例如，我们可以为我们的龟赋予各自的 weapon 属性：

```
leo.weapon = 'Katana Blades';
<< 'Katana Blades';

raph.weapon = 'Sai';
<< 'Sai'

don.weapon = 'Bo Staff';
<< 'Bo Staff'
```

这些属性现在将成为实例对象的“自有属性”：

```
leo
<< Turtle { name: 'Leonardo', weapon: 'Katana Blades' }
```

在方法中使用时，任何自有属性都将优先于同名的原型属性：

```
leo.attack();
<< 'Feel the power of my Katana Blades!'
```

调用属性或方法时，JavaScript 引擎会检查对象是否有自己的属性或方法。如果有，它将使用该属性或方法；否则，它将继续沿原型链向上查找，直到找到匹配项或到达链顶。





## 原型应该用于什么？

原型可以在类声明后用于添加任何新属性和方法。应该用于定义类中每个实例都保持不变的任何属性。武器示例不合适，因为所有海龟都使用不同的武器（我们在上面的示例中只是用它来演示覆盖）。但是，它们都喜欢同样的食物——披萨！这使其成为原型属性的一个良好候选，如果它没有包含在原始类声明中：

```javascript
Turtle.prototype.food = 'Pizza';
```

方法对于构造函数的所有实例都可能相同，因此可以将方法添加到原型：

```javascript
Turtle.prototype.eat = function() {
return `Mmm, this ${this.food} tastes great!`;
}
```

> 在设置默认值时请谨慎
>
> 使用原型设置默认值时要小心。它们是浅层的。
> 请记住一条金法则：永远不要在原型中使用数组或对象作为默认值。
> 如果数组或对象是在类声明的构造函数内部设置为默认值，则这不是问题。

总结一下，使用类和原型创建实例时应考虑以下几点：

- 创建一个处理任何初始化、共享属性和方法的类声明。
- 定义类后需要添加到类声明中的任何额外方法和属性都可以添加到原型。这些将被添加到 *所有* 实例，即使是已经创建的实例。
- 添加特定于特定实例的任何属性或方法可以通过向该对象赋值来增强（稍后我们将看到，可以使用混入一次添加多个属性）。
- 完全覆盖原型时要小心——构造函数类需要重置。

为了演示，让我们创建另一个 Turtle 实例。使用类构造函数初始化实例：

```javascript
const mike = new Turtle('Michelangelo');
```

验证新实例是否已从原型继承属性和方法：

```javascript
mike.eat();
<< 'Mmm, this Pizza tastes great!'
```

用其自身的单独武器属性增强实例：

```javascript
mike.weapon = 'Nunchakus';
<< 'Nunchakus'
mike.attack();
<< 'Feel the power of my Nunchakus!'
```

太棒了！

## 公共方法和私有方法

默认情况下，JavaScript 中对象的方法是公共的。方法和属性被称为公共，因为它们可以直接查询并通过赋值更改。语言的动态特性意味着对象的属性和方法在创建后可以更改。

在我们的忍者龟示例中，name 和 weapon 属性被称为公共，如查询其值所示：

```javascript
raph.weapon
<< 'Sai'
```

这意味着它们也可以使用赋值更改为任何值：

```javascript
raph.weapon = 3;
<< 3
```

如果您的对象面向公众，您可能希望避免这种情况——给用户或外部服务过多访问属性和方法的权限可能会导致灾难！

幸运的是，我们可以使用变量作用域的概念，将一些属性和方法保持在类声明内部私有。这将防止它们被访问或更改。相反，我们将提供一个 getter 方法来返回任何私有属性的值。

在以下示例中，Turtle() 类已修改为包含私有 _color 属性（为清晰起见，还删除了其他一些属性和方法）：

```javascript
class Turtle {
  constructor(name, color) {
    this.name = name;
    let _color = color;
    this.setColor = color => { return _color = color; }
    this.getColor = () => _color;
  }
}
```

_color 属性作为类声明中构造函数作用域内的变量创建。这使得在该作用域外无法访问它。getColor() 和 setColor() 方法被称为 getter 和 setter 方法，它们对该变量形成闭包，并提供对属性的受控访问：

```javascript
raph = new Turtle('Raphael', 'Red');
<< Turtle { name: 'Raphael', setColor: [Function], getColor: [Function] }
raph.getColor();
<< 'Red'
raph.setColor(4);
<< 4
```

在此示例中，事情的工作方式与之前差不多，只是现在使用函数来访问和更改私有属性。然而，重大变化是，现在我们对 getter 和 setter 方法有完全控制权。这意味着任何私有属性只能以受控方式更改，因此我们可以在对私有属性进行任何更改之前筛选数据，从而阻止某些赋值操作。例如，我们可以坚持 color 属性必须是字符串：

```javascript
this.setColor = (color) => {
  if (typeof color === 'string') {
    return _color = color;
  } else {
    throw new Error('Color must be a string');
  }
}
raph.setColor(4);
<< Error: Color must be a string
```

## 继承

迄今为止我们看到的示例都通过从原型继承属性和方法来演示继承。但原型只是另一个对象，因此它也有自己的原型，而该原型又有自己的原型……以此类推，形成继承链。

## 原型链

我们可以通过查看上一节中创建的 Turtle 类 raph 实例的原型，使用 Object.getPrototypeOf() 方法来看到原型链的示例：

```javascript
Object.getPrototypeOf(raph)
<< Turtle {}
```

我们可以通过递归调用 Object.getPrototypeOf() 方法来进一步查看原型链。这表明原型的原型是一个看似空的对象字面量，但实际上它是内置 Object() 构造函数的一个实例（下一节将详细介绍）：

```javascript
Object.getPrototypeOf(Object.getPrototypeOf(raph))
<< {}
```

如果我们尝试查找下一个原型，我们会收到 null：

```javascript
Object.getPrototypeOf(Object.getPrototypeOf(Object.getPrototypeOf(raph))) << null
```

这是我们 Turtle 实例的原型链的末尾，并表明所有原型链都在 Object() 构造函数处结束。这可以在下面的图中看到：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_482_0.png)

12-1. 原型链

## Object 构造函数

正如我们在上一个示例中看到的，所有对象最终都继承自 Object() 构造函数的原型。

当对象调用方法时，JavaScript 引擎会检查对象是否具有该方法。如果没有，它会检查对象的原型是否有该方法。如果没有，它会检查原型的原型是否有它。这会一直沿着原型链向上，直到到达 Object() 构造函数的原型，JavaScript 中的所有对象都继承自它。如果 Object() 的原型没有该方法，将返回错误，说对象不存在：

```javascript
raph.makePizza();
<< TypeError: raph.makePizza is not a function
```

但在原型链示例中，Object.prototype 被显示为空对象，所以它没有方法——对吧？嗯，其实不是这样。

Object 构造函数的原型有大量被所有对象继承的方法。原型显示为空对象字面量的原因是它的所有方法都不可枚举。

## 可枚举属性

JavaScript 中对象的属性被称为可枚举或不可枚举。如果它们不可枚举，这意味着当使用 for-in 循环遍历对象的属性和方法时，它们不会显示出来。

有一个名为 propertyIsEnumerable() 的方法，每个对象都有（因为它是 Object.prototype 的方法），可用于检查属性是否可枚举。我们可以在以下示例中看到，我们之前创建的 eat() 方法是可枚举的（事实上，所有通过赋值创建的属性和方法都是可枚举的）：

```javascript
Turtle.prototype.propertyIsEnumerable('eat');
<< true
```

所有对象都从 Object.prototype 继承 toString() 方法，但它不可枚举，因此不会在任何对象中显示：

```javascript
Object.prototype.propertyIsEnumerable('toString');
<< false
```





实际上，propertyIsEnumerable() 方法可以用来表明它本身并不可枚举：

```javascript
Object.prototype.propertyIsEnumerable('propertyIsEnumerable')
<< false
```

最佳实践是所有内置方法都设为不可枚举，而任何用户定义的方法都设为可枚举。这样做是为了在查看对象的方法时，所有内置方法不会不断出现，而用户定义的方法易于查找。

## 使用 extends 进行继承

类可以在类声明中使用 extends 关键字来继承另一个类。

例如，假设我们决定重新从我们的 Turtle 类开始：

```javascript
class Turtle {
  constructor(name) {
    this.name = name;
  }

  sayHi() {
    return `Hi dude, my name is ${this.name}`;
  }

  swim() {
    return `${this.name} paddles in the water`;
  }
}
```

这个类声明与之前类似，为普通海龟定义了属性和方法。在我们之前的示例中，我们开始添加更具体的属性，例如武器，这些属性实际上不适用于普通海龟，而是专门用于忍者海龟。与其用这些属性污染 Turtle 类，不如创建一个名为 ninjaTurtle 的 Turtle 类的子类或子类。它的创建方式类似，使用类声明，但请注意 extends 关键字的使用：

```javascript
class NinjaTurtle extends Turtle {
  constructor(name) {
    super(name);
    this.weapon = 'hands';
  }
  attack() { return `Feel the power of my ${this.weapon}!` }
}
```

在子类声明中，关键字 super 指的是父类，可以用来访问父类的任何属性并调用父类的任何方法。在上面的示例中，我们使用它来调用 Turtle 类的构造函数。

## 多态

多态的概念意味着不同的对象可以拥有相同的方法，但以不同的方式实现它。Object.prototype 对象具有一个由所有对象共享的 toString() 方法。这意味着在 JavaScript 中创建的每个对象都会有一个 toString() 方法。多态意味着对象能够用更具体的实现来覆盖此方法。因此，虽然每个对象都有一个 toString() 方法，但其实现方式在不同对象之间可能有所不同。例如，在数组对象上调用它将返回逗号分隔字符串中的每个值：

```javascript
[1,2,3].toString()
<< '1,2,3'
```

在原始数字上调用它将返回包含该数字的字符串：

```javascript
2..toString(); // remember 2 dot operators for integers!
<< '2'
```

## 数字、字符串和布尔值

我们在第二章中遇到的数字、字符串和布尔值原始类型，分别有各自对应的构造函数：Number、String 和 Boolean。

不过，奇怪的是，这些构造函数并不产生原始值：

```javascript
new Number(2); // the return value looks like a primitive
<< 2;
typeof Number(2); // but it's actually an object!
<< "object"
```

同样，原始值不是这些构造函数的实例：

```javascript
2 instanceof Number;
<< false
```

实际上，这两者不严格相等：

```javascript
Number(2) === 2;
<< false
```

原始值实际上没有自己的方法。原始包装对象 Number、String 和 Boolean 在后台用于为原始值提供方法。当在原始值上调用方法时，JavaScript 会为该原始值创建一个包装对象，将其转换为对象，然后在对象上调用该方法。这意味着可以在原始值上调用方法，正如我们在第二章中看到的：

```javascript
2..toExponential();
<< '2e+0'
```

在后台，正在发生类似这样的事情：

```javascript
new Number(2).toExponential();
<< '2e+0'
```

即使是自定义对象，例如我们之前创建的 Turtle 对象，也有一个 toString() 方法：

```javascript
raph.toString();
<< '[object Object]'
```

它可能传达的信息不多，但确实返回了对象的字符串表示。

toString() 方法被许多内置函数在后台使用。可以放心使用它而不会导致错误，因为每个对象都有该方法，因为它是从 Object.prototype 继承的。

使用 toString() 方法的一个函数示例是 console.log() 方法。如果给此方法传递一个不是字符串的对象作为参数，它将在后台对该对象调用 toString()，并在控制台中显示返回值。例如，代码：

```javascript
console.log([1,2,3]);
<< [ 1, 2, 3 ]
```

使用原型覆盖 toString() 方法通常是一个有用的练习，以便显示更有意义的内容。例如，我们可以编辑 Turtle() 类声明，使其包含一个更具描述性的 toString() 方法：

```javascript
class Turtle {
// other turtle methods here
toString() {
return `A turtle called ${this.name}`;
}
}
raph.toString();
<< 'A turtle called Raphael'
```

toString() 方法是多态的一个很好的演示，因为不同的对象拥有相同的方法但以不同的方式实现它。其优势在于，高级函数能够调用单一方法，尽管它可能以各种方式实现。

## 向内置对象添加方法

可以向 JavaScript 内置对象（如 Number、String 和 Array）的原型添加更多方法，以增加更多功能。这种做法被称为 **猴子补丁**，但在 JavaScript 社区中大多不被看好，尽管它是一种非常强大的技术²。

例如，我们可以向 Number 包装对象的原型添加 isOdd() 和 isEven() 方法。这些方法随后将可用于数字原始值：

```javascript
Number.prototype.isEven = function() {
  return this % 2 === 0;
}

Number.prototype.isOdd = function() {
  return this % 2 === 1;
}
```

我们可以尝试更多示例来检查这些方法是否有效：

```javascript
42.isEven();
<< true

765234.isOdd();
<< false
```

2. 另一方面，Ruby 编程社区通常接受猴子补丁，因此在 Ruby 代码示例中非常常见。

数组是强大的对象，但似乎缺少一些在其他语言中存在的基本方法，而在 JavaScript 中没有。我们可以添加 first() 和 last() 方法，分别返回数组中的第一个和最后一个项目：

```javascript
Array.prototype.first = function() {
  return this[0];
}
Array.prototype.last = function() {
  return this[this.length - 1];
}
```

同样，我们可以用几个示例来检查这些方法是否有效：

```javascript
const turtles = ['Leonardo', 'Donatello', 'Michelangelo',
  'Raphael'];
turtles.first();
<< 'Leonardo'
turtles.last();
<< 'Raphael'
```

数组缺乏的另一个有用方法是一个不错的 delete() 方法。有我们在第三章中遇到的 delete 运算符，但它的工作方式不太直观，因为它会在被移除的项目位置留下一个 null 值。在那一章中，我们看到可以使用 splice() 方法从数组中完全移除一个项目。我们可以使用它来创建一个名为 delete() 的新方法，该方法从数组中移除指定索引处的项目：

```javascript
Array.prototype.delete = function(i) {
  return this.splice(i, 1);
}
```

猴子补丁的一个有用示例是为规范中包含但某些浏览器不原生支持的方法添加支持。一个示例是 trim() 方法，它是 String.prototype 的方法，因此所有字符串都应该继承它。它会移除字符串开头和结尾的所有空白字符，但不幸的是，此方法在 Internet Explorer 8 及以下版本中未实现。可以使用这个 polyfill 代码来修复，如果存在内置的 String.prototype.trim，则使用它；如果不存在，则使用提供的函数对 String 原型进行猴子补丁（这是因为使用 || 运算符时的惰性求值）：

```javascript
String.prototype.trim = String.prototype.trim || function() {
  return this.replace(/^\s+|\s+$/g, '');
}
' hello '.trim();
<< 'hello'
```

虽然向内置对象添加猴子补丁似乎是添加额外或缺失功能的好方法，但它也可能添加意外行为。JS 社区的当前共识是不应该这样做，因此除非你有非常充分的理由，否则应避免对任何内置对象构造函数原型进行猴子补丁。如果你添加的方法随后在语言中原生实现，还可能出现进一步的问题。

如果你确实决定这样做，建议的方式是先检查内置方法，然后尝试根据规范模拟内置功能，就像上面展示的 trim() polyfill 那样。不过，如果规范发生变化并与你的实现不同，这仍然可能有问题。还要记住，你永远无法保证某个方法不会在将来的某个时间点被实现。

你可以在 SitePoint³ 上阅读更多关于猴子补丁的内容。





避免引起问题的另一种方法是使用 `extends` 来子类化内置类并创建自己的类。例如，你可以通过扩展内置数组类来创建自己的数组类，如下所示：

```
class myArray extends Array {
constructor(...args){
super(...args);
}
delete(i) {
return this.splice(i,1);
}
}
```

要创建你的新数组对象之一，请使用 new 关键字：

```
const list = new myArray(1,2,3);
<< myArray [ 1,2,3 ]
```

现在我们可以检查我们的 delete() 方法是否有效：

```
list.delete(1);
myArray [ 2 ]
list
<< myArray [ 1, 3 ]
```

这种方法的一个明显问题是，你必须使用比数组字面量更笨拙的语法，尽管它的优点是完全不会干扰内置数组类。

## 属性特性和描述符

我们已经看到，所有对象都是键值对属性的集合。事实证明，每个属性都有许多提供属性信息的特性。这些特性存储在属性描述符中，属性描述符是一个包含每个特性值的对象。

所有对象属性在属性描述符中都有以下特性：

- value — 这是属性的值，默认情况下为 undefined
- writable — 这个布尔值显示属性是否可以更改，默认情况下为 false
- enumerable — 这个布尔值显示当对象在 for in 循环中显示时，属性是否会出现，默认情况下为 false
- configurable — 这个布尔值显示你是否可以删除属性或更改其任何特性，默认情况下为 false。

到目前为止，我们只是通过赋值来设置属性，这只允许你设置属性的 value 特性。也可以使用属性描述符来设置每个属性特性。例如，考虑以下对象，它只有一个 name 属性：

```
const me = { name: 'DAZ' };
```

name 属性的属性描述符可能如下所示：

```
{ value: 'DAZ', writable: true, enumerable: true,
configurable: true }
```

我们已经看到如何通过赋值添加更多属性：

```
me.age = 21;
<< 21
```

这种方法的缺点是它只能用于设置属性的 value 特性。在这种情况下，age 属性的 value 特性被（相当乐观地）设置为 21。但无法以这种方式设置 writable、enumerable 和 configurable 特性。在进行赋值时，这些特性将被设置为 true。请注意，这些正好是这些特性默认值的相反值。

## 获取和设置属性描述符

Object() 构造函数有多种用于获取和定义属性描述符的方法。我们可以使用 Object.getOwnPropertyDescriptor() 方法查看这些值：

```
Object.getOwnPropertyDescriptor(me, 'name');
<< { value: 'DAZ',
writable: true,
enumerable: true,
configurable: true }
```

与使用赋值不同，我们可以使用 Object.defineProperty() 方法向对象添加属性。这在添加新属性时提供了更精细的控制，因为它允许设置每个特性。第一个参数是要向其添加属性的对象，后跟包含要设置的特性的属性描述符。省略的任何特性都将采用默认值：

```
Object.defineProperty(me, 'eyeColor', { value: 'blue',
writable: false, enumerable: true });
<< { name: 'DAZ', age: 21, eyeColor: 'blue' }
```

如你所见，对象被返回并添加了新属性。上面的示例创建了一个名为 eyeColor 的属性，它实际上是只读的（因为 writable 特性被设置为 false）。如果我们尝试通过赋值更改它，它看起来像是已更改：

```
me.eyeColor = 'purple'
<< 'purple'
```

但实际上并非如此：

```
me.eyeColor
<< 'blue'
```

## Getter 和 Setter

对象属性描述符可以拥有 get() 和 set() 方法，而不是 value 特性。所有对象必须二者选其一，不能同时拥有。get() 和 set() 方法可用于控制通过赋值设置属性的方式以及查询属性时返回的值。

如果一个属性依赖于另一个属性的值，它们特别有用。

例如，如果我们向 me 对象添加 age 和 retirementAge 属性，然后可以创建一个依赖于这些属性的 yearsToRetirement 属性：

```
me.age = 21;
me.retirementAge = 65;

Object.defineProperty(me, 'yearsToRetirement', {
get() {
if(this.age > this.retirementAge) { return 0; }
else { return this.retirementAge - this.age; }
},
set(value) {
this.age = this.retirementAge - value;
return value;
}
});
```

getter 基于 age 和 retirementAge 属性来确定 yearsToRetirement 属性，因此在查询时返回相关值：

```
me.yearsToRetirement
<< 44
```

setter 还允许通过设置 yearsToRetirement 属性来更改 age：

```
me.yearsToRetirement = 10;
<< 10

me.age
<< 55
```

这些 getter 和 setter 方法允许对赋值工作方式进行更精细的控制。这也意味着我们可以更改赋值的工作方式，并使用 get() 方法返回任何我们喜欢的值，而不管使用赋值设置了什么值。例如，我们可以将属性更改为以下内容，以试图永葆青春：

```
Object.defineProperty(me, 'age', {
  get() {
    return 21;
  },
  set(value) {
    return value;
  }
});
```

如果我们测试一下，可以看到查询该属性始终返回 21，尽管它看起来被赋予了不同的值：

```
me.age = 30;
<< 30
me.age
<< 21
```

get 和 set 属性描述符对于控制类中属性的获取和设置特别有用。

下一个示例展示了如何创建一个 Dice 类，它使用一个 get 函数来返回边数的描述，而不是仅返回实际数字，以及一个 set 函数来禁止设置非正数的边数：

```
class Dice {
constructor(sides=6){
Object.defineProperty(this, 'sides', {
get() {
return 'This dice has ${sides} sides';
},
set(value) {
if(value > 0) {
sides = value;
return sides;
} else {
throw new Error('The number of sides must be positive');
}
}
});
this.roll = function() {
return Math.floor(sides * Math.random() + 1)
}
}
}
```

现在可以以通常的方式分配边数，但它的行为会略有不同：

```
const yellowDice = new Dice;
yellowDice.sides
<< "This dice has 6 sides"
yellowDice.sides = 10;
<< 10
yellowDice.sides
<< "This dice has 10 sides"
yellowDice.sides = 0;
<< Error: "The number of sides must be positive"
```

这些 getter 和 setter 方法让你在控制属性赋值工作方式方面拥有更大的权力。但是，它们应该谨慎且小心地使用，因为更改赋值的预期行为有可能引起很多混淆。

## 从其他对象创建对象

可以完全避免使用类，而是基于充当蓝图或原型的另一个对象来创建新对象。

Object() 构造函数有一个名为 create 的方法，可用于创建一个新对象，该对象是作为参数提供的对象的精确副本。作为参数提供的对象充当新对象的原型。

例如，我们可以创建一个 Human 对象，它将作为其他 Human 对象的基础。这只是作为对象字面量创建的：

```
const Human = {
  arms: 2,
  legs: 2,
  walk() { console.log('Walking'); }
}
```

这将充当所有其他 Human 对象的原型。它的名称大写，因为它以类似于基于类的编程语言中类的方式工作，并且仅用于创建 Human 对象。它应该遵循我们之前看到的相同的原型规则——它将包含 Human 对象拥有的所有方法，以及不会经常更改的任何属性。在这种情况下，属性是 arms 和 legs，方法是 walk()。

我们可以使用 Object.create() 方法创建 Human 的实例：

```
const lois = Object.create(Human);
```

这将创建一个新对象，它继承 Human 对象的所有属性和方法：

```
lois.arms
<< 2

lois.legs
<< 2

lois.walk()
<< Walking
```

这是因为 Human 对象是 lois 对象的原型：

```
Human.isPrototypeOf(lois);
<< true
```





然后可以使用赋值向每个实例添加额外属性：

```
lois.name = 'Lois Lane';
<< 'Lois Lane'
lois.job = 'Reporter';
<< 'Reporter'
```

另一种方法是向 Object.create() 方法添加第二个参数，其中包含要添加到新对象的属性：

```
const jimmy = Object.create(Human, { name: { value: 'Jimmy Olsen', enumerable: true }, job: { value: 'Photographer', enumerable: true } });
```

这种方法有点笨拙，因为属性必须使用属性描述符添加，导致语法笨拙且过于冗长。通常更简单的做法是先创建对象，然后逐个添加每个新属性。可以使用稍后介绍的 mixin() 函数来加快此过程。

### Human 对象是原型

Human 对象将作为使用它作为参数创建的任何对象的原型，请记住原型是动态的。这意味着对 Human 对象所做的任何更改都将反映到以这种方式创建的所有对象中。

## 基于对象的继承

Human 对象还可以充当“超类”，并成为名为 Superhuman 的另一个对象的原型。这将拥有 Human 对象的所有属性和方法，但带有一些额外方法：

```
const Superhuman = Object.create(Human);
Superhuman.change = function() {
  return `${this.realName} goes into a phone box and comes out as ${this.name}!`;
};
```

此方法依赖于 name 和 realName 属性。在原型中创建默认值是个好主意，以便该方法仍然可以工作。在此示例中，我们可以使用提示添加真实数据的名称：

```
Superhuman.name = 'Name Needed';
<< 'Name Needed'

Superhuman.realName = 'Real Name Needed';
<< 'Real Name Needed'
```

现在可以使用 Superhuman 对象作为原型来基于它创建更多对象：

```
const superman = Object.create(Superhuman);
```

创建 Superhuman 对象后，可以通过赋值覆盖默认属性：

```
superman.name = 'Super';
superman.realName = 'Clark Kent';
```

现在可以看到它已从 Superhuman 对象继承了 change() 方法：

```
superman.change()
<< Clark Kent goes into a phone box and comes out as Superman!
```

这种添加自定义属性的方法肯定比使用构造函数更为冗长，在构造函数中，初始值作为参数传递给构造函数。可以通过向 Superhuman 对象添加接受初始化属性的 init() 方法来解决此问题：

```
Superhuman.init = function(name, realName) {
  this.name = name;
  this.realName = realName;
  this.init = undefined; // this line removes the init
  // function, so it can only be called once
  return this;
}
```

现在可以轻松创建并初始化新对象：

```
const batman = Object.create(Superhuman);
batman.init('Batman', 'Bruce Wayne');
batman.change();
<< 'Bruce Wayne goes into a phone box and comes out as Batman!'
```

还可以通过在创建对象的行末尾添加对 init() 方法的调用，在单行中创建并初始化新对象。这是链式调用（本章后面将详细介绍的一种技术）的示例：

```
const aquaman = Object.create(Superhuman).init('Aquaman', 'Arthur Curry');
aquaman.change();
<< 'Arthur Curry goes into a phone box and comes out as Aquaman!'
```

## 对象原型链

从对象创建对象将创建原型链。

每次使用 `Object.create()` 方法创建新对象时，新对象都会继承父对象的所有属性和方法，父对象成为新对象的原型。例如，可以使用以下代码查看 superman 对象的原型是 Superhuman 对象：

```
Superhuman.isPrototypeOf(superman);
<< true
```

还可以看到 Superhuman 对象的原型是 Human 对象：

```
Human.isPrototypeOf(Superhuman);
<< true
```

此外，可以验证 Superhuman 对象是使用它创建的任何其他对象的原型：

```
Superhuman.isPrototypeOf(batman);
<< true
```

> **instanceof 运算符在此不适用**
>
> 以这种方式创建对象时，instanceof 运算符将不起作用。它仅在使用构造函数创建对象时才有效。

这将产生下图所示的继承链：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_503_0.png)

12-2. 原型链

由于此链，superman 对象拥有 Human 和 Superhuman 对象的所有属性和方法：

```
superman.walk();
<< Walking

superman.change();
<< 'Clark Kent goes into a phone box and comes out as Superman!'
```

## 混入

混入是一种在不使用继承的情况下，将一些对象的属性和方法添加到另一个对象的方式。它允许通过“混合”基本对象来创建更复杂的对象。

基本混入功能由 Object.assign() 方法提供。这将把作为进一步参数提供的任何对象的所有属性分配给作为第一个参数提供的对象：

```
const a = {};

const b = { name: 'JavaScript' };

Object.assign(a, b);
<< { name: 'JavaScript' }

a.name
<< 'JavaScript'
```

然而，此方法存在一个问题。如果混入的任何属性是数组或嵌套对象，则只会进行浅拷贝，这可能导致各种问题（参见注释）。

## 按引用复制

当对象通过赋值复制时，它们仅按引用复制。这意味着内存中并未实际创建另一个对象；新引用将仅指向旧对象。对任一对象所做的任何更改都会影响两者。数组和函数是对象，因此每当它们通过赋值复制时，都将指向同一个对象。当其中一个发生变化时，它们都会发生变化。这称为对对象进行浅拷贝。深拷贝或硬拷贝将创建一个完全新的对象，该对象具有与旧对象相同的所有属性。区别在于，更改硬拷贝时，原始对象保持不变。但更改浅拷贝时，原始对象也会随之更改。

当我们尝试复制是数组或对象的属性时，这会影响我们的 mixin 函数，如本示例所示：

```
const a = {};
const b = { numbers: [1, 2, 3] };

Object.assign(a, b);
<< { numbers: [1, 2, 3] }
```

a 现在对 b 对象中的 numbers 属性有一个引用，而不是其自身的副本。对任一对象所做的任何更改都会影响两者：

```
b.numbers.push(4);
<< 4

b.numbers
<< [1, 2, 3, 4]

a.numbers // This has also changed
<< [1, 2, 3, 4]
```

为了避免仅进行浅拷贝，我们将创建自己的 mixin() 函数，该函数将把对象的所有属性作为深拷贝分配给另一个对象。

这意味着每个对象都将继承此方法，并能够使用它来用其他对象的属性和方法来扩展自身。

```
function mixin(target, ...objects) {
    for (const object of objects) {
        if (typeof object === 'object') {
            for (const key of Object.keys(object)) {
                if (typeof object[key] === 'object') {
                    target[key] = Array.isArray(object[key]) ? [] : {};
                    mixin(target[key], object[key]);
                } else {
                    Object.assign(target, object);
                }
            }
        }
    }
    return target;
}
```

这段代码乍一看非常复杂，所以让我们深入研究一下，看看发生了什么。

第一个参数是我们要应用混入的对象。第二个参数使用 rest 参数 ...objects 允许一次“混入”多个对象。这些对象将在函数中作为名为 objects 的数组可用。

然后我们使用 for-of 循环遍历此数组中的每个对象。

接下来，我们使用 Object.keys() 可迭代对象遍历对象中的每个属性。

下一行是确保深拷贝的重要部分。未进行深拷贝的问题属性是数组和对象。使用 typeof 运算符时，这两者都返回 object。如果是这种情况，我们需要采取与仅使用 Object.assign() 复制属性不同的操作。

如果属性是对象，我们使用三元运算符结合 Array.isArray() 方法来检查它是数组还是对象。如果是数组，则其构造函数将是 Array。我们创建一个新数组字面量，否则创建一个新对象字面量。





然后我们递归地应用 mixin 方法，一次将一个属性添加到刚刚创建的字面量中，而不仅仅是使用赋值。

最后，else 语句指出，对于不是数组或对象的任何属性，仍应使用 Object.assign，因为浅拷贝对这些属性来说工作正常。

让我们测试一下，看看它是否进行了深拷贝：

```
const a = {}, b = { foo: 'bar' }, c = { numbers: [1,2,3] };

mixin(a,b,c);
<< { foo: 'bar', numbers: [ 1, 2, 3 ] }
c.numbers.push(4);
<< 4
a.numbers
<< [ 1, 2, 3 ]
c.numbers
<< [ 1, 2, 3, 4 ]
```

它按预期工作——对象 b 和 c 的所有属性都被混入对象 a 中，数组 numbers 不是按引用复制的——对它的任何更改只会影响被操作的对象。

mixin() 函数是处理对象的一种特别强大的方式，并且有多种用途。

## 使用 Mixin 添加属性

mixin() 函数的一个用途是一次性向对象添加大量属性。例如，我们可以实例化一个新的 Superhuman 对象，然后一次性添加其所有单独属性，而不是像之前那样一次添加一个，同时避免使用更冗长的属性描述符表示法：

```
const wonderWoman = Object.create(Superhuman);
```

与一次一个属性地进行赋值不同：

```
wonderWoman.name = 'Wonder Woman';
<< 'Wonder Woman'

wonderWoman.realName = 'Diana Prince';
<< 'Diana Prince'
```

我们可以直接混入一个对象字面量，一次性添加这两个属性：

```
mixin(wonderWoman,{ name: 'Wonder Woman', realName: 'Diana Prince' });

wonderWoman.change()
<< 'Diana Prince goes into a phone box and comes out as Wonder Woman'
```

## 使用 Mixin 创建 copy() 函数

mixin() 函数的另一个用途是创建一个 copy() 方法，可用于制作对象的精确深拷贝：

```
function copy(target) {
const object = Object.create(Object.getPrototypeOf(target));
mixin(object,target);
return object;
}
```

copy 函数也接受一个名为 target 的参数，即要复制的对象。我们首先要做的是基于要复制的对象的原型创建一个新对象。

然后使用 mixin() 函数将对象的所有属性和方法添加到这个新对象中，从而有效地制作其自身的精确副本。

现在我们可以使用这个函数来制作对象的精确副本，下面通过克隆 superman 对象来演示：

```
const bizarro = copy(superman);
bizarro.name = 'Bizarro';
<< 'Bizarro';
bizarro.realName = 'Subject B-O';
<< 'Subject B-O'
bizarro.change()
<< 'Subject B-O goes into a phone box and comes out as Bizarro!'
```

请注意，这是一个深拷贝，不是按引用复制，因此对 superman 或 bizarro 对象的后续更改不会影响另一个对象。

## 工厂函数

我们的 copy() 函数现在可以用于为超级英雄创建工厂函数。工厂函数是可用于返回对象的函数。

我们的工厂函数将基于 Superhuman 对象：

```
function createSuperhuman(...mixins) {
const object = copy(Superhuman);
return mixin(object, ...mixins);
}
```

这使用我们的 copy() 函数来复制 Superhuman 对象，然后使用 mixin() 函数来增强作为参数提供的任何对象的任何属性和方法。这些属性和方法会覆盖 Superhuman 对象的任何默认属性。这允许我们将初始化对象字面量作为参数提供：

```
const hulk = createSuperhuman({name: 'Hulk', realName: 'Bruce Banner'});

hulk.change()
<< 'Bruce Banner goes into a phone box and comes out as Hulk!'
```

createSuperhuman() 函数是一个工厂函数的示例，现在可以用于根据需要创建任意数量的 superhuman 对象。

## 使用 Mixin 函数添加模块化功能

继承允许我们通过从其他对象继承属性和方法来向对象添加功能。虽然这很有用，但创建继承链有时是不可取的——有时我们只想添加属性和方法，而不将两个对象链接在一起。mixin() 函数允许我们将属性和方法封装在一个对象中，然后将它们添加到其他对象中，而无需创建继承链的开销。

思考原型继承与从 mixin 对象继承之间区别的一种方法是考虑对象“是”某物还是“拥有”某物。例如，坦克是一辆车辆，因此它可能从 Vehicle 原型继承。坦克还有一把枪，因此可以使用枪 mixin 对象来添加此功能。这为我们提供了额外的灵活性，因为其他对象也可能使用枪，但不是车辆，例如士兵对象。士兵对象可能从 Human 原型继承，并且也拥有枪 mixin。

我们可以利用这个想法为之前使用的超级英雄对象添加超能力。所有超级英雄都是超人类，因此它们从 Superhuman 原型继承了任何共同特征。但它们也有超能力，每个超级英雄都有不同的能力组合。这是 mixin 对象的完美用例：我们可以创建一些超能力 mixin 对象，然后根据需要将它们添加到任何超级英雄对象中。

以下是一些超能力 mixin 对象的示例：

```
const flight = {
  fly() {
    console.log(`Up, up and away! ${this.name} soars through the air!`);
    return this;
  }
}

const superSpeed = {
  move() {
    console.log(`${this.name} can move faster than a speeding bullet!`);
    return this;
  }
}

const xRayVision = {
  xray() {
    console.log(`${this.name} can see right through you!`);
    return this;
  }
}
```

上面的每个 mixin 都有 `this` 作为返回值——你将在本章稍后看到原因！

现在我们可以使用 `mixin()` 函数以模块化的方式将相关超能力添加到每个对象中：

```
mixin(superman, flight, superSpeed, xRayVision);
mixin(wonderWoman, flight, superSpeed);
```

现在我们可以看到它们获得了一些额外的方法：

```
superman.xray();
<< 'Superman can see right through you!'
wonderWoman.fly();
<< 'Up, up and away! Wonder Woman soars through the air!'
```

我们还可以将 mixins 作为参数添加到我们之前创建的 createSuperhuman() 工厂函数中，以从一开始就创建一个具有所有相关方法的超级英雄对象：

```
const flash = createSuperhuman({ name: 'Flash', realName: 'Barry Allen' }, superSpeed);
```

在一次赋值中，我们创建了一个超级英雄对象，它继承了 Superhuman 对象的所有默认属性，具有正确的名称详细信息和任何相关能力：

```
flash.change()
<< 'Barry Allen goes into a phone box and comes out as Flash!'
flash.move()
<< Flash can move faster than a speeding bullet!
```

### 链式函数

如果一个方法返回 this，则可以将其方法链接在一起，形成一系列一个接一个调用的方法调用。例如，superman 对象可以一次调用所有三个超能力方法：

```
superman.fly().move().xray();
<< Up, up and away! Superman soars through the air!
Superman can move faster than a speeding bullet!
Superman can see right through you!
```

这是许多 JavaScript 库常用的技术，最著名的是 jQuery。它通过将多个方法调用保留在同一行来帮助使代码更简洁，并且通过一些巧妙的方法命名，可以使调用读起来几乎像一个句子；我们在第 10 章中使用的 Jest 测试库也利用了这一点。

这种技术的一个重大缺点是它可能使代码更难以调试。如果错误报告为发生在某一行，则无法知道是哪个方法导致了错误，因为该行上有多个方法调用。

值得牢记的是，如果一个方法没有有意义的返回值，那么它不妨返回 this，以便可以进行链式调用。

### 绑定 this

我们之前看到，this 的值指向调用方法的对象。它允许我们创建引用特定对象特定属性的通用方法。当函数嵌套在另一个函数内部时，要注意某个问题，这在对象中使用方法时经常会发生，尤其是接受回调函数的方法。问题是 this 的值丢失了其作用域，并在嵌套函数内部指向全局对象，如本示例所示：



superman.friends = [batman,wonderWoman,aquaman]

superman.findFriends = function(){
this.friends.forEach(function(friend) {
console.log('${friend.name} is friends with ${this.name}');
});
};

superman.findFriends()
<< Batman is friends with undefined
Wonder Woman is friends with undefined
Aquaman is friends with undefined

findFriends() 方法无法产生预期输出，因为 this.name 实际上引用的是全局 window 对象的 name 属性，其值为 undefined。

解决这个问题有几种方法。

## 使用 that = this

一种常见的解决方案是在嵌套函数之前将变量 that 设置为等于 this，并在嵌套函数中引用 that 而不是 this。下面是使用 that 的示例：

```
superman.findFriends = function(){
const that = this;
this.friends.forEach(function(friend) {
console.log('${friend.name} is friends with ${that.name}');
});
};

superman.findFriends();
<< Batman is friends with Superman
Wonder Woman is friends with Superman
Aquaman is friends with Superman
```

你可能还会看到使用 self 或 _this 以同样的方式来维持作用域。

## 使用 bind(this)

bind() 方法是所有函数都有的方法，用于设置函数中 this 的值。如果在 this 仍在作用域内时将其作为参数传递给 bind()，则嵌套函数内对 this 的任何引用都将绑定到调用原始方法的对象：

```
superman.findFriends = function() {
  this.friends.forEach(function(friend) {
    console.log(`${friend.name} is friends with ${this.name}`);
  }).bind(this));
}

superman.findFriends();
<< Batman is friends with Superman
Wonder Woman is friends with Superman
Wonder Woman is friends with Superman
Aquaman is friends with Superman
```

## 使用 for-of 代替 forEach()

ES6 为数组引入了 for-of 语法，这不需要使用嵌套函数，因此 this 仍绑定到 superman 对象：

```
superman.findFriends = function() {
  for(const friend of this.friends) {
    console.log(`${friend.name} is friends with ${this.name}`);
  };
}

superman.findFriends();
<< Batman is friends with Superman
```

## 使用箭头函数

箭头函数在 ES6 中引入，使用它们的一个优势是它们没有自己的 this 上下文，因此 this 仍绑定到发起函数调用的原始对象：

```
superman.findFriends = function() {
  this.friends.forEach((friend) => {
    console.log(`${friend.name} is friends with ${this.name}`);
  });
};

superman.findFriends();
<< Batman is friends with Superman
Wonder Woman is friends with Superman
Aquaman is friends with Superman
```

因此，在回调中需要匿名函数时应使用箭头函数（而且它们敲起来也更少！）

## 从原型借用方法

可以从对象借用方法，而无需继承其所有属性和方法。这是通过引用想要借用的函数来实现的（即不带括号，以免被调用）。

例如，batman 对象没有 superman 对象拥有的任何超能力方法，但我们可以创建对它们的引用，然后由另一个对象使用。例如，我们可以通过引用 superman 对象的 fly 方法来创建一个 fly() 函数：

```
const fly = superman.fly;
```

现在可以使用所有函数都有的 call 方法在另一个对象上调用此方法，我们在第 11 章中学习过：

```
fly.call(batman);
<< Up, up and away! Batman soars through the air!
```

### 借用数组方法

借用方法最常见的用途之一是在 ES5 中从数组借用方法。JavaScript 中有许多类数组对象，例如函数中可用的 arguments 对象，以及许多 DOM 方法返回的节点列表。它们表现得像数组，但缺少数组拥有的许多方法——如果它们有这些方法通常会很方便。

例如，arguments 对象可以通过赋值一个指向它的变量来使用 Array 构造函数原型上的 slice() 方法：

```
const slice = Array.prototype.slice;
```

然后可以使用 call() 方法在 arguments 对象上调用此方法：

```
slice.call(arguments, 1, 3);
```

call() 方法将要应用函数的对象作为其第一个参数，然后是通常的参数。

该方法也可以直接从数组字面量借用，如下所示：

```
[].slice.call(arguments, 1, 3)
```

可以使用不带参数的 slice() 方法将类数组对象有效地转换为数组：

```
const argumentsArray = Array.prototype.slice.call(arguments);
```

这将把 arguments 对象作为数组返回（因为 slice() 方法返回一个数组）。

从 ES6 开始，大多数这些技术都不再需要，因为可以使用 Array.from() 方法将类数组对象转换为数组：

```
const argumentsArray = Array.from(arguments);
```

或者，可以使用展开运算符轻松地将类数组对象转换为数组，如下所示：

```
const argumentsArray = [...arguments];
```

你在实际项目中仍然会看到大量使用“数组方法借用”技术，转译器也使用这些技术来复制 ES6 功能。

## 组合优于继承

面向对象编程有很多好处，但继承也带来了一些问题。

本章前面我们创建了一个 Turtle 类，然后扩展该类创建了一个名为 ninjaTurtle 的子类。但是 ninjaTurtle 类应该是 Turtle 类的子类还是 Ninja 类的子类？有些语言使用多重继承（虽然 JavaScript 不是其中之一），但这可能带来的问题比解决的问题更多。

“大猩猩香蕉”问题发生在你需要一个对象的方法，因此从该对象继承时。这个名字来自 Erlang 编程语言创建者 Joe Armstrong 的一句名言：

> 你想要一根香蕉，但你得到的是一只拿着香蕉和整个丛林的大猩猩。

他描述的问题是，如果一个对象需要 Gorilla 类所属的 banana() 方法，你必须继承整个类才能访问该方法。但是，除了你想要的方法之外，对象还会继承许多不需要的其他属性和方法，导致其变得不必要地臃肿。

一种旨在解决这些问题的设计模式是使用“组合优于继承”。这种方法主张创建描述单个任务或行为的小对象，并将其用作更复杂对象的构建块。这与我们在上一章中讨论的纯函数的想法类似。这些单任务对象更易于测试和维护，可以使用 mixin 函数组合在一起，以创建更复杂的对象。组合优于继承将对象视为相互组合以构成其他对象的构建块，而不是彼此层叠的单体结构的类。

如果你确实决定使用类，建议将其做得“精简”——即不要拥有太多属性和方法。创建类时的另一个良好做法是保持继承链简短。如果你有很长的继承链，这些链末端的对象通常最终会充斥着不需要的属性和方法。如果链中的任何对象需要更改，这也会造成问题，因为这些更改也会影响链中的其他对象。一个好的经验法则是只继承一次，将继承链保持在仅两个对象，这样排查任何问题都容易得多。

如果你想使用类中的某个特定方法，但它拥有许多你不需要的属性和方法，那么最好只是借用



而不是方法，正如我们在上一节中所见。所以，与其继承整个 Gorilla 类，不如从 Gorilla 类中借用 banana 方法！

```
banana = Gorilla.prototype.banana;
```

更好的方法是将 banana() 方法移动到一个单独的对象中，然后将其作为 mixin 添加到 Gorilla 类以及任何其他需要它的对象中。

作者（也是全能的 JavaScript 天才）Eric Elliot 关于这一点⁴ 有很多值得一读的内容。

## Quiz Ninja 项目

在本章中，我们将对测验游戏的用户界面进行重大更改。我们将不再使用文本输入来回答问题，而是提供三个选项，玩家可以通过单击答案来选择。这涉及到目前为止对代码所做的最大更改，所以让我们开始吧。

我们要做的第一件事是更新 index.html 文件，用一个空的 <div> 元素替换表单。它仍然会有一个 ID 为 response，因为我们将把包含玩家可点击答案的按钮放在这里：

```
<div id='response'></div>
```

然后我们需要从 view 对象中删除表单辅助方法。可以删除 view.resetForm() 方法，以及在 view.setup() 方法中对它的调用。需要删除以下代码：

```
resetForm(){
    this.response.answer.value = '';
    this.response.answer.focus();
}
```

```
// ... inside setup()
this.resetForm();
```

我们还可以从 main.js 的末尾删除这一行，因为我们不再需要在游戏开始时隐藏表单：

```
view.hide(view.response);
```

接下来我们需要将 ask() 函数更新为如下内容：

```
ask(name){
console.log('ask() invoked');
if(this.questions.length > 2) {
shuffle(this.questions);
this.question = this.questions.pop();
const options = [this.questions[0].realName,
this.questions[1].realName, this.question.realName];
shuffle(options);
const question = 'What is ${this.question.name}'s real name}';
view.render(view.question,question);
view.render(view.response,view.buttons(options));
} else {
this.gameOver();
}
}
```

首先，这需要检查 quiz.questions.length 属性是否大于 2，而不是 0，因为我们需要在问题数组中至少有三个可能的选项，才能提出问题并呈现三个可能的答案。然后我们像以前一样打乱问题数组并选择一个问题。

下一部分涉及选择我们将呈现给玩家的三个选项。这些选项被放置在一个名为 options 的数组中。显然，其中一个选项必须是正确答案，即 this.question.realName。其他两个选项只是打乱数组中的第一个和第二个元素。由于我们打乱数组是为了随机选择一个问题，这意味着每次选择选项时，前两个元素也会不同。现在需要显示这些选项，因此我们需要使用 view.render() 方法，尽管我们需要使用名为 view.buttons() 的辅助方法来创建要呈现的 HTML。将以下代码添加到 view 对象中：

```
buttons(array){
 return array.map(value =>
 `<button>${value}</button>` ).join('');
 }
```

该方法接受一个数组作为参数，然后使用 map() 方法将数组中的每个值用 HTML <button> 标签包围。然后它将数组的每个元素连接起来，生成一个 HTML 字符串。例如，如果将数组 [ 'Clark Kent' , 'Bruce Wayne' , 'Diana Prince' ] 作为参数传递给该函数，它将返回以下 HTML 字符串：

```
<button>Clark Kent</button> <button>Bruce Wayne</button> <button>Diana Prince</button>
```

然后可以将其作为 view.render() 方法的参数，用于在 response <div> 中显示按钮列表。

当玩家单击其中一个按钮时，答案将被提交。这意味着我们需要将事件监听器更改为在 click 事件上触发，而不是 submit 事件。将 main.js 底部的代码更改为以下内容：

```
view.response.addEventListener('click', (event) => game.check(event, false));
```

它仍然会调用 game.check() 方法，但仅当玩家单击 "response" <div> 内的按钮时才会调用。

我们还需要更新 game.check() 方法，以考虑到玩家的响应来自单击按钮而不是提交表单。更新函数定义，使其如下所示：

```
check(event){
    console.log('check(event) invoked');
    const response = event.target.textContent;
    const answer = this.question.realName;
    if(response == answer){
        view.render(view.result,'Correct!',{'class':'correct'});
        this.score++;
    }
    view.render(view.score,this.score);
    view.render(view.result,'Wrong! The correct answer was ${answer}','{'class':'wrong'});
    this.ask();
}
```

我们已删除 event.preventDefault() 行，因为不再需要它，因为我们不使用表单来提交答案。我们还需要在方法末尾删除对 view.resetForm() 的调用。由于我们不使用表单，因此不需要重置它。response 变量需要更新以指向按钮元素内包含的文本，该文本存储在 event.target.textContent 中。然后我们可以使用它来将玩家的响应与实际答案进行比较。

最后，我们可能应该更新包含问题的 quiz 对象，使其包含更多问题，因为只有三个问题时，游戏结束前只能进行一轮：

```
const quiz = [
    { name: "Superman",realName: "Clark Kent" },
    { name: "Wonder Woman",realName: "Diana Prince" },
    { name: "Batman",realName: "Bruce Wayne" },
    { name: "The Hulk",realName: "Bruce Banner" },
    { name: "Spider-man",realName: "Peter Parker" },
    { name: "Cyclops",realName: "Scott Summers" }
];
```

你可以添加一些额外的问题，拥有超过三个选项会让游戏更有趣！

尝试在浏览器中打开 index.html 来玩这个测验。提供玩家可以选择的选项，无需输入即可让游戏更容易玩：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_524_0.png)

12-3. 测验中的多选选项

你可以在 CodePen⁵ 上查看实时示例。

## 章节总结

- 面向对象编程（OOP）是一种使用封装自身属性和方法的对象进行编程的方式。
- OOP 的主要概念是封装、多态和继承。
- 构造函数可用于创建对象实例。
- ES6 引入了使用 `class` 关键字的类声明。这些可以用来替代构造函数。
- 在构造函数或类声明中，关键字 `this` 指的是函数返回的对象。
- 类或构造函数的所有实例都继承其原型的所有属性和方法。
- 原型是动态的，因此可以向现有实例添加新属性和方法。
- 原型链用于查找可用方法。如果对象缺少某个方法，JavaScript 将检查其原型是否有该方法。如果没有，它将检查该函数的原型，直到找到该方法或到达 `Object` 构造函数。
- 可以通过使用 `const` 定义变量并在构造函数内部定义函数来创建私有属性和方法。这些可以使用 getter 和 setter 函数公开。
- 猴子补丁是通过扩展内置对象的原型来向其添加方法的过程。应谨慎进行，因为这可能会导致内置对象工作方式出现意外行为。
- mixin 方法可用于在不创建继承链的情况下从其他对象添加属性和方法。
- 如果方法返回对 `this` 的引用，则可以将它们链接在一起并按顺序调用。





- 多态允许对象用更具体的实现覆盖共享方法。

- 嵌套函数内部不会保留 `this` 的值，这可能会导致错误。可以通过使用 `that = this`、使用 `bind(this)` 方法以及使用箭头函数来解决这个问题。

- 方法可以从其他对象借用。

- 组合优于继承是一种设计模式，其中对象由“基础模块”对象组成，而不是从父类继承所有属性和方法。

在下一章中，我们将探讨如何使用 JavaScript 发送和接收数据。

# 第 13 章

## Ajax

Ajax 是一种允许网页与服务器异步通信的技术，它可以在不重新加载页面的情况下动态更新网页。这使得数据可以在后台发送和接收，网页的部分内容可以响应用户事件进行更新，而程序的其余部分继续运行。

Ajax 的使用彻底改变了网站的工作方式，并开启了 Web 应用程序的新时代。网页不再是静态的，而是动态应用程序。

在本章中，我们将介绍以下主题：

- 客户端和服务器
- Ajax 简史
- 使用 Fetch API 与服务器通信
- 使用 Ajax 接收数据
- 使用 Ajax 发送数据
- 表单数据
- 我们的项目 — 使用 Ajax 获取问题

### 客户端和服务器

称为互联网的计算机网络可以分为两部分：客户端和服务器。客户端（例如 Web 浏览器）会向服务器请求资源（通常是网页），服务器处理请求并将响应发送回客户端。

JavaScript 最初被设计为客户端脚本语言，这意味着它在浏览器中本地运行，为从服务器返回的网页添加动态功能。Ajax 允许 JavaScript 代表客户端向服务器请求资源。请求的资源通常是 JSON 数据或小段文本或 HTML，而不是整个网页。

因此，使用 Ajax 请求时需要服务器。通常这涉及使用服务器端语言，例如 PHP、Ruby、Node.js 或 .NET 来提供 Ajax 请求后的数据响应（通常来自后端数据库）。要练习使用 Ajax，您可以在自己的计算机上设置本地开发服务器，也可以从使用跨源资源共享（CORS）的外部网站请求文件，以避免浏览器强制执行的同源策略。本章中的所有示例都可以在不设置本地开发服务器的情况下运行，但如果您打算进行大量 Ajax 或服务器端开发，则值得研究一下。

### 同源策略

浏览器中的同源策略会阻止所有来自与发起请求的页面不同的域的请求。所有现代浏览器都强制执行此策略，目的是防止来自外部源的任何恶意 JavaScript 运行。问题是，许多网站的 API 依赖于跨域传输数据。

跨源资源共享（**CORS**）是解决此问题的方案，因为它允许从原始域之外的另一个网站请求资源。CORS 标准通过使用 HTTP 头来指示哪些域可以接收数据来工作。网站可以在其头中包含必要信息，以允许外部站点访问其 API 数据。大多数现代浏览器都支持此方法并遵守头中指定的限制。

### Ajax 简史

当万维网刚开始时，网页包含静态内容。对页面内容的任何更改都需要完全重新加载页面，通常会导致在加载新页面时屏幕变空。请记住，这是 20 世纪 90 年代，当时拨号调制解调器是常态。

1999 年，Microsoft 在 Internet Explorer 5 中实现了 XMLHTTP ActiveX 控件。它最初是为 Outlook Web 客户端开发的，并允许使用 JavaScript 在后台异步发送数据。其他浏览器也实现了这种技术，尽管它仍然是一个相对不为人知的功能，并且很少被使用。

当 Google 分别在 2004 年和 2005 年推出 Gmail 和 Google Maps 时，异步加载技术开始受到关注。这些 Web 应用程序使用异步加载技术来增强用户体验，无需完全刷新即可更改页面的部分内容。这使它们具有更加灵敏和响应迅速的特性，感觉更像桌面应用程序。

“Ajax” 这一术语由 杰西·詹姆斯·加雷特 于 2005 年在文章“Ajax: Web 应用程序的新方法”中提出，他文中提到了 Google 在其最近的 Web 应用程序中使用的技术。Ajax 是一个简洁的缩写，指代所使用过程的不同部分：异步 JavaScript 和 XML：

### 异步

发送数据请求时，程序不必停止等待响应。它可以继续运行，等待在收到响应时触发事件。通过使用回调来管理此过程，程序能够以高效的方式运行，避免在数据来回传输时出现滞后。

### JavaScript

JavaScript 一直被视为前端语言，不用于与服务器通信。Ajax 使 JavaScript 能够向服务器发送请求并接收响应，从而允许内容实时更新。

### XML

最初提出 Ajax 术语时，XML 文档常用于返回数据。可以发送多种不同类型的数据，但如今 Ajax 中最常用的无疑是 JSON，它比 XML 更轻量且更易于解析。（尽管它从未真正流行起来，MAjax 这一术语有时用于描述该技术。）JSON 还具有原生在 JavaScript 中受支持的优势，因此您可以处理 JavaScript 对象，而无需使用 DOM 方法解析 XML 文件。

加雷特的文章发表后，Ajax 的使用真正开始普及。现在用户可以在不刷新页面的情况下看到网页上的新内容。购物篮可以在后台更新，页面部分内容可以无缝加载，照片库可以动态加载图像。

今天，当需要部分网页更新时，不使用 Ajax 已属罕见。公共 API 使用量的激增也意味着 Ajax 比以往任何时候都更多地用于在网站之间来回传输数据。

### API

应用程序编程接口（API）是一组方法，允许外部访问另一个程序或服务。许多网站通过公共 API 允许对其数据进行受控访问。这意味着开发人员能够与数据交互并创建第三方服务的混搭。例如，天气网站可能有一个 API，提供返回给定位置天气信息的方法，例如温度、风速等。然后可以使用这些信息在网页上显示本地天气数据。API 返回的信息通常序列化为 JSON。由于数据由外部站点提供，必须启用 CORS 才能访问 API 中的信息。某些服务可能还需要身份验证才能访问其 API。

### Fetch API

XMLHttpRequest 对象最终由 WHATWG 和 W3C 作为 HTML5 规范的一部分进行标准化，尽管它多年前最初由 Microsoft 实现，并且已在大多数浏览器中可用。

此后，它已被 Fetch API 取代，Fetch API 当前是跨网络异步请求和发送数据的现行标准。Fetch API 使用 Promise 避免回调地狱，还简化了在使用 XMLHttpRequest 对象时变得繁琐的许多概念。

我们将首先了解 Fetch API 的工作原理及其使用的不同接口。之后，我们将构建一个页面来演示我们所探讨的想法。

### 基本用法

Fetch API 提供一个全局 fetch() 方法，只有一个必需参数，即您要获取的资源的 URL。一个非常基本的示例如下所示：

```
fetch('https://example.com/data')
.then( // code that handles the response )
```



.catch( // code that runs if the server returns an error )

可以看到，fetch() 方法返回一个 promise，该 promise 会解析为作为参数提供的 URL 返回的响应。在上面的示例中，当从 URL https://example.com/data 接收到响应时，promise 将被解析。因为它是一个 promise，我们也可以在末尾使用 catch 语句来处理可能发生的任何错误。

## Response Interface

Fetch API 引入了 Response 接口，用于处理 promise 完成时返回的对象。Response 对象拥有多个属性和方法，使我们能够有效地处理响应。

例如，每个响应对象都有一个 ok 属性，用于检查响应是否成功。这基于 HTTP 状态码 3，可以使用 status 属性访问。如果响应成功，这通常是 200；如果创建了资源，则是 201；如果请求成功但未返回内容，则是 204。如果 status 属性在 200 到 299 之间，ok 属性将返回 true。我们需要手动检查这种情况，因为 promise 仅在发生网络错误时才会被拒绝，而不是类似“404 页面未找到错误”的情况，在 promise 方面，这仍被视为成功的请求。

这意味着我们可以使用 if 块来检查请求是否成功，否则抛出错误：

```
const url = 'https://example.com/data';

fetch(url)
  .then((response) => {
    if(response.ok) {
      return response;
    }
  }
throw Error(response.statusText);
})
.then( response => // do something with response )
.catch( error => console.log('There was an error!' ) )
```

3. http://en.wikipedia.org/wiki/List_of_HTTP_status_codes

## Redirects

redirect() 方法可用于重定向到另一个 URL。它会创建一个新的 promise，该 promise 解析为重定向 URL 的响应。

以下是重定向响应 promise 如何被解析的示例：

```
fetch(url)
.then( response => response.redirect(newURL)); // redirects to another URL
.then( // do something else )
.catch( error => console.log('There was an error: ', error))
```

目前，任何浏览器都不支持 redirect() 方法。

## Text Responses

text() 方法从响应中获取一个文本流，将其读取完毕，然后返回一个 promise，该 promise 解析为一个 USVString 对象，在 JavaScript 中可以将其视为字符串。

以下是文本响应 promise 如何被解析的示例：

```
fetch(url)
.then( response => response.text() ); // transforms the text stream into a JavaScript string
.then( text => console.log(text) )
.catch( error => console.log('There was an error: ', error))
```

在此示例中，promise 解析后，我们使用 string() 方法返回一个 promise，该 promise 解析为返回文本的字符串表示。在下一条语句中，我们获取 promise 的结果，并使用 console.log() 在控制台中显示文本。

## File Responses

blob() 方法用于读取原始数据文件，例如图像或电子表格。读取完整个文件后，它会返回一个包含 blob 对象的 promise。

以下是文件响应 promise 如何被解析的示例：

```
fetch(url)
.then( response => response.blob() ); // transforms the data into a blob object
.then( blob => console.log(blob.type) )
.catch( error => console.log('There was an error: ', error))
```

此示例与上面的文本示例类似，但我们使用 blob() 方法返回一个 blob 对象。然后，我们使用 type 属性记录 MIME 类型，以查看收到的文件类型。

## JSON Responses

JSON 可能是 AJAX 响应中最常见的格式。json() 方法用于处理这些响应，它将 JSON 数据流转换为一个解析为 JavaScript 对象的 promise。

以下是 JSON 响应 promise 如何被解析的示例：

```
fetch(url)
.then( response => response.json() ); // transforms the JSON data into a JavaScript object
.then( data => console.log(Object.entries(data)) )
.catch( error => console.log('There was an error: ', error))
```

同样，这与之前的示例非常相似，区别在于此响应返回一些 JSON 数据，随后将其解析为 JavaScript 对象。这意味着我们可以使用 JavaScript 操作该对象。在下面的示例中，Object.entries() 方法用于查看返回对象中的键值对。

## Creating Response Objects

尽管大多数时候你处理的是来自你发起的请求的响应对象，但你也可以使用构造函数创建自己的响应对象：

```
const response = new Response( 'Hello!', {
  ok: true,
  status: 200,
  statusText: 'OK',
  type: 'cors',
  url: '/api'
});
```

第一个参数是要返回的数据（例如文本流、文件或 JSON 数据）。第二个参数是一个对象，可用于为上面列出的任何属性提供值。

如果你正在创建需要发送响应的 API，或者需要为测试目的发送虚拟响应，这些将非常有用。

## Request Interface

通过将 Request 对象作为参数提供，我们可以对正在发出的请求进行更精细的控制。这允许设置多个关于请求的选项。

Request 对象使用 Request() 构造函数创建，包含以下属性：

- url – 请求资源的 URL（必需的唯一属性）。
- method – 指定请求应使用哪种 HTTP 方法的字符串。默认值为 GET。
- headers – 这是一个 Headers 对象（参见后续章节），提供请求头的详细信息。
- mode – 允许你指定是否使用 CORS。默认启用 CORS。
- cache – 允许你指定请求如何使用浏览器缓存。例如，你可以指定请求资源并用结果更新缓存，或者强制仅在缓存中查找资源。
- credentials – 允许你指定是否应随请求发送 cookie。
- redirect – 指定如果响应返回重定向时应如何处理。有三个值可选："follow"（跟随重定向）、"error"（抛出错误）或 "manual"（用户必须点击链接以跟随重定向）。

## Hypertext Transfer Protocol

Web 建立在超文本传输协议（HTTP）之上。当客户端（通常是浏览器）向服务器发出请求时，请求中包含要使用的 HTTP 动词的信息。HTTP 动词（也称为 HTTP 方法）是 HTTP 用来告知服务器正在进行何种类型请求的方式，这随后决定了服务器将如何处理该请求。

在处理 Web 上的资源时，最常用的五个动词是：

- GET 请求，用于检索资源
- POST 请求，通常用于创建资源，但实际上可以执行任何任务
- PUT 请求用于 upsert，即插入资源或完全更新资源
- PATCH 请求，用于对资源进行部分更新
- DELETE 请求，用于删除资源

默认情况下，网页中的链接会发出 GET 请求。表单默认也使用 GET 请求提交，但通常会使用 POST 请求。如果你有兴趣了解更多，Rob Miller 有一篇出色的博客文章详细解释了每个动词。

使用构造函数创建新的 Request 对象。示例如下所示：

```
const request = new Request('https://example.com/data', {
  method: 'GET',
}
```

4. https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
5. https://rob.me.uk/web-development/2013/09/20/http-verbs.html





```
mode: 'cors',
redirect: 'follow',
cache: 'no-cache'
});
```

url 属性是第一个参数，且为必填项。第二个参数是一个由上述列出的其他属性组成的对象。

一旦将 Request 对象赋值给变量，就可以将其作为 fetch() 方法的参数使用：

```
fetch(request)
.then( // do something with the response )
.catch( // handle any errors)
```

或者，您可以直接将 URL 和对象作为 fetch() 方法的参数传入，而无需创建 Request 对象：

```
fetch('https://example.com/data', {
method: 'GET',
mode: 'cors',
redirect: 'follow',
cache: 'no-cache'
}).then( // do something with the response )
.catch( // handle any errors)
```

## Headers 接口

HTTP 标头用于传递有关请求或响应的任何其他信息。标头中通常包含的信息包括资源的文件类型、cookie 信息、身份验证信息以及资源上次修改的时间。

Fetch API 引入了 `Headers` 接口，可用于创建 Headers 对象，然后可将其作为 Request 和 Response 对象的属性添加。

使用构造函数创建新的 Headers 实例，如以下示例所示：

```
const headers = new Headers();
```

构造函数可以提供一个可选参数，其中包含任何初始标头值：

```
const headers = new Headers({ 'Content-Type': 'text/plain',
  'Accept-Charset': 'utf-8', 'Accept-Encoding': 'gzip,deflate'
})
```

Headers 对象包含以下属性和方法，可用于访问标头信息以及编辑标头信息。

- has() – 可用于检查 headers 对象是否包含作为参数提供的标头。

  例如：

  ```
  headers.has('Content-Type');
  << true
  ```

- get() - 返回作为参数提供的标头的值

  例如：

  ```
  headers.get('Content-Type');
  << 'text/plain'
  ```

- set() – 可用于设置已存在标头的值，或者如果标头不存在，则使用作为参数提供的值创建一个新标头。

  例如：

  ```
  headers.set('Content-Type', 'application/json');
  ```

- append() – 向 headers 对象添加新标头。

  例如：

  ```
  headers.append('Accept-Encoding', 'gzip, deflate');
  ```

- delete() – 删除作为参数提供的标头。

  例如：

  ```
  headers.delete('Accept-Encoding')
  ```

- keys()、values() 和 entries() – 可用于遍历 headers 键、值或条目（键值对）的迭代器。

  例如：

  ```
  for(const entry of headers.entries()){
   console.log(entry);
   }
   << [ 'Content-Type', 'application/json' ]
  ```

## 综合示例

我们可以使用 Headers、Request 和 Response 对象来构建一个典型示例，在调用 fetch() 方法之前设置 URL、Request 和 Headers：

```
const url = 'https://example.com/data';
const headers = new Headers({ 'Content-Type': 'text/plain',
  'Accept-Charset' : 'utf-8', 'Accept-Encoding': 'gzip,deflate'
})

const request = new Request(url, {
  headers: headers
})

fetch(request)
.then(function(response) {
  if(response.ok) {
    return response;
  }
  throw Error(response.statusText);
})
.then( response => // do something with response )
.catch( error => console.log('There was an error!' ) )
```

## 接收信息

为了演示如何使用 Ajax 更新网页，我们需要设置一个演示页面。创建一个名为 ajax.html 的文件，包含以下代码：

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Ajax Example</title>
</head>
<body>
<button id='number'>Number Fact</button>
<button id='chuck'>Chuck Norris Facts</button>
<div id='output'>
Ajax response will appear here
</div>
<script src='main.js'></script>
</body>
</html>
```

这是一个标准的 HTML5 网页，包含两个按钮和一个 `<div>` 元素。每个按钮将用于发送不同类型的 Ajax 请求。一个请求纯文本，另一个从外部 API 请求 JSON 字符串。id 为 output 的 div 将是我们插入从 Ajax 请求接收到的响应的位置。

对于我们的 Ajax 请求，我们将使用几个在线 API。第一个是 NumbersAPI⁶，它以文本字符串形式返回关于随机数字的事实。第二个是 chucknorris.io⁷，它返回一个 JSON 字符串，包含关于大家最喜欢的硬汉查克·诺里斯的一个随机讽刺趣闻。

> > **并非所有这些“事实”都适合在工作场所查看**
> >
> > chucknorris.io 返回的一些“事实”可能带有轻微冒犯性并使用不当语言，请谨慎操作！

现在我们需要一个 JavaScript 文件。它应该命名为 main.js，并可以保存在与其他文件相同的目录中。首先添加以下代码：

```
const textButton = document.getElementById('number');
const apiButton = document.getElementById('chuck');
const outputDiv = document.getElementById('output');
```

这将 HTML 文件中的每个按钮分配给一个变量，以便我们稍后在文件中引用它们。

接下来，我们将一些 URL 分配给变量：

```
const textURL = 'http://numbersapi.com/random';
const apiURL = 'https://api.chucknorris.io/jokes/random';
```

最后，我们将为每个按钮分配一个事件处理程序。让我们从“数字事实”按钮开始：

```
textButton.addEventListener('click', () => {
fetch(textURL)
.then(response => {
outputDiv.innerHTML = 'Waiting for response...';
if(response.ok) {
return response;
}
})
throw Error(response.statusText);
})
.then( response => response.text() )
.then( text => outputDiv.innerText = text )
.catch( error => console.log('There was an error:', error))
},false);
```

这使用了我们之前看到的格式来构建 fetch 请求。这将返回一个解析为字符串的 promise。然后我们可以通过将其赋值给 innerText 属性，将该字符串放入 id 为 output 的 <div> 中。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_544_0.png)

13-1. 一个数字事实

现在来看看“查克·诺里斯事实”按钮：

```
apiButton.addEventListener('click', () => {
fetch(apiURL)
.then(response => {
outputDiv.innerHTML = 'Waiting for response...';
if(response.ok) {
return response;
}
throw Error(response.statusText);
})
.then(response => response.json() )
.then(data => outputDiv.innerText = data.value )
.catch(error => console.log('There was an error:', error))
}, false );
```

这与数字示例几乎相同，只不过响应返回的是 JSON，因此我们使用 json() 方法来返回一个解析为 JavaScript 对象的 promise。该对象有一个 value 属性，包含查克·诺里斯事实，因此我们再次使用 innerText 将其插入到 id 为 output 的 <div> 中。

这个示例展示了从服务器请求数据然后将其插入网页是多么容易，尽管根据返回的数据类型不同，存在一些细微差别。

### 加载动画

在之前的示例中，我们显示了一条消息来说明正在等待响应。网站通常使用加载动画（过去还用过沙漏！）来指示网站正在等待某事发生。Ajax Load8 和 Preloaders.net9 都是为您的网站创建加载动画图形的好资源。

让我们试一下。在浏览器中打开 ajax.html 并尝试按下每个按钮。您应该会看到类似下面的截图：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_545_0.png)

13-2. 查克·诺里斯“事实”

8. http://www.ajaxload.info/
9. http://preloaders.net/

## 发送信息

我们也可以使用 Ajax 发送信息。这可以是多种格式，但通常是 JSON 字符串。

为了说明这一点，我们将创建一个非常简单的待办事项列表应用程序，以 JSON 格式将有关任务的信息发送到服务器，然后接收响应以确认任务已保存在服务器上。

不幸的是，我们没有数据库来保存任务，因此不得不使用一个名为 JSONPlaceholder10 的虚拟网站。它模拟了向服务器发送 JSON 数据然后接收 JSON 响应的过程。它拥有多个假 API，可用于创建帖子、评论、相册、照片、待办事项和用户的假示例。我们将使用假待办事项 API。

要开始，请创建一个名为 todo.html 的 HTML 文档，包含以下代码：

```
<!DOCTYPE html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>To Do List</title>
</head>
<body>
<form id='todo'>
  action='https://jsonplaceholder.typicode.com/todos'
  method='POST'>
  <input type="text" name='task' placeholder='Add Task'
  <autofocus required>
  <button type='submit'>Add Task</button>
</form>
<script src='main.js'></script>
</body>
</html>
```





这是一个简单的 HTML 页面，包含一个带有文本输入元素的表单，用于添加任务，以及一个用于提交的按钮。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_547_0.png)

### 13-3. 一个简单的待办事项列表

接下来，我们需要创建一个名为 main.js 的 JavaScript 文件，并添加以下代码：

```
const form = document.forms['todo'];
form.addEventListener('submit', addTask, false);

function addTask(event) {
  event.preventDefault();
  const task = {
    userId: 1,
    title: form.task.value,
    completed: false
  };

  const data = JSON.stringify(task);
  const url = 'https://jsonplaceholder.typicode.com/todos';

  const headers = new Headers({
    'Accept': 'application/json',
    'Content-Type': 'application/json'
  });
  const request = new Request(url, {
    method: 'POST',
    headers: headers,
    body: data
  });

  fetch(request)
    .then(response => response.json())
    .then(task => console.log('Task saved with an id of ${task.id}'))
    .catch(error => console.log('There was an error:', error));
}
```

这段代码创建了一个事件监听器，首先阻止表单的默认行为，因此在单击“添加任务”按钮时不会提交表单。接着，它创建一个任务对象，其中的 title 属性来自表单中输入的内容。该对象还有一个 completed 属性，其默认值为 false。然后，使用 JSON.stringify 方法将此对象转换为 JSON 字符串，并赋值给变量 data。

之后，我们构建 Headers 和 Request 对象。因为我们发送的是 JSON，所以需要添加 'Accept': 'application/json' 和 'Content-Type': 'application/json' 头部。因为我们发送数据，需要确保请求对象的 method 属性为 POST，以便使用 POST 请求发送数据。请求对象最重要的属性是 body——这是我们要发送的数据所在的位置。这里我们使用 data 变量，以便将 JSON 发送到服务器。

然后，我们使用 fetch() 方法发送请求并处理响应。这会创建一个解析为 JSON 对象的 Promise，因此我们使用 json() 方法创建另一个解析为 JavaScript 对象的 Promise。该对象只有一个 id 属性，用于模拟成功将任务保存到数据库（因为这样会导致数据库为其分配一个 ID）。

我们可以利用这一点在控制台中记录一条消息，引用返回的 id 属性。

如果你打开 todo.html 文件，在表单中添加一个任务并提交，你应该在控制台中看到类似下面的消息。

```
<< Task saved with an id of 201
```

这模拟了任务已保存到数据库且相关数据已返回的事实。实际上，数据并未保存，ID 属性只是为了演示目的随机生成的。

> **并非真实示例**
>
> 如果这是一个正在将数据保存到实际数据库的真实网站，你可能期望返回的数据不仅仅是 id，还包括关于任务本身的更多信息，例如创建时间戳。

大多数表单都会有一个 action 属性，用于指定在不使用 Ajax 发送表单时要使用的 URL。它们还会有一个 method 属性，用于指定要使用的 HTTP 动词。这些方法作为表单对象的属性可用，因此我们可以使用这些属性来创建一个更通用的请求对象，如下所示：

```
const request = new Request(form.action, {
  method: form.method,
  headers: headers,
  body: data
});
```

## FormData

Fetch API 包含 FormData 接口，这使得使用 Ajax 提交表单信息变得容易得多。

使用构造函数创建 FormData 实例：

```
const data = new FormData();
```

如果将表单作为参数传递给此构造函数，则表单数据实例会自动序列化所有数据，准备好使用 Ajax 发送。在上一个示例中，我们根据表单中提供的数据手动创建了任务。FormData 接口有助于减少提交表单时所需的代码量。

我们可以利用这一点，通过将 main.js 更改为以下内容来减少代码量：

```
const form = document.forms['todo'];

form.addEventListener('submit', addTask, false);

function addTask(event) {
  event.preventDefault();
  const task = new FormData(form);
  const url = `http://echo.jsonest.com/id/1/title/${form.task.value}`;
  const headers = new Headers({
    'Accept': 'application/json',
    'Content-Type': 'application/json'
  });
  const request = new Request(url, {
    method: 'POST',
    mode: 'cors',
    headers: headers,
    body: JSON.stringify(task)
  });

  fetch(request)
    .then(response => response.json())
    .then(data => console.log(`${data.title} saved with an id of ${data.id}`))
    .catch(error => console.log('There was an error:', error));
}
```

在此函数中，我们使用 FormData() 构造函数创建一个新的 FormData 实例，并将表单作为参数提供。这为我们完成了创建任务对象的所有繁重工作。

也可以使用 append() 方法将数据作为键值对添加到表单数据实例中：

```
data = new FormData(); // no form provided as an argument
// creates an empty form data instance
data.append('height', 75);
```

当表单包含要上传的文件时，FormData 接口的优势就体现出来了。在过去，这是一项臭名昭著的困难任务，通常需要使用 Flash 或其他第三方浏览器插件来处理上传过程。如果表单中存在任何文件上传，FormData 实例会自动创建所需的设置，并处理所有繁重的工作。

## 活跃标准

在撰写本文时，Fetch API 被称为“活跃标准”，这意味着规范正在公开开发中。这意味着，尽管它可以使用，但随着开发人员、浏览器厂商和最终用户对其工作方式提供反馈，它仍可能发生变化。它是一项实验性技术，未来可能会添加新功能，或者某些属性和方法的语法和行为可能会发生变化。不过，不要因此却步——活跃标准通常保持相对稳定，尤其是在浏览器引擎中实现之后。大多数浏览器的最新版本已经支持它（除了 Internet Explorer 之外，全部支持），但在生产环境中使用之前，你应该检查支持程度。通过使用它，你正在帮助制定未来的标准。只要确保你跟上当前规范的更新即可。

如果你不想走在前沿，可以考虑使用库来处理 Ajax 请求。这种方法的优点是，库会在幕后处理任何实现细节——如果支持，它会使用最新的方法（例如 fetch API），如果需要，则回退到使用旧方法。

jQuery 库是一个不错的选择——它具有通用的 ajax() 方法，可用于与 fetch() 方法非常相似的方式。例如，如果你想从 number API 获取数据，可以使用以下代码：

```
$.ajax('http://numbersapi.com/random')
.done(text => outputDiv.innerHTML = text);
```

## Quiz Ninja 项目

我们可以使用 Ajax 从服务器获取问题，而不是将它们保存在 JavaScript 文件中的一个对象里。首先，我们需要删除 main.js 文件开头 quiz 变量中存储的对象数组，并将信息转移到一个单独的文件中。此信息已以 JSON 格式保存在 SitePoint 的 S3 账户中，可在以下 URL 找到（它还包含比我们迄今使用的三个问题多得多的问题）：http://spbooks.github.io/questions.json

要访问此 JSON 数据，请使用 Fetch API。将以下代码添加到文件顶部：

```
const url = 'http://spbooks.github.io/questions.json';

fetch(url)
.then(res => res.json())
.then(quiz => {
  view.start.addEventListener('click', () =>
    game.start(quiz.questions, false);
});
```



view.response.addEventListener('click', (event) =>
  game.check(event, false);
});

首先，我们创建一个名为 url 的变量来存储对 URL 的引用。然后我们使用 Fetch API，它会返回一个 promise。如果成功，则使用 json() 方法，该方法将数据作为 JavaScript 对象返回。如果成功，则注册最初位于文件末尾的两个事件处理程序（这些需要从文件末尾删除）。这意味着在数据加载完成之前，开始按钮将无法工作。

文件中的其他内容保持不变。将测验数据保存在单独的文件中，并使用 Ajax 加载，这很有好处，因为它将问题数据与实际应用程序逻辑分开。这意味着在一个地方编辑要容易得多。这也意味着我们可能会创建许多不同的 JSON 测验文件，这些文件可以链接，从而可以玩各种不同的测验。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_554_0.png)

### 13-4. Ajaxed 测验忍者

您可以在 CodePen^11 上查看实时示例。

## 章节摘要

- Ajax 是一种在后台异步发送和接收数据的技术。
- 数据可以以多种形式发送，但通常是 JSON。
- Ajax 可用于进行部分页面更新，而无需执行完整页面重新加载。

11. https://codepen.io/daz4126/pen/LdKby

- Ajax 可用于与外部 API 通信。
- 可以使用 Fetch API 发出 Ajax 请求。
- Response 接口允许您控制从请求接收到的响应，或创建自己的响应对象。
- Request 接口允许您创建一个包含有关正在发出的请求信息的请求对象，例如 URL 和标头。
- Headers 接口允许您创建可以添加到请求或响应对象的 HTTP 标头。
- 请求可以使用 GET 请求检索数据，或使用 POST 请求发送数据。
- FormData 接口使从表单发送数据变得更加容易。

在下一章中，我们将了解构成 HTML5 规范一部分的一些 API，然后学习如何实现它们。

# 第 14 章

## HTML5 API

HTML5 是用于创建网页的超文本标记语言的最新版本。最新的迭代是 HTML 5.1，它终于在 2016 年 11 月成为 W3C 推荐标准。

HTML5 对 HTML 而言，就像 ES6 对 JavaScript 而言一样——它为规范添加了大量新功能。它还超越了实际的标记语言，将 CSS 和 JavaScript 等多种相关技术整合在一起。我们在第 8 章中已经看到过一些新的表单元素以及引入的验证 API。在本章中，我们将了解 HTML5 及以后版本中提供的其他一些 API。

在本章中，我们将涵盖以下主题：

- HTML5 和 JavaScript API 的发展
- data- 属性
- HTML5 API——本地存储、地理位置、Web Worker 和多媒体
- 使用 Canvas 绘制图形
- 垫片和 Polyfill —— 如何充分利用 HTML5 API，即使它们没有浏览器支持

## HTML5

W3C 计划比以前更频繁地开发 HTML5 的未来版本，使用更小的版本增量。HTML 5.1 已经成为最新标准，HTML 5.2 正在开发中。您可以在 SitePoint¹ 上阅读有关 HTML5.1 新功能以及 HTML 5.2 预期内容的更多信息。

HTML5 规范被分离为模块，允许不同功能以不同速度开发，然后在无需等待其他功能完成的情况下实现。这也意味着，当发生以前未预见的发展时，可以创建新模块来应对。模块可以处于不同的成熟度阶段，从想法到完全实现。一个有用的网站可以检查特定功能是否可用，即 Can I Use²。

您可以通过阅读 Tiffany Brown、Kerry Butters 和 Sandeep Panda 编著的 Jump Start HTML5 来了解更多有关 HTML5 标准的信息³。

1. https://www.sitepoint.com/whats-new-in-html-5-1/
2. http://caniuse.com/
3. https://www.sitepoint.com/premium/books/jump-start-html5

## data- 属性

data- 属性是一种在网页中嵌入数据的方式，使用浏览器会忽略的自定义属性。它们也是页面私有的，因此不打算由外部服务使用——它们的唯一目的是供 JavaScript 程序使用。这意味着它们非常适合添加数据，这些数据可以作为程序用来访问页面中特定元素信息的钩子。

这些属性的名称可以由开发者决定，但必须使用以下格式：

- 以 `data-` 开头。
- 仅包含小写字母、数字、连字符、点、冒号或下划线。
- 包含可选的字符串值。

示例可能如下：

```
data-powers = 'flight superSpeed'
data-rating = '5'
data-dropdown
data-user = 'DAZ'
data-max-length = '32'
```

属性中包含的信息可用于识别特定元素。例如，所有带有 `data-dropdown` 属性的元素都可以被识别为下拉菜单。属性的值也可用于筛选不同的元素。例如，我们可以找到所有 `data-rating` 值为 3 或更高的元素。

每个元素都有一个 dataset 属性，可用于访问其包含的任何 `data-` 属性。以下是一些标记示例：

```
<div id="hero" data-powers='flight superSpeed'>
Superman
</div>
```

可以使用以下代码访问 `data-powers` 属性：

```
const superman = document.getElementById('hero');
const powers = superman.dataset.powers;
// 'flight superSpeed'
```

请注意，data- 前缀被省略。要访问该属性，powers 被用作 dataset 对象的属性。如果 data- 属性的名称包含连字符，则将其替换为驼峰表示法，因此 data-max-length 将使用 dataset.maxLength 访问。

## 浏览器支持

data- 属性在现代浏览器中的支持通常非常好。即使是 Internet Explorer 8 也有部分支持！不过，一些旧浏览器无法理解 dataset 属性，但任何 data- 属性都可以使用标准 getAttribute 方法找到。因此，如果您仍然需要支持旧浏览器，之前的代码可以替换为以下代码：

```
const powers = superman.getAttribute('data-powers');
```

仅使用字符串值的限制可以通过将任何 JavaScript 对象或值编码为 JSON 字符串，然后根据需要稍后进行类型转换来克服。例如，data-max-length 的值将返回一个字符串，但可以使用以下代码轻松将其转换为数字：

```
const maxLength = Number(element.dataset.maxLength);
```

数据属性提供了一种将数据直接添加到 HTML 标记中的便捷方式，从而实现更丰富的用户体验。

## HTML5 API

HTML5 规范包含许多 API，可帮助访问硬件，例如摄像头、电池、地理位置和显卡。

硬件发展迅速，API 经常被引入，以便开发者访问和控制最新设备中出现的新功能。

在本节中，我们将了解一些在大多数现代浏览器中已得到支持的更流行的 API。但是，由于大多数 API 的性质不断变化，在使用任何 API 方法之前，使用功能检测仍然是最佳实践。

## HTML5 Web 存储

Web Storage API 在客户端计算机上提供一个键值存储，类似于使用 Cookie，但限制更少，存储容量更大，通常更易于使用。这使其非常适合存储有关用户的信息，以及存储应用程序特定的信息，这些信息随后可在未来会话中使用。

Web Storage API 与 Cookie 有一些关键区别：

- 存储的信息*不会*在每个请求时与服务器共享。
- 信息在浏览器的多个窗口中都可用（但仅当域相同时）。
- 存储容量限制远大于 Cookie 的 4KB 限制⁴。
- 存储的任何数据都不会像 Cookie 那样自动过期。这使得 Cookie 可能更适合例如每天显示一次弹出窗口等场景。

如果浏览器支持 Web Storage API，则 window 对象将有一个名为 localStorage 的属性，这是一个具有多个属性和方法的原生对象，用于存储数据。信息以键值对的形式保存，值只能是字符串。还有一个 sessionStorage 对象，其工作方式相同，尽管数据仅保存当前会话。





这里是存储信息的基本示例。要在本地保存一个值，请使用：

```
localStorage.setItem('name', 'Walter White');
```

为了说明它正在本地保存，请尝试完全关闭浏览器，重新打开它，并在控制台中输入以下代码：

```
localStorage.getItem('name');
<< "Walter White"
```

与使用 getItem() 和 setItem() 方法相比，也可以使用赋值。在下一个示例中，我们只是将 localStorage.name 引用为变量来更改其值：

```
localStorage.name = 'Heisenberg';
console.log(localStorage.name);
<< "Heisenberg";
```

要从本地存储中删除一个条目，请使用 removeItem 方法：

```
localStorage.removeItem('name');
```

或者，也可以使用 delete 运算符来完成：

```
delete localStorage.name;
```

要完全删除本地存储中存储的所有内容，请使用 clear() 方法：

```
localStorage.clear();
```

每次将值保存到本地存储时，都会触发 storage 事件。请注意，此事件仅在同一域的任何其他窗口或标签页上触发，并且仅当保存的项的值发生变化时才触发。事件监听器发送给回调函数的事件对象具有多个属性，用于提供有关更新项的信息：

- key 告诉我们更改的项的键
- newValue 告诉我们它已更改为的新值
- oldValue 告诉我们更改前的先前值
- storageArea 告诉我们它是存储在本地存储还是会话存储中。

以下代码将添加一个事件监听器，用于记录 Web Storage 中任何更改的信息（请注意，此示例无法在本地运行，因为它需要在服务器上运行）：

```
addEventListener('storage', (event) => {
  console.log('The ${event.key} was updated from ${event.oldValue} to ${event.newValue} and saved in ${event.storageArea}') }, false);
```

最初，只能保存字符串这一事实可能看起来像是一种限制，但通过使用 JSON，我们可以将任何 JavaScript 对象存储在本地存储中。例如，我们可以将在第 8 章中使用表单创建的 hero 对象保存下来，只需在 makeHero() 函数末尾添加以下代码行：

```
localStorage.setItem('superman', JSON.stringify(hero));
```

这将使用字符串 'superman' 作为键，将 hero 对象保存为 JSON 字符串。要将超级英雄检索为 JavaScript 对象：

```
superman = JSON.parse(localStorage.getItem('superman'));
```

Web Storage API 提供了一种在用户计算机上存储各种类型信息的有用方法，不受 cookie 的限制。

## 地理位置

地理位置 API 用于获取设备的地理位置。这意味着它可以用于查找用户的确切位置，然后链接到附近的地点或测量用户移动的速度。然后可以根据用户的位置或速度和旅行方向来过滤数据。这的一个示例可能是基于用户位置返回结果的搜索功能。由于隐私问题，使用此功能必须首先获得用户的许可。

如果地理位置可用，它将是我们在第 9 章中遇到的 navigator 对象的一个属性。该属性有一个名为 getCurrentPosition() 的方法，它将把一个位置对象返回给指定的回调函数，在示例中称为 youAreHere()：

```
navigator.geolocation.getCurrentPosition(youAreHere);
```

传递给 youAreHere() 函数的位置对象具有一个 coords 属性，其中包含 latitude 和 longitude 属性，它们共同给出了设备的坐标。然后可以将这些坐标与其他应用程序或 Web 服务（例如映射服务）结合使用，以获取用户的确切位置。在此示例中，我们只是显示一个警告对话框，显示用户的坐标：

```
function youAreHere(position) {
console.log('Latitude: ${position.coords.latitude}, Longitude: ${position.coords.longitude}');
}
```

位置对象还有几个其他属性，可用于查找有关设备位置和移动的信息：

- position.speed 属性以米/秒为单位返回设备的地面速度。
- position.altitude 属性返回设备相对于 WGS84⁵ 椭球体的海拔高度估计值（以米为单位），这是地球中心的标准测量值。
- position.heading 属性返回设备移动的方向。这以度为单位的方位角来衡量，从北开始顺时针计算。
- position.timestamp 属性返回记录位置信息的时间。

位置对象还具有计算测量精度的属性。这些属性可能很有用，因为有时您只需要知道用户所在的城镇或城市，而有时您可能需要知道他们的精确位置。position.accuracy 属性以米为单位返回 latitude 和 longitude 属性的精度。返回值越低，测量越准确，position.altitudeAccuracy 属性也是如此，它以米为单位返回 altitude 属性的精度。

此外，地理位置对象有一个 watchPosition() 方法，每次设备位置更新时都会调用回调函数。该方法返回一个 ID，可用于引用正在监视的位置：

```
const id = navigator.geolocation.watchPosition(youAreHere);
```

clearWatch() 方法可用于停止调用回调函数，使用监视的 ID 作为参数：

```
navigator.geolocation.clearWatch(id);
```

地理位置 API 为向网站或应用程序添加基于位置的信息提供了一个有用的接口。

## Web 工作者

我们在前面的章节中看到，JavaScript 是一种单线程语言，这意味着一次只能运行一个进程。Web 工作者允许在后台运行进程，为 JavaScript 添加并发支持。其理念是，任何可能需要很长时间的进程都在后台执行，因此网站将继续运行，而无需担心当脚本运行时间过长时出现的令人生畏的“脚本已无响应”消息，如下所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_565_0.png)

14-1. 脚本无响应

要开始使用，请使用 Worker() 构造函数创建一个新的工作者：

```
const worker = new Worker('task.js');
```

## Chrome 支持

撰写本文时，Chrome 浏览器不允许您像这样从本地文件运行工作者。一个解决方法是使用 --allow-file-access-from-files 标志启动 Chrome，或者简单地为本示例使用不同的浏览器。

如果您决定使用 --allow-file-access-from-files 标志，请确保仅将其用于开发，而不是用于日常浏览。

此函数将另一个 JavaScript 文件的名称作为参数。在示例中，这是一个名为 task.js 的文件。如果该文件存在，它将被异步下载。工作者将在文件完全下载完成后才启动。如果文件不存在，将抛出错误。

分配给构造函数的变量（在我们的示例中为 worker）现在可以用于在主程序中引用工作者。在工作者脚本（task.js）中，使用关键字 self 来引用工作者。

Web 工作者使用消息概念在主脚本和工作者脚本之间双向通信。postMessage() 方法可用于发送消息并启动工作者工作。此方法的参数可以向 Web 工作者发送任何数据。要向工作者发布消息，主脚本中使用以下代码：

```
worker.postMessage('Hello');
```

要从工作者发布消息，工作者脚本中使用以下内容：

```
self.postMessage('Finished');
```

当发布消息时，会触发消息事件，因此可以使用事件监听器来处理它们。作为参数随消息发送的数据存储在传递给回调函数的事件对象的 data 属性中。以下示例将记录从工作者返回的任何数据到控制台：



worker.addEventListener('message', (event) => {
  console.log(event.data);
}, false);

当工作线程完成其任务时，可以从主脚本中使用 terminate() 方法将其停止：

worker.terminate();

或者从工作线程脚本内部使用 close() 方法：

self.close();

## 因式分解示例

回到第 10 章，我们创建了一个查找给定数字因数的函数。这工作良好，但查找大数字的因数可能需要很长时间。如果在网站中使用，它在计算因数期间会阻止任何其他代码运行。为了演示这一点，请将以下代码保存为名为 factors.html 的文件：

```html
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Factorizer</title>
</head>
<body>
<button id='rainbow'>Change Color</button>
<form>
<label for='number'>Enter a Number to Factorize:</label>
<input id='number' type='number' name='number' min=1 value='20'>
<button type='submit'>Submit</button>
</form>
<div id='output'></div>
<script src='main.js'></script>
</body>
</html>
```

此网页有一个用于更改页面背景颜色的按钮，以及一个可输入数字的输入字段。因数将显示在输出 div 中。为了使其正常工作，请在与 factors.html 相同的目录中创建一个包含以下代码的 main.js 文件：

```javascript
const btn = document.getElementById('rainbow');

const rainbow =
  ['red', 'orange', 'yellow', 'green', 'blue', 'rebeccapurple', 'violet'];

function change() {
  document.body.style.background = rainbow[Math.floor(7 * Math.random())];
}

btn.addEventListener('click', change);
```

这段代码早在第 1 章中就已介绍过，它使用事件监听器在点击按钮时更改背景颜色。我们还需要对表单中输入的数字进行因式分解，因此请将以下代码添加到 main.js 的末尾：

```javascript
const form = document.forms[0];
form.addEventListener('submit', factorize, false);

function factorize(event) {
  // prevent the form from being submitted
  event.preventDefault();

  const number = Number(form.number.value);
  document.getElementById('output').innerText = factorsOf(number);
}

function factorsOf(n) {
  if (Number.isNaN(Number(n))) {
    throw new RangeError('Argument Error: Value must be an integer');
  }

  if (n < 0) {
    throw new RangeError('Argument Error: Number must be positive');
  }

  if (!Number.isInteger(n)) {
    throw new RangeError('Argument Error: Number must be an integer');
  }

  const factors = [];
  for (let i = 1, max = Math.sqrt(n); i <= max; i++) {
    if (n % i === 0) {
      factors.push(i, n / i);
    }
  }

  return factors.sort((a, b) => a - b);
}
```

这使用了第 10 章中的相同 factorsOf() 函数，并向表单添加了提交事件监听器。提交表单时，它将查找输入字段中数字的因数，然后将结果放在输出 div 内。

这工作良好，甚至可以处理一些大数字，如下面的截图所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_570_0.png)

## 14-2. 我们的因式分解器在行动中

但是，如果您输入一个较大的数字（大约 18–20 位），处理答案需要更长时间，浏览器将显示一条警告，表示某事花费了很长时间。

更糟糕的是，在计算因数期间无法点击“更改颜色”按钮——整个程序会冻结，直到操作完成。（如果您鲁莽地决定尝试一个巨大的数字，现在手头有一个无响应的网页，您可以简单地关闭标签页并重新打开它，或者使用 Chrome 任务管理器来终止该进程。）

好消息是，我们可以使用 Web Worker 来解决这个问题。

> **运行此示例**
>
> 包含工作线程代码的文件预期将托管在服务器上。这是最佳选择，但如果您想在本地运行示例，需要在浏览器中关闭同源策略设置。

首先，我们创建一个名为 factors.js 的新文件，并将其保存在与 main.js 相同的文件夹中。然后，我们从 main.js 文件中删除 factorsOf() 函数，并将其添加到我们的新 factors.js 文件中。我们稍后会向此文件添加更多内容，但首先我们需要编辑 main.js 文件中的 factorize() 函数，使其如下所示：

```javascript
function factorize(event) {
  // prevent the form from being submitted
  event.preventDefault();
  document.getElementById('output').innerHTML = '<p>This could take a while ...</p>';
  const number = Number(form.number.value);

  if (window.Worker) {
    const worker = new Worker('factors.js');
    worker.postMessage(number);
    worker.addEventListener('message', (event) => {
      document.getElementById('output').innerHTML = event.data;
    }, false);
  }
}
```

我们首先阻止表单被提交，然后显示一条消息，内容为“这可能需要一段时间...”。在工作线程返回结果之前，这条消息将一直显示，因此对于小数字，这几乎不会被看到。

在检查是否支持 Web Worker 之后，它会添加一个新的 Web Worker。然后，它使用 postMessage() 方法向工作线程发送一条消息，即我们想要因式分解的数字。数字因式分解完成后，工作线程会发送一条消息回来表示已完成。

为了处理此情况，我们设置了一个事件监听器，当从工作线程接收到消息时将触发。工作线程发送的信息存储在事件对象的 data 属性中，因此我们使用 innerHTML 将数据插入到输出 div 中。

现在我们回到 factors.js 文件，将此事件监听器代码添加到文件末尾：

```javascript
self.addEventListener('message', (event) => {
  const factors = String(factorsOf(Number(event.data)));
  self.postMessage(factors);
  self.close();
}, false);
```

当工作线程接收到消息时（即提交表单时）这将触发。要因式分解的数字存储在 event.data 属性中。我们使用 factorsOf() 函数查找数字的因数，然后将其转换为字符串，并发送一条包含答案的消息回来。然后我们使用 close() 方法终止工作线程，因为它的工作已完成。

现在，如果我们测试代码，因式分解一个长数字仍然需要很长时间，但页面不会冻结。您也可以在后台计算因数的同时继续更改背景颜色。

## 共享 Web Worker

我们迄今所见的示例称为专用 Web Worker。它们与加载工作线程的脚本相关联，无法被其他脚本使用。您还可以创建共享 Web Worker，允许同一域上的许多不同脚本访问同一个工作线程对象。

Web Worker 允许在单独的线程中执行计算复杂的操作，这意味着程序的流程不会中断，应用程序不会冻结或挂起。它们是一个有用的功能，有助于在执行复杂操作时保持网站的响应性。

## Service Worker

Service Worker API 允许工作线程脚本在后台运行，并额外提供拦截网络请求的功能。这允许您在网络脱机时采取替代操作，并有效地创建类似应用的离线体验。Service Worker 还允许访问推送通知和后台同步。Service Worker 需要在 HTTPS 上运行以避免恶意代码劫持网络请求，因此需要安全网络。

Mozilla 维护的 The Service Worker Cookbook⁷ 中有大量使用 Service Worker API 的不同示例。

## WebSocket

正如我们在上一章中所见，Web 上的主要通信形式一直是 HTTP 协议。它使用请求和响应系统来双向发送数据。这种通信方法的一个问题是，只有在发送请求时才会收到响应。但是，如果响应稍后才到来呢？例如，想象一个聊天应用程序。您向某人发送一条消息，然后等待回复，但除非您向他们发送另一个请求，否则无法收到回复……而且，只有在他们发送响应时您发送请求，才会收到回复。您要等多久才能发送下一个请求？这部分通过 Ajax 和一种称为“轮询”的方法得到了解决，即定期发送请求以查看是否有响应。

WebSocket 是一种新协议，允许与服务器进行双向通信——也称为推送消息。这意味着连接保持打开状态，响应一旦收到就会被“推送”到客户端。

为了看到这一点，我们将创建一个小型消息应用程序，它使用 WebSocket 协议与回声服务器通信。该服务器发送的响应与其接收到的消息完全相同。

创建一个名为 websocket.html 的文件，并添加以下 HTML 代码：

```html
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Websocket Example</title>
</head>
<body>




<form>
  <label for="message">输入一条消息：</label>
  <input type="text" name="message">
  <button type="submit">提交</button>
</form>
<div id="output"></div>
<script src="main.js"></script>
</body>
</html>

除了常见的标准 HTML 元素之外，这里还有一个用于输入和提交简短消息的表单，以及一个空的输出 `<div>` 元素，消息和响应将显示在其中。

接下来，我们需要将 JavaScript 代码放入名为 main.js 的文件中：

```
const URL = 'wss://echo.websocket.org/';
const outputDiv = document.getElementById('output');
const form = document.forms[0];
const connection = new WebSocket(URL);
```

这设置了一些用于存储信息的变量。第一个是 URL，即我们将用于连接到 WebSocket 的 URL。请注意，它以 `wss://` 开头，而不是 `https://`。这是 WebSocket 使用的安全协议，而不是 HTTP。该网站是托管在 websocket.org 上的 Echo 服务器。它接受消息，然后返回相同的消息（类似于回声）。

下一个变量是 outputDiv，用于存储对我们将在其中显示消息的 `<div>` 元素的引用。form 变量也用于存储对表单元素的引用。

最后，我们创建一个名为 connection 的变量，用于存储对我们 WebSocket 对象的引用。这是使用构造函数创建的，并将 URL 作为参数。我们将在整个程序中使用变量 connection 来引用 WebSocket 连接。

当代码 `new WebSocket(URL)` 运行时，它会创建一个 WebSocket 对象的实例并尝试连接到 URL。成功后，它会触发名为“open”的事件。这是 WebSocket 对象可以发出的多个事件之一。为了处理它，我们可以在 main.js 中添加一个事件处理程序：

```
connection.addEventListener('open', () => {
  output('CONNECTED');
}, false);
```

这与我们之前看到的事件处理程序的工作方式相同，并且是在 connection 对象上调用的。在此示例中，我们调用一个名为 output() 的函数，并将字符串“CONNECTED”作为参数提供。output() 用于将消息输出到屏幕。接下来我们需要添加该函数：

```
function output(message) {
  const para = document.createElement('p');
  para.innerHTML = message;
  outputDiv.appendChild(para);
}
```

此函数将字符串作为参数，然后向 ID 为 output 的 `<div>` 追加一个新的段落元素。消息随后被放置在这个段落中。这会在该 `<div>` 内产生一条持续的消息流。

现在我们需要添加一些代码来允许我们添加一些消息。我们将从添加一个事件监听器开始，以处理表单提交时的情况：

```
form.addEventListener('submit', message, false);
```

这会调用一个名为 message() 的函数，所以让我们现在来编写它：

```
function message(event) {
  event.preventDefault();
  const text = form.message.value;
  output('SENT: ${text}');
  connection.send(text);
}
```

首先，我们阻止默认行为，因此表单不会实际提交。然后，我们获取文本输入的值，并将其存储在名为 text 的局部变量中。接着，我们再次使用 output() 函数将消息添加到“output” `<div>` 中，开头带有短语“SENT:”。

最后一行非常重要。这会调用 connection 对象的一个名为 send() 的方法。这会将消息发送到 WebSocket 连接的 URL。收到此消息后，服务器将处理它并发送响应。connection 对象等待响应，并在收到响应时触发一个“message”事件。“echo.websocket.org”服务器只会用相同的消息进行响应，但在发送响应之前，任何消息都可以以多种方式进行处理。

让我们创建一个事件处理程序来处理响应：

```
connection.addEventListener('message', (event) => {
  output('RESPONSE: ${event.data}');
}, false);
```

这使用了作为参数提供给事件的 event 对象，我们可以使用 data 属性来访问返回的数据。然后只需再次使用 output() 函数将此消息添加到“output” `<div>` 中不断增长的消息流中，但这次在开头添加了短语“RESPONSE:”。

如果在浏览器中打开 websocket.html，您应该会看到类似下面的屏幕截图：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_577_0.png)

## 14-4. WebSocket 消息

connection 对象响应的还有几个值得了解的其他事件：close 事件在连接关闭时发生，可以使用 close() 方法来关闭。error 事件在连接发生任何类型的错误时触发。有关错误的信息可以在 event 对象的 data 属性中访问。

这些事件的典型事件监听器可能如下所示：

```
connection.addEventListener('close', () => {
  output('DISCONNECTED');
}, false);

connection.addEventListener('error', (event) => {
  output('<span style="color: red;">ERROR: ${event.data}</span>');
}, false);
```

WebSocket 是一项令人兴奋的技术，您可以看到许多有关如何使用它们的示例，也可以在 websocket.org⁸ 上了解更多有关它们的信息。

## 通知

Notification API 允许您使用系统通知显示消息。这通常是屏幕角落的一个弹出窗口，但会根据操作系统而有所不同。使用系统通知的一个优点是，即使调用它们的网页不是当前标签页，它们仍然会显示。

在发送通知之前，您需要获得用户授予的权限。这可以通过 Notification 全局对象的 requestPermission() 方法来实现。要尝试此功能，请在浏览器中访问任何网站（https://sitepoint.com 为例），并在控制台中输入以下代码：

```
if(window.Notification) {
  Notification.requestPermission();
}
```

这将请求权限，类似于下面的屏幕截图：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_578_0.png)

14-4. 通知权限

这将返回一个 promise，其中 Notification 对象的 permission 属性设置为“granted”或“denied”。如果设置为 granted，您可以使用构造函数创建一个新通知，如下所示：

```
if(window.Notification) {
  Notification.requestPermission()
    .then(permission => {
      if(Notification.permission === 'granted') {
        new Notification('Hello JavaScript!');
      }
    });
}
```

这将生成一个标题为 "Hello JavaScript!" 的系统通知。

构造函数的第一个参数是通知的标题，是必需的。该函数还接受第二个参数，即一个选项对象。这些选项包括 body（用于指定要在标题下方显示的任何文本）和 icon（用于指定将作为通知一部分显示的图像链接）：

```
const notification = new Notification('JavaScript: Novice to Ninja', {
  body: 'The new book from SitePoint',
  icon: 'sitepointlogo.png'
});
```

根据您的浏览器和操作系统，某些通知会在短时间后自动关闭，而有些会保留在屏幕上，直到用户点击它们。您可以使用 close() 方法以编程方式关闭通知：

```
notification.close();
```

通知实例有多个可以响应的事件，包括 click（用户点击时）、show（通知出现时）和 close（通知关闭时）。

例如，您可以在用户点击通知时使用以下代码打开一个新窗口：

```
notification.addEventListener('click', () => {
  window.open('https://sitepoint.com');
}, false);
```

## 多媒体

在 HTML5 之前，在浏览器中显示音频和视频出了名的困难，通常不得不使用 Flash 之类的插件。HTML5 引入了用于将音频和视频片段插入网页的 `<audio>` 和 `<video>` 标签。它还引入了 Media API，用于通过 JavaScript 控制片段的播放。

可以使用 `<audio>` 标签将音频片段插入页面，并使用 src 属性指向音频文件：

```
<audio src="/song.mp3" controls>
  Your browser does not support the audio element.
</audio>
```

可以使用 `<video>` 标签插入视频片段，并使用 src 属性指向电影文件：

```
<video src="http://movie.mp4" controls>
  Your browser does not support the video element.
</video>
```

`<audio>` 或 `<video>` 标签内的任何内容仅在浏览器不支持它们时才会显示；因此，可以使用它向不支持这些功能的旧版浏览器用户显示一条消息。可以添加 controls 属性（无需任何值），它将显示浏览器的原生控件，例如播放、暂停和音量控制，如下面的屏幕截图所示。





## 14-5. 浏览器视频控件

音频或视频元素可以使用第 6 章中介绍的 DOM 方法之一，通过变量来引用：

```
const video = document.getElementsByTagName('video')[0];
```

音频和视频元素拥有多个属性和方法，用于控制媒片段的播放。

play() 方法将从当前位置开始播放片段：

```
video.play();
```

pause() 方法将在当前位置暂停片段：

```
video.pause();
```

volume 属性是一个数字，可用于设置音频音量：

```
video.volume = 0.9;
```

muted 属性是一个布尔值，可用于静音音频：

```
video.muted = true;
```

currentTime 属性是一个数值，可用于跳转到片段的其他部分：

```
video.currentTime += 10; // jumps forward 10 seconds
```

playbackRate 属性用于通过更改其值来快进或倒带片段。值为 1 表示以正常速度播放：

```
video.playbackRate = 8; // fast-forward at 8 times as fast
```

loop 属性是一个布尔值，可设置为 true 以使片段循环重复：

```
video.loop = true;
```

duration 属性可用于查看片段持续时间：

```
video.duration;
<< 52.209
```

### 检查属性是否可用

某些属性仅在浏览器接收到与视频关联的所有元数据后才可用。这意味着，为了确保返回值，应使用在元数据加载后触发的事件监听器，如下所示：

```
video.addEventListener('loadedmetadata', () => {
  console.log(video.duration);
});
```

音频和视频片段还拥有一系列事件，在事件发生时触发，包括：

- play 事件，在片段开始播放以及暂停后恢复时触发。
- pause 事件，在片段暂停时触发。
- volumechange 事件，在音量更改时触发。
- loadedmetadata 事件，即上述注释中提到的事件，在所有视频元数据加载完成时触发。

这些事件允许您响应用户与视频的任何交互。例如，可以添加以下事件监听器来检查用户是否暂停了视频：

```
video.addEventListener('pause', () => {
  console.log('The video has been paused');
}, false)
```

音频和视频元素为浏览器带来了原生多媒体支持，API 使开发人员能够完全控制音频轨道和视频片段的播放。

W3C 提供了视频元素可用的所有属性、方法和事件的完整列表⁹。

## 其他 API

API 列表在不断增长，包括用于访问设备摄像头、上传文件、访问电池状态、处理推送通知、构建拖放功能、使用 WebGL 创建 3D 效果以及更多功能的 API！HTML5 API 的完整列表可在 Mozilla 开发者网络¹⁰ 上找到。

### 隐私问题

在考虑某些 HTML5 API（尤其是前沿且尚未在实际应用中广泛使用的 API）时，需要牢记一些安全和隐私注意事项。例如，有人担心环境光 API 可能使数据窃取¹¹ 成为可能，而电池 API 则因用户画像问题¹² 已被 Apple 和 Mozilla 放弃。

### 使用 Canvas 绘图

canvas 元素的引入是为了允许使用 JavaScript 在网页上实时绘制图形。canvas 元素是网页上的一个矩形元素。它具有一个从左上角 (0,0) 开始的坐标系统。要向页面添加 canvas 元素，请使用 <canvas> 标签并指定高度和宽度。标签内放置的任何内容仅在不支持 canvas 元素时才会显示：

```
<canvas id='canvas' width='400' height='400'>Sorry,
but your browser does not support the canvas
element</canvas>
```

现在可以在 JavaScript 程序中使用 document.getElementById() 方法访问此 canvas：

```
const canvasElement = document.getElementById('canvas');
```

下一步是访问 canvas 的上下文。这是一个包含用于在 canvas 上绘图的所有方法的对象。我们将使用 2D 上下文，但也可以使用 WebGL 渲染 3D 图形。

getContext() 方法用于访问上下文：

```
const context = canvasElement.getContext('2d');
```

现在我们有了对上下文的引用，可以访问其方法并在 canvas 上绘图。填充颜色和描边颜色可以通过将 CSS 颜色分别分配给 fillStyle 和 strokeStyle 属性来更改：

```
context.fillStyle = "#0000cc"; // a blue fill color
context.strokeStyle = "#ccc"; // a gray stroke color
```

这些颜色将用于绘制到 canvas 上的所有内容，直到它们被更改为止。

lineWidth 属性可用于设置绘制到 canvas 上的任何线条描边的宽度。它默认为一个像素，并在更改前保持不变：

```
context.lineWidth = 4;
```

fillRect() 方法可以绘制一个填充的矩形。前两个参数是左上角的坐标，第三个参数是宽度，最后一个参数是高度。以下代码将在 canvas 左上角坐标 (10,10) 处绘制一个宽 100 像素、高 50 像素的填充蓝色矩形：

```
context.fillRect(10, 10, 100, 50);
```

strokeRect() 方法的工作方式相同，但会绘制一个未填充的矩形。这将在上一个矩形下方绘制矩形的轮廓：

```
context.strokeRect(10, 100, 100, 50);
```

直线可以使用 moveTo() 和 lineTo() 方法绘制。这些方法可以一起用于生成路径。在调用 stroke() 方法之前，实际上不会在 canvas 上绘制任何内容。以下示例将通过移动到坐标 (150,50)，然后绘制一条长 30 像素的水平线，最后移动到该线的中间并绘制一条长 40 像素的垂直线，在 canvas 上绘制一个粗红色的 T 形：

```
context.beginPath();
context.moveTo(130, 50);
context.lineTo(180, 50);
context.moveTo(155, 50);
context.lineTo(155, 90);
context.strokeStyle = '#c00';
context.lineWidth = 15;
context.stroke();
```

arc() 方法可用于从特定点绘制给定半径的圆弧。前两个参数是圆弧中心的坐标；下一个参数是半径，接着是起始角度，然后是结束角度（请注意，这些角度以弧度为单位）。最后一个参数是一个布尔值，指示圆弧是否应逆时针绘制。以下示例将在中心 (200,200) 处绘制一个半径为 30 像素的黄色圆，因为 Math.PI * 2 表示一整圈：

```
context.beginPath();
context.arc(200, 200, 30, 0, Math.PI * 2, false);
context.strokeStyle = '#ff0';
context.lineWidth = 4;
context.stroke();
```

fillText() 方法用于在 canvas 上写入文本。第一个参数是要显示的文本，接下来两个参数分别是 x 和 y 坐标。font 属性可用于设置所使用的字体样式，否则样式将从 canvas 元素的 CSS 设置中继承（请注意，需要在使用 fillText() 方法绘制文本之前更改它）。以下示例将在坐标 (20,50) 处绘制绿色的文本 "Hello"，如下所示。

```
context.fillStyle = '#0c0'; // a blue fill color
context.font = 'bold 26px sans-serif';
context.fillText('Hello', 20, 200);
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_587_0.png)

## 14-6. 在 canvas 上绘图

这只是 canvas 元素功能的简短介绍。它正越来越多地用于网站上，用于绘制实时更新的数据图表，以及制作 HTML5 游戏动画。

### Shim 和 Polyfill

HTML5 API 的发展速度非常快——新 API 不断被引入，现有 API 也经常发生变化。现代浏览器更新非常迅速，并实现了许多变化，但你无法始终保证用户使用的是最新版本的浏览器。这时 shim 或 polyfill 就非常有用了。这些是代码库，允许你照常使用 API。然后它们会填充用户浏览器未原生提供的必要代码。

shim 和 polyfill 这两个术语经常混用。两者的主要区别在于，shim 是一段为浏览器添加缺失功能的代码，尽管其实现方法可能与标准 API 略有不同。polyfill 是一种 shim，它实现相同的功能，同时也使用如果该功能原生支持时会使用的 API 命令。

这意味着你的代码可以照常使用 API，并且在旧版浏览器中也应该按预期工作。这里的优势在于可以使用同一组标准 API 命令——你不需要编写额外代码来处理不同级别的支持。当用户升级浏览器时，过渡将是无缝的，因为他们的体验将保持不变。一旦你确信足够多的用户使用的是最新浏览器，就可以删除 polyfill 代码，而无需更新任何实际的 JavaScript 代码。

shim 和 polyfill 的完整列表由 Modernizr 团队维护。¹³





## Quiz Ninja 项目

我们将使用 Web Storage API 来存储游戏的最高分。即使在浏览器关闭后，这些数据也会保存在本地，因此玩家可以记录自己的最佳成绩并尝试超越它。为此，我们首先在页眉中添加一个额外的 `<div>` 元素来显示最高分。将 index.html 中的 `<header>` 元素更改为以下内容：

```html
<header>
  <div id="timer">Time:
    <strong>20</strong>
  </div>
  <div id="score">Score:
    <strong>0</strong>
  </div>
  <div id="hiScore">High Score:
    <strong></strong>
  </div>
  <h1>Quiz Ninja</h1>
</header>
```

现在我们需要向游戏对象添加一个方法来更新并返回最高分。将以下内容添加到游戏对象的末尾：

```javascript
hiScore() {
  const hi = localStorage.getItem('highScore') || 0;
  if(this.score > hi || hi === 0) {
    localStorage.setItem('highScore', this.score);
    /** NEW HIGH SCORE! */
  }
  return localStorage.getItem('highScore');
}
```

此方法将一个名为 hi 的局部变量设置为存储在键 highScore 下的对象中的值。如果尚未设置高分，则该值将为 null，因此在这种情况下我们会使用惰性求值将其初始化为 0。接下来，我们检查 this.score 的值（即玩家的最终得分）是否大于刚刚检索到的当前最高分。如果是，我们会显示一条消息来祝贺玩家，并使用 setItem() 方法更新 localStorage 中存储的值。

打开 index.html 亲自试玩一下，如下所示，并尝试刷新最高分。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_590_0.png)

14-7. 最高分实战

您可以在 CodePen14 上查看实时示例。

## 章节总结

- HTML5.1 是超文本标记语言的最新版本。它涵盖了多种技术，包括几种可使用 JavaScript 访问的 API。
- data- 属性有助于将自定义数据嵌入网页，然后可使用 JavaScript 来增强用户体验。
- Web Storage API 允许将键值对存储在用户设备上，方式类似于 Cookie，但没有相同的存储限制。
- Geolocation API 允许您访问用户设备的地理坐标，前提是用户授予权限。
- Web Worker API 可用于在后台执行计算密集型任务，这有助于避免网站无响应。
- WebSocket 是一种用于通过互联网进行通信的新协议，允许实时双向通信。
- Notification API 允许您在用户系统上显示通知。
- `<audio>` 和 `<video>` 元素可用于在网页中嵌入音频轨道和视频片段。它们还拥有一个 Media API，可帮助使用 JavaScript 控制播放。
- canvas 元素可用于使用 JavaScript 在网页上实时动态绘制几何图形、文本和图像。
- Shim 或 Polyfill 是一段代码，用于为旧浏览器添加缺失功能的支持。

在下一章中，我们将介绍如何组织和优化代码。

# 第 15 章

## 现代 JavaScript 开发

随着您构建越来越复杂的 JavaScript 项目，您会发现使用的代码量会增加到几百行，然后是几千行。如果没有某种组织方式，这可能很难管理。第一步是将代码拆分到单独的文件中，但这也带来了自己的问题，例如如何在网页中包含所有文件，以及将哪些代码放在哪些文件中。的确，如何确保一个文件可以访问另一个文件中的代码？

正如现实生活中的忍者拥有诸如节棍和手里剑等许多巧妙武器一样，JavaScript 忍者也有很多酷工具可用来帮助组织代码并使其运行更高效。在本章中，我们将探讨可用于提高代码质量的各种框架和工具。这样一来，代码将更加有条理、更易于维护，并促进复用。我们还将探讨如何使您的应用程序准备好投入生产。

在本章中，我们将涵盖以下主题：

- 库
- 模块化 JavaScript
- MVC 框架
- 包管理器
- 通过压缩优化代码
- 使用 Webpack 进行构建流程
- 我们的项目——我们将把代码分离为模块化架构，并为其部署做准备。

## 库

JavaScript 库是一段代码，它提供多种方法，使完成常见任务变得更加容易。JavaScript 是一种极其灵活的语言，可以完成大多数编程任务——但并非所有任务都应该像看起来那么容易。库会将功能抽象为更易于使用的函数和方法。然后可以使用这些函数和方法来完成常见任务，而无需编写大量重复代码。

## DOM 操作示例

库如何帮助节省时间的一个好例子是 DOM 操作。DOM API 提供了操作 DOM 所需的所有工具，但有些工具可能很冗长，即使完成最基本的任务也需要几行代码。

例如，如果我们想要为由变量 `para` 引用的段落元素添加一个类，然后在末尾追加另一个段落，可以使用以下代码：

```javascript
para.classList.add('important');
const newPara = document.createElement('p');
newPara.textContent = 'Another Paragraph';
para.appendChild(newPara);
```

然而，通过使用 jQuery 库，我们可以使用一行代码实现相同的结果：

```javascript
$('para').addClass('important').append('<p>Another Paragraph</p>');
```

这展示了使用库如何减少您需要编写的代码量，并使常见任务更容易实现。像 jQuery 这样的流行库通常经过充分测试，有助于解决旧浏览器中使用您自己的代码难以处理的边缘情况和错误。它们还统一了同一功能在不同浏览器中不同的多种实现。例如，在某些旧浏览器中添加事件监听器使用不同的语法，但您可以在 jQuery 中使用一个方法，它将根据浏览器选择实现。

## jQuery

jQuery 是当今最流行的 JavaScript 库。它被大量商业网站使用，并拥有一个插件系统，使扩展和构建常见网页元素（如灯箱或轮播小部件）变得容易。

jQuery 于 2006 年发布，最初是一个 DOM 操作库。此后它发展得更大，现在提供了数百种方法，用于选择节点、遍历 DOM、动画效果、Ajax 和事件。它还拥有自己的测试库：QUnit[^1]。

[^1]: http://qunitjs.com/

使用 jQuery 的一个巨大优势是它对旧浏览器（尤其是 Internet Explorer）的支持。如果您发现自己需要支持这些浏览器，jQuery 可以为您节省大量时间和麻烦。例如，classList 在旧版 Internet Explorer 中不受支持，因此您需要编写自己的 Polyfill 代码来修复它。但如果您使用 jQuery，只需使用 `addClass()` 方法，它就会确保代码在大多数浏览器中工作。

jQuery 是一个非常强大且精良的库，提供了大量有用的方法。它已变得如此流行，以至于许多在线教程都假设您使用的是 jQuery 而非纯 JavaScript。您可以通过阅读 Earle Castledine 和 Craig Sharkie 所著的优秀书籍《jQuery：从新手到忍者：新技巧与窍门》² 来了解更多有关 jQuery 的信息。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_595_0.png)

## Underscore 和 Lodash

Underscore³ 和 Lodash⁴ 是非常相似的函数库，为语言提供了额外功能。它们都在命名空间 _ 下提供了大量实用函数（这些库之所以得名，正是因为 _ 字符通常被称为下划线或 Lodash）。许多 JavaScript 库将其中之一列为核心依赖项。

值得考虑在您的项目中使用其中一个库，因为它将让您访问大量经过充分测试的实用函数，这些函数在项目中经常需要，并且特别侧重于第 11 章中讨论的函数式编程风格。其中一些函数已在最近的 ECMAScript 版本中添加，但仍有大量函数可以帮助您节省编写自身实现的时间，从而避免重复造轮子。一个很好的示例可以通过查看一些



作用于数组的函数之一。这些函数提供了一些非常有用的功能，这些功能经常被需要，有人甚至可能会认为，这些功能在语言本身中被可耻地缺失了。

```
// flatten an array
_.flatten([1, 2, [3, [4], [5]]]);
<< [1, 2, 3, [4], 5]

// return the last element in an array
_.last([1, 2, 3]);
<< 3

// randomly shuffle an array
_.shuffle([1, 2, 3, 4]);
// => [4, 1, 3, 2]
```

这两个库非常相似。事实上，Lodash最初是Underscore的一个分支。从那时起，它们略有分歧，但仍有许多相似之处。然而，底层代码已经变得相当不同。Lodash可以被视为Underscore的“超集”，因为它做了Underscore所做的一切，但还添加了一些额外功能。Lodash还具有模块化架构，允许你在项目中有选择地仅使用所需的函数，而不是必须包含整个库。

## 库的优缺点

使用流行库的一大优势是，它会被许多人使用并经过充分测试。它很可能已经针对几乎所有情况进行了优化和实战检验。使用库意味着你可以确信你的代码在许多浏览器中都尽可能稳健。此外，通常会有大量的在线文档和强大的社区，在你遇到困难时随时准备提供帮助。库的流行通常意味着其他人也遇到了与你相同的问题，这通常使得通过在互联网上搜索来找到解决方案变得容易。

然而，使用库也有一些缺点。你需要包含库的代码以及你自己的代码。这增加了网站需要下载的代码量，在某些情况下可能会导致性能问题。幸运的是，大多数现代库在进行服务器端优化（例如gzip压缩）后相对较小，最大限度地减少了任何延迟问题。库的另一个问题是，它们可能无法以你想要的精确方式实现功能。这可能不是问题，但有时你不得不亲自动手编写自己的函数，以实现你所寻找的功能。使用库也可能使你的代码比使用纯原生JavaScript更慢。这是因为在库中使用抽象函数通常比直接用纯JavaScript编写实现要有更多行代码，而纯JavaScript可以说是“更贴近底层”。这些速度差异可能几乎察觉不到，尽管在某些操作中使用库是不好的选择。使用纯JavaScript可能比库快得多⁵。

是否使用库的争论是一个重大问题，可以追溯到编程的开始，并且迟迟不肯消失。事实上，近年来出现了向纯JavaScript转变的趋势。此外，Vanilla JS⁶网站将纯JavaScript展示得像一个库一样，强调许多任务可以用相似的代码量完成，但性能要好得多。自ES6以来，这一点比以往任何时候都更加正确，因为一些库解决的许多问题已经在纯原生JavaScript中得到了修复。ES6相对快速的普及和采用意味着使用库实现某些功能的理由更少了。话虽如此，某些函数和API的原生实现通常既笨拙又难以使用，并且在旧版浏览器中缺乏支持。这意味着开发人员将继续将库作为提高生产力和一致性的辅助工具。

你只需要看看任何专业制作的网站，就能看到其生产中使用了某种库。库通常是完成项目的务实选择，尤其是在大型团队中工作时，可以在现实的时间框架内完成。它们在支持旧版浏览器以及消除任何特定于浏览器的错误或怪癖方面也很有用，或者当性能不是最重要的因素时（例如，在原型网站开发时）。

- 5. http://www.sitepoint.com/jquery-vs-raw-javascript-1-dom-forms/
- 6. http://vanilla-js.com/

## 何时使用库

使用库可能很有帮助，但你肯定应该质疑这是否值得额外的工作。你必须学习库的语法，它可能与标准JavaScript相似，也可能非常不同。你使用的每个库都会增加下载的总文件大小，因此你需要评估额外的开销是否值得。话虽如此，浏览器在首次下载后会缓存它，如果你使用CDN，它很可能已经在浏览器缓存中了。

还建议考虑，特定库的流行度可能是朝夕之间的事。过去一些最流行的库几乎一夜之间就失去了青睐，甚至被停止维护。如果你在大多数项目中都依赖某个特定库，这可能会带来潜在问题。

许多库已经变得庞大臃肿，包含大量试图做所有事情的方法。jQuery就是一个例子。虽然它包含大量有用的方法，但也提供了许多通常不必要的功能。jQuery的模块化结构意味着你可以按模块仅包含所需的部分。但是，如果你发现自己没有使用库提供的许多方法，你应该考虑使用一个更轻量的替代方案，该方案只专注于解决一个问题（下面给出了一些建议）。如果你只使用少数几种方法，也许应该完全避免使用库，尝试使用纯原生JavaScript。你甚至可以将自己创建的有用函数打包成一个模块，作为你自己的个人库。

## 查找库

当然值得考虑使用库来简化一些常见任务。Wikipedia⁷上的这个列表包含大量JavaScript库，而MicroJS⁸是一个高质量的小型JavaScript库仓库，专注于特定任务，just⁹是一个函数库，这些函数只执行一个任务且不依赖任何其他函数或库。

- 7. https://en.wikipedia.org/wiki/List_of_JavaScript_libraries
- 8. http://microjs.com/
- 9. http://angusroll.com/just/

要小心不要依赖库，却发现自己在学习如何使用库的方法，而不是语言本身。库不应该因为不理解JavaScript而使用。相反，它应该用于通过使完成常见任务更容易来加速JavaScript开发。使用库有时会使你的代码更加松散。例如，编写简短的jQuery表达式很容易，这些表达式看起来简洁但效率极低。即使你确实选择使用库，也要记住，忍者应该始终好奇事物的工作原理。事实上，阅读库的源代码是学习一些强大的JavaScript编程技术的好方法。

## 模块化JavaScript

模块是一个自包含的代码片段，提供可以在其他文件和其他模块中使用的函数和方法。这有助于将代码组织在单独的、可重用的文件中，从而提高代码的可维护性。模块中的代码应有一个单一目的，并将具有不同功能的函数组合在一起。例如，你可以将任何用于Ajax的函数放在自己的模块中。然后，这可以在任何需要Ajax的项目中使用。保持代码模块化有助于使其更加*松耦合*且可互换，这意味着你可以轻松地用一个模块替换另一个模块，而不会影响项目的其他部分。确实，小型单一用途模块与大型单体库截然相反，因为它们使开发人员能够仅使用所需的模块，避免任何浪费的代码。模块还允许公开公共API，同时将实现隐藏在模块内部。





## 耦合

代码耦合是指代码中某些元素或模块相互依赖的程度。如果一段代码依赖另一段代码才能运行，则称这两段代码是紧密耦合的。这种情况通常发生在一段代码对另一段代码进行硬编码引用，要求必须使用它时。这通常意味着对一段代码的更改将需要对另一段代码进行相应更改。另一方面，如果一段代码可以轻易被另一段代码替换而不影响最终结果，则称这两段代码是松散耦合的。这通常通过引用替代模块共享的通用方法来实现。例如，你可能有两个简化连接Web套接字过程的模块可供选择。这两个模块很可能都会实现connect()方法，因此你的代码可以简单地引用connect()，而无需明确引用特定模块。这样你就可以在两个模块之间切换，而无需更改任何底层代码。将代码保持尽可能松散耦合被视为良好的设计，因为这在开发代码系统时提供了最大的灵活性，不同模块可以独立使用并在各种不同的应用中使用，而不是局限于单一用例。

## ES6模块

长期以来，JavaScript不支持模块，但原生支持终于在ES6中添加。它们允许你将代码部分保存在自包含的文件中。

关于模块有几点值得牢记：

- 模块中的所有代码始终处于严格模式，无需'use strict'，且无法退出此模式。
- 模块有自己的全局作用域，因此在模块顶层创建的任何变量只能在该模块内访问。
- 模块顶层中this的值是undefined，而不是全局对象。
- 不能在模块中使用HTML样式的注释（尽管如今这在任何JavaScript程序中都不常见）。

ES6模块文件只是一个普通的JavaScript文件，但使用export关键字来指定要从模块中提供的任何值或函数。

这突出了关于模块的另一个重要事实——模块中的不一切都需要被使用。

## 浏览器支持

撰写本文时，大多数主流浏览器即将支持ES6模块，因此你应该能够直接在浏览器中运行这些示例。然而，如果它们不起作用，你可以使用一个构建过程，将所有模块打包到一个文件中。我们将在本章后面解释如何做到这一点。

例如，一个非常简单的Pi模块会将以下代码保存在名为pi.js的文件中：

```
export const PI = 3.1415926;
```

然后可以使用以下代码将其导入到主JavaScript文件main.js中：

```
import { PI } from './pi.js';
```

这样你就可以在main.js文件中使用变量PI了。

函数也可以从模块中导出。例如，我们可以为之前使用的统计函数创建一个库：

```
function square(x) {
return x * x;
}

function sum(array, callback) {
if(callback) {
array = array.map(callback);
}
return array.reduce((a,b) => a + b );
}

function variance(array) {
return sum(array,square)/array.length - square(mean(array))
}

function mean(array) {
return sum(array) / array.length;
}

export {
variance,
mean
}
```

请注意，定义函数时使用export的替代方法是在函数定义后添加export指令，如上面示例中的variance()函数所示。

要将这些函数导入到main.js文件中，你可以添加以下代码行：

```
import { mean, variance } from './stats.js';
```

现在mean()和variance()函数可以在main.js文件中使用。请注意，square()和sum()函数不可用，因为它们在模块中未被导出。这实际上使它们成为stats模块的私有函数。

你可以有选择地从模块中导入哪些值或函数。例如，如果你只想使用mean()函数，可以改用以下代码行：

```
import { mean } from './stats.js';
```

如果需要导入大量值和函数，则可以使用通配符*以及为导入的值和函数指定命名空间的以下表示法来导入模块文件中的所有内容：

```
import * as stats from './stats.js';
```

这将导入stats.js模块中的所有函数，并为它们指定stats命名空间。因此，mean函数可以如下使用：

```
stats.mean([2,6,10]);
```

## 默认导出

默认导出是指模块中的单个变量、函数或类，可以在不显式命名的情况下导入。默认导出的语法故意更易读，因为这是模块设计的使用方式。

以下示例演示如何对变量进行此操作：

```
const PI = 3.145926;
export default PI;
```

下一个示例演示导出单个默认函数：

```
function square(x) {
    return x * x;
}
export default square;
```

最后一个示例展示如何将对象作为默认值导出：

```
const stats = {
square(x) {
return x * x;
},
sum(array, callback) {
    if(callback) {
        array = array.map(callback);
    }
    return array.reduce((a, b) => a + b);
},
mean(array) {
    return this.sum(array) / array.length;
},
variance(array) {
    return this.sum(array,this.square)/array.length -
        this.square(this.mean(array))
    }
}
export default stats;
```

> **不要使用多个默认导出**
> 存在多个默认导出会导致语法错误。

要导入这些默认值，你可以使用以下代码：

```
import PI from './pi.js';
import square from './square.js';
import stats from './stats.js';
```

默认导出的巨大区别在于，你不需要使用花括号或提及正在导入的值，使语句读起来更优雅。

## 别名

分配给导入模块的别名不必与其在实际模块中的名称匹配。例如，你可以以以下方式导入square函数：

```
import sq from './square.js';
```

然后该函数将使用sq()而不是square()来调用：

```
sq(8)
<< 64
```

## Node.js模块

Node.js在ES6引入模块之前就已经实现了模块，并使用了一种略有不同的表示法，称为Common JS模块¹⁰。撰写本文时，以优雅的方式合并这两种表示法证明是困难的，尽管预计Node.js将来会以某种方式支持ES6模块。尽管如此，我预计你将在很长一段时间内继续看到Node.js教程中使用Common JS模块模式。

Common JS模块是在单独的文件中创建的，并使用module.exports方法使任何函数可供其他文件使用，这与ES6模块类似。例如，我们可以使用在名为squareFunction.js的文件中的以下代码创建一个平方数模块：

```
module.exports = x => x * x;
```

这只是本章前面看到的square()函数，作为匿名函数编写并赋值给module.exports，仿佛它是一个变量。

要使用该模块，需要在另一个JS文件（或在Node REPL中）将其require。这是使用require()方法完成的。它将包含模块的文件作为参数，并返回导出的函数：

```
const square = require('./squareFunction');
```

模块中导出的函数现在被赋值给变量square，然后以通常方式调用该函数：

```
square(6);
<- 36
```

## MVC框架

模型-视图-控制器（MVC）是一种在服务器端语言中长期使用的设计模式。它是设计软件的常见方式，并被Ruby On Rails和Django等服务器端框架使用。近年来，它已被用于JavaScript代码中，以便更容易组织大型Web应用程序。

MVC将应用程序分为三个不同的独立组件，这些组件相互交互：

- **模型**是实现创建、读取、更新和删除（称为CRUD任务）特定应用程序信息功能的对象，以及任何其他相关逻辑和行为。例如，在待办事项列表应用程序中，会有一个任务模型，提供访问任务所有信息的方法，例如名称、到期日期和已完成的任务。这些数据通常存储在数据库或其他容器中。

- **视图**提供模型的可视化表示，显示所有相关信息。在Web应用程序中，这将是网页上显示的HTML。视图还为用户与应用程序交互提供了一种方式，



通常通过表单实现。在待办事项列表应用程序中，视图会将任务显示为带有复选框的 HTML 列表，用户可以勾选复选框来标记任务已完成。

控制器通过在模型和视图之间进行通信来将两者关联起来。它们响应事件，这些事件通常来自用户的输入（例如，向表单中输入一些数据），处理信息，然后相应地更新模型和视图。在待办事项列表应用程序中，控制器函数会响应用户点击复选框的事件，然后通知模型某个任务已完成。模型随后会更新该任务的相关信息。

## MV*

使用 MV* 缩写来描述 JavaScript 框架（而非 MVC）是很常见的现象。这是因为许多 JavaScript 实现并不严格遵循控制器模式。有时控制器代码会混入视图中，有时会使用其他模式，例如 Model-View-Presenter (MVP)、Model-View-ViewModel (MVVM) 以及 AngularJS，它自称为 Model-View-Whatever (MVW) 框架。这些通常只是 MVC 模式的微小变体，但为简化起见，MV* 被用作统称。最近，许多这类框架倾向于采用更基于组件的架构，这种架构可以在 Angular（从 2 版本开始）和 Ember 2 中找到。

## A Quick List Example

下面是一个使用 JavaScript 实现 MVC 架构的示例。这是一个简单的列表创建器，允许用户通过在表单字段中输入内容来向列表中添加项目。

To start, create a folder called MVC and save the following as list.html:

首先，创建一个名为 MVC 的文件夹，并将以下内容保存为 list.html：

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>MVC List</title>
</head>
<body>
<form id="input">
<label for='name'>Name:</label>
<input type='text' name='name' autofocus required >
<button type='submit'>Submit</button>
</form>
<ul id='list'></ul>
<script src="main.js"></script>
</body>
</html>
```

这是一个基本的 HTML 网页，包含一个带有单个输入字段的表单，用于输入列表项。它还包含一个空的 <ul> 元素，用于放置列表项。现在我们需要创建 JavaScript 文件。在同一文件夹中创建一个名为 main.js 的文件。

In JavaScript, a model is often represented by a class that can create new instances of an object. This will keep track of any properties the list item has, as well as any methods. In this example, we'll create an Item class, and use the constructor function to instantiate an Item object with a name property provided as an argument to the constructor function. We also assign a reference to the form to a variable called form. Add this code to main.js:

在 JavaScript 中，模型通常由一个类来表示，该类可以创建对象的新实例。这将跟踪列表项的任何属性以及任何方法。在本示例中，我们将创建一个 Item 类，并使用构造函数来实例化一个 Item 对象，其中 name 属性作为参数传递给构造函数。我们还将表单的引用赋值给名为 form 的变量。将此代码添加到 main.js：

```
'use strict'
const form = document.forms[0];
class Item {
constructor(name) {
this.name = name;
}
}
```

创建的每个新列表项都将是 Item 类的实例。

Next we'll create a controller object. This will be responsible for adding an event listener to the form to see when the user adds information. When this happens, it will create a new instance of the model and then render the updated view. Add the following code to main.js:

接下来我们将创建一个控制器对象。它将负责向表单添加事件监听器，以查看用户何时添加信息。当这种情况发生时，它将创建模型的新实例，然后呈现更新后的视图。将以下代码添加到 main.js：

```
const controller = {
watch(form) {
form.addEventListener('submit', (event) => {
event.preventDefault(); // prevent the form from being submitted
this.add(form.name.value);
}, false);
},

add(name) {
const item = new Item(name);
view.render(item);
}
};
```

After this, we create a view object with a render() method. This is used to produce an HTML fragment that shows the instance's name (from the name property stored in the model). It is dynamically inserted into the list using DOM API methods. Add the following code to the main.js file:

之后，我们创建一个带有 render() 方法的视图对象。这用于生成一个 HTML 片段，显示实例的名称（来自模型中存储的 name 属性）。它使用 DOM API 方法动态插入到列表中。将以下代码添加到 main.js 文件：

```
const view = {
render(item) {
const list = document.getElementById('list');
const li = document.createElement('li');
li.innerHTML = item.name;
list.appendChild(li);
// reset the input field
form.name.value = '';
}
};
```

Finally, we have to call the watch() method of the controller. This keeps an eye on the form and checks when it is submitted. Add the following line to the end of the main.js file:

最后，我们需要调用控制器的 watch() 方法。这会监视表单并检查其何时被提交。将以下行添加到 main.js 文件的末尾：

```
controller.watch(form);
```

在浏览器中打开 list.html，尝试向列表中添加一些项目。它应该看起来类似于下面的屏幕截图。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_610_0.png)

15-1. MVC 待办事项列表

这只是 MVC 模式的一个小型简单示例，用于让你了解其工作原理。在实际应用中，模型将包含更多属性和方法。控制器也将包含更多用于编辑和删除模型实例的方法。还可能会有更多视图来显示模型的不同状态，并且需要使用更健壮的代码，以便控制器能够监视视图中可能发生的变化。大多数 MVC 实现也倾向于更通用地实现，并避免对页面中正在更新的哪些元素进行硬编码（例如示例中对列表 id 的引用）。尽管如此，我希望该示例能演示如何将代码分离为 MVC 的三个不同组件。

## Persistence

大多数 Web 应用程序都需要某种形式的持久性来保存模型中保存的信息，以便维持状态。这可以使用我们在上一章中介绍的 Web Storage API 来实现。在实际应用中，另一种常用的选择是，每当模型发生变化时，使用 Ajax 将模型的 JSON 表示形式发送到后端数据库。

## MV* Frameworks

实现 MVC 架构可能需要大量代码，许多框架应运而生，它们会为你处理大部分设置代码。MVC 框架的主要特性之一是数据绑定，即将模型和视图关联在一起的过程。因此，不需要大量样板控制器代码，因为框架会在后台为你处理所有这些内容。单向数据绑定是指模型的变化会自动导致视图更新。双向数据绑定是指视图的变化会自动更新模型。

视图只是用 HTML 编写的网页，尽管通常会使用模板语言，以便将动态数据插入页面（关于这些内容将在后面的章节中介绍）：

- Aurelia 是一个现代框架，使用 ES6，专注于让你编写动态 Web 应用程序，同时将实现细节保留在后台。

- Angular 是 Google 开发的一个强大框架，旨在使创建动态 Web 应用程序更加容易。这是通过使用自定义 ng-属性来扩展 HTML 语言来实现的。

- Ember.js 是一个旨在使构建大型 Web 应用程序更加容易的框架。它通过使用常见的约定来实现这一点，这些约定避免了大量设置代码的需求，尽管如果不遵循这些约定，事情可能会变得更加困难。

## Templates

许多 MVC 框架使用模板语言将动态数据插入页面。模板可以用 HTML 或其他语言编写，例如 markdown，它会编译为 HTML。它们可以是完整的网页，但通常只是局部模板——页面的一部分。这意味着应用程序可以更新页面的一部分，而无需向服务器发出请求，从而节省 HTTP 请求。这通常通过将 HTML 片段动态插入 DOM 来完成。

模板语言允许将 HTML 与 JavaScript 程序分离，使维护更加容易，因为它们不再紧密耦合。模板通常存储在单独的文件或它们自己的脚本标签中，因此可以重复使用，并且如果需要更改，可以在一个位置快速编辑。这也意味着避免将大量 HTML 字符串插入文档（这可能会对性能产生不利影响）。只需要引用包含模板的相关文件即可。

模板语言通常有一种将动态数据插入 HTML 的机制。这些机制大致分为两类：将动态代码放在花括号内（“mustache”符号），或放在由 Embedded Ruby (ERB) 推广的特殊 <% %> 标签内。

例如，Mustache、Pug 和 Handlebars 会使用此方法将变量 name 的值插入到标题标签中：

```
<h1>Hello {{ name }}</h1>
```

另一方面，EJS 会使用以下方法来实现相同的结果：



```
<h1>Hello <%= name %></h1>
```

模板语言还允许你将基本的编程逻辑插入视图中，从而可以根据条件显示不同的消息，或使用循环显示多段相似的代码。

例如，假设我们想要显示以下待办事项对象数组：

```
const tasks = [
 { name: 'Get Milk' },
 { name: 'Go for a run' },
 { name: 'Finish writing last chapter' },
 { name: 'Phone bank' },
 { name: 'Email Craig' }
 ]
```

Mustache 实现了无逻辑模板，不需要在 JavaScript 中显式编写任何逻辑行；相反，它是从上下文中推断的。它遍历任务数组以显示任务列表的方式如下：

```
<ul>
 {{#tasks}}
 <li>{{name}}</li>
 {{/tasks}}
 </ul>
```

EJS 使用更显式的 JavaScript 编码来实现相同的结果。每行 JavaScript 代码都放在特殊的 <% %> 标签内。如果需要对任何值进行求值，则将其放在 <%= %> 中：

```
<ul>
 <% tasks.forEach(function(task) { %>
 <li><%= task.name %></li>
 <% }); %>
 </ul>
 <% } %>
```

这两个模板都将返回以下 HTML 代码：

```
<ul>
<li>Get Milk</li>
<li>Go for a run!</li>
<li>Finish writing last chapter</li>
<li>Phone bank</li>
<li>Email Craig</li>
</ul>
```

有许多流行的模板语言可供选择，下面列出了一些最流行的模板语言：

- Handlebars
- Pug
- EJS
- Mustache
- Nunjucks

## Web 组件

W3C 正在开发一项名为 Web Components 的标准，试图扩展 HTML 并引入模板、自定义标签、导入 HTML 片段的能力以及影子 DOM 等新功能。其理念是使用它来开发模块化且自包含的组件，这些组件可以在不同的应用程序中重用。该提案目前是一个活跃标准。Polymer Project20 是一个 JavaScript 库，试图实现 Web 组件。

## 视图库

在过去几年中，大量专门处理 MVC 视图层的库应运而生。它们的唯一目标是让更新用户界面变得更加容易，同时保持所显示的内容与其所代表的底层数据同步。这意味着它们可以集成到项目中，既可以单独使用，也可以与处理应用程序其他方面的库一起使用。迄今为止最流行的两个视图库是 React 和 Vue.js。

React21 由 Facebook 开发，并取得了巨大成功；迅速成为最流行的 JavaScript 库之一，被 BBC、PayPal 和 Netflix 等众多热门网站使用。Vue.js22 由 Evan You 开发，他在 Google 工作于 AngularJS 之后开发了它。他的想法是设计一个轻量级视图库，吸收 AngularJS 的所有优点。它已成为一个非常流行的库（仅次于 React 的 GitHub 星标数），并开始被多家大型网站采用。

React 和 Vue.js 都改变了开发者思考用户界面构建方式的方式；特别是 JavaScript 的使用方式。它们有许多相似之处，但也以非常不同的方式解决问题。

React 和 Vue.js 都使用虚拟 DOM 的概念来加速 HTML 页面更新过程。与第 6 章中直接更改 DOM 不同，虚拟 DOM 在内存中更新。只有在需要时才会更新真实 DOM，这是通过比较虚拟 DOM 和实际 DOM 之间的差异，仅更新实际发生变化的元素来完成的。这个过程称为协调，这也是 React 和 Vue 渲染网页极快的原因。

20. https://www.polymer-project.org
21. https://facebook.github.io/react/
22. https://vuejs.org

它们还使用组件概念来表示可视元素。这意味着你可以创建多个组件，这些组件可以在其他项目中重用，也可以组合成更大的组件。每个组件都是完全自包含的，所有 HTML、CSS 和 JavaScript 都在组件内部定义。

React 和 Vue.js 之间的主要区别在于它们各自的实现方式。React 使用一种名为 JSX 的自有语言。这允许以优雅简洁的方式将 HTML 和 JavaScript 混合在一起。结果被转换为 JavaScript，然后用于生成 HTML 视图。Vue.js 使用类似 HTML 的模板，可以包含逻辑和指令，并与用于存储任何数据的 JavaScript 对象一起使用。

由 React 和 Vue.js 等视图库引发的关于在 HTML 文件中混合 HTML 和 JavaScript 以及使用内联 JS 和 CSS 的争议颇多。这直接违背了早在第 1 章中讨论过的“Web 三层”关注点分离原则，长期以来一直代表着 Web 开发的金标准和最佳实践。许多人现在开始认为这是一种过时的观念，它适用于仅使用 JavaScript 添加额外功能的文档形式的 *web 页面*。React 和 Vue.js 主要是为构建动态 *web 应用程序* 而设计的，在这些应用中，表现与逻辑之间的界限变得更加模糊，因为你正在处理交互元素。许多 React 和 Vue.js 开发者的立场是，与这些交互组件相关的一切都应该封装在组件中：表现、标记和逻辑。不过，这场争论看起来还会持续很长时间！

React 和 Vue.js 并非唯一可用的视图库。还有许多替代方案，其目标类似，即管理视图层并保持数据同步，但实现方式略有不同。有些侧重于提高渲染速度，而其他则使用不同的表示法。

如果你发现用户界面开始变得更加复杂，或者需要快速响应数据变化，那么值得考虑使用视图库。它们还使构建更加模块化的用户界面变得更加容易，这些界面由可重用组件组成，可以以不同的方式组合在一起。有多种选项可供选择，值得尝试其中几种，以找到适合你需求的一种。

## 包管理器

随着 JavaScript 中模块的广泛使用，出现了对管理工具的需求。包管理器允许开发者从中央仓库下载模块。**包**只是包含一个或多个代码文件的目录，以及一个 *package.json* 文件，该文件包含关于包中代码的信息。开发者还可以通过将他们创建的任何模块上传到中央仓库供他人使用来共享这些模块。包管理器使安装、升级和移除项目中使用的任何包变得容易。它们还允许你管理不同版本的包。

当你开始使用更多模块时，你会发现其中一些模块依赖于其他模块才能工作。这些被称为 *依赖项*。依赖管理是确保模块所需的所有依赖项都得到满足的过程。一旦项目变大，手动完成此操作可能会很困难，因此包管理器也可以帮助进行依赖管理。

## npm

Node 包管理器在 Node.js 推出后不久就被开发出来，以允许开发者共享 JavaScript 代码。此后，它已发展成为可用的最大代码库仓库。

npm 允许你将 JavaScript 包安装到你的机器上。有些包依赖于其他包，因此 npm 充当 *依赖管理器*。例如，如果你使用 npm 安装一个包，它还会安装原始包所依赖的所有包。

如果你在很久以前的第 1 章中按照说明安装了 Node.js，那么你已经安装了 npm。如果没有，在继续之前，你需要回去安装它，如果你想跟随本节中的示例。





## 搜索包

npm 仓库非常庞大，包含近五十万个不同的包，范围从 jQuery 和 Lodash 等流行库，到实际上只有一行代码的微小模块。

要查找包，可以使用搜索命令。例如，如果你想查找用于测试的包，可以使用命令 npm search test。这将返回一个包列表，包括描述、作者以及最后更新日期。

你也可以在 npm 网站23上搜索包。

```
npm init
```

当你开始一个项目时，会使用 npm init 命令。它会引导你创建 package.json 文件。这是一个以 JSON 格式包含 JavaScript 项目信息的文件。这包括名称和版本号等元信息。它还包含项目的任何依赖项信息，并可用于指定如何运行测试。

要试用，请创建一个名为 project-x 的新目录，并在终端中导航到它。然后输入以下命令：

```
npm init
```

随后，系统会引导你回答一些关于项目的问题。将名称输入为“project-x”，然后对于所有其他问题，只需按 ENTER 键接受默认建议即可。这应该会在目录根目录下生成一个名为 package.json 的文件，内容类似于下面所示：

```
{
"name": "project-x",
"version": "1.0.0",
"description": "",
"main": "index.js",
"scripts": {
"test": "echo \"Error: no test specified\" && exit 1"
},
"author": "",
"license": "ISC"
}
```

当你使用它安装包时，npm 会更新此文件，因此它会跟踪项目使用的任何包及其依赖项。你也可以手动编辑它，以指定其他工具可能需要的任何项目信息。

## 本地安装包

默认情况下，npm 安装的任何包都仅安装在当前目录中。它们都保存在项目目录根目录下名为 node_modules 的文件夹中。此处的任何文件随后都可以导入到主 JavaScript 文件中并使用。

要本地安装包，请使用 install 命令。添加 --save 标志将确保 package.json 文件使用包的相关信息进行更新。

例如，如果我们想安装在第 11 章中遇到的 Lodash 库，我们将从项目目录内使用以下命令：

```
npm install --save lodash
```

现在，如果你查看 package.json 文件，你会看到已添加以下属性：

```
"dependencies": {
  "lodash": "^4.17.4"
}
```

这表明 lodash 包现在是此项目的依赖项。"^4.17.4" 的值指的是已安装的 Lodash 版本。这使用语义化版本控制，其中第一个数字指主版本号，第二个数字是次要版本号，第三个数字用于补丁。插入符号 (^) 表示当 npm 安装包时，它将安装仅匹配主版本号的最新版本。

## 依赖项

使用 npm 安装包时，它默认会成为项目的 **依赖项**。这将如上面示例中所示列在 package.json 文件的 "dependencies" 下。如果一个包是依赖项，意味着应用程序运行需要它。

或者，你可以将包安装为 devDependency。这些包不是应用程序本身所需的，但在开发过程中用于完成与应用程序相关的任务。示例可能包括运行测试或转译代码。任何作为 devDependency 安装的包都不会打包到部署的应用程序最终构建中。

要将包安装为 devDependency，需要添加 --save-dev 标志，如下所示：

```
npm install --save-dev jest
```

这将安装在第 10 章中遇到的 Jest 测试框架，并将以下行添加到 package.json 文件中：

```
"devDependencies": {
  "jest": "^20.0.4"
}
}
```

你也可以通过在包名后放置 @ 符号，后跟所需版本，来安装特定版本的包。例如，你可以使用以下命令安装 jest 的 18.1.0 版本：

```
npm install --save-dev jest@18.1.0
```

> ### 哪个版本？
> 
> 通常最好只安装包的最新版本，尽管有时你可能需要安装特定版本的包，以便与其他包兼容。

## package.json 文件

package.json 文件用于管理本地安装的任何包。它跟踪安装了哪些包以及它们依赖哪些依赖项。它还允许你指定要使用的特定包版本。

所有 package.json 都需要以下信息：

- "name" – 必须全部小写且不包含空格。
- "version" – 使用 major.minor.patch 形式的语义化版本控制。

你可以通过运行 npm init 命令在目录中创建 package.json 文件。这会询问一些问题，用于填充文件。如果你不想经历回答所有问题的过程，可以使用 --yes 或 -y 标志跳过问题并使用默认选项：

```
npm init --yes
```

你也可以使用 npm set 命令设置大多数默认选项：

```
npm set init.author.email "daz@sitepoint.com"
npm set init.author.name "DAZ"
npm set init.license "MIT"
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_622_0.png)

## README

大多数项目在根目录下都会有一个名为 README 的文件。这些文件充当应用程序的文档，并包含有关它的信息。如果将描述字段留空，npm 将使用 README 文件的第一行作为描述。

package.json 文件最强大的功能之一是它包含项目依赖项的所有信息。因此，如果你克隆他人的项目，所需包的所有信息都包含在 package.json 文件中。npm 还使得从项目根目录内输入以下命令即可轻松安装运行应用程序所需的所有包：

```
npm install
```

这将下载并安装所有必要的包，以及任何依赖项。

npm 5 引入了 package-lock.json 文件，当对 node_modules 目录或 package.json 文件进行任何更改时，会自动创建该文件。它充当项目在任一时间点所用包的精确快照，并有助于避免包更新并与其某些依赖项的最新版本冲突时引起的问题。

## 全局安装

也可以全局安装包，以便它们在机器上的任何目录中都可系统范围内使用。虽然这听起来一开始可能是个好主意，但通常不推荐，因为包文件不会与项目一起保存（它们安装在机器的系统文件夹中），并且 package.json 文件中不会将包作为依赖项引用。

但是，在某些情况下，全局安装包是有意义的。这通常是在包将在系统范围内使用，而不仅仅是针对特定项目时。

要全局安装包，需要将 global 标志添加到 install 命令中：

```
npm install --global lodash
```

也有某些情况，同时进行全局安装和本地安装是有意义的。Lodash 就是一个很好的例子。你可能希望它在系统上可用，以便在 Node REPL 中尝试代码时能快速访问该库，但你可能也希望将其作为你构建的 Web 应用程序中的特定依赖项。如果你没有本地安装它，这意味着代码在你的机器上运行正常（因为你有全局安装），但在没有全局安装 Lodash 的机器上将无法运行。最简单的解决方案是同时全局和本地安装包。这没有问题，只是意味着文件存在于机器上的两个（或更多）不同位置。

## 权限

全局安装包时需要小心权限问题。本地安装时，你是将包安装到当前用户拥有所有权且有权修改的目录中。全局安装时，有时需要将包安装到你无权访问的系统目录中。这意味着你通常需要以“超级用户”身份登录才能安装它们。这样做存在一些安全问题，如果包试图修改或写入任何文件，也可能存在权限问题。

npm 网站24上解释了修复此问题的三种方法。





## 列出已安装的包

你可以使用 `ls` 命令列出所有本地安装的包：

```
npm list
```

这通常会产生比预期更长的列表，因为它还列出了作为依赖项安装的包。列表以树形结构呈现，显示依赖层次结构。

如果你只想查看直接安装的包，可以使用 depth 标志，值设为 0：

```
npm list --depth=0
```

这将仅列出应用程序的直接依赖项（包括 devDependencies）。

你可以通过添加 `--global` 或 `-g` 标志来查看哪些包已全局安装：

```
npm list --global
```

## 更新包

你可以运行以下命令来查看已安装的包是否有更新：

```
npm outdated
```

这将显示 `package.json` 中列出的、且有比当前安装版本更近的版本可用的任何包列表。

值得不时使用此命令检查是否有可用更新，因为保持包最新通常是有益的。

npm 使用 update 命令可以轻松将包更新到最新版本。例如，你可以使用以下命令将 Jest 更新到最新版本：

```
npm update jest
```

你可以通过简单输入以下命令来更新目录中的所有包：

```
npm update
```

要查看全局安装的包是否过时，请运行以下命令：

```
npm outdated -g
```

如果任何全局包需要更新，可以使用 update 命令，但需要添加 --global 或 -g 标志：

```
npm update --global
```

## 卸载包

你可以使用 npm 的 uninstall 命令卸载包：

```
npm uninstall lodash
```

这将从 node_modules 目录中删除该包。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_626_0.png)

## 使用 npm 删除包

你可以通过从 node_modules 目录中删除其目录来轻松删除本地安装的包，但最好使用 npm，因为它还会处理删除任何冗余依赖项，并更新 package.json 文件以反映更改。

要从 package.json 的依赖项中删除它，你需要使用 save 标志：

```
npm uninstall --save lodash
```

如果它是作为 devDependency 安装的，你需要添加 --save-dev 标志以从 package.json 文件中删除它：

```
npm uninstall --save-dev jest
```

全局包可以通过在 uninstall 命令中添加 --global 或 -g 来卸载：

```
npm uninstall --global lodash
```

## 别名

npm 为常用命令提供了一些别名，可用于减少按键次数。

- i 是 install 的别名
- un 是 uninstall 的别名
- up 是 update 的别名
- ls 是 list 的别名

## Yarn

Yarn[25] 最近作为 npm 的流行替代方案出现。它的开发旨在绕过 npm 在包安装速度和一致性方面的一些问题，以及与 npm 允许包在安装时运行相关的一些安全问题。

由于 Yarn 会缓存包，因此它通常比 npm 安装包快得多。它有一组略有不同的命令，但通常以与 npm 相同的方式工作。

## 内容分发网络

内容分发网络（CDN）是分布式服务器系统，可根据用户的地理位置向用户提供 JavaScript、CSS 或图像文件等 Web 资源。这意味着它们能够以高度可用性快速高效地交付内容。这些资源也会缓存在用户的机器上，这意味着下载资源所需的请求更少。在为 jQuery 等流行库使用 CDN 时，这尤其有益。这是因为一旦用户从某个网站下载了文件，它就会被缓存，然后可以被其他网站再次使用，而无需另一个网络请求。

unpkg[26] 是一个全球内容分发网络（或 CDN），允许你在网页中引入 npm 上的任何包，而无需在自己的机器上安装它。使用 CDN（例如 unpkg）是将 npm 包快速添加到项目中的好方法，尤其是当你只是想测试一下时。但使用这种方法有一些缺点。有些库（例如 React）将处理负担放在了浏览器上，而不是在代码转译时。在实验时这没问题，但在生产环境中，这会对浏览器造成过大负担，并导致用户体验不佳。因此，你最终需要考虑使用 Webpack 等构建工具来管理所使用的任何外部库，出于这个原因，这将在本章后面介绍。

## 部署 JavaScript

在部署 JavaScript 程序时，是时候考虑优化代码了。如果你使用了多个外部库和大量模块，可能会有大量文件需要包含在 HTML 文件中。一种方法是为每个 JavaScript 文件简单地包含一个不同的 `<script>` 标签。然而，出于多种原因，这并非最佳：

- 脚本必须按正确顺序包含。
- 每个文件都代表向服务器发出的单独请求。
- 文件会很大。

解决方案是将所有脚本合并为一个缩小和压缩的文件。此文件通常命名为 bundle.min.js，以表示它是多个文件捆绑在一起并已缩小。将所有文件合并为一个文件并缩小和压缩它后，下一步是将其添加到 HTML 文件中。`<script>` 标签的最佳位置是在页面末尾，紧贴 `</body>` 结束标签之前，这正是我们在所有示例中使用的位置：

```
<!doctype html>
<html lang='en'>
<head>
    <meta charset='utf-8'>
    <title>Ninja JavaScript</title>
</head>
<body>
    ...
    <script src='bundle.min.js'></script>
</body>
</html>
```

这将确保在处理 JavaScript 代码之前页面已加载完成。

## 转译代码

代码转译器将 JavaScript 代码转换为 JavaScript 代码！这听起来可能很奇怪，但这全是因为浏览器难以跟上 ECMAScript 版本快速变化的步伐。代码转译器允许你使用最新版本的 ECMAScript 编写代码，使用所有最新功能，然后将其转换为与大多数浏览器兼容的旧版 JavaScript。

最近转译器最常见的用途是允许开发者使用 ES6 编写代码，然后将其转译为大多数浏览器广泛支持的 ECMAScript 5。这有助于促进 ES6 代码的快速采用，并意味着它可以用于生产代码和教程。反过来，这可能促使浏览器厂商快速将 ES6 功能实现到其浏览器引擎中。

大多数 ES6 功能现在已在最新的浏览器中实现，但这可能不会使转译器变得多余。开发者总是想要使用最新的语言功能，而浏览器引擎总是会稍微落后（尽管浏览器厂商现在实现功能的速度_快得多_）。这也意味着你可以确保部署的代码在受众中仍在使用的任何旧浏览器上都能正常工作。

Babel[27] 是将最新版本的 ECMAScript 转换为旧版 JavaScript 最流行的转译器。

## 缩小

缩小是从代码中删除任何不必要的字符以减小文件大小的过程。这包括所有注释、空格和其他多余字符。

有可用于此的工具，称为 _缩小工具_。一些流行的选择包括：

- YUI Compressor[28]





- Google 的 Closure29

- UglifyJS30

这些工具还可以将变量和函数名更改为单个字母。这通常被称为代码混淆，因为它会使代码更难以阅读。它们还会尝试采用优化来使代码运行得更快。例如，下面是我们在本章开头创建的 myMaths 对象，在将其转换为 ES5 然后使用 UglifyJS 压缩后：

```javascript
var myMaths={square:function(n){return n*n},sum:function(n,t){return t&&(n=n.map(t)),n.reduce(function(n,t){return n+t})},mean:function(n){return this.sum(n)/n.length},variance:function(n){return this.sum(n,n.length-this.square(this.mean(n))}};
```

如您所见，它的体积显著更小，但阅读和理解起来要困难得多！

压缩代码会对文件的总体大小产生重大影响，使其下载和运行速度更快。这也意味着您的代码可以使用描述性命名约定并添加详细注释，因为这些内容会被压缩工具删除。作为一般准则，您应该在开发中使用带有详细注释和描述性的代码，在生产环境中使用压缩后的代码（因为最终用户无需阅读注释）。

文件还可以在服务器上使用 gzip 等文件压缩工具进行压缩，这可以大幅减小文件大小。在生产环境中同时使用代码最小化和文件压缩意味着 JavaScript 文件仅为原始大小的一小部分，从而大大加快下载速度。

## 文件夹结构

随着应用程序变得越来越大，您需要开始考虑采用更有条理的方法来组织文件。您可以随心所欲地组织文件，但有一些常用于目录名称的约定值得了解。

## 根文件

在任何文件夹结构的根目录下，您都会找到一个名为 `index.html` 的文件。这传统上是 Web 浏览器默认加载的页面，尽管可以通过编程服务器对请求的响应方式，指示其加载 *任何* 文件。

对于小型项目（例如本书中的大多数示例），通常可以将 *所有* JavaScript 放入根目录中的单个文件中。该文件通常称为 `main.js`、`index.js`、`app.js` 或类似名称。随着项目变大，您会发现将不同功能部分分离到不同模块中，然后使用此文件作为加载任何模块的 *入口点* 很有帮助。您还可能希望将所有 JavaScript 移动到一个名为 `js`、`scripts` 或类似名称的单独文件夹中。

同样，习惯是在根目录中保留一个 CSS 文件，或将多个 CSS 文件保存在名为 `CSS`、`stylesheets` 或类似名称的文件夹中。

## src 文件夹

需要转译的代码通常放在名为 `src`（"source" 的缩写）的文件夹中。然后，转译器可以将 JavaScript 代码编译到不同位置的单个文件中（通常是根目录或 `dist` 文件夹）。

## dist 文件夹

来自 `src` 文件夹的任何转译代码的输出通常放在名为 `dist`（"distribution" 的缩写）的文件夹中。这是部署时实际分发的应用程序代码的唯一部分。尽管 src 文件夹中可能有许多不同的文件，但转译的结果通常意味着 dist 文件夹中只有一个 JavaScript 文件，通常称为 bundle.js，如果还进行了压缩，则称为 bundle.min.js。

## lib 文件夹

任何模块通常都存储在名为 lib（“library”的缩写）的文件夹中，该文件夹通常位于 src 文件夹内。第三方库通常放在名为 vendor 的文件夹中，尽管有时也会放在 lib 文件夹中。

> **第三方代码**
>
> 使用 npm 安装的任何第三方代码都将安装到名为 `node_modules` 的目录中。这可以配置为使用不同的文件夹名称，但为保持一致性，最好遵循此约定。

如果您只使用少量模块，可以将它们全部保留在 lib 目录的根目录下，但随着应用程序规模的增长，您可能需要开始考虑如何将模块组织到单独的文件夹中。

## 按类型组织

这种结构为项目中将使用的不同类型的文件（例如 JavaScript、CSS、图像和测试）设置了文件夹。然后，所有 JavaScript 文件都放在 JS 文件夹中，所有样式表文件都放在 CSS 文件夹中，所有 HTML 文件都放在 views 文件夹中，等等。

基于类型的典型文件夹结构可能如下所示：

- src
  - CSS
  - JS
  - views
  - tests
- dist
  - index.html
  - bundle.min.js
- package.json
- node_modules
- README

## 模块化组织

这种结构按 _功能_ 而非 _类型_ 对文件进行分组。因此，与其将所有 JavaScript 文件放在一个位置（基于类型），不如将与某个特定功能相关的所有文件放在同一个文件夹中。例如，与功能 X 相关的所有 JavaScript 文件、样式表、视图和测试都将放在名为 `featureX` 的文件夹中。

这种方法有许多优点，尤其是在大型项目中：

- 它将与特定功能相关的所有代码都保存在一个地方，使其易于查找。
- 它可扩展 – 模块可以根据需要增长以包含自己的文件结构和子目录。
- 它允许开发人员在不影响其他功能的情况下处理特定功能。在团队合作时，这尤其有用。
- 这种方法的模块化特性使得用一个功能替换另一个功能变得容易，而不会影响项目的其余部分。
- 每个模块都是自包含的，使其易于测试。

典型的模块化文件夹结构可能如下所示：

- src
  - index.html
  - lib
    - app
      - app.js
      - app.css
      - app.test.js
    - moduleA
      - moduleA.html
      - moduleA.js
      - moduleA.css
      - moduleA.test.js
    - moduleB
      - moduleB.html
      - moduleB.js
      - moduleB.css
      - moduleB.test.js
- dist
  - index.html
  - bundle.min.js
- package.json
- node_modules
- README

请注意，app 文件夹用于主应用程序本身使用的 *共享* 资源。

还请注意，如果模块本身开始变大，则在每个模块的目录中，您可能会开始为 JavaScript、CSS 和测试创建子目录，而不是单个文件。

## 从小处着手

我个人建议，任何项目都只从根文件开始：*index.html*、*main.js* 和 *main.css*。

随着项目开始增长，您可以使用应用程序文件夹来存放特定于应用程序的 JavaScript 和 CSS 代码，以及任何测试和 HTML 视图。

如果您开始转译代码，应该考虑将原始代码保留在 *src* 目录中，并将代码转译到 *dist* 目录。

如果项目进一步增长，您可能会开始将代码分离到需要各自文件夹的独立模块中，尤其是当项目由开发人员团队共同开发时。

选择目录结构时，重要的是它对您有效且保持一致。还要记住，您的代码结构必须与您选择使用的任何第三方工具兼容。大多数工具都允许您配置目录结构以满足您的需求，尽管有时坚持使用它们的约定更容易。

## Webpack

Webpack 是一个模块打包工具，它将项目中使用的所有 JavaScript 文件打包到一个文件中。

Webpack 还使用“加载器”的概念，允许您执行诸如以下任务：

- 转译代码
- 压缩代码
- 代码检查
- 测试代码
- 将 CSS 预处理器文件（例如 Sass、Less 或 Stylus）编译为标准 CSS 文件。

Webpack 的加载器还允许您将多个 CSS 和图像文件编译到单个目标文件夹中。还可以编写自己的加载器文件来自动执行特定任务。

Webpack 是管理现代 JavaScript 项目并为其部署做好准备的重要工具。我们将了解如何安装 Webpack，以及如何使用它的几个示例。这些示例将仅关注打包 JavaScript 文件，但您可以查看文档，了解如何对 CSS 做同样的事情。

## Webpack 示例

要开始，我们需要创建一个名为 webpack-example 的新文件夹，然后在终端中导航到该文件夹并创建一个 package.json 文件：




npm init -y

接下来，我们使用 npm 安装 Webpack。由于它仅作为开发过程的一部分使用，我们使用 --save-dev 标志：

```
npm install --save-dev webpack
```

Webpack 现在应该已添加到 package.json 文件的 devDependencies 属性中。

Webpack 基本上将文件捆绑到一个输出文件中。为了测试，我们将尝试使用已安装的 Lodash。如果您之前没有安装 Lodash，请立即使用以下命令安装：

```
npm install lodash --save
```

现在创建一个名为 webpack.html 的简单 HTML 文件，包含以下代码：

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Webpack Example</title>
</head>
<body>
<script src='bundle.js'></script>
</body>
</html>
```

这个页面实际上什么也不做，尽管它引用了一个名为 bundle.js 的文件。该文件将由 Webpack 创建。按照惯例，输出文件称为 bundle.js，因为它是将所有 JavaScript 文件捆绑为单个文件的结果。

接下来我们需要创建一个名为 main.js 的 JavaScript 文件，包含以下代码：

```
import _ from 'lodash';
console.log(_.now());
```

这使用 ES6 模块语法导入 Lodash 库，并将其赋给变量 _，该变量充当库的命名空间（您可以将其赋给任何变量名，但由于库名的原因，_ 符号是惯例）。然后我们调用 Lodash 的 now() 并使用 console.log() 在控制台中显示结果。now() 方法仅返回自纪元以来的秒数。

单独运行这段代码无法工作，但我们可以使用 Webpack 来处理从 node_modules 目录导入 Lodash 库。为此，我们只需在终端中运行以下命令：

```
./node_modules/.bin/webpack main.js bundle.js
```

第一个参数是包含我们代码的文件（"main.js"），第二个参数是我们希望输出写入的文件（"bundle.js"）。

运行此代码后，您应该会注意到已创建一个名为 bundle.js 的新文件。现在，如果您打开 webpack.html 并打开控制台，它应该显示一个表示自纪元以来秒数的数字（撰写时约为 1,500,000,000,000）。这意味着 Lodash 库已成功导入到我们的 main.js 文件中，现在可以使用了。

为了简化事务，今后我们可以创建一个名为 webpack.config.js 的 Webpack 配置文件。这实际上只是一个标准 JavaScript 文件，应保存在目录根目录中，并包含以下代码：

```
module.exports = {
entry: './main.js',
output: {
filename: 'bundle.js',
path: __dirname
}
};
```

可以在终端中使用以下代码行运行它：

```
./node_modules/.bin/webpack
```

我们可以使用 npm 来简化此操作。将 package.json 文件中的 "scripts" 属性更新为以下内容：

```
"scripts": {
  "test": "echo \"Error: no test specified\" && exit 1",
  "build": "webpack"
}
```

现在您可以使用以下命令运行 Webpack：

```
npm run build
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_638_0.png)

## 运行其他进程

上述技术可用于运行其他进程，方法是将它们作为 scripts 对象的属性添加。然后可以使用 npm 的 run 命令运行指定的代码。

属性名 build 是任意的（尽管是惯例），可以命名为任何名称……甚至 webpack。

## Quiz Ninja 项目

我们现在将在本章学到的一些想法应用到我们的测验项目中。首先，我们将把代码移到单独的模块中。我们将为 view 对象创建一个模块，为 game 对象创建另一个模块，再为我们的实用函数 random() 和 shuffle() 创建一个模块。我们还将更新文件结构，将所有源文件保存在 src 文件夹中，然后使用 Webpack 将它们全部编译到 dist 文件夹中。

要开始，创建一个名为 quiz（或类似名称）的文件夹，在终端中导航到它，并输入以下代码：

```
npm init
```

回答所有问题以创建一个类似于下面的 package.json 文件。

```json
{
"name": "quiz-ninja",
"version": "1.0.0",
"description": "A JavaScript quiz.",
"main": "main.js",
"scripts": {
"test": "echo \"Error: no test specified\" && exit 1"
},
"keywords": [
"quiz",
"ninja",
"javascript"
],
"author": "DAZ",
"license": "MIT"
}
```

现在我们需要创建目录结构。在目录根目录下创建一个名为 dist 的文件夹，并将 index.html 和 styles.css 文件复制到其中。

## 模拟示例

dist 目录通常仅用于存放从 src 目录编译而来的文件。在实际中，您可能会使用某种预处理器来创建 HTML 和 CSS 文件。在本示例中，我们只是假设这种情况已经发生，index.html 和 styles.css 已编译到 dist 目录中。

我们还需要对 index.html 文件进行小更新，以便它加载 dist 目录中的 JavaScript 文件 bundle.min.js，这是 Webpack 将构建的文件：

```
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="description" content="A JavaScript Quiz Game">
<title>Quiz Ninja</title>
<link rel="stylesheet" href="styles.css">
</head>
<body>
<section class="dojo">
<div class="quiz-body">
<header>
<div id="timer">Time:
<strong>20</strong>/<strong>0</strong></div>
<div id="score">Score:
<strong>0</strong>/<strong>5</strong></div>
<div id="hiScore">High Score:
<strong>0</strong></div>
<h1>Quiz Ninja!</h1>
</header>
<div id="question"></div>
<div id="response"></div>
<div id="result"></div>
<div id='info'></div>
<button id='start'>Click to Start</button>
</div>
</section>
<script src='bundle.min.js'></script>
</body>
</html>
```

现在我们将在 src 目录中创建 JavaScript 模块。在根目录下创建 src 文件夹，并将以下内容保存到名为 utilities.js 的文件中：

```
function random(a,b=1) {
// if only 1 argument is provided, we need to swap the
// values of a and b
if (b === 1) {
[a,b] = [b,a];
}
return Math.floor((b-a+1) * Math.random()) + a;
}

function shuffle(array) {
for (let i = array.length; i; i--) {
let j = random(i)-1;
[array[i - 1], array[j]] = [array[j], array[i - 1]];
}
}

export {
random,
shuffle
}
```

这包含了我们将使用的实用函数 random() 和 shuffle()。将它们分离到自己的模块中是一个好主意，因为这将使未来项目中更新和使用它们变得更加容易。

下一个模块将包含测验本身的代码。将以下代码保存到 quiz.js 中：

```
import { random, shuffle } from './utilities.js';

const view = {
score: document.querySelector('#score strong'),
question: document.querySelector('#question'),
result: document.querySelector('#result'),
info: document.querySelector('#info'),
start: document.querySelector('#start'),
response: document.querySelector('#response'),
timer: document.querySelector('#timer strong'),
hiScore: document.querySelector('#hiScore strong'),
render(target,content,attributes) {
for(const key in attributes) {
target.setAttribute(key, attributes[key]);
}
target.innerHTML = content;
},
show(element){
element.style.display = 'block';
},
hide(element){
element.style.display = 'none';
},
setup(){
this.show(this.question);
this.show(this.response);
this.show(this.result);
this.hide(this.start);
this.render(this.score,game.score);
this.render(this.result,'');
this.render(this.info,'');
this.render(this.hiScore, game.hiScore());
},
teardown(){
this.hide(this.question);
this.hide(this.response);
this.show(this.start);
this.render(this.hiScore, game.hiScore());
},
buttons(array){
return array.map(value =>
  `<button>${value}</button>`).join('');
};
},

const game = {
start(quiz){
console.log('start() invoked');
this.score = 0;
this.questions = [...quiz];
this.view.setup();
this.secondsRemaining = 20;
this.timer = setInterval( this.countdown , 1000 );
this.ask();
},

countdown() {
game.secondsRemaining--;
view.render(view.timer, game.secondsRemaining);
if(game.secondsRemaining <= 0) {
game.gameOver();
}
},

ask(name){
console.log('ask() invoked');
if(this.questions.length > 2) {
shuffle(this.questions);
this.question = this.questions.pop();
const options = [this.questions[0].realName,
this.questions[1].realName,
this.question.realName];
shuffle(options);
const question = `What is ${this.question.name}'s real
name?`;
view.render(view.question, question);
view.render(view.response, view.buttons(options));
}
else {
this.gameOver();
}
```




},
check(event){
    console.log('check(event) invoked')
    const response = event.target.textContent;
    const answer = this.question.realName;
    if(response === answer){
        console.log('correct');
        view.render(view.result,'Correct!',{'class':'correct'});
        this.score++;
        view.render(view.score,this.score);
    } else {
        console.log('wrong');
        view.render(view.result,'Wrong! The correct answer was ${answer}','class':'wrong');
    }
    this.ask();
},
gameOver(){
    console.log('gameOver() invoked')
    view.render(view.info,`Game Over, you scored ${this.score} points${this.score === 1 ? 's' : ''}`);
    view.teardown();
    clearInterval(this.timer);
},
hiScore(){
    const hi = localStorage.getItem('highScore') || 0;
    if(this.score > hi || hi === 0)
    localStorage.setItem('highScore',this.score);
    return localStorage.getItem('highScore');
};
export {
    view,
    game
}

这与我们之前在 main.js 中使用的 view 和 game 对象的代码相同，但通过在末尾使用 export 声明将其制成了一个模块。我们还在开头导入了 utilities.js 模块，这使我们可以在该模块中使用 random() 和 shuffle() 函数。

接下来，我们需要更新 main.js 以导入它们：

```javascript
import { view, game } from './quiz.js';

const url = 'http://spbooks.github.io/questions.json';

fetch(url)
.then(res => res.json())
.then(quiz => {
  view.start.addEventListener('click', () =>
    game.start(quiz.questions, false);
  view.response.addEventListener('click', (event) =>
    game.check(event), false);
});
```

此文件将作为入口点，Webpack 将查看此文件并确定加载哪些模块。

接下来，我们将使用 Webpack 为部署准备代码。这将涉及使用 Babel 将代码转译为 ES5，并使用 Babili 插件压缩代码。压缩后的代码将放置在 dist 目录中的单个文件内。

为此，我们需要在本地安装 Webpack，以及 Babel、一些 Babel 模块和 Babili 插件：

```bash
npm install --save-dev webpack babel-core babel-loader babel-preset-env babili-webpack-plugin
```

我们使用 --save-dev 标志来安装这些模块，因为它们都仅在开发中使用。

接下来，我们需要配置 Webpack。在根目录中创建一个名为 webpack.config.js 的文件并添加以下代码：

```javascript
const webpack = require('webpack');
const BabiliPlugin = require("babili-webpack-plugin");

module.exports = {
  context: __dirname + '/src',
  entry: './main.js',
  output: {
    path: __dirname + '/dist',
    filename: 'bundle.min.js'
  },

  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['env']
          }
        }
      }
    ]
  },

  plugins: [
    new BabiliPlugin(),
    new webpack.DefinePlugin({
      'process.env': {
        'NODE_ENV': JSON.stringify('production')
      }
    })
  ]
};
```

context 和 entry 属性告诉 Webpack 获取 /src/main.js 中的代码，而 output 属性告诉它将转译后的代码放置在 /dist/bundle.min.js 中。rules 属性包含将最新版本的 ECMAScript 转译为 ES5 代码的标准规则。我们还在 plugins 属性中添加了对 Babili 插件的引用，该插件将压缩输出。

要将其作为构建脚本运行，请将以下行添加到 package.json 文件的 "scripts" 属性中：

```json
"build": "webpack --progress --colors --profile"
```

## 标志

与上面的 webpack 命令一起使用的标志在转译 JavaScript 时非常常见。--progress 将显示 Webpack 运行时的情况，--colors 将以不同颜色显示所有内容。--profile 标志将使 Webpack 显示构建每个部分所需的时间，这有助于识别构建过程中的任何瓶颈。

我们的最后一项工作是运行构建脚本：

```bash
npm run build
```

这应该在 dist 目录中创建一个名为 bundle.min.js 的文件。它包含应用程序所需的所有 JavaScript，只需一个压缩文件，无需在运行时加载任何外部库。

在浏览器中加载 index.html 来试玩游戏：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_648_0.png)

### 15-2. Quiz Ninja

虽然本章没有更改测验游戏的功能，但我们已创建模块化结构，并将源文件与部署文件分开。如果此项目要公开部署，则只有 dist 目录中的文件才会实际分发。src 目录中的文件仅用于开发。

这使得代码在未来更易于维护，同时确保分发的代码使用最佳文件大小并在大量浏览器中运行。在编写将部署到服务器的 JavaScript 时，这两者都是需要考虑的重要任务。

## 章节总结

- JavaScript 库提供方法来使常见任务更容易实现。
- 库可以使编程容易得多，但你应该仔细考虑是否需要库，以及哪个最适合你的需求。
- jQuery 和 Lodash 是两个流行的库，提供大量有用且经过良好测试的函数。
- npm 和 Yarn 是包管理器，可用于安装 JavaScript 包以及它们所需的任何依赖项。
- 模块是自包含的代码片段，提供可以在其他文件和其他模块中使用的函数和方法。
- ES6 添加了对模块的支持，允许将代码抽象为自包含的文件并导入到另一个文件中。
- MVC 模式用于将代码组织为负责应用程序不同元素的不同部分。
- 模板文件可用于将视图代码与 JavaScript 分离；它们还允许使用动态代码和编程逻辑来生成标记。
- React 和 Vue.js 是流行的 JavaScript 视图库，用于渲染组件并跟踪其状态。
- 缩小是从代码中删除任何冗余字符以减小其文件大小的过程。
- 文件可以在服务器上使用 gzip 压缩工具进行压缩。
- Webpack 可用于将多个文件打包成一个包，并自动执行常见任务，例如转译、压缩代码和运行测试。
- 在部署代码之前，应将其合并为单个文件、缩小并压缩。script 标签应放置在 </body> 标记之前，以确保脚本运行前页面上所有元素都已加载。

在下一章中，我们将探讨下一版 JavaScript 的一些功能，以及使用 JavaScript 可以构建的一些想法。

# 第 16 章

## 下一步

我们正在接近成为 JavaScript 忍者之路的终点。但当一段旅程结束，另一段旅程开始。现在是时候提升你的 JavaScript 忍者技能了。在本最后一章中，我们将了解 JavaScript 未来的发展。我们还将探讨如何成为更好的程序员，并提供一些关于如何运用你新掌握的 JavaScript 编程技能的想法。

在本章中，我们将涵盖以下主题：

- JavaScript 的未来
- 带你进入下一级的忍者技能
- JavaScript 开发的项目想法。

### JavaScript 的未来是什么？

这是 JavaScript 语言的一个激动人心的时代。它正在以快速的速度发展，其新的年度发布计划意味着它能够快速适应开发人员不断变化的需求。JavaScript 引擎实现最新功能的速度也在加快，因此这些功能可用得更早。年度发布周期意味着每个版本中包含的新功能不那么多，到目前为止，ES2018 的前景中没有任何重大变化。迄今为止提出的更改包括：

- 允许使用条件代码动态导入模块。
- 扩展运算符的新功能。
- 访问全局对象的标准方式。
- 支持异步迭代，允许你异步执行循环。这意味着代码可以在上一个任务完成之前进入循环的下一次迭代。
- 许多其他改进，特别是在正则表达式方面。

如你所见，没有重大变化，但随着时间的推移，JavaScript 将随着每次增量继续作为一种语言发展。年度发布周期应该给开发人员时间来学习任何新功能并保持技能更新。

### WebAssembly

WebAssembly 是一项新兴标准，提供将 C 或 C++ 等低级编程语言编译为可在浏览器中运行的代码的能力。由于 WebAssembly 是二进制格式，因此其速度比 JavaScript 快得多。这意味着需要更多原始速度和处理能力的应用程序可以在浏览器中运行，而无需插件。

WebAssembly 不是 JavaScript 的替代品。相反，它是一种互补技术。JavaScript 仍将用于大多数 Web 应用程序，但 WebAssembly 代码将在需要时能够从 JavaScript 应用程序中运行。WebAssembly 提供了一个令人兴奋的前景，即浏览器将能够运行更强大的应用程序，这些应用程序在与原生应用程序相似的级别上运行。它将特别有助于提高标准的



在线游戏，以及科学建模和物联网的应用。随着WebAssembly变得更加普及，它很有可能会慢慢但肯定地开始取代JavaScript成为编译目标。开发人员最终将开始使用工具在部署前将代码编译为WebAssembly，而不是JavaScript。

## JavaScript Fatigue

**JavaScript fatigue** 是过去几年创造的一个术语，用来描述JavaScript库、工具和框架的爆炸式增长，以及它们来来去去的速度。跟上当前的JavaScript趋势可能非常困难和令人疲惫，尤其是当有工作要做的时候！

许多人，尤其是初学者，常常会被现在仅仅为了制作一个简单的Web应用就需要学习的大量不同技术所压倒。阅读充满技术术语和缩写的在线教程并不罕见，例如ES6、jQuery、React、Redux、WebPack、Babel、TDD、Jest、Git、async、OOP、functional-style、npm、Node.js、Yarn、SQL、NoSQL、图数据库……难怪有些人会觉得这一切都那么令人困惑！

希望，阅读本书在很大程度上已经解释了许多术语的含义，以及不同的库和框架如何融入你的工作流程。你还应该记住，你可以只使用纯正宗的原生JavaScript就能完成很多工作。你可以使用一些HTML文件、一点CSS和一个单一的JavaScript文件就能走得很远。

现代JavaScript当然拥有丰富多样的生态系统，这意味着有大量工具可供选择。起初这可能令人望而生畏，但事实上，有大量选择可供使用是一件好事。你只需要在何时以及如何选择使用哪些工具方面保持自律。

当然，及时了解现代JavaScript实践很有用，但你也需要接受你无法全都做到。尽量跟上任何新兴趋势和发展，但不要觉得必须立即采用它们。如果你开始出现喜新厌旧综合征（当你忍不住被最新的闪亮JavaScript框架吸引时），你将永远没有时间精通任何东西。

向前迈进的最佳方法是避免分析瘫痪，开始编码！你写的代码越多，你就会越开始认识到某个工具可能在哪里帮助改善你的工作流程。随着你变得更有经验，你很快就会知道什么时候是将新工具引入项目的时候。如果你当前的设置运行良好，就没有必要更改它。“如果它没坏，就不要修它”的老话依然适用！

关于此事的一些有趣想法可以在以下文章中找到：

## Ninja Skills

在本书的这个阶段，你应该已经在成为一名熟练的JavaScript程序员的道路上了。但是，随着JavaScript的成熟，围绕它建立了整个生态系统，这意味着忍者程序员不仅需要知道语言的基础知识。你需要发展进一步的技能，使你与普通程序员区分开来。本节概述了几个值得掌握的关键技能，以帮助将你的编程提升到一个新的水平。

## Version Control

版本控制软件允许你跟踪对代码所做的所有更改，因为你的代码的每个版本都被保留，并且可以随时调用。许多人使用一种粗糙的版本控制形式，通过将不同版本的代码保存为不同的文件名，例如“projectV1.js”、“projectV2.js”、“projectV3.js”……等等。这是一种合理的方法，但可能容易出错。如果你以前使用过这种方法，你有多少次在保存前忘记更改名称？它也不提供使用源代码管理工具所能获得的同样好处。

最流行的源代码管理工具之一是Git¹，由Linux的创建者Linus Torvalds编写。Git使你能够回滚到代码的先前版本。你还可以分支代码以测试新功能，而无需更改当前的稳定代码库。Git是一个分布式源代码控制系统，这意味着许多人可以分叉一段代码，独立开发它，然后将他们的任何更改合并回主代码库。

1. http://git-scm.com/

Git使用命令行来发出命令，但有大量的GUI前端可以安装，以提供代码的可视化表示。

如果你在团队中工作，源代码控制是非常宝贵的，因为这意味着不同的开发人员可以在同一段代码上工作，而不必担心在主代码库中造成任何错误。如果任何错误不小心进入主代码库，可以通过回滚到最后一个稳定版本轻松纠正。它还防止你覆盖别人的代码。

有许多在线服务可以托管Git仓库，包括GitHub²、Kiln (https://www.fogcreek.com/kiln/)、Bitbucket³和Codeplane⁴。它们可以用于托管在线Git仓库，然后可以由其他开发人员分叉，使其特别适用于团队项目。其中一些服务使所有代码公开，因此通常被开源项目用于托管源代码；其他服务保持代码私有，用于托管个人或商业项目。

作为一名忍者JavaScript开发人员，将Git集成到你的日常工作流程中将使你的生活轻松得多。你可以在Shaumik Daityari的Jump Start Git中了解更多关于Git的信息⁵。

### Keep Your Knowledge Up to Date

JavaScript的世界变化迅速，而且每年都在加快。你需要确保你及时了解最近的发展和最佳实践。以下是一些你可以保持知识最新的建议：

- 订阅SitePoint的JavaScript频道等博客。
- 写自己的博客。
- 在Twitter上关注其他JavaScript开发人员。
- 参加会议或当地聚会。
- 阅读杂志文章。
- 为开源项目做贡献。
- 加入本地或在线用户组。
- 收听播客。

## Use Common JavaScript Coding Patterns

一个**模式**是解决常见问题并代表最佳实践的一段代码。在JavaScript存在的时间里，已经出现了一些模式，它们有助于编写可维护的代码，这些代码已被证明有效。在JavaScript开发中，模式是实现特定目标的公认方式，通常是因为它是做这件事的最佳方式。

使用标准编码实践的另一个优势是，它使开发人员之间共享代码变得不那么痛苦。如果你使用相同的风格和术语，开发人员会发现更容易跟随你的代码。模式通常附有名称（例如，我们之前见过的IIFE模式）。这使得讨论不同的模式更容易，因为名称可以明确引用。

反模式是被接受的不良实践的一段代码。它们通常造成的问题比解决的问题多，应该避免。不使用`const`、`let`或`var`来声明变量是反模式的一个例子。这会污染全局命名空间，并增加名称冲突的可能性。反模式的另一个例子是基于“浏览器嗅探”而不是用户功能检测来分叉你的代码。本书中已经提到的其他例子包括使用`Function()`构造函数声明函数、使用`document.write()`、使用`new Array()`和`new Object()`构造函数创建数组和对象而不是使用字面量`[]`和`{}`，以及不以分号结束语句。什么被视为反模式也可能变得有点教条：许多开发人员认为扩展Object.prototype（猴子补丁）是反模式，而相当大的多数人会争论说拥有复杂的、深度嵌套的类也是反模式。

随着你编写更多JavaScript，尽量遵循尽可能多的模式和约定是个好主意。它们将使你免于重新发明轮子，并帮助你编写可重用的、更容易让他人阅读的代码。了解更多JavaScript模式的好资源是Addy Osmani的Learning JavaScript Design Patterns⁶。

另一个好做法是遵循编码风格指南。这些通常由开发人员团队编写，以确保他们就如何编写代码达成一致。Airbnb将他们的公开可用⁷，它不仅包括编码风格建议，还解释了背后的理由。它肯定会成为你自己的风格指南的一个良好起点或模板。你还可以配置一些代码检查工具来帮助你坚持特定的风格指南。

Eric Elliot的文章Elements of JavaScript Style⁸包含一些出色的指导方针，将帮助你改进编码风格（并希望理解背后的理由）。

### Build Things

你可以学习你想要的所有理论，但你实际发展编码风格的唯一方法是出去构建东西。通过将想法付诸实践并解决实际问题，你将真正开始对语言有感觉。没有什么比编写代码更能提高你的技术了。所以开始写吧！在下一节中，有一些你可以做的事情的想法。

### Pair Programming

提升技能的好方法是结对编程。这涉及与另一位开发人员在项目上一起工作，要么当面坐在一起，要么


（更常见的是）通过远程连接机器。它可以在新手和更有经验的程序员之间进行，重点是让更有经验的程序员帮助新手改进编程风格并教他们新技巧。这可能看起来像是一种单方面的体验，但对于有经验的程序员来说，尝试解释困难概念可能非常有帮助，并且通常会让他们自己获得更深入的理解。它还可以加速初学者程序员的发展，因为他们可以在更有经验的程序员的指导下避开常见陷阱。

结对编程也可以在两个能力相近的程序员之间进行，他们共同努力尝试解决问题。这里的好处是，他们可以讨论各自会采用的不同策略，并比较解决问题的不同方法。两双眼睛审查代码也有助于发现粗心的错误，而当你独自工作时，这些错误可能需要很长时间才能发现。

Codeshare^9 是一个可以让你与其他程序员连接的网站。

## 为开源项目做贡献

开源社区负责创建我们许多人每天都在使用的一些优秀软件。它还为我们提供了通过为项目做贡献来回馈社区的绝佳机会，并提供了在拥有大量用户的大型项目上工作的机会，以获得一些经验。

你可以为开源项目做贡献的方式有很多种，这将有助于提升你作为程序员的技能，并让你了解开发软件所涉及的流程。以下是一些你可以参与的想法：

- 帮助修复已发现的 bug
- 运行基准测试
- 编写文档或帮助翻译文档
- 建议新功能
- 实现新功能
- 帮助测试新功能
- 管理项目的留言板
- 为项目提供非官方支持

如果你想了解可以做什么，可以看看 Contributor Ninja^10，它提供了一个需要修复的问题的持续列表。

## JavaScript 开发创意

既然你已经学会了如何用 JavaScript 编程，你可能在想，‘接下来呢？’你需要一个项目！在本节中，我们将探讨你可以用新掌握的编程技能做些什么。

近年来，JavaScript 已经发生了巨大的变化。它不再仅仅被视为一种用于向网页添加下拉菜单和一些效果的简单脚本语言（尽管用于此目的仍然完全没问题）。

以下创意旨在激发你的创造力，并且我相信，能为你的项目带来灵感。这绝不是你可以用 JavaScript 做的事情的完整列表——可能性是无限的，只受你想象力的限制。

## HTML5 游戏开发

HTML5 的出现标志着使用 JavaScript 和其他 HTML5 技术编写的在线游戏大幅增长。此前，大多数在线游戏都是使用 Flash 编写的，因为 JavaScript 被认为太慢。Canvas 的采用以及更快的 JavaScript 引擎现在意味着 HTML5 游戏可以与原生应用程序竞争。WebGL 和浏览器 GPU 的发展意味着在浏览器中运行快速渲染的 3D 游戏现在已成为现实的可能性。

HexGL^11 和 Swooop^12 等现代在线经典游戏突显了仅使用 HTML5 技术可以实现什么。

有许多库可以帮助编写 HTML5 游戏代码。几个优秀的例子是 Jaws 13

## 单页 Web 应用程序

单页 Web 应用程序是顾名思义在浏览器的单个网页上运行的应用程序。它们旨在创造无缝体验，让用户在应用程序中导航时避免感觉正在从一个页面跳转到另一个页面。这通常通过在后台预加载数据来实现，数据存储在后端数据库中，并使用 Ajax 作为 JSON 检索。或者，数据可以使用我们在第 14 章中遇到的 Local Storage API 本地存储。通常会使用 MVC 框架来确保界面快速更新。许多应用程序现在都使用单页 Web 应用程序模型，两个很好的例子是 Strike 待办事项列表应用 15 和 Stack Edit MarkDown 编辑器 16。

## 渐进式 Web 应用程序

渐进式 Web 应用（PWA）是 Google 正在开发的单页 Web 应用程序的演进。其理念是通过预先缓存关键资源，使 Web 应用程序更加可靠和响应迅速。这将使它们加载更快，使用起来更加灵敏，而无需持续的网络连接。PWA 通过使用各种现代 Web API 来实现这一目标，使 Web 应用程序感觉更像原生应用程序，从而为用户提供更好的类应用体验。

## 移动应用开发

Android 和 iOS 不使用 JavaScript 作为其原生编程语言。但是，仍然可以使用 HTML5 技术和 JavaScript 构建应用程序，然后使用诸如 CocoonJS。17 这些工具将 HTML5 应用程序转换为可在 Android 和 iOS 平台上运行的原生代码。因此，你可以仅使用 HTML5 技术和 JavaScript 进行构建，然后部署到多个设备上。

## 桌面应用开发

Electron^18 是一个开源库，允许你仅使用 HTML、CSS 和 JavaScript 构建桌面应用程序。它使用 Chromium（Google Chrome 的开源版本）和 Node.js 来创建可在 Windows、MacOS 和 Linux 上运行的应用程序。这意味着，如果你有桌面应用程序的想法，你已经具备制作所需的技能。

Electron 是由 GitHub 在构建自己的文本编辑器 Atom 时开发的。从那以后，它已成为希望创建 Web 应用程序桌面版本的开发人员的热门选择。它已被用于创建 Slack、Microsoft Visual Studio Code 和 Insomnia 等桌面应用程序。

## Node.js 开发

JavaScript 传统上被认为是一种用于浏览器中客户端编程的前端编程语言。这一切在 Node.js 发布后发生了改变，Node.js 改变了 JavaScript 的格局。Node.js 意味着 JavaScript 可以在不使用浏览器的情况下运行，因此 JavaScript 现在可以用于编写与文件系统交互的服务器端代码或命令行工具。

作为 JavaScript 忍者，你可能无论如何都会安装 Node 以使用许多能让你生活更轻松的工具（例如我们在上一章中看到的 React 和 WebPack）。Node.js 还可以用于编写自己的工具来帮助自动化工作流，或构建服务器端应用程序、链接到后端数据库的动态网站以及 Web API 服务。Node.js 越来越多地用于开发大型网站和应用程序，PayPal、Groupon 和 Yahoo 等公司都在使用它来提供其网站的部分内容。

由于 JavaScript 的异步特性，Node.js 相较于 PHP、Python 和 Ruby 等传统服务器端语言具有许多优势。

18. https://electron.atom.io

它非常适合拥有大量并发用户的实时更新应用程序，因为它能够以非阻塞方式快速处理请求。

如果你想了解更多关于 Node.js 的信息，可以通过阅读 Jim R Wilson 所著的《Node.js 8 正确之道》来了解更多 https://pragprog.com/book/jwnode2/node-js-8-the-right-way。

## 还有更多！

不仅如此——JavaScript 正在成为通过制造商提供的 API 与设备通信的首选语言。所谓的“物联网”包括一系列设备，从手表和虚拟现实头显到家庭自动化设备甚至机器人！掌握 JavaScript 将使你能够编程不断增长的电子设备列表。

## 章节总结

- ECMAScript 的新版本将继续每年发布。每个版本都应该有助于使语言更具表现力且更易于使用。这种快速发布周期应该意味着新功能将更早地在浏览器中实现。
- WebAssembly 是一种新的低级语言，将允许浏览器在 Web 上运行编译代码。这将使在 Web 上运行处理器密集型应用程序成为可能。
- JavaScript 忍者应该使用 Git 等版本控制来管理他们的项目。
- JavaScript 忍者的知识可以通过订阅邮件列表、收听播客、参加演讲和会议、在 Twitter 上关注开发者以及阅读书籍和博客文章来保持最新。
- JavaScript 忍者应该使用经过验证的最佳实践的常见 JavaScript 编码模式。这也使关于代码的沟通更加容易。
- JavaScript 忍者应该编写大量代码并构建东西！




- JavaScript 有多种不同的用途，例如 HTML5 游戏、使用 Node.js 进行服务器端开发、渐进式 Web 应用，甚至使用 Electron 开发的桌面应用。

- JavaScript 越来越多地被用作物联网（IoT）的脚本语言，这意味着它可以用于编程各种设备。

我们的旅程到此结束！希望你享受学习 JavaScript，并将在未来继续提升你的技能。

JavaScript 已超越其最初作为为网页添加效果的基本脚本语言的卑微起点。它现在作为一种强大的语言占据了独特的地位，可以用于在客户端 _和_ 服务器端进行编程。JavaScript 现在正在越来越多地在其他几个平台上可用，将其影响力扩展到 Web 之外。对于这种语言来说，未来无疑是光明的，因为它提供了各种与技术交互的机会。你能做什么的唯一限制就是你的想象力。你还在等什么？开始编程吧，忍者！

