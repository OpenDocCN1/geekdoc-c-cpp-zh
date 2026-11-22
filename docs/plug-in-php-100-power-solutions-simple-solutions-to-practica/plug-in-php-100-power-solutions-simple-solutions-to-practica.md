# PHP 插件：100 个强大解决方案：解决实际 PHP 问题的简单方案








## 插件可为您节省数百小时的编程时间！

这些实用指南包含大量可立即使用的现成插件，您可以用来创建动态 Web 内容。每个插件都提供了一个完整的工作解决方案，可让您立即实现结果，只需将完整代码放入您自己的程序中。这些实用资源中还包含有价值的自定义提示。

罗宾·尼克松是一名开发人员和自由技术撰稿人，在 PC Plus、PCW、Web User、.net、PC Advisor 和 PC Answers 等杂志上发表了 500 多篇文章。

![](img/faacab81da20861e0f8059a56e67dfa4_3_0.png)

![](img/faacab81da20861e0f8059a56e67dfa4_3_1.png)

![](img/faacab81da20861e0f8059a56e67dfa4_3_2.png)

在销售计算机图书的各处均有销售，提供印刷版和电子书格式。

## 致 Julie

## 关于作者

**罗宾·尼克松** 自 20 世纪 80 年代初以来一直使用计算机并撰写关于计算机的文章（他的第一台电脑是一台内存高达 4kB 的 Tandy TRS 80 Model 1）。从那时起，他为许多英国顶级计算机杂志撰写了 500 多篇文章。*插件 JavaScript* 是他的第六本书。

罗宾与妻子朱莉和五个孩子住在英格兰东南海岸，朱莉是一名受过训练的护士。他还抽出时间收养三名残疾儿童，并在家全职担任技术撰稿人。

### 另由罗宾·尼克松 著作

- The PC Companion, Sigma Press, 1993, ISBN 978-150585138
- The Amstrad Advanced User Guide, Sigma Press, 1993, ISBN 978-150585152
- Learning PHP, MySQL, and JavaScript, O’Reilly, 2009, ISBN 978-0596157135
- Ubuntu: Up and Running, O’Reilly, 2010, ISBN 978-0596804848
- Plug-in PHP, McGraw-Hill Professional, 2010, ISBN 978-0071666596

## 关于技术编辑

**艾伦·索利斯** 拥有 30 多年经验，为从小型初创公司到大型企业的各种公司设计、编写和维护软件。他目前使用 PHP、JavaScript、Java 和各种关系数据库设计和维护网站和 Web 应用程序。

在业余时间，艾伦喜欢创意写作，是已发表短篇小说和诗歌的作者。艾伦与妻子谢丽尔住在加利福尼亚州圣何塞地区。


本页故意留空

## 致谢

我要感谢 Wendy Rinaldi 给我机会编写另一本实用插件合集。我也要感谢 loya、Alan、Melinda、Tania 以及所有帮助创作本书的人，没有他们，本书将不尽相同。McGraw-Hill 是一家非常专业且友好的合作公司，再次合作令人愉快。

本页故意留空

## 简介

JavaScript 是内置于所有现代浏览器（包括 Internet Explorer、Firefox、Safari、Opera 和 Chrome）中的免费语言。它是动态 HTML 以及用于 Facebook、Flickr、Gmail 等 Web 2.0 网站的 Ajax 环境背后的动力。*插件 JavaScript* 面向那些已学习基本 HTML（或许还掌握了一点 CSS 和 JavaScript）并有意深入探索的人。例如，你可能希望创建更动态的菜单系统、提供鼠标悬停效果，或支持 Ajax 功能。本书将向你展示如何使用非常简单的 JavaScript 完成所有这些事情及更多内容，并且从不假设你对任何解决方案有所了解。相反，每个示例都会附带解释，一步步带你完成，因此无需在其他地方查找；每个解决方案都完整且可立即应用。

尽可能地，本书故意忽略更高级的 JavaScript 技术（如面向对象编程，尽管它们有时可能更强大），以便你轻松理解所有插件。不使用这些高级技术并不意味着插件就不那么有用；相反，它们可能只需多写几行代码即可实现相同的结果，运行速度通常与更紧凑的代码一样快。

本书可按需随读随用，因为每章都是独立的——当你有特定问题需要解决时，可以查阅相关章节，它就是你所需的全部内容。

## 关于 JavaScript

JavaScript 编程语言已有 15 多年历史，且比以往任何时候都更受欢迎。它由 Brendan Eich 在 Netscape 编写，之前曾被称为 Mocha 和 LiveScript，JavaScript 于 1995 年首次集成到 Netscape Navigator 浏览器中，当时 Netscape 还添加了对 Sun Java 技术的支持。

JavaScript 与 Java 是截然不同的语言，但作为 Netscape 与 Sun Microsystems 之间营销协议的一部分，它获得了这个名字，以便借助围绕 Java 语言的普遍热度。为了证明这种命名的合理性，所有 Java 关键字在 JavaScript 中都是保留字，其标准库遵循 Java 的命名约定，其 Math 和 Date 对象基于 Java 1 类。此外，商标名“JavaScript”现在属于 Oracle Corporation——但相似之处仅此而已。





微软的版本名为 JScript，于一年后作为 Internet Explorer 3 的组件发布，正如你所料，它在几个重要方面有所不同，因此与 JavaScript 的兼容性不到 100%。不幸的是，截至今日情况依然如此，你将在本书的若干插件中看到这一点，这些插件的行为取决于它们运行在哪个浏览器上。

与用于创建网站的其他语言（如 Perl、PHP 和 Ruby）不同，JavaScript 运行在 Web 浏览器内，而不是 Web 服务器上。这使其成为创建动态网页的理想工具，因为它可以实时修改 HTML 元素。它也是 Web 2.0 Ajax 功能背后的技术，在该技术中，数据在 Web 服务器和 Web 浏览器之间在后台传输，用户无需察觉。

如你在第 2 章中将学到的，JavaScript 的强大之处在于其能够访问 HTML 的文档对象模型（DOM），网页上的每个元素都可以单独寻址（读取或修改其值），并且元素还可以即时创建和删除，以及相互叠加和移动。你甚至可以将 Web 浏览器窗口视为空白画布，使用 JavaScript 和 DOM 从头构建整个应用程序和街机游戏（尽管这需要相当高级的编程技能）。

由于 Oracle 拥有其名称的商标，自该语言提交给 ECMA（欧洲计算机制造商协会，一个非营利标准组织）以来，JavaScript 正式被称为 ECMAScript。

## JavaScript 框架

尽管最近朝着标准化迈出了一些步伐，但不同的浏览器开发商仍以略有不同的方式实现 JavaScript，从而催生了如今大量可用的 JavaScript 框架，例如 JQuery、YUI、MooTools 等等。这些技术为你处理所有不一致之处，提供了一组可供调用的函数，无需担心浏览器差异。

本书中的插件提供了这些框架的大部分功能，但本身并不构成一个框架。过程式编程技术使它们易于使用，也易于理解其工作原理。而且，尽管插件之间通常相互关联并借用彼此的功能，但可以将单个插件及其依赖项复制到网页中。另一方面，使用主要框架时，提取所需的函数相当困难。

尽管包含所有插件的压缩文件仅约 25Kb，但使用的额外带宽微乎其微，因此你可能永远不想也不需要只提取几个函数；你只需在任何网页中放置一个指向该文件的链接，即可访问所有插件。

## 本书提供的内容

本书提供了 100 个可直接使用的插件，你可以调用，通常只需一个简单的单次调用。当然，由于所有项目都不同，我仅提供所需的最基本框架，并将布局和样式保持在最低限度。这样你就可以自由地将函数插入到自己的程序中，然后根据确切要求进行定制。

所提供的插件类型为非常广泛的问题提供了快速简单的解决方案，让你在每次需要新功能时无需重复造轮子——因为你需要的模块（或非常相似的模块）很可能可以在本书中以插件形式找到。即使找不到，由于每个插件都被分解为组件部分并详细解释，你可以从不同插件中挑选代码片段来构建自己的插件。

## 关于插件

本书的所有插件都可以直接运行，可以手动输入（如果你没有互联网访问权限），也可以从 pluginjavascript.com 下载，在那里它们作为完整集合存储在单个文件中。

访问网站时，你可以按章节浏览插件，并查看以颜色高亮显示的 JavaScript 代码以便清晰阅读。从那里，你可以直接将插件复制、粘贴或下载到你的计算机上。

## 包含和不包含的内容

尽管本书的首要目标是为 JavaScript 新手提供可供调用的全面函数和例程资源，但它还有一个次要目标，即帮助你进阶并构建自己的编程工具包。因此，所有插件都有详尽的文档和详细解释，并给出了改进和扩展它们的建议，以及如何根据自己的要求进行调整的方法。

虽然本书不是编程手册或教学指南，但我确实希望，通过阅读解释而不是仅仅将插件包含在你的项目中，你能掌握许多程序员花数年时间才能发现的技巧和窍门，并在潜移默化中更多地了解 JavaScript 编程语言。

## 插件许可证

你可以自由地在自己的项目中使用本书中的任何插件，并可根据需要对其进行修改，无需标注本书——当然，如果你给予署名，我们将不胜感激。

但是，未经出版商书面许可，你不得以任何方式（无论是印刷还是电子格式）出售、赠送或分发插件本身。

## 配套网站

配套网站（pluginjavascript.com）随本书提供，你可以在那里下载所有 100 个插件，以及可供你实验的示例代码。

配套网站最好与本书配合使用。阅读某一章节时，在网站上打开它，你可以在屏幕上查看每个插件，并带有语法高亮显示。这使得查看每个程序的结构变得非常容易。

然后，当你希望时，可以点击链接将代码直接复制粘贴到自己的程序中。或者，如果你更喜欢，可以将所有插件下载到计算机上，然后再将其转移到自己的网站。

本页故意留空

# 第 1 章

## 充分利用这些插件

由于 JavaScript 受到所有主要浏览器的支持，你可能会认为成为 JavaScript 程序员只需一个文本编辑器和一个 Web 浏览器就很容易。嗯，你可以只用这两样就凑合，但如果你想高效、快速且以最少的错误生成代码，实际上还有更多内容需要了解。

首先，尽管 JavaScript 几乎在所有 Web 浏览器上都可用，但在实现某些功能的方式上，不同浏览器之间仍有细微差别。这意味着你需要能够在所有主要浏览器上测试代码，以确保其在所有情况下都能正确运行。因此，你确实需要能够使用一台 Windows 计算机，因为最近版本的 Internet Explorer（IE）仅适用于该操作系统。

## 下载和安装 Web 浏览器

表 1-1 列出了五大 Web 浏览器及其互联网下载位置。虽然它们都可以在 Windows PC 上安装，但其中一些不适用于 Mac OS X 或 Linux。这些 URL 的网页很智能，会根据你的操作系统（如果可用）提供正确的下载版本。

在继续阅读本书之前，我建议你确保在计算机上尽可能多地安装这些浏览器。

如果你运行的是从 XP 开始的任何版本的 Windows，那么你将能够安装所有这些浏览器，但在其他操作系统上则不那么容易。例如，由于 Mac 上的 IE 开发多年前在 IE 5 版本时就停止了，因此你可以在 Mac OS X 上安装所有浏览器，除了 Microsoft Internet Explorer。而且，虽然可以在 Mac 上安装 Wine Windows 应用程序接口并使用它运行 Internet Explorer，但我发现这是一个繁琐的过程，结果不一致，因此不推荐该方法。我也不建议你依赖那些在不同浏览器中对网页进行截图的网站，因为它们无法告诉你鼠标、键盘和其他功能是否正常工作，甚至是否能工作。

相反，你的最佳选择是要么在 Mac OS X 旁边进行 Windows 的双系统安装，要么确保你能够使用一台 Windows PC。毕竟，除非你只打算为 Mac 电脑开发，否则使用 Windows 操作系统的人将占你用户的绝大多数。

至于 Linux，它不仅无法使用 Internet Explorer，也没有 Safari 版本，尽管所有其他浏览器都有 Linux 版本。而且，与 OS X 类似，虽然存在各种包含 Wine 以运行 Internet Explorer 的解决方案，但它们似乎只适用于某些发行版而不适用于其他发行版，因此在 Linux 上寻找一种可靠的方法来运行 Windows 浏览器可能有点棘手。

表 1-1 Web 浏览器及其下载 URL

| Web 浏览器 | 下载 URL |
|---|---|
| Apple Safari | apple.com/safari |
| Google Chrome | google.com/chrome |
| Microsoft Internet Explorer | microsoft.com/ie |
| Mozilla Firefox | mozilla.com/firefox |
| Opera | opera.com/download |





归根结底，如果你在非Windows计算机上进行开发，我建议你能够使用一台Windows PC，或者在主操作系统旁边将Windows作为双启动（或虚拟机）安装，以便在将程序发布到广泛的Web之前能够充分测试它们。

## 选择程序编辑器

依赖简单的记事本程序进行编码的日子已经一去不复返了。近年来，用于编写程序代码的软件取得了长足进步，文本编辑器已被功能强大的程序编辑器所取代，这些编辑器使用不同颜色高亮显示你的语法，并能快速帮你定位匹配（和缺失）的括号和花括号等内容。

表1-2列出了一些免费程序编辑器，它们能很好地帮助你快速高效地编写JavaScript代码。

你选择哪个很大程度上取决于个人偏好——就我而言，我选择了Notepad++（参见图1-1）。

![](img/faacab81da20861e0f8059a56e67dfa4_32_0.png)

图1-1 Notepad++程序编辑器

| 程序 | URL | Windows | Mac | Linux |
|---|---|---|---|---|
| Bluefish | bluefish.openoffice.nl | | ✓ | ✓ |
| Cream | cream.sourceforge.net | ✓ | | ✓ |
| Editra | editra.org | ✓ | ✓ | ✓ |
| Free HTML Editor | coffeecup.com/free-editor | ✓ | | |
| jEdit | jedit.org | ✓ | ✓ | ✓ |
| Notepad++ | notepad-plus.sourceforge.net | ✓ | | |

表1-2 免费程序编辑器精选

在大多数程序编辑器中，将光标移动到程序的不同部分通常可以让你高亮显示代码段。例如，在Notepad++中将光标放在任何括号旁边会自动高亮显示匹配的那个。

## 管理Ajax

Ajax代表异步JavaScript和XML，但这个名称实际上是个误称，因为Ajax远不止是一种XML处理技术。事实上，它是所有现代Web 2.0网站的核心，这些网站在后台在Web浏览器和服务器之间交换信息，而用户毫无察觉。

要做到这一点，需要一种服务器端编程语言，而最流行的可能是PHP脚本语言。因此，虽然这不是一本关于Ajax和PHP的书，但不可避免地，一些插件会使用这些技术，如果你希望在开发计算机上测试它们，你需要安装Web服务器和PHP处理器。如果你不打算使用任何Ajax插件（这些插件都有明确标记），则不必这样做，但如果你打算使用，也不要担心：这真的很简单。

之所以简单，是因为PHP的开发者发布了一个名为Zend Server Community Edition (CE)的一体化应用程序，其中包含了PHP、Apache Web服务器和MySQL数据库。你可以从以下URL下载Zend。

```
http://zend.com/products/server-ce
```

有适用于所有三种主要操作系统（Windows、Mac OS X和Linux）的版本，安装过程相当简单，尽管你需要仔细阅读提示并做出明智的响应。图1-2显示了如何直接从Web浏览器中轻松控制Zend Server CE。

> **提示** 如果你对PHP编程感兴趣，我的书《Plug-in PHP》(McGraw-Hill/Professional, 2010)包含100个PHP插件，并有一整章专门介绍在不同平台上安装Zend Server CE和其他PHP解决方案。

不必担心你需要知道如何用PHP编程，因为你不需要，因为服务器端脚本可以输入或从此书的配套网站下载——所有

![](img/faacab81da20861e0f8059a56e67dfa4_34_0.png)

图1-2 Zend Server CE控制面板

你要做的就是将它们放在与你的HTML和JavaScript文件相同的Zend Server CE文档根目录文件夹中。

表1-3详细列出了Zend Server CE在不同操作系统上创建的文档根目录的默认位置。如果你将各种HTML、JavaScript和PHP文件保存在该文件夹（及其子文件夹）中，那么Apache Web服务器就可以提供所有这些文件。

遗憾的是，本书没有足够的篇幅详细介绍Zend Server CE，尽管有一点我应该提及：你可能会发现Zend Server CE文档根目录文件夹默认不允许你将文件复制到其中。如果发现是这种情况，你应该更改文件夹权限以授予访问权限。

## 表1-3 各平台上的Zend Server CE文档根目录

| 操作系统 | 文档根目录 |
| :--- | :--- |
| Windows | C:/Program Files/Zend/Apache2/htdocs |
| Mac OS X | /usr/local/zend/apache2/htdocs |
| Debian/Ubuntu Linux | /var/www |
| Fedora Linux | /var/www/html |
| Generic Linux | /usr/local/zend/apache2/htdocs |

还有一个非常好的Zend Server CE在线用户指南，你可以通过以下URL访问：http://files.zend.com/help/Zend-Server-Community-Edition/welcome.htm

## 较旧版本的Microsoft Internet Explorer

Internet Explorer的最新版本（撰写时为IE8）在与其他主要浏览器的兼容性方面取得了巨大进步，但仍有大量用户在运行IE7甚至IE6。图1-3显示了根据statcounter.com截至2009年底的浏览器使用情况细分。

如你所见，IE6和IE7加起来拥有超过35%的用户。出于这个原因，以及因为每个版本的Internet Explorer工作方式不同，你需要在旧版本中测试你的网页，同时也要在Web浏览器的最新版本中进行测试。

![](img/faacab81da20861e0f8059a56e67dfa4_35_0.png)

图1-3 截至2009年12月的浏览器市场份额

主要浏览器。我知道，这很麻烦，但不得不这么做。幸运的是，有个诀窍可以让这比原本可能的情况更容易。

## 模拟Internet Explorer 6和7

为了帮助那些专门为旧版本设计网站的开发者，Internet Explorer的开发者创建了一个meta标签，你可以将其添加到网页的head中，让IE认为自己是一个更早的版本。以下是你将使用的两个主要meta标签：

```
<meta http-equiv="X-UA-Compatible" content="IE=7" />
<meta http-equiv="X-UA-Compatible" content="IE=5" />
```

以下是如何包含IE7标签的示例：

```
<html>
<head>
<meta http-equiv="X-UA-Compatible" content="IE=7" />
<title>My Website</title>
</head>
<body>
... Website Contents ...
```

没有IE=6选项（推测是因为IE5和IE6的渲染引擎非常相似），因此使用IE=5选项会使Internet Explorer进入所谓的“quirks”模式，在该模式下它表现得像IE5和IE6。

顺便说一句，如果你希望强制Internet Explorer进入完全标准模式（以便与其他浏览器尽可能兼容），可以使用IE=8选项。如果没有meta标签，Internet Explorer将使用其专有和可选设置，即所谓的“edge”模式，你也可以通过IE=edge选项选择它。当然，测试完成后，除非你有特殊原因想要使用其中一个，否则应该删除或注释掉这些meta标签。

除了使用meta标签外，你还应始终确保在每个文档的开头都有合适的HTML doctype声明。最常见的doctype是以下这个，它已经过充分测试，并适用于本书的所有插件。

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
"http://www.w3.org/TR/html4/loose.dtd">
```

> **注意：** 如果你使用与列出的不同的doctype，某些插件的行为可能会有所不同，你可能需要对其进行轻微修改。我经常同时使用前述的“loose”doctype和IE7 meta标签，以便与其他主要浏览器获得最兼容的结果。请记住，如果IE表现得很奇怪而所有其他浏览器似乎都能与你的代码良好配合，那么解决方案可能是更改doctype或IE5/IE7 meta标签。如果你对浏览器兼容性及其各种细微差别感兴趣，我建议访问Quirks Mode网站quirksmode.org。





## The Companion Website

To save you the effort of typing all the plug-ins in this book, you can download them from this book’s companion website at pluginjavascript.com (see Figure 1-4).

Click the “Download Plug-ins” link to download the file plugin-js.zip, which is an archive file (easily extractable on all operating systems) containing all the plug-ins. Once extracted, in the root of the plug-in-js archive you’ll find the files PJ.js and PJl.js, which contain the plug-ins in a ready-to-use form. Also in the root is a file called ReadMe.txt, which contains the latest details about the plug-ins, including any improvements or updates that have been made since this book was published.

There are also eleven subfolders labeled from 3 to 13, corresponding to chapters in this book. Within each folder you’ll find various example HTML and JavaScript files showing the use of each function that you can load into a browser to try out for yourself. Some plug-ins also make use of Ajax techniques and may include other associated files (such as those with .php extensions), in which case they will be documented in the associated chapter.

![](img/faacab81da20861e0f8059a56e67dfa4_37_0.png)

Figure 1-4 The companion website at pluginjavascript.com

## Including All the Plug-ins

The easiest (and recommended) way for you to use these plug-ins is to load them all into a web page as a complete set, which you can do with the following command, assuming you saved the file PJ.js into the current folder:

```
<script type="text/javascript" src="PJ.js"></script>
```

In fact, by default all modern browsers assume that scripts will be JavaScript, so you can use the following short form, which omits the type= parameter:

```
<script src="PJ.js"></script>
```

Or, if you have PJ.js located elsewhere, such as in the root folder, you change the command slightly to include the path, like this:

```
<script src="/PJ.js"></script>
```

Alternatively, if you use a specific folder for your JavaScript files, such as scripts, you use this command:

```
<script src="scripts/PJ.js"></script>
```

And the compressed version of the file, PJsmall.js, can be included instead, like this:

```
<script src="scripts/PJsmall.js"></script>
```

Immediately following the line that includes the file, you need to add a second line as follows, which will initialize the plug-in, ready for use:

```
<script> Initialize(); </script>
```

The benefits of doing this are that you only need to add a couple of lines to your web pages to have access to all the plug-ins, and there is only one file to change when you modify any plug-ins. Also, at only around 60KB for the raw JavaScript file, it doesn't take very long to load or consume much bandwidth.

What's more, as already mentioned, you can choose to use the compressed version of the file, called PJsmall.js, which is under half the size and can be found in the zip file along with PJ.js. The only difference between the two files is that the larger one has all the functions shown in plain text where they are easy to see and edit if you wish, and the small version is tightly compressed and not easy to understand if you view it. Regardless of this difference, they both work identically to each other.

## Including Single Plug-ins

All of the plug-ins included in this book are tightly integrated with each other, and as you progress through the book you'll see how the later plug-ins rely more and more on earlier ones, until you reach a point where plug-ins that would normally require dozens of lines of code only take up a handful of lines because they can draw on the wealth of features provided by other plug-ins.

Therefore, because you have the option of using the compressed JavaScript file, which takes up less space than even most small images, I don't recommend trying to copy and paste individual plug-ins into your web pages unless reduced size and bandwidth usage are essential, because you will have to follow the subfunctions and sub-subfunctions, until you have located all the dependencies required for a particular plug-in to work.

## Where to Include the JavaScript

The best place to insert the plug-ins is in the head section of your web pages so the whole page will have access to them. The following example (which assumes that `PJsmall.js` is in the document root) illustrates the recommended way to insert the file (shown in bold text):

```
<html>
<head>
<script src="PJsmall.js"></script>
<script>PJ_Initialize()</script>
<title>My Website</title>
</head>
<body>
... Website Contents ...
```

Placing the code in the head section means the file of plug-ins will load in first and, therefore, your own JavaScript code can be placed anywhere you like within the rest of the web page (including in the head) and when it calls one of the plug-in functions it's guaranteed to be available.

## Cherry Picking Code Sections

Although the primary objective of this book is to provide you with a comprehensive toolkit of plug-in JavaScript functions to save you having to reinvent the wheel, I also hope that the full documentation of the plug-ins will make them easy for you to adapt to your own purposes. In fact, I encourage you to take what you can from this book and extend and improve it.

If that means you want to cherry pick a routine from here and a code snippet from there and build your own new plug-ins, then this book will have succeeded in its secondary goal of helping you to take your JavaScript programming skills to the next level.

## Bug Fixing and Reporting

The raw JavaScript plug-ins comprise over 2500 lines of code, which has been tested over and again in as many different conditions as possible. But you should realize that this book represents a major amount of programming and it is inevitable that some unforeseen bugs will show up.

Hopefully there aren't too many of them, and those that there are will be of minimal consequence. Even so, this means that to ensure you have the latest versions, you should grab the plug-ins from the companion website at pluginjavascript.com. Speaking of which, if you come up with any fixes or improvements please send them to me via the website and I'll use them to update the source files and improve their capabilities for all readers—you will be credited in the source code. Please include a note to say that I have your permission to post your code online and in future editions of this book or, sadly, I will not be able to use it.

## Waiting Until the Web Page Has Loaded

Quite often, and particularly on longer web pages, you will not want your JavaScript to run until all elements in a page have loaded. One reason is that the graphics you'll be using may not be ready, or the contents of objects such as divs and spans may not yet be available for manipulation.

Also, some browsers will return incorrect values when a page hasn't yet loaded. For example, if you request the width of the browser too early you may be given a value that doesn't include the vertical scroll bar, and therefore if you try to place anything in that part of the screen (thinking that it is available to you) it will be hidden by a scroll bar.

Some browsers don't even return a semi-useful value. For instance, when asked for the location of an object prior to a page loading, Internet Explorer will always return the coordinates 0,0.

Therefore, you will usually need to place all your JavaScript within the body of the following function:

```
<script>
window.onload = function()
{
    // Your code and all its functions goes here...
}
</script>
```

This makes it so that your code will not get executed until the very last item has been loaded into the web page and has been fully rendered. If you get into the habit of enclosing all your code within this function, you'll ensure that all objects accessed by it are available and avoid error messages and initially unsteady web pages.

By the way, although you could make the call to `Initialize()` here rather than in the `<head>` of a web page, I don't recommend it. `Initialize()` doesn't rely on any elements of the web page since it interacts only with the browser to create global variables and attach functions to some keyboard and mouse events, so you don't need to move it here. Also, placing the call to `Initialize()` right next to the command that loads in the plug-in is sensible practice, as you can't have one without the other.

**TIP** On very busy pages, a long initial delay can be quite annoying because various elements you will be using are simply loaded in and displayed where they lie within the HTML—only later reaching their final destinations and dimensions. The first solution to this is to ensure that you use a CSS (Cascading Style Sheet) (more on that in Chapter 2) that is loaded in right at the start. This will help your page layout to form itself correctly on the fly. Another trick you can use is to assign zero values to the width and height of objects that you don't want the user to see until later, using standard HTML `width=` and `height=` keywords (accepted by tables, images, and other objects). Then, once your code is called after the page has fully loaded, you can give these objects their correct dimensions. Or you can use an element's `style` argument to make it invisible, like this: `style="display:none"`, and then change the property to `visible` when you are ready to display it.





## 摘要

到现在为止，你应该已经配置好一台合适的开发工作站电脑，并且知道如何将插件包含在你的网页中。不过，在详细解释插件之前，重要的是要确保你理解 JavaScript 用于操作网页中元素的 DOM（文档对象模型）。接下来我们将看看这一点，以及 CSS（层叠样式表）的使用。

# 第 2 章
## JavaScript、CSS 和 DOM

JavaScript 伟大之处在于，它本可以被纯粹设计为一种独立的脚本语言，并且仍然非常有用。但开发者们做了一件有助于塑造 Web 未来的事情，那就是将其与 HTML 文档对象模型（DOM）相关联，DOM 是一种以结构化方式定义 HTML 文档的方法，随后可以被 JavaScript 和 Microsoft 的 VBScript 等语言访问（虽然本书不涉及后者）。

每当你在网页上看到某些动态效果时，例如将鼠标悬停在链接上时图片弹出，点击图片时图形图像缩放，或者菜单根据你的选择而改变，这通常是使用 JavaScript 实现的，JavaScript 提供了除 Flash 或 Java 应用程序之外其他地方无法提供的功能——后者的范围仅限于其嵌入的区域。

说到语言，你可能会原谅自己认为 JavaScript 与 Java 编程语言有关联，但实际上它与 Java 几乎没有关系。JavaScript 纯粹是作为一种营销手段而被命名，以搭乘 Java 语言的流行顺风车。因此，有些人将 JavaScript 称为 ECMAScript，但由于这个名称不易朗朗上口，我怀疑它会取代 JavaScript 成为该语言最流行的名称。

总而言之，一旦你拥有了 DOM 和一种访问它的语言，你就可以对网页做几乎任何事情，例如轻松添加新段落；更改焦点并选择文本；替换图片；播放音效、音乐和视频；以及更多。

当你将层叠样式表（CSS）添加到混合物中时，你可以对页面应用样式更改，完全改变其外观，而无需更改 HTML。实际上，CSS 与 JavaScript 有一些共同之处，即某些样式设置可以对页面元素应用动态效果，例如当鼠标经过时更改其颜色和其他属性（你将在某些插件中看到其实现）。

因此，本书中的插件同时使用 CSS 和 JavaScript，以最简单、最便捷的方式实现所需功能。但是，为了理解许多插件的工作原理，首先掌握 DOM 和 CSS 的基础知识非常重要。

**提示** 你可能已经精通 JavaScript 编程以及使用 CSS 和 DOM。如果是这样，你可能希望快速浏览本章，以便快速复习相关主题。但如果你对 JavaScript 还比较陌生，我建议你熟悉本章的内容，因为本书中的插件是基于讨论的原则构建的。

### 文档对象模型（DOM）

文档对象模型（DOM）将 HTML 文档的不同部分分离为离散对象的层次结构，每个对象都有自己的属性和方法。方法是可以对对象执行某些操作的函数，而属性是对象的特性，例如文本对象所持有的值，或图像的宽度和高度，等等。

最外层的对象是 window 对象，即当前的浏览器窗口、标签页或弹出窗口。其下是 document 对象，可以有多个（例如页面中加载到不同框架中的多个文档）。在文档内部还有其他对象，例如页面的 head 和 body。

在 head 内部可以有其他对象，例如 title 和 meta 对象，而 body 对象可以包含许多其他对象，包括标题、锚点、表单等 HTML 标签。

图 2-1 显示了一个示例文档的 DOM，head 部分包含标题“Hello”和一个 meta 标签，body 部分包含三个 HTML 元素（一个链接、一个表单和一个图像）。

当然，即使是最简单的网页也比图中概述的结构更复杂，但它足以展示 DOM 的工作原理；从 DOM 的最外层开始是 window，其内部有一个单一文档（尽管允许更多），而在文档内部是各种元素或对象，它们相互连接。

图中唯一是属性的项目是字符串“Hello”，它是 title 对象的属性。所有其他项目都是对象或对象参数名称。如果图表继续向下延伸，meta name 的属性可能会发现是“robots”，而 a href 的 URL 属性可能是“google.com”，等等。

将其表示为 HTML 代码，head 部分的结构如下：

```
<head>
<meta name="robots" content="index, follow" />
<title>Hello</title>
</head>
```

在这种情况下，这个 meta 标签允许搜索引擎和其他网络爬虫（或机器人）索引页面并跟踪其中找到的任何链接。

HTML 的 body 部分如下：

```
<body>
<a href="http://google.com">Visit Google</a>
<form id="login" method="post" action="program.php">
<input id="name" type="text" name="username" value="fred" />
<input type="submit" />
</form>
<img src="/photos/vacations/cancun/photo1.jpg" />
</body>
```

![](img/faacab81da20861e0f8059a56e67dfa4_44_0.png)

请记住，这两个 HTML 部分属于同一文档，你将它们都放在一个 <html> 标签内，如下所示：

```
<html>
<head>
<meta name="robots" content="index, follow" />
<title>Hello</title>
</head>
<body>
<a href="http://google.com">Visit Google</a>
<form id="login" method="post" action="program.php">
<input id="name" type="text" name="username" value="fred" />
<input type="submit" />
</form>
<img src="photos/vacations/cancun/photo11.jpg" />
</body>
</html>
```

当然，网页可能看起来与此截然不同，但应遵循相同的形式。尽管现代浏览器非常宽容，允许你省略许多内容，例如开始标签和结束标签，但我不建议你这样做，因为有一天你可能希望将页面转换为 XHTML，后者要严格得多。始终关闭每个标签并确保按正确顺序关闭是个好主意。例如，你不应该通过先发出 </html> 然后发出 </body> 来关闭文档，因为这会破坏标签的正确嵌套。

出于同样的原因，你还应该养成关闭任何没有结束版本的标签的习惯，例如 <img src="" />，它没有匹配的标签，因此需要在最终 > 之前立即加上 / 字符才能正确关闭。同样，<br> 变为 <br />，等等。

你还应该记住，标签内的参数必须使用单引号或双引号才能与 XHTML 兼容，尽管几乎所有浏览器都允许你省略它们。

> **注意** 在 Web 的早期，当大多数用户使用非常慢的拨号调制解调器时，网页中常常省略引号和各种标签等各种内容。如今，大多数用户都有相当不错的带宽速度，不再有任何理由这样做。

## 从 JavaScript 访问 DOM

你可能会好奇，我为什么给表单设置 ID 为 "login"，给第一个 input 标签设置 ID 为 "name"（值为 "fred"）。原因是展示 JavaScript 如何使用句点字符轻松处理所有这些 DOM 嵌套。例如，可以像这样读取一些标准属性，如文档标题：

```
title = document.title
```





图 2-2 弹出窗口显示输入值。

![](img/faacab81da20861e0f8059a56e67dfa4_46_0.png)

但是，为了访问大多数其他对象属性，您需要为对象分配一个 ID。例如，一旦将名称分配给输入字段，您就可以按以下方式查找其当前值（如果有），该方式会将值分配给变量 username：

```
username = document.forms.login.name.value
```

在 .name 后添加 .value（但在前面的示例中不在 .title 后添加）的原因是，.title 已经是一个属性，而 .name 是一个表单输入对象，它本身具有属性，包括其在 .value 中的值。

如果在关闭 </body> 标签之前添加以下四行代码，然后将前面的示例加载到浏览器中，那么使用值“fred”预填充输入语句的原因也就显而易见了：

```
<script>
document.write(document.title)
alert(document.forms.login.name.value)
</script>
```

浏览器随后将在缺少的图形图标后显示 document.title 的值，该图标之所以存在是因为图片 photo11.jpg 不存在，输入语句的当前值“fred”也会在弹出警报中显示（如图 2-2 所示）。

## 层叠样式表

使用 CSS，您可以将样式应用到网页上，使其完全按照您想要的方式显示。之所以可行，是因为 CSS 与 DOM 相连，因此您可以快速轻松地重新设置任何元素的样式。例如，如果您不喜欢 <h1>、<h2> 和其他标题标签的默认外观，可以分配新样式来覆盖所用字体系列和大小的默认设置，或者是否应设置粗体或斜体，以及更多属性。

向网页添加样式的主要方式类似于包含 JavaScript；您需要在网页的 <head> 和 </head> 标签之间插入所需语句。要更改 <h1> 标签的样式，您可以使用以下代码：

```
<style>
h1 { color:red; font-size:3em; font-family:Arial }
</style>
```

在 HTML 页面中，这可能如下所示（参见图 2-3）：

```
<html>
<head>
<style>
h1 { color:red; font-size:3em; font-family:Arial }
</style>
</head>

<title>Hello World</title>
<body>
<h1>Hello there</h1>
</body>
</html>
```

或者，您可以使用包含样式表的首选方法之一，这在您希望为整个网站（而非单个页面）设置样式时特别有用。

实现此目的的第一种方法是使用 CSS @import 指令，以替代一系列样式语句，如下所示：

```
<style>
@import url("/css/styles.css");
</style>
```

此语句告诉浏览器从 /css 文件夹获取名为 styles.css 的样式表。@import 命令非常灵活，因为您可以创建自行引入其他样式表的样式表，以此类推。只需确保任何外部样式表中都没有 <style> 或 </style> 标签，否则它们将无法工作。

![](img/faacab81da20861e0f8059a56e67dfa4_47_0.png)

图 2-3 设置 <h1> 标签的样式，较小窗口中显示原始样式

您也可以使用 HTML `<link>` 标签包含样式表，如下所示：

```
<link rel="stylesheet" type="text/css" href="/css/styles.css" />
```

这与 @import 指令的效果完全相同，区别在于 `<link>` 标签不是有效的样式指令，因此不能从一个样式表中用来引入另一个样式表——因此也不应将其放在一对 `<style>...</style>` 标签内。正如您可以在 CSS 中使用多个 @import 指令来包含多个外部样式表一样，您也可以在 HTML 中使用任意数量的 `<link>` 语句来包含样式表。

使用外部样式表，然后通过插入样式语句（无论是使用 `<style>...</style>` 标签还是直接在 HTML 中）为当前页面覆盖某些样式，这也毫无障碍，如下所示（这会导致标签内的文本为斜体蓝色）：

```
<div style="font-style:italic; color:blue;">Hello</div>
```

更好的解决方案是通过分配类值来更改 HTML，如下所示：

```
<div class="blue">Hello</div>
```

然后，您可以在页面标题或外部样式表中使用以下样式设置来引用该类：

```
.iblue { font-style:italic; color:blue; }
```

当然，如果在 div 内部使用另一种样式，则不会覆盖 div 的样式。在之前设置过样式的 `<h1>` 标签的情况下，分配给 `<h1>` 的红色字体将覆盖 iblue 类设置的蓝色，但 .iblue 的其他斜体文本属性将保持不变——结果与图 2-3 中相同的 Arial 字体 "Hello there" 文本一致，只是会变为斜体。

要正确解释 CSS 很容易填满一本大书，因此这里只是您需要了解的最基本知识，以便理解插件中的内容。如果您有兴趣深入了解 XHTML 和 CSS 相关主题，我推荐 Thomas A. Powell 所著的 HTML & XHTML: The Complete Reference（McGraw-Hill/Professional, 2003）。

## 在 JavaScript 中访问样式

使用 JavaScript，您还可以实时更改许多使用 CSS 定义的相同样式。之所以可行，是因为 CSS 属性也是 DOM 对象属性。例如，以下是使用 CSS 为特定 ID 设置属性的方法：

```
#under { text-decoration:underline; }
```

现在，ID 为 under 的元素内的任何文本都将加下划线。该元素也可以从 JavaScript 访问，因此让我们使用以下 JavaScript 语句将其更改为另一种装饰类型：

```
document.getElementById('under').style.textDecoration = 'line-through'
```

现在，under ID 内的所有文本项目都将从下划线更改为删除线。为了更清楚地说明这一点，以下示例将这两条语句组合成一个可用的 HTML 页面（参见图 2-4）：

```
<html>
<head>
<style>
#under { text-decoration:underline; }
</style>
</head>
<title>Hello World</title>
<body>
<div id="under"><h1>How are you?</h1></div>
<div id="under">A second line.</div>
<div id="under">And a third.</div>
<script>
document.getElementById('under').style.textDecoration =
'line-through';
</script>
</body>
</html>
```

从图中可以立即看到，“How are you”文本已更改为删除线，但请看下面的两行；它们仍然都有下划线。原因是同一个 ID 名称被多次使用，但 JavaScript 只对第一个实例起作用。

CSS 可能允许将 ID 用作类（类适用于一组元素，而不仅仅是一个），但 JavaScript 当然不允许；一旦它完成对第一个实例的修改，就会停止，因为它假设工作已完成。因此，脚本不会更改后面的两行。

这说明了 CSS 初学者可能遇到的一个问题：您应用的一些样式可能看起来有效，但这只是浏览器实现方式的副作用。在这种情况下，它提醒您始终使用 ID 来标识单个元素，使用类来标识多个元素。

顺便说一句，可以从 JavaScript 修改类属性，但这需要遍历文档中的元素以定位每个出现项，然后将其更改。

图 2-4 使用 JavaScript 将属性从下划线更改为删除线

![](img/faacab81da20861e0f8059a56e67dfa4_49_0.png)

如果您想了解更多有关 CSS 的信息，我推荐 Marty Matthews 和 John Cronan 所著的 _动态 Web 编程：初学者指南_（McGraw-Hill/Professional, 2009）。

## JavaScript 和分号

有些 JavaScript 程序员总是在每条语句末尾放置分号，但这样做并非必要，因为 JavaScript 解释器接受分号或新行作为语句的结束标记。

但是，如果您希望在一行中放置多条语句，则必须在它们之间使用分号。在这本书中，我尽量避免这样做，以保持代码尽可能易读。

另一方面，到处使用分号会使您的 JavaScript 代码更容易转换为 PHP 和 C 等需要分号的语言。但是，是否使用分号由您决定。

**提示** 某些直接与 JavaScript 配合工作以帮助查找错误、优化或减少代码的程序，除非您在每条语句后都放置了分号，否则将无法工作。如果您将使用其中任何程序，养成立即使用分号的习惯将节省大量时间。

## 摘要

如果这一切对您来说都是新的，那么您现在应该对 JavaScript、CSS 和 DOM 之间的关系有了非常基本的了解。这将帮助您理解后续章节中的插件文档。在其中，我提供了您在自己的页面上有效使用插件所需的所有信息，以及如何为您自己的目的修改和改进它们。





# 第 3 章

## 核心插件

在我之前的著作 *Plug-in PHP*（McGraw-Hill/Professional，2010）中，我可以利用语言自带的大量现成函数。然而，JavaScript 的情况并非如此，因此本章专注于提供一系列基本函数，以便尽可能快速、高效地开发 JavaScript 程序。

本章包含的插件比任何其他章节都多（共 18 个），还包含一组实用的全局变量，这些变量将使你的生活更加简单，并使其余插件更易于理解和修改。

由于这些核心插件和全局变量贯穿全书，我建议你在开始使用其余函数之前，花时间尽可能充分地消化本章内容。我提前为对前几个插件的大量文档表示歉意，但它们非常重要，你必须完全熟悉它们的用法。

## 插件 1 O()

`O()` 函数是本书提供的插件中最基本的一个，几乎所有其他插件都使用它。在最简单的形式下，它取代了冗长的 JavaScript 函数名 `getElementById()`，该函数接受提供的字符串参数，然后返回分配给该 ID 的 HTML DOM（文档对象模型）对象。字母 `o` 是单词 `Object` 的缩写，因为此函数的主要目的是检索对象或修改其属性。

### 关于插件

此插件接受一个必需参数和两个可选参数，如下所示：

- `id` 这可以是包含对象 ID 的字符串、一个对象，甚至是一个包含多个对象和/或对象 ID 的数组。如果没有提供任何可选参数，则该函数返回由 `id` 表示的对象或对象。如果*有*可选参数，则函数的用途将更改为将 `value` 中的值赋给 `id` 中对象（或对象）的 `property` 属性。

- `property` 这个可选字符串参数可以包含 `id` 中对象（或对象）需要修改的属性名称。

- `value` 如果设置了这个可选参数，它表示要赋给 `id` 中对象（或对象）的 `property` 属性的值。`property` 和 `value` 参数都必须有值，否则 `O()` 将简单地返回 `id` 中的对象（或对象）。

### 变量、数组和函数

| tmp[] | 存储处理 id 数组结果的数组 |
| --- | --- |
| j | 用于索引 id 的整数循环变量 |
| UNDEF | 值为 'undefined' 的全局字符串变量 |
| InsVars() | 用于向字符串插入值的插件 |
| push() | 将值推入数组的函数 |
| substr() | 从字符串返回子字符串的函数 |
| eval() | 将字符串作为 JavaScript 代码求值的函数 |
| try() | 运行函数并将任何错误传递给匹配的 catch() 语句的函数 |
| catch() | 当 try() 语句失败时调用的函数 |
| getElementById | 按名称返回对象的函数 |

### 工作原理

此插件不仅仅是为现有函数提供一个缩写名称，因为你可以向它传递对象的字符串 ID 名称，也可以传递对象本身。例如，请考虑以下 HTML div：

```
<div id="outerdiv"> ... </div>
```

使用 O() 插件，你可以通过以下命令直接访问 div 对象：

```
mydiv = O('outerdiv')
```

此命令等效于以下命令，它将变量 mydiv 设置为表示 ID 为 'outerdiv' 的 div 对象：

```
mydiv = document.getElementById('outerdiv')
```

这意味着，例如，你可以使用此插件返回的值来更改 div 的 HTML 内容（其开始和结束标签之间的文本），方法如下，通过修改其 innerHTML 属性：

```
mydiv.innerHTML = "<h1>A Heading</h1>"
```

或者，你可以跳过将对象分配给变量，直接从 O() 插件访问对象，如下所示：

```
O('outerdiv').innerHTML = '<h1>A Heading</h1>'
```

### 传递字符串或对象

O() 函数也非常灵活，因为有时你可能有一个包含字符串名称的变量，如下所示：

```
myvariable = 'outerdiv'
```

另一方面，它可以表示实际对象本身，如下所示：

```
myvariable = O('outerdiv')
```

前者仅包含组成 'outerdiv' 的字符字符串，而后者是一个对象。因为 O() 的工作是返回它所传递的字符串名称所引用的对象，如果你碰巧传递给它一个对象而不是字符串，它将简单地将该对象返回给你。因此，无论 myvariable 包含引用对象的字符串还是对象本身，你都可以使用同一条语句来访问它，如下所示：

```
othervariable = O(myvariable)
```

或者如下所示：

```
O(myvariable).innerHTML = '<h2>A Subheading</h2>'
```

请注意，在此示例中 myvariable 周围没有引号，因为传递的是变量而不是字符串。

> 注意 我在这些示例中使用了单引号，但 JavaScript 允许你使用单引号或双引号。但是，为了标准化，我通常对字符串使用单引号，除非字符串内部包含单引号。在这种情况下，我使用双引号来括起字符串。

### 其他参数

除了接受字符串和对象之外，O() 插件还允许你传递一对可选参数，然后用于修改对象属性。例如，前面的示例也可以重写如下：

```
O('outerdiv', 'innerHTML', '<h2>A Heading</h2>')
O(myvariable, 'innerHTML', '<h2>A Subheading</h2>')
```

前两者都是为对象属性赋值的可接受替代语法。

### 传递数组

你可能想知道这种替代语法的用途。好吧，当你想要一次访问许多不同对象时，它就派上用场了。这是标准 JavaScript 无法做到的，但你可以使用 O() 插件来实现，它允许你传递对象数组、对象 ID 名称或两者的组合。

例如，假设你想要清除名为 'Fred'、'Mary' 和 'Bill' 的三个对象的 HTML 内容。常规 JavaScript 需要三条单独的命令，但你可以使用以下代码轻松实现相同的结果：

```
ids = Array('Fred', 'Mary', 'Bill')
O(ids, 'innerHTML', '')
```

你甚至可以在数组中混合对象和对象 ID 名称，如下所示：

```
ids = Array('Fred', 'Mary', 'Bill', myobject)
```

或者，你可以按照以下方式将所有内容合并为一行代码，这将清除所有对象的 innerHTML 内容：

```
O(Array('Fred', 'Mary', 'Bill', myobject), 'innerHTML', '')
```

图 3-1 显示了一组三个 div，它们的 innerHTML 属性都已设置为相同的值，使用了以下示例网页中的代码：

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
"http://www.w3.org/TR/html4/loose.dtd">
<html><head><title>Plug-in JavaScript</title>
<script src="PJ.js"></script>
<script>Initialize();</script>
</head><body>
Fred: <span id='Fred'></span><br />
Mary: <span id='Mary'></span><br />
Bill: <span id='Bill'></span>
<script>
ids = Array('Fred', 'Mary', 'Bill')
O(ids, 'innerHTML', 'New contents...')
</script>
</body></html>
```

这是你第一次看到使用插件的完整示例。它以 <!DOCTYPE ...> 设置开始，然后添加页面的 <title> 以及包含和设置插件所需的两个 <script> 行。之后，</head> 关闭并打开页面的 <body>。然后，三行 HTML 创建不包含任何内容的简单 <span> 部分。

最后，还有另一个 <script> 部分，其中更改了这些 span 的内容，使每个都显示字符串 'New contents...'。这是大多数标准网页在使用插件时将遵循的格式。将此页面加载到浏览器中的结果如图 3-1 所示。

现在你已经了解了使用插件有多容易，以及不同部分如何适应网页，在本书其余部分的示例中，我将省略 <body> 标签之前（包括该标签）的所有内容（除非插件影响该特定部分），并仅专注于解释插件用法所需的相关 HTML 和 JavaScript。

图 3-1 使用 O() 更改对象的 HTML 内容

![](img/faacab81da20861e0f8059a56e67dfa4_56_0.png)





## 当传递数组时

O() 插件由三部分组成。第一部分测试参数 id 以查看它是否是数组，方法是使用 instanceof 运算符，如下所示：

```
if (id instanceof Array) ...
```

如果它是数组，则表示多个对象已传递给该函数，因此使用 var 关键字将数组 tmp 声明为局部数组（仅可由该函数的此实例访问），如下所示：

```
var tmp = []
```

然后 for() 循环遍历数组，使用整数变量 j 作为索引指针指向数组中的每个单独元素。

## 进行递归调用

有趣的是，O() 函数在每次迭代中再次被调用，但仅传递当前由 j 指向的数组索引处的单个元素。这称为递归函数调用，意味着函数调用自身。一旦将任务分解为更易管理的块，这是一种非常整洁的代码重用方式来完成工作。循环代码如下所示：

```
for (var j = 0 ; j < id.length ; ++j) tmp.push(O(id[j], property, value))
```

要解释在此示例中它是如何工作的，已从元素数组中提取一个元素，然后将该元素传回给同一个函数，该函数将处理该元素并将值返回给自身。例如，如果将项数组传递给 O()，它将分阶段遍历，每次将数组中的一个元素依次传递给同一个函数，直到所有元素都被处理。

从函数的接收端来看，当它看到已接收到单个项目（而不是数组）时，控制流将落入剩余代码，其中该项目被处理，计算出的任何值或对象都被返回。从函数返回（回到同一个函数）后，函数调用的结果将使用 JavaScript push() 函数放置在 tmp 数组的下一个空闲位置，并立即被遗忘（因为已处理过），然后处理数组的下一个元素。

一旦所有元素都处理完毕（换句话说，j 的值等于数组中的项目数，由 id.length 指示），数组 tmp 将返回给调用代码。

您会注意到变量 property 和 value 不被视为数组，因为它们不是。如果变量 property 有一个值，它应该是对象属性的名称，而 value 将包含要分配给该属性的值。这些参数是可选的，但可以用于将相同的值赋给数组中所有对象的相同属性。由于函数递归调用自身，它还必须将 property 和 value（无论是否有值）连同要处理的对象一起传递，否则如果它们有值，将会丢失。

> **提示** 如果您初次接触递归且觉得有些复杂，请尝试再多读几遍本节，您很快就会掌握它。维基百科对该概念也有相当不错的解释，网址为 wikipedia.org/wiki/Recursion，不，它不仅仅是说“参见递归！”

## 处理附加参数

在上一节中，我讨论了 property 和 value，即修改对象属性的可选参数。代码首先使用 typeof 运算符测试 property 和 value 是否都有值，如下所示：

```
if (typeof property !== UNDEF && typeof value !== UNDEF)
```

变量 UNDEF 是一个全局变量，已由 Initialize() 函数赋值为 'undefined'，该函数稍后将详细介绍。

两个参数都必须有值，此 if() 语句才会执行。如果它们都有值，就可以进行另一次递归调用，将 id 的值传回给同一个函数。这说明了 O() 插件的强大之处，即您永远不需要担心传递给它的主参数是对象还是对象的 ID 名称；两者都可接受，因此函数的这部分仅传递 id 的值，无论它是什么类型的变量。

在此 if() 语句内部，使用 eval() 函数将值分配给属性，如果值是字符串，则先用单引号将其包围（否则，eval() 会尝试对其求值，而不是将其视为字符串）：

```
if (typeof value == "string") value = "'" + value + "'"
return eval("(" + id + ")." + property + " = " + value)
```

eval() 返回的值随后由函数返回。

## 在最深层级

插件的其余行仅在 id 不是数组且未传递可选参数时执行。由于它们位于两个可以进行递归调用的部分之后，因此是函数最终从这些递归调用返回的地方。

这些行也代表了 O() 函数的核心，因为它们将通过提供其 ID 名称来返回对象。代码如下所示：

```
if (typeof id == 'object') return id
else
{
    try { return document.getElementById(id) }
    catch(e) { alert('PJ - Unknown ID: ' + id) }
}
```

第一行如果 id 是对象，则通过简单地返回它来结束函数执行。否则，将尝试返回 ID 为 id 的对象。不过，有时您可能会意外将尚未分配的 ID 传递给 O() 函数。如果发生这种情况，而不是让 JavaScript 停止运行（如果对象不存在，它就会这样做），将显示一条错误消息警报，让您知道已发生这种情况。

这是通过使用 try() ... catch() 语句对实现的。第一个尝试代码，如果出现错误，则将执行权传递给第二个。

您可能希望在生产网站中删除 alert() 调用，以便用户不会看到代码中可能留下的任何错误。但是，请记住，尝试访问不存在的对象是一个严重错误，会停止所有程序流程，您真的不希望在生产代码中留下任何此类错误。

## 如何使用

此插件有两种不同的模式。在第一种模式下，它返回由 ID 字符串引用的对象，而在第二种模式下，它使用新值更新对象的属性。在任何一种情况下，如果将对象本身（而不是其 ID 名称）传递给插件，则直接访问该对象，因为无需查找它。

此外，在查找和属性设置模式中，您可以传递对象和/或 ID 名称的数组。如果您正在查找对象，插件将返回一个数组。如果您正在设置属性，所有对象都将指定属性设置为给定值，并返回这些值。

但是，插件返回的值在查找对象时才真正有用，例如以下示例，这只是使用插件的无数种方式中的四种：

```
objectname = O('mydiv')
O('copyrightspan').innerHTML = '&copy; 2011')
background = O('menu').style.backgroundColor
O('menu').style.color = 'yellow'
```

当您将值分配给一个或多个属性时，如以下示例所示，返回值将只是所分配的值，这对您来说不太有用，除非您正在调试代码：

```
O(objectname, 'innerHTML', '<h1>Heading Text</h1>')
O(['first', 'second', 'mouseover', 'mousehandler'])
```

如您在本书中将看到的，O() 插件以多种不同的方式使用，您很快就会习惯将其视为访问网页中单个元素的主要方式。

**注意** 知名 JavaScript 框架，例如 jQuery、script.aculo.us、Prototype 以及许多其他框架，都使用类似于 O() 的函数，但它们通常将其称为 $( )。有些框架为其添加了比 O() 插件中更多的功能，使其更加强大，但也更加复杂。$ 是命名此类函数的明智字符选择，因为它简短且一眼就能认出。但是，我故意没有使用相同的约定，正是因为其他框架使用了它。这样，如果您在同一网页上同时使用这两者，本书中的插件就不太可能与第三方框架发生冲突。





## 插件

```javascript
function O(id, property, value)
{
	if (id instanceof Array)
	{
		var tmp = [];
		for (var j = 0 ; j < id.length ; ++j)
			tmp.push(O(id[j], property, value))
		return tmp
	}

	if (typeof property != 'UNDEF' && typeof value != 'UNDEF')
	{
		if (typeof value == 'string') value = "'" + value + "'"
		return eval("O('" + id + "')." + property + " = " + value)
	}

	if (typeof id == 'object') return id
	else
	try { return document.getElementById(id) }
	catch(e) { alert('PJ - Unknown ID: ' + id) }
}
```

## S()

JavaScript 最常见的用途之一是在 HTML 文档中修改 CSS 属性。这些属性包括颜色、尺寸、位置、透明度等。通常使用如下代码来完成，它会更改 div 的前景文本颜色：

```javascript
document.getElementById('element').style.color = 'red'
```

或者，使用前面的插件，可以将其缩短为：

```javascript
O('element').style.color = 'red'
```

这是一个非常常见的操作，因此我为 O() 创建了一个名为 S()（代表 Style）的配套插件，用于处理对象的 style 子对象。使用它，上述命令可以简化为：

```javascript
S('element').color = 'red'
```

图 3-2 展示了使用该插件更改三个 div 背景颜色的示例。尽管图片不是彩色的，但你可以通过它们的色调判断出这些 div 的颜色不同。

图 3-2 使用 S() 更改某些 div 的背景颜色

![](img/faacab81da20861e0f8059a56e67dfa4_61_0.png)

### 关于插件

S() 插件与 O() 类似，区别在于它访问的是对象的 style 子对象，而不是引用对象本身。此外，由于该插件不使用事件，因此无需在此函数中检查事件。它接受以下参数：

- **id** 可以是包含对象 ID 的字符串、对象本身，甚至是包含多个对象和/或对象 ID 的数组。如果未提供任何可选参数，则函数返回由 id 表示的对象（或对象）的 style 子对象。如果提供了可选参数，则函数的用途将更改为将 value 中的值赋给 id 中对象（或对象）的 style 子对象中 property 属性。
- **property** 这是一个可选的字符串参数，可以包含 id 中对象（或对象）的 style 子对象所属的、需要修改的属性名称。
- **value** 如果设置了这个可选参数，它表示要赋给 id 中对象（或对象）的 style 子对象中 property 属性的值。property 和 value 参数都必须有值，否则 S() 将简单地返回 id 中对象（或对象）的 style 子对象。

### 变量、数组和函数

| tmp[] | 存储处理 id 数组结果的数组 |
| --- | --- |
| j | 用于索引 id 的整数循环变量 |
| style | Style 子对象 |
| push() | 将值推入数组的函数 |
| try() | 运行函数并将任何错误传递给匹配的 catch() 语句的函数 |
| catch() | 当 try() 语句失败时调用的函数 |
| O() | 插件 1，主“对象”函数。由于几乎所有插件都使用 O() 或 S()，这是最后一次在“变量、数组和函数”部分中列出它们。 |

### 工作原理

既然你了解 O() 插件的工作原理，那么你就会知道这个插件是如何工作的。由于它们非常相似，我将只概述基本内容。

与 O() 类似，此函数有三个主要部分。第一部分处理 id（如果它是数组）。它通过递归调用自身来处理数组中的每个元素，以便分别处理每个元素。执行此操作的代码如下，最后一行返回过程中返回的所有值的数组：

```javascript
if (id instanceof Array)
{
    var tmp = []
    for (var j = 0 ; j < id.length ; ++j)
        tmp.push(S(id[j], property, value))
    return tmp
}
```

第二部分处理以属性赋值模式使用插件的情况。它通过检查 property 和 value 两个参数是否都有值来确定这一点。如果它们都有值，则将 value 中的值赋给 id 表示的对象的 style 子对象中的 property 属性。否则将进入对象获取模式，并返回 id 的 style 子对象。但是，出于前一部分所述的原因，对象访问嵌套在 try() 语句中，以便可以通过 alert() 调用捕获并显示任何错误，并使用匹配的 catch() 语句：

```javascript
if (typeof property != 'UNDEF' && typeof value != 'UNDEF')
{
    try { return O(id).style[property] = value }
    catch(e) { alert('PJ - Unknown ID: ' + id) }
}
else if (typeof id == 'object') return id.style
else
{
    try { return O(id).style }
    catch(e) { alert('PJ - Unknown ID: ' + id) }
}
```

在开发过程中，你会发现这种错误捕获非常有用，因为拼写错误的 ID 名称或在声明前访问它们是常见错误。

> 注意 我提到 style 子对象，但也可以称其为 style 属性，因为它两者皆是：它是一个名为 style 的属性，而该属性本身是一个具有属性的对象。因此，我倾向于将同时也是对象的属性称为子对象。

### 使用方法

使用该插件的方式与使用 O() 函数非常相似。使用它，你可以获取对象的 style 子对象，也可以修改该对象的某个 style 属性。以下是使用插件先获取然后使用对象 style 子对象的一种方法：

```javascript
var styleobject = S('mydiv');
styleobject.backgroundColor = 'cyan'
```

或者，你可以直接访问 style 子对象，如下所示：

```javascript
S('mydiv').backgroundColor = 'cyan'
```

如果需要，你也可以在插件内部设置属性的值，如下所示：

```javascript
S('mydiv', 'backgroundColor', 'cyan')
```

后一种形式还允许你一次为多个对象设置 style 属性，如下所示：

```javascript
ids = Array('one', 'two', 'three')
S(ids, 'backgroundColor', 'cyan')
```

在这种情况下，ids 数组中的所有对象的 backgroundColor style 属性都将设置为 'cyan'。省略 head 部分和网页的任何其他部分，用于创建图 3-2 输出的代码如下：

```html
Fred: <span id='Fred'></span><br />
Mary: <span id='Mary'></span><br />
Bill: <span id='Bill'></span>
<script>
ids = Array('Fred', 'Mary', 'Bill')
O(ids, 'innerHTML', 'New contents...')
S('Fred').backgroundColor = 'red'
S('Mary').backgroundColor = 'blue'
S('Bill').backgroundColor = 'green'
</script>
```

首先，在 HTML 中创建 div，然后是一段 JavaScript 代码，其中 ids 数组被填充为这三个 div 的 ID 名称。之后，使用 O() 插件为这些 div 的 innerHTML 属性批量赋值，然后使用三次单独的 S() 调用分别设置每个 div 的 backgroundColor 属性。

在接下来的章节中，你将在许多不同的上下文中看到 S() 插件的使用，我相信你会发现，将来你将不想以任何其他方式访问 style 属性。

## 插件

```javascript
function S(id, property, value)
{
if (id instanceof Array)
{
var tmp = []
for (var j = 0 ; j < id.length ; ++j)
tmp.push(S(id[j], property, value))
return tmp
}

if (typeof property != 'UNDEF' && typeof value != 'UNDEF')
{
try { return O(id).style[property] = value }
catch(e) { alert('PJ - Unknown ID: ' + id) }
}
else if (typeof id == 'object') return id.style
else
{
try { return O(id).style }
catch(e) { alert('PJ - Unknown ID: ' + id) }
}
}
```

## Initialize()

为了设置可直接使用的插件，你需要在网页开头调用一个小型初始化插件。如前所述，我建议你始终在每个网页开头包含以下两行代码：

```html
<script src="PJ.js"></script>
<script>Initialize()</script>
```

或者，如果你使用的是压缩版本的插件 PJsmall.js，则应使用该文件代替 PJ.js。

这个插件就是由该代码调用的 Initialize() 函数，它准备了广泛的功能供你使用，如图 3-3 所示，其中检测了浏览器类型。

### 关于插件

此插件不需要参数，也不返回任何值。但是，请参阅下一节中的变量、数组和函数表，因为它设置了一些非常重要的全局变量。

![](img/faacab81da20861e0f8059a56e67dfa4_64_0.png)





## 变量、数组和函数

| Variable | Description |
| :--- | :--- |
| MOUSE_DOWN | 全局整数，当鼠标按钮当前被按下时设置为 `true`，否则为 `false` |
| MOUSE_IN | 全局整数，当鼠标指针当前位于浏览器窗口内时设置为 `true`，否则为 `false` |
| MOUSE_X | 包含鼠标指针当前水平坐标的全局整数 |
| MOUSE_Y | 包含鼠标指针当前垂直坐标的全局整数 |
| SCROLL_X | 包含浏览器垂直滚动量（以像素为单位）的全局整数 |
| SCROLL_Y | 包含浏览器水平滚动量（以像素为单位）的全局整数 |
| KEY_PRESS | 包含最后按下的键值的全局整数 |
| ZINDEX | 包含通过插件访问的任何对象的最大 z-index 的全局整数 |
| CHAIN_CALLS | 包含已链接在一起且尚未执行的插件的全局数组 |
| INTERVAL | 包含重复事件调用之间时间（以毫秒为单位）的全局整数 |
| UNDEF | 包含值 'undefined' 的全局字符串 |
| HID | 包含值 'hidden' 的全局字符串 |
| VIS | 包含值 'visible' 的全局字符串 |
| ABS | 包含值 'absolute' 的全局字符串 |
| FIX | 包含值 'fixed' 的全局字符串 |
| REL | 包含值 'relative' 的全局字符串 |
| TP | 包含值 'top' 的全局字符串 |
| BM | 包含值 'bottom' 的全局字符串 |
| LT | 包含值 'left' 的全局字符串 |
| RT | 包含值 'right' 的全局字符串 |
| BROWSER | 包含当前浏览器名称的全局字符串 |
| NavCheck() | 用于检查浏览器 User Agent 字符串中是否存在某个字符串的子函数 |

### 工作原理

首先，让我们来看看此插件的每个全局变量定义：

- **MOUSE_DOWN** 此整数变量由插件中稍后附加到 `document.onmouseup` 和 `document.onmousedown` 事件的两个内联匿名函数更新。通过它，您可以只需查看此变量，快速检查浏览器窗口中是否有鼠标按钮被按下，该变量在按下时值为 true，否则设置为 false。

- **MOUSE_IN** 同样，`document.onmouseout` 和 `document.onmouseover` 事件被捕获，当鼠标指针位于浏览器窗口范围内时，此全局变量设置为 `true`；否则设置为 `false`。

- **MOUSE_X 和 MOUSE_Y** 此全局变量对由 `CaptureMouse()` 插件（在随后的插件中）不断更新，该插件附加到 `document.onmousemove` 事件。因此，您可以随时引用这些变量来确定鼠标指针的位置。

- **SCROLL_X 和 SCROLL_Y** 这些全局变量也由 `CaptureMouse()` 插件保持更新。它们会持续用表示浏览器在垂直和水平方向滚动量的值进行更新。

- **KEY_PRESS** 此全局变量由 `CaptureKeyboard()` 插件更新，该插件捕获 `document.onkeydown` 和 `document.onkeypress` 事件，并根据按下的键设置变量。

- **ZINDEX** 此全局变量初始默认值为 1,000。插件使用它来确定其使用的对象的 `zIndex` 属性。这是对象在屏幕上显示的深度，较低或负数的数值会显示在较高和正数的后面。例如，第 8 章中的 `ContextMenu()` 插件（右键单击时打开下拉元素）使用此值来确保其显示的元素出现在所有其他窗口之前。此外，第 8 章中的 `BrowserWindow()` 插件（用于在浏览器中创建可移动的弹出窗口）将单击的窗口设置为 `ZINDEX + 1` 的值，以确保它们置于前面。

- **CHAIN_CALLS** 部分插件支持链式调用，以便它们连续运行，每个插件在前一个插件完成后开始。通常，JavaScript 不允许此类行为；例如，如果您调用一个设置中断以执行动画的函数，该函数会立即返回到调用代码，而不会等待中断序列完成。这正是通常所需的行为，因为它允许其他事情同时发生。但当这些插件链式调用时效果更好，这通过将一系列函数放入 `CHAIN_CALLS` 数组来实现，以便每个函数完成后，链中的下一个函数可以被调用。您可能想要访问此数组的唯一原因是确定是否（以及有多少个）函数已排队，或者可能清空数组以取消所有排队的函数。

- **INTERVAL** 在对各种计算机和操作系统上的所有主流浏览器进行了数小时实验后，我得出的结论是：30 毫秒是允许的中断调用之间的最佳时间，因为一些较短的函数在 10 毫秒内完成，而其他函数可能需要 20 毫秒或更长时间，但没有一个应该超过 30 毫秒。因此，我将全局变量 INTERVAL 设置为 30。此固定值用于计时目的，以便本书中的所有中断函数都能确保它们耗费的时间正好等于传递给它们的毫秒数。如果未来几年 JavaScript 速度不可避免地提高，这将允许您优化这些插件，并将此变量的值降低到 25、20、15 甚至更少的毫秒数，因为计算机变得更快且 JavaScript 解释器得到改进。这不会加快插件速度，但它将允许动画在第一帧和最后一帧之间拥有额外的步骤，从而使过渡更平滑。

## 全局字符串变量

在这前十个全局变量之后，还定义了另外十个全局字符串变量。它们是 UNDEF、HID、VIS、ABS、FIX、REL、STA、INH、TP、BM、LT 和 RT，按顺序分别代表字符串 'undefined'、'hidden'、'hidden'、'visible'、'absolute'、'fixed'、'relative'、'static'、'inherit'、'top'、'bottom'、'left' 和 'right'。

虽然它们不是必需的，但我创建了这些变量，因为插件频繁使用它们所指代的字符串，这有助于保持代码更紧凑。它还使本书中的代码清单更窄，因此以前可能会换行的行现在可以显示在单行上。此外，它们有助于使代码更易读，只要您在忘记其中任何变量的值时返回本节查阅即可。

## 确定当前浏览器

由于 JavaScript 在不同开发者之间的实现有所不同，您有时需要知道正在处理哪个浏览器。因此，结合子函数 NavCheck()，接下来的十行代码将根据所使用的浏览器，将全局变量 BROWSER 设置为以下字符串之一：'IE'、'Opera'、'Chrome'、'iPod'、'iPhone'、'iPad'、'Android'、'Safari'、'Firefox' 和 'UNKNOWN'。然后，您可以像某些插件一样引用此变量，以便为不同浏览器提供不同的代码。当返回 'Firefox' 时，意味着正在使用运行在 Gecko 渲染引擎上的浏览器，其中包括 Firefox 以外的浏览器。

## 将函数附加到事件

这些插件的大部分功能依赖于捕获各种内置浏览器事件，这由剩余的七行代码完成。前三行将 CaptureMouse() 函数附加到 document.onmousemove 事件，并将 CaptureKeyboard() 函数附加到 document.onkeydown 和 document.onkeypress 事件。这些插件的功能在各自的章节中有说明，只需知道每次发生这些事件之一时都会调用它们，并且它们会保持全局变量 KEY_PRESS 更新即可。

最后四行附加了非常小的函数，我将它们创建为匿名内联函数。它们所做的就是捕获 document.onmouseout、document.onmouseover、document.onmouseup 和 document.onmousedown 事件，保持全局变量 MOUSE_IN 和 MOUSE_DOWN 更新。





## 如何使用

要使用此插件，您必须确保在调用任何其他插件之前调用它，并且您 *必须* 调用此插件，以便几乎所有插件都能正常工作。如果您希望检查它是否已成功调用，可以尝试在 `<script>` 标签内发出以下语句，该语句将显示正在使用的浏览器名称，如图 3-3 所示：

```
alert('Your browser is ' + BROWSER)
```

不过，您通常只希望在页面完全加载且所有元素的位置和尺寸已知并可操作后，才使用此插件和其他插件。因此，命令（以及其余代码）最好放在一个 `window.onload` 匿名函数中，如下所示：

```
window.onload = function()
{
    alert("Your browser is " + BROWSER)
}
```

## 插件

```
function Initialize()
{
    MOUSE_DOWN = false
    MOUSE_IN = true
    MOUSE_X = 0
    MOUSE_Y = 0
    SCROLL_X = 0
    SCROLL_Y = 0
    KEY_PRESS = ''
    ZINDEX = 1000
    CHAIN_CALLS = []
    INTERVAL = 30

    UNDEF = 'undefined'
    HID = 'hidden'
    VIS = 'visible'
    ABS = 'absolute'
    FIX = 'fixed'
    REL = 'relative'
    STA = 'static'
    INH = 'inherit'
    TP = 'top'
    BM = 'bottom'
    LT = 'left'
    RT = 'right'

    if (document.all) BROWSER = 'IE'
    else if (window.opera) BROWSER = 'Opera'
    else if (NavCheck("Chrome")) BROWSER = 'Chrome'
    else if (NavCheck("iPod")) BROWSER = 'iPod'
    else if (NavCheck("iPhone")) BROWSER = 'iPhone'
    else if (NavCheck("iPad")) BROWSER = 'iPad'
    else if (NavCheck("Android")) BROWSER = 'Android'
    else if (NavCheck("Safari")) BROWSER = 'Safari'
    else if (NavCheck("Firefox")) BROWSER = 'Firefox'
    else BROWSER = 'UNKNOWN'
}
```

```
document.onmousemove = CaptureMouse
document.onkeydown = CaptureKeyboard
document.onkeypress = CaptureKeyboard

document.onmouseout = function() { MOUSE_IN = false }
document.onmouseover = function() { MOUSE_IN = true }
document.onmousedown = function() { MOUSE_DOWN = false }
document.onmouseup = function() { MOUSE_DOWN = true }
```

```
function NavCheck(check)
{
	return navigator.userAgent.indexOf(check) != -1
}
```

## 插件 4 CaptureMouse()

此插件仅由 `Initialize()` 函数调用，您无需自行调用它。它的作用是附加到鼠标移动事件，使用关于鼠标位置的详细信息更新各种全局变量，如图 3-4 所示。

### 关于插件：

此插件附加到 `document.onmousemove` 事件，更新全局变量 `MOUSE_X`、`MOUSE_Y`、`SCROLL_X` 和 `SCROLL_Y`。该事件将值 `e` 传递给它，该值仅由非 Internet Explorer 的浏览器使用。它不要求您传递任何参数，也不返回任何值。

**图 3-4**
此插件可让您知道鼠标指针的位置。

![](img/faacab81da20861e0f8059a56e67dfa4_69_0.png)

## 变量、数组和函数

| e | 由非 Internet Explorer 浏览器传递给函数的事件。e.pageX 和 e.pageY 包含鼠标指针的 X 和 Y 位置。 |
|---|---|
| window.event | Internet Explorer 使用 window.event 属性，而不是作为参数传递的事件。clientX 和 clientY 子属性包含鼠标指针的 X 和 Y 位置。 |
| document.documentElement | 如果浏览器是 Internet Explorer，则访问此属性的 scrollLeft 和 scrollTop 属性以确定水平和垂直滚动的量。 |
| window | 对于非 Internet Explorer 浏览器，访问 window 的 pageXOffset 和 pageYOffset 属性以确定水平和垂直滚动的量。 |
| MOUSE_X | 包含鼠标指针当前水平坐标的全局整数。 |
| MOUSE_Y | 包含鼠标指针当前垂直坐标的全局整数。 |
| SCROLL_X | 包含浏览器垂直滚动量的全局整数，单位为像素。 |
| SCROLL_Y | 包含浏览器垂直滚动量的全局整数，单位为像素。 |

## 工作原理

此函数捕获 document.onmousemove 事件，并访问在非 Internet Explorer 浏览器中传递给它的 e 值，或者在 Internet Explorer 中，它访问全局 window.event 属性。使用这些值，它将全局变量 MOUSE_X 和 MOUSE_Y 的值设置为鼠标指针的当前 X 和 Y 坐标。

在 Internet Explorer 中，还会访问 document.documentElement 的 scrollLeft 和 scrollTop 属性，以确定任何水平和垂直滚动的量。这些值被放置在全局变量 SCROLL_X 和 SCROLL_Y 中。在非 Internet Explorer 浏览器中，SCROLL_X 和 SCROLL_Y 的值基于 window 的 pageXOffset 和 pageYOffset 属性赋予。

然后返回值 true，以允许浏览器对事件进行处理。

## 如何使用

您不会直接访问此函数。相反，通过按建议调用 Initialize() 插件，确定鼠标指针 X 和 Y 位置以及任何水平或滚动值所需的值会被放置在全局变量 MOUSE_X、MOUSE_Y、SCROLL_X 和 SCROLL_Y 中，并保持不断更新。

为了说明如何使用这些值，以下代码将实时显示这些值：

```
<div id='output'></div><p>
PaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPadding
<script>
window.onload = function()
{
    setInterval(simpleInterrupt, INTERVAL)

    function simpleInterrupt()
    {
        O('output').innerHTML =
            ' Mouse X,Y = ' + MOUSE_X + ', ' + MOUSE_Y +
            ' Scroll X,Y = ' + SCROLL_X + ', ' + SCROLL_Y
    }
}
</script>
```

第一部分位于网页的 HTML 主体中，用于创建一个 div，输出将插入其中。div 下方有一行由重复单词 Padding 组成的文本。这是用来使文本溢出（因为其中没有空格），从而导致底部滚动条出现，以便您可以移动滚动条并实时查看偏移量的变化。如果您的浏览器设置得非常宽，则应调整其大小，直到滚动条出现。

在 `<script>` 部分中，有一行主要代码使用 `setInterval()` 函数设置定期中断，将其传递给要调用的函数名称（即 `simpleInterrupt`）以及应以 `INTERVAL`（默认值为 30）的频率调用它。这意味着函数 `simpleInterrupt()` 将每 30 毫秒调用一次。

> **提示** 在 JavaScript 中，每当您希望按名称引用函数而不实际调用该函数时，都要省略最后的开括号和闭括号。在此示例中，`setInterval()` 函数知道您只传递了函数名称。如果您使用了开括号和闭括号，则函数会先被调用，其返回值会传递给 `setInterval()` 函数，这可能不是您想要的结果。

`simpleInterrupt()` 函数使用您已见过的 `O()` 插件按名称选择 div 'output' 对象。然后，它将以下字符串分配给该对象的 innerHTML 属性。这会产生将字符串插入到仿佛位于开放和关闭 div 标签之间的效果。分配的值是一些文本和四个全局变量中的值。

要亲自尝试，请输入示例代码（以及加载 Plug-ins.js 文件所需的初始一对 `<script>` 命令和调用 `Initialize()` 插件），或从 `plug-ins.zip` 文件中选择 `example04.htm`，您可以从配套网站 `plugingjavascript.com` 下载该文件。

然后调整浏览器大小，使其相当小且底部滚动条可见。在浏览器内移动鼠标并移动滚动条，以查看显示的值实时变化。由于滚动事件的工作方式，您只有在移动滚动条后释放鼠标按钮时，才会看到其值发生变化。





如你所见，只需很少的工作，你就可以在需要时查找与鼠标相关的重要值。你也刚刚看到 CaptureMouse() 插件在实际场景中被使用。

### 插件

```
function CaptureMouse(e)
{
    if (BROWSER == 'IE')
    {
        SCROLL_X = document.documentElement.scrollLeft
        SCROLL_Y = document.documentElement.scrollTop
        MOUSE_X = window.event.clientX + SCROLL_X
        MOUSE_Y = window.event.clientY + SCROLL_Y
    }
    else
    {
        SCROLL_X = window.pageXOffset
        SCROLL_Y = window.pageYOffset
        MOUSE_X = e.pageX
        MOUSE_Y = e.pageY
    }

    return true
}
```

## 5 CaptureKeyboard()

本插件会记录任何按键操作，并将结果存储在全局变量 KEY_PRESS 中，如图 3-5 的示例所示，该示例已检测到 Alt 键被按下。

### 关于插件

你不需要自己调用此插件，因为它应该已经由 Initialize() 插件调用过了。它不需要任何参数，也不返回任何可供你使用的值。

![](img/faacab81da20861e0f8059a56e67dfa4_72_0.png)

图 3-5 使用此插件，确定按下了哪些键非常简单。

### 变量、数组和函数

| e | 由除 Internet Explorer 外的浏览器传递给函数的事件。`e.charCode` 或 `e.keyCode` 中包含按下的键的值。 |
| :--- | :--- |
| `window.event` | Internet Explorer 使用 `window.event` 属性，而不是作为参数传递的事件。`keyCode` 包含按下的键的值。 |
| `BROWSER` | 用于确定浏览器的全局变量。 |
| `KEY_PRESS` | 要分配按键值的全局变量。 |
| `fromCharCode()` | JavaScript 函数，用于将 Unicode 值转换为字符。 |
| `FromKeyCode()` | 插件，用于返回按键的值或其名称（如果它是 'Esc'、'Home' 等许多特殊字符之一）。 |

### 工作原理

此函数的工作方式取决于你是否使用 Internet Explorer。如果是，它会在 `window.event.keyCode` 中查找按键，并将其传递给 `FromKeyCode()` 插件，如果按键是 `PgUp`、`Backspace` 等特殊键之一，则该插件会分配一个字符串。然后，如果值仍然是数字（即，它尚未被替换为特殊键名称），JavaScript `fromCharCode()` 函数会将其从 Unicode 值转换为实际的键值，因此，例如，如果按下了键 `e`，则返回值 `e`。

在非 Internet Explorer 浏览器中，会同时检查 `e.charCode` 和 `e.keyCode` 是否有值，因为此函数会捕获 `document.onkeydown` 和 `document.onkeypress` 两个事件。一个函数捕获常规键，而另一个处理已提及的特殊键，因此将两者合并到同一个函数中是合理的。所以，如果 `e.charCode` 有值，则将其传递给 JavaScript `fromCharCode()` 函数以将其从 Unicode 值转换。或者，如果 `e.keyCode` 有值，则表示按下了特殊键，因此将其值传递给 `FromKeyCode()` 插件以查找键名。

无论哪种情况，结果都是 `KEY_PRESS` 将包含一个字母、数字、标点符号、特殊键的名称，或者如果都不是，则只是一个键号。没有键盘缓冲，例如，无法创建输入字符串，因为只保存最后按下的键。但是，如果你需要，完全可以使用此方法创建一个输入函数。

最后，返回值 `true` 以允许浏览器对事件进行进一步处理。

### 使用方法

使用此插件就像引用它维护的全局变量 `KEY_PRESS` 一样简单。以下是一个简单示例，它会使用最后按下的键的值持续更新 `div` 的内容：

```
<div id="output"></div>
<script>
window.onload = function()
{
    setInterval(simpleInterrupt, INTERVAL)
}

function simpleInterrupt()
{
 O('output').innerHTML = ' You pressed: ' + KEY_PRESS
}
</script>
```

再说一遍（我不会再提了），这假设你已经包含了加载 PJ's 的行并调用了 Initialize() 函数。

中断设置为可以持续显示最后按键的值。

如果你更喜欢，也可以在循环中始终使用如下命令：

```
alert('You pressed: ' + KEY_PRESS)
```

但是，它具有侵入性，并且每次调用时你都必须单击 OK 按钮来关闭警告。更糟糕的是，它会锁定浏览器，因为 alert() 函数会阻止你做任何其他事情（甚至关闭浏览器），直到你单击 OK，即便如此，警告还会一遍又一遍地弹出，永无止境。

> 提示 由于 alert() 如果放在循环中可能会接管浏览器，因此本书包含一个名为 Alert()（大写 A）的替代函数，你可能更愿意使用它。它不会锁定浏览器，还有其他好处。有关详细信息，请参阅第 13 章。

### 插件

```
function CaptureKeyboard(e)
{
 if (BROWSER == 'IE')
 {
 KEY_PRESS = FromKeyCode(window.event.keyCode)
 if (KEY_PRESS > 0)
 KEY_PRESS = String.fromCharCode(KEY_PRESS)
 }
 else
 {
 if (e.charCode) KEY_PRESS = String.fromCharCode(e.charCode)
 else if (e.keyCode) KEY_PRESS = FromKeyCode(e.keyCode)
 }
 return true
}
```

图 3-6
此插件为键码返回有意义的名称。

![](img/faacab81da20861e0f8059a56e67dfa4_75_0.png)

### 关于插件

此插件接受键码作为参数，并返回表示按下的特殊键的字符串，或者如果未按下此类键，则返回代码。

### 变量、数组和函数

| c | 传递给函数的键码，如果它不表示特殊键，则由函数返回 |
|---|---|

### 工作原理

此函数使用 switch() 语句来测试 c 的值，如果匹配设置的值，则返回各种字符串。如果没有值匹配，则返回 c。

### 使用方法

通常，此插件会由 CaptureKeyboard() 插件为你调用。但是，你可能有一个应用程序，你不希望返回给定的字符串，或者希望返回不同的名称。在这些情况下，请随意根据你的要求修改插件。

例如，如果你不希望按下 shift 键产生的按键，你可能更愿意返回空字符串作为该值，而不是字符串 'shift'。这样，例如，当用户按下 shift 键，然后按 m 键时，你只会看到值 'm'，而不会看到 'SHIFT followed by 'm'。

我们费心捕获这些特殊键的原因是，虽然 JavaScript 已经内置了有用的输入功能，但这些插件允许你，例如，设置各种特殊键来在按下键的那一刻移动屏幕上的对象或执行特定功能。

以下是一个组合 HTML 和 JavaScript 示例，用于返回代码 1 到 44 的翻译：

```
<div id='output'></div>
<script>
window.onload = function()
{
    for (j = 1 ; j < 145 ; ++j)
        O('output').innerHTML += FromKeyCode(j) + ', '
}
</script>
```

这里值得注意的一点是使用 += 运算符不断向 'output' div 的 innerHTML 属性内容追加。

### 插件

```
function FromKeyCode(c)
{
    switch (c)
    {
        case 8: return 'Backspace'
        case 9: return 'Tab'
        case 12: return 'Center'
        case 13: return 'Enter'
        case 16: return 'Shift'
        case 17: return 'Control'
        case 18: return 'Alt'
        case 19: return 'Pause'
        case 20: return 'CapsLock'
        case 27: return 'Esc'
        case 33: return 'PgUp'
        case 34: return 'PgDn'
        case 35: return 'End'
        case 36: return 'Home'
        case 37: return 'Left'
        case 38: return 'Up'
        case 39: return 'Right'
        case 40: return 'Down'
        case 45: return 'Ins'
        case 46: return 'Del'
        case 91: return 'Windows'
        case 93: return 'Menu'
        case 144: return 'Numlock'
    }
    return c
}
```





## GetLastKey()

此插件返回上次按键的值，然后将存储的值重置为空字符串，以指示已检索键值。图 3-7 显示了使用此插件创建的一个简单输入函数。

### 关于插件

此插件不接受任何参数，并返回最近按下的键的值（如果有的话）。

### 变量、数组和函数

| k | 局部字符串变量，在重置并返回 k 之前保存 KEY_PRESS 的值 |
|---|---|

### 工作原理

此插件将 KEY_PRESS（包含最后按下的键的全局变量）中的值赋给局部变量 k。然后它将 KEY_PRESS 重置为空字符串，以显示该值已被读取。最后，返回 k 的内容。如果没有按键，则返回空字符串。

### 使用方法

要使用此插件，请在不带任何参数的情况下调用它，它将返回一个字母、数字、标点符号或特殊键名。如果该键都不是这些，则返回其代码。

您可以使用此插件创建一个非常简单的输入函数，如下所示：

```
What is your name? <b><span id='name'></span></b><br>
<script>
window.onload = function()
{
    input('name')
}
function input(id)
{
    var interrupt = setInterval(simpleInterrupt, INTERVAL)
function simpleInterrupt()
{
    var k = GetLastKey()

    if (k == 'Enter')
    {
        k = ','
        clearInterval(interrupt)
    }
    o(id).innerHTML += k
}
}
</script>
```

![](img/faacab81da20861e0f8059a56e67dfa4_77_0.png)

图 3-7
此插件可构建一个输入函数。

要使其工作，会创建一个 span 来放置输入。然后 JavaScript 代码会调用一个名为 `input()` 的新函数，传递 span 的 ID。`input()` 函数随后使用 `setInterval()` 设置一个重复中断，指向子函数 `simpleInterrupt()`。

`simpleInterrupt()` 函数在每次被调用时都会调用 `GetLastKey()`。如果值为 'Enter'，则表示用户已按下 Enter 键，`k` 被赋值为 ','（句点），并使用 `clearInterval()` 禁用中断，中断 ID 为先前分配给 `interrupt` 的 ID。

最后，由 `id` 指示的对象的 `innerHTML` 属性会将最新返回的键值追加到其末尾。如果值为空字符串，则不追加任何内容。

然后，您的代码只需查看字符串的末尾，看它是否为句点字符，以指示用户已按下 Enter 键。您的代码随后删除该字符并使用字符串的其余部分。或者，您可以使用不同的输入结束标记。无论您做什么，如果您想创建自己的输入例程，而不是使用现成的例程（例如 `<input type='text'>` 标签），就必须经历所有这些中断驱动调用的周折，因为 JavaScript 的工作方式就是这样。但是，至少现在当您需要时，您有办法做到这一点。

为了好玩，如果您将输入存储在某个隐藏位置而不是 span 中，您可以检查是否输入了一系列字符——很像在游戏中输入作弊码——如果输入了可识别的序列，您可以触发奖励功能。

### 插件

```
function GetLastKey()
{
    var k = KEY_PRESS
    KEY_PRESS = ''
    return k
}
```

## PreventAction()

此插件用于防止对象的拖动或选择事件（或两者）发生。例如，有时您可能希望防止一段文本被复制，或者至少防止其被高亮显示，使用此插件可以轻松实现。图 3-8 显示一段正在被选择的文本，而第二句话不可选择。GIF 图像也不可拖动。

图 3-8 图像和第二句话都无法拖动或选择。

![](img/faacab81da20861e0f8059a56e67dfa4_79_0.png)

### 关于插件

此插件接受三个参数，并根据其值来防止或启用某些事件的发生。参数如下：

- **id** 对象的 ID，例如 HTML 的 div 或 span 部分、GIF 图像或任何其他对象
- **type** 此参数可以有三个字符串值之一：'drag'、'select' 或 'both'。如果值为 'drag'，则 id 所引用的对象将根据 onoff 的值来防止或允许拖动。如果为 'select'，则文本选择将根据 onoff 的值来防止或允许。如果为 'both'，则这两个事件都将根据 onoff 的值来防止或允许。
- **onoff** 此参数应为 true 或 false；或者，值 1 或 0 也是可接受的。值 true 或 1 表示变量 type 中的事件（或事件）被防止。如果 onoff 为 false 或 0，则允许事件（或事件）。

### 变量、数组和函数

| ondragstart | 传递给 id 的对象的事件 |
| :--- | :--- |
| onselectstart | 传递给 id 的对象的事件 |
| onmousedown | 传递给 id 的对象的事件 |
| MozUserSelect | 传递给 id 的对象的属性（仅由基于 Mozilla 的浏览器（如 Firefox）使用） |

### 工作原理

插件代码分为两个主要部分。第一部分管理 id 引用对象的拖动事件，第二部分用于处理 id 对象的选择事件。每一部分又分为两个子部分。在每个部分的前半部分，所处理的事件被防止，而后半部分用于在事件被禁用后重新启用事件。

为提供这些功能，如果浏览器支持，则 id 中对象的 ondragstart 或 onselectstart 事件（如果 type 的值为 'both'，则两个事件）会被分配一个内联匿名函数，该函数返回 false，其效果是取消任何进一步操作。

如果未识别该事件，则会捕获 id 中对象的 onmousedown 事件并将其设置为返回 false。这不是一个很好的解决方案，因为它阻止其他 onmousedown 事件被附加，但它确实具有防止事件发生的效果。

在 Firefox 等基于 Mozilla 的浏览器中，特殊属性 MozUserSelect 会被设置为 'none' 以防止文本被选择，或设置为 'text' 以重新启用它。这是必要的，因为这些浏览器不会使用 onselectstart 事件，而使用此属性比捕获 onmousedown 事件更不具侵入性。

### 使用方法

例如，要防止复制和粘贴 div 的内容，可以将此函数附加到其 onselectstart 事件，如下所示：

```
PreventAction('mydiv', 'select', true)
```

如果用户尝试选择任何文本，此插件会在事件开始之前将其停止。这不仅是一种相对简单的方法来防止人们从您的网页复制文本，而且还可以帮助防止在使用鼠标拖动项目时文本被意外高亮显示。

您还可以使用它来防止对象在浏览器中被拖动或拖放到其他位置，如下所示：

```
PreventAction('mygif', 'drag', true)
```

下面是一些说明这两种用法的代码：

```
<img id='gif' src='il.gif' />
The image cannot be dragged.
<span id='text'>And this text is unselectable</span>
<script>
window.onload = function()
{
  PreventAction('gif', 'drag', true)
  PreventAction('text', 'select', true)
}
</script>
```

在示例的 HTML 部分中，会显示一个名为 il.gif 的 GIF 图像并赋予 ID 'gif'。随后是一些普通文本和一个 ID 为 'text' 的 span。在下面的 <script> 部分中，GIF 图像的拖动属性被禁用，span 文本被设置为不可选择。如果您尝试这两项操作中的任何一项，都会失败。但是，Internet Explorer 会允许您在从 span 外部开始选择操作后继续在 span 内部进行选择。您可以通过将整个文档设置为不可选择来绕过此错误，如下所示：

```
PreventAction(document.body, 'select', true)
```





然而，这意味着你的网页上任何内容都无法被选中。其他浏览器没有这个错误。

## 插件

```
function PreventAction(id, type, onoff)
{
    if (type == 'drag' || type == 'both')
    {
        if (onoff == true)
        {
            if (typeof o(id).ondragstart != UNDEF)
            o(id).ondragstart = function() { return false }
            else o(id).onmousedown = function() { return false }
        }
        else
        {
            if (typeof o(id).ondragstart != UNDEF)
            o(id).ondragstart = ''
        }
    }

    if (type == 'select' || type == 'both')
    {
        if (onoff == true)
        {
            if (typeof o(id).onselectstart != UNDEF)
            o(id).onselectstart = function() { return false }
            else if (typeof o(id).MozUserSelect != UNDEF)
            S(id).MozUserSelect = 'none'
            else o(id).onmousedown = function() { return false }
        }
        else
        {
            if (typeof o(id).onselectstart != UNDEF)
            o(id).onselectstart = ''
            else if (typeof S(id).MozUserSelect != UNDEF)
            S(id).MozUserSelect = 'text'
            else o(id).onmousedown = ''
        }
    }
}
```

## NoPx() 和 Px()

这些插件是简短但功能强大的函数，提供相反的功能。NoPx() 移除某些 CSS 属性附加的 'px' 后缀，而 Px() 将 'px' 后缀附加到属性上。图 3-9 展示了插件的使用情况。

图 3-9 这些插件使处理像素值更加容易。

![](img/faacab81da20861e0f8059a56e67dfa4_82_0.png)

### 关于插件

这些插件需要传入对象的属性。如果向 NoPx() 传递一个值，则返回的值将是去除任何 'px' 后缀后的值。如果调用 Px()，则返回的值是传递给插件的值与后缀 'px' 组合后的结果。这些插件在任何情况下都不会实际更改任何属性，因为值仅基于属性派生，由你按需使用。插件需要以下参数：

- value 要修改的属性

### 变量、数组和函数

| replace() | 用于替换字符串子部分的 JavaScript 函数 |

### 工作原理

NoPx() 函数使用 JavaScript replace() 函数替换传入字符串中出现的任何 'px'，然后返回结果，乘以 1 以确保其从字符串转换为数字。

Px() 函数将后缀 'px' 添加到传入的任何值，然后返回结果。

### 如何使用

NoPx() 函数非常简单，它所做的就是将传入的任何字符串中找到的子字符串 'px' 替换为空字符串。因此，它可以去除许多对象属性带有的尾部 'px' 后缀。例如，style.marginLeft 属性只是许多以 'px' 结尾的属性之一，因此以下调用将去除它：

```
value = NoPx(s.id.marginLeft)
```

在此示例中，由 id 引用的对象被传递给 S() 函数，该函数返回样式子对象。然后将 marginLeft 属性附加到此对象上，得到的字符串值（例如可能是 '10px'）被传递给 NoPx() 函数。在这种情况下，它将返回数字 10，然后赋值给变量 value。

Px() 函数执行相反的操作，将 'px' 后缀添加到值中。当你需要将 'px' 分配给需要知道你正在使用像素的对象属性时，这很有用。例如，style.width 属性可用于设置对象的宽度，但需要添加 'px'。为了省去你手动操作，可以改为进行以下调用：

```
S('id').left = Px(135)
```

此命令使用 S() 函数将由 id 引用的对象的宽度设置为 135 像素，因为 Px(135) 计算结果为字符串 '135px'。

以下是你可能使用这些插件的示例：

```
<div id='square'>I'm a square.</div>
<script>
window.onload = function()
{
S('square').width    = Px(100)
S('square').height   = Px(100)
S('square').backgroundColor = 'yellow'

alert("The value returned for the width of 'square' is: " +
S('square').width + '\nAfter using NoPx() this becomes ' +
NoPx(S('square').width))
}
</script>
```

HTML 部分包含一个带有文本的单个 div 元素。在 <script> 部分，div 被调整大小为宽 100 像素、高 100 像素，使用 Px() 函数创建这些值。背景也设置为黄色，以便你可以看到正方形。

之后，会调用 JavaScript alert() 函数，显示对象宽度样式属性的值（'100px'），并将该值传递给 NoPx() 函数后重新显示。这次显示的是数字 100。

### 插件

```
function NoPx(value)
{
return value.replace(/px/, '') * 1
}
```

```
function Px(value)
{
return value + 'px'
}
```

## X() 和 Y()

这一对相似函数返回对象相对于浏览器左侧或顶部的精确水平或垂直偏移量。插件名称如此简短是因为它们使用非常频繁，可以节省输入；这也使你的源代码更易于跟随。在图 3-10 中，你可以看到 div 的左侧和顶部边缘距离浏览器边缘 8 像素。

![](img/faacab81da20861e0f8059a56e67dfa4_84_0.png)

图 3-10 查找对象的绝对水平和垂直偏移量

### 关于插件

这些插件返回对象相对于浏览器窗口左侧或顶部的绝对水平或垂直偏移量。它们接受以下参数：

- **id** 要返回其偏移量的对象

### 变量、数组和函数

| obj | id 对象的局部对象副本 |
| --- | --- |
| offset | 用于保存水平或垂直偏移量的局部整数 |
| offsetParent | 父偏移对象 |
| offsetLeft | 对象的左偏移量 |
| offsetTop | 对象的顶部偏移量 |

### 工作原理

这些插件首先将 id 表示的对象复制到 obj 中，并将局部变量 offset 设置为对象的 offsetLeft 或 offsetTop 属性。这是对象相对于其父对象的偏移量。

然后，如果父对象也是子对象，if() 和 while() 语句会递归遍历所有父对象，依次将它们的偏移量添加到 offset 中，直到没有更多父对象为止。此时，offset 包含从浏览器窗口左侧或顶部边缘到对象左侧或顶部的绝对像素距离。然后返回该值。

### 如何使用

要使用这些插件，将对象的 ID 传递给它们，它们将返回其左侧或顶部边缘的绝对水平或绝对垂直位置（以像素为单位）。以下是说明其用法的代码：

```
<div id="square">I'm a square</div>

<script>
window.onload = function()
{
S('square').width   = Px(100)
S('square').height  = Px(100)
S('square').backgroundColor = 'yellow'
alert("The object 'square' is at position " +
X('square') + ', ' + Y('square'))
}
</script>
```

此示例与前一个示例类似，它创建了一个 ID 为 'square' 的正方形 div，但在此示例中，对象的绝对左侧和顶部偏移量由 alert() 语句返回，并调用 X() 和 Y()。

### 插件

```
function X(id)
{
var obj = O(id)
var offset = obj.offsetLeft

if (obj.offsetParent)
while (obj = obj.offsetParent)
offset += obj.offsetLeft

return offset
}
```

```
function Y(id)
{
var obj = O(id)
var offset = obj.offsetTop

if (obj.offsetParent)
while (obj = obj.offsetParent)
offset += obj.offsetTop

return offset
}
```

## W() 和 H()

除了需要知道对象的位置（如上一对插件所示），你通常还需要知道它们的宽度和高度，可以使用这些函数来确定。图 3-11 展示了使用这些插件来发现对象宽度和高度的情况。





![](img/faacab81da20861e0f8059a56e67dfa4_86_0.png)

图 3-11 确定对象的宽度和高度

## 关于插件

这些插件返回对象的精确宽度或高度，包括任何外边距和边框。它们需要以下参数：

- id 要返回尺寸的对象

### 变量、数组和函数

| offsetWidth | 对象的宽度 |
| offsetHeight | 对象的高度 |
| marginLeft | 对象的左外边距宽度 |
| marginRight | 对象的右边框宽度 |
| marginTop | 对象的顶外边距宽度 |
| marginBottom | 对象的底外边距宽度 |
| borderLeft | 对象的左边框宽度 |
| borderRight | 对象的右边框宽度 |
| borderTopWidth | 对象的顶边框宽度 |
| borderBottomWidth | 对象的底边框宽度 |
| border | 图像对象的 border 属性 |
| NoPx() | 用于删除 'px' 后缀的插件 |

### 工作原理

每个函数都会将影响对象宽度或高度的所有属性相加。要返回对象的宽度，将其 offsetWidth 与 marginLeft 和 marginRight 属性相加，如下所示：

```
var width = O(id).offsetWidth +
            NoPx(S(id).marginLeft) +
            NoPx(S(id).marginRight)
```

接下来，通过将 borderLeftWidth 和 borderRightWidth 属性的两个值相加来检查它们，以获得总和。如果结果大于 0，则将该金额放入变量 bord 中。以下是该代码部分：

```
var bord = NoPx(S(id).borderLeftWidth) +
           NoPx(S(id).borderRightWidth);
```

接下来，如果对象的 border 样式属性覆盖了图像的 border 属性（即使 border-image 属性保留其值），如果 bord 有值，则从要返回的值中减去该值。如果没有值，则从要返回的值中减去对象的图像 border 属性值乘以二（一次用于左边框，一次用于右边框）。这是因为 offsetWidth 属性已包含任何边框的宽度，因此将其移除以仅返回对象及其外边距的宽度。以下是该部分的代码：

```
if (bord > 0) width -= bord
else if (O(id).border) width -= O(id).border * 2
return width
```

不会返回对象的填充宽度，因为没有插件需要知道这个值。

要返回对象的高度，H() 插件使用相同的过程，涉及的属性为 offsetHeight、marginTop、marginBottom、borderTopWidth、borderBottomWidth 和 border。

无论哪种情况，都会返回计算出的值。

> 注意 如果将两个垂直相邻的框（也许是为了指定包含 div 的高度）的 H() 高度相加，如果存在外边距，则计算出的高度将大于浏览器实际用于将两个框上下渲染在一起的高度，这是因为垂直外边距合并，其中仅使用两个外边距中最大的一个。

### 如何使用它们

要使用这些插件，请将需要尺寸的对象的 ID 传递给它们。以下是一些展示如何使用它们的代码：

```
<div id='square'>I'm a square</div>
```

```
<script>
window.onload = function()
{
S('square').width = Px(100)
S('square').height = Px(100)
S('square').backgroundColor = 'yellow'
alert("The object 'square' is " +
W('square') + ' by ' + H('square') + ' pixels.')
}
</script>
```

此示例与之前的示例相当相似，名为 'square' 的 div 在 HTML 部分中创建。此处的区别在于 alert() 函数使用 W() 和 H() 插件显示对象的宽度和高度。

注意 你可能会发现，这里使用了所有 S()、W()、H() 和 NoPx() 插件，这很有趣。你已经可以看到这些插件是如何结合在一起，使你的编程变得轻松得多。如果没有之前的函数作为基础，这些插件可能会大两三倍，但这样一来它们只需使用少量字符，例如 W('obj')。当你深入本书后，还会有更强大的函数可供使用，从头编写这些函数可能需要几十行，甚至上百行代码。

### 插件

```
function W(id)
{
   var width  = O(id).offsetWidth +
                NoPx(S(id).marginLeft) +
                NoPx(S(id).marginRight)

   var bord   = NoPx(S(id).borderLeftWidth) +
                NoPx(S(id).borderRightWidth)

   if (bord > 0)   width -= bord
   else if (O(id).border) width -= O(id).border * 2

   return width
}

function H(id)
{
   var height = O(id).offsetHeight +
                NoPx(S(id).marginTop) +
                NoPx(S(id).marginBottom)

   var bord   = NoPx(S(id).borderTopWidth) +
                NoPx(S(id).borderBottomWidth)

   if (bord > 0)   height -= bord
   else if (O(id).border) height -= O(id).border * 2

   return height
}
```

## Html()

因为你经常需要向对象的 innerHTML 属性写入内容，我编写了这个简单的插件，以保持代码简短并提高其可读性，如图 3-12 所示。

图 3-12
此插件使读取和写入对象的 HTML 内容变得轻松。

![](img/faacab81da20861e0f8059a56e67dfa4_89_0.png)

### 关于插件

此插件返回其传递的对象的 innerHTML 属性。你可以使用它来读取或写入此属性。读取值时只需要第一个参数，但写入值时需要两个参数：

- id 要访问的具有 innerHTML 属性的对象的 ID
- value 要分配给 innerHTML 属性的值

### 变量、数组和函数

| innerHTML | 包含对象 HTML 文本的属性 |

### 工作原理

要读取值，插件使用 o() 插件来引用 id 中的对象并返回其 innerHTML 属性。要写入值，你将第二个参数 value 传递给插件。如果代码注意到已传递该参数，则将 id 的 innerHTML 属性更改为 value。无论哪种情况，都会返回 innerHTML 属性的值。

### 如何使用它

你可以使用此函数读取或写入支持该属性的对象的 innerHTML 属性。要写入它，你可以使用类似这样的语句：

```
Html('mydiv', 'This is some new text')
```

要从属性读取，你可以使用类似这样的语句：

```
var contents = Html('mydiv')
```

以下是一些使用几个 alert() 调用的代码，以便你可以看到使用插件前后的效果：

```
<div id='heading'><h1>This is a heading</h1></div>
```

```
<script>
window.onload = function()
{
    alert(Html('heading'))
    Html('heading', '<h2>This is a subheading</h2>')
    alert(Html('heading'))
}
</script>
```

第一部分 HTML 创建了一个带有 <h1> 标题的 div。然后 <script> 部分立即通过调用 Html() 弹出一个警告框显示此值。之后，对象的 innerHTML 属性值再次使用 Html() 更改为子标题，然后第二次调用 JavaScript alert() 函数使用 Html() 函数重新显示该属性——此时你将看到内容已更改。

### 插件

```
function Html(id, value)
{
    if (typeof value == UNDEF)
        O(id).innerHTML = value
    return O(id).innerHTML
}
```

## SaveState()

在更改对象的属性后，有时你可能希望将其恢复到原始状态。此插件允许你备份对象的所有最重要的样式属性。图 3-13 显示了在测试 SaveState() 插件之前，正在用一些值准备一个 div。

### 关于插件

此插件备份对象的几个最重要的样式属性，以便在需要时稍后检索。它采用以下参数：

- id 要备份其属性的对象

图 3-13 创建一个用于测试保存和恢复状态的 div

![](img/faacab81da20861e0f8059a56e67dfa4_90_0.png)





## 变量、数组和函数

| left | 对象的 style.left 属性 |
| --- | --- |
| top | 对象的 style.top 属性 |
| visibility | 对象的 style.visibility 属性 |
| color | 对象的 style.color 属性 |
| backgroundColor | 对象的 style.backgroundColor 属性 |
| display | 对象的 style.display 属性 |
| opacity | 对象的 style.opacity 属性 |
| MozOpacity | 对象的 style.MozOpacity 属性 |
| KhtmlOpacity | 对象的 style.KhtmlOpacity 属性 |
| filter | 对象的 style.filter 属性 |
| zIndex | 对象的 style.zIndex 属性 |

## 工作原理

这是一个非常简单的插件，为每个属性创建备份属性。每个新备份属性名称以字符串“Save_”开头，并以原始属性名称结尾。您可能不知道的是 MozOpacity，它是 Mozilla 基础浏览器（如 Firefox）使用的 opacity 属性，以及 KhtmlOpacity，它是旧版 Apple Safari 浏览器使用的属性。

## 使用方法

要为对象创建一组备份属性，请将其 ID 传递给 SaveState() 插件，如下所示：

```
SaveState('myobject')
```

以下代码展示了对对象进行一些样式设置，然后保存其状态：

```
<div id='mydiv'>Example Text</div>
<script>
window.onload = function(){
S('mydiv').width = Px(200)
S('mydiv').height = Px(100)
S('mydiv').backgroundColor = 'green'
S('mydiv').color = 'white'
S('mydiv').position = 'absolute'
SaveState('mydiv')
}
</script>
```

这将创建一个绿色的、200乘100像素的矩形，带有白色文本，其位置为绝对（因此对象可移动）。在下一个插件中，您将看到如果更改这些值并恢复保存的状态会发生什么。

## 插件

```
function SaveState(id)
{
	O(id).Save_left = S(id).left
	O(id).Save_top = S(id).top
	O(id).Save_visibility = S(id).visibility
	O(id).Save_color = S(id).color
	O(id).Save_backgroundColor = S(id).backgroundColor
	O(id).Save_display = S(id).display
	O(id).Save_opacity = S(id).opacity
	O(id).Save_MozOpacity = S(id).MozOpacity
	O(id).Save_KhtmlOpacity = S(id).KhtmlOpacity
	O(id).Save_filter = S(id).filter
	O(id).Save_zIndex = S(id).zIndex
}
```

## RestoreState()

这是 SaveState() 的配套插件。它将把对象的主要样式设置恢复到保存时的状态。图 3-14 显示，之前插件中创建的 div 已被修改；其颜色不同，并且已移动到右侧。一个警告框已弹出，让您在调用 RestoreState() 插件将 div 恢复到原始状态之前先查看此情况。

## 关于插件

此插件恢复使用 SaveState() 插件保存的样式属性。它接受以下参数：

- id 要恢复其样式属性的对象

图 3-14 SaveState() 和 RestoreState() 插件在操作中

![](img/faacab81da20861e0f8059a56e67dfa4_92_0.png)

## 变量、数组和函数

| left | 对象的 style.left 属性 |
| --- | --- |
| top | 对象的 style.top 属性 |
| visibility | 对象的 style.visibility 属性 |
| color | 对象的 style.color 属性 |
| backgroundColor | 对象的 style.backgroundColor 属性 |
| display | 对象的 style.display 属性 |
| opacity | 对象的 style.opacity 属性 |
| MozOpacity | 对象的 style.MozOpacity 属性 |
| KhtmlOpacity | 对象的 style.KhtmlOpacity 属性 |
| filter | 对象的 style.filter 属性 |
| zIndex | 对象的 style.zIndex 属性 |

## 工作原理

此插件通过检索保存在以字符串 'Save_' 开头的属性中的值并将其恢复，来反转 SaveState() 插件的操作。如果有任何其他需要保存和恢复的属性，将其添加到这些函数中非常容易。

## 使用方法

使用它，只需将已保存状态的对象的 ID 传递给此插件，如下所示：

```
RestoreState('myobject')
```

以下示例扩展了之前的插件，既创建一个 div，然后对其进行两次更改：第一次是修改其中一些样式属性，第二次是通过调用 RestoreState() 将其改回。在两次更改之间，会调用 JavaScript alert() 函数，让您在继续之前有机会查看屏幕：

```
<div id="mydiv">Example Text</div>
<script>
window.onload = function(){
    S('mydiv').width    = Px(200)
    S('mydiv').height   = Px(100)
    S('mydiv').backgroundColor = 'green'
    S('mydiv').color    = 'white'
    S('mydiv').position = 'absolute'

    SaveState('mydiv')
}

alert('Click OK to see some changes')
$('mydiv').backgroundColor = 'blue'
$('mydiv').color     = 'yellow'
$('mydiv').left      = Px(100)

alert('Click OK to see them change back again')

RestoreState('mydiv')
</script>
```

如果在浏览器中输入此示例，div 将最初显示为绿色背景上的白色文本，
然后变为蓝色背景上的黄色文本并向右移动，最后通过单次调用 RestoreState() 返回其
原始颜色和位置。

## 插件

```
function RestoreState(id)
{
    S(id).left           = O(id).Save_left
    S(id).top            = O(id).Save_top
    S(id).visibility     = O(id).Save_visibility
    S(id).color          = O(id).Save_color
    S(id).backgroundColor = O(id).Save_backgroundColor
    S(id).display        = O(id).Save_display
    S(id).opacity        = O(id).Save_opacity
    S(id).MozOpacity     = O(id).Save_MozOpacity
    S(id).KhtmlOpacity   = O(id).Save_KhtmlOpacity
    S(id).filter         = O(id).Save_filter
    S(id).zIndex         = O(id).Save_zIndex
}
```

## InsVars()

在 JavaScript 中，当您想要创建一个还包含不同变量值的文本字符串时，必须不断关闭字符串，然后使用加号后跟变量名，再跟另一个加号，然后重新打开字符串——并且必须为每个变量都这样做。但是，此插件让您可以轻松地将变量值插入到任何字符串中。图 3-15 显示了以这种方式插入三个值。

## 关于插件

此插件至少需要两个参数。第一个是用于插入各种值的字符串，第二个、第三个等等，是要插入的值，如下所示：

- string 要插入值的字符串
- value1 要插入到 string 中的值
- value2 同 value1（以此类推）

图 3-15 此插件使将值插入字符串变得容易。

![](img/faacab81da20861e0f8059a56e67dfa4_95_0.png)

## 变量、数组和函数

| tmp | 包含要处理的字符串的局部变量 |
| --- | --- |
| arguments | 传递给插件的参数数组 |
| replace() | JavaScript 函数，用于替换字符串中的子字符串 |
| RegExp() | JavaScript 函数，用于创建正则表达式 |

## 工作原理

此插件利用了一个方便的事实：JavaScript 会向每个被调用的函数传递一个数组。这个数组称为 arguments，其每个元素都是传递给函数的值之一。

因此，第一个元素被提取并放入 tmp，一个局部变量。这是要进行变量替换的字符串，如下所示：

```
var tmp = arguments[0]
```

然后使用 for() 循环遍历每个剩余元素。如果字符串 tmp 中存在值为 '#1' 的子字符串，则将第一个值插入到其位置。'#2'、'#3' 以及任何数量的类似子字符串也是如此，每个都将被替换为传递给插件的值队列中的下一个值，如下所示：

```
tmp = tmp.replace(new RegExp('#' + j, 'g'), arguments[j])
```

为了允许将一个值插入到字符串中的多个位置，通过使用 RegExp() 对象创建一个带有值 'g' 的新正则表达式来启用全局替换，以指示全局搜索和/或替换。

最后，返回修改后的 tmp 字符串。

## 使用方法

要使用 InsVars() 将值插入字符串，请按以下方式调用它：

```
string = InsVars('The product of #1 and #2 is #3', 6, 7, 6 * 7)
```



此语句将值“6和7的乘积是42”赋给字符串。你只需记住使用与要插入的值相同数量的#标记即可。

### 插件

```
function InsVars()
{
    var tmp = arguments[0]
    for (var j = 1 ; j < arguments.length ; ++j)
        tmp = tmp.replace(new RegExp('^#' + j, 'g'), arguments[j])
    return tmp
}
```

## 16 StrRepeat()

与许多其他语言不同，JavaScript并未自带从重复子字符串创建新字符串的函数。因此，这里提供一个插件来完成这项工作，如图3-16所示，其中欢呼声重复了三次。

### 关于插件

此插件基于字符串和数字创建重复字符串。它接受以下参数：

- **str** 要重复的字符串
- **num** 重复字符串的次数

### 变量、数组和函数

| tmp | 用于在组装过程中存储字符串的局部字符串变量 |
| --- | --- |
| j | 用于循环的局部整数变量 |

![](img/faacab81da20861e0f8059a56e67dfa4_96_0.png)

### 工作原理

该插件使用for()循环组装由num份str组成的最终字符串，然后返回新字符串。

### 使用方法

要使用此函数，请传入一个字符串和一个数字，如下所示：

```
string = 'Three cheers for the winner. ' +
StrRepeat( 'Hip, Hip Hooray', 3)
alert(string)
```

此代码将重复的欢呼声放入字符串中，然后通过调用JavaScript alert()函数将其显示出来。

### 插件

```
function StrRepeat(str, num)
{
var tmp = ''
for (var j = 0; j < num; ++j)
tmp += str
return tmp
}
```

## HexDec()

本章最后两个插件涉及处理十六进制数字，在JavaScript中（尤其是管理颜色时）你需要经常这样做。此插件将十六进制数字转换为十进制，如图3-17所示。

图3-17 将数字从十六进制转换为十进制

![](img/faacab81da20861e0f8059a56e67dfa4_97_0.png)

### 关于插件

此插件要求传入一个十六进制字符串，然后以十进制形式返回该数字。它需要以下参数：

- n 包含十六进制数字的字符串

### 变量、数组和函数

| parseInt() | JavaScript函数，用于将字符串转换为数字 |

### 工作原理

此插件使用JavaScript函数parseInt()将十六进制字符串转换为十进制数字。之所以这样做，是因为传给它的第二个参数是16。例如，如果第二个数字是8，它会尝试从八进制数字转换，以此类推。

### 使用方法

向HexDec()函数传入任何包含十六进制数字的字符串，它将返回十进制数字，如下所示：

```
alert("The hexadecimal number FFFF in decimal is " +
HexDec("FFFF"));
```

在此示例中，十六进制数字FFFF被转换为十进制的65,535，结果通过调用JavaScript alert()函数显示出来。

### 插件

```
function HexDec(n)
{
    return(parseInt(n, 16))
}
```

## 插件 18 DecHex()

图3-18 将数字从十进制转换为十六进制

![](img/faacab81da20861e0f8059a56e67dfa4_98_0.png)

### 关于插件

此插件要求传入一个十进制数字，然后以十六进制字符串的形式返回该数字。它需要以下参数：

- n 要转换为十六进制的十进制数字

### 变量、数组和函数

| toString() | JavaScript函数，用于将数字转换为字符串 |
| --- | --- |

### 工作原理

此插件使用两个合并为单个语句的代码段。第一个段如下所示：

```
n < 16 ? '0' : ''
```

这被称为三元表达式，其中n < 16是初始测试。?符号表示，如果测试结果为真，则应返回?后面紧跟的值。否则，应返回:后面的值。在此示例中，这意味着n小于16的值将返回字符串'0'，而n为16及以上的值将返回''。

这样做的原因是，此插件大多会被希望为设置颜色创建颜色三元组的代码使用。这些三元组由三组两个十六进制字符组成，例如：FF0088、112233、CCCCCC，等等。

每个都代表红色、绿色和蓝色的十六进制FF（十进制256）个色阶。例如，FF0088表示给定颜色的强度值应为十六进制的FF红、00绿和88蓝。因此，回到颜色段，如果n小于16，它将变成十六进制中的单个数字（0到F之间的数字），在这种情况下，会添加一个前导0将其填充为所需的两位数。

在用0填充数字（如有必要）后，数字n将被传递到带有参数16的JavaScript toString()函数，如下面的代码段所示：

```
n.toString(16)
```

这告诉它将数字转换为基数16，即十六进制。然后将两个段的结果连接并返回。当你将这两段代码放在一起时，它们看起来如下：

```
return (n < 16 ? '0' : '') + n.toString(16)
```

### 使用方法

要将十进制数字转换为十六进制，请将其传递给DecHex()插件，如下所示：

```
alert('The decimal number 173 in hexadecimal is ' + DecHex(173))
```

此语句显示的值为'ad'，在用作颜色的一部分时，这是JavaScript可接受的十六进制数字，因此通常无需将其转换为大写或添加任何前缀。

至此，你的基本JavaScript工具包基础知识已介绍完毕，出于必要，这也是本书中最长的章节之一。在下一章中，我们将开始添加插件以提供位置和定位功能，然后乐趣才真正开始。

### 插件

```
function DecHex(n)
{
    return (n < 16 ? '0' : '') + n.toString(16)
}
```

此页故意留空

# 第4章

## 位置和尺寸

上一章专注于提供核心功能的基本子集。本章也是如此，但现在集合中有足够多的插件，我们还可以开始创建一些有趣的效果，包括调整对象大小和重新定位对象。

## ResizeWidth()

在创建动态网页时，你通常需要更改对象的尺寸。你可能会通过放大某个部分来强调它，你可能允许用户重新排列页面内容，或者你可能希望打开表单或灯箱等元素，等等。

使用此插件，你可以调整任何具有width属性的对象的宽度，例如图4-1所示的示例div，其宽度已调整为300像素。

### 关于插件

此插件更改对象的宽度。它需要以下参数：

- **id** 对象的ID或对象本身。你也可以传递对象和/或对象ID的数组。
- **width** 对象的新宽度。如果id是数组，则所有引用的对象都将设置为此宽度。

### 变量、数组和函数

| 变量 | 描述 |
| --- | --- |
| j | 局部整数循环变量 |
| overflow | 对象的style.overflow属性 |
| width | 对象的style.width属性 |
| HID | 值为'hidden'的全局字符串变量 |
| Px() | 用于添加后缀'px'的插件 |

### 工作原理

此插件还提供O()和S()插件的多功能性，你可以传递对象的ID或对象本身，甚至可以传递ID和/或对象的数组以同时更改它们。

![](img/faacab81da20861e0f8059a56e67dfa4_103_0.png)

图4-1 调整对象的宽度





它通过利用 S() 插件已经设置为处理对象 ID、对象或对象和/或对象 ID 数组这一事实来实现这一点。因此，所需的就是调用 S() 两次；一次是将对象或对象数组的 style.overflow 属性设置为 'hidden'，然后是将 style.width 属性设置为 width 中的值。

变量 HID 是由 Initialize() 插件创建的全局变量，其值为 'hidden'。对象的 style.overflow 属性被设置为该值，以允许对象既可以缩小也可以放大，并且在缩小时，原本会溢出的文本会被简单地忽略。

### 如何使用

使用此插件，传入一个对象和一个宽度，如下所示：

```
ResizeWidth('mydiv', 200)
```

或者你可以传入一个对象数组，如下所示：

```
ids = Array('objone', 'objtwo', 'objthree')
ResizeWidth(ids, 480)
```

下面是一个你可以尝试的示例，它将 div 的宽度重置为 300 像素。它还会更改文本和背景颜色，以便你可以看到变化：

```
<div id='example'>Example div</div>

<script>
window.onload = function()
{
    S('example').backgroundColor = 'blue'
    S('example').color = 'yellow'
    ResizeWidth('example', 300)
}
</script>
```

### 插件

```
function ResizeWidth(id, width)
{
    S(id, 'overflow', HID)
    S(id, 'width', Px(width))
}
```

## ResizeHeight()

与你可能需要调整对象宽度的方式相同，这里有一个用于调整其高度的插件。图 4-2 显示了前一个插件中创建的 div，现在其高度已增加到 100 像素。

![](img/faacab81da20861e0f8059a56e67dfa4_105_0.png)

图 4-2 调整对象的高度

### 关于插件

此插件更改对象的高度。它需要以下参数：

- **id** 对象的 ID 或对象本身。你也可以传入对象和/或对象 ID 的数组。
- **height** 对象的新高度。如果 id 是数组，则所有引用的对象都将设置为该高度。

### 变量、数组和函数

| j | 局部整数循环变量 |
|---|---|
| overflow | 对象的 style.overflow 属性 |
| height | 对象的 style.height 属性 |
| HID | 值为 'hidden' 的全局字符串变量 |
| Px() | 用于添加后缀 'px' 的插件 |

### 工作原理

这是 ResizeWidth() 的配套插件，其工作方式与前一个插件完全相同，唯一的区别在于修改的是对象的 style.height 属性而不是 style.width。

与 ResizeWidth() 一样，你可以传入对象 ID 或对象，也可以传入 ID 和/或对象的数组。有关此插件工作原理的更多详细信息，请参阅 ResizeWidth() 插件。

### 如何使用

使用此插件，传入一个对象和一个高度，如下所示：

```
ResizeHeight('mydiv', 100)
```

或者你可以传入一个对象数组，如下所示：

```
ids = Array('objone', 'objtwo', 'objthree')
ResizeHeight(ids, 240)
```

下面是一个你可以尝试的示例，它通过将 div 的大小调整为 100 像素高度来修改前一个插件中的示例：

```
<div id='example'>Example div</div>

<script>
window.onload = function()
{
    S('example').backgroundColor = 'blue'
    S('example').color = 'yellow'
    ResizeWidth('example', 300)
    ResizeHeight('example', 100)
}
</script>
```

### 插件

```
function ResizeHeight(id, height)
{
    S(id, 'overflow', HID)
    S(id, 'height', Px(height))
}
```

## 插件 21 Resize()

这个简单的插件将前两个插件合并为一个函数，以节省输入并使你的代码更紧凑。使用它，你可以更改对象或对象数组的宽度和高度，如图 4-3 所示。

![](img/faacab81da20861e0f8059a56e67dfa4_106_0.png)

图 4-3 调整对象的宽度和高度

### 关于插件

此插件更改对象的宽度和高度。它需要以下参数：

- id: 对象的 ID 或对象本身。你也可以传入对象和/或对象 ID 的数组。
- width: 对象的新宽度。如果 id 是数组，则所有引用的对象都将设置为该宽度。
- height: 对象的新高度。如果 id 是数组，则所有引用的对象都将设置为该高度。

### 变量、数组和函数

| ResizeWidth() | 用于更改对象宽度的插件 |
|---|---|
| ResizeHeight() | 用于更改对象高度的插件 |

### 工作原理

此插件只是先调用 ResizeWidth()，然后再调用 ResizeHeight()。

### 如何使用

使用此插件，传入一个对象以及宽度和高度，如下所示：

```
Resize('mydiv', 100, 100)
```

或者你可以传入一个对象数组，如下所示：

```
ids = Array('obj1', 'obj2', 'obj3')
Resize(ids, 128, 128)
```

下面是一个你可以尝试的示例，它进一步改进了前一个插件中的示例，只需一次调用即可调整对象的宽度和高度：

```
<div id='example'>Example div</div>

<script>
window.onload = function() {
    S('example').backgroundColor = 'red'
    S('example').color = 'white'
    Resize('example', 100, 100)
}
</script>
```

### 插件

```
function Resize(id, width, height)
{
    ResizeWidth(id, width)
    ResizeHeight(id, height)
}
```

## Position()

此插件设置对象的 CSS `style.position` 属性。当你希望控制对象相对于其父位置的偏移，甚至将其完全移动到任何绝对位置时，这很有用。图 4-4 显示了一个 div，它相对于其先前的位置水平偏移了 100 像素。

### 关于插件

此插件设置对象的 CSS `style.position` 属性。它需要以下参数：

- id 一个对象、一个对象 ID，或一个对象和/或对象 ID 的数组
- type 要分配的 `style.position` 属性的类型，可选 ‘absolute’、‘fixed’、‘relative’、‘static’ 或 ‘inherit’。你也可以使用较短的全局变量（由 `Initialize()` 插件创建）ABS、FIX、REL、STA 和 INH。

### 变量、数组和函数

| position | 对象的 `style.position` 属性 |
|---|---|

### 工作原理

此函数使用 `S()` 函数的功能，该函数接受对象、对象 ID，甚至对象和/或对象 ID 的数组。因此，它只是将 `id` 和 `type` 中的值直接传递给 `S()` 插件。

### 如何使用

使用此插件设置对象的 `style.position` 属性，请进行如下调用：

```
Position('myobject', ABS)
```

![](img/faacab81da20861e0f8059a56e67dfa4_108_0.png)

图 4-4 此插件使对象可以移动。

例如，要将对象更改为 ‘absolute’ 位置（使用由 Initialize() 插件创建的较短全局变量 ABS），然后移动它，你可以使用如下代码：

```
<div id='moveme'>Move Me!</div>

<script>
window.onload = function(){
    S('moveme').backgroundColor = 'red'
    S('moveme').color = 'white'
    Position('moveme', REL)
    S('moveme').left = Px(100)
}
</script>
```

此示例创建一个名为 ‘moveme’ 的 div，然后将其设置为红色背景上的白色文本，接着调用 Position() 插件为其赋予 ‘relative’ 位置。最后，使用 Px() 插件将其 style.left 属性设置为 100，这使其相对于父对象水平偏移 100 像素。

> **注意** 除了使用 ‘absolute’ 和 ‘relative’ 样式位置的 div 之间位置变化的差异外，你还需要考虑这样一个事实：具有 ‘absolute’ 样式位置的 div 会自动缩小以适应其内容，而具有 ‘relative’ 样式位置的 div 则会保留其先前的宽度，默认情况下该宽度延伸至其包含对象的右侧边缘。如果你改用 span，它将始终缩小以适应其内容，无论其位于何处或如何定位。

### 插件

```
function Position(id, type)
{
    S(id, 'position', type)
}
```

## 插件 23 GoTo()

如果对象已从页面中“释放”，例如通过使用前一个插件 Position()，那么你可以通过更改其 style.left 和 style.top 属性将其移动到另一个位置，而此插件通过提供一个单一函数来完成此操作，使其更快速、更轻松。在图 4-5 中，一个 div 已向右移动了 200 像素，向下移动了 25 像素。




![](img/faacab81da20861e0f8059a56e67dfa4_110_0.png)

图 4-5 GoTo() 插件将对象移动。

### 关于插件

此插件将对象（如果可移动）移动到新位置。它接受以下参数：

- **id** 一个对象、对象 ID，或对象和/或对象 ID 的数组
- **x** 水平偏移量，从父对象的左边缘算起，对象应移动到的位置（如果对象的 `style.position` 属性为 'fixed' 或 'absolute'，则从浏览器边缘算起）
- **y** 垂直偏移量，从父对象的顶边缘算起，对象应移动到的位置（如果对象的 `style.position` 属性为 'fixed' 或 'absolute'，则从浏览器顶部算起）

### 变量、数组和函数

| left | 对象的 `style.left` 属性 |
| top | 对象的 `style.top` 属性 |
| Px() | 用于添加后缀 'px' 的插件 |

### 工作原理

此插件同样利用 `$()` 插件管理对象和/或对象 ID 数组、单个对象或对象 ID 的功能。它仅进行两次调用：一次是将对象的 `style.left` 属性设置为 x 的值并附加后缀 'px'（符合 CSS 规则所要求），另一次则是使用 y 的值对 `style.top` 属性做同样的操作。

### 使用方法

要使用此插件，请先确保对象可移动，方法是先发出类似以下的命令（使用包含字符串 'relative' 的全局变量 REL）：

```
Position('advertdiv', REL);
```

以下示例为 div 设置 'absolute' 位置（使用全局变量 ABS），然后将其移动：

```
<div id="moveme">Move Me!</div>
<script>
window.onload = function()
{
S('moveme').backgroundColor = 'green'
S('moveme').color = 'cyan'
Position('moveme', ABS)
GoTo('moveme', 200, 25)
}
</script>
```

### 插件

```
function GoTo(id, x, y)
{
S(id, 'left', Px(x))
S(id, 'top', Px(y))
}
```

## 插件 24 Locate()

此插件将 Position() 和 GoTo() 插件合并为一个非常实用的单一插件，在首次设置网页上的对象时尤其有用。借助它，您可以同时设置对象的 style.position 属性及其水平和垂直偏移量。图 4-6 显示此插件将具有 'absolute' 位置的对象移动到位置 100,40。

### 关于插件

此插件设置对象的 style.position 属性以及其水平和垂直偏移量。它需要以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组
- type 要分配的 style.position 属性类型，可选 'absolute'、'fixed'、'relative'、'static' 或 'inherit'（或全局变量 ABS、FIX、REL、STA 和 INH）
- x 水平偏移量，从父对象的左边缘算起（对于 'fixed' 对象则从浏览器左边缘算起），对象应移动到的位置（如果对象的 style.position 属性为 'fixed' 或 'absolute'，则从浏览器边缘算起）
- y 垂直偏移量，从父对象的顶边缘算起（对于 'fixed' 对象则从浏览器顶部算起），对象应移动到的位置（如果对象的 style.position 属性为 'fixed' 或 'absolute'，则从浏览器顶部算起）

![](img/faacab81da20861e0f8059a56e67dfa4_111_0.png)

### 变量、数组和函数

| Position() | 用于设置对象 style.position 属性的插件 |
|---|---|
| GoTo() | 用于将对象移动到新位置的插件 |

### 工作原理

此插件借用了 Position() 和 GoTo() 插件的功能，这两个插件都允许访问对象、对象 ID 或对象和/或对象 ID 的数组。因此，它只需依次调用每个插件，根据需要传递参数 id、style、x 和 y。

### 使用方法

要使用此插件设置对象的 style.position 属性并将其移动到正确位置，您可以使用类似以下的代码：

```
<div id='moveme'>Move Me</div>

<script>
window.onload = function()
{
    S('moveme').backgroundColor = 'orange',
    S('moveme').color = 'black',
    Locate('moveme', ABS, 100, 40)
}
</script>
```

从前面的示例可以看出，Locate() 插件只需一次调用即可提供广泛的功能。

> 注意 absolute 位置属性始终相对于第一个 position 不为 static 的父元素。relative 位置相对于其包含对象，而 fixed 属性相对于浏览器边框。

### 插件

```
function Locate(id, type, x, y)
{
    Position(id, type)
    GoTo(id, x, y)
}
```

## GetWindowWidth()

需要知道浏览器窗口宽度的原因有很多，最明显的是为了确定在动态生成的网站中可以在哪里显示哪些对象。此插件提供确切信息，如图 4-7 的警告框所示。它还会考虑可能减少可用宽度的任何滚动条。

### 关于插件

此函数将以最接近的像素告诉您浏览器窗口的宽度。它不需要任何参数，并以整数形式返回宽度。

### 变量、数组和函数

| 变量 | 描述 |
|---|---|
| de | document.documentElement 的局部对象副本 |
| BROWSER | 包含浏览器名称的全局变量 |
| barwidth | 如果存在垂直滚动条，则设置的局部整数变量 |
| scrollHeight | de.scrollHeight 属性 |
| clientHeight | de.clientHeight 属性 |
| innerWidth | window.innerWidth 属性 |
| clientWidth | de.clientWidth 和 document.body.clientWidth 属性 |

### 工作原理

此插件首先将 document.documentElement 对象复制到 de 中，以提供一个更短的名称，从而减少要输入的代码量。接下来，如果根据全局变量 BROWSER 的值确定浏览器不是 Internet Explorer，则当 de.scrollHeight 的值大于 de.clientHeight 的值时，将局部整数变量 barwidth 设置为 17。

![](img/faacab81da20861e0f8059a56e67dfa4_113_0.png)

图 4-7 确定浏览器窗口的可用宽度

当底部下方有更多可滚动的网页时，de.scrollHeight 的值会更大。在这种情况下，会出现滚动条，因此 barwidth 被赋值为 17，即所有浏览器中滚动条的默认宽度。然后从完整窗口宽度中减去该值并返回结果。

否则，如果浏览器是 Internet Explorer（这种情况很常见），代码只需返回 de.clientWidth 或 document.body.clientWidth 中有值的那个（允许严格模式或怪异模式）。该值已考虑任何滚动条，因此不需要进一步的代码。

### 使用方法

要使用此插件，只需调用它并使用返回的值，如以下示例所示，该示例将返回值传递给 alert() 语句以显示它：

```
<script>
window.onload = function()
{
	alert("This browser has a window width of: " + GetWindowWidth())
}
</script>
```

### 插件

```
function GetWindowWidth()
{
	var de = document.documentElement

	if (BROWSER != 'IE')
	{
		var barwidth = de.scrollHeight > de.clientHeight ? 17 : 0
		return window.innerWidth - barwidth
	}

	return de.clientWidth || document.body.clientWidth
}
```

## GetWindowHeight()

这是 GetWindowWidth() 的配套插件。它返回浏览器窗口的高度，并考虑任何滚动条。在图 4-8 中，此插件已确定该浏览器可用区域的高度为 124 像素。

### 关于插件

此插件不接受任何参数，并返回当前窗口的可用高度，并考虑任何滚动条。

![](img/faacab81da20861e0f8059a56e67dfa4_115_0.png)

图 4-8 确定当前浏览器窗口的可用高度

### 变量、数组和函数

| 变量 | 描述 |
|---|---|
| de | document.documentElement 的局部对象副本 |
| BROWSER | 包含浏览器名称的全局变量 |
| barwidth | 如果存在垂直滚动条，则设置的局部整数变量 |
| scrollWidth | de.scrollWidth 属性 |
| clientWidth | de.clientWidth 属性 |
| innerHeight | window.innerHeight 属性 |
| clientHeight | de.clientHeight 和 document.body.clientHeight 属性 |

### 工作原理

此插件的工作方式与 GetWindowWidth() 几乎相同，只是它返回当前浏览器窗口的可用高度，并考虑任何滚动条。有关详细信息，请参阅 GetWindowWidth()。

### 使用方法

要使用此插件，只需调用它并使用返回的值，如以下示例所示，该示例将返回值传递给 alert() 语句以显示它：

```
<script>
window.onload = function()
{
    alert('This browser has a window height of: ' + GetWindowHeight())
}
</script>
```

以下插件很好地展示了此插件和之前的插件 GetWindowWidth() 多么实用。





## 插件

```
function GetWindowHeight()
{
 var de = document.documentElement
 if (BROWSER == 'IE')
 {
 var barwidth = de.scrollWidth > de.clientWidth ? 17 : 0
 return window.innerHeight - barwidth
 }
 return de.clientHeight || document.body.clientHeight
}
```

## GoToEdge()

这些插件正在逐步整合，以至于现在构建一个可将一个或多个对象移动到浏览器边缘的插件变得很容易，而这正是本插件所做的：它允许您将对象移动到浏览器的顶部、左侧、右侧或底部边缘，如图 4-9 所示。

### 关于插件

本插件将一个或多个对象定位在浏览器窗口的四个边缘之一。它需要以下参数：

- **id** 一个对象、对象 ID，或对象或对象 ID 的数组
- **where** 对象或对象应移动到的边缘，可选 'top'、'bottom'、'left' 或 'right'
- **percent** 距离浏览器左侧或顶部的距离，取决于 where 的值

![](img/faacab81da20861e0f8059a56e67dfa4_116_0.png)

图 4-9 将 GIF 图像附加到浏览器的不同边缘

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部整数 |
|---|---|
| width | 包含浏览器宽度（减去 id 的宽度）的局部变量 |
| height | 包含浏览器高度（减去 id 的高度）的局部变量 |
| amount | 包含 percent 作为百分比的局部变量 |
| TP, BM, LT and RT | 值为 'top'、'bottom'、'left' 和 'right' 的全局变量 |
| GetWindowWidth() | 返回浏览器宽度的插件 |
| GetWindowHeight() | 返回浏览器高度的插件 |
| W() | 返回对象宽度的插件 |
| H() | 返回对象高度的插件 |
| GoTo() | 将对象移动到新位置的插件 |

### 工作原理

与许多其他插件一样，本插件支持传递对象、对象 ID，或对象和/或对象 ID 的数组。这由初始的 `if()` 部分管理，该部分使用 `instanceof` 运算符确定 id 是否为数组。如果是，则数组的每个元素连同 where 和 percent 的值递归传递给同一函数。所有元素处理完毕后，函数返回。

在为三个局部变量 width、height 和 amount 赋值后，这些值表示浏览器窗口中剩余的宽度和高度（在考虑对象的宽度和高度之后）。这是通过使用 GetWindowWidth() 和 GetWindowHeight() 插件获取浏览器窗口的宽度和高度，然后分别从中减去对象的宽度和高度来完成的，具体由对 W() 和 H() 的调用确定。

变量 amount 设置为 percent / 100，以便可用作乘数。例如，如果 percent 的值为 40，则将其除以 100 会赋予其 0.40 的值，之后可将其乘以任意数字，将其缩减为原值的 40%。在此例中，乘数决定对象沿边缘出现的位置。

接下来，switch() 语句测试 where 的四个允许参数值，即 'top'、'bottom'、'left' 或 'right'。使用 TP、BM、LT 和 RT 的简写全局变量等效值来替代这些值，以使代码更简洁、更清晰。break 命令结束 switch() 语句的每个子部分，最后一个除外，因为程序流程无论如何都会继续执行下一行。

根据 where 中传递的四个值中的哪一个，将局部变量 x 和 y 设置为将 id 中的对象与指定边缘对齐。对象还将按照 percent 的值，在沿（或向下）0 到 100% 的位置之间显示。最后，调用 GoTo() 将对象移动到新位置。

本插件有许多用途；其中一个特别用途是停靠栏，类似于 Apple OS X 操作系统屏幕底部使用的停靠栏，带有一行或一列可展开和折叠的图标。插件 66，DockBar() 为任何网页提供了此功能。

### 使用方法

要使用本插件，请传递一个对象以及显示位置的详细信息，如下例所示，该示例显示四个不同的图标，每个边缘一个：

```
<img id='i1' src='i1.gif' />
<img id='i2' src='i2.gif' />
<img id='i3' src='i3.gif' />
<img id='i4' src='i4.gif' />
```

```
<script>
window.onload = function()
{
    ids = Array('i1', 'i2', 'i3', 'i4')
    Position(ids, FIX)
    GoToEdge('i1', TP, 50)
    GoToEdge('i2', BM, 10)
    GoToEdge('i3', LT, 33)
    GoToEdge('i4', RT, 66)
}
</script>
```

在 HTML 的第一部分中，加载了四个 GIF 图像，每个都赋予不同的 ID。然后，在 `<script>` 部分，数组 ids 被填充这些 ID，以便随后的 `Position()` 命令可将它们全部设置为 `style.position` 的 'fixed'。这意味着即使浏览器页面滚动，它们也会保持在放置的位置。

最后，通过四次不同的 `GoToEdge()` 调用将每个图像附加到不同的边缘。顶部图像向内 50%，底部图像向内 10%，左侧图像向下 35%，右侧图像向下 66%。

> 注意 与本书的所有示例一样，您可以从配套网站 pluginjavascript.com 下载本插件及所有相关内容（例如使用的图像）。

### 插件

```
function GoToEdge(id, where, percent)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            GoToEdge(id[j], where, percent)
        return
    }

    var width = GetWindowWidth() - W(id)
    var height = GetWindowHeight() - H(id)
    var amount = percent / 100

    switch(where)
    {
        case TP: var x = width * amount
        var y = 0
        break
        case BM:
            var x = width * amount
            var y = height
            break
        case LT:
            var x = 0
            var y = height * amount
            break
        case RT:
            var x = width
            var y = height * amount
    }
    GoTo(id, x, y)
}
```

## 28 Center(X)

另一个非常有用的功能是居中对象，这正是本插件所做的。通过使用浏览器宽度和对象宽度，它将对象水平移动到浏览器的正中央。图 4-10 显示了使用本插件水平居中的 div。

### 关于插件

本插件在水平轴上居中对象（或对象）。它需要以下参数：

- **id** 一个对象、对象 ID，或对象或对象 ID 的数组

![](img/faacab81da20861e0f8059a56e67dfa4_119_0.png)

图 4-10 水平居中 div

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部整数变量 |
|---|---|
| left | 对象的 style.left 属性 |
| SCROLL_X | 包含浏览器水平滚动像素数的全局变量 |
| GetWindowWidth() | 浏览器窗口的可用宽度（考虑任何滚动条） |
| W() | 获取对象宽度的插件 |
| Px() | 添加 'px' 后缀的插件 |

### 工作原理

本插件允许对象和/或对象 ID 的数组，以及单个对象或对象 ID。它通过使用 `instanceof` 运算符来判断 `id` 是否为数组，如果是，则使用局部变量 `j` 作为索引遍历数组，并用单个元素值递归调用自身。完成后，`if ()` 代码部分返回。

在插件的第二部分中，`S()` 插件将对象的 style.left 属性设置为正确值（通过调用 `Px()`）以添加 'px' 后缀，从而水平居中对象。

正确值通过查找窗口宽度（如果有滚动条则减去 17），再减去 `id` 的宽度来确定。然后将此值除以 2。例如，如果窗口宽 600 像素，对象宽 100 像素（且没有滚动条），则该值由 600 减去 100 得出，等于 500；将此数字除以 2 得到最终结果 250。因此，从左侧偏移 250 像素，将正好是 600 像素宽浏览器中 100 像素宽对象的位置。如果有滚动条，则值变为 583 - 100 / 2，等于 241.5。`Math.round()` 调用处理小数结果，在此例中向上取整为 242。

如果浏览器未滚动，则只需上述计算。但是，由于水平偏移是从文档的左边缘（而非窗口）计算的，如果发生了水平滚动，对象将显示在居中左侧，偏移量等于滚动量。因此，将全局变量 `SCROLL_X` 添加到计算值中，以便将对象准确放置在窗口左侧和右侧边缘之间。

### 使用方法

要居中对象，只要它可被移动，只需按以下方式调用 `CenterX()`，这将创建一个简单的 div 然后将其居中：

```html
<div id="test" style="position:absolute; ...">Test div</div>
<script>
window.onload = function()
{
    Locate("test", ABS, 20, 20)
    Resize("test", 100, 100)
    S("test").border = "solid " + Px(1)
    CenterX("test")
}
</script>
```





`&nbsp;` 实体用于将文本与边框分开，否则文本会与边框重叠。`Locate()` 调用使用全局变量 `ABS` 作为快捷方式，将 `test` div 设置为 `absolute` 位置。它还将 div 定位到 20,20 处。然后 `Resize()` 调用将 div 变成 100×100 像素的正方形。在此示例中，与其使用颜色使 div 易于查看，不如通过调用 `S()` 为 div 添加实线边框。最后，调用 `CenterX()` 使 div 水平居中。

## 插件

```
function CenterX(id)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
        CenterX(id[j])
    }
    return
}
S(id).left = Px(Math.round((GetWindowWidth() - W(id)) / 2 + SCROLL_X)
```

## CenterY()

这是 `CenterX()` 的配套插件，可让您垂直居中对象。图 4-11 显示了使用此插件居中的 div。

### 关于插件

此插件沿垂直轴居中对象（或多个对象）。它需要以下参数：

- id 对象、对象 ID，或对象或对象 ID 的数组

![](img/faacab81da20861e0f8059a56e67dfa4_121_0.png)

图 4-11 垂直居中 div

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部整数变量 |
| --- | --- |
| top | 对象的 style.top 属性 |
| SCROLL_Y | 全局变量，包含浏览器垂直滚动的像素数 |
| GetWindowHeight() | 浏览器窗口的可用高度（考虑滚动条） |
| H() | 获取对象高度的插件 |
| Px() | 添加后缀 'px' 的插件 |

### 工作原理

此插件与 CenterX() 几乎相同，只是对象沿其垂直轴居中。有关详细信息，请参阅 CenterX() 部分。

### 使用方法

使用此插件垂直居中对象时，您可以使用如下代码：

```
<div id="test"&nbsp;Test </div><div>
<script>
window.onload = function(){
    Locate("test", ABS, 20, 20)
    Resize("test", 100, 100)
    S("test").border = 'solid ' + Px(1)
    CenterY("test")
}
</script>
```

此示例在 HTML 部分创建一个 div，然后在 <script> 部分，使用 Locate() 命令和全局变量 ABS 将对象的 style.position 属性设置为 'absolute'。它还将对象移动到位置 20,20。

然后使用 Resize() 将 div 调整为宽度和高度均为 100。之后，为其添加单像素边框使其突出，最后一行调用 CenterY() 插件将其垂直居中。

### 插件

```
function CenterY(id)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            CenterY(id[j])
        return
    }
    S(id).top = Px(Math.round((GetWindowHeight() - H(id)) / 2 + SCROLL_Y)
}
```

## Center()

通常情况下，当您居中对象时，通常希望同时在水平和垂直方向上居中，因此此插件将前两个插件合并为一个函数，如图 4-12 所示。

### 关于插件

此插件沿对象的垂直轴和水平轴居中对象（或多个对象）。它需要以下参数：

- id 参数；对象 ID，或对象或对象 ID 的数组

### 变量、数组和函数

| 函数 | 描述 |
|---|---|
| CenterX() | 水平居中对象的插件 |
| CenterY() | 垂直居中对象的插件 |

### 工作原理

由于 CenterX() 和 CenterY() 插件都已编写为接受可以是对象和/或对象 ID 的数组、单个对象或对象 ID 的参数，因此此插件需要做的工作很少，它只是依次调用每个插件，将 id（无论是否为数组）传递给每个插件。

![](img/faacab81da20861e0f8059a56e67dfa4_123_0.png)

图 4-12 水平和垂直居中 div

### 使用方法

要在水平和垂直方向上完全居中对象，可以使用如下代码：

```
<div id='test'>Test div</div>
<script>
window.onload = function()
{
    Locate('test', ABS, 20, 20)
    Resize('test', 100, 100)
    S('test').border = 'solid ' + Px(1)
    Center('test')
}
</script>
```

此示例与前两个示例非常相似，只是在末尾调用 Center() 插件以完全居中 div。

这就介绍完了本章的插件，我们即将开始真正大显身手，因为在下一章中，我们将开始使对象不可见，然后让它们重新出现，平滑地淡入淡出，甚至更多。在此过程中，我将向您展示如何将这些效果用于实际。

### 插件

```
function Center(id)
{
    CenterX(id)
    CenterY(id)
}
```

# 第 5 章

## 可见性

您在网站上看到的许多最令人印象深刻的效果也是最简单的。例如，一张图片平滑淡入淡出到另一张图片，通常比其他擦除或溶解转换更美丽。同样，即时显示或隐藏对象，如果做得好，也是干净利落、赏心悦目的。

本章重点介绍这类效果，范围从设置对象的可见性（或不可见性）到对象淡入淡出、对象之间淡入淡出等等。本章的插件还提供了许多后续插件所需的基本功能——尤其是第 8 章中的菜单和导航插件。

## Invisible()

为了循序渐进地进入本章，我们将从几个简短实用的插件开始，这些插件是每个 JavaScript 程序员工具箱中都需要的。第一个是 Invisible()，它使对象从网页上消失，但其占用的空间保持不变，这与隐藏对象不同（隐藏对象会塌陷并导致周围元素占据其空间，有关该效果请参见插件 40，Hide()）。

图 5-1 显示了一个带有文本“Now you see me...”的 span，后面跟着一些不在 div 中的纯文本，内容为“and soon you won’t”。已弹出一个警告窗口，让您在调用 Invisible() 之前先看到这些元素。图 5-2 显示了单击警告后发生的情况：span 中的阴影文本不可见，但其他文本片段保持原位，表明 span 仍然存在，只是不可见。

### 关于插件

此插件使对象不可见，同时保留对象的位置和尺寸。它需要以下参数：

- id 对象、对象 ID，或对象和/或对象 ID 的数组

### 变量、数组和函数

| visibility | 对象（或多个对象）的 style.visibility 属性 |
|---|---|
| HID | 值为 'hidden' 的全局变量 |

![](img/faacab81da20861e0f8059a56e67dfa4_127_0.png)

图 5-1。阴影区域是一个 span，单击警告时将消失。

![](img/faacab81da20861e0f8059a56e67dfa4_128_0.png)

图 5-2 单击警告后，阴影 span 变得不可见。

### 工作原理

此插件以一种方式调用 S() 插件，使您可以向其传递对象和/或对象 ID 的数组、单个对象或对象 ID。然后将对象（或多个对象）的 style.visibility 属性设置为全局变量 HID 中的值，即 'hidden'。

### 使用方法

要使用此插件，请传递要使其不可见的对象或多个对象。以下示例展示了一种可能的用法：

```
<span id="ghost">Now you see me...</span> and soon you won't
<script>
window.onload = function()
{
S("ghost").backgroundColor = 'lightblue'
Resize("ghost", 128, 32)
alert("Click OK to see the object disappear")
Invisible("ghost")
}
</script>
```

此示例首先在 HTML 部分创建一个 span 并为其添加一些文本。随后是 span 中未包含的更多文本。然后，在 <script> 部分，将 span 的背景颜色设置为浅蓝色并调整大小以使其突出。

接下来，会弹出一个警告，让您有机会在调用 Invisible() 插件之前查看初始显示。单击警告的“确定”按钮后，将进行调用，span 的内容变得不可见。

**提示** 当您希望在隐藏对象时保持布局不变时，应优先使用此插件，而不是插件 40，Hide()。插件 31 保留对象的尺寸，而插件 40 会完全折叠对象，导致周围元素移入并占据新空出的空间。





### 插件

```
function Invisible(id)
{
 S(id, 'visibility', HID)
}
```

## Visible()

这是 Invisible() 的配套插件。它可以使先前不可见的对象重新可见。图 5-3 扩展了前一个插件中的示例。现在，当警告消息的确定按钮被点击时，不可见的文本将重新出现，浏览器将再次看起来像图 5-1 一样（但没有警告窗口）。

### 关于插件

此插件在对象被设为不可见后使其重新可见。它需要以下参数：

- id 对象 ID，或对象和/或对象 ID 的数组

### 变量、数组和函数

| visibility | 对象的 style.visibility 属性 |
|---|---|
| VIS | 值为 'visible' 的全局变量 |

### 工作原理

此插件以一种方式调用 S() 插件，使您可以向其传递对象和/或对象 ID 的数组、单个对象或对象 ID。然后将对象（或对象）的 style.visibility 属性设置为全局变量 VIS 的值，即 'visible'。

![](img/faacab81da20861e0f8059a56e67dfa4_129_0.png)

图 5-3 点击确定后，隐藏的文本重新出现。

### 使用方法

要使不可见的对象重新出现，只需将它们传递给此插件。以下示例扩展了前一个插件示例，以使隐藏的 span 重新出现：

```
<span id="ghost">Now you see me...</span> and soon you won't

<script>
window.onload = function()
{
    $("ghost").backgroundColor = 'lightblue'
    Resize("ghost", 128, 32)
    alert("Click OK to see the object disappear")
    Invisible("ghost")
    alert("Click OK to see the object reappear")
    Visible("ghost")
}
</script>
```

此示例中只有最后两行代码是新的：一个警告，以便您可以验证 span 已被设为不可见，以及在点击确定后执行的对 Visible() 的调用，它使对象重新出现。

### 插件

```
function Visible(id)
{
    S(id, 'visibility', VIS)
}
```

## VisibilityToggle()

此插件反转对象的可见性。如果它是可见的，则变为不可见；如果它是不可见的，则变为可见。在图 5-4 中，每次点击按钮时，右侧的文本都会在可见和不可见之间切换。

![](img/faacab81da20861e0f8059a56e67dfa4_130_0.png)

图 5-4 将插件附加到按钮的单击事件

### 关于插件

每次调用此插件时，传递给它的对象或对象都会将其可见性更改为相反状态。它需要以下参数：

- id 对象、对象 ID，或对象和/或对象 ID 的数组

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部整数 |
|---|---|
| visibility | 对象的 style.visibility 属性 |
| HID | 值为 'hidden' 的全局变量 |
| VIS | 值为 'visible' 的全局变量 |

### 工作原理

此插件使用许多其他插件采用的递归技巧来处理对象和/或对象 ID 的数组，以及单个对象和对象 ID。它通过使用 instanceof 运算符来测试 id 是否为数组来实现这一点。如果是，则使用局部变量 j 在 for() 循环中遍历数组，为数组的每个元素单独递归调用函数本身。完成后，函数返回。

如果 id 不是数组，则调用 S() 插件，并传入对象 style.visibility 属性的反向值。这是通过以下三元表达式以及两个全局变量 HID 和 VIS 实现的，它们分别代表字符串 'hidden' 和 'visible'：

```
S(id).visibility = (S(id).visibility == HID) ? VIS : HID
```

用大白话说，这条语句相当于“如果对象的 style.visibility 属性的当前值是 'hidden'，则返回值 'visible'；否则返回值 'hidden'。”第一个等号之后和问号之前的所有内容都是测试。紧随其后的值是测试结果为真时要返回的值，最后一个值是测试结果为假时要返回的值。

所有这些的效果是将可见性属性的相反状态应用到对象上。

### 使用方法

您可以直接在 JavaScript 中调用此插件，如下所示：

```
VisibilityToggle('myobject')
```

或者，您可以传递对象数组，如下所示：

```
ids = Array('firstobj', 'secondobj', 'thirdobj')
VisibilityToggle(ids)
```

或者，您可以将调用包含在 HTML 语句中，如下面两行 HTML 所示，它们会导致名为 'toggle' 的 span 中的文本在每次点击按钮时在可见和不可见之间切换（您也可以将其附加到 onmouseover 或其他事件）：

```
<input type="submit" value="Click Me"
onclick="VisibilityToggle('toggle')" />
<span id="toggle">Toggling Text</span>
```

您将在许多其他插件中以各种方式看到此插件的使用。

> **注意** 从 HTML 调用此插件说明了为什么几乎所有这些插件都允许您传递对象或对象 ID 的主要原因。在前面的示例中，'toggle' 的对象 ID 被传递给插件，但也可以传递对象 this（它是一个对象，而不是对象的 ID），从而告诉插件嵌入调用的 HTML 对象是要操作的对象。这就是实现鼠标悬停效果和其他类似效果的方式——您将在下一个插件以及第 8 章“菜单和导航”中了解更多相关内容。

### 插件

```
function VisibilityToggle(id)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
VisibilityToggle(id[j])
return
}
S(id).visibility = S(id).visibility == HID ? VIS : HID
}
```

## Opacity()

能够将对象从可见切换到不可见固然很好，但有时您需要对对象的可见性进行更精细的控制。在 JavaScript 中，这被称为其对应的术语：不透明度。使用此插件，您可以将任何对象的不透明度设置为 0% 到 100% 之间的值（完全透明或不可见，到完全不透明，后面什么也看不见）。

图 5-5 显示了使用默认不透明度 100% 显示的三个按钮。在图 5-6 中，每个按钮都被点击以将其值分别更改为 25%、50% 或 75%。

### 关于插件

此插件将提供的不透明度设置应用于传递给它的对象或对象。它需要以下参数：

- **id** 对象；对象 ID，或对象和/或对象 ID 的数组
- **percent** 要应用于对象或对象的不透明度量，从 0%（完全透明）到 100%（完全不透明）。

![](img/faacab81da20861e0f8059a56e67dfa4_133_0.png)

图 5-5 默认不透明度为 100% 的三个按钮对象

### 变量、数组和函数

| opacity | 大多数浏览器使用的 style.opacity 属性 |
| --- | --- |
| MozOpacity | Mozilla 浏览器（如 Firefox）使用的 opacity 属性版本 |
| KhtmlOpacity | 旧版 Apple Safari 浏览器使用的 opacity 属性版本 |
| filter | 用于实现 Microsoft 版本的 opacity 属性（以及许多其他属性） |

### 工作原理

此插件依次进行四次不同的调用，因为各种浏览器对不透明度的处理方式不同。幸运的是，这些方法之间没有冲突，因此不需要大量的 if...then...else 代码。

大多数浏览器（如 Opera、Google Chrome 和较新版本的 Apple Safari）的第一行代码如下：

```
$(id, 'opacity', percent / 100)
```

![](img/faacab81da20861e0f8059a56e67dfa4_133_1.png)

图 5-6 点击后，按钮的不透明度分别为 25%、50% 和 75%。

这只是将 percent 中的值除以 100，并将其应用到 id 的 style.opacity 属性上。当然，如果 id 是数组，则其所有元素都将更新该属性。

但是，Mozilla 浏览器（如 Firefox）有自己的属性来实现此功能，因此以下代码行通过更改 style.MozOpacity 属性为它们执行等效操作。同样，第三行适用于使用旧渲染引擎（在引入 Webkit 之前）的 Safari 浏览器，因此需要更改 style.KhtmlOpacity 属性。

最后，Microsoft 选择了一种更复杂的方法，并将不透明度作为其非标准筛选器和过渡功能组的一部分。对象的 filter 属性按以下方式设置（例如，设置为 25% 时）：

```
S(id).filter = 'alpha(opacity = 25)'
```

但是，因为您需要考虑 id 可能是数组的事实，因此进行了以下版本的调用，同时将属性和设置值也传递给 S() 插件：

```
S(id, 'filter', 'alpha(opacity = 25)')
```

此外，而不是数值，必须将字符串分配给 filter 属性，这需要构建。因此，为了将 percent 中的值放入字符串，使用了以下代码（使用第 3 章中的 InsVars() 插件）：

```
S(id, 'filter', InsVars("alpha(opacity = '#1')", percent))
```

### 使用方法

要更改对象的不透明度，只需将其连同对象或其 ID（或对象和/或对象 ID 的数组）一起传递即可。您可以使用如下 JavaScript 命令：

```
Opacity('fadeddiv', 64)
```

或者，您可以将调用嵌入 HTML 中，如下示例所示，该示例创建三个可点击的按钮：

```
<center>Click the buttons</center>
<input type='submit' value='25 percent' onclick='Opacity(this, 25)' />
<input type='submit' value='50 percent' onclick='Opacity(this, 50)' />
<input type='submit' value='75 percent' onclick='Opacity(this, 75)' />
```

点击时，不同的按钮将按分配的量更改其不透明度（分别为 25%、50% 或 75%）。请注意，这些 HTML 元素都没有分配 ID，因为关键字 this 已传递给 Opacity() 插件，从而利用了此插件（如大多数插件一样）接受对象 ID 或对象的事实。this 关键字直接将调用对象传递给函数，这就是为什么不需要 ID 名称的原因。





## 插件

```javascript
function Opacity(id, percent) {
 S(id, 'opacity', percent / 100)
 S(id, 'MozOpacity', percent / 100)
 S(id, 'KhtmlOpacity', percent / 100)
 S(id, 'filter', 'alpha(opacity = ' + percent + ')')
}
```

## Fade()

该插件充分利用了前一个插件 `opacity()`，使得对象的透明度能够随时间平滑变化。在图 5-7 中，两张图片的 ID 已附加到鼠标事件上，以便它们能够淡入淡出。

### 关于插件

该插件在设定的毫秒数内，将对象的透明度从一个值渐变到另一个值（无论是增加还是减少）。它需要以下参数：

- **id** 一个对象、对象 ID，或对象和/或对象 ID 的数组
- **start** 透明度的起始级别
- **end** 透明度的最终级别
- **msecs** 淡入淡出应花费的毫秒数
- **interruptible** 如果设置了此选项，对象的淡入淡出可以被中断，并替换为同一对象上的新淡入淡出；否则，淡入淡出将继续直到完成。
- **cb** 当其他插件需要在当前函数执行完毕后调用第二个函数时，有时会传递此参数。其值只是一个包含要调用的函数名的字符串变量。由于它通常不是用户可传递的值，除非以不同方式使用，否则我将不再在参数列表中提及 `cb`。

![](img/faacab81da20861e0f8059a56e67dfa4_135_0.png)

图 5-7 左侧图片正缓慢淡入背景。

## 变量、数组和函数

| 变量/函数 | 描述 |
|---|---|
| j | 如果 id 是数组，用于对其进行索引的局部变量 |
| stepval | 用于计算每帧动画中应改变的透明度量的局部变量 |
| INTERVAL | 默认值为 30 的全局变量——即每次中断调用之间的毫秒数 |
| FA_Flag | id 的属性，如果正在进行淡入淡出，则设置为 true，否则为 false |
| FA_Start | id 的属性，赋值为 start |
| FA_End | id 的属性，赋值为 end |
| FA_Level | id 的属性，包含当前透明度级别 |
| FA_Step | id 的属性，包含每步应改变的透明度量 |
| FA_Int | id 的属性，包含传递给 interruptible 参数的值 |
| Fadeout | id 的属性，由 FadeToggle() 插件使用：如果已淡出，则为 true；如果已淡入，则为 false |
| FA_IID | id 的属性，包含 setInterval() 返回的值——此值由 clearInterval() 用于关闭附加到 id 的 DoFade() 中断 |
| DoFade() | 插件子程序，每隔 INTERVAL 毫秒调用一次，直到淡入淡出完成或被中断——该函数在每次调用时更新 id 的透明度 |
| Opacity() | 用于更改对象或对象数组透明度的插件 |
| Math.abs() | 函数，用于从可能为正或负的数字中返回绝对正值 |
| Math.max() | 函数，用于返回两个值中的较大值 |
| Math.min() | 函数，用于返回两个值中的较小值 |
| setInterval() | 函数，用于启动对另一个函数的定期中断调用 |
| clearInterval() | 函数，用于停止由 setInterval() 启动的中断 |

### 工作原理

这是本书中第一个相当实质性的插件。代码近 50 行，并不算短，但请不要望而却步；代码逻辑简单直接，你之前已经见过它的许多部分。如果你能理清这个插件，就能理解其他所有插件。

该函数通过使用中断在固定间隔调用一个函数，每次改变对象透明度少量来工作（这也是本书中所有过渡和动画插件的工作原理）。为此，插件分为两部分。第一部分准备所有变量并启动中断，第二部分接收中断调用并执行渐进式透明度更改。

让我们从代码的第一个 if() 部分开始。这里没有什么不寻常的；它只是如果 id 是数组，则递归地将 id 传回同一个函数，以一次处理一个元素：

```
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
Fade(id[j], start, end, msecs, interruptible, CB)
return
}
```

之后，像这样创建局部变量 stepval：

```
var stepval = Math.abs(start - end) / (msecs / INTERVAL)
```

其值通过计算起始和结束透明度值之间的差值得到；也就是说，它用一个减去另一个，然后将结果传递给 Math.abs() 函数。这给出了一个表示差值的正整数，如下所示：

```
Math.abs(start - end)
```

然后，将淡入淡出应花费的时间（以毫秒为单位，存储在变量 msecs 中）除以 INTERVAL，即过渡中每帧之间的毫秒数（默认值为 30）。其代码是简单的除法：

```
(msecs / INTERVAL)
```

然后将第一个值（起始和结束的差值）除以第二个值（时间），并将结果赋给变量 stepval。

### 特定案例

让我们假设 start 的值为 0，end 的值为 100，msecs 的值为 1000，来看看这个计算结果是多少。这给出了以下公式：

```
Math.abs(0 - 100) / (1000 / 30)
```

计算结果为 100 / (1000 / 30)，答案是值 3。就代码而言，这意味着如果以下三点成立：

- 1. 中断将每 30 毫秒发生一次，
- 2. 你希望动画持续 1000 毫秒，
- 3. 共有 100 个透明度级别。

那么每个透明度级别之间的距离应为 3。换句话说，要在 1 秒内平滑地从 0 淡入淡出到 100，将有 33.33 个步骤，每个步骤相隔 3 个透明度级别。

### 标准公式

前面的公式就是本书中几乎所有动画和过渡的工作原理。它们获取你提供的持续时间（以毫秒为单位），将其除以间隔（通常为 30 毫秒），最后将动画起点和终点之间的距离除以时间值，以找出动画每步需要移动的量，如下面的语句所示：

```
var stepval = Math.abs(start - end) / (msecs / INTERVAL)
```

### 如果淡入淡出正在进行中

该插件的设计允许你强制其运行至完成，或允许其被中断（但仅限于同一对象上的另一次 Fade() 调用）。这样，你可以提供 onmouseover 和 onmouseout 例程，如果在过渡完成前再次移动鼠标，它们会中断当前操作。这样，如果移开鼠标，部分淡入淡出的对象可以再次淡回其起点。

或者，有时你可能需要在屏幕上显示不间断的动画，甚至将几个动画串联起来。你可以通过将 interruptible 参数设置为 true（允许中断）或 false（不允许中断）来选择。如果你愿意，也可以使用 1 和 0 表示这些值。

下一部分代码通过查看 id 的 FA_Flag 属性来处理此问题。这是赋予 id 的新属性，仅在淡入淡出进行中时才为 true。

> **注意** 直接向对象分配新属性是本书中贯穿始终的一种技术。这是一种非常方便的方法，用于利用 JavaScript 的一些面向对象特性。

下一部分代码检查是否已有淡入淡出正在进行中。如果是，代码会检查 id 的 FA_Int 属性是否已设置（以查看是否允许中断）。如果没有设置，函数会立即退出，因为它不能被中断。否则，会调用 clearInterval() 函数来结束当前重复的中断，并将对象的新 FA_Start 属性设置为 FA_Level 中的当前值。

这会使新的淡入淡出仅从上一个（刚刚被取消）的淡入淡出停止的地方开始，这意味着新的淡入淡出将忽略传递的 start 值。这种覆盖确保两个过渡之间有非常平滑自然的衔接。以下代码执行此过程：

```
if (o(id).FA_Flag)
{
    if (o(id).FA_Int) return
    clearInterval(o(id).FA_IID)
    o(id).FA_Start = o(id).FA_Level
}
```

### 如果淡入淡出未在进行中

如果没有淡入淡出正在进行中，则将 id 的新属性 FA_Start 赋值为 start，以便其余代码可以使用此值来知道淡入淡出从哪里开始。





id 属性 FA_Level 也被设置为 start，因为这是用于在每次中断时跟踪不透明度级别的属性。这些语句放置在 else 片段中，如下所示：

```
else
{
    O(id).FA_Start = start
    O(id).FA_Level = start
}
```

## 剩余的赋值操作

在此插件设置部分的最后几行中，必须为 id 的几个其他新属性赋值，如下所示：

```
O(id).FA_Flag = true
O(id).FA_End = end
O(id).FA_Int = interruptible
```

第一行将对象的 FA_Flag 设置为 true，代码的其他部分使用此值来决定插件是否可以进入（或重新进入）。第二行将 end 值复制到新属性 FA_End 中，最后一行将 interruptible 的值赋给属性 FA_Int。

接下来，必须将更改不透明度的数值存储在 FA_Step 中。如果不透明度将增加，则为 stepval；如果将减少，则为 -stepval，如下行所示：

```
O(id).FA_Step = end > O(id).FA_Start ? stepval : -stepval
```

## 协助 FadeToggle() 插件

本章稍后将介绍的 FadeToggle() 插件，需要知道一个对象是淡入还是淡出。为了提供此信息，id 的下一个新属性 Fadeout 被设置为：如果对象正在淡出，则为 true；如果正在淡入，则为 false，如下所示：

```
O(id).Fadeout = end < O(id).FA_Start ? true : false
```

## 启动中断

插件设置部分的最后一行以如下方式设置重复中断：

```
O(id).FA_IID = setInterval(DoFade, INTERVAL)
```

该语句启动一个重复中断，每隔 INTERVAL 毫秒调用一次 DoFade() 子函数。调用 setInterval() 返回的值被保存在新的 id 属性 FA_IID 中，因为在需要取消中断时稍后会用到它。

## DoFade() 子函数

此函数是 `Fade()` 的子函数，称为私有方法或私有函数。此类函数共享父函数的所有局部变量，因此无需将其作为参数传递，并且由于它们只能由父函数使用，因此不会污染命名空间。

这使它们非常适合用作中断或事件驱动函数，这正是我在本插件中所做的。每隔 `INTERVAL` 毫秒（默认 30 毫秒），JavaScript 就会调用 `DoFade()`。它的主要工作只有一项：稍微改变 `id` 的不透明度。以下是更改该值的代码行：

```
O(id).FA_Level += O(id).FA_Step
```

这只是将 `id` 的 `FA_Step` 属性值添加到其 `FA_Level` 属性中。如果 `FA_Step` 为正，则相应地相加；如果为负，则相减（例如 100 + -3 等于 97，因为第一个 + 被忽略）。

## 如果已达到最终不透明度

得出这个新值后，是时候检查它是否是所需的最终值，如果是，动画是否已完成。执行此操作的代码略显冗长：

```
if (O(id).FA_Level >= Math.max(O(id).FA_Start, O(id).FA_End) ||
    O(id).FA_Level <= Math.min(O(id).FA_Start, O(id).FA_End))
```

基本上，它检查当前不透明度值（在 `FA_Level` 中）是否已达到最终所需值（在 `FA_End` 中）。如果它等于或大于（或在递减的情况下小于）最终值，则执行以下代码片段：

```
O(id).FA_Level = O(id).FA_End
O(id).FA_Flag = false
clearInterval(O(id).FA_IID)
```

在此部分中，`FA_Level` 的值被设置为 `FA_End` 中的确切值。必须执行此操作，因为 `FA_Level` 通常会有小数值，并且几乎总是需要一帧最终动画来确保达到正确的最终不透明度级别。

之后，`id` 的 `FA_Flag` 属性被设置为 false 以指示淡入淡出已完成。紧接着使用保存在 `FA_IID` 属性中的值调用 `clearInterval()`。这将取消任何进一步的中断。

## CB 参数

此 `if()` 部分中的最后一条语句如下：

```
if (typeof CB != UNDEF) eval(CB)
```

它检查传递在 `CB` 中的参数（如果有），并使用 `eval()` 函数对其进行求值。这种过程称为 _回调_，并由链式插件使用。简而言之，既然此插件已运行完成，此调用允许可能链接在其后的任何插件开始执行。但是，只有当参数 `CB` 有值时才会发生这种情况。

通常在希望插件执行完毕后运行第二个函数时传递此参数；只需将要调用的函数作为字符串，以最终参数的形式传递给原生支持回调的插件即可。

> 注意 第 7 章将更详细地介绍回调和链式调用，但我在此处放置此简要描述，是因为这是第一个支持回调的插件。

## 更改不透明度

此子函数做的最后一件事是调用 Opacity() 插件来设置当前不透明度值，代码行如下：

```
Opacity(id, O(id).FA_Level)
```

如果已调用 clearInterval()，则到此结束；否则，INTERVAL 毫秒后 DoFade() 将再次被调用，并计算并传递一个略有不同的 FA_Level 值给 Opacity() 插件，直到过渡完成。

> 注意 我们花了很多时间讲解这个特定的插件，因为大多数其他动画和过渡插件的工作方式类似。一旦你理解了这个插件，就更容易看出其他插件的工作原理。

## 使用方法

要使对象淡入淡出，可以使用如下命令：

```
Fade('object', 100, 0, 1000, 0)
```

这将在一秒钟内将对象从完全不透明淡出至完全透明。最后一个参数 0 防止淡入淡出被中断。

你还可以在 HTML 中嵌入对此插件的调用，如下所示：

```
<a href="http://abc.com" onmouseover="Fade('object', 75, 100, 500, 1)" onmouseout="Fade('object', 100, 75, 500, 1)">My Link</a>
```

如果链接之前被赋予了 75 的不透明度，那么每次鼠标移过时，链接都会在半秒钟内逐渐增加不透明度，使其变暗。当鼠标离开时，它会淡回 75% 的不透明度级别。

以下是一些你可以亲自尝试的示例代码（或从配套网站 plugingavascript.com 下载以确保你拥有图片）：

```
<center><br /> <img id='11' src='11.gif' /> <img id='12' src='12.gif' />
```

```
<script> window.onload = function()
{
    O('i1').onmouseover = function() { Fade('i1', 100, 0, 1000, 0) }
    O('i1').onmouseout = function() { Fade('i1', 0, 100, 1000, 0) }
    O('i2').onmouseover = function() { Fade('i2', 100, 0, 1000, 1) }
    O('i2').onmouseout = function() { Fade('i2', 0, 100, 1000, 1) }
}
</script>
```

HTML 部分设置了 ID 为 "i1" 和 "i2" 的两个图像。在 `<script>` 部分，为每个图像附加了 `onmouseover` 和 `onmouseout` 事件，以便当鼠标移过对象时对象会淡出，当鼠标离开时会再次淡入。为简洁起见，我在此处使用了内联匿名函数，而不是命名函数。

对第一个图像 "i1" 进行的 `Fade()` 调用将 interruptible 参数设置为 0，这意味着它们不能被中断，并且将始终运行至完成。第二个图像将 interruptible 参数设置为 1，允许中断。

## 可中断调用与不可中断调用的区别

尝试将鼠标移过这对图像，并观察会发生什么。你会看到，第二个图像在鼠标进入或离开时会平滑地淡入淡出，总是从被中断的淡入淡出的不透明度级别继续。

另一方面，第一个图像更难控制，因为你只能在完全不透明或完全透明状态下使其淡出或淡入；你无法在中途将其中断。这也意味着，如果在过渡完成前将鼠标从第一个图像移开，鼠标已经离开，因此直到你再次将鼠标移回并等待过渡完成，然后再次移出鼠标，才会有 `onmouseout` 事件触发。

当你尝试示例时，你就会明白我的意思，并且会清楚不可中断方法非常适合你希望始终完成的动画和过渡，而可中断方法最适合需要用户与鼠标交互的场景。

## 插件

```
function Fade(id, start, end, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            Fade(id[j], start, end, msecs, interruptible, CB)
        return
    }

    var stepval = Math.abs(start - end) / (msecs / INTERVAL)

    if (O(id).FA_Flag)
    {
        if (!O(id).FA_Int) return

        clearInterval(O(id).FA_IID)
        O(id).FA_Start = O(id).FA_Level
```



```javascript
else
{
    O(id).FA_Start = start
    O(id).FA_Level = start
}

O(id).FA_Flag = true
O(id).FA_End = end
O(id).FA_Int = interruptible
O(id).FA_Step = end > O(id).FA_Start ? stepval : -stepval
O(id).FA_OutEnd = end < O(id).FA_Start ? true : false
O(id).FA_ID = setInterval(DoFade, INTERVAL)
}
function DoFade()
{
    O(id).FA_Level += O(id).FA_Step

    if (O(id).FA_Level >= Math.max(O(id).FA_Start, O(id).FA_End) ||
        O(id).FA_Level <= Math.min(O(id).FA_Start, O(id).FA_End))
    {
        O(id).FA_Level = O(id).FA_End
        O(id).FA_Flag = false
        clearInterval(O(id).FA_ID)
        if (typeof CB != 'UNDEF') eval(CB)
    }
    Opacity(id, O(id).FA_Level)
}
```

## FadeOut()

该插件会将传入的任何对象或对象逐渐淡出。在图 5-8 中，每个图片上方都有一些文本，当鼠标悬停在其上时，会使下方的图片逐渐淡出。

![](img/faacab81da20861e0f8059a56e67dfa4_143_0.png)

图 5-8 右侧图片已被淡出。

### 关于该插件

该插件会在指定的一段时间内将对象逐渐淡出。它接受以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组
- msecs 过渡应花费的毫秒数
- interruptible 如果设置，则淡出可以被中断；否则不能

### 变量、数组和函数

| Fade() | 在两个不透明度级别之间淡出对象的插件 |
|---|---|

### 工作原理

该插件调用 Fade() 插件，但所需参数更少。由于 Fade() 的工作方式，该插件也接受对象、对象 ID，或对象和/或对象 ID 的数组。

### 使用方法

在希望对象被淡出的任何位置调用 FadeOut()。例如，这可以是 HTML 内的 onmouseover 或 onclick 事件，也可以是 JavaScript 代码段中的调用，如下例所示：

```
<center><br />
<span id="sp1"></span>
<span id="sp2">Mouseover 2</span></p>
<img id="i1" src="i1.gif" />
<img id="i2" src="i2.gif" />
```

```
<script>
window.onload = function()
{
O('sp1').onmouseover = function() { FadeOut('i1', 500, 1) }
O('sp2').onmouseover = function() { FadeOut('i2', 500, 1) }
}
</script>
```

此示例的 HTML 部分创建两个 span 来配合两个图片。<script> 部分随后将 onmouseover 事件附加到每个 span 上，以便当鼠标悬停在 span 文本上时，其下方的图片会逐渐淡出。

图片淡出后，你仍可将鼠标悬停在每个 span 上，图片会再次淡出。这看起来不太好，因为图片在淡出前会突然出现，但可以通过以下插件纠正。

### 插件

```
function FadeOut(id, msecs, interruptible, CB)
{
Fade(id, 100, 0, msecs, interruptible, CB)
}
```

## FadeIn()

该插件是 `Fade()` 插件的一个简单前端；它会将先前被淡出的对象逐渐淡入，如图 5-9 所示。

### 关于该插件

该插件会在指定的一段时间内使对象逐渐淡入。它接受以下参数：

- **id** 一个对象、对象 ID，或对象和/或对象 ID 的数组
- **msecs** 过渡应花费的毫秒数
- **interruptible** 如果设置，则淡入可以被中断；否则不能

### 变量、数组和函数

| Fade() | 在两个不透明度级别之间淡出对象的插件 |
|---|---|

### 工作原理

该插件调用 `Fade()` 插件，但所需参数更少。由于 `Fade()` 的工作方式，该插件也接受对象、对象 ID，或对象和/或对象 ID 的数组。

### 使用方法

你可以以与前一个插件大致相同的方式使用此插件：无论是在 HTML 内还是在 JavaScript 代码段中。以下示例是前一个示例的修改版本；当你将鼠标悬停在“鼠标悬停 1”和“鼠标悬停 2”部分上时，此示例会使图片逐渐淡入和淡出。

![](img/faacab81da20861e0f8059a56e67dfa4_145_0.png)

图 5-9 右侧图片已被淡入，左侧图片已被淡出。

```
<center><br />
<span id="sp1">Mouseover 1</span>
<span id="sp2">Mouseover 2</span><p>
<img id="i1" src="11.gif" />
<img id="i2" src="12.gif" />
</center>

<script>
window.onload = function()
{
    O("sp1").onmouseover = function() { FadeOut("i1", 500, 1) }
    O("sp2").onmouseover = function() { FadeOut("i2", 500, 1) }
    O("sp1").onmouseout = function() { FadeIn("i1", 500, 1) }
    O("sp2").onmouseout = function() { FadeIn("i2", 500, 1) }
}
</script>
```

将此插件与 FadeOut() 一起使用的主要好处是，它们一起所需的参数比 Fade() 插件更少，更容易记住，且更简短。它们还被接下来的两个插件使用，这两个插件分别在对象的淡出和淡入状态之间切换，以及在两个对象之间平滑淡入淡出。

### 插件

```
function FadeIn(id, msecs, interruptible, CB)
{
    Fade(id, 0, 100, msecs, interruptible, CB)
}
```

## FadeToggle()

使用此插件时，你不需要知道对象当前是淡出还是淡入状态；它会为你跟踪状态并反转该状态。图 5-10 显示了一个房屋图标，正使用此插件重新淡入视图。

![](img/faacab81da20861e0f8059a56e67dfa4_146_0.png)

图 5-10 房屋开始淡入视图。

### 关于该插件

该插件会根据对象的先前状态将其淡入或淡出。它需要以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组
- msecs 过渡应花费的毫秒数
- interruptible 如果设置，则淡入淡出可以被中断；否则不能

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 中元素的局部变量 |
|---|---|
| Fadeout | 赋予 id 的新属性，如果对象已被淡出，则设置为 true |
| FadeIn() | 将对象淡入的插件 |
| FadeOut() | 将对象淡出的插件 |

### 工作原理

该插件必须使用自己的代码来遍历 id（如果 id 是数组），因为需要分别检查每个对象的 id 的 Fadeout 属性。它采用许多先前插件的标准形式，使用单个数组元素递归调用同一函数。

插件的后半部分是检查 Fadeout 属性的地方。如果设置为 true，则该值之前已由 Fade() 插件（本章前面讨论过）赋值。设置为 true 时，表示对象已被淡出。如果 Fadeout 属性不存在或设置为 false，则表示对象未被淡出。

因此，基于 Fadeout 的值，FadeToggle() 插件会决定调用 FadeIn() 插件将对象淡入，还是调用 FadeOut() 插件将对象淡出。

### 使用方法

你可以将此插件附加到 HTML 内的事件上，也可以从 JavaScript 代码段中调用它。在以下示例中，对 FadeToggle() 的相同调用附加到了 span 的 onmouseover 和 onmouseout 事件上：

```
<center><br />
<img id="i1" src="i1.gif" /><br />
<span id="sp1">Hover</span>
<script>
window.onload = function(){
    FadeToggle('i1', 1, 1)
    O('sp1').onmouseover = function(){ FadeToggle('i1', 500, 1) }
    O('sp1').onmouseout = function(){ FadeToggle('i1', 500, 1) }
}
</script>
```

请务必查看 `<script>` 部分中的第一个调用。注意它为淡入淡出设置了仅 1 毫秒的过渡时间。这是设置可切换元素以反向状态启动的推荐方法，因为它会导致过渡发生，但仅持续一帧动画。

如果你希望房屋图片一开始就是淡出状态，此技术很有用：对 FadeToggle() 的调用会尽可能快地完成第一次淡出——快到肉眼无法察觉。运行示例时，你几乎不会注意到图片，直到将鼠标悬停在文本上。

图片淡出后，其余两行代码附加到两个鼠标事件上。当你将鼠标悬停在文本上时，房屋会平滑地淡入和淡出，因为 interruptible 参数设置为 1，允许对过渡进行平滑中断。

### 插件

```
function FadeToggle(id, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            FadeToggle(id[j], msecs, interruptible, CB)
        return
    }

    if (id.Fadeout) FadeIn(id, msecs, interruptible, CB)
    else
        FadeOut(id, msecs, interruptible, CB)
}
```

## FadeBetween()

该插件以类似于幻灯片程序中淡入淡出过渡的方式，在两个图片之间平滑过渡。图 5-11 显示两个重叠的图片正在互相淡入淡出。

![](img/faacab81da20861e0f8059a56e67dfa4_148_0.png)

图 5-11 房屋和人物图标正在互相淡入淡出。





## 关于插件

此插件在两张图片之间平滑淡入淡出。它需要以下参数：

- id1 一个对象、对象 ID，或对象和/或对象 ID 的数组
- id2 一个对象、对象 ID，或对象和/或对象 ID 的数组
- msecs 过渡所需的毫秒数
- interruptible 如果设置，则淡入淡出可以被中断；否则，不能

## 变量、数组和函数

| 函数 | 描述 |
|---|---|
| FadeOut() | 用于淡出对象的插件 |
| FadeIn() | 用于淡入对象的插件 |

## 工作原理

此插件为 id1 调用 FadeOut() 插件，为 id2 调用 FadeIn() 插件。也可以向两个插件提供对象、对象 ID，或对象和/或对象 ID 的数组。

## 使用方法

要使用此插件，请传递两个 ID、对象或对象和/或对象 ID 的数组，它们将从第一个对象淡入淡出到第二个对象。为了获得最佳效果，您可能希望将对象相互重叠，以便获得平滑过渡。但是，如果您希望在不同位置的对象之间淡入淡出，插件仍然可以正常工作。以下示例说明如何设置对象，然后在它们之间淡入淡出：

```
<center><br />
<span id='spl'><Crossover/span>
<img id='i1' src='i3.gif' />
<img id='i2' src='i4.gif' />
<script>
window.onload = function()
{
    Locate(Array('i1', 'i2'), ABS, 0, 0)
    FadeToggle('i2', 1, 1)
    O('spl').onmouseover = function() { FadeBetween('i1', 'i2', 500, 1) }
    O('spl').onmouseout = function() { FadeBetween('i2', 'i1', 500, 1) }
}
</script>
```

在 HTML 部分，创建一个 span 以附加鼠标事件，然后加载两个 GIF 图像。

在 `<script>` 部分，通过将两个图像的位置设置为“绝对”将其从布局中移出，然后第二个图像快速淡出（持续 1 毫秒），因此只有第一个图像可见。鼠标事件附加到 FadeBetween() 插件，以便将鼠标移过 span 文本时，图像在半秒内平滑淡入淡出。第一个 FadeBetween() 调用从第一个图像淡入淡出到第二个图像，而第二个调用则淡入淡出回来。

## 插件

```
function FadeBetween(id1, id2, msecs, interruptible, CB)
{
  FadeOut(id1, msecs, interruptible, CB)
  FadeIn(id2, msecs, interruptible, CB)
}
```

## Hide()

### 插件 40

此插件与插件 31 Invisible() 不同，调用时它会将对象完全折叠为 0×0 像素空间。对象仍然存在，以便可以取消隐藏，但它不可见。因为它不占用空间，其他元素通常会移入占用释放的空间。这使其非常适合菜单和类似功能。

在图 5-12 中，创建了一排三个按钮，每个按钮的 onclick 事件都附加到 Hide() 插件的调用。在图 5-13 中，中间按钮被单击后隐藏，其他按钮移入以占用空出的空间。

## 关于插件

此插件将隐藏对象，实际上将其从网页中移除。它需要以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组

## 变量、数组和函数

| 属性 | 描述 |
|---|---|
| HI_Flag | 分配给 id 的新属性，当 id 被隐藏时设置为 true |
| display | id 的 style.display 属性 |

![](img/faacab81da20861e0f8059a56e67dfa4_150_0.png)

图 5-12 使用单击事件创建的三个按钮，用于隐藏它们

图 5-13 中间按钮已被单击，现在处于隐藏状态。

## 工作原理

此插件使用赋值版本的调用来调用 $() 插件，因此 id 可以是对象、对象 ID，或对象和/或对象 ID 的数组。每个对象的 style.display 属性都设置为 'none'，这会隐藏它。此外，使用参数 HI_Flag 和 true 调用 O()，这会将新对象属性 HI_flag 设置为 true，以便其他插件可以判断对象已被隐藏。此调用也支持数组。

最后，CB 中包含的任何回调函数都会使用 eval() 函数进行求值，但前提是参数 CB（在第 7 章中解释）有值。

## 使用方法

要隐藏对象，请将其传递给 Hide() 插件，可以从 JavaScript 代码段内部，也可以从 HTML 内部传递。以下示例创建三个按钮，每个按钮都可以单击以隐藏它：

```
<hr />
<input id='a' type='submit' value=' Button A ' />
<input id='b' type='submit' value=' Button B ' />
<input id='c' type='submit' value=' Button C ' />

<script>
window.onload = function()
{
O('a').onclick = function() { Hide('a') }
O('b').onclick = function() { Hide('b') }
O('c').onclick = function() { Hide('c') }
}
</script>
```

或者，input 标签可以按以下方式编写，然后就不需要 <script> 部分了：

```
<input type='submit' value=' Button A ' onclick='Hide(this)' />
<input type='submit' value=' Button B ' onclick='Hide(this)' />
<input type='submit' value=' Button C ' onclick='Hide(this)' />
```

或者，一个按钮可以隐藏另一个按钮，如下所示：

```
<input id='a' type='submit' value=' Button A ' onclick='Hide("b")' />
<input id='b' type='submit' value=' Button B ' onclick='Hide("a")' />
```

前两行各自隐藏另一个按钮，因此先单击的那个将保持显示，因为另一个按钮现在已被隐藏，因此无法单击。

在以下插件中，您将看到如何将 Hide() 与 Show() 结合使用以创建动态网页交互。

## 插件

```
function Hide(id, CB)
{
 S(id, 'display', 'none')
 O(id, 'HI_Flag', true)
 if (typeof CB != UNDEF) eval(CB)
}
```

## Show()

这是 Hide() 的配套插件。使用它可以显示先前隐藏的对象。在图 5-14 中，两个插件已结合使用，创建了一个鼠标悬停的短诗菜单。

## 关于插件

此插件将显示对象，恢复其尺寸和位置，并移回任何已移入占用其空间的元素。它需要以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组

![](img/faacab81da20861e0f8059a56e67dfa4_152_0.png)

## 变量、数组和函数

| 属性 | 描述 |
|---|---|
| HI_Flag | 分配给 id 的新属性，当 id 被隐藏时设置为 true，当未隐藏时设置为 false |
| display | id 的 style.display 属性 |

## 工作原理

此插件使用赋值版本的调用来调用 $() 插件，因此 id 可以是对象、对象 ID，或对象和/或对象 ID 的数组。每个对象的 style.display 属性都设置为 block，这会恢复其完整宽度和高度。此外，使用参数 HI_Flag 和 false 调用 O()，这会将新对象属性 HI_Flag 设置为 false，以便其他插件可以判断对象未被隐藏。此调用也支持数组。

最后，CB 中包含的任何回调函数都会使用 eval() 函数进行求值，但前提是参数 CB（在第 7 章中解释）有值。

## 使用方法

现在您的工具包中既有 Hide() 又有 Show()，您可以开始创建一些专业效果，如以下示例所示，该示例包含一个简单的鼠标悬停标题菜单，当鼠标移过时会调用不同的 HTML 部分：

```
<h2>Limericks by Edward Lear</h2><br>
<span id='h1'>Beard Limerick:</span> |
<span id='h2'>Bee Limerick:</span> |
<span id='h3'>Chin Limerick:</span><br><p>
<div id='l1'>There was an Old Man with a beard,<br />
Who said, 'It is just as I feared!<br />
Two Owls and a Hen,<br />
Four Larks and a Wren,<br />
Have all built their nests in my beard!'</div>
<div id='l2'>There was an Old Man in a tree,<br />
Who was horribly bored by a Bee;<br />
When they said, 'Does it buzz?'<br />
He replied, 'Yes, it does!'<br />
'It's a regular brute of a Bee!'</div>
<div id='l3'>There was a Young Lady whose chin,<br />
Resembled the point of a pin;<br />
So she had it made sharp,<br />
And purchased a harp,<br />
And played several tunes with her chin.</div>
<script>
window.onload = function()
```



```
{
  Hide(Array('h1', 'h2', 'h3'))
  O('h1').onmouseover = function() { Show('h1') }
  O('h1').onmouseout = function() { Hide('h1') }
  O('h2').onmouseover = function() { Show('h2') }
  O('h2').onmouseout = function() { Hide('h2') }
  O('h3').onmouseover = function() { Show('h3') }
  O('h3').onmouseout = function() { Hide('h3') }
}
</script>
```

这一切都很简单直接。HTML 部分分为两部分。第一部分显示一个标题以及包含三个子标题的 span，第二部分显示三个 div，每个包含不同的 limerick。

然后 <script> 部分通过一次 Hide() 调用隐藏所有三个 div，该调用中传入一个对象 ID 数组。随后是六条语句，它们通过使用匿名内联函数，将 Hide() 或 Show() 插件附加到子标题的 onmouseover 或 onmouseout 事件上。

每当鼠标移到任何子标题上时，匹配的 div 将通过调用 Show() 显示出来。一旦鼠标移出子标题，就会进行匹配的 Hide() 调用将其再次移除。

## 将 JavaScript 放在 HTML 中

如你所见，我在创建网页中此类交互部分时，偏好在 HTML 和 JavaScript 之间保持强分离。我认为这样能让 HTML 更易读，也更容易更新。不过，如果你更倾向于在 HTML 中嵌入 JavaScript 调用，可以将三个 span 行替换为以下内容：

```
<span id='h1' onmouseover="Show('h1')" onmouseout="Hide('h1')">Beard Limerick's</span>
<span id='h2' onmouseover="Show('h2')" onmouseout="Hide('h2')">Bee Limerick's</span>
<span id='h3' onmouseover="Show('h3')" onmouseout="Hide('h3')">Chin Limerick's</span>
```

如果你确实选择这种附加到鼠标事件的方法，可以从 <script> 部分删除最后六条语句，但仍需保留初始的 Hide() 语句，以便在页面加载时隐藏所有 div。

## 插件

```
function Show(id, CB)
{
  S(id, 'display', 'block')
  O(id, 'HI_Flag', false)
  if (typeof CB != UNDEF) eval(CB)
}
```

## HideToggle()

本章的最后一个插件将 `Hide()` 和 `Show()` 插件合并为一个插件，用于在对象状态之间切换，而无需事先知道它处于哪种状态。图 5-15 显示了一段信息性段落，点击时会通过单次调用此插件将其替换为另一段。

### 关于插件

如果对象已显示，此插件会将其隐藏；如果对象已隐藏，则会将其显示。它需要以下参数：

- **id** 一个对象；一个对象 ID，或对象和/或对象 ID 的数组

### 变量、数组和函数

| 变量/函数 | 描述 |
| :--- | :--- |
| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| HI_Flag | 由 Hide() 和 Show() 插件设置的标志。如果为 true，则对象隐藏；如果为 false 或未设置，则对象显示。 |
| display | id 的 style.display 属性 |
| Show() | 用于显示已隐藏对象的插件 |
| Hide() | 用于隐藏对象的插件 |

### 工作原理

此插件使用你之前见过几次的常规代码来遍历 id（如果它恰好是数组）。它使用 `instanceof` 运算符来判断，如果是数组，则局部变量 j 使用 `for ()` 循环遍历 id，并将数组的每个单独元素递归传回同一函数。数组处理完毕后，函数返回。

如果 id 不是数组，则检查 id 的 display 属性。如果其值不是 'none'，则对象可见，因此会调用 Hide() 插件。否则，对象可见，因此会调用 Show() 插件。

### 使用方法

要使用此插件，传入要隐藏或显示的对象。与大多数情况一样，你也可以传入对象 ID 或对象和/或对象 ID 的数组。以下示例说明了创建几个不同元素并在它们之间切换：

```
<div id='democrat'><h2>Democrat Info</h2>
The Democratic Party is one of the world's oldest parties, and<br />
has the most registered voters of any party in the world as of<br />
2004. It is considered to be left of center.</p>
<a id='democrat' href='#'>Click to see Republican info</a></div>
<div id='republican'><h2>Republican Info</h2>
The Republican Party is often called the Grand Old Party or the<br />
GOP, despite being the younger of the two major parties. It is<br />
considered to be right of center.</p>
<a id='republican' href='#'>Click to see Democrat info</a></div>
<script>
window.onload = function()
{
Hide('republican')
O('democrat').onclick = toggle
O('republican').onclick = toggle
function toggle()
{
HideToggle(Array('democrat', 'republican'))
}
}
</script>
```

在 HTML 部分，创建了两个 div，一个用于美国民主党信息，另一个用于美国共和党信息。在信息文本（摘自维基百科）之后，每个 div 还包含一个链接，用于显示备选信息。

在 `<script>` 部分，第二个 div（ID 为 'republican'）被隐藏，因此只显示一个 div。也可以隐藏另一个 div，但切换功能要正常工作，一开始必须隐藏其中一个。

然后进行两次附加，分别附加到两个 div 的 onclick 事件上。它们只是将 toggle() 函数附加到事件上，请记住，省略括号是将函数本身（而非函数返回值）附加到事件上。

最后，toggle() 函数调用 HideToggle() 插件，传入两个 div ID。由于一个显示、一个隐藏，切换两者会用一个替换另一个。

### 插件

```
function HideToggle(id, CB)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
HideToggle(id[j], CB)
return
}
if (S(id).display != 'none') Hide(id, CB)
else Show(id, CB)
}
```

# 第 6 章

### 移动与动画

从这一点开始，插件变得非常有趣，因为大部分核心函数已经介绍完毕。使用已概述的工具，本章中的插件使你能够在屏幕上滑动对象、随时间收缩和膨胀对象，并以多种方式缩放对象。利用所有这些，你只需几行代码即可创建非常出色的效果。

## 插件 43 Slide()

此插件允许你随时间将对象从一个位置滑动到另一个位置，因此可用于按需滑入元素、隐藏和显示对象，或创建动画效果。图 6-1 显示一张图片正在从浏览器左下角滑动到右上角的过程。

### 关于插件

此插件在一段时间内将对象从一个位置移动到另一个位置。它仅支持单个对象（不支持数组），因为如果有多个对象，只能看到最顶层的那个。因此，你只能向此插件传入一个对象或对象 ID。它需要以下参数：

- id 要么是一个对象，要么是一个对象 ID——不能是对象数组
- frx, fry id 初始位置的左上角
- tox, toy id 最终位置的左上角
- msecs 动画应耗费的毫秒数
- interruptible 如果为 true（或 1），此插件可被同一对象上的新调用中断；如果为 false（或 0），则调用不可中断

![](img/faacab81da20861e0f8059a56e67dfa4_159_0.png)

图 6-1 此插件随时间平滑滑动对象。

### 变量、数组和函数

| stepx | 每次水平移动量的局部变量 |
| --- | --- |
| stepy | 每次垂直移动量的局部变量 |
| count | 用于计步的局部变量 |
| len1 | 包含起点到终点距离的局部变量 |
| len2 | 动画中断并给出新坐标后，包含新起点到终点距离的局部变量 |
| SL_Flag | 分配给 id 的新属性：滑动进行中时为 true，否则为 false 或未设置 |
| SL_Int | 分配给 id 的新属性：如果此插件的上一次调用将滑动设置为不可中断，则为 true |
| SL_IID | 分配给 id 的新属性，用于停止重复中断 |
| INTERVAL | 值为 30 的全局变量 |
| Distance() | 用于计算两个位置之间距离的子函数 |
| DoSlide() | 用于执行滑动动画的子函数 |
| GoTo() | 用于将对象移动到新位置的插件 |
| setInterval() | 用于设置重复调用另一个函数的函数 |
| clearInterval() | 用于停止由 setInterval() 创建的中断的函数 |

### 工作原理

代码的第一部分测试 id 的 SL_Flag 属性是否存在。如果其值为 true（或 1），则 id 上的滑动已在进行中。使用的语句如下：

```
if (id.SL_Flag)
```

接下来，测试 id.SL_Int 属性。如果为 false，则此 id 上之前对 slide() 的调用会将该变量设置为指示函数不可中断，因此函数返回。

否则，允许中断插件，因此通过调用 clearInterval() 并传入 id 的 SL_IID 属性（由 SetInterval() 返回）来停止当前滑动。执行此操作的代码如下：

```
if (id.SL_Int) return
else clearInterval(id.SL_IID)
```

接下来，由于插件已被中断，有必要允许中断的滑动从之前停止的位置开始。此外，由于停止对象的坐标不会是传递给中断



call，有必要确保中断调用的移动速度与调用中指定的速度相同。

例如，如果对 `slide()` 的调用指定了 1000 毫秒的动画时间，但它中断了另一个滑动，并发现对象现在距离目的地只有三分之一的距离（如果这是对该对象的第一次 `slide()` 调用，则应该是 100%），那么新滑动只需花费 1000 毫秒的三分之一来移动，即 333 毫秒。

## 使用勾股定理

为了计算新的行进距离，从而确定新滑动的速度，插件使用勾股定理，该定理指出，在直角三角形中，斜边上的正方形面积等于另外两边上的正方形面积之和。

之所以可行，是因为如果你在两维表面（例如浏览器）上任意两点之间画一条线，可以从一点画一条水平线，从另一点画一条垂直线，使它们在一个坐标点相交，从而形成一个直角三角形，最长的边是连接这两个位置的线段。

因此，使用勾股定理，请求的起始位置和结束位置之间的距离是通过将 `tox - frx` 和 `toy - fry` 的结果传递给子函数 `Distance()` 来确定的，如下所示：

```
var len1 = Distance(tox - frx, toy - fry)
```

子函数 `Distance()` 如下所示：

```
function Distance(x, y)
{
    x = Math.max(1, x)
    y = Math.max(1, y)
    return Math.round(Math.sqrt(Math.abs(x * x) + Math.abs(y * y)))
}
```

变量 `x` 是三角形一条短边的长度，而 `y` 是另一条短边的长度。如果其中任何一个值为 0，则将其更改为 1，否则可能会发生除以零的错误。

然后将每个值乘以其自身以确定正方形的面积，并将其转换为绝对值，因为它们可能是负数。然后将这些数字相加得到总面积，这也是三角形长边上正方形的面积。

最后，为了找到三角形最长边的长度，返回这个新面积的平方根——即位置 `frx`、`fry` 和 `tox`、`toy` 之间的像素距离。

现在距离已存储在 `len1` 中，`frx` 和 `fry` 的值将被对象的实际坐标覆盖，通过使用 `X()` 和 `Y()` 插件按以下代码查找它们。插件将使用这个新的起始位置，覆盖调用代码传递给它的位置：

```
frx = X(id)
fry = Y(id)
```

然后重复上述过程，以发现新起始位置 frx,fry 与最终位置 tox,toy 之间的距离，并将此距离放入变量 len2 中，如下所示：

```
var len2 = Distance(tox - frx, toy - fry)
```

现在可以通过将 msecs（动画应花费的毫秒数）乘以 len2 除以 len1 的结果来调整其值，如下所示：

```
msecs *= len2 / len1
```

例如，如果原始长度是 240 像素，新长度是 200 像素，那么上述语句相当于

```
msecs *= 200 / 240
```

或：

```
msecs *= 0.833
```

因此，动画应花费的时间将变为 833 毫秒。当中断调用发现对象的实际位置比它指定的起始位置更远时，此公式也适用。如果是这种情况，msecs 最终将乘以大于 1 的值，从而延长应花费的时间。

## 确定每个步骤的移动距离

接下来，插件计算起始位置和结束位置之间的距离（无论是调用代码最初请求的，还是由于中断之前的滑动而修改的），并将水平和垂直差值划分为使动画持续 msecs 毫秒所需的步骤数（msecs 可能是原始值，也可能是中断之前的滑动计算出的新值）。以下代码计算这些步长值：

```
var stepx = (tox - frx) / (msecs / INTERVAL)
var stepy = (toy - fry) / (msecs / INTERVAL)
```

为了解释这两行代码的工作原理，我确定 INTERVAL（默认值为 30）中的值是动画帧之间的最佳毫秒时间。因此，以下计算计算使动画持续 msecs 毫秒所需的步骤数（如果每个步骤每 INTERVAL 毫秒发生一次）：

```
(msecs / INTERVAL)
```

> **提示** 始终确保将 msecs 参数传递一个大于零的值，因为此插件（以及所有动画和过渡插件）不会检查其值是否为零，这会导致错误并停止动画。

起始位置和结束位置之间的距离是通过用起始位置减去结束位置来确定的，如以下两个计算所示：

```
(tox - frx)
(toy - fry)
```

如果起始位置在结束位置之前，则计算结果为负数，否则为正数。然后将结果除以前一个计算的结果，以将距离除以所需的步骤数，从而确定动画每个步骤中每个轴的移动量。

## 设置重复中断

插件设置部分的最后四行代码将局部变量 count 设置为零；它将计算每个步骤，并通知插件何时停止。然后，将 id 的新 SL_Int 属性设置为 interruptible 的值。这会阻止任何试图中断滑动的调用，除非其值为 true 或 1。接下来，将 id 的新 SL_Flag 属性设置为 true，以告诉此插件和任何其他插件，对象 id 上当前正在进行滑动。

最后，调用 setInterval()，将其传递给 DoSlide 函数名和 INTERVAL 中的值。由于函数名末尾没有括号，因此将函数本身传递给 setInterval()。如果在名称后放置括号，则调用 DoSlide() 函数的结果将传递给 setInterval()，那是完全不同的值。

此语句的效果是每隔 INTERVAL（默认 30）毫秒向 DoSlide() 函数发起一次中断调用。函数返回的值存储在 SL_IID 中（IID 代表中断 ID），以便在滑动完成（或中断）时可将其作为参数传递给 clearInterval()。执行所有这些操作的代码如下：

```
var count = 0
O(id).SL_Int = interruptible
O(id).SL_Flag = true
O(id).SL_IID = setInterval(DoSlide, INTERVAL)
```

## 执行滑动

执行动画的代码部分是 DoSlide() 子函数。子函数保留对主函数局部变量的访问权限，因此，这是一种创建重复中断的整洁方法，而无需不断传递所需的参数。

子函数首先做的事情是调用 GoTo() 插件将对象移动到其下一个位置，如下所示：

```
GoTo(id, frx + stepx * count, fry + stepy * count)
```

stepx 和 stepy 这两个值在插件中之前已计算，因此这只是取 frx 中的值，并加上 stepx 乘以 count（当前步骤编号）的结果。垂直位置的计算也是如此。

接下来，进入一个 if() 代码块，其中 count 的值与计算结果 msecs / INTERVAL 进行比较。测试 count 的当前值，但后缀 ++ 会在测试后递增 count，以便在下次调用子函数时准备好其新值。该语句如下所示：

```
if (count++ >= (msecs / INTERVAL))
{
    ...
}
```

如果 count 大于或等于 msecs / INTERVAL，则对象已到达最终目的地，动画完成，因此将执行以下四行代码（在前面的 if() 段中显示为 ...）：

```
O(id).SL_Flag = false
GoTo(id, tox, toy)
clearInterval(O(id).SL_IID)
if (typeof CB != 'UNDEF') eval(CB)
```

第一行将 id 的 SL_Flag 属性设置为 false，以指示 id 上没有正在运行的滑动。然后，GoTo() 调用确保对象已结束在确切的正确位置，通过向其传递 tox 和 toy 的值。这是必要的，因为 stepx 和 stepy 的值通常是浮点数，因此使用它们计算的最终位置可能会有微小偏差。此调用的 tox 和 toy 参数确保任何不精确都不是问题。

之后，调用 clearInterval() 函数，参数为 SL_IID，即 id 的属性，它是由调用 setInterval() 的结果创建的。这会关闭重复中断。

最后，使用 eval() 函数计算 CB 中包含的任何回调函数，但仅当第 7 章中解释的参数 CB 具有值时才执行。

## 如何使用

要将对象从一个位置滑动到另一个位置，必须首先通过将其 style.position 属性设置为 'absolute' 等值来将其从默认位置释放。以下示例将对象从坐标 0,100 移动到 450,0，历时 1500 毫秒（1.5 秒）：

```
<img id='globe' src='c1.gif'>

<script>
window.onload = function()
{
    Position('globe', ABS)
    Slide('globe', 0, 100, 450, 0, 1500, 0)
}
</script>
```

HTML 部分显示一张图像并为其赋予 ID 'globe'。然后，在 <script> 部分中，使用 Position() 插件为图像设置 'absolute' 位置，然后通过单次调用 Slide() 对其进行动画处理。传递的最后一个参数用于指定动画是否可中断，在此示例中，它不可中断。





让我们看另一个示例，它响应鼠标事件，并通过向前一个示例的 <script> 部分添加几条命令来允许中断：

```
O('globe').onmouseover = function(){
    Slide(this, 450, 0, 450, 50, 500, 1)
}
O('globe').onmouseout = function(){
    Slide(this, 450, 50, 450, 0, 500, 1)
}
```

现在，当你将鼠标移到地球仪上时，它将从位置 450,0 移动到 450,50。当你移开鼠标时，它会滑回 450,0。如你所见，无论在哪里中断滑动，它始终保持正确的速度。请注意，关键字 this 告诉 Slide() 滑动哪个对象。

但是，如果你用一个有不同剩余距离或不同指定时长的滑动来中断另一个滑动，那么中断前后的速度将不匹配。我建议你通常禁止用不相似的滑动来中断一个滑动，就像示例中的第一个 Slide() 调用一样，你无法中断它。

## 插件

```
function Slide(id, frx, fry, tox, toy, msecs, interruptible, CB)
{
    if (O(id).SL_Flag)
    {
        if (!O(id).SL_Int) return
        else clearInterval(O(id).SL_ID)
    }

    var len1 = Distance(tox - frx, toy - fry)
    frx    = X(id)
    fry    = Y(id)
    var len2 = Distance(tox - frx, toy - fry)
    msecs  = * len2 / len1

    var stepx = (tox - frx) / (msecs / INTERVAL)
    var stepy = (toy - fry) / (msecs / INTERVAL)

    var count   = 0
    O(id).SL_Int = interruptible
    O(id).SL_Flag = true
    O(id).SL_ID = setInterval(DoSlide, INTERVAL)

function Distance(x, y)
{
    x = Math.max(1, x)
    y = Math.max(1, y)
    return Math.round(Math.sqrt(Math.abs(x * x) + Math.abs(y * y)))
}

function DoSlide()
{
    GoTo(id, frx + stepx * count, fry + stepy * count)

    if (count++ >= (msecs / INTERVAL))
    {
        O(id).SL_Flag = false
        GoTo(id, tox, toy)
        clearInterval(O(id).SL_ID)
        if (typeof CB != 'undefined') eval(CB)
    }
}
```

## 插件 44 SlideBetween()

该插件通过让两个对象相互滑过来交换它们的位置。这是将请求的对象交换到所选位置的绝佳效果。例如，图 6-2 显示了一组照片，可以通过将鼠标移过相关标题来单独显示照片。当你这样做时，之前的照片会与新照片交换，它们相互滑过，旧照片返回到图片堆栈，新照片移动到主查看区域。

## 关于插件

该插件获取两个对象的位置，然后通过让对象相互滑过来交换它们。它接受以下参数：

- **id** 可以是一个对象，或一个对象 ID——它不能是对象数组
- **msecs** 动画应花费的毫秒数
- **interruptible** 如果为 true（或 1），则该插件可以被对同一对象的新调用中断；否则，如果为 false（或 0），则该调用不可中断

![](img/faacab81da20861e0f8059a56e67dfa4_166_0.png)

## 变量、数组和函数

| SL_Flag | id1 和 id2 的属性——如果正在进行滑动，则为 true |
| --- | --- |
| SL_Int | id1 和 id2 的属性——如果可以中断滑动，则为 true |
| t1 | 局部临时变量，用于存储 id1 的 SB_X 属性的副本 |
| t2 | 局部临时变量，用于存储 id1 的 SB_Y 属性的副本 |
| x1 | 局部临时变量，用于存储 id1 的 SB_X 属性的副本 |
| y1 | 局部临时变量，用于存储 id1 的 SB_Y 属性的副本 |
| x2 | 局部临时变量，用于存储 id2 的 SB_X 属性的副本 |
| y2 | 局部临时变量，用于存储 id2 的 SB_Y 属性的副本 |
| SB_X | id1 和 id2 的属性，包含它们的水平位置 |
| SB_Y | id1 和 id2 的属性，包含它们的垂直位置 |

## 工作原理

该插件首先通过测试传递给它的对象的 SL_Flag 属性，检查其中任何一个对象当前是否正在用于滑动动画。如果是，则对两个对象的 SL_Int 属性进行测试。如果两者都没有 true 或 1 的值，则滑动不可中断，函数返回。实现此功能的代码如下：

```
if (O(id1).SL_Flag || O(id2).SL_Flag)
{
    if (O(id1).SL_Int || O(id2).SL_Int)
    return
}
```

如果函数可中断，则需要交换每个对象的位置，以便它们可以返回到起始位置。之所以选择这种行为，是因为传递给插件的唯一详细信息是对象 ID。因此，如果对某个对象请求对 SlideBetween() 的中断调用，它可以采取的唯一不同操作就是反转当前滑动。

为此，临时变量 t1 和 t2 获取 id1 的当前水平和垂直位置。然后，id1 获取 id2 的位置。最后，id2 获取存储在 t1 和 t2 中的位置，使用以下语句：

```
var t1 = O(id1).SB_X
var t2 = O(id1).SB_Y
O(id1).SB_X = O(id2).SB_X
O(id1).SB_Y = O(id2).SB_Y
O(id2).SB_X = t1
O(id2).SB_Y = t2
```

如果任何对象当前都没有进行中的滑动，则会复制每个对象的当前水平和垂直位置。这些副本被创建为每个对象的新属性（而不是局部变量），以便中断调用（如果允许）可以访问它们，如下所示：

```
else
{
O(id1).SB_X = X(id1)
O(id1).SB_Y = Y(id1)
O(id2).SB_X = X(id2)
O(id2).SB_Y = Y(id2)
}
```

接下来，虽然不是必须的，但会在短命名变量 x1、x2、y1 和 y2 中制作每个对象位置的临时副本。这样做是为了让最后两条语句更易于阅读，并且可以放在单行上。执行此操作的四行代码如下：

```
var x1 = O(id1).SB_X
var y1 = O(id1).SB_Y
var x2 = O(id2).SB_X
var y2 = O(id2).SB_Y
```

启动动画的最终语句通过调用 `Slide()` 插件，如下所示：

```
Slide(id1, x1, y1, x2, y2, msecs, interruptible, CB)
Slide(id2, x2, y2, x1, y1, msecs, interruptible, CB)
```

第一条语句设置 id1 从其位置移动到 id2 的位置，第二条语句设置 id2 从其位置移动到 id1 的位置。

## 如何使用它

你可以用许多方式使用此插件。你只需要一行代码就可以平滑地交换两个对象，如下所示，它通过在 1000 毫秒（1 秒）内让 `object1` 和 `object2` 相互滑过来交换它们：

```
SlideBetween(object1, object2, 1000, 0)
```

最后一个参数 0 指定动画不可中断，必须运行至完成。

以下是使用此插件创建一种简单而有效的照片显示方式的示例：

选择一张照片：

```
<span id='m1' class='span'>
<span id='m2' class='span'>
<span id='m3' class='span'>
<span id='m4' class='span'>
<span id='m5' class='span'>
<div id='b1'>
<div id='b2'>
<div id='b3'>
<div id='b4'>
<div id='b5'>
<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<img id='p3' src='photo3.jpg' />
<img id='p4' src='photo4.jpg' />
<img id='p5' src='photo5.jpg' />
```

```
<script>
window.onLoad = function(){
    Locate(Array('b1', 'b2', 'b3', 'b4', 'b5', 'absolute', 2, 50)
    Locate('p1', ABS, 330, 50)
    Locate('p2', ABS, 335, 55)
    Locate('p3', ABS, 340, 60)
    Locate('p4', ABS, 345, 65)
    Locate('p5', ABS, 350, 70)

    swap('m1', 'p1', 'b1')
    swap('m2', 'p2', 'b2')
    swap('m3', 'p3', 'b3')
    swap('m4', 'p4', 'b4')
    swap('m5', 'p5', 'b5')

    function swap(o1, o2, o3)
    {
        O(o1).onmouseover = function() { SlideBetween(o2, o3, 200, 1) }
        O(o1).onmouseout = function() { SlideBetween(o2, o3, 200, 1) }
    }
}
</script>
```

此示例的 HTML 部分显示一些文本和五个描述五张照片的标题。每个标题都被赋予一个 ID 并放在其自己的 span 标签中。在此下方，创建了带有唯一 ID 的五个空 div。这些 div 将用作与照片交换的对象。最后，显示照片，每张照片都被赋予一个唯一 ID。

在 <script> 部分，第一条语句将所有空 div 设置为 position 属性为 'absolute'，并将它们都放在位置 250。然后，照片也被设置为 'absolute' 并放置在各自的位置。我选择给它们略有不同的坐标，以将它们显示为一堆图像。

之后，对名为 swap() 的新函数进行了五次调用，以附加图像的鼠标事件。swap() 函数接受三个参数 o1、o2 和 o3，分别对应传递给它的三个对象。o1 对象是其中一个标题 div，随后通过内联匿名函数将其 onmouseover 和 onmouseout 事件附加，这些函数调用 SlideBetween() 插件，向其传递 o2 和 o3（要交换的两个对象），以及交换应花费的 200 毫秒时间段。

这一切的效果是，当鼠标移过标题时，照片会与其空白配套 div 交换；当鼠标移出标题时，它们会交换回来。因为传递给 SlideBetween() 的最后一个参数是 1，所以动画是可中断的，因此如果在图片滑动完成前移开鼠标，它会简单地滑回图片堆栈中的位置。

我故意只向你展示了其工作原理的核心部分，以便你可以看到如何轻松创建自己的函数。借助合适的 CSS 和图形，你可以使用这些技术创建非常出色的动态效果。





## 插件

```
function SlideBetween(id1, id2, msecs, interruptible, CB)
{
    if (O(id1).SL_Flag || O(id2).SL_Flag)
    {
        if (!(O(id1).SL_Int || !(O(id2).SL_Int))
            return

        var t1    = O(id1).SB_X
        var t2    = O(id1).SB_Y
        O(id1).SB_X = O(id2).SB_X
        O(id1).SB_Y = O(id2).SB_Y
        O(id2).SB_X = O(id2).SB_Y
        O(id2).SB_Y = t1
        O(id2).SB_Y = t2
    }
    else
    {
        O(id1).SB_X = X(id1)
        O(id1).SB_Y = Y(id1)
        O(id2).SB_X = X(id2)
        O(id2).SB_Y = Y(id2)
    }

    var x1 = O(id1).SB_X
    var y1 = O(id1).SB_Y
    var x2 = O(id2).SB_X
    var y2 = O(id2).SB_Y

    Slide(id1, x1, y1, x2, y2, msecs, interruptible, CB)
    Slide(id2, x2, y2, x1, y1, msecs, interruptible, CB)
}
```

## Deflate()

使用此插件，可以使对象随时间收缩，直到不再可见。您还可以指定是收缩宽度、高度还是两者。图 6-3 显示了三张图像，每张图像都正在使用此插件进行收缩。第一张水平收缩，最后一张垂直收缩，中间那张在两个维度上都在收缩。

## 关于插件

此插件接受一个对象，并在指定的时间段内将其收缩，直到不再可见。以下是所需参数：

- id：对象、对象 ID，或对象和/或对象 ID 的数组
- w：如果为 true 或 1，对象的宽度将收缩
- h：如果为 true 或 1，对象的高度将收缩

![](img/faacab81da20861e0f8059a56e67dfa4_171_0.png)

图 6-3 此插件支持的三种不同类型的收缩

- msecs 动画应耗费的毫秒数
- interruptible 如果为 true（或 1），此插件可被对同一对象的新调用中断；否则，如果为 false（或 0），则调用不可中断

## 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
|---|---|
| stepw | 包含每帧水平变化量的局部变量 |
| steph | 包含每帧垂直变化量的局部变量 |
| width | 包含 id 在每个步骤中应更改为的宽度的局部变量 |
| height | 包含 id 在每个步骤中应更改为的高度的局部变量 |
| overflow | 对象的 style.overflow 对象，设置为 HID（'hidden'）以防止对象在收缩时内容溢出 |
| DF_Flag | id 的属性，如果 Deflate() 调用正在进行，则为 true |
| DF_Int | id 的属性，如果收缩可中断，则包含 true |
| DF_IID | id 的属性，用于通过 clearInterval() 清除中断 |
| DF_oldW | id 的属性，包含 id 未收缩的宽度 |
| DF_oldH | id 的属性，包含 id 未收缩的高度 |
| DF_Count | id 的属性，用于计算动画中的帧数 |
| Deflated | id 的属性，如果已收缩则设置为 true——由 DeflateToggle() 插件使用 |

| INTERVAL | 值为 30 的全局变量 |
| --- | --- |
| HID | 值为 'hidden' 的全局变量 |
| setInterval() | 用于设置重复中断的函数 |
| clearInterval() | 用于停止重复中断的函数 |
| DoDeflate() | 用于执行动画的子函数 |
| W() | 用于获取对象宽度的插件 |
| H() | 用于获取对象高度的插件 |
| Resize() | 用于调整对象大小的插件 |

## 工作原理

此插件包含几个不同的部分。第一部分测试 id 是否为数组；如果是，则使用以下代码递归地对 id 的每个元素调用自身：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        Deflate(id[j], w, h, msecs, interruptible, CB)
    return
}
```

这样可以一次收缩多个对象，只要将它们作为数组传递给 Deflate() 即可。

接下来，代码必须考虑到这样一个事实：当仅更改图像的一个维度时，大多数浏览器会自动修改另一个维度以保持图像的宽高比。但是，在这种情况下不需要此功能，因此如果不更改水平或垂直宽度（由 w 和 h 参数的值决定），则将该维度赋予表示其当前长度的固定值，以替换其默认值 'auto'。这样可以更改一个维度，而另一个维度不会改变：

```
if (!w) ResizeWidth(id, W(id))
if (!h) ResizeHeight(id, H(id))
```

接下来，如果 id 上已有收缩动画正在进行（由其 DF_Flag 属性的值为 true 或 1 决定），则会检查其 DF_Int 属性。如果动画可以中断，则该属性包含 true 或 1；如果不是 true 或 1，则函数返回。否则，如果当前有任何收缩中断正在运行，则通过调用 clearInterval() 将其停止。这两个操作的代码如下：

```
if (O(id).DF_Flag)
{
    if (!id.DF_int) return
    else clearInterval(O(id).DF_IID)
}
```

否则，如果这是 `id` 对象第一次被 `Deflate()` 插件使用，则需要赋予一些属性，如下所示：

```
else
{
    if (w) O(id).DF_OldW = W(id)
    if (h) O(id).DF_OldH = H(id)
    O(id).DF_Count = msecs / INTERVAL
}
```

在此部分，属性 `DF_OldW` 和 `DF_OldH` 被赋予对象的当前宽度和高度，以便以后可以恢复——但只有要调整大小的维度才会保存此值。

另外，`DF_Count` 属性被赋予 `msecs / INTERVAL` 的结果，即动画的步数。此变量稍后将在 `DoDeflate()` 子函数中逐步递减至零，每次其值都会乘以 `stepw` 和/或 `steph` 中的值，以计算动画每个步骤中 `id` 的正确宽度和/或高度。

接下来，无论 `id` 是否第一次与此插件一起使用，都必须通过以下语句将一些属性赋予特定值：

```
var stepw = O(id).DF_OldW / (msecs / INTERVAL)
var steph = O(id).DF_OldH / (msecs / INTERVAL)
```

```
O(id).style.overflow = HID
O(id).Deflated = true
O(id).DF_Flag = true
O(id).DF_Int = interruptible
O(id).DF_ID = setInterval(DoDeflate, INTERVAL)
```

首先，动画每个步骤的水平和垂直距离被赋予 `stepw` 和 `steph`。这决定了每个步骤所需的水平和垂直收缩量，以确保动画持续 `msecs` 毫秒。

下一条语句通过将 `id` 的 `style.overflow` 属性设置为 `HID`（代表“hidden”）来确保 `id` 对象的内容在调整大小期间不会溢出其边界。调整图像大小时这不是问题，但当对象是包含文本和图像等多个项目的 div 或 span 时，这当然是一个问题。

然后将 `Deflated` 属性设置为 `true`，以向此插件和其他插件（如 `DeflateToggle()`）指示对象当前的收缩/展开状态。`DF_Flag` 也被设置为 `true`，以告知此插件和任何其他插件，`Deflate()` 调用现在正在 `id` 上进行。

接下来，`DF_Int` 被赋予 `interruptible` 的值，以便在动画仍在运行时再次对 `id` 调用该插件，此时可以测试此值，如果不是 `true` 或 `1`，则插件不会被中断。

代码此部分的最后一条语句使用 `setInterval()` 每隔 `INTERVAL` 毫秒设置一次对 `DoDeflate()` 的中断调用。此调用的结果是一个值，稍后可以传递给 `clearInterval()` 以取消中断。它保存在 `id` 的 `DF_ID` 属性中。

## DoDeflate() 子函数

一旦由插件主体初始化，DoDeflate() 子函数就会每隔 INTERVAL 毫秒被调用一次，每次都会稍微收缩对象，如下所示：

```
if (w) ResizeWidth(id, stepw * O(id).DF_Count)
if (h) ResizeHeight(id, steph * O(id).DF_Count)
```

这两行代码计算 id 的新宽度和/或高度，然后调整其中一个或两者的大小。

接下来，会检查这是否是最后一次调整大小以及动画是否可以停止。这是通过检查 DF_Count 的值来完成的，该值在每帧动画后递减。

## 动画完成时

如果 DF_Count 属性小于 1，则动画已完成，并将 id 的 DF_Flag 属性设置为 false，以指示 id 上当前没有运行收缩操作。

最后，将正在调整大小的维度的宽度和/或高度设置为零，以完成过渡。

在插件的最后两行中，调用 clearInterval() 函数以防止任何进一步的间隔。CB 中包含的任何回调函数都会使用 eval() 函数进行求值，但前提是参数 CB（在第 7 章中解释）有值。这些操作的代码如下：

```
if (O(id).DF_Count-- < 1)
{
    O(id).DF_Flag = false

    if (w) ResizeWidth(id, 0)
    if (h) ResizeHeight(id, 0)

    clearInterval(O(id).DF_IID)
    if (typeof CB != UNDEF) eval(CB)
}
```

> 紧跟在 DF_Count 后面的双减号 (--) 运算符是一种方便的方法，用于告诉 JavaScript 递减变量，但仅在 if() 语句中使用其当前值之后，从而节省一行代码。

## 如何使用

使用 deflate() 是使对象平滑消失的绝佳方式，比单纯将其淡出或隐藏要有趣得多。以下是示例代码，说明了此插件支持的三种不同类型的效果：

```
<span id='d'>Mouseover Me</span>

<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<img id='p3' src='photo3.jpg' />
```





本示例的 HTML 部分在屏幕上放置三张图片，并为其分配唯一 ID。<script> 部分随后使用 Locate() 插件为它们全部设置 position: absolute，并使它们相互重叠，沿浏览器顶部排列。
最后三行分别为每张图片调用不同的 Deflate() 效果，这是通过传递不同的第二个和第三个参数值来实现的。第一张图片仅在水平方向收缩，因为宽度和高度参数分别为 1 和 0。中间图片的宽度和高度参数均为 1 和 1，因此它在两个方向上均收缩。最后一张图片的宽度和高度参数为 0 和 1，仅在垂直方向收缩。
最后两个参数 2000 和 0 导致每个动画耗时 2000 毫秒（尽管它们并发运行），且 0 指定它们不可中断。

## 插件

```
function Deflate(id, w, h, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            Deflate(id[j], w, h, msecs, interruptible, CB)
        return
    }

    if (iw) ResizeWidth(id, W(id))
    if (ih) ResizeHeight(id, H(id))

    if (O(id).DF_Flag)
    {
        if (O(id).DF_Int) return
        else clearInterval(O(id).DF_ID)
    }
    else
    {
        if (w) O(id).DF_OldW = W(id)
        if (h) O(id).DF_OldH = H(id)
        O(id).DF_Count = msecs / INTERVAL
    }

    var stepw = O(id).DF_OldW / (msecs / INTERVAL)
    var steph = O(id).DF_OldH / (msecs / INTERVAL)
    S(id).overflow = 'hidden'
    O(id).Deflated = true
    O(id).DF_Flag = true
    O(id).DF_Int = interruptible
    O(id).DF_ID = setInterval(DoDeflate, INTERVAL)

function DoDeflate()
{
    if (w) ResizeWidth(id, stepw * O(id).DF_Count)
    if (h) ResizeHeight(id, steph * O(id).DF_Count)

    if (O(id).DF_Count-- < 1)
    {
        O(id).DF_Flag = false
        if (w) ResizeWidth(id, 0)
        if (h) ResizeHeight(id, 0)
        clearInterval(O(id).DF_ID)
        if (typeof CB != undefined) eval(CB)
    }
}
```

## Reflate()

这是 `Deflate()` 的配套插件。使用它，您可以在指定的时间段内将已收缩的对象恢复到其原始尺寸，并可从三种不同的动画类型中进行选择。在图 6-4 中，向 `Deflate()` 插件的示例中添加了一个 div，用于收缩或恢复对象。

![](img/faacab81da20861e0f8059a56e67dfa4_176_0.png)

图 6-4 Deflate() 和 Reflate() 两个插件均附加到鼠标事件上。

### 关于插件

此插件接受一个对象（或对象数组），并在对象使用 `Deflate()` 插件收缩后将其恢复到原始尺寸。您只能在先前已收缩的对象上调用此插件，否则调用将被忽略。它接受以下参数：

- **id** 一个对象、对象 ID，或对象和/或对象 ID 的数组
- **w** 如果为 `true` 或 `1`，对象的宽度将扩展至其原始值
- **h** 如果为 `true` 或 `1`，对象的高度将扩展至其原始值
- **msecs** 动画应持续的毫秒数
- **interruptible** 如果为 `true`（或 `1`），此插件可被对同一对象的新调用中断；否则，如果为 `false`（或 `0`），则该调用不可中断

### 变量、数组和函数

| j | 如果 id 是数组，用于对其进行索引的局部变量 |
|---|---|
| stepw | 包含每帧水平变化量的局部变量 |
| steph | 包含每帧垂直变化量的局部变量 |
| width | 包含每一步中 id 应更改到的宽度的局部变量 |
| height | 包含每一步中 id 应更改到的高度的局部变量 |
| DF_Flag | id 的属性，如果 Deflate() 调用正在进行，则为 true |
| DF_Int | id 的属性，如果收缩可中断，则包含 true |
| DF_ID | id 的属性，用于与 clearInterval() 一起清除中断 |
| DF_OldW | id 的属性，包含 id 未收缩前的宽度 |
| DF_OldH | id 的属性，包含 id 未收缩前的高度 |
| DF_Count | id 的属性，用于计算动画中的帧数 |
| Deflated | id 的属性，如果已收缩则设置为 true——由 DeflateToggle() 插件使用 |
| INTERVAL | 值为 30 的全局变量 |
| setInterval() | 用于设置重复中断的函数 |
| clearInterval() | 用于停止重复中断的函数 |
| DoReflate() | 用于执行动画的子函数 |
| Resize() | 用于调整对象大小的插件 |

### 工作原理

此插件的工作方式与 Deflate() 插件非常相似，主要有两点不同。首先，如果 id 的 Deflated 属性不是 true，则插件返回，因为对象无法重新充气。以下是执行此操作的代码片段：

```
if (!O(id).Deflated) return
```

其次，DF_Count 不再从最大步数倒计到零，而是从 0 开始递增，因此在此插件中初始化为零（与 Deflate() 插件中分配给它的 msecs / INTERVAL 值不同）。DoReflate() 子函数使用以下语句在动画的每一帧中递增 DF_Count 属性（而不是像 Deflate() 的 doDeflate() 子函数中那样递减）：

```
if (O(id).DF_Count++ >= msecs / INTERVAL)
```

此插件将指示对象是收缩还是充气的 id 的 Deflated 属性设置为 false（而不是像 Deflate() 那样设置为 true），但其余代码几乎相同，因此有关详细信息，请参阅 Deflate() 的说明。

### 使用方法

您应仅在对象使用 Deflate() 插件收缩后，才在该对象上调用此插件。如果您尝试在尚未收缩的对象上使用它，插件将简单地返回。

以下示例扩展自 Deflate() 插件部分中的示例。它在图片前插入了一个 div，您可以将鼠标悬停在其上以收缩或恢复图片：

```
<span id='d'>Mouseover Me</span>
```

```
<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<img id='p3' src='photo3.jpg' />
```

```
<script>
window.onload = function()
{
Locate('p1', ABS, 0, 30)
Locate('p2', ABS, 160, 30)
Locate('p3', ABS, 320, 30)
O('d').onmouseover = down
O('d').onmouseout = up
function down()
{
Deflate('p1', 1, 0, 2000, 1)
Deflate('p2', 1, 1, 2000, 1)
Deflate('p3', 0, 1, 2000, 1)
}
function up()
{
    Reflate('p1', 1, 0, 2000, 1)
    Reflate('p2', 1, 1, 2000, 1)
    Reflate('p3', 0, 1, 2000, 1)
}
</script>
```

此示例用一对新函数 down() 和 up() 替换了对 Deflate() 插件的直接调用。这些函数附加到显示文本“鼠标悬停于此”的 span 的 onmouseover 和 onmouseout 事件上，因此当您将鼠标移到文本上时对象会收缩，当您移开鼠标时对象会恢复。

对两个插件的调用将其最后一个参数设置为 1。这是 interruptible 参数，因此已启用插件中断。这意味着示例非常灵敏，动画在将鼠标移入或移出 span 时立即发生，并考虑当前的收缩或恢复量，以平滑地逆转之前的动画。

### 插件

```
function Reflate(id, w, h, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            Reflate(id[j], w, h, msecs, interruptible, CB)
        return
    }

    if (!O(id).Deflated) return
    else if (O(id).DF_Flag)
    {
        if (!O(id).DF_Int) return
        else clearInterval(O(id).DF_ID)
    }
    else O(id).DF_Count = 0

    var stepw = O(id).DF_OldW / (msecs / INTERVAL)
    var steph = O(id).DF_OldH / (msecs / INTERVAL)

    O(id).DF_Flag = true
    O(id).Deflated = false
    O(id).DF_Int = interruptible
    O(id).DF_ID = setInterval(DoReflate, INTERVAL)
}
function DoReflate()
{
    if (w) ResizeWidth(id, stepw * O(id).DF_Count)
    if (h) ResizeHeight(id, steph * O(id).DF_Count)

    if (O(id).DF_Count++ >= msecs / INTERVAL)
```



{
    o[id].DF_Flag = false
    if (w) ResizeWidth( id, O(id).DF_OldW)
    if (h) ResizeHeight( id, O(id).DF_OldH)
    clearInterval(O(id).DF_ID)
    if (typeof CB == "FUNCTION") eval(CB)
}
}

## 插件 47 DeflateToggle()

如果使用此插件，您无需跟踪哪些对象已被或未被收缩，还能节省额外代码。在图 6-5 中，`Reflate()` 插件章节中的示例已更新为使用此插件。

### 关于插件

此插件在对象的收缩和展开状态之间切换。它接受以下参数：

- **id** 对象、对象 ID，或对象和/对象 ID 的数组
- **w** 如果为 true 或 1，对象的宽度将收缩或重新展开
- **h** 如果为 true 或 1，对象的高度将收缩或重新展开
- **msecs** 动画应耗费的毫秒数
- **interruptible** 如果为 true（或 1），此插件可被对同一对象的新调用中断；否则，如果为 false（或 0），则调用不可中断

![](img/faacab81da20861e0f8059a56e67dfa4_180_0.png)

图 6-5 图像会自动在展开和收缩状态之间切换。

### 变量、数组和函数

| j | 如果 id 是数组，用于对其建立索引的局部变量 |
|---|---|
| Deflated | id 的属性，如果 id 已收缩则为 true |
| Deflate() | 将对象收缩至 0 宽度和 0 高度的插件 |
| Reflate() | 将对象恢复至原始尺寸的插件 |

### 工作原理

此插件使用许多其他插件的标准递归技术来确定 id 是否为数组；如果是，则将数组的每个元素递归地传回同一函数以单独处理，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        DeflateToggle(id[j], w, h, msecs, interruptible, CB)
    return
}
```

之后只有两条语句，第一条用于测试 id 的 Deflated 属性。如果为 true，则表示对象已被（或正在）收缩，因此会调用 Reflate() 插件。否则，对象是展开的（或正在重新展开），因此会调用 Deflate() 插件，如下所示：

```
if (O(id).Deflated)    Reflate(id, w, h, msecs, interruptible, CB)
else                  Deflate(id, w, h, msecs, interruptible, CB)
```

### 使用方法

您可以使用此插件来替代同时调用 Deflate() 和 Reflate() 两个插件，并免去跟踪其收缩/展开状态的麻烦。以下代码与 Reflate() 章节中的前一个示例类似，但更短，因为它使用 DeflateToggle() 而非同时使用 Deflate() 和 Reflate() 两个插件：

```
<span id='d'>Mouseover Me</span>

<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<img id='p3' src='photo3.jpg' />

<script>
window.onload = function()
{
    Locate('p1', ABS, 0, 30)
    Locate('p2', ABS, 160, 30)
    Locate('p3', ABS, 320, 30)
    Deflate('p2', 1, 0, 1, 1)

    O('d').onmouseover = toggle
    O('d').onmouseout = toggle
function toggle()
{
    DeflateToggle('p1', 1, 1, 2000, 1)
    DeflateToggle('p2', 1, 0, 2000, 1)
    DeflateToggle('p3', 0, 1, 2000, 1)
}
</script>
```

为了增加多样性，我在 Locate() 插件的调用之后添加了一个对 Deflate() 的调用，以便第二张图片一开始就是收缩状态。请注意，我为该调用传递了 1 毫秒的值（允许的最快速度），因此从实际效果来看，它是即时的。

尝试将鼠标移入移出“Mouseover Me”文本，观察图片如何随之切换其收缩/展开状态，并在光标移入移出时平滑地在各种动画类型之间切换。

要充分了解此插件能为您做什么，您可能希望将动画时长从 2000 毫秒更改为其他值，将 interruptible 参数更改为 0，通过更改 w 和 h 参数来改变动画类型，或在不同位置使用不同的图片。

> 提示 请记住，第二个和第三个参数（w 和 h，用于指定是否修改宽度和/或高度）必须对对象的所有收缩、展开和切换操作保持一致，才能正确地收缩和展开。例如，如果您仅收缩对象的宽度，然后尝试仅展开其高度，则不会发生任何情况，因为高度未被收缩。在这种情况下，只有对象的宽度可以被展开。

### 插件

```
function DeflateToggle(id, w, h, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            DeflateToggle(id[j], w, h, msecs, interruptible, CB)
        return
    }

    if (O(id).Deflated)  Reflate(id, w, h, msecs, interruptible, CB)
    else                 Deflate(id, w, h, msecs, interruptible, CB)
}
```

## DeflateBetween()

此插件提供与 FadeBetween() 插件类似的功能，不同之处在于它以三种不同的方式（高度、宽度或宽度和高度）调整一对对象的大小，而不仅仅是从一个淡入淡出到另一个。此插件适合创建专业的幻灯片效果，或用于交换内容。在图 6-6 中，两张图片已被

![](img/faacab81da20861e0f8059a56e67dfa4_183_0.png)

图 6-6 通过收缩一个对象并展开另一个对象来交换两个对象

相互叠加，当较大的图片收缩时，较小的图片会展开，很快就会和原始图片一样大，而当原始较小的图片达到该大小时，原始图片早已消失。

### 关于插件

此插件通过同时收缩一个对象并展开另一个对象来交换两个对象。它需要以下参数：

- **id1** 对象、对象 ID，或对象和/对象 ID 的数组
- **id2** 对象、对象 ID，或对象和/对象 ID 的数组
- **w** 如果为 true 或 1，对象的宽度将收缩或重新展开
- **h** 如果为 true 或 1，对象的高度将收缩或重新展开
- **msecs** 动画应耗费的毫秒数
- **interruptible** 如果为 true（或 1），此插件可被对同一对象的新调用中断；否则，如果为 false（或 0），则调用不可中断

### 变量、数组和函数

| Deflate() | 将对象收缩至零宽度和零高度的插件 |
|---|---|
| Reflate() | 将对象恢复至先前尺寸的插件 |

### 工作原理

此插件仅针对第一个对象调用一次 `Deflate()`，针对第二个对象调用一次 `Reflate()`。

### 使用方法

要使用此插件，您需要确保第二个对象已被收缩。理想情况下，您还应通过将每个对象的位置样式设置为‘absolute’或‘relative’来将其从 HTML 中的位置释放出来。您可能还会将对象相互叠加。

以下示例完成了所有这些操作，并包含一个 span，您可以将鼠标移至其上以启动交换：

```
<span id='d'>Mouseover Me</span>
<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<script>
window.onload = function()
{
Locate(Array('p1', 'p2'), ABS, 0, 30)
Deflate('p2', 1, 1, 1, 0)

O('d').onmouseover = swap1
O('d').onmouseout = swap2

function swap1()
{
DeflateBetween('p1', 'p2', 1, 1, 1000, 1)
}

function swap2()
{
DeflateBetween('p2', 'p1', 1, 1, 1000, 1)
}
}
</script>
```

HTML 部分创建了一个带有文本“Mouseover Me”的 span，并显示两张图片。所有三个项目都有唯一的 ID。

在 <script> 部分，两张图片都被设置了‘absolute’位置样式，并使用 Locate() 插件的调用定位在横向 0 像素、纵向 30 像素处。然后使用 Deflate() 插件在最短时间内（1 毫秒）对第二张图片进行收缩，这几乎是即时的。

最后，div 的 onmouseover 和 onmouseout 事件按顺序附加到 swap1() 和 swap2() 函数，这些函数调用 DeflateBetween() 插件以在图片 1 和图片 2 之间交替切换，或从图片 2 切换回图片 1。

过渡被分配了 1000 毫秒（即 1 秒）来完成。由于 interruptible 参数设置为 1，您可以将鼠标移入移出“Mouseover Me”文本，以即时在显示一张图片或另一张图片之间切换。

您可能希望尝试更改 w 和 h 参数，以查看可以实现的各种不同效果。





## The Plug-in

```
function DeflateBetween(id1, id2, w, h, msecs, interruptible, CB)
{
    Deflate(id1, w, h, msecs, interruptible, CB)
    Reflate(id2, w, h, msecs, interruptible, CB)
}
```

## Zoom()

此插件在某些方面与 Deflate() 和 Reflate() 插件类似，但功能更强大，包括使用对象中心作为焦点进行放大和缩小，在缩放期间填充边距以保持相同的宽度和高度（确保其他对象不会因大小调整而受到干扰），以及指定结束宽度和高度。

在图 6-7 中，显示了四个图标，每个图标都将其鼠标事件附加到 Zoom() 插件，因此当鼠标悬停在它们上方时它们会放大，当鼠标移开时它们会缩小回原状。在图中，第二个图标当前处于放大状态。

## 关于插件

此插件会在一段时间内将对象在两组提供的宽度和高度之间进行缩放。它还可以填充对象以保持其整体尺寸，并支持三种不同的缩放样式。它需要以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组
- w 如果为 true 或 1，将缩放对象的宽度
- h 如果为 true 或 1，将缩放对象的高度
- fromw 对象应从中缩放的宽度
- fromh 对象应从中缩放的高度
- tow 对象应缩放到的宽度

![](img/faacab81da20861e0f8059a56e67dfa4_185_0.png)

图 6-7 鼠标悬停时缩放图标

- **toh** 对象应缩放到的高度
- **msecs** 动画应耗费的毫秒数
- **pad** 如果大于 0，对象将使用 CSS 填充进行填充（因此它始终保持相同的尺寸）；否则，如果为 -1，则不需要填充，并且 `id` 在缩放期间可能不会移动。如果 `pad` 为 0 或 null，则除了不应用填充外，对象在调整大小期间将移动以保持居中。
- **interruptible** 如果为 true（或 1），此插件可以被对同一对象的新调用中断；否则，如果为 `false`（或 0），则调用不可中断

## 变量、数组和函数

| Variable | Description |
| :--- | :--- |
| `j` | 如果 `id` 是数组，用于对其进行索引的局部变量 |
| `tox` | 包含最终水平偏移量的局部变量 |
| `toy` | 包含最终垂直偏移量的局部变量 |
| `midx` | 包含水平中心偏移量的局部变量 |
| `midy` | 包含垂直中心偏移量的局部变量 |
| `width1` | 包含对象左侧填充量的局部变量 |
| `width2` | `width1` 的副本，包含对象右侧填充量 |
| `height1` | 包含对象顶部填充量的局部变量 |
| `height2` | `height1` 的副本，包含对象底部填充量 |
| `stepw` | 包含每个步骤宽度变化量的局部变量 |
| `steph` | 包含每个步骤高度变化量的局部变量 |
| `INTERVAL` | 包含值 30 的全局变量 |
| `HID` | 包含值 'hidden' 的全局变量 |
| `ZO_W` | `id` 的属性，包含其当前宽度 |
| `ZO_H` | `id` 的属性，包含其当前高度 |
| `ZO_Flag` | `id` 的属性，如果正在进行缩放则设置为 `true` |
| `ZO_Int` | `id` 的属性，如果缩放可能被中断则设置为 `true` |
| `ZO_Count` | `id` 的属性，包含动画的当前帧号 |
| `ZO_IID` | `id` 的属性，包含使用 `clearInterval()` 取消中断所需的值 |
| `paddingLeft` | id 的 style.paddingLeft 属性 |
| `paddingTop` | id 的 style.paddingTop 属性 |
| `paddingRight` | id 的 style.paddingRight 属性 |
| `paddingBottom` | id 的 style.paddingBottom 属性 |
| `overflow` | id 的 style.overflow 属性 |
| `setInterval()` | 用于向另一个函数启动重复中断的函数 |
| `clearInterval()` | 用于停止重复中断的函数 |
| `Math.max()` | 用于返回两个值中最大值的函数 |
| `Math.floor()` | 用于删除浮点数小数点后的任何数字并返回整数的函数 |
| `Math.round()` | 用于将浮点数向上或向下舍入到最接近的整数的函数 |
| `DoZoom()` | 用于执行缩放动画的子函数 |
| `ZoomPad()` | 用于在缩放期间填充对象以使其保持相同尺寸的子函数 |
| `NoPx()` | 用于删除属性 'px' 后缀的插件 |
| `Px()` | 用于向值添加 'px' 后缀的插件 |
| `W()` | 用于返回对象宽度的插件 |
| `H()` | 用于返回对象高度的插件 |
| `X()` | 用于返回对象水平偏移量的插件 |
| `Y()` | 用于返回对象垂直偏移量的插件 |
| `GoTo()` | 用于将对象移动到新位置的插件 |
| `Resize()` | 用于调整对象尺寸的插件 |

## 工作原理

此插件相当长，因为它需要实现多个不同的目标，但如果您遵循此说明，您将看到它如何分解为易于消化的部分。但是，如果您只想使用它，则不需要了解此函数的工作原理，因此请不要被这篇冗长的评论所劝退。

到现在您应该已经非常熟悉第一部分代码了，因为它检查 id 是否为数组，如果是，则将每个元素递归传递给同一函数以单独处理，如下所示：

```
if (id instanceof Array) {
    for (var j = 0 ; j < id.length ; ++j)
        Zoom(id[j], w, h, fromw, fromh, tow, toh,
            msecs, pad, interruptible, CB)
    return
}
```

之后，需要保存对象当前 x 和 y 坐标的副本（如果尚未保存），如下所示：

```
if (typeof O(id).ZO_X == UNDEF)
{
    O(id).ZO_X = X(id)
    O(id).ZO_Y = Y(id)
}
```

typeof 运算符检查属性 ZO_X 是否已定义；如果未定义，则为其赋值，并为属性 ZO_Y 赋值，这些值取自插件的 X() 和 Y()。

### 如果当前未进行缩放

接下来，插件通过查看 id 的 ZO_Flag 属性来检查是否当前正在对其进行缩放。如果未进行缩放，则在开始缩放前需要初始化三个变量，如下所示：

```
if (O(id).ZO_Flag)
{
    O(id).ZO_W = Math.max(fromw, tow)
    O(id).ZO_H = Math.max(fromh, toh)
    O(id).ZO_Count = 0
}
```

前两条语句将 fromw、tow、fromh 和 toh 中的起始宽度和高度以及目标宽度和高度中较大的一个值分配给 id 的 ZO_W 和 ZO_H 属性。这为缩放的宽度和高度设置了默认值，以防只设置一个维度发生变化（因此，不变的维度将保留此值）。ZO_Count 属性也初始化为零。

### 如果正在进行缩放

如果正在进行缩放，则会检查 ZO_Int 属性。如果它不是 true，则插件可能不会被中断，因此会返回。接下来，通过调用 clearInterval() 函数停止重复中断。此外，因为中断可以对正在进行的缩放执行的唯一有用操作是反转缩放方向，因此将 id 的 ZO_Count 属性设置为其逆值。执行此操作的代码部分如下：

```
else
{
    if (O(id).ZO_Int) return
    else clearInterval(O(id).ZO_IID)
}
O(id).ZO_Count = (msecs / INTERVAL) - O(id).ZO_Count
```

如果缩放无法中断，则插件返回。否则，当前重复中断将被取消。

最后一条语句基于 msecs / INTERVAL 的结果，即使缩放持续 msecs 毫秒所需的步骤数。因此，例如，如果 ZO_Count 属性的值为 34 中的 10，那么要反转缩放，只剩下 10 个步骤即可返回到起始缩放级别。





## 设置变量

在此之后，需要设置一些局部变量（无论是否当前正在运行缩放），使用以下代码：

```javascript
var maxw = Math.max(fromw, tow)
var maxh = Math.max(fromh, toh)
var stepw = (tow - fromw) / (msecs / INTERVAL)
var steph = (toh - fromh) / (msecs / INTERVAL)
```

前两条语句使用 Math.max() 函数确定对象在缩放开始或结束时的最大宽度和高度，并将这些值存入 maxw 和 maxh。然后计算缩放每一帧之间的水平和垂直距离，并将其存入 stepw 和 steph。

初始设置过程的最后四条语句如下：

```javascript
O(id).overflow = HID
O(id).ZO_Flag = true
O(id).ZO_Int = interruptible
O(id).ZO_ID = setInterval(DoZoom, INTERVAL)
```

第一条确保如果对象被缩小至小于其内容，则不会溢出其边界。这不适用于图像，但对于可包含多种不同元素的对象（如 div 和 span）则必须执行。通过将 id 的 style.overflow 属性设置为 HID 中的值（即 'hidden'）来防止溢出。

接下来，将 ZO_Flag 属性设置为 true，以向此插件和其他插件指示 id 上正在进行缩放。ZO_Int 属性也被赋予 interruptible 中的值，如果此缩放可被中断，则该值为 true。

最后，以这样的方式调用 setInterval() 函数，即每隔 INTERVAL 毫秒调用一次 DoZoom() 子函数。该函数返回的结果存入 ZO_ID，以便以后可通过调用 clearInterval() 取消中断。

## DoZoom() 子函数

DoZoom() 子函数的工作是每次调用时稍微改变对象尺寸，以执行所需的大小调整。前三行计算新的宽度和高度并执行大小调整，如下所示：

```javascript
if (w) O(id).ZO_W = Math.round(fromw + stepw * O(id).ZO_Count)
if (h) O(id).ZO_H = Math.round(fromh + steph * O(id).ZO_Count)
Resize(id, O(id).ZO_W, O(id).ZO_H)
```

在第一行中，如果参数 w 为 true，则允许水平大小调整，因此 id 的 ZO_W 属性被赋予对象宽度所需的新值。该值通过将 stepw（动画每一步的变化量）乘以 ZO_Count（当前动画步骤编号），再加上 fromw 参数的值（对象原始宽度）来计算。如果缩放正在缩小 id，则向 fromw 添加负值，否则添加正值。

第二行做完全相同的操作，但针对对象的高度，并将结果放入 id 的 ZO_H 属性。如果 w 或 h 中任何一个不为 true，则在缩放期间不会调整该维度，并且插件中先前分配给 ZO_W 或 ZO_H 属性的值将作为默认值使用。第三行通过调用 Resize() 插件执行大小调整。

之后，将使对象居中所需的值放入 midx 和 midy，如下所示：

```javascript
var midx = O(id).ZO_X + Math.round((maxw - O(id).ZO_W) / 2)
var midy = O(id).ZO_Y + Math.round((maxh - O(id).ZO_H) / 2)
```

这些值通过获取对象的最大宽度和高度，然后从中减去其当前宽度和高度来计算。接着将这些值除以 2，以获取相对于对象左上角的偏移量，该偏移量已存储在 id 的 ZO_X 和 ZO_Y 属性中。

## 当 Pad 参数为 true 时

如果 pad 参数大于零，则此插件的调用代码将在 id 改变尺寸时对其进行填充，以便其保持相同的总体尺寸，因此依靠它的元素也将保持原位对齐。如果没有此设置，当 id 的宽度和高度发生变化时，周围的任何对象都可能移动以适应新尺寸。以下代码行调用 ZoomPad() 子函数以创建所需的填充：

```javascript
if (pad > 0) ZoomPad(Math.max(fromw, tow),
Math.max(fromh, toh), O(id).ZO_W, O(id).ZO_H)
```

这通过使用 Math.max() 函数找到对象从起始值 fromw、tow、fromh 和 toh 到结束值时的最大宽度和高度。然后将调整对象的填充，以便如果它将要放大，则预先在其周围放置填充，大小调整可向其中增长。或者，如果它将要缩小，则不添加填充，但随着对象缩小，会添加越来越多的填充以补偿尺寸的减小。总体结果是，当 pad 大于零时，id 始终将具有相同的总体尺寸（将其宽度和高度与填充相加时）。

否则，如果 pad 的值不是 -1，则移动 id 以保持其居中（如果 pad 是 -1，则不需要填充，也不希望移动 id）。

## 如果此插件由 DockBar() 插件调用

接下来，有一段仅由 DockBar() 插件使用的有趣代码，在第 8 章中介绍。它如下所示：

```javascript
else if (O(id).DB_Parent)
GoToEdge(O(id).DB_Parent, O(id).DB_Where, 50)
```

此代码检查 id 的 DB_Parent 属性。如果为 true，则表示插件是从 DockBar() 调用的，在这种情况下，将调用第 4 章中的 GoToEdge() 插件，以使 id 保持在 DB_Where 属性分配给它的边缘上。

如果此插件未作为 DockBar() 插件的一部分使用，则有必要保持 id 居中（除非 pad 参数为 -1，在这种情况下禁用居中）。当然，如果 id 通过将其 position 样式属性设置为 'absolute'、'relative' 或其他值而未从页面上脱离文档流，那么任何更改其位置的尝试都将被忽略（在这种情况下，保持对象居中的最佳方法是将 pad 设置为 true）。

但是，如果对象确实设置了 x 和 y 坐标，那么每次它缩小或放大时，其左上角都需要稍微移动以保持其中心居中，尽管使用填充的对象不会改变位置，因为它始终将具有相同的总体尺寸。

## 当动画完成时

要检查缩放是否完成，使用以下 if() 语句：

```javascript
if (O(id).ZO_Count >= (msecs / INTERVAL))
```

该语句递增 id 的 ZO_Count 属性，然后检查它是否大于或等于 msecs / INTERVAL 的结果（这给出了动画中的步骤数）。如果不是，则忽略 if() 语句的内容，子函数返回，并将在 INTERVAL 毫秒后再次调用。

否则，缩放已完成，并执行以下语句：

```javascript
var endx = O(id).ZO_X + Math.round((maxw - tow) / 2)
var endy = O(id).ZO_Y + Math.round((maxh - toh) / 2)
O(id).ZO_Flag = false
Resize(id, tow, toh)
clearInterval(O(id).ZO_ID)
```

前两行计算对象的最终顶部 x 和 y 位置，并将其放入 endx 和 endy。下一行将 id 的 ZO_Flag 属性设置为 false，以指示 id 上没有运行缩放。接下来，将对象调整为 tow 和 toh 中的最终宽度和高度，并通过调用 clearInterval() 停止正在运行的中断，将其传递给在调用 setInterval() 时存储的属性 ZO_ID。

之后，如果正在使用填充，则调用 ZoomPad() 来更新填充；否则，如果 pad 不是 -1，则调用 GoTo() 插件以确保 id 精确位于其最终位置 endx 和 endy：

```javascript
if (pad > 0) ZoomPad(fromw, fromh, tow, toh)
else if (pad == -1) GoTo(id, endx, endy)
```

然后，如果此插件是由 DockBar() 插件调用的，则将 id 移动到所需边缘的最终位置：

```javascript
if (O(id).DB_Parent) GoToEdge(O(id).DB_Parent, O(id).DB_Where, 50)
```

最后一条语句检查是否传递了 CB 参数，如果是，则调用 eval() 来执行它，如第 7 章中所述：

```javascript
if (typeof CB != UNDEF) eval(CB)
```

## ZoomPad() 子函数

ZoomPad() 子函数向 id 应用足够的 CSS 填充，以确保对象始终具有相同的总体尺寸。它接受四个参数：frw、frh、padw 和 padh。变量 frw 和 frh 包含 id 的初始宽度和高度，而 padw 和 padh 包含 id 所需的总体宽度和高度。





## 如何使用

幸运的是，使用此插件比描述它简单得多。要放大或缩小一个对象，只需将对象连同起始和结束尺寸传递给 Zoom()，如下所示：

```
Zoom(myobject, 1, 1, 100, 100, 20, 20, 1000, 0, 0)
```

此语句将 myobject 从宽 100 像素、高 100 像素缩小到仅 20 像素。你还可以将水平矩形变为垂直矩形，如下所示：

```
Zoom(myobject, 1, 1, 100, 10, 10, 100, 1000, 0, 0)
```

这将在 1000 毫秒内将 myobject 从 100×10 像素更改为 10×100 像素。

以下示例显示四个 86×86 像素的图标，宽度和高度均为 70×70 像素。然后你可以将鼠标悬停在它们上方，将它们放大到原始大小，再缩小回来：

```
<img id='i1' src='i1.gif' />
<img id='i2' src='i2.gif' />
<img id='i3' src='i3.gif' />
<img id='i4' src='i4.gif' />

<script>
window.onload = function() {
    var ids = Array('i1', 'i2', 'i3', 'i4')
    Zoom(ids, 1, 1, 86, 86, 70,70, 1, 1, 0)
    O(ids, 'onmouseover', 'up')
    O(ids, 'onmouseout', 'down')
}

function up() {
    Zoom(this, 1, 1, 70, 70, 86, 86, 200, 1, 1)
}

function down() {
    Zoom(this, 1, 1, 86, 86, 70, 70, 200, 1, 1)
}
</script>
```

HTML 的前四行显示图标并为它们分配唯一 ID。然后 <script> 部分根据这些 ID 创建数组 ids，下一行使用该数组将所有图标从 86×86 像素缩小到 70×70 像素。它传递 1 毫秒的值，因此更改几乎是即时的。

然后 on() 插件将 up() 和 down() 函数批量附加到所有这些图标的 onmouseover 和 onmouseout 事件上。在这些函数中，对 Zoom() 的调用将 pad 参数设置为 true，以便所有图标在缩放时都会填充，从而保持相同的总尺寸（因此周围图标在缩放期间不会移动）。

interruptible 参数设置为 true，以便每次缩放都可以在鼠标悬停在图标上方并离开时平滑中断和反转。

如果你想进行实验，请尝试将 pad 和 interruptible 参数的值更改为 false 或零，并查看在切换 w 和 h 参数的值（只要至少有一个保持 true 或 1）时会发生什么，以更改缩放类型。

## 插件

```
function Zoom(id, w, h, fromw, fromh, tow, toh,
 msecs, pad, interruptible, CB)
{
 if (id instanceof Array)
 {
 for (var j = 0 ; j < id.length ; ++j)
 Zoom(id[j], w, h, fromw, fromh, tow, toh,
 msecs, pad, interruptible, CB)
 return
 }

 if (typeof O(id).ZO_X == UNDEF)
 {
 O(id).ZO_X = X(id)
 O(id).ZO_Y = Y(id)
 }

 if (!O(id).ZO_Flag)
 {
 O(id).ZO_W = Math.max(fromw, tow)
 O(id).ZO_H = Math.max(fromh, toh)
 O(id).ZO_Count = 0
 }
 else
 {
 if (!O(id).ZO_Int) return
 else clearInterval(O(id).ZO_IID)
 }
 O(id).ZO_Count = (msecs / INTERVAL) - O(id).ZO_Count
}

var maxw = Math.max(fromw, tow)
var maxh = Math.max(fromh, toh)
var stepw = (tow - fromw) / (msecs / INTERVAL)
var steph = (toh - fromh) / (msecs / INTERVAL)

S(id).overflow = HID
O(id).ZO_Flag = true
O(id).ZO_Int = interruptible
O(id).ZO_IID = setInterval(DoZoom, INTERVAL)
```

```
function DoZoom()
{
    if (w) O(id).ZO_W = Math.round(fromw + stepw * O(id).ZO_Count)
    if (h) O(id).ZO_H = Math.round(fromh + steph * O(id).ZO_Count)

    Resize(id, O(id).ZO_W, O(id).ZO_H)

    var midx = O(id).ZO_X + Math.round((maxw - O(id).ZO_W) / 2)
    var midy = O(id).ZO_Y + Math.round((maxh - O(id).ZO_H) / 2)

    if (pad > 0) ZoomPad(Math.max(fromw, tow),
    Math.max(fromh, toh), O(id).ZO_W, O(id).ZO_H)
    else if (pad == -1) GoTo(id, midx, midy)

    if (O(id).DB_Parent)
    GoToEdge(O(id).DB_Parent, O(id).DB_Where, 50)

    if (O(id).ZO_Count >= (msecs / INTERVAL))
    {
    var endx = O(id).ZO_X + Math.round((maxw - tow) / 2)
    var endy = O(id).ZO_Y + Math.round((maxh - toh) / 2)
    O(id).ZO_Flag = false

    Resize(id, tow, toh)
    clearInterval(O(id).ZO_IID)

    if (pad > 0) ZoomPad(fromw, fromh, tow, toh)
    else if (pad == -1) GoTo(id, endx, endy)

    if (O(id).DB_Parent)
    GoToEdge(O(id).DB_Parent, O(id).DB_Where, 50)
    if (typeof CB != UNDEF) eval(CB)
    }
}
```

```
function ZoomPad(frw, frh, padw, padh)
{
    var left = Math.max(0, frw - Math.round(padw)) / 2
    var right = left
    var top = Math.max(0, frh - Math.round(padh)) / 2
    var bottom = top

    if (left != Math.floor(left))
    {
    left = Math.floor(left)
    right = left + 1
    }

    if (top != Math.floor(top))
    {
    top = Math.floor(top)
    bottom = top + 1
    }

    S(id).paddingLeft = Px(left)
    S(id).paddingRight = Px(right)
    S(id).paddingTop = Px(top)
    S(id).paddingBottom = Px(bottom)
}
```

## ZoomDown()

此插件会随时间将对象从当前大小缩小到零尺寸。它这样做的方式使得对象也可以使用以下插件 ZoomRestore() 缩放回来。图 6-8 显示了四个图标，它们的 onmouseover 事件已附加到此插件，并且在鼠标掠过后处于不同的缩放状态。

## 关于插件

此插件接受一个对象并将其缩小到零尺寸。它需要以下参数：

- **id** 对象、对象 ID 或对象和/或对象 ID 的数组
- **w** 如果为 true 或 1，将缩小对象的宽度
- **h** 如果为 true 或 1，将缩小对象的高度
- **msecs** 动画应花费的毫秒数
- **pad** 如果为 0，对象在调整大小期间会移动以保持居中。如果大于 0，对象在缩小过程中会使用 CSS 填充来保留其原始尺寸。如果为 -1，则不会应用填充，且对象在调整大小期间不会移动。
- **interruptible** 如果为 true（或 1），则此插件可以被对同一对象的新调用中断；否则，如果为 false（或 0），则调用不可中断

![](img/faacab81da20861e0f8059a56e67dfa4_196_0.png)

图 6-8 这些图标处于不同的缩小状态。





## 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
|---|---|
| ZO_Flag | id 的属性，如果正在对 id 进行缩放，则包含 true |
| ZO_Int | id 的属性，如果缩放可中断，则包含 true |
| ZO_OldW | 包含 id 之前宽度的属性 |
| ZO_OldH | 包含 id 之前高度的属性 |
| Zoomdown | id 的属性，如果已被缩小，则包含 true |
| Zoom() | 用于将对象从一种大小缩放到另一种大小的插件 |

### 工作原理

这个插件首先使用熟悉的代码，如果 `id` 是数组则遍历它，并递归调用自身以分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ZoomDown(id[j], w, h, msecs, pad, interruptible, CB)
    return
}
```

接下来，插件检查 `id` 上是否已有缩放正在进行，如果是，则检查该缩放是否可中断，如下所示：

```
if (O(id).ZO_Flag && O(id).ZO_Int) return
```

如果存在正在进行的缩放（由 `id` 的 `ZO_Flag` 属性确定）且无法中断（由 `id` 的 `ZO_Int` 属性确定），则插件返回。否则将执行以下代码：

```
else if (!O(id).ZO_OldW)
{
    O(id).ZO_OldW = W(id)
    O(id).ZO_OldH = H(id)
    O(id).ZO_X = X(id)
    O(id).ZO_Y = Y(id)
}
```

这将检查 `ZO_OldW` 属性是否存在。如果不存在，则 `id` 之前未被缩小过，因此其当前宽度和高度将存储在其 `ZO_OldW` 和 `ZO_OldH` 属性中。这些值通过 `W()` 和 `H()` 插件获得。此外，对象的坐标从 `X(id)` 和 `Y(id)` 读取并存储在 `ZO_X` 和 `ZO_Y` 属性中。

最后三条语句中的第一条将 `id` 的 `ZOOM` 属性设置为 `true`，以指示对象正在（或正在进行）缩小。然后将对象的位置重置为 `ZO_X` 和 `ZO_Y` 中存储的值（以处理对象具有奇数维度长度且有时会被一个像素干扰的情况），并调用 `Zoom()` 插件，将其传递给 id 的原始宽度和高度、新的零宽度和高度值，以及 pad 和 interruptible 的值，如下所示：

```
O(id).ZoomDown = true
GoTo(id, O(id).ZO_X, O(id).ZO_Y)
Zoom(id, w, h, O(id).ZO_OldW, O(id).ZO_OldH, 0, 0,
     msecs, pad, interruptible, CB)
```

## 如何使用

要使用此函数，请向其传递一个对象（或对象数组）并指定所需的缩小类型（是缩小水平轴、垂直轴还是两者），以及所需的毫秒数、是否使用填充以及缩放是否可中断，如下所示：

```
ZoomDown(myobject, 1, 1, 1000, 0, 0)
```

这将 myobject 从其当前尺寸在水平和垂直方向上缩小，历时 1000 毫秒。最后两个值指定不应使用填充，并且缩放不应可中断。

下面是一个示例，其中显示了四个图标，它们的 onmouseover 事件已附加到此插件：

```
<img id='i1' src='i1.gif' />
<img id='i2' src='i2.gif' />
<img id='i3' src='i3.gif' />
<img id='i4' src='i4.gif' />

<script>
window.onload = function()
{
    ids = Array('i1', 'i2', 'i3', 'i4')
    O(ids, 'onmouseover', 'down')

    function down()
    {
        ZoomDown(this, 1, 1, 500, 1, 1)
    }
}
</script>
```

HTML 的第一部分显示图像并为它们分配唯一 ID。<script> 部分从 ID 名称创建数组 ids，然后将其传递给 O() 插件，该插件将 down() 函数附加到它们的 onmouseover 事件。

down() 函数只是在鼠标经过时调用 ZoomDown() 来缩小每个图标。你会注意到，一旦图标被缩小，你仍然可以将鼠标移过它留下的空白空间来触发另一次缩放。这是因为 ZoomDown() 插件存储了每个对象的先前宽度和高度值。

与其允许这种混乱的行为，不如将以下插件 ZoomRestore() 附加到图标上，以便当鼠标移开时它们会缩放回原状。

## 插件

```
function ZoomDown(id, w, h, msecs, pad, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
        ZoomDown(id[j], w, h, msecs, pad, interruptible, CB)
        return
    }

    if (O(id).ZO_Flag && !O(id).ZO_Int) return
    else if (!O(id).ZO_OldW)
    {
        O(id).ZO_OldW = W(id)
        O(id).ZO_OldH = H(id)
        O(id).ZO_X = X(id)
        O(id).ZO_Y = Y(id)
    }

    O(id).Zoomdown = true
    GoTo(id, O(id).ZO_X, O(id).ZO_Y)
    Zoom(id, w, h, O(id).ZO_OldW, O(id).ZO_OldH, 0, 0,
    msecs, pad, interruptible, CB)
}
```

## ZoomRestore()

这是 ZoomDown() 的配套插件。使用它，可以随时间将先前缩小的对象恢复到其原始尺寸。在图 6-9 中，四个图标已显示，其 mouseover 事件附加到 ZoomDown() 插件，其 onmouseout 事件附加到此插件。

![](img/faacab81da20861e0f8059a56e67dfa4_199_0.png)

图 6-9 图标现在可以使用鼠标缩小和放大。

## 关于插件

此插件接受一个已缩小的对象，并随时间将其缩放回原始尺寸。它接受以下参数：

- **id** 一个对象、对象 ID，或对象和/或对象 ID 的数组
- **w** 如果为 true 或 1，对象的宽度将被放大
- **h** 如果为 true 或 1，对象的高度将被放大
- **msecs** 动画应花费的毫秒数
- **pad** 如果为 0，对象在调整大小期间将移动以保持居中。如果大于 0，对象将使用 CSS 填充进行填充，以在缩小时保留其原始尺寸。如果为 -1，则不会应用填充，并且对象在调整大小期间不会移动。
- **interruptible** 如果为 true（或 1），此插件可以在同一对象上的新调用中被中断；否则，如果为 false（或 0），则调用不可中断

## 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
| --- | --- |
| ZO_Flag | id 的属性，如果正在对 id 进行缩放，则包含 true |
| ZO_Int | id 的属性，如果缩放可中断，则包含 true |
| ZO_oldW | 包含 id 之前宽度的属性 |
| ZO_oldH | 包含 id 之前高度的属性 |
| Zoomdown | id 的属性，如果已被缩小，则包含 true |
| Zoom() | 用于将对象从一种大小缩放到另一种大小的插件 |

### 工作原理

此插件以熟悉的代码开始，如果 id 是数组则遍历它，并递归调用自身以分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
  for (var j = 0 ; j < id.length ; j++)
    ZoomRestore(id[j], w, h, msecs, pad, interruptible, CB)
  return
}
```

接下来，插件检查 id 上是否已有缩放正在进行，如果是，则检查该缩放是否可中断，如下所示：

```
if (O(id).ZO_Flag && O(id).ZO_Int) return
```

如果存在正在进行的缩放（由 id 的 ZO_Flag 属性确定）且无法中断（由 id 的 ZO_Int 属性确定），则插件返回。

还会检查 id 的 ZoomDown 属性，因为如果它不是 true，则对象未被缩小，因此插件也会返回。

最后两条语句将 id 的 ZoomDown 属性设置为 false，以指示对象正在（或正在进行）放大，然后调用 Zoom() 插件，将其传递给 id 的当前零宽度和高度、对象在 ZO_OldW 和 ZO_OldH 属性中之前保存的原始宽度和高度值，以及 pad 和 interruptible 的值，如下所示：

```
O(id).Zoomdown = false
Zoom(id, w, h, 0, 0, O(id).ZO_OldW, O(id).ZO_OldH,
    msecs, pad, interruptible, CB)
```

## 如何使用

要使用此函数，请向其传递一个已缩小的对象（或对象数组）并指定所需的放大类型（是放大水平轴、垂直轴还是两者），以及所需的毫秒数、是否使用填充以及缩放是否可中断，如下所示：

```
ZoomRestore(myobject, 1, 1, 1000, 0, 0)
```

这将在 1000 毫秒内将 myobject 的尺寸从零宽度和高度恢复到其原始值。最后两个值指定不应使用填充，并且缩放不应可中断。

以下示例扩展了之前的插件 ZoomDown()，以便在鼠标移开时将图标恢复到其原始大小：

```
<img id="i1" src="i3.gif" />
<img id="i2" src="i4.gif" />
<img id="i3" src="i5.gif" />
<img id="i4" src="i6.gif" />

<script>
window.onload = function()
{
    ids = Array('i1', 'i2', 'i3', 'i4')
    O(ids, 'onmouseout', 'down')
    O(ids, 'onmouseout', 'up')

    function down()
    {
        ZoomDown(this, 0, 1, 500, 1, 1)
    }

    function up()
    {
        ZoomRestore(this, 0, 1, 500, 1, 1)
    }
}
</script>
```




为本示例，我将调用的水平 w 参数设置为 0，这样只允许调整对象的高度。这样做的效果是，如果让图标完全缩小又放大回来，图标看起来会围绕其水平轴旋转。你也可以改为将垂直 h 参数设置为零（但不能两者都设为零），然后图标看起来会围绕其垂直轴旋转。

### 插件

```
function ZoomRestore(id, w, h, msecs, pad, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            ZoomRestore(id[j], w, h, msecs, pad, interruptible, CB)
        return
    }

    if ((O(id).ZO_Flag && !O(id).ZO_Int) || !O(id).Zoomdown)
        return

    O(id).Zoomdown = false
    Zoom(id, w, h, 0, 0, O(id).ZO_OldW, O(id).ZO_OldH,
        msecs, pad, interruptible, CB)
}
```

## 插件 52 ZoomToggle()

本章的最后一个插件将前面几个缩放插件整合为一个，它可以以三种不同的方式实现向下和向上的缩放。在图 6-10 中，显示了四个图标，每个图标都附加到此插件，并设置为当鼠标移入和移出时围绕其垂直轴缩放。

![](img/faacab81da20861e0f8059a56e67dfa4_202_0.png)

图 6-10 在四个不同图标上使用 ZoomToggle() 插件

### 关于插件

此插件切换对象的缩小状态。如果对象已缩小，则将其恢复到原始尺寸；否则，对象将缩小到零宽度和零高度。它需要以下参数：

- **id** 对象、对象 ID，或对象 ID 和/或对象 ID 的数组
- **w** 如果为 true 或 1，将缩放对象的宽度
- **h** 如果为 true 或 1，将缩放对象的高度
- **msecs** 动画应耗费的毫秒数
- **pad** 如果为 0，对象在调整大小期间将被移动以保持居中。如果大于 0，对象在缩小期间将使用 CSS 填充来保留其原始尺寸。如果为 -1，则不应用任何填充，且对象在调整大小期间不会被移动。
- **interruptible** 如果为 true（或 1），此插件可被同一对象上的新调用中断；否则，如果为 false（或 0），则该调用不可中断

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
|---|---|
| ZO_Flag | id 的属性，如果正在对 id 进行缩放，则包含 true |
| ZO_Int | id 的属性，如果缩放可中断，则包含 true |
| ZoomDown() | id 的属性，如果已缩小，则包含 true |
| ZoomDown() | 将对象缩小到零宽度和零高度的插件 |
| ZoomRestore() | 将对象恢复到原始尺寸的插件 |

### 工作原理

此插件以熟悉的代码开始，用于遍历 id（如果它是数组），并递归调用自身以分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ZoomRestore(id[j], w, h, msecs, pad, interruptible, CB)
    return
}
```

接下来，测试 id 的 ZO_Flag 属性。如果为 true，表示当前正在对 id 进行缩放，因此接着测试 ZO_Int 属性。如果不为 true，则当前缩放不可中断，因此插件返回，使用以下代码：

```
if (o(id).ZO_Flag && !o(id).ZO_Int) return
```

最后两条语句检查 id 的 Zoomdown 属性。如果不为 true，则对象未缩小，因此调用 ZoomDown() 插件；否则，对象已缩小，因此调用 ZoomRestore() 插件，如下所示：

```
if (!(id).Zoomdown) ZoomDown(id, w, h, msecs, pad, interruptible, CB)
else ZoomRestore(id, w, h, msecs, pad, interruptible, CB)
```

### 使用方法

使用此插件时，无需跟踪对象的缩小状态，因为你可以直接调用它，插件将决定对象是需要缩小还是放大。你只需指定缩放是否可以在水平或垂直方向（或两者）发生、缩放速度、是否对对象进行填充，以及缩放是否可中断，如下所示：

```
ZoomToggle(myobject, 1, 0, 750, 0, 0)
```

此语句将切换对象 myobject 的缩小状态，并仅允许缩放在其宽度上进行（因此对象看起来会围绕其垂直轴旋转）。缩放将耗时 750 毫秒，不会对 myobject 进行填充，且不可中断。

以下示例与前几个插件中的示例类似，显示了四个图标，并可以通过将鼠标移入和移出它们来控制它们的缩放状态：

```
<img id="i1" src="i6.gif" />
<img id="i2" src="i2.gif" />
<img id="i3" src="i1.gif" />
<img id="i4" src="i5.gif" />
<script>
window.onload = function()
{
    var id = Array('i1', 'i2', 'i3', 'i4')
    ZoomToggle(Array('i1', 'i3'), 1, 1, 1, 1, 0)
    O(id, 'onmouseout', 'toggle')
    O(id, 'onmouseout', 'toggle')
    function toggle()
    {
        ZoomToggle(this, 1, 0, 500, 1, 1)
    }
}
</script>
```

在 id 数组赋值后立即有一个对 ZoomToggle() 的额外调用，它切换第一个和第三个图标的缩小状态。这意味着当你将鼠标移过图标时，可以轻松看到 ZoomToggle() 效果，有些图标会缩放进入视图，而其他图标会缩小。我选择仅允许对对象的宽度进行缩放，以便图标看起来围绕其垂直轴旋转。

在第 7 章中，我将展示如何将一组插件连接或链接在一起，以及其他好东西，这样每个插件仅在前一个插件完成后才会被调用。这允许产生非常有创意且专业外观的动画效果，并进一步扩展用户交互。

> 不要忘记，虽然本章我主要关注图像，但所有插件都适用于任何类型的对象，因此你可以滑动、收缩和缩放 HTML 块或任何可放置在其中或是可见对象的内容。

### 插件

```
function ZoomToggle(id, w, h, msecs, pad, interruptible, CB)
{
  if (id instanceof Array)
  {
    for (var j = 0 ; j < id.length ; ++j)
      ZoomToggle(id[j], w, h, msecs, pad, interruptible, CB)
    return
  }

  if (O(id).ZO_Flag && !O(id).ZO_Int) return

  if (!O(id).Zoomdown) ZoomDown(id, w, h, msecs, pad, interruptible, CB)
  else ZoomRestore(id, w, h, msecs, pad, interruptible, CB)
}
```

# 第 7 章

## 链式调用与交互

在本章中，我将展示如何将本书中的许多插件链接在一起，以形成动作或动画序列。这些可以是你编写的用于创建惊艳开场效果的动画，也可以是用于执行简单动作（例如移动菜单元素）的小型链条。

链式调用也有助于确保一个动作在另一个动作之后执行。在 JavaScript 中这非常难以实现，因为它是事件驱动的，因此同时调用的插件通常会相互并行运行。然而，通过在许多插件末尾添加所谓的回调函数，一个插件可以设置为在完成时调用另一个插件——因此称为链式调用。

你还将学习如何在支持链式调用的函数上使用回调（就像一个迷你的两部分链条）。

## 53 Chain()、NextInChain() 和 CallBack()

这些插件是一组函数，使你可以排列一系列插件调用以按顺序运行，每个插件在完成时调用下一个。这是在 JavaScript 中创建惊艳动画效果的绝佳方法，你可能原本认为这种效果只能在 Java 或 Flash 等程序中实现。图 7-1 显示了一个球，它通过将四个对 Slide() 插件的调用链接在一起，被设置为在屏幕上弹跳。

### 关于插件

chain() 插件接受一个插件调用数组，然后将它们压入堆栈，以便每个调用可以一次弹出一个，并在前一个完成时执行。

它需要以下参数：

- **calls** 包含要调用的插件序列的字符串数组

表 7-1 列出了能够通过回调调用其他插件的插件。

![](img/faacab81da20861e0f8059a56e67dfa4_207_0.png)




| Chain() | DeflateToggle() | FadeToggle() | Repeat() | While() |
|---|---|---|---|---|
| CallBack() | Fade() | Hide() | Show() | Zoom() |
| ChainThis() | FadeBetween() | HideToggle() | Slide() | ZoomDown() |
| Deflate() | FadeIn() | Pause() | SlideBetween() | ZoomRestore() |
| DeflateBetween() | FadeOut() | Inflate() | WaitKey() | ZoomToggle() |

表 7-2 列出了可以通过回调由另一个插件调用的插件。在链序列的调用中不应包含任何其他插件（除非你使用 ChainThis() 插件，稍后将讨论），因为它们不会调用链中任何剩余的插件，因此序列可能会中断。但是，如果你在最后一条指令执行后放置对 NextInChain() 的调用，则始终可以将自己的插件包含在链中。

> **注意** 切勿尝试将 Chain()、Repeat() 或 While() 等任何插件插入链中，否则会出现“内存不足”、递归以及可能的其他错误。这些函数仅可用于创建不包含对自身调用的链。

通常不希望直接调用 NextInChain() 和 CallBack() 插件，尽管你可以使用后面提供的信息来这样做。

## 变量、数组和函数

| j | 用于遍历调用数组的局部变量 |
|---|---|
| CHAIN_CALLS | 在执行前存储链式插件的全局数组。 |
| push() | 将值推入数组的函数 |
| pop() | 从数组弹出值的函数 |
| eval() | 将字符串作为 JavaScript 代码求值的函数 |

## 工作原理

Chain() 插件获取存储在 calls 数组中的插件，并将它们全部推入全局 CHAIN_CALLS 数组。因为使用 JavaScript push() 和 pop() 函数时，最后推入数组的项目总是第一个被取出，如果按遇到的顺序将元素推入数组，它们都会以相反的顺序出来。因此，calls 数组是从末尾到开头遍历的，依次将每个元素推入 CHAIN_CALLS，如下所示：

| ChainThis() | FadeIn() | Inflate() | ZoomDown() |
|---|---|---|---|
| Deflate() | FadeOut() | Show() | ZoomRestore() |
| DeflateBetween() | FadeToggle() | Slide() | ZoomToggle() |
| DeflateToggle() | Hide() | SlideBetween() | |
| Fade() | HideToggle() | WaitKey() | |
| FadeBetween() | Pause() | Zoom() |

第一行是遍历 calls 数组的反向循环。第二行检查该元素中是否存有内容，如果有，第三行将其推入 CHAIN_CALLS 全局数组。

最后，调用 NextInChain() 插件（下文将讨论）以开始执行链。

> **注** JavaScript 的 push() 和 pop() 函数创建了所谓的 LIFO 堆栈，即后进先出（Last In First Out）。在这种系统中，最近推入的元素会先被弹出，而最先推入堆栈的元素是最后被弹出的。但在 Chain() 插件的情况下，需要一个 FIFO（先进先出）堆栈，这是通过将 calls 数组的内容以逆序推入堆栈来实现的，因此调用堆栈的执行顺序与最初传递给 Chain() 插件的数组中的顺序相同。

## NextInChain() 插件

NextInChain() 插件只需检查全局 CHAIN_CALLS 数组，如果还有要运行的链式调用，就弹出下一个并将其传递给 CallBack() 插件执行，如下所示：

```javascript
if (CHAIN_CALLS.length)
    CallBack(CHAIN_CALLS.pop())
```

## CallBack() 插件

此插件允许你在当前插件执行完毕后附加一个要调用的插件，如下所示：

```javascript
var insert = expr.lastIndexOf(')')
var left  = expr.substr(0, insert)
var right = expr.substring(insert)
var middle = "NextInChain()"

if (expr.substr(insert - 1, 1) != '(')
    middle = ', ' + middle

eval(left + middle + right)
```

这段代码的工作原理是将要调用的插件名称作为 CB 参数传递给支持该参数的函数调用。它通过获取传递给它的表达式，然后将链中的下一个调用作为最终参数插入到该表达式中来实现这一点。

为此，首先创建字符串变量 left、right 和 middle，其中 left 包含插入点之前的所有表达式，middle 是包含对 'NextInChain()' 插件引用的字符串，right 是插入点之后表达式的其余部分。对 'NextInChain()' 的引用在双引号内使用单引号，以确保在对字符串求值时，单引号字符串会被处理为字符串，而不是调用字符串中命名的函数的结果。

然后，如果紧挨在最终 ')' 之前的字符不是 ','，这意味着传递给 CallBack() 的表达式包含参数，因此变量 middle 是一个逗号和空格，前置到其前，以充当变量分隔符。否则，它保持其赋值的 'NextInChain()'。最后，将 left、middle 和 right 三个值连接起来，并传递给 eval() 函数。

以这种方式调用插件时，它会注意到 CB 参数不为空，因此会对其求值。在这种情况下，将调用 NextInChain() 插件。

> 注 以这种方式在 CB 中传递函数（或表达式）的名称，而不是简单地让插件直接调用 NextInChain()，目的是让你传递自己的表达式以作为回调执行。为此，你将表达式（或函数调用）放入字符串中，并将其作为 CB 参数传递给任何接受它的插件（列于表 7-1 中）。当被调用的插件完成时，你的表达式将被求值。

## ChainThis() 插件

此插件允许你获取一个不可链式的插件或函数（可以通过查看表 7-2 来确定），然后在链中使用它。代码非常简单，如下所示：

```
eval(expr)
NextInChain()
```

例如，假设对于链中的一条指令，你想要使用以下语句移动一个对象：

```
GoTo("myobject", x / 2, y + 100)
```

你可以通过使用 InsVars() 插件和 ChainThis() 将其转换为字符串，使此调用可链式，如下所示：

```
string = InsVars("ChainThis('GoTo(\"myobject\", #1, #2)'", x / 2, y + 100)
```

InsVars() 插件通过使用 #1 和 #2 等标记作为变量的占位符，并在主字符串之后传递变量或表达式，使将变量插入字符串变得容易。

如果随后将字符串 string 作为链中的一个元素传递给 Chain()（或 Repeat() 或 While()），则当轮到它时将执行 GoTo() 调用，并且程序流将传递到链中的下一项（如果有）。

此技术仅适用于在单个进程中从头到尾以过程方式工作的函数。如果在使用事件或中断完成其工作的函数上使用 Chain()，通常会得到非常意外的结果。

> **注** 使用 InsVars() 插件时，你可能会发现已用完双引号和单引号两层主要引号，需要第三层引号。这可以通过在引号前使用 \ 转义字符轻松实现，例如：" 或 \'。事实上，你会看到前面的示例语句在将 "myobject" ID 传递给 GoTo() 时使用了此技术，因为双引号已用于字符串的外部，而单引号用于传递给 CallBack() 的子字符串。

## 如何使用它们

要使用 Chain() 插件，你需要创建一个要链接在一起的插件调用数组，并且每个调用在放入数组之前必须组装成字符串。例如，假设你希望将以下调用添加到链中：

```
FadeOut(myobject, 1000, 0)
```

为此，你必须先将其转换为字符串，如下所示：

```
string1 = 'FadeOut( ' + myobject + ', 1000, 0)';
```

或者，如果你有一个更复杂的调用，如下所示：

```
Slide('a', width / 2, height / 2 - 50, width / 2 -20, height / 2, 500, 0)
```

那么它需要转换为字符串，如下所示：

```
string2 = "Slide(" + "a " + ", " + width / 2 + ", " + height / 2 - 50 + ", " + width / 2 - 20 + ", " + "height / 2, 500, 0)"
```

显然，这很快就会变得非常混乱，因此几乎总是更容易使用插件 15，InsVars()，如下面两个前面语句的更简单版本所示：

```
string1 = InsVars('FadeOut( '#1', 1000, 0)', myobject);
string2 = InsVars('Slide('#1', #2, #3, #4, #5, 500, 0)',
ball, width / 2, height / 2 - 50, width / 2 -20, height / 2)
```

在这两行中，参数列表只是被放在主字符串的末尾，每个值位置都替换为 #1、#2 等等，用于要插入的每个值。然后可以将这两个字符串放入链中，并使用以下语句启动链中的第一个项目：

```
Chain(Array(string1, string2))
```

第一条语句将字符串放入数组，然后将其传递给 Chain() 插件。下面是一个使用这些技术让球在浏览器中弹跳的示例：

```
<img id='ball' src='ball.png' />
```

```
<script>
```

```
window.onload = function()
```



```
{
Position('ball', ABS)
width = GetWindowWidth()
height = GetWindowHeight()
r = width - 100
b = height - 100
x = width / 2 - 50
y = height / 2 - 50

ch1 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", 0, y, x, 0)
ch2 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", x, 0, r, y)
ch3 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", r, y, x, b)
ch4 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", x, b, 0, y)

Chain(Array(ch1, ch2, ch3, ch4))
}
</script>
```

HTML 部分显示一个 100×100 像素的球体图像，然后 `<script>` 部分的第一行将球体的属性样式设置为 'absolute'，以便它可以被移动。

随后，计算并存储浏览器的宽度和高度到 width 和 height 变量中，然后将将球体放置到这些边缘所需的右侧和底部位置放入 r 和 b。这些值只是浏览器的宽度和高度减去球体各自 100 像素的宽度和高度。

还会计算变量 x 和 y，将其设置为使球体正好位于浏览器中心的坐标（需考虑其 100 像素的宽度和高度）。

接下来，使用 InsVars() 插件将四个 Slide() 插件调用组装成字符串。这些调用依次将球体从浏览器左侧中间滑动到顶部中间，然后到右侧中间，再到底部中间，最后返回左侧中间。

然后将这些调用字符串放入数组中，并传递给 Chain() 插件，让球体开始滚动（可以说是这样）。

> 注意 由于链式调用是通过单个全局数组实现的，同一时间只能运行一条插件链。你有时可以小心地创建一条链，将两个或多个独立的插件集交错在一起，使多个不同的动画看起来同时运行。但是，使用这种技术获得最佳效果需要反复试错。

## 直接使用 CallBack() 函数

CallBack() 插件通过在当前函数执行完毕后添加要回调的函数名称来实现其功能。只要你调用的插件支持链式调用，也可以这样做，如表 7-2 所示。

例如，如果你希望在 Deflate() 之后立即调用 Hide() 插件，可以使用如下代码：

```
Deflate(myobject, 1, 1, 500, 0, 'Hide(myobject)')
```

这会调用 Deflate() 插件，传入 myobject，并附带在 500 毫秒内将其收缩所需的参数，且插件不会被中断。然而，最后一个参数是对 Hide() 的调用，它被放在一个字符串中，因此传递的是字符串本身，而不是执行函数的结果。

如果在回调中传递的是对象 ID 而不是对象，则需要稍微调整语法，如下所示：

```
Deflate('myobject', 1, 1, 500, 0, "Hide('myobject')")
```

这样一来，在最终执行此回调字符串的 eval() 函数去除双引号后，单引号将保留下来，以指示 myobject 是一个表示对象 ID 的字符串，而不是对象名称。

这是一种快速简便的方法，用于在不组装链的情况下创建两部分链。但是请记住，它仅适用于可以插入链中的插件。

## 插件

```
function Chain(calls)
{
for (var j = calls.length ; j >= 0 ; --j)
if (calls[j])
CHAIN_CALLS.push(calls[j])
NextInChain()
}

function NextInChain()
{
if (CHAIN_CALLS.length)
CallBack(CHAIN_CALLS.pop())
}

function CallBack(expr)
{
var insert = expr.lastIndexOf('(')
var left = expr.substr(0, insert)
var right = expr.substr(insert)
var middle = "*NextInChain()"

if (expr.substr(insert - 1, 1) == '(')
middle = ', ' + middle

eval(left + middle + right)
}

function ChainThis(expr)
{
eval(expr)
NextInChain()
}
```

## Repeat()

除了将插件链在一起之外，你还可以使用 Repeat() 插件使一个或多个插件重复指定次数。在书籍等媒介中无法捕捉这些示例中的运动，因此图 7.2 显示了球体（略显灰暗）在使用此插件创建的动画的不同重复中被捕捉到的状态。

### 关于插件

此插件允许你重复一系列操作任意次。它需要以下参数：

- number 链应重复的次数
- calls 包含要调用的插件序列的字符串数组

### 变量、数组和函数

| 变量 | 说明 |
|---|---|
| j | 用于计算重复次数的局部变量 |
| temp | calls 数组的局部副本 |
| concat() | 用于合并两个或多个数组的函数 |
| Chain() | 用于将一组插件链在一起的插件 |

### 工作原理

此插件获取 calls 数组并对其进行足够多的复制，以便有 number 份 calls 副本，如下所示：

```
var temp = calls
for (var j = 1 ; j < number ; ++j)
    calls = calls.concat(temp)
Chain(calls)
```

图 7.2 你可以多次重复一条链。

![](img/faacab81da20861e0f8059a56e67dfa4_214_0.png)

首先，将 calls 的副本赋给局部数组 temp，然后 concat() 函数将 temp 的内容与 calls 合并，直到总共有 number 份副本。最后，调用 Chain() 插件来启动第一个调用。

## 如何使用

使用此插件与调用 Chain() 相同，只是你还需传递一个额外参数来指定链应重复的次数。

以下示例对 Chain() 和 NextInChain() 插件部分中的示例进行了略微修改，使球体在浏览器中弹跳 10 次：

```
<img id="ball" src="ball.png" />
<script>
window.onload = function()
{
    Position("ball", ABS)
    width = GetWindowWidth()
    height = GetWindowHeight()
    r = width - 100
    b = height - 100
    x = width / 2 - 50
    y = height / 2 - 50

    ch1 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", 0, y, x, 0)
    ch2 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", x, 0, r, y)
    ch3 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", r, y, x, b)
    ch4 = InsVars("Slide('ball', #1, #2, #3, #4, 500, 0)", x, b, 0, y)
    Repeat(10, Array(ch1, ch2, ch3, ch4))
}
</script>
```

## 插件

```
function Repeat(number, calls)
{
    var temp = calls

    for (var j = 1 ; j < number ; ++j)
        calls = calls.concat(temp)

    Chain(calls)
}
```

## While()

有时，你可能会发现让一条插件链在某个条件为真时不断重复很方便：例如，如果没有按键或未单击鼠标。使用此插件，你可以提供一个测试条件和一条链，只要条件返回 true，链就会不断重复。

图 7-3 显示了一艘帆船的动画，它会慢慢淡入视野，航行穿过浏览器，然后再次淡出。在每次航行之前，都会检查全局变量 KEY_PRESS，并在按下空格键时重复动画。

## 关于插件

此插件接受一个表达式和一组语句数组，如果表达式的求值结果为 true，则将这些语句链在一起。它需要以下参数：

- `expr` 包含可求值为 `true` 或 `false` 的表达式的字符串
- `calls` 包含要放入链中的插件序列的字符串数组

### 变量、数组和函数

| temp | 用于从 calls 数组中重构字符串的局部字符串变量 |
| --- | --- |
| j | 用于遍历 calls 数组的局部变量 |
| eval() | 用于求值 JavaScript 表达式的函数 |
| replace() | 用于替换字符串部分内容的函数 |
| substr() | 用于返回字符串部分内容的函数 |
| push() | 用于将值推入数组的函数 |
| InsVars() | 用于向字符串插入值的插件 |
| Chain() | 用于将插件序列链在一起的插件 |

## 工作原理

此插件位于 if () 语句中，并且仅当传入的 expr 字符串值求值为 true 时才会完成，如下所示：

```
if ( eval(expr) )
```

图 7-3 船会一直航行，直到按下空格键。

![](img/faacab81da20861e0f8059a56e67dfa4_216_0.png)





如果是这种情况，会创建局部字符串 temp，并使用局部变量 j 作为索引遍历 calls 数组。这样做是因为链式重复的方式是不断将整个链作为新链的单个语句传递。要理解这一点，请考虑以下伪代码：

```
if expr is true then-
    Add this statement to a chain
    Also add this statement
    Then add this statement
    Now add all of the above including the if statement to the chain
```

这里发生的情况与 While() 插件中的代码所做的相同。它首先计算表达式，如果为真，则将其传递的所有语句发送到 Chain() 插件。然后它还会发送所有前面的语句，以便在第一个序列执行完毕后，if() 语句及其关联的调用会再次出现，并再次传递给 While() 插件进行处理。

## 如何将对 While() 的额外调用添加到链中

本质上，前面的操作是将对 While() 的调用作为链中的一项添加进去。为此，从 calls 数组中提取每个元素并将其追加到字符串 temp。

这是因为稍后将被调用的 Chain() 插件不接受本身就是数组的数组元素。相反，此类元素必须是字符串值，稍后将通过调用 eval()（由 NextInChain() 插件执行，发生在语句轮到执行时）转换为数组。创建 temp 的代码如下：

```
var temp = '' ;
for (var j = 0 ; j < calls.length ; ++j)
    temp += '"' + calls[j].replace(/"/g, '\\"') + '",
```

每次循环时，都会提取 calls[j] 中的值，并使用 replace() 函数转义任何双引号，将其从 " 更改为 \"。因为每个字符串段的开头和结尾都会添加一个双引号（后跟一个逗号），所以字符串内部出现的任何未转义的双引号都会与外部引号冲突并导致语法错误，就像以下语句会失败一样：

```
string = "She said "Hello""
```

带有转义双引号的此语句的正确版本是：

```
string = "She said \"Hello\""
```

## 组装后的字符串

假设 chain 包含以下两个字符串：

```
FadeOut('obj', 50, 0)
FadeIn('Obj', 50, 0)
```

经过前面代码处理后，它将变成以下字符串：

```
"FadeOut('obj', 50, 0)", "FadeIn('obj', 50, 0)",
```

现在我们有一个字符串，可以与包含 Array() 单词的另一个字符串合并，在删除最后一个逗号后看起来如下：

```
Array("FadeOut('obj', 50, 0)", "FadeIn('obj', 50, 0)")
```

然后可以使用 eval() 函数将此字符串求值回数组。如前所述，需要删除最后一个逗号，这是通过以下代码行完成的，它使用 substr() 函数将其修剪掉：

```
temp = temp.substr(0, temp.length -1)
```

temp 中的新字符串现在已准备好转换为最终字符串，以作为链的一部分添加到 calls 数组中，这是通过以下语句完成的：

```
calls.push(InsVars("While ('#1', Array(#2)", expr, temp))
```

这使用 InsVars() 插件将 expr 中的值和 temp 中刚刚组装的字符串插入到传递给 push() 调用的字符串中。

在前面的 calls.push() 语句中，如果 expr 的内容只是数字 1（一个始终为真的表达式），则整个新字符串将如下所示：

```
While('1', Array("FadeOut('obj', 50, 0)", "FadeIn('obj', 50, 0)"))
```

如您所见，这是对 While() 插件本身的一个格式完美的调用，事实上，它将始终与您的代码在第一种情况下对插件所做的调用完全相同。

## 如何使用它

使用此插件比解释其工作原理要简单得多。您只需调用 While()，将其传递一个字符串表达式和一个要在表达式求值为真时链式调用的调用数组，如下所示：

```
var c = 0
While("c++ < 3", Array("FadeIn('obj', 50, 0)", "FadeOut('obj', 50, 0)"))
```

在这里，变量 c 被赋值为 0，然后调用 While()，将其传递表达式 c++ < 3。每次链重复时，c 的值都会递增，直到达到 3，此时表达式将求值为假，因此 While() 将结束。在此示例中，对象 'obj' 将闪烁三次，然后变得不可见。

下面是一个更有趣的示例，它动画化了一艘在海上航行的船，包括淡入淡出等效果：

```
<div id='sea'></div>
<img id='ship' src='ship1.png' />
<script>
window.onload = function()
{
    width = GetWindowWidth()
    height = GetWindowHeight()
    x = width - 200
    y = height - 150

    Locate("sea", ABS, 0, height - 50)
    Resize("sea", width, 50)
    S(document.body).backgroundColor = '#b7d4dc'
    S("sea").backgroundColor = '#90a5a6'
    Locate("ship", ABS, 0, y)

    While("KEY_PRESS != ' '",
        Array(
            "FadeIn('ship', 500, 0)",
            "InsVars('Slide('ship', #1, #2, #3, #4, 5000,0)', 0, y, x, y),
            "FadeOut('ship', 500, 0)",
            "InsVars('CallBack("GoTo('ship', #1, #2)")', 0, y)
        )
    )
}
</script>
```

这两行 HTML 设置了一个 div 来表示大海，并显示一艘帆船的图片。接下来，`<script>` 部分首先获取浏览器的宽度和高度，并将 `x` 和 `y` 设置为帆船在调用 `Slide()` 插件时使用的值。

之后，大海被赋予“绝对”属性，以便可以将其放置在精确位置，然后调整大小，使其占据浏览器底部 50 像素。为了表示天空和海洋的颜色，`document.body` 对象的背景颜色被更改，而“sea”对象的背景颜色也被更改。最后，船被定位在起始位置 0, y。

本示例的最后部分是 `While()` 语句，它传递以下表达式：

"KEY_PRESS != ' '"

KEY_PRESS 是一个全局变量，会自动设置为最后按下的键的值，因此此表达式将在按下空格键之前一直返回 true。

调用链中的前三个语句很明显；它们让船淡入，在浏览器中移动，然后淡出。然而，最后一个调用更有趣一些，因为它是使用 `CallBack()` 插件将一个不可链式的插件（在此例中为 `GoTo()`）转换为可链式插件的示例，仅针对这一次调用。

它使用 `InsVars()` 插件将变量和值插入到包含 `GoTo()` 调用的字符串中。然后将此字符串放在 `CallBack()` 调用内，使其变得可链式。

因此，第四个语句将船移回起始位置，为它的下一次航行做准备——前提是空格键仍未被按下。

注意 因为传递给 While() 语句的表达式仅在每个调用链开始时进行测试，所以整个链总会在停止前执行完毕。如果您需要比这更精确的控制，可以始终清空全局数组 CHAIN_CALLS（它包含链中的所有项目）。这将在当前语句执行完毕后停止链，可以通过执行语句 CHAIN_CALLS.length = 0 来完成。如果您需要对用户输入做出更快速的反应，While() 语句不是您最好的插件选择，而应该考虑创建一些事件驱动的代码。

## 插件

```
function While(expr, calls)
{
    if (eval(expr))
    {
        var temp = '';
        for (var j = 0 ; j < calls.length ; ++j)
            temp += '"' + calls[j].replace(/"/g, '\\"') + '",';
        temp = temp.substr(0, temp.length - 1);
        calls.push(InsVars("While('#1', Array(#2)", expr, temp));
        Chain(calls);
    }
}
```

## Pause()

在动画过程中，您经常需要让它暂停一段时间，可以使用 Pause() 插件来实现。使用它，您可以指定以毫秒为单位的时间段，直到链中的下一个插件被调用。在图 7-4 中，前一个插件 While() 的示例在链中插入了几个额外命令，这些命令将缩放

图 7-4 JavaScript 中的插件：Windows Internet Explorer 将时间延迟插入链中

![](img/faacab81da20861e0f8059a56e67dfa4_220_0.png)





当飞船到达浏览器中心时将其缩小，然后暂停 1 秒，再将其放大以继续其旅程。

## 关于插件

此插件在链中的命令之间暂停指定的时间长度。它接受以下参数：

- wait 暂停的时间长度（以毫秒为单位）

## 变量、数组和函数

| setTimeout() | 在未来某个时间点创建单个中断的函数 |
| NextInChain() | 运行链中下一个命令的插件（如果存在）|

## 工作原理

此插件非常简单直接。它只是调用 SetTimeout() 函数，使其在 wait 毫秒过期后调用 NextInChain() 插件。

由于链中的命令通过 NextInChain() 插件相互链接，这是运行链中下一个命令的唯一方式。通过设置在未来某个时间发生超时，链将不会继续执行，直到该超时发生并且调用了 NextInChain()。

与 SetInterval() 函数不同，setTimeout() 设置一个单个中断，一旦发生就将其忘记，因此无需清除它。

## 使用方法

要使用此插件，请将类似下面的字符串插入到链命令数组中，该字符串将在未来 1.5 秒创建一个事件以恢复链的执行：

> "Pause(1500) "

下面是一个有趣的示例，说明了如何使用 Pause()：将前一个插件 While() 中的飞船在到达浏览器中心时缩小，然后暂停一秒，再将其放大，让飞船继续其航程：

```
<div id="sea"><div>
<img id="ship" src='ship.png' />
<script>
window.onload = function()
{
    width = GetWindowWidth()
    height = GetWindowHeight()
    x = width - 200
    y = height - 150
    mid = width / 2 - 100
    Locate('sea', ABS, 0, height - 50)
    Resize('sea', width, 50)
    $(document.body).backgroundColor = '#b7d4dc';
    $('sea').backgroundColor = '#90a5a6';
    Locate('ship', ABS, 0, y)

    While('KEY_PRESS != \n ""',
    Array(
    "FadeIn('ship', 500, 0)",
    "InsVars('Slide('ship', 0, 0, #1, #2, #1, 2500,0)', y, mid)",
    "ZoomDown('ship', 1, 1, 250, 0, 0)",
    "Pause(1000)",
    "ZoomRestore('ship', 1, 1, 250, 0, 0)",
    "InsVars('Slide('ship', #1, #2, #3, #2, 2500,0)', mid, y, x)",
    "FadeOut('ship', 500, 0)",
    InsVars("CallBack('goto('\\ship\\', 0, #1)')", y)
    )
    )
</script>
```

与前一个示例相比，更改已以粗体突出显示。如您所见，主要区别是在 ZoomDown() 和 ZoomRestore() 调用之间插入了对 Pause() 的调用。用于移动飞船的 Slide() 命令也已分为两部分，并使用变量 mid 表示飞船行程的中点。

> 注意：如果您已经知道值且不需要使用表达式进行计算（或从变量中获取它们），则无需使用 InsVars() 插件将它们插入字符串，因为您可以直接将值放入字符串中，就像我在 FadeIn()、ZoomDown()、Pause()、ZoomRestore() 和 FadeOut() 调用中所做的那样。

## 插件

```
function Pause(wait)
{
setTimeout("NextInChain()", wait)
}
```

## WaitKey()

此插件可用于在链中插入一个暂停，以等待按键。在图 7-5 中，链已暂停并正在使用此插件等待按键。

## 关于插件

此插件会停止链的执行，直到按下按键。它不需要任何参数。

### 图 7-5

链正在等待按键

![](img/faacab81da20861e0f8059a56e67dfa4_223_0.png)

## 变量、数组和函数

| KEY_PRESS | 包含上次按键值的全局变量 |
| INTERVAL | 包含值 30 的全局变量 |
| GetLastKey() | 返回上次按键值的插件 |
| NextInChain() | 运行链中下一个命令的插件 |
| DoWaitKey() | 在允许链继续执行之前等待按键的子函数 |
| SetTimeout() | 在未来某个时间创建对另一个函数的单次调用的函数 |

## 工作原理

此插件首先调用 GetLastKey() 函数，该函数会删除任何已按下的键，并使全局变量 KEY_PRESS 包含空字符串。接下来，调用 setTimeout() 函数以在 INTERVAL 毫秒后创建对 DoWaitKey() 子函数的中断调用。以下是这两条语句的代码：

```
GetLastKey()
setTimeout(DoWaitKey, INTERVAL)
```

当调用 DoWaitKey() 子函数时，它会检查 KEY_PRESS 的值，如果它不再是空字符串，则会调用 NextInChain() 插件以允许链中的下一个命令运行（如果存在）。

否则，如果没有按下任何键，则会再次调用 setTimeout()，该函数会在再过 INTERVAL 毫秒后调用 DoWaitKey() 以查看是否按下了按键，使用以下代码：

```
if (KEY_PRESS == '') NextInChain()
else setTimeout(DoWaitKey, INTERVAL)
```

因此，如果有按键，在调用 NextInChain() 后子函数将返回，除非再次调用 WaitKey()，否则不会再次被调用；否则，DoWaitKey() 将每隔 INTERVAL 毫秒被重复调用，直到按下按键为止。

## 使用方法

要使用此插件，需要将其作为字符串插入到链命令数组中，如下所示：

```
"WaitKey()"
```

然后，您可以选择忽略按下的键，或让链中后面的命令使用 GetLastKey() 插件返回该键并使用它。

以下示例用“按任意键”消息替换了 Pause() 插件部分中前一个示例有些古怪的缩小再放大效果，该消息会淡入，等待按键，然后再淡出——让飞船继续其航程：

```
<div id='sea'></div>
<img id='ship' src='ship.png' />
<span id='note'><font size='5'>Press any key</font></span>
```

```
<script>
window.onload = function()
{
    width = GetWindowWidth()
    height = GetWindowHeight()
    x = width - 200
    y = height - 150
    mid = width / 2 - 100

    Locate('sea', ABS, 0, height - 50)
    Resize('sea', width, 50)
    $(document.body).backgroundColor = '#b7d4dc'
    $('sea').backgroundColor = '#f90a5a'
    Locate('ship', ABS, 0, y)
    Locate('note', ABS, 0, y + 115)
    CenterX('note')
    Opacity('note', 0)

    While('KEY_PRESS' != '',
    Array(
        "FadeIn('ship', 500, 0)",
        "InsVars('Slide('ship', 0, 0, #1, #2, #1, 2500,0)", y, mid),
        "FadeIn('note', 1000, 0)",
        "WaitKey()",
        "FadeOut('note', 1000, 0)",
        "InsVars('Slide('ship', #1, #2, #3, #2, 2500,0)", mid, y, x),
        "FadeOut('ship', 500, 0)",
        "InsVars('CallBack('GoTo('\\ship\\', 0, #1')')", y)
    ))
}
</script>
```

与上一个示例相比，差异已以粗体突出显示。在 HTML 部分，添加了带有消息文本的新 span。在 <script> 部分，将 span 移动到稍后将显示它的位置，并将其不透明度设置为零以使其不可见。

最后，在命令链中，之前的缩放指令已被替换为对 FadeIn()、WaitKey() 和 FadeOut() 的调用。

如果在显示消息时按下除空格键以外的任何键，飞船将继续其航程并继续循环重复。但是，如果按下的键是空格键，则 While() 命令开头的表达式将计算为 true，链将停止重复。

## 插件

```
function WaitKey()
{
  GetLastKey()
  setTimeout(DoWaitKey, INTERVAL)
}

function DoWaitKey()
{
  if (KEY_PRESS != '') NextInChain()
  else setTimeout(DoWaitKey, INTERVAL)
}
```

## Flip()

此插件提供专业的翻转效果，看起来会将对象旋转以显示其背面。提供三种不同的旋转效果，这使其成为在网页上提供有趣视觉效果和提供更多信息的绝佳方式。

在图 7-6 中，阿尔伯特·爱因斯坦的照片附加到鼠标事件上，因此当鼠标悬停在图像上时，它会翻转以显示更多信息。无法在书籍媒介中向您展示此效果，但请将图像视为正面有图片、背面有更多信息的交易卡或类似卡片。图 7-7 显示了鼠标悬停时图像的“背面”。

![](img/faacab81da20861e0f8059a56e67dfa4_225_0.png)

图 7-6
当鼠标悬停时，此网页中的图像可翻转。





Figure 7-7 当鼠标悬停在图像上时，图像会平滑地翻转。

![](img/faacab81da20861e0f8059a56e67dfa4_226_0.png)

## 关于插件

此插件接受两个对象，并对其进行动画处理，使它们看起来像是背靠背连接在一起一样翻转过来。它需要以下参数：

- id1 一个对象或对象ID——它不能是数组
- id2 一个对象或对象ID——它不能是数组
- w 如果为 true 或 1，则会翻转宽度
- h 如果为 true 或 1，则会翻转高度
- msecs 翻转所需的毫秒数
- pad 如果设置，对象在翻转过程中会被填充以保持其整体尺寸

## 变量、数组和函数

| 变量/属性 | 说明 |
|---|---|
| swap | 局部字符串变量，包含适合 InsVars() 使用的命令字符串，用于向链中添加对 VisibilityToggle() 的调用 |
| fast | 局部字符串变量，包含适合 InsVars() 使用的命令字符串，用于向链中添加对 ZoomToggle() 的 1 毫秒调用 |
| slow | 局部字符串变量，包含适合 InsVars() 使用的命令字符串，用于向链中添加长度为 msecs / 2 的对 ZoomToggle() 的调用 |
| ZO_Flag | id1 和 id2 中任一或两者的属性，如果对象上已有缩放操作正在进行，则会设置该属性 |
| CallBack() | 插件，用于启用将任何命令添加到链中 |
| VisibilityToggle() | 插件，用于切换对象的可见性 |
| ZoomToggle() | 插件，用于切换对象的缩放状态 |
| Chain() | 插件，用于启动一系列调用的执行链 |

## 工作原理

此函数首先检查 id1 和 id2 的 ZO_Flag 属性状态。如果其中任一为 true，表示对象上已有缩放操作正在进行，因此函数返回，如下所示：

```
if (o(id1).ZO_Flag || o(id2).ZO_Flag) return
```

接下来，创建三个局部字符串变量，以保持代码整洁并防止任何行换行。它们也很高效，因为每个字符串都会被使用两次。这些是赋值语句：

```
var swap = "ChainThis('VisibilityToggle('"#1"','')")"
var fast = "ZoomToggle('*1', #2, #3, #4, 0)"
var slow = "ZoomToggle('*1', #2, #3, #4, #5, 0)"
```

变量 swap 被赋予一个适合的字符串，用于在链中启用 VisibilityToggle() 插件（通过 ChainThis() 插件实现）。字符串 fast 和 slow 包含用于向 ZoomToggle() 插件发送调用的字符串，其中一个耗时 1 毫秒（因此几乎是瞬时的），另一个耗时指定的时间。

字符串中的 #1、#2 等等是变量或值占位符。当这些字符串传递给 InsVars() 插件时，这些占位符将被也传递给它的值或变量所替换。

插件中的最终调用是对 Chain() 插件的调用，向其传递一系列六个命令，这些命令都通过 InsVars() 插件来将字符串与变量组合，如下所示：

```
Chain(Array(
    InsVars(slow, id1, w, h, msecs / 2, pad),
    InsVars(fast, id2, w, h, pad),
    InsVars(swap, id2),
    InsVars(slow, id2, w, h, msecs / 2, pad),
    InsVars(swap, id1),
    InsVars(fast, id1, w, h, pad)
))
```

我将代码分成列排列，以便您更清楚地看到正在传递的值。命令序列执行以下六个步骤：

- 1. 在 msecs 指定时间的一半内将 id1 缩小。这执行翻转动画的第一半。
- 2. 在 1 毫秒的时间内将 id2 缩小。这确保 id2 快速缩小，以便稍后可以以正常速度缩放。
- 3. 切换 id2 的可见性（从隐藏变为可见）。在 id2 被缩小后，这使得将其设置为可见以准备缩放变得安全。
- 4. 在 msecs 指定时间的一半内将 id2 放大。这执行翻转动画的第二半。
- 5. 切换 id1 的可见性（从可见变为隐藏）。这通过使 id1 不可见来整理翻转后的状态。
- 6. 在 1 毫秒的时间内将 id1 放大。一旦不可见，id1 就会被放大回来，此时对象处于可以反向翻转的状态。

## 使用方法

要创建翻转动画，您首先需要两个尺寸相等的对象。然后必须将它们相互叠加，并关闭第二个对象的可见性属性，使用如下代码：

```
idc = Array('a', 'b')
Locate(idc, ABS, 10, 10)
VisibilityToggle('b')
Flip('a', 'b', 1, 0, 1000, 0)
```

这段代码获取两个 ID 为 'a' 和 'b' 的对象，将它们的名称放入数组 idc 中，然后通过调用 Locate() 插件将它们定位到绝对位置 10,10。对象 'b' 的可见性随后由 VisibilityToggle() 插件关闭。最后，Flip() 插件被调用，传入这两个对象，并设置为仅翻转宽度（因此翻转将围绕垂直轴扭转）。指定的时间为 1000 毫秒，且不使用填充。

以下是一个示例，创建一个关于广义相对论的迷你网页，其中包含一张阿尔伯特·爱因斯坦的照片，当您将鼠标悬停在其上时，照片会翻转，揭示背面的更多信息：

```
<img id='a' src='einstein1.png' />
<img id='b' src='einstein2.png' />
<div id='c'><font size='5'><b>General Relativity</b></font>
<p align='justify'>General relativity is a theory of gravitation developed by Einstein in the years 1907-1915. The development of general relativity began with the equivalence principle, under which the states of accelerated motion and being at rest in a gravitational field (for example when standing on the surface of the Earth) are physically identical. The upshot of this is that free fall is inertial motion; an object in free fall is falling because that is how objects move when there is no force being exerted on them, instead of this being due to the force of gravity as is the case in classical mechanics.</p></div>
<script>
window.onload = function()
{
Hide('c')
width = GetWindowWidth()
Resize("c", width - 220, 260)
Show("c");
ids = Array("a", "b");
Resize(ids, ABS, width - 205, 5)
Resize(ids, 200, 264)
VisibilityToggle("b")
O("a").onmouseover = function() { Flip("a", "b", 1, 0, 250, 0) }
O("b").onmouseout = function() { Flip("b", "a", 1, 0, 250, 0) }
}
</script>
```

HTML 部分显示两张图片以及包含文章文本的 div。<script> 部分随后通过调用 Hide() 隐藏文本，因为它即将被调整大小；如果不这样做，Internet Explorer 浏览器在下一条命令中会返回错误的浏览器宽度，因为它会为可能需要滚动条做准备。调整文章文本大小后，会调用 Show() 插件将其再次显示，现在它的尺寸已缩小以适应当前窗口，Internet Explorer 不会尝试为滚动条留出空隙，以防万一需要它。

接下来，ids 数组被填充图片 ID，并传递给 Locate() 插件，以将它们放置在浏览器的右上角。还会调用 Resize() 插件，因为不幸的是，奇数宽度和高度有时会根据所使用的浏览器导致动画出现轻微的 1 像素扰动（与它们处理四舍五入的方式有关），因此确保传递给 Flip() 的对象的两个维度都是偶数是获得最佳效果的最简单方法。它还确保两张图片具有相同的尺寸，并能整齐地翻转。

接下来，在设置鼠标事件以调用 Flip() 之前，将第二个对象设置为不可见。必须这样做，因为两张图片相互叠加，可能具有不同的 zIndex 值，因此您必须通过使另一个不可见来确保正确的图片在前面。

在最后两行中，对象 'a' 的 onmouseover 事件附加到从对象 'a' 到 'b' 的翻转，而对象 'b' 的 onmouseout 事件附加到从对象 'b' 到 'a' 的翻转。

在任何翻转之前，对象 'a' 将是可见的，因此将鼠标悬停在其上将开始翻转。翻转完成后，对象 'b' 将可见，鼠标仍然悬停在其上（除非用户迅速将其移开），这就是为什么要将对象 'b' 的 onmouseout 事件附加的原因：这样当鼠标移开时，动画就会翻转回来。

## 对象以及图片

虽然图片能提供最佳的翻转效果，但您可以将任何类型的对象（例如 div 或表格等）传递给 Flip() 插件。这意味着，例如，您可以有一个电子邮件按钮，当鼠标悬停在其上时翻转过来，以显示一个用于输入电子邮件地址以订阅新闻通讯的小表单。如果您这样做，文本和对象会流入和流出对象，而不是像图片那样旋转，因此您会得到略有不同——但仍然有趣——的效果。

您还可以使用 Flip() 根据单选按钮的选择或链接的点击来交换 HTML 部分。别忘了，您可以水平或垂直翻转对象，甚至可以同时执行两者以创建缩小再放大的效果。尝试更改示例最后两行中的值，看看会得到什么不同的结果。





注意 如前所述，当使用在一个或多个维度上具有奇数值的对象时，在翻转过程中可能会出现水平或垂直方向轻微的一像素抖动。这种情况发生是因为不同浏览器对小数进行四舍五入的方式存在差异，插件通过记住翻转前对象的位置并在之后恢复它们来修复此问题。尽管几乎不可察觉，但如果您希望避免这种微小的干扰，则应仅使用具有偶数值的维度。在使用 Flip() 之前调用 Resize() 插件，可以很容易地确保这一点。

## 插件

```
function Flip(id1, id2, w, h, msecs, pad)
{
 if (O(id1).ZO_Flag || O(id2).ZO_Flag) return

 var swap = "ChainThis('VisibilityToggle(\'#1\')')"
 var fast = "ZoomToggle('#1', #2, #3, 1, #4, 0)"
 var slow = "ZoomToggle('#1', #2, #3, #4, #5, 0)"

 Chain(Array(
  InsVars(slow, id1, w, h, msecs / 2, pad),
  InsVars(fast, id2, w, h, pad),
  InsVars(swap, id2),
  InsVars(slow, id2, w, h, msecs / 2, pad),
  InsVars(slow, id1, w, h, msecs / 2, pad),
  InsVars(fast, id1, w, h, pad)
 ))
}
```

## HoverSlide()

该插件将对象放置在浏览器的一个边缘上，只露出一小部分，其余部分隐藏。当您将鼠标移到其上时，对象会滑出到窗口中以显示自身，然后在您移开鼠标时再滑回去。

图 7-8 显示了一个附加到浏览器顶部的对象，只显示钢琴的琴键。在图 7-9 中，鼠标已移过键盘并将对象滑入浏览器以显示自身。

### 关于插件

该插件将对象放置在浏览器边界的一个边缘上，大部分不可见，位于浏览器外部，只显示一小块区域，您可以将鼠标移到其上使对象滑入和滑出。它需要以下参数：

- **id** 对象或对象 ID——不能是对象数组
- **where** 对象应附加到的边缘，可选 'top'、'left'、'right' 和 'bottom'

图 7-8
对象附加到浏览器顶部，仅显示其底部。

![](img/faacab81da20861e0f8059a56e67dfa4_231_0.png)

- **offset** 对象相对于边缘左侧或顶部的偏移量——如果 offset 是数字，则该量为精确的像素偏移量；但如果它是以 % 符号开头的字符串（例如“%50”），则对象将沿边缘按该百分比放置
- **showing** 对象必须伸入浏览器的像素数
- **msecs** 对象滑入或滑出所需的毫秒数

图 7-9
将鼠标移到对象上方后，它会滑入视野。

![](img/faacab81da20861e0f8059a56e67dfa4_231_1.png)

### 变量、数组和函数

| 变量/函数 | 描述 |
|---|---|
| w & h | 包含 id 可沿边缘放置的最远位置的局部变量 |
| o | 包含沿边缘或沿边缘向下显示 id 的位置（像素）的局部变量 |
| t | 包含 id 滑出时未显示的对象部分（像素）的局部变量 |
| u | 包含动画步骤数的局部变量 |
| x, y | 包含 id 左上角坐标的局部变量 |
| s | 包含滑动时每步移动 id 的量的局部变量 |
| ox, oy | 在更新 id 的 HS_X 和 HS_Y 属性时使用的局部变量 |
| HS_X, HS_Y | 包含 id 左上角坐标的属性 |
| HS_IID | id 的属性，用于清除由 setInterval() 设置的重复中断 |
| INTERVAL | 包含值 30 的全局变量 |
| TP, BM, LT, RT | 代表 'top'、'bottom'、'left' 和 'right' 的全局变量 |
| onmouseover | 当鼠标移过 id 时附加到 id 的事件 |
| onmouseout | 当鼠标移出 id 时附加到 id 的事件 |
| Math.max() | 返回两个值中较大值的函数 |
| Math.min() | 返回两个值中较小值的函数 |
| setInterval() | 启动重复中断的函数 |
| clearInterval() | 结束重复中断的函数 |
| substr() | 返回字符串一部分的函数 |
| GetWindowWidth() | 返回浏览器宽度的插件 |
| GetWindowHeight() | 返回浏览器高度的插件 |
| W() | 返回对象宽度的插件 |
| H() | 返回对象高度的插件 |
| GoTo() | 将对象移动到新位置的插件 |
| SlideIn() | 启动 id 滑入浏览器的子函数 |
| SlideOut() | 启动 id 滑出浏览器的子函数 |
| DoSlideIn() | 执行滑入动画的子子函数 |
| DoSlideOut() | 执行滑出动画的子子函数 |

### 工作原理

该插件首先通过获取浏览器宽度，减去 id 的宽度，并将结果放在 w 中，来找到 id 可沿边缘放置的最远位置。变量 h 也为垂直边缘计算，如下所示：

```
var w = GetWindowWidth() - W(id)
var h = GetWindowHeight() - H(id)
```

接下来，如果 offset 是数字，则变量 o 设置为零；如果 offset 是以 % 字符开头的字符串，则 o 被赋值为将参数的数值部分除以 100 所得的值。在第一种情况下，零的值将稍后表示 offset 中传入了精确的像素偏移量；但在第二种情况下，已为 id 的位置指定了沿边缘的百分比距离，该值现在位于 o 中。执行此操作的代码如下：

```
var o = offset[0] == '%' ? 0 : offset.substr(1) / 100
```

### 如果选择了左侧或右侧边缘

接下来，插件需要确定将使用哪个边缘，因此它首先将 where 的值与全局变量 LT 和 RT（分别包含字符串 'left' 和 'right'）进行测试。如果是其中之一，则执行以下代码：

```
var t = W(id) - showing
var u = Math.min(t, msecs / INTERVAL)
var x = where == LT ? t - u : w + t
var y = o ? h * o : offset
var s = t / u
```

这将 id 默认不显示的部分赋给 t，然后 u 被赋值为动画在 msecs 毫秒内完成所需的步骤数。之后，通过再次检查 where 参数是否包含 'left'（即 LT 的值）来确定 x 和 y 坐标。如果是，则表示正在使用左侧边缘，因此 x 设置为 -t，这将 id 放置在屏幕外足够远的位置，使得只有 showing 像素的对象可见。否则，x 将以类似方式设置为将对象移出屏幕右侧边缘。

y 变量的计算方式类似，如果 o 为零，则设置为 offset 中的值（换句话说，是请求沿边缘的绝对偏移量）；否则设置为 h * o，因为 o 是一个分数值，表示对象应位于边缘上的百分比，而 h 是对象可能出现的每条边缘的最大距离。

最后，s（即每帧滑动中 id 应移动的步长）通过将 t（id 默认不显示的部分）除以 u（使动画持续 msecs 毫秒所需的步骤数）来计算。插件动画阶段将使用所有这些变量。

### 如果选择了顶部或底部边缘

如果为对象的放置选择了顶部或底部边缘，则会进行非常类似的一组计算以获取 t、u、x、y 和 s 所需的值，如下所示：

```
var t = H(id) - showing
var u = Math.min(t, msecs / INTERVAL)
var x = o ? w * o : offset
var y = where == TP ? -t : h + t
var s = t / u
```

### 设置事件

设置部分的最后几行代码将 id 移动到位置 x,y；将每个值的副本存储在 HS_X 和 HS_Y 属性中；并设置 onmouseover 和 onmouseout 事件，分别调用 SlideIn() 和 SlideOut() 子函数：

```
GoTo(id, x, y)
O(id).HS_X = x
O(id).HS_Y = y
O(id).HS_Y = y
O(id).onmouseover = SlideIn
O(id).onmouseout = SlideOut
```

### SlideIn() 子函数

该函数的任务是在鼠标移过对象的任何部分时将对象滑入视野。它首先通过调用 clearInterval() 取消任何先前运行的常规中断（例如，如果对象正在滑出过程），然后设置一个新的常规中断到 DoSlideIn() 子函数，如下所示：

```
if (O(id).HS_ID) clearInterval(O(id).HS_ID)
O(id).HS_ID = setInterval(DoSlideIn, INTERVAL)
```

所有动画都在此子函数中进行。不过，首先为了使用更小、更易管理的变量名，ox 和 oy 被赋予 id 的 HS_X 和 HS_Y 属性中的值。这些是 id 左上角的位置：

```
var ox = O(id).HS_X
var oy = O(id).HS_Y
```

接下来，一组 if... else if... 语句通过将 where 参数与全局变量 TP、BM、LT 和 RT 进行检查，来测试正在使用的边缘是顶部、底部、左侧还是右侧。然后，只要 id 仍有进一步移动的空间，ox 或 oy 的值就会按步长 s 增加或减少。否则，如果没有进一步移动需要进行，则调用 clearInterval() 函数来停止重复中断，如下所示：

```
if (where == TP && oy < 0) oy = Math.min(0, oy + s)
else if (where == BM && oy > h) oy = Math.max(h, oy - s)
else if (where == LT && ox < 0) ox = Math.min(0, ox + s)
else if (where == RT && ox > w) ox = Math.max(w, ox - s)
else clearInterval(O(id).HS_ID)
```





最后，对象被移动到 ox 和 oy 指定的新位置，并将 HS_X 和 HS_Y 属性设置为这些值，如下所示：

```
GoTo(id, ox, oy)
o(id).HS_X = ox
o(id).HS_Y = oy
```

## SlideOut() 子函数

此函数的作用是在鼠标移出对象时，再次将对象滑出。它首先通过调用 clearInterval() 取消任何先前运行的常规定时器（例如，如果对象正处于滑入过程中）。然后它设置一个新的常规定时器，指向 DoSlideOut() 子函数，如下所示：

```
if (o(id).HS_ID) clearInterval(o(id).HS_ID)
o(id).HS_ID = setInterval(DoSlideOut, INTERVAL)
```

与类似的函数 DoSlideIn() 一样，首先将所用属性的副本放入较短的变量名中，如下所示：

```
var ox = o(id).HS_X
var oy = o(id).HS_Y
```

然后，如果移动尚未完成，ox 和 oy 的值会根据所使用的边缘按需要进行修改；否则将取消重复的定时器，如下所示：

```
if (where == TP && cy > y) cy = Math.max(y, cy - s)
else if (where == BM && cy < y) cy = Math.min(y, cy + s)
else if (where == LT && cx > x) cx = Math.max(x, cx - s)
else if (where == RT && cx < x) cx = Math.max(x, cx + s)
else clearInterval(o(id).HS_ID)
```

最后，对象被移动到 ox 和 oy 指定的新位置，并将 HS_X 和 HS_Y 属性设置为这些值，如下所示：

```
GoTo(id, ox, oy)
o(id).HS_X = ox
o(id).HS_Y = oy
```

> 注意 HoverSlide() 是较为复杂的插件之一，但它确实能创建出很棒的效果，因此如果一开始有不清楚的部分，值得多读几遍前面的解释。

## 如何使用

要使用 HoverSlide() 插件，你需要传入一个对象，然后告诉它对象应放置在哪个边缘（'顶部'、'底部'、'左侧'或'右侧'）、在边缘上的哪个位置放置、允许显示对象的多少部分，以及滑动动画的速度（以毫秒为单位），如下面两个示例所示：

```
HoverSlide('myobject', 'top', '50%', 60, 1000)
HoverSlide('myobject2', 'right', 15, 20, 1000)
```

第一条语句将对象放置在浏览器顶部边缘，正好在 50% 处，显示 60 像素，滑动时间为 1 秒。第二条语句对另一个对象做同样的操作，但它附加在右侧边缘，从下方 15 像素处开始，且仅显示 20 像素。

在调用插件之前，重要的是要给对象设置 'absolute' 或 'fixed' 样式位置，如下面的语句所示：

```
Position ('object', FIX)
Position ('mydv1', ABS)
```

第一个具有固定位置（FIX），将对象放置在浏览器中，因此即使你滚动整个网页，对象也会保持在屏幕上放置时的位置。第二个具有绝对位置（ABS），将对象绝对定位在网页中，因此它开始时看起来与固定对象完全相同，但当你滚动页面时，它会随页面一起移动。

下面是一个使用固定对象为音乐商店创建动态菜单的有趣示例：

```
<table id='a' width='375' height='160' cellpadding='0' cellspacing='0' bgcolor='black'>
<tr height='20'>
<td colspan='3'>
<font color='white' face='Verdana' size='5'>
<center>
<b>I'll Be Bach Music Store</b>
</center>
</font>
</td>
<tr height='80'>
<td width='150' align='right'>
<img src='instruments.png'>
</td>
&nbsp;
<td width='315' valign='middle'>
<center>
<font face='Verdana' color='yellow'>
<u>New! - Special Offers</u>/<br />
<u>View our Guestbook</u>/<br />
<u>Follow us on Twitter</u>/<br />
<u>Read our Blog</u>
</font>
</center>
</td>
</tr>
<tr height='60'>
<td colspan='3'>
<img id='a' src='piano.png' />
</td>
</tr>
</table>
```

<br /><br /><br />
<font face="Verdana">
<center>
<font color='purple' size=5>
<font>“I'll Be Bach” 音乐商店</font>
</font>
</center>
<br />
我们以拥有任何音乐商店中最广泛的乐器选择而自豪，
从钢琴、小提琴、长笛和其他古典及管弦乐器，
到最新的电吉他、键盘、合成器和混音设备。
</font>

```
<script>
window.onload = function()
{
Position('a', 'FIX')
HoverSlide('a', 'top', '50%', 60, 300)
}
</script>
```

本示例的绝大部分是纯 HTML，这是有意为之，因为我想说明在你的网站上设置这样一个功能是多么容易，只需几行 JavaScript：第一行设置对象的样式位置，第二行显示对象，仅显示钢琴键盘图形图像。顺便说一句，滑入菜单中显示的链接当然仅用于说明目的，无法点击。

为了获得更有趣的效果，你可以尝试更改 div 的不透明度，如下所示：

```
Opacity('a', 80)
```

既然你已经掌握了链式调用和其他交互技术的全部威力，在下一章中，我将向你展示一些令人惊叹的菜单和导航效果，这些效果将真正帮助你的网页脱颖而出。

## 插件

```
function HoverSlide(id, where, offset, showing, msecs)
{
var w = GetWindowWidth() - W(id)
var h = GetWindowHeight() - H(id)
var o = offset[0] !== '*' ? 0 : offset.substr(1) / 100
if (where == LT || where == RT)
{
var t = W(id) - showing
var u = Math.min(t, msecs / INTERVAL)
var x = where == LT ? -t : w + t
var y = o ? h * o : offset
var s = t / u
}
else
{
var t = H(id) - showing
var u = Math.min(t, msecs / INTERVAL)
var x = o ? w * o : offset
var y = where == TP ? -t : h + t
var s = t / u
}

GoTo(id, x, y)
o(id).HS_X = x
o(id).HS_Y = y
o(id).onmouseover = SlideIn
o(id).onmouseout = SlideOut
}

function SlideIn()
{
if (o(id).HS_ID) clearInterval(o(id).HS_ID)
o(id).HS_ID = setInterval(DoSlideIn, INTERVAL)
}

function DoSlideIn()
{
var ox = o(id).HS_X
var oy = o(id).HS_Y

if (where == TP && oy < 0) oy = Math.min(0, oy + s)
else if (where == BM && oy > h) oy = Math.max(h, oy - s)
else if (where == LT && ox < 0) ox = Math.min(0, ox + s)
else if (where == RT && ox > w) ox = Math.max(w, ox - s)
else clearInterval(o(id).HS_ID)

GoTo(id, ox, oy)
o(id).HS_X = ox
o(id).HS_Y = oy
}

function SlideOut()
{
if (o(id).HS_ID) clearInterval(o(id).HS_ID)
o(id).HS_ID = setInterval(DoSlideOut, INTERVAL)
}

function DoSlideOut()
{
var ox = o(id).HS_X
var oy = o(id).HS_Y

if (where == TP && oy > y) oy = Math.max(y, oy - s)
else if (where == BM && oy < y) oy = Math.min(y, oy + s)
else if (where == LT && ox > x) ox = Math.max(x, ox - s)
else if (where == RT && ox < x) ox = Math.max(x, ox + s)
else clearInterval(o(id).HS_ID)

GoTo(id, ox, oy)
o(id).HS_X = ox
o(id).HS_Y = oy
}
}
}
```

# 第 8 章

## 菜单和导航

随着网站努力提供比竞争对手更好的外观和体验，不断有人在设计浏览大量页面的新方法。菜单和导航可能是为此目的最广泛使用 JavaScript 的领域。

在 JavaScript 的早期，交互主要局限于鼠标经过菜单时立即更改位置和颜色，但如今精明的网页用户期望具有淡入淡出、过渡等更流畅、更吸引人的设计。

本章中的插件为你提供了多种解决方案，你可以直接使用，也可以将它们构建成更复杂的系统。它们从滑动菜单到弹出和下拉菜单、折叠菜单和上下文菜单，甚至包括类似 Mac OS X 中使用的停靠栏。

## 插件 60 HoverSlideMenu()

此插件扩展了第 7 章中的最后一个插件 HoverSlide()，以构建一个完整的菜单系统，而不仅仅是一个可滑动的菜单。使用它，你可以选择一组对象，这些对象将附加到浏览器的一个边缘，并且当鼠标经过显示部分时会滑入视图。在图 8-1 中，两组几乎相同的包含链接的对象已附加到浏览器的顶部和底部。

### 关于插件

此插件接受一个对象数组，并将它们全部排列在浏览器的一个边缘上，从而成为一组滑入菜单。需要以下参数：

- ids 对象和/或对象 ID 的数组
- where 对象应附加的边缘，可以是 'top'、'left'、'right' 或 'bottom'
- offset 沿边缘定位对象的距离——如果 offset 以 % 符号开头，位置将是从起始处的百分比，否则将是从起始处的偏移像素数
- showing 每个对象留下显示的像素数，以便鼠标可以移过它们来导致菜单滑入

图 8-1。此插件在浏览器的任何边缘创建滑入菜单。

![](img/faacab81da20861e0f8059a56e67dfa4_241_0.png)





- gap 在每个对象之间留出的像素数
- msecs 每个对象滑入或滑出所需的毫秒数

## 变量、数组和函数

| 变量 | 描述 |
|---|---|
| len | 包含 ids 中对象数量的局部变量 |
| total | 包含所有对象汇合时所占总宽度或高度（包括间隙）的局部变量 |
| start | 包含第一个对象应放置位置沿边缘的位置的局部变量 |
| a | 包含每个对象宽度或高度的局部数组 |
| jump | 在定位对象时，包含每个对象及间隙累进宽度的局部变量 |
| j | 用于索引 a 数组以保存每个对象宽度或高度的局部变量 |
| TP & BM | 包含值 'top' 和 'bottom' 的全局变量 |
| W() | 用于返回对象宽度的插件 |
| H() | 用于返回对象高度的插件 |
| GetWindowWidth() | 用于返回浏览器宽度的插件 |
| GetWindowHeight() | 用于返回浏览器高度的插件 |
| HoverSlide() | 用于将对象从浏览器边缘滑入和滑出的插件 |

## 工作原理

这个插件首先要做的是给一些局部变量赋值，如下所示：

```
var len = ids.length
var total = gap * (len - 1)
var start = (offset[0] != '$') ? 0 : offset.substr(1) / 100
var a = []
var jump = 0
```

变量 len 被赋值为 ids 数组中的项目数，total 被赋值为所有间隙的像素宽度。接下来，start 被设置为 0，或者如果 offset 以字符 $ 开头，则设置为 offset / 100 的值。之后，如果 start 为 0，则将使用 offset 中的值以精确位置将对象对齐到所需位置。否则，start 包含起始点的百分比值。

之后，创建数组 a 以保存对象的宽度，并将 jump 初始化为 0；它将存储到目前为止的当前宽度和间隙，每当对象被分配位置时。

接下来，有两段代码，如果要在浏览器顶部或底部使用菜单，则执行第一段：

```
if (where == TP || where == BM)
{
    for (var j = 0 ; j < len ; j++)
    {
        a[j] = W(ids[j])
        total += a[j]
    }

    start = start ? (GetWindowWidth() - total) * start : offset * 1
}
```

第一行将 where 参数与 TP 和 BM（包含值 'top' 和 'bottom' 的全局变量）进行比较。如果 where 是这些值之一，菜单将水平布局，因此 for () 循环通过使用 W() 插件获取对象宽度，将所有对象宽度放入 a 数组中。变量 total 也会随之递增，因此当循环结束时，它将包含所有对象宽度和所有间隙宽度的总和（后者之前已赋值）。

然后，如果 start 不为零，它包含之前分配的百分比值，因此由 GetWindowWidth() 返回的浏览器宽度减去 total 中的值，再乘以 start（一个小于 1 的分数值），结果放入 start。该值表示从边缘开始的百分比偏移。但是，如果 start 为 0，则 offset 包含菜单应距离边缘的精确像素数。由于此值可能是字符串，因此乘以 1 将其转换为整数。然后将结果放入 start。

if () 语句的第二部分重复该过程，替换适用于屏幕左侧或右侧边缘的值，如下所示：

```
else
{
    for (var j = 0 ; j < len ; ++j)
    {
        a[j] = H(ids[j])
        total += a[j]
    }
}

start = start ? (GetWindowHeight() - total) * start : offset * 1
```

最后，另一个 for () 循环遍历 ids 数组，并为每个对象调用 HoverSlide() 插件，根据 start 的值加上 jump 中的值将它们全部放置在正确位置。最初，jump 为零，因此没有额外偏移，但随着每个对象被添加到菜单中，jump 会随之前对象的宽度和间隙大小递增，以便每个额外对象位于距前一个对象的正确距离处。

## 使用方法

要使用此插件，需要为每个滑动菜单部分创建一个对象。div 非常适合此任务。在每个 div 中填充所需的图片、链接和任何其他内容，并确保 div 的边缘是一个合适的标签，能让人们想要将鼠标悬停其上。现在你只需调用插件，如下所示：

```
HoverSlideMenu(ids, 'top', '$50', 20, 10, 200)
```

在此示例中，数组 ids 中的对象被传递给插件，指示它将菜单放置在浏览器顶部，沿边缘 50% 的位置（因此在中间），向浏览器内突出 20 像素，每个对象之间 10 像素间距，以及滑入和滑出时间为 200 毫秒。

以下是将此类菜单组放置在屏幕顶部的示例：

```
<div id='m1'>
&nbsp;&nbsp;&nbsp;&nbsp;<a>World News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Entertainment News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Tech News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Business News</a><br />
</center></font color='yellow'>NEWS</font></b></center></div>
<div id='m2'>
&nbsp;&nbsp;&nbsp;&nbsp;<a>Hurricane News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Long Term Forecast</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>National Weather</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Local Weather</a><br />
</center></font color='yellow'>WEATHER</font></b></center></div>
<div id='m3'>
&nbsp;&nbsp;&nbsp;&nbsp;<a>Football News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Baseball News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Soccer News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Hockey News</a><br />
</center></b><font color='yellow'>SPORT</font></b></center></div>
<script>
window.onload = function()
{
    ids = Array('m1', 'm2', 'm3')
    Hide(ids)
    Resize(ids, 150, 100)
    Position(ids, FIX)
    S(ids, 'backgroundColor', 'red')
    S(ids, 'color', 'cyan')
    Show(ids)
    HoverSlideMenu(ids, 'top', '$50', 21, 10, 200)
}
</script>
```

此示例创建三个 div，并使用 `<u>` 标签在其中放置模拟链接——在实际应用中，你可能会在此处使用 `<a href=...` 标签。每个对象还被赋予唯一 ID。此外，`&raquo;` HTML 实体创成对向右指的括号。

然后，在 `<script>` 部分，`ids` 数组被填充对象名称，`Hide()` 插件使它们不可见，以便在创建菜单时能整齐显示——而且你不应该看到它们跳来跳去。这也有助于隐藏可能导致某些浏览器返回一个为潜在水平滚动条腾出空间的值的内容，从而确保一切居中正确。

在调整对象大小、设置样式位置并分配颜色后，可以使用 `Show()` 安全地再次显示对象。事实上，你 `must` 这样做，以便插件能够查找它们的尺寸。最后，调用 `HoverSlideMenu()` 插件，菜单将被显示。

注意：不需要给所有对象相同的尺寸——它们仍然会整齐排列，彼此之间由 gap 参数传递的值间隔。如果你希望所有菜单直接紧挨着对齐，也可以将 gap 指定为 0。另外，不要忘记，如果使用 'absolute' 样式位置，菜单会随页面滚动，但如果使用 'fixed'，它们将保持在你放置的位置，即使页面滚动也是如此。

## 插件

```
function HoverSlideMenu(ids, where, offset, showing, gap, msecs)
{
    var len    = ids.length
    var total  = gap * (len - 1)
    var start  = (offset[0] != '$') ? 0 : offset.substr(1) / 100
    var a      = []
    var jump   = 0

    if (where == TP || where == BM)
    {
        for (var j = 0 ; j < len ; ++j)
        {
            a[j]   = W(ids[j])
            total += a[j]
        }

        start = start ? (GetWindowWidth() - total) * start : offset * 1
    }
    else
    {
        for (var j = 0 ; j < len ; ++j)
        {
            a[j]   = H(ids[j])
            total += a[j]
        }

        start = start ? (GetWindowHeight() - total) * start : offset * 1
    }

    for (var j = 0 ; j < len ; ++j)
    {
        HoverSlide(ids[j], where, start + jump, showing, msecs)
        jump += a[j] + gap
    }
}
```

## PopDown()

使用此函数，可以使用多种不同的过渡效果从浏览器中移除对象。此插件特别适合菜单效果，如你将在本章的其他插件中看到。图 8-2 显示了来自资源网站 art.comworks.com 的四个头像。





### 图 8-2
为头像附加四种不同的 Popup() 效果

![](img/faacab81da20861e0f8059a56e67dfa4_246_0.png)

每个头像都在其 onmouseover 事件上附加了不同的 Popup() 样式，当你将鼠标移过它们时，它们会以不同的方式消失。

### 关于插件

此插件接受一个对象，然后以多种样式之一将其从浏览器中移除。它需要以下参数：

- `id` 一个对象或对象 ID，或对象和/或对象 ID 的数组
- `type` 收起类型——可选 'fade'、'inflate'、'zoom' 或 'instant'
- `w` 如果为 true 或 1，对象的宽度（如适用）将减小
- `h` 如果为 true 或 1，对象的高度（如适用）将减小
- `msecs` 过渡应花费的毫秒数，但类型 'instant' 除外，它不使用计时
- `interruptible` 如果为 true 或 1，插件可通过对同一对象的另一次调用来中断

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| --- | --- |
| PO_IsUp | id 的属性，如果已收起则为 false，否则表示已展开 |
| FadeOut() | 随时间淡出对象的插件 |
| Deflate() | 随时间减小对象尺寸的插件 |
| ZoomDown() | 围绕其中心点缩小对象的插件 |
| Hide() | 隐藏对象使其在浏览器中不显示的插件 |
| InsVars() | 将值插入字符串的插件 |

### 工作原理

此插件以标准代码开始，如果 id 是数组则遍历它，并递归地将每个元素传回自身以单独处理，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopDown(id[j], type, w, h, msecs, interruptible)
    return
}
```

接下来，一组 if() ... else if() 语句检查参数 type 中请求的不同收起类型，如下所示：

```
if (type == 'fade')
{
    FadeOut(id, msecs, interruptible,
        InsVars("Hide('*1')", id))
}
else if () ...
```

此第一部分调用 FadeOut() 插件并传递回调函数名 Hide()，id 作为其参数，以便对象在淡出后被隐藏。其他部分以相同方式和相同回调字符串调用 Deflate() 和 ZoomDown()，最后一部分在请求的收起类型为 'instant' 时简单地调用 Hide() 插件。

最后，将 id 的 PO_IsUp 属性设置为 false，以向其他插件指示对象（或正在）收起。

### 使用方法

使用此插件非常简单，只需传递一个对象（或对象数组），以及你想要的收起类型，可选 'fade'、'inflate'、'zoom' 或 'instant'。如果 type 为 'inflate' 或 'zoom'，还需要指定是否应修改宽度或高度（或两者）尺寸。如果 type 为 'fade' 或 'instant'，可以为这些参数传递任何值，例如 0 或 null，因为它们将被忽略。最后，指定收起应花费的毫秒数（如果不是 'instant'）以及插件是否可中断。

以下示例显示四张图片，并为每张图片附加不同的收起样式：

```
<center><a href=example61.html>Reload</a></center> <br /> <br />
<img id='a1' src='avatar1.jpg' />&nbsp; &nbsp;
<img id='a2' src='avatar2.jpg' />&nbsp; &nbsp;
<img id='a3' src='avatar3.jpg' />&nbsp; &nbsp;
<img id='a4' src='avatar4.jpg' /></center>
<script>
window.onload = function()
{
    O('a1').onmouseover = function() { PopDown('a1','fade', 1,1,500,0) }
    O('a2').onmouseover = function() { PopDown('a2','inflate',1,0,500,0) }
    O('a3').onmouseover = function() { PopDown('a3','zoom', 1,1,500,0) }
    O('a4').onmouseover = function() { PopDown('a4','instant',1,1,500,0) }
}
</script>
```

HTML 部分将一组四张图片居中并为它们赋予唯一 ID。还创建了一个用于重新加载页面的链接。接下来，在 <script> 部分，将四个不同的 PopDown() 调用附加到图片的不同 onmouseover 事件上。

当你将鼠标移过任何图片时，它会收起然后隐藏，其他图片会全部移动以占据它之前占用的空间。这就是为什么它们上方有 "Reload" 链接，以便你可以重新加载示例并再次观看。

花些时间尝试每种收起类型，并注意它们之间的不同之处。例如，deflate() 插件会实时减小对象的尺寸，导致其他对象在对象收缩时重新定位，而 ZoomDown() 插件先将对象缩小，然后折叠其宽度和高度。你也可以尝试 w 和 h 参数，看看它们如何改变收起效果类型。

### 插件

```
function PopDown(id, type, w, h, msecs, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PopDown(id[j], type, w, h, msecs, interruptible)

        return
    }

    if (type == 'fade')
    {
        FadeOut(id, msecs, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'inflate')
    {
        Deflate(id, w, h, msecs, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'zoom')
    {
        ZoomDown(id, w, h, msecs, 1, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'instant') Hide(id)

    O(id).PO_IsUp = false
}
```

## 插件 62 PopUp()

这是 PopDown() 的配套插件。有了它，你可以弹出之前已收起的对象。图 8-3 扩展了 PopDown() 插件中的示例，提供了四个 span 元素，你可以将鼠标移入和移出，以收起对象并再次将其弹回。

### 关于插件

此插件接受一个对象，然后使用多种样式之一恢复其状态。它需要以下参数：

- **id** 一个对象或对象 ID，或对象和/或对象 ID 的数组
- **type** 展开类型，可选 'fade'、'inflate'、'zoom' 或 'instant'
- **w** 如果为 true 或 1，对象的宽度（如适用）将扩展
- **h** 如果为 true 或 1，对象的高度（如适用）将扩展
- **msecs** 过渡应花费的毫秒数，但类型 'instant' 除外，它不使用计时
- **interrupt** 如果为 true 或 1，插件可通过对同一对象的另一次调用来中断

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| --- | --- |
| PO_IsUp | id 的属性，如果已收起则为 false，否则表示已展开 |
| FadeIn() | 随时间淡入对象的插件 |
| Relate() | 随时间扩展对象尺寸的插件 |
| ZoomRestore() | 围绕其中心点放大对象的插件 |
| Hide() | 显示已隐藏对象的插件 |
| InsVars() | 将值插入字符串的插件 |

图 8-3 使用此插件，你可以再次弹出对象。

![](img/faacab81da20861e0f8059a56e67dfa4_249_0.png)

### 工作原理

此插件在开始处有常规代码，如果 id 是数组则遍历它，并递归地将每个元素传回自身以单独处理，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopUp(id[j], type, w, h, msecs, interruptible)
    return
}
```

接下来，由于对象之前已使用 Hide() 插件隐藏，因此通过调用 Show() 将其显示：

```
Show(id)
```

如果 type 为 'instant'，此时只需完成这些操作。如果不是，一组 if ... else if() 语句将根据 type 中的值调用 FadeIn()、Relate() 或 ZoomRestore() 插件之一，如下所示：

```
if (type == 'fade')
    FadeIn(id, msecs, interruptible)
else if (type == 'inflate')
    Relate(id, w, h, msecs, interruptible)
else if (type == 'zoom')
    ZoomRestore(id, w, h, msecs, 1, interruptible)
```

最后，将 id 的 PO_IsUp 属性设置为 true，以向其他插件指示对象（或正在）展开。

```
O(id).PO_IsUp = true
```

### 使用方法

使用此插件的方式与 PopDown() 相同，用于将对象恢复到其原始状态。以下示例扩展了 PopDown() 插件，使图片既可以收起又可以弹回：

```
<center>
<span id='11'>Image 1</span> |
<span id='12'>Image 2</span> |
<span id='13'>Image 3</span> |
<span id='14'>Image 4</span>
<br />
<img id='a1' src='avatar1.jpg' align='left' />
<img id='a2' src='avatar2.jpg' align='left' />
<img id='a3' src='avatar3.jpg' align='left' />
<img id='a4' src='avatar4.jpg' align='left' />
```





```javascript
window.onload = function()
{
    Position('d', 'absolute')
    CenterX('d')

    O('11').onmouseover = function() { PopDown('a1','fade', 1,1,500,1) }
    O('12').onmouseover = function() { PopDown('a2','inflate',1,0,500,1) }
    O('13').onmouseover = function() { PopDown('a3','zoom',   1,1,500,1) }
    O('14').onmouseover = function() { PopDown('a4','instant',1,1,500,1) }

    O('11').onmouseout  = function() { PopUp('a1' ,'fade',   1,1,500,1) }
    O('12').onmouseout  = function() { PopUp('a2' ,'inflate',1,0,500,1) }
    O('13').onmouseout  = function() { PopUp('a3' ,'zoom',   1,1,500,1) }
    O('14').onmouseout  = function() { PopUp('a4' ,'instant',1,1,500,1) }
}
```

除了显示四张图片外，HTML 部分现在还包含四个 span，你可以将鼠标移入和移出这些 span，使关联的图片弹出并再次收回。图片的对齐方式已设置，使它们彼此并排排列，并且它们被放置在一个由 <script> 部分中的语句居中的 div 中。

另外，在 <script> 部分中，还有四条语句将 PopUp() 插件附加到 span 的 onmouseout 事件上。

### 插件

```javascript
function PopUp(id, type, w, h, msecs, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PopUp(id[j], type, w, h, msecs, interruptible)
        return
    }

    Show(id)

    if (type == 'fade')
        FadeIn(id, msecs, interruptible)
    else if (type == 'inflate')
        Reflate(id, w, h, msecs, interruptible)
    else if (type == 'zoom')
        ZoomRestore(id, w, h, msecs, 1, interruptible)

    O(id).PO_IsUp = true
}
```

## PopToggle()

使用此插件，您可以在需要反转对象的弹出或收起状态时调用它，从而大幅减少代码量。图 8-4 展示了将 PopUp() 插件部分的代码优化为仅使用此插件后的结果。

### 图 8-4
使用 PopToggle()
您可以
大幅
优化您的代码。

![](img/faacab81da20861e0f8059a56e67dfa4_252_0.png)

### 关于插件

此插件接受一个对象，然后使用多种样式之一在弹出和收起状态之间切换其状态。它需要以下参数：

- **id** 对象、对象 ID 或对象和/或对象 ID 的数组
- **type** 弹出或收起的类型，可选 ‘fade’、‘inflate’、‘zoom’ 或 ‘instant’
- **w** 如果为 true 或 1，则会修改对象的宽度（如适用）
- **h** 如果为 true 或 1，则会修改对象的高度（如适用）
- **msecs** 过渡应花费的毫秒数，但类型为 ‘instant’ 除外，它不使用计时
- **interruptible** 如果为 true 或 1，则可以通过对同一对象的另一次调用来中断该插件

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 的局部变量 |
|---|---|
| PO_IsUp | id 的属性，如果对象已收起则为 false，否则表示对象已弹出 |
| PopDown() | 用于收起对象的插件 |
| PopUp() | 用于弹出对象的插件 |

### 工作原理

此插件首先使用许多插件常用的代码：如果 id 是数组，则遍历它并递归地将每个元素传回自身以单独处理，如下所示：

```javascript
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopToggle(id[j], type, w, h, msecs, interruptible)
    return
}
```

接下来，会测试 id 的 PO_IsUp 属性以查看其是否有值。如果其类型为 UNDEF（或 ‘undefined’），则表示没有值，且对象必须被收起（因为它尚未被收起），因此将 PO_IsUp 设置为 true，如下所示：

```javascript
if (typeof O(id).PO_IsUp == UNDEF)
O(id).PO_IsUp = true
```

然后会再次检查 PO_IsUp，此时其值必定为 true 或 false。如果为 true，则调用 PopDown() 插件；否则，对象已处于收起状态，因此会调用 PopUp() 插件，如下所示：

```javascript
if (O(id).PO_IsUp) PopDown(id, type, w, h, msecs, interruptible)
else PopUp(id, type, w, h, msecs, interruptible)
```

### 使用方法

要使用此插件，请传入一个对象以及要使用的弹出和收起效果类型，可选 ‘fade’、‘inflate’、‘zoom’ 或 ‘instant’。然后决定宽度、高度或两个维度是否会调整大小（如适用）、过渡应持续多久以及是否可以中断，如下所示：

```javascript
PopToggle('object', 'inflate', 0, 1, 500, 0)
```

下面是一个示例，它重写了之前弹入示例中使用的代码，以大幅缩短代码：

```html
<center>
<span id='11'>Image 1</span> |
<span id='12'>Image 2</span> |
<span id='13'>Image 3</span> |
<span id='14'>Image 4</span>
</center>
<br /><br /><div id='d'>
<img id='a1' src='avatar1.jpg' align='left' />
<img id='a2' src='avatar2.jpg' align='left' />
<img id='a3' src='avatar3.jpg' align='left' />
<img id='a4' src='avatar4.jpg' align='left' /></div></center>
<script>
window.onload = function()
{
Position('d', 'absolute')
CenterX('d')
O('11').onmouseover = O('11').onmouseout = fade
O('12').onmouseover = O('12').onmouseout = inflate
O('13').onmouseover = O('13').onmouseout = zoom
O('14').onmouseover = O('14').onmouseout = instant
}
</script>
```

```javascript
function fade() { PopToggle('a1', 'fade', 1, 1, 500, 1) }
function inflate() { PopToggle('a2', 'inflate', 1, 0, 500, 1) }
function zoom() { PopToggle('a3', 'zoom', 1, 1, 500, 1) }
function instant() { PopToggle('a4', 'instant', 1, 1, 500, 1) }
</script>
```

HTML 部分保持不变，但 <script> 使用了一种我尚未向您展示的技术，即使用单条语句将 onmouseover 和 onmouseout 事件都分配给同一个函数，如下所示：

```javascript
O('11').onmouseover = O('11').onmouseout = fade
```

之所以可行，是因为这些事件既可读又可写，因此 onmouseout 事件首先被分配给 fade() 函数，然后 onmouseover 事件被分配给 onmouseover 事件中的值。

这意味着只需四条语句即可替代原来的八条。同样，由于 PopToggle() 可以替代 PopDown() 和 PopUp() 两个插件，因此只需四个函数即可管理八个操作。

事实上，可以使用内联匿名函数将函数附加到事件上，但行长度会变得相当长，且不易于编辑。

### 插件

```javascript
function PopToggle(id, type, w, h, msecs, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PopToggle(id[j], type, w, h, msecs, interruptible)
        return
    }

    if (typeof O(id).PO_IsUp == UNDEF)
        O(id).PO_IsUp = true

    if (O(id).PO_IsUp) PopDown(id, type, w, h, msecs, interruptible)
    else PopUp(id, type, w, h, msecs, interruptible)
}
```

## FoldingMenu()

利用前面插件的弹出和收起功能，可以创建外观专业的折叠菜单，这正是此插件所提供的。使用它，您可以创建多种带有不同过渡样式的折叠菜单。例如，图 8-5 显示了一个带有四个标题的折叠菜单，每个标题都有不同的内容集。

### 图 8-5 创建折叠菜单侧边栏。

![](img/faacab81da20861e0f8059a56e67dfa4_255_0.png)

### 关于插件

此插件需要一组标题和内容对象的数组，然后根据您提供的样式和操作显示折叠菜单。它接受以下参数：

- **headings** 对象和/或对象 ID 的数组
- **contents** 对象和/或对象 ID 的数组
- **action** 菜单操作类型，可选 'hover' 或 'click'
- **type** 要使用的过渡类型，可选 'fade'、'inflate'、'zoom' 或 'instant'
- **multi** 如果为 true 或 1，则同一时间可以打开多个内容部分
- **w, h** 如果 type 为 'inflate' 或 'zoom'，则这些参数指定在过渡期间是否会修改宽度、高度或两个维度
- **msecs1** 收起的过渡时间（毫秒）
- **msecs2** 弹出的过渡时间（毫秒）
- **interruptible** 如果为 true 或 1，则可以通过对同一 id 的另一次调用来中断 PopUp() 和 PopDown() 插件

### 变量、数组和函数

| j | 用于遍历 headings 数组的局部变量 |
| --- | --- |
| FO_C | 每个标题的属性，包含其引用的 contents 数组中的对象 |
| PO_IsUp | contents 数组中每个对象的属性，当对象被收起时为 false，否则表示对象已弹出 |
| cursor | 每个标题样式对象的属性，用于在鼠标悬停在标题上时更改鼠标指针 |





| onmouseover | 每个标题的事件 |
| onmouseout | 每个标题的事件 |
| slice() | 返回数组子集的函数 |
| PopUp() | 弹出对象的插件 |
| PopDown() | 收起对象的函数 |
| PopToggle() | 切换对象弹出状态的函数 |
| DoFoldingMenu() | 执行过渡的子函数 |

## 它的工作原理

此插件首先要做的是收起 contents 数组中除第一个对象之外的所有对象，第一个对象必须保持弹出状态——并将其 PO_IsUp 属性设置为 true 以指示这一点，如下所示：

```
PopDown(contents.slice(1), type, w, h, 1, 0)
O(contents[0]).PO_IsUp = true
```

slice() 函数使用值 1，将从第二个元素开始的所有元素传递给 PopDown()（因为数组的第一个元素是 0）。PopDown() 的 msecs 参数为 1，因此过渡时间设置为仅 1 毫秒，几乎是瞬时的。

接下来，headings 和 contents 数组在 for() 循环中被遍历，使用 j 作为它们的索引，如下所示：

```
for (var j = 0 ; j < headings.length ; ++j)
{
O(headings[j]).FO_C = contents[j]
S(headings[j]).cursor = 'pointer'
if (action == 'hover') O(headings[j]).onmouseover = DoFoldingMenu
else O(headings[j]).onclick = DoFoldingMenu
}
```

每个标题的 FO_C 属性都被赋值为关联 contents 数组中的对象。这将弹出和收起与标题关联的内容。然后，每个标题的 cursor 属性都被设置为 'pointer'，以便当鼠标指针经过标题时，鼠标指针会发生变化。

之后会测试 action 参数。如果它是 'hover'，则 DoFoldingMenu() 子函数会附加到当前标题的 onmouseover 事件，以便在鼠标经过时调用它。否则，子函数会附加到当前标题的 onclick 事件，以便仅在单击标题时调用它。

## DoFoldingMenu 子函数

一旦为插件设置好所有各种属性和事件，每当需要更改菜单时，就会调用 DoFoldingMenu() 子函数。发生这种情况时，函数中的第一条语句会检查 multi 参数。如果它是 true 或 1，则表示一次可以弹出多个内容集；事实上，它们可以同时全部弹出（或收起）。

通过设置 multi 参数，标题的每个 onmouseover 或 onclick 事件都将使用 PopToggle() 插件切换关联内容对象的弹出或收起状态，如下所示：

```
if (multi) PopToggle(this.FO_C, type, w, h, msecs1, interruptible)
```

如果未设置 multi，则一次只能弹出一个内容对象，因此当选择新对象弹出时，之前弹出的对象必须被收起。这是通过在 for() 循环中遍历 headings 数组来实现的，如下所示：

```
for (j = 0 ; j < headings.length ; ++j)
if (O(O(headings[j]).FO_C).PO_IsUp && O(headings[j]) == this)
PopDown(O(O(headings[j]).FO_C).type, w, h, msecs1, interruptible)
```

变量 j 遍历 headings 数组中的每个元素，并检查每个元素关联的内容对象的 PO_IsUp 属性。如果它是 true 或 1，则内容对象当前处于弹出状态，因此将标题对象与此进行比较，此指的是被单击或鼠标经过的当前标题。如果它们匹配，则它们是同一个，因此不会发生任何事情，因为几行后的代码中当前选定的内容对象将被设置为弹出状态。

但是，如果发现处于弹出状态的内容对象与当前标题的内容对象不同，那么它就是之前弹出的那个对象，因此会通过调用 PopDown() 将其收起。此处使用的时间设置来自参数 msecs1。

最后，当前选定的内容对象被设置为弹出状态（如果它尚未弹出），如下所示：

```
if (!this.FO_C.PO_IsUp)
PopUp(this.FO_C, type, w, h, msecs2, interruptible)
```

此弹出操作在 msecs2 中有其自己的时间设置，因此通过为 msecs1 和 msecs2 使用不同的值，可以实现不同的折叠效果。

## 如何使用

使用此插件主要有两种方式。第一种是在手风琴菜单或折叠菜单中使用，另一种是将标题与内容分开，使控制对象位于显示内容的不同位置。第一种最适于鼠标单击操作，因为在过渡过程中，新元素可能会移到鼠标光标下，如果使用 onmouseover，可能会做出不需要的选择。

以下是一个由鼠标单击驱动的手风琴样式菜单示例：

```
<span id='h1'><b>News</b><div id='c1'>
&nbsp; &raquo; <a href='local.htm'>Local News</a><br />
&nbsp; &raquo; <a href='world.htm'>World News</a><br />
&nbsp; &raquo; <a href='entertainment.htm'>Entertainment News</a><br />
&nbsp; &raquo; <a href='business.html'>Business News</a><br />
&nbsp; &raquo; <a href='technology.html'>Technology News</a><br /> </div>
```

```
<span id='h2'><b>Sports</b></span><br /> <span id='c2'>
&nbsp; &raquo; <a href='football.html'>Football</a><br />
&nbsp; &raquo; <a href='baseball.html'>Baseball</a><br />
&nbsp; &raquo; <a href='hockey.html'>Hockey</a><br />
&nbsp; &raquo; <a href='soccer.html'>Soccer</a><br /> </div>
```

```
<span id='h3'><b>Weather</b></span><br /> <div id='c3'>
&nbsp; &raquo; <a href='movies.html'>Movies</a><br />
&nbsp; &raquo; <a href='music.html'>Music</a><br />
&nbsp; &raquo; <a href='television.html'>Television</a><br /> </div>
```

```
<span id='h4'><b>Links</b></span><br /> <div id='c4'>
&nbsp; &raquo; <a href='index.html'>Home Page</a><br />
&nbsp; &raquo; <a href='articles.html'>Articles</a><br />
&nbsp; &raquo; <a href='videos.html'>Videos</a><br />
&nbsp; &raquo; <a href='podcasts.html'>Podcasts</a><br /> </div>
```

```
<script>
window.onload = function()
{
headings = Array('h1', 'h2', 'h3', 'h4')
contents = Array('c1', 'c2', 'c3', 'c4')
FoldingMenu(headings, contents, 'click', 'inflate', 0,1,1,200,300,1)
}
</script>
```

我设计这个和大多数其他插件的方式是，它们不依赖你使用 CSS，除非是为了按照你想要的方式样式化菜单。当然，可以使用 CSS 在鼠标经过时应用不同的样式，但本书的目标是使你能够在标准 HTML 中设置对象，并用一小段 JavaScript 控制它们。

因此，此示例中的 HTML 创建了四个标题 span，每个标题下方都有一个包含链接的 span 部分，尽管这些内容可以是任何 HTML 或对象，例如图像等等。除了四个标题外，还有四个内容部分。

我特意在这里选择 span，因为浏览器会根据其内容自动知道其尺寸。Div 不同之处在于其宽度实际上是无限的（至少到达浏览器边缘），因此除非你设置它（例如使用 ResizeWidth() 插件），否则无法收缩 div 的宽度尺寸。

<script> 部分非常简单。创建了两个数组，一个用于标题，一个用于内容。接下来，调用 FoldingMenu() 插件，action 参数为 'click'，style 参数为 'inflate'，multi 参数为 0。w 和 h 参数设置为 0 和 1，以便在过渡期间调整对象的高度。

之后，msecs1 和 msecs2 分别设置为 200 和 300，以便收起需要 200 毫秒，弹出需要 300 毫秒。这比给它们相同的值能提供更有趣的效果。我建议你自己尝试修改它们，先给 msecs1 较大的值，然后给 msecs2 较大的值。你会发现可以创建各种有趣的效果。

你还可以通过将 type 改为其他值（如 'fade'、'zoom' 或 'instant'）来玩得开心；你也可以尝试修改 w 和 h 参数以更改宽度和高度（或两者）。别忘了，你还可以将 multi 改为 true 或 1，从而获得一种完全不同类型的菜单，其中标题会在其内容的弹出和收起状态之间切换。

## 使用 'hover' 动作

如果你打算提供悬停效果，则需要稍微不同地布局 HTML，以便当对象弹出时，它们不会在鼠标下方弹出，然后导致自动（且不需要的）mouseover 事件发生——这可能会导致弹出错误的部分。

以下是修改 HTML 以使用 FoldingMenu() 插件的 'hover' 动作的一种方法：

```
<span id='h1'><b>News</b></span> |
<span id='h2'><b>Sports</b></span> |
<span id='h3'><b>Weather</b></span> |
<span id='h4'><b>Links</b></span><br />

<span id='c1'>
&nbsp; &raquo; <a href='Local.html'>Local News</a>
&nbsp; &raquo; <a href='world.html'>World News</a>
&nbsp; &raquo; <a href='entertainment.html'>Entertainment News</a>
&nbsp; &raquo; <a href='business.html'>Business News</a>
&nbsp; &raquo; <a href='technology.html'>Technology News</a></span>

<span id='c2'>
&nbsp; &raquo; <a href='football.html'>Football</a>
&nbsp; &raquo; <a href='baseball.html'>Baseball</a>
&nbsp; &raquo; <a href='hockey.html'>Hockey</a>
&nbsp; &raquo; <a href='soccer.html'>Soccer</a></span>

<span id='c3'>
&nbsp; &raquo; <a href='movies.html'>Movies</a>
&nbsp; &raquo; <a href='music.html'>Music</a>
&nbsp; &raquo; <a href='television.html'>Television</a></span>

<span id='c4'>
&nbsp; &raquo; <a href='index.html'>Home Page</a>
&nbsp; &raquo; <a href='articles.html'>Articles</a>
&nbsp; &raquo; <a href='videos.html'>Videos</a>
&nbsp; &raquo; <a href='podcasts.html'>Podcasts</a></span>

<script>
window.onload = function()
{
  headings = Array('h1', 'h2', 'h3', 'h4')
  contents = Array('c1', 'c2', 'c3', 'c4')

  FoldingMenu(headings, contents, 'click', 'inflate', 0,1,1,200,300,1)
}
</script>





脚本部分与前一个示例相同；仅更改了 HTML，将所有标题放在顶部，内容部分位于其下方，如图 8-6 所示。

## 插件

```
function FoldingMenu(headings, contents, action, type, multi,
w, h, msecs1, msecs2, interruptible)
{
PopDown(contents.alias[1], type, w, h, 1, 0)
O(contents[0]).PO_IsUp = true

for (var j = 0 ; j < headings.length ; ++j)
{
O(headings[j]).FO_C = contents[j]
S(headings[j]).cursor = 'pointer'

if (action == 'hover') O(headings[j]).onmouseover = DoFoldingMenu
else O(headings[j]).onclick = DoFoldingMenu
}

function DoFoldingMenu()
{
if (multi) PopToggle(this.FO_C, type, w, h, msecs1, interruptible)
else
{
for (j = 0 ; j < headings.length ; ++j)
if (O(O(headings[j]).FO_C).PO_IsUp && O(headings[j]) != this)
PopDown(O(headings[j]).FO_C, type, w, h,
msecs1, interruptible)

if (IO(this.FO_C, PO_IsUp)
PopUp(this.FO_C, type, w, h, msecs2, interruptible)
}
}
}
```

图 8-6 该插件现在用于创建悬停动作菜单。

![](img/faacab81da20861e0f8059a56e67dfa4_260_0.png)

## 插件 65 ContextMenu()

使用此插件，您可以用自己的菜单替换标准的鼠标右键菜单。`ContextMenu()` 插件不仅仅是阻止普通用户查看页面源代码的一种方式，它还允许您创建整个 HTML 部分，并在用户单击鼠标右键时将其弹出到鼠标光标位置。在图 8-7 中，一个五金店的简单菜单已通过右键单击弹出。

### 关于插件

此插件需要一个对象，当右键单击时应弹出菜单，您也将该对象传递给它。它接受以下参数：

- `id` 应附加右键单击的对象——通常，您将附加到 `document` 对象，但您可以更具体地将不同的上下文菜单附加到不同的对象（不支持对象数组）
- `contents` 包含要显示的菜单的对象
- `type` 弹出和弹下菜单的过渡效果类型，可选 'fade'、'inflate'、'zoom' 或 'instant'
- `w` 如果适用且此参数为 `true` 或 `1`，则对象的宽度将在过渡期间修改
- `h` 如果适用且此参数为 `true` 或 `1`，则对象的高度将在过渡期间修改
- `msecs` 弹出过渡应花费的毫秒数

图 8-7 现在您可以创建自己的右键菜单。

![](img/faacab81da20861e0f8059a56e67dfa4_261_0.png)

## 变量、数组和函数

| 变量/函数 | 描述 |
|---|---|
| x, y | 包含内容位置左边和上边的局部变量 |
| MOUSE_X, MOUSE_Y | 包含当前鼠标 x 和 y 坐标的全局变量 |
| PO_IsUp | id 的属性，如果已弹下则为 false，否则表示已弹出 |
| FA_Flag | id 的属性，由 Fade() 插件在对 id 进行淡入淡出时设置 |
| DF_Flag | id 的属性，由 Deflate 或 Inflate() 插件在对 id 进行收缩或膨胀时设置 |
| zIndex | contents 的样式属性，包含其从前（最高）到后（最低）的深度位置 |
| Context_IID | id 的属性，通过调用 setInterval() 返回，稍后由 clearInterval() 使用 |
| SetInterval() | 启动重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| Locate() | 用于设置对象样式位置和坐标的插件 |
| PopUp() | 用于弹出先前弹下对象的插件 |
| PopDown() | 用于弹下对象的插件 |
| W(), H() | 用于返回对象宽度和高度的插件 |
| ContextUp() | 子函数，在鼠标右键单击时弹出 contents |
| ContextDown() | ContextUp() 的子函数，用于检查鼠标是否已移出 contents 所占空间，如果是则将其移除 |

## 工作原理

此插件首先使用 Locate() 插件将 contents 对象从 HTML 文档中的位置释放出来，使其样式位置为 ABS（值为 'absolute' 的全局变量）。接下来，它将其移出屏幕到几千像素外的位置，尽快将其从浏览器中移除，以免出现在您的页面中。

接下来，contents 被弹下，准备在需要时弹出，并且 id 的 oncontextmenu 事件被附加到 ContextUp() 子函数，该函数将在右键单击 id 时弹出 contents。执行此操作的三行代码如下：

```
Locate(contents, ABS, -10000, -10000)
PopDown(contents, type, 1, 1, 1, 0)
O(id).oncontextmenu = ContextUp
```

## ContextUp() 子函数

此子函数的目的是响应 id 上的右键单击事件。不过，它首先要做的是通过检查由 PopUp()、PopDown()、Fade()、Deflate() 和 Reflate() 插件创建的标志状态来确定是否可以继续，如下所示：

```
if (O(contents).PO_IsUp   ||
    O(contents).FA_Flag   ||
    O(contents).DF_Flag) return false
```

如果这些标志中有任何一个为 true，则 contents 已经弹出，或者某个过渡类型正在 contents 上执行，因此插件返回。

如果插件可以继续，它接下来将局部变量 x 和 y 设置为鼠标光标的当前坐标，然后通过调用 GO() 将弹出的 contents 移动到该位置。它调用 PopUp() 将其弹出，如下所示：

```
var x = MOUSE_X
var y = MOUSE_Y
GoTo(contents, x, y)
PopUp(contents, type, w, h, msecs, 1)
```

接下来，有必要确保在创建 contents div 之后创建或更改了 zIndex 属性的任何对象不会出现在其前面，因此将对象的 zIndex 属性设置为 ZINDEX 加 1 的值。ZINDEX 是跟踪对象迄今所使用的最高 zIndex 属性的全局变量，因此向此值加 1 可确保 contents 出现在浏览器中每个其他对象的顶部。执行此操作的语句如下：

```
S(contents).zIndex = ZINDEX + 1
```

插件需要一种方法来确定鼠标是否已移出 contents 所占区域，因此是否需要将其弹下。您可能认为将 onmouseout 事件附加到 contents 就能解决问题，但遗憾的是，这并非在所有情况下都可靠。原因是如果在 contents 中包含表单输入或其他元素，当鼠标经过它们时，浏览器会认为已移出 contents 对象上方，并会过早触发 onmouseout 事件。

因此，有必要跟踪鼠标位置，并且仅当鼠标移出对象边界时才将其弹下。为此，创建了一个重复中断，每隔 INTERVAL 毫秒调用一次子函数 ContextDown()，以查看鼠标是否仍在对象内部，如下所示：

```
O(id).Context_ID = setInterval(ContextDown, INTERVAL)
```

最后，return 语句返回 false 值，告诉浏览器取消调出标准右键菜单：

```
return false
```

## ContextDown 子子函数

此函数通过检查 MOUSE_X 和 MOUSE_Y 全局变量来监控鼠标位置：

```
if (MOUSE_X < x || MOUSE_X > (x + W(contents)) ||
    MOUSE_Y < y || MOUSE_Y > (y + H(contents)))
```

如果鼠标指针不在 contents 边界内，则将对象弹下，并通过调用 clearInterval() 停止重复中断，将其传递给调用 setInterval() 时保存的属性 ContextID 的值。此外，属性 PO_IsUp 被设置为 false，因为 contents 现已弹下：

```
PopDown(contents, type, w, h, msecs, 1)
clearInterval(O(contents).Context_ID)
O(contents).PO_IsUp = false
```

如果鼠标仍在 contents 边界内，则函数返回，以便在另一个 INTERVAL 毫秒后再次调用。

注意：通过稍微调整，此插件可以轻松调整为在上下文菜单周围创建一个小缓冲区，以便当鼠标稍微超出边界时菜单不会消失。

## 使用方法

要使用此插件，请使用 HTML（如果需要，也可使用 CSS）创建一个吸引人的菜单（或您希望右键单击调出的任何对象），并将其连同应附加的对象、要使用的弹出过渡类型以及过渡所需时间传递给插件。

以下示例为五金店创建了一个简单菜单：

```
<center><h1>Tom's Hardware</h1>
Right click anywhere for the main menu</center>

<span id="menu" style="center">
<font face="Arial" size="12"><b>
<font size="-3" color="#000d7d">
&nbsp;Tom's Hardware&nbsp;</font></b></font>
<a href="#">Kitchen</a><br />
<a href="#">Bathroom</a><br />
<a href="#">Furniture</a><br />
<a href="#">Lighting</a><br />
<a href="#">Flooring</a><br />
<a href="#">Decorating</a><br />
<a href="#">Electrical</a><br />
<a href="#">Plumbing</a><br />
<a href="#">Tools</a><br />
<a href="#">Gardening</a><br />
<a href="#">Offers</a></span>
</center></span>
```



<script>
window.onload = function()
{
    S('menu').backgroundColor = '#abcecb';
    S('menu').border
    = 'solid 1px';
    ContextMenu(document, 'menu', 'fade', 0, 0, 300)
}
</script>

HTML 部分显示一个简单的标题和说明性句子，后跟一个 ID 为 'menu' 的 span，其中包含几个链接。当然，这些链接无处可去，因为它们只包含 # 符号，但它们显示得好像有链接一样。

`<section>` 部分设置菜单的背景颜色，为其添加实线边框，然后调用 `ContextMenu()` 以准备浏览器处理右键单击。

你可能想要通过尝试不同的样式参数（如 'inflate'、'zoom' 和 'instant'）来玩转此示例。你也可以尝试 `w` 和 `h` 参数，以及 `msecs` 中的时序。

你还可以尝试创建一个对象并将菜单附加到该对象，而不是整个文档。或者尝试为不同的对象创建几个不同的菜单——一旦你将此插件加入 Web 工具包，你就正在朝着创建高度动态和交互式的网站迈进。

## 插件

```
function ContextMenu(id, contents, type, w, h, msecs)
{
    Locate(contents, ABS, -10000, -10000)
    PopDown(contents, type, 1, 1, 1, 0)
    O(id).oncontextmenu = ContextUp
}
```

```
function ContextUp()
{
    if (O(contents).PO_IsUp ||
        O(contents).FA_Flag ||
        O(contents).DF_Flag) return false

    var x = MOUSE_X
    var y = MOUSE_Y
    GoTo(contents, x, y)
    PopUp(contents, type, w, h, msecs, 1)
    S(contents).zindex = ZINDEX + 1
    O(id).Context_ID = setInterval(ContextDown, INTERVAL)
    return false
}
```

```
function ContextDown()
{
    if (MOUSE_X < x || MOUSE_X > (x + W(contents)) ||
        MOUSE_Y < y || MOUSE_Y > (y + H(contents)))
    {
        PopDown(contents, type, w, h, msecs, 1)
        clearInterval(O(id).Context_ID)
    }
}
```

```
O(contents).PO_IsUp = false
}
}
}
}
```

## 插件 66 DockBar()

此插件向浏览器添加一个类似 Mac OS X 所用的停靠栏。它易于配置，并可附加到浏览器的四个边缘中的任意一个。图 8-8 显示了使用此插件将六个停靠栏图标附加到浏览器底边的情况，其中一个正在放大。

### 关于插件

此插件接受一个包含对象及其内部的元素列表，并将其转换为可附加到浏览器任意边缘的停靠栏。它需要以下参数：

- id: 一个包含对象，例如 div 或 span，用于保存单个停靠栏元素——这不能是数组
- items: 位于 id 内部的对象数组，通常包含图像
- where: 应附加栏的边缘，可选 'top'、'bottom'、'left' 或 'right'
- increase: 鼠标悬停在项目上时，项目应放大的百分比
- msecs: 过渡应花费的毫秒数

![](img/faacab81da20861e0f8059a56e67dfa4_266_0.png)

图 8-8 使用此插件创建令人印象深刻的停靠栏。

### 变量、数组和函数

| j | 用于遍历 `items` 数组的局部变量 |
| --- | --- |
| oldW, oldH | 包含项目原始宽度和高度的局部变量 |
| TP, BM | 包含字符串 'top' 和 'bottom' 的全局变量 |
| verticalAlign | 元素数组的样式属性 |
| align | `items` 数组元素的属性 |
| cursor | `items` 数组元素的样式属性，用于设置鼠标光标图标 |
| DB_Parent | `items` 数组中每个元素的属性，包含 `id` 的副本 |
| DB_Where | `items` 数组中每个元素的属性，包含 `where` 的副本 |
| DB_Name | `items` 数组中每个元素的属性，包含元素的副本 |
| DB_OldW, DB_OldH | `items` 数组中每个元素的属性，包含元素的原始宽度和高度 |
| DB_NewW, DB_NewH | `items` 数组中每个元素的属性，包含元素的放大后宽度和高度 |
| onmouseover | `items` 数组中每个元素的事件，用于附加到 `DockUp()` |
| onmouseout | `items` 数组中每个元素的事件，用于附加到 `DockDown()` |
| Math.round() | 将浮点数转换为整数的函数 |
| Position() | 用于更改对象样式位置的插件 |
| GoToEdge() | 用于将对象移动到浏览器边缘的插件 |
| Zoom() | 用于放大或缩小对象的插件 |
| DockUp() | 用于放大对象的子函数 |
| DockDown() | 用于缩小对象的子函数 |

### 工作原理

此插件首先将 `id` 中的包含对象从浏览器中释放，并为其设置样式位置为 'fixed'，以确保即使滚动浏览器，停靠栏也会保持原位，如下所示（Fixing 是值为 'fixed' 的全局变量）：

```
Position(id, FIX)
```

然后，使用局部变量 j 作为索引指针，在 for() 循环中遍历 items 数组中的所有元素，循环内的第一条语句设置每个元素的对齐方式，如下所示：

```
for (var j = 0 ; j < items.length ; ++j)
{
    if (where == TP || where == BM)
    S(items[j]).verticalAlign = where
    else O(items[j]).align = where
}
```

如果 where 参数的值为 'top' 或 'bottom'（由全局变量 TP 和 BM 测试），则将元素的 verticalAlign 样式属性设置为 where 中的值。否则，where 必须为 'left' 或 'right'，因此将该值赋给元素的 align 属性。

接下来，从 W() 和 H() 插件中提取每个元素的原始宽度和高度，并将其放入局部变量 oldw 和 oldh 中，如下所示：

```
var oldw = W(items[j])
var oldh = H(items[j])
```

之后，将鼠标悬停在元素上时显示的光标设置为 'pointer'，并创建多个属性，如下所示：

```
S(items[j]).cursor = 'pointer'
O(items[j]).DB_Parent = id
O(items[j]).DB_Where = where
O(items[j]).DB_OldW = oldw
O(items[j]).DB_OldH = oldh
O(items[j]).DB_NewW = Math.round(oldw + oldw * increase / 100)
O(items[j]).DB_NewH = Math.round(oldh + oldh * increase / 100)
```

这会导致有关元素及其所在包含对象的信息被存储为元素的新属性。随后，以下 DockUp() 和 DockDown() 子函数以及此插件所依赖的 Zoom() 插件都可以引用这些属性。

首先，将 id 对象复制到 DB_Parent 属性。接下来，复制 where 中的值，以便 Zoom() 知道在元素放大时将其放置在何处，并将 oldw 和 oldh 添加为属性，以告知 Zoom() 从何处开始放大。元素应放大到的宽度和高度也通过按 increase 中的百分比值增加原始宽度和高度来计算，并放置在 DB_NewW 和 DB_NewH 属性中。

此循环中的最后两条语句分别将 DockUp() 和 DockDown() 子函数附加到元素的 onmouseover 和 onmouseout 事件，如下所示：

```
O(items[j]).onmouseover = DockUp
O(items[j]).onmouseout = DockDown
```

最后，在代码的设置部分，将包含对象 id 移动到 where 值指示的边缘，如下所示：

```
GoToEdge(id, where, 50)
```

### DockUp() 和 DockDown() 子函数

这两个函数通过将伪对象 this 的各种属性传递给 Zoom() 插件，来触发元素的弹出或弹回；this 是一个关键字，表示触发调用该函数的事件的对象。

这两个函数非常相似，只需交换元素原始尺寸和较大尺寸的位置。放大对象的语句如下：

```
Zoom(this, 1, 1, O(this).DB_OldW, O(this).DB_OldH,
O(this).DB_NewW, O(this).DB_NewH, msecs, 0, 1)
```

此语句将其缩回：

```
Zoom(this, 1, O(this).DB_NewW, O(this).DB_NewH,
O(this).DB_OldW, O(this).DB_OldH, msecs, 0, 1)
```

### 使用方法

要使用此插件创建停靠栏，首先需要创建一个 HTML 对象来包含各种元素。通常，一个简单的 span 或 div 就足够了。接下来，将构成停靠栏的元素放入该容器中。通常，你会想要使用图像，但如果愿意，也可以使用其他对象。

下面是一个创建六图标停靠栏的示例：

```
<span id='dock'>
<img id='i1' src='i1.gif' />
<img id='i2' src='i2.gif' />
<img id='i3' src='i3.gif' />
<img id='i4' src='i4.gif' />
<img id='i5' src='i5.gif' />
<img id='i6' src='i6.gif' />
</span>

<script>
window.onload = function()
{
Position('dock', PIX)
ids = Array('i1', 'i2', 'i3', 'i4', 'i5', 'i6')
DockBar('dock', ids, 'bottom', 32, 256)
}
</script>
```

如你所见，这一切都非常简单，易于组装。我只将图像放在 span 中，但你可能希望将每个图像包裹在 <a href=...>...</a> 标签对中，以赋予它们点击操作。

在此示例中，我将停靠栏放在底部，但只需将 where 参数从 'bottom' 快速更改为 'top'，即可将其移动到浏览器顶部。

如果希望将停靠栏放置在浏览器的左侧或右侧边缘，则需要稍微修改 HTML，如下所示：

```
<span id='dock'>
<img id='i1' src='i1.gif' /><br clear='all' />
<img id='i2' src='i2.gif' /><br clear='all' />
<img id='i3' src='i3.gif' /><br clear='all' />
<img id='i4' src='i4.gif' /><br clear='all' />
```



<img id='15' src='15.gif' /><br clear='all' />
<img id='16' src='16.gif' />
</span>

注意，我添加的全是一些 `<br clear='all' />` 语句，以确保元素上下排列。现在，你可以在 `<script>` 部分将 `where` 参数改为 `'left'` 或 `'right'`，以便将停靠栏附加到左侧或右侧边缘。

> 提示 你可以为包围的 span 应用背景或渐变，以获得更好的效果。

## 插件

```
function DockBar(id, items, where, increase, msecs)
{
    Position(id, FIX)

    for (var j = 0 ; j < items.length ; ++j)
    {
        if (where == TP || where == BM)
            S(items[j]).verticalAlign = where
        else
            O(items[j]).align = where

        var oldw = W(items[j])
        var oldh = H(items[j])

        S(items[j]).cursor = 'pointer'
        O(items[j]).DB_Parent = id
        O(items[j]).DB_Where = where
        O(items[j]).DB_OldW = oldw
        O(items[j]).DB_OldH = oldh
        O(items[j]).DB_NewW = Math.round(oldw + oldw * increase / 100)
        O(items[j]).DB_NewH = Math.round(oldh + oldh * increase / 100)

        O(items[j]).onmouseover = DockUp
        O(items[j]).onmouseout = DockDown
    }

    GoToEdge(id, where, 50)
}

function DockUp()
{
    Zoom(this, 1, 1, O(this).DB_OldW, O(this).DB_OldH,
        O(this).DB_NewW, O(this).DB_NewH, msecs, 0, 1)
}

function DockDown()
{
    Zoom(this, 1, 1, O(this).DB_NewW, O(this).DB_NewH,
        O(this).DB_OldW, O(this).DB_OldH, msecs, 0, 1)
}
```

## RollOver()

你几乎肯定见过并使用过鼠标悬停时会变化的翻转图片，但有没有想过让翻转对象也做同样的事情？这个插件正是为此而设。使用它，翻转对象可以包含 HTML、图片以及你喜欢的任何内容，因此比简单的图片翻转功能强大得多。

图 8-9 展示了一个分类广告网站上的广告。当你将鼠标悬停在广告上时，它会翻转以显示图 8-10 中的新详细信息。

### 关于插件

此插件接受两个对象，可以是图片、div 或包含 HTML 和/或图片的 span。它会创建一个翻转效果，使得当鼠标移过第一个对象时显示第二个对象。它需要以下参数：

- **ro1** 一个对象、对象 ID，或对象及/或对象 ID 的数组——如果是数组，则 ro2 也必须是包含相同元素数量的数组
- **ro2** 一个对象、对象 ID，或对象及/或对象 ID 的数组——仅当 ro1 是数组时，此项才应为数组

### 变量、数组和函数

| 变量/函数 | 描述 |
|---|---|
| a | 包含 ro1 和 ro2 中对象的局部数组 |
| w, h | 包含对象宽度和高度的局部变量 |
| x, y | 包含对象左上角坐标的局部变量 |
| iid | 包含调用 setInterval() 结果的局部变量，稍后用于调用 clearInterval() |
| MOUSE_X, MOUSE_Y | 包含鼠标指针当前水平和垂直位置的全局变量 |
| Hide() | 用于隐藏对象的插件 |
| HideToggle() | 用于切换对象隐藏/显示状态的插件 |
| Locate() | 用于将对象移动到另一位置并为其分配样式 position 属性（如 'relative' 或 'absolute'）等的插件 |
| onmouseover | ro1 的事件，用于调用 DoRoll() 子函数 |
| DoRoll() | 用于从 ro1 执行翻转到 ro2，然后设置重复中断以调用 RollCheck() 子函数，查看鼠标是否已移开的子函数 |
| RollCheck() | 子子函数，被调用时每隔 INTERVAL 毫秒返回一次，除非鼠标已移开 ro2，在这种情况下对象会再次翻转回来 |

### 工作原理

此插件支持数组和单个对象，在所有插件中几乎是独一无二的，因为如果第一个参数是数组，则第二个参数也必须是数组。

图 8-9
此“出售”分类广告已附加了翻转效果。

![](img/faacab81da20861e0f8059a56e67dfa4_272_0.png)

通常，如果第一个参数是数组，第二个参数（单个对象）会被分配给数组的所有元素，但此插件要求要么是两个单个对象，要么是两个数组。在前一种情况下，第一个对象会与第二个对象进行翻转。在后一种情况下，第一个数组的每个元素都会与第二个数组中对应的元素进行翻转。代码的前几行用于递归地将两个数组的元素作为单个项传回同一函数，以便作为单个项进行处理（没有错误检查，因此请确保传入两个匹配的数组或两个对象）：

```
if (r1 instanceof Array)
{
    for (var j = 0 ; j < r1.length ; ++j)
        RollOver(r1[j], r2[j])
    return
}
```

接下来，将元素 r1 和 r2 赋值给局部数组 a，以便后续函数更容易访问它们。然后，将对象的宽度、高度以及水平和垂直位置保存在局部变量 w、h、x 和 y 中，如下所示：

```
var a = Array(r1, r2)
var w = W(r1) + 1
var h = H(r1) + 1
var x = X(r1)
var y = Y(r1)
```

图 8-10
当鼠标移过时，显示第二个对象。

![](img/faacab81da20861e0f8059a56e67dfa4_272_1.png)

宽度和高度各加了一个像素，以解决某些浏览器中边界处可能出现异常的问题，否则这可能导致翻转效果快速循环。

主设置部分的最后三行隐藏 r2，使只有 r1 可见，然后将 r1 和 r2 都定位到其包围对象相对的 0,0 偏移处，使它们重叠在一起。最后，一个 onmouseover 事件将 DoRoll() 子函数附加到 r1 的 onmouseover 事件，如下所示：

```
Hide(r2)
Locate(a, REL, 0, 0)
O(r1).onmouseover = DoRoll
```

### DoRoll() 子函数

此函数交换两个对象的可见性属性，使 r2 可见且 r1 隐藏。然后，它设置一个重复中断，每隔 INTERVAL 毫秒调用一次 RollCheck() 子子函数，如下所示：

```
HideToggle(a)
var iid = setInterval(RollCheck, INTERVAL)
```

局部变量 iid 被赋予 setInterval() 返回的值，稍后将由 clearInterval() 用于取消重复中断。

### RollCheck() 子函数

此函数仅检查鼠标是否已移出对象所占据的区域。如果是，它会将两个对象交换回来，使 r1 可见且 r2 再次隐藏。然后，它通过调用 clearInterval() 取消重复中断，如下所示：

```
if (MOUSE_X < x || MOUSE_X > x + w ||
    MOUSE_Y < y || MOUSE_Y > y + h)
{
    HideToggle(a)
    clearInterval(iid)
}
```

### 为什么不使用 onmouseout 而使用 RollCheck()？

尽管我很想使用 onmouseout 来代替 RollCheck()，但对于包含许多不同项目的对象来说，这样做是不可能的，因为在这些项目之间移动鼠标光标通常会触发不需要的 onmouseout 事件。因此，最简单且 100% 可靠的解决方案是检查鼠标是否已移出区域，然后调用原本应附加到 onmouseout 事件的代码。

### 如何使用

要使用此插件，你需要准备两个宽度和高度相同的对象。然后可以将它们作为参数传入。或者，如果你愿意，可以创建几组匹配的配对用作翻转效果，并将两个数组传递给插件。如果你需要创建许多组，这样可以节省重复调用插件的次数。

下面是一个示例，使用两个单个对象为分类广告创建翻转效果：

```
<div id="r1">
<img id="p1" src="palace.png" align="left">
For sale: 6-room, 300-year-old central London house, located
close to all the amenities, right in the heart of Westminster city.</div>
```

```
<div id="r2">
<img id="p2" src="plan.png" align="right">
829,818 sq ft: Historical setting, famous residents, exquisitely
decorated throughout. Phone 555 1234 for more details.</div>
```

```
<script>
window.onload = function()
{
rolls = Array('r1', 'r2')
S(rolls).border('1', 'solid 1px')
Resize(rolls, 320, 100)
S('p1').paddingRight = Px(10)
S('p2').paddingLeft = Px(10)
RollOver('r1', 'r2')
}
</script>
```

HTML 部分创建两个 div，并在每个 div 中放置一些文本和一张图片。然后，<script> 部分创建数组 rolls，为每个对象添加边框，并将它们都调整为 320×100 像素。

对 S() 插件的几次调用在图片周围设置了一些内边距，以便文本不会紧贴图片对齐，然后调用 RollOver() 插件将两个对象合并为一个翻转效果。

### 插件

```
function RollOver(r1, r2)
{
if (r1 instanceof Array)
{
for (var j = 0 ; j < r1.length ; ++j)
RollOver(r1[j], r2[j])
return
}
```

```
var a = Array(r1, r2)
var w = W(r1) + 1
var h = H(r1) + 1
var x = X(r1)
var y = Y(r1)
Hide(r2)
Locate(a, REL, 0, 0)
O(r1).onmouseover = DoRoll
```

```
function DoRoll()
{
```





```
HideToggle(a)
var iid = setInterval(RollCheck, INTERVAL)
function RollCheck()
{
    if (MOUSE_X < x || MOUSE_X > x + w ||
        MOUSE_Y < y || MOUSE_Y > y + h)
    {
        HideToggle(a)
        clearInterval(iid)
    }
}
}
```

## Breadcrumbs()

此插件提供一条自动生成的“面包屑”路径，从网站的主页一直到当前页面。借助它，用户可以单击一次，从当前页面回溯到主页之间的任何位置。图 8-11 展示了该插件在 Windows PC 的本地文件系统页面上的使用情况。

## 关于插件

此插件返回用于从当前网页创建返回主页的面包屑路径的 HTML。它需要以下参数：

- **spacer** 用于在每个面包屑之间放置的字符串

## 变量、数组和函数

| parts | 包含当前页面 URL（已拆分为各部分）的本地数组 |
| --- | --- |
| crumbs | 用于构建面包屑的本地数组 |
| title | 包含当前网页标题（如果有）的本地变量 |
| url | 包含网站 URL 的本地变量 |
| display | 包含要返回的主 HTML 的本地变量 |
| j | 用于遍历不同数组的本地变量 |
| push() | 将值推入数组的函数 |
| InsVars() | 将值插入字符串的插件 |

## 工作原理

此插件从 self.location.href 获取当前页面的路径，并在 ? 字符处（如果存在）将其拆分，以从任何查询字符串中提取主 URL。然后，? 之前的部分再次在每个 / 字符处拆分，结果被放入数组 parts 中。

之后，将创建 crumbs 数组，它将被构建为包含路径。它被赋予初始值 parts[0]（将是 http: 或 ftp: 等等），后跟字符串“//”，如下所示：

```
var parts = self.location.href.split('?')[0].split('/')
var crumbs = Array(parts[0] + '//')
```

接下来，一个 for() 循环遍历 parts 数组中除前两个元素外的所有元素，使用 push() 函数将 URL 重新组装到 crumbs 数组中，如下所示：

```
for (var j = 2 ; j < parts.length ; ++j)
{
  if (parts[j] == '') crumbs[0] += '/'
  else crumbs.push(parts[j])
}
```

接下来的三行代码提取页面标题（如果有）、网站的主 URL 以及第一个名为“Home”的面包屑，如下所示：

```
var title = document.title ? document.title : parts[j - 1]
var url = crumbs[0] + crumbs[1]
var display = InsVars('<a href="#1">Home</a>', url)
```

InsVars() 插件将 url 的值插入字符串 display 中，替换 #1。如果未找到标题，则改用当前页面的文件名。然后，如果未为 spacer（用于在每个面包屑之间放置的参数）提供参数，则 spacer 被赋予单个空格的默认值：

```
if (typeof spacer == 'UNDEF') gap = ' '
```

之后，另一个 for() 循环从 crumbs 数组中提取每个元素，并将其（前面带有 / 字符）附加到带有合适 HTML 锚标签的 display 字符串中，如下所示：

```
for (j = 2 ; j < crumbs.length - 1 ; ++j)
{
  url += '/' + crumbs[j]
  display += spacer + InsVars('<a href="#1">#2</a>', url, crumbs[j])
}
```

最后，将 display 的内容返回，前面加上另一个 spacer 字符串，后面跟着页面标题：

```
return display + spacer + title
```

## 使用方法

要使用此插件，请传递一个字符串作为面包屑之间的 spacer，将返回面包屑字符串。下面是一个简单示例：

```
<div id="bc"></div>

<script>
window.onload = function()
{
    O('bc').innerHTML = Breadcrumbs(' &raquo; ')
}
</script>
```

HTML 部分创建一个用于放置结果的 div，而 <script> 部分进行单次调用并将结果放入 div 的 innerHTML 属性中。由于返回的是简单的纯 HTML，您可以使用 CSS 对返回的字符串进行样式设置，以使其符合您的网页设计。

## 插件

```
function Breadcrumbs(spacer)
{
    var parts = self.location.href.split('?')[0].split('/')
    var crumbs = Array(parts[0] + '//')

    for (var j = 2 ; j < parts.length ; ++j)
    {
        if (parts[j] == '') crumbs[0] += '/'
        else crumbs.push(parts[j])
    }

    var title = document.title ? document.title : parts[j - 1]
    var url   = crumbs[0] + crumbs[1]
    var display = InsVars("<a href='#1'>Home</a>", url)

    if (typeof spacer == 'UNDEFINED' gap = ' '
    for (j = 2 ; j < crumbs.length - 1 ; ++j)
    {
        url   += '/' + crumbs[j]
        display += spacer + InsVars("<a href='#1'>#2</a>", url, crumbs[j])
    }

    return display + spacer + title
}
```

## BrowserWindow()

在浏览器自带拦截器之前，你难道不讨厌弹出式窗口吗？依我看，弹出式窗口的概念本身没有问题，只是网站太容易用它们淹没你，一旦人人都开始使用，它就变成了一场噩梦。

不过，在 1990 年代我建立一个互联网电台时，我很好地利用了弹出式窗口，将其实现为音频播放器控制台，这样人们在继续在主浏览器窗口中冲浪的同时就可以收听广播。也许部分是因为新奇感，大多数网站访问者在收听我们的节目时都会长时间保持这些弹出式窗口打开。

尽管如今弹出式窗口名声不佳，但它们确实有很多合理的用途，例如提供警报和即时消息通知。此插件提供一种多功能的浏览器内弹出式窗口，比打开新的浏览器窗口弹出式窗口更加用户友好——而后者通常无论如何都会被拦截。它还赋予用户完全控制权，因为它可以在浏览器窗口中移动，并且很容易关闭。

借助此插件，您可以要求用户提供登录详细信息、在论坛中显示另一用户的私信、提供选项列表等等。或者，如图 8-12 所示，当用户单击链接时，您可以弹出一个窗口以提供更多详细信息。它的妙处在于用户拥有完全控制权。他们可以保持窗口置顶并移动它以露出被其遮挡的任何内容，或者直接关闭它。

## 关于插件

此插件创建一个可由用户移动并可再次弹回的浏览器内弹出式窗口。它需要以下参数：

- `id` 标识主容器的对象或对象 ID——这可能不是数组
- `headerid` 标识可拖动标题的对象或对象 ID
- `closeid` 标识关闭按钮的对象或对象 ID
- `x & y` 弹出式窗口的左上角坐标

图 8-12 创建浏览器内弹出式窗口

![](img/faacab81da20861e0f8059a56e67dfa4_278_0.png)

- **bounds** 如果为 true，则强制弹出式窗口保持在浏览器窗口内，否则它可能会被移出边缘
- **type** 弹出或收起弹出式窗口时使用的过渡类型，可以是 ‘fade’、‘inflate’、‘zoom’ 或 ‘instant’
- **w & h** 如果 type 为 ‘inflate’ 或 ‘zoom’，w 和 h 指定将被修改的维度，否则这些值将被忽略
- **msecs** 弹出或收起弹出式窗口所需的毫秒数（除非 type 为 ‘instant’）
- **interruptible** 如果为 true，则在弹出式窗口的弹出过渡期间可以被收起调用中断

## 变量、数组和函数

| browserw, browserh | 包含浏览器宽度和高度的本地变量 |
| --- | --- |
| borderw, borderh | 包含弹出式窗口左右和上下边框总宽度的本地变量 |
| popupw, popuph | 包含弹出式窗口宽度和高度的本地变量 |
| xoffset, yoffset | BMMove() 子函数的本地变量，包含弹出式窗口位置与当前鼠标位置之间的差值 |
| x, y | DoBMMove() 子子函数的本地变量，包含当前鼠标位置与保存鼠标位置之间的差值 |
| r, b | DoBMMove() 子子函数的本地变量，如果 bounds 为 true，则包含弹出式窗口允许的右侧和底部最大坐标 |
| cursor | closeid 的样式属性，当鼠标经过时设置为 ‘pointer’ |
| onclick | id 的事件，附加到 BMToFront() 子函数，以及 closeid 的事件，附加到 BWCloseWindow() 子函数 |
| onmousedown | headerid 的事件，附加到 BMMove() 子函数 |
| MOUSE_X, MOUSE_Y | 包含鼠标光标坐标的全局变量 |
| MOUSE_DOWN | 当鼠标按钮按下时设置为 true 的全局变量 |
| MOUSE_IN | 当鼠标光标在浏览器范围内时设置为 true 的全局变量 |
| SCROLL_X, SCROLL_Y | 包含文档在水平和垂直方向滚动像素数的全局变量 |
| setInterval() | 启动重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| Math.max() | 返回两个值中最大值的函数 |
| Math.min() | 返回两个值中最小值的函数 |
| PreventAction() | 阻止事件发生的插件 |



| GoTo() | 用于将对象移动到新位置的插件 |
| :--- | :--- |
| PopUp() | 用于弹出先前被弹下的对象的插件 |
| PopDown() | 用于弹下对象的插件 |
| BWToFront() | 用于将弹出窗口置于前面的子函数 |
| BWCloseWindow() | 用于关闭弹出窗口的子函数 |
| BWMove() | 用于准备在拖动时移动弹出窗口的子函数 |
| DoBWMove() | 用于在拖动时移动弹出窗口的子子函数 |

## 它的工作原理

此插件首先要做的就是将弹出窗口移动到正确位置并启动弹出过程，如下所示：

```
GoTo(id, x, y)
PopUp(id, type, w, h, msecs, interruptible)
```

接下来，将一些局部变量赋值，以跟踪浏览器的尺寸、弹出窗口的边框（如果有）及其宽度和高度，如下所示：

```
var browserw = GetWindowWidth()
var browserh = GetWindowHeight()
var borderw = NoPx(S[id].borderLeftWidth) +
    NoPx(S[id].borderRightWidth)
var borderh = NoPx(S[id].borderTopWidth) +
    NoPx(S[id].borderBottomWidth)
var popupw = id.width
var popuph = id.height
```

然后，当鼠标光标移过 `closeid` 对象时，光标将变为指针，该对象用作关闭按钮。之后，`BWToFront()` 子函数被分配给弹出窗口的 `onclick` 事件，因此每当您单击弹出窗口的任何位置时，如果它被另一个窗口部分遮挡，它就会被置于前面。

此外，`closeid` 对象被分配给 `BWCloseWindow()` 子函数，因此单击关闭按钮会将窗口弹下，而 `BWMove()` 子函数被附加到标题对象，以便您可以单击并拖动标题来移动弹出窗口，如下所示：

```
S[closeid].cursor = 'pointer'
O[id].onclick = BWToFront
O[closeid].onclick = BWCloseWindow
O[headerid].onmousedown = BWMove
```

代码主设置部分的最后几行使用 `PreventAction()` 插件禁用 `headerid` 和 `closeid` 对象上的 'select' 事件。如果不这样做，快速拖动弹出窗口可能会突出显示标题文本的部分内容，因为弹出窗口会拖在指针后面。这种不美观的行为通过以下方式防止：

```
PreventAction(headerid, 'select', true)
PreventAction(closeid, 'select', true)
```

### BWToFront() 和 BWCloseWindow() 子函数

BWToFront() 函数只需更改弹出窗口的样式 zIndex 属性，使其置于前面，如下所示：

```
S(id).zIndex = zINDEX
```

每次单击类似 id 的浏览器内窗口时，都会调用此函数，将其移至前面，并更新 zINDEX 中的值。

BWCloseWindow() 函数将弹出窗口弹下，如下所示：

```
PopDown(id, type, w, h, msecs, interruptible)
```

### BWMove 子函数

此子函数的任务是为弹出窗口的拖动做准备。首先，通过调用 BWToFront() 将弹出窗口置于前面，并将鼠标光标更改为操作系统用于移动窗口的图标，如下所示：

```
BWToFront()
```

```
S(headerid).cursor = 'move'
```

接下来，它将弹出窗口的当前角和当前鼠标位置的副本放入 xoffset 和 yoffset 中，并调用 setInterval() 每 10 毫秒创建重复中断到 DoBWMove() 子子函数，以允许对象被拖动，如下所示：

```
var xoffset = MOUSE_X - X(id)
var yoffset = MOUSE_Y - Y(id)
var id = setInterval(DoBWMove, 10)
```

### DoBWMove() 子子函数

这是实际移动弹出窗口的函数。它首先将局部变量 x 和 y 设置为当前鼠标位置与最初调用 BWMove() 时存储在 xoffset 和 yoffset 中的位置之间的差值，如下所示：

```
var x = MOUSE_X - xoffset
var y = MOUSE_Y - yoffset
```

然后测试 bounds 参数。如果它为 true 或 1，则弹出窗口必须保持在主浏览器窗口内，弹出窗口可以到达的最远水平和垂直位置将放入局部变量 r 和 b（分别表示右和底）。然后使用这些值计算 x 和 y 的新值，使用 Math.min() 和 Math.max() 函数确保弹出窗口保持在边界内，如下所示：

```
var r = browserw - popupw - borderw + SCROLL_X
var b = browserh - popuph - borderh + SCROLL_Y
x = Math.max(0, Math.min(x, r))
y = Math.max(0, Math.min(y, b))
```

接下来，测试当前鼠标位置，看它是否在浏览器窗口边界之外，或者鼠标按钮是否不再按下。在这些情况下，必须终止弹出窗口的拖动，因此调用 clearInterval() 函数停止重复中断，并将 headerid 对象的鼠标光标图标恢复为默认值，如下所示：

```
if (MOUSE_X < 0 || MOUSE_X > (browserw + SCROLL_X) ||
    MOUSE_Y < 0 || MOUSE_Y > (browserh + SCROLL_Y) ||
    !MOUSE_DOWN)
{
    clearInterval(id)
    S(headerid).cursor = 'default'
}
```

最后，无论中断是否已停止，都会调用 GoTo() 来更新弹出窗口的位置，如下所示：

```
GoTo(id, x, y)
```

如果中断未关闭，DoBWMove() 将在再过 10 毫秒后再次调用，依此类推，直到停止拖动对象。

使用 SCROLL_X 和 SCROLL_Y 意味着，只要它们的样式 position 属性为 'absolute'，这些窗口就可以在文档中的任何位置弹出，而不仅仅是在可视区域内。

## 如何使用

要使用此插件，必须首先创建一个将作为插件主容器的对象。这可以是一个 div、一个 span，甚至是一个表格。然后需要在此容器中放置几个不同的元素，即用于拖动弹出窗口的标题和用于关闭弹出窗口的关闭按钮。完成此操作后，您可以在弹出窗口中放置任何其他内容，它就可以被调用了。

以下示例使用表格来创建各种元素。许多人会说这不是表格的正确用法，我应该使用 CSS。但是，本示例的目标是尽可能避免样式设置，并提供最基本的结构以便于跟踪。简单的表格易于理解，并且比 CSS 样式设置使用的代码更少：

```
<div id='click'><u>Click me to raise the window</u></div>

<table id='window' bgcolor='lightblue' cellpadding='5'>
<tr>
<td id='header' width='310' align='center'>
<font face='Arial'><b>In Browser Window</b></font>
</td>
<td id='close' width='20' bgcolor='red' align='center'>
<font face='Arial' color='white'><b>X</b></font>
</td>
</tr>
<tr>
<td id='content' colspan='2' bgcolor='#eeeeee'>
<img id='image' src='pjsmall.png' align='left' />
<font face='Verdana' size='2'>
JavaScript is the free language built into all modern browsers and is the power behind dynamic HTML and the Ajax used for Web 2.0 websites. <br />&nbsp; &nbsp; Plug-in JavaScript is aimed squarely at people who have learned basic HTML (and perhaps a little CSS) but are interested in doing more. For more details please see: <a href="http://pluginsjavascript.com/" target='New'>visit the website.</a> </font> </td> </tr> </table>
```

```
<script>
window.onload = function()
{
    Hide('window')
    x = (GetWindowWidth() - 330) / 2
    y = (GetWindowHeight() - 245) / 2
    S('window').border = 'solid 2px'
    Position('window', 'ABS')
    PopDown('window', 'fade', null, null, 1, false)
    Resize('window', 330, 245)
    S('click').cursor = 'pointer'
    S('Image').paddingRight = Px(10)
    S('content').border = 'solid 1px'
    S('content').textAlign = 'justify'
    O('click').onclick = function()
    {
        BrowserWindow('window', 'header', 'close', x, y, true,
        'fade', null, null, null, 500, false)
    }
}
</script>
```

HTML 部分首先创建一个可单击以显示弹出窗口的 div。其下方是一个包含三个部分的表格：标题、关闭按钮和内容部分。<script> 部分的代码首先计算正确的坐标以将弹出窗口放置在浏览器中央，为弹出窗口添加 2 像素宽的实线边框，并使用 Position() 插件为弹出窗口设置 'absolute' 样式，这使其脱离 HTML 中的位置，从而可以在文档中移动到任何位置。如果您希望将弹出窗口限制在仅停留在浏览器视口内，可以使用 'fixed' 样式位置。然后调用 PopDown() 插件，值为 1 毫秒，以快速隐藏弹出窗口。使用 'fade' 过渡类型很重要，以便以后弹出窗口，因为过渡类型必须匹配，否则会出现奇怪的错误。然后调整窗口大小以确保其具有设定的尺寸，并且为了防止内容从弹出窗口溢出，其 overflow 样式属性设置为 'hidden'。





接下来，设置了四个样式属性，为第一个div添加鼠标指针光标，为图像添加少量内边距，在标题和内容之间提供1像素边框，并将文本设置为两端对齐。这些都不是必需的，但包含它们是为了展示如何从JavaScript像从HTML的<style>部分一样轻松地添加少量样式。

最后，div的onclick事件被设置为调用BrowserWindow()插件。

> 注意 因为我使用表格作为此弹出窗口的容器对象，所以它对'deflate'或'zoom'过渡效果的处理都非常糟糕，因为表格尺寸是固定的，不会按需折叠。如果您希望创建使用其中任何一种过渡类型的弹出窗口，则需要使用divs、spans和CSS来构建容器对象。

## 插件

```javascript
function BrowserWindow(id, headerid, closed, x, y, bounds,
    type, w, h, msecs, interruptible)
{
    Goto(id, x, y)
    PopUp(id, type, w, h, msecs, interruptible)

    var browserw = GetWindowWidth()
    var browserh = GetWindowHeight()
    var borderw = NoPx(S(id).borderLeftWidth) +
        NoPx(S(id).borderRightWidth)
    var borderh = NoPx(S(id).borderTopWidth) +
        NoPx(S(id).borderBottomWidth)
    var popupw = W(id)
    var popuph = H(id)

    S(closed).cursor = 'pointer'
    O(id).onclick = BWToFront
    O(closed).onclick = BWCloseWindow
    O(headerid).onmousedown = BWMove

    PreventAction(headerid, 'select', true)
    PreventAction(closed, 'select', true)

function BWToFront()
{
    S(id).zIndex = ++ZINDEX
}

function BWCloseWindow()
{
    PopDown(id, type, w, h, msecs, interruptible)
}

function BWMove()
{
    BWToFront()
    S(headerid).cursor = 'move'
}

var xoffset = MOUSE_X - X(id)
var yoffset = MOUSE_Y - Y(id)
var iid = setInterval(DoBWMove, 10)

function DoBWMove()
{
    var x = MOUSE_X - xoffset
    var y = MOUSE_Y - yoffset

    if (bounds)
    {
        var r = browserw - popupw - borderw + SCROLL_X
        var b = browserh - popuph - borderh + SCROLL_Y
        x = Math.max(0, Math.min(x, r))
        y = Math.max(0, Math.min(y, b))
    }

    if (MOUSE_X < 0 || MOUSE_X > (browserw + SCROLL_X) ||
        MOUSE_Y < 0 || MOUSE_Y > (browserh + SCROLL_Y) ||
        !MOUSE_DOWN || !MOUSE_IN)
    {
        clearInterval(iid)
        sHeaderDiv.style.cursor = 'default'
    }

    GoTo(id, x, y)
}
}
```

# 第9章

## 文本效果

本章为您提供一系列提供文本操作功能的插件。例如，您可以启用文本滚动，向左或向右滚动，并可以选择滚动重复的次数和速度。
还有打字机和“矩阵”效果，可使文本出现和消失，以及颜色渐变文本、将文本飞入指定位置，甚至还有花哨的涟漪效果，用于吸引对重要文本的注意。

## TextScroll()

使用此插件，您可以选择速度和次数，将所选文本向左或向右滚动。图9-1显示了两个短语。顶部的短语在三秒内向左滚动，底部的短语在一秒内向右滚动。

### 关于插件

此插件接受一个包含文本的对象，然后对其进行滚动。它需要以下参数：

- id: 对象、对象ID，或对象和/或对象ID的数组
- dir: 滚动方向，'left' 或 'right'
- number: 重复滚动的次数，0表示无限重复
- msecs: 完整滚动所需的毫秒数

| j | 如果id是数组，用于遍历id的局部变量 |
|---|---|
| copy | 如果id存在，HTML内容的本地副本 |
| len | 包含copy长度的局部变量 |
| freq | 包含每次调用DoTextScroll()之间间隔毫秒数的局部变量 |
| ctrl, ctrl2 | 用于计算字符串中的字符数和滚动迭代次数的局部计数器 |
| iid | 从setInterval()调用返回的局部变量，用于调用clearInterval()时使用 |
| innerText | 非Firefox浏览器中id的属性，包含对象的文本 |
| textContent | Firefox浏览器中id的属性，包含对象的文本 |
| TS_Flag | id的属性，当其上正在进行滚动时为true |
| LT | 值为'left'的全局变量 |
| Math.round() | 将浮点数转换为整数的函数 |
| substr() | 返回子字符串的函数 |
| setInterval() | 开始重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| DoTextScroll() | 执行文本滚动的子函数 |
| html() | 返回对象HTML内容的插件 |

![](img/faacab81da20861e0f8059a56e67dfa4_288_0.png)

图9-1 使用此插件，滚动文本非常简单。

### 工作原理

此插件首先在id是数组时遍历它，递归调用自身以单独处理每个元素，如下所示：

```javascript
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        TextScroll(id[j] , dir, number, msecs)
    return
}
```

然后测试id的TS_Flag属性。如果为true，表示对象上已有滚动在运行，因此函数返回。否则，将该属性设置为true，以表示id上正在进行滚动，如下所示：

```javascript
if (o(id).TS_Flag) return
else o(id).TS_Flag = true
```

接下来，设置一些局部变量来保存id的文本内容、文本长度、DoTextScroll()子函数必须被调用的频率（以便滚动耗费msecs毫秒）、几个计数器，最后，通过调用setInterval()设置重复中断，使用以下语句：

```javascript
var copy = html(id)
var len = copy.length
var freq = Math.round(msecs / len)
var ctr1 = 0
var ctr2 = 0
var iid = setInterval(DoTextScroll, freq)
```

### DoTextScroll子函数

此函数以特定频率反复调用，以确保完整的文本滚动耗费msecs毫秒。它首先通过检查dir参数来确定向左还是向右滚动，然后相应地修改字符串copy。如果向左滚动，则从字符串开头移除字符并添加到末尾。如果向右滚动，则从字符串末尾移除字符并添加到开头，如下所示：

```javascript
if (dir == LT) copy = copy.substring(1) + copy[0]
else copy = copy[len - 1] + copy.substr(0, len - 1)
```

然后必须进行另一个测试，因为不同浏览器之间存在差异。如果浏览器支持对象的innerText属性，则将其赋值为copy中的值；否则，将textContent属性赋值为该值，如下所示：

```javascript
if (o(id).innerText) O(id).innerText = copy
else O(id).textContent = copy
```

接下来，一个if()语句递增ctrl。如果递增后的值等于len中的值，则执行语句的内容，因为完整滚动已完成；否则，函数返回，以便在freq毫秒后再次调用。代码如下所示：

```javascript
if (++ctrl == len)
```

在语句内部，ctrl被重置为0，为下一次滚动（如果有）做准备。然后在另一个if()语句中递增ctrl2。如果该值等于参数number中的值，则所有滚动完成，id的TS_Flag属性设置为false，并通过调用clearInterval()停止重复中断，如下所示：

```javascript
ctrl = 0
if (++ctrl2 == number)
{
    O(id).TS_Flag = false
    clearInterval(iid)
}
```

### 如何使用

要使用此插件，您需要传递一个对象，例如包含一些文本的div或span，告诉它向左还是向右滚动，并决定滚动重复的次数和耗时。

下面是一个示例，在HTML部分创建两个包含不同句子的div，然后在<script>部分以不同方向、不同次数和不同速度滚动它们：

```
<font face='Verdana' size='5'>
<div id='t1'>The quick brown fox jumps over the lazy dog.</div><br />
<div id='t2'>My hovercraft is full of eels.</div>
</font>
```

```
<script>
window.onload = function()
```



{
TextScroll('t1', LT, 2, 1000)
TextScroll('t2', RT, 1, 2000)
}
</script>

div 的 ID 分别为 t1 和 t2，LT 和 RT 参数是全局变量，值分别为 'left' 和 'right'。

### 插件

```
function TextScroll(id, dir, number, msecs)
{
 if (id instanceof Array)
 {
 for (var j = 0 ; j < id.length ; ++j)
 TextScroll(id[j], dir, number, msecs)
 }
 return
}

if (O(id).TS_Flag) return
else O(id).TS_Flag = true

var copy = Html(id)
var len = copy.length
var freq = Math.round(msecs / len)
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextScroll, freq)

function DoTextScroll()
{
 if (dir == LT) copy = copy.substr(1) + copy[0]
 else copy = copy[len - 1] + copy.substr(0, len - 1)

 if (O(id).innerText) O(id).innerText = copy
 else O(id).textContent = copy

 if (++ctrl == len)
 {
 ctrl = 0

 if (++ctrl2 == number)
 {
 O(id).TS_Flag = false
 clearInterval(iid)
 }
 }
}
```

## TextType()

该插件模拟老式打字机或电传打字机，按你指定的时间段，一次输出一个字符来显示对象的文本内容。图 9-2 展示了使用该插件显示的短语。

### 关于插件

该插件接受一个包含文本的对象，然后一次显示一个字符。它需要以下参数：

- id 对象、对象 ID，或对象和/或对象 ID 的数组
- number 重复该过程的次数，0 表示无限重复
- msecs 输出文本所需的毫秒数

| Variable/Function | Description |
|---|---|
| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| html | 包含 id HTML 内容的局部变量 |
| len | 包含 html 长度的局部变量 |
| freq | 每次调用 DoTextType() 之间的毫秒周期的局部变量 |
| ctrl, ctrl2 | 用于计算字符串字符数和滚动迭代次数的局部计数器 |
| iid | setInterval() 调用返回的局部变量，用于调用 clearInterval() 时使用 |
| str | html 的子字符串，用于显示迄今已“输入”的字符 |
| innerText | 非 Firefox 浏览器中 id 的属性，包含对象的文本 |
| textContent | Firefox 浏览器中 id 的属性，包含对象的文本 |
| TT_Flag | id 的属性，当对 id 正在进行 TextType() 调用时为 true |
| Math.round() | 将浮点数转换为整数的函数 |
| substr() | 返回子字符串的函数 |
| setInterval() | 启动重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| html() | 返回对象 HTML 内容的插件 |
| DoTextType() | 执行“输入”的子函数 |

![](img/faacab81da20861e0f8059a56e67dfa4_292_0.png)

图 9-2 你可以使用该插件模拟电传打字机或打字机。

### 工作原理

该插件首先在 `id` 是数组时遍历它，递归调用自身来单独处理每个元素，如下所示：

```
if ( id instanceof Array )
{
    for ( var j = 0 ; j < id.length ; ++j )
        TextType( id[j], number, msecs )
    return
}
```

然后测试 `id` 的 `TT_Flag` 属性。如果为 true，表示该插件的调用已在对象上运行，因此返回。否则，将该属性设置为 true，表示对 `id` 的调用正在进行中，如下所示：

```
if ( O(id).TT_Flag ) return
else O(id).TT_Flag = true
```

接下来，设置一些局部变量来保存 `id` 的文本内容、文本长度、为了使输入耗时 `msecs` 毫秒而必须调用 `DoTextType()` 子函数的频率、几个计数器，最后通过调用 `setInterval()` 设置重复中断，语句如下：

```
var html = html(id)
var len = html.length
var freq = Math.round(msecs / len)
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextType, freq)
```

### DoTextType() 子函数

该函数首先将迄今已输入的字符赋给局部变量 `str`。然后，在末尾放置一个下划线字符来模拟光标，如下所示：

```
var str = html.substr(0, ctrl) + '_'
```

之后，将 ctrl 计数器与 len 的值进行比较。如果匹配，表示文本已输入完毕；否则，还有文本需要输入，因此递增 ctrl，如下所示：

```
if (ctrl++ == len)
{
```

在 if() 语句中，ctrl 重置为 0，为下一次重复（如果有的话）做准备，并在另一个 if() 语句中递增 ctrl2，并将其与 number 参数的值进行比较。如果匹配，则所有重复均已完成，将 id 的 TT_Flag 属性设置为 false，通过调用 clearInterval() 取消重复中断，并使用 substr() 调用从 str 中删除最后一个下划线字符（之前已追加到 str），如下所示：

```
ctrl = 0

if (++ctrl2 == number)
{
O(id).TT_Flag = false
clearInterval(iid)
str = str.substr(0, len)
}
```

接下来，由于不同浏览器对值使用不同的属性，如果浏览器支持 innerText 属性，则将其赋值为 str 中的值；否则，将 id 的 textContent 属性赋值为该值，如下所示：

```
if (O(id).innerText) O(id).innerText = str
else O(id).textContent = str
```

然后函数返回，如果重复中断未被清除，它将在再过 freq 毫秒后再次被调用。

### 使用方法

要使用此插件，请将一些文本放入容器（如 div 或 span）中，并将该容器连同所需的重复次数和完成输入所需的时间一起传递给插件。

下面是一个简单示例，在五秒钟内输入一次简单短语：

```
<font face='Courier New' size='6'><br>
<div id='text'>The quick brown fox jumps over the lazy dog.</div>
</font>

<script>
window.onload = function()
{
TextType('text', 1, 5000)
}
</script>
```

### 插件

```
function TextType(id, number, msecs)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
TextType(id[j], number, msecs)
return
}

if (O(id).TT_Flag) return
else O(id).TT_Flag = true

var html = html(id)
var len = html.length
var freq = Math.round(msecs / len)
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextType, freq)

function DoTextType()
{
var str = html.substr(0, ctrl) + '_'
if (ctrl++ == len)
{
ctrl = 0

if (++ctrl2 == number)
{
O(id).TT_Flag = false
clearInterval(iid)
str = str.substr(0, len)
}
}

if (O(id).innerText) O(id).innerText = str
else O(id).textContent = str
}
}
```

## MatrixToText()

该插件提供与 *黑客帝国* 电影中使用的效果类似的效果，使文本从随机字符集合中缓慢显现。图 9-3 展示了使用该插件进行文本揭示的一半过程。

![](img/faacab81da20861e0f8059a56e67dfa4_295_0.png)

图 9-3 该插件创建一个有趣的文本揭示效果。

### 关于插件

该插件接受一个包含一些文本的对象，将其替换为随机字符，然后缓慢将它们更改以揭示原始文本。它需要以下参数：

- id 对象、对象 ID，或对象和/或对象 ID 的数组
- msecs 揭示文本所需的毫秒数

| Variable | Description |
| :--- | :--- |
| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| html | 包含 id HTML 内容的局部变量 |
| len | 包含 html 长度的局部变量 |
| freq | 每次调用 DoMatrixToText() 之间的毫秒周期的局部变量 |
| matrix | 原本包含乱序文本的局部字符串变量 |
| count | 用于计算转换步骤的局部变量 |
| chars | 包含所有大写和小写字母以及 0 到 9 数字的局部字符串变量 |
| iid | setInterval() 调用返回的局部变量，用于调用 clearInterval() 时使用 |
| innerText | 非 Firefox 浏览器中 id 的属性，包含对象的文本 |
| textContent | Firefox 浏览器中 id 的属性，包含对象的文本 |
| innerHTML | 包含其 HTML 的 id 属性 |
| INTERVAL | 值为 30 的全局变量 |
| MT_Flag | id 的属性，当对 id 正在进行 MatrixToText() 调用时为 true |





| substr() | 返回子字符串的函数 |
| Math.round() | 将浮点数转换为整数的函数，向上或向下舍入，取最接近的值 |
| Math.floor() | 将浮点数转换为整数的函数，始终向下舍入 |
| Math.random() | 返回 0 到 1 之间随机数的函数 |
| setInterval() | 启动重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| Html() | 返回对象 HTML 的插件 |
| DoMatrixToText() | 揭示原始文本的函数 |

## 工作原理

这个插件首先检查 id 是否为数组，如果是，则递归调用自身来分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        MatrixToText(id[j], msecs)
    return
}
```

然后测试 id 的 MT_Flag 属性。如果为 true，表示对该对象的插件调用正在进行中，因此直接返回。否则，将该属性设置为 true，表示正在对 id 进行调用，如下所示：

```
if (o(id).MT_Flag) return
else o(id).MT_Flag = true
```

接下来，html 获取 id 的 HTML 内容，len 为其长度，freq 为 DoMatrixToText() 子函数需要被调用的频率，以使过渡耗时 msecs 毫秒。此外，创建字符串变量 matrix，用于保存缓慢揭示过程中的随机文本；count（每个步骤的计数器）初始化为 0；chars（包含用于混淆文本的所有可能字符的字符串）填充了字符 A-Z、a-z 和 0-9，如下所示：

```
var html = Html(id)
var len = html.length
var freq = Math.round(msecs / INTERVAL)
var matrix = ''
var count = 0
var chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ' +
    'abcdefghijklmnopqrstuvwxyz' +
    '0123456789'
```

接下来，一个 for() 循环遍历 html 中的每个字符，将其替换为 chars 中的随机字符（如果它不是换行符或空格），如下所示：

```
for (var j = 0 ; j < len ; j++)
{
   if (html[j] == '\n' || html[j] == ' ') matrix += html[j]
   else matrix += chars[Math.floor(Math.random() * chars.length)]
}
```

然后，根据当前浏览器支持哪一个，将 matrix 的值赋给 id 的 innerText 或 textContent 属性，并设置对将执行揭示操作的子函数的定期中断，如下所示：

```
if (o(id).innerText) o(id).innerText = matrix
else                o(id).textContent = matrix
var iid = setInterval(DoMatrixToText, freq)
```

## DoMatrixToText() 子函数

该函数每次被调用时使用 for() 循环，将字符串 matrix 中最多 len / 20 个字符替换为正确的值。这足以在每个步骤中只改变必要的部分，从而使过渡耗时 msecs 毫秒，如下所示：

```
for (j = 0 ; j < len / 20 ; ++j)
{
   var k = Math.floor(Math.random() * len)
   matrix = matrix.substr(0, k) + html[k] + matrix.substr(k + 1)
}
```

20 的值是通过对不同大小的字符串进行多次测试并计时确定的。它不是精确值，因此你可能需要对其进行微调。然后将 matrix 中的新值赋给 id 的正确属性以显示它：

```
if (o(id).innerText) o(id).innerText = matrix
else                o(id).textContent = matrix
```

最后，在 if() 语句中递增 count 变量。如果新值等于 INTERVAL，则过渡已完成，因此将 id 的 MT_Flag 属性设置为 false 以指示过渡结束。然后将其 innerHTML 属性恢复为原始值，并取消重复中断，如下所示：

```
if (++count == INTERVAL)
{
   o(id).MT_Flag = false
   o(id).innerHTML = html
   clearInterval(iid)
}
```

然后函数返回，如果还有字符需要揭示，则在 freq 毫秒后再次调用它，如此反复，直到过渡完成。

## 如何使用

要使用此插件，请传递一个对象，例如包含一些文本的 div 或 span，并告诉它揭示过渡应该持续多久，如以下示例所示：

```
<font face='Courier New' size='6'><br>
<div id='text'>Welcome to the best science fiction and fantasy fan
website in the world!</div>
</font>
<script>
window.onload = function()
{
    MatrixToText('text', 3000)
}
</script>
```

## 插件

```
function MatrixToText(id, msecs)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
        MatrixToText(id[j], msecs)
        return
    }
    if (o(id).MT_Flag) return
    else o(id).MT_Flag = true
    var html = Html(id)
    var len = html.length
    var freq = Math.round(msecs / INTERVAL)
    var matrix = ''
    var count = 0
    var chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ' +
    'abcdefghijklmnopqrstuvwxyz' +
    '0123456789'
    for (var j = 0 ; j < len ; ++j)
    {
        if (html[j] == '\n' || html[j] == ' ') matrix += html[j]
        else matrix += chars[Math.floor(Math.random() * chars.length)]
    }
    if (o(id).innerText) o(id).innerText = matrix
    else o(id).textContent = matrix
    var iid = setInterval(DoMatrixToText, freq)
    function DoMatrixToText()
{
  for (j = 0; j < len / 20 ; ++j)
  {
    var k = Math.floor(Math.random() * len)
    matrix = matrix.substr(0, k) + html[k] + matrix.substr(k + 1)
  }

  if (o(id).innerText) o(id).innerText = matrix
  else o(id).textContent = matrix

  if (++count == INTERVAL)
  {
    o(id).MT_Flag = false
    o(id).innerHTML = html
    clearInterval(iid)
  }
}
```

## TextToMatrix()

此插件提供与 MatrixToText() 插件相反的功能。它接受一些文本，并在你指定的时间段内缓慢将其混淆。图 9-4 显示了使用此插件完全混淆后的某些文本。

## 关于插件

此插件接受包含一些文本的对象，并在你指定的时间段内将其替换为随机字符。它需要以下参数：

- id 对象、对象 ID 或对象及/或对象 ID 的数组
- msecs 混淆文本所需的毫秒数

![](img/faacab81da20861e0f8059a56e67dfa4_299_0.png)

图 9-4 此插件在指定的时间段内缓慢混淆文本。

## 变量、数组和函数

| 变量/函数 | 说明 |
|---|---|
| j | 如果 id 是数组，则用于遍历 id 的局部变量 |
| text | 包含 id HTML 内容的局部变量 |
| len | 包含 html 长度的局部变量 |
| freq | 包含每次调用 DoMatrixToText() 之间毫秒周期的局部变量 |
| count | 用于计算转换步骤的局部变量 |
| chars | 包含所有大写和小写字母以及 0 到 9 数字的局部字符串变量 |
| iid | 从 setInterval() 调用返回的局部变量，用于调用 clearInterval() 时使用 |
| innerText | 非 Firefox 浏览器中 id 的属性，包含对象的文本 |
| textContent | Firefox 浏览器中 id 的属性，包含对象的文本 |
| INTERVAL | 值为 30 的全局变量 |
| TM_Flag | id 的属性，当对其进行 TextToMatrix() 调用正在进行时为 true |
| substr() | 返回子字符串的函数 |
| Math.floor() | 将浮点数转换为整数的函数，始终向下舍入 |
| Math.random() | 返回 0 到 1 之间随机数的函数 |
| setInterval() | 启动重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| Html() | 返回对象 HTML 的插件 |
| DoTextToMatrix() | 混淆原始文本的函数 |

## 工作原理

此插件的工作方式与 MatrixToText() 插件几乎相同，只是字符串 text 随时间缓慢混淆并分配给 id 对象以显示它——完整说明可在“插件 72：MatrixToText()”部分的注释中找到。

## 如何使用

要使用此插件，请传递一个对象，例如包含一些文本的 div 或 span，并告诉它混淆过渡应该持续多久，如以下示例所示：

```
<font face="Courier New" size="6"><b>
<div id="text">Welcome to the best science fiction and fantasy fan
website in the world!</div>
</b></font>
<script>
window.onload = function()
```



```
{
 TextToMatrix('text', 3000)
 FadeOut('text', 3000)
}
</script>
```

请注意，我在本示例中偷偷加入了对 FadeOut() 插件的调用，因为它能产生一种有趣的组合效果：乱序文本慢慢淡出——这只是你可以组合这些插件以产生更复杂、更有趣效果的一个示例。

你可能还会注意到，我省略了传递给 FadeOut() 的 interruptible 参数。因此，这会为该参数向函数传递一个 'undefined' 值，该值会被视为 false，从而节省了输入。

## 插件

```
function TextToMatrix(id, msecs)
{
 if (id instanceof Array)
 {
 for (var j = 0 ; j < id.length ; ++j)
 TextToMatrix(id[j], msecs)
 return
 }

 if (O(id).TM_Flag) return
 else O(id).TM_Flag = true

 var text = Html(id)
 var len = text.length
 var freq = Math.round(msecs / INTERVAL)
 var count = 0
 var chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ' +
 'abcdefghijklmnopqrstuvwxyz' +
 '0123456789'

 var iid = setInterval(DoTextToMatrix, freq)

 function DoTextToMatrix()
 {
 for (var j = 0 ; j < len / 20 ; ++j)
 {
 var k = Math.floor(Math.random() * len)
 var l = Math.floor(Math.random() * chars.length)

 if (text[k] != '\n' && text[k] != '\r' && text[k] != ' ')
 text = text.substr(0, k) + chars[l] + text.substr(k + 1)
 }

 if (O(id).innerText) O(id).innerText = text
 else O(id).textContent = text

 if (++count == INTERVAL)
 {
 O(id).TM_Flag = false
 clearInterval(iid)
 }
 }
}
```

## 插件 74 ColorFade()

该插件在两种不同颜色之间提供非常平滑的过渡效果，你可以将其应用于对象的文本或背景颜色。图 9-5 显示了两个已设置颜色淡出效果的元素。第一个元素在黄色和蓝色的文本及背景颜色之间持续交替，而第二个元素在鼠标悬停时会从黑色淡出为浅蓝色。

## 关于插件

该插件在指定的时间段内更改对象内容的文本或背景颜色。它需要以下参数：

- id 对象、对象 ID，或对象及/或对象 ID 的数组
- color1 起始颜色，表示为六位十六进制数
- color2 结束颜色，表示为六位十六进制数
- what 要更改的属性，'text' 表示文本颜色，'back'（或除 'text' 以外的任何值）表示背景颜色
- msecs 过渡应花费的毫秒数
- number 过渡应重复的次数，0 表示无限重复

![](img/faacab81da20861e0f8059a56e67dfa4_302_0.png)

图 9-5 该插件非常适合横幅和鼠标悬停高亮。

## 变量、数组和函数

| 变量/函数 | 描述 |
|---|---|
| j | 如果 id 是数组，则用于索引 id 的局部变量，也用于将颜色拆分为三元组 |
| step | 包含每个过渡帧之间变化量的局部变量 |
| index | 用作生成颜色值乘数的局部变量 |
| count | 包含用于计数重复次数的计数器的局部变量 |
| direc | 包含颜色变化方向的局部变量，值为 1 或 -1 |
| cols[] | 包含“源”颜色三元组的局部数组 |
| steps[] | 包含每个颜色三元组之间步长的局部数组 |
| prop | 包含要更改的属性的局部变量，即 color 或 backgroundColor |
| iid | 包含 setInterval() 返回值的局部变量，稍后由 clearInterval() 使用 |
| temp | 用于构建每个过渡颜色的局部变量 |
| CF_FlagText | id 的属性，如果在其上正在进行颜色变化过渡，则为 true |
| CF_FlagBack | id 的属性，如果在其上正在进行背景颜色变化过渡，则为 true |
| INTERVAL | 值为 30 的全局变量 |
| DoColorFade() | 执行颜色变化的子函数 |
| ZeroToFF() | 确保值为 0 到 255 之间的整数（等于 00 到 FF 十六进制）的子子函数 |
| DecHex() | 将十进制值转换为十六进制的插件 |
| setInterval() | 设置重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| Math.round() | 将浮点数转换为整数的函数 |
| Math.max() | 返回两个值中最大值的函数 |
| Math.min() | 返回两个值中最小值的函数 |

## 工作原理

该函数首先检查 id 是否为数组，如果是，则递归调用自身来分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ColorFade(id[j], color1, color2, what, msecs, number)
    return
}
```

接下来，会检查一对标志，以查看 id 上是否已有淡出效果正在进行中。如果参数 what 的值为 'text'，则会测试或设置 id 的 CF_FlagText 属性。否则，如果是 'back'，则会测试或设置其 CF_FlagBack 属性，如下所示：

```
if (O(id)['CF_Flag' + what])
{
    if (!O(id)['CF_Int' + what]) return
    else clearInterval(O(id)['CF_ID' + what])
}
else O(id)['CF_Flag' + what] = true
```

如果淡出正在运行且插件未设置为可中断，则插件返回；否则，会停止当前的任何重复中断，以便设置新的中断。如果标志未设置，则将其赋值为 true 以指示淡出正在进行中。

此后，如果传递的任一颜色缺少前面所需的 # 字符，则会添加它：

```
if (color1[0] == '#') color1 = color1.substr(1)
if (color2[0] == '#') color2 = color2.substr(1)
```

接下来，会为稍后使用的各个局部变量赋值：

```
var step = Math.round(msecs / INTERVAL)
var index = 0
var count = 0
var direc = 1
var cols = []
var steps = []
```

最后五个是简单的初始化，而第一个则为 step 赋予一个值，用于计算过渡帧之间的差异，从而使整个效果持续 msecs 毫秒。

此后，cols[] 数组会填充三元组颜色值，steps[] 数组会填充每个帧之间每个三元组的步长值，如下所示：

```
for (var j = 0 ; j < 3 ; ++j)
{
    var tmp = HexDec(color2.substr(j * 2, 2))
    cols[j] = HexDec(color1.substr(j * 2, 2))
    steps[j] = (tmp - cols[j]) / step
}
```

然后，局部变量 prop 会根据参数 what 的值被赋予属性名 color 或 backgroundColor：

```
if (what == 'text') var prop = 'color'
else var prop = 'backgroundColor'
```

这正是使插件具有双重功能的原因：要么更改前景色，要么更改背景色。

最后，在代码的设置部分，会保存 `interruptible` 的值，并调用 `setInterval()` 函数，每隔 `INTERVAL` 毫秒向 `DoColorFade()` 子函数设置重复中断。然后将函数返回的值存储在 `CF_ID` 中，以便在稍后调用 `clearInterval()` 时使用：

```
O(id)['CF_Int' + what] = interruptible
O(id)['CF_ID' + what] = setInterval(DoColorFade, INTERVAL)
```

## DoColorFade 子函数

该函数首先用初始 # 字符准备变量 `temp` 以开始颜色字符串。然后，一个 `for()` 循环遍历 `cols[]` 数组，计算当前帧的颜色值，将其转换为十六进制，并将其追加到 `temp`。之后，将 `temp` 中的值赋给 `prop` 存储的 `id` 属性：

```
var temp = '#';

for (var j = 0 ; j < 3 ; ++j)
  temp += DecHex(ZeroToFF(cols[j] + index * steps[j]))

O(id)[prop] = temp
```

之后，`index` 变量按 `direc` 的值递增。如果 `direc` 为 1，`index` 增加 1；如果为 -1，则减少 1，如下所示：

```
if ((index += direc) > step || index < 0)
```

如果 `index` 的新值大于 `step` 或小于 0，则过渡完成，因此会执行以下代码通过取反 `direc` 来反转淡出方向。然后，如果所有重复都已完成，它会取消重复中断：

```
direc = -direc

if ((++count == number))
{
  O(id)['CF_Flag' + what] = false
  clearInterval(id)
}
```

## ZeroToFF() 子子函数

该函数接受传递给它的 `num` 值，并使用 `Math.max()` 函数确保其不小于 0，使用 `Math.min()` 函数确保其不大于 255，并使用 `Math.round()` 函数将其转换为整数，如下所示：

```
return Math.round(Math.min(255, Math.max(0, num)))
```

## 使用方法

要使用此插件，请传递一个对象，例如包含一些文本的 div 或 span；以 '#123456' 这样的字符串提供起始值和结束值；决定是更改文本还是



通过为 what 参数设置 'text' 或 'back' 来设置背景颜色；以毫秒为单位选择过渡持续时间；最后，决定希望过渡重复多少次。

下面是一个以两种不同方式使用该插件的示例。一种是不断在两种提供的颜色之间过渡来突出显示某些文本，另一种则响应 onmouseover 和 onmouseout 事件在两种颜色之间淡入淡出：

```
<center>
<b>
<font face='Verdana' size='6'>
<span id='t'>New - See our latest offers!</span><br />
<span id='m'>Mouseover Me!</span>
</font>
</b>
</center>
```

```
<script>
window.onload = function()
{
ColorFade('t', '#ffffffff', '#0000ff', 'text', 2000, 0)
ColorFade('t', '#ffff0000', '#ffff00', 'back', 2000, 0)

O('m').onmouseover = function() { fade('#000000', '#0088ff') }
O('m').onmouseout = function() { fade('#0088ff', '#000000') }

function fade(a, b)
{
ColorFade('m', a, b, 'text', 200, 1)
}
}
</script>
```

文本部分创建了 ID 为 't' 和 'm' 的两个 span。在 <script> 部分，前两条命令将 't' 的背景色和文本色设置为在黄色（'#ffff00'）和蓝色（'#0000ff'）之间过渡。因为传递了数字参数 0，过渡将无限次继续。

在此之后，'m' span 的 onmouseover 和 onmouseout 事件被附加到一个名为 fade() 的小函数上，该函数以数字参数 1 调用 ColorFade()，因此每次过渡只发生一次。这意味着当鼠标移入时，颜色会淡入淡出为浅蓝色（'#0000ff'），当鼠标移开时，它会淡回黑色（'#000000'）。

将鼠标移到第二个 span 上，即可查看可为链接和其他元素实现的平滑淡入淡出鼠标悬停效果。

> 注意 奇数次过渡会将对象颜色从第一种颜色更改为第二种颜色，而偶数次过渡会将其更改回来。这意味着数字参数值为 1、3、5 等等时，会保留第二种颜色显示；而 2、4、6 等等时，所有过渡结束后会恢复第一种颜色。

## 插件

```
function ColorFade(id, color1, color2, what, msecs, number, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            ColorFade(id[j], color1, color2, what, msecs, number)
        return
    }

    if (O(id)['CF_Flag' + what])
    {
        if (O(id)['CF_Int' + what]) return
        else clearInterval(O(id)['CF_ID' + what])
    }
    else O(id)['CF_Flag' + what] = true

    if (color1[0] == '#') color1 = color1.substr(1)
    if (color2[0] == '#') color2 = color2.substr(1)

    var step = Math.round(msecs / INTERVAL)
    var index = 0
    var count = 0
    var direc = 1
    var cols = []
    var steps = []

    for (var j = 0 ; j < 3 ; ++j)
    {
        var tmp = HexDec(color2.substr(j * 2, 2))
        cols[j] = HexDec(color1.substr(j * 2, 2))
        steps[j] = (tmp - cols[j]) / step
    }

    if (what == 'text') var prop = 'color'
    else var prop = 'backgroundColor'

    O(id)['CF_Int' + what] = interruptible
    O(id)['CF_ID' + what] = setInterval(DoColorFade, INTERVAL)
}
function DoColorFade()
{
    var temp = '#'
    for (var j = 0 ; j < 3 ; ++j)
        temp += DecHex(ZeroToFF(cols[j] + index * steps[j]))
    S(id)[prop] = temp
    if ((index += direc) > step || index < 0)
    {
        direc = -direc
if (++count == number)
{
    O(id)['CF_Flag' + what] = false
    clearInterval(O(id)['CF_ID' + what])
}

function ZeroToFF(num)
{
    return Math.round(Math.min(255, Math.max(0, num)))
}

}
```

## FlyIn()

使用此插件，您可以让文本（或任何对象）从您选择的任何位置以所需速度飞入文档中的其位置。图 9-6 显示了一个包含五个项目的列表，它们设置为从浏览器底部飞入，在五秒钟内每秒一个。

### 关于插件

此插件在您指定的时间内将对象飞入其最终位置。它需要以下参数：

- id 一个对象、对象 ID 或对象和/或对象 ID 的数组
- x 如果指定，动画应开始的相对水平偏移量——可以是正值或负值
- y 如果指定，动画应开始的相对垂直偏移量——可以是正值或负值
- msecs 动画应花费的毫秒数

![](img/faacab81da20861e0f8059a56e67dfa4_308_0.png)

图 9-6 与其让对象保持静止，不如在开始时让它们飞入？

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 的局部变量 |
|---|---|
| tox, toy | 包含 id 原始（以及最终）位置的局部变量 |
| fromx, fromy | 包含 id 用于动画的起始位置的局部变量 |
| xstep, ystep | 包含每帧移动 id 的量的局部变量 |
| count | 用于计算动画帧数的局部变量 |
| ABS | 值为 'absolute' 的全局变量 |
| FI_Flag | id 的属性，如果该对象上已有飞入正在进行，则为 true |
| setInterval() | 用于启动重复中断的函数 |
| clearInterval() | 用于结束重复中断的函数 |
| DoFlyIn() | 用于执行动画的子函数 |
| Position() | 用于设置对象样式 position 属性的插件 |
| GoTo | 用于将对象移动到新位置的插件 |

### 工作原理

此插件首先使用 j 遍历 id（如果它是数组），并递归调用自身来单独处理每个元素：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        FlyIn(id[j], x, y, msecs)
    return
}
```

接下来，检查 id 的 FI_Flag 属性。如果为 true，表示对象上已有飞入正在进行，因此返回。否则，将该属性设置为 true 以指示 id 上正在运行飞入，如下所示：

```
if (O(id).FI_Flag) return
else O(id).FI_Flag = true
```

之后，将 DoFlyIn() 子函数将使用的各种局部变量设置如下：

```
var tox = X(id)
var toy = Y(id)
var fromx = tox + x
var fromy = toy + y
var xstep = x / (msecs / INTERVAL)
var ystep = y / (msecs / INTERVAL)
var count = 0
```

变量 tox 和 toy 保存对象的当前位置，作为飞入目标位置的记录。然后将动画的起始位置放入 fromx 和 fromy，每帧每个维度的步长值存储在 xstep 和 ystep 中，并初始化计数器 count。

最后，在设置部分，id 对象从 HTML 中释放，并使用全局变量 ABS 将其样式 position 属性设置为 'absolute'。这使其可以在文档中移动到任何位置。接下来，调用 setInterval() 函数，每隔 INTERVAL 毫秒向 DoFlyIn() 子函数发送重复中断。调用函数的结果保存在 iid 中，以便在稍后调用 clearInterval() 时使用：

```
Position(id, ABS)
var iid = setInterval(DoFlyIn, INTERVAL)
```

### DoFlyIn() 子函数

此函数仅使用 GoTo() 插件将 id 移动到动画中的每个位置，如下所示：

```
GoTo(id, fromx - xstep * count, fromy - ystep * count)
```

然后，一个 if() 语句检查 count 是否大于或等于 msecs / INTERVAL。如果是，飞入已完成并执行以下代码，但无论是否等于该值，在测试后都会递增 count，如下所示：

```
if (count++ >= msecs / INTERVAL)
{
```

如果飞入已完成，则将 id 的 FI_Flag 属性设置为 false 以指示这一点，并调用 GoTo() 以确保 id 放置在完全正确的位置（因为 xstep 和 ystep 通常是浮点值，使用它们计算的最终值可能会相差一两个像素）。然后通过调用 clearInterval() 停止重复中断，如下所示：

```
O(id).FI_Flag = false
GoTo(id, tox, toy)
clearInterval(iid)
```

然后函数返回，如果飞入尚未完成，它将在 INTERVAL 毫秒后再次被调用，以此类推，直到动画完成。

### 如何使用

要使用此插件，请传递一个对象，并在接下来的两个参数中提供相对水平和垂直坐标，以指定希望对象从哪里飞入。您还必须告诉插件动画应花费多少毫秒。





这是一个示例，将一些列表元素从浏览器底部飞入，每个元素在其上方元素之后一秒到达目的地：

```
<b>How to become a millionaire...</b>
<li><span id="a">Win the lottery...</span></li>
<li><span id="b">Inherit the money...</span></li>
<li><span id="c">Marry a millionaire...</span></li>
<li><span id="d">Become a movie or pop star...</span></li>
<li><span id="e">Invest $130/month in stocks for 40 years!</span></li>
</ul>
<script>
window.onload = function()
{
 h = GetWindowHeight()
 FlyIn('a', 0, h, 1000)
 FlyIn('b', 0, h, 2000)
 FlyIn('c', 0, h, 3000)
 FlyIn('d', 0, h, 4000)
 FlyIn('e', 0, h, 5000)
}
</script>
```

如果你在好奇，从统计学上看，过去几十年股市的年平均回报率为11%。并且，根据任何复利计算器，每月投资130美元，持续40年，年平均利率为11%，税前及费用前的总回报额将达到1,007,490.02美元。

当然，通货膨胀会侵蚀该金额，大约每十年使其实际价值减半，因此以当今货币计算的最终金额可能更接近250,000美元（税前及费用前）。尽管如此，总共仅投资了62,400美元，这个结果也不算差。顺便说一句，我不是投资顾问，这也不构成任何投资建议。

但我扯远了，回到示例的HTML部分。这段HTML创建了一个简单列表，并将其元素放置在span中。然后<script>部分将浏览器高度放入变量h中，并使用不同的对象ID、刚低于屏幕底部的起始位置以及1到5秒的动画周期，对FlyIn()进行了五次调用。

你也可以同样轻松地从浏览器顶部飞入元素，只需指定约-20的y值；或者从左侧或右侧边缘飞入，从左侧飞入时x参数使用-W('object') - 50，从右侧飞入时x参数使用GetWindowHeight()。事实上，你可以指定任何喜欢的相对x和y坐标，使对象可以以任何角度飞入。

提示 由于对象必须被赋予'absolute'的style position属性才能移动，如果你没有将对象（或一组对象）封装在带有设定尺寸的合适容器（如div或span）中，HTML的其他元素可能会移动自身来填充对象（或对象）先前占据的空间。表格也是你将要飞入的对象的良好占位符。

## 插件

```
function FlyIn(id, x, y, msecs)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            FlyIn(id[j], x, y, msecs)
        return
    }

    if (O(id).PI_Flag) return
    else O(id).PI_Flag = true

    var tox = X(id)
    var toy = Y(id)
    var fromx = tox + x
    var fromy = toy + y
    var xstep = x / (msecs / INTERVAL)
    var ystep = y / (msecs / INTERVAL)
    var count = 0

    Position(id, ABS)
    var iid = setInterval(DoFlyIn, INTERVAL)

    function DoFlyIn()
    {
        GoTo(id, fromx - xstep * count, fromy - ystep * count)

        if (count++ >= msecs / INTERVAL)
        {
            O(id).PI_Flag = false
            GoTo(id, tox, toy)
            clearInterval(iid)
        }
    }
}
```

## TextRipple()

该插件为文本提供有趣的涟漪效果，通过改变相邻字符的大小来产生从字符串开头到结尾的波浪。图9-7显示了前一个插件FlyIn()的列表元素，但这里它们的onmouseover事件附加到了此插件上。

### 关于插件

该插件对对象中包含的文本从开头到结尾执行波浪或涟漪效果。它需要以下参数：

- **id** 一个对象、对象ID，或对象和/或对象ID的数组
- **number** 重复涟漪的次数——如果number为0，则为无限次
- **msecs** 涟漪应耗费的毫秒数

![](img/faacab81da20861e0f8059a56e67dfa4_313_0.png)

### 变量、数组和函数

| 变量/属性 | 描述 |
|---|---|
| j | 如果id是数组，用于遍历id的局部变量 |
| html | 包含id的HTML内容的局部变量 |
| len | 包含html长度的局部变量 |
| freq | 包含每次调用DoTextRipple()之间时间的局部变量（以毫秒为单位，使得涟漪完成需要msecs毫秒） |
| ctrl1, ctrl2 | 分别用于计算涟漪中每个字符和每次动画重复的局部变量 |
| iid | 包含调用setInterval()结果的局部变量，以便在以后调用clearInterval()时使用 |
| temp | 保存动画每个步骤HTML的局部变量 |
| innerHTML | 包含id的HTML的属性 |
| innerText | 非Firefox浏览器中id包含其文本内容的属性 |
| textContent | Firefox浏览器中id包含其文本内容的属性 |
| TR_Flag | id的属性，当对象上正在进行涟漪时为true |

| 函数 | 描述 |
|---|---|
| Html() | 返回对象HTML内容的插件 |
| InsVars() | 将值插入字符串的插件 |
| DoTextRipple() | 执行动画的子函数 |
| setInterval() | 设置重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| substr() | 返回子字符串的函数 |

### 工作原理

该插件首先使用`j`遍历`id`（如果它是数组），并递归调用自身来单独处理每个元素：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        TextRipple(id[j], number, msecs)
    return
}
```

接下来，检查`id`的`TR_Flag`属性。如果为true，表示对象上已有涟漪正在进行，则直接返回。否则，将该属性设置为`true`，以指示`id`上正在运行涟漪，如下所示：

```
if (O(id).TR_Flag) return
else O(id).TR_Flag = true
```

之后，局部变量`html`被赋予`id`的HTML内容副本；`len`被设置为其长度；`freq`被赋予每次调用`DoTextRipple()`之间的毫秒数，使得涟漪耗时`msecs`毫秒；初始化两个计数器`ctrl1`和`ctrl2`；并调用`setInterval()`来每隔`freq`毫秒向`DoTextRipple()`子函数设置重复中断，如下所示：

```
var html = Html(id)
var len = html.length
var freq = msecs / len
var ctrl1 = 0
var ctrl2 = 0
var iid = setInterval(DoTextRipple, freq)
```

变量`iid`被赋予`setInterval()`返回的值，这将在以后调用`clearInterval()`时使用。

### DoTextRipple()子函数

该函数首先将`temp`赋予`html`的左侧部分（在任何字体大小更改之前），`ctrl1`索引将要操作字体的位置：

```
var temp = html.substr(0, ctrl1)
```

接下来，在for()循环中处理html中将要更改字体大小的每个字符，使得组中外侧字符最小，紧邻其内侧的字符较大，而最大的字符位于中心，如下所示：

```
for (var j = 0 ; j < 7 ; ++j)
    temp += InsVars("%font size='#1'>#2</font>",
        4 - Math.abs(j - 3), html.substr(ctrl1 + j, 1))
```

决定这一点的是4 - Math.abs(j - 3)，对于j的0到6值，它给出以下字体大小值（因为Math.abs()函数将所有负数变为正数）：1, 2, 3, 4, 3, 2, 1。

一旦所有字体大小都已计算并使用InsVars()插件将值插入包含<font size= ... >语句的字符串中并存储在temp中，则将id的innerHTML属性赋为此字符串，以显示它，以及html剩余未更改的部分：

```
Html(id, temp + html.substr(ctrl1 + j))
```

然后一个if()语句递增ctrl1并检查它是否等于len的值。如果是，动画已完成，并执行以下代码：

```
if (++ctrl1 == len)
{
```

如果涟漪已完成，则重置ctrl1，并用另一个if()语句检查是否还有剩余的中断重复，如下所示：

```
ctrl1 = 0
```

```
if (++ctrl2 == number)
{
    if (O[id].innerText)
        O[id].innerText = html
    else
        O[id].textContent = html

    O[id].TR_Flag = false
    clearInterval(iid)
}
```

如果重复已完成，则将html中的值作为文本（而非HTML）保存回id（否则，浏览器会添加不需要的额外HTML标签——仅在更改字体大小时才将HTML保存到属性中）。

接下来，将id的TR_Flag属性设置为false，以指示所有涟漪均已完成，并调用clearInterval()函数以停止对子函数的任何未来调用，传递先前存储在iid中的值。

然后函数返回，但如果还有待显示的动画帧，将在freq毫秒后再次调用。

### 如何使用

要使用此动画，传递一个对象，例如仅包含文本且没有HTML标记或其他标签的div或span；告诉它重复涟漪的次数；并给出动画应耗费的毫秒数。





这是一个示例，它从 FlyIn() 插件获取列表，并将每个条目附加到 onmouseover 事件以触发涟漪：

```
<b>How to become a millionaire:</b>
<li><font size='+4'><b>bob</b></font>
<span id='a'>Win the lottery!</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='b'>Inherit millions</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='c'>Marry a millionaire</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='d'>Become a movie or pop star</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='e'>Invest $130/month in stocks for 40 years!</span></li>
</ul>
</b>
<script>
window.onload = function()
{
O(Array('a', 'b', 'c', 'd', 'e'), 'onmouseover', ripple)
function ripple()
{
TextRipple(this, 1, 500)
}
}
</script>
```

为防止页面文本因涟漪中较大字符高度增加而向下移动，每个可触发涟漪的行前面都紧跟着 html <font size='+4'>&nbsp;</font>。这确保了行的高度始终设置为插件使用的最大 ++4 字体大小。你也可以使用 CSS 样式、表格或其他方法来包裹将要产生涟漪的行，防止它们移动自身或其他元素。

<script> 部分将对象数组连同事件名称 'onmouseover'（作为字符串）以及下面的 ripple 函数名称传递给 O() 插件。ripple 函数随后使用 this 关键字，它充当代表触发事件的对象的伪对象。这样可以避免向函数传递参数，使代码保持简短和简单。

### 插件

```
function TextRipple(id, number, msecs)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
TextRipple(id[j], number, msecs)
}
return
}

if (O(id).TR_Flag) return
else O(id).TR_Flag = true

var html = html(id)
var len = html.length
var freq = msecs / len
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextRipple, freq)

function DoTextRipple()
{
    var temp = html.substr(0, ctrl)
    for (var j = 0 ; j < 7 ; j++)
        temp += InsVars("<font size='+1#+2</font>",
        4 - Math.abs(j - 3), html.substr(ctrl + j, 1))
    O(id).innerHTML = temp + html.substr(ctrl + j)

    if (++ctrl == len)
    {
        ctrl = 0

        if (++ctrl2 == number)
        {
            if (O(id).innerText) O(id).innerText = html
            else O(id).textContent = html
            O(id).TR_Flag = false
            clearInterval(iid)
        }
    }
}
```

# 第 10 章

## 音频和视觉效果

在本章中，有许多实用的插件可用于创建灯箱和幻灯片放映（或两者结合），制作用于放置广告或新闻更新的旋转广告牌，或在鼠标悬停时使对象脉动。还有插件可帮助你借助 Google Charts 创建专业外观的图表，通过单个函数调用以多种方式展示 YouTube 视频，以及响应事件或出于任何其他原因播放声音。

## Lightbox()

使用此插件，你可以在浏览器中央显示图像或任何对象，外部区域会变暗并按你指定的程度变为透明。用户随后可以以最小干扰查看这些对象，并只需单击即可关闭灯箱。图 10-1 展示了使用此插件显示的照片。

### 关于插件

此插件在浏览器中居中显示照片（或其他对象），并在其后的网页上覆盖一个变暗的边框。它需要以下参数：

- id 一个对象或对象 ID——这不能是数组
- col1 边框的起始颜色
- col2 边框的结束颜色
- opacity 边框的最终不透明度
- msecs 过渡所需的时间（以毫秒为单位）

图 10-1 使用此灯箱插件展示你喜爱的照片。

![](img/faacab81da20861e0f8059a56e67dfa4_319_0.png)

## 变量、数组和函数

| Variable/Function | Description |
|---|---|
| newdiv | 用于边框的新 div 对象 |
| LB_DIV | 新 div 的对象 ID |
| cursor | id 的样式属性，当鼠标悬停在 id 上时将鼠标光标设置为指针，表明它可点击 |
| overflow | document.body 的样式属性，在显示 id 期间设置为 'hidden' 以防止滚动 |
| zIndex | 边框和 id 的样式属性，设置为将它们置于浏览器最前端 |
| onclick | id 的事件，设置为在点击时关闭灯箱 |
| HID | 值为 'hidden' 的全局变量 |
| ABS | 值为 'absolute' 的全局变量 |
| ZINDEX | 包含迄今使用的最高 zIndex 属性的全局变量 |
| DismissLB() | 用于关闭灯箱的子函数 |
| Hide() | 用于隐藏对象的插件 |
| Show() | 用于显示先前隐藏对象的插件 |
| Position() | 用于设置对象样式 position 属性的插件 |
| Locate() | 用于设置对象样式 position 属性并将其移动到新位置的插件 |
| Resize() | 用于调整对象大小的插件 |
| Opacity() | 用于设置对象不透明度的插件 |
| Center() | 用于在浏览器中居中对象的插件 |
| GetWindowWidth() | 用于返回浏览器宽度的插件 |
| GetWindowHeight() | 用于返回浏览器高度的插件 |
| Fade() | 用于将对象不透明度渐变到新级别的插件 |
| FadeIn() | 用于将对象不透明度渐变到 100 的插件 |
| FadeOut() | 用于将对象不透明度渐变到 0 的插件 |
| ColorFade() | 用于在两种颜色之间渐变对象颜色的插件 |
| Chain | 用于按顺序链接两个或多个插件的插件 |
| InsVars() | 用于将值插入字符串的插件 |
| createElement() | 用于创建新 HTML 元素的函数 |
| setAttribute() | 用于设置 HTML 元素属性的函数 |
| appendChild() | 用于追加子 HTML 元素的函数 |

### 工作原理

此插件首先将鼠标悬停在 id 上时的光标设置为指针，以表明它可点击（这样做会关闭灯箱），如下所示：

```
S(id).cursor = 'pointer'
```

然后，如果这是插件第一次被调用，将创建一个 ID 为 'LB_DIV' 的新 div 对象并将其追加到 HTML 中，用作 id 周围的变暗边框——否则，该 div 之前已创建，因此跳过此代码：

```
if (!$('LB_DIV'))
{
    var newdiv = document.createElement('div')
    newdiv.setAttribute('id', 'LB_DIV')
    document.body.appendChild(newdiv)
}
```

接下来，将 document.body 的 overflow 属性设置为 'hidden' 以禁用网页滚动，然后通过调用 Hide() 隐藏边框和 id。这样可以在用户看不到这些操作的情况下移动和修改它们。

之后，将边框移动到浏览器左上角并调整大小以填充整个窗口，并将其 zIndex 属性设置为迄今使用的最高值（存储在 ZINDEX 中），如下所示：

```
$(document.body).overflow = HID
Hide(Array(id, 'LB_DIV'))
Locate('LB_DIV', ABS, 0, 0)
Resize('LB_DIV', GetWindowWidth(), GetWindowHeight())
$('LB_DIV').zIndex = ZINDEX
```

设置好边框后，接下来处理 id，将其不透明度设置为 0，通过调用 Position() 将其样式 position 属性设置为 'absolute'，从而将其从 HTML 中释放。接下来，将其 zIndex 设置为比边框高 1 的值，并且 ZINDEX 全局变量也会递增以包含这个更高的值：

```
Opacity(id, 0)
Position(id, ABS)
$(id).zIndex = ++ZINDEX
```

两个对象现已准备就绪，调用 Show() 插件以在浏览器中重新启用对象，并将 id 居中。接下来，新 div（ID 为 'LB_DIV'）在 msecs 毫秒内渐变到 opacity 指定的值，id 渐变到 100 的不透明度，边框的背景色在同一时间段内在 col1 和 col2 之间渐变，如下所示（请记住，FadeIn() 将对象从 0% 的不透明度渐变到 100%）：

```
Show(Array(id, 'LB_DIV'))
Center(id)
Fade('LB_DIV', 0, opacity, msecs)
FadeIn(id, msecs, 0)
FadeFade('LB_DIV', col1, col2, 'back', msecs, 1)
```

最后，在显示部分的代码中，将 id 的 onclick 事件设置为在点击时调用 DismissLB() 子函数，如下所示：

```
$(id).onclick = DismissLB
```





## The DismissLB() 子函数

当 id 被点击时，就会调用此函数。它首先要做的是将框的不透明度淡回 0，背景色从 col2 淡回 col1，如下所示：

```
Fade('LB_DIV', opacity, 0, msecs)
ColorFade('LB_DIV', col2, col1, 'back', msecs, 1)
```

同时，会创建一个链来依次执行三个操作：首先，淡出 id；其次，隐藏 id；最后，恢复 document.body 的任何滚动条，如下所示：

```
Chain(Array(
InsVars("FadeOut(Array('#1', 'LB_DIV'), #2, 0)", id, msecs),
InsVars("Hide(Array('#1', 'LB_DIV'))", id),
"S(document.body, 'overflow', 'auto')"
)
```

## 如何使用

要使用此插件，您需要先准备好一张图片（或任何其他对象）。很可能您还会将其 style.display 属性设置为 'none'，以便它在网页上不可见，如下所示：

```
<img id='photo' src='photo6.jpg' border='1' style='display:none'>
```

接下来，您可以将插件附加到 onclick 或 onmouseover 等事件上，以便在灯箱中弹出对象。下面是一个使用 onclick 事件的示例：

```
<button id='link' type='button'>Click Me</button>
<img id='photo' src='photo6.jpg' border='1' style='display:none'>
```

```
<script>
window.onload = function()
{
$('link').onclick = function()
{
Lightbox('photo', '#888888', '000000', 80, 500, 1)
}
}
</script>
```

此示例的 HTML 部分创建了一个带有指向匿名内联函数的链接的按钮，以及一个 ID 为 'photo' 的图片对象。<script> 部分仅包含调用 Lightbox() 插件的函数。

当灯箱正在使用时，其下方通常可点击（或附加了 onmouseover 事件）的任何元素都将无法工作，直到灯箱被移除。这是因为它创建的 div 对象覆盖了整个浏览器窗口，并且其 zIndex 值高于除灯箱内容以外的所有内容，这使得它在您希望强制用户只专注于一件事时特别有用，例如输入登录详细信息或接受错误通知等等。

提示 要求 col1 和 col2 两个颜色参数的原因是允许任何背景颜色的网页，然后可以将其淡入淡出为您选择的任何其他颜色用于灯箱淡入淡出。如果您的网站在白色背景上有标准黑色文本，我建议您尝试在颜色值 #888888（中灰）和 #000000（黑色）之间淡入淡出灯箱。或者，您可以发挥创意，在对比色之间淡入淡出，以产生更引人注目的效果。您为 opacity 参数选择的值也将极大地改变过渡效果。

## 插件

```
function Lightbox(id, col1, col2, opacity, msecs)
{
	S(id).cursor = 'pointer'

	if (!O('LB_DIV'))
	{
		var newdiv = document.createElement('div')
		newdiv.setAttribute('id', 'LB_DIV')
		document.body.appendChild(newdiv)
	}

	S(document.body).overflow = 'HID'
	Hide(Array(id, 'LB_DIV'))
	Locate('LB_DIV', ABS, 0, 0)
	Resize('LB_DIV', GetWindowWidth(), GetWindowHeight())
	S('LB_DIV').zIndex = ZINDEX

	opacity(id, 0)
	Position(id, ABS)
	S(id).zIndex = ++ZINDEX

	Show(Array(id, 'LB_DIV'))
	Center(id)
	Fade('LB_DIV', 0, opacity, msecs)
	FadeIn(id, msecs, 0)
	ColorFade('LB_DIV', col1, col2, 'back', msecs, 1)

	O(id).onclick = DismissLB
}

function DismissLB()
{
	Fade('LB_DIV', opacity, 0, msecs)
	ColorFade('LB_DIV', col2, col1, 'back', msecs, 1)
	Chain(Array(
		InsVars("FadeOut(Array('#1', 'LB_DIV'), #2, 0)", id, msecs),
		InsVars("Hide(Array('#1', 'LB_DIV'))", id),
		"S(document.body, 'overflow', 'auto')"
	))
}
```

图 10-2
使用此插件，
一张图片淡入
另一张图片

![](img/faacab81da20861e0f8059a56e67dfa4_324_0.png)

## Slideshow()

使用此插件，您可以在幻灯片放映中显示一系列图片。图 10-2 展示了此插件与之前的插件 Lightbox() 配合使用，在变暗的背景上创建幻灯片放映。

### 关于插件

此插件接受一个空容器（例如 div 或 span），并显示一系列相互淡入淡出的连续旋转图片。它需要以下参数：

- id 一个对象或对象 ID——这不能是数组
- images 一个图片数组（最好尺寸相同）
- msecs 每次淡入淡出过渡应花费的毫秒数
- wait 每次过渡之间等待的毫秒数——如果此值设置为字符串 'stop'，则告诉插件停止任何当前的幻灯片放映并退出

| 索引 | 用于为图片数组编制索引的局部变量 |
| --- | --- |
| newImg | 包含新图片对象的局部变量 |
| SS_Stop | id 的属性，如果为 true，则停止幻灯片放映 |
| SS_IMG1, SS_IMG2 | 两个新图片对象的对象 ID |
| src | 每个图片对象中包含其源文件的属性 |
| ABS | 值为 'absolute' 的全局变量 |
| setTimeout() | 在指定时间后向函数设置中断的函数 |
| DoSlideshow() | 执行淡入淡出过渡的子函数 |
| Locate() | 设置对象的 style position 属性并将其移动到新位置的插件 |
| Opacity() | 设置对象不透明度的插件 |
| FadeIn() | 在浏览器中将对象居中的插件 |
| FadeBetween() | 在两个对象之间淡入淡出的插件 |
| createElement() | 创建新 HTML 元素的函数 |
| setAttribute() | 设置 HTML 元素属性的函数 |
| appendChild() | 将子 HTML 元素追加的函数 |

## 工作原理

此插件首先将 len 设置为 images 中的项目数，并根据 wait 参数是否包含字符串 'stop' 将 id 的 SS_Stop 属性设置为 true 或 false。如果包含，则赋值为 true，以便子函数知道要停止淡入淡出过渡。代码行如下所示：

```
var len = images.length
O(id).SS_Stop = (wait == 'stop') ? true : false
```

除了检查 wait 参数是否具有值 'stop' 之外，还会测试 id 的 SS_Flag 属性；如果为 true，则表示此 id 上已经有一个幻灯片放映在运行，因此不会执行以下代码：

```
if (O(id).SS_Stop && O(id).SS_Flag)
```

否则，只要 wait 参数包含一个数字，就会进入上述代码。

这里，如果没有 ID 为 'SS_IMG1' 的对象，则这是插件第一次被调用，因此它用两个 ID 为 'SS_IMG1' 和 'SS_IMG2' 的新图片对象填充 id 容器对象。然后，它通过将第二个对象定位在与第一个对象相同的位置来将这些对象相互覆盖，如下所示：

```
var newimg = document.createElement('img')
newimg.setAttribute('id', 'SS_IMG1')
O(id).appendChild(newimg)

newimg = document.createElement('img')
newimg.setAttribute('id', 'SS_IMG2')
O(id).appendChild(newimg)
```

```
Locate('SS_IMG2', ABS, 0, 0)
```

这些行说明了如何在任何时间点向 DOM 树添加新元素。首先，使用 document.createElement() 创建一个新元素对象，然后使用 setAttribute() 设置任何属性，最后，使用 appendChild() 将新元素追加到 DOM。

接下来，将变量 index 初始化为 0；这将稍后用于为幻灯片放映中的下一张图片编制索引。然后，将第一个图片对象分配给 images 数组中第一个元素的内容，这将是照片或其他图片的位置：

```
var index = 0
O('SS_IMG1').src = images[0]
O(id).SS_Flag = true
```

SS_Flag 属性也设置为 true 以指示幻灯片放映正在进行。之后，将第二个图片的不透明度设置为 0 使其不可见，并在 msecs 毫秒的时间内淡入第一个图片：

```
Opacity('SS_IMG2', 0)
FadeIn('SS_IMG1', msecs, 0)
```

最后，在代码的设置部分，调用 setTimeout() 函数以在 msecs + wait 毫秒后设置一个中断来调用 DoSlideshow() 子函数。这考虑了第一张图片淡入所需的时间，加上等待所需的时间：

```
setTimeout(DoSlideshow, msecs + wait)
```

## DoSlideshow() 子函数

此函数的工作是在两个图片之间过渡淡入淡出，然后在下一次过渡到来时启动一个中断来再次调用自身（除非被取消）。

此函数首先要做的是使用 index 索引的 images 数组中的当前值加载第一个图片。第一次调用此函数时，什么都不会发生，因为相同的图片已经加载。但是，在所有未来的过渡中，它的效果是将第二个图片中正在显示的图片复制到第一个图片中，因此两者都显示相同的图片：

```
O('SS_IMG1').src = images[index]
```

由于两个图片都显示相同的图片，因此可以安全地将第一个图片设置为完全可见，第二个图片设置为不可见，如下所示：

```
Opacity('SS_IMG1', 100)
Opacity('SS_IMG2', 0)
```

进行此交换后，index 变量递增以指向幻灯片放映中的下一张图片，如果它大于 images 数组中的图片数量，则将其重置为 0（使用 % 运算符）以从头开始，如下所示：

```
index = ++index % len
```

接下来，是时候将 images 数组中列出的下一张图片加载到第二个图片中了，因为第一个图片是当前正在显示的图片，而第二个图片已被设置为不可见，准备执行此操作：

```
O('SS_IMG2').src = images[index]
```





我将稍后解释以下语句，但这里先作为参考：

```
var next = InVars("SS_IMG1").src = '#1", images[(index + 1) % len]
```

既然每张图片都持有不同的图像，调用 FadeBetween() 插件在两者之间淡入淡出就很简单，如下所示：

```
FadeBetween('SS_IMG1', 'SS_IMG2', msecs, next)
```

这使得第二张图片变为可见，第一张图片变为不可见。此时，图片状态与子函数开始时相同。

FadeBetween() 调用中 next 参数的值是一个包含回调函数的字符串，主要用于链条将它们连接在一起。不过，在这里它只是传递一条语句，以便在插件完成工作后执行。

我之前略过的 next 的内容，会创建一条语句，在两张图片之间的淡入淡出完成且第一张图片现在不可见（并可以这种方式使用）后，将幻灯片中的下一张图片加载到第一张图片中。

这样做是为了预加载图片，使其在浏览器中缓存，下次循环时，当图片加载到图片 2 中时，将从缓存中获取，而不会在从服务器下载时出现任何延迟。

这意味着程序执行已准备好再次进入循环。然而，只有当 id 的 SS_Stop 属性为 false 时，才会设置对子函数的下一次中断调用，因为如果为 true，则表示已发出请求要求停止幻灯片：

```
if (O(id).SS_Stop) setTimeout(DoSlideshow, msecs + wait)
```

否则，如果幻灯片已停止，则将 id 的 SS_Flag 属性设置为 false 以指示这一点：

```
else O(id).SS_Flag = false
```

## 如何使用

要使用此插件，请准备一个空的 div 或 span，并将其连同一个包含幻灯片图片 URL 的数组以及两个计时器传递给插件：第一个计时器用于每次淡入淡出过渡所需的时间，第二个计时器用于更换图片之间的暂停时长，两者均以毫秒为单位。

下面是一个示例，将此插件与之前的 Lightbox() 插件结合，在灯箱中创建幻灯片：

```
<button id='link' type='button'>Click Me</button>
<div id='show'></div>
<script>
window.onload = function() {
    Resize('show', 320, 240)
    Hide('show')
    photos = Array('photo1.jpg', 'photo2.jpg',
    'photo3.jpg', 'photo4.jpg', 'photo5.jpg')
    O('link').onclick = function()
    {
        Slideshow('show', photos, 500, 2000)
        Lightbox('show', '#888888', '000000', 80, 500, 1)
    }
</script>
```

在 HTML 部分，创建了一个按钮，单击时会调用匿名内联函数，其下方是一个空的 div。在 <script> 部分，通过调用 Resize() 将 div 调整为所需尺寸，以便 Slideshow() 函数能正确地将其居中——如果没有这些尺寸，当 Center() 调用时 div 的内容尚未就绪，对象可能会显示不居中。

该 div 还通过调用 Hide() 隐藏，因为现在它有了尺寸，会将其下方的任何内容推开。然后，photos 数组被填入五张照片的 URL，函数同时调用 Slideshow() 和 Lightbox() 将两个插件合并在一起。

因为 Lightbox() 插件在单击时会关闭其内容，所以即使不可见，幻灯片也不会停止。如果您再次单击按钮，Slideshow() 插件会意识到它仍在运行，并简单地继续幻灯片。

如果要关闭幻灯片，需要将 'show' 的 SS_Stop 属性设置为 1 或 true，下次应更换幻灯片时它将停止：

```
O('show').SS_Stop = true
```

> 提示 此插件的设计允许您将包含对象放置在任何位置，幻灯片将在该位置发生；如果您不希望，无需在灯箱中使用它。

## 插件

```
function Slideshow(id, images, msecs, wait)
{
    var len = images.length
    O(id).SS_Stop = (wait == 'stop') ? true : false

    if (O(id).SS_Stop && O(id).SS_Flag)
    {
        if (O('SS_IMG1'))
        {
            var newimg = document.createElement('img')
            newimg.setAttribute('id', 'SS_IMG1')
            O(id).appendChild(newimg)

            newimg = document.createElement('img')
            newimg.setAttribute('id', 'SS_IMG2')
            O(id).appendChild(newimg)

            Locate('SS_IMG2', ABS, 0, 0)
        }
    }
```

```
var index = 0
O('SS_IMG1').src = images[0]
Opacity('SS_IMG2', 0)
FadeIn('SS_IMG1', msecs, 0)
setTimeout(DoSlideshow, msecs + wait)
}

function DoSlideshow()
{
O('SS_IMG1').src = images[index]
Opacity('SS_IMG1', 100)
Opacity('SS_IMG2', 0)

index = ++index % images.length
O('SS_IMG2').src = images[index]
var next = InVars('SS_IMG1').src = '#1"', images[(index + 1) % len]
FadeBetween('SS_IMG1', 'SS_IMG2', msecs, 0, next)
if (!O(id).SS_Stop) setTimeout(DoSlideshow, msecs + wait)
else O(id).SS_Flag = false
}
```

## 插件 79

Billboard()

此插件与 Slideshow() 插件类似，都是按顺序在对象之间淡入淡出。区别在于 Billboard() 插件允许您将任何对象放入展示中，并且这些对象必须已存在于文档中（而 Slideshow() 插件仅在需要时才通过 URL 加载图片）。

此插件的一个绝佳用途是轮播横幅或其他广告，这些可以是图片、div、span 或其他对象。图 10-3 显示了使用此插件展示序列中一张图片的情况。

图 10-3 此插件创建一个旋转对象和/或图片的广告牌。

![](img/faacab81da20861e0f8059a56e67dfa4_329_0.png)

## 关于插件

此插件接受一个包含对象（如 div 或 span）以及其中保存的对象数组，然后像自动广告牌一样轮换它们。它需要以下参数：

- **id** 一个对象或对象 ID——这不能是数组
- **objects** 对象或对象 ID 的数组
- **random** 如果为 true，对象将以随机顺序显示
- **msecs** 每次对象之间淡入淡出所需的时间（毫秒）
- **wait** 在淡入淡出到下一个对象之前等待的时间（毫秒）

## 变量、数组和函数

| 变量 | 描述 |
|---|---|
| j | 用作遍历对象数组索引的局部变量 |
| len | 包含对象数组中项目数量的局部变量 |
| index | 用于引用每个要显示对象的局部变量 |
| h | 包含每个对象累积高度的局部变量，用于将其定位到所需位置 |
| rand | 包含 0 到 len - 1 之间随机数的局部变量 |
| BB_Ready | id 的属性，如果对象已就位则为 true |
| BB_Stop | id 的属性，如果广告牌旋转被禁用则为 true |
| REL | 值为 'relative' 的全局变量 |
| FadeOut() | 用于淡出对象的插件 |
| FadeIn() | 用于淡入对象的插件 |
| Locate() | 用于向对象应用样式位置和位置的插件 |
| H() | 用于返回对象高度的插件 |
| DoBillboard() | 用于旋转广告牌内容的子函数 |
| setTimeout() | 用于设置未来对函数中断的函数 |
| clearTimeout() | 用于停止任何已设置超时的函数 |
| slice() | 用于返回数组一部分的函数 |
| Math.floor() | 用于将浮点数转换为向下取整的整数的函数 |
| Math.random() | 用于返回随机数的函数 |

## 工作原理

此插件首先将局部变量 len 设置为对象数组中的项目数：

```
var len = objects.length
```

接下来，它通过检查 id 的 BB_Ready 属性来确定是否已被调用。如果不是 true，则对象尚未移动到所需位置，因此会执行以下代码，首先设置一些变量。

首先将 len 赋值为 objects 中的项目数，然后将 id 的 O(id).BB_Index 属性和局部变量 h 初始化为 0，如下所示：

```
var h = 0
O(id).BB_Index = 0
```

设置局部变量后，将 id 的 BB_Ready 属性设置为 true，以便未来对插件的调用知道对象已正确定位。然后，通过将 objects 中除第一项外的所有项传递给 slice() 函数来拆分它们，并使用 1 毫秒的过渡值使其几乎瞬间完成。这样做的效果是只保留第一项可见：

```
O(id).BB_Ready = true
FadeOut(objects.slice(1), 1, 0)
```

之后，一个 for() 循环遍历 objects 中除第一项外的所有项，从局部变量 h 中减去每个前一项的高度。然后，每个对象从网页中的位置释放，并赋予样式位置属性 'relative'（使用全局变量 REL）。

每个对象的 x 坐标设置为 0，以便与第一个对象的左侧对齐，其 y 坐标设置为 h，h 是一个负数，包含当前对象上方所有对象高度之和，从而将对象向上移动并直接放置在第一个对象之上：

```
for (j = 1 ; j < len ; ++j)
{
 h -= H(O(objects[j-1]))
 Locate(O(objects[j]), REL, 0, h)
}
```

接下来，如果 wait 参数的值为 'stop'，则将 id 的 BB_Stop 属性设置为 true，表示广告牌过渡应停止；否则，将其赋值为 false：

```
O(id).BB_Stop = (wait == 'stop') ? true : false
```

之后，只要 BB_Stop 不是 true 且广告牌未在运行（如果正在运行，id 的 BB_Flag 属性将为 true），就会设置一个中断，在 msecs + wait 毫秒后调用 DoBillboard() 子函数：

```
if (!O(id).BB_Stop && !O(id).BB_Flag)
 O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)
```

调用返回的结果存储在 id 的 BB_ID 属性中，以便在调用 clearTimeout() 时使用。





## DoBillboard() 子函数

该函数首先将 id 的 BB_Flag 属性设置为 true，以指示广告牌正在运行：

```
O(id).BB_Flag = true
```

然后它检查 id 的 BB_Stop 属性，以查看是否可以继续或应该停止：

```
if ( O(id).BB_Stop )
{
    O(id).BB_Flag = false
    clearTimeout( O(id).BB_ID )
    return
}
```

如果 BB_Stop 为 true，则表示已请求停止过渡，因此函数将把 BB_Flag 重置为 false，停止任何待处理的超时，然后返回。除非再次调用插件，否则不会再对其发生中断——此时过渡将从中断处继续。这允许你，例如，在鼠标经过对象时暂停过渡，并在鼠标离开时恢复。

否则，函数继续运行，接下来发生的事情是当前显示的对象将淡出：

```
else FadeOut( objects[ O(id).BB_Index ], msecs, 0 )
```

然后，如果参数 random 为 true（或 1），则应随机选择要显示的后续对象，这是通过以下代码完成的：

```
var rand = O(id).BB_Index
while ( rand == O(id).BB_Index )
    rand = Math.floor( Math.random() * len )
O(id).BB_Index = rand
```

这里 rand 被赋予 O( id ).BB_Index 属性的值，该属性指向当前显示的对象。然后 while() 语句反复选择随机数，将它们放在变量 rand 中，直到它与 O( id ).BB_Index 不同。这确保了广告牌中显示的下一个对象不会与当前对象相同。

一旦找到一个值，它就被放入 O( id ).BB_Index。否则，如果 random 不是 true，则对象按顺序显示，并且 O( id ).BB_Index 递增。如果它大于 objects 数组中的项目数，则将其重置为 0（使用 % 运算符）：

```
else O(id).BB_Index = ++O(id).BB_Index % len
```

此时，O( id ).BB_Index 表示要显示的下一个对象，因此调用 FadeIn() 插件将其淡入：

```
FadeIn( objects[ O(id).BB_Index ], msecs, 0 )
```

最后，取消当前任何待处理的中断，并设置另一个中断，在 msecs + wait 毫秒后再次调用子函数，为淡入淡出过渡和等待期间留出足够时间：

```
clearTimeout(O(id).BB_ID)
O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)
```

## 如何使用

要使用此插件，你需要先准备一个包含对象来容纳广告牌中将轮换的所有项目。然后将子对象放在其中，即可从 JavaScript 调用插件。

以下示例结合了插件 67 RollOver() 中使用的 div，以及一个相同尺寸的新图片：

```
<div id='billb' style='display:none'>

<div id='b1'><img id='p1' src='palace.png' align='left' style=
'padding-right:10px'>For sale: 600 room, 300 year old central London
house, located close to all the amenities, right in the heart of
Westminster city.</div>

<div id='b2'><img id='p2' src='plan.png' align='right' style=
'padding-left:10px'>829,818 sq ft: Historical setting, famous
residents, exquisitely decorated throughout. Phone 555 1234 for more
details.</div>

<img id='b3' src='london.png' />
</div>

<script>
window.onload = function()
{
S('billb').border = 'solid 1px'
Resize('billb', 320, 100)
objects = Array('b1', 'b2', 'b3')
Resize(objects, 320, 100)
S('objects').backgroundColor = '#ffffff'
Show('billb')
Billboard('billb', objects, 1, 500, 3000)

O('billb').onmouseover = pause
O('billb').onmouseout = resume

function pause()
{
 Billboard('billb', '', '', '', 'stop')
}

function resume()
{
Billboard('billb', objects, 1, 500, 3000)
}
</script>
```

我这样布局 HTML，以便你可以清楚地看到主包含对象（ID 为 'billb'）中的三个子对象，其 style display 属性设置为 'hidden'，以便不显示子对象。

在 `<script>` 部分，包含对象被赋予一个实心 1 像素边框（虽然不是必须的，但可以改善外观），并将其大小调整为 320 x 100 像素。然后子对象也调整为这些尺寸，使所有元素相同，然后调用 `Show()` 以重新启用容器 div 的显示，接着调用 `Billboard()` 插件以启动。

接下来，'billb' 的 onmouseover 和 onmouseout 事件分别附加到函数 `pause()` 和 `resume()`。`pause()` 函数只需传递 'billb' 的参数名来引用容器对象，并在 `wait` 参数中传递值 'stop'。在此示例中，所有其他参数都将被忽略，因此已设置为空字符串。然而，`resume()` 函数应与最初启动广告牌的调用相同。

当你将鼠标移到广告牌上时，它将停止旋转，但当你移开鼠标时，它将恢复。当然，此示例中的对象未链接到任何内容，但你可能会将此插件用于广告并使其可点击；你甚至可以在对象中包含表单。

> **注意** 要将所有子对象放在同一位置，它们必须在浏览器中一开始就上下排列。对于 div，情况本身就是如此，但 span 和图像可能需要在其后放置一个 `<br />` 标签以确保正确定位。然后 `Billboard()` 插件减去所有先前对象的高度，以将每个连续对象放置在第一个之上。如果你忘记这样排列它们，一些对象可能无法正确显示，甚至根本无法显示。

## 插件

```
function Billboard(id, objects, random, msecs, wait)
{
var len = objects.length
if (O(id).BB_Ready)
{
var h = 0
O(id).BB_Index = 0
O(id).BB_Ready = true
FadeOut(objects.slice(1), 1, 0)
for (j = 1 ; j < len ; ++j)
{
h -= H(objects[j-1])
Locate(O(objects[j]), REL, 0, h)
}
}

O(id).BB_Stop = (wait == 'stop') ? true : false
if (O(id).BB_Stop && O(id).BB_Flag)
    O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)

function DoBillboard()
{
    O(id).BB_Flag = true

    if (O(id).BB_Stop)
    {
        O(id).BB_Flag = false
        clearTimeout(O(id).BB_ID)
        return
    }
    else FadeOut( objects[O(id).BB_Index ], msecs, 0)

    if (random)
    {
        var rand = O(id).BB_Index
        while (rand == O(id).BB_Index )
            rand = Math.floor(Math.random() * len)
        O(id).BB_Index = rand
    }
    else O(id).BB_Index = ++O(id).BB_Index % len

    FadeIn( objects[O(id).BB_Index ], msecs, 0)
    O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)
}
```

## 80 GoogleChart()

在众多其他产品中，Google 提供了一个用于创建和显示图表的出色程序。但是，要充分利用它，你需要设置许多选项并阅读大量文档。此插件将该服务的主要功能提炼为一组你可以传递给它的基本参数，使该服务非常易于使用。图 10-4 显示了使用该插件显示 3D 饼图。

### 关于插件

此插件接受一个容器（如 div 或 span），并将从 Google Charts 服务获取的图像插入其中。它需要以下参数：

- id 一个对象或对象 ID——这不能是一个数组
- title 图表标题
- tcolor 标题颜色

图 10-4 此插件使从数据集合创建图表变得容易。

![](img/faacab81da20861e0f8059a56e67dfa4_336_0.png)

- tsize 标题字体大小
- type 图表类型，可以是 'line'、'vbar'、'hbar'、'gometer'、'pie'、'pie3d'、'venn' 或 'radar' 之一——有关更多详细信息，请参见表 10-1（有关一些示例图表类型，请参见图 10-5）
- bwidth 如果图表是条形图，则为条形宽度
- labels 数据标签字符串，由 | 字符分隔
- legends 数据图例字符串，由 | 字符分隔
- colors 颜色字符串，每个数据项一个颜色，采用六位十六进制值，由逗号分隔
- bgfill 背景填充颜色，作为六位十六进制字符串
- data 数据，作为数值字符串，由逗号分隔

表 10-1 `type` 参数支持的值及其创建的图表

| 类型值 | 图表类型 |
| :--- | :--- |
| 'line' | 标准折线图 |
| 'vbar' | 垂直条形图 |
| 'hbar' | 水平条形图 |
| 'gometer' | Google Go 表 |
| 'pie' | 标准饼图 |
| 'pie3d' | 3D 饼图 |
| 'venn' | 文氏图 |
| 'radar' | 雷达图 |





![](img/faacab81da20861e0f8059a56e67dfa4_337_0.png)

图 10-5 Google Charts 支持的部分图表类型

### 变量、数组和函数

| types | 用于将 type 参数中的值转换为 Google Charts 所需关键字的本地关联数组 |
| --- | --- |
| t1 | 包含转义后标题的本地变量 |
| t2 | 包含图表类型（作为 Google Charts 关键字）的本地变量 |
| tail | 包含用于发送到 Google 的查询字符串的本地变量 |
| innerHTML | 包含 id 的 HTML 的属性 |
| UNDEF | 包含字符串 'undefined' 的全局变量 |
| escape() | 用于转义字符串，使其适合在查询字符串中使用的函数 |

### 工作原理

此插件首先将关联数组 types 填充为插件使用的八种图表名称及其对应的关键字，这些关键字会传递给 Google Charts，如下所示：

```
var types = {
	'line' : 'lc',
	'vbar' : 'bvg',
	'hbar' : 'bhg',
	'gometer': 'gom',
	'pie' : 'p',
	'pie3d' : 'p3',
	'venn' : 'v',
	'radar' : 'r'
}
```

接下来，测试 type 参数是否有值。如果没有，则将其值设为 'pie'，因此在未指定类型时它将成为默认值：

```
if (typeof type == 'UNDEF') type = 'pie';
```

然后，将 title 传递给 escape() 函数，使其适合在查询字符串 URL 尾部中传递，并将 title 放入变量 t1 中。同时，通过在 types 数组中引用 type 参数来查找要发送到 Google 的图表类型关键字，如下所示（例如，如果 type 的值为 'bar'，则 t2 将被赋值为 'bhg'，以此类推）：

```
var t1 = escape(title)
var t2 = types[type]
```

之后，将大多数图表所需的一组参数（例如图表标题、宽度、高度等）组装到变量 tail 中，每个参数之间用 &amp; 实体分隔，如下所示：

```
var tail = 'cht=' + t1
+ '&amp;chs=' + t2
+ '&amp;chs=' + width + 'x' + height
+ '&amp;chbh=' + width
+ '&amp;chxt=x,y'
+ '&amp;chd=t:' + data
```

然后，如果已将这些值的参数传递给插件，一组五个 if () 语句会向 tail 添加其他参数：

```
if (tcolor && tsize) tail += '&amp;chts=' + tcolor + ',' + tsize
if (labels) tail += '&amp;chl=' + labels
if (legends) tail += '&amp;chdl=' + legends
if (colors) tail += '&amp;chco=' + colors
if (bgfill) tail += '&amp;chf=bg,s,' + bgfill
```

现在 tail 包含完整的查询字符串，它被追加到 Google Charts URL，然后放入一个  标签中，并赋给 id 的 HTML：

```
Html(id, "<img src='http://chart.apis.google.com/chart?" + tail + "' />")
```

这将导致图表在 id 容器对象中显示。

### 使用方法

要使用此插件，请从一个带有 innerHTML 属性的空 div、span 或其他容器开始，然后将此对象连同所有必需参数一起传递给插件，如本示例所示：

```
<div id='chart'></div>
<script>
window.onload = function()
{
    title = 'My Favorite Types of Cheese'
    tcolor = 'FF0000'
    tsize = '20'
    type = 'pie3d'
    width = '510'
    height = '220'
    width = ''
    labels = 'Stilton|Brie|Swiss|Cheddar|Edam|Colby|Gorgonzola'
    labels = labels
    colors = 'D8D0E0,284B89,008951,5D9D9D,ASAB4B,8C70A4,FFD200'
    bgfill = 'EEEEFF'
    data = '14.9,18.7,7.1,47.3,6.0,3.1,2.1'

    GoogleChart('chart', title, tcolor, tsize, type, width, labels,
        legends, colors, bgfill, width, height, data)

    Resize('chart', width, height)
    $('chart').border = 'solid 1px'
}
</script>
```

为简化此示例，所有参数均已单独赋值给变量，然后传递给插件。此外，包含的 div 会调整为图表的宽度和高度，并添加 1 像素的实线边框。这将生成一个完全自包含的 div，显示 Google 返回的图表。您可以在 code.google.com/apis/chart/ 获取有关 Google Charts 的更多信息。

> 提示 Google Charts API 每个网站每天限制 50,000 次调用，因此如果您的网站调用次数达到或超过此数量，应在浏览器中运行一次插件，右键单击，保存图像，并将其上传到 Web 服务器。这样，您就可以随意使用  标签显示它。

### 插件

```
function GoogleChart(id, title, tcolor, tsize, type, bwidth,
    labels, legends, colors, bgfill, width, height, data)
{
    var types = {
        'line' : 'lc',
        'vbar' : 'bvg',
        'hbar' : 'bhg',
        'gometer' : 'gom',
        'pie' : 'p',
        'pie3d' : 'p3',
        'venn' : 'v',
        'radar' : 'r'
    }
}

if (typeof type == UNDEF) type = 'pie'

var t1    = escape(title)
var t2    = types[type]
var tail  = 'cht='    + t1
    + '&amp;chs='   + t2
    + '&amp;chs='   + width + 'x' + height
    + '&amp;chbh='  + bwidth
    + '&amp;chxt=x,y'
    + '&amp;chd=t:' + data

if (tcolor && tsize) tail += '&amp;chts=' + tcolor + ',' + tsize
if (labels)    tail += '&amp;chl='   + labels
if (legends)   tail += '&amp;chdl='   + legends
if (colors)    tail += '&amp;chco='   + colors
if (bgfill)    tail += '&amp;chf=bg,s,' + bgfill

Html(id, "<img src='http://chart.apis.google.com/chart?" +
    tail + "' />")
```

## 81 PlaySound()

此插件可让您在鼠标移动或按钮事件、键盘事件或任何其他原因的结果下播放声音。图 10-6 重新引入了前面章节中使用的头像，但这次它们的 onmouseover 事件已附加到此插件。

### 关于插件

此插件采用一个空容器（如 div 或 span），并在其中嵌入音频播放器以播放声音。它需要以下参数：

- id 一个对象或对象 ID——这不能是数组
- file 音频文件的 URL，通常是 WAV 或类似文件
- loop 如果为 'true'，声音将连续循环；如果为 'stop'，它将停止先前播放的声音；任何其他值都将只播放一次声音

图 10-6 当您将鼠标悬停在这些图片上时，将播放声音。

![](img/faacab81da20861e0f8059a56e67dfa4_340_0.png)

### 变量、数组和函数

| innerHTML | 包含 id 的 HTML 的属性 |
| --- | --- |
| Resize() | 用于调整对象大小的插件 |
| Locate() | 用于设置对象样式位置和位置的插件 |
| InsVars() | 用于将值插入字符串的插件 |

### 工作原理

此插件首先调整 id 的大小，使其没有宽度或高度，然后赋予其 'absolute' 样式位置，以便它不会影响网页中的任何其他对象，如下所示：

```
Resize(id, 0, 0)
Locate(id, ABS, 0, 0)
```

接下来，如果参数 loop 包含字符串值 'stop'，则通过将 id 的 innerHTML 属性设置为空字符串来停止当前正在播放的任何声音，从而移除先前嵌入的声音播放器：

```
if (loop == 'stop') O(id).innerHTML = ''
```

否则，将 id 的 innerHTML 属性赋予正确的 HTML 以嵌入声音播放器并自动开始播放声音，如果 loop 包含字符串值 'true'，则循环播放，如下所示：

```
else O(id).innerHTML =
InsVars("<embed src='#1' hidden='true' " +
"autostart='true' loop='#2' />", file, loop)
```

### 使用方法

播放声音就像将空容器（如 div 或 span）传递给插件，连同要播放的声音的 URL，以及（如果需要）参数 loop 中的值 'true' 一样简单。下面是一个将插件附加到四个图像的 onmouseover 事件的示例：

```
<span id='sound'></span>
<img id='a1' src='avatar1.jpg'>
<img id='a2' src='avatar2.jpg'>
<img id='a3' src='avatar3.jpg'>
<img id='a4' src='avatar4.jpg'>
<script>
window.onload = function()
{
ids = Array('a1', 'a2', 'a3', 'a4')
O(ids, 'onmouseover', 'bloop')
function bloop()
{
 PlaySound('sound', 'bloop.wav', 0)
 }
</script>
```

注意 此插件依赖于浏览器已安装自己的插件来播放声音，在大多数情况下都是如此。没有声音插件的浏览器将简单地忽略此代码。此外，声音开始播放前可能会有轻微延迟，因此当不需要立即播放时，此插件效果最佳。如果您确实需要即时声音，最可靠的方法可能是编写 Flash 脚本，或获取 Flash 声音播放器并将其嵌入。另外，小文件的播放速度会比大文件快。

### 插件

```
function PlaySound(id, file, loop)
{
 Resize(id, 0, 0)
 Locate(id, ABS, 0, 0)

 if (loop == 'stop') O(id).innerHTML = ''
 else O(id).innerHTML =
 InsVars('<embed src="#1" hidden="true" autostart="true" loop="#2" />', file, loop)
}
```

## 82 EmbedYouTube()

使用此插件，您可以忘记显示 YouTube 视频所需的所有 HTML 和其他代码，因为只需一次函数调用即可全部处理。图 10-7 显示了使用此插件播放的艾美奖获奖电影《Dr. Horrible's Sing-Along Blog》。

图 10-7
使用此插件显示 YouTube 视频非常简单。

![](img/faacab81da20861e0f8059a56e67dfa4_342_0.png)





## 关于插件

此插件返回嵌入 YouTube 视频所需的 HTML 代码。它需要以下参数：

- **video** YouTube 视频标识符，例如 ‘apEZpYnN_Ig’
- **width, height** 显示视频的宽度和高度
- **hq** 如果为 ‘true’（且可用），则以高质量播放视频
- **full** 如果为 ‘true’，则允许以全屏模式查看视频
- **auto** 如果为 1，则视频自动开始播放

## 变量、数组和函数

| temp | 包含用于显示视频的 HTML 的局部变量 |
| --- | --- |
| InsVars() | 用于将值插入字符串的插件 |

## 工作原理

此插件首先将 hq 赋值为用于以高质量显示视频的查询字符串（如果参数 hq 为 1 或 true）；否则，将其赋值为空字符串：

```
if (hq) hq = '&amp;ap=2526fmt=3D18'
else hq = ''
```

接下来的四行代码用于处理 width 或 height 参数中有一个或两个被省略的情况，为它们赋予合理的默认值，以便在需要时以 4:3 的宽高比显示视频：

```
if (width && !height) height = width * 0.7500
if (!width && height) width = height * 1.3333
if (!width) width = 425
if (!height) height = 324
```

这意味着，例如，如果您希望视频宽度为 300 像素，可以将其作为 width 输入，并将 height 设置为 ''，该空值将为您计算（在此情况下将设置为 225）。

我将跳过其余语句，因为它们只是使用所需的各种 HTML 参数构建字符串变量 temp，然后返回该字符串。

## 如何使用

要使用此插件，您需要准备好一个容器对象（如 div 或 span），然后将此对象以及调用插件的结果传递给 html() 插件，以将 HTML 代码插入到对象中。以下示例展示了如何操作：

```
<span id='movie'></span>
<script>
window.onload = function()
{
 Html('movie', EmbedYouTube('apEzPYnN_Ig', 320, 240,
 'true', 'true', 1))
}
</script>
```

您只需决定视频的宽度和高度，以及是否允许高质量、全屏和自动启动。在最基本的情况下，您可以发出如下简单调用，将视频放置在网页中，供用户单击其播放按钮：

```
Html('movie', EmbedYouTube('apEzPYnN_Ig'))
```

## 插件代码

```
function EmbedYouTube(video, width, height, hq, full, auto)
{
 if (hq) hq = ';amp;ap=%2526fmt%3D18'
 else hq = ''

 if (width && !height) height = width * 0.7500
 if (!width && height) width = height * 1.3333
 if (!width) width = 425
 if (!height) height = 344

 var temp = InsVars('<object width="#1" height="#2">" +
 "<param name="movie" value="http://www.youtube.com/v/" +
 "#3&amp;fs=1&amp;autoplay=#4#5">', width, height, video,
 auto, hq)
 temp += InsVars("</param><param name="allowFullScreen" " +
 "value="#1"></param><param name="allowscriptaccess" " +
 "value="always"></param>", full)
 temp += InsVars("<embed src="http://www.youtube.com" +
 "v/#1&amp;fs=1&amp;autoplay=#2#3" type="application/" +
 "x-shockwave-flash" allowscriptaccess="always" " +
 "allowfullscreen="true" width="#4" height="#5"></embed></object>",
 width, height)
 return temp
}
```

## PulsateOnMouseover()

使用此插件，您可以为对象创建鼠标悬停效果，使其在您指定的时间和幅度内缓慢淡入淡出。图 10-8 显示了使用三种不同淡入淡出级别和过渡时间将同一图像附加到此插件的效果。

图 10-8 将此插件附加到对象上，当鼠标经过时它会产生脉动效果。

![](img/faacab81da20861e0f8059a56e67dfa4_345_0.png)

### 关于插件

此插件接受一个对象，并将其附加到 onmouseover 和 onmouseout 事件以创建脉动效果。它需要以下参数：

- * id 对象或对象 ID，或对象和/或对象 ID 的数组
- * op1 对象的默认不透明度，介于 0 到 100 之间
- * op2 对象应淡入淡出到的不透明度，介于 0 到 100 之间
- * msecs 每个完整周期应耗费的毫秒数

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
| --- | --- |
| finish | 如果脉动停止，则设置为 true 的局部变量 |
| faded | 当对象已淡出（或正在淡出）时设置为 true 的局部变量，否则为 false |
| id | 局部变量，分配 setInterval() 调用的结果，以便在稍后调用 clearInterval() 时使用 |
| FA_Level | id 的属性，由 Fade() 插件用于设置其不透明度 |
| FA_Flag | id 的属性，由 Fade() 插件使用，设置为 true 表示淡入淡出过渡正在进行中，否则为 false 或 'undefined' |
| onmouseover | 附加到 id 的事件，当鼠标经过时触发 |
| onmouseout | 附加到 id 的事件，当鼠标移开时触发 |
| PulseOn() | 子函数，用于设置主变量 |
| DoPulse() | 子函数，用于执行过渡 |
| Fade() | 用于将对象从一个不透明度级别淡入淡出到另一个级别的插件 |
| setInterval() | 用于设置对另一个函数的重复中断的函数 |
| clearInterval() | 用于停止重复中断的函数 |

### 工作原理

此插件首先检查 id 是否为数组。如果是，它会遍历该数组并递归调用自身，分别将数组的每个元素传递给自身进行单独处理，如下所示：

```
if (id instanceof Array)
{
  for (var j = 0 ; j < id.length ; ++j)
    PulseOnMouseover(id[j], op1, op2, msecs)
  return
}
```

接下来，变量 finish 被设置为 false——当鼠标移出对象且脉动需要停止时，它将稍后被设置为 true。id 变量也被声明，用于存储 setInterval() 函数返回的值：

```
var finish = false
var id
```

在此之后，id 的不透明度被设置为参数 op1 中的级别，id 的 FA_Level 属性也被设置为该级别。Fade() 插件使用此属性，但此插件需要访问它，以便知道对象是否已按正确幅度淡入或淡出：

```
Opacity(id, op1)
O[id].FA_Level = op1
```

最后，在设置部分，id 的鼠标事件被附加到 PulseOn() 子函数以启动脉动，并附加到一个内联匿名函数，当鼠标移离对象时，该函数将变量 finish 设置为 true，如下所示：

```
O(id).onmouseover = PulseOn
O(id).onmouseout = function() { finish = true }
```

### PulseOn() 子函数

此函数的任务是在调用 DoPulse() 子函数之前设置所需的变量。它首先声明变量 faded 并将其赋值为 false，表示对象已淡入——当对象淡出时，它将为 true。finish 变量也被设置为 false，以防插件在先前停止后重新启动：

```
var faded = false
finish = false
```

如果变量 id 有值，则表示之前已调用过该插件，因此将其传递给 clearInterval() 函数以停止当前可能存在的任何重复中断。之后，调用 setInterval() 以每隔 INTERVAL 毫秒向 DoPulse() 插件设置重复中断，如下所示：

```
if (id) clearInterval(id)
id = setInterval(DoPulse, INTERVAL)
```

### DoPulse() 子函数

此函数是脉动效果发生的地方，它分为两部分：一部分用于淡出，另一部分用于淡入。第一部分检查 faded 变量，如果它不是 true，则对象未淡出。接下来，它检查 id 的 FA_Level 属性，如果它与 op1 中的值相同，则 id 处于默认不透明度，准备好被淡出。执行这两项测试的代码行如下：

```
if (!faded && O(id).FA_Level == op1)
```

在 if() 语句内部，会进一步检查 finish 变量是否已设置为 true。如果是，则不淡出对象，而是需要停止重复中断，如下所示：

```
if (finish) clearInterval(id)
```

当函数下次返回时，除非由另一个 onmouseover 事件触发新的重复中断，否则它不会再次被调用。但是，如果 finish 不是 true，则函数照常运行，它通过调用 Fade() 插件并将最终不透明度值设置为 op2 来启动淡出。变量 faded 也被设置为 true，以表示对象正在淡出或正在进行淡出，如下所示：

```
Fade(id, op1, op2, msecs / 2, 0)
faded = true
```

使用 msecs / 2 作为过渡持续时间，是因为每个完整周期中有两个过渡，因此每个过渡只需耗费 msecs 值的一半即可完成。

在此函数的第二部分中，如果变量 faded 为 true，则测试 id 的 FA_Flag 属性。每当淡入淡出过渡正在进行时，Fade() 插件会将此属性设置为 true，并在过渡完成后将其设置为 false。如果 FA_Flag 为 true，则函数将返回，因为淡入淡出正在进行，不得中断：

```
else if (!O(id).FA_Flag)
```

否则，将执行 if() 语句内的代码，如下所示：

```
Fade(id, op2, op1, msecs / 2, 0)
faded = false
```

此处调用 Fade() 并将最终不透明度值设置为 op1，以将对象淡入淡出回其默认不透明度级别，并将变量 faded 设置为 false，以表示对象已淡入或正在进行淡入。

### 如何使用

此插件的编写方式是，当鼠标移开时，对象始终会淡回其默认不透明度。要使用它，请将其附加到您希望在鼠标经过时产生脉动效果的任何对象上。这些对象可以是图像、div、span，或任何具有可更改不透明度属性的对象。





这是一个使用同一张图片三次的示例，每次通过不同的 ghost 将其附加到插件上：

```
<img id='a' src='ghost.png' />
<img id='b' src='ghost.png' />
<img id='c' src='ghost.png' />
```

```
<script>
window.onload = function()
{
    PulsaeOnMouseover ('a', 100, 66, 500)
    PulsaeOnMouseover ('b', 66, 100, 750)
    PulsaeOnMouseover ('c', 100, 0, 1000)
}
</script>
```

第一张图片设置为在不透明度 100 和 66 之间脉冲变化，因此每次脉冲时它会变浅三分之一，然后恢复，持续时间为 500 毫秒。第二张图片的默认不透明度为 66，淡出值为 100 毫秒，而不是淡出，实际上每次脉冲时它会变暗约三分之一，然后再变亮，完成需要四分之三秒。最后一张图片仅在完全不透明和零不透明之间来回淡出，持续一秒。

## The Plug-in

```
function PulsaeOnMouseover(id, op1, op2, msecs)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PulsaeOnMouseover(id[j], op1, op2, msecs)
        return
    }

    var finish = false
    var id

    Opacity(id, op1)
    O(id).FA_Level = op1
    O(id).onmouseover = PulsaeOn
    O(id).onmouseout = function() { finish = true }

    function PulsaeOn()
    {
        var faded = false
        finish = false

        if (iid) clearInterval(iid)
        iid = setInterval(DoPulsate, INTERVAL)

        function DoPulsate()
        {
            if (!faded && O(id).FA_Level == op1)
            {
                if (finish) clearInterval(iid)
                else
                {
                    Fade(id, op1, op2, msecs / 2, 0)
                    faded = true
                }
            }
            else if (O(id).FA_Flag)
            {
                Fade(id, op2, op1, msecs / 2, 0)
                faded = false
            }
        }
    }
}
```

# CHAPTER 11

## Cookies, Ajax, and Security

When developing with JavaScript, you often need ways to store and retrieve data from both the user’s web browser and the web server. This chapter provides you with the plug-ins you need to manage the transfer of cookies between the web document and browser and to handle Ajax calls between the browser and web server.

There are also a couple of plug-ins you can use to bust a web page out of frames if it has been loaded inside one and to allow you to put your e-mail address in a web document in such a way that it is easily clickable or copyable by a surfer, but not by web bots that harvest e-mail addresses for spamming.

## 84 ProcessCookie()

With this plug-in, you can save cookies to a user’s computer and read them back again later. This lets you keep track of user names, shopping carts, or any data you need to keep current as a user browses your site and changes pages. Figure 11-1 shows the cookie ‘username’ being read back and its value displayed using an alert() message.

### About the Plug-in

This plug-in can save a cookie, read it in from the computer, or delete it. It requires the following arguments:

- action The action to take with the cookie, out of ‘save’, ‘read’, or ‘erase’
- name The cookie’s name
- value The value to be stored in the cookie
- seconds The number of seconds after which the cookie should expire
- path The domain and path to which the cookie applies
- domain The domain name of the website, such as mydomain.com
- secure If this has the value 1, the browser should use SSL when sending the cookie

![](img/faacab81da20861e0f8059a56e67dfa4_351_0.png)

FIGURE 11-1 Setting and reading cookie values with this plug-in

### Variables, Arrays, and Functions

| date | Local variable containing a new date object |
| :--- | :--- |
| expires | Local variable containing the expiry time and date |
| start | Local variable set to point to the start of cookie data |
| end | Local variable set to point to the end of cookie data |
| document.cookie | The cookie property of the document used for accessing the cookie |
| toGMTString() | Function to convert a date to Greenwich Mean Time |
| Date() | Function to return a new date object |
| setTime() | Function to set a time |
| getTime() | Function to return a time |
| indexOf() | Function to return the location of one string within another |
| substring() | Function to return a portion of a string |
| escape() | Function to encode a string to a form suitable for transferring over the internet |
| unescape() | Function to decode an escaped string |

### How It Works

This program is in three parts. The first is executed when the action argument contains the value 'save'. It creates a new date object and sets it to the current time and date, like this:

```
var date = new Date()
date.setTime(date.getTime() + seconds * 1000)
```

### Saving a Cookie

Next, the expires variable is given the correct value to make the cookie expire in seconds seconds, the path variable is assigned the path on the server to which the cookie applies, the domain and secure arguments are added (if they have values), and the cookie is set by assigning these values to document.cookie, as follows:

```
var expires = seconds ? '; expires=' + date.toGMTString() : ''
path = path ? '; path=' + path : ''
domain = domain ? '; domain=' + domain : ''
secure = secure ? '; secure=' + secure : ''
document.cookie = name + '=' + escape(value) + expires + path
```

### Reading a Cookie

In the next section, a cookie is read back from the computer, starting by checking whether or not there are any existing cookies on the computer; if there are not, the value false is returned:

```
if (!document.cookie.length) return false
```

Otherwise, the cookie is looked up by setting the variable start to point to the string containing the value in name followed by the = sign, by using a call to indexOf(). If it is not found, a value of -1 is returned, so the value false is returned by the plug-in:

```
var start = document.cookie.indexOf(name + '=')
if (start == -1) return false
```

If both these tests pass, then the cookie has been found, so start is set to point to the portion of the cookie string directly after the name and = sign:

```
start += name.length + 1
```

The variable end is then set to the end of the string by finding the character ; that terminates all cookie strings bar the last one:

```
var end = document.cookie.indexOf(';', start)
```

If it is not found, it means this was the last cookie and it is the end of the string. Therefore, the following line of code returns either the location of the following , or the end of the string and places it back in end:

```
end = (end == -1) ? document.cookie.length : end
```

Finally, the cookie value is returned:

```
return unescape(document.cookie.substring(start, end))
```

### Erasing a Cookie

The code to erase a cookie makes use of a recursive call by passing the cookie name and a value of the empty string, along with a time one minute in the past, back to itself with an action argument of 'save':

```
ProcessCookie('save', name, '', -60)
```

### How To Use It

To use this plug-in, put the action in the action argument, which should be a value of 'save', 'read', or 'erase', and then pass the cookie's name and any other values needed.

For example, to set the cookie 'password' to the value 'mypass' with an expiry date of one hour from now, you would use the following:

```
ProcessCookie('save', 'password', 'mypass', 60 * 60, '/')
```

Once a cookie has been set, you can read it back like this:

```
value = ProcessCookie('read', 'password', '', '', '/')
```

Or, you can delete a cookie like this:

```
ProcessCookie('erase', 'password', '', '', '/')
```

The final path argument specifies which part of the server the cookie applies to. The value of '/' means that everywhere, from the document root upward, can access the cookie. However, you can restrict the scope by, for example, changing the path to a subfolder such as '/chat/'. Or you can simply omit the argument to give the same scope as if it had the value '/'. If you do so, you can also shorten the calls used to read and erase the cookie, like this:

```
value = ProcessCookie('read', 'password')
ProcessCookie('erase', 'password')
```

Remember that the path (or no path) you use must be the same for all accesses to the same cookie, otherwise you will not be able to reliably read and write it. Also, you will probably not need to use the domain and secure arguments, which is why I omitted them from the preceding examples, but if you do they are available.

Here's an example that lets you test that cookies are being reliably transferred:

```
<script>
window.onload = function()
{
    value = ProcessCookie('read', 'username')
    if (value == false)
        alert("The value returned for 'username' is: \"" + value + "\"")
    else alert("The cookie 'username' has no value.")
    alert("Click OK to store cookie 'username' with the value 'fred'")
    ProcessCookie('save', 'username', 'fred', 60 * 60 * 24)
    alert("Click OK to retrieve the cookie")
    value = ProcessCookie('read', 'username')
    if (confirm("The value returned for 'username' is: \"" + value +
        "\n\nNow, either click [OK] to delete the cookie, and then\n" +
        "reload the page to see if the cookie has been erased.\n\nOr" +
        "click [Cancel] to do nothing, and then reload the page to " +
        "see if it has retained its value.\n\n"))
        ProcessCookie('erase', 'username')
}
</script>
```

This JavaScript first fetches the cookie 'username' and, if it has a value, it is displayed. The first time you load this page, that cookie won't exist so you'll see an alert pop up and tell you so.

Next, the cookie is created and assigned the value 'fred', with alert messages before and after so you can see the result of each action.

Finally, a confirm dialog is called up in which you can either click the OK button to erase the cookie or the Cancel button to leave it alone. I suggest you click OK and then reload the page to see that the cookie has been erased. Then follow through the alerts again, but this time click the Cancel button and reload the page, and you'll see that the cookie's value has been retained.





## 插件

```
function ProcessCookie(action, name, value, seconds, path,
    domain, secure)
{
    if (action == 'save')
    {
        var date = new Date()
        date.setTime(date.getTime() + seconds * 1000)

        var expires = seconds ? '; expires=' + date.toGMTString() : ''
        path = path ? '; path=' + path : ''
        domain = domain ? '; domain=' + domain : ''
        secure = secure ? '; secure=' + secure : ''
        document.cookie = name + '=' + escape(value) + expires + path
    }
    else if (action == 'read')
    {
        if (!document.cookie.length) return false
        else
        {
            var start = document.cookie.indexOf(name + '=')
            if (start == -1) return false
            else
            {
                start += name.length + 1
                var end = document.cookie.indexOf(';', start)
                end = (end == -1) ? document.cookie.length : end
                return unescape(document.cookie.substring(start, end))
            }
        }
    }
    else if (action == 'erase')
        ProcessCookie('save', name, '', -60)
}
```

## CreateAjaxObject()

Ajax 是 Web 2.0 用户交互大幅改善背后的强大动力。它代表 Asynchronous JavaScript and XML，这实际上是一个为向 Web 服务器发起后台调用而人为构建的缩写词。使用此插件，您可以轻松创建一个新的 Ajax 对象，用于在后台向 Web 服务器发送和请求信息，而用户无需察觉。

与过去不同，过去 POST 或 GET 请求会阻塞浏览器操作直到完成，而使用 Ajax 时，浏览器处理请求而不会干扰 Web 应用程序。

图 11-2 展示了一个从 Web 服务器获取并插入到 div 中的简单 HTML 文件，该示例结合使用了本插件和下一个插件 GetAjaxRequest()。

![](img/faacab81da20861e0f8059a56e67dfa4_356_0.png)

图 11-2 网页内容已插入到 div 中。

### 关于插件

此插件创建一个准备好向 Web 服务器发起后台调用的 Ajax 对象。它需要以下参数：

- **id** 对象或 ID——这不能是数组
- **callback** 将检索到的数据传递给的函数

### 变量、数组和函数

| ajax | 本地 Ajax 对象 |
| --- | --- |
| readyState | ajax 对象包含其状态的属性 |
| status | ajax 对象包含其状态码的属性 |
| responseText | ajax 对象包含 Ajax 调用返回文本的属性 |
| XMLHttpRequest() | 非 Microsoft 浏览器用于创建 Ajax 对象的函数 |
| ActiveXObject() | Microsoft 浏览器用于创建 Ajax 对象的函数 |

### 工作原理

由于 Ajax 请求对象需要针对不同浏览器以不同方式创建，此插件使用成对的 try() ... catch() 语句依次尝试每种方法，直到某一种成功或所有方法都尝试过并返回 false 为止，如下所示：

```
try
{
    var ajax = new XMLHttpRequest()
}
catch(e1)
{
    try
    {
        ajax = new ActiveXObject("Msxml2.XMLHTTP")
    }
    catch(e2)
    {
        try
        {
            ajax = new ActiveXObject("Microsoft.XMLHTTP")
        }
        catch(e3)
        {
            ajax = false
        }
    }
}
```

第一个 try() 适用于除 Internet Explorer 6 及更低版本之外的任何浏览器，第二个用于 Internet Explorer 6，第三个用于 Internet Explorer 5。因此，测试大致按照流行浏览器的使用顺序进行。

假设其中一个 try() 函数成功，ajax 就是一个新的 Ajax 对象；否则，它包含值 false。如果它不是对象，则插件将返回 false；否则，以下代码将一个内联匿名函数附加到 ajax 的 onreadystatechange 事件，如下所示：

```
if (ajax) ajax.onreadystatechange = function()
{
    if (this.readyState == 4 &&
    this.status == 200 &&
    this.responseText != null)
    callback.call(this.responseText)
}
```

每当 ajax 的 readyState 属性发生变化时，就会调用此子函数，并检查其值是否为 4、status 属性的值是否为 200 以及 responseText 属性是否不为 null。如果所有这些测试都满足，则表示 Ajax 请求成功，因此会调用 callback 参数中传入的函数，并将其返回的数据 this.responseText 传递给它。

实际的 Ajax 调用并非由此插件发起。它只是捕获事件，准备用 Ajax 调用返回的值填充 id。Ajax 调用本身是在接下来的两个插件 GetAjaxRequest() 和 PostAjaxRequest() 中发起的。

### 使用方法

通常，如果您使用 GetAjaxRequest() 或 PostAjaxRequest() 来处理 Ajax 调用，就不会直接使用此函数，因为它们会为您调用它；如下面的代码所示，该代码将一些数据加载到 div 中：

```
<div id="a"></div>
<script>
window.onload = function()
{
    url = 'ajaxtest.htm'
    GetAjaxRequest('a', todiv, url)

    function todiv()
    {
        Html('a', this)
    }
}
</script>
```

函数 todiv() 被传递给插件（请注意，函数的括号已被省略，否则只会传递其返回值），并在返回的数据准备好时由插件稍后回调。此时，它使用 this 关键字检索数据，并使用 Html() 插件将其分配给 div 的 innerHTML 属性。

您需要知道，Ajax 是一个受严格控制的过程，以防止黑客使用它从其他服务器注入恶意代码。因此，只能访问与包含 Ajax 的同一服务器上的文件或程序。例如，如果您想将 Google 主页的副本拉取到您网站的 div 中，这是不可能的，Ajax 调用将失败。

因此，如果您在另一台服务器上测试前面的示例，除非也将 ajaxtest.htm 文件复制过去，否则它将无法工作。不过，您可以通过从插件 JavaScript 网站调用脚本来验证它是否有效，使用以下 URL：

http://pluginjavascript.com/plug-ins/example85.htm

## 插件

```
function CreateAjaxObject(id, callback)
{
    try
    {
        var ajax = new XMLHttpRequest()
    }
    catch(e1)
    {
        try
        {
            ajax = new ActiveXObject("Msxml2.XMLHTTP")
        }
        catch(e2)
        {
            try
            {
                ajax = new ActiveXObject("Microsoft.XMLHTTP")
            }
            catch(e3)
            {
                ajax = false
            }
        }
    }
}
```

```
if (ajax) ajax.onreadystatechange = function()
{
    if (this.readyState == 4 &&
        this.status == 200 &&
        this.responseText != null)
        callback.call(this.responseText)
    return ajax
}
```

## GetAjaxRequest()

此插件使用前一个插件 CreateAjaxObject() 将 Wikipedia 主页加载到 div 中。当然，Ajax 的用途远不止抓取网页，例如在注册网站时检查用户名是否已被占用，或更新新闻源、读者评论或聊天等。但是，为了简单起见，我决定抓取一个网页，以便您可以快速验证这些插件是否对您有效，如图 11-3 所示。

### 关于插件

此插件在后台从网站获取数据。它需要以下参数：

- **id** 对象或对象 ID——这不能是数组
- **callback** 将检索到的数据传递给的函数
- **url** 用于通信的 URL
- **args** 要传递给 URL 的任何参数

![](img/faacab81da20861e0f8059a56e67dfa4_359_0.png)

**图 11.3** Wikipedia 主页已插入到 div 中。

### 变量、数组和函数

| nocache | 分配随机字符串以防止缓存的局部变量 |
| --- | --- |
| ajax | 分配 Ajax 对象的局部变量 |
| CreateAjaxObject() | 用于返回新 Ajax 对象的插件 |
| open() | ajax 用于打开请求的方法 |
| send() | ajax 用于发送请求的方法 |
| Math.random() | 用于返回随机数的函数 |

### 工作原理

此插件使用 GET 方法与服务器通信，该方法将数据作为查询字符串传递在 URL 尾部。但是，浏览器缓存通常会干扰此类重复请求，只提供之前请求的缓存数据。因此，创建变量 nocache 并为其分配一个随机字符串，以确保没有两次 GET 调用相同，因此不会被缓存：

```
var nocache = 'nocache=' + Math.random() * 100000
```

接下来，变量 ajax 被分配为调用 CreateAjaxObject() 返回的新 Ajax 对象，如果结果不是 true（意味着调用不成功），则返回值 false：

```
var ajax = new CreateAjaxObject(id)
```

```
if (!ajax) return false
```

如果执行到达此点，则表示 Ajax 对象已成功创建，因此调用 ajax 的 open 方法，传递字符串 'GET' 作为请求类型。随后是一个由要调用的 URL（通过 url 传递）、提供的参数（args）、刚刚创建的 nocache 字符串以及值 true 组成的字符串，以告诉浏览器进行异步调用（值 false 将告诉它进行同步调用）：

```
ajax.open('GET', url + '?' + args + nocache, true)
```

最后，发出调用并返回值 true 以指示成功：

```
ajax.send(null)
```

```
return true
```

### 使用方法

要使用此插件，请决定要加载什么数据以及从哪里加载，然后调用插件，传递一个在数据检索后要回调的函数以及任何需要传递的参数。

下面的示例颇具趣味，因为它通过调用服务器上的 PHP 脚本来绕过无法访问 Ajax 网页来源以外网站的问题，该脚本随后顺利获取所请求的数据：

```
<div id='a'></div>
```

```
<script>
```

```
window.onload = function()
```





```
{
    url = 'http://pluginjavascript.com/plug-ins/ajaxget.php';
    args = 'url=http://wikipedia.org/'
    GetAjaxRequest('a', todiv, url, args)
}
function todiv() {
    HTML('a', this)
}
</script>
```

`ajaxget.php` 程序是一个非常简单的单行程序，长这样：

```
<?php if (isset($_GET['url'])) echo file_get_contents($_GET['url']); ?>
```

如果您的服务器支持 PHP（大多数服务器都支持），您可以在上面使用相同的脚本来检查服务器是否收到了类似 `url=http://website.com/?args=vals` 的查询字符串。（在前面的示例中，args=vals 部分是在将字符串 `url=http://wikipedia.org` 分配给 args 变量的那一行中指定的。）

`ajaxget.php` 脚本随后使用 PHP `file_get_contents()` 函数获取请求的数据（在此例中为 Wikipedia 主页），然后使用 PHP `echo` 命令返回该数据，该命令输出刚刚获取的数据。

传递给 `GetAjaxRequest()` 的 `todiv()` 回调函数随后被回调，并传入检索到的数据，它随即将数据插入到 div 的 `innerHTML` 属性中。

与之前的 Ajax 示例一样，浏览器施加的限制要求示例和 PHP 文件位于同一服务器上，因此这里有一个您可以尝试的链接：

http://www.pluginjavascript.com/plug-ins/example86.htm

## 插件

```
function GetAjaxRequest(id, type, url, args)
{
    var nocache = '&nocache=' + Math.random() * 1000000
    var ajax = new CreateAjaxObject(id, type)
    if (!ajax) return false
    ajax.open('GET', url + '?' + args + nocache, true)
    ajax.send(null)
    return true
}
```

## PostAjaxRequest()

此插件与 GetAjaxRequest() 非常相似，区别在于它使用 POST 请求与 Web 服务器交互。在图 11-4 中，阿拉斯加州安克雷奇机场的天气已从 weather.gov RSS 源中提取。这里以原始形式显示，但您可以轻松编写一些 JavaScript 来仅使用您想要的数据项，并按您的要求格式化它们。

![](img/faacab81da20861e0f8059a56e67dfa4_362_0.png)

图 11-4 使用此插件，您可以从 RSS 源中提取数据到代码标签中。

## 关于插件

此插件在后台从网站获取数据。它需要以下参数：

- id: 对象或对象 ID——这不能是数组
- callback: 将返回的数据传递给的函数，在数据检索后调用
- url: 用于通信的 URL
- args: 要传递给 URL 的任何参数

## 变量、数组和函数

| contenttype | 包含用于 URL 编码表单的内容类型的局部变量 |
|---|---|
| ajax | 分配 Ajax 对象的局部变量 |
| CreateAjaxObject() | 用于返回新 Ajax 对象的插件 |
| open() | ajax 用于打开请求的方法 |
| setRequestHeader() | ajax 用于设置各种标头的方法 |
| send() | ajax 用于发送请求的方法 |
| Math.random() | 用于返回随机数的函数 |

## 工作原理

此插件与 GetAjaxRequest() 一样简单。它首先将正在发送的请求中的数据内容类型设置为 URL 编码表单的内容类型。然后通过调用 CreateAjaxObject() 创建 Ajax 对象，如果结果不是 true，则返回 false 值，因为无法继续：

```
var contenttype = 'application/x-www-form-urlencoded'
var ajax = new CreateAjaxObject(id, callback)
if (!ajax) return false
```

如果对象创建成功，它将继续打开请求，传递类型 'POST'、URL 以及表示异步请求的值 true：

```
ajax.open('POST', url, true)
```

接下来，发送内容类型、内容长度和连接标头：

```
ajax.setRequestHeader ('Content-type',
    contenttype)
ajax.setRequestHeader ('Content-length', args.length)
ajax.setRequestHeader ('Connection',
    'close')
```

最后，发送请求并返回 true 值以指示成功：

```
ajax.send(args)
return true
```

## 如何使用

您调用此插件的方式与 GetAjaxRequest() 完全相同——只是插件用于执行 Ajax 的过程是 POST 而非 GET 请求。因此，请求的目标也需要响应 POST 请求，如以下示例所示，该示例获取阿拉斯加州安克雷奇机场的天气详细信息：

```
<div id='a'></div>
```

```
<script>
window.onload = function()
{
    url = 'ajaxpost.php';
    args = 'url=http://www.weather.gov/xml/current_obs/PANC.rss'
    PostAjaxRequest('a', todiv, url, args)
}
function todiv()
{
    var rss = this.response.replace(/\</g, '&lt;')
    rss = rss.replace(/\>/g, '&gt;')
    rss = rss.replace(/\n/g, '<br />')
    HTML('a', rss)
}
</script>
```

提供给插件的 URL 是 PHP 脚本 ajaxpost.php，它与示例文件位于同一文件夹中。这是另一个简单的单行 PHP 脚本，长这样：

```
<?php if (isset($_POST['url'])) echo file_get_contents($_POST['url']); ?>
```

这与 ajaxget.php 脚本几乎相同，区别在于它处理 POST 请求。您可以将其复制到自己的服务器上，如果服务器支持 PHP，它应该可以正常工作。

此示例比前两个示例更有趣，因为它获取了 RSS 源。就 Ajax 而言，它与网页无异，但在检索后显示它会带来问题，因为它包含几个在 HTML 下不会显示的 XML 标签。

为纠正此问题，回调函数 `todiv()` 已被修改，以将所有 `<` 和 `>` 符号的出现替换为它们的 HTML 实体等效项 `&lt;` 和 `&gt;`，并将所有换行字符更改为 `<br />` 标签。

出于之前所述的原因，PHP 和示例应位于同一服务器的同一文件夹中，因此这里有一个可用于测试示例的 URL：

http://www.pluginjavascript.com/plug-ins/example87.htm

> **注意** 使用 XML 时，您可能希望解析树以仅提取想要的元素，但如果您仅获取文本或 HTML，则您拥有轻松进行各种 Ajax 调用并对其返回的数据做出适当处理所需的所有工具。

## 插件

```
function PostAjaxRequest(id, callback, url, args)
{
    var contenttype = 'application/x-www-form-urlencoded'
    var ajax = new CreateAjaxObject(id, callback)
    if (!ajax) return false

    ajax.open('POST', url, true)
    ajax.setRequestHeader('Content-type', contenttype)
    ajax.setRequestHeader('Content-length', args.length)
    ajax.setRequestHeader('Connection', 'close')
    ajax.send(args)
    return true
}
```

## FrameBust()

这是一个简单但始终有用的插件，用于检查它是否在框架内运行，如果是，则跳出框架，将当前页面放在其自身的父页面中。当您发现其他网站链接到您的页面，但将它们埋在 iframe 中以至于无法最佳显示时，这很有用。图 11-5 显示了一个网页嵌入在另一个网页中，并显示一个可选的确认对话框，提供跳出框架的选项。

## 关于插件

此插件可以关闭任何嵌入框架，使网页成为当前选项卡或窗口的父网页。它支持以下可选参数：

- **message** 如果此项有值，它将在确认对话框窗口中显示，为用户提供单击 OK 以关闭周围框架的选项。如果没有值，插件将自动且静默地关闭嵌入框架。

图 11-5
使用此插件，您可以将网页从嵌入框架中跳出。

![](img/faacab81da20861e0f8059a56e67dfa4_365_0.png)

## 变量、数组和函数

| top | 表示任何框架集中最外层的对象 |
|---|---|
| self | 表示当前文档的对象 |
| top.location | top 的属性，包含其文档的 URL |
| self.location.href | self.location 的属性，包含其 URL |
| confirm() | 用于提供是/否确认对话框的函数 |

## 工作原理

此插件要么通过将当前文档的 URL 设置为 top 对象的 URL 来使其成为顶层文档，要么显示一条消息（如果 message 参数有值），为用户提供跳出框架或保持现状的选择。

## 如何使用

要使用此插件，如果您不希望页面被嵌入框架，可以不带参数调用它；或者为确认对话框传递一条消息，响应为单击 OK 以跳出框架或单击 Cancel 以保持页面现状。以下是传递消息的示例：

```
<script>
FrameBust("This page has been loaded up within a surrounding frame.\n" +
"Please click [OK] if you would like to close the surrounding frame.")
</script>
```

您可以在消息中使用 \n 或其他转义字符来控制其显示方式。如果您不希望提供消息并希望所有页面都跳出框架，只需在调用 FrameBust() 时省略消息字符串即可。





## 插件

```javascript
function FrameBust(message)
{
if (top != self)
{
if (message)
{
if (confirm(message))
top.location.replace(self.location.href)
}
else top.location.replace(self.location.href)
}
}
```

## ProtectEmail()

如今，垃圾邮件泛滥成灾，形势比以往任何时候都更加严峻，因为发送垃圾邮件者可以利用庞大的被攻陷计算机僵尸网络，并使用自动化程序不断在网上搜寻可供收集的电子邮件地址。然而，电子邮件仍然至关重要，你通常需要在网站上醒目地显示你的电子邮件地址。

幸运的是，借助此插件，你可以以一种方式显示电子邮件地址，使用户能够点击或复制它，同时它又会对自动电子邮件收集程序进行混淆，如图 11-6 所示，其中的电子邮件地址既可复制又可点击，但实际上并未以完整形式出现在网页中。

### 关于插件

此插件以一种方式混淆电子邮件地址，使得垃圾邮件收集程序不太可能找到它。你可以传入任意数量的参数，因为你需要将电子邮件地址拆分为多个字符串，然后全部作为参数传递。

### 变量、数组和函数

| j | 用于遍历参数数组的局部变量 |
| a | 包含要显示的电子邮件地址的局部变量 |
| arguments | 包含传递给函数的所有参数的数组 |

图 11-6 使用此插件，使你的电子邮件地址可见但不可收集。

![](img/faacab81da20861e0f8059a56e67dfa4_366_0.png)

### 工作原理

这是一个简单的函数，它依赖于这样一个事实：发送给函数的所有参数都可以通过 arguments 数组访问。它所做的是使用 for() 循环将收到的所有参数重新拼接起来，以重建电子邮件地址，如下所示：

```javascript
var a = '';
for (var j=0 ; j < arguments.length ; ++j)
  a += arguments[j]
```

随后，变量 a 用于创建指向电子邮件地址的超链接，代码本身使用分段字符串来进一步混淆内容。然后返回结果，如下所示：

```javascript
return "<a hr" + "ef" + "=\"mai" + "lt" + "o:" + a + "\">" + a + "</a>"
```

### 使用方法

要使用此插件，请将你的电子邮件地址拆分为多个字符串，然后全部传递给插件。以下示例展示了如何为电子邮件地址 simon.jones@myserver.com 执行此操作。

```html
<h2>Please contact me at: <span id="email"></span></h2>
<script>
window.onload = function()
{
  Html('email', ProtectEmail('sim', 'on.j', 'ones',
    '@myserver', 'er.c', 'om'))
}
</script>
```

在希望显示电子邮件地址的位置，只需放置一个空的 span 并为其指定一个 ID。然后，你可以从 JavaScript 代码段中将电子邮件地址插入到 span 的 innerHTML 属性中。如果你确保电子邮件地址被完全拆分为各个部分，那么任何已知的自动收集程序不太可能将其提取出来用于发送垃圾邮件。

### 插件

```javascript
function ProtectEmail()
{
  var a = '';
  for (var j=0 ; j < arguments.length ; ++j)
    a += arguments[j]
  return "<a hr" + "ef" + "=\"mai" + "lt" + "o:" + a + "\">" + a + "</a>"
}
```

# 第 12 章

## 表单与验证

表单验证是你必须在 Web 服务器上执行的操作，以确保接收所需数据，并消除任何试图攻破你的服务器或其中数据的行为。不过，如果你也直接在浏览器中提供验证，对用户来说会非常有帮助。

例如，当用户正在填写表单时提供额外帮助会特别有用，这样如果表单在服务器端验证失败，就无需将其重新呈现给用户。此外，这还能减少带宽使用，并保持服务器上的最佳并发用户数量。

本章包含一些插件，用于为必须填写的空白表单字段提供额外提示；在用户输入的文本量超过预期量时，提供调整文本区域输入大小的功能；检查电子邮件地址和密码是否有效；清理用户输入字符串；以及检查信用卡号码校验和是否有效。

## FieldPrompt()

当表单字段未填写时，会有一大片未被使用的空白区域。借助此插件，你可以在字段中显示一条提示，该提示会在用户开始输入时立即消失。图 12-1 显示了两个使用此插件创建的包含提示的空输入字段，其方式类似于新的 HTML5 placeholder 功能。

### 关于插件

此插件接受一个表单输入对象，如果该对象为空，则显示你选择的提示。它需要以下参数：

- id：对象或对象 ID——不能是数组
- prompt：要显示的提示字符串
- inputcolor：用于显示用户输入的颜色
- promptcolor：显示字体的颜色
- promptstyle：用于提示的字体样式，例如 ‘italic’

![](img/faacab81da20861e0f8059a56e67dfa4_369_0.png)

### 变量、数组和函数

| FP_Empty | 当输入字段不包含任何输入时为 true 的 id 属性，否则为 false |
| value | 包含 id 内容的属性 |
| fontStyle | 包含字段字体样式的 id 样式属性 |
| color | 包含字段文本颜色的 id 样式属性 |
| FP_Off() | 当用户将光标移入字段时调用的子函数 |
| FP_On() | 当用户移出字段时调用的子函数 |

### 工作原理

此插件首先会为输入和提示的颜色及样式设置默认值（如果未传入任何值），如下所示：

```javascript
inputcolor = inputcolor ? inputcolor : '#000000';
promptcolor = promptcolor ? promptcolor : '#888888';
promptstyle = promptstyle ? promptstyle : 'italic';
```

接下来，如果字段为空，则调用 FP_On() 子函数来显示提供的提示，并将 id 的 onfocus 和 onblur 事件分别附加到 FP_Off() 和 FP_On() 子函数，以便根据用户是点击字段内部还是外部来切换提示的显示与隐藏：

```javascript
FP_On() {
O(id).onfocus = FP_Off
O(id).onblur = FP_On
}
```

### FP_Off() 子函数

当字段获得焦点时，会调用此函数。它首先检查 id 的 value 属性，看其是否包含提示字符串。如果包含，则需要移除提示，以便用户输入内容，如下所示：

```javascript
O(id).FP_Empty = true
O(id).value = ''
O(id).fontStyle = ''
O(id).color = inputcolor
```

在此，将 id 的 FP_Empty 属性设置为 true 以指示字段为空，将字段的值设置为空字符串，关闭任何字体样式，并将字段文本颜色设置为 inputcolor 参数的值：

如果字段不包含 prompt 中的值，则将 FP_Empty 属性设置为 false。

### FP_On() 子函数

只要字段中没有用户输入的值，此函数就会显示 prompt 中的值，它通过检查 id 的 value 属性来进行此检查。如果字段包含提示字符串，它还允许执行其中的代码。这样做的原因是，如果用户在显示提示时重新加载页面，则在该函数运行之前，value 属性已经设置为 prompt。以下是插入提示的代码：

```javascript
O(id).FP_Empty = true
O(id).value = prompt
O(id).fontStyle = promptstyle
O(id).color = promptcolor
```

在此，首先将 FP_Empty 属性设置为 true 以指示字段中没有用户输入的文本，将 value 赋值为 prompt 中的字符串，并设置提示的 fontStyle 和 color 属性。

但是，如果 value 属性确实包含用户输入的文本，则将 id 的 FP_Empty 属性设置为 false 以指示这一点。

### 使用方法

要使用此插件，请传递一个表单字段对象、一个提示字符串以及可选的颜色和样式参数。以下示例创建了两个字段，均显示不同的提示：

```html
<h2>Signup Form</h2>
<pre>
Name: <input id='name' type='text' size='50'/>
Email: <input id='email' type='text' size='50'/>
</pre>
<script>
window.onload = function()
{
    FieldPrompt('name', "Please enter your name",
    "#000000", "#444444", 'italic')
    FieldPrompt('email', "Please enter your email address",
    "#000000", "#444444", 'italic')
}
</script>
```

FieldPrompt() 的两次调用也可以使用插件的默认值，如下所示：

```javascript
FieldPrompt('name', "Please enter your name")
FieldPrompt('email', "Please enter your email address")
```

### 插件

```javascript
function FieldPrompt(id, prompt, inputcolor, promptcolor, promptstyle)
{
    inputcolor = inputcolor ? inputcolor : '#000000'
    promptcolor = promptcolor ? promptcolor : '#888888'
    promptstyle = promptstyle ? promptstyle : 'italic'

    FP_On()

    O(id).onfocus = FP_Off
    O(id).onblur = FP_On


```
function FP_Off()
{
    if (O(id).value == prompt)
    {
    O(id).FP_Empty = true
    O(id).value = ''
    S(id).fontStyle = ''
    S(id).color = inputcolor
    }
    else O(id).FP_Empty = false
    }
```

```
function FP_On()
{
    if (O(id).value == '' || O(id).value == prompt)
    {
    O(id).FP_Empty = true
    O(id).value = prompt
    S(id).fontStyle = promptstyle
    S(id).color = promptcolor
    }
    else O(id).FP_Empty = false
    }
```

## ResizeTextarea()

当你在表单中提供一个允许用户输入多行文本的textarea字段时，很难决定将其设置为多大合适。如果太小，用户在修改时需要来回滚动。另一方面，如果太大，则浪费空间且可能显得令人生畏，暗示需要输入大量文本。

该插件通过允许你指定textarea可根据输入文本量扩展或收缩的最小和最大垂直高度来提供解决方案。在图12-2中，显示了一个64列×3行的textarea，其中正在输入一些文本。

然后，在图12-3中，已输入总共8行文本，textarea已相应扩展。

### 关于插件

该插件根据textarea字段包含的文本量调整其高度，在你指定的范围内。它需要以下参数：

- id 一个对象、对象ID，或对象和/或对象ID的数组
- min 可选参数，指定id可缩减到的最小高度
- max 可选参数，指定id可扩展到的最大高度

图12-2
正在向表单textarea字段中输入一些文本。

![](img/faacab81da20861e0f8059a56e67dfa4_373_0.png)

### 变量、数组和函数

| j | 如果id是数组，用于遍历id的局部变量 |
|---|---|
| onmouseup | id的事件，在鼠标单击后调用子函数 |
| onkeyup | id的事件，在按键后调用子函数 |
| scrollHeight | id的属性，包含其总高度（像素） |
| clientHeight | id的属性，包含其可见高度（像素） |
| rows | id的属性，包含其行数 |
| DoResizeTextarea() | 用于调整id高度的子函数 |

图12-3
输入几行更多文本后，textarea相应扩展。

![](img/faacab81da20861e0f8059a56e67dfa4_373_1.png)

### 工作原理

如果id是数组，该插件首先通过递归调用自身，将每个元素单独传递进行处理，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ResizeTextarea(id[j], min, max)
        return
}
```

接下来，如果未传递min或max的值，则分别将其赋予默认值0和100行：

```
min = min ? min : 0
max = max ? max : 100
```

最后，在设置部分，id的onmouseup和onkeyup事件被分配给DoResizeTextarea()子函数：

```
O(id).onmouseup = DoResizeTextarea
O(id).onkeyup = DoResizeTextarea
```

### DoResizeTextarea()子函数

该函数仅包含两个while()循环。第一个循环持续增加id的行数，直到textarea中的文本完全可见，或达到参数max中指定的最大行数：

```
while (O(id).scrollHeight > O(id).clientHeight && O(id).rows < max)
    ++O(id).rows
```

第二个while()循环执行相反操作，减小textarea的高度，使其仅与其包含的文本一样大，或直到达到参数min中提供的最小高度：

```
while (O(id).scrollHeight < O(id).clientHeight && O(id).rows > min)
    --O(id).rows
```

**注意** 虽然自动扩展和缩小textarea在大多数主流浏览器上似乎工作正常，但一旦Firefox中的clientHeight属性被增加，如果删除文本，它似乎无法再减小回来，因此textarea不会收缩。如果你能想出一种方法，使Firefox能够根据其中的文本既减小又增大textarea，请通过网站告知我。

### 如何使用

要使用此插件，请先将textarea设置为所需的宽度和高度，然后将其连同可选的最小和最大高度一起传递给插件。本示例展示了如何操作：

```
<h3>Please enter a short bio</h3>
<textarea id='ta' rows='3' cols='64'></textarea>

<script>
window.onload = function()
{
    ResizeTextarea('ta', 3, 8)
}
</script>
```

在此示例中，传递了最小高度3行和最大高度8行。但是，你可以省略其中一个或两个参数，在这种情况下，将使用最小值0和最大值10。

### 插件

```
function ResizeTextarea(id, min, max)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            ResizeTextarea(id[j], min, max)
    }
    return

    min = min ? min : 0
    max = max ? max : 10

    O(id).onmouseup = DoResizeTextarea
    O(id).onkeyup = DoResizeTextarea

    function DoResizeTextarea()
    {
        while (O(id).scrollHeight > O(id).clientHeight && O(id).rows < max)
            ++O(id).rows

        while (O(id).scrollHeight < O(id).clientHeight && O(id).rows > min)
            --O(id).rows
    }
}
```

## ValidateEmail()

使用此插件，你可以对提供的电子邮件地址进行快速测试，以确定其结构是否合法。这样可以过滤掉拼写错误，以及那些只是随便输入看看会发生什么的人。图12-4显示了测试虚构电子邮件地址bill@gates.com的结果，由于其格式正确，验证通过。

图12-4
该插件测试电子邮件地址是否有效。

![](img/faacab81da20861e0f8059a56e67dfa4_376_0.png)

### 关于插件

该插件检查电子邮件地址是否结构正确且格式有效。它需要以下参数：

- email 包含要验证的电子邮件地址的字符串

### 变量、数组和函数

| 变量 | 描述 |
| :--- | :--- |
| at | 包含email中@符号位置的局部变量 |
| left | 包含email中@符号之前部分的局部变量 |
| right | 包含email中@符号之后部分的局部变量 |
| ilen | 包含left长度的局部变量 |
| rlen | 包含right长度的局部变量 |
| test() | 用于在字符串中测试匹配项的函数 |
| indexOf() | 用于在另一个字符串中定位第一个出现位置的函数 |

### 工作原理

该函数测试提供的字符串的各个方面，以检查其是否符合电子邮件地址的正确标准。它首先使用indexOf()调用检查字符串中是否有@符号：

```
var at = email.indexOf('@')
```

然后，如果没有@符号，或参数包含非单词字符（a-z、A-Z、0-9）、连字符、句点、下划线_或加号+之外的字符，则插件返回false，因为已确定电子邮件地址无效，如下所示：

```
if (at == -1 || /[^\w\-\.\_\\+]/.test(email)) return false
```

接下来，将@符号两侧的字符串分别赋给变量left和right，然后将ilen和rlen设置为各自的长度，如下所示：

```
var left = email.substr(0, at)
var right = email.substr(at + 1)
var ilen = left.length
var rlen = right.length
```

使用这些值，如果left小于1或大于64个字符，或right小于4或大于254个字符，或@符号后没有句点，则电子邮件地址无效，因此插件返回false：

```
if (ilen < 1 || ilen > 64 || rlen < 4 || rlen > 254 ||
right.indexOf('.') == -1) return false
```

经过所有这些测试后，电子邮件地址的格式似乎有效，因此返回该值：

```
return true
```

**注意** 有效的电子邮件地址应采用1-64个字符@4-255个字符的形式。它可以包含字母a-z或A-Z、数字0-9以及连字符、句点、下划线和加号字符。不推荐使用其他字符，即使某些字符似乎受支持，因为它们可能与用于处理电子邮件的shell脚本或其他程序冲突。如果需要支持其他字符，请将它们放入插件第二行传递给test()函数的正则表达式中。此外，@符号后应始终有一个句点，以区分域名和顶级域扩展名。

### 如何使用

要使用此插件，请传递一个包含电子邮件地址的字符串，它将根据电子邮件地址是否有效返回true或false。以下示例允许你通过输入不同的电子邮件地址来测试插件：

```
Email: <input id='email' type='text' name='email' />
<button id='button'>Submit</button>
<script>
window.onload = function()
{
    O('button').onclick = function()
    {
        if (ValidateEmail(O('email').value)) alert("That address is valid")
        else alert("That email address is invalid")
    }
}
</script>
```

HTML部分创建一个输入字段，然后在其后放置一个按钮。<script>部分随后通过按钮的onclick事件将一个匿名内联函数附加到按钮上，每次单击时都会验证电子邮件地址。

### 插件

```
function ValidateEmail(email)
{
    var at = email.indexOf('@')
```



```
if (at == -1 || /[^w\-\.]\@w\-\./test(email)) return false

var left = email.substr(0, at)
var right = email.substr(at + 1)
var llen = left.length
var rlen = right.length

if (llen < 1 || llen > 64 || rlen < 4 || rlen > 254 ||
right.indexOf(".") == -1) return false

return true
}
```

## ValidatePassword()

为了帮助用户选择更安全的密码，您可能希望要求密码符合特定格式，例如同时包含大写和小写字符，以及数字和标点符号。使用此插件，您可以选择其中任何或全部条件，插件将根据用户是否满足您的要求返回 true 或 false。在图 12-5 中，已输入的密码尚未通过验证。

## 关于插件

此插件接受一个密码字符串，然后根据其是否满足作为参数传递的条件返回 `true` 或 `false`。它需要以下参数：

- **pass** 要验证的密码
- **min** 最小密码长度
- **max** 最大密码长度
- **upper** 如果为 true 或 1，`pass` 中必须至少包含一个大写字符
- **lower** 如果为 true 或 1，`pass` 中必须至少包含一个小写字符
- **dig** 如果为 true 或 1，`pass` 中必须至少包含一个数字
- **punct** 如果为 true 或 1，`pass` 中必须至少包含一个非字母数字字符

图 12-5 使用此插件确保用户输入强密码。

![](img/faacab81da20861e0f8059a56e67dfa4_378_0.png)

## 变量、数组和函数

| len | 包含 pass 长度的局部变量 |
| --- | --- |
| valid | 如果 pass 验证通过则为 true 的局部变量，否则为 false |
| test() | 用于在字符串中测试匹配项的函数 |

## 工作原理

此插件首先将密码长度赋值给 len，并将 valid 初始化为 true，如果通过有效性测试，它将保留该值：

```
var len = pass.length
var valid = true
```

接下来，将检查 pass 以确保其长度在 min 和 max 参数要求的范围内，如果不在范围内，则将 valid 赋值为 false：

```
if (len < min || len > max) valid = false
```

以下四项测试仅在其依赖的参数为 true 或值为 1 时执行。例如，如果参数 upper 为 true 或 1，且 pass 中不包含至少一个大写字母，则以下语句返回 false：

```
else if (upper && !/[A-Z]/.test(pass)) valid = false
```

以下三条语句对小写字母、数字和标点符号（非字母数字字符）执行相同的操作：

```
else if (lower && !/[a-z]/.test(pass)) valid = false
else if (dig && !/[0-9]/.test(pass)) valid = false
else if (punc && !/[^a-zA-Z0-9]/.test(pass)) valid = false
```

如果 pass 通过所有这些测试，则 valid 将保留其初始值 true 并返回；否则，某项测试会将 valid 设置为 false，并返回该值：

```
return valid
```

## 使用方法

要使用此插件，请传入一个密码字符串以及密码满足安全要求所需的参数。以下示例使用插件支持的最严格策略，即密码必须至少包含一个大写字母、一个小写字母、一个数字和一个标点符号。它还要求密码长度至少为 8 个字符（但不超过 16 个）：

```
Password: <input id='pass' type='password' name='pass' />
<button id='button'>Submit</button>
<script>
```

```
window.onload = function()
{
O("button").onclick = function()
{
if (ValidatePassword(O("pass").value, 8, 16, 1, 1, 1))
alert("That password is valid")
else alert("That password is invalid")
}
}
</script>
```

## 插件

```
function ValidatePassword(pass, min, max, upper, lower, dig, punct)
{
var len = pass.length
var valid = true
if (len < min || len > max) valid = false
else if (upper && !/[A-Z]/.test(pass)) valid = false
else if (lower && !/[a-z]/.test(pass)) valid = false
else if (dig && !/[0-9]/.test(pass)) valid = false
else if (punct && !/[^a-zA-Z0-9]/.test(pass)) valid = false
return valid
}
```

## CleanupString()

此插件提供多种常用的字符串操作函数。例如，您是否讨厌在 Web 表单中输入信用卡号或电话号码，却被告知不允许使用空格并必须重新输入？如果您的内容管理系统也不喜欢空格，此插件可以在数据到达服务器之前将其删除。它还可以删除所有数字、文本或标点符号，在小写和大写文本之间转换（反之亦然），甚至将所有多个空格的组合更改为单个空格。图 12-6 显示了在 Web 表单中输入包含空格的信用卡号。

![](img/faacab81da20861e0f8059a56e67dfa4_380_0.png)

图 12-7 显示了用户单击提交按钮后的输入——所有空格现在都已删除，只剩下卡号。

## 关于插件

此插件接受一个字符串，并可对其执行一个或多个操作。它需要以下参数：

- string 要清理的字符串
- allspaces 如果为 true 或 1，则删除 string 中的所有空格
- alldigs 如果为 true 或 1，则删除 string 中的所有数字
- alltext 如果为 true 或 1，则删除 string 中的所有文本
- allpunct 如果为 true 或 1，则删除 string 中的所有标点符号
- uptolow 如果为 true 或 1，则将 string 中的所有大写字符转换为小写
- lowtoup 如果为 true 或 1，则将 string 中的所有小写字符转换为大写
- spacestosingle 如果为 true 或 1，则将 string 中的所有多个空格组合减少为单个空格

## 变量、数组和函数

| replace() | 用于在字符串中将一个值替换为另一个值的函数 |
| --- | --- |

## 工作原理

此插件会依次处理提供的每个参数。如果参数的值为 true 或 1，则会在字符串上执行匹配的 replace() 函数。例如，当 allspaces 参数为 1 或 true 时，以下语句会从 string 中删除所有空格：

```
if (allspaces) string = string.replace(/\\s/g, '')
```

其余语句非常相似，仅在用于测试的正则表达式上有所不同。

**图 12-7**
此插件已自动删除空格。

![](img/faacab81da20861e0f8059a56e67dfa4_381_0.png)

## 使用方法

要使用此插件，请传入一个字符串以及对字符串进行所需更改所需的参数。然后将返回修改后的字符串。以下示例通过删除信用卡号中的所有空格、文本和标点符号来清理它：

```
Credit Card Number:
<input id="ccnum" type="text" name="ccnum" size="24" />
<button id="button">Submit</button>
<script>
window.onload = function()
{
    $('button').onclick = function()
    {
        $('ccnum').value =
        CleanupString($('ccnum').value , 1 , 0 , 1, 1, 0, 0, 0)
    }
}
</script>
```

要在 Web 表单中使用此功能，可以将此示例中使用的 onclick 事件更改为表单的 onsubmit 事件。如果这样做，请确保在插件执行完毕后，事件指向的函数返回 true，因为任何其他值都可能取消表单提交，而返回值 false 肯定会取消提交。

## 插件

```
function CleanupString(string, allspaces, alldigs, alltext, allpunct,
    uptolow, lowtoup, spacestosingle)
{
    if (allspaces)    string = string.replace(/[\s]/g, '')
    if (alldigs)      string = string.replace(/[\d]/g, '')
    if (alltext)      string = string.replace(/[a-zA-Z]/g, '')
    if (allpunct)     string = string.replace(/[^a-zA-Z0-9]/g, '')
    if (uptolow)      string = string.toLowerCase()
    if (lowtoup)      string = string.toUpperCase()
    if (spacestosingle) string = string.replace(/[\s]/g, ' ')

    return string
}
```

## ValidateCreditCard()

使用此插件，您可以检查用户提供的信用卡号是否至少格式正确并具有正确的校验和，然后再将其提交给卡处理公司。图 12-8 显示了一组未通过验证的虚构信用卡详细信息。





图 12-8 检查信用卡详细信息是否符合基本要求

![](img/faacab81da20861e0f8059a56e67dfa4_383_0.png)

## 关于插件

该插件获取信用卡详细信息，并根据卡片是否通过校验和日期验证返回 true 或 false。它需要以下参数：

- number 信用卡号
- month 卡片的到期月份
- year 卡片的到期年份

### 变量、数组和函数

| left | 包含 number 前 4 位数字的局部变量 |
|---|---|
| cclen | 包含 number 中数字位数的局部变量 |
| chkSum | 包含卡片校验和的局部变量 |
| date | 局部日期对象 |
| substr() | 返回字符串一部分的函数 |
| getTime() | 获取当前时间和日期的函数 |
| getFullYear() | 获取以 4 位数字表示的年份的函数 |
| getMonth() | 获取月份的函数 |

### 工作原理

该函数首先通过向三个参数添加空字符串来确保它们都是字符串，如下所示：

```
number += '';
month += '';
year += '';
```

接下来，每个参数都会通过 CleanupString() 插件进行处理，以确保它们符合所需格式：

```
number = CleanupString(number, true, false, true, true)
month = CleanupString(month, true, false, true, true)
year = CleanupString(year, true, false, true, true)
```

之后，变量 left 被赋值为 number 的前 4 位数字，cclen 设置为卡号长度，chksum 初始化为 0：

```
var left   = number.substr(0, 4)
var cclen  = number.length
var chksum = 0
```

接下来，多个 if() ... else if() 语句检查 left 是否包含与已知信用卡品牌匹配的有效序列，如果匹配，还会检查 ccLen 中的卡号长度是否适用于该卡类型。如果 left 不匹配已知卡片，或匹配但 ccLen 长度不正确，则插件返回 false 以指示卡片未通过验证。

如果这些初始测试通过，则将使用 IBM 科学家 Hans Peter Luhn 发明的算法计算卡片的校验和（有关详细信息，请参阅 [Luhn 算法](en.wikipedia.org/wiki/Luhn_algorithm)），如下所示：

```
for (var j = 1 - (cclen & 2) ; j < cclen ; j += 2)
    if (j < cclen) chksum += number[j] * 1

for (j = cclen & 2 ; j < cclen ; j += 2)
{
    if (j < cclen)
    {
        d = number[j] * 2
        chksum += d < 10 ? d : d - 9
    }
}
```

```
if (chksum % 10 != 0) return false
```

最后，将查找日期并将其与提供给插件的值进行比较，因此即使卡片至此已验证，如果卡片已过期，插件仍将返回 false：

```
var date = new Date()
date.setTime(date.getTime())
if (year.length == 4) year = year.substr(2, 2)

if (year > 50)            return false
else if (year < (date.getFullYear() - 2000)) return false
else if ((date.getMonth() + 1) > month) return false
else                      return true
```

## 如何使用

要使用此插件，请传入卡号、到期日期和月份，它将返回 true 或 false。当然，此算法仅测试卡片是否满足某些要求，而不测试用户是否输入了真实卡片、卡片是否已被撤销或是否超出了用户的信用额度等等。该插件的主要目的是捕捉输入错误以及人们输入随机数据以查看会发生什么情况。

此示例展示了如何使用该插件：

```html
<h3>Your credit card details:</h3>
<font face="Courier New">
Card Number: <input id='ccnum' type='text' name='n' size='24' /><br />
Expires: Month <input id='cmonth' type='text' name='t' size='2' />
Year <input id='ccyear' type='text' name='y' size='4' /><br />
<button id='button'>Submit Credit Card</button>
</script>
```

```javascript
<script>
window.onload = function()
{
   O('button').onclick = function()
   {
       if (ValidateCreditCard(O('ccnum').value,
           O('cmonth').value, O('ccyear').value))
           alert("That card validated successfully")
       else alert("That card did not validate")
   }
}
</script>
```

将插件与您自己的代码集成时，您可能希望将示例中使用的 onclick 事件附件替换为附加到表单 onsubmit 事件的函数。另外，请确保在执行此操作时，如果卡片验证通过，您的函数返回 true 以允许表单提交完成；如果卡片未验证，则返回 false（可能伴随显示错误消息），以阻止表单提交。

> *注意* 目前仅支持到 2050 年的年份，以便将卡片日期基于 1950 年至 2050 年之间。如果您正在阅读一本翻阅过多的此书副本，并且世纪中叶即将来临，且 JavaScript 仍在使用，那么，您可能希望将倒数第四行中的值 50 增加到比当前年份早几年的更高值。

### 插件

```javascript
function ValidateCreditCard(number, month, year)
{
    number += ''
    month  += ''
    year   += ''
    number = CleanupString(number, true, false, true, true)
    month  = CleanupString(month,  true, false, true, true)
    year = CleanupString(year, true, false, true, true)
    var left = number.substr(0, 4)
    var cclen = number.length
    var chksum = 0
    if (left > 3000 && left <= 3059 ||
        left >= 3600 && left <= 3699 ||
        left >= 3800 && left <= 3889)
    { // Diners Club
        if (cclen != 14) return false
    }
    else if (left >= 3088 && left <= 3094 ||
        left >= 3096 && left <= 3102 ||
        left >= 3112 && left <= 3120 ||
        left >= 3158 && left <= 3159 ||
        left >= 3337 && left <= 3349 ||
        left >= 3528 && left <= 3589)
    { // JCB
        if (cclen != 16) return false
    }
    else if (left > 3400 && left <= 3499 ||
        left >= 3700 && left <= 3799)
    { // American Express
        if (cclen != 15) return false
    }
    else if (left > 3890 && left <= 3899)
    { // Carte Blanche
        if (cclen != 14) return false
    }
    else if (left > 4000 && left <= 4999)
    { // Visa
        if (cclen != 13 && cclen != 16) return false
    }
    else if (left > 5100 && left <= 5599)
    { // MasterCard
        if (cclen != 16) return false
    }
    else if (left == 5610)
    { // Australian BankCard
        if (cclen != 16) return false
    }
    else if (left == 6011)
    { // Discover
        if (cclen != 16) return false
    }
    else return false // Unrecognized Card

    for (var j = 1 - (chksum % 2) ; j < cclen ; j += 2)
        if (j < cclen) chksum += number[j] * 1

    for (j = cclen % 2 ; j < cclen ; j += 2)
    {
        if (j < cclen)
        {
            d = number[j] * 2
            chksum += d < 10 ? d : d - 9
        }
    }

    if (chksum % 10 != 0) return false
    var date = new Date()
    date.setTime(date.getTime())
    if (year.length == 4) year = year.substr(2, 2)

    if (year > 50) return false
    else if (year < (date.getFullYear() - 2000)) return false
    else if ((date.getMonth() + 1) > month) return false
    else
        return true
}
```

# 第 13 章

## 常见问题解决方案

有一些插件不太适合放入之前的任何章节，因此我将它们放在这里。它们提供的功能包括：每年保持版权声明为最新；一种不那么侵入性的浏览器内警告窗口，不会阻止您访问当前文档的其余部分；为任何对象提供工具提示的函数；为鼠标指针添加光标拖迹的功能；以及使网页支持触控以用于平板电脑和其他触控设备的方法。

## RollingCopyright()

这个简单的插件值得在任何包含版权声明的页面上使用，因为无论您上次更新页面是多少年前，它都将始终显示当前年份，如图 13-1 的屏幕截图所示。

### 关于插件

该插件获取版权开始的起始年份，并使用该年份和当前年份返回版权字符串。它需要以下参数：

- start 起始年份，为四位数字

### 变量、数组和函数

| date | 局部日期对象 |
|---|---|
| Date() | 返回新日期对象的函数 |
| getFullYear() | 返回四位数字年份的函数 |

### 工作原理

该插件创建一个新日期对象，并将其赋值为以四位数字表示的当前年份，如下所示：

```
var date = new Date()
date = date.getFullYear()
```

图 13-1 使用此插件使您的版权声明保持最新。

![](img/faacab81da20861e0f8059a56e67dfa4_389_0.png)





然后，两个日期前面会加上版权符号并返回：

```
return '&copy; ' + start + "- " + date
```

## 如何使用

要使用此插件，请将版权的起始年份传递给它，然后将其返回的字符串分配给文档中的一个元素，如下例所示：

```
<span id='copyright'></span>
<script>
window.onload = function()
{
Html('copy', InsVars("This website is #1 MyWebProperties Inc",
RollingCopyright(2005)))
}
</script>
```

HTML 部分创建一个用于显示版权消息的 span，然后 <script> 部分使用 InsVars( ) 插件将调用 RollingCopyright( ) 的结果插入到一个句子中，然后将其分配给 span 的 innerHTML 属性。

## 插件

```
function RollingCopyright(start)
{
var date = new Date()
date = date.getFullYear()
return '&copy; ' + start + "- " + date
}
```

## Alert()

内置的 JavaScript alert( ) 函数非常适合用于调试或向用户发出重要提醒。但是，该函数是一个模态对话框，这意味着它会接管浏览器，阻止访问除警告窗口之外的浏览器中的任何内容。更糟糕的是，如果网页在循环中调用 alert( )，它将实际上将你锁定在浏览器之外，甚至阻止你关闭它。

此插件为该函数提供了一个方便的替代品，它更加用户友好，因为它不是模态的，并且在显示时浏览器的所有其他部分都保持可访问。

图 13-2
标准 Internet Explorer 警告消息

![](img/faacab81da20861e0f8059a56e67dfa4_391_0.png)

显示。它还具有智能滚动功能；与普通 alert() 窗口不同，后者会根据消息大小不断变大，此插件会提供滚动条，因此始终保持相同的大小。图 13-2 显示了一个标准的 alert() 对话框。

图 13-3 显示了使用此插件显示与图 13-2 相同消息的示例。它与 Internet Explorer 警告窗口非常相似，但也使用了与 Firefox 和其他 Web 浏览器使用的样式相似的一些样式，因此在所有主要浏览器上都应该显示良好。

## 关于插件

此插件接受一条消息并在浏览器内的警告对话框中显示它。它需要以下参数：

- value 要显示的字符串、值或表达式

图 13-3
由 Alert() 插件显示的消息

![](img/faacab81da20861e0f8059a56e67dfa4_391_1.png)

## 变量、数组和函数

| div | 包含两个主 div ID 的局部数组 |
| --- | --- |
| newdiv | 用于创建新 div 的局部对象 |
| warn | 包含警告三角形 HTML 的局部变量 |
| ok | 包含确定按钮 HTML 的局部变量 |
| mess | 包含消息 HTML 的局部变量 |
| html | 包含警告内容 HTML 的局部变量 |
| ALERT_DIV & SHADOW_DIV & ALERT_TITLE & ALERT_MESSAGE & ALERT_OK | 此插件创建的各种元素的 ID |
| innerHTML | 各种对象包含其 HTML 的属性 |
| backgroundColor | 各种对象包含其背景颜色的属性 |
| fontFamily | 各种对象包含其字体的属性 |
| fontSize | 各种对象包含其字体大小的属性 |
| padding | 消息区域包含其填充的属性 |
| paddingTop | 标题区域包含其顶部填充的属性 |
| textAlign | 标题包含其文本对齐方式的属性 |
| overflow | 消息区域包含其溢出设置的属性 |
| border | 主 div 包含其边框设置的属性 |
| onclick | 附加到 AlertHide() 的确定按钮事件 |
| AlertHide() | 隐藏警告的子函数 |
| Position() | 用于设置对象样式 position 属性的插件 |
| Resize() | 用于调整对象大小的插件 |
| Center() | 用于在垂直和水平方向上居中对象的插件 |
| GoTo() | 用于将对象移动到新位置的插件 |
| Opacity() | 用于设置对象不透明度的插件 |
| visible() | 用于使对象可见的插件 |
| Invisible() | 用于使对象不可见的插件 |
| createElement() | 用于创建新 HTML 元素的函数 |
| setAttribute() | 用于设置 HTML 元素属性的函数 |
| appendChild() | 用于将子对象追加到元素的函数 |

## 工作原理

此插件首先创建其使用的两个主 div 的数组，然后创建四个字符串来保存警告三角形 HTML、确定按钮、警告消息本身，以及将包含警告标题和消息 HTML 的两个新子 div：

```
var divs = Array('ALERT_DIV', 'SHADOW_DIV');
var warn = "<font color=red size=6 style='vertical-align:middle;'>" +
"&#916;</font>&nbsp;";
var ok = "<center><input id='ALERT_OK' type='submit' /></center>"
var mess = warn + value + '<br /><br />' + ok
var html = '<div id="ALERT_TITLE"></div><div>' +
'<div id="ALERT_MESSAGE"></div>'
```

接下来，如果 ID 为 'ALERT_DIV' 的对象不存在，则表示这是插件第一次被调用，因此会创建两个主 div，如下所示：

```
var newdiv = document.createElement('div')
newdiv.setAttribute('id', 'SHADOW_DIV')
document.body.appendChild(newdiv)
newdiv = document.createElement('div')
newdiv.setAttribute('id', 'ALERT_DIV')
document.body.appendChild(newdiv)
```

这些语句创建 ID 为 'ALERT_DIV' 和 'SHADOW_DIV' 的新 div，并将它们附加到文档主体。然后将 div 从其在 HTML 中的位置释放，调整大小并居中，并且阴影 div 的不透明度设置为 50%，如下所示：

- Position('divs', ABS)
- Resize('ALERT_DIV', 350, 140)
- Resize('SHADOW_DIV', 354, 146)
- Center('ALERT_DIV')
- GoTo('SHADOW_DIV', X('ALERT_DIV') + 4, Y('ALERT_DIV') + 6)
- Opacity('SHADOW_DIV', 50)

接下来，通过调用子函数 AlertHide() 隐藏 div，并将主 div 的 innerHTML 属性赋值为 html，后者包含用于创建两个子 div 的 HTML，然后对这两个子 div 进行大小调整：

```
AlertHide()
Html('ALERT_DIV', html)
Resize('ALERT_TITLE', 350, 22)
Resize('ALERT_MESSAGE', 330, 98)
```

之后，设置了一些样式元素，并为标题和消息 div 分配 innerHTML，如下所示：

```
Html('ALERT_TITLE', 'Message from the webpage')
Html('ALERT_MESSAGE', mess)
S('ALERT_TITLE').backgroundColor = '#acc5e0'
S('ALERT_TITLE').fontFamily = 'Arial'
S('ALERT_TITLE').paddingTop = '2px'
S('ALERT_TITLE').textAlign = 'center'
S('ALERT_TITLE').fontSize = '14px'
S('ALERT_MESSAGE').innerHTML = mess
S('ALERT_MESSAGE').fontFamily = 'Arial'
S('ALERT_MESSAGE').fontSize = '12px'
S('ALERT_MESSAGE').padding = '10px'
S('ALERT_MESSAGE').overflow = 'auto'
S('ALERT_DIV').backgroundColor = '#f0f0f0'
$('ALERT_DIV').border = 'solid #444444 1px';
$('SHADOW_DIV').backgroundColor = '#444444';
$('ALERT_OK').value = 'OK';
```

这些语句为元素设置了正确的颜色、字体、对齐方式、填充和边框，并且消息警告的 overflow 属性设置为 'auto'，以便在需要滚动内容时，较大的消息会添加滚动条。

最后，将确定按钮的 onclick 事件附加到 AlertHide() 子函数，并使 div 可见，如下所示：

```
$('ALERT_OK').onclick = AlertHide
Visible(divs)
```

插件以 AlertHide() 子函数结束，该函数在单击确定按钮时被调用：

```
function AlertHide()
{
Invisible(divs)
}
```

## 如何使用

使用此插件的方式与内置 alert() 函数相同：只需传递要显示的值或表达式，如下所示：

```
Alert("You must log-in before you can use this website")
```

或者，这是一个结合字符串和表达式的示例：

```
Alert("The product of 6 and 7 is " + 6 * 7)
```

此插件的最大优点之一是，您可以使用它来实时观察值的变化，而不必像使用标准 alert() 函数那样在每条警告消息后单击确定。这是一个您可以尝试的示例，它会创建重复中断来调用插件并显示当前鼠标坐标，这些坐标会随鼠标移动而变化：

```
window.onload = function()
{
setInterval(mousecoords, INTERVAL)
function mousecoords()
{
Alert("Mouse X = " + MOUSE_X + " | Mouse Y = " + MOUSE_Y)
}
}
```

在这个特定示例中，由于 Alert() 调用会连续重复，如果您单击确定按钮来关闭消息，则不会发生任何事情，因为另一个 Alert() 调用正在


在 INTERVAL 毫秒后执行。如果您想通过单次调用测试插件，可以尝试类似这样的命令：

Alert("This is a test alert message")

**注意** 不要混淆这两个函数，因为它们使用相同的字母。原始 JavaScript 函数以小写字母 'a' 开头，名为 alert()，而新插件以大写字母 'A' 开头，名为 Alert()。

## 插件

```
function Alert(value)
{
  var divs = Array('ALERT_DIV', 'SHADOW_DIV')
  var warn = "<font color=red size=6 style='vertical-align:middle;'>*" +
    "&#9616;/font>&nbsp;"
  var ok = "<center><input id='ALERT_OK' type='submit' /></center>"
  var mess = warn + value + '<br /><br />' + ok
  var html = '<div id="ALERT_TITLE"></div><div>' +
    '<div id="ALERT_MESSAGE"></div><div>' +
    '<div id="ALERT_MESSAGE"></div><div>'

if (!('ALERT_DIV'))
{
  var newdiv = document.createElement('div')
  newdiv.setAttribute('id', 'SHADOW_DIV')
  document.body.appendChild(newdiv)
  newdiv = document.createElement('div')
  newdiv.setAttribute('id', 'ALERT_DIV')
  document.body.appendChild(newdiv)
}
Position(divs, ABS)
Resize('ALERT_DIV', 350, 140)
Resize('SHADOW_DIV', 354, 146)
Center('ALERT_DIV')
Center('SHADOW_DIV', X('ALERT_DIV') + 4, Y('ALERT_DIV') + 6)
Opacity('SHADOW_DIV', 50)
}
```

```
AlertHide()
Html('ALERT_DIV', html)
Resize('ALERT_TITLE', 350, 22)
Resize('ALERT_MESSAGE', 330, 98)
Html('ALERT_TITLE', 'Message from the webpage')
Html('ALERT_MESSAGE', mess)
S('ALERT_TITLE').backgroundColor = '#acc5e0'
S('ALERT_TITLE').fontFamily = 'Arial'
S('ALERT_TITLE').paddingTop = '2px'
S('ALERT_TITLE').textAlign = 'center'
S('ALERT_TITLE').fontSize = '14px'
S('ALERT_MESSAGE').fontFamily = 'Arial';
S('ALERT_MESSAGE').fontSize = '12px';
S('ALERT_MESSAGE').padding = '10px';
S('ALERT_MESSAGE').overflow = 'hidden';
S('ALERT_MESSAGE').backgroundColor = '#f0f0f0';
S('ALERT_DIV').border = 'solid';
S('ALERT_DIV').backgroundColor = '#000000';
S('SHADOW_DIV').backgroundColor = '#444444';
O('ALERT_OK').value = 'OK';
O('ALERT_OK').onclick = AlertHide;

Visible(divs)
```

```
function AlertHide()
{
    Invisible(divs)
}
```

## ReplaceAlert()

如果您喜欢 alert() 插件，可以使用此插件将默认的 JavaScript alert() 替换为它，并始终使用它。图 13-4 显示正在调用 alert() 函数以显示鼠标的当前坐标，但实际上，Alert() 插件正在处理消息显示，因为它已替换了默认函数。

### 关于插件

这可能是本书中最短的插件，它不需要任何参数即可将 alert() 的默认操作更改为使用新的 Alert() 插件。

图 13-4 使用此插件，对 alert() 的所有调用都将使用新的 Alert() 插件。

![](img/faacab81da20861e0f8059a56e67dfa4_396_0.png)

### 变量、数组和函数

| 名称 | 说明 |
|---|---|
| alert | window 对象的属性，指定用于处理警报的代码 |

### 工作原理

此插件仅将 Alert() 插件附加到 window 对象的 alert 事件上，如下所示：

```
window.alert = Alert
```

### 使用方法

要使用新的 Alert() 插件替换默认的 JavaScript alert() 函数，只需调用 ReplaceAlert()。以下示例修改自前一个插件中使用的示例，该示例调用默认的 alert() 函数，而该函数已被改为使用新的 Alert() 插件：

```
window.onload = function()
{
 ReplaceAlert();
 setInterval(mousecoords, INTERVAL)
 function mousecoords()
 {
 alert("Mouse X = " + MOUSE_X + " | Mouse Y = " + MOUSE_Y)
 }
 }
```

### 插件

```
function ReplaceAlert()
{
 window.alert = Alert
 }
```

## ToolTip()

使用此插件，您可以在一段时间内将淡入淡出的工具提示添加到任何对象，并提供一系列完全可配置的显示选项。图 13-5 显示一个已附加到网页主页链接的工具提示。

### 关于插件

当鼠标移过附加对象时，此插件会显示一个工具提示。它需要以下参数：

- **id** 对象或对象 ID——这不能是数组
- **tip** 要显示的提示消息，可能包含 HTML
- **font** 要使用的字体

图 13-5 使用此插件将平滑淡入淡出的工具提示附加到对象。

![](img/faacab81da20861e0f8059a56e67dfa4_398_0.png)

- size 要使用的字体大小
- textc 要使用的文本颜色
- backc 要使用的背景颜色
- bordc 要使用的边框颜色
- bstyle 要使用的边框样式
- bwidth 要使用的边框宽度，以像素为单位
- msecs 每次淡出或淡入应花费的时间，以毫秒为单位
- timeout 工具提示自动淡出前的时间，以毫秒为单位；如果为 0 或未传递，则工具提示不会自动淡出

### 变量、数组和函数

| 名称 | 说明 |
|---|---|
| tt | 局部变量，包含字符串 "TT_" 与 id 的 ID 名称连接而成 |
| newdiv | 包含新 div 对象的局部变量 |
| MOUSE_X | 包含鼠标光标当前水平位置的全局变量 |
| MOUSE_Y | 包含鼠标光标当前垂直位置的全局变量 |
| ZINDEX | 包含迄今使用的最高 zIndex 值的全局变量 |
| Hidden | 新 div 的属性：当工具提示隐藏时为 true，否则为 false |
| IID | 新 div 的属性，用于取消可能已使用 setTimeout() 设置的任何挂起中断 |
| zIndex | 新 div 的属性，设置为将其置于所有对象前面 |
| fontFamily | 新 div 的属性，包含其字体系列 |
| fontSize | 新 div 的属性，包含其字体大小 |
| padding | 新 div 的属性，包含其填充 |
| color | 新 div 的属性，包含其文本颜色 |
| backgroundColor | 新 div 的属性，包含其背景颜色 |
| borderColor | 新 div 的属性，包含其边框颜色 |
| borderStyle | 新 div 的属性，包含其边框样式 |
| borderWidth | 新 div 的属性，包含其边框宽度 |
| innerHTML | 新 div 的属性，包含其 HTML |
| onmouseover | 附加到 id 的事件，绑定到 DoToolTip() |
| onmouseout | 附加到 id 的事件，绑定到 ToolTipHide() |
| DoToolTip() | 用于显示工具提示的子函数 |
| ToolTipHide() | 用于隐藏工具提示的子函数 |
| FadeIn() | 用于淡入对象的插件 |
| FadeOut() | 用于淡出对象的插件 |
| Px() | 用于在数字后添加后缀 'px' 的插件 |
| setTimeout() | 用于在未来时间设置对函数的中断的函数 |
| clearTimeout() | 用于取消由 setTimeout() 设置的中断的函数 |

### 工作原理

此插件首先为每个不同的工具提示创建一个新 div，其 ID 由字符串 'TT_' 和 id 的 ID 名称组成，然后创建一个局部变量来保存此 ID，如下所示：

```
var tt = 'TT_' + o(id).id
```

接下来，如果 id 的工具提示 div 尚未创建，则使用以下代码进行创建：

```
var newdiv = document.createElement('div')
newdiv.setAttribute('id', tt)
document.body.appendChild(newdiv)
```

然后，将新 div 的不透明度设置为 0 以将其隐藏，并通过赋予其 'absolute' 的样式 position 属性将其从 HTML 中释放，使用全局变量 ABS：

```
Opacity(tt, 0)
Position(tt, ABS)
```

接下来，为所有未赋值的参数指定默认值：

```
font = font ? font : 'Arial'
size = size ? size : 'small'
textc = textc ? textc : '#884444'
backc = backc ? backc : '#fffff8'
bordc = bordc ? bordc : '#aaaaaa'
bstyle = bstyle ? bstyle : 'dotted'
bwidth = bwidth ? bwidth : 1
msecs = msecs ? msecs : 250
```

之后，根据这些值将各种样式设置应用到新 div，并将 tip 参数的内容放入其 innerHTML 属性中，如下所示：

```
S(tt).fontFamily = font
S(tt).fontSize = size
S(tt).padding = '3px 5px 3px 5px'
S(tt).color = textc
S(tt).backgroundColor = backc
S(tt).borderColor = bordc
S(tt).borderStyle = bstyle
S(tt).borderWidth = Px(bwidth)
```

Html(tt, tip)

最后，在设置部分，将 DoToolTip() 和 ToolTipHide() 子函数附加到 id 的 onmouseover 和 onmouseout 事件，并将 id 的 Hidden 属性设置为 false 以指示工具提示当前不可见：

```
O(id).onmouseover = DoToolTip
O(id).onmouseout = ToolTipHide
O(id).Hidden = false
```

### DoToolTip() 子函数

此函数将 tt 引用的工具提示 div 移动到鼠标位置右侧 15 像素、下方 15 像素的位置，将其 zIndex 属性设置为迄今使用的最高值加 1（以确保其显示在所有其他元素之上），淡入工具提示，并将工具提示的 Hidden 属性设置为 false 以指示其现在可见：

```
GoTo(tt, MOUSE_X + 15, MOUSE_Y + 15)
S(tt).zIndex = ZINDEX + 1
FadeIn(tt, msecs)
O(tt).Hidden = false
```

工具提示现在显示后，如果已指定超时，则会调用 setTimeout() 来在 timeout 毫秒后创建对 ToolTipHide() 子函数的中断调用，以再次将其淡出（在先取消任何当前可能存在的超时后），如下所示：

```
if (O(tt).ID) clearTimeout(O(tt).ID)
O(tt).ID = setTimeout(ToolTipHide, timeout)
```

### ToolTipHide() 子函数

此函数仅检查工具提示当前是否隐藏。如果是，则无需执行任何操作并返回；否则，它会淡出工具提示，并将其 Hidden 属性设置为 true 以指示新设置：

```
FadeOut(tt, msecs)
O(tt).Hidden = true
```




## 如何使用它

要使用此插件，您只需将一个对象和要显示的提示消息传递给它，如下所示：

```
ToolTip('home', 'Visit the Home page')
```

您也可以传递任何或所有其他受支持的参数来定制输出。以下示例说明如何使用所有可用选项将工具提示附加到链接：

```
<h2>
<a id='home' href='/' >Homes</a> |
<a id='news' href='/news' >News</a> |
<a id='blog' href='/blog' >Blog</a> |
<a id='links' href='/links' >links</a>
</h2>
```

```
<script>
window.onload = function()
{
 tip = 'Click this link to return<br />to the main home page'
 ToolTip('home', tip, 'Verdana', '12px', '#444444', '#eeeeff',
 '#009888', 'solid', '1', 500, 5000)
 O('links').title = tip
}
</script>
```

HTML 部分设置了四个链接并为它们指定了 ID。然后 <script> 部分将工具提示附加到第一个链接。如分配给 tip 的字符串中包含的 <br /> 所示，支持 HTML，使您可以随意配置工具提示。

最后一个链接还附加了一个标准的 title 标签，因此您可以通过将鼠标悬停在该链接上，将其显示方式与此插件进行比较。

## 插件

```
function ToolTip(id, tip, font, size, textc, backc, bordc,
 bstyle, bwidth, msecs, timeout)
{
 var tt = 'TT_' + O(id).id

 if (!O(tt))
 {
 var newdiv = document.createElement('div')
 newdiv.setAttribute('id', tt)
 document.body.appendChild(newdiv)
 Opacity(tt, 0)
 Position(tt, ABS)

 font = font ? font : 'Arial'
 size = size ? size : 'small'
 textc = textc ? textc : '#884444'
 backc = backc ? backc : '#ffef88'
 bordc = bordc ? bordc : '#aaaaaa'
 bstyle = bstyle ? bstyle : 'dotted'
 bwidth = bwidth ? bwidth : 1
 msecs = msecs ? msecs : 250

 S(tt).fontFamily   = font
 S(tt).fontSize     = size
 S(tt).padding      = '3px 5px 3px 5px'
 S(tt).color        = textc
 S(tt).backgroundColor = backc
 S(tt).borderColor  = bordc
 S(tt).borderStyle  = bstyle
 S(tt).borderWidth  = Px(bwidth)
 O(tt).innerHTML    = tip
 }

 O(id).onmouseover = DoToolTip
 O(id).onmouseout = ToolTipHide
 O(tt).Hidden     = false

 function DoToolTip()
 {
 GoTo(tt, MOUSE_X + 15, MOUSE_Y + 15)
 O(tt).zIndex = ZINDEX + 1
 FadeIn(tt, msecs)
 O(tt).Hidden = false

 if (timeout)
 {
 if (O(tt).IID) clearTimeout(O(tt).IID)
 O(tt).IID = setTimeout(ToolTipHide, timeout)
 }
 }

 function ToolTipHide()
 {
 if (!O(tt).Hidden)
 {
 FadeOut(tt, msecs)
 O(tt).Hidden = true
 }
 }
 }
```

## 插件 100 CursorTrail()

此插件可为用户提供出色的视觉辅助，或可将其用作特效。它在鼠标光标后留下十个图像的轨迹，每个图像比其前面的图像稍微淡一些，因此比例如内置的 Windows 光标轨迹实用程序具有更平滑流畅的外观。它还允许您为轨迹选择自己的图像。图 13-6 显示了使用此插件提供的鼠标指针图像在 pluginjavascript.com 网站上创建的光标轨迹。

### 图 13-6 通过调用此插件将光标轨迹添加到鼠标指针。

![](img/faacab81da20861e0f8059a56e67dfa4_403_0.png)

### 关于插件

此插件创建跟随鼠标指针的图像轨迹。它需要以下参数：

- `image` 用于轨迹的图像的 URL
- `length` 轨迹的长度，数字越小轨迹越短
- `state` 如果为 1 或 `true`，则打开轨迹；值为 0 或 `false` 则关闭轨迹

### 变量、数组和函数

| 变量/函数 | 说明 |
|---|---|
| j | 用于遍历十个图像的局部变量 |
| w | 包含浏览器宽度的局部变量 |
| h | 包含浏览器高度的局部变量 |
| c | 包含字符串 'CT_' 的局部变量 |
| newimg | 包含创建的每个新图像的局部变量 |
| zIndex | 每个图像的属性，用于将其置于所有其他元素前面 |
| ABS | 值为 'absolute' 的全局变量 |
| MOUSE_X & MOUSE_Y | 包含水平和垂直鼠标坐标的全局变量 |
| ZINDEX | 包含迄今使用的最高 zIndex 属性的全局变量 |
| GoTo() | 将对象移动到新位置的插件 |
| Hide() | 隐藏对象的插件 |
| Show() | 显示已隐藏对象的插件 |
| Position() | 设置对象样式 position 属性的插件 |
| Opacity() | 设置对象不透明度的插件 |
| GetWindowWidth() | 返回浏览器宽度的插件 |
| GetWindowHeight() | 返回浏览器高度的插件 |
| createElement() | 创建新 HTML 元素的函数 |
| setAttribute() | 设置对象属性的函数 |
| appendChild() | 将子对象附加到对象的函数 |
| setInterval() | 开始向另一个函数发送重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |

### 工作原理

首先，此插件将浏览器的宽度和高度保存在 w 和 h 中，并将 c 设置为字符串 'CT_'，这是在为将要创建的图像对象分配 ID 时将使用的前缀：

```
var w = GetWindowWidth()
var h = GetWindowHeight()
var c = 'CT_'
```

接下来，如果 state 不是 1 或 true，则取消任何重复中断，插件返回，从而关闭鼠标轨迹：

```
if (!state) return clearInterval(CT_IID)
```

在下一行代码中，如果没有对象的 ID 为 'TT_0'，则表示这是第一次调用插件，因此会创建所有图像对象并将其样式位置设置为 'absolute'（以便可以移动它们）。此外，它们的不透明度设置为不同级别，以便距离鼠标光标最远的图像最淡，图像从 Image 提供的 URL 加载，并且每个图像的 x 和 y 属性被赋予起始值 -9999 以将其放置在屏幕外，如下所示：

```
if (!O("TT_0"))
{
    for (var j = 0 ; j < 10 ; ++j)
    {
        var newimg = document.createElement('img')
        newimg.setAttribute('id', c + j)
        document.body.appendChild(newimg)
        Position(newimg)
        Opacity(newimg, ABS)
        Opacity(newimg, (j + 1) * 9)
        newimg.src = Image
        O(c + j).X = -9999
        O(c + j).Y = -9999
    }
}
```

一切准备就绪后，设置部分中的最后一条命令启动对 DoCurTrail() 子函数的重复中断：

```
CT_IID = setInterval(DoCurTrail, length)
```

### DoCurTrail() 子函数

此函数执行所有轨迹图像的移动，它使用 for() 循环进行管理，在循环中，第一条命令将当前迭代的图像移动到其新位置：

```
for (var j = 0 ; j < 10 ; ++j)
{
 GoTo(c + j, O(c + j).X + 2, O(c + j).Y + 2)
}
```

例如，当 j 的值为 5 时，将操作 ID 由表达式 c + j 计算得出的图像，即 'CT_5'。代码中的数字 2 将图像向下和向右移动两个像素。

接下来，将图像的 zIndex 属性设置为迄今使用的最大 zIndex 加 1，以确保它将显示在所有其他元素之上：

```
S(c + j).zIndex = ZINDEX + 1
```

然后，如果图像设置为直接显示在鼠标指针下方，则隐藏该图像。如果不隐藏，用户将永远无法单击链接，因为轨迹图像会位于鼠标指针和其下方可单击对象之间：

```
if (O(c + j).X == MOUSE_X && O(c + j).Y == MOUSE_Y) Hide(c + j)
```

否则，如果图像远离鼠标指针，则显示它：

```
else Show(c + j)
```

接下来，只要 j 的值大于 0（因此正在索引第一个图像之上的九个轨迹图像），就会将当前图像后面一个图像的位置设置为当前图像的位置：

```
if (j > 0)
{
 O(c + (j - 1)).X = O(c + j).X
 O(c + (j - 1)).Y = O(c + j).Y
}
```

最后，编号最高的图像（ID 为 'CT_9'）被设置为当前鼠标位置，或者如果鼠标在屏幕外，则设置为屏幕开始位置远处的位置（值 12 和 20 表示鼠标指针的宽度和高度）：

```
O(c + 9).X = MOUSE_X < (w - 12) ? MOUSE_X : -9999
O(c + 9).Y = MOUSE_Y < (h - 20) ? MOUSE_Y : -9999
```





只有编号最高的图像需要接收鼠标坐标，因为每次循环时，每个项目的坐标都会被复制到其后面的项目。例如，下次循环时，ID为'CT_8'的图像将接收ID为'CT_9'的图像中的值，以此类推。

### 使用方法

要使用此插件，请传递要作为拖尾显示的图像URL、拖尾长度的值（1为最小），以及state参数的值`true`或`1`，如下所示：

```
CursorTrail('mousepointer.gif', 20, 1)
```

要关闭效果，只需将state参数更改为0或false，如下所示：

```
CursorTrail('mousepointer.gif', 20, 0)
```

例如，图13-7显示使用文件`snowflake.gif`替代`mousepointer.gif`，代码如下：

```
<script>
window.onload = function()
{
    CursorTrail('snowflake.gif', 20, 1)
}
</script>
```

> **提示** 为了获得更有趣的效果，尝试在光标拖尾中显示动画GIF而不是静态GIF。

图13-7 您可以使用此插件提供季节性或节日光标拖尾。

![](img/faacab81da20861e0f8059a56e67dfa4_406_0.png)

### 插件

```
function CursorTrail(image, length, state)
{
    var w = GetWindowWidth()
    var h = GetWindowHeight()
    var c = 'CT_'

    if (!state) return clearInterval(CT_IID)

    if (!O("TT_O"))
    {
        for (var j = 0 ; j < 10 ; ++j)
        {
            var newimg = document.createElement('img')
            newimg.setAttribute('id', c + j)
            document.body.appendChild(newimg)
            Position(newimg, ABS)
            Opacity(newimg, (j + 1) * 9)
            newimg.src = image
            O(c + j).X = 9999
            O(c + j).Y = -9999
        }
    }

    CT_IID = setInterval(DoCurTrail, length)

    function DoCurTrail()
    {
        for (var j = 0 ; j < 10 ; ++j)
        {
            GoTo(c + j, O(c + j).X + 2, O(c + j).Y + 2)
            S(c + j).zIndex = ZINDEX + 1

            if (O(c + j).X == MOUSE_X && O(c + j).Y == MOUSE_Y) Hide(c + j)
            else Show(c + j)

            if (j > 0)
            {
                O(c + (j - 1)).X = O(c + j).X
                O(c + (j - 1)).Y = O(c + j).Y
            }
        }

        O(c + 9).X = MOUSE_X < (w - 12) ? MOUSE_X : -9999
        O(c + 9).Y = MOUSE_Y < (h - 20) ? MOUSE_Y : -9999
    }
}
```

## TouchEnable()

触摸屏设备的兴趣在2010年春季Apple发布iPad后真正兴起，因此我忍不住向此集合添加了一个额外的第101个插件。以下是最终插件，它允许您为网页启用触摸功能。图13-8显示了本书配套书*插件 PHP*网页的副本，其中一个小框已附加到浏览器窗口顶部，带有打开和关闭触摸启用功能的链接。

### 关于插件

此插件更改鼠标单击操作，使点击并拖动操作变为滚动操作，从而允许触摸屏用户仅通过触摸屏幕并移动手指（或触控笔）上下左右滚动文档，其方式与使用iPhone、iPad、Android手机或其他触摸设备相同。它需要以下参数：

- **state** 如果为1或true，则启用触摸功能；否则，将其关闭

![](img/faacab81da20861e0f8059a56e67dfa4_408_0.png)

### 变量、数组和函数

| db | 用作document.body简写的局部变量 |
| --- | --- |
| iid | 局部变量，包含调用setInterval()的结果，以便以后调用clearInterval()时使用 |
| flag | 启用触摸功能时设置为true的局部变量 |
| oldmousex & oldmousey | 调用StartTE()时保存鼠标位置的MOUSE_X和MOUSE_Y的临时副本 |
| tempmousex & tempmousey | DoTE()中使用的MOUSE_X和MOUSE_Y的临时副本，用于查看鼠标是否移动 |
| MOUSE_X & MOUSE_Y | 包含鼠标光标位置的全局变量 |
| MOUSE_IN | 如果鼠标在浏览器范围内则设置为true的全局变量，否则为false |
| onmousedown & onmouseup | 单击和释放鼠标时触发的文档主体事件 |
| StartTE() | 开始启用触摸功能的子函数 |
| DoTE() | 根据需要滚动文档的子函数 |
| StopTE() | 关闭触摸功能的子函数 |
| PreventAction() | 阻止事件默认操作的插件 |
| setInterval() | 设置对另一个函数的重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| scrollBy() | 按指定量滚动文档主体的函数 |

### 工作原理

此插件首先将document.body的副本放入局部变量db中，从而创建一个简写引用以缩短代码：

```
var db = document.body
```

然后测试state参数，如果为1或true，则表示正在启用触摸功能，因此初始化变量iid和flag，调用PreventAction()以禁用文档主体上拖动和选择操作的默认操作，并将文档主体的onmousedown和onmouseup事件分别附加到StartTE()和StopTE()子函数，如下所示：

```
var id = null
var flag = false
PreventAction(db, 'both', true)
db.onmousedown = StartTE
db.onmouseup = StopTE
```

如果state为0或false，则将关闭触摸功能，因此调用PreventAction()以恢复文档主体上拖动和选择操作的默认操作，移除其onmousedown和onmouseup事件钩子，并返回插件：

```
PreventAction(db, 'both', false)
db.onmousedown = ''
db.onmouseup = ''
return
```

### StartTE()子函数

此函数首先检查flag变量，以查看是否已启用触摸控制。如果已启用，则返回false；否则，将鼠标光标位置的副本放入临时变量中，以便以后比较以查看是否应滚动文档主体，如下所示：

```
var oldmousex = MOUSE_X
var oldmousey = MOUSE_Y
var tempmousex = MOUSE_X
var tempmousey = MOUSE_Y
```

接下来，将flag设置为true以表示已启用触摸控制，并调用setInterval()以设置对DoTE()的重复中断：

```
flag = true
id = setInterval(DoTE, 10)
```

### DoTE()子函数

此函数首先检查鼠标按钮当前是否被按下且在浏览器范围内，如下所示：

```
if (MOUSE_DOWN && MOUSE_IN)
```

如果鼠标按钮未按下或不在浏览器范围内，则调用StopTE()子函数以释放当前滚动。否则，将测试鼠标是否已从首次调用StartTE()时存储在变量tempmousex和tempmousey中的位置移动：

```
if (MOUSE_X !== tempmousex || MOUSE_Y !== tempmousey)
```

如果鼠标已移动，则将tempmousex和tempmousey更新为新的鼠标位置，如下所示：

```
tempmousex = MOUSE_X
tempmousey = MOUSE_Y
```

接下来，窗口将按当前鼠标位置与首次调用StartTE()时存储在oldmousex和oldmousey中的位置之间的差值进行滚动，如下所示：

```
window.scrollBy(oldmousex - MOUSE_X, oldmousey - MOUSE_Y)
```

这使得oldmousex和oldmousey保留单击鼠标按钮时鼠标的位置，并将该位置与当前鼠标位置进行比较，以确定文档主体应滚动的量。

但是，变量tempmousex和tempmousey仅用于查看自上次中断DoTE()子函数以来鼠标是否移动，并决定是否需要滚动。滚动始终相对于oldmousex和oldmousey中存储的值，而不是tempmousex和tempmousey中的值。

### StopTE()子函数

此函数仅将flag变量设置为false以指示当前未执行滚动操作，并清除重复间隔。直到再次按下鼠标按钮（与触摸触摸屏相同的操作）后，文档才会再次滚动。

### 使用方法

要使用此插件，请使用值1或true调用它，如下所示：

```
TouchEnable(1)
```

要再次关闭它，请使用值0或false调用它，如下所示：

```
TouchEnable(0)
```

以下示例展示了如何在网页中嵌入此功能的开启和关闭控件，方式与图13-8中所示类似：

```
<div id="enabled" style="font size='2' face='Verdana'>
This webpage has been <i>touch enabled</i>. &nbsp;
<a href="javascript:TouchEnable(1)"
title="Turn on touchscreen control">Activate</a> &#183;
<a href="javascript:TouchEnable(0)"
title="Turn off touchscreen control">Deactivate</a> &#183;
<a href="javascript:ZoomDown('enabled', 1, 1, 1000); FadeOut('enabled', 1000);" title="Remove this panel"><</a>
<br /><font size='1' face='Verdana'>
When activated you can touch anywhere to scroll this page
using a touch screen.</font></div>
<script>
Location('enabled', 'fixed', 0, -100)
S('enabled').backgroundColor = '#eeeeaa'
S('enabled').padding = '2px 5px 2px 5px'
S('enabled').border = 'dotted black 1px'
Opacity('enabled', 0)
GoToEdge('enabled', 'top', 50)
FadeIn('enabled', 1000)
</script>
```

只需将此代码添加到任何足够长以需要滚动的现有网页中即可。




## 插件

注意 感谢阅读本书，希望您能在自己的网站上使用其中的许多插件。别忘了，所有插件和示例文件都可在配套网站 plugingavascript.com 上下载，您还可以前往该网站获取更多信息、发表评论或建议，或在本书的在线论坛中提问。我会定期访问论坛，非常乐意听取读者的反馈。我会尽力帮助您解决当前编码项目中可能遇到的任何问题。

```
function TouchEnable(state)
{
var db = document.body

if (state)
{
var iid = null
var flag = false

PreventAction(db, 'both', true)

db.onmousedown = StartTE
db.onmouseup = StopTE
}
else
{
PreventAction(db, 'both', false)

db.onmousedown = ''
db.onmouseup = ''
}
return

function StartTE(e)
{
if (!flag)
{
var oldmousex = MOUSE_X
var oldmousey = MOUSE_Y
var tempmousex = MOUSE_X
var tempmousey = MOUSE_Y

flag = true
iid = setInterval(DoTE, 10)
}

return false

function DoTE()
{
if (MOUSE_DOWN && MOUSE_IN)
{
    if (MOUSE_X != tempmousex || MOUSE_Y != tempmousey)
    {
        tempmousex = MOUSE_X
        tempmousey = MOUSE_Y
        window.scrollBy(oldmousex - MOUSE_X, oldmousey - MOUSE_Y)
    }
    else StopTB()
}

function StopTB()
{
    flag = false
    clearInterval(iid)
}
```

# 索引

## 符号和数字
- ; (分号), 在 JavaScript 中, 21
- $ ( ), 30
- 3D 饼图, 308

## A
- 绝对定位, 使用 Locate(), 82
- 无障碍访问, CursorTrail() 作为视觉辅助, 373
- action 参数
  - FoldingMenu(), 226
  - ProcessCookie(), 322
- 广告 (广告牌) 和, 300
- Ajax (异步 JavaScript 和 XML)
  - 创建 Ajax 对象。参见 CreateAjaxObject()
  - 获取 Ajax 请求。参见 GetAjaxRequest()
  - 管理, 4–6
  - 发布 Ajax 请求。参见 PostAjaxRequest()
- Alert()。另见 ReplaceAlert()
  - 代码, 366–367
  - 错误和, 30
  - 工作原理/使用方法, 363–366
  - 概述, 361–362
  - 变量, 数组和函数, 363
- allDigits 参数, CleanupString(), 352
- allPunct 参数, CleanupString(), 352
- allSpace 参数, CleanupString(), 352
- allText 参数, CleanupString(), 352
- 锚点, DOM 网页对象, 15
- Android 手机, 379
- 动画。另见 移动和动画插件
  - Fade(), 109
  - 暂停, 191
  - 重复, 185
  - 条件, 186–187
- Apple Safari, 2
- args 参数
  - GetAjaxRequest(), 330
  - PostAjaxRequest(), 333
- 参数
  - 使用 O() 传递, 26
  - PreventAction(), 50
  - 处理 O() 的其他参数, 29
- 数组
  - Alert(), 363
  - Billboard(), 301
  - Breadcrumbs(), 246
  - BrowserWindow(), 250–251
  - CallBack(), 179
  - CaptureKeyboard(), 44
  - CaptureMouse(), 41
  - Center(), 94
  - CenterX(), 91
  - CenterY(), 93
  - Chain(), 179
  - CleanupString(), 352
  - ColorFade(), 274
  - ContextMenu(), 233
  - CreateAjaxObject(), 227
  - CursorTrail(), 374–375
  - DecHex(), 70
  - Default(), 142–143
  - DeflateBetween(), 154
  - DeflateToggle(), 152
  - DockBar(), 238
  - EmbedYouTube(), 314
  - Fade(), 107
  - FadeIn(), 107, 120
  - FadeIn(), 116
  - FadeOut(), 115
  - FadeToggle(), 118
  - FieldPrompt(), 341
  - Flip(), 197-198
  - FlyIn(), 280
  - FoldingMenu(), 226
  - FrameBust(), 336
  - FromKeyCode(), 46
  - GetAjaxRequest(), 331
  - GetLastKey(), 48
  - GetWindowHeight(), 86
  - GetWindowWidth(), 84
  - GoogleChart(), 308
  - GoTo(), 81
  - GoToPage(), 88
  - Hide(), 57
  - HexDec(), 69
  - Hide(), 121-122
  - HideToggle(), 126
  - HoverSlide(), 203
  - HoverSlideMenu(), 213
  - Html(), 60
  - Initialized(), 36
  - instanceof 运算符用于识别, 91
  - InsVars(), 65-66
  - Invisible(), 98
  - Lightbox(), 291
  - Locate(), 83
  - MatrixToText(), 266-267
  - NextInChain(), 179
  - NoPx(), 53
  - O(), 24-28
  - Opacity(), 104
  - Pack(), 192
  - PlaySound(), 312
  - PopDown(), 217
  - PopToggle(), 223
  - PopUp(), 220
  - Position(), 79-80
  - PostAjaxRequest(), 333
  - PreventAction(), 50
  - ProcessCookie(), 323
  - ProjectEmail(), 337
  - PulsateOnMouseover(), 316
  - Px(), 53
  - Reflate(), 148
  - Repeat(), 185
  - ReplaceAlert(), 368
  - Resize(), 78
  - ResizeHeight(), 76
  - ResizeTextarea(), 344
  - ResizeWidth(), 74
  - RollOverState(), 64
  - Rolling Copyright(), 360
  - RollOver(), 242
  - S(), 32
  - SaveState(), 62
  - Show(), 124
  - Slide(), 131
  - SlideBetween(), 138
  - Slideshow(), 295-296
  - StrRepeat(), 67
  - TextRipple(), 284-285
  - TextScroll(), 258-259
  - TextToMatrix(), 271
  - TextType(), 262
  - ToolTip(), 369-370
  - Toggleable(), 380
  - ValidateCreditCard(), 354
  - ValidateEmail(), 347
  - ValidatePassword(), 350
  - VisibilityToggle(), 102
  - Visible(), 100
  - W(), 57
  - WaitKey(), 194
  - While(), 187
  - X(), 55
  - Y(), 55
  - Zoom(), 157-158
  - ZoomDown(), 168
  - ZoomRestore(), 171
  - ZoomToggle(), 174
  - 异步 JavaScript 和 XML。参见 Ajax
  - (异步 JavaScript 和 XML)
  - 属性, 从 JavaScript 修改 class 属性, 20
  - 音频和视觉效果插件
  - billboard(), 300-306
  - EmbedYouTube(), 313-315
  - GoogleChart(), 306-311
  - Lightbox(), 290-294
  - 概述, 290
  - PlaySound(), 311-313
  - PulsateOnMouseover(), 315-320
  - Slideshow(), 295-300
  - auto 参数, EmbedYouTube(), 314

## B
- back 参数, ToolTip(), 369
- 背景色, 使用 S() 更改, 31–32
- 横幅
  - Billboard(), 和, 300
  - ColorFade() 和, 273
- 条形图, 308
- bgFill 参数, GoogleChart(), 307
- Billboard()
  - 代码, 305–306
  - 工作原理/使用方法, 301–305
  - 概述, 300–301
  - 变量, 数组和函数, 301
- BlueFill 参数, GoogleChart(), 4
- body 部分, DOM 网页对象, 14–16
- borders 参数, ToolTip(), 369
- bounds 参数, BrowserWindow(), 250
- Breadcrumb()
  - 代码, 248
  - 工作原理/使用方法, 246–248
  - 概述, 246
  - 变量, 数组和函数, 246
- BrowserWindow()
  - 代码, 255–256
  - 工作原理/使用方法, 251–255
  - 概述, 248–250
  - 变量, 数组和函数, 250–251
- bStyle 参数, ToolTip(), 369
- 错误, 修复插件中的, 10–11
- widths 参数, 307
- Canvas(), 369
- ToolTip(), 369
- BWMove(), BrowserWindow() 的子函数, 252
- BWToFront(), BrowserWindow() 的子函数, 252
- Repeat(), 185
- While(), 187
- CaptureKeyEvent()
  - 代码, 45
  - 由 KeyCode() 调用, 46
  - 工作原理/使用方法, 44–45
  - 概述, 43
  - 变量, 数组和函数, 44
- CaptureKeyEvent()
  - 代码, 43
  - 工作原理/使用方法, 41–43
  - 概述, 40
  - 变量, 数组和函数, 41
- 层叠样式表 (CSS)
  - 在 JavaScript 中访问样式, 19–21
  - 概述, 17–19
  - Position() 设置对象位置属性, 79
  - 移除或附加 px 后缀到属性, 52
  - S() 和, 31
- Center()
  - 代码, 95
  - 工作原理/使用方法, 94–95
  - 概述, 94
  - 变量, 数组和函数, 94
- CenterX()
  - Center() 组合 CenterX() 和 CenterY(), 94
  - 代码, 92
  - 工作原理/使用方法, 91–92
  - 概述, 90
  - 变量, 数组和函数, 91
- CenterY()
  - 代码, 93
  - 工作原理/使用方法, 93
  - 概述, 92
  - 变量, 数组和函数, 93, 94

## C
- C 语言, 将 JavaScript 转换为, 21
- CallBack()
  - 代码, 184
  - 工作原理, 180–181
  - 使用方法, 183–184
  - 概述, 179
  - 变量, 数组和函数, 179
- callback 参数
  - CreateAjaxObject(), 327
  - GetAjaxRequest(), 330
- calls 参数
  - Chain(), 178
- Chain()
  - 代码, 184
  - 工作原理, 179–180
  - 使用方法, 182–183
  - 概述, 178–179
  - 变量, 数组和函数, 179
- CHAIN_CALLS, Initialize 变量, 37
- 链式和交互插件
  - Callback(), 179–181, 183–184
  - Chain(), 178–184
  - ChainThis(), 181–182, 184
  - Flip(), 196–201
  - HoverSlide(), 201–210
  - NextInChain(), 179–180
  - Pause(), 191–193
  - Repeat(), 185–186
  - Wait(), 193–196
  - While(), 186–191
- Chain()
  - 代码, 184
  - 工作原理, 181–182
- 图表, Google Charts 支持的类型, 308
- Chrome, 下载, 2
- CleanupString()
  - 代码, 353
  - 工作原理/使用方法, 352–353
  - 概述, 351–352
  - 变量, 数组和函数, 353
- closed 参数, BrowserWindow(), 249
- coll 参数, Lightbox(), 290
- col2 参数, Lightbox(), 290
- color1 参数, ColorFade(), 273
- color2 参数, ColorFade(), 273
- ColorFade()
  - 代码, 278–279
  - 工作原理/使用方法, 274–277
  - 概述, 273
  - 变量, 数组和函数, 274
- colors 参数, GoogleChart(), 307
- 复合图表, 由 Google Charts 支持, 308
- Charts, 308
- contents 参数
  - ContextMenu(), 232
  - FoldingMenu(), 226
- ContextDown(), ContextMenu() 的子函数, 235
- ContextMenu()
  - 代码, 236–237
  - 工作原理/使用方法, 233–236
  - 概述, 232
  - 变量, 数组和函数, 233
- ContextUp(), ContextMenu() 的子函数, 234
- ContextMenu(), 234
- cookie。参见 PressCookie()
- 版权。参见 RollingCopyright()
- 核心插件
  - CaptureKeyboard(), 43–45
  - CaptureMouse(), 40–43
  - 插件代码完整示例, 27
  - DecHex(), 69–71
  - FromKeyCode(), 45–47
  - GetLastKey(), 48–50
  - HexDec(), 68–69
  - Html(), 59–61
  - Initialize(), 35–40
  - InsVars(), 65–67
  - No(x) 和 Px(), 52–54
  - O(), 24–31
  - PreventAction(), 49–52
  - RemoveEvent(), 63–65
  - Set(), 31–35
  - SaveState(), 61–63
  - StrRepeat(), 67–68
  - W() 和 H(), 56–59
  - X() 和 Y(), 54–56
- Cream, 作为程序编辑器, 4
- CreateAjaxObject()
  - 代码, 329–330
  - 工作原理/使用方法, 327–329
  - 变量, 数组和函数, 327
- 信用卡, 验证。参见 ValidateCreditCard()
- CursorTrail()
  - 代码, 378
  - 工作原理/使用方法, 375–377
  - 概述, 373–374
  - 变量, 数组和函数, 374–375

## D
- data 参数, GoogleChart(), 307
- 调试。参见 Alert(), 和, 361
- DecHex()
  - 代码, 71
  - 工作原理/使用方法, 70–71
  - 概述, 69–70
  - 变量, 数组和函数, 70
- 十进制数
  - 将十六进制数转换为, 68
  - 转换为十六进制, 69
- Deflate()
  - 代码, 146–147
  - 与 DeflateBetween() 一起使用, 154
  - DeflateToggle() 结合 Deflate() 和 Reflate(), 152
  - DoDeflate() 减法, 145
  - 工作原理, 143–144
  - 使用方法, 145–146
  - 概述, 141–142
  - 变量, 数组和函数, 142–143
- DeflateBetween()
  - 代码, 156
  - 工作原理/使用方法, 154–155
  - 概述, 153–154
  - 变量, 数组和函数, 154





- DeflateToggle()
  - 代码, 153
  - 工作原理/使用方法, 152-153
  - 概述, 151
  - 变量、数组和函数, 152
- dig 参数, ValidatePassword(), 349
- dimensions 插件。参见 location 和 dimensions 插件。
- dir 参数, TextScroll(), 258
- DismissDlg(), Lightbox() 的子函数, 293
- DollBillboard(), Billboard() 的子函数, 303-304
- DoBWMove(), BrowserWindow() 的子函数, 252-253
- DockBar()
  - 代码, 241
  - GoToEdge() 和, 88
  - 工作原理/使用方法, 238-241
  - 概述, 237
  - 变量、数组和函数, 238
  - Zoom() 和, 161-162
- DockDown(), DockBar() 的子函数, 239-240
- DockUp(), DockBar() 的子函数, 239-240
- DoColorFade(), ColorFade() 的子函数, 276
- 文档对象模型 (DOM)
  - 从 JavaScript 访问, 16-17
  - 概述, 14-16
- document 对象, 在 DOM 中, 14
- document_onmouse 事件, CaptureMouse()
  - 捕获, 41
- DoCurTrail(), CursorTrail() 的子函数, 376-377
- DoDeflate(), Deflate() 的子函数, 145
- DoFade(), Fade() 的子函数, 111
- DoFlyIn(), FlyIn() 的子函数, 281
- DoFoldingMenu(), FoldingMenu() 的子函数, 227-228
- DOM (文档对象模型)
  - 从 JavaScript 访问, 16-17
  - 概述, 16
- domain 参数, ProcessCookie(), 322
- DoMouseText(), MatrixToText() 的子函数, 268
- DoPulse(), PulseOnMouseover() 的子函数, 318
- DoResizeTextarea(), ResizeTextarea() 的子函数, 345
- DoRoll(), RollOver() 的子函数, 244
- DoSlide(), Slide() 的子函数, 134
- DoSlideshow(), Slideshow() 的子函数, 297-298
- DoTE(), TouchEnable() 的子函数, 381-382
- DoTextRipple(), TextRipple() 的子函数, 285-286
- DoTextScroll(), TextScroll() 的子函数, 259-260
- DoTextType(), TextType() 的子函数, 263-264
- doToolTip(), ToolTip() 的子函数, 371
- 下载/安装 Web 浏览器, 2-3
- DoZoom(), Zoom() 的子函数, 160-161
- 拖动事件, 使用 PreventAction() 阻止, 49
- 《动态 Web 编程：初学者指南》(Matthews 和 Cronan), 21

## E

- 电子邮件
  - 垃圾邮件保护。参见 ProjectEmail()
  - 验证电子邮件地址。参见 ValidateEmail()
- ECMAScript。参见 JavaScript
- Editra, 作为程序编辑器, 4
- 效果
  - 动画。参见 动画
  - 音频和视觉。参见 音频和视觉
  - 效果插件
    - 颜色之间渐变。参见 ColorFade()
    - 位置交换, 137, 153-154
  - 文本。参见 文本效果插件
  - 可见性。参见 可见性插件
- email 参数, ValidateEmail(), 347
- EmbedWebPage()
  - 代码, 315
  - 工作原理/使用方法, 314-315
  - 概述, 313-314
  - 变量、数组和函数, 314
- end, Fade(), 106
- 错误, 在插件中报告错误, 10-11
- expr 参数, While(), 187

## F

- Fade()
  - 代码, 113-114
  - 工作原理, 107-112
  - 使用方法, 112-113
  - 概述, 106
  - 变量、数组和函数, 107
- 渐变效果, 颜色之间。参见 ColorFade()
- FadeBetween()
  - 代码, 121
  - 与 DeflateBetween() 对比, 153
  - 工作原理/使用方法, 120-121
  - 概述, 119-120
  - 变量、数组和函数, 120
- FadeIn()
  - 代码, 117
  - 工作原理/使用方法, 116-117
  - 概述, 116
  - 变量、数组和函数, 116
- FadeOut()
  - 代码, 115
  - 工作原理/使用方法, 115
  - 概述, 114-115
  - 变量、数组和函数, 115
- FadeToggle()
  - 代码, 119
  - 工作原理/使用方法, 118-119
  - 概述, 117-118
  - 变量、数组和函数, 118
- FieldPrompt()
  - 代码, 342-343
  - 工作原理/使用方法, 341-342
  - 概述, 340
  - 变量、数组和函数, 341
- file 参数, PlaySound(), 311
- Flash, 与 JavaScript 对比, 14
- Flip()
  - 代码, 201
  - 工作原理/使用方法, 198-201
  - 概述, 196-197
  - 变量、数组和函数, 197-198
- FlyIn()
  - 代码, 283
  - 工作原理/使用方法, 280-282
  - 概述, 279
  - 变量、数组和函数, 280
- FoldingMenu()
  - 代码, 231
  - 工作原理/使用方法, 227-231
  - 概述, 225-226
  - 变量、数组和函数, 226
- font 参数, ToolTip(), 368
- for 语句
  - 使用它创建字符串, 68
  - 遍历数组, 28
- 表单验证插件
  - CleanupString(), 351-353
  - FieldPrompt(), 340-343
  - 概述, 340
  - ResizeTextarea(), 343-346
  - ValidateCreditCard(), 353-358
  - ValidateEmail(), 346-349
  - ValidatePassword(), 349-351
- 表单, DOM Web 页面对象, 15
- FP_Off(), FieldPrompt() 的子函数, 341
- FP_On(), FieldPrompt() 的子函数, 341-342
- FrameFlash()
  - 代码, 337
  - 工作原理/使用方法, 336
  - 概述, 335-336
  - 变量、数组和函数, 336
- Free HTML Editor, 作为程序编辑器, 4
- from 参数, Zoom(), 156
- FromKeyCode()
  - 代码, 47
  - 工作原理/使用方法, 46-47
  - 概述, 45-46
  - 变量、数组和函数, 46
- fromRow 参数, Zoom(), 156
- frx, try 参数, Slide(), 130, 132-133
- full 参数, EmbedYouTube(), 314
- 函数
  - Alert(), 363
  - 附加到事件, 38
  - Billboard(), 301
  - Breadcrumbs(), 246
  - BrowserWindow(), 250-251
  - CallBack(), 179
  - CaptureKeyCode(), 44
  - CaptureMouse(), 41
  - Center(), 94
  - CenterX(), 91
  - CenterY(), 93
  - Chain(), 179
  - CleanupString(), 352
  - ColorFade(), 274
  - ContextMenu(), 233
  - CreateAjaxObject(), 327
  - CursorTrail(), 374-375
  - DeleteHex(), 70
  - DeleteRow(), 143
  - DefaultColor(), 154
  - DeleteToggle(), 152
  - DockBar(), 238
  - EmbedYouTube(), 314
  - Fade(), 107
  - FadeBetween(), 120
  - FadeIn(), 116
  - FadeOut(), 115
  - FadeToggle(), 118
  - FieldPrompt(), 341
  - Flip(), 197-198
  - FlyIn(), 280
  - FoldingMenu(), 226
  - FrameBust(), 336
  - FromKeyCode(), 46
  - GetAjaxRequest(), 331
  - GetLastKey(), 48
  - GetWindowHeight(), 86
  - GetWindowWidth(), 84
  - GoogleChart(), 308
  - GoTo(), 81
  - GoToEdge(), 88
  - H(), 57
  - HexDec(), 69
  - Hide(), 121-122
  - HideToggle(), 126
  - HoverSlide(), 203
  - HoverSlideMenu(), 213
  - Html(), 60
  - Initialize(), 36
  - InsVars(), 65-66
  - Invisible(), 98
  - Lightbox(), 291
  - Locate(), 83
  - MakeToText(), 266-267
  - NextInList(), 179
  - NoPx(), 53
  - O(), 24-25
  - Opacity(), 104
  - Pause(), 192
  - PlaySound(), 312
  - PopDown(), 217
  - PopToggle(), 223
  - PopUp(), 220
  - Position(), 79-80
  - PostAjaxRequest(), 333
  - PreventAction(), 50
  - ProcessCookie(), 323
  - ProjectEmail(), 337
  - PushMouseover(), 316
  - Px(), 53
  - 按名称引用而不调用, 42
  - Relate(), 148
  - Repeat(), 185
  - ReplaceAlert(), 368
  - Resize(), 78
  - ResizeHeight(), 76
  - ResizeTextarea(), 344
  - ResizeWidth(), 74
  - ResizeState(), 64
  - RollingCopyright(), 360
  - RollOver(), 242
  - S(), 32
  - SaveState(), 62
  - Show(), 124
  - Slide(), 131
  - SlideBetween(), 138
  - Slideshow(), 295-296
  - StartRepeat(), 67
  - TextBubble(), 284-285
  - TextScroll(), 258-259
  - TextToMatrix(), 271
  - TextType(), 262
  - ToolTip(), 369-370
  - TouchEnable(), 380
  - ValidateCreditCard(), 354
  - ValidateEmail(), 347
  - ValidatePassword(), 350
  - VisibilityToggle(), 102
  - Visible(), 100
  - W(), 57
  - WaitKey(), 194
  - While(), 187
  - X(), 55
  - Y(), 55
  - Zoom(), 157-158
  - ZoomDown(), 168
  - ZoomRestore(), 171
  - ZoomToggle(), 174

## G

- gap 参数, HoverSlideMenu(), 213
- GetAjaxRequest()
  - 代码, 331-332
  - 工作原理/使用方法, 331-332
  - 概述, 330
  - 变量、数组和函数, 331
- getElementById(), O() 函数替换, 24
- GetLastKey()
  - 代码, 49
  - 工作原理/使用方法, 48-49
  - 概述, 48
  - 变量、数组和函数, 48
- GetWindowHeight()
  - 代码, 87
  - 工作原理/使用方法, 86
  - 概述, 85-86
  - 变量、数组和函数, 86
- GetWindowWidth()
  - 代码, 85
  - 工作原理/使用方法, 84-85
  - 概述, 84
  - 变量、数组和函数, 84
- Google Chrome, 下载, 2
- GoogleChart()
  - 代码, 310-311
  - 工作原理/使用方法, 308-310
  - 概述, 306-308
  - 变量、数组和函数, 308
- GoTo
  - 代码, 82
  - 工作原理/使用方法, 81-82
  - Locate() 结合 Position() 和 GoTo(), 82
  - 概述, 80-81
  - 变量、数组和函数, 81
- GoToValue()
  - 代码, 89-90
  - 工作原理/使用方法, 88-89
  - 概述, 87
  - 变量、数组和函数, 88

## H

- H()
  - 代码, 59
  - 工作原理/使用方法, 57-59
  - 概述, 56-57
  - 变量、数组和函数, 57
- h 参数
  - ContextMenu(), 232
  - Default(), 141
  - DeleteBetween(), 154
  - DeleteToggle(), 151
  - Flip(), 195
  - FoldingMenu(), 226
  - PopDown(), 217
  - PopToggle(), 223
  - PopUp(), 220
  - Relate(), 148
  - Zoom(), 156
  - ZoomDown(), 167
  - ZoomRestore(), 171
  - ZoomToggle(), 174
- <h1> 标记, 样式, 18
- head 部分
  - DOM Web 页面对象, 14-16
  - 将插件插入其中, 10
- header 参数, BrowserWindow(), 249
- headings 参数, FoldingMenu(), 226
- 标题, DOM Web 页面对象, 15
- 高度
  - 对象高度的函数, 56
  - 获取浏览器窗口高度, 85
  - 调整对象高度, 75, 77
- height 参数
  - EmbedYouTube(), 314
  - Resize() 参数, 78
  - ResizeHeight() 参数, 76
- 十六进制数
  - 将十进制数转换为, 69
  - 转换为十进制, 68
- HexDec
  - 代码, 69
  - 工作原理/使用方法, 69
  - 概述, 68-69
  - 变量、数组和函数, 69
- Hide()
  - 代码, 123
  - HideToggle() 结合 Hide() 和 Show(), 126
  - 工作原理/使用方法, 122-123
  - 概述, 121
  - 变量、数组和函数, 121-122
- HideToggle()
  - 代码, 128
  - 工作原理/使用方法, 126-127
  - 工作原理, 126
  - 概述, 126
  - 变量、数组和函数, 126
- hoverVariables, FoldingMenu(), 230-231
- HoverSlide()
  - 代码, 208-210
  - 工作原理, 204-206
  - 使用方法, 206-208
  - 概述, 201-202
  - 变量、数组和函数, 203
- HoverSlideMenu()
  - 代码, 216
  - 工作原理/使用方法, 213-215
  - 概述, 212-213
  - 变量、数组和函数, 213
- hq 参数, EmbedYouTube(), 314
- HTML
  - 代码, 61
  - 工作原理/使用方法, 60-61
  - 概述, 59-60
  - 变量、数组和函数, 60
- 《HTML & XHTML: 完整参考》(Powell), 19
- HTML (超文本标记语言)
  - 在其中嵌入 JavaScript, 125
  - innerHTML 属性, 60
  - 使用 DOM 将 JavaScript 链接到 HTML, 14
  - HTML5 中的占位符功能, 340




- id 参数
  - Billboard(), 301
  - BrowserWindow(), 249
  - Center(), 94
  - CenterX(), 90
  - CenterY(), 92
  - ColorFade(), 273
  - ContextMenu(), 232
  - CreateAjaxObject(), 327
  - Deflate(), 141
  - DefaultToggle(), 151
  - Dock(), 237
  - Fade(), 106
  - FadeIn(), 118
  - FadeOut(), 115
  - FieldPrompt(), 340
  - FlyIn(), 279
  - GetAjaxRequest(), 330
  - GoogleChart(), 306
  - GoTo(), 79
  - GoToEdge(), 87
  - HideToggle(), 126
  - HoverSlide(), 201
  - Invisible(), 98
  - Lightbox(), 290
  - Locate(), 82
  - MatrixToText(), 266
  - Opacity(), 103
  - parameter of O(), 24
  - parameter of S(), 32
  - PlaySound(), 311
  - PopDown(), 217
  - PopToggle(), 223
  - PopUp(), 220
  - Position(), 79
  - PostAjaxRequest(), 333
  - PreventAction(), 50
  - PulseOnMouseover(), 316
  - Relocate(), 148
  - Resize(), 78
  - ResizeHeight(), 76
  - ResizeTextarea(), 343
  - ResizeWidth(), 74
  - RestoreState(), 63
  - SaveState(), 61
  - Show(), 103
  - Slide(), 130
  - SlideBetween(), 137
  - Slideshow(), 295

- TextRipple(), 283
- TextScroll(), 258
- TextToMatrix(), 270
- TextType(), 262
- ToolTip(), 368
- W() and H(), 57
- X() and Y(), 55
- Zoom(), 156
- ZoomIn(), 167
- ZoomRestore(), 171
- ZoomToggle(), 174

- id 参数
  - DefaultBetween(), 154
  - FadeBetween(), 120
  - Flip(), 197

- id2 参数
  - DefaultBetween(), 154
  - FadeBetween(), 120
  - Flip(), 197

- ids 参数, HoverSlideMenu(), 212
- IE (Internet Explorer)。参见 Internet Explorer (IE)
- image 参数, CursorTrail(), 374
- images 参数, Slideshow(), 295
- images, 翻转, 200
- @import 指令, CSS, 18
- Increase 参数, DockBar(), 237
- Initialize
  - CaptureMouse() 由其调用, 40
  - 代码, 39-40
  - 工作原理/使用方法, 36-39
  - 概述, 35
  - 变量, 数组, 和 函数, 36
- innerHTML 属性, 60
- inputcolor 参数, FieldPrompt(), 340
- instanceof 运算符, 91
- InsVars()
  - 代码, 67
  - 工作原理/使用方法, 66-67
  - 概述, 65-66
  - 变量, 数组, 和 函数, 65-66
- Internet Explorer
  - CaptureMouse() 和, 44
  - 下载, 2
  - 模拟 IE 6 和 7, 7
  - 较旧版本, 6-7
  - 版本和 OSS 系统, 2
- interrupt 参数
  - BrowserWindow(), 250
  - Deflate(), 142
  - DefaultBetween(), 154
  - DeflateToggle(), 151

- interruptible 参数 (续)
  - Fade(), 106
  - FadeBetween(), 120
  - FadeIn(), 115
  - FadeOut(), 115
  - FoldingMenu(), 226
  - PopDown(), 217
  - PopUp(), 220, 223
  - Reflect(), 148
  - Reload(), 148
  - Slide(), 130, 134, 137
  - Zoom(), 157
  - ZoomDown(), 167
  - ZoomRestore(), 171
  - ZoomToggle(), 174

- interruptible 调用, 与 noninterruptible 相比, 113
- INTERVAL
  - 确定步骤之间的距离
  - 滑动对象时, 133–135
  - Initialize() 变量, 37–38
- Invisible()
  - 代码, 100
  - 与 Hide() 相比, 121
  - 工作原理/使用方法, 99
  - 概述, 98
  - 变量, 数组, 和 函数, 98
- iPad, 379
- iPhone, 379
- items 参数, DockBar(), 237

## J

- Java 应用, 与 JavaScript 相比, 14
- JavaScript
  - CSS 和, 14, 17–21
  - DOM 和, 14–17
  - 插件。参见 插件
  - 分号在, 21
- jEdit, 作为程序编辑器, 4

## K

- 键码, FromKeyCode() 返回名称的, 45–46
- 键盘, 记录按键, 43
- KEY_PRESS
  - CaptureKeyboard() 和, 44–45
  - GetLastKey() 和, 48
  - Initialize() 和, 37
  - WaitKey() 和, 194

## L

- labels 参数, GoogleChart(), 307
- 后进先出 (LIFO), 函数栈, 180
- lengths 参数, GoogleChart(), 307
- length 参数, CursorTrail(), 374
- LIFO (Last In First Out), 函数栈, 180
- Lightbox()
  - 代码, 294
  - 工作原理/使用方法, 291–293
  - 概述, 290
  - 变量, 数组, 和 函数, 291
- 折线图, 308
- <link> 标签, 使用包含样式表, 19
- Linux
  - 支持的程序编辑器, 4
  - 支持的 Web 浏览器, 2
  - Zend Server Community Edition 和, 4–5
- Locate()
  - 代码, 83
  - 工作原理/使用方法, 83
  - 概述, 82–83
  - 变量, 数组, 和 函数, 83
- 位置和尺寸插件
  - Center(), 94–95
  - CenterX(), 90–92
  - CenterY(), 92–93
  - GetWindowHeight(), 85–87
  - GetWindowWidth(), 84–85
  - GoToEdge(), 80–84
  - GoToEdge(), 87–90
  - Locate(), 82–83
  - Position(), 79–80
  - Resize(), 77–78
  - ResizeHeight(), 75–77
  - ResizeWidth(), 74–75
- loop 参数, PlaySound(), 311
- lower 参数, ValidatePassword(), 349
- lowtimeout 参数, CleanupString(), 352

## M

- Mac OSX
  - 支持的程序编辑器, 4
  - 支持的 Web 浏览器, 2
  - Zend Server Community Edition 和, 4–5
- MatrixToText()
  - 代码, 269–270
  - 工作原理/使用方法, 267–269
  - 概述, 265–266
  - 变量, 数组, 和 函数, 266–267
- max 参数
  - ResizeTextarea(), 343
  - ValidatePassword(), 349
- 菜单和导航插件
  - Breadcrumbs(), 246-248
  - BrowserWindow(), 248-256
  - ContextMenu(), 257-257
  - DialogBar(), 237-241
  - FoldingMenu(), 225-231
  - HoverSlideMenu(), 212-216
  - PopDown(), 216-219
  - PopToggle(), 222-225
  - PopUp(), 220-222
  - RollOver(), 242-246
- message 参数, FrameBust(), 335
- meta, DOM 网页对象, 15
- Microsoft Internet Explorer。参见 Internet Explorer (IE)
- min 参数
  - ResizeTextarea(), 343
  - ValidatePassword(), 349
- month 参数, ValidateCreditCard(), 354
- 鼠标
  - CaptureMouse() 插件显示位置, 40
  - CursorTrail(), 373-378
  - Deflate() 和 Relate() 附加到鼠标事件, 147
  - MOUSE_DOWN, Initialize() 变量, 36-37
  - MOUSE_IN, Initialize() 变量, 37
  - MOUSE_X 和 MOUSE_Y, Initialize() 变量, 37
- 鼠标
  - ColorFade() 用于, 273
  - Show() 和 Hide() 用于, 123
- 移动和动画插件
  - Deflate(), 141-147
  - DeflateBetween(), 153-156
  - DeflateToggle(), 151-153
  - Relate(), 147-149
  - Slide(), 308-311
  - SlideBetween(), 137-141
  - Zoom(), 156-167
  - ZoomDown(), 167-170
  - ZoomRestore(), 170-173
  - ZoomToggle(), 173-176
- msecs 参数
  - Billboard(), 301
  - BrowserWindow(), 250
  - ColorFade(), 273
  - ContextMenu(), 232
  - Deflate(), 142
  - DeflateBetween(), 154
  - DeflateToggle(), 151
  - DockBar(), 237
  - Fade(), 106
  - FadeBetween(), 120
  - FadeIn(), 118
  - FadeOut(), 115
  - Flip(), 197
  - FlyIn(), 279
  - FoldingMenu(), 226
  - HoverSlide(), 202
  - HoverSlideMenu(), 213
  - Lightbox(), 290
  - MatrixToText(), 266
  - PopDown(), 217
  - PopToggle(), 223
  - PopUp(), 220
  - PulsateOnMouseover(), 316
  - Relate(), 148
  - Slide(), 130, 133, 137
  - SlideBetween(), 137
  - Slideshow(), 295
  - TextReplay(), 283
  - TextToMatrix(), 258
  - TextToMatrix(), 270
  - TextType(), 262
  - ToolTip(), 369
  - Zoom(), 157
  - ZoomDown(), 167
  - ZoomRestore(), 171
  - ZoomToggle(), 174
- multi 参数, FoldingMenu(), 226

## N

- name 参数, ProcessCookie(), 322
- 导航插件。参见 菜单和导航插件
- 插件
- NextInChain()
  - 代码, 184
  - 工作原理, 180
  - 概述, 179
  - 变量, 数组, 和 函数, 179
- noninterruptible 调用, 与 interruptible 相比, 113
- No(X)
  - 代码, 54
  - 工作原理/使用方法, 53-54
  - 概述, 52-53
  - 变量, 数组, 和 函数, 53
- Notepad++, 作为程序编辑器, 3-4
- 通知, Alert() 和, 361
- num 参数, StrRepeat(), 67
- number 参数
  - ColorFade(), 273
  - Repeat(), 185
  - TextRipple(), 283
  - TextScroll(), 258
  - TextType(), 262
  - ValidateCreditCard(), 354
- O()
  - 代码, 31
  - 最深层级, 29-30
  - 工作原理, 25
  - 使用方法, 30
  - 概述, 24
  - 传递其他参数, 26
  - 传递数组, 26-28
  - 传递字符串或对象, 25-26
  - 处理其他参数, 29
  - 递归调用, 28-29
  - ResizeWidth() 使用其功能, 74
  - 变量, 数组, 和 函数, 24-25
- objects
  - 使用 Locate() 进行绝对定位, 82
  - 使用 Center() 水平和垂直居中, 94
  - 垂直使用 Center() 居中, 94
  - 使用 CenterX() 水平居中, 90
  - 使用 CenterY() 垂直居中, 92
  - 在不透明度值之间淡入淡出, 106
  - 在两张图像之间淡入, 119
  - 淡入, 116
  - 淡出, 114
  - 翻转, 200
  - 用于管理浏览器中对象水平和垂直偏移的函数, 54
  - 用于宽度和高度的函数, 56
  - 隐藏, 121-123
  - 使用 GoToEdge() 移动到浏览器窗口边缘, 87
  - 不透明度, 103
  - 使用 O() 传递, 25-26
  - 使用 GoTo() 定位, 80-81
  - 重新膨胀缩小的对象, 147
  - 调整高度, 75, 77
  - 调整宽度以选择高度和宽度, 73
  - 调整宽度, 74, 77
  - 恢复状态, 61
  - 将缩小的对象恢复到原始尺寸, 170
  - 保存状态, 61
  - 设置位置, 79
  - 显示, 123-125
  - 随时间缩小, 141
  - 滑入以创建动画效果, 130
  - 滑入以创建动画效果, 130
  - 在...之间切换, 137
  - 在淡入/淡出之间切换, 117
  - 在隐藏/显示之间切换, 126
  - 在缩小/取消缩小之间切换, 151
  - 在可见和不可见之间切换, 101
  - 在缩放选项之间切换, 173
  - 可见性, 98 到 100
  - 缩小到零尺寸, 167
  - 缩放, 156
- objects 参数, Billboard(), 301
- offset 参数
  - HoverSlide(), 202
  - HoverslideMenu(), 212
- onmouseout 事件, 150, 244
- onmouseover 事件, 150, 315
- onoff 参数, PreventAction(), 50
- onselectstart 事件, PreventAction() 应用于, 51-52
- opacity 参数, PulseOnMouseover(), 316
- Opacity()
  - 代码, 106
  - 工作原理/使用方法, 104-105
  - 概述, 103-104
  - 变量, 数组, 和 函数, 104
- opacity
  - 在不透明度值之间淡入淡出, 106
  - 在淡入过程中达到最终不透明度, 111
  - 设置对象不透明度, 103
  - 在淡入/淡出之间切换, 117
- opacity 参数, Lightbox(), 290

## P

- pad 参数
  - Flip(), 197
  - Zoom(), 157, 161
  - ZoomDown(), 167
  - ZoomRestore(), 171
  - ZoomToggle(), 174
- pad 边距, 174
- padding 参数, 176
- pass 参数, ValidatePassword(), 349
- 密码, 验证安全性。参见 ValidatePassword()




- path 参数, ProcessCookie(), 322
- Pause()
  - 代码, 193
  - 工作原理/使用方法, 192-193
  - 概述, 191-192
  - 变量、数组和函数, 192
- percent 参数
- GoToEdge(), 87
- Opacity(), 103
- PHP
  - 将 JavaScript 转换为, 21
  - 作为服务器端脚本语言, 4
- 饼图, 308
- 像素
  - 使用 GoTo() 定位对象, 80-81
  - 使用, 52-53
- 占位符功能, HTML5, 340
- PlaySound()
  - 代码, 313
  - 工作原理/使用方法, 312-313
  - 概述, 311
  - 变量、数组和函数, 312
- PHP 插件 (Nixon), 24
- 插件
  - Ajax。另见 Ajax (Asynchronous JavaScript and XML)
  - 用于警报和通知。另见 Alert()
  - 音频和视觉效果。另见 音频和视觉效果插件
  - 链式调用和交互。另见 链式调用和交互插件
  - 用于 Cookie。另见 ProcessCookie()
  - 用于版权。另见 RollingCopyright()
  - 核心。另见 核心插件
  - 用于光标拖尾。另见 CursorTrail()
  - 表单验证。另见 表单验证插件
  - 位置和尺寸。另见 位置和尺寸插件
  - 菜单和导航。另见 菜单和导航插件
  - 移动和动画。另见 移动和动画插件
  - 安全。另见 安全插件
  - 文本效果。另见 文本效果插件 工具提示。另见 ToolTip()
  - 用于触摸设备。另见 TouchEnable() 可见性。另见 可见性插件
- 插件，最佳用法
  - 选择程序编辑器, 3-4
  - 本书配套网站, 8
  - 下载和安装 Web 浏览器, 2-3
  - 修复错误和报告错误, 10-11
  - 插入到网页 head 部分, 10
  - 加载本书包含的所有插件, 9
  - 从本书包含的插件中加载单个插件, 9-10
  - 管理 Ajax, 4-6
  - 较旧版本的 Internet Explorer, 6-7
  - 摘要, 12
  - 等待网页加载后再运行, 11
- pluginjavascript.com
  - 本书配套网站, 8
  - 从中下载插件并向其报告错误, 10-11
- pop(), 180
- PopDown()
  - 代码, 219
  - 工作原理/使用方法, 218-219
  - 概述, 216-217
  - 变量、数组和函数, 217
- PopToggle()
  - 代码, 225
  - 工作原理/使用方法, 223-225
  - 概述, 222-223
  - 变量、数组和函数, 223
- PopUp()
  - 代码, 222
  - 工作原理/使用方法, 221-222
  - 概述, 220
  - 变量、数组和函数, 220
- Position()
  - 代码, 80
  - 工作原理/使用方法, 79-80
  - Locate() (结合 Position() 和 GoTo()), 82
  - 概述, 79
  - 变量、数组和函数, 79
- PostAjaxRequest()
  - 代码, 335
  - 工作原理/使用方法, 333-335
  - 概述, 332-333
  - 变量、数组和函数, 333
- PreventAction()
  - 代码, 52
  - 工作原理/使用方法, 50-52
  - 概述, 49-50
  - 变量、数组和函数, 50

- ProcessCookie()
  - 代码, 326
  - 工作原理/使用方法, 323-325
  - 概述, 322
  - 变量、数组和函数, 323
- 程序编辑器，选择, 3-4
- ProjectEmail()
  - 代码, 338
  - 工作原理/使用方法, 338
  - 概述, 337
  - 变量、数组和函数, 337
- prompt 参数, FieldPrompt(), 340
- promptColor 参数, FieldPrompt(), 340
- promptStyle 参数, FieldPrompt(), 340
- property 参数
  - O(), 24, 29
  - S(), 32
- PulseOn(), PulseOnMouseover() 的子函数, 317
- PulseOnMouseover()
  - 代码, 319-320
  - 工作原理/使用方法, 317-319
  - 概述, 315-316
  - 变量、数组和函数, 316
- punct 参数, ValidatePassword(), 349
- push(), 180
- Px()
  - 代码, 54
  - 工作原理/使用方法, 53-54
  - 概述, 52-53
  - 变量、数组和函数, 53
- 勾股定理, Slide() 插件用于计算距离, 132-133

## R

- random 参数, Billboard(), 301
- 递归调用, 与 O() 一起使用, 28-29
- Relate()
  - 代码, 150-151
  - 与 DeflateBetween() 一起使用, 154
  - DeflateToggle() 结合 Deflate() 和 Relate(), 152
  - 工作原理/使用方法, 149-150
  - 概述, 147-148
  - 变量、数组和函数, 148
- Repeat()
  - 代码, 186
  - 工作原理/使用方法, 185-186
  - 概述, 185
  - 变量、数组和函数, 185
- replace()), NoPx() 使用 JavaScript
- replace(), 53
- ReplaceAlert() 另见 Alert()
  - 代码, 368
  - 工作原理/使用方法, 368
  - 概述, 367
  - 变量、数组和函数, 368
- Resized()
  - 代码, 78
  - 工作原理/使用方法, 78
  - 概述, 77-78
  - 变量、数组和函数, 78
- ResizeHeight()
  - 代码, 77
  - 工作原理/使用方法, 76-77
  - 概述, 75-76
  - 变量、数组和函数, 76
- ResizeTextarea()
  - 代码, 346
  - 工作原理/使用方法, 345-346
  - 概述, 343-344
  - 变量、数组和函数, 344
- ResizeWidth()
  - 代码, 75
  - 工作原理/使用方法, 74-75
  - 概述, 74
  - 变量、数组和函数, 74
- RestoreState()
  - 代码, 65
  - 工作原理/使用方法, 64-65
  - 概述, 63
  - 变量、数组和函数, 64
- 波纹效果。另见 TextRipple()
- rol 参数, RollOver(), 242
- ro2 参数, RollOver(), 242
- RollCheck(), RollOver() 的子函数, 244
- RollingCopyright()
  - 代码, 361
  - 工作原理/使用方法, 360-361
  - 概述, 360
  - 变量、数组和函数, 360
- RollOver()
  - 代码, 245-246
  - 工作原理/使用方法, 242-245
  - 概述, 242
  - 变量、数组和函数, 242

## S

- S()
  - 代码, 34-35
  - GoTo() 参数使用其功能, 81
  - Hide() 和, 122
  - 工作原理/使用方法, 33-34
  - Invisible() 和, 99
  - 概述, 31-32
  - Position() 使用其功能, 79
  - ResizeWidth() 使用其功能, 74-75
  - Show() 和, 124
  - 变量、数组和函数, 32
- Visual() 和, 100
- Safari, 下载, 2
- SaveState()
  - 代码, 63
  - 工作原理/使用方法, 62-63
  - 概述, 61
  - 变量、数组和函数, 62
- 散点图, 308
- 滚动事件, CaptureMouse() 和, 42
- 滚动文本。另见 TextScroll()
- SCROLL_X 和 SCROLL_Y Initialize()
  - 变量, 37
- seconds 参数, ProcessCookie(), 322
- secure 参数, ProcessCookie(), 322
- 安全
  - 使网页脱离框架。另见 FrameBurst()
  - 垃圾邮件防护。另见 ProjectEmail()
  - 验证信用卡。另见 ValidateCreditCard()
  - 验证密码。另见 ValidatePassword()
  - ValidatePassword()
- 选择事件, 使用 PreventAction() 防止, 49
- 分号 (;), 在 JavaScript 中, 21
- Show()
  - 代码, 125
  - 工作原理/使用方法, 124-125
  - 概述, 123
  - 变量、数组和函数, 124
- showing 参数
  - HoverSlide(), 202
  - HoverSlideMenu(), 212
- 缩小对象
  - 爆炸，缩小的对象恢复到原始尺寸, 147
  - 随时间推移, 141
  - 在缩小/取消缩小之间切换, 151
- size 参数, ToolTip(), 369
- Slide()
  - 计算每个步骤的距离, 133-134
  - 代码, 136-137
  - 工作原理, 131-132
  - 使用方法, 135-136
  - 概述, 130
  - 执行滑动, 134-135
  - 使用勾股定理计算距离, 132-133
  - 设置重复中断, 134
  - 变量、数组和函数, 131
- Slide(s)
  - 代码, 141
  - 工作原理/使用方法, 138-140
  - 概述, 137
  - 变量、数组和函数, 138
- SlideIn(), HoverSlide() 的子函数, 205-206
- SlideOut(), HoverSlide() 的子函数, 206
- slideshow()
  - 代码, 299-300
  - 工作原理/使用方法, 296-299
  - 概述, 295
  - 变量、数组和函数, 295-296
- 幻灯片放映
  - 交换效果和, 153-154
  - 过渡效果, 119
- 音效。另见 音频和视觉效果插件
- spaces 参数, CleanupString(), 352
- start 参数
  - Fade(), 106
  - RollingCopyright(), 360
- StartTE(), TouchEnable() 的子函数, 381
- 状态
  - 恢复对象状态, 63
  - 保存对象状态, 61
- state 参数
  - CursorTrail(), 379
  - TouchEnable(), 379
- StopTE(), TouchEnable() 的子函数, 382
- str 参数, StrRepeat(), 67
- string 参数, CleanupString(), 352
- 字符串
  - 工作原理/使用方法, 65-66
  - 操作函数。另见 CleanupString()
  - 使用 O() 传递, 25-26
  - 基于前一个字符串重复字符串, 67
- StrRepeat()
  - 代码, 68
  - 工作原理/使用方法, 68
  - 概述, 67
  - 变量、数组和函数, 67





style.position 属性, CSS, 79
style.visibility 属性, CSS, 99–100
交换效果
- 通过收缩一个并膨胀另一个, 153–154
- SlideBetween() 的参数, 137

## T

tcolor 参数, GoogleChart(), 306
文本效果插件
- ColorFade(), 273–279
- FlyIn(), 279–283
- MatrixToText(), 265–270
- moveTo(), 258
- TextRipple(), 283–288
- TextScroll(), 258–261
- TextToMatrix(), 270–273
- TextType(), 262–265
表单上的文本区域字段，调整大小。参见 ResizeTextarea()
text 参数, ToolTip(), 369

### TextRipple()
- 代码, 287–288
- 工作原理/使用方法, 285–287
- 概述, 283–284
- 变量、数组和函数, 284–285

### TextScroll()
- 代码, 261
- 工作原理/使用方法, 259–261
- 概述, 258
- 变量、数组和函数, 258–259

### TextToMatrix()
- 代码, 272–273
- 工作原理/使用方法, 271–272
- 概述, 270
- 变量、数组和函数, 271

### TextType()
- 代码, 265
- 工作原理/使用方法, 263–264
- 变量、数组和函数, 262

timeout 参数, ToolTip(), 369

title 参数, ToolTip(), 368
title 参数, GoogleChart(), 306
title, DOM 网页对象, 15
toA() 参数, Zoom(), 157

### ToolTip()
- 代码, 372–373
- 工作原理/使用方法, 370–372
- 概述, 368–369
- 变量、数组和函数, 369–370

ToolTipHide(), ToolTip() 的子函数, 371

触摸设备, 379

### TouchEnable()
- 代码, 383–384
- 工作原理/使用方法, 380–382
- 概述, 379
- 变量、数组和函数, 380

tow 参数, Zoom(), 156
玩具故事, Slider(), 130, 132–134
过渡
- Fade(), 109
- FadeBetween(), 119
try {} catch(), 用于测试和捕获错误, 30
tsize 参数, GoogleChart(), 307

type 参数
- BrowserWindow(), 250
- ContextMenu(), 232
- FoldingMenu(), 226
- GoogleChart(), 307
- Locate(), 82
- PopDown(), 217
- PopToggle(), 223
- PopUp(), 220
- Position(), 79
- PreventAction(), 50
打字机模拟。参见 TextType()

## U

upper 参数, ValidatePassword(), 349
upperToLower 参数, CleanupString(), 352
url 参数
- GetAjaxRequest(), 330
- PostAjaxRequest(), 333

## V

### ValidateCreditCard()
- 代码, 356–358
- 工作原理/使用方法, 354–356
- 概述, 353–354
- 变量、数组和函数, 354

### ValidateEmail()
- 代码, 348–349
- 工作原理/使用方法, 347–348
- 概述, 346–347
- 变量、数组和函数, 347

### ValidatePassword()
- 代码, 351
- 工作原理/使用方法, 350–351
- 概述, 349
- 变量、数组和函数, 350

- 表单验证。参见 表单验证
- 插件
- value 参数
  - Alert(), 362
  - O(), 24, 29
  - ProcessCookie(), 322
  - So(), 32
- 变量
  - Alert(), 363
  - Billboard(), 301
  - Breadcrumbs(), 246
  - BrowserWindow(), 250-251
  - CallBack(), 179
  - CaptureKeyboard(), 44
  - CaptureMouse(), 41
  - Center(), 94
  - CenterX(), 91
  - CenterY(), 93
  - Chain(), 179
  - CleanupString(), 352
  - ColorFade(), 274
  - ContextMenu(), 233
  - CreateAjaxObject(), 327
  - GetFormTrain(), 374-375
  - DecTrain()
  - DecFade(), 142-143
  - DefaultBetween(), 154
  - DeflateToggle(), 152
  - DockBar(), 238
  - EmbedYouTube(), 314
  - Fade(), 107
  - FadeBetween(), 120
  - FadeIn(), 116
  - FadeOut(), 115
  - FadeToggle(), 118
  - FieldPrompt(), 341
  - Flip(), 197-198
  - FlyIn(), 280
  - FoldingMenu(), 226
  - FrameRate(), 336
  - GetKeyCode(), 46
  - GetAjaxRequest(), 331
  - GetLastKey(), 48
  - GetWindowHeight(), 86
  - GetWindowWidth(), 84
  - Initialize() 的全局字符串变量, 38
  - GoogleChart(), 308
  - GoTo(), 81
  - GoToEdge(), 88
  - H(), 57
  - HexDec(), 69
  - Hide(), 121-122
  - HideToggle(), 126
  - HoverSlide(), 203
  - HoverSlideMenu(), 213
  - Html(), 60
  - 使用 InsVars() 包含在文本字符串中, 65-66
  - Index(), 36-38
  - InsVars(), 65-66
  - Invisible(), 98
  - Lightbox(), 291
  - Locate(), 83
  - MatrixToText(), 266-267
  - NextInChain(), 179
  - NoPx(), 53
  - O(), 24-25
  - Opacity(), 104
  - Pause(), 192
  - PlaySound(), 312
  - PopDown(), 217
  - PopToggle(), 223
  - PopUp(), 220
  - Position(), 79-80
  - PostAjaxRequest(), 333
  - PreloadImage(), 50
  - ProcessCookie(), 323
  - ProjectEmail(), 337
  - PulsateOnMouseover(), 316
  - Px(), 53
  - Reflate(), 148
  - Repeat(), 185
  - ReplaceAlert(), 368
  - Resize(), 78
  - ResizeHeight(), 76
  - ResizeTextarea(), 344
  - ResizeWidth(), 74
  - RestoreState(), 64
  - 滚动版权(), 360
  - RollOver(), 242
  - So(), 32
  - Sound(), 62
  - Show(), 124
  - Slide(), 131
  - SlideBetween(), 138
  - Slideshow(), 295-296
  - StrRepeat(), 67
  - TextRipple(), 284-285
  - TextScroll(), 258-259
  - TextToMatrix(), 271
  - TextType(), 262
  - ToolTip(), 369-370

变量（续）
- TouchEnable(), 380
- ValidateCreditCard(), 354
- ValidateEmail(), 347
- ValidatePassword(), 350
- VisibilityToggle(), 102
- Visible(), 100
- Wait(), 57
- WaitKey(), 194
- While(), 187
- X(), 55
- Y(), 55
- Zoom(), 157-158, 160
- ZoomDown(), 168
- ZoomRestore(), 171
- ZoomToggle(), 174

video 参数, EmbedYouTube(), 314

视频效果。参见 音频和视觉效果插件

可见性插件
- Fade(), 106-114
- FadeBetween(), 119-121
- FadeIn(), 116-117
- FadeOut(), 114-115
- FadeToggle(), 117-119
- Hide(), 121-123
- HideToggle(), 126-128
- Invisible(), 98-100
- Opacity(), 103-106
- Show(), 123-125
- VisibilityToggle(), 101-103
- Visible(), 100-101

### VisibilityToggle()
- 代码, 103
- 工作原理/使用方法, 102-103
- 概述, 101-102
- 变量、数组和函数, 102

### Visible()
- 代码, 101
- 工作原理/使用方法, 100-101
- 概述, 100
- 变量、数组和函数, 100

视觉辅助，CursorTrail() 作为, 373

### W()
- 代码, 59
- 工作原理/使用方法, 57-59
- 概述, 56-57
- 变量、数组和函数, 57

w & h 参数, BrowserWindow(), 250

参数
- ContextMenu(), 232
- Deflate(), 141
- DeflateBetween(), 154
- DeflateToggle(), 151
- Flip(), 197
- FlipMenu(), 226
- PopDown(), 217
- PopToggle(), 223
- PopUp(), 220
- Reflate(), 148
- Zoom(), 156
- ZoomDown(), 167
- ZoomRestore(), 171
- ZoomToggle(), 174

wait 参数
- Billboard(), 301
- Pause(), 192
- Slideshow(), 295

### WaitKey()
- 代码, 196
- 工作原理/使用方法, 194-196
- 概述, 193
- 变量、数组和函数, 194

Web 2.0
Web 浏览器
- 确定当前浏览器, 38
- 下载和安装, 2-3
- 获取浏览器窗口高度, 85
- 获取浏览器窗口宽度, 84
- JavaScript 支持, 2
- 管理水平和垂直偏移
- 对象, 54
- 按浏览器类型划分的市场份额, 6
- 移动到浏览器窗口边缘, 86
- 较旧版本的 Internet Explorer, 6-7

网页
- 使用 O() 访问元素, 30
- 为其添加样式, 18
- 将插件插入到 head 部分, 2-3
- 其中的对象, 14-16
- 在页面加载完成前等待再运行
- 插件, 11
- 网站，本书配套网站, 8
what 参数, ColorFade(), 273
where's 参数
- DockBar(), 237
- GoToEdge(), 87
- HoverSlide(), 201
- HoverSlideMenu(), 212

### While()
- 代码, 191
- 工作原理, 187-189
- 使用方法, 189-191
- 概述, 186-187
- 变量、数组和函数, 187

### 宽度
- 对象宽度的函数, 56
- 获取浏览器窗口宽度, 84
- 调整对象宽度, 74, 77

width 参数
- EmbedYouTube(), 314
- Resize(), 78
- ResizeWindow(), 74

窗口对象，在 DOM 中, 14

Windows PC
- 支持的程序编辑器, 4
- 支持的 Web 浏览器, 2
- Zend Server Community Edition 和, 4-5

## X

### X()
- 代码, 56
- 工作原理/使用方法, 55-56
- 概述, 54-55
- 变量、数组和函数, 55

x & y 参数, BrowserWindow(), 249

x 参数
- FlyIn(), 279
- GoTo(), 79
- Locate(), 83

## Y

### Y()
- 代码, 56
- 工作原理/使用方法, 55-56
- 概述, 54-55
- 变量、数组和函数, 55

y 参数
- FlyIn(), 279
- GoTo(), 79
- Locate(), 83

year 参数, ValidateCreditCard(), 354

YouTube 视频，显示。参见 EmbedYouTube()

## Z

Zend Server Community Edition (CE), 4-6
ZeroToFF(), ColorFade() 的子函数, 276
ZINDEX, Initialize() 变量, 37

### Zoom()
- 检查完成情况, 162
- 代码, 165-167
- DockBar() 插件调用, 161-162
- DoZoom() 子函数, 160-161
- Dock() 子函数, 121
- Hide() 与其配合使用, 121
- 工作原理, 158-159
- 使用方法, 164-165
- 概述, 156-157
- 设置变量, 160
- SlideBetween() 参数, 165-167
- 变量、数组和函数, 157-158
- 当 pad 参数为 true 时, 161
- 缩放未进行中/缩放进行中, 159
- ZoomPad() 子函数, 162-163

### ZoomDown()
- 代码, 170
- 工作原理/使用方法, 168-170
- 概述, 167
- 变量、数组和函数, 168

ZoomIn(), 子函数（作为 ZoomPad() 的配套），Zoom() 的子函数, 162-163

### ZoomRestore()
- 代码, 173
- 工作原理/使用方法, 171-173
- 概述, 170-171
- 变量、数组和函数, 171

### ZoomToggle()
- 代码, 176
- 工作原理/使用方法, 174-176
- 概述, 173-174
- 变量、数组和函数, 174

