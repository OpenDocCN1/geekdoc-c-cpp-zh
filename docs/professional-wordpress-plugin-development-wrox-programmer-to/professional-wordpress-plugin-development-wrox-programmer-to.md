# WordPress 插件开发 高级指南














## 前言

**起步** 作为一个简单的博客系统，在过去几年中，WordPress 已演变为功能齐全且广泛使用的内容管理系统。它为全球个人和公司提供了一个免费开源的替代方案，以取代封闭源代码且通常非常昂贵的系统。

当我说功能齐全时，这之所以真正成立，是因为可以以插件形式添加所需的任何功能。WordPress 的核心很简单：你需要什么功能就添加什么插件。开发插件让你能够站在巨人的肩膀上：你可以展示你特定的专业领域，帮助用户获益，而无需处理你不关心或不了解的 WordPress 部分。

我编写了几十个插件，总下载量达数百万次。这改变了我的生活。这帮助我为自己建立了一项业务，从事开发和（SEO）咨询工作。这也是我们外联工作的一部分！

我希望五年前我作为业余爱好开始为 WordPress 开发插件时，这本书就已经问世。这本可以让我省下无数在代码和未完成文档中摸索的时间。我总是不得不重写部分内容，因为我发现了另一种最佳实践，或者更简单的做法。

虽然这本书当时还不存在，但本书的作者在我的插件开发过程中始终是优秀信息的来源。每位作者都是各自领域的专家；他们共同组成了撰写本书的最佳团队之一。

WordPress 让人们可以通过文字、声音和视觉轻松表达观点。对于编写代码的人来说，WordPress 允许你通过代码表达自己。而且很简单。任何人都可以编写 WordPress 插件。有了这本指南，你可以编写一个忠实于 WordPress 原始愿景的插件：代码即诗歌。

祝编码愉快！

## 简介

**亲爱的读者，** 感谢您选购本书！您可能已经听说过 WordPress，它是当今最流行的自托管内容管理系统（CMS）和博客软件。WordPress 驱动着互联网上成百上千万个网站，包括 TechCrunch 和 CNN 博客等知名网站。使 WordPress 如此受欢迎的是它免费、开源且可无限扩展。得益于强大、架构合理且易于使用的插件系统，您可以自定义 WordPress 的工作方式并扩展其功能。官方插件仓库中已有上万个免费插件，但它们无法满足您的所有需求或客户请求。而本书正是为此而来！

截至撰写本文时，我们（Brad、Ozh 和 Justin）已公开发布 50 个插件，下载量近一百万次，这还不包括私人客户工作。这是宝贵的综合经验，我们将利用这些经验，通过实践示例和您与客户会遇到的真实场景，手把手教您如何为 WordPress 编写自己的插件。

我们撰写本书的主要原因是为 WordPress 插件开发者创建一个卓越的资源。在为 WordPress 创建插件时，在一个地方找到所需资源可能是一项挑战。许多在线教程和指南已过时，并推荐错误的插件开发方法。本书是迄今为止最全面的插件开发信息集合之一，任何想要从零开始探索 WordPress 插件开发的人都应将其视为必读书籍。

### 本书适合人群

本书面向希望 WordPress 按照自己和客户意愿运作的专业 Web 开发者。WordPress 已被证明是构建从简单静态页面到功能齐全的社区网络等任何类型网站的卓越平台。学习如何编写插件将帮助您充分利用 WordPress，并以具成本效益的方式开发每个客户的功能。

本书也适合希望拓展技能组合、了解 WordPress 功能内部运作并接 WordPress 项目的代码自由职业者。由于 WordPress 是用于编码和驱动网站的最流行软件，因此了解系统底层运作方式以及如何让引擎为您所用至关重要。学习如何编写插件将是您简历和名片上的一笔宝贵财富。

最后，本书也适合希望摸索 WordPress 博客工作原理、发现精简灵活源代码的无限潜力，并了解如何与事件流交互的业余 PHP 程序员。开源的美妙之处在于它易于学习，也易于回馈。本书将帮助您迈出第一步，进入一个欢迎您的创造力和贡献的社区。

简而言之，本书适合任何希望扩展 WordPress 工作方式的人，无论是出于兴趣还是盈利。

### 使用本书所需条件

本书假设您已经搭建好 Web 服务器并运行 WordPress。为方便起见，建议您的 Web 服务器运行在本地主机上，这样在阅读本书时修改插件文件会更容易，但使用在线服务器也可以。

本书的骨干是用 PHP 编写的代码片段：您应该能够熟练阅读和编写基本 PHP 代码，或参考 PHP 文档来弥补对基本函数知识的任何缺口。高级 PHP 代码技巧也有解释，因此您不需要是 PHP 专家。

您需要具备基本的 HTML 知识才能完全理解所有代码。对数据库和 MySQL 语法有基本了解将有助于掌握高级主题。为了充分利用专门介绍 JavaScript 和 AJAX 的章节，了解 JavaScript 代码和 jQuery 语法将是一个加分项。

### 本书涵盖内容

截至撰写本文时，WordPress 3.1 即将发布，本书是与该版本同步开发的。遵循本书中概述的最佳编码实践并使用内置 API，是编写未来兼容代码的关键，这些代码在 WordPress 新版本发布时不会被弃用。我们相信本书中的每个代码片段在未来几年内仍将准确且最新，就像我们多年前编写的几个插件至今仍完全可用一样。

### 本书结构

迄今为止，本书是您能找到的关于 WordPress 插件的最强大、最全面的资源之一。本书涵盖了许多 WordPress API 的高级领域，例如重写 API、计划任务和自定义文章类型。本书分为三个主要部分。如果您刚开始接触 WordPress 插件的奇妙世界，则必须阅读前三章（简介、插件基础和钩子）。第 4 章到第 7 章将涵盖编写插件的大多数常见主题，理解它们在阅读后续章节时将很有用。其余章节涵盖高级 API 和函数，可以按任何顺序阅读，有时会参考其他章节以了解特定函数的详细信息。

### 约定

为了帮助您充分利用文本并跟踪正在发生的事情，我们在全书中使用了一系列约定。





> 带有警告图标的方框（如本示例）包含重要且不容遗忘的信息，这些信息与周围文本直接相关。

> 铅笔图标表示当前讨论中的注释、提示、技巧、窍门和旁注。

关于文本中的样式：

- 我们在介绍新术语和重要单词时会加以突出显示。
- 我们按如下方式显示键盘按键：Ctrl+A。
- 我们按如下方式显示文件名、URL 和文本中的代码：persistence.properties。
- 我们以两种不同的方式呈现代码：
  - 我们对大多数代码示例使用无高亮的等宽字体。
  - 我们使用粗体来强调在当前上下文中特别重要的代码，或显示与先前代码片段的更改。

## 源代码

在学习本书中的示例时，您可以选择手动输入所有代码，或使用随书提供的源代码文件。本书中使用的所有源代码均可在 www.wrox.com 上下载。进入该网站后，只需找到本书的标题（使用搜索框或标题列表之一），然后在图书详情页上单击“下载代码”链接，即可获取本书的所有源代码。网站上包含的代码通过以下图标突出显示：

![](img/faa0d738571cb7845db4182d73d9a51c_18_0.png)

代码清单在标题中包含文件名。如果只是一个代码片段，您会在类似这样的代码注释中找到文件名：

```
`Code snippet filename`
```

> 由于许多书籍的标题相似，您可能会发现按 ISBN 搜索最为方便；本书的 ISBN 是 978-0-470-91622-3。

下载代码后，只需使用您喜欢的压缩工具将其解压缩。或者，您可以访问 www.wrox.com/dynamic/books/download.aspx 上的 Wrox 主要代码下载页面，查看本书及所有其他 Wrox 图书提供的代码。

## 勘误

我们竭力确保文本和代码中没有错误。然而，没有人是完美的，错误确实会发生。如果您在我们的某本书中发现错误（例如拼写错误或有缺陷的代码片段），我们将不胜感激地接收您的反馈。通过提交勘误，您可能会为其他读者节省数小时的沮丧时间，同时，您也将帮助我们提供更高质量的信息。

要查找本书的勘误页面，请访问 www.wrox.com，并使用搜索框或标题列表之一查找书名。然后，在图书详情页上，单击“图书勘误”链接。在此页面上，您可以查看提交给本书并由 Wrox 编辑发布的所有勘误。包含每本书勘误链接的完整图书列表也可在 www.wrox.com/misc-pages/booklist.shtml 上查阅。

如果您在“图书勘误”页面上未发现“您”的错误，请访问 www.wrox.com/contact/techsupport.shtml 并填写表格，将您发现的错误发送给我们。我们将检查信息，如果合适，会在图书的勘误页面上发布消息，并在本书的后续版本中修复该问题。

## P2P.WROX.COM

如需与作者和同行讨论，请加入 p2p.wrox.com 上的 P2P 论坛。论坛是一个基于 Web 的系统，您可以在其中发布与 Wrox 图书及相关技术相关的消息，并与其他读者和技术用户互动。论坛提供订阅功能，当论坛上有新帖子时，会向您发送您选择的感兴趣主题的电子邮件。Wrox 作者、编辑、其他行业专家以及您的同行读者都活跃在这些论坛上。

在 p2p.wrox.com 上，您会发现许多不同的论坛，它们不仅能帮助您阅读本书，还能帮助您开发自己的应用程序。要加入论坛，请按照以下步骤操作：

- 1. 访问 p2p.wrox.com 并单击“注册”链接。
- 2. 阅读使用条款并单击“同意”。
- 3. 填写加入所需的信息，以及您希望提供的任何可选信息，然后单击“提交”。
- 4. 您将收到一封电子邮件，其中包含有关如何验证帐户并完成加入流程的信息。

> 您无需加入 P2P 即可阅读论坛中的消息，但若要发布自己的消息，则必须加入。

加入后，您可以发布新消息并回复其他用户发布的消息。您可以随时在 Web 上阅读消息。如果您希望将特定论坛的新消息发送到您的电子邮件，请在论坛列表中单击论坛名称旁的“订阅此论坛”图标。

有关如何使用 Wrox P2P 的更多信息，请务必阅读 P2P 常见问题解答，以了解论坛软件的工作原理，以及许多特定于 P2P 和 Wrox 图书的 P2P 常见问题。要阅读常见问题解答，请单击任何 P2P 页面上的“常见问题”链接。

## 插件简介

### 本章内容

- 了解插件
- 使用可用的 WordPress API
- 插件加载顺序
- 查找热门插件的示例
- 确定插件和主题功能的分离
- 管理和安装插件
- 了解 WordPress 插件的类型

WordPress 是当今最流行的开源内容管理系统之一。WordPress 如此受欢迎的主要原因之一是，您可以通过插件轻松自定义 WordPress。WordPress 拥有一个出色的框架，为插件开发者提供了以任何可想象的方式扩展 WordPress 所需的工具。

了解插件的工作原理以及 WordPress 中可用的工具，是开发专业 WordPress 插件的关键知识。

### 什么是插件？

WordPress 中的插件是一种 PHP 脚本，用于扩展或更改 WordPress 的核心功能。简单来说，插件是安装在 WordPress 中以添加功能或一组功能的文件。插件的复杂程度各不相同，从简单的社交网络插件到极其复杂的电子商务软件包不等。插件在 WordPress 中可以做的事情没有限制；正因为如此，可供下载的插件数不胜数。

## 插件如何与 WordPress 交互

WordPress 提供了许多不同的 API 供您的插件使用。每个 API（即应用程序编程接口）都以不同的方式帮助与 WordPress 交互。以下是 WordPress 中主要可用 API 及其功能的列表：

- **插件** — 提供一组钩子，使插件能够访问 WordPress 的特定部分。WordPress 包含两种不同类型的钩子：动作和过滤器。动作钩子使您能够在执行过程中的特定点触发自定义插件代码。例如，您可以触发一个自定义函数，在用户在 WordPress 中注册用户帐户后运行。过滤器钩子在添加文本之前或从数据库检索文本之后对其进行修改。
- **小部件** — 在插件中创建和管理小部件。小部件出现在“外观 → 小部件”屏幕下，可添加到主题中的任何已注册侧边栏。该 API 允许在侧边栏中使用同一小部件的多个实例。
- **短代码** — 为您的插件添加短代码支持。短代码是一个简单的钩子，使您能够通过在帖子或页面中添加类似 [shortcode] 的内容来调用 PHP 函数。
- **HTTP** — 从您的插件发送 HTTP 请求。此 API 从外部 URL 检索内容，或用于向 URL 提交内容。目前您有五种不同的方法来发送 HTTP 请求。此 API 标准化该过程，并在执行前测试每种方法。根据您的服务器配置，API 将使用适当的方法并发出请求。
- **设置** — 为您的插件插入设置或设置部分。使用设置 API 的主要优势是安全性：所有设置数据都经过清理，因此在保存插件设置时，您无需担心跨站请求伪造 (CSRF) 和跨站脚本 (XSS) 攻击。
- **选项** — 在插件中存储和检索选项。此 API 具有创建新选项、更新现有选项、删除选项以及检索任何已定义选项的功能。
- **仪表盘小部件** — 创建管理仪表盘小部件。小部件会自动出现在 WordPress 的仪表盘上，并包含所有标准自定义功能，包括最小化、拖放以及用于隐藏的屏幕选项。
- **重写** — 在插件中创建自定义重写规则。此 API 使您能够添加静态端点 (/custom-page/)、结构标签 (%postname%) 以及其他馈送链接 (/feed/json/)。
- **瞬态** — 在插件中创建临时选项（缓存数据）。此 API 类似于选项 API，但所有选项都带有过期时间保存。
- **数据库** — 访问 WordPress 数据库。这包括为插件创建、更新、删除和检索数据库记录。





WordPress 还支持可插拔函数。这些函数允许你在插件中覆盖特定的核心函数。例如，`wp_mail()` 函数是一个可插拔函数。你可以轻松在插件中定义此函数，并使用 SMTP 而不是默认方法发送电子邮件。所有可插拔函数都在核心 WordPress 文件 `/wp-includes/pluggable.php` 中定义。

在特定的插件任务期间，你可以使用一些预定义的函数，例如插件激活或停用时，甚至在插件卸载时。第 2 章“插件基础”详细介绍了这些函数。

## 插件何时加载？

当调用由 WordPress 驱动的网页时，插件会在进程早期加载。图 1-1 显示了在 WordPress 中加载页面时的标准加载流程图：

图 1-1 说明了在 WordPress 中加载页面时的标准流程。加载管理页面时，流程会略有变化。差异很小，主要涉及加载哪个主题：管理主题与你的网站主题。

![](img/faa0d738571cb7845db4182d73d9a51c_24_0.png)

图 1-1

## 可用插件

在研究可用插件时，你需要知道在哪里可以找到 WordPress 插件。你可以在互联网上的任何地方下载插件，但这并不总是个好主意。

> 与任何软件一样，从不可信来源下载插件可能导致恶意软件注入和插件文件被篡改。最好只从受信任的网站和官方来源（例如官方插件目录）下载插件。

## 官方插件目录

研究可用 WordPress 插件时，首先要访问的地方是 WordPress.org 上的官方插件目录。插件目录位于 http://wordpress.org/extend/plugins/。拥有超过 10,000 个可用插件和超过 1 亿次插件下载量，不难看出插件在每个 WordPress 网站中所起的重要作用。插件目录中所有可用插件均为 100% GPL 许可，可免费用于个人或商业用途。

## 流行插件示例

查看下载量最大的五个可用 WordPress 插件，以了解它们的多样性：

- All in One SEO Pack — 为 WordPress 添加高级搜索引擎优化功能。功能包括所有内容的自定义元数据、规范 URL、自定义文章类型支持等！
  http://wordpress.org/extend/plugins/all-in-one-seo-pack/
- Google XML Sitemaps — 为所有内容生成 XML 站点地图，以提交给 Google、Bing 和 Ask.com 等流行搜索引擎。
  http://wordpress.org/extend/plugins/google-sitemap-generator/
- Akismet — 一款流行的 WordPress 评论垃圾邮件过滤器。它会将所有评论与 Akismet Web 服务进行核对，以验证评论是否为垃圾邮件。
  http://wordpress.org/extend/plugins/akismet/
- NextGEN Gallery — 为 WordPress 添加高级图片画廊支持。你可以轻松创建和管理图片画廊及幻灯片。画廊可以嵌入到文章或页面中。
  http://wordpress.org/extend/plugins/nextgen-gallery/
- Contact Form 7 — 为 WordPress 中的任何文章或页面添加联系表单。支持多个联系表单、Akismet 垃圾邮件过滤和 CAPTCHA。
  http://wordpress.org/extend/plugins/contact-form-7/

如你所见，上述插件可以处理任何任务。这些插件添加的功能是通用的，也是互联网上大多数网站都应该具备的功能。

## 流行插件标签

现在你将了解一些流行的插件标签。插件标签就像博客文章标签一样，是描述插件目录中插件的简单关键字。这样可以方便地按标签搜索现有插件。以下是流行示例：

- Twitter — 每个人都喜欢使用 Twitter 进行微博和分享链接。你可以找到大量与 Twitter 相关的 WordPress 插件。
  http://wordpress.org/extend/plugins/tags/twitter
- Google — 由于有众多不同的服务和 API，Google 是一个流行的插件标签。从 Google 广告到 Google 地图，一切都已集成到 WordPress 插件中。
  http://wordpress.org/extend/plugins/tags/google
- Widget — 大多数包含小工具的插件也会使用小工具标签。这对于查看 WordPress 上可用的各种不同类型的小工具非常有帮助。
  http://wordpress.org/extend/plugins/tags/widget

查看流行插件标签是在为 WordPress 开发新插件时获取灵感的好方法。

## 插件的优势

WordPress 为使用插件提供了许多优势。你需要了解构建插件的优势，才能真正理解为什么应该构建插件。这也有助于确定 WordPress 中特定插件的需求。

## 不修改核心文件

插件的主要优势之一是能够在不修改任何核心文件的情况下修改 WordPress 的行为。核心文件是指默认 WordPress 安装的一部分的任何文件。

修改核心文件会在发布新版本时使 WordPress 更新变得困难。如果你对核心文件进行了任何修改，更新发生时该修改将被覆盖。保持 WordPress 更新到最新版本对于保障网站安全至关重要。

修改核心文件还可能导致网站不稳定。WordPress 的不同区域依赖其他区域才能按预期运行。如果你修改了一个核心文件，并且它不再按预期工作，可能会导致不稳定，并且很可能会破坏 WordPress 中完全不相关的功能。

## 何必重复造轮子

构建插件的另一个优势是，你的插件已经有现成的结构可用。许多常见功能已经开发完成，可直接在你的插件中使用。例如，你可以利用 WordPress 内置的用户角色。使用用户角色，你可以轻松限制代码仅在用户是管理员时执行。请看示例：

```
<?php
if ( current_user_can( 'manage_options' ) ) {
    //any code entered here will only be executed IF
    //user is an administrator
}
?>
```

如你所见，在插件中执行任何代码之前，验证用户是否拥有适当权限非常简单。你将在第 8 章“用户”中了解用户帐户和角色。

另一个示例是，在 WordPress 中发送电子邮件。当然，你可以在插件中创建一个新函数来发送电子邮件，但何必呢？WordPress 有一个名为 wp_mail() 的方便函数用于发送电子邮件。请看示例：

```
<?php
$email_to = 'you@example.com';
$email_subject = 'Plugin email example';
$email_message = 'How do you like my new plugin?';
wp_mail( $email_to, $email_subject, $email_message );
?>
```

如你所见，在 WordPress 中发送电子邮件再简单不过了。除非你的插件需要一些自定义的电子邮件功能，否则你不需要从头重新创建这个函数。使用此函数还可以确保从 WordPress 发送电子邮件的最广泛采用率，因为你使用的是内置函数。

利用 WordPress 可用的内置功能可以大大缩短插件开发时间。不重复造轮子的另一个优势是，这种方法通常可以让你的插件在更多服务器和配置上运行，从而最大限度地提高兼容性。不要为 WordPress 中已存在的功能重复造轮子。

## 分离插件和主题

插件可以控制渲染过程；因此，插件可以成为“主题”。同样，主题可以包含插件功能。正因为如此，两者之间的区别有时会变得模糊，那么为什么不直接将插件代码包含在主题中呢？这是一个常见问题，可能有几种不同的答案。

主题应该包含插件功能吗？简短的回答是不。主要原因是插件旨在为 WordPress 添加功能和特性，无论使用哪个主题。这在你的网站设计和网站功能之间创建了良好的分离。之所以需要这种分离，是为了让你的主题不直接绑定到所需功能。WordPress 的构建方式允许你随时只需点击几下即可轻松更改设计或主题。如果所有插件功能都存在于你的主题中，并且你切换了主题，你将失去所需的所有功能。

也有强烈的观点认为某些功能应该包含在主题中。大多数主题包含的常见功能是面包屑导航。这个功能当然可以作为插件存在，但作为以导航为中心的功能，将其包含在主题中是合理的。搜索引擎优化功能也是当今主题中常见的功能。

## 轻松更新

WordPress 使将插件更新到最新版本变得容易。从 WordPress.org 插件目录安装的每个插件在插件有新版本发布时都会提醒你。更新插件就像在插件屏幕的插件详细信息下方点击更新通知一样简单。

未从插件目录安装的插件也可以使用 WordPress 的自动更新功能进行更新。插件作者必须定义 WordPress 可以下载最新版本的位置，其余的它会处理好。如果插件作者未定义此位置，你必须手动更新插件。

保持插件更新是保持网站免受安全漏洞和错误影响的重要部分。





## 更易于共享和重用

插件很容易与他人共享。与其让某人修改您主题或 WordPress 中的特定代码行，不如共享一个插件要容易得多。使用插件还可以轻松在多个网站上使用相同的功能。如果您找到一组喜欢的插件，可以轻松地在您创建的每个 WordPress 网站上安装它们。

## 插件沙箱

在 WordPress 中激活有故障的插件时，不会损坏您的网站。如果插件触发致命错误，WordPress 会在其有机会之前自动禁用该插件。这种故障安全功能使激活和测试新插件的风险更小。即使插件确实导致白屏死亡（错误消息），您也可以轻松重命名插件文件夹，WordPress 会禁用该插件。这使得有问题的插件因错误而将您锁在自己网站之外变得不可能。

另一方面，如果您修改 WordPress 核心，您肯定会导致致命错误，从而使您的网站崩溃。这还可能包括对 WordPress 造成无法恢复的损坏。

## 插件社区

一个庞大的社区围绕插件开发、共享知识和代码以及创建精彩插件而形成。参与社区是将您的插件开发技能提升到更高水平的好方法。第 18 章“开发者工具箱”涵盖了其中许多资源。

## 安装和管理插件

WordPress 中的所有插件管理都在 WordPress 控制面板的插件屏幕下进行，如图 1-2 所示。

图 1-2 所示的菜单仅对 WordPress 管理员可用，因此非管理员无法看到此菜单。如果您使用 WordPress 的多站点功能，插件菜单默认隐藏。您需要在 网络管理 → 设置 下启用该菜单。

![](img/faa0d738571cb7845db4182d73d9a51c_28_0.png)

## 安装插件

WordPress 提供三种不同的方法来安装新插件。您的服务器设置决定了使用哪种方法最佳。

第一种方法使用内置自动安装程序。此方法使您可以直接从 WordPress 网站的管理控制面板搜索 WordPress.org 上的插件目录。找到要安装的插件后，只需单击安装链接，插件将自动下载并安装。

第二种方法使用 ZIP 上传器。ZIP 压缩的插件文件可以由 WordPress 上传、解压缩和安装。要使用此方法，请单击安装插件页面顶部的上传链接。单击浏览按钮并选择要安装的插件 ZIP 文件。选择插件后，单击立即安装按钮，如图 1-3 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_29_0.png)

图 1-3

在 WordPress 中安装插件的第三种也是最后一种方法使用文件传输协议 (FTP)。使用 FTP 只是使用 FTP 客户端连接到您的 Web 服务器，并手动将插件上传到您的 WordPress 安装中。要使用此方法，请将未压缩的插件文件夹或文件上传到 Web 服务器上的 wp-content/plugins 目录。

## 管理插件

在 WordPress 中安装插件后，您可以在 插件 > 插件 屏幕下管理它，以及所有其他插件。在这里，您可以找到 WordPress 安装中可用的所有插件列表，无论是否激活。您可以从该屏幕轻松激活、停用、编辑、更新和删除插件。

插件屏幕还具有批量操作功能，用于激活、停用、更新和删除插件。选中要管理的所有插件，然后从下拉菜单中选择相应的批量操作。此过程使管理多个插件变得轻而易举！

## 编辑插件

WordPress 在 插件 > 编辑器 屏幕下提供内置插件编辑器。插件编辑器使您可以查看和编辑 WordPress 中任何已安装插件的源代码。请记住，只有当插件文件可由 Web 服务器写入时，您才能编辑源代码，否则您只能查看代码。

要使用编辑器，请从编辑插件页面左上角的下拉菜单中选择插件。编辑器列出所选插件关联的所有文件。还有一个文档查找功能，可轻松研究您正在审查的插件中特定函数的用途。

> 使用内置插件编辑器时请注意：浏览器没有撤销按钮。也没有代码修订历史记录，因此一次错误的代码编辑可能会使您的整个网站崩溃且无法恢复更改。最好仅将代码编辑器用作参考，切勿使用它来编辑您的插件文件。

## 插件目录

一个鲜为人知的事实是，WordPress 实际上有两个插件目录。主要插件目录位于标准 WordPress 安装的 wp-content/plugins 下。第二个鲜为人知的插件目录位于 wp-content/mu-plugins 下。mu-plugins 目录（代表 Must-Use）不会由 WordPress 自动创建，因此必须手动创建才能使用。

两者之间的主要区别在于，mu-plugins 目录用于始终执行的插件。这意味着包含在此目录中的任何插件都将自动加载到 WordPress 中，如果您运行多站点，则会加载到网络中的所有站点。

> mu-plugins 目录不会读取子文件夹中的插件，因此所有插件必须是单独的文件，或者必须包含存在于子目录中的其他文件。除非包含在主插件文件中，否则子文件夹中的任何插件文件都将被忽略。

## 插件类型

WordPress 为插件提供了几种不同的类型和状态，如图 1-4 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_30_0.png)

图 1-4

- 激活 — 插件在 WordPress 中处于活动状态并正在运行。
- 未激活 — 插件已安装但未激活。插件的代码不会被执行。
- 必须使用 — 安装在 wp-content/mu-plugins 目录中的所有插件。所有必须使用（MU）插件都会自动加载。停用 MU 插件的唯一方法是将其从目录中完全删除。
- 放入式插件 — WordPress 的核心功能可以由放入式插件替换。这些插件是位于 wp-content 目录中的特定命名的 PHP 文件。如果 WordPress 检测到其中一个文件，它将自动加载并在插件屏幕的放入式插件筛选器下列出。目前有十个可用的放入式插件：
  - advanced-cache.php — 高级缓存插件
  - db.php — 自定义数据库类
  - db-error.php — 自定义数据库错误消息
  - install.php — 自定义安装脚本
  - maintenance.php — 自定义维护消息
  - object-cache.php — 外部对象缓存
  - sunrise.php — 高级域映射
  - blog-deleted.php — 自定义博客已删除消息
  - blog-inactive.php — 自定义博客未激活消息
  - blog-suspended.php — 自定义博客已暂停消息

最后四个放入式插件特定于 WordPress 多站点功能。标准 WordPress 安装将无法使用这些插件。

在开发新插件时，在开始开发过程之前，确定要创建哪种类型的插件。大多数插件将是标准 WordPress 插件，但偶尔您可能需要创建特定的必须使用或放入式插件。

## 测试插件功能

偶尔，您可能希望测试某些插件功能，而无需实际创建插件来实现。许多开发者会将代码直接放在 wp-config.php 文件中来实现此目的。这是一种不良技术，不应使用，因为当配置文件被解析和加载时，WordPress 尚未完全实例化。

与其修改 wp-config.php，不如使用以下代码片段创建一个 test.php 文件，并将其放在 WordPress 根目录中：

![](img/faa0d738571cb7845db4182d73d9a51c_31_0.png)

```
<?php
// Load the WordPress Environment
// define( 'WP_DEBUG', true ); /* uncomment for debug mode */
require( './wp-load.php' );
// require_once( './wp-admin/admin.php' ); /* uncomment for is_admin() */
?>
<pre>
<?php
/* test stuff here */
var_dump( is_admin() );
?>
</pre>
```

代码片段 test.php

这是一种快速加载所有所需 WordPress 函数以测试插件功能的方法，而无需实际创建插件。如您所见，wp-load.php 包含在文件开头。如果您想测试管理端功能，也可以包含 wp-admin/admin.php。包含所需的 WordPress 核心文件后，您要测试任何原本应存在于插件中的代码。测试完成后，别忘了删除 test.php 文件。

## 摘要

在本章中，您了解了插件是什么，以及它们如何使用可用 API 与 WordPress 交互。讨论了使用插件的主要优势，以及为什么插件功能不应始终包含在主题中。介绍了在 WordPress 管理控制面板中安装和管理插件。

既然您了解了 WordPress 中插件的工作原理，是时候创建插件基础了！




## 2 插件基础

### 本章包含什么？

- 创建稳固的插件基础
- 确定目录和文件路径
- 使用激活和停用函数
- 了解可用的插件卸载方法
- 管理合理性实践和编码标准
- 了解正确的代码文档
- 使用插件开发检查清单

在 WordPress 中开发插件时，从稳固的插件基础开始至关重要。从良好的基础开始，可以在开发新插件时消除许多麻烦。本章讨论的技术将贯穿全书，作为应该怎么做的良好示例。

### 创建插件文件

WordPress 中的插件可以是单个 PHP 文件，也可以是文件夹内的一组文件。在 WordPress 中创建新插件时，需要考虑许多事项，例如插件名称和正确的文件夹用法。

### 为插件命名

为插件选择名称时，最好根据插件实际功能来考虑名称。例如，如果你创建一个专注于 SEO 的插件，就不应该将其命名为 Bob's Plugin。根据插件名称，你的受众将无法知道插件实际功能。你的插件名称应针对你的插件保持唯一，并且应描述插件的用途。

在 WordPress.org 的插件目录（http://wordpress.org/extend/plugins/）中搜索类似插件也是个好主意，以避免混淆。如果你决定将插件命名为 SEO Gold，而名为 SEO Silver 的插件已经存在，那么用户可能会困惑你的插件是新插件，还是旧插件的新版本。你不希望插件的第一印象就是让人困惑。第 17 章“营销你的插件”将更详细地介绍这一点。

### 使用文件夹

强烈建议将所有插件文件存储在 WordPress 插件目录内的文件夹中。从 WordPress.org 插件目录下载的所有插件都会自动组织在子文件夹中。这样可以让你的插件轻松包含多个文件以及你想要包含的任何其他项目，例如图片。你还可以包含子文件夹，以更好地组织插件文件。文件夹名称应与主插件文件名相同。文件夹名称中不应包含任何空格或下划线；如果需要，请改用连字符。子文件夹和文件的层级目录结构将在本章的“合理性实践”部分进一步讨论。

### 最佳实践

遵循一套通用的合理性实践是开发 WordPress 插件的最佳实践。本节描述的实践应严格遵循，适用于你开发的任何插件。这有助于消除 WordPress 中的许多常见错误。这些实践还可以使插件的组织更加整洁。

### 为所有内容添加前缀

构建自定义插件时，必须对所有内容加上唯一前缀。这意味着所有插件文件、函数名、变量名以及插件中包含的所有内容。为什么？很简单，插件中最常见的错误之一就是为函数和变量使用过于常见的名称。例如，如果你有一个名为 update_options() 的函数，而用户安装了另一个具有相同函数名的插件，网站就会崩溃，因为在 PHP 中不能有两个同名函数。

一个很好的经验法则是用插件首字母和你自己的首字母作为前缀。例如，如果你的名字是 Michael Myers，插件名为 Halloween Revenge，那么你会将函数前缀为 mm_hr_update_options()。世界上不太可能有其他插件使用相同的函数名；因此，与其他插件发生冲突的风险很小。

这也是变量名的一个好规则。创建变量时不要使用通用名称。例如，假设你的插件创建并使用名为 $post 的变量。这可能会导致意外结果，因为 $post 是 WordPress 中包含文章数据的全局变量。如果你的插件覆盖了 $post 中的数据，而 WordPress 中的其他部分期望文章数据仍然存在，你可能会遇到严重问题。相反，你可以使用前面描述的相同前缀方法，将变量命名为 $shr_my_hr_post。这是一个大多数其他插件都不会使用的唯一变量名。

本书将所有内容前缀为 boj_（作者首字母的组合）和 myplugin_（假设虚构插件名为 My Plugin），如下所示：boj_myplugin_function_name()。

### 文件组织

保持插件文件有序是制作专业插件的关键步骤。一般来说，插件文件夹中应只有两个文件：主插件 PHP 文件和 uninstall.php 文件。出于组织原因，将所有其他插件文件存储在子目录中。

还建议将插件拆分为几个较小的文件。这样做的主要原因之一是出于性能考虑。例如，你应该将所有管理界面函数放在单独的文件中。这样可以让你仅在用户查看 WordPress 管理端时才有条件地包含管理代码：

```php
<?php
if ( is_admin() ) {
	// we're in wp-admin
	require_once( dirname( __FILE__ ) . '/includes/admin.php' );
}
?>
```

前面的示例使用 is_admin() 条件语句来验证用户是否在 WordPress 管理仪表板中。如果是，你的插件应该包含并处理插件的 /includes/admin.php 文件。

### 文件夹结构

专业插件的另一个重要步骤是保持整洁的文件夹结构，即将所有相似文件放在一起。例如，如果你的插件需要 JavaScript 文件，请创建 /js 文件夹并将所有 JavaScript 文件存储在此目录中。如果你有自定义样式表文件，请创建 /css 文件夹来存储所有 CSS 文件。将所有图片存储在 /images 文件夹中。

现在看看插件的标准文件夹结构：

- /unique-plugin-name — (不包含空格或特殊字符)
  - unique-plugin-name.php — 主插件 PHP 文件
  - uninstall.php — 插件的卸载文件
  - /js — JavaScript 文件文件夹
  - /css — 样式表文件文件夹
  - /includes — 其他 PHP 包含文件文件夹
  - /images — 插件图片文件夹

如你所见，使用整洁的文件夹结构来保持文件有序，可以让你更轻松地随时间跟踪插件的流程。当其他插件开发者查看插件源代码时，也能更轻松地遵循你的逻辑。

### 插件标头要求

插件标头是插件在 WordPress 中正常运行的唯一要求。插件标头位于主插件 PHP 文件顶部的 PHP 注释块。这个注释块告诉 WordPress 这是一个有效的 WordPress 插件。

### 创建标头

以下是插件标头示例：

![](img/faa0d738571cb7845db4182d73d9a51c_35_0.png)

```php
<?php
/*
Plugin Name: My Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A brief description of my plugin
Version: 1.0
Author: Brad Williams
Author URI: http://example.com
License: GPLv2
*/
```

代码片段 header-example.php

如你所见，插件标头很简单。WordPress 识别插件所需的唯一行是插件名称，但最好像示例所示那样填写整个标头。

Plugin URI 是指向插件详情页面的直接链接。描述是插件的简短说明，将在 WordPress 的插件屏幕上显示。版本号是插件的当前版本。WordPress 使用此处设置的版本号来检查 WordPress.org 上的新插件更新。接下来的两行是作者和作者 URI。作者将列在插件屏幕上，并带有指向此处设置的作者 URI 的链接。最后一行是插件发布所依据的软件许可证。

图 2-1 显示了插件标头在 WordPress 中的呈现方式。

![](img/faa0d738571cb7845db4182d73d9a51c_35_1.png)

### 图 2-1

在此示例中，插件作者的姓名 Brad Williams 将直接链接到作者 URI。“访问插件网站”文本将链接到插件标头中定义的插件 URI。如你所见，这两个链接都可以帮助插件用户找到关于你和你的插件的更多信息。




## 插件许可证

在插件头部注释块下方，最好包含您插件的许可证。
这并不是插件正常运行的必要条件，但每当您向公众发布代码时，
最好随代码一起附上许可证。这能让用户清楚了解您的
插件是如何授权的以及他们如何使用您的代码。第 17 章“推广您的插件”将介绍
此主题。

WordPress 根据 GNU 通用公共许可证（GPL）软件许可证授权，因此
任何分发的 WordPress 插件都应与 GPL 兼容。以下是一个标准 GPL 许可证注释块的示例：

![](img/faa0d738571cb7845db4182d73d9a51c_36_0.png)

```
<?php
/*
 * Copyright YEAR PLUGIN_AUTHOR_NAME <email : PLUGIN AUTHOR EMAIL>

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the license, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA  02110-1301  USA
*/
?>
```

代码片段 license-example.php

只需在上述许可证代码中填写年份、插件作者姓名和电子邮件。现在将
许可证代码放在插件标题下方。通过包含此软件许可证，您的插件将
根据 GPL 授权。

## 确定路径

在插件中，您通常需要确定文件和文件夹路径。例如，您可能想要
显示插件文件夹中的一张图片。一般来说，在插件中硬编码目录路径不是个好主意。WordPress 可以配置为以百万种不同的
方式运行，因此假设您知道正确的目录路径是一个错误。本节将探讨
在 WordPress 插件中确定文件和文件夹路径的正确方法。

## 插件路径

在任何插件中，引用 WordPress 安装中的文件和文件夹都是一项常见任务。您
可以通过两种方式在代码中引用文件：使用本地服务器路径或使用标准 URL。
可以将本地服务器路径视为计算机上的目录路径。每当需要包含服务器上本地的内容时，通常会使用本地服务器路径。URL 通常用于链接到服务器外部的内容，但这并不意味着您不能使用 URL 路径链接到图片等内容。

WordPress 具有将 wp-content 目录移动到不同位置的功能。因此，您不应该在 WordPress 中硬编码目录路径，而应使用可用函数来确定正确路径。

### 本地路径

插件开发中一个常见的问题是：确定插件文件本地路径的正确方法是什么？要确定插件的本地路径，您需要使用 plugin_dir_path() 函数。plugin_dir_path() 函数从其文件名中提取相对于插件目录的物理位置。

```
<?php plugin_dir_path( $file ); ?>
```

现在看一个如何确定插件文件夹本地路径的示例：

```
<?php
echo plugin_dir_path( __FILE__ );
?>
```

您可以看到，将 __FILE__ PHP 常量传递给 plugin_dir_path() 函数。这会生成插件目录的完整本地服务器路径：

```
/public_html/wp-content/plugins/my-custom-plugin/
```

如果您需要获取插件目录中子目录内文件的本地路径怎么办？您也可以使用 plugin_dir_path() 函数，并结合要引用的子目录和文件：

```
<?php
echo plugin_dir_path( __FILE__ ) . 'js/scripts.js';
?>
```

此代码将生成以下结果：

```
/public_html/wp-content/plugins/my-custom-plugin/js/scripts.js
```

如您所见，此函数在开发稳健的 WordPress 插件中将发挥关键作用。使用正确的方法访问插件文件和目录可以确保与所有 WordPress 安装的最大兼容性，无论其定制程度如何。

### URL 路径

WordPress 还提供可帮助确定 URL 的函数。以下是这些函数的列表：

- `plugins_url()` — 完整的插件目录 URL（例如，http://example.com/wp-content/plugins）
- `includes_url()` — 完整的 includes 目录 URL（例如，http://example.com/wp-includes）
- `content_url()` — 完整的内容目录 URL（例如，http://example.com/wp-content）
- `admin_url()` — 完整的管理员 URL（例如，http://example.com/wp-admin/）
- `site_url()` — 当前站点的站点 URL（例如，http://example.com）
- `home_url()` — 当前站点的主页 URL（例如，http://example.com）

`site_url()` 和 `home_url()` 函数相似，在工作原理上容易造成混淆。`site_url()` 函数检索数据库中 wp_options 表中 siteurl 值所设置的值。这是指向 WordPress 核心文件的 URL。如果您的核心文件存在于 Web 服务器上的 /wordpress 子目录中，则该值将是 http://example.com/wordpress。

`home_url()` 函数检索 wp_options 表中 home 的值。这是您希望人们访问以查看您的 WordPress 网站的地址。如果您的 WordPress 核心文件存在于 /wordpress 中，但您希望网站 URL 为 http://example.com，则 home 值应为 http://example.com。

在 WordPress 中构建插件时，`plugins_url()` 函数将成为您最好的朋友之一。此函数可以帮助您轻松确定插件目录中任何文件的完整 URL。

```
<?php plugins_url( $path, $plugin ); ?>
```

### 参数：

- `$path` - (string) (可选) — 相对于插件 URL 的路径
- `$plugin` - (string) (可选) — 您希望相对于的插件文件（即，传入 `__FILE__`）

例如，假设您想引用一个图像文件作为插件中的图标。您可以使用以下示例轻松实现此目的：

```
<?php
echo '<img src="' . plugins_url( 'images/icon.png', __FILE__ ) . '">';
?>
```

您传递给函数的第一个参数值是要包含的图像文件的相对路径。第二个参数是您希望相对于的插件文件，在此示例中，您可以直接传入 PHP 常量 __FILE__。上述代码将生成以下 HTML img 标签：

```
<img src="http://example.com/wp-content/plugins/my-custom-plugin/images/icon.png">
```

使用 plugins_url() 函数确定插件 URL 的一些优势如下：

- 支持 mu-plugins 插件目录。
- 自动检测 SSL，因此如果在 WordPress 中启用了 SSL，返回的 URL 将包含 https。
- 使用 WP_PLUGIN_URL 常量，这意味着即使用户将插件移动到自定义位置，它也能检测到插件的位置。
- 使用 WPMU_PLUGIN_URL 常量支持多站点。

## 激活/停用函数

WordPress 提供了一些您在开发的所有插件中都可以使用的常用函数。本节介绍激活和停用函数。

### 插件激活函数

插件激活函数在（您猜对了）WordPress 中激活插件时触发。此函数称为 register_activation_hook()。使用此函数是为插件设置一些默认选项的好方法。它还可以验证 WordPress 版本是否与您的插件兼容。该函数接受两个参数，如下所示：

```
<?php register_activation_hook( $file, $function ); ?>
```

### 参数：

- $file - (string) (必需) — 主插件文件的路径
- $function - (string) (必需) — 插件激活时要执行的函数

现在看这个函数的实际示例：

```
<?php
register_activation_hook( __FILE__, 'boj_myplugin_install' );

function boj_myplugin_install() {
    //do cool activation stuff
}
?>
```

您传递给函数的第一个参数是使用 __FILE__ 常量的文件路径。这是一个 PHP 常量，始终包含调用它的文件的绝对路径。第二个参数是您希望在插件激活时调用的唯一函数。





现在你已经了解 `register_activation_hook()` 函数的工作原理，请看一个实际示例。以下示例展示了如何轻松验证 WordPress 版本是否与你的插件兼容。

```php
<?php
register_activation_hook( __FILE__, 'boj_install' );

function boj_install() {
    if ( version_compare( get_bloginfo( 'version' ), '3.1', '<' ) ) {
        deactivate_plugins( basename( __FILE__ ) ); // Deactivate our plugin
    }
}
?>
```

代码片段 version-requirement.php

你的安装函数 `boj_install()` 使用 `get_bloginfo()` 函数来获取用户运行的当前 WordPress 版本。接下来，你使用 PHP 函数 `version_compare()` 来验证已安装的 WordPress 版本至少为 3.1。如果 WordPress 版本低于 3.1，请使用 `deactivate_plugins()` 函数停用你的插件。

## 在激活时创建默认设置

另一种常见的插件激活技巧是在插件激活时设置一些默认设置。假设你的插件有一整页的选项可用。这些选项中可能有一些需要定义，你的插件才能正常工作。与其强制用户访问你的设置页面并设置这些选项，不如在插件激活时自动设置默认选项。

```php
<?php
register_activation_hook( __FILE__, 'boj_install' );

function boj_install() {
    $boj_myplugin_options = array(
        'view' => 'grid',
        'food' => 'bacon',
        'mode' => 'zombie'
    );
    update_option( 'boj_myplugin_options', $boj_myplugin_options );
}
?>
```

前面的代码示例创建一个默认选项数组，并在插件激活时将其存储在 WordPress 中。第 7 章“插件设置”将更详细地介绍在 WordPress 中创建和保存选项。

## 插件停用函数

正如存在激活函数一样，也存在停用函数。这个函数称为 `register_deactivation_hook()` 函数。当你的插件在 WordPress 插件页面被停用时，会触发此函数。此函数接受与前一个激活函数相同的两个参数。

```php
<?php register_deactivation_hook( $file, $function ); ?>
```

参数：
- $file - (string) (必需) — 主插件文件的路径
- $function - (string) (必需) — 插件激活时要执行的函数

现在来看停用函数的实际示例：

```php
<?php
register_deactivation_hook( __FILE__, 'boj_myplugin_uninstall' );

function boj_myplugin_uninstall() {
    //do something
}
?>
```

前面的示例将在 WordPress 中停用你的插件时执行你的 boj_myplugin_uninstall() 函数。

## 停用不等于卸载

在处理停用函数时，不应在插件停用时包含卸载功能。想象一下，如果你意外停用了一个插件，并在重新激活时发现该插件的所有设置都被删除了。另外，请记住，WordPress 自动更新功能在安装新版本 WordPress 之前会停用所有插件。

## 卸载方法

为你的插件添加卸载功能，是移除插件添加到 WordPress 中的任何数据的简便方法。这应该是你开发的任何插件的必需步骤。这不需要太多工作，但可以让你的插件用户放心，他们可以随时完全移除你的插件。

## 为什么需要卸载

将你的插件视为安装在计算机上的软件。你期望该软件有一种简便的方法从计算机中卸载它。你也期望卸载程序能移除计算机中该软件的任何痕迹。WordPress 中的插件也不例外；它本质上是安装在 WordPress 中的软件。如果用户想要卸载你的插件，你应该提供必要的卸载功能，以从他们的 WordPress 站点中移除插件的所有痕迹。

一个好的经验法则是体谅你的插件用户的数据。例如，如果你的插件将事件创建为自定义文章类型，那么用户可能不希望在卸载你的插件时删除所有事件。在这种情况下，你可能想询问用户是否要删除所有插件数据。

WordPress 提供了两种不同的插件卸载方法：uninstall.php 文件和卸载钩子。

## Uninstall.php

第一种方法是 uninstall.php 文件。这通常是首选方法，因为它将所有卸载代码保存在单独的文件中。要使用此方法，请创建一个 uninstall.php 文件并将其放在插件的根目录中。如果此文件存在，WordPress 将在从 WordPress 插件页面删除插件时执行其内容。现在来看一个使用 uninstall.php 文件的示例：

```php
<?php
// If uninstall not called from WordPress exit
if( !defined( 'WP_UNINSTALL_PLUGIN' ) )
	exit ();

// Delete option from options table
delete_option( 'boj_myplugin_options' );

//remove any additional options and custom tables
?>
```

你要做的第一件事是验证 WordPress 是否实际在调用 uninstall.php 文件。方法是验证 WP_UNINSTALL_PLUGIN 常量是否已定义。如果未定义，请立即退出脚本。这是一项安全措施，用于确保此文件仅在插件卸载过程中执行。

验证这是有效的卸载调用后，你可以从数据库中删除插件选项。插件卸载脚本的目标是从 WordPress 数据库中移除插件的任何痕迹。这包括删除所有选项并删除可能已创建的任何自定义表。你不需要担心在此函数中删除实际的插件文件或目录。WordPress 会在你的卸载脚本运行后为你完成此操作。

## 卸载钩子

第二种可用的卸载方法是卸载钩子。如果你在 WordPress 中删除插件且不存在 uninstall.php，WordPress 将执行卸载钩子（如果存在）。

```php
<?php register_uninstall_hook( $file, $function ); ?>
```

参数：
- $file - (string) (必需) — 主插件文件的路径
- $function - (string) (必需) — 插件卸载时要执行的函数

现在来看卸载函数的实际示例：

```php
<?php
register_activation_hook( __FILE__, 'boj_myplugin_activate' );

function boj_myplugin_activate() {
    //register the uninstall function
    register_uninstall_hook( __FILE__, 'boj_myplugin_uninstaller' );
}

function boj_myplugin_uninstaller() {
    //delete any options, tables, etc the plugin created
    delete_option( 'boj_myplugin_options' );
}
?>
```

如你所见，register_uninstall_hook() 应在激活时调用，而不是在每次插件加载时调用。要做到这一点，你将在使用 register_activation_hook() 激活插件时包含卸载钩子。接下来调用卸载函数。再次将 __FILE__ 常量作为第一个参数传递。第二个参数是你要执行的卸载函数。在你的 boj_myplugin_uninstaller() 函数内部，是所有卸载程序执行的地方。请记住，如果 uninstall.php 文件存在于插件根文件夹中，卸载钩子实际上不会执行。

> 请务必注意，不能将类方法用作卸载钩子的回调。原因是卸载钩子会将对 $this 的引用存储在数据库中，而该引用特定于该页面加载。

如前所述，使用卸载钩子存在许多陷阱。使用前面描述的 uninstall.php 方法来移除 WordPress 中删除插件时的插件设置和选项，是一个更清洁、更简单的过程。

## 编码标准

WordPress 为所有核心代码维护了一套编码标准。这有助于保持 WordPress 整体代码风格的一致性和整洁性，使其易于阅读。编写 WordPress 插件时，建议遵循这些编码标准。这有助于保持插件中核心代码的一致性。

你可以在 http://codex.wordpress.org/WordPress_Coding_Standards 查看官方 WordPress 编码标准。





## 记录你的代码

最明显却常被忽略的步骤之一就是代码注释。为你的插件源代码添加注释，是记录插件具体工作原理的快速简便方法。为代码添加注释有很多好处。代码注释的主要好处是用通俗易懂的语言解释你的代码实际做了什么。

想象一下，在没有任何注释的情况下编写一个极其复杂的插件。如果你几个月不查看代码，然后再次打开它，你可能很难理解你的代码实际做了什么。现在想象其他开发者正在审阅你的代码；如果没有注释，他们可能需要花费更长的时间来跟随你的代码逻辑并理解你的插件如何工作。注释对所有参与者都有好处，所以为了大家的理智，请务必为你的代码添加注释！

WordPress 核心中几乎所有函数都包含 PHPDoc 形式的内联文档。PHPDoc 是一种在 PHP 注释形式中描述函数用法的标准化方法。以下是一个 PHPDoc 格式的函数注释基本示例：

```php
<?php
/**
 * Short description
 *
 * Longer more detailed description
 *
 * @param  type   $varname1  Description
 * @param  type   $varname2  Description
 * @return type   Description
 */
function boj_super_function( $varname1, $varname2 ) {
    //do function stuff
}
?>
```

如你所见，前面的 PHPDoc 注释有助于描述注释块下方的函数。如果我是一个审阅你插件代码的开发者，我可以在不阅读函数代码的情况下，快速确定你的函数如何工作、它接受哪些参数，以及可以期望返回什么。这些注释也被 PHPDocumentor 和 PHXref 等更直观的工具使用。

## 命名变量、函数和文件

变量和函数名应始终使用小写编写。单词之间也应使用下划线分隔。以下是一个展示正确命名函数和变量的示例：

```php
<?php
function boj_myplugin_function_name ( $boj_myplugin_variable ) {
    //do something
}
?>
```

文件名也应仅使用小写字母；但是，文件名应使用连字符分隔单词，而不是下划线。例如，你可以将插件命名为：boj-plugin-name.php。

## 单引号和双引号

PHP 允许你使用单引号或双引号定义字符串。在 WordPress 中，建议尽可能使用单引号。使用单引号的好处之一是，你很少需要在字符串中转义 HTML 引号。以下是一个展示如何使用单引号方法输出链接的示例：

```php
<?php
echo '<a href="http://example.com/">Visit Example.com</a>';
?>
```

在 PHP 中拼接字符串时，你也可以使用双引号方法。例如，下面是插入网站 URL 变量的一种简单方法：

```php
<?php
$boj_myplugin_website = 'http://example.com/';
echo "<a href=\"$boj_myplugin_website\">Visit Example.com</a>";
?>
```

将 $boj_myplugin_website 变量设置为你想在 HTML 链接中包含的 URL。然后拼接字符串，在 echo 语句中包含网站 URL。

## 缩进

缩进应始终反映代码的逻辑结构。这意味着在缩进代码时应使用真正的制表符，而不是空格。以下是一个缩进不良的 if 语句示例：

```
if ( condition ) {
echo 'Yes';
} elseif ( condition2 ) {
echo 'No';
}
```

前面的代码逻辑难以跟随，因为没有缩进反映 if 语句的逻辑结构。现在看看使用正确缩进的相同代码示例：

```php
<?php
if ( condition ) {
    echo 'Yes';
} elseif ( condition2 ) {
    echo 'No';
}
?>
```

注意，使用正确的缩进使得阅读前面 if 语句的逻辑变得容易得多。你可以轻松浏览这段代码并理解语句的结果。这就是为什么在编写任何代码时，正确的缩进都是必须的。

## 大括号样式

多行代码块应始终使用大括号。大括号应与你正在检查的条件语句位于同一行。以下是一个使用正确大括号技术的示例：

```php
<?php
if ( condition ) {
    action1();
    action2();
} elseif ( condition2 || condition3 ) {
    action3();
    action4();
} else {
    defaultaction();
}
?>
```

如果你有一个极长的代码块，在结束大括号处添加一个简短注释是个好主意，以便一眼看出该结束大括号实际上结束了什么：

```php
<?php
if ( condition ) {
    action1();
    action2();
} elseif ( condition2 || condition3 ) {
    action3();
    action4();
} else {
    defaultaction();
} // end of condition check
?>
```

## 空格使用

逗号后和逻辑及赋值运算符两侧应始终使用空格。现在看看几个使用正确间距方法的不同示例：

```php
<?php
if ( $foo == 34 ) {
    // do something
}

foreach ( $foo as $bar ) {
    // do something
}

$foo = array( 34, 16, 8 );

function super_function( $param1 = 'foo', $param2 = 'bar' ) {
    // do something
}
?>
```

注意每条语句的间距技巧。这使得阅读和跟随你的代码逻辑变得容易得多，因为代码示例始终整洁且一致。

## 简写 PHP

你不应该在代码中使用简写 PHP 标签（ `<? ?>`）。这样做的原因是，简写 PHP 标签必须在服务器上启用后才能工作。许多托管配置默认禁用此功能，这意味着你的插件在 WordPress 中激活时会立即崩溃。相反，你应该使用标准标签包裹你的 PHP 代码：`<?php ?>`

## SQL 语句

在 WordPress 中进行数据库调用时，你可能需要编写自定义 SQL 语句来从数据库查询所需数据。如果语句的复杂性需要，SQL 语句可以拆分为多行。尽管 SQL 不区分大小写，但将语句中的 SQL 命令大写是良好的做法。

```
SELECT username FROM table1 WHERE status = 'active'
```

第 6 章“插件安全”讨论了在 WordPress 中使用 SQL 语句的正确方法。

## 插件开发检查清单

在 WordPress 中开发新插件时，你需要记住许多事情来创建适当的插件基础。以下是一个帮助该过程的检查清单。遵循此检查清单，你可以确信自己为新插件建立了适当的插件基础：

- 确定一个独特且描述性的插件名称。
  - 名称是否描述了你的插件的功能？
  - 你是否已验证插件不存在于插件目录中？
- 设置一个独特的插件前缀。
  - 前缀是否足够独特以避免冲突？
- 创建你的插件文件夹结构。
  - 你的插件是否需要 PHP 目录？
  - 你的插件是否需要 JavaScript 目录？
  - 你的插件是否需要 CSS 目录？
  - 你的插件是否需要 images 目录？
- 创建你的默认插件文件。
  - 创建与插件文件夹同名的主文件。
  - 为你的卸载程序创建 uninstall.php 文件。
- 创建你的插件头部代码。
  - 设置你希望显示的插件名称。
  - 添加关于你的插件用途的详细描述。
  - 为你的插件设置适当的版本。
  - 验证 Plugin URI 和 Author URI 值均已设置。
- 为你的插件包含许可证。
  - 将许可证代码直接放在插件头部下方。
- 创建你的插件激活函数。
  - 你的插件是否需要特定版本的 WordPress 或更高版本才能运行？
  - 你的插件在激活时是否需要设置默认选项？
- 创建你的插件停用函数。
  - 你的插件在停用时是否需要发生某些事情？
- 创建你的插件卸载脚本。
  - 创建一个 uninstall.php 文件
  - 在文件中包含卸载脚本
- 文件引用。
  - 使用适当的目录常量和函数来确定 WordPress 和你的插件中的路径。

## 摘要

本章讨论了在开发 WordPress 插件时创建适当基础的方法。遵循这些技术对于创建在所有类型的 WordPress 设置中都能工作的插件至关重要。保持代码得到适当的文档记录也是详细说明你的代码如何工作以及原因的重要步骤。这可以在将来重新查看代码进行更新时节省时间。它还可以帮助其他开发者理解你的代码逻辑。





## Hooks

### 本章包含什么？

- 为动作钩子创建操作
- 为过滤器钩子创建过滤器
- 在 PHP 类中使用钩子
- 向插件添加自定义钩子
- 在 WordPress 中查找钩子

钩子是 WordPress 的骨干。它们使插件开发者能够“钩入” WordPress 工作流程，以改变其工作方式，而无需直接修改核心代码。这使用户能够轻松升级到较新版本的 WordPress，而不会丢失修改。

如果开发者修改了核心代码，下次 WordPress 更新时这些编辑就会丢失。更新会覆盖所有这些更改。使用钩子使您能够在核心之外的单独文件夹中开发插件，使插件代码免受更新影响。

如果没有钩子，插件将无法修改 WordPress 的工作方式。您在本章中了解的钩子系统贯穿全书，是您在创建的几乎每个插件中都会使用的内容。学习如何使用钩子后，您将确切地明白为什么 WordPress 是一个如此强大的平台，并为其数百万用户构建了数千个插件。

WordPress 有两种主要类型的钩子：动作钩子和过滤器钩子。前者使您能够在某个点执行函数，后者使您能够操作通过钩子传递的输出。

> 钩子不仅仅用于插件。WordPress 内部也使用钩子。如果您浏览核心源代码，可以看到许多 WordPress 使用其自身系统钩入自身的示例。

### 动作

动作钩子使您能够在 WordPress 加载过程中的特定点或发生事件时触发函数。例如，您可能希望在 WordPress 首次加载页面或保存博客文章时执行函数。

您需要了解 `do_action()` 函数。在钩入 WordPress 时，您的插件不会直接调用此函数；但是，您的插件几乎总是会间接使用它。

```php
<?php
do_action( $tag, $arg = '' );
?>
```

- $tag — 动作钩子的名称。
- $arg — 传递给已注册操作的值。它看起来像一个单一参数，但情况并非总是如此。动作钩子可以选择传递任意数量的参数或根本不传递参数。您需要查看 WordPress 源代码中特定钩子的信息，因为参数数量因钩子而异。

以下是带有多个参数的动作钩子示例。

```php
<?php
do_action( $tag, $arg_1, $arg_2, $arg_3 );
?>
```

现在看看名为 `wp_head` 的 WordPress 动作钩子及其在 WordPress 中的出现方式。此钩子在网站前端的 `<head>` 区域内触发。WordPress 和插件通常使用此钩子添加元信息、样式表和脚本。

```php
<?php
do_action( 'wp_head' );
?>
```

当此代码在 WordPress 中触发时，它会查找为 `wp_head` 动作钩子注册的任何操作。然后按指定顺序执行它们。如您所见，它的名称为 `wp_head`，但不传递额外参数。动作钩子通常是这种情况。

以下是带有两个额外参数的动作钩子示例。

```php
<?php
do_action('save_post', $post_ID, $post);
?>
```

在此，您可以看到钩子名称为 save_post，它传递的参数为 $post_ID 和 $post。

### 什么是动作？

从技术上讲，动作是一个 PHP 函数。要使函数被视为动作，它需要为动作钩子注册。在上一节中，您可以看到动作钩子是什么，但要使动作钩子发挥任何作用，它们需要为其注册一个动作。

这就是插件的作用所在。您开发自定义函数（动作），在触发动作钩子时执行特定任务。为此，您将使用 add_action() 函数。

```php
<?php
add_action( $tag, $function, $priority, $accepted_args );
?>
```

- $tag — 您的函数在其上执行的动作钩子的名称。
- $function — WordPress 调用的您的函数的名称。
- $priority — 表示动作触发顺序的整数。未给出值时，默认为 10。数字越低，函数被调用得越早。数字越高，调用得越晚。
- $accepted_args — 动作钩子将传递给您的函数的参数数量。默认情况下，它仅传递一个参数。

动作钩子不限于单个动作。您的插件可以向动作钩子添加多个函数。其他插件，甚至 WordPress 核心，也经常向同一钩子添加函数。

现在是时候让您使用动作钩子了。一个常见的动作钩子是 wp_footer。它由用户的 WordPress 主题在网站前端触发。通常，它在 HTML 的 </body> 标记之前触发。在此示例中，您将为 wp_footer 钩子注册一个动作，以在页脚中添加自定义消息。

![](img/faa0d738571cb7845db4182d73d9a51c_52_0.png)

```php
<?php
add_action( 'wp_footer', 'boj_example_footer_message', 100 );
function boj_example_footer_message() {
    echo 'This site is built using <a href="http://wordpress.org" title="WordPress publishing platform">WordPress</a>.';
}
?>
```

仔细看看您如何从前面的代码中使用 `add_action()`。

```php
<?php
add_action( 'wp_footer', 'boj_example_footer_message', 100 );
?>
```

第一个参数是钩子的名称（`wp_footer`）。第二个参数是指向您自定义函数的回调（`boj_example_footer_message`）。第三个参数是优先级（100）。由于其优先级为 100，您的函数可能会比其他挂钩到 `wp_footer` 的函数执行得晚得多。如果将此数字更改为 1，它将被更早调用。

> 应当注意的是，出于各种原因，钩子在 WordPress 流程中可能会触发多次。添加到这些钩子的任何操作都将在每次钩子触发时执行。

### 动作钩子函数

您现在已经了解了两个最基本的动作钩子函数的工作原理：`do_action()` 和 `add_action()`。WordPress 还有其他用于处理动作钩子的函数，可在您的插件中派上用场。

### do_action_ref_array

`do_action_ref_array()` 函数的工作方式与 `do_action()` 相同，区别在于参数的传递方式。它不是将多个可选值作为额外参数传递，而是传递一个参数数组。参数数组也是必需参数。该函数的目的是将对象按引用传递给添加到特定钩子的操作。这意味着操作可以更改对象本身，而无需返回它。

```php
<?php
do_action_ref_array( $tag, $args );
?>
```

- $tag — 动作钩子的名称。
- $args — 传递给为钩子注册的操作的参数数组。通常，这将是操作可以更改的对象。

现在看看 WordPress 调用 `do_action_ref_array()` 的特定示例。以下代码显示了 `pre_get_posts` 动作钩子。WordPress 在从数据库加载文章之前执行此钩子，使插件能够更改文章查询方式。

```php
<?php
do_action_ref_array( 'pre_get_posts', array( &$this ) );
?>
```

您可以看到 pre_get_posts 是钩子名称，即第一个参数。在此情况下，第二个参数是用于从数据库提取文章的查询参数数组。此钩子使您能够基于该参数数组执行代码。

假设您希望在博客主页上随机排序文章，而不是按文章日期默认排序。您将在此钩子上注册一个操作并更改顺序。

```php
<?php
add_action( 'pre_get_posts', 'boj_randomly_order_blog_posts' );
function boj_randomly_order_blog_posts( $query ) {
    if ( $query->is_home && empty( $query->query_vars['suppress_filters'] ) )
        $query->set( 'orderby', 'rand' );
}
?>
```

代码片段 boj-random-blog-posts.php

### remove_action

remove_action() 使您能够移除先前添加到钩子的操作。通常，您会移除 WordPress 默认添加的操作。要移除操作，该操作必须已使用 add_action() 函数添加。如果您的代码在操作注册之前运行，则该操作不会从钩子中移除。

当操作成功移除时，该函数返回 true；当无法移除操作时，返回 false。

```php
<?php
remove_action( $tag, $function_to_remove, $priority, $accepted_args );
?>
```

- $tag — 您要移除的操作所挂钩的动作钩子的名称。
- $function_to_remove — 已添加到钩子的函数的名称。
- $priority — add_action() 函数中给出的优先级。默认值为 10。
- $accepted_args — 操作接受的参数数量。默认值为 1。

要成功从钩子中移除操作，$tag、$function_to_remove 和 $priority 参数必须与 do_action() 中使用的参数完全匹配。否则，操作不会被移除，remove_action() 将返回 false。

让我们看看 WordPress 的一个默认操作 rel_canonical。此操作在网站前端的开头 <head> 和闭合 </head> 元素之间添加规范链接。





```
<?php
add_action( 'wp_head', 'rel_canonical' );
?>
```

要移除此操作，必须在插件中使用 `remove_action()` 函数。需要定义 $tag 和 $function_to_remove 参数。在此情况下，不需要添加 $priority 参数，因为之前定义的操作中未明确指定优先级。

```
<?php
remove_action( 'wp_head', 'rel_canonical' );
?>
```

可以在插件中移除由 WordPress、插件或主题添加的任何操作。通常，你会在 WordPress 中移除操作。其许多默认操作定义在 wp-includes/default-filters.php 文件中。浏览此文件可以让你大致了解 WordPress 如何使用动作钩子。

## remove_all_actions（移除所有操作）

在某些插件中，你可能需要移除给定标签的所有操作，或移除给定标签和优先级的所有操作。`remove_all_actions()` 函数允许你用一行代码完成此操作，而无需多次使用 `remove_action()` 函数。

```
<?php
remove_all_actions( $tag, $priority );
?>
```

- $tag — 要移除其所有操作的动作钩子名称。
- $priority — 要移除的操作的优先级。此参数为可选参数，默认值为 false。如果设置此参数，则仅移除具有此特定优先级的操作。

在下一个示例中，你将移除 wp_head 动作钩子上的所有操作，不论其优先级如何。

```
<?php
remove_all_actions( 'wp_head' );
?>
```

如果只想移除具有特定优先级的操作，则为 $priority 的第二个参数赋值。要移除 wp_head 钩子上优先级为 1 的所有操作，请使用以下代码。

```
<?php
remove_all_actions( 'wp_head', 1 );
?>
```

> 使用此函数时应当小心。其他插件和主题可能会添加你未知的操作。使用此函数可能会中断插件用户期望正常工作的功能。通常，最好让代码尽可能具体。在大多数情况下，你应改用 `remove_action()` 函数。

## has_action（检查操作）

有时，在执行代码前，你可能需要检查钩子是否有任何操作，或特定操作是否已添加到钩子中。`has_action()` 函数是一个条件函数，使你能够检查这两种情况。

```
<?php
has_action( $tag, $function_to_check );
?>
```

- $tag — 要检查其是否有已注册操作的动作钩子名称。
- $function_to_check — 要检查是否已添加到钩子的函数名称。此参数为可选参数，默认值为 false。

`has_action()` 的返回值在布尔值和整数之间变化。如果未设置 `$function_to_check`，则当钩子中已添加操作时函数返回 true，否则返回 false。如果设置了 `$function_to_check` 且该函数已添加到钩子，则返回该操作的优先级（整数）。否则，将返回 `false`。

在下一个示例中，你将根据 `wp_footer` 动作钩子是否有已注册的操作来显示一条消息。

```
<?php
if ( has_action( 'wp_footer' ) )
echo '<p>An action has been registered for the footer.</p>';
else
echo '<p>An action hasn\'t been registered for the footer.</p>';
?>
```

现在来看看 WordPress 核心添加到 `wp_footer` 的一个操作。`wp_print_footer_scripts()` 默认已注册到此钩子。

```
<?php
add_action( 'wp_footer', 'wp_print_footer_scripts' );
?>
```

如果要在该特定操作已注册到钩子时显示消息，请使用以下代码。

```
<?php
if ( has_action( 'wp_footer', 'wp_print_footer_scripts' ) )
echo '<p>The wp_print_footer_scripts is registered for wp_footer.</p>';
?>
```

## did_action（已执行操作）

`did_action()` 函数使你的插件能够检查动作钩子是否已执行，或统计其执行次数。这也意味着某些动作钩子在单次页面加载期间会被多次触发。

```
<?php
did_action( $tag );
?>
```

- $tag — 要检查的动作钩子名称。

该函数返回钩子被触发的次数，如果未触发则返回 false。该函数最常见的用例是检查动作钩子是否已触发，并根据 did_action() 的返回值执行代码。

在下一个示例中，如果 plugins_loaded 动作钩子已触发，你将定义一个 PHP 常量。

```
<?php
if ( did_action( 'plugins_loaded' ) ) {
    define( 'BOJ_MYPLUGIN_READY', true );
}
?>
```

## register_activation_hook 和 register_deactivation_hook

WordPress 有两个函数用于为单个插件的激活和停用注册动作钩子。虽然从技术上讲，这些是用于创建自定义钩子的函数，但这两个函数在第 2 章“插件基础”中有详细介绍。

## 常用动作钩子

WordPress 有许多动作钩子，但其中一些比其他钩子使用得更频繁。了解这些钩子可以帮助你为插件打下基础。

## plugins_loaded

对于插件开发者来说，plugins_loaded 动作钩子可能是最重要的钩子。它在大多数 WordPress 文件加载后、但在可插拔函数和 WordPress 开始执行任何内容之前触发。在大多数插件中，在该钩子触发前不应运行其他代码。当 WordPress 加载完用户激活的所有插件时，将执行 plugins_loaded。这也是插件开发者在加载过程中可以使用的最早钩子。

WordPress 插件应在该钩子上执行其设置操作。其他操作也应在此钩子使用的回调函数中添加。

在以下示例中，你将使用在上一节中创建的 boj_example_footer_message 操作。不要单独调用它，而是将其添加到挂载到 plugins_loaded 的设置操作中。

```
<?php
add_action( 'plugins_loaded', 'boj_footer_message_plugin_setup' );
function boj_footer_message_plugin_setup() {
    /* Add the footer message action. */
    add_action( 'wp_footer', 'boj_example_footer_message', 100 );
}
function boj_example_footer_message() {
    echo "This site is built using <a href=\"http://wordpress.org\" title=\"WordPress publishing platform\">WordPress</a> ";
}
?>
```

> 创建一个设置函数并将其挂载到 plugins_loaded 是良好做法。这样做可以确保你不会因特定 WordPress 函数未加载而意外触发任何错误。

## init

init 钩子在大部分 WordPress 设置完成后触发。WordPress 还会向此钩子添加大量内部功能，例如注册文章类型和分类法，以及初始化默认小工具。

由于此时 WordPress 中的几乎所有内容都已就绪，你的插件可能会在所有 WordPress 信息可用时使用此钩子来执行所需的任何操作。

在以下示例中，你将为用户添加为页面撰写摘要的功能。你会在 init 上执行此操作，因为此时使用 add_post_type_support() 函数创建了“页面”文章类型（参见第 11 章“扩展文章”）。

```
<?php
add_action( 'init', 'boj_add_excerpts_to_pages' );
function boj_add_excerpts_to_pages() {
    add_post_type_support( 'page', array( 'excerpt' ) );
}
?>
```

## admin_menu

admin_menu 钩子仅在加载管理页面时调用。每当插件直接在后台工作时，你都会使用此钩子来执行代码。

下一个示例将一个标记为“BOJ Settings”的子菜单项添加到 WordPress 后台的“设置”菜单中（有关详细信息，参见第 7 章“插件设置”）。

```
<?php
add_action( 'admin_menu', 'boj_admin_settings_page' );

function boj_admin_settings_page() {
    add_options_page(
        'BOJ Settings',
        'BOJ Settings',
        'manage_options',
        'boj_admin_settings',
        'boj_admin_settings_page'
    );
}
?>
```

## template_redirect

template_redirect 动作钩子很重要，因为这是 WordPress 知道用户正在查看哪个页面的时间点。它在为特定页面视图选择主题模板之前执行。它仅在站点前端触发，不在后台触发。当你需要仅为特定页面视图加载代码时，这是一个很好的钩子。

在下一个示例中，你将仅为单篇文章视图加载一个样式表文件。

```
<?php
add_action( 'template_redirect', 'boj_singular_post_css' );

function boj_singular_post_css() {
    if ( is_singular( 'post' ) ) {
        wp_enqueue_style(
            'boj-singular-post',
            'boj-example.css',
            false,
            0.1,
            'screen'
        );
    }
}
?>





## wp_head

在网站前端，WordPress 主题会调用 `wp_head()` 函数，该函数会触发 `wp_head` 钩子。插件使用此钩子在开头 `<head>` 标签和其闭合 `</head>` 标签之间添加 HTML。

在以下示例中，您将使用网站描述在网站首页添加一个元描述。

```php
<?php
add_action( 'wp_head', 'boj_front_page_meta_description' );
function boj_front_page_meta_description() {
    /* Get the site description. */
    $description = esc_attr( get_bloginfo( 'description' ) );
    /* If a description is set, display the meta element. */
    if ( !empty( $description ) )
        echo "<meta name=\"description\" content=\"" . $description . " />";
}
?>
```

> 许多插件错误地使用 `wp_head` 动作钩子将 JavaScript 添加到标题中，而实际上应该使用 `wp_enqueue_script()` 函数（参见第 12 章，“JavaScript 和 AJAX”）。只有当 JavaScript 不位于单独的 JavaScript 文件中时，才应该将其添加到此钩子。

## 筛选器钩子

筛选器钩子与动作钩子有很大不同。它们使您能够操作代码的输出。与动作钩子使您能够插入代码不同，筛选器钩子使您能够覆盖 WordPress 通过钩子传递的代码。您的函数将“筛选”输出。

要理解筛选器钩子的概念，您首先必须了解 WordPress `apply_filters()` 函数的工作原理。

```php
<?php
apply_filters( $tag, $value );
?>
```

- $tag — 筛选器钩子的名称。
- $value — 传递给添加到钩子的任何筛选器的参数。该函数还可以接受任意数量的额外 $value 参数以传递给筛选器。

需要注意的是，在编写筛选器时，$value 必须返回给 WordPress。

以下是 WordPress 核心代码中的一个筛选器钩子示例。

```php
<?php
apply_filters( 'template_include', $template );
?>
```

在此示例中，template_include 是筛选器钩子的名称。$template 是一个文件名，可以通过为筛选器钩子注册的筛选器进行更改。

### 什么是筛选器？

筛选器是为筛选器钩子注册的函数。该函数本身至少接受一个参数，并在执行其代码后返回该参数。如果没有筛选器，筛选器钩子不会执行任何操作。它们存在是为了让插件开发者可以更改不同的变量。这可以是从简单的文本字符串到多维数组的任何内容。

当筛选器钩子由 apply_filters() 函数调用时，为钩子注册的任何筛选器都会被执行。要添加筛选器，请使用 add_filter() 函数。

```php
<?php
add_filter( $tag, $function, $priority, $accepted_args );
?>
```

- $tag — 您想要为其注册筛选器的钩子的名称。
- $function — 您创建用于操作输出的筛选器的函数名称。
- $priority — 一个整数，表示应用筛选器的顺序。如果未添加值，则默认为 10。
- $accepted_args — 您的筛选器函数可以接受的参数数量。默认情况下为 1。您的函数必须至少接受一个参数，该参数将被返回。

您可以向同一筛选器钩子添加多个筛选器。其他插件和 WordPress 也可以向钩子添加筛选器。筛选器钩子不限于单个筛选器。需要注意的是，每个筛选器必须始终返回一个值以供其他筛选器使用。如果您的函数不返回值，则有可能破坏 WordPress 和其他插件的功能。

现在来看看 WordPress 中的 wp_title 筛选器钩子，它是负责页面 <title> 元素的筛选器钩子。

```php
<?php
apply_filters( 'wp_title', $title, $sep, $seplocation );
?>
```

- wp_title — 钩子的名称。
- $title — 一个字符串，即您想要筛选并返回给 WordPress 的值。
- $sep — 一个字符串，告诉您 <title> 元素中元素之间的分隔符应该是什么。
- $seplocation — 分隔符的位置。在下一个示例中，您不使用它。

您现在将编写一个函数，通过将网站名称追加到页面标题末尾来筛选 `{$title}` 的输出。

```php
<?php
add_filter( 'wp_title', 'boj_add_site_name_to_title', 10, 2 );

function boj_add_site_name_to_title( $title, $sep ) {
    /* Get the site name. */
    $name = get_bloginfo( 'name' );

    /* Append the name to the $title variable. */
    $title = $sep . ' ' . $name;

    /* Return the title. */
    return $title;
}
?>
```

查看告诉 WordPress 向 wp_title 添加筛选器的那一行。

```php
<?php
add_filter( 'wp_title', 'boj_add_site_name_to_title', 10, 2 );
?>
```

它表示您想要向 wp_title 筛选器钩子添加名为 boj_add_site_name_to_title 的筛选器。您设置优先级为 10，并告诉您的筛选器接受两个参数。

boj_add_site_name_to_title() 函数操作 $title 参数并将其返回给 WordPress。$sep 参数可以在函数中使用，但不会被返回。

### 筛选器钩子函数

除了本章前面几节介绍的 apply_filters() 和 add_filter() 函数之外，WordPress 还有几个其他用于处理筛选器钩子的函数。

#### apply_filters_ref_array

apply_filters_ref_array() 函数的工作方式与 apply_filters() 几乎相同。一个主要区别在于传递的参数。它不接受多个值，而是接受一个参数数组。两个参数都是必需的。还需要注意的是，$args 参数应按引用传递而不是按值传递。

```php
<?php
apply_filters_ref_array( $tag, $args );
?>
```

- $tag — 筛选器钩子的名称。
- $args — 要传递给为钩子注册的筛选器的参数数组。

假设您有一个复杂的数据库查询需要执行，以加载常规 WordPress 函数无法实现的网站首页的文章。WordPress 有一个名为 posts_results 的筛选器钩子，可让您更改此行为。以下是它在 WordPress 核心代码中的样子。

```php
<?php
$this->posts = apply_filters_ref_array(
    'posts_results', array( &$this->posts, &$this )
);
?>
```

此筛选器钩子将一组文章对象数组传递给为其注册的任何筛选器。使用以下示例，您可以完全覆盖此文章对象数组，并将其替换为自定义集。默认情况下，WordPress 查询 post 文章类型的文章。您可以更改此行为，以在网站首页上列出 page 文章类型的文章。

代码示例使用了 wpdb 类，该类将在第 6 章“插件安全”中详细介绍。

![](img/faa0d738571cb7845db4182d73d9a51c_63_0.png)

```php
<?php
add_filter( 'posts_results', 'boj_custom_home_page_posts' );

function boj_custom_home_page_posts( $results ) {
    global $wpdb, $wp_query;

    /* Check if viewing the home page. */
    if ( !is_home() ) {

    /* Posts per page. */
    $per_page = get_option( 'posts_per_page' );

    /* Get the current page. */
    $paged = get_query_var( 'paged' );

    /* Set the $page variable. */
    $page = ( 0 == $paged ) ? 1 : $paged;

    /* Set the number of posts to offset. */
    $offset = ( $page - 1 ) * $per_page . ',';

    /* Set the limit by the $offset and number of posts to show. */
    $limits = 'LIMIT ' . $offset . $per_page;

    /* Get results from the database. */
    $results = $wpdb->get_results( "
    SELECT SQL_CALC_FOUND_ROWS $wpdb->posts.*
    FROM $wpdb->posts
    WHERE 1=1
    AND post_type = 'page'
    AND post_status = 'publish'
    ORDER BY post_title ASC
    $limits
    " );
}
return $results;
}
?>
```

代码片段 boj-custom-home-page.php

### remove_filter

remove_filter() 函数使插件能够移除先前为筛选器钩子注册的筛选器。要成功移除筛选器，必须在使用 add_filter() 函数注册筛选器后调用此函数。

```php
<?php
remove_filter( $tag, $function_to_remove, $priority, $accepted_args );
?>
```

- $tag — 要从中移除筛选器的筛选器钩子的名称。
- $function_to_remove — 要从筛选器钩子移除的函数。
- $priority — add_filter() 中先前用于注册筛选器的优先级。此参数默认为 10。
- $accepted_args — 在用于注册筛选器的 add_filter() 调用中先前声明的接受参数的数量。此参数默认为 1。

当筛选器成功移除时，该函数返回 true；当移除不成功时，返回 false。$tag、$function_to_remove 和 $priority 参数还必须与 add_filter() 中设置的参数完全匹配。否则，筛选器不会被移除。

现在来看看定义在 wp-includes/default-filters.php 中的 WordPress 默认筛选器。一个有趣的筛选器是名为 wpautop() 的函数，它将双行转换为 HTML 段落。它在核心代码中的多个钩子上执行。以下是它在核心 WordPress 代码中的一个实例。

```php
<?php
add_filter( 'the_content', 'wpautop' );
?>
```

这将 wpautop() 筛选器应用于文章内容，将文章中的每个双行转换为一个段落。您可能有一个客户项目，要求遵循特定的语言和格式规则。例如，客户可能不希望其内容自动格式化为段落。您将使用 remove_filter() 函数从 the_content 钩子移除该筛选器。





```php
<?php
remove_filter( 'the_content', 'wpautop' );
?>
```

在之前的代码中，你需要定义 $tag 和 $function_to_remove 参数，以确保从正确的钩子中移除了正确的过滤器。由于原始动作未定义优先级且默认值为 10，因此你不需要定义 $priority 参数。

## remove_all_filters

在某些插件中，你可能需要从特定的过滤器钩子中移除所有过滤器，或从过滤器钩子中移除具有特定优先级的过滤器。remove_all_filters() 函数使你能够用一行代码完成此操作。

```php
<?php
remove_all_filters( $tag, $priority );
?>
```

- $tag — 要从中移除所有过滤器的过滤器钩子名称。
- $priority — 要从过滤器钩子中移除的过滤器的优先级。此参数为可选。如果未设置，将从钩子中移除所有过滤器。

假设你想要移除文章内容中所有默认格式，例如自动段落和将某些字符转换为其字符实体等效值。WordPress 会向 the_content 过滤器钩子添加多个过滤器来自动处理此操作。要移除所有这些过滤器，请使用 remove_all_filters() 并传入一个值为 the_content 的单个参数。

```php
<?php
remove_all_filters( 'the_content' );
?>
```

如果你只想移除具有特定优先级的过滤器，则需要设置第二个参数。在下一个示例中，你将移除优先级为 11 的 the_content 过滤器。

```php
<?php
remove_all_filters( 'the_content', 11 );
?>
```

## has_filter

has_filter() 函数使插件能够检查是否已为过滤器钩子注册了任何过滤器，或是否已为该钩子注册了特定过滤器。

```php
<?php
has_filter( $tag, $function_to_check );
?>
```

- $tag — 要检查是否有已注册过滤器的过滤器钩子名称。
- $function_to_check — 要针对过滤器进行检查的特定函数。此参数为可选。

如果给定的钩子未找到过滤器，该函数返回 false。如果找到过滤器，则返回 true。但是，如果设置了 $function_to_check 参数，则返回过滤器的优先级。

使用以下代码，你可以检查是否已向 the_content 添加过滤器。该代码将根据 has_filter() 的返回值打印一条消息。

```php
<?php
if ( has_filter( 'the_content' ) )
    echo 'The content filter hook has at least one filter.';
else
    echo 'The content filter hook has no filters.';
?>
```

如果你想检查为过滤器钩子注册的特定过滤器，则需要使用 $function_to_check 参数。假设你想检查 WordPress 自动段落功能是否已应用于文章内容。使用以下代码，如果为真，则可以打印一条消息。

```php
<?php
if ( has_filter( 'the_content', 'wpautop' ) )
    echo 'Paragraphs are automatically formatted for the content.';
?>
```

## current_filter

current_filter() 函数返回当前正在执行的过滤器钩子的名称。但是，它不仅适用于过滤器钩子，也适用于动作钩子，因此它返回当前动作或过滤器钩子的名称。如果你为多个钩子使用单个函数，但需要函数根据当前触发的钩子以不同方式执行，则此函数特别有用。

假设你有一个客户，需要从文章标题和文章内容中移除特定单词。客户希望允许文章标题中的某些单词，但文章内容允许的单词集略有不同。你可以使用单个函数来过滤 the_content 和 the_title，同时使用 current_filter() 函数根据当前执行的钩子来设置单词。

使用以下代码，你可以根据情况设置不需要的单词数组，并在文本中将它们替换为“Whoops！”。

![](img/faa0d738571cb7845db4182d73d9a51c_66_0.png)

```php
<?php
add_filter( 'the_content', 'boj_replace_unwanted_words' );
add_filter( 'the_title', 'boj_replace_unwanted_words' );

function boj_replace_unwanted_words( $text ) {
/* If the_content is the filter hook, set its unwanted words. */
if ( 'the_content' == current_filter() )
    $words = array( 'profanity', 'curse', 'devil' );
/* If the_title is the filter hook, set its unwanted words. */
elseif ( 'the_title' == current_filter() )
    $words = array( 'profanity', 'curse' );
/* Replace unwanted words with "Whoops!" */
$text = str_replace( $words, 'Whoops!', $text );
/* Return the formatted text. */
return $text;
}
?>
```

代码片段 boj-replace-unwanted-words.php

## 快速返回函数

通常，你需要编写一个函数，将常见值（如 true、false 或空数组）返回到过滤器钩子。你甚至可能想使用 PHP 的 create_function() 函数来快速返回一个值。

WordPress 提供了几个函数来处理此类场景。使用下一个示例代码，你可以禁用用户联系方式，这些方式是 WordPress 后台单个用户编辑屏幕上的一组 <input> 框。要禁用这些框，你需要返回一个空数组。通常，你需要添加过滤器钩子并编写该函数。

```php
<?php
add_filter( 'user_contactmethods', 'boj_return_empty_array' );
function boj_return_empty_array() {
    return array();
}
?>
```

如果只做一两次，编写这样的代码也没什么。但是，为了返回一个空数组而不得不编写整个函数，几乎显得有些愚蠢。WordPress 让这变得容易得多。因为你只是在禁用这些框，所以可以使用 WordPress 的 __return_empty_array() 函数作为过滤器来快速返回一个空数组，用以下代码替换之前的代码片段。

```php
<?php
add_filter( 'user_contactmethods', '__return_empty_array' );
?>
```

在此处使用 __return_empty_array 很重要。WordPress 期望返回的值是一个数组，因此返回非数组值会导致 PHP 错误。

在开发插件时，WordPress 的快速返回值函数非常有用。始终检查核心代码以了解应用过滤器后预期的值非常重要。每种场景都需要特定的返回值类型：

- __return_false — 返回布尔值 false。
- __return_true — 返回布尔值 true。
- __return_empty_array — 返回一个空 PHP 数组。
- __return_zero — 返回整数 0。

这些只是 WordPress 为插件提供的几个函数。如果你发现自己正在编写单行函数只是为了向过滤器钩子返回单个值，且前面的函数列表未涵盖你的用例，则你可以选择创建自己的函数来处理此情况。

## 常用过滤器钩子

WordPress 有数百个供插件开发者使用的过滤器钩子。将这些缩小到一些常用钩子的简短列表，远远无法准确描述插件通过钩子系统能够实现的功能。在本节中，你将学习如何使用插件开发者在其插件中使用的一些更常见的过滤器钩子。

### the_content

如果有一个插件作者使用过的过滤器钩子比其他任何钩子都多，那便是 the_content。没有内容，一个网站基本上就毫无用处。它是网站上显示的最重要的内容，插件使用此钩子为网站添加许多功能。

the_content 钩子将文章内容传递给为其注册的任何过滤器。过滤器随后操作内容，通常用于额外格式化或附加关于文章的其他信息。

使用下一个代码示例，你可以将按文章分类列出的相关文章列表附加到 the_content，以便读者在查看单篇文章时看到。

![](img/faa0d738571cb7845db4182d73d9a51c_68_0.png)

```php
<?php
add_filter( 'the_content', 'boj_add_related_posts_to_content' );

function boj_add_related_posts_to_content( $content ) {
    /* If not viewing a singular post, just return the content. */
    if ( ! is_singular( 'post' ) )
        return $content;

    /* Get the categories of current post. */
    $terms = get_the_terms( get_the_ID(), 'category' );

    /* Loop through the categories and put their IDs in an array. */
```


```php
$categories = array();
foreach ( $terms as $term )
    $categories[] = $term->term_id;

/* Query posts with the same categories from the database. */
$loop = new WP_Query(
    array(
        'cat__in' => $categories,
        'posts_per_page' => 5,
        'post__not_in' => array( get_the_ID() ),
        'orderby' => 'rand'
    )
);

/* Check if any related posts exist. */
if ( $loop->have_posts() ) {

    /* Open the unordered list. */
    $content .= '<ul class="related-posts">';

    while ( $loop->have_posts() ) {
        $loop->the_post();

        /* Add the post title with a link to the post. */
        $content .= '<li><a href="' . get_permalink() . '">' . $title . '</a></li>';
    }
}

/* Close the unordered list. */
$content .= '</ul>';

/* Reset the query. */
wp_reset_query();

/* Return the content. */
return $content;
}
?>
```

## the_title

文章标题与文章内容几乎同样重要，这使得 the_title 成为一个常用的过滤器钩子。你可以使用此钩子来添加信息或完全覆盖。

用于 the_title 的一个有用过滤器是用于从中剥离 HTML 标签的函数。用户有时会在此处添加标签，这些标签可能会破坏输出时标题的格式。使用以下代码，你可以剥离用户在撰写文章标题时可能使用的所有标签。

```php
<?php
add_filter( 'the_title', 'boj_strip_tags_from_titles' );
function boj_strip_tags_from_titles( $title ) {
    $title = strip_tags( $title );
    return $title;
}
?>
```

## comment_text

comment_text 钩子通常是一个有用的过滤器钩子，因为评论通常在博客和其他类型的网站中扮演重要角色。

使用下一个代码示例，你可以检查评论是否由网站上的注册用户发表。如果用户已注册，你可以附加一个段落，打印用户在网站上的角色（参见第 8 章，“用户”）。

```php
<?php
add_filter( 'comment_text', 'boj_add_role_to_comment_text' );
function boj_add_role_to_comment_text( $text ) {
    global $comment;
    /* Check if comment was made by a registered user. */
    if ( $comment->user_id > 0 ) {
        /* Create new user object. */
        $user = new WP_User( $comment->user_id );
        /* If user has a role, add it to the comment text. */
        if ( is_array( $user->roles ) )
            $text .= '<p>User Role: ' . $user->roles[0] . '</p>';
    }
    return $text;
}
?>
```

## template_include

template_include 是一种用于许多其他更具体过滤器钩子的兜底过滤器钩子。

- front_page_template
- home_template
- single_template
- page_template
- attachment_template
- archive_template
- category_template
- tag_template
- author_template
- date_template
- archive_template
- search_template
- 404_template
- index_template

它在为当前页面选择主题模板文件后使用。WordPress 根据读者当前查看的页面选择模板。你可以为每个单独的过滤器钩子添加过滤器，或在最后使用 template_include 钩子一次性过滤它们全部。

假设你想构建一个自定义模板层次结构，以允许主题基于你的插件的条件而不是正常的 WordPress 模板层次结构来使用模板。template_include 和前面列表中的其他钩子使你能够做到这一点。

使用下一个示例代码，你可以检查按分类是否存在用于单篇文章的模板。默认情况下，WordPress 首先查找 single.php 文件，如果不存在则回退到 index.php。你的函数会查找名为 single-category-$slug.php 的文件（$slug 是分类别名），因此如果用户有一个别名为“art”的分类，并且其主题中有一个名为 single-category-art.php 的模板，则将使用此文件而非 single.php。

```php
<?php
add_filter( 'single_template', 'boj_single_template' );
function boj_single_template( $template ) {
    global $wp_query;

    /* Check if viewing a singular post. */
    if ( is_singular( 'post' ) ) {
        /* Get the post ID. */
        $post_id = $wp_query->get_queried_object_id();
    }

    /* Get the post categories. */
    $terms = get_the_terms( $post_id, 'category' );

    /* Loop through the categories, adding slugs as part of the file name. */
    foreach ( $terms as $term ) {
        $templates[] = "single-category-{$term->slug}.php";
    }

    /* Check if the template exists. */
    $locate = locate_template( $templates );

    /* If a template was found, make it the new template. */
    if ( !empty( $locate ) )
        $template = $locate;
    }

    /* Return the template file name. */
    return $template;
}
?>
```

![](img/faa0d738571cb7845db4182d73d9a51c_71_0.png)

代码片段 boj-single-template.php

## 在类中使用钩子

在本章中，你已经看到了许多将动作钩子和过滤器钩子与 PHP 函数一起使用的示例。当将类的方法作为动作或过滤器添加时，add_action() 和 add_filter() 调用的格式略有不同。

一般来说，插件最常使用函数作为动作和过滤器，而不是类方法。但是，在某些情况下，使用类对你的插件有好处，你需要知道如何从类内部为钩子注册方法。

请看一个为动作钩子注册的基本函数，本章前面的动作部分已详细介绍过。

```php
<?php
add_action( $tag, $function_to_add );
?>
```

当从类内部使用诸如 $function_to_add 之类的方法时，你必须将 $function_to_add 更改为一个数组，以 @this 作为第一个参数，方法名作为第二个参数。

```php
<?php
add_action( $tag, array( &$this, $method_to_add ) );
?>
```

过滤器钩子也是如此。添加到过滤器钩子的函数通常如下所示：

```php
<?php
add_filter( $tag, $function_to_add );
?>
```

当将类方法用作过滤器时，你也必须更改 $function_to_add 参数。

```php
<?php
add_filter( $tag, array( &$this, $method_to_add ) );
?>
```

在以下示例中，你将构建一个类，该类具有一个构造方法、一个用作动作的方法和一个用作过滤器的方法。add_filters() 方法检查读者当前是否正在查看单篇文章视图。如果为 true，content() 方法将文章的最后修改日期附加到文章内容中。

![](img/faa0d738571cb7845db4182d73d9a51c_73_0.png)

```php
<?php
class BOJ_My_Plugin_Loader {
	/* Constructor method for the class. */
	function BOJ_My_Plugin_Loader() {
		/* Add the 'singular_check' method to the 'template_redirect' hook. */
		add_action( 'template_redirect', array( &$this, 'singular_check' ) );
	}
	/* Method used as an action. */
	function singular_check() {
		/* If viewing a singular post, filter the content. */
		if ( is_singular() )
			add_filter( 'the_content', array( &$this, 'content' ) );
	}
	/* Method used as a filter. */
	function content( $content ) {
		/* Get the date the post was last modified. */
		$date = get_the_modified_time( get_option( 'date_format' ) );
		/* Append the post modified date to the content. */
		$content .= '<p>Post last modified: ' . $date . '</p>';
		/* Return the content. */
		return $content;
	}
}

$boj_myplugin_loader = new BOJ_My_Plugin_Loader();
?>
```

代码片段 boj-class-books.php

## 创建自定义钩子

插件不仅可以利用核心代码的内置钩子，还可以创建自定义钩子供其他插件和主题使用。当可以更改代码输出时，这样做尤其有益。

你的插件将使用四个可用函数之一来创建自定义动作钩子。

- do_action()
- do_action_ref_array()
- apply_filters()
- apply_filters_ref_array()

你将使用前两个函数来创建自定义动作钩子，使用后两个函数来创建自定义过滤器钩子。

## 创建自定义钩子的好处

自定义钩子使你的插件更加灵活，允许他人对其进行扩展，并使你能够在插件内部钩入插件中各种进程的执行。使用自定义钩子还可以防止用户直接编辑你的工作。这一点的重要性在于，当你为插件提供更新时，用户不会丢失他们所做的任何修改。

## 自定义动作钩子示例

在此自定义动作钩子示例中，你将创建一个插件设置函数。该函数定义一个可更改的常量。其他插件也可以在钩子上执行任何它们想要的代码。你提供它，以便它们有机会在该点运行代码。

```php
<?php
add_action( 'plugins_loaded', 'boj_myplugin_setup' );

function boj_myplugin_setup() {
    /* Allow actions to fire before anything else. */
    do_action( 'boj_myplugin_setup_pre' );

    /* Check if the root slug is defined. */
    if ( !defined( 'BOJ_MYPLUGIN_ROOT_SLUG' ) )
        define( 'BOJ_MYPLUGIN_ROOT_SLUG', 'articles' );
}
?>
```

其他插件或主题可以挂钩到 boj_myplugin_setup_pre 并执行任何函数。假设你想将 BOJ_MYPLUGIN_ROOT_SLUG 常量从 "articles" 更改为 "papers"。你可以创建一个自定义动作来添加到钩子。

```php
<?php
add_action( 'boj_myplugin_setup_pre', 'boj_define_myplugin_constants' );

function boj_define_myplugin_constants() {
    define( 'BOJ_MYPLUGIN_ROOT_SLUG', 'papers' );
}
?>
```





## 自定义过滤器钩子示例

假设你有一个函数，根据特定参数集显示文章列表。你可能希望授予他人过滤参数和过滤最终输出的能力。

在本示例中，你将编写一个函数，按文章收到的评论数量列出前10篇文章。该函数使用户能够过滤从数据库获取文章的参数，并能够过滤列表的最终HTML输出。

```php
<?php
function boj_posts_by_comments() {
    /* Default arguments. */
    $args = array(
        'post_type' => 'post',
        'posts_per_page' => 10,
        'order' => 'DESC',
        'orderby' => 'comment_count'
    );

    /* Apply filters to the arguments. */
    $args = apply_filters( 'boj_posts_by_comments_args', $args );

    /* Set up the output variable. */
    $out = '';

    /* Query posts from the database by the given arguments. */
    $loop = new WP_Query( $args );

    /* Check if posts are found. */
    if ( $loop->have_posts() ) {

        /* Open the unordered list. */
        $out .= '<ul class="posts-by-comments">';

        /* Loop through the posts. */
        while ( $loop->have_posts() ) {
            $loop->the_post();

            /* Add the post title to the list. */
            $out .= the_title( '<li>', '</li>', false );
        }

        /* Close the unordered list. */
        $out .= '</ul>';
    }

    /* Apply filters to the final output. */
    $out = apply_filters( 'boj_posts_by_comments', $out );
}

/* Display the HTML. */
echo $out;
}
?>
```

要过滤参数，请向 `boj_posts_by_comments_args` 添加一个过滤器。假设你想将默认的10篇文章更改为15篇。你为此添加一个自定义过滤器。

```php
<?php
add_filter( 'boj_posts_by_comments_args', 'boj_change_posts_by_comments_args' );
function boj_change_posts_by_comments_args( $args ) {
    /* Change the value of the posts_per_page array key. */
    $args['posts_per_page'] = 15;
    /* Return the $args parameter. */
    return $args;
}
?>
```

要过滤最终HTML输出，请向 `boj_posts_by_comments` 添加一个过滤器。假设你想使用自定义过滤器将无序列表更改为有序列表。

```php
<?php
add_filter( 'boj_posts_by_comments', 'boj_change_posts_by_comments' );
function boj_change_posts_by_comments( $out ) {
    /* Change the opening <ul> to an <ol>. */
    $out = str_replace( '<ul', '<ol', $out );
    /* Change the closing </ul> to an </ol>. */
    $out = str_replace( '</ul>', '</ol>', $out );
    /* Return the filtered HTML. */
    return $out;
}
?>
```

## 如何查找钩子

要列出WordPress中所有可用钩子的完整列表几乎是不可能的。在本章的前面部分，你了解了一些更常见的动作钩子和过滤器钩子，但这些部分仅涵盖了WordPress所提供内容的一小部分。

### 在核心代码中搜索钩子

作为插件开发者，你应该熟悉WordPress核心代码。查找钩子是开始熟悉WordPress工作原理的好方法。理解PHP代码工作原理没有比实际查看代码并跟踪代码中每条语句更好的过程了。

搜索钩子的简单方法是在你首选的文本编辑器中打开wordpress文件夹中的一个文件，并针对以下四个函数名称之一运行文本搜索。

- do_action
- do_action_ref_array
- apply_filters
- apply_filters_ref_array

这些是你在本章前面学习使用的函数。每个函数都会创建一个钩子，因此通过搜索其中一个字符串，你可以在WordPress中找到新的钩子。

### 变量钩子

在搜索WordPress核心代码中的钩子时，你会遇到所谓的“变量钩子”。通常，钩子名称是静态文本字符串。但是，变量钩子名称会根据特定变量而更改。

一个很好的示例是 load-$pagenow 动作钩子。$pagenow 变量会根据当前查看的WordPress管理页面而更改。该钩子在核心代码中的形式如下。

```php
<?php
do_action( 'load-$pagenow' );
?>
```

$pagenow 变量将变为正在查看的页面名称。例如，管理员中新文章页面的钩子将是 load-post-new.php，而编辑文章屏幕上的钩子将是 load-post.php。这使插件只能在管理员中的特定页面视图上运行代码。

WordPress有几个动作钩子和过滤器钩子，其钩子名称中包含变量。通常，这些钩子名称会更改以向插件开发者提供上下文，以便他们只能在满足特定情况时执行代码。在为你的插件搜索要使用的合适钩子时，牢记这一点很重要。

## 钩子参考列表

虽然在核心代码中搜索钩子对你的学习体验有好处，但有时你可能会发现访问Web上一些公开可用的参考列表更容易。这些列表有时可以节省你的时间，并且可能还有关于钩子的描述。

WordPress在其Codex中同时拥有官方动作钩子和过滤器钩子参考列表。

- [动作钩子参考](http://codex.wordpress.org/Plugin_API/Action_Reference)
- [过滤器钩子参考](http://codex.wordpress.org/Plugin_API/Filter_Reference)

第18章“开发者工具箱”涵盖了更多帮助插件开发者的材料和工具。

## 总结

钩子是构建WordPress插件最重要的方面。每次你开始一个新的插件项目时，都会将插件的函数挂钩到WordPress动作钩子和过滤器钩子中。你可以将本章学到的所有内容应用到本书的后续章节中，因为钩子在插件开发中起着如此重要的作用。

既然你已经完全理解了钩子的工作原理，是时候开始构建插件了。

## 在WordPress中集成

### 本章内容

- 创建菜单和子菜单
- 创建小部件和仪表板小部件
- 为内容定义元框
- 设计和样式化你的插件

在WordPress中集成你的插件是构建专业插件的关键步骤。WordPress提供了多种集成插件的方式，包括添加顶级菜单和子菜单项、创建小部件和仪表板小部件，以及在内容屏幕中添加元框。

在本章中，你将学习如何将插件正确集成到WordPress的各个区域。你还将学习可用的适当设计和样式，你的插件可以利用这些设计和样式为用户提供一致的用户界面体验。

## 添加菜单和子菜单

你创建的许多插件都需要某种菜单项，该菜单项通常链接到插件的设置页面，用户可以在该页面配置插件选项。WordPress提供了两种添加插件菜单的方法：顶级菜单或子菜单项。

### 创建顶级菜单

你的插件在WordPress中要探索的第一种菜单方法是新的顶级菜单，它被添加到管理仪表板菜单列表中。例如，设置是一个顶级菜单。顶级菜单是任何需要多个选项页面的插件的常见做法。要注册顶级菜单，你使用 add_menu_page() 函数。

```php
<?php add_menu_page( page_title, menu_title, capability, menu_slug, function, icon_url, position ); ?>
```

add_menu_page() 函数接受以下参数：

- page_title — 显示在 `<title>` 标签中的页面标题
- menu_title — 仪表板上显示的菜单名称
- capability — 查看菜单所需的最低权限
- menu_slug — 用于引用菜单的别名名称；应为唯一名称
- function: 用于显示项目页面内容的函数
- icon_url — 用作菜单图标的自定义图像URL
- position — 菜单中应出现的位置

现在为你的插件创建一个新菜单，以查看菜单过程的实际运作。使用 admin_menu 动作钩子来触发你的菜单代码。每当你在插件中创建菜单和子菜单时，都应该使用这个钩子。

```php
<?php
add_action( 'admin_menu', 'boj_menuexample_create_menu' );
function boj_menuexample_create_menu() {
//create custom top-level menu
add_menu_page( 'My Plugin Settings Page', 'Menu Example Settings',
'manage_options', __FILE__, 'boj_menuexample_settings_page',
plugins_url( '/images/wp-icon.png', __FILE__ ) );
}
?>
```

如你所见，admin_menu 动作钩子会调用你的自定义 boj_menuexample_create_menu() 函数。接下来，你需要调用 add_menu_page() 函数在WordPress中注册自定义菜单。将菜单名称设置为“Menu Example Settings”，这要求用户具有 manage_options 权限（即管理员），甚至可以设置插件 /images 文件夹中位置的自定义图标，如图4-1所示。

![](img/faa0d738571cb7845db4182d73d9a51c_81_0.png)





> 菜单是 WordPress 插件的常见功能，用户通常也期望有此功能。在插件描述和文档中说明插件设置的位置是个好主意。

## 添加子菜单

现在你已经创建了一个新的顶级菜单，为它创建一些子菜单，这些子菜单是列在顶级菜单下方的菜单项。例如，设置是一个顶级菜单，而列在设置下方的常规是设置菜单的一个子菜单。要注册子菜单，请使用 add_submenu_page() 函数。

```php
<?php add_submenu_page( parent_slug, page_title, menu_title, capability,
 menu_slug, function ); ?>
```

add_submenu_page() 函数接受以下参数：

- parent_slug: 父级菜单的别名（之前已定义的 menu_slug）
- page_title: 页面标题，如在 <title> 标签中所示
- menu_title: 在仪表盘上显示的子菜单名称
- capability: 查看子菜单所需的最小权限
- menu_slug: 用于引用子菜单的别名；应为唯一名称
- function: 用于显示该菜单项页面内容的函数

现在你知道子菜单是如何定义的，可以将一个子菜单添加到你的自定义顶级菜单中：

```php
<?php
add_action( 'admin_menu', 'boj_menuexample_create_menu' );

function boj_menuexample_create_menu() {

    //create custom top-level menu
    add_menu_page( 'My Plugin Settings Page', 'Menu Example Settings',
        'manage_options', 'boj_menuexample_settings_page',
        plugins_url( 'images/wp-icon.png', __FILE__ ) );

    //create submenu items
    add_submenu_page( __FILE__, 'About My Plugin', 'About', 'manage_options',
        __FILE__ . '_about', 'boj_menuexample_about_page' );
    add_submenu_page( __FILE__, 'Help with My PlugIn', 'Help', 'manage_options',
        __FILE__ . '_help', 'boj_menuexample_help_page' );
    add_submenu_page( __FILE__, 'Uninstall My Plugin', 'Uninstall', 'manage_options',
        __FILE__ . '_uninstall', 'boj_menuexample_uninstall_page' );
}
?>
```

前面的代码为你的自定义顶级菜单创建了三个子菜单：关于、帮助和卸载，如图 4-2 所示。这些子菜单项中的每一个都链接到不同的自定义函数，该函数可以包含你希望用于该子菜单页面的任何代码。

## 将菜单项添加到现有菜单中

如果你的插件只需要一个选项页面，则无需创建自定义顶级菜单。相反，你可以直接将子菜单添加到现有菜单中，例如“设置”菜单。

WordPress 提供了许多不同的函数，用于将子菜单添加到 WordPress 的现有默认菜单中。其中一个函数是 add_options_page() 函数。现在来探讨 add_options_page() 函数如何用于向“设置”菜单添加子菜单项。

```php
<?php add_options_page( page_title, menu_title, capability, menu_slug, function ); ?>
```

add_options_page() 函数接受以下参数：

- page_title — 页面标题，如在 <title> 标签中所示
- menu_title — 在仪表盘上显示的子菜单名称
- capability — 查看子菜单所需的最小权限
- menu_slug — 用于引用子菜单的别名；应为唯一名称
- function — 用于显示该菜单项页面内容的函数

现在向“设置”菜单添加一个子菜单项：

```php
<?php
add_action( 'admin_menu', 'boj_menuexample_create_menu' );

function boj_menuexample_create_menu() {
    //create a submenu under Settings
    add_options_page( 'My Plugin Settings Page', 'Menu Example Settings',
        'manage_options', __FILE__, 'boj_menuexample_settings_page' );
}
?>
```

![](img/faa0d738571cb7845db4182d73d9a51c_83_0.png)

图 4-2

![](img/faa0d738571cb7845db4182d73d9a51c_83_1.png)

Code snippet boj-options-page-plugin.php

前面的代码在“设置”菜单下添加了一个标记为“Menu Example Settings”的子菜单，如图 4-3 所示。将页面标题设置为 My Plugin Settings Page，将权限设置为 manage_options，以便只有管理员可以查看它，并将函数 boj_menuexample_settings_page() 设置为在单击子菜单时调用。

以下是 WordPress 中所有可用子菜单函数的列表。

- add_dashboard_page — 向“仪表盘”菜单添加子菜单
- add_posts_page — 向“文章”菜单添加子菜单
- add_media_page — 向“媒体”菜单添加子菜单
- add_links_page — 向“链接”菜单添加子菜单
- add_pages_page — 向“页面”菜单添加子菜单
- add_comments_page — 向“评论”页面添加子菜单
- add_theme_page — 向“外观”菜单添加子菜单
- add_plugins_page — 向“插件”菜单添加子菜单
- add_users_page — 向“用户”菜单添加子菜单
- add_management_page — 向“工具”菜单添加子菜单
- add_options_page — 向“设置”菜单添加子菜单

要使用其中任何函数，只需将前面代码中的函数名替换掉即可。

> 如果你的插件只需要一个选项页面，最好将其作为子菜单添加到现有菜单中。如果需要多个，则创建自定义顶级菜单。

## 创建小工具

小工具是为插件用户提供显示插件信息或数据的简便方法的绝佳方式。WordPress 提供了用于创建和与小工具交互的小工具 API。在本节中，你将探讨如何创建小工具、添加和保存小工具选项，以及在小工具中显示插件信息。

### 创建小工具

在 WordPress 中，你使用 WP_Widget 类创建所有小工具。要了解小工具类的工作原理，查看该类的概览会很有帮助：

```php
<?php
class My_Widget extends WP_Widget {
    function My_Widget() {
        // processes the widget
    }
    function form($instance) {
        // displays the widget form in the admin dashboard
    }

    function update($new_instance, $old_instance) {
        // process widget options to save
    }

    function widget($args, $instance) {
        // displays the widget
    }
}
?>
```

如你所见，WP_Widget 类为你的小工具提供了多个函数，每个函数都有特定的用途。

现在是为你的插件创建小工具的时候了。对于这个第一个小工具，你将创建一个简单的基于文本的小工具，用于保存和显示你最喜欢的电影和歌曲。这是一个简单示例，演示如何在 WordPress 小工具中保存文本数据。

首先，你使用 widgets_init 动作钩子。该钩子在 WordPress 注册完默认小工具后触发。

```php
<?php
//use widgets_init action hook to execute custom function
add_action( 'widgets_init', 'boj_widgetexample_register_widgets' );

//register our widget
function boj_widgetexample_register_widgets() {
    register_widget( 'boj_widgetexample_widget_my_info' );
}
?>
```

widgets_init 钩子触发自定义函数来注册你的小工具，在此例中为 boj_widgetexample_register_widgets()。接下来，你使用 register_widget() 函数来注册新小工具；在此示例中，你注册的类名为 boj_widgetexample_widget_my_info()。该函数接受一个参数，即将扩展 WP_Widget 的类名。小工具类名可以是任何名称，但必须是唯一的，并且应始终描述你的小工具。你也可以使用此函数根据需要注册任意数量的小工具。

现在你已注册小工具，是时候设置小工具类了。

```php
<?php
//boj_widgetexample_widget_my_info class
class boj_widgetexample_widget_my_info extends WP_Widget {
    //process the new widget
    function boj_widgetexample_widget_my_info() {
        $widget_ops = array( 'classname' => 'boj_widgetexample_widget_class',
            'description' => __( 'Display a user\'s favorite movie and song.' ),
        );
        $this->WP_Widget( 'boj_widgetexample_widget_my_info', 'My Info Widget',
            $widget_ops );
    }
}
?>
```

首先，创建一个名为 $widget_ops 的新数组来存储你的小工具选项。该数组可以保存 classname 和 description 选项。classname 选项是添加到小工具 <li> 元素的类名。默认情况下，所有小工具都显示在无序列表中。每个单独的小工具都是该列表中的一个列表项，因此通过添加自定义类名和 ID，你可以轻松为小工具创建自定义样式和设计。description 在“外观 ➞ 小工具”屏幕下方显示，用于描述你的小工具功能。

构建好选项数组后，你将这些值传递给 WP_Widget。你传递的第一个值是小工具列表项的 ID，在此例中为 boj_widgetexample_widget_my_info()。第二个传递的值是在小工具屏幕上显示的小工具名称。小工具名称应是一个简短且描述你的小工具的名称。最后传递的值是你之前设置的选项数组。

接下来，你需要创建小工具的设置表单。此小工具接受三个值：标题、最喜欢的电影和最喜欢的歌曲。

```php
<?php
//build the widget settings form
function form($instance) {
    $defaults = array( 'title' => 'My Info', 'movie' => '', 'song' => '' );
    $instance = wp_parse_args( (array) $instance, $defaults );
    $title = $instance['title'];
    $movie = $instance['movie'];
    $song = $instance['song'];
    ?>
    <p>Title: <input class="widefat" name="<?php echo $this->get_field_name( 'title' ); ?>" type="text" value="<?php echo esc_attr( $title ); ?>" /></p>
    <p>Favorite Movie: <input class="widefat" name="<?php echo $this->get_field_name( 'movie' ); ?>" type="text" value="<?php echo esc_attr( $movie ); ?>" /></p>
    <p>Favorite Song: <input class="widefat" name="<?php echo $this->get_field_name( 'song' ); ?>" value="<?php echo esc_attr( $song ); ?>" /></p>
    <?php
}
?>
```

首先，你创建一个 $defaults 变量来设置每个选项的默认值。在此示例中，你仅将默认标题设置为 My Info。接下来，提取实例值；即，小工具设置的



已保存。如果这是一个新小工具，并且刚刚添加到侧边栏，则不会保存任何设置，因此此值将为空。

小工具设置的最后一部分是显示用于输入小工具信息的表单元素。对您的所有三个字段（title、movie 和 song）都使用标准 HTML 输入文本字段。您会注意到不需要包含 `<form>` 标签或提交按钮；小工具类会为您处理这些。另请注意，您使用 `esc_attr()` 函数在将保存的值显示在字段之前对其进行转义。

现在是时候使用小工具类的 update 函数来保存小工具设置了。

```php
<?php
//save the widget settings
function update($new_instance, $old_instance) {
    $instance = $old_instance;
    $instance['title'] = strip_tags( $new_instance['title'] );
    $instance['movie'] = strip_tags( $new_instance['movie'] );
    $instance['song'] = strip_tags( $new_instance['song'] );

    return $instance;
}
?>
```

如您所见，小工具类会为您处理所有保存操作。您只需为每个小工具设置传入 `$new_instance` 值。始终确保清理用户输入的数据，在此示例中使用 `strip_tags()` PHP 函数。

小工具拼图的最后一部分是在侧边栏中显示您的小工具。为此，您使用小工具类的 widget 函数。

```php
<?php
//display the widget
function widget( $args, $instance ) {
    extract($args);

    echo $before_widget;
    $title = apply_filters( 'widget_title', $instance['title'] );
    $movie = empty( $instance['movie'] ) ? '&nbsp;' : $instance['movie'];
    $song = empty( $instance['song'] ) ? '&nbsp;' : $instance['song'];

    if ( !empty( $title ) ) { echo $before_title . $title . $after_title; };
    echo '<p>Fav Movie: ' . $movie . '</p>';
    echo '<p>Fav Song: ' . $song . '</p>';
    echo $after_widget;
}
?>
```

第一步是提取 `$args` 参数。此变量保存全局主题值，例如 `$before_widget` 和 `$after_widget`。这些值可以在注册侧边栏时定义，并可用于自定义包装小工具的代码，例如添加自定义 `<div>` 标签。

接下来，您为小工具标题设置 `$title` 变量。您需要将 `widget_title` 过滤器钩子应用于标题。这样，其他开发人员在需要时可以修改小工具标题的显示。要设置 `$movie` 和 `$song` 变量，请使用 PHP 三元运算符。用通俗英语来说，这一行的含义如下：如果 `$movie` 为空，则将其设置为 '&nbsp;'；如果不为空，则将其设置为 `$instance['movie']`。

现在您已定义所有小工具设置变量并填充了它们的值，是时候显示它们了。首先，显示 `$title` 变量。始终重要的是使用 `$before_title` 和 `$after_title` 变量包装此值。开发人员在注册侧边栏时也可以设置这些全局变量。显示 `$title` 值后，显示喜欢的电影和歌曲值。最后，请记住使用 `$after_widget` 全局值结束小工具显示。

恭喜！您刚刚创建了一个 WordPress 小工具！现在您可以添加新创建的小工具并填写小工具设置，如图 4-4 所示。

您的新小工具随后会在侧边栏中显示，如图 4-5 所示。

现在查看完整的小工具代码：

![](img/faa0d738571cb7845db4182d73d9a51c_88_0.png)

图 4-4

![](img/faa0d738571cb7845db4182d73d9a51c_88_1.png)

图 4-5

```php
<?php
/*
Plugin Name: Widget Example Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to create widgets in WordPress
Version: 1.0
Author: Brad Williams
Author URI: http://www.wrox.com
License: GPLv2
*/

// use widgets_init action hook to execute custom function
add_action( 'widgets_init', 'boj_widgetexample_register_widgets' );

//register our widget
function boj_widgetexample_register_widgets() {
    register_widget( 'boj_widgetexample_widget_my_info' );
}

//boj_widget_my_info class
class boj_widgetexample_widget_my_info extends WP_Widget {

    //process the new widget
    function boj_widgetexample_widget_my_info() {
        $widget_ops = array(
            'classname' => 'boj_widgetexample_widget_class',
            'description' => 'Display a user\'s favorite movie and song.'
        );
        $this->WP_Widget( 'boj_widgetexample_widget_my_info', 'My Info Widget',
            $widget_ops );
    }

    //build the widget settings form
    function form($instance) {
    $defaults = array( 'title' => 'My Info', 'movie' => '', 'song' => '' );
    $instance = wp_parse_args( (array) $instance, $defaults );
    $title = $instance['title'];
    $movie = $instance['movie'];
    $song = $instance['song'];
?>
<p>Title: <input class="widefat" name="
<?php echo $this->get_field_name( 'title' ); ?>"
type="text" value="<?php echo esc_attr( $title ); ?>" /></p>
<p>Favorite Movie: <input class="widefat" name="
<?php echo $this->get_field_name( 'movie' ); ?>"
type="text" value="<?php echo esc_attr( $movie ); ?>" /></p>
<p>Favorite Song: <textarea class="widefat" name="
<?php echo $this->get_field_name( 'song' ); ?>" >
<?php echo esc_attr( $song ); ?></textarea></p>
<?php
    }
    //save the widget settings
    function update($new_instance, $old_instance) {
    $instance = $old_instance;
    $instance['title'] = strip_tags( $new_instance['title'] );
    $instance['movie'] = strip_tags( $new_instance['movie'] );
    $instance['song'] = strip_tags( $new_instance['song'] );
    return $instance;
    }
    //display the widget
    function widget($args, $instance) {
    extract($args);
    echo $before_widget;
    $title = apply_filters( 'widget_title', $instance['title'] );
    $movie = empty( $instance['movie'] ) ? '&nbsp;' : $instance['movie'];
    $song = empty( $instance['song'] ) ? '&nbsp;' : $instance['song'];
    if ( !empty( $title ) ) { echo $before_title . $title . $after_title; };
    echo '<p>Fav Movie: ' . $movie . '</p>';
    echo '<p>Fav Song: ' . $song . '</p>';
    echo $after_widget;
    }
}
?>
```

代码片段 boj-widget-plugin.php

## 高级小工具

现在您已对小工具的工作原理有了扎实的理解，可以创建更高级的小工具。在此示例中，您将创建一个检索 RSS 源并显示其结果的小工具。您还将为小工具选项使用不同类型的表单元素。首先，您需要注册新小工具。

```php
<?php
// use the widgets_init action hook to execute custom function
add_action( 'widgets_init', 'boj_awesome_register_widgets' );

//register our widget
function boj_awesome_register_widgets() {
    register_widget( 'boj_awesome_widget' );
}
?>
```

将新小工具注册为 boj_awesome_widget。现在您的小工具已注册，是时候为新小工具扩展 WP_Widget 类了。

```php
<?php
//boj_widget_my_info class
class boj_awesome_widget extends WP_Widget {
    //process the new widget
    function boj_awesome_widget() {
        $widget_ops = array(
            'classname' => 'boj_awesome_widget_class',
            'description' => 'Display an RSS feed with options.'
        );
        $this->WP_Widget( 'boj_awesome_widget', 'Advanced RSS Widget', $widget_ops );
    }
}
?>
```

与之前一样，您设置新小工具的类名和描述。在此示例中，新小工具标题设置为 Advanced RSS Widget。接下来创建小工具选项。

```php
<?php
//build the widget settings form
function form($instance) {
    $defaults = array(
        'title' => 'RSS Feed',
        'rss_feed' => 'http://strangework.com/feed',
        'rss_items' => '2'
    );
    $instance = wp_parse_args( (array) $instance, $defaults );
    $title = $instance['title'];
    $rss_feed = $instance['rss_feed'];
    $rss_items = $instance['rss_items'];
    $rss_date = $instance['rss_date'];
    $rss_summary = $instance['rss_summary'];
?>
<p>Title: <input class="widefat" name="
<?php echo $this->get_field_name( 'title' ); ?>"
type="text" value="<?php echo esc_attr( $title ); ?>" /></p>
<p>RSS Feed: <input class="widefat" name="
<?php echo $this->get_field_name( 'rss_feed' ); ?>"
type="text" value="<?php echo esc_attr( $rss_feed ); ?>" /></p>
<p>Items to Display:
<select name="<?php echo $this->get_field_name( 'rss_items' ); ?>">
<option value="1" <?php selected( $rss_items, 1 ); ?>>1</option>
<option value="2" <?php selected( $rss_items, 2 ); ?>>2</option>
<option value="3" <?php selected( $rss_items, 3 ); ?>>3</option>
<option value="4" <?php selected( $rss_items, 4 ); ?>>4</option>
<option value="5" <?php selected( $rss_items, 5 ); ?>>5</option>
</select>
</p>
<p>Show Date?: <input name="
<?php echo $this->get_field_name( 'rss_date' ); ?>"
type="checkbox" <?php checked( $rss_date, 'on' ); ?> />
<p>Show Summary?: <input name="
<?php echo $this->get_field_name( 'rss_summary' ); ?>"
type="checkbox" <?php checked( $rss_summary, 'on' ); ?> /> </p>
<?php
}
?>
```

此小工具包含五个选项，使用户能够设置标题、RSS 源、要显示的项目数，以及是否显示每篇文章的日期和摘要。标题和 RSS 源选项是标准文本字段。

要显示的项目选项是一个 HTML 选择列表。请注意 selected() 函数的使用，这是一个非常有用的工具，用于比较选择字段中的两个值以确定选项是否被选中。如果比较的选项值是保存的选项，WordPress 会将 selected="selected" 值添加到选项字段，从而使其成为选中的选项。

显示日期和显示摘要选项都是复选框表单字段。在此，您使用 checked() WordPress 函数。该函数的工作方式与 selected() 函数类似，即比较两个值并确定它们是否相同，但区别在于 checked() 函数输出 checked="checked"，从而使选项被选中。

现在您的小工具表单已设置好，是时候保存小工具选项了。

```php
<?php
//save the widget settings
function update($new_instance, $old_instance) {
$instance = $old_instance;
$instance['title'] = strip_tags( $new_instance['title'] );
$instance['rss_feed'] = strip_tags( $new_instance['rss_feed'] );
$instance['rss_items'] = strip_tags( $new_instance['rss_items'] );
$instance['rss_date'] = strip_tags( $new_instance['rss_date'] );
$instance['rss_summary'] = strip_tags( $new_instance['rss_summary'] );
return $instance;
}
?>
```




与往常一样，请确保使用适当的净化函数对小部件选项值进行净化，在此示例中为 strip_tags()。现在小部件选项已保存，是时候根据设置的选项显示小部件了。

```php
<?php
//display the widget
function widget($args, $instance) {
    extract($args);
    echo $before_widget;
    //load the widget settings
    $title = apply_filters( 'widget_title', $instance['title'] );
    $rss_feed = empty( $instance['rss_feed'] ) ? '' : $instance['rss_feed'];
    $rss_items = empty( $instance['rss_items'] ) ? 2 : $instance['rss_items'];
    $rss_date = empty( $instance['rss_date'] ) ? 0 : 1;
    $rss_summary = empty( $instance['rss_summary'] ) ? 0 : 1;
    if ( !empty( $title ) ) { echo $before_title . $title . $after_title; }
    if ( $rss_feed ) {
        //displaying the RSS feed
        wp_widget_rss_output( array(
            'url' => $rss_feed,
            'title' => $title,
            'items' => $rss_items,
            'show_summary' => $rss_summary,
            'show_author' => 0,
            'show_date' => $rss_date
        ) );
    }
    echo $after_widget;
}
?>
```

首先，您需要加载所有小部件选项以确定 RSS 源应如何显示。每个选项的默认值均使用三元运算符设置。例如，如果用户选中了 RSS 日期选项，则 $rss_date 变量将设置为 1；否则将设置为 0。

您刚刚在 WordPress 中创建了一个高级 RSS 小部件！这个小部件是创建和设置不同类型的选项，并在小部件显示中适当使用它们的绝佳示例。现在查看小部件的完整源代码。

![](img/faa0d738571cb7845db4182d73d9a51c_92_0.png)

```php
<?php
/*
Plugin Name: Advanced Widget Example Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to create widgets in WordPress
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/

// use widgets_init action hook to execute custom function
add_action( 'widgets_init', 'boj_awe_register_widgets' );

//register our widget
function boj_awe_register_widgets() {
    register_widget( 'boj_awe_widget' );
}

//boj_widget_my_info class
class boj_awe_widget extends WP_Widget {
    //process the new widget
    function boj_awe_widget() {

    $widget_ops = array(
        'classname' => 'boj_awe_widget_class',
        'description' => 'Display an RSS feed with options.'
    );

    $this->WP_Widget( 'boj_awe_widget', 'Advanced RSS Widget', $widget_ops );
    }

    //build the widget settings form
    function form($instance) {
        $defaults = array(
            'title' => 'RSS Feed',
            'rss_feed' => 'http://strangework.com/feed',
            'rss_items' => '2'
        );

        $instance = wp_parse_args( (array) $instance, $defaults );
        $title = $instance['title'];
        $rss_feed = $instance['rss_feed'];
        $rss_items = $instance['rss_items'];
        $rss_date = $instance['rss_date'];
        $rss_summary = $instance['rss_summary'];
        ?>
        <p>Title: <input class="widefat" name="
        <?php echo $this->get_field_name( 'title' ); ?>"
        type="text" value="<?php echo esc_attr( $title ); ?>" /> </p>
        <p>RSS Feed: <input class="widefat" name="
        <?php echo $this->get_field_name( 'rss_feed' ); ?>"
        type="text" value="<?php echo esc_attr( $rss_feed ); ?>" /> </p>
        <p>Items to Display:
        <select name="<?php echo $this->get_field_name( 'rss_items' ); ?>">
        <option value="1" <?php selected( $rss_items, 1 ); ?>>1</option>
        <option value="2" <?php selected( $rss_items, 2 ); ?>>2</option>
        <option value="3" <?php selected( $rss_items, 3 ); ?>>3</option>
        <option value="4" <?php selected( $rss_items, 4 ); ?>>4</option>
        <option value="5" <?php selected( $rss_items, 5 ); ?>>5</option>
        </select>
        </p>
        <p>Show Date?: <input name="
        <?php echo $this->get_field_name( 'rss_date' ); ?>"
        type="checkbox" <?php checked( $rss_date, 'on' ); ?> /></p>
        <p>Show Summary?: <input name="
        <?php echo $this->get_field_name( 'rss_summary' ); ?>"
        type="checkbox" <?php checked( $rss_summary, 'on' ); ?> /></p>
        <?php
    }

    //save the widget settings
    function update($new_instance, $old_instance) {
    $instance = $old_instance;
    $instance['title'] = strip_tags( $new_instance['title'] );
    $instance['rss_feed'] = strip_tags( $new_instance['rss_feed'] );
    $instance['rss_items'] = strip_tags( $new_instance['rss_items'] );
    $instance['rss_date'] = strip_tags( $new_instance['rss_date'] );
    $instance['rss_summary'] = strip_tags( $new_instance['rss_summary'] );
    return $instance;
    }

    //display the widget
    function widget($args, $instance) {
    extract($args);

    echo $before_widget;

    //load the widget settings
    $title = apply_filters( 'widget_title', $instance['title'] );
    $rss_feed = empty( $instance['rss_feed'] ) ? '' : $instance['rss_feed'];
    $rss_items = empty( $instance['rss_items'] ) ? 0 : $instance['rss_items'];
    $rss_date = empty( $instance['rss_date'] ) ? 0 : 1;
    $rss_summary = empty( $instance['rss_summary'] ) ? 0 : 1;

    if ( !empty( $title ) ) { echo $before_title . $title . $after_title; };

    if ( $rss_feed ) {
    //display the RSS feed
    wp_widget_rss_output(array(
    'url' => $rss_feed,
    'title' => $title,
    'items' => $rss_items,
    'show_summary' => $rss_summary,
    'show_author' => 0,
    'show_date' => $rss_date
    ));
    }

    echo $after_widget;
    }
}
?>
```

## 创建仪表板小部件

WordPress 还提供屏幕小部件 API。您可以使用此 API 在 WordPress 仪表板屏幕上创建自定义小部件。

要创建仪表板小部件，请使用 wp_add_dashboard_widget() 函数。以下是使用此函数创建仪表板小部件的方法：

```php
<?php wp_add_dashboard_widget( widget_id, widget_name, callback, control_callback ); ?>
```

wp_add_dashboard_widget() 函数接受以下参数：

- widget_id — 添加到小部件 DIV 元素的 CSS ID
- widget_name — 小部件标题中显示的名称
- callback — 用于显示小部件的函数
- control_callback — 用于处理元素和提交的函数

以下是几个不同的示例。首先，您创建一个向用户显示内容的简单仪表板小部件。

要创建仪表板小部件，请使用 wp_dashboard_setup 动作钩子。此钩子在默认仪表板小部件初始化后立即执行，但在它们显示之前执行。

```php
<?php
add_action( 'wp_dashboard_setup', 'boj_dashboard_example_widgets' );
function boj_dashboard_example_widgets() {
    //create a custom dashboard widget
    wp_add_dashboard_widget( 'dashboard_custom_feed',
        'My Plugin Information', 'boj_dashboard_example_display' );
}
?>
```

wp_dashboard_setup 钩子可以调用您的自定义 boj_dashboard_example_widgets() 函数。接下来使用 wp_add_dashboard_widget() 函数注册新的仪表板小部件。将小部件标题设置为 My Plugin Information，并调用自定义函数 boj_dashboard_example_display()。现在您的仪表板小部件已注册，您需要设置自定义函数以向用户显示消息。

```php
<?php
function boj_dashboard_example_display()
{
    echo '<p>Please contact support@example.com to report bugs.</p>';
}
?>
```

您现在拥有一个自定义仪表板小部件，向用户显示一条简单消息，如图 4-6 所示。仪表板小部件 API 会自动使您的小部件可拖动、可折叠，甚至会将您的小部件添加到“屏幕选项”选项卡中，以便用户在选择时可以轻松隐藏它。

现在完整查看小部件代码：

![](img/faa0d738571cb7845db4182d73d9a51c_96_0.png)

图 4-6

```php
<?php
/**
Plugin Name: Dashboard Widget Example Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to create dashboard widgets in WordPress
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/

add_action( 'wp_dashboard_setup', 'boj_dashboard_example_widgets' );

function boj_dashboard_example_widgets() {
	//create a custom dashboard widget
	wp_add_dashboard_widget( 'dashboard_custom_feed',
		'My Plugin Information', 'boj_dashboard_example_display' );
}

function boj_dashboard_example_display()
{
	echo '<p>Please contact support@example.com to report bugs.</p>';
}
?>
```

代码片段 boj-dashboard-widget.php

## 创建带选项的仪表板小部件

现在您了解仪表板小部件，可以创建一个更高级的小部件来存储选项值。仪表板小部件可以存储选项，使用户能够轻松自定义。如果仪表板小部件有任何选项，当您将鼠标悬停在小部件标题上时，会显示“配置”链接。

本示例中的仪表板小部件允许您设置自定义 RSS 源 URL 并显示该源的内容。

```php
<?php
add_action( 'wp_dashboard_setup', 'boj_dashboard_example_widgets' );

function boj_dashboard_example_widgets() {
```




```php
//create a custom dashboard widget
wp_add_dashboard_widget( 'dashboard_custom_feed',
    'My Plugin Information', 'boj_dashboard_example_display',
    'boj_dashboard_example_setup' );
?>
```

注意 `wp_add_dashboard_widget()` 函数设置了第四个参数，在此示例中为 `boj_dashboard_example_setup()`，它是控制回调。这是显示小部件设置字段并将输入的数据作为小部件选项保存的函数。接下来，你需要创建 `boj_dashboard_example_display()` 函数以在小部件中显示自定义 RSS 源。

```php
<?php
function boj_dashboard_example_display()
{
    //load our widget option
    $boj_option = get_option( 'boj_dashboard_widget_rss' );

    //if option is empty set a default
    $boj_rss_feed = ( $boj_option ) ? $boj_option : 'http://wordpress.org/news/feed/';

    //retrieve the RSS feed and display it
    echo '<div class="rss-widget">';

    wp_widget_rss_output( array(
        'url' => $boj_rss_feed,
        'title' => 'RSS Feed News',
        'items' => 2,
        'show_summary' => 1,
        'show_author' => 0,
        'show_date' => 1
    ) );

    echo '</div>';
}
?>
```

前两行加载作为小部件选项保存的 RSS 源。第 7 章“插件设置”更详细地介绍了插件设置和选项。接下来，小部件使用 `wp_widget_rss_output()` 函数检索并显示 RSS 源。这个方便的小函数非常适合在 WordPress 中检索和显示 RSS 源。小部件定义了 RSS URL，将标题设置为 RSS Feed News，将显示的文章数设置为 2，并包含一些其他选项。

现在你已有小部件显示，需要创建控制回调函数 `boj_dashboard_example_setup()`。此函数向小部件添加表单字段，并可保存用户输入的值。

```php
<?php
function boj_dashboard_example_setup() {
    //check if option is set before saving
    if ( isset( $_POST['boj_rss_feed'] ) ) {
        //retrieve the option value from the form
        $boj_rss_feed = esc_url_raw( $_POST['boj_rss_feed'] );
        //save the value as an option
        update_option( 'boj_dashboard_widget_rss', $boj_rss_feed );
    }

    //load the saved feed if it exists
    $boj_rss_feed = get_option( 'boj_dashboard_widget_rss' );
    ?>
    <label for="boj_rss_feed">
        RSS Feed URL: <input type="text" name="boj_rss_feed" id="boj_rss_feed"
        value="<?php echo esc_url( $boj_rss_feed ); ?>" size="50" />
    </label>
    <?php
}
?>
```

该函数处理的第一项任务是保存小部件选项。在保存之前，你应始终使用 `isset()` PHP 函数验证 POST 值是否存在。接下来，将 `$_POST['boj_rss_feed']` 的值设置为 `$boj_rss_feed` 变量。注意 POST 值是使用 `esc_url_raw()` 进行转义的。这在保存数据之前验证该值是格式正确的 URL，且不含任何非法字符。最后，使用 `update_option()` 保存小部件选项。

保存小部件选项后，你需要显示小部件表单字段，以便用户可以输入要显示的 RSS 源 URL。首先，如果存在，从数据库中检索小部件选项，以便在表单字段中显示它。接下来，创建一个名为 `boj_rss_feed` 的简单文本输入。注意该值设置为 `$boj_rss_feed`，它存储了用户输入的 RSS 源 URL 值。

现在你已拥有一个自定义仪表板小部件，它存储自定义 RSS 源 URL 并向用户显示最新的两篇文章，如图 4-7 所示！

![](img/faa0d738571cb7845db4182d73d9a51c_98_0.png)

FIGURE 4-7

现在查看自定义 RSS 源仪表板小部件的完整源代码：

```php
<?php
/**
Plugin Name: RSS Dashboard Widget Example Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to create dashboard widgets in WordPress
Version: 1.0
Author: John Williams
Author URI: http://wrox.com
License: GPLv2
*/

add_action( 'wp_dashboard_setup', 'boj_dashboard_example_widgets' );

function boj_dashboard_example_widgets() {
	//create a custom dashboard widget
	wp_add_dashboard_widget( 'dashboard_custom_feed', 'My Plugin Information',
		'boj_dashboard_example_display', 'boj_dashboard_example_setup' );
}

function boj_dashboard_example_setup() {
	//check if option is set before saving
	if ( isset( $_POST['boj_rss_feed'] ) ) {
		//retrieve the option value from the form
		$boj_rss_feed = esc_url_raw( $_POST['boj_rss_feed'] );
	}
	//save the value as an option
	update_option( 'boj_dashboard_widget_rss', $boj_rss_feed );
}

//load the saved feed if it exists
$boj_rss_feed = get_option( 'boj_dashboard_widget_rss' );

?>
<label for="feed">
RSS Feed URL: <input type="text" name="boj_rss_feed" id="boj_rss_feed"
	value="<?php echo esc_url( $boj_rss_feed ); ?>" size="50" />
</label>
<?php
}

function boj_dashboard_example_display() {
	//load our widget option
	$boj_option = get_option( 'boj_dashboard_widget_rss' );

	//if option is empty set a default
	$boj_rss_feed = ( $boj_option ) ? $boj_option : 'http://wordpress.org/news/feed';

	//retrieve the RSS feed and display it
	echo '<div class="rss-widget">';
	wp_widget_rss_output( array(
	    'url' => $boj_rss_feed,
	    'title' => "RSS Feed News",
	    'items' => 2,
	    'show_summary' => 1,
	    'show_author' => 0,
	    'show_date' => 1
	) );
	echo '</div>';
}
?>
```

代码片段 boj-rss-dashboard-widget.php

> 仪表板小部件是将重要信息呈现给用户的绝佳方式。大多数 WordPress 用户会直接登录到管理仪表板，因此还有什么比在仪表板中展示关于你插件的重要信息更好的方式呢？

## 元数据框

WordPress 在文章、页面和链接管理器屏幕上提供多个部分，即元数据框。这些元数据框使你能够轻松地向内容添加其他数据。例如，文章标签元数据框使你能够为文章添加标签。

### 添加自定义元数据框

在 WordPress 中创建自定义元数据框，你使用 add_meta_box() 函数。此函数使你能够定义元数据框的所有方面。此函数的用法如下：

```php
<?php add_meta_box( id, title, callback, page, context, priority, callback_args ); ?>
```

add_meta_box() 函数接受以下参数：

- id — 添加到包裹元数据框的 DIV 元素的 CSS ID
- title — 在标题中显示的元数据框名称
- callback — 用于显示元数据框的回调函数
- page — 元数据框应显示的屏幕
- context — 页面中应显示元数据框的部分
- priority — 元数据框应显示的优先级
- callback_args — 传递给回调函数的参数

现在你可以为文章屏幕构建自定义元数据框。

```php
<?php
add_action( 'add_meta_boxes', 'obj_mbe_create' );

function obj_mbe_create() {
    add_meta_box( 'boj-meta', 'My Custom Meta Box', 'boj_mbe_function', 'post',
        'normal', 'high' );
}

function boj_mbe_function() {
    echo 'Welcome to my meta box!';
}
?>
```

在此示例中，你在文章屏幕上创建一个元数据框。你使用 add_meta_boxes 动作钩子触发 boj_mbe_create() 函数以添加新元数据框。元数据框标题设置为 My Custom Meta Box；它调用 boj_mbe_function() 进行显示。还要注意，你将 context 参数设置为 normal，将 priority 设置为 high。这会将你的元数据框直接显示在文章屏幕的可视化编辑器下方，如图 4-8 所示。

> 你可以通过将 page 参数设置为自定义文章类型的名称，在 WordPress 中向任何自定义文章类型添加自定义元数据框。

### 保存元数据框数据

元数据框的真正威力在于将数据保存到 WordPress 中的文章、页面或任何类型的内容。保存到内容中的任何数据都称为元数据。在 WordPress 编辑屏幕中，自定义字段的元数据框默认存在。自定义字段只是保存元数据到内容的一种快速方式。第 11 章“扩展文章”更详细地介绍了元数据，但你需要理解该概念才能在元数据框中保存数据。

在此示例中，你在文章屏幕上创建一个元数据框，以向文章保存两个字段的数据。

![](img/faa0d738571cb7845db4182d73d9a51c_101_0.png)

FIGURE 4-8





```php
add_action( 'add_meta_boxes', 'boj_mbe_create' );

function boj_mbe_create() {
    //create a custom meta box
    add_meta_box( 'boj-meta', 'My Custom Meta Box', 'boj_mbe_function', 'post',
        'normal', 'high' );
}

?>
```

你需要像之前一样初始化并创建元框。现在创建用于显示表单字段的函数。

```php
function boj_mbe_function( $post ) {
    //retrieve the metadata values if they exist
    $boj_mbe_name = get_post_meta( $post->ID, 'boj_mbe_name', true );
    $boj_mbe_costume = get_post_meta( $post->ID, 'boj_mbe_costume', true );

    echo 'Please fill out the information below';
    ?>
    <p>Name: <input type="text" name="boj_mbe_name" value="
        <?php echo esc_attr( $boj_mbe_name ); ?>" /></p>
    <p>Costume:
    <select name="boj_mbe_costume">
        <option value="vampire" <?php selected( $boj_mbe_costume, 'vampire' ); ?>>
            Vampire
        </option>
        <option value="zombie" <?php selected( $boj_mbe_costume, 'zombie' ); ?>>
            Zombie
        </option>
        <option value="smurf" <?php selected( $boj_mbe_costume, 'smurf' ); ?>>
            Smurf
        </option>
    </select>
    </p>
    <?php
}

?>
```

首先要注意的是，作为参数传递给自定义函数的 $post 对象。这使你可以访问对象中可用的所有帖子数据，在此情况下是帖子 ID，以便在元框中使用。

现在你需要从 WordPress 中检索两个元数据值（如果它们存在）。为此，请使用 get_post_meta() 函数。该函数接受三个参数。

- post_id — 你要从中加载元数据的帖子 ID
- key — 你要加载的元数据字段的唯一名称
- single — 是将字符串作为数组（false）还是单个字符串（true）返回

如果你创建新帖子，这两个元数据值将不存在，因为它们尚未创建。接下来，代码中会显示两个表单字段。第一个是用于名称的文本字段。请注意，文本字段的值设置为 `boj_mbe_name`，即存储你检索的元数据值的变量，并使用 `esc_attr()` 函数进行转义以确保安全。

表单中的第二个字段是 HTML `<select>` 表单字段。该字段有三个选项可供你选择服装：Vampire、Zombie 或 Smurf。在示例中，你使用 `selected()` 函数来确定某个项目是否被选中。元框表单现在已完成，如你所见，无需添加提交按钮或表单标签。使用 `save_post` 动作钩子，将值传递给你的 `boj_mbe_save_meta()` 函数，如下所示。

```php
<?php
//hook to save the meta box data
add_action( 'save_post', 'boj_mbe_save_meta' );

function boj_mbe_save_meta( $post_id ) {
  //verify the metadata is set
  if ( isset( $_POST['boj_mbe_name'] ) ) {
    //save the metadata
    update_post_meta( $post_id, '_boj_mbe_name',
      strip_tags( $_POST['boj_mbe_name'] ) );
    update_post_meta( $post_id, '_boj_mbe_costume',
      strip_tags( $_POST['boj_mbe_costume'] ) );
  }
}
?>
```

首先使用 `add_action()` 函数触发 `save_post` 动作钩子，在保存帖子时会调用你的 `boj_mbe_save_meta()` 函数。该函数保存用户在元框中输入的数据。请注意，你将 `$post_id` 变量作为参数传递给你的函数。保存元数据时会使用帖子 ID。在操作之前，验证你要使用的表单字段是否已设置总是个好主意，如使用 `isset()` PHP 函数所示。最后，`update_post_meta()` 函数添加或更新元框中输入的帖子元数据。该函数接受四个参数。

- post_id — 你要保存元数据到的帖子 ID
- meta_key — 你要保存的元数据字段的唯一名称
- meta_value — 要保存的元数据字段的值
- prev_value — 元数据字段的旧值，用于区分同名的多个字段

在此示例中，你仅使用前三个参数，因为第四个参数是可选的。你设置帖子 ID、元数据字段名称以及在自定义元框中输入的值。表单值使用 strip_tags() 函数进行清理。

> 如果元数据名称以下划线开头，则它不会在 WordPress 的默认自定义字段元框中显示。这有助于消除用户在输入元数据时的混淆。

你刚刚成功创建了一个在 WordPress 中存储数据的自定义元框！现在查看插件的完整代码。

![](img/faa0d738571cb7845db4182d73d9a51c_104_0.png)

```php
<?php
/*
Plugin Name: Meta Box Example Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to create meta boxes in WordPress
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/
add_action( 'add_meta_boxes', 'boj_mbe_create' );
function boj_mbe_create() {
	//create a custom meta box
	add_meta_box( 'boj-meta', 'My Custom Meta Box', 'boj_mbe_function',
	'post', 'normal', 'high' );
}
function boj_mbe_function( $post ) {
	//retrieve the metadata values if they exist
	$boj_mbe_name = get_post_meta( $post->ID, 'boj_mbe_name', true );
	$boj_mbe_costume = get_post_meta( $post->ID, 'boj_mbe_costume', true );
	echo 'Please fill out the information below';
?>
<p>Name: <input type="text" name="boj_mbe_name" value="
<?php echo esc_attr( $boj_mbe_name ); ?>" /></p>
<p>Costume:
<select name="boj_mbe_costume">
<option value="vampire" <?php selected( $boj_mbe_costume, 'vampire' ); ?>>
Vampire</option>
<option value="zombie" <?php selected( $boj_mbe_costume, 'zombie' ); ?>>
Zombie</option>
<option value="smurf" <?php selected( $boj_mbe_costume, 'smurf' ); ?>>
Smurf</option>
</select>
</p>
<?php
}
    //hook to save the meta box data
    add_action( 'save_post', 'boj_mbe_save_meta' );
    function boj_mbe_save_meta( $post_id ) {
    //verify the metadata is set
    if ( isset( $_POST['boj_mbe_name'] ) ) {
    //save the metadata
    update_post_meta( $post_id, '_boj_mbe_name',
    strip_tags( $_POST['boj_mbe_name'] ) );
    update_post_meta( $post_id, '_boj_mbe_costume',
    strip_tags( $_POST['boj_mbe_costume'] ) );
    }
    }
    ?>
```

代码片段 boj-meta-box.php

## 高级元框

既然你了解元框的工作原理，就可以构建一个更复杂的元框。在此示例中，你创建一个自定义元框，使用户能够从 WordPress 媒体库中选择图片并将 URL 保存在元框中。

首先，你像之前一样使用 add_meta_boxes 动作钩子来执行自定义函数以创建元框。

```php
<?php
add_action( 'add_meta_boxes', 'boj_mbe_image_create' );
function boj_mbe_image_create() {
//create a custom meta box
add_meta_box( 'boj-image-meta', 'Set Image', 'boj_mbe_image_function',
'post', 'normal', 'high' );
}
?>
```

使用 add_meta_box() 函数，你可以定义自定义元框的设置。在此示例中，元框名为 Set Image，并调用自定义 boj_mbe_image_function() 函数。

元框已创建后，你需要创建用于显示元框内容的函数。

```php
<?php
function boj_mbe_image_function( $post ) {
    //retrieve the metadata value if it exists
    $boj_mbe_image = get_post_meta( $post->ID, '_boj_mbe_image', true );
    ?>
    <input id="boj_mbe_image" type="text" size="75"
    name="boj_mbe_image" value="<?php echo esc_url( $boj_mbe_image ); ?>" />
    <input id="upload_image_button" type="button"
    value="Media Library Image" class="button-secondary" />
    <br /> Enter an image URL or use an image from the Media Library
    <?php
    }
    ?>
```

第一步是加载（如果存在）元数据值到 $boj_mbe_image 变量中。如果此元值尚未保存，则它将为空。接下来显示文本表单字段以输入和显示图片 URL。你还创建一个按钮，使用户能够从媒体库中选择图片，如图 4-9 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_106_0.png)

## 图 4-9

现在调用 save_post 动作钩子来执行自定义 boj_mbe_image_save_meta() 函数以保存元框数据。

```php
<?php
//hook to save the meta box data
add_action( 'save_post', 'boj_mbe_image_save_meta' );
function boj_mbe_image_save_meta( $post_id ) {
    //verify the metadata is set
    if ( isset( $_POST['boj_mbe_image'] ) ) {
        //save the metadata
        update_post_meta( $post_id, '_boj_mbe_image',
        esc_url_raw( $_POST['boj_mbe_image'] ) );
    }
}
?>
```





在检索表单字段值之前，验证表单字段是否已设置是一种良好的做法。如果字段已设置，您的函数可以使用 update_post_meta() 函数将元数据保存到文章中。请注意，您正在使用 esc_url_raw() 函数来清理 URL。这可以消除无效字符，删除危险字符，并验证 URL 是否设置了适当的协议（http、https、ftp 等等）。

到目前为止，这是一个相当标准的元框插件。现在，有趣的部分开始了！要提示媒体库覆盖层，您需要使用一些 JavaScript。创建一个名为 boj-meta-image.js 的新文件。此文件可以包含 JavaScript 代码，当从媒体库选择图片时，该代码会将图片 URL 插入到您的元框文本字段中。现在查看代码。

```javascript
jQuery(document).ready(function($) {

    var formfield = null;

    $('#upload_image_button').click(function() {
        $('html').addClass('Image');
        formfield = $('#boj_mbe_image').attr('name');
        tb_show('', 'media-upload.php?type=image&TB_iframe=true');
        return false;
    });

    // user inserts file into post.
    // only run custom if user started process using the above process
    // window.send_to_editor(html) is how wp normally handle the received data
    window.original_send_to_editor = window.send_to_editor;
    window.send_to_editor = function(html) {
        var fileurl;

        if (formfield != null) {
            fileurl = $('img',html).attr('src');
            $('#boj_mbe_image').val(fileurl);
            tb_remove();

            $('html').removeClass('Image');
            formfield = null;
        } else {
            window.original_send_to_editor(html);
        }
    };
});
```

请记住，这是 JavaScript 代码，不能用 <?php ?> 标签包围。首先，当单击 upload_image_button 时，代码会打开媒体覆盖层，这是元框中提交按钮的名称。代码的第二部分获取图片 URL，并将其插入到表单中名为 boj_mbe_image 的图片 URL 文本字段中。

现在 JavaScript 文件已就位，您需要从插件中调用此文件。

```php
<?php
//script actions with page detection
add_action('admin_print_scripts-post.php', 'boj_mbe_image_admin_scripts');
add_action('admin_print_scripts-post-new.php', 'boj_mbe_image_admin_scripts');

function boj_mbe_image_admin_scripts() {
    wp_enqueue_script( 'boj-image-upload',
        plugins_url( '/boj-meta-box/boj-meta-image.js' ),
        array( 'jquery', 'media-upload', 'thickbox' )
    );
}
?>
```

使用 admin_print_scripts 动作钩子来执行包含 JavaScript 文件的自定义函数。请注意，动作钩子名称后面追加了 -post.php 和 -post-new.php。这称为页面检测，因此只有在用户位于 WordPress 的 post.php 或 post-new.php 页面时，钩子才会调用自定义的 boj_mbe_image_admin_scripts() 函数。

要将 JavaScript 文件插入页面的标题中，请使用 wp_enqueue_script() 函数。这是在 WordPress 标题中包含 JavaScript 文件的正确方法，第 12 章“JavaScript 和 Ajax”将更详细地介绍此内容。

最后一步是使用 wp_enqueue_style() 函数添加 thickbox 样式。

```php
<?php
//style actions with page detection
add_action('admin_print_styles-post.php', 'boj_mbe_image_admin_styles');
add_action('admin_print_styles-post-new.php', 'boj_mbe_image_admin_styles');

function boj_mbe_image_admin_styles() {
    wp_enqueue_style( 'thickbox' );
}
?>
```

这会将 thickbox 样式包含在页面的标题中。

要在元框中设置图片，只需单击媒体库图片按钮。接下来，从媒体库中选择一张图片，然后单击插入到文章按钮。这会将图片 URL 插入到您的元框表单字段中。只有当用户在元框中单击媒体库图片按钮时，才会发生这种情况。

现在查看完整的插件代码。

## BOJ-META-BOX-IMAGE.PHP

```php
<?php
/**
Plugin Name: Meta Box Media Library Image Example
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: Adds the ability to select an image from the media library
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/

add_action( 'admin_init', 'boj_mbe_image_create' );

function boj_mbe_image_create() {
    //create a custom meta box
    add_meta_box( 'boj-meta-image', 'Set Image', 'boj_mbe_image_function', 'post',
        'normal', 'high' );
}

function boj_mbe_image_function( $post ) {
    //retrieve the metadata value if it exists
    $boj_mbe_image = get_post_meta( $post->ID, '_boj_mbe_image', true );
    ?>
    Image <input id="boj_mbe_image" type="text" size="75" name="boj_mbe_image"
        value="<?php echo esc_url( $boj_mbe_image ); ?>" />
    <input id="upload_image_button" type="button" value="Media Library Image" class="button-secondary" />
    <p>Enter an image URL or use an image from the Media Library</p>
    <?php
}

//script actions with page detection
add_action( 'admin_print_scripts-post.php', 'boj_mbe_image_admin_scripts' );
add_action( 'admin_print_scripts-post-new.php', 'boj_mbe_image_admin_scripts' );

function boj_mbe_image_admin_scripts() {
    wp_enqueue_script( 'boj-meta-image-upload',
        plugins_url( '/boj-meta-box/boj-meta-image.js' ),
        array( 'jquery', 'media-upload', 'thickbox' ) );
}

//style actions with page detection
add_action( 'admin_print_styles-post.php', 'boj_mbe_image_admin_styles' );
add_action( 'admin_print_styles-post-new.php', 'boj_mbe_image_admin_styles' );

function boj_mbe_image_admin_styles() {
    wp_enqueue_style( 'thickbox' );
}

//hook to save the meta box data
add_action( 'save_post', 'boj_mbe_image_save_meta' );

function boj_mbe_image_save_meta( $post_id ) {
    //verify the metadata is set
    if ( isset( $_POST['boj_mbe_image'] ) ) {
        //save the metadata
        update_post_meta( $post_id, '_boj_mbe_image',
            esc_url( $_POST['boj_mbe_image'] ) );
    }
}
?>
```

## BOJ-META-IMAGE.JS

```javascript
jQuery(document).ready(function($) {
    var formfield = null;
    $('#upload_image_button').click(function() {
        $('html').addClass('Image');
        formfield = $('#boj_mbe_image').attr('name');
        tb_show('', 'media-upload.php?type=image&TB_iframe=true');
        return false;
    });
    // user inserts file into post.
    // only run custom if user started process using the above process
    // window.send_to_editor(html) is how wp normally handle the received data
    window.original_send_to_editor = window.send_to_editor;
    window.send_to_editor = function(html){
        var fileurl;
        if(formfield != null) {
            fileurl = $('img',html).attr('src');
            $('#boj_mbe_image').val(fileurl);
            tb_remove();
            $('html').removeClass('Image');
            formfield = null;
            window.original_send_to_editor(html);
        }
    };
});
```

## 保持一致性

人们常说，一致性是良好 UI 设计的原则之一。为 WordPress 创建插件也不例外，最佳实践是让您的插件尽可能贴近 WordPress 用户界面。这有助于为最终用户保持界面一致性，并可以通过从一开始就提供稳固的用户体验，使您的插件更加专业。

WordPress 提供了许多不同的样式，您可以轻松地在插件中使用它们。在本节中，您将学习如何为插件使用 WordPress 中可用的样式。为了演示，请创建一个带有设置页面的简单插件：

```php
<?php
add_action( 'admin_menu', 'boj_styling_create_menu' );

function boj_styling_create_menu() {
    //create custom top-level menu
    add_menu_page( 'My Plugin Settings', 'Plugin Styling',
        'manage_options', __FILE__, 'boj_styling_settings' );
}
?>
```

在本节中，您将修改 boj_styling_settings() 函数。

## 使用 WordPress UI

使用 WordPress 样式最重要的部分是将插件包装在 class wrap div 中。

```html
<div class="wrap">
    Plugin Page
</div>
```

此类为所有管理员样式奠定了基础。

## 标题

WordPress 为所有标题标签提供了自定义样式。现在看看这些标题标签的显示效果：

```php
<?php
function boj_styling_settings() {
    ?>
    <div class="wrap">
        <h2>My Plugin</h2>
        <h3>My Plugin</h3>
        <h4>My Plugin</h4>
        <h5>My Plugin</h5>
        <h6>My Plugin</h6>
    </div>
    <?php
}
?>
```





每个标题都比前一个略小，如图 4-10 所示。请注意未定义 <h1> 标签。<h1> 标签保留用于显示在管理仪表板顶部的网站名称。因此，您应始终对主标题使用 <h2> 标签。

![](img/faa0d738571cb7845db4182d73d9a51c_112_0.png)

## 图标

WordPress 为每个部分标题提供了多种不同的图标。这些图标也可用于您的插件。例如，仪表板标题图标是一个房屋 div。

```html
<div id="icon-index" class="icon32"></div>
<div id="icon-edit" class="icon32"></div>
<div id="icon-upload" class="icon32"></div>
<div id="icon-link-manager" class="icon32"></div>
<div id="icon-edit-pages" class="icon32"></div>
<div id="icon-edit-comments" class="icon32"></div>
<div id="icon-themes" class="icon32"></div>
<div id="icon-plugins" class="icon32"></div>
<div id="icon-users" class="icon32"></div>
<div id="icon-tools" class="icon32"></div>
<div id="icon-options-general" class="icon32"></div>
```

这些 div 生成图 4-11 中显示的图标。

![](img/faa0d738571cb7845db4182d73d9a51c_112_1.png)

与其硬编码这些值，不如使用 WordPress 提供的名为 screen_icon() 的函数来生成图标 div。该函数接受一个参数，即您要加载的屏幕图标。

现在修改您的 boj_styling_settings() 函数以显示图标和标题。

```php
<?php
function boj_styling_settings() {
?>
<div class="wrap">
<?php screen_icon( 'plugins' ); ?>
<h2>My Plugin</h2>
</div>
<?php
}
?>
```

现在您的插件有一个简洁的标题并使用了插件图标。

## 消息

当插件中发生操作（例如保存设置）时，向用户显示一条消息以验证更新是否成功非常重要。WordPress 提供了几种不同的样式来显示这些消息。

```php
<?php
function boj_styling_settings() {
?>
<div class="wrap">
<h2>My Plugin</h2>
<div id="message" class="updated">Settings saved successfully</div>
<div id="message" class="error">Error saving settings</div>
</div>
<?php
}
?>
```

这些样式将生成图 4-12 中显示的消息。

![](img/faa0d738571cb7845db4182d73d9a51c_113_0.png)

## 按钮

向表单添加按钮时，您可以利用多个类。首先使用的是 button-primary 和 button-secondary 类。这些类会对按钮进行样式设置，以匹配 WordPress UI。

```html
<p>
<input type="submit" name="Save" value="Save Options" />
<input type="submit" name="Save" value="Save Options" class="button-primary" />
</p>
<p>
<input type="submit" name="Secondary" value="Secondary Button" />
<input type="submit" name="Secondary" value="Secondary Button" class="button-secondary" />
</p>
```

此示例演示了未样式化的标准按钮与 WordPress 样式按钮的对比。如您所见，WordPress 样式的按钮看起来很熟悉并使用了正确的样式，如图 4-13 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_113_1.png)

您还可以使用 button-highlighted 类来强调特定按钮。

```html
<input type="submit" name="secondary" value="Secondary Button" class="button-secondary" />
<input type="submit" name="highlighted" value="Button Highlighted" class="button-highlighted" />
```

该按钮现在加粗且比普通的 Secondary 按钮更突出，如图 4-14 所示。如果您希望将用户注意力集中在某个按钮上，这很有用。

链接也可以通过使用适当的类来采用按钮形式。

```html
<a href="#" class="button-secondary">Search</a>
<a href="#" class="button-highlighted">Search</a>
<a href="#" class="button-primary">Search</a>
```

![](img/faa0d738571cb7845db4182d73d9a51c_113_2.png)

此示例展示了如何将标准 <a href> 链接样式设置为类似按钮的外观，如图 4-15 所示。对于普通用户，他们永远不会知道这些是普通文本链接，因为它们看起来就像按钮一样。

![](img/faa0d738571cb7845db4182d73d9a51c_114_0.png)

图 4-15

## 链接

wrap 类内部的链接会自动采用标准 WordPress 管理员链接样式。但是，您可以通过多种方式修改默认样式。

```html
<div class="wrap">
    <?php screen_icon( 'plugins' ); ?>
    <h2>My Plugin</h2>
    <h2><a href="#">Testing Link</a></h2>
    <h3><a href="#">Testing Link</a></h3>
    <h4><a href="#">Testing Link</a></h4>
    <h5><a href="#">Testing Link</a></h5>
    <a href="#">Testing Link</a>
</div>
```

将任何链接包装在标题标签中可让您调整链接的大小，如图 4-16 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_114_1.png)

图 4-16

## 表单字段

WordPress 有一个专门用于表单的特殊表格类，称为 form-table。此类用于所有 WordPress 管理仪表板表单，包括每个设置页面。在插件中创建任何类型的选项时，这是一个有用的类。

```html
<div class="wrap">
    <?php screen_icon( 'plugins' ); ?>
    <h2>My Plugin</h2>
    <form method="POST" action="">
        <table class="form-table">
            <tr valign="top">
            <th scope="row"><label for="fname">First Name</label></th>
            <td><input maxlength="45" size="25" name="fname" /></td>
            </tr>
            <tr valign="top">
            <th scope="row"><label for="lname">Last Name</label></th>
            <td><input id="lname" maxlength="45" size="25" name="lname" /></td>
            </tr>
            <tr valign="top">
            <th scope="row"><label for="color">Favorite Color</label></th>
            <td>
                <select name="color">
                <option value="orange">Orange</option>
                <option value="black">Black</option>
                </select>
            </td>
            </tr>
            <tr valign="top">
             <th scope="row"><label for="featured">Featured?</label></th>
             <td><input type="checkbox" name="favorite" /></td>
            </tr>
            <tr valign="top">
             <th scope="row"><label for="gender">Gender</label></th>
             <td>
             <input type="radio" name="gender" value="male" /> Male
             <input type="radio" name="gender" value="female" /> Female
             </td>
            </tr>
            <tr valign="top">
             <th scope="row"><label for="bio">Bio</label></th>
             <td><textarea name="bio"></textarea></td>
            </tr>
            <tr valign="top">
             <td>
             <input type="submit" name="save" value="Save Options"
             class="button-primary" />
             <input type="submit" name="reset" value="Reset"
             class="button-secondary" />
             </td>
            </tr>
        </table>
    </form>
</div>
```

使用 form-table 可以让您的选项对插件用户来说看起来很熟悉。这能提供更好的用户体验，如图 4-17 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_115_0.png)

图 4-17

## 表格

HTML 表格是以易于阅读的布局显示行和列数据的绝佳方式。可以在 WordPress 中使用 widefat 类轻松对表格进行样式设置。

```html
<table class="widefat">
 <thead>
 <tr>
 <th>Name</th>
 <th>Favorite Holiday</th>
 </tr>
 </thead>
 <tfoot>
 <tr>
 <th>Name</th>
 <th>Favorite Holiday</th>
 </tr>
 </tfoot>
 <tbody>
 <tr>
 <td>Brad Williams</td>
 <td>Halloween</td>
 </tr>
 <tr>
 <td>Ozh Richard</td>
 <td>Talk Like a Pirate</td>
 </tr>
 <tr>
 <td>Justin Tadlock</td>
 <td>Christmas</td>
 </tr>
 </tbody>
</table>
```

widefat 类为 thead 和 tfoot HTML 标签设置了特定样式。这会对表格的标题和页脚进行样式设置，以匹配管理仪表板上的所有其他表格。该类还可以对所有表格数据进行样式设置，如图 4-18 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_116_0.png)

## 分页

如果您的插件包含记录列表，您可能需要分页，即将数据列表分成多个页面并提供链接来加载每个单独页面的方法。这有助于减少加载时间，并使浏览数据的用户体验更加简洁。您宁愿在一个页面上查看 500 条记录，还是查看 10 个页面，每个页面 50 条记录？

WordPress 有几个不同的类来对分页进行样式设置。以下是一个示例。

```html
<div class="tablenav">
<div class="tablenav-pages">
<span class="displaying-num">Displaying 1-20 of 69</span>
<span class="page-numbers current">1</span>
<a href="#" class="page-numbers">2</a>
<a href="#" class="page-numbers">3</a>
<a href="#" class="page-numbers">4</a>
<a href="#" class="next page-numbers">&raquo;</a>
</div>
</div>
```

首先，您需要将分页链接包装在 tablenav 和 tablenav-pages div 类中。displaying-num 类对您查看的记录进行样式设置。page-numbers 类以熟悉的 WordPress 格式对页面链接进行样式设置。将 current 或 next 添加到链接类可以为这些元素添加一些独特样式，如图 4-19 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_116_1.png)

使插件设计与 WordPress 用户界面保持一致可以降低插件的学习曲线，因为用户会对所使用的设计和样式感到自在。这



还可以让您的插件设计具有未来兼容性。如果 WordPress 核心样式在未来发生变化，您的插件设计也会随之改变以匹配新的用户界面，而且您不需要修改一行代码！

## 总结

本章介绍了在 WordPress 中集成插件的多种不同方法。您在开发的每个插件中当然不会使用讨论的每种方法，但了解插件中可用的内容是至关重要的。

## 国际化

### 本章内容

- 了解国际化和本地化的描述
- 确定国际化插件的好处
- 为翻译做好插件准备
- 使用 WordPress 国际化函数
- 国际化 JavaScript
- 使用翻译工具

国际化是指为插件准备使用任意数量语言的行为。WordPress 使用美国英语作为其默认语言，但拥有大量不阅读和书写英语的用户社区。这个社区通力合作，创建了世界各地使用的语言的 WordPress 翻译。

WordPress 的目标之一是让世界各地的人们都能轻松发布内容。作为插件开发者，您可以帮助许多不同文化背景的用户实现发布过程的民主化。WordPress 为开发者简化了这一过程，因此在国际化插件时无需跨越开发障碍。

### 国际化和本地化

使用 WordPress 内置的翻译函数，您可以轻松地让插件面向广泛的人群使用，而无需了解用户的书写语言。如果在开发过程中遵循几个简单步骤，WordPress 会为您处理翻译过程。

国际化涉及确保文本字符串包装在特定函数调用中。这是使文本准备好进行本地化的做法。国际化的缩写术语是“i18n”，您在某些情况下可能会遇到。

本地化是针对特定区域设置翻译文本的过程。WordPress 通过检查特定翻译文件并执行翻译来处理本地化过程。插件的工作是处理国际化，以便本地化可以进行。本地化的缩写术语是“L10n”。

> 您可能会注意到，在本书中我们并未遵循自己的建议来使代码片段准备好进行翻译。这样做的原因是，我们希望提供简短、切中要点的代码示例，以实现最佳可读性。在实际操作中，您应始终对插件进行国际化。

### 为何要国际化？

对插件进行国际化可以使您和插件用户都受益。与开发插件时可能使用的更复杂功能相比，在遵循本章中提出的指南后，国际化将显得容易得多。

- 您可以通过拥有更多使用插件的人群而受益。
- 用户可以通过使用其语言的插件而受益。

一些插件作者甚至会在与翻译人员密切合作完成翻译后，与插件的翻译人员建立关系。结识新朋友始终是参与开源项目的好处，而通过对插件进行国际化，您为比未进行国际化的插件更多的可能性敞开了大门。

> 一件有趣的事情是根据您的语言和地区创建自己的翻译。例如，如果您来自美国南部，您可以创建带有南部俚语的插件翻译。这可以让您了解翻译人员在翻译插件时经历的过程。

### 了解专业工作中的国际化

通常，在为翻译准备插件时，如果插件面向公众发布，您会这样做，因为许多用户可能会使用与您不同的语言运行网站。

并非所有插件都面向公众使用。在执行定制客户端开发时，不一定总是需要遵循本章中概述的步骤。如果客户的网站仅使用一种语言，可能不需要翻译。但是，一些客户运行多语言网站，并可能使用多语言插件，使其内容可以以多种语言阅读。在这种情况下，您的插件应进行国际化。您应始终与客户确认国际化是否是一项要求。

尽管为客户工作国际化文本并非总是必要，但国际化所有文本被视为最佳实践。如果客户改变主意需要可翻译文本，这可以避免您以后可能需要重新编写代码以进行翻译，在编码时坚持最佳实践始终是好的。

另外，学习本章工具的一个潜在好处是，在简历中为需要此技能的客户增加一个要点。

### 为翻译做好插件准备

使插件可翻译的第一步是使用 `load_plugin_textdomain()` 函数。此函数告诉 WordPress，如果存在用户语言的翻译文件，则加载该文件。

```php
<?php
load_plugin_textdomain( $domain, $abs_rel_path, $plugin_rel_path );
?>
```

- $domain — 一个唯一字符串，用于标识插件中已为翻译做好准备的文本。出于组织目的，您应将其值设为与插件文件夹名称相同。

- $abs_rel_path — 一个已弃用的参数，不应再使用。将其设置为 false 是最佳选择。

- $plugin_rel_path — 从用户插件目录 (WP_PLUGIN_DIR) 到插件翻译的相对路径。

如果您正在创建文件夹名为 boj-plugin 的插件，代码应如下所示：

```php
<?php
load_plugin_textdomain( 'boj-plugin', false, 'boj-plugin/languages' );
?>
```

在此，$domain 为 boj-plugin 以匹配插件文件夹名称，$abs_rel_path 的值为 false 因为它不需要，$plugin_rel_path 的值为 boj-plugin/languages，因为这是存储翻译文件的位置。

最后一个参数是插件目录 (boj-plugin) 和插件的子目录 (languages)。在插件中创建一个名为 languages 的额外文件夹来存放插件的任何翻译是良好的做法。如果您拥有的翻译超过少数几个，您会希望有这个文件夹，因为将所有这些文件放在插件的顶级目录中会变得混乱。

### 输出和返回字符串

WordPress 拥有许多有用的函数来简化国际化。每次在插件中添加文本内容时，都应将其包装在 WordPress 翻译函数之一中。

这些函数中几乎每个都至少有一个您将使用的变量：$domain。这是“为翻译做好插件准备”部分中使用的唯一变量：boj-plugin。该变量的值使 WordPress 能够将其识别为插件翻译文件的一部分。

查看核心 WordPress 文件时，您可能会注意到 $domain 永远不会被设置。WordPress 使用默认值，因此您的插件应有一个唯一字符串以将其与核心区分开。

### __() 函数

__() 函数通过使文本准备好进行翻译并将其返回以供 PHP 使用来工作。在此示例中，您将把 __() 的返回值分配给 PHP 变量。请注意，此函数使用双下划线，而不是单下划线。

```php
<?php
$text = __( 'WordPress is a wonderful publishing platform.', 'boj-plugin' );
?>
```

### _e() 函数

_e() 使文本准备好进行本地化。它的工作方式类似于 PHP 中的 echo，通过在屏幕上显示文本。$text 变量是您希望翻译的内容。现在使用操作钩子（参见第 3 章“钩子”）向网站页脚添加一条有趣的消息。

```php
<?php
/* Hook our message function to the footer. */
add_action( 'wp_footer', 'boj_footer_message' );

/* Function that outputs a message in the footer of the site. */
function boj_footer_message() {
    /* Output the translated text. */
    _e( 'This site runs off the coolest platform ever &mdash; WordPress.',
    'boj-plugin' );
}
?>
```

### esc_attr__() 函数

esc_attr__() 是 esc_attr() WordPress 函数的国际化等效项（参见第 6 章“插件安全”）。它转义 HTML 属性，因此传递给它的任何内容都不会破坏 HTML 验证标准或使网站面临潜在的安全漏洞。

esc_attr__() 返回翻译以供 PHP 使用。现在创建一个函数，该函数返回指向示例网站服务条款页面的链接并显示它。





```php
/* A function that returns a link to the site's terms of service page. */
function boj_terms_of_service_link() {
    return '<a href="http://example.com/tos" title="'
        . esc_attr__( 'Visit the Terms of Service page', 'boj-plugin' ) . '" >'
        . __( 'Terms of Service', 'boj-plugin' ) . '</a>';
}

/* Display the output of the boj_terms_of_service_link() function. */
echo boj_terms_of_service_link();
?>
```

## esc_attr_e() 函数

esc_attr_e() 的工作方式与 esc_attr__() 函数相同，只不过它会将翻译内容直接显示在屏幕上。例如，你可能会在 WordPress 后台显示一个指向仪表盘页面的链接，因此需要确保链接的 title 属性能够正确工作。你也可以使用前面提到的 _e() 函数。

```php
<a href="<?php echo admin_url( 'dashboard.php' ); ?>">
    title="<?php esc_attr_e( 'Visit the WordPress dashboard', 'boj-plugin' ); ?>">
    <?php _e( 'Dashboard', 'boj-plugin' ); ?></a>
```

## esc_html__() 函数

esc_html__() 是 WordPress 函数 esc_html()（参见第 6 章）的翻译等效函数。在 HTML 不适合使用的场景中，你需要使用此函数。该函数返回其输出以供在 PHP 中使用。

假设一个表单提交了 <textarea> 中的内容，其中提供了一条默认文本消息。你需要转义用户提交的输入，或者转义翻译人员提供的默认消息。

```php
<?php
function boj_get_text_message() {
    /* If the user input any text, escape it. */
    if ( !empty( $_POST['boj-text'] ) )
        $message = esc_html( $_POST['boj-text'] );

    /* If no text was input, use a default, translated message. */
    else
        $message = esc_html__( 'No message input by the user.', 'boj-plugin' );

    return $message;
}
?>
```

## esc_html_e() 函数

esc_html_e() 的行为与 esc_html__() 函数相同，只不过它会将翻译后的文本直接显示在屏幕上，而不是返回它。例如，你可能正在向 <textarea> 中添加带有一些默认文本的表单，但希望确保不会显示任何 HTML。

```php
<textarea name="boj-text" id="boj-text">
<?php esc_html_e( 'Please input a description.', 'boj-plugin' ); ?>
</textarea>
```

## _x() 函数

有时，你需要为翻译提供上下文。_x() 函数使插件开发者能够在插件中多次使用同一文本字符串。此函数的目的是为特定文本字符串的使用提供上下文。

假设你正在创建一个 SEO 插件，在多个位置使用文本“SEO”。在此示例中，你在后台的文章编辑器屏幕上为 SEO 设置添加了一个元框（参见第 4 章，“在 WordPress 中集成”）。你可以为该特定“SEO”实例提供上下文。

```php
<?php
add_action( 'admin_menu', 'boj_add_seo_meta_box' );

function boj_add_seo_meta_box() {
    add_meta_box(
        'boj-seo-meta-box',
        __( 'SEO', 'meta_box', 'boj-plugin' ),
        'boj_seo_meta_box_callback',
        'post',
        'advanced'
    );
}

function boj_seo_meta_box_callback() {
    _e( 'An example meta box.', 'boj-plugin' );
}

?>
```

## _ex() 函数

_ex() 是在需要为文本字符串标注特定上下文时使用的函数。它的工作方式与 _x() 函数相同，只不过它会直接输出结果，而不是返回它。

你可能在插件的多个位置使用相同的文本，但每个实例的含义不同。术语“Post”在博客系统中既用作名词也用作动词。在进行国际化时，你需要通过使用上下文来标记两者的区别。

使用第二个参数 $context，为翻译人员提供关于术语在此实例中如何使用的上下文。

以下示例展示了“Post”术语的两种用法，以及它如何既可作名词也可作动词。

```php
<?php
/* Displaying "Post" as a noun. */
_ex( 'Post', 'noun', 'boj-plugin' );

/* Displaying "Post" as a verb. */
_ex( 'Post', 'verb', 'boj-plugin' );
?>
```

编写高质量的文本很重要。在使用上下文翻译函数之前，问问自己文本本身是否可以以更直观的方式编写。与其使用“Post”这样的通用术语，不如让插件用户和翻译人员更容易理解。Post 作为名词可以更好地写为 Select a post，Post 作为动词可以更好地写为 Submit post。因此，在这两种情况下你都不需要使用 _ex() 函数。你可以改用 _e() 函数。

```php
<?php
_e( 'Select a post', 'boj-plugin' );
_e( 'Submit post', 'boj-plugin' );
?>
```

## esc_attr_x() 函数

esc_attr_x() 是两个早期翻译函数的结合体：esc_attr__() 和 _x()。它使你能够翻译文本、为翻译提供上下文，并为 HTML 属性进行转义。此函数返回翻译后的文本以供在 PHP 中使用，但没有用于将文本打印到屏幕上的类似函数。

在以下示例中，该函数显示指向 WordPress 后台的链接。在链接的 title 属性中使用 esc_attr_x() 函数，以便正确转义任何不需要的字符，并为文本字符串“Admin”提供上下文。

```php
<?php
function boj_plugin_display_post_link( $post_id ) {
    /* The text for the link. */
    $boj_link_text = _x(
        'Admin',
        'admin link',
        'boj-plugin'
    );
    /** The text for the "title" attribute of the link. */
    $boj_link_title = esc_attr_x(
	'Admin',
	'admin link',
	'boj-plugin'
    );
    /* Display the link on the screen. */
    echo "<a href=" . admin_url( 'dashboard.php' ) . ""
        title="" . $boj_link_title . "">" . $boj_link_text . "</a>";
}
?>
```

## esc_html__() 函数

esc_html__() 将 esc_html__() 和 __() 函数合并为一个函数，允许进行文本翻译、转义不需要的 HTML，并为翻译人员提供上下文。

假设你创建了一个允许用户填写关于他们最喜欢事物的表单并提交给网站所有者审核的插件。进一步假设你有一个名为 boj-favorite-food 的可选输入字段，当用户不透露他们最喜欢的食物时，需要为其提供翻译后的默认值。在此示例中，你使用术语“None”，这是一个常见词汇，可能在各种情况下使用。你应该提供诸如“favorite food”或“favorite item”这样的上下文，以将此“None”实例与其他实例区分开来。

```php
<?php
function boj_get_favorite_food() {
	/* If the user input a favorite food. */
	if ( ! empty( $_POST['favorite-food'] ) )
		$boj_favorite_food = esc_html__( $_POST['favorite-food'] );
	/* If no favorite food was chosen, set a default. */
	else {
		$boj_favorite_food = esc_html__(
			'None',
			'favorite item',
			'boj-plugin'
		);
	}
	return $boj_favorite_food;
}
?>
```

## _n() 函数

作为开发者，你可能并不总是知道 PHP 代码中会返回多少个项目。你可以使用 _n() 函数来区分文本的单数和复数形式。

此函数不仅会判断应使用哪种形式，还能让你使每种形式都可翻译。单数和复数形式都需要进行国际化，因为各种语言中单数和复数形式的单词出现顺序不同。

此函数的参数与其他一些翻译函数不同。`$single` 表示文本的单数形式，`$plural` 表示文本的复数形式。`$number` 是一个你在编写代码时无法知晓的参数。它是一个可以有各种值的未知整数。

并非所有语言都只使用两种形式（单数和复数）。不过，你只需处理这两种形式。如果一种语言需要超过两种形式，翻译人员将在翻译文件中提供，WordPress 的本地化过程将使用正确的形式。

现在创建一个函数，统计网站上已发布文章的数量，并使用 `printf()` 函数（参见“使用占位符”部分）在句子中打印该值。

```php
<?php
function boj_count_published_posts() {
    /* Count the number of posts. */
    $boj_count_posts = wp_count_posts();

    /* Get the count for the number of posts with a post_status of 'publish'. */
    $count = $boj_count_posts->publish;

    /* Display a sentence, letting the user know how many posts are published. */
    printf( _n(
        'You have published %s post.', 'You have published %s posts.',
        $count,
        'boj-plugin'
    ),
    $count );
}
?>
```

这两个句子在英语中看起来相似，许多开发者可能认为直接使用 “You have published %s post(s).” 更简单。虽然这种方法在某些语言中可行，但在大多数语言中可能行不通。

要了解这种方法为什么行不通，请看法语单词 *journal*。在这种情况下使用 “journal(s)” 不适用，因为 *journal* 的复数形式是 *journaux*。

## _nx() 函数

_nx() 函数是 _n() 和 _x() 翻译函数的组合。它允许区分文本的单数和复数形式，并为文本提供上下文。

在此示例中，你创建一个函数，获取网站的所有文章标签，并列出分配给每个特定标签的文章数量。_nx() 函数为你提供了一种方法，根据每个标签的文章数量显示文本，并为文本的翻译提供上下文。





```php
<?php
function boj_list_post_tag_counts() {
    /* Get all post tags in an alphabetical list. */
    $tags = get_terms( 'post_tag', array( 'orderby' => 'name', 'order' => 'ASC' ) );

    /* Open unordered list. */
    echo '<ul>';

    /* Loop through each post tag and display its post count and name. */
    foreach ( $tags as $tag ) {
        echo '<li>';
        printf(
            _nx(
                '%s post',
                '%s posts',
                $tag->count,
                'post count',
                'boj-plugin'
            ),
            $tag->count
        );
        echo '</li>';
    }
    /* Close unordered list. */
    echo '</ul>';
}
?>
```

## __n_noop() 函数

在某些情况下，你可能拥有不想立即翻译但需要稍后翻译的单数和复数文本形式。当你有大量消息列表，但在变量设置之前不知道显示哪条时，这很有用。

__n_noop() 函数将这些值添加到翻译文件中。与大多数其他翻译函数返回翻译后的字符串不同，它返回一个包含两个值的数组。

假设你创建了两个自定义文章类型（参见第 11 章，“扩展文章”），名为 video 和 music，以便为插件用户提供网站的一些实用功能。你有一些希望翻译的消息，但希望保持代码易于重用且简洁。在以下示例中，你创建一个接受 $post_type 参数的函数。这将根据该参数的值显示相应的消息。

```php
<?php
function boj_count_posts_of_custom_types( $post_type = 'video' ) {
    /* Get a count of all posts of the given post type. */
    $all_posts = wp_count_posts( $post_type );

    /* Get the count of the published posts. */
    $count = $all_posts->publish;

    /* Prepare an array of messages. */
    $boj_messages = array(
	'video' => _n_noop( 'You have %s video.', 'You have %s videos.' ),
	'music' => _n_noop( 'You have %s music file.', 'You have %s music files.' )
    );

    /* Get the message for the custom post type given. */
    $boj_message = $boj_messages[$post_type];

    /* Print the message for the custom post type given and its count. */
    printf( _n(
	$boj_message['singular'],
	$boj_message['plural'],
	$count
    ), $count );
?>
```

该函数使用 __n_noop() 函数构建消息数组，但使用 __n() 函数显示翻译后的消息。这使你只需翻译当前需要的消息，而不是每条消息。

## __nx_noop() 函数

__nx_noop() 结合了 __n_noop() 函数和 _x() 函数，以便为稍后翻译设置文本，并为翻译人员提供文本在插件中使用方式的上下文。它的工作方式与 __n_noop() 相同，即将文本添加到翻译文件中，但在 PHP 中使用时不进行翻译。

在之前显示按类型发布文章数量的示例基础上，你可以使用 __nx_noop() 函数添加上下文。

```php
<?php
function boj_count_posts_of_custom_types( $post_type = 'video' ) {
	/* Get a count of all posts of the given post type. */
	$all_posts = wp_count_posts( $post_type );

	/* Get the count of the published posts. */
	$count = $all_posts->publish;

	/* Prepare an array of messages. */
	$boj_messages = array(
		'video' => __nx_noop(
			'%s video',
			'%s videos',
			'post count'
		),
		'music' => __nx_noop(
			'%s music file',
			'%s music files',
			'post count'
		)
	);

	/* Get the message for the custom post type given. */
	$boj_message = $boj_messages[$post_type];

	/* Print the message for the custom post type given and its count. */
	printf( _n(
		$boj_message['singular'],
		$boj_message['plural'],
		$count
	), $count );
}
?>
```

## 使用占位符

你可能注意到之前示例中使用了 %s 和 $1$s 等符号。这些是变量的占位符。占位符很有用，因为它们使你能够翻译字符串而无需将其拆分。

WordPress 的翻译函数无法自行输出占位符。占位符仅存在于翻译人员在其翻译文件中正确放置文本的目的。占位符必须在 PHP 中转换为给定变量。

`printf()` 和 `sprintf()` PHP 函数在使用占位符时非常有用。这两个函数都可以用给定变量替换占位符。使用 `printf()` 将文本打印到屏幕，使用 `sprintf()` 返回文本。每个函数都将第一个参数 `$text` 作为输入，即你要翻译的文本。两者随后都可以接收任意数量的额外参数，这些参数代表 `$text` 变量中的占位符。

现在看一个在英语中可行但在许多其他语言中会出问题的翻译句子示例。

```php
<?php
function boj_display_blog_name() {
    _e( 'The name of your blog is ', 'boj-plugin' );
    echo get_bloginfo( 'name' );
    _e( '.', 'boj-plugin' );
}
?>
```

虽然该函数中的文本已国际化，但其方式不易于翻译。这就是占位符的用武之地。它们使你能够在文本中设置变量，并将其保持为一个句子。

现在以一种更易于翻译人员翻译的方式重写该函数。使用 `printf()` 将句子打印到屏幕并转换占位符。

```php
<?php
function boj_display_blog_name() {
    printf(
        __( 'The name of your blog is %s.', 'boj-plugin' ),
        get_bloginfo( 'name' )
    );
}
?>
```

现在创建一个使用 sprintf() 函数以句子形式返回网站标语的函数。

```php
<?php
function boj_get_blog_tagline() {
    return sprintf(
        __( 'The tagline of your site is %s.', 'boj-plugin' ),
        get_bloginfo( 'description' )
    );
}
?>
```

有时你需要在一个文本字符串中使用多个占位符。幸运的是，printf() 和 sprintf() 都能很好地处理这种情况。这里的大区别是，你不应该使用 %s。最好使用带编号的占位符，因为其他语言中的单词顺序可能与你自己的不同。

在以下示例中，你使用多个占位符来显示一个句子，该句子取决于博客上发布的文章数量，以及博客标题。

```php
<?php
function boj_display_blog_name_and_post_count() {
    /* Get the number of posts. */
    $count_posts = wp_count_posts();

    /* Get the number of published posts. */
    $count = $count_posts->publish;

    /* Get the site name. */
    $site_name = get_bloginfo( 'name' );

    /* Display a sentence based on the number of posts published. */
    printf(
        _n(
            'There is %1$s post published on %2$s.',
            'There are %1$s posts published on %2$s.',
            $count,
            'boj-plugin'
        ),
        $count, $site_name
    );
}
?>
```

在示例函数中，`%1$s` 占位符代表 `$count` 变量，该变量返回已发布文章的数量。`%2$s` 占位符代表 `$site_name` 的值，该值已设置为网站名称。

## 国际化 JavaScript

某些插件需要 JavaScript 才能正常运行（参见第 12 章，“JavaScript 和 AJAX”）。因为 WordPress 中的国际化函数是用 PHP 编写的，所以你无法在 JavaScript 文件中使用它们。这使得翻译变得稍微困难一些，但并非不可能。

WordPress 提供了一个名为 `wp_localize_script()` 的函数，使你能够将翻译后的文本传递给外部文件。然后你可以在 JavaScript 中使用翻译后的字符串。看看这个函数的样子。

```php
<?php
wp_localize_script( $handle, $object_name, $l10n );
?>
```

- $handle 必须与已使用 WordPress 注册的脚本的 `$handle` 参数匹配（参见第 12 章）。

- $object_name 是代表此翻译集的唯一标识符。

- $l10n 是一个翻译数组，带有命名键，每个键的值为单个翻译后的字符串。

要了解这一切如何结合在一起，你需要创建一个使用 JavaScript 的插件。这里使用一个简单的脚本。要深入了解使用 JavaScript 的过程，请阅读第 12 章中的详细说明。你的插件将在网站页脚添加两个输入按钮。单击任一按钮时，将显示一条翻译后的消息。

第一步是创建一个名为 `boj-alert-box` 的新插件文件夹，并在此文件夹中放置一个名为 `boj-alert-box.php` 的新 PHP 文件。在 `boj-alert-box.php` 文件中，添加插件信息（第 2 章，“插件基础”）。

```php
<?php
/**
 * Plugin Name: BOJ Alert Box
 * Plugin URI: http://example.com
 * Description: A plugin example that places two input buttons in the blog footer
 * that when clicked display an alert box.
 * Version: 0.1
 * Author: WROX
 * Author URI: http://wrox.com
 */
```

接下来，你需要按“为翻译做好插件准备”部分所述加载翻译。





/* Add the translation function after the plugins loaded hook. */
add_action( 'plugins_loaded', 'boj_alert_box_load_translation' );

/**
 * Loads a translation file if the page being viewed isn't in the admin.
 *
 * @since 0.1
 */
function boj_alert_box_load_translation() {
	/* If we're not in the admin, load any translation of our plugin. */
	if ( ! is_admin() )
		load_plugin_textdomain( 'boj-alert-box', false, 'boj-alert-box/languages' );
}

Code snippet boj-alert-box.php

此时，您需要使用`wp_enqueue_script()`函数加载脚本。调用该函数后，可以使用`wp_localize_script()`函数对脚本进行本地化。重要的是，此函数必须在脚本注册后调用，因为`$handle`变量必须已设置。

/* Add our script function to the print scripts action. */
add_action( 'wp_print_scripts', 'boj_alert_box_load_script' );

/**
 * Loads the alert box script and localizes text strings that need translation.
 *
 * @since 0.1
 */
function boj_alert_box_load_script() {
	/* If we're in the WordPress admin, don't go any farther. */
	if ( is_admin() )
		return;

	/* Get script path and file name. */
	$script = trailingslashit( plugins_url( 'boj-alert-box' ) ) .
		'boj-alert-box-script.js';

	/* Enqueue our script for use. */
	wp_enqueue_script( 'boj-alert-box', $script, false, 0.1 );

	/* Localize text strings used in the JavaScript file. */
	wp_localize_script( 'boj-alert-box', 'boj_alert_box_i10n', array(
		'boj_box_1' => __( 'Alert boxes are annoying!', 'boj-alert-box' ),
		'boj_box_2' => __( 'They are really annoying!', 'boj-alert-box' ),
	) );
}

Code snippet boj-alert-box.php

现在，您可以在网站页脚添加几个有趣的输入按钮。请注意使用本章前面介绍的`esc_attr__()`函数来翻译和转义按钮的value属性。

/* Add our alert box buttons to the site footer. */
add_action( 'wp_footer', 'boj_alert_box_display_buttons' );

/**
 * Displays two input buttons with a paragraph. Each button has an onClick()
 * event that loads a JavaScript alert box.
 *
 * @since 0.1
 */
function boj_alert_box_display_buttons() {
    /* Get the HTML for the first input button. */
    $boj_alert_box_buttons = '<input type="button" onclick="boj_show_alert_box_1()"'
        . 'value="'. esc_attr__( 'Press me!', 'boj-alert-box' ) . '" />';

    /* Get the HTML for the second input button. */
    $boj_alert_box_buttons .= '<input type="button" onclick="boj_show_alert_box_2()"'
        . 'value="'. esc_attr__( 'Now press me!', 'boj-alert-box' ) . '" />';

    /* Wrap the buttons in a paragraph tag. */
    echo '<p>' . $boj_alert_box_buttons . '</p>';
}
?>

Code snippet boj-alert-box.php

您的插件PHP文件已完成。现在需要将名为`boj-alert-box-script.js`的JavaScript文件添加到插件文件夹中。创建后，您可以添加两个函数来在屏幕上显示警告框。在`boj-alert-box-script.js`文件中，添加JavaScript代码。

![](img/faa0d738571cb7845db4182d73d9a51c_133_0.png)

/**
 * Displays an alert box with our first translated message when called.
 */
function boj_show_alert_box_1() {
    alert( boj_alert_box_l10n.boj_box_1 );
}

/**
 * Displays an alert box with our second translated message when called.
 */
function boj_show_alert_box_2() {
    alert( boj_alert_box_l10n.boj_box_2 );
}

Code snippet boj-alert-box-script.js

由于您正在处理多个文件，可能很难看出这些文件如何相互交互。

`wp_localize_script()`调用中最重要的两个参数是`$object_name`和`$l10n`参数。在示例插件中，您将`$object_name`专门设置为`boj_alert_box_l10n`，将`$l10n`设置为键/值对数组。

在JavaScript文件中需要翻译时，您使用了`$object_name.$l10n[$key]`。在第一个警告框的JavaScript函数中，这看起来如下：

alert( boj_alert_box_l10n.boj_box_2 );

## 创建翻译文件

现在，您已经完成了插件中文本字符串国际化的所有艰苦工作，还有一个步骤需要完成。此步骤所需的工作量比之前的步骤少得多。您需要创建一个默认翻译文件，以启动潜在翻译人员的翻译过程。

为了直观地了解此过程的工作原理，您可以使用“国际化JavaScript”部分中的BOJ Alert Box插件进行操作。

### MO文件和PO文件

当翻译人员为您的插件创建翻译时，他们使用您的插件的POT文件来创建两个文件：`boj-alert-box-<locale>.mo`和`boj-alert-box-<locale>.po`。

`boj-alert-box`是插件中翻译函数使用的`$domain`参数。`$locale`是表示语言和地区方言的变量。例如，WordPress使用`en_US`作为其默认语言。`en`表示英语，`US`表示地区。

PO文件是翻译工具使用的文件，用于提供人类可读的文本。翻译人员使用此文件来提供翻译。运行插件的翻译不需要PO文件，但将其与插件下载一起打包总是不错的，以便其他用户可以根据需要更新任何文本。

MO文件是从完成的翻译中创建的。WordPress使用它来翻译插件中的国际化文本字符串。

WordPress用户在其`wp-config.php`文件中设置区域设置。这告诉WordPress查找带有该区域设置的任何翻译并加载它们。如果用户将区域设置设置为`fr_FR`（法语），WordPress将加载名为`boj-alert-box-fr_FR.mo`的文件（如果存在于您的插件中）。

### 翻译工具

Web上有许多开源且免费下载的翻译工具。这里没有详细介绍每种工具，因为它们都有不同的创建翻译的方式。但是，有一份WordPress支持的翻译工具列表。

可用的翻译工具如下：

- Poedit: http://poedit.net
- GlotPress: http://glotpress.org
- Launchpad: https://translations.launchpad.net
- Pootle: http://pootle.locamotion.org
- KBabel: http://i18n.kde.org
- GNU Gettext: http://gnu.org/software/gettext

对插件开发人员来说，最常用的工具之一是Poedit。它具有简单的点击式界面，使开发人员能够从其插件创建POT文件。

GlotPress是WordPress项目背后的人们开发的一种新的基于Web的工具，旨在使个人或团队能够进行软件翻译工作。它目前正在用于促进WordPress软件在http://translate.wordpress.org上的翻译过程。

### 如何创建POT文件

使用“翻译工具”部分中的Poedit，您可以创建POT文件。您只需输入少量信息，Poedit就会为您完成其余工作。

1. 在主菜单中单击“文件”。
2. 单击“新建目录”。将出现带有三个选项卡的“设置”框，如图5-1所示。
3. 在“项目信息”选项卡中，填写与您的插件相关的输入框，将“字符集”框保留为UTF-8。
4. 在“路径”选项卡中，将“基础路径”更改为../，如果您将翻译放在插件的languages文件夹中，则添加额外路径.。否则，保留默认设置。
5. 在“关键字”选项卡中，将本章“输出和返回字符串”部分中的每个函数名作为新关键字输入。例如，输入esc_attr_e()作为esc_attr_e。
6. 单击“确定”以保存POT文件设置。
7. 将文件另存为插件languages文件夹中的plugin-name.pot。例如，BOJ Alert Box插件将为boj-alert-box.pot。

![](img/faa0d738571cb7845db4182d73d9a51c_135_0.png)

完成此过程后，Poedit会将您的POT文件与插件同步，您就完成了为翻译准备插件的过程。

## 存储翻译文件的位置

许多插件将翻译文件添加到插件文件夹的顶级目录中。虽然使用此方法翻译可以正常工作，但会变得有些混乱，不推荐这样做。如果您的插件有许多其他文件，采用此方法可能会变得过于杂乱。

为了建立最整洁、最有条理的系统，请在插件文件夹中创建一个名为`languages`的额外目录。发布插件时，您可以将默认翻译文件存储在此文件夹中。当翻译人员向您发送插件的翻译文件时，您只需将这些文件放入`languages`文件夹。请务必添加您提供的翻译的PO文件（供翻译人员使用）和MO文件（供WordPress使用）。

## 摘要

本章最大的启示是，世界各地的人们都在使用WordPress。要拥有一个可供下载的优秀插件，为其做好翻译准备至关重要。这可以使您的插件与成千上万未进行国际化的插件区分开来。在开始将本章的工具付诸实践后，您会发现让插件更强大并围绕您的工作建立更大社区是多么容易。





## 插件安全

### 本章内容

- 了解什么是安全
- 学习识别代码中的薄弱环节
- 防止 XSS 或 CSRF 等恶意攻击
- 检查用户权限
- 验证和净化数据
- 格式化健壮安全的 SQL 查询
- 牢记良好实践

在计算机语言中，“安全”通常指代令人生畏的流行词，例如跨站脚本（XSS）、跨站请求伪造（CSRF）、SQL 注入、权限提升、漏洞和安全缺陷。

你害怕了吗？

你应该感到害怕，因为这些是真实威胁，而且正如你将读到的，针对粗糙代码执行这些攻击轻而易举。但随后，你也不应该害怕，因为幸运的是，WordPress 自带了你所需的所有工具，让你的代码安全可靠。

## 保障插件安全

脆弱的代码可能会被滥用，最终危及你的服务器安全，或获取关于你或你用户的其他隐藏数据。这是最坏的情况。

但在让网络海盗在你的文件和目录中横行之前，脆弱的代码首先会无法确保诚实用户输入的数据有效且干净。正如你在本章中所见，编写不良的表单例如可能会截断用户输入，从而处理部分内容。

## 保障插件安全的含义

使你的插件安全是处理漏洞以及数据完整性和可靠性。它既包括防止恶意攻击，也包括确保合法使用不会产生意外行为。

## 保障插件安全不是的含义

在 WordPress 环境中，保障插件安全并非一项困难任务，也不麻烦或耗时：WordPress 实现了多个函数来解决各种潜在问题。

## 用户权限

你可能已经注意到：当你以非管理员用户身份登录，并尝试访问 WordPress 博客的管理页面时，可能会看到一条消息，指出你没有足够的权限，如图 6-1 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_139_0.png)

为了确保特定操作（例如管理插件或更改站点选项）仅限于拥有特定权限的人群，换句话说，为了阻止权限提升攻击，WordPress 大量使用名为 current_user_can() 的函数。当然，你也可以并且应该在插件中使用此函数。

## 如何检查 current_user_can()

current_user_can() 的用法很简单：在执行敏感操作之前，要么检查用户是否具有某个能力或角色，要么显示一条有意义的消息并终止。例如：

```php
<?php
// Capability:
if ( !current_user_can( 'install_plugins' ) )
    wp_die( 'Insufficient permissions' );

// Role:
if ( !current_user_can( 'editor' ) )
    wp_die( 'You cannot edit this setting' );
?>
```

你可以使用默认角色和功能，也可以创建自定义角色和功能。你将在第 8 章中学习如何做到这一点，该章专门介绍用户管理。

## 不要过早检查

函数 current_user_can() 依赖于 get_currentuserinfo()，它有一个特性：它是一个可插拔函数。可插拔函数可以被插件替换：它们位于文件 wp-includes/pluggable.php 中，该文件在活动插件之后加载。

由于这个特性，你无法在插件加载时检查用户权限，而是需要等到 WordPress 完全启动并实例化后（例如在 'init' 动作之后）。

例如，想象一个插件，当你将 ?debug=1 追加到博客的任何 URL 时，它会输出调试信息，但仅当用户是管理员时。

这里的调试输出函数会打印 WordPress 运行的所有 SQL 查询，前提是常量 SAVEQUERIES 设置为 true：

```php
<?php
// Print debug information
function boj_debug_output() {
    global $wpdb;
    echo '<pre>';
    print_r($wpdb->queries);
    echo '</pre>';
}
?>
```

那么，如何使此函数依赖于查询参数 debug=1 呢？

最糟糕的做法如下：

```php
<?php
if ( isset( $_GET['debug'] ) )
    boj_debug_output();
?>
```

这是不良实践，因为调试信息可能会泄露物理路径或表名等敏感信息，并且使用这种条件测试，任何人只需在站点的任何 URL 中添加 ?debug=1 就能看到它们。

因为你想将调试数据限制在博客管理员，所以你需要编写一个更高级的条件：

```php
<?php
if ( isset( $_GET['debug'] ) && current_user_can( 'manage_options' ) )
    boj_debug_output();
?>
```

但这行不通：请记住，当插件加载且服务器解析和编译其代码时，可插拔函数尚未加载到内存中。你需要做的是将此检查挂钩到仅在所有内容加载后才发生的动作上。以下是完整的插件：

```php
<?php
/**
Plugin Name: Simple Debug
Plugin URI: http://example.com/
Description: Append ?debug=1 to display debug info if you are an admin
Author: WROX
Author URI: http://wrox.com
*/

add_action( 'init', 'boj_debug_check' );

function boj_debug_check() {
    if ( isset( $_GET['debug'] ) && current_user_can( 'manage_options' ) ) {
        if ( !defined( 'SAVEQUERIES' ) )
            define( 'SAVEQUERIES', true );
        add_action( 'wp_footer', 'boj_debug_output' );
    }
}

// Print debug information
function boj_debug_output() {
    global $wpdb;
    echo '<pre>';
    print_r($wpdb->queries);
    echo '</pre>';
}
?>
```

代码片段 plugin-simple-debug.php

> 在你的插件中，始终将函数调用挂钩到适当的动作，例如 'init' 或 'plugins_loaded'。这样你可以确保所有 WordPress 函数都已声明，并且你的函数不会被过早触发。

## 随机数（Nonce）

在前面关于用户权限的章节中，你学习了如何在人们执行操作之前检查他们是否有权限，这样做可以保护他们的博客免受非特权用户的影响。但你还需要保护用户免受……他们自己的伤害。

## 权限与意图

当你登录到 WordPress 安装时，你可以点击执行各种操作的链接，例如删除文章、更新插件设置或创建分类。在继续之前，所有这些操作都应该使用 current_user_can() 函数验证你是否已登录并拥有足够权限。它们验证你拥有权限。

现在想象有人恶意构造一个链接，用于删除你博客上的文章。当然，他们自己无法使用，因为他们在你的博客上没有管理员账户，因此没有权限。但如果他们诱骗你点击这个链接呢？因为你已登录，该操作就会发生，文章就会被删除。你有权限，但没有意图。恶意用户刚刚完成了一次跨站请求伪造，即 CSRF。

> 诱骗人们在其自己的网站上点击链接轻而易举。例如，使用 bit.ly 等 URL 缩短服务隐藏链接，并通过即时通讯分享，附带一条引人注目的消息，例如“看看这张图片，很有趣！”在 Twitter 和 Facebook 的时代，CSRF 攻击层出不穷。

当然，WordPress 内置了解决方案来防止这些攻击。

## 什么是 Nonce？

在计算机语言中，nonce 或加密 nonce 是“仅使用一次的数字”的缩写。在 WordPress 中，它是一个短且看似随机的字符串，类似于密码，特定于以下内容：

- 一个 WordPress 用户
- 一个操作（删除、更新、保存等）
- 一个对象（一篇文章、一个链接、一个插件设置等）
- 一个 24 小时的时间范围

例如，你 WordPress 博客中删除文章 #43 的链接可能类似于 http://example.com/wp-admin/post.php?post=43&action=trash&_wpnonce=83a08fcbc2。这里的 nonce 83a08fcbc2 仅在 24 小时内有效，且仅当由你使用并且仅用于删除文章 #43 时才有效。当你点击该链接时，WordPress 会验证该 nonce 是否符合所有这些规范，然后才实际删除该链接。

更重要的是，恶意用户无法猜测 nonce，加载没有正确 nonce 的链接将无法进行，如图 6-2 所示，该图显示了在不知道有效 nonce 的情况下尝试激活插件的结果。

![](img/faa0d738571cb7845db4182d73d9a51c_142_0.png)

图 6-2





## 如何创建和验证随机数

WordPress 使用两个不同的函数在表单中、作为隐藏字段或在 URL 中作为 GET 参数创建随机数。

要熟悉随机数，你可以编写一个有用的插件来增强 WordPress 原生标签管理功能。该插件识别未在任何文章中使用的文章标签，并允许你重命名或删除它们。将此插件命名为“未使用的标签”（Unused Tags），并使用前缀 boj_utags。

### 创建 URL 随机数

要创建并向 URL 添加随机数，就像之前删除文章的链接示例一样，使用函数 wp_nonce_url()，如下所示：

```php
<?php
$url = wp_nonce_url( $url, $action );
?>
```

第一个参数 $url 是你想在查询字符串中追加随机数的 URL 地址字符串。Unused Tags 插件中用于删除链接的链接形式为 http://example.com/wp-admin/edit.php?page=boj_utags&boj_action=deletes&id=6；在此 URL 中，请注意参数 boj_action 和标签 ID。

第二个参数 $action 是用于使随机数特定于一个操作和一个对象的字符串。你想用随机数保护的链接与操作“删除”和标签 ID 6 相关联，因此 $action 参数可以是 'boj_utags-delete_tag6'。

> 随机数操作可以是任何字符串，但为了使其对你的插件和一个对象上的一个操作（除了当前用户和 24 小时窗口）保持唯一，最好遵循 plugin-action_object 模型。

总而言之，在你的插件中，给定标签 ID $id，生成删除此标签的受随机数保护的 URL 的代码如下：

```php
<?php
$delete_url = add_query_arg( array( 'boj_action' => 'delete', 'id' => $id ) );
$nonce_url = wp_nonce_url( $delete_url, 'boj_utags-delete_tag' . $id );
?>
<a href="<?php echo $nonce_url; ?>">delete</a> this tag
```

要构建删除链接，你使用了方便的函数 add_query_arg()，它将数组参数中定义的查询参数添加到当前 URL。换句话说，它添加 ?boj_action=delete&id=6，或者如果当前 URL 已经有查询字符串，则添加 &boj_action=delete&id=6。

### 创建表单随机数

随机数也保护表单，使用函数 `wp_nonce_field()`。此函数需要一个字符串参数，即随机数操作 `plugin-action_object`。

给定文章标签的 `$name` 和 `$id`，允许重命名它的适当表单如下：

```html
<form action="" method="post">
    <?php wp_nonce_field( 'boj_utags-rename_tag', $id ); ?>
    <input type="hidden" name="boj_action" value="rename" />
    <input type="hidden" name="id" value="<?php echo $id; ?>" />
    <input type="text" name="name" value="<?php echo esc_attr($name); ?>" />
    <input type="submit" value="Rename" />
</form>
```

请注意，你在此处使用了名为 `esc_attr()` 的新函数：它用于确保，如果 `$name` 包含引号，则不会破坏显示和表单。你将在下一节关于数据清理的内容中了解所有相关知识。

### 验证随机数

向 URL 或表单添加随机数只是工作的第一部分：在另一端，执行预期操作的函数需要先验证随机数是否有效且与该操作相关联。

你使用的函数名为 `check_admin_referer()`：它对随机数进行身份验证，如果有效则静默不做任何操作，或者显示“您确定吗”错误屏幕并终止，如图 6-2 所示。此函数必须在任何输出发送到屏幕之前调用。

在你的插件中，诸如操作或标签 ID 等参数要么通过 GET（URL 查询字符串）传递，要么通过 POST（提交的表单）传递：与其检查两个数组 `$_GET` 和 `$_POST`，不如直接检查 `$_REQUEST` 以获取参数值。

检查随机数然后重命名或删除文章标签的完整代码块如下：

```php
<?php
if ( !current_user_can( 'manage_options' ) )
    wp_die( 'Insufficient privileges!' );

$id = $_REQUEST['id'];
$action = $_REQUEST['boj_action'];

check_admin_referer( 'boj_utags-'.$action.'_tag'.$id );

switch ( $action ) {
    case 'rename':
        $newtag = array( 'name' => $_POST['name'], 'slug' => $_POST['name'] );
        wp_update_term( $id, 'post_tag', $newtag );
        break;
    case 'delete':
        wp_delete_term( $id, 'post_tag' );
        break;
}
?>
```

请注意，你首先检查用户权限：随机数检查用户的意图，但你仍然需要验证他们的权限。

### 总结：完整的“未使用的标签”插件

要使插件完全可操作，你现在需要一个适当的插件标头、一个带有菜单新条目的完整管理页面，当然还有列出未使用标签的函数。

![](img/faa0d738571cb7845db4182d73d9a51c_145_0.png)

```php
<?php
/**
* Plugin Name: Unused Tags
* Plugin URI: http://example.com/
* Description: Find unused tags and rename or delete them
* Author: WROX
* Author URI: http://wrox.com
*/
// Add an entry for our option page to the Posts menu
add_action('admin_menu', 'boj_utags_add_page');
function boj_utags_add_page() {
    add_posts_page( 'Unused Tags', 'Unused Tags', 'manage_options',
        'boj_utags', 'boj_utags_option_page' );
}
// Catch any boj_utags parameter in query string
add_action( 'admin_init', 'boj_utags_do_action' );
// Proceed to requested boj_utags action if applicable
function boj_utags_do_action() {
    if ( !isset( $_REQUEST['boj_utags-action'] ) )
        return;
    if ( !current_user_can( 'manage_options' ) )
        wp_die( 'Insufficient privileges!' );
    $id = $_REQUEST['id'];
    $action = $_REQUEST['boj_action'];
    if ( $action == 'done' ) {
        add_action( 'admin_notices', 'boj_utags_message' );
        return;
    }
    check_admin_referer( 'boj_utags-' . $action . '_tag.' . $id );
    switch( $action ) {
        case 'rename':
            $newtag = array( 'name' => $_POST['name'], 'slug' => $_POST['name'] );
            wp_update_term( $id, 'post_tag', $newtag );
            break;
        case 'delete':
            wp_delete_term( $id, 'post_tag' );
            break;
    }

    wp_redirect( add_query_arg( array( 'boj_action' => 'done' ) ) );
}

// Admin notice
function boj_utags_message() {
    echo '<div class="updated"><p>Action completed</p></div>';
}

// Draw the tag management page
function boj_utags_option_page() {
    ?>
    <div class="wrap">
    <h2><?php screen_icon(); ?></h2>
    <h2>Unused Tags</h2>

    <?php

    if ( $tags = boj_utags_find_orphans() ) :

    echo '<p>You currently have ' . count( $tags ) . ' unused tags:</p>';
    echo '<ol>';

    foreach( $tags as $tag ) {
        $id = $tag->term_id;
        $name = esc_attr( $tag->name );

        $delete_url = add_query_arg( array( 'boj_action' => 'delete', 'id' => $id ) );
        $nonced_url = wp_nonce_url( $delete_url, 'boj_utags-delete_tag' . $id );
        ?>
        <li>
        <form action="" method="post">
        <?php wp_nonce_field( 'boj_utags-rename_tag', $id ); ?>
        <input type="hidden" name="boj_action" value="rename" />
        <input type="hidden" name="id" value="<?php echo $id; ?>" />
        <input type="text" name="name" value="<?php echo $name; ?>" />
        <input type="submit" value="Rename" /> or
        <a href="<?php echo $nonced_url; ?>">delete</a> this tag
        </form>
        </li>
        <?php
    }

    else: ?>
    <p>You have no unused tags.</p>
    <?php endif; ?>

    </ol>
    </div>
```

```php
<?php
}
// Find unused tags, return them in an array
function boj_utags_find_orphans() {
    global $wpdb;

    $sql = "SELECT terms.term_id, terms.name FROM {$wpdb->terms} terms
            INNER JOIN {$wpdb->term_taxonomy} taxo
            ON terms.term_id=taxo.term_id
            WHERE taxo.taxonomy = 'post_tag'
            AND taxo.count=0";

    return $wpdb->get_results( $sql );
}
?>
```

代码片段 plugin-unused-tags.php

复制或下载此插件，激活它，你可以在文章菜单下访问一个类似图 6-3 的新页面：

![](img/faa0d738571cb7845db4182d73d9a51c_147_0.png)

图 6-3

在此插件中发现更多良好实践：

- 1. 函数 `boj_utags_do_action()` 检查查询字符串或 POST 数据中是否存在 `boj_action` 参数，并挂钩到操作 `admin_init`。这样一来，插件仅在用户位于管理区域时才会实际执行操作。在查看公共部分（博客本身）时，不会触发任何事件。由于插件很简单，这里的收益微乎其微，但将此技术应用于复杂插件确实能加快执行速度。





- 2. 当标签被删除或重命名时，插件会将用户重定向到当前页面，并附加查询参数“boj_action=done”。这样做可以防止用户意外重新加载页面并重新提交数据时发生任何不必要的重复操作。该函数挂钩到‘admin_notices’以显示一条信息性消息。

## Ajax 脚本中的 Nonces

Ajax 脚本是一种特殊的 JavaScript，可在不重新加载整个页面的情况下更新浏览器屏幕的一部分。Ajax 脚本可以由表单或链接组成，因此同样需要使用 nonces 进行保护。

您将在第 12 章“JavaScript 和 Ajax”中学习如何添加此类 nonces，该章完全关于 JavaScript 和 Ajax。

## 数据验证和清理

如您在本章介绍中所读，数据过滤的黄金法则是：除非能证明数据有效，否则应视为所有数据无效。换句话说，现在是保持一些健康怀疑和一点受欢迎的偏执的好时机。

在本实用章节中，您将了解数据过滤为什么重要，如何验证和清理 WordPress 插件处理的各种数据类型（原始文本字符串、电子邮件、整数等），以及哪些 WordPress 内置函数可以帮助您完成此操作。

### 数据验证和清理的必要性

请看下面几行看起来简单无害的 HTML 和 PHP 代码：

![](img/faa0d738571cb7845db4182d73d9a51c_148_0.png)

```php
<?php $name = $_POST['fullname']; ?>
<form action="" method="POST">
    Full name:
    <input type="text" name="fullname" value="<?php echo $name; ?>" />
    <input type="submit" value="Save" />
</form>
```

代码片段 bad_form.php

这个最小表单只有一个字段，名为 fullname，预填了之前输入的任何值。为便于日后引用，将此表单命名为 Bad Form。

例如，如果您将全名输入为 Ozh RICHARD 并按 Save，该表单看起来一切正常（参见图 6-4）。

![](img/faa0d738571cb7845db4182d73d9a51c_148_1.png)

### 图 6-4

那么，这样一个简单的表单可能出什么问题呢？

这里的潜在问题是输入未经过验证，输出未经过清理。换句话说，请考虑以下情况：

- 脚本不会确保输入的字符串实际上看起来像一个全名。
- 脚本不会确保输入的字符串可以在不破坏表单的情况下打印出来。

为了说明这种微不足道的安全缺陷，请输入以下全名并查看结果（参见图 6-5）：

![](img/faa0d738571cb7845db4182d73d9a51c_149_0.png)

### 图 6-5

- 1. 名义上的输入：Oz'h 'Funny Guy' RICHARD
- 2. 恶意输入：Oz'h /></Password:<input name="password" value="123456"
- 3. 恶意输入：Oz'h <script>alert('XSS');</script>

刚刚发生了什么？

情况 1 是一个合法、非恶意但会破坏表单的示例：虽然输入的数据是有效的全名，但输出时缺乏清理会导致引号破坏输入字段。在这种情况下，正确的渲染表单的方式应该是将这些引号转换为 HTML 实体。

在情况 2 中，用户已经投身黑暗面，并故意试图利用表单。同样，引号破坏了输入字段，因此输出显示了另一个字段，如果用户再次按 Save，该字段将被实际提交。输出不仅未经过清理（在打印字段值之前对引号进行编码），而且输入也是可见的，本应首先进行验证，例如删除所有非字母数字字符并剥离 HTML 标签。

情况 3 是同一原理的变体：用户不是向表单添加任意内容，而是在此注入 JavaScript，例如，可以从您的网站获取会话 cookie 值并将其发送到另一个网站。

第三种情况是跨站脚本（Cross Site Scripting，或 XSS）的示例：Web 应用程序中的一种漏洞，允许恶意攻击者将客户端脚本注入到其他用户查看的网页中。通过 XSS，攻击者可以获得对敏感页面内容、会话 cookie 以及浏览器代表用户维护的各种其他信息的提升访问权限。

这些示例表明，缺乏数据验证措施，最好的结果是数据损坏，最坏的结果是利用 Web 应用程序中的安全漏洞。

> 在输出时，您必须在将内容发送到用户的浏览器屏幕之前对其进行清理。在输入时，您必须验证数据（确保其有效）或清理数据（修复它以使其有效）。

### 最佳实践：识别潜在受污染的数据

假设您正在编写一个插件，其界面要求用户输入年龄，并在红色、绿色或蓝色之间选择一种颜色。

请考虑以下代码片段：

```php
<?php
$clean = array();
// Age: positive integer only
$clean['age'] = absint( $_POST['age'] );
// Color: red, green or blue only
switch( $_POST['color'] ) {
    case 'red':
    case 'green':
    case 'blue':
        $clean['color'] = $_POST['color'];
        break;
}
?>
```

请注意，此验证片段使用了一个名为 $clean 的数组。这说明了一种良好实践，可以帮助开发者识别数据是否可能不干净或可以被视为安全。由于您无法确定提交的数组 $_POST 包含什么，因此不要对其进行验证。相反，请选择其中预期的部分。

此片段还介绍了一个 WordPress 函数，它是 PHP 函数 intval() 和 abs() 的方便封装，用于返回正整数。

> 您绝不应该验证数据并将其留在 $_POST、$_GET 或 $_REQUEST 中，因为开发者始终对这些超全局数组中的数据保持怀疑态度非常重要。

在此片段开头初始化变量（例如 $clean）是另一种良好实践，因为它确保验证过程的结果仅包含您预期的内容。

使用 PHP 的 error_reporting 并将 WordPress 常量 WP_DEBUG 设置为 true 可以帮助强制初始化变量，因为引用未定义的变量会在屏幕上生成通知。有关调试的更多详细信息，请参见第 16 章。

前一个片段仅验证数据：如果用户输入有效则接受，否则忽略。它不清理或“修复”输入：如果提交了错误数据（例如用户输入字符串而不是年龄），则生成的数组 $clean 会简单地忽略该项。

您可以编写类似的代码块来清理数据，而不仅仅是验证它：

```php
<?php
$clean = array();
// Age: positive integer only
$clean['age'] = absint( $_POST['age'] );
// Color: red, green or blue only. Default is blue.
switch ( $_POST['color'] ) {
    case 'red':
    case 'green':
        $clean['color'] = $_POST['color'];
        break;
    case 'blue':
    default:
        $clean['color'] = 'blue';
        break;
}
?>
```

现在，如果用户输入无效年龄（例如 abc），结果将为 0。如果他们输入无效颜色（例如紫色），结果将为蓝色，因为 default 语句。

此处应用的验证哲学称为白名单：您只接受来自有限已知可信值列表的数据。相反，拒绝来自有限不受信任值列表的数据称为黑名单，这很少是个好主意。白名单并非总是可行，但只要您能强制执行此策略，就应该这样做。

### 验证还是清理输入？

是要验证还是清理用户输入是一个设计决策，主要取决于预期的数据类型。想象一个包含用于接收整数（例如年龄）的字段、电子邮件地址以及一段较长的原始文本（不含 HTML 标签，例如简短个人简介）的表单。

在决定是仅验证还是同时清理数据之前，首先要考虑的是仅验证并拒绝提交的无效数据可能带来的不便：

- 在年龄字段中，用户需要重新输入一个简单的整数。这没什么大不了的，很快就能完成。
- 在个人简介字段中，如果用户使用了 HTML 标签导致整段文本被忽略，那么重新开始并重写可能会非常麻烦。在这里，清理输入（剥离 HTML 标签）可能更合理。

第二个需要考虑的决定性因素是您解释和猜测清理后值会是什么的能力：

- 如果用户在年龄字段中输入 ABC，那意味着什么吗？您无法在此处清理，因为无法从无效信息中推断出有效数据可能是什么。您的唯一选择是验证并忽略不可接受的数据。





- 相反，如果用户在个人简介字段中输入未经授权的 HTML 标签，你可以剔除 HTML 标签，并提出接近用户想要输入内容的有效净化数据。

- 如果个人简介页面上发布了外观略显奇怪或格式不佳的个人简介，这可能不是一起严重事件（显然，假设用户稍后可以编辑和修改它）。

- 如果用户输入了无效的电子邮件（例如 joe@oe.co.uk），而你向净化后但仍无效的 joe@oe.co.uk 发送确认电子邮件，用户将永远收不到。更好的做法是仅验证电子邮件字段，从而拒绝无效数据并要求用户重新输入。

## 验证和净化手册

你现在学习如何验证和净化各种类型的数据，以及 WordPress 中存在哪些可用于此目的的函数。

### 整数

大多数情况下，PHP 函数（如 `intval()` 或 `is_int()`）可以完成这项工作：

```php
<?php
$data = 43;

// validate integers
return( intval( $data ) == $data );

// sanitize integers
return intval( $data );
?>
```

WordPress 的函数 `absint()` 在你需要正整数（例如年龄）时也适用。

你可能遇到的潜在问题是处理大数字时：32 位系统的有符号整数最大范围为 -2147483648 到 2147483647。例如，在这样的系统上，`intval('10000000000000000000')` 将返回 2147483647。同样，64 位系统的最大有符号整数值为 9223372036854775807。

如果你必须处理大数字，最好的办法是将数据视为字符串而不是整数，并确保它仅由数字组成：

```php
<?php
$num = '10000000000000000000';

// Validate large integers
return ctype_digit( $num );
?>
```

请注意，ctype 库可能在所有服务器上都不可用。在为特定客户端使用它之前，请检查其服务器是否支持它。

## 任意纯文本字符串

你通常需要验证任意长度的文本字符串，例如用户名或出生国家。ctype 家族的 PHP 函数适合用于验证它们。它们返回布尔值 true 或 false。

如果你只期望字母：

```php
<?php
// Validate alphabetic strings
return( ctype_alpha( $num ) );
?>
```

如果你期望字母数字字符串，例如用于昵称（例如，“Bob43”）：

```php
<?php
// Validate alphanumeric strings
return( ctype_alnum( $num ) );
?>
```

> 在 5.2 版及更高版本中，PHP 包含用于验证各种数据类型的过滤函数：整数、布尔值、电子邮件、字符串等。你可以在 http://php.net/filter 上了解更多相关信息。不过，WordPress 不使用它们，因为它们仍在开发中。

## 任意混合文本字符串

文本字符串也可以包含标点符号等特殊字符。WordPress 提供了一个用于净化用户输入的通用文本字符串的实用函数：sanitize_text_field()。此函数会删除无效的 UTF-8 字符，将单个 < 转换为 HTML 实体，并删除所有 HTML 标签、换行符和多余空格。

```php
<?php
var_dump( sanitize_text_field( 'I am nice.\n Very <em>nice</em>!' ) );
// result:
// string(21) "I am nice. Very nice!"
?>
```

以一种破坏性较小的方式，你可能只想剥离 HTML 标签，但保留其他格式（例如换行符）。WordPress 提供了 wp_strip_all_tags()，因为 PHP 内置的 strip_tags() 无法正确过滤掉复杂的标记（例如 `<script></script>`），如以下示例所示：

```php
<?php
$test = '<a href="xx">site</a> <b>bold</b> <script>alert("fail")</script>';

// PHP's strip_tags()
var_dump( htmlentities( strip_tags( $test ) ) );
// result: string(33) "site bold alert("fail")"

// WordPress' wp_strip_all_tags()
var_dump( htmlentities( wp_strip_all_tags( $test ) ) );
// result: string(9) "site bold"
?>
```

## 内部标识符字符串

WordPress 自带一个名为 `sanitize_key()` 的函数，用于净化内部标识符（例如选项名称），它接受小写字符、短划线和下划线。

```php
<?php
$data = 'option_43';

// Validate:
return( preg_match( '/^[a-z0-9_-]+$/', $data ) );

// Sanitize:
return( sanitize_key( $data ) );
?>
```

验证行引入了一种强大的工具：正则表达式模式匹配。基本上，这一行表示“如果 $data 匹配该模式，则返回 true。”这个看似晦涩的模式构造如图 6-6 所示：

![](img/faa0d738571cb7845db4182d73d9a51c_154_0.png)

此正则表达式的四个部分如下：

- 1. 模式分隔符。它可以是任何字符，通常是正斜杠 /。
- 2. 当作为开放模式分隔符后的第一个字符使用时，插入符 ^ 标识字符串的开头。同样，当作为闭合分隔符前的最后一个字符时，美元符号 $ 表示“字符串结尾。”
- 3. 加号 + 表示“前面模式的一个或多个。”
- 4. 最后是模式本身，位于方括号之间：任何从小写 a 到小写 z、从 0 到 9、短划线 - 或下划线 _ 的字符。

你将在以下示例中使用更复杂的正则表达式。

## 字符串模式

偶尔你需要验证或净化符合预定义且已知模式的文本字符串，例如出生日期、信用卡号码、邮政编码或电话号码。

### 示例 1：电话号码

例如，你现在可以编写一个函数来验证以下形式的电话号码：123-456-7890（3 位数字、短划线、3 位数字、短划线和 4 位数字）。

在正则表达式中，\d 表示一个数字（这等同于 [0-9] 但更短）。如果你期望恰好三位数字，可以使用：\d{3}。

了解这一点后，你现在可以定义并测试以下函数：

```php
<?php
// Validate phone numbers like 123-456-7890
function boj_validate_phone( $num ) {
    return preg_match( '/^\d{3}-\d{3}-\d{4}$/', $num );
}

// Test your function:
var_dump( boj_validate_phone( '132-456-7890' ) );
// echoes: int(1)

var_dump( boj_validate_phone( '555-8882' ) );
// echoes: int(0)
?>
```

### 示例 2：产品序列号

现在，如果你想验证类似 A145-B3D5-KK43 的产品序列号，可以使用什么模式？

```php
<?php
// Validate product serial number like A145-B3D5-KK43
function boj_validate_serial( $string ) {
    return preg_match( '/^[A-Z0-9]{4}-[A-Z0-9]{4}-[A-Z0-9]{4}$/', $string );
}
?>
```

### 示例 3：日期

在这个第三个示例中，你可以编写一个函数来验证即将举行的活动的日期。这个稍微棘手一些。数据必须符合 mm/dd/yyyy 模式，并且必须是真实且未来的日期。（例如，30/30/2010 不能被接受。）

用于匹配输入的模式将是 \d{2}/\d{2}/\d{4}。由于此模式包含正斜杠，正则表达式分隔符需要是另一个字符，例如感叹号 !（你也可以使用反斜杠转义模式中的斜杠，但这会使模式更难以阅读：\d{2}/\d{2}/\d{4}。）

要检查日期是否存在，请使用 PHP 函数 `strtotime()`，如果日期有效，它会将文本日期转换为 UNIX 时间戳，否则转换为 -1 或 false。

完整的验证函数如下：

![](img/faa0d738571cb7845db4182d73d9a51c_156_0.png)

```php
<?php
// Validate future dates like mm/dd/yyyy.
// Returns true or an error message
function boj_validate_date( $date ) {
    // first test: pattern matching
    if( !preg_match( '!\d{2}/\d{2}/\d{4}!', $date ) )
        return 'wrong pattern';
    // second test: is date valid?
    $timestamp = strtotime( $date );
    if( !$timestamp )
        return 'date invalid';
    // third test: is the date from the past?
    if( $timestamp < time() )
        return 'past date';
    // So far, so good
    return true;
}
// Test it:
var_dump( boj_validate_date( '12/12/99' ) );
// string(12) "wrong pattern"
var_dump( boj_validate_date( '35/30/1980' ) );
// string(12) "date invalid"
var_dump( boj_validate_date( '03/30/1980' ) );
// string(9) "past date"
var_dump( boj_validate_date( '03/30/2020' ) );
// bool(true)
?>
```

因为此函数成功时返回布尔值 `true`，或返回错误消息以供进一步诊断，所以要验证日期，你需要使用三等号将验证后的日期与 `true` 严格比较：

```php
<?php
$date = '30/30/3030';
if( boj_validate_date( $date ) === true ) {
```



```php
// date is valid
} else {
// date is invalid
}
?>
```

正则表达式是一种功能极其强大的工具，旨在匹配任何结构化模式。有关此主题的更多信息，请访问 http://php.net/pcre。

## 电子邮件字符串

电子邮件是一种模式文本字符串，在 WordPress 中易于验证或清理，这要归功于函数 is_email() 和 sanitize_email()：

```php
<?php
$email = 'wrox@example.com';
// Validate:
return is_email( $email );
// Sanitize:
return( sanitize_email( $email ) );
?>
```

函数 is_email() 如果有效则返回 false 或电子邮件地址。请参考以下示例：

```php
<?php
var_dump( is_email( 'wrox@example' ) );
// bool(false)
var_dump( is_email( 'wrox@example.com' ) );
// string(11) "wrox@example.com"
?>
```

要使用此函数，您需要将电子邮件与 is_email() 的结果进行严格比较：

```php
<?php
if ( is_email( $email ) == $email ) {
// email seems valid
} else {
// email is invalid
}
?>
```

请注意，在局域网环境和某些企业网络中，admin@localhost 或 webmaster@server 等可能功能正常的电子邮件地址可能不被视为有效。在这种情况下，您可以简单地检查 @ 字符的存在，或者如果可能，针对有效电子邮件地址的有限列表进行测试。

函数 `sanitize_email()` 根据输入的畸形程度，返回空字符串或清理后的电子邮件地址。请参考以下示例输出：

```php
<?php
var_dump( sanitize_email( 'oz@ozh' ) );
// string(0) ""

var_dump( sanitize_email( 'ozh@ozh.org' ) );
// string(0) ""

var_dump( sanitize_email( ' (ozh)@(ozh).org' ) );
// string(11) "ozh@ozh.org"

var_dump( sanitize_email( 'ozh@ozh.org' ) );
// string(11) "ozh@ozh.org"
?>
```

无论如何，您都应该将清理后的电子邮件与原始输入进行比较，如果不同，请要求用户确认其地址。

请注意，这些函数并不检查电子邮件是否为实际存在的地址，而仅检查模式是否正确：一个或多个允许的字符、一个 at 符号 @、更多字符、一个点号，以及用于顶级域的几个字符。像 kk@kk.kk 这样明显虚假的电子邮件地址也会通过测试。

> 测试电子邮件地址是否存在的唯一方法是向该地址发送一封邮件，并要求收件人通过完成某个操作（通常是点击包含唯一标识符的链接）来确认已收到。

## HTML（或 XML）

本节中的 HTML 可以是完整的 HTML 片段（例如博客文章上的评论），也可以是单个节点，即带有文本和属性的 HTML 元素。

### HTML 片段

HTML 片段可以在输入时使用 WordPress 函数 `force_balance_tags()` 进行清理，尽管这不能被视为 HTML 验证器，而更多是实现有效性的辅助函数。该函数查找嵌套不正确或缺少的闭合标记并修复标记：

```php
<?php
// 1. Fixing missing closing tags:

$html = '<p>Please close my <strong>tags!';
var_dump( force_balance_tags( $html ) );
// string(45) "<p>Please close my <strong>tags!</strong></p>"
// 2. Fixing incorrectly nested tags:
$html = '<p>Please <strong><em>fix!</strong></em> nesting!</p>';
var_dump( force_balance_tags( $html ) );
// string(52) "<p>Please <strong><em>fix!</em></strong> nesting!</p>"
?>
```

WordPress 自带一个名为 KSES（递归缩写：KSES Strips Evil Scripts）的脚本，用于处理和清理所有不受信任的 HTML，无论是在输入还是输出时。包装函数 wp_kses() 可对 HTML 片段进行高级过滤，例如使用自定义授权标记集。

您现在可以编写一个函数，除 <strong> 和 <a href="" title=""> 外剥离所有 HTML 标记。所有其他标记（<em>、<b> ...）或属性（class="", style="", ...）都需要移除。

首先，定义允许的标记和属性数组：

```php
<?php
$allowed = array(
 'strong' => array(),
 'a' => array(
 'href' => array(),
 'title' => array()
 )
 );
?>
```

您现在可以过滤和清理 HTML 片段了：

```php
<?php
$html = '<a href="#" class="external">site</a>
<b>bold?</b> <strong>bold!</strong>';
var_dump( wp_kses( $html, $allowed ) );
// string(58) "<a href="#">site</a> <b>bold?</b> <strong>bold!</strong>"
?>
```

请注意，此函数在移除您定义的标记和属性时是多么有选择性。例如，此函数用于过滤评论并仅启用最小通用 HTML 标记集。

请注意，WordPress 中的 KSES 库定义了默认的 HTML 标记和属性集，如文件 wp-includes/kses.php 开头所示。全局变量 $allowedtags 包含一组相当限制性的标记，通常是您希望在评论或用户输入中接受的标记。

使用函数 wp_kses_data() 并将要清理的 HTML 块作为单个参数传递，即可使用此默认列表：

```php
<?php
$html = '<a href="http://site.com">site</a>'
    . '<script src="script.js"></script>'
    . '<img src="image.png" />'
    . '<junk>random</junk>';
var_dump( wp_kses_data( $html ) );
// string(41) "<a href="http://site.com">site</a> random"
?>
```

### HTML 节点

节点是 HTML（或 XML）文档的一部分。它由三部分组成，如图 6-7 所示。

- 元素节点（span、h1、em... 或任何自定义 XML 元素）
- 属性节点（class、style、title、alt...）
- 文本节点（属性和元素之外的任何文本）

![](img/faa0d738571cb7845db4182d73d9a51c_160_0.png)

在输出时，您需要清理属性节点和文本节点，以确保它们有效且不会破坏显示。

请考虑以下代码块，并在继续阅读前尝试找出其弱点：

```html
<h1><?php echo $page_title; ?></h1>
<a href="#anchor" title="<?php echo $link_title; ?>">link</a>
```

与之前的示例 Bad Form 可被破坏的方式类似，这里的问题是文本节点 $page_title 和属性节点 $link_title 未针对显示进行清理，使用以下值时可能会产生意外且潜在可怕的结果：

```php
<?php
$page_title = 'break</h1><h1>The tag';
$link_title = '" onmouseover="alert(\'XSS\')';
?>
```

WordPress 包含两个专门用于清理 HTML 属性和文本节点、转义非法字符并在需要时转换为 HTML 实体的函数：esc_attr() 和 esc_html()。同样的代码块，现在万无一失，应如下所示：

```html
<h1><?php echo esc_html( $page_title ); ?></h1>
<a href="#anchor" title="<?php echo esc_attr( $link_title ); ?>">link</a>
```

在本地化环境中，函数 `esc_html()` 和 `esc_attr()` 有可以同时翻译和转义的变体（例如 `esc_html_e()`）。第 5 章“国际化”详细介绍了这些函数。

## URL

无论它们是作为 HTML 属性节点中的输出（`<a href="...">`）还是独立信息（例如表单中要求站点 URL 的字段），URL 都应使用 WordPress 函数 `esc_url()` 对输入和输出进行清理。该函数通过删除不可接受的字符并可选地过滤协议来检查和清理 URL。

对于输出，请按以下方式使用该函数：

```php
<?php
// dangerous URL
$url = 'javascript:alert("XSS");';
?>
<a href="<?php echo esc_url( $url ); ?>">"Link Text</a>
```

在此示例中，链接将带有空 `href` 属性安全显示。对于输入，传递一个参数（URL）或两个参数（URL 和允许协议数组）以在存储或返回前清理数据。

在以下示例中，查看各种 URL 如何被清理：

```php
<?php
$url1 = 'http://example.com/<script>alert( 'XSS' )</script>';
var_dump( esc_url( $url1 ) );
// string(54) "http://example.com/scriptalert( 'XSS' )/script"

$url2 = 'http://example.com/<lt;script&gt;alert( \'XSS\' )&lt;/script&gt;';
var_dump( esc_url( $url2 ) );
// string(90) "http://example.com/&lt;script&gt;alert( 'XSS' )&lt;/script&gt;"

$url3 = 'onmouseover=alert("\'XSS\'");';
var_dump( esc_url( $url3 ) );
// string(41) "http://onmouseover=alert( 'XSS' )"

$url4 = 'c:\\dir\\dir\\dir\\dir\\';
var_dump( esc_url( $url4 ) );
// string(0) ""

$url5 = 'http://ex\\amp\\le.co\\m/';
var_dump( esc_url( $url5 ) );
// string(19) "http://example.com/"
?>
```

如您所见，函数 `esc_url()` 的目的不是确保 URL 有效（例如，`http://onmouseover=alert( 'XSS' )` 看起来不像一个有效 URL），而是彻底清理它，以便在使用时无害。




带有第二个数组参数时，此函数也非常擅长限制你想要授权的协议：

```php
<?php
$allowed = array( 'http', 'https', 'ftp' );

$url1 = 'https://example.com';
var_dump( esc_url( $url1, $allowed ) );
// string(19) "https://example.com"

$url2 = 'irc://example.com';
var_dump( esc_url( $url1, $allowed ) );
// string(0) ""

$url3 = 'xyz23://example.com';
var_dump( esc_url( $url1, $allowed ) );
// string(0) ""
?>
```

## 数据库中的 URL

函数 esc_url() 将和号和单引号转换为 HTML 实体，以确保显示 URL 不会破坏任何输出。要为数据库用途清理 URL，请优先使用 esc_url_raw()，它在不进行实体转换的情况下进行清理：

```php
<?php
$url = 'http://ex[a]mple.com/?q=1&s=2*';

var_dump( esc_url( $url ) );
// string(38) "http://example.com/?q=1&#038;s=2&#039;*"

var_dump( esc_url_raw( $url ) );
// string(28) "http://example.com/?q=1&s=2*"
?>
```

## 重定向中的 URL

您可能需要将用户重定向到一个页面，其位置取决于用户生成的值，例如 'http://example.com/profile.php?user=$user'。在 WordPress 环境中错误的做法是简单地使用 header 重定向：

```php
<?php
header( "Location: http://example.com/profile.php?user=$user" );
?>
```

省略对变量 $user 进行清理可能会在某些服务器设置中（取决于安装的 PHP 版本）允许不需要的重定向，值例如 "Joe\nLocation: http://evilsite"。

在 WordPress 中处理重定向的正确方法是使用其函数 `wp_redirect()`，它首先清理重定向位置：

```php
<?php
wp_redirect( 'http://example.com/profile.php?user=$user' );
?>
```

## JavaScript

内联 JavaScript（例如 `onclick="doSomething();"` * 例如）是另一种 HTML 节点属性，它受到特殊处理并有自己的清理函数：`esc_js()`。

您可以使用此函数来确保使用来自 PHP 的动态变量的 JavaScript 片段不会中断，如以下示例所示：

```php
<?php
$user = 'Joe';
?>
<script type="text/javascript">
var user = '<?php echo esc_js( $user ); ?>';
function confirm_delete() {
    return confirm( 'Really delete user '+user+'?' );
}
</script>
<a href="<?php echo esc_url( "delete.php?user=$user" ); ?>"
onclick="javascript:return confirm_delete()"
title="Delete">Delete user <?php echo esc_html( $user ) ?></a>
```

注意这个精巧的示例如何使用不同的 `esc_` 函数来清理 "delete" 链接的各个部分。

## 服务器或环境变量

超全局数组 `$_SERVER`，正如其名称可能未暗示的那样，包含服务器从客户端（即用户的浏览器）接收的信息。因此，请将其值视为不安全。根据您需要的服务器变量，请务必始终使用适当的函数对其进行清理。

例如，如果您想在页面上显示大概将访问者送到您网站的引荐 URL，请不要使用以下内容：

```php
<?php if ( isset( $_SERVER['HTTP_REFERER'] ) ) { ?>
Welcome visitor from <?php echo $_SERVER['HTTP_REFERER']; ?> !
<?php } ?>
```

因为引荐 URL 极易伪造，并且可能包含恶意用户能想象到的任何内容，请让 `esc_url()` 为您处理：

```php
<?php if (isset( $_SERVER['HTTP_REFERER'] )) { ?>
Welcome visitor from <?php echo esc_url( $_SERVER['HTTP_REFERER'] ); ?> !
<?php } ?>
```

同样，不要信任存储在 `$_SERVER['HTTP_USER_AGENT']` 中的用户代理签名。如果您想显示此数据，应将其视为不安全的 HTML，并首先使用 `wp_kses()` 对其进行清理。

其他常用的服务器变量是 `$_SERVER['REQUEST_URI']` 或 `$_SERVER['PHP_SELF']`，包含当前加载的页面或执行的脚本的位置。当未清理时，这些服务器变量容易被利用。例如，创建以下表单，其 action 参数将指向自身：

```html
<form action="<?php echo $_SERVER['PHP_SELF']; ?>" method="post" >
<input type="text" name="fullname" />
<input type="submit" value="Save" />
</form>
```

将此表单保存为 self_form.php，然后将浏览器指向 http://localhost/self_form.php/"><script>alert(1337)</script> 并查看图 6-8 中发生的情况。

最佳选择是始终硬编码表单 action 参数，或将表单 action 留空 (<form action="" method="post">) 以将数据发送回同一位置。如果您需要使其动态并使用服务器变量，请使用 `esc_url()` 对其进行清理。

![](img/faa0d738571cb7845db4182d73d9a51c_164_0.png)

## Cookie

正如您不应信任 $_GET 或 $_POST 一样，也应对 $_COOKIE 数组保持警惕。确实，Cookie 是存储在客户端计算机上的简单文本文件，因此可以使用 Firefox 的 Firebug 等工具轻松编辑。对 Cookie 给予与提交表单数据相同的处理：验证和清理值。

> 在 PHP 中，$_REQUEST 通常包含 $_GET、$_POST 和 $_COOKIE。请注意，启动时，WordPress 会从 $_REQUEST 中删除 $_COOKIE 数组。因此，如果您需要检查 Cookie 的值，请不要在 WordPress 环境中依赖 $_REQUEST，而应直接检查 $_COOKIE。

## 数据数组

您可以轻松使用 PHP 的函数 array_map() 来验证或清理类似数据的数组。

例如，想象一个表单，用户需要输入几个正整数（年龄、子女数量和家庭收入）。要清理此信息，您需要 absint()。您可以逐个处理每个数据，或使用此更紧凑高效的代码：

```php
<?php
// sanitize the whole $_POST array
$_POST = array_map( 'absint', $_POST );

// extract only expected values
$clean = array();
$clean['age'] = $_POST['age'];
$clean['numchild'] = $_POST['numchild'];
$clean['income'] = $_POST['income'];
?>
```

当您不知道需要清理多少个值时，此技术特别有用。想象一个表单文本区域字段，您要求用户每行输入一个 URL 列表，例如他们喜欢的网站。

要清理此类列表，您可以将其拆分为单个 URL，并一次性将生成的数组传递给 esc_url()：

```php
<?php
$clean_urls = array();

// Split the textarea value into an array of URLs
$urls = split( '*\n', $_POST['urls'] );

// Sanitize the whole array
$clean_urls = array_map( 'esc_url', $urls );
?>
```

## 来自定义集的数据

即使您的表单似乎限制了给定字段的可能值数量，例如单选按钮只有是或否，也始终验证提交的值。确实，向任何表单发布任意数据是微不足道的，如以下示例所示。

首先，创建一个显示带有单选按钮、复选框和下拉菜单的简单表单的脚本，类似于图 6-9。为了模拟存储信息，该脚本还可以将任何提交的信息保存到本地文本文件中。

![](img/faa0d738571cb7845db4182d73d9a51c_165_0.png)

图 6-9

```php
<?php
if ( $_POST ) {
    $post = print_r( $_POST, true );
    error_log( $post, 3, dirname( __FILE__ ) . '/post.log' );
}

?>

<form action="**" method="post">
    Gender:
    <input type="radio" name="gender" value="male" />male
    <input type="radio" name="gender" value="female" />female

    Food dislikes:
    <input type="checkbox" name="food[]" value="spinach" />spinach
    <input type="checkbox" name="food[]" value="anchovy" />anchovy
    <input type="checkbox" name="food[]" value="liver" />liver

    Country of residence:
    <select name="country">
        <option value="usa">USA</option>
        <option value="canada">Canada</option>
        <option value="uk">United Kingdom</option>
        <option value="other">Other</option>
    </select>

    <input type="submit" />
</form>
```

代码片段 locked_form.php

在脚本开头，如果定义了数组 $_POST，则其内容会发送到同一目录中名为 'log.txt' 的文件。您可以在第 16 章了解更多关于错误和消息日志记录的信息，该章涉及调试和代码优化。

此表单看起来几乎是锁定的：每个字段值都属于有限集合，起初您可能会自信地认为提交的数据始终如 log.txt 中读取的以下数组所示：

```
Array
(
    [gender] => male
    [food] => Array
    (
        [0] => anchovy
        [1] => liver
    )
    [country] => usa
)
```




仅仅因为输入字段似乎强制执行值，并不意味着你不能向表单发布任何内容。你现在可以扮演恶意用户的角色，尝试使用一个脚本滥用这个看似锁定的表单，该脚本向其发布随机数据：

```
<form action="locked_form.php" method="post">
    <input name="gender" value="hello" />
    <input name="food[]" value="<script>alert('hello');</script>" />
    <input name="country" value="bleh" />
    <input name="random" value="1337" />
    <input type="submit" />
</form>
```

代码片段 locked_form_abuse.php

注意，传递给 action 属性引用的脚本的值包含完全随机的值，这些值无法由合法表单生成。

> 只需一个托管在任何地方（包括没有 Web 服务器的台式电脑）的普通 HTML 文件，就可以向脚本提交任何信息。切勿理所当然地认为所有用户都只会发布你预期的内容。

回到第一个表单 locked_form.php：你现在可以使其安全，并在存储前对提交的值进行消毒。因为你知道每个字段可以采用的不同值，你可以使用白名单原则编写高效且直观的过滤器。存储代码块现在如下：

```
<?php
if ( $_POST ) {
    $clean = array();

    // Gender: 2 possible values, default to 'male'
    $clean['gender'] = ( $_POST['gender'] == 'Female' ? 'female' : 'male' );

    // Food: arbitrary number of possible values, no default
    $foods = array( 'spinach', 'anchovy', 'liver' );
    if ( in_array( $_POST['food'], $foods ) )
        $clean['food'] = $_POST['food'];

    // Country: arbitrary number of possible values, default to 'other'
    switch ( $_POST['country'] ) {
        case 'canada':
        case 'uk':
        case 'usa':
            $clean['country'] = $_POST['country'];
            break;
        default:
            $clean['country'] = 'other';
    }

    $post = print_r( $clean, true );
    error_log( $post, 3, dirname( __FILE__ ) .'/post.log' );

}
?>
```

代码片段 locked_form_secure.php

注意，这里涉及不同的测试语法。第一个比较使用 PHP 的三元运算符。这一紧凑的行意味着，$_POST['gender'] 是女性吗？那么 $clean['gender'] 等于 female，否则将等于 male。

## 数据库查询

数据库查询显然是涉及安全性的关键字符串。例如，考虑一个 Web 应用程序，在用户提交登录名和密码后，以下查询将对用户进行身份验证：

```
<?php
$sql = "SELECT * FROM users
        WHERE `user_login` = '$login' AND `user_pass` = '$password'";
?>
```

由于该 SQL 语句未转义且未消毒，恶意用户可以使用以下凭据登录：

```
<?php
$login = 'anything';
$password = "123456' OR 1=1";
?>
```

确实，设置这些变量后，SQL 语句变成了一个简单的 1=1 条件，这显然总是为真：

```
SELECT * FROM users
WHERE `user_login` = 'adminzzz'
AND `user_pass` = '123456'
OR 1=1
```

这将是一次成功的 SQL 注入攻击：用户操纵在数据库上执行的语句，如 Randall Munroe 幽默描绘的图 6-10 所示，这是一幅名为“Exploits of a Mom”的漫画，经许可在此复制（原始 URL：http://xkcd.com/327/）。

![](img/faa0d738571cb7845db4182d73d9a51c_169_0.png)

## 图 6-10

幸运的是，WordPress 自带函数，可帮助你正确消毒查询。

函数 esc_sql() 为数据库包含转义内容，这意味着它在查询中需要加引号的字符前添加反斜杠（引号和反斜杠）。esc_sql() 的特殊之处在于，它可以无差别地处理查询字符串或查询字符串数组。

```
<?php
$login = 'back\\slash';
$sql = "SELECT * FROM 'users' WHERE 'login' = '". esc_sql( $login ) ."'";
var_dump( $sql );
// string(55) "SELECT * FROM 'users' WHERE 'login' = 'back\\slash'"
?>
```

函数 like_escape() 负责转义用于 LIKE 子句的文本，其中使用了特殊字符百分号 % 和下划线 _：

```
<?php
$pattern = 'joe';
$sql = like_escape( 'LIKE %'.$pattern.'%' );
$sql = "SELECT * FROM 'users' WHERE 'username' $sql";
var_dump( $sql );
// string(53) "SELECT * FROM 'users' WHERE 'username' LIKE "%\joe\%""
?>
```

函数 sanitize_sql_orderby() 在将 ORDER BY 子句包含到 SQL 字符串之前对其进行消毒：

```
<?php
$order_by = 'last_name';
$order_sort = 'DESC';

$order = sanitize_sql_orderby( "$order_by $order_sort" );

$sql = 'SELECT * FROM `users` ORDER BY '. $order;

var_dump( $sql );
// string(45) "SELECT * FROM `users` ORDER BY last_name DESC"
?>
```

## 格式化 SQL 语句

WordPress 提供了众多函数，你将在本节中学习使用这些函数来从数据库访问信息。

## $wpdb 对象

WordPress 中的所有数据库交互都可以通过一个名为 wpdb 的类来完成，（如果你有一些 PHP 背景）你会发现它源自流行的 ezSQL 类。

你不应使用 PHP 的 mysql_query() 或 mysql_fetch_array() 等函数运行 SQL 查询，原因有二：

- WordPress 的 wpdb 类提供增强的安全函数，以保护你的查询免受 SQL 注入攻击。
- 博客所有者有可能将数据库引擎从 MySQL 更换为其他东西（例如 PostgreSQL），因此 MySQL 函数可能无法正常工作。

本节中你将学习使用的该类的方法不应直接调用：相反，始终使用 WordPress 在每次页面加载时实例化的 $wpdb 对象。

> 在函数中使用它之前，不要忘记“全局化”$wpdb（即添加一行 global $wpdb;）。

$wpdb 对象可用于访问 WordPress 所用数据库中任何表的数据：包括安装或升级博客时创建的所有标准表，也包括插件创建的任何自定义表。在第 7 章“插件设置”中，你将学习何时以及如何创建此类自定义表。

## 为什么 wpdb 方法更优越

$wpdb 对象包含多个方法，你可以使用它们从表中读取、插入、更新或删除信息。以下示例将产生相同的结果，但请注意它们变得多么易读且可靠：

```
<?php
// Example 1
mysql_connect( DB_HOST, DB_USER, DB_PASSWORD ) or
die("Could not connect: " . mysql_error());
mysql_select_db( DB_NAME );
mysql_query( "UPDATE wp_posts SET post_title = '$newtitle' WHERE ID = $id" );
// Example 2
$newtitle = esc_sql( $newtitle );
$my_id = absint( $my_id );
$wpdb->query( "UPDATE $wpdb->posts SET post_title='$newtitle' WHERE ID=$id" );
// Example 3
$new_values = array( 'post_title' => $newtitle );
$where = array( 'ID' => $my_id );
$wpdb->update( $wpdb->posts, $new_values, $where );
?>
```

这三个例子告诉你什么？

- > 示例 1，旧的手动方式，很麻烦：建立数据库连接并运行查询。查询本身存疑：表名被硬编码，尽管博客所有者可以更改表前缀；变量 $newtitle 和 $id 未经消毒。
- > 示例 2 很好：变量使用你刚学会的函数进行消毒，表名符合本地表前缀，并且查询通过 $wpdb 对象的 update() 方法运行。
- > 示例 3 同样好，但更简单：定义一个要更新的值数组，以列 => 值对形式，定义一个具有相同结构的 WHERE 子句数组，并让方法为你处理消毒和查询。你不需要记住确切的 SQL 语法；你不需要在脑中记下数据消毒事项；并且你完全依赖 WordPress API。

> 始终使用 $wpdb 方法：这些函数可以使你的代码更易读、更易维护、执行更安全。





## 全能方法

与之前的示例 #3 类似，全能方法是傻瓜式函数，可让你无需记忆枯燥部分（SQL 语法、净化函数），并为你管理一切。依靠 `update()` 和 `insert()`。

### $wpdb->update()

此方法需要三个参数：

- 一个表名。（请记住使用 `$wpdb->prefix`。）
- 要更新的数据数组，以列 => 值对形式，未转义。
- WHERE 子句数组，以未转义的列 => 值对形式。如果有多个子句，它们将用 AND 连接。

您还可以选择传递另外两个参数：

- 格式数组，映射到要更新的每个数据（如果所有值都使用相同格式，也可以用字符串代替数组）。格式可以是用于十进制的 '%d'、用于字符串的 '%s' 或用于浮点数的 '%f'。如果省略，所有值都将被视为字符串，除非 WordPress 标准表定义中另有规定。
- 格式数组（如果只有一种格式则为字符串），映射到 WHERE 子句中的每个值。如果省略，它们将被视为字符串。

为举例说明此函数的用法，想象一个名为 `wp_custom` 的表，结构简单，如表 6-1 所示：

#### 表 6-1：表 wp_custom 结构

| COL_ID | COL_STRING | COL_INTEGER |
| :--- | :--- | :--- |
| int(11) NOT NULL AUTO_INCREMENT | varchar(100) NOT NULL | int(11) |

现在可以更新表 `wp_custom` 的一行，其中 ID 为 1，第二列的值为字符串，第三列的值为整数：

```php
<?php
$values = array(
    'column1' => 'some string',
    'column2' => 43
);
$where = array(
    'ID' => 1
);

$formats_values = array( '%s', '%d' );

$formats_where = array( '%d' );

$wpdb->update( $wpdb->custom, $values, $where, $formats_values, $formats_where );
?>
```

如您所见，此方法提供了一种结构化的方式来声明 SQL 查询，特别是要净化的数据格式。出错时该方法返回 false，否则返回受更新影响的行数的整数。

> 不要将 WordPress 数据库表前缀（通常为“wp_”）硬编码到插件中。请务必改用 $wpdb->prefix 变量。它不仅会使用正确的前缀，还会在多站点环境中包含正确的博客 ID。

### $wpdb->insert()

您可以使用此方法以类似操作插入数据，包含三个参数：

- 一个表名
- 要插入的数据数组，以未转义的列 => 值对形式
- 可选的格式数组，映射到这些值，否则将被视为字符串并进行净化

使用此方法在同一个 $wpdb->custom 表中插入一行，第一个字段为字符串，第二个字段为整数：

```php
<?php

$values = array(
    'column1' => 'new string',
    'column2' => 44
);

$formats_values = array( '%s', '%d' );

$wpdb->insert( $wpdb->custom, $values, $formats_values );
?>
```

与 update() 方法类似，出错时此函数也返回 false，否则返回插入行数的整数。

## 常用方法

您运行的并非所有查询都会是简单的 `UPDATE` 或 `INSERT`，因此 `wpdb` 类提供了许多其他方法，您现在将浏览这些方法，例如获取单个值或整行，或执行自定义复杂语句。

### 选择一个变量

`get_var()` 方法从 WordPress 数据库中返回单个变量（如果未找到值，则返回 `NULL`）。

例如，要获取您在博客上发布的文章数量，可以使用以下查询：

```php
<?php

$sql = "SELECT COUNT(ID) FROM {$wpdb->posts}
    WHERE post_status = 'publish' AND post_type = 'post';";

$num_of_posts = $wpdb->get_var( $sql );
?>
```

### 选择一行

要获取整行（或行的一部分），请使用方法 `get_row()`，它可以将结果作为对象、关联数组或数值索引数组返回。此方法的语法如下：

```php
<?php
$wpdb->get_row( $sql, $output_type, $row_offset );
?>
```

此方法需要以下参数：

- `$sql` — SQL 查询
- `$output_type` — 可选，三个预定义常量之一：`OBJECT`（作为对象返回结果）、`ARRAY_A`（作为关联数组返回）或 `ARRAY_N`（数值索引数组）。如果省略，默认值为 `OBJECT`。
- `$row_offset` — 可选，所需行，默认值为 0。

例如，从 users 表中获取用户 'admin' 的电子邮件和 URL，并比较不同的输出类型。此类查询的 SQL 语句如下：

```php
<?php
$sql = "SELECT `user_email`, `user_url`
    FROM $wpdb->users
    WHERE user_login = 'admin';";

$object = $wpdb->get_row( $sql, OBJECT );
$array_a = $wpdb->get_row( $sql, ARRAY_A );
$array_n = $wpdb->get_row( $sql, ARRAY_N );
?>
```

现在使用 var_dump() 检查每个结果的性质，具体取决于所选的输出类型：

```php
<?php
var_dump( $object );
/*
object(stdClass)#824 (2) {
  ["user_email"] => string(17) "ozh@ozh.org"
  ["user_url"] => string(21) "http://ozh.org/"
}
*/
var_dump( $array_a );
/*
array(2) {
  ["user_email"] => string(17) "ozh@ozh.org"
  ["user_url"] => string(21) "http://ozh.org/"
}
*/
var_dump( $array_n );
/*
array(2) {
  [0] => string(17) "ozh@ozh.org"
  [1] => string(21) "http://ozh.org/"
}
*/
?>
```

结果的性质会影响您现在访问单个记录的方式。例如，要获取所选用户的电子邮件地址，可以使用以下三种语法结构之一：

```php
<?php
$email = $object->user_email;
$email = $array_a['user_email'];
$email = $array_n[0];
?>
```

请注意，前两种语法都引用了 'user_email'，即数据库中的列名。

> 从数据库获取值时，首选作为对象或关联数组返回的结果。这两种输出格式可以保留数据库列名，以便更清晰。

### 选择一列

此方法可以选择整列或列的一部分，并返回一个数组。它需要将查询作为第一个参数，并将可选的列偏移量作为第二个参数，用于返回多个列的情况。（默认值为零。）

假设您想向 WordPress 设置的所有注册用户发送电子邮件，告知他们网站将暂时下线进行维护。

首先，查询 $wpdb->users 表并获取列 'user_email'：

```php
<?php

$sql = "SELECT user_email FROM $wpdb->users";

$emails = $wpdb->get_col( $sql );

?>
```

现在，向这些注册用户中的每个用户发送简短的电子邮件通知：

```php
<?php

$subject = 'Blog maintenance';
$message = 'Dear user, the blog will be offline for 15 minutes.';

foreach( $emails as $email ) {
	wp_mail( $email, $subject, $message );
}

?>
```

### 选择通用结果

如果需要获取通用的多行结果，可以使用方法 get_results()。此函数当然需要 SQL 语句参数，并且像 get_row() 一样，有一个可选的输出格式，介于 OBJECT、ARRAY_N 或 ARRAY_A 之间（如前面“选择一行”部分中讨论的）。

作为更复杂查询的示例，使用此方法获取您每年在博客上发布的文章数量：

```php
<?php

$sql = "SELECT YEAR(post_date) AS 'year', count(ID) as posts
FROM $wpdb->posts
WHERE post_type = 'post' AND post_status = 'publish'
GROUP BY YEAR(post_date)
ORDER BY post_date DESC";

$results = $wpdb->get_results( $sql, ARRAY_A );

?>
```

如果 print_r( $results )，生成的关联数组将类似于以下内容：

```
Array (
    [0] => Array (
        [year] => 2010
        [posts] => 13
    )
    [1] => Array (
        [year] => 2009
        [posts] => 37
    )
    [2] => Array (
        [year] => 2008
        [posts] => 9
    )
)
```

要显示年度活动的人类可读摘要，可以遍历 $results 的每个子数组，如下所示：

```php
<?php
foreach( $results as $sum ) {
    $year = $sum['year'];
    $count = $sum['posts'];
    echo "<p>Posts published in $year: $count</p>";
}
?>
```

> 一个好习惯是只 SELECT 您需要的内容，避免偷懒使用 "SELECT * FROM"。仅将选择限制在所需字段有助于减少数据库负载和内存使用。

在共享主机环境中，这尤其关键，因为数百个其他进程可能同时正在从数据库轮询数据或向数据库写入数据。学习如何最大限度地减少对数据库的访问，将确保您的插件不会因滥用资源而受到指责。

### 通用查询

当然，$wpdb 对象的常用方法不仅限于 SELECT 语句。任何查询都可以由方法 query() 处理，该方法返回受影响或选定的行数的整数，如果发生错误则返回 false。





例如，如果博客中的评论指向不需要的网站，您可以删除所有评论：

```php
<?php
$sql = "DELETE from wp_comments
        WHERE comment_author_url
        LIKE '%evil.example.com%'";
$deleted = $wpdb->query( $sql );
?>
```

现在，变量 $deleted 要么是 false（如果出现错误，例如表前缀不是 'wp_' 且表 'wp_comments' 不存在），要么是已删除记录数的整数。

当您需要在语法和参数上获得更多灵活性时，也可以使用 query() 方法来替代任何其他方法。在此实际示例中，您可以禁用所有早于 90 天的帖子的评论：

```php
<?php
$sql = "UPDATE $wpdb->posts
        SET comment_status = 'closed'
        WHERE post_date < DATE_SUB( NOW(), INTERVAL 90 DAY )
        AND post_status = 'publish'";
$wpdb->query( $sql );
?>
```

最后一个示例，想象一下您的一位朋友，他也是您网站上的常客评论者，刚刚将个人博客迁移到了另一个 URL。您可以希望用单个查询更新所有评论作者 URL：

```php
<?php
$sql = "UPDATE $wpdb->comments
        SET comment_author_url =
        REPLACE( comment_author_url, 'http://oldsite/', 'http://newsite/' )";
$wpdb->query( $sql );
?>
```

## 防止 SQL 注入攻击的查询保护

您可能已经注意到，之前的查询未经过清理。这确实不需要，因为它们完全是硬编码的，不包含任何动态且可能不安全或格式错误的数据。

如果您需要创建一个动态自定义查询，且无法对每个组件进行硬编码，那么您已经知道，在运行之前需要使用 esc_sql() 函数对其进行清理和转义。此准备步骤可以方便地使用 prepare() 方法完成，该方法可实现与 insert() 或 update() 相同的格式严格验证。

该过程分为两步：

- 1. 使用 `prepare()` 准备 SQL 查询，它将返回一个经过清理和转义的语句。
- 2. 使用此语句运行查询，可使用之前提到的任何常用方法。

例如，如何获取特定用户 ID 的作者在特定月份撰写的所有帖子标题？此类请求的 SQL 查询类似于以下内容：

```sql
SELECT post_title
FROM $wpdb->posts
WHERE post_author = 1
AND post_status = 'publish'
AND post_type = 'post'
AND DATE_FORMAT( post_date, '%Y-%m' ) = '2010-11';
```

从本示例中，定义一个带有格式占位符的通用 SQL 查询：

```php
<?php
$sql = "SELECT post_title
FROM $wpdb->posts
WHERE post_author = %d
AND post_status = 'publish'
AND post_type = 'post'
AND DATE_FORMAT( post_date, '%Y-%m' ) = %s ";
?>
```

将其视为模板查询，其中 %d 将是整数，%s 将是字符串。请注意百分号 % 是如何双重转义为 %% 的，以及您不需要在这些占位符周围加引号。

现在您可以“准备”查询，然后对其进行处理。获取作者 ID 1 在 2010 年 11 月的所有帖子标题：

```php
<?php
$id = 1;
$month = '2010-11';
$safe_sql = $wpdb->prepare( $sql, $id, $month );
$posts = $wpdb->get_results( $safe_sql );
?>
```

prepare() 方法接受任意数量的参数：首先是带有占位符的 SQL 模板，然后是与占位符数量相同的值，可以逐个传递，也可以放在数组中。这里重要的是，这些值必须按照它们在查询中占位符的相同顺序传递，就像使用 PHP 的 printf() 函数一样。

如果对生成的 $posts 变量使用 var_dump()，您将得到类似以下的内容：

```
array(3) {
    [0] =>
    object(stdClass)#251 (1) {
        ["post_title"] => string(30) "Halloween over, Christmas soon"
    }
    [1] =>
    object(stdClass)#250 (1) {
        ["post_title"] => string(25) "Happy Birthday Mike Muir"
    }
    [2] =>
    object(stdClass)#249 (1) {
        ["post_title"] => string(27) "Ditched My Mac, Bought a PC"
    }
}
```

## 其他 wpdb 方法和属性

$wpdb 对象包含一些您可能会使用的方法和属性，特别是用于调试目的。

### 切换错误显示

您可以打开或关闭错误回显：

```php
<?php
// On:
$wpdb->show_errors();

// Off:
$wpdb->hide_errors();
?>
```

您还可以使用 print_error() 方法或 last_error 属性回显最近查询生成的错误（如果有）：

```php
<?php
echo $wpdb->last_error;

$wpdb->print_error();
?>
```

有关更多提示，请参阅第 16 章（关于调试）。

### 跟踪查询数量

wpdb 类变量 num_queries 记录已发出查询的数量。您也可以更简单地使用 get_num_queries() 函数。同样，您将在第 16 章（关于调试和优化）中了解更多相关内容。

### 其他类变量

表 6-2 列出了其他一些值得注意的类变量及其包含内容：

| 变量 | 内容 |
|---|---|
| $wpdb->insert_id | 最近 INSERT 查询为 AUTO_INCREMENT 列生成的 ID |
| $wpdb->num_rows | 最后查询返回的行数 |
| $wpdb->rows_affected | 之前查询影响的行数计数 |

## 安全良好习惯

安全是一门涉及设计、思考和一般常识的微妙艺术。本章您阅读的所有内容都可以帮助您并提供正确的工具，但您还需要养成一些良好的习惯。

- > 始终尝试破坏您的插件：考虑利用您代码的非法、恶意和恶毒方式，但也要考虑纯粹愚蠢的使用。有些用户并不总是阅读文档，就像有些插件作者可能不擅长编写清晰的文档一样。不要假设用户会做您期望他们做的事。

- > 从项目开始就将安全作为您思考的一部分：如果您不以安全为前提设计插件，您迟早都将不得不处理安全问题或漏洞。

- > WordPress 开发者非常重视安全。当漏洞被报告并确认后，通常会在几小时内发布包含修复程序的新版本 WordPress。但这些开发者不维护旧版本：因此，请确保您使用最新（因此也是最安全）的现有版本进行编码。使用弃用的函数或 API 编写插件可能会使您的工作暴露于安全漏洞之中。

- > WordPress 开发者非常重视安全，因为他们知道 WordPress 并非完美：如果您在摆弄 WordPress 代码时偶然发现新的安全漏洞，请确保您在 WordPress 的改进中发挥作用。请采用“白帽”（合乎道德）的方法：不要公开您的发现；而是向 security@wordpress.org 发出警报。

- > 本章描述的一些函数相对较新：如果您几年前就开始编写插件，并且没有跟上 WordPress 代码改进的步伐，现在是回头检查您的插件并改进代码的好时机。

- > 记录您的代码。当您几个月后回头处理几个月前编写的插件时，您的未来自我会感谢您；这可以使维护更加容易，并且您可以快速发现安全弱点。

- > 对您的用户社区保持开放并及时响应：您总有一天会处理安全问题，收到关于某个产品的令人震惊的安全报告并不是程序员应该感到羞耻的事情。但要以能够快速修复代码为荣，并公开披露您正在发布安全升级：这可以鼓励用户升级。

- > 最重要的是，保持怀疑态度，并将所有动态数据视为不干净。

> > 正如 Mark Jaquith（WordPress 主要开发者和安全专家）所说，安全的黄金法则可以概括为：任何非硬编码的内容都是可疑的。

虽然没有官方的 WordPress 插件安全审计团队可以帮助您改进或验证插件，但这并不意味着您是孤军奋战。公开发布插件并参与 WordPress 社区，不仅能让您与用户联系，还能与经验丰富的开发者和 WordPress 贡献者建立联系。在 WordPress 社区中，向其他插件作者建议补丁是一种常见做法。您将在第 17 章了解更多关于参与的内容。

## 总结

您应该从本章中记住的一件事是，由于有专门用于处理安全各个方面的便捷函数，因此在 WordPress 插件中实现安全并不困难。

最重要的规则是始终检查入口和出口“网关”，即用户可以向服务器发送数据的地方（URL、表单字段、Cookie 等）以及您向用户发送数据的地方（浏览器屏幕上的数据输出）。用户与网站之间的任何交互本质上既危险又容易保护。





## 插件设置

### 本章内容

- 使用 WordPress 数据库保存和获取数据
- 利用 API 函数编写简洁且面向未来的代码
- 保存全局选项或每用户选项
- 保存特殊选项类型：过期选项
- 创建自定义数据库表，何时以及如何执行

WordPress 可轻松访问数据库以存储和检索数据，例如最终用户可以在设置页面中修改和保存的选项，或插件需要知道的内部信息。你将学习如何使用 WordPress 内部函数和 API 来保存和获取这些数据。

## 选项 API

选项 API 是一组函数，可轻松访问数据库，WordPress、插件和主题在其中保存和获取所需信息。

选项默认存储在名为 _wp_options_ 的数据库表中，可以是文本、整数、数组或对象。例如，WordPress 在此表中保存你的博客标题、活动插件列表、仪表盘上显示的新闻文章，或检查是否有新版本可用的时间。

你将学习如何使用函数来访问、更新和保存选项：_add_option()_、_update_option()_、_get_option()_ 和 _delete_option()_。

### 保存选项

你首先保存第一个插件选项，该选项将命名为 `boj_myplugin_color`，值为 red。执行此操作的函数调用如下：

```php
add_option( 'boj_myplugin_color', 'red' );
```

第一个参数是你的选项名称。至关重要的是，你必须使其唯一且自解释。

- 唯一：它绝不应与内部现有或未来的 WordPress 选项冲突，也不应与另一个插件可能创建的设置冲突。
- 自解释：命名时应明显表明这是插件设置，而不是由 WP 创建的内容。

> 强烈建议为函数名、选项和变量使用相同的前缀（例如 boj_myplugin），以保持代码一致性并防止与其他插件冲突。第 2 章首次引入的金科玉律“全部加前缀”在此适用。

第二个参数是选项值，可以是变量可持有的几乎任何内容：字符串、整数、浮点数、布尔值、对象或数组。

更新选项值的函数调用类似：

```php
update_option( 'boj_myplugin_color', 'blue' );
```

`add_option()` 和 `update_option()` 之间的区别在于：如果选项名称已存在，第一个函数不执行任何操作；而 `update_option()` 在更新值之前会检查选项是否已存在，并在需要时创建它。

### 保存选项数组

每保存一个选项，就会在 WordPress 的选项表中添加一条新记录。你可以一次性将多个选项存储在一个数组中：这样可以避免数据库杂乱，并通过单个 MySQL 查询更新值，以提高效率和速度。

```php
$options = array(
    'color' => 'red',
    'fontsize' => '120%',
    'border' => '2px solid red'
);
update_option( 'boj_myplugin_options', $options );
?>
```

与单独保存记录相比，将插件选项保存在一个数组中会对 WordPress 加载时间产生巨大影响，尤其是在保存或更新许多选项时。大多数情况下，PHP 代码执行速度很快，但 SQL 查询通常会阻碍性能，因此请尽可能减少 SQL 查询。

### 检索选项

要从数据库中获取选项值，请使用函数 `get_option()`：

```php
<?php
$myplugin_color = get_option( 'boj_myplugin_color' );
?>
```

关于 `get_option()` 需要知道的第一件事是，如果选项不存在，它将返回 `false`。第二件事是，如果你存储布尔值，可能会收到整数作为返回值。

为说明这种行为，请考虑以下代码块，它使用各种变量类型创建几个新选项：

```php
<?php
update_option( 'test_bool_true', true );
update_option( 'test_bool_false', false );
?>
```

现在你可以检索这些选项，以及另一个不存在的选项，并查看返回的变量类型，如每个 `get_option()` 调用下方的内联注释所示：

```php
<?php
var_dump( get_option( 'nonexistent_option' ) );
// bool(false)

var_dump( get_option( 'test_bool_true' ) );
// string(1) "1"

var_dump( get_option( 'test_bool_false' ) );
// bool(false)
?>
```

为避免在检查选项值时出错，你应将 `true` 和 `false` 存储为 1 和 0。这也意味着，你需要将 `get_option()` 的返回值与布尔值 `false` 进行严格比较，以检查选项是否存在：

```php
<?php
if ( get_option( 'boj_myplugin_someoption' ) == false ) {
// option has not been defined yet
// ...
}
} else {
    // option exists
    // ...
}
?>
```

你还可以指定如果在数据库中找不到选项时要返回的值，方法是向 get_option() 提供第二个参数，如下例所示：

```php
<?php
$option = get_option( 'boj_myplugin_option', 'option not found' );
?>
```

### 加载选项数组

你已经了解到，将多个选项保存在单个数组中是最佳实践。保存然后从一个数组中获取值的完整示例如下：

```php
<?php
// To store all of them in a single function call:
$myplugin_options = array(
    'color' => 'red',
    'fontsize' => '120px',
    'border' => '2px solid red'
);
update_option( 'boj_myplugin_options', $myplugin_options );

// Now to fetch individual values from one single call:
$options = get_option( 'boj_myplugin_options' );
$color = $options[ 'color' ];
$fontsize = $options[ 'fontsize' ];
$border = $options[ 'border' ];
?>
```

将数组中的选项保存和检索还有另一个优势：数组中的布尔类型变量会被保留。请考虑以下示例：

```php
<?php
add_option( 'test_bool', array(
    'booltrue' => true,
    'boolfalse' => false
));
?>
```

现在使用 var_dump( get_option( 'test_bool' ) ) 从数据库中获取选项值。请看布尔类型是如何保留的，与前面的示例相反：

```
// output result of var_dump(get_option('test_bool'))
array(2) {
  ["booltrue"]=>
  bool(true)
  ["boolfalse"]=>
  bool(false)
}
```

### 删除选项

删除选项需要一个自解释的函数调用：

```php
<?php
delete_option( 'boj_myplugin_options' );
?>
```

如果找不到要删除的选项，此函数调用将返回 false，否则返回 true。你主要会在编写卸载函数或文件时删除选项（参见第 2 章）。

### 自动加载参数

默认情况下，数据库中存储的所有选项在 WordPress 初始化时都会通过单个 SQL 查询获取，然后被缓存。这适用于 WordPress 核心内部设置以及插件创建和存储的选项。

这是高效的行为：无论你在插件中发出多少次 get_option() 调用，它们都不会产生额外的 SQL 查询，也不会减慢整个网站。然而，这种自动加载技术的潜在缺点是，很少使用的选项始终会加载到内存中，即使不需要。例如，当读者访问博客文章时，获取后端选项没有意义。

为解决首次保存选项时的此问题，你可以指定其自动加载行为，如下例所示：

```php
<?php
add_option( 'boj_myplugin_option', $value, '', $autoload );
?>
```

请注意空的第三个参数：这是几个 WordPress 版本前已弃用的参数，现在不再需要。传递给它的任何值都可以；只要确保不要省略它即可。

第四个参数才是关键。如果 $autoload 不是 'no'（或根本未指定），选项 boj_myplugin_option 将在 WordPress 启动时读取，后续的 get_option() 函数调用不会发出任何补充 SQL 查询。将 $autoload 设置为 'no' 可以反转此行为：此选项不会在 WordPress 启动期间获取，从而节省内存和执行时间，但当你的代码首次获取其值时，会触发一个额外的 SQL 查询。

> 如果你想指定自动加载参数，首次创建选项时需要使用 add_option() 而不是 update_option()。如果你不需要此参数，始终使用 update_option() 来创建和更新选项，会使你的代码更简单、更一致。

当然，在创建选项时指定自动加载参数不会改变你获取、更新或删除其值的方式。





## 隔离插件选项

一个用于初始化插件选项的函数，在插件激活时运行（如第 2 章所述），可能如下所示：

```php
<?php
function boj_myplugin_create_options() {
    // front-end options: autoloaded
    add_option( 'boj_myplugin_options', array(
        'color' => 'red',
        'fontsize' => '120%',
        'border' => '2px solid red'
    ) );

    // back-end options: loaded only if explicitly needed
    add_option( 'boj_myplugin_admin_options', array(
        'version' => '1.0',
        'donate_url' => 'http://x.y/z/',
        'advanced_options' => '1'
    ), '', 'no' );
}
?>
```

同样，不要忘记在 autoload 值之前的空第三个参数。这看起来可能有点绕，对于这么少的选项设置来说，它确实如此。如果您的插件有几十个选项，或者包含长文本字符串的选项，这种专业技术才有意义。

> 作为经验法则，如果您的选项需要由博客的公共部分使用，请使用 autoload 保存它们。如果它们仅在管理区域需要，请不使用 autoload 保存它们。

## 切换 Autoload 参数

autoload 参数在使用 add_option() 创建选项时设置，之后不应更改。话虽如此，如果您认为修改 autoload 行为可以提高插件的效率，那么这是可能且简单的：只需删除然后使用显式 autoload 参数重新创建选项：

```php
<?php
function boj_myplugin_recreate_options() {
    // get old value
    $old = get_option( 'boj_myplugin_admin_options' );

    // delete then recreate without autoload
    delete_option( 'boj_myplugin_admin_options' );
    add_option( 'boj_myplugin_admin_options', $old, '', 'no' );
}
?>
```

## 设置 API

选项可以由您的插件在内部创建和更新（例如，存储过程下一次迭代的时间戳）。但它们也经常用于存储最终用户将通过插件管理页面修改的设置。

为插件创建或更新用户定义的选项时，依赖设置 API 可以使您的代码既更简单又更高效。

## 设置 API 的优势

处理用户输入会在选项过程中引入新的约束：您需要设计用户界面、监控表单提交、处理安全检查并验证用户输入。为了轻松管理这些常见任务，WordPress 将选项函数封装成了一个全面的设置 API。

设置 API 使您能够处理简单的任务：

- 告诉 WordPress 您将使用一些新选项以及希望它们如何显示。
- 指定一个将清理用户输入的函数。
- ... 并让 WordPress 为您透明地管理繁琐且重复的部分：
  - 绘制大部分选项页面本身。
  - 监控表单提交并处理 `$_POST` 数据。
  - 如果需要，创建和更新选项。
  - 运用所有必需的安全措施和用于 nonce 的隐藏字段（如第 6 章所述）。

现在来拆解设置 API：您将通过一个逐步示例学习如何使用它。

## 设置 API 函数

设置 API 函数包含三个步骤：

- 1. 首先告诉 WordPress 您希望它为您管理的新设置。这样做会将您的设置添加到授权选项列表中（也称为白名单）。
- 2. 接下来定义设置（文本区域、输入框和任何 HTML 表单元素）以及它们将如何在各个部分中以视觉方式分组。
- 3. 告诉 WordPress 在实际表单中显示您的设置。

但首先，为您的插件创建一个设置管理页面。

## 创建插件管理页面

插件页面将位于 /wp-admin/options-general.php?page=boj_myplugin：

```php
<?php
// Add the admin options page
add_action( 'admin_menu', 'boj_myplugin_add_page' );
function boj_myplugin_add_page() {
    add_options_page( 'My Plugin', ' My Plugin', 'manage_options',
        'boj_myplugin', 'boj_myplugin_options_page' );
}

// Draw the options page
function boj_myplugin_options_page() {
    ?>
    <div class="wrap">
    <?php screen_icon(); ?>
    <h2>My Plugin</h2>
    <form action="options.php" method="post">
    </form>
    </div>
    <?php
}
?>
```

此页面目前为空（参见图 7-1）。您将稍后添加表单输入。

![](img/faa0d738571cb7845db4182d73d9a51c_191_0.png)

图 7-1

创建插件页面在第 4 章“集成到 WordPress”中有详细介绍，有关此代码的更多说明请参阅该章。

## 注册新设置

您在此处需要的函数是 register_setting()，带有三个参数，用法如下：

```php
<?php
register_setting(
    'boj_myplugin_options',
    'boj_myplugin_options',
    'boj_myplugin_validate_options'
);
?>
```

第一个参数是设置组名称，第二个参数是您将在 get_option() 调用中使用的选项名称。实际上，组名称可以是任何内容，但将其命名为与将存储在数据库中的选项相同的名称更简单。

第三个参数是一个可选的函数回调：它是一个引用函数的字符串，此处名为 boj_myplugin_validate_options()，将接收表单中保存的所有设置。您稍后定义此函数。

## 定义部分和设置

现在使用 add_settings_field() 函数更精确地定义设置内容，并使用 add_settings_section() 函数定义它们将如何以视觉方式分组：

```php
<?php
add_settings_section(
    'boj_myplugin_main',
    'My Plugin Settings',
    'boj_myplugin_section_text',
    'boj_myplugin'
);

add_settings_field(
    'boj_myplugin_text_string',
    'Enter text here.',
    'boj_myplugin_setting_input',
    'boj_myplugin_main'
);
?>
```

第一个函数调用 add_settings_section() 定义页面上部分的显示方式。它使用的四个必需参数如下：

- 部分的 HTML ID 标签
- 将在 <H3> 标签中显示的部分标题文本
- 将输出有关该部分的一些说明的回调函数名称
- 显示该部分的设置页面（即页面 URL 中的 ?page=boj_myplugin 部分）

第二个函数调用 add_settings_field() 描述如何添加表单输入。它的五个必需参数如下：

- 部分的 HTML ID 标签
- 字段旁边打印的文本
- 将输出表单字段的回调函数名称
- 显示该部分的设置页面
- 之前由 add_settings_section() 函数调用定义的要在其中显示字段的设置页面部分

现在您需要定义两个简单的回调函数：一个用于显示有关该部分的几条说明，另一个用于输出和填充表单字段。

```php
<?php
// Explanations about this section
function boj_myplugin_section_text() {
    echo '<p>Enter your settings here.</p>';
}

// Display and fill the form field
function boj_myplugin_setting_input() {
    // get option 'text_string' value from the database
    $options = get_option( 'boj_myplugin_options' );
    $text_string = $options['text_string'];
    // Output the field
    echo "<input id='text_string' name='boj_myplugin_options[text_string]'
    type='text' value='{$options['text_string']}' />";
}
?>
```

此第二个函数调用获取存储在数组中的选项值 'text_string'。

在输出 HTML 输入字段时，请注意其名称。这就是告诉浏览器将此值传回一个数组的方式，该数组的名称与您将保存的选项同名，如前面在 register_setting() 函数调用中定义的那样。任何先前未注册和列入白名单的字段都将被 WordPress 忽略。

## 验证用户输入

还有一个回调函数需要定义：boj_myplugin_validate_options()，如在注册设置时开头所述。





在此示例中，用户被要求输入文本，因此您的验证函数只需确保输入仅包含字母：

```php
<?php
function boj_myplugin_validate_options( $input ) {
    $valid = array();
    $valid['text_string'] = preg_replace(
        '/[^a-zA-Z]/',
        '',
        $input['text_string'] );
    return $valid;
}
?>
```

此处使用简单的模式匹配（也称为正则表达式）来剔除所有其他字符，从而验证用户输入仅包含字母。

此函数将 $_POST 数据作为参数传入。为增强安全性，请先创建一个名为 $valid 的新空数组，并仅将您预期的值收集到该数组中。这样，如果出于某种原因在表单中提交了未预料的字段，您的函数不仅会验证您想要的信息，还会阻止其他所有内容。有关数据验证的更多技巧和函数，请参阅第 6 章。

## 渲染表单

既然您已定义这些函数调用，现在是时候使用它们了。在此分步示例开始时，您创建了一个空页面：返回该页面并添加表单字段和提交按钮：

```php
<?php
// Draw the options page
function boj_myplugin_options_page() {
    ?>
    <div class="wrap">
    <?php screen_icon(); ?>
    <h2>My plugin</h2>
    <form action="options.php" method="post">
    <?php
    settings_fields( 'boj_myplugin_options' );
    do_settings_sections( 'boj_myplugin' );
    ?>
    <input name="Submit" type="submit" value="Save Changes" />
    </form></div>
    <?php
}
?>
```

settings_fields() 函数调用引用了您使用 register_setting() 声明的白名单选项。它负责处理隐藏字段、安全检查以及表单提交后的重定向。

第二个函数调用 do_settings_sections() 输出您先前定义的所有部分和表单字段。

## 全部完成！

请注意，您编写的 HTML 很少，但插件页面现在已完整且功能正常。这是 Settings API 稳如磐石的主要原因：您专注于功能，让 WordPress 使用相关标签和类创建所有 HTML，处理数据提交，并在将字符串插入数据库之前对其进行转义。

> 使用 Settings API 设计插件页面是面向未来的：想象您正在为特定版本的 WordPress 为客户创建插件。后来，当 WordPress 的管理界面发生变化（不同的布局、颜色、HTML 类）时，您的插件仍将无缝集成，因为您没有在其中硬编码任何 HTML。

## 总结：完整的插件管理页面

此处使用的一些函数调用需要挂钩到 WordPress 动作（如 'admin_init'）。现在将所涵盖的步骤逐步汇总为一个功能齐全的插件。

![](img/faa0d738571cb7845db4182d73d9a51c_195_0.png)

```php
<?php
/**
Plugin Name: Settings API example
Plugin URI: http://example.com/
Description: A complete and practical example of use of the Settings API
Author: WROX
Author URI: http://wrox.com
*/

// Add a menu for our option page
add_action('admin_menu', 'boj_myplugin_add_page');
function boj_myplugin_add_page() {
	add_options_page('My Plugin', 'My Plugin', 'manage_options',
		'boj_myplugin', 'boj_myplugin_option_page'
	);
}

// Draw the option page
function boj_myplugin_option_page() {
?>
<div class="wrap">
<?php screen_icon(); ?>
<h2>My plugin</h2>
<form action="options.php" method="post">
<?php settings_fields( 'boj_myplugin_options' ); ?>
<p><?php do_settings_sections( 'boj_myplugin' ); ?></p>
<input name="Submit" type="submit" value="Save Changes" />
</form>
<?php
}
// Register and define the settings
add_action( 'admin_init', 'boj_myplugin_admin_init' );
function boj_myplugin_admin_init(){
register_setting( 'boj_myplugin_options', 'boj_myplugin_options',
'boj_myplugin_validate_options' );
add_settings_section( 'boj_myplugin_main', 'My Plugin Settings',
'boj_myplugin_section_text', 'boj_myplugin' );
add_settings_field( 'boj_myplugin_setting_input', 'Enter text here',
'boj_myplugin', 'boj_myplugin', 'boj_myplugin_main' );
}
// Draw the section header
function boj_myplugin_section_text(){
echo '<p>Enter your settings here.</p>';
}
// Display and fill the form field
function boj_myplugin_setting_input(){
// get option 'text_string' value from the database
$options = get_option( 'boj_myplugin_options' );
$text_string = $options['text_string'];
// echo the field
echo "<input id='text_string' name='boj_myplugin_options[text_string]'
type='text' value='$text_string' />";
}
// Validate user input (we want text only)
function boj_myplugin_validate_options( $input ) {
$valid = array();
$valid['text_string'] = preg_replace(
'/[^a-z0-9]/i', '', $input['text_string'] );
return $valid;
}
?>
```

激活此插件并前往 /wp-admin/options-general.php?page=boj_myplugin 。您将看到与图 7-2 所示类似的界面。

![](img/faa0d738571cb7845db4182d73d9a51c_197_0.png)

图 7-2

## 改进验证错误反馈

您先前定义的验证函数可以稍作改进，让用户知道他们输入了意外值，并且该值已被修改，以便他们可以注意到并可能修改其输入。

Settings API 中相对不为人知的 add_settings_error() 函数可以处理这种情况。其用法如下：

```php
add_settings_error(
    'boj_myplugin_text_string',
    'boj_myplugin_text_error',
    'Incorrect value entered!',
    'error'
);
```

此函数调用会注册一条向用户显示的错误消息。第一个参数是此错误适用的设置标题。第二个参数是 HTML ID 标签。接着是错误消息本身，WordPress 会将其包含在适当的 <div> 和 <p> 标签中。最后一个参数是 HTML 类，可以是 'error' 或 'update'。

如适用，您可以通过用户通知来改进验证函数：

```php
function boj_myplugin_validate_options( $input ) {
    $valid['text_string'] = preg_replace(
        '/[^a-zA-Z0-9]/',
        '',
        $input['text_string'] );
    if ( $valid['text_string'] !== $input['text_string'] ) {
        add_settings_error(
            'boj_myplugin_text_string',
            'boj_myplugin_text_error',
            'Incorrect value entered!',
            'error'
        );
    }
    return $valid;
}
```

该函数现在会将验证后的数据与原始输入进行比较，如果两者不同，则会显示错误消息（参见图 7-3）。

![](img/faa0d738571cb7845db4182d73d9a51c_198_0.png)

图 7-3

## 向现有页面添加字段

您已了解如何为插件创建完整的设置页面及其在管理菜单中的关联条目。如果您的插件有很多设置且其管理页面显示大量内容，那么这样做是有意义的。

不过，有时为仅一两个插件选项添加新菜单条目并不值得。同样，Settings API 将证明很有用，它允许轻松将插件设置字段添加到现有的 WordPress 设置页面。

## 工作原理

两个内部函数 `do_settings_sections()` 和 `do_settings_fields()` 会被触发，以绘制先前注册的部分和字段，就像您在示例插件中所做的那样。

每个核心设置页面都会调用这两个函数，因此如果您知道它们的别名，可以挂钩到它们。

## 向现有页面添加部分

您之前的插件是在独立页面上添加整个新部分及其输入字段：现在您将其修改为将此内容插入 WordPress 的隐私设置页面。

```php
<?php
function boj_myplugin_admin_init(){
register_setting(
    'privacy',
    'boj_myplugin_options',
    'boj_myplugin_validate_options',
);
add_settings_section(
    'boj_myplugin_options',
    'My Plugin Settings',
    'boj_myplugin_section_text',
    'privacy'
);
add_settings_field(
    'boj_myplugin_text_string',
    'Enter text here',
    'boj_myplugin_setting_input',
    'privacy',
    'boj_myplugin_options'
);
}
?>
```

此函数现在将您的自定义部分添加到 'privacy' 部分中，该部分位于隐私设置页面内，如图 7-4 所示。将所有 'privacy' 实例替换为 'media'，您的部分将附加到媒体设置页面的末尾。

您仍需使用 register_setting() 对此设置进行白名单处理。省略此步骤会导致 WordPress 在提交表单时忽略该设置。

![](img/faa0d738571cb7845db4182d73d9a51c_199_0.png)





## 仅添加字段

当然，向现有页面添加仅一个字段且不添加节标题也是有意义的。现在修改上一示例中的函数：

```php
<?php
function boj_myplugin_admin_init() {
    register_setting(
        'privacy',
        'boj_myplugin_options',
        'boj_myplugin_validate_options'
    );
    add_settings_field(
        'boj_myplugin_text_string',
        'Enter text here',
        'boj_myplugin_setting_input',
        'privacy',
        'default'
    );
}?>
```

您的单个字段将添加到“privacy”节的“default”字段集中，如图 7-5 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_200_0.png)

图 7-5

## WordPress 节和设置字段

要向现有页面添加节，或向现有节添加字段，您只需要知道页面的别名名称。表 7-1 包含了 WordPress 3.0 设置页面中找到的所有节和字段集名称。

表 7-1：核心节和字段列表

| WordPress 设置页面 | 节名称 | 字段集名称 |
|---|---|---|
| 常规设置 (options-general.php) | 'general' | 'default' |
| 撰写设置 (options-writing.php) | 'writing' | 'default' 'remote_publishing' 'post_via_email' |
| 阅读设置 (options-reading.php) | 'reading' | 'default' |
| 讨论设置 (options-discussion.php) | 'discussion' | 'default', 'avatars' |
| 媒体设置 (options-media.php) | 'media' | 'default', 'embeds', 'uploads' |
| 隐私设置 (options-privacy.php) | 'privacy' | 'default' |
| 永久链接设置 (options-permalink.php) | 'permalink' | 'optional' |

## 用户界面考量

决定将插件设置添加到单独页面还是核心 WordPress 页面，通常取决于为适当的最终用户选择合适的用户界面。

为客户制作网站时，您可能专注于交钥匙式 CMS 解决方案的交付，而非解释什么是 WordPress 以及什么是扩展其功能的插件。将插件设置添加到核心设置页面可以增强其在 WordPress 后台中的集成度，因为它不会与其他核心设置有所不同。从客户的角度来看，您的插件就像任何其他内置功能一样是核心元素。

相反，如果您打算让插件供下载，则可以面向那些可能理解向核心功能集添加新功能概念的人群。这些人会自然地寻找可管理您插件的自定义菜单。如果您选择向现有页面添加字段，请务必明确告知用户，例如在插件文档中说明。

## 瞬态 API

您有时需要在数据库中存储易失性值。例如，设想一个插件，它会从在线广播网站检索当前正在播放的歌曲名称。本质上，此类数据的生命周期很短，因为它通常每三四分钟就会更改一次。

为了高效并避免过于频繁地轮询在线广播，您的插件可以获取歌曲标题，并在检查更新值之前至少保留三分钟。

瞬态 API 提供了一种在数据库中临时存储缓存数据的简单方法。它与选项 API 类似，但增加了过期时间属性，过期后选项将被视为已过期并被删除。

瞬态 API 使用三个函数：`set_transient()`、`get_transient()` 和 `delete_transient()`。在以下章节中，您将学习如何使用它们。

## 保存过期选项

假设您的插件已确定在线广播上的当前歌曲是由著名虚构乐队 WROX Hackers 演唱的 "I Heart WordPress"。您将保存此信息，并说明其有效期为 3 分钟：

```php
<?php
set_transient( 'boj_myplugin_song', 'I Heart WordPress', 180 );
?>
```

如您所见，与 `add_option()` 的类比显而易见：先是瞬态名称，然后是其值。此处的新增之处是一个以秒为单位的第三个参数，用于指示瞬态的有效期。

## 检索过期选项

在每次页面请求时，您的插件现在将获取此瞬态值：

```php
<?php
$song = get_transient( 'boj_myplugin_song' );
?>
```

函数 `get_transient()` 的行为如下：

- 如果瞬态存在且仍然有效，则返回其值。
- 如果瞬态已过期或从未设置过，则返回布尔值 false。

## 删除过期选项

要手动删除瞬态，请使用函数 `delete_transient()`：

```php
<?php
delete_transient( 'boj_myplugin_song' );
?>
```

如果成功，此函数返回 `true`；否则返回 `false`，例如当瞬态在数据库中找不到时。

使用瞬态不会使数据库杂乱，因为当您尝试获取其值时，已过期的瞬态会自动删除。通常，您不需要使用此函数，除非在卸载过程中。

## 使用瞬态的实际示例

现在看看您的插件会是什么样子。

![](img/faa0d738571cb7845db4182d73d9a51c_203_0.png)

```php
<?php
// Fetches from an online radio a song title currently on air
// boj_myplugin_fetch_song_title_from_radio()
// ... code to fetch data from the remote website
return $title;
}

// Get song title from database, using a 3 minute transient, and return it
function boj_myplugin_get_song_title() {
// Get transient value
$title = get_transient( 'boj_myplugin_song' );

// If the transient does not exists or has expired, refresh it
if (false === $title) {
    $title = boj_myplugin_fetch_song_title_from_radio();
    set_transient( 'boj_myplugin_song', $title, 180 );
}

return $title;
}?>
```

代码片段 plugin3-transients.php

`boj_myplugin_fetch_song_title_from_radio()` 函数将执行以下操作：

- 从远程广播网站获取数据
- 解析此数据以提取当前歌曲标题
- 返回此歌曲标题

此类任务超出了本章的范围，但您将在第 9 章中学习如何执行这些操作，第 9 章涉及 HTTP 请求。

函数 `boj_myplugin_get_song_title()` 是使用瞬态函数的完整示例：获取一个瞬态，如果为 false 则刷新其值并将其恢复。

## 技术细节

由于其易失性，瞬态受益于缓存插件，而常规选项则不然。例如，在使用 memcached（一种内存缓存系统）和 memcached 插件的服务器设置中，WordPress 将瞬态值存储在快速内存中，而不是数据库中。出于此原因，切勿假设瞬态存储在数据库中，因为它们可能根本不会存储在那里。

## 瞬态构思

每当您想要存储生存时间较短的数据时，可能都应该使用瞬态。以下是几个瞬态 API 完美应用的任务或插件功能示例：

- 客户希望显示其股价当前值的企业博客
- 当前 Facebook 好友数量
- Twitter 账户的最后一条推文
- 从 RSS 源获取的最新文章

## 保存每用户设置

插件为 WordPress 用户提供了更多选项，让他们对自己的网站有更多控制权。通常，插件会在设置菜单下添加一个页面，您可以在其中修改选项并调整 WordPress 的工作方式。

存在某些情况，在这种功能实现（即影响整个 WordPress 设置运行方式）并不理想。例如，在一个具有多个用户的单站点中，您可能希望允许每用户设置，而不是全局选项。

## 制作插件

想象一下，您最新的客户是一家既有英语员工又有西班牙语员工的公司。在为其企业内网 CMS（当然基于 WordPress）工作时，您的工作是允许员工选择 WordPress 后台界面显示的语言。

根据您的命名约定，您可以将此插件命名为 BOJ's Admin Lang，并使用 `boj_adminlang` 作为前缀。在学习如何使用保存和获取每用户设置所需的函数时，您可以构建此插件。

## 用户元数据

WordPress 数据库中有两个位置存储用户数据：

- 主要用于登录过程的核心信息（姓名、电子邮件地址、注册日期和密码）存储在表 `wp_users` 中。
- 元信息，即关于用户的其他数据（简介、联系信息、可视化编辑器偏好等）存储在表 `wp_usermeta` 中。

用户元数据表旨在存储与用户相关的任何内容，并易于扩展。为此，一组函数可轻松访问这些记录：`add_user_meta()`、`update_user_meta()`、`get_user_meta()` 和 `delete_user_meta()`。

这四个函数与选项 API 中的函数类似，但有一个有趣的变化：它们允许重复数据。





## 保存用户元数据

保存用户元数据的函数调用语法如下：

```php
<?php
add_user_meta( $user_id, $meta_key, $meta_value, $unique );
?>
```

其参数如下：

- $user_id — 在用户表中，用户通过一个整数（即其用户 ID）来标识。稍后你将了解如何获取用户的 ID。
- $meta_key 和 $meta_value — 元数据名称和值的键值对，类似于之前介绍的 add_option() 等函数。
- $unique — 可选，布尔值。如果为 true，则不能为给定用户添加多个同名元数据。其默认值为 false，意味着如果不指定该参数，则隐式允许重复的元数据键。为保证代码清晰，建议不要省略此参数。

之前介绍的各种选项类型必须是唯一的，但给定用户的多个元数据可以具有相同的键。例如，存储用户拥有的多本书名就很有意义：

```php
<?php
add_user_meta( 3, 'books', 'Professional WordPress', false );
add_user_meta( 3, 'books', 'I Love WP', false );
?>
```

根据上下文，也有必要声明特定元数据键需要是唯一的。回到 BOJ 的 Admin Lang：存储用户界面语言选择就是一个不能有多个值的设置示例：

```php
<?php
add_user_meta( 3, 'boj_adminlang_lang', 'es_ES', true );
?>
```

这表示用户 #3 希望界面使用 es_ES 区域设置进行翻译（有关区域设置的更多详细信息，请参见第 5 章“国际化”）。

## 更新用户元数据

函数 update_user_meta() 的语法如下：

```php
<?php
update_user_meta( $user_id, $meta_key, $meta_value, $prev_value );
?>
```

前三个参数现在很明显。如果指定了第四个参数，则指示应更新哪个元数据键。如果省略，则将更新该用户的所有带有此 $meta_key 的元数据。

在之前的示例中，你为用户 #3 保存了两个书名。现在将第二个标题更新为将 WP 替换为 WordPress：

```php
<?php
 update_user_meta( 3, 'books', 'I Love WordPress', 'I Love WP' );
 ?>
```

省略第四个参数将更新所有书名。回到你的多语言插件：由于此元数据键是唯一的，你不需要传递第四个参数。现在将用户 #3 的界面语言设置为空：

```php
<?php
 update_user_meta( 3, 'boj_adminlang_lang', '' );
 ?>
```

## 获取用户元数据

在用户加载 WordPress 后端界面之前，你的双语插件可以检查该特定用户是否有指示区域设置偏好的元数据。现在看看用户 #3 偏好什么：

```php
<?php
 $lang = get_user_meta( 3, 'boj_adminlang_lang', true );
 ?>
```

第一个和第二个参数是用户 ID 和元数据键。第三个参数稍微不那么明显：它是一个布尔值，指示你希望返回值是单个值（true）还是数组（false）。

你的仪表板语言插件存储名为 boj_adminlang_lang 的唯一元数据，因此你希望该唯一值作为字符串。要获取之前示例中的书籍列表，请将此第三个参数设置为 false 以获取以下数组。（结果显示为函数调用下方的注释。）

```php
<?php
 $book = get_user_meta( 3, 'books', false );
 // array( 'Professional WordPress', 'I Love WordPress' );
 ?>
```

## 删除用户元数据

你将学习使用的最后一个函数是 delete_user_meta()，如果成功则返回 true，否则返回 false（例如，当元数据键在数据库中找不到时）。其语法如下：

```php
<?php
 delete_user_meta( $user_id, $meta_key, $meta_value )
 ?>
```

你可以仅根据键，或根据键和值来匹配记录，以处理重复的元数据键。当你知道元数据键是唯一的时，可以省略第三个参数：

```php
<?php
delete_user_meta( 3, 'boj_adminlang_lang' );
?>
```

如果元数据键不是唯一的，如书名示例所示，你可以指定要删除的记录，或者简单地删除带有该键的所有记录：

```php
<?php
// Delete one record:
delete_user_meta( 3, 'books', 'I Love WordPress' );
// Delete all records:
delete_user_meta( 3, 'books' );
?>
```

## 获取用户 ID

你一直在阅读关于用户 ID 的内容，并在之前的示例中使用了 3，但如何获取当前用户 ID 呢？

WordPress 中的一些操作和过滤器会将当前用户 ID 作为参数传递，就像你从头构建双语插件时所看到的那样。如果当前用户 ID 未知，请使用以下代码：

```php
<?php
$user = wp_get_current_user();
$userid = $user->ID;
?>
```

在这段代码中，$user 成为一个包含当前用户所有已知数据的对象：登录名、电子邮件、管理区域权限、可视化编辑器偏好、元数据等等。该对象的一个属性是 ID，即你要找的整数。

## 向个人资料页面添加输入字段

由于你将存储每用户设置，创建全局插件选项页面没有意义。相反，你可以向每个用户的个人资料页面添加一个输入字段。个人资料页面会触发多个操作，如果你想向页面添加内容，可以挂钩到这些操作：

- 'personal_options' — 在“个人选项”部分末尾添加内容。
- 'profile_personal_options' — 在“个人选项”部分之后追加内容。
- 'show_user_profile' — 在“更新个人资料”按钮之前添加内容。

现在你可以在“个人选项”部分添加一个简单的下拉列表，用于在英语和西班牙语之间选择：

```php
<?php
// Add and fill an extra input field to user's profile
function boj_adminlang_display_field( $user ) {
    $userid = $user->ID;
    $lang = get_user_meta( $userid, 'boj_adminlang_lang', true );
    ?>
    <tr>
        <th scope="row">Language</th>
        <td>
            <select name="boj_adminlang_lang">
            <option value=""
            <?php selected( '', $lang ); ?>>English</option>
            <option value="es_ES"
            <?php selected( 'es_ES', $lang ); ?>>Spanish</option>
            </select>
        </td>
    </tr>
    <?php
}
// Trigger this function on 'personal_options' action
add_action( 'personal_options', 'boj_adminlang_display_field' );
?>
```

操作 'personal_options' 将用户对象传递给你的自定义函数 `boj_adminlang_display_field()`。你的函数获取用户 ID、用户元数据中的语言偏好，然后输出添加选择输入字段的 HTML，如图 7-6 所示。

输入字段使用 WordPress 的函数 `selected()` 根据之前保存的用户选择自动选择适当的选项。

![](img/faa0d738571cb7845db4182d73d9a51c_208_0.png)

图 7-6

在个人资料页面上，你需要监控表单提交并验证用户是否输入了任何自定义元数据。为此，你可以依赖操作 'personal_options_update' 并检查 $_POST 数据：

```php
<?php
// Monitor form submits and update user's setting if applicable
function boj_adminlang_update_field( $userid ) {
    if ( isset( $_POST['boj_adminlang_lang'] ) ) {
        $lang = $_POST['boj_adminlang_lang'] == 'es_ES' ? 'es_ES' : '';
        update_user_meta( $userid, 'boj_adminlang_lang', $lang );
    }
}
add_action( 'personal_options_update', 'boj_adminlang_update_field' );
?>
```

插件的可见部分现在已完成：每个用户个人资料页面上的自定义字段用于询问并保存偏好设置。

注意你如何使用三元运算符来缩短代码。以下单行：

```php
<?php
$lang = $_POST['boj_adminlang_lang'] == 'es_ES' ? 'es_ES' : '';
?>
```

等效于更长的结构：

```php
<?php
if ( $_POST['boj_adminlang_lang'] == 'es_ES' ) {
    $lang = 'es_ES';
} else {
    $lang = '';
}
?>
```

## BOJ 的 Admin Lang 插件

现在你只需要确保管理区域确实按用户意愿进行翻译。每当 WordPress 需要知道使用什么语言时，其内部函数 get_locale() 在应用过滤器后返回区域设置。来自 WordPress 源代码，文件 wp-includes/l10n.php：

```php
<?php
return apply_filters( 'locale', $locale );
?>
```

你需要做的是挂钩到此过滤器并返回存储在用户元数据中的区域设置。

包含此函数及其标题的完整插件将如下所示：

```php
<?php
/**
 * Plugin Name: Per User Setting example
 * Plugin URI: http://example.com/
```



描述：允许在管理区域中选择英语或西班牙语
作者：WROX
作者 URI：http://wrox.com
/*

```
// Return user's locale
function boj_adminlang_set_user_locale() {
    $user = wp_get_current_user();
    $userid = $user->ID;
    $locale = get_user_meta( $userid, 'boj_adminlang_lang', true );
    return $locale;
}

// Trigger this function every time WP checks the locale value
add_filter( 'locale', 'boj_adminlang_set_user_locale' );

// Add and fill an extra input field to user's profile
function boj_adminlang_display_field( $user ) {
    $userid = $user->ID;
    $lang = get_user_meta( $userid, 'boj_adminlang_lang', true );
    ?>

    <tr>
    <th scope="row">Language</th>
    <td>
    <select name="boj_adminlang_lang">
    <option value=""
    <?php selected( '', $lang ); ?>English</option>
    <option value="es_ES"
    <?php selected( 'es_ES', $lang ); ?>Spanish</option>
    </select>
    </td>
    </tr>
    <?php
}

add_action( 'personal_options', 'boj_adminlang_display_field' );

// Monitor form submits and update user's setting if applicable
function boj_adminlang_update_field( $userid ) {
    if( isset( $_POST['boj_adminlang_lang'] ) ) {
    $lang = $_POST['boj_adminlang_lang'] == 'es_ES' ? 'es_ES' : '';
    update_user_meta( $userid, 'boj_adminlang_lang', $lang );
    }
}

add_action( 'personal_options_update', 'boj_adminlang_update_field' );
?>
```

现在激活插件，选择西班牙语选项……¡olé！，你的博客现在会说西班牙语了，如图 7-7 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_211_0.png)

图 7-7

> 要使此插件正常工作，WordPress 安装需要包含可从 http://es.wordpress.org/ 获取的西班牙语翻译文件。将 es_ES 文件放在 wp-content/languages 目录中（您可能需要先创建该目录）。

## 每用户设置：最佳实践

如果要让插件存储每用户设置，请确保它包含以下属性：

- 在 WordPress 中视觉上集成良好
- 实现明智

视觉集成——因为您要向个人资料页面添加内容，此类内容必须与原始 WordPress 界面的外观和感觉相匹配。使用适当的 HTML 和类，如插件示例所示。比以往任何时候都更需要，您的插件设置看起来会像核心设置，因为您不会创建额外的管理页面，因此请务必使其完美集成。

明智的实现——有时，拥有一个独立的插件选项页面，或向 WordPress 设置页面添加一些选项（使用全局设置而非每用户设置）更有意义。大多数 WordPress 博客都是单用户博客，用户可能不会前往个人资料页面查看新设置。

## 在自定义表中存储数据

在本章中，您迄今已学习如何存储和管理标准选项、过期选项和用户元数据。WordPress 自带若干数据库表，在大多数情况下，您想要存储的任何内容都可以完美地适配这些表。不过，仍可能存在需要创建自定义表以保存和获取数据的情况。

### 数据类型

您可以存储以下两种类型的记录：

- 设置信息
- 收集的数据

设置信息通常是插件选项：用户首次安装插件时会配置并保存一些设置；未来可能会修改这些设置，但记录数量不会增长。这通常是需要存储在选项表中的内容。

收集的数据是用户继续使用您的博客时添加的信息。此数据可能与帖子、评论或任何 WordPress 组件相关。随时间扩展的数据可能适合存储在自定义表中。

### WordPress 的标准表

WordPress 安装 11 个表，特别是更有可能存储大量自定义数据的表；默认名称如下：

- `wp_posts` — 站点的内容
- `wp_postmeta` — 帖子元数据
- `wp_commentmeta` — 评论元数据
- `wp_usermeta` — 用户元数据
- `wp_options` — 选项

这些表不仅可以存储您需要存储的几乎所有内容，而且都带有用于保存和获取数据的便捷 API 函数。尝试将您想要存储的信息与元数据表关联起来。

有时您需要跳出常规思维，才能意识到某个特定表完全适合存储您的数据。例如，考虑存储自定义菜单的 `wp_posts` 表，起初您可能不会将其视为一种特定的文章类型。

这一点无论如何强调都不为过：在 99% 的情况下，这些表就足够了，大多数时候您都会将数据存储在选项表中。

### 创建自定义表

想象一个统计插件，它可以存储博客中每位访客的 IP 地址和时间戳。该插件需要一个包含三个字段的自定义表，如表 7-2 所示。

### 表 7-2：数据集结构和类型

| HIT_ID | HIT_IP | HIT_DATE |
| :--- | :--- | :--- |
| int(11) NOT NULL AUTO_INCREMENT | varchar(100) NOT NULL | datetime |

创建此类表结构的 SQL 语句如下：

```
CREATE TABLE `wp_hits` (
 `hit_id` INT( 11 ) NOT NULL AUTO_INCREMENT ,
 `hit_ip` VARCHAR( 100 ) NOT NULL ,
 `hit_date` DATETIME
);
```

您现在可以使用一个强大的内置 WordPress 工具：函数 `dbDelta()`。此函数默认未加载，因此您需要在插件中手动包含它。现在创建您的自定义表：

```
<?php
$tablename = $wpdb->prefix . 'hits';
$sql = "CREATE TABLE `$tablename` (
 `hit_id` INT( 11 ) NOT NULL AUTO_INCREMENT ,
 `hit_ip` VARCHAR( 100 ) NOT NULL ,
 `hit_date` DATETIME
);";
require_once( ABSPATH . 'wp-admin/includes/upgrade.php' );
dbDelta($sql);
?>
```

您刚刚完成了以下操作：

1. 获取数据库表前缀，并使用它为自定义表命名。
2. 定义一条 SQL 语句，每个字段占一行。
3. 包含定义函数 `dbDelta()` 的文件。
4. 运行此函数。

在 wp-config.php 中，WordPress 站点所有者可以定义自定义数据库表前缀，默认值为 `wp_`。创建自定义表时，不要硬编码其全名，而应始终使用 `$wpdb->prefix`。

### 检查表是否已存在

在创建表之前，您可能需要先检查其是否存在。为此，请将 SQL 命令 SHOW TABLE 的结果与实际表名进行比较：

```
<?php
$tablename = $wpdb->prefix . 'hits';
if ( $wpdb->get_var( "SHOW TABLES LIKE '$tablename'" ) != $tablename ) {
    // table does not exist!
}
?>
```

函数 dbDelta() 在尝试创建或更新表之前包含表存在性检查。自行执行此操作有时很有意义，例如用于确定您的插件是否需要包含一个原本不需要的、包含升级函数的文件。

### 更新自定义表的结构

函数 dbDelta() 的强大之处在于它能够使用与创建表相同的语法来更新表：如果找到表，它会检查当前表结构，将其与所需的表结构进行比较，并根据需要添加或修改表。

这可以使您的代码更易于维护：安装和升级函数实际上共享这一个函数调用。

回到您的统计插件：您现在可以添加第四个字段来存储已访问的 WordPress 帖子 ID。您还可以通过在第一个字段 hit_id 上设置主键来改进表结构。

以下是完整的创建和升级函数：

```
<?php
// Create / Update the custom table
function boj_hits_create_table() {
    global $wpdb;

    $tablename = $wpdb->prefix . 'hits';

    $sql = "CREATE TABLE `$tablename` (
        `hit_id` int(11) NOT NULL AUTO_INCREMENT,
        `hit_ip` varchar(100) NOT NULL,
        `hit_date` datetime NOT NULL,
        `post_id` int(11) NOT NULL,
        PRIMARY KEY (`hit_id`)
        );";

    require_once( ABSPATH . 'wp-admin/includes/upgrade.php' );
    dbDelta( $sql );
}
?>
```





别忘了在你的函数中引入全局作用域中的 $wpdb 对象。

## dbDelta() 成功使用技巧

函数 dbDelta() 使用起来可能比较棘手。MySQL 对语法错误或近似语法的容忍度有限，dbDelta() 也是如此，它本质上是一个包装函数。哪怕只有一个空格（缺失或多余），都可能导致函数调用失败，有时甚至会静默失败。

## 注意你的 SQL 语法和风格

dbDelta() 很敏感，需要仔细格式化 SQL 语句：

- 在 SQL 语句中将每个字段单独放一行。
- 使用关键字 KEY 而非其同义词 INDEX。
- 在 MySQL 关键字之间不要使用多余空格。

确保 SQL 语句格式整洁的最简单方法是在 phpMyAdmin 等工具中设计表格（参见第 18 章“开发者工具箱”），然后导出表结构，如图 7-8 所示。生成的 SQL 通常会以适合 dbDelta() 的方式进行格式化和缩进。

![](img/faa0d738571cb7845db4182d73d9a51c_215_0.png)

图 7-8

## 在调试沙箱中检查返回值

dbDelta() 在成功或出错时不会输出任何消息，但它会返回一些关于其执行操作的有价值信息。

你不能让插件安装函数显示调试信息，因为这可能会触发致命错误并阻止插件激活。相反，创建一个简单的沙箱来测试你的函数并使用 print_r() 检查 dbDelta() 的结果很容易。

在测试安装的 WordPress 根目录中，创建一个名为 testsql.php 的空文件，并粘贴以下代码：

```
<?php
require( './wp-load.php' );
?>
<pre>
<?php
$wpdb->show_errors();
$tablename = $wpdb->prefix . "hits";
$sql = "CREATE TABLE `$tablename` (
    'hit_id' int(11) NOT NULL AUTO_INCREMENT,
    'hit_ip' varchar(100) NOT NULL,
    'hit_date' datetime,
    'post_ID' int(11) NOT NULL,
    PRIMARY KEY  ( hit_id )
);";
require_once( ABSPATH . 'wp-admin/includes/upgrade.php' );
var_dump( dbDelta($sql) );
$wpdb->print_error();
?>
</pre>
```

此文件加载 WordPress 环境，然后运行你的安装代码。在浏览器中访问此文件（例如 http://example.com/testsql.php），你可以看到类似以下的结果：

```
Array
(
    ['wpb_hits'] => Created table 'wpb_hits'
)
```

如果你的 SQL 语句不正确，返回的数组将为空。请注意，你还在文件顶部显式开启了错误回显，并打印了最后的 SQL 错误（如果有）。

## 测试运行你的 SQL 语句

函数 dbDelta() 接受两个参数：一个必需的 SQL 语句和一个可选的布尔值，若设置为 false 可防止语句实际执行：

```
<?php
// Execute statement and print execution result
var_dump( dbDelta( $sql ) );

// Test-run statement without executing it, and print result
var_dump( dbDelta( $sql, false ) );
?>
```

你可能永远不会在生产环境（客户站点或已发布的插件中）使用这个可选参数，但正如刚才所示，它在沙箱中可以是一个有用的调试选项。

## 访问你的自定义表

现在你的自定义表已创建，可以使用全局 $wpdb 对象访问它。以下代码片段展示了标准 SQL 查询：

```
<?php
$tablename = $wpdb->prefix . "hits";

// Insert a record
$newdata = array(
    'hit_ip' => '127.0.0.1',
    'hit_date' => current_time( 'mysql' ),
    'post_id' => '123'
);

$wpdb->insert(
    $tablename,
    $newdata
);

// Update a record
$newdata = array( 'post_id' => '456' );
$where = array( 'post_id' => '123', 'hit_id' => 1 );
$wpdb->update( $tablename, $newdata, $where );

?>
```

有关如何详细使用 wpdb 类，请参阅第 6 章。

## 总结

保存数据是编写插件的关键部分：它使用户能够自定义和个人化设置你的插件，用户会欣赏能够微调新功能的能力。使用这里描述的函数，你可以用高效、简洁且面向未来的代码，将插件无缝集成到 WordPress 中。

## 用户

### 本章内容

- 使用用户和用户函数
- 添加、更新和检索用户数据
- 为角色和功能进行开发
- 使用用户权限限制访问
- 自定义用户角色

就在几年前，关于用户的章节可能不会让潜在的插件开发者感到太兴奋。当时，WordPress 主要被用作纯博客系统，由一名或几名博主撰写文章。开发与用户系统集成的插件很可能不会在插件社区为你赢得太多人气。

如今，WordPress 支持许多拥有数千甚至数十万用户的大型网站。了解 WordPress 如何处理用户，现在已成为任何插件开发者工具箱中的重要工具。你将在许多插件中处理各种用户场景。

或许更重要的是，理解角色和功能系统对于开发稳健且安全的插件至关重要。角色和功能定义了用户在使用 WordPress 创建的各个站点中可以执行的操作。

人们使用 WordPress 构建私有会员网站、社交网络、在线报纸、医疗数据库、教育中心等。所有这些网站可能都需要插件来处理用户和权限。为这类网站创建插件时，确保使用正确的 WordPress 函数非常重要，以免将私有信息显示给没有权限查看的用户。

本章为你提供在 WordPress 用户、角色和功能系统中工作的工具，并向你展示它们如何在 WordPress 环境中相互交互。

## 使用用户

在 WordPress 中，用户是为网站注册了唯一用户名的人。“用户”一词不应与“访客”混淆。访客是指没有账户而阅读网站的人。本章主要关注注册用户。

所有 WordPress 安装至少有一个用户。这就是安装 WordPress 并最初进行设置的人。这个账户传统上被称为“admin”用户，因为旧版 WordPress 会自动创建用户名为“admin”的账户。如今，WordPress 在注册时允许使用不同的用户名。

> 有些旧插件依赖于存在名为“admin”的用户账户，这在过去是错误的，现在也是错误的。永远不要假设特定用户名正在使用，也永远不要假设如果用户名正在使用，该用户就拥有特定权限。

## 用户函数

WordPress 有许多用于处理用户的函数。在本节中，你将学习如何使用其中一些基本函数。

> 许多用户函数在插件加载后才会加载，且当前用户要在 init 动作钩子（参见第 3 章“钩子”）之后才会经过身份验证。在 WordPress 流程中，在 init 之前使用用户函数很可能会导致致命错误。

## is_user_logged_in()

is_user_logged_in() 函数是一个条件标签，可让你检查用户是否已登录到网站。它根据当前用户是否有 ID 返回 true 或 false。它也是可插拔的，因此你可以创建自定义 is_user_logged_in() 函数来完全覆盖其功能。已登录的人是用户，未登录的人是访客。

在以下示例中，你将根据此函数的返回值在站点页脚为用户显示一条消息。已登录的用户将看到一条消息，未登录的用户将看到另一条消息。

```
<?php
add_action( 'wp_footer', 'boj_footer_user_logged_in' );
function boj_footer_user_logged_in() {
if ( is_user_logged_in() )
    echo 'You are currently logged into this site.';
else
    echo 'You are not logged into the site.';
}
?>
```

此函数很重要，因为它使你只在需要时运行特定代码。虽然它很有用，但在插件中进行更具体的检查时，你可能更多依赖功能（参见本章“角色和功能”部分）。

## get_users()

get_users() 函数允许你根据通过 $args 参数传递给函数的参数从数据库查询用户。$args 参数是一个参数数组，你可以定义它来限制函数返回的用户。

```
<?php
get_users( $args );
?>
```

查询一组用户后，你会得到一个数组，可以根据结果执行某些特定功能。例如，你可以根据用户注册网站的日期显示用户列表。

$args 参数为限制查询中返回哪些用户提供了许多选项。该参数是可选的，如果你不定义任何参数，它将返回所有用户。

- blog_id — 获取网络中特定站点注册的用户。这仅对多站点安装有用（第 15 章“多站点”）。默认为当前站点 ID。
- role — 用户角色的名称。默认为空字符串，使用所有角色。
- meta_key — $wpdb->usermeta 表中的元键。
- meta_value — $wpdb->usermeta 表中的元值。
- meta_compare — 用于与 meta_value 参数进行比较的条件运算符。一些值为 =、!=、>、>=、< 和 <=。
- include — 要在查询中特定包含的用户 ID 数组。
- exclude — 应从查询中排除的用户 ID 数组。
- search — 用于搜索用户的字符串。搜索将在 $wpdb->users 表的 user_login、user_nicename、user_email、user_url 和 display_name 字段中进行。
- orderby — 用于对用户进行排序的字段。默认为 login。你也可以按 email、url、registered、name、user_login 和 post_count 排序。
- order — 是按升序 (ASC) 还是降序 (DESC) 对用户进行排序。默认为 ASC。





- offset — 在从数据库获取用户之前，查询中要跳过的用户数量。

- number — 一个整数，用于将用户查询限制为特定数量的用户。默认情况下，将返回与给定参数匹配的所有用户。

是时候好好利用 get_users() 函数了。在本节中，你将构建一个小型插件，根据给定角色显示所有用户的头像（用户照片）。这个插件将是一个简单的函数，允许插件用户输入想要显示用户头像的角色。

![](img/faa0d738571cb7845db4182d73d9a51c_221_0.png)

```php
<?php
/*
Plugin Name: User Avatars
Plugin URI: http://example.com
Description: Displays user avatars based on role.
Author: WROX
Author URI: http://wrox.com
*/

function boj_user_avatars( $role = 'subscriber' ) {
/* Get the users based on role. */
$users = get_users(
array(
'role' => $role
)
);

/* Check if any users were returned. */
if ( is_array( $users ) ) {
/* Loop through each user. */
foreach ( $users as $user ) {
/* Display the user's avatar. */
echo get_avatar( $user );
}
}
}
?>
```

代码片段 boj-user-avatars.php

在实际站点上使用此插件时，插件用户需要使用以下代码并输入角色名称。此示例使用 editor 作为角色。

```php
<?php
boj_user_avatars( 'editor' );
?>
```

## get_users_of_blog()

如果需要获取博客的所有用户，不必使用上一节中的 `get_users()` 函数。`get_users_of_blog()` 函数返回当前正在查看的博客中注册的所有用户 ID 的数组。

```php
<?php
get_users_of_blog( $id );
?>
```

该函数接受一个参数：`$id`。此参数仅在多站点设置中有用，其中 `$id` 将是特定站点 ID。

在下一个示例中，你将创建一个函数来列出博客的所有用户。此列表显示用户的姓名并链接到用户的存档页面。

```php
<?php
function boj_list_users_of_blog() {

    /* Get the users of the current blog. */
    $users = get_users_of_blog();

    /* Check if users are returned. */
    if ( !empty( $users ) ) {

        /* Open the users list. */
        echo '<ul class="users-list">';

        /* Loop through each user returned. */
        foreach ( $users as $user ) {

            /* Create a list item linking to the user archive page. */
            echo "<li><a href=" . get_author_posts_url( $user->ID ) . ">";
            echo get_the_author_meta( 'display_name', $user->ID );
            echo "</a></li>";
        }

        /* Close the users list. */
        echo '</ul>';
    }
}
?>
```

现在你有一个用于创建博客所有用户漂亮列表的函数。你可以通过调用 `boj_list_users_of_blog()` 函数，将此功能构建为短代码（参见第 10 章，“短代码 API”）或小部件（参阅第 4 章）。你也可以让插件用户在希望用户列表在其主题中出现的位置输入以下代码。

```php
<?php boj_list_users_of_blog(); ?>
```

## count_users

count_users() 函数使你能够统计站点的用户数量。它会跟踪所有用户的总数以及每个角色的用户数量。它接受一个名为 $strategy 的单个参数，该参数决定用户的计数方式，且可以是两个值之一。

- time — 此值占用 CPU 资源较多，且为默认值。
- memory — 此值占用内存资源较多。

使用下一个代码示例，你可以获取站点的用户数量。然后列出站点的总用户数，接着是每个角色的用户数量。

```php
<?php
/* Get the user counts. */
$user_count = count_users();

/* Open an unordered list. */
echo '<ul class="user-counts">';

/* List the total number of users. */
echo '<li>Total users: ' . $user_count['total_users'] . '</li>';

/* Loop through each of the roles. */
foreach ( $user_count['avail_roles'] as $role => $count ) {
    /* List the role and its number of users. */
    echo '<li>' . $role . ': ' . $count . '</li>';
}

/* Close the unordered list. */
echo '</ul>';
?>
```

## 创建、更新和删除用户

WordPress 有一个内置的用户界面，用于创建、更新和删除用户，大多数人都会使用它。但是，你可能会遇到这种情况：需要创建一个插件来处理正常 WordPress 界面之外的这些事项。

以下是你需要编写插件来处理此事项的一些示例：

- 客户需要从不同系统将数千名用户导入 WordPress，逐个创建这些用户是不可行的。
- 你正在构建一个社交网络插件，需要一个前端界面来注册用户帐户。
- 一个允许管理员以快速高效的方式批量编辑/更新各种形式用户数据的插件。
- 你需要创建一个侧边栏小部件，用于多个 WordPress 主题来处理用户注册。

到现在为止，你应该已经明白，处理用户时跳出标准 WordPress 界面可能有很多原因。虽然你不会使用标准界面，但你将使用 WordPress 方便地提供的用于执行此类操作的标准函数。

## wp_insert_user

wp_insert_user() 函数将新用户插入数据库。如果将用户 ID 传递给该函数，它还会处理当前注册用户帐户的更新。

该函数有一个参数：$userdata。这是一个参数数组，用于将数据输入到特定用户的 $wpdb->users 和 $wpdb->usermeta 表中。

```php
<?php
wp_insert_user( $userdata );
?>
```

- ID — 当前用户的 ID。仅在更新用户时才应使用此项。WordPress 会自动创建新用户 ID。
- user_pass — 新用户帐户的密码。
- user_login — 这是用户的“用户名”。这是必需参数，如果不唯一会返回错误。
- user_nicename — 用于永久链接到用户存档等内容的替代名称。默认为 user_login 参数。
- user_url — 用户个人网站的链接。
- user_email — 用户的电子邮件地址。这是必需参数，如果未提供或电子邮件地址已被使用，则会返回错误。
- display_name — 要为用户显示的名称。默认为 user_login 参数。
- nickname — 用户的昵称。默认为 user_login 参数。
- first_name — 用户的名。
- last_name — 用户的姓（姓氏）。
- description — 描述用户的传记信息参数。
- rich_editing — 撰写文章时是否使用可视化编辑器。默认设置为 true。
- user_registered — 用户注册的日期和时间。如果未提供参数，WordPress 会自动将其设置为当前日期和时间。
- role — 用户应具有的角色。默认为站点管理员在 WordPress 选项中设置的默认角色。
- admin_color — WordPress 管理区域的配色方案。
- comment_shortcuts — 用户在审核评论时是否应使用键盘快捷键。默认为 false。

现在，你可以使用这些参数并通过 `wp_insert_user()` 函数创建新用户。你可以组合使用前面的参数，但请确保使用必需参数（`user_login`、`user_pass` 和 `user_email`）。你接下来创建的用户具有“editor”角色，名为 Wrox。你还可以通过显示 WordPress 生成的错误消息来确保用户已创建，以防出现问题。

创建一个名为 `boj-insert-user.php` 的新插件文件，并使用以下代码创建一个插件，该插件将使用 `wp_insert_user()` 函数将新用户插入数据库。

![](img/faa0d738571cb7845db4182d73d9a51c_225_0.png)

```php
<?php
/**
 * Plugin Name: Insert User
 * Plugin URI: http://example.com
 * Description: Plugin that inserts a user.
 * Version: 0.1
 * Author: WROX
 * Author URI: http://wrox.com
 */
/* Insert the new user on the 'init' hook. */
add_action( 'init', 'boj_insert_user' );

/* Inserts a new user. */
function boj_insert_user() {
/* Do nothing if the 'wrox' username exists. */
if ( username_exists( 'wrox' ) )
return;

/* Set up the user data. */
$user_data = array(
'user_login' => 'wrox',
'user_email' => 'wrox@example.com',
'user_pass' => '123456789',
'user_url' => 'http://example.com',
'display_name' => 'Wrox',
'description' => 'Loves to publish awesome books on WordPress!',
'role' => 'editor'
);

/* Create the user. */
$user = wp_insert_user( $user_data );

/* If the user wasn't created, display the error message. */
if ( is_wp_error( $user ) )
echo $user->get_error_message();
}
?>
```





## wp_create_user

你可能会疑惑，既然 `wp_insert_user()` 可以完成工作，为什么还有一个名为 `wp_create_user()` 的函数。这个函数实际上可以作为一个有用的替代方案，让你快速创建新用户，而无需担心处理 `wp_insert_user()` 的所有参数。

```php
wp_create_user( $username, $password, $email );
```

这个函数让你只需输入创建用户所需的最少参数，极大地简化了用户创建过程。如果你没有其他想要输入的数据，它尤其有用。

- $username — 用户的唯一登录名。
- $password — 用户用于登录网站的密码。
- $email — 用户账户的唯一电子邮件地址。

使用下面的代码，你可以创建一个名为 wrox2 的新用户。该用户将获得网站管理员设置的默认用户角色。创建一个名为 boj-create-user.php 的新插件文件，并使用以下代码通过 `wp_create_user()` 函数创建新用户。

![](img/faa0d738571cb7845db4182d73d9a51c_226_0.png)

```php
<?php
/*
Plugin Name: Create User
Plugin URI: http://example.com
Description: Plugin that creates a user.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Create the new user on the 'init' hook. */
add_action( 'init', 'boj_create_user' );
/* Creates a new user. */
function boj_create_user() {
	/* Do nothing if the 'wrox2' username exists. */
	if ( username_exists( 'wrox2' ) )
		return;
	/* Create the 'wrox2' user. */
	wp_create_user(
		'wrox2',
		'123456789',
		'wrox2@example.com'
	);
}
?>
```

## wp_update_user

这是另一个可以使用 `wp_insert_user()` 完成的函数。这个函数是它的包装函数，有一个重要的区别：如果更新了用户密码（user_pass 参数），该函数会自动重置用户浏览器的 cookie。

```php
wp_update_user( $userdata );
```

这个函数接受一个名为 $userdata 的单个参数，它接受与 `wp_insert_user()` 部分中涵盖的所有相同参数。但是，ID 参数是更新用户所必需的。如果没有 ID 参数，将创建一个新用户。

在下一个示例中，你将使用 `wp_update_user()` 函数强制当前登录的用户在管理后台使用“fresh”配色方案。这对于确保所有用户在管理后台拥有一致的体验非常有用。创建一个名为 boj-force-admin-color.php 的新文件，并使用以下代码更新用户。

![](img/faa0d738571cb7845db4182d73d9a51c_227_0.png)

```php
<?php
/**
Plugin Name: Force Admin Color
Plugin URI: http://example.com
Description: Forces the 'fresh' admin color scheme.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Only load change the color scheme in the admin. */
add_action( 'admin_init', 'boj_force_admin_color' );
/* Forces the current user to use the 'fresh' admin color. */
function boj_force_admin_color() {
/* Get the current user object. */
$User = wp_get_current_user();
/* If the $User variable is not empty, continue. */
if ( !empty( $User ) ) {
/* Get the user's admin color scheme. */
$admin_color = get_user_meta( $User->ID, 'admin_color', true );
/* If the admin color is not 'fresh', change it. */
if ( $admin_color != 'fresh' ) {
/* Set up the user data. */
$Userdata = array(
'ID' => $User->ID,
'admin_color' => 'fresh'
);
/* Update the user. */
wp_update_user( $userdata );
}
}
?>
```

*代码片段 boj-force-admin-color.php*

## wp_delete_user

`wp_delete_user()` 函数与之前的用户函数略有不同，因为它仅存在于 WordPress 管理后台。因此，你应该仅在管理后台中调用该函数。否则，你会得到一个 PHP 错误。

```php
wp_delete_user( $user_id, $reassign );
```

该函数用于删除单个用户，并将其帖子和链接重新分配给备用用户。它接受两个参数。

- $user_id — 要删除的用户的 ID。
- $reassign — 要将其设置为你正在删除的用户已发布的帖子和链接作者的用户的 ID。如果未设置此参数，帖子和链接将从数据库中删除。

在下一个示例中，你将删除 ID 为 100 的用户，并将该用户的帖子和链接重新分配给 ID 为 1 的用户。

```php
<?php
/* Delete user 100 and assign posts to user 1. */
wp_delete_user( 100, 1 );
?>
```

## 用户数据

WordPress 中的用户数据保存在数据库的两个不同表中：$wpdb->users 和 $wpdb->usermeta。users 表保存 WordPress 正常运行所需的用户信息。usermeta 表用于存储用户的其他元数据。你有时需要在插件中加载、创建、更新和删除这些数据。

在使用 users 表中的用户数据时，你会处理网站上每个用户设置的几个不同值。

- ID — 注册用户的 ID。
- user_login — 登录名（用户名）。
- user_pass — 用户的密码。请注意，你绝不应该公开显示此信息。
- `user_nicename` — 用于 URL 的用户登录名的“美观”版本。
- `user_url` — 用户的网站地址。
- `user_email` — 用户的电子邮件地址。未经用户许可，你绝不应该公开显示此信息。
- `user_registered` — 用户注册网站的日期。
- `display_name` — 用户希望显示的名称。

## get_userdata

`get_userdata()` 函数用于从 users 表中获取用户的数据。它也会返回 usermeta 表中的数据，但 WordPress 有其他函数（将在后面介绍）用于获取此信息。它接受一个名为 $user_id 的单个参数，即网站上注册用户的 ID。如果找到用户，它将返回一个用户数据对象；如果未找到用户，则返回 false。

请记住，此函数也可以返回元数据，但你不必担心使用此函数来显示元数据。这将在本章后面介绍。

假设你需要一个函数来快速显示特定用户的姓名和网站地址。使用以下代码创建一个函数来显示这些数据。

```php
<?php
function boj_display_user_website( $user_id ) {
    /* Get the user data. */
    $data = get_userdata( $user_id );

    /* Check if data was returned. */
    if ( !empty( $data ) ) {
        /* Check if a URL has been given. */
        if ( !empty( $data->user_url ) ) {
            /* Display the user display name and URL. */
            echo $data->display_name . ': ' . $data->user_url;
        }
    }
}
?>
```

现在你可以使用 `boj_display_user_website()` 函数，通过将用户 ID 作为 $user_id 参数输入，来显示任何用户的姓名和网站地址。例如，你可以使用以下代码显示 ID 为 100 的用户的这些信息。

```php
<?php
boj_display_user_website( 100 );
?>
```

## wp_get_current_user

`wp_get_current_user()` 函数从 `users` 表中获取当前登录用户的用户数据。当特定用户登录网站时，它可用于显示信息。该函数不接受任何参数，并返回一个用户数据对象。

在下一个示例中，你将根据用户的显示名称在 WordPress 管理后台页脚显示欢迎消息。

```php
<?php
/** Display user welcome message in the admin footer. */
add_action( 'in_admin_footer', 'boj_user_welcome_message' );

function boj_user_welcome_message() {
    /* Get the current user's data. */
    $data = wp_get_current_user();

    /* Display a message for the user. */
    echo "Hello, {$data->display_name}.<br />";
}
?>
```

## get_currentuserinfo

`get_currentuserinfo()` 函数与上一节中的函数类似。`wp_get_current_user()` 实际上会调用它来获取用户的信息。两个函数之间的最大区别在于，`get_currentuserinfo()` 不返回变量。相反，它设置一个名为 `$current_user` 的全局变量。

在大多数场景中，`wp_get_current_user()` 函数更可取。但是，这两个函数都是可插入的（你可以创建自己的函数版本），因此在构建会覆盖这些函数的插件时，需要考虑这一点。

以下是你可以用来显示当前用户注册日期的代码。创建一个名为 `boj-user-registration-date.php` 的新插件文件，并使用该代码在管理后台页脚中显示网站用户的注册日期。

![](img/faa0d738571cb7845db4182d73d9a51c_230_0.png)

```php
<?php
/** Plugin Name: User Registration Date
Plugin URI: http://example.com
Description: Displays user's registration date in admin footer.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/

/** Display user registration date in the admin footer. */
```





```php
add_action( 'in_admin_footer', 'boj_display_user_registration_date' );

function boj_display_user_registration_date() {
    /* Globalize the $current_user variable. */
    global $current_user;

    /* Call the current user function. */
    get_currentuserinfo();

    /* Format user registration date. */
    $date = mysql2date( 'F j, Y', $current_user->user_registered );

    /* Display the user's registration date. */
    echo "You registered on ($date).<br />";
}
?>
```

代码片段 boj-user-registration-date.php

## count_user_posts

如果您需要统计用户撰写的文章数量，请使用 count_user_posts() 函数。该函数仅统计“post”文章类型的文章数量。例如，它不统计页面或自定义文章类型的条目数量。它接受一个 $user_id 参数，即要统计其文章数量的用户 ID。

假设您有一个基于每个用户撰写文章数量的用户评级系统。您希望为撰写 25 篇文章的用户授予“银”级评级，或为撰写 50 篇文章的用户授予“金”级评级。为此，您只需在保存文章时执行代码。创建一个名为 boj-user-ratings.php 的新插件文件，并使用以下代码更新已登录用户的评级。请记住，用户的评级仅在保存文章时作为用户元数据保存。（有关如何处理元数据的详细信息，请参见用户元数据部分。）

![](img/faa0d738571cb7845db4182d73d9a51c_231_0.png)

```php
<?php
/*
Plugin Name: User Ratings
Plugin URI: http://example.com
Description: Updates user rating based on number of posts.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/

/* Only update the user rating when a post is saved. */
add_action( 'save_post', 'boj_add_user_rating' );

function boj_add_user_rating() {
    /* Get the current user. */
    $user = wp_get_current_user();

    /* Get the current user rating. */
    /*$rating = get_user_meta( $user->ID, 'user_rating', true );

    /* If user already has 'gold' rating, do nothing. */
    if ( 'gold' == $rating )
    {
        return;
    }

    /* Get the user's post count. */
    /*$posts = count_user_posts( $user->ID );

    /* Check if the number of posts is equal to or greater than 50. */
    if ( 50 <= $posts )
    {
        /* Give the user a 'gold' rating. */
        update_user_meta( $user->ID, 'user_rating', 'gold' );
    }

    /* Check if the number of posts is equal to or greater than 25. */
    elseif ( 25 <= $posts )
    {
        /* Give the user a 'silver' rating. */
        update_user_meta( $user->ID, 'user_rating', 'silver' );
    }

}

?>
```

代码片段 boj-user-ratings.php

## count_many_users_posts

有时您可能希望统计多个用户而非单个用户的文章数量。每当您需要获取多个用户的文章计数时，都应使用此函数，而不是多次调用 count_user_posts() 函数，以免多次查询数据库。

count_many_users_posts() 函数接受一个名为 $users 的单一参数，该参数应为用户 ID 数组。它返回一个数组，其中用户 ID 作为数组键，文章计数作为数组值。

在下一个示例中，您将创建一个接受用户 ID 数组并列出每个用户撰写文章数量的函数。

```php
<?php
function boj_list_users_posts_counts( $user_ids = array() ) {

    /* Make sure user IDs were given. */
    if ( empty( $user_ids ) )

return '';

/* Get the post counts for the users. */
$users_counts = count_many_users_posts( $user_ids );

/* Open an unordered list. */
echo '<ul class="users-posts-counts">';

/* Loop through each of the user counts. */
foreach ( $users_counts as $user => $count ) {

    /* Display a message with user ID and post count. */
    /* '<li>The user with an ID of ($user) has ($count) posts.</li>'; */
}

/* Close the unordered list. */
echo '</ul>';

?>
```

插件用户可以使用此代码显示其选择用户的格式化文章计数列表。假设插件用户希望列出 ID 为 100、200 和 300 的用户的文章计数。他们只需在函数调用中输入这些用户 ID，如下面的代码所示。

```php
<?php boj_list_users_posts_counts( array( 100, 200, 300 ) ); ?>
```

## 用户元数据

用户元数据是保存在数据库 $wpdb->usermeta 表中的关于用户的数据。这是插件可以添加的关于用户的额外数据，位于 $wpdb->users 表中预定义的 WordPress 字段之外。

这种数据可以是您为插件开发基于用户的设置所需的任何内容。此数据以键/值对形式保存；但是，单个键可能有多个值。元键是表示元值所提供信息的一种方式。可以将其视为表示您正在处理的信息的人类可读 ID。元值是根据给定的元键检索的数据片段。

元数据实际上可以是您想要为用户保存的任何类型的数据。示例包括以下内容：

- Twitter 或 Facebook 账户
- 位置（国家、城市、州）
- 电话号码
- 喜爱的书籍
- 网站的个人设置
- 私有会员信息

> 请记住，在保存关于用户的敏感信息时，应确保插件不会公开显示此数据。

本节重点介绍如何为用户添加、显示、更新和删除特定数据。这可以让您了解在操作数据时用户元函数的工作原理。

您将使用用户 ID 100 和元键 favorite_books。此元键保存用户三本喜爱书籍的值。

### add_user_meta

要添加新的用户元数据，请使用 add_user_meta() 函数。当数据成功写入数据库时，该函数返回 true；失败时返回 false。

- $user_id — 要向其添加元数据的用户 ID。
- $meta_key — 数据库中的元数据键。
- $meta_value — 要与 $meta_key 配对添加的单个值。
- $unique — 函数是否应在 usermeta 表中强制单行（true）或为多个元值创建多行（false）。默认值为 false。

现在，您要为 ID 为 100 的用户提供三本喜爱的书籍。这些书名为 WordPress Dev Champ、WordPress Lazy Coder 和 WordPress The Hard Way。

```php
<?php
add_user_meta( 100, 'favorite_books', 'WordPress Dev Champ', false );
add_user_meta( 100, 'favorite_books', 'WordPress Lazy Coder', false );
add_user_meta( 100, 'favorite_books', 'WordPress The Hard Way', false );
?>
```

$unique 参数设置为 false。必须设置为 false 才能为同一元键 favorite_books 设置多个值。如果元值应为单个值，则将此设置为 true。

### get_user_meta

现在您已了解如何添加自定义用户元数据，可能希望显示它。get_user_meta() 函数根据用户 ID 和元键从数据库中获取元数据。

- $user_id — 要获取其元数据的用户 ID。
- $meta_key — 要获取其元数据值的元数据键。
- $single — 是返回元值数组（false）还是单个值（true）。默认值为 false。

要显示使用 `add_user_meta()` 函数添加的用户喜爱书籍列表，请使用以下代码。

```php
<?php
/* Get the user's favorite books. */
$favorite_books = get_user_meta( 100, 'favorite_books', false );

/* Check if there are any favorite books. */
if ( ! empty( $favorite_books ) ) {
    /* Open an unordered list. */
    echo '<ul class="favorite-books">';

    /* Loop through each of the books. */
    foreach ( $favorite_books as $book ) {
        /* Display the book name. */
        echo '<li>' . $book . '</li>';
    }
}
?>
```

如果 `favorite_books` 元键只有一个元值而不是多个值，则无需遍历数组。您可以直接将返回值打印到屏幕上。

```php
<?php
/* Get the user's favorite book (single book). */
$favorite_book = get_user_meta( 100, 'favorite_books', true );

/* Display the favorite book. */
echo $favorite_book;
?>
```

### update_user_meta

`update_user_meta()` 使您能够无论存在单个还是多个值，都能更新单个元值。如果元键有多个值，您也可以完全覆盖所有元值。如果用户不存在该元数据，此函数也可用于插入新元数据。

```php
<?php
update_user_meta( $user_id, $meta_key, $meta_value, $prev_value );
?>
```




- $user_id — 要获取其元数据的用户 ID。
- $meta_key — 要更新元数据值的元数据键。
- $meta_value — 元数据键的新值。
- $prev_value — 要覆盖的先前元数据值。如果未设置此项，所有元数据值都将被单个新的 $meta_value 参数覆盖。

假设你想将用户的某本喜爱图书 *WordPress Dev Champ* 更改为新图书 *WordPress Design Champ*。你需要将 `$meta_value` 参数设置为新图书名称，并将 `$prev_value` 参数设置为旧图书名称。

```php
<?php
update_user_meta(
    100,
    'favorite_books',
    'WordPress Design Champ',
    'WordPress Dev Champ'
);
?>
```

如果你想用单本书覆盖所有喜爱图书，可以传递 `$meta_value` 参数并将 `$prev_value` 参数留空。

```php
<?php
update_user_meta( 100, 'favorite_books', 'WordPress Design Champ' );
?>
```

## delete_user_meta

`delete_user_meta()` 函数允许你删除给定元数据键的所有元数据值和元数据键，或单个元数据值。

```php
<?php
delete_user_meta( $user_id, $meta_key, $meta_value = '' );
?>
```

- $user_id — 要为其删除元数据的用户 ID。
- $meta_key — 要删除的元数据键，或要删除其元数据值的键。
- $meta_value — 要删除的特定元数据值。如果留空，将为用户删除所有元数据值和元数据键。

如果你想从用户的喜爱图书列表中删除单本书，你需要将 `$meta_value` 参数设置为图书名称。使用以下代码，你将从用户的喜爱图书中删除 *WordPress Lazy Coder* 图书。

```php
<?php
delete_user_meta( 100, 'favorite_books', 'WordPress Lazy Coder' );
?>
```

如果你想删除用户的所有喜爱图书，请将 $meta_value 参数留空。

```php
<?php
delete_user_meta( 100, 'favorite_books' );
?>
```

## user_contactmethods

user_contactmethods 是一个钩子（第 3 章，“钩子”），而不是本章重点介绍的函数。它很重要，因为它是为替代联系方式（如 Twitter 用户名、Facebook 个人资料或电话号码）添加用户元数据的快速方法。

它允许你通过几行代码在用户编辑屏幕上创建额外字段。默认情况下，WordPress 添加五种方法。最后三种是本章节中介绍的元数据：

- 电子邮件
- 网站
- AIM
- Yahoo IM
- Jabber/Google Talk

user_contactmethods 过滤器钩子返回一个包含元数据键及其标签的数组。要添加新元数据键，你需要向数组中添加新值，如下一段代码所示。

![](img/faa0d738571cb7845db4182d73d9a51c_237_0.png)

```php
<?php
/*
Plugin Name: User Contact Methods
Plugin URI: http://example.com
Description: Additional user contact methods.
Author: WROX
Author URI: http://wrox.com
*/
```

```php
/** Add a filter to the hook. */
add_filter( 'user_contactmethods', 'bobj_user_contactmethods' );
```

```php
/** Function for adding new contact methods. */
function bobj_user_contactmethods( $user_contactmethods ) {
```

```php
/** Add the Twitter contact method. */
$user_contactmethods['twitter'] = 'Twitter Username';
```

```php
/** Add the phone number contact method. */
$user_contactmethods['phone'] = 'Phone Number';

/* Return the array with the new values added. */
return $user_contactmethods;
}
?>
```

这会将额外字段添加到用户个人资料屏幕的联系信息部分，如图 8-1 所示。

| 联系信息 | |
|---|---|
| 电子邮件（必填） | example@example.com |
| 网站 | http://example.com |
| AIM | example |
| Yahoo IM | example |
| Jabber / Google Talk | example |
| Twitter 用户名 | example |
| 电话号码 | 555-555-5555 |

图 8-1

WordPress 在后台处理添加、更新和删除元数据的所有繁重工作。要检索这些值，请使用本节前面介绍的 get_user_meta() 函数。

## 使用用户元数据创建插件

既然你已经学习了如何操作用户元数据，是时候将这些知识用于实际测试了。在许多情况下，插件可能需要的自定义用户元数据需要由用户从用户个人资料页面设置。

你将构建一个插件，在 WordPress 后台的用户编辑屏幕上添加一个额外部分。该表单将包含网站博客文章的下拉选择框。用户可以从中选择一篇作为他们喜爱的文章。

第一步是在插件目录中创建一个名为 boj-user-favorite-post.php 的新文件。然后，你需要创建插件标头并将表单添加到用户编辑页面。

```php
<?php
/*
Plugin Name: User Favorite Post
Plugin URI: http://example.com
Description: Allows users to select their favorite post from the site.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/

/* Add the post form to the user/profile edit page in the admin. */
add_action( 'show_user_profile', 'boj_user_favorite_post_form' );
add_action( 'edit_user_profile', 'boj_user_favorite_post_form' );

/* Function for displaying an extra form on the user edit page. */
function boj_user_favorite_post_form( $user ) {

    /* Get the current user's favorite post. */
    $favorite_post = get_user_meta( $user->ID, 'favorite_post', true );

    /* Get a list of all the posts. */
    $posts = get_posts( array( 'numberposts' => -1 ) );
    ?>

    <h3>Favorites</h3>

    <table class="form-table">

    <tr>
    <th><label for="favorite_post">Favorite Post</label></th>

    <td>
    <select name="favorite_post" id="favorite_post">
    <option value=""><option>

    <?php foreach ( $posts as $post ) { ?>
    <option value="<?php echo esc_attr( $post->ID ); ?>"
    <?php selected( $favorite_post, $post->ID ); ?>>
    <?php echo esc_html( $post->post_title ); ?>
    </option>
    <?php } ?>
    </select>

    <br />

    <span class="description">Select your favorite post.</span>
    </td>
    </tr>

    </table>
    <?php }
```

## 代码片段 boj-user-favorite-post.php

这会在用户编辑页面上提供一个额外部分，如图 8-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_239_0.png)

## 图 8-2

![](img/faa0d738571cb7845db4182d73d9a51c_240_0.png)

```php
/* Add the update function to the user update hooks. */
add_action( 'personal_options_update', 'boj_user_favorite_post_update' );
add_action( 'edit_user_profile_update', 'boj_user_favorite_post_update' );

/* Function for updating the user's favorite post. */
function boj_user_favorite_post_update( $user_id ) {
    /* Check if the current user has permission to edit the user. */
    if ( !current_user_can( 'edit_user', $user_id ) )
        return false;

    /* Only accept numbers 0-9 since it's a post ID. */
    $favorite_post = preg_replace( "/[^0-9]/", "", $_POST["favorite_post"] );

    /* Update the user's favorite post. */
    update_user_meta( $user_id, 'favorite_post', $favorite_post );
}
?>
```

代码片段 boj-user-favorite-post.php

此时插件已完成。但是，这些信息仅保存在数据库中，并在后台的用户个人资料屏幕上显示。如果你想显示用户喜爱的文章，需要使用 get_user_meta() 函数从数据库中提取信息。

使用以下代码，你可以获取 ID 为 100 的用户选择的喜爱文章并显示其标题。因为文章 ID 是保存的元数据值，你需要使用 get_post() 函数来检索文章的其他信息，例如文章标题。

```php
<?php
/* Get the user's favorite post (ID). */
$favorite_post = get_user_meta( 100, 'favorite_post', true );

/* Check if the favorite post is set. */
if ( !empty( $favorite_post ) ) {
    /* Get the post object based on the post ID. */
    $post = get_post( $favorite_post );

    /* Display the post title. */
    echo $post->post_title;
}
?>
```

## 角色和功能

WordPress 提供了一个灵活的用户系统，正如你在本章前半部分所见。但是，这个系统代表的是关于单个用户的数据。单独来看，它并不定义用户在站点内可以执行什么操作。为此，WordPress 拥有一个角色和功能系统，可完全控制用户拥有的权限。




角色是定义 WordPress 系统中用户的内容。更准确地说，它们授予用户一组称为功能的权限。

## 角色和功能是什么？

在 WordPress 中，用户是按角色分组的。这是一种为不同用户集合贴标签的方式。需要注意的是，角色不是层级化的。例如，管理员不一定比编辑“高”。角色仅由该角色能做什么和不能做什么来定义。这是一个权限系统。

功能是权限系统。角色被分配功能，以定义该角色能做什么和不能做什么。这些可以使用 WordPress 默认设置，也可以完全自定义，具体取决于网站。作为插件开发者，你不能对某些角色有权限做什么做太多假设。

想象一下，在一个有数千用户的网站上，每个用户都有一组自定义权限，你需要定义每个用户能做什么，这几乎是不可能维护的。角色使你能够将用户分组为可区分的集合，每个组都有自己的权限。

了解用户、角色和功能的工作原理以及它们之间的关系，是插件开发的一个重要方面。

- > 用户是网站上的注册账户。每个用户的角色决定了用户在网站上可以做什么。
- > 角色是分配给用户的功能集。可以给用户分配多个角色，尽管这在 WordPress 界面中并不明显。
- > 功能是角色的权限，会扩展到该角色的用户。

一般来说，大多数插件不需要知道用户有什么角色。大多数插件直接使用功能，因为功能决定了用户是否有权在网站上执行任务。

> 许多插件作者常犯的一个错误是在执行代码之前检查用户的角色。这样做很少有正当理由。你的插件应该检查功能，因为功能决定了用户在网站上做某事的权限。

## 默认角色

WordPress 自带五个默认角色，适用于大多数安装。虽然角色不是层级化的，但默认角色确实建立了一个看似层级化的系统。

- > 管理员 — 对网站上的一切拥有控制权
- > 编辑 — 拥有发布权限和编辑所有人文章的访问权
- > 作者 — 拥有发布权限并可以编辑自己的文章，但不能控制他人的内容
- > 投稿者 — 可以提交文章但不能发布
- > 订阅者 — 可以编辑其用户个人资料和 WordPress 仪表盘

此列表是默认角色的一般概述。尽管这些是默认角色，但插件用户可以安装角色管理插件，以更改每个角色能做什么。

> 应该注意“作者”一词使用的上下文，因为它可能指默认作者角色，也可能指文章作者。这通常不是问题，但这是你必须学会与之共存的 WordPress 特性之一。

## 自定义角色

WordPress 允许自定义角色，可以由插件和主题创建。WordPress 中没有用于创建自定义角色的用户界面；但是，存在多个角色管理插件，使用户能够为其网站创建新角色。

因此，作为插件开发者，除非你直接访问安装（例如在做客户工作时），否则你永远无法确切知道某个网站存在或可能存在哪些角色。开发插件时请牢记这一点。

你可能还会面临在插件中创建自定义角色的任务。假设你正在创建一个在 WordPress 安装中实现论坛的插件。因为 WordPress 不知道如何管理论坛，你必须在插件中定义这些自定义角色。论坛的一些示例角色可能包括以下内容：

- 论坛管理员
- 论坛版主
- 论坛成员
- 论坛禁用用户

有关创建自定义角色的更多详细信息，请参见本章后面的“自定义角色”部分。

## 限制访问

“限制访问”是描述使用 WordPress 功能来查看用户是否有权访问某物或在 WordPress 安装中执行特定任务的过程的一种方式。

默认情况下，WordPress 中的大部分访问都在管理后台受到限制。管理后台可能会暴露关于网站的潜在重要信息，因此确保只有具有正确权限的用户才能访问其特定部分非常重要。WordPress 在需要时可以处理此问题。当你的插件没有考虑用户的功能时，就会出现安全问题。

WordPress 有两种类型的功能：

- 角色功能 — 添加到单个角色，并扩展到该角色的用户
- 元功能 — 基于特定对象（用户、文章、链接等）

区分两者的一个好方法是考虑这个示例。用户 A 具有 `edit_posts` 功能（分配给他的角色）。此功能允许用户编辑文章。但是，根据该功能，该用户不应该能够编辑用户 B 的文章。这就是元功能发挥作用的地方。如果用户 A 尝试编辑用户 B 的文章，则会调用 `edit_post` 元功能，但它不是实际检查的功能。WordPress 中的 `map_meta_cap()` 函数根据用户和文章返回一组要检查的角色功能数组，以决定用户是否可以编辑该文章。

为插件添加设置页面时，你需要输入一个功能。但是，WordPress 会为你处理功能检查，因此你不需要担心使用自定义代码限制对这些页面的访问。有关添加设置页面的更多信息，请参见第 7 章“插件设置”。

本章仅回顾了可能的功能中的一部分。有关可用功能的深入列表，请参阅 WordPress Codex 上的角色和功能页面：http://codex.wordpress.org/Roles_and_Capabilities。

## 检查用户权限

当你检查用户权限时，你是在检查用户的角色是否已被授予特定功能，或者用户是否为特定对象获得了元功能。在大多数情况下，插件不需要处理元功能，但有些情况下需要元功能。

## current_user_can

`current_user_can()` 函数允许你检查当前登录用户是否有权执行给定功能。如果用户有权限，该函数返回 `true`。如果用户未登录或没有权限，它返回 `false`。

```php
<?php
current_user_can( $capability, $args );
?>
```

- $capability — 要与用户角色进行比较的单个功能。
- $args — 额外参数，通常是对象 ID（例如文章 ID），用于检查用户是否具有元功能。

在插件中检查权限时，你很可能会使用此函数。你可以使用它来检查默认 WordPress 功能或插件实现的自定义功能。

假设你想在网站前端的管理后台创建指向文章页面的链接之前，检查用户是否有权编辑文章。你将使用 `current_user_can()` 函数和 `edit_posts` 功能。

```php
<?php
/* Check if the current user can edit posts. */
if ( current_user_can( 'edit_posts' ) ) {
    /* Link to the edit posts page in the admin. */
    echo '<a href="' . admin_url( 'edit.php' ) . '">Edit Posts</a>';
}
?>
```

如果要检查元功能，你将使用相同的技术。但是，你需要将对象 ID 的第二个参数插入 current_user_can() 函数中。例如，假设你想为 ID 为 100 的文章保存一些文章元数据，但在更新元数据之前需要检查用户是否可以编辑该文章（参见第 11 章“扩展文章”）。

```php
<?php
/* Check if the current user can edit the specific post. */
if ( current_user_can( 'edit_post', 100 ) ) {
    /* Update the post meta. */
    update_post_meta( 100, 'bj_example_meta', 'Example' );
}
?>
```

> 你的插件不应该基于角色来检查权限。请记住，角色不是层级化的，因此你不能假设某个角色有权执行特定任务。始终通过功能来检查权限。

## current_user_can_for_blog

此函数专门用于多站点安装。它的工作方式几乎与 current_user_can() 完全相同，只是增加了对博客 ID 参数的要求。

```php
<?php
current_user_can_for_blog( $blog_id, $capability );
?>
```

- $blog_id — 要在多站点安装中检查功能的博客 ID
- $capability — 要检查用户是否具有的功能，针对给定的博客 ID

你可以在第 15 章“多站点”中了解有关在多站点环境中工作的更多信息。





## author_can

author_can() 函数与 current_user_can() 函数的工作方式类似。它使你能够根据给定文章的权限，检查文章作者（而非作者角色）是否可以执行特定任务。此函数检查文章的作者。它不适用于其他用户。

```php
author_can( $post, $capability );
```

- $post — 文章对象或文章 ID
- $capability — 用于检查文章作者的权限

在大多数场景下，你会使用 current_user_can() 函数。不过，此函数有其适用场景，当你想专门检查文章作者是否有权限执行特定任务时，应使用它。

使用以下代码，你可以检查 ID 为 100 的文章的作者是否有权限发布文章，并根据结果显示一条消息。

```php
<?php
/* Check if the post author can publish posts. */
if ( author_can( 100, 'publish_posts' ) ) {
    /* Display a message. */
    echo 'The author of this post has publishing access.';
}
/* If the author can't publish posts. */
else {
    /* Display a message. */
    echo 'The author of this post cannot publish this post.';
}
?>
```

如果你想为网站的编辑者或管理员构建一个通知系统，以便在文章已撰写但未发布时通知他们，此函数非常有用。这样一来，拥有 publish_posts 权限的用户就可以进来点击发布按钮。

## user_can

user_can() 函数与之前的函数工作方式类似。区别在于，你可以检查 WordPress 安装中的任何用户是否拥有特定权限。

```php
user_can( $user, $capability );
```

- $user_id — 要检查其权限的用户 ID 或对象
- $capability — 要针对给定用户检查的权限

当你只需要针对特定用户（而非当前登录用户或文章作者）检查权限时，使用此函数。如果用户拥有该权限，则返回 true；否则返回 false。

## map_meta_cap

map_meta_cap 过滤器钩子应用于 map_meta_cap() 函数的返回值，该函数用于将角色权限映射到给定对象的元权限。例如，当 current_user_can() 用于检查元权限时会调用它。该函数返回一个角色权限数组，用户的角色必须基于元权限和对象拥有这些权限。

为了简化该描述，假设你正在检查特定用户是否可以编辑特定文章。map_meta_cap() 函数会为你确定这一点。不过，插件可以选择使用 map_meta_cap 过滤器钩子来覆盖此行为。

```php
apply_filters( 'map_meta_cap', $caps, $cap, $user_id, $args );
```

- $caps — 用户必须拥有的权限数组。用户必须拥有数组中的每个权限，current_user_can() 函数才会返回 true。
- $cap — 要检查用户是否可以执行给定检查的元权限。
- $user_id — 要检查其权限的用户 ID。
- $args — 传递给 map_meta_cap() 函数的其他参数数组。通常，对象 ID 将是数组中的第一个参数。

假设你想创建一个插件，限制其他用户编辑或删除管理员的博客文章。请记住，因为角色不是层级结构，任何拥有 edit_others_posts 权限的用户都可以编辑管理员的文章，任何拥有 delete_others_posts 权限的用户都可以删除它们。

你将创建一个插件，通过检查与管理员相关的权限 delete_users，将管理员文章的编辑限制为仅管理员用户。因此，拥有 edit_others_posts 权限的用户无法编辑管理员文章，拥有 delete_others_posts 权限的用户无法删除管理员文章。

通过这样做，你正在覆盖 WordPress 的默认功能，以呈现更类似层级的角色系统。

![](img/faa0d738571cb7845db4182d73d9a51c_246_0.png)

```php
<?php
/**
Plugin Name: Restrict Admin Post Editing
Plugin URI: http://example.com
Description: Only admins can edit posts made by admins.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Filter the 'map_meta_cap' hook. */
add_filter( 'map_meta_cap', 'boj_restrict_admin_post_editing', 10, 4 );

/* Function for restricting users from editing admin posts. */
function boj_restrict_admin_post_editing( $caps, $cap, $user_id, $args ) {

/* If user is trying to edit or delete a post. */
if ( 'edit_post' == $cap || 'delete_post' == $cap ) {

/* Get the post object. */
$post = get_post( $args[0] );

/* If an admin is the post author. */
if ( $post->post_author == $user_id ) {

/* Add a capability that only admins might have to the caps array. */
$caps[] = 'delete_users';
}
}

/* Return the array of capabilities. */
return $caps;
}
?>
```

代码片段 boj-restrict-admin-post-editing.php

理想情况下，如果你要创建一个像这样构建层级系统的插件，你会创建自定义权限并检查这些权限。自定义权限将在本章后面介绍。

## 用户是否是管理员？

有时，你的插件可能需要检查用户是否是网站上的管理员。作为插件开发者，这可能会令人困惑，因为角色不是层级结构。请记住，拥有“administrator”角色的用户并不一定完全控制网站。不过，在大多数情况下，他们确实拥有完全控制权。

通常，你不应该检查用户是否是管理员。几乎总是更好的做法是根据用户可能执行的特定任务来检查权限。

在不了解角色和权限工作原理的情况下，确定管理员身份可能是危险的，因为没有单一权限能定义用户为管理员。WordPress 确实提供了一个检查用户是否是管理员的函数，但只有在没有明显的特定权限时才应使用它。

## is_super_admin

is_super_admin() 函数作为多站点功能包的一部分添加，但它也适用于 WordPress 的单站点安装。它能准确查看网站上的管理员是谁。

该函数接受单个参数 $user_id，即要检查管理员状态的用户 ID。如果用户是管理员，则返回 true；如果用户不是管理员，则返回 false。

is_super_admin() 在多站点安装和单站点安装中的工作方式略有不同。多站点设置中的超级管理员对网站拥有完全控制权。你可以在第 15 章中阅读更多关于超级管理员在多站点环境中如何工作的内容。

在单站点安装中，is_super_admin() 函数会检查当前用户是否拥有 delete_users 权限，因为该权限本质上会赋予用户网站上的最大权限。这同样可以使用 current_user_can() 函数来完成。通过检查某人是否拥有 delete_users 权限来判断其是否为管理员，几乎显得可笑，尤其是当要执行的任务与删除用户无关时。

假设你的插件需要在执行特定任务之前检查 ID 为 100 的用户是否是管理员。你可以使用以下代码来处理该检查。

```php
<?php
/* Check if the user is an admin. */
if ( is_super_admin( 100 ) ) {
    /* Display a message. */
    echo 'User 100 is an admin.';
}
?>
```

> 请记住，在某些自定义设置中，拥有管理员身份和拥有 administrator 角色并不相同。

## 允许自定义权限

WordPress 自带许多默认权限，足以满足普通用户所需的所有控制。大多数插件永远不需要自定义权限。不过，某些插件可能希望使用自定义权限来控制与其功能相关的权限。

假设你想创建一个插件，允许用户通过简单的快捷方式在其文章中创建私有内容部分（参见第 10 章“Shortcode API”）。你需要创建一个自定义权限来控制谁可以查看该特定内容，并使用 current_user_can() 函数来检查该权限。

```php
<?php
/*
Plugin Name: Private Content
Plugin URI: http://example.com
Description: Shortcode for hiding private content.
Version: 0.1





```
Author: WROX
Author URI: http://wrox.com
/*
/* Register shortcodes in 'init'. */
add_action( 'init', 'boj_private_content_register_shortcodes' );

/* Function for registering the shortcode. */
function boj_private_content_register_shortcodes() {
	/* Adds the [boj-private] shortcode. */
	add_shortcode( 'boj-private', 'boj_private_content_shortcode' );
}

/* Function for handling shortcode output. */
function boj_private_content_shortcode( $attr, $content = null ) {
	/* If there is no content, return. */
	if ( ! is_null( $content ) )
		return $content;

	/* Check if the current user has the 'read_private_content' capability. */
	if ( ! current_user_can( 'read_private_content' ) ) {
		/* Return the private content. */
		return $content;
	}

	/* Return an empty string as a fallback. */
	return '';
}
?>
```

代码片段 boj-private-content.php

文章作者随后可以在文章编辑器中使用 [boj-private] 短代码来隐藏内容。例如，文章作者可以像这里所示隐藏内容。

```
[boj-private]
You can only see this content if you have permission to see it.
[/boj-private]
```

创建此插件时，您可能已经注意到，没有用户有权限阅读内容。这是因为没有角色被分配 read_private_content 功能。要将此功能分配给角色，用户需要安装角色管理插件，或者您的插件需要在激活时分配该功能。

有关如何将功能分配给角色的信息，请参见后面的“将功能添加到角色”部分。

## 自定义角色

WordPress 角色非常灵活，插件可以根据需要以任何方式对其进行调整。本节介绍自定义角色、创建新角色以及向新角色或现有角色添加功能。

您需要知道，对角色所做的任何更改都会保存在数据库中。如果您的插件进行了更改，该更改在插件停用时不会自动撤销。您的插件应该移除它添加的自定义功能，并且如果没有用户被分配到该角色，则应移除它添加的任何角色。

### 创建角色

WordPress 允许插件创建自定义角色。为您的插件创建新角色的最佳时机是在插件的激活钩子上（参见第 2 章，“插件基础”）。角色创建只需执行一次，因此使用此钩子非常合适，因为它仅在插件激活时触发。

### add_role

add_role() 函数使插件开发者能够轻松添加新角色。如果新角色成功添加，该函数返回角色对象；如果角色已存在，则返回 null。

```
<?php
add_role( $role, $display_name, $capabilities );
?>
```

- $role — 要添加的角色名称。这应作为键，且仅包含字母数字字符或下划线。
- $display_name — 角色的标签。这是面向公众区域中使用的角色名称。
- $capabilities — 要分配给角色的功能数组。功能也可以稍后添加或删除。

现在回到“自定义角色”部分之前的论坛示例。该部分概述了论坛插件可能定义的四个角色。

- 论坛管理员
- 论坛版主
- 论坛成员
- 论坛禁用用户

在接下来的代码中，您将创建这些角色，并为每个角色授予基本的 read 功能，这使用户在管理后台只能查看其个人资料和仪表盘。

```
<?php
/* Create the forum administrator role. */
add_role( 'forum_administrator', 'Forum Administrator', array( 'read' ) );
/* Create the forum moderator role. */
add_role( 'forum_moderator', 'Forum Moderator', array( 'read' ) );
/* Create the forum member role. */
add_role( 'forum_member', 'Forum Member', array( 'read' ) );
/* Create the forum suspended role. */
add_role( 'forum_suspended', 'Forum Suspended', array( 'read' ) );
?>
```

添加新角色可以使其出现在用户个人资料页面的角色选择框中，如图 8-3 所示，以及出现在管理后台的用户页面上。

![](img/faa0d738571cb7845db4182d73d9a51c_251_0.png)

图 8-3

### 删除角色

使用正确的 WordPress 函数删除角色与添加新角色一样简单。但是，如果您的插件需要删除角色，则应在删除前检查站点上是否没有用户拥有该角色。否则，您可能会破坏插件用户的自定义设置。

删除角色的最佳时机是在插件的激活或停用钩子上（参见第 2 章，“插件基础”）。您只需删除一次角色，因此使用这些钩子非常合适，因为它们仅在插件激活或停用时触发。

### remove_role

remove_role() 函数可以从数据库中保存的角色列表中删除角色。它接受一个名为 $role 的单个参数，即角色名称（而不是标签或显示名称）。

假设您想要删除在上一节中创建的论坛版主角色。您需要将 $role 参数设置为 forum_moderator。

```
<?php
/* Remove the forum moderator role. */
remove_role( 'forum_moderator' );
?>
```

如果您想在删除前检查用户是否拥有该角色，需要使用前面概述的 get_users() 函数。如果该函数未返回任何用户，则删除角色。如果返回了用户，则直接跳过角色删除。

```
<?php
add_action( 'admin_init', 'boj_remove_forum_moderator' );
function boj_remove_forum_moderator() {
    /* Get at least one user with the forum moderator role. */
    $users = get_users( array( 'role' => 'forum_moderator', 'number' => 1 ) );

    /* Check if there are no forum moderators. */
    if ( empty( $users ) ) {
        /* Remove the forum moderator role. */
        remove_role( 'forum_moderator' );
    }
}
?>
```

出于本示例的目的，您的代码在 admin_init 钩子上执行，WordPress 在每个管理页面上执行该钩子。在实际使用中，它应该只执行一次，最可能是在插件停用钩子上。这是您在稍后的“自定义角色和功能插件”部分中创建插件时将使用的钩子。

### 向角色添加功能

与创建自定义角色类似，您可以创建自定义功能。您还可以将 WordPress 功能添加到新角色或现有角色。如果功能未分配给角色，则从技术上讲它不存在。您的插件应仅向角色添加一次功能。最可能，它将在插件激活钩子上运行此代码（参见第 2 章，“插件基础”）。

### get_role()

要向角色添加功能，您必须先获取角色对象，这需要使用 get_role() 函数。该函数接受单个参数 $role，即角色名称。获取角色对象后，您将使用 add_cap() 方法向角色授予功能。

假设您想要授予默认的 WordPress 投稿者角色发布文章的权限。使用此代码，您可以进行更改。

```
<?php
/* Get the contributor role. */
$role =& get_role( 'contributor' );

/* Check if the role exists. */
if ( !empty( $role ) ) {
    /* Add the 'publish_posts' capability to the role. */
    $role->add_cap( 'publish_posts' );
}
?>
```

回到论坛插件的想法以及您在上一节中添加的自定义角色，您可以轻松使用此方法为这些角色添加额外功能。假设您想要向论坛管理员角色授予两个名为 publish_forum_topics 和 delete_forum_topics 的自定义功能。

```
<?php
/* Get the forum administrator role. */
$role =& get_role( 'forum_administrator' );

/* Check if the role exists. */
if ( !empty( $role ) ) {
    /* Add the 'publish_forum_topics' capability to the role. */
    $role->add_cap( 'publish_forum_topics' );

    /* Add the 'delete_forum_topics' capability to the role. */
    $role->add_cap( 'delete_forum_topics' );
}
?>
```

### 从角色移除功能

在从角色删除功能方面，WordPress 已为您考虑周全。每当您创建一个仅为自身插件使用而分配自定义功能的插件时，您的插件需要自行清理并移除其添加的功能。您的插件应仅从角色移除一次功能，而不是在每次页面加载时移除。最可能，它将在插件激活或停用钩子上运行此代码（参见第 2 章，“插件基础”）。

与添加功能类似，您必须先使用 get_role() 函数获取要从中移除功能的角色。区别在于，您将使用 remove_cap() 方法从角色中移除功能。

在上一节中，您向投稿者角色添加了 publish_posts 功能。在您的插件的卸载方法中或在其停用钩子上（参见第 2 章，“插件基础”），您将移除此功能。





<?php
/* Get the contributor role. */
$role =& get_role( 'contributor' );

/* Check if the role exists. */
if ( !empty( $role ) ) {
    /* Remove the 'publish_posts' capability to the role. */
    $role->remove_cap( 'publish_posts' );
}
?>

## 自定义角色和能力插件

现在你已经学习了如何创建自定义角色和能力，是时候将这些知识付诸实践了。在本节中，你将创建一个把所有内容整合在一起的插件。

本章角色部分中你一直心中所想的论坛插件将是你的起点。在开始编写代码之前，你需要概述每个角色应拥有哪些能力。由于能力处理权限，你需要定义每个能力应执行什么操作。让我们概述一下论坛插件可能拥有的四个虚构能力。（实际的论坛插件可能会有更多能力。）

- publish_forum_topics — 发布新论坛主题的权限
- edit_others_forum_topics — 编辑其他用户论坛主题的权限
- delete_forum_topics — 删除论坛主题的权限
- read_forum_topics — 阅读论坛主题的权限

概述完你的能力后，重点关注哪些角色应拥有每个能力。使用之前概述的四个自定义角色和默认的 WordPress 管理员角色。

- 管理员 — 默认 WordPress 管理员角色应拥有论坛的所有能力。
- 论坛管理员 — 应拥有所有能力并对论坛拥有完全控制权。
- 论坛版主 — 应拥有 publish_forum_topics、edit_others_forum_topics 和 read_forum_topics 能力。
- 论坛成员 — 应拥有 publish_forum_topics 和 read_forum_topics 能力。
- 论坛禁用用户 — 由于这些用户已被暂停，他们应仅拥有 read_forum_topics 能力。

你创建论坛管理员角色是因为插件用户可能希望将论坛管理员分配给其常规管理员角色之外的用户，而不向这些用户授予对网站的完全访问权限。

既然你已经概述了插件所需的角色和能力，现在可以开始构建它了。

![](img/faa0d738571cb7845db4182d73d9a51c_255_0.png)

```php
<?php
/**
 * Plugin Name: Forum Roles
 * Plugin URI: http://example.com
 * Description: Creates custom roles and capabilities for a fictional forum plugin.
 * Version: 0.1
 * Author: WROX
 * Author URI: http://wrox.com
 */
/* Custom forum roles and capabilities class. */
class BOJ_Forum_Roles {

	/* PHP4 Constructor method. */
	function BOJ_Forum_Roles() {

		/* Register plugin activation hook. */
		register_activation_hook( __FILE__, array( &$this, 'activation' ) );

		/* Register plugin deactivation hook. */
		register_deactivation_hook( __FILE__, array( &$this, 'deactivation' ) );

	}

	/* Plugin activation method. */
	function activation() {

		/* Get the default administrator role. */
		$role =& get_role( 'administrator' );

		/* Add forum capabilities to the administrator role. */
		if ( empty( $role ) ) {
			$role->add_cap( 'publish_forum_topics' );
			$role->add_cap( 'edit_others_forum_topics' );
			$role->add_cap( 'delete_forum_topics' );
			$role->add_cap( 'read_forum_topics' );
		}

		/* Create the forum administrator role. */
		add_role(
			'forum_administrator',
			'Forum Administrator',
			array(
				'publish_forum_topics',
				'edit_others_forum_topics',
				'delete_forum_topics',
				'read_forum_topics'
			)
		);

		/* Create the forum moderator role. */
		add_role(
			'forum_moderator',
			'Forum Moderator',
			array(
				'publish_forum_topics',
				'edit_others_forum_topics',
				'read_forum_topics'
			)
		);

		/* Create the forum member role. */
		add_role(
			'forum_member',
			'Forum Member',
			array(
				'publish_forum_topics',
				'read_forum_topics'
			)
		);

		/* Create the forum suspended role. */
		add_role(
			'forum_suspended',
			'Forum Suspended',
			array( 'read_forum_topics' )
		);
	}

	/* Plugin deactivation method. */
	function deactivation() {

		/* Get the default administrator role. */
		$role =& get_role( 'administrator' );

		/* Remove forum capabilities to the administrator role. */
		if ( empty( $role ) )
			return;

		$role->remove_cap( 'publish_forum_topics' );
		$role->remove_cap( 'edit_others_forum_topics' );
		$role->remove_cap( 'delete_forum_topics' );
		$role->remove_cap( 'read_forum_topics' );

		/* Set up an array of roles to delete. */
		$roles_to_delete = array(
			'forum_administrator',
			'forum_moderator',
			'forum_member',
			'forum_suspended'
		);

		/* Loop through each role, deleting the role if necessary. */
		foreach ( $roles_to_delete as $role ) {
			/* Get the users of the role. */
			$users = get_users( array( 'role' => $role ) );
			/* Check if there are no users for the role. */
			if ( count( $users ) == 0 ) {
				/* Remove the role from the site. */
				remove_role( $role );
			}
		}
	}
}
$forum_roles = new BOJ_Forum_Roles();
?>
```

*代码片段 boj-forum-roles.php*

此插件可以将你创建的四个额外角色在管理后台的用户页面中提供，如图 8-4 所示。你的插件用户可以将他们想要的用户添加到这些论坛类型角色中。

![](img/faa0d738571cb7845db4182d73d9a51c_257_0.png)

图 8-4

## 摘要

WordPress 中的用户、角色和能力系统功能强大且灵活，使你能够构建任何类型的插件来操作这些系统的工作方式。本章的每个部分都简要地介绍了可能性。作为插件开发者，你能做的最好的事情是设置一个测试安装并创建几个虚构的测试用户。然后，利用你在本章中学到的知识开始编码。

如果你从本章中只记住一件事，那就是要记住用户、角色和能力之间的关系是如何工作的。能力控制权限。角色被赋予能力。用户被分配角色，每个角色的能力都会扩展到其用户。在开发插件时牢记这一点，可以使开发过程更加顺利。

## HTTP API

### 本章包含什么？

- 了解什么是 HTTP 请求
- 使用 WordPress 执行 HTTP 请求
- 将你的博客与第三方 API 集成
- 以各种格式读取服务器响应
- 创建你自己的远程 API

在现代 Web（被称为“2.0”）中，基于 Internet 的服务相互通信：基于 Web 的阅读器从博客馈源和 Twitter 账户收集数据；个人网站显示 Facebook 徽章或 YouTube 视频。

你的网站也不应例外，实现这种互操作性：在本章中，你将学习如何使 WordPress 与远程服务 API 交换信息，并将其提升到全新的视角。

### HTTP 请求速成课程

本开篇部分解释了 HTTP 请求究竟是什么，它可以用于什么，以及你将再次感谢 WordPress 提供便利并为你处理繁琐部分。

### 什么是 HTTP 请求？

超文本传输协议 (HTTP) 是万维网数据通信的基础网络协议。

### HTTP 请求概念

即使你目前还无法命名或解释以下概念，你在日常使用网页浏览器上网时已经体验过它们：HTTP 是客户端/服务器计算模型中的请求/响应协议。

- 客户端/服务器 — 一个应用程序（客户端）与另一个应用程序（服务器）通信，后者可以同时响应多个客户端。在 HTTP 模型中，客户端例如是运行在你计算机上的 Firefox 等网页浏览器，而服务器则是由 Apache、PHP 和 MySQL 等驱动并运行 WordPress 的 Web 服务器。客户端也可以是 Web 索引蜘蛛机器人，或是获取并解析网页以检索信息的 PHP 脚本。你将在本章后面执行此操作。

- 请求/响应协议 — 客户端提交一个 HTTP 请求（基本上是“你好，我是 Firefox，请发送给我文件 example.html”），服务器返回一个响应（“你好，我是运行 PHP 的 Apache；这是文件，大小为 4KB，”后跟文件本身）。请求和响应都包含你将学会解读和使用的潜在有趣信息。

### 解剖 HTTP 事务

HTTP 事务是客户端和服务器之间简单清晰的文本通信。

### 客户端发送请求

客户端请求通常由以纯文本发送到服务器的几行组成。使用 Firefox 作为网页浏览器，并尝试从 Google 结果页面加载 `http://example.com/file.html`，将转换为以下查询：

```
GET / file.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 (Windows; U; Windows NT 5.0) Firefox/3.6
Referer: http://www.google.com/search?q=example.com
Cookie: lastvisit=235456684
```

第一行以 GET 开头：GET 会话是你告诉服务器你想检索文档的方式，这里是从主机 example.com 检索 file.html。你可以使用的其他主要请求方法有 HEAD（仅接收服务器响应头）和 POST（向表单提交数据）。

还要注意，诸如引荐 URL 或用户代理字符串之类的信息也由客户端发送。在第 6 章，“插件安全”中，你读到这些数据不应被信任：确实，在后面的示例中，你将学习如何将这些值伪造为任何内容。

### 服务器发送响应

服务器响应由三部分组成：包含响应信息的头部、一个空行，然后是响应正文。

头部是几行信息，可以是这样的：

```
HTTP/1.1 200 OK
Date: Mon, 23 May 2012 22:38:34 GMT
Server: Apache/1.3.3.7 (Unix) (Red-Hat/Linux)
```





```
Last-Modified: Wed, 08 Jan 2003 23:11:55 GMT
Set-Cookie: lastvisit=235456951
Content-Length: 438
Content-Type: text/html; charset=UTF-8
```

第一个有趣的信息是状态码，这里是 200。每个服务器响应都应该包含一个状态码，说明服务器是如何处理该事务的：200 表示正常，404 表示未找到。表 9-1 列出了你可以使用的主要 HTTP 状态码。

## 表 9-1：主要 HTTP 状态码

| 状态码 | 含义 |
| :--- | :--- |
| 200 | 正常 |
| 301 | 永久移动 |
| 302 | 临时移动 |
| 403 | 禁止 |
| 404 | 未找到 |
| 500 | 内部服务器错误 |
| 503 | 服务不可用 |

来源：http://en.wikipedia.org/wiki/List_of_HTTP_status_codes

当然，你不必背诵所有这些状态码，但积累一些经验后，你可以快速记住主要的类别，如表 9-2 所示。

## 表 9-2：HTTP 状态码类别

| 状态码 | 含义 |
| :--- | :--- |
| 2xx | 请求成功。 |
| 3xx | 请求被重定向到另一个资源（例如 URL 缩短服务的情况）。 |
| 4xx | 请求因客户端错误而失败（例如，错误的用户名/密码组合）。 |
| 5xx | 请求因服务器错误而失败（例如配置错误或脚本损坏）。 |

服务器响应通常还会披露服务器上运行的软件信息、其提供的文档的内容类型以及长度。

## 构造 HTTP 请求的可能性

HTTP 请求最明显的用途是检索远程文档或远程文档中的特定信息：Twitter 用户的最后一条消息、当前股票价值，或来自远程 API 服务的 JSON 编码数据。

你还可以向远程文档发送信息，例如表单或 HTTP API，并从客户端脚本修改数据。

这些请求将使用 GET 或 POST 方法完成，有时会附带凭据（登录名和密码或其他身份验证机制）或其他参数。你可以在本章后面发出此类请求。

另一个有趣的应用是使用 HEAD 请求，在不下载其内容的情况下检查远程文档的状态。例如，失效链接检查器插件可以确保你在 WordPress 中的书签不会返回 404 标头。

## 在 PHP 中如何发出 HTTP 请求

在基础 PHP 中（即不使用 WordPress），有几种常见的发送 HTTP 请求的方法。了解基础知识很有用，因为你有时需要在非 WordPress 环境中编写部分代码。

以下示例都做同一件事：向 http://wordpress.org/ 发送 GET 请求并显示接收到的内容（即它们的索引页面）。

## 使用 HTTP 扩展

你可以使用 HTTP 扩展向 http://wordpress.org/ 发送 GET 请求并显示接收到的内容。

```php
<?php
$r = new HttpRequest( 'http://wordpress.org/', HttpRequest::METH_GET );
$r->send();
echo $r->getResponseBody();
?>
```

## 使用 fopen() 流

你可以使用 fopen() 流向 http://wordpress.org/ 发送 GET 请求并显示接收到的内容。

```php
<?php
if ( $stream = fopen( 'http://wordpress.org/', 'r' ) ) {
    echo stream_get_contents( $stream );
    fclose( $stream );
}
?>
```

## 使用标准 fopen()

你可以使用标准 fopen() 向 http://wordpress.org/ 发送 GET 请求并显示接收到的内容。

```php
<?php
$handle = fopen( "http://wordpress.org/", "rb" );
$contents = '';
while ( !feof( $handle ) ) {
    $contents .= fread( $handle, 8192 );
}
fclose( $handle );
echo $contents;
?>
```

## 使用 fsockopen()

你可以使用 fsockopen() 向 http://wordpress.org/ 发送 GET 请求并显示接收到的内容。

```php
<?php
$fp = fsockopen( "wordpress.org", 80, $errno, $errstr, 30 );
if ( !$fp ) {
    echo "$errstr ($errno)<br />\n";
} else {
    $out = "GET / HTTP/1.1\r\n";
    $out .= "Host: wordpress.org\r\n";
    $out .= "Connection: Close\r\n\r\n";
    fwrite( $fp, $out );
    while ( !feof($fp) ) {
        echo fgets($fp, 128);
    }
    fclose($fp);
}
?>
```

## 使用 CURL 扩展

你可以使用 CURL 扩展向 http://wordpress.org/ 发送 GET 请求并显示接收到的内容。

![](img/faa0d738571cb7845db4182d73d9a51c_262_0.png)

```php
<?php
$ch = curl_init();
curl_setopt( $ch, CURLOPT_URL, "http://wordpress.org/" );
curl_setopt( $ch, CURLOPT_HEADER, 0 );
curl_exec($ch);
curl_close($ch);
?>
```

## 方法太多？

每种方法相对于其他方法都有缺点和优点：有些简单且编写更快，有些允许更多参数以实现更精细的控制，支持不同的请求方法，或执行速度更快。请注意，例如，使用 fsockopen() 多么麻烦，它需要完整的请求标头，而使用流或 HTTP 扩展则不然。

问题在于：取决于服务器设置和配置、PHP 版本或安全设置，某些方法可能不被允许，甚至不可用。为特定客户端工作时，你可以适应其特定的服务器架构并使用已知可行的方法，但当你编写打算广泛发布的插件时，这根本不可能。

简单来说，你需要做的归结为以下选择：要么在使用前测试每种方法，要么依赖 WordPress 的 HTTP API。

## WordPress 的 HTTP 函数

WordPress 实现了一个名为 wp_Http 的智能且强大的类，位于 wp-includes/class-http.php，它可以测试之前描述的每种方法，并自动选择当前机器上可用的最佳方法。

HTTP API 支持你需要使用的所有方法（GET、POST 和 HEAD），并允许微调多个参数，例如代理隧道。

> 不要使用 PHP 原生方法执行 HTTP 请求：请记住，它们在许多网络主机上可能未安装或配置受限。始终使用 WordPress HTTP API 及其下文描述的函数。

## wp_remote_* 函数

你可以在 WordPress 中主要使用三个函数来执行 HTTP 请求：wp_remote_get()、wp_remote_post() 和 wp_remote_head()，显然分别用于 GET、POST 和 HEAD 请求。

这些函数的工作方式相同：

- HTTP 请求使用同名方法执行。
- 它们接受两个参数，一个必需，一个可选。
- 它们返回一个数组或对象。

这三个函数的语法如下：

```php
<?php
$get_result = wp_remote_get( $url, $args );
$post_result = wp_remote_post( $url, $args );
$head_result = wp_remote_head( $url, $args );
?>
```

这三个函数实际上可以被视为更通用的 wp_remote_request() 的简单快捷方式。事实上，前面三行等同于以下三行：

```php
<?php
$get_result = wp_remote_request( $url, array( 'method' => 'GET' ) );
$post_result = wp_remote_request( $url, array( 'method' => 'POST' ) );
$head_result = wp_remote_request( $url, array( 'method' => 'HEAD' ) );
?>
```

函数 wp_remote_request() 的工作方式与其他 wp_remote_* 函数相同，因此以下所有内容都适用于任何 wp_remote_* 函数。

你现在将了解它们需要的参数、返回的数据，然后可以与它们进行交互。

### wp_remote_* 输入参数

这些函数需要的第一个参数 $url 是一个字符串，表示将发送 HTTP 请求的有效站点 URL。支持的协议是 HTTP 和 HTTPS；某些传输可能适用于 FTP 等其他协议，但不要假设如此。

第二个参数 $args 是一个可选参数数组，用于覆盖默认值。默认参数是以下数组：

```php
<?php
$defaults = array (
    'method' => 'GET',
    'timeout' => 5,
    'redirection' => 5,
    'httpversion' => '1.0',
    'user-agent' => 'WordPress/3.1; http://example.com/',
    'blocking' => true,
    'headers' => array (),
    'cookies' => array (),
    'body' => NULL,
    'compress' => false,
    'decompress' => true,
    'sslverify' => true,
)
?>
```





此数组包含省略时的默认值。例如，如果您不想在用户代理字符串中标识您的博客，并且希望将您的 HTTP 请求伪装成由通用浏览器发出的请求，则可以编写如下内容：

```php
<?php
$args = array(
    'user-agent' => 'Mozilla/5.0 (Windows NT 5.1; en-US) Firefox/3.6.8',
);
$result = wp_remote_get( $url, $args );
?>
```

在第 6 章中，您了解到，尽管名字听起来可信，但 PHP 生成的数组 $_SERVER 不应被信任。如您所见，只需一行 PHP 代码即可伪造和篡改例如 $_SERVER ( 'HTTP_USER_AGENT' ) 的内容。

表 9-3 包含了最重要默认值的全面描述。您可以将其他值视为部分实现、取决于所使用的传输方式而不总是功能正常，或者仅仅是次要的。

表 9-3：wp_remote_ 函数可选参数的默认设置

| 参数 | 含义 |
| :--- | :--- |
| 'method' | 'GET'、'POST' 或 'HEAD'。某些传输（例如 HTTP 或 CURL 扩展）可能接受其他很少使用的方法，如 'PUT' 或 'TRACE'，但不应假定其可用。 |
| 'timeout' | 秒数：连接在无响应时应保持打开多长时间后再失败。 |
| 'user-agent' | 用于标识“谁”在执行请求的用户代理。默认为 "WordPress /"，后跟正在运行的 WordPress 版本和发出请求的博客 URL。 |
| 'headers' | 其他标头的数组。 |
| 'cookies' | 传递给服务器的 Cookie 值数组。 |
| 'body' | 请求正文，可以是字符串或数组，即提交到 URL 的数据。 |

## wp_remote_* 返回值

### 请求不成功

如果 HTTP 请求格式错误，或出于其他任何原因无法执行请求（网站无响应、临时连接问题等），结果将是 WordPress 类 `WP_Error` 的对象实例，包含错误代码和错误消息，如以下代码片段所示：

```php
<?php

var_dump( wp_remote_get( 'malformed-url' ) );

?>
```

此次不幸的 GET 请求的结果如下：

```
object(WP_Error)#259 (2) {
  ["errors"]=>
  array(1) {
    ["http_request_failed"]=>
    array(1) {
      [0]=>
      string(29) "A valid URL was not provided."
    }
  }
  ["error_data"]=>
  array(0) {
  }
}
```

HTTP 请求返回的错误对象将包含错误代码“http_request_failed”和详细诊断。请考虑以下尝试：

![](img/faa0d738571cb7845db4182d73d9a51c_266_0.png)

```php
<?php

$bad_urls = array(
    'malformed',
    'http://0.0.0.0/',
    'irc://example.com/',
    'http://inexistant',
);

foreach ( $bad_urls as $bad_url ) {
    $response = wp_remote_head( $bad_url, array( 'timeout' => 1 ) );
    if ( is_wp_error( $response ) ) {
        $error = $response->get_error_message();
        echo "*<p>$bad_url returned: <br /> $error </p>";
    }
}

?>
```

请注意此片段中的几点：

- 为加快速度，因为很明显这些请求会失败，且您不想每次都等待 5 秒，因此设置了一个额外的超时参数，为 1 秒。
- 由于 HTTP 请求在失败时返回 WP_Error 对象，您可以使用函数 is_wp_error() 测试响应。您将在第 16 章“调试和优化”中了解更多关于处理错误和 WP_Error 类的内容。

最后，查看此代码片段的实际结果：

```
Trying malformed returned:
A valid URL was not provided.

Trying http://0.0.0.0/ returned:
couldn't connect to host

Trying irc://example.com/ returned:
Unsupported protocol: irc

Trying http://inexistant returned:
Could not resolve host: inexistant; No data record of requested type
```

如您所见，HTTP 请求函数可以诊断大多数场景，因此如果您需要排查代码中的意外行为，可以依赖它们。

### 请求成功

当 HTTP 请求完成时，wp_remote_functions 返回一个包含四个元素的多维数组，以四部分形式包含原始服务器响应：'headers'、'body'、'response' 和 'cookies'。

请考虑以下请求：

```php
<?php
var_dump( wp_remote_get( 'http://example.com/asdfgh' ) );
?>
```

此请求的输出将类似于以下内容：

```
array(4) {
["headers"] => array(5) {
  ["date"] => string(29) "Wed, 01 Sep 2010 14:39:21 GMT"
  ["server"] => string(85) "Apache/2.2.8 mod_ssl/2.2.8 PHP/5.2.5"
  ["content-length"] => string(3) "461"
  ["connection"] => string(5) "close"
  ["content-type"] => string(25) "text/html; charset=utf-8"
}

["body"]=> string(461) "<html><head>
<title>404 Not Found</title>
</head><body>
(... snip ...)
</body></html>"
["response"] => array(2) (
    ["code"] => int(404)
    ["message"] => string(9) "Not Found")
["cookies"] => array(0) (
)
```

这里首先需要注意的是，尽管向不存在的页面发送了 HTTP 请求，该请求仍被视为成功。只要 Web 服务器回复客户端请求，无论回复内容如何，HTTP 事务即视为完成。

响应数组的四个元素包括以下内容：

- 'headers' — 服务器响应的原始列表，如本章第一节所述，不包括 HTTP 响应代码。
- 'body' — 服务器响应的正文，通常是页面 HTML 内容本身，但例如在轮询远程 API 时也可以是 JSON 或 XML 编码的数据。
- 'response' — 服务器响应代码及其含义，如表 9-1 和表 9-2 所述。此信息尤其有价值：尽管 HTTP 事务成功，其结果可能与您预期的完全不同。您应始终检查响应代码是否为 200。
- 'cookies' — 如果服务器希望客户端存储 Cookie 信息，则会将其包含在此处。如果您需要此信息用于后续 HTTP 请求，请将其作为额外可选参数包含在下一次 wp_remote_ 函数调用中。

### wp_remote_ 配套函数

wp_remote_functions 返回的数组包含详尽信息，因此如果您只需要其中一部分，可能包含过多数据。

除了执行 HTTP 请求的函数外，您还可以使用“配套”函数，以便快速访问返回数组的一部分。这些函数如下：

- wp_remote_retrieve_response_code() — 仅返回 HTTP 响应的响应代码（例如，200）
- wp_remote_retrieve_response_message() — 仅返回响应消息（例如，“OK”）
- wp_remote_retrieve_body() — 返回响应正文
- wp_remote_retrieve_headers() — 返回服务器响应的所有标头
- wp_remote_retrieve_header() — 仅返回服务器响应中的某个特定标头

例如，要检查链接是否存在且不返回 404 Not Found 错误，可以使用以下代码：

```php
<?php
$url = 'http://www.example.com/bleh';
// Send GET request
$response = wp_remote_get( $url );
// Check for server response
if ( is_wp_error( $response ) ) {
    $code = $response->get_error_message();
    wp_die( 'Requests could not execute. Error was: ' . $code );
}
// Check that the server sent a *404 Not Found* HTTP status code
if ( wp_remote_retrieve_response_code( $response ) == 404 ) {
    wp_die( 'Link not found' );
}
// So far, so good
echo 'Link found';
?>
```

代码片段 wp_remote_check_404.php

您可以在接下来的示例和插件中更多地使用这些简单的配套函数。

## 高级配置和技巧

得益于这些 wp_remote_ 函数，您现在可以在标准 WordPress 环境中执行大多数涉及 HTTP 请求的任务。但并非所有环境都是常规的，也并非所有任务都是基本的。幸运的是，HTTP API 是可扩展且多功能的。

例如，企业环境中的网络通常位于防火墙或代理服务器后面，与外网隔离。您将现在阅读如何绕过此限制，并可能以不同方式处理 HTTP 响应。

在以下部分中，您还将学习如何利用其钩子和过滤器来微调 HTTP API 的行为，例如记录请求以进行故障排除。

### 代理支持

在计算机网络中，代理服务器是充当客户端和请求服务器之间中介的服务器。





HTTP API 的一个优点，也是它优于第一节中详细介绍的 PHP 原生函数的另一个原因，是它支持通过代理进行连接，无需额外的复杂配置。

要启用代理支持，只需让用户定义以下常量：

```php
<?php
define( 'WP_PROXY_HOST', 'firewall.corp.example.com' );
define( 'WP_PROXY_PORT', '3128' );
define( 'WP_PROXY_USERNAME', 'mylogin' );
define( 'WP_PROXY_PASSWORD', 'mypassword' );
?>
```

这对于企业环境中的用户尤其重要，因为在该环境中代理很常见，如果未配置或配置不正确，可能会阻止所有 WordPress 的传出请求。

在企业网络中，防火墙架构通常可以处理指向 Internet 的连接和留在内网上的连接，还可以使用另一个常量来指定不应经过代理的域名，用逗号分隔的列表：

```php
<?php
// these hosts will not go through the proxy
define( 'WP_PROXY_BYPASS_HOSTS', 'sales.example.com, hr.example.com' );
?>
```

博客域名和 localhost 会自动添加到此列表中，因此无需将其包含在内。

另外，在防火墙隔离的企业内网中为客户工作时，客户 IT 部门可能会担心将传出连接限制在受限的网站白名单上。如果是这种情况，请使用常量 WP_HTTP_BLOCK_EXTERNAL 和 WP_ACCESSIBLE_HOSTS，如下所示：

```php
<?php
// block all requests through the HTTP API
define( 'WP_HTTP_BLOCK_EXTERNAL', true );

// except for these hosts
define( 'WP_ACCESSIBLE_HOSTS', 'api.wordpress.org, sales.example.com, partner.web' );
?>
```

将 api.wordpress.org 包含在可访问主机列表中，可以确保核心、插件和主题的内置升级仍然可以正常工作。

## 过滤请求和响应

与任何其他 WordPress 代码诗一样，HTTP API 大量使用钩子，阅读 WP_Http 类的源文件，你可以发现触发的多个过滤器和动作。

## 示例：修改默认参数

例如，如果你希望所有插件在执行查询时都在服务器日志中展示你的 WordPress 技能，请添加以下过滤器和函数：

```php
<?php

// Hook into the filter that sets user agent for HTTP requests
add_filter( 'http_headers_useragent', 'boj_myplugin_user_agent' );

// Set your own user agent
function boj_myplugin_user_agent() {
    global $wp_version;
    return "WordPress version $wp_version ; ".
           "Need a WordPress specialist? contact us! ".
           "BOJ Studio www.example.com";
}

?>
```

此过滤器可以设置用户代理字符串的新默认值，这意味着你仍然可以按请求覆盖它，就像在之前的示例中伪装成通用 Internet 浏览器一样。

## 示例：记录 HTTP 请求和响应

在调试请求和服务器响应时非常有用的钩子是 'http_request_args' 和 'http_response' 过滤器，它们用于在请求执行前或服务器响应返回前允许修改请求参数。

在 WP_Http 类源代码（位于 wp-includes/class-http.php）中，你可以看到每个请求都应用了这两个过滤器：

```php
<?php

// before the request is sent, you will find:
$r = apply_filters( 'http_request_args', $r, $url );

// once the response is processed, you will read:
return apply_filters( 'http_response', $response, $r, $url );

?>
```

你现在将编写一个插件，将每个 HTTP 请求及其参数以及每个服务器响应记录到纯文本文件中。你可以在整个插件中使用 boj_loghttp 作为前缀。

```php
<?php
/**
Plugin Name: Log HTTP requests
Plugin URI: http://example.com/
Description: Log each HTTP requests into a flat text file for further analysis
Author: WROX
Author URI: http://wrox.com
*/
```

![](img/faa0d738571cb7845db4182d73d9a51c_271_0.png)

```php
// Hook into filters
add_filter( 'http_request_args', 'boj_loghttp_log_request', 10, 2 );
add_filter( 'http_response', 'boj_loghttp_log_response', 10, 3 );
```

```php
// Log requests
// Parameters passed: request parameters and URL
function boj_loghttp_log_request( $r, $url ) {
// Get request parameters formatted for display
$params = print_r( $r, true );
// Get date with format 2010-11-25 @ 13:37:00
$date = date( 'Y-m-d @ H:i:s' );
// Message to log:
$log = <<<LOG
$date: request sent to $url
Parameters: $params
--------------------------------------
LOG;

// Log message into flat file
error_log( $log, 3, dirname( __FILE__ ) . '/http.log' );
// Don't forget to return the requests arguments!
return $r;
}
```

```php
// Log responses
// Parameters passed: server response, requests parameters and URL
function boj_loghttp_log_response( $response, $r, $url ) {
// Get server response formatted for display
$resp = print_r( $response, true );
// Get date with format 2010-11-25 @ 13:37:00
$date = date( 'Y-m-d @ H:i:s' );
// Message to log:
$log = <<<LOG
$date: response received from $url
Response: $resp
--------------------------------------
LOG;

// Log message into flat file
error_log( $log, 3, dirname( __FILE__ ) . '/http.log' );

// Don't forget to return the response!
return $response;
}
?>
```

代码片段 plugin_boj_loghttp.php

这两个日志记录函数类似：它们从过滤器接收若干参数，然后使用 PHP 函数 `error_log()` 将其打印到纯文本文件中；最后，它们返回未修改的过滤值。

请注意这里用于界定字符串的特殊语法，称为 heredoc 语法。起始字符串定界符是 `<<<` 后面的标识符，而结束定界符是不缩进的标识符。

激活此插件后，它将开始将条目追加到插件目录中的 http.log 文件。这是一个有趣的插件，演示了 WordPress 核心的内部工作原理，因为例如，在检查插件、主题和核心的最新版本或获取仪表板中显示的 feed 时，它会记录与 `api.wordpress.org` 的所有事务。

> 请记住，记录事件仅用于调试，不适合生产环境，因为它可能会泄露敏感信息，甚至用日志数据填满磁盘空间。

## 示例：高级过滤

`WP_Http` 类中的过滤器和动作允许对 WordPress 处理 HTTP 请求的方式进行特定的自定义。

想象你正在为一位客户工作，客户想要一个可以监控 FTP 目录内容的插件。作为经验丰富的插件作者，你知道 HTTP API 仅支持 HTTP 和 HTTPS 协议，但作为经验丰富的 PHP 黑客，你也记得 CURL 扩展可以执行 FTP 请求。

你显然可以直接使用 CURL 而不是 HTTP API 函数来编写一些代码，但这不是最佳实践，因为你将失去对该 API 钩子的访问权限。

当你确信客户端服务器将支持 CURL 时，你可以编写一个特定的插件来利用 CURL 使用 FTP 协议的功能。

你现在可以编写此类插件的部分内容，以执行以下操作：

- 禁用除 CURL 以外的所有传输。
- 向 CURL 会话添加自定义参数。
- 获取并显示 FTP 目录的内容（例如，`ftp://ftp.gnu.org`，一个公共存储库）。

![](img/faa0d738571cb7845db4182d73d9a51c_274_0.png)

```php
<?php
// Disable all transports but curl
function boj_onlycurl_force_curl() {
    add_filter( 'use_streams_transport', '_return_false' );
    add_filter( 'use_fopen_transport', '_return_false' );
    add_filter( 'use_curl_transport', '_return_false' );
    add_filter( 'use_http_extension_transport', '_return_false' );
}

// Add a custom parameter to the CURL requests:
// display only file names of FTP directories (no attributes, size etc...)
function boj_onlycurl_hack_curl_handle( $handle ) {
    curl_setopt( $handle, CURLOPT_FTPLISTONLY, true );
    return $handle;
}

// Hook CURL requests to the above function
add_action( 'http_api_curl', 'boj_onlycurl_hack_curl_handle' );

// Now do the job
boj_onlycurl_force_curl();

var_dump( wp_remote_get( 'ftp://ftp.gnu.org' ) );
?>
```

代码片段 plugin_boj_onlycurl.php

通过使用 HTTP API，即使将其缩减为使用 CURL 扩展，你的代码仍然可以轻松与 WordPress 交互，例如与你之前定义的修改用户代理字符串的过滤器交互。

请注意你在这里使用的一个方便的函数：__return_false()。WordPress 中有几个快捷函数可以始终返回相同的值：__return_true()、__return_false()、__return_zero() 和 __return_empty_array()。

这些快捷函数旨在在过滤器上下文中使用，以便编写更简单的代码。以下三个示例是等效的：

```php
<?php
// 1. The old way
// You need to create an extra function that may be used only once
add_filter( 'somefilter', 'boj_always_return_false' );
function boj_always_return_false() {
    return false;
}

// 2. The convoluted short way
add_filter( 'somefilter', create_function('$a', 'return false;') );
?>
```





```
// 3. The elegant and simple way
add_filter( 'somefilter', '_return_false' );
?>
```

在 PHP 中使用匿名（或 lambda）函数配合 `create_function()` 有几个缺点，因此最好避免使用：

- 参数列表和函数体都是字符串，因此你需要格外注意转义和引号。
- 你喜欢的编辑器或 IDE 无法正确高亮字符串函数体中的代码，这使得编写更复杂的操作变得更加困难。
- 诸如 APC 或 PHP Accelerator 之类的 opcode 缓存无法缓存这些动态函数。

## 检查 HTTP 响应时的一些注意事项

当你想要通过 HTTP 请求以编程方式检查链接的存在性和有效性时，可以将分析分为两个步骤：如果请求成功且响应代码为 404，则知道链接不存在。否则，你可能需要根据上下文更仔细地检查事项：

- 如果请求是 `is_wp_error()`，可能是因为要检查的 URL 格式不正确，也可能是因为存在临时故障阻止你的 Web 服务器访问该 URL（连接问题、DNS 超时等）。
- 如果响应代码属于 5xx 家族（服务器错误，请记住表 9-2），这可能是临时服务器错误，因此你需要稍后再次检查。
- 某些 Web 服务器配置的处理“未找到”错误的方式与预期不同。例如，http://example.com/icons 会返回 404，而你可能期望服务器重定向到 http://example.com/icons/，而后者实际上是存在的。
- 某些代理或 DNS 服务器，尤其是在企业环境中，配置为成功处理所有请求，尽管它们本应返回错误：以下是在该类代理后面 `wp_remote_head( 'http://example.xml' )` 的实际返回（注意顶级域中的拼写错误），将不存在的域视为常规 404 错误。（尝试在浏览器中访问此 URL 时，请参见图 9-1 中的人类可读结果。）

```
array(4) {
  ["headers"]=>
  array(6) {
    ["cache-control"]=>
    string(8) "no-cache"
    ["pragma"]=>
    string(8) "no-cache"
    ["content-type"]=>
    string(24) "text/html; charset=utf-8"
    ["proxy-connection"]=>
    string(10) "Keep-Alive"
    ["connection"]=>
    string(10) "Keep-Alive"
    ["content-length"]=>
    string(3) "762"
  }
  ["body"]=>
  string(0) ""
  ["response"]=>
  array(2) {
    ["code"]=>
    int(404)
    ["message"]=>
    string(9) "Not Found"
  }
  ["cookies"]=>
  array(0) {
  }
}
```

![](img/faa0d738571cb7845db4182d73d9a51c_276_0.png)

图 9-1

## 实践：从远程 API 读取 JSON

既然你已经了解了 HTTP API 的大部分内容，是时候将你的知识付诸实践了。

Twitter 是一个有趣的实践场所，因为其 API 对开发者友好，拥有详尽的文档（参见 http://dev.twitter.com/doc/），并且可以以 JSON、XML 或 RSS 等多种格式输出结果。

> 使用远程 API 时，务必查看当前文档以了解最近的更改。通常情况下，第三方服务会引入新方法并弃用某些方法，这可能会破坏先前可用的代码。

在本节中，你将创建一个插件，用于获取给定 Twitter 用户名的关注者数量和最新状态更新。你还将学习如何获取和解析 JSON 数据，这是在使用远程 API 时经常遇到的格式。

## 获取和读取 JSON

你将轮询的 API URL 是 http://api.twitter.com/1/users/show.json?screen_name=$username，使用简单的 GET 请求。这将以 JSON 格式返回数据，当为人类阅读而格式化和缩进时，它看起来像这样：

```
{
    "followers_count" : 1731,
    "friends_count" : 108,
    "name" : "Ozh RICHARD",
    "description" : "WordPress & PHP hacker.",
    "screen_name" : "ozh",
    "status" : {
        "created_at" : "Sun Sep 05 09:01:56 +0000 2010",
        "id" : 23045381793,
        "retweet_count" : 1337,
        "text" : "I'm writing a book about WordPress plugins!",
    },
    "statuses_count" : 1730,
    "time_zone" : "Paris",
    "url" : "http://ozh.org/",
}
```

JSON（JavaScript 对象表示法）是一种流行的数据文本格式，具有“名称”：“值”对结构，类似于 PHP 多维数组。它流行的原因之一是，使用 json_encode() 和 json_decode() 函数可以轻松以编程方式解析和生成它。

> 供你参考，json_encode() 和 json_decode() 函数自 PHP 5.2 及更高版本起已内置。幸运的是，要求较宽松的 WordPress 版本在 wp-includes/compat.php 中为旧平台包含了这些函数的模拟实现。

将 JSON 数据收集到字符串 $json 后，函数 json_decode() 将其转换为对象或数组，如下所示：

```
<?php
// Convert JSON string to an object
$json_object = json_decode( $json );
$followers = $json_object->followers_count;
$last_tweet = $json_object->status->text

// Convert JSON string to an array: pass bool true as second parameter
$json_array = json_decode( $json, true );
$followers = $json_array['followers_count'];
$last_tweet = $json_array['status']['text'];
?>
```

## 你的功能性插件

你的完整插件名为“Twitter Info”，并使用 `boj_ti_` 作为前缀，如下所示：

![](img/faa0d738571cb7845db4182d73d9a51c_278_0.png)

```
<?php
/*
Plugin Name: Twitter Info
Plugin URI: http://example.com/
Description: Get number of followers and last tweet of a Twitter user
Author: WROX
Author URI: http://wrox.com
*/

// Define the Twitter username. Edit this.
define( 'BOJ_TI_USERNAME', 'osh' );

// Name of the transient key to cache values
define( 'BOJ_TI_KEY', 'boj_ti_key' );

// Poll Twitter API
// Return array of (follower count, last tweet), or false on error
function boj_ti_ask_twitter( ) {
    // Send GET request to Twitter API
    $api_url = 'http://api.twitter.com/1/users/show.json?screen_name=';
    $api_response = wp_remote_get( $api_url . urlencode( BOJ_TI_USERNAME ) );
    // Get the JSON object
    $json = wp_remote_retrieve_body( $api_response );
    // Make sure the request was successful or return false
    if ( empty( $json ) ) {
        return false;
    }
    // Decode the JSON object
    // Return an array with follower count and last tweet
    $json = json_decode( $json );
    return array(
        'followers' => $json->followers_count,
        'last_tweet' => $json->status->text
    );
}
// Return array of followers and last tweet, either from cache or fresh
function boj_ti_get_infos( $info = 'followers' ) {
    // first, look for a cached result
    if ( false == $cache = get_transient( BOJ_TI_KEY ) )
        return $cache[$info];

    // no cache? Then get fresh value
    $fresh = boj_ti_ask_twitter();

    // Default cache life span is 1 hour (3600 seconds)
    $cache = 3600;

    // If Twitter query unsuccessful, store dummy values for 5 minutes
    if( $fresh == false ) {
        $fresh = array(
            'followers' => 0,
            'last_tweet' => '',
        );
        $cache = 60*5;
    }

    // Store transient
    set_transient( BOJ_TI_KEY, $fresh, 60*5 );

    // Return fresh info
    return $fresh[$info];
}

// Echo number of followers
function boj_ti_followers() {
    $num = boj_ti_get_infos( 'followers' );
    echo "<p>I have $num followers on Twitter!</p>";
}

// Echo last tweet
function boj_ti_last_tweet() {
    $tweet = boj_ti_get_infos( 'last_tweet' );
    echo "<p>My last tweet: $tweet</p>";
}

// Register custom actions
add_action( 'boj_ti_followers', 'boj_ti_followers' );
add_action( 'boj_ti_last_tweet', 'boj_ti_last_tweet' );

?>
```

## 代码片段 plugin_boj_twitter_info.php

在此插件中，函数 boj_ti_ask_twitter() 向 Twitter API 发送 GET 请求，确保结果为 JSON，对其进行解码，并返回包含关注者数量和最后一条推文的数组。

函数 boj_ti_get_infos() 很好地利用了第 7 章“插件设置”中介绍的瞬态 API，以避免不断向 Twitter 请求最新结果。请注意，当 API 返回错误时，它还会缓存虚拟结果更短的时间。在处理你无法控制的第三方提供商时，涵盖所有可能的结果是一种良好的做法。





由于主函数 `boj_ti_get_infos()` 返回一个包含关注者数量和最后一条推文的数组，为了更方便，你添加了两个简单的快捷函数，以便轻松访问一个数据集，`boj_ti_followers()` 和 `boj_ti_last_tweet()`。

要使用你的插件，传统上会使用以下代码片段：

```php
<?php
if ( function_exists( 'boj_ti_followers' ) )
    boj_ti_followers()
?>
```

这样一来，如果出于某种原因你的插件被停用，调用未定义的函数也不会导致你的博客出错。

但请仔细查看插件的末尾。你定义了两个自定义动作。这种良好实践现在使你可以简单地使用这一行代码：

```php
<?php
do_action( 'boj_ti_followers' );
?>
```

使用这种方法对最终用户来说更简单（需要添加的代码更少）且更安全。（如果插件被停用，该动作根本不存在，也不会触发任何内容。）

## 实践：向远程 API 发送数据

你现在可以使用 `POST` 请求进行练习了。

编写一个简单的插件，可以自动将你的博客文章备份到 Tumblr，这是一个流行的免费博客平台，位于 http://www.tumblr.com/，并拥有简单的 API，文档位于 http://www.tumblr.com/docs/api/。

### 格式化 POST 请求参数

首先，你需要在那里创建一个账户，并记下用于登录的电子邮件和你的密码。

发送 `POST` 请求就像在网页浏览器中提交表单一样；你原本会写入表单字段的信息，而是被收集到一个数组中，作为请求的主体发送。

当你发布新文章时，你的插件可以将其标题和内容获取到 `$post_title` 和 `$post_content` 中。你现在可以向 Tumblr 写入 API 发送 `POST` 请求：

```php
<?php
// URL of the Tumblr API
$api = 'http://www.tumblr.com/api/write';

// Data for the POST request
$data = array(
    'email' => 'email@example.com',
    'password' => '123456',
    'title' => '$regular',
    'type' => '$post_title',
    'body' => '$post_body'
);

// Do the POST
$response = wp_remote_post( $api,
array(
    'body' => $data,
    'timeout' => 20
)
);
?>
```

POST 请求的数据作为请求参数数组中的 body 项传递，以及任何其他参数，例如这里的较长超时时间。

### 你的功能性插件

你的完整插件，名为 Simple Tumblr Backup，并使用 boj_stb 作为前缀，如下所示：

```php
<?php
/*
Plugin Name: Simple Tumblr Backup
Plugin URI: http://example.com/
Description: Backup posts to a Tumblr account as you publish them
Version: WROX 1.0
Author: WROX
Author URI: http://wrox.com/
*/

// Edit this:
define( 'BOJ_STB_TUMBLR_EMAIL', 'email@example.com' );
define( 'BOJ_STB_TUMBLR_PASS', '123456' );

// Actions when new post is published
add_action( 'draft_to_publish', 'boj_stb_newpost' );
add_action( 'pending_to_publish', 'boj_stb_newpost' );
add_action( 'future_to_publish', 'boj_stb_newpost' );

// Function called when new post. Expecting post object.
function boj_stb_newpost( $post ) {

// Get post information
$post_title = $post->post_title;
$post_content = $post->post_content;

// URL of the Tumblr API
$api = 'http://www.tumblr.com/api/write';

// Data for the POST request
$data = array(
    'email' => BOJ_STB_TUMBLR_EMAIL,
    'password' => BOJ_STB_TUMBLR_PASS,
    'type' => 'regular',
    'title' => $post_title,
    'body' => $post_content
);

// Do the POST request
$response = wp_remote_post( $api,
    array(
        'body' => $data,
        'timeout' => 20
    )
);
} // All done!
}
?>
```

这里的简单技巧是，将发送到 Tumblr 的函数挂钩到每个在发布新文章时触发的动作，这些动作属于以下场景之一：

- 最终发布的草稿文章（动作：'draft_to_publish'）
- 待审核并现已发布的文章（动作：'pending_to_publish'）
- 之前撰写但设置为未来日期的文章（动作：'future_to_publish'）

激活插件后，你在 WordPress 博客上发布的每篇文章都会自动备份到你的 Tumblr 账户，如图 9-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_282_0.png)

图 9-2

## 实践：读取任意内容

你并不总是能通过返回格式化 JSON 或 XML 结果的远程 API 进行轮询。有时，你需要获取任意内容，例如纯 HTML 页面，并从中提取信息。

在第 7 章中，使用暂存 API 的实际示例包含一个假设函数，用于从在线广播电台获取当前歌曲标题。使用的代码如下：

```php
<?php
// Fetches from an online radio a song title currently on air
function boj_myplugin_fetch_song_title_from_radio() {
    // ... code to fetch data from the remote website
    return $title;
}
?>
```

现在是时候让这个函数不再是虚构的，并编写代码来检索例如位于 http://www.knac.com/ 的广播电台 KNAC 当前正在播放的歌曲。

这个网站不提供方便的 API，但经过一些探索后，你会发现它的系统生成了一个位于 http://knac.com/text1.txt 的文本文件，格式如下：

```
text1<=b>NOW PLAYING</b>: EL DORADO<br><b>By:</b> IRON MAIDEN
<current_song> EL DORADO
<current_artist> IRON MAIDEN
<current_album> THE FINAL FRONTIER
<last_5_songs_played> 10:32:37 - SLAYER, WAR ENSEMBLE<br> (... snip ...)
```

它与 XML 略有相似，但并不是，你需要自己解析这个文件。你使用正则表达式从这段文本中提取所需的信息。

可用的函数现在如下所示：

![](img/faa0d738571cb7845db4182d73d9a51c_283_0.png)

```php
<?php
function boj_myplugin_fetch_song_title_from_radio() {
    $url = 'http://knac.com/text1.txt';
    $text = wp_remote_retrieve_body( wp_remote_get( $url ) );
    preg_match( '/<current_song>(.*)\</', $text, $matches );
    $song = trim( $matches[1] );
    preg_match( '/<current_artist>(.*)\</', $text, $matches );
    $artist = trim( $matches[1] );

    return "$song by $artist";
}
?>
```

*代码片段 plugin_boj_current_title.php*

这里用于捕获歌曲标题的正则表达式，例如，是 '/\<current\_song>(.*)<\/current\_song>/' ，其含义是：字符串 <current\_song> 后跟任意字符（点号）重复零次或多次（星号），直到行尾。

正则表达式是解析任意内容时的关键技能。如果你不熟悉它们，它们在第 6 章中有所介绍，之后你可以在 http://php.net/pcre 上了解更多。

## 创建你自己的插件仓库

WordPress 的一个优点是，当插件托管在 http://wordpress.org/extend/plugins 时，用户可以直接从他们的博客管理界面看到特定插件是否有新版本，并且可以在不离开博客的情况下进行更新。WordPress 的中央仓库是插件营销的一个关键功能，如在第 17 章“营销你的插件”中详细介绍。

话虽如此，你创建的并非所有插件最终都会在 WordPress 仓库中公开使用：客户通常要求为其创建的插件保持私有，或者你可能希望编写插件并通过自己的仓库出售。

即使你自己托管插件，也可以让用户享受 WordPress 内置升级功能的好处。

### WordPress 中插件升级的工作原理

WordPress 每天两次向 api.wordpress.org 发送当前已安装插件列表的请求。API 服务器会在有新版本时回复新版本列表及相关信息。

例如，如果你的博客上只安装并激活了一个插件，则作为 POST 发送到 http://api.wordpress.org/plugins/update-check/1.0/ 的请求将类似于此：

```php
<?php
// Sample request sent to api.wordpress.org to check for new plugins

$request = array(
    'plugins' => array (
        'boj_myplugin/plugin.php' => array (
            'Name' => 'My BOJ Plugin',
            'PluginURI' => 'http://example.com/',
            'Version' => '',
            'Description' => 'This plugin does incredible stuff',
```





```php
'Author' => 'Ozh',
'AuthorURI' => 'http://wrox.com/',
'TextDomain' => '',
'DomainPath' => '',
'Network' => false,
'Title' => 'My BOJ Plugin',
),
),
'active' => array (
0 => 'boj_myplugin/plugin.php',
),
),
?>
```

如果您的插件托管在 wordpress.org 上，并且有新版本可用，API 服务器将回复包含以下信息的数组：

```php
<?php
// Sample response from api.wordpress.org with new plugin versions, if any
$response = array(
'boj_myplugin/plugin.php' => array(
'id' => 10256,
'slug' => 'boj_myplugin',
'new_version' => '2.0',
'url' => 'http://wordpress.org/extend/plugins/boj_myplugin/',
'package' => 'http://downloads.wordpress.org/plugin/boj-myplugin.zip'
)
);
?>
```

因此，您的博客每 12 小时检查一次新插件版本，并将发送的请求和接收到的响应存储在名为 'update_plugins' 的站点瞬时数据中，包含以下信息：

- 'last_checked': 上次检查的时间
- 'checked': 当前已安装的插件及其版本列表
- 'response': API 服务器返回的带有新版本信息的响应

负责此行为的函数是 wp_update_plugins()，位于 wp-includes/update.php 中。

## 从插件轮询替代 API

现在您可以编写一个插件，它还会检查替代 API，以获取关于未托管在 WordPress 上的特定插件的新版本。

在您的博客存储站点瞬时数据之前，过滤器 'pre_set_site_transient_update_plugins' 会应用于瞬时数据值。此时，您的插件会向替代 API 发送请求，并将其响应追加到瞬时数据值中。如果适用，此响应包含关于新值的信息，以及一个不会托管在 wordpress.org 上的包 URL。

```php
<?php
/*
Plugin Name: BOJ Alternate Plugin API
Plugin URI: http://example.com/
Description: Checks for a new version of itself against a self hosted API
Version: 1.0
Author: Ozh
Author URI: http://wrox.com/
*/
```

```php
define( 'BOJ_ALT_API', 'http://example.com/plugin-api/' );
```

此常量定义了您的替代 API，用于发送关于此插件新版本的信息。您可以稍后为该 API 编写服务器脚本。

现在，在即将存储瞬时数据时检查 API 的函数如下：

```php
// Hook into the plugin update check
add_filter('pre_set_site_transient_update_plugins', 'boj_altapi_check');

// Check alternative API before transient is saved
function boj_altapi_check( $transient ) {
    // Check if the transient contains the 'checked' information
    // If no, just return its value without hacking it
    if( empty( $transient->checked ) )
        return $transient;

    // The transient contains the 'checked' information
    // Now append to it information from your own API

    $plugin_slug = plugin_basename( __FILE__ );

    // POST data to send to your API
    $args = array(
        'action' => 'update-check',
        'plugin_name' => $plugin_slug,
        'version' => $transient->checked[$plugin_slug],
    );

    // Send request checking for an update
    $response = boj_altapi_request( $args );

    // If response is false, don't alter the transient
    if( false == $response ) {
        $transient->response[$plugin_slug] = $response;
    }
    return $transient;
}
// Send a request to the alternative API, return an object or false
function boj_altapi_request( $args ) {
    // Send request
    $request = wp_remote_post( BOJ_ALT_API, array( 'body' => $args ) );
    // Request
    // Make sure the request was successful
    if ( is_wp_error( $request )
    || wp_remote_retrieve_response_code( $request ) != 200 ) {
        // Request failed
        return false;
    }
    // Read server response, which should be an object
    $response = unserialize( wp_remote_retrieve_body( $request ) );
    if ( is_object( $response ) ) {
        return $response;
    } else {
        // Unexpected response
        return false;
    }
}
```

函数 `boj_altapi_check()` 的目的是将关于您插件的信息插入到瞬时数据中，该信息来自 WordPress 仓库以外的地方，特别是新下载包的 URL。

此时，如果替代 API 回复该插件有新版本可用，您会看到一个升级链接（参见图 9-3），并可以使用您自己的包 URL 运行内置升级器（参见图 9-4）。

![](img/faa0d738571cb7845db4182d73d9a51c_287_0.png)

图 9-3

![](img/faa0d738571cb7845db4182d73d9a51c_288_0.png)

图 9-4

但事情还不完美：您还需要处理“查看版本详情”链接，此时它仍会从 api.wordpress.org 获取详细信息，从而显示空白屏幕。

您需要接管的内部函数是 plugins_api()（位于 wp-admin/includes/plugin-install.php 中），它使用过滤器 'plugins_api'：

```php
// Hook into the plugin details screen
add_filter('plugins_api', 'boj_altapi_information', 10, 3);

function boj_altapi_information( $false, $action, $args ) {

    $plugin_slug = plugin_basename( __FILE__ );

    // Check if this plugins API is about this plugin
    if( $args->slug == $plugin_slug ) {
        return false;
    }

    // POST data to send to your API
    $args = array(
        'action' => 'plugin information',
        'plugin_name' => $plugin_slug,
        'version' => $transient->checked[$plugin_slug],
    );

    // Send request for detailed information
    $response = boj_altapi_request( $args );

// Send request checking for information
$request = wp_remote_post( BOJ_ALT_API, array( 'body' => $args ) );

return $response;
}
?>
```

代码片段 boj_altapi.php

现在，如果您单击详细信息链接，您的插件可以从您自己的 API 获取信息，如图 9-5 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_289_0.png)

图 9-5

## 构建替代 API

当然，您的插件完全依赖于必须回复插件信息的替代 API。幸运的是，此类 API 相当容易实现。

在远程服务器上（在插件中定义为 'http://example.com/plugin-api/'），单个脚本可以处理插件可以发出的两种请求：

- 检查新版本（action 参数：'update-check'），需要回复包含较新的版本号和下载较新插件的包 URL。
- 检查有关更新插件的详细信息（action 参数：'plugin-information'）

```php
<?php
$action = $_REQUEST['action'];
$slug = $_REQUEST['plugin_name'];

// Create new object
$response = new stdClass;

switch( $action ) {

    // API is asked for the existence of a new version of the plugin
    case 'update-check':
        $response->slug = $slug;
        $response->new_version = '2.0';
        $response->url = 'http://example.com/boj-altapi/';
        $response->package = 'http://example.com/plugin-api/boj_altapi.zip';
        break;

    // Request for detailed information
    case 'plugin-information':
        $response->slug       = 'boj_altapi.php';
        $response->plugin_name = 'boj_altapi.php';
        $response->plugin_uri   = 'http://example.com/plugin-api/boj_altapi.php';
        $response->version      = '2.0';
        $response->requires     = '3.5';
        $response->tested       = '3.5.1';
        $response->downloaded   = 12540;
        $response->last_updated = '2010-08-23';
        $response->sections   = array(
            'description' => 'This plugin checks against a self-hosted API',
            'changelog'   => 'New features added!'
        );
        $response->download_link = 'http://example.com/plugin-api/boj_altapi.zip';
        break;
}
echo serialize( $response );
?>
```

代码片段 plugin-api/index.php

此单个脚本生成一个响应对象，该对象需要被序列化（即转换为字符串）以用于打印目的。其响应中的关键变量是未托管在 wordpress.org 上的 zip 包的 URL。

## 关于自托管 API 的几点注意事项

WordPress 插件 API 的灵活性支持各种定制，包括在需要时不绑定到 wordpress.org。

话虽如此，如果您打算公开发布插件，应考虑将其托管在 wordpress.org 上。您将在第 17 章中了解这样做如何在您的推广策略中发挥重要作用。

## 特殊情况：获取远程馈送

HTTP API 函数可以获取任何类型的远程内容，例如 HTML、图像、zip 存档或 JSON 数据。但是，要获取远程 RSS 馈送，有一个更好的替代方案：WordPress 附带了 SimplePie，这是一个流行且高效的第三方 RSS 和 Atom 馈送解析器。

您使用的函数是 fetch_feed()，它需要一个参数（馈送 URL，例如 http://example.com/feed/），并在失败时返回 WP_Error 对象，在成功时返回 SimplePie 对象。

为了说明如何使用 fetch_feed() 及其返回值，您现在可以从网站获取五篇最新文章，并显示它们的标题、发布日期和链接。





## 摘要

HTTP API 函数是您的博客与远程服务交互整个世界之间的桥梁。几乎所有现代 Web 服务都为开发者提供 API，这进一步扩大了 WordPress 插件的可能性范围。

本章您应该记住的一点是，要忘记 WordPress 之前生活中所做的事情，那时您可能已经习惯使用 CURL 编写 HTTP 请求。正如您在此处所学，依赖 WordPress API 能够提供更大的灵活性（利用 API 的内部钩子）和安全性，因为您可以确信 WordPress 会选择最佳可用函数来执行请求。

## 10

## 短代码 API

### 本章内容

- 创建自定义短代码
- 注册复杂且带参数的短代码
- 掌握高级短代码技巧
- 将您的网站与 Google Maps 连接

短代码是 WordPress 特有的代码，可让您轻松实现巧妙的功能，例如嵌入内容或创建通常需要大量复杂、难看的代码才能实现的对象。

在本章中，您将学习如何让插件用户仅使用几个字符，就能用高级可自定义内容增强他们的文章。

### 创建短代码

本节将教您什么是短代码，以及如何创建新短代码，从简单的字符串替换到带参数的高级函数。

### 什么是短代码

Shortcode API 可用于创建简单的宏代码，有时也被称为 bbcodes，因为它们与各种论坛和公告板中流行的语法相似。

简而言之，短代码是方括号之间的简单标签语法，例如 [something]，用于文章中。在呈现文章时，短代码会被动态替换为更复杂的用户自定义内容。请参见图 10-1，了解一个简单的短代码插件示例，该插件会将 [date] 替换为当前日期和时间。

![](img/faa0d738571cb7845db4182d73d9a51c_293_0.png)

图 10-1

WordPress 默认注册了您可以使用的短代码：当您上传多个附加到特定文章的图片时，您可以在文章中简单插入 [gallery]，该短代码将被替换为格式精美的图片画廊。

从技术角度讲，短代码可以是任何可作为数组键的字符串。例如，您可以注册以下不同的短代码：

- [foo]
- [Foo]
- [123]
- [133t]
- [Hello My Name Is Inigo Montoya]

在实际操作中，为简单起见，并避免不同短代码之间可能出现的冲突，您只应注册简短、小写、简单的字符串。

> 您不得为自己注册以下短代码：[wp_caption]、[caption]、[gallery] 和 [embed]。这些短代码由 WordPress 注册。

### 注册自定义短代码

现在您将学习如何注册自己的短代码，从简单的标签替换到更复杂且带参数的输出，包含实际用法。

以下短代码插件使用 `boj_scX` 作为前缀，其中 x 为数字。

### [book]

短代码最简单的用途是加快输入速度，将常用句子替换为更短或更容易记住的内容。

例如，如果您经常提到想在 Amazon 上推广的一本书，每次都要输入 “<a href="http://www.amazon.com/dp/0470560541">book</a>”，直接写 [book] 难道不是更快吗？

您使用的函数是 `add_shortcode()`，它需要两个参数：

- 标签模式（不包括周围的方括号）
- 用于替换标签的回调函数

![](img/faa0d738571cb7845db4182d73d9a51c_294_0.png)

```php
<?php
/*
Plugin Name: Shortcode Example 1
Plugin URI: http://example.com/
Description: Replace [book] with a long Amazon link
Version: 1.0
Author: Ozh
Author URI: http://wrox.com/
*/

// Register a new shortcode: [book]
add_shortcode( 'book', 'boj_sc1_book' );

// The callback function that will replace [book]
function boj_sc1_book() {
    return '<a href="http://www.amazon.com/dp/0470560541">book</a>';
}
?>
```

代码片段 plugin_boj_sc1.php

### 刚刚发生了什么？

- 使用 `add_shortcode()`，您已将 [book] 注册为新短代码，声明它将被函数 `boj_sc1_book()` 的输出替换
- 短代码回调函数，此处为 `boj_sc1_book()`，最终需要返回一个值。初学者常见的错误是使用 echo 输出值而不是返回它，这会导致短代码失效。

激活插件后，从现在起，在文章或页面中写入 “Buy my [book]”，它将被替换为 Amazon 链接。

请注意，WordPress 对短代码语法相当灵活：您或多或少可以模仿 XHTML 标签，可以输入 [book]、[book /]、[book/] 或 [book /]。唯一的要求是，左方括号与标签之间不能有空格。

### [books title="xkcd"]

如果您想推广不止一本书怎么办？

第一个选择是像之前一样创建多个简单短代码，每本书一个（例如 [book1]、[book2]、[book3] 等等）。您可以使用的更优雅的选择是为短代码引入属性，从而实现更智能的语法，例如 [book title="prowp"] 和 [book title="xkcd"]。

您可以再次使用相同的函数 add_shortcode()，但这次带有一个新参数 $attr，它接收属性 => 值对的数组。

![](img/faa0d738571cb7845db4182d73d9a51c_295_0.png)

```php
<?php
/**
* Plugin Name: Shortcode Example 2
* Plugin URI: http://example.com/
* Description: Replace [books title="xxx"] with different Amazon links
* Version: 1.0
* Author: Ozh
* Author URI: http://wrox.com/
*/
// Register a new shortcode: [books title="xxx"]
add_shortcode( 'books', 'boj_sc2_multiple_books' );

// The callback function that will replace [books]
function boj_sc2_multiple_books( $attr ) {
    switch( $attr['title'] ) {
        case 'xkcd':
            $asin = '0615314465';
            $title = 'XKCD Volume 0';
            break;

        default:
            $asin = '0470560541';
            $title = 'Professional WordPress';
            break;
    }
    return '<a href="http://www.amazon.com/dp/$asin">$title</a>';
}
?>
```

### 刚刚发生了什么？

- 您已注册一个新短代码 [books]。
- 您的回调函数 boj_sc2_multiple_books() 期望一个参数：$attr 将是短代码中使用的属性 => 值对数组。例如，写入 [books title='prowp']，回调函数将接收 array( 'title' => 'prowp' ) 作为其参数。
- 您的回调函数现在可以根据使用的属性返回不同的值。
- 如果您不带属性写入 [books]，回调函数将接收一个空字符串。您已将其编码为在这种情况下返回默认值。

### [amazon asin="12345"]book title[/amazon]

您可以通过新改进继续推进插件：Amazon 链接中的锚文本现在将被参数化。

使用的函数仍然是相同的 add_shortcode()，这次带有第二个参数 $content，它将接收任何封闭文本作为字符串：

![](img/faa0d738571cb7845db4182d73d9a51c_296_0.png)

```php
<?php
/**
 * Plugin Name: Shortcode Example 3
 * Plugin URI: http://example.com/
 * Description: Replace [amazon isbn="xxx"]book title[/amazon]
 * Version: 1.0
 * Author: Ozh
 * Author URI: http://wrox.com/
 */

// Register a new shortcode: [amazon isbn="123"]link title[/amazon]
add_shortcode( 'amazon', 'boj_sc3_amazon' );

// callback function for the [amazon] shortcode
function boj_sc_amazon( $attr, $content ) {
    // Get ASIN (Amazon Standard Identification Number)
    if ( isset( $attr['asin'] ) ) {
        $asin = preg_replace( "/[^\d]/", '', $attr['asin'] );
    } else {
        $asin = '0470560541';
    }

    // Sanitize content, or set default
    if ( !empty( $content ) ) {
        $content = esc_html( $content );
    } else {
        if ($asin == '0470560541') {
        $content = 'Professional WordPress';





} else {
    $content = 'this book';
}
}
return '<a href="http://www.amazon.com/dp/$asin">$Content</a>';
}
?>

Code snippet plugin_boj_sc3.php

### 刚刚发生了什么？

- 你已使用标签 `[amazon]` 注册了另一个短代码。
- 你的回调函数 `boj_sc3_amazon()` 现在期望两个可选参数：一个属性 => 值对的数组，以及一个位于开始和结束短代码之间的文本字符串。
- 回调函数可以处理缺少 ASIN 属性（Amazon 标准识别号）和/或书名的所有组合：`[amazon]`、`[amazon asin="123*"]` 和 `[amazon]awesome book[/amazon]` 均可完美工作。
- 你的短代码可以返回任意内容，因此请记住应用你在第 6 章“插件安全”中学到的技术：将 ASIN 过滤为仅包含数字，并确保书名可以安全显示，且不会破坏其所在的 `<a>` 标签。

## 总结：add_shortcode() 和回调函数

当你注册一个新短代码时，这两个参数定义了方括号标签模式和回调函数：

```php
<?php
add_shortcode( 'boj', 'boj_my_shortcode' );
?>
```

回调函数接收两个参数，如果省略则为空：一个属性 => 值对的数组，以及一个位于开始和结束短代码之间的内容字符串。与 HTML 一样，属性不区分大小写。

你可以像其他 PHP 函数一样定义默认值，并且函数最终必须返回某个内容。

```php
<?php
function boj_my_shortcode( $attr = array( 'var' => 'val' ), $content = 'book' ) {
    // $attr is an associate array
    // $content is a string
    return $something;
}
?>
```

短代码属性不区分大小写，可以有任意值或没有值，并支持带引号或不带引号。以下示例显示回调函数中数组 `$attr` 的值，具体取决于短代码的使用方式：

- [boj] : $attr 将是一个空字符串。
- [boj hello] : $attr 将是 array ( 'hello' )。
- [boj name=ozh skillz='1337' MAP='q3dm6'] : $attr 将是 array ( 'name' => 'ozh', 'skillz' => '1337', 'map' => 'q3dm6' )。

## 短代码技巧

短代码是用复杂且动态的内容丰富文章内容的绝佳方式。为了保证最佳的最终用户体验，作为插件作者，你应牢记两个原则：

- 使事物简单且防傻。
- 请记住它是动态的。

### 为用户着想，保持简单

作为插件用户，为自己的博客添加新功能并被允许编写一个可以显示更复杂内容的简单短代码，这很棒。但要记住短代码参数语法很麻烦：你最终会觉得自己必须学习一种新的标记语言。

回到带有 [amazon] 短代码的插件：你现在可以编写一个配套插件，添加 [amazonimage] 短代码以显示 Amazon 的产品图片。你可以指定 ASIN 编号、图片类型（书籍或 CD 封面）及其大小。

功能正常时，该插件允许诸如 [amazonimage asin='123456' type='CD' imagesize='small'] 之类的短代码。

当用户安装此插件很长时间后，他们可能会忘记属性名称和语法。是 [amazonimage] 还是 [amazoning]？至于属性，是 isbn 还是 asin？imagesize='large' 还是 'big'？type='CD' 还是 type='disc'？

提供大量选项很不错，但你不希望用户不得不查阅插件文档并获得糟糕的体验。相反，要使事物简单且防傻，以便用户能直觉地使用你的插件。

现在来看插件：

```php
<?php
/*
Plugin Name: Shortcode Example 4
Plugin URI: http://example.com/
Description: Replace [amazonimage] with images from Amazon
Version: 1.0
Author: Ozh
Author URI: http://wrox.com/
*/

// Register two shortcodes [amazonimage] and [amazoning]
add_shortcode( 'amazonimage', 'boj_sc4_amazonimage' );
add_shortcode( 'amazoning', 'boj_sc4_amazonimage' );

// Callback function for the shortcode
function boj_sc4_amazonimage( $attr, $content ) {

    // Get ASIN or set default
    $possible = array( 'asin', 'isbn', );
    $asin = boj_sc4_find( $possible, $attr, '0470560541' );

    // Get affiliate ID or set default
    $possible = array( 'aff', 'affiliate' );
    $aff = boj_sc4_find( $possible, $attr, 'aff_id' );

    // Get image size if specified
    $possible = array( 'size', 'image', 'imagesize' );
    $size = boj_sc4_find( $possible, $attr, '' );

    // Get type if specified
    if( isset( $attr['type'] ) ) {
        $type = strtolower( $attr['type'] );
        $type = ( $type == 'cd' || $type == 'disc' ) ? 'cd' : '';
    }

    // Now build the Amazon image URL
    $img = 'http://images.amazon.com/images/P/';
    $img .= $asin;

    // Image option: size
    if( $size ) {
        switch( $size ) {
            case 'small':
                $size = '_AA100';
                break;
            case 'large':
                $size = '_SCLZZZZZZZ';
                break;
            default:
                $size = '_AA175';
                break;
        }
    }
}

// Image option: type
if( $type == 'cd' ) {
    $type = '_PF';
}

// Append options to image URL, if any
if( $type || $size ) {
    $img = '.01.' . $type . $size;
}

// Finish building the image URL
$img = '.jpg';

// Now return the image
return '<a href="http://www.amazon.com/dp/$asin"><img src="$img" /></a>';
}

// Helper function:
// Search $find_keys in array $in_array, return $default if not found
function boj_sc4_find( $find_keys, $in_array, $default ) {
    foreach( $find_keys as $key ) {
        if( isset( $in_array[$key] ) )
            return $in_array[$key];
    }

    return $default;
}
?>
```

你首先会注意到，你使用相同的回调函数注册了两个短代码：这样，用户可以使用 [amazonimage] 或 [amazoning]。

然后看看插件如何将多个属性视为同义词：使用名为 boj_sc4_find() 的辅助函数，主回调函数检查 $attr['asin'] 或 $attr['isbn'] 的值，如果省略，则设置默认值。

作为非 WordPress 信息，还值得一提的是，这个插件有趣的部分在于利用 Amazon 构建图片 URL 的方式。基础 URL 是 http://images.amazon.com/images/P/，你在其后追加以下内容：

- > ASIN 编号，例如 'B0020E8MN4'。
- > 如果要添加选项，请追加 '.01'。
- > 这里使用的第一个可能选项是大小：例如，追加 '_AA100' 表示 100 像素宽，或追加 '_SL2ZZZZZZ' 表示大图片。
- > 另一个使用的可能选项是在封面下方添加 CD 图片：将 '_PF' 追加到图片 URL。
- > 最后，使图片 URL 以 '.jpg' 结尾。

激活插件，撰写一篇包含“Currently listening to [amazonimage asin= “B00008WT5E” type=”cd” size=”small”]”的文章，查看结果，它应该如图 10-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_301_0.png)

图 10-2

## 请记住动态性

短代码输出是动态生成的：每次 WordPress 显示页面（单篇文章、归档页）时，都会解析文章内容，并用回调函数返回的结果替换短代码。

迄今为止你在本章中编写的此类替换速度极快，注册新短代码时无需担心 WordPress 的性能问题。

但是，如果你的短代码要么从数据库获取信息，要么从远程网站获取信息，性能将变得至关重要：

- 在第一种情况下，你的代码会发出额外的 SQL 查询，这可能会妨碍慢速网络主机的性能。
- 在第二种情况下，你的短代码会执行外部 HTTP 请求，这可能会减慢整个页面渲染速度，而 WordPress 正在等待远程服务器响应以进行解析。

在这种情况下，你应该考虑缓存短代码的结果，例如在文章元数据中。在下一个插件中，你将实现这种缓存技术。





## 探秘内部机制

除了使用 add_shortcode() 注册新短代码外，这里还有关于短代码 API 的其他有趣函数和事实值得了解，随后还有一个有趣的插件来运用它们。

## $shortcode_tags

所有已注册的短代码都存储在全局数组 $shortcode_tags 中，以 'shortcode' => 'callback' 键值对形式存放：

```php
<?php
global $shortcode_tags;
var_dump( $shortcode_tags );

/* Result:
array (
    'wp_caption' => 'img_caption_shortcode',
    'caption' => 'img_caption_shortcode',
    'gallery' => 'gallery_shortcode',
    'embed' => 'embed',
    'amazonimage' => 'boj_ec4_amazonimage',
    'amazoning' => 'boj_ec4_amazonimage',
)
*/
?>
```

## remove_shortcode()

可以使用函数 remove_shortcode() 动态注销一个短代码。

```
Example: remove_shortcode( 'amazoning' );
```

## remove_all_shortcodes()

同样，可以使用不带参数的函数 remove_all_shortcodes() 动态注销所有短代码。从技术上讲，该函数只是将全局 $shortcode_tags 重置为空数组。

## strip_shortcodes()

函数 strip_shortcodes() 从字符串内容中移除已注册的短代码，如下示例所示：

```php
<?php
$content = <<<S
Some existing shortcodes: [amazonimage] [gallery]
These don't exist: [bleh] [123]
S;
echo strip_shortcodes( $content );

/* Result:
   Some existing shortcodes:
   These don't exist: [bleh] [123]
   */
?>
```

## shortcode_atts()

该函数可用于将用户属性与支持的属性列表进行比较，并在需要时填充默认值。

例如，看看内置短代码 [gallery] 的工作原理。其回调函数 gallery_shortcode() 处理短代码属性的方式如下：

```php
<?php
function gallery_shortcode( $attr ) {
    // Define supported attributes and their default values
    $defaults = array(
        'order'     => 'ASC',
        'orderby'   => 'menu_order ID',
        'id'        => post->ID,
        'itemtag'   => 'dl',
        'icontag'   => 'dt',
        'captiontag' => 'dd',
        'columns'   => 3,
        'size'      => 'thumbnail',
        'include'   => '',
        'exclude'   => ''
    );
    // Filter user entered attributes and set default if omitted
    $atts = shortcode_atts( $defaults, $attr );
    // [...] code continues ...
    // File: wp-includes/media.php
}
?>
```

在数组 $defaults 中设置完支持的属性及其默认值的详尽列表后，它会与数组 $attr 中的用户输入属性合并，任何未知属性都会被忽略。

## do_shortcode()

函数 do_shortcode() 会搜索作为参数传递的字符串内容中的短代码并对其进行处理。当 WordPress 初始化时，它会将过滤器 'the_content' 挂钩到此函数，以便处理文章内容：

```php
<?php
// In wp-includes/shortcodes.php
add_filter( 'the_content', 'do_shortcode', 11 );
?>
```

## 递归短代码

短代码包围的内容可能包含其他短代码。例如，你可以注册 [b] 和 [i] 来显示粗体和斜体文本，并且它应该能处理诸如 "[b]some [i]text[/i] here[/b]" 这样的嵌套结构。

这不是问题，因为短代码的回调函数可以递归调用 `do_shortcode()`：

![](img/faa0d738571cb7845db4182d73d9a51c_304_0.png)

```php
<?php
// add shortcodes [b] and [i]
add_shortcode( 'b', 'boj_sc5_italic' );
add_shortcode( 'i', 'boj_sc5_bold' );

// callback function: return bold text
function boj_sc5_bold( $attr, $content ) {
    return '<strong>' . do_shortcode( $content ) . '</strong>';
}

// callback function: return italic text
function boj_sc5_italic( $attr, $content ) {
    return '<em>' . do_shortcode( $content ) . '</em>';
}
?>
```

代码片段 plugin_boj_sc5.php

每个回调函数都会对其包围的文本应用短代码，以确保每个短代码都被处理。

## 评论插件的“BB代码”

现在可以编写一个新插件，在评论中启用类似 BB 的标签：评论者不需要使用常规 HTML 标签（如 <a> 或 <b>），而是需要使用 [url] 和 [b]，就像大多数论坛中一样。

该插件还将具有以下特性：

- 它不应改变作者撰写文章的方式（照常使用 HTML 标签）。
- 它不应应用于否则为文章注册的评论短代码，例如你之前插件中的 [amazonimage] 或 [gallery]。

插件如下：

![](img/faa0d738571cb7845db4182d73d9a51c_305_0.png)

```php
<?php
/**
Plugin Name: Shortcode Example 6
Plugin URI: http://example.com/
Description: Enables [url] and [b] shortcodes in comments
Version: 1.0
Author: Ozh
Author URI: http://wrox.com/
*/

// Hook into 'comment_text' to process comment content
add_filter( 'comment_text', 'boj_sc6_comments' );

// This function processes comment content
function boj_sc6_comments( $comment ) {
    // Save registered shortcodes:
    global $shortcode_tags;
    $original = $shortcode_tags;

    // Unregister all shortcodes:
    remove_all_shortcodes();

    // Register new shortcodes:
    add_shortcode( 'url', 'boj_sc6_comments_url' );
    add_shortcode( 'b', 'boj_sc6_comments_bold' );
    add_shortcode( 'strong', 'boj_sc6_comments_bold' );

    // Strip all HTML tags from comments:
    $comment = wp_strip_all_tags( $comment );

    // Process comment content with these shortcodes:
    $comment = do_shortcode( $comment );

    // Unregister comment shortcodes, restore normal shortcodes
    $shortcode_tags = $original;

    // Return comment:
    return $comment;
}

// the [b] or [strong] to <strong> callback
function boj_sc6_comments_bold( $attr, $text ) {
    return '<strong>' . do_shortcode( $text ) . '</strong>';
}

// the [url] to <a> callback
function boj_sc6_comments_url( $attr, $text ) {
    $text = esc_url( $text );
    return "<a href='$text'>$text</a>";
}
?>
```

代码片段 plugin_boj_sc6.php

## 刚刚发生了什么？

- 1. 如你所见，你的插件并不会从一开始就直接注册新短代码 `[url]` 和 `[b]`；否则，它们会干扰文章内容。相反，插件首先会捕获每条评论的内容。
- 2. 评论处理函数 `boj_sc6_comments()` 会先复制所有短代码，然后注销它们。
- 3. 然后注册新短代码：`[url]` 和 `[b]`。（`[strong]` 将等同于 `[b]`，以方便用户。）
- 4. 存储在变量 `$comment` 中的评论内容会被清除常规 HTML 标签，然后应用到新注册的短代码上。
- 5. 注意，粗体文本的短代码回调函数如何递归调用 `do_shortcode()`，从而支持嵌套结构。
- 6. 原始短代码会被恢复；顺便提一下，评论短代码 `[url]` 和 `[b]` 会被注销。
- 7. 格式化后的评论内容会被返回以供显示。

激活插件并输入一条新评论：如图 10-3 所示，HTML 标签会被忽略；[b] 和 [url] 短代码会被处理，但常规短代码（例如 [gallery]，否则会应用于文章）则不会。

![](img/faa0d738571cb7845db4182d73d9a51c_306_0.png)

图 10-3

## 短代码嵌套限制

如前所述，WordPress 可以处理嵌套短代码结构，前提是它们的回调函数递归调用 do_shortcode()。然而，这种处理方式有局限性，有时可能会失败，正如你即将看到的。

以下结构没问题，因为嵌套的短代码不同，并且每个都被正确包围：

```
Works:
[foo]
[bar]
[baz]
[/bar]
[/foo]
```

如果在同一短代码内嵌套短代码，解析器将失败：

```
Fails:
[foo]
[foo]
[/foo]
[/foo]
```

另外，请记住短代码可以是自闭合的（独立的 [foo] 或 [foo/]）或包围内容（[foo]content[/foo]），这也可能导致某些结构无法正确解析：

```
Fails:
[foo]
[foo]
content
[/foo]
```

## 集成 Google Maps

作为使用短代码的一个完整且更复杂的示例，你现在将制作一个可以将 Google Maps 集成到 WordPress 驱动的网站中的插件。

Google 提供多种不同的 API 来访问其服务，尤其是映射服务，该服务使用两个相关服务：地理编码 API 和地图 API。

> Google 提供了关于 Google Maps API 的详细文档。你可以在 http://code.google.com/apis/maps/documentation/javascript/ 上找到更多信息。





在本节中，你将编写一个插件，将纯文本地址（例如“111 River Street Hoboken, NJ 07030”）转换为动态生成的交互式 Google 地图。

## 访问 Google 地理编码 API

将地址转换为地图的第一步是对此地址进行“地理编码”。地理编码定义为将标准地址（例如“108 Ocean Ave. Amityville, NY 11701”）转换为地理经纬度坐标（例如“40.6665060, -73.4147750”）的过程。这些坐标由 Google Maps API 用于在地图上定位特定位置，并根据指定的坐标在地图上绘制标记。

目前，Google 地理编码 API 可以以两种格式返回结果：JSON 或 XML。在本示例中，你将使用 JSON 格式，并运用第 9 章“HTTP API”中关于 HTTP 请求的技术。

Google 已使与其 API 交互的过程变得简单。要检索坐标，你可以请求以下 URL：http://maps.google.com/maps/api/geocode/$output?parameters，其中 $output 将是格式输出（例如“json”），而 $parameter 将是用于地理编码的附加参数查询字符串。

你只需向此 API 传递两个必需参数：address 或 latlng，以及 sensor：

- 由于你不知道纬度和经度坐标，因此使用 address 参数。该参数是你要地理编码的完整纯文本地址，采用 URL 编码形式。
- sensor 参数指示请求是否来自带有位置传感器的设备（例如智能手机）。将此变量设置为 false。

你可以通过在任何浏览器中加载地理编码 API URL 并填充所需参数来轻松测试此功能：http://maps.google.com/maps/api/geocode/json?address=1600+PennsylvaniaAve.+Washington,+DC&sensor=false。

如你所见，返回的 JSON 结果包含地址的经纬度坐标以及其他数据，例如邮政编码（我们在请求中未发送该数据）。

现在编写函数 `boj_gmap_geocode()` 来对地址进行地理编码：

```php
<?php

// Geocode an address: return array of latitude & longitude
function boj_gmap_geocode( $address ) {
    // Make Google Geocoding URL
    $map_url = 'http://maps.google.com/maps/api/geocode/json?address=';
    $map_url .= urlencode( $address ).'&sensor=false';

    // Send GET request
    $request = wp_remote_get( $map_url );

    // Get the JSON object
    $json = wp_remote_retrieve_body( $request );

    // Make sure the request was successful or return false
    if( empty( $json ) )
	return false;

    // Decode the JSON object
    $json = json_decode( $json );

    // Get coordinates
    $lat = $json->results[0]->geometry->location->lat; //latitude
    $long = $json->results[0]->geometry->location->lng; //longitude

    // Return array of latitude & longitude
    return compact( 'lat', 'long' );
}
?>
```

此函数向 Google 地图地理编码 API 发送请求，并接收 JSON 响应，解码后包含纬度和经度。对其进行测试以检查返回值格式：

```php
<?php
$coords = boj_gmap_geocode( '108 Ocean Ave. Amityville, NY' );
var_dump( $coords );

/* Result:
array(2) {
  ["lat"]=> float(40.666506)
  ["long"]=> float(-73.414775)
}
*/
?>
```

有关此函数中使用的函数的更多详细信息和说明，请参阅第 9 章。

### 存储 API 结果

短代码的一个重要方面是它们每次都会动态生成内容。但每次显示文章时都向 Google 地图地理位置 API 发出 HTTP 请求效率不高，因为这会减慢每次页面加载速度。

作为替代方案，当地址已被地理定位时，你可以将其坐标存储在附加到文章的元数据中。这样，下次显示同一篇文章时，纬度和经度将与其他所有文章元数据一起自动从数据库中获取，从而节省一次 HTTP 请求。

> 文章元数据（在 WordPress 编写界面中可作为“自定义文章字段”访问）与文章数据本身同时获取，因此读取其中存储的信息不会发出额外的 SQL 查询。有关文章元数据的更多信息，请参阅第 11 章“扩展文章”。

与使用函数 `boj_gmap_geocode()` 从 Google API 获取坐标不同，你可以使用代理函数 `boj_gmap_get_coords()`，它首先检查文章元数据中的信息。如果信息缺失，它将从 Google 重新获取，然后将其存储在元数据中以便以后更快地重复使用。

以下是你的代理函数：

```php
<?php

// Convert a plain text address into latitude & longitude coordinates
// Retrieved from meta data if possible, or get fresh then cached otherwise
function boj_gmap_get_coords( $address = '111 River Street Hoboken, NJ' ) {

    // Current post id
    global $id;

    // Check if we already have this coordinates in the database
    $saved = get_post_meta( $id, 'boj_gmap_addresses' );
    foreach( (array)$saved as $saved ) {
        if( isset( $saved['address'] ) && $saved['address'] == $address ) {
            extract( $saved );
            return compact( 'lat', 'long' );
        }
    }

    // Coordinates not cached: let's fetch them from Google
    $coords = boj_gmap_geocode( $address );
    if( !$coords ) {
        return false;
    }

    // Cache result in a post meta data
    add_post_meta( $id, 'boj_gmap_addresses', array(
        'address' => $address,
        'lat' => $coords['lat'],
        'long' => $coords['long']
    ) );

    extract( $coords );
    return compact( 'lat', 'long' );
}
?>
```

每次首次对地址进行地理定位时，`add_post_meta()` 调用会将类似于以下内容的数组插入到名为 'boj_gmap_addresses' 的文章元数据中：

```php
array(
    'address' => '108 Ocean Ave. Amityville, NY',
    'lat' => 40.666506,
    'long' => -73.414775
)
```

在下次页面加载时，应从文章元数据中找到并检索坐标。

## 访问 Google 地图 API

现在你知道如何使用 Google 地理编码 API 将地址转换为经纬度坐标，你可以使用 Google 地图 API 将这些坐标绘制到 Google 地图上。

### API 概念

交互式 Google 地图是使用 JavaScript 创建的，必须将其插入到要显示地图的页面中。在将其直接集成到插件之前，你将学习如何在 HTML 页面中嵌入此类地图：

首先，你需要插入主脚本：

```html
<script type="text/javascript"
src="http://maps.google.com/maps/api/js?sensor=false">
```

然后，插入特定于地图的 JavaScript 部分，将其封装在其自身的函数中：

```javascript
function initialize_map() {
```

一个对象持有带有特定纬度和经度参数的 Google 地图新实例：

```javascript
var myLatlng = new google.maps.LatLng(45.124099, -123.113634);
```

另一个对象可以定义地图选项：其缩放级别、中心位置以及地图类型（地形、道路、卫星或混合）：

```javascript
var myOptions = {
    zoom: 4,
    center: myLatlng,
    mapTypeId: google.maps.MapTypeId.SATELLITE
}
```

现在，你将地图附加到 HTML 对象（例如 <div>）：这里带有属性 id "map_canvas"：

```javascript
var map = new google.maps.Map( document.getElementById("map_canvas"), myOptions );
```

以下字符串保存自定义文本，该文本在点击地图上的标记时显示的信息窗口中显示：

```javascript
var contentString = '<div id="content">'+'
    '<p><b>Firefox Crop Circle</b>: Somewhere in a field in Oregon'+'
    ', this 67 metre wide icon was created by the Oregon State University'+'
    'Linux Users Group to celebrate the launch of Firefox version 2</p>'+'
    '</div>';
```

此字符串现在附加到 InfoWindow 对象的新实例：

```javascript
var infowindow = new google.maps.InfoWindow({
    content: contentString
});
```





现在，在地图上放置一个标记：

```
var marker = new google.maps.Marker({
    position: myLatlng,
    map: map,
    title: 'Firefox Crop Circle'
});
```

最后，添加行为，使得点击标记时信息窗口弹出：

```
google.maps.event.addListener(marker, 'click', function() {
    infowindow.open(map, marker);
});
```

快完成了！现在创建将接收地图的空 HTML 对象，并调用将显示地图的 JavaScript 函数：

```
<p>The map will display here:</p>
<div id="map-canvas" style="width:600px; height:600px"></div>
<script type="text/javascript">initialize_map()</script>
```

代码片段 google_maps_api_example.html

本文件概述了 Google Maps API 的概念并显示地图，如图 10-4 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_312_0.png)

## 图 10-4

现在你已准备好在插件中实现动态 Google 地图。

## 插件实现

现在你来编写插件的核心部分：注册短代码 `[googlemap]` 并显示 Google 地图的函数。短代码的用法如下：

```
[googlemap width=500 height=300 zoom=12]Elm Street, Springwood, Ohio[/googlemap]
```

首先，注册短代码本身。你也可以选择注册各种指向同一回调的类似短代码，例如 `[googlemaps]`、`[google_map]` 和 `[google_maps]`。

```
<?php
// add the [googlemap] shortcode support
add_shortcode( 'googlemap', 'boj_gmap_generate_map' );
```

现在开始定义回调函数，以解析和处理短代码属性及其内容：

```
// The shortcode callback
function boj_gmap_generate_map( $attr, $address ) {
    // Set map default
    $defaults = array(
        'width' => '500',
        'height' => '500',
        'zoom' => 12,
    );

    // Get map attributes (set to defaults if omitted)
    extract( shortcode_atts( $defaults, $attr ) );
}
```

第一部分设置一个默认值数组，并使用返回数组的函数 `shortcode_atts()` 将其与实际属性合并。然后 `extract()` 调用从数组中导入变量，例如 array( 'size' => 300 ) 变为 $size = 300。

```
// get coordinates
$coord = boj_gmap_get_coords( $address );

// Make sure we have coordinates, otherwise return empty string
if ( !$coord )
    return '';
```

你在这里所做的是对地址进行地理编码（无论是来自新鲜 API 数据还是文章元数据），如果地理编码失败（例如，你的服务器与 Google 之间出现临时连接问题），则返回空字符串。

```
// Output for the shortcode
$output = '';

// populate $lat and $long variables
extract( $coord );
```

现在你拥有了所有所需变量，对其进行净化以便输出。有些将包含在 JavaScript 字符串中，有些用作 HTML 属性，因此你可以使用第 6 章中描述的适当转义函数：

```
// Sanitize variables depending on the context they will be printed in
$lat = esc_js( $lat );
$long = esc_js( $long );
$address = esc_js( $address );
$zoom = esc_js( $zoom );
$width = esc_attr( $width );
$height = esc_attr( $height );
```

现在你插入 JavaScript 部分。

通常，你会将主脚本插入文档的 <head> 中，但在这种情况下这会适得其反，因为即使页面上没有任何文章需要它，脚本也会被插入。

相反，你将其作为短代码返回的一部分内联插入，同时确保每页只输出一次：

```
// generate a unique map ID so we can have different maps on the same page
$map_id = 'boj_map_' . md5( $address );

// Add the Google Maps main javascript only once per page
static $script_added = false;
if( $script_added == false ) {
    $output .= '<script type="text/javascript"
    src="http://maps.google.com/maps/api/js?sensor=false"></script>';
    $script_added = true;
}
```

现在你可以插入特定于地图的 JavaScript。每个函数和每个地图占位符都将使用先前生成的 $map_id 变量唯一命名，因此你可以在同一页面上放置多个地图：

```
// Add the map specific code
$output .= <<<CODE
<div id="$map_id"></div>

<script type="text/javascript">
function generate_$map_id() {
    var latlng = new google.maps.LatLng( $lat, $long );
    var options = {
        zoom: $zoom,
        center: latlng,
        mapTypeId: google.maps.MapTypeId.ROADMAP
    }

var map = new google.maps.Map(
    document.getElementById("$map_id"),
options
});
var legend = '<div class="map_legend"><p> $address </p></div>';
var infowindow = new google.maps.InfoWindow({
    content: legend,
});
var marker = new google.maps.Marker({
    position: latlng,
    map: map,
});
google.maps.event.addListener(marker, 'click', function() {
    infowindow.open(map, marker);
});
}
generate_$map_id();
</script>
```

根据用户定义的属性，向输出追加一些简单的样式：

```
<style type="text/css">
.map_legend {
    width:200px;
    max-height:200px;
    min-height:100px;
}
#$map_id {
    width: {$width}px;
    height: {$height}px;
}
</style>
```

CODE:

当然，不要忘记返回短代码替换的内容：

```
}
return $output;
?>
```

![](img/faa0d738571cb7845db4182d73d9a51c_315_0.png)

现在你的插件已准备就绪！创建一篇新文章，例如，写入以下短代码：
[googlemap width=450 height=300 zoom=14]108 Ocean Ave. Amityville, NY[/googlemap]。
你的文章将如图 10-5 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_316_0.png)

图 10-5

## 更多短代码快速创意

短代码可以轻松添加有趣且实用的功能，同样，你的想象力是极限。例如，你可以注册短代码来显示仅限会员的内容、显示时限内容、混淆电子邮件地址等。在以下部分中，你将了解几种选项。

### 显示仅限会员的内容

你现在要实现的第一个快速短代码是一种向仅登录用户显示内容的巧妙方法。例如，它在文章中的用法如下：

```
Today's Jedi pro-tip is:
[members]Use the force![/members]
```

此类短代码的代码和函数如下，是一个简单的片段：

```
<?php
add_shortcode( 'members', 'boj_sc8_loggedin' );
function boj_sc8_loggedin( $attr, $content ) {
    if ( is_user_logged_in() ) {
        return $content;
    } else {
        return "<p>Members Eyes Only</p>\n";
    }
}
```

代码片段 plugin_bio_sc8.php

结果是你将内容包裹在 [members] 短代码之间，只有登录的读者才能看到它。关于同一概念的更详细示例，请回到第 8 章“用户”。

### 显示时限内容

你将编写的另一个简单而有价值的短代码将允许显示时限内容，例如仅在 24 小时内有效的促销链接：

```
[24hours] link valid for 24 hours only: [/24hours]
http://example.com/promo/[/24hours]
```

要实现此短代码，你需要以下片段，它将简单地将当前时间与文章发布时间进行比较：

![](img/faa0d738571cb7845db4182d73d9a51c_317_0.png)

```
<?php

add_shortcode( '24hours', 'boj_sc8_24hours' );

function boj_sc8_24hours( $attr, $content ) {
    $now = time();
    $post_time = get_the_date( 'U' );
    if ( ( $now - $post_time ) > 86400 ) {
        return 'Offer has expired!';
    } else {
        return $content;
    }
}

?>
```

代码片段 plugin_bio_sc8.php

如果当前文章发布时间超过 86400 秒（即 24 小时），则 [24hours] 标签内的文本将不会显示。

### 混淆电子邮件地址

你将编码的下一个快速短代码创意是一种实用方法，可将纯文本电子邮件地址转换为对垃圾邮件机器人来说被混淆（即不易读取）的 mailto: 链接。在文章中，你只需输入：

```
Email me at [email]oz@ozh.org[/email]
```




短代码函数将使用 WordPress 的 antispambot() 函数，该函数将字符转换为垃圾邮件机器人和电子邮件收集者不易读取的 HTML 实体：

```php
<?php
add_shortcode( 'email', 'boj_sc8_email' );
function boj_sc8_email( $attr, $content ) {
    if( is_email( $content ) ) {
        $content = antispambot( $content );
        return sprintf( '<a href="mailto:%s">%s</a>', $content, $content );
    }
    else {
        return '';
    }
}
?>
```

结果是你将电子邮件地址包含在 [email][/email] 标签之间，短代码将对其进行混淆。例如，'ozh@ozh.org' 的实际返回值为 '&#111;z&#104;&#64;&#111;&#122;&#104;&#46;&#111;&#114;&#103;'。

## 摘要

短代码为最终用户打开了高级、可定制和动态内容的大门，这些用户可能没有知识或意愿编写复杂的 HTML、JavaScript、CSS 或 PHP。

使用短代码，你可以向客户提出高级宏，以极低的开发成本为你的工作增加很多价值。

## 11

## 扩展文章：元数据、自定义文章类型和分类法

### 本章内容

- 创建自定义文章类型
- 使用自定义文章类型
- 添加和使用文章元数据
- 创建自定义分类法
- 使用自定义分类法

在 WordPress 中，文章代表网站的内容。内容通常是拥有网站最重要的方面。分类法是对文章进行分类或归类的一种方式。元数据是关于单个文章的附加信息。将这些内容结合起来，可以构建任何可以想象的网站类型。

在本章中，你将构建一个存储用户音乐收藏的单个插件。本章中的文章类型和分类法部分都对整个插件有所贡献。本章中提供的几乎每个代码片段都对插件有所贡献，并让你了解所介绍的主题如何协同工作来管理内容。

关于文章类型、文章元数据和分类法需要注意的一个重要事项是，它们在网站前端的显示通常由主题控制，因此插件开发者并不总是能完全控制这种处理方式。当然，这取决于插件为用户提供的功能。WordPress 主题开发超出了本书的范围，但了解主题在 WordPress 环境中的工作原理可以增强你的插件开发技能。

### 创建自定义文章类型

默认情况下，WordPress 有几种预定义的文章类型，使用户能够创建和管理其网站的内容。对于普通博客用户来说，这些文章类型就是他们所需要的全部。

- 文章 — 通常按从新到旧的顺序在网站上展示的博客文章
- 页面 — 顶级的层次化内容类型，例如关于、联系以及众多其他页面
- 附件 — 附加到其他文章类型的媒体，例如文章的图片和视频
- 修订版 — 其他文章类型的修订版，用作备份系统，以防用户需要恢复到旧版本
- 导航菜单项 — 使用 WordPress 内置菜单管理系统添加到导航菜单的项目

随着 WordPress 成为更广泛使用的系统，运行不符合此预定义模式（该模式传统上用于运行博客）的网站需要其他类型的内容。WordPress 使插件开发者能够创建其他内容类型来处理许多不同的场景。

### 文章类型的可能性

当 WordPress 3.0 发布时，它打开了无限可能性的大门。用户可以使用该平台运行任何类型的网站。WordPress 成为与其他更强大的内容管理系统（CMS）竞争的有力竞争者。它不再需要仅被视为一个博客平台。

今天，你可以在 WordPress 中使用自定义文章类型来定义任何类型的内容。以下是自定义文章类型可以处理的示例列表：

- 音乐收藏
- 产品推荐语
- 在线商店
- 名言名句
- 事件日历
- 照片作品集
- 图书数据库
- 图片幻灯片
- 视频

### 注册文章类型

WordPress 使开发者能够用少量代码轻松介入并创建新的文章类型。在深入文章类型创建过程之前，你需要了解用于创建文章类型的主要函数及其参数。

### register_post_type

你使用 register_post_type() 函数为网站创建新的文章类型。它使用简单，并在创建文章类型时为插件开发者提供了很大的灵活性。

```php
<?php
register_post_type( $post_type, $args );
?>
```

register_post_type() 函数返回文章类型对象，并接受两个参数。

- $post_type — 文章类型的名称。这应仅包含字母数字字符和下划线。
- $args — 定义文章类型及其在 WordPress 中处理方式的参数数组。

WordPress 为 $args 参数启用了许多不同的参数，每个参数都有其独特的功能，有助于定义你的文章类型在 WordPress 环境中的工作方式。以下描述让你对每个参数有基本的了解。

### public

该参数处理文章类型是否应在网站前端和后端显示。默认情况下，此值设置为 false。这是一个兜底参数，如果未单独设置，它将定义 show_ui、publicly_queryable 和 exclude_from_search 参数。

### show_ui

show_ui 控制是否应在管理后台为文章类型显示管理屏幕。这默认为 public 参数设置的值。

### publicly_queryable

publicly_queryable 控制文章类型是否应从网站前端公开查询。这默认为 public 参数设置的值。

### exclude_from_search

此参数允许你将文章类型的文章从网站搜索结果中排除。默认情况下，此值设置为 public 参数的值。

### supports

supports 参数允许插件定义其文章类型支持哪些功能。它接受一组 WordPress 内部检查的值。但是，WordPress 支持的功能并不是文章类型可以支持的唯一功能。其他插件/主题可以选择检查某些功能的支持情况。

WordPress 检查以下功能的支持情况。如果你的插件未设置此参数，则默认为 title 和 editor 参数。

- title — 允许用户输入文章标题。
- editor — 在文章编辑屏幕上显示带有媒体上传器的内容编辑器。
- author — 提供一个选择框来选择文章的作者。
- thumbnail — 为文章展示特色图片框。
- excerpt — 在文章编辑屏幕上创建摘要编辑器。
- comments — 显示是否将为此类型的文章启用评论。
- trackbacks — 显示是否将为此类型的文章启用 trackbacks 和 pingbacks。
- custom-fields — 在文章编辑屏幕上显示自定义字段编辑区域。
- page-attributes — 显示用于选择文章顺序的属性框。hierarchical 参数必须设置为 true 才能使其工作。
- revisions — 保存此类型文章的修订版。

### labels

labels 参数是在管理后台各处为文章类型显示的文本字符串数组。有关每个标签的详细信息，请参阅“设置文章类型标签”部分。

### capability_type

此参数允许你添加一组自定义权限。它充当创建新权限的兜底术语。capabilities 参数可以覆盖由此参数设置的单个权限。默认情况下，其值为 post。

### capabilities

capabilities 参数是编辑、删除、阅读和发布此类型文章所需的自定义权限数组。有关每个权限的详细信息，请参阅“使用自定义权限”部分。

### hierarchical

hierarchical 参数允许你将此类型的文章设置为按层次结构排序（例如 WordPress “页面”文章类型）或非层次结构排序（例如 WordPress “文章”文章类型）。如果设置为 true，文章可以按层次结构、树状结构排列。默认情况下，该参数设置为 false。

### has_archive

has_archive 参数为文章类型创建存档页面，类似于显示网站最新博客文章的 WordPress 文章页面。这些文章的显示方式取决于用户安装的主题。默认情况下，此参数设置为 false。如果设置为 true，WordPress 将创建存档。

### query_var

此参数是此类型文章的查询变量名称。例如，当从数据库查询此类型的文章时，你会使用此参数。




## rewrite

rewrite 参数为该文章类型创建唯一的永久链接。其有效值为 true、false 或数组。如果设置为 true，它将从 query_var 参数和单个文章标题创建永久链接。如果设置为 false，则不会创建永久链接结构。

如果使用参数，可以设置以下几个值：

- with_front — 是否在永久链接前添加永久链接前缀。默认情况下，此项设置为 true。
- slug — 在永久链接中用于文章标题之前的唯一字符串。默认情况下，此项为 query_var 参数。
- feeds — 该文章类型是否应为其文章提供 feed。has_archive 参数需要设置为 true 才能生效。如果两者均未设置，其值将默认为 has_archive 的值。
- pages — 文章类型存档页面是否应分页。默认情况下，此项设置为 true。仅当 has_archive 参数也设置为 true 时，此功能才有用。

## taxonomies

taxonomies 参数允许你为文章类型添加对现有分类法的支持。它接受一个分类法名称数组作为其值。有关如何执行此操作的更多详细信息，请参阅“附加现有分类法”部分。

## menu_position

menu_position 允许你设置管理菜单项在管理菜单中显示的位置。默认情况下，新文章类型会添加到“评论”菜单项之后。

## menu_icon

此参数接受一个图像文件名，用作管理菜单中的菜单图标。

## show_in_nav_menus

如果要允许此类型的文章出现在 WordPress 导航菜单中，请将此项设置为 true；否则，将其设置为 false。默认情况下，它设置为 public 参数的值。

## can_export

WordPress 具有导入/导出功能，允许用户导入或导出文章。此参数允许你设置用户是否可以导出此类型的文章。默认情况下，它设置为 true。

## register_meta_box_cb

插件可以向编辑文章页面添加元框。此参数允许插件为在此文章类型的 add_meta_box() 函数中添加自定义元框设置自定义回调函数（有关使用元框的详细信息，请参见第 4 章“在 WordPress 中集成”）。

## permalink_epmask

这是用于此类型文章的重写端点掩码。默认情况下，此项设置为 EP_PERMALINK。

## Registering the Music Album Post Type

现在是创建你的第一个文章类型的时候了，这是本章的章节。

第一步是创建一个名为 boj-music-collection-post-types.php 的新插件文件，用于容纳你的新插件“音乐集合文章类型”。使用以下代码，你可以注册一个名为 music_album 的文章类型。

![](img/faa0d738571cb7845db4182d73d9a51c_325_0.png)

```php
<?php
/**
Plugin Name: Music Collection Post Types
Plugin URI: http://example.com
Description: Creates the music_album post type.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Set up the post types. */
add_action( 'init', 'boj_music_collection_register_post_types' );

/* Registers post types. */
function boj_music_collection_register_post_types() {
/* Set up the arguments for the 'music_album' post type. */
$album_args = array(
'public' => true,
'query_var' => 'music_album',
'rewrite' => array(
'slug' => 'music/albums',
'with_front' => false,
),
'supports' => array(
'title',
'thumbnail'
),
'labels' => array(
'name' => 'Albums',
'singular_name' => 'Album',
'add_new' => 'Add New Album',
'add_new_item' => 'Add New Album',
'edit_item' => 'Edit Album',
'new_item' => 'New Album',
'view_item' => 'View Album',
'search_items' => 'Search Albums',
'not_found' => 'No Albums Found',
'not_found_in_trash' => 'No Albums Found In Trash'
        }),
    });

    /* Register the music album post type. */
    register_post_type( 'music_album', $album_args );
    ?>
```

代码片段 boj-music-collection-post-types.php

这将在 WordPress 管理后台中创建一个名为“Albums”的新顶级菜单项，如图 11-1 所示。新菜单项还包含两个子菜单项：“Albums”和“Add New Album”。前者链接到一个页面，该页面按发布顺序列出专辑（创建后）。后者添加一个新页面用于发布新专辑。

![](img/faa0d738571cb7845db4182d73d9a51c_326_0.png)

图 11-1

> 你的插件用于创建文章类型的函数必须添加到 init 动作钩子中。否则，你的文章类型将无法正确注册。

## Setting Post Type Labels

在 WordPress 管理后台中，会为文章类型显示几个文本字符串。每段文本通常代表一个链接、按钮或关于文章的附加信息。默认情况下，层级文章类型在这些字符串中包含术语“page”，而非层级文章类型包含术语“post”。

这些字符串是你的插件可根据其创建的文章类型进行更改的占位符。例如，当你打算显示“查看专辑”时，你不希望显示“查看文章”。通过设置这些字符串，你可以为插件用户创造更好的体验。

当你设置最初的音乐专辑文章类型时，你为 $args 参数设置了带有多个值的 labels 数组，如上一节代码片段中所示：

```php
<?php
'labels' => array(
    'name' => 'Albums',
    'singular_name' => 'Album',
    'add_new' => 'Add New Album',
    'add_new_item' => 'Add New Album',
    'edit_item' => 'Edit Item',
    'new_item' => 'New Album',
    'view_item' => 'View Album',
    'search_items' => 'Search Albums',
    'not_found' => 'No Albums Found',
    'not_found_in_trash' => 'No Albums Found In Trash'
),
?>
```

这些标签中的每一个都会以某种方式在管理后台中显示，以提供更好的用户体验：

- name — 文章类型的复数名称，有时在 WordPress 管理后台以及其他插件和主题中使用。
- singular_name — 文章类型名称的单数形式。它也有时在 WordPress 管理后台以及其他插件和主题中使用。
- add_new — 用于“添加新”子菜单项的标签。文本默认为 Add New。
- add_new_item — 用作主文章列表页面上添加新文章的按钮文本。默认情况下，文本为 Add New Post/Page。
- edit_item — 用作编辑单个文章的文本。默认为 Edit Post/Page。
- new_item — 创建新文章的文本。默认情况下，设置为 New Post/Page。
- view_item — 查看单个文章的文本。默认为 View Post/Page。
- search_items — 用于搜索此类型文章的显示文本。默认为 Search Posts/Pages。
- not_found — 搜索时未找到文章时显示的文本。默认情况下，显示 No Posts/Pages Found。
- not_found_in_trash — 垃圾箱中没有文章时显示的文本。默认为 No Posts/Pages Found in Trash。
- parent_item_colon — 显示文章父级时显示的文本。此文本仅用于层级文章类型，默认显示 Parent Page:。

## Using Custom Capabilities

在某些 WordPress 安装中，有多个用户，每个用户都有自己在网站上要执行的任务。开发自定义文章类型时需要牢记这一点，因为网站管理员通常会为网站特定部分的内容编辑和发布分配不同的用户角色。第 8 章“用户”介绍了如何操作角色和功能。但是，在注册自定义文章类型时，你可能希望为内容处理设置自定义功能。

register_post_type() 函数的 $args 数组中的 capability_type 和 capabilities 参数使你能够控制此功能。capability_type 对功能提供全局控制。capabilities 参数是一个数组，可让你对单个功能进行特定控制。

假设你想为这些类型的文章创建自定义功能权限。第一个选项是简单地定义 capability_type 参数，它可以自动设置 capabilities 数组中的每个选项。

```php
<?php
 'capability_type' => 'album',
 ?>
```

这可以为编辑、读取、删除和发布此类型的文章创建几个默认功能：

- edit_album
- edit_albums
- edit_others_albums
- publish_albums
- read_album
- read_private_albums
- delete_album

如果你想完全控制每个功能的命名方式，则应使用 capabilities 参数而不是 capability_type 参数，如以下代码所示。

```php
<?php
 'capabilities' => array(
 'edit_post' => 'edit_album',
 'edit_posts' => 'edit_albums',
 'edit_others_posts' => 'edit_others_albums',
 'publish_posts' => 'publish_albums',
 'read_post' => 'read_album',
 'read_private_posts' => 'read_private_albums',
 'delete_post' => 'delete_album',
 ),
 ?>





每个功能权限授予此类型文章内容发布流程中特定任务的权限：

- edit_post — 用于确定用户是否可以编辑特定文章的元功能权限。
- edit_publish — 授予创建和编辑文章权限但不允许发布的功能权限。
- edit_others_posts — 允许编辑其他用户创建的文章。
- publish_posts — 授予用户发布此类型任何文章的发布权限。
- read_post — 用于确定用户是否可以阅读特定文章的元功能权限。
- read_private_posts — 允许用户阅读私密发布的文章。
- delete_post — 用于确定用户是否可以删除特定文章的元功能权限。

不过，使用自定义文章类型时，你不必拘泥于特定公式。你的插件可以混合使用这些权限。它可以为多个功能选项设置相同的功能权限。或者，它可以为每个选项设置相同的功能权限。例如，如果你知道只有特定用户才有权管理所有音乐专辑文章，则可以将这些功能权限中的每一个都设置为 manage_music_collection。

你还可以设置的另一个功能权限是 do_not_allow，如果你不想允许访问特定任务。通常你不会使用它，但某些情况可能需要，例如将 edit_others_posts 设置为 do_not_allow，这样就没有用户可以编辑其他用户创建的文章。

## 附加现有分类法

如果你的文章类型可以使用现有分类法，你可以轻松在 register_post_type() 的 $args 数组中的 taxonomies 参数里设置这一点。例如，WordPress 有两个通用分类法，非常适合其他文章类型：category 和 post_tag。不过，你并不局限于 WordPress 创建的分类法。你的文章类型也可以使用其他插件和主题创建的分类法。

假设你想为你的音乐专辑文章类型添加文章标签。你可以按以下代码所示进行设置：

```php
<?php
'taxonomies' => array( 'post_tag' ),
?>
```

将此内容添加到 register_post_type() 的 $args 数组后，后台的“专辑”菜单项下方将添加一个新的“文章标签”子菜单项，如图 11-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_330_0.png)

图 11-2

## 使用自定义文章类型

现在你已经学习了如何创建自定义文章类型，接下来需要使用它们。它们的使用方式高度取决于你的自定义文章类型应提供什么功能，但获取此类型文章创建的内容几乎总是依赖 WordPress 的文章相关函数。

要查找获取文章信息的函数，可以查看 WordPress 安装目录中的以下两个文件之一：

- wp-includes/post.php — 文章函数和文章实用函数
- wp-includes/post-template.php — 用于显示文章内容的模板函数

每个函数在 WordPress 中都执行特定任务。通过学习和使用这些文件中的函数，你可以开始理解文章函数的工作原理。

通常，在网站前端显示文章是 WordPress 主题的工作。不过，并非所有自定义文章类型都需要以相同方式显示。这取决于自定义文章类型用于什么功能。要使用自定义文章类型，你需要学习一些通常被视为主题范畴的函数。

### 创建自定义文章类型循环

当你想要获取单篇或多篇文章的内容时，可以通过初始化一个新的 WP_Query 对象并遍历检索到的每篇文章，从数据库中查询这些文章。在此循环中，你将使用文章模板函数来输出单个文章对象的特定部分。

假设你想为你的音乐收藏插件创建一个按字母顺序排列的所有专辑标题列表，并附有指向各个专辑的链接。你正在创建所谓的“循环”（The Loop），在其中使用 PHP while 循环来遍历每篇文章。

以下代码展示了如何使用短代码显示 The Loop，用户可以将该短代码放置在支持短代码的区域中，例如页面编辑器（参见第 10 章，“短代码 API”）。用户只需在此区域放置 [music_albums]。你可以将以下代码添加到本章前面的“音乐收藏文章类型”插件中，以提供此功能。

```php
<?php
add_action( 'init', 'boj_music_album_register_shortcodes' );

function boj_music_album_register_shortcodes() {
    /* Register the [music_albums] shortcode. */
    add_shortcode( 'music_albums', 'boj_music_albums_shortcode' );
}

function boj_music_albums_shortcode() {
    /* Query albums from the database. */
    $loop = new WP_Query(
        array(
            'post_type' => 'music_album',
            'orderby' => 'title',
            'order' => 'ASC',
            'posts_per_page' => -1,
        )
    );

    /* Check if any albums were returned. */
    if ( $loop->have_posts() ) {
        /* Open an unordered list. */
        $output = '<ul class="music-collection">';

        /* Loop through the albums (The Loop). */
        while ( $loop->have_posts() ) {
            $loop->the_post();

            /* Display the album title. */
            $output .= '<li><a href="' . get_permalink() . '" >' .
                '</a></li>';
        }

        /* Close the unordered list. */
        $output .= '</ul>';
    } else {
        $output = '<p>No albums have been published.';
    }
    /* Return the music albums list. */
    return $output;
}
?>
```

代码片段 boj-post-type-loop.php

如果已发布任何新专辑，此自定义循环可以输出类似图 11-3 所示列表的项目列表。

前面代码中最重要的部分是传递给 WP_Query 的数组中的 post_type 参数。它必须设置为你的文章类型名称。在此示例中，你为此值使用了 music_album，因为它是你的文章类型名称。

你能以何种方式显示自定义文章类型的文章，唯一限制就是你的 PHP 开发技能。你可以使用 The Loop 按任意方式显示文章。你可以在小工具中显示它们（参见第 4 章），或像前面代码中那样创建一个短代码（参见第 10 章，“短代码 API”）。这完全取决于你希望插件做什么。

- 与 WordPress 一起放肆
- 爱上插件
- 热爱 WordPress
- 摇滚 WordPress
- WordPress 蓝调
- WordPress 乡村佬

图 11-3

## 检索自定义文章类型内容

WordPress 有几个用于检索文章内容的函数。本节重点介绍用于检索文章数据的最常用函数；不过，还有其他函数可用于获取关于文章的其他数据。你应始终在 The Loop 中使用这些函数，即你在上一节中创建的循环。通常，WordPress 主题使用这些函数在网站前端显示内容；不过，你的插件可能需要它们来显示文章。

### the_title

此函数显示文章的标题。只有当文章有标题时，它才会显示内容。例如，如果你的插件在 register_post_type() 的 supports 参数中未设置 title，则你不会使用此函数来显示标题。它接受三个参数。

```php
<?php
the_title( $before, $after, $echo );
?>
```

- $before — 在文章标题前显示的内容。默认值为空字符串。
- $after — 在文章标题后显示的内容。默认值为空字符串。
- $echo — 是将标题打印到屏幕上，还是将其返回以在 PHP 代码中使用。默认值为 true。

### the_content

此函数允许你显示用户在文章编辑器中撰写的内容。要显示任何内容，必须撰写文章内容。此外，需要将 editor 值添加到 register_post_type() 的 $args 的 supports 数组中，用户才能添加内容。如果未设置此项，你可能不需要此函数。

```php
<?php
the_content( $more_link_text, $stripteaser );
?>
```

- $more_link_text — 如果用户在文章编辑器中设置了 <!--more--> 快速标签，则显示“继续阅读”链接的文本。
- $stripteaser — 是否显示在使用 <!--more--> 快速标签之前撰写的内容。默认值为 false。

### the_excerpt

此函数显示文章内容的摘要。如果你的文章类型在 register_post_type() 的 $args 参数的 supports 参数中设置了 excerpt，则可以创建一个摘要框，供用户编写自定义摘要。如果未设置此项或用户未编写自定义摘要，则将从文章内容自动生成一个摘要。

```php
<?php
the_excerpt();
?>
```

### the_permalink

此函数显示指定文章的永久链接（URL）。它链接到文章的单独视图。你会将其用作 HTML 超链接中的 href 属性。

```php
<?php
the_permalink();
?>
```

## 检查文章类型是否存在

在某些场景中，你可能需要在运行特定代码之前检查文章类型是否存在。例如，你可能想在注册自己的 music_album 文章类型之前检查 music_album 文章类型是否存在。或者，你可能希望你的插件与其他插件的文章类型进行集成。

### post_type_exists

post_type_exists() 函数检查文章类型是否已在 WordPress 中注册。它接受单个参数 $post_type，该参数应为表示文章类型名称的字符串。如果文章类型存在，则返回 true；如果不存在，则返回 false。





<?php
post_type_exists( $post_type );
?>

假设你想根据 music_album 文章类型是否已注册来显示一条消息。使用以下代码，你可以完成此任务。

<?php
/* If music_album post type is registered. */
if ( post_type_exists( 'music_album' ) ) {
    echo 'The music_album post type has been registered.';
}

/* If the music_album post type is not registered. */
else {
    echo 'The music_album post type has not been registered.';
}
?>

## 文章元数据

在 WordPress 中，文章可以附加其他信息。此信息称为文章元数据，并保存在数据库的 $wpdb->postmeta 表中。

在 WordPress 术语中，文章元数据通常被称为自定义字段。这更多是一种用于改善用户体验的术语，以免用户被诸如元数据之类的开发者术语吓到。默认情况下，WordPress 在文章/页面编辑器屏幕上添加一个元框用于添加自定义字段，如图 11-4 所示。

要让自定义文章类型在文章编辑屏幕上使用此功能，在使用 register_post_type() 时，必须为 supports 参数设置 custom-fields 值，如“注册文章类型”部分所述。

![](img/faa0d738571cb7845db4182d73d9a51c_334_0.png)

图 11-4

文章元数据的真正威力不在于让用户在文章编辑器的自定义字段部分手动创建和输入键和值。插件可以创建、更新和删除这些值，而用户完全不知道自己在操作元数据。

为了向最终用户隐藏这些知识，你会为文章屏幕创建自定义元框。（有关创建自定义元框的更多信息，请参阅第 4 章。）本章重点介绍你将用来操作元数据的函数。

在本篇关于文章元数据的章节中，你将创建、检索、更新和删除音乐专辑（你在文章类型部分创建的自定义文章类型）中用户的喜爱歌曲。

## 添加文章元数据

WordPress 提供了一个用于添加新文章元数据的简单函数。使用它来更新用户的喜爱歌曲。添加新元数据时，它会出现在自定义字段下拉框中，如图 11-4 所示。

### add_post_meta

你使用 add_post_meta() 函数向特定文章添加新文章元数据，该函数接受四个参数。

<?php
add_post_meta( $post_id, $meta_key, $meta_value, $unique );
?>

- $post_id — 要向其添加元数据的文章 ID。
- $meta_key — 要向其添加元值的元数据键（名称）。
- $meta_value — 归属于元键的值。可以向单个键添加多个元值。
- $unique — 提供的元值是否应为唯一元值。如果为 true，则只会有一个元值。如果为 false，则可以添加多个元值。默认情况下，此参数设置为 false。

现在你知道 add_post_meta() 的参数工作原理了，你可以向特定文章插入一些元数据。假设你有一个 ID 为 100 的文章（专辑），该专辑中用户的喜爱歌曲是“如果代码会说话”。你将使用以下代码来更新此值。

<?php
add_post_meta( 100, 'favorite_song', 'If Code Could Talk', true );
?>

将 $unique 参数设置为 true 允许单个值。如果你想允许 favorite_song 元键有多个值，可以将其设置为 false。假设你想添加另一首名为“WordPress 让我快乐”的歌曲。你可以使用两个 add_post_meta() 实例来设置这两个值。

<?php
add_post_meta( 100, 'favorite_song', 'If Code Could Talk', false );
add_post_meta( 100, 'favorite_song', 'WordPress Makes Me Happy', false );
?>

> 要隐藏元键，使其不出现在文章编辑屏幕的自定义字段下拉框中，请在元键前加下划线前缀，例如 _favorite_song。这样可以确保用户永远看不到它，并且在创建自定义元框时是常见做法。

## 检索文章元数据

WordPress 使获取文章元数据以供显示或在其他 PHP 函数中使用变得容易。使用此功能的一个好位置是在循环中，你在“使用自定义文章类型”部分学习了如何使用它。

### get_post_meta

get_post_meta() 函数检索特定文章的元数据，并接受三个参数。

<?php
get_post_meta( $post_id, $meta_key, $single );
?>

- $post_id — 要获取其元数据的文章 ID。
- $meta_key — 要检索其元值的元键名称。
- $single — 是返回单个元值（true）还是返回值数组（false）。默认情况下，此参数设置为 false。

假设你想获取 favorite_song 元键的单个元值。你可以使用以下代码来显示消息“来自此专辑的喜爱歌曲：如果代码会说话。”

<?php
/* Get a single meta value by the favorite_song meta key. */
$favorite_song = get_post_meta( 100, 'favorite_song', true );

/* Display the meta value. */
echo 'Favorite song from this album: ' . $favorite_song;
?>

你也可以显示 favorite_song 元键的每个元值。假设你想创建所有喜爱歌曲的列表。

<?php
/* Get all meta values for the favorite_song meta key. */
$favorite_songs = get_post_meta( 100, 'favorite_song', false );

/* Open an unordered list. */
echo '<ul class="favorite-songs">';

/* Loop through each meta value. */
foreach ( $favorite_songs as $song ) {
    /* Display the individual meta value. */
echo '<li>' . $song . '</li>';
}

/* Close the unordered list. */
echo '</ul>';
?>

## 更新文章元数据

WordPress 还提供了更新文章元数据的功能。当你需要更新预先存在的元值或完全覆盖给定元键的所有元值时，可以使用此功能。你也可以使用它来添加元键和值（如果不存在的话）。

### update_post_meta

update_post_meta() 函数用于更新特定文章的先前元数据，或在未设置元数据时添加新元数据。此函数接受四个参数。

<?php
update_post_meta( $post_id, $meta_key, $meta_value, $prev_value );
?>

- $post_id — 要更新其元值的文章 ID。
- $meta_key — 要更新其元值的元键。
- $meta_value — 要添加到元键的新元值。
- $prev_value — 要覆盖的先前元值。如果未设置此参数，则所有元值都将被 $meta_value 参数的值覆盖。

如果你想更新现有元值，请使用 update_post_meta() 函数。例如，如果你想将 favorite_song 值“如果代码会说话”更改为新值“WP 蓝调”，可以使用以下代码来完成此操作。

<?php
update_post_meta( 100, 'favorite_song', 'WP Blues', 'If Code Could Talk' );
?>

或者，你可以通过不添加 $prev_value 参数来覆盖 favorite_song 元键的所有元值。在下一个示例中，你将所有先前值覆盖为 WP Blues。

<?php
update_post_meta( 100, 'favorite_song', 'WP Blues' );
?>

## 删除文章元数据

会出现需要完全删除文章元数据或从给定元键中删除单个元值的场景。WordPress 为开发人员简化了此过程。

### delete_post_meta

`delete_post_meta()` 函数允许你删除特定文章的元数据，并接受三个参数。

<?php
delete_post_meta( $post_id, $meta_key, $meta_value );
?>

- $post_id — 要删除其元数据的文章 ID。
- $meta_key — 要删除的元键或要删除其元值的元键。
- $meta_value — 要为给定元键删除的元值。如果未设置此参数，则将删除元键的所有元值。

如果你想删除 favorite_song 元键的单个值，则需要确保设置了 $meta_value 参数。在这种情况下，你通过将其设置为 $meta_value 参数来删除“如果代码会说话”元值。

<?php
delete_post_meta( 100, 'favorite_song', 'If Code Could Talk' );
?>

`delete_post_meta()` 的前述用法删除单个元值。如果你想删除此帖子中 favorite_song 元键的所有元值，请将 $meta_value 参数留空。

<?php
delete_post_meta( 100, 'favorite_song' );
?>





## 创建自定义分类法

分类法是 WordPress 中对对象（如文章、链接和用户）进行分组或分类的一种方式。本章的目的在于，专注于为文章创建分类法。

WordPress 默认附带以下几种分类法：

- 分类 — 用于对博客文章进行分类的层级分类法
- 文章标签 — 用于为博客文章打标签的非层级分类法
- 链接分类 — 用于对链接进行分类的非层级分类法
- 导航菜单 — 表示导航菜单并对导航菜单项进行分组的非层级分类法

自定义分类法最大的威力在于为自定义文章类型创建它们。创建自定义文章类型几乎使得为该类型的单独文章包含额外的组织方法成为必要。

### 了解分类法

要了解分类法的工作原理，必须明白单个分类法是一组术语。分类法中的每个术语都定义了文章如何归入该分类法。

文章类型部分介绍了如何创建新的文章类型：音乐专辑。用户将使用此文章类型来组织他们的音乐专辑集合。每篇文章将是一张专辑。用户可能希望通过在给定分类法中对相似专辑进行分组，以进一步组织他们的音乐收藏。以下是音乐专辑的一些可能分类法：

- 艺术家（WP Hot Boys, Code Rockstars）
- 流派（Rock, Blues, R&B）
- 格式（CD, vinyl, cassette）
- 工作室（WP Productions, Code Is Music）

这些分类法中的每一种都将使用户能够用进一步定义内容的信息来标记他们的音乐专辑。本质上，分类法为内容提供了更清晰的组织和定义。

本节专注于为你在文章类型部分创建的“音乐专辑”文章类型创建艺术家和流派分类法。

> 本章仅专注于为文章类型创建分类法，因为在大多数情况下，它们将用于此场景。但是，你可以将分类法添加到 WordPress 中的任何对象类型，例如链接和用户。

### 注册自定义分类法

注册分类法只需要使用 WordPress 提供的一个函数：register_taxonomy()。此函数使你能够注册新分类法，并使用自定义参数进行设置，以定义分类法在 WordPress 中应如何处理。

#### register_taxonomy

在你的插件文件中，你使用 register_taxonomy() 函数来创建新分类法。它接受三个参数。

```php
register_taxonomy( $taxonomy, $object_type, $args );
```

- $taxonomy — 你的插件的分类法名称。应仅包含字母数字字符和下划线。
- $object_type — 要添加分类法的单个对象或对象数组。
- $args — 定义 WordPress 应如何处理你的分类法的参数数组。

$args 参数使你能够自定义分类法。以下每个参数的描述可以帮助你了解如何根据需求设置分类法。

#### public

public 参数决定分类法是否应从站点前端公开查询。默认情况下，此参数设置为 true。

#### show_ui

此参数决定是否应在管理后台中添加 WordPress 生成的用户界面来管理分类法。默认情况下，此参数设置为 public 参数的值。

#### hierarchical

hierarchical 参数决定分类法的术语应采用层级还是非层级（扁平）格式。如果此参数设置为 true，术语可以在分类法中具有父级术语。默认情况下，该参数设置为 false。

#### query_var

此参数是此分类法术语的查询变量名称。例如，当从数据库查询此分类法特定术语的文章时，你会使用它。你可以将其设置为自定义字符串、true 或 false。将其设置为 true 以使用分类法名称作为参数，或将其设置为 false 以阻止查询。默认情况下，此参数设置为分类法名称。

#### rewrite

rewrite 参数为分类法的术语存档页面创建永久链接（URL）。它接受三个值之一：true、false 或数组。如果设置为 true，它将从分类法名称和单个术语别名创建永久链接。如果设置为 false，则不会创建永久链接结构。

如果你的插件使用数组，可以设置一些参数：

- with_front — 是否在永久链接前加上永久链接前缀基础。默认情况下，此项设置为 true。
- slug — 在永久链接中用于术语别名前的唯一字符串。默认情况下，此项设置为分类法名称。
- hierarchical — 带有父级的术语是否应在其永久链接结构中显示父级术语。分类法必须是层级的才能使此功能生效。默认情况下，此项设置为 false。

#### update_count_callback

你可以为此参数设置一个自定义函数，在更新术语计数时调用该函数，这通常发生在保存文章时。

#### show_tagcloud

此参数决定分类法是否可以在 WordPress 标签云小工具中使用。如果设置为 true，则可以使用小工具显示分类法的术语。如果设置为 false，则无法显示术语。该参数默认采用 `show_ui` 参数的值。

#### show_in_nav_menus

`show_in_nav_menus` 参数决定分类法的术语是否可以添加到管理后台中用户创建的导航菜单。默认情况下，此参数设置为 `public` 参数的值。

#### labels

创建分类法时，你需要提供尽可能好的用户体验。`labels` 参数使你能够设置通常在管理后台中用于提供有关分类法或其术语信息的文本字符串。如果你不设置这些标签，WordPress 会自动为非层级分类法创建术语 Tags 的标签，为层级分类法创建术语 Categories 的标签。

`labels` 参数是一个文本字符串数组。以下是数组中每个键的描述。

- name — 分类法的复数名称。
- singular_name — 分类法的单数名称。
- search_items — 在分类法中搜索术语时显示的文本。
- popular_items — 显示分类法热门术语标签云时显示的文本。此文本不用于层级分类法。
- all_items — 用于查看分类法所有术语的链接时显示的文本。
- parent_item — 用于显示父级术语的文本。此文本不用于非层级分类法。
- parent_item_colon — 显示父级术语时显示的文本，文本末尾带有冒号。此标签不用于非层级分类法。
- edit_item — 编辑术语时显示的文本。
- update_item — 用于更新术语时显示的文本。
- add_new_item — 用于创建新术语时显示的文本。
- new_item_name — 用于创建新术语名称时显示的文本。
- separate_items_with_commas — 告诉用户用逗号分隔各个术语的句子。此标签不用于层级分类法。
- add_or_remove_items — 当浏览器中的 JavaScript 禁用时，告诉用户添加或删除术语的句子。此文本不用于层级分类法。
- choose_from_the_most_used — 使用户能够从分类法最常用的术语中选择的句子。此标签不用于层级分类法。

#### capabilities

开发自定义分类法时，你需要牢记用户应有权管理、编辑、删除和分配分类法的术语。capabilities 参数是一组你设置的功能，用于控制此权限。第 8 章详细介绍了功能。

- manage_terms — 授予用户管理分类法术语的能力。这使他们能够使用分类到标签转换器，并在管理后台的分类法页面中查看分类法的术语。默认为 manage_categories。
- edit_terms — 赋予用户编辑分类法术语的能力。默认为 manage_categories。
- delete_terms — 从分类法中删除术语的权限。默认为 manage_categories。
- assign_terms — 授予将分类法中的术语分配给文章的能力。默认为 edit_posts。

### 注册流派和艺术家分类法

现在你已经详细回顾了 register_taxonomy() 的参数和参数，是时候运用这些知识来创建新分类法了。

在下一个示例中，你将为本章第一部分创建的“音乐专辑”文章类型创建两个新分类法：album_artist 和 album_genre。艺术家分类法是非层级的，流派分类法是层级的。

![](img/faa0d738571cb7845db4182d73d9a51c_342_0.png)

```php
<?php
/* Set up the taxonomies. */
add_action( 'init', 'boj_music_collection_register_taxonomies' );

/* Registers taxonomies. */
function boj_music_collection_register_taxonomies() {
    /* Set up the artist taxonomy arguments. */
    $artist_args = array(
```





```php
'hierarchical' => false,
'query_var' => 'album_artist',
'show_tagcloud' => true,
'rewrite' => array(
'slug' => 'music/artists',
'with_front' => false
),
'labels' => array(
'name' => 'Artists',
'singular_name' => 'Artist',
'edit_item' => 'Edit Artist',
'update_item' => 'Update Artist',
'add_new_item' => 'Add New Artist',
'new_item_name' => 'New Artist Name',
'parent_item' => 'All Artists Name',
'search_items' => 'Search Artists',
'popular_items' => 'Popular Artists',
'separate_items_with_commas' => 'Separate artists with commas',
'add_or_remove_items' => 'Add or remove artists',
'choose_from_most_used' => 'Choose from the most popular artists',
),
);
```

```php
/* Set up the genre taxonomy arguments. */
$genre_args = array(
'hierarchical' => true,
'query_var' => 'album_genre',
'show_tagcloud' => true,
'rewrite' => array(
'slug' => 'music/genres',
'with_front' => false
),
'labels' => array(
'name' => 'Genres',
'singular_name' => 'Genre',
'edit_item' => 'Edit Genre',
'update_item' => 'Update Genre',
'add_new_item' => 'Add New Genre',
'new_item_name' => 'New Genre Name',
'all_items' => 'All Genres',
'search_items' => 'Search Genres',
'parent_item' => 'Parent Genre',
'parent_item_colon' => 'Parent Genre:',
),
);
```

```php
/* Register the album artist taxonomy. */
register_taxonomy( 'album_artist', array( 'music_album' ), $artist_args );
```

```php
/* Register the album genre taxonomy. */
register_taxonomy( 'album_genre', array( 'music_album' ), $genre_args );
}
?>
```

添加上述代码后，在管理后台的“专辑”菜单项下将出现两个新的子菜单项，分别标记为“艺术家”和“流派”。您还将拥有两个新的元框，用于为单个专辑分配艺术家和流派，如图 11-5 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_344_0.png)

图 11-5

> 注册新分类法的函数必须添加到 init 动作钩子中，才能正确注册分类法。

## 将分类法分配给帖子类型

有时，当您的插件未创建分类法或帖子类型时，您可能需要将分类法分配给帖子类型。如果您的插件创建了分类法，则可以使用 `register_taxonomy()` 函数来完成此操作；如果您的插件需要添加一个预先存在的分类法，则可以在 `register_post_type()` 函数中设置此项，如前面所示。但是，在需要将分类法分配给帖子类型时，您并不总能使用这些函数。

### register_taxonomy_for_object_type

此函数允许您将分类法设置为任何对象类型，通常是特定的帖子类型。它接受两个参数，如果成功则返回 true，否则返回 false。

```php
<?php
register_taxonomy_for_object_type( $taxonomy, $object_type );
?>
```

- $taxonomy — 您的插件将添加到帖子类型的分类法名称。
- $object_type — 要添加分类法的对象类型名称。大多数情况下，这将是一个帖子类型。此值可以是单个对象类型或对象类型数组。

将特定分类法设置到帖子类型的一个示例是，为“页面”帖子类型分配“文章标签”分类法，该分类法通常用于“文章”帖子类型。使用以下代码，您可以将此分类法添加到其中。

```php
<?php
/* Adds the post_tag taxonomy to the page post type. */
register_taxonomy_for_object_type( 'post_tag', 'page' );
?>
```

## 使用自定义分类法

### 检索分类法

在某些情况下，您可能需要获取分类法对象以检索有关已注册分类法的信息。分类法对象是使用 register_taxonomy() 中为 $args 数组提供的参数创建的 PHP 对象。

### get_taxonomy

get_taxonomy() 函数接受单个参数 $taxonomy，应为分类法的名称。它返回分类法对象。

假设您需要显示已注册的 album_genre 分类法的 singular_name 标签。您可以使用以下代码来获取分类法对象并显示此标签。

```php
<?php
/* Get the genre taxonomy object. */
$genre = get_taxonomy( 'album_genre' );

/* Display the singular name of the genre taxonomy. */
echo $genre->labels->singular_name;
?>
```

### 与帖子一起使用分类法

在与帖子一起使用分类法时，您通常会在帖子的部分或全部内容旁边列出给定帖子的分类法术语。这将使用户注意到该帖子有一个分类法，并允许他们通过给定的分类法术语查找相关帖子。

### the_terms

`the_terms()` 函数返回特定帖子的给定分类法的格式化术语列表。它接受五个参数。

```php
<?php
the_terms( $id, $taxonomy, $before, $sep, $after );
?>
```

- $id — 要列出其分类法术语的帖子 ID。
- $taxonomy — 要列出术语的分类法名称。
- $before — 在术语列表之前显示的内容。
- $sep — 用于分隔列表中各个术语的任何文本或 HTML 字符串。默认值为逗号。
- $after — 在术语列表之后显示的内容。

`the_terms()` 函数是 `get_the_term_list()` 的包装函数。前者函数显示分类法的术语列表，后者函数返回它们以供在 PHP 中使用。

现在回顾您在自定义帖子类型部分中创建的自定义短代码，其中您列出了音乐专辑帖子类型的帖子。这次，使用 `get_the_term_list()` 函数将每张专辑的艺术家和流派添加到列表中。

您可以将以下两行代码添加到短代码函数中，以显示专辑的艺术家和流派：

```php
$output .= get_the_term_list( get_the_ID(), 'album_artist', 'Artist: ', ', ', '' );
$output .= get_the_term_list( get_the_ID(), 'album_genre', 'Genre: ', ', ', '' );
```

以下是显示 album_artist 和 album_genre 分类法术语的代码现在应有的样子：

```php
<?php
add_action( 'init', 'boj_music_album_register_shortcodes' );
function boj_music_album_register_shortcodes() {
/* Register the [music_albums] shortcode. */
```

![](img/faa0d738571cb7845db4182d73d9a51c_346_0.png)

```php
add_shortcode( 'music_albums', 'boj_music_albums_shortcode' );

}

function boj_music_albums_shortcode() {
    /* Query albums from the database. */
    $loop = new WP_Query( array(
        'post_type' => 'music_album',
        'orderby' => 'title',
        'order' => 'ASC',
        'posts_per_page' => -1,
    ) );

    /* Check if any albums were returned. */
    if ( $loop->have_posts() ) {
        /* Open an unordered list. */
        $output = '<ul class="music-collection">';

        /* Loop through the albums (The Loop). */
        while ( $loop->have_posts() ) {
            $loop->the_post();

            /* Display the album title. */
            $output .= '<li><h4>' . get_permalink() . '">' .
            '<a>' . '<li>';
            false;

            /* Insert a line break. */
            $output .= '<br />';

            /* Show the album artist. */
            $output .= get_the_term_list( get_the_ID(), 'album_artist',
            'Artist: ', ', ', '' );

            /* Show the album genre. */
            $output .= get_the_term_list( get_the_ID(), 'album_genre',
            'Genre: ', ', ', '' );
        }

        /* Close the unordered list. */
        $output .= '</ul>';

        /* If no albums were found. */
        else {
            $output = '<p>No albums have been published.</p>';
        }

        /* Return the music albums list. */
        return $output;
    }
}
?>
```

代码片段 boj-post-type-taxonomy-loop.php

此代码可为您提供类似于图 11-6 中所示列表的项目列表。

### 分类法条件标签

WordPress 提供了一些用于分类法的条件标签。条件标签会检查特定条件，如果条件满足则返回 true，如果条件不满足则返回 false。

### taxonomy_exists

taxonomy_exists() 函数检查分类法是否已在 WordPress 中注册。它接受单个参数 $taxonomy，应为您要检查的分类法名称。

```php
<?php
taxonomy_exists( $taxonomy );
?>
```

假设您想检查之前创建的艺术家分类法是否存在。使用以下代码，您可以根据 taxonomy_exists() 函数的返回值显示自定义消息。

```php
<?php
/* If the album artist taxonomy exists. */
if ( taxonomy_exists( 'album_artist' ) ) {
	echo 'The "artist" taxonomy is registered.';
}
/* If the album artist taxonomy doesn't exist. */
else {
	echo 'The "artist" taxonomy is not registered.';
}
?>
```

### is_taxonomy_hierarchical

is_taxonomy_hierarchical() 函数确定给定的分类法是否为层级分类法。它接受单个参数 $taxonomy，应为分类法的名称。

![](img/faa0d738571cb7845db4182d73d9a51c_348_0.png)





```php
<?php
is_taxonomy_hierarchical( $taxonomy );
?>
```

你创建的专辑流派分类法是层级结构，但专辑艺术家分类法不是层级结构。现在创建一个分类法名称数组，遍历每个名称，创建一系列消息来确定每个是否为层级结构。

```php
<?php
/* Create an array of custom taxonomies. */
$taxonomies = array(
    'album_artist',
    'album_genre',
);
/* Open an unordered list. */
echo '<ul>';
/* Loop through the array of taxonomies. */
foreach ( $taxonomies as $tax ) {
    /* If the taxonomy is hierarchical. */
    if ( is_taxonomy_hierarchical( $tax ) ) {
        echo '<li>The ' . $tax . ' taxonomy is hierarchical.</li>';
    }
    /* Else if the taxonomy is non-hierarchical. */
    else {
        echo '<li>The ' . $tax . ' taxonomy is non-hierarchical.</li>';
    }
}
/* Close the unordered list. */
echo '</ul>';
?>
```

## is_tax

`is_tax()` 函数用于判断站点访问者是否正在前端的术语存档页面上。当不使用任何参数时，它只是检查访问者是否在任何分类法存档页面上。不过，你可以选择设置任一参数以进行更具体的检查。

```php
<?php
is_tax( $taxonomy, $term );
?>
```

- $taxonomy — 要检查的分类法名称。默认为空字符串。
- $term — 要检查的分类法中的术语名称。默认为空字符串。

使用下一段代码片段，你可以根据哪些条件为真，显示最多三条不同的消息。首先检查访问者是否在分类法术语存档页面上。然后检查特定的分类法：流派。接着检查存档页面是否属于蓝调流派。

```php
<?php
/* If on a taxonomy term archive page. */
if ( is_tax() ) {
	echo 'You are viewing a term archive.';
}

/* If viewing a term archive for the album genre taxonomy. */
if ( is_tax( 'album_genre' ) ) {
	echo 'You are viewing a term archive for the genre taxonomy.';
}

/* If viewing the blues archive for the album genre taxonomy. */
if ( is_tax( 'album_genre', 'blues' ) ) {
	echo 'You are viewing the blues archive for the genre taxonomy.';
}
?>
```

## 文章类型和分类法插件

现在你已经了解了如何使用文章类型和分类法，可以将这两种技术结合起来，基于这些知识制作一个插件。你的插件名为 Music Collection。它使用户能够创建新的音乐专辑，并按流派和艺术家组织专辑。你在这里所做的，就是将本章中已讲解的代码组合在一起。

你要采取的第一步是在插件目录中创建一个名为 `boj-music-collection.php` 的新文件，并在文件顶部添加插件标头。

![](img/faa0d738571cb7845db4182d73d9a51c_350_0.png)

```php
<?php
/*
Plugin Name: Music Collection
Plugin URI: http://example.com
Description: Keeps track of a music collection by album, artist, and genre.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
```

代码片段 boj-music-collection.php

下一步是创建 `music_album` 文章类型，该类型在“注册文章类型”部分中有概述。

```php
<?php
/* Set up the post types. */
add_action( 'init', 'boj_music_collection_register_post_types' );

/* Registers post types. */
function boj_music_collection_register_post_types() {
    /* Set up the arguments for the 'music_album' post type. */
    $album_args = array(
        'public' => true,
        'query_var' => 'music_album',
        'rewrite' => array(
            'slug' => 'music/albums',
            'with_front' => false,
        ),
        'supports' => array(
            'title',
            'thumbnail'
        ),
        'labels' => array(
            'name' => 'Albums',
            'singular_name' => 'Album',
            'add_new' => 'Add New Album',
            'add_new_item' => 'Add New Album',
            'edit_item' => 'Edit Album',
            'new_item' => 'New Album',
            'view_item' => 'View Album',
            'search_items' => 'Search Albums',
            'not_found' => 'No Albums Found',
            'not_found_in_trash' => 'No Albums Found In Trash'
        ),
    );
}

/* Register the music album post type. */
register_post_type( 'music_album', $album_args );
}
```

此过程的最后一步是为 music_album 文章类型创建分类法：album_artist 和 album_genre。如何注册分类法已在“注册自定义分类法”部分中讲解。

```php
<?php
/* Set up the taxonomies. */
add_action( 'init', 'boj_music_collection_register_taxonomies' );

/* Registers taxonomies. */
function boj_music_collection_register_taxonomies() {
    /* Set up the artist taxonomy arguments. */
    $artist_args = array(
        'hierarchical' => false,
        'query_var' => 'album_artist',
        'show_tagcloud' => true,
        'rewrite' => array(
            'slug' => 'music/artists',
            'with_front' => false
        ),
        'labels' => array(
            'name' => 'Artists',
            'singular_name' => 'Artist',
            'edit_item' => 'Edit Artist',
            'update_item' => 'Update Artist',
            'add_new_item' => 'Add New Artist',
            'new_item_name' => 'New Artist Name',
            'all_items' => 'All Artists',
            'search_items' => 'Search Artists',
            'popular_items' => 'Popular Artists',
            'parent_item_colon' => 'Separate artists with commas',
            'add_or_remove_items' => 'Add or remove artists',
            'choose_from_most_used' => 'Choose from the most popular artists',
        ),
    );

    /* Set up the genre taxonomy arguments. */
    $genre_args = array(
        'hierarchical' => true,
        'query_var' => 'album_genre',
        'show_tagcloud' => true,
        'rewrite' => array(
            'slug' => 'music/genres',
            'with_front' => false
        ),
        'labels' => array(
            'name' => 'Genres',
            'singular_name' => 'Genre',
            'edit_item' => 'Edit Genre',
            'update_item' => 'Update Genre',
            'add_new_item' => 'Add New Genre',
            'new_item_name' => 'New Genre Name',
            'all_items' => 'All Genres',
            'search_items' => 'Search Genres',
            'popular_items' => 'Popular Genres',
            'parent_item' => 'Parent Genre',
            'parent_item_colon' => 'Parent Genre',
        ),
    );

    /* Register the album artist taxonomy. */
    register_taxonomy( 'album_artist', array( 'music_album' ), $artist_args );

    /* Register the album genre taxonomy. */
    register_taxonomy( 'album_genre', array( 'music_album' ), $genre_args );
}
?>
```

至此，你已使用最少的代码创建了一个完整的插件，用于在 WordPress 中创建和组织新的内容类型。剩下的就是学习本书中介绍的其他技术，使你的插件更加强大，例如为你的文章类型和分类法添加小部件（参见第 4 章）和创建短代码（参见第 10 章）。

## 摘要

本章展示了使用自定义文章类型、文章元数据和分类法所能实现的可能性的一小部分。你应该学到的最大一课是，你可以完全使用 WordPress 来创建和管理任何你能想象的内容类型。该平台不仅仅局限于博客文章和页面。

本章介绍的信息为插件开发者揭示了许多可能性。你可以制作供公众使用的插件，让成千上万的人拥有管理内容的新方式。或者，你可以使用这些工具为具有独特内容需求的定制客户网站开发插件。

## WordPress 中的 JavaScript 和 Ajax

### 本章内容

- 了解 jQuery 和 Ajax
- 在 WordPress 中正确加载 JavaScript
- 仅在需要时添加脚本
- 在 WordPress 中使用 Ajax 制作交互式界面
- 在 Ajax 请求中实施安全检查

JavaScript 主要是一种用于编写在客户端（即浏览器）上执行的纯文本脚本的语言。在本章中，“script”一词出现的地方均指 JavaScript 脚本。

本章简要介绍了 jQuery（WordPress 使用的 JavaScript 库）和 Ajax。随后，它将重点放在 WordPress 特定内容上，介绍你需要知道的函数和概念，最终你将使用 JavaScript 和 Ajax 编写插件。

## jQuery——简要介绍

jQuery 是一个流行的 JavaScript 框架：它被 Quantcast 跟踪的前百万个网站中超过 40% 的网站使用（来源：http://trends.builtwith.com/javascript），并且更具体地讲，就本书主题而言，WordPress 也在使用它。jQuery 本身值得一整本书来介绍，因此这里只做简短的引言。





## 使用 jQuery 的优势

使 jQuery 成为如此出色的库，以及它随 WordPress 附带的原因，包括以下几点：

- 它很轻量：经过缩小和 gzip 压缩的库仅 24kb。
- 它使用快速且简洁的语法来加速开发（即“少写多做”库）。
- 它完全支持跨浏览器：你开发的内容在 IE 6+、Firefox 2+、Safari 3+、Chrome 和 Opera 9+ 中表现一致。
- 它符合 CSS3 标准：它支持 CSS 1-3 选择器（用于选择文档元素，例如 div p.asides 或 tr:nth-child(odd) td）。
- 它让操作变得简单：事件、DOM 对象操作与遍历、效果、常用实用工具等等。
- 它让 Ajax 变得更简单，并能轻松读取 JSON 和 XML。
- 它拥有出色的文档，可在 http://docs.jquery.com/ 查阅。

当然，你也可以在 WordPress 中使用 PrototypeJS、Mootools 或 YUI 等其他库，但由于 WordPress 出于内部需求使用 jQuery，因此当你想要了解某个特定行为的内部机制时，你也有大量优秀的代码可以拆解和研究。

## jQuery 速成课

本节的目的不是要在几分钟内教你精通这个强大的 JavaScript 库，而是为你提供一些基础，以便你在阅读后续内容时不会完全迷失，并了解 WordPress 特定的信息。

## jQuery 对象

在传统的 JavaScript 中，你可能曾编写过如下代码：

```
document.getElementById('container').getElementsByTagName('a')
```

来选择那些你的 CSS 只需调用 #container a 即可选中的元素。使用 jQuery，你现在可以简单地编写如下内容：

```
$('#container a')
```

美元符号 $ 是 jQuery 对象的快捷方式。

## 语法与链式调用

jQuery 方法可以链式调用，这将返回 jQuery 对象，如下面的简短实用示例所示。

创建一个极简的 HTML 内容，其中包含来自官方网站的最新 jQuery 脚本：

```
<html>
<head>
<script src="http://code.jquery.com/jquery.js"></script>
<title>Quick jQuery examples</title>
</head>
<body>
<p class="target">click on me!</p>
<p class="target">click on me!</p>
<p class="target">click on me!</p>
</body>
</html>
```

现在，在关闭 </body> 标签之前，插入一段 jQuery 代码片段，为每个段落添加背景和边框，并且在点击时更改背景颜色，同时在 2 秒内将其缩小，然后使其消失：

![](img/faa0d738571cb7845db4182d73d9a51c_356_0.png)

```
<script type="text/javascript">
$('p.target').css( { 'background':'#eef', border: '1px solid red' } ).click(function(){
    $(this).css('background','#aaf')
    .animate({
        { width:'300px', borderWidth:'30px', marginLeft:'100px'},
        2000,
        function(){
            $(this).fadeOut();
        }
    });
});
</script>
```

代码片段 jquery-example.html

如果你拆解这个精简的代码片段，可以看到其主要结构：

```
$('p.target').css( ).click( function(){ } );
```

这会为选定的段落应用一些样式，然后定义当此元素上发生 'click' 事件时的行为。链式调用使方法能够返回对象本身作为结果，减少临时变量的使用并实现紧凑的语法。

同样，在定义点击行为的函数中，你可以看到多个方法应用于 $(this) 对象，该对象引用由初始 $('p.target') 实例化的当前 jQuery 对象。

现在你得到了三个独立动画的段落块，如图 12-1 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_357_0.png)

### WordPress 中的无冲突模式

jQuery 不是唯一使用 $ 符号的 JavaScript 库。例如，PrototypeJS 将 $ 用作更长函数 `document.getElementById()` 的简单快捷方式。

为了与其他库共存，jQuery 具有无冲突模式，在 WordPress 中默认启用，该模式将 $ 归还给其他库。结果是，如果你将现有的 jQuery 代码移植到 WordPress 环境中，你需要使用以下解决方案之一：

- 将每个 $() 改为 jQuery()。
- 使用 jQuery 包装器。

为了说明这一点，请考虑你需要移植到 WordPress 无冲突环境中的初始 jQuery 代码：

```
$('...something').each(function(){
    $(this).addClass('stuff');
});
$.data( document.body, 'foo', 1337 );
```

方案一将产生以下结果：

```
jQuery('...something').each(function(){
    jQuery(this).addClass('stuff');
});
jQuery.data( document.body, 'foo', 1337 );
```

方案二将产生以下结果：

```
// jQuery noConflict wrapper:
(function($) {
// $() will work here
$('...something').each(function(){
    $(this).addClass('stuff');
});
$.data( document.body, 'foo', 1337 );
})(jQuery);
```

两种方案在程序上是等价的，但使用无冲突包装器将使你能够更方便、更轻松地使用现有代码，而无需将每个 $ 替换为更长的 jQuery。

### 在文档就绪时启动代码

JavaScript 中一个常见的要求是确保页面中的元素在你对其执行操作之前先加载。以下是你可能以前使用过的代码片段：

```
window.onload = function() {
    /* do something */
}
```

这种古老的技术有两个弱点：

- 另一个脚本可以轻松用其自身函数覆盖 `window.onload` 定义。
- JavaScript 中的 `onload` 事件会在一切完全加载后才执行，包括图片、横幅广告、外部小部件等等。

使用 jQuery，你可以获得一个更好的解决方案：

```
$(document).ready(function() {
    /* do something */
});
```

现在，一旦 DOM 层次结构完全构建完成，文档“就绪”事件就会触发：这发生在图片加载之前、广告显示之前，因此用户体验更加流畅和快速。

你可以将文档就绪函数与 jQuery `noConflict()` 包装器结合使用，如下所示：

```
jQuery(document).ready(function($) {
    // $() will work as an alias for jQuery() inside of this function
});
```

使用这种技术，你可以使用 `$( )` 语法，并确保你没有引用尚未由浏览器渲染的 DOM 元素。

### AJAX

在 WordPress 界面中撰写新文章时，你可以在不刷新整个页面的情况下添加或删除标签和分类：这就是 Ajax。

Ajax 是一种 Web 开发技术，它使页面能够在后台异步检索数据，并在不重新加载页面的情况下更新页面的部分内容。这个词最初代表 Asynchronous JavaScript And XML 的缩写，但尽管名字如此，使用 XML 并非强制性的。你有时可以看到它写作 AJAx，但 Ajax 形式更为广泛采用。

Ajax 既不是一种技术，也不是一种编程语言，而是一组技术：它涉及客户端脚本（如 JavaScript）和服务器端脚本（如 PHP），后者输出 HTML、CSS、XML、JSON 等内容——实际上几乎可以是任何内容。

### 什么是 Ajax？

现在你可以编写一个简单而直观的示例来说明什么是 Ajax。你编写的页面可以异步从 Twitter 获取给定用户的最新推文。

首先，从基本的 HTML 页面结构开始。

```
<html>
<head>
<title>Ajax Example</title>
<script src="http://code.jquery.com/jquery.js"></script>
</head>
<body>
<h1>Ajax example, reading JSON response</h1>
<p>View <a id="load" href="http://twitter.com/ozh">Ozh's latest tweets</a></p>
<div id="tweets"></div></body>
</html>
```

在这个 HTML 文档中，你会注意到以下两点：

- 页面包含 jQuery 脚本。
- 有一个空占位符：`<div id="tweets">...</div>`。

现在进入 Ajax 部分：点击 Twitter 链接时，应该在页面中显示最新推文，而不是重定向到 Twitter。可以劫持链接点击行为：

```
<script type="text/javascript">
// When the DOM is ready, add behavior to the link
$(document).ready(function() {
    $("#load").click(function() {
        load_tweets();
        // Skip default behavior (i.e. redirecting to the link href)
        return false;
    });
});
</script>
```

你现在需要定义获取并显示最新推文的函数：

```
<script type="text/javascript">
// Main function: load tweets in JSON
function load_tweets() {
    // Activity indicator:
    $("#tweets").html("loading tweets...");
    // Ajax JSON request
    $.getJSON(
    // Use a JSONP (with callback) URL
```





## 刚刚发生了什么？

当通过点击链接调用时，函数 load_tweets() 会添加一些反馈，让用户知道后台正在发生某些事情（“加载中...”），然后向 Twitter 发送一个 JSON 请求，如果成功，将由回调函数处理，该回调函数遍历每个 JSON 项并将其文本元素添加到占位符中。这些事件发生在同一页面上，无需重新加载页面，如图 12-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_360_0.png)

> 理解 Ajax 的一个重要限制是同源策略：由于浏览器安全限制，大多数 Ajax 请求无法成功从不同域、子域甚至协议中检索数据。JSONP 请求（如这里所用）不受同源策略限制。

你已经编写了一个带有客户端脚本的页面，可以使用异步获取的数据更新 HTML 文档的一部分（空的 <div> 占位符）：这是一个典型的 Ajax 示例。

查看包含 HTML 和 JavaScript 的完整页面：

![](img/faa0d738571cb7845db4182d73d9a51c_361_0.png)

```html
<html>
<head>
<title>Ajax Example</title>
<script src="http://code.jquery.com/jquery-1.4.2.js"></script>
</head>
<body>
<h1>Ajax example, reading JSON response</h1>
<p>View <a id="load" href="http://twitter.com/ozh">Ozh's latest tweets</a></p>
<div id="tweets"></div>

<script type="text/javascript">
// When the DOM is ready, add behavior to the link
$(document).ready(function(){
    $('#load').click(function(){
        load_tweets();
        // Skip default behavior (ie sending to the link href)
        return false;
    });
});

// Main function: load tweets in JSON
function load_tweets() {
    // Activity indicator
    $('#tweets').html('loading tweets...');

    // Ajax JSON request
    $.getJSON(
        'http://twitter.com/status/user_timeline/ozh.json?count=5&callback=?',
        // Callback function with JSON Response
        function (data) {
            // Put empty <ul> in the placeholder
            $('#tweets').html('<ul></ul>');
            // Read each object in the JSON response and add text to the <ul>
            $.each(data, function(i, tweet) {
                $('#tweets ul').append('<li>'+tweet.text+'</li>');
            });
        }
    );
}
</script>
</body>
</html>
```

## Ajax 最佳实践

这个简单的页面也是一些 JavaScript 和 Ajax 良好实践的绝佳示例：

- 非侵入式 JavaScript — 不会在 HTML 元素中添加不优雅的 onclick="doSomething( )" 片段；行为通过 JavaScript 添加，内容与功能分离。先编写内容；再添加功能。
- 可访问内容 — 非侵入式 JavaScript 的直接结果是，在没有 JavaScript 的浏览器（例如视障人士使用的屏幕阅读器）上，页面带有指向 Twitter 的适当链接，因此能够理解。
- 活动指示器 — 当用户单击“查看推文”链接时，会立即收到反馈（“加载中...”）。这很重要，可以让用户知道后台正在发生某些事情。
- 用户反馈 — 当页面的一部分成功更新时，对用户来说应该很明显。（反例是，例如，页面顶部的登录框会向页面底部添加内容。）在更复杂的应用程序中，处理错误并让用户知道何时出现意外失败也很重要。

> Ajax 使使用称为 throbbers 的微小动画图片来指示后台活动流行起来。诸如 http://ajaxload.info/ 之类的网站允许你创建与设计相匹配的自定义图片。

## 在 WordPress 中添加 JavaScript

回到你最喜欢的话题：WordPress！你现在将学习如何在 WordPress 中使用 JavaScript：首先是重要技术，然后是阐释这些技术的全功能插件。

需要掌握的主要技能是如何将 JavaScript 添加到 WordPress 生成的页面中。虽然乍一看可能微不足道，但如果操作不当，它很快就会成为插件之间或与核心冲突的根源。

## 包含脚本的正确方式

你用于将 JavaScript 插入 WordPress 页面的主要函数是 wp_enqueue_script()，顾名思义，它将脚本添加到所需脚本队列中。

## 介绍 wp_enqueue_script()

wp_enqueue_script() 的目标是注册脚本并告诉 WordPress 正确地将其注入页面。该函数的语法及其五个参数如下：

```php
<?php
// Add a script to the insert queue
wp_enqueue_script( $handle, $src, $dependencies, $ver, $in_footer );
?>
```

- $handle — 函数的唯一必填参数，表示脚本的名称，形式为小写字符串。脚本名称由 WordPress 提供，或由你的插件注册为自定义名称。在这种情况下，你当然应该使其唯一。
- $src — 如果提供，这是脚本的 URL。只有在 WordPress 尚不了解该脚本时才需要此参数。如果脚本已知，则此参数将被简单地忽略。
- $dependencies — 一个可选的句柄数组，表示你要添加的脚本所依赖且因此必须先加载的脚本。仅当 WordPress 不了解该脚本时才需要此参数。
- $ver — 一个可选的版本号，采用字符串形式，例如 1.0 或 3.0.1-RC1。这确保浏览器获取字符串的正确版本，无论其缓存设置如何。
- $in_footer — 一个可选的布尔值，如果你希望脚本放在文档底部靠近闭合 `</body>` 标签处，而不是注入到文档的 `<head>` 中，则将其设置为 `true`。

使用 WordPress 的队列系统添加脚本有四个优点：

- 1. 无论有多少个插件需要同一个脚本，它都只会被添加到页面中一次。
- 2. 你可以精确选择在哪个页面上添加脚本。稍后你将学习如何做到这一点。
- 3. 如下文所述指定依赖项，你可以明确设置多个脚本在页面中包含的顺序，无论 `wp_enqueue_script()` 函数调用的顺序如何。
- 4. 脚本的添加符合 `FORCE_SSL_ADMIN` 常量的值。（也就是说，如果用户在管理区域通过 https 使用 WordPress，脚本也将通过 https 添加。）

通常，你会将 `wp_enqueue_script()` 挂钩到在向浏览器发送任何内容之前发生的早期操作（例如 `init` 或 `template_redirect`），函数调用将在生成的 HTML 文档中输出适当的 `<script>` 标签，如以下代码片段所示：

```php
<?php
add_action( 'init', 'boj_js_add_script' );

function boj_js_add_script() {
    wp_enqueue_script( $handle, $src, $dependencies, $ver, $in_footer );
}
?>
```

你将根据场景使用 `wp_enqueue_script()` 的各种参数，你将在不同用法的具体示例中阅读到这一点。

## 添加核心脚本

你可以轻松使用 `wp_enqueue_script()` 将核心脚本添加到 PHP 代码中，例如 Prototype JavaScript 库。

```php
<?php
// Example 1: Add prototype.js which is bundled with WordPress
function boj_ja_add_script1() {
    wp_enqueue_script( 'prototype' );
}
?>
```

在这个第一个示例中，未提供脚本源：WordPress 附带了 JavaScript 框架 PrototypeJS 的一个版本，因此知道在哪里可以找到它。

这相当于将以下行添加到文档的 `<head>` 中：

```html
<script type="text/javascript"
src="http://example.com/wp-includes/js/prototype.js?ver=1.6.1"></script>
```

注意附加到脚本 URL 的查询字符串：WordPress 会将已知版本号附加到已知脚本上。

## 添加自定义脚本

要使用 `wp_enqueue_script()` 将自定义脚本添加到代码中，你需要指定其源和句柄。

```php
<?php
// Example 2: Add a custom script
function boj_ja_add_script2() {
    wp_enqueue_script( 'boj1', 'http://example.com/script1.js' );
}
?>
```

在这个示例中，你需要指定脚本的完整位置，因为它不是核心脚本。

这相当于以下内容：

```html
<script type="text/javascript"
src="http://example.com/script1.js?ver=3.1"></script>
```

再次注意脚本 URL 中的版本号。因为在 `wp_enqueue_script()` 调用中省略了版本号，WordPress 会将其自身的版本号附加到其上。

## 添加带有依赖项的自定义脚本

现在你将了解如何说明你的脚本依赖于其他脚本。

```php
<?php
// Example 3: Add a custom script that relies on jQuery components
function boj_ja_add_script3() {
    wp_enqueue_script(
        'boj2',
```



'http://example.com/script2.js',
 array( 'jquery-ui-tabs', 'jquery-ui-draggable' )
 });
 ?>

这里你指定了脚本依赖于其他脚本，因此需要先加载这些脚本。这些脚本已包含在WordPress中，因此它们的句柄就足够了。这一行代码在HTML文档中输出以下脚本引用集合：

```
<script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery/jquery.js?ver=1.4.2'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.core.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.tabs.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.draggable.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/script2.js?ver=3.1'></script>
```

## 为自定义脚本添加版本号

在脚本中包含版本号通常很实用，而且很容易实现。

```
<?php
 // Example 4: Add a custom script with version number
 function boj_js_add_script4() {
 wp_enqueue_script( 'boj3', 'http://example.com/script3.js', '', '1.3.3.7' );
 }
 ?>
```

这会在文档的<head>中插入以下代码片段：

```
<script type="text/javascript"
 src="http://example.com/script3.js?ver=1.3.3.7"></script>
```

如果你维护一个插件并更新其JavaScript，跟踪所包含的版本是个好主意，以避免浏览器缓存问题。通常，你可以例如定义一个保存当前插件版本的常量，并在插件中需要的任何地方使用该常量。

## 在页脚中添加脚本

默认情况下，wp_enqueue_script()会将相应的<script>标签输出到生成的HTML文档的<head>中。相反，你可以选择通过将true作为最后一个参数来将其添加到文档末尾附近：

```
<?php
 // Example 5: Add a custom script in the footer
 function boj_js_add_script5() {
 wp_enqueue_script( 'boj4', 'http://example.com/script4.js', '', '', true );
 }
 ?>
```

示例5将脚本添加到闭合`</body>`标签附近。将脚本添加到页面页脚的潜在好处将在本章后面的“脚本应包含的位置”部分中讨论。

> 如果WordPress知道当前正在渲染页脚，则可以在页脚中注入脚本。在管理区域，这始终有效，但对于博客部分，则要求主题在其页脚中使用`wp_footer()`函数。任何优秀的主题都应该这样做，但请注意，也存在糟糕的主题！

## 一次性指定所有参数

作为总结，你将现在审查一次对函数`wp_enqueue_script()`的调用，其中一次性使用了所有参数。

```
<?php
// Example 6: All parameters specified
function boj_js_add_script6() {
    wp_enqueue_script(
        'boj5',
        'http://example.com/script5.js',
        array( 'boj1' ),
        '6.6.6',
        true
    );
}
?>
```

此函数调用将版本6.6.6的脚本包含在页脚中。注意你如何声明了对脚本boj1的依赖，这是可行的，因为自示例2以来，WordPress已知该脚本。对未知脚本声明依赖将导致页面中最终不会包含任何内容。

## 默认核心脚本

如你在本章中所读，并且可能已经知道，WordPress附带了众多核心脚本。你可以在以下位置找到这些脚本：

- /wp-includes/js及其子目录，用于公共部分（即网站本身）或管理后台使用的脚本
- /wp-admin/js及其子目录，用于WordPress在管理区域中使用的脚本

所有这些核心脚本都有两个版本：一个压缩的.js文件和一个可读的（带注释和缩进）.dev.js版本。默认情况下，会包含压缩文件以节省带宽，但你可以通过将以下行添加到wp-config.php中，为调试目的切换此行为：

```
<?php
define( 'SCRIPT_DEBUG', true );
?>
```

所有核心脚本的句柄都在函数wp_default_scripts()中定义，该函数位于wp-includes/script-loader.php。如果你需要包含核心脚本并需要知道其句柄，请参考此函数源代码。插件中最常用的如下：

- 'jquery'用于jQuery框架
- jQuery组件，例如'jquery-ui-core'、'jquery-ui-tabs'、'jquery-ui-sortable'或'jquery-ui-draggable'
- 'thickbox'用于浮动iframe（例如，当你想在文章中上传图片时弹出的那个），也称为'thickbox'

## 移除已排队的脚本

如果你想防止脚本加载，可以使用函数wp_dequeue_script()将其从队列中移除，如下所示：

```
<?php
add_action( 'init', 'boj_js_remove_queued' );

function boj_js_remove_queued() {
  // Don't include PrototypeJS
  wp_dequeue_script( 'prototype' );

  // Don't include a script added by another plugin
  wp_dequeue_script( 'some_script' );
}
?>
```

你也可以使用函数wp_script_is( $handle )来检查脚本是否已注册并排队。在以下（不幸的是并非假设的）场景中，此技巧可能很有用：

想象你编写了一个带有整洁设置页面的新插件，该页面很好地利用了JavaScript和Ajax。很快，你开始收到支持请求，称当激活另一个特定插件时，JavaScript功能会损坏。

确实，插件作者错误地将脚本添加到所有管理页面的情况并不罕见，而实际上只需要在其插件设置页面上添加。（你将在本章后面的“仅在需要时添加脚本”部分中了解如何将脚本添加到选定的特定页面。）这样做，他们可能会无意中破坏其他插件的设置页面。

此时，你有两个选项来使你的插件与罪魁祸首兼容：

- 要么联系其他插件作者，告诉他们仅在需要的地方正确插入脚本；如果你运气好，他们会更新它。
- 要么在你自己的插件设置页面上，移除冲突的脚本。

## 用你自己的脚本替换核心脚本

WordPress自带自己的脚本，但这并不意味着你不能替换它们。例如，与其使用内置的jQuery框架，不如告诉你的网站从Google的内容分发网络（CDN）加载它。这样做，最终用户将从高度可靠的服务器下载框架，该服务器可能由于Google的数据中心而地理位置上更靠近你自己的服务器。你还会增加用户缓存中已有该文件的机会，从而节省自己服务器的带宽。

为此，只需将以下代码片段剪切并粘贴到所有插件中：

![](img/faa0d738571cb7845db4182d73d9a51c_368_0.png)

```
<?php
// Replace in-house jQuery with Google's one
add_action( 'init', 'boj_jquery_from_cdn' );
if ( !function_exists( 'boj_jquery_from_cdn' ) ) {
    function boj_jquery_from_cdn() {
    wp_deregister_script( 'jquery' );
    wp_register_script( 'jquery',
        'http://ajax.googleapis.com/ajax/libs/jquery/1.4.3/jquery.min.js'
    );
    }
}
?>
```

代码片段 boj_jquery_cdn.php

此代码片段执行以下操作：

- 在WordPress实例化过程早期（在操作'init'上），会调用函数boj_jquery_from_cdn()。
- 此函数（仅在不存在时定义，因为你可能已将此代码片段粘贴到多个插件中）会注销WordPress已知的jQuery，然后再次注册它，这次使用另一个脚本位置。

函数wp_register_script()不会将脚本排队以包含在页面中；它只是将其“介绍”给WordPress，以便在需要时稍后使用。

## 注册和排队脚本

如果你需要在插件中多次排队同一脚本，可以使用前一段中介绍的简写函数wp_register_script()。

首先，使用与函数wp_enqueue_script()相同的参数定义你的脚本：

```
<?php
wp_register_script( $handle, $src, $deps, $ver, $in_footer );
?>



现在，您随时可以将其入队：

```php
<?php
wp_enqueue_script( $handle );
?>
```

## 在 WordPress 中管理样式

这超出了本章的范围，但实在太过相似，不提一下似乎说不过去：添加、注册和入队样式表（即 CSS 文件）的方式与添加脚本相同，使用接受相同参数的类似函数：

- 核心样式在文件 wp-includes/script-loader.php 的 wp_default_styles() 中定义。
- 使用 wp_enqueue_style() 添加样式。

## 在何处包含脚本

您现在知道，使用 wp_enqueue_script() 可以选择将脚本插入文档标题或文档主体末尾。这有什么区别？

您还读到过，仅在需要时插入脚本很重要，例如在插件的设置页面上。该如何实现？

## 头部？页脚？还是内联？

函数 wp_enqueue_script() 可以将脚本插入 <head> 或靠近 </body> 结束标签的位置。但您也可以手动插入，在代码中输出 <script src="http://example.com/script.js"></script>。最后，您还可以将脚本直接内联到文档中。

每种情况都有其首选方法：

## 在头部

典型的脚本引入会在文档 <head> 中添加 JavaScript 库，就像 wp_enqueue_script() 默认所做的那样：

```
<head>
<script type="text/javascript" src="/js/library.js"></script>
</head>
```

这样做时，页面元素可能尚未对脚本可用，因为它们尚未加载。您通常可以在此处包含库和函数定义，以便在页面后面使用。

## 靠近页脚

相反的选择是在 HTML 文档末尾附近添加 <script> 标签，通常位于页面的页脚：

```
<script type="text/javascript" src="/js/script.js"></script>
</body>
</html>
```

Yahoo! 在其“加速您的网站的最佳实践”中广泛推崇这种技术（参见 http://developer.yahoo.com/performance/rules.html）。如果您需要包含第三方脚本，而该脚本在加载和执行时可能会减慢或停止页面的渲染（例如托管在其他网站上的小部件），则此规则可能很有效。通过在页面末尾添加它，读者有机会在小部件停止页面渲染之前先查看一些页面内容，从而使整体体验不那么笨拙。

## 在页面内容中

在页面中添加 JavaScript 的另一种方法是将其 <script> 标签插入页面内的任意位置：

```
<script type="text/javascript" src="/js/script.js"></script>
```

有些情况下，您不希望始终在头部或页脚加载脚本。让我们暂时回到第 10 章“短代码 API”：在本章中，您创建了一个插件，仅当帖子包含适当的短代码时才添加 Google 地图脚本。这样做，您仅在页面中的帖子需要时才加载脚本，而不是使用 wp_enqueue_script() 系统性地加载它。

## 内联

添加 JavaScript 的最后一种选择是将其直接内联到文档中，而不是指定 <script> 标签的 src 属性：

```
<script type="text/javascript">
var something = 123;
doSomething();
</script>
```

您也可以将小段 JavaScript 内联添加，通常是在它不会用过多内联内容使页面杂乱，并且不足以证明制作外部 JavaScript 文件合理的情况下。

如果您希望关注 HTML 或 XHTML 代码验证，请记住使用以下语法：

## 有效的 XHTML 语法

```
<script type="text/javascript">
/* <![CDATA[ */
// content of your JavaScript goes here
/* ]]> */
</script>
```

## 有效的 HTML 5 语法

```
<script>
// content of your Javascript goes here
</script>
```

## 斟酌最佳方案

用于与 WordPress 一起开发的首选 JavaScript 库是 jQuery，它有一个方便的方法来声明脚本应仅在 DOM（即页面元素）准备好后才开始执行。如果您使用 jQuery 的文档就绪方法，那么脚本是在标题、页脚还是页面中的任何位置加载就变得不那么重要了。

对于您未编写且不依赖此类 DOM 就绪技术的脚本，考虑加载它们的最佳位置仍然很重要。

## 仅在需要时添加脚本

比在页面中的哪个位置加载脚本更重要的是，仅在需要时加载它。这样做，您不仅可以减少网站负载、页面渲染时间和带宽使用，还可以降低脚本与不相关的其他脚本发生冲突的几率。

您现在可以编写一个插件来执行这项重要任务：仅在需要的地方添加给定脚本，并且只在需要的地方添加。因为本节的目标是学习如何在 WordPress 中针对特定页面进行 JavaScript 引入，所以脚本是简单的 `alert()` 框，用于立即识别哪个脚本已加载。

## 获取插件脚本的位置

您的插件必须在用户安装时猜测自己的 URL，然后才能将其随附的 JavaScript 添加到页面中。在第 2 章“插件基础”中，您了解了适当的插件文件夹结构，每种文件类型都有一个子目录，如图 12-3 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_371_0.png)

图 12-3

假设您遵循这条明智的建议，以下代码片段包含位于插件目录 `/js` 子目录中名为 `script.js` 的文件：

```php
<?php
// guess current plugin directory URL
$plugin_url = plugin_dir_url( __FILE__ );

// Enqueue script
wp_enqueue_script( 'boj_script', $plugin_url . 'js/script.js' );
?>
```

这是一个很棒的可重用代码片段：它不会对用户安装的具体细节（例如 wp-content 目录的位置）进行硬编码。函数 plugin_dir_url() 返回作为参数传递的插件文件的 URL 目录路径（带尾随斜杠）。（例如，它将返回 http://example.com/wp-content/plugins/bj_insertjs/。）

> 永远不要对插件的路径或 URL 进行硬编码：您无法假设 wp-content 文件夹在用户安装中的位置，因为它不一定存在于主 WordPress 目录中。相反，请使用这个始终安全的代码片段来猜测插件的位置，即使用户重命名了插件文件夹，它也能正常工作。

对于此插件，您可以使用 boj_insertjs 作为前缀，插件首先定义其自身的脚本位置：

```php
<?php
/*
Plugin Name: Add JavaScript
Plugin URI: http://example.com/
Description: Demonstrates how to properly insert JS into different pages
Author: Ozh
Author URI: http://wrox.com
*/

// URL to the /js directory of the plugin
define( 'BOJ_INSERTJS', plugin_dir_url( __FILE__ ) . 'js' );
```

代码片段 boj_insertjs/plugin.php

## 在管理页面中添加

一般规则是 wp_enqueue_script() 需要尽早调用，并在向页面打印任何内容之前调用。要使用的钩子和技术取决于您需要脚本的确切位置。

插件可以在各种页面上添加不同的脚本：

- 所有管理页面上的一个脚本
- 仅在插件设置页面上的一个脚本
- 仅在 Users 菜单下另一个插件生成的页面上的一个脚本
- 仅在编辑评论页面上的一个脚本

因为您在此处要添加的脚本仅涉及管理区域，您可以依赖仅在此上下文中发生的钩子。由于您在管理菜单中添加了一些页面，钩子 admin_menu 是一个完美的候选：

```
// Add new admin pages
add_action( 'admin_menu', 'boj_insertjs_add_page' );

// Add new admin pages
function boj_insertjs_add_page() {
```

在此函数中，您将按顺序添加四个脚本，如以下代码片段所示：

```
// 1. Add JS to all the admin pages
wp_enqueue_script( 'boj-insertjs-1', BOJ_INSERTJS . '/admin.js' );
```

您已入队一个脚本，它可以在管理区域的所有页面上加载，无论是内置的（如仪表板）还是由插件创建的：

```
// 2. Add a page under Settings
$settings = add_options_page( 'Insert JS', 'Insert JS', 'manage_options',
'boj_insertjs_settings', 'boj_insertjs_options_page' );
```

现在您使用 add_options_page() 添加了一个菜单项。使用此函数调用的返回值，您可以挂钩到一个有趣的钩子，即“load-$pagename”，其中页面名称是可变部分：

```
// Add JS to the plugin setting page only
add_action( 'load-' . $settings, 'boj_insertjs_add_settings_script' );
```

此操作仅在加载插件设置页面时触发。现在创建另一个插件页面，并使用不同的钩子也仅在该页面上触发一个操作：

```
// 3. Add a page under Users
$users = add_users_page( 'Insert JS', 'Insert JS', 'manage_options',
'boj_insertjs_users', 'boj_insertjs_users_page' );

// 4. Add JS to the users page, with a different hook
add_action( 'admin_print_scripts-' . $users, 'boj_insertjs_add_users_script' );
// end of function boj_insertjs_add_page()
```

现在需要定义这两个特定于管理页面的操作：它们将是常规的 wp_enqueue_script() 调用：



```
// Add JS to the plugin's settings page
function boj_insertjs_add_settings_script() {
    wp_enqueue_script( 'boj_insertjs2', BOJ_INSERTJS.'settings.js' );
}
```

```
// Add JS to the plugin's users page, in the page footer for a change
function boj_insertjs_add_users_script() {
    wp_enqueue_script( 'boj_insertjs3', BOJ_INSERTJS.'users.js',
    '', '', true
    );
}
```

现在，您可以将另一个脚本加载到特定的核心管理页面中，例如评论页面。同样，load-pagename 钩子可能很有用：

![](img/faa0d738571cb7845db4182d73d9a51c_374_0.png)

```
// Add JS to the Comments page
add_action( 'load-edit-comments.php', 'boj_insertjs_on_comments' );
function boj_insertjs_on_comments() {
    wp_enqueue_script( 'boj_insertjs4', BOJ_INSERTJS.'comments.js' );
}
```

代码片段 boj_insertjs/plugin.php

通过将 wp_enqueue_script() 附加到特定的管理钩子，您已确保给定的脚本仅在需要的管理区域加载。

> 这一点无论如何强调都不为过：在添加 JavaScript 时务必谨慎选择位置，并精准定位到需要脚本的页面。大多数情况下，您只需在插件设置页面添加自定义脚本：使用上述技巧。

## 在公共页面中添加

向公共区域添加脚本的原理类似：依赖一个仅在查看博客部分时触发的钩子，例如 'template_redirect'，当 WordPress 即将加载所需主题时会触发该钩子。

![](img/faa0d738571cb7845db4182d73d9a51c_374_1.png)

// Add JS to pages of the blog
add_action( 'template_redirect', 'boj_insertjs_add_scripts_blog' );
function boj_insertjs_add_scripts_blog() {
    // To all pages of the blog
    wp_enqueue_script( 'boj_insertjs5', BOJ_INSERTJS.'blog.js' );
    // To single post pages
    if( is_single() ) {
        wp_enqueue_script( 'boj_insertjs6', BOJ_INSERTJS.'single.js' );
    }
    // To the "About" page
    if ( is_page('About') ) {
        wp_enqueue_script( 'boj_insertjs7', BOJ_INSERTJS.'about.js' );
    }
}
```

代码片段 boj_insertjs/plugin.php

您在这里所做的是挂钩到仅在公共部分发生的动作，然后使用 is_single() 等条件标签，您已定位到特定页面。您可以在 http://codex.wordpress.org/Conditional_Tags 上了解这些条件标签的更多信息。

当然，您可以使用不仅限于页面类型的其他条件来选择在哪个页面添加 JavaScript。以下是如何在用户未登录时添加脚本，或仅在当前查看的单篇文章包含评论时添加另一个脚本的示例：

```
// Add script if user is not logged in
add_action( 'template_redirect', 'boj_insertjs_notlogged' );
function boj_insertjs_notlogged() {
    if ( !is_user_logged_in() ) {
        wp_enqueue_script( 'boj_insertjs8', BOJ_INSERTJS.'notlogged.js' );
    }
}
// Add script on single post & pages with comments only
add_action( 'template_redirect', 'boj_insertjs_add_ifcomments' );
function boj_insertjs_add_ifcomments() {
    if ( is_single() ) {
        global $post;
        if( $post->comment_count )
            wp_enqueue_script( 'boj_insertjs9', BOJ_INSERTJS.'hascomments.js' );
    }
}
```

## WordPress 中的动态脚本

JavaScript 文件通常是静态的 .js 文件，但有时您需要脚本了解来自 WordPress 的数据，例如选项值或插件路径。

## 不应如何做以及原因

一种明显的方法是提供动态的 script.js.php 文件而不是静态文件，以便 PHP 即时生成 JavaScript。

为了使此类脚本了解 WordPress 数据，许多程序员采用的常见方法大致如下：

- 1. 在 WordPress 中，像往常一样排队动态脚本：

```
<?php
wp_enqueue_script( 'dyn', $path.'./script.js.php' );
?>
```

- 2. 在 script.js.php 文件中，以以下内容开头：

```
<?php
header( 'Content-type: application/javascript' );
include( '.../.../wp-load.php' );
?>
/* javascript (and PHP) code here */
```

（尽管常见）此解决方案存在几个关键缺陷：

- 查找 wp-load.php 或 wp-config.php 可能会很困难：整个 wp-content 目录可能位于非标准位置，不一定是 wp-load.php 所在文件夹的子目录。未能正确包含此文件可能会导致脚本尝试访问 WordPress 函数时出现致命错误。
- 在嵌入式文件中 require wp-load.php 会完全重新实例化 WordPress，这意味着每个页面请求 Web 服务器的负载都会加倍：两次 WordPress init，都从内存中读取所有选项，每个都加载插件，等等。
- 根据配置，浏览器可能不缓存 .js.php 文件，这可能会导致活跃网站出现服务器和带宽问题。

## 更好的解决方案

前面的解决方案很诱人，因为 .js.php 文件支持灵活的代码，例如根据变量值输出完全不同的 JavaScript 代码。

如果必须使用此类文件，更好的解决方案是将所需变量作为查询参数传递给 .js.php 文件，并使该文件完全独立于 WordPress（换句话说，不加载 wp-load.php）。

- 1. 在 WordPress 中，获取所需信息，然后使用查询参数排队动态脚本：

```
<?php
// Get info the script needs
$var1 = get_option( 'myplugin_var1' );
$var2 = get_home_url();

// Craft dynamic query
$script = 'script.js.php?var1=' . $var1 . '&var2=' . $var2 ;
wp_enqueue_script( 'dyn', $path.'./'.$script );
?>
```

- 2. 现在您的 script.js.php 文件将如下所示：

```
<?php
header('Content-type: application/javascript');
// Get variable
$var = isset( $_GET['var1'] ) ? $_GET['var1'] : '' ;
$home = isset( $_GET['var2'] ) ? $_GET['var2'] : '' ;
?>
/* javascript (and PHP) code here using $var and $home */
```

这个解决方案可以说更好，因为您不会在脚本文件中再次实例化 WordPress，该文件现在完全独立于 WordPress 和文件夹位置。

关于缓存仍有一个潜在问题需要解决，因为浏览器可能会也可能不会缓存 script.js.php?args 文件。虽然如果脚本仅用于管理区域，这不会是大问题，但在网站的公共侧可能会很麻烦，因为页面点击量要频繁得多，且来自更多不同的用户。

## 理想的解决方案

一个更强大的解决方案是在需要 JavaScript 的 WordPress 页面中内联输出动态变量，并排队一个完全静态可缓存的文件。例如，在本章下一节“WordPress 中的 Ajax”中，您将编写一个 Ajax 插件，需要知道处理 WordPress 中 Ajax 请求的文件的 URL，例如 http://example.com/wp-admin/admin-ajax.php，并使用这里解释的技术。

首先，您以通常的方式排队一个真正的静态脚本：

```
<?php
// Enqueue the script
wp_enqueue_script( 'boj_myplugin', plugin_dir_url( __FILE__ ) .'js/script.js', );
?>
```

然后，在数组中收集脚本所需的所有 WordPress 数据：

```
<?php
$params = array(
    'option1' => get_option( 'boj_myplugin_option' ),
    'home' => get_home_url(),
);
?>
```

现在，最后告诉 WordPress，无论在哪里包含您的静态脚本，都应在其前面输出内联变量：

```
<?php
wp_localize_script( 'boj_myplugin', 'boj_myplugin_params', $params );
?>
```

函数 wp_localize_script() 需要三个参数：前面 wp_enqueue_script() 调用注册的脚本句柄；选项的唯一名称；以及一组字符串数组，这些字符串将被转换为正确转义和引用的 JavaScript 字符串。

现在查看完整片段及其在页面中的实际结果：

```
<?php
// Enqueue the script
wp_enqueue_script( 'boj_myplugin', plugin_dir_url( __FILE__ ) . 'js/script.js', );

$params = array(
    'option1' => get_option( 'boj_myplugin_option' ),
    'home' => get_home_url()
);

wp_localize_script( 'boj_myplugin', 'boj_myplugin_params', $params );
?>
```

此片段输出类似于以下内容的 HTML：

```
<script type="text/javascript">
/* <![CDATA[ */
var boj_myplugin_params = {
    option1: "it's an option value",
    home: "http://example.com/"
};
/* ]]> */
</script>
<script
type="text/javascript"
src="http://example.com/wp-content/plugins/boj_myplugin/js/script.js?ver=3.1">
</script>
```

script.js 中的 JavaScript 函数现在可以轻松访问动态变量，这里分别是 boj_myplugin_params.option1 和 boj_myplugin_params.home。

使用函数 wp_localize_script()（在第 5 章“国际化”中介绍）起初可能有点出乎意料，因为您这里并未进行本地化，但它确实有几个好处：

- 您可以使用完全静态的脚本，因此可被浏览器完全缓存且无需服务器进行任何处理。
- 内联 JavaScript 绑定到 wp_enqueue_script() 中定义的主脚本：您可以精确定位页面，如果需要取消排队主脚本，则不会留下不必要的内联 JavaScript。





- > 内联 JavaScript 始终被正确转义和引用。
- > 该函数会处理所需的 CDATA 标签，以免破坏 XHTML 验证。

## WordPress 中的 AJAX

至此，你已经知道如何在 WordPress 生成的页面中完美地包含 JavaScript。现在是时候学习如何处理和处理 Ajax 请求，然后动手写代码了。

### WordPress 中的 Ajax：原理

如前面关于 Ajax 的介绍部分所述，你可以拆解 Ajax 事件流，如图 12-4 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_379_0.png)

图 12-4

在 WordPress 中实现 Ajax 是一个简化的过程：使用 jQuery 可以轻松发送和接收 Ajax 数据，而 WordPress 中的专用动作则处理所有服务器端部分。

### 客户端：发送 Ajax 请求，接收响应

当发生客户端事件（元素被点击、计时器完成、表单提交等）时，你会处理并收集将在 Ajax 请求中发送的数据：

```
var data = {
    action: 'boj_myplugin_do_ajax_request',
    some_var: 'some value',
    other_var: 'other value'
};
```

注意 'action' 参数；稍后将使用它。

使用 jQuery，发送 Ajax 请求（此处通过 POST）并等待服务器响应，只需一次函数调用即可完成，你需要向其传递 admin-ajax.php URL、要发布的数据和一个回调：

```
jQuery.post('http://example.com/wp-admin/admin-ajax.php', data, function(resp) {
/*
1. process response object 'resp',
2. update part of page
*/
});
```

所有 Ajax 请求都发送到位于 wp-admin 目录中的 admin-ajax.php。尽管其名称和位置如此，但该文件确实可以处理和处理从网站管理区域和公共侧发送的 Ajax 请求，无论是来自已登录的已知用户还是匿名用户。

> 前往 http://api.jquery.com/category/ajax/ 了解有关 jQuery 中 Ajax 请求语法的更多信息。

### 服务器端：接收 Ajax 请求；发送响应

在客户端部分，JavaScript 将数据发布到 admin-ajax.php，其中包含一个名为 'action'、值为 'bob_myplugin_do_ajax_request' 的参数。你已经猜到了：这个值必须是唯一的，像往常一样为其添加前缀是一种良好的做法。

'action' 参数是你将 WordPress 中定义的函数与 Ajax 请求连接起来的方式，使用两个 wp_ajax_actions：

- > wp_ajax_action 在用户已登录时挂钩函数。
- > wp_ajax_nopriv_$action 在用户未登录且没有权限时挂钩函数。

例如，在你的插件中，你会定义以下动作挂钩：

```
<?php
add_action( 'wp_ajax_bob_myplugin_do_ajax_request', 'bob_myplugin_process_ajax' );
?>
```

现在定义将处理请求并返回数据的函数：

```
<?php
// process Ajax data and send response
function bob_myplugin_process_ajax() {

// check authority and permissions: current_user_can()

// check intention: wp_verify_nonce()

// process data sent by the Ajax request

// echo data response that the Ajax function callback will process

die();
}
?>
```

视情况而定，你需要注意用户权限和意图，如第 6 章“插件安全”中所述。

安全检查结束后，你的函数可以处理 $_POST 数组中的数据，回显客户端 Ajax 回调函数可理解的结果，并调用 die()。

> 所有 Ajax 请求（无论来自前端还是管理端）都由 admin-ajax.php 处理。如果此目录在 WordPress 之下受到较低级别的保护（例如通过 .htaccess 密码），则匿名读者将无法访问该文件，Ajax 请求将失败。

作为此实现过程和插入 JavaScript 技术的实际应用，你现在可以编写一个精巧的插件。

### 完整示例：即时“阅读更多”链接

如你所知，你可以使用 <!--more--> 标签在 WordPress 中分割文章。现在你可以制作一个酷炫的插件，让读者无需被重定向到新页面即可阅读故事的其余部分：点击“阅读更多”链接可以内联显示文章的第二部分，如图 12-5 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_381_0.png)

图 12-5

你的 Ajax 阅读更多插件可以使用 `boj_arm_` 作为前缀。该插件需要完成以下任务：

- 插入一个监控“阅读更多”链接点击的脚本。
- 仅在页面上存在“阅读更多”链接时插入该脚本。
- 获取“阅读更多”分隔符后文章的第二部分。

### 插入 JavaScript 的技巧

当 WordPress 输出页面的 `<head>` 时，你无法知道页面是否包含“阅读更多”链接。你可以使用一种更聪明的技术：

- 1. 将 JavaScript 排队以包含在页脚中。
- 2. 每篇文章显示时，检查是否存在“阅读更多”链接。
- 3. 在脚本实际添加到页脚之前，检查是否确实需要，否则将其移除。

第一步是在页脚中排队 JavaScript。

```
<?php
// Plugin version, bump it up if you update the plugin
define( 'BOJ_ARM_VERSION', '1.0' );

// Enqueue the script, in the footer
add_action( 'template_redirect', 'boj_arm_add_js' );
function boj_arm_add_js() {
    // Enqueue the script
    wp_enqueue_script( 'boj_arm',
        plugin_dir_url( __FILE__ ) . 'js/script.js',
        array('jquery'), BOJ_ARM_VERSION, true
    );

    // Get current page protocol
    $protocol = isset( $_SERVER['HTTPS'] ) ? 'https://' : 'http://';

    // Output admin-ajax.php URL with same protocol as current page
    $params = array(
        'ajaxurl' => admin_url( 'admin-ajax.php', $protocol )
    );
    wp_localize_script( 'boj_arm', 'boj_arm', $params );
}
?>
```

如前所述，Ajax 动作由位于 wp-admin 文件夹中的 admin-ajax.php 处理，其位置通过 admin_url() 函数推断。但请记住前面部分描述的 Ajax 的一个重要限制：由于同源策略，Ajax 请求和响应必须在同一域上处理，包括相同的协议（http 或 https）。

在 WordPress 中，你可以在管理区域强制使用 https 协议，即使公共部分使用 http（将常量 "FORCE_SSL_ADMIN" 定义为 true），但你无法查看位于 http://example.com/ 的页面向 https://example.com/wp-admin/admin-ajax.php 发送 Ajax 请求。

这就是为什么你在这里调用 admin_url()（带有一个第二个参数，它将在 admin-ajax.php 的位置中强制使用公共部分当前使用的协议。换句话说，即使管理区域有强制的 https:// 偏好，在 http:// 下查看公共页面也会返回 http://example.com/wp-admin/admin-ajax.php。

> 记住：要成功，Ajax 请求必须在同一域、子域（http://example.com/ 和 http://www.example.com/ 不同）和协议（http 与 https）上执行。

对于第二步，如前所述，你现在在每篇文章显示时检查是否存在可以证明在页脚中包含 JavaScript 的合理性的“阅读更多”链接。

```
<?php
// Flag to state if the script is needed
global $boj_arm_needs;
$boj_arm_needs = false;

// Inspect each post to check if there's a "read more" tag
add_action( 'the_post', 'boj_arm_check_readmore' );
function boj_arm_check_readmore( $post ) {
    if ( preg_match('/<!\-\-more\-\->?>/', $post->post_content )
        && is_single() ) {
        global $boj_arm_needs;
        $boj_arm_needs = true;
    }
}
?>
```

在此过程中，在对每个未处理和未格式化的文章进行循环时，你正在检查 $post->post_content 是否包含 <!--more--> 标签，并且如果这不是文章将完整显示的单页，则将布尔值标记为 true，表示页面将需要 JavaScript。

对于 JavaScript 包含的第三步也是最后一步，在页脚中 WordPress 添加脚本之前，检查是否需要，如果不需要则将其移除。

```
<?php
// Don't add the script if actually not needed
add_action( 'wp_print_footer_scripts', 'boj_arm_footer_maybe_remove', 1 );
function boj_arm_footer_maybe_remove() {
```



global $boj_arm_needsjs;
if ( ! $boj_arm_needsjs ) {
    wp_deregister_script( 'boj_arm' );
}
?>

WordPress 在触发操作 'wp_print_footer_scripts' 时会在页脚添加脚本。挂钩到该操作，如果布尔标志为 false，只需注销 JavaScript 文件。因为你还使用了 wp_localize_script() 来添加内联部分，如果脚本被取消入队，这些部分也会被移除，页面上不会留下多余的内容。

## 客户端 JavaScript

既然你知道脚本只在需要时才会被包含，你可以开始编写该脚本了。该脚本将遍历每个带有 class="more-link" 的链接，并在点击时为它们添加以下行为：

- 猜测帖子 ID，来自带有类似 #more-45 片段的“阅读更多”链接锚点。
- 将链接文本更改为“Loading...”，以便读者知道后台有事情正在发生。
- 使用帖子 ID 向 admin-ajax.php 发送 Ajax 请求，请求帖子的第二部分。
- 从 admin-ajax.php 接收帖子的第二部分，并将其内联显示在“阅读更多”链接的位置。

以下是完整脚本：

```
(function($) {
    $('a.more-link').click(function(){

    // copy the this object for future reference
    var link = this;

    // change link text
    $(link).html('loading...');

    // get post id from its href
    var post_id = $(link).attr('href').replace(/^.*#more-/, '');

    // Prepare Ajax data: action and post id
    var data = {
        action: 'boj_arm_ajax',
        post_id: post_id
    };

    // Send Ajax request with data
    $.get(boj_arm.ajaxurl, data, function(data) {
        // add content after link and remove link
        $(link).after(data).remove();
    });
    // prevent default behavior of the link that was clicked
    return false;
});
})(jQuery);
```

注意你的脚本如何使用 admin-ajax.php 的 URL，该 URL 包含在 boj_arm.ajaxurl 中，并由 wp_localize_script() 调用打印出来。

## 服务器端 Ajax 处理

这个插件的最后部分是服务器端处理；Admin-ajax.php 将接收一个帖子 ID，你使用它来获取对应该 ID 的帖子的第二部分。

首先，定义 Ajax 操作及其关联函数：

```php
<?php
// Ajax handler
add_action( 'wp_ajax_nopriv_boj_arm_ajax', 'boj_arm_ajax' );
add_action( 'wp_ajax_boj_arm_ajax', 'boj_arm_ajax' );

function boj_arm_ajax() {
    // Modify the way WP gets post content
    add_filter( 'the_content', 'boj_arm_get_2nd_half' );

    // setup the main Query again
    query_posts( 'p='.absint( $_REQUEST['post_id'] ) );

    // "the Loop"
    if ( have_posts() ) : while ( have_posts() ) : the_post();
        the_content();
    endwhile; else:
        echo 'post not found :/';
    endif;

    // reset Query
    wp_reset_query();

    // Always die() in functions echoing content for Ajax requests
    die();
}
?>
```

因为读者可能是匿名的随机用户，也可能是有权限的用户，你同时使用了 wp_ajax_ 和 wp_ajax_nopriv_ 钩子，两者都指向同一个函数 boj_arm_ajax()。

Ajax 处理程序函数 boj_arm_ajax() 主要是一个自定义循环，与博客页面上用于显示帖子的循环相同，只不过它被限制为给定 ID 的单个帖子。除了将帖子 ID 验证为绝对整数外，它没有实现任何安全措施：它用于显示帖子内容，就像首页上任何人都可以做的那样，因此没有权限需要检查。

你已经快完成了：原样的话，该函数会返回整个帖子，但你只想要它的第二半部分。该函数中引入的过滤器可以解决这个问题：

```php
<?php
// Get second part of a post after the "more" jump
function boj_arm_get_2nd_half( $content ) {
    $id = absint( $_REQUEST['post_id'] );
    $content = preg_replace( '*<.*<span id="more-$id"></span>*is', '', $content );
    return $content;
}
?>
```

挂钩到过滤器 'the_content'，该函数接收格式化后的帖子内容，并在删除直到 WordPress 插入以替代“阅读更多”链接的 <span> 元素之前的所有内容后返回它。

全部完成！查看整个插件 Ajax Read More 及其 JavaScript 组件：

![](img/faa0d738571cb7845db4182d73d9a51c_386_0.png)

```php
<?php
/*
Plugin Name: Ajax Read More
Plugin URI: http://example.com/
Description: Ajaxify the "Read more" links
Version: 1.0
Author: Ozh
Author URI: http://wrox.com
*/
// Flag to state if the script is needed
global $boj_arm_needsjs;
$boj_arm_needsjs = false;
// Plugin version, bump it up if you update the plugin
define( 'BOJ_ARM_VERSION', '1.0' );
// Enqueue the script, in the footer
add_action( 'template_redirect', 'boj_arm_add_js' );
function boj_arm_add_js() {
    // Enqueue the script
    wp_enqueue_script( 'boj_arm',
    plugin_dir_url( __FILE__ ) . 'js/script.js',
    array('jquery'), BOJ_ARM_VERSION, true
    );
}

// Get current page protocol
$protocol = isset( $_SERVER['HTTPS'] ) ? 'https://' : 'http://';

// Output admin-ajax.php URL with same protocol as current page
$params = array(
    'ajaxurl' => admin_url( 'admin-ajax.php', $protocol )
);

wp_localize_script( 'boj_arm', 'boj_arm', $params );

// Don't add the script if actually not needed
add_action( 'wp_print_footer_scripts', 'boj_arm_footer_maybe_remove', 1 );
function boj_arm_footer_maybe_remove() {
    global $boj_arm_needsjs;
    if ( !$boj_arm_needsjs ) {
        wp_deregister_script( 'boj_arm' );
    }
}

// Inspect each post to check if there's a "read more" tag
add_action( 'the_post', 'boj_arm_check_readmore' );
function boj_arm_check_readmore( $post ) {
    if ( preg_match( '/<!--more(.*)?-->/', $post->post_content )
    && !is_single() ) {
        global $boj_arm_needsjs;
        $boj_arm_needsjs = true;
    }
}

// Ajax handler
add_action( 'wp_ajax_nopriv_boj_arm_ajax', 'boj_arm_ajax' );
add_action( 'wp_ajax_boj_arm_ajax', 'boj_arm_ajax' );
function boj_arm_ajax() {
    // Modify the way WP gets post content
    add_filter( 'the_content', 'boj_arm_get_2nd_half' );

    // setup Query
    query_posts( 'p='.absint( $_REQUEST['post_id'] ) );

    // "the Loop"
    if ( have_posts() ) : while ( have_posts() ) : the_post();
        the_content();
    endwhile; else:
        echo 'post not found :/';
    endif;

    // reset Query
    wp_reset_query();
    die();
}

// Get second part of a post after the "more" jump
function boj_arm_get_2nd_half( $content ) {
    $id = absint( $_REQUEST['post_id'] );
    $content = preg_replace( '*<.*<span id="more-$id"></span>*is', '', $content );
    return $content;
}
```

```
(function($) {
    $('.more-link').click(function() {
        var link = this;
        $('#link').html('loading...');
        var post_id = $('#link').attr('href').replace(/^.*#more-/, '');
        var data = {
            action: 'boj_ajax_ajax',
            post_id: post_id
        };
        $.get(boj_arm.ajaxurl, data, function(data) {
            $('#link').after(data).remove();
        });
        return false;
    });
})(jQuery);
```

## 另一个示例：前端评论删除

你现在将制作另一个插件，它可以使拥有足够权限的用户能够在前端即时删除评论，在帖子页面上无需等待页面刷新，如图 12-6 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_388_0.png)

你可以编写插件 Instant Delete Comment 来说明 WordPress 中 Ajax 编程的三个方面：

- 如何在 Ajax 中实现安全性
- wp_Ajax_Response 类及其 XML 响应
- 如何在 JavaScript 中读取 XML 响应

## 插件基础

在需要时插入 JavaScript 并在每条评论后添加“删除评论”链接来启动插件。使用 boj_idc_ 作为前缀。

![](img/faa0d738571cb7845db4182d73d9a51c_389_0.png)

```php
<?php
/*
Plugin Name: Instant Delete Comment
Plugin URI: http://example.com/
Description: Add a quick link to instantly delete comments
Author: Ozh
Version: 1.0
Author URI: http://wrox.com/
*/

// Add script on single post & pages with comments only, if user has edit rights
add_action( 'template_redirect', 'boj_idc_addjs_ifcomments' );
function boj_idc_addjs_ifcomments() {
    if ( is_single() && current_user_can( 'moderate_comments' ) ) {
        global $post;
        if( 'post' == $post->comment_status ) {
            $handle = plugin_dir_url( __FILE__ );
            wp_enqueue_script( 'boj_idc', $handle.'js/script.js' );
            $protocol = isset( $_SERVER['HTTPS'] ) ? 'https://' : 'http://';
            $params = array( 'ajaxurl' => admin_url( 'admin-ajax.php', $protocol ) );
            wp_localize_script( 'boj_idc', 'boj_idc', $params );
        }
    }
}

// Add an admin link to each comment
add_filter( 'comment_text', 'boj_idc_addlink' );
function boj_idc_addlink( $text ) {
    // Get current comment ID
    global $comment;
    $comment_id = $comment->comment_ID;

    // Get link to admin page to trash comment, and add nonces to it
    $link = admin_url( 'comment.php?action=trash&c=' . $comment_id );
    $link = wp_nonce_url( $link, 'boj_idc-delete-' . $comment_id );
    $link = '<a href="' . $link . '" class="boj_idc_link">delete comment</a>',
```





```
// Append link to comment text
 return $text.'<p><admin: $1link</p>';
}
?>
```

代码片段 boj_deletecomment/plugin.php

函数 boj_idc_addjs_ifcomments() 不言自明。然而，在修改评论文本的函数 boj_idc_add_link() 中，你可以注意到 wp_nonce_url() 的使用（有关此函数的详细信息，请参阅第 6 章）。

添加到每条评论的链接具有类属性 boj_idc_link，并遵循以下位置模式：http://example.com/wp-admin/comment.php?action=trash&c=1&_wpnonce=551ea407bc1。单击时，此链接通过 Ajax 发布参数 c（评论 ID）和 nonce 值。

## 服务器端 Ajax 处理程序：安全检查和 XML 响应解析

服务器端 Ajax 处理程序将是以下函数：

![](img/faa0d738571cb7845db4182d73d9a51c_390_0.png)

```php
<?php
 // Ajax handler
 add_action( 'wp_ajax_boj_idc_ajax_delete', 'boj_idc_ajax_delete' );
 function boj_idc_ajax_delete() {
 $cid = absint( $_POST['cid'] );

 $response = new WP_Ajax_Response;

 if(
 current_user_can( 'moderate_comments' ) &&
 check_ajax_referer( 'boj_idc_delete-'.$cid, 'nonce', false ) &&
 wp_delete_comment( $cid )
 ) {
 // Request successful
 $response->add( array(
 'data' => 'success',
 'supplemental' => array(
 'cid' => $cid,
 'message' => 'this comment has been deleted'
 ),
 ),
 );
 } else {
 // Request failed
 $response->add( array(
 'data' => 'error',
 'supplemental' => array(
 'cid' => $cid,
 'message' => 'an error occurred'
 ),
 ),
 );
 }
 $response->send();
 exit();
 }
?>
```

代码片段 boj_deletecomment/plugin.php

首先，请注意安全措施，然后是新类的使用：WP_Ajax_Response。

## Ajax 安全：Nonces 和权限

与您在第 6 章中练习的类似，在执行此处的任何请求之前，您首先要验证用户的权限和意图。

函数 check_ajax_referer() 与 check_admin_referer() 类似，最多接受三个参数：

- 1. $action — 一个字符串，对应于用于计算 nonce 字符串的唯一操作，此处为 'boj_idc_delete-' . $comment_id。
- 2. $query_arg — 传递给 Ajax 请求并包含 nonce 字符串的参数名称。如果省略此参数，函数将在 $_REQUEST 中查找 _ajax_nonce 或 _wpnonce。在此示例中，您正在参数 nonce 中查找 nonce 字符串。
- 3. $die — 一个布尔值，默认值为 true，告诉 WordPress 带有消息 -1 终止，客户端 JavaScript 可将其解释为失败。在此插件中，您自行处理错误检查；因此，传递的值为 false。

## WP_Ajax_Response 类

请注意函数 boj_idc_ajax_delete() 如何使用此新类的实例：

```php
<?php
// New class instance
$response = new WP_Ajax_Response;

// Add data to the response
$response->add( array(
    'data' => 'success',
    'supplemental' => array(
        'cid' => $cid,
        'message' => 'this comment has been deleted'
    ),
) );

// Output the response
$response->send();
?>
```

此类的目的是输出格式良好的 XML 响应，以便 jQuery 可以轻松解析。其方法 add() 将参数追加到 XML 响应中。它期望元素 data 中为字符串，并将任意数组传递给 supplemental。例如，您在此可以轻松地将翻译后的字符串返回到前端的静态 JavaScript。

其方法 send() 将数据作为 XML 文档打印，然后终止以防止进一步输出。例如，前面代码片段的结果将是以下 XML：

```xml
<?xml version="1.0" standalone="yes"?>
<wp_ajax>
<response action="boj_idc_ajax_delete_0">
<object id="0" position="1">
<response_data>success</response_data>
<supplemental>
<cid>12</cid>
<message>this comment has been deleted</message>
</supplemental>
</object>
</response>
</wp_ajax>
```

现在编写客户端 JavaScript，以查看您将如何解析此 XML 响应。

## 客户端 XML 响应解析

脚本如下：

![](img/faa0d738571cb7845db4182d73d9a51c_392_0.png)

```javascript
jQuery(document).ready(function($) {
$('.boj_idc_link').click(function(){
var link = this;
// get comment id and nonce
var href = $(link).attr( 'href' );
var id = href.replace(/^.*c=(\d+).*$/, '$1');
var nonce = href.replace(/^.*_wpnonce=([a-z0-9]+).*$/, '$1');
var data = {
action: 'boj_idc_ajax_delete',
cid: id,
nonce: nonce
}
$.post(boj_idc_ajaxurl, data, function(data){
var status = $(data).find('response_data').text();
var message = $(data).find('supplemental message').text();
if( status == 'success' ) {
$(link).parent().after( '<p><b>'+message+'</b></p>' ).remove();
} else {
alert( message );
}
});
return false;
});
});
```

与前一个插件一样，此函数修改点击行为并解析链接的 href 属性，以获取随后在 Ajax 请求中发布的评论 ID 和 nonce 值。

Ajax 函数的回调显示了使用 jQuery 解析 XML 响应是多么容易，使用 $.find() 可以在文档树中查找元素，就像您在 HTML 页面中选择元素一样。

## 调试 Ajax

编写 PHP 代码时，您会立即注意到代码是否有错误：服务器会以粗体打印错误，您可以使用 var_dump() 等函数来检查变量或对象包含的内容。Ajax 的困难在于一切都在后台发生，因此如果脚本在客户端或服务器端失败，诊断可能更加困难。

浏览器 Firefox 有一个名为 Firebug 的宝贵且免费的插件，可用于检查 Ajax 请求，证明必不可少。例如，您可以检查传递的参数和 XML 响应，如图 12-7 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_393_0.png)

您可以从 http://getfirebug.com/ 下载适用于 Firefox 的 Firebug。浏览器 Chrome 具有内置的检查工具，提供相同类型的功能。

Firefox 配合 Firebug 和 Chrome 还可以让您轻松检查 JavaScript 变量、数组或对象，就像您在 PHP 中使用 var_dump() 一样，使用函数 console.log()：

```javascript
if ( typeof(console) == 'object' ) {
    console.log( 'script loaded' );
    console.log( an_array, an_object, some_string );
}
```

## 摘要

如果您要从本章中记住一件事，那应该是：在向 WordPress 页面添加 JavaScript 时，应始终使用适当的 wp_enqueue_script() 调用来定位您需要脚本的位置。

本章还应该向您展示的另一件事是，向 WordPress 添加 Ajax 相当容易，这要归功于专用操作 wp_ajax_ 和 wp_ajax_nopriv_。此处唯一的困难将是掌握 JavaScript 和出色的 jQuery 库。

## 13

## Cron

### 本章内容

- 了解 cron
- 管理计划和单次事件
- 取消计划的 cron 事件
- 查看所有计划的 cron 作业
- 在 cron 中创建自定义间隔
- 创建实际用例

按计划执行某些函数是 WordPress API 的关键功能。在本章中，您将学习如何在 cron 中安排事件、取消安排事件以及设置自定义 cron 计划间隔。您还将使用 cron 创建更高级、实用的示例插件。

## 什么是 cron？

Cron 是 WordPress 处理计划事件的方式。术语 cron 来源于 UNIX 中的基于时间的作业调度程序。WordPress 将 cron 用于各种核心功能。这些计划作业包括检查 WordPress 新版本、检查插件和主题更新以及发布计划文章。

## 如何执行 cron？

关于 WordPress 中 cron 的一个常见误解是 cron 始终在运行，寻找要执行的任务。这实际上并不正确。当您的网站上的前端或管理页面加载时，会运行 cron。每次请求页面时，WordPress 都会检查是否有要运行的 cron 作业。无论来自访问者还是搜索引擎机器人，对您网站的任何访问都可以触发 cron。





这也是 cron 的一个注意事项。因为 cron 在页面加载时运行，所以不是 100% 精确。如果你有一个定于午夜运行的计划 cron 作业，但你的网站流量不足，该计划作业可能要到凌晨 12:30 或更晚才会运行，因为那时没有人访问你的网站。

## 计划 cron 事件

WordPress 中可以计划两种类型的 cron 事件：单次和重复。重复事件是按计划运行并具有固定重复时间的 cron 作业，它将在该时间再次运行。单次事件只运行一次，除非重新计划，否则永远不会再次运行。

### 计划重复事件

使用 cron 计划执行事件时，你实际上是从创建自定义操作钩子开始的。该钩子将注册到 cron 调度器中，以便在计划时间执行。当操作钩子运行时，它将触发你在钩子中设置的自定义函数并处理该函数中的任何代码。

要在 WordPress 中计划事件，请使用 wp_schedule_event() 函数。

```php
<?php wp_schedule_event( timestamp, recurrence, hook, args ); ?>
```

该函数接受以下参数：

- timestamp — 你希望事件发生的时间
- recurrence — 事件应重复的频率
- hook — 要执行的操作钩子名称
- args — 要传递给钩子回调函数的参数

现在构建一个简单的示例插件来演示 cron 计划任务的强大功能。与大多数插件一样，你创建一个设置菜单选项和页面。

```php
<?php
add_action( 'admin_menu', 'boj_cron_menu' );

function boj_cron_menu() {
    //create cron example settings page
    add_options_page( 'Cron Example Settings', 'Cron Settings',
    'manage_options', 'boj-cron', 'boj_cron_settings' );
}
?>
```

在此示例中，当用户首次访问你的设置页面时，你会计划 cron 事件。你可以以多种不同的方式计划 cron 事件，例如在插件激活时或当用户启用特定选项值时，但对于此示例，设置页面完全可以正常工作。

接下来，你创建一个自定义操作钩子和函数，以便在 cron 运行计划任务时执行。

```php
add_action( 'boj_cron_hook', 'boj_cron_email_reminder' );

function boj_cron_email_reminder() {
    //send scheduled email
    wp_mail( 'you@example.com', 'Elm St. Reminder',
        'Don’t fall asleep!' );
}
?>
```

如你所见，你首先创建一个名为 boj_cron_hook 的自定义操作钩子。当该钩子被调用时，它将执行你的自定义 boj_email_reminder() 函数。这就是 cron 计划作业运行时执行的函数。此示例使用 wp_mail() 函数发送电子邮件，以确保你保持清醒！

现在创建自定义 boj_cron_settings() 函数以显示你的设置页面并计划 cron 作业。

```php
function boj_cron_settings() {
    //verify event has not been scheduled
    if ( !wp_next_scheduled( 'boj_cron_hook' ) ) {
        //schedule the event to run hourly
        wp_schedule_event( time(), 'hourly', 'boj_cron_hook' );
    }
}
?>
```

首先，使用 wp_next_scheduled() 函数验证你的 cron 作业是否已经计划过。该函数返回 cron 事件的时间戳，如果该事件不存在，则返回 false。

验证 cron 作业未被计划后，就可以计划它了！你使用 wp_schedule_event() 函数来完成此操作。第一个参数是当前时间。第二个参数是该任务应运行的重复周期。默认情况下，WordPress 有三个重复设置：hourly、daily 和 twicedaily。在此示例中，你将任务设置为每小时运行一次。你发送的最后一个参数是 cron 作业运行时要执行的操作钩子名称。这设置为你之前创建的自定义操作钩子：boj_cron_hook。

你已在 WordPress 中成功创建计划 cron 作业！WordPress 将每小时自动发送一封电子邮件，提醒你保持清醒。

现在查看完整的插件源代码：

![](img/faa0d738571cb7845db4182d73d9a51c_399_0.png)

```php
<?php
/**
Plugin Name: Cron Example Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin demonstrating Cron in WordPress
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/
add_action( 'admin_menu', 'boj_cron_menu' );
function boj_cron_menu() {
//create cron example settings page
add_options_page( 'Cron Example Settings', 'Cron Settings',
'manage_options', 'boj-cron', 'boj_cron_settings' );
}
add_action('boj_cron_hook', 'boj_cron_email_reminder');
function boj_cron_email_reminder() {
//send scheduled email
wp_mail( 'you@example.com', 'Elm St. Reminder',
'Don\'t fall asleep!' );
}
function boj_cron_settings() {
//verify event has not been scheduled
if ( !wp_next_scheduled( 'boj_cron_hook' ) ) {
//schedule the event to run hourly
wp_schedule_event( time(), 'hourly', 'boj_cron_hook' );
}
}
?>
```

代码片段 boj-cron.php

### 计划单次事件

通常，cron 中计划的事件是重复的，但可能有时你想在 cron 中计划单次事件。这意味着该事件将只运行一次，且不会再次计划运行。要计划单次事件，请使用 wp_schedule_single_event() 函数：

```php
<?php wp_schedule_single_event( timestamp, hook, args ); ?>
```

该函数接受以下参数：

- timestamp — 你希望事件运行的时间
- hook — 要执行的操作钩子名称
- args — 要传递给钩子回调函数的参数

现在看一个工作示例。与之前一样，首先添加一个链接到你的设置页面的菜单项。

```php
<?php
//create the plugin menu
add_action( 'admin_menu', 'boj_cron_single_menu' );

function boj_cron_single_menu() {
    //create cron example settings page
    add_options_page( 'Cron Settings', 'Cron Settings',
        'manage_options', 'boj-single-cron', 'boj_cron_single_settings' );
}
?>
```

接下来创建将计划单次事件运行的设置页面。

```php
<?php function boj_cron_single_settings() {
    //verify event has not been scheduled
    if ( !wp_next_scheduled( 'boj_single_cron_hook' ) ) {
        //schedule the event to in one hour
        wp_schedule_single_event( time()+3600,
            'boj_single_cron_hook' );
    }
}
?>
```

使用 wp_schedule_single_event() 函数，你将执行时间设置为 time() + 3600，即 cron 事件计划时间后的整整一小时。第二个参数 boj_single_cron_hook 是 cron 作业将执行的自定义钩子。现在创建该钩子。

```php
<?php
//create the custom hook for cron scheduling
add_action( 'boj_single_cron_hook',
'boj_cron_single_email_reminder' );

function boj_cron_single_email_reminder () {
    //send scheduled email
    wp_mail( 'you@example.com', 'Reminder', 'You have a meeting' );
}
?>
```

现在查看完整的插件源代码。

![](img/faa0d738571cb7845db4182d73d9a51c_401_0.png)

```php
<?php
/*
Plugin Name: Schedule Single Event Cron
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: schedules a single event to run in cron
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/
//create the plugin menu
add_action( 'admin_menu', 'boj_cron_single_menu' );

function boj_cron_single_menu() {
    //create cron example settings page
    add_options_page( 'Cron Example Settings', 'Cron Settings',
    'manage_options', 'boj-single-cron', 'boj_cron_single_settings' );
}

//create the custom hook for cron scheduling
add_action( "boj_single_cron_hook",
'boj_cron_single_email_reminder' );

function boj_cron_single_email_reminder () {
    //send scheduled email
    wp_mail( 'you@example.com', 'Reminder', 'You have a meeting' );
}

function boj_cron_single_settings() {
    //verify event has not been scheduled
    if ( !wp_next_scheduled( 'boj_single_cron_hook' ) ) {
    //schedule the event to in one hour
```





```php
wp_schedule_single_event( time()+3600,
    'boj_single_cron_hook' );
}
}
?>
```

代码片段 boj-single-event.php

> 调度单次 cron 事件时，无需对其取消调度。cron 事件运行一次并在完成后自行取消调度。

## 取消调度事件

在 WordPress 中调度 cron 作业时，它会存储在 wp_options 表中。这意味着仅仅停用调度该作业的插件，不会移除或取消调度该计划作业。如果在未正确取消调度 cron 作业的情况下停用插件，WordPress 将无法执行计划作业，因为插件代码将不再可用。但是，已调度的 cron 作业仍会被存储，WordPress 会尝试按设定的计划执行它。

要正确取消调度 cron 事件，请使用 wp_unschedule_event() 函数。

```php
<?php wp_unschedule_event( timestamp, hook, args ); ?>
```

该函数接受以下参数：

- timestamp — 下一次运行的时间
- hook — 要取消调度的动作钩子
- args — 传递给钩子回调函数的参数

现在取消调度您之前调度的 cron 作业。

```php
<?php
//get time of next scheduled run
$timestamp = wp_next_scheduled( 'boj_cron_hook' );

//unschedule custom action hook
wp_unschedule_event( $timestamp, 'boj_cron_hook' );
?>
```

首先，使用 wp_next_scheduled() 函数确定计划钩子下一次发生的确切时间。确定下一次计划时间后，使用 wp_unschedule_event() 取消调度 cron 作业。所需的只有两个参数：时间和与计划作业关联的自定义钩子。执行此函数后，计划的 cron 作业将在 WordPress 中取消调度，不再执行。

## 指定您自己的 Cron 间隔

如前所述，WordPress 默认有三个重复值：每小时、每天两次和每天一次。WordPress 使创建自定义重复设置以用于调度 cron 作业变得容易。要创建自定义重复，请使用 cron_schedules 过滤器钩子。现在为每周计划作业创建一个重复选项。

```php
<?php
add_filter( 'cron_schedules', 'boj_cron_add_weekly' );

function boj_cron_add_weekly( $schedules ) {
    //create a 'weekly' recurrence schedule option
    $schedules['weekly'] = array(
        'interval' => 604800,
        'display' => 'Once Weekly',
    );

    return $schedules;
}
?>
```

第一步是调用 add_filter() 函数以执行 cron_schedules 过滤器钩子。该过滤器会执行您的自定义函数 boj_cron_add_weekly()。请注意，变量 $schedules 作为参数传递给您的自定义函数。该变量将 WordPress 中的所有重复计划存储为数组。要创建新计划，您需要向此数组添加一个值。

首先，通过设置 $schedules['weekly'] = array() 将重复定义为 weekly。接下来，为新计划设置两个值：interval 和 display。interval 值是 cron 作业应运行的秒数。在此示例中，使用 604800，即一周的秒数。display 值是新重复的友好显示名称。

自定义计划的最后一步是从函数返回 $schedules 值。现在您已在 cron 中定义了自定义重复值。调度 cron 事件时，可以轻松使用此新重复值：

```php
<?php wp_schedule_event( time(), 'weekly', 'boj_cron_hook' ); ?>
```

## 查看已调度的 Cron 事件

使用 cron 作业时，查看 WordPress 中确切调度了哪些作业非常有用。没有内置方法来查看这些事件，因此请创建一个插件来查看 WordPress 中调度的所有 cron 作业。

首先，为插件页面创建一个新菜单。

```php
<?php
add_action( 'admin_menu', 'boj_view_cron_menu' );

function boj_view_cron_menu() {

    //create view cron jobs settings page
    add_options_page( 'View Cron Jobs', 'View Cron Jobs',
    'manage_options', 'boj-view-cron', 'boj_view_cron_settings' );
}
?>
```

接下来，创建 `boj_view_cron_settings()` 函数以显示已调度的 cron 作业：

```php
<?php
function boj_view_cron_settings() {
$cron = _get_cron_array();
$schedules = wp_get_schedules();
$date_format = 'M j, Y G:i';
}
```

首先，将变量 `$cron` 设置为 `_get_cron_array()` 的值。该函数将所有已调度的 cron 作业存储在数组中。接下来，将 `$schedules` 设置为 `wp_get_schedules()` 函数的值。该函数存储所有可用的已注册 cron 重复选项。最后设置的变量是 `$date_format`，您将使用它稍后格式化 cron 运行日期和时间。

现在是时候创建表格以以友好且熟悉的格式显示已调度的 cron 作业了。

```html
<div class="wrap" id="cron-gui">
<h2 class="Events Scheduled" id="cron-gui">
</h2>
<table class="widefat fixed">
<thead>
<tr>
<th scope="col">Next Run (GMT/UTC)</th>
<th scope="col">Schedule</th>
<th scope="col">Hook Name</th>
</tr>
</thead>
<tbody>
```

该表包含三列数据：下一次运行、计划和钩子名称。现在是有趣的部分：是时候遍历已调度的 cron 作业并在表格中显示它们了。

```php
<?php foreach ( $cron as $timestamp => $cronhooks ) { ?>
<?php foreach ( (array) $cronhooks as $hook => $events ) { ?>
<?php foreach ( (array) $events as $event ) { ?>
<tr>
<td>
<?php echo date_i18n( $date_format,
wp_next_scheduled( $hook ) ); ?>
</td>
<td>
<?php
if ( $schedules[ $event->schedule ] ) {
echo $schedules[ $event->schedule ]['display'] ; }
else {
?>One-time<?php
}
?>
</td>
<td><?php echo $hook; ?></td>
</tr>
<?php } ?>
<?php } ?>
<?php } ?>
</tbody>
</table>
</div>
<?php
}
?>
```

这看起来可能有点令人不知所措，但实际上非常简单直接。代码遍历 $cron 变量，该变量存储来自 _get_cron_array() 的数组值，提取每个数组元素所需的数据。

要显示下一次计划运行时间，请使用 WordPress 函数 date_i18n()。该函数根据设置的时间戳将日期转换为本地化格式。此示例中的时间戳是在先前设置的 $date_format 中设置的，以按“月 日，年 @ 时间”的格式显示日期。要获取要格式化的时间，请使用 wp_next_scheduled() 函数。

接下来，从 $schedules 变量显示计划。如果事件是重复的，则显示重复值。如果事件未设置重复，则显示“一次性”。显示的最后一条信息是计划执行的钩子名称。

![](img/faa0d738571cb7845db4182d73d9a51c_405_0.png)

图 13-1

现在查看插件设置页面时，WordPress 中的所有已调度 cron 作业都将显示其下一次计划运行时间、重复和正在执行的钩子，如图 13-1 所示。

现在查看完整的插件源代码：

![](img/faa0d738571cb7845db4182d73d9a51c_405_1.png)

```php
<?php
/**
Plugin Name: View Cron Jobs Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin demonstrating Cron in WordPress
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/
add_action( 'admin_menu', 'boj_view_cron_menu' );
function boj_view_cron_menu() {
//create view cron jobs settings page
    add_options_page( 'View Cron Jobs', 'View Cron Jobs',
    'manage_options', 'boj-view-cron', 'boj_view_cron_settings' );
}

function boj_view_cron_settings() {
    $cron = _get_cron_array();
    $schedules = wp_get_schedules();
    $date_format = 'M j, Y @ G:i';
    ?>
    <div class="wrap" id="cron-gui">
    <h2>Cron Events Schedules</h2>
    <table class="widefat fixed">
    <thead>
    <tr>
    <th scope="col">Next Run (GMT/UTC)</th>
    <th scope="col">Schedule</th>
    <th scope="col">Hook Name</th>
    </tr>
    </thead>
    <tbody>
    <?php foreach ( $cron as $timestamp => $cronhooks ) { ?>
    <?php foreach ( (array) $cronhooks as $hook => $events ) { ?>
    <?php foreach ( (array) $events as $event ) { ?>
    <tr>
    <td>
    <?php echo date_i18n( $date_format,
    wp_next_scheduled( $hook ) ); ?>
    </td>
    <td>
    <?php
    if ( $event[ 'schedule' ] ) {
    echo $schedules[
    $event[ 'schedule' ] ][ 'display' ];
    } else { ?>
    One-time<?php
    } ?>
    </td>
    <td><?php echo $hook; ?></td>
    </tr>
    <?php } ?> <?php } ?> <?php } ?>
    </tbody>
    </table>
    </div>
    <?php
}
?>
```





## TRUE CRON

如前所述，WordPress cron 并非“真” cron，因为它基于页面请求运行，而非真正的定时间隔。不过，你可以设置真 cron 并禁用 WordPress 页面请求 cron。

设置真 cron 的第一步是向 wp-config.php 文件添加以下代码行，以在 WordPress 中禁用 cron。

```
define( 'DISABLE_WP_CRON', true );
```

这将禁用 WordPress 加载 wp-cron.php 以查找要执行的 cron 任务。既然你已在 WordPress 中禁用 cron，就需要设置其他方法来执行 cron。

常用方法是使用 wget 按计划加载 wp-cron.php。如果你的服务器基于 Linux，cron 已经存在，可使用 crontab 命令进行调度。如果你的服务器基于 Windows，可以安装 wget 并创建计划任务来执行它。wget 命令的工作方式如下：

```
wget http://www.example.com/wp-cron.php
```

当 wget 请求 wp-cron.php 时，WordPress 会查找所有计划的 cron 任务并按需执行。在服务器上设置真 cron 可保证你的 cron 任务将完美按计划运行，不出任何差错。

## PRACTICAL USE

## 实际用法

既然你了解 cron 的工作原理，请查看一些更高级的 cron 示例插件。

### Deleting Post Revisions Weekly

### 每周删除文章修订版

每次保存文章或页面时，文章修订版都会保存在数据库中。这会迅速增大数据库的体积，因此应偶尔清理。在本示例中，你将创建一个插件，安排每周运行的 cron 任务，删除数据库中超过 30 天的所有文章修订版。

首先，创建 cron 任务每周运行的自定义动作钩子。

```
<?php
// Create the custom hook for cron scheduling
add_action( 'boj_del_rev_cron_hook', 'boj_cron_rev_delete' );

function boj_cron_rev_delete() {
    global $wpdb;

    $sql = "DELETE a,b,c
            FROM $wpdb->posts a
            LEFT JOIN $wpdb->term_relationships b ON (a.ID = b.object_id)
            LEFT JOIN $wpdb->postmeta c ON (a.ID = c.post_id)
            WHERE a.post_type = 'revision'
            AND DATEDIFF( now(), a.post_modified ) > 30 ";

//execute query to delete all post revisions and meta data
$wpdb->query( $wpdb->prepare( $sql ) );

}
?>
```

动作钩子 boj_del_rev_cron_hook 会触发自定义函数 boj_cron_rev_delete()。首先，必须将 $wpdb 定义为全局变量，以便 wpdb 类可用于与 WordPress 数据库交互。接下来，生成删除超过 30 天的文章修订版的查询。

$sql 变量存储要执行的查询。如你所见，该查询将 posts 表与 term_relationships 和 postmeta 表连接。这样可确保不仅删除文章修订版，还删除该修订版的任何文章元数据。

最后，使用 $wpdb->query() 和 prepare() 函数执行查询。prepare 函数是 wpdb 类中最重要的函数之一。该函数用于转义传递给 SQL 查询的变量。尽管本插件中的查询没有用户定义的变量，但在运行数据库查询时始终使用 prepare() 函数是最佳实践。

既然删除文章修订版函数已构建完成，是时候添加设置来启用计划任务了。本插件将使用第 7 章“插件设置”中介绍的 Settings API，向 WordPress 的常规设置页面添加一个复选框选项。

```
<?php
add_action( 'admin_init', 'boj_cron_rev_admin_init' );

function boj_cron_rev_admin_init(){

//register the options in the Settings API
register_setting(
	'general',
	'boj_cron_rev_options'
);

//register the field in the Settings API
add_settings_field(
	'boj_cron_rev_field',
	'Delete post revisions weekly?',
	'boj_cron_rev_setting_input',
	'general',
	'default'
);

//load the option value
$options = get_option( 'boj_cron_rev_options' );
$boj_del_rev = $options['boj_del_rev'];

// if the option is enabled and not already
// scheduled lets schedule it
if ( $boj_del_rev == "on" &&
!wp_next_scheduled( 'boj_del_rev_cron_hook' ) ) {
//schedule the event to run hourly
wp_schedule_event( time(), 'weekly',
'boj_del_rev_cron_hook' );
// if the option is NOT enabled and scheduled lets unschedule it
} elseif ( $boj_del_rev != 'on' &&
wp_next_scheduled( 'boj_del_rev_cron_hook' ) ) {
//get time of next scheduled run
$timestamp = wp_next_scheduled( 'boj_del_rev_cron_hook' );
//unschedule custom action hook
wp_unschedule_event( $timestamp, 'boj_del_rev_cron_hook' );
}
}
?>
```

使用 admin_init 动作钩子执行自定义 boj_cron_rev_admin_init() 函数。要注册插件选项，请使用 register_setting() 和 add_settings_field() Settings API 函数。代码注册了 boj_cron_rev_options 选项。该选项用于存储插件的唯一选项值，即计划任务是否启用。添加设置字段时，回调函数设置为 boj_cron_rev_setting_input()。

代码的第二部分确定插件是否启用了该选项。使用 get_option() 加载选项值并将其存储在 $boj_del_rev 变量中。如果选项已启用，它会检查任务是否已计划，如果未计划则进行计划。如果选项已禁用，它会检查任务是否已取消计划，如果未取消则取消计划。

接下来，创建 boj_cron_rev_setting_input() 函数以显示选项复选框。

```
<?php
function boj_cron_rev_setting_input() {
// load the 'boj_del_rev' option from the database
$options = get_option( 'boj_cron_rev_options' );
$boj_del_rev = $options[ 'boj_del_rev' ];
// display the option checkbox
echo '<input id="boj_del_rev"
name="boj_cron_rev_options[boj_del_rev]"
type="checkbox" '. checked( $boj_del_rev, "on", false ). ' />';
}
?>
```

与之前一样，使用 get_option() 加载选项值。这将用于确定复选框是否被选中。然后显示 HTML 复选框字段。使用 checked 函数比较 $boj_del_rev 变量和 'on'。如果匹配，则选项已启用且应被选中。复选框选项现在将显示在常规设置页面上，如图 13-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_410_0.png)

### FIGURE 13-2

### 图 13-2

插件的最后一部分是为 cron 创建每周重复过滤器。这使插件能够每周删除一次文章修订版。

```
<?php
//register a weekly recurrence
add_filter( 'cron_schedules', 'boj_cron_add_weekly' );

function boj_cron_add_weekly( $schedules ) {
    //create a 'weekly' recurrence schedule
    $schedules['weekly'] = array(
        'interval' => 604800,
        'display' => 'Once Weekly'
    );

    return $schedules;
}
?>
```

你的 cron 任务可以将 weekly 用作重复设置。就这样！你现在拥有一个功能齐全的插件，可以每周自动删除所有超过 30 天的文章修订版。现在查看完整的插件代码：

![](img/faa0d738571cb7845db4182d73d9a51c_410_1.png)

```
<?php
/*
Plugin Name: Delete Post Revisions Weekly
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: Deletes post revisions older than 30 days once a week
Version: 1.0
Author: Brad Williams
Author URI: http://www.wrox.com
License: GPLv2
*/

//create the custom hook for cron scheduling
add_action( 'boj_del_rev_cron_hook', 'boj_cron_rev_delete' );

function boj_cron_rev_delete() {
    global $wpdb;

    $sql = " DELETE a,b,c
        FROM $wpdb->posts a
        LEFT JOIN $wpdb->term_relationships b
        ON ( a.ID = b.object_id )
        LEFT JOIN $wpdb->postmeta c
        ON ( a.ID = c.post_id )
        WHERE a.post_type = 'revision'
        AND DATEDIFF( now(), a.post_modified ) > 30 ";

//execute query to delete all post revisions and meta data
$wpdb->query( $wpdb->prepare( $sql ) );
}

add_action( 'admin_init', 'boj_cron_rev_admin_init' );
function boj_cron_rev_admin_init() {
	//register the options in the Settings API
	register_setting(
		'general',
		'boj_cron_rev_options'
	);

	//register the field in the Settings API
	add_settings_field(
		'boj_cron_rev_field',
		'Delete post revisions weekly?',
		'boj_cron_rev_setting_input',
		'general',
		'default'
	);

	//load the option value
	$options = get_option( 'boj_cron_rev_options' );
	$boj_del_rev = $options['boj_del_rev'];

	// if the option is enabled and
	// not already scheduled lets schedule it
	if ( $boj_del_rev == 'on' &&
	!wp_next_scheduled( 'boj_del_rev_cron_hook' ) ) {
		//schedule the event to run hourly
		wp_schedule_event( time(), 'weekly',
		'boj_del_rev_cron_hook' );
	}

	// if the option is NOT enabled and scheduled lets unschedule it
	} elseif ( $boj_del_rev != 'on' &&
	wp_next_scheduled( 'boj_del_rev_cron_hook' ) ) {
		//get time of next scheduled run
		$timestamp = wp_next_scheduled( 'boj_del_rev_cron_hook' );

		//unschedule custom action hook
		wp_unschedule_event( $timestamp, 'boj_del_rev_cron_hook' );
	}
}

function boj_cron_rev_setting_input() {
	// load the 'boj_del_rev' option from the database
```



```
Options = get_option( 'boj_cron_rev_options' );
$boj_del_rev = $options['boj_del_rev'];

//display the option checkbox
echo '<input id="boj_del_rev"
name="boj_cron_rev_options[boj_del_rev]"
type="checkbox" '. checked( $boj_del_rev, 'on', false ). ' />';
}

//register a weekly recurrence
add_filter( 'cron_schedules', 'boj_cron_add_weekly' );

function boj_cron_add_weekly( $schedules ) {
//create a 'weekly' recurrence schedule
$schedules['weekly'] = array(
'interval' => 604800,
'display' => 'Once Weekly'
);

return $schedules;
}

?>
```

代码片段 boj-delete-rev-cron.php

## 博客催促插件

现在创建一个插件，当过去三天内没有发布新文章时自动发送电子邮件。这可以作为创建新文章的实用提醒。

首先，先创建自定义动作钩子和函数：

```php
<?php
//create the custom hook for cron scheduling
add_action( 'boj_pester_cron_hook', 'boj_cron_pester_check' );

function boj_cron_pester_check() {
global $wpdb;

//retrieve latest published post date
$sql = "SELECT post_date FROM $wpdb->posts
WHERE post_status = 'publish' AND post_type = 'post'
ORDER BY post_date DESC LIMIT 1";
$latest_post_date = $wpdb->get_var( $wpdb->prepare( $sql ) );

if ( strtotime( $latest_post_date ) < strtotime( '-3 day' ) ) {
//post is older than 3 days

//populate email values
$email_to = 'you@example.com';
$email_subject = 'Blog Reminder';
$email_msg = 'Water your blog!
It\'s been three days or more since your last post!';

// send scheduled email
wp_mail( $email_to, $email_subject, $email_msg );
}
?>
```

`boj_cron_pester_check()` 函数由 cron 执行，可检查上次发布文章的时间。使用 `wpdb` 类的 `get_var()` 和 `prepare()` 函数来执行自定义查询并返回最后发布文章日期的单个值。

要比较日期，请使用 PHP `strtotime()` 函数。该函数接受日期或任何英文文本日期时间，并返回 UNIX 时间戳。这样可以轻松比较两个日期，因为它们现在采用相同格式。在前面的代码中，您正在将变量 `$latest_post_date` 与 3 天前（即 `-3 day`）的 UNIX 时间戳进行比较。在这种情况下，如果最新文章日期小于或等于 `-3 day` 的值，则该文章超过 3 天。最后一步是填充电子邮件变量并使用 `wp_mail()` 发送提醒电子邮件。

现在创建 `admin_init` 函数以注册插件选项并安排 cron 任务。

```php
<?php
add_action( 'admin_init', 'boj_cron_pester_init' );

function boj_cron_pester_init(){
    //register the options in the Settings API
    register_setting(
        'writing',
        'boj_cron_pester_options'
    );

    //register the field in the Settings API
    add_settings_field(
        'boj_cron_pester_field',
        'Enable Blog Pester?',
        'boj_cron_pester_setting',
        'writing',
        'default'
    );

    //load the option value
    $options = get_option( 'boj_cron_pester_options' );
    $boj_pester = $options['boj_pester'];

    // if the option is enabled and
    // not already scheduled lets schedule it
    if ( $boj_pester == 'on' &&
        !wp_next_scheduled( 'boj_pester_cron_hook' ) ) {
        //schedule the event to run hourly
        wp_schedule_event( time(), 'daily', 'boj_pester_cron_hook' );
        // if the option is NOT enabled and scheduled lets unschedule it
    } elseif ( $boj_pester != 'on' &&
        wp_next_scheduled( 'boj_pester_cron_hook' ) ) {
        //get time of next scheduled run
        $timestamp = wp_next_scheduled( 'boj_pester_cron_hook' );
        //unschedule custom action hook
        wp_unschedule_event( $timestamp, 'boj_pester_cron_hook' );
    }
}
?>
```

该插件使用 Settings API 将选项添加到“写作设置”页面，如图 13-3 所示。启用博客催促选项会安排 cron 任务每天运行。这意味着如果过去 3 天内没有发布新博客文章，则每天会发送一封电子邮件，直到发布新博客文章为止。

![](img/faa0d738571cb7845db4182d73d9a51c_414_0.png)

### 图 13-3

插件的最后一步是创建复选框表单字段以启用或禁用催促电子邮件。

```php
<?php
function boj_cron_pester_setting() {
    // load the 'boj_pester' option from the database
    $options = get_option( 'boj_cron_pester_options' );
    $boj_pester = $options['boj_pester'];
    //display the option checkbox
    echo "<input id='boj_pester'
    name='boj_cron_pester_options[boj_pester]'
    type='checkbox' ". checked( $boj_pester, 'on', false ) . " />";
}
?>
```

与之前一样，使用 `get_option()` 函数检索催促设置值。还要使用 `checked` 函数来确定选项是否已启用。

现在查看完整的博客催促插件源代码。

```php
<?php
/**
Plugin Name: Blog Pester Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: Sends an email after 3 days with no new posts
Version: 1.0
Author: Richard Williams
Author URI: http://wrox.com
License: GPLv2
*/
//create our custom hook for cron scheduling
add_action( 'boj_pester_cron_hook', 'boj_cron_pester_check' );

function boj_cron_pester_check() {
    global $wpdb;

    //retrieve latest published post date
    $sql = "SELECT post_date FROM $wpdb->posts
    WHERE post_status = 'publish' AND post_type = 'post'
    ORDER BY post_date DESC LIMIT 1";
    $latest_post_date = $wpdb->get_var( $wpdb->prepare( $sql ) );

    if ( strtotime( $latest_post_date ) < strtotime( '-3 day' ) ) {
        //post is older than 3 days

        //populate email values
        $email_to = 'you@example.com';
        $email_subject = 'Blog Reminder';
        $email_msg = 'Water your blog! It\'s been three days or more since your last post';

        //send scheduled email
        wp_mail( $email_to, $email_subject, $email_msg );
    }
}

add_action( 'admin_init', 'boj_cron_pester_init' );

function boj_cron_pester_init() {
    //register the options in the Settings API
    register_setting(
        'writing',
        'boj_cron_pester_options'
    );

    //register the field in the Settings API
    add_settings_field(
        'boj_cron_pester_field',
        'Enable Blog Pester?',
        'boj_cron_pester_setting',
        'writing',
        'default'
    );
    //load the option value
    $options = get_option( 'boj_cron_pester_options' );
    $boj_pester = $options['boj_pester'];

    // if the option is enabled and
    // not already scheduled lets schedule it
    if ( $boj_pester == 'on' &&
    !wp_next_scheduled( 'boj_pester_cron_hook' ) ) {

    //schedule the event to run hourly
    wp_schedule_event( time(), 'daily', 'boj_pester_cron_hook' );

    // if the option is NOT enabled and scheduled lets unschedule it
    elseif ( $boj_pester != 'on' &&
    wp_next_scheduled( 'boj_pester_cron_hook' ) ) {
    //get time of next scheduled run
    $timestamp = wp_next_scheduled( 'boj_pester_cron_hook' );

    //unschedule custom action hook
    wp_unschedule_event( $timestamp, 'boj_pester_cron_hook' );
    }
}

function boj_cron_pester_setting() {

// load the 'boj_pester' option from the database
$options = get_option( 'boj_cron_pester_options' );
$boj_pester = $options['boj_pester'];

//display the options checkbox
echo "<input id='boj_pester'
name='boj_cron_pester_options[boj_pester]'
type='checkbox' ". checked( $boj_pester, 'on', false ) . " />";

}
?>
```

## 删除评论插件

作为最后一个示例，创建一个带有多个选项的 cron 插件。此插件可以删除超过设定天数的垃圾评论和待审核评论。例如，您可以删除所有超过 15 天的垃圾评论。

首先，创建 `admin_init` 函数以注册插件设置并安排 cron 任务。

```php
<?php
add_action( 'admin_init', 'boj_cron_comment_init' );

function boj_cron_comment_init(){
    //register the options in the Settings API
    register_setting(
        'discussion',
        'boj_cron_comment_options'
    );

    //register the select field in the Settings API
    add_settings_field(
        'boj_cron_comment_type_field',
        'Delete Comments Older Than',
        'boj_cron_comment_type',
        'discussion',
        'default'
    );

    //register the text field in the Settings API
    add_settings_field(
        'boj_cron_days_old_field',
        'Delete Comments Older Than',
        'boj_cron_days_old',
        'discussion',
        'default'
    );

    //Load the option value
    $options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $options['boj_comments'];

    // if the option is enabled and
    // not already scheduled lets schedule it
    if ( $boj_comments &&
        !wp_next_scheduled( 'boj_comment_cron_hook' ) ) {

        //schedule the event to run daily
        wp_schedule_event( time(), 'daily',
            'boj_comment_cron_hook' );
    }

    // if the option is NOT enabled and scheduled lets unschedule it
    elseif ( !$boj_comments &&
        wp_next_scheduled( 'boj_comment_cron_hook' ) ) {
        //get time of next scheduled run
        $timestamp = wp_next_scheduled( 'boj_comment_cron_hook' );

        //unschedule custom action hook
```



wp_unschedule_event( $timestamp, 'boj_comment_cron_hook' );

})

?>
```

此插件在 WordPress 的讨论设置页面中添加了两个设置字段，如图 13-4 所示。第一个字段是一个选择表单字段，用于设置要删除的评论类型。第二个字段是一个文本表单字段，用于设置评论在被删除前应有多旧。

![](img/faa0d738571cb7845db4182d73d9a51c_418_0.png)

```php
<?php
function boj_cron_comment_type() {
    // load the 'boj_comments' option from the database
    $options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $options['boj_comments'];

    //display the option select field
    echo '<select name="boj_cron_comment_options[boj_comments]">'; 
    echo '<option value="" ' .
    selected( $boj_comments, '', false ) . '>None</option>';
    echo '<option value="spam" ' .
    selected( $boj_comments, 'spam', false ) .
    '>Spam Comments</option>';
    echo '<option value="moderated" ' .
    selected( $boj_comments, 'moderated', false ) .
    '>Moderated Comments</option>';
    echo '<option value="both" ' .
    selected( $boj_comments, 'both', false ) . '>Both</option>';
    echo '</select>';
}
?>
```

第一个表单字段是选择字段。使用 selected() 函数将 WordPress 中保存的选项值与选项值进行比较，如果相同，则将选项值设置为选中。下一个字段是文本表单字段。

```php
<?php
function boj_cron_days_old() {
    // load the 'boj_days_old' option from the database
    $options = get_option( 'boj_cron_comment_options' );
    $boj_days_old = ( $options['boj_days_old'] ) ?
    absint( $options['boj_days_old'] ) : 30;

    //display the option text field
    echo '<input type="text"
    name="boj_cron_comment_options[boj_days_old]"
    value="' . esc_attr( $boj_days_old ) . '" size="3" /> Days';
}
?>
```

要设置 $boj_days_old 变量，请使用 PHP 三元运算符。如果值存在，则将使用该值；如果不存在值（即插件刚刚安装），则将使用默认值 30。

设置字段已就位后，您需要创建自定义动作钩子和函数来删除评论。

```php
<?php
//create the custom hook for cron scheduling
add_action( 'boj_comment_cron_hook', 'boj_cron_delete_comments' );

function boj_cron_delete_comments() {
    global $wpdb;

    $options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $options['boj_comments'];
    $boj_days_old = ( $options['boj_days_old'] ) ?
    $options['boj_days_old'] : 30;

    //verify option is enabled
    if ( $boj_comments ) {

    if ( $boj_comments == "spam" ) {
    $boj_comment_status = "spam";
    } elseif ( $boj_comments == "moderated" ) {
    $boj_comment_status = "0";
    }

    $sql = " DELETE FROM $wpdb->comments
    WHERE ( comment_approved = '$boj_comment_status' )
    AND DATEDIFF( now(), comment_date ) > %d ";

    if ( $boj_comments == "both" ) {
    $sql = " DELETE FROM $wpdb->comments
    WHERE ( comment_approved = 'spam'
    OR comment_approved = '0' )
    AND DATEDIFF( now(), comment_date ) > %d ";
    }

    $wpdb->query( $wpdb->prepare( $sql, $boj_days_old ) );
    }
}
?>
```

首先，插件将两个选项值加载到两个变量中：$boj_comments 和 $boj_days_old。如果变量 $boj_comments 具有值，则表示用户已启用插件设置。接下来，您需要根据用户保存的设置构建删除评论的查询。该查询还使用 DATEDIFF MySQL 函数来验证评论是否早于用户设置的天数。查询生成后，将使用 wpdb 类的 query() 和 prepare() 函数执行。

配置后，您可以轻松设置要删除哪些评论以及它们必须有多旧才会被删除。cron 任务已安排每天运行以检查要删除的评论。

现在查看完整的插件代码。

![](img/faa0d738571cb7845db4182d73d9a51c_420_0.png)

```php
<?php
/*
Plugin Name: Delete Comments on a Schedule
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: Deletes spam and moderated comments older than days set
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/

//create the custom hook for cron scheduling
add_action( 'boj_comment_cron_hook', 'boj_cron_delete_comments' );

function boj_cron_delete_comments() {
	global $wpdb;

	$options = get_option( 'boj_cron_comment_options' );
	$boj_comments = $options['boj_comments'];
	$boj_days_old = ( $options['boj_days_old'] ) ?
	absint( $options['boj_days_old'] ) : 30;

	//verify option is enabled
	if ( $boj_comments ) {

		if ( $boj_comments == "spam" ) {
			$boj_comment_status = 'spam';
		} elseif ( $boj_comments == "moderated" ) {
			$boj_comment_status = '0';
		}

		$sql = " DELETE FROM $wpdb->comments
		WHERE ( comment_approved = '$boj_comment_status' )
		AND DATEDIFF( now(), comment_date ) > %d ";

		if ( $boj_comments == "both" ) {
			$sql = " DELETE FROM $wpdb->comments
			WHERE ( comment_approved = 'spam'
			OR comment_approved = '0' )
			AND DATEDIFF( now(), comment_date ) > %d ";
		}
		$wpdb->query( $wpdb->prepare( $sql, $boj_days_old ) );
	}
}
add_action( 'admin_init', 'boj_cron_comment_init' );
function boj_cron_comment_init(){
    //register the options in the Settings API
    register_setting(
        'discussion',
        'boj_cron_comment_options'
    );
    //register the select field in the Settings API
    add_settings_field(
        'boj_cron_comment_type_field',
        'Select Comments to Delete',
        'boj_cron_comment_type',
        'discussion',
        'default'
    );
    //register the text field in the Settings API
    add_settings_field(
        'boj_days_old_field',
        'Delete Comments Older Than',
        'boj_cron_days_old',
        'discussion',
        'default'
    );
    //load the option value
    $Options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $Options['boj_comments'];
    // if the option is enabled and
    // not already scheduled lets schedule it
    if ( !$boj_comments &&
        !wp_next_scheduled( 'boj_comment_cron_hook' ) ) {
        //schedule the event to run daily
        wp_schedule_event( time(), 'daily', 'boj_comment_cron_hook' );
    } elseif ( $boj_comments &&
        !wp_next_scheduled( 'boj_comment_cron_hook' ) ) {
        //get time of next scheduled run
        $timestamp = wp_next_scheduled( 'boj_comment_cron_hook' );
        //unschedule custom action hook
        wp_unschedule_event( $timestamp, 'boj_comment_cron_hook' );
    }
}

function boj_cron_comment_type() {
    // load the 'boj_comments' option from the database
    $Options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $Options['boj_comments'];

    //display the option select field
    echo '<select name="boj_cron_comment_options[boj_comments]">';
    echo '<option value="" .
        selected( $boj_comments, '', false ) . '>None</option>';
    echo '<option value="spam" .
        selected( $boj_comments, 'spam', false ) .
        '>Spam Comments</option>';
    echo '<option value="moderated" .
        selected( $boj_comments, 'moderated', false ) .
        '>Moderated Comments</option>';
    echo '<option value="both" .
        selected( $boj_comments, 'both', false ) . '>Both</option>';
    echo '</select>';
}

function boj_cron_days_old() {
    // load the 'boj_days_old' option from the database
    $Options = get_option( 'boj_cron_comment_options' );
    $boj_days_old = ( $Options['boj_days_old'] ) ?
        absint( $Options['boj_days_old'] ) : 30;

    //display the option text field
    echo '<input type="text"
        name="boj_cron_comment_options[boj_days_old]"
        value="' . esc_attr( $boj_days_old ) . '" size="3" /> Days';
}
?>

代码片段 boj-delete-comments.php

## 摘要

cron 是一个强大的工具，为插件开发者打开了许多有趣的可能性。
了解 cron 的工作原理，并优化 cron 使其正常工作，可以为您的插件提供更高级的功能集，并帮助您的插件迈向更高水平！





## 14

## 重写 API

### 本章内容

- 理解 URL 重写的概念
- 在插件中创建重写规则
- 创建完整的新永久链接结构
- 将非 WordPress 页面与相同的 URL 布局集成
- 生成自定义 Feed

重写 API 常被认为是 WordPress 中最棘手的领域之一，并且无疑是 Web 上文档最少的领域之一。本章首先介绍 URL 重写的背景信息，然后解释如何在 WordPress 中实现，最后展示可以利用重写 API 的真实客户场景。

### 为何重写 URL

动态网站使用从查询字符串参数生成内容的 URL。这些 URL 通常被重写，以使其看起来像带有子目录层次结构的网站上的静态页面 URL。例如，wiki 页面的 URL 可能是 http://example.com/index.php?title=Rewrite_URL，但实际上被重写为 http://example.com/Rewrite_URL。对这个更漂亮的 URL 的请求会被 Web 服务器透明地重写为前一个 URL。

本入门章节将让您熟悉“美观永久链接”（在 Web 应用中有时也称为“花哨 URL”）的概念，以及 URL 重写，总体上和在 WordPress 中特别是如此。

### 永久链接原则

Web 应用程序和网站可能有两种完全不同的受众：人类读者和搜索引擎。在线资源既应对搜索引擎友好，也应对用户友好。

### 搜索引擎友好

假设您为客户编写了一个完整的在线商店，包含各种产品和类别。从程序员的角度来看，网站的每个 URL 都类似于 http://example.com/shop.php?action=display&category=12&subcat=4。这个 URL 容易映射到变量，然后通常可以从数据库获取信息或执行操作。

该 URL 的问题是搜索引擎可能会将其索引，或者只索引 http://example.com/shop.php，而后者可能甚至无法返回任何可理解的内容。

### 用户友好

作为人类用户，您希望 URL 易于理解，并且如果可能的话，易于记忆。例如，考虑两个实际显示同一产品页面的 URL：

- example.com/shop.php?action=display&category=123&subcat=7&product_id=43
- example.com/shop/liquor/whisky/lagavulin/

第一个 URL 很长且晦涩难懂，而第二个则更短且自解释。

即使 URL 不像第一个那样晦涩，具有类似目录的结构也会使其更容易理解。例如，以下两个 URL 将指向 WordPress 驱动网站上的同一页面：

- http://example.com/index.php?year=2011&paged=6
- http://example.com/2011/page/6/

### Apache 的 mod_rewrite

Web 服务器开发人员设想了重写 URL 的方法，从对程序员方便的东西（shop.php?product=43）到对用户和搜索引擎友好的东西（/buy/ardberg/）。本节重点介绍如何使用 Apache Web 服务器实现此功能，但其他 Web 服务器软件（Lighttpd、Nginx、IIS 等）都有类似的技术。

Apache 中用于永久链接的关键模块是 mod_rewrite，这是一个允许定义通常在 .htaccess 文件中找到的重写规则的模块。经典的重写规则包含以下代码块：

```
<IfModule mod_rewrite.c>
RewriteEngine on
RewriteRule [ pattern ] [ substitution ] [ optional flag(s) ]
</IfModule>
```

pattern 和 substitution 参数可以使用正则表达式。例如，考虑以下重写规则：

```
RewriteRule /buy/([^/]+)/ /shop.php?product=$1 [L]
```

现在，当客户端请求以 /buy/ 开头，后跟多次出现的非斜杠字符（[^/]+），然后是斜杠的 URL 时，Web 服务器会在内部将请求重定向到 /shop.php，并将 pattern 括号内捕获的值作为 product 参数传递。

如果您想了解更多关于非 WordPress 环境中 mod_rewrite 和 URL 重写的信息，可以在 http://articles.sitepoint.com/article/guide-url-rewriting 阅读一份详尽的指南。

### WordPress 中的 URL 重写

典型的 WordPress URL，例如 /2011/03/hello-world/，与 Web 服务器上的实际物理路径不匹配。（“03”目录中没有“hello-world”目录，而“03”目录又在“2011”文件夹中。）因此，在某个时点，该 URL 被重写了。

![](img/faa0d738571cb7845db4182d73d9a51c_425_0.png)

安装时，WordPress 在其根目录中创建一个包含以下块的 .htaccess 文件：

```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
```

这个 mod_rewrite 指令包含一个条件重写规则，它告诉 Web 服务器以下内容：

- 1. 如果请求是 index.php，则重定向到此文件，不要尝试匹配任何其他重写规则。（[L] 标志代表 Last。）
- 2. 如果请求不是文件（%{REQUEST_FILENAME} !-f）...
- 3. ... 并且如果请求不是目录（%{REQUEST_FILENAME} !-d）...
- 4. ... 那么将 URL 重写为 index.php，不要尝试应用另一个重写规则。

这个 .htaccess 指令将诸如 /2011/page/6/ 之类的请求重定向到 /index.php。这意味着 WordPress 网站前端区域的几乎所有请求都在内部重定向到 index.php，然后 index.php 必须猜测如何解释请求。重写 API 登场了。

## WordPress 如何处理查询

您现在知道，当访问者加载 WordPress 驱动的页面时，实际加载的文件是 `index.php`。例如，如果您请求 `http://example.com/2011/03/hello-world/`，WordPress 会在内部将此 URL 重定向到 `http://example.com/index.php?p=1`，并最终从数据库中获取 ID 为 1 的文章的数据。从 URL 到 MySQL 查询的转换是如何完成的？

以下部分解释了当 Web 服务器显示 WordPress 驱动的页面时发生了什么“魔法”，以及插件如何干预此过程。

### 查询过程概述

您需要了解 WordPress 内事件发生的时间和方式，因为这可以突出显示插件可以干预过程的部分。您现在可以剖析页面请求时的事件流，并确定包含哪些文件以及调用哪些函数：

- 1. 根据 `.htaccess` 重写规则，加载根 `index.php` 文件，并加载文件 `wp-blog-header.php`。
- 2. 此文件加载 `wp-load.php`，它搜索并包含 `wp-config.php`，而 `wp-config.php` 又会加载 `wp-settings.php`，后者包含函数文件、活动插件，然后是可插拔函数。
- 3. 实例化两个新对象：`$wp_query` 和 `$wp_rewrite`。您将在后面了解它们。
- 4. 加载一些其他文件，例如翻译文件和主题的函数文件。

> 如果您还没有这样做，请阅读 `wp-settings.php` 的源代码：此文件解释了初始事件的流程，您在第一章“插件简介”中已读过其概述。

WordPress 现在已完全加载，插件可以开始交互，但它仍然不知道要显示什么以及请求了哪个页面。回到 `wp-blog-header.php`：加载所有内容后，此文件调用函数 `wp()`，这启动了“魔法”——函数 `WP::parse_request()`。

来自 `wp` 类（位于 `wp-includes/classes.php`）的函数 `parse_request()` 准备 WordPress 理解页面请求所需的一切：

- 5. 此函数获取所有已注册重写规则的列表。正如之前用 `mod_rewrite` 解释的那样，它由 pattern → replacement 对列表组成，用于告诉 WordPress `category/tutorials/page/2` 实际上意味着 `index.php?category_name=tutorials&paged=2`。
- 6. 该函数遍历每个重写规则，将其与请求的 URL 进行比较，并尝试找到匹配项。如果最终未找到匹配项，则这是一个 404 错误。

此时，如果页面不是 404 错误，WordPress 现在有一个带有查询变量占位符的永久链接转换模式，例如 `index.php?category_name=<string>&paged=<number>`。它现在需要获取这些查询变量的值。





- 7. 函数 parse_request() 现在会获取已注册查询变量的列表，并针对每个变量检查是否通过永久链接模式、POST 或 GET 提交设置了值。
- 8. 现在，WordPress 已掌握将初始 URL 请求转换为适当的 MySQL 数据库查询、获取文章数据、加载所需主题模板并显示请求页面所需的一切。

前面的流程描述中，可能有两个表达式引起了您的注意：“已注册的重写规则”和“已注册的查询变量”。如果在某个时刻这些内容被注册了，也许有办法让插件来修改它们？当然有！

## 重写对象

之前介绍过的 $wp_rewrite 对象，是您在使用重写 API 时首先要接触的对象。看看它的内容：使用简单的 print_r( $wp_rewrite ) 会显示以下信息：

```
WP_Rewrite Object (
    ...
    [permalink_structure] => /%year%/%postname%/
    [use_trailing_slashes] => 1
    ...
    [rules] => Array (
        [category/.+?/.+?] => index.php?category_name=$matches[1]
        [tag/(.+)/page/?([0-9]{1,})/?$] => index.php?tag=$matches[1]&paged=$matches[2]
        [tag/(.+?)/?$] => index.php?tag=$matches[1]
        [(.+?)/trackback/?$] => index.php?pagename=$matches[1]&tb=1
        ...
    )
    [endpoints] => Array ()
    ...
)
```

前面的一些属性您可能已经比较熟悉：rules 数组包含所有已注册重写规则的列表。$rewrite 对象包含与您站点的永久链接结构相关的所有信息，例如在前面流程中获取的完整重写规则集，或已注册的源及其 URL 结构（例如 /feed/rss2/）。

## 查询对象

同样，在学习如何修改它之前，先深入了解一下 $wp_query 对象，在 WordPress 驱动的站点上请求页面 /2011/hello-world/ 时调用 print_r()：

```
WP_Query Object (
    [query_vars] => Array (
        [page] => 0
        [year] => 2011
        [month] => 03
        [pagename] =>
        [category_name] =>
        [name] => hello-world
        ...
    )
    [is_single] => 1
    [is_preview] =>
    [is_page] =>
    [query] => Array (
        [year] => 2011
        [name] => hello-world
    )
    ...
)
```

$wp_query 对象定义了重写规则可以匹配的授权查询变量列表，并收集将初始页面请求转换为 MySQL 查询所需的所有信息。

## 插件能做什么

使用重写 API 的函数，插件可以干预 $wp_rewrite 和 $wp_query 对象，例如执行以下操作（您将在下一节“实际用途”中了解）：

- 创建您自己的重写规则，并定义 WordPress 将如何解释它们。
- 将 WordPress 站点与非 WordPress 页面集成，并保持一致的 URL 模式和站点布局。
- 创建带有自定义源永久链接的自定义源。

现在您了解了重写 API 的底层概念，是时候编写实际代码了。

## 实际用途

您现在将深入了解实际使用示例和现实生活场景中的代码。您将学习如何：

- 利用重写 API 轻松在单个父页面层级下生成任意数量的子页面。
- 定义自定义永久链接结构，以便轻松将非 WordPress 内容集成到 WordPress 驱动的站点中。
- 注册带有 URL 端点的新服务，例如显示二维码。
- 为任何自定义内容生成源，例如最近上传的图片。

## 重写 URL 以创建商店列表

您刚刚为最新客户（一家在全国拥有数十家门店的大型零售公司）重新设计了网站。现在您需要在其网站上列出这些门店。该如何实现？

- 选项 1：为每家门店手动创建一个页面。哎呀。没意思。

- 选项 2：在 http://example.com/shops/ 创建一个页面，并自动让 WordPress 理解 http://example.com/shops/somecity/ 需要显示该特定城市门店的信息页面。有趣多了！

## 创建重写规则

创建新重写规则的函数是 add_rewrite_rule()，它需要两个参数，其工作方式类似于 mod_rewrite：一个定义要匹配的 URL 模式的字符串，以及另一个用于 URL 替换的字符串。在您的重写规则商店插件中，编写以下内容：

```php
<?php
// Add rules
add_action( 'init', 'boj_rrs_add_rules' );
function boj_rrs_add_rules() {
    add_rewrite_rule( 'stores/?([^/]*)',
        'index.php?pagename=stores&store_id=$matches[1]', 'top' );
}
?>
```

这会在内部将所有指向 URL stores/something/ 的请求重定向到“商店”页面，并附加一个额外参数，即 index.php?pagename=stores&store_id=something。

请注意，您向 add_rewrite_rule() 传递了第三个参数 'top'，用于指定此列表将添加到所有重写规则之前，以确保其尽早匹配且在内置规则之前匹配。

## 注册查询变量

现在您需要将此额外参数 store_id 添加到已注册查询变量列表中：

```php
<?php
// Add the store_id var so that WP recognizes it
add_filter( 'query_vars', 'boj_rrs_add_query_var' );
function boj_rrs_add_query_var( $vars ) {
    $vars[] = 'store_id';
    return $vars;
}
?>
```

到目前为止，您已修改了 $wp_rewrite 对象中保存的已定义重写规则列表，以及 $wp_query 对象中保存的授权查询变量列表。您几乎完成了！

## 刷新重写规则

重写规则的诀窍在于：当它们被修改时（如果您添加、修改或删除一条），您需要告诉 WordPress 刷新并重建列表。为此，您可以访问管理区域的“永久链接选项”页面，或使用函数 flush_rewrite_rules()。您可以在插件激活和插件停用时执行此操作：

```php
<?php
// Add the rewrite rule and flush on plugin activation
register_activation_hook( __FILE__, 'boj_rrs_activate' );
function boj_rrs_activate() {
    boj_rrs_add_rules();
    flush_rewrite_rules();
}

// Flush when deactivated
register_deactivation_hook( __FILE__, 'boj_rrs_deactivate' );
function boj_rrs_deactivate() {
    flush_rewrite_rules();
}
?>
```

添加新重写规则时的最佳实践：

- 在插件激活时，添加规则并刷新。
- 在 init 时，也添加规则，以防另一个插件刷新了规则。
- 不要在每个页面请求时刷新规则（例如挂钩到 init）；这会造成不必要的开销。
- 在插件停用时，再次刷新规则以清除列表。

## 功能完整的插件

您现在可以查看完整的插件。

```php
<?php
/*
Plugin Name: List Stores
Plugin URI: http://example.com/
Description: A rewrite rule to list stores as children of the Stores page
Version: 1.0
Author: Ozh
Author URI: http://wrox.com
*/

// Add the rewrite rule and flush on plugin activation
register_activation_hook( __FILE__, 'boj_rrs_activate' );
function boj_rrs_activate() {
    boj_rrs_add_rules();
    flush_rewrite_rules();
}

// Flush when deactivated
register_deactivation_hook( __FILE__, 'boj_rrs_deactivate' );
function boj_rrs_deactivate() {
    flush_rewrite_rules();
}

// Add the rewrite rule
add_action( 'init', 'boj_rrs_add_rules' );
function boj_rrs_add_rules() {
    add_rewrite_rule( 'stores?(/([^/]*))?',
        'index.php?pagename=stores&store_id=$matches[1]', 'top' );
}

// Add the store_id var so that WP recognizes it
add_filter( 'query_vars', 'boj_rrs_add_query_var' );
function boj_rrs_add_query_var( $vars ) {
    $vars[] = 'store_id';
    return $vars;
}
?>
```

代码片段 boj_rewrite_shops/plugin.php

插件部分到此结束：现在 http://example.com/stores/denver/ 会将带有额外内部参数 store_id 的请求重定向到 WordPress 商店父页面。您现在可以创建该页面并进行简单的主题修改。

## 创建可生成子页面的商店页面

额外的内部参数 store_id 是一个查询变量，其值可以使用函数 get_query_var() 读取，如下所示：

```php
<?php
// Get store id
$store = get_query_var( 'store_id' );
?>
```

您现在可以使用“添加新页面”管理页面创建一个常规 WordPress 页面，但有一个变化：此页面使用页面模板。

当 WordPress 显示页面（与文章不同）时，它会在当前主题目录中查找模板文件 page.php。您可以简单地在主题目录中创建一个新文件并按以下方式开头，将单个页面设置为使用更具体的模板文件 stores.php：

```php
<?php
/*
Template Name: Store
*/
?>
```





现在，在页面编写界面中，在页面属性元框内，您将有选项在下拉列表中选择此页面模板，如图 14-1 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_432_0.png)

### 图 14-1

页面模板的代码和布局取决于您的主题是如何编写的，例如 `<div>` 元素的使用和命名方式。在本示例中，您可以假设客户的网站运行的是 WordPress 默认主题 TwentyTen，因此您的 store.php 页面模板将与原始 page.php 具有相同的结构：

```php
<?php
/**
Template Name: Store
*/
?>
<?php get_header(); ?>
<div id="container">
    <div id="content" role="main">
        <!-- content -->
    </div><!-- #container -->
<?php get_sidebar(); ?>
<?php get_footer(); ?>
```

现在，`<div id="content">` 内部包含的代码要么列出所有商店（如果请求 http://example.com/stores/），要么显示特定商店的信息（当请求的页面例如为 http://example.com/stores/miami/ 时）。为此，您只需执行以下操作：

- 定义一个存储商店数据的数组：每个现有商店的商店名称、经理姓名、地址和电话号码。
- 检查 `get_query_var( 'store_id' )` 的值，如果它与现有商店的 ID 匹配，则显示该商店的数据。
- 如果 `get_query_var( 'store_id' )` 不匹配现有商店或为空，则列出所有商店。

您可以将完整的页面模板 store.php 保存到主题目录中，代码如下：

![](img/faa0d738571cb7845db4182d73d9a51c_432_1.png)

```php
<?php
/**
Template Name: Store
*/
?>
<?php get_header(); ?>
<div id="container">
    <div id="content" role="main">
    </div>
<?php
// define all stores
$stores = array();
'milwaukee' => array(
    'name' => 'Milwaukee Store',
    'manager' => 'Ritchie Cunningham',
    'address' => '556 N Clinton Drive, Milwaukee',
    'phone' => '555-31337-1337',
),
'springfield' => array(
    'name' => 'Springfield Store',
    'manager' => 'Bart Simpson',
    'address' => 'Evergreen Terrace, Springfield',
    'phone' => '555-666-69696',
),
'fairview' => array(
    'name' => 'Fairview Store',
    'manager' => 'Susan Mayer',
    'address' => '4353 Wisteria Lane, Fairview',
    'phone' => '4-8-15-16-23-42',
)
);

// Get store id
$store = get_query_var( 'store_id' );

// if store exists, display info
if ( array_key_exists( $store, $stores ) ) {
    extract( $stores[$store] );
    echo '<p>Store: $name</p>';
    echo '<p>Manager: $manager</p>';
    echo '<p>Location: $address</p>';
    echo '<p>Contact us: $phone</p>';
}
// if store does not exist, list them all
else {
    // Get current page URL
    global $post;
    $page = untrailingslashit( get_permalink( $post->ID ) );

    echo '<p>Our stores:</p>';
    echo '<ul>';
    foreach ( $stores as $store => $info ) {
        $name = $info['name'];
        echo '<li><a href="' . $page . '/' . $name . '">' . $name . '</a></li>\n';
    }
    echo '</ul>';
}
?>

<div id="content">
    <div id="container">
        <?php get_sidebar(); ?>
        <?php get_footer(); ?>
```

现在，您可以在 WordPress 中创建一个常规页面，使用此页面模板，如图 14-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_434_0.png)

### 图 14-2

在网站前端，您现在可以访问位于 http://example.com/stores/ 的主商店页面，该页面列出所有商店并链接到每个单独的商店页面，例如 http://example.com/stores/fairview/，如图 14-3 所示：

![](img/faa0d738571cb7845db4182d73d9a51c_434_1.png)

### 图 14-3

## 创建新的永久链接结构并集成非 WordPress 页面

在之前的插件中，您创建了一个 WordPress 页面来处理重定向到它的 URL。您现在可以使用不同的方法创建其他重写规则。

您现在正在合作的客户已经有一个产品列表脚本，并希望您将其集成到为他们创建的新网站中。您可以让 WordPress 处理所有指向 http://example.com/shop/something/ 的请求，并使用现有的列表脚本。

### 创建重写标记

在永久链接选项设置页面中，您可以使用 %year% 或 %monthnum% 等标记定义自定义永久链接。您现在可以定义一个新标记 %product% 并在网站的永久链接结构中使用它：

```php
<?php
// Create new tag %product% and handle /shop/%product% URLs
add_action('init', 'boj_products_rewrite');
function boj_products_rewrite() {
    add_rewrite_tag( '%product%', '([^/]+)' );
    add_permastruct( 'product', 'shop/%product%' );
}
?>
```

第一个函数调用 `add_rewrite_tag()` 定义标记及其可匹配的内容。在这里，标记 %product% 使用正则表达式 `([^/]+)` 匹配一个或多个非正斜杠字符。此函数调用还会注册一个名为 product 的新查询变量。

定义标记后，函数 `add_permastruct()` 描述一个新的永久链接结构，包含两个参数：结构的任意名称，以及 URL 和标记应如何形成。

现在查看已添加到 `$wp_rewrite` 对象及其 rules 属性的重写规则：

```
[shop/([^/]+)/feed/(feed|rdf|rss|rss2|atom)/?]
    >> index.php?product=$matches[1]&feed=$matches[2]
[shop/([^/]+)/(feed|rdf|rss|rss2|atom)/?]
    >> index.php?product=$matches[1]&feed=$matches[2]
[shop/([^/]+)/page/?([0-9]{1,})/?]
    >> index.php?product=$matches[1]&paged=$matches[2]
[shop/([^/]+)/?]
    >> index.php?product=$matches[1]
```

匹配这些重写规则的示例 URL 可能如下：

- http://example.com/shop/something/feed/rss2/
- http://example.com/shop/stuff/atom/
- http://example.com/shop/thing/page/3/
- http://example.com/shop/item/

这些 URL 可在内部重定向到以下地址：

- http://example.com/index.php?product=something&feed=rss2
- http://example.com/index.php?product=stuff&feed=atom
- http://example.com/index.php?product=things&paged=3
- http://example.com/index.php?product=item

恭喜：仅使用两个函数调用，您就创建了一个完整的新永久链接结构，可以处理分页和 feed 生成！

### 显示商店产品

现在，对 /shop/something/ 的请求已成功重定向到 /index.php?product=something，您可以集成现有的产品列表脚本。此处实际的脚本集成已被注释，并替换为简单的输出：

```php
<?php
// If query var product as a value, include product listing
add_action( 'template_redirect', 'boj_products_display' );
function boj_products_display() {
    if ( $product = get_query_var( 'product' ) ) {
        // include 'display_product.php';
        echo "Here goes information for product <strong>$product</strong>";
        exit;
    }
}
?>
```

通过挂钩到早期操作 'template_redirect'，您可以劫持正常的页面显示，如果查询变量 product（由之前的 `add_rewrite_tag()` 函数调用注册）有值，则包含商店列表脚本。不要忘记调用 `exit()`，以免 WordPress 尝试进一步处理页面显示，找不到帖子时输出 404 错误。

要测试分页或 feed 生成，您还可以检查 `get_query_var( 'paged' )` 和 `get_query_var( 'feed' )` 的值。

首次创建重写规则时刷新它们，您的插件现在就完整且功能正常了。

### 功能性插件

您现在可以查看整个插件。

```php
<?php
/*
Plugin Name: Products Permalink Structure
Plugin URI: http://example.com/
Description: Create a whole permalink structure
Version: 1.0
Author: Ozh
Author URI: http://wrox.com
*/
// Add permalink structure and flush on plugin activation
register_activation_hook( __FILE__, 'boj_products_activate' );
function boj_products_activate() {
    boj_products_rewrite();
    flush_rewrite_rules();
}

// Flush on plugin deactivation
register_deactivation_hook( __FILE__, 'boj_products_deactivate' );
function boj_products_deactivate() {
    flush_rewrite_rules();
}

// Create new tag & handle /shop/$product$ URLs
add_action('init', 'boj_products_rewrite');
function boj_products_rewrite() {
    add_rewrite_tag( '%product%', '([^/]+)' );
    add_permastruct( 'product', 'shop/%product%' );
}

// If query var product as a value, include product listing
add_action( 'template_redirect', 'boj_products_display' );
function boj_products_display() {
    if ( $product = get_query_var( 'product' ) ) {
        // Include( 'display.product.php' );
        echo "searching for product $product";
        exit;
    }
}
```

代码片段 boj_rewrite_products/plugin.php

### 添加端点并更改输出格式

URL 端点定义了一个新服务，例如 WordPress 单页 URL 上的 /trackback/。您可以编写一个插件来添加 "format" 端点，以便用户在任何 URL 中添加 /format/xxx/ 并将您的网站变成一个有趣的 API：

- 将 /format/qr/ 附加到 URL 时，将显示当前 URL 的二维码。
- 在单页 URL（帖子、页面）上使用 /format/json/ 将以 JSON 编码字符串形式返回帖子数据。

> 二维码（QR Code），有时在移动应用中也称为闪码，是一种黑白方形图案，可由二维码扫描仪、手机和配备摄像头的智能手机读取。它包含编码信息，可以是文本、URL 或其他数据，例如电话号码。二维码在日本很常见，正被越来越多的主流品牌采用。





## 定义端点

要为您的服务定义端点，可以使用函数 add_rewrite_endpoint()，它需要两个参数：一个用于端点语法的字符串（这里是 format）和一个数字，用于标识端点将被添加到哪些“位置”（即 URL 类型）。

文件 wp-includes/rewrite.php 定义了几个常量，用于匹配将添加端点的“位置”。例如，使用 EP_CATEGORIES（其值为 512），您可以仅匹配 /category/ 固定链接下的 URL，例如 http://example.com/category/tshirts/format/qr/。

以下是常量的完整列表。

| 常量 | 值（仅供参考） | 位置 |
|---|---|---|
| EP_NONE | 0 | 无 |
| EP_PERMALINK | 1 | 固定链接 |
| EP_ATTACHMENT | 2 | 附件页面 |
| EP_DATE | 4 | 日期页面 |
| EP_YEAR | 8 | 年份页面 |
| EP_MONTH | 16 | 月份页面 |
| EP_DAY | 32 | 日页面 |
| EP_ROOT | 64 | 根页面 |
| EP_COMMENTS | 128 | 评论页面 |
| EP_SEARCH | 256 | 搜索页面 |
| EP_CATEGORIES | 512 | 分类页面 |
| EP_TAGS | 1024 | 标签页面 |
| EP_AUTHORS | 2048 | 作者页面 |
| EP_PAGES | 4096 | “页面”页面 |
| EP_ALL | 8191 | 全部 |

例如，如果要向作者页面添加端点，可以编写 add_rewrite_endpoint( 'something', 2048) 或 add_rewrite_endpoint( 'something', EP_AUTHORS)。

如果要将端点同时追加到作者页面和搜索页面，请将两个位置值相加：add_rewrite_endpoint( 'something', EP_AUTHORS + EP_SEARCH)。

在您的插件中，将端点添加到所有 URL：

```php
<?php
// Add the endpoint rewrite rules
add_filter( 'init', 'boj_ep_add_rules' );
function boj_ep_add_rules() {
    add_rewrite_endpoint( 'format', EP_ALL );
}
?>
```

这一个函数调用将 /format/ 注册为所有 URL 的有效端点，并注册一个名为 format 的新查询变量。这使得诸如 /tag/tshirt/format/qr/ 之类的 URL 在内部重写为 /index.php?tag=tshirt&format=qr。

现在您可以检查查询变量 format 的值并修改页面输出：

```php
<?php
// Handle the custom format display if needed
add_filter( 'template_redirect', 'boj_ep_template_redirect' );
function boj_ep_template_redirect() {
    switch( get_query_var( 'format' ) ) {
        case 'qr':
            boj_ep_display_qr();
            exit;
        case 'json':
            if ( is_singular() ) {
                boj_ep_display_json();
                exit;
            }
    }
}
?>
```

要完成您的插件，您现在需要添加以下函数或功能：

- boj_ep_display_json() 使用 json_encode() 对全局变量 $post 进行编码并显示它。
- boj_ep_display_qr() 确定当前正在访问的 URL，使用 HTTP API 章节中介绍的函数从 Google 的 QR 码 API 获取图像，然后显示它。
- 激活和停用钩子添加端点并刷新重写规则。

## 功能性插件

您现在可以查看整个插件。

```php
<?php
/*
Plugin Name: Format endpoint
Plugin URI: http://example.com/
Description: Add a /format/ endpoint to all URLs
Version: 1.0
Author: ozh
Author URI: http://wrox.com
*/
```

```php
// Add permalink structure and flush on plugin activation
register_activation_hook( __FILE__, 'boj_ep_activate' );
function boj_ep_activate(){
    boj_ep_add_rules();
    flush_rewrite_rules();
}
```

```php
// Flush on plugin deactivation
register_deactivation_hook( __FILE__, 'boj_ep_deactivate' );
function boj_ep_deactivate(){
    flush_rewrite_rules();
}
```

```php
// Add the endpoint rewrite rules
add_filter( 'init', 'boj_ep_add_rules' );
function boj_ep_add_rules() {
    add_rewrite_endpoint( 'format', EP_ALL );
}
```

```php
// Handle the custom format display if needed
add_filter( 'template_redirect', 'boj_ep_template_redirect' );
function boj_ep_template_redirect(){
    switch( get_query_var( 'format' ) ) {
        case 'qr':
            boj_ep_display_qr();
            exit;
        case 'json':
            if ( is_singular() ) {
                boj_ep_display_json();
                exit;
            }
    }
}
```

```php
// Display JSON information about the post
function boj_ep_display_json(){
    global $post;
    // Tell the browser this is a JSON file
    header( 'Content-type: application/json' );
    echo json_encode( $post );
    exit;
}
```

```php
// Display a QR code
function boj_ep_display_qr(){
    // get current location and strip /format/qr/ from the URL
    $url = ( isset( $_SERVER['HTTPS'] ) ? 'https://' : 'http://' )
        . $_SERVER['HTTP_HOST']
        . preg_replace( ':/format/qr/:', '/', $_SERVER['REQUEST_URI'] );

    // encode URL so it can be used for the QR code query
    $url = urlencode( $url );

    // Google QR code URL:
    $qr = "http://chart.apis.google.com/chart?chs=150x150&cht=qr&chl="
        . $url . "&chld=|0";

    // Get the image generated by Google
    $image = wp_remote_retrieve_body( wp_remote_get( $qr ) );

    // Display QR code image
    header( 'Content-Type: image/png' );
    echo $image;
    exit;
}
```

代码片段 boj_endpoints_format/plugin.php

## 为最新上传的图片添加自定义馈送

默认情况下，WordPress 生成多种馈送格式（RSS、RSS2 和 ATOM），它们的固定链接结构在 $wp_rewrite 对象中定义。例如，开箱即用，您可以显示以下内容：

- 所有文章的 Atom 馈送：http://example.com/feed/atom/
- 标记为“啤酒”的文章的 RSS 馈送：http://example.com/tag/beer/feed/rss/
- 特定文章评论的 RDF 馈送：http://example.com/2011/hello-world/feed/rdf/

通过插件，您可以定义自己的馈送及其输出内容，例如 WordPress 内最新上传图片的馈送，可在 http://example.com/feed/img/ 访问。

## 注册新馈送

用于注册新馈送的 Rewrite API 函数是 add_feed()，它需要两个参数：馈送名称（例如“atom”或此处的 img）以及可以输出内容的回调函数。

```php
<?php

// Register the feed
add_filter( 'init', 'boj_addfeed_add_feed' );
function boj_addfeed_add_feed() {
    add_feed( 'img', 'boj_addfeed_do_feed' );
}

?>
```

从现在起，URL http://example.com/feed/img/ 将由回调函数 boj_addfeed_do_feed() 处理。因为 WordPress 中的图片实际上是第 11 章“扩展文章”中介绍的自定义文章类型“附件”，您可以轻松构建自己的 $post 和循环，以 XML ATOM 格式显示最新图片。像往常一样，在激活和停用时刷新规则，插件即告完成。

## 功能性插件

您现在可以查看整个插件。

![](img/faa0d738571cb7845db4182d73d9a51c_442_0.png)

```php
<?php
/*
Plugin Name: Image feed
Plugin URI: http://example.com/
Description: Add a feed for latest uploaded images
Version: 1.0
Author: Ozh
Author URI: http://wrox.com
*/

// Add permalink structure and flush on plugin activation
register_activation_hook( __FILE__, 'boj_addfeed_activate' );
function boj_addfeed_activate() {
    boj_addfeed_add_feed();
    flush_rewrite_rules();
}

// Flush on plugin deactivation
register_deactivation_hook( __FILE__, 'boj_addfeed_deactivate' );
function boj_addfeed_deactivate() {
    flush_rewrite_rules();
}

// Register the feed
add_filter( 'init', 'boj_addfeed_add_feed' );
function boj_addfeed_add_feed() {
    add_feed( 'img', 'boj_addfeed_do_feed' );
}

// Callback function: echo the feed
function boj_addfeed_do_feed() {
    // Make custom query to get latest attachments
    query_posts(array( 'post_type' => 'attachment', 'post_status' => 'inherit' ));

    // Send content header and start ATOM output
    header('Content-Type: application/atom+xml');
    echo "<?xml version=\"1.0\" encoding=\"".get_option('blog_charset')."\"?>";
    ?>
<feed xmlns="http://www.w3.org/2005/Atom">
    <title type="text">latest images on <?php bloginfo_rss('name'); ?>?</title>
    <?php
    // Start the Loop
    while (have_posts()) : the_post();
    ?>
    <entry>
```





```
<title><![CDATA[<?php the_title_rss(); ?>]]></title>
<link href="<?php the_permalink_rss(); ?>" />
<published><?php echo get_post_time('Y-m-d\TH:i:s\Z'); ?><?php echo get_post_time('Y-m-d\TH:i:s\Z'); ?></published>
<content type="html"><![CDATA[<?php the_content(); ?>]]></content>
</entry>
<?php
// End of the Loop
endwhile;
?>
</feed>
<?php
}
?>
```

代码片段 boj_addfeed/plugin.php

## 摘要

本章的目的是揭开 WordPress 中 URL 重写领域的神秘面纱，该领域常被认为是一个复杂的主题。借助此处提供的具体插件示例，你现在可以在这一领域独立探索。Rewrite API 将非常宝贵，尤其是在你需要将现有内容和现有脚本集成到 WordPress 中时，这对于已经在 Web 上有存在感的客户来说经常会发生。

Rewrite API 常被认为难以理解，因为它不如大多数其他 API 那样广泛使用和知晓，而且它确实不是你每天都会使用的 API。了解它能做什么并掌握它，绝对可以让你胜出竞争对手！

## 15 多站点

### 本章内容

- 将多站点与标准 WordPress 进行对比
- 理解多站点术语
- 探索常见的多站点函数
- 在网络中的站点之间切换
- 管理跨站点内容聚合方式
- 使用网络和站点选项
- 理解用户和站点角色
- 确定数据库架构差异
- 安装和配置多站点

WordPress 多站点（以前称为 WordPress MU 或 Multiuser）是 WordPress 中包含的一个强大功能。多站点使你可以使用单个 WordPress 安装创建多个站点。这使得任何运行 WordPress 的人都可以轻松创建和管理站点网络。该网络可以启用开放的用户和站点注册，也可以是封闭网络，只有管理员可以创建新站点和用户。

你的多站点网络中的每个站点还可以运行独立的插件、提供不同的主题、存储独特的内容，并拥有完全独立的用户群。不难意识到多站点在 WordPress 中有多强大。因此，作为插件开发者，你需要了解在 WordPress 中使用多站点时有哪些可用功能。

### 差异

自 WordPress 3.0 版本起，WordPress 多站点包含在每个 WordPress 安装中。但是，多站点默认未启用。标准 WordPress 与多站点之间存在一些关键差异，因此在为 WordPress 开发插件时，你需要了解这些差异。

### WordPress 与多站点网络

默认情况下，安装 WordPress 时会安装一个单站点。自 WordPress 3.0 起，多站点（有时缩写为 WPMS）已包含在 WordPress 中。WordPress 多站点使你可以在单个 WordPress 安装中运行多个站点。启用多站点时，你可以选择站点在 WordPress 中的显示方式：要么作为子域（site.example.com），要么作为子目录（example.com/site/）。你甚至可以将域名映射到每个站点（example.com），这样访问你站点的访客就不会知道它们都是由单个 WordPress 安装提供支持的。

如你所想象，这是 WordPress 中一个极其强大的功能。WordPress 可以运行的站点数量没有限制；唯一的限制是你托管服务器上可用的资源。WordPress.com 实际上是 WordPress 的一个多站点安装，为互联网上的数百万个站点提供支持。例如，WordPress.com 托管的站点范围从单个博主到 TechCrunch.com。

### 理解多站点术语

你需要了解 WordPress 多站点中使用的术语。多站点中两个重要的术语是网络和站点。网络是整个多站点安装，即网络本身。站点是网络中的一个单站点。因此，WordPress 多站点是一个站点网络。

为多站点开发插件时，你需要确定是要在整个网络中工作，还是在单个站点中工作。例如，你可能想从网络中的单个站点检索文章。或者，你可能想为你的插件创建一个网络范围的选项。

你的多站点网络中的所有站点都有状态。状态很重要，可以决定站点是否对公众可见。以下是多站点中可用的站点状态列表：

- 公共 — 如果隐私设置允许搜索引擎，则站点为公共。
- 存档 — 站点已存档，不对公众开放。
- 成熟 — 站点被标记为成熟。
- 垃圾 — 站点被视为垃圾内容，不对公众开放。
- 已删除 — 站点被标记为待删除，不对公众开放。

不从公众查看中移除站点的只有两种状态：公共和成熟。如果你想在网络中允许成熟站点，但需要一种方式在用户查看内容之前警告他们，可以使用成熟状态。公共状态基于隐私设置以及是否允许搜索引擎索引站点。

### 多站点的优势

为你的网站运行多站点有许多优势。最明显的优势是你只需管理一个 WordPress 安装。这使得更新 WordPress、插件和主题时生活更加轻松。如果你有一个包含 50 个站点的 WordPress 多站点网络，并且发布了插件更新，你只需更新一次该插件，它就会影响你网络中的所有站点。如果每个站点都是单独的 WordPress 安装，你就需要更新 50 次该插件。

多站点的另一个优势是你可以轻松地在整个网络中聚合内容。例如，如果你的网络中有 50 个站点，你可以轻松地将所有这些文章聚合到你的主博客上，以展示你的站点网络。如果这些站点是单独的 WordPress 安装，聚合该内容需要做更多工作。

在多站点中管理站点网络也非常灵活。你可以轻松限制每个站点的磁盘空间使用量。你还可以规定允许上传的文件类型扩展名以及文件大小限制。你甚至可以禁止你的网络中的用户管理，甚至使用插件和主题。

### 在 WordPress 中启用多站点

安装 WordPress 多站点实际上非常简单。多站点的一个优秀特性是，它可以在安装 WordPress 之前或之后的任何时间启用。因此，如果你决定一年后将你的 WordPress 站点转换为多站点，你当然可以这样做。

启用多站点的第一步是修改你的 wp-config.php 文件。该文件包含你的数据库连接设置和其他重要配置选项。要启用多站点，你需要在 /* That’s all, stop editing! Happy blogging. */ 上方添加以下行：

```
define( 'WP_ALLOW_MULTISITE', true );
```

将此行添加到你的 wp-config.php 文件中将启用 工具 ➞ 网络 菜单选项，如图 15-1 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_447_0.png)

图 15-1

访问这个新菜单选项将带你进入创建 WordPress 站点网络管理页面。如果你还没有这样做，在启用多站点之前需要禁用所有插件。在这里你可以找到完成多站点安装所需步骤的详细说明。在本教程中，你将配置多站点以使用子目录，因此如果你计划使用子域，请务必仔细遵循安装说明，因为代码可能略有不同。

下一步是在你的 wp-content 文件夹内创建一个 blogs.dir 目录。多站点处理图片永久链接的方式与标准 WordPress 不同。所有图片都上传到 wp-content/blogs.dir/BLOG_ID/files/YEAR/MONTH。文件的永久链接类似于 http://example.com/files/2011/10/image.png。





在创建 blogs.dir 目录后，您需要将以下代码添加到 wp-config.php 文件中。请注意，这是示例代码，DOMAIN_CURRENT_SITE 常数将包含您网站的域名，以替换 example.com：

```
define( 'MULTISITE', true );
define( 'SUBDOMAIN_INSTALL', false );
$base = '/';
define( 'DOMAIN_CURRENT_SITE', 'example.com' );
define( 'PATH_CURRENT_SITE', '/' );
define( 'SITE_ID_CURRENT_SITE', 1 );
define( 'BLOG_ID_CURRENT_SITE', 1 );
```

最后一步是修改 WordPress 安装根目录中的 .htaccess 文件。使用以下代码替换现有的 WordPress 规则：

```
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
# uploaded files
RewriteRule ^([_0-9a-zA-Z-]+/)?files/(.+) wp-includes/ms-files.php?file=$2 [L]
# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
```

完成所需更改后，您可能需要重新登录 WordPress。WordPress Multisite 现已启用、安装并可供使用！

## 多站点功能

启用多站点后，一整套新的功能和函数将可供插件开发者利用。了解有哪些函数可用，可以帮助您在创建的插件中包含多站点特定功能。这也能帮助您了解如何从一开始就使插件与多站点兼容。

## 博客 ID 的威力

您 WordPress 多站点网络中的每个站点都有一个唯一 ID，即博客 ID。您使用的几乎每个多站点特定函数都会用到这个博客 ID。WordPress 正是通过此来确定您要操作的站点。博客 ID 还用于站点数据库表的前缀中。

例如，如果您启用多站点并在网络中创建第二个站点，WordPress 会创建几个前缀类似于 wp_2_posts 的数据库表，其中 wp_ 是您安装 WordPress 时定义的表前缀，_2 是新站点的博客 ID。随着您创建更多站点，WordPress 会以同样的方式创建额外的数据库表。

博客 ID 存储在全局变量 $blog_id 中，如下所示：

```
<?php
global $blog_id;
echo 'Current blog ID: ' . $blog_id;
?>
```

$blog_id 全局变量在标准 WordPress 中也存在，但始终为 1。在多站点模式下，博客 ID 将是当前用户正在查看的博客的 ID。

## 常用函数

使用 WordPress 多站点时，您可以利用一些常用函数。第一个函数称为 is_multisite()，用于确定是否启用了多站点支持。请看示例：

```
<?php
if ( is_multisite() ) {
    echo 'Multisite is enabled';
}
?>
```

如您所见，此函数不接受任何参数。它只是检查 WordPress 中是否启用了多站点，如果是则返回 true。每当您计划在 WordPress 中使用多站点特定函数时，必须使用此函数来验证多站点是否正在运行。如果多站点未运行，默认的多站点函数将无法在 WordPress 中使用，您的插件将出现错误。

另一个用于检索网络站点文章的有用函数是 get_blog_post()。此函数从网络中的任何站点检索一篇文章。

```
<?php get_blog_post( $blog_id, $post_id ); ?>
```

该函数接受两个参数：$blog_id 和 $post_id。请看示例：

```
<?php
//set blog and post ID
$multisite_blog_id = 3;
$multisite_post_id = 4;

//load the post data
$post_details = get_blog_post(
    $multisite_blog_id, $multisite_post_id );

//display the post title and content
echo 'Post Title: ' . $post_details->post_title . '<br />';
echo 'Post Content: ' . $post_details->post_content . '<br />';
?>
```

此示例假设您有一个 ID 为 3 的站点，并要检索文章 ID 4。这是从网络中任何站点检索文章的快速简便方法。

检索您正在使用的站点的特定信息也很有用。要检索站点信息，可以使用 `get_blog_details()` 函数。

```
<?php get_blog_details( $fields, $getall ); ?>
```

该函数接受两个参数：

- $fields — 博客 ID、博客名称，或要查询的字段数组
- $getall — 是否检索所有详细信息

此函数返回一个对象，包含 `wp_blogs` 表中存储的所有公共变量。您也可以检索单个特定变量。

```
<?php
$blog_details = get_blog_details( 1 );
print_r( $blog_details );
?>
```

运行前面的代码将生成以下对象输出：

```
stdClass Object
(
    [blog_id] => 1
    [site_id] => 1
    [domain] => example.com
    [path] => /
    [registered] => 2010-10-31 19:14:59
    [last_updated] => 2010-11-11 14:19:34
    [public] => 1
    [archived] => 0
    [mature] => 0
    [spam] => 0
    [deleted] => 0
    [lang_id] => 0
    [blogname] => Example Website
    [siteurl] => http://example.com
    [post_count] => 420
)
```

如您所见，关于指定站点返回了大量有价值的数据。您也可以通过指定要返回的名称来检索单个选项值：

```
<?php
echo 'Total post count: ' . get_blog_details( 1 )->post_count;
?>
```

## 切换和恢复站点

使用 WordPress 多站点的一大优势是，在网络中不同站点之间聚合内容和其他数据非常容易。

您可以使用两个主要函数从网络中的站点提取数据。第一个函数是 `switch_to_blog()`。此函数使您能够切换到网络中的任何站点。

```
<?php switch_to_blog( $blog_id, $validate ); ?>
```

该函数接受两个参数：

- `$blog_id` — 您要切换到的站点 ID
- `$validate` — 是否在继续之前检查站点是否存在

第二个函数是 `restore_current_blog()`。此函数将用户恢复到当前站点。您应始终在调用 `switch_to_blog()` 后执行此函数。否则，切换后处理的所有内容都将从您切换到的站点提取，而不是当前站点。这可能会弄乱您的小工具、站点设置等。

现在看一个示例。在此示例中，您将创建一个自定义设置页面并显示博客 ID 3 的文章。

```
<?php
add_action( 'admin_menu', 'boj_multisite_switch_menu' );

function boj_multisite_switch_menu() {
	//create custom top-level menu
	add_menu_page( 'Multisite Switch', 'Multisite Switch',
		'manage_options', 'boj-network-switch', 'boj_multisite_switch_page' );
}
?>
```

首先创建一个自定义顶级菜单。它将指向 `boj_multisite_switch_page()` 函数，该函数将是站点 3 文章的显示页面。

```
<?php
function boj_multisite_switch_page() {
	if ( is_multisite() ) {
		//switch to blog ID 3
		switch_to_blog( 3 );

		//create a custom Loop
		$RecentPosts = new WP_Query();
		$RecentPosts->query( 'posts_per_page=5' );

		//start the custom Loop
		while ( $RecentPosts->have_posts() ) :
			$recentPosts->the_post();

			//store the recent posts in a variable
			echo '<p><a href="' . get_permalink() . '">' .
			     get_the_title() . '</a></p>';

			endwhile;

			//restore the current site
			restore_current_blog();
		}
	}
?>
```

您始终需要使用 `is_multisite()` 函数检查来验证多站点是否启用。如果未启用多站点，`switch_to_blog()` 和 `restore_current_blog()` 函数将无法在您的插件中使用。接下来，使用 `switch_to_blog()` 函数切换到博客 ID 3。在此示例中，您硬编码了博客 ID，但这始终可以是由用户设置的动态变量。现在您已切换到要提取内容的站点，需要创建自定义循环来检索内容。

要创建自定义循环，您需要定义一个名为 `$recentPosts` 的变量并实例化 `wp_Query` 的一个实例。接下来设置查询参数；在此示例中，您将 `posts_per_page` 设置为 5。这将返回找到的五篇最新文章。现在 `wp_Query` 已定义，是时候执行循环并检索结果了。您可以使用 `have_posts()` 和 `the_post()` 函数来完成此操作。自定义循环将输出查询找到的文章。

最后一步是执行 `restore_current_blog()`。如果您未运行此函数，WordPress 将停留在您切换到的站点上。如果您在此之后执行其他循环，它们都将从博客 ID 3 提取内容，而不是从您当前查看的站点提取。

现在，当您访问插件设置页面时，将显示博客 ID 3 的最新五篇文章。查看整个插件：

![](img/faa0d738571cb7845db4182d73d9a51c_452_0.png)

```
<?php
/**
 * Plugin Name: Multisite Switch Example Plugin
 * Plugin URI: http://example.com/wordpress-plugins/my-plugin
 * Description: A plugin to demonstrate Multisite site switching
 * Version: 1.0
 * Author: Brad Williams
 * Author URI: http://wrox.com
 * License: GPLv2
 */
add_action( 'admin_menu', 'boj_multisite_switch_menu' );
function boj_multisite_switch_menu() {
//create custom top-level menu
```





add_menu_page( 'Multisite Switch', 'Multisite Switch',
'manage_options',
'boj-network-switch', 'boj_multisite_switch_page' );
}

function boj_multisite_switch_page() {
    if ( is_multisite() ) {
        //switch to blog ID 3
        switch_to_blog( 3 );

        //create a custom Loop
        $recentPosts = new WP_Query();
        $recentPosts->query( 'posts_per_page=5' );

        //start the custom Loop
        while ( $recentPosts->have_posts() ) :
            $recentPosts->the_post();

            //store the recent posts in a variable
            echo '<p><a href="' . get_permalink() . '">' .
                get_the_title() . '</a></p>';
        endwhile;

        //restore the current site
        restore_current_blog();
    }
}
?>

代码片段 boj-multisite-switch.php

这是一个基本示例，演示了在 Multisite 中 `switch_to_blog()` 功能的强大之处。

`switch_to_blog()` 函数不仅仅局限于站点内容。您还可以检索其他 WordPress 数据，包括小部件、侧边栏、菜单等。基本上，任何存储在内容数据库表（`wp_ID_tablename`）中的数据在使用 `switch_to_blog()` 函数时都可用。现在看几个示例。在以下示例中，您可以假设有一个 ID 为 3 的站点，并且要从该站点检索导航菜单。

<?php
//switch to blog ID 3
switch_to_blog( 3 );

//display the nav menu Main Menu
wp_nav_menu( 'Main Menu' );

//restore the current site
restore_current_blog();
?>

首先运行 switch_to_blog() 切换到站点 ID 3。接下来使用 wp_nav_menu() 函数显示站点中名为主菜单的菜单。最后运行 restore_current_blog() 函数以重置回您正在查看的站点。最终结果是在网络中运行此代码的任何位置显示在站点 3 上创建的导航菜单主菜单。

作为另一个示例，您也可以使用相同的方法轻松加载站点的侧边栏。

<?php
//switch to blog ID 34
switch_to_blog( 34 );

//load the primary sidebar
get_sidebar();

//restore the current site
restore_current_blog();
?>

需要注意的是，switch_to_blog() 仅限数据库。这意味着站点的插件不会包含在切换中。因此，如果站点 2 正在运行 Halloween Revenge 插件，并且您切换到站点 2，则除非在执行切换的站点上也激活了该插件，否则 Halloween Revenge 将不可用。

## 网络内容短代码示例

现在以切换示例为基础并集成短代码支持。此插件使您可以将短代码添加到文章中，定义要获取文章的博客 ID，并在您的文章或页面上显示。

首先使用在第 10 章“短代码 API”中介绍的 add_shortcode() 函数创建一个新短代码。

<?php
add_shortcode( 'network_posts', 'boj_multisite_network_posts' );
?>

新短代码将是 [network_posts]。接下来创建函数，以在文章或页面中使用短代码时生成要显示的网络文章。

<?php
function boj_multisite_network_posts( $attr ) {
    extract( shortcode_atts( array(
        'blogid' => '1',
        'num' => '5'
    ), $attr ) );

    if ( is_multisite() ) {
        $return_posts = '';

        //switch to site set in the shortcode
        switch_to_blog( absint( $blogid ) );

        //create a custom Loop
        $recentPosts = new WP_Query();
        $recentPosts->query( 'posts_per_page=' . absint( $num ) );

        //start the custom Loop
        while ( $recentPosts->have_posts() ) :
            $recentPosts->the_post();

            //store the recent posts in a variable
            $return_posts .= '<p><a href="' . get_permalink() . '">' . get_the_title() . '</a></p>';
        endwhile;

        //restore the current site
        restore_current_blog();

        //return the results to display
        return $return_posts;
    }
}
?>

该短代码可接受两个参数：blogid 和 num。这使用户可以设置要从网络中的哪个站点获取文章以及显示多少篇。和往常一样，在继续之前请先检查站点是否已启用 Multisite。

$return_posts 是存储要返回到短代码以供显示的所有文章的变量，因此首先将该变量设置为空以清空它。接下来使用 switch_to_blog() 函数切换到短代码中指定的站点。如果用户未设置特定的博客 ID，则它将默认为 1。

现在是时候创建自定义循环以检索要显示的文章了。您可以看到 posts_per_page 参数设置为 $num，该值在短代码中设置。如果用户未设置要显示的文章数量，则它默认为 5。接下来遍历加载的文章并将它们存储在 $return_posts 中。

自定义循环运行完毕后，您需要执行 restore_current_blog()。这会将站点重置回您正在查看的站点，而不是之前切换的站点。最后一步是返回 $return_posts。这会将文章或页面中的短代码替换为自定义循环结果。

现在您可以使用短代码（例如 [network_posts blogid='3' num='10']）轻松从网络中的任何站点检索文章。查看完整插件：

![](img/faa0d738571cb7845db4182d73d9a51c_456_0.png)

<?php
/**
Plugin Name: Multisite Switch Shortcode Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to aggregating content using a shortcode
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
Network: true
License: GPLv2
*/

add_shortcode( 'network_posts', 'boj_multisite_network_posts' );

function boj_multisite_network_posts( $attr ) {
    extract( shortcode_atts( array(
        "blogid" => '1',
        "num" => '5'
    ), $attr ) );

    if ( is_multisite() ) {
        $return_posts = '';

        //switch to site set in the shortcode
        switch_to_blog( absint( $blogid ) );

        //create a custom Loop
        $recentPosts = new WP_Query();
        $recentPosts->query( 'posts_per_page=' . absint( $num ) );

        //start the custom Loop
        while ( $recentPosts->have_posts() ) :
            $recentPosts->the_post();

            //store the recent posts in a variable
            $return_posts .= '<p><a href="' . get_permalink() .
                '">' . get_the_title() . '</a></p>';
        endwhile;

        //restore the current site
        restore_current_blog();

        //return the results to display
        return $return_posts;
    }
}
?>

代码片段 boj-multisite-shortcode.php

现在将切换短代码示例提升到一个新的水平，从网络中的多个站点检索文章并根据最新文章日期显示。与之前的示例一样，使用 add_shortcode() 函数在插件中注册短代码：

<?php
add_shortcode( 'latest_network_posts',
           'boj_multisite_latest_network_posts' );
?>

接下来创建您的自定义 boj_multisite_latest_network_posts() 函数：

<?php
function boj_multisite_latest_network_posts() {
    if ( is_multisite() ) {
        $return_posts = '';

和往常一样，请使用 is_multisite() 函数检查是否已启用 Multisite。您也可以将 $return_posts 设置为空以清空它。现在是时候检索文章了：

//get posts from current site
$local_posts = get_posts( 'numberposts=5' );

//switch to blog ID 3
switch_to_blog( 3 );

//get posts from another site
$network_posts = get_posts( 'numberposts=5' );

//restore the current site
restore_current_blog();

使用 get_posts() 函数从当前站点检索最新的五篇文章。接下来切换到站点 ID 3 并运行相同的 get_posts() 函数以从该站点检索最新的五篇文章。请注意，您正在将返回的数组值存储在单独的变量中：$local_posts 和 $network_posts。最后调用 restore_current_blog() 以重置回您当前所在的站点。

现在您已将每个站点的五篇文章存储在单独的数组中，需要将它们合并到一个数组中。

//merge the two arrays
$posts = array_merge( $local_posts, $network_posts );

现在您已有一个文章数组，需要根据文章日期对文章进行排序，以便按适当的逆序时间顺序排列，最新的文章排在最前面。使用 PHP usort() 函数根据您稍后将创建的自定义比较函数对数组进行排序。

//sort the post results by date
usort( $posts, 'boj_multisite_sort_posts_array' );




现在数组中的帖子已按正确顺序排列，您需要遍历结果并将其分配给 $return_posts 变量。

```
foreach ( $posts as $post ) {
    //store latest posts in a variable
    $return_posts .= $post->post_title . ' - posted on '
    .$post->post_date . '<br />';
}
```

使用标准的 foreach PHP 循环遍历结果。最后，通过短代码返回结果以供显示。

```
//return the results to display
return $return_posts;
}
}
```

最后一步是创建自定义函数 boj_multisite_sort_posts_array()，以按之前从 usort 函数中调用的日期对帖子数组进行排序。

```
//sort the array by date
function boj_multisite_sort_posts_array( $a, $b ) {
    //if dates are the same return 0
    if ( $a->post_date == $b->post_date )
        return 0;

    //ternary operator to determine which date is newer
    return $a->post_date < $b->post_date ? 1 : -1;
}
```

此函数仅比较两个值，并根据哪个值更大返回 1 或 -1。usort() 函数根据分配的数字进行排序。

查看完整的插件代码：

```php
<?php
/**
Plugin Name: Multisite Latest Network Posts Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: Display the latest posts from multiple sites
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/
add_shortcode( 'latest_network_posts',
'boj_multisite_latest_network_posts' );
function boj_multisite_latest_network_posts() {
    if ( is_multisite() ) {
        $return_posts = '';
        //get posts from current site
        $local_posts = get_posts( 'numberposts=5' );
        //switch to blog ID 3
        switch_to_blog( 3 );
        //get posts from another site
        $network_posts = get_posts( 'numberposts=5' );
        //restore the current site
        restore_current_blog();
        //merge the two arrays
        $posts = array_merge( $local_posts, $network_posts );
        //sort the post results by date
        usort( $posts, 'boj_multisite_sort_posts_array' );
        foreach ( $posts as $post ) {
            //store latest posts in a variable
            $return_posts .= $post->post_title . ' - posted on '
            .$post->post_date . '<br />';
        }
        //return the results to display
        return $return_posts;
    }
}
//sort the array by date
function boj_multisite_sort_posts_array( $a, $b ) {
    //if dates are the same return 0
    if ($a->post_date == $b->post_date)
        return 0;
    //ternary operator to determine which date is newer
    return $a->post_date < $b->post_date ? 1 : -1;
}
?>
```

使用 switch_to_blog() 时需要考虑的一点是性能。此函数可能会根据网络的大小对服务器造成严重的性能影响。每当使用此函数时，如果可能，最好缓存结果，而不是实时检索。这可以大大降低跨网络站点检索内容和其他数据时的服务器负载。缓存在第 16 章“调试和优化”中有详细介绍。

## 网络内容小部件示例

在多站点环境中工作时，另一个常见任务是创建一个小部件以显示网络中站点的最近帖子。您可以创建一个带有小部件的插件，以显示网络中任何站点的最近帖子。

```php
<?php
//widgets_init action hook to execute custom function
add_action( 'widgets_init', 'boj_multisite_register_widget' );

//register our widget
function boj_multisite_register_widget() {
    register_widget( 'boj_multisite_widget' );
}
?>
```

首先使用 widgets_init 动作钩子运行自定义函数以注册新小部件。在此示例中，新小部件将注册为 boj_multisite_widget。接下来，使用注册的小部件名称创建一个新类并扩展 WP_Widget。

```php
<?php
//boj_multisite_widget class
class boj_multisite_widget extends WP_Widget {

    //process our new widget
    function boj_multisite_widget() {
        $widget_ops = array( 'classname' => 'boj_multisite_widget',
            'description' => 'Display recent posts
            from a network site.' );
        $this->WP_Widget( 'boj_multisite_widget_posts',
            'Multisite Recent Posts',
            $widget_ops );
    }
}
?>
```

您还需定义小部件设置。将小部件名称设置为 Multisite Recent Posts，设置小部件功能的描述，以及显示小部件时将使用的自定义类名。

现在是创建小部件设置表单的时候了。此小部件包含三个设置：标题、加载最近帖子的站点以及要显示的帖子数量。

```php
//build our widget settings form
function form( $instance ) {
    global $wpdb;

    $defaults = array( 'title' => 'Recent Posts',
                   'disp_number' => '5' );
    $instance = wp_parse_args( (array) $instance, $defaults );
    $title = $instance['title'];
    $siteid = $instance['siteid'];
    $disp_number = $instance['disp_number'];
}
```

您将执行自定义数据库查询以检索网络博客 ID，因此需要将 `$wpdb` 定义为全局变量。小部件默认值在 `$defaults` 变量中设置；在此示例中，您将默认标题设置为 Recent Posts，将要显示的默认帖子数量设置为 5。接下来加载实例值，即您的小部件设置值。

加载小部件值后，您需要为小部件添加表单字段设置。第一个字段是一个文本字段，用于存储将显示的小部件标题：

```php
//title textfield widget option
echo '<p>Title: <input class="widefat" name="' . $this->get_field_name( 'title' ) . '" id="' . $this->get_field_name( 'title' ) . '" type="text" value="' . esc_attr( $title ) . '" /></p>';
```

与往常一样，在显示用户输入的数据时，您需要使用适当的转义函数，在此示例中使用 `esc_attr()` 来显示 `$title` 值。

接下来要添加的字段是一个选择表单，用于选择要从网络中哪个站点显示最近帖子。要创建此表单字段，您需要检索网络中所有公共博客 ID 的列表。创建自定义查询以检索 ID。

```php
//get a list of all public blog IDs
$sql = "SELECT blog_id FROM $wpdb->blogs
        WHERE public = '1' AND archived = '0' AND mature = '0'
        AND spam = '0' AND deleted = '0'";

$blogs = $wpdb->get_col( $wpdb->prepare( $sql ) );
```

该查询检索多站点网络中所有公共博客 ID，并将其以数组形式存储在 `$blogs` 变量中。获取博客 ID 后，您需要遍历结果以构建选择列表。

```php
if ( is_array( $blogs ) ) {
    echo '<p>';
    echo 'Site to display recent posts:';
    echo "<select name='" . $this->get_field_name( 'siteid' ) . "' class='widefat' >";
//loop through the blog IDs
foreach ( $blogs as $blog ) {
    //display each site as an option
    echo '<option value="' . $blog . "' "
        .selected( $blog, $siteid )
        .">' . get_blog_details( $blog )->blogname
        . '</option>';
}
echo '</select>';
}
```

在处理数组之前，验证它确实是一个数组是一种良好的做法。您可以使用 PHP 函数 `is_array()` 来实现这一点。确认 `$blogs` 是一个数组后，您可以显示选项文本和选择字段。要将每个站点显示为选项，请遍历数组值。使用 `get_blog_details()` 函数在选项字段中显示站点名称。存储博客 ID 的 `$blog` 变量设置为选项字段的值。

要显示的最后一个表单字段是帖子数量选项。

```php
// number to display textfield widget option
echo '<p><label for="display_number">' . __( 'Number of posts to display:', 'wptrt' )
    .'</label><input class="widefat" id="' . $this->get_field_name( 'disp_number' ) . '" name="' . $this->get_field_name( 'disp_number' ) . '" type="text" value="' . esc_attr( $disp_number ) . '" /></p>';
}
```

![](img/faa0d738571cb7845db4182d73d9a51c_462_0.png)

图 15-2

与之前的标题选项一样，这是一个标准文本表单字段，用于存储要显示的帖子数量。这是最后一个小部件表单字段，因此请务必使用 ) 关闭函数。现在，您的小部件设置表单已创建，如图 15-2 所示。

接下来，您需要使用更新小部件类函数保存小部件设置。

```php
// save the widget settings
function update( $new_instance, $old_instance ) {
    $instance = $old_instance;
    $instance['title'] = strip_tags( $new_instance['title'] );
    $instance['siteid'] = absint( $new_instance['siteid'] );
    $instance['disp_number'] = absint( $new_instance['disp_number'] );
    return $instance;
}
```

小部件类将为您处理选项的保存。请务必对小部件设置进行消毒处理。`siteid` 和 `disp_number` 都应始终是数字，因此请使用 `absint()` 函数验证设置是否为正整数。

最后一步是显示小部件。




```
//display the widget
function widget( $args, $instance ) {
    extract( $args );

    echo $before_widget;

    // Load the widget options
    $title = apply_filters( 'widget_title', $instance['title'] );
    $siteid = empty( $instance['siteid'] ) ? 1 : $instance['siteid'];
    $disp_number = empty( $instance['disp_number'] ) ? 5 : $instance['disp_number'];

    //display the widget title
    if ( !empty( $title ) ) { echo $before_title . $title . $after_title; }

    echo '<ul>';
```

首先，提取 `$args` 变量以访问全局主题值，如 `$before_widget` 和 `$after_widget`。接下来加载小部件设置。`$siteid` 和 `$disp_number` 变量都使用三元运算符来设置它们的值。这意味着如果选项值为空，它将被设置为默认值。`$siteid` 默认为 1，`$disp_number` 默认为 5。

现在显示 `$title`，由 `$before_title` 和 `$after_title` 全局主题值包围。现在是时候显示小部件中保存的站点的最近文章了。

```
//switch to site saved
switch_to_blog( absint( $siteid ) );

//create a custom loop
$recentPosts = new WP_Query();
$recentPosts->query( 'posts_per_page=' .
    absint( $disp_number ) );

//start the Custom Loop
while ( $recentPosts->have_posts() ) :
    $recentPosts->the_post();

//display the recent post title with link
    echo '<li><a href="' . get_permalink() . '">'
    . get_the_title() . '</a></li>';

endwhile;

//restore the current site
restore_current_blog();

echo '</ul>';
echo $after_widget;

}
}
```

使用 switch_to_blog() 函数，小部件切换到小部件设置中保存的站点。加载站点后，使用 WP_Query 类创建自定义循环。posts_per_page 查询参数由 $disp_number 小部件设置定义。最近文章使用 while 循环显示在无序列表中。循环完成后，需要使用 restore_current_blog() 恢复当前站点。

您现在有了一个多站点小部件，可以轻松显示网络中任何站点的文章！这个简单示例展示了在 WordPress 多站点网络中聚合内容的强大功能，以及完成此操作有多么容易。

![](img/faa0d738571cb7845db4182d73d9a51c_464_0.png)

```
<?php
/**
 * Plugin Name: Multisite Recent Posts Widget
 * Plugin URI: http://example.com
 * Description: Retrieves the most recent posts in a Multisite network
 * Author: Brad Williams
 * Author URI: http://wrox.com
 * Version: 1.0
 */
/*widgets_init action hook to execute custom function
add_action( 'widgets_init', 'boj_multisite_register_widget' );
//register our widget
function boj_multisite_register_widget() {
    register_widget( 'boj_multisite_widget' );
}
//boj_multisite_widget class
class boj_multisite_widget extends WP_Widget {
    //process our new widget
    function boj_multisite_widget() {
    $widget_ops = array( 'classname' => 'boj_multisite_widget',
                        'description' => 'Display recent posts from a network site.' );
    $this->WP_Widget( 'boj_multisite_widget_posts',
                        'Multisite Recent Posts', $widget_ops );
    }
//build our widget settings form
function form( $instance ) {
    global $wpdb;
    $defaults = array( 'title' => 'Recent Posts',
                        'disp_number' => '5' );
    $instance = wp_parse_args( (array) $instance, $defaults );
    $title = $instance['title'];
    $siteid = $instance['siteid'];
    $disp_number = $instance['disp_number'];
    //title textfield widget option
```

```
echo '<p>Title: <input class="widefat" name="" .$this->get_field_name( 'title' ) . '" type="text" value="' . esc_attr( $title ) . '" /></p>';
```

```
//get a list of all public blog IDs
$sql = "SELECT blog_id FROM $wpdb->blogs
WHERE public = '1' AND archived = '0' AND mature = '0'
AND spam = '0' AND deleted = '0'; ";
$blogs = $wpdb->get_col( $wpdb->prepare( $sql ) );
```

```
if ( is_array( $blogs ) ) {
echo '<p>';
echo 'Site to display recent posts';
echo '<select name="' .$this->get_field_name('siteid')
. '" class="widefat" >';
//loop through the blog IDs
foreach ( $blogs as $blog )
{
//display each site as an option
echo '<option value="' .$blog . '" .
.selected( $blog, $siteid )
. '>' .get_blog_details( $blog )->blogname
. '</option>';
}
echo '</select>';
echo '</p>';
}
```

```
//number to display textfield widget option
echo '<p>Number to display: <input class="widefat" name="" .$this->get_field_name( 'disp_number' ) . '" type="text"
value="' .esc_attr( $disp_number ) . '" /></p>';
}
```

```
//save the widget settings
function update( $new_instance, $old_instance ) {
$instance = $old_instance;
$instance['title'] = strip_tags( $new_instance['title'] );
$instance['siteid'] = absint( $new_instance['siteid'] );
$instance['disp_number'] =
absint( $new_instance['disp_number'] );
return $instance;
}
```

```
//display the widget
function widget( $args, $instance ) {
```

```
extract( $args );

echo $before_widget;

//load the widget options
$title = apply_filters( 'widget_title', $instance['title'] );
$siteid = empty( $instance['siteid'] ) ? 1 :
    $instance['siteid'];
$disp_number = empty( $instance['disp_number'] ) ? 5 :
    $instance['disp_number'];

//display the widget title
if ( !empty( $title ) ) { echo $before_title . $title
    . $after_title; }

echo '<ul>';

//switch to site saved
switch_to_blog( absint( $siteid ) );

//create a custom loop
$recentPosts = new WP_Query();
$recentPosts->query( 'posts_per_page='
    .absint( $disp_number ) );

//start the custom loop
while ( $recentPosts->have_posts() ) :
    $recentPosts->the_post();

//display the recent post title with link
echo '<li><a href="' .get_permalink() . '">'
    .get_the_title() . '</a></li>';

endwhile;

//restore the current site
restore_current_blog();

echo '</ul>';
echo $after_widget;

}
?>
```

代码片段 boj-multisite-widget.php

## 创建新站点

您可以轻松在 WordPress 管理面板的多站点网络中创建新站点。但是，如果您想在插件中创建新站点怎么办？一如既往，有一个函数可以做到这一点，它叫做 wpmu_create_blog()。

```
<?php wpmu_create_blog( $domain, $path, $title,
$user_id, $meta, $blog_id ); ?>
```

此函数接受六个参数：

- `$domain` — 新站点的域。
- `$path` — 新站点的路径。这是子目录或子域名，具体取决于您使用的设置。
- `$title` — 新站点的标题。
- `$user_id` — 将担任站点管理员的用户帐户的用户 ID。
- `$meta` — 其他元信息。
- `$blog_id` — 要创建的站点的博客 ID。

唯一必需的参数是前四个；最后两个是可选的。如果新站点创建成功，该函数将返回新创建的博客 ID。

如您所见，该函数以 wpmu_ 开头。许多多站点函数曾是 WordPress MU 的一部分，在两个代码库合并之前。这些函数名称可以包含 wpmu_ 或 blog，以支持向后兼容性。

作为示例，创建一个插件，使用户能够在 WordPress 多站点中创建站点。首先，为插件页面创建一个自定义顶级菜单。

```
<?php
add_action( 'admin_menu', 'boj_multisite_create_menu' );
function boj_multisite_create_menu() {
//create custom top-level menu
add_menu_page( 'Multisite Create Site Page',
'Multisite Create Site',
'manage_options', 'boj-network-create',
'boj_multisite_create_sites_page' );
}
?>
```

现在创建函数以显示创建新站点的表单。

```
<?php
function boj_multisite_create_sites_page() {
//check if multisite is enabled
if ( is_multisite() ) {
```

如往常一样，在使用任何多站点特定函数之前，您需要验证多站点是否已启用。接下来添加代码以检索提交的表单字段，并使用这些值在网络中创建新站点：

```
<?php
//if the form was submitted lets process it





```
if ( isset( $_POST['create_site'] ) ) {
    //populate the variables based on form values
    $domain = esc_html( $_POST['domain'] );
    $path = esc_html( $_POST['path'] );
    $title = esc_html( $_POST['title'] );
    $user_id = absint( $_POST['user_id'] );

    //verify the required values are set
    if ( $domain && $path && $title && $user_id ) {
        //create the new site in WordPress
        $new_site = wpmu_create_blog( $domain, $path,
            $title, $user_id );

        //if successfully display a message
        if ( $new_site ) {
            echo '<div class="updated">New site '
                .$new_site. ' created successfully!</div>';
        }
    }
    //if required values are not set display an error
    else {
        echo '<div class="error">'
            .'New site could not be created.'
            .'Required fields are missing.</div>';
    }
}
?>
```

首先检查 `$_POST['create_site']` 是否已设置。仅在表单提交后才会设置此值。接下来根据表单条目填充变量。请注意，您将使用正确的转义函数来验证从表单提交的数据是否已正确转义。

接下来验证 `$domain`、`$path`、`$title` 和 `$user_id` 是否都有值，因为在使用 `wpmu_create_blog()` 创建站点时，它们是必填字段。如果未填写这些值，将显示错误消息。验证所有值都存在后，即可执行 `wpmu_create_blog()` 函数来创建新站点。如果站点创建成功，变量 `$new_site` 将包含新创建站点的 ID，并显示成功消息。

最后一步是为新站点字段创建表单。

```
<div class="wrap">
    <h2>Create New Site</h2>
    <form method="post">
    <table class="form-table">
    <tr valign="top">
```

```
<th scope="row">
<label for="fname">Domain</label>
</th>
<td><input maxlength="45" size="25" name="domain"
value="<?php echo DOMAIN_CURRENT_SITE; ?>*" /></td>
</tr>
<tr valign="top">
<th scope="row"><label for="fname">Path</label></th>
<td><input maxlength="45" size="10" name="path" /></td>
</tr>
<tr valign="top">
<th scope="row">
<label for="fname">Title</label>
</th>
<td><input maxlength="45" size="25" name="title" /></td>
</tr>
<tr valign="top">
<th scope="row">
<label for="fname">User ID</label>
</th>
<td><input maxlength="45" size="3" name="user_id" /></td>
</tr>
<tr valign="top">
<td>
<input type="submit" name="create_site"
value="Create Site" class="button-primary" />
<input type="submit" name="reset"
value="Reset" class="button-secondary" />
</td>
</tr>
</table>
</form>
</div>
```

这是一个相当基本的表单，用于接受创建新站点所需的参数。

![](img/faa0d738571cb7845db4182d73d9a51c_469_0.png)

```
<?php
/**
Plugin Name: Multisite Create Site Example Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to demonstrate creating sites in Multisite
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
```

```
License: GPLv2
/*

add_action( 'admin_menu', 'boj_multisite_create_menu' );

function boj_multisite_create_menu() {
    //create custom top-level menu
    add_menu_page( 'Multisite Create Site Page',
        'Multisite Create Site',
        'manage_options', 'boj-network-create',
        'boj_multisite_create_site_settings' );
}

function boj_multisite_create_site_settings() {
    //check if multisite is enabled
    if ( is_multisite() ) {
        //if the form was submitted lets process it
        if ( isset( $_POST['create_site'] ) ) {
            //populate the variables based on form values
            $domain = esc_html( $_POST['domain'] );
            $path = esc_html( $_POST['path'] );
            $title = esc_html( $_POST['title'] );
            $user_id = absint( $_POST['user_id'] );

            //verify the required values are set
            if ( $domain && $path && $title && $user_id ) {
                //create the new site in WordPress
                $new_site = wpmu_create_blog( $domain, $path,
                    $title, $user_id );

                //if successfully display a message
                if ( $new_site ) {
                    echo '<div class="updated">New site '
                    . $new_site . ' created successfully!</div>';
                }
            }
            //if required values are not set display an error
            } else {
                echo '<div class="error">New site could not be created. Required fields are missing</div>';
            }
        }
    }
}
```

```
?>
<div class="wrap">
<h2>Create New Site</h2>
<form method="post">
<table class="form-table">
<tr valign="top">
<th scope="row">
<label for="fname">Domain:</label>
</th>
<td><input maxlength="45" size="25" name="domain"
value="<?php echo DOMAIN_CURRENT_SITE; ?>*" />
</td>
</tr>
<tr valign="top">
<th scope="row"><label for="fname">Path:</label></th>
<td><input maxlength="45" size="10" name="path" />
</td>
</tr>
<tr valign="top">
<th scope="row"><label for="fname">Title:</label></th>
<td><input maxlength="45" size="25" name="title" />
</td>
</tr>
<tr valign="top">
<th scope="row">
<label for="fname">User ID:</label>
</th>
<td><input maxlength="45" size="3" name="user_id" />
</td>
</tr>
<tr valign="top">
<td>
<input type="submit" name="create_site"
value="Create Site" class="button-primary" />
<input type="submit" name="reset" value="Reset"
class="button-secondary" />
</td>
</tr>
</table>
</form>
</div>
<?php
} else {
echo '<p>Multisite is not enabled</p>';
}
}
?>
```

还有一种简单方法可以更新站点状态。如果您想动态归档站点，或将站点标记为垃圾站点，这非常有用。为此，请使用 `update_blog_status()` 函数。

```
<?php update_blog_status( $blog_id, $pref, $value, $refresh ); ?>
```

该函数接受四个参数：

- $blog_id — 要更新的站点的博客 ID
- $pref — 要更新的状态类型
- $value — 状态的新值
- $refresh — 是否刷新站点详细信息缓存

前三个参数是必填的。$pref 参数是要更新的状态，接受 site_id、domain、path、registered、last_updated、public、archived、mature、spam、deleted 和 lang_id。在本示例中，您将网络中的某个站点更新为归档状态。

```
<?php update_blog_status( $blog_id, 'archived', 1 ); ?>
```

## 多站点站点选项

多站点中的选项存储方式与标准 WordPress 类似，但使用一组不同的函数：

- add_blog_option() — 创建新选项
- update_blog_option() — 更新选项，如果不存在则创建
- get_blog_option() — 加载已存在的站点选项
- delete_blog_option() — 删除站点选项

这组函数与标准选项函数的主要区别在于，您需要向每个函数传递博客 ID 参数。函数将切换到指定的站点，处理选项任务，然后切换回当前站点。

```
<?php add_blog_option( $blog_id, $key, $value ); ?>
```

$blog_id 是要向其添加选项的站点 ID。$key 是要添加的选项名称，$value 是新选项的值。

加载站点选项同样简单。使用 `get_blog_option()` 函数，您可以加载所需的任何站点特定选项。

```
<?php
$blog_id = 3;
echo '<p>Site ID: ' . $blog_id . '</p>';
echo '<p>Site Name: ' . get_blog_option( $blog_id, 'blogname' ) . '</p>'
. '</p>';
echo '<p>Site URL: ' . get_blog_option( $blog_id, 'siteurl' ) . '</p>';
?>
```

## 网络中的用户

多站点网络中的用户与标准 WordPress 中的工作方式略有不同。如果在网络设置中启用了“允许新注册”，则您网站的访问者可以在 WordPress 中注册新帐户。主要区别在于，您网络中的每个站点可以拥有不同的用户集。用户在网络中的不同站点上也可以拥有不同的角色。用户不会自动成为您网络中每个站点的成员，而是成为您网络中主（第一个）站点的成员。例如，如果您的网络包含两个站点，一个是 Halo Blog，另一个是 Tekken Blog，那么任何注册的用户都将是 Halo Blog 的成员，但不是 Tekken Blog 的成员。

在执行任何站点特定代码之前，您应该验证登录的用户是否是该站点的成员。多站点提供多个用于处理用户的函数。要验证用户是否是站点成员，请使用 `is_blog_user()` 函数：

```
<?php is_blog_user( $blog_id ) ?>
```

该函数接受一个参数 $blog_id，该参数是可选的。如果未指定该参数，则默认为您当前所在的博客。

```
<?php
if ( is_blog_user() ) {
    //user is a member of this site
} ?>
```

如果您想验证用户是否是网络中其他站点的成员，也可以指定博客 ID：

```
<?php
if ( is_blog_user( 3 ) ) {
    //user is a member of blog ID 3
} ?>
```

现在您了解了如何检查用户是否是站点成员，接下来看看如何向站点添加成员。在多站点中，您使用 `add_user_to_blog()` 函数将 WordPress 中的任何用户添加到您网络中的特定站点。

```
<?php add_user_to_blog( $blog_id, $user_id, $role ); ?>
```

该函数接受三个参数：

- $blog_id — 要向其添加用户的站点 ID
- $user_id — 要添加的用户 ID
- $role — 用户在站点上将拥有的用户角色

查看工作示例：

```
<?php
$blog_id = 18;
```



```php
$user_id = 4;
$role = 'editor';
add_user_to_blog( $blog_id, $user_id, $role );
?>
```

现在构建一个真实世界的示例插件。此插件会自动将已登录用户添加到您网络中访问的任何站点。如果您希望用户成为网络中每个站点的成员，而无需手动将他们添加到每个站点，这非常有用。

首先使用 init 动作钩子来执行您的自定义函数，以将用户添加到站点：

```php
<?php
add_action( 'init', 'boj_multisite_add_user_to_site' );
?>
```

接下来创建 boj_multisite_add_user_to_site() 函数来添加用户。

```php
<?php
function boj_multisite_add_user_to_site() {
//verify user is logged in before proceeding
if ( !is_user_logged_in() )
return false;
//load current blog ID and user data
global $current_user, $blog_id;
//verify user is not a member of this site
if ( !is_blog_user() ) {
//add user to this site as a subscriber
add_user_to_blog( $blog_id, $current_user->ID, 'subscriber' );
}
}
?>
```

第一步是验证用户是否已登录，如果未登录则返回 false 并退出函数。验证用户已登录后，调用全局变量 $current_user 和 $blog_id。这些变量存储当前登录用户的数据以及用户当前正在查看的博客 ID。接下来确认用户是否已经是他们正在查看的站点的成员。如果用户已经是成员，则没有必要再次添加他们。

最后一步是使用 add_user_to_blog() 函数将用户添加到站点。您需要传入博客 ID、当前用户 ID 以及用户在站点上分配的角色，在此示例中为 subscriber。就这样！要使此插件在整个网络中运行，您需要将其上传到 /mu-plugins 目录，或在网络管理 > 插件页面中网络激活该插件。这将强制插件在网络中的所有站点上运行。

## 审查整个插件：

```php
<?php
/**
Plugin Name: Multisite Auto-Add User to Site
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: Plugin automatically adds the user to any site they visit
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/
add_action( 'init', 'boj_multisite_add_user_to_site' );
function boj_multisite_add_user_to_site() {
//verify user is logged in before proceeding
if ( !is_user_logged_in() )
return false;
//load current blog ID and user data
global $current_user, $blog_id;
//verify user is not a member of this site
if ( !is_blog_user() ) {
//add user to this site as a subscriber
add_user_to_blog( $blog_id, $current_user->ID, 'subscriber' );
}
}
?>
```

代码片段 boj-multisite-add-users.php

与添加用户一样简单，您也可以使用 remove_user_from_blog() 函数从站点中移除用户。

```php
<?php remove_user_from_blog( $user_id, $blog_id, $reassign ); ?>
```

此函数接受三个参数：

- $user_id — 您要移除的用户 ID
- $blog_id — 要从中移除用户的博客 ID
- $reassign — 要将文章重新分配给的用户 ID

查看工作示例：

```php
<?php
$user_id = 4;
$blog_id = 18;
$reassign = 1;

remove_user_from_blog( $user_id, $blog_id, $reassign );
?>
```

> 请记住，在 Multisite 中从站点添加或移除用户并不是在 WordPress 中实际创建或删除用户，而是将他们添加为该站点的成员或将其移除。

使用 Multisite 用户时的另一个有用函数是 get_blogs_of_user()。此函数检索指定用户是其成员的所有站点的站点信息。

```php
<?php
$user_id = 1;
$user_sites = get_blogs_of_user( $user_id );
print_r( $user_sites );
?>
```

运行此代码示例将返回一个对象数组：

```php
Array
(
    [1] => stdClass Object
    (
        [userblog_id] => 1
        [blogname] => Main Site
        [domain] => example.com
        [path] => /
        [site_id] => 1
        [siteurl] => http://example.com
    )

    [2] => stdClass Object
    (
        [userblog_id] => 2
        [blogname] => Halloween Revenge
        [domain] => example.com
        [path] => /myers/
        [site_id] => 1
        [siteurl] => http://example.com/myers
    )

    [8] => stdClass Object
    (
        [userblog_id] => 8
        [blogname] => Freddy Lives
        [domain] => example.com
        [path] => /kruger/
        [site_id] => 1
        [siteurl] => http://example.com/kruger
    )
}
```

您也可以使用 foreach 循环来显示数组中的特定数据：

```php
<?php
$user_id = 1;
$user_sites = get_blogs_of_user( $user_id );
foreach ( $user_sites AS $user_site ) {
    echo '<p>'.$user_site->siteurl . '</p>';
}
?>
```

## Multisite 超级管理员

Multisite 还引入了一种新的用户角色：超级管理员。超级管理员用户可以访问 WordPress 的网络管理部分。这是管理所有网络设置、主题、插件等的地方。超级管理员对网络中的每个站点都有完全控制权，而普通管理员只能管理其特定站点。

在 Multisite 中，您可以使用 grant_super_admin() 函数轻松将现有用户分配给超级管理员角色。此函数只接受一个参数，即您要授予超级管理员权限的用户 ID。

```php
<?php
$user_id = 4;
grant_super_admin( $user_id );
?>
```

与授予超级管理员权限一样快，您也可以使用 revoke_super_admin() 函数同样轻松地撤销这些权限。此函数也只接受一个参数，即要撤销超级管理员身份的用户 ID。

```php
<?php
$user_id = 4;
revoke_super_admin( $user_id );
?>
```

这两个函数都位于 wp-admin/includes/ms.php 中。这意味着这些函数默认情况下在您站点的公共侧不可用，只能在管理侧使用。

例如，如果您尝试使用短代码调用其中任何一个函数，您将收到 Call to Undefined Function PHP 错误。

要列出 Multisite 中的所有超级管理员，请使用 get_super_admins() 函数。此函数返回您网络中所有超级管理员用户名的数组。

```php
<?php
$all_admins = get_super_admins();
print_r( $all_admins );
?>
```

这将返回以下超级管理员数组：

```php
Array
(
    [0] => admin
    [1] => brad
)
```

您也可以轻松检查特定用户的 ID 以确定他们是否是您网络中的超级管理员。为此，请使用 is_super_admin() 函数。

```php
<?php
$user_id = 1;

if ( is_super_admin( $user_id ) ) {
    echo 'User is Super admin';
}
?>
```

## 检查站点所有者

您 Multisite 网络中的每个站点都有一个站点所有者。此所有者由站点选项中存储的管理员电子邮件地址定义，并在您网络中创建新站点时设置。如果您允许开放站点注册，创建站点的用户将被设置为站点所有者。如果您在仪表板中创建了站点，可以在创建时设置所有者的电子邮件。

在某些情况下，您可能需要检索站点所有者及其相应的用户数据。以下是一个示例，说明如何操作。

```php
<?php
$blog_id = 3;
$admin_email = get_blog_option( $blog_id, 'admin_email' );
$User_info = get_user_by( 'email', $admin_email );
print_r( $User_info );
?>
```

首先，使用 get_blog_option() 函数检索博客 ID 3 的 admin_email 值。接下来，使用 get_user_by() 函数根据管理员电子邮件检索用户数据。此函数允许您通过用户 ID、别名、电子邮件或登录名检索用户数据。在此示例中，使用管理员电子邮件加载用户数据。结果如下所示：

```php
stdClass Object
(
    [ID] => 3
    [user_login] => freddy
    [user_pass] => $P$BOVRNh0UbBn/4YqMf8E13OZM2PGKfgl
    [user_nicename] => Freddy Kruger
    [user_email] => freddy@example.com
    [user_url] =>
    [user_registered] => 2011-10-31 19:00:00
    [user_activation_key] =>
    [user_status] => 0
    [display_name] => Freddy
    [spam] => 0
    [deleted] => 0
    [first_name] => Freddy
    [last_name] => Kruger
    [nickname] => fredster
    [description] =>
    [rich_editing] => true
    [comment_shortcuts] => false
    [admin_color] => fresh
    [use_ssl] => 0
    [show_admin_bar] =>
    [yim] =>
    [jabber] =>
    [source_domain] => example.com
    [primary_blog] => 3
    [wp_3_capabilities] => Array
    (
        [administrator] => 1
    )

    [wp_3_user_level] => 10
    [user_firstname] => Freddy
    [user_lastname] => Kruger
    [user_description] =>
)
```

如您所见，站点管理员账户返回了大量有用的用户信息。

## 网络统计

Multisite 提供了一些函数来生成有关您网络的统计信息。get_user_count() 函数返回 WordPress 中注册的用户总数。get_blog_count() 函数返回您网络中的站点总数。您也可以使用 get_sitestats() 函数一次在数组中检索这两个值。

```php
<?php
$user_count = get_user_count();
```





```php
echo '<p>Total users: ' . $user_count . '</p>';

$blog_count = get_blog_count();
echo '<p>Total sites: ' . $blog_count . '</p>';

$network_stats = get_sitestats();
print_r( $network_stats );
?>
```

## 多站点数据库架构

WordPress 多站点功能与标准 WordPress 具有不同的数据库架构。在更新或启用多站点功能时，WordPress 会在您的数据库中创建支持多站点功能所需的表。

### 多站点特定表

WordPress 在集中式表中存储全局多站点设置。这些表仅在激活和安装多站点时安装，不包括 _wp_users_ 和 _wp_usermeta_。

- wp_blogs — 存储多站点中创建的每个站点。
- wp_blog_versions — 存储网络中每个站点的当前数据库版本。
- wp_registration_log — 记录在 WordPress 中注册并激活的所有用户日志。
- wp_signups — 存储使用 WordPress 注册流程注册的用户和站点。
- wp_site — 存储主站点的地址信息。
- wp_sitecategories — 如果启用了全局术语，它们将存储在此表中。
- wp_sitemeta — 存储主站点的各种选项数据，包括超级管理员账户。
- wp_users — 存储在 WordPress 中注册的所有用户。
- wp_usermeta — 存储 WordPress 中用户账户的所有元数据。

您可能会注意到此列表中缺少一些重要的 WordPress 表。其余为多站点创建的表是站点特定表。

### 站点特定表

网络中的每个站点都有站点特定的数据库表。这些表存储特定于该单个站点的内容和设置。请记住，这些表的前缀是 wp-config.php 中定义的 $table_prefix，后跟 $blog_id 和表名。

- wp_1_commentmeta
- wp_1_comments
- wp_1_links
- wp_1_options
- wp_1_postmeta
- wp_1_posts
- wp_1_terms
- wp_1_term_relationships
- wp_1_term_taxonomy

正如您所见，这些表会导致数据库大小迅速增长。这就是为什么 WordPress 多站点的唯一限制是为站点网络提供动力的服务器资源。如果您的网络包含 1,000 个站点，您的数据库将拥有超过 9,000 个表。显然，这不适合托管在小型共享主机账户上。

## 摘要

WordPress 多站点功能具有无限的可能性。启用多站点为创建精彩的站点网络敞开了大门。这也借助额外的多站点功能和函数，为您的插件打开了新的大门。

在为 WordPress 开发插件时，您需要在多站点环境中测试插件以验证其兼容性。由于多站点功能现在默认包含在每个 WordPress 下载中，越来越多的用户正在将其标准站点转换为多站点，以利用快速站点部署功能和网络功能。

## 16
## 调试与优化

### 本章内容

- 保持与 WordPress 同步更新
- 调试您的插件
- 记录调试错误
- 缓存数据以获得最佳速度

您可以通过多种方式调试和优化代码。WordPress 提供了几种易于使用的工具，使插件开发者的工作更轻松。社区中最大的问题之一是，许多插件开发者根本不使用这些基本技术，留下了大量改进空间。

在本章中，您将学习如何处理过时版本的 WordPress、调试插件问题，以及缓存（存储）数据以供日后使用。本章介绍的主题都是您可以用来构建更好插件的简单功能。

### 支持旧版本（不支持）

作为开发者，很容易认为应该与旧版本软件保持向后兼容。这样做通常可以覆盖尽可能广泛的受众并取悦用户。

然而，WordPress 关于与旧版本保持兼容的理念却截然不同。在 WordPress 开发社区中，向后兼容有时甚至会被看不起。用户应保持使用软件的最新版本。这一理念归结为几个关键点。

- 用户在 WordPress 管理屏幕顶部会看到“更新提醒”，提示他们进行更新。
- 更新方式多种多样。用户甚至可以直接从 WordPress 管理后台点击几下鼠标完成更新。
- WordPress 核心发布周期频繁，通常每三到四个月一次。
- WordPress 不为旧版本维护安全更新。使用最新版本是确保您使用最安全 WordPress 版本的唯一方式。

出于这些原因，开发者在开发公开可用的插件时，应预期用户尽可能保持最新版本。

过于超前于用户也可能是一件坏事。为用户提供过渡时间以在新 WordPress 版本之间切换的某些向后兼容性是良好做法。一个经验法则是保持一个主要发布周期的向后兼容性。这样，您既能跟上新的 WordPress 功能，又能为用户更新预留三到四个月的窗口期。

某些插件仅因为未使用新函数而天然具备向后兼容性。但是，如果您的插件利用了新版本中的某个函数，可以使用 PHP 函数 function_exists() 在执行特定函数之前检查用户是否使用最新版本。

假设您想使用 WordPress 3.1 的函数 get_users()，同时又希望与仍在使用 WordPress 3.0 的用户保持兼容。您的代码如下所示。

```
<?php
/* If the get_users() function is available. */
if ( function_exists( 'get_users' ) ) {
    /* Use the get_users() function. */
    $users = get_users();
}
/* If the get_users() function is not available. */
else {
    /* Perform alternate functionality. */
}
?>
```

此代码片段使用 function_exists() 检查 get_users() 函数是否存在。如果存在，则表示用户使用的是 WordPress 3.1 或更高版本，插件可以使用 get_users() 函数。如果函数不存在，插件可以回退到替代方式来处理该功能。

### 跟上 WordPress 开发动态

要成为 WordPress 平台的优秀插件开发者，跟上 WordPress 开发动态至关重要。WordPress 正在不断开发中。核心代码提交者或贡献者每天都在思考或编写解决旧问题、新功能的方案，或提出关于 WordPress 发展方向的不同想法。这是一个拥有众多组成部分和信息渠道的庞大社区。

至少，您需要跟上 WordPress 核心代码的开发。对插件开发者的一些好处如下：

- 跟上可供使用的新功能和新函数
- 了解旧函数何时被弃用或移除
- 了解何时存在影响您插件的 WordPress 错误

跟上 WordPress 开发动态对于开发最佳插件至关重要。引入新功能或新函数时，您有时可以删除许多代码行。当函数被弃用时，您可以清理旧功能并用新功能替换。此外，您可以通过不为阻碍插件开发的 WordPress 错误编写变通方案，来让自己的工作更轻松。

您还应该了解 WordPress 内部如何处理发布。理解这一简单概念可以帮助您知道何时需要审视插件以查看是否需要更新。发布分为两种类型：主要版本和点版本（或次要版本）。

- 主要版本以 3.0、3.1 和 3.2 的形式出现。这些版本每隔几个月发布一次，包含新功能、新函数和错误修复。主要版本之间会有许多代码更改。
- 点版本是主要版本之间的次要版本。在 3.1 和 3.2 主要版本之间，您可能会有 3.1.1、3.1.2 等版本。这些版本通常是错误修复和安全版本。新函数很少添加。

参与 WordPress 社区有助于您的插件开发。许多网站和博客都在跟踪 WordPress 的开发和趋势。但是，跟踪开发最重要的地方是 WordPress 问题和开发跟踪器：http://core.trac.wordpress.org。最新的开发工作就在这里进行。

了解系统的工作原理可能需要一些时间，但一旦掌握，您可能会发现自己也参与到了 WordPress 开发中。开始学习系统的最佳方法是简单地开始阅读网站上的每个工单并跟踪开发流程。

> 要成为一名优秀的插件开发者，很难找到比参与核心 WordPress 开发更好的方式。它能帮助您掌握新功能，并让您深入了解核心代码。

### 弃用的函数

弃用的函数是指正在从 WordPress 中逐步淘汰的函数。它已被明确标记为开发者不应再在插件中使用的内容。通常，弃用的函数都有替代函数。PHP 函数并非 WordPress 中唯一被弃用的内容。有时，文件以及函数参数或参数也会被弃用。





通常可以在 WordPress 用于存放这些函数的几个文件之一中找到已弃用的函数。

- wp-includes/deprecated.php — 通用已弃用函数
- wp-includes/ms-deprecated.php — 已弃用的多站点函数
- wp-includes/pluggable-deprecated.php — 已弃用的可插拔函数
- wp-admin/includes/deprecated.php — 已弃用的管理函数

浏览核心代码以查找已弃用函数有时会很枯燥。这是查看所有已弃用函数的好方法。然而，你最可能在调试时处理已弃用函数，这将在本章后面描述。

## 处理过时的客户安装

当你发布公开可用的插件时，你无法控制用户是否保持其 WordPress 安装处于最新状态。当你直接与客户打交道时，你可以直接与客户沟通，有时可以访问他们的 WordPress 安装。

如果你与使用过时版本 WordPress 的客户合作，你应该将确保他们使用最新且最安全的 WordPress 版本视为自己的责任。如果客户不想更新，准备一份他们应该更新的原因列表总是件好事。

保持客户安装更新的一些好处包括以下几点：

- 它使开发客户插件更容易。它可以减少开发时间和成本。
- 你的客户使用最安全的版本，因此他们的网站被黑客攻击的机会较小。
- 客户可能希望你为他们更新网站并保持其更新，这对于回头客业务非常有帮助。

如果你面对出于任何原因都不想更新的客户，你可以强调的最重要一点是安全性。当你让他们知道网站被黑客攻击的可怕后果时，客户往往会听取你的意见。

升级客户网站时，你能做的最重要的事情是保留多个备份。WordPress 更新过程很简单，但当你对备份变得懒惰的那一刻，通常就是你需要备份的那一刻。

## 调试

当今困扰 WordPress 插件的最大问题之一是大多数插件没有经过正确调试。这可能源于对调试是什么、相关知识或修复问题的动力缺乏。通过遵循本节概述的步骤，你只需清理代码，就能在竞争中领先几步。

调试是在软件中查找“错误”的行为。错误是代码中发现的错误。在 PHP 中，重大问题可能会导致整个网页崩溃并在页面上显示错误消息。然而，在许多情况下，有些问题是隐藏的。WordPress 有一种方法可以暴露这些问题。

作为插件开发者，你应该始终在启用调试的情况下开发插件。调试的一些好处包括以下几点：

- 确切知道代码中错误的位置
- 修复不一定影响插件功能但可能会暴露更大、未见问题的次要问题
- 纠正影响插件功能但通过浏览代码难以发现的重大问题
- 当 WordPress 已弃用函数、参数、参数或文件时收到通知

不要让调试的想法吓退你。大多数调试问题都是只需几分钟就能纠正的小问题。此外，调试可以通过指出你可能犯的常见错误，帮助你成为更好的开发者。

### 启用调试

在本节中，你将为 WordPress 安装启用调试。开发插件时需要启用调试。它可以通过让你知道开发阶段出现的问题来改进你的插件。

在 WordPress 安装中，打开 wp-config.php 文件，默认情况下它位于安装的根目录。wp-config.php 文件中会有一行如下所示：

```
define('WP_DEBUG', false);
```

这一行告诉 WordPress 应禁用调试模式，因此不应显示调试消息。你不希望在开发安装中禁用调试。你需要启用它。

要打开调试，请将 false 改为 true。你的 wp-config.php 文件中的调试行现在应如下所示。

```
define('WP_DEBUG', true);
```

启用调试使调试插件时可以实现两件重要的事情：

- 调试消息发生时直接显示在屏幕上。这是 WP_DEBUG 设置为 true 时的默认行为。
- 使你能够使用 WordPress 的错误日志功能，该功能将在本章的“错误日志”部分中介绍。

### 显示调试消息

启用调试后，查看你的 WordPress 安装。如果你运行任何其他插件，你很可能会在页面的各个位置看到大量显示的错误消息。这是因为大多数插件没有按照应有的标准编码。你有本章的优势，因此你的任何插件显示调试错误都没有借口。

现在看看在启用调试时使用已弃用函数是什么样子。假设你想检查特定分类法是否存在。在 WordPress 3.0 之前，你会使用的函数是 `is_taxonomy()` 函数。然而，该函数在 WordPress 3.0 中已弃用，并引入了一个新函数。如果你想显示一条消息，表明“category”分类法在 3.0 之前存在，你的代码将如下所示。

```php
<?php
if ( is_taxonomy( 'category' ) )
    echo 'The category taxonomy exists.';
?>
```

使用此代码可以生成图 16-1 中显示的调试消息。

> 注意：is_taxonomy 自版本 3.0 起已弃用！请改用 taxonomy_exists()。在 C:\xampp\htdocs\wp-includes\functions.php 第 3277 行
> 分类法“category”存在。

## 图 16-1

调试消息告诉你关于使用 `is_taxonomy()` 函数的几件事。

- 已弃用的函数是 `is_taxonomy()`。
- 该函数被弃用的版本是 3.0。
- 替换函数是 `taxonomy_exists()`。

这通常是你更新插件代码所需了解的全部内容。要更新你刚才使用的代码，你将用给定的替换函数替换已弃用函数。在某些情况下，不会显示替换函数。你将不得不针对每种情况单独处理这些场景，因为每种情况可能有不同的解决方案。

要使用替换函数更新 `is_taxonomy()` 函数的使用，请将 `is_taxonomy` 改为 `taxonomy_exists`。

```php
<?php
if ( taxonomy_exists( 'category' ) )
    echo 'The category taxonomy exists.';
?>
```

进行此简单更改可以使你的代码保持最新，并从网站中删除与其相关的任何调试消息。

### 纠正调试消息

大多数调试消息由 PHP 通知生成。一些开发者甚至可能将通知视为“无害”的问题而一笑置之，因为它们不会导致网站崩溃。虽然这在一定程度上可能是事实，但有些案例实际上揭示了代码中的更大问题。你应该将清除插件中所有调试问题视为自己的责任。

在本节中，你将看到三种最常见的调试消息以及如何在插件中修复每种消息。

- 已弃用的 WordPress 函数
- 未定义变量/属性通知
- 尝试获取非对象属性的通知

要查看调试消息的实际效果，你必须编写一个糟糕的插件。这是本书中唯一一次提示你创建如此糟糕的代码，但这次你被允许这样做，因为这是一个学习练习。

在这个示例中，保持简单。你的插件将尝试在文章末尾添加一个显示作者名称和描述的文章作者信息框。在 WordPress 插件目录中创建一个名为 `boj-error-plugin.php` 的新插件文件，并将以下代码添加到文件中。

![](img/faa0d738571cb7845db4182d73d9a51c_489_0.png)

```php
<?php
/**
 * Plugin Name: Error Plugin
 * Plugin URI: http://example.com
 * Description: Plugin that creates debug errors.
 * Version: 0.1
 * Author: WROX
 * Author URI: http://wrox.com
 */
/* Filter 'the_content', */
add_filter( 'the_content', 'boj_error_plugin_author_box' );
/* Appends an author box to the end of posts. */
function boj_error_plugin_author_box( $content ) {
    /* If viewing a post with the 'post' post type. */
    if ( 'post' === $post->post_type ) {
        /* Open the author box <div>. */
        $author_box = '<div class="author-box">';
        /* Display the author name. */
        $author_box .= '<h3>'. get_the_author_meta( 'display_name' ) . '</h3>';
        /* Display the author description. */
        $author_box .= '<p>'. get_the_author_description() . '</p>';
        /* Close the author box. */
        $author_box .= '</div>';
    }
}
```



/** Append the author box to the content. */
$content = $content . $author_box;

/** Return the content. */
return $content;
}
?>

代码片段 boj-error-plugin.php

此插件存在多个问题。由于您在 WordPress 安装中启用了调试，您可能正在查看带有三条调试消息的屏幕，如图 16-2 所示。实际上存在四个问题，但其中一个问题未被揭示，因为其余代码糟糕到根本没有机会执行。

![](img/faa0d738571cb7845db4182d73d9a51c_490_0.png)

图 16-2

此代码中最大的问题是这一行。

```
if ( 'post' == $post->post_type ) {
```

它试图检查是否正在查看 post 类型的文章。第一个问题是“未定义变量”问题。$post 变量在任何地方都未定义。由于它未定义，它肯定不是对象。在这种情况下，您会收到 Trying to Get Property of Nonobject 错误。前两个问题都可以通过获取全局 $post 变量来修复，方法是在前一行之前添加一行。

```
global $post;
```

修复这些问题后，查看博客文章时第三条调试消息会消失，但对于页面等其他 post 类型会重新出现。此消息由插件的下一行引起，导致 Undefined Variable 通知。

```
$content = $content . $author_box;
```

此行的问题在于 $author_box 变量并非总是已设置。此通知是您最常遇到的问题之一，也是最容易修复的问题之一。良好的做法是要么在函数早期显式设置变量，要么在尝试在代码其他部分使用它们之前检查它们是否已设置。在此示例中，您使用 PHP isset() 函数检查 $author_box 变量是否已设置，然后再将其追加到 $content 变量。

```php
if ( isset( $author_box ) ) {
    $content = $content . $author_box;
}
```

修复前三个问题后，您会注意到第四个问题出现。调试消息会告知您使用了已弃用的函数：get_the_author_description()。该消息还告诉您，它已被 get_the_author_meta( 'description' ) 取代。此调试消息由插件的这一行引起：

```php
$author_box .= '<p>' . get_the_author_description() . '</p>';
```

同样，这是一个简单的更改。您只需用新函数替换已弃用的函数。您的新代码如下所示。

```php
$author_box .= '<p>' . get_the_author_meta( 'description' ) . '</p>';
```

做这些小更改可以完全清除插件中的调试消息。它还可以使插件的预期功能正常工作。完成每个更改后，您的代码如下所示的插件所示。

![](img/faa0d738571cb7845db4182d73d9a51c_491_0.png)

```php
<?php
/*
Plugin Name: Error Plugin Fixed
Plugin URI: http://example.com
Description: Errors fixed in the "Error Plugin."
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Filter 'the_content'. */
add_filter( 'the_content', 'boj_error_plugin_author_box' );
/* Appends an author box to the end of posts. */
function boj_error_plugin_author_box( $content ) {
    global $post;
    /* If viewing a post with the 'post' post type. */
    if ( 'post' == $post->post_type ) {
        /* Open the author box div>. */
        $author_box = '<div class="author-box">';
        /* Display the author name. */
        $author_box .= '<h3>' . get_the_author_meta( 'display_name' ) . '</h3>';
        /* Display the author description. */
        $author_box .= '<p>' . get_the_author_meta( 'description' ) . '</p>';
        /* Close the author box. */
        $author_box .= '</div>';
    }
}

/* Append the author box to the content. */
if ( isset( $author_box ) )
    $content .= $content . $author_box;

/* Return the content. */
return $content;
}
?>
```

代码片段 boj-error-plugin-fixed.php

## 错误日志记录

WordPress 为调试您的网站提供了另一个有用的工具：错误日志记录。此功能是先前描述的调试过程的扩展。它会创建一个错误日志文件，用于跟踪 WordPress 安装中发生的问题。

此功能对于调试插件问题很有用，因为它将每个错误记录到特定文件中，使您可以一次轻松阅读所有问题。不过，更重要的是，这对于实时网站很有用。通常，您不会在实时网站上显示调试消息，但您可能希望将它们保存在对网站访问者隐藏的文件中。

### 启用日志记录

启用错误日志记录后，您可以轻松跟踪网站上的所有调试消息。这可以为您提供确切的调试消息以及错误发生的日期/时间。默认情况下，错误日志消息会保存在 WordPress 安装的 wp-content 目录中的 debug.log 文件里。

要启用错误日志记录，您需要编辑 WordPress 安装的 wp-config.php 文件，就像在调试部分所做的那样。您在该部分中打开了 wp_debug 模式。现在，您需要通过向文件添加以下代码来打开 wp_debug_log。

```
define( 'WP_DEBUG_LOG', true );
```

您的 wp-config.php 文件中的调试部分现在如下所示：

```
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
```

这两行代码的作用是告诉 WordPress 您要启用调试，并且调试消息也应保存在错误日志文件中。

您还可以选择禁用网站上调试消息的显示，仅将其保存在调试文件中。如果您希望在实时网站（而非开发安装）上跟踪调试消息，此技术很有用。要执行此操作，您需要向 wp-config.php 文件添加两行新代码。

```
define( 'WP_DEBUG_DISPLAY', false );
ini_set( 'display_errors', 0 );
```

### 设置日志文件位置

启用错误日志记录后，WordPress 会在 wp-content 文件夹中创建一个 debug.log 错误文件。在大多数情况下，此位置和文件名都可以正常工作。但是，如果您想将其更改为其他内容，可以选择这样做。

启用错误日志记录后，您可以选择添加以下行来更改路径和文件名。

```
ini_set( 'error_log', '/example/example.com/wp-content/logs/debug.log' );
```

这告诉 WordPress 您希望调试日志位于 logs 文件夹中。需要注意的是，此处需要使用正确的目录路径，而不是 URI 路径。

### 了解日志文件

启用错误日志记录后创建的 debug.log 文件可以使用任何基本文本编辑器读取，因此您不应该在打开它并读取其内容时遇到任何问题。

在“调试”部分，您创建了一个错误插件。您还学习了如何纠正屏幕上显示的调试消息。错误日志文件是查看这些调试消息的另一种方式，日志文件中保存的消息将与您在屏幕上看到的非常相似。以下是您首次使用创建的错误插件时会生成的日志文件视图。

```
[27-Oct-2010 16:07:37] PHP Notice: Undefined variable: post in C:\xamppite\htdocs\wp-content\plugins\boj-error-plugin.php on line 18

[27-Oct-2010 16:07:37] PHP Notice: Trying to get property of non-object in C:\xamppite\htdocs\wp-content\plugins\boj-error-plugin.php on line 18

[27-Oct-2010 16:07:37] PHP Notice: Undefined variable: author_box in C:\xamppite\htdocs\wp-content\plugins\boj-error-plugin.php on line 34
```

如您所见，每条消息在文件中创建一行新内容（或条目）。该消息与您在“调试”部分查看的几乎相同。唯一的例外是，您拥有问题发生的确切时间和日期。

阅读完错误日志消息后，您需要重新访问“调试”部分来处理这些问题。关于错误日志的一点是，在网站上修复问题后，消息不会从文件中清除。在清除问题时，请注意时间戳，以免您查找已经修复的问题。

## 缓存

缓存是一种为以后使用而存储数据的方法。人们使用多种不同类型的缓存和不同的方法来缓存其网站上的数据。您通常会保存生成成本高昂的数据，以便在需要时可以快速加载。这是一种优化页面加载时间的方法。





与其专注于在单个插件中构建缓存，WordPress 为插件处理缓存提供了一种方法。WordPress 具有 WordPress 对象缓存功能，这是一个 PHP 类，插件可以使用它来存储数据。WordPress 不会自行存储此数据。它为缓存插件提供了一种缓存数据的方式。这种方法允许根据用户需求采用不同的缓存解决方案。

使用 WordPress 内置缓存方法有两大好处。

- 所有插件都可以使用一组函数，而不会与其他插件发生冲突。
- 可以创建缓存插件来处理持久缓存，该缓存可在多个页面视图之间保存数据。

使用 WordPress 对象缓存不会直接加速您的插件。默认情况下，缓存数据仅保存为其执行所在的网页视图。例如，您可以在单个页面上多次存储和使用数据，而无需执行相同的代码。使用持久缓存插件时，这些数据可以在多个页面视图之间存储和访问。

使用此系统的最大原因是，它使您的插件用户能够选择对他们最有益或与其服务器设置最兼容的缓存方法。WordPress 只需将所需函数作为多个插件可使用的全面 API 提供即可。

> 在第 7 章“插件设置”中，您了解了瞬时数据的工作原理。瞬时数据是一种确保数据在特定时间内缓存的方式。但是，如果用户安装了持久缓存插件，瞬时数据将使用 WordPress 对象缓存提供。

## 保存、加载和删除缓存数据

WordPress 提供了多种易于使用的 PHP 函数，用于在缓存系统中操作。每个函数都允许您保存、更新、加载或删除缓存数据。除了本章提供的函数之外，还有其他缓存相关函数；但是，您将学习的函数是您最常使用的函数。

每个函数至少使用以下参数之一。

- $key — 用于存储和检索数据的唯一 ID。缓存键不需要在多个缓存组中唯一，但必须在单个组内唯一。
- $data — 您的插件想要保存和检索的数据。
- $group — 用于对多个缓存数据片段进行分组的方式。例如，多个缓存键可以分组在一起。此参数为可选。
- $expire — 数据应存储的秒数。此参数为可选，默认值为 0，允许数据无限期存储。

## wp_cache_add()

当您的插件需要将数据存储到不存在的缓存键时，应使用 wp_cache_add() 函数。如果缓存键已存在，则不会添加任何数据。

```php
wp_cache_add( $key, $data, $group, $expire );
```

## wp_cache_replace()

wp_cache_replace() 函数允许插件覆盖缓存键之前保存的数据。

```php
wp_cache_replace( $key, $data, $group, $expire );
```

## wp_cache_set()

wp_cache_set() 函数是 wp_cache_add() 和 wp_cache_replace() 函数的组合。如果缓存键的数据尚未保存，它将创建该数据。如果数据已存在，它将覆盖现有数据。

```php
wp_cache_set( $key, $data, $group, $expire );
```

## wp_cache_get()

wp_cache_get() 函数为插件提供了一种通过缓存键和组加载缓存数据的方法。如果未找到数据，它将返回 false。如果数据存在，它将返回缓存数据。

```php
wp_cache_get( $key, $group );
```

## wp_cache_delete()

wp_cache_delete() 函数会清除指定缓存键和组的缓存数据。如果数据成功移除，它将返回 true；否则返回 false。

```php
wp_cache_delete( $key, $group );
```

## 在插件中缓存数据

在本节中，您将创建一个简单的插件，用于缓存相关文章列表并将其追加到单篇文章视图的内容中。网站上的每篇博客文章都会在 boj_related_posts 缓存组中，使用基于文章 ID 的唯一缓存键存储其数据。

为此简单练习使用两个缓存函数。使用 wp_cache_set() 函数缓存相关文章列表，并使用 wp_cache_get() 函数获取缓存的文章。

您的新“缓存相关文章”插件文件名为 boj-cache-related-posts.php。

![](img/faa0d738571cb7845db4182d73d9a51c_496_0.png)

```php
<?php
/*
Plugin Name: Cache Related Posts
Plugin URI: http://example.com
Description: A related posts plugin that uses the object cache.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/

/* Add related posts to the content. */
add_filter( 'the_content', 'boj_cache_related_posts' );

/* Appends a list of related posts on single post pages. */
function boj_cache_related_posts( $content ) {
    /* If not viewing a single post, return the content. */
    if ( ! is_singular( 'post' ) )
        return $content;

    /* Get the current post ID. */
    $post_id = get_the_ID();

    /* Get cached data for the specific post. */
    $cache = wp_cache_get( $post_id, 'boj_related_posts' );

    /* If no data has been cached. */
    if ( empty( $cache ) ) {
        /* Get the post categories. */
        $categories = get_the_category();

        /* Get related posts by category. */
        $posts = get_posts(
            array(
                'category__in' => absint( $categories[0]->term_id ),
                'post__not_in' => array( $post_id ),
                'numberposts' => 5
            )
        );

        /* If posts are found. */
        if ( ! empty( $posts ) ) {
            /* Create header and open unordered list. */
            $cache = '<h3>Related Posts</h3>';
            $cache .= '<ul>';

            /* Loop through each post, getting a link to its single post page. */
            foreach ( $posts as $post ) {
                $cache .= '<li><a href="' . get_permalink( $post->ID ) . '">' .
                    get_the_title( $post->ID ) . '</a></li>';
            }

            /* Close the unordered list. */
            $cache .= '</ul>';

            /* Cache the related post list for 12 hours. */
            wp_cache_set( $post_id, $cache, 'boj_related_posts', 60 * 60 * 12 );
        }
    }

    /* If there's cached data, append it to the content. */
    if ( !empty( $cache ) ) {
        $content .= $cache;
    }

    /* Return the content. */
    return $content;
}
?>
```

代码片段 boj-cache-related-posts.php

插件中使用的第一个缓存函数是 wp_cache_get()。它会检查使用当前文章 ID 的键 $post_id 是否已缓存相关文章列表。它还会检查此数据是否已存储在 boj_related_posts 组中。如果相关文章是使用该特定键和组保存的，则此列表将追加到内容中。这样就无需重新生成相关文章列表。

wp_cache_set() 函数会缓存相关文章列表以供稍后使用。这样就可以使用 wp_cache_get() 函数检索文章列表。它在创建相关文章列表后使用。然后根据文章 ID 和 boj_related_posts 组保存了该列表。您还为缓存数据设置了 12 小时的时间限制。

基本缓存功能通常只需要两样东西，而此插件正好做到了：

- 检查是否有缓存数据。如果有，则使用该数据并跳过生成所需功能。
- 如果不存在缓存数据，则生成并缓存它。之后可以使用它。

## 总结

仅调试和优化就足以写出整本书。本章的目的不是要涵盖您可能采取的每条途径。目标是为您提供一个可供开展工作的起点，并让您了解 WordPress 提供的功能。

您可以做的最重要的事情包括保持更新、调试插件以及使用内置缓存系统。您的插件可以使用最新功能，不易出现问题，并通过与用户偏好的缓存解决方案配合使用来让用户满意。所有这些事情都只需花费很少时间，就能让您的插件变得更好。





## 为您的插件进行营销

### 本章内容

- 为您的插件选择许可证
- 将您的插件提交到插件仓库
- 推广您的插件
- 参与 WordPress 社区

一些最流行的 WordPress 插件不一定是代码最好或最有用的插件。有时它们之所以更受欢迎，仅仅是因为开发者擅长出色的营销。您可能拥有世界上代码最规范、最优化、最有用的插件，但如果没有一点营销或运气，就没有人会知道您的插件存在。让他人认可您的工作并加以使用，是最终目标。

开发者不以营销技巧著称。他们以能够为网站编写有用功能而闻名，如果他们被人所知的话。因为普通用户不知道 PHP 变量和函数的区别，您无法用代码有多好来让他们惊叹。不幸的是，推广插件并不容易。如果容易，所有优秀的程序员都会成为营销专家。

作为 WordPress 社区中的插件开发者，您需要同时扮演开发者和营销者的角色。别担心。您不需要市场营销或传播学学位来推广您的插件。当然，这需要一些工作，但目标是让人们使用您的插件。本章讨论的方法是任何对工作充满热情的人都可以做的简单事情。

无论您开发插件的动机是什么，无论是为了金钱、人气，还是出于与他人分享有用事物的愿望，本章都能帮助您踏上让您的插件为更广泛的 WordPress 社区所见之路。

## 为您的插件选择许可证

WordPress 并非没有其自身的许可证问题和争议。几乎每周都会出现关于许可证的激烈争论。最大的问题是插件和主题应如何授权。已经划出了一些清晰的界限，也有一些不那么清晰的界限，开发者们总是在寻找 WordPress 所依据的许可证的漏洞和变通方法。不过，这里不会向您灌输太多意识形态。本节是关于从营销角度选择有利于您的插件的许可证。

WordPress 采用 GNU 通用公共许可证（GPL）授权，这是一种开源软件许可证。该许可证由自由软件基金会（FSF）保护和维护。WordPress 采用 GPL 授权，是因为其前身 b2/cafelog 采用了 GPL 授权。WordPress 是该软件的分支，必须保留软件的原始许可证。

GPL 是一种保护用户自由的许可证。它赋予用户复制、修改和共享软件的权力，只要他们通过在与他人共享的副本中包含 GPL，就将所获得的同样自由传递下去。这基本上是任何开源软件的基础。其理念是保护用户采取这些行动的自由。

### 不同选项

大多数插件将采用 GPL 授权。这是最简单的许可证选择，并且与 WordPress 没有冲突，因为 WordPress 采用 GPL 授权。

尽管 GPL 是社区中大多数开发者通常使用的许可证，但您还有可选的替代方案，这些方案既不与 GPL 冲突，也不与开源软件的理想冲突。这些许可证是 GPL 兼容许可证。如果您选择这样做，可以将您的插件在其中一种许可证下授权。

GNU 网站维护了一份您可用于插件的 GPL 兼容许可证列表：http://www.gnu.org/licenses/license-list.html。一些更流行的许可证包括：

- LGPL
- Apache
- MIT (X11)
- BSD

尽管这些是流行的开源许可证，但您不会发现许多 WordPress 插件采用它们授权。大多数将采用 GPL 的某个版本授权。但是，您确实有可用的替代方案，它们是非 GPL 但兼容的。您还应该选择最能代表您的插件的许可证。

插件也可以采用双重或分割授权。

- 双重 — 在两种许可证下发布插件。这些许可证必须相互兼容，插件中的所有代码都将同时受这两种许可证约束。
- 分割 — 将插件的不同部分置于不同的许可证下。某些部分可能与其他部分采用不同的授权。在包含不需要 WordPress 即可使用的 JavaScript、CSS 或图像文件时，这有时是一个选择。FSF 已表示，这些文件并不总是需要 GPL 兼容许可证。

所有提交到 WordPress.org 插件仓库（本章后面将介绍）的插件必须完全采用 GPL 兼容许可证授权。您不能使用任何与 GPL 不兼容的许可证，即使这样做是合法的。这只是 WordPress.org 网站关于插件提交的政策。

### 为什么这很重要

WordPress 一直是代表用户自由的软件。如果原始软件没有采用 GPL 授权，WordPress 就不会存在，而 GPL 使其能够分叉成今天的软件。目标是不限制用户在获得软件后可以对其做什么。这是关于授予用户自由。他们应该能够无限制地修改、复制和与他人共享软件。

如果您计划为 WordPress 创建插件，并希望对您的插件或其代码的使用方式施加额外限制，那么 WordPress 可能不是最佳开发平台。WordPress 所依据的 GPL 许可证旨在消除对用户如何使用软件的限制。

本书的作者都不是法律专业人士，因此本书的目的不是就为您的插件授权向您提供法律建议。但是，如果您决定使用 GPL 不兼容的许可证，您可能会为自己招致法律问题。

除了任何法律影响之外，在 GPL 不兼容的许可证下授权您的作品，是您在 WordPress 社区为作品争取良好声誉所能做的最糟糕的事情之一。最好的情况是，您的插件不会被允许进入官方渠道。最坏的情况是，您和您的作品可能会被社区视为异类。在尝试推广您的插件时，这两种情况都不可取。

将您的插件在 GPL 或 GPL 兼容许可证下授权的最大好处如下：

- 保护用户的自由 — 使用户能够编辑、复制和与他人共享更改，而没有限制，只需将同样的自由传递下去。
- 帮助开发者学习 — 如果您允许代码公开，其他开发者可以从您的代码中学习，这使他们能够改进并向社区发布更多插件。
- 改进 — 保持代码开源意味着其他人可以将其用于其他目的，这可能使他们能够修复错误或在相同许可证下分发改进。然后您可以使用此代码来改进您自己的工作。
- 使用他人的代码 — 您可以自由地获取、修改和分发您代码中的其他 GPL 授权代码。这使您能够在其他人的工作基础上构建，而不是从头开始编写一切。
- 避免法律问题 — 因为 WordPress 采用 GPL 授权，您不会与版权持有者有任何问题。
- 社区接受 — 采用 GPL 授权的插件使您的作品能够被社区接受。

也许对营销来说最重要的是最后一点。要让您的插件为人所知，最好是被社区接受。如果您希望您的作品为人所知，与那些每天致力于改进 WordPress 的人争论许可证问题可能不是最佳途径。

即使您不同意他人的意见、WordPress 哲学或许可证，您也应该尊重它们。重要的是，您不应因不尊重为 WordPress 贡献代码的人（版权持有者）而使自己疏远。

## 在使用 GPL 的同时赚钱

WordPress 以及任何采用 GPL 兼容许可证授权的作品都被称为自由软件。这里的“自由”指的是用户自由。它并不意味着您的插件不能收费。您可以为向他人转移插件收取费用，或为客户工作收取费用。如果您选择以这种方式进行插件工作，您甚至可以围绕开源、免费的代码建立整个业务。您不受限制，可以在 WordPress 基础上建立业务。许多开发者拥有与 GPL 许可证完美契合的极其成功的业务。

WordPress 使用的许可证是关于代码分发的。关于 GPL 的最大误解之一是它不适合客户或私人工作。许多潜在客户和企业不理解这不是问题。因为许可证仅在分发时才生效，作品的许可证并不相关，因为您并未分发它。您不需要将为客户完成的工作在 GPL 兼容许可证下发布。您可以向客户保证，为他们完成的任何工作都不会在其他地方发布。

> 如果您决定在 GPL 不兼容的许可证下发布您的作品，寻求专业法律建议是您的责任，而不是依赖他人的意见或本书。

## 提交到 WORDPRESS.ORG

WordPress.org 是 WordPress 软件的中心网站。该网站托管了一个插件仓库，数千个插件可供数百万 WordPress 用户下载。这是大多数用户下载插件的地方，因此在该仓库中拥有插件为让他人了解您的工作打开了无数可能性。

仓库中所有 WordPress 插件都托管在 http://wordpress.org/extend/plugins，如图 17-1 所示。这个仓库页面让 WordPress 用户可以搜索插件；查看精选插件；并浏览最受欢迎、最新和最近更新的插件列表。





![](img/faa0d738571cb7845db4182d73d9a51c_502_0.png)

图 17-1

插件仓库处理了许多你若不使用插件仓库就不得自行开发和维护的事情。如果你正在开发一个公开可用的插件，那么不使用官方插件仓库的理由并不多。

将你的插件托管在 WordPress.org 插件仓库的一些好处包括：

- **用户信任** — 你的作品位于“官方”仓库中，因此用户会基于你在那里托管插件这一事实而对你产生信任。仅靠在自己的网站或其他地方托管插件，要建立这种信任难得多。
- **轻松更新** — 你无需在插件中构建更新脚本，也无需强迫用户手动更新。用户可以从管理面板点击几下即可更新插件。
- **版本控制** — 插件存放在 Subversion 仓库中，这使得更新插件变得容易。插件仓库每 15 分钟更新一次，因此插件更新能快速上线。
- **统计信息** — 你可以查看插件在其整个历史期间的下载次数，以及当前使用各个版本的用户百分比。
- **兼容性** — 仓库允许用户点击“可用/不可用”按钮，告知你每个版本的插件是否与特定版本的 WordPress 配合使用。
- **评分** — 用户可以基于星级评分系统为你的插件评分，这能让你了解用户对你的插件的评价。
- **插件信息** — 你可以直接在仓库中的插件页面上分享所有相关信息，这使得提供使用说明变得容易。
- 论坛集成 — 仓库中的所有插件都与支持论坛集成，因此你可以直接在 WordPress 网站上跟踪并回答支持问题。
- 捐赠链接 — 你可以提供一个链接，以便愿意向你捐款的用户进行捐赠。

想象一下，如果你要自己处理所有这些事情。仅仅为了发布一个插件，就需要大量额外的工作。当然，你不必使用官方仓库来托管你的插件。它只是一个非常棒的工具，帮助插件开发者轻松地将作品推向公众。

你的目标可能不包括发布供公众使用的插件。也许你更感兴趣的是为客户开发插件。你可能认为将作品提交到 WordPress.org 仓库不适用于你。在某种程度上，这是真的。但是，你应该将其视为推广你自己或你公司的机会。让他人看到你专业工作水平的最简单方法之一，是将一些作品免费发布回公众。这能让你的部分作品曝光，从而帮助你建立作品集，并可能带来未来的客户工作。

## 创建帐户

任何在 WordPress.org 上拥有用户帐户的人都可以提交插件并使用网站的许多其他功能。即使你不在该网站上托管插件，你也应该在那里拥有一个帐户。这可以为你提供许多有用的工具。

注册新帐户很容易，只需几个简单步骤。设置新帐户后，你可以将插件提交到官方仓库。

- 1. 访问 http://wordpress.org/support/register.php。
- 2. 将你的信息填入必填字段。
- 3. 检查你的电子邮件收件箱，查看确认电子邮件和密码。
- 4. 按照电子邮件中提供的任何其他说明操作。

## 提交插件

在被允许将插件托管在插件仓库之前，你必须提交插件构思以供审批。这个过程非常简单，插件通常在几天内获批，有时甚至在提交后几小时内获批。

如图 17-2 所示，你必须提交插件名称、描述和 URL（可选）到 http://wordpress.org/extend/plugins/add。

提交插件后，你的插件将在仓库中获得一个专门的页面，地址为 http://wordpress.org/extend/plugins/plugin-name，其中 plugin-name 是插件的文件夹名称。这是你在仓库中插件的永久链接，用户可以在此处阅读关于插件的信息并下载插件。

## 添加你的插件

我希望 WordPress 托管我编写的插件。这将如何运作？

你可以通过填写下方表格将你编写的插件添加到插件目录中。这将使你能够访问一个 Subversion 仓库，你可以在其中存放插件。

此表格仅供插件开发者使用。如果你希望某个插件被列在此处，请联系该插件的作者。

插件名称（必填）
插件描述（必填）
插件 URL
发布帖子 >>

## 图 17-2

## 设置 SVN

WordPress 插件仓库中的所有插件都托管在 Subversion 仓库中，这是一个版本控制系统。你需要学习如何使用 Subversion 来在插件仓库中添加和更新插件文件。

你可以在网站上找到关于使用 Subversion 的简要介绍，地址为 http://wordpress.org/extend/plugins/about/svn，这应该足以让你了解在仓库中使用 Subversion。但是，所有操作都通过命令行完成。大多数使用 Subversion 的插件开发者使用 Subversion 客户端来检出（获取插件文件）或提交（添加或更新插件文件）。Subversion 客户端提供易于使用的界面来使用 Subversion。

不同操作系统有多种 Subversion 客户端可用。下面列出了 Windows 和 Mac 上两个最流行的 Subversion 客户端，但你可以尝试其他客户端，找到最适合你的工具。

- TortoiseSVN (Windows) — http://tortoisesvn.net
- Versions (Mac) — http://www.versionsapp.com

本节的目的不是教你如何使用 Subversion。有一本可免费在线获取的 Subversion 书籍，地址为 http://svnbook.red-bean.com/nightly/en/index.html，可用于学习如何使用它。学习至少 Subversion 的基础知识是你在仓库中托管插件所需要做的。

仓库中的所有插件都会获得一个唯一的 Subversion URL：http://plugins.svn.wordpress.org/plugin-name，其中 plugin-name 是插件文件夹的名称。你将能够访问仓库中的该特定目录。要使用你首选的 Subversion 客户端添加和更新文件及文件夹，你需要使用你的 WordPress.org 用户名和密码进行身份验证。

## 创建 readme.txt 文件

WordPress 插件仓库中的插件必须在插件的顶级目录中包含 readme.txt 文件。仓库会从此文件加载信息，以构建插件在仓库中的页面。这是提供给公众的信息，因此你希望它对潜在用户来说既有信息量又有用。

readme.txt 文件为插件创建各个部分，如图 17-3 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_505_0.png)

图 17-3

你的插件的 readme.txt 文件需要使用 Markdown 语法提交。Markdown 是一种用于在 Web 上将文本转换为 HTML 的工具，并使用特定的标记。你可以在 Markdown 项目页面 http://daringfireball.net/projects/markdown/syntax 上学习如何使用该语法。

以下是插件的 readme.txt 文件示例，你可以根据自己的插件进行修改。

![](img/faa0d738571cb7845db4182d73d9a51c_506_0.png)

```
=== Example Plugin Name ===
Contributors: username
Donate link: http://example.com
Tags: example, example-2, example-3
Requires at least: 3.0
Tested up to: 3.1
Stable tag: 1.0

Write a short plugin description no longer than 150 characters.

== Description ==

Write a long description of the plugin. Shown on the main plugin page.

== Installation ==

Provide installation instructions for the plugin.

== Frequently Asked Questions ==

= Example question? =

An answer to the example question.

== Screenshots ==

1. Screenshot caption for screenshot-1.png.
2. Screenshot caption for screenshot-2.png.

== Changelog ==

= Version 1.0 =

* Change since previous version.
* Another change since previous version.
* One more change since previous version.

== Extra ==

Provide an extra section(s) if needed for your plugin.
```

readme.txt 代码片段

readme.txt 文件中最重要的部分是文件的第一部分，即你添加插件信息的地方。

```
=== Example Plugin Name ===
Contributors: username
Donate link: http://example.com
Tags: example, example-2, example-3
```



```
Requires at least: 3.0
Tested up to: 3.1
Stable tag: 1.0
```

第一行应该是你的插件名称。以下每一行都有特定含义，你需要确保它们正确。

- **Contributors** — 逗号分隔的 WordPress.org 用户名列表，这些用户应有权更新插件。如果你是唯一的开发者，只需添加你的用户名。如果你与他人合作，每个人都需要一个 WordPress.org 账户来添加自己的用户名。
- **Donate link** — 你可以提供的自定义链接，供用户为你在插件上的辛勤工作进行捐赠。
- **Tags** — 逗号分隔的标签列表，涵盖你的插件的功能。你可以在 http://wordpress.org/extend/plugins/tags 上找到流行标签列表。
- **Requires at least** — 用户必须安装的 WordPress 最低版本，才能使用该插件。
- **Tested up to** — 你的插件已测试过的最新 WordPress 版本。
- **Stable tag** — 你的插件最新且稳定版本的版本号。

readme.txt 文件的其他部分不如第一部分重要，但对于在插件仓库中创建出色的插件页面以及促使用户下载和使用你的插件至关重要。这些部分也更加开放，你可以随意编写内容，不像第一部分那样具体。

- **Description** — 也许是 readme.txt 文件中最有用的部分，描述部分代表了在插件主页面上显示的内容。你应该使用这一部分来描述你的插件、列出其功能，并包含用户必须看到的任何重要说明，从而吸引用户的注意力。
- **Installation** — 此部分使你能够提供详细的安装说明。大多数用户都知道如何安装插件，但关于设置（甚至升级）的任何额外步骤的文档可以在此处提供。
- **Frequently Asked Questions** — 当你开始注意到关于插件的相同问题时，可以在此处开始记录这些问题及其答案。这有助于减少潜在的支持问题。
- **Screenshots** — 并非所有插件都有截图。但是，如果可能，最好给用户一些可以看的东西来激发他们的兴趣。截图必须包含在插件的顶级目录中，并按以下方式编号：screenshot-1.png、screenshot-2.png，以此类推。（你可以使用 png、jpg、jpeg 或 gif 图像。）
- **Changelog** — 这是一个记录插件从一个版本到另一个版本所做更改的部分。提供这些信息可以让你和你的用户清楚地了解版本变更历史。
- **Extra** — 如果你的插件需要任何其他信息，你也可以选择在 readme.txt 文件中包含额外的、任意的章节。

## 让你的插件声名远扬

优秀开发者和杰出开发者之间的区别有时归结为一件事：热情。如果你开发插件或从事你不热情的工作，这种缺乏热情的态度会体现在你的工作和对工作的推广中。当你对工作充满热情时，很容易参与社区并推广你的工作。

有时，刚开始时热情还不够。你可以做某些事情来推广你的工作。通过阅读本章的这一部分，你可以获得一套基础工具和方法，用于让你的插件声名远扬。但是，你需要有推广工作的意愿。

你不会在本章的这一部分中找到快速修复、技巧或虚假承诺。这里呈现的一切都是优秀插件开发者几乎每天都关注的方法和技术——任何人只需投入时间就能做到的事情。

### 为你的插件命名

为你的插件命名可能是创建插件过程中最困难的部分之一。命名插件没有确定的规则，但你可以遵循一些一般准则来选择名称。

当你开始开发插件时，一个出色的插件名称可以从多方面帮助你的插件。如果你、你的公司或你的工作并不广为人知，请利用这个机会创建一个出色的名称，帮助你的作品崭露头角。

### 创建插件名称的技巧

在创建一个稳固的插件名称时，你应该注意四件事。你的插件名称应该是以下几点：

- **Relevant** — 确保你的插件名称确实描述了你的插件的功能。
- **Catchy** — 独特的插件名称可能仅仅因为不寻常而吸引用户的眼球。不过，在追求吸引力时要小心；相关性更重要。
- **Simple** — 保持你的插件名称简短、简单且易于发音。你希望你的作品被分享。不要让拼写变得太困难。
- **Memorable** — 插件名称应该容易记住。不要在标题中使用复杂的单词或短语。

你能做的最重要的事情是使用一个具有描述性的名称。如果你给插件命名一个与插件功能完全不相关的东西，用户可能连看都不会看一眼，即使他们正在搜索你的插件所提供的精确功能。

假设你构建了一个将 Twitter 功能集成到博客评论字段中的插件。以下哪个插件名称更有可能吸引用户的注意并描述你的插件？

- Comment Form Tools
- Twitter Comments
- Awesome, Super-Cool Twitter Comments

信不信由你，这些插件名称各有优点。由你决定哪个最适合你的插件以及你希望如何推广它。

> Comment Form Tools — 如果你计划在未来扩展插件以包含非 Twitter 功能，你可能会考虑为插件使用一个更通用的名称。
> Twitter Comments — 这个名称简短且具有描述性。它很可能是三个选项中最好的选择。选择这个不会出错。
> Awesome, Super-Cool Twitter Comments — 这违反了保持名称简短的规则，但它很吸引人。用户可能仅仅因为它不寻常的名称而下载这个插件。

### 如何不为你的插件命名

在为你的插件命名时，你能做的最糟糕的事情之一就是让潜在用户感到困惑。外面有大量的 WordPress 插件，你不希望你的插件名称与另一个插件的名称太相似。在发布插件之前，你应该研究类似的插件，以确保没有潜在的命名冲突。

你不应该在插件名称中使用某些词：

> WordPress — 它已经是一个 WordPress 插件，因此名称中无需使用“WordPress”。你可能还应该避免使用“WP”。
> Plugin — 无需重复你的插件是一个插件，因此在命名插件时这完全没有帮助。
> Version — 不应该将插件版本信息添加到名称中。WordPress 有专门的位置来放置版本号，如第 2 章“插件基础”中所述。
> Offensive Words — 这似乎不言而喻，但值得在这里指出。不要在插件名称中使用可能具有冒犯性的词语来疏远用户。

在插件名称中不使用哪些词，通常只需稍加预先考虑即可。不要包含用户已经知道的内容或任何可能冒犯用户的内容。

### 为你的插件打造品牌

通常，你不会将你的姓名或公司名称添加到插件标题中。如第 2 章所述，有相关位置可以将这些信息添加到你的插件中。但是，这可以是一种有用的品牌技术，使用户能够轻松识别由你或你的公司制作的插件。你永远不能低估以这种方式为插件打造品牌的力量。如果你的工作出色（而且应该如此，因为你正在阅读这本书），你的公司名称可以为插件增添额外的“金标签”，以表彰高质量的工作。

假设你的公司名称是 Radioactive。为插件打造品牌的一个好方法是用公司名称作为前缀来命名你的插件。以下是一系列虚构的插件名称，可用于在营销方面为你带来优势。

> Radioactive Twitter Comments
> Radioactive Related Posts
> Radioactive Music Collection
> Radioactive Profile Widget



这种技术还消除了用户在浏览名称相似的插件时产生混淆的可能性。其他开发者在插件名称中使用“Radioactive”的可能性不大。

## 构建网站

如果你没有个人博客或网站，就错过了最容易获得的推广方法之一。你的网站也应该运行在 WordPress 上。是的，有些网站在运行不同的内容管理系统的同时提供 WordPress 工作。在非 WordPress 平台上运行你的网站，对你的工作合法性帮助不大。如果你自己的网站都不使用 WordPress，就不能指望用户相信你在创建高质量的 WordPress 插件。

## 为所有插件创建页面或网站

拥有自己的网站后，你可以创建一个展示所有插件的页面。你可以从一个中心位置控制它们向世界展示的方式。在你的插件页面上展示插件，可以做的一些事情包括：

- 列出插件名称和描述，并附上指向各自插件页面的链接。
- 展示插件的缩略图或截图。
- 创建一个吸引人的欢迎/介绍消息，说明使用你的插件之一有什么好处。

你还可以建立一个专门针对单个插件或所有插件的完整网站。你会看到的最好的专门针对插件的网站设置之一是 Gravity Forms 网站（http://www.gravityforms.com），如图 17-4 所示。首页具有引人注目的截图，同时为访问者提供有用的信息。

![](img/faa0d738571cb7845db4182d73d9a51c_510_0.png)

图 17-4

## 拥有出色的设计

不幸的是，并非所有开发者都是出色的设计师，但设计在营销中扮演着重要角色。你不需要花哨的设计或网上最具创意的设计。有时，带有相关信息的简单设计比任何花哨的设计都更好。出色的设计从不喧宾夺主，并使网站的内容能够自成一体。

如果你完全不懂设计，可以考虑聘请专业设计师来设计你的网站和插件页面。你可以用一些开发工作来交换设计工作。在 WordPress 社区内聘请设计师，甚至可能会交到一位社区朋友，他可以帮助推广你的工作。你应始终寻找在社区内与他人建立关系的方式。

## 关于 WordPress 的博客

你不需要仅为了推广插件而建立网站。让你的工作更受欢迎的好方法之一是关于 WordPress 写博客。毫无疑问，你在开发插件时会想出精巧的代码片段和想法。在博客上分享这些内容可以帮助增长你的用户群。如果你在博客上制作高质量的作品，人们会注意到。这使得在插件领域立足变得容易得多。你通过对他人有帮助，间接地推广了你的工作。

即使你只是想从代码中休息一下，也可以运营一个不分享代码教程的 WordPress 专用博客。你可以写关于当前 WordPress 事件和新闻的博客，并举办发人深思的讨论。关于 WordPress 写博客的目的是通过分享你的想法和知识来参与社区。WordPress 社区喜欢阅读关于 WordPress 的优秀博客。创建自己的 WordPress 博客可以帮助推广你的工作。

## 为你的插件创建页面

你已经了解了如何在 WordPress.org 插件仓库中为你的插件设置页面。这对推广你的工作很有用。然而，你正在与仓库中成千上万的其他插件竞争。你的插件可能会迅速淹没在海量的可用选项中，这会让用户很难找到你的插件。

在你的网站上为单个插件设置专门页面，对你的插件营销效果显著。在你的网站上为插件构建页面时，你能做的最重要的事情是，保持所呈现的信息相关，并能描述你的插件提供的功能。这些信息需要易于访问。

- 为你的插件提供一个可访问的下载链接。你会惊讶于有多少开发者创建了出色的插件页面，却忘记了最重要的事情。
- 撰写关于你的插件功能的清晰描述。
- 提供文档和教程。
- 如果有帮助，链接到相关的 WordPress 文档。
- 为你的插件保存专门的变更日志。
- 如果可能，展示插件运行时的截图。
- 如果你的插件托管在 WordPress.org 插件仓库上，链接到该插件在仓库中的页面。

## 宣布你的插件

宣布你的插件也是让其他人知道你构建了新 WordPress 插件的最重要事情之一。如果你没有博客或网站，应该建立一个。这应该是你宣布插件的第一个地方。最有可能免费推广你工作的人是你的博客读者。其中一些人会有自己的博客，并会写一篇文章来宣布它。其他人会在社交网络网站上发布你插件的链接。

推广新插件的第一步应该始终是在你的博客上宣布它。在宣布你的插件时，你应该专注于撰写关于插件的内容。将其作为其他博客文章的事后补充，不会引起太多关注。这篇文章应该完全专门用于插件。这为你提供了一个机会，向读者详细描述插件的功能以及他们为什么应该使用它。

宣布插件时，你还可以做的一些事情包括：

- 让其他 WordPress 博客作者对插件进行评测。
- 在社交网络网站上（例如 Twitter）宣布其发布。
- 在 WordPress 专用论坛和留言板上发布其发布。

> 在你的博客上宣布新插件也是 WordPress 社区中一种不成文的传统。开发者们只是因为其他人都这么做才这样做，因此对于新插件来说，这是一种预期。

## 支持你的插件

理想情况下，如果你的插件代码编写良好且易于使用，你就不需要提供太多支持。然而，总会有一些用户无法让它正常工作，不理解特定说明，或想要自定义某些东西。为你的插件提供支持，会创造一个让你在用户中更受欢迎的机会。

如果你专业开发插件，需要考虑在你的网站上创建专门的支持渠道。这可以是工单系统、支持论坛或其他类型的支持系统。你甚至可以选择提供商业支持。当你刚开始时，电子邮件可以作为支持系统，但当你的工作变得更受欢迎后，电子邮件很快就会变得难以管理。

如果你只是出于兴趣或非商业目的发布插件，从自己的网站运行支持可能显得大材小用。添加到 WordPress.org 仓库（本章前面已描述）的所有插件都与 WordPress 支持论坛（http://wordpress.org/support）相关联。你可以使用这些论坛为你的插件提供支持，而无需担心从自己的网站运行支持。

为你的插件提供支持有以下几个好处：

> 与你的用户建立关系。这些用户可能会告诉他们的朋友，或在博客上写关于你的插件的文章。
> 发现你的插件中的 bug。没有插件会是完美的。调查用户问题可以帮助你发现 bug。
> 如果构建自己的支持系统，你可以控制规则，并以最适合你运营方式的方式运行支持。

## 获取反馈

来自用户和其他开发者的反馈对于创建出色的插件至关重要。你是插件的开发者，因此你可能对代码了如指掌，并且可以毫无问题地使用该插件。然而，并非所有人都从你的角度看待插件。反馈是了解其他人如何使用你的插件的好方法。

你遇到的许多支持问题，归根结底是用户不了解某事的工作原理，而不是代码问题。倾听用户反馈，使你能够修复插件开发者不易发现的用户体验问题。

反馈是让 WordPress 成为更好平台的重要组成部分。以下是用户可以向 WordPress 提供反馈的途径列表，这些途径是处理反馈的绝佳示例。

> Ideas (http://wordpress.org/extend/ideas) — 一个用于提出、讨论和评分核心 WordPress 代码想法的论坛。
> Kvetch! (http://core.wordpress.org/extend/kvetch) — 一个匿名反馈系统，供用户赞扬或抱怨 WordPress。
> Requests and Feedback (http://wordpress.org/support/forum/requests-and-feedback) — 一个专门用于请求功能请求和提供反馈的论坛。
> Polls — 有时会发布公共调查和投票，以使用户能够对新想法或功能进行投票。

WordPress 拥有数百万用户群，因此拥有有组织的方式来获取反馈至关重要。单个插件通常没有那么多用户，但一个受欢迎的插件很容易拥有数千用户。如果你独立开发插件，没有专门的系统来跟踪反馈，反馈可能会变得难以应对。

你可以通过多种方式接收关于插件的反馈。

> 电子邮件 — 在你的网站上设置联系表单，以便用户可以直接通过电子邮件向你发送反馈。
> 博客评论 — 允许用户在你的插件宣布文章上发表评论。





> 创意论坛 — 如果你运营自己的支持论坛，请额外创建一个仅用于新想法和反馈的论坛。
> 投票 — 定期发布投票或调查以获取用户反馈。PollDaddy 是设置投票和跟踪结果的绝佳服务：http://polldaddy.com。
> 支持 — 如在章节“支持你的插件”中所述，支持你的插件可能有益。你应该将所有支持问题视为改进插件的反馈。

获取反馈只是过程的一部分。为了改进你的插件并扩大用户群，你需要根据反馈采取行动。用户的所有反馈和功能请求都不一定是好主意。你仍然是开发者，需要做出这个决定。即使你不采用用户提出的某个想法，你也应该认真对待该想法和用户。如果有必要，解释你决定不采用某个想法的原因。

倾听并使用反馈（除了改进插件之外）最大的好处是建立社区。与用户建立关系可以有助于你的工作，因为你的用户将是推广你的插件的人。

## 走出地下室

开发者常被刻板印象化为住在父母地下室或车库里生活和工作的家伙。当然，你知道并非所有懂代码的人都是隐居者。在网络上，躲进地下室不会帮助你的插件声名远扬。幸运的是，网络为任何人提供了成为社交达人的机会。

要精通推广你的插件、你自己以及你的公司，你需要在 WordPress 社区中保持社交活跃。这意味着参与 WordPress 的开发，向其他开发者自我介绍，在社区论坛中聊天，评论他人的博客，以及以任何你能找到的方式保持活跃。

你能做的最糟糕的事情之一就是在其他博客上留下诸如“嘿，看看我的新插件！！！这是有史以来最好的插件！！！”之类的评论。这被视为等同于垃圾邮件。让人们了解你并保持评论的相关性，从而让你的作品为人所知。大多数博客都有评论表单字段，你可以在其中留下指向你网站的链接。许多博客所有者会访问留下有用且相关评论的人的网站。这为新认识你作品的人提供了机会，他们甚至可能会推广它。

保持社交活跃不仅仅是关于自我推广。你应该享受参与社区的过程。找到那些你感到自在参与的网站和博客。如果你不享受这个过程，你很快就会放弃。

## 其他推广方法

到这一点，你可能已经看出，推广你的工作与其说是推广特定插件，不如说是推广你自己或你的公司。如果你正在创建一家公司，你需要专注于在 WordPress 社区中建立该品牌的形象。如果你是单打独斗，你就是品牌，因此你的重点应该是让其他人了解你。

以下是你可以采用的推广工作的其他途径列表。

- 为其他博客撰写关于 WordPress 的文章。如果你在社区中不太知名，可以询问 WordPress 相关网站是否可以撰写一些客座文章。通常，这些网站在文章末尾都有“关于作者”部分，并附有指向你网站的链接。
- 通过 Twitter 和 Facebook 等社交网络站点与他人互动。因为你很可能已经是社交网络站点的成员，所以不要浪费这个机会。在这些网站上与 WordPress 社区中的其他人交朋友。
- 在 WordPress 相关论坛和留言板上发帖。了解这些地方的其他成员。一个适合开发者的优秀留言板是 WP Tavern：http://wptavern.com/forum。
- 通过 WordPress 支持论坛花些时间免费为新 WordPress 用户提供服务：http://wordpress.org/support。这可以让你处理新问题，并获得遇到困难的用户的赞赏。
- 为核心 WordPress 代码编写补丁并在 http://core.trac.wordpress.org 提交工单。你会成为一名更好的开发者，如果你的工作出色，其他人会注意到你的工作。
- 参加 WordCamp。WordCamp 是在全世界各地举办的一至两天的本地活动，人们在那里简单地讨论 WordPress、享用美食并聆听演示。你可以在 WordCamp 网站上找到 WordCamp：http://wordcamp.org。

列表中的每一项都是你可以做的简单事情，既能让你成为更好的开发者，又能让你更深入地参与社区。这些事情你可能不仅仅会作为营销策略去做，更是因为你喜欢做这些事。

你不必做列表中的每一项。然而，你参与的方式越多，推广插件的机会就越多。

## 总结

虽然如果能聘请营销专家来帮助推广你的工作固然很好，但这并非必要。你不需要是该领域的专家就能推广你的工作。如果你喜欢自己正在做的工作，并认为其他人可能会觉得这项工作有用，那么推广它就很容易。

你应该从本章中学到的最重要一点是，你需要在 WordPress 社区中保持社交活跃以推广你的插件。WordPress 社区是一个庞大且多样化的人群，因此你拥有庞大的受众来推广你的插件。请记住，你不应该仅仅为了推广插件而参与。你应该参与是因为你喜欢成为社区的一部分。通过这样做，你的工作可以自我推广。

## 开发者工具箱

### 本章内容

- 将 WordPress 核心作为参考
- 理解内联文档
- 探索流行的核心文件和函数
- 使用社区资源和网站
- 了解外部工具网站
- 创建开发者工具箱

在为 WordPress 开发插件时，你必须有一份良好的资源列表来帮助你指引正确方向。这份资源列表就是开发者的工具箱。在本章中，你将了解可用于插件开发的最流行和最有帮助的资源。你还将回顾每个开发者都应该使用的工具，以帮助优化插件开发过程。

### 核心作为参考

为 WordPress 开发插件时，最好的参考就是核心 WordPress 代码。还有什么比探索驱动你开发的每个插件的代码更好的方法来学习函数和发现新函数呢？了解如何在核心 WordPress 代码中导航，是开发专业插件时的一项宝贵资源。此外，与在线资源和 Codex 不同，核心始终是最新的。

### 内联文档

许多核心 WordPress 文件都包含内联文档。这种文档以代码注释的形式，提供了关于函数和代码工作方式的具体细节。所有内联文档都使用 PHPDoc 标准进行 PHP 注释格式化。以下注释示例是记录 WordPress 函数的标准 PHPDoc 模板：

```
/**
 * Short Description
 *
 * Long Description
 *
 * @package WordPress
 * @since version
 *
 * @param type $varname Description
 * @return type Description
 */
```

在探索 WordPress 中的函数时，内联文档是一项宝贵的资源。注释包括简短和详细的描述，详细说明特定函数的用途。它还包含添加该函数的 WordPress 版本。这有助于确定每个 WordPress 版本中添加了哪些新函数。

还会列出参数，以及参数的数据类型和参数应该是什么的描述。返回类型和描述也会列出。这有助于你了解特定函数将返回什么值。例如，在 WordPress 中创建新文章时，如果成功，将返回新创建的文章 ID。

现在来看看 delete_option() 函数的实际内联文档。

```
/**
 * Removes option by name. Prevents removal of protected WordPress options.
 *
 * @package WordPress
 * @subpackage Option
 * @since 1.2.0
 *
 * @uses do_action() Calls 'delete_option' hook before option is deleted.
 * @uses do_action() Calls 'deleted_option' and 'delete_option_$option' hooks on success.
 *
 * @param string $option Name of option to remove. Expected to not be SQL-escaped.
 * @return bool True, if option is successfully deleted. False on failure.
 */
function delete_option( $option ) {
```

内联文档清晰地描述了此函数的用途。你可以看到该函数是 WordPress 包的一部分，并在 1.2.0 版本中添加。注释还列出了调用此函数时执行的任何动作钩子，在此例中为 delete_option、deleted_option 和 delete_option_$option 动作钩子。

此函数所需的唯一参数是 $option，描述为选项名称。最后，返回值为布尔值；成功时为 True，失败时为 False。





内联文档是一个持续的过程。所有添加到 WordPress 的新函数都使用此过程进行文档编写。帮助记录现有函数是深入参与 WordPress 核心贡献的好方法。

## 查找函数

既然你了解如何使用内联文档来学习 WordPress 中的函数，你需要知道如何找到这些函数。首先，请确保已将最新版本的 WordPress 下载到本地计算机。你将在这些代码文件中搜索函数。

除图片外，每个核心文件都可以在文本编辑器程序中查看。选择要使用的文本编辑器时，请确保它支持在文件中搜索。你可以在 Codex 上找到文本编辑器的详尽列表，网址为 http://codex.wordpress.org/Glossary#Text_editor。

在搜索核心 WordPress 文件中的特定函数时，你需要确保过滤掉对该函数的调用，否则可能会获得数百个结果。最简单的方法是在搜索开头包含单词“function”。例如，要查找 wp_insert_post()，只需搜索“function wp_insert_post()”。

> 请记住，WordPress 中的并非所有内容都是函数。如果没有任何结果，请从搜索中删除单词“function”。另外，请记住搜索所有文件 (*.*)，而不仅仅是 .txt 文件，因为许多文本编辑器默认只搜索 .txt 文件。

## 常见核心文件

你在插件中使用的许多函数都位于特定的核心文件中。探索这些文件是查找可在插件中使用的新函数和有趣函数的好方法。

wp-includes 文件夹包含许多用于公共侧函数的文件，即用于网站公共侧的函数。

### Formatting.php

formatting.php 文件包含所有 WordPress API 格式化函数，例如：

- `esc_*()` — 包含此文件中的所有转义函数
- `is_email()` — 验证电子邮件地址是否有效
- `wp_strip_all_tags()` — 从字符串中剥离所有 HTML 标签，包括 script 和 style

### Functions.php

functions.php 文件包含主要的 WordPress API 函数。插件、主题和 WordPress 核心使用这些函数，例如：

- `_option()` — 添加、更新、删除和检索选项
- `current_time()` — 根据 WordPress 中设置的时区检索当前时间
- `wp_nonce_*()` — 为表单和 URL 创建 nonce 值
- `wp_upload_dir()` — 检索包含当前上传目录路径和 URL 的数组

### Pluggable.php

pluggable.php 文件包含可在插件中重新定义的核心函数。此文件包含大量适用于插件的有用函数，例如：

- `get_userdata()` — 从指定用户 ID 检索所有用户数据
- `get_currentuserinfo()` — 检索当前登录用户的用户数据
- `get_avatar()` — 检索用户的头像
- `wp_mail()` — 是 WordPress 中发送电子邮件的主函数
- `wp_redirect()` — 重定向到另一页
- `wp_rand()` — 生成随机数

### Plugin.php

plugin.php 文件包含 WordPress 插件 API 函数，例如：

- `add_action()` — 在 WordPress 执行的定义点执行此钩子
- `add_filter()` — 使用此钩子在保存到数据库或在屏幕上显示之前进行过滤
- `plugin_dir.*()` — 用于确定插件路径和 URL 的函数
- `register_activation_hook()` — 插件激活时调用
- `register_deactivation_hook()` — 插件停用时调用
- `register_uninstall_hook()` — 插件卸载且插件目录中不存在 uninstall.php 时调用

### Post.php

post.php 文件包含 WordPress 中用于文章的函数，如下：

- `wp_*_post()` — 用于创建、更新和删除文章的函数
- `get_posts()` — 根据指定参数返回文章列表
- `get_pages()` — 根据指定参数返回页面列表
- `*_post_meta()` — 用于创建、更新、删除和检索文章元数据的函数
- `register_post_type()` — 在 WordPress 中注册自定义文章类型
- `get_post_types()` — 检索所有已注册文章类型的列表

这只是更流行函数及其位置的列表。开发插件时还有更多函数可用。每当发布新版本的 WordPress 时，探索这些文件以查看添加了哪些函数并可在插件中使用，这总是很有趣。

## CODEX

WordPress Codex 是插件开发最重要的在线资源之一。Codex 是 WordPress 文档的在线 wiki，位于 http://codex.wordpress.org。

Codex 包含大量关于使用和开发 WordPress 的信息。它包括广泛的函数参考，以及一些有用的教程和示例，演示 WordPress 中更常见的函数。

## 搜索 Codex

你可以通过几种不同的方式搜索 Codex。最常见的方法是使用位于 http://wordpress.org/search/ 的 Codex 搜索，或在 WordPress.org 标题中的搜索框中输入搜索词。Codex 的默认搜索是文档，但你也可以搜索支持论坛、WPorg 博客和错误数据库，如图 18-1 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_520_0.png)

Codex 还包含详尽的词汇表。这可以帮助你熟悉 Codex 和 WordPress 中使用的术语。你可以在 http://codex.wordpress.org/Glossary 访问词汇表。

Codex 主页还按主题组织了文章索引。文章按难度级别排序，与最新版本 WordPress 相关的文章位于顶部附近。这篇文章详细介绍了最新版本 WordPress 中的新功能、函数、更改等。阅读这篇文章始终很有帮助，可以熟悉 WordPress 插件开发中函数和方法的任何更改。

## 函数参考

作为插件开发者，Codex 最大的好处是位于 http://codex.wordpress.org/Function_Reference 的函数参考部分。此部分列出了 Codex 中更流行的 WordPress API 函数的所有函数。此页面是任何 WordPress 插件开发者必收藏的页面。

每个单独的函数参考页面包含函数描述、基本用法示例、函数所需参数以及返回值。将这些函数参考页面视为函数的快速易读内联文档。大多数函数页面还包含一个或多个示例，演示该特定函数的实际用途。

> Codex 是一个很好的资源，但绝不保证准确或最新。请记住，WordPress 核心是唯一始终 100% 最新的资源。

## 工具网站

有许多不同的网站可用于帮助研究和理解 WordPress 中的特定功能。这些网站在发布具有可用于插件的新功能的新版本 WordPress 时可以提供帮助。

## PHPXref

PHPXref 是一个交叉引用文档生成器。简单来说，它是一个开发者工具，可以扫描项目目录并将处理的文件转换为可读的交叉引用 HTML 文件。它会自动处理 PHPDoc 注释，为包含的函数生成文档。

还提供一个专门针对 WordPress 的 PHPXref 在线托管版本。在线版本位于 http://phpxref.ftwr.co.uk/wordpress/。

访问 WordPress PHPXref 网站时，你会看到类似 Windows 资源管理器的布局，如图 18-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_521_0.png)

如你所见，标准 WordPress 文件夹显示在左侧，列出了核心子目录和根文件。例如，单击进入 wp-includes 目录并单击 `plugin.php` 文件。单击此链接会打开当前选定文件的摘要视图，在此例中为 `plugin.php`。此摘要视图包含有用信息，包括文件中每个函数的列表，如图 18-3 所示。

查看 WordPress 核心文件中所有函数的顶层概览是查找新函数甚至定位现有函数以供参考的好方法。单击任何列出的函数将带你进入详细说明该函数用法的页面部分。此信息从保存在 WordPress 核心文件中的内联文档提取。如果函数在 WordPress 中未记录，此部分将为空。你也可以通过单击页面标题附近的 Source View 链接轻松查看任何文件的源代码。

可以轻松看出 WordPress PHPXref 网站对开发者有多有用。这是另一个必须添加到你的资源库中的工具。

![](img/faa0d738571cb7845db4182d73d9a51c_522_0.png)

## 钩子数据库

WordPress 钩子数据库由 Adam Brown 创建和支持，是发现 WordPress 中钩子的重要资源。Adam 构建了一个系统，可以深入所有 WordPress 核心文件并提取 WordPress 中存在的每个动作钩子和过滤器钩子。他自 WordPress 1.2.1 以来一直在索引这些值，并随每个新的主要 WordPress 版本更新钩子数据库。

钩子数据库的最佳功能之一是你可以查看每个 WordPress 版本中添加的所有新钩子。作为插件开发者，钩子是在 WordPress 中创建插件时可以使用的最强大功能之一。单击任何钩子名称将生成一个钩子详细信息屏幕，显示钩子在 WordPress 核心代码中的定义位置。

要访问钩子数据库，请访问 http://adambrown.info/p/wp_hooks。

## 社区资源

还有许多不同的社区资源可用于帮助 WordPress 开发。这些资源可以帮助你扩展插件开发知识、排查插件问题，并使用 WordPress 中的新功能。

## 支持论坛

WordPress.org 提供一个大型支持论坛，涵盖从使用 WordPress 到插件开发的各种主题。你可以在 http://wordpress.org/support/ 访问支持论坛。





作为插件开发者，多个论坛板块可以帮助你扩展插件开发方面的知识，并支持你发布的任何公开插件。以下是针对插件的论坛板块：

- http://wordpress.org/support/forum/hacks — 讨论插件开发、编码和技巧。
- http://wordpress.org/support/forum/wp-advanced — 讨论内容比通常更高级、更复杂。
- http://wordpress.org/support/forum/multisite — 关于多站点功能的任何和所有内容。
- http://wordpress.org/support/forum/plugins-and-hacks — 插件支持问题。如果你已将插件发布到插件目录，用户可以提交特定于你的插件的支持问题。

## 邮件列表

WordPress 项目设有多个邮件列表，用于讨论各种话题。这些邮件列表是获取社区中其他开发者反馈和建议的快速简便方式。邮件列表作为双向对话运作。你会将问题或疑问发送到列表，列表成员会回复答案。发送到列表的所有电子邮件也会被存档，以便日后阅读。

面向插件开发者的邮件列表是 Hackers 邮件列表。该列表是关于扩展 WordPress 的高级讨论场所。

- 电子邮件：wp-hackers@lists.automatic.com
- 加入：http://lists.automatic.com/mailman/listinfo/wp-hackers
- 存档：http://lists.automatic.com/pipermail/wp-hackers/

另一个可能有用的邮件列表是 Trac 列表。Trac 是用于跟踪 WordPress 核心开发的开源错误跟踪软件。这可以帮助你查看 WordPress 最新版本中实现了哪些新功能。这是一个高流量电子邮件列表。

- 电子邮件：wp-trac@lists.automatic.com
- 加入：http://lists.automatic.com/mailman/listinfo/wp-trac
- 存档：http://lists.automatic.com/pipermail/wp-trac/

## WordPress 聊天

在寻求插件或 WordPress 开发方面的帮助时，进行实时对话通常很不错。WordPress 使用 IRC 进行实时聊天，并有几个活跃的聊天室。要加入 WordPress 聊天，你需要在计算机上安装 IRC 客户端（http://codex.wordpress.org/IRC#IRC_Client_Applications）。所有 WordPress 聊天频道都位于 Freenode 服务器 irc.freenode.net 上。

- #wordpress — WordPress 的主聊天室。房间对话范围从基本的 WordPress 使用到高级插件开发。许多核心 WordPress 开发者和贡献者都在这个房间，并愿意帮助你。
- #wordpress.dev — 这个聊天室专门用于讨论 WordPress 核心开发。这个房间不是用于一般的 WordPress 讨论，而是专门针对核心开发或核心中发现的错误和问题。

这些聊天室是在 WordPress 中开发插件时获取实时帮助的绝佳资源。许多 WordPress 专家常驻这些房间，并乐于帮助他人学习 WordPress。

有关 WordPress 聊天的更多信息，包括如何下载 IRC 客户端并连接到 Freenode，请访问 http://codex.wordpress.org/IRC。

## WordPress 开发更新

在开发插件并向公众发布时，你需要了解 WordPress 新版本中即将推出的新功能和特性。这可以帮助你不仅验证插件是否与最新版本兼容，还了解插件可以利用哪些新功能。跟踪 WordPress 开发的最佳方式之一是通过位于 http://wpdevel.wordpress.com/ 的 WordPress 开发更新网站。

该开发更新网站使用流行的 P2 主题，这是一个类似 Twitter 的 WordPress 主题。你还可以了解在 IRC 频道 #wordpress-dev 中进行的每周开发者聊天。这些聊天讨论即将推出的 WordPress 版本的当前状态、功能辩论和讨论，以及更多内容。

## WordPress 想法

WordPress.org 设有一个想法板块，用于创建和评选未来 WordPress 版本的想法。这实际上是收集插件想法的绝佳资源。提交的许多想法都可以使用插件来实现。一个想法越受欢迎，相应的插件就越可能受欢迎。

WordPress 想法区域位于 http://wordpress.org/extend/ideas/。

## 社区新闻网站

有一些很棒的网站专注于与 WordPress 开发者相关的新闻和文章。这些网站中的许多都提供开发导向的教程和技巧，可在创建插件时使用。以下部分将探讨可用的有用社区新闻网站。

### WordPress 星球

WordPress Planet 是位于 WordPress.org 上的博客文章聚合器。这包括来自 WordPress 核心贡献者和活跃社区成员的文章。此新闻源也默认显示在每个 WordPress 驱动网站的仪表盘上。

WordPress Planet 位于 http://planet.wordpress.org/。

### Planet WordPress

请勿与 WordPress Planet 混淆，Planet WordPress 是由我们自己的奥兹·理查德运营的新闻聚合器网站。该网站聚合插件和核心开发者的博客文章，并将其提供在单一源中。这使得在单一来源中跟踪 WordPress 新闻和话题变得容易。

Planet WordPress 位于 http://planetwordpress.planetoz.com/。

### WPEngine.com

WPEngine 是插件开发者的绝佳资源。该网站提供深入的教程、技巧和窍门、新闻等。许多文章深入探讨代码示例，演示如何在 WordPress 中实现特定结果。插件开发者会喜欢这个网站更具技术性的特点。

你可以访问该网站 http://wpengine.com/。

### WeblogToolsCollection.com

WebLog Tools Collection (WLTC) 是一个专注于博客话题的新闻网站，尽管它通常倾向于 WordPress 特定文章。WLTC 提供每周新插件和主题发布文章，这是为你的新插件获得即时曝光的绝佳方式。WLTC 还举办过年度 WordPress 插件竞赛，由专家评委团（包括奥兹！）决定的获胜插件将获得现金和奖品。

你可以访问 WLTC http://weblogtoolscollection.com/。

### Twitter

Twitter 也是关注 WordPress 开发者、贡献者和整个社区的绝佳资源。更具体地说，Twitter 账号 @wpdev 跟踪对 WordPress 核心文件的每个 SVN 提交。这是关注 WordPress 最新版本新进展的快速简便方式。

### 本地活动

另一个绝佳资源是本地 WordPress 活动。在学习如何在 WordPress 中创建插件时，找到附近其他热情的开发者一起学习和合作会很有帮助。

WordCamp 是本地组织的会议，涵盖 WordPress 的方方面面。许多 WordCamp 由社区中一些顶尖插件开发者进行插件开发专题演示。这些演示是学习可在插件中使用的新技术和高级技巧的绝佳方式。要查找附近的 WordCamp，请访问 http://central.wordcamp.org/。

WordPress Meetup 也是在你所在地区结识本地开发者的绝佳方式。Meetup 通常举办频率更高，通常每月一次，是 WordPress 爱好者的本地聚会。Meetup 通常也是更小、更专注的小组，允许进行更深入和更个人化的交谈。要查找本地 WordPress Meetup，请访问 http://wordpress.meetup.com/。

## 工具

在为 WordPress 开发插件时，你希望使用特定工具来让生活变得轻松得多。

### 浏览器

WordPress 是 Web 软件；因此，你将花费大量时间在浏览器中调试插件。在开发者功能方面，有些浏览器脱颖而出。两个更流行的开发浏览器是 Firefox 和 Google Chrome。这两个浏览器都具有开发者工具，并可以通过额外工具进行扩展，以使调试和故障排除更加容易。

Firefox 可能拥有最流行的开发插件：FireBug，它为 Firefox 添加了高级开发工具，使你能够轻松编辑、调试和监控 HTML、CSS，甚至 JavaScript。FireBug 还支持插件，使你能够扩展 FireBug 的功能。一个流行的 FireBug 插件是 YSlow，它分析你的网站以确定加载缓慢的原因。你可以在 `http://getfirebug.com/` 下载适用于 Firefox 的 FireBug。

Google Chrome 也是一个很棒的开发浏览器。Chrome 内置了一套开发者工具。这些工具可以让你实时编辑和调试 HTML、CSS 和 JavaScript。你还可以在 Chrome 中安装扩展程序，为浏览器添加额外功能。你可以在 `http://www.google.com/chrome` 下载 Google Chrome。

### 编辑器

为 WordPress 创建插件就像创建 PHP 文件一样简单。PHP 文件实际上是带有 .php 扩展名的文本文件。因此，你可以使用任何基本文本编辑器来开发 PHP 文件。虽然文本编辑器当然可以完成工作，但它们不会提供语法高亮、函数查找、拼写检查等更高级的功能。

### NetBeans IDE

NetBeans IDE 是一个流行的编辑器，是一个基于 Java 的开源开发环境。因此，它可以在任何支持 Java 虚拟机的平台上运行，包括 Windows、Mac OS、Linux 和 Solaris。NetBeans 支持带有语法高亮的 PHP、使用 Xdebug 进行 PHP 调试、远程和本地项目开发，以及更多功能。有关更多信息并下载 NetBeans，请访问 `http://netbeans.org/`。

### Notepad++

Notepad++ 是一个流行的开源文本编辑器，可在 Windows、Mac OS 和 Linux 上运行。该编辑器是一个轻量级文本编辑器，类似于标准记事本，但提供许多功能，包括语法高亮、宏和插件、自动补全、正则表达式查找和替换等。要下载 Notepad++，请访问 `http://notepad-plus-plus.org/`。





## TextMate

TextMate 是一款适用于 Mac OS X 的 GUI 文本编辑器。它在开发者中很受欢迎，因为它具备一些面向编程的功能。这些功能包括嵌套作用域、捆绑包（代码片段、宏和命令分组）、项目管理等。你可以在 http://macromates.com/ 下载 TextMate。

## Coda

Coda 是另一款专注于 Web 开发功能的 Mac 编辑器。它不仅是一款编辑器，还具备文件传输和 SVN 支持。Coda 的目标是成为你进行 Web 开发时所需的唯一程序。你可以访问 Coda 的官方网站 http://www.panic.com/coda/。

## 使用 FTP、SFTP 和 SSH 部署文件

开发插件时，你需要决定是打算在本地计算机上运行 WordPress 的本地实例，还是使用外部 Web 服务器。如果使用外部服务器，你需要使用某种方法将文件推送到你的服务器。最流行的方法是使用 FTP。

FTP，即文件传输协议，是一种标准网络协议，用于将文件从你的计算机复制到另一台计算机，或在此情况下的 Web 服务器。对于 FTP，FileZilla 是一款免费开源的 FTP 客户端，适用于 Windows、Mac 和 Linux。你可以在 http://filezilla-project.org/ 了解更多关于 FileZilla 的信息并下载客户端。

SFTP，即安全文件传输协议，也是部署文件到服务器的流行方法。FTP 和 SFTP 之间的主要区别在于 SFTP 是加密的。这意味着你传输的任何账户信息、用户名、密码和文件都通过加密传输发送。许多流行的 FTP 客户端（包括 FileZilla）也支持 SFTP。

SSH，即安全外壳协议，是向 Web 服务器传输文件的第三种选择。SSH 不仅仅是一种传输文件的方式。例如，你可以使用 SSH 与 MySQL 交互。一个流行的 SSH 客户端是 PuTTY，它运行在 Windows 和 UNIX 平台上，可在 http://www.putty.org/ 找到。Mac 用户在使用 SSH 时可以使用名为 Terminal 的内置 shell。

## phpMyAdmin

偶尔你可能需要直接处理 WordPress 数据库。最常见的方法是使用 phpMyAdmin，这是一个用 PHP 编写的免费工具，提供了一个简单的 Web 界面来查看和管理 MySQL 数据库。大多数 Web 主机默认安装了此工具。

使用 phpMyAdmin，你可以轻松查看插件向 WordPress 表中添加了哪些数据。这可以显著帮助加快调试过程。你也可以通过下载 http://www.phpmyadmin.net/home_page/downloads.php 的软件包在计算机上运行 phpMyAdmin。

> MySQL 也可以通过 SSH 进行管理；但是，SSH 是命令行界面，比使用 phpMyAdmin 的 Web 界面要高级一些。

## 总结

作为插件开发者，你需要在开发者工具箱中拥有一套可靠的工具。每个开发者的工具箱都是独特的，并根据你的喜好和服务器设置进行定制。熟悉你的开发工具可以帮助你在 WordPress 中创建专业插件时感到自如。如果你没有一套偏好的工具，你应该多打听一下，看看其他开发者使用什么。与其他程序员交流他们使用和推荐的工具总是很有趣的。

开发时，新闻和社区网站与你的工具同样重要。这些网站可以帮助你扩展插件开发知识，了解新功能及这些功能的正确用法，并成为 Web 上最伟大社区的一部分：WordPress 社区。继续编码！

## $

（美元符号）
jQuery 对象，336
函数快捷方式，336

## A

abs( ) PHP 函数，129
absint( ) 函数，131, 442
动作钩子，2
动作钩子，29
add_action( )，38
自定义示例，53
did_action( ) 函数，36
do_action( )，30
do_action_ref_array( )，32–33
remove_action( )，33–34
remove_all_actions( )，34
has_action( )，35
init，37
参数，多个，30
插件已加载，36–37
pre_get_posts，32–33
save_post，82, 85
标签，30
template_redirect，38
template_include，64, 440
wp_dashboard_setup，74
wp_head，30, 59
动作，31–32
创建函数，18–20
激活，18–19
活动插件，9
add_action( ) 函数，31, 82
博客选项，9
add_blog_option( ) 函数，403
add_feed( ) 函数，421
add_filter( ) 函数，40
add_menu_page( ) 函数，60
add_meta_box( ) 函数，79–80
add_options_page( ) 函数，164
add_options_page( ) 函数，62

add_permastruct( ) 函数，415–416
add_post_meta( ) 函数，314–315
add_rewrite_tag( ) 函数，414–415
add_settings_error( ) 函数，176
add_settings_field( ) 函数，171–172
add_settings_section( ) 函数，171–172
add_theme_page( ) 函数，434, 437
add_shortcode( ) 函数，276–277
admin_menu_page( ) 函数，61
admin_user_meta( ) 函数，183
add_user_to_blog( ) 函数，458–459
管理员代码，条件，13
Admin Lang 插件，188–190
管理员页面，脚本，351–352
admin_menu 动作钩子，38
admin_init( ) 函数，362
Ajax
最佳实践，341
代码示例，338–340
调试，372–373
流程，338
简介，337
请求，338
客户端，358–359
创建，359–360
脚本，nonce，127
安全性
nonces，370
权限，370
Akismet 插件，4
album_artist 分类法，321–323
album_genre 分类法，321–323
all-in-one pack 插件，151–152
All in One SEO Pack 插件，4
替代 API
构建，268–269
从插件轮询，264–268

[amazon asin="12345*"]
[booktitle=/amazon]
短代码，275–276
antispambot( ) 函数，297
Apache
mod_rewrite URL，404–405
API（应用程序编程接口）
替代
构建，268–269
从插件轮询，264–268
数据库小部件，2, 75
数据库，2
Google 地理编码，287–288
Google 地图，290–295
HTTP，2
选项，2, 163–168
插件，2
远程
读取，JSON 和，255–259
发送数据，259–261
远程数据，288–289
重写，2, 403
自托管，269
设置，2, 169–180
短代码，2, 271–272
暂存数据，2, 180–183
小部件，2
apply_filters( ) 函数，39–40, 53
apply_filters_ref_array( ) 函数，41, 53
任意内容，262–263
数组
$clean，129
数据，清理，144
选项
加载，166
保存，164–165
附件，300
作者 URI，14
权威性，意图和，120–121
autoload 参数，167
隔离的插件选项，168
切换，168

## B

- 向后兼容性，463-464
- BB 代码，283-285
- bbPress
    - 最佳实践
        - Ajax，341
        - $clean 数组，129
        - 每用户元数据，190
        - 角色，160-161
- 博客（多站点），428-429
- 博客骚扰插件，391-395
- $blog_id 全局变量，429
- 博客
    - get_blog_details() 函数，430
    - get_blog_post() 函数，429
    - 文章
        - 检索，429-430
    - restore_current_blog()，431
- boj_add_excerpts_to_pages() 函数，37
- boj_addfeed_add_feed() 函数，421
- boj_add_related_posts_to_content() 函数，47
- boj_admin_comment_text() 函数，49
- boj_admin_settings_page() 函数，38
- boj_ajax_button() 函数，显示，112
- boj_alert_box_load_script() 函数，111
- boj_alt_block() 函数，265-266, 266
- boj_aw_ajax() 函数，364
- boj_aw_register_widget() 函数，69
- boj_cache_related_posts() 函数，476
- boj_count_published_posts() 函数，105
- boj_create_user() 函数，205
- boj_cron_delete_init() 函数，396
- boj_cron_days_old() 函数，397
- boj_cron_delete_comments() 函数，399
- boj_function_reminder() 函数，377
- boj_cron_hook()，376
- boj_cron_menu() 函数，376
- boj_cron_purge_cache() 函数，391, 392
- boj_cron_rev_admin_init() 函数，388
- boj_cron_rev_delete() 函数，386, 387, 389
- boj_cron_settings() 函数，376, 377
- boj_display_home_page_posts() 函数，42
- boj_dashboard_example() display() 函数，76
- boj_dashboard_example() widget() 函数，74
- boj_display_blog_list() 函数，119
- boj_display_blog_news() 函数，108
- boj_display_user_website() 函数，208
- boj_feed_reminder() 函数，376
- boj_ep_add_rules() 函数，419
- boj_error_plugin_author_box() 函数，469
- boj_example_farewell_message() 函数，31
- boj_footer_message() 函数，100
- boj_footer_user_logged_in() 函数，198
- boj_force_admin_color() 函数，206
- boj_Forum_Roles() 函数，234
- boj_Forum_Roles_eta() description() 函数，39
- boj_get_favorite_food() 函数，104
- boj_get_image() 函数，104
- boj_gmap_generate_map() 函数，292
- boj_gmap_generate_map() 函数，287-288, 289
- boj_installer_counter() 函数，204
- boj_install() 函数，19
- boj_ja_add_script() 函数，19
- boj_list_users_of_blog() 函数，201
- boj_lightbox_log_request() 函数，251
- boj_lightbox_log_request() 函数，80
- boj_mbe_function() 函数，80
- boj_mbe_image_admin_scripts() 函数，87
- boj_mbe_image_admin_styles() 函数，88
- boj_mbe_image_create() 函数，84
- boj_mbe_image_function() 函数，85
- boj_mbe_save_meta() 函数，82
- boj_menu_example_create_menu() 函数，60
- boj_multisite_add_user_to_site() 函数，454
- boj_multisite_create_menu() 函数，44
- boj_multisite_alert_network() 函数，437
- boj_multisite_switch_menu() 函数，431
- boj_multisite_switch_page() 函数，433
- boj_my_plugin_shortcode() 函数，310
- boj_myplugin_create_options() 函数，168
- boj_myplugin_page_title() 函数，182
- boj_My_Plugin_Loader_class，52
- boj_myplugin_process_ajax() 函数，359
- boj_options_create() 函数，168
- boj_myplugin_section_text() 函数，172, 175
- boj_myplugin_setting_input() 函数，172
- boj_myplugin_setup() 函数，53
- boj_myplugin_uninstall() 函数，22
- boj_myplugin_validate() 函数，173
- boj_myplugin_display_post_link() 函数，103
- boj_myplugin_comments() 函数，54
- boj_private_content_register_shortcodes() 函数，228
- boj_products_display() 函数，416
- boj_products_rewrite() 函数，415
- boj_randomly_order_blog() 函数，33
- boj_retrieve_blog_array() 函数，46
- boj_rss_activate() 函数，410
- boj_rss_add_query_var() 函数，410
- boj_rss_add_rules() 函数，409
- boj_acs_24hours() 函数，296
- boj_last_alert_box() 函数，111
- boj_single_template() 函数，50-51
- boj_singular_post_css() 函数，38
- boj_abt_blogpost() 函数，260
- boj_super_function() 函数，23
- boj_terms_of_service_link() 函数，101





## B

- box_ti_ask_twitter() 函数, 257, 258
- box_ti_see_infos() 函数, 58
- box_user_avatars() 函数, 200
- box_user_contactmethods() 函数, 216
- box_user_favorite_post_form 函数, 218
- box_user_welcome_message() 函数, 209
- box_utage_addpage() 函数, 124
- box_utages_find_orphans() 函数, 126
- box_utages_message() 函数, 125
- box_utage_do_action() 函数, 126
- box_validation_date() 函数, 135
- box_widget_cron_menu() 函数, 382
- box_widgetexample_register_widgets() 函数, 64
- book 仪表盘, 300
- [book] 短代码, 273
- [book_list] 短代码, 274–275
- 花括号, 样式, 25
- 品牌插件, 490–491
- 损坏的插件, 7
- 浏览器, 507
- 内置用户角色, 5
- button-primary 类, 92–93
- button-secondary 类, 92–93
- 按钮, 92–93

## C

- 缓存, 473–474
  - 内置方法, 474
  - 删除缓存数据, 474–475
  - 函数, 474
  - 参数, 474
  - wp_cache_add(), 475
  - wp_cache_delete(), 475
  - wp_cache_get(), 475
  - wp_cache_replace(), 475
  - wp_cache_set(), 475
  - 加载缓存数据, 474–475
  - 插件, 475–477
  - 瞬时数据和, 181
  - 保存缓存数据, 474–475
- 日历, 300
- 回调, 类方法和卸载钩子, 22
- 分类法, 318
- check_admin_referer() 函数, 123
- checked() 函数, 70
- class_exists() 函数, 卸载钩子的回调, 22
- 类变量, $wpdb 对象, 139–160
- 类, 钩子, 51–52
- $_GET, 129
- $_POST, 129
- 客户端安装, 已弃用, 466
- 客户端 XML 解析, 371–372
- Coda, 508
- 代码, 在文档就绪时启动, 337
- Codex 函数参考, 501
  - 搜索, 501
- 编码标准, 22
  - 花括号样式, 25
  - 文档, 23
  - 文件, 命名, 23–24
  - 函数, 命名, 23–24
  - 缩进, 24
  - 引号, 24
  - 空格使用, 25–26
  - SQL 语句, 26
  - 变量, 命名, 23–24
- 集合数据, 191
- 评论 BB 代码, 283–285
- 默认评论插件, 395–400
- 从前端删除, 367–372
- PHP 注释, 498
- comment_text 过滤钩子, 49
- 评论博客, 49
- WordPress 星球, 506
- Twitter, 506
- WeBlogToolsCollection.com, 506
- WordPress 星球, 505
- WPEngineer.com, 506
- 一致性钩子, 92–93
  - 栏字段, 93–94
  - 标题, 90–91
  - 图标, 91
  - 链接, 93
  - 参数, 91–92
  - 消息, 95–96
  - 表格, 94–95
  - WordPress UI, 90
- Contact Form 7 插件, 4
- Cookie, 清理, 143
- 核心文档, 内联, 497–499
  - 函数, 查找, 499
- 钩子, 36
- 核心文件
  - formatting.php, 499
  - functions.php, 499–500
  - pluggable.php, 500
  - plugin.php, 500
  - 插件和, 500
  - post.php, 500–501
- 核心脚本
  - JavaScript, 345–346
  - 替换, 347
  - wp_enqueue_script(), 342–343
- 修正调试消息, 468–472
- 角落骚扰插件, 391–395
- 删除评论插件, 395–401
- 事件
  - 重复性, 376–378
  - 单次, 379–381
  - 取消调度, 381
  - 倒带, 385
- 执行, 375–376
- 间隔, 指定, 382
- 文章修订版, 每周删除, 386–391
- 跟踪, 386
- CSRF (跨站请求伪造), 2
- CSS 文件, 348
- CURL 扩展, 241
- current_filter() 函数, 45
- current_theme() 函数, 118
- 自定义字段, 313
- 自定义钩子
  - 动作, 示例, 53
  - 优点, 53
  - 过滤器, 示例, 54–55
  - 函数, 52–53

## D

- 仪表盘小部件 API, 2, 75
- 仪表盘小部件, 2
  - 创建, 74–75
  - 选项, 75–79
- 数据, 定义集, 清理, 144–145
- 数组, 清理, 144
- 数据存储, 191
  - 表格, 自定义, 191–193
- 数据库 API, 2, 191–193
- 数据库
  - 数据清理, 147–148
  - 查询, 清理, 141
  - URL 结构, 134
- 日期, 133
- dbDelta() 函数, 192
  - SQL 语句格式, 194
  - 测试运行, 196
- 停用函数, 18–20
- deactivate_plugin() 函数, 19
- 停用, 19
- 停用插件, 19–20
  - 卸载, 20
- 调试信息, 显示, 195
- 调试沙箱, 195
- 调试, 463–467
  - Ajax, 372–387
  - 启用, 467
  - 消息, 468–469
  - 显示, 468–472
  - WP_DEBUG_LOG, 472
  - debug_log 文件, 473
- delete_blog_option() 函数, 452
- delete_option() 函数, 167, 498
- delete_post_meta() 函数, 317
- delete_transient() 函数, 181
- delete_user_meta() 函数, 183
- 删除, 167
- 删除文件, 508
- 弃用函数, 465–466
- 开发, 26–27
  - 检查当前, 464–465
  - 更新, 505
- did_action() 函数, 36
- 指令, 插件, 3, 8–9
  - Akismet, 4
  - All in One SEO Pack, 4
  - Contact Form, 4
  - Google XML Sitemaps, 4
  - NextGEN Gallery, 4
  - 插件安全, 8
  - wp-content/plugins, 8
- do_action() 函数, 30, 53
- do_action_ref_array() 函数, 32–33
- 文档, 阅读源代码, 337
- 文档, 23
  - 内联, 497–499
  - delete_option() 函数, 498
  - PHPdoc, 23
- do_shortcode() 函数, 282–283, 283
- 双引号, 24
- Drop-In 插件, 9
- 双重许可, 480
- 动态脚本, 354–358

## E

- 输出字符串, 99–108
- 编辑插件, 8
- 编辑器, 507
  - Coda, 508
  - NetBeans IDE, 507
  - Textpad, 507
  - Notepad++, 508
- 电子邮件, 5–6
  - 地址混淆, 296–297
  - 字符串
    - 清理, 136–137
    - 验证, 136–137
- 端点 (URL), 417–421
- 入队脚本, 347–348
- 环境变量, 清理, 142–143
- 错误处理, 472–473
  - 启用, 472–473
  - 文件位置, 473
  - 日志文件, 473
  - WP_DEBUG_LOG, 472
- 错误
  - 调试信息显示, 195
  - 致命, 插件, 7
  - 验证, 59, 176–177
  - 验证错误, 459
- 转义
  - 转义, 66
  - esc_attr_e(), 101
  - esc_attr_x(), 103–104
  - esc_html_e(), 101–102
  - esc_html_x(), 102
  - esc_html(), 101
  - esc_sql(), 104
  - esc_url(), 148
- 事件日历, 300
- 事件, 加载, 337
- 事件 (cron)
  - 重复性, 376
  - 单次, 379–381
  - 取消调度, 381
- 摘录, 382–385
- excerpt() 函数, 102–103
- 表是否存在, 193
- 过期选项
  - delete_option(), 181
  - 检索, 181
  - 保存, 181
- extract() 函数, 292

## F

- 名言, 300
- 致命错误, 插件, 7
- 反馈, 验证错误, 176–177
- Feed
  - 格式, 421
  - 注册, 421–422
- fetch_feed() 函数, 269–270
- 字段, 插件管理页面, 177–180
- 文件
  - 核心文件
    - formatting.php, 499
    - functions.php, 499–500
    - pluggable.php, 500
    - plugin.php, 500
    - plugins.php, 500
    - post.php, 500–501
  - 部署, 508
  - 命名, 23–24
  - 插件, 组织, 13
  - 翻译, 13
    - MO, 113
    - PO, 113
    - 置顶, 115
    - 工具, 113–114
- 过滤钩子, 2, 29, 40
  - apply_filters_ref_array() 函数, 41
  - comment_text, 49
  - current_filter() 函数, 45
  - 示例, 54–55
  - has_filter() 函数, 44–45
  - post_results, 42
  - remove_all_filters() 函数, 44
  - remove_filter() 函数, 43
  - 模板标签, 49–50
  - the_content, 47–48
  - the_title, 48–49
- 过滤器, apply_filters() 函数, 39–40
- Firebug, 407
- flush_rewrite_rules() 函数, 410
- 文件夹
  - 插件, 12
  - 结构, 13–14
- 页脚, 脚本, 348–349
- fopen() 函数, 241
- fopen() 流, 240
- force_ssl_admin() 函数, 137–138
- 表单字段, 93–94
- 表单 nonce, 123
- formatting.php 文件, 499
- 表单, 设置 API, 173–174
- 表单, 503–504
- 自由软件, 482
- 友好 URL, 241
- FTP (文件传输协议)
  - 部署文件, 508
  - 插件, 8
- 函数参考 (Codex), 501
- function_exists() 函数, 464
- 函数
  - _, 100
  - __(), 131, 442
  - 动作钩子, 30
  - 激活, 18–20
  - add_action(), 31, 82
  - add_blog_option(), 452
  - add_feed(), 421
  - add_links_page(), 40
  - add_management_page(), 60
  - add_meta_box(), 79–80
  - add_option(), 164
  - add_options_page(), 62
  - add_posts_page(), 415–416
  - add_post_meta(), 314–315
  - add_rewrite_rule(), 409
  - add_rewrite_tag(), 415–416
  - add_settings_error(), 176
  - add_settings_field(), 171–172
  - add_settings_section(), 171–172
  - add_shortcode(), 273, 276–277, 434, 437
  - admin_submenu_page(), 61
  - add_user_meta(), 183
  - add_to_blog(), 453, 454
  - admin_url(), 362
  - antispambot(), 297
  - apply_filters(), 39–40
  - apply_filters_ref_array(), 41
  - box_add_excerpts_to_pages(), 37
  - box_added_add_feed(), 424
  - box_add_related_posts_to_content(), 47
  - box_add_role_to_comment_text(), 49
  - box_alert_box_display_settings_page(), 38
  - box_alert_box_display_buttons(), 112
  - box_alert_box_display_script(), 111
  - box_altapi_check(), 265–266, 266
  - box_array_ajax(), 364
  - box_register_widgets(), 69
  - box_cache_registered_posts(), 476
  - box_published_posts(), 105
  - box_create_user(), 205
  - box_cron_comment_init(), 396
  - box_delete_old(), 397
  - box_delete_comments(), 399
  - box_cron_email_reminder(), 377
  - box_cron_menu(), 376
  - box_cron_pester_check(), 391, 392
  - box_cron_rev_admin_init(), 388
  - box_cron_rev_delete(), 386, 387, 389
  - box_cron_settings(), 376, 377
  - box_create_home_page(), 407, 422
  - box_dashboard_example_display(), 76
  - box_dashboard_example_init(), 74
  - box_debug_output(), 119
  - box_display_blog_name(), 108
  - box_display_user_website(), 208
  - box_email_reminder(), 376
  - box_ep_add_rules(), 419
  - box_error_rule_author(), 464
  - box_example_footer_message(), 31
  - box_footer_message(), 198
  - box_footer_user_logged_in(), 198
  - box_force_admin_color(), 206
  - box_roles(), 234
  - box_front_page_meta_description(), 39
  - box_get_favorite_food(), 104
  - box_get_text_message(), 101
  - box_gmap_generate_map(), 292
  - box_geocode(), 287–288, 289
  - box_insert_user(), 204
  - box_is_admin(), 19
  - box_js_add_script(), 343
  - box_l10n_users(), 201
  - box_logthttp_log_request(), 251
  - box_mce(), 80
  - box_mce_function(), 80
  - box_mbe_image_admin_scripts(), 87
  - box_mbe_image_admin_styles(), 88
  - box_mbe_image_create(), 84
  - box_mbe_image_function(), 85
  - box_mbe_save_meta(), 82
  - box_menu_example_create_menu(), 60
  - box_menu_example_add_user_to_site(), 454
  - box_multisite_create_menu(), 447
  - box_multisite_latest_news(), 437
  - box_multisite_switch_menu(), 431
  - box_multisite_switch_page(), 433
  - box_multisite_switch_shortcode(), 310
  - box_myplugin_create_options(), 168
  - box_myplugin_set_song_title(), 182
  - box_myplugin_process_ajax(), 359
  - box_myplugin_recreate_options(), 168
  - box_myplugin_insert_text(), 172, 175
  - box_myplugin_setting_input(), 175
  - box_myplugin_installer(), 53
  - box_myplugin_validate(), 22
  - box_options_insert_post(), 175
  - box_options_post_link(), 103
  - box_posts_by_comments(), 54
  - box_posts_content_rss_shortcodes(), 228
  - box_products_display(), 416
  - box_products_rewrite(), 415
  - box_random_order_blog_posts(), 33
  - box_remove_empty_array(), 46
  - box_rss_activate(), 410
  - box_rss_add_query_var(), 410
  - box_rss_add_rule(), 409
  - box_scr_24hours(), 296
  - box_show_alert_box(), 112
  - box_single_template(), 50–51
  - box_singular_post_css(), 38
  - box_stb_nextpost(), 260
  - box_super_function(), 23
  - box_terms_of_service_link(), 101





## 函数（续）
- bloginfo_ask_twitter(), 257, 258
- bloginfo_url(), 258
- blog_user_avatars(), 200
- blog_user_contactmethods(), 216
- blog_user_favorite_post(), 218
- blog_user_welcome_message(), 209
- blog_utags_add_page(), 124
- blog_utags_find_orphans(), 126
- blog_utags_message(), 125
- blog_utags_do_action(), 126
- blog_validate_date(), 135
- blog_view_cron_menu(), 382
- blog_widget_example(), 64
- register_widgets(), 64
- check_admin_referer(), 123
- ccd(), 70
- current_filter(), 45
- current_user_can(), 118
- custom_hooks(), 52-53
- dbDelta(), 192
- delete_blog_option(), 19-20
- deactivate_plugins(), 19
- delete_blog_option(), 452
- delete_option(), 167, 498
- delete_post_meta(), 317
- delete_site_option(), 181
- delete_user_meta(), 183
- 已弃用, 465-466
- did_action(), 36
- do_action(), 30
- do_shortcode(), 282-283, 283
- _e(), 函数, 100
- esc_attr(), 函数, 100
- esc_attr(), 66
- esc_attr_e(), 101
- esc_attr_x(), 103-104
- esc_html(), 101-102
- esc_html_x(), 104
- esc_html_x(), 104
- esc_sql(), 148
- ex(), 102-103
- register_activation_hook(), 36
- fetch_feed(), 269-270
- 查找, 499
- flush_rewrite_rules(), 410
- fopen(), 241
- force_balance_tags(), 37-38
- feed(), 241
- get_blog_details(), 430
- get_bloginfo(), 19
- get_blog_option(), 452
- get_blog_post(), 429
- get_currentuserinfo(), 119-120
- get_option(), 165-166
- get_post_meta(), 80-81, 315-316
- get_posts(), 411-412
- get_results(var), 155-156
- get_sitestats(), 459
- get_super_admin(), 458
- get_template(), 321
- get_transient(), 181
- get_user_count(), 459
- get_user_meta(), 183
- grant_super_admin(), 457
- has_blog(), 35
- has_filter(), 44-45
- home_url(), 17
- initialize_map(), 290
- init(), 398
- is_blog_user(), 453
- is_email(), 136
- is_multisite(), 429
- is_tax(), 328-329
- is_archive(), 层级, 327-328
- json_decode(), 256
- json_encode(), 256
- like_escape(), 148
- load_textdomain(), 99
- 多站点, 429-430
- nl(), 104-105
- map(), 23-24
- noop(), 106-107
- nx(), 105-106
- noop(), 107-108
- parse_request(), 406-407

### PHP
- abs(), 129
- 动作, 31-32
- 已弃用, 465-466
- function_exists(), 464
- get_users(), 464
- get_users(), 464
- intval(), 129, 131
- is_array(), 442
- is_array(), 131
- is_serialized(), 135
- 可插入式, 3
- plugins_api(), 267
- plugins_url(), 17

- register_activation_hook, 36
- register_activation_hook(), 18
- register_deactivation_hook, 36
- register_deactivation_hook(), 19-20
- register_post_type(), 301-304
- register_setting(), 171
- register_taxonomy(), 119, 320
- register_widget(), 64
- remove_action(), 33-34, 34
- remove_all_actions(), 34
- remove_all_filters(), 44
- remove_filter(), 43
- remove_rewrite_rule(), 455-456
- restore_current_blog(), 431, 444
- __return_empty_array(), 46-47
- revoke_super_admin(), 457
- sanitize_email(), 136-137
- sanitize_key(), 133
- sanitize_sql_orderby(), 148
- selected(), 70
- settings_fields(), 173-174
- shortcode_atts(), 181
- shortcode_atts(), 282, 292
- site_url(), 17
- switch_to_blog(), 431-433, 444
- switch_to_blog(), 327
- the_content(), 312
- the_excerpt(), 312
- the_permalink(), 312
- the_title(), 311
- update_blog_option(), 452
- update_option(), 164-165
- update_post_meta(), 82, 86
- update_user_meta(), 183
- update_user_meta(), 183
- wp(): parse_request(), 406
- wp_dashboard_widget(), 74, 76
- wpautop(), 43
- wp_cache_add(), 475
- wp_cache_delete(), 475
- wp_cache_get(), 475
- wp_cache_replace(), 475
- wp_cache_set(), 475
- wp_default_scripts(), 346
- wp_dequeue_script(), 346
- wp_enqueue_script(), 87, 110-111, 343, 344-345
- wp_enqueue_style(), 87
- wp_enqueue_scripts(), 383
- wp_localize_script(), 110
- wpmu_create_blog(), 110, 446-452
- wp_next_scheduled(), 376, 381
- wp_redirect(), 142
- wp_register_script(), 247, 347-348
- wp_reset_post(), 242
- wp_remote_head(), 242
- wp_remote_post(), 242
- wp_schedule_event(), 376
- wp_schedule_single_event(), 376
- wp_scheduled_event(), 381
- _x(), 102
- functions.php 文件, 499-500

## G
- [画廊] 短代码, 272
- 通用查询, 156-157
- GET 会话, 238
- get_blog_details() 函数, 430
- get_bloginfo() 函数, 19
- get_bloginfo() 函数, 452
- get_blog_post() 函数, 429
- get_currentuserinfo() 函数, 119-120
- get_option() 函数, 165-166
- get_post_meta() 函数, 80-81, 315-316
- get_query_var() 函数, 411-412
- get_posts() 函数, 155-156
- get_row() 方法, 153-154
- get_sitestats() 函数, 459
- get_super_admin() 函数, 458
- get_term() 函数, 324
- get_transient() 函数, 181
- get_user_count() 函数, 459
- get_user_meta() 函数, 183
- get_users() 函数, 164
- getid3 库, 153
- 全局变量, $blog_ID, 429
- GlotPress 翻译工具, 114
- GNU 通用公共许可证 (GPL), 15
- GNU gettext 翻译工具, 114
- 良好实践。参见最佳实践
- Google, 标签, 4
- Google Chrome, 507
- Google 地理编码 API, 287-288
- Google 地图, 286-287
- Google 地理编码 API, 287-288
- Google 地图 API, 287-288
- goo.gl, 290-295
  - 插件, 实现, 292-295
- Google XML 站点地图插件, 4
- GPL (通用公共许可证), 15, 480
- grant_super_admin() 函数, 457

## H
- has_action() 函数, 35
- has_filter() 函数, 44-45

### 标头
- 创建, 14
- 脚本, 348
- Headway 协助, 90-91
- home_url() 函数, 17

### 钩子
- 动作, 2, 29
- admin_menu, 38
- did_action() 函数, 36
- do_action_ref_array() 函数, 32-33
- has_action() 函数, 35
- init, 37
- 参数, 30
- plugins_loaded, 36-37
- post_get_option() 函数, 32-33
- pre_get_posts() 函数, 33-34
- 移除动作, 82, 85
- save_post, 82, 85
- 标签, 30
- template_redirect() 函数, 38
- template_redirect() 设置, 74
- wp_head, 30, 39
- 动作, remove_all_actions() 函数, 34
- 类, 51-52
- 自定义动作示例, 53
- 优点, 53
- 过滤器示例, 54-55
- 过滤器, 2, 29, 40-53
- apply_filters_ref_array 函数, 41
- 评论函数, 49
- 内容函数, 45
- has_filter() 函数, 44-45
- post_all_filters() 函数, 42
- remove_filter() 函数, 43
- template_include, 49-50
- the_content, 47-48
- the_title, 48-49

### 国际化
- 定位, 代码搜索, 56
- 参考列表, 56-57
- 变量, 56
- 钩子数据库, 303

### HTML (超文本标记语言)
- 片段, 净化, 137-138
- nocache, 净化, 139-140
- 标签, 净化, 138

### HTTP API, 2
- 替代 API
  - 构建, 268-269
- 参数, 插件, 264-268
- 参数, 默认, 250
- 代理支持, 248-249
- 远程 API
  - 来自的请求, JSON 和, 255-259
  - 发送数据, 259-261
- 远程馈送, 259-261
- 请求过滤, 249-254
- 请求, 254-255
- 过滤, 249-254
- wp_remote_functions, 242
- 常量, 函数, 247-248
- 输入参数, 243-244
- 返回值, 244-247

### HTTP (超文本传输协议), 237
- 状态码, 239
- 类, 239
- HTTP 请求, 237-238
  - 客户端/服务器, 238
  - PHP
    - CURL 扩展, 241
    - fopen() 函数, 241
    - fopen() 流, 240
    - fsockopen() 函数, 241
    - HTTP 扩展, 240
    - 请求/响应协议, 238
  - HTTP 事务, 238-239

## I
- i18n（国际化）, 98
- 非活动插件, 9
- 包含, 24
- init 动作钩子, 37
- initialize_map() 函数, 290

### 内联文档, 497-499
- delete_option(), 497
- 函数, 498

### 内联脚本, 349-350

### 输入
- 参数, wp_remote_functions, 243-244
- 用户, Settings API, 172-173
- 验证, 172-173
- 值, 130-131
- 净化, 7-8

### 安装
- 过时, 466
- 插件, 7-8

### 集成
- 净化, 131-132
- 验证, 131-132
- 内部标识符字符串, 133

### 国际化
- 优点, 98-99
- JavaScript, 110-113
- 站点语言, 98-99
- 翻译准备, 99
- intval() PHP 准备, 129, 131
- is_array() PHP 函数, 442
- is_blog_user() 函数, 453
- is_email() 函数, 136
- is_feed() 函数, 341
- is_multisite() 函数, 429
- isset() PHP 函数, 77, 82
- is_tax() 函数, 328-329
- is_taxonomy_hierarchical() 函数, 327-328

### jQuery, 333
- 优点, 334
- 链式调用, 334-335
- 冲突模式, 336
- 语法, 334-335
- jQuery 对象, 334

### JSON (JavaScript 对象表示法)
- API URL, 256
- get_bloginfo() API, 287
- json_decode() 函数, 256
- json_encode() 函数, 256
- 从远程 API 读取, 255-259
- Twitter Info 插件, 257-258

## K
- KBabel 翻译工具, 114
- KSES 脚本, 138

## L
- 标签, 文章类型, 305

### 语言
- Admin Lang 插件, 188-190
- 国际化, 97-98
- 在文档就绪时启动代码, 337
- Lawgical 翻译工具, 114
- 许可法律咨询, 481
- 库, 共存, 336

### 许可证, 15
- 优点, 481
- GNU, 480
- 自由软件, 482
- 法律咨询, 481
- 选择, 480-482
- 拆分, 480

- like() 函数, 148
- 限制协议, 141
- 链接分类法, 318
- 链接, 包装类, 93

### 加载
- 选项数组, 166
- 插件, 3
- load_plugin_textdomain() 函数, 99
- 本地函数, 96
- 本地路径, 16
- 本地化, 97-98

### 日志记录, 错误日志记录
- 函数, 472-473
- 文件日志记录, 473
- 日志文件, 473

- 循环, 自定义文章类型, 309-311

## M
- 邮件列表, 504
- 地图中的标记, 291
- 仅会员内容显示, 295-296

### 菜单, 59-60
- 添加项目, 62-63
- 移除, 60-62
- 顶级, 61

### 消息, 91-92
- 调试, 467-469
- 纠正, 468-472

### 元框
- 高级, 84-89
- 自定义, 79-80
- 保存数据, 80-84

### 元数据
- 删除, 184, 185-186
- 获取, 185
- 每用户设置, 183
- 文章, 299, 313-314
  - 添加, 314-315
  - 删除, 315-316
  - 检索, 315-316
  - 更新, 315-316
  - 更新, 316-317
- 更新, 184-185

### 方法
- get_row(), 153-154
- get_var(), 153
- prepare(), 157-159
- query(), 156-157
- $wpdb, 151-152

### 切换
- 一体化, 151-152
- SELECT 列, 155
- SELECT 通用结果, 156-157
- SELECT 行, 153-154
- 安全, 150
- $wpdb->insert(), 152
- $wpdb->update() 方法, 151-152

- 混合文本消息, 验证, 132-133
- MO 文件, 113
- mod_rewrite 模块, 404-405

### 多站点
- 优势, 427
- 存档站点, 426
- blog ID, 428-429
- 数据库架构, 表, 460-464
- 已删除站点, 426
- 启用, 427-428
- 函数
  - add_blog_option(), 452
  - delete_blog_option(), 452
- 函数, 429-430





- get_blog_option ( ), 452
- get_sitelinketa ( ), 493
- get_user_current ( ), 459
- restore_current_blog ( ), 432
- switch_to_blog ( ), 431
- update_blog_option ( ), 452
- wpmu_create_blog ( ), 446-452
- 网络站点, 426
- 网络管理快捷方式, 434-440
- 网络内容小部件, 440-446
- 网络用户, 459-460
  - add_user_to_blog ( ), 433
  - 函数, 453, 454
  - blog_multisite_add ( ), 454
  - mu_blogs ( ), 454
  - is_blog_user ( ), 453
  - remove_user_from_blog ( ), 455
- 公共站点, 426
- restore_current_blog, 431-435
- 站点创建, 446-452
- 站点选项, 452
- 站点所有者, 458-459
- 站点管理员, 457-458
- 超级管理员, 457-458
  - get_super_admin ( ), 458
  - 函数, 458
  - grant_super_admin ( ), 458
  - 函数, 457
  - 列表, 458
  - revoke_super_admin ( ), 457
  - 函数, 457
- switch_blogs ( ), 431-434
- 音乐集合, 9
- music_album_post_type, 304-305
- 必用插件, 9
- mysql_fetch_array ( ) PHP 函数, 149
- mysql_query ( ) PHP 函数, 149

## N

- _n ( ) 函数, 104-105
- 插件命名, 11-12
- 导航菜单项, 300
- 导航菜单分类法, 318
- 网络, 304, 326
- NetBeans IDE, 307
- 网络用户 (多站点), 453-457
- NextGEN Gallery 插件, 4
- _noop ( ) 函数, 106-107
- 无冲突模式, 336
- nonconflict ( ) 包装器, 337
- normalize ( ) 净化, 339
  - HTML, 140
- Nonces
  - Ajax 脚本, 127, 370
  - 创建, 122
  - 描述, 121
  - 表单, 123
  - 验证, 123-124
- Notepad++, 507
- _nx ( ) 函数, 105-106
- _nx_noop ( ) 函数, 107-108

## O

- 对象缓存, 474
- 对象, 334
  - jQuery, 334
  - $rewrite, 407
  - SavePermalink, 406, 407-408
  - $wp_rewrite, 406, 407
- 过时的客户端安装, 466
- 在线商店, 300
- uploadevent, 337
- 选项
  - 删除, 167
  - 过期
    - 删除, 181
    - 检索, 181
    - 保存, 181
  - 加载数组, 166
  - 插件, 2
  - 检索, 164-166
  - 保存, 164
    - 数组, 164-165
  - 隔离, 168
  - 临时, 2
- Options API, 163-164
  - 删除选项, 167
  - 加载数组, 166
  - 检索选项, 165-166
  - 保存选项, 164
    - 数组, 164-165
- ORDER BY 子句, 净化, 148

## P

- 页面, 300
  - 脚本, 349
- 分页, 95-96
- 参数
  - 访问图书, 30
  - actionload, 167
  - toolloading, 168
  - 默认, 修改, 250
- 内联文档, 498
- POST 请求, 259-260
- wp_remote_ 函数, 243-244
- parse_request ( ) 函数, 406-407
- 路径, 15-16
  - HTML, 15-16
  - localhost, 17-18
- 模式匹配, 正则表达式, 133
- 每用户设置
  - 最佳实践输入字段, 186-187
  - 保存, 插件创建, 183
  - 用户 ID, 186
  - 用户设置
    - 创建, 183
    - 删除, 185-186
    - 获取, 185
    - 保存, 184
    - 更新, 184-185
- 自定义永久链接, 415-416
- 权限
  - Ajax, 370
  - 用户, 118-120
- 照片集, 300
- PHP
  - 注释, 498
  - 函数, 129
    - abort, 129
    - 动作, 31-32
    - 已弃用, 465-466
    - function_exists ( ), 464
    - global_users ( ) 函数, 464
    - intval ( ), 129, 131
    - is_array ( ), 442
    - is_int ( ), 131
    - isset ( ), 77, 82
    - mysql_fetch_array ( ), 149
    - mysql_query ( ), 149
    - strip_tags ( ), 66, 71
    - stripslashes ( ), 133
  - HTTP 请求
    - CURL 扩展, 241
    - fopen ( ) 函数, 241
    - fopen ( ) 流, 240
    - fsockopen ( ) 函数, 241
    - HTTP 扩展, 240
    - 短 URL 扩展, 240
  - PHP Doc, 26
  - 模板, 498
- phpMyAdmin, 508
- PHPXref, 502-503
- 占位符
  - 多个, 109
  - printf(), 109 PHP 函数, 108
  - print_r(), 108
  - 字符串, 108
- WordPress 星球, 506
- 可插拔函数, 3
- pluggable.php 文件, 500
- 插件激活标签, 124–127
- Plugin API, 2
- 插件文件, 插件命名, 11–12
- 插件管理页面, 174–176
  - 添加字段, 177–180
- 插件目录, 180
- Plugin URI, 140
- plugin.php 文件, 500
- 插件
  - 激活, 18–19
  - 默认设置, 18–19
  - 已激活, 9
  - Admin Lang, 188–190
  - 管理页面, 170
  - Ajax, 5–7
  - blog pester, 391–395
  - 品牌化, 490–491
  - 损坏, 7
  - 缓存与, 475–477
  - 创建, bb code, 283–285
  - 社区, 7
  - 核心文件与, 5
  - 定时任务, 183
  - 删除评论, 395–401
  - 描述, 1
  - 开发清单, 26–27
  - 目录
    - Akismet
    - All in One SEO Pack, 4
    - Contact Form 7, 4
    - Google XML Sitemaps, 4
    - NextGEN Gallery, 4
    - wp-content/mu-plugins, 8
    - wp-content/plugins, 8
  - Drop-ins, 9
  - 编辑, 7
  - 致命错误, 7
  - 文件, 组织, 13
  - 文件夹, 12
  - 结构, 13–14
  - Google Maps API, 292–295
  - 标头, 创建, 14
  - 未激活, 9
  - 安装, 7–8
  - 许可证, 15–78
    - 行为, 481
    - 双重, 480
    - 自由软件, 482
    - 法律建议, 481
    - 选择, 480–482
    - 分割, 480
  - 加载, 3
  - 主菜单, 8
  - 菜单, 59–60
    - 添加项目, 62–63
    - 子菜单, 61–62
    - 顶级, 60–61
  - 管理, 11–12
  - 命名, 11–12
  - 选项, 2
  - 路径, 15–16
    - 加载, 16
    - URL, 17–18
  - 限制, 481
  - 重用, 7, API
  - Rewrite API, 408
  - 检索 URL, 410–411
  - 净化前缀, 12–13
  - 共享, 7
  - 提交到 WordPress.org, 482–484
    - 命名, 493
    - 品牌化, 490–491
    - 反馈, 494–495
    - 命名, 489–491
    - 提交, 481–485
    - 提交, 493–494
    - 网站, 491–493
  - 标签
    - Google, 4
    - Twitter, 4
    - 小部件, 4
  - 分类法, 文章类型, 329–332
  - 功能测试, 10
  - 主题与, 99
  - 翻译, 99
  - 更新, 6
  - 升级, 263–264
  - WordPress 与, 2–3
  - 版本兼容性, 18
- plugins_loaded 函数, 267
- plugins_loaded 动作钩子, 36–37
- plugins_url() 函数, 17
- 插件, 113
- Poedit 翻译工具, 114
- Poote 翻译工具, 114
- POST 请求
  - 格式化参数, 259–260
  - 发送到远程 API, 259–261
  - Simple Backup 插件, 260–261
- 修订版本, 每周删除, 386–391
- 文章标签云, 318
- 文章类型
  - 自定义
    - 循环, 309–311
    - 检索内容, 311–312
  - 自定义功能, 306–308
  - 存在性检查, 312–313
  - 标签, 305–309
  - 循环, 300–311
  - 页面, 300
  - 注册, 300–305
  - 分类法, 308–309
    - 分配, 323–324
    - 分类法, 329–332
  - 使用, 309–313
- post_type 文件, 500–501
- 文章
  - 附件, 300
  - 博客文章, 300
  - 图书数据库, 300
  - 事件日历, 300
  - 著名博客, 300
  - 图片幻灯片, 300
  - 元数据, 299, 313–314
    - 添加, 314–315
    - 删除, 311
    - 编辑, 315–316
    - 检索, 316–317
  - 音乐集合, 300
  - 导航菜单项, 300
  - 在线商店, 300
  - 照片, 300
  - 照片集, 300
  - 产品推荐语, 300
  - 修订版本, 300
  - 分类法, 300
  - tax_query, 325–327
- posts_results 过滤钩子, 42
- POT 文件, 创建, 114–115
- 前缀, 12–13
- pre_get_posts, 32–33
- pre_get_posts 方法, 157–159
- print() PHP 函数, 占位符与, 108
- 产品推荐语, 300
- 个人资料页面图像字段, 186–187
- 编程
  - 公告, 493
  - 插件命名, 493
  - 网站, 489–491
  - WordPress 网站, 491–493
- 协议, 333–334
- 代理服务器, HTTP API, 248–249
- 公共页面, 333–354
- 查询
  - 数据库, 净化, 147–148
  - 通用, 156–157
  - 流程概述, 406–407
  - SQL 注入, 防护, 157–159
  - 跟踪, $wpdb 对象, 159
  - 变量, 注册, 409
  - query() 方法, 156–157

## Q

- 引号, 24, 300

## R

- 阅读更多链接, 360–367
- 记录类型, 191
- 递归短代码, 283
- 重定向, URL, 净化, 141–142
- 钩子参考, 56–57
- register_activation_hook() 函数, 18, 36
- register_deactivation_hook() 函数, 19–20, 56
  - 源, 421–422
  - 查询变量, 409
  - 注册文章类型, 409
  - 多个文章类型, 304–305
- register_post_type() 函数参数, 303
- register_meta_box 参数, 303
- register_post_type() 函数, 303
  - can_export 参数, 303
  - capabilities 参数, 302
  - capability_type 参数, 302
  - exclude_from_search 参数, 301
  - has_archive 参数, 301
  - hierarchical 参数, 302
  - labels 参数, 302
  - map_meta_cap 参数, 303
  - menu_icon 参数, 303
  - menu_position 参数, 303
  - public 参数, 303
  - publicly_queryable 参数, 301
  - query_var 参数, 302
  - rewrite 参数, 302
  - show_in_nav_menus 参数, 303
  - show_ui 参数, 301
  - supports 参数, 301–302
  - taxonomies 参数, 303
- 注册脚本, 347–348
- 注册短代码, 273–277
- 注册分类法, 319–323
- 注册小部件, 69
- register_activation_hook() 函数, 303
  - capabilities 参数, 302
  - capability_type 参数, 302
  - exclude_from_search 参数, 301
  - has_archive 参数, 302
  - labels 参数, 301
  - publicly_queryable 参数, 301
  - query_var 参数, 302
- register_activation_hook() 函数, 303
  - rewrite 参数, 303
  - show_in_nav_menus 参数, 303
  - supports 参数, 301
  - taxonomies 参数, 303
- register_setting() 函数, 171
  - 净化参数, 171
- 319–320
- regular_widget() 函数, 64
- 正则表达式任意匹配, 与 263
- 远程源, 269–270
- remove_action() 函数, 33–34, 34
- remove_all_actions() 函数, 281
- remove_all_filters() 函数, 44
- remove_all_filters() 函数, 34
- remove_filter() 函数, 43
- remove_shortcode() 函数, 281
- remove_user_from_blog() 函数, 455–456
- 表单渲染, Settings API, 173–174
- 仓库
  - TortoiseSVN, 485
  - 使用进行版本控制, 485
  - WordPress.org, 483–484
  - SVN 设置, 485–486
- 资源
  - 社区新闻网站
    - WordPress 星球, 506
    - Twitter, 506
    - WeblogTools Collection .com, 506
  - WordPress 星球, 505
  - WPEngine.com, 506
  - 所见即所得编辑器, 日期, 505
  - 本地活动, 506
  - 邮件列表, 504
  - 支持论坛, 503–504
  - WordPress 聊天, 504–505
  - WordPress 想法, 505
- reset() 函数, 444
- reset_maintance() 函数, 431, 444
- 插件限制, 481
- 结果存储, API, 288–289
- 检索选项, 165–166
- 重写规则, 404–404
- 返回值, wp_remote_get() 函数, 244–247
- _return_empty_array() 函数, 14–17
- _return_false() 函数, 435
- 返回文章, 7
- 修订, 300
- 修订版本, 300
- super_admin() 函数, 457
- Rewrite API, 2, 403
  - 插件, 408
  - $rewrite 对象, 407
  - 重写规则
    - 刷新, 415–416
  - 重写 URL, 403
  - _add_rewrite_rule() 函数, 409
  - Apache 规则, 404–405
  - 刷新规则, 409–410
  - 插件, 410–411
  - 商店列表, 408–414
  - WordPress, 405
- 角色, 内置用户角色, 5

## S

- 沙箱, 195
- 净化
  - 数组, 144
  - 数组, 143
  - Cookie 定义的集合, 144–145
  - 数据库查询, 147–148
  - 电子邮件字符串, 136–137
  - HTML 片段, 137–138
  - HTML 输入, 139–140
  - 整数, 131–132
  - 内部标识符, 133
  - JavaScript, 142
  - 必要性, 127–128
  - ORDER BY 子句, 148
  - sanitize_email(), 134–136
  - URL, 140–141
    - 数据库, 141
    - 重定向, 141–142





- 清理（续）
  - 与验证的对比，130–131
- 变量
  - 环境，142–143
  - 服务器，142–143
- sanitize_email() 函数，136–137
- sanitize_key() 函数，133
- sanitize_option() 函数，148
- 清理用户输入的数据，66
- 清理实践，前缀，12–13
- save_post 动作钩子，82, 85
- save_post 选项，164
- 脚本
  - 管理页面，331–352
  - Ajax，随机数，127
  - 动态，353–358
  - 入队，348–349
  - 头部，348
  - 内联，349–350
  - JavaScript
    - 配置，345–346
    - 入队，347–348
    - 注册，347–348
    - wp_dequeue_scripts(), 346
    - wp_dequeue_script(), 346
    - wp_enqueue_script(), 346
  - KSES，341–348
  - 位置，330–351
  - 页面内容，349
  - 公共页面，333–354
  - 搜索引擎，URL，404
  - 搜索，117–118
  - 安全，117–118
  - Ajax
    - 随机数，370
    - 权限，370
  - 权限，意图和，120–121
  - 良好习惯，160–161
  - 随机数，121
  - 跨站，122
  - 表单，123
  - 验证，123–124
  - 权限，用户，118–120
  - 清理 Ajax 处理器，369–371
  - 隔离插件选项，168
- SELECT
  - 列结果，155–156
  - 行，153–154
  - 变量，153
- selected() 函数，70
- 自托管 API，269

- 序列号验证，134
- 服务器端 Ajax 处理器，369–371
- 服务器，功能，清理，142–143
- 服务器，代理，HTTP API，248–249
- 设置 API，2
  - 优势，169
  - 定义区段，171–172
  - 默认设置，171–172
  - 字段，179–180
  - 表单渲染，173–174
  - 插件管理页面，170
  - 添加字段，177–180
  - 插件注册页面，174–176
  - 用户界面，180
  - 注册新设置，179–180
  - 错误输入验证，172–173
  - 验证错误，反馈，176–177
  - settings_fields() 函数，173–174
- set_transient() 函数，181
- 设置信息，191
- SFTP（安全文件传输协议），508
- 插件共享，7
- 短代码
  - add_shortcode(), 434
  - add_shortcode() 函数，188
  - 网络内容，434–440
- 短代码 API，2, 271–272
- shortcode_atts() 函数，282, 292
- [amazon asin="12345*"]
- booktitle="(amazon]", 275–276
- [book title="xxx"], 273
- [book title="xxx"], 274–275
- do_shortcode() 函数，282–283
- do_shortcode(), 280
- 电子邮件地址混淆，296–297
- [gallery]，272
- 内存使用情况内容显示，295–296
- 嵌套，286
- 递归，283
- 由 WordPress 注册，272
- 注册，273–277
- remove_all_shortcodes() 函数，281
- remove_shortcode() 函数，281

- shortcode_atts() 函数，282
- 简单地，277–280
- strip_shortcodes() 函数，281
- 时限内容显示，296
- 短代码，PHP 26
- Simple Tumblr Backup 插件，260–261
- 单引号，24
- 站点，查看，426
- site_url() 函数，17
- 别名，426
- 软件，免费，482
- 空间使用，25–26
- 分拆许可，480
- sprintf() PHP 函数，129
  - 占位符，129
- SQL 注入，防护，157–159
- SQL
  - 编码标准和，26
  - dbDelta() 函数，194
  - 测试运行，196
  - 格式化，$wpdb 对象，149
- SSH（安全外壳协议），508
- 存储
  - API 结果，288–289
  - 翻译文件，115
  - 小工具选项，65
- 字符串
  - 输出，99–108
  - 标识符，内部，133
  - 模式，清理，134–136
  - 占位符，108
  - 转义，99–108
  - 文本，验证，132
- strip_shortcodes() 函数，281
- strip_tags() PHP 函数，66, 71
- strtotime() PHP 函数，135
- 样式表，348
- 子菜单，61–62
- 将插件提交至 WordPress.org，482–484
  - 品牌，490–491
  - 提交，484–485
  - 插件目录，496–496
  - readme.txt 文件，486–488
  - 支持插件，493–494
  - Subversion 仓库，WordPress.org，485–486
- Super Cache 插件，457–458
- 支持论坛，303–304
- switch_to_blog() 函数，431–433, 444
- 语法，jQuery，334–335

### T

- 表，94–95
  - 检查是否存在，193
  - 自定义，191–193
    - 访问，196
    - 结构更新，193–194
  - 数据存储，191
  - 标准，191
- $tag_action_hook，30
- 标签
  - HTML，去除，138
  - 插件
    - Google，4
    - Twitter，4
    - 小工具，4
  - 未使用标签插件，124–127
- 分类法，299
  - album_genix，321–323
  - album_genix，321–323
  - 分类，318
  - 条件标签，327–329
  - 自定义分类法，319–323
  - 链接分类，318
  - 导航菜单，318
  - 插件，文章类型，329–332
  - 文章标签，318
  - 文章类型，308–309
    - 分配给，323–324
    - 文章和，325–327
    - 检索，324
  - taxonomy_exists() 函数，327
- 电话号码验证，134
- template_include 过滤钩子，149–150
- template_redirect 动作钩子，38
- 临时选项，2
- 推荐语，300
- 测试，插件功能，10
- 文本
  - 混合，验证，132–133
  - 验证，132
- TextMate，509–131
- 循环
  - the_content() 函数，312
  - the_content 过滤钩子，47–48
  - the_excerpt() 函数，312
- 主题，插件，6
- the_time() 函数，312
- the_title() 函数，325
- the_title() 函数，311
- the_title 过滤钩子，48–49
- 时限内容显示，296
- 标记自动嵌入参数，168
- 工具
  - 翻译，113–114
  - 网站，502

- 顶级菜单，60–61
- TortoiseSVN，485
- 事务，22, 238–239
- 临时选项 API，2, 180
  - 过期选项
    - 删除，181
    - 检索，181
    - 保存，181
  - 插件缓存，181
- 翻译
  - 文件，99
  - MO，113
  - POT，113
  - POT，114–115
  - 存储，115
  - 工具，113–114
  - 函数，99–100
    - _e(), 100
    - __(), 100
    - esc_attr__() 函数，100–101
    - esc_attr_e(), 101
    - esc_html__(), 103–104
    - esc_html_e(), 101–102
    - esc_html__(), 102
    - esc_html_e(), 104
    - _n(), 103–103
    - _n(), 104–105
    - _n_noop(), 106–107
    - _nx(), 105–106
    - _nx_noop(), 107–108
  - 插件，99
- 真正的 cron，386
- Twitter，506
  - API，255
  - 头像格式，255
  - 标签，4
- Twitter Info 插件，257–258

### U

- 未定义变量，470
- 卸载
  - 卸载钩子，21–22
- 卸载
  - 停用和，20
  - 必要性，20–21
  - uninstall.php 文件，21
  - uninstall.php 文件，214
- update_blog_option() 函数，452
- update_option() 函数，452
- update_post_meta() 函数，164–165
- update_user_meta() 函数，82, 86
- update_post_meta() 函数，316–317

- 更新，463–464
  - 开发，505
  - 文章，6
  - 文章元数据，316–317
  - update_post_meta() 函数，183
- URI
  - 作者，14
  - 插件，14
- URL 路径，17–18
- URL
  - 端点，417–421
  - 重写，403
  - Apache Web 服务器，404–405
  - 刷新规则，409–410
  - 插件，410–414
  - 设置，408–414
  - WordPress，405
  - 清理，140–141
  - 数据库，141
  - 重定向，141–142
  - 搜索，404–409
  - 用户友好，404
- 用户联系方式，禁用，46–47
- 用户输入
  - 清理，66
- 用户 ID，186
- 用户输入，设置 API，172–173
- 用户权限，118–120
- 用户角色，内置，5
- 用户
  - 多站点，453–457
  - 每用户设置
    - 元数据
      - 删除，184, 185–186
      - 获取，185
      - 更新，184–185
    - 插件创建，183
    - 插件元数据，183
  - 个人资料
    - 用法，输入字段，186–187
    - URL，404

### V

- 验证
  - 日期，134
  - 电子邮件字符串，136–137
  - 错误，频率，176–177
  - 整数，131–132
  - 混合文本字符串，132–133
  - 需要，127–128
  - 密码文本字符串，132
  - 版本号，130–131
  - 序列号，134
  - 电话号码，134
- 变量钩子，56
- 变量
  - 类，$wpdb 对象，159-160
  - 创建，158-159
  - $table，143
  - 全局，$blog_id，429
  - 命名，23-24
  - 占位符，108
  - 查询，注册，409
  - $wpdb 对象，435
  - SELECT，153-154
  - 服务器，清理，142-143
  - 未定义，470
- 验证，随机数，123-124
- 版本，优先级，18
- 版本仓库，485
- 视频，300

### W

- 网站，工具，502
- WeblogToolsCollection.com，506
- 小工具
  - 创建，63-68
  - 仪表盘，2
  - 创建，74-75
  - 带选项创建，75-79
  - 网络内容，440
  - 选项，存储，65
  - 注册，69
  - 标签 API
- 小工具 API，2
- widgets_init 动作钩子，64, 440
- window_onload，337
- WordCamp，506
- WordPress
  - 兼容性和版本
    - 兼容性，18
  - WordPress 聊天，504-505
  - WordPress 聚会，506
  - WordPress 对象缓存，474
  - WordPress 插件，305
  - WordPress 用户界面，90
- WordPress.org
  - 创建帐户，484
  - 插件，505
  - 仓库，483-484
  - SVN 设置，485-486
  - 提交，484-485
  - 品牌，490-491
  - 推广，489-496
  - readme.txt 文件，486-488
  - 将插件提交至，482-484
- wp_parse_widget_id() 函数，406
- wp_content_folder，427
- wp-content 目录
  - 目录，8
- wp-content/plugins 目录，8
  - cron.php，386
  - wp_load.php，406
- wp_add_dashboard_widget() 函数，74-76
- wp_ajax_response 类，370-371
- wpautop() 函数，43
- wp_cache_add() 函数，475
- wp_cache_delete() 函数，475
- wp_cache_get() 函数，475
- wp_cache_replace() 函数，475
- wp_cache_set() 函数，475
- wp_dashboard_setup 动作钩子，74
- wpdb 类，149
  - $wpdb->insert() 方法，152
- $wpdb 对象，149
  - 类变量，159-160
  - 创建，159
  - 方法
    - get_row(), 153-154
    - get_var(), 153
    - SELECT 计数结果，155
    - SELECT 通用结果，155-156
    - SELECT 行，153-154
    - SELECT 变量，153
    - 摘要，159
    - 查询跟踪，159
  - $wpdb 对象，方法合集，151-152
  - wp_debug() 方法，151-152
- wp_debug_log，472
- wp_default_scripts() 函数，346
- wp_dequeue_script() 函数，346
- WPEngineer.com，506
- wp_enqueue_script() 函数，87, 110-111, 341-342
  - 核心脚本，342-343
  - 自定义脚本，343
  - 依赖项，343-344
  - 入队脚本，344
  - 页脚中的脚本，344-345
- wp_enqueue_style() 函数，87
- wp_get_schedules() 函数，383
- wp_head 动作钩子，30, 39
- wp_localize_script() 函数，110
- wpmu_create_blog() 函数，446-452
- wpmu_new_blog() 函数，376, 381
- wp_object_query 对象，406, 407-408
- wp_redirect() 函数，142
- wp_register_script() 函数，348-349
- wp_register_style() 函数，242
- wp_remote_get() 函数，242
- wp_remote_post() 函数，242
- wp_remote_request() 函数，247
- wp_remote_retrieve_body() 函数，247
- wp_remote_retrieve_header() 函数，247
- wp_remote_retrieve_headers() 函数，247
- wp_remote_retrieve_response_code() 函数，247
- wp_remote_retrieve_response_message() 函数，247
- wp_schedule_event() 函数，406, 407
- wp_schedule_single_event() 函数，376
- wp_schedule_event() 函数，376
- wp_update_option() 函数，381
- wp_widget 类，63-64
- wrap 类，93
- 包装器，noconflict()，337

### X-Y-Z

- x()
- x(), 102
- XSS（跨站脚本），2, 128
- ZIP 上传器，插件安装，7-8

