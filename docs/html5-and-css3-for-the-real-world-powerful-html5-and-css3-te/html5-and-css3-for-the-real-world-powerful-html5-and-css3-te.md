# 现实世界的 HTML5 和 CSS3：强大的 HTML5 和 CSS3 技术，今日即可使用







![](img/2b138c20966528ff3745bbe6412f8a7f_0_0.png)















![](img/2b138c20966528ff3745bbe6412f8a7f_4_0.png)


## 关于 Alexis Goldstein

Alexis Goldstein 最初在上高中时（90 年代中期）自学了 HTML，随后获得哥伦比亚大学计算机科学学位。她经营着自己的软件开发和培训公司 aut faciam LLC。在独立创业之前，Alexis 在华尔街科技领域工作了七年，在三家主要公司的现金股票和股票衍生品领域工作，并学会了热爱每日代码审查。她作为 Girl Develop It（一个为女性举办低成本编程课程的团体）的教师和联合组织者，向数百名学生教授了几十门课程。您可以在她的网站 http://alexisgo.com/ 上找到 Alexis。

## 关于 Louis Lazaris

Louis Lazaris 是一位位于加拿大多伦多的自由网页设计师和前端开发人员，自 2000 年表格布局和一像素 GIF 占据行业主导地位以来，他一直从事网页设计行业。近年来，他转向拥抱 Web 标准，并致力于推广最佳实践，帮助开发者及其客户为其项目实现实际目标。Louis 是 SitePoint HTML/CSS 内容的总编辑，在他的网站 Impressive Webs（http://www.impressivewebs.com/）上撰写关于前端代码的博客，并策划 Web Tools Weekly（http://webtoolsweekly.com/），这是一份专注于前端开发者工具的周刊通讯。

## 关于 Estelle Weyl

Estelle Weyl 是一位来自旧金山的前端工程师，自 1999 年以来一直在开发基于标准的无障碍网站。Estelle 在 2007 年 iPhone 发布时开始尝试 CSS3，在使用 CSS3 进行 Web 应用程序开发八年后，她了解（几乎）每个 CSS3 怪癖，并拥有丰富的 HTML5 组件实现经验。她在 http://www.standardista.com/ 上撰写 CSS3 和 HTML5 浏览器支持的教程和详细网格。Estelle 的热情是教授 Web 开发，您会在她在美国和世界各地的会议上就 CSS3、HTML5、JavaScript 和移动 Web 开发表演讲。您可以在 http://estelle.github.io 上找到她的所有演示文稿，并在 http://lanyrd.com/estellewv 上找到她的演讲活动。

## 关于技术编辑

Aurelio De Rosa 是一名（全栈）Web 和应用开发人员，拥有超过 5 年使用 HTML、CSS、Sass、JavaScript 和 PHP 进行 Web 编程的经验。他是 JavaScript 和 HTML5 API 方面的专家，但他的兴趣包括 Web 安全性、无障碍性、性能和 SEO。他也是多个网络的常驻撰稿人、演讲者，以及《jQuery in Action（第三版）》和《Instant jQuery Selectors》的作者。

## 关于 SitePoint

SitePoint 专门为 Web 专业人士出版有趣、实用且易于理解的内容。访问 http://www.sitepoint.com/ 以访问我们的博客、书籍、通讯、文章和社区论坛。您将找到关于 JavaScript、PHP、Ruby、移动开发、设计等方面的大量信息。

致我的母亲，她始终鼓励并相信我。

致我的父亲，他教会了我许多关于发挥全部潜能的知识。我每天都想你。

致 Cakes，我认识的最杰出的人。谢谢你为我所做的一切。我非常珍惜与你共度的每一天。

-Alexis

致 Melanie，世界上最好的厨师。

致我的父母，感谢他们资助了最初的课程，让我进入这个独特的行业。

-Louis

致 Amie，感谢她忍受我，以及 Spazzo 和 Puppers，在我工作时与我依偎。

-Estelle


























































## 前言

欢迎阅读_HTML5与CSS3实战_。很高兴您决定加入我们，一起探索前端网站构建技术中最新、最出色的内容。

如果您已经入手了本书，那么您很可能对HTML和CSS有所涉猎。您甚至可能在标记、样式或脚本的某些方面已经是一名资深专家，现在希望通过深入了解与HTML5和CSS3相关的功能和技术，进一步扩展这些技能。

学习新任务可能会很困难。您可能没有足够的时间去研读这些基于Web的语言的官方文档和规范。您也可能对一些过于技术化的书籍感到反感，这些书作为参考资料很好，但缺乏现实世界中的实用示例。

为此，我们编写本书的目标是通过实践性的动手指导帮助您学习，协助您解决当今构建网站时面临的实际问题——特别关注HTML5和CSS3。

但本书不仅仅是一个循序渐进的教程。在学习过程中，我们将提供大量理论和技术信息，帮助您填补理解上的任何空白——这些新技术的原理和方法——同时我们会尽量不让您被海量的新奇内容压倒。那么，让我们开始吧！

## 谁应该阅读本书

本书面向希望了解最新一代浏览器技术的Web设计师和前端开发人员。您应当已经具备至少中级的HTML和CSS知识，因为我们不会花时间讲解标记和样式的基础知识。相反，我们将重点教授HTML5和CSS3为您带来的新能力。

本书最后两章介绍了一些与HTML5相关的新JavaScript API。这些章节当然需要一些JavaScript的基础知识——但它们对本书其余部分并不关键。如果您不熟悉JavaScript，现在跳过它们也无妨，等更熟悉之后再回来阅读。

## 使用约定

您会注意到，本书贯穿始终使用了某些排版和布局样式来表示不同类型的信息。请留意以下项目：

## 代码示例

本书中的代码将使用等宽字体显示，如下所示：

```
<h1>A Perfect Summer's Day</h1>
<p>It was a lovely day for a walk in the park. The birds were singing and the kids were all back at school.</p>
```

如果代码位于本书的代码存档中，文件名将出现在程序清单的顶部，如下所示：

```
.footer {
background-color: #CCC;
border-top: 1px solid #333;
}
```

如果只显示文件的一部分，这将由单词excerpt指示：

```
border-top: 1px solid #333;
```

如果要将其他代码插入现有示例，新代码将以粗体显示：

```
function animate() {
new_variable = "Hello";
}
```

如果需要现有代码作为上下文，而不是重复所有代码，将显示一个垂直省略号：

```
function animate() {
  ...
  return new_variable;
}
```

某些代码行本应在一行中输入，但由于页面限制我们不得不将其换行。➞表示仅出于格式目的存在的换行，应予以忽略：

```
URL.open("http://www.sitepoint.com/blogs/2015/05/28/user-style-she
➞ets-come-of-age/");
```

## 提示、注释和警告

- **嘿，你！**
  提示会为您提供有用的小指引。

- **咳，打扰一下……**
  注释是与当前主题相关但不关键的有用旁白。您可以将它们视为额外的信息片段。

- **请务必始终……**
  ... 注意这些重要事项。

- **小心！**
  警告将突出显示可能在过程中绊倒您的任何陷阱。

## 补充材料

http://www.learnable.com/books/htmlcss2/

本书的网站，包含链接、更新、资源等。

https://github.com/spbooks/htmlcss2/

本书可下载的代码存档。

http://community.sitepoint.com/

SitePoint的论坛，用于解决任何棘手的Web问题。

books@sitepoint.com

我们的电子邮件地址，如果您需要联系我们以获得支持、报告问题或出于任何其他原因。

## 致谢

我们要特别感谢以下SitePoint和Learnable社区成员，他们为本书这一版做出了宝贵贡献：

Martin Ansdell-Smith、Ilya Bodrov、Jacob Christiansen、Ethan Glass、Gerard Konars、Dityo Nurasto、Thom Parkin、Guilherme Pereira、Jason Rogers、Bernard Savonet和Julian Tancredi。

## Alexis Goldstein

感谢Simon Mackie和Aurelio DeRosa。Simon，您始终让我们保持正确方向，并帮助我们成功驾驭三位合著者，这可不是件小事。Aurelio，您令人难以置信的细致关注、出色的技术专长以及对错误的捕捉，使本书比没有您的巨大贡献时要好得多。感谢我的合著者Louis和Estelle，他们凭借深厚的知识、丰富的经验以及在最新浏览器中发现bug的非凡能力，始终令我印象深刻。特别感谢Estelle的鼓励，我对此深表感激。

## Louis Lazaris

感谢我的妻子，在我参与这个伟大项目期间忍受我不规律的工作时间。感谢我才华横溢的合著者Estelle和Alexis，让我有幸与她们的名字并列，当然还有我们的专家审稿人Aurelio De Rosa，他总是用其出色的技术见解挑战我。特别感谢SitePoint的才华横溢的员工，他们以超专业的方式处理了这个项目及其相关的一切。

## Estelle Weyl

感谢整个开源社区。有了“查看源代码”的选项，我从每个选择使用标记而非插件的开发者那里学到了东西。我特别想感谢Jen Mei Wu和Sandi Watkins，在我开始职业生涯时，她们帮助我指明了正确方向。感谢我在Opera、Mozilla和Google的开发者朋友们，他们创建了出色的浏览器和更好的开发者工具，让我们不仅能玩转HTML5和CSS3，还能编写这本书。

## 想要进一步学习？

感谢购买本书——我们感谢您的支持。想继续学习吗？您现在可以以一个低价在Learnable上无限访问课程和所有SitePoint图书。立即报名，立即开始学习！加入Learnable，您将始终领先于最新的技术趋势：http://www.learnable.com。





# Chapter 1

## Introducing HTML5 and CSS3

本章将对 Web 开发行业的演变进行基本概述，并说明 HTML5 和 CSS3 对现代网站和 Web 应用为何如此重要。它将展示，掌握这些技术对你作为 Web 专业人士的职业生涯将大有裨益。

当然，如果你更希望直接进入我们将要构建的项目的核心部分，并开始学习 HTML5 和 CSS3 带来的所有新功能，你随时可以跳到第 2 章，稍后再回来。

## What is HTML5?

当今我们所理解的 HTML5 有着相对动荡的历史。你可能已经知道，HTML 是用于描述万维网（World Wide Web）上的内容或数据的主要标记语言（另一种使用较少的标记语言是 XML）。HTML5 是 HTML 语言的最新迭代版本，包含新功能、对现有功能的改进以及 JavaScript API。

话虽如此，HTML5 并非对该语言早期版本的重新表述——它包含 HTML4 和 XHTML 1.0 中的所有有效元素。此外，其设计时秉持了一些原则，以确保其可在几乎所有平台上运行、与旧版浏览器兼容，并能优雅地处理错误。有关指导 HTML5 创建的设计原则摘要，可在 W3C 的 HTML 设计原则页面上找到。1

1 http://www.w3.org/TR/html-design-principles/

首先，HTML5 对现有标记元素进行了重新定义，并新增了一些元素，使 Web 设计师能够更具表现力地描述页面内容。当你可以使用 article、section、header、footer 等元素时，为什么要在页面上到处堆砌 div 元素呢？

“HTML5”这一术语也常被用来指代许多其他新技术和 API。其中包括使用 canvas 元素进行绘图、离线存储、新的 video 和 audio 元素、拖放功能、Microdata 以及嵌入式字体。在本书中，我们将介绍其中的多项技术，以及更多内容。

## Application Programming Interface

API 是应用程序编程接口（Application Programming Interface）的缩写。你可以将 API 视为图形用户界面（GUI），只不过它不是面向人类的界面，而是面向你的代码的界面。API 为你的代码提供一组“按钮”（预定义方法），代码可以按下这些按钮，以从系统、软件库或浏览器中获得所需行为。

基于 API 的命令是一种抽象方式，用于隐藏后台（或有时由第三方软件）执行的更复杂的操作。本书后续章节将介绍和讨论一些与 HTML5 相关的 API。

总的来说，如果你对 JavaScript 或其他 API 经验不足，也不必感到畏惧。虽然拥有 JavaScript 或其他语言的经验当然有好处，但并非强制性的。无论如何，我们会逐步带你了解本书中的脚本部分，确保你不会一头雾水！

撰写本文时，HTML5 在语义元素和各种 API 方面的广泛应用已有 5 个多年头。因此，将 HTML5 归类为“新”技术集已不再准确——但它仍在不断成熟，并且有许多持续待解决的问题（例如浏览器中的 Bug，以及跨浏览器和平台的支持不一致问题）。

还应注意，某些技术（如 CSS3 和 WOFF）从未属于 HTML5 的一部分，但有时却被归入同一标签下。这导致了使用“HTML5 和相关技术”这类宽泛、包罗万象的表述。为了简洁起见——并且不惜冒引发激烈争论的风险——我们通常将这些技术统称为“HTML5”。

## How did we get here?

Web 开发行业在相对较短的时间内发生了显著演变。在 20 世纪 90 年代末，包含图片和引人注目设计的网站在 Web 内容和表现方面被认为是顶尖的。

如今，局面已大不相同。简单的、以性能为驱动、基于 Ajax 的网站（通常被称为“Web 应用”）依赖客户端脚本实现关键功能，这类网站越来越常见。今天的网站往往类似于独立的软件应用程序，越来越多的开发者也将其视为此类应用。

在此期间，Web 标记语言也在不断演变。HTML4 最终被 XHTML 取代，XHTML 实际上就是带有严格 XML 风格语法的 HTML4。HTML5 已成为最常用的标记版本，我们现在很少，甚至从不，看到使用 HTML4 或 XHTML 构建的新项目。

HTML5 最初始于两个不同的规范：Web Forms 2.0² 和 Web Apps 1.0³。两者都是 Web 环境变化以及对更快速、更高效、可维护的 Web 应用程序的需求所产生的结果。表单和类应用的功能是 Web 应用的核心，因此这是 HTML5 规范的自然发展方向。最终，这两个规范合并，形成了我们现在所称的 HTML5。

有一段时间，曾讨论过制作 XHTML 2.0⁴，但该项目早已被放弃，以便专注于更实用的 HTML5。

² http://www.w3.org/TR/web-forms-2/
³ https://whatwg.org/specs/web-apps/2005-09-01/
⁴ http://www.w3.org/TR/xhtml2/

## Would the real HTML5 please stand up?

由于 HTML5 规范由两个不同的组织（WHATWG 和 W3C）开发，因此存在两个版本的规范。你可能熟悉 W3C（万维网联盟）：它是维护原始 HTML 和 CSS 规范，以及包括 SVG（可缩放矢量图形）和 WCAG（Web 内容无障碍规范）在内的许多其他 Web 相关标准的组织。

另一方面，WHATWG（Web 超文本应用技术工作组）是由一群来自 Apple、Mozilla 和 Opera 的人士在 2004 年一次 W3C 会议让他们感到沮丧后组建的。他们认为 W3C 专注于 XHTML 2.0，而忽视了浏览器开发者和用户的需求，而不是致力于开发向后兼容的 HTML 标准。于是，他们另起炉灶，开发了我们讨论过的 Web Apps 和 Web Forms 规范，随后将这些规范合并为一个名为 HTML5 的规范。看到这一情况后，W3C 最终让步，基于 WHATWG 的规范制定了自己的 HTML5 规范。

这可能看起来有点令人困惑。是的，幕后存在一些我们作为设计师和开发者无法控制的政治因素。但是，规范有两个版本，我们应该担心吗？简而言之，不必。

WHATWG 版本的规范可在 http://www.whatwg.org/html/ 上找到，并于 2011 年 1 月更名为“HTML5”（去掉了“5”）。它现在被称为“活标准”，5 意味着它将持续开发，不再使用递增的版本号来称呼。

WHATWG 版本包含涵盖仅限 HTML5 功能的信息，包括 HTML5 中的新增内容。此外，还有由 HTML5 开发的单独规范，涵盖相关技术。这些规范包括 Microdata、Canvas 2D Context、Web Workers、Web Storage 等。

W3C 版本的规范可在 http://www.w3.org/html/wg/drafts/html/master/ 上找到，其他技术的单独规范可通过 http://dev.w3.org/html5/ 访问。6

那么 W3C 规范与 WHATWG 规范有什么区别呢？除了名称（“活标准”对“HTML5.1”）之外，WHATWG 版本稍微更非正式和实验性（有人可能会认为更具前瞻性）。但在大多数地方，它们是相同的，因此任一版本都可以作为学习新 HTML5 元素和相关技术的基础。7

## Why should I care about HTML5?

如前所述，HTML5 的核心是许多新的语义元素，以及几项相关技术和 API。对语言的这些补充和更改旨在让开发者能够构建更易于编码、使用和访问的网页。

这些新的语义元素，连同 WAI-ARIA 和 Microdata 等其他标准（我们将分别在附录 B 和附录 C 中介绍），有助于使我们的文档对人类和机器都更具可访问性——从而在无障碍访问和搜索引擎优化方面都带来好处。

特别是，语义元素是为动态 Web 而设计的，特别侧重于使页面更具可访问性和模块化。我们将在后续章节中详细介绍这一点。

最后，与 HTML5 相关的 API 有助于改进 Web 开发者多年来一直使用的许多技术。许多常见任务现在已被简化，将更多权力交到开发者手中。此外，HTML5 音频和视频的引入意味着，在 Web 上发布富媒体内容时，对第三方软件和插件的依赖将减少。

6 从技术上讲，W3C 版本现已升级为新版本：“HTML5.1” [http://www.w3.org/TR/html51/]。为求简洁，我们将继续将两个版统称为“HTML5”。此外，W3C 网站上有一个专门介绍名为“HTML.next”内容的 Wiki 页面 [http://www.w3.org/wiki/HTML/next]，其中讨论了 HTML 的一些遥远未来特性，本书不会涉及。7 W3C 发布了一份文件 [http://www.w3.org/wiki/HTML/W3C-WHATWG-Differences]，详细说明了两个规范之间的许多差异，但大部分差异并不十分相关或有用。





总体而言，开始研究 HTML5 的新特性和 API 是有充分理由的，我们将在本书中进一步讨论这些理由。

## 什么是 CSS3？

创建网页的另一个独立但同样重要的部分是层叠样式表（CSS）。您可能知道，CSS 是一种样式语言，用于描述 HTML 标记如何呈现给用户。CSS3 是 CSS 规范的最新版本。

CSS3 包含了 CSS2.1（规范的前一版本）中的几乎所有内容。它还添加了新特性，帮助开发者解决多种与呈现相关的问题，而无需借助脚本插件或额外图片。

CSS3 的新特性包括对更多选择器、阴影、圆角、更新的布局特性、动画、透明度等的支持，以及更多内容。

CSS3 与 HTML5 不同。在本出版物中，我们将使用 CSS3 这个术语来指代 CSS 规范的当前级别，重点关注自 CSS2.1 以来新增的内容。因此，CSS3 与 HTML5 及其相关 API 是分开的。

关于 CSS 及当前的“版本 3”标签，最后还有一点需要说明。虽然这似乎暗示总有一天会出现“CSS4”，但 CSS 工作组成员 Tab Atkins 已表示没有相关计划。9 相反，正如他所解释的，规范已被划分为独立的模块，每个模块都有自己的版本号。因此，您可能会看到诸如“CSS Color Module Level 4”9 之类的内容——但这并不指“CSS4”。无论单个模块处于什么级别，从技术上讲，它仍属于“CSS3”的范畴，或者更确切地说，仅仅是“CSS”。就本书而言，我们仍将称其为“CSS3”，但请理解，这很可能是该语言整体的最后一个版本号。

### 我为什么要关心 CSS3？

在本书后面，我们将更详细地探讨 CSS 中的许多新特性。在此之前，我们先让您了解为什么 CSS3 的新技术对网页设计师如此令人兴奋。

有些设计技巧几乎应用于每个项目。阴影、渐变和圆角就是三个很好的例子。我们随处可见它们。当适当使用，并与网站的整体主题和目的相协调时，这些增强功能可以让设计焕发光彩。也许您在想：我们多年来一直在使用 CSS 创建这些设计元素。但事实真的是这样吗？

在过去，为了创建渐变、阴影和圆角，网页设计师不得不采用多种技巧。有时需要额外的 HTML 元素。在 HTML 保持相对简洁的情况下，需要脚本 hack。对于渐变，使用额外图片是不可避免的。我们忍受这些变通方法，因为没有其他方法可以实现这些设计。CSS3 允许您以一种面向未来的方式包含这些及其他设计元素，从而带来诸多好处：更清晰的标记、可维护的代码、更少的多余图片以及加载更快的页面。

### 厂商前缀简史

自 CSS3 实验性特性开始引入以来，开发者就不得不在 CSS 中使用前缀来针对各种浏览器中的这些特性。浏览器会为规范中可能仍处于实验阶段的特性（即标准化进程尚未走得很远的特性）添加厂商前缀。10 例如，过去对于简单的 CSS 过渡，常见的情况如下：

```
a {
	color: #3381d6;
	-webkit-transition: color 0.4s ease;
	-moz-transition: color 0.4s ease;
	-o-transition: color 0.4s ease;
	transition: color 0.4s ease;
}
```

这似乎与刚才提到的（即 CSS3 使代码更清晰、更易于维护）背道而驰。幸运的是，许多前缀不再需要。此外，我们强烈建议开发者使用能自动为 CSS 添加前缀的工具。

这样的工具之一叫做 Autoprefixer。¹ Autoprefixer 可以作为 Grunt¹² 工作流的一部分，用于后处理您的 CSS。使用此工具，您只需包含任何 CSS 特性的标准版本，Autoprefixer 将查询 Can I use... 数据库¹³ 以确定是否需要任何厂商前缀。然后它会自动构建您的 CSS，包含所有必要的前缀。您也可以选择使用 pleeease 等在线工具手动处理 CSS。¹⁴ 无论如何，在本书的许多地方我们都会包含厂商前缀，但请务必使用在线资源获取关于哪些特性仍需要前缀的最新信息。

## 我们所说的“现实世界”是什么意思？

在现实世界中，我们创建 Web 应用程序，并对其进行更新、微调、测试潜在性能问题，并不断调整其设计、布局和内容。

换句话说，在现实世界中，我们不会编写无意重新审视的代码。我们使用目前最可靠、可维护且有效的方法编写代码，并有意将来再次处理该代码，以进行必要的改进或更改。这不仅体现在我们作为个人项目构建和维护的网站和 Web 应用中，也体现在我们为客户创建和维护的网站和 Web 应用中。

我们需要不断寻找编写代码的新方法和更好的方法。HTML5 和 CSS3 是朝这个方向迈出的重要一步。

## 当前浏览器市场

虽然 HTML5 仍在开发中，在内容标记方式上带来了重大变化，但值得注意的是，这些变化不会导致旧版浏览器崩溃，也不会引起布局问题或页面错误。

这意味着，您可以取任何包含有效 HTML4 或 XHTML 标记的旧项目，将 doctype 更改为 HTML5（我们将在第 2 章介绍），页面在浏览器中的显示效果与之前相同。HTML5 的变更和新增内容已以这种方式实现到语言中，以确保与旧版浏览器（甚至旧版 Internet Explorer）的向后兼容性！当然，这并不能保证新特性会起作用，只是意味着它们不会破坏您的页面或造成任何可见问题。

即使涉及更复杂的新特性（例如 API），开发者也提出了各种解决方案，以向不支持的浏览器提供等效体验，同时拥抱 HTML5 和 CSS3 提供的令人兴奋的新可能性。有时，这只需提供回退内容，例如为不支持原生视频的浏览器提供 Flash 视频播放器。但有时，则需要使用脚本来模拟对新特性的支持。

这些“填补空白”的技术被称为 polyfill。在构建高性能 Web 应用时，依赖脚本来模拟原生特性并不总是最佳方法，但这是我们在发展以包含新增强功能和特性（如本书将讨论的那些）时所必需的阵痛。幸运的是，截至撰写本文时，不支持 HTML5 和 CSS3 中许多新特性的旧版浏览器（如 Internet Explorer 6 至 9）的使用者今天已不到 Web 访问者的 10%。15 越来越多的人使用所谓的常青浏览器；16 即会自动更新的浏览器。这意味着新特性将面向更广泛的受众生效，并最终面向所有人，随着旧版浏览器份额的减少。

在本书中，我们可能会偶尔推荐回退选项或 polyfill 来弥补浏览器不兼容的差距；我们也会尽力警告您使用这些选项可能带来的潜在缺陷和陷阱。

当然，值得注意的是，有时根本不需要回退或 polyfill；例如，在使用 CSS3 为设计中的盒子创建圆角时，非常旧版浏览器的用户看到方形盒子通常也没有什么坏处。网站的功能没有降级，那些用户也不会知道他们错过了什么。

随着我们逐步学习并引入新主题，如果您计划在项目中使用其中任何一项，我们强烈建议您查阅浏览器支持参考，如前面提到的 Can I use... 17 这样，您就会知道如何以及是否提供回退或 polyfill。在必要时，我们将偶尔讨论如何确保不支持的浏览器获得可接受的体验，但好消息是，随着时间的推移，这正变得越来越不成问题。

## 不断增长的移动市场

今天开始学习和使用 HTML5 和 CSS3 的另一个充分理由是蓬勃发展的移动市场。根据一份来源，2009 年，移动设备和平板电脑的 Web 使用量不到 1%。18 到 2014 年中期，该数字已上升至 35% 以上！19 在短短五年多的时间里，这是一个惊人的增长率。那么，这对学习 HTML5 和 CSS3 的人意味着什么呢？

HTML5、CSS3 及相关前沿技术在许多移动 Web 浏览器中都得到了很好的支持。例如，iOS 设备（如 iPhone 和 iPad）上的移动 Safari、Opera Mobile、Android 浏览器和 UC 浏览器都提供了强大的 HTML5 和 CSS3 支持。这些浏览器中一些支持的新特性和技术包括 CSS3 动画、CSS flexbox、Canvas API、Web Storage、SVG、离线 Web 应用等。

事实上，本书将介绍的一些新技术在设计时就专门考虑了移动设备。离线 Web 应用和 Web Storage 等技术的设计，部分原因是由于不断增长的


使用移动设备访问网页的人数。此类设备在在线数据使用方面往往存在限制，因此能够从离线访问Web应用程序的能力中获益匪浅。

我们将在第11章以及本书后续内容中涉及这些主题，为你提供创建适用于各种设备和平台的网页所需的工具。

### 进入正题

贸然进入新技术领域，并期望只为一种浏览器编写页面和应用程序是不现实的。在现实世界中，在我们希望HTML5和CSS3能够进一步普及的世界里，我们需要做好准备，开发能够在多样化环境中运行的页面。该环境包括现代浏览器、任何剩余的旧版Internet Explorer以及蓬勃发展的移动设备市场。

是的，在某种程度上，为不同的用户代理提供不同的指令集，让人联想到Web早期混乱的浏览器嗅探和代码分叉时代。但这一次，新代码更具未来性：当旧版浏览器不再普遍使用时，你只需移除任何降级方案和垫片，只保留面向现代浏览器的代码库即可。

HTML5和CSS3是引领我们进入更加精彩的网页制作世界的领先技术。由于所有现代浏览器都对许多HTML5和CSS3特性提供了出色的支持，创建功能强大且易于维护的面向未来的网页从未如此简单。

好了，关于“为什么”就聊到这里，让我们开始探讨“怎么做”！

# 第2章

## HTML5风格的标记

在为你介绍了一些历史背景，并给出了学习HTML5并将其应用于项目的充分理由之后，是时候向你介绍本书中将逐步构建的示例网站了。

在简要介绍我们将构建的内容后，我们将讨论一些HTML5语法基础，以及一些最佳实践编码建议。接着，我们将介绍关于跨浏览器兼容性的重要信息，以及HTML5中页面结构的基础知识。最后，我们将介绍一些特定的HTML5元素，并了解它们如何融入我们的布局。

那么，让我们开始吧！

## 介绍《HTML5先驱》

为了本书的目的，我们整理了一个示例网站，我们将从头开始构建它。该网站已经构建完成——你现在可以访问thehtml5herald.com查看。这是一个名为_《HTML5先驱》_的老式报纸风格网站。该网站的主页包含视频、图片、文章和广告等多种媒体。还有一个包含注册表单的页面。

请随意查看源代码，如果你愿意，可以尝试其中的一些功能。随着我们深入本书，我们将逐一讲解构建该网站所用的代码。我们将避免讨论所涉及CSS的每一个细节，因为其中大部分你应该已经很熟悉——浮动布局、绝对定位和相对定位、基本字体样式等等。我们将主要关注新的HTML5元素、API，以及所有用于为各种元素添加样式和交互性的新CSS3技术。

图2.1展示了成品的部分外观。

![](img/2b138c20966528ff3745bbe6412f8a7f_40_0.png)

图2.1. 《HTML5先驱》的首页

在构建网站的过程中，我们将尽力解释新的HTML5元素、API和CSS3特性，并力求推荐一些最佳实践。当然，其中一些技术仍然新且处于开发中，因此我们会尽量不在你能做什么和不能做什么方面过于教条。

## 基本HTML5模板

在学习HTML5并将新技术添加到你的工具箱时，你可能希望为自己构建一个模板，以便开始所有基于HTML5的项目。我们鼓励这样做，你也可以考虑使用众多提供基本HTML5起点的在线资源之一。2

然而，在本项目中，我们希望从头开始构建代码，并在过程中逐一解释每个部分。当然，即使是我们能想象出的最奇幻、最笨拙的示例网站，也不可能包含_每一个_新元素或技术，因此我们还将解释许多不适合本项目的新功能。这样，在决定如何构建HTML5和CSS3网站及应用程序时，你将熟悉一系列广泛的选项，从而能够将本书作为多种功能和技术的快速参考。

让我们从简单开始，来看一个精简的HTML5页面：

```
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title>The HTML5 Herald</title>
	<meta name="description" content="The HTML5 Herald">
	<meta name="author" content="SitePoint">
	<link rel="stylesheet" href="css/styles.css">
	<!--[if lt IE 9]>
	<script src="js/html5shim.js"></script><![endif]-->
</head>
<body>
	<script src="js/scripts.js"></script>
</body>
</html>
```

2 你可以查看的一些资源可以在html5boilerplate.com [https://html5boilerplate.com/] 和 https://github.com/murtaugh/HTML5.Reset 上找到。

有了这个基本模板后，让我们现在来检查标记的一些重要部分，以及它们与HTML5之前编写HTML的方式有何不同。

## 文档类型声明

首先，我们有文档类型声明，即doctype。这只是一种告诉浏览器——或任何其他解析器——它正在查看什么类型文档的方式。对于HTML文件，它意味着HTML的特定版本和变体。doctype应始终是任何HTML文件顶部的第一个项目。多年前，doctype声明是一个丑陋且难以记住的混乱局面。对于XHTML 1.0 Strict：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

对于HTML4 Transitional：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
```

虽然文档顶部的那长串文本并没有真正伤害我们（除了迫使网站访问者下载几个额外字节），但HTML5已经摒弃了那个难以理解的丑陋东西。现在你只需要这个：

```
<!DOCTYPE html>
```

简单明了。doctype可以用大写、小写或混合大小写编写。你会注意到声明中明显缺少了"5"。尽管当前的Web标记迭代被称为"HTML5"，但它实际上只是之前HTML标准的演进——未来的规范将只是对当前现有内容的发展。

由于浏览器通常需要支持Web上所有现有内容，因此无需依赖doctype来告诉它们在给定文档中应支持哪些功能。换句话说，仅凭doctype无法使你的页面符合HTML5标准。这实际上取决于浏览器来完成。事实上，你可以在页面上使用那两个较旧的doctype之一，配合新的HTML5元素，页面的渲染效果将与使用新doctype时相同。

## html元素

在任何HTML文档中，接下来是html元素，它在HTML5中没有发生显著变化。在我们的示例中，我们包含了值为en的lang属性，用于指定文档为英语。在基于XHTML的标记中，你需要包含xmlns属性。在HTML5中，这已不再需要，甚至lang属性对于文档验证或正确运行也不是必需的。

到目前为止，我们有了以下内容，包括闭合的html标签：

```
<!DOCTYPE html>
<html lang="en">
</html>
```

## head元素

页面的下一部分是head部分。head内的第一行是定义文档字符编码的行。这是自XHTML和HTML4以来简化的另一个元素，是一个可选功能，但推荐使用。在过去，你可能像这样编写它：

```
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
```

HTML5通过将字符编码meta标签减少到最低限度来改进这一点：

```
<meta charset="utf-8">
```

在几乎所有情况下，utf-8都是你在文档中将使用的值。对字符编码的完整解释超出了本书的范围，而且它可能


won't be that interesting to you, either. Nonetheless, if you want to delve a little deeper, you can read up on the topic on W3C or WHATWG.

## Encoding Declaration

To ensure that all browsers read the character encoding correctly, the entire character-encoding declaration must be included somewhere within the first 512 characters of your document. It should also appear before any content-based elements (such as the `title` element that follows it in our example site).

There's much more we could write about this subject, but we want to keep you awake—so we'll spare you those details! For now, we're content to accept this simplified declaration and move on to the next part of our document:

```html
<title>The HTML5 Herald</title>
<meta name="description" content="The HTML5 Herald">
<meta name="author" content="SitePoint">
<link rel="stylesheet" href="css/styles.css">
```

In these lines, HTML5 barely differs from previous syntaxes. The page title (the only mandatory element inside the `head`) is declared the same as it always was, and the meta tags we've included are merely optional examples to indicate where these would be placed; you could put as many valid `meta` elements here as you like.

The key part of this chunk of markup is the stylesheet, which is included using the customary `link` element. There are no required attributes for `link` other than `href` and `rel`. The `type` attribute (which was common in older versions of HTML) is not necessary, nor was it ever needed to indicate the content type of the stylesheet.

## Leveling the Playing Field

The next element in our markup requires a bit of background information before it can be introduced. HTML5 includes a number of new elements, such as `article` and `section`, which we'll be covering later on. You might think this would be a major problem for older browser support for unrecognized elements, but you'd be wrong. This is because the majority of browsers don't actually care what tags you use. If you had an HTML document with a `<recipe>` tag (or even a `<ziggy>` tag) in it, and your CSS attached some styles to that element, nearly every browser would proceed as if this were totally normal, applying your styling without complaint.

Of course, such a hypothetical document would fail to validate and may have accessibility problems, but it would render correctly in *almost* all browsers—the exception being old versions of Internet Explorer (IE). Prior to version 9, IE prevented unrecognized elements from receiving styling. These mystery elements were seen by the rendering engine as “unknown elements,” so you were unable to change the way they looked or behaved. This includes not only our imagined elements, but also any elements that had yet to be defined at the time those browser versions were developed. That means (you guessed it) the new HTML5 elements.

The good news is, at the time of writing, most people still using a version of IE are using version 9 or higher, and very few are on version 9, so this is not a big problem for most developers anymore; however, if a big chunk of your audience is still using IE8 or earlier, you’ll have to take action to ensure your designs don’t fall apart.

Fortunately, there’s a solution: a very simple piece of JavaScript originally developed by John Resig.⁶ Inspired by an idea by Sjoerd Visscher, it can make the new HTML5 elements styleable in older versions of IE.

We’ve included this so-called “HTML5 shiv”⁷ in our markup as a script tag surrounded by conditional comments. Conditional comments are a proprietary feature implemented in Internet Explorer in version 9 and earlier. They provide you with the ability to target specific versions of that browser with scripts or styles.⁸ The following conditional comment is telling the browser that the enclosed markup should only appear to users viewing the page with Internet Explorer prior to version 9:

```html
<!--[if lt IE 9]>
<script src="//js/html5shim.js"></script>
<![endif]-->
```

It should be noted that if you're using a JavaScript library that deals with HTML5 features or the new APIs, it's possible that it will already have the HTML5-enabling script present; in this case, you could remove reference to the script. One example of this would be Modernizr, a JavaScript library that detects modern HTML and CSS features. Modernizr gives you the option to include code that enables the HTML5 elements in older versions of IE, so the shiv would be redundant. We take a closer look at Modernizr in Appendix A.

## Not Everyone Can Benefit from the HTML5 Shiv

Of course, there's still a group of users unable to benefit from the HTML5 shiv: those who have for one reason or another disabled JavaScript and are using IE8 or lower. As web designers, we're constantly told that the content of our sites should be fully accessible to all users, even those without JavaScript. But it's not as bad as it seems. A number of studies have shown that the number of users who have JavaScript disabled is low enough to be of little concern, especially when you factor in how few of those will be using IE8 or lower.

In a study published in October, 2013, the UK Government Digital Service determined that users browsing government web services in the UK with JavaScript disabled or unavailable was 1.1%. In another study conducted on the Yahoo Developer Network (published in October 2010), users with JavaScript disabled amounted to around 1% of total traffic worldwide.

## The Rest Is History

Looking at the rest of our starting template, we have the usual body element along with its closing tag and the closing html tag. We also have a reference to a JavaScript file inside a script element.

Much like the link tag discussed earlier, the script tag does not require that you declare a type attribute. If you ever wrote XHTML, you might remember your script tags looking like this:

```html
<script src="js/scripts.js" type="text/javascript"></script>
```

Since JavaScript is, for all practical purposes, the only real scripting language used on the Web, and since all browsers will assume that you're using JavaScript even when you don't explicitly declare that fact, the type attribute is unnecessary in HTML5 documents:

```html
<script src="js/scripts.js"></script>
```

We've put the script element at the bottom of our page to conform to best practices for embedding JavaScript. This has to do with the page-loading speed; when a browser encounters a script, it will pause downloading and rendering the rest of the page while it parses the script. This results in the page appearing to load much more slowly when large scripts are included at the top of the page before any content. It's why most scripts should be placed at the very bottom of the page, so that they'll only be parsed after the rest of the page has loaded.

In some cases, however, (such as with the HTML5 shiv) the script may need to be placed in the header of your document, because you want it to take effect before the browser starts rendering the page.

## HTML5 FAQ

After this quick introduction to HTML5 markup, you probably have a bunch of questions swirling in your head. Here are some answers to a few of the likely ones.

### Why do these changes still work in older browsers?

To understand why this isn't a problem, we can compare HTML5 to some of the new features added in CSS3, which we'll be discussing in later chapters.

In CSS, when a new feature is added (for example, the border-radius property that adds rounded corners to elements), that feature also has to be added to browsers' rendering engines, so older browsers will fail to recognize it. If a user is viewing the page on a browser with no support for border-radius, the rounded corners will appear square. This happens because square corners are the default and the browser will ignore the border-radius declaration. Other CSS3 features behave similarly, causing the experience to be degraded to some degree.

Many developers expect that HTML5 will work in a similar way. While this might be true for some of the advanced features and APIs we'll be considering later in the book, it's not the case with the changes we've covered so far; that is, the simpler syntax, fewer superfluous attributes, and the new doctype.

HTML5's syntax was more or less defined after a careful study of what older browsers can and can't handle. For example, the 15 characters that comprise the doctype declaration in HTML5 are the minimum characters required to make every browser display a page in standards mode.

Likewise, while XHTML required a lengthier character-encoding declaration and an extra attribute on the html element for the purpose of validation, browsers never actually required them in order to display a page correctly. Again, the behavior of older browsers was carefully examined, and it was determined that the character encoding could be simplified and the xmlns attribute removed—and browsers would still see the page the same way.

Unlike changes to CSS3 and JavaScript, where additions are only supported when browser makers actually implement them, there's no need to wait for new browser versions to be released before using HTML5's markup syntax. And when it comes to using the new semantic elements, a small snippet of JavaScript is all that's required to bring any really old browsers into line.

## Standards Mode versus Quirks Mode

When standards-based web design was in its infancy, browser makers were faced with a problem: supporting emerging standards would, in many cases, break backwards compatibility with existing web pages that were designed to older, nonstandard browser implementations. Browser makers needed a signal indicating that a given page was meant to be rendered according to the standards. They found such a signal in the doctype: new standards-compliant pages included a correctly formatted doctype, while older nonstandard pages generally didn't. Using the doctype as a signal, browsers could switch between standards mode (in which they try to follow standards to the letter in the way they render elements) and



quirks mode（它们试图模仿旧版浏览器的“怪异”渲染能力，以确保页面按预期渲染）。

可以肯定地说，在当前的开发环境中，几乎每个网页都有正确的文档类型声明，因此会以标准模式渲染；因此你不太可能遇到以怪异模式渲染的页面。当然，如果用户使用非常旧的浏览器（例如 IE4）查看网页，页面将使用该浏览器的渲染模式进行渲染。这就是怪异模式所模仿的内容，并且无论使用什么文档类型声明，它都会这样做。

虽然 XHTML 和旧版 HTML 文档类型声明包含它们所引用规范的精确版本信息，但浏览器从未实际使用过这些信息。只要存在看似正确的文档类型声明，它们就会以标准模式渲染页面。因此，HTML5 的文档类型声明已被精简为触发任何浏览器标准模式所需的最低限度。有关进一步信息，以及概述导致不同浏览器以怪异模式渲染的图表，可在 Wikipedia 上找到。12 你也可以在 SitePoint 的 CSS 参考中阅读关于标准模式和怪异模式的良好概述。13

## 所有标签都应该关闭吗？

在 XHTML 中，所有元素都必须关闭——要么使用相应的闭合标签（例如 </html>），要么在空元素的情况下，在标签末尾添加正斜杠。空元素是指不能包含子元素的元素（例如 input、img 或 link）。

你仍然可以在 HTML5 中使用这种语法风格——出于一致性和可维护性的考虑，你可能更喜欢它——但在空元素上添加尾部斜杠不再是验证所必需的。延续“精简”的主题，HTML5 允许你省略此类元素的尾部斜杠，可以说这会让你的标记更整洁、更不杂乱。

值得注意的是，在 HTML5 中，大多数可以包含嵌套元素但碰巧为空的元素，仍然需要与相应的闭合标签配对。这条规则有例外（例如 p 标签和 li 标签），但假设它是通用的会更简单。

## 其他基于 XHTML 的语法习惯呢？

顺便说一句，省略闭合斜杠只是 HTML5 语法与 XHTML 不同的一个方面。事实上，HTML5 验证器完全忽略语法样式问题，只会对以某种方式威胁破坏文档的代码错误抛出错误。

这意味着，在验证器看来，以下五行标记是相同的：

```
<link rel="stylesheet" href="css/styles.css" />
<link rel="stylesheet" href="css/styles.css">
<LINK REL="STYLESHEET" HREF="css/styles.css">
<Link Rel="stylesheet" Href="css/styles.css">
<link rel=stylesheet href=css/styles.css>
```

在 HTML5 中，你可以使用小写、大写或混合大小写的标签名或属性，以及带引号或不带引号的属性值（只要这些值不包含空格或其他保留字符），一切都能正常验证。

在 XHTML 中，所有属性都必须有值，即使这些值是多余的。例如，在 XHTML 中你经常会看到这样的标记：

```
<input type="text" disabled="disabled" />
```

在 HTML5 中，要么“开”要么“关”（称为布尔属性）的属性可以简单地不指定值。因此，前述的 input 元素可以写成如下形式：

```
<input type="text" disabled>
```

因此，HTML5 对验证的要求非常宽松，至少就语法而言。这意味着你可以随心所欲地在任何给定元素上使用任何想要的语法吗？不，我们当然不建议这样做。

我们鼓励开发者选择一种语法风格并坚持使用——尤其是在团队环境中工作时，代码维护和可读性至关重要。我们还建议（虽然这是可选的）你在保持一致性的同时选择一种极简主义的编码风格。

以下是一些你可以考虑采用的准则：

- 与在 XHTML 中一样，对所有元素和属性使用小写。
- 尽管某些元素不需要闭合标签，但我们建议关闭所有包含内容的元素（例如 <p>Text</p>）。
- 虽然你可以不给属性值加引号，但你很可能会遇到需要加引号的属性（例如，在声明由空格分隔的多个类时，或在向 URL 追加查询字符串值时）。因此，我们建议始终使用引号以保持一致性。
- 省略空元素（例如 meta 或 input）的尾部斜杠。
- 避免为布尔属性提供冗余值（例如，使用 <input type="checkbox" checked> 而不是 <input type="checkbox" checked="checked">）。

再次强调，这些建议绝非普遍接受；然而，我们认为它们是实现整洁、易读、可维护标记的合理语法建议。

如果你在代码风格上放纵不羁，包含太多不必要的内容，那只是无端增加字节数。你还可能让代码更难维护，尤其是当你与其他开发人员在同一代码库上工作时。

## 定义页面结构

既然我们已经分解了模板的基础，让我们开始为页面添加一些实质内容，赋予页面一些结构。

本书后面将专门讨论添加 CSS3 功能和其他 HTML5 特性；目前，我们将考虑在构建网站整体布局时想要使用哪些元素。本节和接下来的章节中，我们将大量介绍语义学。当我们使用“语义学”这一术语时，指的是给定 HTML 元素描述其内容含义的方式。

如果你回顾 *The HTML5 Herald* 的截图（或在线查看该网站），你会发现它被划分如下：

- 带有徽标和标题的 header 部分
- 导航栏
- 分为三列的 body 内容
- 列内的文章和广告块
- 包含作者和版权信息的 footer

在决定哪些元素适合页面的这些不同部分之前，让我们先考虑一些选项。首先，我们将向你介绍一些新的 HTML5 语义元素，这些元素可用于帮助划分页面并为文档结构添加更多含义。

## header 元素

自然而然，我们要看的第一个元素是 header 元素。规范将其简洁地描述为“一组介绍性或导航性辅助工具”。14

这与你通常的假设相反，你可以为内容的每个部分包含一个新的 header 元素。它不仅仅用于页面页眉（你可能通常会使用 <div id="header"> 来标记）。当我们在这里使用“section”一词时，我们并不局限于下一部分中描述的实际 section 元素；从技术上讲，我们指的是 HTML5 所谓的“分节内容”。这意味着任何可能需要自己的 header 的内容块，即使这意味着在单个页面上有多个这样的块。

header 元素可用于包含特定于页面任何单个部分的介绍性内容或导航辅助工具，或适用于整个页面，或两者兼而有之。

虽然 header 元素通常位于页面或部分的顶部，但其定义与位置无关。你的网站布局可能要求文章或博客文章的标题位于内容的左侧、右侧甚至下方；无论哪种情况，你都可以使用 header 来描述此内容。

## section 元素

你应该熟悉的下一个元素是 HTML5 的 section 元素。规范对 section 的定义如下：15

> section 元素表示文档或应用程序的一个通用部分。在此上下文中，section 是主题相关的内容分组，通常带有标题。

它还解释说，section 不应仅用于样式或脚本目的的通用容器。如果你无法将 section 用作通用容器——例如，为了实现所需的 CSS 布局——那么你应该使用什么呢？我们的老朋友，div 元素，它在语义上没有意义。

回到规范的定义，section 元素的内容应该是“主题相关的”，因此以通用方式使用它来包装不相关的内容片段是不正确的。

section 元素的一些可接受用途示例包括：

- 选项卡界面的各个部分
- “关于”页面的各个部分；例如，公司的“关于”页面可能包括关于公司历史、使命声明和团队的部分
- 冗长的“服务条款”页面的不同部分
- 在线新闻网站的各个部分；例如，文章可以按体育、世界事务和经济新闻分组

### 正确使用 section

每当新的语义标记可供网页设计师使用时，就会就这些元素的正确用法、规范的意图等问题展开辩论。你可能还记得关于在以前的 HTML 规范中适当使用 div 元素的讨论。毫不奇怪，HTML5 也未能免于这种现象，尤其是在涉及 section 元素时。即使是 HTML5 领域备受尊敬的权威 Bruce Lawson 也承认



过去错误地使用section。为了更清楚，值得阅读Bruce解释其错误的帖子。16

简而言之：

- section是通用的，因此如果更具体的语义元素合适（例如article、aside或nav），请改用该元素。
- section具有语义含义：它暗示其包含的内容以某种方式相关。如果你无法用几个词简洁地描述你试图放入section中的所有内容，那么你可能需要一个语义中立的容器，即朴素的div。

话虽如此，与语义问题一向如此，在某些情况下存在解释空间。如果你觉得可以为使用某个特定元素而非另一个元素提供理由，那就大胆去做。在不太可能有人质疑你的情况下，由此产生的讨论对所有参与者来说既有趣又有收获，甚至可能有助于更广泛社区对规范的理解。

还要记住，如果合适，你可以将section元素嵌套在现有的section元素中。例如，对于在线新闻网站，世界新闻部分可以进一步细分为每个主要全球地区的一个section。

## article元素

article元素与section元素类似，但有一些显著差异。根据规范，其定义如下：17

> article元素表示文档、页面、应用程序或网站中的完整或自包含的组成，原则上可独立分发或重用，例如在内容分发中。

该定义中的关键术语是自包含的组成和可独立分发。虽然section可以包含任何可以按主题分组的内容，但article必须是一段可以独立存在的单一内容。这一区别可能难以理解，因此如果有疑问，可以尝试进行内容分发测试：如果一段内容可以在未经修改的情况下在另一个网站上重新发布，或者可以通过RSS作为更新推送，或者在Twitter或Facebook等社交媒体网站上发布，那么它就具备article的雏形。

最终，由你来决定什么构成article，但以下是一些符合规范建议的建议：

- 论坛帖子
- 杂志或报纸文章
- 博客条目
- 对博客条目或文章的用户提交的评论

最后，与section元素一样，article元素可以嵌套在其他article元素中。你也可以在article中嵌套section，反之亦然。这完全取决于你正在标记的内容。

## nav元素

可以安全地假设nav元素将出现在几乎每个项目中。nav代表其字面意思：一组导航链接。尽管nav最常见的用途是包装无序链接列表，但还有其他选择。例如，你可以将nav元素包装在包含页面或页面部分主要导航链接的文本段落中。

无论哪种情况，nav元素都应保留给主要重要性的导航。因此，建议避免在页脚中使用nav来显示简短的链接列表，例如。

![](img/2b138c20966528ff3745bbe6412f8a7f_55_0.png)

在初始渲染中省略信息，或能从导航信息立即可用中受益的人，可以使用此元素来确定页面上最初应跳过或按需提供（或两者兼有）的内容。

虽然在撰写本文时并非所有辅助设备都识别nav，但现在按照标准构建，可以确保随着屏幕阅读器的改进，你的页面将随着时间的推移变得更加易于访问。

## 用户代理

在浏览规范时，你会经常遇到“用户代理”这一术语。实际上，这只是浏览器的一个花哨说法——一种用户用来访问页面内容的软件“代理”。规范不直接说“浏览器”的原因是，用户代理可以包括屏幕阅读器或任何其他读取网页的技术手段。

在给定页面上，你可以多次使用nav。如果你为网站设有主导航栏，则应使用nav元素。此外，如果你有一组指向当前页面不同部分的次要链接（使用页面内锚点或“本地”链接），这也可以包装在nav元素中。

与section一样，关于什么是nav的可接受用途以及为什么在某些情况下（例如在页脚中）不推荐使用它，一直存在一些争论。一些开发人员认为，该元素适用于分页或面包屑链接，或者适用于构成网站主要导航方式的搜索表单（就像Google的情况一样）。

最终，这个决定权在于你，开发人员。WHATWG HTML5规范的主要编辑Ian Hickson直接回答了这个问题：“每当你会使用class=nav时，就使用[它]”。18

## aside元素

此元素表示页面的一部分，它与aside元素周围的内容“间接相关，并可被视为与该内容分离”。19

aside元素可用于包装与以下内容间接相关的一部分内容：

- 特定的独立内容（例如article或section）。
- 整个页面或文档，就像在页面或网站中添加侧边栏时通常所做的那样。

aside元素绝不应用于包装属于主要内容的页面部分；换句话说，aside并非用于括号性内容。aside内容可以独立存在，但它仍应是更大整体的一部分。

aside的一些可能用途包括侧边栏、次要链接列表或广告块。还应注意，aside元素（与header的情况一样）不是由其在页面上的位置定义的。它可以在侧边，也可以在其他位置。定义它的是内容本身及其与其他元素的关系。

## footer元素

本章将讨论的最后一个元素是footer元素。与header一样，你可以在单个页面上拥有多个footer元素，并且应该使用footer，而不是像<div id="footer">这样的通用元素。

根据规范，footer元素表示其最近祖先的内容部分的页脚。该内容部分可以是整个文档，也可以是section、article或aside元素。

页脚通常包含版权信息、相关链接列表、作者信息以及通常被视为出现在内容块末尾的类似信息；然而，与aside和header一样，footer元素并非按其在页面上的位置定义，因此它不必出现在section的末尾或页面的底部。大多数情况下它会出现在那里，但这不是强制性的。例如，博客文章作者的信息可能显示在文章上方而非下方，但仍会被视为页脚信息。

## 我们如何走到今天？

如果你对HTML5的发展历程以及我们最终采用这些标签的方式感到好奇，可能想看看Luke Stevens的著作《HTML5的真相》。20 该书目前为第2版，Luke的书颇具争议。除了涵盖video和canvas等许多HTML5技术外，他还深入探讨了HTML5的历史，解释了新元素固有的一些语义和可访问性问题，并提供了处理这些问题的建议。

## 构建HTML5 Herald

现在我们已经介绍了页面结构的基础知识以及HTML5中将协助这方面工作的元素，是时候开始构建页面中将承载内容的部分了。

让我们从顶部开始，使用header元素。在这里包含The Herald的徽标和标题以及标语是合理的。我们还可以添加一个nav元素用于网站导航。

在header之后，我们网站的主要内容分为三列。你可能会想为这些列使用section元素，但请停下来考虑一下内容。如果每个列包含单独的“section”信息（例如体育section和娱乐section），那将是合理的。然而，目前的列分隔实际上只是一种视觉布局，因此我们将为每个列使用一个普通的div。

在这些div中，我们有报纸文章；这些当然非常适合使用article元素。

然而，最右侧的列除了包含一篇文章外，还包含三个广告。我们将使用aside元素来包装广告，每个广告都放在一个article元素中。这可能看起来很奇怪，但请回顾article的描述：“一个自包含的”



包含的组成 [...] 也就是说，原则上，可以独立分发或重用。”广告几乎完美符合这一要求，因为它通常旨在在多个网站上无需修改地复制。

接下来，我们将为出现在广告下方的最后一篇文章添加另一个article元素。那篇最终文章将被排除在包含三个广告的aside元素之外。要属于aside，文章需要与页面内容有间接关系。情况并非如此：这篇文章是页面主体内容的一部分，因此将其包含在aside中是错误的。

现在，第三列由两个元素组成：一个aside和一个article，上下堆叠。为了帮助将它们保持在一起并使其更易于样式设置，我们将它们包装在一个div中。我们没有使用section或任何其他语义标记，因为这会暗示article和aside在主题上以某种方式相关。它们不是——这只是我们设计的一个特征，它们碰巧出现在同一列中。

## 新的main元素

此时，介绍HTML5中引入的另一个主要结构元素可能是个好时机：main元素。该元素最初不是HTML5规范的一部分，但自本书第一版出版以来已被添加。

不幸的是，定义main元素及其用法有点棘手。但让我们先从该元素的起源说起。在某些HTML文档中，开发人员使用通用元素包装其主体内容，如下所示：

```
<body>
<header>
...
</header>
<div id="main">
...
</div>
<footer>
...
<footer>
</body>
```

请注意这里用作header和footer元素同级的通用div元素。还请注意值为"main"的ID属性。除此之外，许多开发人员还为该元素添加了ARIA角色：

```
<div id="main" role="main">
...
</div>
```

我们这里将不深入探讨ARIA的细节——这在附录B中有所介绍——但基本上，新的main元素旨在取代这种做法。

W3C规范将main定义如下：21 “main元素表示文档或应用程序body的主体内容。主体内容区域由与文档中心主题或应用程序中心功能直接相关或对其进行扩展的内容组成。”

WHATWG规范对其定义类似；然而，除此之外，两个规范有非常不同的定义。WHATWG规范说22：

> “文档中main元素的数量没有限制。确实，存在许多情况，拥有多个main元素是有意义的。例如，一个包含多个article元素的页面可能需要指示每个此类元素的主导内容。”

但出人意料的是，与上述完全相反，W3C规范说：

> “作者不得在文档中包含多个main元素。作者不得将main元素作为article、aside、footer、header或nav元素的后代包含在内。”

此外，W3C规范建议在main元素被用户代理完全识别之前，在main元素上使用role="main"属性。

有了这些知识，我们将采纳W3C的建议，在页面上仅使用一个main元素，并将ARIA角色作为回退。

回到我们的Herald标记，在body标签内添加main元素后，它将如下所示：

```
<body>
<header>
...
</header>
<main role="main">

</main>
<footer>
...
</footer>
<script src="js/scripts.js"></script>
</body>
```

如您所见，main元素位于header和footer之外。main内部是我们将放置讨论过的三列的地方，这些列构成了The HTML5 Herald的布局和主体内容。

## 继续构建Herald的结构

我们在此考虑的布局最后一部分是页脚，您可以在The Herald的截图中看到它位于传统位置——页面底部。因为页脚包含几个不同的内容块，每个块都构成一个自包含且主题相关的单元，我们已将这些内容拆分为页脚内的section元素。作者信息将形成一个section，每个作者都位于其自己的嵌套section中。然后还有另一个section用于版权和其他信息。

让我们将新元素添加到页面中，以便查看我们的文档当前状态：

```
<body>
<header>
<nav></nav>
</header>
<main role="main">
    <div class="primary">
        <article></article>
    </div>

    <div class="secondary">
        <article></article>
    </div>

    <div class="tertiary">
        <aside>
            <article></article>
        </aside>

        <article>
            <article></article>
        </article>
    </div>
</main> <!-- main -->

<footer>
    <section id="authors">
        <section></section>
    </section>

    <section id="copyright">
        <section></section>
    </section>
</footer>

<script src="js/scripts.js"></script>
</body>
```

图2.2显示了一张截图，展示了我们的页面，并带有一些标签指示我们使用的主要结构元素。

![](img/2b138c20966528ff3745bbe6412f8a7f_63_0.png)

图2.2. 将The HTML5 Herald拆分为结构化HTML5元素

我们现在有一个结构，可以作为网站内容的坚实基础。

> **如果我使用了错误的元素怎么办？**
> 
> 尽管有时记住在什么情况下使用哪些元素可能会令人困惑，但我们鼓励您避免过度紧张或花费太多时间在语义决策上。虽然保持一致性是好的，但使用错误元素的后果很少。如果您的页面可访问，那才是重要的。当然，在某些情况下，正确的语义元素对可访问性有益，因此我们鼓励您研究这一点，并确保您选择的元素不会导致页面变得不可访问。一个好的起点可能是HTML5 Accessibility23或The Accessibility Project。24

## 总结

本章就到这里。我们学习了HTML5中内容结构的一些基础知识，并已开始利用所学知识构建我们的示例项目。

在下一章中，我们将更深入地探讨HTML5内容，并在处理HTML5中可用的其他一些元素时，继续为我们的页面添加语义。

## 更多HTML5语义

我们的示例网站进展顺利。我们为它提供了一些基本结构，在此过程中了解了更多关于使用HTML5新元素对内容进行标记的知识。

在本章中，我们将讨论更多新元素，以及对熟悉元素的一些更改和改进。我们还将为项目添加一些标题和基本文本，并讨论HTML5对可访问性的潜在影响。

不过，在深入探讨之前，让我们退后一步，审视HTML5带来的几个新的——且有点棘手——概念。

## 内容类型的新视角

出于布局和样式目的，开发人员习惯于将HTML页面中的元素视为属于两类之一：块级和内联。尽管浏览器仍将元素呈现为块级或内联，但HTML5规范将内容分类进一步细化。规范现在定义了一组更细粒度的内容模型。这些是关于给定元素内部应包含的内容类型的广义定义。大多数情况下，它们对您编写标记的方式影响不大，但值得对它们有所了解，所以让我们快速看一下：

- 元数据内容：这一类别就是字面意思——不存在于页面本身，但影响页面呈现或包含关于页面的其他信息的数据。这包括title、link、meta和style等元素。
- 流内容：这包括HTML文档body中使用的几乎每个元素，包括header、footer甚至p等元素。唯一被排除的是对文档流没有影响的元素：例如，页面head中的script、link和meta元素。
- 分节内容：这是HTML5中最有趣——也是对我们目的而言最相关——的内容类型。在上一章中，我们经常使用通用术语“section”来指代可以包含标题、页脚或aside的一块内容。事实上，我们实际指的是分节内容。在HTML5中，这包括article、aside、nav和section。稍后，我们将更详细地讨论分节内容及其如何影响您编写标记的方式。
- 标题内容：这种内容定义给定section的标题，包括各级标题（h1、h2等等）。
- 短语内容：这一类别大致相当于您习惯认为的内联内容；它包括em、strong、cite等元素。
- 嵌入内容：这个相当直截了当，包括嵌入到页面中的元素，例如img、object、embed、video和canvas。
- 交互内容：这一类别包括用户可以与之交互的任何内容。它主要由表单元素组成，以及链接和其他仅在存在某些属性时才具有交互性的元素。两个示例是：存在controls属性时的audio元素，以及type属性设置为非“hidden”的input元素。

从阅读列表中您可能会发现，有些元素可以属于多个类别。还有一些元素不符合任何类别（例如，head和html元素）。如果这些内容看起来令人困惑，请不要担心。





说实话，作为开发者，你不需要思考这些类别来决定在什么情况下使用哪个元素。最重要的是，它们只是一种封装可用 HTML 标签不同种类的方式。

## 文档大纲

在本书的上一版中，我们详细介绍了一种名为“文档大纲”的新功能。该功能的目的是允许浏览器通过分节内容元素而不是标题（h1 到 h6）来创建页面层次结构，就像现在这样；然而，规范对文档大纲给出了以下警告：

> “目前，图形浏览器或辅助技术用户代理中没有已知的大纲算法实现，尽管该算法在符合性检查器等其他软件中已实现。因此，不能依赖大纲算法向用户传达文档结构。建议作者使用标题等级（h1–h6）来传达文档结构。”

如果你想自行研究文档大纲算法，可以访问 W3C 的网站¹。但由于在撰写本文时，大纲算法没有实际用途，我们将在此处避免深入探讨。

## 不再使用 hgroup

现在我们已经牢牢掌握了 HTML5 的内容类型和文档大纲，是时候重新深入 _《HTML5 先驱》_ 并为报纸的文章添加一些标题了。

为了简洁起见，我们将分别处理每个部分。让我们在导航上方的标题中添加一个标题和副标题：

```
<header>
    <hgroup>
        <h1>The HTML5 Herald</h1>
        <h2>Produced With That Good Ol’ Timey HTML5 &amp; CSS3</h2>
    </hgroup>
</header>
```

```
<nav>
...
</nav>
</header>
```

等等！这是错误的标记。事实上，这是我们在本书上一版中用于标题和标语的标记。但情况已经变了。

你会注意到我们在标记中引入了三个元素：网站标题，使用惯常的 h1 元素标记；主要页面标题下方的标语，使用 h2 标记；以及一个包装标题和标语的新元素，即 hgroup 元素。

hgroup 元素最初在 HTML5 中引入，旨在帮助防止文档大纲中出现问题。不幸的是，尽管有些人喜欢这个元素，但浏览器制造商和屏幕阅读器并未以任何有益的方式实现它，因此它已从 W3C 版本的 HTML5 规范中正式删除。

奇怪的是，WHATWG 版本的规范仍然包含 hgroup²，因此如果你愿意，仍可以考虑使用它。在我们的情况中，我们将倾向于 W3C 对该元素的看法，并避免像之前代码片段中那样使用它来分组标题。相反，我们将这样做：

```
<h1>HTML5 Herald
<span class="tagline">Produced With That Good Ol' Timey HTML5
&amp; CSS3</span>
</h1>
```

这就是 W3C 现在建议你在没有 hgroup 的情况下分组标题、子标题或标语的方式。这里的目标是确保你使用的结构不会以有害的方式干扰文档大纲。

## 更多新元素

除了我们在第 2 章中看到的结构元素和现已废弃的 hgroup 之外，HTML5 还包括许多其他语义元素。让我们来看看其中一些更有用的元素。

### figure 和 figcaption 元素

figure 和 figcaption 元素是 HTML5 中另一对有助于改善 HTML5 语义的新元素。规范对 figure 元素的解释如下：

> figure 元素可以 [...] 用于对插图、图表、照片、代码清单等进行注释 [...] figure 元素的内容是周围流的一部分。

可以考虑图表、图形、伴随文本的图片或示例代码。所有这些类型的内容都可能是使用 figure 和可能的 figcaption 的好地方。

figcaption 元素只是一种为出现在 figure 内部的内容添加标题的方式。

要使用 figure 元素，放置在其中的内容必须与 figure 出现的主内容有一定关系。如果你可以将其从文档中完全删除，而文档内容仍然可以完全理解，那么你可能不应该使用 figure；不过，你可能需要使用 aside 或其他替代方案。

让我们看看如何在文章中标记 figure：

```html
<article>
<h1>Accessible Web Apps</h1>
<p>Lorem ipsum dolor ... </p>
<p>As you can see in <a href="#fig1">Figure 1</a>,
<figure id="fig1">
<figcaption>Screen Reader Support for WAI-ARIA</figcaption>
<img src="figure1.png" alt="JAWS: Landmarks 1/1, Forms 4/5 ... " />
</figure>
<p>Lorem ipsum dolor ... </p>
</article>
```

使用 figcaption 非常简单。它必须位于 figure 元素内部，可以放在 figcaption 内容之前或之后。在本示例中，我们将其放在图像之前。

### mark 元素

mark 元素“表示一个文档中为参考目的而标记或突出显示的一段文本，因为它在另一个上下文中很相关。”诚然，我们能想到的 mark 元素用例非常少。最常见的是在搜索上下文中，其中搜索的关键字在结果中被突出显示。

规范还提到使用 mark 来引起对引用中文本的注意。无论如何，你希望使用它来表示“由于可能与用户当前活动相关而被突出显示的文档部分”。

避免将 mark 与 em 或 strong 混淆；那些元素添加上下文重要性，而 mark 则根据用户当前的浏览或搜索活动分离目标内容。

以搜索示例为例，如果用户通过 Google 搜索“HTML5”一词来到你网站上的某篇文章，你可以使用 mark 元素在文章中突出显示单词，如下所示：

```html
<h1>Yes, You Can Use <mark>HTML5</mark> Today!</h1>
```

mark 元素可以通过服务器端代码添加到文档中，也可以在页面加载后使用客户端 JavaScript 添加。例如，搜索内容可以从 URL 中派生，如 search.php?query=html5。在这种情况下，你的服务器端代码可能会获取查询字符串中变量的内容，然后使用 mark 标签指示单词在页面上的位置。

### progress 和 meter 元素

HTML5 中新增的两个元素允许以某种方式标记正在测量或评估的数据。它们之间的差异相当微妙：progress 用于描述正在进行的、趋向完成的过程的当前状态，无论完成状态是否已定义。指示下载进度的传统进度条就是完美的示例。

与此同时，meter 元素表示范围已知的元素，即具有确定的最小值和最大值。规范给出的示例是磁盘使用情况或投票人口的一小部分——两者都有确定的最大值。因此，你可能会避免使用 meter 来表示年龄、身高或体重——这些通常都有未知的最大值。

让我们更详细地了解 progress。progress 元素可以具有 max 属性，以指示任务完成的点，以及 value 属性，以指示任务的状态。这两个属性都是可选的。这是一个示例：

```
<h1>Your Task is in Progress</h1>
<p>Status: <progress max="100" value="0"><span>0</span>%</progress>
</p>
```

最好将此元素与 JavaScript 配合使用，以便在任务进展时动态更改百分比的值。你会注意到代码中包含 span 标签，用于隔离数值；这样可以方便地在需要更新时直接从脚本中定位该数字。

meter 元素有六个相关属性。除了 max 和 value，它还允许使用 min、high、low 和 optimum。

min 和 max 属性引用范围的下限和上限，而 value 指示当前指定的测量值。high 和 low 属性指示在上下文中被视为“高”或“低”的阈值。例如，你的考试成绩可以从 0%（min）到 100%（max），但低于 60% 的被视为低，高于 85% 的被视为高。optimum 属性指代理想值。在考试分数的情况下，optimum 的值将是 100。

以下是 meter 的示例，以磁盘使用情况为前提：


<p>当前磁盘总使用量：<meter value="130" min="0" max="320" low="10" high="300" title="gigabytes">63 GB</meter></p>

在图 3.1 中，您可以看到 meter 元素在 Chrome 和 Firefox 中的默认外观。

![](img/2b138c20966528ff3745bbe6412f8a7f_72_0.png)

图 3.1. Chrome 和 Firefox 中的 meter 元素

为了更好的可访问性，在使用 progress 或 meter 时，建议将值作为文本内容包含在元素内部。因此，如果您使用 JavaScript 调整 value 属性的当前状态，应更改文本内容以使其匹配。

## time 元素

日期和时间是网页中宝贵的组成部分。搜索引擎可以根据时间过滤结果，在某些情况下，特定搜索结果的权重会根据其首次发布时间由搜索算法赋予更多或更少的权重。

time 元素专门设计用于解决人类和机器读取日期和时间方式不同的问题。请看以下示例：

```
<p>We'll be getting together for our next developer conference on 12 October of this year.</p>
```

虽然阅读此段落的人类可能会理解事件何时举行，但对试图解析该信息的机器来说，则不太清楚。

以下是引入 time 元素后的同一段落：

```
<p>We'll be getting together for our next developer conference on <time datetime="2015-10-12">12 October of this year</time>.</p>
```

time 元素还允许您以喜欢的任何格式表示日期和时间，同时在幕后（通过 datetime 属性）保留日期和时间的明确表示。然后可以使用 JavaScript 或浏览器本身将此值转换为本地化或首选格式（尽管在撰写本文时，没有浏览器支持此行为）。

在规范的早期版本中，time 元素允许使用 pubdate 属性。这是一个布尔属性，指示最近祖先 article 元素中的内容是在指定日期发布的。如果没有 article 元素，pubdate 属性将应用于整个文档。但此属性已从规范中删除，尽管它似乎很有用。在 Aurelio De Rosa 关于 time 元素的深入文章中，他为现已废弃的 pubdate 属性提供了一种替代方案，如果您想了解实现此目的的另一种方法，可以参考。

time 元素有一些相关规则和指南：

- 不应使用 time 对未指定的日期或时间进行编码（例如，“冰河时期”或“上个冬天”；这是因为 time 元素不允许范围）。
- 表示的日期不能是“公元前”或“公元前（公历前）”；它必须是公历日期。
- 如果 time 元素缺少有效的 datetime 属性，则元素的文本内容（time 开始和结束标签之间的所有内容）需要是有效的 datetime 值。

以下是一段 HTML 代码，包含根据规范编写 datetime 值的多种不同方式：

```
<!-- month -->
<time>2015-11</time>

<!-- date -->
<time>2015-11-12</time>

<!-- yearless date -->
<time>11-12</time>

<!-- time -->
<time>14:54:39</time>

<!-- floating date and time -->
<time>2015-11-12T14:54:39Z</time>

<!-- time-zone offset -->
<time>0800</time>

<!-- global date and time -->
<time>2015-11-12T06:54:39.929-0800</time>

<!-- week -->
<time>2015-W46</time>

<!-- duration -->
<time>4h 18m 3s</time>
```

time 元素的用途无穷无尽：日历事件、发布日期（用于博客文章、视频、新闻稿等等）、历史日期、交易记录、文章或内容更新，以及更多。

## 对现有功能的更改

虽然新元素和 API 一直是 HTML5 的主要关注点，但 Web 标记的最新迭代也对现有元素带来了更改。在大多数情况下，所做的更改都考虑了向后兼容性，以确保现有内容的标记仍然可用。

我们已经考虑过一些更改（例如文档类型声明、字符编码和内容类型）。让我们来看看 HTML5 规范中引入的其他重要更改。

## “废弃”一词已被废弃

在 HTML 和 XHTML 的早期版本中，不再推荐使用（因此从规范中删除）的元素被视为“废弃”。在 HTML5 中，不再存在废弃元素一说；现在使用的术语是“过时”。

过时元素分为两大类：“符合”过时功能和“不符合”过时功能。符合的功能在验证器中会提供警告，但仍会被浏览器支持。因此，您可以使用它们，但最好避免使用。

另一方面，不符合的功能被视为完全过时，不应使用。它们会在验证器中产生错误。

W3C 对这些功能有描述，并附有示例。⁵

## 链接内的块级元素

尽管大多数浏览器在过去都能很好地处理这种情况，但将块级元素（例如 div）放在 a 元素内部从来都不是有效的。相反，要生成有效的 HTML，您必须使用多个元素，并对该组进行样式设置以使其显示为单个块。

在 HTML5 中，您现在可以将几乎任何内容包裹在 a 元素中，而无需担心验证错误。您无法用元素包裹的唯一块内容是其他交互元素，例如表单元素、按钮和其他 a 元素。

## 粗体文本

HTML5 对粗体文本的语义定义进行了一些更改。在大多数浏览器中，使文本加粗的方式基本有两种：使用 b 元素或 strong 元素。

虽然 b 元素从未被废弃，但在 HTML5 之前，它不被鼓励使用，而应改用 strong。此前，b 元素是一种表示“使此文本以粗体显示”的方式。由于 HTML 应该关注内容的含义，而将呈现留给 CSS，因此这不尽令人满意。

根据规范⁶，在 HTML5 中，b 元素已被重新定义为表示一段文本，“出于实用目的而引起注意，但不传达任何额外重要性，也不暗示替代语气或情绪。” 给出的示例包括文档摘要中的关键词、评论中的产品名称、交互式文本驱动软件中的可操作词，或文章的导语。

与此同时，strong 元素仍然传达或多或少相同的含义。在 HTML5 中，它表示“对其内容具有强烈的重要性、严肃性或紧迫性。” 有趣的是，HTML5 规范允许 strong 元素嵌套。因此，如果整个句子是一个重要警告，但某些词语的重要性更大，那么句子可以包裹在一个 strong 元素中，而每个重要词语可以包裹在其自己的嵌套 strong 中。

## 斜体文本

除了对 b 和 strong 元素的修改外，HTML5 还更改了 i 元素的定义方式。

此前，i 元素仅用于呈现斜体文本。与 b 类似，此定义不尽令人满意。在 HTML5 中，定义已更新为“一段文本，使用替代语气或情绪，或以其他方式偏离正常散文，以指示不同的文本质量。” 因此，文本的外观与语义含义无关，尽管它仍然可能是斜体——这由您决定。

可使用 i 标签偏移的内容示例可能是另一种语言中的惯用语，例如 reductio ad absurdum，这是一个拉丁语短语，意思是“归谬法”。其他示例可能包括小说中代表梦境序列的文本，或期刊文章中物种的学名。

em 元素保持不变，但其定义已扩展以澄清其用法。它仍然指被强调的文本，就像日常用语中那样。例如，以下两个短语措辞完全相同，但由于 em 的使用不同，它们的含义发生了变化：

```
<p>Harry's Grill is the best <em>burger</em> joint in town.</p>
<p>Harry's Grill <em>is</em> the best burger joint in town.</p>
```

在第一个句子中，由于“burger”一词被强调，句子的含义侧重于所讨论的“店”类型。在第二个句子中，强调的是“is”一词，从而将句子焦点转移到 Harry’s Grill 是否真的是全镇最好的汉堡店这一问题上。




## 大文本和小文本

既不应该使用 i 也不应该使用 em 来标记出版物标题；相反，你应该使用 cite。

在本文讨论的四个元素（b、i、em 和 strong）中，唯一为其内容赋予上下文重要性的是 strong 元素。

big 元素以前用于表示以大字体显示的文本。big 元素现在是一个不符合规范的过时特性，不应使用。然而，small 元素仍然有效，但含义不同。

以前，small 旨在描述“小字体文本”。在 HTML5 中，它表示“旁注，例如细则”。small 可能被使用的一些示例包括页脚文本中的信息、细则以及条款和条件。small 元素仅应用于短文本片段。因此，你不会使用 small 来标记整个“使用条款”页面的正文。

尽管 small 的表现层含义已从定义中移除，但 small 标签内的文本很可能仍然会比文档其余部分显示得更小。

例如，《The HTML5 Herald》的页脚包含版权声明。由于这本质上是法律细则，因此非常适合使用 small 元素：

```
<small>&copy; SitePoint Pty. Ltd.</small>
```

## 刺眼的 cite

cite 元素在 HTML5 中最初被重新定义，伴随着一些争议。在 HTML4 中，cite 元素表示“引用或对其他来源的参考”。在该定义范围内，规范允许将人名用 cite 标记（例如，归因于个人的引用）。

HTML5 规范的早期版本禁止将 cite 用于人名，这似乎违背了向后兼容性原则。现在，规范已回归到与原定义更相似的定义，将 cite 定义为“对创意作品的引用。它必须包括作品的标题或作者的姓名（个人、人群或组织）或 URL 引用，或缩写形式的引用。”

以下是规范中的示例：

```
<p>In the words of <cite>Charles Bukowski</cite> -
<q>An intellectual says a simple thing in a hard way. An artist says
a hard thing in a simple way.</q></p>
```

## 描述列表（而非定义列表）

现有的 dl（定义列表）元素及其关联的 dt（术语）和 dd（描述）子元素，已在 HTML5 规范中重新定义。以前，除了术语和定义外，规范还允许 dl 元素标记对话，但现在规范禁止这样做。

在 HTML5 中，这些列表不再称为“定义列表”；它们现在被称为更通用的“描述列表”或“关联列表”。它们应用于标记任何类型的名称-值对，包括术语和定义、元数据主题和值、以及问题和答案。

以下是使用 CSS 术语及其定义的示例：

```
<dl>
<dt>Selector:</dt>
<dd>The element(s) targeted.</dd>
<dt>Property:</dt>
<dd>The feature used to add styling to the targeted element,
defined before a colon.</dd>
<dt>Value:</dt>
<dd>The value given to the specified property, declared after the
colon.</dd>
</dl>
```

## 其他新元素和功能

我们已介绍并详细阐述了一些更实用的新元素和功能。在本节中，让我们简要介绍一些已添加到 HTML5 规范中但较少为人知的元素、属性和功能。

## details 元素

这个新元素有助于标记文档中隐藏但可展开以显示更多信息的部分。该元素的目的是为 Web 上常见的功能提供原生支持——一个带有标题，并隐藏更多信息或功能的可折叠框。

通常，此类小部件是使用 HTML 和 JavaScript 的组合来创建的。将其纳入 HTML5 删除了脚本要求，并简化了 Web 作者的实现，从而有助于减少页面加载时间。

标记后可能如下所示：

```
<details>
<summary>Some Magazines of Note</summary>
<ul>
<li><cite>Bird Watcher's Digest</cite></li>
<li><cite>Rower's Weekly</cite></li>
<li><cite>Fishing Monthly</cite></li>
</ul>
</details>
```

在示例中，summary 元素的内容会显示给用户，但其余内容将被隐藏。点击 summary 后，隐藏的内容会出现。

如果 details 没有定义的 summary，浏览器将定义一个默认 summary（例如，“Details”）。如果你希望隐藏的内容默认可见，可以在 details 元素上使用布尔 open 属性。

summary 元素只能作为 details 的子元素使用，且如果使用，必须是第一个子元素。

截至撰写本文时，details 缺乏完整的浏览器支持（IE 和 Firefox 不支持它），但情况正在改善。为了填补空白，有几个基于 JavaScript 的 polyfill 可用，包括 Mathias Bynens 的 jQuery 版本 7 和 Maksim Chemerisuk 的原生 JavaScript 版本 8。

## 自定义有序列表

使用 ol 元素标记的有序列表在网页中非常常见。HTML5 引入了一个名为 reversed 的新布尔属性，当存在时，它会反转列表项上的数字，允许你以降序显示列表。此外，HTML5 重新引入了在 HTML4 中被弃用的 start 属性。start 属性允许你指定列表应从哪个数字开始。

reversed 和 start 的支持情况良好。截至撰写本文时，Internet Explorer 是唯一不支持反向有序列表的浏览器。如果你需要 polyfill，可以使用本书某位作者的脚本。9

## 作用域样式

在 HTML5 中，style 元素（用于直接在页面中嵌入样式，而非引用链接的样式表）允许使用名为 scoped 的布尔属性。请看以下代码示例：

```
<h1>Page Title</h1>
<article>
<style scoped>
h1 {
  color: blue;
}
</style>
<h1>Article Title</h1>
<p>Article content.</p>
</article>
```

由于存在 scoped 属性，style 元素内声明的样式将仅应用于父元素及其子元素（如果级联规则允许），而不是整个文档。这允许文档内的特定部分（例如本示例中的 article 元素）及其关联样式轻松移植。

这当然是一个方便的新功能，但可能需要一些时间才能在所有浏览器中实现。目前唯一支持作用域样式的浏览器是 Firefox。Chrome 以前支持它，但由于“代码复杂度高”而将其移除。在撰写本文时，IE 团队没有近期计划添加此功能。

## 脚本的 async 属性

script 元素现在允许使用 async 属性，该属性类似于现有的 defer 属性。使用 defer 指定浏览器应在页面标记解析后才加载脚本。新的 async 属性允许你指定脚本应异步加载。这意味着它应在可用时尽快加载，而不会在加载时导致页面上其他元素延迟。defer 和 async 都是布尔属性。

这些属性仅应在 script 元素定义外部文件时使用。对于旧版浏览器，你可以同时包含 async 和 defer，以确保在必要时使用其中之一。在实践中，这两个属性都会使浏览器在下载脚本时不暂停页面渲染；然而，async 通常更有利，因为它会在执行其他渲染任务时在后台加载脚本，并在脚本可用时立即执行。

如果你加载的脚本没有其他依赖项，并且让脚本尽快加载（而不是在页面加载后）有利于用户体验，那么 async 属性特别有用。不过还应注意，如果页面加载多个脚本，defer 属性确保它们按出现顺序加载，而 async 则无法保证顺序。

## picture 元素

HTML5 规范中最新添加的功能之一是 picture 元素，旨在帮助响应式网页设计，特别是响应式图像。picture 允许你定义多个图像来源。这样，移动浏览器用户可以下载图像的低分辨率版本，而平板电脑和桌面用户则可获得更大的版本。





picture 元素有其伴随的 source 元素（这些元素也用于 video 和 audio 元素，如第 5 章所述），此外还有一些新属性，例如 `srcset` 和 `sizes`。这两个属性可用于 `picture`、`img` 和 `source`。

如需深入了解这些新功能在响应式图像实现中的使用方式，请参阅 Eric Portis 在 *A List Apart* 上的这篇优秀文章。<sup>12</sup>

## 其他值得注意的功能

以下是一些你可能想要使用的进一步的 HTML5 新功能，每个功能的浏览器支持程度各不相同：

- `dialog` 元素，表示“用户与之交互以执行任务的应用程序的一部分；例如，对话框、检查器或窗口。”
- `a` 元素的 `download` 属性，用于指示目标资源应被下载而不是导航（例如，对于 PDF 很有用）。
- `iframe` 元素的 `sandbox` 和 `seamless` 属性。`sandbox` 允许你在受限条件下运行外部页面，而 `seamless` 属性将 `iframe` 内容与父文档更紧密地集成，更无缝地采用其样式。
- `menu` 元素及其 `menuitem` 子元素，允许你创建交互式命令列表。例如，你可以为 `Edit` 菜单添加 `Copy`、`Cut` 和 `Paste` 选项，并根据需要添加脚本功能。
- `address` 元素，允许你标记应用于最近的 `article` 或 `body` 元素的联系信息。

这里还有其他未讨论的新元素，仅仅是因为篇幅有限。请务必不时查看规范，了解是否有任何新内容添加或更改。<sup>13</sup>

## 标记的未来——Web 组件？

在过去的一年左右，一项名为“Web 组件”的新规范，由在 Google Chrome 浏览器工作的工程师发起，在业界获得了广泛关注，并已获得一些显著的浏览器支持。简而言之，Web 组件分为四个主要部分，此处简要总结。

### 自定义元素

自定义元素<sup>14</sup>允许开发者使用自定义 API 定义自己的 DOM 元素。这些元素及其关联的脚本和样式旨在作为封装组件轻松移植和重用。

### Shadow DOM

Shadow DOM<sup>15</sup>允许你定义一种隐藏的 DOM 节点子树，它存在于自己的命名空间中，位于自定义元素内部。这封装了子树以防止命名冲突，使整个节点树可以随自定义元素一起移植。

### HTML 导入

HTML 导入<sup>16</sup>功能是一种在其他 HTML 文档中包含和重用 HTML 文档的方法，类似于在 PHP 中使用“include”文件。导入通过 HTML 的 <link> 标签包含，该标签通常用于嵌入外部 CSS。

### HTML 模板

最后，还有新的 template 标签<sup>17</sup>。这个新元素是前端开发中名为“客户端模板”的流行趋势的解答的一部分。template 元素本身不做任何事情，但它与一些脚本配合使用，以便在需要时将预定义的文档片段插入文档中。

许多人期望 Web 组件——特别是自定义元素——是 Web 标记和脚本的未来。但时间会证明一切。Web 组件非常深入；我们大概可以为此主题写一整本书！如果你想了解更多，请查看上面引用的规范链接或下面列出的来源：

- WebComponents.org
- Polymer（自定义元素的 Polyfill）
- Pankaj Parashar 编著的《Web 组件和 Polymer 简介》
- Ajrai Mangal 编著的《Shadow DOM 简介》
- Eric Bidelman 编著的《HTML 的新 template 标签》
- Armando Roggio 编著的《HTML 导入简介》

## 验证 HTML5 文档

在第 2 章中，我们向你介绍了 HTML5 的若干语法更改，并涉及了一些与验证相关的问题。让我们进一步扩展这些概念，以便你能更好地了解页面验证的变化。

HTML5 验证器不再关心代码风格。你可以使用大写或小写，省略属性的引号，排除可选的闭合标签，并随心所欲地不一致，你的页面仍然是有效的。

那么，你会问，HTML5 验证器认为什么是错误呢？它会提醒你元素使用不正确、元素出现在不应该出现的位置、缺少必需属性、属性值不正确等等。简而言之，验证器会告知你的标记是否与规范冲突，因此在开发页面时它仍然是一个有价值的工具。

为了让你更好地了解 HTML5 与过于严格的 XHTML 有何不同，让我们逐一了解一些具体情况。这样，你就能了解在 HTML5 中什么被视为有效：

在基于 XHTML 的语法中曾经是必需的一些元素，现在不再是文档通过 HTML5 验证所必需的；示例包括 html 和 body 元素。这是因为即使你排除它们，浏览器也会自动将它们包含在文档中。

空元素（即没有相应闭合标签或没有任何内容的元素）不需要使用闭合斜杠来关闭；示例包括 meta 和 br。

元素和属性可以是大写、小写或混合大小写。

属性值周围不需要引号。例外情况是使用多个空格分隔的值，或者 URL 作为值出现且包含带有等号 (=) 字符的查询字符串时。

在基于 XHTML 的语法中曾经是必需的一些属性，在 HTML5 中不再是必需的。示例包括 script 元素的 type 属性，以及 html 元素的 xmlns 属性。

一些在 XHTML 中已弃用且因此无效的元素现在是有效的；一个示例是 embed 元素。

不出现在任何元素内部而直接放置在 body 元素内的孤立文本会使 XHTML 文档无效；在 HTML5 中则不是这种情况。

在 XHTML 中必须关闭的一些元素，在 HTML5 中可以保持打开而不会导致验证错误；示例包括 p、li 和 dt。

form 元素不需要具有 action 属性。

表单元素（例如 input）可以作为 form 元素的直接子元素放置；在 XHTML 中，需要另一个元素（例如 fieldset 或 div）来包装表单元素。

textarea 元素不需要具有 rows 和 cols 属性。

链接的 target 属性在 XHTML 中以前已弃用。现在它在 HTML5 中是有效的。

- 如前所述，块级元素可以放置在链接（a）元素内部。
- 如果 & 字符作为页面上的文本出现，则无需将其编码为 &amp;。

这是 XHTML 严格模式与 HTML5 验证之间差异的一个相当全面（尽管远非详尽）的列表。其中一些是风格选择，因此我们鼓励你选择一种风格并保持一致。我们在上一章中概述了一些首选风格选择，欢迎你在自己的 HTML5 项目中采纳这些建议。

## 更严格的验证工具

如果你想使用更严格的指南来验证标记的语法风格，有可用的工具可以帮助你。其中一个工具是 Philip Walton 的 HTML Inspector。<sup>24</sup> 要使用它，可以在开发阶段将脚本包含在页面中，然后在开发者工具中打开浏览器的 JavaScript 控制台并运行命令 HTMLInspector.inspect()。这将直接在控制台中显示一些警告和建议，说明如何改进你的标记。HTML Inspector 还允许你更改配置以根据自己的需求自定义工具。

## 总结

到目前为止，我们已经了解了 HTML5 中几乎所有新的语义和语法更改。其中一些信息可能一开始有点难以消化，但别担心！熟悉 HTML5 的最佳方法就是使用它——从你的下一个项目开始。尝试使用我们在上一章中介绍的一些结构元素，或本章中看到的一些文本级语义。如果你不确定某个元素的用途，请返回阅读关于它的章节，或者更好的是，直接阅读规范本身。虽然规范的语言肯定比本书中的文本更枯燥（至少，我们希望如此！），但规范可以提供更完整的图景，说明给定元素的预期用途。请记住，HTML5 规范仍在开发中，因此我们所涵盖的一些内容仍可能在新的 HTML5.1 版本（或在 HTML5“活标准”中。


standard，”如果你遵循 WHATWG 的定义）。规范将始终包含最新信息。

在下一章中，我们将探讨 HTML5 引入的一个关键新功能部分：表单及表单相关功能。

# HTML5 表单

我们已经编写了页面的大部分内容，你现在几乎了解了关于新 HTML5 元素及其语义的所有知识。但在着手制作网站外观之前——我们将在第 7 章中进行这项工作——我们先暂时离开 *The HTML5 Herald* 的首页，去看看注册页面。这将说明 HTML5 在 Web 表单方面有什么可提供的。

HTML5 Web 表单引入了新的表单元素、输入类型、属性、原生验证和其他表单功能。其中许多功能我们在界面中使用了多年：表单验证、组合框、占位符文本等等。区别在于，以前我们必须求助于 JavaScript 来创建这些行为；现在它们直接在浏览器中可用。你只需要在标记中包含属性即可使其可用。

HTML5 不仅让开发者更轻松地编写表单标记，对用户也更好。由于客户端验证由浏览器原生处理，不同网站之间将有更大的一致性，而且许多页面加载速度会更快，无需所有那些冗余的 JavaScript。

让我们深入了解！

## 我们工具箱中的可靠工具

表单通常是开发者在页面中添加的最后一件事——许多开发者觉得表单单调乏味。好消息是 HTML5 为编写表单增添了一些乐趣。到本章结束时，我们希望你期待在标记中适当地使用表单元素。

让我们用传统的 HTML 开始我们的注册表单：

```
<form id="register" method="post">
<header>
<h1>Sign Me Up!</h1>
<p>I would like to receive your fine publication.</p>
</header>

<ul>
<li>
<label for="register-name">My name is:</label>
<input type="text" id="register-name" name="name">
</li>
<li>
<label for="address">My email address is:</label>
<input type="text" id="address" name="address">
</li>
<li>
<label for="url">My website is located at:</label>
<input type="text" id="url" name="url">
</li>
<li>
<label for="password">I would like my password to be:</label>
<p>(at least 6 characters, no spaces)</p>
<input type="password" id="password" name="password">
</li>
<li>
<label for="rating">On a scale of 1 to 10, my knowledge of
HTML5 is:</label>
<input type="text" name="rating" id="rating">
</li>
<li>
<label for="startdate">Please start my subscription on:</label>
<input type="text" id="startdate" name="startdate">
</li>
</li>
```

```
<label for="quantity">I would like to receive <input
type="text" name="quantity" id="quantity"> copies of <cite>
The HTML5 Herald</cite></label>
<li>
<label for="upsell">Also sign me up for <cite>The CSS3
Chronicle</cite></label>
<input type="checkbox" id="upsell" name="upsell" value="CSS
Chronicle">
</li>
<li>
<input type="submit" id="register-submit" value="Send Post
Haste!">
</li>
</ul>
</form>
```

这个示例注册表单使用了自 HTML 最早版本起就可用的表单元素。该表单通过 label 和 p 元素向用户提供关于每个字段预期数据类型的提示，因此即使是你的 Netscape 4.7 和 IE5 用户（开玩笑的！）也能理解表单。它能工作，但当然可以改进。

在本章中，我们将增强此表单以包含 HTML5 表单功能。
HTML5 提供了针对电子邮件地址、URL、数字、日期等的新输入类型。
除此之外，HTML5 引入了可与新旧输入类型一起使用的属性。这些属性允许你提供占位符文本、
将字段标记为必填，并声明可接受的数据类型——所有这些都无需 JavaScript。

我们将在本章后面介绍所有新添加的输入类型。在此之前，
让我们先看看 HTML5 提供的新表单属性。

## HTML5 表单属性

多年来，开发者一直在编写（或复制粘贴）JavaScript 片段来
验证用户在表单字段中输入的信息：哪些元素是必填的，
接受哪种类型的数据，等等。HTML5 提供了几个属性，
允许我们规定什么是可接受的值并向用户报告错误，
所有这些都无需使用任何 JavaScript。

支持这些 HTML5 属性的浏览器会将用户输入的数据与属性值进行比较，例如开发者（你）提供的正则表达式模式。它们会检查所有必填字段是否确实已填写，如果允许则启用多个值，等等。更棒的是，包含这些属性不会损害旧版浏览器；它们会简单地忽略无法理解的属性。事实上，你可以使用这些属性及其值来驱动脚本回退，而不是将验证模式硬编码到 JavaScript 代码中或向标记中添加多余的类。我们稍后将介绍如何实现这一点；现在，让我们浏览一些新属性。

### required 属性

布尔类型的 required 属性告诉浏览器仅在相关字段填写时才提交表单。显然，这意味着字段不能为空，但它还意味着，取决于其他属性或字段的类型，只会接受某些类型的值。本章稍后，我们将介绍不同的方法来让浏览器知道表单中预期哪种数据。

如果必填字段为空，表单将无法提交。Opera、Firefox、Internet Explorer 10+ 和 Chrome 会向用户提供错误消息；例如，如果留空，会显示“请填写此字段”或“你必须指定一个值”。

![](img/2b138c20966528ff3745bbe6412f8a7f_92_0.png)

### 聚焦

让我们快速回顾一下：当用户用鼠标点击字段、在触摸设备上用手指点击字段、使用键盘 Tab 键切换到字段，或点击或触摸与该表单元素关联的标签时，表单元素就会获得焦点。对于输入元素，使用键盘输入将向该元素输入数据。

在 JavaScript 焦点事件术语中，当表单元素获得焦点时会触发 focus 事件，当失去焦点时会触发 blur 事件。

在 CSS 中，可以使用 :focus 伪类来为当前具有焦点的元素设置样式。

required 属性适用于除 button、submit、image、range、color 和 hidden 之外的任何输入类型，这些类型通常都有默认值，因此该属性将是多余的。与我们迄今看到的其他布尔属性一样，语法可以是简单地写 required，或者如果你使用 XHTML 语法，则写 required="required"。

让我们将 required 属性添加到我们的注册表单中。我们将把姓名、电子邮件地址、密码和订阅开始日期字段设为必填：

```
<ul>
<li>
<label for="register-name">My name is:</label>
<input type="text" id="register-name" name="name" required aria-required="true">
</li>
<li>
<label for="email">My email address is:</label>
<input type="text" id="email" name="email" required aria-required="true">
</li>
<li>
<label for="url">My website is located at:</label>
<input type="text" id="url" name="url">
</li>
<li>
<label for="password">I would like my password to be:</label>
<p>(at least 6 characters, no spaces)</p>
<input type="password" id="password" name="password" required aria-required="true">
</li>
<li>
<label for="rating">On a scale of 1 to 10, my knowledge of HTML5 is:</label>
<input type="text" name="rating" type="range">
</li>
<li>
<label for="startdate">Please start my subscription on:</label>
<input type="text" id="startdate" name="startdate" required aria-required="true">
</li>
<li>
<label for="quantity">I would like to receive <input type="text" name="quantity" id="quantity"> copies of <cite>The HTML5 Herald</cite></label>
</li>
<li>
<label for="upsell">Also sign me up for <cite>The CSS3 Chronicle</cite></label>
<input type="checkbox" id="upsell" name="upsell" value="CSS Chronicle">
```


```
</li>
<li>
<input type="submit" id="register-submit" value="Send Post
Haste">
</li>
</ul>
```

## 改善无障碍访问

你可以包含 WAI-ARIA 属性 aria-required="true" 以改善无障碍访问；然而，由于大多数浏览器和屏幕阅读器现在原生支持 required 属性，这很快将变得不必要。有关 WAI-ARIA 的简要介绍，请参见附录 B。

图 4.1、图 4.2 和图 4.3 显示了在尝试提交表单时 required 属性的行为。

![](img/2b138c20966528ff3745bbe6412f8a7f_94_0.png)

图 4.1. Firefox 中的必填字段验证消息

![](img/2b138c20966528ff3745bbe6412f8a7f_94_1.png)

图 4.2. 在 Opera 中的显示效果 ...

![](img/2b138c20966528ff3745bbe6412f8a7f_95_0.png)

图 4.3... 以及在 Google Chrome 中

## 样式化必填表单字段

你可以使用 :required 伪类来样式化必填表单元素，使用 :optional 伪类来样式化可选表单元素（或使用否定伪类 :not(:required)）。你也可以分别使用 :valid 和 :invalid 伪类来样式化有效和无效字段。借助这些伪类和一点 CSS 技巧，你可以为视力正常的用户提供视觉提示，指示哪些字段是必填的，并对成功的数据输入提供反馈：

```
input {
 background-position: 0% 50%;
 background-repeat: no-repeat;
 padding-left: 15px;
}
input:required {
 background-image: url('.../images/required.png');
}
input:focus:invalid {
 background-image: url('.../images/invalid.png');
}
input:focus:valid {
 background-image: url('.../images/valid.png');
}
```

我们正在为必填表单字段添加背景图像（一个星号）。由于 input 是替换元素或空元素，无法在其中包含生成的内容，因此我们改用背景图像。我们还为有效和无效字段添加了单独的背景图像。只有当表单元素获得焦点时，此更改才会显现，以避免表单看起来过于杂乱。

![](img/2b138c20966528ff3745bbe6412f8a7f_96_0.png)

## Firefox 会对无效元素应用样式

请注意，Firefox 会对无效元素应用其自身的样式（红色阴影），如前面图 4.1 所示。你可能希望使用以下 CSS 移除原生的投影阴影：

```css
:invalid { box-shadow: none; }
```

![](img/2b138c20966528ff3745bbe6412f8a7f_96_1.png)

## 针对旧版浏览器的样式

旧版浏览器（如 IE8 和 IE9）不支持 :required 伪类，但你仍可使用属性选择器提供针对性样式：

```css
input:required,
input[required] {
background-image: url('../images/required.png');
}
```

你还可以将此属性作为钩子，用于在不支持 HTML5 表单验证的浏览器中进行表单验证。你的 JavaScript 代码可以检查无值输入上是否存在 required 属性，如果发现任何此类输入，则不提交表单。

## placeholder 属性

placeholder 属性允许在表单元素内部（空间允许的情况下）显示一条简短的提示，告知用户应在该字段中输入哪种类型的数据。当字段获得焦点且用户至少输入一个字符时，占位符文本会消失；当值为空时，它会重新出现。开发者多年来一直通过 JavaScript 提供类似功能——添加一个临时值，然后在获得焦点时清除该值——但在 HTML5 中，placeholder 属性允许此功能原生实现，无需 JavaScript，并且会一直显示直到输入值为止。

对于 The HTML5 Herald 的注册表单，我们将在网站 URL 和开始日期字段上添加占位符：

```
<li>
<label for="url">My website is located at:</label>
<input type="text" id="url" name="url"
placeholder="e.g. http://example.com">
</li>
...
<li>
<label for="startdate">Please start my subscription on:</label>
<input type="text" id="startdate" name="startdate" required
aria-required="true" >
</li>
```

在 Internet Explorer 中，由于 placeholder 属性仅在 IE10 中获得支持，且占位符文本在用户输入数据后就会消失，你不应将其作为告知用户要求的唯一方式。如果你的提示超过了字段的大小，请在标签中的 input 的 title 属性或输入元素旁边的文本中描述要求。一些开发者建议将“e.g.”作为占位符文本的一部分，以明确表明这是占位符文本，而非实际预填数据。

从 Safari 4、Chrome 10、Opera 11.1、Firefox 4、Android 2.3 和 Internet Explorer 10 开始的所有浏览器都支持 placeholder 属性，尽管 placeholder 的原始实现是在获得焦点时而非在输入数据时移除占位符文本。

## 使用 JavaScript 进行垫片支持

与本章中的其他内容一样，即使在处理不支持该属性的旧版浏览器时，包含 placeholder 属性也无妨。

与 required 属性一样，你可以利用 placeholder 属性及其值，让旧版 Internet Explorer 表现得好像支持它一样——只需借助一点 JavaScript 垫片魔法。

具体做法如下：首先，使用 JavaScript 确定哪些浏览器不支持该属性。然后，在这些浏览器中，使用一个创建伪占位符的函数。该函数需要确定哪些表单字段包含 placeholder 属性，然后暂时获取该属性的内容，并用该文本替换空的 value 属性。

然后你需要设置两个事件处理程序：一个在获得焦点时清除字段的值，另一个在失去焦点时如果表单控件的值仍为空字符串，则替换占位符值。如果你使用此技巧，请确保 placeholder 属性的值不是用户可能实际输入的内容，或者改用“e.g.”前缀来指示占位符是示例而非有效值。此外，请记住在提交表单时清除伪占位符。否则，你会收到大量“(XXX) XXX-XXXX”形式的提交！

让我们来看一个示例 JavaScript 片段，以使用 placeholder 属性逐步增强我们的表单元素。

以下是我们的 placeholder 垫片：

```
<script>
  // check if supported
  if (!Modernizr.input.placeholder) {
    // get all the form controls with the placeholder attribute
    var fcToCheck = document.querySelectorAll("*[placeholder]"),
      frmsToCheck = document.querySelectorAll("form"),
      i, count;
    // loop through form controls with placeholder attribute,
    // copy placeholder value into value, clearing on focus and
    // resetting, if empty, on blur
    for (var i = 0, count = fcToCheck.length; i < count; i++) {
      if (fcToCheck[i].value == "") {
        fcToCheck[i].value = fcToCheck[i].getAttribute("placeholder");
        fcToCheck[i].classList.add("placeholder");
        fcToCheck[i].addEventListener("focus", function() {
          if (this.value == this.getAttribute("placeholder")) {
            this.value = "";
            this.classList.remove("placeholder");
          }
        });
        fcToCheck[i].addEventListener("blur", function() {
          if (this.value == "") {
            this.value = this.getAttribute("placeholder");
            this.classList.add("placeholder");
          }
        });
      }
    }
    for(i = 0, count = frmsToCheck.length; i < count; i++) {
        frmsToCheck[i].addEventListener('submit', function(e) {
            var i, count, phcHd;

            // first do all the checking for required
            // element and form validation.
            // Only remove placeholders before final submission
            phcHd = this.querySelectorAll('[placeholder]');
            for(i = 0, count = phcHd.length; i < count; i++) {
                //if the placeholder still equals the value
                if(phcHd[i].value == phcHd[i].getAttribute(
                    'placeholder')) {
                    // don't submit if required
                    if(phcHd[i].hasAttribute('required')) {
                        // create error messaging
                        phcHd[i].classList.add('error');
                        e.preventDefault();
                    } else {
                        // if not required, clear value before submitting.
                        phcHd[i].value = '';
                    }
                } else {
                    // remove legacy error messaging
                    phcHd[i].classList.remove('error');
                }
            } );
        });
    }
</script>
```

关于此脚本首先需要注意的是，我们使用 Modernizr JavaScript 库来检测对 placeholder 属性的支持。有关 Modernizr 的更多信息请参见附录 A，但目前只需了解它为浏览器中给定的 HTML5 和 CSS3 功能的存在提供了一整套 true 或 false 属性即可。在此例中，我们使用的属性相当自解释。如果浏览器支持 placeholder，Modernizr.input.placeholder 将为 true，否则为 false。

如果我们确定不支持 placeholder，我们会获取页面上所有带有 placeholder 属性的元素。对于每个元素，我们检查其 value



如果不为空，则用 `placeholder` 属性的值替换该值。在此过程中，我们将 `placeholder` 类添加到元素中，以便您可以在 CSS 中浅化字体颜色，或以其他方式使其看起来更像原生占位符。当用户聚焦到带有伪占位符的输入时，脚本会清除值并移除类。当用户移除焦点时，脚本会检查是否有值。如果没有，我们会重新添加占位符文本和类。

在提交表单之前，我们需要检查是否有任何表单控件的值与其 `placeholder` 属性匹配。在此场景中，我们还可以在提交表单时检查是否有任何必填输入仍然带有 `placeholder` 类。如果表单控件是必填的，我们会添加错误消息并阻止表单提交。如果表单控件不是必填的，我们会在提交前清除仍然存在的占位符值，但仅在没有必填元素阻止表单提交的情况下才清除这些值。

在向表单添加重置按钮之前，请确定用户是否会想要丢弃所有工作。如果答案是肯定的并且您包含重置按钮，请注意，如果用户单击重置按钮，我们的伪占位符将消失，但 `placeholder` 类将保留，因为我们在 polyfill 中使用了该值。

这是 HTML5 polyfill 的一个绝佳示例：我们使用 JavaScript 仅为不支持原生功能的浏览器提供支持，并且我们通过利用已就位的 HTML5 元素和属性来实现这一点，而不是在 JavaScript 中求助于额外的类或硬编码值。

虽然 `placeholder` 属性可能不是最需要 polyfill 的属性，但它是一个很好的示例，说明我们如何在为所有新属性提供 polyfill 支持的同时简化表单验证脚本，同时保持内容层和表现层之间的分离。

## `pattern` 属性

`pattern` 属性允许您提供一个正则表达式，用户的输入必须匹配该表达式才能被视为有效。对于用户可以输入自由格式文本的任何输入，您可以使用 `pattern` 属性限制可接受的语法。

模式中使用的正则表达式语言与 JavaScript 相同，都是基于 Perl 的正则表达式语法，区别在于 `pattern` 属性必须匹配整个值，而不仅仅是子集。在包含模式时，您应始终向用户指明预期（且必需）的模式是什么。

全局 `title` 属性在与 `pattern` 属性一起使用时具有特殊意义。由于浏览器目前会在悬停时（例如作为工具提示）显示 `title` 属性的值，请包含比占位符文本更详细的模式说明，并且这些说明应构成一个连贯的语句。在支持带有错误消息的原生表单验证的浏览器中，该 `title` 属性还将与浏览器的默认错误消息一起显示，我们将在本章后面介绍这一点。

## 正则表达式

正则表达式是大多数编程语言的一个功能，允许开发人员指定字符模式并检查给定字符串是否匹配该模式。正则表达式对未入门者来说臭名昭著地难以理解。例如，检查字符串是否格式化为十六进制颜色值的一个可能正则表达式是：#[A-Fa-f0-9]{6}。

关于正则表达式语法的完整教程超出了本书的范围，但如果您想学习，网上有大量优秀的资源、2 个教程、3 个速查表 4 可供参考。或者，您可以在网上搜索或在论坛上询问，寻找适合您需求的模式。

作为一个基本示例，让我们在表单的密码字段中添加一个 `pattern` 属性。我们想要强制要求密码至少六个字符长且不含空格：

```
<li>
<label for="password">I would like my password to be:</label>
<p>(at least 6 characters, no spaces)</p>
<input type="password" id="password" name="password" required title="(at least 6 characters, no spaces)" pattern="\S{6,}"> </li>
```

\S 指的是“任何非空白字符”，而 {6,} 表示“至少六次”。如果您想要规定最大字符数，例如六到十个字符的语法，则是 \S{6,10}。

与 `required` 属性一样，如果模式没有匹配项，`pattern` 属性将阻止表单提交，并提供错误消息。

如果您的模式不是有效的正则表达式，则在验证目的上将被忽略。

`pattern` 属性自 Firefox 4、Safari 5、Chrome 10、Opera 11、IE10 和 Android 2.3 以来在所有浏览器中都得到了某种程度的支持。所谓“某种程度”，是指虽然所有浏览器现在都支持 `pattern` 属性，但有些浏览器（特别是 Safari 以及 Android 4.4 及更早版本）允许在表单提交时发送无效数据。

此外，类似于 `placeholder` 和 `required` 属性，您可以使用此属性的值为不支持的浏览器提供 JavaScript 验证代码的基础。

## `disabled` 属性

布尔型 `disabled` 属性比 HTML5 存在的时间更长，但在一定程度上已得到扩展。它可以与除新 `output` 元素之外的任何表单控件一起使用，并且与 HTML 的早期版本不同，HTML5 允许您在 `fieldset` 上设置 `disabled` 属性，并使其应用于该 `fieldset` 包含的所有表单元素。

通常，带有 `disabled` 属性的表单元素在浏览器中默认会显示为灰色。浏览器将禁止用户聚焦到设置了 `disabled` 属性的表单控件。此属性通常用于在所有字段正确填写之前禁用提交按钮。

您可以在 CSS 中使用 `:disabled` 伪类来设置禁用表单控件的样式，并使用 `:enabled` 或 `:not(:disabled)` 伪类来定位未禁用的表单控件。

带有 `disabled` 属性的表单控件不会随表单一起提交，因此它们的值在服务器端的表单处理代码中不可访问。如果您希望用户无法编辑但仍能看到并提交的表单值，请使用 `readonly` 属性。

## `readonly` 属性

`readonly` 属性与 `disabled` 属性类似：它使用户无法编辑表单字段。然而，与 `disabled` 不同的是，该字段可以接收焦点，并且其值会随表单一起提交。

在评论表单中，我们可能希望包含当前页面的 URL 或正在评论的文章标题，让用户知道我们正在收集这些数据，但不允许他们更改：

```
<label for="about">Article Title</label>
<input type="text" name="about" id="about" readonly
value="http://www.thehtml5herald.com/register.html">
```

## `multiple` 属性

如果存在 `multiple` 属性，则表示表单控件中可以输入多个值。虽然它在 HTML 的早期版本中可用，但仅适用于 `select` 元素。在 HTML5 中，它也可以添加到 `file`、`email` 和 `range` 输入类型中。如果存在，用户可以选择多个文件、包含多个逗号分隔的电子邮件地址，或拥有带有两个滑块的范围。

虽然自移动版 Safari 7 和 IE10 以来，所有浏览器都支持多文件输入，但截至撰写本文时，`range` 输入上的 `multiple` 属性尚未在任何地方得到支持。

> **空格还是逗号？**
> 
> 您可能会注意到，电子邮件输入的 iOS 触摸键盘包含一个空格。
> 当然，电子邮件地址中不允许使用空格，但浏览器允许您在必需的逗号之外使用空格来分隔多个电子邮件。最初，某些浏览器不允许使用空格，但在逗号分隔符后添加空格已被纳入规范。

## `form` 属性

不要与 `form` 元素混淆，HTML5 中的 `form` 属性允许您将表单元素与它们未嵌套的表单关联。这意味着您现在可以将 `fieldset` 或表单控件与文档中的任何其他表单关联。这解决了表单不可嵌套的长期问题。虽然您仍然无法嵌套表单，但您可以将“嵌套”的表单控件与非祖先的表单关联。

`form` 属性的值是应与 `fieldset` 或控件关联的表单元素的 ID。

如果省略该属性，控件将仅随其嵌套的表单一起提交。如果您包含 `form` 属性然后将其移除，请确保使用 `el.removeAttribute('form')` 而不是 `el.setAttribute('form', '')`。如果包含了 `form` 属性但值为空或指向无效的表单 ID，则表单控件将与页面上的所有表单解除关联，并且不会随任何表单一起提交，包括它可能嵌套在其中的任何祖先表单。

此属性自 Android 4 和 IE 11 以来在所有浏览器中都受支持。

## `autocomplete` 属性

`autocomplete` 属性指定表单或表单控件是否应具有自动完成功能。对于大多数表单字段，这将是用户开始输入时出现的下拉列表。对于密码字段，则是将密码保存在浏览器中的功能。该属性的支持在浏览器中已存在多年，尽管直到 HTML5 才被纳入规范。

如果从表单控件或表单中省略了 `autocomplete` 属性，则默认值为 `on`。您上次填写表单时可能已经注意到这一点。要在表单控件（或表单）上禁用自动完成功能，请使用 `autocomplete="off"`。这对于敏感信息（例如信用卡号码）或永远不需要重复使用的数据（例如 CAPTCHA）来说是个好主意。





自动完成功能同样由浏览器控制，无视开发者设置的偏好。虽然默认值为 on，但浏览器必须启用它才能起作用；不过，将 `autocomplete` 属性设置为 `off` 会覆盖浏览器对相关表单控件的开启偏好。

## datalist 元素和 list 属性

datalist 目前除 Safari 外所有浏览器均支持，起始于 IE10 和 Android 4.4.3。在默认表单中，它们满足一个常见需求：一个带有预定义自动完成功能选项集的文本字段。与 select 元素不同，用户可以输入任何喜欢的值，但会看到一组建议选项。

![](img/2b138c20966528ff3745bbe6412f8a7f_105_0.png)

图 4.4. Firefox 中 datalist 元素的实际效果

对于某些输入类型，如 `text` 和 `date` 输入类型，当用户在字段中输入时，会显示一个下拉选项列表，如图 4.4 所示。对于 `range` 输入类型，浏览器会在滑块轨迹上显示小刻度标记，指示建议选项的位置。对于 `color` 输入类型，用户会看到一组颜色建议的色块，如果他们偏好选择不同的颜色，可以切换到设备的默认颜色选择器。

`datalist` 元素与 `select` 类似，是一个选项列表，每个选项都放在一个 `option` 元素中。然后通过输入字段上的 `list` 属性将 `datalist` 与 `input` 关联。`list` 属性的值为要与输入关联的 `datalist` 的 `id` 属性。一个 `datalist` 可以关联到多个输入字段。

实际效果如下：

```html
<label for="favcolor">Favorite Color</label>
<input type="color" list="colors" id="favcolor" name="favcolor">
<datalist id="colors">
    <option value="#0000FF" label="blue">
    <option value="#008000" label="green">
    <option value="#ff0000" label="red">
    <option value="#663399" label="RebeccaPurple">
</datalist>
```

在这里，用户会看到四个颜色色块的选择，如果他们偏好不同的颜色，可以选择查看完整的颜色选择器。

## autofocus 属性

布尔型 autofocus 属性指定表单控件应在页面加载时立即获得焦点。在给定页面中，只有一个表单元素可以拥有 autofocus。为了更好的用户体验和无障碍考虑，最好不要使用此属性。

input 元素支持更多属性，其中一些是类型特定的。这些属性包括图像输入类型的 alt、src、height 和 width，以及数值输入类型（包括日期和 range）的 step、min 和 max。dirname 帮助告知服务器表单控件的方向性。formaction、formenctype、formmethod、formnovalidate 和 formtarget 提供覆盖表单属性的方法。inputmode 帮助指示浏览器在设备能够显示动态键盘时显示哪个键盘。minlength 和 maxlength 决定允许输入的长度。checked、name、size、type 和 value 应该对你已经很熟悉，不过 :checked 和 :default 伪类可能是新的。我们将在接下来的相关输入类型中介绍其中一些。

## 输入类型

你可能已经熟悉 input 元素的 type 属性。这个属性决定向用户展示哪种表单输入。如果省略了它——或者在新输入类型和旧浏览器不理解的情况下——它仍然有效；输入将默认为 type="text"。这正是即使你仍在支持旧浏览器，HTML5 表单今天仍可用的关键。如果你使用新输入类型，如 email 或 search，旧浏览器只会向用户展示一个标准文本字段。

我们的注册表单目前使用了你熟悉的十种输入类型中的四种：checkbox、text、password 和 submit。以下是 HTML5 之前可用的完整类型列表：

- button
- checkbox
- file
- hidden
- image
- password
- radio
- reset
- submit
- text

HTML5 规范又给了我们九种额外的输入类型，提供更多数据特定的 UI 元素和原生数据验证：

- search
- email
- url
- tel
- date
- time
- number
- range
- color

命名颜色 "rebeccapurple" #663399 是对 Eric Meyer 女儿的致敬，她于 2014 年去世。这是整个 Web 社区对 Eric Meyer 的支持标志。

HTML5.1 和 WHATWG HTML Living Standard 包含四种额外的日期输入类型，其中三种在现代浏览器中得到良好支持：

- datetime-local
- month
- week
- datetime（任何浏览器均不支持）

让我们详细了解这些新类型，并看看如何使用它们。

### Search

search 输入类型（type="search"）提供一个搜索字段——一种用于输入一个或多个搜索词的单行文本输入控件。规范说明：

> text 状态和 search 状态之间的区别主要在于样式：在将搜索字段与常规文本字段区分开的平台上，search 状态可能会导致与平台搜索字段一致的外观，而不是像常规文本字段。

许多浏览器以与浏览器或操作系统搜索框一致的方式设置搜索输入的样式。目前，Chrome、Safari、Opera 和 IE 已添加在字段中输入文本后提供 × 图标以通过单击鼠标清除输入的功能，如图 4.5 所示。日期/时间输入类型在 Chrome 和 Opera 中也可清除，IE11 现在包含 × 图标以清除大多数输入类型，包括 type text 类型的输入。

![](img/2b138c20966528ff3745bbe6412f8a7f_109_0.png)

图 4.5. search 输入类型的样式设计为类似操作系统的搜索字段

在 Apple 设备上，Chrome、Safari 和 Opera 中搜索字段默认带有圆角，与设备的搜索字段外观相匹配。在带有动态键盘的触摸设备上，“go”按钮显示为搜索图标或单词“search”，具体取决于设备。如果你包含非标准的 results 属性，Chrome 和 Opera 会在表单字段内显示放大镜/望远镜图标。

虽然你仍然可以为搜索字段使用 type="text"，但新的 search 类型是一个视觉提示，指示用户去哪里搜索网站，并提供用户习惯的界面。HTML5 Herald 没有搜索字段，但以下是使用它的示例：

```html
<form id="search" method="get">
<label for="s">Search</label>
<input type="search" id="s" name="s">
<input type="submit" value="Search">
</form>
```

由于 search 像所有新输入类型一样，在不支持的浏览器中显示为常规文本框，因此在适当的时候使用它没有理由不这么做。

### 电子邮件地址

email 类型（type="email"）不出所料地用于指定一个或多个电子邮件地址。它支持布尔型 multiple 属性，允许输入多个用逗号分隔（可选空格）的电子邮件地址。

让我们将表单更改为为注册者的电子邮件地址使用 type="email"：

```html
<label for="email">My email address is</label>
<input type="email" id="email" name="email">
```

如果你像我们在这里所做的那样将输入类型从 text 改为 email，你会注意到用户界面没有可见变化；输入仍然看起来像一个普通文本字段。然而，幕后存在差异。

如果你使用触摸设备，这一变化会变得明显。当你聚焦到电子邮件字段时，大多数触摸设备——例如运行 Chromium 的 iPad 或 Android 手机——都会显示针对电子邮件输入优化的键盘，包括 @ 符号、句点和空格按钮，但没有逗号，如图 4.6 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_110_0.png)

图 4.6. email 输入类型在 iOS 设备上提供自定义键盘

Firefox、Chrome、Opera 和 Internet Explorer 10 也为无效的电子邮件输入提供错误消息：如果你尝试提交包含无法识别为一个或多个电子邮件地址的内容的表单，浏览器会告诉你哪里出错了。默认错误消息如图 4.7 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_110_1.png)

图 4.7. Opera（左）和 Firefox（右）中格式不正确的电子邮件地址的错误消息

### 自定义验证消息

不喜欢浏览器提供的默认错误消息？使用 .setCustomValidity(errorMsg) 设置你自己的消息。setCustomValidity 只接受一个参数，即你想要提供的错误消息。如果你设置了自定义验证消息，一旦该值变为有效，你必须将验证消息设置为空字符串（一个 falsy 值）以启用表单提交：



```
function setErrorMessages(formControl) {
    var validityState_object = formControl.validity;
    if (validityState_object.valueMissing) {
        formControl.setCustomValidity('Please set an age
    (required)');
    } else if (validityState_object.rangeUnderflow) {
        formControl.setCustomValidity('You're too young');
    } else if (validityState_object.rangeOverflow) {
        formControl.setCustomValidity('You're too old');
    } else if (validityState_object.stepMismatch) {
        formControl.setCustomValidity('Counting half
    birthdays?');
    } else {
        // if valid, must set falsy value or will always error
        formControl.setCustomValidity('');
    }
}
```

遗憾的是，虽然你可以更改消息的内容，但目前你只能接受其外观，至少暂时如此。

## URLs

url 输入（type="url"）用于指定网址。与 email 类似，它会显示为普通文本字段。在许多触摸屏上，显示的屏幕键盘将针对网址输入进行优化，包含正斜杠（/）和 ".com" 快捷键。

让我们更新注册表单以使用 url 输入类型：

```
<label for="url">My website is located at:</label>
<input type="url" id="url" name="url">
```

## Validation of URLs

从 Internet Explorer 10 开始的所有现代浏览器都支持 url 输入类型，如果值不以协议开头，则将输入报告为无效。仅验证 URL 的一般协议格式，因此，例如，q://example.xyz 将被视为有效，尽管 q:// 不是真实协议，.xyz 也不是真实顶级域。如果你希望输入的值符合更具体的格式，请在标签（或占位符）中提供信息以告知用户，并使用 pattern 属性确保其正确，如前所述。

## Telephone Numbers

对于电话号码，请使用 tel 输入类型（type="tel"）。与 url 和 email 类型不同，tel 类型不强制执行特定语法或模式。字母和数字——实际上，除换行符或回车符之外的任何字符——都是有效的。这样做有充分理由：世界各国的有效电话号码长度和标点各不相同，因此不可能指定单一格式作为标准。例如，在美国，+1(415)555-1212 和 415.555.1212 同样易于理解，但公司也可能在电话号码中使用字母，例如 (800)CALL-NOW。

你可以通过包含正确语法的占位符，或在输入后附带示例注释来鼓励特定格式。此外，你可以使用 pattern 属性来规定格式。随 pattern 属性包含 title 以提供提示，并改进原生验证错误消息的用户体验。你还可以使用 setCustomValidity 方法来提供更具信息量的客户端验证。

使用 tel 输入类型时，动态触摸键盘通常会显示电话键盘，包括星号和井号键。你可以将 tel 用于不仅仅是电话号码。例如，它很可能是社会安全号码表单输入的最佳键盘。

## Numbers

number 类型（type="number"）提供用于输入数字的字段。通常，这是一个微调框，你可以在其中输入数字，或单击原生浏览器微调 UI 中的上/下箭头来选择数字。

让我们将数量字段更改为使用 number 输入类型：

```
<label for="quantity">I would like to receive <input type="number" min="1" name="quantity" id="quantity"> copies of <cite>The HTML5 Herald</cite></label>
```

图 4.8 显示了在 Opera 中的效果。

![](img/2b138c20966528ff3745bbe6412f8a7f_113_0.png)

图 4.8. Opera 中的 number 输入

在许多触摸屏设备上，聚焦到 number 输入类型时会弹出数字触摸键盘（而不是全键盘）。

number 输入具有 min、max 和 step 属性，用于指定允许的最小值、最大值和增量值。如果省略 step，则默认为 1。如果要允许浮点值，必须指定浮点 step，例如 0.1 或关键字 any 以允许任何值。请注意，某些浏览器会为受限数字最小化 number 表单字段的宽度。例如，min="0" max="10" step="1" 不需要像 step="any" 那么宽，后者允许用户输入圆周率的完整值。

## 谨慎使用 number

有时你可能会想使用 number，但实际上另一种输入类型更合适。例如，街道地址应该是数字，这看起来似乎合理。但仔细想想：你想一直点击微调框直到 341547 吗？更重要的是，许多街道号码包含非数字部分：例如 24% 或 36B，这两者都不适用于 number 输入类型。

此外，账户号码可能是字母和数字的混合，或包含连字符。如果你知道数字的模式，请使用 pattern 属性。请记住，如果范围很广或数字可能包含非数字字符且字段为必填项，则不要使用 number。如果字段是可选的，你可能仍然想使用 number，或者使用 tel 以便在触摸屏设备上默认提示数字或电话键盘。

## Ranges

range 输入类型（type="range"）显示滑块控件。与 number 类型一样，它允许 min、max 和 step 属性。根据规范，number 和 range 的区别在于，range 中数字的精确值并不重要。它非常适合需要不精确数字的输入；例如，客户满意度调查要求客户对所获得服务的各个方面进行评分。

让我们将注册表单更改为使用 range 输入类型。我们将创建一个字段，要求用户在 1 到 10 的范围内评价其 HTML5 知识水平：

```
<label for="rating">On a scale of 1 to 10, my knowledge of HTML5
is:</label>
<input name="rating" type="range" min="1" max="10" step="1">
```

图 4.9 显示了此输入类型在 Safari 中的外观。在此情况下，step 属性不是必需的，因为它默认为 1。step 的负值会通过使滑块在 Firefox 中无法移动来破坏 range。

![](img/2b138c20966528ff3745bbe6412f8a7f_114_0.png)

图 4.9. Safari 中的 range 输入类型

range 的默认值是滑块的中点——换句话说，介于最小值和最大值之间。包含带有关联 datalist 的 list 属性可在滑块路径上创建小缺口，以显示建议值的位置。

规范允许反向滑块（值从右到左），如果指定的最大值小于最小值；但是，目前没有浏览器支持此功能。此外，规范允许通过包含 multiple 属性来使用两个滑块。没有浏览器支持此功能。

range 从 Firefox 23、Android 4.2 和 Internet Explorer 10 开始在所有浏览器中受支持。range 输入类型上的 list 支持目前仅在 Chrome 20+、Opera 和 Internet Explorer 10+ 中可用。

## Colors

color 输入类型（type="color"）为用户提供颜色选择器——或者至少在某些浏览器中如此，包括 BlackBerry 10、Firefox 29+、桌面版 Safari 8+、Chrome、Opera 和 Android 4.4。iOS 8 的 WebKit 和 Internet Explorer 11 尚未支持 color 输入类型。颜色选择器返回小写十六进制 RGB 颜色值，例如 #ff3300，默认值为 #000000（黑色）。

如果要使用 color 输入，请提供占位符文本，指示需要十六进制 RGB 颜色格式，并使用 pattern 属性将输入限制为仅有效的十六进制颜色值。

我们在表单中不使用 color，但如果使用，它看起来会大致如下：

```html
<label for="clr">Color: </label>
<input id="clr" name="clr" type="color" placeholder="#ffffff"
pattern="#(?:[0-9A-Fa-f]{6})">
```

生成的颜色选择器如图 4.10 所示。单击“其他...”按钮会弹出完整的颜色轮，允许用户选择任何十六进制颜色值。如果你需要其他颜色，请使用带有关联 datalist 的 list 属性来定义你想要建议的每种颜色作为单独选项。目前仅在 Blink 浏览器中受支持。




最爱颜色：

![](img/2b138c20966528ff3745bbe6412f8a7f_116_0.png)

图 4.10. Chrome 的颜色选择器控件，用于颜色输入类型

## 日期和时间

有新的日期和时间输入类型，其中一些包含在 HTML5 规范中，还有其他一些仍列在 HTML Living Standard 和 HTML5.1 草案中，可能面临被移除的风险。日期和时间输入类型已进入 HTML5 W3C 建议标准，而 datetime、datetime-local、month 和 week 则面临被移除的风险。所有日期和时间输入均接受按照 ISO 8601 标准格式化的数据。7

以下是可用的日期和时间输入类型：

- date: 包含日期（年、月、日），但不包含时间；例如，2004-06-24。
- time: 表示一天中的时间，使用军用格式（24 小时制）；例如，22:00 而不是 10:00 p.m.
- month: 仅包含年份和月份；例如，2012-12。
- week: 包含年份和周数（1 到 52）；例如，2011-W01 或 2012-W52。
- datetime: 包含日期和时间，中间用 "T" 分隔，后面跟随 "Z" 表示 UTC（协调世界时），或用 + 或 - 字符指定时区；例如，"2011-03-17T10:45:5:00" 表示 2011 年 3 月 17 日上午 10:45，时区为 UTC 减五小时（东部标准时间）。此值已从规范中移除，随后又重新加入。目前尚无支持。
- datetime-local: 与 datetime 相同，但省略了时区；主要区别在于 datetime-local 在支持日期和时间的浏览器中受支持，而 datetime 不受支持。

在这些类型中，最常用的是 date。规范要求浏览器显示日期控件。在撰写本文时，iOS 的 WebKit、Chrome 20+ 和 Opera 为这些值中的大多数提供日历控件。Internet Explorer 11、桌面版 Safari 和 Firefox 37 仍然不提供。

让我们将订阅开始日期字段更改为使用 date 输入类型：

```html
<label for="startdate">Please start my subscription on:</label>
<input type="date" min="1904-03-17" max="1904-05-17"
id="startdate" name="startdate" required aria-required="true"
placeholder="1904-03-17">
```

现在，当我们在 Opera、Chrome 或 iOS WebKit 中查看表单时，将看到日历控件，如图 4.11 所示。遗憾的是，目前无法使用 CSS 对其进行样式设置。

![](img/2b138c20966528ff3745bbe6412f8a7f_118_0.png)

图 4.11. 日历控件

对于 month 和 week 类型，浏览器显示的 UI 与 date 输入类型相似，但仅允许用户选择完整的月份或周。在这些情况下，无法选择单个日期；相反，点击某一天会选择整个月或整周。虽然这些浏览器支持 `datetime-local`，但不支持 `datetime`。`datetime` 已弃用。`month`、`week` 和 `datetime-local` 同样面临风险，但尚未遭遇同样的命运。Chrome 在版本 26 中失去了对 `datetime` 的支持，Opera 在版本 15 中失去支持，Safari 在 iOS7 中也失去支持。与其使用即将被弃用的 `datetime`，不如将 `date` 和 `time` 作为两个独立的输入类型来使用。

我们建议在使用 `date` 输入类型时包含最小值和最大值。与 `number` 和 `range` 类似，这是通过 `min` 和 `max` 属性来完成的。

我们之前添加到开始日期字段的 `placeholder` 属性，在支持日期选择器界面的浏览器中变得多余，但将其保留下来以指导 IE、Safari 和 Firefox 的用户，直到它们实现日期和时间控件，这很有意义。在所有浏览器都支持新输入类型的 UI 之前，占位符是向用户提示这些字段中预期数据类型的好方法。请记住，在不支持的浏览器中，它们看起来就像普通的文本字段。

## 动态日期

在我们的示例中，我们将 min 和 max 值硬编码到 HTML 中。如果希望最小值为当前日期的第二天——这对于报纸订阅开始日期很有意义——那么就需要每天更新 HTML。最好的处理方式是在服务器端动态生成允许的最小和最大日期。一点 PHP 代码就能派上大用场：

```php
<?php
function daysFromNow($days){
    $added = ($days * 24 * 3600) + time();
    return date("Y-m-d", $added);
}
?>
```

在我们之前使用静态日期的标记中，现在使用上述函数动态创建它们：

```html
<li>
    <label for="startdate">Please start my subscription on:
    </label>
    <input type="date" min="<?php echo(daysFromNow(1)); ?>"
    max="<?php echo(daysFromNow(91)); ?>" id="startdate"
    name="startdate" required aria-required="true"
    placeholder="<?php echo(daysFromNow(1)); ?>">
</li>
```

这样一来，用户只能输入在表单上下文中合理的日期。

您还可以将 step 属性与这些输入类型一起使用。例如，在 date 上设置 step="7" 将限制用户每周只能选择一天：具体是星期几取决于 min（如果存在），否则为当前星期几。在 time 输入上，step 属性必须以秒表示，因此在 time 输入类型上添加 step="900" 会导致输入以 15 分钟为增量递增。

## HTML5 中的其他新表单控件

我们已经介绍了 input 元素 type 属性的新值，以及大多数表单元素上有效的一些属性。但 HTML5 Web 表单仍有更多内容可供我们探索！HTML5 表单规范中有五个新表单元素：datalist、output、keygen、progress 和 meter。我们在上面介绍了 datalist。在上一章中，我们向您介绍了 progress 和 meter，因为它们在表单之外也常常很有用。那么，让我们回顾一下，看看另外两个元素。

### progress 和 meter 元素

最著名的两个 HTML5 元素是 progress 和 meter 元素。

meter 元素提供一个度量器，用于显示范围内的一般值。您提供最小值（min）和最大值（max），以及介于这两个值之间的所需值。虽然许多人认为它是一个具有类似某些数值输入类型属性的表单控件，但它没有 name 属性，在表单提交时不会被提交。

meter 将最小值默认为 0 或 meter 的值，以较低者为准。最大值默认为 1 或 meter 的值，以较高者为准。当存在最小值、最大值和最佳值，且值可以像考试成绩、油箱液位或血压一样上下波动时，请使用 meter。使用这三个属性，支持 meter 的浏览器（包括 Android 4.4+，但不包括 iOS7 或 IE11）将显示绿色度量器。

meter 使我们能够通过 low、high 和 optimum 值来显示值是否在正确范围内。如果值介于 min 和 low 之间，meter 显示黄色。如果值介于 low 和 high 之间，meter 显示绿色。如果值介于 high 和 max 之间，则显示红色。目前 optimum 值没有明显效果。

meter 元素不应用于指示进度；相反，应使用进度条来指示任务完成的百分比。

Progress 属性包括 max 和 value，进度始终在 0% 到 100% 完成之间。浏览器计算 value 占 max 的百分比，并相应调整进度条的长度。它显示一个部分填充的从灰色到蓝色的进度条，在 0% 时完全为灰色，在 100% 时完全为蓝色。

如果未包含 value，则进度条为不确定状态。Chrome、Opera、Safari 和 Firefox 将不确定的进度显示为动画条，而 IE 将其设置为动画点。

与 meter 不同，progress 仅朝着 max 值的 100% 方向发展。其呈现默认为 inline-block，因此您可以为 progress 元素设置宽度和高度。高度不会改变样式化条的实际高度（与 meter 不同），但会在其下方添加空间。

### output 元素

output 元素的目的是接受并显示计算结果。当用户可以看到值但不能直接操作它，且该值可以从表单中输入的其他值推导出来时，应使用 output 元素。一个示例用例可能是购物车中计算运费和税费后的总成本。

output 元素的值包含在开始标签和结束标签之间。通常，在浏览器中使用 JavaScript 来更新此值是有意义的。output 元素有一个 for 属性，用于引用其值参与 output 元素值计算的表单字段的 ID。

output 元素的 name 和 value 会随表单一起提交。

### keygen 元素

keygen 元素是一个用于生成公钥-私钥对并提交该密钥对中公钥的控件。Opera、Chrome、Safari、Android 和 Firefox 均支持此元素，将其呈现为一个下拉菜单，其中包含生成密钥长度的选项；不过，它们提供的选项各不相同。iOS7 和 IE11 仍然不支持。

keygen 元素引入了两个新属性：challenge 属性指定随公钥一起提交的字符串，keytype 属性指定生成的密钥类型。在撰写本文时，唯一受支持的 keytype 值是 rsa，这是一种常用于公钥加密的算法。

### contenteditable 属性

虽然为特定目的使用最合适的表单元素始终是最佳做法，但有时现有的表单元素无法满足我们的需求；例如，没有表单控件能充当一个良好的内联所见即所得文本编辑器。




不过，有一个迂回的解决方案。HTML5 文档中的任何元素都可以通过 `contenteditable` 属性设为可编辑。`contenteditable` 属性（简单写作 `contenteditable` 或 `contenteditable="true"`）会使其所在的元素可编辑。你通常会在 div 上发现这个属性，但你甚至可以将设置为 `* { display: block; }` 的 style 元素设为可编辑，并即时更改 CSS。虽然任何不是原生表单控件的元素在表单提交时默认不会与其他表单数据一起发送到服务器，但你可以使用 JavaScript 在表单提交时或异步地将用户编辑的内容发送到服务器。

如果你曾经见过一个可编辑的个人资料，其中要点击的元素看起来根本不像表单控件，那么你很可能实际上是在编辑一个 `contenteditable` 元素。对 `contenteditable` 组件所做的任何编辑实际上都会更新 DOM。

只需向元素添加 `contenteditable`，该元素在所有浏览器中都将变为可编辑。此外，除非显式地对其应用 `contenteditable="false"`，否则其后代元素也将可编辑。虽然这确实会在客户端更新 DOM，但你仍需添加 JavaScript 来显式保存它。

## 对现有表单控件的更改

HTML5 对表单控件还有一些其他更改。

## form 元素

在本章中，我们一直在讨论适用于各种表单字段元素的属性；但是，也有一些专门适用于 form 元素本身的新属性。

首先，正如我们所见，HTML5 提供了多种方式来对表单字段进行原生验证；例如某些输入类型，如 `email` 和 `url`，以及 `required` 和 `pattern` 属性。不过，你可能希望出于样式或语义原因使用这些输入类型和属性，而不阻止表单提交。新的布尔型 `novalidate` 属性允许表单在不进行字段原生验证的情况下提交。

其次，表单不再需要定义 `action` 属性。你不再需要明确说明用于表单提交的 URL。如果省略，表单的行为将如同 `action` 设置为当前页面一样。你可以使用激活表单提交的按钮输入类型的 `formaction` 属性来写入或覆盖表单 `action` 属性中定义的 URL。

最后，我们之前介绍过的 `autocomplete` 属性也可以直接添加到 `form` 元素；在这种情况下，它将应用于该表单中的所有字段，除非这些字段使用其自身的 `autocomplete` 属性进行覆盖。

## optgroup 元素

在 HTML5 中，你可以将 `optgroup` 作为另一个 `optgroup` 的子元素，这对于多级选择菜单很有用。

## textarea 元素

在 HTML 4 中，我们需要通过为 `rows` 和 `cols` 属性指定值来指定 `textarea` 元素的大小。在 HTML5 中，这些属性不再是必需的；你应该使用 CSS 来定义 `textarea` 的宽度和高度。

HTML5 中的新属性是 `wrap`。该属性适用于 `textarea` 元素，可取值为 `soft`（默认值）或 `hard`。使用 `soft` 时，提交的文本中除了用户实际输入的换行符外不包含换行符；而 `hard` 会提交浏览器因字段大小引入的任何换行符。如果将 wrap 设置为 hard，则需要指定 `cols` 属性。

## 总结

不幸的是，我们无法涵盖所有内容——那本身就该是一本书。不过，这是一个相当深入的介绍。随着对 HTML5 输入元素和属性支持的增长，网站将需要越来越少的 JavaScript 来进行客户端验证和用户界面增强，而浏览器将处理大部分繁重工作。旧版用户代理在可预见的未来可能会继续存在，但没有理由避免向前发展并使用 HTML5 Web 表单，在需要的地方使用适当的 polyfill 和回退来填补空白。

在下一章中，我们将继续丰富 The HTML5 Herald，添加许多人认为是 HTML5 杀手级功能的内容：原生视频和音频。

# 第 5 章

## HTML5 视频和音频

任何一本关于 HTML5 的书如果不审视新的视频和音频元素，都不算完整。这些开创性的新元素已经在 Web 上得到应用，越来越多的开发者和内容创作者开始将它们纳入自己的项目，以取代 Flash 和 Silverlight 等技术。

对于 The HTML5 Herald，我们将在三列布局的第一列中放置一个视频元素。不过，在探索视频元素及其各种功能的细节之前，我们将简要了解一下当今 Web 上的视频状况。

本章大部分内容将集中在视频元素上，因为这是我们在示例项目中使用的元素。请注意，音频元素的行为几乎相同：我们将用于视频的几乎所有功能也适用于音频。在存在例外的地方，我们会尽力指出。

### 一点历史

直到 2000 年代末和 2010 年代初，Web 上的多媒体内容大多是通过与 Web 浏览器集成的第三方插件或应用程序放置在网页中的。此类软件的示例包括 QuickTime、RealPlayer 和 Silverlight。

当时，在网页中嵌入视频和音频最流行的方式无疑是通过 Adobe 的 Flash Player 插件。Flash Player 插件最初由 Macromedia 开发，现在由 Adobe 维护，这是由于 Adobe 在 2005 年收购了该公司。该插件自 90 年代中期就已可用，但直到 2000 年代后期才真正成为提供视频内容的流行方式。

在 HTML5 之前，没有标准的方式将视频嵌入网页。像 Adobe Flash Player 这样的插件完全由 Adobe 控制，不向社区开放。HTML5 中引入的 `video` 和 `audio` 元素解决了这个问题，使多媒体成为网页无缝的一部分，就像 `img` 元素一样。使用 HTML5，用户无需下载第三方软件即可查看您的内容，视频或音频播放器可以通过脚本轻松访问。

### 现状

不幸的是，HTML5 视频和音频在理论上听起来很美妙，但在实践中并不那么简单。在决定将 HTML5 的新多媒体元素添加到页面之前，需要考虑多个因素。

首先，你需要了解浏览器支持情况。HTML5 音频和视频在所有当前使用的浏览器中都受支持，除了 Internet Explorer 8 及更早版本。许多网站仍然会收到来自这些早期浏览器的流量，因此你需要考虑这一点。

好消息是，即使你需要支持那些旧版浏览器，今天仍然可以在页面上使用 HTML5 视频。稍后，我们将向你展示 `video` 元素是如何考虑向后兼容性进行设计的，以便不支持的浏览器用户仍然可以访问你的多媒体内容。

### 视频容器格式

Web 上的视频基于容器格式和编解码器。**容器**是一个包装器，存储构成所访问视频文件的所有必要数据，很像 ZIP 文件包装或包含文件。一些著名的视频容器示例包括 Flash Video (.flv)、MPEG-4 (.mp4 或 .m4v) 和 AVI (.avi)。

视频容器包含数据，包括视频轨道、带有帮助同步音频和视频的标记的音频轨道、语言信息以及描述内容的其他元数据。与 HTML5 相关的视频容器格式是 MPEG-4、Ogg 和 WebM。

### 视频编解码器

视频编解码器定义了一种用于编码和解码多媒体数据流的算法。编解码器可以为传输、存储或加密对数据流进行编码，也可以为播放或编辑对其进行解码。就 HTML5 视频而言，我们关注的是视频流的解码和播放。与 HTML5 视频相关的视频编解码器是 H.264、Theora 和 VP8。

### 音频编解码器

音频编解码器在理论上与视频编解码器的工作方式相同，只是它处理的是声音流而不是视频帧。与 HTML5 视频相关的音频编解码器是 AAC、Vorbis 和 MP3。

### 许可问题

新的视频元素本身在任何情况下都是免费使用的，但容器和编解码器并不总是那么简单。例如，虽然 Theora 和 VP8 (WebM) 编解码器不受专利限制，但 H.264 编解码器受专利限制，因此其许可由 MPEG-LA 集团提供。

目前，对于 H.264，如果你免费向用户提供视频，则无需支付版税；但是，详细的许可问题远远超出了本书的范围和意图，因此请注意，在将 HTML5 视频添加到页面之前，使用任何特定视频格式前可能需要进行一些研究。

### 标记

在处理完围绕容器、编解码器和许可问题的必要事项后，是时候检查视频元素及其相关属性的标记了。

在网页中包含 HTML5 视频的最简单方法如下：



```html
<video src="example.webm"></video>
```

如前几节所述，这只能在有限数量的浏览器中工作。不过，这是让 HTML5 视频在某种程度上运行所需的最少代码。在理想世界中，它应该像 img 元素一样在所有地方都能工作——但这还需要一段时间才能实现。

与 img 元素类似，video 元素也可以包含 width 和 height 属性：

```html
<video src="example.webm" width="375" height="280"></video>
```

尽管可以在标记中设置尺寸，但这不会影响视频的宽高比。例如，如果前一个示例中的视频实际为 375x240，而标记如所示，则视频将垂直居中于 HTML 中指定的 280 像素空间内。这可防止视频不必要地拉伸并出现失真。

width 和 height 属性仅接受整数，且其值始终以像素为单位。当然，这些值可以通过脚本或 CSS 进行覆盖。

## 启用原生控件

没有任何嵌入式视频能在不让用户播放、暂停、停止、在视频中跳转或调整音量的情况下算完整。HTML5 的 video 元素包含一个 controls 属性，正好可以实现这一点：

```html
<video src="example.webm" width="375" height="280" controls></video>
```

controls 是一个布尔属性，因此不需要值。在标记中包含它会告诉浏览器将控件显示并使用户可访问。

每个浏览器都负责内置视频控件的外观。图 5.1 至图 5.4 展示了这些控件在不同浏览器中的外观差异。

![](img/2b138c20966528ff3745bbe6412f8a7f_128_0.png)

图 5.1. Chrome 中的原生视频控件

![](img/2b138c20966528ff3745bbe6412f8a7f_129_0.png)

图 5.2 ... Firefox 中

![](img/2b138c20966528ff3745bbe6412f8a7f_129_1.png)

图 5.3 ... Internet Explorer 中

![](img/2b138c20966528ff3745bbe6412f8a7f_129_2.png)

图 5.4 ... 以及 Opera 中

### autoplay 属性

我们本希望不提及这个特定属性，因为大多数情况下使用它并不可取；然而，也有适合使用它的情况。布尔型 autoplay 属性正名符实：它告诉网页尽快立即播放视频。

通常，这是一种不良做法；我们都太清楚，如果网站在加载后立即开始播放视频或音频会有多么刺耳——尤其是当扬声器音量调高时。可用性最佳实践规定，网页上的声音和动作只有在用户请求时才应触发。但这并不意味着 autoplay 属性永远不应使用。

例如，如果相关页面仅包含一个视频——也就是说，用户点击链接进入页面的唯一目的是观看特定视频——那么视频自动播放可能是可以接受的，具体取决于视频的大小、周围内容、观看平台和受众。

使用此属性的方法如下：

```html
<video src="example.webm" width="375" height="280" controls autoplay></video>
```

> **移动浏览器会忽略 autoplay**
> 
> 许多（如果不是全部的话）移动浏览器都会忽略 `autoplay` 属性，因此视频将始终等待用户按下播放按钮后才开始。考虑到移动带宽通常有限且昂贵，这样做很明智。

### loop 属性

另一个在使用前应三思的可用属性是布尔型 loop 属性。同样，它不言自明：根据规范，此属性会告诉浏览器“在到达媒体资源末尾时，回到开头。”

因此，如果你创建了一个唯一目的是惹恼访问者的网页，它可能包含如下代码：

```html
<video src="example.webm" width="375" height="280" controls autoplay loop></video>
```

自动播放和无限循环！我们只需移除原生控件，就能集三种最佳实践反面教材于一身。

当然，与 autoplay 类似，`loop` 在某些情况下也很有用：例如，基于浏览器的游戏，在页面打开时应连续播放环境音效和音乐。

### preload 属性

与之前讨论的两个属性不同，`preload` 在许多情况下确实很实用。`preload` 属性接受以下三个值之一：

- **自动**: 表示视频及其关联元数据将在视频播放前开始加载。这样，当用户请求时，浏览器可以更快地开始播放视频。

- **无**: 表示在用户按下播放按钮之前，视频不应在后台加载。

- **元数据**: 与 none 类似，但视频关联的任何元数据（例如其尺寸、时长等）可以预加载，尽管视频本身不会。

当省略 preload 属性时，规范未定义默认值；每个浏览器决定上述三个值中哪一个应为默认状态。这很合理，因为它允许网络良好的桌面浏览器自动预加载视频和/或元数据，而不会产生实际的不良影响；同时，它允许移动浏览器默认使用 metadata 或 none，因为许多移动用户带宽受限，更倾向于自行选择是否下载视频。

### poster 属性

当你尝试在 Web 上观看视频时，通常会显示视频的单帧以提供内容预览。poster 属性使选择此类预览变得容易。该属性类似于 src，将通过 URL 指向服务器上的图像文件。

定义 poster 属性后，我们的 video 元素将如下所示：

```html
<video src="example.webm" width="375" height="280" controls poster="teaser.jpg"></video>
```

如果省略 poster 属性，默认的“海报”将是视频的第一帧，它会在加载后立即显示。

### muted 属性

muted 属性是一个布尔值，用于控制 video 元素音频轨道的默认状态。

添加此属性会导致视频的音频轨道默认静音，可能会覆盖用户的任何偏好设置。这仅控制元素的默认状态——用户与控件或 JavaScript 交互可以更改此状态。

将其添加到我们的 video 元素中：

```html
<video src="example.webm" width="375" height="280" poster="teaser.jpg" muted></video>
```

在 HTML5 规范的早期版本中，有一个名为 audio 的属性，其值为 muted。新的 muted 属性取代了 audio 属性，该属性现已废弃。

## 添加对多种视频格式的支持

如前所述，目前没有办法使用单一容器格式来提供视频，尽管这确实是 video 元素背后的理念，也是我们希望在不久的将来实现的目标。要包含多种视频格式，video 元素允许定义 source 元素，以便每个浏览器都可以使用其选择的格式显示视频。这些元素的作用与 video 元素上的 src 属性相同，因此如果你提供 source 元素，就无需为 video 元素指定 src。

要实现全面的浏览器支持，我们将声明 source 元素如下：

```html
<source src="example.mp4" type="video/mp4">
<source src="example.webm" type="video/webm">
<source src="example.ogv" type="video/ogg">
```

source 元素（说来也怪）接受一个 src 属性，用于指定视频文件的位置。它还接受一个 type 属性，用于指定所请求资源的容器格式。后者属性使浏览器能够确定是否可以播放相关文件，从而防止其不必要地下载不支持的格式。

type 属性还允许指定 codec 参数，用于定义所请求文件的视频和音频编解码器。指定编解码器后，我们的 source 元素将如下所示：



```
<source src="example.mp4" type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"' >
<source src="example.webm" type='video/webm; codecs="vp8, vorbis"' >
<source src="example.ogv" type='video/ogg; codecs="theora, vorbis"' >
```

你会注意到，type 属性的语法已略作修改，以适应容器和编解码器值。围绕值的双引号已改为单引号，并专门为编解码器包含了一组嵌套双引号。

乍一看这可能有点令人困惑，但在大多数情况下，一旦你有了一套视频编码方法（我们将在本章后面讨论），你只需复制粘贴这些值即可。重要的是，为指定文件定义正确的值，以确保浏览器能够确定它可以播放哪个（如果有）文件。

> **你需要哪些格式？**
>
> 取决于你网站的目标受众，你可能不需要三个 source 元素来实现完整的浏览器支持。对视频和音频编解码器及容器的支持非常出色，你可能只需要一两种组合。为了帮助你决定使用哪些格式，请务必查看 Can I use 上的最新浏览器支持信息。¹

## 源顺序

三个 source 元素作为 video 元素的子元素放置，用于呈现 HTML 的浏览器将选择其识别的任意容器/编解码器格式——仅下载所需的资源并忽略其他资源。在声明了三种文件格式后，我们的代码现在将如下所示：

```
<video width="375" height="280" poster="teaser.jpg" audio="muted">
<source src="example.mp4" type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"' >
<source src="example.webm" type='video/webm; codecs="vp8, vorbis"' >
<source src="example.ogv" type="video/ogg; codecs="theora, vorbis" >
</video>
```

你会注意到，我们的代码现在没有 video 元素上的 src 属性。如前所述，包含它不仅是多余的，还会覆盖 source 元素中定义的任何视频文件，因此在这种情况下有必要将其省略。

## 不支持 HTML5 视频的浏览器怎么办？

我们在 video 元素中包含的三个 source 元素将覆盖所有现代浏览器，但我们尚未确保我们的视频能在旧浏览器上播放。如前所述，你可能仍有相当比例的用户使用不原生支持 HTML5 视频的浏览器。其中大多数用户使用的是第 9 版之前的某个版本的 Internet Explorer。

遵循优雅降级的原则，video 元素的设计允许旧浏览器通过其他方式访问视频。任何无法识别 video 元素的浏览器都会简单地忽略它及其 source 子元素。但是，如果 video 元素包含浏览器识别为有效 HTML 的内容，它将改为读取并显示该内容。

我们可以为那些不支持的浏览器提供什么样的内容？根据 Adobe 的说法，超过十亿台桌面用户的系统上安装了 Flash Player 插件。而且这些 Flash 插件实例中的大多数是第 9 版或更高版本，支持 MPEG-4 视频容器格式。考虑到这一点，为了允许 Internet Explorer 8 及更早版本（以及其他不支持 HTML5 视频的旧浏览器）播放我们的视频，我们可以声明一个嵌入式 Flash 视频作为回退。以下是 The HTML5 Herald 上包含 Flash 回退代码的视频完整代码：

```
<video width="375" height="280" poster="teaser.jpg" audio="muted">
<source src="example.mp4" type="video/mp4; codecs="avc1.42E01E, mp4a.40.2">
<source src="example.webm" type="video/webm; codecs="vp8, vorbis" >
<source src="example.ogv" type='video/ogg; codecs="theora, vorbis"'>
<!-- fallback to Flash: -->
<object width="375" height="280" type="application/x-shockwave-flash" data="mediaplayer-5.5/player.swf">
<param name="movie" value="mediaplayer-5.5/player.swf">
<param name="allowFullScreen" value="true">
<param name="wmode" value="transparent">
<param name="flashvars" value="controlbar=over&amp;image=images/teaser.jpg&amp;file=example.mp4">
<!-- fallback image -->
<img src="teaser.jpg" width="375" height="280" alt="" title="No video playback capabilities">
</object>
</video>
```

我们将跳过详细介绍此新添加代码的工作原理（毕竟这不是一本 Flash 书！），但关于此标记添加，有几点需要注意：

- object 元素上的 width 和 height 属性应与 video 元素上的相同。
- 要播放文件，我们使用的是 LongTail Video 的开源 JW Player，它可免费用于非商业用途，但你可以使用任何你偏好的视频播放器。
- Flash 视频代码有其自身的回退——如果 Flash 视频代码无法工作，则显示一个图像文件。
- 第四个 param 元素定义要使用的文件（example.mp4）。如前所述，大多数 Flash 播放器实例现在支持使用 MPEG-4 容器格式进行视频播放，因此无需编码另一种视频格式。
- 规范指示支持 HTML5 视频的 HTML5 浏览器忽略 video 元素内部非 source 标签的任何内容，因此回退在所有浏览器中都是安全的。

除了 Flash 回退内容外，你还可以提供一个可选的下载视频链接，允许用户访问视频的本地副本并随时观看。这将确保没有人无法观看视频。

这里要提到的最后一点是，与额外的 source 元素的情况一样，你的网站可能没有来自不支持 HTML5 视频的浏览器的访问者，或者你可能不关心使用旧浏览器的那小部分用户。在这两种情况下，你都可以轻松省略 Flash 回退内容，从而简化代码。

## 设置 MIME 类型

如果你发现严格按照我们的说明操作，但 HTML5 视频仍无法从服务器播放，问题可能与发送的 content-type 信息有关。

**内容类型（Content-type）**，也称为 **MIME 类型**，告诉浏览器它正在查看什么类型的内容。这是一个文本文件吗？如果是，是什么类型？HTML？JavaScript？这是一个视频文件吗？content-type 为浏览器回答这些问题。每次浏览器请求页面时，服务器在发送任何文件之前都会向浏览器发送“标头”。这些标头告诉浏览器如何解释随后的文件。Content-type 是服务器发送给浏览器的标头示例之一。

你通过 source 元素包含的每个视频文件的 MIME 类型与 type 属性的值相同（不包括任何编解码器信息）。就 HTML5 视频而言，我们关心三种 MIME 类型。为了确保你的服务器能够播放所有三种类型的视频文件，请将以下代码行放在你的 .htaccess 文件中（如果你使用的不是 Apache 服务器，则使用等效文件）：

```
AddType video/ogg .ogv
AddType video/mp4 .mp4
AddType video/webm .webm
```

如果这无法解决你的问题，你可能需要与你的主机或服务器管理员交谈，以了解你的服务器是否使用了正确的 MIME 类型。要了解有关配置其他类型 Web 服务器的更多信息，请阅读 Mozilla Developer Network 的优秀文章“正确配置服务器 MIME 类型”。⁴

## 关于 .htaccess 的更多信息

.htaccess 文件提供了一种在使用 Apache Web 服务器时按目录进行配置更改的方法。.htaccess 文件中的指令适用于其所在的目录及所有子目录。有关 .htaccess 文件的更多信息，请参阅 Apache 文档。⁵

## 为 Web 使用编码视频文件

我们为 The HTML5 Herald 提供的代码几乎是万无一失的，将使几乎所有看到页面的人都能观看视频。因为我们需要将视频编码为至少两种格式（如果需要，可能是三种），我们需要一种简单的方法将原始视频文件编码为这些 HTML5 就绪格式。幸运的是，有一些在线资源和桌面应用程序允许你做到这一点。

Miro Video Converter⁶ 是一款界面超级简单的免费软件，可以将你的视频编码为 HTML5 视频所需的所有格式。它适用于 Mac 和 Windows。

只需将文件拖到窗口中，或以常规方式浏览文件。下拉框提供以多种格式编码视频的选项，包括各种平台和设备特定的预设（Apple iPad、Android 等）。

有许多其他选择可用于编码 HTML5 视频，但 Miro 应该足以帮助你创建嵌入视频所需的两个（或三个）文件，99% 的用户都可以观看。





## 创建自定义视频控件

与使用第三方技术嵌入视频的常规方法相比，使用 HTML5 视频还有另一大好处。如前本章所述，使用 HTML5 视频时，`video` 元素成为网页的真实组成部分，而不仅仅是一个无法访问的插件。它与 `img` 元素或任何其他原生 HTML 元素一样，都是网页的一部分。这意味着我们可以使用 JavaScript 来定位 `video` 元素及其各个部分——甚至可以使用 CSS 为 `video` 元素设置样式。

如我们所见，每个支持 HTML5 视频的浏览器都会嵌入一组原生控件，以帮助用户访问视频内容。这些控件在每个浏览器中的外观不同，这可能会让关注网站品牌的人感到困扰。没关系：通过使用 `video` 元素提供的 JavaScript API，我们可以创建自己的自定义控件，并将它们与视频的行为关联起来。

自定义控件可以使用您想要的任何元素来创建——图片、纯 HTML 和 CSS，甚至是使用 Canvas API 绘制的元素——选择权在您。要利用此 API，请创建自己的自定义控件，将它们插入页面，然后使用 JavaScript 将那些原本静态的图形元素转换为动态、功能齐全的视频控件。

### 初学者的标记和样式

对于我们的示例网站，我们将构建一组简单的视频控件来演示新 HTML5 视频 API 的强大功能。首先，图 5.5 显示了我们将用来操作视频的一组控件的屏幕截图。

![](img/2b138c20966528ff3745bbe6412f8a7f_138_0.png)

图 5.5. 我们将构建的一组视频控件

这两个按钮都有替代状态：图 5.6 显示了当视频正在播放且声音已静音时控件的外观。

![](img/2b138c20966528ff3745bbe6412f8a7f_138_1.png)

图 5.6. 声音静音且视频正在播放时的我们的控件

我们的控件有三个组件：

- 播放/暂停按钮
- 从零开始正向计时的计时器
- 静音/取消静音按钮

在大多数情况下，您的自定义视频控件应具备各种浏览器原生提供的默认控件的所有功能。如果您的一组控件引入的功能更少或更差，您可能会让用户感到沮丧。

出于介绍 API 的目的，而不是试图模仿浏览器原生所做的事情，我们希望逐步介绍视频 API 的重要部分。这将使您在建立工作基础的同时初步接触。

我们将为视频创建一组简单但可用的控件。我们的一组控件中缺少的主要功能是搜索栏，它允许用户“拖动”视频以找到特定部分，因此除了刷新页面或等待视频结束之外，将无法返回视频的开头。除此之外，控件将足够正常工作——它们将允许用户播放、暂停、静音或取消静音视频。

这里是我们将用来表示视频控件不同部分的 HTML：

```html
<div id="controls" class="hidden">
    <a id="playPause">Play/Pause</a>
    <span id="timer">00:00</span>
    <a id="muteUnmute">Mute/Unmute</a>
</div>
```

我们将跳过对 CSS 的详细介绍，但以下是我们所做工作的摘要（如果您想查看它是如何组合在一起的，可以查看代码存档中的演示页面源代码）：

- 播放/暂停和静音/取消静音按钮中的文本使用 text-indent 属性从视图中移除。
- 使用单个 CSS 精灵图像作为背景图像来表示不同的按钮状态（播放、暂停、静音、取消静音）。
- 使用 CSS 类来表示不同的状态；这些类将使用 JavaScript 添加和删除。
- “controls” 包装器元素被绝对定位并放置在视频底部之上。
- 我们已将控件的默认不透明度设置为 50%，但在鼠标悬停时不透明度会增加到 100%。
- 默认情况下，控件包装器元素使用“hidden”类设置为 display: none，我们将使用 JavaScript 将其移除。

如果您正在跟随示例进行构建，请随意按照您喜欢的方式设置这三个元素的样式。您甚至可能想要使用图标字体或 SVG 图形来创建界面。无论您选择什么，控件的外观在这里确实是次要的，所以请随意调整，直到您拥有一个满意的外观。

## 介绍媒体元素 API

让我们一起了解创建自定义控件所需的步骤，在此过程中我们将向您介绍视频 API 的相关方面。之后，我们将总结 API 中我们不会在控件中使用的一些其他功能，以便您全面了解 API 包含的内容。

为了使用我们的新自定义控件，我们将首先通过将它们放入 JavaScript 变量来缓存它们。以下是我们代码的前几行：

```
var videoEl = document.getElementsByTagName('video')[0],
playPauseBtn = document.getElementById('playPause'),
vidControls = document.getElementById('controls'),
muteBtn = document.getElementById('muteUnmute'),
timeHolder = document.getElementById('timer');
```

当然，将我们的选择缓存在变量中是可选的，但使用缓存对象（为了可维护性和性能）始终是最佳实践，而不是不必要地重复相同的代码来定位页面上的各种元素。我们使用逗号分隔变量定义，这意味着我们使用单个 var 语句。

第一行定位的是视频元素本身。在使用 API 时，我们将大量使用这个 `videoEl` 变量——因为大多数 API 方法都需要从媒体元素调用。如果您注意到了构成我们控件的 HTML，接下来的四行代码应该对您很熟悉。这些是我们将根据用户交互进行操作的页面上的四个元素。

我们的第一项任务是确保视频的原生控件被隐藏。我们可以通过简单地从 HTML 中删除 `controls` 属性来轻松做到这一点。但是，由于我们的自定义控件依赖于 JavaScript，禁用 JavaScript 的访问者将被剥夺控制视频的任何方式。因此，为了遵循渐进增强原则，我们将使用 JavaScript 删除 `controls` 属性：

```
videoEl.removeAttribute('controls');
```

下一步是让我们自己的自定义控件可见。如前所述，我们已使用 CSS 默认隐藏控件。通过使用 JavaScript 启用自定义控件的可见性，我们确保用户永远不会看到两组控件。

我们的下一段代码将如下所示：

```
videoEl.addEventListener('canplaythrough', function () {
    vidControls.classList.remove('hidden');
}, false);
```

这是我们第一次使用 HTML5 视频 API 的功能。首先，请注意 `addEventListener` 方法。这个方法正是说到做到：它监听目标元素上发生的指定事件。

> **addEventListener 不是跨浏览器的**
> 
> 如果您熟悉跨浏览器 JavaScript 技术，您可能知道 `addEventListener` 方法不是跨浏览器的。在这种情况下，这不构成问题。当前使用中唯一不支持 `addEventListener` 的浏览器是 Internet Explorer 9 之前的版本——而这些浏览器根本不支持 HTML5 视频。我们需要做的就是使用 Modernizr（或一些等效的 JavaScript）来检测 HTML5 视频 API 的支持情况，然后仅为支持的浏览器运行代码——所有支持的浏览器都支持 `addEventListener`。

在这种情况下，我们定位的是视频元素本身。我们注册监听的事件是来自视频 API 的 canplaythrough 事件。根据规范中对此事件的定义：

用户代理估计，如果现在开始播放，媒体资源可以以当前播放速率一直渲染到结束，而无需停止进行进一步缓冲。

还有其他事件可用于检查视频是否准备就绪，每个事件都有其特定用途。我们将在本章后面提到其中一些其他事件。这个特定的事件确保连续播放，因此非常适合我们，因为我们希望避免播放不流畅。

## 播放和暂停视频

当 canplaythrough 事件触发时，会执行一个回调函数。在该函数中，我们放置了一行代码，用于从控件包装器中删除 hidden 类，因此现在我们的控件可见。现在我们想要为控件添加一些功能。让我们将点击事件处理程序绑定到播放/暂停按钮：

```
playPauseBtn.addEventListener('click', function () {
    if (videoEl.paused) {
        videoEl.play();
    } else {
        videoEl.pause();
    }
}, false);
```

单击按钮时，我们运行一个 if/else 块，该块使用视频 API 的三个其他功能。以下是对这三个功能的描述：

- 正在访问 paused 属性，以查看视频当前是否处于“暂停”状态。这不一定意味着视频已被用户暂停；它可能表示视频在播放前的开始状态。如果视频当前未播放，此属性将返回 true。





- 既然我们现在已经确定播放/暂停按钮已被点击，且视频当前未在播放，我们可以安全地在视频元素上调用 play() 方法。这将从视频上次暂停的位置开始播放。

- 最后，如果 paused 属性不返回 true，则我们代码的 else 部分将执行，这将触发视频元素上的 pause() 方法，从而暂停视频。

你可能已经注意到，我们的自定义控件没有“停止”按钮（通常由一个方形图标表示），该按钮不仅会停止播放，还会将视频送回开头。如果你觉得有必要，可以添加这样的按钮，但许多视频播放器不使用它，因为可以使用进度条将视频移至开头。唯一的问题是，视频 API 没有“停止”方法；为了应对这一问题，你可以通过暂停视频然后将播放位置送回开头来模拟传统的“停止”行为（稍后将详细介绍）。

你会注意到，我们的 if/else 结构中缺少了一些东西。此前，我们向你展示了几张显示控件两种状态的截图。我们将使用 JavaScript 更改精灵图像的背景位置，并将按钮从视觉上表示“播放我”更改为“暂停我”。

具体做法如下：

```
videoEl.addEventListener('play', function () {
  playPauseBtn.classList.add('playing');
}, false);

videoEl.addEventListener('pause', function () {
  playPauseBtn.classList.remove('playing');
}, false);
```

这里有 addEventListener 方法的另外两个用法（如果你打算使用视频和音频 API，就需要习惯这种方法）。第一个代码块监听 play 事件，因此如果我们编写的点击处理程序触发了 play() 方法（或其他原因导致视频播放，例如页面上的其他代码），则监听器将检测到 play 事件并执行回调函数。第二个代码块监听 pause 事件（不要与 paused 属性混淆）。

如果元素已播放，第一个代码块将向我们的播放/暂停按钮添加 `playing` 类。该类将更改播放/暂停按钮上精灵的背景位置，使“暂停我”图标出现。同样，第二个代码块将移除 `playing` 类，使按钮状态恢复为默认状态（“播放我”状态）。

你可能在想，“为什么不直接在处理按钮点击的代码中添加或移除 `playing` 类呢？”虽然这在按钮被点击（或通过键盘访问）时工作正常，但我们还需要考虑另一种行为，如图 5.7 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_144_0.png)

图 5.7. 部分视频控件可通过上下文菜单访问

当你调出视频的上下文菜单（通过右键单击视频访问）时，此菜单将出现。如你所见，单击 `video` 元素上的控件并不是播放/暂停或静音/取消静音视频的唯一方式。

为了确保无论如何访问 `video` 元素的功能，按钮状态都会发生变化，我们改为监听 `play` 和 `pause` 事件（稍后你将看到，还有与声音相关的事件）来更改按钮的状态。

> **另存为视频...**
> 
> 你可能会担心，`video` 元素的上下文菜单中有一个“另存为视频...”选项。网上一直在讨论保存 HTML5 视频有多容易，这可能会影响受版权保护视频的分发方式。一些内容制作者可能仅出于这个原因就想避免使用 HTML5 视频。

无论你选择做什么，都要认识到与 Web 视频相关的现实情况。大多数有意复制和分发受版权保护视频的用户都会找到方法来实现，无论采取何种保护措施。有许多 Web 应用程序和软件工具可以轻松提取甚至基于 Flash 的视频。你还应该意识到，即使你禁用了视频元素上的上下文菜单，用户仍然可以查看页面源代码并找到视频文件的位置。

一些网站（例如 YouTube）在使用 HTML5 视频时已实施功能来应对这一问题。YouTube 有一个页面，如果你的浏览器默认不使用 HTML5 视频，可以允许你加入 HTML5 视频。加入后，当你观看视频并打开视频元素的上下文菜单时，会出现一个没有“另存为视频...”选项的自定义上下文菜单。YouTube 还会动态将视频元素添加到页面中，并将元素深度嵌套，带有一个难以辨认的 src 属性。因此，你确实有选择，并且可以使用户更难（但并非不可能）提取你的受版权保护视频。但要认识到，改变用户预期存在缺点，此外，为了可能几乎没有或根本没有收益而使脚本和标记变得复杂，还会带来性能和可维护性问题。

## 静音和取消静音视频的音频轨道

我们想要添加到脚本中的下一个功能是静音/取消静音按钮。这段代码几乎与播放/暂停按钮使用的代码相同，只不过这次我们将点击事件绑定到了静音/取消静音按钮，并使用了类似的 if/else 结构：

```
muteBtn.addEventListener('click', function () {
 if (videoEl.muted) {
 videoEl.muted = false;
 } else {
 videoEl.muted = true;
 },
 false);
```

这段代码引入了 API 的一个新部分：muted 属性。点击静音按钮后，我们检查 muted 属性的状态。如果为 true（表示声音已静音），我们将其设置为 false（取消静音声音）；如果为 false，我们将其状态设置为 true。

同样，我们在这里避免了任何按钮状态处理，原因与前面讨论播放/暂停按钮时提到的相同；上下文菜单允许静音和取消静音，因此我们希望根据视频实际静音或取消静音的情况来更改静音按钮的状态，而不是根据按钮的点击情况。

与播放/暂停按钮不同，我们无法监听“静音”和“取消静音”事件。相反，API 提供了 volumechange 事件：

```
videoEl.addEventListener('volumechange', function () {
  if (videoEl.muted) {
    muteBtn.classList.add('muted');
  } else {
    muteBtn.classList.remove('muted');
  }
}, false);
```

同样，我们使用事件监听器在每次发生指定事件（在此例中为音量变化）时运行一些代码。你可能已经从名称推断出来，volumechange 事件不仅限于检测静音和取消静音；它可以检测任何音量变化。

一旦检测到音量变化，我们就会检查视频元素 muted 属性的状态，并相应地更改静音/取消静音按钮上的类。

## 视频播放结束时的响应

到目前为止我们编写的代码将允许用户播放和暂停视频，以及静音和取消静音声音。所有这些都是使用我们的自定义控件完成的。

此时，如果你让视频播放到结束，它将停在最后一帧。与其让它停在最后一帧，不如我们认为最好将视频送回第一帧，准备再次播放。这为我们介绍 API 的两个新功能提供了机会：

```
videoEl.addEventListener('ended', function () {
  videoEl.currentTime = 0;
}, false);
```

这段代码监听 ended 事件，该事件告诉我们视频已到达结束并停止。一旦检测到此事件，我们就将视频的 currentTime 属性设置为零。该属性表示当前播放位置，以秒为单位（带小数部分）。

这使我们进入代码的下一步。

## 随视频播放更新时间

最后一步：我们希望计时器在视频播放时更新当前播放时间。我们已经介绍了 currentTime 属性，可以使用它来更新 #TimeHolder 元素（即 ID 为“timer”的缓存元素）的内容。具体做法如下：

```
videoEl.addEventListener('timeupdate', function () {
 timeHolder.innerHTML = secondsToTime(videoEl.currentTime);
}, false);
```

在此例中，我们监听 timeupdate 事件。timeupdate 事件在每次视频时间变化时触发，这意味着即使是一小部分秒的变化也会触发此事件。

仅凭这一点就足以创建一个简陋的计时器。不幸的是，这既无用又难看，因为你会看到时间每毫秒都在变化，并显示许多小数位，如图 5.8 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_147_0.png)

图 5.8. 在 HTML 中直接使用 currentTime 属性并非理想之选

此外，在这种状态下，计时器只会显示秒，而不是小时或分钟——根据视频长度，秒数可能达到几百或几千。这显然不切实际。

为了将秒格式化为更用户友好的时间，我们编写了一个名为 secondsToTime() 的函数，并从我们的 timeupdate 处理程序中调用它。在此例中，我们希望避免显示毫秒，因此我们的函数将计时器四舍五入到最近的秒。以下是我们函数的开头：



```javascript
var h = Math.floor(s / (60 * 60)),
  dm = s % (60 * 60),
  m = Math.floor(dm / 60),
  ds = dm % 60,
  secs = Math.ceil(ds);
```

在这五行代码之后，最终变量 secs 将保存一个四舍五入的秒数，该秒数是根据传入函数的秒数计算得出的。

接下来，我们需要确保个位数的秒或分钟带有前导零；也就是说，使用 "05" 而不是仅仅 "5"。下一个代码块将处理此问题：

```javascript
if (secs === 60) {
  secs = 0;
  m = m + 1;
}

if (secs < 10) {
  secs = '0' + secs;
}

if (m === 60) {
  m = 0;
  h = h + 1;
}

if (m < 10) {
  m = '0' + m;
}
```

最后，我们返回一个表示视频当前时间的字符串，采用正确的格式：

```javascript
if (h === 0) {
  fulltime = m + ':' + secs;
} else {
  fulltime = h + ':' + m + ':' + secs;
}
return fulltime;
```

包含 if/else 结构是为了检查视频是否长达一小时或更长；如果是，我们将使用两个冒号来格式化时间。否则，格式化后的时间将使用一个冒号来分隔分钟和秒，这在大多数情况下都会发生。

请记住我们在哪里运行此函数：我们已将其包含在 timeupdate 事件处理程序中。该函数返回的结果将成为 timeHolder 元素的内容：

```javascript
timeHolder.innerHTML = secondsToTime(videoEl.currentTime);
```

由于 timeupdate 事件会在每秒的每个小部分变化时触发，timeHolder 元素的内容会快速变化。但是，由于我们将值四舍五入到最近的秒，可见的变化将限制为每秒一次时间更新，尽管从技术上讲，计时器元素的内容变化得更快。

就这样，我们的自定义控件就完成了！按钮按预期工作，计时器运行流畅。如前所述，这距离一套功能齐全的控件还有一点差距，但你至少应该掌握使用 JavaScript 与 HTML5 视频交互的基础知识，所以不妨动手试试，看看还能添加什么。

## 媒体元素 API 的更多功能

媒体元素 API 远比我们在此介绍的要多。以下是一些在构建自定义控件或使用视频和音频元素时可能想要使用的事件和属性摘要。

需要记住的一点是，这些 API 方法和属性可以在 JavaScript 的任何地方使用——它们不需要链接到自定义控件。如果你希望在鼠标悬停时播放视频，或使用音频元素播放与 Web 应用程序或游戏相关的各种声音，你只需调用相应的方法即可。

### API 事件

我们已经见过 canplaythrough、play、pause、volumechange、ended 和 timeupdate 事件。以下是使用 HTML5 视频和音频时可用的一些其他事件：

- canplay: 这与 canplaythrough 类似，但会在视频可播放时立即触发，即使只有几帧（这与 canplaythrough 形成对比，后者只有在浏览器认为可以无需重新缓冲即播放完整个视频时才会触发）
- error: 发生错误时会发送此事件；还有一个 error 属性
- loadeddata: 媒体的第一帧已加载
- loadedmetadata: 当媒体的元数据加载完成时会发送此事件；元数据将包括尺寸、时长以及任何文本轨道（用于字幕）
- playing: 这表示媒体已开始播放；playing 与 play 的区别在于，如果视频循环并重新开始播放，则不会发送 play，但会发送 playing
- seeking: 当搜寻操作开始时会发送此事件；当用户开始移动搜寻栏以选择视频或音频的新部分时可能会发生
- seeked: 当搜寻操作完成时会触发此事件

### API 属性

除了我们已经见过的属性之外，以下是一些可用的有用属性：

- playbackRate: 默认播放速率为 1，可以更改以加快或减慢播放；如果你正在创建快进或倒带按钮，或者慢动作或慢速倒带按钮，这自然很有用
- src: 顾名思义，此属性返回指向正在播放的视频的 URL，但仅在使用 video 元素的 src 属性时才有效
- currentSrc: 这将返回指向正在播放的视频文件的 URL 的值，无论它来自 video 元素的 src 属性还是 source 元素之一
- readyState: 此属性返回 0 到 4 之间的数值，每个状态代表媒体元素的就绪级别；例如，值为 1 表示媒体元数据可用，而值为 4 几乎与触发 canplaythrough 事件的条件相同，意味着视频已准备好播放且不会因缓冲或加载而中断
- duration: 这返回视频的长度（以秒为单位）
- buffered: 这表示已缓冲且可供浏览器播放的视频时间范围
- videoWidth, videoHeight: 这些属性返回视频的固有尺寸——即视频编码时的实际宽度和高度，而不是 HTML 或 CSS 中声明的值；如果你想要 HTML 或 CSS 定义的值，可以通过 customWidth 和 height 属性访问

你还可以访问可以直接在 HTML 中声明的属性，例如 preload、controls、autoplay、loop 和 poster。

### 音频呢？

我们在 HTML5 视频及其 API 方面讨论的大部分内容也适用于音频元素，明显的例外是与视觉相关的内容。

与视频元素类似，preload、autoplay、loop 和 controls 属性可以（或不）用于音频元素。

除非存在 controls，否则音频元素不会显示任何内容，但即使元素中没有 controls，该元素仍可通过脚本访问。如果你希望网站使用与向用户展示的控件无关的声音，这很有用。音频元素嵌套 source 标签，类似于视频，并且还会将任何不是 source 标签的子元素视为不支持浏览器的回退内容。

## 无障碍媒体

除了作为页面的一等公民（这使它们本质上更易于键盘访问，例如使用 tabindex）之外，HTML5 媒体元素还让你可以使用 track 元素来显示正在播放的媒体文件的字幕或转录文本。与 source 元素类似，track 元素应作为 video 或 audio 元素的子元素放置。

如果将 track 元素作为 video 元素的子元素包含，它将如下所示（类似于规范中给出的示例）：

```html
<video src="example.webm">
  <track kind="subtitles" src="example.en.vtt" srclang="en" label="English" default>
  <track kind="captions" src="example.en.hoh.vtt" srclang="en" label="English for the Hard of Hearing">
  <track kind="subtitles" src="example.fr.vtt" srclang="fr" lang="fr" label="Français">
  <track kind="subtitles" src="example.de.vtt" srclang="de" lang="de" label="Deutsch">
</video>
```

此处的代码有四个 track 元素，每个元素引用一种不同语言的字幕文本轨道（或者，在第二个元素的情况下，使用同一种语言的交替内容）。

kind 属性可以取五个值之一：subtitles、captions、descriptions、chapters 和 metadata。src 属性是必需的，指向保存轨道信息的外部文件。srclang 属性指定语言。label 属性为轨道提供用户可读的标题。最后，布尔型 default 属性定义如果其他轨道不合适，将使用哪个轨道。

track 元素具有出色的浏览器支持，在所有现代浏览器中均可用。要深入了解 track 元素及其众多功能，请查看 Ankul Jain 在 SitePoint 网站上发表的这篇文章。⁹





## 该登场了

Web上的视频和音频长期以来一直是Flash的天下，但正如我们所见，HTML5已经改变了这一现状。尽管编解码器和格式格局仍有些许碎片化，但完全可脚本化的多媒体内容的承诺——以及在浏览器中而非插件包装器中原生运行音频和视频所带来的性能优势——对网页设计师、开发人员和内容提供商来说极具吸引力。

由于浏览器支持出色且回退技术易于实现，今天开始使用这些元素及其相关 API 毫无理由不这么做。

我们现在已经涵盖了 HTML5 正文的几乎所有内容（即 HTML5 规范中的部分）。在接下来的几章中，我们将把注意力转向 CSS3，并开始让 *HTML5先驱报* 看起来十分花哨。然后我们将通过查看一些经常与“HTML5”一词捆绑在一起的新 JavaScript API 来收尾。

# 第 6 章

## CSS3 简介

内容层已完成。现在是时候让它变得漂亮了。接下来的四章将专注于表现层。在本章中，我们将先从一些基础知识开始：首先快速概览 CSS 选择器，并了解 CSS3 为我们的工具箱添加了什么。接着，我们将探讨几种新的颜色指定方式。我们将深入研究圆角、投影和文本阴影——这些技巧和窍门使我们能够在不必制作数十个圆角和文本图片来匹配设计的情况下对页面进行样式设计。

但首先，我们需要确保旧版浏览器能识别页面上的新元素，以便我们能为它们设置样式。

## 让旧版浏览器加入阵营

如我们在第 2 章中提到的，在旧版 Internet Explorer 中为新的 HTML5 元素设置样式需要一段名为 HTML5 shiv 的 JavaScript 代码片段。如果你使用的是附录 A 中详细介绍的 Modernizr 库，你将有选项包含该 shiv，因此在那种情况下你将没问题。

不过，即使有了这段 JavaScript，你也还未准备就绪。IE 8 及更早版本现在会识别这些新元素，但这些古老的浏览器仍然没有任何默认样式。事实上，其他浏览器的早期版本也是如此；虽然它们可能允许任意元素，但无法得知，例如，article 应该显示为块级元素，而 mark 应该显示为内联元素。由于元素默认呈现为内联，因此告诉这些浏览器哪些元素应该是块级元素是合理的。

这可以通过以下 CSS 规则来完成：

```
article, aside, figure, footer, header, main, nav, section {
 display: block;
}
```

有了这段 CSS 和所需的 JavaScript，所有浏览器在为 HTML5 元素设置样式时都将从同一起跑线开始。

## CSS3 选择器

选择器是 CSS 的核心。如果没有选择器来定位页面上的元素，修改元素 CSS 属性的唯一方法就是使用元素的 style 属性并内联声明样式，这既笨拙又难以维护。因此，我们使用选择器。最初，CSS 允许按类型、类和/或 ID 匹配元素。这需要向我们的标记中添加 class 和 ID 属性，以创建钩子并区分同类型的元素。CSS2.1 添加了伪元素、伪类和组合符。有了 CSS3，我们可以使用广泛的选择器来定位页面上几乎任何元素。

在接下来的描述中，我们将包含早期 CSS 版本提供的选择器。之所以包含它们，是因为虽然我们可以使用 CSS3 选择器，但早于 CSS3 的选择器也是 CSS 选择器第 3 级规范的一部分，并且仍然受到支持，因为 CSS 选择器第 3 级对它们进行了扩展。即使对于那些存在已久的选择器，在这里回顾一下也是值得的，因为旧规范中有一些鲜为人知的隐藏宝石。请注意，所有现代浏览器（包括 IE9 及以上版本）都支持所有 CSS3 选择器。

### 关系选择器

关系选择器根据元素与标记中另一个元素的关系来定位元素。所有这些自 IE7+ 起都受支持，并在所有其他主要浏览器中受支持：

#### 后代组合符 (E F)

你肯定对这个很熟悉。后代选择器定位元素 E 的任何后代元素 F（子元素、孙元素、曾孙元素等等）。例如，ol li 定位有序列表内的所有 li 元素。这将包括嵌套在 ol 中的 ul 中的 li 元素，这可能不是你想要的。

#### 子组合符 (E > F)

此选择器匹配元素 E 的任何直接子元素 F——任何更深层嵌套的元素都将被忽略。继续前面的示例，ol > li 只会定位直接位于 ol 内部的 li 元素，并省略嵌套在 ul 内部的那些。

#### 相邻兄弟选择器，或下一个兄弟选择器 (E + F)

这将匹配与 E 共享同一父元素，并且在标记中紧随其后的任何元素 F。例如，li + li 将定位给定容器中除第一个 li 元素外的所有 li 元素。

#### 一般兄弟选择器，或后续兄弟选择器 (E ~ F)

这个稍微棘手一些。它将匹配与任何 E 共享同一父元素，并且在标记中位于其后的任何元素 F。因此，h1 ~ h2 将匹配任何跟随在 h1 之后的 h2，只要它们共享同一直接父元素——也就是说，只要 h2 没有嵌套在任何其他元素中。

让我们看一个快速示例：

```
<article>
<header>
<h1>Main title</h1>
<h2>This subtitle is matched </h2>
</header>
<p> blah, blah, blah ...</p>
<h2>This is not matched by h1 ~ h2, but is by header ~ h2</h2>
<p> blah, blah, blah ...</p>
</article>
```

选择器字符串 h1 ~ h2 将匹配第一个 h2，因为 h1 和 h2 都是 header 的子元素或直接后代。代码片段中你会看到的下一个 h2 不匹配，因为它的父元素是 article 而不是 header。不过，它会匹配 header ~ h2。同样，h2 ~ p 只匹配最后一个段落，因为第一个段落在与其共享父元素 article 的 h2 之前。

> **为什么没有“父”选择器？**
> 
> 你会注意到，到目前为止还没有“父”或“祖先”选择器，也没有“前一个兄弟”选择器。浏览器需要向上回溯 DOM 树，或在决定是否应用样式之前递归进入嵌套元素集合，这种性能开销阻止了原生“向上 DOM 树”选择器的实现。
> 
> jQuery 将 :has() 作为祖先选择器包含在内。该选择器正在被考虑纳入 CSS 选择器第 4 级，但尚未在任何浏览器中实现。如果和当它被实现时，我们将能够使用 E:has(F) 查找将 F 作为后代的 E，E:has(> F) 查找将 F 作为直接子元素的 E，E:has(+ F) 查找直接位于兄弟元素 F 之前的 E，等等。

查看 _HTML5先驱报_ 的样式表时，你会看到我们使用了这些选择器的多个地方。例如，在确定网站的整体布局时，我们希望三列 div 向左浮动。为了避免此样式应用于嵌套在其中的任何其他 div，我们使用子选择器：

```
main > div {
  float: left;
  overflow: hidden;
}
```

在接下来的几章中，随着我们向网站添加新样式，你将会看到大量这类选择器。

### 属性选择器

CSS2 引入了多个属性选择器。这些选择器允许根据元素的属性来匹配元素。CSS3 对这些属性选择器进行了扩展，允许基于模式匹配进行一些定位。CSS 选择器第 4 级添加了更多：

- **E[attr]** 匹配具有 attr 属性的任何元素 E，无论该属性的值如何。我们在第 4 章中曾使用它来为必填输入设置样式；input:required 在最新的浏览器中有效，但 input[required] 具有相同的效果，并且在 IE7 和 IE8 中也有效。

- **E[attr=val]** 匹配具有属性 attr 且值精确为 val 的任何元素 E。虽然这不是新内容，但它在定位表单输入类型时很有帮助；例如，使用 input[type=checkbox] 定位复选框。

- **E[attr|=val]** 匹配属性 attr 的值为 val 或以 val- 开头的任何元素 E。这最常用于 lang 属性。例如，p[lang|="en"] 将匹配任何已定义为英语的段落，无论是英国英语还是美国英语，如 <p lang="en-uk"> 或 <p lang="en-us">。

- **E[attr~=val]** 匹配属性 attr 的值中包含由空格包围的完整单词 val 的任何元素 E。例如，.info[title~=more] 将匹配任何带有 info 类且 title 属性中包含单词 "more" 的元素，例如 "Click here for more information"。

- **E[attr^=val]** 匹配属性 attr 以值 val 开头的任何元素 E。换句话说，val 匹配属性值的开头。

- **E[attr$=val]** 匹配属性 attr 以值 val 结尾的任何元素 E。换句话说，val 匹配属性值的结尾。

- **E[attr*=val]** 匹配属性 attr 在任何位置匹配 val 的任何元素 E。它与 E[attr~=val] 类似，但



val 可以是单词的一部分。使用与之前相同的示例，.fakelink[title~=info] { } 将匹配任何带有类 fakelink 且其 title 属性包含字符串 info 的元素，例如“单击此处获取更多信息。”

在这些属性选择器中，val 的值对在 HTML 中区分大小写的值区分大小写。例如，input[class="btn"] 区分大小写，因为类名区分大小写，但 input[type="checkbox"] 不区分大小写，因为在 HTML 中 type 值不区分大小写。

如果值是字母数字字符，则无需加引号，但有一些例外。空字符串、以数字开头的字符串、两个连字符以及其他特殊情况需要加引号。由于存在例外，养成始终加引号的习惯是个好主意，以便在确实需要引号时能够使用。

在 CSS 选择器 Level 4 中，可以通过在右括号前加入 i 来实现不区分大小写，例如 E[attr*=val i]。

## 伪类

你可能已经熟悉一些用户交互伪类，即 :link、:visited、:hover、:active 和 :focus。

![](img/2b138c20966528ff3745bbe6412f8a7f_160_0.png)

## 需要注意的要点

- :visited 伪类可能带来安全问题，因此浏览器不支持在已访问链接上使用所有 CSS 属性。如果没有这些限制，恶意网站可以为已访问链接应用样式（例如为每个已访问链接设置独特的背景图片），以检查用户是否访问过热门网站或银行。这使攻击者可以在未经用户许可的情况下窥探用户的浏览历史。因此，现代浏览器限制了可以使用 :visited 应用的样式。

- 规范明确认可这些更改，表示：“用户代理 [User Agents] 因此可以将所有链接视为未访问链接，或实施其他措施以在以不同方式呈现已访问和未访问链接的同时保护用户隐私。”

- 为了更好的可访问性，在包含 :hover 的地方添加 :focus，因为并非所有访问者都会使用鼠标来浏览您的网站。

- :hover 可以应用于页面上的任何元素——而不仅仅是链接和表单控件。

- :focus 和 :active 与链接、表单控件、可编辑内容元素以及带有 tabindex 属性的任何元素相关。

虽然您可能已经使用这些基本伪类有一段时间了，但还有许多其他伪类可用。这些伪类中的一些在规范中存在多年，但直到浏览器开始支持新的 HTML5 表单属性（使它们变得更加相关）之前，它们都不受支持（或不为人所知）。

以下伪类根据属性、用户交互和表单控件状态匹配元素：

- **`:enabled`** 已启用的用户界面元素，基本上是任何支持 `disabled` 属性但当前未应用该属性的表单控件。

- **`:disabled`** 相反，已禁用的用户界面元素：任何支持 `disabled` 属性且当前已应用该属性的表单控件。

- **`:checked`** 用于选中或勾选的单选按钮或复选框。

- **`:indeterminate`** 用于既未选中也未未选中的表单元素。例如，如果您勾选一个 **全选** 复选框来选择一组复选框，然后取消选择组中部分但不是全部的复选框，则 **全选** 可以设置为 `indeterminate` 状态（使用 JavaScript），以指示它既未选中也未未选中。

- **`:target`** 此选择器突出显示当前活动页内锚点的目标元素。这听起来比实际更复杂：您已经知道可以使用 # 字符和目标的 ID 在页面内创建指向锚点的链接。例如，您的页面上可能有一个 `<a href="#content">Skip to content</a>` 链接，单击后将跳转到 ID 为 content 的元素。

这会将地址栏中的 URL 更改为 thispage.html#content——:target 选择器现在匹配文档中 ID 为 content 的元素。就好像您暂时包含了选择器 #content 一样。我们说暂时是因为一旦用户单击不同的锚点，:target 就会匹配新目标。

## :default

适用于一组相似元素中的一个或多个默认 UI 元素。例如，同名单选按钮组中在页面加载时被选中的单选按钮，在同名组中的另一个单选按钮被选中后，仍将匹配 :default。同样，页面加载时被选中的复选框在取消选中后仍将匹配 :default。

## :valid

适用于基于 type、pattern 或其他输入属性有效的元素（如第 4 章中讨论的那样）。

## :invalid

适用于空的必填元素以及未满足 type 或 pattern 属性定义要求的元素。

## :in-range

适用于具有范围限制且值在限制范围内的元素。例如，这适用于带有 min 和 max 属性的日期/时间、数字和范围输入类型。当值为 null 时，它是 :in-range。

## :out-of-range

:in-range 的反面：值超出其范围限制的元素。缺失的值不在超出范围之列，因为它们是空的。

## :required

适用于设置了 required 属性的表单控件。

## :optional

适用于所有没有 required 属性的表单控件。

## :read-only

适用于用户无法更改其内容的元素。这包括大多数元素，但设置了 contenteditable 属性的元素和表单字段除外。

## :read-write

适用于用户可更改其内容的元素，例如 contenteditable 组件和可写入的输入字段。

在支持其表单控件中这些属性的浏览器中，对这些属性的支持是完整的；换句话说，支持 required 和 pattern 的浏览器也支持相关的 :valid 和 :invalid 伪类。

IE8 及更早版本不支持 :checked、:enabled、:disabled 和 :target。好消息是 IE9 支持这些选择器，但不支持用户界面选择器。IE10 和 IE11 支持 :indeterminate、:required 和 :optional，但不支持 :default、:in-range、:out-of-range、:read-only 或 :read-write。

虽然支持仍然不足，但 Selectivizr1 等 JavaScript 库可以帮助在 Internet Explorer 中定位这些伪类。

## 结构性伪类

到目前为止，我们已经了解了如何根据元素的属性和状态来定位元素。CSS3 还使我们能够仅根据元素在标记中的位置来定位元素。这些选择器归类为结构性伪类。

这些现在可能看起来很复杂，但随着我们稍后探讨如何应用它们，它们会变得更有意义。这些选择器在 IE9 及更高版本以及所有其他浏览器的当前版本和旧版本中受支持，但 IE8 及更低版本不受支持：

- **`:root`** 根元素，即我们 HTML 文件中的 html 元素。

- **`E:nth-child(n)`** 是其父元素的第 n 个子元素的 E 元素。n 参数将在下面的注释中说明。

- **`E:nth-last-child(n)`** 是从最后一个开始倒数第 n 个子元素的 E 元素。li:nth-last-child(1) 将匹配任何列表中的最后一项——这与 li:last-child 相同（请参见下面的注释）。

1 http://selectivizr.com/
2 http://www.w3.org/TR/css3-selectors/#structural-pseudos

```
`E:nth-of-type(n)`
```

给定父元素中类型为第 n 个元素的元素。:nth-child 和 :nth-of-type 之间的区别将在下面的注释中说明。

```
`E:nth-last-of-type(n)`
```

与 nth-of-type(n) 类似，但从父元素中的最后一个元素开始倒数。

![](img/2b138c20966528ff3745bbe6412f8a7f_164_0.png)

## 结构性选择器的参数

有四个伪类将方程 an+b 作为括号中的参数，或者使用关键字 odd 和 even。结构性伪类包括 :nth-child(an + b)、:nth-last-child(an + b)、:nth-of-type(an + b) 和 :nth-last-of-type(an + b)。在方程 an+b 中，a 是整数乘数，b 是整数偏移量，n 始终是变量 n。

在最简单的情况下，可以传递一个整数。例如 E:nth-of-type(3) 将定位单个父元素的第三个 E 元素子元素。可以传递两个关键字 odd 或 even 之一，定位每隔一个元素。也可以更强大地传递一个数字表达式，例如 E:nth-of-type(3n+1)。3n 表示每第三个元素，定义频率，+1 是偏移量。默认偏移量为零，因此 :nth-of-type(3n) 将匹配系列中的第 3、6 和 9 个元素，而 :nth-of-type(3n+1) 将匹配第 1、4、7 个元素，依此类推。

也允许负偏移量。CSS 基于自然语言，而非编程语言，因此计数从 1 开始而不是 0。乘数 a 和变量 n 之间不能有空格，且偏移量必须放在最后。





使用这些数值伪类，你可以精准定位想要的元素，而无需在标记中添加类。最常见的例子是表格，其中每隔一行显示稍深的颜色，以便于阅读。过去，我们不得不为每个 tr 添加奇数或偶数类才能实现这一点。现在，我们可以直接声明 tr:nth-of-type(odd) 来定位每一奇数行，而无需修改标记。你甚至可以进一步实现三色条纹表格：定位 tr:nth-of-type(3n)、tr:nth-of-type(3n+1) 和 tr:nth-of-type(3n+2)，并为每个应用不同的颜色。

- **E:first-child** 如果 E 是其父元素的第一个子元素，则匹配元素 E。这与 E:nth-child(1) 相同。
- **E:last-child** 如果 E 是其父元素的最后一个子元素，则匹配元素 E，与 E:nth-last-child(1) 相同。
- **E:first-of-type** 与 :nth-of-type(1) 相同。
- **E:last-of-type** 与 :nth-last-of-type(1) 相同。
- **E:only-child** 如果 E 是其父元素的唯一子元素，则匹配元素 E。
- **E:only-of-type** 如果 E 是其父元素直接子元素中唯一类型为 E 的元素，则匹配元素 E。

![](img/2b138c20966528ff3745bbe6412f8a7f_165_0.png)

## 子元素与类型

在使用 nth-of-type 和 nth-child 这两种结构选择器时，理解此处“子元素”和“类型”的含义非常重要。“子元素”会查看所有匹配计数的子元素，并检查该子元素是否匹配。“类型”首先查看所有匹配的元素，然后根据计数进行匹配。

以 p:nth-child(3n) 为例，浏览器会查看父元素的每第三个子元素。如果该子元素是 p，则匹配；否则不匹配。以 p:nth-of-type(3n) 为例，浏览器会查看父元素的所有 p 子元素，并匹配每第三个 p。

结构伪类基于父元素，并且每个新父元素都会重新开始计数。它们只查看父元素的直接子元素。文本节点不在计算范围内。

## E:empty

没有子元素的元素；这包括文本节点，因此 <p>hello</p> 和 <p> </p> 不会被 p:empty 匹配，但 <p></p> 和 <p><!-- comment --></p> 会被匹配。该选择器还匹配空元素或空标签元素，例如 <br> 和 <input>。在 CSS 选择器 Level 4 中，我们将获得 p:blank，它将匹配 <p> </p>。

## E:lang(en)

使用两个字母缩写表示的语言的元素，例如 en。与 E:[lang|=en] 不同，后者要求 lang 属性必须作为元素 E 的属性存在，E:lang(en) 会在语言在元素本身或其任何祖先元素上声明时匹配 E。

## E:not(exception)

这是一个特别有用的选择器：它会选择与括号内选择器不匹配的元素。

带有 :not 伪类的选择器会先匹配冒号左侧的所有内容，然后从匹配的集合中排除同时也匹配冒号右侧内容的元素。左侧匹配优先。例如，p:not(.copyright) 会先匹配文档中的所有段落，然后从集合中排除所有同时带有 copyright 类的段落。你可以将多个 :not 伪类连在一起使用。input:not([type=checkbox]):not([type=radio]) 会匹配页面上的所有 input 元素，除了类型为 checkbox 或 radio 的元素。

## 伪元素与生成内容

除了伪类，CSS 还让我们可以使用伪元素。**伪元素**允许你定位文档中的文本，但这些文本在文档树中无法通过其他方式定位。伪类使我们能够定位现有元素。而伪元素则使我们能够基于文档结构定位内容，即使没有实际元素或 DOM 节点可供定位。

例如，所有文本节点都有首字母和首行，但如何在不将它们包裹在 span 中的情况下定位它们，尤其是当你不知道首行究竟会在哪里换行时？CSS 提供了 ::first-letter 和 ::first-line 伪元素，分别匹配文本节点的首字母和首行。这些也可以只用单个冒号来写：:first-line 和 :first-letter。

> **为什么要使用双冒号？**
> 
> 双冒号是正确的语法，但单冒号是 IE 到 IE8 所支持的。所有其他浏览器都支持两者。尽管 ::first-letter、::first-line、::first-child、:before 和 :after 自 CSS2 起就已存在，但 CSS3 中的这些伪元素已使用双冒号重新定义，以将其与伪类区分开来。

## 生成内容

::before 和 ::after 伪元素并不指标记中已存在的内容，而是指你可以在其中插入额外内容的位置，这些内容直接在 CSS 中生成。虽然生成的内容不会成为 DOM 的一部分，但可以对其进行样式设置。

要为伪元素生成内容，请使用 content 属性。例如，假设在打印文档时，你希望页面上的所有外部链接后面都跟着括号内的链接 URL，使用户即使在查看无法点击的打印页面时也知道链接指向哪里。与其将 URL 硬编码到标记中，不如使用属性选择器与 ::after 伪元素的组合：

```
a[href^="http"]:after {
    content: " (" attr(href) ")";
}
```

attr() 允许你访问所选元素的任何属性，这里用于显示链接目标非常方便。你还会记得，在属性选择器部分，a[href^="http"] 表示“href 属性以 'http' 开头的任何元素”，换句话说，即外部链接。更精确地说，我们也可以写成 a[href^="http://"]、a[href^="https://"]。

下面是另一个示例：

```
a[href$=".pdf"] {
    background: transparent url(pdficon.gif) 0 50% no-repeat;
    padding-left: 20px;
}
a[href$=".pdf"]:after {
    content: " (PDF)";
}
```

这些样式会在 PDF 链接后添加 PDF 图标和文本“ (PDF)”。请记住，[attr$=val] 选择器匹配属性的结尾——因此 document.pdf 会匹配，但 pdf.html 不会。

## ::selection

::selection 伪元素匹配用户选中或高亮的文本。

自 IE9 起，所有浏览器都支持此功能，但 Firefox 需要 -moz 厂商前缀。让我们在 The HTML5 Herald 上使用它，使选中背景和文本颜色与网站其余部分的单色风格保持一致：

```
::-moz-selection {
    background: #484848;
    color: #fff;
}
::selection {
    background: #484848;
    color: #fff;
}
```

## CSS3 颜色

我们知道你可能迫不及待想把 CSS3 中 *真正* 酷炫的东西付诸实践，但在此之前，我们还需要绕一小段路。CSS3 带来了描述页面颜色的一些新方式。由于我们将在接下来的几章示例中使用这些方式，因此现在介绍它们很重要。

在 CSS3 出现之前，我们几乎总是使用十六进制格式声明颜色（#FFF，或白色的 #FFFFFF）。也可以使用 rgb() 表示法声明颜色，提供整数（0–255）或百分比。例如，白色是 rgb(255, 255, 255) 或 rgb(100%, 100%, 100%)。此外，我们还可以使用多个命名颜色，例如 purple、lime、aqua、red 等。虽然 CSS3 颜色模块 3 中的颜色关键字列表已扩展，包含 147 个额外的关键字颜色（通常都有良好支持），但 CSS3 还为我们提供了其他一些选项：HSL、HSLA 和 RGBA。这些新颜色类型最显著的变化是能够声明半透明颜色。

## RGBA

RGBA 的工作方式与 RGB 类似，只是增加了第四个值：alpha，即不透明度或 alpha 透明度级别。前三个值仍然代表红、绿、蓝。对于 alpha 值，1 表示完全不透明，0 表示完全透明，0.5 表示 50% 不透明。你可以使用 0 到 1 之间的任何数字（包含 0 和 1）。

与可以使用十六进制表示法 #RRGGBB 表示的 RGB 不同，RGBA 没有十六进制表示法。一个八字符的 RGBA 十六进制值 #RRGGBBAA 已被提议并添加到 CSS 颜色模块 Level 4 草案中，但尚未得到支持。

例如，让我们来看看我们的注册表单。我们希望表单颜色更深，同时仍保留网站背景的颗粒感纹理。为了 accom-


要实现这一点，我们将使用 RGBA 颜色 0,0,0,0.2——换句话说，就是 80% 透明度的纯黑色：

```
form {
    background: url(../images/bg-form.png) no-repeat bottom center
                rgba(0, 0, 0, 0.2);
}
```

由于 Internet Explorer 8 及以下版本不支持 RGBA，如果你声明了一个 RGBA 颜色，请确保在属性值对之前使用同一个属性，其值为 IE 可以理解的颜色。IE 会渲染它能理解的最后一种颜色，因此它会直接跳过 RGBA 颜色。其他浏览器能够理解这两种颜色，但得益于 CSS 级联，它们会用后来出现的 RGBA 颜色覆盖 IE 颜色。

在上述示例中，我们实际上并不介意旧版 IE 没有背景色，因为我们使用的颜色本身大部分是透明的。

## HSL 和 HSLA

HSL 代表色相、饱和度和亮度。与 RGB 不同，RGB 中你需要通过同时改变所有三个颜色值来操纵颜色的饱和度或亮度，而使用 HSL 你可以在保持相同基础色相的同时，仅调整饱和度或亮度。HSL 的语法由一个用于色相的整数值，以及用于饱和度和亮度的百分比值组成。

虽然显示器以 RGB 显示颜色，但浏览器只是将你给它的 HSL 值转换为显示器可以显示的值。

hsl() 声明接受三个值：

- 色相，以 0 到 359 度的角度表示。一些示例为：0 = 红色，60 = 黄色，120 = 绿色，180 = 青色，240 = 蓝色，300 = 品红。当然，中间的值也可以随意使用。

5 对色彩理论的完整探讨——以及“饱和度”和“亮度”这两个术语的含义——超出了本书的范围。如果你想了解更多，《精彩网页设计原则》（SitePoint：墨尔本，2014）[https://learnable.com/books/the-principles-of-beautiful-web-design-3rd-edition] 包含关于色彩的精彩入门介绍。

饱和度以百分比表示，100% 为标准。100% 的饱和度将呈现完整的色相，而 0 的饱和度会给你一种灰色——基本上会导致色相值被忽略。

亮度以百分比表示，50% 为标准。100% 的亮度为白色，50% 为实际色相，0% 为黑色。

HSL 还允许一个不透明度值。例如，hsla(300, 100%, 50%, 0.5) 是具有完全饱和度和正常亮度（50%）的品红色，即 50% 不透明。

HSL 模拟了人眼感知颜色的方式，因此设计师理解起来可能更直观，并且如前所述，调整起来也更快捷、更容易。请随意使用你最熟悉的语法——但请记住，如果你需要支持 IE8 或以下版本，通常最好将自己限制在十六进制表示法中。

让我们回顾一下 CSS 中编写颜色的所有方式。一种深红色可以写成：

- #800000
- maroon
- rgb(128,0,0)
- rgba(128,0,0,1.0)
- hsl(0,100%,13%)
- hsla(0,100%,13%,1.0)

最后但同样重要的是，CSS Color Module Level 3 为我们提供了 currentColor。currentColor 关键字等于当前元素的 color 属性。

在 CSS Colors Level 4 中，我们得到了四位和八位十六进制颜色，最后的数字指定透明度。hwb() 和 hwba() 用于按色相、白度和黑度指定颜色，此外还有 gray() 函数，以实现声明灰色色调的更短方法。

## 不透明度

除了使用 HSLA 和 RGBA 颜色（以及即将到来的八位十六进制值）指定透明度之外，CSS3 还为我们提供了 opacity 属性。opacity 设置声明该属性的元素的不透明度。类似于 alpha 透明度，opacity 值是 0 到 1 之间（包含 0 和 1）的浮点数。opacity 值为 0 定义元素为完全透明，而 opacity 值为 1 表示元素为完全不透明。

让我们看一个示例：

```
div.half-opaque {
    background-color: rgb(0, 0, 0);
    opacity: 0.5;
    color: #000000;
}

div.half-alpha {
    background-color: rgba(0, 0, 0, 0.5);
    color: #000000;
}
```

虽然乍看之下两个声明块似乎相同，但实际上存在一个关键区别。opacity 为元素及其所有子元素设置不透明度值，而半透明的 RGBA 或 HSLA 颜色除了影响继承的属性（如文本颜色）之外，不会影响元素的其他 CSS 属性或后代元素。

观察示例，half-opaque div 中的任何文本都将是 50% 不透明（很可能难以阅读）。然而，half-alpha div 上的文本仍然是黑色且 100% 不透明。只有该单个元素的背景颜色会略微不透明，因为 background-color 不是继承属性。

虽然 opacity 属性是创建半透明元素的快速简便方案，但你应该意识到这一后果。

## 付诸实践

现在我们已经了解了所有可用的 CSS 选择器和新的颜色类型，准备好真正开始设置样式了。

在本章剩余部分，我们将设置 The HTML5 Herald 首页一个小部分的样式：这将演示如何添加圆角、文本阴影和框阴影。

在 *The HTML5 Herald* 首页的右侧边栏中，有一系列奇特的广告——我们早在第 2 章就将它们标记为 `aside` 内的 `article` 元素。其中第一个是旧式“通缉”海报风格的广告，提醒读者注意武装且危险的 HTML5 和 CSS3。该广告的最终外观如图 6.1 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_173_0.png)

图 6.1. 我们的“通缉”广告

你会注意到，广告中央的深灰色方框带有圆角双边框，并具有一种三维“凸起”效果。读作“<HTML5> & {CSS3}”的文本也带有一个使其与背景偏移的阴影。得益于 CSS3，所有这些效果都可以通过一些简单的代码实现，且无需依赖图像或 JavaScript。让我们来学习如何实现。

该方框的标记只是 `<a href="...">&lt;HTML5&gt;&amp; {CSS3}&lt;/a&gt;`。除了 HTML 实体之外，它就再简单不过了！

在对其应用任何样式之前，我们需要先选中它。当然，我们可以直接在标记中添加一个 `class` 属性，但那有什么意思呢？我们是来学习 CSS3 的，所以应该尝试使用一些花哨的新选择器。

我们的方框不是页面上唯一的 `a` 元素，但它可能是边栏中紧跟在段落后面的唯一 `a` 元素。在这种情况下，这足以将方框单独选出。我们还知道如何为基础添加一些 CSS3 之前的样式，所以让我们来做吧：

```css
aside p + a {
  display: block;
  text-decoration: none;
  border: 5px double;
  color: #ffffff;
  background-color: #484848;
  text-align: center;
  font-size: 1.75rem;
  margin: 5px 5px 9px 5px;
  padding: 15px 0;
  position: relative;
}
```

不错！如图 6.2 所示，我们离理想外观已经不远了。这也将是 IE8 及以下版本看到的外观，除了字体样式（我们将在第 9 节中添加）。

![](img/2b138c20966528ff3745bbe6412f8a7f_174_0.png)

图 6.2. 我们的广告链接的基本外观，将在旧版浏览器中显示

IE6 不支持相邻兄弟选择器——所以如果你真的需要为该浏览器提供支持，可以在 HTML 中添加一个 id 或 class 并以此方式进行选择。

这种呈现方式很好，应该是可以接受的——网页在所有浏览器中看起来完全一样并非必要。使用 Internet Explorer 9 及更早版本的用户不会意识到他们错过了什么。但我们仍然可以为更好的浏览器提供一些增强效果。让我们继续添加一些润色。

## 圆角：border-radius

border-radius 属性允许你在不需要图像或额外标记的情况下创建圆角。要为我们的方框添加圆角，只需添加：


```
border-radius: 25px;
```

Safari、Chrome、Opera、IE9+ 和 Firefox 均支持圆角，无需厂商前缀（只需 border-radius）。

Figure 6.3 shows what our link looks like with the addition of these properties.

![](img/2b138c20966528ff3745bbe6412f8a7f_175_0.png)

Figure 6.3. 为我们的链接添加圆角

The border-radius property is actually a shorthand. For our a element, the corners are all the same size and symmetrical. If we had wanted different-sized corners, we could declare up to four unique values—border-radius: 5px 10px 15px 20px;, for example. Just like padding, margin, and border, you can adjust each value individually:

```
border-top-left-radius: 5px;
border-top-right-radius: 10px;
border-bottom-right-radius: 15px;
border-bottom-left-radius: 40px;
```

The resulting off-kilter box is shown in Figure 6.4.

![](img/2b138c20966528ff3745bbe6412f8a7f_175_1.png)

Figure 6.4. 可以独立设置每个角的半径

When using the shorthand border-radius, the order of the corners is top-left, top-right, bottom-right, and bottom-left. You can also declare only two values, in which case the first is for top-left and bottom-right, and the second is for top-right and bottom-left. If you declare three values, the first refers to top-left, the second sets both the top-right and bottom-left, and the third is bottom-right.

We recommend using the shorthand—because it’s much shorter.

You can also create asymmetrical corners with a different radius on each side. Rather than being circular, these will appear elliptical. If two values are supplied to any of the four longhand values, you’ll be defining the horizontal and vertical radii of a quarter ellipse respectively. For example, border-bottom-left-radius: 20px 10px; will create an elliptical bottom-left corner.

When using the shorthand for elliptical corners, separate the value of the horizontal and vertical radii with a slash: border-radius: 20px / 10px; will create four equal elliptical corners, and border-radius: 5px 10px 15px 20px / 10px 20px 30px 40px; will create four unequal elliptical corners. That last example will create corners seen in Figure 6.5. Interesting? Yes. Aesthetically pleasing? Not so much.

![](img/2b138c20966528ff3745bbe6412f8a7f_176_0.png)

Figure 6.5. 四个有趣的不等椭圆角

There’s only one other element on The HTML5 Herald that uses rounded corners: the registration form’s submit button. Let’s round those corners now:

```
input[type=submit] {
    border-radius: 10%;
    background-clip: padding-box;
}
```

You’ll note two things about this CSS: we’ve used an attribute selector to target the submit input type, and we’ve used percentages instead of pixel values for the rounded corners. This will come in handy if we need to add more forms to the site later; other submit buttons might be smaller than the one on the registration page, and by using percentages, rounded corners will scale in proportion to the size of the button.

Note that if a border-radius declaration is larger than 50% of the width or height of the box, the browser will round the corners proportionally based on the values provided. We also included background-clip: padding-box; to ensure that the background color doesn't bleed through the rounded border.

The border-radius property can be applied to all elements except the table element when the border-collapse property is set to collapse.

> **旧版浏览器**
> 
> 一般来说，无需在旧版浏览器中提供完全一致的外观，但有时客户可能会坚持要求。有一些 JavaScript 解决方案，例如 CSS3 PIE，可以在不需要额外图片或标记的情况下为旧版 IE 提供 CSS3 装饰。对于 Android 2.3，您可以将属性前缀设为 -webkit-border-radius。出于性能考虑，我们不建议为 Android 2.3、IE8 及更早版本的浏览器提供圆角。

## 投影

CSS3 允许使用 box-shadow 属性为元素添加投影。该属性可让您指定元素上一个或多个内部和/或外部投影的颜色、高度、宽度、模糊度和偏移量。

我们通常将投影视为一种效果，使元素看起来像是悬浮在页面上并投下阴影；然而，对所有这些变量拥有如此精细的控制，您可以非常有创意。对于我们的广告链接，可以使用无模糊的 box-shadow 来创建 3D 盒子的外观。

The box-shadow property takes a comma-separated list of shadows as its value. Each shadow is defined by two to four size values, a color, and the key term inset for inset—or internal—shadows. If you fail to specify inset, the default is for the shadow to be drawn outside of the element:

Let's look at the shadow we're using on our element, so that we can break down what each value is doing:

```
box-shadow: 2px 5px 0 0 rgba(72,72,72,1);
```

The first value is the horizontal offset. A positive value will create a shadow to the right of the element, a negative value to the left. In our case, our shadow is two pixels to the right of the a.

The second value is the vertical offset. A positive value pushes the shadow down, creating a shadow on the bottom of the element. A negative value pushes the shadow up. In our case, the shadow is five pixels below the a.

The third value, if included, is the blur distance of the shadow. The greater the value, the more the shadow is blurred. Only positive values are allowed. Our shadow is not blurred — being opaque throughout — so we can either include a value of zero (0), or omit the value altogether.

The fourth value determines the spread distance of the shadow. A positive value will cause the shadow shape to expand in all directions. A negative value contracts the shadow. Our shadow has no spread, so again we can either include a value of zero (0), or omit the value altogether.

The fifth value is the shadow’s color. You will generally want to declare the color of the shadow. If it’s omitted, the spec states that it should default to the same as the color property of the element, or currentColor. In the example, we used an RGBA color. In this particular design the shadow is a solid color, so we could just have used the hex value. Most of the time, though, shadows will be partially transparent, so you’ll typically be using RGBA or HSLA.

The drop shadow created by these declarations is shown in Figure 6.6.

![](img/2b138c20966528ff3745bbe6412f8a7f_178_0.png)

Figure 6.6. 为我们的盒子添加投影赋予了其深度感

By default, the shadow is a drop shadow—occurring on the outside of the box. You can create an inset shadow by adding the word inset to the start or end of your shadow declaration.

The box-shadow property is well supported, with IE support starting at IE9.

### 透明图片上的投影

Drop shadows look good on rectangular elements, following the curve of the corners. Keep in mind, though, that the shadow follows the *edges* of your element, rather than the pixels of your content. So, if you try to use drop shadows on semitransparent images, you'll receive an ugly surprise: the shadow follows the rectangular borders of the image box instead of the contour of the image's content. To create drop shadows that work for alpha transparent images, use the `filter` property's `drop-shadow()` function—`filter: drop-shadow(2px 5px rgb(72,72,72))`—which works in Firefox 35, with the `-webkit-` prefix in Chrome 31+, Safari 7+, Opera Android 4.4+, and iOS6+. The filter property is significantly different from and incompatible with Microsoft's older `filter` property, and is without support in IE 11.

To include more than one box shadow on an element, define a comma-separated list of shadows. When more than one shadow is specified, the shadows are layered front to back as if the browser drew the last shadow first and the previous shadow on top of that.

Like an element's outline, box shadows are *supposed* to be invisible in terms of the box model. In other words, they should have no impact on the layout of a page—they'll overlap other boxes and their shadows if necessary. We say "supposed to," because there are bugs in some browsers, though these are few and will likely be fixed fairly quickly.

## 内嵌和多重阴影

The registration form for *The HTML5 Herald* has what looks like a gradient background around the edges, but it's actually a few inset box shadows.

To create an inset box shadow, add the `inset` key term to your declaration. In our case, we have to include two shadows so that we cover all four sides: one shadow for the top left, and one for the bottom right:



form {
  box-shadow:
    inset 1px 1px 84px rgba(0,0,0,0.24),
    inset -1px -1px 84px rgba(0,0,0,0.24);
}

如你所见，要为元素添加多个阴影，只需重复相同的语法，并用逗号分隔。

> ### WebKit 和内嵌阴影
> 
> 许多移动设备上仍在使用的旧版 WebKit 内核浏览器，在渲染带有较大模糊值的内嵌框阴影（如我们在 *《HTML5先驱》* 的注册表单中使用的那种）时，性能非常缓慢。出于这个原因，我们不建议使用带厂商前缀的属性。不想让旧版移动浏览器用户获得糟糕体验，这很简单：避免在阴影和边框圆角上添加 `-webkit-` 前缀。

## 文本阴影

box-shadow 允许我们为框添加阴影，而 text-shadow 则为文本节点中的单个字符添加阴影。text-shadow 在 CSS2 中引入，Safari 自版本 1 起即支持该属性，并最终在 IE10 中获得支持，所有浏览器均未使用前缀。

```css
/* single shadow */
text-shadow: topOffset leftOffset blurRadius color;

/* multiple shadows */
text-shadow:
  topOffset1 leftOffset1 blurRadius1 color1,
  topOffset2 leftOffset2 blurRadius2 color2,
  topOffset3 leftOffset3 blurRadius3 color3;
```

与 box-shadow 类似，当声明多个阴影时，它们会从前向后绘制，第一个阴影位于最上层。文本阴影出现在文本本身之后。这与 box-shadow 不同，box-shadow 从框的外部开始（或者在内嵌情况下仅在内部显示）。如果阴影足够大以至于接触到另一个字母，它将继续显示在该字符之后。

我们的文本在右下方带有一个半透明阴影：

```css
text-shadow: 3px 3px 1px rgba(0, 0, 0, 0.5);
```

这表示阴影向下延伸三个像素，向右延伸三个像素，轻微模糊（一个像素），基础颜色为 50% 不透明度的黑色。

应用该样式后，我们的广告链接就基本完成了，如图 6.7 所示。最后的点缀——自定义字体——将在第 9 章中添加。

![](img/2b138c20966528ff3745bbe6412f8a7f_181_0.png)

图 6.7. 我们的广告链接看起来非常时髦！

## 让阴影匹配颜色

如果你希望文本阴影与文本颜色匹配，请使用关键字 currentColor。一个单像素文本阴影可以让非常细的字体（如 Helvetica Neue Light）更易读：

```css
text-shadow: 0 0 1px currentColor;
```

## 更多阴影

我们现在知道如何在块级元素和文本节点上创建投影阴影。但到目前为止，我们只对页面的一小部分进行了样式设置——事实上，只对一个广告中的一个链接进行了设置。在继续之前，让我们完成其余的阴影。

回顾网站设计，我们可以看到页面上所有 h1 元素均为大写并带有投影阴影。文本为深灰色，右下方带有一个非常微妙的纯白色投影阴影，营造出一定的深度感。网站标题中的标语也带有投影阴影，但全为小写。与此同时，文章的标语没有投影阴影。

我们知道可以不使用类来定位所有这些元素。让我们在不添加任何额外标记的情况下完成此操作：

```css
h1, h2 {
  text-transform: uppercase;
  text-shadow: 1px 1px #FFFFFF;
}
:not(article) > header h2 {
  text-transform: lowercase;
  text-shadow: 1px 1px #FFFFFF;
}
```

第一条声明针对页面上所有 h1 和 h2 元素。第二条声明针对位于 header 中的所有 h2 元素，但前提是该 header 未嵌套在 article 元素中。

我们的文本阴影是纯白色的，因此无需使用 alpha 透明颜色或模糊半径。

## 接下来

现在我们已经掌握了阴影和圆角，是时候用 CSS3 玩得更开心了。在下一章中，我们将探讨 CSS3 渐变和多背景图像。

## CSS3 渐变和多背景

在第 6 章中，我们学习了几种在不使用额外标记或图像的情况下为页面添加装饰性样式功能（如阴影和圆角）的方法。接下来最常见的、过去需要图像才能添加到网站的功能是渐变。CSS3 使我们能够在任何元素上包含多个背景图像，包括浏览器可为我们创建的多个径向和线性渐变。使用 CSS3，无需再创建过去大量的 JPEG 文件，也无需在标记中添加非语义钩子。

渐变和多背景的浏览器支持已完全发展，IE9 支持多背景图像，IE10 支持渐变。

我们将从 CSS3 渐变开始。但首先，渐变 *是什么*？渐变是两个或多个指定颜色之间的平滑过渡。在创建渐变时，你可以指定多个中间颜色值，称为 **颜色停止点**。每个颜色停止点由颜色和位置组成；浏览器会从一个停止点渐变到下一个停止点，以创建平滑渐变。渐变可以在任何可使用 CSS 图像的地方使用。这意味着在你的 CSS 中，渐变理论上可以用于任何可使用 url() 值的地方，例如 background-image、border-image，甚至 list-style-type。

通过使用 CSS 渐变替换图像，可以让用户免于下载额外图像。此外，CSS 渐变完全响应式，因此放大时不会出现像素化，这与图像不同。

线性渐变和径向渐变都是支持良好的渐变类型。让我们逐一介绍。

## 线性渐变

线性渐变是指颜色沿直线过渡的渐变：从上到下、从左到右，或沿任何任意轴线。如果你使用过 Photoshop 和 Fireworks 等图像编辑工具，应该对线性渐变很熟悉——但作为回顾，图 7.1 显示了一些示例。

![](img/2b138c20966528ff3745bbe6412f8a7f_184_0.png)

图 7.1. 线性渐变示例

与图像编辑程序类似，创建线性渐变时，你需要指定方向、起始颜色、结束颜色，以及想要沿渐变线添加的任何颜色停止点。浏览器会处理其余部分，通过绘制垂直于渐变线的颜色线条来填充整个元素。它会产生从一种颜色平滑过渡到下一种颜色的效果，沿你指定的方向进行。

说到浏览器和线性渐变，情况就变得有点混乱了。几年前，WebKit 首先使用一种特定的——许多人认为过于复杂的语法引入了渐变。之后，Mozilla 使用更简单、更直接的语法实现了渐变。然后，在 2011 年 1 月，W3C 在 CSS3 中包含了一种提议的语法。最终的 W3C 语法与之前的带前缀实现略有不同，从 IE10 开始，所有主要浏览器都支持该语法。它无需前缀即可支持，不过你可能希望使用带 -webkit- 前缀的中间语法，以针对一些仍在使用的移动 WebKit 浏览器，例如 Android 4 到 4.3、Blackberry 10 和 Android 9 的 UC 浏览器。

这仍然留下了如何处理 IE9 及更早版本中渐变的问题。幸运的是，IE9 支持可缩放矢量图形（SVG）背景——在 SVG 中创建渐变相当简单。（我们将在第 12 章中更详细地介绍 SVG。）此外，IE8 支持一种专有滤镜，可用于创建基本线性渐变。

感到困惑了吗？别担心。虽然理解渐变很重要，但没有必要记住所有浏览器语法。我们将介绍最终语法，以及即将被遗忘的旧式语法，但首先，我们要告诉你一个小秘密：有工具可以为你生成所有所需的样式，因此无需记住每种语法的所有细节。让我们开始吧。

《HTML5先驱》中有一个线性渐变，位于图 7.2 所示的第二个广告模块中（碰巧是在宣传这本书本身！）。你会注意到，渐变在顶部开始较暗，然后变浅，接着再次变暗，仿佛要在骑行者下方创造一条道路，之后又变浅。

![](img/2b138c20966528ff3745bbe6412f8a7f_185_0.png)

图 7.2. 《HTML5先驱》中的一个线性渐变

要为我们的广告创建跨浏览器渐变，我们将从标准语法开始。然后，我们将介绍如何稍微调整它以针对旧版 WebKit 浏览器。





## W3C 语法

以下是线性渐变的基本语法：

```
background-image: linear-gradient( ... );
```

在括号内，你指定渐变的方向，然后提供一些颜色终止点。对于方向，你可以提供渐变应沿其进行的角度，或者它应结束的边或角——在这种情况下，它将朝向相对的边或角。

对于角度，你使用度数（deg）值。0deg 向上，90deg 向右，依此顺时针旋转。对于边或角，使用 to top、to bottom、to left、to right、to top left、to bottom left、to top right 或 to bottom right 方向关键字短语。

指定方向后，提供你的颜色终止点；这些由颜色和百分比或长度组成，指定该终止点沿渐变的位置。

这有很多内容需要消化，所以让我们看一些渐变示例。为了说明，我们将使用仅有两个颜色终止点的渐变：#FFF（白色）到 #000（黑色）。

要使渐变从元素顶部到底部，如图 7.3 所示，你可以指定以下任何一种：

```
background-image: linear-gradient(180deg, #FFF 0%, #000 100%);
background-image: linear-gradient(to bottom, #FFF 0%, #000 100%);
background-image: linear-gradient(#FFF 0%, #000 100%);
```

![](img/2b138c20966528ff3745bbe6412f8a7f_187_0.png)

图 7.3. 从元素顶部中心到底部中心的白到黑渐变

最后一条声明有效，因为在未指定方向时，to bottom 是默认值。

因为第一个颜色终止点默认为 0%，最后一个颜色终止点默认为 100%，你也可以省略该示例中的百分比并获得相同的结果：

```
background-image: linear-gradient(#FFF, #000);
```

虽然所有这些示例在功能上等效，但我们建议你选择一种首选的渐变声明方式，以保持一致性和标记的可读性。

现在让我们将渐变设为角度，并放置一个额外的颜色终止点。假设我们想从黑色到白色，然后再回到黑色：

```
background-image: linear-gradient(60deg, #000, #FFF 75%, #000);
```

我们将颜色终止点放在 75% 的位置，因此白色带比起点更靠近渐变的终点，如图 7.4 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_188_0.png)

图 7.4. 带有三个颜色终止点的渐变

你可以将第一个颜色终止点放在 0% 以外的位置，将最后一个颜色终止点放在 100% 以外的位置。0% 到第一个终止点之间的所有空间将与第一个终止点的颜色相同，最后一个终止点到 100% 之间的所有空间将是最后一个终止点的颜色。这是一个示例：

```
background-image: linear-gradient(60deg, #000 50%, #FFF 75%, #000 90%);
```

结果渐变如图 7.5 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_188_1.png)

图 7.5. 通过偏移起始和结束颜色终止点而限制在窄带内的渐变

不需要实际为任何颜色终止点指定位置。如果省略它们，终止点将均匀分布。这是一个示例：

```
background-image:
linear-gradient(45deg,
#FF0000 0%,
#FF6633 20%,
#FFFF00 40%,
#00FF00 60%,
#0000FF 80%,
#AA00AA 100%);
```

```
background-image:
linear-gradient(45deg,
#FF0000,
#FF6633,
#FFFF00,
#00FF00,
#0000FF,
#AA00AA);
```

前面的每条声明都会产生相当不美观的彩虹渐变。请注意，我们添加了换行和缩进以方便阅读——它们并非必需。

颜色会从一个颜色终止点平滑过渡到下一个；但是，如果两个颜色终止点沿渐变放置在相同位置，颜色不会渐变，而是会在硬边上停止和开始。这是创建条纹背景效果的一种方法，如图 7.6 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_189_0.png)

图 7.6. 仔细放置颜色终止点可以创建条纹背景

以下是构建该示例所使用的样式：

```
background-image:
linear-gradient(45deg,
#000000 30%,
#666666 30%,
#666666 60%,
#CCCCCC 60%,
#CCCCCC 90%);
```

在不久的将来，你可以期望这个希望是最终的、无前缀的语法版本将是你唯一需要编写的版本——但我们还没有完全达到那个阶段。

## 带前缀语法

如果你打算针对较旧的移动 WebKit 浏览器，你需要包含一个带前缀的渐变声明，语法略有不同。

在线性渐变的带前缀版本中，角度不同：0deg 指向右侧，角度逆时针而非顺时针，因此 90deg 是向上，依此类推。此外，关键短语也不同：我们声明渐变来自哪里，而不是去往哪里。对于边或角，在带前缀的语法中使用 top、bottom、left、right、top left、bottom left、top right 或 bottom right。

在这个中间语法中，角落渐变不一定像新语法那样从一个角到另一个角：相反，它们以 45 度角穿过应用了该渐变的元素的中心。

这三条声明与我们列出的三条默认声明相同，但带有 -webkit- 前缀。

```
background-image: -webkit-linear-gradient(270deg, #FFF 0%, #000 100%);
background-image: -webkit-linear-gradient(top, #FFF 0%, #000 100%);
background-image: -webkit-linear-gradient(#FFF 0%, #000 100%);
```

这个 -webkit- 带前缀的语法适用于 Safari 5.1-6、iOS 5-6.1、Chrome 10-25、Android 4.0-4.3 和 Blackberry 10。Microsoft 除了其开发者预览版外，从未发布过带有带前缀线性渐变的浏览器。

## 旧 WebKit 语法

Safari 4 和 5、Android 2.3 到 3、iOS 3.2 到 4.3、Blackberry 7 以及 Chrome 9 及更早版本的旧版 WebKit 支持原始语法。如果你仍然需要支持这些浏览器，你必须理解该语法。但在包含它之前请三思，因为在需要它的旧设备上，这种旧语法的性能和内存消耗可能不值得为渐变付出努力。

让我们再次使用我们第一个白到黑渐变示例来看看这种原始语法：

```
background-image:
 -webkit-gradient(linear, 0% 0%, 0% 100%, from(#FFFFFF),
 to(#000000));
```

与使用特定的 linear-gradient 属性不同，有一个通用的 -webkit-gradient 属性，你将渐变类型（本例中为 linear）作为第一个参数指定。然后线性渐变需要起点和终点来确定渐变方向。起点和终点可以使用百分比、数值或关键字 top、bottom、left、right 或 center 来指定。

下一步是声明渐变的颜色终止点。你可以使用 from 关键字包含起始颜色，使用 to 关键字包含结束颜色。然后你可以使用 color-stop 函数包含任意数量的中间颜色来创建颜色终止点。color-stop() 函数的第一个参数是以百分比表示的终止点位置，第二个参数是该位置的颜色。

这是一个示例：

```
background-image:
 -webkit-gradient(linear, left top, right bottom,
 from(red),
 to(purple),
 color-stop(20%, orange),
 color-stop(40%, yellow),
 color-stop(60%, green),
 color-stop(80%, blue);
```

就这样，我们重新创建了我们的彩虹渐变，让人想起 1996 年左右的 GeoCities。

这种语法比 W3C 最终采用的语法更复杂。幸运的是，有工具可以自动为给定渐变生成所有所需代码。我们将在本节末尾介绍其中一些工具，但首先我们将了解如何同时使用两种语法为 The HTML5 Herald 创建跨浏览器渐变。好消息是，由于三种 WebKit 语法使用不同的属性值，你可以并排使用它们而不会冲突。旧语法在较新的浏览器中仍然受支持，因此浏览器将只使用最后声明的那个。我们在这里主要为了遗留目的而包含它，因为你可能会在遗留代码中遇到这种仍受支持的旧语法。

## 综合起来

既然你已经很好地了解了如何声明线性渐变，让我们声明我们的渐变。

如果你的设计师在设计中包含了渐变，它很可能是在 Photoshop 或其他图像编辑程序中创建的。你可以利用这一点；如果你有原始文件，复制设计师的意图相当容易。

如果我们打开 Photoshop 并检查我们想用于广告的渐变（如图 7.7 所示），我们会发现我们的渐变是线性的，有五个颜色终止点，它们改变单一颜色（黑色）的不透明度。





![](img/2b138c20966528ff3745bbe6412f8a7f_193_0.png)

图 7.7. Photoshop 中的线性渐变示例

通过 Photoshop 截图你会注意到，第一个颜色终止点的位置在 37%，不透明度为 0%。我们可以使用此工具获取 CSS 声明的数据，先是为旧版浏览器带 -webkit- 前缀的版本，接着是 W3C 非前缀语法：

```
.ad-ad3 {
  background-image:
    -webkit-linear-gradient(
      270deg,
      rgba(0,0,0,0.4) 0,
      rgba(0,0,0,0) 37%,
      rgba(0,0,0,0) 83%,
      rgba(0,0,0,0.06) 92%,
      rgba(0,0,0,0) 98%
    );
  background-image:
    linear-gradient(
      180deg,
      rgba(0,0,0,0.4) 0,
      rgba(0,0,0,0) 37%,
      rgba(0,0,0,0) 83%,
      rgba(0,0,0,0.06) 92%,
      rgba(0,0,0,0) 98%
    );
}
```

我们希望渐变从广告的最顶部一直延伸到底部，因此将角度设置为 180deg，即向下方向，或者说从 0 度的顶部顺时针旋转 180 度。带前缀语法的角度不同，为 270deg：在旧版本中，0 度指向右侧而非顶部，且角度测量为逆时针，而最终语法则为顺时针。

然后我们添加了 Photoshop 渐变中的所有颜色终止点。请注意，我们省略了渐变的终点，因为最后一个颜色终止点在 98%——该终止点之后的所有内容都将与该终止点的颜色相同（在此例中，为 0% 不透明度的黑色，即完全透明）。

## 带 SVG 的线性渐变

我们还需要为几个浏览器添加线性渐变。对于不支持渐变的 IE9，我们可以将 SVG 文件声明为背景图像。通过在 SVG 文件中创建渐变，并将该 SVG 声明为元素的背景图像，我们可以重现使用 CSS3 渐变实现的相同效果。

![](img/2b138c20966528ff3745bbe6412f8a7f_194_0.png)

**SVG**
SVG 是可缩放矢量图形（Scalable Vector Graphics）的缩写。它是一种基于 XML 的语言，用于通过一组元素定义矢量图形——就像在 HTML 中用于定义文档结构的元素一样。我们将在第 12 章中深入介绍 SVG，但目前我们只需浏览基础知识，因为我们要创建的只是一个简单的渐变。

SVG 文件听起来令人生畏，但用于创建渐变时却非常直接。以下是我们以 SVG 形式呈现的渐变：

```xml
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.0//EN"
"http://www.w3.org/TR/2001/REC-SVG-20010904/DTD/svg10.dtd">
<svg xmlns="http://www.w3.org/2000/svg"
xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1">
<title>Module Gradients</title>
<defs>
<linearGradient id="grad" x1="0" y1="0" x2="0" y2="100%">
<stop offset="0%" stop-opacity="0.3" stop-color="#000000" />
<stop offset="0.37" stop-opacity="0" stop-color="#000000" />
<stop offset="0.83" stop-opacity="0" stop-color="#000000" />
<stop offset="0.92" stop-opacity="0.06" stop-color="#000000" />
<stop offset="0.98" stop-opacity="0" stop-color="#000000" />
</linearGradient>
</defs>
<rect x="0" y="0" width="100%" height="100%"
style="fill:url(#grad)" />
</svg>
```

查看 SVG 文件，你会发现它与 CSS3 中线性渐变的语法非常相似。我们在 linearGradient 元素中声明渐变类型和方向，然后添加颜色终止点。与最旧的 WebKit 语法类似，方向是通过起始和结束坐标（从 x1, y1 到 x2, y2）来设置的。颜色终止点相当自解释，它们有一个介于 0 和 1 之间的 offset 来确定位置，以及一个 stop-color 来确定颜色。声明渐变后，我们还需要创建一个矩形（rect 元素），并使用 style 属性用我们的渐变填充它。

这样一来，我们就创建了一个小巧的渐变，但如何在网站上使用它呢？将 SVG 文件以 .svg 扩展名保存。然后在 CSS 中，像声明 JPEG、GIF 或 PNG 一样，使用相同的语法将 SVG 声明为背景图像：

```
.ad-ad3 {
  background-image: url("../images/gradient.svg");
}
```

SVG 背景应在 CSS3 渐变之前声明，因此同时支持两者的浏览器将使用后者。支持渐变的浏览器甚至足够智能，如果 SVG 在 CSS 中稍后被另一个 background-image 属性覆盖，则不会下载该 SVG。

我们的 CSS 线性渐变与 SVG 版本之间的主要区别在于，SVG 背景图像不会像 CSS 渐变那样默认占据容器的 100% 高度和宽度。要使 SVG 填充容器，请将 SVG 矩形的高度和宽度声明为 100%。

## 带 IE 筛选器的线性渐变

对于 IE 9 之前的版本，我们可以使用专有的 IE 筛选器语法来创建简单的渐变。IE 渐变筛选器不支持颜色终止点、渐变角度，或者（如我们稍后将看到的）径向渐变。你所能做的只是指定渐变是水平还是垂直，以及“终止”和“起始”颜色。

这相当基础，但如果你需要在这些旧版浏览器上使用渐变，它可以提供解决方案。

IE 的筛选器语法如下：

```
filter:progid:DXImageTransform.Microsoft.gradient(GradientType=0,
startColorstr='#COLOR', endColorstr='#COLOR'); /* IE6 & IE7 */
-ms-filter: "progid:DXImageTransform.Microsoft.gradient(GradientType=
0,startColorstr='#COLOR', endColorstr='#COLOR')"; /* IE8 */
```

GradientType 参数应设置为 1 表示水平渐变，或 0 表示垂直渐变。

由于我们用于广告块的渐变需要颜色终止点，因此我们将跳过使用 IE 筛选器。即使没有渐变，广告看起来也还可以，所以一切都好。

如前所述，IE 的筛选器可能会对性能产生重大影响，因此如果使用，请尽量少用。计算筛选器效果的显示需要处理时间，有些效果比其他效果更慢。我们不建议使用 Microsoft 筛选器：网站不需要在所有浏览器中都看起来一样。

## 行业工具

既然你已经了解如何创建线性渐变，并掌握了其晦涩语法的复杂之处，那么即使忘记刚才学到的语法细节也不必担心。有一些非常酷的工具可以帮助你创建线性渐变，而无需为旧语法和新语法重新编写代码。

John Allsop 的 CSS3 Sandbox¹ 是一款工具，可让你创建带有颜色终止点的渐变，并为径向渐变和线性渐变提供单独的选项卡。该工具仅使用十六进制颜色表示法创建渐变，但它确实提供可复制粘贴的代码，因此你可以复制代码，然后（如果你愿意）将十六进制颜色值切换为 RGBA 或 HSLA。

Damian Galarza 的 Gradient Generator² 支持颜色终止点和 RGB。它甚至允许你使用 HSL 颜色选择器设置颜色，但在代码中将其转换为 RGB。

它不提供 Alpha 透明度，但由于生成的代码是 RGB 格式，因此很容易更新。这个渐变生成器比 John Allsop 的工具更强大，但对新手来说可能有点令人不知所措。

## 径向渐变

径向渐变是圆形或椭圆形的渐变。颜色不是沿直线轴进行，而是从起始点向所有方向融合。要创建径向渐变，你需要定义渐变的中心、大小和形状，以及颜色终止点，就像我们为线性渐变所做的那样。颜色终止点从中心开始并向外延伸。与线性渐变类似，径向渐变在所有浏览器中都受支持（从 IE10 开始）。与线性渐变一样，它们可以在 SVG 中创建，以便为 IE9 提供支持。径向渐变在 IE8 及更早版本中完全不受支持——即使使用筛选器也不例外。

### W3C 语法

让我们从一个基本的圆形渐变开始，来说明标准语法：

```
background-image: radial-gradient(circle farthest-corner at center,
#FFF, #000);
```

这将产生如图 7.8 所示的渐变。我们将渐变形状声明为圆形：默认的径向渐变是一个椭圆，其高度和宽度与设置它的容器具有相同的宽高比，除非大小以不同比例的长度单位声明。我们将大小声明为 farthest-corner，这意味着渐变的终点位于距离渐变中心最远的角落。我们将渐变中心设置为包含块的中心，这是默认值。然后我们定义了白色和黑色两个颜色终止点。颜色终止点的声明方式与线性渐变相同。





![](img/2b138c20966528ff3745bbe6412f8a7f_198_0.png)

图 7.8. 居中的径向渐变

现在让我们来调整位置：

```
background-image: radial-gradient(circle farthest-corner at 30px 30px, #FFF, #000);
```

这会将渐变中心放置在距元素顶部 30 像素、距左侧 30 像素的位置，如图 7.9 所示。与 background-position 一样，你可以使用数值、百分比或关键字来设置渐变的位置。

![](img/2b138c20966528ff3745bbe6412f8a7f_198_1.png)

图 7.9. 位置偏离中心的径向渐变

现在让我们来看看形状和尺寸参数。形状可以取两个值之一：circle 或 ellipse，其中 ellipse 为默认值。

对于尺寸参数，你可以使用以下值之一（示例结果见图 7.10）：

- **最近边** 渐变的形状与盒子中靠近其中心的一边相交（对于圆形），或与靠近中心的垂直边和水平边都相交（对于椭圆）。它创建了四个关键字中最小的渐变。
- **最近角** 渐变的形状大小设置为从其中心开始正好与盒子最近的角相交。
- **最远边** 与 `closest-side` 类似，但形状的大小设置为与盒子中离其中心最远的一边相交——或者在椭圆的情况下，与最远的垂直边和水平边相交。
- **最远角** 渐变的形状大小设置为从其中心开始正好与盒子最远的角相交。它创建了四个关键字中最大的渐变。
- **长度值** 对于尺寸，我们本可以使用长度单位来代替上述四个关键字之一，百分比值支持用于椭圆声明，但不支持用于圆形。如果声明长度值，圆形渐变仅支持一个值；对于椭圆，长度单位需要同时声明水平和垂直半径，宽度在高度之前。

长度值或关键字决定了 100% 颜色终止点的位置。该颜色终止点之后的任何点都将与该颜色终止点的颜色相同。

![](img/2b138c20966528ff3745bbe6412f8a7f_200_0.png)

图 7.10. 径向渐变尺寸

颜色终止点语法与线性渐变相同：一个颜色值后跟可选的终止点位置。让我们来看最后一个示例：

```
background-image: radial-gradient(circle farthest-side at 30px 30px, #FFF, #000 30%, #FFF);
```

这将创建一个如图 7.11 所示的渐变。

![](img/2b138c20966528ff3745bbe6412f8a7f_200_1.png)

图 7.11. 具有修改后的尺寸和形状以及额外颜色终止点的径向渐变

## 带前缀的 WebKit 语法

要使用目前在 iOS 5.1 及以下、Android 4.3 及以下以及 BlackBerry 10 上的带前缀 WebKit 语法来创建图 7.11 中的示例，我们需要为值添加前缀并重新排序值的组成部分：

```
background-image: -webkit-radial-gradient(30px 30px,
circle farthest-side, #FFF, #000 30%, #FFF);
```

我们用 -webkit- 为属性值添加前缀。位置首先声明，不带 at 关键字。除此之外，带前缀的版本与不带前缀的语法类似。

## 制作我们自己的径向渐变

让我们运用所学知识，为 The HTML5 Herald 实现一个径向渐变。你可能没有注意到，但表单提交按钮的背景中有一个径向渐变。径向渐变的中心位于按钮区域之外，朝向左侧并稍微位于底部下方，如图 7.12 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_201_0.png)

图 7.12 The HTML5 Herald 注册表单按钮上的径向渐变

我们需要声明至少三个背景图像：一个用于 IE9 的 SVG 文件、用于移动 WebKit 的旧版 WebKit 语法，以及用于现代浏览器的不带前缀的版本：

```
input[type=submit] {
background-color: #333;
/* SVG for IE9 */
background-image: url(../images/button-gradient.svg);
/* prefixed for Android 4 to 4.3, Blackberry and UC Browser */
background-image: -webkit-radial-gradient(30% 120%, circle,
rgba(144,144,144,1) 0%,
rgba(72,72,72,1) 50%);
background-image: radial-gradient(circle at 30% 120%,
rgba(144, 144, 144, 1) 0%,
rgba(72,72,72,1) 50%);
}
```

圆的中心距左侧 30%，距顶部 120%，因此实际上位于容器底部边缘下方。我们为颜色 #484848（即 rgba(72,72,72)）和 #909090（即 rgba(144,144,144)）包含了两个颜色终止点。

以下是用作回退的 SVG 文件：

```
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.0//EN"
"http://www.w3.org/TR/2001/REC-SVG-20010904/DTD/svg10.dtd">
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="
http://www.w3.org/1999/xlink" version="1.1">
<title>Button Gradient</title>
<defs>
<radialGradient id="grad" cx="30%" cy="120%" fx="30%" fy="120%"
r="50%" gradientUnits="userSpaceOnUse">
<stop offset="0" stop-color="#990909" />
<stop offset="1" stop-color="#484848" />
</radialGradient>
</defs>
<rect x="0%" y="0%" width="100%" height="100%"
style="fill:url(#grad)" />
</svg>
```

语法相当说明性，但我们无论如何会在第 12 章介绍 SVG。请记住，你也可以利用 background-position 和 background-size 来进行设计。

## 重复渐变

有时你会发现自己想要创建一个在元素背景上重复的渐变图案。虽然可以通过重复背景图像（使用 background-repeat）来创建重复的线性渐变，但没有等效的方法可以轻松创建重复的径向渐变。幸运的是，CSS3 通过 repeating-linear-gradient 和 repeating-radial-gradient 语法来解决这个问题。带厂商前缀的 repeating-linear-gradient 语法在 Firefox 3.6+、Safari 5.0.3+、Chrome 10+ 和 Opera 11.10+ 中受支持，不带前缀的自 IE10、Firefox 16、Safari 6.1、iOS 7.1、Opera 12.1、Chrome 26（虽然可能有些古怪）甚至 Opera Mobile 12.1 起受支持。

就颜色终止点和角度而言，repeating-linear-gradient 和 repeating-radial-gradient 的语法与不重复的版本相同。

以下是只需几行 CSS 即可创建的示例：

```
.repeat_linear_1 {
 background-image:
 repeating-linear-gradient(to right,
 rgba(0,0,0,0.5) 10%,
 rgba(0,0,0,0.1) 30%);
}
.repeat_radial_2 {
 background-image:
 repeating-radial-gradient(circle at top left,
 rgba(0,0,0,0.9),
 rgba(0,0,0,0.1) 10%,
 rgba(0,0,0,0.5) 20%);
}
.multiple_gradients_3 {
 background-image:
 repeating-linear-gradient(to right,
 rgba(0,0,0,0.5) 10%,
 rgba(0,0,0,0.1) 30%),
 repeating-radial-gradient(circle at top left,
 rgba(0,0,0,0.9),
 rgba(0,0,0,0.1) 10%,
 rgba(0,0,0,0.5) 20%);
}
```

生成的渐变如图 7.13 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_204_0.png)

图 7.13. 重复渐变的几个示例

需要记住的重要区别是，在重复渐变中，颜色终止点的位置值很重要。在常规渐变中，最后一个颜色终止点位置仅仅是颜色过渡的终点。在重复渐变中，第一个颜色终止点是渐变的开始，最后一个颜色终止点位置是渐变的结束：它从该位置的第一个颜色终止点开始重复。在我们的示例中，两个颜色终止点分别位于 10% 和 30%。这意味着渐变将重复五次，因为每个占包含对象宽度的 20%（30% - 10% = 20%）。在我们的径向示例中，第一个颜色终止点没有位置，因此默认为 0%。

## 多个背景图像

你可能已经注意到，我们带有线性渐变的广告还不完整：我们缺少自行车。在 CSS3 之前，添加自行车需要在标记中放置一个额外的元素来包含新的背景图像。在 CSS3 中，不需要为每个背景图像包含一个元素；它为我们提供了向任何元素（甚至伪元素）添加多个背景图像的能力。

要理解多个背景图像，你需要了解各种背景属性的语法和值。无论你有一个背景图像还是多个，所有背景属性（包括 background-image 和简写属性 background）的值语法都是相同的。要为多个背景图像声明，只需用逗号分隔各个图像的值即可。例如：



background-image:
url(firstImage.jpg),
url(secondImage.gif),
url(thirdImage.png);

如果您使用简写的 background 属性，效果也是一样的：

```
background:
url(firstImage.jpg) no-repeat 0 0,
url(secondImage.gif) no-repeat 100% 0,
url(thirdImage.png) no-repeat 50% 0;
```

背景图像是一层一层叠加的，第一个声明位于最上方，仿佛它具有更高的 z-index。声明中的最后一张图像会被绘制在它前面的所有图像之下，仿佛它具有较低的 z-index。基本上，可以将图像视为按相反顺序堆叠，即最后一张图像先被绘制，而每张之前的图像则绘制在其之上。

IE8 不支持多个背景图像。如果您仍在支持 IE8，请在多个背景图像声明之前声明一个单一的背景图像。

如果您想要声明背景颜色（您应该这样做，尤其是在深色背景图像上使用浅色文本时），请将其声明在最后。使用 background-color 属性单独声明通常更简单、更易读。

提醒一下，简写的 background 属性是八个详细背景属性的简写。如果您使用简写，则声明中省略的任何详细背景属性值都将默认为该详细属性的默认（或初始）值。各种背景属性的默认值列出如下：

- background-color: transparent;
- background-image: none;
- background-position: 0 0;
- background-size: auto;
- background-repeat: repeat;
- background-clip: border-box;
- background-origin: padding-box;
- background-attachment: scroll;

我们注册表单的标题有两个背景图像。在这种情况下，我们本可以附加一张超宽图像，横跨整个表单，但没有必要！使用多个背景图像，CSS3 允许我们附加两张独立的小图像，或使用不同的背景位置将单个图像精灵附加两次。当然，这可以节省带宽，但如果标题需要拉伸，这也很有帮助；单张图像无法适应不同大小的元素。这次，我们将使用 background 简写：

```
background:
url(".../images/bg-formtitle-left.png") left 13px no-repeat,
url(".../images/bg-formtitle-right.png") right 13px no-repeat;
```

## 使用简写

在支持所有可用背景属性和简写的浏览器中，以下两条语句是等价的：

```
div {
background: url("tile.png") no-repeat scroll center
bottom / cover rgba(0, 0, 0, 0.2);
}
```

```
div {
background-color: rgba(0,0,0,0.2);
background-position: 50% 100%;
background-size: cover;
background-repeat: no-repeat;
background-clip: border-box;
background-origin: padding-box;
background-attachment: scroll;
background-image: url(form.png);
}
```

如果您声明了简写，请记住所有省略的属性都会重置为各详细属性的默认值。在同时使用简写和属性覆盖时，请记住要在详细属性之前声明简写。

## IE8 中的多个背景图像

如果您仍需要支持不支持多个背景图像的 IE8，可以利用生成的内容来访问三个钩子，用于单个背景图像：向元素添加单个背景图像，以及 :before 内容和 :after 内容，如下所示：

```
div {
position: relative;
background: url(secondImage.gif) no-repeat 100% 0;
}
div:before, div:after {
position: absolute;
top: 0; left: 0; right: 0; bottom: 0;
content: '';
}
div:after { background: url(firstImage.jpg) no-repeat 0 0; }
div:before { background: url(thirdImage.png) no-repeat 50% 0; }
```

请记住使用单冒号表示法，因为 IE8 不理解双冒号表示法。

## 背景大小

background-size 属性允许您指定背景图像的大小。在简写的 background 声明中，通过在背景位置后添加斜杠（/）来包含 background-size。这种语法对许多人来说很令人困惑。因此，许多开发者改为将 background-size 属性作为单独的声明使用。background-size 的支持相当普遍，从 IE9 开始，且从 Firefox 4 和 Android 3 开始不需要前缀。

background-size 的值可以是长度、百分比，或关键字 cover、contain 或 auto 之一，auto 为默认值。

如果您只包含一个长度或百分比值，它将定义图像的宽度，高度将设置为保持图像的宽高比。如果您希望根据图像的高度来设置大小，请使用两个值，第一个（即宽度）为 auto，第二个为高度偏好，因为第一个值是宽度，第二个值是高度。如果您有多个背景图像，请用逗号分隔每个图像的大小。

这两行的含义相同：

```
background-size: 100px auto, auto auto;
background-size: 100px, auto;
```

与所有背景属性一样，请使用逗号分隔每个声明图像的值。如果您只包含一个大小，则所有背景图像都将为该大小。如果我们想让自行车非常大，可以声明：

```
background-size: 100px auto, cover;
```

默认情况下，背景图像的大小即为图像的实际大小。有时图像比其容器稍小或稍大。您可以以像素（如所示）或百分比定义背景图像的大小，也可以使用 contain 或 cover 关键字。

contain 值会在保持宽高比的同时缩放图像，这可能会留下未覆盖的空间。cover 值会缩放图像以完全覆盖元素，同时也保持图像的宽高比。如果背景图像的宽高比与元素不同，这可能会导致图像被裁剪。

> ### 背景图像性能
> 
> 就性能而言，如果可能，最好将 auto 与 background-size 属性一起使用，尤其是在进行动画时。所有其他值都需要对图像进行两次解码，其中 cover 耗时最长且占用 CPU 最多。

## 使用 HiDPI 设备

background-size 属性对于像素密度不同的设备非常有用，例如许多移动设备和 Apple 笔记本电脑等 HiDPI 设备，它们的像素密度比普通廉价笔记本电脑或显示器高四倍。为了防止为旧设备设计的页面看起来太小，这些 HiDPI 设备上的浏览器表现得好像它们拥有普通显示屏一样。例如，iPhone 5 的屏幕分辨率为 640x960，但表现得好像它拥有 320x480 的显示屏。在这台设备上，CSS 中的每个像素对应四个屏幕像素。图像会被放大以补偿，但这意味着它们有时看起来会比显示的文本粗糙一些。

为解决这个问题，您可以向 HiDPI 设备提供更高分辨率的图像。例如，如果我们要为 iPad 提供一张自行车的高分辨率图像，它的尺寸将是 744x90px 而不是 372x45px。但是，我们实际上并不希望它大两倍！我们只希望它占用 37x45px 的空间。我们可以使用 background-size 来确保高分辨率图像仍然占用适当的空间：

```
background-size: 37px 45px, cover;
```

在这种情况下，您可以使用媒体查询根据视口大小和像素密度定义哪个设备接收什么，使用 min-resolution 替代 min-device-pixel-ratio：

```
<link rel="stylesheet" media="screen and (max-device-width: 520px) and (min-resolution: 2dppx)" />
```

## 背景知识

CSS3 背景和渐变就介绍到这里。在下一章中，我们将探讨变换、动画和过渡。这些功能允许您为页面添加动态效果和动作，而无需依赖占用带宽和处理器的 JavaScript。





# Chapter 8

## CSS3 变换与过渡

我们的页面相当静态。实际上，它完全是静态的。在第 4 章中，我们学习了如何使用 :invalid 和 :valid 伪类根据表单的状态来改变其外观。但是，真正移动元素呢？改变元素的外观，例如旋转或倾斜它们呢？

多年来，以角度显示文本的唯一方法是使用图像编辑程序创建的文本图像，而动画的唯一方法是使用 JavaScript 改变定位。这远非理想。CSS3 登场了：无需一行 JavaScript 或一张 JPEG，你就可以轻松地倾斜、缩放、移动甚至翻转元素。

让我们看看如何实现。

## 变换

CSS3 transform 属性允许你平移、旋转、缩放和/或倾斜页面上的任何元素。虽然其中一些效果使用先前存在的 CSS 功能（例如使用相对定位和绝对定位进行平移）是可能的，但 CSS3 对元素外观的许多其他方面提供了前所未有的控制。

我们可以使用**变换函数**来操纵元素的外观。transform 属性的值是一个或多个变换函数（由空格分隔），它们将按提供的顺序应用。在本书中，我们将介绍所有二维变换函数。所有现代浏览器（从 IE10 和 Android 3 开始）也支持在 3D 空间中转换元素，但 3D 变换超出了本书的范围。

为了说明变换的工作原理，我们将使用 _The HTML5 Herald_ 中的另一个广告块，如图 8.1 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_212_0.png)

图 8.1. 此块将用于说明 CSS3 变换

### 平移

平移函数允许你将元素向左、向右、向上或向下移动。这些函数的行为类似于 `position: relative`；在声明 top 和 left 时，沿 x 轴和 y 轴上下或左右移动元素。当你使用平移函数时，你正在移动元素而不影响文档流。与 `position: relative` 不同，后者允许你根据元素的当前位置或父元素或其他祖先元素来定位元素，而平移后的元素只能相对于其当前位置移动。

`translate(x,y)` 函数将元素从左侧移动 x，从顶部移动 y：

```
transform: translate(45px, -45px);
```

> ### 变换与旧版浏览器
> 
> 变换需要为 IE9、Android 4.4.3 及以下版本、iOS8 和 Blackberry 10 添加浏览器前缀。为了使上述代码在 IE9 和旧版移动 WebKit 浏览器中工作，你需要包含以下内容：

```
-webkit-transform: translate(45px, -45px); /* iOS8, Android
<= 4.4.3, BB10 */
-ms-transform: translate(45px, -45px); /* IE 9 only */
transform: translate(45px, -45px);
```

如果你只想垂直或水平移动元素，可以分别使用 translateX 或 translateY 函数。要沿 x 轴向右移动 45px，请包含：

```
transform: translateX(45px);
```

要沿 y 轴向上移动 30px，请包含：

```
transform: translateY(-30px);
```

对于我们的广告，我们希望当用户将鼠标悬停在单词“dukes”上时将其向右移动，仿佛被我们留着胡子的拳击手打了一拳一样。在标记中，我们有：

```
<h1>Put your <span>dukes</span> up, sire!</h1>
```

每当用户将鼠标悬停在 h1 上时，我们都应用该样式。这样比仅在悬停在 span 本身上时触发效果更容易被意外发现：

```
.ad-ad2 h1:hover span {
    color: #494848;
    transform: translateX(40px);
}
```

等等——这不起作用。怎么回事？

变换不适用于内联元素。但这很容易修复。我们只需给 span 添加 display: inline-block;：

```
.ad-ad2 h1 span {
 font-size: 30px;
 color: #999999;
 display: inline-block;
}
```

结果如图 8.2 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_214_0.png)

图 8.2. 我们平移变换的结果

不错，但我们还可以做得更好！让我们看看如何缩放文本使其变大。

### 缩放

scale(x,y) 函数按定义的系数先水平后垂直缩放元素。如果只提供一个值，它将同时用于 x 和 y 值，在保持原始宽高比的同时放大或缩小你的元素或伪元素。例如，scale(1) 会使元素保持原有大小，scale(2) 会使其比例加倍，scale(0.5) 会使其减半，以此类推。提供不同的值会扭曲元素，正如你所期望的那样：

```
transform: scale(1.5, 0.25);
```

与 translate 类似，你也可以使用 scaleX(x) 或 scaleY(y) 函数。这些函数将分别仅缩放水平尺寸或仅缩放垂直尺寸。

缩放后的元素将从其中心向外扩展或向内收缩；换句话说，随着元素尺寸的变化，其中心将保持在同一位置。要更改此默认行为，你可以包含 transform-origin 属性，我们稍后将介绍。

让我们给我们的 span 添加一个缩放变换：

```
.ad-ad2 h1:hover span {
    color: #484848;
    transform: translateX(40px) scale(1.5);
}
```

请注意，你不应该重新声明 transform：由于级联，第二个 transform 会覆盖第一个。要声明多个变换，请提供一个由空格分隔的变换函数列表。我们只需将缩放添加到该空格分隔列表的末尾。

还值得记住的是，缩放与平移一样，不会影响文档流。这意味着如果你缩放 inline-block 元素，周围的文本将无法通过重流来适应它。图 8.3 显示了这可能成为问题的示例。在出现此问题的情况下，你可以考虑调整元素的 height、width 或 font-size，而不是使用 scale() 变换。更改这些属性将改变浏览器分配给元素的空间，但也会引起重流，重新计算文档中的元素以重新渲染页面的部分或全部。变换不会引起重流。

![](img/2b138c20966528ff3745bbe6412f8a7f_215_0.png)

图 8.3. 在内联文本上使用 scale 函数可能会产生不想要的结果

在我们的示例中，我们希望文本从广告中“弹出”而不重流周围的文本，因此 scale 正好满足我们的需求。图 8.4 显示了在现有平移基础上添加缩放后的悬停状态是什么样子。

![](img/2b138c20966528ff3745bbe6412f8a7f_216_0.png)

图 8.4. 我们的广告现在很有冲击力

看起来不错，但还有更多内容要添加。

### 旋转

rotate() 函数按指定的角度值围绕原点旋转元素。与 scale 类似，默认情况下原点是元素的中心。通常，角度以度为单位声明，正度顺时针移动，负度逆时针移动。除了度之外，值还可以以梯度、弧度或转为单位提供，但我们将坚持使用度。

让我们给我们的“dukes”添加一个旋转变换：

```
.ad-ad2 h1:hover span {
    color: #484848;
    transform: rotate(10deg) translateX(40px) scale(1.5);
}
```

我们将 span 顺时针旋转十度——增加了文本刚被重重一击的效果。我们在 translate 之前声明旋转，以便先应用旋转——请记住，变换按提供的顺序应用。在这种情况下，span 将旋转 10 度，然后沿旋转后的 x 轴移动 40px。

最终变换后的文本如图 8.5 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_217_0.png)

图 8.5. 我们的文本现在已被平移、缩放和旋转——这真是一记重拳！

还有一种变换我们尚未介绍。它不会在 _The HTML5 Herald_ 中使用，但我们还是来看看吧。

### 倾斜

skew(x,y) 函数指定沿 x 轴和 y 轴的倾斜。正如你所期望的，x 指定 x 轴上的倾斜，y 指定 y 轴上的倾斜。如果省略第二个参数，倾斜将仅发生在 x 轴上：

```
transform: skew(15deg, 4deg);
```

例如，将这些样式应用于标题，将产生图 8.6 所示的倾斜。

![](img/2b138c20966528ff3745bbe6412f8a7f_217_1.png)

图 8.6. 应用了倾斜变换的文本

与 translate 和 scale 类似，倾斜变换也有轴特定版本：skewX() 和 skewY()。

### 更改变换的原点

正如我们之前暗示的，你可以控制应用变换的原点。这是通过 transform-origin 属性完成的。它与 background-position 属性具有相同的语法，默认值为对象的中心（因此缩放和旋转默认将围绕盒子的中心进行）。





假设你正在转换一个圆。因为默认的 `transform-origin` 是圆的中心，对圆应用 `rotate()` 转换不会产生可见效果——旋转 90 度的圆看起来与旋转前完全一样。绕其中心旋转 180 度的椭圆看起来也与倒转前相同。但是，如果你将圆或椭圆的 `transform-origin` 设置为 10% 10% 或 top center，你就会注意到旋转，如图 8.7 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_218_0.png)

图 8.7 如果 `transform-origin` 设置为非默认的 50% 50% 以外的值，旋转椭圆会更加明显

`transform-origin` 属性的浏览器支持与 `transform` 相同——当 `transform` 属性需要前缀时，也需要前缀：

```
transform-origin: 0 0;
```

## 仔细选择顺序

`transform` 函数的顺序很重要：如果在平移之前旋转，你的平移方向将沿着旋转后的轴。图 8.8 中最右侧的正方形先平移后旋转，使用 `transform: translateX(200px) rotate(135deg)`；最左侧的正方形先旋转，然后沿着新旋转后的轴平移：`transform: rotate(135deg) translateX(200px);`。

![](img/2b138c20966528ff3745bbe6412f8a7f_219_0.png)

图 8.8. transform 函数的顺序会产生不同的效果

## 对 Internet Explorer 8 及更早版本的支持

虽然 IE 9 之前的版本不支持 CSS3 转换，但你可以使用其他 CSS 属性（包括滤镜）来模拟这些效果。要模拟平移，请使用 position: relative 以及 top 和 left 值：

```
.translate {
    position: relative;
    top: 200px;
    left: 200px;
}
```

你也可以通过更改元素的宽度和高度，或更改 font-size 来缩放元素。但是请记住，虽然转换后的元素仍然占据缩放前的空间，但更改宽度、高度或 font-size 会改变为元素分配的空间，并可能影响布局。

你可以在较旧版本的 Internet Explorer 中使用滤镜来旋转元素，但效果很差且性能不佳：

```
.rotate {
transform: rotate(15deg);
filter: progid:DXImageTransform.Microsoft.Matrix(
sizingMethod='auto expand', M11=0.9659258262890683,
M12=-0.25881904510252074, M21=0.25881904510252074,
M22=0.9659258262890683);
-ms-filter: "progid:DXImageTransform.Microsoft.Matrix(
M11=0.9659258262890683, M12=-0.25881904510252074,
M21=0.25881904510252074, M22=0.9659258262890683,
sizingMethod='auto expand' ");
zoom: 1;
}
```

这里不值得深入探讨此滤镜的语法。如果你想在 Internet Explorer 中旋转元素，请访问 http://www.useragentman.com/IETransformsTranslator/ 获取给定转换的跨浏览器代码。只需编辑原始转换表达式；旧版 IE 将相应更新。此页面提供过时的转换声明，但 IE 滤镜是准确的。

## 过渡

使用 JavaScript 制作动画当然已经可以实现一段时间了，但原生 CSS 过渡通常需要较少的客户端处理，因此通常看起来更流畅。在计算能力有限的移动设备上，这可能是救命稻草。

让功能在 IE9 中工作虽然很有趣，但现在是时候再次抛弃该浏览器了。IE10 和所有其他浏览器都支持 CSS 过渡，而过渡是 UI 增强，并且可以优雅降级，因此我们无需担心过时的 IE 浏览器。

过渡允许 CSS 属性的值随时间变化，本质上提供简单的动画。例如，如果链接在悬停时改变颜色，你可以让它逐渐从一种颜色淡入淡出到另一种颜色，而不是突然改变。两者都是过渡，但使用 CSS transition 属性，颜色过渡可以是渐进的。如果浏览器不支持过渡，变化将是即时的而不是渐进的，这也没问题且可访问。

我们可以对刚才看到的任何转换进行动画处理，使我们的页面感觉更加动态。

CSS 过渡与元素上的常规样式一起声明。每当目标属性发生变化时，浏览器都会应用过渡，使变化变得渐进。通常，变化是由于应用于悬停状态的不同样式引起的；但是，如果相关属性是通过添加类或以其他方式使用 JavaScript 更改状态来更改的，过渡同样有效。这很重要：你不需要在 JavaScript 中编写动画，只需切换属性值，然后依赖浏览器完成所有繁重工作。

以下是仅使用 CSS 创建简单过渡的步骤：

- 1. 在默认样式声明中声明元素的原始状态。
- 2. 声明过渡元素的最终状态；例如，:hover 状态。
- 3. 在默认样式声明中使用过渡属性包含过渡函数，包括：`transition-property`、`transition-duration`、`transition-timing-function` 和 `transition-delay`。我们将很快介绍每个属性及其工作原理。

需要注意的是，过渡是在默认或原始状态中声明的。-webkit- 厂商前缀仍然需要用于较旧的移动设备，包括 iOS 6.1、BlackBerry 10、Android 4.3 和 Android 版 UC 浏览器。所有其他浏览器，包括 IE10 和 Android 4.4 浏览器都支持无前缀语法。

这可能有点难以理解，所以让我们来回顾一下各种过渡属性。在介绍过程中，我们将把过渡应用到上一节中添加到广告中的转换上，以便当悬停时，单词“dukes”能够平滑地移动到其新位置。

### transition-property

`transition-property` 属性定义了元素中应进行过渡的 CSS 属性，`all`（所有属性）为默认值。

任何从一个值变化到另一个值且可以找到有效中点的属性都可以进行过渡。例如，在从 1px 红色边框过渡到 15px 蓝色边框时，我们会过渡边框的颜色和宽度。1px 和 15px 的中点很明显（8px），因此我们知道这是一个可过渡的属性值。红色和蓝色之间的中点可能不明显，但浏览器会将命名颜色转换为数值，这些数值有中点。如果 border-style 被声明为从 solid 变为 dashed，那将不是可过渡的属性，因为这些关键字之间没有中点。

包括前状态和后状态很重要。例如，要从直角过渡到圆角，请将原始状态设置为 border-radius: 0；

此“如果存在有效中点，则可以过渡”规则的例外是 visibility：虽然 visible 和 hidden 值之间没有有效中点，但在过渡时，值会在过渡的终点处更改。可动画属性列表可在 https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animated_properties 上找到。

你可以向 transition-property 声明提供任意数量的 CSS 属性，用逗号分隔。或者，你可以使用关键字 all 来指示每个受支持的属性在过渡时都应进行动画处理。

在我们的广告中，我们将把过渡应用到 transform 属性上：

```
.ad-ad2 h1 span {
	transition-property: transform;
}
```

### 支持旧版浏览器

要支持旧版 WebKit 浏览器，你需要为所有过渡属性添加 -webkit- 前缀。你可能还需要指定属性的 -webkit- 前缀形式。例如，在仅理解 -webkit-transform 的浏览器中，你无法对 transform 进行动画处理：

```
.ad-ad2 h1 span {
	-webkit-transition-property: -webkit-transform;
	transition-property: transform;
}
```

为所有过渡属性（而不仅仅是 transition-property 属性）添加 -webkit- 前缀。无需包含 -ms-transform；al-



虽然 IE9 理解带前缀的变换，但它不理解过渡。
IE9 会获得变换后的外观，但不会在过渡到新值时对其进行动画处理。

随着新属性获得浏览器过渡支持，要小心你为 `transition-property` 指定的值：你编写页面时不支持动画的属性，将来可能会支持，因此在指定属性时要有选择性，只有当你确实想要对每个属性都进行动画处理时，才使用或默认使用 all。如果你想对多个属性（但不是所有属性）进行过渡，请用逗号分隔它们：

```
.foo {
	transition-property: transform, color;
}
```

`transition-property` 属性本身没有任何效果；这是因为我们还需要指定过渡的持续时间。

## transition-duration 属性

`transition-duration` 属性设置过渡需要多长时间：即从默认状态到过渡状态所需的时间。你可以使用秒（s）或毫秒（ms）来指定。我们希望动画比较快，因此将指定 0.2 秒（0.2s），即 200 毫秒（200ms）：

```
transition-duration: 0.2s;
```

200ms 通常被认为是过渡的最佳时间：任何更慢的速度都会让网站显得缓慢，并将人们本不希望关注的注意力吸引到本应是微妙的效果上。任何更快的速度可能过于微妙。

应用这些样式后，我们的 span 在悬停时会进行过渡。请注意，默认情况下，“反向”过渡也会在相同的持续时间内发生——元素会返回到其先前的位置。

## 自动优雅降级

虽然所有现代浏览器都支持过渡，但由于过渡是与正在更改的属性分别声明的，因此这些更改在不支持过渡的旧浏览器中仍然可见。这些浏览器仍然会应用 :hover（或其他）状态，只是更改会立即发生，而不是随时间过渡。

## transition-timing-function 属性

transition-timing-function 让你以更细致的方式控制过渡的节奏。你希望动画开始时缓慢然后变快，开始时快然后结束时慢，以均匀的速度推进，还是其他变化？

最常见的计时函数包括关键字 ease、linear、ease-in、ease-out 或 ease-in-out。默认的 ease 开始时缓慢，然后加速，最后慢慢结束。ease-in-out 与 ease 类似，但在开始时加速更剧烈。linear 创建一个以恒定速度动画的过渡。ease-in 创建一个开始时缓慢但逐渐加速，然后突然停止的过渡。相反，ease-out 开始时全速，然后在接近过渡结束时逐渐减速。熟悉它的最佳方法是尝试并全部试用。通常，其中一种会感觉适合你想要创建的效果。在测试计时函数时，设置一个相对较长的 transition-duration 很有帮助——如果太快，你可能分不出区别。

你还可以通过定义自己的 cubic-bezier 函数来更精确地描述计时函数。它接受四个数值参数；例如，linear 与 cubic-bezier(0, 0, 1, 1) 相同。如果你学习过六年微积分，编写三次贝塞尔函数的方法可能说得通；否则，你可能会想坚持使用五种基本计时函数之一。你还可以查看允许你尝试不同值的在线工具，例如 http://cubic-bezier.com/，它让你将常见关键字相互比较，或与你自己的三次贝塞尔函数进行比较。另一个文档 http://estelle.github.io/animation/files/cubicbezierprint.html 允许你设置计时函数和时间来观察它，直观地展示贝塞尔曲线的工作原理。

除了预定义的计时函数和开发者定义的三次贝塞尔函数之外，你还可以将过渡划分为等距步骤。使用 steps 函数，你定义步骤数量以及 start 或 end 方向，其中第一步发生在动画开始时，或最后一步发生在动画结束时。例如，steps(5, start) 会跳过 0%、20%、40%、60% 和 80% 的等距步骤，而 steps(5, end) 会跳过 20%、40%、60%、80% 和 100% 的等距步骤。我们将在本章后面使用 CSS 动画为自行车制作动画时，使用 steps(n, end) 计时函数。

对于我们的过渡，我们将使用 ease-out：

```
transition-timing-function: ease-out;
```

这使得过渡开始时很快，随着进展变慢。当然，在 0.2 秒的持续时间内，差别几乎难以察觉。

## transition-delay 属性

最后，通过使用 transition-delay 属性，可以在过渡开始前引入延迟。通常过渡会立即开始，因此默认值为 0。包括毫秒（ms）或秒（s）的数量来延迟过渡。我们不希望过渡立即开始，因为如果用户在文档的一个部分到另一个部分的过程中不小心鼠标经过我们的广告，这可能是糟糕的用户体验。50ms 的延迟足以等待，以确保他们是故意悬停在我们的广告上：

```
-webkit-transition-delay: 50ms;
transition-delay: 50ms;
```

![](img/2b138c20966528ff3745bbe6412f8a7f_225_0.png)

## transition 简写属性

有四个过渡属性和一个厂商前缀，你可能最终需要为单个过渡编写八行 CSS。幸运的是，与 border 等其他属性一样，有一个可用的简写。transition 属性是刚才描述的四个过渡属性的简写。

让我们再看看目前为止的过渡：

```
.ad-ad2 h1 span {
    transition-property: transform;
    transition-duration: 0.2s;
    transition-timing-function: ease-out;
    transition-delay: 50ms;
}
```

现在让我们将所有这些值合并为一个简写声明：

```
.ad-ad2 h1 span {
    transition: transform 0.2s ease-out 50ms;
}
```

请注意，简写语法中的属性可以按任何顺序排列，但是，如果包含延迟，则也必须包含持续时间，且持续时间必须在延迟之前。

## 多个过渡

过渡属性允许在一次调用中进行多个过渡。例如，如果我们想在更改旋转和大小的同时更改颜色，我们可以。

假设我们不仅要过渡旋转，还要过渡文本的颜色属性。我们必须首先在过渡样式声明中包含颜色属性，然后要么在 transition-property 值列表中添加颜色属性，要么使用关键字 all：

```
transition-property: transform, color;
transition-duration: 0.2s;
transition-timing-function: ease-out;
transition-delay: 50ms;
```

如果你希望属性以不同速率过渡，或者你只想让少数几个属性具有过渡效果，请将它们作为逗号分隔的列表包含，每个属性至少包含 transition-property 和 transition-duration。只需在逗号分隔的列表中包含每个值，并使用与 transition-property 相同的顺序，适用于所有长形式过渡属性声明：

```
transition-property: transform, color;
transition-duration: 0.2s, 0.1s;
transition-timing-function: ease-out, linear;
transition-delay: 50ms;
```

这些属性将对 transform 应用 0.2 秒的 ease-out 过渡，但对 color 应用 0.1 秒的 linear 过渡。两者在过渡开始前都有 50ms 的延迟。

你还可以使用简写来指定不同持续时间、延迟和计时函数的多个过渡。在这种情况下，为每个过渡指定所有过渡值作为简写，并用逗号分隔每个属性的过渡：

```
transition: transform 0.2s ease-out 50ms, color 0.1s linear 50ms;
```

如果你希望两个属性以相同的速率和延迟更改，可以同时包含两个属性名称——或者，既然你正在过渡悬停状态中列出的所有属性，你可以使用 all 关键字。

使用 all 关键字时，所有属性以相同的速率、速度和延迟进行过渡：

```
transition: all 0.2s ease-out 50ms;
```

我们如何知道过渡何时结束？transitionend 事件——在较旧的移动浏览器中带前缀并采用驼峰命名为 webkitTransitionEnd——在 CSS 过渡在两个方向上完成时触发。该事件对每个已完成的转换属性在每个方向上触发一次。在过渡未能完成的情况下，例如如果你在上面的示例中在 250ms 过渡结束前移出鼠标，它不会在只部分移动并开始更改颜色时触发，但会在返回到原始默认状态时触发。如果有多个属性正在过渡，transitionend 事件会多次触发。在我们的情况中，当 color 和 transform 都达到它们的



过渡状态，以及当颜色和变换返回到原始状态时再过渡两次。

## Animations

过渡会随时间对元素进行动画处理；然而，它们的功能是有限的。你可以定义起始状态和结束状态，但对任何中间状态都没有精细控制。**CSS 动画**与过渡不同，允许你通过关键帧控制动画的每一步。

如果你曾使用过 Flash，很可能对关键帧的概念非常熟悉；如果没有，也不用担心，这相当简单。**关键帧**是一个快照，用于定义任何平滑过渡的起点或终点。使用 CSS 过渡时，我们基本上只能定义第一个和最后一个关键帧。CSS 动画允许我们在中间添加任意数量的关键帧，以更复杂的方式引导动画。

所有现代浏览器都支持 CSS 动画，从 IE10 开始，不过在 iOS8、Android 4.4.3 和 BlackBerry 10 中我们仍然需要 `-webkit-` 前缀。IE10 不需要前缀。Firefox 16、Chrome 39 和 Opera 26 已不再需要 CSS 动画的前缀。

许多移动设备缺乏强大的处理器，这使得 CSS 动画成为笨重、耗 CPU 的 JavaScript 动画的绝佳替代方案。通常，在移动环境中，最好使用 CSS 处理简单的状态变化。但对于复杂的有状态 UI，使用 JavaScript 仍然更好，在这种情况下，你可能会想使用 JavaScript 动画库来帮助提升可管理性和性能。

我们在 *Herald* 中确实有一个微妙的动画，因此我们将使用 CSS 来制作动画。

## Keyframes

要在 CSS 中为元素制作动画，你首先需要创建一个命名的动画，然后将其附加到该元素的属性声明块中的元素上。动画本身不执行任何操作；要为元素制作动画，你需要将动画与该元素关联起来。

要创建动画，请对 IE10+ 和 FF16+ 使用 `@keyframes` 规则。对于所有 WebKit 实现，请包含 `@-webkit-keyframes`，后跟你选择的名称，该名称将作为动画的标识符。然后，你可以指定你的关键帧。

对于名为 myAnimation 的动画，@keyframes 规则如下所示：

```css
@-webkit-keyframes myAnimation {
/* put animation keyframes here */
}
@keyframes myAnimation {
/* put animation keyframes here */
}
```

不要给动画名称加引号。

每个关键帧看起来像是它自己的嵌套 CSS 声明块。不过，你不是使用传统的选择器，而是使用百分比值，或逗号分隔的百分比值列表。有两个关键字——from 和 to——分别计算为 0% 和 100%。这些值指定每个关键帧在动画中的位置。

在每个关键帧中，包含你想要动画化的属性，以及动画值。这些值将由浏览器的动画引擎在每个关键帧之间平滑插值。

关键帧可以按任何顺序指定；是百分比值而非声明的顺序决定了动画中关键帧的序列。

以下是几个简单的动画示例：

```css
@keyframes moveRight {
from {
transform: translateX(-50%);
}
to {
transform: translateX(50%);
}
}
@keyframes appearDisappear {
0%, 100% {
opacity: 0;
}
20%, 80% {
  opacity: 1;
}
}
@keyframes bgMove {
  100% {
    background-position: 120% 0;
  }
}
```

第二个动画值得额外注意：我们对 0% 和 100% 应用了相同的样式，对 20% 和 80% 也应用了相同的样式。在这种情况下，这意味着元素将开始时不可见（opacity: 0;），在持续时间的 20% 处淡入可见，保持可见直到 80%，然后淡出。

我们已经创建了三个动画，但文档中目前还没有任何内容会动画化。元素至少必须有一个动画名称才能有动画，并且还必须声明持续时间才能让动画可感知。一旦我们定义了关键帧动画，下一步就是使用各种动画属性将其应用到一个或多个元素上。

## Animation Properties

动画属性如下，请记住，由于 WebKit 浏览器仍然需要 -webkit- 前缀，因此每个属性都需要两个声明：

### animation-name

此属性用于将动画（之前使用 @keyframes 语法定义）附加到元素上：

```
animation-name: appearDisappear;
```

请注意，无论是在属性值还是 @keyframes 规则中，都不应给动画名称加引号，因为规范规定名称是标识符而非字符串，因此浏览器不支持带引号的动画名称。

### animation-duration

animation-duration 属性定义动画完成一次迭代（从头到尾，从 0% 到 100%）所需的时间长度（以秒或毫秒为单位）：

```
animation-duration: 300ms;
```

虽然 animation-name 是创建动画所需的唯一动画属性，但 animation-duration 应被视为为元素制作动画所必需的属性。如果不声明持续时间，它将默认为 0s，这不可感知，但仍会触发 animationstart 和 animationend 事件。其他动画属性虽然能让你更好地控制动画，但都是可选的。

### animation-timing-function

与 transition-timing-function 属性类似，animation-timing-function 决定动画在持续时间内如何进展。选项与 transition-timing-function 相同：ease、linear、ease-in、ease-out、ease-in-out、开发者定义的 cubic-bezier( ) 函数、step-start、step-end，或使用 steps(number, direction) 函数的开发者定义的步数：

```
animation-timing-function: linear;
```

右侧广告中的自行车在支持动画的浏览器中进行了动画处理。自行车是一张背景图片，虽然背景图片本身无法动画化，但 background-position 可以。我们创建了一个包含四张图片的精灵图，描绘了我们剪影男人踩踏的动作，如图 8.9 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_231_0.png)

图 8.9. 我们将用来创建动画的精灵图片

为了让他看起来像是在踩踏前行，我们依次显示精灵图中的不同图片。为此，我们使用 steps() 函数，在四次移动中将背景图片精灵通过大小固定的背景框移动。我们将背景图片向左移动，以便精灵图中的每张图片依次显示。

```css
.ad-ad3 :after {
    content: '';
    width: 90px;
    height: 92px;
    background-image: url(../images/bike_sprite.png);
    display: block;
    margin: auto;
}

@keyframes bike {
    0% {
        background-position: 0 0;
    }
    100% {
        background-position: -360px 0;
    }
}
```

我们的背景图片宽 360px，容器宽 90px。我们希望快速依次显示背景图片，background-position 分别为 0 0、-90px 0、-180px 0 和 -270px 0。使用 steps(4, direction)，如果 direction 是 start，我们将看到 25%、50%、75% 和 100% 关键帧。如果 direction 是 end，我们将看到 0%、25%、50% 和 75% 关键帧。在 100% 关键帧处，背景图片完全移到左侧——我们不想看到这一点。在 0% 关键帧处，背景图片位于 0 0，这是 background-position 的默认值，将显示精灵图中的第一张图片。这就是我们想要的：

```
animation-timing-function: steps(4, end);
```

### animation-iteration-count

animation-iteration-count 属性允许你定义动画播放的次数。值通常是整数，但也可以使用带小数点的数字（在这种情况下，动画将在一次迭代中途结束），或者使用 infinite 值来实现无限重复的动画。如果省略，它将默认为 1，在这种情况下，动画只会发生一次。以下是使用此属性的示例：

```
animation-iteration-count: infinite;
```

### animation-direction

当动画迭代时，它通常从 0% 关键帧到 100% 关键帧，在开始新迭代时跳回 0%（如果 animation-iteration-count 大于 1）。这是 animation-direction 的默认或 normal 值。你可以使用 animation-direction 属性来更改此行为。

reverse 值会导致动画从 100% 关键帧开始，每次迭代都向 0% 关键帧推进。使用 alternate 值时，初始迭代以及之后的奇数迭代将沿正常的 0% 到 100% 方向进行，但第二次迭代以及之后的每次偶数迭代将沿 100% 到 0% 的反向方向进行。同样，alternate-reverse animation-direction 值会导致动画在每次迭代时交替方向，但它以反向开始。

不过，下落雪花的动画始终是 normal，但你可以使用相同的“falling”动画并采用 alternate 来使其反转，使其在每次第二次播放时向上弹起。如果你要为两个在跷跷板上玩耍的孩子制作动画，一个孩子可以标记为 alternate，另一个标记为 alternate-reverse：

```
animation-direction: alternate;
```

当动画以反向播放时，计时函数也会反转；例如，ease-in 变为 ease-out。

### animation-delay

animation-delay 属性用于定义浏览器开始动画前需要等待多少毫秒或秒：



```
animation-delay: 50ms;
```

### animation-fill-mode

animation-fill-mode 属性定义了在第一个动画迭代开始之前和最后一个动画迭代结束之后会发生什么。默认情况下，动画在其迭代期间之外对属性值没有影响，但我们可以覆盖 animation-fill-mode: none 的默认行为。

可用值为 none、forwards、backwards 或 both。默认值为 none，在这种情况下，动画按预期进行和结束，在延迟过期之前不继承初始关键帧属性；当动画完成其最后一次迭代时，它将恢复到不再受任何关键帧属性值的影响。

我们可以使用 animation-fill-mode: backwards 让动画在应用于元素的那一刻起，在动画延迟期间一直停留并等待在第一个关键帧上，直到动画开始迭代。我们还可以使用 animation-fill-mode: forwards 让元素停留在最后一个关键帧上，最后一个关键帧的属性值将覆盖元素的原始属性值，而不会在最后一次动画迭代结束时恢复到原始值。我们还可以使用 animation-fill-mode: both 同时实现这两种效果。

举例来说，假设我们将四个绿色元素在一秒钟内从红色动画过渡到蓝色，为每个元素包含一秒钟的延迟，并为每个元素设置不同的 animation-fill-mode 属性值。animation-fill-mode 设置为 backwards 或 both 的元素，在动画附加到元素时会立即设置为红色。当 animation-delay 过期时，所有四个元素都将是红色，并在一秒钟内变为蓝色。当动画结束时，animation-fill-mode 设置为 forwards 和 both 的元素将保持蓝色，但未设置该属性，或设置为 none 或 backwards 的元素，会跳回绿色。

表 8.1. animation-fill-mode 生效示例

| 填充模式 | 页面加载 | 1s | 2s | 2s 后 |
|---|---|---|---|---|
| none | green | red | blue | green |
| backwards | red | red | blue | green |
| forwards | green | red | blue | blue |
| both | red | red | blue | blue |

设置为 forwards 时，动画在结束后继续应用最后一个关键帧的值。设置为 backwards 时，动画的初始关键帧会在动画样式应用到元素时立即应用。如你所料，both 值同时应用 backwards 和 forwards 效果：

```
animation-fill-mode: both;
```

### animation-play-state

animation-play-state 属性定义动画是运行中还是暂停。暂停的动画会静态地显示动画的当前状态。当暂停的动画恢复时，它将从当前位置重新开始。这提供了一种从 CSS 或 JavaScript 中控制 CSS 动画的简单方法。

### animation 简写属性

幸运的是，所有这些动画属性都有简写形式，尤其是我们仍在包含 -webkit- 前缀的情况下。animation 属性的值为长属性 animation-name、animation-duration、animation-timing-function、animation-delay、animation-iteration-count、animation-direction、animation-fill-mode 和 animation-play-state 的空格分隔值列表：

```
.verbose {
  animation-name: appearDisappear;
  animation-duration: 300ms;
  animation-timing-function: ease-in;
  animation-iteration-count: 1;
  animation-direction: alternate;
  animation-delay: 5s;
  animation-fill-mode: backwards;
  animation-play-state: running;
}
/* shorthand */
.concise {
animation: 300ms ease-in alternate 5s backwards appearDisappear;
}
```

请注意，在简写版本中，我们省略了 animation-iteration-count 和 animation-play-state，因为两者都设置为默认值。

> ### 命名需谨慎
>
> 使用简写属性时，要小心你的 animation-name。你应避免意外使用任何动画属性关键字，例如 forwards、running 或 alternate。特别是这三个关键字，已经导致许多开发人员花费数小时进行调试。如果你包含一个关键字，浏览器将假设任何长属性首次出现的有效值是该属性的值，而不是 animation-name 属性的值。

要在元素上声明多个动画，请为每个动画名称包含一个分组，每个简写分组之间用逗号分隔。例如：

```
.target {
animation:
animationOne 300ms ease-in backwards,
animationTwo 600ms ease-out 1s forwards;
}
```

对于我们的自行车，我们希望将其向右平移，同时对精灵图进行动画处理，使其看起来像是人在踩踏板，并使用 steps() 计时函数来更改背景图像：

```
@keyframes bike {
0% {
background-position: 0 0;
}
100% {
background-position: -360px 0;
}
}
@keyframes move {
    0% {
        transform: translateX(-100px);
    }
    100% {
        transform: translateX(100px);
    }
}
h1:after {
    content: '';
    width: 90px;
    height: 92px;
    background-image: url(../images/bike_sprite.png);
    display: block;
    margin: auto;
    animation:
        0.4s steps(4, end) infinite 50ms bike,
        8s linear infinite 50ms move;
    animation-play-state: paused;
}
h1:hover:after {
    animation-play-state: running;
}
```

我们创建了两个关键帧动画：一个使用动画精灵图来动画化自行车踏板，另一个使用转换函数将动画自行车移动到广告横幅上。

在默认状态下，我们已暂停动画。悬停时，animation-play-state 设置为 running，动画便生动起来。无需包含 animation-fill-mode 属性，因为我们的动画会无限次迭代，并且动画开始前有 50ms 的延迟，这样如果用户不小心将鼠标移过广告，动画就不会启动。

### 继续前进

借助转换、过渡和动画，我们的网站看起来更加生动。不过，请记住那句老话：能做并不代表应该做。在90年代末，Web上动画随处可见；我们许多人还记得闪烁的横幅和滚动的跑马灯，而动画GIF不如今天流行的那些有趣。在有意义的地方使用动画和过渡，以提升用户体验——在其他地方则跳过。

在CSS3中，我们还有几个课要学，才能让我们的网站看起来更像一份老式报纸。在下一章中，我们将学习排版以及如何包含用户计算机上未默认安装的花体字体。我们还将探讨如何在不使用脚本或额外HTML的情况下，将文本跨多列排列。

# 第 9 章

## 嵌入式字体和多列布局

我们为 _The HTML5 Herald_ 添加了大量装饰，但仍缺少一些关键组件来赋予其老式风格。要使其看起来像真正的报纸，文章文本应以窄列形式排列，我们应该使用一些合适的字体。

在本章中，我们将使用 `@font-face` 和 CSS3 多列来增强我们网站的外观和感觉。

## 使用 @font-face 的 Web 字体

自Web早期以来，设计师们一直梦想着创建具有精美排版的网站。但是，如我们大家所熟知的，浏览器仅限于渲染用户系统上已安装的字体来显示文本。从实际角度来看，这将大多数网站限制在少数几种字体：Arial、Verdana、Times、Georgia 以及其他一些字体。

多年来，Web开发人员为这个问题想出了许多巧妙的变通方法。我们为网站标题、徽标、按钮和导航元素创建了JPEG和PNG图片。当这些元素需要额外的状态或变体时，我们创建了更多图片。然后，我们将文本图片转换为图片精灵，以确保页面保持快速和响应。每当设计或文本发生变化时，所有这些图片都必须重新创建。从定义上讲，这是一个坏主意，但当涉及网站性能、可访问性、翻译和国际化时，它确实造成了问题。对于需要频繁更改（或根本不需要更改）的页面元素，并且为了最大限度地提高可访问性并尽量减少带宽使用，我们只能使用那些相同的少数几种字体。

为了填补这种排版空白，创建了一些字体嵌入脚本，例如基于Flash和JavaScript的sIFR1方法，以及基于canvas的Cufon2。虽然这些方法是一种有用的临时措施，允许我们包含自己的字体，但它们有严重的缺点。有时它们很难实现。它们要求启用JavaScript，并且在sIFR的情况下，还需要安装Flash插件。此外，它们显著减慢了页面的下载和渲染。

## @font-face 规则

幸运的是，现在有更好的方法了。@font-face 是一种用于嵌入字体的纯CSS解决方案——并且在每个现代浏览器中都受支持。

我们将在 The HTML5 Herald 网站上包含两种嵌入式字体：来自 The League of Moveable Type 的 League Gothic，3 以及来自 Reading Type 的 Ben Weiner 设计的 Acknowledgement Medium。4 这两种字体分别显示在图 9.1 和图 9.2 中。

1 http://en.wikipedia.org/wiki/Scalable_Inman_Flash_Replacement
2 http://cufon.shoqolate.com/generate/
3 http://www.theleagueofmoveabletype.com/
4 http://www.readingtype.org/




## League Gothic

图 9.1. League Gothic

## ACKNOWLEDGEMENT

图 9.2. Acknowledgement Medium

我们现在将探讨如何嵌入这些字体，并使用它们来驱动网站上的任何文本，就好像它们已安装在用户的机器上一样。虽然包含多种字体可能会改善网站的外观，但重要的是，您的排版选择不要严重拖累网站性能。

## 实现 @font-face

@font-face 是几种 CSS at-规则之一，如 @media、@import、@page 以及我们刚才见到的 @keyframes。

At-规则是将多个规则封装在一条声明中的方式，用作浏览器 CSS 处理器的指令。我们在上一章中见到了 @keyframes at-规则。@font-face at-规则允许我们指定自定义字体，然后可以在其他声明块中使用 font-family 属性来引用它们。

要使用 @font-face 引入字体，您需要：

- 1. 将字体文件加载到您的服务器上，提供所有不同浏览器所需的多种格式
- 2. 在 @font-face 规则中为该字体命名、描述并链接
- 3. 在 CSS 的 font-family 属性值中包含该字体的名称，就像处理系统字体一样

您已经知道如何将文件上传到服务器，因此我们将在下一节讨论各种文件类型的详细信息。目前，我们将重点介绍第二和第三步，以便您熟悉 @font-face 的语法。

以下是 @font-face 块中的规则：

```css
@font-face {
    font-family: 'FontName';
    src: source;
    font-weight: weight;
    font-style: style;
    unicode-range: characters;
}
```

font-family 和 src 属性是必需的。font-weight、font-style 和 unicode-range 是可选的。

您需要为网站中包含的每种字体单独包含一个 @font-face at-规则。您还需要为每种字体变体（如 regular、thin、thick、italic、black 等）单独包含一个 at-规则。HTML5 Herald 将需要两种导入字体，因此我们将包含两个 @font-face 块：

```css
@font-face {
    ...
}

@font-face {
    ...
}
```

@font-face at-规则中的 font-family 声明部分与您已熟悉的 font-family 属性略有不同。在此情况下，我们为字体声明一个名称，而不是将给定名称的字体分配给元素。字体名称可以是您喜欢的任何名称——它只是对字体文件的引用，因此甚至不必与字体的名称相符。当然，使用字体的名称或其缩写版本是有意义的，以保持 CSS 的可读性和可维护性。无论您决定为字体命名为什么，最好确定一个约定并对所有字体坚持使用。对于我们的两种字体，我们将使用驼峰命名法：

```css
@font-face {
    font-family: 'LeagueGothic';
}
```

```css
@font-face {
  font-family: 'AcknowledgementMedium';
}
```

### 声明字体来源

现在我们已经为 @font-face 规则勾勒出了骨架并为每个规则命名了，是时候将它们链接到实际的字体文件了。

有几种不同的字体格式，包括 EOT、OTF、TTF、WOFF、WOFF2 等。EOT（Embedded Open Type）字体是 Internet Explorer 的专有格式，也是 IE4 到 IE8 唯一理解的文件类型。TTF（TrueType Font）是一种轮廓字体，是 Mac OS 和 Microsoft Windows 操作系统上字体最常见的格式。OTF（OpenType Font）是基于 TTF 构建的可缩放字体，具有相同的基本结构，但添加了用于规定排版行为的数据结构。W3C 推荐的格式是 WOFF（Web Open Font Format），本质上是带有压缩和额外元数据的 OpenType 或 TrueType 字体格式。WOFF 的目标是通过最大限度地减少将字体文件发送到客户端所需的带宽来提高性能。WOFF2 是第二个 W3C 规范，改进了压缩，从而提高了性能。

src 属性可以采用多种格式。此外，您可以声明多个以逗号分隔的来源作为 src 属性的值。

让我们为 League Gothic 声明添加一些格式：

```css
@font-face {
  font-family: 'LeagueGothicRegular';
  src: url('../fonts/League_Gothic-webfont.eot?#iefix')
       format('embedded-opentype'),
       url('../fonts/League_Gothic-webfont.woff2') format('woff2'),
       url('../fonts/League_Gothic-webfont.woff') format('woff'),
       url('../fonts/League_Gothic-webfont.ttf') format('truetype');
}
```

此代码块中列出了四个字体来源。如果浏览器无法定位或识别第一个来源，它将尝试下一个，依此类推，直到找到它支持的来源（此时停止查找）或用完所有选项。

第一个声明是针对旧版 Internet Explorer 的 EOT 字体声明。

然后我们定义 WOFF2，它具有最佳压缩率但支持尚不完善；接着是 WOFF，这是一种支持更好的 Web 开放字体格式。然后我们声明 TTF（TrueType 字体）和 OTF（OpenType 字体）回退格式。我们过去曾为原始 iPhone 包含 SVG（可缩放矢量图形）字体文件。这种格式正在被弃用，但仍然受到支持。

WOFF 在所有较新的浏览器中都受支持，因此我们本可以简单地只包含一个 WOFF 文件；然而，我们有一种名为 WOFF2 的新格式，类似于 WOFF 但具有更好的 Web 字体压缩（从而实现更快的加载），我们仍希望确保对旧版 Android 浏览器的某些支持。

下表显示了各种字体格式的当前浏览器支持情况。

### 表 9.1. 字体格式的浏览器支持

| | IE | Safari | Chrome | Firefox | Opera | iOS | Android |
|---|---|---|---|---|---|---|---|
| @font-face | 6 | 3.2 | 4 | 3.5 | 10 | 3.2 | 2.1 |
| WOFF | 9 | 5.1 | 5 | 3.6 | 11.1 | 5.1 | 4.4 |
| WOFF2 | | | 36 | 35 | 23 | | 5^a |
| OTF | 9 | 3.1 | 4 | 3.5 | 10.1 | 4.3 | 2.2 |
| TTF | 9 | 3.1 | 4 | 3.5 | 10.1 | 4.3 | 2.2 |
| SVG | | 3.2 | 4-37^b | | 9.6 | 3.2 | 3.0 |
| EOT | 4 | | | | | | |

a 从 Android 5.0 开始，WebView 将更新 [http://developer.telerik.com/featured/android-5-0s-auto-updating-webview-means-mobile-apps/]，因此将支持 WOFF2
b 准确地说，“SVG 字体不再受支持，Windows 7 之前的 Windows 系统除外。请注意，虽然该功能在这些系统上可用，但被视为已弃用。” [http://blog.chromium.org/2014/08/chrome-38-beta-new-primitives-for-next.html]

如您所见，WOFF 在所有现代浏览器中都受支持。您可能仍希望为旧版浏览器提供回退方案，就像我们在第 5 章中对视频所做的那样。但是，由于带宽问题，您可能只想为较新的浏览器包含 WOFF，为 IE8 包含 EOT，并避免向旧版移动设备强制发送额外的 HTTP 请求。如果列出了格式提示，浏览器会在下载或转到下一个列出的格式之前检查是否支持它。如果未包含格式提示，浏览器将下载该资源。虽然我们为支持它的浏览器列出 WOFF 2.0，为大多数浏览器列出 WOFF，为 Android 4.4 及以下版本列出 TTF，为 IE8 及更早版本列出 EOT，但只要提供格式提示，只会下载浏览器将使用的字体文件。

添加这些额外的字体格式可确保对所有浏览器的支持，但不幸的是，这可能会导致 IE9 之前版本的 IE 出现问题。它们将第一个 url(' 和最后一个 ')' 之间的所有内容视为一个 URL，因此无法加载字体。幸运的是，在 EOT URL 末尾添加查询字符串是一个快速修复方法，因此不需要在支持 IE 和支持所有其他浏览器之间做出选择。这会诱使浏览器认为 src 属性的其余部分是该查询字符串的延续，因此它会去查找正确的 URL 并加载字体：

```css
@font-face {
 font-family: 'LeagueGothicRegular';
 src: url('../fonts/League_Gothic-webfont.eot?#iefix') format('embedded-opentype'),
 url('../fonts/League_Gothic-webfont.woff2') format('woff2'),
 url('../fonts/League_Gothic-webfont.woff') format('woff'),
 url('../fonts/League_Gothic-webfont.ttf') format('truetype');
}
```

### 字体属性描述符

字体属性描述符（包括 font-style、font-variant、font-weight 等）可以可选地添加，以定义字体的特征，并用于将样式与特定字体匹配。这些值与等效的 CSS 属性相同：

```css
@font-face {
 font-family: 'LeagueGothicRegular';
 src: url('../fonts/League_Gothic-webfont.eot?#iefix')
 format('embedded-opentype'),
 url('../fonts/League_Gothic-webfont.woff2') format('woff2'),
 url('../fonts/League_Gothic-webfont.woff') format('woff'),
 url('../fonts/League_Gothic-webfont.ttf') format('truetype');
}
```



font-weight: bold;
font-style: normal;
}

你并不是在告诉浏览器将字体设置为粗体；而是在告诉它，这 *就是* 该字体的粗体变体。这可能会让人困惑，但在 `@font-face` 规则声明中使用 `font-weight` 或 `font-style` 描述符是有原因的。你可以为同一字体系列名称声明多个字体来源：

```
@font-face {
  font-family: 'CoolFont';
  font-style: normal;
  src: url(fonts/CoolFontStd.woff);
}

@font-face {
  font-family: 'CoolFont';
  font-style: italic;
  src: url(fonts/CoolFontItalic.woff);
}

.whichFont {
  font-family: 'CoolFont';
}
```

请注意，这两个 at 规则使用相同的 font-family 名称但不同的字体样式。在此示例中，`.whichFont` 元素将使用 `CoolFontStd.woff` 字体，因为它与该 at 规则中给出的样式匹配；但是，如果该元素继承了斜体字体样式，它将改为使用 `CoolFontItalic.woff` 字体。

## Unicode 范围描述符

另可使用的是 `unicode-range` 描述符，用于定义字体支持的 Unicode 字符范围。如果省略此属性，则字体文件中包含的整个字符范围都将被提供。

它的示例如下：

```
unicode-range: U+000-49F, U+2000-27FF, U+2900-2BFF, U+1D400-1D7FF;
```

如果你要包含 Unicode 范围，创建仅包含该范围内字符的字体文件是合理的，以减少带宽和内存消耗。可将桌面字体转换为 EOT、WOFF、WOFF2、TTF、OTF 和 SVG 的工具（例如 Font Squirrel Generator，⁵）能够创建仅包含所需字符的非常小的字体资源；不过，你需要注意包含所有可能需要的字符。此外，如果你希望在保持所需外观和感觉的同时启用内容翻译，则可能需要包含任何翻译所需的字符。创建这些较小文件的过程将在稍后介绍。不幸的是，此功能目前尚未得到良好支持。⁶。

## 应用字体

使用 @font-face 语法声明字体后，你就可以在 CSS 中像引用任何普通系统字体一样引用它：将其作为 font-family 属性的值包含在字体栈中。最好还声明一个或两个备用字体，以防嵌入式字体加载失败。

让我们来看一下《HTML5 先驱》中的一个示例：

```
h1 {
    text-shadow: #ffffff 1px 1px;
    font-family: LeagueGothic, Tahoma, Geneva, sans-serif;
    text-transform: uppercase;
    line-height: 1;
}
```

我们的两个嵌入式字体在样式表的多个位置都有使用，但你已经明白意思了。

## 法律注意事项

我们在网站上包含了两种字体的标记，但尚未放置字体文件本身。我们在网上免费找到了这两种字体。它们都获得了免费软件许可；也就是说，它们可用于个人和商业用途。通常，这是你应该用于 @font-face 的唯一字体类型，除非你使用第三方服务。

使用 @font-face 与在图像文件中使用某种字体有何不同？由于在互联网上拥有网站，你的字体源文件将托管在公开可用的 Web 服务器上。理论上，任何人都可以下载它们。事实上，为了呈现页面上的文本，浏览器必须下载字体文件。通过使用 @font-face，你正在将字体分发给访问你网站的每个人。因此，要在网站上包含字体，你需要合法获得分发该字体的许可。

拥有或购买字体并不赋予你重新分发它的合法权利——这就像在 iTunes 上购买一首歌曲并不赋予你将其放在网站上供任何人下载的权利一样。允许你分发字体的许可证比允许你在一台计算机上用于个人甚至商业用途的许可证更昂贵（也更少见）。

有几个网站提供带有 Creative Commons、7 共享软件或免费软件许可的免费可下载 Web 字体。或者，还有付费和订阅服务允许你购买或租赁字体，通常会提供现成的脚本或样式表，使其易于与 @font-face 一起使用。

提供 Web 字体服务的网站包括 Typekit,8 Typotheque,9 Webtype,10 Fontdeck,11 和 Fonts.com.12。

Google 的 Web 字体目录13 拥有不断增长的免费字体集合，并托管在 Google 的服务器上。它只需为你提供一个指向包含所有必需 @font-face 规则的样式表的 URL，因此你只需在文档中添加一个 link 元素，并在 CSS 的 font-family 声明中添加字体名称，即可开始使用字体。

在选择服务时，字体选择和价格当然很重要，但还有其他注意事项。请确保你选择使用的任何服务都会考虑下载速度。如前所述，字体文件可能相当大，可能包含几千个字符。优质服务允许你选择字符子集以及字体样式子集，以减小文件大小。还要记住，有些服务需要 JavaScript 才能运行。

## 创建各种字体文件类型：Font Squirrel

如果你拥有合法分发的字体，则无需使用上述任何字体服务。不过，你需要将字体转换为各种所需格式，以提供性能最佳的文件格式，同时支持市场上的每种浏览器。那么，如何将字体转换为所有这些格式呢？

为此目的，最简单的工具之一是 Font Squirrel 的 @font-face 生成器。14 该服务允许你只需点击几下鼠标即可从桌面选择字体，并将其转换为 TTF、EOT、WOFF、WOFF2、SVG、SVGZ，甚至 Base64 编码版本。15

默认情况下，生成 @font-face 工具包时选择的是“最佳”选项；但是，在某些情况下，你可以通过选择“专家...”并创建字符子集来减小文件大小。与其在字体文件中包含每个可以想象的字符，不如将其限制为你知道将在网站上使用的字符。

例如，在《HTML5 先驱》网站上，Acknowledgement Medium 字体仅用于特定的广告块和标题，因此我们只需要一小组字符。使用此字体设置的所有文本均为大写，因此让我们将字体限制为大写字母、标点符号和数字，如图 9.3 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_250_0.png)

图 9.3. 在 Font Squirrel 的 @font-face 生成器中选择字符子集

图 9.9 显示了我们的子集字体文件大小与默认字符集相比如何。在我们的例子中，仅大写和标点的字体比默认字符集小 25% 到 30%。Font Squirrel 甚至允许你为子集指定某些字符，因此如果你知道不会使用它们，就无需包含字母表中的所有字母。只需记住，如果你的文本可能被翻译，则可能需要包含原始内容中没有的字符。

| 文件 | 大小 |
|---|---|
| acknowledgement-subset.eot | 12 KB |
| acknowledgement-subset.svg | 25 KB |
| acknowledgement-subset.ttf | 20 KB |
| acknowledgement-subset.woff | 12 KB |
| Acknowledgement-webfont.eot | 29 KB |
| Acknowledgement-webfont.svg | 37 KB |
| Acknowledgement-webfont.ttf | 29 KB |
| Acknowledgement-webfont.woff | 16 KB |

图 9.4. 子集字体的文件大小可以小得多

对于 League Gothic 字体，我们需要一个更扩展的字符子集。此字体用于文章标题，与我们的广告一样均为大写，因此我们可以再次省略小写字母；但是，我们应该考虑标题内容可能包含更广泛的可能字符。此外，用户可能会使用浏览器内工具或 Google Translate 来翻译页面上的内容——在这种情况下，可能需要其他字符。因此，对于 League Gothic，我们将使用默认的基本子集——这将提供西方语言所需的所有字符。



使用 @font-face 时，一般原则是尽可能合理地最小化字体文件大小，同时确保包含足够的字符，以便您网站的翻译版本仍然可访问。

上传字体进行处理并选择所有选项后，点击 Download Your Kit。Font Squirrel 提供一个存档，包含您请求扩展名的字体文件、每种字体样式的演示 HTML 文件，以及一个样式表，您可以直接从中复制粘贴代码到自己的 CSS 中。

## Font Squirrel 的字体目录

除了 @font-face 生成器之外，Font Squirrel 网站还包含一个精选免费字体目录，这些字体的许可证允许 Web 嵌入。事实上，我们在 The HTML5 Herald 上使用的两种字体也可以在 Font Squirrel 上找到，并提供现成的 @font-face 工具包供下载，无需依赖生成器。

为兼容所有浏览器，请确保已创建 WOFF2、WOFF、TTF 和 EOT 字体文件格式，如果您仍在支持非常旧的移动设备，则还需包含 SVG。创建字体文件后，将 Web 字体上传到您的服务器。复制粘贴提供的 CSS，并更改路径以指向您存放字体的文件夹。确保 @font-face 规则中指定的 font-family 名称与您在样式中使用的名称一致，即可生效！

## 字体加载失败

如果字体在任何浏览器中都无法显示，问题很可能出在 CSS 的路径上。请检查以确保字体文件确实位于您预期的位置。基于浏览器的调试工具——例如 WebKit、Opera 和 Chrome 中的 Web Inspector；Internet Explorer 中的 F12；或 Firefox 的 Firebug 扩展——会指示文件是否缺失。

如果您确定路径正确且文件位于应有位置，请确保服务器已正确配置以提供字体。Windows IIS 服务器如果无法识别文件的 MIME 类型，则不会提供文件，因此请尝试将 WOFF 添加到 MIME 类型列表中（EOT 和 TTF 应该开箱即用支持）：

```
.woff application/x-font-woff
```

最后，浏览器理应要求字体文件与嵌入它们的页面位于同一域：如果您的字体在 Internet Explorer 或 Firefox 中无法正常工作，请务必设置 CORS 配置 16 以启用来自不同域和 CDN 的字体。

## 开发者工具

浏览器自带工具，可帮助 Web 开发者节省时间。在大多数浏览器中，您可以右键单击（在 Mac 上为控制+单击）并选择“检查元素”。浏览器底部将打开一个面板，突出显示您选定元素的 HTML。您还将看到应用于该元素的任何 CSS。

虽然 Safari 自带此工具，但需要手动启用。要打开它，请转到 Safari > 偏好设置，然后单击“高级”标签页。请务必勾选“在菜单栏中显示‘开发’菜单”复选框。

Firefox 自带检查工具，但 Firebug——一个免费的 Firefox 插件，提供与其他浏览器原生调试器相同的功能——功能更强大。您可以在 http://getfirebug.com/ 下载 Firebug。

Internet Explorer 也有开发者工具，可通过 F12 访问，使您能够检查元素。

## 其他字体注意事项

与将文本作为图像相比，嵌入式字体可以提高性能并减少维护时间。不过，请记住字体文件可能很大。如果您需要为横幅广告使用特定字体，考虑到所需文本量有限，创建图像可能比包含字体文件更合理。至少，如果您仅为公司名称或徽标嵌入字体，请仅向访问者发送名称所需的有限字符集。或者，更好的做法是将徽标保存为 SVG 图像。

在考虑是否在网站中包含多个字体文件时，请考虑性能。多种字体会增加网站的下载时间，字体滥用会显得俗气。此外，错误的字体会使内容难以阅读。对于正文文本，您几乎应始终坚持使用常规的 Web 安全字体。

值得考虑的另一点是，浏览器在 @font-face 字体完全下载之前无法呈现该字体。浏览器在下载完成前显示内容的行为各不相同：有些会使用系统字体呈现文本，而有些则根本不会呈现任何文本。

这种效果被称为“无样式文本闪烁”，或 FOUT，该术语由 Paul Irish 提出。17 为尝试防止这种情况发生（或尽量缩短其持续时间），请尽可能减小文件大小，以 gzip 形式提供，并将 @font-face 规则尽可能靠前地放置在标记的 CSS 文件中。如果源代码中 @font-face 声明上方有脚本，某些版本的 IE 会出现一个 bug，即页面在字体下载之前将无法呈现任何内容——因此请务必在页面上的任何脚本之前声明字体。

缓解 @font-face 对性能影响的另一种选择是推迟字体文件下载，直到页面呈现之后。然而，这对您的设计师或客户来说可能不可行，因为即使页面整体加载速度更快，也可能导致更明显的 FOUT。18

当然，我们并不想劝阻您使用 @font-face，但重要的是，您不应不顾后果地使用此功能。请记住存在权衡，因此在合适的地方使用 Web 字体，并考虑可用的替代方案。

## CSS3 多列布局

没有什么比一排紧凑的文本列更能体现“报纸”风格了。这样做是有原因的：报纸将文章分成多列，因为长行文本太难阅读。浏览器窗口可以比印刷书籍更宽——甚至和一些报纸一样宽——因此 CSS 赋予我们将内容流式布局到多列的能力是合理的。

您可能认为我们一直可以使用 float 属性创建列效果。但浮动的行为与我们想要的微妙不同。如果不在固定位置强制列换行，使用 CSS 和 HTML 实现报纸风格的列几乎是不可能的。诚然，您可以将文章拆分为多个 div，并对每个 div 浮动，使其看起来像一组列。但是，如果您的内容是动态的呢？您的后端代码需要确定每个列应从哪里开始和结束，以便插入所需的 div 标签。

使用 CSS3 列，浏览器会确定何时结束一列并开始下一列，而无需任何额外标记。您保留更改列数及其宽度的灵活性，而无需返回修改页面的标记。

目前，我们主要局限于将内容拆分为几列，同时控制列宽和列之间的间距。随着支持范围扩大，我们将能够换行列、跨多列延伸元素等。CSS3 列的浏览器支持程度适中：IE10 和 Opera Mini 是唯二提供完整、无前缀支持的浏览器。Opera 移动版和桌面版曾经拥有完整支持，但在切换到 Blink 引擎（第 15 版）后恢复了带有怪异前缀的支持。Firefox、Blink（Chrome）和 WebKit（iOS）浏览器多年来一直通过供应商前缀属性支持该功能，但仍有一些 bug 需要修复。

The HTML5 Herald 主页上的几乎所有内容都被拆分为多列。让我们深入了解构成 CSS3 列的属性，并学习如何在我们的网站上创建这些效果。

## column-count 属性

column-count 属性指定所需的列数和允许的最大列数。默认值 auto 表示元素只有一列。我们最左侧的文章被拆分为三列，广告块下方的文章有两列：

```
.primary-article .content {
  -webkit-column-count: 3;
  -moz-column-count: 3;
  column-count: 3;
}
```




.tertiary article .content {
-webkit-column-count: 2;
-moz-column-count: 2;
column-count: 2;
}

创建列所需的就是这些。默认情况下，列之间会有较小的间距。列的总宽度加上间距将占据元素宽度的 100%。

不过，还有许多其他属性可用于更精细的控制。

## column-gap 属性

column-gap 属性指定列之间空间的宽度：

```
.primary article .content,
.tertiary article .content {
-webkit-column-gap: 10px;
-moz-column-gap: 10px;
column-gap: 10px;
}
```

以长度单位（如 em 或像素）声明宽度，或使用 normal 关键字。normal 的具体含义由浏览器决定，但规范建议为 1em。我们将间隙声明为 10px 宽。结果列如图 9.5 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_256_0.png)

图 9.5. 我们最左侧的内容区域将文章分割为三列

## column-width 属性

column-width 属性就像为你的列设置了一个 min-width。浏览器会尽可能多地包含至少给定宽度的列来填充元素，直到达到 column-count 属性的值。如果列需要更宽以填满所有可用空间，它们也会变宽。

```css
.parent {
  width: 400px;
  column-count: 3;
  column-width: 150px;
  column-gap: 10px;
}
```

例如，如果我们有一个宽 400 像素的父元素，一个 10 像素的列间隙，并且 column-width 声明为 150px，浏览器可以容纳两列：

```
(400px width – 10px column gap) ÷ 150px width = 2.6
```

浏览器会向下取整为两列，在分配的空间内使列尽可能大；在此例中，每列为 195px——总宽度减去间隙，再除以列数。即使将 column-count 设置为 3，也只有两列，因为没有足够的空间容纳三个指定宽度的列。换句话说，你可以将 column-width 视为最小列宽，而 column-count 属性则指定最大列数。

列比 column-width 更窄的唯一情况是，当父元素本身太窄，无法容纳一个指定宽度的单列时。在这种情况下，你会得到一列，它填满整个父元素。

最好使用 em 声明 column-width，以确保列中每行的最小字符数。让我们为内容列添加 9em 的 column-width：

```
.primary article .content,
.tertiary article .content {
  ...
  -webkit-column-width: 9em;
  -moz-column-width: 9em;
  column-width: 9em;
}
```

现在，如果你在浏览器中增大字体大小，你会看到列的数量会按需减少，以保持最小宽度。这确保了可读性，如图 9.6 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_258_0.png)

图 9.6. 使用 em 声明 column-width 可确保每行的最小字符数

## columns 简写属性

columns 简写属性是 column-width 和 column-count 属性的组合。按前面所述声明两个参数——每列的宽度和列数：

```
.primary article .content {
  -webkit-columns: 3 9em;
  -moz-columns: 3 9em;
  columns: 3 9em;
}
```

这两个声明的计算结果可能不符合你的预期。默认情况下，每两列之间有 1em 的间隙。如果我们的 .content 宽度小于 29 em（三列，每列 9em，加上两次 1em 的 column-gap），例如 25 em，浏览器只会显示两列：

```
(25em total width – 2em column gaps) ÷ 9em column width = 2.55
```

要容纳三列，我们的父元素至少需要 29 em 宽：

```
(29em total width – 2em column gaps) ÷ 9em column width = 3 columns
```

如果 .content 宽度等于或大于 29 em，例如 38 em，浏览器将最多显示三列，每列宽 12 em：

```
(38em total width – 2em column gaps) ÷ 3 columns = 12 ems
```

同样，将 columns 值视为最大列数和每列最小宽度。在这种情况下，列宽小于 9em 的唯一情况是 .content 宽度小于 9em。

## 列与 height 属性

使用上述声明——且元素上未指定高度时——浏览器会自动平衡列高度，使每列中的内容高度大致相等。

但如果声明了高度呢？当在多列块上设置 height 属性时，每列可以增长到该高度，然后才添加新列。根据浏览器不同，列可能从第一列开始并创建所需数量的列，或者如果文本很少，则只创建一列。这是 Opera 和 Chrome 目前处理列的方式，但为了在所有浏览器中确保此效果，请包含 column-fill: auto;

如果你想在元素上声明高度，但又希望内容均匀分布在各列中，可以使用 column-fill 属性。当受支持且设置为 balance 时，浏览器会平衡列高度，仿佛没有声明高度。这是 Safari 和 Firefox 中的默认行为。

最后，如果 height 属性分配的空间太少，内容将从父元素溢出——或者如果设置了 overflow: hidden;，则会被裁剪。

### 列高度问题

即使声明了高度，由于段落的底边距，列仍可能看起来没有完全所需的高度。有些浏览器会在列之间拆分边距和内边距。19 有时会在下一列的顶部添加额外的间距。其他浏览器允许边距超出框的底部，而不是让它们出现在下一列的顶部，这更合理。

与 column-width 一样，你可能还希望使用 em 而不是像素来声明高度；这样，如果用户增大字体大小，内容被裁剪或溢出的可能性就较小。

## 其他列功能

除了核心的 count、width 和 gap 属性外，CSS3 还为我们提供了用于布局多列内容的其他功能。

### column-rule 属性

列规则本质上是每列之间的边框。column-rule 属性指定列规则的颜色、样式和宽度。如果规则两侧的列中都有内容，则规则将出现在列间隙的中间。与 border 类似，column-rule 属性实际上是 column-rule-color、column-rule-style 和 column-rule-width 属性的简写。

值的语法与 border 及其相关的 border-width、border-style 和 border-color 属性完全相同。宽度可以是任何长度单位，与 border-width 一样，包括 medium、thick 和 thin 等关键字。颜色可以是任何受支持的颜色值：

```
-webkit-column-rule: 1px solid #CCCCCC;
-moz-column-rule: 1px solid #CCCCCC;
column-rule: 1px solid #CCCCCC;
```

## 列分断

有三个列分断属性，受支持时，将允许开发者定义列分断应出现的位置。break-before、break-after 和 break-inside 属性接受有限数量的关键字作为值，分别定义列分断是否可以以及应在元素之前、之后或内部发生。它们不是应用于我们定义主要列属性的同一元素，而是应用于其内部嵌套的其他元素。不幸的是，在撰写本文时，只有 IE10+ 支持这些属性。

可用值与 page-break-after、page-break-before 和 page-break-inside 相同：auto、always、avoid、left、right、page、column、avoid-column。

例如，你可能希望避免在内容中的 h2 元素后立即发生列分断。以下是具体做法：

```
.columns {
  column-count: 3;
  column-gap: 5px;
}

.columns h2 {
  break-after: avoid;
}
```

直到 Blink 和 WebKit 支持标准属性，我们可以包含行为类似的厂商特定语法。请注意，在非标准带前缀语法中，属性名称添加了 column 单词：

```
-webkit-column-break-after: always;
-webkit-column-break-before: auto;
-webkit-column-break-inside: never;
```

## 跨列

column-span 属性使元素能够跨越多列。如果在元素上设置了 column-span: all;，则标记中该元素之前的所有内容都应位于该元素上方的列中。标记中该元素之后出现的所有列内容都应位于跨列元素下方。

h1 跨越所有列。两个标题之间的文本被平均分为三列，列规则在第二个标题处中断。其余文本——即第二个标题之后的文本——再次分为三列，列规则分隔列，但不显示在跨列文本后面：



```css
article {
    columns: 3 12em;
    column-rule: 1px solid #CCCCCC;
}
h1 {
    column-span: all;
}
p {
    margin-top: 0;
}
```

我们在段落上添加了 `margin-top: 0`，以确保位于列顶部的段落不会被向下偏移 1em。

为实现跨浏览器兼容性，您需要为 Chrome、Opera 和 Safari 添加 -webkit- 前缀。Firefox 根本不支持 column-span，而 IE 则无需前缀即可支持。在不支持该特性时，包含此功能会导致外观大相径庭，因此您可能希望为不支持它的浏览器开发，并将 column-span: all; 放在 @media queries 或 @supports rules 之后。

例如，对于 _The HTML5 Herald_ 上的第一篇文章，我们本可以将列属性应用到 article 元素而非 .content div，并使用 column-span: all; 来确保视频横跨文章的全宽；然而，这在 Firefox 中会显示得非常糟糕——因此我们选择将视频与列内容分开。

## 其他注意事项

如果您一直跟随我们的示例，可能会注意到您的一些文本块中出现了难看的空洞，如图 9.7 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_263_0.png)

图 9.7. ‘Rivers’ 出现在您的文本中，当您的列太窄时

当文本设置为 text-align: justify; 且列非常窄时，就会出现此问题，就像我们为 *The HTML5 Herald* 所做的那样。浏览器尚未知道如何像文字处理器一样对单词进行断字，因此它们会尴尬地分开单词，以确保左右边缘保持对齐。

对于 *The HTML5 Herald*，我们使用了名为 Hyphenator20 的 JavaScript 库来对单词进行断字并保持文本整洁。然而，这对您的网站来说可能是不必要的——我们的列非常窄，因为我们试图复制报纸风格。

如果您更喜欢使用 CSS 而非 JavaScript 来断字，那么有一个解决方案。&shy; 字符是一个不可见或“软”连字符，您可以包含它来建议单词中在必要时可以断字的位置。只有在该点出现单词断行时，连字符才会显示。这与常规连字符不同，常规连字符无论该字符处是否有单词断行都会显示。

浏览器正在逐渐获得像文字处理器一样对单词进行断字的能力。实验性 hyphens 属性——可能的值为 none、manual 和 auto——在某些口语中支持自动断字，如 IE 和 Firefox（带前缀）中 lang 属性所定义。Internet Explorer 10 和 Firefox 6 都支持带前缀的实验性 hyphens: auto，前提是浏览器已为文档声明的语言集成了词典。参见 https://developer.mozilla.org/en-US/docs/Web/CSS/hyphens。

现实世界中的网站不太可能需要如此窄的对齐列，但如果您遇到此问题，了解有可用解决方案是件好事。

## 渐进增强

尽管列的浏览器支持仍然有限，但将其包含在您的网站中没有坏处，除非您的设计师对细节极为挑剔。列可以被视为一种渐进增强：使长行更易于阅读。使用不支持列的浏览器的用户不会察觉到他们错过了什么。例如，The HTML5 Herald 在 Internet Explorer 9 中查看时将没有列，如图 9.8 所示。但网站肯定看起来并没有损坏——它只是适应了浏览器的功能。

![](img/2b138c20966528ff3745bbe6412f8a7f_264_0.png)

图 9.8 在 IE9 中查看时，我们的网站没有列——但这没关系！

然而，如果列是您设计中必须提供给所有访问者的重要功能，那么有一些脚本可以提供帮助；例如，Columnizer,21 是 Adam Wulf 开发的一个 jQuery 插件。

## 接下来

CSS 中有许多新特性可以渐进式地增强网站，例如列和字体，不支持的浏览器仍会渲染所有内容。

在内容方面，一套方案适用于所有人。无论用户以何种方式访问，您都希望向所有用户发送相同的内容。然而，在呈现方面，面对不同尺寸和分辨率的浏览器和设备，远非“一套方案适用于所有人”。在较窄的屏幕上，您可能希望包含的列比在大屏幕上更少。您可能还希望在带宽有限的设备上包含更少的字体。

响应式网站不仅仅是“squishy”布局。在下一章中，我们将介绍一些功能，帮助您将正确的设计发送到正确的屏幕尺寸，包括 flexbox，它（结合 media queries）可以实现布局的即时更改。

# 第 10 章

## Flexbox 和 Media Queries

至此，我们已为 *The HTML5 Herald* 添加了许多 CSS3 增强功能。在此过程中，我们通过介绍超出示例网站范围的 CSS3 方面，填补了一些知识缺口。因此，向大家介绍另外两个备受设计师关注的 CSS3 功能，这些功能面向各种设备和屏幕尺寸的受众，非常合适：flexbox 和 media queries。

在第 1 章中，我们讨论了移动设备的增长率以及考虑移动用户需求的重要性。借助 **flexbox**，我们可以创建易于调整大小以适应不同屏幕宽度的布局。例如，我们可以为宽屏提供三列布局，为较窄屏幕提供单列布局，而无需触及 HTML。借助 CSS3 **media queries**，我们可以进一步完善这一概念，不仅创建可调整大小以适应不同屏幕尺寸的布局，甚至可以根据用户的屏幕尺寸和分辨率提供不同的 CSS 规则。

## Flexbox

正如 CSS Flexible Box Layout Module Level 1 中所述，Flexbox 提供了一种高效的方式来布局、对齐和分配文档中元素之间的空间，即使视口和元素的大小未知和/或动态。Flexbox 是一种灵活、无浮动的 CSS 布局方法，可适应不同的屏幕尺寸和显示设备。Flexbox 允许浏览器更改元素的宽度或高度，以最佳填充任何显示设备上的可用空间：元素可以扩展以填充所有可用空间，或收缩以防止溢出。

借助 flexbox，我们可以修改文档对用户的外观——更改源顺序的外观——而无需 JavaScript，也无需实际操作 DOM。Flexbox 允许我们完全将代码结构与其显示方式分离；仅使用 CSS，我们就可以重新排序甚至颠倒元素的显示方式，而无需触及 HTML。

CSS 布局一直被视为困难。Flexbox 使其变得简单。借助 flexbox，我们可以垂直或水平布局元素，占用所有提供的空间或所需的最少空间，只需几行 CSS 即可创建等高或等宽的元素。我们可以在一行或多行上添加任意数量的项目，甚至可以更改内容的显示顺序，而无需触及底层标记。

## Flex 容器和 Flex 项目

Flexbox 的一般思想是，您将一个包含块定义为灵活项目的容器——可以是内联或块级 flex 容器——然后将灵活子元素嵌套到该父容器中。您定义这些子元素是垂直、水平、在一行还是多行上布局，是按源顺序、逆序还是其他顺序，以及这些子元素的布局方向。Flex 容器可以扩展项目以填充空间，或收缩项目以防止溢出：

```html
<ul class="container">
<li class="flexItem">...</li>
<li class="flexItem">...</li>
<li class="flexItem">...</li>
</ul>
```

Flex 容器是包含 flex 项目的父元素。Flex 容器的子元素是 flex 项目：当通过 display 属性将元素转换为 flex 容器时，该 flex 容器的每个子元素都成为 flex 项目。Flex 容器的边距与其内容的边距合并。

应用于父元素或容器的属性包括 display、flex-direction、flex-wrap 和 flex-flow（flex-direction 和 flex-wrap 的简写）。还有应用于容器的对齐属性，包括 justify-content、align-items 和 align-content。子元素或 flex 项目具有用于在父元素内对子元素进行排序和布局的属性，包括 order、align-self、flex-grow、flex-shrink、flex-basis 和 flex（flex-grow、flex-shrink 和 flex-basis 的简写）。

## 容器属性

容器可以显示为块或内联，但避免将这些值用作容器 display 属性的值。要使元素成为 flex 容器，我们确实使用了众所周知的 display 属性，但我们通过分别使用 display: flex 和 display: inline-flex 来定义块和内联呈现，如图 10.1 所示。如果未设置任何值，则该元素不是 flex 容器，子元素也不会是 flex 项目：



.container {
  display: flex | inline-flex;
}

display: flex;

![](img/2b138c20966528ff3745bbe6412f8a7f_270_0.png)

display: inline-flex;

![](img/2b138c20966528ff3745bbe6412f8a7f_270_1.png)

图 10.1. display 属性设置为 flex 和 inline-flex

flex-direction 属性定义了 flex 项目相互排列的轴。flex 容器的默认 flex-direction 为 row，意味着 flex 项目沿主轴水平依次排列，或为 column。另一种选择是使用 flex-direction: column，此时 flex 项目垂直流动。这两个方向可以分别通过 row-reverse 和 column-reverse 反转，如图 10.2 所示：

.container {
  display: flex;
  flex-direction: row || column || row-reverse || column-reverse;
}

![](img/2b138c20966528ff3745bbe6412f8a7f_271_0.png)

图 10.2. flex-direction 属性定义了 flex 项目的轴

flex-wrap 属性控制 flex 容器是单行、多行，还是每条新行在视觉上位于前一行之前，分别对应 nowrap、wrap 和 wrap-reverse 值。nowrap 是默认值。你可以在图 10.3 中查看不同 flex-wrap 属性值的效果：

.container {
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap || wrap || wrap-reverse;
}

### flex-wrap: nowrap;

![](img/2b138c20966528ff3745bbe6412f8a7f_272_0.png)

### flex-wrap: wrap;

![](img/2b138c20966528ff3745bbe6412f8a7f_272_1.png)

### flex-wrap: wrap-reverse;

![](img/2b138c20966528ff3745bbe6412f8a7f_272_2.png)

图 10.3. flex-wrap 属性定义 flex 项目是否可以跨多行分布

我们为 flex-direction 和 flex-wrap 属性提供了一个简写属性 flex-flow：

```css
.container {
  display: flex;
  flex-flow: row nowrap;
}
```

justify-content 属性定义 flex 项目在当前行上的布局方式，如图 10.4 所示。默认值为 flex-start，将项目分组到行的左侧（如果 flex-direction 设置为 column，则为顶部）。flex-end 将项目分组到行的右侧（或底部，如果 flex-direction 设置为 column），而 center 将项目分组到行的中心。space-between 会将第一个项目推到左侧或顶部，将最后一个项目推到右侧或底部，所有项目之间间距相等。space-around 值在所有项目之间均等分配空白空间，包括第一个和最后一个项目周围：

```
justify-content: flex-start || flex-end || center || space-between || space-around; }
```

### justify-content: flex-start;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_0.png)

### justify-content: flex-end;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_1.png)

### justify-content: center;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_2.png)

### justify-content: space-between;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_3.png)

### justify-content: space-around;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_4.png)

图 10.4. justify-content 属性示例

## 注意边距

确保 flex 项目（即容器的子元素）的 margin 未设置为 auto。如果设置了，将表现为 justify-content 设置为 space-around。

尽管 justify-content 允许我们沿方向轴对齐项目（row 为从左到右，column 为从上到下），但 align-items 属性定义了 flex 项目在相对轴上的布局方式，如图 10.5 所示。当 flex-direction 设置为 row 时，flex-start 会将 flex 项目紧贴容器顶部，flex-end 紧贴底部，center 会垂直居中项目，而默认值 stretch 会拉伸项目使其高度相等——在单行时占据 100% 的高度。最后一个值 baseline 通常看起来与 flex-start 相同，但实际并非如此：项目沿其基线对齐：

.container {
  display: flex;
  flex-flow: row nowrap;
  justify-content: space-between;
}

```
align-items: flex-start || flex-end || center || stretch ||
baseline;
}
```

![](img/2b138c20966528ff3745bbe6412f8a7f_276_0.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_1.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_2.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_3.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_4.png)

图 10.5. align-items 属性的不同值

flexbox 布局规范还允许对 flex 项目进行样式设置。你可以通过在单个 flex 项目上单独设置 align-self 属性，为单个 flex 项目覆盖 align-items 属性，值可为 auto、flex-start、flex-end、center、baseline 或 stretch，如图 10.6 所示：

.container {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  align-items: stretch;
}
.flexItem:first-of-type {
  align-self: auto || flex-start || flex-end || center || baseline
       || stretch;
}

align-self: auto;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_0.png)

align-self: flex-start;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_1.png)

align-self: flex-end;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_2.png)

align-self: center;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_3.png)

align-self: baseline;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_4.png)

align-self: stretch;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_5.png)

图 10.6. flex 项目 align-self 属性的不同值

例如，要居中所有 flex 项目，同时将第一个元素拉伸至 100% 高度，如图 10.7 所示，你可以使用以下标记：

.container {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
}
.flexItem:first-of-type {
  align-self: stretch;
}

![](img/2b138c20966528ff3745bbe6412f8a7f_278_0.png)

图 10.7. 使用 align-self 属性覆盖项目的对齐方式

Flexbox 使得以不同于源顺序的顺序显示内容变得非常容易。order 属性将元素分配给序数组，并确定元素出现的顺序。那这意味着什么？你可以给 flex 项目的 order 属性分配整数，浏览器将按升序显示项目，而不是按照标记的源顺序。

假设你希望最后一个项目排在第一个，第一个项目排在最后，而所有其他 flex 项目都遵循标记的源顺序，如图 10.8 所示。你可以这样写：

.flexItem:first-of-type {
  order: 1;
}

.flexItem:last-of-type {
  order: -1;
}

![](img/2b138c20966528ff3745bbe6412f8a7f_279_0.png)

图 10.8. 使用 order 属性更改显示顺序

由于 order 的默认值为 0，值小于 0 的 flex 项目将排在第一位，值大于 0 的 flex 项目将排在最后。如果不同 flex 项目有不同的 order 值，浏览器将按从最低值开始的顺序显示它们，除非使用具有反转 flex-direction 值的容器反转了顺序。

多个 flex 项目的 order 值不需要唯一。如果两个或多个 flex 项目具有相同的 order 值——就像我们的例子中 flex 项目二、三、四（它们都具有默认值 0）——浏览器将按照它们在源标记中出现的顺序显示具有相同 order 值的项目。

> **order 仅影响视觉渲染**
> 
> 使用 order 属性时，显示顺序仅在视觉呈现上与源代码顺序独立。辅助技术和制表符导航不受 order 使用的影响，并保持源顺序。

flex 属性是 flex-grow、flex-shrink 和 flex-basis 的简写，顺序如上。

flex-grow 定义了 flex 项目在有空间时应如何增长。它是每个项目的无单位值，定义了特定元素在 flex 容器中应占据的比例或比率。

图 10.9 显示了 flex-grow 的一些示例。如果所有项目的 flex-grow 都设置为 1，容器内的每个子元素都将设置为相等大小。如果你要



给其中一个子项设置值为 2，该子项将占用其他子项两倍的空间：

```css
.container {
  display: flex;
}
.flexItem:first-of-type {
  flex-grow: 2;
}
.flexItem:last-of-type {
  flex-grow: 3;
}
```

```css
.container {
  display: flex;
}
.items:first-of-type {
  flex-grow: 2;
}
.items:last-of-type {
  flex-grow: 3;
}
```

![](img/2b138c20966528ff3745bbe6412f8a7f_280_0.png)

图 10.9. flex-grow 属性示例

在我们的场景中，如果有一个项目的 flex-grow 设置为 2，另一个设置为 3，在为所有项目腾出空间后，第一个项目将占用可用区域的 40%，后者将占用 60%，可用区域的比例为 2:3（这可能与父级宽度的 40% 和 60% 不同）。

当你使用 flex-grow 时，所有空间都会被占用，因此使用 justify-content 没有意义。

我们可以使用 flex-basis 来定义每个项目的默认宽度。没有它，我们的示例就不美观。默认情况下，flex 项目使用容纳其内容所需的最少空间。在我们的示例中，flex 项目的大小已有所不同，因为它们的宽度与内容（包括内边距）一样窄。我们可以使用带长度单位值的 flex-basis 来定义 flex 项目的默认大小。剩余空间会被分配，比例可由 flex-grow 控制。你还可以设置 flex-basis: content，它会根据项目的内容自动调整 flex 项目的大小。

但如果考虑 flex-basis 和容器大小后，空间仍不足以容纳所有 flex 项目怎么办？这时 flex-shrink 就派上用场了：它定义了 flex 项目在必要时收缩的能力：

```css
.container {
  display: flex;
}
.flexItem {
  flex-basis: 200px;
}
.flexItem:first-of-type {
  flex-shrink: 3;
}
.flexItem:last-of-type {
  flex-shrink: 2;
}
```

本示例中所有 flex 项目的宽度均为 200px。如果容器宽度超过 1000px（5×200px），任何具有 flex-grow 属性的项目都会变宽；但是，如果容器宽度小于 1000px 且空间不足以容纳所有 flex 项目，则 flex-shrink 值最大的 flex 项目会先收缩。

最好避免将 flex-shrink、flex-grow 或 flex-basis 作为单独属性设置。相反，你应该使用 flex 简写属性一次性设置这三个属性。设置 flex: none 等同于设置 flex: 0 0 auto。如果未指定这些属性中的任何一个，默认值为 flex: 0 1 auto；

## 几点说明

某些属性在 flex 容器上没有意义，因此会被忽略。列属性、vertical-align、float 和 clear 对 flex 项目没有影响。另一方面，盒模型属性（如 margin、min-height 和 min-width）会影响 flex 项目。

flex 容器的绝对定位子项的定位方式是：其静态位置相对于其 flex 容器的主轴起始内容框角来确定。

Flexbox 的 center 对齐属性实现真正的居中：即使 flex 项目溢出 flex 容器，它也会保持居中。目前你无法滚动溢出的内容，但我们相信这很快就会得到解决：

```css
.container {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  align-items: center;
  height: 100px;
}
```

## 将 Flexbox 应用于 The HTML5 Herald

```css
#authors {
  display: flex;
}
#authors section:nth-of-type(2) {
  order: 2;
}
```

通过在父级上设置 display: flex，三个作者部分将成为 flex 项目。我们使用 order 属性重新排序项目，如图 10.10 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_283_0.png)

图 10.10. The HTML5 Herald 上的 Flexbox 实际应用

默认情况下，三个作者部分将并排显示。但是，当页面较窄时——例如，在屏幕宽度小于 500px 的移动设备上——我们希望每个作者描述占用 100% 的宽度。我们可以使用媒体查询来更改窄浏览器的布局。

## 媒体查询

媒体查询是名为响应式网页设计的近期设计趋势的核心。在响应式网页设计中，所有页面元素（包括图像和小部件）都经过设计和编码，可以根据用户浏览器的功能和尺寸，无缝且优雅地调整大小和重新对齐。

## 什么是媒体查询？

在 CSS3 之前，开发人员可以使用 media 属性为样式表指定媒体类型。你可能见过如下所示的 link 元素：

```html
<link rel="stylesheet" href="print.css" media="print">
```

请注意，媒体类型指定为 print。除 print 之外，可接受的值还包括 screen、handheld、projection、all 以及其他你不太可能见到的值。media 属性允许你根据网站查看所使用的设备类型来指定加载哪个样式表。这已成为提供打印样式表的一种常见方法。

借助 CSS3 的媒体查询，你可以（根据 W3C 规范³）“通过允许更精确地标记样式表来扩展媒体类型的功能”。这是通过结合媒体类型和检查特定媒体特征是否存在的表达式来实现的。因此，媒体查询让你可以为各种设备更改内容的呈现方式（CSS），而无需更改内容本身（HTML）。

## 语法

让我们实现一个基本的媒体查询表达式：

```html
<link rel="stylesheet" href="style.css" media="screen and (color)">
```

这告诉浏览器，相关样式表应用于所有彩色屏幕设备。简单——这应该涵盖你受众中的几乎所有人。你也可以使用 @import 实现同样的效果：

```css
@import url(styles.css) screen and (color);
```

此外，你还可以使用 @media 规则实现媒体查询，我们在前面第 9 章讨论 @font-face 时曾提及。@media 可能是媒体查询最著名的用法，也是你最可能使用的方法：

```css
@media handheld and (max-width: 380px) {
/* styles go here */
}
```

在此示例中，此表达式将应用于最大显示宽度为 380 像素的所有手持设备。该块中的任何样式都仅应用于匹配该表达式的设备。请注意，这可能不是你想要的：智能手机只是小型计算机。Android 和 iOS 碰巧匹配 screen，但实际上会忽略 handheld。

以下是使用 @media 的更多媒体查询示例，让你了解表达式可以多么灵活和多样。此样式仅适用于最小设备宽度（或屏幕宽度）为 320px 且最大设备宽度为 480px 的基于屏幕的设备：

```css
@media only screen and (min-device-width: 320px) and \
(max-device-width: 480px) {
/* styles go here */
}
```

这是一个稍微复杂一点的示例：

```css
@media only screen and (-webkit-min-device-pixel-ratio: 1.5), \
only screen and (min-device-pixel-ratio: 1.5) {
/* styles go here */
}
```

在此示例中，我们使用 only 关键字，以及 and 关键字和逗号（逗号的行为类似于 or 关键字）。此代码将专门针对 iPhone 4 的高分辨率显示屏，如果你希望该设备显示不同的图片集，这可能会很有用。为媒体查询添加 only 前缀会导致不符合 CSS3 标准的浏览器忽略该规则。

### 媒体查询的灵活性

使用上述语法，媒体查询允许你根据各种情况更改网站或应用程序的布局。例如，如果你的网站使用两列布局，你可以指定侧边栏列移到底部和/或变为水平排列，或者在较小分辨率下将其完全删除。在智能手机等小型设备上，你可以提供完全不同的样式表，仅保留最基本的内容。

此外，你可以更改图像和其他通常不是流体的元素的大小，以适应用户的设备或屏幕分辨率。这种灵活性允许你为几乎任何类型的设备定制用户体验，同时让所有用户都能访问最重要的信息和你网站的品牌标识。

在 The HTML5 Herald 中，我们希望为窄屏幕更改布局。我们的报纸宽 758px。在宽度小于 500px 的设备上，查看页面所需的滚动会带来糟糕的用户体验。借助媒体查询，我们可以缩窄



页面的整体布局，为使用窄浏览器的用户提供更好的用户体验：

```
@media screen and (max-width: 500px) {
    body {
        width: 100%;
        min-width: 320px;
    }
    body main > div:nth-of-type(n),
    aside,
    aside article {
        width: 100%;
        padding: 0 1em;
        box-sizing: border-box;
    }
    body > header h1 {
        font-size: 7vw;
    }
}
```

上述 CSS 针对宽度为 500px 或更窄的浏览器，将文档宽度设为 100% 但不小于 320px，并使 aside、广告和不同部分的宽度与设备一致。此外，我们将主标题字体大小设为响应式的 7vw（即视口宽度的 7%）。这样标题既不会太小，也不会比报纸本身更宽。

回到网站作者列表的布局，为了让作者列表以 100% 宽度显示而不是三列显示，我们也可以使用媒体查询；当浏览器或视口宽度为 500px 或更小时，我们会更改 flex-direction：

```
@media screen and (max-width: 500px) {
    ...
    #authors {
        flex-direction: column;
    }
}
```

![](img/2b138c20966528ff3745bbe6412f8a7f_287_0.png)

图 10.11. 在 The HTML5 Herald 上使用媒体查询列出我们的作者

现在在窄浏览器中，我们将 `flex-direction` 从默认的 row 改为 column，使作者从上到下排列而不是并排显示，如图 10.11 所示。

## 浏览器支持

- IE9+
- Firefox 3.5+
- Safari 3.2+
- Chrome 8+
- Opera 10.6+
- iOS 3.2+
- Opera Mini 5+
- Opera Mobile 10+
- Android 2.1+

唯一需要关注的是 Internet Explorer 的早期版本。处理这个问题有两种选择：你可以为这些 IE 版本提供一个不使用媒体查询的“默认”样式表，以提供适合大多数屏幕尺寸的布局；或者你可以使用基于 JavaScript 的 polyfill。一个现成的解决方案可以在 http://code.google.com/p/css3-mediaqueries-js/ 上找到。

因此，通过利用 CSS3 媒体查询，你可以轻松创建一种强大的方式来定位几乎可以想象到的每种设备和平台。

## 延伸阅读

在这样一本书中，不可能描述媒体查询的每个方面。那本身可能就是另一本书——而且是一本重要的书。但如果你想进一步了解媒体查询，请务必查看以下文章：

- “响应式网页设计”在 A List Apart⁴ 上
- “如何使用 CSS3 媒体查询创建网站移动版”在 Smashing Magazine⁵ 上

## 活在风格中

我们现在已经介绍了用于制作 The HTML5 Herald 的所有 CSS 新特性——以及一些未用到的特性。虽然我们没有涵盖 CSS3 提供的所有内容，但我们已经掌握了几种可以立即使用的技术，以及一些在不久的将来应该可用的技术。请记住查看规范——因为这些功能都可能会更改——并及时了解浏览器支持的状态。幸运的是，事情正在飞速发展，这对 Web 开发者来说既是巨大的福音，也是额外的责任。

接下来，我们将转换话题，介绍一些新的 JavaScript API。正如我们提到的，这些严格来说并不是 HTML5 或 CSS3 的一部分，但当人们谈论这些新技术时，它们通常被一起提及。而且，它们很有趣，所以为什么不尝试一下呢？

# 第 11 章

## 地理位置、离线 Web 应用和 Web 存储

大部分被广泛认为是 HTML5 一部分的东西，严格来说根本不是 HTML——它是一组额外的 API，提供了各种各样的工具来让我们的网站更出色。我们在很久以前的第 1 章介绍过 API 的概念，但这里快速回顾一下：API 是程序的接口。因此，与用户点击按钮来触发某个动作的可视化界面不同，API 以方法调用的形式为你的代码提供一个虚拟的“按钮”来按，从而让它访问一组功能。

在本章中，我们将介绍三个 API：地理位置、离线 Web 应用程序和 Web 存储。借助这些 API，我们可以查找访问者的当前位置，使我们的网站可以离线使用并更快地在线运行，并存储关于 Web 应用程序状态的信息，以便用户返回我们的网站时，可以从他们离开的地方继续。

此外，我们还将概述其他 API。要了解我们不介绍的 API，你可能想查看 HTML5 API demos，这是一个可以找到许多 JavaScript 和 HTML5 API 信息的存储库。

> JavaScript 预警！
> 
> 警告：如你所知，API 中的 P 代表 Programming——所以接下来两章会有一些 JavaScript 代码。如果你对 JavaScript 还比较陌生，别担心！我们会尽力通过简单示例和详细解释，带你了解如何使用这些新功能。我们假设你具备基础知识，但 JavaScript 是一个庞大的主题。要了解更多，Darren Jones 所著的 SitePoint 的 JavaScript: Novice to Ninja 是初学者的绝佳资源。你可能还会发现 Mozilla 开发者网络的 JavaScript 指南很有用。

## 地理位置

我们要介绍的第一个 API 是地理位置。地理位置允许你的访问者共享他们的当前位置。有了这些位置信息，你可以使用 Google Maps 或 MapQuest API 等地图库将其显示在地图上。

取决于你的访问者如何访问你的网站，他们的位置可能由以下任一方式或组合确定：

- IP 地址
- 无线网络连接
- 基站
- 设备上的 GPS 硬件

使用上述哪些方法将取决于浏览器以及设备的功能。大多数浏览器会尝试组合方法以提高准确性。然后浏览器确定位置并将其传回给地理位置 API。需要注意的是，正如 W3C 地理位置规范所指出的：“不能保证 API 返回设备的实际位置。”

地理位置支持在：

- Safari 5+
- Chrome 5+
- Firefox 3.5+
- Internet Explorer 9+
- iOS (Mobile Safari) 3.2+
- Android 2.1+
- Opera 10.6—12，然后是 16+（Opera 从 10.6 版本开始支持地理位置。当 Opera 在 15 版本切换到 Blink 渲染引擎时，地理位置被暂时移除。它在 16 版本及更高版本中回归）

## 隐私问题

一些用户会拒绝与你共享他们的位置，因为这些信息本身就存在隐私问题。因此，你的访问者必须选择加入以共享他们的位置；除非用户同意，否则不会将任何内容传递到你的网站或 Web 应用程序。

决定是通过提示框做出的。图 11.1 显示了 Chrome 中提示框的样子。

![](img/2b138c20966528ff3745bbe6412f8a7f_293_0.png)

图 11.1. 地理位置用户提示

> **Chrome 可能会阻止此提示**
> 
> 请注意，如果你是在本地查看页面而不是从互联网服务器查看，Chrome 可能会完全阻止你的网站显示此提示。如果发生这种情况，你会在地址栏中看到一个图标提醒你。
> 
> 目前无法绕过此问题，但你可以在其他浏览器中测试功能，或者将代码部署到测试服务器（这可以是你机器上的本地服务器、虚拟机或实际的互联网服务器）。

## 地理位置方法

借助地理位置，你可以确定用户的当前位置。你还可以收到位置变更的通知，例如，这可以用于提供实时驾驶路线的 Web 应用程序。

这些不同的任务通过地理位置 API 中当前可用的三个方法来控制：

- getCurrentPosition
- watchPosition
- clearWatch

我们将重点介绍第一个方法，getCurrentPosition。

## 使用 Modernizr 检查支持

在尝试使用地理位置之前，我们应该确保访问者的浏览器支持它。我们可以使用 Modernizr 来做到这一点。

我们将先创建一个名为 determineLocation 的函数。我们将其放在自己的 JavaScript 文件 geolocation.js 中，并在页面中引入了该文件。

在函数内部，我们将首先使用 Modernizr 检查是否支持地理位置：

```
function determineLocation() {
  if (Modernizr.geolocation) {
    navigator.geolocation.getCurrentPosition(displayOnMap);
  } else {
    // geolocation is not supported in this browser
  }
}
```

让我们逐行检查：

我们声明一个名为 determineLocation 的函数来包含我们的位置检查代码。

我们检查 Modernizr 对象的 geolocation 属性，以查看当前浏览器是否支持地理位置。有关 Modernizr 对象工作原理的更多信息，请参阅附录 A。如果支持地理位置，我们继续到第三行，即 if 语句内部。如果不支持地理位置，我们进入 else 语句内部的代码。

让我们假设支持地理位置。





## 获取当前位置

getCurrentPosition 方法接受一个、两个或三个参数。以下是根据 W3C 地理位置 API 规范对该方法定义的摘要：²

```
void getCurrentPosition(successCallback, errorCallback, options);
```

只有第一个参数 successCallback 是必需的。successCallback 是你希望在确定位置后调用的函数名称。

在我们的示例中，如果成功找到位置，displayOnMap 函数将被调用并传入一个新的 Position 对象。这个 Position 对象将包含设备的当前位置。

## 什么是回调？

回调是作为参数传递给另一个函数的函数。回调会在父函数执行完毕后执行。在 getCurrentPosition 的情况下，successCallback 只有在 getCurrentPosition 完成且位置已确定后才会运行。

有关回调的更多信息，请参阅 Mike Vollmer 在 recurial.com 上的这篇文章。⁶

## 地理位置的 Position 对象

让我们仔细看看地理位置 API 中定义的 Position 对象。Position 对象有两个属性：一个包含位置的坐标（coords），另一个包含确定位置时的地理位置 API 时间戳（timestamp）：

```
interface Position {
    readonly attribute Coordinates coords;
    readonly attribute DOMTimeStamp timestamp;
};
```

## 规范接口

HTML5、CSS3 及相关规范包含大量类似上面的“接口”。乍一看它们可能令人生畏，但别担心。它们只是对可以进入某个属性、方法或对象的所有内容的摘要性描述。大多数时候含义都很清楚——如果不清楚，它们总是伴随着属性的文本描述。

但是纬度和经度存储在哪里？它们在 coords 对象中。coords 对象也在 W3C 地理位置规范中定义。它实现了一个名为 Coordinates 的接口，以下是它的属性：

```
interface Coordinates {
    readonly attribute double latitude;
    readonly attribute double longitude;
    readonly attribute double? altitude;
    readonly attribute double accuracy;
    readonly attribute double? altitudeAccuracy;
    readonly attribute double? heading;
    readonly attribute double? speed;
};
```

某些属性中 double 后面的问号仅仅意味着不能保证该属性一定存在。如果浏览器无法获取这些属性，它们的值将为 null。例如，很少有计算机或移动设备包含高度计——因此大多数时候地理位置调用不会返回高度值。唯一三个保证存在的属性是纬度、经度和精度。

纬度和经度不言自明，会给你期望的结果：用户的纬度和经度。accuracy 属性以米为单位告诉你纬度和经度信息的准确程度。

altitude 属性是以米为单位的高度，altitudeAccuracy 属性是高度的精度，也以米为单位。

heading 和 speed 属性仅在跟踪用户多个位置时才相关。例如，如果我们提供实时骑行或驾驶路线，这些属性就会很重要。如果存在，heading 告诉我们用户相对于真北移动的方向（以度为单位）。而 speed，如果存在，告诉我们用户移动的速度（米/秒）。

## 获取纬度和经度

我们的 successCallback 设置为 displayOnMap 函数。这个函数如下所示：

```
function displayOnMap(position) {
    var latitude = position.coords.latitude;
    var longitude = position.coords.longitude;
    } // Let's use Google Maps to display the location
```

我们函数的第一行从 API 传递给我们回调的 Position 对象中获取 Coordinates 对象。对象中有 latitude 属性，我们将其存储在名为 latitude 的变量中。我们对经度也做同样的操作，将其存储在名为 longitude 的变量中。

## 使用 Google Maps API

为了在地图上显示用户的位置，我们将使用 Google Maps JavaScript API。不过，在使用之前，我们需要在 HTML 页面中添加对它的引用。我们不需要下载 Google Maps JavaScript 库并将其存储在服务器上，而是可以指向 Google 公开提供的 API 版本：

```
<!-- google maps API-->
<script type="text/javascript"
<script src="https://maps.googleapis.com/maps/api/js?key=API_KEY">
</script>
</body>
</html>
```

## 在哪里获取 API 密钥

你可能已经注意到，代码中指向 Google Maps API 的链接带有参数 key=API_KEY。

虽然 Google Maps API 在没有 API 密钥的情况下也能工作，但最好还是获取一个。获取 API 密钥的说明可以在 Google Maps 文档中找到。⁷

## 加载地图

现在我们已经包含了 Google Maps JavaScript 文件，首先，需要在页面中添加一个用于容纳地图的元素；其次，需要提供一种方式让用户通过点击按钮来调用我们的 determineLocation 方法。

为了处理第一步，让我们在 The HTML5 Herald 的侧边栏中，在三个广告框下方创建第四个框。我们将像处理其他所有广告一样，将其包裹在 article 元素中。在其中，我们将创建一个名为 mapDiv 的 div，以及一个带有按钮的表单，供用户点击以显示其位置。我们还将添加一个标题，告诉用户我们要查找什么：

```
<article class="ad-ad4">
<div id="mapDiv">
<h1>Where in the world are you?</h1>
<form id="geoform">
<input type="button" id="geobutton" value="Tell us!">
</form>
</div>
</article>
```

我们还将为这个新 HTML 添加一些样式：

```
.ad4 {
    position: relative;
}

.no-geolocation .ad4 {
    display: none;
}

.ad4 h1 {
    font-size: 20px;
    font-family: AcknowledgmentMedium;
    text-align: center;
}
```

图 11.2 展示了我们新侧边栏框的外观。

![](img/2b138c20966528ff3745bbe6412f8a7f_299_0.png)

图 11.2. 使用户能够告诉我们其位置的新小部件

第二步是在点击按钮时调用 determineLocation。首先，我们获取按钮本身。然后，我们将函数附加到按钮的点击事件：

```
var geobutton = document.getElementById('geobutton');
geobutton.addEventListener('click', determineLocation);
```

有了这段代码，每当点击按钮时，determineLocation 就会被调用。

## 在 Google Maps 中显示我们的位置

现在，让我们回到 displayOnMap 函数，处理实际显示地图的细节。首先，我们将创建一个 myOptions 变量来存储一些要传递给 Google Maps 的选项：

```
function displayOnMap(position) {
var latitude = position.coords.latitude;
var longitude = position.coords.longitude;

// Let's use Google Maps to display the location
var myOptions = {
zoom: 14,
mapTypeId: google.maps.MapTypeId.ROADMAP
};
};
```

我们将设置的第一个选项是缩放级别。要查看完整的地球地图，请使用缩放级别 0。缩放级别越高，你离位置就越近，你的框架（或视口）就越小。我们将使用缩放级别 14 来放大到街道级别。

我们将设置的第二个选项是要显示的地图类型。我们可以从以下选项中选择：

- google.maps.MapTypeId.ROADMAP
- google.maps.MapTypeId.SATELLITE
- google.maps.MapTypeId.HYBRID
- google.maps.MapTypeId.TERRAIN

如果你以前使用过 Google Maps 网站，你会对这些地图类型很熟悉。ROADMAP 是默认值，而 SATELLITE 显示照片图块。HYBRID 是 ROADMAP 和 SATELLITE 的组合，TERRAIN 将显示海拔和水体等元素。我们将使用默认值 ROADMAP。

![](img/2b138c20966528ff3745bbe6412f8a7f_300_0.png)

现在我们已经设置了选项，是时候创建地图了！我们通过使用 new google.maps.Map() 创建一个新的 Google Maps 对象来实现这一点。





我们传递的第一个参数是DOM方法getElementById的结果，我们使用它来获取包含触发我们地理位置调用的按钮的表单。将此方法的结果传递给新的Google地图意味着调用的地图将放置在该元素内部，用Google地图替换表单。

我们传递的第二个参数是我们刚刚设置的选项集合。我们将生成的Google地图对象存储在名为map的变量中：

```
function displayOnMap(position) {
var latitude = position.coords.latitude;
var longitude = position.coords.longitude;

// Let's use Google Maps to display the location
var myOptions = {
zoom: 14,
mapTypeId: google.maps.MapTypeId.ROADMAP
};

var map = new google.maps.Map(document.getElementById("geoForm"),
myOptions);
```

现在我们有了地图，让我们添加一个标记，标记我们为用户找到的位置。标记是我们在Google地图上看到的那个小红色图钉，用于标记我们的位置。

为了创建一个新的Google地图标记对象，我们需要传递给它另一种对象：一个google.maps.LatLng对象——这只是纬度和经度的容器。第一行新代码通过调用new google.maps.LatLng并将纬度和经度变量作为参数传递给它来创建这个对象。

现在我们有了google.maps.LatLng对象，可以创建标记了。我们调用new google.maps.Marker，然后在两个花括号（{}）之间将position设置为LatLng对象，map设置为地图对象，title设置为"Hello World!"。当我们将鼠标悬停在标记上时，将显示title：

```
function displayOnMap(position) {
var latitude = position.coords.latitude;
var longitude = position.coords.longitude;

// Let's use Google Maps to display the location
var myOptions = {
zoom: 14,
mapTypeId: google.maps.MapTypeId.ROADMAP
};
var map = new google.maps.Map(document.getElementById("geoForm"),
myOptions);
var initialLocation = new google.maps.LatLng(latitude, longitude);
var marker = new google.maps.Marker({
position: initialLocation,
map: map,
title: "Hello World!"
});
```

最后一步是将我们的地图居中于初始点，我们通过使用LatLng对象调用map.setCenter来实现：

```
map.setCenter(initialLocation);
```

您可以在在线文档中找到关于Google地图JavaScript API版本3的大量文档。9

## 关于旧版移动设备的最后一点

虽然W3C地理位置API在当前移动设备浏览器中得到了良好支持，但您可能需要考虑旧版移动设备并支持所有可用的地理位置API。如果是这种情况，您应该查看开源库geo-location-javascript。10

## 离线Web应用程序

访问我们网站的访客越来越经常外出。由于许多人一直在使用移动设备，假设我们的访客始终拥有活跃的互联网连接是不明智的。如果我们的访客即使在离线状态下也能浏览我们的网站或使用我们的Web应用程序，那该多好？幸运的是，我们可以通过离线Web应用程序来满足这一需求。

HTML5的离线Web应用程序允许我们离线与网站交互。这听起来可能像是一个矛盾：Web应用程序按定义是在线存在的。但是，越来越多的基于Web的应用程序可以从离线可用性中受益。您可能使用基于Web的电子邮件客户端，例如Gmail；在地铁上通勤上班时，能够在应用程序中撰写草稿，那该多有用？在线待办事项列表、联系人管理器或办公应用程序呢？这些都是从在线状态中受益的应用程序示例，但如果我们在隧道中断网连接，我们希望能够继续使用它们。

离线Web应用程序规范在以下浏览器中受支持：

- Safari 4+
- Chrome 5+
- Firefox 3.5+
- Opera 10.6+
- iOS (Mobile Safari) 2.1+
- Android 2.0+

目前在所有版本的IE中都不受支持。

## 工作原理：HTML5应用程序缓存

离线Web应用程序通过利用所谓的应用程序缓存来工作。应用程序缓存可以将您的整个网站离线存储：所有的JavaScript、HTML和CSS，以及您的图片和资源。

这听起来很棒，但您可能会想，当发生更改时会怎样？这就是应用程序缓存的妙处：每当用户在线访问您的页面时，您的应用程序都会自动更新。如果您的任何文件中即使只有一个字节的数据发生了更改，应用程序缓存也会重新加载该文件。

> ### 应用程序缓存与浏览器缓存
>
> 浏览器维护自己的缓存以加快网站加载速度；但是，这些缓存仅用于避免重新加载给定文件——而不是在没有互联网连接时使用。即使页面的所有文件都被浏览器缓存也是如此。如果您在断网时尝试点击链接，您将收到一条错误消息。

使用离线Web应用程序，我们有能力告诉浏览器哪些文件应该被缓存或从网络获取，以及在缓存失败时我们应该回退到什么。它使我们对网站的缓存方式有了更多控制权。

## 设置您的网站以离线工作

制作离线Web应用程序有三个步骤：

- 1. 创建一个cache.appcache清单文件。
- 2. 确保清单文件使用正确的内容类型提供。
- 3. 将所有HTML文件的manifest属性指向cache.appcache。

HTML5 Herald实际上根本不是一个应用程序，因此没有真正的必要提供离线功能。然而，这样做足够简单，也没有真正的缺点，因此我们将介绍使其可离线使用的步骤，以说明如何操作。

## cache.appcache文件

尽管名字听起来很花哨，cache.appcache文件实际上只不过是一个遵循特定格式的文本文件。您可以随意命名该文件（cache.appcache、mysite.appcache、herald.appcache等），只要扩展名是.appcache即可。

以下是一个简单的cache.appcache文件示例：

```
CACHE MANIFEST
CACHE:
index.html
photo.jpg
main.js
NETWORK:
*
```

cache.appcache文件的第一行必须是CACHE MANIFEST。在这一行之后，我们输入CACHE：，然后列出我们希望存储在访客硬盘上的所有文件。这个CACHE:部分也称为显式部分（因为我们明确告诉浏览器缓存这些文件）。

首次访问页面时，访客的浏览器会制作该部分中定义的所有文件的本地副本。在后续访问中，浏览器将加载文件的本地副本。

在列出我们希望离线存储的所有文件后，我们可以指定一个在线白名单。这将定义任何永远不应该离线存储的文件——通常是因为它们的内容需要互联网访问才能有意义。例如，您可能有一个PHP脚本lastTenTweets.php，它从Twitter获取您最近十条更新并在HTML页面上显示它们。该脚本只能在在线状态下拉取您最近十条推文，因此将页面离线存储没有意义。

此部分的第一行是单词NETWORK。NETWORK部分中指定的任何文件在用户在线时都将始终重新加载，并且永远不会离线可用。

示例在线白名单部分的样子如下：

```
NETWORK:
lastTenTweets.php
```

与显式部分不同，在显式部分中我们必须费力地列出每个想要离线存储的文件，而在在线白名单部分，我们可以使用一个快捷方式：通配符*。这个星号告诉浏览器，任何未在显式部分中提及（因此未存储在应用程序缓存中）的文件或URL都应该从服务器获取。

以下是一个使用通配符的在线白名单部分示例：

```
NETWORK:
*
```

> ### 所有文件都必须包含
>
> 您网站中的每个URL都必须在.appcache文件中得到处理，甚至包括您链接到的URL。如果在清单文件中未得到处理，该资源或URL将无法加载，即使您在线。为了避免此问题，您应该在NETWORK部分使用*（星号）。




你也可以通过在行首使用 #（井号）向 .appcache 文件添加注释。# 之后的所有内容都将被忽略。要小心避免将注释作为 .appcache 文件的第一行；如前所述，第一行必须是 CACHE MANIFEST。不过，你可以在任何其他行添加注释。

在 .appcache 文件中添加带有版本号的注释是一种良好做法（我们稍后会解释原因）：

```
CACHE MANIFEST
### version 0.1

CACHE:
index.html
photo.jpg
main.js

NETWORK:
*
```

## 在服务器上设置内容类型

使网站可离线使用的下一步是确保服务器配置正确以提供清单文件。这是通过设置服务器提供的内容类型（连同 .appcache 文件）来完成的（我们在第 5 章讨论过内容类型，如果需要复习，可以随时回到那里）。

假设你使用的是 Apache Web 服务器，请将以下内容添加到 .htaccess 文件中：

```
AddType text/cache-manifest .manifest
```

## 将 HTML 指向清单文件

使网站可离线使用的最后一步是将 HTML 页面指向清单文件。我们通过在每个页面的 html 元素上设置 manifest 属性来实现：

```
<!DOCTYPE html>
<html manifest="cache.appcache">
```

完成这些操作后，我们就完成了！我们的网页现在可以离线使用。更棒的是，由于页面查看后未更改的任何内容都将被本地存储，我们的页面加载速度将大大提升——即使访问者在线时也是如此。

> ## 在每个页面上设置 manifest 属性
> 
> 网站上的每个 HTML 页面都必须在 html 元素上设置 `manifest` 属性。请确保这样做，否则你的应用程序可能不会存储在应用程序缓存中！虽然整个应用程序只应有一个 `.appcache` 文件，但 Web 应用程序的每个 HTML 页面都需要 `<html manifest="cache.appcache">`。

## 申请离线存储网站的权限

与地理位置一样，当网站使用 `cache.appcache` 文件时，浏览器会提供权限提示。不过，与地理位置不同，并非所有浏览器都需要这样做。当存在提示时，它会要求用户确认是否希望网站可离线使用。图 11.3 显示了 Firefox 中的提示外观。

![](img/2b138c20966528ff3745bbe6412f8a7f_307_0.png)

图 11.3. 允许离线 Web 应用程序存储的提示

## 离线测试

完成制作离线网站的三个步骤后，我们可以通过离线来测试页面。Firefox 和 Opera 提供了一个菜单选项，允许你离线工作，因此无需断开互联网连接。（请注意，这些浏览器中需要启用菜单栏，否则将无法工作）。在 Firefox 中，执行此操作的方法是转到 **文件 > 离线工作**，如图 11.4 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_308_0.png)

图 11.4. 使用 Firefox 的离线工作模式测试离线 Web 应用程序

然而，虽然从浏览器菜单离线很方便，但在测试离线 Web 应用程序时，最好完全关闭网络连接。

## 测试应用程序缓存是否正在存储你的网站

离线是检查应用程序缓存是否正常工作的好方法，但为了进行更深入的调试，我们需要更精细的工具。幸运的是，Chrome 的 Web Inspector 工具具有用于检查应用程序缓存的一些出色功能。

要检查 cache.appcache 文件是否具有正确的内容类型，请在 Chrome 中执行以下步骤（http://html5laboratory.com/s/offline-application-cache.html 提供了一个可供跟进的示例）：

- 1. 在 Chrome 中导航到主页的 URL。
- 2. 打开 Web Inspector（单击扳手图标，然后选择工具 > 开发者工具）。
- 3. 单击控制台选项卡，查找与 cache.appcache 文件相关的任何错误。如果一切正常，你应该会看到一行以“Document loaded from Application Cache with manifest”开头，并以 cache.appcache 文件路径结尾。如果有任何错误，它们会显示在控制台中，因此请留意控制台中的错误或警告。
- 4. 单击资源选项卡。
- 5. 展开应用程序缓存部分。你的域（在我们的示例中为 www.html5laboratory.com）应该被列出。
- 6. 单击你的域。右侧应列出存储在 Chrome 应用程序缓存中的所有资源，如图 11.5 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_309_0.png)

图 11.5. 查看存储在 Chrome 应用程序缓存中的内容

## 使 The HTML5 Herald 可离线使用

现在我们了解了使网站可离线使用所需的要素，让我们在 The HTML5 Herald 上练习所学内容。第一步是创建 herald.appcache 文件。你可以使用 Mac 上的 TextEdit 或 Windows 上的 Notepad 等程序来创建它，但必须确保文件格式为纯文本。如果你使用的是 Windows，那你走运了！只要使用 Notepad 创建此文件，它就会已经格式化为纯文本。要在 Mac 的 TextEdit 中将文件格式化为纯文本，请选择 格式 > 转为纯文本。在文件顶部包含 CACHE MANIFEST 行来开始你的文件。

接下来，我们在以单词 CACHE: 开头的显式部分中添加所有希望可离线使用的资源。必须在此部分列出所有文件。由于网站上没有任何内容需要网络访问（嗯，有一个*东西*，但我们稍后会提到），我们只需在 NETWORK 部分添加一个星号，以捕获可能在显式部分中遗漏的任何文件。

以下是我们 herald.appcache 文件的摘录：

```
CACHE MANIFEST
#v1

CACHE:
index.html
register.html

js/hyphenator.js
js/modernizr-1.7.min.js
css/screen.css
css/styles.css
images/bg-bike.png
images/bg-form.png
:
fonts/League_Gothic-webfont.eot
fonts/League_Gothic-webfont.svg
:

NETWORK:
*
```

将所有资源添加到文件后，将其另存为 herald.appcache。确保扩展名设置为 .appcache，而不是 .txt 或其他格式。

然后，如果你尚未这样做，请配置服务器以适当的内容类型提供清单文件。

最后一步是在我们的两个 HTML 页面的 html 元素中添加 manifest 属性。

我们将 manifest 属性添加到 index.html 和 register.html 中，如下所示：

```
<!DOCTYPE html>
<html lang="en" manifest="herald.appcache">
```

一切就绪！现在我们可以随意浏览 The HTML5 Herald，无论是否有互联网连接。

## 离线 Web 应用程序存储的限制

虽然离线 Web 应用程序规范中未为应用程序缓存定义具体的存储限制，但它确实指出浏览器应创建并强制执行存储限制。作为一般规则，假设你可用的空间不超过 5MB。

我们指定为离线存储的几个文件是视频文件。取决于视频文件的大小，让它们可离线使用可能意义不大，因为它们可能会超过浏览器的存储限制。

在这种情况下，我们可以怎么办？我们可以将大型视频文件放在 NETWORK 部分，但然后当浏览器尝试在离线时拉取视频时，用户只会看到一个不愉快的错误。

更好的替代方案是使用 appcache 文件的一个可选部分：回退部分。

## 回退部分

回退部分允许我们定义当资源加载失败时用户将看到的内容。在 The HTML5 Herald 的例子中，与其将视频文件离线存储并将其放在显式部分，不如利用回退部分更合理。

回退部分中的每一行都需要两个条目。第一个是你想为其提供回退内容的文件。你可以指定特定文件，也可以指定部分路径，例如 media/，它将引用 media 文件夹中位于任何文件。第二个条目是你希望在指定文件加载失败时显示的内容。

如果文件无法加载，我们可以提供电影第一帧的静态图片代替。我们将使用部分路径 media/ 来一次性为两个视频文件定义回退：


```
FALLBACK:
media/images/ford-plane-still.png
/ offline.html
```

当然，这是多余的，因为，如你在第5章中所了解的，HTML5 video元素已经包含一个回退图像，以便在视频无法加载时显示。

为了进一步练习这个概念，让我们添加另一个回退。如果我们的页面都无法加载，定义一个回退文件来告知网站处于离线状态将会很不错。我们可以创建一个简单的offline.html文件：

```
<!DOCTYPE html>
<html lang="en" manifest="/herald.appcache">
<head>
<meta charset="utf-8">
<title>You are offline!</title>
<link rel="stylesheet" href="css/styles.css?v=1.0" />
</head>
<body>
<h1>Sorry, we are now offline!</h1>
</body>
</html>
```

在缓存清单的回退部分中，我们现在可以指定/，它将匹配站点上的任何页面。如果任何页面加载失败或不在应用缓存中，它将回退到offline.html页面：

> **Safari 5**
> 
> Safari 5中存在一个bug，其中.mp3和.mp4等媒体文件无法从离线应用缓存加载。

## 刷新缓存

你在清单的显式部分中指定的文件将被缓存，直到另行通知。这在开发过程中可能会引起麻烦：你可能会修改一个文件，却发现无法在页面上看到更改，从而感到困惑。

更重要的是，一旦你的文件部署到实时网站上，你就会希望有一种方法告诉浏览器它们需要更新应用缓存。这可以通过修改herald.appcache文件来完成。当浏览器加载一个它已经拥有.appcache文件的站点时，它会检查清单文件是否已更改。如果没有更改，它会假设其现有的应用缓存足以运行应用程序，因此不会下载任何其他内容。如果.appcache文件已更改，浏览器将通过重新下载所有指定的文件来重建应用缓存。

这就是为什么我们在herald.appcache的注释中指定了一个版本号。这样，即使文件列表保持完全相同，我们也有办法向浏览器指示它们应该更新应用缓存；我们只需要递增版本号即可。

## 缓存缓存

这听起来可能很荒谬，但你的离线站点访问herald.appcache文件本身可能会被浏览器缓存。你可能会问，为什么呢？因为HTTP处理缓存的方式。

为了总体上加快网页性能，浏览器会根据HTTP规范中规定的规则执行缓存。¹ 你需要知道这些规则的什么？浏览器会接收某些HTTP标头，包括Expires标头。这些Expires标头告诉浏览器文件何时应从缓存过期以及何时需要从服务器更新。

如果你的服务器提供带有缓存指令的清单文件（这通常是静态文件的默认设置），浏览器会很高兴使用其缓存的文件版本，而不是从服务器获取你的更新版本。结果，它将跳过重新下载任何应用程序文件，因为它认为清单没有更改！

如果你发现无法强制浏览器刷新其应用缓存，请尝试清除常规浏览器缓存。你也可以更改服务器设置，以发送明确指令不缓存herald.appcache文件。

如果你的站点Web服务器运行的是Apache，你可以通过将以下内容添加到.htaccess文件中来告诉Apache不要缓存herald.appcache文件：

```
<Files herald.appcache>
ExpiresActive On
ExpiresDefault "access"
</Files>
```

<Files herald.appcache>条目告诉Apache仅将以下规则应用于herald.appcache文件。ExpiresActive On和ExpiresDefault "access"的组合强制Web服务器始终从缓存中过期herald.appcache文件。其效果是herald.appcache文件永远不会被浏览器缓存。

## 我们在线吗？

有时你需要知道用户是在离线还是在线查看页面。例如，在Web邮件应用中，在线时保存草稿涉及将其发送到服务器以保存在数据库中；但在离线时，你希望将该信息本地保存，并等到用户重新上线时再将其发送到你的服务器。

离线Web应用程序API提供了一些方便的方法和事件来管理此功能。对于HTML5 Herald，你可能已经注意到页面在离线时也能正常工作：你可以从主页导航到注册表单，播放视频，并且通常可以毫无困难地随意操作。但是，当你尝试使用本章前面构建的地理位置小部件时，情况就不太理想了。这很合理——没有互联网连接，我们的页面无法确定你的位置（除非你的设备有GPS），更不用说与Google Maps通信以检索地图了。让我们看看如何修复这个问题。我们希望向用户提供一条消息，指示此功能在离线时不可用。这实际上非常简单——支持离线Web应用程序的浏览器会让你访问navigator.onLine属性，如果浏览器在线则该属性为true，如果不在线则为false。以下是我们在determineLocation方法中使用它的方式：

```
function determineLocation() {
    if (navigator.onLine) {
        // find location and call displayOnMap
    } else {
        alert("You must be online to use this feature.");
    }
}
```

试试看。使用Firefox或Opera，导航到页面并单击按钮以加载地图。一旦你确认它正常工作，选择“脱机工作”并重新加载页面；现在再试着单击按钮。这次你会收到一条有用的消息，告诉你需要上线才能访问地图。

其他可能对你有用的功能包括当浏览器上线或离线时触发的事件。这些事件在window元素上触发，简单地称为window.online和window.offline。例如，这些事件可以让你的脚本响应状态变化：在上线时将信息同步到服务器，或在离线时将数据本地保存。

还有其他一些用于处理应用缓存的事件和方法，但我们在这里介绍的都是最重要的。它们足以让大多数网站和应用程序在离线时毫无问题地运行。

## 延伸阅读

- WHATWG 离线Web应用程序规范¹²
- HTML5 Laboratory的“使用缓存清单实现离线工作”¹³
- Opera的离线应用程序开发者指南^14
- Peter Lubbers关于离线Web应用程序的SlideShare演示文稿^15
- Mark Pilgrim关于离线Web应用程序的演练^16
- Safari的离线应用程序编程指南^17

## Web 存储

Web Storage API定义了如何在用户的计算机或设备上本地保存数据的标准。在Web Storage标准出现之前，Web开发人员通常将用户信息存储在Cookie中，或通过使用插件。有了Web Storage，我们现在有了一个标准化的定义，用于存储由我们的网站或Web应用程序创建的最多5MB的数据。更棒的是，Web Storage已经在Internet Explorer 8.0中可用！

Web Storage是离线Web应用程序的绝佳补充，因为在离线工作时你需要一个地方来存储所有这些用户数据，而Web Storage正好提供了这个功能。

Web Storage在以下浏览器中受支持：

- Safari 4+
- Chrome 5+
- Firefox 3.6+
- Internet Explorer 8+
- Opera 10.5+
- iOS (Mobile Safari) 3.2+
- Android 2.1+

### 两种存储方式

HTML5 Web Storage有两种：会话存储和本地存储。





## 会话存储

**会话存储** 让我们能够跟踪特定于一个窗口或标签页的数据。它允许我们隔离每个窗口或标签页中的信息。即使用户在两个窗口（或两个标签页）中访问同一个网站，每个窗口（或标签页）都会有自己的独立会话存储对象，因此拥有独立、分离的数据。

会话存储不是持久的——它仅在用户在特定网站上的会话期间有效（换句话说，仅在浏览器窗口或标签页打开并查看该网站的时间内有效）。

## 本地存储

与会话存储不同，**本地存储** 允许我们通过浏览器将持久数据保存到用户的计算机上。当用户在稍后的日期重新访问网站时，任何保存到本地存储的数据都可以被检索。

考虑在线购物：用户在多个窗口或标签页中打开同一个网站并不罕见。假设你在购买鞋子，并且想要比较两个品牌的价格和评论。你可能为每个品牌打开一个窗口，但无论你在寻找什么品牌或款式的鞋子，你总是会搜索相同的鞋码。在每个新窗口中重复这部分搜索很麻烦。

本地存储可以帮助。与其要求用户每次启动新窗口时都指定他们正在浏览的鞋码，不如我们将此信息存储在本地存储中。这样，当用户打开新窗口以浏览另一个品牌或款式时，结果就会只显示该鞋码可用的商品。此外，因为我们将信息存储到用户的计算机上，所以当他们稍后访问该网站时，我们将能够访问此信息。

![](img/2b138c20966528ff3745bbe6412f8a7f_317_0.png)

## 本地存储与 Cookie

乍一看，本地存储似乎与 HTTP Cookie 起着类似的作用，但有几个关键区别。首先，Cookie 旨在服务器端读取，而本地存储仅在客户端可用。如果你需要服务器端代码基于某些保存的值做出不同反应，Cookie 是首选。然而，Cookie 会随每个 HTTP 请求发送到你的服务器——这在带宽方面可能会导致显著的开销。另一方面，本地存储只是放在用户的硬盘上等待被读取，因此使用它不需要任何成本。（但如果你愿意，也可以使用 Ajax 请求将本地存储中存储的内容发送到服务器。）

此外，使用本地存储我们有显著更多的空间来存储数据。使用 Cookie，我们总共只能存储 4KB 的信息。使用本地存储，最大值要大得多，尽管在桌面和移动设备之间略有不同。在桌面上，Chrome、Opera、Firefox 和 IE 的最大值为 10MB，Safari 为 5MB。在移动设备上，Android 的最大值为 2MB，移动 Safari 和 iOS 为 5MB，Chrome 和 Firefox 在移动设备上为 10MB。

## Web 存储数据的样子

保存在 Web 存储中的数据以键/值对的形式存储。以下是一些简单键/值对的示例：

- 键: name, 值: Alexis
- 键: painter, 值: Picasso
- 键: email, 值: info@me.com

## 获取和设置我们的数据

与 Web 存储最相关的方法定义在一个名为 Storage 的对象中。以下是 Storage 的完整定义：18

```
interface Storage {
  readonly attribute unsigned long length;
  DOMString key(in unsigned long index);
  getter any getItem(in DOMString key);
  setter creator void setItem(in DOMString key, in any value);
  deleter void removeItem(in DOMString key);
  void clear();
};
```

我们将讨论的第一个方法是 getItem 和 setItem。我们通过调用 setItem 将键/值对存储在本地或会话存储中，并通过调用 getItem 从键中检索值。

如果我们想将数据存储在会话存储中或从中检索数据，我们只需在 sessionStorage 全局对象上调用 setItem 或 getItem。如果我们想改用本地存储，我们会在 localStorage 全局对象上调用 setItem 或 getItem。在接下来的示例中，我们将项目保存到本地存储。

当我们使用 setItem 方法时，必须指定要保存值的键以及值本身。例如，如果我们想将值 "6" 保存在键 "size" 下，我们会这样调用 setItem：

```
localStorage.setItem("size", "6");
```

要检索我们存储到 "size" 键的值，我们将使用 getItem 方法，仅指定键：

```
var size = localStorage.getItem("size");
```

## 转换存储的数据

Web 存储将所有值都存储为字符串，因此如果你需要将它们用作其他类型，例如数字甚至对象，你将不得不转换它们。要将字符串转换为数值，我们可以使用 JavaScript 的 parseInt 方法。

在我们的鞋码示例中，返回并存储在 size 变量中的值实际上是字符串 "6"，而不是数字 6。要将其转换为数字，我们使用 parseInt：

```
var size = parseInt(localStorage.getItem("size"));
```

## 捷径方式

我们可以很高兴地继续使用 getItem(key) 和 setItem(key, value)；但是，有一个捷径可以用来保存和检索数据。

与其说 localStorage.getItem(key)，不如直接说 localStorage[key]。例如，我们可以重写我们对鞋码的检索：

```
var size = localStorage["size"];
```

与其说 localStorage.setItem(key, value)，不如说 localStorage[key] = value：

```
localStorage["size"] = 6;
```

> **超出键**
> 
> 如果你请求对从未保存过的键调用 getItem 会发生什么？在这种情况下，getItem 将返回 null。

## 移除项目和清除数据

要从 Web 存储中移除特定项目，我们可以使用 removeItem 方法。我们传递要移除的键，它将移除键及其值。

要移除我们的网站在用户计算机上存储的所有数据，我们可以使用 clear 方法。这将删除我们域中存储的所有键和所有值。

## 存储限制

Internet Explorer “允许 Web 应用程序存储近 10MB 的用户数据。” 19 Chrome、Safari、Firefox 和 Opera 都允许最多 5MB 的用户数据，这是 W3C 规范建议的数量。这个数字可能会随时间演变，因为规范本身指出：“建议每个源的大部分任意限制为五兆字节。欢迎实现反馈，并将在未来用于更新此建议。” 此外，Opera 允许用户配置分配给 Web 存储的磁盘空间大小。

与其担心每个浏览器有多少存储空间，不如在保存重要数据之前测试是否超出了配额。测试的方法是捕获 QUOTA_EXCEEDED_ERR 异常。以下是我们可以这样做的一个示例：

```
try {
  sessionStorage["name"] = "Susan";
} catch (exception) {
  if (exception == QUOTA_EXCEEDED_ERR) {
    // we should tell users that their quota has been exceeded.
  }
}
```

![](img/2b138c20966528ff3745bbe6412f8a7f_321_0.png)

## 尝试捕获异常

有时我们的代码中会出现问题。API 设计者知道这一点，为了减轻这些问题的影响，他们依赖异常。当发生意外情况时，就会出现异常。API 的作者可以定义特定的异常，在特定问题发生时抛出。然后，使用这些 API 的开发人员可以决定如何响应给定类型的异常。

为了响应异常，我们可以将我们认为可能抛出异常的任何代码包装在 try/catch 块中。这的工作方式与你可能预期的一样：首先，你尝试做某事。如果它因异常而失败，你可以捕获该异常并尝试优雅地恢复。

要了解有关 try/catch 块的更多信息，请参阅 Mozilla 开发者网络 JavaScript 参考中的“try...catch”文章。20

## 安全注意事项

Web 存储具有所谓的基于源的安全性，这意味着通过 Web 存储从给定域存储的数据只能被该域的页面访问。不可能访问由不同域存储的任何 Web 存储数据。例如，假设我们控制域 html5isgreat.com，并且我们存储


使用本地存储在该网站上创建的数据。另一个域（例如，google.com）无法访问 html5isgreat.com 存储的任何数据。同样，html5isgreat.com 也无法访问 google.com 保存的任何本地存储数据。

## 将 Web Storage 添加到 HTML5 Herald

我们可以使用 Web Storage 在注册页面上添加一个“记住此电脑”复选框。这样一来，用户注册后，网站上未来可能需要填写的表单将已经包含这些信息。

让我们定义一个函数，用于获取表单中姓名和电子邮件地址输入元素的值：

```
function saveData() {
 var name = document.getElementById("name").value;
 var email = document.getElementById("email").value;
 }
```

在这里，我们将电子邮件和姓名表单字段的值分别存储在名为 email 和 name 的变量中。

一旦我们检索了两个输入元素中的值，下一步就是将这些值实际保存到 localStorage 中：

我们还要存储“记住我”复选框已被选中的事实，将此信息保存到本地存储中：

```
function saveData() {
 var name = document.getElementById("name").value;
 var email = document.getElementById("email").value;
 localStorage.setItem("name", name);
 localStorage.setItem("email", email);
 localStorage.setItem("remember", true);
 }
```

现在我们有了一个保存访问者姓名和电子邮件地址的函数，如果他们选中了**记住此电脑**复选框，就调用它。我们将通过监听复选框上的 change 事件来实现这一点；每当复选框的状态发生变化时，此事件都会触发，无论是由于单击复选框本身、单击其标签，还是键盘按键：

```
var rememberMe = document.getElementById("rememberme");
rememberMe.addEventListener("change", saveData, false);
```

### IE8 支持

为简单起见，本章中我们使用 addEventListener。该函数在所有主要现代浏览器中都受支持，IE8 除外。如果你查看本书的代码，会发现我们使用一个名为 addEvent 的简单辅助函数，如果支持 addEventListener 则使用它，否则使用一种称为 attachEvent 的旧方法——IE8 支持该方法。

接下来，让我们确保复选框实际上已被选中，因为当复选框未被选中时，change 事件也会触发：

```
function saveData() {
if (document.getElementById("rememberme").checked == true) {
var name = document.getElementById("name").value;
var email = document.getElementById("email").value;

localStorage["name"] = name;
localStorage["email"] = email;
localStorage["remember"] = true;
}
}
```

最后，让我们确保访问者的浏览器中存在 Web Storage：

```
function saveData() {
if (document.getElementById("rememberme").checked == true) {
var name = document.getElementById("name").value;
var email = document.getElementById("email").value;

localStorage["name"] = name;
localStorage["email"] = email;
localStorage["remember"] = true;
}
}
```

现在，只要支持本地存储，我们就会在复选框被选中时保存访问者的姓名和电子邮件。问题是，我们尚未对这些数据做任何实际处理！

让我们添加另一个函数来检查是否已保存姓名和电子邮件，如果已保存，则使用该信息填充相应的输入元素。如果在本地存储中将 remember 键设置为 true，我们还要预先选中“记住我”复选框：

```
function loadStoredDetails() {
  var name = localStorage["name"];
  var email = localStorage["email"];
  var remember = localStorage["remember"];

  if (name) {
    document.getElementById("name").value = name;
  }
  if (email) {
    document.getElementById("email").value = email;
  }
  if (remember === "true") {
    document.getElementById("rememberme").setAttribute("checked",
        "checked");
  }
}
```

同样，我们希望在采取这些操作之前检查浏览器是否支持 Web Storage：

```
function loadStoredDetails() {
  if (Modernizr.localstorage) {
    var name = localStorage["name"];
    var email = localStorage["email"];
    var remember = localStorage["remember"];

    if (name) {
      document.getElementById("name").value = name;
    }
    if (email) {
      document.getElementById("email").value = email;
    }
    if (remember == true) {
      document.getElementById("rememberme").setAttribute("checked",
          "checked");
    } else {
      // no support for Web Storage
    }
  }
}
```

在 rememberMe.js 的开头，我们在页面加载时调用 loadStoredDetails 函数：

```
loadStoredDetails();
```

现在，如果用户之前访问过页面并选中了“记住此电脑”，那么在后续访问页面时，他们的姓名和电子邮件将已经填充好。

作为最后一步，如果用户取消选中“记住我”复选框，我们应该清除之前保存的任何值：

```
if (document.getElementById("rememberme").checked == true) {
  var name = document.getElementById("name").value;
  var email = document.getElementById("email").value;
  localStorage.setItem("name", name);
  localStorage.setItem("email", email);
  localStorage.setItem("remember", "true");
} else {
    localStorage.clear();
}
// if they uncheck the "Remember me" checkbox, clear out
// all the values
```

## 使用 Web Inspector 查看我们的 Web Storage 值

我们可以使用 Safari 或 Chrome Web Inspector 来查看甚至更改我们本地存储的值。在 Safari 中，我们在 Storage 选项卡下查看存储的数据，如图 11.6 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_326_0.png)

图 11.6. 查看本地存储和会话存储中存储的值

在 Chrome 中，可以通过 Resources 选项卡查看数据。

由于用户拥有保存到其硬盘上的任何数据，如果他们选择这样做，实际上可以修改 Web Storage 中的数据。

让我们亲自试一下。在查看 register.html 页面时，如果在 Web Inspector 的 Storage 选项卡中双击电子邮件值，您实际上可以修改那里存储的值，如图 11.7 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_327_0.png)

图 11.7. 修改 Web Storage 中存储的值

作为开发者，我们无法阻止这种情况，因为用户拥有其计算机上的数据。然而，我们可以而且应该牢记，精通技术的用户有能力更改其本地存储数据。此外，Web Storage 规范指出，浏览器中显示的任何要求用户清除 Cookie 的对话框现在也应允许他们清除本地存储。其含义是，我们无法 100% 确定我们存储的数据是准确的，也无法确定它始终会存在。因此，敏感数据绝不应保存在本地存储中。

如果您想了解更多有关 Web Storage 的信息，可以参考以下几个资源：

- W3C 的 Web Storage 规范
- Mozilla 开发者网络的 Web Storage 文档
- IBM developerWorks 的 Web Storage 教程

21 http://dev.w3.org/html5/webstorage/#the-storage-interface
22 https://developer.mozilla.org/en/DOM/Storage
23 http://www.ibm.com/developerworks/xml/library/x-html5mobile2/

## 其他 HTML5 API

我们想简要提及一些其他 API，以让您了解它们是什么，并在您想了解更多时提供资源。

### Web Workers

全新的 Web Workers API 允许我们在后台运行大型脚本，而不会中断我们的主页面或 Web 应用。在 Web Workers 出现之前，不可能同时运行多个 JavaScript 脚本。您是否曾遇到过如图 11.8 所示的对话框？

![](img/2b138c20966528ff3745bbe6412f8a7f_328_0.png)

图 11.8. 运行时间过长的脚本会冻结整个页面

使用 Web Workers，我们应该会看到较少这类警告。新 API 允许我们捕获运行时间长且无需用户交互的脚本，并在后台与任何处理用户交互的其他脚本并发运行它们。在编程中，这个概念被称为 **线程**，而 Web Workers 为我们带来了类似线程的功能。每个“工作线程”处理自己的脚本片段，而不会干扰其他工作线程或页面的其余部分。为确保工作线程之间保持同步，API 定义了在工作线程之间传递消息的方式。

### Web Workers 支持的浏览器：

- Safari 4+
- Chrome 4+
- Firefox 3.5+
- IE10+
- Opera 11.5+
- Android 4.4+

### 要了解有关 Web Workers 的更多信息，请参见：

- HTML5 Rocks 文章“Web Workers 基础”^24
- Mozilla 开发者网络教程“使用 Web Workers”^25
- W3C Web Workers 规范^26



### Web 套接字

Web 套接字定义了一种“与远程主机进行双向通信的协议”。27 我们将避免深入探讨这个话题，原因有二。首先，此 API 对服务器端开发者非常有用，但对前端开发者和设计师来说相关性较低。其次，Web 套接字仍在开发中，并且实际上遇到了一些安全问题。由于这些问题，Firefox 4 和 Opera 11 已默认禁用 Web 套接字。28

Web 套接字在以下浏览器中受支持：

- Safari 7.1+
- Chrome 31+
- Firefox 34+
- Opera 26+
- iOS（移动 Safari）7.1+
- IE 10+
- Android 4.4+

Web 套接字目前在所有版本的 IE 和 Android 上均不受支持。

要了解有关 Web 套接字的更多信息，请参阅 W3C 的规范。29

### IndexedDB

有时，Web Storage API 提供的 5MB 存储空间和简单的键/值对将无法满足您的需求。如果您需要存储大量数据，并且数据之间存在更复杂的关系，那么您可能需要一套功能齐全的数据库来处理存储需求。

通常，数据库是服务器端特有的，但有一个针对客户端需求提出的数据库解决方案：Indexed Database API，简称 IndexedDB。

### Web SQL 怎么样？

之前还有一个名为 Web SQL 的额外数据库提案，但其规范不再更新。Web SQL 曾一度被视为可行的选择，但此后已被弃用，转而支持 IndexedDB。

IndexedDB 在以下浏览器中受支持：

- Safari 7.1+ 部分支持
- Firefox 10+
- Chrome 23+
- Opera 15+
- iOS 8 部分支持
- Android 4.4+
- IE 10+ 部分支持

如果您想了解更多信息，以下是一些优秀资源：

- Mark Pilgrim 关于 HTML5 中本地存储的总结 30
- W3C 的 IndexedDB 规范 31

### 回到未来

在本章中，我们一窥了最新一代浏览器中可用的新 JavaScript API。虽然这些 API 在一段时间内可能缺乏完整的浏览器支持，但 Modernizr 等工具可以帮助我们逐步将其融入实际项目中，为我们的网站和应用程序增添额外维度。

在下一章——也是最后一章——中，我们将探讨另一个 API，以及在浏览器中创建复杂图形的两种技术。这些为创建能够“跃然纸上”的 Web 应用打开了众多潜在途径。

# 第 12 章

## Canvas、SVG 和拖放

《HTML5 先驱报》正变得越来越动态，仿佛一份“老式”报纸！我们添加了使用新 video 元素的视频，使网站可离线使用，添加了记住用户姓名和电子邮件地址的支持，并使用地理位置来检测用户所在的位置。

但我们仍有很多可以做的，让它更有趣。首先，视频与报纸的其他部分有些格格不入，因为它是彩色的。其次，地理位置功能虽然相当快速，但可以添加一个进度指示器，让用户知道我们没有将他们抛在一边。最后，为页面添加另一个动态元素也不错。我们将使用本章讨论的 API 来处理这三项内容：Canvas、SVG 和拖放。

## Canvas

借助 HTML5 的 Canvas API，我们可以通过 JavaScript 绘制任何能想象到的内容。这可以通过避免从网络下载图片来提高网站性能。使用 canvas，我们可以绘制形状和线条、弧形和文本、渐变和图案。此外，canvas 还赋予我们操作图像甚至视频中像素的能力。我们将先介绍 canvas 的一些基本绘图功能，然后再利用其功能来转换视频——将我们现代感的彩色视频转换为传统的黑白，以匹配 *HTML5 先驱报* 的整体外观和感觉。

Canvas API 在以下浏览器中受支持：

- Chrome 4+
- Firefox 2+
- Opera 9.6+
- Safari 3.1+
- iOS 3.2+
- Internet Explorer 9.0+
- Android 3.0+

## Canvas 简史

Canvas 最初由 Apple 开发。由于他们已经拥有一个名为 Quartz 2D 的框架用于在二维空间中绘图，因此他们直接在此框架基础上构建了后来被称为 HTML5 canvas 的许多概念。随后，Mozilla 和 Opera 采用了它，并由 WHATWG 进行标准化（随后又被 W3C 采纳，连同 HTML5 的其余部分）。

这里有个好消息。如果您希望为 iPhone 或 iPad（统称为 iOS）或 Mac 进行开发，那么您在 canvas 中学到的内容应该能帮助您理解 Quartz 2D 的一些基本概念。如果您已经为 Mac 或 iOS 开发并使用过 Quartz 2D，那么许多 canvas 概念对您来说会非常熟悉。

## 创建 canvas 元素

使用 canvas 的第一步是向页面添加一个 canvas 元素：

```html
<canvas>
Sorry! Your browser doesn't support Canvas.
</canvas>
```

canvas 标签之间的文本仅在访问者的浏览器不支持 canvas 元素时才会显示。

由于在 canvas 上绘图是使用 JavaScript 完成的，我们需要一种从 DOM 中获取该元素的方法。我们将通过给 canvas 设置一个 ID 来实现：

```html
<canvas id="myCanvas" class="myCanvas">
 Sorry! Your browser doesn't support Canvas.
 </canvas>
```

canvas 元素同时需要 width 和 height 属性，并且必须设置。

**为什么不使用 CSS 设置宽度和高度？**

您可能会问自己，为什么不通过 CSS 设置宽度和高度呢？这是因为 width 和 height 属性决定了 canvas 坐标系统的大小。如果不指定宽度和高度，canvas 元素将默认宽度为 300、高度为 150。如果仅在 CSS 中为 canvas 设置宽度和高度，canvas 元素将是 300×150，而 CSS 属性仅决定显示图像的框有多大。

让我们为 canvas 元素添加 width 和 height 属性：

```html
<canvas id="myCanvas" class="myCanvas" width="200" height="200">
 Sorry! Your browser doesn't support Canvas.
 </canvas>
```

最后，让我们使用一些 CSS 为 canvas 添加边框，以便在页面上直观地区分它。canvas 没有默认样式，因此除非给它添加某种边框，否则很难看出它在页面上的位置：

```css
.myCanvas {
 border: dotted 2px black;
 }
```

现在我们已经对其进行了样式设置，可以在页面上查看 canvas 容器了；图 12.1 显示了它的外观。

![](img/2b138c20966528ff3745bbe6412f8a7f_334_0.png)

## 在 Canvas 上绘图

Canvas 上的所有绘图都通过 Canvas JavaScript API 完成。在本章中，我们将引导您了解可以在 canvas 元素上绘制的几种不同内容。每个示例都会有一个新函数，所有这些不同的函数都位于一个名为 canvas.js 的文件中。

> **Canvas 游乐场**
> 
> 我们在 *HTML5 先驱报* 中创建了一个名为 canvas.html 的单独文件，供您查看本章中概述的示例。在 canvas.html 中有七个不同的 canvas 元素，每个都演示了本章中展示的不同技术。

但首先，让我们从基础开始。在我们可以在 canvas 上绘图之前，需要先获取页面上的 canvas 元素：

```javascript
var canvas = document.getElementById("myCanvas");
```

## 获取上下文

将 canvas 元素存储在变量中后，我们需要设置 canvas 的上下文。上下文是绘图渲染的位置。目前，只有二维上下文有广泛支持。W3C Canvas 规范在 CanvasRenderingContext2D 接口中定义了上下文。我们将用于在 canvas 上绘图的大多数方法都定义在此接口中。我们通过调用 getContext 方法并将其传递字符串 "2d" 来获取绘图上下文，因为我们将在二维空间中绘图：

```javascript
var canvas = document.getElementById("myCanvas");
var context = canvas.getContext("2d");
```

getContext 返回的对象是 CanvasRenderingContext2D 的实例。在本章中，为了简洁，我们将其简称为“上下文对象”。

> 3D 怎么样？
> 
> WebGL 是一种用于 3D 图形的新 API，由 Khronos Group 管理，其 WebGL 工作组包括 Apple、Mozilla、Google 和 Opera。
> 
> 通过将 WebGL 与 HTML5 Canvas 结合，您可以在三维空间中绘图。WebGL 目前在 Chrome 18+、Internet Explorer 11+ 和 iOS 8+ 中完全受支持，并在 Firefox 4+、Safari 5.1、Opera 12+ 以及 Android 上的 Chrome 37+ 中部分受支持。要了解更多信息，请参阅 http://www.khronos.org/webgl/。

## 为画笔上色

在现实生活中的绘画画布上，您必须先将画笔蘸满颜料才能开始绘画。在 HTML5 canvas 中，您也必须这样做，我们通过 strokeStyle 或 fillStyle 属性来实现。strokeStyle 和 fillStyle 都在上下文对象上设置，并且都接受三种值之一：表示颜色的字符串、CanvasGradient 对象或 CanvasPattern 对象。

让我们先使用颜色字符串来设置描边样式。您可以将描边视为您要绘制的形状的边框。要绘制一个红色边框的矩形，我们首先定义描边颜色：

```javascript
var canvas = document.getElementById("myCanvas");
var context = canvas.getContext("2d");
context.strokeStyle = "red";
```

要绘制一个红色边框和蓝色填充的矩形，我们还必须定义填充颜色：


```
var canvas = document.getElementById("myCanvas");
var context = canvas.getContext("2d");
context.strokeStyle = "red";
context.fillStyle = "blue";
```

我们可以使用任何 CSS 颜色值来设置描边或填充颜色，只要将其指定为字符串：例如十六进制值 #00FFFF，颜色名称 red 或 blue，或 RGB 值 rgb(0, 0, 255)。我们甚至可以使用属性 rgba 来设置半透明的描边或填充颜色。

让我们将蓝色填充改为带有 50% 不透明度的蓝色：

```
var canvas = document.getElementById("myCanvas");
var context = canvas.getContext("2d");
context.strokeStyle = "red";
context.fillStyle = "rgba(0, 0, 255, 0.5)";
```

## 在画布上绘制矩形

定义好描边和填充颜色后，我们就可以开始绘制了！先从绘制矩形开始。我们可以重复刚才的步骤：获取画布和上下文，并设置填充和描边样式。但现在，我们将绘制一个矩形。可以通过调用 fillRect 和 strokeRect 方法来实现。这两个方法都接受你想要开始绘制填充或描边的 X 和 Y 坐标，以及矩形的宽度和高度。我们将在画布左上角向下 10 像素、向右 10 像素的位置添加描边和填充：

```
var canvas = document.getElementById("myCanvas");
var context = canvas.getContext("2d");
context.strokeStyle = "red";
context.fillStyle = "rgba(0, 0, 255, 0.5)";
context.fillRect(10, 10, 100, 100);
context.strokeRect(10, 10, 100, 100);
```

这将创建一个带有红色边框的半透明蓝色矩形，如图 12.2 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_337_0.png)

图 12.2. 一个简单的矩形——作为我们的第一个画布绘制，还不错！

## 画布坐标系

你可能已经发现，画布元素中的坐标系与你在数学课上学到的笛卡尔坐标系不同。在画布坐标系中，左上角是 (0,0)。如果画布为 200 像素乘 200 像素，那么右下角就是 (200,200)，如图 12.3 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_337_1.png)

图 12.3. 画布坐标系从上到下、从左到右

## fillStyle 的变体

除了将颜色用作 fillStyle，我们还可以使用 CanvasGradient 或 CanvasPattern 对象。让我们在 canvas.html 页面的第二个画布元素（ID 为 demo2）上创建一个图案。

我们通过调用 createPattern 方法来创建 CanvasPattern。createPattern 接受两个参数：用于创建图案的图像，以及该图像应如何重复。repeat 值是一个字符串，有效值与 CSS 中的相同：repeat、repeat-x、repeat-y 和 no-repeat。

与其使用半透明蓝色的 fillStyle，不如使用我们的自行车图像创建一个图案。我们将在一个名为 drawPattern 的新函数中完成此操作。在完成基本操作（获取画布和上下文并设置描边）后，我们必须创建一个 Image 对象，并将其 src 属性设置为我们的图像：

```
function drawPattern() {
  var canvas = document.getElementById("demo2");
  var context = canvas.getContext("2d");
  context.strokeStyle = "red";

  var img = new Image();
  img.src = "../images/bg-bike.png";
}
```

设置 src 属性会告诉浏览器开始下载图像；但是，如果我们尝试立即使用它来创建渐变，可能会遇到一些问题，因为图像可能仍在加载中（取决于是否在浏览器缓存中）。为了保险起见，我们将使用图像的 onload 属性，在图像被浏览器完全加载后创建我们的图案：

```
function drawPattern() {
  var canvas = document.getElementById("demo2");
  var context = canvas.getContext("2d");
  context.strokeStyle = "red";

  var img = new Image();
  img.src = "../images/bg-bike.png";
  img.onload = function() {
  };
}
```

在我们的 onload 事件处理程序中，我们调用 createPattern，将其传递给 Image 对象和字符串 repeat，以便我们的图像沿 X 轴和 Y 轴重复。我们将 createPattern 的结果存储在变量 pattern 中，并将 fillStyle 设置为该变量：

```
function drawPattern() {
    var img = new Image();
    img.src = "./images/bg-bike.png";
    img.onload = function() {
        var pattern = context.createPattern(img, "repeat");
        context.fillStyle = pattern;
        context.fillRect(10, 10, 100, 100);
        context.strokeRect(10, 10, 100, 100);
    };
}
```

## 匿名函数

你可能会问自己，“img.onload 调用之前的那个函数语句是什么？”它是一个匿名函数。匿名函数与普通函数非常相似，只不过，如你所料，它们没有名称。

当你看到一个匿名函数被定义为事件监听器时，这意味着该匿名函数正在绑定到该事件。换句话说，当 load 事件触发时，该匿名函数内部的代码将被执行。

现在，我们矩形的填充是一个由我们的自行车图像组成的图案，如图 12.4 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_340_0.png)

图 12.4 画布上的图案填充

我们还可以创建一个 CanvasGradient 对象用作 fillStyle。要创建 CanvasGradient，我们调用两种方法之一：createLinearGradient() 或 createRadialGradient()；然后向渐变添加一个或多个颜色停止点。

createLinearGradient 的 x0 和 y0 表示渐变的起始位置。x1 和 y1 表示结束位置。

让我们尝试在第三个画布元素中创建一个渐变。要创建一个从画布顶部开始并将颜色渐变到底部的渐变，我们将起始点定义在原点 (0,0)，结束点定义在其下方 200 像素处 (0,200)：

```
function drawGradient() {
var canvas = document.getElementById("demo3");
var context = canvas.getContext("2d");
context.strokeStyle = "red";
var gradient = context.createLinearGradient(0, 0, 0, 200);
}
```

接下来，我们指定颜色停止点。颜色停止方法就是 addColorStop()。

偏移量是 0 到 1 之间的值。偏移量为 0 位于渐变的起始处，偏移量为 1 位于渐变的结束处。颜色是一个字符串值，与 fillStyle 一样，可以是颜色名称、十六进制颜色值、rgb() 值或 rgba() 值。

要创建一个以蓝色开始并在渐变中途开始混合为白色的渐变，我们可以指定一个偏移量为 0 的蓝色颜色停止点和一个偏移量为 1 的紫色颜色停止点：

```
function drawGradient() {
  var gradient = context.createLinearGradient(0, 0, 0, 200);
  gradient.addColorStop(0, "blue");
  gradient.addColorStop(1, "white");
  context.fillStyle = gradient;
  context.fillRect(10, 10, 100, 100);
  context.strokeRect(10, 10, 100, 100);
}
```

图 12.5 是将我们的 CanvasGradient 设置为矩形 fillStyle 的结果。

![](img/2b138c20966528ff3745bbe6412f8a7f_341_0.png)

图 12.5. 使用画布创建线性渐变

## 通过创建路径绘制其他形状

我们不仅限于绘制矩形——我们可以绘制任何能想象的形状！然而，与矩形和正方形不同，没有用于绘制圆形或其他形状的内置方法。要绘制更有趣的形状，我们必须先勾勒出形状的路径。

路径为你的线条、弧线和形状创建了蓝图，但路径在添加描边之前是不可见的！当我们绘制矩形时，我们先设置 strokeStyle，然后调用 fillRect。对于更复杂的形状，我们需要执行三个步骤：勾勒路径、描边路径和填充路径。与绘制矩形一样，我们可以只描边路径，或只填充路径——或者两者都做。

让我们在 canvas.html 的第四个画布元素上绘制一个圆。我们将编写一个通用函数来绘制圆，并可以传入我们想要绘制的画布元素——这样，我们可以在以后的示例中重用此函数。第一步是开始圆的路径。我们使用 beginPath() 方法来完成此操作，它会重置默认路径，以便你开始绘制新形状：

```
function drawCircle(canvas) {
    var context = canvas.getContext("2d");
    context.beginPath();
}
```

现在我们需要创建一个弧。弧是圆的一部分，但由于没有创建圆的方法，我们可以绘制一个 360° 的弧。我们使用 arc 方法来创建它：

```
function drawCircle(canvas) {
    var canvas = document.getElementById("myCanvas");
    var context = canvas.getContext("2d");
    context.beginPath();
    context.arc(50, 50, 30, 0, Math.PI*2, true);
}
```

arc 方法的签名是：arc(x, y, radius, startAngle, endAngle, anticlockwise)。

x 和 y 表示你希望弧的路径在画布上开始的位置。可以将此想象为你将要绘制的圆的中心。radius 当然是从圆中心到圆边缘的距离。

startAngle 和 endAngle 表示你希望沿圆周绘制的起始角度和结束角度。角度的单位是弧度，一个圆是 2π 弧度。我们希望绘制一个完整的圆，因此将使用 2π 作为 endAngle。在 JavaScript 中，我们可以通过将 Math.PI 乘以 2 来获取此值。





## 弧度解释

弧度是用于测量角度的单位，符号 π 表示弧度测量。一个弧度等于 180 度。两个弧度，即 2π，等于 360 度。要回顾弧度，请参阅 betterexplained.com 上的“角度、度数和弧度直观指南”。¹

anticlockwise 是一个可选参数。如果你希望弧线按逆时针方向而不是顺时针方向绘制，则将此值设置为 true。由于我们绘制的是一个完整的圆，绘制方向无关紧要，因此我们省略了此参数。

下一步是关闭路径，因为我们已经完成了圆的绘制。我们使用 closePath 方法来实现：

```javascript
function drawCircle(canvas) {
	var context = canvas.getContext("2d");
	context.beginPath();
	context.arc(100, 100, 50, 0, Math.PI*2, true);
	context.closePath();
}
```

现在我们有了一条路径——但除非我们对其进行描边或填充，否则无法看到它。因此，如果我们想要给它添加边框，必须设置 strokeStyle；如果我们想要圆形有填充颜色，必须设置 fillStyle。默认情况下，描边宽度为一个像素，存储在上下文对象的 lineWidth 属性中。让我们通过将 lineWidth 设置为 3 来让边框稍微粗一些：

```javascript
function drawCircle(canvas) {
	var context = canvas.getContext("2d");
	context.beginPath();
	context.arc(50, 50, 30, 0, Math.PI*2, true);
	context.closePath();
	context.strokeStyle = "red";
}
```

```javascript
context.fillStyle = "blue";
context.lineWidth = 3;
}
```

最后，我们填充并描边路径。请注意，这次的方法名称与我们用于矩形时使用的不同。要填充路径，只需调用 fill()，要描边路径，则调用 stroke()：

```javascript
function drawCircle(canvas) {
var context = canvas.getContext("2d");
context.beginPath();
context.arc(100, 100, 50, 0, Math.PI*2, true);
context.closePath();
context.strokeStyle = "red";
context.fillStyle = "blue";
context.lineWidth = 3;
context.fill();
context.stroke();
}
```

图 12.6 显示了完成的圆形。

![](img/2b138c20966528ff3745bbe6412f8a7f_344_0.png)

图 12.6. 我们闪亮的新圆形

要了解有关绘制形状的更多信息，Mozilla 开发者网络有一个出色的教程。²

## 保存 Canvas 绘图

如果我们使用 Canvas API 以编程方式创建图像，但决定想要保存绘图的本地副本，可以使用 API 的 toDataURL 方法来保存绘图。toDataURL 创建一个包含图像的 URL（png 或 jpg，取决于指定的格式）。然后，你可以右键单击该 URL 处的图像，并将其另存为 PNG 或 JPEG。

在 canvas.html 页面的第五个演示中，让我们重新绘制一个圆形，但添加一个名为 saveButton 的按钮，允许我们保存绘制在画布上的这个圆形：

```html
<h2>Demo 5: Saving canvas drawings</h2>
<canvas width="200" height="200" id="demo5" class="myCanvas">
Sorry! Your browser doesn't support Canvas.
</canvas>
<button name="saveButton" id="saveButton">Save Drawing</button>
```

单击按钮时，我们希望在新标签页中以图像形式打开画布绘图。为此，我们将定义一个名为 saveDrawing 的新 JavaScript 函数：

```javascript
function saveDrawing() {
 var canvas5 = document.getElementById("demo5");
 window.open(canvas5.toDataURL("image/png"));
}
```

接下来，让我们向 canvas.js 添加代码，以便在单击“保存”按钮时调用我们的 saveDrawing 函数：

```javascript
var button = document.getElementById("saveButton");
button.addEventListener("click", saveDrawing, false);
```

> ### 添加 IE8 支持
> 
> 为了简单起见，本章中我们使用 addEventListener。该函数在所有主要的现代浏览器中都受支持，但不支持 IE8，而我们希望代码示例支持 IE8。你会在本书的代码中看到，我们使用一个名为 addEvent 的简单辅助函数，如果支持 addEventListener 则使用它；在不支持的情况下，它使用一种名为 attachEvent 的旧方法，即 IE8 支持的方法。

单击按钮时，将打开一个新标签页，其中加载了一个 PNG 文件，如图 12.7 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_346_0.png)

图 12.7. 我们的图像在新窗口中加载

要了解有关将 Canvas 绘图保存为文件的更多信息，请参阅 W3C Canvas 规范³ 和 Mozilla Canvas 代码片段中“将 Canvas 图像保存到文件”部分。⁴

## 将图像绘制到 Canvas

我们还可以将图像绘制到 canvas 元素上。在本示例中，我们将把页面上已存在的图像重新绘制到 canvas 上。

为了说明，我们将在接下来的几个示例中使用 HTML5 徽标⁵ 作为我们的图像。让我们先将其添加到页面中的 img 元素：

```html
<h2>Demo 6: Drawing an image to the canvas</h2>
<canvas width="200" height="200" id="demo6" class="myCanvas">
Sorry! Your browser doesn’t support Canvas.
</canvas>

<img src="images/html5-logo.png" id="myImageElem">
```

然后，在我们的 canvas.js 文件中，我们将创建一个名为 drawImageToCanvas 的新函数，以便将 HTML img 元素重新绘制到 canvas 上。

在尝试将页面上的 HTML img 元素重新绘制之前，我们必须确保该元素已加载。为此，我们将添加一个事件监听器，只有在窗口的 load 事件触发后才会运行我们的代码：

```javascript
window.addEventListener("load", drawImageToCanvas, false);
```

接下来，在获取 canvas 元素并设置 canvas 上下文后，我们可以通过 document.getElementById 从页面中获取图像：

```javascript
function drawImageToCanvas() {
    var canvas = document.getElementById("demo6");
    var context = canvas.getContext("2d");
    var image = document.getElementById("myImageElem");
}
```

我们将使用之前使用的相同 CSS 来使 canvas 元素的区域可见：

```css
.myCanvas {
    border: dotted 2px black;
}
```

让我们稍微修改一下，以在 canvas 和图像之间留出空间：

```css
.myCanvas {
    border: dotted 2px black;
    margin: 0 20px;
}
```

图 12.8 显示了我们空的 canvas 旁边的图像。

![](img/2b138c20966528ff3745bbe6412f8a7f_348_0.png)

图 12.8. 页面上放置着一张图像和一个 canvas，几乎没有任何动作

我们可以使用 canvas 的 drawImage 方法将页面上的图像重新绘制到 canvas 中：

```javascript
function drawImageToCanvas() {
var canvas = document.getElementById("demo6");
var context = canvas.getContext("2d");
var image = document.getElementById("myImageElem");
context.drawImage(image, 0, 0);
}
```

由于我们将图像绘制到了 (0,0) 坐标，因此图像出现在 canvas 的左上角，如图 12.9 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_348_1.png)

图 12.9. 在 canvas 内重新绘制图像

我们也可以通过更改传递给 drawImage 的 X 和 Y 坐标，将图像绘制在 canvas 的中心。由于图像为 64×64 像素，而 canvas 为 200×200 像素，如果我们将图像绘制到 (68, 68)，图像将位于 canvas 的中心，如图 12.9 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_349_0.png)

图 12.10. 在 canvas 中心显示图像

### 操作图像

将页面上的图像元素重新绘制到 canvas 上并不十分有趣。这实际上与使用 `img` 元素没有区别。真正有趣的是，我们可以在将图像绘制到 canvas 之后对其进行操作。

一旦我们在 `canvas` 上绘制了图像，就可以使用 Canvas API 的 `getImageData` 方法来操作该图像的像素。例如，如果我们想将徽标从彩色转换为黑白，可以使用 Canvas API 中的方法来实现。

`getImageData` 将返回一个 `ImageData` 对象，该对象包含三个属性：`width`、`height` 和 `data`。前两个属性不言自明；让我们感兴趣的是最后一个属性 `data`。

`data` 以数组形式包含 `ImageData` 对象中像素的信息。canvas 上的每个像素在 data 数组中都有四个值，分别对应该像素的 R、G、B 和 A 值。A 代表 Alpha，是



元素的透明度，0 表示元素完全透明，1 表示完全不透明，0.5 表示 50% 透明。

getImageData 方法允许我们检查画布的一小部分，因此让我们使用此功能来更熟悉数据数组。getImageData 接受四个参数，对应我们想要检查的画布矩形区域的四个角。如果我们在画布的一小部分上调用 getImageData，例如 context.getImageData(0, 0, 1, 1)，我们将只检查一个像素（从 0,0 到 1,1 的矩形）。返回的数组长度为四项，因为它包含该单个像素的红、绿、蓝和 alpha 值：

```
var canvas = document.getElementById("myCanvas");
var context = canvas.getContext("2d");
var image = document.getElementById("myImageElem");
// draw the image at x=0 and y=0 on the canvas
context.drawImage(image, 68, 68);
var imageData = context.getImageData(0, 0, 1, 1);
var pixelData = imageData.data;
console.log(pixelData.length);
```

我们将 pixelData 数组的长度记录到控制台，输出确认画布中一个像素区域的数据数组将有四个值。

## getImageData 的安全错误

如果您在 Chrome 或 Firefox 中双击文件来尝试此代码（换句话说，您没有使用 Web 服务器来查看文件），您可能会注意到它无法工作——画布上的图像是彩色的。这是因为当您在计算机上本地运行代码时，将使用 file:// 协议打开本地文件。而使用 file:// 协议加载的文件被视为来自不同域，这被视为安全错误。

您具体会看到的是 getImageData 中的错误。该错误是安全错误，但在我们的情况中，这是不必要的。

Chrome 和 Firefox 试图禁止的真正安全问题是一个域的用户操纵另一个域上的图像。例如，阻止我从 http://google.com/ 加载官方徽标，然后操纵像素数据。

W3C Canvas 规范是这样描述的：

> Information leakage can occur if scripts from one domain can access information (e.g. read pixels) from images from another domain (this is called a cross-origin request). To mitigate this, canvas elements are defined with a flag indicating whether they are origin-clean.

如果您要操纵的图像与执行操纵的 JavaScript 位于不同域，则此源干净标志将设置为 `false`。不幸的是，在 Chrome 和 Firefox 中，当您从硬盘上的文件进行测试时，此源干净标志也会设置为 `false`，因为它们被视为位于不同域的文件。

如果您想在 Firefox 或 Chrome 中使用画布测试像素操纵，您需要在计算机上运行的 Web 服务器（http://localhost/）上进行测试，或者在线进行测试。

## 将图像从彩色转换为黑白

让我们看看如何使用 `getImageData` 将画布上的全彩色图像转换为黑白。我们将在 `canvas.js` 文件中创建一个名为 `manipulateImage` 的新函数来实现此目的。

假设我们已经像上面一样将图像放置在画布上，我们可以使用 `for` 循环遍历图像中的每个像素并将其更改为灰度。

首先，我们将调用 `getImageData(0, 0, 200, 200)` 来检索整个画布。然后，我们将获取每个像素的红、绿和蓝值，它们按该顺序出现在数组中：

```
function manipulateImage() {
	var canvas = document.getElementById("demo2");
	var context = canvas.getContext("2d");
	var image = document.getElementById("secondImage");
	context.drawImage(image, 68, 68);
}
```

```
var imageData = context.getImageData(0, 0, 200, 200);
var red, green, blue, grayscale;
for (var i = 0; i < imageData.data.length; i += 4) {
  red = imageData.data[i];
  green = imageData.data[i + 1];
  blue = imageData.data[i + 2];
}
```

请注意，我们的 for 循环将 i 增加 4 而不是通常的 1。这是因为每个像素在 imageData 数组中占用四个值——R、G、B 和 A 值各一个数字。

接下来，我们必须确定当前像素的灰度值。事实证明，将 RGB 转换为灰度有一个数学公式：您只需将红、绿和蓝值分别乘以某些特定数字，如本代码块所示：

```
function manipulateImage() {
...
for (var i = 0; i < imageData.data.length; i += 4) {
  red = imageData.data[i];
  green = imageData.data[i + 1];
  blue = imageData.data[i + 2];
}
grayscale = red * 0.3 + green * 0.59 + blue * 0.11;
}
```

现在我们有了正确的灰度值，将把它存回数据数组中的红、绿和蓝值：

```
function manipulateImage() {
...
for (var i = 0; i < imageData.data.length; i += 4) {
  var red = imageData.data[i];
  var green = imageData.data[i + 1];
  var blue = imageData.data[i + 2];
}
var grayscale = red * 0.3 + green * 0.59 + blue * 0.11;
imageData.data[i] = grayscale;
imageData.data[i + 1] = grayscale;
imageData.data[i + 2] = grayscale;
}
}
```

现在我们已通过单独将每个像素转换为灰度来修改像素数据。最后一步呢？通过名为 putImageData() 的方法将我们修改的图像数据放回画布。这个方法正像您所期望的那样：它获取图像的数据并将其写入画布。以下是该方法的实际操作：

```
function manipulateImage() {
var canvas = document.getElementById("demo7");
var context = canvas.getContext("2d");
var image = document.getElementById("secondImage");
context.drawImage(image, 60, 60);

var imageData = context.getImageData(0, 0, 200, 200);

for (var i = 0; i < imageData.data.length; i += 4) {
var red = imageData.data[i];
var green = imageData.data[i + 1];
var blue = imageData.data[i + 2];
var grayscale = red * 0.3 + green * 0.59 + blue * 0.11;

imageData.data[i] = grayscale;
imageData.data[i + 1] = grayscale;
imageData.data[i + 2] = grayscale;
}
context.putImageData(imageData, 0, 0);
}
```

这样一来，我们已将验证图像的黑白版本绘制到画布中。

## 使用画布操纵视频

我们可以采用已编写的将彩色图像转换为黑白的代码，并对其进行增强，使我们的彩色视频变为黑白，以匹配 The HTML5 Herald 页面的复古风格。我们将在名为 videoToBW.js 的新独立 JavaScript 文件中完成此操作，以便可以将其包含在网站的主页上。

文件一如既往地首先设置画布和上下文：

```
function makeVideoOldTimey() {
  var video = document.getElementById("video");
  var canvas = document.getElementById("canvasOverlay");
  var context = canvas.getContext("2d");
}
```

接下来，我们将添加一个新的事件监听器来响应视频元素上的 play 事件触发。

我们希望在视频开始播放时调用一个名为 draw 的自定义函数（我们将在本代码块之后立即回顾此自定义函数中发生的情况）。为此，我们将向视频元素添加一个响应 play 事件的事件监听器：

```
function makeVideoOldTimey() {
  var video = document.getElementById("video");
  var canvas = document.getElementById("canvasOverlay");
  var context = canvas.getContext("2d");

  video.addEventListener('play', function() {
    draw(video,context,canvas);
  }, false);
}
```

draw 函数是我们将定义的自定义函数，当 play 事件触发时将调用它。它将接收 video、context 和 canvas 对象。我们在此处使用匿名函数而不是普通命名函数，因为在将命名函数声明为事件处理程序时，如果不将其包装在另一个函数中，就无法实际向其传递参数。

由于我们想要向 draw 函数传递多个参数——video、context 和 canvas——我们必须从匿名函数内部调用它。

让我们来看看自定义 draw 函数：



```
function draw(video, context, canvas) {
if (video.paused || video.ended) return false;
drawOneFrame(video, context, canvas);
}
```

在做其他任何事情之前，我们先检查视频是否暂停或已结束，如果是，则通过返回 false 来缩短函数。否则，我们继续执行 drawOneFrame 函数。drawOneFrame 函数与我们之前用于将图像从彩色转换为黑白的代码几乎相同，只不过我们是将视频元素绘制到画布上，而不是静态图像：

```
function drawOneFrame(video, context, canvas){
// draw the video onto the canvas
context.drawImage(video, 0, 0, canvas.width, canvas.height);
var imageData = context.getImageData(0, 0, canvas.width,
canvas.height);
var pixelData = imageData.data;
// Loop through the red, green and blue pixels,
// turning them grayscale
var red, green, blue, grayscale;
for (var i = 0; i < pixelData.length; i += 4) {
red = pixelData[i];
green = pixelData[i + 1];
blue = pixelData[i + 2];
//we'll ignore the alpha value, which is in position i+3
grayscale = red * 0.3 + green * 0.59 + blue * 0.11;
pixelData[i] = grayscale;
pixelData[i + 1] = grayscale;
pixelData[i + 2] = grayscale;
}
context.putImageData(imageData, 0, 0);
}
```

## 获得更好的性能

> 您可能会注意到将图像转换为黑白所用的代码示例与转换视频所用的代码示例之间存在差异。在视频转换中，我们创建了另一个变量 pixelData，用于存储像素数组。您可能会好奇，我们为什么要费心这样做，而不直接访问 imageData.data。原因是性能。创建 pixelData 变量（在 for 循环中多次使用）可以节省多次属性查找。如果我们只是进行一次颜色转换，这不会有问题，但由于视频播放时我们反复执行此操作，微小的延迟也很重要。

绘制完一帧后，下一步是什么？我们需要绘制另一帧！setTimeout 方法允许我们不断地调用 draw 函数，中间没有暂停。最后一个参数是延迟值，它告诉浏览器在调用函数前要等待多少毫秒。由于设置为 0，我们实际上是在连续运行 draw。这将持续进行，直到视频结束或暂停：

```
function draw(video, context, canvas) {
 if (video.paused || video.ended) return false;

 drawOneFrame(video, context, canvas);

 // Start over!
 setTimeout(function() { draw(video, context, canvas); }, 0);
}
```

这段代码的最终结果是什么？我们的彩色飞机起飞视频现在以黑白播放！

## 在画布上显示文本

如果我们要从计算机上的文件查看 The HTML5 Herald，那么在尝试像处理简单图像那样操作整个视频时，会在 Firefox 和 Chrome 中遇到安全错误。我们可以添加一些错误检查，以便无论是在 Chrome 或 Firefox 的本地计算机上查看，视频都能正常工作。

第一步是添加一个错误处理 try/catch 块来捕获错误：

```
function drawOneFrame(video, context, canvas){
context.drawImage(video, 0, 0, canvas.width, canvas.height);

try {
    var imageData = context.getImageData(0, 0, canvas.width,
    canvas.height);
    var pixelData = imageData.data;
    for (var i = 0; i < pixelData.length; i += 4) {
        var red = pixelData[i];
        var green = pixelData[i + 1];
        var blue = pixelData[i + 2];
        var grayscale = red * 0.3 + green * 0.59 + blue * 0.11;
        pixelData[i] = grayscale;
        pixelData[i + 1] = grayscale;
        pixelData[i + 2] = grayscale;
    }

    imageData.data = pixelData;
    context.putImageData(imageData, 0, 0);
} catch (err) {
    // error handling code will go here
}
}
```

如果在尝试调用 getImageData 时发生错误，最好能让用户知道出了什么问题。我们将使用 Canvas API 的 fillText 方法来实现这一点。

在向画布写入任何文本之前，我们应该先清除已有的内容。我们已经使用 drawImage 调用将视频的第一帧绘制到了画布上。我们该如何清除它？

事实证明，如果我们重置画布的宽度或高度，画布就会被清除。那么，让我们重置宽度：

```
function drawOneFrame(video, context, canvas){
  context.drawImage(video, 0, 0, canvas.width, canvas.height);

  try {
    :
  } catch (err) {
    canvas.width = canvas.width;
  }
}
```

接下来，让我们将背景颜色从黑色更改为透明，因为画布元素位于视频之上：

```
function drawOneFrame(video, context, canvas){
  context.drawImage(video, 0, 0, canvas.width, canvas.height);

  try {
    :
  } catch (err) {
    // clear the canvas
    context.clearRect(0,0,canvas.width,canvas.height);
    canvas.style.backgroundColor = "transparent";
    context.fillStyle = "white";
  }
}
```

在向现在透明的画布绘制任何文本之前，我们首先必须设置文本的样式——类似于我们之前对路径所做的。我们使用 fillStyle 和 textAlign 方法来实现：

```
videoToBW.js (excerpt)
function drawOneFrame(video, context, canvas){
  context.drawImage(video, 0, 0, canvas.width, canvas.height);

  try {(review code style)
    :
  } catch (err) {
    // clear the canvas
    context.clearRect(0,0,canvas.width,canvas.height);
    canvas.style.backgroundColor = "transparent";
    context.fillStyle = "white";
  }
}
```

```
context.textAlign = "left";
}
```

我们还可以设置想要使用的特定字体和字体样式。context 对象的 font 属性的工作方式与 CSS font 属性相同。我们将指定 18px 的字体大小和一系列以逗号分隔的字体系列：

```
function drawOneFrame(video, context, canvas){
  context.drawImage(video, 0, 0, canvas.width, canvas.height);

  try {
  } catch (err) {
  }
  // clear the canvas
  context.clearRect(0,0,canvas.width,canvas.height);
  canvas.style.backgroundColor = "transparent";
  context.fillStyle = "white";
  context.textAlign = "left";
  context.font = "18px LeagueGothic, Tahoma, Geneva, sans-serif";
}
```

请注意，我们使用的是 League Gothic；任何通过 @font-face 包含的字体也可在画布上使用。最后，我们绘制文本。我们使用 context 对象的一个名为 fillText 的方法，它接受要绘制的文本以及应放置的 x,y 坐标。由于我们想要写出一条相当长的消息，我们将其分成几个部分，分别放在画布上。

```
function drawOneFrame(video, context, canvas){
  context.drawImage(video, 0, 0, canvas.width, canvas.height);

  try {
  } catch (err) {
  }
  // clear the canvas
  context.clearRect(0,0,canvas.width,canvas.height);
  canvas.style.backgroundColor = "transparent";
  context.fillStyle = "white";
  context.textAlign = "left";
  context.font = "18px LeagueGothic, Tahoma, Geneva, sans-serif";
  context.fillText("There was an error rendering ", 10, 20);
  context.fillText("the video to the canvas.", 10, 40);
  context.fillText("Perhaps you are viewing this page from", 10,
      70);
  context.fillText("a file on your computer?", 10, 90);
  context.fillText("Try viewing this page online instead.", 10,
      130);

  return false;
}
```

最后一步，我们返回 false。这使我们可以在 draw 函数中检查是否抛出了异常。如果抛出了，我们希望停止为每个视频帧调用 drawOneFrame，因此退出 draw 函数：

```
function draw(video, context, canvas) {
    if (video.paused || video.ended) return false;

    drawOneFrame(video, context, canvas);

    // Start over!
    setTimeout(function() { draw(video, context, canvas); }, 0);
}
```

## 无障碍问题

当前形式的画布的一个主要缺点是缺乏无障碍支持。画布不会创建 DOM 节点，也不是基于文本的格式，因此对于屏幕阅读器等工具来说基本上是不可见的。例如，尽管我们在上一个示例中向画布写入了文本，但该文本本质上只不过是一堆像素，因此无法访问——它就像一张包含文本的图片。

HTML5 社区意识到这些不足，虽然尚未最终确定解决方案，但关于如何修改画布以使其无障碍的辩论正在进行中。您可以在 W3C 的 wiki 页面上阅读关于论点和当前提议解决方案的汇编。⁸





## 进一步阅读

要了解有关 canvas 和 Canvas API 的更多信息，这里有几个不错的资源：

- “HTML5 Canvas—基础”于 Dev.Opera9
- Safari 的 HTML5 Canvas 指南10

## SVG

我们在前面的第 7 章中提到过 SVG。在本章中，我们将更深入地探讨 SVG，并学习如何以其他方式使用它。

首先，快速回顾一下：SVG 是 Scalable Vector Graphics（可缩放矢量图形）的缩写，是一种特定的文件格式，允许你使用 XML 来描述矢量图形。矢量图形的一个主要卖点是，与位图图像（例如 GIF、JPEG、PNG 和 TIFF）不同，矢量图像在放大或缩小时仍能保持其质量。我们可以使用 SVG 来完成许多与 canvas 相同的任务，包括绘制路径、形状、文本、渐变和图案。还有许多与 SVG 相关的非常有用的开源工具，我们将利用其中一些工具，为 The HTML5 Herald 的地理位置小部件添加一个旋转进度指示器。

### 什么是 XML？

XML 是 eXtensible Markup Language（可扩展标记语言）的缩写。与 HTML 类似，它是一种标记元语言。用大白话说，它是一种用于注释文本的系统，就像我们可以使用 HTML 标签来包装内容并赋予其含义一样，XML 标签也可以用来描述数据，例如文件的内容。

基本 SVG（包括在 HTML img 元素中使用 SVG）在以下浏览器中受支持：

- Chrome 4+
- Safari 3.2+
- Firefox 3+
- Opera 9.6+
- iOS 3.2+
- Internet Explorer 9.0+
- Android 浏览器 4.4+

与 canvas 不同，使用 SVG 创建的图像可通过 DOM 访问。这使得屏幕阅读器等技术能够通过其 DOM 节点查看 SVG 对象中存在的内容，同时也允许你使用浏览器的开发者工具检查 SVG。由于 SVG 是一种 XML 文件格式，它也比 canvas 更易于搜索引擎访问。

## 在 SVG 中绘图

在 SVG 中绘制圆圈可以说比使用 canvas 绘制圆圈更容易。具体做法如下：

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400">
  <circle cx="50" cy="50" r="25" fill="red"/>
</svg>
```

viewBox 属性定义了 SVG 图像的起始位置、宽度和高度。

circle 元素定义一个圆，其中 cx 和 cy 是圆中心的 X 和 Y 坐标。半径由 r 表示，而 fill 定义填充样式。

要查看 SVG 文件，只需在支持 SVG 的任何浏览器的“文件”菜单中打开它即可。图 12.11 显示了我们圆圈的样子。

![](img/2b138c20966528ff3745bbe6412f8a7f_362_0.png)

图 12.11. 使用 SVG 绘制的圆圈

我们也可以在 SVG 中绘制矩形，并像使用 canvas 时一样为它们添加描边。

这次，让我们利用 SVG 是一种 XML（因此也是基于文本的）文件格式这一特点，并使用 <desc> 标签，该标签允许我们为即将绘制的图像提供描述：

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400">
<desc>Drawing a rectangle</desc>
</svg>
```

接下来，我们用许多描述矩形的属性填充 <rect> 标签。这些属性包括应绘制矩形的 X 和 Y 坐标、矩形的宽度和高度、填充、描边以及描边宽度：

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400">
<desc>Drawing a rectangle</desc>
<rect x="10" y="10" width="100" height="100"
fill="blue" stroke="red" stroke-width="3" />
</svg>
```

图 12.12 显示了我们矩形的样子。

![](img/2b138c20966528ff3745bbe6412f8a7f_363_0.png)

图 12.12. 使用 SVG 绘制的矩形

不幸的是，事情并不总是这么简单。如果你想创建复杂的形状，代码就会开始变得有点可怕。为了让你了解 SVG 的样子，让我们来看看一个更复杂的 SVG 图像的前几行：

```xml
<svg xmlns="http://www.w3.org/2000/svg"
width="122.88545" height="114.88568">
<g
inkscape:label="Calque 1"
inkscape:groupmode="layer"
id="layer1"
transform="translate(-242.42282,-449.03699)">
<g
transform="matrix(0.72428496,0,0,0.72428496,119.87078,183.8127)"
id="g7153">
<path
style="fill:#ffffff;fill-opacity:1;stroke:#000000;stroke-width:2.761343;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-opacity:1;stroke-dasharray:none;stroke-dashoffset:0"
d="m 249.28667,389.00422 -9.97738,30.15957 -31.91999,7.5995 c -2.74681,1.46591 -5.51239,2.92436 -1.69852,6.99979 30.15935,12.5796 -11.80876,32.07362 c -1.56949,4.62283 -0.21957,6.361518 4.24212 3.35419 26.59198,24.55691 30.9576,17.75909 c 3.83318,2.65893 6 12086,0.80055 5.36349,-3.575143 -12.10702,-34.11764 22.72561,-13 706 c 2.32805,-1.03398 5.8555,-6.16054 -0.46651,-6.46042 -33.5 0135,-0.66887 -11.69597,-27.26175 c -2.04282,-3.50583 -4.06602,-7.22748 -7.06823,-0.1801 z"
id="path7155"
inkscape:connector-curvature="0"
sodipodi:nodetypes="cccccccccccccccc" />
```

哎呀！

为了省去一些工作（并保持理智），与其手动创建 SVG 图像，不如使用图像编辑器来帮助。你可以用来制作 SVG 图像的一个开源工具是 Inkscape，可从 http://inkscape.org/ 下载。

如我们在本章开头提到的，为第 11 章中的地理位置示例添加一个进度指示器会很不错，它可以让用户知道我们仍在等待地图加载，并没有把他们丢下不管。

与其从头开始，不如我们在公共领域中搜索了一个不错的进度指示器旋转图像作为起点。了解公共领域图像的一个好资源是 http://openclipart.org/，你可以在那里找到免费使用且无版权的图像。这些图像由其创建者捐赠，用于公共领域，甚至可用于商业目的，无需获得许可。

我们将使用一张三个箭头的图像作为进度旋转器的基础，如图 12.13 所示。原图可在 openclipart.org 上找到。11

![](img/2b138c20966528ff3745bbe6412f8a7f_365_0.png)

图 12.13. 我们将用于进度指示器的图像

## SVG 滤镜

为了让我们的进度旋转器与页面更匹配，我们可以在 Inkscape 中使用滤镜将其变为黑白。首先在 Inkscape 中打开文件，然后选择“滤镜 > 颜色 > 单色化”。

你可能会注意到，如果在旧版 IE 或 Safari 中测试 The HTML5 Herald，你会发现我们的黑白旋转器仍然……是彩色的。这是因为 SVG 滤镜仅在 IE10 及更高版本以及 Safari 6 及更高版本中受支持。以下是 SVG 滤镜支持的完整列表：

- Chrome、Firefox 和 Opera 的所有最新版本
- iOS 6.1+
- Android 浏览器 4.4+

更安全的做法是避免使用滤镜，而是修改原始图像的颜色。

我们可以在 Inkscape 中通过选择 spinner.svg 图像中的三个箭头，然后选择“对象 > 填充和描边”来实现这一点。“填充和描边”菜单将出现在屏幕右侧，如图 12.14 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_366_0.png)

图 12.14. 使用“填充和描边”修改颜色

从此菜单中，我们可以选择通过单击 **Edit** 按钮来编辑现有的线性渐变。然后我们可以将红色、绿色和蓝色值更改为 0，以使我们的图像变为黑白。

我们将生成的 SVG 保存为 *spinnerBW.svg*。

## 使用 Raphaël 库

Raphaël12 是一个开源 JavaScript 库，使使用 SVG 进行绘图和动画变得容易得多。

## 将图像绘制到 Raphaël 的容器中

与使用 canvas 类似，你可以将图像绘制到使用 Raphaël 创建的容器中。

让我们在主 index 文件中添加一个 `div`。我们将使用它作为使用 Raphaël 创建的 SVG 元素的容器。我们给这个 `div` 设置了 ID spinner：

```html
<article class="ad-ad4">
<div id="mapDiv">
<h1 id="geoHeading">Where in the world are you?</h1>
<form id="geoForm">
<input type="button" id="geobutton" value="Tell us!">
</form>
<div class="spin" id="spinner"></div>
</div>
</article>
```

我们使用以下 CSS 将这个 div 样式设置为位于父级 mapDiv 的中心（注意，如果没有这个，元素将不会居中）：

```css
.spin {
position: absolute;
top: 8px;
left: 55px;
}
```

现在，在我们的地理位置 JavaScript 文件 geolocation.js 中，让我们在获取地图时放置旋转器。第一步是将我们的 div 转换为 Raphaël 容器。这只需调用 Raphael 方法，并传入我们想要使用的元素以及宽度和高度即可：

```javascript
function determineLocation() {
if (navigator.onLine) {
if (Modernizr.geolocation) {
navigator.geolocation.getCurrentPosition(displayOnMap);
}
var container = Raphael(document.getElementById("spinner"),
125, 125);
}
```

接下来，我们使用 Raphaël 方法 image 将 spinner SVG 图像绘制到新创建的容器中，该方法在 Raphaël 容器对象上调用。此方法接受图像路径、应绘制图像的起始坐标以及图像的宽度和高度：



```javascript
var container = Raphael(document.getElementById("spinner"), 125, 125);
var spinner = container.image("images/spinnerBW.svg", 0, 0, 125, 125);
```

使用这段代码，当地理位置代码开始运行时，spinner 图像将出现，并一直旋转直到地图显示。

## 使用 Raphaël 旋转 Spinner

现在我们已经有了容器，并且 spinner SVG 图像已绘制其中，我们想要对图像添加动画使其旋转。Raphaël 内置了通过 animate 方法实现的动画功能。不过，在使用此方法之前，我们首先需要告诉它要对哪个属性添加动画。由于我们要旋转图像，我们将创建一个对象来指定希望旋转多少度。

我们创建一个名为 attrsToAnimate 的新对象，指定我们要对旋转添加动画，并且希望旋转到 720 度（两圈完整旋转）。实现方法是将 transform 属性的值设置为 'r720'，其中 "r" 表示该转换是旋转：

```javascript
var container = Raphael(document.getElementById("spinner"), 125, 125);
var spinner = container.image("images/spinnerBW.png", 0, 0, 125, 125);
var attrsToAnimate = { transform: "r720" };
```

最后一步是调用 animate 方法，并指定动画持续的时间。在我们的例子中，我们将让它最多运行 60 秒。由于 animate 以毫秒为单位接受值，我们将传递 60000：

```javascript
var container = Raphael(document.getElementById("spinner"), 125, 125);
var spinner = container.image("images/spinnerBW.png", 0, 0, 125, 125);
var attrsToAnimate = { transform: "r720" };
spinner.animate(attrsToAnimate, 60000);
```

太棒了！现在我们有一个旋转的进度指示器，可以在地图加载时让访客了解情况。不过，仍有一个问题：地图加载完成后它依然存在。我们可以通过在现有的 displayOnMap 函数开头添加一行来修复这个问题：

```javascript
function displayOnMap(position) {
  document.getElementById("spinner").style.display = "none";
}
```

这一行将 spinner 元素的 display 属性设置为 none，从而有效地隐藏 spinner div 以及我们加载到其中的 SVG 图像。

## Canvas 与 SVG

现在我们已经了解了 canvas 和 SVG，你可能会问自己应该使用哪个？答案是：这取决于你在做什么。

canvas 和 SVG 都允许你绘制自定义形状、路径和字体。但各自的独特之处是什么？

Canvas 允许像素操作，就像我们将视频从彩色变为黑白时所做的那样。Canvas 的一个缺点是它以所谓的 **即时模式** 运行。这意味着，如果你想向 Canvas 添加更多内容，你无法简单地在现有内容上添加。每次绘制完一个形状后，Canvas 就无法再访问该形状，因为它不会作为可修改的对象持久化。因此，如果你想在已经绘制的内容上添加新内容，就必须从头重新绘制新形状。尽管如此，Canvas 确实允许你将创建的图像保存为 PNG 或 JPEG 文件。

此外，你无法通过 DOM 访问在 Canvas 上绘制的内容。正因为如此，Canvas 比 SVG 快得多（这里有一个速度比较<sup>13</sup>），如果你想设计一个需要大量动画的游戏，Canvas 通常是更好的选择。

相比之下，你绘制到 SVG 的内容可以通过 DOM 访问，因为它的模式是 **保留模式**，这意味着图像的结构被保存在描述它的 XML 文档中。SVG 目前还拥有一组更完整的工具来帮助你使用它，例如 Raphaël 库和 Inkscape。但是，由于 SVG 是一种文件格式——而不是一组允许你在表面上动态绘制的方法——你无法像操作 Canvas 上的像素那样操作 SVG 图像。例如，使用 SVG 将我们的彩色视频转换为黑白（就像我们使用 Canvas 做的那样）是不可能的。

总结来说，如果你需要将像素绘制到屏幕上，并且不关心检索和修改形状的能力，那么 Canvas 可能是更好的选择。另一方面，如果你需要能够访问和更改图形的特定方面，SVG 可能更合适。

## 拖放

本章我们花了不少时间专注于使用代码进行绘制。现在让我们稍微转换一下思路，看看一个可以用来为网站添加一些有趣用户交互的 API，即 Drag and Drop API。这个 API 允许我们指定某些元素是可拖动的，然后指定当这些可拖动元素被拖过或放置到页面上其他元素时应该发生什么。

Drag and Drop 在以下浏览器中受支持：

- Chrome、Firefox 和 Safari 的所有最新版本
- Internet Explorer 7.0+ 部分支持（IE10 不允许设置拖动图像，但支持所有其他功能）
- Opera 12+

该 API 不受 Android 支持。在 iOS 中，它也是设计上不支持的，因为 Apple 指导你改用 DOM Touch API。<sup>14</sup>

使用 Drag and Drop 可以实现两种主要功能：将文件从计算机拖入网页（结合 File API），或者将元素拖入同一页面上的其他元素。在本章中，我们将重点介绍后者。

> **将 Drag and Drop 与 File API 结合使用**
> 如果你想了解如何将 Drag and Drop 与 File API 结合使用，以便让用户将文件从桌面拖到你的网站上，Mozilla 开发者网络提供了一份出色的指南。<sup>15</sup> 所有现代浏览器都支持 File API。<sup>16</sup>

向页面添加拖放功能有几个步骤：

- 1. 将 draggable 属性设置在你希望可拖动的任何 HTML 元素上。
- 2. 为任何可拖动的 HTML 元素添加 dragstart 事件的事件监听器。
- 3. 为任何你希望接受放置项目的元素添加 dragover 和 drop 事件的事件监听器。

## 喂养 WAI-ARIA 猫

为了给页面增添一些乐趣和趣味，让我们添加几张老鼠图片，以便可以将它们拖到猫的图片上，观看猫的反应并将它们“吃掉”。在你开始担心（或致电防止虐待动物协会）之前，请放心，我们指的当然是计算机鼠标。我们将使用 OpenClipArt 上的另一张图片作为我们的老鼠。<sup>17</sup>

第一步是将这些新图片添加到我们的 index.html 文件中。我们还会为每个老鼠图片设置一个 ID：

```html
<article id="ac3">
<h1>Wai-Aria? HAHA!</h1>
<h2>Form Accessibility</h2>

<img src="images/cat.png" alt="WAI-ARIA Cat">

<div class="content">
<p id="mouseContainer" class="mc">
<img src="images/computer-mouse-pic.svg"
alt="mouse treat" id="mouse1" draggable="true">
<img src="images/computer-mouse-pic.svg"
alt="mouse treat" id="mouse2" draggable="true">
<img src="images/computer-mouse-pic.svg"
alt="mouse treat" id="mouse3" draggable="true">
</p>
```

我们将 "mouseContainer" div 的文本设置为居中对齐（假设支持拖放，这就是 .draganddrop 类正在检查的内容）：

```css
.draganddrop .mc {
  text-align: center;
}
```

图 12.15 显示了我们图片的初始状态。

![](img/2b138c20966528ff3745bbe6412f8a7f_372_0.png)

图 12.15. 三只小老鼠，准备被喂给 WAI-ARIA 猫

### 使元素可拖动

下一步是使我们的图片可拖动。为此，我们向它们添加 draggable 属性，并将值设置为 true：

```html
<img src="images/computer-mouse-pic.svg" width="30"
alt="mouse treat" id="mouse1" draggable="true">
<img src="images/computer-mouse-pic.svg" width="30"
alt="mouse treat" id="mouse2" draggable="true">
<img src="images/computer-mouse-pic.svg" width="30"
alt="mouse treat" id="mouse3" draggable="true">
```

> **draggable 不是布尔属性！**
> 
> 请注意，draggable *不是* 布尔属性，因此你必须显式地将其设置为 true。

既然我们已将 draggable 设置为 true，就必须在每个图片上设置 dragstart 事件的事件监听器。我们需要对包含计算机鼠标图片的所有三个 img 元素都这样做。因此，我们首先使用 querySelectorAll 获取所有父元素 ID 设置为 mouseContainer 的 img 元素：

```javascript
var mice = document.querySelectorAll("#mouseContainer img");
```

接下来，我们将遍历 mice 变量中包含的所有 img 元素，并为每个计算机鼠标添加 dragstart 事件的事件监听器：

```javascript
var mouse = null;
for (var i=0; i < mice.length; i++) {
    mouse = mice[i];
    mouse.addEventListener('dragstart', function (event) {
        // handle the dragstart event
    });
}
```

## DataTransfer 对象

DataTransfer 对象是 Drag and Drop API 中概述的一种对象类型。这些对象允许我们设置和获取关于正在拖动的元素的数据。具体来说，DataTransfer 让我们定义两条信息：

- 我们正在保存的可拖动元素的数据类型
- 数据本身的值

在我们可拖动的老鼠图片的例子中，我们希望能够存储这些图片的 ID，以便知道正在拖动哪张图片。





## 接受拖放元素

为此，我们首先告诉 DataTransfer 我们想要保存一些纯文本，方法是传入字符串 text/plain。然后我们给它我们的鼠标图片的 ID：

```javascript
mouse.addEventListener("dragstart", function (event) {
    event.dataTransfer.setData("text/plain", this.id);
});
```

当拖动元素时，我们将元素的 ID 保存在 DataTransfer 对象中，以便在元素被放下时再次使用。

现在我们的鼠标图片已设置为可拖动。然而，当我们尝试拖动它们时，却无法将它们放到任何地方——这可不有趣。

原因是，默认情况下，页面上的元素未设置为接收拖放的项目。为了覆盖特定元素的默认行为，我们必须阻止这种情况发生。我们可以通过创建两个额外的事件监听器来实现这一点。

我们需要监控的两个事件是 dragover 和 drop。正如你所料，dragover 在你将项目拖过元素时触发，drop 在你将项目放在元素上时触发。

我们需要阻止这两个事件的默认行为，因为默认行为禁止你放下元素。

让我们先给我们的猫图片添加一个 ID，以便我们可以将事件处理程序绑定到它：

```html
<article id="ac3">
    <h1>Wai-Aria? HAHA!</h1>
    <h2 id="catHeading">Form Accessibility</h2>
    <img src="images/cat.png" id="cat" alt="WAI-ARIA Cat">
</article>
```

你可能已经注意到，我们还给 h2 元素赋予了一个 ID。这样我们就可以在将鼠标放到猫上后更改这段文本。

现在让我们处理 dragover 事件：

```javascript
var cat = document.getElementById('cat');
cat.addEventListener('dragover', function(event) {
    event.preventDefault();
});
```

这很简单！在这种情况下，我们只是确保鼠标图片实际上可以拖过猫图片。我们只需阻止默认行为，而 JavaScript 的 preventDefault 方法正好可以实现这一目的。

drop 处理程序的代码稍微复杂一些，所以让我们逐段审查。我们的第一个任务是弄清楚当鼠标被放到猫上时猫应该说什么。为了证明我们可以从 DataTransfer 对象中检索放下的鼠标的 ID，我们将为每个鼠标使用不同的短语，无论它们被放下的顺序如何。我们提供了三个适合猫的选项："MEOW!"、"Purrr ..." 和 "NOMNOMNOM"。

我们将把这些选项存储在一个名为 mouseHash 的对象中，第一步是声明我们的对象：

```javascript
cat.addEventListener('drop', function(event) {
    var mouseHash = {};
});
```

接下来，我们将利用 JavaScript 对象允许我们在其中存储键/值对的特性，并将每个响应存储在 mouseHash 对象中，将每个响应与一个鼠标图片的 ID 关联起来：

```javascript
cat.addEventListener('drop', function(event) {
    var mouseHash = {
        mouse1: 'NOMNOMNOM',
        mouse2: 'Meow',
        mouse3: 'Purrrrr ...'
    };
});
```

我们的下一步是获取我们将更改以反映猫的响应的 h2 元素：

```javascript
var catHeading = document.getElementById( 'catHeading' );
```

还记得我们使用 setData 将拖动元素的 ID 保存到 DataTransfer 对象中吗？现在，我们想要检索该 ID。如果你猜到我们需要一个名为 getData 的方法，那你猜对了：

```javascript
var mouseID = event.originalEvent.dataTransfer.getData( 'text/plain' );
```

请注意，我们已将鼠标的 ID 存储在名为 mouseID 的变量中。既然我们知道哪个鼠标被放下了，并且我们有了标题，只需将文本更改为相应的响应即可：

```javascript
catHeading.innerHTML = mouseHash[mouseID];
```

我们使用 mouseID 变量中存储的信息（拖动鼠标的 ID）来检索 h2 元素的正确消息。例如，如果拖动的鼠标是 mouse1，调用 mouseHash[mouseID] 将检索“NOMNOMNOM”并将其设置为 h2 元素的文本。

鉴于鼠标现在已经被“吃掉”了，将其从页面上移除是合理的：

```javascript
var mousey = document.getElementById( mouseID );
mousey.parentNode.removeChild( mousey );
```

最后但同样重要的是，我们还必须阻止不允许将元素放在我们的猫图片上的默认行为，就像之前所做的那样：

```javascript
event.preventDefault();
```

图 12.16 展示了我们快乐的猫，还剩一只老鼠。

![](img/2b138c20966528ff3745bbe6412f8a7f_377_0.png)

图 12.16. 这只猫已经吃掉了两只老鼠

## 延伸阅读

我们只触及了拖放 API 的基础知识，以便让你了解可用的功能。我们向你展示了如何使用 DataTransfer 将数据从拖放项目传递到其放置目标。你如何使用这种能力取决于你。

要了解更多关于拖放 API 的信息，这里有几个不错的资源

- Mozilla 开发者网络的拖放文档<sup>18</sup>
- W3C 的拖放规范<sup>19</sup>

<sup>18</sup> https://developer.mozilla.org/En/DragDrop/Drag_and_Drop
<sup>19</sup> http://dev.w3.org/html5/spec/dnd.html

## 这就全部了，伙计们！

有了这些最后的交互功能，我们对 _HTML5 先驱_ 的工作已经结束，你进入 HTML5 和 CSS3 世界的旅程也正在顺利进行！我们尽力提供了关于当今浏览器中众多酷炫新功能的坚实知识基础，但你如何在此基础上构建取决于你。

我们希望我们已经清晰地描绘了这些功能中大多数如何在当今的实际项目中使用。许多功能已经得到良好支持，浏览器开发也再次以飞快的速度推进。至于那些支持仍然不足的元素，你可以得到一支由才华横溢的开发者组成的在线大军的帮助。这些富有社区精神的个人不断致力于创建降级方案和 Polyfill，以帮助我们向前推进，构建下一代网站和应用程序。

动手吧！

# 附录 A：Modernizr

Modernizr 是一个开源 JavaScript 库，它使我们能够在用户的浏览器中测试 HTML5、CSS3 和某些 API 的单个功能。Modernizr 不仅仅针对特定浏览器进行测试并试图基于此做出决策，而是允许我们提出具体问题，例如“此浏览器是否支持地理定位？”并获得清晰的“是”或“否”答案。Modernizr 通过 **功能检测** 来实现这一点：检查用户当前使用的浏览器是否支持给定功能。

使用 Modernizr 的第一步是从网站下载它，1 那里建议你从开发版本开始——我们同意！此版本将测试 HTML5、CSS3 和新 API 的每个功能。当你开始项目时，这是个好主意，因为你可能对将要使用的所有不同功能有点不确定。

一旦你准备好将项目投入生产，你可以返回 Modernizr 的下载页面并创建自定义构建，勾选你想要检测的特定功能。为什么要如此具体？因为 Modernizr 测试给定功能的存在需要时间，出于性能考虑，最好只检查你将使用的 HTML5 功能，如图 A.1 所示。Modernizr 的自定义构建也会被压缩（开发版本则不是），因此库的大小会小得多。

![](img/2b138c20966528ff3745bbe6412f8a7f_379_0.png)

图 A.1. Modernizr 的下载页面提示

一旦你拥有库的副本，你就需要将文件包含在你的页面中。在本示例中，我们将把它添加到 head 中：

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>My Beautiful Sample Page</title>
<script src="modernizr-2.8.3.min.js"></script>
</head>
```

你可以用两种方式使用 Modernizr：与 CSS 一起使用，以及与 JavaScript 一起使用。让我们了解更多。

## 将 Modernizr 与 CSS 一起使用

当 Modernizr 运行时，它会为你要求它检测的每个功能向 html 标签添加一个新的类名。如果浏览器不支持该功能，它会在功能前加上 no- 前缀。

例如，如果你使用 Safari 6.2——它支持 HTML5 和 CSS3 中的几乎所有内容——并且你使用 Modernizr 的开发版本——它检查所有可用的 HTML5 功能——那么 Modernizr 运行后你的开始 html 标签看起来会大致如下（我们只显示其中一部分以节省本书的空间）：

```html
<html class="js no-blobworkers no-adownload applicationcache audiodata webaudio audio no-lowbattery no-batteryapi no-battery-api blobconstructor blob-constructor canvas dataurljpeg dataurlpng no-dataurlwebp canvastext contenteditable no-contentsecuritypolicy no-contextmenu cookies cors animations backgroundcliptext bgpositionshorthand bgpositionxy bgrepeatround bgrepeatspace backgroundsize bgsizecover borderimage borderradius boxshadow boxsizing csscalc checked csscolumns cubicbezierrange ...">
```

正如你所见，Modernizr 测试的所有功能的完整列表非常全面！再次提到，在你仍在测试时，这很棒。但一旦你准备好让你的网站投入生产，你应该创建 Modernizr 的自定义构建，并仅测试你打算使用的功能。





项目，确保你的项目只包含所需的最少量的 Modernizr 代码。

下载 Modernizr 并将其包含在项目中后，我们在 HTML 源代码的 html 元素中添加 no-js 类：

```
`<html class="no-js">`
```

我们为什么要这样做？如果禁用了 JavaScript，Modernizr 根本不会运行——但如果启用了 JavaScript，Modernizr 的第一项工作就是将 no-js 更改为 js。这样一来，你就可以根据 JavaScript 的存在与否，为样式提供钩子。

你可能在想：“这听起来很酷，但我到底该如何利用这些信息呢？”我们可以使用这些类来提供两种 CSS 风格：一种是针对支持某些功能的浏览器的样式，另一种是针对不支持这些功能的浏览器的不同样式。

由于这些类设置在 html 元素上，我们可以使用后代选择器，根据对给定功能的支持情况来定位页面上的任何元素。

举个例子。任何带有 .ad2 类且位于带有 .cssgradients 类的元素内部的元素（换句话说，即当 Modernizr 检测到渐变支持时的 html 元素），都将获得我们指定的样式：

```
`.cssgradients .ad2 {
    /* gradients are supported! Let’s use some! */
    background-image: linear-gradient(#FFF 0%, #000 100%);
}`
```

但如果不支持 CSS 渐变怎么办？我们可以更改样式，使用简单的 PNG 背景图片来重现相同的渐变效果。具体做法如下：

```
`.no-cssgradients .ad2 {
    background-image: url(../images/put_a_replacement_img_here.png);
}`
```

我们还可以利用 Modernizr 添加到 html 元素上的类来实现拖放（Drag and Drop）。我们在第 12 章中讨论过拖放，当时添加了几张可以拖到猫图片上被“吃掉”的电脑鼠标图片。这些图片都存储在 ID 为 mouseContainer 的 div 中。

在某些移动浏览器中，拖放无法正常工作，那为什么还要显示鼠标图片呢？如果不支持拖放，我们可以使用 Modernizr 隐藏该 div：

```
.no-draganddrop .mc { // mc is short for "mouse container"
visibility: hidden;
height: 0;
}
```

如果支持拖放，我们只需将 div 中的所有内容水平对齐：

```
.draganddrop .mc {
text-align: center;
}
```

## 将 Modernizr 与 JavaScript 配合使用

我们还可以在 JavaScript 中使用 Modernizr，以便在访问者的浏览器不支持你所使用的任何 HTML5 元素、CSS3 属性或（部分）API 时提供回退方案。

当 Modernizr 运行时，除了将所有这些类添加到你的 html 元素外，它还会创建一个全局 JavaScript 对象，你可以使用它来测试给定功能的支持情况。恰如其分的是，这个对象名为 Modernizr。它包含每个可测试的 HTML5、CSS3 和 API 功能的属性。

下面是几个示例：

```
Modernizr.draganddrop;
Modernizr.geolocation;
Modernizr.textshadow;
```

每个属性的值将是 true 或 false，具体取决于该功能是否在访问者的浏览器中可用。这很有用，因为我们可以提出诸如“我的访问者的浏览器是否支持地理定位？”之类的问题，然后根据答案采取相应行动。

下面是使用 if/else 块通过 Modernizr 测试拖放支持的示例：

```
if (Modernizr.draganddrop) {
  // go ahead and use the drag and drop API,
  // it's supported!
} else {
  // There is no support for drag and drop.
  // We can use jQuery UI Draggable(http://jqueryui.com/)
  // or the dropfile polyfill https://github.com/MrSwitch/dropfile
  // instead
}
```

## 延伸阅读

要了解有关 Modernizr 的更多信息，请参阅：

- Modernizr 文档²
- 一个相当全面且最新的 HTML5 和 CSS3 属性 Polyfill 列表，可与 Modernizr 配合使用，维护于 Modernizr wiki³
- “利用 Modernizr 发挥 HTML5 和 CSS3 的优势”，⁴ 一篇 A List Apart 文章

# 附录 B：WAI-ARIA

在第 2 章和第 3 章中，我们详细介绍了如何使用 HTML5 的新语义元素使我们的页面更具语义性，并可能更具可访问性。然而，仅靠改进语义通常不足以使复杂的 Web 应用程序完全可访问。

为了让我们的页面内容和功能对用户尽可能可访问，我们需要 WAI-ARIA 提供的增强功能，以扩展 HTML5 已经实现的内容。我们这里将避免深入讨论 WAI-ARIA——这是一个可以填满多个章节的话题——但我们觉得在这里提及它很重要，以便你了解自己的选择。

WAI-ARIA 代表 Web Accessibility Initiative-Accessible Rich Internet Applications（Web 无障碍倡议 - 可访问的富互联网应用程序）。W3C 网站¹ 上的 WAI-ARIA 概述将其解释为：

> > [...] 一种使 Web 内容和 Web 应用程序对残障人士更具可访问性的方法。它尤其有助于使用 Ajax、HTML、JavaScript 和相关技术开发的动态内容以及高级 JavaScript 密集型用户界面控件。

依赖屏幕阅读器技术或无法使用鼠标的用户，常常被排除在某些网站和 Web 应用程序功能之外——例如滑块、进度条和选项卡界面。借助 WAI-ARIA，你可以解决页面中的这些不足之处——即使内容和功能被困在复杂的应用程序架构中。因此，原本不可访问的网站部分可以提供给依赖辅助技术的用户使用。

## WAI-ARIA 如何补充语义

WAI-ARIA 为元素分配 **角色**，并为这些角色提供 **属性** 和 **状态**。下面是一个简单示例：

```
<li role="menuitemcheckbox" aria-checked="true">Sort by Date</li>
```

应用程序可能正在将列表项用作用于排序内容的链接元素；然而，如果没有 role 和 aria-checked 属性，屏幕阅读器将无法确定此元素的用途。仅靠语义（在此例中为列表项）无法提供任何信息。通过添加这些属性，辅助设备能够更好地理解此功能的用途。

对于语义元素——例如 header、h1 和 nav——在大多数情况下，WAI-ARIA 属性是不必要的，因为这些元素已经表达了它们是什么。相反，它们应该用于那些功能和目的无法从元素本身立即辨别的元素（或者在一个或多个主要浏览器中几乎没有或没有无障碍支持的元素）。

## WAI-ARIA 的现状

WAI-ARIA 规范仍在不断完善，HTML5 也是如此，因此这些技术尚未提供我们期望的所有好处。尽管我们描述了 WAI-ARIA 如何扩展页面元素的语义，但可能有必要在已经在名称中表达其含义的元素上包含 WAI-ARIA 角色，因为辅助技术尚不支持所有新的 HTML5 语义。换句话说，WAI-ARIA 可以作为一种临时解决方案，在屏幕阅读器赶上进度的同时，为 HTML5 页面提供无障碍访问。

例如，让我们来看看网站导航：

```
<nav role="navigation">
  <ul>
    ...
  </ul>
</nav>
```

看起来我们在这里重复了：nav 元素暗示其中包含的链接列表构成一个导航控件，但我们仍然向其添加了 WAI-ARIA 角色 navigation。在许多情况下，这种重复通常是必要的。对于 nav 元素，Internet Explorer 是唯一默认不正确公开 "navigation" 角色的浏览器，因此目前添加此属性是必要的。

这意味着一旦 HTML5 语义和无障碍访问得到完全支持，WAI-ARIA 就会变得多余吗？不。WAI-ARIA 中存在一些没有对应 HTML5 元素的角色；例如，timer 角色。虽然你可以使用 HTML5 time 元素来表示计时器，并使用 JavaScript 对其进行更新，但你无法向屏幕阅读器指示这是一个计时器，而不仅仅是静态时间的指示。

要让屏幕阅读器访问 WAI-ARIA 角色，浏览器必须通过无障碍 API 公开它们。这使得屏幕阅读器可以与元素进行交互，类似于访问原生桌面控件的方式。

浏览器对 ARIA 功能的支持一直在增长，目前非常出色。所有最新版本的浏览器至少部分支持 WAI-ARIA。关于特定操作系统上浏览器对 WAI-ARIA 等无障碍功能支持的相当最新的指南，可以在 Paciello Group 的网站3 上找到。

值得注意的是，并非所有可能从 WAI-ARIA 角色中受益的用户都在使用它们。2014 年 1 月，WebAIM（Web Accessibility In Mind）进行了第五次屏幕阅读器用户调查，4 结果显示，约 28% 的参与者很少或从未通过 ARIA 地标导航网页。好消息是，使用 ARIA 地标的用户数量在增加。2010 年，在一项类似的调查5 中，超过 50% 的人要么不使用 ARIA 角色，要么不知道 ARIA 角色的存在。

简而言之，WAI-ARIA 得到了相当好的支持，在 HTML5 文档中包含这些属性不会造成任何损害。它们可以通过 HTML5 标记验证，尽管全部好处尚未显现，但只会随着时间的推移而增加。

## 延伸阅读

如前所述，全面介绍所有 WAI-ARIA 角色超出了本书的范围，但如果你有兴趣了解更多，我们推荐官方



首先是规范⁶。W3C 还整理了一份更简短的入门指南⁷ 和一份编写实践指南⁸。

你也可以查看 Stephan Max 在 SitePoint 上的 WAI-ARIA 入门⁹。最后，你可能会发现审阅 HTML5 Accessibility¹⁰ 很有用，这是一个由无障碍专家 Steve Faulkner 维护的网站，以图表形式总结了不同浏览器从无障碍角度处理 HTML5 语义元素的方式。

- ⁶ http://www.w3.org/TR/wai-aria/
- ⁷ http://www.w3.org/TR/wai-aria-primer/
- ⁸ http://www.w3.org/TR/wai-aria-practices/
- ⁹ http://www.sitepoint.com/introduction-wai-aria/
- ¹⁰ http://www.html5accessibility.com/

# 附录 C：Microdata

Microdata 是另一种正在迅速获得采用和支持的技术，但与 WAI-ARIA 不同，它在技术上是 HTML5 的一部分。尽管仍处于早期开发阶段，但在此提及 Microdata 规范是值得的，因为该技术让我们得以一窥文档可读性和语义的未来可能。

在规范中，**Microdata** 被定义为一种机制，它“以易于编写的方式允许将机器可读数据嵌入 HTML 文档，并具有明确的解析模型。”

使用 Microdata，页面作者可以为 HTML 元素添加特定标签，对其进行注释，以便机器或机器人可以读取。这是通过自定义词汇表来完成的。例如，你可能希望脚本或其他第三方服务能够访问你的页面，并以某种方式与页面上的特定元素进行交互。使用 Microdata，你可以扩展现有的语义元素（例如 `article` 和 `figure`），以允许这些服务对注释内容进行专门访问。

这可能看起来令人困惑，所以让我们来考虑一个现实世界的例子。假设你的网站包含电影评论。你可能将每条评论放在一个 `article` 元素中，并为你的评论附上若干颗星或百分比得分。但是，当像 Google 的搜索蜘蛛这样的机器出现时，它无法知道你的内容中哪部分是实际的评论——它看到的只是页面上的一堆文本。

机器为什么想知道你对一部电影的看法？值得考虑的是，Google 最近开始在其搜索结果页面中显示更丰富的信息，以向搜索者提供不仅仅是查询的文本匹配。它通过使用 Microdata 或其他类似技术读取这些网站页面中编码的评论信息来实现这一点。图 C.1 显示了电影评论信息的示例。

![](img/2b138c20966528ff3745bbe6412f8a7f_390_0.png)

图 C.1. Google 利用 Microdata 在搜索结果中显示其他信息

通过使用 Microdata，你可以精确指定页面的哪些部分对应评论、人物、事件等——所有这些都使用软件应用程序可以理解和利用的一致词汇表。

## HTML5 的语义是否足够？

HTML5 规范现在包含许多新元素，以允许更具表现力的标记。但是，向 HTML 添加仅由少数人使用的元素将适得其反。这会使语言臃肿，使其功能从所有角度都难以维护——无论是规范作者、浏览器供应商还是标准组织。

另一方面，Microdata 允许开发者为特定情况使用自定义词汇表（无论是现有的还是他们自己的）——这些情况无法使用 HTML5 的语义元素实现。因此，现有的 HTML 元素和 HTML5 中添加的新元素被保留为一种语义基线，而特定的注释可以由开发者创建以满足他们自己的需求。

## Microdata 语法

Microdata 与现有的格式良好的 HTML 内容一起工作，并通过名称-值对（也称为 **属性**）添加到文档中。Microdata 禁止你创建新元素；相反，它为你提供了添加自定义属性的选项，这些属性扩展了现有元素的语义。

下面是一个简单示例：

```html
<aside itemscope>
  <h1 itemprop="name">John Doe</h1>
  <p><img src="http://www.sitepoint.com/bio-photo.jpg" alt="John Doe" itemprop="photo"></p>
  <p><a href="http://www.sitepoint.com" itemprop="url">Author's website</a></p>
</aside>
```

在上面的示例中，我们有一个放在 `aside` 元素内的普通作者简介。你首先会注意到的奇特之处是布尔型 `itemscope` 属性。这将 `aside` 元素标识为定义我们 Microdata 词汇表范围的容器。`itemscope` 属性的存在定义了规范所称的 **项目**。每个项目由一组名称-值对来描述。

定义词汇表范围的能力使我们能够在单个页面上定义多个词汇表。在此示例中，`aside` 元素内的所有名称-值对都是单个 Microdata 词汇表的一部分。

在 `itemscope` 属性之后，下一个值得关注的项目是 `itemprop` 属性，其值为 "name"。此时，解释脚本如何从这些属性获取信息，以及我们所说的“名称-值对”是什么意思，可能是个好主意。

## 理解名称-值对

名称是在 `itemprop` 属性的帮助下定义的属性。在我们的示例中，第一个属性名称碰巧是一个名为 `name` 的属性。此范围内还有两个其他属性名称：`photo` 和 `url`。

给定属性的值的定义方式因属性声明所在的元素而异。对于大多数元素，值取自其文本内容；例如，我们示例中的 name 属性将从 h1 标签的开始和结束标签之间的文本内容获取其值。其他元素的处理方式不同。

photo 属性从图像的 src 属性获取其值，因此该值由指向作者照片的 URL 组成。url 属性虽然定义在具有文本内容的元素上（即短语“Author’s website”），但不使用此文本内容来确定其值；相反，它从 href 属性获取其值。

其他不使用其关联文本内容来定义 Microdata 值的元素包括 meta、iframe、object、audio、link 和 time。有关从文本内容以外的位置获取其值的元素的综合列表，请参阅 Microdata 规范的“值”部分。²

## Microdata 命名空间

迄今为止我们所描述的内容对于不打算重用的 Microdata 是可以接受的——但这有点不切实际。Microdata 的真正威力在第三方脚本和页面作者可以访问我们的名称-值对并为其找到有益用途时才会释放，正如我们所讨论的那样。

为了实现这一点，每个项目必须通过 itemtype 属性定义一种类型。请记住，在 Microdata 的上下文中，项目是设置了 itemscope 属性的元素。该元素内的每个元素和名称-值对都是该项目的一部分。因此，itemtype 属性的值定义了该项目词汇表的命名空间。让我们向我们的示例添加一个 itemtype：

```html
<aside itemscope itemtype="http://schema.org/Person">
<h1 itemprop="name">John Doe</h1>
<p><img src="http://www.sitepoint.com/bio-photo.jpg" alt="John Doe" itemprop="photo"></p>
<p><a href="http://www.sitepoint.com" itemprop="url">Author's website</a></p>
</aside>
```

在我们的项目中，我们使用的是 "http://schema.org/Person" URL，它来自 Schema.org，³ 这是一个由几家主要搜索引擎支持的协作项目。该网站包含许多 Microdata 词汇表，包括 Organization、Person、Review、Event 等。

## 延伸阅读

这份对 Microdata 的简要介绍远远不足以涵盖该主题，但我们希望它能让你了解使用这项技术扩展文档语义时所能实现的可能性。

这是一个非常广泛的主题，需要超出本来源进行阅读和研究。考虑到这一点，如果你想深入了解 Microdata 提供的可能性，这里有几个链接可供查看：

- "在 HTML5 Doctor 上扩展 HTML5—Microdata⁴"
- W3C Microdata 规范⁵
- Mark Pilgrim 对 Microdata 的出色概述⁶
- Google 的 Rich Snippets 帮助⁷
- "在 SitePoint 上使用架构提高搜索结果中的内容可见性⁸"

³ http://schema.org/
⁴ http://html5doctor.com/microdata/
⁵ http://www.w3.org/TR/microdata/
⁶ http://diveintohtml5.info/extensibility.html
⁷ http://www.google.com/support/webmasters/bin/answer.py?hl=en&answer=99170
⁸ http://www.sitepoint.com/using-schemas-improve-content-visibility-search-results/




<!-- 无内容 -->
