# 绝对初学者的 PHP 6／MySQL 编程





献给 Heather、Elizabeth、Matthew、Jacob 和 Benjamin，以及所有称我为“老师”的人。

## 致谢

首先，我感谢我的主和救主耶稣基督。

Heather，你对这些书的付出总是比我更多。感谢你的爱与支持。感谢 Elizabeth、Matthew、Jacob 和 Benjamin 理解爸爸为什么一直在打字。

感谢开源社区创造了 PHP 和 MySQL 等优秀的免费软件。

感谢 Stacy Hiquet 对本及其他项目的持续支持与鼓励。感谢 Mitzi Koontz 将本项目推向完成，并感谢 Jenny Davidson 担任项目编辑的工作。特别感谢 Matt Telles 出色的技术编辑工作。没有你，本书将远不如现在这么出色。

感谢所有参与前两个版本工作的人。你们的辛勤工作为可能更出色的成果奠定了基础。

感谢参与本书制作的众多 Course Technology PTR 团队成员。

衷心感谢多年来的我的学生，以及从第一版开始就反馈意见和建议的许多人。感谢你们对我手稿的耐心，帮助我发现许多错误，并提供宝贵建议。我从你们那里学到的东西，和你们从我这里学到的一样多。

## 关于作者

Andy Harris 的教学生涯始于一名高中特殊教育教师。在此期间，他自学了足够的计算机知识，以便从事兼职计算机咨询和数据库工作。20世纪80年代末，他开始以兼职方式在大学层面教授计算机课程。自1995年以来，他一直是印第安纳大学/普渡大学印第安纳波利斯分校计算机科学系的全职讲师，担任高级讲师，教授多种编程语言的课程。他的主要兴趣包括Web开发、PHP、Java、游戏编程、虚拟现实、便携设备和流媒体。他就这些及其他技术话题撰写了大量书籍。

由互联网档案馆于2022年数字化
资金由 Kahle/Austin Foundation 提供

https://archive.org/details/php6mysqlprogram0000harr


## 简介

计算机编程常常被视为一项困难而深奥的技能。编程语言困难且复杂，超出了普通人的能力范围。然而，万维网的出现在某种程度上改变了这一状况。为全世界查看而构建和发布网页相当容易。网页语言相当简单，且有众多应用程序可协助制作静态页面。每位网页作者总会在某个时刻开始梦想能够真正发挥作用的页面。用于构建页面的简单 HTML 语言提供了构建表单的诱人能力，但无法处理用户在这些表单中输入的信息。

通常，开发人员拥有数据库或其他某种动态信息，希望以某种方式将其附加到网页上。即使是 JavaScript 之类的语言在这些情况下也不尽如人意。CGI 接口被设计为解决此问题的早期方案，但 CGI 本身可能令人困惑，而与 CGI 一起使用的语言（尤其是 Perl）非常强大，但对初学者来说令人困惑。

PHP 是一种了不起的语言。它旨在与 Web 服务器协同工作，可执行文件管理和数据库访问等关键工作。它相对容易学习和理解，并可嵌入到网页中。它与更难的语言一样强大，拥有许多令人印象深刻的扩展，可为语言添加新功能。

在本书中，我将教你如何编写计算机程序。我不指望你有任何先前的编程经验。你将使用 PHP 语言学习编程。尽管 PHP 本身是一种非常专业的语言（旨在增强网页），但你通过这种语言学习的概念可以扩展到许多其他编程环境中。

只要可能，我都会使用游戏作为示例程序。每章首先演示一个简单的游戏或消遣。我通过一系列简单的示例程序向你展示编写该游戏所需的所有技能。在章末，我再次展示该游戏，这次是通过查看代码，到那时你将能够理解。游戏具有激励性，并且常常给程序员带来特殊的挑战。所介绍的概念同样适用于现实世界的应用程序。




我已更新第三版，以跟上 Web 开发和语言的重要趋势。

首先，我已将所有网页更改为完全符合 XHTML 1.0 严格标准。这使得网页更有可能在多个浏览器中工作，并简化了 PHP 编码，因为布局完全由层叠样式表（CSS）完成，PHP 输出通常比早期版本简单得多。

我还添加了 PHP 6 的新功能，包括广泛使用过滤技术以安全地检索数据。我已移除所有不再受 PHP 支持的 PHP 函数。我还修改了 SQL 代码，以利用 MySQL 5.0 的一些新功能。

编程不是你仅通过阅读就能学会的技能。你必须编写代码才能真正理解正在发生的事情。我鼓励你在家动手实践。查看随附光盘上的代码。亲自运行程序。尝试修改代码并查看其工作原理。制作程序的新变体以满足你自己的需求。

# 探索环境

网页很有趣，但它们本身只是文档。你可以使用 PHP 向网页添加代码，使其能够做更多事情。像 PHP 这样的脚本语言可以将你的网站从静态文档转变为交互式应用程序。在本章中，你将学习如何向网页添加基本的 PHP 功能。你还将学习如何做这些事情：

- 下载并安装 Apache
- 下载并安装 PHP
- 配置 Apache 以识别 PHP 6.0
- 配置 PHP 以运行本书使用的扩展（包括 MySQL 和 XML）
- 确保系统上安装了 PHP
- 运行 PHP 安装的基本诊断检查
- 向网页添加 PHP 代码

你的第一个程序可能不会获得任何 Web 奖项，但它让你超越了常规 HTML 能做到的事情。图 1.1 展示了每日提示页面，该页面提供友好、有用的建议。

![](img/0491b556bd59d854a92ff3f00714cc3a_23_0.png)

图 1.1 每日提示看起来可能很简单，但它是一项技术奇迹。它具有 HTML 层叠样式表和 PHP 代码。

你可以不使用像 PHP 这样的技术来编写这种页面，但该程序比表面上看起来要复杂一些。提示实际上根本没有嵌入网页中，而是存储在一个完全独立的文件中。该程序将这个独立的文件集成到 HTML 页面中。页面所有者可以通过编辑包含提示的文本文件，非常轻松地更改每日提示。

> ## 现实世界
> 
> 每日提示页面说明了当今 Web 编程中最热门的概念之一：内容管理系统。这种结构允许程序员设计网站的通用布局，但将内容与页面设计隔离开来。页面所有者（可能不了解如何直接修改网页）可以轻松更改文本文件，而不会泄露维持网站运行的代码。你将在第 8 章“XML 和内容管理系统”中学习如何构建功能齐全的内容管理系统。

你应该先复习一下 XHTML 技能。很快，你就会编写生成网页的程序，因此你需要对 HTML/XHTML 编码非常熟练。

如果你通常使用纯文本编辑器编写所有网页，那么你应该没问题。如果你倾向于依赖 Microsoft FrontPage 或 Macromedia Dreamweaver 等高端工具，你应该暂时放下这些工具，并确保你能手写出可靠的 HTML。你应该知道如何使用现代标准（首选 XHTML 1.0 严格标准）构建标准网页，包括表单元素和层叠样式表（CSS）。如果你需要复习，请参阅我网站上的示例：http://www.aharrisbooks.net。

本书早期版本使用 HTML 4.0，但对于本版，我已完全改用 XHTML 1.0 严格标准。出于多种原因，该标准是一项重大改进：

- 如果你使用 validator.w3.org 上的验证器之类的工具，你会立即知道你的页面是否存在可能日后造成重大问题的 XHTML 错误。
- XHTML 不允许任何格式标签（如 <font> 和 <center>）。所有格式都在 CSS 代码中完成。
- 你的程序创建的 XHTML 会更干净，因为它不会包含格式标签。
- 表格不再用于布局，因此你的 PHP 程序将更容易编写。

## 在 Web 服务器上编程

互联网的核心在于各种计算机之间的通信。互联网的主流模型是客户端和服务器的概念。你可以通过想象一家汽车餐厅（drive-through restaurant）来更好地理解这一点。当你开车到小喇叭前时，一个听不太清的声音询问你的订单。你点了一份“胆固醇汉堡大餐”，青少年把食物打包好。你开上前，用钱换取餐点，然后开车离开。与此同时，青少年等待下一位顾客出现。

互联网的工作方式与这个模型非常相似。名为 Web 服务器的大型永久计算机托管网页和其他信息。它们很像汽车餐厅。用户使用 Web 浏览器访问 Web 服务器。数据被交换，用户可以在 Web 浏览器上阅读信息。

这个模型有趣的地方在于，交互不必止步于此。由于客户端（用户）机器是一台计算机，它可以接收指令。通常，JavaScript 语言将特殊指令存储在网页中。这些指令（如 HTML 代码本身）在服务器上没有任何意义。一旦页面到达客户端机器，浏览器就会解释 HTML 代码和任何其他 JavaScript 指令。

虽然大部分工作都转移到了客户端，但这种客户端方法也有一些缺点。设计为在 Web 浏览器内工作的程序通常在能做的事情方面受到很大限制。客户端 Web 程序通常无法访问用户的打印机或磁盘驱动器。仅这一限制就阻止此类程序执行互联网上许多最有用的工作，例如数据库连接和用户跟踪。

服务器也是一台计算机；可以编写设计为在服务器而非客户端上运行的程序。这种安排有许多优势：

- 服务器端程序在功能强大的 Web 服务器计算机上运行。
- 服务器可以自由处理文件和数据库。
- 返回给用户的代码是纯 XHTML，可以在任何 Web 浏览器上显示。

## 安装 PHP 和 Apache

PHP 只有在配置为 Web 服务器的计算机上运行时才有趣。无论如何，你都需要访问一台至少包含三个组件的计算机：PHP 解释器、Web 服务器（例如 Apache 或 Microsoft IIS）和某种数据库管理系统（通常是 MySQL）。

## 使用现有服务器

对大多数人来说，没有必要在家中运行自己的活跃 Web 服务器。有许多免费和廉价的 Web 主机可用，提供 PHP 托管。利用这些服务有多种原因：

- 安装服务器可能很麻烦。如你在本章中将看到的，搭建 Web 服务器涉及很多内容，如果可能，最好让别人来做这项工作。
- 大多数宽带协议禁止服务器。如果你使用标准家庭宽带服务（DSL 或有线电视），你可能已在合同中同意不运行 Web 服务器。（这些连接的上传速度通常会被限制，以阻止运行服务器。）
- 服务器需要一个永久地址。当计算机连接到互联网时，它会获得一个称为 IP 地址的特殊编号。家庭连接经常更改此地址，如果你是 Web 客户端，这没问题，但对于服务器应用程序来说则不可接受。
- 运行服务器会带来一些安全风险。运行 Web 服务器并不十分危险，但你增加了漏洞。作为初学者，你可能暂时不想担心这个风险。
- 运行 Web 服务器是一项 24/7 的承诺。人们会依赖你的服务器始终可用。你不能只是想玩游戏时就把它关掉。你可能不应该在一台还要做其他事情的机器上运行一个正常工作的 Web 服务器。




- 专业的 Web 托管非常划算（通常是免费的）。搜索免费 PHP 托管，你会找到几十个提供免费 PHP 和 MySQL 托管的网站。其中一些服务甚至不嵌入广告。你可以以非常低的价格（通常每月不到 10 美元）升级到商业网站以获得更多功能。托管服务非常划算。

- 你最终会想要一个域名。你可能希望为你的服务拥有一个域名（这样人们可以输入它而不是 IP 地址），而托管服务通常包括域名搜索和注册服务。

撰写本文时（2008 年 5 月），没有商业服务器使用 PHP 6，但如果你找到一台运行 PHP 5 的服务器，它仍然应该能够运行本书中的所有代码。

随着你在本书中不断深入，你将运行数据库应用程序，因此你还需要安装 MySQL 数据库。请寻找 MySQL 5.0 或更高版本，因为它具有一些早期版本中没有的重要功能。

如果服务支持 phpMyAdmin 也很有用，phpMyAdmin 是第 9 章“使用 MySQL 创建数据库”中描述的数据库管理系统。（几乎所有提供 MySQL 支持的服务器都使用此工具。）

## 安装你自己的开发环境

即使你可以访问在线 Web 服务器，你可能也想为开发构建一个练习服务器。这种方法有很多优点：

- 你可以精确控制所安装服务器的配置。你可以对其进行调整，使所有想要的选项都启用，而不需要的功能都禁用。（我将在本章后面的“告诉 Apache 关于 PHP”部分中介绍如何操作。）

- 你可以在不向全世界暴露程序的情况下进行测试。安装本地服务器时，通常只有你自己可以访问它。这样，在你准备好公开之前，别人就不会窥探你的工作。

- 与配置远程服务器相比，配置开发环境以使用本地服务器更容易。

- 工作时不需要连接到 Web。如果你没有高速连接，这一点尤其重要。

大多数 PHP 开发人员在本地（开发）服务器上创建程序，该服务器不暴露在互联网上，然后将可用程序转移到远程（生产）服务器以启动应用程序。

但是，安装 Web 服务器（及其相关程序）可能很复杂。有很多变量，而且很多事情可能出错。

构建自己的 PHP 开发系统需要几个组件。PHP 开发通常使用称为 LAMP（Linux、Apache、MySQL 和 PHP）或 WAMP（Windows、Apache、MySQL 和 PHP）的系统。

![](img/0491b556bd59d854a92ff3f00714cc3a_27_0.png)

如果你运行的是 Linux，那么系统很可能已经安装了所有内容，你只需配置并启用它们即可。出于这个原因，在本次讨论中，我假设你正在使用 Windows XP 系统。请查看随软件组件提供的各种帮助文档，以获取在其他操作系统上安装的帮助。

要让系统运行起来，你需要以下组件。

## Web 服务器

Web 服务器是允许计算机托管网页的软件。撰写本文时，最流行的 Web 服务器是 Apache，这是一个开源产品，可在 Windows、Linux 以及几乎所有其他操作系统上运行。Web 服务器让你可以从本地计算机编写和测试程序，其运行方式与在互联网上看到的完全相同。

## PHP 环境

PHP 环境是一系列程序和库文件。这些程序很不寻常，因为用户从不直接运行它们。相反，用户从 Web 服务器请求 PHP 程序，服务器调用 PHP 来处理文件中的指令。然后 PHP 返回 HTML 代码，用户在浏览器中看到该代码。本书使用 PHP 6.0 编写，尽管大部分代码在早期版本的 PHP 上也能正常工作。

尽管本书中的代码通常可以在早期版本的 PHP 上运行，但早期版本的 PHP 编写的代码并不总能在 PHP 6 上运行。这很不寻常，因为许多语言都致力于向后兼容。PHP 6 修复了大量安全漏洞；因此，早期版本编写的许多代码需要进行修改。我将在书中这些变化出现时指出它们。

## 数据库环境

与数据库交互是 PHP 最强大的用途之一。因此，你需要在系统中安装至少一个数据库引擎。本书中，你将使用 MySQL 和 SQLite。我将在第 9 章中更全面地介绍这些软件包的安装和使用，因为你要到那时才需要它们。

## 编辑器

准备某种编辑器来处理你的代码。你可以使用 Notepad，但你可能想要更强大的工具。有许多免费和商业的 PHP 编辑器可用。PHP 有几个出色的免费编辑器，包括：

- Aptana—基于著名的 Eclipse Java 编辑器的开源程序。附带一个非常强大的 PHP 插件，具有语法着色、语法补全以及直接在编辑器中预览程序的功能。特别适用于 AJAX 开发，因为它内置了对 XHTML、CSS、JavaScript 和许多流行 AJAX 库的支持。

- Maguma Open Studio—另一个功能强大的 PHP 编辑器，具有许多专业功能。可以直接链接到本地服务器，或用于编辑远程服务器上的 PHP 文件。语法着色和补全以及其他良好功能也是默认设置的一部分。

- DevPHP—一个开源 IDE，内置 PHP 文档集成、页面预览、语法着色和补全以及许多其他非常有用的工具。

当然，你可以使用任何纯文本编辑器来构建 PHP 文件。Notepad 可以完成工作，但它不具备许多支持功能。如果你偏好文本编辑器，可以考虑增强型程序员编辑器，如 notepad++ 或老牌工具：VI/VIM 和 EMACS。

我已将所有这些编辑器的副本包含在随本书附带的 CD-ROM 中。

## 使用 XAMPP 安装

可以手动安装所需的所有功能，但过程痛苦且耗时。使用预配置的安装包要容易得多。我最喜欢的是 XAMPP，它根据 GPL 许可证发布。Windows 版本包括以下功能：

- Apache Web 服务器
- PHP 编程语言
- MySQL 关系数据管理器
- PHPMyAdmin 数据库管理包
- Mercury Mail 邮件服务器
- 帮助你配置和运行软件的控制面板应用程序
- 一些其他语言和软件包

XAMPP 有适用于所有主要平台的版本。每个版本包含类似的程序集，但具体细节因平台而异。有一个适用于 Mac 的 XAMPP 版本，运行效果很好。

XAMPP 的安装就像其他应用程序一样。它有一个安装脚本，引导你完成整个过程。完成后，所有内容都已安装，各组件已经配置为相互通信。

> 编写本书时，PHP 6 仍处于测试阶段，因此目前未包含在 XAMPP 中。请寻找包含 PHP 6 的 XAMPP 版本。如果尚未提供，请安装最新版本（带 PHP 5）。本书中的大多数程序在 PHP 5 上运行都非常好。如果你在测试结束前确实必须在系统上安装 PHP 6，请参阅“升级到 PHP 6”部分。

XAMPP 可在 http://www.apachefriends.org/en/xampp.html 上找到。

## 启动你的服务器

安装 XAMPP 后，在安装 XAMPP 的目录中找到 XAMPP 控制器（xampp-control.exe）。你会频繁使用此程序，因此可能希望在桌面上为其创建快捷方式。它看起来如图 1.2 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_29_0.png)

**图 1.2**
XAMPP 控制器应用程序。

单击 Apache 旁边的“开始”按钮启动 Web 服务器。如果你希望 Apache 始终运行，请单击“Svc”复选框。如果一切顺利，“开始”按钮的标题将更改为“停止”，并且你会看到一个标有“运行”的小标签。你可以使用此应用程序打开或关闭 XAMPP 的所有主要功能。目前，你只需要 Apache，但开启 MySQL 也没有坏处。

要测试你的服务器，请打开 Web 浏览器，并键入以下 URL：

```
http://localhost
```

如果一切顺利，你将看到类似图 1.3 的页面。





![](img/0491b556bd59d854a92ff3f00714cc3a_30_0.png)

图 1.3 选择英语语言后的 XAMPP 欢迎界面。

## 检查安全设置

主 XAMPP 页面上有一个安全链接。使用此链接可查看服务器的当前安全设置。图 1.4 展示了此过程。

![](img/0491b556bd59d854a92ff3f00714cc3a_30_1.png)

图 1.4 检查服务器的安全性。

您可以使用提供的链接让 XAMPP 自动修复两个常见的安全问题。这样您可以更改 MySQL 数据库的默认密码，并为 XAMPP 目录添加密码。执行这两项基本安全步骤是个非常好的主意，如图 1.5 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_31_0.png)

**图 1.5** 为服务器添加密码。

除了这些基本更改之外，您应该在机器上运行防火墙（随 Windows 自带的防火墙只是最低限度），以防止任何外部访问您的服务器。请记住，本地服务器仅用于开发。您不希望外部人员能够访问它，并可能更改您的数据或以您的名义造成麻烦。

> 当我运行开发服务器时，我通常会移除索引页面，以便可以查看目录列表，并通过服务器浏览 htdocs 目录。通常，在我准备将项目发布到世界时，我会添加一个 index.html 页面。

### 配置 Apache

Apache 通过一系列带有大量注释的文本文件进行配置。在 Apache 目录的 conf 目录中查找名为 httpd.conf 的文件。这是 Apache 的主配置文件。您不需要大幅更改此文件，但如果您想（例如）添加域名，这就是要修改的文件。

## 运行本地服务器

XAMPP 目录有一个 htdocs 子目录。您希望在本地服务器上显示的任何文件都必须位于此目录或其子目录中。

您通常可能会在文件管理器中双击文件以在浏览器中显示它，或者从文件管理系统将其拖到浏览器中。这适用于普通 HTML 文件，但 PHP 程序必须通过 Web 服务器运行。将 PHP 文件拖到浏览器会绕过服务器，PHP 程序将无法正确运行。PHP 代码必须通过正式的 HTTP 调用来调用，即使是 localhost。所有 PHP 代码都将位于 htdocs 目录的子目录中，除非您在 httpd.conf 文件中明确指定希望另一个目录可供 Web 服务器访问。如果您将代码放在 htdocs（或 htdocs 的子目录）以外的任何位置，服务器将无法访问它，它也无法正确运行。

## 将 PHP 添加到您的页面

既然您已经安装了 PHP，是时候添加一些代码了。

确认 PHP 已安装，并运行快速诊断检查以查看其配置情况。无论您是安装自己的 Web 服务器，还是为程序使用现有服务器，都应该这样做。

判断服务器上是否存在 PHP 的最简单方法是：编写一个简单的 PHP 程序，看看它是否有效。下面是一个非常简单的 PHP 程序，它会向用户打招呼，并显示有关开发系统的各种有用信息。要亲自尝试，请将其输入并保存为服务器 htdocs 目录中的“hello.php”。

## 将 PHP 命令添加到 HTML 页面

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hello in PHP</title>
</head>
<body>
<h1>Hello in PHP</h1>
<?php
print "Hello, world!";
phpinfo();
?>
</body>
</html>
```

由于这是您在本书中看到的第一个 PHP 代码，我需要介绍一些基本概念。

用 PHP 编写的页面与普通 HTML 页面非常相似。两者都使用纯文本编辑器编写，并存储在 Web 服务器上。使 PHP 程序与众不同的是嵌入的 <script> 元素。当用户请求 PHP 页面时，服务器会检查页面，并在将生成的 HTML 发送给用户之前执行任何脚本元素。

![](img/0491b556bd59d854a92ff3f00714cc3a_33_0.png)

<? ?> 序列曾用于指示 PHP，但此机制在 PHP 6 中不被鼓励（仍然允许但默认禁用）。指示 PHP 代码的首选方法是使用较长的版本，例如：<?php ?>。您也可以使用普通 HTML 标签来指定代码，类似于 JavaScript：<script language = "php"></script>。某些 PHP 服务器配置为偏好一种脚本标签而非另一种，因此您可能需要灵活处理。但是，所有这些变体的工作方式完全相同。

PHP 程序看起来与典型的 HTML 页面非常相似。区别在于特殊的 <?php ?> 标签，它指定了 PHP 代码的存在。标签内的任何代码都由 PHP 解释器读取，然后转换为 HTML 代码。<?php 和 ?> 符号之间编写的代码是 PHP 代码。我向页面添加了两个命令。查看图 1.6 中所示程序的输出。您可能会感到惊讶。

## 检查结果

此页面包含三种不同类型的文本。

- Hello in PHP 是普通 HTML。我像编写常规 HTML 页面一样编写了它，并且它像常规 HTML 一样显示。
- Hello, world! 是由页面中嵌入的 PHP 程序编写的。
- 页面的其余部分有点神秘。它包含有关所使用的特定 PHP 引擎的大量信息。它实际上延伸了好几页。phpinfo() 命令生成了所有这些代码。此命令显示有关 PHP 安装的信息。

![](img/0491b556bd59d854a92ff3f00714cc3a_34_0.png)

**图 1.6** 这么少的代码却是一个花哨的页面。

理解 phpinfo() 命令显示的所有信息并不那么重要。更重要的是要意识到，当用户请求 hello.html 网页时，文本首先会经过 PHP 解释器。该程序会扫描任何 PHP 命令，执行它们，并用 HTML 代码替换原始命令。当页面到达用户时，所有 PHP 代码都已消失。

为此，请将浏览器指向 hello.php 并查看源代码。它看起来大致如下：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hello in PHP</title>
</head>
<body>
<h1>Hello in PHP</h1>
Hello, world!<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"DTD/xhtml1-transitional.dtd">
<html><head>
<style type="text/css">
body {background-color: #ffffff; color: #000000;}
body, td, th, h1, h2 {font-family: sans-serif;}
pre {margin: 0px; font-family: monospace;}
a:link {color: #000099; text-decoration: none; background-color: #ffffff;}
a:hover {text-decoration: underline;}
table {border-collapse: collapse;}
.center {text-align: center;}
.center table { margin-left: auto; margin-right: auto; text-align: left;}
.center th { text-align: center !important; }
td, th { border: 1px solid #000000; font-size: 75%; vertical-align: baseline;}
h1 {font-size: 150%;}
h2 {font-size: 125%;}
p {text-align: left;}
.e {background-color: #ccccff; font-weight: bold; color: #000000;}
.h {background-color: #9999cc; font-weight: bold; color: #000000;}
.v {background-color: #cccccc; color: #000000;}
.vr {background-color: #cccccc; text-align: right; color: #000000;}
img {float: right; border: 0px;}
hr {width: 600px; background-color: #ccccc; border: 0px; height: 1px; color: #000000;}
</style>

<title>phpinfo()</title><meta name="ROBOTS" content="NOINDEX,NOFOLLOW,NOARCHIVE" />
</head>
<body><div class="center">
<table border="0" cellpadding="3" width="600">
<tr class="h"><td>
<a href="http://www.php.net/"> <img border="0" src="php.gif" alt="PHP Logo" />
Version 6.0-dev</a>
</td></tr>
</table>
<table border="0" cellpadding="3" width="600">
<tr><td class="e">System</td><td class="v">Windows NT AHARRIS_LT 5.1 build 2600</td></tr>
<tr><td class="e">Build Date</td><td class="v">Mar 4 2008 10:04:48 </td></tr>
<tr><td class="e">Configure Command </td><td class="v">cscript /nologo configure.js &quot;--enable-snapshot-build&quot; &quot;--with-gd=shared&quot;
</td></tr>




| 属性 | 值 |
|---|---|
| 服务器 API | Apache 2.0 处理程序 |
| 虚拟目录支持 | 已启用 |
| 配置文件 (php.ini) 路径 | C:\WINDOWS |
| 已加载的配置文件 | C:\Program Files\xampp\php\php.ini |
| PHP API | 20070716 |
| PHP 扩展 | 20070729 |
| Zend 扩展 | 320070729 |
| 调试构建 | 否 |
| 线程安全 | 已启用 |
| Zend 内存管理器 | 已启用 |
| Unicode 支持 | 基于版权 (C) 2005, 国际商业机器公司及其他。保留所有权利。. ICU 版本 3.4。 |
| IPv6 支持 | 已启用 |
| 已注册的 PHP 流 | php, file, glob, data, http, ftp, compress.zlib |
| 已注册的流套接字传输 | tcp, udp |
| 已注册的流过滤器 | convert.iconv.*, string.rot13, string.toupper, string.tolower, string.strip_tags, convert.*, consumed, zlib.* |

请注意，我仅展示了 phpInfo() 命令生成的代码的一小部分。另外，请注意，在您自己的机器上运行程序时，代码细节可能会有所不同。关键点是，输出 Hello, World! 的 PHP 代码（print "Hello, World!"）已被实际文本 Hello, World! 所取代。更重要的是，大量 HTML 代码取代了非常简单的 phpInfo() 命令。

少量的 PHP 代码可以非常高效地生成庞大且复杂的 HTML 文档。这是 PHP 的一个重要优势。此外，当文档到达 Web 浏览器时，它就是普通的 HTML 代码，任何浏览器都可以轻松读取。这两个特性是服务器端编程（尤其是 PHP 编程）的重要优势。

随着您阅读本书的深入，您将了解更多用于生成有趣 HTML 的命令，但基本概念始终相同。您的 PHP 程序只是一个包含特殊 PHP 标记的 HTML 页面。PHP 代码由服务器上的特殊程序检查。结果在网页发送给用户之前被嵌入到网页中。

通常，我会不遗余力地确保本书中的所有代码都符合 XHTML 1.0 严格标准。这个第一个程序不符合，因为 phpinfo() 指令假设周围没有其他 HTML 或 XHTML。在这种情况下，这不会造成任何问题，但正如您将看到的，除非您有充分的理由，否则通常最好以 XHTML 严格标准为目标。

## 配置您的 PHP 版本

PHP 默认状态已经相当合理（至少如果您使用 XAMPP 安装的话），但有一些配置选项您应该了解，因为您的生产服务器（真正能被宇宙看到的那台）的设置可能与您的开发服务器（您个人机器上的那台）不同。有时，将家里的机器配置得与生产机器一样，这样您就不会太意外。

您可以通过编辑名为 php.ini 的文本文件来修改 PHP 配置。在标准 XAMPP 安装中，它位于 xampp/php 目录。您可以使用标准文本编辑器对其进行编辑。

随意修改您不完全理解的配置文件可能会引起很多问题。在开始修改此文件之前，请先备份，并且一次只更改一项。重新启动 PHP 并检查您的 PHPInfo() 页面，以查看更改是否已生效。使用 XAMPP 控制面板关闭 Apache 然后再打开它，Apache 将使用新配置重新启动。

特别是，请考虑以下元素。

### 显示错误

当您在代码中出错时，错误消息（至少在某些安装中）不会显示在浏览器中。恶意用户可以利用错误消息来发现您系统中的安全漏洞。错误消息会改为发送到日志文件，您可以使用文本编辑器查看。虽然在生产环境中（错误会很少）这是一个合理的解决方案，但对于开发来说太复杂了。在开发服务器上，我更喜欢打开 display_errors。在测试程序时，如果有错误，您会立即看到错误，而不是不得不在错误日志中摸索。检查 PHPInfo() 以查看此特定设置当前是开启还是关闭。如果它是关闭的，以下是打开它的方法。

- 1. 在 php.ini 中找到显示为 display_errors 的行。
- 2. 将该行的文本从 display_errors = off 更改为 display_errors = on。
- 3. 重新启动 Apache 以确保更改永久生效。
- 4. 检查 PHPInfo（在您的 hello.php 程序中）以确保更改已生效。

## Windows 扩展

PHP 自带许多扩展，允许您修改其行为。您可以通过添加新模块为您的 PHP 副本添加功能。要查找 php.ini 中描述这些扩展的部分，请在 php.ini 文件中查找 windows extensions。

您将看到类似这样的代码：

```
;Windows Extensions
;extension=php_bz2.dll
;extension=php_ctype.dll
;extension=php_cpdf.dll
;extension=php_curl.dll
;extension=php_cybercash.dll
;extension=php_db.dll
;extension=php_dba.dll
;extension=php_dbase.dll
;extension=php_dbx.dll
;extension=php_domxml.dll
;extension=php_dotnet.dll
;extension=php_exif.dll
;extension=php_fbsql.dll
;extension=php_fdf.dll
;extension=php_filepro.dll
;extension=php_gd.dll
;extension=php_gettext.dll
;extension=php_hyperwave.dll
;extension=php_iconv.dll
;extension=php_ifx.dll
;extension=php_iisfunc.dll
;extension=php_imap.dll
;extension=php_ingres.dll
;extension=php_interbase.dll
;extension=php_java.dll
;extension=php_ldap.dll
;extension=php_mbstring.dll
;extension=php_mcrypt.dll
;extension=php_mhash.dll
;extension=php_mssql.dll
;extension=php_oci8.dll ;extension=php_openssl.dll ;extension=php_oracle.dll
;extension=php_pdf.dll ;extension=php_pgsql.dll ;extension=php_printer.dll
;extension=php_sablot.dll ;extension=php_snmp.dll ;extension=php_snmp.dll
;extension=php_sockets.dll ;extension=php_sybase_ct.dll ;extension=php_xslt.dll
;extension=php_yaz.dll ;extension=php_zlib.dll
:::: I added gd2 extension extension=php_gd2.dll
:::: I added ming support extension=php_ming.dll
:::: I added mysql extension extension=php_mysql.dll
```

大多数扩展都以分号开头。这个字符充当注释字符，导致该行被忽略。要添加特定扩展，只需删除行首的分号即可。我通常会在代码中添加注释，以提醒自己添加了此扩展。

XAMPP 默认内置了对 MySQL 的支持，但如果没有，您也可以自行修复。

由于我在 PHP 6 标准化之前写了这本书，我不得不进行比您更多的配置。我添加了 php_mysql.dll 扩展。这允许支持本书后半部分使用的 MySQL 数据库语言。通过删除 mysql 行开头的分号字符来添加对该库的支持。

您可以通过再次查看 phpinfo() 函数的结果来确定 PHP 是否添加了对 MySQL 的支持。如果单独公开 php_mysql.dll 扩展不起作用，您可能需要找到 libmysql.dll 文件并将其移动到 C:\Windows 目录。

我还添加了对两个我偶尔使用的图形库的支持。gd2 库允许我构建和修改图形，ming 允许我创建 Flash 电影。在您熟悉基本 PHP 编程之前，无需担心公开这些文件。但是，当您准备好时，知道可以通过支持新模块轻松扩展 PHP 功能，这真是太好了。

查看 php.ini 中的 extension_dir 变量，以了解 PHP 期望在哪里找到所有扩展文件。该目录中的任何 .dll 文件都可以是扩展。您也可以下载新扩展，并在准备好扩展 PHP 功能时安装它们。如果某些东西无法正常工作，请将 PHP 目录中的 DLL 复制到 extension_dir 指示的目录中。

目前没有迫切需要添加扩展。除非您有充分的理由，否则不要冒险搞乱您的配置。XAMPP 中的配置是一个相当不错的起点。





## PHP 6 中的更改

如果你使用过 PHP 5，那么有些选项已不再存在。它们反映了 PHP 6 安全方法的变化。

### 安全模式

此模式是一个主设置，允许你在编程便捷性和服务器安全性之间进行选择。

它从未真正让你那么安全，大多数程序员只使用其中一部分而忽略其他部分。现在没有安全模式的设置了。只需开启或关闭对你重要的部分即可。

### 注册全局变量

此设置用于允许 PHP 自动从 Web 表单中确定变量。
（如果你不明白我在说什么，那也没关系。）它非常方便，但引发了许多安全问题，因此在 PHP 6 中不再是一个选项。有关如何以更安全的方式从 HTML 表单中提取数据的信息，请参见第 2 章。

### 创建“每日提示”程序

本章开头我曾承诺，你将能够编写特色的“每日提示”程序。该程序需要 HTML、CSS 和一行 PHP 代码。代码显示了一个相当基本的页面：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Tip of the day</title>
</head>
<body>
<h1>Tip of the day</h1>
<?php
print "<h3>Here's your tip:</h3>";
?>
<div style = "border-color:green; border-style:groove; border-width:2px">
<?php
readfile("tips.txt");
?>
</div>
</body>
</html>
```

该页面是基本的 HTML。它包含一个带有自定义样式的 div 元素，用于在每日提示周围设置边框。在 div 元素内部，我添加了带有 <?php 和 ?> 标记的 PHP 代码。该代码调用一个名为 readfile() 的 PHP 函数。readfile() 命令将文件名作为参数。它读取该文件的内容，并将其显示在页面上，就好像它是 HTML 一样。一旦该行代码停止执行（tips.txt 文件中的文本已打印到 Web 浏览器），?> 符号表示 PHP 代码已结束，页面的其余部分将是典型的 HTML。

![](img/0491b556bd59d854a92ff3f00714cc3a_41_0.png)

该程序假设你在程序所在的同一目录下有一个名为 "tips.txt" 的纯文本文件，其中包含一条提示。如果你没有此文件，将会收到错误。

## 总结

你已经走得很远了。你已学习或复习了所有主要的 HTML 对象。你在计算机上安装了 Web 服务器。你添加了 PHP。你更改了 Apache 配置以识别 PHP。你看到了 PHP 代码如何集成到 HTML 文档中。你学习了如何更改 PHP 的配置文件以加入各种扩展。最后，你创建了第一个页面，其中包含所有这些元素。你已经应该为自己的努力感到自豪。在下一章中，你将更全面地探索 PHP 与 HTML 之间的关系，并学习如何使用变量和输入使你的页面做出有趣的事情。

## 挑战

- 1. 找到支持 PHP 的 Web 服务器并在其上创建一个帐户。
- 2. 在你自己的系统上安装 Apache、PHP 和 MySQL。
- 3. 创建一个显示 phpinfo() 结果的 PHP 页面。
- 4. 回顾 XHTML 和 CSS 标准。使用 XHTML strict 和 CSS 构建一个示例页面（尤其是如果你不熟悉这些技术的话）。

# 使用变量和输入

在第 1 章“探索 PHP 环境”中，你学习了所有 PHP 编程的基础。如果你已安装环境，就可以开始编写一些 PHP 程序了。计算机程序最终都是关于数据的。

在本章中，你将开始探讨程序如何在变量中存储和操作数据。具体来说，你将学习如何：

- 在 PHP 中创建变量
- 识别变量的主要类型
- 适当命名变量
- 在脚本中输出变量的值
- 对变量执行基本操作
- 从 HTML 表单读取变量

### 介绍“故事”程序

本章结束时，你将能够编写名为 Story 的程序，该程序在图 2.1 和 2.2 中展示。

![](img/0491b556bd59d854a92ff3f00714cc3a_43_0.png)

图 2.1 程序首先要求用户输入一些信息。

该程序要求用户将一些值输入到 HTML 表单中，然后使用这些值构建经典儿歌的自定义版本。Story 程序的工作方式与大多数服务器端程序类似。它有两个独特的部分：一个用于用户输入的表单，以及一个用于读取输入并生成某种反馈的 PHP 程序。首先，用户将信息输入到普通 HTML 表单中并点击提交按钮。PHP 程序在用户提交表单后才执行。程序从表单中获取信息并对其进行处理。通常，PHP 程序会将 HTML 页面返回给用户。

![](img/0491b556bd59d854a92ff3f00714cc3a_44_0.png)

图 2.2 我讨厌疣猪在 kohrabi 里的时候。

### 在脚本中使用变量

本章中最重要的新概念是变量的概念。变量是计算机内存中存储信息的容器。为了方便程序员，每个变量都有一个名称。你可以将信息存储在变量中，也可以从变量中获取信息。

### 介绍“Hi Jacob”程序

图 2.3 中展示的程序使用了一个变量，尽管你可能仅通过查看输出无法判断。

你无法从网页本身真正看出这个程序有什么特别之处（即使查看 HTML 源代码）。要了解新内容，请查看 hijacob.php 源代码。

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hi Jacob</title>
</head>
<body>
<h1>Hi Jacob</h1>
<h3>Demonstrates using a variable</h3>
<div>
<?php
$userName = "Jacob";
print "Hi, $userName";
?>
</div>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_45_0.png)

**图 2.3**
单词 Jacob 存储在此页面的一个变量中。

![](img/0491b556bd59d854a92ff3f00714cc3a_45_1.png)

在常规 HTML 和 JavaScript 编程中，你可以使用 Web 浏览器的“查看源代码”命令来检查程序代码。对于服务器端语言，这不够；查看源代码命令的结果中根本没有 PHP。请记住，实际的程序代码永远不会到达你的 Web 浏览器。相反，程序在服务器上执行，程序结果作为普通 HTML 发送到浏览器。检查这些程序时，请查看服务器上的实际 PHP 源代码。相关地说明，你不能简单地使用浏览器的“文件”菜单来加载 PHP 页面。相反，请通过服务器运行它。

helloJacob 页面主要是 HTML，其中包含一小段 PHP 代码。那段代码完成了非常重要的工作。

### 创建字符串变量

行 $userName = "Jacob"; 完成两件主要事情。首先，它创建一个名为 $userName 的变量。其次，它将值 "Jacob" 赋给该变量。在 PHP 中，所有变量都以美元符号开头，以便与其他程序元素区分开来。变量的名称很重要。

### 命名你的变量

作为程序员，你经常需要命名事物。有经验的程序员已经掌握了一些关于命名变量和其他元素的技巧。

- 让名称具有描述性。弄清楚 $userName 的含义比 $myVariable 或 $r 之类的名称容易得多。尽可能确保你的变量名称描述它们包含的信息类型。
- 使用适当的长度。你的变量名称应该足够长以具有描述性，但不要长到输入变得乏味。
- 不要使用空格。大多数语言（包括 PHP）都不允许变量名中包含空格。
- 不要使用符号。大多数特殊字符（如 #、^ 和 /）在编程语言中已经有特定含义。当然，PHP 中的每个变量都以 $ 字符开头，但除此之外你应避免使用标点符号。此规则的一个例外是下划线 (_) 字符，大多数语言（包括 PHP）都允许使用它。
- 注意大小写。PHP 是区分大小写的语言，这意味着它将 $userName、$USERNAME 和 $UserName 视为三个不同的变量。PHP 的惯例是全部使用小写，除非在分隔单词时。（注意 $userName 中的大写 N。）这是一个值得遵循的好惯例，也是我在本书中始终使用的惯例。
- 注意拼写！每次引用变量时，PHP 都会检查该变量是否已在程序的某处存在。如果是，它将使用该变量。如果不是，它会悄悄为你创建一个新变量。PHP 不会捕获拼写错误。相反，它会创建一个全新的变量，你的程序可能无法正确运行。

### 为变量赋值

在 PHP 中，等号 (=) 是特殊的。它不表示相等（至少在当前语境下不表示）。等号用于赋值。如果你将等号读作“gets”一词，你就更接近 PHP 对该符号的含义。例如，请看这行代码：



$userName = "Jacob"
```

It should be read as “The variable $userName gets the value Jacob.”

Usually when you create a variable in PHP, you also assign some value to it. Assignment flows from right to left, so the value “Jacob” is being passed into the variable $userName. If you have a statement like $a = $b, the contents of variable $b is copied into variable $a.

The $userName variable has been assigned the value “Jacob”. Computers are picky about what type of information goes into a variable, but PHP automates this process for you by determining the data type of a variable based on its context. Still, it’s important to recognize that Jacob is a text value, because text is stored and processed a little bit differently in computer memory than numeric data.

> Computer programmers almost never refer to text as text. Instead, they prefer the more esoteric term string. The word string actually has a somewhat poetic origin, because the underlying mechanism for storing text in a computer’s memory reminded early programmers of making a chain of beads on a string.

## Printing a Variable’s Value

The next line of code prints a message to the screen. You can print any text to the screen you want. Text (also called string data) is usually encased in quotation marks. If you want to print the value of a variable, simply place the variable name in the text you want printed. Examine the following line:

```
print "Hi, $userName";
```

It actually produces this output:

Hi, Jacob

It produces this because when the server encounters the variable $userName, it’s replaced with that variable’s value, which is “Jacob”. The PHP program output is sent directly to the web browser, so you can even include HTML tags in your output, simply by including them inside the quotation marks.

> The ability to print the value of a variable inside other text is called string interpolation. That’s not critical to know, but it could be useful information on a trivia show or something.

## USING THE SEMICOLON TO END A LINE

PHP is a more formal language than HTML and, like most programming languages, has some strict rules about the syntax used when writing. Each unique instruction is expected to end with a semicolon. If you look at the complete code for the helloJacob program, you see that each line of PHP code ends with said semicolon. If you forget to do this, you get an error that looks like the one in Figure 2.4.

An instruction sometimes is longer than a single line on the editor. The semicolon goes at the end of the instruction, which often (but not always) corresponds with the end of the line. You’ll see an example of this shortly as you build long string variables. In general, though, you end each line with a semicolon.

![](img/0491b556bd59d854a92ff3f00714cc3a_48_0.png)

Figure 2.4 This error occurs if you go sans semicolon to the end of every normal.

Don’t panic if you get an error message or two. Errors are a completely normal part of programming. Even experienced programmers expect to see many error messages while building and testing programs.

Usually the resulting error code gives you important clues about what went wrong. Make sure you look carefully at whatever line of code is reported. Although the error isn’t always on that line, you can often get a hint. In many cases (particularly a missing semicolon), a syntax error indicates an error on the line that actually follows the real problem. If you get a syntax error on line 14, and the problem is a missing semicolon, the problem line is actually line 13.

**TIP**
It's possible you won't see error messages even if something went wrong. Some servers are set up to suppress error messages for security reasons. If this is the case, you'll have a file on the server called error_log that will hold all the error messages. Use this to determine what went wrong. See Chapter 1 for information on configuring PHP to display error messages with the display_errors setting.

## USING VARIABLES FOR MORE COMPLEX PAGES

While the Hello Jacob program was interesting, there is no real advantage in that particular program to using a variable. Check out another use for variables.

## Building the Row Your Boat Page

Figure 2.5 shows the Row Your Boat page.

![](img/0491b556bd59d854a92ff3f00714cc3a_49_0.png)

**FIGURE 2.5**
This program shows the words to a popular song. They sure repeat a lot.

I chose this song in particular because it repeats the same verse three times. If you look at the original code for the rowBoat.php program, you see I used a trick to save some typing:

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Row Your Boat</title>
</head>
<body>
<h1>Row Your Boat</h1>
<h2>Demonstrates use of long variables</h2>
<?php
$verse = <<<HERE
<p>
Row, Row, Row, your boat<br />
Gently Down the stream<br />
Merrily, Merrily, Merrily, Merrily<br />
Life is but a dream!<br />
</p>
HERE;
print "<h3>Verse 1:</h3>";
print $verse;
print "<h3>Verse 2:</h3>";
print $verse;
print "<h3>Verse 3:</h3>";
print $verse;
?>
</body>
</html>
```

## Creating Multi-Line Strings

You find yourself wanting to print several lines of HTML code at once. It can be very tedious to use quotation marks to indicate such strings (especially because HTML also often uses the quotation mark symbol). PHP provides a special quoting mechanism, which is perfect for this type of situation. The following line begins assigning a value to the $verse variable:

```
$verse = <<<HERE
```

The <<<HERE segment indicates this is a special multi-line string that ends with the symbol HERE. You can use any phrase you want, but I generally use the word HERE because I think of the <<< symbols as “up to.” In other words, you can think of the following as meaning “verse gets everything up to HERE.”

```
$verse = <<<HERE
```

You can also think of <<<HERE as a special quote sign, which is ended with the value HERE.

You can write any amount of text between <<<HERE and HERE. You can put variables inside the special text and PHP replaces the variable with its value, just like in ordinary (quoted) strings. The ending phrase (HERE) must be on a line by itself, and there must be no leading spaces in front of it.

![](img/0491b556bd59d854a92ff3f00714cc3a_51_0.png)

You might wonder why the $verse = <<<HERE line doesn't have a semicolon after it. Although this is one line in the editor, it begins a multi-line structure. Technically, everything from that line to the end of the HERE; line is part of the same logical line, even though the code takes up several lines in the editor. Everything between <<<HERE and HERE is a string value.

The semicolon doesn't have any special meaning inside a string. At a minimum, you should know that a line beginning a multi-line quote doesn't need a semicolon, but the line at the end of the quote does.

![](img/0491b556bd59d854a92ff3f00714cc3a_51_1.png)

If your heredocs aren't working, check these common problems:

- Use the <<< symbol. Sometimes I get sloppy and use >>> instead. It doesn’t work. Silly mistake, but it’s cost me hours before.
- Be sure the ending symbol is unindented. The symbol (usually HERE) that ends the phrase needs to be all the way to the left margin. This does interrupt your indentation scheme, but that’s a small price to pay for the advantages of the heredoc approach.
- Be sure the symbols match. If you misspelled one of the symbols or didn't match the capitalization, PHP will never see the end of your quote, and will report an error.

If you just can't get it working, delete the offending code and re-type it. Often there will be a mistake you can't see, but when you re-type, the mistake is gone.

Once the multi-line string is built, it is very easy to use. It's actually harder to write the captions for the three verses than the verses themselves. The print statement simply places the value of the $verse variable in the appropriate spots in the output HTML.

## WORKING WITH NUMERIC VARIABLES

Computers ultimately store information in on/off impulses. You can convert these very simple data values into a number of more convenient kinds of information. The PHP language makes most of this invisible to you, but it's important to know that memory handles string (text) differently than it does numeric values, and that there are two main types of numeric values: integers and floating-point real numbers.

## Making the ThreePlusFive Program

As an example of how PHP works with numbers, consider the ThreePlusFive.php program illustrated in Figure 2.6.

![](img/0491b556bd59d854a92ff3f00714cc3a_52_0.png)

FIGURE 2.6 This program does basic math on variables containing the values 3 and 5.





ThreePlusFive 程序中的所有工作都由名为 $x 和 $y 的两个变量完成。（我知道，我建议你为变量分配更长、更具描述性的名称，但这些变量通常用于算术问题，因此在这种情况下，这些非常短的变量名是可以的。）该程序的代码如下：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Three Plus Five</title>
</head>
<body>
<h1>Three Plus Five</h1>
<h3>Demonstrates use of numeric variables</h3>
<?php
$x = 3;
$y = 5;
$sum = $x + $y;
$dif = $x - $y;
$prod = $x * $y;
$quotient = $x / $y;
print <<< HERE
<p>$x + $y = $sum</p>
<p>$x - $y = $dif</p>
<p>$x * $y = $prod</p>
<p>$x / $y = $quotient</p>
HERE;
?>
</body>
</html>
```

## 为变量赋予数值

在 PHP 中，创建数值变量与创建其他变量一样：只需将值赋给变量即可。请注意，数值不需要加引号。我创建了名为 $x 和 $y 的变量，并为这些变量赋予了适当的值。

## 使用数学运算符

对于每个计算，我都想打印问题及其解。这一行打印 $x 和 $y 变量的值，中间夹着加号：

```
print "$x + $y = ";
```

在这种情况下（因为 $x 是 3，$y 是 5），它会打印出这个字面值：3 + 5 =

因为加号和等号位于引号内，所以它们被视为普通文本元素。PHP 不会对它们进行任何计算（例如加法或赋值）。

下一行不包含任何引号：

```
print $x + $y;
```

它计算 $x + $y 的值，并将结果（8）打印到网页上。

## 现实世界中的情况

没有小数点的数字称为整数，带有小数值的数字称为实数。计算机以不同的方式存储这两种类型，这种区别有时会导致问题。PHP 会尽力保护你免受此类问题的影响。

例如，由于 3 和 5 都是整数，因此加法、减法和乘法问题的结果也保证是整数。但是，两个整数的商通常是实数。许多语言要么拒绝解决这个问题，要么给出错误的结果。它们可能会说 3 / 5 = 0，而不是 0.6。PHP 会尽可能将事物转换为适当的类型，并且通常做得相当不错。

不过，你有时需要控制这种行为。setType() 函数允许你将特定变量强制转换为特定类型。你可以在 PHP 的在线帮助中查找详细信息（网址为 http://www.php.net）。

你熟悉的大多数数学符号也适用于数值变量。加号（+）用于加法，减号（-）表示减法，星号（*）用于乘法，正斜杠（/）用于除法。程序的其余部分说明了 PHP 如何进行减法、乘法和除法。

重要的是要认识到，该事务涉及两个不同的页面。在本节中，你将学习如何将 HTML 页面链接到特定脚本，以及如何编写期望特定表单信息的脚本。

## 创建用于提问的表单

PHP 程序通常由两个或多个独立文档组成。普通 HTML 页面包含一个表单，用户填写该表单。当用户按下提交按钮时，所有表单元素中的信息都会发送到由表单的特殊属性指定的程序。该程序处理来自表单的信息并返回一个结果，对用户来说，这看起来像一个普通网页。为了说明，请查看图 2.7 中的 whatIsName.html 页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_55_0.png)

### 图 2.7

这个普通 HTML 页面包含一个表单。

whatsName.html 页面完全不包含 PHP。它只是一个带有表单的 HTML 页面。当用户单击提交查询按钮时，页面会将文本区域中的值发送到名为 hiUser.php 的 PHP 程序。图 2.8 显示了 hiUser.php 程序运行时的情况。

![](img/0491b556bd59d854a92ff3f00714cc3a_56_0.png)

重要的是要认识到，该事务涉及两个不同的页面。在本节中，你将学习如何将 HTML 页面链接到特定脚本，以及如何编写期望特定表单信息的脚本。

## 构建带有表单的 HTML 页面

当你想从用户那里获取信息时，表单非常有用。为了说明如何操作，请查看 whatsName.html 代码：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>What's your name?</title>
<link rel = "stylesheet"
type = "text/css"
href = "whatsName.css" />
</head>
<body>
<h1>What's your name?</h1>
<h3>Writing a form for user input</h3>
<form method = "get"
action = "hiuser.php">
<fieldset>
<label>
Please type your name:
</label>
<input type = "text"
name = "userName"
value = "" />
<input type = "submit" />
</fieldset>
</form>
</body>
</html>
```

如果你熟悉 XHTML 表单，那么此页面中只有一个元素可能对你来说不熟悉。请仔细查看 form 标记。它包含两个新属性。action 是其中一个属性。另一个是 method，它指示数据如何发送到浏览器。get 和 post 是两种主要方法。post 是最强大、最灵活的方法，因此是我在本书中最常使用的方法。但是，你将在本章后面的“无表单发送数据”中看到一些使用 get 的有趣方法。出于这个原因，我首先展示 get 技术。

如果你在 HTML 上花费的时间比 XHTML 多，那么此代码中可能有一些其他不熟悉的元素。请注意，我使用 fieldset 和 label 标记来描述表单的组织方式。这使我可以使用外部 CSS 文件来准确描述页面的外观。
请访问我的网站 http://www.aharrisbooks.net，获取大量关于如何使用 CSS 格式构建 XHTML 页面的资源。

## 将操作属性设置为脚本文件

form 标记的另一个属性是 action 属性。它确定程序的 URL，该程序旨在读取页面并用另一页进行响应。URL 可以是绝对引用（以 http:// 开头并包含响应程序的完整域名），也可以是相对引用（意味着程序与原始网页位于同一目录中）。在可能的情况下，我更喜欢相对引用，因为它们更简洁且更易于管理。

whatsName.html 页面包含一个表单，其 action 属性设置为 hiuser.php。每当用户单击提交按钮时，所有字段的值（在此例中只有一个）都会被打包并发送到名为 hiuser.php 的程序，该程序预计位于原始 whatsName.html 页面的同一目录中。

## 编写脚本以检索数据

hiuser.php 的代码预期从 whatsName.html 运行。调用 hiuser.php 代码的表单预期有一个名为 userName 的元素。请查看 hiuser.php 的代码，看看我的意思。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hi User</title>
</head>
<body>
<h1>Hi User</h1>
<h3>PHP program that receives a value from "whatsName"</h3>

<?php

$userName = filter_input(INPUT_GET, "userName");
print "<h3>Hi there, $userName!</h3>";

?>

</body>
</html>
```

与许多 PHP 页面一样，hiuser.php 主要是 HTML。唯一不同的是两行新代码。一行创建名为 $userName 的变量，另一行在 print 语句中使用该变量。

第一行从之前的表单中提取用户名。当表单发送到服务器时，所有表单数据都会传递到服务器，服务器可以提取数据。filter_input() 函数是检索该数据的一种方法。





当你调用 filter_input() 时，至少需要两个参数。第一个参数指示 PHP 应在哪里查找数据。INPUT_GET 是一个预定义值，表示数据是通过 GET 机制发送的。（当然，如果数据是以这种方式发送的，你也可以使用 INPUT_POST。）第二个参数是值的名称。它对应于之前表单中的 name 属性。在这种情况下，表具有一个名为 "userName" 的输入元素。该文本字段的值现在被提取并存储到名为 $userName 的 PHP 变量中。几乎所有 PHP 和 HTML 交互都以这种方式工作；你构建一个带有多个输入元素的 HTML 表单，并编写 PHP 代码将这些元素提取到变量中。

## IRW

如果这种技术如此常见，你可能会好奇为什么它不是自动的。在 PHP 的早期，它确实是自动的。你可以简单地引用名为 $userName 的变量，如果之前的表单中有带有该名称的元素，那么该元素的值就会“神奇地”出现在变量中，无需任何其他工作。虽然这听起来很酷，但它引发了许多安全问题，现在从表单中自动提取数据（称为 register_globals）的选项在 PHP 6 中已不再可用。

你还经常会看到另一种方法，如下所示：

```
$userName = $_REQUEST["userName"];
```

或者

```
$userName = $_GET["userName"];
```

这些都是非常相似的数据检索技术，是执行相同任务（从 Web 表单中检索数据）的完全可接受的方法。我将在第 5 章中详细解释 $_REQUEST 和 $_GET 的工作原理，在那里我会描述关联数组。在整本书中，我倾向于使用本章中描述的 filter_input() 技术，因为它更安全一些，也是 PHP 6 中的首选技术。

## 不使用表单发送数据

不使用表单向服务器端程序发送数据非常方便。这个鲜为人知的技巧可以在不需要编写任何 PHP 代码的情况下极大地增强你的网页。图 2.9 和 2.10 中所示的链接演示页面（linkDemo.html）说明了这一现象。

### 理解 get 方法

linkDemo.html 页面中的所有链接都使用类似的技巧。如你前面在本章中回忆的那样，表单数据可以通过两种不同的方法发送到程序。post 方法是表单中通常使用的技术，但你一直在使用 get 方法，因为普通 HTML 请求实际上就是 get 请求。get 机制在将请求发送到服务器之前，将表单中的所有数据编码到 URL 中。然后，服务器端程序可以从 URL 中提取所需的所有信息。有趣的是，你可以通过在 URL 中嵌入请求，将表单数据发送到任何知道如何读取 get 请求的程序。你根本不需要表单！

![](img/0491b556bd59d854a92ff3f00714cc3a_60_0.png)

**图 2.9** 此页面上的链接看起来很普通，但功能非常强大。

![](img/0491b556bd59d854a92ff3f00714cc3a_61_0.png)

再次运行页面并查看地址栏。生成的页面的 URL 如下（假设你说用户的名字是 Andy）：

```
http://localhost/php02/hiUser.php?userName=Andy
```

get 方法使用特殊代码将所有表单信息存储到 URL 中。如果你返回 whatsName 页面并输入 Andy Harris，你会得到略有不同的结果：

```
http://localhost/php02/hiUser.php?userName=Andy+Harris
```

Andy 和 Harris 之间的空格被转换为加号，因为空格字符会造成很多混淆。在传输表单数据时，它通常会经历许多类似的转换。在 PHP 编程中，所有翻译都是自动的，所以你不必担心它。

### 使用 URL 嵌入表单数据

如果你了解 URL 中嵌入数据的工作原理，就可以使用类似的技术（有时称为 URL 编码）来骚扰互联网上的任何服务器端程序（假设它设置为接受 get 方法数据）。当我检查 Google 搜索的 URL 时，我可以看到我的搜索数据位于名为 q（我猜是 query 的缩写）的字段中。我冒险赌所有其他字段都有默认值，并编写了一个包含查询的超链接。我的链接如下所示：

```
<li><a href = "http://www.google.com/search?q=php">
Google search for "php"</a></li>
```

每当用户单击此链接时，它就会向 Google 的搜索程序设置一个 get 方法查询。结果是一个很酷的 Google 搜索。一件你可能想做的有趣事情是，找出如何在各种搜索引擎中设置最常用查询的预制版本，以便你可以单击一下即可获得更新的结果。图 2.11 说明了当用户单击 linkDemo 页面中的 Google 搜索 "php" 链接时会发生什么。

图 2.12 显示了这次稍微复杂一些的搜索结果。

```
<li><a href = "http://www.google.com/search?q=php beginner&num=50">
50 "php beginner" sites</a> from google!</li>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_62_0.png)

这种方法有一个缺点。程序所有者可以在不通知你的情况下更改程序，你的链接将不再正确工作。大多数 Web 程序员假设他们的程序只能由他们最初构建的表单调用。

还要考虑的一点是，人们也可以这样做与你的程序。仅仅因为你打算让程序仅由表单调用，并不意味着它总是以这种方式工作。这就是自由形式互联网的活力所在。

![](img/0491b556bd59d854a92ff3f00714cc3a_62_1.png)

**图 2.11**
该链接在 www.google.com 上运行搜索，搜索词为 "php"。

![](img/0491b556bd59d854a92ff3f00714cc3a_63_0.png)

**图 2.12** Google 搜索 "php beginner" 显示了一些非常有趣的图书产品

### 使用多字段查询

第二个 Google 搜索还有一个有趣的功能。请注意，此搜索返回了 50 个结果，而不是通常的 20 个。URL 实际上有两个字段：

```
http://www.google.com/search?q=php+beginner&num=50
```

q 字段代表查询，而 & 符号用于指示存在另一个名为 num 且值为 50 的表单元素。

当然，问题是我怎么知道可以设置这个值。我查看了高级搜索表单并查看了 HTML，以了解它发送哪些字段。页数在名为 num 的列表中发送，因此自然假设程序期望一个名为 num 的变量。

### 构建预格式化查询

作为另一个实际示例，国家气象服务链接的代码如下所示：

```
<li><a href =
"http://forecast.weather.gov/zipcity.php?inputstring=46038">
National Weather Service Forecast</a>
```

虽然这个链接看起来有点复杂，但不需要任何特殊知识。我只是在国家气象服务（NWS）网站上搜索，直到找到一个我可以输入邮政编码的搜索脚本。经过一点侦探工作（查看 HTML 源代码），我能够确定一个名为 inputstring 的单个字段正在发送到名为 zipcity.php 的脚本。

显然，NWS 使用 PHP。有趣的是，对于这种类型的示例，使用的服务器语言类型并不重要，只要它能读取通过 GET 机制发送的数据即可。

我直接在浏览器中测试了该链接，然后将其复制并整合到 linkDemo.html 中。天气页面由 PHP 程序根据邮政编码自动创建。每当我想查看当地天气时，我都可以调用相同的查询，即使请求不是直接来自国家气象服务。这是自定义网页的一种非常简单的方法。

我从未实际见过气象服务的程序，但我知道 PHP 程序需要一个名为 inputstring 的字段，因为我是从表单中弄清楚的。

### 从其他表单元素读取输入

PHP 程序可以读取任何类型 HTML 表单元素的输入。你可以使用 filter_input() 函数从表单中提取任何字段，并将其转换为 PHP 变量。该变量的初始值将从原始表单传递。

## 介绍 BorderMaker 程序

为了考察大多数不同的表单元素，我构建了一个简单页面来演示层叠样式表（CSS）边框的各种属性。HTML 程序如图 2.13 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_64_0.png)

**图 2.13**
borderMaker.html 页面使用文本区域、两个列表框和一个选择组。





## 构建 borderMaker.html 页面

borderMaker.html 页面包含一个非常典型的表单，其中包含大部分主要的输入元素。该表单的代码如下：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Border Maker</title>
<style type = "text/css">
h1, h2, h3 {
    text-align:center;
}
textarea, button {
    display: block;
    margin-left: auto;
    margin-right: auto;
    margin-bottom: 1em;
}
table {
    margin-left: auto;
    margin-right: auto
}
</style>
</head>
<body>
<h1>Border Maker</h1>
<h3>Demonstrates how to read HTML form elements</h3>
<form method = "post"
    action = "borderMaker.php">
<div id = "input">
<h3>Text to modify</h3>
<textarea name = "basicText"
rows = "10"
cols = "40">
Four score and seven years ago our fathers brought forth on this
continent a new nation, conceived in liberty and dedicated to the
proposition that all men are created equal. Now we are engaged in a
great civil war, testing whether that nation or any nation so
conceived and so dedicated can long endure.
</textarea>
</div>
<table border = "2">
<tr>
<td><h3>Border style</h3></td>
<td colspan = "2"><h3>Border Size</h3></td>
</tr>
<tr>
<td>
<select name = "borderStyle">
<option value = "ridge">ridge</option>
<option value = "groove">groove</option>
<option value = "double">double</option>
<option value = "inset">inset</option>
<option value = "outset">outset</option>
</select>
</td>
</tr>
<tr>
<td>
<select size = "5"
name = "borderSize">
<option value = "1">1</option>
<option value = "2">2</option>
<option value = "3">3</option>
<option value = "5">5</option>
<option value = "10">10</option>
</select>
</td>
</tr>
<tr>
<td>
<input type = "radio"
name = "sizeType"
value = "px"
checked = "checked" />pixels<br />
<input type = "radio"
name = "sizeType"
value = "pt" />points<br />
<input type = "radio"
name = "sizeType"
value = "cm" />centimeters<br />
<input type = "radio"
name = "sizeType"
value = "in" />inches<br />
</td>
</tr>
</table>
<div>
<button type = "submit">
show me
</button>
</div>
</form>
</body>
</html>
```

borderMaker.html 页面旨在与名为 borderMaker.php 的 PHP 程序交互，你可以通过检查 action 属性来看出来。请注意，我为每个 option 元素添加了 value 属性，且单选按钮都有相同的 name 但不同的 value。当你的程序注定要被另一个程序读取时，value 属性变得非常重要。最后，提交按钮至关重要，因为在用户提交表单之前，不会发生任何有趣的事情。

![](img/0491b556bd59d854a92ff3f00714cc3a_67_0.png)

我在这个特定示例中没有包含复选框。我会在第 3 章，“使用条件和函数控制你的代码”中向你展示复选框的工作原理，因为你需要条件语句来处理它们。条件语句允许你的程序做出选择。

## 读取表单元素

borderMaker.php 程序期望来自 borderMaker.html 的输入。当用户提交 HTML 表单时，PHP 程序会生成类似图 2.14 所示的结果。

通常，你在 HTML 表单中使用哪种类型的元素并不重要。PHP 解释器只需查看每个元素的 name 和 value。当信息到达服务器时，所使用的输入元素类型已不再重要。PHP 会自动为每个表单元素创建一个对应的变量。该变量的值即为元素的值。borderMaker.php 中使用的代码说明了这一点：

![](img/0491b556bd59d854a92ff3f00714cc3a_68_0.png)

图 2.14 borderMaker.php 代码对表单上的各种输入元素做出反应。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Your Output</title>
</head>
<body>
<h1>Your Output</h1>
<div style = "text-align: center">
<?php
//retrieve all the variables
$basicText = filter_input(INPUT_POST, "basicText");
$borderSize = filter_input(INPUT_POST, "borderSize");
$sizeType = filter_input(INPUT_POST, "sizeType");
$borderStyle = filter_input(INPUT_POST, "borderStyle");

$theStyle = <<<HERE
"border-width:borderSize$sizeType;
border-style:borderStyle;
border-color:green"
HERE;

print "<div style = $theStyle>";
print $basicText;
print "</div>";

?>
</div>
</body>
</html>
```

对于文本框和文本区域，用户直接输入值。在 borderMaker.html 中，有一个名为 basicText 的文本区域。PHP 解释器会创建一个名为 $basicText 的变量。输入到该文本框中的任何内容（默认情况下是葛底斯堡演说的前几行）都将成为 $basicText 变量的值。

提示 请注意，如果你独立运行此程序（而不先运行 HTML 页面），你会得到一个空白屏幕，并且可能会出现一些 HTML 错误，因为 PHP 程序期望找到不存在的变量。PHP 程序通常直接从 HTML 程序运行。我会在第 3 章中向你展示一个消除此问题的绝妙技巧，在那里你将学习如何构建在需要时自行创建表单的 PHP 程序。

## 读取选择元素

请回顾，下拉列表和列表框都是使用 select 对象创建的。该对象有一个 name 属性。列表框中的每个可能选项都是一个 option 对象。每个 option 对象都有一个 value 属性。

select 对象的 name 将成为变量名。例如，borderMaker.html 有两个 select 对象：borderSize 和 borderStyle。PHP 程序必须检索两个对应的变量：$borderSize 和 $borderStyle。由于用户无法在 select 对象中输入值，因此它可以返回的值必须编码在表单的结构本身中。用户选择的哪个 option 的值，就会作为相应变量的值发送到 PHP 程序。例如，如果用户选择 groove 作为边框样式，则 $borderStyle 变量的值为“groove”。

## 现实世界中的应用

option 的 value 不一定非要是用户在表单上看到的内容。如果你想向用户显示一件事，但向服务器发送另一件事，这种“隐藏值”就非常有用。例如，你可能希望用户从多种颜色中进行选择。在这种情况下，你可能希望创建一个列表框，向用户显示多种颜色名称，但每个 option 对象对应的 value 属性可能是实际的十六进制值。在线购物环境中也使用类似的技巧，你可能允许用户按名称选择商品，但与该商品关联的值可能是其目录编号，在数据库环境中更易于处理。

你可以在列表框中启用多选。在这种情况下，变量包含一个响应列表。虽然管理此列表并不困难，但这属于另一章的内容（具体来说是第 4 章，“循环和数组”）。目前，请专注于单选列表框样式。

## 读取单选按钮组

CSS 允许开发者使用多种度量单位来指定尺寸。这是单选按钮组的理想位置，因为任何时候只有一个度量单位是合适的。尽管 borderMaker.html 页面上有四个不同的单选按钮，其 name 为 sizeType，但 PHP 程序只会提取一个 $sizeType 变量。所选选项关联的值将成为 $sizeType 变量的值。请注意，与 option 元素一样，单选按钮的 value 可能与其旁边显示的文本不同。还要记住，最好为一个单选按钮设置 checked 属性，以确保变量始终有值。





## 决定表单元素

你可能会怀疑所有这些表单元素是否都有必要，因为当它们到达 PHP 解释器时，最终都归结为一个名称和值。各种用户界面元素在几个方面确实会产生影响：

- 对于许多用户来说，使用鼠标比打字更容易。只要有可能，最好添加列表、复选框和选项，以便用户能更快地浏览你的表单。打字通常比其他元素提供的输入方式要慢得多。
- 界面元素（尤其是下拉列表框）在屏幕空间利用方面非常高效。你可以通过有效使用下拉列表，在小屏幕上放置大量选项。虽然你可能不认为空间是个问题，但看看现在有多少人正在使用 PDA 和手机上网吧。
- 作为程序员，如果你能预测用户会发送什么，你的生活会轻松得多。当用户输入内容时，他们会拼写和语法错误，使用奇怪的缩写，并且完全不可预测。如果你尽可能限制选择，就不太可能让用户感到沮丧。

## 回到故事程序

本章开头介绍的 Story 程序是一个将你所学的所有新元素整合在一起的机会。该程序没有引入任何新内容，但它能帮助你看到更大的上下文。

### 设计故事

虽然编写这个程序并不特别困难，但如果你只是打开文本编辑器就开始盲目编码，就会遇到问题。提前规划真的很有价值。最重要的思考发生在你写下第一行代码之前。

首先思考你的故事。你可以写自己的故事，或者修改一些现有文本以产生幽默效果。我为了我的故事翻阅了一本儿歌书。无论你如何构思故事，在开始编写代码之前，先把故事准备好。我先在文本编辑器里写了《小牧童蓝衣男孩》的原始未修改版本，以便欣赏其艺术天才——然后把它改得面目全非。

当你浏览原始散文时，寻找可以删除的关键词，并尝试找到一种描述，暗示原始单词而不泄露任何信息。例如，我打印了我的故事，在原始诗歌中圈出了单词 blue，并在另一张纸上写了 color。继续这样做，直到你找到了几个可以从原始故事中删除的单词。你应该有一个布满空洞的文档和一份提示列表。我的看起来像图 2.15。

![](img/0491b556bd59d854a92ff3f00714cc3a_72_0.png)

图 2.15 我在编写任何代码之前，先构思了故事和单词列表。

### 现实世界中

图 2.15 显示了作为 Word 文档编写的计划。虽然有时确实是这样做的（尤其是在专业编程环境中），但我实际上是在纸上写的计划。我以更整洁的格式重新制作了它，因为你不应该忍受我的手写体。

我通常在纸上、黑板上或可擦写白板上规划我的程序。我避免在电脑上规划程序，因为太容易诱惑人立即开始编程。重要的是，在担心如何实现计划之前，先让你的计划用英语描述你想做什么。大多数初学者（以及许多专业人士）开始编程太早，结果卡住了。你将在本章剩余部分看到，这个计划是如何演变成一个可运行程序的。

### 构建 HTML 页面

有了图 2.15 的基本大纲，就清楚 Story 程序应该如何创建了。它应该有两部分。第一部分是一个 HTML 页面，提示用户输入所有各种单词。以下是我的版本的代码：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Story</title>
<link rel = "stylesheet"
type = "text/css"
href = "story.css" />
</head>
<body>
<h1>Story</h1>
<h3>Please fill in the blanks below, and I'll tell
you a story</h3>
<form method = "post"
action = "story.php">
<fieldset>
<label>color:</label>
<input type = "text"
name = "color" />
<label>instrument:</label>
<input type = "text"
name = "instrument" />
<label>animal:</label>
<input type = "text"
name = "animal" />
<label>another animal:</label>
<input type = "text"
name = "anim2" />
<label>one more animal:</label>
<input type = "text"
       name = "anim3" />

<label>place: </label>
<input type = "text"
       name = "place" />

<label>vegetable: </label>
<input type = "text"
       name = "vegetable" />

<label>structure: </label>
<input type = "text"
       name = "structure" />

<label>action: </label>
<select name = "action">
  <option value = "fast asleep">fast asleep</option>
  <option value = "drinking cappuccino">drinking cappuccino</option>
  <option value = "wandering around aimlessly">wandering around aimlessly</option>
  <option value = "doing nothing in particular">doing nothing in particular</option>
</select>

<button type = "submit">
  Tell me the story
</button>
</fieldset>

</form>
</body>
</html>
```

HTML 本身没有什么特别令人兴奋的。事实上，由于我有计划，我确切地知道自己在询问什么，并创建了表单元素来提出每个问题。我为最后一个问题使用了列表框，以便可以放入一些有趣的建议。请注意，我稍微改变了一下顺序，只是为了让用户措手不及。

你可能还会注意到，我依赖 CSS 文件来进行格式化。如果你只是在编辑器中输入这个 HTML，它看起来不会很好看。如果你想让东西看起来不错，你需要 CSS 文件（包含在光盘中）。

当你编写连接到脚本的页面时，检查几件事：

- 确保你已添加 action 属性。
- 确保表单标签中有正确的 action 属性。
- 确保每个表单元素都有适当的 name 属性。
- 如果你有单选按钮或选项对象，请确保每个都有适当的 value。
- 确保表单中某处有一个提交按钮。
- 不要忘记结束你的表单标签。如果你忘记包含 </form>，你的浏览器可能工作正常，但你不知道用户的浏览器会如何表现。
- 确保表单作为 XHTML strict 验证。这可以防止许多其他难以找到的错误。

### 构建故事

如果你已经规划并确保变量工作正常，构建故事本身非常简单。我所要做的就是按照计划中写好的方式写出故事，在适当的位置插入变量。以下是完成的 story.php 页面的代码：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Little Boy Who?</title>
<style type = "text/css">
h1, h2 {
text-align: center;
}
</style>
</head>
<body>
<h1>Little Boy Who?</h1>
<?php
$color = filter_input(INPUT_POST, "color");
$instrument = filter_input(INPUT_POST, "instrument");
$anim1 = filter_input(INPUT_POST, "anim1");
$anim2 = filter_input(INPUT_POST, "anim2");
$anim3 = filter_input(INPUT_POST, "anim3");
$place = filter_input(INPUT_POST, "place");
$vegetable = filter_input(INPUT_POST, "vegetable");
$structure = filter_input(INPUT_POST, "structure");
$action = filter_input(INPUT_POST, "action");
print <<<HERE
<h2>
Little Boy $color, come blow your $instrument!<br />
The $anim1's in the $place, the $anim2's in the $vegetable.<br />
Where's the boy that looks after the $anim3?<br />
He's under the $structure, $action.
</h2>
HERE;
?>
</body>
</html>
```

一旦你创建了故事，设置了变量，并确保所有变量都正确发送，故事程序本身几乎是微不足道的。story.php 代码的大部分是纯 HTML。唯一在 PHP 中的部分是一个长的 print 语句，它使用 print <<<HERE 语法来打印一长行带有嵌入 PHP 变量的 HTML 文本。故事本身就是这段长长的连接文本。

同时，使用 HTML 验证器检查 PHP 脚本的结果。这最容易通过 Firefox 的 HTML 验证扩展程序完成。验证器可以帮助你找到 HTML 中的小错误，否则你可能找不到（但这些错误最终会给你带来问题）。





## SUMMARY

本章，你学习了一些非常重要的概念：什么是变量，以及如何在 PHP 中创建变量；如何通过修改表单的 method 和 action 属性将表单连接到 PHP 程序；以及如何编写普通链接向服务器端脚本发送值。你构建了能响应各种输入元素的程序，包括下拉列表、单选按钮和列表框。你经历了从头到尾编写程序的过程，包括关键的规划阶段、创建用于用户输入的表单，以及使用这些输入生成有趣的输出。

## CHALLENGES

- 1. 编写一个网页，询问用户的名和姓，然后使用 PHP 脚本为该人写一封格式信。告知用户他可能是百万富翁。
- 2. 编写一个自定义网页，使用嵌入数据技巧为你喜欢的网络搜索、本地新闻和天气以及其他你感兴趣的元素生成自定义链接。
- 3. 编写你自己的故事游戏。找到或编写一些文本进行修改，创建一个合适的输入表单，并使用 PHP 脚本输出故事。

# CHAPTER 3
## 用条件和函数控制你的代码

你用计算机能做的最有趣的事情大多涉及让它做出决策。实际上，计算机看起来只能精确地决定事情。程序员生成代码，告诉计算机在不同情况下该做什么。在本章中，你将学习如何控制程序的流程：具体来说，如何：

- 创建一个随机整数
- 使用 `if` 结构更改程序的行为
- 编写条件以评估变量
- 使用 `else` 子句在条件不满足时提供指令
- 使用 `switch` 语句处理多个选择
- 构建函数以更好地管理代码
- 编写可以创建自己的表单的程序

### 检查“玫瑰周围的花瓣”游戏

图 3.1 中展示的“玫瑰周围的花瓣”游戏，说明了你在本章学到的所有新技能。

![](img/0491b556bd59d854a92ff3f00714cc3a_79_0.png)

图 3.1
这是一个古老骰子谜题的新变体。

*Petals* 游戏的前提非常简单。计算机掷一组五个骰子，并要求用户猜测玫瑰周围花瓣的数量。用户输入一个数字并按下按钮。计算机指示该值是否正确，并提供一组新的骰子。一旦用户理解了秘密，这是一个非常简单的游戏，但要弄清楚它的工作原理可能需要很长时间。在学习它是如何完成之前，先试试这个游戏。

> 如果你很难解开这个谜题，不要太难过。根据 *Personal Computing* 杂志，这个游戏在 70 年代末的一次飞机旅行中向许多软件高管展示了。在场的大多数人都解开了，但花最长时间得出答案的人是比尔·盖茨。

### 创建随机数

骰子游戏和许多其他游戏一样，依赖随机数生成来使事情变得有趣。大多数编程语言至少有一种创建随机数的方法。PHP 的 `rand()` 函数使创建随机数变得容易。

### 查看 Roll Em 程序

图 3.2 中展示的 Roll Em 程序演示了 `rand` 函数如何生成虚拟骰子。

![](img/0491b556bd59d854a92ff3f00714cc3a_80_0.png)

图 3.2 骰子掷出是由 PHP 随机生成的。

Roll Em 程序的代码显示随机数生成是多么容易：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Roll Em!</title>
</head>
<body>
<h1>Roll Em!</h1>
<h3>Demonstrates rolling a die</h3>

<?php

$roll = rand(1,6);

print <<< HERE

<p>You rolled a $roll.</p>
<p>
<img src = "die$roll.jpg"
     alt = "die: $roll" />
</p>
HERE;
?>
<p>
Refresh this page in the browser to roll another die.
</p>
</body>
</html>
```

rand() 函数生成 1 到 6 之间（包括 1 和 6）的随机数，并将结果值存储在 $roll 变量中。rand 函数期望两个参数：第一个值是最小数字，第二个值表示最大数字。

由于我要复制一个普通的六面骰子，我告诉 rand() 函数返回 1 到 6 之间的值。由于我知道 rand() 会返回一个值，我将该结果值赋给变量 $roll。当下面这行执行完毕时，$roll 变量中就有一个随机值：

```
$roll = rand(1,6);
```

最小可能值是 1，最大可能值是 6，该值没有小数部分。（换句话说，它永远不会是 1.5。）

![](img/0491b556bd59d854a92ff3f00714cc3a_81_0.png)

如果你来自其他编程语言，你可能会对 PHP 生成随机数的方式感到惊讶。大多数语言允许你创建 0 到 1 之间的随机浮点值，然后要求你将该值转换为你想要的任何范围。PHP 允许——实际上，要求——你在一个范围内创建随机整数，这通常正是你想要的。如果你真的想要 0 到 1 之间的值，你可以生成 0 到 1,000 之间的随机数，然后将该值除以 1,000。

### 打印相应的图像

注意我在前面的代码中使用变量插值的巧妙方式。我仔细地将第一张图片命名为 die1.jpg，第二张命名为 die2.jpg，以此类推。当我准备将图像打印到屏幕上时，我使用了一个普通的 HTML 图像标签，其源设置为 die$roll.jpg。如果 $roll 是 3，图像显示 die3.jpg。

请注意，此示例期望文件具有特定名称，并且位于 PHP 程序的同一目录中，因此你必须在程序的同一目录中有一个名为 die3.jpg 的文件，否则事情将无法正确运行。

如果你知道文件名的结构，变量插值可以是一个绝妙的技巧。你可能还记得第 2 章“使用变量和输入”中提到，插值是允许你通过简单使用变量名将变量嵌入到带引号的字符串中的技术。

### 使用 if 语句控制程序流程

计算机所做的最有趣的事情之一就是看起来能做出决策。决策能力是一种幻觉。程序员在计算机中存储非常具体的指令，计算机根据这些指令行动。这种行为的最简单形式是一个称为 if 语句的结构。

### 在现实世界中

本章中的骰子游戏展示了图形图像使你的程序更有趣、更好玩的力量。你可以通过多种方式为你的程序获取图形。最简单的方法是在网上找到现有图像。虽然这在技术上非常简单，但网络上的许多图像都归某人所有。尊重原始所有者的知识产权。为你使用的任何图像获得许可。

另一种替代方案是自己创建图形。即使你完全没有艺术天赋，现代软件和技术也使生成可接受的图形变得非常容易。你可以使用数码相机和免费图形编辑器做很多事情。即使你雇佣专业艺术家为你的程序制作图形，你可能仍然需要能够勾勒出你想要的东西。本书的光盘中包含几个非常强大的免费图像编辑程序，包括 Gimp (http://www.gimp.org) 和 IrfanView (http://www.irfanview.com)。

### 介绍 Ace 程序

你可以使用 if 结构改进 Roll Em 程序。接下来是 Ace 程序。图 3.3 显示了程序掷出除 1 以外的任何值时的结果。

![](img/0491b556bd59d854a92ff3f00714cc3a_83_0.png)

**图 3.3** 当掷出的不是 1 时，没有什么有趣的事情发生。

但是，当程序掷出 1 时，这个程序会做一些令人兴奋的事情（好吧，有点令人兴奋），如图 3.4 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_83_1.png)

**图 3.4** 一个 A 会产生一个奢侈的多媒体事件。我稍后会加上跳舞的河马。




## 创建条件

表面上看，Ace 程序的行为非常简单直接：只有在掷骰子结果为 1 时，它才会做一些有趣的事情；其他任何情况下都不会做那件有趣的事。虽然这是一个简单的想法，但其含义深远。Ace 程序中同样的简单机制，是所有复杂计算机行为的基础，从飞行模拟器到心脏监视器均是如此。查看 Ace 程序的代码，看看你能否发现新元素：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Ace!</title>
</head>
<body>
<h1>Ace!</h1>
<h3>Demonstrates if statement</h3>
<div>
<?php
$roll = rand(1,6);
print "You rolled a $roll";
if ($roll == 1){
print "<h1>That's an ace!!!!!</h1>";
} // end if
print "<br />";
print "<img src = \"die$roll.jpg\" alt = \"die: $roll\" />";
?>
</div>
<p>
Refresh this page in the browser to roll another die.
</p>
</body>
</html>
```

这个程序的秘诀在于如下片段：

```
if ($roll == 1)
{
 print "<h1>That's an ace!!!!!</h1>";
} // end if
```

打印 "That's an ace!!!!!" 的那行代码并非每次运行程序时都会执行。只有当某个条件为真时才会执行。if 语句用于设置待求值的条件。在此例中，该条件读作“$roll 等于 1”。如果该条件为真，则左花括号 ({) 和右花括号 (}) 之间的所有代码都会求值。如果条件不为真，则花括号之间的代码将被完全跳过。

条件可以看作是一个可求值为真或假的表达式。任何可以返回真或假值的表达式都可用作条件。大多数条件与 Ace 程序中的条件非常相似。此条件检查变量 $roll，看它是否等于值 1。

请注意，相等性由两个等号 (==) 表示。

这一点很重要，因为计算机程序远不如人类灵活。我们人类经常使用同一符号表示不同含义。虽然计算机语言也可以这样做，但这往往会导致问题。单个等号保留用于赋值。你应该将此行读作 x 得到 5，表示值 5 正在被赋给变量 $x：

```
$x = 5;
```

以下代码片段应读作“x 等于 5”，因为它正在测试相等性。

```
$x == 5;
```

它本质上是在询问 x 是否等于 5。像 $x == 5 这样的条件不能独立存在。相反，它用于某种其他结构中，例如 if 语句。

## 探索比较运算符

相等性 (==) 并非 PHP 允许的唯一比较类型。你可以使用多种比较运算符来比较变量和值，或两个变量。表 3.1 描述了比较运算符。

这些比较运算符适用于任何类型的数据，尽管在非数值数据上使用这些数学运算符时，结果可能会有点奇怪。例如，如果你有如下条件，结果将为真：

```
"a" < "b"
```

| 运算符 | 描述 |
| :--- | :--- |
| == | 等于 |
| < | 小于 |
| > | 大于 |
| <= | 小于或等于 |
| >= | 大于或等于 |
| != | 不等于 |

之所以得到该结果，是因为按字母顺序，字母 a 在 b 之前，因此它的值“更小”。

## 创建 if 语句

if 语句以关键字 if 开头，后跟括号内的条件。右括号之后是左花括号：{。你可以在左花括号和右花括号之间放置任意多行代码。只有在条件为真时，花括号之间的代码才会执行。如果条件为假，程序控制流将转到右花括号之后的下一行。

在以花括号结尾的行上不需要加分号。习惯上将左花括号和右花括号之间的所有代码进行缩进。

## 代码风格

PHP 处理器会忽略 PHP 代码中的空格和回车符，因此你可能会想，是否有必要如此关注代码的缩进方式、花括号的位置等等。虽然 PHP 处理器不关心你如何格式化代码，但人类读者关心。程序员们会对如何格式化代码进行激烈的争论。

如果与团队一起编写代码（例如，在大型项目或课程中），通常会获得一份你需要遵循的风格指南。独自工作时，你采用的特定风格不如在编码中保持一致性重要。本书中我采用的特定风格惯例相当常见、相对易读，并且易于适应多种语言。

如果你没有自己的编程风格，本书中的风格是一个很好的起点。但是，如果你的团队领导或老师要求另一种风格，请适应它。无论你使用哪些特定的风格指南，缩进代码、在程序中大量放置注释、并使用空白来使程序更易于阅读和调试，都是非常合理的做法。

![](img/0491b556bd59d854a92ff3f00714cc3a_87_0.png)

不要在 if 行末尾加分号。以下代码将打印“we must be near a black hole。”

```
if ("day" == "night") {
    print "we must be near a black hole";
} // end if
```

当处理器看到 (“day” == “night”) 后面的分号时，它认为如果条件为真则没有代码可求值。该条件实际上被忽略了。本质上，花括号表示一整组行应被视为一个结构，而该结构是当前逻辑行的一部分。

## 处理否定结果

Ace 程序展示了如何编写处理条件的代码。大多数时候，你希望程序在条件为真时做一件事，在条件为假时做另一件事。大多数语言都包含 if 语句的一种特殊变体，用于处理正好这种类型的应急情况。

## 演示“ACE 或不”程序

Ace or Not 程序是基于 Ace 程序构建的，但有一个重要区别，如图 3.5 和 3.6 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_88_0.png)

**图 3.5** 如果程序掷出 1，它仍会大喊“那是个 ace!!!!!”

![](img/0491b556bd59d854a92ff3f00714cc3a_88_1.png)

**图 3.6** 如果程序掷出的不是 1，它仍有信息要告诉用户。

当条件为真时，程序做一件事；当条件为假时，程序做另一件事。

## 使用 else 子句

Ace or Not 程序的代码展示了 else 子句如何根据不同条件允许多种行为：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Ace or Not</title>
</head>
<body>
<h1>Ace or Not</h1>
<h3>Demonstrates if statement with else clause</h3>
<div>
<?php
$roll = rand(1,6);
print "<p>You rolled a $roll</p>\n";
if ($roll == 1){
print "<h1>That's an ace!!!!</h1>\n";
} else {
print "<p>That's not an ace...</p>\n";
} // end if
print "<img src = \"die$roll.jpg\" alt = \"$roll\" />";
?>
<p>Refresh this page in the browser to roll another die.</p>
</div>
</body>
```

这段代码中有趣的部分在于 if 语句附近：

```
if ($roll == 1){
print "<h1>That's an ace!!!!</h1>\n";
} else {
print "<p>That's not an ace...</p>\n";
} // end if
```

如果条件 $roll == 1 为真，程序将打印 “That's an ace!!!!!”；如果条件不为真，则改为执行 else 和 if 结构末尾之间的代码。

请注意结构和缩进。一段代码（位于条件和 else 语句之间，用花括号括起来）在条件为真时出现。如果条件为假，则执行 else 和 if 结构末尾之间的代码（同样用花括号括起来）。你可以在任一段中放置任意多的代码。只有一段会运行（取决于条件），但可以保证其中一段会执行。

## 处理多个值

你常常会发现自己在处理更复杂的数据。例如，你可能希望对六种可能的掷骰结果分别做出不同响应。图 3.7 和 3.8 中所示的二进制骰子程序正是通过展示掷骰结果的二进制表示，演示了这种情况。

![](img/0491b556bd59d854a92ff3f00714cc3a_90_0.png)

图 3.7
掷出的是 3，程序显示该值的二进制表示。

## 编写二进制骰子程序

二进制骰子程序的 if 结构比其他程序稍微复杂一些，因为二进制值应针对六种可能的结果各不相同。




![](img/0491b556bd59d854a92ff3f00714cc3a_91_0.png)

### 图 3.8
再次掷骰后，程序会报告新掷出值的二进制表示。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Binary Dice</title>
</head>
<body>
<h1>Binary Dice</h1>
<h3>Demonstrates multiple if structure</h3>
<?php
$roll = rand(1,6);
if ($roll == 1){
$binValue = "001";
} else if ($roll == 2){
$binValue = "010";
} else if ($roll == 3){
$binValue = "011";
} else if ($roll == 4){
$binValue = "100";
} else if ($roll == 5) {
$binValue = "101";
} else if ($roll == 6) {
$binValue = "110";
} else {
print "I don't know that one...";
} // end if

print <<< HERE
<p>You rolled a $roll</p>

<p>
<img src = "dice$roll.jpg"
alt = "dice: $roll" />
</p>

<p>
In binary, that's $binValue.
</p>

HERE;
?>
<p>
Refresh this page in the browser to roll another die.
</p>
</body>
</html>
```

## 使用多个 else if 子句

二进制骰子程序只有一个 if 结构，但该结构包含多个 else 子句。第一个条件只是检查 $roll 是否等于 1。如果是，则运行相应的代码，将 1 的二进制表示赋给 $binValue 变量。如果第一个条件为假，程序会查看所有连续的 else if 子句，直到找到一个求值为 TRUE 的条件。如果没有任何条件为真，则执行 else 子句中的代码。

你可能会惊讶于我竟然在这段代码中加入了一个 else 子句。既然你知道 $roll 的值必须在 1 到 6 之间，并且已经检查了每个值，那么程序永远不需要求值 else 子句。但编程中的事情并不总是按预期进行，因此即使你不认为会用到它，在 else 子句中放置一些代码也是个好主意。与程序在用户使用时莫名其妙地崩溃相比，从程序中收到一条解释发生了意外情况的消息要好得多。

多条件 if 语句的缩进很有用，这样你就可以分辨出代码的哪些部分属于 if 结构，哪些部分是在特定条件为真时打算执行的。

## 使用 switch 结构简化编程

二进制骰子程序中的情况出现得足够频繁，以至于为将一个变量与多个可能值进行比较而设计了另一种结构。就用户而言，图 3.9 中的开关骰子程序与二进制骰子程序看起来完全一样，只是开关骰子显示掷出值的罗马数字表示。

![](img/0491b556bd59d854a92ff3f00714cc3a_93_0.png)

### 图 3.9 此版本以罗马数字显示骰子点数。

虽然最后两个程序的外观极其相似，但底层代码已更改，以说明一个名为 switch 结构的非常实用的装置。该装置首先定义一个表达式，然后根据该表达式的值定义一系列分支。

## 构建开关骰子程序

开关骰子程序的代码与二进制骰子代码看起来不同，但结果基本相同——只不过这个程序说的是拉丁语而不是极客语（抱歉，这个双关语很糟糕）：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Switch Dice</title>
</head>
<body>
<h1>SwitchDice</h1>
<h3>Demonstrates switch structure</h3>
<?php
$roll = rand(1,6);
switch ($roll){
case 1:
$romValue = "I";
break;
case 2:
$romValue = "II";
break;
case 3:
$romValue = "III";
break;
case 4:
$romValue = "IV";
break;
case 5:
$romValue = "V";
break;
case 6:
$romValue = "VI";
break;
default:
    print "This is an illegal die!";
} // end switch
```

```
print <<< HERE

<p>You rolled a $roll.</p>

<p>
<img src = "die$roll.jpg"
     alt = "die: $roll" />
</p>

<p>In Roman numerals, that's $romValue.</p>

HERE;
?>
<p>
Refresh this page in the browser to roll another die.
</p>
</body>
</html>
```

## 使用 switch 结构

当你有一个变量需要与多个可能值进行比较时，switch 结构是最佳选择。使用 switch 关键字，后跟括号内的要评估的变量名。一组花括号表示接下来的代码块专注于评估该变量的可能值。

对于每个可能的值，使用 case 语句，后跟值，再跟冒号。用 break 语句结束每个 case，这表示程序应停止考虑当前 case 并准备处理下一个。

使用 `break` 语句可能是使用 `switch` 语句中最棘手的部分——尤其是如果你熟悉 Visual Basic 之类的语言，该语言不需要这种结构。将 `break` 语句添加到每个 case 的末尾非常重要，否则程序流程就会“穿透”到下一个可能的值，即使该值否则不会求值为 true。作为初学者，你应该始终将 `break` 语句放在每个 case 的末尾。

最后一个 case 称为 `default`，其工作方式类似于多值 `if` 语句中的 `else` 子句。它定义了在没有其他 case 处于活动状态时要执行的代码；即使你认为计算机不可能进入这个默认选项，测试 `default` case 也是明智的。疯狂的事情会发生。最好做好准备。

## 将表单及其结果合并

到目前为止，你的大多数 PHP 程序都有两个不同的文件。一个 HTML 文件包含一个表单，该表单调用 PHP 程序。跟踪两个单独的文件可能很乏味。使用 `if` 语句将两个功能合并到一个页面中。

图 3.10 和 3.11 中所示的 Hi User 程序与第 2 章“使用变量和输入”中的对应程序非常相似，但有一个重要区别。它不是一个 HTML 页面和一个单独的 PHP 程序，而是整个程序都位于服务器上的一个文件中。

![](img/0491b556bd59d854a92ff3f00714cc3a_96_0.png)

### 图 3.10
HTML 页面实际上是通过“Hi User” PHP 代码生成的。

![](img/0491b556bd59d854a92ff3f00714cc3a_97_0.png)

### 图 3.11
结果由完全相同的“Hi User”程序生成。

hiUser 新版本的代码展示了如何实现这个技巧：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hi User</title>
</head>
<body>
<h1>Hi User</h1>
<?php
if (filter_has_var(INPUT_POST, "userName")){

// the form exists, so work with it
$userName = filter_input(INPUT_POST, "userName");
print "<h2>Hi there, $userName!</h2>\n";
} else {
//there's no input. Create the form
print <<< HERE
<form action = ""
      method = "post">
<fieldset>
<label>Please enter your name</label>
<input type = "text"
       name = "userName" />
<button type = "submit">
submit
</button>
</fieldset>
</form>
HERE;
} // end 'value exists' if
?>
</body>
</html>
```

该程序首先查找名为 $userName 的变量是否存在。程序第一次被调用时没有 $userName 变量，因为程序不是从表单调用的。我通过首先检查变量的存在来预料这个问题：

```
if (filter_has_var(INPUT_POST, "userName")){
 // the form exists, so work with it
```

filter_has_var() 函数与 filter_input() 函数非常相似。它期望一个输入类型（通常是 INPUT_POST 或 INPUT_GET）和一个变量名。但是，filter_has_var() 是一个布尔函数，这意味着它返回 true 或 false。如果之前的表单有 userName 字段，则该函数返回 true（即使该字段为空）。如果字段不存在，则该函数返回 false。

测试变量的存在实际上是测试这是否是第一次通过该程序（会有多次）。如果程序从未被调用过，则变量不存在。如果变量尚不存在，程序会创建适当的表单以从用户处获取数据。如果变量存在，程序会分支到处理该数据的代码。





这里的关键思想是程序会运行多次。当用户首次链接到 hiUser.php 时，程序会创建一个表单。用户在表单上输入一个值，并按下提交按钮。这会导致服务器上再次运行完全相同的程序。不过，这一次，$userName 变量不为空，因此程序不会生成表单，而是使用该变量的值来生成问候语。

服务器端编程经常以这种方式工作。用户在解决特定问题时，多次连续调用同一个程序并不罕见。你通常会使用 if 和 switch 语句等分支结构，根据用户当前的活动状态来控制程序流程。

如果你使用的是非常旧版本的 PHP（早于 5.2），可能无法使用 filter_has_var()。在这种情况下，请使用 $_REQUEST 从表单中提取值，然后使用 empty() 函数来确定该变量是否有值。有关使用 $_REQUEST 技术的更多信息，请参见第 5 章。

## 响应复选框

现在你已经知道如何使用 if 结构和 filter_has_var() 函数，可以处理复选框了。请查看以下 HTML 代码：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Checkbox Demo</title>
<link rel = "stylesheet"
type = "text/css"
href = "checkDemo.css" />
</head>
<body>
<h1>Checkbox Demo</h1>
<h2>Demonstrates checkboxes</h2>
<form action = "checkDemo.php"
method = "post">
<fieldset>
<legend>What would you like with that?</legend>
<input type = "checkbox"
name = "chkFries"
value = "1.00" /><label>Fries</label>
<input type = "checkbox"
name = "chkSoda"
value = ".85" /><label>Soda</label>
<input type = "checkbox"
name = "chkShake"
value = "1.30" /><label>Shake</label>
<input type = "checkbox"
name = "chkKetchup"
value = ".05" /><label>Ketchup</label>

<button type = "submit">
place order
</button>
</fieldset>
</form>

</body>
</html>
```

此代码生成图 3.12 所示的输出。

![](img/0491b556bd59d854a92ff3f00714cc3a_100_0.png)

图 3.12
此页面包含一系列复选框。

当用户提交此表单时，它会调用 checkDemo.php，其外观如图 3.13 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_101_0.png)

复选框与其他表单元素略有不同，后者始终返回名称/值对。复选框也有名称和值，但仅在复选框被选中时，复选框变量才会发送到服务器。例如，比较图 3.12 和 3.13。你可以看到，只有两个复选框被选中。这些复选框会报告值。如果未选中复选框，则其名称和值不会报告给程序。

请查看 checkDemo.php 程序的代码，以了解其工作原理：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>checkDemo.php</title>
</head>
<body>
<?php
$total = 0;
if (filter_has_var(INPUT_POST, "chkFries")){
print "<p>You wanted fries</p> \n";
$total += filter_input(INPUT_POST, "chkFries");
}

if (filter_has_var(INPUT_POST, "chkSoda")){
print "<p>You wanted a soda</p> \n";
$total += filter_input(INPUT_POST, "chkSoda");
}

if (filter_has_var(INPUT_POST, "chkShake")){
print "<p>You wanted a shake</p> \n";
$total += filter_input(INPUT_POST, "chkShake");
}

if (filter_has_var(INPUT_POST, "chkKetchup")){
print "<p>You wanted ketchup</p> \n";
$total += filter_input(INPUT_POST, "chkKetchup");
}

print "<p>The total cost is: \${$total}</p> \n";
?>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_102_0.png)

复选框与其他表单元素略有不同。如果你尝试使用 filter_input() 读取复选框的值，而该复选框未被选中，你会得到一个错误。如果表单包含复选框，你必须先检查变量是否存在，如果存在，则对其进行处理。

程序的第一部分只是打印出预期的变量。如你所见，如果未选中复选框，则关联的变量永远不会被创建。你可以使用 filter_has_var() 函数来确定复选框是否已被选中。我汇总了所有选中复选框关联的值，以获得总计。

## 使用函数封装程序部分

你的程序很快就会变得复杂。一旦代码在编辑器中稍大于一屏，跟踪起来就会困难得多。程序员喜欢将代码分解为称为函数的较小段落，以帮助理清思路。函数就像一个微型程序，旨在把一项工作做好。请参看图 3.14 作为示例。

### 检查《这位老人》程序

歌词通常具有非常重复的特点。图 3.14 中展示的《这位老人》歌曲就是一个很好的例子。每节诗都不同，但副歌始终相同。在编写此类歌曲歌词时，你会写每一节诗，但副歌只写一次。之后，你只需写“副歌”。这与编程语言中的函数非常相似。This Old Man 程序的代码说明了这一点：

![](img/0491b556bd59d854a92ff3f00714cc3a_103_0.png)

图 3.14 这首歌具有简单的模式：诗节，副歌，诗节，副歌。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>This Old Man</title>
</head>
<body>
<h1>This Old Man</h1>
<h3>Demonstrates use of functions</h3>
<?php
verse1();
chorus();
verse2();
chorus();

function verse1(){
print <<<HERE
<p>
This old man, he played 1<br />
He played knick-knack on my thumb
</p>
HERE;
} // end verse1
}

function verse2(){
print <<<HERE
<p>
This old man, he played 2<br />
He played knick-knack on my shoe
</p>
HERE;
} // end verse2
}

function chorus(){
print <<<HERE
<p>
...with a knick-knack<br />
paddy-whack<br />
give a dog a bone<br />
this old man came rolling home<br />
</p>
HERE;
} // end chorus
}

?>
</body>
</html>
```

仔细检查此代码可以了解其工作原理。程序的主体部分非常简单：

```
verse1();
chorus();
verse2();
chorus();
```

## 创建新函数

This Old Man 代码似乎包含一些新的 PHP 函数。我先调用了 verse1() 函数，然后是 chorus() 函数，依此类推。这些新函数并非随 PHP 一起提供。相反，我将它们作为页面的一部分创建。你可以将一组指令存储为一个名称。这实际上在 PHP 中构建了一个新的临时命令，因此你可以组合简单命令来完成复杂任务。

构建函数很简单。使用关键字 function，后跟函数名和一组括号。暂时保持括号为空；你将在下一节中学习如何使用此功能。使用一对花括号 ({}) 将一系列代码行组合为一个函数。不要忘记右花括号 (}) 来结束函数定义。在函数的开始和结束之间缩进所有内容是个好习惯。

![](img/0491b556bd59d854a92ff3f00714cc3a_105_0.png)

当你查看我的代码时，你会注意到有一行我从不缩进：用于多行字符串的 HERE 标记。单词 HERE 就像一个结束引号，必须完全位于屏幕左侧，因此无法缩进。

![](img/0491b556bd59d854a92ff3f00714cc3a_105_1.png)

你可以使用任何喜欢的函数名（只要避免空格和标点符号）。不过要小心：如果你尝试定义一个已存在的函数，肯定会感到困惑。PHP 已内置大量函数。如果你在使用某个函数时遇到奇怪的问题，请查看在线帮助，了解该函数是否已存在。

chorus() 函数在此程序中特别有用，因为它可以重复使用。每次都不需要重写副歌的代码，只需调用函数即可。

## 使用参数和函数值

函数旨在独立封装。这很好，因为整个程序可能太复杂，难以理解。如果你将复杂程序分解为较小的函数，每个函数都可以设置为独立工作。当你在函数内部工作时，你不必



无需担心函数外部的任何内容。如果你在函数内部创建变量，一旦离开函数，该变量就会销毁。这可以防止许多错误潜入你的代码。

函数如此自包含的弊端在于，当你希望它们处理外部数据时，问题就显现出来了。你可以通过几种方式实现这一点。

- 向函数发送参数，这允许你确定函数启动时发送给它的一个或多个值。
- 为函数提供返回值。

图3.15所示的param程序展示了“这位老人”歌曲的另一种形式。尽管用户可能同样 unaware，但这个更复杂的程序与第一个“这位老人”程序之间存在一些重要差异。

## 检查Param.php程序

你可以创建更高效的函数。图3.15展示了“这位老人”歌曲的另一个版本，对用户来说看起来是一样的，但底层使用了更高效的结构。

![](img/0491b556bd59d854a92ff3f00714cc3a_106_0.png)

图3.15
这看起来像是同一位老人，但
这个更好。

请注意，图3.15的输出比3.14更长，但生成这个更长输出的代码却更短。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Param Old Man</title>
</head>
<body>
<h1>Param Old Man </h1>
<h3>Demonstrates use of function parameters</h3>
<?php
print verse(1);
print chorus();
print verse(2);
print chorus();
print verse(3);
print chorus();
print verse(4);
print chorus();

function verse($stanza){
switch ($stanza){
case 1:
$place = "thumb";
break;
case 2:
$place = "shoe";
break;
case 3:
$place = "knee";
break;
case 4:
$place = "door";
break;
default:
$place = "I don't know where";
} // end switch

$output = <<<HERE
<p>
This old man, he played $stanza<br />
He played knick-knack on my $place
</p>
HERE;
return $output;
} // end verse

function chorus(){
$output = <<<HERE
<p>
...with a knick-knack<br />
paddy-whack<br />
give a dog a bone<br />
this old man came rolling home<br />
</p>
HERE;
return $output;
} // end chorus

?>
</body>
</html>
```

### 查看主代码体中的封装

这段代码相比之前的版本有许多改进。首先，看看主代码体，它是这样的：

```
print verse(1);
print chorus();
print verse(2);
print chorus();
print verse(3);
print chorus();
print verse(4);
print chorus();
```

该程序先打印第一节，然后是副歌，接着是第二节，然后是副歌，依此类推。如何生成所有这些内容的细节留给各个函数处理。这是封装的一个示例。封装很好，因为它允许你在多个层次上思考问题。在最高层次上，你关注主要思想（打印节和副歌），但不太关心确切的细节。当你谈论自己的一天时，也会使用同样的技巧：“我开车去上班，开了几次会，去吃了午饭，还上了一节课。”你通常不会描述每个任务的每个细节。每个主要任务以后可以分解为其组成部分的任务。（如果有人问，你可以详细描述会议：“我拿了杯咖啡，看起来正在PDA上疯狂做笔记，在纸牌游戏中创下新高分的同时假装在做笔记，在议程上涂涂画画，并在演示期间打瞌睡。”）

### 返回值：chorus()函数

代码主体部分另一个有趣的地方是使用了`print()`函数。在上一个程序中，我直接写了`chorus()`，程序就打印了那节。在这个程序中，我做得略有不同。`chorus()`函数实际上并没有向屏幕打印任何内容。相反，它将副歌作为一个大字符串创建出来，并将该值返回给程序，程序可以随意处理它。

这种行为对你来说并不新鲜。想想`rand()`函数。它总是向程序返回一个值。这个程序中的函数工作方式相同。再看一下`chorus()`函数，你就明白我的意思了：

```
function chorus(){
    $output = <<<HERE
    <p>
    ...with a knick-knack<br />
    paddy-whack<br />
    give a dog a bone<br />
    this old man came rolling home<br />
    </p>
    HERE;
    return $output;
} // end chorus
```

我先在函数中创建一个名为$output的新变量。你可以在函数内部通过提及变量名来创建变量，就像在程序主体中一样。但是，函数内部创建的变量在函数结束后就失去了意义。这很好，因为这意味着函数内部的变量仅属于该函数。你不必担心变量是否已经在程序的其他地方存在。你也不必担心如果错误地修改了现有变量可能出现的各种问题。我使用<<<HERE结构将一个长字符串（歌曲的实际副歌）赋值给$output变量。

函数的最后一行使用return语句将$output的值返回给程序。任何函数都可以以return语句结束。return关键字后面的任何值都会传递给程序。这是你的函数向主程序传递信息的一种方式。

### 在verse()函数中接受参数

更新版“这位老人”程序中最高效的部分是verse()函数。我没有为每一节编写不同的函数，而是编写了一个可以处理所有节的函数。在仔细分析歌曲后，我注意到每一节与其他节非常相似。区分每一节的唯一因素是老人演奏了什么（始终是节号）以及他在哪里演奏（与节号押韵的东西）。如果我能指定要演奏哪一节，生成正确的节应该很容易。

请注意，当主体调用verse()函数时，它总是在括号中指定一个节号。例如，它引用了verse(1)和verse(3)。这些命令都会调用verse函数，但它们向函数发送不同的值（1和3）。再看一下verse()函数的代码，看看函数如何响应这些输入：

```
function verse($stanza){
switch ($stanza){
case 1:
$place = "thumb";
break;
case 2:
$place = "shoe";
break;
case 3:
$place = "knee";
break;
case 4:
$place = "door";
break;
default:
$place = "I don't know where";
} // end switch

$output = <<<HERE
<p>
This old man, he played $stanza<br />
He played knick-knack on my $place
</p>
HERE;
return $output;
} // end verse
```

在这个函数中，我在函数定义中将$stanza指定为参数。参数只是与函数关联的变量。如果你创建一个带有参数的函数，那么每次调用函数时都必须提供某种值。参数变量会自动从主体接收值。例如，如果程序说verse(1)，则会调用verse函数，$stanza变量包含值1。然后，我使用switch语句根据$stanza的值填充$place变量。最后，我使用$stanza和$place变量创建了$output变量，并返回了$output的值。

![](img/0491b556bd59d854a92ff3f00714cc3a_111_0.png)

你可以创建带有多个参数的函数。只需在函数定义的括号内声明多个变量，并确保使用适当数量的参数调用函数。确保用逗号分隔参数。

## 管理变量作用域

你已经学习了一些让主程序与函数共享变量信息的方法。除了参数传递之外，有时你希望函数能够访问在主程序中创建的变量。这一点尤其正确，因为PHP自动创建的所有变量（例如来自表单的变量）都是在主级别生成的。当你希望函数使用在主级别创建的变量时，必须告诉PHP。这些程序级变量也称为全局变量。

![](img/0491b556bd59d854a92ff3f00714cc3a_111_1.png)

如果你用过其他语言编程，肯定会被PHP处理全局变量的方式搞混。在大多数语言中，在主级别创建的任何变量都会自动对每个函数可用。在PHP中，你必须在函数内部指定变量将在函数外部共享。




## 查看作用域演示

为了说明全局变量的概念，请查看作用域演示，如图3.16所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_112_0.png)

图3.16 变量$a在函数内保留其值，但$b不保留。

请注意，此程序中的警告消息是故意的。如果您没有显式设置变量的作用域，可能会出现此类错误。

查看作用域演示的代码，看看它是如何工作的：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Scope Demo</title>
</head>
<body>
<h1>Scope Demo</h1>
<h2>Demonstrates variable scope</h2>
<?php
$a = "I have a value";
$b = "I have a value";

print <<<HERE
<p>
outside the function, <br />
\$a is "$a", and<br />
\$b is "$b"
</p>
HERE;

myFunction();

function myFunction(){
    //make $a global, but not $b
    global $a;

    print <<<HERE
    <p>
    inside the function, <br />
    \$a is "$a", and<br />
    \$b is "$b"
    </p>
    HERE;
} // end myFunction

?>
</body>
</html>
```

我为此演示创建了两个变量：$a和$b。我给它们都赋了值"我有一个值"。作为测试，我打印出了$a和$b的值。

![](img/0491b556bd59d854a92ff3f00714cc3a_114_0.png)

请注意，我在以下行中使用的技巧，以便在引号中显示实际的美元符号：

```
\$a is "$a", and<br />
```

当PHP在引号内看到美元符号时，它通常期望正在处理一个变量。有时（如本例所示）我们确实想打印一个美元符号。您可以在美元符号前加上反斜杠以使符号出现。因此，print $a打印变量$a的值，但print \$a打印值"$a"。

## 回到花瓣游戏

在本章开头，我向您展示了"玫瑰周围的花瓣"游戏。这个游戏使用了您迄今学到的所有技能，包括本章的新概念。如果您还没有这样做，请现在玩这个游戏，以便您可以看到它是如何工作的。

花瓣游戏的基本计划如下：每次绘制页面时，它会随机生成五个骰子，并根据一个超级秘密公式计算正确的花瓣数量。页面包含一个表单，其中有一个名为guess的文本区域供用户输入答案。表单还包含一个名为numPetals的隐藏字段，它告诉程序正确答案是什么。

## 程序不能记住正确答案吗？

既然程序最初生成了正确答案，您可能会惊讶地发现，正确答案必须隐藏在网页中，然后由生成它的同一程序检索。客户端和服务器之间的每次联系都是全新的。

当用户第一次玩游戏时，页面被发送到浏览器，连接完全中断，直到用户点击提交按钮。当用户提交表单时，花瓣程序会重新开始。用户可能在睡前玩游戏，然后让页面在电脑上过夜。与此同时，其他一百人可能会使用该程序。目前，请使用隐藏数据来帮助跟踪用户的情况。在本书后面，您将学习一些其他巧妙的方法来跟踪用户的情况。

花瓣游戏没有引入任何新内容，但它比您迄今看到的任何其他程序都要稍长一些。我以较小的块介绍代码。所有代码都按顺序显示，但不是在一个长代码示例中。请在光盘上查看完整的程序。

## 起始HTML

像大多数PHP程序一样，花瓣游戏使用一些HTML来设置一切。HTML非常基础，因为PHP代码创建了大部分有趣的HTML。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>petals.php</title>
<link rel = "stylesheet"
 type = "text/css"
 href = "petals.css" />
</head>
<body>
<h1>Petals Around the Rose</h1>
```

petals.css样式表包含获得我想要的外观和感觉所需的所有样式信息。

## 主体代码

主PHP代码段有三个主要任务：打印问候语、打印骰子和打印下一轮的表单。这些工作（恰如其分地）存储在三个不同的函数中。封装的一个目标是使主代码体尽可能整洁。在花瓣游戏中实现了这一目标。

```
<?php
printGreeting();
printDice();
printForm();
```

所有实际工作都交给了各个函数，这些函数将很快被描述。即使在看到函数本身之前，您也对每个函数的作用有很好的了解，并对程序的整体流程有很好的感觉。封装代码并为函数命名良好，会使您的代码更易于阅读和维护。不在函数中的那一行代码试图从表单加载$_numPetals变量。

## printGreeting()函数

printGreeting()函数向用户打印三种可能的问候语之一。如果用户从未调用过此程序，程序应提供欢迎词。如果用户之前来过，她已经猜了花瓣的数量。该猜测可能是正确的（在这种情况下适合祝贺消息）或不正确的，需要关于正确答案是什么的信息。printGreeting()函数使用switch语句来处理各种选项。

```
function printGreeting(){
    global $numPetals;
    $guess = filter_input(INPUT_POST, "guess");
    $numPetals = filter_input(INPUT_POST, "numPetals");

    if (!filter_has_var(INPUT_POST, "guess")){
        print "<h3>Welcome to Petals Around the Rose</h3>";
    } else if ($guess == $numPetals){
        print "<h3>You Got It!</h3>";
    } else {
        print <<<HERE
        <h3>from last try: </h3>
        <p>
        you guessed: $guess
        </p>
        <p>
        -and the correct answer was: $numPetals petals around the rose
        </p>
        HERE;
    } // end if
} // end printGreeting
```

此函数引用了$guess和$numPetals两个变量。由于两者可能被其他函数需要，它们在全局语句中定义。请注意，您可以在单个全局命令中为多个变量分配全局状态。

我使用filter_has_var()来确定$guess变量是否为空。如果是用户第一次来到程序，就会出现这种情况。如果$guess为空，我会打印欢迎问候语。如果$guess等于$numPetals，用户猜对了，所以我会打印适当的祝贺语。如果这两个条件都不成立（大多数情况都是如此），该函数会打印出一个稍微复杂一点的字符串，指示用户上次的猜测和正确答案。这应该为用户提供足够的信息来最终解开谜题。

事实证明，else if结构是处理我想检查的三种可能条件的最简单选项。

## printDice()函数

程序打印问候语后，会进行生成随机骰子的重要工作。如前面本章所见，生成随机骰子相对容易。但是，我也希望高效并计算正确的花瓣数量。为了使printDice()函数更高效，它会调用一些其他自定义函数。

```
function printDice(){
	global $numPetals;

	print "<h3>New Roll:</h3>\n";
	$numPetals = 0;

	$die1 = rand(1,6);
	$die2 = rand(1,6);
	$die3 = rand(1,6);
	$die4 = rand(1,6);
	$die5 = rand(1,6);

	print "<p>\n";
	showDie($die1);
	showDie($die2);
	showDie($die3);
	showDie($die4);
	showDie($die5);
	print "</p>\n";

	calcNumPetals($die1);
	calcNumPetals($die2);
	calcNumPetals($die3);
```




calcNumPetals($die4);
calcNumPetals($die5);
} // end printDice

The printDice() function is very concerned with the $numPetals variable, but doesn't need access to $guess. It requests access to $numPetals from the main program. After printing out the "New Roll" message, it resets $numPetals to 0. The value of $numPetals is recalculated each time the dice are rolled.

I got new dice values by calling the rand(1, 6) function six times. I stored each result in a different variable, named $die1 to $die6. To print out an appropriate graphic for each die, I called the showDie() function. I then called the calcNumPetals() function once for each die.

## The showDie() Function

The showDie() function is used to simplify repetitive code. It accepts a die value as a parameter and generates the appropriate HTML code for drawing a die with the corresponding number of dots.

```
function showDie($value){
print <<<HERE
<img src = "die$value.jpg"
height = "100"
width = "100"
alt = "die: $value" />
HERE;
} // end showDie
```

![](img/0491b556bd59d854a92ff3f00714cc3a_118_0.png)

One advantage of using functions for repetitive HTML code is the ease with which you can modify large sections of code. For example, if you wish to change image sizes, change the img tag in this one function. All six die images are changed at once!

## The calcNumPetals Function

The printDice() function also calls calcNumPetals() once for each die. This function receives a die value as a parameter. It also references the $numPetals global variable. The function uses a switch statement to determine how much to add to $numPetals based on the current die's value.

Here's the trick: The center dot of the die is the rose. Any dots around the center dot are the petals. The value 1 has a rose but no petals; 2, 4, and 6 have petals, but no rose; 3 has two petals; 5 has four. If the die roll is 3, $numPetals should be increased by 2; if the roll is 5, $numPetals should be increased by 4.

```
function calcNumPetals($value){
global $numPetals;

switch ($value) {
case 3:
$numPetals += 2;
break;
case 5:
$numPetals += 4;
break;
} // end switch
} // end calcNumPetals
```

The += code is a shorthand notation. The line shown here

```
$numPetals += 2;
```

is exactly equivalent to this line:

```
$numPetals = $numPetals + 2;
```

The first style is much shorter and easier to type, so it's the form most programmers prefer.

## The printForm() Function

The purpose of the printForm() function is to print the form at the bottom of the HTML page. This form is pretty straightforward except for the need to place the hidden field for $numPetals.

```
global $numPetals;

print <<<HERE

<h3>How many petals around the rose?</h3>

<form action = ""
method = "post">
<fieldset>
<input type = "text"
       name = "guess"
       value = "0" />
<input type = "hidden"
       name = "numPetals"
       value = "$numPetals" />
<br />
<input type = "submit" />
</fieldset>
</form>
<p>
<a href = "petalHelp.html">
give me a hint</a>
</p>
HERE;
} // end printForm
```

This code places the form on the page. I could have done most of the form in plain HTML without needing PHP for anything but the hidden field. However, when I start using PHP, I like to have much of my code in PHP. It helps me see the flow of things more clearly (print greeting, print dice, and print form, for example).

## The Ending HTML Code

The final set of HTML code closes everything up. It completes the PHP segment, the font, the centered text, the body, and finally, the HTML itself.

```
?>
</body>
</html>
```

## SUMMARY

You learned a lot in this chapter. You learned several kinds of branching structures, including the if clause, else statements, and the switch structure. You know how to write functions, which make your programs much more efficient and easier to read. You know how to pass parameters to functions and return values from them. You can access global variables from inside functions. You put all these things together to make an interesting game. You should be very proud! In the next chapter, you learn how to use looping structures to make your programs even more powerful.

## CHALLENGES

- 1. Write a program that generates 4-, 10-, or 20-sided dice.
- 2. Write a program that lets the user choose how many sides a die has and print a random roll with the appropriate maximum values. (Don't worry about using images to display the die.)
- 3. Write a Loaded Dice program that half the time generates the value 1 and half the time generates some other value.
- 4. Modify the Story game from Chapter 2, "Using Variables and Input," so the form and the program are one file.
- 5. Create a web page generator. Make a form for the page caption, background color, font color, and text body. Use this form to generate an XHTML page.

# Loops and Arrays

You know a program's basic parts, but your programs can be much easier to write and more efficient when you know some other things. In this chapter, you learn about two very important tools: arrays and looping structures.

Arrays are special variables that form lists. Looping structures repeat certain code segments. As you might expect, arrays and loops often work together. You learn how to use these new elements to make programs that are more interesting. Specifically, you do these things:

- Use the `for` loop to build basic counting structures
- Modify the `for` loop for different kinds of counting
- Use a `while` loop for more flexible looping
- Identify the keys to successful loops
- Create basic arrays
- Write programs that use arrays and loops
- Use session variables to store data
- Store information in hidden fields

### INTRODUCING THE POKER DICE PROGRAM

The main program for this chapter is a simplified dice game. In this game, you are given $100 of virtual money. On each turn, you bet two dollars. The computer rolls five dice. You can elect to keep each die or roll it again. On the second roll, the computer checks for various combinations. You can earn money back for rolling pairs, triples, four or five of a kind, and straights (five numbers in a row). Figures 4.1 and 4.2 illustrate the game in action.

![](img/0491b556bd59d854a92ff3f00714cc3a_123_0.png)

**FIGURE 4.1** After the first roll, you can keep some of the dice by selecting the checkboxes underneath each die

![](img/0491b556bd59d854a92ff3f00714cc3a_123_1.png)

**FIGURE 4.2** The player has earned back some money with a full house!

The basic concepts of this game are much like the ones you use in other chapters' programs. Keeping track of all five dice can get complicated, so this program uses arrays and loops to manage all the information.

### COUNTING WITH THE FOR LOOP

You might want the computer to repeat some sort of action multiple times. Good thing computers excel at repetitive behavior. For example, look at the simpleFor.php program shown in Figure 4.3.

![](img/0491b556bd59d854a92ff3f00714cc3a_124_0.png)

Figure 4.3 This program counts from zero to nine.

While the output of the simpleFor.php program doesn't look all that interesting, it has a unique characteristic. It has only one print statement in the entire program, which is executed 10 different times. Look at the source code to see how it works:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
simpleFor.php
</title>
</head>
<body>
<h1>A simple for loop</h1>
<div>
<?php
for ($i = 0; $i < 10; $i++){
print "$i <br />\n";
} // end for loop
?>
</div>
</body>
</html>
```

Each number is printed in the line that looks like this:

```
print "$i <br />\n";
```

This line can print only one value, but it happens 10 times. The key to this behavior is the for statement. The for structure has three main parts: a variable declaration, a condition, and an increment statement.

> The \n character signifies a newline or carriage return. This means that the program's HTML source code places each number on a separate line. The <br /> tag ensures that the HTML output also places each number on its own line. While carriage returns in the HTML source don't have much to do with how the output looks, I like my programs' code to be written as carefully as the stuff I build by hand.

### Initializing a Sentry Variable

For loops usually involve an integer (non-decimal) variable. Sometimes the key variable in a loop is referred to as a sentry variable, because it acts like a gatekeeper to the loop. The first part of a for loop definition is a line of code that identifies and initializes the sentry variable to some starting value. In the simple for loop demo, the initialization segment looks like this:

```
$i = 0;
```



它指定哨兵变量名为 $i，起始值为 0。

## 现实世界中

你可能会好奇为什么哨兵变量叫做 $i。与大多数变量一样，哨兵变量最好有一个符合其用途的名称。然而，有时 for 循环的哨兵变量仅仅是一个整数，没有其他含义。在这种情况下，通常会沿用一项古老的编程传统。

在 Fortran 语言（最早的常见编程语言之一）中，所有整数变量都必须以字母 i、j 及少数其他字符开头。Fortran 程序员通常会使用 i 作为通用哨兵变量的名称。尽管大多数现代程序员从未编写过一行 Fortran 代码，但这一传统依然存在。在计算机编程这样相对新兴的活动中，竟然存在如此多的民间传说，这真是令人惊叹。

计算机程序通常从零开始计数，因此我也将 $i 初始化为 0。

尽管 $i = 0; 片段看起来是（也是）一行完整的代码，但它通常与 for 循环结构的其他部分放在同一行上。

## 设置结束循环的条件

让计算机重复某个行为是简单的部分。较难的任务在于如何让计算机正确停止。for 循环结构的第二部分是一个条件。当该条件被求值为真时，循环应继续。一旦条件被求值为假，循环应立即退出。在此例中，我将条件设置为 $i < 10。这意味着只要变量 $i 的值小于 10，循环就会继续。一旦程序检测到 $i 的值等于或大于 10，循环就会退出。通常，for 循环的条件会将哨兵变量与某个终止值或结束值进行比较。

## 更改哨兵变量

for 循环的最后一个关键元素是更改哨兵变量值的某种机制。在某个时刻，$i 的值必须变为 10 或更大，否则循环将永远继续。在 basicLoop 程序中，for 结构中实现此目的的部分看起来像 $i++。$i++ 这种记法就像是在说给 $i 加 1，或者 $i = $i + 1。++ 符号被称为递增运算符，因为它提供了一种给变量递增（加 1）的简便方法。

## 构建循环

一旦你设置好 for 语句的各个部分，循环本身就很容易使用。在代码周围放置花括号（{}），并缩进循环内的所有代码。你可以在循环内放置任意多行代码，包括分支语句和其他循环。

哨兵变量在循环内有特殊行为。它从初始值开始。每次循环重复时，它都会按照 for 结构中指定的方式更改，并且解释器会检查条件以确保其仍然为真。如果是，循环中的代码会再次执行。

以 basicArray 程序为例，$i 从 0 开始。第一次执行 print 语句时，它会打印 0，因为那是 $i 的当前值。当解释器到达结束循环的右花括号时，它会将 $i 递增 1（遵循 for 结构中的 $i++ 指令）并检查条件（$i < 10）。

因为 0 小于 10，条件为真，循环内的代码会再次执行。最终，$i 的值变为 10，因此条件（$i < 10）不再为真。程序控制权随后回到循环结束后的下一行代码，从而结束程序。

尽管哨兵变量是一个普通变量，但不应在循环内更改它。让 for 循环指令完成所有工作。

## 修改 for 循环

一旦你了解 for 循环结构的基础知识，就可以以几种有趣的方式对其进行修改。你可以构建一个按五计数或倒计数的循环。

## 按五计数

图 4.4 中所示的 countByFive.php 程序演示了一个按五计数的程序。

![](img/0491b556bd59d854a92ff3f00714cc3a_128_0.png)

图 4.4 该程序仅使用一个 print 语句即可按五计数。

该程序与 basicArray 程序非常相似，但有一些不同之处。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
Counting By Fives
</title>
</head>
<body>
<h1>Counting By Fives</h1>
<?php
print "<p> \n";
for ($i = 5; $i <= 50; $i+= 5){
print "$i <br />\n";
} // end for loop
print "</p> \n";
?>
</body>
</html>
```

我唯一更改的是 for 语句中的各个参数。既然从 0 开始计数似乎很愚蠢，我就将 $i 的初始值设置为 5。我决定在 $i 达到 50 时停止（经过 10 次迭代）。每次循环，$i 都会递增 5。

以下代码中的 += 语法用于递增变量：$i += 5;

上述内容等同于：

```
$i = $i + 5;
```

## 倒计数

修改 for 循环以实现倒计数相当简单。图 4.5 说明了这一做法。

![](img/0491b556bd59d854a92ff3f00714cc3a_129_0.png)

图 4.5 该循环现在执行倒计数。

再次，基本结构与基本 for 循环程序相同，但更改 for 结构参数会改变程序的行为。此程序的代码展示了如何实现：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
Counting Backwards
</title>
</head>
<body>
<h1>Counting Backwards</h1>
<?php
print "<p> \n";
for ($i = 10; $i > 0; $i--){
print "$i <br />\n";
} // end for loop
print "</p> \n";
?>
</body>
</html>
```

如果你理解 for 循环的工作原理，这些更改都很合理。这次我进行倒计数，因此 $i 从一个较大的值开始（在此例中为 10）。继续循环的条件现在是 $i > 0，这意味着只要 $i 大于 0，循环就会继续。一旦 $i 为 0 或更小，循环就会结束。

请注意，这次不是给 $i 添加一个值，而是每次循环都递减 1。如果你进行倒计数，请务必确保哨兵变量有变小的机制。否则，循环将永远不会结束。请记住，$i++ 给 $i 加 1；$i-- 从 $i 减 1。

## 使用 while 循环

PHP 像大多数语言一样，提供了一种比 for 循环更灵活的另一种循环结构。当你知道某事会发生多少次时，可以使用 while 循环，就像使用 for 循环一样。图 4.6 展示了 while 循环如何与 for 循环工作方式非常相似。

## 使用 while 循环重复代码

while.php 程序的代码与 for 循环示例非常相似，但你可以看到 while 循环稍微简单一些：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
A simple While Loop
</title>
</head>
<body>
<h1>A simple while loop</h1>
<div>
<?php
$i = 1;
while ($i <= 10){
print "$i <br />\n";
$i++;
} end while
?>
</div>
</body>
</html>
```

图 4.6 中所示的 while 循环只需要一个参数，即一个条件。只要条件被求值为真，循环就会继续。一旦条件被求值为假，循环就会退出。

![](img/0491b556bd59d854a92ff3f00714cc3a_132_0.png)

图 4.6 虽然该程序的输出看起来与基本 for 循环非常相似，但它使用了不同的结构来实现相同的结果。

这个特定的程序首先初始化变量 $i，然后在 while 语句中检查它是否大于或等于 10。在循环体内，程序打印 $i 的当前值并递增 $i。

## 识别无限循环

while 结构的灵活性赋予了它力量，但随之而来的也有潜在问题。while 循环易于构建，但一个工作不正常的循环可能会造成很多麻烦。循环中的代码可能根本不会执行。更糟糕的是，你可能会遇到某种逻辑错误，导致循环无限期继续。例如，请查看 badwhile.php 代码：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">

<head>
<title>



```
A bad While loop
<title>
</head>

<body>

<h1>A bad while loop</h1>
<h3 style = "color: red">
NOTE: This page has a deliberate error!
</h3>
<div>
<?php

$i = 1;

while ($i <= 10){
    print "$i <br />\n";
    $i++;
} // end while

?>

</div>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_133_0.png)

badWhile.php 程序展示了当代码中存在无限循环时会发生什么。如果你运行此程序，它可能会暂时减慢你的 Web 服务器。请确保你的服务器已配置为在用户按下浏览器上的停止按钮时停止 PHP 进程。（大多数 PHP 安装中这是默认设置。）

badWhile.php 程序有一个微妙但致命的错误。仔细查看源代码，看看能否发现它。这段代码与第一个 while 程序类似，只是它递增了 $j 而不是递增 $i。变量 $j 与 $i 无关，$i 永远不会改变。循环会一直持续下去，因为它无法结束，除非 $i 大于或等于 10，而这永远不会发生。这个程序是经典无限循环的示例。每个活着的程序员都无意中写过它们，你也会写。

![](img/0491b556bd59d854a92ff3f00714cc3a_134_0.png)

通常，无限循环的罪魁祸首是变量名、拼写或大小写不规范。如果你使用像 $myCounter 这样的变量作为哨兵变量，但随后递增 $MyCounter，PHP 会跟踪两个完全不同的变量。你的程序将无法正确运行。这是在变量命名和大小写约定上保持一致的又一个原因。

## 构建行为良好的循环

幸运的是，你有构建符合你意愿的循环的指导方针。更好的是，你已经学习了大部分重要的思想，因为这些基本概念已内置于 for 循环的结构中。当你编写 while 循环时，你需要负责以下三件事：

- 创建哨兵变量
- 构建条件
- 确保循环可以退出

我将在以下各节中分别讨论这些思想。

### 创建和初始化哨兵变量

如果你的循环基于变量的值（也有替代方案），请确保执行以下三件事：

- 识别变量。
- 确保变量具有适当的作用域。
- 确保变量具有合理的起始值。

你还可以检查该值，以确保循环至少运行一次（至少如果这是你的意图的话）。创建变量很像 for 结构的初始化阶段。

### 构建继续循环的条件

你的条件通常会比较一个变量和一个值。请确保你有一个可以满足且可以打破的条件。难点在于确保程序在正确的时间退出循环。这个条件很像 for 循环中的条件。

### 确保循环可以退出

必须有一个触发器来更改哨兵变量，以便循环可以退出。这段代码必须存在于代码体内。请确保哨兵变量有可能通过使条件为假来实现退出循环所需的值。

## 决定使用哪种类型的循环

到目前为止，我向你展示的所有 while 循环都与 for 循环一样，计数一定次数。通常，当你希望某事发生一定次数时，你会使用 for 循环。当你不知道循环将执行多少次，但希望循环基于某种条件执行时，while 循环更有用。例如，你可能会编写一个从文本文件读取数据并持续到文本文件中没有更多行可读的循环。这将是 while 循环的理想场景。

## 使用基本数组

编程是关于控制结构（如循环）和数据结构（如变量）的组合。你已经了解了非常强大的循环结构。现在是时候看一下一种与循环自然协同工作的数据结构了。

数组是用于保存信息列表的特殊变量。PHP 使处理数组变得非常容易。请查看图 4.7，其中的 basicArray.php 程序演示了两个数组。

![](img/0491b556bd59d854a92ff3f00714cc3a_135_0.png)

图 4.7 此程序中的数据存储在数组中。

首先浏览整个程序，然后看看它是如何工作的。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
Basic Array
</title>
</head>

<body>

<h1>Basic Array</h1>

<?php

//simply assign values to array
$camelPop[1] = "Somalia";
$camelPop[2] = "Sudan";
$camelPop[3] = "Mauritania";
$camelPop[4] = "Pakistan";
$camelPop[5] = "India";

//output array values
print "<h3>Top Camel Populations in the World</h3>\n";
print "<p> \n";
for ($i = 1; $i <= 5; $i++){
    print "$i: $camelPop[$i]<br />\n";
} // end for Loop
print "</p> \n";

print <<< HERE
<p style = "text-decoration: italic">
Source:
<a href = "http://www.fao.org/ag/aga/glipha/index.jsp">
Food and Agriculture Organization of the United Nations</a>
</p>
HERE;
//use array function to load up array
$binary = array("000", "001", "010", "011");

print "<h3>Binary numbers</h3>\n";
print "<p>\n";
for ($i = 0; $i < count($binary); $i++){
    print "$i: $binary[$i]<br />\n";
} // end for loop
print "</p>\n";
?>
</body>
</html>
```

## 生成基本数组

查看描述 $camelPop 的行：

```
//simply assign values to array
$camelPop[1] = "Somalia";
$camelPop[2] = "Sudan";
$camelPop[3] = "Mauritania";
$camelPop[4] = "Pakistan";
$camelPop[5] = "India";
```

$camelPop 变量旨在保存世界上骆驼数量最多的五个国家。（如果这些数组知识对你不起作用，至少你在本章学到了一些东西！）由于 $camelPop 将保存五个不同国家的名称，因此它是一个数组（计算机极客用语，指列表）而非普通变量，这很合理。

$camelPop 与你迄今使用过的所有其他变量的唯一区别在于，$camelPop 可以包含多个值。为了区分这些值，请使用方括号中的数字索引。

![](img/0491b556bd59d854a92ff3f00714cc3a_137_0.png)

显然，拳击手乔治·福尔曼有几个儿子也名叫乔治。我经常想知道福尔曼夫人想让某人倒垃圾时会怎么做。我怀疑她给每个乔治都分配了一个数字，这样就不会有歧义。数组的工作原理正是如此。每个元素都有相同的名称，但带有不同的数字索引，以便你可以将它们区分开来。

许多语言要求你显式创建数组变量，但 PHP 在这方面非常随和。只需给带有方括号索引的变量赋值，就创建了一个数组。

尽管 PHP 对即时创建数组变量持宽容态度，但在错误报告设置为 E_ALL 的某些 Web 服务器上，你可能会收到关于此行为的警告。如果是这种情况，你可以使用以下各节中描述的 array() 函数创建一个空数组，然后向其中添加值。

## 使用循环检查数组内容

数组与 for 循环天然搭配。当你拥有一个数组变量时，你通常会遍历其所有值并对每个值执行某些操作。在此示例中，我想打印索引和相应的国家名称。以下是执行此任务的 for 循环：

```
for ($i = 1; $i <= 5; $i++) {
    print "$i: $camelPop[$i]<br />\n";
} // end for loop
```

因为我知道数组索引将在 1 到 5 之间变化，所以我设置循环使 $i 的值从 1 变到 5。在循环内部，我只需打印索引（$i）和相应的国家（$camelPop[$i]）。第一次循环时，$i 为 1，因此 $camelPop[$i] 即 $camelPop[1]，其值为 Somalia。每次循环，$i 的值都会递增，因此最终会显示每个数组元素。

将循环和数组结合使用的优势在于便利性。如果你想对数组中的每个元素执行某些操作，只需编写一次代码，然后将该代码放入循环中。当你开始设计处理大量数据的程序时，这一点尤其强大。例如，如果我想列出联合国数据库中每个国家的骆驼数量，而不仅仅是前五个国家，我只需创建一个更大的数组并修改 for 循环即可。

## 使用 array() 结构预加载数组

通常，你一开始就确切知道想要放入数组的值。PHP 提供了一种快捷方式来加载一组值到数组中。

```
//use array function to load up array
$binary = array("000", "001", "010", "011");
```





在此示例中，我创建了一个包含前四个二进制数字（从零开始）的数组。array 关键字可以将一系列值赋给数组。请注意，使用此技术时，元素的索引会自动为您创建。

> 大多数计算机语言都会自动从零而不是一（人类倾向于计数的方式）开始计数。这可能会引起混淆。当 PHP 为您构建数组时，第一个索引自动为 0，而不是 1。

## 检测数组的大小

数组旨在为您的代码增加灵活性。您实际上不需要知道数组中有多少个元素，因为 PHP 提供了一个名为 count() 的函数，可以确定数组中有多少个元素。在以下代码中，我使用 count() 函数来确定数组大小：

```
for ($i = 0; $i < count($binary); $i++) {
 print "$i: $binary[$i]<br />\n";
} // end for loop
```

请注意，我的循环哨兵从 0 到数组中元素数量减 1。如果数组中有四个元素且数组从 0 开始，则最大索引为 3。这是遍历数组的标准方式。

> 由于遍历数组非常常见，PHP 提供了另一种循环，使此操作更加容易。您将在第 5 章“更好的数组和字符串处理”中看到该循环结构。目前，请了解普通循环如何与数组一起使用。

## 使用数组和循环改进《这个老头》

basicarray.php 程序展示了如何构建数组，但它没有说明数组和循环协同工作的强大功能。要了解这些功能如何帮助您，请重新回顾第 3 章“使用条件和函数控制代码”中的一位老朋友。图 4.8 中展示的《这个老头》程序版本与第 3 章中的版本非常相似，但代码要紧凑得多。

![](img/0491b556bd59d854a92ff3f00714cc3a_140_0.png)

**图 4.8** 改进版《这个老头》程序运行效果。

花哨老头程序使用的结构比《这个老头》更紧凑。

此版本的改进只有在查看源代码时才能体现：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
Fancy Old Man
</title>
</head>
<body>
<h1>This Old Man with Arrays</h1>
<?php
$place = array(
"",
"on my thumb",
"on my shoe",
"on my knee",
"on a door");
//print out song
for ($verse = 1; $verse <= 4; $verse++){
    print <<<HERE
<p>
This old man, He played $verse <br />
He played knick-knack $place[$verse] <br />
...with a knick, knack, paddy-whack <br />
give a dog a bone <br />
This old man came rolling home
</p>
HERE;
} // end for loop
?>
</body>
</html>
```

此改进版本利用了这样一个事实：每节之间变化的只有节数和老头演奏“咔嗒咔嗒”的地方（不管那是什么意思）。将地点组织成数组大大简化了歌词的编写。

## 构建 place 数组

我注意到每个地点都是与某个数字关联的字符串值。我使用 array() 指令用适当的值预加载 $place 数组。零没有对应的地点，所以我只是将 0 元素留空。

```
$place = array(
    "",
    "on my thumb",
    "on my shoe",
    "on my knee",
    "on a door");
```

与 PHP 中的大多数情况一样，编写源代码时回车符无关紧要。我将每个地点放在单独的行上，只是因为这样看起来更整洁。逗号很重要。不要忘记它们，否则代码要么会崩溃，要么会以您意想不到的方式组合元素。

## 输出歌词

这首歌本身非常重复。每节除了节数和地点外都相同。对于每节，$verse 变量的值是当前节数。相应的地点存储在 $place[$verse] 中。for 循环中的一个大型 print 语句打印整个代码。

```
//print out song
for ($verse = 1; $verse <= 4; $verse++){
print <<<HERE
<p>
This old man, He played $verse <br />
He played knick-knack $place[$verse] <br />
...with a knick, knack, paddy-whack <br />
give a dog a bone <br />
This old man came rolling home
</p>
HERE;
} // end for loop
```

花哨老头程序很好地说明了使用数组所涉及的权衡。创建一个正确使用数组的程序通常比仅使用控制结构（如《这个老头》中那样）需要多做一点规划。然而，前期的额外工作会得到回报，因为程序更容易修改和扩展。

## 在表单中使用数组

有时，您的程序需要从 HTML 表单传递一组数据。图 4.9 说明了其中一个示例。

![](img/0491b556bd59d854a92ff3f00714cc3a_143_0.png)

**图 4.9** 用户可以输入整个姓名列表。

该表单的设计使所有元素形成一个数组，当用户单击提交按钮时，程序可以读取该数组。该程序的结果如图 4.10 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_143_1.png)

**图 4.10** 表单中的所有数据都作为单个数组读取。

图 4.9 和 4.10 中所示的 readArray 程序是这种行为的简单示例。代码首先检测这是否是用户第一次访问表单：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="content-type" content="text/xml; charset=utf-8" />
<link rel = "stylesheet"
   type = "text/css"
   href = "readArray.css" />
<title>Read Array</title>
</head>
<body>
```

```
<?php
if (filter_has_var(INPUT_POST, "people")){
   showPeople();
} else {
   printForm();
} // end if
```

在创建 XHTML 页面和导入样表的常规准备工作之后，程序使用 filter_has_var() 函数检查 people 变量（该页面将生成的唯一变量）是否存在。如果该变量存在，控制权将传递给 showPeople() 函数，该函数将显示 people 数组的内容。如果该变量不存在，这必定是程序的第一次运行，因此 printForm() 方法将创建用户输入表单。

这是您在 PHP 中经常会看到的一种模式。通过查找变量是否存在来检查这是否是第一次运行程序。如果变量存在，则处理表单；否则，创建表单并将其呈现给用户。这样一来，PHP 程序通常会创建自己的表单。

## 安排 HTML 表单以创建数组

printForm() 函数基本上创建一个 HTML 表单。它只是一个巨大的 hereDoc：

```
function printForm(){

print <<< HERE
<h2>Type in your people here...</h2>
<form action = ""
method = "post">
<fieldset>
<input type = "text"
name = "people[0]"
value = "Andy" />
<input type = "text"
name = "people[1]"
value = "Heather" />
<input type = "text"
name = "people[2]"
value = "Elizabeth" />
<input type = "text"
name = "people[3]"
value = "Matthew" />
<input type = "text"
name = "people[4]"
value = "Jacob" />
<input type = "text"
name = "people[5]"
value = "Benjamin" />
<button>
submit
</button>
</fieldset>
</form>;
HERE;
} // end printForm
```

请注意，所有文本框都有类似的 name 属性，但它们使用数组语法（例如 people[4]）。当 PHP 函数读取所有这些元素时，它们会自动合并为一个单一的数组变量，所有单个元素都位于分配的位置。由于表单的 action 属性留空，提交时程序将调用自身。

## 从表单读取数组

要读取一组数据，请使用 filter_input() 函数的一种变体。filter_input_array() 函数将表单的所有元素读入一个数组。然后您可以从此数组中提取任何变量。请看代码，然后我会解释它的工作原理。

```
function showPeople(){
$formData = filter_input_array(INPUT_POST);
$people = $formData["people"];

print "<h2>Your People</h2>\n";
print "<pre>";
print_r($people);
print "</pre>";

print "<ul>\n";
for ($i = 0; $i < count($people); $i++){
print " <li>$people[$i]</li>\n";
} // end for loop
print "</ul>\n";
} // end showPeople
?>
```

filter_input_array() 函数将所有表单元素拉入一个单一变量。这可以用于任何类型的数据，但对于数组尤其方便。

```
$formData = filter_input_array(INPUT_POST);
```

然后您可以将这些元素中的任何一个提取到自己的变量中。在此示例中，我将 people 数组隔离并将其传递给自己的变量：

```
$people = $formData["people"];
```

> **注意** 此处使用的机制称为关联数组。这种非常强大的数组变体将在下一章中详细说明，但目前只需了解您可以使用此机制从表单数据中提取元素。





现在你已经可以访问 $people 数组，可以提取其中的所有元素。调试数组数据时一个非常实用的技巧就用在这段代码中：

```
print "<pre>";
print_r($people);
print "</pre>";
```

print_r() 函数用于以人类可读的格式打印复杂变量（例如数组）。在测试处理数组的表单时，我经常临时将这段调试代码（print_r() 命令）放在 <pre> 标签内，以确保数组包含我认为的内容。一旦你确信变量包含适当的内容，就可以删除调试代码。

代码的其余部分使用 for 循环在无序列表中打印出所有名称。

```
print "<ul>\n";
for ($i = 0; $i < count($people); $i++) {
    print " <li>$people[$i] </li> \n";
} // end for loop
print "</ul>\n";
```

## 保持持久数据

大多数传统编程都假设用户与程序正在进行持续的对话。程序开始运行，可能会向用户提出一些问题，响应这些输入，并继续与用户交互，直到用户表示想要离开程序。

在 Web 服务器上编写的程序则不同。你编写的 PHP 程序生命周期极其短暂。当用户通过 Web 浏览器向你的 PHP 程序发出请求时，服务器会运行 PHP 解释器（将你的 PHP 代码转换为服务器可理解的底层机器语言的程序）。程序的结果是一个发送回用户浏览器的 Web 页面。一旦你的程序将页面发送给用户，PHP 程序就会关闭，因为它的工作已完成。Web 服务器在发送页面后不会与浏览器保持联系。用户的每个请求都被视为一个全新的事务。

本章开头的 Poker Dice 程序似乎与用户无限期交互。实际上，同一个程序被反复调用。程序在不同情况下表现不同。它需要以某种方式跟踪自己当前处于什么状态。

## 现实世界中

Web 服务器使用的底层 Web 协议（HTTP）不会在不必要的情况下保持连接打开。这种行为被称为无状态协议。想象一下，如果只要网上有人在查看你的程序，它就一直运行。如果有人启动你的程序然后去睡觉了呢？你的 Web 服务器必须整夜保持与该页面的连接。另外，请记住，你的程序可能同时被成千上万人调用。

让所有这些并发连接都保持打开，会对你的服务器造成很大压力。无状态行为可以提高 Web 服务器的性能，但这种性能是有代价的。本质上，你的程序每次运行时都会完全失忆。你需要一种确定当前状态的机制。

## 使用表单字段计数

你可以用几种方式存储信息，包括文件、XML 和数据库。本书后半部分详细介绍了这些重要概念。实现数据持久性的最简单方法是使用一种称为会话变量的特殊技巧，将数据隐藏在用户的页面中。第一个示例展示了如何使用隐藏表单数据。为了说明，请查看图 4.11 和 4.12。

![](img/0491b556bd59d854a92ff3f00714cc3a_148_0.png)

图 4.11 程序首次运行时，两个计数器都显示 1。

![](img/0491b556bd59d854a92ff3f00714cc3a_149_0.png)

**图 4.12** 用户单击 Submit 按钮后，两个值都会加一。

每次单击 Persistence 程序的 Submit 按钮时，计数器都会加一。程序的行为似乎与服务器端程序的基本性质相矛盾，因为它似乎记住了之前的计数器值。事实上，如果两个用户同时访问 Persistence 程序，每个人都能正确计数。查看源代码以了解其工作原理：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
persistence demo
</title>
</head>
<body>
<h1>Persistence Demo</h1>
<form action = ""
method = "post">
<?php
//load up variables
$txtBoxCounter = filter_input(INPUT_POST, "txtBoxCounter");
$hdnCounter = filter_input(INPUT_POST, "hdnCounter");

//increment the counters
$txtBoxCounter++;
$hdnCounter++;

print <<<HERE
<fieldset>
<input type = "text"
       name = "$txtBoxCounter"
       value = "$txtBoxCounter" />

<input type = "hidden"
       name = "hdnCounter"
       value = "$hdnCounter" />

<h3>The hidden value is $hdnCounter</h3>
<input type = "submit"
       value = "click to increment counters" />

HERE;

?>
</fieldset>
</form>
</body>
</html>
```

## 在文本框中存储数据

程序有两个变量：$txtBoxCounter 和 $hdnCounter。目前，专注于 $txtBoxCounter，它与文本框相关。当程序开始时，它会获取 $txtBoxCounter 的值（如果存在）并加一。当程序打印文本框时，它会自动将 $txtBoxCounter 的值放入文本框中。

由于表单的 action 属性设置为 null ("")，当用户单击 Submit 按钮时，程序会自动调用自身。这次，$txtBoxCounter 有一个值（1）。当程序再次运行时，它会递增 $txtBoxCounter 并将新值（现在是 2）存储在文本框中。每次程序运行时，它都会将下一次运行所需的值存储在文本框中。

## 使用隐藏字段实现持久性

文本框在此示例中很方便，因为你可以看到它，但在实际程序中以这种方式使用文本框会造成严重问题。文本框可以由用户编辑，这意味着她可以插入任何类型的信息，真的会让你很头疼。

隐藏表单字段是服务器端编程中默默无闻的英雄。查看源代码中的 $hdnCounter。这个隐藏字段也有一个计数器，但用户永远看不到它。然而，$hdnCounter 变量的值会发送到表单 action 属性所指示的 PHP 程序。该程序可以对该属性做任何事情，包括将其打印在 HTML 代码正文中。

在页面之间跟踪信息的一种简单方法是将信息存储在用户页面的隐藏字段中。

此处展示的隐藏字段技术用于存储少量信息效果不错，但在处理更严肃的数据形式时，它非常低效且不安全。

## 使用会话变量存储数据

在程序运行之间保持数据持久性的另一种常见技术称为会话变量。这些是你可以设置的特殊变量，PHP 使用多种机制来确保数据在程序调用之间保留。当你使用会话变量时，可以在多次调用程序中使用同一个变量，而无需使用隐藏字段。

图 4.13 展示了使用会话变量存储计数器的计数程序的一个变体。

当你创建会话变量时，PHP 在底层会做一些有趣的事情。本质上，它在服务器上创建一个包含会话变量中所有信息的文件，并创建一个会话的随机标识符，该标识符存储在客户端机器的 Cookie 中。Cookie 是浏览器存储的小型文本文件。

当你使用会话变量时，PHP 使用客户端的 Cookie 标识符从服务器文件中查找数据。幸运的是，所有这些都会自动完成，因此你不需要过多担心细节。

![](img/0491b556bd59d854a92ff3f00714cc3a_152_0.png)

图 4.13 会话变量跟踪计数器。

## Cookie 难道不好么？

Cookie 名声不好，这在很大程度上是名不副实。诚然，网站经常在未经明确许可的情况下使用 Cookie 在用户机器上存储数据，但这并不总是一件坏事。Cookie 只能存储纯文本；它们只能由创建它们的网站修改，并且会自动过期，因此不能用于直接创建病毒或造成其他恶作剧。

像任何其他强大的工具一样，Cookie 可以用于善事，也可以用于恶事。我们在这里使用的 Cookie 特定应用程序（为会话数据自动生成 Cookie）非常尊重用户的资源（除了用于确定 Cookie 的小型标识符外，所有数据都存储在服务器上）。你使用会话变量构建的 Cookie 不会给用户带来任何问题。

尽管如此，仍然存在一些迷信观念，有些人完全关闭了 Cookie。在这种情况下，PHP 会尝试使用变通方法，但并不总是同样有效。幸运的是，隐藏字段技巧（虽然不如会话变量优雅）即使在用户浏览器中禁用 Cookie 时也能工作。




查看 session.php 的代码，你就能明白它是如何工作的：

```
<?php session_start() ?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
persistence demo
</title>
</head>

<body>

<h1>session.php</h1>

<?php
if (isset($_SESSION["counter"])){
	$counter = $_SESSION["counter"];
} else {
	$counter = 0;
} // end if
//counter++;
$counter++;
print "<h2>Counter: $counter</h2> \n";

//store new data in counter
$_SESSION["counter"] = $counter;

print <<< HERE
<form action = ""
method = "post">
<p>
<button type = "submit">
count
counter
</button>
</p>
</form>
HERE;
?>
</body>
</html>
```

## 启动会话

会话变量通常使用 cookie，出于技术原因，在向页面写入任何文本之前，必须将 cookie 信息发送到客户端。（cookie 信息必须在文档头中发送，而 PHP 在写入文本后会自动发送文档头，因此你必须先显式设置会话以防止这种情况……哎呀。你真的想知道这些吗？）

任何使用会话的程序都应该在开头有一个特殊的 PHP 代码片段，如下所示：

```
<?php session_start() ?>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_154_0.png)

session_start() 代码应该是 PHP 程序的第一行。如果在这段代码前有任何 HTML 或 PHP，会话将无法正确工作。即使是空格也已知会导致问题。如果你想使用会话变量，请务必将此行放在程序的最顶部。如果你看到此错误："Cannot modify header information - headers already sent"，你可能把 session_start() 代码放错了位置。

## 使用会话数据

会话数据存储在一个名为 $_SESSION 的特殊变量中。这个变量就像一个行李箱，允许你在会话中存储和检索信息。即使有数百名用户同时使用你的网站，会话也会跟踪每个特定用户的数据，而你只需设置会话即可，无需做其他任何事情。

使用特殊语法从会话中创建普通变量。这一行完成这项工作：

```
$counter = $_SESSION["counter"];
```

这段代码访问会话变量，查找名为 "counter" 的元素（如果存在），并将值放入名为 $counter 的新普通变量中。这一行本质上将 counter 从会话行李箱中解包并放入普通变量。你可以像使用其他任何变量一样使用 $counter。

处理完会话变量后，你通常希望将其重新打包到会话中，以便程序的下一页可以使用它。这段代码非常相似：

```
$_SESSION["counter"] = $counter;
```

你通常不会直接操作会话变量。更常见的做法是将其卸载到普通变量中，使用普通变量进行操作，然后在使用完毕后将其重新打包到会话中。不要忘记将变量放回会话，否则其值将丢失。

### 妥善使用会话

使用会话时还有几个提示。有时你需要知道会话变量是否已设置。可以使用 isset() 函数来判断会话是否已有值，如果会话有值则返回 true，否则返回 false。通常，你会使用这种技术来初始化会话变量。

例如：

```
if (isset($_SESSION["counter"])) {
    $counter = $_SESSION["counter"];
} else {
    $counter = 0;
} // end if
```

这段代码确保 $counter 变量有值，无论它是否在会话中设置过。

你也可以使用 unset() 函数显式销毁会话变量。

```
unset($_SESSION["counter"]);
```

通常，这并非必要，因为 cookie 机制本身已有时效限制，会话变量在使用后不久会自动销毁。在实际操作中，你在测试程序时可能会使用 unset() 函数，以便清除会话。

![](img/0491b556bd59d854a92ff3f00714cc3a_155_0.png)

测试使用会话的程序可能比较棘手。最简单的方法是使用 Firefox 的 Web 开发者工具栏。这个绝妙的工具具有清除所有会话 cookie 的功能（Cookie - 清除会话 cookie）。Web 开发者工具栏还有许多其他非常有用的 cookie 管理功能，包括轻松查看当前所有活动 cookie、清除所有 cookie，以及开启和关闭 cookie 管理。这个免费工具栏绝对值得下载。

## 编写扑克骰子程序

是时候再次审视本章开头首次亮相的扑克骰子程序了。和往常一样，这个程序不会做你尚未学过的任何事情。它比本章中展示的那些简单示例程序稍微复杂一些，但考虑到它能做这么多事情，它却出人意料地精简。你不会感到惊讶的是，数组和循环是这个程序成功的秘诀。

### 设置 XHTML

和往常一样，一个基本的 XHTML 页面作为 PHP 程序的基础。请注意，由于此程序将使用会话变量来跟踪玩家的现金，因此它以一个特殊的 PHP 片段开头来启动会话。

请记住，如果你使用会话，session_start() 函数必须是第一行，甚至在 XHTML 开始之前。

头部的其余部分加载 CSS 文件并设置标题。

```
<?php session_start(); ?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>poker dice</title>
<link rel = "stylesheet"
type = "text/css"
href = "pd.css" />
</head>

<body>

<h1>pokerDice.php</h1>
<?php
```

### 构建主代码体

扑克骰子程序足够长，值得使用函数。我在此将其分解为较小的片段，但你可能希望查看其完整内容，它位于随本书附带的光盘中。

代码的主体部分设置了程序的总体流程。大部分工作是在此主区域中调用的其他函数中完成的。

```
<?php
//set things up if it's the first time here, otherwise play
if (filter_has_var(INPUT_POST, "doNext")){
 play();
} else {
 startGame();
} // end if
```

首要任务是确定用户是否之前来过。如果是第一次来（即 doNext 变量不存在的情况），则调用 startGame() 函数来设置游戏的初始值。否则，转到名为 play() 的主游戏函数。doNext 变量将用于描述程序接下来应该做什么。目前，重要的是变量是否存在。其实际用途在下面关于 play() 函数的讨论中变得清晰。

### 启动游戏

startGame() 函数为用户提供初始现金余额 100 美元。$cash 变量需要在程序多次运行期间跟踪，因此它存储在会话变量中。

```
function startGame(){
 // if it's the first time here, set up initial cash,
 // and do firstPass
 $cash = 100;
 $_SESSION["cash"] = 100;
 firstPass();
} // end reset
```

最后，startGame() 函数通过调用 firstPass() 函数（如下所述）来启动游戏。

### 玩游戏

这个游戏的核心部分由 play() 函数控制：

```
function play(){
 //alternate control between firstPass and secondPass
 //functions based on $doNext
 $doNext = filter_input(INPUT_POST, "doNext");
 if ($doNext == "firstPass"){
 firstPass();
 } else {
     secondPass();
     evaluate();
 } // end if
} // end play
```

如果你仔细观察程序运行，会发现它以两种不同的模式运行。每一轮包含两次可能的传递。在第一次传递中，用户可以保存喜欢的骰子。第二次传递的行为略有不同。用户在这次传递中不能保存任何骰子，但会对掷骰结果进行评分，并从用户的现金中加减金额。

$doNext 变量用于描述接下来将做什么。程序生成的每个表单都将包含一个名为 doNext 的隐藏字段，用于指示程序应该做什么。

如果 $doNext 包含值 "firstPass"，程序将运行名副其实的 firstPass() 函数。否则，程序将运行 secondPass() 函数。第二次传递后，程序会评估牌型以确定如何更改玩家的分数。

### 创建第一次传递输出

firstPass() 函数创建第一次传递中使用的输出。这个版本的程序会打印出骰子，但它还为每个骰子添加了一个复选框，以便用户可以保留特定的骰子。

```
function firstPass(){
    $cash = $_SESSION["cash"];
    print <<< HERE
    <h2>First Pass</h2>
    <form method = "post"
        action = "">
    <fieldset>

HERE;
    for ($i = 0; $i < 5; $i++){
        $die[$i] = rand(1, 6);
        //print "$i: $die[$i] ";
        print <<< HERE
        <div class = "dieImage">
```




```
<img src = "die[$i].jpg"
     alt = "$i" />
<input type = "checkbox"
     name = "keepit[$i]"
     value = "$die[$i]" />
</div>
```

```
HERE:
    // end for
    print <<< HERE
    <input type = "hidden"
         name = "doNext"
         value = "secondPass" />
    <button type = "submit">
         go
    </button>
    <p>Cash: $cash</p>
    </fieldset>
</form>
```

```
HERE:
    $_SESSION["cash"] = $cash;
} // end firstPass
```

该函数首先打印出一个简单的表单。对于每个骰子，都会生成一个随机整数。骰子图像使用字符串插值打印。请注意，每个骰子下方都有一个复选框。复选框位于名为 keepit 的数组中。每个复选框的值是对应骰子的值。

```
<input type = "checkbox"
     name = "keepit[$i]"
     value = "$die[$i]" />
```

请记住，复选框在 PHP 中具有独特的行为。如果选中了复选框，它会被返回到服务器。如果未选中复选框，它根本不会被发送到服务器。

请注意，我将每个图像和复选框都放入一个 div 中，以便可以用一些巧妙的 CSS 进行格式化，从而保持一切整洁。

我添加了一个包含 doNext 变量的隐藏字段，告诉程序接下来应调用 secondPass。我还添加了提交按钮。

最后，将 $cash 变量存储到会话变量中。

## 会话还是隐藏字段？

该程序有几个持久性元素。keepIt 数组、doNext 变量和 cash 变量都需要在表单的多次传递中重复使用。任何直接来自用户输入的数据（如 keepIt）都必须是表单数据，但 doNext 和 cash 变量可以存储为表单上的隐藏字段，也可以存储为会话变量。这很大程度上是个人偏好的问题。有些程序员对所有内容都使用会话变量，有些则专门使用隐藏字段。大多数人使用两者的组合。在这个特定示例中，我认为每个表单都会指示接下来应该发生什么，因此我将 doNext 值存储在表单中。cash 变量作为会话变量似乎更容易处理，因此我是这样实现的。

## 构建第二次传递输出

第二次传递与第一次类似，但不完全相同。在第二次传递中，会有一个 keepIt 数组。该数组由第一次传递中构建的复选框形成。任何被选中的骰子都会导致 keepIt 数组中有一个值。

如果用户选择保留某个骰子，则会再次使用其原始值。否则，会掷出一个新的随机值。

```
function secondPass(){
global $die;
//get cash from session variable
$cash = $_SESSION['cash'];
//print "cash: $cash <br />";
print <<< HERE
<h2>Second Pass</h2>
<form method = "post"
action = "">
<fieldset>

HERE;
//check to see if keepit exists
// (which happens if any of the checkboxes is checked)
if (filter_has_var(INPUT_POST, "keepit")){
    //pull all values from form
    $FormVals = filter_input_array(INPUT_POST);
    //extract $keepit array (easiest way to handle array input)
    $keepit = $FormVals["keepit"];
    }
for ($i = 0; $i < 5; $i++){
    //if any values are empty, replace them with zero
    if (empty($keepit[$i])){
        $keepit[$i] = 0;
    } // end if
    //print "$i] $keepit[$i] <br />";
    } // end for loop
} else {
    //keepit doesn't exist, so make it with
    //all zero values
    $keepit = array(0, 0, 0, 0, 0);
} // end if
for ($i = 0; $i < 5; $i++){
    //replace the image if the current value
    //of keepit is non-zero
    if ($keepit[$i] == 0)
        $die[$i] = rand(1, 6);
    else {
        $die[$i] = $keepit[$i];
    } // end if
}
print <<< HERE
<div class = "dieImage">
<img src = "die$die[$i].jpg"
    alt = "$i" />
</div>

HERE;

} // end for
print <<< HERE
<input type = "hidden"
 name = "doNext"
 value = "firstPass" />
<button type = "submit">
 go
</button>
</fieldset>
</form>
HERE;
}

} // end secondPass
```

由于 keepIt 是一个数组，我使用了 filter_input_array() 技术从表单中提取数据。请记住，复选框仅在被选中时才会创建变量。如果用户选择不保留任何内容，keepIt 将不存在。在这种情况下，我只是创建一个全为零的新 keepIt 数组。

如果 keepIt 存在，它将仅包含被选中骰子的元素。可以使用 empty() 函数来确定特定变量是否已创建。如果是这种情况，我会创建数组条目并将其设置为零。

```
for ($i = 0; $i < 5; $i++){
 //if any values are empty, replace them with zero
 if (empty($keepIt[$i])){
 $keepIt[$i] = 0;
 } // end if
 //print "$i $keepIt[$i] <br />";
 } // end for loop
```

完成此分析时，我保证会得到一个包含五个元素的 keepIt 数组。如果用户希望在该位置掷出新骰子，它将包含零；如果用户选择保留之前的掷骰结果，它将包含之前掷骰的值。

下一步是，如果需要则掷出新值，如果希望则复制之前的值。一个简单的 if 结构即可完成：

```
for ($i = 0; $i < 5; $i++){
//replace the image if the current value
//of keepIt is non-zero
if ($keepIt[$i] == 0){
$die[$i] = rand(1, 6);
} else {
$die[$i] = $keepIt[$i];
} // end if
print <<< HERE
<div class = "dieImage">
<img src = "die$die[$i].jpg"
alt = "$i" />
</div>
HERE;
} // end for
```

## 创建 evaluate() 函数

evaluate() 函数的目的是检查 $die 数组，看看用户是否达到了值得奖励的模式。同样，我在这里打印整个函数，并在之后展示一些重点。

```
function evaluate(){
global $die;
//set up payoff
$payoff = 0;
//create $numVals
for($i = 1; $i <= 6; $i++){
$numVals[$i] = 0;
} // end for loop
//count the dice
for ($theVal = 1; $theVal <= 6; $theVal++){
for ($dieNum = 0; $dieNum < 5; $dieNum++){
    if ($die[$dieNum] == $theVal){
        $numVals[$theVal]++;
    } // end if
} // end dieNum for loop
} // end theVal for loop
```

```
//print out results
// for ($i = 1; $i <= 6; $i++){
//     print "$i: $numVals[$i]<br />\n";
// } // end for loop
```

```
//count how many pairs, threes, fours, fives
$numPairs = 0;
$numThrees = 0;
$numFours = 0;
$numFives = 0;
```

```
for ($i = 1; $i <= 6; $i++){
    switch ($numVals[$i]){
        case 2:
            $numPairs++;
            break;
        case 3:
            $numThrees++;
            break;
        case 4:
            $numFours++;
            break;
        case 5:
            $numFives++;
            break;
    } // end switch
} // end for loop
```

```
print "<p>\n";
```

```
//check for two pairs
if ($numPairs == 2){
print "You have two pairs!<br />\n";
$payoff = 1;
} // end if
```

```
//check for three of a kind and full house
if ($numThrees == 1){
if ($numPairs == 1){
//three of a kind and a pair is a full house
print "You have a full house!<br />\n";
$payoff = 5;
} else {
print "You have three of a kind!<br />\n";
$payoff = 2;
} // end 'pair' if
} // end 'three' if
```

```
//check for four of a kind
if ($numFours == 1){
print "You have four of a kind!<br />\n";
$payoff = 5;
} // end if
```

```
//check for five of a kind
if ($numFives == 1){
print "You got five of a kind!<br />\n";
$payoff = 10;
} // end if
```

```
//check for straights
if (($numVals[1] == 1)
&& ($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
} // end if
```

```
if (($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)
&& ($numVals[6] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
} // end if
```

```
$cash = $_SESSION["cash"];
//print "Cash: $cash<br />\n";
//subtract some money for this roll
$cash -= 2;
print "You bet 2<br />\n";
print "Payoff is $payoff<br />\n";
$cash += $payoff;
print "Cash: $cash<br />\n";
print "</p>\n";

//store cash back to session:
$_SESSION["cash"] = $cash;
} // end evaluate
```

evaluate() 函数的一般策略是每次扣除玩家下注的 $2。（更改此值可以使游戏更容易或更困难。）我创建了一个名为 $numVals 的新数组，用于跟踪每个可能值出现的次数。分析 $numVals 数组比直接查看 $die 数组更容易跟踪各种得分组合。函数的其余部分检查每个可能的得分组合并计算适当的赔付。

## 计算骰子值

在考虑此游戏中的各种得分组合时，了解用户掷出了多少个每个值非常重要。用户会因为对子、三条、四条、五条和顺子（五个连续值）而获得分数。我创建了一个名为 $numVals 的新数组，它有六个元素。$numVals[1] 包含用户掷出的 1 的数量。$numVals[2] 显示 2 的数量，以此类推。

```
for ($theVal = 1; $theVal <= 6; $theVal++){
 for ($dieNum = 0; $dieNum < 5; $dieNum++)
 if ($die[$dieNum] == $theVal)



```
$numVals[$theVal]++;
} // end if
} // end dieNum for loop
} // end theVal for loop
```

```
//print out results
// for ($i = 1; $i <= 6; $i++){
// print "$i: $numVals[$i]<br />\n";
// } // end for loop
```

要构建 $numVals 数组，我使用 for 循环遍历每个可能的值（1 到 6）。我又使用了一个 for 循环来查看每个骰子，并确定它是否显示了相应的值。（换句话说，我在外层循环的第一次遍历中检查 1，然后是 2，然后是 3，依此类推。）如果找到了当前值，我就适当地递增 $numVals[$theVal]。

注意此段末尾被注释掉的几行。如果 $numVals 数组未按预期工作，继续编写计分代码也就没有意义了，因此我加入了一个快速测试，用来显示程序找到了多少个每个值。这样可以确保我在添加功能之前，程序能正常工作。

定期检查自己的工作，确保一切按预期运行，这是明智之举。当我确认一切正常后，我在每行前面加上注释，暂时关闭调试代码。这样做会移除代码，但如果出了问题，我需要再次查看 $numVals 数组时，代码仍然存在。

## 统计对子、两张、三张、四张和五张

$numVals 数组包含了我需要的大部分信息，但格式不太对。用户会因为对子以及三张、四张和五张同点数而获得奖金。

要检查这些条件，我使用了一些其他变量和另一个循环来查看 $numVals。

```
//count how many pairs, threes, fours, fives
$numPairs = 0;
$numThrees = 0;
$numFours = 0;
$numFives = 0;

for ($i = 1; $i <= 6; $i++){
switch ($numVals[$i]){
case 2:
$numPairs++;
break;
case 3:
    $numThrees++;
    break;
case 4:
    $numFours++;
    break;
case 5:
    $numFives++;
    break;
} // end switch
} // end for loop
```

首先，我创建了变量来跟踪对子以及三张、四张和五张同点数。我将所有这些变量初始化为 0。然后，我遍历 $numVals 数组，查看每个值出现了多少次。例如，如果用户掷出 1、1、5、5、5，则 $numVals[1] 等于 2，$numVals[5] 等于 3。

switch 语句执行后，$numPairs 等于 1，$numThrees 等于 1。所有其他 $num 变量仍然包含 0。创建这些变量可以轻松确定发生了哪些计分情况（如果有的话）。

## 查找两对

设置计分变量的所有工作都得到了回报，因为现在很容易确定何时发生了计分条件。我会奖励用户 1 美元（两对），而一对则没有奖金。如果 $numPairs 的值为 2，则表示用户得到了两对；$payoff 变量被赋值为 1。

```
//check for two pairs
if ($numPairs == 2){
    print "You have two pairs!<br />\n";
    $payoff = 1;
} // end if
```

当然，你可以随意修改奖金。目前，这个游戏有点慷慨，但这对用户来说很有趣（遗憾的是，这不是真钱）。

## 查找三张同点数和葫芦

我将三张同点数和葫芦（即三张同点数加一对）的检查合并在一起。代码首先通过查看 $numThrees 来检查三张同点数。如果用户有三张同点数，它会接着检查是否有一对。如果这两个条件都成立，则是葫芦，用户会得到相应的奖励。如果没有一对，用户只能得到三张同点数的微薄奖励。

```php
//check for three of a kind and full house
if ($numThrees == 1){
    if ($numPairs == 1){
        //three of a kind and a pair is a full house
        print "You have a full house!<br />\n";
        $payout = 5;
    } else {
        print "You have three of a kind!<br />\n";
        $payout = 2;
    } // end 'pair' if
} // end 'three' if
```

## 检查四张同点数和五张同点数

检查四张和五张同点数非常简单。只需查看相应的变量即可。

```php
//check for four of a kind
if ($numFours == 1){
    print "You have four of a kind!<br />\n";
    $payout = 5;
} // end if

//check for five of a kind
if ($numFives == 1){
    print "You got five of a kind!<br />\n";
    $payout = 10;
} // end if
```

## 检查顺子

顺子检查稍微棘手一些，因为有两种可能。玩家可能拥有 1-5 或 2-6 的点数。为了检查这些情况，我使用了两个复合条件。复合条件是由多个普通条件通过特殊逻辑运算符组合而成的。请查看顺子检查代码，看一个示例：

```php
//check for straights
if (($numVals[1] == 1)
    && ($numVals[2] == 1)
    && ($numVals[3] == 1)
    && ($numVals[4] == 1)
    && ($numVals[5] == 1))
print "You have a straight!<br />\n";
$payoff = 10;
) // end if

if (($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)
&& ($numVals[6] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
}
```

注意每个 if 语句都有一个由多个子条件通过 && 运算符连接而成的条件吗？&& 运算符称为布尔与运算符。你可以将其读作 and。只有当所有子条件都为真时，条件才会被评估为 TRUE。

## 结算

evaluate() 代码的最后部分执行一些基本的清理工作：

```php
$cash = $_SESSION["cash"];
//print "Cash: $cash<br />\n";
//subtract some money for this roll
$cash -= 2;
print "You bet 2<br />\n";
print "Payoff is $payoff<br />\n";
$cash += $payoff;
print "Cash: $cash<br />\n";
print "</p> \n";
```

```
//store cash back to session:
$_SESSION["cash"] = $cash;
} // end evaluate
```

第一项任务是从会话中检索 $cash 变量。然后，我为当前赌注扣除两美元，再加上此函数中之前计算的奖金。我将新余额报告给用户，并将新的现金余额存回会话，以便下一轮可用。

## 总结

作为程序员，你正在完成基础训练，为自己的技巧包添加基本的循环行为。你的程序可以根据你设定的条件进行重复。你知道如何构建向前、向后以及跳过值的 `for` 循环。你也知道如何创建 `while` 循环。你知道创建良好循环的指导原则，以及如何手动和使用 `array()` 指令来形成数组。使用循环遍历数组的所有元素是可行的，你的程序可以通过将持久变量存储在输出页面的表单字段中，以及使用会话变量来跟踪持久变量。你将所有这些技能结合起来，构建了一个有趣的游戏。在第 5 章中，你将通过构建更强大的数组和使用专门的循环结构，扩展处理数组和循环的能力。

## 挑战

- 1. 以某种方式修改扑克骰子游戏。添加你自己的图形或背景，修改奖金，或添加一条新规则。
- 2. 编写经典的“我在想一个数字”游戏。让计算机随机生成一个数字，并让用户猜测它的值。告诉用户他猜得太高、太低还是正确。当他猜对时，告诉他用了多少轮。不需要数组，但你需要使用隐藏字段或会话变量来保留持久数据。
- 3. 编写“我在想一个数字”的逆向版本。这次由用户生成 1 到 100 之间的随机整数，计算机来猜这个数字。每轮让用户从“太高”、“太低”或“正确”中选择。你的算法应该能在七轮或更少次数内猜出数字。
- 4. 编写一个程序，发一手随机扑克牌。使用网上众多免费卡牌图片集之一。你的程序不需要对牌型进行评分。它只需要发出五张随机牌。使用数组来处理牌组。
- 5. 增强第四题的程序，使其能够对牌型进行评级。你的评级机制将类似于扑克骰子游戏中使用的机制，但你需要考虑花色。





# 第 5 章

## 更好的数组和字符串处理

在本章中，你将学习一些重要技能，以改进你处理数据的方式。你将了解一些更高级的数组操作方法，以及如何更灵活地管理文本信息。具体来说，你将学习如何完成以下事情：

- 使用 foreach 循环管理数组
- 创建和使用关联数组
- 从 PHP 的一些内置数组中提取有用信息
- 构建基本的二维数组
- 构建二维关联数组
- 将字符串分解为较小的片段
- 在另一个字符串中搜索一个字符串

### 介绍单词搜索程序

到本章结束时，你将创建一个有趣的程序，用于生成单词搜索谜题。用户将一系列单词输入列表框中，如图 5.1 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_173_0.png)

图 5.1 用户输入单词列表和完成谜题的大小。

然后程序尝试根据用户的单词列表生成单词搜索。（并非总是可行，但程序通常可以生成谜题。）图 5.1 中所示单词列表的一个可能解决方案在图 5.2 中演示。

如果需要，程序还可以根据谜题生成答案键。此功能在图 5.3 中显示。

单词搜索游戏（实际上大多数计算机程序）的秘诀在于数据的处理方式。一旦我确定了程序中处理数据的良好方案，实际编程就不算太难了。

![](img/0491b556bd59d854a92ff3f00714cc3a_174_0.png)

**图 5.2** 此谜题包含列表中的所有单词。

![](img/0491b556bd59d854a92ff3f00714cc3a_174_1.png)

**图 5.3** 这是谜题的答案键。

### 使用 foreach 循环处理数组

如我在第 4 章“循环和数组”中提到的，for 循环和数组是天然的搭档。事实上，PHP 提供了一种特殊的循环，称为 *foreach* 循环，使遍历每个数组元素变得更加容易。

### 介绍 foreach.php 程序

图 5.4 所示的程序说明了 foreach 循环的工作原理。

![](img/0491b556bd59d854a92ff3f00714cc3a_175_0.png)

图 5.4 虽然看起来就像普通的 HTML，但此页面是使用数组和 foreach 循环创建的。

HTML 页面由出人意料的简单代码生成：

```php
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>For Each</title>
</head>
<body>
<h1>Foreach Loop Demo</h1>
<?php
$list = array("alpha", "beta", "gamma", "delta", "epsilon");
print "<ul>\n";
foreach ($list as $value){
print " <li>$value</li>\n";
} // end foreach
print "</ul>\n";
?>
</body>
</html>
```

列表中的所有值都使用 array() 函数在 $list 变量中创建。

foreach 循环的工作方式很像 for 循环，只是稍微简单一些。foreach 构造的第一个参数是一个数组——在这里是 $list。关键字 as 指示保存每个值的变量的名称。在这里，foreach 循环遍历 $list 数组所需的次数。每次循环时，函数都会用 $list 数组的当前成员填充 $value 变量。本质上，这个 foreach 循环的工作方式就像以下传统 for 循环一样：

```php
foreach ($list as $value){
    print " <li>$value</li>\n";
} // end foreach
```

以下是你的传统 for 循环：

```php
for ($i = 0; $i < length($list); $i++);
    $value = $list[$i];
    print " <li>$value</li>\n";
} // end for loop
```

> foreach 循环和 for 循环的主要区别在于索引变量（本例中为 $i）的存在。如果你使用 foreach 循环并需要知道当前元素的索引，请使用 key() 函数。

foreach 循环可以是遍历数组中每个值的非常方便的快捷方式。由于这是一项常见任务，因此了解如何使用 foreach 循环是一项重要技能。当你学习其他类型的数组时，你将看到如何修改 foreach 循环来处理这些其他数组样式。

## 创建关联数组

PHP 以其极其灵活的数组而闻名。除了你已经制作的普通数组之外，你可以轻松生成许多有趣且有用的数组类型。最方便的类型之一称为关联数组。

虽然听起来很复杂，但关联数组（有时称为字典）与普通数组非常相似。普通数组依赖于数字索引，而关联数组具有字符串索引。图 5.5 显示了使用两个关联数组创建的页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_177_0.png)

图 5.5
此页面使用关联数组将国家和州与其首府城市相关联。

### 检查 assoc.php 程序

假设你想存储一份首府城市列表。你当然可以将城市存储在数组中。但是，如果你主要关心州与其首府之间的关系，使用数组维护这种关系可能会很困难。在这种情况下，如果你能使用州名作为数组索引（数组中元素的编号或位置），而不是数字，那将很好。

### 构建关联数组

以下是 assoc.php 中的代码，用于生成州首府数组：

```php
$stateCap["Alaska"] = "Juneau";
$stateCap["Indiana"] = "Indianapolis";
$stateCap["Michigan"] = "Lansing";
```

关联数组就像普通数组一样，只是索引值是字符串。请注意，索引必须放在引号中。创建关联数组后，它的使用方式与普通数组非常相似。

```php
$cap = $stateCap["Alaska"];
print <<<HERE

<h2>State Capital</h2>
<dl>
<dt>Alaska</dt>
<dd>$cap</dd>
</dl>
HERE;
```

再次，数组的索引是带引号的字符串。关联形式对于此类数据非常出色。本质上，它允许你在知道州名的情况下“查找”首府城市。

## 晕眩的数组

如果所有这些关于关联数组的讨论让你感到头晕，请不要惊慌。这只是你非常熟悉的事物的一个新名称。想想 HTML 属性的工作方式。每个标签都有许多属性，你可以按任何顺序使用它们。例如，一个标准按钮可能如下所示：

```html
<input type = "button"
value = "Save the world. ">
```

此按钮有两个属性。每个属性由一个名称/值对组成。关键字 type 和 value 是名称（或索引、或键，取决于你如何看待它），而术语 button 和 Save the world. 是与这些名称关联的值。层叠样式表（CSS）使用不同的语法来表达完全相同的想法。CSS 元素表示对段落标签的一系列修改：

```css
p (background-color:red;
color:yellow;
font-size:14pt)
```

虽然语法不同，但相同的模式适用。CSS 定义的关键部分是名称/值对列表。

关联数组自然会在另一个地方出现。当信息从 HTML 表单进入你的程序时，它以关联数组的形式进入。每个元素的名称成为索引，该表单元素的值被转换为数组元素的值。本章后面你将看到如何利用这一点。

关联数组只是一种数据结构，当名称/值关系是处理某种数据的最简单方式时使用它。

### 使用 array() 函数构建关联数组

如果你知道想要在数组中的值，可以使用 array() 函数构建关联数组。但是，构建关联数组需要与你在第 4 章中遇到的普通数组略有不同的语法。

我使用 array() 语法构建 $worldCap 数组：

```php
$worldCap = array(
"Albania"=>"Tirana",
"Japan"=>"Tokyo",
"United States"=>"Washington DC"
);
```

array() 函数在构建普通数组时需要数据，但不需要指定索引。该函数通过获取下一个可用整数自动生成每个元素的索引。在关联数组中，你有责任提供数据和索引。

此赋值的一般格式使用一种特殊的赋值运算符。=> 运算符表示元素持有某种值。我通常将其读作 holds，因此你可以说“Japan holds Tokyo”。换句话说，“Japan” => “Tokyo” 表示 PHP 应该生成一个索引为“Japan”的数组元素，并将值“Tokyo”存储在该元素中。你可以像访问任何其他关联数组一样访问此数组的值：

```php
$cap = $worldCap["Japan"];
```

```php
print <<<HERE
<h2>World Capital</h2>
<dl>
<dt>Japan</dt>
<dd>$cap</dd>
</dl>
HERE;
```





## 将 foreach 与关联数组一起使用

foreach 循环与关联数组一样有用，就像与普通数组一样有用。但是，它使用略有不同的语法。请看 assoc.php 页面上的这段代码：

```
foreach ($worldCap as $country => $capital){
 print "$country: $capital<br>\n"; // end foreach
```

对于普通数组，foreach 循环只使用一个变量，因为索引可以轻松计算。在关联数组中，数组中的每个元素都有一个唯一的索引和值。关联形式的 foreach 循环通过指示两个变量来考虑这一点。第一个变量保存索引。第二个变量引用与该索引关联的值。在循环内部，您可以使用在 foreach 结构中指定的任何变量名来引用当前索引（$country）和值（$capital）。

每次循环时，您都会得到一个名称/值对。在此示例中，名称存储在变量 $country 中，因为此数组中的所有索引都是国家名称。每次循环时，$country 都有不同的值。在每次迭代中，$capital 变量的值包含与 $country 当前值对应的数组值。

> 与传统数组不同，当您使用 foreach 循环访问数组元素时，不能依赖关联数组按任何特定顺序返回。如果您需要元素按特定顺序显示，请显式调用它们。

## 使用内置关联数组

关联数组非常方便，因为它们反映了一种非常频繁使用的信息存储方式。事实上，自第 2 章“使用变量和输入”以来，您一直在使用伪装的关联数组。每当您的 PHP 程序从表单接收数据时，这些数据实际上都存储在若干关联数组中。您一直用来从 Web 表单提取信息的 filter_input() 函数，实际上是从若干关联数组之一提取数据。

当您在第 4 章中使用会话变量时，您也在使用关联数组。

即使您使用 filter_input() 等自动化工具，了解如何使用内置数组也很有用，因为：

- 使用 filter_input 尚未普及；您会看到大量使用关联数组技术的现有代码。
- 从 PHP6 开始，您无法对所有内容都使用 filter_input()；对于某些类型的输入（如会话变量），您仍然需要使用关联数组。
- 偶尔您会发现内置数组比 filter_input() 技术更易于使用。

## 介绍 formReader.php 程序

formReader.php 程序实际上是我编写的第一批 PHP 程序之一，也是我经常使用的一个程序。它非常方便，因为它可以获取任何 HTML 表单的输入，并报告页面上每个表单元素的名称和值。为了说明，图 5.6 显示了一个带有表单的典型网页。（这个表单称为 sampleForm.html），但 formReader 程序适用于任何表单。

当用户单击“提交查询”按钮时，formReader 会做出一些基本诊断响应，如图 5.7 所示。

## 读取 $_REQUEST 数组

发送到您程序的所有字段都会自动存储在一个名为 $_REQUEST 的特殊关联数组中。原始表单上的每个字段名称都成为一个键，该字段的值成为与该键关联的值。如果您有一个名为 userName 的字段，可以通过调用 $_REQUEST["userName"] 获取该字段的值。

![](img/0491b556bd59d854a92ff3f00714cc3a_181_0.png)

图 5.6 这个表单有三个基本字段，调用 formReader.php 程序。

![](img/0491b556bd59d854a92ff3f00714cc3a_182_0.png)

图 5.7 formReader.php 程序确定每个字段及其值。

$_REQUEST 数组也很有用，因为您可以使用 foreach 循环快速确定程序所知的所有表单元素的名称和值。formReader.php 程序源代码说明了如何做到这一点：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Form Reader</title>
</head>
<body>
<h1>Form Reader</h1>
<h3>Here are the fields I found on the form</h3>
<?php
print <<<HERE
<table border="1">
<tr>
<th>Field</th>
<th>Value</th>
</tr>
HERE;
foreach ($_REQUEST as $field => $value){
print <<<HERE
<tr>
<td>$field</td>
<td>$value</td>
</tr>
HERE;
} // end foreach
print "</table>\n";
?>
```

请注意我是如何遍历 $_REQUEST 数组的。每次循环时，当前字段名称都存储在 $field 变量中，该字段的值存储在 $value 中。

![](img/0491b556bd59d854a92ff3f00714cc3a_183_0.png)

我在调试程序时使用此脚本。如果我没有从表单中获得预期的表单元素，我会在程序顶部放置一个 foreach $_REQUEST 循环，以确保我确切知道正在发送到程序的内容。通常，这种过程可以帮助您发现拼写错误或其他错误。

PHP 提供了许多其他非常有用的关联数组。如果您想查看通过 get 机制发送的所有变量列表，可以使用 $_GET。$_POST 数组仅包含通过 post 请求发送的变量。$_SESSION 数组包含所有会话变量。事实上，$_REQUEST 数组只是 $_POST、$_GET、$_SESSION 和 $_COOKIE 的并集。

![](img/0491b556bd59d854a92ff3f00714cc3a_183_1.png)

您可能会在表单上看到另一个变量。如果您一直在尝试会话变量，可能会出现一个带有奇怪值的 sessionID 变量。这用于帮助浏览器跟踪会话变量。您可以使用 Web 开发者工具栏（在 Firefox 中）清除会话变量，或者忽略它们，因为它们会在关闭浏览器时自动删除。

在 PHP 文档中，还有几个其他特殊变量，您可能会在特殊情况下进行调查。

$_SERVER 变量包含有关 Web 服务器的信息（尤其是 $_SERVER['REMOTE_ADDR']），可用于确定用户的 IP 地址。最后，$_FILES 数组包含上传到服务器的任何文件的链接。

这些变量被称为超全局变量，因为它们自动设置为全局变量，可以在程序中的任何地方使用（即使在函数中），而无需任何特殊的全局声明。

## 现实世界

超全局变量似乎非常出色，而且是非常流行的工具。事实上，目前从表单提取数据时，使用 $_REQUEST 比使用本书中描述的 filter_input() 技术更为常见。我推荐 filter_input()，因为它使用超全局变量，但为它们添加了一个过滤层。filter_input() 的默认行为使变量比直接使用 $_REQUEST 更加安全，并且它使您能够以更多细节进行过滤，指定特定输入应仅产生整数数据，或应预先过滤为电子邮件地址的适当格式。请参阅 PHP 文档网站上关于 filter_input() 的详细文档。

## 创建多维数组

数组是将各种数据存储到计算机内存中的非常有用的结构。普通数组很像列表。关联数组很像名称/值对。第三种特殊类型，多维数组，很像表格数据。例如，假设您正在尝试编写一个程序来帮助用户确定主要城市之间的距离。您可以先在纸上像表 5.1 这样的表格开始。

| | Indianapolis | New York | Tokyo | London |
|---|---|---|---|---|
| Indianapolis | 0 | 648 | 6476 | 4000 |
| New York | 648 | 0 | 6760 | 3470 |
| Tokyo | 6476 | 6760 | 0 | 5956 |
| London | 4000 | 3470 | 5956 | 0 |





在计算机程序中处理这种表格数据是相当常见的。PHP（以及大多数语言）提供了一种特殊类型的数组来协助处理此类信息。图 5.8 和 5.9 中展示的 basicMultiArray 程序说明了程序如何封装表格。

![](img/0491b556bd59d854a92ff3f00714cc3a_185_0.png)

**图 5.8** 用户可以从选择组中选择出发城市和目的地城市。

![](img/0491b556bd59d854a92ff3f00714cc3a_185_1.png)

**图 5.9** 程序查找城市之间的距离并返回适当的值。

## 为基本多维数组构建 HTML

如果规划得当，使用二维数组非常简单。我先在纸上写出了我的表格。（实际上，我的办公室里有一块专门用于这种情况的可书写可擦除白板。）我为每个城市分配了一个数值：

- 印第安纳波利斯 = 0
- 纽约 = 1
- 东京 = 2
- 伦敦 = 3

这使得以后跟踪城市更加容易。

HTML 代码在表单中构建两个选择框和一个提交按钮。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Basic multi-dimensional array</title>
</head>
<body>
<h1>Basic 2D Array</h1>

<form action = "basicMultiArray.php"
method = "post">
<table>
<tr>
<th>First city</th>
<th>Second city</th>
</tr>

<!-- note each option value is numeric -->

<tr>
<td>
<select name = "cityA">
<option value = "0">Indianapolis</option>
<option value = "1">New York</option>
<option value = "2">Tokyo</option>
<option value = "3">London</option>
</select>
</td>
<td>
<select name = "cityB">
<option value = "0">Indianapolis</option>
<option value = "1">New York</option>
<option value = "2">Tokyo</option>
<option value = "3">London</option>
</select>
</td>
</tr>
<tr>
<td colspan = "2">
<input type = "submit"
value = "calculate distance" />
</td>
</tr>
</table>
</form>
</body>
</html>
```

回想一下，当用户提交此表单时，它会发送两个变量。cityA 变量包含用户所选城市关联的 value 属性：cityB 同样包含当前所选目的地城市的值。我仔细设置了 value 属性，使它们与每个城市的数值索引相匹配。如果用户将纽约作为出发城市，则 $cityA 的值为 1，因为我决定纽约将由值 1 表示。我赋予数值是因为所有信息都存储在数组中，而普通数组采用数值索引。（在下一节中，我将向你展示如何使用关联数组做同样的事情。）

## 响应距离查询

一旦数组就位，确定城市间距离的 PHP 代码实际上非常简单：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Distance Calculator</title>
</head>
<body>
<h1>Distance Calculator</h1>
<?php
$cityName = array("Indianapolis", "New York", "Tokyo", "London");
$distance = array(
array(0, 648, 6476, 4000),
array(648, 0, 6760, 3470),
array(6476, 6760, 0, 5956),
array(4000, 3470, 5956, 0)
);
$cityA = filter_input(INPUT_POST, "cityA");
$cityB = filter_input(INPUT_POST, "cityB");
$fromCity = $cityName[$cityA];
$toCity = $cityName[$cityB];
$result = $distance[$cityA][$cityB];
print "<h2>The distance between $fromCity and $toCity is $result miles.</h2>
\n";
?>
</body>
</html>
```

## 在 $city 数组中存储城市名称

在这个程序中，我有两个数组，$city 和 $distance。$city 数组是一个完全正常的字符串值数组。它包含城市名称列表。我设置数组，使我分配给城市的数值与此数组中的索引相对应。请记住，数组索引通常从 0 开始，因此印第安纳波利斯是 0，纽约是 1，依此类推。

用户不在乎印第安纳波利斯是城市 0，因此 $city 数组为各个城市分配名称。如果用户为 $city 字段选择了城市 0（印第安纳波利斯），我可以将该城市的名称称为 $city[$cityA]，因为 $cityA 包含值 0，而 $city[0] 是印第安纳波利斯。

## 在 $distance 数组中存储距离

距离不适合放入常规列表，因为确定距离需要两个值。你必须知道从哪个城市出发和前往哪个城市才能计算距离。这两个值对应于原始表格中的行和列。请再次查看生成 $distance 数组的代码：

```php
$distance = array(
array(0, 648, 6476, 4000),
array(648, 0, 6760, 3470),
array(6476, 6760, 0, 5956),
array(4000, 3470, 5956, 0)
);
```

$distance 数组实际上是一个装满其他数组的数组！每个内部数组对应于从某个目的地城市的距离。例如，由于印第安纳波利斯是城市 0，第一个（第零个？）内部数组指的是印第安纳波利斯与其他城市之间的距离。如果这有帮助，你可以将每个内部数组视为表格的一行，并将表格视为行的数组。

构建二维数组听起来可能很复杂，但它比你想象的更自然。如果你将表 5.1 中的原始数据与创建二维数组的代码进行比较，你会发现所有数字都在正确的位置。

![](img/0491b556bd59d854a92ff3f00714cc3a_189_0.png)

无需止步于二维。可以构建三维、四维或任何其他维度的数组。但是，使用这些复杂数组时，很难可视化数据的工作方式。通常，一维和二维对初学者的数组来说已经足够复杂。对于更复杂的数据类型，请参考文件操作工具和关系数据结构，你将在本书余下部分学习这些内容。

## 从 $distance 数组获取数据

一旦数据存储在二维数组中，检索起来就相当容易。要查找表格中的信息，你需要知道行和列。二维数组需要两个索引——一个用于行，一个用于列。要查找从东京（城市编号 2）到纽约（城市编号 1）的距离，只需引用 $distance[2][1]。程序的代码从表单中获取索引值：

```php
$result = $distance[$cityA][$cityB];
```

此值存储在变量 $result 中，然后发送给用户。

## 创建二维关联数组

你也可以创建二维关联数组。设置它需要多花一点工作，但这项努力可能是值得的，因为关联数组中的名称/值关系消除了为每个元素跟踪数值标识符的需要。multiArray 程序的另一个版本说明了如何使用关联数组生成相同的城市距离程序。

![](img/0491b556bd59d854a92ff3f00714cc3a_190_0.png)

由于该程序对用户来说与 basicMultiArray 程序完全一样，我不显示屏幕截图。该程序所有有趣的功能都在源代码中。

## 为关联数组构建 HTML

该程序关联版本的 HTML 页面与索引版本非常相似，只有一个主要区别。看看你能否在源代码中发现区别：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>2D Array</title>
</head>
<body>
<h1>2D Array</h1>

<form action = "multiArray.php"
      method = "post">

<table border = "1">

<tr>
<th>First city</th>
<th>Second city</th>
</tr>
<!-- note each option value is a string -->
<tr>
<td>
<select name = "cityA">
<option value = "Indianapolis">Indianapolis</option>
<option value = "New York">New York</option>
<option value = "Tokyo">Tokyo</option>
<option value = "London">London</option>
</select>
</td>
<td>
<select name = "cityB">
<option value = "Indianapolis">Indianapolis</option>
<option value = "New York">New York</option>
<option value = "Tokyo">Tokyo</option>
<option value = "London">London</option>
</select>
</td>
</tr>
<tr>
<td colspan = "2">
<input type = "submit"
value = "calculate distance" />
</td>
</tr>
</table>
</form>
</body>
</html>
```

此 HTML 页面与上一个页面的唯一区别是 select 对象的 value 属性。在此例中，距离数组是关联数组，因此没有数值索引。由于索引可以是文本值，我将实际城市名称作为 $cityA 和 $cityB 的值发送。





## 响应查询

关联响应的代码很有趣，因为它花费大量精力来构建花哨的关联数组。一旦数组创建完成，使用起来就非常容易了。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Distance Calculator</title>
</head>
<body>
<h1>Distance Calculator</h1>
<?php
//create arrays
$indy = array (
"Indianapolis" => 0,
"New York" => 648,
"Tokyo" => 6476,
"London" => 4000
);
$ny = array (
"Indianapolis" =>648,
"New York" => 0,
"Tokyo" => 6760,
"London" => 3470
);
$tokyo = array (
"Indianapolis" => 6476,
"New York" => 6760,
"Tokyo" => 0,
"London" => 5956
);
$london = array (
"Indianapolis" => 4000,
"New York" => 3470,
"Tokyo" => 5956,
"London" => 0
);

//set up master array
$distance = array (
"Indianapolis" => $indy,
"New York" => $ny,
"Tokyo" => $tokyo,
"London" => $london
);
$cityA = filter_input(INPUT_POST, "cityA");
$cityB = filter_input(INPUT_POST, "cityB");
$result = $distance[$cityA][$cityB];
print "<h3>The distance between $cityA and $cityB is $result miles.</h3>";
?>
</body>
</html>
```

## 构建二维关联数组

构建二维数组的基本方法是相同的，无论它是普通数组还是使用关联索引。本质上，你将每一行作为一个数组，然后构建一个现有数组的数组。在传统数组中，索引是自动创建的。关联数组的开发稍微复杂一些，因为你需要为每个值指定键。例如，查看用于生成 $indy 数组的代码：

```php
$indy = array (
"Indianapolis" => 0,
"New York" => 648,
"Tokyo" => 6476,
"London" => 4000
);
```

在数组中，我使用城市名称作为索引。每个索引的值指的是从当前城市（印第安纳波利斯）到特定目的地的距离。从印第安纳波利斯到印第安纳波利斯的距离是 0，从印第安纳波利斯到纽约的距离是 648，以此类推。

我为每个城市创建了一个关联数组，并将这些关联数组放在一起，形成一种超级关联数组：

```php
//set up master array
$distance = array (
"Indianapolis" => $indy,
"New York" => $ny,
"Tokyo" => $tokyo,
"London" => $london
);
```

这个新数组也是一个关联数组，但它的每个索引都指向一个距离数组。

## 从二维关联数组获取数据

一旦二维数组构建完成，使用起来就非常容易。城市名称本身被用作索引，因此不需要单独的数组来保存城市名称。一旦从表单中提取城市名称，数据就可以用两行代码输出：

```php
$cityA = filter_input(INPUT_POST, "cityA");
$cityB = filter_input(INPUT_POST, "cityB");
```

```php
$result = $distance[$cityA][$cityB];
print "<h3>The distance between $cityA and $cityB is $result miles.</h3>";
```

![](img/0491b556bd59d854a92ff3f00714cc3a_194_0.png)

你可以将关联数组和普通数组结合使用。可以有一个关联数组列表并将它们放在一个普通数组中，或者反之亦然。PHP 的数组处理功能允许对数据结构进行惊人程度的控制。

## 操作字符串值

本章开头介绍的单词搜索程序使用数组来实现一些功能，但仅靠数组不足以处理该程序所需的任务。单词搜索程序利用许多特殊的字符串操作函数来广泛处理文本值。PHP 拥有大量的字符串函数，使你能够惊人地折叠、处理和操纵字符串值。

## 使用猪拉丁语翻译器演示字符串操作

作为描述字符串操作函数的背景，请考虑图 5.10 和 5.11 中展示的程序。该程序允许用户在文本框中输入短语，并将其转换为一种伪拉丁文。

![](img/0491b556bd59d854a92ff3f00714cc3a_195_0.png)

图 5.10 piglify 程序允许用户在文本区域中输入一些文本。

![](img/0491b556bd59d854a92ff3f00714cc3a_195_1.png)

图 5.11 该程序将不朽的散文翻译成更加荒谬的荒诞内容。

![](img/0491b556bd59d854a92ff3f00714cc3a_195_2.png)

如果你不熟悉猪拉丁语，那是一个愚蠢的儿童游戏。基本上，你取每个单词的第一个字母，将其移到单词末尾，并加上 ay。如果单词以元音开头，只需在单词末尾加上 way。

piglify 程序使用许多字符串函数来操纵文本：

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Pig Latin Generator</title>
</head>
<body>
<h1>Pig Latin Generator</h1>
<?php

if (!filter_has_var(INPUT_POST, "inputString")){
print <<<HERE
<form action = ""
method = "post">
<fieldset>
<textarea name = "inputString"
rows = "20"
cols = "40"></textarea>
<input type = "submit"
value = "piglify" />
</fieldset>
</form>

HERE;
} else {
//there is a value, so we'll deal with it

$inputString = filter_input(INPUT_POST, "inputString");
$newPhrase = "";
//break phrase into array
$words = split(" ", $inputString);
foreach ($words as $theWord){
$theWord = rtrim($theWord);
$firstletter = substr($theWord, 0, 1);
$restOfWord = substr($theWord, 1, strlen($theWord)-1);
//print "$firstletter) $restOfWord <br />\n";

if (strstr("aeiouAEIOU", $firstletter)){
//it's a vowel
$newWord = $theWord . "way";
} else {
//it's a consonant
$newWord = $restOfWord . $firstLetter . "ay";
} // end if
$newPhrase = $newPhrase . $newWord . " ";
} // end foreach
print "<p>$newPhrase</p>\n";
} // end if
?>
</body>
</html>
```

## 构建表单

该程序使用 PHP 页面来创建输入表单并直接响应输入。它首先查找 $inputString 变量是否存在。当用户第一次访问页面时，该变量不存在。在这种情况下，程序构建相应的 HTML 页面并等待用户输入。用户点击提交按钮后，程序会再次运行，但这次 $inputString 变量有一个值。程序的其余部分使用字符串操作函数来创建输入字符串的猪拉丁语版本。

## 使用 split() 函数将字符串拆分为数组

piglify 的首要任务之一是将来自用户的整个字符串拆分为单个单词。PHP 提供了一些用于此目的的有趣函数。split() 函数接受一个字符串，并根据某种分隔符或分隔字符将其拆分为数组。split() 函数接受两个参数。第一个参数是分隔符，第二个参数是要拆分的字符串。

我希望每个单词都是数组中的不同元素，因此我使用空格 (" ") 作为分隔符。以下行获取 $inputString 变量并将其拆分为名为 $words 的数组。每个单词都是一个新的数组元素。

```php
$words = split(" ", $inputString);
```

一旦 $words 数组构建完成，我就使用 foreach 循环遍历它。我将每个单词暂时存储在数组中的 $theWord 变量里。

## 使用 rtrim() 修剪字符串

有时当你将字符串拆分为数组时，每个数组元素末尾仍然带有分隔字符。在 piglify 游戏中，每个单词末尾都有一个空格，这可能会在以后造成一些问题。PHP 提供了一个名为 rtrim() 的函数，它会自动从字符串末尾删除空格、制表符、换行符和其他空白字符。我使用 rtrim() 函数清理 split() 操作留下的任何尾随空格，并将结果返回到 $theWord。

```php
$theWord = rtrim($theWord);
```

![](img/0491b556bd59d854a92ff3f00714cc3a_198_0.png)

除了 rtrim()，PHP 还有 ltrim()，它从字符串开头修剪多余的空白字符，以及 trim()，它清理字符串两端。此外，还有 trim 命令的变体，允许你指定确切要删除的字符。

## 使用 substr() 查找子字符串

算法的行为取决于每个单词的第一个字符。我需要知道除第一个字符外的单词其余部分。substr() 函数用于获取字符串的一部分。它需要三个参数。

- 你想从中获取片段的字符串
- 你想从哪个字符开始（通常从 0 开始）
- 你想提取多少个字符

我用这一行获取了单词的第一个字母：

```php
$firstLetter = substr($theWord, 0, 1);
```

它从 $theWord 的开头（位置 0）获取一个字母。我将该值存储在 $firstLetter 变量中。

获取单词的其余部分并不复杂得多：

```php
$restOfWord = substr($theWord, 1, strlen($theWord) - 1);
```

再次，我需要从 $theWord 中提取值。这次我从字符 1（人类会称之为第二个字符）开始。我不知道直接要获取多少个字符，但我可以计算出来。我应该获取比单词中字符总数少一个字符。strlen() 函数非常适合此操作，因为它返回


任何字符串中的字符数。我可以使用 strlen($theWord) - 1 来计算需要的字母数量。这个被砍掉首字母的新单词存储在 $restOfWord 变量中。

## 使用 strstr() 在一个字符串中搜索另一个字符串

下一个任务是确定单词的首字符是否为元音。你可以采用多种方法解决这个问题，但也许最简单的是使用搜索函数。我创建了一个包含所有元音的字符串 ("aeiouAEIOU")，然后搜索了元音字符串中 $firstLetter 变量的存在。

strstr() 函数非常适合这项任务。它接受两个参数：你要查找的字符串（在在线文档中被赋予可爱的名称 haystack）和你要搜索的字符串（the needle）。

要在字符串常量 "aeiouAEIOU" 中搜索 $firstLetter 变量的值，我使用了以下代码行：

```
if (strstr("aeiouAEIOU", $firstLetter)){
```

如果在 haystack 中未找到 needle，strstr() 函数返回值 FALSE。如果找到了 needle，它返回 needle 在 haystack 参数中的位置。在此例中，我真正关心的只是 $firstLetter 是否在变量列表中被找到。如果是，那么它就是元音，这将改变我修改单词的方式。

## 使用连接运算符

在 PHP 中，大多数时候你可以使用字符串插值来组合字符串值。但是，有时你需要一个正式的操作来组合字符串。将两个字符串合并的过程称为连接。（我喜欢简单的想法有复杂的名称。）句号 (.) 是 PHP 的连接运算符。

如果猪拉丁语中的单词以元音开头，它应该以字符串 "way" 结尾。我使用了字符串连接来实现这一点：

```
$newWord = $theWord . "way";
```

当单词以辅音开头时，创建新单词的公式稍微复杂一些，但仍然通过字符串连接来完成：

```
$newWord = $restOfWord . $firstLetter . "ay";
```

![](img/0491b556bd59d854a92ff3f00714cc3a_199_0.png)

测试表明，使用连接方法构建字符串比插值快得多。如果速度是个问题，你可能希望使用字符串连接而不是字符串插值。

## 完成 PIGIFY 程序

创建新单词后，我将其和一个尾随空格添加到了 $newPhrase 变量中。当 foreach 循环执行完毕后，$newPhrase 包含原始短语的猪拉丁语翻译。

## 在字符和 ASCII 值之间转换

虽然在 pigify 程序中不是必需的，但单词搜索程序需要能够随机生成一个字符。我通过随机生成一个 ASCII 值并将该数字转换为相应的字符来实现这一点。（ASCII 是计算机内存中用于将字符存储为二进制数字的代码。）ord() 函数在此情况下很有用。大写字母在 ASCII 中由 65 到 90 之间的数字表示。

要获取一个随机大写字母，我可以使用以下代码：

```
$theNumber = rand(65, 90);
$theLetter = chr($theNumber);
```

![](img/0491b556bd59d854a92ff3f00714cc3a_200_0.png)

PHP6 最重要的特性之一是对一种称为 Unicode 的 ASCII 增强版的支持。Unicode 标准允许以多种世界语言创建文本，并且是 PHP 的受欢迎的补充。对于这本入门书，我将使用英文 UTF-8 形式的 Unicode，它在功能上等同于旧的 ASCII 标准。

## 返回单词搜索创建器

单词搜索程序存储在三个文件中。首先，用户将单词列表和谜题信息输入到 HTML 页面中。该页面调用主程序 wordFind_find.php，该程序分析单词列表、创建谜题并将其打印出来。最后，用户有机会打印一个答案密钥，它是由一个简单的 PHP 程序创建的。

## 从用户处获取谜题数据

wordFind.html 页面是用户进入单词查找系统的入口。该页面是一个带有多个基本元素的标准 XHTML 表单：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Word Find Puzzle Maker</title>
<link rel = "stylesheet"
type = "text/css"
href = "wordfind.css" />
</head>
<body>
<h1>Word Puzzle Maker</h1>
<form action = "wordfind.php"
method = "post">
<fieldset>
<label>puzzle name:</label>
<input type = "text"
name = "name"
value = "My Word Find" />
<label>height:</label>
<input type = "text"
name = "height"
value = "10"
size = "5" />
<label>width:</label>
<input type = "text"
name = "width"
value = "10"
size = "5" />
<label>Word List:</label>
<textarea rows="10" cols="60" name = "wordList"></textarea>
<p>Please enter one word per row, no spaces</p>
<button type="submit">
make puzzle
</button>
</fieldset>
</form>
</body>
</html>
```

表单的 action 属性指向 wordfind.php 程序，这是系统中的主程序。我使用 post 方法将数据发送到程序，因为我预计会向程序发送大字符串。get 方法只允许向服务器发送少量数据，因为该信息被编码到 URL 中。

表单为谜题名称、高度和宽度提供了基本文本框。这些数据决定了谜题的构建方式。wordlist 文本区域预计将容纳一个单词列表，这些单词将创建谜题。

## 设置响应页面

wordFind 系统中大部分工作都在 wordFind.php 页面中完成。该程序有一小部分 HTML 来设置场景，但该文件的绝大部分由 PHP 代码组成。

```
<?php session_start() ?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Word Find Puzzle</title>
<link rel = "stylesheet"
    type = "text/css"
    href = "wordFind.css" />

</head>

<body>

<?php
// word Find
// by Andy Harris, 2008
// for PHP6/MySQL programming for the Absolute Beginner.
// Generates a word search puzzle based on a word list
// entered by user. User can also specify the size of
// the puzzle and print out an answer key if desired
```

请注意代码开头的注释。由于此程序的代码比本书中你见过的大多数程序要复杂一些，我决定更仔细地对其进行注释。我在这里的注释基本上概述了此程序的计划。

在程序中添加注释是个非常好的主意，这样你可以更容易地确定它们的作用。当你离开代码几天之后，你会惊讶地发现自己对自己的代码理解得多么少。良好的注释可以使代码维护容易得多，并使其他人以后更容易修改和改进你的程序。

## 使用空数据集

在程序的生产版本中，我不期望 PHP 代码在没有 HTML 页面的情况下被调用，因此我放置了一个指向正确页面的链接。如果你在没有 HTML 的情况下直接运行 PHP 页面，用户将看到指向原始页面的链接，而不是错误消息。

```
//check for a word list
if (!filter_has_var(INPUT_POST, "wordList")) {
print <<< HERE
<p>
This program is meant to be run from the
<a href = "wordFind.html">wordFind</a>
page.
</p>
HERE;
} else {
```

## 构建程序的主逻辑

程序的主逻辑首先从用户的表单中检索单词列表和谜题参数。然后它尝试将列表转换为数组。这种文本分析有时称为解析。

然后程序反复尝试构建棋盘，直到成功。一旦程序成功创建了棋盘，它就会创建答案密钥，并使用 addFools() 函数添加随机字母。最后，程序打印完成的谜题。

```
} else {
//get puzzle data from HTML form
$boardData = array(
"width" => filter_input(INPUT_POST, "width"),
"height" => filter_input(INPUT_POST, "height"),
"name" => filter_input(INPUT_POST, "name")
);
```

//try to get a word list from user input





```
if (parseList() == TRUE){
$legalBoard = FALSE;

//keep trying to build a board until you get a legal result
while ($legalBoard == FALSE){
clearBoard();
$legalBoard = fillBoard();
} // end while

//make the answer key
$key = $board;
$keyPuzzle = makeBoard($key);

//make the final puzzle
addFoils();
$puzzle = makeBoard($board);

//print out the result page
printPuzzle();
} // end parsed list if
} // end word list exists if
```

程序首先构建一个简单的关联数组来存储棋盘数据。棋盘的宽度、高度和名称都存储在一个数组中，以便轻松传递给函数。

```
//get puzzle data from HTML form
$boardData = array(
"width" => filter_input(INPUT_POST, "width"),
"height" => filter_input(INPUT_POST, "height"),
"name" => filter_input(INPUT_POST, "name")
);
```

单词列表更为复杂。一个函数将尝试将文本字段转换为单词数组，如果无法做到，则返回值 FALSE。（例如，某个单词可能太长，无法放入分配的空间。）

```
//try to get a word list from user input
if (parseList() == TRUE){
```

$legalBoard 变量描述当前是否拥有一个合法的棋盘。其初始值为 FALSE，当拥有完成的棋盘时，它将变为 TRUE。这种机制允许程序多次尝试，直到获得一个合法的棋盘。

```
$legalBoard = FALSE;
```

程序的主要逻辑是一个简单的 while 循环：

```
//keep trying to build a board until you get a legal result
while ($legalBoard == FALSE){
    clearBoard();
    $legalBoard = fillBoard();
} // end while
```

程序将清除棋盘，并运行 fillBoard() 方法。该方法返回一个布尔值：如果能够创建合法的游戏棋盘则为 TRUE，如果出现问题则为 FALSE。此过程将持续进行，直到出现一个合法的棋盘。

一旦有了合法的棋盘，其余代码将打印棋盘并准备答案密钥：

```
//make the answer key
$key = $board;
$keyPuzzle = makeBoard($key);

//make the final puzzle
addFoils();
$puzzle = makeBoard($board);

//print out the result page
printPuzzle();

} // end parsed list if
} // end word list exists if
```

即使你不完全了解事情是如何发生的，也应该能够看出程序的总体流程。一个定义良好的程序的主体部分应该让你鸟瞰整个操作。大部分细节都委托给了函数。由于函数命名相当合理，你可以先了解程序的概览，而无需担心功能细节。这是一个良好的设计原则。

本章剩余部分大部分用于解释这些函数的工作原理。请确保你已经掌握了程序流程的基本要点；然后你就会看到这一切是如何完成的。

## 解析单词列表

一项重要的早期任务涉及分析来自用户的单词列表。单词列表以由换行符（\n）字符分隔的一个长字符串形式出现。parseList() 函数将此字符串转换为单词数组。它还有其他一些重要功能，包括将每个单词转换为大写、检查不适合指定谜题大小的单词，以及删除不必要的回车符。

```
function parseList(){
    //gets word list, creates array of words from it
    //or return false if impossible

    global $word, $wordList, $boardData;

    $wordList = filter_input(INPUT_POST, "wordList");
    $itWorked = TRUE;

    //convert word list entirely to upper case
    $wordList = strtoupper($wordList);

    //split word list into array
    $word = split("\n", $wordList);

    foreach ($word as $currentWord){
        //take out trailing newline characters
        $currentWord = rtrim($currentWord);

        //stop if any words are too long to fit in puzzle
        if ((strlen($currentWord) > $boardData["width"]) &&
            (strlen($currentWord) > $boardData["height"])){
            print "$currentWord is too long for puzzle";
            $itWorked = FALSE;
        } // end if
    } // end foreach
    return $itWorked;
} // end parseList
```

我首先使用 strtoupper() 函数将整个单词列表转换为大写字母。单词搜索谜题似乎总是使用大写字母，因此我决定将所有内容都转换为该格式。

带有换行符的长字符串（通常来自文本区域）在这里不是一种有用的格式，因此我将长字符串转换为名为 $word 的数组。split() 函数非常适合这项任务。我按字符串 "\n" 进行拆分。这是换行符，因此它应该将文本区域的每一行转换为新 $word 数组的一个元素。

下一项任务是使用 foreach 循环分析数组中的每个单词。在测试程序的这部分时，很明显有时尾随换行符仍然存在，因此我使用 rtrim() 函数修剪掉任何不必要的尾随空白。

如果用户输入的单词大于谜题棋盘的高度或宽度，则无法创建谜题，因此我通过将每个单词的长度与棋盘的高度和宽度进行比较来检查这种情况。请注意，如果单词太长，我只需将 $itWorked 变量的值设置为 FALSE。

在该函数的早期，我将 $itWorked 的值初始化为 TRUE。当函数完成时，如果所有单词都足够小以适应谜题，$itWorked 仍然包含值 TRUE。如果任何单词太大，$itWorked 的值为 FALSE，程序将停止。

## 清除棋盘

单词搜索使用一种粗糙但有效的技术来生成合法的游戏棋盘（包含列表中所有单词的棋盘）。它反复创建随机棋盘，直到找到一个合法的棋盘。虽然这看起来可能是一种浪费的方法，但它比许多更复杂的方法更容易编程，并且对简单问题产生了非常好的结果。

## 在现实世界中

尽管该程序确实使用“暴力”方法来寻找良好解决方案，但你会看到代码经过许多优化，使良好解决方案更有可能出现。一个例子是，如果某个单词太长无法放入谜题，程序会停止。这防止了程序在无法将单词放入谜题时花费长时间处理。代码中的许多其他地方都会做一些工作，引导算法走向良好解决方案并避开陷阱。由于这些努力，你会发现该程序实际上在寻找单词搜索谜题方面相当出色。程序将无法创建一些谜题（尤其是在小型谜题棋盘上有许多大单词时），但该程序在构建大多数谜题方面出奇地出色。

在一次程序执行过程中，游戏棋盘通常会被重新创建多次。我需要一个可以轻松初始化或重置游戏棋盘的函数。游戏棋盘存储在一个名为 $board 的二维数组中。当棋盘为“空”时，每个单元格包含句点（.）字符。我选择这个约定是因为它在每个单元格中提供了可见内容，并提供了一个代表空单元格的字符。clearBoard() 函数设置或重置 $board 数组，使每个单元格都包含一个句点。

```
function clearBoard(){
//initialize board with a . in each cell
global $board, $boardData;

for ($row = 0; $row < $boardData["height"]; $row++){
for ($col = 0; $col < $boardData["width"]; $col++){
$board[$row][$col] = ".";
} // end col for loop
} // end row for loop
} // end clearBoard
```

这段代码是二维数组中非常常见的经典嵌套 for 循环。请注意，我使用了 for 循环而不是 foreach 循环，因为我关心循环索引。外层 for 循环遍历行。在每个行循环内部，另一个循环遍历每个列。我将值 "." 分配给当前 $row 和 $col 位置的 $board 数组。最终，"." 被放置在数组中的每个单元格。

![](img/0491b556bd59d854a92ff3f00714cc3a_208_0.png)

我通过引用 $boardData 关联数组来确定 for 循环的大小。虽然我可以用多种方式来做，但我出于几个原因选择了关联数组。最重要的是清晰度。通过这种结构，我可以轻松看出我正在处理与棋盘数据相关的高度和宽度。在此上下文中，另一个优势是便利性。由于高度、宽度和棋盘名称都存储在 $boardData 数组中，我可以对 $boardData 变量进行全局引用，所有值都会随之而来。这就像用一个变量的价格拥有三个变量。

## 填充棋盘

当然，清除棋盘的目的是用单词列表中的单词填充它。这分为两个阶段：填充棋盘和添加单词。fillBoard() 函数控制填充整个棋盘的整个过程，但将每个单词添加到棋盘的细节委托给了 addWord() 函数（你将在下一部分看到）。





只有当每个单词都正确添加时，棋盘才算完整。只有当每个单词的每个字母都无误添加时，才会添加该单词。程序会根据需要多次调用 fillBoard() 以获得正确的解决方案。每次 fillBoard() 运行时，它可能会根据需要多次调用 addWord()，直到每个单词都被添加。addWord() 函数反过来会跟踪是否能成功将每个字符添加到棋盘上。

fillBoard() 函数的一般计划是为每个单词生成一个随机方向，然后指示 addWord() 函数将指定单词放置在棋盘的指定方向上。

fillBoard() 函数的循环结构有点独特，因为循环可能有两种退出方式。如果任何单词无法按要求的方式放置，谜题生成将立即停止，函数返回 FALSE 值。但是，如果整个单词列表都成功放置在游戏棋盘上，函数应停止循环，但报告 TRUE 值。

实现这种效果有多种方法，但我通常喜欢为此使用一个特殊的布尔变量。布尔变量是指只包含 TRUE 和 FALSE 值的变量。当然，PHP 对变量类型比较宽松，但你可以通过仅给变量赋值 TRUE 或 FALSE 来使其表现得像布尔变量。在 fillBoard() 函数中，看看 $keepGoing 变量是如何使用的。它被初始化为 TRUE，并且函数的主循环会一直运行，只要情况如此。

但是，导致循环退出的两个条件——addWord() 函数未能正确放置单词，或整个单词列表已用完——会导致 $keepGoing 变量变为 FALSE。当这种情况发生时，循环停止，函数随即退出。

```php
function fillBoard(){
//fill board with list by calling addWord() for each word
//or return false if failed

global $word;
$direction = array("N", "S", "E", "W");
$itWorked = TRUE;
$counter = 0;
$keepGoing = TRUE;
while($keepGoing) {
$sdir = rand(0, 3);
$result = addWord($word[$counter], $direction[$sdir]);
if ($result == FALSE){
//print "failed to place $word[$counter]";
$keepGoing = FALSE;
$itWorked = FALSE;
} // end if
$counter++;
if ($counter >= count($word)){
$keepGoing = FALSE;
} // end if
} // end while
return $itWorked;
} // end fillBoard
```

函数首先定义一个方向数组。此时，我决定只支持在四个基数方向放置单词，尽管添加对角线也很容易。（嘿，这听起来像是一个不错的章末练习！）$direction 数组保存我目前决定支持的四个方向的首字母。$itWorked 变量是一个布尔值，用于报告棋盘是否已成功填充。它被初始化为 TRUE。如果 addWord() 函数未能放置单词，$itWorked 的值将更改为 FALSE。

$counter 变量计算我当前正在尝试放置的单词。每次循环时递增 $counter 的值。当 $counter 大于 $word 数组时，函数已成功添加每个单词，可以胜利退出。

要选择方向，我只需在 0 到 3 之间创建一个随机值，并引用 $direction 数组的相关值。

函数的最后一行返回 $itWorked 的值。主程序会反复调用 fillBoard() 函数，直到其成功。通过返回 $itWorked 的值，将成功或失败报告给主程序。

## 添加单词

fillBoard() 函数处理将单词列表添加到游戏棋盘的全局过程，但 addWord() 将每个单词添加到棋盘上。此函数期望两个参数：单词和方向。

该函数会清理单词，并根据单词放置的方向提供略有不同的服务。它将单词的每个字母放置在适当的单元格中，同时防止其放置在游戏棋盘边界之外。它还会检查，确保单元格当前不容纳其他单词的某个字母（除非该字母正好是函数当前尝试放置的字母）。该函数乍看可能又长又复杂，但仔细观察会发现它极其重复。

```php
function addWord($theWord, $dir){
//attempt to add a word to the board or return false if failed
global $board, $boardData;

//remove trailing characters if necessary
$theWord = rtrim($theWord);

$itWorked = TRUE;

switch ($dir){
case "E":
//col from 0 to board width - word width
//row from 0 to board height
$newCol = rand(0, $boardData["width"] - 1 - strlen($theWord));
$newRow = rand(0, $boardData["height"]-1);

for ($i = 0; $i < strlen($theWord); $i++){
//new character same row, initial column + $i
$boardLetter = $board[$newRow][$newCol + $i];
$wordLetter = substr($theWord, $i, 1);

//check for legal values in current space on board
if (($boardLetter == $wordLetter) ||
($boardLetter == ".")){
$board[$newRow][$newCol + $i] = $wordLetter;
} else {
$itWorked = FALSE;
} // end if
} // end for loop
break;

case "W":
//col from word width to board width
//row from 0 to board height
$newCol = rand(strlen($theWord), $boardData["width"] -1);
$newRow = rand(0, $boardData["height"]-1);
//print "west:\tRow: $newRow\tCol: $newCol<br>\n";

for ($i = 0; $i < strlen($theWord); $i++){
//check for a legal move
$boardLetter = $board[$newRow][$newCol - $i];
$wordLetter = substr($theWord, $i, 1);
if (($boardLetter == $wordLetter) ||
    ($boardLetter == ".")) {
    $board[$newRow][$newCol - $i] = $wordLetter;
} else {
    $itWorked = FALSE;
} // end if
} // end for loop
break;

case "S":
//col from 0 to board width
//row from 0 to board height - word length
$newCol = rand(0, $boardData["width"] - 1);
$newRow = rand(0, $boardData["height"]-1 - strlen($theWord));
//print "south\nRow: $newRow\nCol: $newCol\n";
for ($i = 0; $i < strlen($theWord); $i++) {
    //check for a legal move
    $boardLetter = $board[$newRow + $i][$newCol];
    $wordLetter = substr($theWord, $i, 1);
    if (($boardLetter == $wordLetter) ||
        ($boardLetter == ".")) {
        $board[$newRow + $i][$newCol] = $wordLetter;
    } else {
        $itWorked = FALSE;
    } // end if
} // end for loop
break;

case "N":
//col from 0 to board width
//row from word length to board height
$newCol = rand(0, $boardData["width"] - 1);
$newRow = rand(strlen($theWord), $boardData["height"]-1);
for ($i = 0; $i < strlen($theWord); $i++) {
    //check for a legal move
    $boardLetter = $board[$newRow - $i][$newCol];
    $wordLetter = substr($theWord, $i, 1);
    if (($boardLetter == $wordLetter) ||
        ($boardLetter == ".")) {
        $board[$newRow - $i][$newCol] = $wordLetter;
    } else {
        $itWorked = FALSE;
    } // end if
} // end for loop
break;
} // end switch
return $itWorked;
} // end addWord
```

addWord() 函数的主要重点是基于单词方向的 switch 结构。switch 分支内的代码在一般方法上相似。

## 仔细审视东向代码

在西方语言中，从左到右书写是惯例，因此表示向东书写的 E 的代码可能是最容易理解的。我将解释该代码的工作原理，然后向你展示其他方向的不同之处。

以下是尝试向东方向写入单词的代码片段：

```php
case "E":
    //col from 0 to board width - word width
    //row from 0 to board height
    $newCol = rand(0, $boardData["width"] - 1 - strlen($theWord));
    $newRow = rand(0, $boardData["height"]-1);

    for ($i = 0; $i < strlen($theWord); $i++) {
        //new character same row, initial column + $i
        $boardLetter = $board[$newRow][$newCol + $i];
        $wordLetter = substr($theWord, $i, 1);

        //check for legal values in current space on board
        if (($boardLetter == $wordLetter) ||
            ($boardLetter == ".")) {
            $board[$newRow][$newCol + $i] = $wordLetter;
        } else {
```



```
$itWorked = FALSE;
} // end if
} // end for loop
break;
```

## 确定字符的起始值

代码一次处理一个字母遍历单词，将每个字母放在前一个字母右侧的下一个单元格中。我本可以选择任何随机单元格，并检查代码何时超出棋盘范围，但这将涉及一些复杂且笨拙的代码。

更优雅的解决方案是仔细确定适当起始单元格的范围，并在该范围内选择单元格。例如，如果我在宽度为 10 的谜题中从左到右放置单词 elephant（8 个字母），那么零和一是起始字母 “e” 唯一合法的列。（请记住，计算机通常从零开始计数。）如果我在同一个谜题中从右到左放置 elephant，那么最后两列（八和九）是字母 “e” 唯一合法的选项。一旦我认识到这一事实，我就必须想出如何对这个想法进行编码，以便它可以适用于任何大小的单词和任何大小的谜题。

> **现实世界**
> 
> 这段代码中最关键的部分是开头的注释。尽管我是一名经验相当丰富的程序员，但在开始解决任何合理复杂度的问题时，很容易感到困惑。仅仅为了提醒自己，我放置了这些注释来准确解释这段代码的参数是什么。
> 
> 在编写和调试代码的过程中，我多次参考这些注释。如果我没有给自己明确的指导，告诉我自己想要做什么，我可能会迷失到无法编写程序的地步。

我需要行和列的随机值来确定每个单词的放置位置。但是，该随机值必须基于单词长度和棋盘宽度在适当范围内。通过试错和在白板上的一些草图，我确定了 `$boardData["width"] - 1` 是游戏棋盘中最大的列，而 `strlen($theWord)` 是当前单词的字符长度。

如果我用棋盘宽度减去单词长度，就能得到从左到右放置的最大合法起始值。正是通过这种方式，我得到了这个略显吓人的公式：

```
$newCol = rand(0, $boardData["width"] - 1 - strlen($theWord));
```

这种放置方式的最小合法起始值是 0，因为当你从右到左放置且单词大小不大于谜题（已确定）时，第零列始终有效。在向东放置中，行号无关紧要，因为谜题中的任何行都是合法的——所有字母都放在同一行上。

一旦我知道单词的最大和最小合法起始位置，我就可以随机生成该起始点，因为只要不与其他单词重叠，整个单词都可以合法地放置在那里。

我使用了一个 `for` 循环，利用 `substr()` 函数一次提取一个字符。`for` 循环计数器 ($i) 用于确定子字符串的起始字符，该子字符串始终只有一个字符长。每个字符都放置在与起始字符相同的行，但列会根据单词中的位置进行偏移。重新回顾 elephant 示例：如果选择的起始位置是第 1 列，则字符 E 放在第 1 列，因为 E 在单词 elephant 中处于第 0 位置，而 1 + 0 = 1。当计数器 ($i) 达到字母 L 时，其值为 1，因此它被放在第 2 列，以此类推。

如果选择起始位置的公式和放置后续字母的计划都能正确工作，你就无法在谜题棋盘外添加字母。但是，如果之前放置的单词中的某个字符位于当前单词想要放置的单元格中，就会发生另一件不好的事情。代码会检查游戏棋盘上的当前单元格以查看其当前状态。如果单元格包含值 "-"，则它是空的，新字符可以自由地放置在那里。如果单元格包含当前单词想要放置在该单元格中的值，程序也可以继续而不中断。但是，如果单元格包含任何其他字符，循环必须退出，程序必须重置棋盘并重试。通过将 $itWorked 值设置为 FALSE 来完成此操作。

## 向其他方向打印

一旦你了解在方向为 East 时如何打印单词，你就会发现其他方向也类似。但是，我需要弄清楚每个方向的适当起始值以及每个字母应放置在哪个单元格中。表 5.2 总结了这些值。

有必要对表 5.2 作一点说明。在表中，我确定了每个方向的最小列和最大列，以及最小行和最大行。在方格纸上写一些示例是弄清楚这一点最简单的方法。每个字母的放置基于起始行和列，其中 1 代表当前字母在单词中的位置。在方向 W 中，我将单词中位置 2 的字母放在随机选择的起始行，但列为起始列减 2。这将字母从右向左打印。在方格纸上推导其他示例，以便你了解它们的工作原理。

| | E | W | S | N |
|---|---|---|---|---|
| 最小列 | 0 | 单词宽度 | 0 | 0 |
| 最大列 | 棋盘宽度 -1 - 单词宽度 | 棋盘宽度 -1 | 棋盘宽度 -1 | 棋盘宽度 -1 |
| 最小行 | 0 | 0 | 0 | 单词宽度 |
| 最大行 | 棋盘高度 -1 | 棋盘高度 -1 | 棋盘高度 -1 - 单词宽度 | 棋盘高度 -1 |
| 字母列 | start + i | start - i | start | start |
| 字母行 | start | start | start + i | start - i |

## 现实世界

这正是计算机编程对大多数人来说变得神秘莫测的地方。到目前为止，你可能一直在跟随，但放置字符这件事涉及大量数学，而你没有看到我为此苦恼。在你看来，我好像就知道正确的公式是什么。事实并非如此。我必须在不开启计算机的情况下仔细思考。我拿出了一块白板（我最喜欢的编程工具）和一些方格纸，试图弄清楚当我说 *从下到上写出字符* 时，我在数学上是什么意思。

这很难，但你可以做到。主要记住一点？关掉计算机。拿些纸，弄清楚你想让计算机做什么。然后你就可以开始编写代码了。你可能会做错（至少我是这么做的）。但如果你写下了自己的策略，你就可以将预期发生的事情与实际发生的事情进行比较，并很可能解决即使是这种有些数学性质的问题。

## 制作谜题棋盘

当 fillBoard() 函数完成调用 addWord() 来添加所有单词时，答案密钥就完成了。每个单词都已就位，任何不包含单词的单元格仍然有一个句号。主程序将当前 $board 变量复制到 $key 数组中。答案密钥现在已准备好格式化为用户可使用的形式。

然而，我没有编写一个函数来打印答案密钥和另一个函数来打印完成的谜题，而是编写了一个函数，该函数以数组为参数，并创建一个长 HTML 代码字符串，将该谜题放置在表格中。

```
function makeBoard($theBoard){
//given a board array, return an HTML table based on the array
global $boardData;
$puzzle = "";
$puzzle .= "<table>\n";
//check logic here
for ($row = 0; $row < $boardData["height"]; $row++){
$puzzle .= "<tr>\n";
for ($col = 0; $col < $boardData["width"]; $col++){
$puzzle .= " <td>$boardData[$row][$col]</td>\n";
} // end col for loop
$puzzle .= "</tr>\n";
} // end row for loop
$puzzle .= "</table>\n";
return $puzzle;
} // end printBoard;
```

函数的大部分内容涉及创建 HTML 表，该表存储在变量 $puzzle 中。每个谜题行首先构建一个 HTML <tr> 标签，并为每个表格元素创建一个 <td></td> 对。虽然我不是很喜欢使用 HTML 表进行布局，但在我看来，单词搜索谜题是表格数据的绝佳示例，因此 HTML 表在这里是一个不错的格式选择。

![](img/0491b556bd59d854a92ff3f00714cc3a_217_0.png)

PHP 有时在正确插值二维数组时会遇到问题。如果你发现数组没有被正确插值，请尝试两件事：

- 在 makeBoard() 的代码中，像我一样用花括号括起来数组引用
- 放弃插值，改用连接。例如，你可以使用以下代码构建每个单元格：

```
$puzzle .= " <td>{$theBoard[$row][$col]}</td>\n";
```

## 添加干扰字母

谜题本身可以轻松地从答案密钥中得出。一旦列表中的单词都已就位，生成谜题所需的就是将句号替换为一些其他随机字母。我称这些其他字符为干扰字母，因为它们的任务就是干扰用户。与添加单词的过程相比，这实际上相当容易。





```
function addFools(){
//add random dummy characters to board
global $board, $boardData;
for ($row = 0; $row < $boardData["height"]; $row++){
for ($col = 0; $col < $boardData["width"]; $col++){
if ($board[$row][$col] == "."){
$newLetter = rand(65, 90);
$board[$row][$col] = chr($newLetter);
} // end if
} // end col for loop
} // end row for loop
} // end addFools
```

该函数使用标准的嵌套循环遍历数组中的每个单元格。对于包含句点的每个单元格，函数会生成一个 65 到 90 之间的随机数。这些数字对应大写字母的 ASCII 数值代码。我使用 chr() 函数获取与该数字对应的字母，并将新的随机字母存储在数组中。

## 打印谜题

主程序的最后一步是将结果打印给用户。到目前为止，所有工作都在幕后完成。现在需要生成一个包含结果的 HTML 页面。printPuzzle() 函数承担此职责。printBoard() 函数已将实际谜题和答案键表格格式化为 HTML。谜题 HTML 存储在 $puzzle 变量中，答案键存储在 $keyPuzzle 中。

```
function printPuzzle(){
//print out page to user with puzzle on it

global $puzzle, $word, $keyPuzzle, $boardData;
//print puzzle itself

print <<<HERE
<h1>$boardData["name"]</h1>
$puzzle
<h3>Word List</h3>
<ul>
HERE;

//print word list
foreach ($word as $theWord){
$theWord = rtrim($theWord);
print "<li>$theWord</li>\n";
} // end foreach
print "</ul>\n";
$puzzleName = $boardData["name"];

//print form for requesting answer key.
//save answer key as session var
$_SESSION["key"] = $keyPuzzle;
$_SESSION["puzzleName"] = $puzzleName;

print <<<HERE

<form action = "wordFindKey.php"
method = "post"
id = "keyform">

<div>
<input type = "submit"
value = "show answer key" />

</div>
</form>

HERE;

} // end printPuzzle
```

该函数主要处理从程序运行期间创建的变量中打印标准 HTML。谜题的名称存储在 $boardData["name"] 中。谜题本身只是 $puzzle 变量的值。我通过 foreach 循环打印了单词列表，从 $word 数组中创建列表。

代码中最棘手的部分是处理答案键。直接在同一 HTML 页面上打印答案键很容易。事实上，我在测试程序时正是这么做的。但是，如果答案就在那里，谜题就不会那么有趣了，所以我允许用户按下按钮来获取答案键。该键仅与当前生成的谜题相关。如果将相同的单词列表再次发送到单词搜索程序，它可能会生成一个带有不同答案的不同谜题。

秘诀是将当前答案键和谜题名称存储在会话变量中，并将控制权传递给另一个程序。我创建了一个仅包含提交按钮的表单。当用户按下提交按钮时，将调用 wordFindKey，它将能够从会话变量中提取答案键并为读者打印出来。

## 打印答案键

wordFindKey 程序非常简单，因为生成答案键的所有工作都是由单词搜索程序完成的。wordFindKey 只需从会话变量中检索谜题名称和答案键并将其打印出来。由于键已格式化为表格，wordFindKey 程序无需进行任何繁重的工作。

```
<?php session_start() ?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Word Find Answer Key</title>
<link rel = "stylesheet"
type = "text/css"
href = "wordFind.css" />
</head>
<body>
<?php
//answer key for word find
//called from session variable
$puzzleName = $_SESSION["puzzleName"];
$key = $_SESSION["key"];
print <<<HERE
<h1>$puzzleName Answer key</h1>
$key
HERE;
?>
</body>
</html>
```

## 摘要

在本章中，你了解了以有意义的方式组合数据的重要性。你学习了几种更强大的数组和操作它们的工具。你学会了如何使用 foreach 循环依次查看数组的每个元素。你可以使用字符串索引生成关联数组，并使用数字和字符串索引创建二维数组。你学会了如何执行几种字符串操作技巧，包括在一个字符串中搜索另一个字符串、提取子字符串以及将字符串拆分为数组。你将所有这些技能应用到一个有趣且详细的应用程序中。你应该为自己的努力感到自豪。

## 挑战

- 1. 添加在谜题中使用对角线的功能。（提示：你只需结合我建立的公式。你不需要任何新公式。）
- 2. 制作一个更具挑战性的单词搜索游戏版本。创建一个包含单词列表中所有字母的数组，并仅使用这些字母作为干扰字母。
- 3. 在同一台计算机上为两名玩家创建一个战舰游戏。游戏打印一个网格。（预设舰队位置以使其更容易。）让用户通过复选框选择网格上的一个位置。报告他射击的结果，然后将屏幕交给第二个用户。
- 4. 编写康威的生命游戏（Conway's Life）的一个版本。该程序在网格上模拟细胞生命，遵循三条简单规则。
  - a. 恰好有三个邻居的每个细胞会变成或保持存活。
  - b. 当前存活且恰好有两个邻居的每个细胞保持存活。
  - c. 所有其他细胞都会死亡。
  - 随机生成第一个细胞，并让用户按下按钮来生成下一代。

# 使用文件

随着编程经验的增长，数据的相对重要性变得越来越明显。你最初通过简单变量来理解数据，但学习了简单和更复杂的数组如何使你的程序更加灵活和强大。然而，存储在计算机内存中的数据是短暂的，尤其是在服务器环境中。通常需要以比你迄今所学结构更持久的形式存储信息。PHP 提供了许多用于处理文本文件的强大函数。掌握这些技能后，你可以创建非常有用的程序。具体来说，你将学习如何：

- 以读取、写入和追加方式打开文件
- 使用文件句柄操作文本文件
- 将数据写入文本文件
- 从文本文件读取数据
- 将整个文件打开到数组中
- 实时修改文本数据
- 获取特定目录中所有文件的信息
- 根据文件名获取文件子集

## 预览测验机

本章的主程序是一个有趣且强大的工具，你可以以多种方式使用它。它不仅仅是一个程序，而是一套协同工作的程序系统，让你能够自动创建、管理和评分选择题测验。

## 在现实世界中

构建一个展示测验的 HTML 页面和一个仅对该测验进行评分的 PHP 程序相对容易。但是，如果你想要多个测验，投入时间和精力构建一个可以自动化测验创建和管理的系统可能是值得的。编程的真正威力不仅体现在解决一个紧迫问题时，更体现在你能够产生一种可应用于一系列相关问题的解决方案时。测验机正是这种系统的一个例子。构建它需要多花一点精力，但当你拥有一个可重用的系统时，这种努力真的会得到回报。

## 进入测验机系统

图 6.1 显示了系统的主页。用户需要密码才能参加测验，并需要管理员密码才能编辑测验。在此示例中，我将管理员密码（它是绝对的——就像在《绝对初学者指南》中一样）输入到相应的密码框中，我将要编辑蒙蒂·派森测验。

![](img/0491b556bd59d854a92ff3f00714cc3a_223_0.png)

我将测验机称为系统而非程序，因为它使用了一系列旨在协同工作的程序。

## 编辑测验

当用户输入正确密码时，将显示图 6.2 所示的屏幕。你可以在屏幕上以特殊格式看到请求的测验。

测验管理员可以编辑测验。每个测验都有一个名称、讲师电子邮件地址和密码。每个问题都存储在一行中，问题、四个可能的答案和正确答案由冒号 (:) 字符分隔。





![图 6.1](img/0491b556bd59d854a92ff3f00714cc3a_224_0.png)
**图 6.1** 用户是一名管理员，正准备编辑测验。

![图 6.2](img/0491b556bd59d854a92ff3f00714cc3a_224_1.png)
**图 6.2** 用户正在编辑测验。

## 参加测验

了解相应密码的用户可以参加系统已知的任何测验。如果用户选择参加蒙蒂·派森测验，将出现图 6.3 所示的屏幕。

![图 6.3](img/0491b556bd59d854a92ff3f00714cc3a_225_0.png)
**图 6.3** 用户正在参加蒙蒂·派森测验。如果你想成为一名严肃的 Python 程序员，可能应该租这部电影。它是文化的一部分。

## 查看结果

当用户参加测验时，用户的回答会发送到一个对测验进行评分并提供即时反馈的程序，如图 6.4 所示。

![图 6.4](img/0491b556bd59d854a92ff3f00714cc3a_225_1.png)
**图 6.4** 评分程序提供即时反馈，并将信息存储在文件中，以便管理员稍后查看。

## 查看测验日志

系统为每个测验保存一个日志文件，以便管理员可以查看每个人的得分。图 6.5 显示了人们在蒙蒂·派森测验中的表现。

![图 6.5](img/0491b556bd59d854a92ff3f00714cc3a_226_0.png)
图 6.5
日志查看器允许您查看测验回答的摘要。

虽然生成的日志看起来非常简单，但它是以一种可以轻松导入大多数成绩簿程序和电子表格的格式生成的。如果您在课堂环境中使用测验，这非常方便。

## 将文件保存到文件系统

您的 PHP 程序可以访问服务器的文件系统来存储和检索信息。

您的程序可以创建新文件、向文件添加数据以及从文件读取信息。您首先要编写一个创建文件并向其中添加数据的程序。

## 介绍 saveSonnet.php 程序

以下代码中所示的 saveSonnet.php 程序在服务器上打开一个文件，并将莎士比亚的一个十四行诗写入该文件。

![图 6.6](img/0491b556bd59d854a92ff3f00714cc3a_226_1.png)

通常我会向您展示每个程序的屏幕截图，但这并不有用，因为这个特定的程序在屏幕上不显示任何内容。接下来的几个程序读取此文件并将其显示在屏幕上。到时候您会看到它们的样子。

```php
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>SaveSonnet</title>
</head>
<body>
<?php
$sonnet76 = <<<HERE
Sonnet # 76, William Shakespeare
Why is my verse so barren of new pride,
So far from variation or quick change?
Why with the time do I not glance aside
To new-found methods, and to compounds strange?
Why write I still all one, ever the same,
And keep invention in a noted weed,
That every word doth almost tell my name,
Showing their birth, and where they did proceed?
O! know sweet love I always write of you,
And you and love are still my argument;
So all my best is dressing old words new,
Spending again what is already spent:
For as the sun is daily new and old,
So is my love still telling what is told.
HERE;
$fp = fopen("sonnet76.txt", "w");
fputs($fp, $sonnet76);
fclose($fp);
?>
</body>
</html>
```

大部分代码将莎士比亚第 76 首十四行诗的内容存储到名为 $sonnet76 的变量中。剩下的三行将变量中的数据保存到文本文件。

## 使用 fopen() 打开文件

fopen() 命令打开一个文件。请注意，您只能在 Web 服务器上创建文件——您不能直接在客户端机器上创建文件，因为您无法访问该机器的文件系统。（如果您可以，任何服务器端程序都能轻松创建病毒。）但是，作为服务器端程序员，您已经有能力在服务器上创建文件。您正在编写的程序本身就是文件。您的程序可以像您一样写入文件。

![图 6.7](img/0491b556bd59d854a92ff3f00714cc3a_228_0.png)

由您的 PHP 程序创建的文件的所有权可能更复杂一些，具体取决于您的操作系统、服务器和 PHP 配置。通常，您的程序创建的任何文件都由名为 PHP 的特殊用户或您编写程序时所在的帐户所有。在 UNIX 等操作系统中，这会产生很大影响，因为文件所有权是安全机制的重要组成部分。发现此工作原理的最佳方法是编写一个创建文件的程序，然后查看该文件的属性。

文件名是 fopen() 函数的第一个参数。此文件名可以包含目录信息，也可以是从当前文件位置开始的相对引用。

![图 6.8](img/0491b556bd59d854a92ff3f00714cc3a_228_1.png)

始终测试您的程序，尤其是当它们对文件名使用相对引用时。您的当前目录可能不是默认目录。此外，文件名基于实际文件服务器系统，而不是文件的 URL。

![图 6.9](img/0491b556bd59d854a92ff3f00714cc3a_228_2.png)

某些服务器设置为要求 fopen() 和包含文件使用完整文件名。如果您在打开文件时遇到问题，请使用文件的完整文件名，而不是对该文件的相对引用。在 Windows 系统上，这应以驱动器名称开头（例如，c:\apache\htdocs\myfile.txt）；在 UNIX 和 Linux 上，使用 pwd 命令查找文件的完整路径（例如，/home/harris/htdocs/myFile.txt）。

您可以在有权访问的服务器上的任何位置创建文件。您的文件可以位于 Web 服务器可访问的目录系统部分中。（如果您未另行指定，文件将进入 public_html 或 htdocs 目录。）不过，有时您可能不希望用户通过键入 URL 直接访问您的文件。您可以按以下方式控制对这些文件的访问：

- 将它们放在 public_html 空间之外。
- 设置权限，以便它们可以由您（以及您创建的程序）读取，但不能由任何其他人读取。

## 创建文件句柄

当您使用 fopen() 命令创建文件时，该函数返回一个称为文件句柄（有时也称为文件指针）的整数。这个特殊数字在后续命令中引用该文件。您通常不关心此句柄的实际值，但需要将其存储在变量中（我通常使用 $fp），以便您的其他文件访问命令知道要处理哪个文件。

## 检查文件访问修饰符

fopen() 命令的最后一个参数是访问修饰符。PHP 支持多种访问修饰符，用于确定您的程序如何与文件交互。表 6.1 列出了这些修饰符。文件通常以以下模式打开：读取、写入或追加。读取模式打开文件以供输入，因此您的程序可以从文件读取信息。您不能将数据写入以读取模式打开的文件。写入模式允许您打开文件以进行输出访问。如果文件不存在，PHP 会自动为您创建它。（如果文件已存在，它会被清空，新文件将取而代之。）追加模式允许您向文件写入而不破坏当前内容。当您以追加模式向文件写入时，所有新数据都会添加到文件末尾。

您可以使用文件进行随机访问，这允许文件同时用于输入和输出，但在 PHP 中通常不需要此类文件。关系数据库技术提供了更灵活且工作量少得多的相同功能。但是，其他形式的文件访问（读取、写入和输出）非常有用，因为它们提供了对文件信息的轻松访问。

| 修饰符 | 类型 | 描述 |
| :--- | :--- | :--- |
| "r" | 只读 | 程序可以从文件读取 |
| "w" | 写入 | 写入文件，如果文件已存在则覆盖 |
| "a" | 追加 | 写入文件末尾 |
| "r+" 或 "w+" | 读取和写入 | 随机访问。读取或写入文件的指定部分 |





以写入模式打开文件时要非常小心。如果打开一个已存在的文件进行写入访问，PHP 会创建一个新文件并覆盖并销毁旧文件的内容。

## 现实世界中

"r+" 和 "w+" 修饰符用于另一种文件访问形式，称为随机访问，它允许同时读写同一文件。虽然这是一个非常有用的工具，但我不会在本书中花太多时间讲解它。本章中的顺序访问方法足以解决简单的文件存储问题；本书其余部分描述的 XML 和关系数据库技术并不比随机访问模型更困难，并且提供了更强大的功能。

## 向文件写入

saveSonnet 程序以写入访问方式打开 sonnet76.txt 文件。如果当前目录中已存在一个文件，它将被销毁。$fp 变量存储文本文件的文件指针。完成此操作后，可以使用 fputs() 函数将数据实际写入文件。

你可能已经注意到一个趋势。大多数文件访问函数都以字母 f 开头：fopen()、fclose()、fputs()、fgets()、feof()。这一约定继承自 C 语言。它可以帮助你记住某个特定函数用于处理文件。当然，PHP 中以 f 开头的每条语句不一定都是文件函数（foreach 是个很好的例子），但 PHP 中大多数以 f 开头的函数名都是文件处理命令。

fputs() 函数需要两个参数。第一个是文件指针，它告诉 PHP 将数据写入到何处。第二个参数是要写入文件的文本。

## 关闭文件

fclose() 函数告诉系统，你的程序已完成对文件的操作，应该将其关闭。

驱动器系统比计算机内存慢得多，并且需要很长时间才能加速。因此，当程序遇到 fputs() 命令时，它并不总是立即将数据保存到磁盘上的文件中。相反，它将数据添加到一个特殊的内存缓冲区中，只有当缓冲区中有足够的数据或程序遇到 fclose() 命令时，才将数据写入物理磁盘。这就是为什么关闭文件很重要。如果程序在没有遇到 fclose() 语句的情况下结束，PHP 应该会自动为你关闭文件，但本应发生的事情和实际发生的事情往往是两码事。

## 从驱动器系统加载文件

你可以从文件系统中检索信息。如果使用 "r" 访问修饰符打开文件，可以从文件中读取信息。

## 介绍 loadSonnet.php 程序

如图 6.6 所示的 loadSonnet.php 程序加载由 saveSonnet.php 保存的十四行诗，并以配得上大师作品的方式显示它。

![](img/0491b556bd59d854a92ff3f00714cc3a_231_0.png)

**图 6.6**
文件已从驱动器系统加载，并使用层叠样式表（CSS）技巧进行了一些美化。

loadSonnet 程序的代码如下：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>LoadSonnet</title>
<style type = "text/css">
body{
background-color: darkred;
color: white;
font-family: "Brush Script MT", script;
font-size: 1.5em;
text-align: center;
}
</style>

</head>
<body>
<div>
<?php
$fp = fopen("sonnet76.txt", "r");

//first line is title
$line = fgets($fp);
print "<h1>$line</h1>\n";

//print rest of sonnet
while (!feof($fp)){
$line = fgets($fp);
print "$line <br />\n";
} // end while

fclose($fp);

?>
</div>
</body>
</html>
```

## 使用 CSS 美化输出

CSS 样式是改善文本外观的最佳方式。通过设置一个简单的样式表，我可以在不更改文本的情况下快速改善十四行诗的外观。请特别注意，我如何指定多种字体，以防用户系统上未安装我偏好的字体。

## 使用“r”访问修饰符

要从文件中读取，必须通过以“r”访问方式打开该文件来获取文件指针。如果文件不存在，你将得到 FALSE 结果，而不是文件指针。

你可以打开 Internet 上任何位置的文件进行读取访问。如果将 URL 作为文件名提供，可以像读取本地文件一样读取 URL。但是，不能打开 URL 文件进行输出。

我使用 fopen() 命令和“r”访问修饰符打开了 sonnet76.txt，并再次将得到的整数复制到 $fp 文件指针变量中。

## 使用 feof() 检查文件末尾

当从文件中读取数据时，你的程序通常不知道文件长度。fgets() 命令用于从文件中获取数据，一次读取文件的一行。由于在读取文件之前无法确定文件中有多少行，PHP 提供了一个名为 feof() 的特殊函数，它代表文件末尾（显然是由冗余部门命名的）。

如果文件中还有更多数据行，此函数返回 FALSE。当程序到达数据文件末尾时，它返回 TRUE。大多数读取文件数据时，你会使用一个 while 循环，只要 feof() 为假就继续。设置此循环的最简单方法是使用如下语句：

```
while (!feof($fp)){
```

feof() 函数需要一个文件指针作为其唯一参数。

## 使用 fgets() 从文件读取数据

fgets() 函数从文件中获取一行数据，将该值作为字符串返回，并将一个特殊指针移动到文件的下一行。通常，此函数在循环内部调用，直到 feof() 为 TRUE。

## 将文件读入数组

将文件加载到内存中的数组中进行处理通常很有用。你经常会发现自己需要对数组的每一行执行某些操作。PHP 提供了一些功能来简化此类操作。cartoonifier.php 程序演示了一种在不使用文件指针的情况下操作整个文件的方法。

## 介绍 cartoonifier.php 程序

如图 6.7 所示的 cartoonifier.php 程序是对高级服务器技术的一种真正严肃且重要的应用。

该程序将整个十四行诗加载到数组中，逐行处理，并通过执行查找和替换操作将其转换为一种独特的卡通方言。

![](img/0491b556bd59d854a92ff3f00714cc3a_234_0.png)

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Cartoonify</title>
</head>
<body>
<div>
<?php
$fileName = "sonnet76.txt";
$sonnet = file($fileName);
$output = "";
foreach ($sonnet as $currentLine){
$currentLine = str_replace("*", "w", $currentLine);
$currentLine = str_replace("!", "w", $currentLine);
$output .= rtrim($currentLine) . "<br />\n";
} // end foreach
$output .= "You wascally wabbit!<br />\n";

print $output;

?>
</div>
</body>
</html>
```

## 使用 file() 将文件加载到数组中

一些快捷文件处理技巧不需要你创建文件指针。你可能还记得第 1 章“探索 PHP 环境”中的 readfile() 命令。该命令只是读取文件并将其回显到输出。file() 命令类似，因为它不需要文件指针。它以输入方式打开文件并返回一个数组，每个文件行占用一个数组元素。这可以使文件操作变得容易，因为你可以使用 foreach 循环逐行处理并进行修改。

![](img/0491b556bd59d854a92ff3f00714cc3a_235_0.png)

将文件读入数组很有吸引力，因为它很简单；一旦文件在内存中，你就可以快速处理它。问题出在处理非常大的文件时。计算机内存是有限的，大文件可能会导致问题。对于较大的数据文件，尝试在循环中使用 fgets() 函数的逐行方法。

## 使用 str_replace() 修改文件内容

在 foreach 循环内部，使用 str_replace() 函数将所有出现的 "*" 和 "!" 转换为字母 "w" 很简单。生成的字符串被添加到 $output 变量中，最终将其打印到屏幕上。





## 现实世界中

这个特定的应用程序很愚蠢且毫无意义，但在文本文件中将一个字符串的所有出现替换为另一个字符串的能力在各种情况下都很有用。例如，你可以将 HTML 文档中每个左花括号（<）字符替换为 &lt; 序列。这会生成一个可以直接在浏览器中查看的源代码列表。你可以使用这种技术来制作表单信件，从文本模板中获取信息，并用从用户或另一个文件中提取的值替换它。

## 使用目录信息

使用文件系统时，你通常需要处理包含文件的目录结构。PHP 包含几个有助于目录操作的命令。

### 介绍 imageIndex.php 程序

图 6.8 中展示的 imageIndex.php 程序是一个简单的实用程序，用于生成特定目录中所有 .jpg 和 .gif 图像文件的索引。

每当用户单击缩略图时，就会显示图像的完整版本。显示图像的技术可用于从任何目录中获取选定的文件集。imageIndex.php 程序会根据特定目录中的所有图像文件自动生成缩略图页面。

```php
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>imageIndex</title>
</head>
<body>
<?php
// image index
// generates an index file containing all images in a particular directory
//point to whatever directory you wish to index.
//index will be written to this directory as imageindex.html
$dirName = "./pics";
$dp = opendir($dirName);
chdir($dirName);

//add all files in directory to $theFiles array
$currentFile = "";
while ($currentFile !== false){
    $currentFile = readdir($dp);
    $theFiles[] = $currentFile;
} // end while

//extract gif and jpg images
$imageFiles = preg_grep("/jpg|gif/", $theFiles);

$output = <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>imageindex</title>
</head>
<body>
<div>
HERE;

foreach ($imageFiles as $currentFile){
    $output .= <<<HERE
<a href = "$currentFile">
<img src = "$currentFile"
    height = "50"
    width = "50"
    alt = "$currentFile" />
</a>

HERE;
} // end foreach
$output .= <<<HERE
<div>
</body>
</html>
HERE;

//save the index to the local file system
$fp = fopen("imageIndex.html", "w");
fputs ($fp, $output);
fclose($fp);
//readFile("imageIndex.html");

print <<<HERE
<p>
<a href = "$dirName/imageIndex.html">
image index
</a>
</p>

HERE;
?>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_239_0.png)

**图 6.8**
此程序为给定目录中的所有图像创建缩略图索引。

### 使用 opendir() 创建目录句柄

当然，目录操作针对特定目录。将目录名存储在变量中以便轻松更改是明智的，因为当你将程序迁移到不同系统时，目录约定会发生变化。在 ImageIndex 程序中，我将目标目录存储在名为 $dirName 的变量中。你可以将目录存储为相对引用（在这种情况下，它相对于当前程序的目录定位）或作为绝对引用（在当前文件系统中）。

### 使用 readdir() 获取文件列表

readdir() 函数从有效的目录指针读取一个文件。每次调用 readdir() 函数时，它都会返回找到的下一个文件的名称，直到没有文件为止。当函数没有更多文件时，它将返回值 FALSE。

我发现将所有目录文件存储在数组中很有用，因此我通常像这样循环：

```php
//add all files in directory to $theFiles array
$currentFile = "";
while ($currentFile != false){
$currentFile = readdir($dp);
$theFiles[] = $currentFile;
} // end while
```

此循环会一直运行，直到 `$currentFile` 变量为 FALSE，这发生在目录中没有更多文件时。每次循环时，它都会使用 `readdir()` 函数将新值加载到 `$currentFile`，然后将 `$currentFile` 的值添加到 `$theFiles` 数组中。当我向数组赋值而不指定索引时，该项会简单地放置在下一个可用的索引值中。在 PHP 中以这种方式加载数组很容易。

特殊的 `!==` 运算符与你之前见过的比较运算符略有不同。在这里，它防止了一种非常特定的错误。用户可能在目录中有一个实际名为“false”的文件。如果是这种情况，更常见的条件 `$currentFile == “false”` 会产生奇怪的结果，因为 PHP 可能会将名为“false”的文件与实际的字面值 `false` 混淆。`!==` 运算符指定对实际对象而非值进行比较，并且在这种特殊的奇怪情况下可以正确工作。

### 使用 preg_grep() 选择特定文件

一旦特定目录中的所有文件都存储在数组中，你通常希望处理这些文件的一个子集。在这种情况下，我对图形文件感兴趣，这些文件以字符 `gif` 或 `jpg` 结尾。

名称古怪的 `preg_grep()` 函数非常适合这项任务。它借鉴了 UNIX shell 和 Perl 编程语言的一些巧妙想法。Grep（Generalized Regular Expression Parser）是 UNIX 命令的名称，用于根据模式过滤文件。`preg` 表示这种形式的 `grep` 使用 Perl 风格的正则表达式。不管名称多么有趣，该函数都非常实用。

如果你回头查看 ImageIndex.php 中的代码，你会看到这一行：

```php
$imageFiles = preg_grep('/jpg|gif/', $theFiles);
```

此代码选择所有以 `jpg` 或 `gif` 结尾的文件，并将它们复制到另一个名为 `$imageFiles` 的数组中。

### 使用基本正则表达式

虽然可以使用字符串操作函数来确定要复制到新数组的文件，但你可能希望以更详细的方式处理字符串数据。在这种情况下，我希望所有包含 `gif` 或 `jpg` 的文件。使用普通字符串操作来比较两个可能的值并不容易。此外，我不希望任何包含这两个值的文件名，而只希望以 `gif` 或 `jpg` 结尾的文件名。正则表达式是一种特殊约定，通常用于处理正好这种情况，以及更多情况。

表 6.2 总结了主要的正则表达式元素。

| 运算符 | 描述 | 示例模式 | 匹配 | 不匹配 |
| :--- | :--- | :--- | :--- | :--- |
| . | 除换行符外的任何字符 | . | e | \n |
| ^ | 字符串开头 | ^a | apple | banana |
| $ | 字符串结尾 | a$ | banana | apple |
| [字符] | 花括号中的任何字符 | [abcABC] | a | d |
| [字符范围] | 描述字符范围 | [a-zA-Z] | r | 9 |
| \d | 任何数字 | \d{3}-\d{4} | 123-4567 | the-thing |
| \b | 单词边界 | \bthe\b | the | theater |
| + | 前一个字符的一次或多次出现 | \d+ | 1234 | text |
| * | 前一个字符的零次或多次出现 | [a-zA-Z]\d* | a5 | a |
| (\d+) | 重复前一个字符那么多次 | \d{3}-\d{4} | 123-4567 | 999-99-9999 |
| \| | 或运算符 | apple\|banana | apple, banana | peach |
| (模式段) | 将结果存储在模式内存中并以数字代码返回 | (.+).*\/$ | gig, blah (任何以相同字母开头和结尾的单词) | |

为了说明，我来解释 "/jpg$|gif$/" 表达式的工作原理。该表达式匹配以 jpg 或 gif 结尾的任何字符串。

- 斜杠通常标记正则表达式的开头和结尾。表达式的第一个和最后一个字符就是这些斜杠。
- 管道符 (|) 字符表示或，因此我正在查找 jpg 或 gif。
- 美元符号 ($) 在正则表达式的上下文中表示字符串的结尾，因此 jpg$ 仅在 jpg 位于字符串末尾时才匹配值 jpg。
- 请注意，这里区分大小写，因此 JPG 不会被匹配。

正则表达式非常强大，尽管有点晦涩。除了 preg_grep，PHP 还支持许多使用正则表达式的特殊函数。在在线帮助中查找“正则表达式函数—Perl 兼容”，以获取这些函数的列表以及有关正则表达式在 PHP 中工作原理的详细信息。如果你发现正则表达式令人困惑，通常可以找到一个（或两个）字符串操作函数来完成相同的一般工作。

### 存储输出

一旦 $imageFiles 数组完成，程序将使用数据来构建所有图像的 HTML 索引，并将该数据存储到文件中。由于你已经有一段时间没有看到该代码了，我在此复制了一段：

```php
foreach ($imageFiles as $currentFile){
    $output .= <<<HERE
    <a href = "$currentFile">
    <img src = "$currentFile"
        height = "50"
        width = "50"
        alt = "$currentFile" />
    </a>

    HERE;
} // end foreach

$output .= <<<HERE
</div>
</body>
</html>
```



```php
//save the index to the local file system
$fp = fopen("imageIndex.html", "w");
fputs ($fp, $output);
fclose($fp);
//readfile("imageIndex.html");
```

```php
print <<<HERE
<p>
<a href = "$dirName/imageIndex.html">
image index
</a>
</p>
HERE;
```

我使用 foreach 循环遍历 $imageFiles 数组的每个元素。我将生成每个图片缩略图的 HTML 添加到名为 $output 的变量中。最后，我在当前目录中打开名为 imageIndex.html 的文件用于写入，将 $output 的值写入文件，并关闭文件句柄。最后，我向文件添加一个链接。

你可能会想使用 readFile() 命令立即查看文件内容。我也是这么想的。但这可能无法正确工作，因为网页浏览器假设 imageList.php 目录是当前目录。在程序中，我切换到了本地文件系统中的另一个目录，但网页浏览器无法得知这一点。当我使用 readFile() 时，HTML 中充满了失效链接，因为 HTML 页面中的所有相对链接都指向另一个目录中的文件。当我改为向页面添加链接时，网页浏览器本身可以找到所有图片，因为 HTML 文件和图片都在同一个目录中。

## 使用格式化文本

文本文件易于处理，但结构极其松散。有时你可能希望对文本文件施加一些格式以便处理数据。在接下来的几章中，你将学习一些更正式的数据管理技能，但通过一些简单的技巧，你可以用纯文本文件完成很多工作。

## 介绍 mailMerge.php 程序

为了说明如何使用文本文件进行基本数据存储，我创建了一个简单的邮件合并程序。结果如图 6.9 所示。

你可以看到，同一封信被反复使用，每次都有不同的姓名和电子邮件地址。姓名和电子邮件信息是从文件中提取的。

![](img/0491b556bd59d854a92ff3f00714cc3a_244_0.png)

**图 6.9**
该程序从简单的数据文件创建表单信件。

## 确定数据格式

该程序的数据文件（如图 6.10 所示）只是一个在记事本中创建的文件。每一行包含一个姓名和一个电子邮件地址，两者之间用制表符分隔。

![](img/0491b556bd59d854a92ff3f00714cc3a_244_1.png)

这种特定格式（每行一条记录，字段之间用制表符分隔）称为制表符分隔文件。因为你可以轻松在文本编辑器、电子表格或任何其他类型的程序中创建制表符分隔文件，所以这类文件很受欢迎。使用另一个字符作为分隔符通常也很简单。电子表格程序通常以逗号分隔格式（CSV，即逗号分隔值）保存，但字符串数据在这种格式中效果不佳，因为它可能已经包含嵌入的逗号。

![](img/0491b556bd59d854a92ff3f00714cc3a_245_0.png)

图 6.10 数据存储在简单的文本文件中。

## 检查 mailMerge.php 代码

mailMerge.php 程序的基本策略非常简单。看看代码，你可能会惊讶于它有多简单：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Mailing List</title>
</head>
<body>
<?php
//Simple Mail merge
//presumes tab-delimited file called maillist.dat
$theData = file("maillist.dat");
foreach($theData as $line){
$line = rtrim($line);
print "<h3>$line</h3>\n";
list($name, $email) = split("\t", $line);
print "<p>Name: $name</p>\n";

$message = <<<HERE

TO: $email:
Dear $name:

Thanks for being a part of the spam aficionado forum. You asked to
be notified whenever a new recipe was posted. Be sure to check our web
site for the delicious 'spam flambe with white sauce and cherries' recipe.

Sincerely,

Sam Spam,
Host of Spam Aficionados.

HERE;

print "<pre>$message</pre>\n";

} // end foreach

?>
</body>
</html>
```

## 使用 file() 命令加载数据

第一步是将数据加载到表单中。我没有使用文件指针技术，而是使用了一个特殊的快捷方式。file() 命令接受一个文件名，并自动将该文件加载到数组中。文件的每一行都成为数组的一个元素。当你的文本文件包含数据时，这尤其有用，因为我的数据文件中的每一行都代表一个人的数据。

file() 命令非常简单，你可能会想一直使用它。该命令将整个文件加载到内存中，因此你应该只在相对较小的文件上使用它。当你使用 fgets() 技术时，每次只需要将文件的一行加载到内存中，因此 fgets() 方法可以有效地用于任何大小的文件而不影响性能。在非常大的文件上使用 file() 可能会非常缓慢，并可能导致服务器崩溃。

你可能还记得第 5 章“更好的数组和字符串处理”中的 split() 函数。该函数基于某个分隔符分隔字符串元素。我们在 foreach 循环中使用 split() 函数将每一行拆分为其组成值。在这个程序中，我使用制表符（\t）作为分隔符。

然而，在这种情况下，我确实不想要一个数组。相反，我希望将行中的第一个值读入 $name 变量，并将第二个值存储在 $email 变量中。list() 函数允许你获取一个数组并将其内容分配给标量（非数组）变量。在这种情况下，我根本没有将 split() 函数的结果存储在数组中，而是立即将内容列入适当的标量变量。一旦数据进入变量，你就可以轻松地将其插入到邮件合并消息中。

这个程序的下一个明显步骤是自动将每条消息作为电子邮件发送。PHP 提供了一个名为 mail() 的函数，使添加此功能变得非常容易。但是，该函数取决于服务器的设置，并且在每个服务器上的可靠性不尽相同。

另外，通过程序发送电子邮件既有好的理由，也不太好的理由。当人们请求时向他们发送电子邮件，或在某些事情发生时让程序向你发送电子邮件，这是完全合法的。例如，我自己的更安全版本的测试程序会在条件表明可能存在作弊行为时发送一封电子邮件。向人们发送未经请求的电子邮件的程序是粗鲁的，并会对你的网站造成不良印象。

## 创建 QuizMachine.php 程序

本章开头的测验工具是一套设计为协同工作的完整程序系统——在这里是五个不同的程序。每个测验存储在两个单独的文件中，这些文件由程序自动生成。图 6.11 说明了各个程序如何配合使用。

![](img/0491b556bd59d854a92ff3f00714cc3a_248_0.png)

图 6.11
此图说明了用户在 Quiz Machine 系统中的移动情况。

QuizMachine.php 程序是测试管理员和测验参加者进入系统的入口。该程序基本上由三个表单组成，允许访问程序的其他部分。为了确保最低限度的安全性，系统中的所有其他程序都需要密码访问。

QuizMachine.php 程序主要作为通往系统其他部分的网关。如果用户具有管理员访问权限（由密码确定），他可以选择一个考试并调用 editQuiz.php 页面。该页面加载测验的实际主文件（如果已存在）或设置一个原型测验，并将测验数据作为简单编辑器放置在网页中。editQuiz 程序调用 writeQuiz.php 程序，该程序获取 editQuiz 表单的结果并将其写入主测试文件和 HTML 页面。

如果用户想参加测验，系统将转到 takeQuiz.php 页面，该页面检查用户的密码并在授权后显示测验。当用户表示完成时，gradeQuiz.php 程序对测验进行评分并将结果存储在文本文件中。

最后，管理员可以通过从 quizMachine 页面指定一个测验来查看任何测验产生的日志文件。showLog.php 程序显示相应的日志文件。

## 构建 QuizMachine.php 控制页面

测验系统的核心是 QuizMachine.php 页面。用户只能直接进入此页面。所有其他部分都是从此页面或其调用的页面之一调用的。此页面充当控制面板。它由三个部分组成，分别对应系统可以完成的三项主要工作：编写或编辑测验、参加测验以及分析测验结果。在这三种情况下，用户都有特定的测验在心，因此控制面板会在每个部分自动提供适当文件列表。此外，每项任务都需要密码。





QuizMachine.php 程序的主要部分只是设置打开的 HTML 并调用一系列函数，这些函数完成所有实际工作：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>
<h1>Quiz Machine</h1>
<?php
getFiles();
showTest();
showEdit();
showLog();
```

程序首先调用 getFiles()。该函数检查一个目录并获取该目录中的文件列表。这个文件名列表在其他函数中使用。接下来的三个函数生成 HTML 表单。每个表单都包含一个从文件列表动态生成的选择列表。每个表单对应的按钮将表单提交到相应的 PHP 页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_249_0.png)

为参加测试的人制作此主页面的另一个版本。在新页面上，你甚至不显示管理选项。制作这样的页面非常简单。只需将 QuizMachine.php 程序复制到另一个文件，并删除对 showEdit() 和 showLog() 函数的调用。

## 获取文件列表

由于 QuizMachine 程序中的大部分代码都使用文件列表，因此下面所示的 getFiles() 函数负责这项重要任务。

```
function getFiles(){
//get list of all files for use in other routines

global $dirPtr, $theFiles;

chdir(".");
$dirPtr = opendir(".");
$currentFile = readdir($dirPtr);
while ($currentFile !== false){
$theFiles[] = $currentFile;
$currentFile = readdir($dirPtr);
} // end while

} // end getFiles
```

该函数首先更改文件系统，使其指向当前目录；然后程序为该目录设置一个指针变量。

![](img/0491b556bd59d854a92ff3f00714cc3a_250_0.png)

存放 PHP 程序的目录对任何人都是可见的。你可能不希望你的测试文件如此显眼。为了简化此示例，我将所有测试文件都放在与程序相同的目录中，但你可以（并且可能应该）将数据文件放在不同的目录中。你可以将所有数据文件存储在目录中网页无法访问的部分（例如，远离 public_html 结构），这样人们就无法通过浏览查看答案密钥。如果这样做，请更改系统中每个目录引用。

我创建了一个名为 theFiles 的数组，用于保存目录中的每个文件名。theFiles 变量是全局的，因此它与程序以及声明对其引用的其他函数共享。

## 显示“参加测试”列表

大多数用户不创建或编辑测验。相反，他们参加测验。要参加测试，用户必须选择一个测试并输入与之关联的密码。为了简化选择测试，showTest() 函数会获取测验目录中的所有 HTML 文件，并将它们放入选择列表中。密码放在普通密码字段中。showTest() 中的代码创建一个表单，在提交时调用 takeQuiz.php 程序：

```php
function showTest(){
//print a list of tests for user to take

global $theFiles;

//select only quiz html files
$testFiles = preg_grep("/mas/", $theFiles);

//generate the select box first
$selQuiz = " <select name = \"takeFile\">\n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$selQuiz .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
}
// end foreach
$selQuiz .= " </select>\n";

print <<<HERE
<form action = "takeQuiz.php"
method = "post">

<fieldset>
<h3>Take a quiz</h3>
<label>quiz password</label>
<input type = "password"
name = "password" />

<label>quiz</label>
$selQuiz

<button type = "submit">
Take quiz
</button>
</fieldset>
</form>
HERE;
} // end showTest
```

虽然代码很长，但几乎全部是纯 HTML。PHP 部分选择 HTML 文件并将它们放入选择组中。此代码片段使用 preg_grep() 选择以 .mas 结尾的文件名，并为该文件创建一个 option 标记。

请注意，我删除了文件名中的 .mas 部分，因为我不需要它。这会使即将出现在 takeQuiz 程序中的一些代码变得复杂。

## 显示编辑列表

showEdit() 函数的工作方式与 showTest() 非常相似，列出系统的主文件。它通常会返回与 editFiles() 列表相同的列表，但我单独完成了工作，因为我希望能够独立使用这三个函数。

```php
function showEdit(){
// let user select a master file to edit

global $theFiles;
//get only quiz master files
$testFiles = preg_grep("/mas$/", $theFiles);

//generate the select box first
$selEdit = " <select name = \"editFile\"> \n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$selEdit .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
} // end foreach
// add a 'new quiz' option
$selEdit .= <<<HERE
<option value = "new">
new quiz
</option>

HERE;

$selEdit .= " </select> \n";

//edit a quiz
print <<<HERE
<form action = "editQuiz.php"
    method = "post">

<fieldset>
<h3>Edit a quiz</h3>
<label>admin password</label>
<input type = "password"
    name = "password"
    value = "absolute"/>

<label>quiz</label>
$selEdit

<button type = "submit">
Edit quiz
</button>
</fieldset>
</form>
HERE;

} // end showEdit
```

showEdit() 函数与 showTest() 类似，但表单指向 editQuiz.php 程序，文件列表基于以 .mas 结尾的文件。

还有一个微妙但重要的区别：查看 select 元素的代码，你会看到一个新测验选项。如果用户选择此选项，editQuiz() 函数不会尝试将测验文件加载到内存中，而是设置一个新测验。

我出于测试目的，将密码预加载到各个密码字段中。这使得测试程序变得很容易，因为你不需要每次想要测试代码时都输入密码。当然，在将代码发布给公众之前，你会想要删除密码，否则每个运行你程序的人都将拥有管理员访问权限。

## 显示日志列表

最后一部分是为测验管理员准备的。它允许具有管理员访问权限的用户查看任何系统测验的日志。此日志显示谁参加了测试、在哪里和何时参加的，以及她的得分。当用户单击与此页面部分关联的提交按钮时，showLog.php 程序将接管。

```php
function showLog(){
//Let user choose from a list of log files
global $theFiles;
$testFiles = preg_grep("/^log\$/", $theFiles);

//generate the select box first
$sellog = " <select name = \"logFile\"> \n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$sellog .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
} // end foreach
$sellog .= " </select> \n";

//edit a quiz
print <<<HERE
<form action = "showLog.php"
method = "post">

<fieldset>
<h3>View a quiz log</h3>
<label>admin password</label>
<input type = "password"
name = "password"
value = "absolute" />
<label>quiz</label>
$sellog
<button type = "submit">
View log
</button>
</fieldset>
</form>
HERE;
} // end showLog
```

我决定所有 .log 文件都以 .log 结尾，这样程序可以轻松获取日志文件列表并将其放入选择组中。请注意，日志文件列表与主文件列表不完全相同，因为只有当有人参加过测试时才会有日志文件。

## 编辑测试

为了简单起见，我决定采用一种非常简单的测试格式。测试文件的前三行包含测试名称、讲师的电子邮件地址和测试密码。测试数据本身紧随其后。每个问题占一行（尽管可以自由换行——一行由回车字符定义。问题（一个问题，后跟四个可能的答案和正确答案。冒号分隔每个元素。

> **现实世界中**
> 
> 你觉得问题格式规则太多了吗？我同意。这是存储数据的顺序文件访问格式化技术的局限性。在第 8-12 章中，你将学习不那么挑剔的方法。然而，这是一种相对容易的数据存储方式，因此我编写了程序，尽可能实际地辅助该过程。你通常希望编写程序，让用户永远不需要知道底层数据结构。更好的解决方案是创建一个表单，自动将数据存储在正确的结构中，但这可以留作章末练习。





editQuiz.php 程序协助用户创建和编辑测验。这是一个简单的程序，因为真正的工作发生在用户编辑并按下提交按钮之后。

## 获取现有测试数据

editQuiz 程序的首要任务是确定用户请求的是哪个测验。请记住，值 new 表示用户想要构建一个新测试；该值会受到特殊处理。任何其他值都是测试文件名的基础，因此我打开相应的主文件并将其值加载到相应的表单元素中：

```php
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>
<h1>Edit a Quiz</h1>
<?php
//retrieve variables from form
$password = filter_input(INPUT_POST, "password");
$editFile = filter_input(INPUT_POST, "editFile");
if ($password != "absolute"){
print <<<HERE
<p class = "error">
Incorrect Password.<br />
You must have a password in order to edit this quiz.
</p>
</body>
</html>
HERE;
} else {
//check to see if user has chosen a form to edit
if ($editFile == "new") {
//if it's a new file, put in some dummy values
$quizName = "sample test";
$quizEmail = "root@localhost";
$quizData = "q:a:b:c:d:correct";
$quizPwd = "password";
} else {
//open up the file and get the data from it
$editFile = ".mas";
$fp = fopen($editFile, "r");
$quizName = fgets($fp);
$quizEmail = fgets($fp);
$quizPwd = fgets($fp);
$quizData = "";
while (!feof($fp)) {
$quizData .= fgets($fp);
} // end while
} // end 'new form' if
}
```

我决定将值 absolute（来自本书系列的名称）编码为管理密码。每个测试都有自己的密码，管理功能（例如编辑测验）也有自己的密码。如果密码字段的值除了我选择的密码之外还有其他值，程序会指示问题并拒绝继续。

![](img/0491b556bd59d854a92ff3f00714cc3a_257_0.png)

管理密码可以阻止普通窥探者进入您的系统，但它远非绝对安全。此系统不适用于必须绝对保障测试安全的场景。

![](img/0491b556bd59d854a92ff3f00714cc3a_257_1.png)

您可能会疑惑，既然进入此表单已经需要密码，为什么测验还需要一个密码字段。测验系统有多个安全级别。任何人都可以访问 quizBuilder.php 页面。但是，要转到其他页面之一，用户必须拥有正确类型的密码。只有管理员才应访问 editPage 和 showLog 程序，因此这些程序需要特殊的管理密码访问权限。每个测验也有一个关联的密码。测验主文件存储密码，以便您可以为每个测验关联不同的密码。这样一来，获准参加一个测试的用户就不会参加其他测试（从而混淆您的日志文件）。

## 打印表单

一旦变量加载了适当的值，打印 HTML 表单并让用户编辑测验就很简单了。该表单几乎全是纯 HTML，测验变量被插入到相应的位置：

```php
print <<<HERE

<form action = "writeQuiz.php"
     method = "post">

<fieldset>
<label>Quiz Name</label>
<input type = "text"
       name = "quizName"
       value = "$quizName" />

<label>Instructor Email</label>
<input type = "text"
       name = "quizEmail"
       value = "$quizEmail" />

<label>Password</label>
<input type = "text"
       name = "quizPwd"
       value = "$quizPwd" />

<textarea name = "quizData"
         rows = "20"
         cols = "60">
$quizData</textarea>

<button type = "submit">
save quiz
</button>
</fieldset>
</form>
HERE;
) // end if
?>
</body>
</html>
```

## 编写测试

管理员已完成测验文件的编辑。接下来怎么办？该测验文件必须存储到文件系统，并为测验生成 HTML 页面。writeQuiz.php 程序执行这些任务。

## 设置主逻辑

创建两个文件是您的首要任务。测验名称可以作为文件名的基础，但许多文件系统无法处理文件名中的空格。我使用 str_replace() 函数将 $quizName 中的所有空格替换为下划线字符 (_)。然后，我创建一个以 .mas 结尾的文件名作为主文件，以及另一个以 .html 结尾的文件名作为实际测验。

要创建 HTML 文件，我以写入模式打开它。然后，我使用 buildHTML() 函数（稍后描述）来构建 HTML 代码，将该代码写入 HTML 文件并关闭文件。主文件的构建方式基本相同，只不过它调用 buildMas() 函数来为文件创建适当的文本。

```php
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Write Quiz</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>

<?php
//given a quiz file from editQuiz,
//generates a master file and an HTML file for the quiz

//load variables from form
$quizName = filter_input(INPUT_POST, "quizName");
$quizEmail = filter_input(INPUT_POST, "quizEmail");
$quizPwd = filter_input(INPUT_POST, "quizPwd");
$quizData = filter_input(INPUT_POST, "quizData");

//open the output file
$fileBase = str_replace(".", "_", $quizName);
$htmlFile = $fileBase . ".html";
$masFile = $fileBase . ".mas";

$htfp = fopen($htmlFile, "w");
$htData = buildHTML();
fputs($htfp, $htData);
fclose($htfp);

$msfp = fopen($masFile, "w");
$msData = buildMas();
fputs($msfp, $msData);
print <<<HERE
<pre>
$msData
</pre>
HERE;

fclose($msfp);
```

为确保一切正常，我在页面末尾添加了一个检查，用于打印主文件的实际内容。此程序的输出让管理员可以看到测试是否正常工作。管理员可以从该页面参加测试并将其提交给评分程序。如果出现问题，在页面上查看 .mas 文件的实际内容非常方便。

## 构建主文件

主文件例程非常简单：

```php
function buildMas(){
//builds the master file
global $quizName, $quizEmail, $quizPwd, $quizData;
$msData = $quizName . "\n";
$msData .= $quizEmail . "\n";
$msData .= $quizPwd . "\n";
$msData .= $quizData;
return $msData;
} // end buildMas
```

关键在于记住文件结构规则，以便任何读取此文件的程序都不会混淆。元素的顺序如下：

- 测验名称
- 换行符
- $quizEmail 变量
- $quizPwd 变量
- 所有 $quizData（通常为多行）

请注意，该函数并不实际将数据存储到文件中，而是将其返回给主程序。这样，我就可以将数据同时写入文件和页面。

## 构建 HTML 文件

创建 HTML 的函数稍微复杂一些，但仍可处理。基本策略如下：构建一个包含所有问题的 HTML 表单。对于主文件的每一行，构建一个单选按钮组。将问题和所有可能的答案放在一组嵌套的 <ol> 元素中。页面末尾应有一个提交按钮。当用户单击提交按钮时，系统会调用 gradeQuiz.php 页面，该页面会评估用户的回答。

```php
function buildHTML(){
global $quizName, $quizData;
$htData = <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
```



```
<head>
<title>$quizName</title>
<style type = "text/css">
ol ol {
border-bottom: 1px solid black;
}

ol ol li {
list-style-type: upperAlpha;
}
</style>
</head>
<body>

HERE;

//get the quiz data
$problems = split("\n", $quizData);
$htData .= <<<HERE

<h1>$quizName</h1>

<form action = "gradeQuiz.php"
method = "post">
<fieldset>
<label>Name</label>
<input type = "text"
name = "student" />

<ol>

HERE;
$questionNumber = 1;

foreach ($problems as $currentProblem){
list($question, $answerA, $answerB, $answerC, $answerD, $correct) =
explode("::", $currentProblem);
$htData .= <<<HERE
```

```
<li>
$question
<ol>
<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "A" />
$answerA
</li>

<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "B" />
$answerB
</li>

<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "C" />
$answerC
</li>

<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "D" />
$answerD
</li>
</ol>
</li>

HERE;
$questionNumber++;
```

```
} // end foreach
$htData .= <<<HERE
</ol>

<input type = "hidden"
       name = "quizName"
       value = "$quizName" />

<input type = "submit"
       value = "submit quiz" />

</fieldset>
</form>
</body>
</html>
```

```
HERE;

//print $htData;
return $htData;
} // end buildHTML
```

此函数所需的大部分关键信息都存储在 $quizData 中。$quizData 的每一行存储一个问题，因此我使用 split() 函数将 $quizData 分解为名为 $problems 的数组。foreach 循环逐个处理每个问题。每个问题包含一系列值，通过 split() 和 list() 的组合将其分解为一系列标量变量。

在 foreach 循环中，我还添加了打印当前问题信息所需的 HTML 代码。请仔细查看单选按钮的代码。根据你的 HTML 经验，作为一组工作的单选按钮应当都具有相同的名称。我通过将它们都命名为 quest[$questionNumber] 来实现这一点。$questionNumber 变量包含当前问题编号，该值在写入 HTML 代码之前被插入。问题编号 1 有四个名为 quest[1] 的不同单选按钮。gradeQuiz 程序将其视为名为 $quest 的数组。请记住，单选按钮的工作原理是仅发送当前选定的组中按钮关联的值，因此你会得到一个名为 $quest 的数组，每个问题一个值。每个值都是用户指示的响应。

在 HTML 末尾，我添加了测验名称（作为隐藏字段）和提交按钮。

## 参加测验

完成所有这些工作的目的是拥有一组用户可以参加的测验，因此有一个程序来展示测验是件好事。实际上，由于测验保存为 HTML 页面，你可以简单地提供一个测验链接就万事大吉了，但我想要更多的安全性。我想要能够将我的测验文件存储在正常的 public_html 文件空间之外，并具有基本的密码保护，以便在测验准备好之前人们不会参加测验。（在准备好让人们参加测验之前，我不会发布密码。）此外，我可以通过简单更改密码来轻松“关闭”测验。

takeQuiz 页面的唯一真正工作是检查用户密码与指定测试的密码是否匹配，并相应地允许访问测验。

```php
<?php
//takeQuiz.php
//given a quiz file, prints out that quiz
//no doctype, because that's embedded in HTML

//get password and filebase from form
$stakeFile = filter_input(INPUT_POST, "takeFile");
$password = filter_input(INPUT_POST, "password");

//get the password from the file
$masterFile = $stakeFile . ".mas";
$fp = fopen($masterFile, "r");
//the password is the third line, so get the first two lines, but ignore them
$dummy = fgets($fp);
$dummy = fgets($fp);
$magicWord = fgets($fp);
$magicWord = rtrim($magicWord);
fclose($fp);

if ($password == $magicWord){
    $htmlFile = $stakeFile . ".html";
    //print out the page if the user got the password right
    readFile($htmlFile);
} else {
    print <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

```
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet"
      type = "text/css"
      href = "quiz.css" />
</head>
<body>
<p class = "error">
Incorrect Password.<br />
You must have a password in order to take this quiz.
</p>
</body>
</html>
```

```
HERE;
} // end if
?>
```

与测试关联的密码存储在测试文件中，因此一旦我知道用户想要参加哪个测试，我就可以打开该文件并提取密码。密码存储在文件的第三行。对于顺序访问文件，访问它的唯一方法是将前两行加载到一个名为 $dummy 的虚拟变量中，然后将密码加载到名为 $magicWord 的变量中。如果用户指示的密码与 $magicWord 匹配，我使用 readFile() 函数将测验 HTML 页面的内容发送到浏览器。否则，我发送一条指示密码不正确的消息。

![](img/0491b556bd59d854a92ff3f00714cc3a_266_0.png)

这是一个设置更多安全性的绝佳位置。在该系统的生产版本中，我会记录每次访问的日志文件，因此我知道是否有人在一秒钟内从同一台机器上尝试访问我的系统 1,000 次（这是某种自动化攻击的确切迹象）或其他恶意行为。我还可以检查，稍后提交页面时，它是否来自最初请求文件的同一台计算机。我还可以检查请求和提交时间，以拒绝超出我设定的时间限制的测验。

## 评分测验

这种系统的一个优势是能够为用户提供即时反馈。一旦用户单击提交按钮，gradeQuiz.php 程序就会自动评分测验，并为管理员存储结果日志。

### 打开文件

gradeQuiz 程序（与该系统中的所有程序一样）依赖文件来完成所有重要工作。在此情况下，该程序使用主文件获取测验的答案键，并写入日志文件。

```php
<?php
//retrieve data from form
$student = filter_input(INPUT_POST, "student");
$QuizName = filter_input(INPUT_POST, "quizName");
$quest = $_REQUEST["quest"];

print <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Grade for $quizName, $student</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>

<h1>Grade for $quizName, $student</h1>
HERE;
//open up the correct master file for reading
$fileBase = str_replace(" ", "_", $quizName);
$masFile = $fileBase . ".mas";
$msfp = fopen($masFile, "r");
```

```
$logFile = $fileBase . ".log";

//the first three lines are name, instructor's email, and password
$quizName = fgets($msfp);
$quizEmail = fgets($msfp);
$quizPwd = fgets($msfp);
```

主文件以只读方式打开。前三行不重要，但我必须读取它们才能访问测验数据。

### 创建答案键

我首先从主文件生成答案键，遍历文件中的每个问题并提取其中的所有普通变量（尽管我只关心 $correct 变量）。然后我将 $correct 值存储在名为 $key 的数组中。循环结束时，$key 数组包含每个测验问题的正确答案。

```
//step through the questions building an answer key
$numCorrect = 0;
$questionNumber = 1;
while (!feof($msfp)){
    $currentProblem = fgets($msfp);

list($question, $answerA, $answerB, $answerC, $answerD, $correct) =
    split(":", $currentProblem);
$key[$questionNumber] = $correct;
$questionNumber++;
} // end while
fclose($msfp);
```

### 检查用户的响应

用户的响应来自 HTML 表单，形式为名为 $quest 的数组。正确答案在名为 $key 的数组中。要评分测试，我同时遍历这两个数组，将用户的响应与正确答案进行比较。每当这些值相同时，用户就答对了一个问题。当值不同时，或者测试本身存在问题时，用户答错了；不要排除这种可能性。不幸的是，对此你无能为力，因为测试作者负责确保测试正确。不过，你可以通过提供一个更好的编辑器来改善这种情况，该编辑器可以确保测试格式正确，并且每个问题都有已注册的答案。





```
//Check each answer from user
for ($questionNumber = 1; $questionNumber <= count($quest); $questionNumber++) {
    $guess = $quest[$questionNumber];
    $correct = $key[$questionNumber];
    $correct = rtrim($correct);
    //print "$questionNumber, Guess = $guess, Correct = $correct.<br>\n";
    if ($guess == $correct) {
        //user got it right
        $numCorrect++;
        print "<p>problem # $questionNumber was correct</p> \n";
    } else {
        print <<<HERE
<p style = "color: red">
problem # $questionNumber was incorrect
</p>
HERE;
    } // end if
} // end for
```

我会提供一定的反馈，告知题目是否正确，但我决定不显示正确答案。你可以根据使用测验程序的方式，向用户提供更多或更少的信息。

## 将结果报告到屏幕和日志文件

After checking each answer, the program reports the results to the user as a raw score and a percentage. The program also opens a log file for append access and adds the current data to it. Append access is just like write access, but rather than overwriting an existing file, it adds any new data to the end of it.

```
$percentage = ($numCorrect /count($quest)) * 100;

print <<<HERE
<p>
you got $numCorrect right
for $percentage percent
</p>
HERE;
```

```
date_default_timezone_set("AMERICA/INDIANA/INDIANAPOLIS");
$today = date("F j, Y, g:i a");

//print "Date: $today<br>\n";
$location = getenv("REMOTE_ADDR");
//print "Location: $location<br>\n";

//add results to log file
$lgfp = fopen($logFile, "a");
$logLine = $student . "\t";
$logLine .= $today . "\t";
$logLine .= $location . "\t";
$logLine .= $numCorrect . "\t";
$logLine .= $percentage . "\n";

fputs($lgfp, $logLine);
fclose($lgfp);
```

```
?>
</body>
</html>
```

我向日志文件中添加了一些对测试管理员可能有用的元素。当然，我添加了学生姓名和当前日期。我还添加了一个位置变量，它使用 $REMOTE_ADDR 环境变量来指示用户提交考试时所在的机器。这很有用，因为它可以提醒你某些类型的黑客行为。（例如，有人在同一台机器上多次参加同一测验，但使用不同的姓名。）

我也指示了当前时间。在 PHP 6 中，时间操作比早期版本稍微复杂一些，但非常强大。

```
date_default_timezone_set("AMERICA/INDIANA/INDIANAPOLIS");
$today = date("F j, Y, g:i a");
```

The grade quiz program adds the number correct and the percentage to the log file as well, then closes the file.

Notice that the data in the log file is delimited with tab characters. This is done so an analysis program could easily work with the file using the split command. Also, most spreadsheet programs can read a tab-delimited file, so the log file is easily imported into a spreadsheet for further analysis.

In PHP 6, all times are related to specific time zones, so whenever you work with time information, be sure to set the time zone of your web server. The date() function requires a special formatting string. The particular format I'm using specifies a full text date (F) containing the day of the month with no leading zeros (j), the year in four digits (Y), a comma, the hour in a 12-hour format (g), the minutes (i), and an AM/PM indicator (a).

If you are interested in some other format, check the PHP date format documentation for a dizzying array of options.

You can really improve the logging functionality if you want to do some in-depth test analysis. For example, store each user's response to each question in the quiz. This gives you a database of performance on every question, so you could easily determine which questions are causing difficulty.

## 查看日志

The showlog.php program is actually very similar to the takeQuiz program. It checks the password to ensure the user has administrator access, then opens the log using the file() function. It prints the file results inside a <pre>/</pre> pair, so the tab characters are preserved.

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>
<?php
//showlog.php
//shows a log file
//requires admin password
$password = filter_input(INPUT_POST, "password");
$logFile = filter_input(INPUT_POST, "logFile");
$logFile = ".log";
if ($password == "absolute"){
$lines = file($logFile);
print "<pre>\n";
foreach ($lines as $theline){
print $theline;
} // end foreach
print "</pre>\n";
} else {
print <<<HERE
<p class = "error">
Incorrect Password.<br />
You must have a password in order to view this log.
</p>
HERE;
} // end if
?>
</body>
</html>
```

Improve this program by writing the data into an HTML table. However, not all spreadsheets can easily work with HTML table data, so I prefer the tab format. It isn't difficult to add data analysis to the log viewer, including mean scores, standard deviation, and suggested curve values.

## 总结

This chapter explored the use of sequential files as a data storage and retrieval mechanism. You learned how to open files in read, write, and append modes and you know how file pointers refer to a file. You wrote data to a file and loaded data from a file with appropriate functions. You learned how to load an entire file into an array. You can examine a directory and determine which files are in the directory. You learned how to use basic regular expressions in the preg_grep() function to display a subset of files in the directory. Finally, you put all this together in a multi-program system that allows multiple levels of access to an interesting data set. You should be proud.

## 挑战

- 1. Improve the quiz program in one of the ways I suggested throughout the chapter: Add the ability to e-mail test results, put in test score analysis, improve the quiz editing page, or try some improvement of your own design.
- 2. Some of the values in this system should be shared among the different programs (the root directory and administrative password come to mind). Store these values in a configuration file, and modify the quiz programs to read the data from this file when needed.
- 3. Create a source code viewer. Given a filename, the program should read the file into memory and convert each instance of < into the HTML attribute &lt;. Save this new file to another name, so you can show your source code to others.
- 4. Create a simple guest book. Let the user enter information into a form, and add her comment to the bottom of the page when she clicks the Submit button. You can use one or two files for this.

# 第 7 章

## 使用对象编写程序

Object-oriented programming (sometimes abbreviated as OOP) is an important development in programming languages. Some languages such as Java are entirely object-oriented and require an intimate understanding of the object-oriented paradigm. PHP, in keeping with its easygoing nature, supports a form of object-oriented programming, but does not require it. In this chapter, you learn what objects are and how to build them in PHP. Specifically, you learn how to:

- Use a custom class to build enhanced web pages
- Design a basic class of your own
- Build an instance of a class
- Leverage inheritance, encapsulation, and polymorphism
- Create properties and methods in your classes

## 介绍 SUPERHTML 对象

Back when I used to program in Perl (before PHP existed), I really liked a feature called cgi.pm. This module simplified server-based programming. One of my favorite things about the module was the way it allowed you to quickly build web pages without writing HTML/XHTML. Once I understood how to use cgi.pm, I was creating web pages with unbelievable speed and ease. PHP doesn't have this feature



内置，因此我决定使用面向对象范式自己制作一个类似的对象。本章中描述的SuperHTML对象复制了该对象，并作为OOP方法论的示例。在本章中，您将看到该对象的使用，然后学习如何构建它并修改它以供您自己的用途。

查看SuperHTML对象时，您应该从两个层面来思考它：

- 首先，忽略对象的内部工作原理，学习如何使用它。这个类有很多内容，并且有很大潜力来改进您的PHP编程。
- 其次，检查它是如何构建的。这在您使用该对象一段时间后进行。毫无疑问，您会对如何改进它有一些想法。一旦您了解PHP中对象的工作原理，您就能自己构建更强大的对象。

## 使用SuperHTML构建简单文档

SuperHTML对象是一种特殊的实体，允许您自动创建和修改网页。理解什么是对象可能有点棘手，所以我将先向您展示这个对象的工作原理。请查看图7.1，了解一个简单的XHTML页面。

使此文档有趣的在于其构建方式。BasicSuper.php的源代码与您迄今看到的任何其他代码都不同。如果暂时还不明白也没关系。只需浏览代码看看它有多简单，我会全部解释。

```php
<?php
include "SuperHTMLDef.php";
$s = new SuperHTML("Basic Super Page");
$s->buildTop();
$s->buildBottom();
print $s->getPage();
?>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_276_0.png)

图7.1 基本superHTML页面对用户来说看起来就像一个普通的XHTML页面。

## 包含文件

此代码首先要做的是导入另一个文件。`include`语句从另一个文件检索数据并将其解释为HTML代码。在此示例中，我正在包含一个名为SuperHTMLDef.php的文件。该文件包含SuperHTML对象的定义。

OOP的乐趣之一是使用对象而无需确切了解其工作原理。请放心，您很快就会看到文件中的代码。目前，请确保您了解如何访问另一个程序中的代码。

> 陷阱 如果您在使用`include`命令时遇到问题，请检查php.ini中open_basedir的值。（做到这一点的最简单方法是运行一个包含phpInfo()命令的程序。）open_basedir变量默认设置为null，这意味着PHP可以从服务器文件系统的任何位置加载文件，但您的管理员可能已限制此访问权限。您可能需要在服务器上重置此值，或者贿赂您的服务器管理员以更改此值。他们（管理员，而非服务器）通常对Twinkies反应良好。

## 创建SuperHTML对象的实例

下一行创建一个名为$s的新变量：

```php
$s = new SuperHTML("Basic Super Page");
```

此变量包含一个对象。对象是复杂的变量类型，可以同时包含变量和代码。（您将在本章后面学习如何构建自己的对象。）SuperHTML对象是我发明的一个自定义对象，用于描述一种花哨的网页。由于它是对象，因此具有称为属性的某些特征，以及称为方法的某些行为。通过调用对象的方法，您可以在不费太多功夫的情况下做一些非常漂亮的事情。在这个特定示例中，大多数属性是隐藏的，但它们仍然存在。请注意，当我创建$s时，我为页面指定了一个名称：基本超级页面。该名称将用于形成页面的标题以及标题说明。

![](img/0491b556bd59d854a92ff3f00714cc3a_277_0.png)

毫无疑问，您还记得我建议为事物使用描述性名称。您可能现在正在为名为$s的变量给我写一封愤怒的电子邮件：那显然不是一个描述性名称。但是，我遵循的是面向对象程序员中相当常见的一种约定。当我有一个要频繁使用的特定对象时，我会给它一个单字符名称以保持输入简单。如果这让您困扰，您最喜欢的文本编辑器中的全局查找和替换功能是一个合理的选择。

## 构建网页

图7.1所示的网页具有所有常见的附件，如<head>和<body>标签、一个<title>，甚至一个<h1>格式的标题。但是，您可以看到代码并没有直接包含这些元素中的任何一个。相反，它有两行PHP代码，都调用了$s对象。

```php
$s->buildTop();
$s->buildBottom();
```

buildTop()和buildBottom()都被视为方法，即与特定对象类型关联的函数。实际上，由于$s是SuperHTML对象，它知道如何构建网页的顶部和底部。buildTop()方法会自动生成以下HTML代码：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="content-type" content="text/xml; charset=utf-8" />
<title>Basic Super Page</title>
<link rel = "stylesheet"
type = "text/css"
href = "Basic_Super_Page.css" />
</head>
<body>
<h1>Basic Super Page</h1>
```

这段代码并不惊人，但它完成了大量工作。它设置了一个XHTML严格模板，根据指示的页面标题设置标题和标题，并创建一个指向同名样式表的链接。

该函数能生成所有这些HTML代码并不那么令人惊讶；代码相当可预测。令人称道的是SuperHTML对象知道其标题和标题应该是什么。短语“基本超级页面”是初始化SuperHTML对象的字符串。buildBottom()方法比buildTop()更简单，因为它只是添加了一些页面结束的样板代码：

```html
</body>
</html>
```

## 输出页面

buildTop()和buildBottom()指令很像函数调用，因为它们与您已经创建并多次使用的函数非常相似。但是，这些函数旨在在特定对象的上下文中工作。附加到对象的函数称为对象的方法。一头牛对象可能有moo()和giveMilk()方法。

![](img/0491b556bd59d854a92ff3f00714cc3a_278_0.png)

在PHP中引用属性和方法的语法是箭头语法（->）。没有一个键来指示此运算符。它是连字符和大于号的组合。

请注意，buildTop()和buildBottom()都不会实际将任何代码写入屏幕。相反，它们将页面作为对象内部的一个长字符串属性来准备。SuperHTML有一个名为getPage()的方法，用于返回页面的实际HTML代码。然后程序员可以将代码保存到文件、打印出来或其他操作。在此示例中，以下行只是打印出getPage()方法的结果：

```php
print $s->getPage();
```

## 使用标题属性

创建SuperHTML对象时可以指定标题，但如果您稍后想更改标题怎么办？对象可以在方法中存储代码，也可以在属性中存储数据。属性就像附加到特定对象的变量。SuperHTML对象有一个title属性。牛对象可能有一个breed属性和一个age属性。图7.2中展示的Properties.php页面说明了此功能。

Properties.php程序的开始与您之前看到的基本超级页面完全相同。我甚至用相同的初始值（基本超级页面）创建了$s变量。

![](img/0491b556bd59d854a92ff3f00714cc3a_279_0.png)

图7.2
我使用一个标题创建了此页面，然后使用方法更改了标题。

当我创建SuperHTML对象时，title属性会自动设置为基本超级页面。可以直接更改标题，如下所示：

```php
$s->title = "new title";
```



当你查看 SuperHTML 代码本身时，你会发现这种方法可能会引起一些问题。通常最好使用特殊方法来获取和设置属性信息。查看以下 Property.php 代码，你会看到更改属性值的更好方法。

```php
<?php
include "SuperHTMLDef.php";
$s = new SuperHTML("Basic Super Page");
$s->setTitle("I changed this");
$s->buildTop();
$title = $s->getTitle();
$s->tag("p", "I changed the title to $title");
$s->buildBottom();
print $s->getPage();
?>
```

$s->setTitle() 方法允许我向属性添加新值。$s->getTitle() 方法从属性获取值。这些特殊方法通常称为访问方法，因为它们允许访问属性。当你开始构建自己的对象时，我将在本章后面详细介绍访问方法。

> # 现实世界中的情况
> 
> 如果你使用过 Visual Basic、C# 或 Java 等语言，你可能会争辩说你可以直接访问属性而无需使用这些访问方法。事实是，在这些语言中，访问方法通常在幕后运行。当你为对象属性赋值时，相应的访问方法会自动实现。

## 使用 SuperHTML 添加文本和标签

SuperHTML 对象使构建基本 HTML 框架变得容易，但你始终需要其他类型的标签。SuperHTML 有一些通用方法，用于向文档添加各种标签和文本。图 7.3 展示了使用这些功能的页面（addingTags.php）。

![](img/0491b556bd59d854a92ff3f00714cc3a_281_0.png)

图 7.3 此页面包含一些文本和 HTML 标签。

SuperHTML 的主要特点之一是它将网页的创建与显示分离开来。你希望能够轻松生成页面，然后在屏幕上显示它、将其写入文件，或对其做任何你想做的事情。因此，你不会简单地打印输出内容。相反，你会不断向 SuperHTML 对象添加内容，并在完成时一次性打印整个页面。

这意味着你需要一种向页面添加内容的机制。SuperHTML 对象包含 20 多种方法，用于向文档添加各种对象。（别担心，其中大多数都非常简单。）特别是有两种方法非常有用。

查看 AddingTags.php 的代码，你就明白我的意思了。

```php
<?php
include "SuperHTMLDef.php";
$s = new SuperHTML("Adding Text and Tags");
$s->buildTop();

$s->addText("<p>This is ordinary text added to the document</p>");
$s->addText("<div>You can also add HTML code.</div>");

$s->h3("Use h1-h6 methods to add headings");
$s->addText("<div>");
$s->tag("em", "this line is emphasized");
$s->addText("</div>");
$s->buildBottom();
print $s->getPage();
?>
```

addText() 方法期望一个字符串作为其唯一参数。然后它将该文本添加到内存中的文档。如你所见，文本甚至可以包含 HTML 数据。你还可以传递多行字符串或带有插值变量的文本。

addText() 方法确实是你在内存中构建页面所需的唯一方法。然而，SuperHTML 对象的目的是让页面开发更快、更容易。当我需要向页面添加实际文本，或者需要 SuperHTML 中尚未实现的标签时，我实际上会使用 addText() 方法。

查看以下代码行：

```php
$s->h3("Use h1-h6 methods to add headings");
```

这段代码接受一个字符串作为参数，然后用 <h3></h3> 标签包围文本，并将其写入内存中的文档。当然，h1 到 h6 都有类似的方法。你可以期望所有基本 HTML 标签都有类似的方法。

我没有为所有 HTML 标签创建快捷方式，原因有两个。一个原因是，一旦你看到创建新标签方法的机制，你就可以非常轻松地修改 SuperHTML，为你喜欢的所有标签添加方法。我没有为所有标签制作快捷方式的另一个原因是下一行中描述的非常特殊的方法：

```php
$s->tag("em", "this line is emphasized");
```

tag() 方法是一个得力助手。它期望两个参数。第一个是你想要实现的标签（不带尖括号）。在这里，我要将文本斜体化，所以我实现的是 i 标签。第二个参数是你想要发送到文档的文本。函数完成后，文档末尾会添加以下文本：

```
<em>this line is emphasized</em>
```

如果你查看 AddText.php 的 HTML 源代码，你会发现情况正是如此。

tag() 方法的优点在于其灵活性。它可以用任何标签包围任何文本。任何标签都可以通过调用 tag() 方法来实现，将标签名称作为第一个参数，将标签的文本作为第二个参数。

## SuperHTML 方式创建列表

即使你只使用 addText() 和 tag() 方法，也可以创建非常漂亮且灵活的网页。然而，这个对象的真正威力来自一些专门的方法，它们解决特定的显示问题。仔细想想，许多 PHP 结构在 HTML 世界中都有自然的对应物。例如，如果你在 PHP 中有一个数据数组，你通常希望以某种 HTML 列表的形式显示它。图 7.4 演示了一个带有多个列表的页面，所有列表都自动从数组生成。

你可能已经编写过从数组生成 HTML 列表的代码。虽然不难，但可能很乏味。如果你能直接交出该功能，在解决其他问题时无需担心它，那将很棒。SuperHTML 对象正好具备这种能力。Lists.php 代码说明了多种实现方式。

![](img/0491b556bd59d854a92ff3f00714cc3a_283_0.png)

图 7.4 SuperHTML 对象使从数组构建列表变得容易。

```php
<?php
include "SuperHTMLDef.php";
$s = new SuperHTML("Creating Lists");
$s->buildTop();

$myArray = array( "alpha", "beta", "gamma", "delta");

$s->h2("build an ordered list");
$s->buildList($myArray, "ol");

$s->h2("unordered lists are the default");
$s->buildList(array("alpha", "beta", "gamma", "delta"));

$s->h2("building a list with an id");
$s->buildList($myArray, "ol id = 'fancy'");
$s->buildBottom();
print $s->getPage();
?>
```

### 构建基本列表

我开始编写 list.php 代码，创建了一个名为（聪明地）$myArray 的数组。buildList() 方法需要两个参数：一个数组和一个列表类型。然后我调用该函数：

```php
$s->buildList($myArray, "ol");
```

SuperHTML 对象通过将以下代码添加到页面的内部表示中来响应：

```html
<ol>
  <li>alpha</li>
  <li>beta</li>
  <li>gamma</li>
  <li>delta</li>
</ol>
```

如你所见，每个数组项都用 <li></li> 标签括起来，整个数组被包裹在 <ol></ol> 标签集中，并带有适当的缩进。当你有这样一个简单的工具来显示数组时，你会更愿意使用数组。

### 构建临时列表

当然，你并不总是想要有序列表。对 buildList() 方法的下一次调用与第一个版本在两个方面有所不同：

```php
$s->buildList(array("alpha", "beta", "gamma", "delta"));
```

- 首先，我是即时构建这个列表，而不是使用预定义的数组。当你想要快速构建列表但还没有现成数组时，这很有用。只需在将数组发送到 buildList() 方法之前，先将列表值放入一个临时数组中即可。
- 其次，这次调用不同之处在于缺少列表类型。如果我不指定想要哪种类型的列表，SuperHTML 会足够智能地猜测并为我填入一个合法值。这种行为是多态性原则的一个很好示例，即对象在不同情况下可以表现不同。（当然，正式定义要深刻一些，但目前这已经足够了。）你可能已经猜到，默认列表类型是无序列表。

### 构建更专业的列表

buildList() 方法还有一个绝招。如果你回头看 HTML 输出中的第三个列表，它显然附带了自定义样式（因为它以小写希腊字符显示列表项编号）。你可以为列表指定一个类或标题，如下所示：

```php
$s->buildList($myArray, "ol id = \"fancy\"");
```

然后我创建了一个名为 "Creating_Lists.css" 的样式表。请注意，样式表名称与标题相同，只是将所有空格替换为下划线。每个 SuperHTML 页面都会以这种方式查找与页面标题相关的样式表。（如果不存在这样的页面，则使用默认样式。）我在 CSS 页面中添加了一条非常简单的样式规则，以获取希腊符号：

```css
#fancy {
list-style-type: lower-greek;
}
```

当然，你创建的 CSS 样式可以尽可能详细。这种机制允许你继续将 CSS 作为主要的标记机制；SuperHTML 类鼓励构建有效的 XHTML，并为 CSS 样式提供钩子。

## 使用 SuperHTML 制作表格

你迄今为止看到的所有 SuperHTML 功能都非常实用，但我最想要的是轻松处理表格。我现在不像以前那样经常使用表格，因为现代 CSS 格式不鼓励使用表格进行布局。不过，你常常会发现自己在思考适合以表格形式输出的复杂数据。特别是，当你有一个二维数组时，自然的显示机制就是 HTML 表格。

你经常会发现自己在表格中编写数据，而在 PHP 和 HTML 语法之间切换可能会令人困惑（尤其是当你加入 SQL 时，因为那时你同时在思考三种截然不同的语言）。我想要一些功能，可以轻松地从 PHP 数据结构构建 HTML 表格。图 7.5 展示了一个具有此功能的程序。





使用 SuperHTML 构建表格的基本计划与制作列表的方法类似。但是，表格基于的数据结构比列表更复杂，当你浏览图 7.5 中所示的 Tables.php 代码时，你可以看到这一点。

![](img/0491b556bd59d854a92ff3f00714cc3a_286_0.png)

```php
<?php
include "SuperHTMLDef.php";
$s = new SuperHTML("Creating Tables");
$s->buildTop();

$s->h3("build table from 2d array");
$myArray = array(
 array("English", "Spanish", "Japanese"),
 array("One", "Uno", "Ichi"),
 array("Two", "Dos", "Nii"),
 array("Three", "Tres", "San")
);
$s->buildTable($myArray);

$s->h3("build table row-by-row");
$s->startTable();
$s->tRow(array("English", "Greek", "th"));
$s->tRow(array("a", "alpha"));
$s->tRow(array("b", "beta"));
$s->endTable();

$s->buildBottom();
print $s->getPage();
?>
```

## 创建基本表格

本章早些时候，我提到过 PHP 数组和 HTML 列表是天然的搭档。HTML 表格的每一行都可以看作一个 PHP 数组，而表格可以看作一个行数组。数组的数组是一个二维数组。从二维数组构建表格很容易，这不应该让你感到惊讶。在我创建了一个名为 $myArray 的数组后，用一行代码将其转换为表格是微不足道的：

```php
$s->buildTable($myArray);
```

## 创建更复杂的表格

buildTable() 方法非常简单，但它不足以满足所有需求的灵活性。经常（尤其是在数据库应用程序中），我想构建表格顶部、一个标题行、一系列在循环中的行，然后关闭表格。我决定添加一套更强大的表格创建方法。这些方法使得可以创建更复杂的表格，例如 Table.php 中的第二个表格。

以下代码逐行构建表格：

```php
$s->h3("build table row-by-row");
$s->startTable();
$s->tRow(array("English", "Greek", "th"));
$s->tRow(array("a", "alpha"));
$s->tRow(array("b", "beta"));
$s->endTable();
```

startTable() 方法创建表格定义。参数指示表格的边框宽度。如果你不指定边框宽度，它默认为 1。（天哪，多态真棒！）表格的结束由 endTable() 方法指示，这不应该让你感到惊讶。

这种方法的妙处在于 tRow() 方法，它构成了表格主体。此方法可以接受一个或两个参数。第一个参数是填充行的值数组。当然，这可以是一个数组变量，也可以是即时创建的（如本示例所示）。第二个 tRow() 参数是单元格类型。默认类型是 td，但如果你想要标题行，可以指定 th。你还可以为表格行指定特定的样式、类或 ID，以启用更复杂的样式。例如，你可以这样让一行变红：

```php
$s->tRow(array("b", "beta"), "th style = 'color: red'");
```

我在接下来的 form.php 程序中将完整解释这一切是如何工作的。为每个表格行调用一次 tRow() 方法。在实际程序中，这通常发生在某种循环内部。

## 创建超级表单

SuperHTML 对象很有用，但如果它真的要有帮助，就必须能轻松构建文本框和提交按钮等表单元素。这些对象中的大多数都相当容易构建，但我一直觉得下拉菜单（HTML select 对象）很难编程。SuperHTML 对象具有构建各种表单元素的强大、灵活且易于使用的方法。图 7.6 中所示的页面是使用一些特殊对象功能生成的。

![](img/0491b556bd59d854a92ff3f00714cc3a_288_0.png)

**图 7.6** SuperHTML 毫无问题地处理表单。

表单程序代码看起来比一些其他示例稍微复杂一些，但它并不比你已经看到的任何东西更难。首先，我将完整的代码提供给你，然后我将其拆分并向你展示其功能。

```php
<?php
include "SuperHTMLDef.php";
$s = new SuperHTML("Working with Forms");
$s->buildTop();

$s->startForm();
$s->label("User Name");
$s->textbox("userName", "Joe");

$numbers = array(
    "1"=>"ichi",
    "2"=>"ni",
    "3"=>"san",
    "4"=>"shi"
);

$s->label("Favorite number");
$s->select("favNumber", $numbers);

$s->submit();
$s->endForm();

print $s->formResults();

$s->buildBottom();

print $s->getPage();
?>
```

## 构建简单表单并添加文本框

以下代码片段构建了最基本的 SuperHTML 表单：

```php
$s->startForm();
$s->label("User Name");
$s->textbox("userName", "Joe");
$s->submit();
$s->endForm();
```

使用 startForm() 方法开始表单。此方法最多可以接受两个参数。第一个是 action（提交表单时将被调用的 PHP 程序）。默认 action 为空，这会再次调用当前程序。第二个参数是 method，默认为 "post"。

SuperHTML 有多个用于创建表单元素的快捷方法，包括 label()、textbox()、select() 和 submit()。

label() 方法用于创建标签。这些可选元素通常用于保存说明。虽然标签本身没有格式，但它是 CSS 编码的有用占位符，因此你可以让表单呈现你想要的任何外观。label() 方法接受一个参数，即标签的文本。

textbox() 方法可以接受一个或两个参数。第一个参数是生成的 <input> 元素的 id。第二个（可选）参数是元素的默认值。如果你不指定值，它将保持空白。

当然，submit() 方法创建一个带有指定标题的提交按钮。但是，如果你省略了 submit 方法的第二个参数，你的 HTML 代码将显示典型的 Submit Query 标题。

endForm() 方法结束表单定义。你可以看到，使用 SuperHTML 构建表单非常简单。大部分细节都由库来处理。

## 构建下拉菜单

有许多时候你希望用户从有限数量的选项中选择输入。通常，你想要发送到下一个程序的值并不完全是用户看到的内容。这种情况下合适的 HTML 设备是带有大量 <option> 对象的 <select> 元素。如果你尝试将 select 和 option 组合映射到 PHP 结构，最明显的比较是关联数组，就像你在第 5 章 "更好的数组和字符串处理" 中使用的那样。请查看以下代码片段以了解其工作原理。

```php
$numbers = array(
    "1"=>"ichi",
    "2"=>"ni",
    "3"=>"san",
    "4"=>"shi"
);
$s->label("Favorite number");
$s->select("favNumber", $numbers);
```

我创建了一个关联数组，使用数字作为索引，使用数字的日语名称作为值。

一旦我创建了数组，使用巧妙命名的 select() 方法创建 select 对象就很容易了。两个参数是生成的 select 对象的名称和数组。此代码生成以下 HTML：

```html
<label>
Favorite number
</label>
```

```html
<select name = "favNumber" >
<option value = "1">ichi</option>
<option value = "2">ni</option>
<option value = "3">san</option>
<option value = "4">shi</option>
</select>
```

你可以看到 PHP 关联数组与 HTML select 对象之间的良好关系。SuperHTML 使从关联数组构建 select 对象变得容易。

## 使用表格构建表单

我编写 SuperHTML 原始版本的主要原因是简化表单创建。在 XHTML 和 CSS 成为接受的标准之前，你几乎总是必须使用表格来构建外观美观的表单。虽然使用表格进行布局来构建表单并不困难，但代码变得非常混乱且难以处理。现在我使用 CSS 进行布局，我不建议使用表格格式化表单。SuperHTML 对象的几个方法是以表格为基础的表单设计为宗旨设计的。我将这些方法保留在 SuperHTML 的这个版本中，但我不再推荐使用它们。

## 查看表单结果

通常，当我构建响应表单的 PHP 页面时，我首先检索来自表单的所有字段的名称和值。这很有用，因为我经常在字段名称中出错，或者忘记自己期望表单发送的确切内容。能有一个非常简单的方法来做这件事就好了。当然，SuperHTML 内置了此功能。如果你在 Forms.php 中填写表单元素并单击提交按钮，你会得到 Forms.php 的另一个版本，但这个版本还包含表单数据，如图 7.7 所示。





![](img/0491b556bd59d854a92ff3f00714cc3a_292_0.png)

**图 7.7** SuperHTML 有一个很棒的工具，可用于快速查看表单的结果。

生成这些结果的代码非常简单：

```
print $s->formResults();
```

如果之前没有表单，formResults() 将返回一个空字符串。如果页面是从表单调用的，生成的代码大致如下：

```
<dl>
<dt>userName</dt>
<dd>Joe</dd>
<dt>favNumber</dt>
<dd>1</dd>
</dl>
```

## 理解 OOP

SuperHTML 项目使用许多 OOP 特性来完成其工作。在深入 SuperHTML 内部之前，有必要更多地思考对象是什么以及如何在 PHP 中创建它们。

## 对象概述

如您所见，对象具有属性，即对象的特征，以及方法，即对象可以执行的操作。

除了支持属性和方法之外，设计良好的对象还应反映面向对象范式的某些价值观。

![](img/0491b556bd59d854a92ff3f00714cc3a_293_0.png)

许多关于 OOP 的讨论表明，对象还具有事件。事件是对象可以响应的某种刺激。事件在 OOP 中确实很重要，但在 PHP 编程中不常用，因为事件旨在捕捉实时发生的事情。PHP 程序很少涉及与用户的实时交互，因此事件在 PHP 对象中不如在其他语言中那么关键。

### 封装

对象可以被视为一些数据（属性）和一些用于处理该数据的代码（方法）。或者，您可以将对象视为一系列方法和支持这些方法的数据。无论如何，您可以在不确切知道对象是如何构建的或它在幕后如何工作的情况下使用对象。PHP 对这一封装原则提供了良好的支持。在构建普通函数时，您利用了封装。对象将封装的概念进一步推进，将代码和数据组合在一起。

### 继承

继承是指一个对象可以从另一个对象继承的概念。想象一下，如果您必须制造一辆警车。您可以建造一家从钣金和其他原材料开始的工厂，也可以从一辆更典型的汽车开始，只需添加使其成为警车的功能。继承涉及获取现有的对象类型并添加新功能以创建新的对象类型。PHP 至少支持一种继承，如本章后面所示。

### 多态

您在 SuperHTML 描述中遇到了多态。多态涉及对象在不同情况下以某种不同方式行事的能力。SuperHTML 中的继承形式用于处理意外或缺失的数据。PHP 支持某些类型的多态，但老实说，这更多是 PHP 宽松和松散的变量类型的因素，而不是任何特定的面向对象设计考虑。

## 创建基本对象

理解某事物的最简单方法之一是查看示例。首先查看图 7.8 中的基本 critter。

![](img/0491b556bd59d854a92ff3f00714cc3a_294_0.png)

**图 7.8** critter 是对象的一个非常简单的演示。

当然，如果您查看 HTML 输出或 simpleCritter.php HTML 源代码，您不会看到任何特别之处。有趣的工作是在 PHP 代码中完成的：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Critter</title>
</head>
<body>
<?php
// BASIC OOP DEMO
//define the critter class
class Critter{
var $name;
} // end Critter class

//make an instance of the critter
$theCritter = new Critter();

//assign a value to the name property
$theCritter->name = "Andrew";

//return the value of the name property
print "<p>";
print "My name is ";
print $theCritter->name;
print "</p>\n";
?>
</body>
</html>
```

### 定义 SimpleCritter 类

SimpleCritter 程序采用经典的面向对象风格。首先，它定义了什么是 critter，然后创建该设计的一个实例。请考虑代码的这部分：

```
//define the critter class
class Critter{
    var $name;
} // end Critter class
```

class 关键字表示我正在定义一个类。类是某事物的设计或模板。食谱是类的一个很好的例子。您不会真的去吃写有饼干食谱的索引卡，但您会使用该食谱来制作饼干，您可以吃这些饼干。食谱是类，饼干是该类的实例。（太好了。现在我饿了。）

当我定义 Critter 类时，我定义了 critter 应该是什么样子（食谱），但我还没有制作一个（饼干）。我的 Critter 类非常简单。目前它只有一个属性，即变量 $name。类定义会复杂得多，但这是一个很好的开始。

![](img/0491b556bd59d854a92ff3f00714cc3a_295_0.png)

请注意使用 var 关键字来指定实例变量。该关键字表示您正在显式创建一个变量。在 PHP 中创建普通变量时，您不必使用 var 关键字（几乎没人使用）。var 关键字（或您将在本章后面学习的 private 关键字）在类定义中是必要的，否则变量将不会被正确解释。

### 创建 Critter 类的实例

定义类后，您希望拥有一个或两个该类的实例。对象的一个伟大之处在于，您可以轻松地创建某个类的多个实例。但是，对于此示例，您只需创建一个实例。创建实例的代码如下：

```
$theCritter = new Critter();
```

我创建了一个名为 $theCritter 的新变量，并使用 new 关键字表示我想要实例化某种对象。当然，我创建了 Critter 类的一个实例。

![](img/0491b556bd59d854a92ff3f00714cc3a_296_0.png)

传统上，类名以大写字母开头，而实例（如大多数其他变量）以小写字母开头。我在这本书中遵循这一约定，因此 $theCritter 是一个实例，Critter 是一个类。在 PHP 中，也很容易看出 Critter 不是变量，因为它不以美元符号开头。

### 操作对象的属性

一旦您有了对象的实例，就可以操作该实例的属性。$theCritter 变量是 Critter 类的一个实例，因此我可以为 $theCritter 的 name 属性赋值。

```
//assign a value to the name property
$theCritter->name = "Andrew";
```

请注意这方面的几点：

- 您可以将值附加到类的实例，而不是类本身。类的每个实例都有一组不同的属性，影响一个不会影响所有其他实例。

- 仔细查看为 name 属性赋值的语法。您正在处理的变量是 $theCritter。name 属性有点像 $theCritter 的子变量。使用 instance->property 语法来引用对象的属性。

![](img/0491b556bd59d854a92ff3f00714cc3a_296_1.png)

直接访问属性（如我在本示例中所做的）实际上被认为是危险的。但是，我这样做是为了清晰起见。一旦我向您展示如何创建方法，您就会构建访问方法。这样您就不必直接访问属性。

### 从类中检索属性

从类中检索属性值的基本语法与添加属性非常相似。

```
//return the value of the name property
print "<p>";
print "My name is ";
print $theCritter->name;
print "</p>\n";
```

再次注意语法：$theCritter 是变量，name 是其属性。

### 向类中添加方法

要使类真正有趣，它需要既有数据又有某种行为。方法就是为此而存在的。我将改进简单的 Critter 类，使其具有用于操作 name 属性的方法。以下是新代码，位于 methods.php 中：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Critter</title>
</head>
<body>
<?php
// Adding methods

//define the critter class
class Critter{

private $name;

function __construct($handle = "anonymous"){
$this->name = $handle;
} // end constructor

function setName($newName){
$this->name = $newName;
} // end setName

function getName(){
return $this->name;
} // end getName

} // end Critter class
```





```php
//make an instance of the critter
$theCritter = new Critter();

//print original name
print "<p>Initial name: " . $theCritter->getName() . "</p>\n";

print "<p>Changing name...</p>\n";
$theCritter->setName("Melville");
print "<p>New name: " . $theCritter->getName() . "</p>\n";

?>
</body>
</html>
```

这段代码生成图 7.9 所示的输出。

![](img/0491b556bd59d854a92ff3f00714cc3a_298_0.png)

创建方法的基本技术是在类定义的上下文中构建一个函数。该函数随后成为类的方法。

## 保护您的数据

面向对象程序员倾向于保护关键变量并控制对这些变量的访问。这可以防止错误并鼓励代码重用。请注意本程序中 $name 变量的创建方式。这是一个微妙但至关重要的区别：

```
private $name;
```

private 关键字是仅用于对象定义的特殊修饰符。它指示指定变量只能在对象内部引用。也就是说，一旦你创建名为 myCritter 的对象实例，就无法再直接访问 name 属性。相反，你将使用特殊方法来修改和检索名称。这些方法将确保 name 具有合法值。

## 构建构造函数

大多数类中定义的第一个函数称为构造函数。构造函数是用于构建对象的特殊方法。你希望对象首次出现时执行的任何代码都应放在构造函数中。最常见的是使用构造函数来初始化属性，因此我为 Critter 类这样做：

```
function __construct($handle = "anonymous"){
$this->name = $handle;
} // end constructor
```

要指定函数是类构造函数，它应命名为 __construct。（即 construct 前面加两个下划线。）

构造函数的 __construct 名称是在 PHP 5 中添加的。如果你使用的是更早版本的 PHP，构造函数将与类同名，但仍然是在类中定义的函数。

构造函数通常用于初始化属性——在此例中是 name 属性。每当你使用 new() 关键字创建类的实例时，都会调用该类的构造函数。请注意，构造函数接受一个参数。如果你想在任何 PHP 函数中使参数可选，请为参数分配默认值，就像我在这里所做的那样。这是 PHP 实现多态性的一种巧妙方式。

构造函数的另一个优点是它保证 name 属性会有值。你不能拥有一个没有名称的对象。即使用户在没有名称的情况下创建实例，名称也会自动设置为 "anonymous"。

this 关键字引用当前实例，因此 $this->name 意味着“当前对象的 name 属性”。通常，当你在对象定义内部时，使用 $this 变量引用对象的属性和方法；而在对象定义外部时，则使用实例变量名。

## 创建属性设置器

setName() 方法是属性访问方法的示例，它允许你通过方法更改属性。setName() 的代码非常简洁：

```
function setName($newName){
$this->name = $newName;
} // end setName
```

设置器方法通常以 set 开头，并且始终接受一个参数。参数是用户想要更改的值。在方法内部，我修改与 name 属性关联的实际实例变量。访问方法很有用，因为在进行任何属性更改之前，我可以对信息进行多种测试。例如，如果我决定所有 critter 名称都应少于五个字符，我可以修改 setName() 以强制执行该规则。

```
function setName($newName){
if (strlen($newName) > 5){
$newName = substr($newName, 0, 5);
} // end if
$this->name = $newName;
} // end setName
```

这是一个琐碎的示例，但访问方法可以在防止某些类型的问题方面发挥很大作用。例如，如果你的程序期望数字输入却得到一个字符串，你的访问方法可以悄悄地（或者如果你愿意，不那么悄悄地）将值更改为合法的值，而不会导致程序崩溃。使用访问方法可以是为类添加多态性的绝佳方式。如果你使用的是带有访问方法的类，你应该始终使用它们，而不是直接修改属性。如果你直接修改属性，你就是在绕过访问方法提供的安全网。

## 构建用于检索属性值的 Getter 方法

还有返回属性值的方法也很好。这些方法称为 getter 方法，通常非常直接，例如：

```
function getName(){
return $this->name;
} // end getName
```

getName() 方法只是返回相应属性的值。这很有用，因为你可能有返回相同值的不同方式。有时你可能有一个实际上不存在的属性的 getter！例如，如果你正在创建一个圆类，它可能有 setRadius()、getRadius()、getArea() 和 getCircumference() 方法。用户应该能够读写圆的半径，并能够读取周长和面积。这些值实际上并不存储在类中，因为它们是从半径派生的。使用该类的程序员不需要知道或关心这一点，只需知道有些属性是可读写的，有些是只读的。

## 使用访问方法操作属性

有了 getter 和 setter 方法，操作对象的属性就很容易了。

```
//make an instance of the critter
$theCritter = new Critter();

//print original name
print "<p>Original name: " . $theCritter->getName() . "</p>\n";

print "<p>Changing name...</p>\n";
$theCritter->setName("Melville");
print "<p>New name: " . $theCritter->getName() . "</p>\n";
?>
</body>
</html>
```

任何时候我想更改名称，我都会调用 setName() 方法。要检索名称，我使用 getName() 方法。

![](img/0491b556bd59d854a92ff3f00714cc3a_301_0.png)

> 请注意，“get”和“set”这两个术语在使用类的程序员的语境中才有意义，而不是在设计类的程序员的语境中。大多数对象的目标受众是程序员，而不是普通公众。当你构建一个对象时，你正在编写代码来让程序员的工作更轻松。

## 重用类文件

面向对象编程用于节省程序员的时间。基本思想是构建一个或两个有用的类，并将它们放在各自的 PHP 文件中。然后，所有想要使用该类的其他程序都可以导入该文件。

例如，我将把 Critter 定义放在它自己的文件中，如下所示：

```
<?php
// Critter definition

//define the critter class
class Critter{

    var $name;

    function __construct($handle = "anonymous"){
        $this->setName($handle);
    } // end constructor

    function setName($sNewName){
        $this->name = $sNewName;
    } // end setName

    function getName(){
        return $this->name;
    } // end getName

} // end Critter class
?>
```

请注意，这里没有 HTML 也没有使用类的代码。此文件仅在普通 PHP 标签内包含类的定义。一旦我将类定义安全地存储在文件中，我就可以轻松重用它。我在 Critter 类定义中做了一处微小但有用的更改：请注意，构造函数不再直接设置 name 属性，而是改用 setName 方法。为了看看这是如何工作的，快速看一下 includeCritter.php：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Include Critter</title>
</head>
<body>
<?php
include "critter.php";
$myCritter = new Critter("Jonathan");
```




```
print $myCritter->getName();
?>
</body>
</html>
```

这个程序的一个新特性是它如何从另一个文件中包含 Critter 类定义。由于对象旨在被重复使用，将类放在自己的文件中是非常合理的。然后，任何想要使用该类的程序都可以简单地导入包含原始类定义的 PHP 文件。

## 从父类继承

你已经了解了封装和多态。面向对象编程（OOP）的第三个支柱是一个称为继承的概念。

继承用于在之前的工作基础上构建并为其添加新功能。它用于构建通用功能，同时允许变化。例如，在使用 Critters 编写游戏时，我在基础 Critter 类中定义所有事物共有的特征，然后为各种类型添加一堆子类。这些子类包含对基本行为的添加或偏离。再想想我前面在本章中提到的警车。汽车是基类，而警车是基类的扩展。

Inherit.php 程序为基础 Critter 类添加了一些新功能：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Glitter Critter</title>
</head>
<body>
<?php

// Incorporating Inheritance

//pull up the Critter class
include "critter.php";

//create new Glitter Critter based on Critter
class GlitterCritter extends Critter{
//add one method
function glow(){
print "<p>". $this->name . " gently shimmers...</p> \n";
} // end glow

//over-ride the setName method
function setName($newName){
$this->name = "Glittery " . $newName;
} // end setName

} // end GC class def

//make an instance of the new critter
$theCritter = new GlitterCritter("Gloria");

//GC has no constructor, so it 'borrows' from its parent

print "<p>Critter name: " . $theCritter->getName() . "</p> \n";

//invoke new glow method
$theCritter->glow();
?>
</body>
</html>
```

程序首先包含之前设计的 Critter 类。我现在可以创建该类的实例，但我心中有更巧妙的想法。我想创建一种会发光的新 Critter 类型。我将称其为 GlitterCritter。（我也为 BitterCritter、BitterCritter 和 SpitterCritter 编写了原型，但我决定不将它们包含在书中。）

我定义 GlitterCritter 就像定义其他任何类一样，除了使用 extends 关键字：

```
class GlitterCritter extends Critter{
```

除非我另行说明，否则 GlitterCritter 将表现得就像一个普通的 Critter。它会自动从父类继承所有属性、方法，甚至构造函数。extends 关键字表示 GlitterCritter 是 Critter 类的扩展或改进。我向该类添加了两个方法。一个全新的方法称为 glow()。原始 Critter 类没有 glow() 方法。另一个方法称为 setName()。原始 Critter 类也有一个 setName() 方法。当你运行程序时，你会看到类似图 7.10 的页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_305_0.png)

**图 7.10**
GlitterCritter 有一些新把戏，并从原始 Critter 借用了其他功能。

由于 GlitterCritter 基于 Critter，并且我正在创建 GlitterCritter 的实例，$theCritter 的默认行为就像普通 Critter 一样。GlitterCritter 没有构造函数，因此它使用 Critter 的构造函数。当我添加 glow() 方法时，GlitterCritter 能够做其父类无法做到的事情。当我创建一个与父类中方法同名的新方法时，新方法会覆盖原始方法，从而改变行为。请注意，我根本没有更改构造函数，但由于构造函数调用 addName() 方法，GlitterCritter 的名称都以 Glitter 开头。

> ## 现实世界中
> 
> 关于 OOP 已经写了整本书。本章旨在激发你对这种编程风格所提供的强大功能和灵活性的兴趣。我鼓励你阅读更多关于 OOP 的内容，并研究比 PHP 更完整地支持该范式的语言。

## 构建 SUPERHTML 类

现在你对面向对象方法有了一些了解，可以查看 SuperHTML 的内部工作原理。虽然该类有大量代码，但一切都由非常简单的代码元素组成。该类的面向对象特性才是其真正强大的地方。当你浏览代码时，我会就可以改进代码的领域或扩展类的方式提出建议。

## 总体策略

SuperHTML 对象是一个关于构建完整 XHTML 页面的类。该类的一个实例表示正在构建的页面。少数方法用于定义常规结构（buildTop()、buildBottom()、startForm() 等等）。大多数方法用于向页面添加特定的 XHTML 元素。大多数常见的 HTML 结构都有相应的方法。例如，你可以使用 h1("my headline"); 来创建包含文本 "my headline" 的一级标题。还有类似的函数可用于轻松创建列表、表格、表单元素等。

除了立即将这些元素添加到页面的函数之外，还有构建结构并将其作为字符串返回的变体。如果你想查看函数将创建什么代码，但又不希望将其直接添加到正在构建的页面，这些函数非常有用。所有这些函数都以 g 开头（代表 "get"），因此除了自动将文本框添加到页面的 textBox() 方法之外，还有一个 gTextBox() 方法，它返回用于构建文本框的代码。

如果你想嵌套元素，g 函数非常有用，例如：

```
$s->tag("div".
$s->gTag("p", "hi there");
```

这段代码将在 div 内生成一个段落标签。

最后，getPage() 方法返回包含整个页面的大字符串。通常你会最后调用此方法，并用它来显示页面或将其保存到文件。

该类文件旨在被其他程序包含，因此我删除了其中所有不必要的 HTML 和 PHP 代码。文件中唯一的内容是类定义。

```
<?php
// SuperHTML Class Def
// Andy Harris
// PHP / MySQL Programming for the Absolute Beginner
// 3rd Ed. (Now XHTML strict compliant)
class SuperHTML{

//properties
var $title;
var $thePage;
```

你可能会惊讶于整个 SuperHTML 类只有两个属性。它可以有更多，但我不需要它们来获得我想要的基本功能。title 属性保存页面标题，该标题既作为标题也作为一级标题出现。thePage 属性很特殊，因为它是一个字符串变量，包含生成的 HTML 输出的所有代码。

## 创建构造函数

你可能会期望一个复杂对象有一个复杂的构造函数，但未必如此。

```
function __construct($title = "Super HTML"){
//constructor
$this->setTitle($title);
} // end constructor
```

构造函数使用当前未定义的 setTitle() 方法将临时标题值复制到 title 属性。

## 操作属性

你会期望找到属性的访问方法，SuperHTML 有几个。有 setTitle()、getTitle() 和 getPage() 方法。但是，没有显式的 setPage() 方法，因为我打算让程序员通过所有其他方法逐步构建页面。

```
function getTitle(){
return $this->title;
} // end getTitle
```

```
function setTitle($title){
$this->title = $title;
} // end setTitle
```

```
function getPage(){
return $this->thePage;
} // end getPage
```

这些方法中的每一个都很简单。你可以通过检查可能的非法值或添加默认值来改进它们。

## 添加文本

SuperHTML 程序不会打印任何内容。它所做的只是创建一个大字符串（`thePage`），并允许程序员检索该页面。

`addText()` 函数将输入的任何内容（以及尾随换行符）添加到 `$thePage` 的末尾。与该类中的大多数函数一样，`g` 版本会返回带有换行符的值，但不会向 `$thePage` 写入任何内容。

`gAddText()` 方法不是必需的，但我为了完整性而包含了它。

```
function addText($content){
//given any text (including HTML markup)
//adds the text to the page
$this->thePage .= $content;
$this->thePage .= "\n";
} // end addText
```

```
function gAddText($content){
//given any text (including HTML markup)
//returns the text
$temp= $content;
$temp .= "\n";
return $temp;
} // end addText
```

## 构建页面顶部

我制作的几乎每个网页的顶部都几乎相同，因此我想要一个函数来自动构建这些内容。`buildTop()` 方法采用我所有喜欢的页面开始代码的多行字符串，并使用 `addText()` 方法将其添加到页面。

```
function buildTop(){
$cssfile = str_replace(" ", "-", $this->title);
$temp = <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```





<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="content-type" content="text/xml; charset=utf-8" />
<title>This is title</title>
<link rel = "stylesheet"
type = "text/css"
href = "$cssFile.css" />
</head>
<body>
<h1>$this->title</h1>
```

If you want a different beginning code (a particular CSS style, for example), you can override my buildTop() with one that includes your own code. If you do not call the buildTop and buildBottom functions, you could then use the result as a page fragment within some other page.

## Creating the Bottom of the Page

The bottom of the page is very easy. I just built some standard page-ending HTML and added it to the Page.

```
function buildBottom(){
//builds the bottom of a generic web page
$temp = <<<HERE
</body>
</html>
HERE;
$this->addText($temp);
} // end buildBottom;
```

## Adding Headers and Generic Tags

The tag() method is very useful, because it allows you to surround any text with any XHTML tag (or even an XML tag) you want. The gTag function is similar, but doesn't store anything to $thePage. To simplify my coding, I wrote gTag() first. This method creates a temporary variable containing the tag name and contents, nicely formatted. (One of the things I didn't like about cgi.pm is horrible the resulting HTML code looked. I want code produced by my programs to look as good as code produced directly by me.)

The tag() method calls gTag() and adds the results with addText(). If I make a change to the gTag() function, I won't have to remember to make the same change in tag(). It's good to avoid rewriting code when you can.

```
//general tag function
function tag($tagName, $contents){
    //given any tag, surrounds contents with tag
    //improve so tag can have attributes
    $this->addText($this->gTag($tagName, $contents));
} // end tag
```

```
function gTag($tagName, $contents){
    //given any tag, surrounds contents with tag
    //improve so tag can have attributes
    //returns tag but does not add it to page
    $temp = "<$tagName>\n";
    $temp .= "  ". $contents . "\n";
    $temp .= "</$tagName>\n";
    return $temp;
} // end tag
```

```
//header functions
function h1($stuff){
    $this->tag("h1", $stuff);
} // end h1
```

```
function h2($stuff){
    $this->tag("h2", $stuff);
} // end h2
```

```
function h3($stuff){
    $this->tag("h3", $stuff);
} // end h3
```

```
function h4($stuff){
    $this->tag("h4", $stuff);
} // end h4

function h5($stuff){
	$this->tag("h5", $stuff);
} // end h5

function h6($stuff){
	$this->tag("h6", $stuff);
} // end h6
```

The h1() through h6() methods are all wrappers around the tag() method that simply provide shortcuts for these very common HTML tags. Of course, you could add shortcuts for all your other favorite tags.

## Creating Lists from Arrays

I like the list methods because they really clean up my code. The buildList() methods require two parameters. The first is an array, which contains all the elements in the eventual list. The second parameter is the list type, without the angle braces. The list type defaults to ul, but it could also be ol.

The method uses a foreach() loop to step through each element in the array and then adds an <li></li> pair around the element. As usual, the function's g version returns this value to the programmer, and the other version adds it to $thePage.

```
function gBuildList($theArray, $type = "ul"){
	//given an array of values, builds a list based on that array
	$temp = "<$type>\n";
	foreach ($theArray as $value){
		$temp .= "<li>$value</li>\n";
	} // end foreach
	//shorter type if it included style information
	$temp = substr($temp, 0, 2);
	$temp .= "</$type>\n";
	return $temp;
} // end gBuildList
```

```
function buildList($theArray, $type = "ul"){
	$temp = $this->gBuildList($theArray, $type);
	$this->addText($temp);
} // end buildList
```

## Building Definition Lists

Definition lists are special lists with name-value pairs. They are especially useful for displaying the contents of associative arrays.

```
function gdl($listVals){
//Create a definition list from an associative array
$temp = "";
$temp .= "<dl>\n";
foreach ($listVals as $term => $def){
$temp .= " <dt>$term</dt>\n";
$temp .= " <dd>$def</dd>\n";
} // end foreach
$temp .= "</dl>\n";
return $temp;
}
```

```
function dl($listVals){
$this->addText($this->gdl($listVals));
} // end dl
```

The dl functions expect an associative array parameter. The key of each pair is placed in a dt pair, and the value is placed in dd tags. You can then use CSS to style the data however you want. This is an attractive alternative to two-column tables.

## Creating Tables from Two-Dimension Arrays

The buildTable() methods work much like the buildList() methods, but they expect two-dimension arrays. The gBuildTable() code begins by printing the table header. It then creates a foreach loop to handle the rows. Inside the loop, it adds the <tr> tag and then opens a second loop to handle the data array representing each of the row's cells. This data is encased in <td></td> tags and added to the temporary variable. At the end of the cell loop it is the end of a table row, so the </tr> tag is added to the temporary variable. By the time both loops are finished, the function has provided an HTML table with decent formatting.

```
function gBuildTable($theArray){
//given a 2D array, builds an HTML table based on that array
$table = "<table>\n";
foreach ($theArray as $row){
    $table .= "<tr> \n";
    foreach ($row as $cell){
    $table .= " <td>$cell</td> \n";
    } // end foreach
    $table .= "</tr> \n";
    } // end foreach
$table .= "</table> \n";

return $table;
} // end gBuildTable
```

```
function buildTable($theArray){
    $temp = $this->gBuildTable($theArray);
    $this->addText($temp);
} // end buildTable
```

You might improve this code to allow variables including a table caption, border size, style sheet, and whether the first row or column should be treated as table headers.

## Creating Tables One Row at a Time

The other set of table functions allows you to build a table one row at a time. The startTable() method begins the table. The $tRow() method builds a table row from an array and accepts a rowType parameter. EndTable() builds the end-of-table code.

```
function startTable(){
    $this->thePage .= "<table>\n";
} // end startTable
```

```
function tRow ($rowData, $rowType = "td"){
//expects an array in rowdata, prints a row of th values
    $this->thePage .= " <tr> \n";
    foreach ($rowData as $cell){
    $this->thePage .= " <$rowType>$cell</$rowType> \n";
    } // end foreach
    $this->thePage .= "</tr> \n";
} // end tRow
```

```
function endTable(){
    $this->thePage .= "</table>\n";
} // end endTable
```

To be honest, I find the 2D array approach in buildTable() a lot more flexible and powerful than this technique, but I kept it in so you could see an alternative.

## Creating Forms

Simplifying form creation is one of the design goals of the SuperHTML class, so it's no surprise that the class contains several useful methods for creating forms. The startForm() and endForm() methods make the general form setup easy.

```
function startForm($action = "", $method = "post"){
//begins form creation with fieldset
$temp = <<<HERE
<form action ="$action"
method = "$method">
<fieldset>
HERE;
$this->thePage .= $temp;
} // end startForm
```

```
function endForm(){
//adds form end tag
$this->thePage .= <<<HERE
</fieldset>
</form>
HERE;
// end endForm
```

The startForm() method expects up to two parameters. The action parameter specifies the action of the form (that is, which PHP program it will call when the form is submitted) and the method parameter determines the submission method (usually "get" or "post"). Both parameters have default arguments, so the user doesn't need to specify either. Note that my form always contains a fieldset. This makes the page standards-compliant, and gives me a nice element to modify with CSS styles if I want.




## 构建基本表单对象

基本表单元素方法不涉及花哨的编程。我添加了应打印的文本，并允许适当的参数，以便用户可根据需要自定义表单对象。

```
function label($value) {
    $this->tag("label", $value);
} // end label
```

```
function gTextbox($name, $value = ""){
// returns but does not print
// an input type = text element
// used if you want to place form elements in a table
$temp = <<<HERE
<input type = "text"
    name = "$name"
    value = "$value" />

HERE;

return $temp;
} // end textBox
```

```
function textBox($name, $value = ""){
$this->addText($this->gTextbox($name, $value));
} // end textBox
```

```
function gSubmit($value = "Submit Query"){
// returns but does not print
// an input type = submit element
// used if you want to place form elements in a table
$temp = <<<HERE
<button type = "submit">
$value
</button>

HERE;
return $temp;
} // end submit

function submit($value = "Submit Query"){
    $this->addText($this->gSubmit($value));
} // end submit
```

label() 方法可快速创建标签（使用 tag() 函数）。标签非常适合表单，因为它们可以轻松设置样式。

文本框需要一个名称（将成为生成的文本框的 name 属性）和一个可选值（将成为文本框中的默认文本）。

你可能希望添加一些类似的函数来创建密码字段、隐藏字段和文本区域。

submit() 函数的工作方式与其他表单函数非常相似。它创建一个简单的 XHTML 提交按钮。

![](img/0491b556bd59d854a92ff3f00714cc3a_316_0.png)

SuperHTML 程序不会检查有效名称或其他潜在错误。你可以将此功能添加到自己的版本中。

## 构建选择对象

选择对象源自关联数组。它需要整个结构的名称和一个关联数组。对于关联数组中的每个元素，索引将被转换为 option 对象的 value 属性。此外，数组元素的值将成为用户可见的文本。

```
function gSelect($name, $listVals){
    //given an associative array,
    //prints an HTML select object
    //Each element has the appropriate
    //value and displays the associated name
    $temp = "";
    $temp .= "<select name = \"$name\">\n";
    foreach ($listVals as $val => $desc){
        $temp .= " <option value = \"$val\">$desc</option>\n";
    } // end foreach
    $temp .= "</select>\n";
    return $temp;

} // end gSelect

function select($name, $listVals){
	$this->addText($this->gSelect($name, $listVals));
} // end select
```

## 响应表单输入

另一个 SuperHTML 对象方法可快速为 `$_REQUEST` 数组中的每个元素生成名称/值对。实际上，这将返回任何表单变量及其关联值。

```
function formResults(){
	//returns the names and values of all form elements
	//in an HTML definition list
	if (empty($_REQUEST)){
		$this->dl($_REQUEST);
	} // end isset
	} // end formResults
```

该方法检查 $_REQUEST 是否为空。如果不是，则用户之前在表单中输入过数据，因此将使用非常方便的 dl() 方法格式化 $_REQUEST 关联数组的内容。

## 摘要

本章介绍了面向对象编程的基本概念。你了解到对象包含属性和方法。你学习了对象如何实现继承、多态和封装。你尝试了 SuperHTML 类，并学习了在创建自己的有用且强大的对象类时如何扩展它。

## 挑战

- 1. 使用 SuperHTML 对象重写你之前的一个程序。
- 2. 在 SuperHTML 类中添加对更多 HTML 标签的支持。
- 3. 创建一个带有自定义标题的 SuperHTML 扩展，该标题反映你开始网页的方式。
- 4. 添加对复选框和单选按钮的支持。
- 5. 改进 buildTable() 方法，使其自动将第一行或第一列设为基于参数的标题。
- 6. 使用自定义对象重写一个早期的程序。

# XML 和内容管理系统

自 Web 诞生以来，它一直在变化。两项特定的进步对 PHP 程序员来说尤其重要。第一个是内容管理系统（CMS）的概念。这是一种简化复杂网站创建和操作的应用程序类型。XML 是一种数据管理技术，常用于 CMS 应用程序以及其他类型的编程。PHP 是实现 XML 和 CMS 解决方案的理想语言。在本章中，你将探索这些激动人心的主题。你还将做以下事情：

- 仅使用一个 PHP 程序构建基本 CMS 系统
- 将 XML 作为数据存储方案进行考察
- 实现用于处理 XML 的 simpleXML 应用程序编程接口（API）
- 使用 XML 创建更复杂的 CMS

### 了解内容管理系统

Web 诞生之初，被构想为一个互连文档的网络。将任何文档链接到任何其他文档的功能非常强大。然而，随着开发人员开始使用 Web，互联网的自由放任性质有时会引起麻烦。特别是，管理大量相关页面系统、为单个用户自定义内容，以及在可能包含数百或数千份文档的网站中保持一致性，变得有些具有挑战性。此外，Web 的性质开始发生变化。Web 不再仅仅是文档的存储库，而是变成了一系列互连的应用程序。Web 的大部分内容不再存储在 HTML 页面中，而是由 PHP 等程序动态创建。

CMS 已成为创建动态网站的流行解决方案，该网站连接许多 HTML 页面并以灵活、高效的方式提供它们。（在此上下文中，灵活性意味着网站所有者有多种选项来确定页面的布局和内容。）许多非常流行的免费和商业 CMS 基于 PHP。CMS 经常包括以下功能：

- 用户管理。用户可以登录系统。CMS 通常具有多个用户访问级别，因此一些用户可以添加内容，而其他用户可以查看内容。
- 将内容分离为块。内容可以根据其含义分组为语义块。例如，与其将任意网页作为基本单位，不如将新闻故事、网络链接和其他元素组织成 HTML 页面。
- 将布局与内容隔离。CMS 通常将系统内容与布局分开。这样做有多种原因：
  - 整个网站的外观应保持一致，即使许多人贡献内容。
  - 内容开发人员不必担心格式或如何编写 HTML 代码。
  - 布局应能适应新设计或新技术。
- 用户贡献的内容。许多 CMS 包括支持在线论坛和留言板的功能。此外，你通常可以授予写入权限，以便用户可以向你的网站添加内容。例如，如果你正在为教会运营网站，你可以允许儿童牧师直接向适当部分添加内容。你可以控制访问权限，以便人们无法访问不应更改的部分。你甚至可以通过消息论坛或基于个人用户偏好的自动化内容管理来允许公共访问
- 日期敏感性。许多 CMS 系统允许你为数据设置日期，以便事物仅在你希望它们显示时出现。

### 检查现有内容管理系统

有几十个可免费使用的 CMS 程序。查看 http://www.opensourcecms.com 来试用现有的 CMS 系统。这些系统通常需要数据库访问权限才能运行，但在本章中，你将学习如何在学习使用关系数据之前构建自己的 CMS。

不过，在尝试从头构建自己的 CMS 之前，了解 CMS 系统的工作原理是件好事。以下是一些示例...

### Moodle

Moodle (http://moodle.org/) 是为希望构建在线课堂的教育工作者设计的。图 8.1 展示了 Moodle 的实际应用。

![](img/0491b556bd59d854a92ff3f00714cc3a_322_0.png)

**图 8.1** Moodle 是为教师和学生设计的。

即使不太了解 Web 的教师也可以使用 Moodle 运行复杂的在线课程。

### WordPress

WordPress (http://wordpress.org/) 是一个流行的博客平台。它是一种特殊用途的 CMS，旨在帮助你轻松设置博客网站。你可以在图 8.2 中看到运行中的 WordPress 副本。




![](img/0491b556bd59d854a92ff3f00714cc3a_323_0.png)

**图 8.2**
WordPress 是一个流行的博客 CMS。

## Drupal

Drupal (http://drupal.org/) 是第三个流行的 CMS。它常被用作社区网站的基础，具有论坛和博客等功能。Drupal 目前是使用最广泛的 CMS 系统之一。图 8.3 展示了一个 Drupal 网站。

![](img/0491b556bd59d854a92ff3f00714cc3a_323_1.png)

**图 8.3**
Drupal 是最流行的 CMS 包之一。

无论具体是哪个 CMS，一般概念都是相同的。CMS 系统无非是由一系列 PHP 程序控制的某种数据结构。所有内容都存储在数据库或其他格式中，PHP 程序的工作是从数据源实时生成自定义页面。

大多数 CMS 系统都有多个访问级别，因此管理员可以进行普通用户无法进行的更改。

任何具有适当访问权限（由管理员确定）的用户都可以通过添加新闻条目、调查、链接和其他元素来修改内容。此外，授权用户可以通过选择新主题来更改网站的整体外观，该主题可能包括新的颜色、字体、图标和布局。

你在本章中构建的简单 CMS 系统不如那些大型系统那么复杂，但它们确实具有所有相同的关键功能，尤其是分离和重用内容的能力。

截至撰写本文时，没有主要的 CMS 系统在 PHP 6 中经过完全测试（因为我是在 PHP 6 正式发布之前写这本书的）。因此，我的截图是在旧系统上拍摄的。开源社区倾向于对新版本做出非常快速的反应，因此你可以预期在最终发布后不久就会看到所有 CMS 包的新版本。

## 介绍 SIMPLECMS

已经描述的 CMS 程序功能强大，但对于许多个人网站来说可能过于复杂。此外，许多 CMS 系统仍然沿用基于表格布局等过时的做法。

我想创建一个轻量级内容管理系统，它提供更复杂系统的许多核心功能，但更易于构建和维护。我实际上创建了两个相关的 CMS，我将在本章余下部分进行介绍。

simpleCMS 系统易于使用和修改，并增加了极大的灵活性。

## 从用户角度查看页面

CMS 系统是为更改而设计的，因此虽然我可以展示使用该系统的网站示例，但实际可能性远大于特定图形所显示的内容。不过，图 8.4 说明了我的网页使用 simpleCMS 时的外观。

![](img/0491b556bd59d854a92ff3f00714cc3a_325_0.png)

**图 8.4**
虽然这看起来像一个普通页面，但它是使用 CMS 创建的。

这个页面有几个有趣的功能。它遵循相当标准的设计，页面有三个主要部分。一个标准横幅横跨页面顶部。即使页面的其他部分发生变化，这个横幅也保持不变。左侧是一个充当菜单的链接列表。你可以使用多个菜单来支持复杂的 Web 层次结构。页面的主部分包含动态内容。页面的这一部分会经常变化。然而，当它变化时，页面的其他部分不会变化。页面的 HTML 代码由三个不同的 HTML 页面和一个 CSS 样式组合而成。一个（出人意料地简单）PHP 脚本控制所有操作。

> **我不能用框架获得同样的效果吗？**
> 
> HTML 框架最初设计用于允许同样的功能，但框架已被证明对用户和开发人员都极其令人沮丧。创建基于框架的网站相对容易，但要构建一个运行良好的此类网站则困难得多。如果你上网有一段时间，你肯定遇到过那些框架套框架最终占据整个屏幕的情况。后退按钮在框架上下文中表现不可预测，并且在多个框架之间保持一致的样式很困难。虽然 simpleCMS 看起来像一个框架集，但实际上它是由许多较小的文件生成的单个 XHTML 文件。

## 检查 PHP 代码

查看 simpleCMS 的源代码，它异常简单：

```
<?php
//Simple CMS
//Extremely Simple CMS system
//Andy Harris for PHP/MySQL 3rd Ed.

//retrieve variables
if (filter_has_var(INPUT_GET, "menu")) {
$menu = filter_input(INPUT_GET, "menu");
} else {
$menu = "menu.html";
} // end if

if (filter_has_var(INPUT_GET, "content")) {
$content = filter_input(INPUT_GET, "content");
} else {
$content = "default.html";
} // end if

include ("top.html");

print "<div class = \"menuPanel\">\n";
include ($menu);
print "</div> \n";

print "<div class = \"item\">\n";
include ($content);
print "</div> \n";

?>
</body>
</html>
```

代码期望两个参数。这两个参数都是系统显示的 HTML 文件的 URL。如果任一参数为空，则提供默认值。程序的核心是一系列 include 语句，用于加载和显示文件。请注意，此页面中没有实际内容！PHP 程序所做的只是检索 menu 和 item 的值，并使用它们实时生成页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_327_0.png)

simpleCMS 系统大量依赖 CSS 功能，包括可定位元素和样式类。如果你对这些技术生疏了，请浏览我网站上的教程。

- 下一个 include 加载名为 Top.html 的页面。此页面（如果存在）显示为屏幕顶部的横幅。系统中的每个页面都会显示它。

- 其他 include 语句在特殊的 CSS span 元素中加载和显示请求的文件。如果 CSS 定义了名为 menuPanel 的 span 类，则 $menu 页面内容将按照该样式显示。

- 同样，$content 变量按照 item 样式显示（如果定义了该样式）。

![](img/0491b556bd59d854a92ff3f00714cc3a_327_1.png)

请回顾，div 和 span 标签是特殊的 HTML 标签，对于 CSS 应用程序非常有用。如果你需要复习这些标签或 CSS，请参阅我的网站：www.aharrisbooks.net。

## 查看标题

simpleCMS 程序始终调用名为 top.html 的页面。该页面包含启动符合标准的页面所需的所有 XHTML 代码：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="content-type" content="text/xml; charset=utf-8" />
<title>Andy's Main Page</title>
<link rel = "stylesheet"
    type = "text/css"
    href = "menuLeft.css" />
</head>
```

此代码仅包含页面的顶部。它保存了无论你的网站如何都将保持一致的数据。例如，如果你想更改标题，可以在此文件中更改，它会自动更改所有页面，因为你只在一个地方创建标题并重复使用它。请注意，标题也加载了样式表。

## 查看 CSS

在 CMS 中，内容和布局保持分离至关重要。我使用 CSS 作为主要的布局管理工具。至少，我需要为菜单和内容区域定义样式，因为 PHP 代码正在将文本放置在这些元素中。你可以添加任何其他想要的 CSS 元素。

这是我使用的基本 CSS：

```
/*
this style places a menu on the left and an item section in
the center. Intended for use with CMS demos for
PHP/MySql for the Abs. Beg. Andy Harris
*/

body {
background-image: url("backgroundRed.png");
}

h1 {
color: #FFFFFF;
font-family: "Comic Sans MS";
text-align: right;
background-image: url("andyGoofy.gif");
background-position: left;
background-repeat: no-repeat;
height: 100px;
border-bottom: 3px double white;
}

.menuPanel {
float: left;
width: 22%;
color: white;
}

.menuPanel li {
```





```css
list-style-type: none;
margin-left: -2em;
text-align: center;
}
```

```css
.menuPanel a {
color: white;
border: 5px red outset;
text-decoration: none;
display: block;
}
```

```css
.menuPanel a:hover {
border: 5px red inset;
}
```

```css
.item {
float: left;
width: 70%;
padding-left: 3%;
margin-left: 2%;
background-color: white;
}
```

我为该系统创建的所有页面定义了背景样式。我为 h1 定义了自定义图形，并设置了文本颜色，以便与深红色背景色协调。

CSS 样式中的大部分工作用于定义页面中的两个主要显示元素：菜单类和项目类。菜单浮动到左侧，菜单内的列表和链接被样式化为按钮外观。项目元素也被浮动，但设置了背景颜色，以便更易于阅读。

CSS 文件不会直接由 PHP 程序加载。相反，我决定让 head.html 导入 CSS，这样 CSS 导入语句就可以自动化。这也为复杂的 CSS 提供了可能性（例如，用于处理 IE 浏览器问题的条件注释）。

![](img/0491b556bd59d854a92ff3f00714cc3a_329_0.png)

在 CSS 元素中使用百分比度量很重要，因为我不知道用户的屏幕分辨率。通过以百分比指定位置和宽度，我拥有一种无论浏览器大小如何都能正常工作的样式。

## 现实世界中

不支持 CSS 的浏览器怎么办？有人会认为，基于表格的布局方法（如 PHP-Nuke 和许多其他 CMS 工具所使用的）比这种以 CSS 为中心的方法适用于更多浏览器。诚然，一些旧浏览器支持表格但不支持 CSS，但表格作为页面布局工具也有其自身的问题。

表格从来就不是为此目的而设计的，因此要获得你想要的精确布局，你通常需要构建一个拜占庭式复杂的表格嵌套体系，伴随着各种奇怪的 colspan 技巧和不可见边框。

定位 CSS 元素的发明部分是为了为页面布局难题提供更简单、更统一的解决方案。现在很少遇到无法处理 CSS 的浏览器，CSS 在各方面都比表格更适合处理布局。

当然，这段 CSS 代码只是一个示例，你可以根据自己的目的进行修改。关键是要了解如何从一开始就将 CSS 集成到你的设计中。

## 检查菜单系统

simpleCMS 的真正关键在于它的使用方式。用户看到的每个页面都是三个不同 HTML 页面的组合：横幅、菜单和内容页面。simpleCMS.php 程序根据特定的样式表将这三个元素组合在一起。在这个示例中，假设每个系统显示页面的 CSS 样式和横幅都保持不变。（这通常是你想要的行为。）换句话说，每个页面都源自一个模板，就像对象源自类一样。

你永远不会直接链接到系统中的任何页面。相反，你链接到 simpleCMS.php 程序并传递要显示的内容文件（以及菜单文件，如果需要）。回顾一下，simpleCMS 需要两个参数。大多数 PHP 程序从 HTML 表单获取参数，但你可能记得在第 2 章“使用变量和输入”中，参数可以通过 URL 使用 GET 协议发送。你可以通过将页面作为参数来调用，使任何页面作为 CMS 的元素显示。

为了澄清，请查看 menu.html 代码：

```
<h3>Main Menu</h3>
<ul>
<li><a href = "simpleCMS.php?content=default.html">
main</a>
</li>
<li><a href = "simpleCMS.php?content=links.html">
 links</a>
</li>
</ul>
<li><a href = "simpleCMS.php?content=software.html">
 software</a>
</li>
</ul>
</ul>
```

注意这个技巧了吗？第一个链接指向名为 default.html 的页面。我没有直接链接到 default.html，而是链接到 simpleCMS 并将 default.html 作为 content 参数的值传递。当 simpleCMS 运行时，它会放置默认横幅（top.html）和默认菜单（menu.html），但会将 default.html 的内容放在新页面的项目区域中。我没有发送 menu 参数，但我本可以发送，那样它就会在菜单区域放置一些菜单。

简而言之，你可以通过将 URL 分配给 menu 参数来将任何页面放在菜单区域；你可以通过将值分配给 content 参数来将任何页面分配给项目区域。任何你希望使用 CMS 显示的页面都必须通过指向 CMS 程序的链接来调用，该程序将所有其他页面粘贴在一起。你可以将任何 HTML 放入任何段落中，但你的菜单通常放在菜单区域中，并且通常只编写指向返回 CMS 的链接。

你可以通过尝试不同的菜单、CSS 样式和横幅，仅使用这个非常基本的程序来创建一个相当复杂的多级 CMS。

### 查看内容块

每个内容块都是一段没有标题的小型 XHTML 代码片段。例如，这是我为 software.html 编写的代码。

```
<!-- software.html -->
<h2>Software</h2>
<p>
 Here are some links to great software tools:
</p>
<ul>
<li><a href = "http://www.aptana.com">aptana</a>
 A really great web and PHP editor</li>
<li><a href = "http://www.apachefriends.org/en/xampp.html">xampp</a>
Wonderful installer for apache, PHP, and mySQL</li>
<li><a href = "http://www.mozilla.com/en-US/firefox/">Firefox</a>
The web developer's browser</li>
</ul>
```

这段代码的好处在于其简单性。由于这段代码旨在嵌入到另一个页面中，它不需要标题或 CSS。这个页面易于编辑，因为它不包含任何多余内容。（当然，SuperHTML 对象可以用于从某种模板文件生成所有这些内容。）

## 使用 XML 改进 CMS

虽然前面介绍的 simpleCMS 功能非常强大，但它仅限于两个参数。如果你能在每次通过 CMS 时控制更多信息，那将很棒。在每次通过系统时确定页面标题、CSS 样式、顶部区域、菜单页面和正文也会很好。但是，simpleCMS 使用的 get 方法在发送一两个以上参数时会很快变得笨拙。

get 方法允许传递有限的数据量。当你需要发送那么多信息时，URL 会变得很繁琐。大多数 CMS 使用一种替代方法来存储关于预期页面值的信息。许多 CMS（如 PHP-Nuke）使用关系数据库的全部功能。这是一种很好的方法，但对于基本演示来说可能有些复杂。有一种比基本参数传递更强大的替代方法，尽管它不像关系数据结构那样令人生畏。

### XML 简介

可扩展标记语言（XML）在过去几年中已成为软件行业讨论的主要话题。它不仅仅是一种语言，而是一种用于操作数据的灵活且合理的替代方案。它实际上是一种用于描述数据的语言。

XML 很像 HTML（因为它们有关联），但 XML 灵活得多。简而言之，XML 允许你使用 HTML 风格的语法来描述任何事物。XHTML 只是同时遵循 XML 更严格标准的 HTML。

例如，如果你想谈论宠物，可以使用以下代码：

```
<?xml version="1.0" encoding="utf-8" ?>
<pets>

<cat>
<name>Lucy</name>
<color>tabby</color>
<breed>shorthair</breed>
</cat>
<dog name = "Muchacha"
color = "brown"
breed = "mutt" />
</pets>
```

当你看这段（完全虚构的）XML 代码片段时，你会看到与 HTML 的明显相似之处。XML 使用许多 HTML 开发者熟悉的约定，包括嵌套和闭合标签以及属性。最显著的区别在于标签本身。HTML 标签专门用于网页标记，但 XML 标签可以描述任何事物。只要你有（或可以编写）一个程序来解释 XML 代码，你就可以使用类似 HTML 的代码来描述信息。XML 与 XHTML 一样，允许你以两种不同的方式对数据进行编码。在猫的示例中，我将许多小节点存储在主要（cat）节点内。对于狗，我将数据存储为一系列属性，每个属性都有一个名称 - 值对。

### 使用 XML

XML 具有许多数据管理工具优势。XML 文件可以作为字符串数据和普通文本文件存储和操作。这使得复制数据并在 Internet 上移动数据变得容易。XML 数据在某种程度上是自文档化的。你可以在文本编辑器中查看 XML 数据并大致了解其含义。如果数据存储在数据库表或专有格式中，这将是不可能的。大多数语言都具有允许你轻松从 XML 文档中提取数据的功能，即使你不确切知道文档的格式。许多数据包允许你将数据库导出为 XML 数据。

### 了解 XML 规则

XML 与 HTML 非常相似，但在语法上不那么宽容。创建 XML 文档时请记住这些规则：

- XML 区分大小写。大多数标签使用小写或 camelCase（就像 PHP 一样）。<pet> 和 <PET> 是两个不同的标签。





- 所有属性都必须用引号括起来。在 HTML 中，引号始终是可选的。在 XML 中，几乎所有属性值都应该加引号。例如，`dog name = muchaacha>` 在 XML 中是不合法的。合适的表达式是 `<dog name = "muchaacha">`。

- 所有标签都需要结束标签。HTML 对是否包含结束标签比较宽容。XML 要严格得多。每个标签都必须有结束标签，或者用尾部斜杠表示没有结束标签。在前面的示例中，`<cat>` 有结束 `</cat>` 标签。我定义 dog 将其所有数据都封装在属性中而非子标签中，因此它没有显式的结束标签。注意 dog 标签以斜杠（`/>`）结尾，以表示它没有结束标签。

## 检查 main.xml

本章中的第二个 CMS 系统使用 XML 文件来存储页面信息。要了解这可能有什么用处，请查看新的基于 XML 的内容管理系统（XCMS）中描述我主页的 XML 文件：

```
<?xml version="1.0" encoding="utf-8"?>
<cpage>
  <title>Andy's main Page</title>
  <css>menuLeft.css</css>
  <top>top.html</top>
  <menu>menuX.html</menu>
  <content>default.html</content>
</cpage>
```

整个文档存储在 `<cpage></cpage>` 元素中。`cpage` 表示一个 CMS 页面。页面内有五个参数。每个页面都有标题，以及指向 CSS 样式、顶部页面、菜单页面和内容页面的 URL。XML 简洁地描述了在我的 CMS 中构建页面所需的所有数据。我为系统中想要显示的每个页面都构建这样的 XML 页面。这实际上相当容易，因为大多数页面除了内容外都是相同的。

![](img/0491b556bd59d854a92ff3f00714cc3a_334_0.png)

在实际应用中，这会更容易，因为我可能会构建一个编辑器来自动创建 XML 页面。这样用户就永远不需要知道他是如何构建 XML 的。这听起来像是另一个很棒的章节末尾项目！

## 简化菜单页面

当所有数据都存储在 XML 页面中时，菜单页面就不那么复杂了。对系统的每次调用只需要一个参数：包含所有布局说明的 XML 文件名。以下是修改为使用 XML 文件后的菜单页面：

```
<h3>Main Menu</h3>
<!-- menu page modified for XML version of CMS -->
<ul>
<li><a href = "XCMS.php?theXML=main.xml">
main</a>
</li>
<li><a href = "XCMS.php?theXML=links.xml">
links</a>
</li>
<li><a href = "XCMS.php?theXML=software.xml">
software</a>
</li>
</ul>
```

此菜单调用 CMS 代码的 XML 版本（XCMS.php），并向其发送描述要创建的每个页面的 XML 文件名。当然，你必须检查该程序中如何操作 XML 数据。不过，先从一个查看 XML 数据的更简单的程序开始。

## 介绍 XML 解析器

读取和解释 XML 数据的程序通常称为 XML 解析器。PHP 6 实际上随附三种不同的 XML 解析器。我专注于最易于使用的那个。它称为 simpleXML API，是 PHP 5 及更高版本的标准配置。API 是应用程序编程接口——一种为语言添加功能的扩展。

![](img/0491b556bd59d854a92ff3f00714cc3a_335_0.png)

如果你使用的是另一个版本的 PHP，可以尝试将 simpleXML API 作为插件加载，或者使用另一个 XML 解析器。DOM（文档对象模型）解析器（如果已启用）的工作方式与 simpleXML 非常相似。较旧版本的 PHP 包含基于 SAX（简单 XML API）的解析器。这也相对容易使用，但用于文件操作的模型完全不同。尽管如此，通过仔细阅读在线帮助，你可以弄明白：概念保持不变。如果你能使用 simpleXML，这是一个很好的起点，因为它是进入 XML 编程世界的一个非常简单的入口。

## 使用 Simple XML

simpleXML 模型命名得当，因为一旦你了解它如何看待数据，使用它就非常简单。XML 数据可以被视为一个层次树（很像硬盘上的目录结构）。每个元素（根元素除外）都有且只有一个父元素，每个元素都有能力拥有多个子元素。simpleXML 模型将整个 XML 文档视为一个称为 XML 节点的特殊对象。表 8.1 说明了 simpleXML_element 对象的主要方法。

| 方法 | 返回值 |
| :--- | :--- |
| asXML() | 包含节点内容的 XML 字符串 |
| attributes() | 节点属性的关联数组 |
| children() | simplexml_element 节点数组 |
| xpath() | 按路径寻址的 simplexml_elements 数组 |

这些各种元素操作 XML 文件以浏览各种文件元素。

## 使用 simpleXML API

查看图 8.8 中展示的 XMLDemo 程序，该程序说明了 simpleXML API。

HTML 输出并不突出，但生成页面的源代码在多方面很有趣。

![](img/0491b556bd59d854a92ff3f00714cc3a_337_0.png)

**图 8.5** 此页面从 XML 文件中提取所有数据。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>XML Demo</title>
<link rel = "stylesheet"
type = "text/css"
href = "XMLDemo.css" />
</head>
<body>
<h1>XML Demo</h1>
<?php
//load up main.xml and examine it
$xml = simplexml_load_file("main.xml");
print "<h3>original XML</h3> \n";
$xmlText = $xml->asXML();
$xmlText = htmlentities($xmlText);
print "<pre>$xmlText</pre> \n";

print "<h3>extract a named element</h3> \n";
print "<p>$xml->title</p> \n";

print "<h3>Extract as an array</h3> \n";
print "<dl> \n";
foreach ($xml->children() as $name => $value){
    print " <dt>$name:</dt> <dd>$value</dd> \n";
} // end foreach

print "</dl> \n";
?>
</body>
</html>
```

## 创建 simpleXML 对象

第一行重要代码使用 `simplexml_load_file()` 命令将 XML 文档加载到内存中。该命令加载文档并创建 `simpleXML` 对象的实例。你与 `simpleXML` 的所有其他工作都涉及使用 `simpleXML` 对象的方法。

![](img/0491b556bd59d854a92ff3f00714cc3a_338_0.png)

你也可以使用 `simplexml_load_string()` 从字符串创建 XML 对象。如果你想在代码中构建 XML 文件，这可能很有用。

XML 对象存储在名为 `$xml` 的变量中。然后我可以轻松地从 XML 中提取数据。

## 查看 XML 代码

在探索代码时，查看实际的 XML 代码可能很有用，因此我在页面上重现了它。`simpleXML` 不以纯文本格式保留数据，而是将其转换为特殊的数据结构，以便更易于使用。如果你确实想将其作为基于文本的 XML 查看，可以使用 `asXML()` 方法生成用于显示文档部分的 XML 代码。请注意，你可以在整个 XML 对象或其特定子集上使用 `asXML()`。在需要调试 XML 代码时，这很方便。XML 代码在 HTML 页面中显示效果不佳，因此我使用 PHP 内置的 `htmlentities()` 函数将所有 HTML/XML 字符转换为相应的 HTML 实体标签，然后在 `<pre></pre>` 块内显示整个 XML 文档。

## 直接访问 XML 节点

simpleXML 将你的 XML 视为一系列对象。（有关 PHP 中面向对象编程的回顾，请参见第 7 章。）主 XML 节点是一个对象，其每个子节点都是主节点的属性。这些对象中的每一个也是 XML 节点，可以拥有自己的对象。

如果你知道文档中各种标签的名称，可以使用面向对象语法直接访问元素。例如，以下行从主页面中提取 title 元素：

```
print $xml->title;
```

请注意，我文档中的顶级标签集（`<cpage></cpage>`）会自动复制到 `$xml` 变量。由于 title 是 cpage 的子标签，因此会返回 title 的值。

simpleXML 的妙处在于它允许你将 XML 数据转换为 PHP 对象，如下所示：

```
<dog>
    <paws>4</paws>
    <color>brown</color>
</dog>
```

加载到 simpleXML 对象后，它变为：

```
$dog->paws
$dog->color
```

![](img/0491b556bd59d854a92ff3f00714cc3a_339_0.png)

XML 元素的节点可以解释为字符串或对象。这可能会引起混淆，因为 PHP 不会始终按你预期的方式处理从 XML 中提取的值。

title 元素实际上不是字符串变量，而是另一个 simpleXML 对象。你可以像使用主对象一样在这个对象上使用所有 simpleXML 方法。在此示例中，我只是想打印与 title 关联的文本。simpleXML 通常（但不总是）正确地将 simpleXML 元素转换为字符串。在某些情况下（特别是当你希望将 simpleXML 查询的结果用作赋值或条件的一部分时），你可能需要强制 PHP 将元素视为字符串数据。

例如，以下条件无法按预期工作：

```
if ($xml->title == "main"){
```

它无法工作，因为 "main" 是字符串值，而 $xml->title 是对象。它们在人类读者看来可能具有相同的值，但由于内部表示不同，PHP 不会始终将它们视为相同。




在没有轻微强制的情况下，无法处理此类问题。你可以使用一种称为类型转换的技术来解决这个问题。

```
if ((string)$xml->title == "main"){
```

此版本的代码将 $xml->title 的值强制转换为字符串表示，以便可以正确比较。

## 对节点使用 foreach 循环

大多数时候，你会通过各种循环结构来处理 XML。由于 XML 代码由名称-值结构组成，你不会惊讶于发现关联数组特别有用。以下代码遍历一个简单的 XML 文件，并提取顶层每个标签的名称和值。

```
print "<h3>Extract as an array</h3>\n";
foreach ($xml->children() as $name => $value){
print "<b>$name:</b> $value<br />\n";
}
// end foreach
```

$xml->children() 的引用是对 $xml simpleXML 对象的 children() 方法的调用。该方法返回属于 $xml 的所有节点的数组。数组中的每个元素都是一个新的 simpleXML 对象，具有与 $xml 相同的所有方法。由于 children() 方法返回一个值数组，我可以使用 foreach 循环方便地遍历数组的每个元素。使用 foreach 循环的关联变体（在第 5 章中描述）允许访问文档的名称/值对。

每次循环时，当前标签存储在 $name 中，其关联值存储在 $value 中。这使我能够按照想要的任何格式快速打印 XML 元素中的所有数据。

## 使用 simpleXML API 操作更复杂的 XML

XMLdemo 中演示的功能足以处理 XCMS 系统中使用的极其简单的 XML 变体，但你将希望处理带有多个标签的更复杂的 XML 文件。例如，请考虑以下代码，它可用于第 6 章“使用文件”中介绍的测验程序的 XML 启用形式。

```
<?xml version="1.0" encoding="utf-8"?>
<test>
<problem type="mc">
<question>What is your name?</question>
<answerA>Roger the Shrubber</answerA>
<answerB>Galahad the pure</answerB>
<answerC>Arthur, King of the Britons</answerC>
<answerD>Brave Sir Robin</answerD>
<correct>C</correct>
</problem>
<problem type="mc">
<question>What is your quest?</question>
<answerA>I seek the holy grail</answerA>
<answerB>I'm looking for a swallow</answerB>
<answerC>I'm pinning for the fjords</answerC>
<answerD>I want to be a lumberjack</answerD>
<correct>A</correct>
</problem>
<problem type="mc">
<question>What is your favorite color?</question>
<answerA>Red</answerA>
<answerB>Green</answerB>
<answerC>Orange</answerC>
<answerD>Yellow. No, Blue!</answerD>
<correct>D</correct>
</problem>
<problem type="mc">
<question>What is your command?</question>
<answerA>I'm not to leave the room until you come and get him</answerA>
<answerB>I'm going with you</answerB>
<answerC>I'm not to let him enter the room</answerC>
<answerD>It seems daft to be guarding a guard</answerD>
<correct>A</correct>
</problem>
</test>
```

这段代码更符合大多数 XML 数据的典型特征，因为它具有多级编码。整个文档可以看作是问题节点的数组，每个问题节点可以看作是一组答案和正确答案。simpleXML API 可以轻松处理这些更复杂的文档，如图 8.6 所示的 quizReader.php 程序所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_342_0.png)

当 XML 代码稍微复杂一些时，你可能需要仔细检查原始 XML 代码以最好地解释它。一旦我认识到该文档本质上是问题数组，XML 解释就变得相对容易了。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Reader</title>
<style type = "text/css">
li {
	list-style-type: upper-alpha;
}
</style>
</head>
<body>
<?php
//quiz reader
//demonstrates working with more complex XML files

//load up a quiz file
$xml = simplexml_load_file("python.xml");

//step through quiz as associative array
foreach ($xml->children() as $problem){
    //print each question as an ordered list.
    print <<<HERE
    <h3>$problem->question</h3>
    <ol>
    <li>$problem->answerA</li>
    <li>$problem->answerB</li>
    <li>$problem->answerC</li>
    <li>$problem->answerD</li>
    </ol>
    HERE;
} // end foreach

//directly accessing a node:
print "<p> \n";
print $xml->problem[0]->question;
print "</p> \n";
?>
</body>
</html>
```

此过程可以分为以下几个步骤：

- 1. 将测验加载为 XML 数据。
- 2. 使用 foreach 循环检查 xml 的 children() 数组中的每个元素，将其视为单独的问题。在此示例中，$problem 变量不包含简单的字符串数据，而是包含自身元素的另一个节点。
- 3. 在循环内部，使用标签引用指示要显示的问题的元素。（注意，我选择不显示每个问题的答案，但如果我想，也可以显示。）

如果要显示特定元素的值，请使用数组样式语法。此行引用问题编号 0：

```
print $xml->problem[0]->question;
```

然后它会查找名为 question 的问题子元素并显示该值。如果你正在处理极其复杂的 XML 文档，可以使用这样的结构直接映射到特定元素。本质上，simpleXML 系统允许你将 XML 文档视为一组嵌套数组。这样，你可以按想要的任何详细程度访问潜在复杂的文档。

## 现实世界中的应用

你可能在以下主要情况下希望使用 XML 数据：

- 你希望为自己的信息建立更好的组织方案，但又不想处理正式的数据库系统。在这种情况下，你可以创建自己的 XML 语言并构建处理数据的程序。这就是本章中描述的 XML 用法。
- 你拥有格式化为预定义 XML 结构的 XML 数据，并希望对其进行操作。已发布 XML 标准，用于描述从虚拟现实场景和分子模型到多媒体幻灯片的所有内容。你可以使用 simpleXML（或 PHP 的其他 XML 解析器之一）的功能来操作这些现有数据，并创建自己的程序来解释它们。当然，HTML 正在迅速成为 XML 的子集（事实上，XHTML 标准只是遵循更严格 XML 标准的 HTML），因此你可以使用 XML 技巧来加载和管理 XHTML 文件。这可能有助于提取网页链接或检查网页图像。
- 你需要关系数据的替代方案。大多数数据库管理系统允许你以 XML 格式导入和导出数据。XML 是发送复杂数据（例如数据库查询结果或完整数据表）到远程程序的绝佳方式。程序员通常使用 JavaScript 或 Flash 等语言编写客户端代码，并使用服务器端程序将查询结果作为 XML 数据发送到客户端。

## 回到 XCMS

有了这些 XML 知识，你就可以使用 XML 结构对本章前面介绍的 CMS 进行改造了。我对 XCMS 的基本计划是为每个页面允许更多参数。原始 CMS（不使用 XML）允许两个参数。参数通过 post 方法直接添加到 URL 中。这很快就会变得难以管理。通过切换到 XML 格式，我可以将显示页面所需的所有参数放入 XML 文档中，然后让我的 CMS 程序从文档中提取该数据。

## 从 XML 文件中提取数据

XCMS 程序依赖于反复调用同一程序来生成页面数据。XCMS 程序与 simpleCMS 非常相似，只是它不直接从 URL 中提取参数，而是将 XML 文件名作为其单个参数，并从该文件中提取所有必要信息。

```
<?php

//XCMS
//XML-Based Simple CMS system
//Andy Harris for PHP/MySQL Adv. Beg 2nd Ed.
//NOTE: Requires simpleXML extensions in PHP 5.0!

//get an XML file or load a default
if (filter_has_var(INPUT_GET, "theXML")){
    $theXML = filter_input(INPUT_GET, "theXML");
} else {
    $theXML = "main.xml";
} //end if

//Open up XML file
$xml = simplexml_load_file($theXML);

if ( !$xml){
    print ("there was a problem opening the XML");
} else {

//include ($xml->css);
include($xml->top);

print "<div class = \"menuPanel\">\n";
include ($xml->menu);
print "</div>\n";
```




```
```
print "<div class = \"item\">\n";
include ($xml->content);
print "</div>\n";
} // end if
?>
</body>
</html>
```
```

第一步是确定是否通过 $theXML 参数发送了 XML 文件。如果没有，则定义默认值 main.xml。当然，这假设 main.xml 的副本可用且格式正确。如果程序是以其他 XML 文件作为参数调用的，则解释该文件。

然后我尝试打开 XML 文件。如果 simplexml_load_file 命令不成功，它将返回值 FALSE。如果发生这种情况，程序会报告此失败。如果没有失败，程序将根据此文件中指示的参数创建页面。我期望一个包含五个参数（top、css、title、menu 和 content）的页面，但我可以轻松修改程序以接受任意数量的参数。在这个特定的程序版本中，我忽略了 title 参数，因为页面标题已经存储在 top.html 中。

程序包含 XML 代码中指示的所有文件，并在适当时将它们合并到 CSS 样式中。

## 摘要

内容管理系统可以帮助自动化网站的创建。CMS 工具允许您构建强大的多部分 Web 文档，将页面与单一样式和布局相结合。您学习了如何安装和自定义流行的 PHP-Nuke CMS。您还学习了如何使用 GET 参数构建自己的非常基本的 CMS 来自定义页面。您学习了 XML 以及如何使用 simpleXML 工具解析遇到的任何 XML 文件。最后，您学习了如何将新掌握的 XML 技能与 CMS 相结合，构建一个 XML 感知的 CMS。

## 挑战

- 1. 在您的系统上安装和配置 PHP-Nuke 或其他 CMS。
- 2. 通过分析和修改现有主题来创建自定义主题。
- 3. 使用您自己的布局、图片和横幅文件修改 simpleCMS。
- 4. 创建一个允许用户为 XCMS 构建 XML 页面的编辑器。
- 5. 编写一个 XCMS 模块，允许授权用户添加新内容（例如新闻或留言簿）。

# 使用 MySQL 创建数据库

当您开始在 PHP 中编程时，您从非常简单的变量开始。很快您就学会了如何使用数组和关联数组做更有趣的事情。您添加了文件的功能，获得了巨大的新技能。

现在您将学习如何使用关系数据库来管理数据。在本章中，您将发现如何构建基本数据库以及如何将其连接到 PHP 程序。具体来说，您将学习：

- 如何启动 MySQL 可执行文件
- 如何构建基本数据库
- 必要的数据定义 SQL 语句
- 如何返回基本 SQL 查询
- 如何使用 phpMyAdmin 管理数据库
- 如何将数据库纳入 PHP 程序

### 介绍冒险生成器程序

数据库是一种严肃的工具，但也可以很有趣。图 9.1 至 9.4 中所示的程序展示了如何使用数据库来驱动冒险游戏生成器。冒险生成器是一个允许用户创建和玩简单多选冒险的系统。这种游戏风格由多个节点组成。每个节点描述某种决策。在每种情况下，用户可以从最多三个选项中进行选择。用户的选择会导致一个新的决策。如果用户做出一系列正确的选择，他就赢得了游戏。

![](img/0491b556bd59d854a92ff3f00714cc3a_349_0.png)

**图 9.1**
用户可以选择一个选项。我正跳上那个子...

这个程序作为一个游戏很有趣，但真正令人兴奋的是用户如何修改这个游戏。用户可以使用同一系统来创建和修改冒险。图 9.3 显示了 Enigma 游戏背后的数据。请注意，您可以通过单击此屏幕上的相应按钮来编辑任何节点。

如果用户选择编辑一个段落，将出现图 9.4 中所示的页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_350_0.png)

**图 9.2** 也许仓库毕竟是个更好的选择。

![](img/0491b556bd59d854a92ff3f00714cc3a_350_1.png)

**图 9.3** 此页面提供游戏中每个段落的信息，包括直接编辑每个段落的链接。

如您所见，数据结构是这个游戏中最重要的元素。您已经了解一些处理数据的方法，但本章介绍了关系数据库管理系统（RDBMS）的概念。RDBMS 是一个帮助程序员处理数据的系统。冒险生成器程序使用数据库来存储和操作所有数据。

![](img/0491b556bd59d854a92ff3f00714cc3a_351_0.png)

图 9.4 从此屏幕，可以更改节点的所有内容。迄今为止创建的所有节点都可作为新位置使用。

## 使用数据库管理系统

数据是现代编程中如此重要的一部分，以至于整个编程语言都专门用于操作数据库。数据库语言的主要标准是结构化查询语言（SQL）。SQL 是一种标准化语言，用于创建数据库、在数据库中存储信息以及从数据库中检索信息。专门的应用程序和编程环境专门用于解释 SQL 数据并根据其采取行动。

程序员通常首先在 SQL 中创建数据结构，然后使用其他语言（例如 PHP）编写程序以允许访问该数据。PHP 程序随后可以制定数据请求或更新，并将其传递给 SQL 解释器。这种方法有几个优点：

- 一旦您学会了 SQL，就可以轻松将其应用于新的编程语言。
- 您可以轻松地为现有数据集添加多个界面，因为许多编程语言都有访问 SQL 解释器的方法。有许多关系数据库管理系统可用，但 MySQL 环境特别适合与 PHP 一起使用。

![](img/0491b556bd59d854a92ff3f00714cc3a_351_1.png)

无论您正在使用哪种类型的数据库，SQL 的基本概念都保持不变。本章中描述的大多数 SQL 命令无需修改即可在 Microsoft Access、Microsoft SQL Server、Oracle 以及许多其他 RDBMS 包中工作。

本章首先介绍如何在 MySQL 中创建一个简单的数据库。您可以用多种方式使用这个软件包，但首先要编写一个在文本文件中构建数据库的脚本。我使用 SQL 语言，其语法和样式与 PHP 不同。我将向您展示如何使用一些可视化工具来帮助您处理数据库，以及如何使用 PHP 5 中内置的 SQLite 数据库。在第 10 章“在 PHP 内部连接数据库”中，我将向您展示如何从 PHP 内部联系和操作 MySQL 数据库。

## 使用 MySQL

有许多可用的 RDBMS 包。这些程序在功能、灵活性和价格方面各不相同。但是，它们的工作原理基本相同。本书中的大多数示例都使用 MySQL 数据库。

- 它本身就是一个非常强大的程序。它处理了最昂贵、最强大的数据库包的大部分功能。
- 它使用众所周知的 SQL 数据语言的标准形式。
- 它在开源许可证下发布。
- 它在许多操作系统和多种语言上运行。
- 它运行速度非常快，即使在大型数据集上也能很好地工作。
- PHP 随附许多旨在支持 MySQL 数据库的函数。

### 安装 MySQL 6.0

如果 PHP 已经在您的 Web 服务器上，那么 MySQL 很可能也在那里。许多安装包会在服务器上同时安装 MySQL 和 PHP。如果您不直接控制 Web 服务器，可能需要说服服务器管理员安装 MySQL。MySQL 二进制文件的一个版本可随本书附带的光盘获得。

![](img/0491b556bd59d854a92ff3f00714cc3a_352_0.png)

> PHP 的早期版本具有内置的 MySQL 支持。我为本书使用的 PHP 6 测试版在使用 MySQL 函数之前需要进行一些小配置。运行您在第 1 章“探索 PHP 环境”中学到的 phpinfo() 命令，以查看服务器的配置情况。如果 phpinfo() 未指示支持 MySQL，请修改 PHP.INI 文件。在 PHP.INI 的动态扩展部分中添加或取消注释以下行，以启用 MySQL 支持（如果当前未启用）：
> extension=php_mysqli.dll

### 使用 MySQL 可执行文件

MySQL 实际上是许多程序。它具有一个始终运行的服务器组件，以及许多实用程序。所示的 MySQL 命令行控制台在



图 9.5 是一个从命令行运行的基本程序。它不是一个非常漂亮的程序，但它提供了对数据库引擎的强大访问。

![](img/0491b556bd59d854a92ff3f00714cc3a_353_0.png)

**图 9.5**
MySQL 程序连接到数据库。

你可以使用多种方式使用 MySQL，但基本过程包括连接到 MySQL 服务器、选择数据库，然后使用 SQL 语言通过创建表、查看数据等方式控制数据库。

**提示**
你必须从命令行运行 mysql.exe。在 Windows 中，从“开始”菜单中选择“运行”，然后输入 cmd 并按 Enter 键。在此文本窗口中，使用 cd 命令移动到相应目录（例如，cd\apache\mysql\bin），最后输入 mysql 以启动控制台。

随 MySQL 提供的 MySQL.exe 控制台是使用 MySQL 数据库的最基本方式。虽然它不会赢得任何用户界面奖项，但该程序提供了对数据库的低级访问。不过，学习此界面很重要，因为它与你的程序与数据库系统交互的方式非常相似。

**陷阱**
如果你正在运行自己的 Web 服务器，则必须先运行 MySQL 服务器才能运行客户端。在 Windows 下，运行 WinMySQLAdmin 工具来启动 MySQL 服务器。这将自动启动 MySQL 服务器，并设置系统，使 MySQL 在计算机启动时作为服务运行（类似于 Apache）。在 XAMPP 控制面板的“服务”部分中关闭 MySQL 服务器，或使用系统托盘中出现的 MySQL 工具菜单。

## 创建数据库

数据库由非常具体的组织方案描述。为了说明数据库概念，我创建并查看一个简单的电话列表。将放入电话列表的数据如表 9.1 所示。

| ID | 名 | 姓 | 电子邮件 | 电话 |
|---|---|---|---|---|
| 0 | Andy | Harris | aharris@cs.iupui.edu | 123-4567 |
| 1 | Joe | Slow | jslow@myPlace.net | 987-6543 |

电话列表显示了一个非常典型的数据表。数据库人员喜欢为数据库的各个部分赋予特殊名称。

- 表中的每一行称为一条记录。记录描述离散（单独定义）的实体。
- 记录列表称为表。
- 表中的每条记录都有相同的元素，这些元素称为字段或列。

表中的每条记录都有相同的字段定义，但记录在字段中可以有不同的值。表中的字段以特定方式定义。由于数据库表在文件中存储的方式，计算机必须始终知道为每个字段分配多少空间。因此，每个字段的大小和类型都很重要。这个特定的数据库定义了五个字段。id 字段是整数。所有其他字段都包含字符串（文本）数据。

### 创建表

当然，要使用数据库系统，你需要学习如何构建表。

RDBMS 程序使用一种称为 SQL 的语言来创建和操作数据库。与完整的编程语言相比，SQL 相当容易理解。即使没有太多知识，你通常也能猜出发生了什么。例如，请查看以下 SQL 代码：

```
## build phone list
## for mySQL
USE chapter9;
DROP TABLE IF EXISTS phoneList;
```

```
CREATE TABLE phonelist (
 id int PRIMARY KEY,
 firstName VARCHAR(15),
 lastName VARCHAR(15),
 email VARCHAR(20),
 phone VARCHAR(15)
 );
```

```
INSERT INTO phonelist
VALUES (
 0, 'Andy', 'Harris', 'aharris@cs.iupui.edu', '123-4567'
 );
```

```
SELECT * FROM phonelist;
```

此代码是一个 SQL 脚本。它类似于 PHP 程序，因为它是一组给计算机的指令。但是，PHP 解释器不直接与 SQL 语言交互。相反，这些命令被发送到另一个程序。作为 PHP 程序员，你将编写向数据库语言发送命令的代码。就像你的 PHP 代码经常以 HTML 格式编写代码供浏览器解释一样，你将为 MySQL 解释器编写 SQL 代码。每行 SQL 都以分号结束。

当此代码发送到符合 SQL 的数据库程序（例如 MySQL）时，它将创建表 9.1 中所示的数据库结构。

## 使用数据库

数据项目可以包含多个表。表可以组织在数据库中。

你可能有多个数据库项目在同一关系数据库系统中运行。就我而言，我已将本书的所有示例放在名为 "php6" 的数据库中。有时你的系统管理员会为你分配一个数据库。无论如何，你可能需要使用 USE 命令调用该数据库。

## SQL 优势

数据库自编程诞生以来一直是重要组成部分，但处理数据的过程已经发展。一种可用于许多应用程序的通用语言的出现是一个非常重要的步骤。SQL 是一种第四代语言。通常，这些语言旨在解决特定类型的问题。某些第四代语言（如 SQL）不是完整的编程语言，因为它们不支持分支和循环等数据结构。

尽管如此，这些语言仍可派上用场。SQL 很方便，因为它得到了广泛支持。你在本章学到的 SQL 命令适用于大多数现代数据库程序，几乎无需修改。你可以获取 MySQL 中的脚本，并将相同代码发送到 Oracle 或 MS SQL Server 数据库（另外两种非常常见的选择），所有三个数据程序都会构建相同的数据库。如果你升级到更强大的数据包，可以使用现有脚本来操作数据。如果你使用 SQLite，你的 SQL 命令将与 MySQL 中使用的命令几乎相同。

在传统语言中编程可能是拥有用于控制数据库的脚本语言的最有力原因。你可以用任何语言（例如 PHP）编写生成 SQL 代码的程序。然后可以使用该代码来操作数据库。这使你拥有完全的灵活性，并让你的程序充当数据库接口。

SQL 语法与 PHP 不完全相同。SQL 有不同的文化，尊重 SQL 代码历史上的编写方式是有道理的。SQL 通常不区分大小写，但大多数 SQL 编码人员将所有 SQL 命令都写成大写字母。此外，当一堆 SQL 命令放在一个文件中时（就像此代码一样），你通常以分号结束每一行。

如果你还没有要 USE 的数据库，可以使用 CREATE 命令创建一个。例如，使用这些命令创建名为 myStuff 的数据库：

```
CREATE DATABASE myStuff;
USE myStuff;
```

## 创建表

要创建表，必须指定表名以及每个字段。对于每个字段，列出字段中保存的数据类型，以及（对于文本数据）字段的字符长度。例如，以下代码创建 phoneList 表：

```
CREATE TABLE phoneList (
 id INT PRIMARY KEY,
 firstName VARCHAR(15),
 lastName VARCHAR(15),
 email VARCHAR(20),
 phone VARCHAR(15)
 );
```

你可以将字段视为变量，但虽然 PHP 对变量中的数据类型比较宽松，SQL 对字段中的数据类型非常挑剔。为了创建高效的数据库，MySQL 需要知道为数据库中每个字段预留多少字节的内存。它主要通过要求数据库设计师指定每个表中每个字段的类型和大小来实现这一点。表 9.2 列出了 MySQL 支持的几种主要数据类型。

| 数据类型 | 描述 |
|---|---|
| INT | 标准整数，约 +/-20 亿 |
| BIGINT | 大整数，约 +/-9 X 10^18 |
| FLOAT | 38 位浮点小数 |
| DOUBLE | 308 位双精度浮点数 |
| CHAR(n) | n 位文本；如果实际值小于 n，字段将用尾随空格填充 |
| VARCHAR(n) | n 位文本；尾随空格会自动删除 |
| TEXT | 较大的文本字段 |
| DATE | YYYY-MM-DD 格式的日期 |
| TIME | HH:MM:SS 格式的时间 |
| YEAR | YYYY 格式的年份 |

![](img/0491b556bd59d854a92ff3f00714cc3a_357_0.png)

虽然表 9.2 中列出的数据类型是最常用的，但 MySQL 支持许多其他类型。如果你需要更具体的数据类型，请查看随 MySQL 附带的在线帮助。其他数据库有非常相似的数据类型列表。

你可能会注意到，无需指定数值类型的长度（尽管你可以确定数值类型的最大大小，以及要在 float 和 double 字段中存储的位数）。数值字段的存储要求基于字段类型本身。





## 在 MySQL 中使用字符串数据

文本值通常存储在 VARCHAR 字段中。这些字段必须包含为字段分配的字符数。CHAR 和 VARCHAR 字段都有固定长度。它们之间的主要区别在于，当字段中包含的值短于指定长度时会发生什么。

假设你使用以下 SQL 片段声明了一个长度为 10 的 CHAR 字段：

```
firstName CHAR(10);
```

稍后你将值 'Andy' 存储到该字段中。该字段实际上包含 'Andy '。（即 Andy 后跟六个空格。）CHAR 字段会用空格填充任何剩余字符。VARCHAR 字段存储所需的字符数，直到达到限制，并添加描述数据长度的长度数据。VARCHAR 字段类型是你最常用来存储字符串数据的类型。如果你知道数据的确切长度且不会更改，CHAR 略高效一些。

## 确定 VARCHAR 字段的长度

数据设计既是一门科学也是一门艺术。确定文本字段的适当长度是数据领域中最古老的问题之一。

如果你为文本数据分配的空间不足，可能会给用户带来很多问题。我曾经讲过一门名为 CLT SD WEB PRG 的课程，因为存储课程名称的数据库没有足够的空间来容纳实际的课程名称（客户端 Web 编程）。我的学生将其重命名为“买元音”课程。

但是，你也不能让每个文本字段都有一千个字符长，因为这会浪费系统资源。如果你有一个字段通常只包含五个字符，但你分配了 100 个字符，驱动器仍然需要为额外的 95 个字符留出空间。如果你的数据库有数千个条目，这在驱动器空间上可能是一笔可观的成本。在分布式环境中，你必须等待这些不必要的空格通过有限带宽传输。

需要通过实验和实践来确定字符串字段的适当宽度。使用真实用户测试你的应用程序，以确保你做出了正确的决定。

## 完成 CREATE TABLE 语句

一旦你理解了字段数据类型，CREATE TABLE 语法就很容易理解了。只需了解几个更多细节：

- 指定 CREATE TABLE 后，使用一对括号来指示字段列表。
- 为每个字段命名，并后跟其类型（如果是 CHAR 或 VARCHAR，则后跟长度）。
- 用逗号分隔字段。
- 将每个字段放在其自己的行上，并缩进字段定义。你不必这样做，但我更喜欢这样做，因为这些做法使代码更易于阅读和调试。

## 创建主键

你可能对电话列表数据库中的第一个字段感到好奇。为了让你回忆一下，定义该字段的行如下所示：

```
id INT PRIMARY KEY,
```

大多数数据库表都有某种存储数值的字段。这个特殊字段称为主键。

你可以将迄今介绍的代码直接输入到 MySQL 程序中。你可以在图 9.6 中看到代码及其结果。

### 现实世界中

简单的数据库理论上可以没有主键，但这种字段对于更复杂的数据库如此重要，以至于你最好还是在每个表中都加上主键。在每个表中放置主键是传统做法。

在第 11 章“数据规范化”中，你将了解更多关于关系数据模型的内容。在那次讨论中，你将了解键如何构建强大的数据库，以及更多关于创建适当主键的内容。事实上，你已经看到的冒险程序严重依赖于键字段，尽管数据库中只有一个表。

## 使用 DESCRIBE 命令检查表的结构

检查表的结构可能很有帮助，尤其是当表是由他人创建的，或者你不记得其确切的字段类型或大小时。DESCRIBE 命令允许你查看表结构。

![](img/0491b556bd59d854a92ff3f00714cc3a_360_0.png)

图 9.6 描述表。

## 插入值

创建表后，你就可以开始向其中添加数据了。INSERT 命令是添加记录的主要工具。

```
INSERT INTO phoneList VALUES (0, 'Andy', 'Harris', 'aharris@harrisbooks.net', '123-4567');
```

INSERT 语句允许你将记录添加到数据库中。值必须按照定义字段的完全相同的顺序列出。每个值之间用逗号分隔，所有 VARCHAR 和 CHAR 值都必须用单引号括起来。

如果你有大量数据需要加载，可以使用 LOAD DATA 命令。该命令接受一个制表符分隔的文本文件，每行一条记录，字段之间用制表符分隔。然后它将整个文件加载到数据库中。这通常是用测试数据加载数据库的最快方式。以下行将名为 addresses.txt 的文件中的数据加载到 phoneList 表中：

```
LOAD DATA LOCAL INFILE "addresses.txt" INTO TABLE phoneList;
```

图 9.7 显示了我在向表中添加一条记录后的 MySQL 工具。

![](img/0491b556bd59d854a92ff3f00714cc3a_361_0.png)

图 9.7 MySQL 告诉你操作成功了，但你无法获得更多信息。

### 现实世界中

在构建数据库时，使用测试值填充数据库。此时不要使用实际数据，因为在你摸索一段时间之前，数据库无法正确工作。但是，你的测试值应该反映数据库将存储的数据类型。这有助于你发现某些问题，例如字段太小或缺失。

## 选择结果

当然，你想查看所有表构建活动的结果。如果你想查看表中的数据，可以使用 SELECT 命令。这可能是 SQL 中最强大的命令，但其基本用法非常简单。使用此命令查看 phoneList 表中的所有数据：

```
SELECT * FROM phoneList
```

此命令获取 phoneList 数据库中所有记录的所有字段，并以表格格式显示它们。

图 9.8 显示了我在添加 SELECT 语句以获取结果后发生的情况。

![](img/0491b556bd59d854a92ff3f00714cc3a_362_0.png)

图 9.8 使用 SELECT 显示表的内容。

## 编写脚本来构建表

理解如何在 SQL 中手动创建表非常重要，因为你的程序必须执行相同的工作。但是，直接在 MySQL 窗口中编写 SQL 代码非常乏味。当你创建真实数据应用程序时，你通常需要多次构建和重建数据表，直到你满意为止，在命令行界面中这样做会很尴尬。此外，当你编写与数据库协作的程序时，你可能会犯错误，从而损坏原始数据。

准备好一个脚本以便轻松使用测试数据重建数据库是件好事。大多数程序员使用文本编辑器（使用你编写 PHP 代码的同一编辑器）创建 SQL 命令脚本，并使用 SOURCE 命令加载该代码。以下是创建 phoneList 数据库的 SQL 脚本：

```
## build phoneList
## for mySQL

USE ph6;
DROP TABLE IF EXISTS phoneList;

CREATE TABLE phoneList ( id INT PRIMARY KEY, firstName VARCHAR(15), lastName
VARCHAR(15),
email VARCHAR(20),
phone VARCHAR(15)

);

INSERT INTO phoneList
VALUES (
0, 'Andy', 'Harris', 'aharris@cs.iupui.edu', '123-4567'
);
SELECT * FROM phoneList;
```

此代码与我在交互式会话中使用的代码不完全相同，因为新代码显示了一些在脚本中创建 SQL 代码时特别有用的其他功能。

## 在 SQL 中创建注释

SQL 实际上是一种语言。虽然它从技术上讲不是编程语言，但它具有许多相同的功能。像 PHP 和其他语言一样，SQL 支持多种注释字符。# 符号通常用于在 SQL 中表示注释。注释在将一组 SQL 命令保存到文件以供以后重用时尤其重要。这些注释可以帮助你记住你正在尝试构建什么类型的数据库。在脚本中放置基本注释至关重要。

## 删除表

在构建表之前谈论从数据库中删除表可能看起来很奇怪，但通常（如本例所示）数据库是使用脚本创建的。在创建新表之前，你应该检查它是否已经存在。如果存在，请使用 DROP 命令将其删除。以下命令正好做到这一点：

```
DROP TABLE IF EXISTS phoneList;
```

如果 phoneList 表当前存在，它将被删除以避免混淆。

## 使用 SOURCE 运行脚本

你可以使用任何文本编辑器创建 SQL 脚本。通常将 SQL 脚本保存为 .sql 扩展名。在 MySQL 内，你可以使用 SOURCE 命令加载并执行脚本文件。图 9.9 显示了我在运行 buildPhoneList.sql 脚本后的 MySQL。

![](img/0491b556bd59d854a92ff3f00714cc3a_363_0.png)

在 Windows 中，我经常将文件从目录视图拖动到像 MySQL 这样的命令行程序中。Windows 会复制整个文件名，但包括双引号，这会给 MySQL 解释器带来问题。如果你将文件名拖入 MySQL，请删除双引号。





```mysql
mysql> source 'C:\Program Files\Apache Group\Apache\phpMyAdmin\sql\mysql_tutorial.sql';
Database changed
Query OK, 0 rows affected (0.00 sec)
Query OK, 0 rows affected (0.00 sec)
Query OK, 1 row affected (0.00 sec)
+----+----------+----------+------------+----------+
| id | firstname | lastname | email | phone |
+----+----------+----------+------------+----------+
| 1 | Andy | Harris | aharris@... | 222-4167 |
+----+----------+----------+------------+----------+
1 row in set (0.00 sec)
mysql>
mysql>
mysql>
mysql>
mysql>
mysql>
mysql>
mysql>
```

**FIGURE 9.9** SOURCE命令允许您从文件中读取SQL指令。

## 通过PHPMYADMIN使用数据库

理解SQL语言至关重要，但有时您可能需要一种替代方式来构建和查看数据库。命令行虽然功能齐全，但使用起来可能很繁琐。如果您正在运行Web服务器，可以使用名为phpMyAdmin的优秀前端。这个免费程序使创建、修改和操作数据库变得容易得多。

> ## 现实世界中
> 
> phpMyAdmin界面非常酷，您可能会忍不住一直使用它。这没问题，但请务必理解底层SQL代码——您的PHP程序必须使用纯文本SQL命令。在构建和操作数据时使用前端工具没问题，但您的用户不会使用这个程序。您的应用程序是用户访问数据库的界面，因此您必须能够在PHP中以纯文本形式执行所有命令。我使用phpMyAdmin，但我也确保始终查看它生成的代码，以便我可以自己编写。

phpMyAdmin基本上将类似Microsoft Access的程序的可视化编辑工具添加到MySQL环境中。它还添加了一些用于添加记录、查看数据结构、将数据导出为有用格式以及试验数据结构的绝佳工具。该程序使用PHP编写，因此请将其安装到服务器的HTML文档路径（如果您使用Apache服务器，通常是htdocs）。如果您使用XAMPP安装了系统，则已经拥有phpMyAdmin，或者可以免费下载：http://www.phpmyadmin.net/home_page/index.php。

**技巧** 一些更高级的phpMyAdmin功能——包括自动化关系和创建数据结构PDF图表的功能——需要自动安装和其他特殊配置。如果您的服务器管理员未启用这些功能，请参阅此优秀教程：http://garv.in/tops/texte/mimetutorial。

## 连接到服务器

MySQL是一个客户端/服务器应用程序。MySQL服务器通常运行在托管PHP程序的Web服务器上。您可以将phpMyAdmin等MySQL客户端连接到任何MySQL服务器。图9.10显示了与本地MySQL的连接。

![](img/0491b556bd59d854a92ff3f00714cc3a_365_0.png)

**FIGURE 9.10** 主phpMyAdmin屏幕允许您在主框架中选择要执行管理任务的数据库。

重要的是要认识到，您可以连接到有权使用的任何数据服务器。该数据服务器不需要位于您正在使用的同一物理机上。例如，如果您想使用phpMyAdmin查看正在维护的远程Web服务器上的数据，这很有用。但是，许多远程Web服务器未配置为接受这种访问，因此您应该知道如何使用纯MySQL控制台。

首次运行phpMyAdmin时，它可能会要求提供一些登录信息。这些数据会被存储，因此您不需要每次都记住。但是，如果您想更改登录信息或试验其他phpMyAdmin功能，请编辑主phpMyAdmin文件夹中安装的config.inc.php文件。

## 创建和修改表

phpMyAdmin提供可视化工具，帮助您创建和修改表。电话列表对我来说太平淡无奇了，因此我将构建一个新表来说明phpMyAdmin的功能。这个新表包含若干随机生成的超级英雄。从左侧框架中选择一个表，并使用生成页面中的“创建新表”部分来构建新表。图9.11显示了用于创建表或更改其结构的对话框。

![](img/0491b556bd59d854a92ff3f00714cc3a_366_0.png)

**FIGURE 9.11** 在phpMyAdmin中创建表。

使用phpMyAdmin，您可以从下拉列表中选择变量类型；许多字段属性以复选框形式提供。选择变量类型（对于字段类型为字符的情况还需选择字段长度）至关重要。完成表的创建或修改后，系统会为您生成并执行相应的SQL代码。

无聊时可以看看这个网站：http://home.hiwaay.net/~lkseitz/comics/herogen/。特别感谢Lee Seitz及其令人捧腹的超级英雄生成器。

### 编辑表数据

您可以使用phpMyAdmin以类似电子表格的格式浏览表。图9.12说明了此功能。

![](img/0491b556bd59d854a92ff3f00714cc3a_367_0.png)

**FIGURE 9.12**
使用“浏览”选项卡查看表数据。

按照以下步骤在phpMyAdmin中编辑表：

1. 从SQL屏幕左侧的表列表中选择表。表将以类似电子表格的格式出现在屏幕主部分中。您可以在此窗口中编辑表的内容。
2. 单击记录旁显示的相应图标来编辑或删除记录。
3. 单击表底部附近的相应链接来添加行。
4. 离开您编辑的单元格或按Enter键。您对表数据所做的任何更改都会自动转换为相应的SQL代码。

### 导出表

phpMyAdmin最有趣的一些功能涉及导出表信息。您可以生成多种数据格式。“导出”选项卡看起来如图9.13所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_368_0.png)

**FIGURE 9.13** “导出结果集”对话框允许您以多种格式保存表数据。

您可能希望将结果保存为某种分隔格式，例如第6章“使用文件”中讨论的格式。您可以通过选择逗号分隔值(CSV)选项并选择分隔符来轻松生成此类格式。在以下情况下，这是一个不错的选择：

- 您希望数据可被电子表格读取。
- 您正在编写一个可以处理此类格式但无法直接访问数据库的程序。

Excel CSV格式将数据配置为Excel电子表格可以轻松读取。普通CSV格式允许您使用多种选项修改输出。图9.14说明了英雄数据集的CSV版本。

创建数据文件后，可以使用相应链接保存它，或者将其复制并粘贴到电子表格中。大多数电子表格程序可以以最少的配置读取各种形式的CSV数据。图9.15演示了Microsoft Excel中看到的文件。

![](img/0491b556bd59d854a92ff3f00714cc3a_369_0.png)

**FIGURE 9.14**
您可以打印数据结果的CSV摘要。

![](img/0491b556bd59d854a92ff3f00714cc3a_369_1.png)

**FIGURE 9.15**
我将数据设置为制表符分隔文件并将其读入Excel。

您还可以设置XML文件来保存数据。如您从第8章“XML和内容管理系统”中回忆的那样，XML非常类似于HTML，并以自文档形式描述信息，如图9.16所示。

您可以使用XML功能将数据库存储为XML文件，然后让程序使用XML技术读取该文件。即使程序无法直接处理数据库服务器，这也是处理数据库的好方法。

![](img/0491b556bd59d854a92ff3f00714cc3a_370_0.png)

**FIGURE 9.16** 现在数据已格式化为XML文件。

最后一个非常有用的导出选项是：SQL格式。您可以使用此工具自动生成用于创建和填充表的SQL脚本。如果您使用可视化工具创建和编辑表，但随后希望通过脚本重新创建表，则SQL格式实用程序非常有用。图9.17所示的对话框说明了此工具的各种选项。

您可以指定生成的脚本是仅生成表结构还是添加数据。您还可以指定生成的脚本是否包含各种维护代码，例如选择数据库的命令以及如果指定表已存在则将其删除的命令。您还可以指定生成脚本的文件名。图9.18显示了从英雄表导出SQL可能生成的代码。

自动生成SQL脚本的功能非常强大。它可以大大节省时间，您可以通过检查使用此类功能编写的脚本来学到很多。但是，您仍然是程序员，并对项目中的代码负责——即使您没有直接编写它。您必须理解生成的代码的作用。到目前为止的大部分代码是我已经描述过的内容，但您可能需要查找高级功能。如我所说：要知道如何手动完成这些工作。





![](img/0491b556bd59d854a92ff3f00714cc3a_371_0.png)

**图 9.17**
从此屏幕，您可以生成代码，以复制服务器上使用 phpMyAdmin 创建的任何数据库。

![](img/0491b556bd59d854a92ff3f00714cc3a_371_1.png)

**图 9.18**
此代码可在任何 MySQL 服务器上运行，以创建 hero 数据库的副本。

## 创建更强大的查询

到目前为止，您创建的表格并不比 HTML 表格更强大，而且麻烦得多。数据库的乐趣在于使用信息来解决问题。具有讽刺意味的是，数据库工作中最重要的部分通常不是获取数据，而是筛选数据以解决某种问题。

您可能想要列出数据库中所有姓氏以 E 开头的英雄，或者也许有人把一架牦户飞艇停在了您的停车位里，您需要知道司机是谁。您可能还希望按特殊能力对列表进行排序，或者只列出车辆。

所有这些（诚然是牵强的）示例都涉及从原始数据中提取子集。SELECT 语句是 SQL 的主力。

- 1. 单击 SQL 选项卡以在 phpMyAdmin 中获取查询屏幕。
- 2. 输入查询语句。
- 3. 单击 Go 按钮以查看查询结果。

您已经见过此命令的最简单形式，即获取表中的所有数据，如下所示：

```
SELECT * FROM hero;
```

图 9.19 显示了 SELECT 语句在此形式下对 hero 表的操作。

![](img/0491b556bd59d854a92ff3f00714cc3a_372_0.png)

图 9.19 SELECT 语句的结果。

phpMyAdmin 是一种用于试验 SELECT 语句的绝佳工具，因为您可以手动编写实际 SQL，并在非常整洁的格式中立即看到结果。如果您不想（或无法）使用 phpMyAdmin，可以直接在 MySQL 中进行相同的实验。它也能工作，但结果格式为文本，并不总是那么容易查看。

SELECT 语句非常强大，因为它可以提取数据子集，仅返回请求的字段和记录。向数据库提问的这一过程通常称为查询。请注意，phpMyAdmin 有时会向查询中添加元素（尤其是 LIMIT 信息）。这提高了查询的效率，但不会从根本上改变查询。

### 限制列

您可能不想要表中的所有字段。例如，您可能只想要列表中每个人的姓名和武器。您可以使用以下 SELECT 语句来指定这一点，如图 9.20 所示：

```
SELECT name, weapon
FROM hero;
```

![](img/0491b556bd59d854a92ff3f00714cc3a_373_0.png)

对于 hero 列表这样简单的数据库来说，这似乎是一个愚蠢的功能。然而，您经常会遇到字段众多的极其复杂的表格，并且只需要筛选其中几个字段。例如，我使用数据库来跟踪学生指导对象。每个学生的信息包含大量数据，但我可能只想要姓名和电子邮件地址列表。隔离所需字段的能力是从数据库中获取有用信息的一种方法。

查询结果看起来很像一个新表。您可以将查询结果视为临时表。

### 使用 WHERE 子句限制行

除了限制查询返回的列之外，您可能还感兴趣限制行数。例如，您可能会遇到一个只能被激光笔击败的邪恶反派。图 9.21 所示的查询说明了一个解决这一难题的查询。

![](img/0491b556bd59d854a92ff3f00714cc3a_374_0.png)

**图 9.21**
如果您知道如何设置查询，可以获得非常具体的结果。在此示例中，查询仅选择拥有激光笔的英雄。

此代码仅返回匹配特定条件的行：

```
SELECT *
FROM hero
WHERE weapon = 'Laser Pointer';
```

### 使用 WHERE 子句添加条件

查询中的 WHERE 语句指定您想要查看的行。此子句允许您指定条件。数据库管理器检查表中的每条记录。如果该记录的条件为 TRUE，则将其包含在结果集中。WHERE 子句中的条件与 PHP 代码中的条件类似，但不完全相同。在 SQL 中使用这些符号：

- 对于相等性，使用单个等号 (=)。
- 将文本元素用单引号 ('') 括起来。
- 使用 <、>、<= 或 >= 以及 != 条件来限制搜索。

比较运算符对于数值数据（如整数和实数）很容易理解。语言将如何处理文本比较则不太明显。SQL 已制定了一些标准规则，但每种实现可能略有不同。SQL 通常以不区分大小写的方式工作，因此 Yak-Bot 将匹配 yak-bot 或 YAK-BOT。此外，< 和 > 运算符指字母顺序，因此以下语句选择英雄姓名以 A、B 或 C 开头的所有记录：

```
SELECT *
FROM hero
WHERE name < 'D';
```

### 使用 LIKE 子句进行部分匹配

通常您不知道要匹配的字段的确切值。LIKE 子句允许您指定部分匹配。例如，哪些英雄拥有某种超能力？此查询返回能力以 Super 开头的每个英雄：

```
SELECT *
FROM hero
WHERE power LIKE 'Super%';
```

百分号 (%) 可以是通配符，表示任意字符、任意次数。您可以使用 LIKE 子句的变体来查找所有交通方式以字母 B 开头的英雄的信息：

```
SELECT name, transportation
FROM hero
WHERE transportation LIKE 'B%';
```

您还可以使用下划线字符 (_) 来指定一个字符。

SQL 中简单的通配符支持对于许多目的来说已经足够。如果您喜欢正则表达式，可以使用 REGEXP 子句来指定字段是否匹配正则表达式。这是一个非常强大的工具，但它是 SQL 标准的扩展。它在 MySQL 中工作正常，但并非所有 SQL 数据库都支持它。

### 生成多个条件

您可以使用 AND、OR 和 NOT 关键字组合条件以构建更复杂的表达式。例如，以下代码选择交通方式以 B 开头且能力名称中包含 super 的英雄。

```
SELECT *
FROM hero
WHERE transportation LIKE 'B%'
AND power LIKE '%super%';
```

在构建包含多个表的更复杂数据库时，创建复合表达式非常有用。

### 使用 ORDER BY 子句对结果进行排序

SELECT 语句的另一个实用功能是能够按任何字段对结果进行排序。图 9.22 和 9.23 说明了 ORDER BY 子句如何确定表的排序方式。

![](img/0491b556bd59d854a92ff3f00714cc3a_376_0.png)

图 9.22 此查询显示带有超能力的记录。

ORDER BY 子句允许您确定数据的排序方式。您可以指定任何想要的字段作为排序字段，如图 9.23 所示。添加 DESC 子句以指定数据应按降序排序。

![](img/0491b556bd59d854a92ff3f00714cc3a_377_0.png)

**图 9.23** 按指定列显示排序后的结果。

## 使用 UPDATE 语句更改数据

您可以使用 SQL 修改数据库中的数据。实现此行为的关键是 UPDATE 语句。一个示例有助于理解：

```
UPDATE hero
SET power = 'Super Electric Toe'
WHERE name = 'Lightning Guardian';
```

此代码将 Lightning Guardian 的能力升级为 Super Electric Toe（这大概比普通的 Electric Toe 好得多）。

通常，您应该一次只更新一条记录。您可以使用 WHERE 子句来选择要更新的表中的哪条记录。

## 返回冒险游戏

本章开头介绍的冒险游戏使用 MySQL 和 PHP 代码的组合。您将在第 10 章“在 PHP 中连接到数据库”中了解更多关于 PHP 部分的内容。目前，您已有足够的信息来开始构建构成游戏核心的数据结构。





## 设计数据结构

冒险游戏完全围绕数据展开，结构极其重复。相同的代码反复运行，但作用于数据库的不同部分。我通过绘制主游戏屏幕并思考每个屏幕需要哪些数据元素来启动程序。

你可以看到，我简化了游戏，使每个选择归结为七个元素。每个节点（或决策点）由一个 id（或房间号）、房间名称和当前情况的描述组成。每个节点还包含指针，描述当用户从该节点选择向各个方向移动时会发生什么。例如，如果用户在仓库（节点 3）并选择向东走，他将前往节点 4，该节点代表门口。从节点 3 向南走会将用户带到节点 5，即箱子。该数据结构表示游戏中用户可以去的所有地方。我选择将胜利和失败视为节点，因此游戏中的所有内容都可以封装在表中。

理解这一点至关重要：在纸上创建表格是第一步。一旦你决定了程序需要什么样的数据，就可以思考如何组织这些数据。选择数据库让我拥有极大的控制权，并使处理数据变得相当容易。也许最令人惊奇的是，这个程序只需更改数据库就可以处理完全不同的游戏。我不需要修改一行代码就能让游戏完全不同。我所要做的就是指向另一个数据库或更改数据库。

一旦我决定了数据结构，我就编写了一个 SQL 脚本来创建数据库的初稿。该脚本如下所示：

```
## build Adventure SQL file ## for MySQL ## Andy Harris DROP TABLE IF EXISTS adventure;
CREATE TABLE ADVENTURE ( id int PRIMARY KEY, name varchar(20), description varchar(200), north int, east int, south int, west int );
INSERT INTO adventure values( 0, 'lost', 'You cannot go that way!', 1, 0, 0, 0 );
INSERT INTO adventure values( 1, 'start', 'You are at a submarine yard, looking for the famous Enigma code machine.', 0, 3, 0, 2 );
INSERT INTO adventure values( 2, 'sub deck', 'As you step on the submarine deck, a guard approaches you. Your only choice is to jump off the sub before you are caught.', 15, 15, 15, 15 );
INSERT INTO adventure values( 3, 'warehouse', 'You wait inside the warehouse. You see a doorway to the east and a box to the south.', 0, 4, 5, 0 );
INSERT INTO adventure values(
4, 'doorway', 'You walked right into a group of guards. It does not look good...', 0, 19, 0, 15 );
INSERT INTO adventure values(
5, 'box', 'You crawl inside the box and wait. Suddenly, you feel the box being picked up and carried across the wharf!', 6, 0, 0, 7 );
INSERT INTO adventure values(
6, 'wait', '...You wait until the box settles in a dark space. You can move forward or aft....', 8, 0, 9, 0 );
INSERT INTO adventure values(
7, 'jump out', 'You decide to jump out of the box, but you are cornered at the end of the wharf.', 15, 19, 15, 15 );
INSERT INTO adventure values(
8, 'forward', 'As you move forward, two rough sailors grab you and hurl you out of the conning tower.', 15, 15, 15, 15 );
INSERT INTO adventure values(
9, 'aft', 'In a darkened room, you see the Enigma device. How will you get it out of the sub?', 13, 11, 10, 12 );
INSERT INTO adventure values(
10, 'signal on Enigma', 'You use the Enigma device to send a signal. Allied forces recognize your signal and surround the ship when it surfaces', 14, 0, 0, 0 );
INSERT INTO adventure values(
11, 'shoot your way out', 'A gunfight on a submerged sub is a bad idea...', 19, 0, 0, 0 );
INSERT INTO adventure values(
12, 'wait with Enigma', 'You wait, but the sailors discover that Enigma is missing and scour the sub for it. You are discovered and cast out in the torpedo tube.', 15, 0, 0, 0 );
INSERT INTO adventure values(
13, 'replace Enigma and wait','You put the Enigma back in place and wait patiently, but you never get another chance. You are discovered when the sub pulls in to harbor.', 19, 0, 0, 0 );
INSERT INTO adventure values(
14, 'Win', 'Congratulations! You have captured the device and shortened the war!', 1, 0, 0, 0 );
INSERT INTO adventure values(
15, 'Water', 'You are in the water. The sub moves away. It looks bad...', 19, 0,
0, 0 );
INSERT INTO adventure values( 16,'','', 0, 0, 0, 0 );
INSERT INTO adventure values( 17,'','', 0, 0, 0, 0 );
INSERT INTO adventure values( 18,'','', 0, 0, 0, 0 );
INSERT INTO adventure values( 19, 'Game Over', 'The game is over. You lose.', 1,
0, 0, 0 );
SELECT id, name, north, east, south, west FROM adventure;
SELECT id, description
FROM adventure;
```

我是手写这段代码的，但我也同样可以使用 phpMyAdmin 来设计它。请注意，我创建了表格，插入了值，并编写了几条 SELECT 语句来检查这些值。即使我使用 phpMyAdmin 之类的工具构建了数据库，我也喜欢拥有一个创建数据库的脚本，因为在编写本章代码时，我多次搞乱了这个数据库。拥有一个可以立即重建数据库、毫不费力的脚本非常方便。

## 摘要

虽然你在本章没有编写任何 PHP 代码，但你确实学习了如何使用 SQL 语言创建基本数据结构。你学习了如何使用 MySQL 控制台创建和使用数据库，以及如何使用 SELECT 语句从数据库中返回数据。你知道如何修改 SELECT 语句以获得更具体的结果。你知道 phpMyAdmin 如何简化 MySQL 数据库的创建和操作。你为冒险游戏构建了一个数据结构。

## 挑战

- 1. 设计一个数据库。从简单的电话列表开始。
- 2. 在 SQL 中创建你的数据库。
- 3. 编写一个批处理程序来创建和填充你的数据库。
- 4. 使用 phpMyAdmin 操作你的数据库，并以其他格式查看其结果。

## 在 PHP 中连接数据库

在讨论了这么多数据库之后，你可能渴望将数据库连接到你的 PHP 程序。PHP 以其无缝的数据库集成而闻名，尤其是与 MySQL。从 PHP 内部连接到 MySQL 数据库实际上非常容易。一旦建立了连接，你就可以向数据库发送 SQL 命令，并将结果作为可在 PHP 程序中使用的数据接收。

到本章结束时，你将构建第 9 章“使用 MySQL 创建数据库”开头展示的冒险游戏。如你所见，如果数据设计良好，编程并不难。具体来说，你将学习如何：

- 从 PHP 内部获取到 MySQL 数据库的连接
- 使用特定数据库
- 向数据库发送查询
- 解析查询结果
- 检查数据错误
- 从数据结果构建 HTML 输出

## 连接到英雄数据库

为了展示数据库连接的工作原理，我构建了一个简单的 PHP 程序，用于返回你在第 9 章中创建的 hero 数据库中的所有值。图 10.1 说明了 showhero PHP 程序。

![](img/0491b556bd59d854a92ff3f00714cc3a_383_0.png)

我决定回到这个更简单的数据库，而不是更复杂的冒险游戏。在学习新概念时，最好先使用最简单的环境，然后再转向更复杂的情况。冒险数据库包含大量信息，记录之间的引用方式很复杂。使用更简单的数据库，我确信自己在处理必然会有其自身复杂性的生产数据库之前，已经理解了数据连接的基础知识。

![](img/0491b556bd59d854a92ff3f00714cc3a_383_1.png)

图 10.1
该程序从数据库中检索英雄数据。

这是生成此页面的代码：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Show Heroes</title>
</head>
<body>
```



```php
<h1>Show Heroes</h1>
<p>
<?php
//make the database connection
$conn = mysql_connect("localhost", "user", "password") or die (mysql_error());
mysql_select_db("ph6", $conn);
$sql = "SELECT * FROM hero";
$result = mysql_query($sql, $conn) or die(mysql_error());

while($row = mysql_fetch_assoc($result)){
foreach ($row as $name => $value){
print "$name: $value <br />\n";
} // end foreach
print "<br /> \n";
} // end while
?>
</p>
</body>
</html>
```

浏览一下代码，你会发现它大部分都很熟悉，只是有几个以 mysql_ 开头的新函数。这些函数允许访问 MySQL 数据库。如果你浏览 PHP 文档，你会看到针对几种其他类型数据库（包括 Oracle、Informix、mSQL 和 ODBC）的非常相似的函数。无论你使用哪种数据库，连接和使用其他数据库的过程基本上都是一样的。

![](img/0491b556bd59d854a92ff3f00714cc3a_384_0.png)

本章介绍连接 MySQL 数据库的过程。如果你改用 SQLite，请参阅我网站 www.aaharrisbooks.net 上的文档，了解如何修改本章代码以适用于该替代数据库。概念完全相同，但某些细节会有变化。

## 获取连接

第一项工作是在你的 PHP 程序和 MySQL 服务器之间建立连接。你可以连接到有权使用的任何服务器。mysql_connect 函数在 MySQL 和 PHP 之间安排通信链接。以下是 showHero 程序中的连接语句：

```php
$conn = mysql_connect("localhost", "user", "password") or die (mysql_error());
```

mysql_connect() 函数需要三个参数：

- 服务器名称。服务器名称是你要连接的 MySQL 服务器的名称或 URL。（如果你的 PHP 和 MySQL 服务器位于同一台机器上，这通常是 localhost，这种情况很常见。）服务器名称还可以包含端口号，例如 "localhost:3306"。你可能需要咨询服务器管理员，以确定程序应使用的确切服务器和端口号。
- 用户名。MySQL 中的用户名。大多数数据库软件包都有用户账户。
- 密码。与通过用户名标识的 MySQL 用户关联的密码。

![](img/0491b556bd59d854a92ff3f00714cc3a_385_0.png)

如果你在某个服务器上运行此代码，可能需要更改用户名和密码字段。我使用了默认值，以帮助你了解连接的各个部分，但在生产服务器上尝试此代码时，必须更改为你的用户名和密码。这些值在最初设置数据库服务器时确定。有关设置 XAMPP 的详细信息，请参阅第 1 章。

你可以使用登录 MySQL 时使用的相同用户名和密码，你的程序将拥有与你相同的所有访问权限。当然，你可能希望为程序设置更受限的访问权限。为程序用户创建一个仅拥有适当权限的特殊账户。

mysql_connect() 函数返回一个指向数据库连接的整数。你可以将此标识符视为类似于在第 6 章“使用文件”中学到的文件指针。数据连接应存储在变量中——我通常使用类似 $conn 的变量——因为许多其他数据库函数需要访问该连接。

语句中的 or die() 部分是一个特殊函数，如果出错，它会以特定错误结束程序。MySQL 的错误消息与 PHP 不同，因此如果出错，你需要询问 MySQL 出了什么问题。mysql_error() 函数报告最后一个 MySQL 错误。如果连接出现问题，代码会说明出了什么问题。每次连接数据库时使用 die 机制都是个好主意，以便在出错时获得一些有用信息。

## 现实世界中

数据库安全是一个重要且具有挑战性的问题。你可以做一些简单的事情来保护数据免受大多数黑客的攻击。第一点是，在发布代码时模糊处理你的用户名和密码信息。我已从此处显示的代码中删除了我的用户名和密码信息。在练习环境中，你可以将这些值留空，但要确保没有允许访问你数据的宽松代码。如果你需要发布代码（例如，在课堂情况中），请务必将密码更改为非真实密码的内容。

## 选择数据库

数据连接可以连接到多个数据库。`mysql_select_db()` 函数允许你选择一个数据库。`mysql_select_db()` 函数的工作方式就像 SQL 内部的 `USE` 命令一样。`mysql_select_db()` 函数需要数据库名称和数据连接。如果无法连接到指定数据库，该函数将返回值 `FALSE`。

## 创建查询

创建查询非常简单。`showHero.php` 中的相关代码如下所示：

```php
//create a query
$sql = "SELECT * FROM hero";
$result = mysql_query($sql, $conn) or die(mysql_error());
```

![](img/0491b556bd59d854a92ff3f00714cc3a_386_0.png)

在 SQL 控制台或 phpMyAdmin 中输入的 SQL 命令需要分号。当你的 PHP 程序向 DBMS 发送命令时，分号会自动添加，因此你不应在 SQL 命令末尾加分号。当然，你将这些命令分配给 PHP 代码的一行，该行有自己的分号。（哎呀！）

`mysql_query()` 函数允许你通过连接向数据库传递 SQL 命令。你可以使用 `mysql_query()` 向数据库发送任何 SQL 命令，包括表创建语句、更新和查询。数据库返回一个称为结果集的特殊元素。如果 SQL 命令是查询，结果变量将保存指向数据的指针，该数据将在下一步中拆解。如果是数据定义命令（用于创建和修改表的命令），结果对象通常包含与操作成功或失败相关的字符串。

与连接语句一样，`mysql_query()` 也有很大的出错可能性。使用 `or die` 机制可以获取程序失败时可能出错的准确信息。

## 检索数据

有多种方法可以从 $result 变量中提取数据。最简单的方法是将数据视为关联数组的形式。

```php
while($row = mysql_fetch_assoc($result)){
    foreach ($row as $name => $value){
        print "$name: $value <br />\n";
    } // end foreach
    print "<br />\n";
} // end while
```

mysql_fetch_assoc() 命令从结果中检索下一条记录，并将其存储在关联数组中。在此示例中，我将记录传递给名为 $row 的数组变量。如果没有更多行可获取，$row 将为 false，循环将结束。

在 while 循环内部，设置一个 foreach 循环来处理当前记录中的所有字段。以列表形式打印名称和值很容易，因此我在这个简单示例中就是这样做的。

## 在 HTML 表中检索数据

HTML 表非常适合显示数据。你可以制作程序的一个变体，以漂亮的表格形式打印数据，如图 10.2 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_387_0.png)

图 10.2 中展示的 showHeroTable.php 程序与更简单的 showHero.php 非常相似，只是它（显然）创建了一个表。

## 以下是代码概览：

```php
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Show Heroes</title>
</head>
<body>
<h1>Show Heroes</h1>
<?php
//make the database connection
$conn = mysql_connect("localhost", "user", "password") or die (mysql_error());
mysql_select_db("ph6", $conn);
//create a query
$sql = "SELECT * FROM hero";
$result = mysql_query($sql, $conn) or die(mysql_error());
print "<table border = \"1\">\n";
//get field names
print "<tr>\n";
while ($field = mysql_fetch_field($result)){
print " <th>$field->name</th>\n";
} // end while
print "</tr>\n";
//get row data as an associative array
while ($row = mysql_fetch_assoc($result)){
print "<tr>\n";
//look at each field
foreach ($row as $col=>$val){
print " <td>$val</td>\n";
} // end foreach
print "</tr>\n";
```





```
// end while

print "</table>\n";
?>
</body>
</html>
```

## 获取字段名

我正在将数据打印到 HTML 表中。我可以手动创建表头，因为我知道所有字段是什么，但最好直接从查询中获取字段信息。你并不总是知道某个特定查询会返回哪些字段。下面这段代码处理此任务：

```
print "<table border = \"1\">\n";

// get field names
print "<tr>\n";
while ($field = mysql_fetch_field($result)){
    print " <th>$field->name</th>\n";
} // end while
print "</tr>\n\n";
```

mysql_fetch_field() 函数将查询结果作为其唯一参数。然后它获取下一个字段并将其存储在 $field 变量中。如果结果中没有剩余字段，该函数返回 FALSE 值。这使得字段函数也可用作条件语句。

$field 变量实际上是一个对象。你在第 7 章“使用对象编写程序”中构建了一个自定义对象。在这里，$field 对象很像关联数组。它有若干属性（可以视为字段属性）。字段对象具有若干属性，如表 10.1 所示。

| 属性 | 特性 |
|---|---|
| max_length | 字段长度；在 VARCHAR 字段中尤其重要 |
| name | 字段名 |
| primary_key | 如果字段是主键，则为 TRUE |
| table | 该字段所属表的名称 |
| type | 该字段的数据类型 |

字段对象最常见的用途是确定查询中所有字段的名称。其他属性在某些情况下可能很有用。你可以查看随 MySQL 发行版附带的 MySQL 帮助中的完整属性列表，或在线访问 http://www.mysql.com。

你使用面向对象语法来引用对象的属性。请注意，我将 $field->name 打印到了 HTML 表中。此语法仅引用字段对象的 name 属性。目前，将其视为一个花哨的关联数组是比较准确的。

## 解析结果集

代码的其余部分检查结果集。让我们回顾一下：

```
```php
//get row data as an associative array
while ($row = mysql_fetch_assoc($result)){
    print "<tr>\n";
    //look at each field
    foreach ($row as $col=>$val){
        print " <td>$val</td>\n";
    } // end foreach
    print "</tr>\n\n";
} // end while
```
```

print "</table>\n";

mysql_fetch_assoc() 函数从结果集中获取下一行。它需要一个结果指针作为参数，并返回一个关联数组。

![](img/0491b556bd59d854a92ff3f00714cc3a_390_0.png)

有许多相关函数可用于从结果集中提取一行。mysql_fetch_object() 将一行存储为对象，类似于 mysql_fetch_fields() 函数的做法。mysql_fetch_array() 函数获取一个数组，该数组可以作为普通数组、关联数组或两者兼用。我倾向于使用 mysql_fetch_assoc()，因为我认为对于不熟悉面向对象语法的人来说，这是最直接的方法。当然，你可以随意研究这些其他函数，如果它们对你更有意义，请使用它们。

如果结果集中没有剩余行，mysql_fetch_assoc() 返回 FALSE 值。mysql_fetch_assoc() 函数调用常用作 while 循环的条件（就像我在这里用来获取结果集中每一行一样）。每一行代表最终 HTML 表中的一行，因此我在 while 循环内部打印开始新行的 HTML 代码。

获取一行后，它被存储为关联数组。你可以使用标准 foreach 循环来操作此数组。我将每个元素分配给 $col 和 $val 变量。实际上，在这种情况下我不需要 $col，但拥有它很方便。在 foreach 循环内部，我放置了代码以在表格单元格中打印当前字段。

## 返回 AdventureGame 程序

在第 9 章末尾，你为一个冒险游戏创建了数据库。既然你知道如何将 PHP 程序连接到 MySQL 数据库，你就可以开始编写游戏本身了。

## 连接到 Adventure 数据库

构建数据库后，我编写的第一个 PHP 程序是与数据库建立最简单的连接。我想确保所有数据都正确。

简单程序的输出如图 10.3 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_391_0.png)

图 10.3 首先快速查看数据，以确保连接正常工作。

该程序的代码如下：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Show Adventure</title>
</head>
<body>
<p>
<?php
$conn = mysql_connect("localhost", "user", "password") or die(mysql_error());
$select = mysql_select_db("pbh6", $conn);
$sql = "SELECT * FROM adventure";
$result = mysql_query($sql) or die(mysql_error());
while ($row = mysql_fetch_assoc($result)){

	foreach($row as $key=>$value){
		print "$key: $value<br />\n";
	} // end foreach
	print "<br />\n";

} // end while
?>
</p>
</body>
</html>
```

这个简单的程序建立了连接，并确保一切都按我预期的方式存储。每当我编写数据程序时，我通常会写类似这样的东西来快速遍历我的数据，以确保一切正常工作。在确定基本连接正常之前，继续前进没有意义。

## 显示一个片段

实际游戏玩法包括反复调用 showSegment.php 程序，如图 10.4 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_393_0.png)

该程序以段 ID 作为唯一输入，然后使用该数据基于数据库记录构建页面。唯一的惊喜是这个程序的代码有多简单。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Show Adventure</title>
<link rel = "stylesheet"
      type = "text/css"
      href = "showSegment.css" />
</head>
<body>
//connect to database
$conn = mysql_connect("localhost", "user", "password") or die(mysql_error());
//get input
$room = filter_input(INPUT_POST, "room");
$room = mysql_real_escape_string($room);

if (empty($room)){
    $room = 1;
} // end if

//prepare the query
$select = mysql_select_db("ph_6", $conn);
$sql = "SELECT * FROM adventure WHERE id = '$room'";
$result = mysql_query($sql) or die(mysql_error());
$mainRow = mysql_fetch_assoc($result);
$theText = $mainRow["description"];

$mainRow = mysql_fetch_assoc($result);
$theText = $mainRow["description"];

$northButton = buildButton("north");
$eastButton = buildButton("east");
$westButton = buildButton("west");
$southButton = buildButton("south");
$roomName = $mainRow["name"];

print <<<HERE
<h1>$roomName</h1>
<form method = "post"
     action = "">
<table border = "1">
<tr>
<td></td>
<td>$northButton</td>
<td></td>
</tr>

<tr>
<td>$eastButton</td>
<td>$theText</td>
<td>$westButton</td>
</tr>

<tr>
<td></td>
<td>$southButton</td>
<td></td>
</tr>

</table>
<p>
<input type = "submit"
       value = "go"
       id = "btnSubmit" />
</p>
</form>
```

```
HERE;

function buildButton($dir){
    //builds a button for the specified direction
    global $mainRow, $conn;
    $newID = $mainRow[$dir];
    $query = "SELECT name FROM adventure WHERE id = $newID";
    $result = mysql_query($query, $conn);
    $row = mysql_fetch_assoc($result);
    $roomName = $row['name'];

    $buttonText = <<<HERE
    <input type = "radio"
           name = "room"
           value = "$newID" />$roomName

HERE;

    return $buttonText;

} // end build button
?>
</body>
</html>
```

## 从表单中获取房间号

该程序旨在显示冒险中一个“房间”的所有信息。房间号来自表单的先前版本。使用 HTML 表单的数据来创建查询非常常见。然而，这里存在很大的潜在问题。不道德的用户可以向表单发送垃圾指令，可能在你的权限下向数据库发送命令。这种恶作剧被称为 SQL 注入攻击。显然，你不希望黑客篡改你的数据库，因此你需要采取一两项安全措施。有两种主要方法可以保护自己免受这种麻烦：

- 使用 POST 机制。当你的程序使用 GET 机制时，坏人很容易更改参数。（好人也会使用这个技巧；我在上一章中就用过。）但是，如果你的程序要求数据通过 POST 机制发送，坏人就需要做更多工作（基本上是编写一个像你的表单一样的表单）才能做坏事。你并不总能阻止恶意行为，但你可以让造成麻烦变得更困难，这是一个好的开始。

- 转义所有将在查询中使用的字符串。SQL 注入是一个足够大的问题，以至于 PHP 内置了防御机制。mysql_real_escape_string() 函数接受来自用户输入的字符串并对其进行清理，确保 SQL 注入中使用的任何狡猾技巧都无法通过。

我的代码使用 POST 机制从表单中检索数据。然后它使用 mysql_real_escape_string() 函数来清理输入。如果没有输入（因为这是第一次来这里），$room 的值将设置为 1。

```
//connect to database
$conn = mysql_connect("localhost", "user", "password") or die(mysql_error());
$room = filter_input(INPUT_POST, "room");
$room = mysql_real_escape_string($room);
if (empty($room)){
    $room = 1;
} // end if
```

无论如何，当这段代码片段执行完毕时，$room 将包含一个干净、安全的值，可以作为查询的一部分使用，无需担心注入。（这听起来甚至很糟糕，不是吗？）mysql_real_escape_string() 函数需要一个有效的连接，因此请确保在建立数据连接后再调用此函数。





## 创建数据连接

数据连接采用通常的方式。

```php
//prepare the query
$select = mysql_select_db("ph_6", $conn);
$sql = "SELECT * FROM adventure WHERE id = '$room'";
$result = mysql_query($sql) or die (mysql_error());
```

然后我建立一个普通的数据库连接，并选择与当前房间编号相关的记录。该查询将作为关联数组存储在 $mainRow 变量中。

除非先将字符串通过 mysql_real_escape_string() 函数处理，否则不要将用户输入的变量插入到 SQL 查询中。运行未经检查的值会使你面临 SQL 注入攻击的风险。

## 为代码生成变量

程序的大部分内容将当前记录的 HTML 写入屏幕。为了简单起见，我为可能棘手的内容创建了一些变量。

```php
$mainRow = mysql_fetch_assoc($result);
$theText = $mainRow["description"];
$northButton = buildButton("north");
$eastButton = buildButton("east");
$westButton = buildButton("west");
$southButton = buildButton("south");
$roomName = $mainRow["name"];
```

我将当前行的 description 字段存储到名为 $theText 的变量中。我为房间名称也创建了类似的变量。

## 现实世界中

严格来说，没有必要将 description 字段存储在变量中。我发现，插入关联数组的值可能有点棘手。一般来说，如果我要插入某个关联值，我喜欢先将其复制到某个临时变量中。这样做简单得多。

按钮变量有点不同。我决定为用户可能前往的每个位置创建一个 HTML 单选按钮。我使用名为 buildButton() 的自定义函数来创建每个按钮。

## 编写 buildButton() 函数

构建按钮的过程足够重复，值得编写一个函数。每个按钮都是一个对应方向的单选按钮。单选按钮的值来自当前记录中相应方向字段的值。如果当前记录的 north 字段是 12（意味着如果用户向北走，加载记录 12 的数据），则单选按钮的值应为 12。

更棘手的是获取适当的标签。当前记录中仅存储下一个房间的 ID。如果要显示房间名称，必须再次查询数据库。buildButton() 函数正是如此：

```php
function buildButton($dir){
//builds a button for the specified direction
global $mainRow, $conn;
$newID = $mainRow[$dir];
//print "newID is $newID";
$query = "SELECT name FROM adventure WHERE id = $newID";
$result = mysql_query($query, $conn);
$row = mysql_fetch_assoc($result);
$roomName = $row["name"];

$buttonText = <<< HERE
<input type = "radio"
name = "room" />$roomName
value = "$newID" />$roomName

HERE;

return $buttonText;

} // end build button
```

该函数遵循以下步骤：

- 借用 $mainRow 数组（包含本页面主要记录的值）和 $conn 中的数据连接。
- 从 $mainRow 数组中提取此按钮的 ID 并将其存储在局部变量中。buildButton() 函数需要将方向名称作为参数传入。此方向应为某个方向字段的字段名。
- 重复查询创建过程，构建仅请求与新 ID 关联的行的查询。
- 从该数组中提取房间名称。完成此操作后，构建单选按钮文本就很容易了。单选按钮名为 room，因此下次调用此程序时，$room 变量将对应用户选择的单选按钮。

当然，这一切都假设数据库中的数据是正确的。如果数据库中存在错误的值，程序将无法正常工作。它可能会崩溃，可能会将用户发送到错误的房间，或者最终出现空白屏幕。请务必彻底测试你的数据。

## 完成 HTML

剩下的就是向表单添加一个提交按钮并关闭表单和 HTML。令人惊讶的是，仅此而已。仅这段代码就足以让用户玩这个游戏。设置数据结构需要一些努力，但之后你只需提供指向第一条记录的链接（不带任何参数调用 showSegment.php）。程序将不断调用自身。

## 查看和选择记录

我想你可以到此为止，因为游戏已经可以运行，但这种结构真正出色的地方在于其灵活性。创建一个允许你添加和修改记录的编辑器并不需要多少工作。

这实际上需要三个不同的 PHP 程序。第一个（如图 10.5 所示）会打印整个游戏的摘要，并允许用户编辑任何节点。

![](img/0491b556bd59d854a92ff3f00714cc3a_400_0.png)

图 10.5 listSegments.php 程序列出所有数据，并允许用户选择要编辑的记录。

listSegments.php 程序的代码实际上与你之前看到的 showAdventure.php 程序非常相似。它只是稍微整理了一下，将数据放入表格中，并在用户选择要修改的记录时提供一个表单来调用编辑器。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<link rel = "stylesheet"
type = "text/css"
href = "listSegments.css" />
<title>List Segments</title>
</head>
<body>
<h1>List Segments</h1>
<?php
connect();

$sql = "SELECT * FROM adventure";
$result = mysql_query($sql) or die(mysql_error());

while ($row = mysql_fetch_assoc($result)){
    print <<<HERE
    <form action = "editSegment.php"
        method = "post">
    <table border = "1">

HERE;
    // print "<table border = \"1\">\n";

    foreach($row as $key=>$value){
        //print "$key: $value<br>\n";
        $roomNum = $row["id"];
        print <<<HERE
    <tr>
        <th>$key</th>
        <td>$value</td>
    </tr>

HERE;
    } // end foreach
    print <<<HERE
    <tr>
        <td colspan = "2">
        <input type = "hidden"
            name = "room"
            value = "$roomNum" />
        <button type = "submit">
        edit this room
        </button>
        </td>
    </tr>
    </table>

</form>
HERE;
} // end while

function connect(){
global $conn, $Select;
$conn = mysql_connect("localhost", "root", "xfdaio") or die(mysql_error());
$Select = mysql_select_db("ph_6", $conn);
} // end function

?>
</body>
</html>
```

整个程序包含在一个表单中，激活时会调用 editSegment.php。程序打开数据连接并从数据库中提取所有元素。它在 HTML 表格内为每条记录构建一个表单。每个表单都有一个带有房间号的隐藏字段和一个提交按钮。

![](img/0491b556bd59d854a92ff3f00714cc3a_402_0.png)

这是一个非常巧妙的技巧，而且很好用。一个网页上可以有任意数量的表单。只有提交的那个表单才算数。因此，尽管我的表单中并没有太多信息（只有房间号），但只有被激活的表单中的房间号才会传递到下一个程序。

## 编辑记录

当用户从 listSegments.php 中选择一条记录后，editSegment.php 程序（如图 10.6 所示）就会启动。

重要的是要理解，editSegment 程序并不会实际更改数据库中的记录。相反，它会打开一个包含请求记录当前值的表单，并允许用户确定新值。editSegment 页面是另一个表单。当用户提交此表单时，控制权将传递给另一个实际修改数据库的程序。editSegment 的代码与以游戏模式显示片段的代码非常相似。主要区别在于，所有记录数据都放入可编辑字段中。

![](img/0491b556bd59d854a92ff3f00714cc3a_403_0.png)

图 10.6 editSegment.php 程序显示请求记录的数据，并允许用户操作这些数据。

请仔细查看游戏开发者如何为每个位置选择要进入的房间。下拉菜单显示所有现有房间名称。这种设备允许游戏开发者直接使用房间名称，尽管数据库更关注房间号。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<link rel = "stylesheet"
type = "text/css"
href = "listSegments.css" />
<title>Edit Segment</title>
<style type = "text/css">
body {
color:red
}
td {
color: white;
background-color: blue;
width: 20%;
```





height: 5em;
text-align: center;
}
</style>
</head>
<body>
<?php
$room = filter_input(INPUT_POST, "room");
$room = mysql_escape_string($room);
if (empty($room)){
    $room = 0;
} // end if
```

//connect to database
connect();

```php
$sql = "SELECT * FROM adventure WHERE id = '$room'";
$result = mysql_query($sql) or die(mysql_error());
$mainRow = mysql_fetch_assoc($result);
$theText = $mainRow["description"];
$roomName = $mainRow["name"];
$northList = makeList("north", $mainRow["north"]);
$westList = makeList("west", $mainRow["west"]);
$eastList = makeList("east", $mainRow["east"]);
$southList = makeList("south", $mainRow["south"]);
$roomNum = $mainRow["id"];
```

```php
print <<<HERE
<form action = "saveRoom.php"
method = "post">
<table border = "1">
<tr>
<td colspan = "3">
Room # $roomNum:
<input type = "text"
name = "name"
value = "$roomName" />
<input type = "hidden"
       name = "id"
       value = "$roomNum" />
</td>
</tr>

<tr>
<td></td>
<td>$northList</td>
</td>
</tr>

<tr>
<td>$westList</td>
<td>
<textarea rows = "5"
          cols = "30"
          name = "description">$theText</textarea>
</td>
<td>$eastList</td>
</tr>

<tr>
<td></td>
<td>$southList</td>
</td>
</tr>

<tr>
<td colspan = "3">
<input type = "submit"
       value = "save this room" />
</td>
</tr>
</table>
</form>
HERE;

function makeList($dir, $current){
//make a list of all the places in the system

//how do I indicate the currently selected item?

global $conn;

$listCode = "<select name = \"$dir\">\n";
$sql = "SELECT id, name FROM adventure";
$result = mysql_query($sql);
$rownum = 0;

while ($row = mysql_fetch_assoc($result)){
    $id = $row["id"];
    $placeName = $row["name"];
    $listCode .= " <option value = \"$id\">";

    //select this option if it's the one indicated
    if ($rownum == $current){
        $listCode .= " selected = \"selected\"\n ";
    } // end if

    if ($placeName == ""){
        $placeName = "&nbsp;";
    } // end if

    $listCode .= ">$placeName</option>\n";
    $rownum++;
} // end while

$listCode .= "</select>\n";
return $listCode;
} // end makelist
```

```php
function connect(){
    $conn = mysql_connect("localhost", "root", "xfdaio") or die(mysql_error());
    $select = mysql_select_db("ph_6", $conn);
} // end function
?>
</body>
</html>

## 生成变量

在标准数据库连接之后，代码会创建若干变量。其中一些变量（$theText、$roomName 和 $roomNum）是关联数组的简化形式。另一组变量是 makeList() 函数的返回值。该函数的作用是返回一个包含数据库中每个片段房间名称的 HTML 列表框。列表框的设置方式是，与指定字段关联的房间号将作为默认值。

## 输出 HTML 代码

程序的核心部分由一条大型 print 语句组成，用于生成 HTML 代码。在此示例中，代码是一个包含在表单中的大型表格。记录中的每个字段都有一个关联的表单元素。当用户提交此表单时，应包含更新数据库中记录所需的所有数据。

用户不应能够直接编辑的唯一元素是房间号。它存储在隐藏字段中。方向房间号在列表框中编码。所有其他数据都位于命名适当的文本框中。

## 创建列表框

构建列表框需要稍加思考。

makeList() 函数需要两个参数。$dir 参数保存当前列表框的方向字段名。$current 保存当前记录中该特定字段当前选定房间的信息。数据库连接处理程序 $conn 是唯一的全局变量。变量 $listCode 保存返回给主程序的列表框的实际 HTML 代码。

该函数向数据库发出查询以请求所有房间名称。每个名称在适当的时间与相应的数值一起添加到列表框代码中。每当记录号与记录的当前值对应时，HTML 代码会指定该项应为列表框中的选定项。

请注意，如果 $placeName 变量为空，我会将其替换为特殊值 "&nbsp;"，以防止出现关于空选项标签的警告。

## 将更改提交到数据库

还需要一个程序。editSegment.php 程序允许用户编辑数据。完成后，用户提交表单，该表单会调用 saveRoom.php 程序，如图 10.7 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_408_0.png)

图 10.7
该程序从 editSegment.php 代码获取信息，并使用它来构建更新 SQL 查询。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>SaveRoom.php</title>
</head>
<body>
```

```php
<?php
//Once a room has been edited by editSegment, this program
//updates the database accordingly.
//connect to database
$conn = mysql_connect("localhost", "root", "xfdaio") or die(mysql_error());
$select = mysql_select_db("ph6", $conn);
//pull data from form
$name = filter_input(INPUT_POST, "name");
$description = filter_input(INPUT_POST, "description");
$north = filter_input(INPUT_POST, "north");
$east = filter_input(INPUT_POST, "east");
$south = filter_input(INPUT_POST, "south");
$west = filter_input(INPUT_POST, "west");
$id = filter_input(INPUT_POST, "id");

//clean up all data
$name = mysql_real_escape_string($name);
$description = mysql_real_escape_string($description);
$north = mysql_real_escape_string($north);
$east = mysql_real_escape_string($east);
$south = mysql_real_escape_string($south);
$west = mysql_real_escape_string($west);
$id = mysql_real_escape_string($id);

$sql = <<< END

UPDATE adventure
SET
name = '$name',
description = '$description',
north = $north,
east = $east,
south = $south,
west = $west
WHERE
id = $id;

END;

print "<pre>$sql</pre> \n";

$result = mysql_query($sql) or die(mysql_error());
if ($result){
print "<h3>Your room updated successfully</h3>\n";
print "<p><a href = \"listSegments.php\">view the rooms</a></p>\n";
} else {
print "<h3>There was a problem with the database</h3>\n";
} // end if
?>
</body>
</html>
```

该程序以标准数据库连接开始。

它还从之前的表单中提取所有数据，并使用 mysql_real_escape_string() 进行清理。

然后它构建一个 UPDATE SQL 语句。该语句非常简单，因为所有工作都在之前的程序中完成。然后我只需将查询应用于数据库并检查结果。UPDATE 语句不会像 SELECT 语句那样返回记录集。相反，如果无法处理命令，它将返回值 FALSE。如果更新请求成功，我会通知用户并提供指向 listSegments 程序的链接。如果出现问题，我会向用户提供一些（并不十分有用）的反馈。请注意，我为了自身目的显示了查询，但在程序的最终版本中，我会向用户隐藏这些信息。

## 摘要

在本章中，你学习了如何从 PHP 程序连接到 MySQL 数据库。你学习了如何建立数据库连接、构建查询并将该查询传递给数据库。你发现了如何将数据检索到记录中，如何将这些记录解析为字段-值对，以及向用户显示数据的多种方式。

你结合这些技能创建了一个有趣且可扩展的游戏。

- 1. 向冒险生成器添加一个新房间命令。提示：考虑一下我在第 6 章的测验机程序中是如何创建新测试的。
- 2. 编写 PHP 程序以查看、添加和编辑电话列表中的记录。
- 3. 编写一个询问用户姓名并在数据库中搜索该用户的程序。
- 4. 为另一个简单的数据库创建前端。





# 数据规范化

在第9章和第10章中，你学习了如何创建基本数据库并将其连接到PHP程序。PHP和MySQL非常适合处理基本数据库。然而，大多数现实世界的问题涉及的数据太复杂，无法放入一个表中。数据库设计师开发了一些处理复杂数据的标准技术，这些技术可以减少冗余、提高效率并提供灵活性。在本章中，你将学习如何使用关系模型构建涉及多个实体的复杂数据库。具体来说，你将学习：

- 关系模型的工作原理
- 如何构建用例模型以预测数据使用情况
- 如何构建实体-关系图来建模你的数据
- 如何构建多表数据库
- 如何使用连接来连接表
- 如何构建链接表来模拟多对多关系
- 如何优化表设计以便后续编程

## 介绍间谍数据库

在本章中，你将构建一个数据库来管理你的国际间谍网。（你确实有一个国际间谍网，对吧？）拯救世界是一项复杂的任务，因此你需要一个数据库来跟踪所有特工。特工被分配到世界各地的各种行动中，某些特工拥有特定的技能。本章中的示例将带你完成这样一个数据库的构建过程。你将看到如何在MySQL中构建该数据库。在第12章“构建三层数据应用程序”中，你将使用这个数据库在PHP中开发一个非常强大的间谍主管应用程序。

间谍数据库反映了我间谍组织（称为人道主义绩效神殿，即PHP）的一些事实。

- 每个特工都有代号。
- 每个特工可以拥有任意数量的技能。
- 不止一个特工可以拥有相同的技能。
- 每个特工一次只被分配到一个行动。
- 不止一个特工可以被分配到同一个行动。
- 间谍的位置由行动决定。
- 每个间谍都有年龄（这样我知道他们何时该申请老年折扣）。
- 每个行动只有一个地点。

这份规则列表有助于解释数据的一些特征。在数据库术语中，它们被称为*业务规则*。我需要设计数据库，以便强制执行这些规则。

> **现实世界中**
> 
> 我以一种有些随意的方式制定了这套特定的规则，因为它们有助于使我的数据库尽可能简单，同时仍然说明数据设计中遇到的大多数主要问题。通常你无法自行制定业务规则。相反，你需要通过与每天使用数据的人交谈来了解它们。

## BADSPY数据库

如你在第9章“使用MySQL创建数据库”中所学，构建数据表并不困难，尤其是如果你有像phpMyAdmin这样的工具。表11.1展示了我对间谍数据库的第一个版本的架构。

## 表11.1 间谍数据库架构（BAD SPY）

| 字段 | 类型 |
| --- | --- |
| agentID | int(11) |
| name | varchar(30) |
| specialty | varchar(40) |
| assignment | varchar(40) |
| description | varchar(40) |
| location | varchar(20) |
| age | int(11) |

乍一看，badSpy数据库设计似乎应该可以工作，但一旦开始向表中添加数据，问题就会出现。表11.2显示了在我开始输入一些现场特工信息后的badSpy数据结果。

## 表11.2 间谍数据库示例数据（BAD SPY）

| 特工ID | 姓名 | 专长 | 任务 | 描述 | 地点 | 年龄 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Rahab | 电子学，反间谍 | Raging Dandelion | 种马唐草 | 苏丹 | 27 |
| 2 | Gold Elbow | 破坏，花边设计 | Dancing Elephant | 潜入可疑动物园 | 伦敦 | 47 |
| 3 | Falcon | 反间谍 | Dancing Elephant | 潜入可疑马戏团 | 伦敦 | 33 |
| 4 | Cardinal | 破坏 | Enduring Angst | 让坏人感到非常内疚 | 下沃尔塔 | 29 |
| 5 | Blackford | 炸药，插花 | Enduring Angst | 让坏人感到非常内疚 | 下沃尔塔 | 52 |

## 数据不一致问题

金肘的记录显示，“跳舞大象”行动是关于潜入一家可疑动物园。猎鹰的记录显示，同一个行动是关于潜入一家可疑马戏团。就本示例而言，我预期一个任务只有一个描述，因此这两个描述中有一个是错误的。通过查看表中的数据，无法知道是动物园还是马戏团，因此这两条记录都有问题。同样，很难说“持久焦虑”行动是在下沃尔塔还是下沃特拉，因为描述该任务的两条记录拼写不同。

马戏团/动物园不一致和沃尔塔/沃特拉问题有着共同的原因。在这两种情况下，数据录入人员（可能是一名低级公务员，因为国际间谍主管太忙，无法亲自进行数据录入）都不得不将相同的数据多次输入数据库。这种不一致会引发各种问题。不同的人会选择不同的缩写。你可能会看到同一术语的多种拼写。有些人如果数据录入太困难，就根本不输入数据。当这种情况发生时，你无法依赖这些数据。（是动物园还是马戏团？）你也无法放心地搜索数据。（如果我查找所有在下沃尔塔的特工，我会漏掉布莱克福德，因为他被列为在下沃特拉。）如果你仔细看，会注意到我把"sabotage"拼错了。要找到这个词拼错的所有地方并全部修正，将非常困难。

## 行动信息的问题

这个数据库还存在另一个问题。如果出于某种原因，拉哈布特工被从数据库中删除（也许她一直是个双重间谍），那么关于“狂暴蒲公英”行动的信息也会随她的记录一起被删除，因为存储这些信息的唯一位置就是她的记录的一部分。行动的数据需要以某种方式与特工数据分开存储。

## 列表字段的问题

专长字段为数据库带来了自己的麻烦。该字段可以包含多个实体，因为间谍应该能做不止一件事。（我最喜欢的组合是炸药和插花。）包含列表的字段可能会出现问题。

- 很难确定可能包含多个实体的字段应该设置多大。如果你最有才华的间谍有10种不同的技能，你需要为每个间谍的记录预留足够空间来存储所有10种技能。

- 在包含数据列表的字段上进行搜索可能会很困难。

你可能会想插入多个不同的技能字段（例如skill111、skill112和skill113字段），但这不能完全解决问题。最好拥有一个更灵活的系统，能够容纳任意数量的技能。这个badSpy数据库中的平面文件系统不具备这种灵活性。

## 年龄问题

年龄字段听起来是个好主意，但在现实生活中很难使用。人们每年都会长大一岁，那我该如何保持年龄更新呢？我可以在每个间谍的生日时更新其年龄，但我需要为每个间谍存储生日，并且需要每天运行一个脚本来检查是否有间谍过生日并增加年龄。另一个解决方案是每年给所有人增加一次年龄，但这似乎不太令人满意。

## 设计更好的数据结构

间谍主管数据库并不复杂，但badSpy数据库展示了即使是简单的数据库也可能出错的多种方式。这个数据库被用来拯救自由世界，因此值得多加考虑。幸运的是，数据开发人员提出了多种思考数据结构的方法。

通常，在编写一行代码之前，最好先离开计算机，仔细思考数据的使用方式。

## 定义良好数据设计的规则

数据开发人员制定了一系列用于创建规范数据库的规则：

- 将数据拆分为多个表。
- 不要创建包含条目列表的字段。
- 不要重复数据。
- 让每个表只描述一个实体。
- 不要存储应该计算得出的信息。
- 为每个表创建一个主键字段。

遵循所有这些规则的数据库将避免badSpy数据库中明显的大多数问题。幸运的是，有一些众所周知的程序可以改进数据库，使其能够遵循所有这些规则。

## 规范化你的数据

数据程序员试图通过一种称为数据规范化的过程来防止badSpy数据库中明显的问题。规范化的基本概念是将数据库分解为一系列表。如果这些表中的每一个都设计正确，数据库就不太可能出现迄今描述过的那种问题。已经有整本书专门讲述数据规范化，但该过程分解为三个主要步骤，称为范式。

## 第一范式：消除列表字段

范式的官方列表使用的术语足以让律师或数学家入睡。第一范式的一个“官方”描述如下：



当且仅当表表示一个关系时，它才处于第一范式。它不允许空值或重复行。

是啊，这听起来很吸引人。它实际上比听起来简单得多：消除列出的字段（如本示例中的专业字段）。

第一范式（有时缩写为 1NF）的目标是消除数据库中的重复。badSpy 数据库中的主要罪魁祸首是专业字段。一种解决方案是拥有两个不同的表，一个用于代理人，另一个用于专业。

![](img/0491b556bd59d854a92ff3f00714cc3a_417_0.png)

数据设计师似乎只会弹一种单弦班卓琴。解决几乎每个数据设计问题的方法都是创建另一个表。如你所见，决定什么内容放入哪个新表中是一门颇有讲究的艺术。

这两个表大致会像表 11.3 和 11.4 中所示的那样。

| 代理人 ID | 姓名 | 任务 | 描述 | 地点 |
|---|---|---|---|---|
| 1 | 拉哈布 | 狂暴蒲公英 | 种植马唐草 | 苏丹 |
| 2 | 金肘 | 跳舞大象 | 渗透可疑动物园 | 伦敦 |
| 3 | 隼 | 跳舞大象 | 渗透可疑马戏团 | 伦敦 |

| 专业 ID | 名称 |
|---|---|
| 1 | 电子技术 |
| 2 | 反间谍 |
| 3 | 破坏 |

请注意，我并未在这些示例表中包含所有数据，而仅包含足以让你了解这些表组织方式的数据。此外，你将在本章后面学习一种重新连接这些表并断言代理人与其专业之间正确关系的好方法。

## 第二范式：消除冗余

第二范式的官方定义与第一范式一样鼓舞人心：

只有当表处于 1NF 且所有非键字段完全依赖于候选键（而不仅仅是部分依赖）时，它才处于第二范式（2NF）。

我敢打赌，写下*那句话*的人在派对上一定很有趣...

一旦所有表都处于第一范式，下一步就是处理所有潜在的冗余问题。这些问题主要是因为数据被输入了多次。要解决这个问题，你需要（你猜对了）构建新表。代理人表可以通过将所有关于操作的数据移动到另一个表来进一步改进。图 11.1 显示了一种称为实体关系图的特殊图表，它说明了这些表之间的关系。

![](img/0491b556bd59d854a92ff3f00714cc3a_418_0.png)

**图 11.1**
间谍数据的基本实体关系图。

实体关系图（ER 图）揭示了数据元素之间的关系。在此情况下，我仔细考虑了间谍数据库中的数据。在思考数据时，出现了三个不同的实体。通过将操作数据与代理人数据分开，我消除了冗余：用户只需输入一次操作数据。这消除了原始数据库中的几个问题。它还修复了因间谍被发现是双重间谍而导致操作数据丢失的情况。（对于那次叛逃，我至今仍耿耿于怀。）

我使用一个名为 DBDesigner 4 的免费程序来构建本章的 ER 图。此程序的副本可在随本书附带的 CD-ROM 上获得。不过，我通常只使用白板或纸张。

此图中的方框代表*实体*（代理人、操作和专业），它们之间的线条代表实体之间的*关系*。关系线上的反向箭头（乌鸦脚）符号描述了各种实体之间的关系类型。继续阅读关于第三范式的内容，然后我将解释各种关系类型的工作原理。

## 第三范式：确保函数依赖

第三范式专注于与每个实体相关的元素。

官方描述具有你所期望的机智和魅力：

> 如果表处于 2NF 且对候选键没有传递依赖，则该表处于 3NF。

要使表处于第三范式，该表必须有一个主键，并且表中的每个字段必须仅与该键相关。例如，*description* 字段是对操作的描述，而不是对代理人的描述，因此它属于*operation* 表。

在规范化的第三阶段，你需要检查表中的每一条数据，并确保它直接与其所在的表相关。如果不是，要么将其移动到更合适的表，要么为其构建一个新表。

此图说明了*spy*数据库中的三个实体（至少到目前为止）及其之间的关系。每个实体都包含在矩形中，它们之间的线条代表实体之间的关系。仔细查看关系线。它们上面有乌鸦脚，以指示一些特殊的关系特征。基本上有三种关系（至少在本数据建模概述中）。

## 定义关系类型

规范化数据库的最简单方法是使用诸如 ER 图之类的样式化视图。ER 图通常用作数据设计工具。再次查看图 11.2 中*spy*数据库的 ER 图。

![](img/0491b556bd59d854a92ff3f00714cc3a_420_0.png)

图 11.2 ER 图说明了数据实体之间的关系。

### 识别一对一关系

当实体 A 的每个实例恰好对应实体 B 的一个实例时，就会发生一对一关系。一对一实体被描述为两个实体之间的一条简单线条，两端没有特殊符号。

技巧 一对一关系很少见，因为如果两个实体如此紧密相关，通常可以将它们合并到一个表中而不会受到任何惩罚。图 11.2 中的间谍 ER 图没有一对一关系。

### 描述多对一关系

一对多（和多对一）关系发生在一个实体可以包含另一个实体多个实例时。例如，每个操作可以有许多间谍，但在此示例中，每个代理人一次只能被分配到一个任务。因此，代理人到操作的关系被视为多对一关系，因为一个间谍只能有一个操作，但一个操作可以与许多代理人相关。在此版本的 ER 表示法中，我使用乌鸦脚来指示关系的多方一侧。

技巧 实际上有几种不同的一对多关系，每种都有不同的用途和符号。在本概述中，我将它们都视为相同，并使用通用的乌鸦脚符号。当你开始编写更复杂的数据库时，请通过查阅数据规范化和软件工程方面的书籍来更深入地研究数据图表。同样，数据规范化是一个远比本入门书中的简要讨论更为复杂的主题。

### 识别多对多关系

间谍 ER 图中显示的最后一种关系类型是多对多关系。当每个实体可以拥有另一个实体的多个实例时，就会发生这种类型的关系。代理人和技能具有这种关系，因为一个代理人可以拥有任意数量的技能，每种技能可以被任意数量的代理人使用。多对多关系通常通过连接线两端的乌鸦脚来表示。

生成包含关系类型的数据 ER 图很重要，因为每种关系类型的创建都有不同的策略。这些策略将在我为改进的间谍数据库构建 SQL 时显现出来。

## 构建你的数据表

根据规范化规则设计数据后，你就可以在 SQL 中构建示例数据表了。仔细构建表可以避免问题，这很有价值。我倾向于在 SQL 脚本中构建所有表，以便在我的程序（好吧，是当）搞乱数据结构时可以轻松重建数据库。此外，敌方代理人总是潜伏在附近，准备破坏我的操作。

我也在脚本中添加了大量示例数据。你不想在早期使用实际数据，因为你在过程中肯定会在某个地方搞砸。但是，使用实际数据的复制子集作为示例数据是个好主意。你的示例数据应该预测实际数据中可能出现的一些异常。（例如，如果一个人没有中间名怎么办？）

间谍数据库的完整脚本可在本书的 CD 上作为 buildSpy.sql 获得。本章其余部分显示的所有 SQL 代码片段都来自该文件，并使用 MySQL 语法。

## 设置系统

我在 SQL 脚本开头加了一些注释，描述了数据库以及我在构建数据库时做出的几个设计决定：

```
############################################################
## buildSpy.sql
#
## builds and populates all databases for spy examples
## uses mysql - should adapt easily to other rdbms
## by Andy Harris for PHP/MySQL for Abs. Beg
############################################################

############################################################
## conventions
```





##################################
## 主键 = 表名 . ID
## 主键始终是第一个字段
## 所有主键自动编号
## 所有字段名使用驼峰命名
## 仅关联表使用下划线
## 外键已标明，尽管 mySQL 不一定总是强制执行
## 每个用作外键引用的表都有一个 name 字段
##################################

##################################
## 维护
##################################

```
use ph_6;
DROP TABLE IF EXISTS badSpy;
DROP TABLE IF EXISTS agent;
DROP TABLE IF EXISTS operation;
DROP TABLE IF EXISTS specialty;
DROP TABLE IF EXISTS agent_specialty;
DROP TABLE IF EXISTS spyFirst;
```

请注意，我指定了一系列约定。这些自我施加的规则有助于使我的数据库更易于管理。有些规则目前可能还不太明白（例如，我还没有说明什么是外键），但重要的是，我已经明确列出了一些日后有帮助的规则。

然后，代码指定数据库，如果表已存在则将其删除。这种行为确保我从全新的数据版本开始。这也非常适合测试，因为你可以使用处于已知状态的数据库开始每个测试。

## 创建 agent 表

规范化的 agent 表非常简单。实际表格如表 11.5 所示。

agent 表中仅保留的数据是代理人的姓名和一个用于操作的数值字段。operationID 字段用作将 agent 表和 operation 表粘合在一起的粘合剂。

我添加了一些内容来改进创建 agent 表的 SQL 代码。

### 表 11.5 代理人表

| 代理人ID | 姓名 | 操作ID | 生日 |
|---|---|---|---|
| 1 | Bond | 1 | 1961-08-30 |
| 2 | Falcon | 1 | 1975-05-23 |
| 3 | Cardinal | 2 | 1979-01-27 |
| 4 | Blackford | 2 | 1956-10-16 |
| 5 | Rahab | 3 | 1981-09-14 |

这些改进增强了 agent 表的行为，并极大地简化了表格。

```
############################
## build agent table
############################

CREATE TABLE agent (
    agentID int(11) NOT NULL AUTO_INCREMENT,
    name varchar(50) default NULL,
    operationID int(11) default NULL,
    birthday date,
    PRIMARY KEY (agentID),
    FOREIGN KEY (operationID) REFERENCES operation (operationID)
);
```

请回顾，表中的第一个字段通常称为主键。主键必须是唯一的，并且每条记录都必须有一个主键。

- 我按照特殊约定为每个主键命名。主键名称始终以表名开头，以 ID 结尾。我添加此约定是因为在编写处理此数据的程序时，这能让事情变得更容易。
- NOT NULL 修饰符要求你在字段中填入一个值。在实践中，这确保了该表的所有记录都必须有一个主键。
- AUTO_INCREMENT 标识符是一种特殊工具，如果未指定值，它允许 MySQL 为该字段选择一个新值。这将确保所有条目都是唯一的。事实上，当设置 AUTO_INCREMENT 时，你无法手动向该字段添加值。
- 我在 CREATE TABLE 语句末尾添加了一个指示符，以表明 agentID 是 agent 表的主键。

![](img/0491b556bd59d854a92ff3f00714cc3a_424_0.png)

并非所有数据库都以与 MySQL 相同的方式使用 AUTO_INCREMENT 功能，但大多数都提供替代方案。如果你不使用 MySQL，可能需要查找其他自动生成键的方法。请查看你所使用的 DBMS 的帮助系统，以了解任何特定的特性。

- FOREIGN KEY 引用表明 operationID 字段充当对 operation 表的引用。某些数据库使用此信息来加强关系。即使数据库不使用此信息，它也可以作为字段用途的有用文档。

### 向 agent 表插入值

agent 表的 INSERT 语句有一个新技巧，这得益于主键的 AUTO_INCREMENT 属性。

```
INSERT INTO agent VALUES(
 NULL, 'Bond', 1, '1961-08-30'
);
```

主键使用 NULL 值进行初始化。这可能令人惊讶，因为主键被明确设计为永远不包含空值。由于 agentID 字段设置为 AUTO_INCREMENT，空值会自动替换为未使用的整数。此技巧确保每个主键值都是唯一的。

### 将 BIRTHDAY 转换为 AGE

agent 数据中一个明显的变化是包含生日，而不是代理人的年龄。这反映了数据设计中的另一个重要理念：不要存储应该计算的数据。代理人的年龄是动态的，这会导致问题。但是，你可以存储代理人的生日（不会改变），并从这些基本信息中计算代理人的年龄（以及其他潜在有用的详细信息）。

### 介绍 SQL 函数

SQL 内置了许多函数，允许你以各种方式操作数据。表 11.6 说明了一些常用的 SQL 函数。

其中许多函数用于处理日期和时间，这（如你稍后将看到）非常有用。

生日值存储在 agent 表中，但你需要确定代理人的年龄，可能以年和月为单位。

| 函数 | 描述 |
| :--- | :--- |
| CONCAT(A, B) | 将两个字符串值连接起来以创建单个字符串输出。通常用于将两个或多个字段合并为一个 |
| FORMAT(X, D) | 将数字 X 格式化为 D 位有效数字 |
| CURDATE(), CURTIME() | 返回当前日期或时间 |
| NOW() | 将当前日期和时间作为一个值返回 |
| MONTH(), DAY(), YEAR(), WEEK(), WEEKDAY() | 从日期值中提取给定部分 |
| HOUR(), MINUTE(), SECOND() | 从时间值中提取给定部分 |
| DATEDIFF(A, B) | 确定两个日期之间的差异，通常用于计算年龄 |
| SUBTIME(A, B) | 确定两个时间之间的差异 |
| FROM_DAYS(INT) | 将整数天数转换为日期值 |

### 查找当前日期

首先使用 NOW() 函数检索当前日期和时间。

```
SELECT NOW()
NOW()
2008-07-11 21:55:51
```

### 使用 DATEDIFF() 确定年龄

这些值本身并不十分有用，但你可以将 NOW() 返回的日期与代理人的生日进行比较，以确定代理人的年龄。

```
SELECT
    name,
    NOW(),
    birthday,
    DATEDIFF(NOW(),birthday)
FROM agent;
```

DATEDIFF() 函数接受两个日期值，并以天数返回它们之间的差异。（参见表 11.7。）

| 姓名 | 当前日期 | 生日 | DATEDIFF(NOW(),birthday) |
|---|---|---|---|
| Bond | 2008-07-11 21:53:42 | 1961-08-30 | 17117 |
| Falcon | 2008-07-11 21:53:42 | 1975-05-23 | 12103 |
| Cardinal | 2008-07-11 21:53:42 | 1979-01-27 | 10758 |
| Blackford | 2008-07-11 21:53:42 | 1956-10-16 | 18896 |
| Rahab | 2008-07-11 21:53:42 | 1981-09-14 | 9797 |

### 对函数结果进行数学运算

当然，这只算有点意思。你可以对结果进行一些数学运算，以按年计算年龄，如表 11.8 所示：

```
SELECT
    name,
    NOW(),
    birthday,
    DATEDIFF(NOW(),birthday) / 365 AS age
FROM agent;
```

| 姓名 | 当前日期 | 生日 | 年龄 |
|---|---|---|---|
| Bond | 2008-07-11 21:59:27 | 1961-08-30 | 46.8959 |
| Falcon | 2008-07-11 21:59:27 | 1975-05-23 | 33.1589 |
| Cardinal | 2008-07-11 21:59:27 | 1979-01-27 | 29.4740 |
| Blackford | 2008-07-11 21:59:27 | 1956-10-16 | 51.7699 |
| Rahab | 2008-07-11 21:59:27 | 1981-09-14 | 26.8411 |

![](img/0491b556bd59d854a92ff3f00714cc3a_426_0.png)

请注意，有时闰年可能会让 DATEDIFF 函数感到困惑，这可能导致计算相差几天。

### 将天数转换为日期

大多数标准数学运算在 SQL 中都有效，但有一种更好的方法。你可以使用 FROM_DAYS() 函数将天数转换回日期，如表 11.9 所示。

```
SELECT
name,
NOW(),
birthday,
DATEDIFF(NOW(), birthday) as daysOld,
FROM_DAYS(DATEDIFF(NOW(), birthday))
FROM agent;
```

| 姓名 | 当前日期 | 生日 | 天数 | FROM_DAYS(DATEDIFF(NOW(), birthday)) |
|---|---|---|---|---|
| Bond | 2008-07-11 22:02:01 | 1961-08-30 | 17117 | 0046-11-12 |
| Falcon | 2008-07-11 22:02:01 | 1975-05-23 | 12103 | 0033-02-19 |
| Cardinal | 2008-07-11 22:02:01 | 1979-01-27 | 10758 | 0029-06-15 |
| Blackford | 2008-07-11 22:02:01 | 1956-10-16 | 18896 | 0051-09-26 |
| Rahab | 2008-07-11 22:02:01 | 1981-09-14 | 9797 | 0026-10-28 |

### 从日期中提取年和月

FROM_DAYS() 计算将年龄返回为仿佛是古代世界的日期，但现在你可以使用适当的函数提取年和月，如表 11.10 所示：

```
SELECT
name,
NOW(),
birthday,
FROM_DAYS(DATEDIFF(NOW(), birthday)) as age,
YEAR(FROM_DAYS(DATEDIFF(NOW(), birthday))) as years,
MONTH(FROM_DAYS(DATEDIFF(NOW(), birthday))) as months
FROM agent;
```



| name | NOW() | birthday | age | years | months |
|---|---|---|---|---|---|
| Bond | 2008-07-11 22:03:09 | 1961-08-30 | 0046-11-12 | 46 | 11 |
| Falcon | 2008-07-11 22:03:09 | 1975-05-23 | 0033-02-19 | 33 | 2 |
| Cardinal | 2008-07-11 22:03:09 | 1979-01-27 | 0029-06-15 | 29 | 6 |
| Blackford | 2008-07-11 22:03:09 | 1956-10-16 | 0051-09-26 | 51 | 9 |
| Rahab | 2008-07-11 22:03:09 | 1981-09-14 | 0026-10-28 | 26 | 10 |

## 使用连接构建 age 字段

最后，你可以将这些值重新连接回一个字段（参见表 11.11）：

```sql
SELECT
name,
birthday,
CONCAT(
YEAR(FROM_DAYS(DATEDIFF(NOW(), birthday))), ' years, ',
MONTH(FROM_DAYS(DATEDIFF(NOW(), birthday))), ' months') as age
FROM agent;
```

| name | birthday | age |
|---|---|---|
| Bond | 1961-08-30 | 46 年，11 个月 |
| Falcon | 1975-05-23 | 33 年，2 个月 |
| Cardinal | 1979-01-27 | 29 年，6 个月 |
| Blackford | 1956-10-16 | 51 年，9 个月 |
| Rahab | 1981-09-14 | 26 年，10 个月 |

## 构建视图

虽然所有这些函数操作并不特别困难，但每次想要将生日转换为日期时都要做所有这些工作，实在太麻烦了。没错，确实如此。MySQL 5.0 及更高版本包含一个名为 View 的绝佳工具，它允许你将诸如所有这些日期计算之类的复杂信息存储在数据库本身中。请看下面的代码：

```sql
DROP VIEW IF EXISTS agentAgeView;
CREATE VIEW agentAgeView AS
SELECT
name,
birthday,
operationID,
CONCAT(
YEAR(FROM_DAYS(DATEDIFF(NOW(), birthday))), ' years, ',
MONTH(FROM_DAYS(DATEDIFF(NOW(), birthday))), ' months') as age
FROM agent;
```

仔细看看，这几乎与用于从生日生成 age 的查询相同，但我添加了一个新的 CREATE VIEW 语句（我还包含了 operationID 值，以后可能会有用）。运行这段代码时，表面上什么都不会发生，但数据库会创建一个名为 agentView 的新结构。有趣的部分发生在你运行以下查询时：

```sql
SELECT * FROM agentView;
```

这个极其简单的查询产生了一个惊人的结果，如表 11.12 所示。

| name | birthday | operationID | age |
|---|---|---|---|
| Bond | 1961-08-30 | 1 | 46 年，11 个月 |
| Falcon | 1975-05-23 | 1 | 33 年，2 个月 |
| Cardinal | 1979-01-27 | 2 | 29 年，6 个月 |
| Blackford | 1956-10-16 | 2 | 51 年，9 个月 |
| Rahab | 1981-09-14 | 3 | 26 年，10 个月 |

年龄操作的所有细节都被隐藏了。现在，代理视图可以像表一样处理（至少对于 SELECT 查询而言），它会自动从 birthday 字段创建 age。你也可以在视图上执行所有 SELECT 技巧，它仍然按预期运行：

```sql
SELECT
name,
age
FROM agentView
WHERE
age < 30;
```

| name | age |
|---|---|
| Cardinal | 29 年，6 个月 |
| Rahab | 26 年，10 个月 |

视图不完全像表。你不能在视图中 UPDATE 或 INSERT 视图数据。视图旨在简化 SELECT 查询。此外，视图数据并不真正以这种方式存储在数据库中。数据实际上存储在表中，视图只是查看实际存储在表中的数据的一种格式化方式。（参见表 11.13。）

## 为 operation 表创建引用

仔细查看 agent 表中的 operationID 字段。该字段包含一个整数，指向特定的操作。我还添加了一个指示符，将 operationID 指定为对 operation 表的外键引用。agent 表中的 operationID 字段包含对 operation 表主键的引用。这种字段称为外键。

![](img/0491b556bd59d854a92ff3f00714cc3a_430_0.png)

某些 DBMS 系统要求你指定主键和外键。MySQL 目前不要求这样做，但出于两个原因，最好还是这么做。首先，未来的 MySQL 版本可能会要求这些语句，因为它们可以提高数据库的可靠性。其次，在代码中指定字段具有特殊用途是件好事，即使 DBMS 不会对该信息做任何处理。

## 构建 operation 表

新的 operation 表（表 11.14）包含有关操作的信息。

| operation ID | name | description | location |
|---|---|---|---|
| 1 | 跳舞的大象 | 潜入可疑动物园 | 伦敦 |
| 2 | 持久的焦虑 | 让坏人感到非常内疚 | 下伏尔塔 |
| 3 | 愤怒的蒲公英 | 在敌人草坪上种马唐 | 东爪哇 |

每个操作在 operation 表中都有自己的记录。与操作对应的所有数据都存储在操作记录中。每个操作的数据只存储一次。

这有若干积极影响：

- 每个操作只需输入一次操作数据，节省了数据录入时间。
- 由于没有重复数据，你不会遇到数据不一致问题（如马戏团/动物园问题）。
- 新数据库占用空间更小，因为没有重复数据。
- 操作不一定与代理绑定，因此你不会通过删除执行该任务的唯一代理而意外删除对操作的所有引用。（请记住，使用原始数据设计时可能会发生这种情况。）
- 如果需要更新操作数据，你不需要逐个检查代理来找出谁被分配到了该操作。（同样，使用旧数据库设计时你不得不这样做。）

用于创建 operation 表的 SQL 与用于 agent 表的 SQL 非常相似：

```sql
###############################################
## build operation table
###############################################

CREATE TABLE operation (
operationID int(11) NOT NULL AUTO_INCREMENT,
name varchar(50) default NULL,
description varchar(50) default NULL,
location varchar(50) default NULL,
PRIMARY KEY ('OperationID')
);

INSERT INTO operation VALUES(
null, 'Dancing Elephant',
'Infiltrate suspicious zoo', 'London'
);
```

如你所见，operation 表符合规范化规则，也与 agent 表非常相似。请注意，我在命名事物时非常小心。SQL（理论上）不区分大小写，但我发现这并不总是成立。我在 MySQL 中尤其发现了这一点，其中 Windows 版本似乎不关心大小写，但 Unix 版本将 operationID 和 OperationID 视为不同的字段名。）我指定所有字段名都将使用驼峰命名法（就像你对 PHP 变量所做的那样）。我还根据自己的公式命名了键字段（表名后跟 ID）。

## 使用连接来连接表

断开数据表的唯一缺点是，在需要时必须重新连接数据。用户不关心 operation 和 agent 是否在不同的表中，但他希望数据看起来像是在同一张表中。重新连接表的秘诀是一个名为 inner join 的工具。请看下面的 SQL SELECT 语句：

```sql
SELECT
agent.name AS 'agent',
operation.name AS 'operation',
FROM
agent, operation
WHERE
agent.operationID = operation.operationID
ORDER BY agent.name;
```

乍一看，这似乎是一个普通的查询，但略有不同。它连接来自两个不同表的数据。表 11.15 说明了此查询的结果。

| agent | operation |
| :--- | :--- |
| Blackford | 持久的焦虑 |
| Bond | 跳舞的大象 |
| Cardinal | 持久的焦虑 |
| Falcon | 跳舞的大象 |
| Rahab | 愤怒的蒲公英 |

## 创建有用的连接

SQL 查询可以从多个表中提取数据。为此，请遵循几条基本规则。

- 如果有必要，请更正式地指定字段名。请注意，SELECT 语句指定的是 agent.name 而不是简单的 name。这是必要的，因为两个表都包含名为 name 的字段。使用 table.field 语法很像使用一个人的姓和名。如果没有混淆的可能，则不需要这样做，但在较大的环境中，更完整的命名方案可以避免混淆。




- 使用 AS 子句来澄清您的输出。这为列提供了别名，并提供了更友好的输出。‘as’ 组件将显示为输出表中的列标题。
- 修改 FROM 子句，以便它指明您正在从中提取数据的两个表。到目前为止，FROM 子句只指定了一个表。在此示例中，有必要指定数据将来自两个不同的表。
- 使用修改后的 WHERE 子句指示表将如何连接。
- WHERE 子句中表名的顺序无关紧要，但大小写不正确可能会在某些 MySQL 版本中引起问题。

## 不带 WHERE 子句的连接检查

WHERE 子句有助于澄清两个表之间的关系。作为解释，请考虑以下查询：

```
SELECT
agent.name AS 'agent',
operation.name AS 'operation',
FROM
agent, operation
ORDER BY agent.name;
```

此查询与之前的查询非常相似，只是它包含每个表中的 operationID 字段，并且省略了 WHERE 子句。您可能会对结果感到惊讶，结果如表 11.16 所示。

此查询的结果称为笛卡尔连接，它显示代理人和操作的所有可能组合。当然，您并不真正需要所有组合——只需要两个表指示相同操作 ID 的那些组合。

## 添加 WHERE 子句以创建正确的连接

如果没有 WHERE 子句，将返回所有可能的组合。唯一值得关注的记录是 agent 和 operation 表中的 operationID 字段具有相同值的那些记录。WHERE 子句仅返回由共同操作 ID 连接的那些值。

使其工作的秘诀在于两个表中的 operationID 字段。您已经了解，每个表都应该有一个主键。主键字段用于唯一标识每个数据库记录。在 agents 表中，agentID 是主键。在 operations 表中，operationID 是主键。（您可能会注意到我这里缺乏想象力但非常有用的命名约定。）

## 表 11.16 代理人和操作表之间的笛卡尔连接

| 代理人 | 代理人操作 ID | 操作表操作 ID | 操作 |
|---|---|---|---|
| Blackford | 1 | 1 | Dancing Elephant |
| Blackford | 1 | 2 | Enduring Angst |
| Blackford | 1 | 3 | Furious Dandelion |
| Bond | 1 | 1 | Dancing Elephant |
| Bond | 1 | 2 | Enduring Angst |
| Bond | 1 | 3 | Furious Dandelion |
| Cardinal | 2 | 2 | Enduring Angst |
| Cardinal | 2 | 1 | Dancing Elephant |
| Falcon | 1 | 1 | Dancing Elephant |
| Falcon | 1 | 2 | Enduring Angst |
| Falcon | 1 | 3 | Furious Dandelion |
| Rahab | 3 | 1 | Dancing Elephant |
| Rahab | 3 | 2 | Enduring Angst |
| Rahab | 3 | 3 | Furious Dandelion |

我能够通过将 agent 表中的那些字段替换为指向 operations 表主键的字段，从 agent 表中提取所有涉及操作的数据。引用另一个表主键的字段称为外键。主键和外键巩固了表之间的关系。

## 向连接查询添加条件

当然，您仍然可以使用 WHERE 子句来限制显示哪些记录。使用 AND 结构来构建复合条件。例如，此代码返回每个代码名以 B 开头的代理人的代码名和操作名：

```
SELECT
agent.name AS 'agent',
operation.name AS 'operation',
FROM
agent, operation
WHERE
agent.operationID = operation.operationID
AND agent.name LIKE 'B%';
```

## 关于内部连接的真相

您应该知道，我在此处提供的语法是大多数 DBMS 系统支持的便捷简写。内部连接的正式语法如下：

```
SELECT agent.name, operation.name
FROM
agent INNER JOIN operation
ON agent.OperationID = operation.OperationID ORDER BY agent.name;
```

许多数据程序员更倾向于将连接视为 WHERE 子句的一部分并使用 WHERE 语法。少数 SQL 数据库（尤其是微软的许多产品）不允许对内部连接使用 WHERE 语法，并要求将 INNER JOIN 指定为 FROM 子句的一部分。当您使用此 INNER JOIN 语法时，ON 子句指示表将如何连接。

## 创建视图以存储连接

您通常会使用查询来连接两个（或多个）已被规范化过程拆分的表。简化 SQL 函数的 VIEW 语句也可用于对连接进行编码，使其更易于处理：

```
####################################
## build agent operation view
####################################
CREATE VIEW agentOpView AS
SELECT
agent.name AS 'agent',
operation.name AS 'operation',
operation.description AS 'task',
operation.location AS 'location'
FROM
agent, operation
WHERE
agent.operationID = operation.operationID;
```

此代码只是一个 SQL SELECT 语句，用于连接 agent 和 operation 表。我将查询嵌入到 CREATE VIEW 结构中，将视图命名为 agentOpView。请注意，视图中可用的所有数据字段（但没有键），并且我为每个字段赋予了隐藏原始表关系的名称。当您运行此代码时，您的数据库将显示一个“视图”，它看起来很像一个表。您可以在其上运行查询，如表 11.17 所示。

```
SELECT * FROM agentOpView
```

| 代理人 | 年龄 | 操作 | 任务 | 地点 |
|---|---|---|---|---|
| Bond | 46 years, 11 months | Dancing Elephant | Infiltrate suspicious zoo | London |
| Falcon | 33 years, 2 months | Dancing Elephant | Infiltrate suspicious zoo | London |
| Cardinal | 29 years, 6 months | Enduring Angst | Make bad guys feel really guilty | Lower Volta |
| Blackford | 51 years, 9 months | Enduring Angst | Make bad guys feel really guilty | Lower Volta |
| Rahab | 26 years, 10 months | Furious Dandelion | Plant crabgrass in enemy lawns | East Java |

有了 agentOpView，我可以像对待真实表一样对 agentOpView 运行查询。视图实际上不保存任何数据。它只是连接两个表的查询的占位符。但它的使用与真实表一样简单，因此您可以像对待真实表一样在视图上执行 SELECT 查询：

```
SELECT agent, location FROM agentOpView WHERE operation LIKE 'E%';
```

视图隐藏了连接，使数据更易于使用。当然，您无法对视图执行 INSERT 或 UPDATE 查询，因为它实际上不保存任何数据。尽管如此，视图使规范化数据比以前更易于使用。

有趣的是，此视图的结果看起来非常像原始 badSpy 数据库（至少对最终用户而言），但底层数据比原始数据结构更安全、组织更好。

## 为多对多关系构建链接表

创建 ER 图后，您可以创建新表来处理所有一对多关系。对于多对多关系（例如代理人和技能之间的链接），该如何处理就不那么明显了。请记住，每个代理人可以拥有多个技能，多个代理人可以使用每个技能。处理此类情况的最佳方法是构建一种特殊的表。

## 增强 ER 图

图 11.3 显示了消除所有多对多关系的新版本 ER 图。

![](img/0491b556bd59d854a92ff3f00714cc3a_437_0.png)

图 11.3 此改进的 ER 图使用了链接表。

图 11.3 中的 ER 图在多个方面改进了图 11.2 所示的早期版本。

- 我在每个主键的末尾添加了 (PK)。
- 我在每个外键的末尾添加了 (FK)。
- 图中线条的位置现在更加重要。我现在只在外键引用和另一个表中的相应主键之间绘制一条线。每个关系都应该在一个表的外键引用和另一个表的主键之间。
- 另一项主要改进是添加了 agent_specialty 表。此表很有趣，因为它仅包含主键和外键。此表中的每个条目代表代理人和专业表之间的一个链接。所有实际数据


指代特工或专长的信息存储在其他表中。这种安排提供了很大的灵活性。

关系型数据库中的大多数表都关于数据集中的实体，但链接表是关于实体之间关系的。

## 创建 specialty 表

| specialtyID | name |
|---|---|
| 1 | 电子 |
| 2 | 反间谍 |
| 3 | 破坏 |
| 4 | 娃娃设计 |
| 5 | 炸药 |
| 6 | 插花 |

如您所见，specialty 表中没有任何内容直接与特定特工相关联。同样，在 agent 表中也找不到对专长的引用。这两个表之间的复杂关系由新的 agent_specialty 表处理。

```
CREATE TABLE agent_specialty (
    agent_specialtyID int(11) NOT NULL AUTO_INCREMENT,
    agentID int(11) default NULL,
    specialtyID int(11) default NULL,
    PRIMARY KEY (agent_specialtyID),
    FOREIGN KEY (agentID) REFERENCES agent (agentID),
    FOREIGN KEY (specialtyID) REFERENCES specialty (specialtyID)
);
```

这被称为链接表，因为它管理其他表之间的关系。表 11.19 显示了 agent_specialty 表中的一组示例数据。

| agent_specialtyID | agentID | specialtyID |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 1 | 3 |
| 3 | 2 | 1 |
| 4 | 2 | 6 |
| 5 | 3 | 2 |
| 6 | 4 | 4 |
| 7 | 4 | 5 |

## 使用查询解释 agent_specialty 表

当然，agent_specialty 表对用户来说没有直接用处，因为它仅包含外键引用。您可以使用 SQL 语句将数据转换为更有意义的内容：

```
SELECT
agent.name as 'Agent',
specialty.name as 'Specialty'
FROM
agent, specialty, agent_specialty
WHERE agent.agentID = agent_specialty.agentID
AND specialty.specialtyID = agent_specialty.specialtyID;
```

连接这三个表需要两次比较。有必要通过比较 agentID 值来建立 agent 与 agent_specialty 之间的关系。同样，有必要通过比较 specialtyID 字段来确保 specialty 与 agent_specialty 之间的联系。此类查询的结果表明，正确的关系确实已被连接，如表 11.20 所示。

链接表提供了具有多对多关系的表之间的关联。每当您想要在特工和专长之间建立新关系时，都需向 agent_specialty 表添加一条新记录。

## 为链接表构建视图

多对多连接足够复杂，也值得拥有自己的视图。

```
########################################
## build agentSpecialty view
########################################
DROP VIEW IF EXISTS agentSpecialtyView;

CREATE VIEW agentSpecialtyView as
SELECT
	agent.name,
	specialty.name
FROM
	agent, specialty, agent_specialty
WHERE	agent.agentID = agent_specialty.agentID
	AND specialty.specialtyID = agent_specialty.specialtyID;
```

然后可以使用视图来简化查询。例如，您可以使用此查询确定哪些特工懂得插花：

```
SELECT
	*
FROM
	agentSpecialtyView
WHERE
	specialty LIKE 'FLOWERS';
```

（您知道：在熟练从业者手中，插花可以是一门致命的艺术。）

## 摘要

在本章中，您超越了编程，深入理解了数据——现代应用的真正燃料。您学习了如何将设计不良的表转换为一系列组织良好的表，从而避免许多数据问题。您了解了三个规范化阶段以及如何构建实体关系图。您现在可以识别实体之间的三种关系，并在 SQL 中构建规范化表，包括主键和外键的指针。您可以使用 INNER JOIN SQL 语句连接规范化表。您知道如何通过构建链接表来模拟多对多关系。您学习了如何构建视图以简化函数和连接的操作。文明世界因您的努力而更加安全。

## 挑战

- 1. 找出您常用数据的 ER 图。检查这些文档，看看您是否能理解它们。
- 2. 检查您经常使用的数据库。确定它是否遵循本章中关于良好设计数据结构的要求。如果不是，说明数据结构可能存在的问题以及如何纠正。
- 3. 为您在问题 2 中检查的数据库设计一个改进的数据结构。使用 SQL 创建所需的表，并用示例数据填充它们。
- 4. 设计一个数据库来描述编程问题的数据。（警告：大多数数据问题比最初看起来要复杂得多。）创建数据图，然后构建表并用示例数据填充它们。

## 构建三层数据应用程序

本书首先介绍 HTML 页面，这些页面本质上是静态文档。然后揭示如何使用强大的 PHP 语言生成动态页面。前几章展示了如何使用 MySQL 等数据库管理系统构建强大的数据结构。本章将 PHP 编程和数据编程方面结合起来，为任何数据库构建一个全功能的数据管理系统。您学习的系统可以轻松扩展到您能想到的任何类型的数据项目，包括电子商务应用。具体来说，您将学习如何：

- 设计中型到大型数据应用程序
- 构建可重用数据函数库
- 优化函数以跨数据集使用
- 在程序中包含库文件

本章中并没有太多新的 PHP 或 MySQL 代码需要学习。重点是以最小的努力构建更大的项目。

### 介绍 dbMaster 程序

dbMaster 程序是一套 PHP 程序，允许访问在第 11 章“数据规范化”中创建的间谍数据库。虽然该章中创建的数据库灵活且强大，但除非您懂 SQL，否则不易使用。即使您的用户理解 SQL，您也不希望他们直接控制数据库，因为太多事情可能出错。

您需要构建某种面向数据库的前端应用程序。本质上，该系统有三个级别。

- 客户端计算机处理与用户的通信。
- 数据库服务器（MySQL）管理数据。
- PHP 程序充当客户端和数据库之间的解释器。PHP 在客户端的 HTML 语言和数据库的 SQL 语言之间提供桥梁。

这种安排通常被称为三层架构。在本章中检查 dbMaster 程序的过程中，您将了解这种方法的一些优势。

dbMaster 系统中最重要的理念之一是编程与数据的完全分离。您可以通过更改几个变量，使用完全相同的程序系统来管理任何想要的数据库。该系统努力从数据库本身提取所需的一切。dbMaster 可以成为您想要开始的任何数据应用程序的基础。

### 查看主屏幕

首先从用户的角度查看程序，如图 12.1 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_443_0.png)

图 12.1 选择查询以快速访问数据结果。

数据库通常有两个或更多截然不同的用户级别。您可能允许任何人查看数据库中的数据，但通常希望限制对数据操作的访问：添加值、更新记录和删除数据。

主页有两个部分：一个用于查看查询的公开部分，以及一个用于直接管理数据的受密码保护的部分。

表单的第一部分是数据请求列表。这些请求中的每一个都映射到一个查询。

### 查看查询结果

当用户选择查询并按下提交按钮时，将出现如图 12.2 所示的屏幕。

![](img/0491b556bd59d854a92ff3f00714cc3a_444_0.png)

图 12.2 您可以从第一页快速获取任何查询的结果。

所有查询都是预构建的，这意味着用户无法在不当的 SQL 代码中出错。此功能保护数据完整性并消除 SQL 注入等问题，但将访问限制在预设数量的查询中。幸运的是，数据库管理员可以轻松添加新查询。由管理员创建查询来解决特定问题。幸运的是，这通常可以非常轻松地完成。





## 查看表数据

主屏幕的另一部分（如图 12.3 所示）允许用户直接操作表中的数据。由于这是一项更强大（因此也更危险）的操作，对系统此部分的访问受密码控制。

![](img/0491b556bd59d854a92ff3f00714cc3a_445_0.png)

**图 12.3** 主页面底部允许您直接与数据交互。

例如，选择代理表后，我会看到类似图 12.4 的屏幕。

![](img/0491b556bd59d854a92ff3f00714cc3a_445_1.png)

**图 12.4** 编辑表屏幕允许您在表中添加、更新和删除记录。

从此屏幕，用户可以查看所选表中的所有数据。该页面还为用户提供添加、编辑或删除表中记录的链接。此页面会为数据库中的每个表自动创建。

## 编辑记录

如果用户选择编辑记录，将出现类似图 12.5 的屏幕。

编辑记录页面有一些重要功能。首先，用户不能直接更改主键。如果她能这样做，将对数据库产生深远的破坏性后果。还要注意 operationID 字段的呈现方式。该字段本身是带有整数值的主键，但用户很难直接操作整数值。相反，程序提供了一个操作下拉列表。当用户从此列表中选择时，相应的数字索引会被发送到下一页。

![](img/0491b556bd59d854a92ff3f00714cc3a_446_0.png)

图 12.5 用户可以轻松编辑记录。

## 确认记录更新

当用户单击按钮时，会出现一个新屏幕并宣布更新成功，如图 12.6 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_447_0.png)

**图 12.6** 更新已确认。

## 添加记录

向表中添加记录是一个多步骤过程，与编辑记录类似。第一页（如图 12.7 所示）允许您在所有相应字段中输入数据。

![](img/0491b556bd59d854a92ff3f00714cc3a_447_1.png)

**图 12.7** 添加记录页面包含用于外键引用的列表框。

与编辑记录屏幕一样，添加记录页面不允许用户直接输入主键。此页面还会自动为外键字段（如 operationID）生成下拉 SELECT 框。

## 处理添加

当用户选择处理添加时，另一个页面会确认添加（或描述失败，如果无法添加记录）。此确认页面如图 12.8 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_448_0.png)

图 12.8 用户已成功添加代理。

## 删除记录

用户还可以选择从编辑表页面删除记录。此操作会导致显示图 12.9 所示的基本屏幕。

![](img/0491b556bd59d854a92ff3f00714cc3a_448_1.png)

![](img/0491b556bd59d854a92ff3f00714cc3a_449_0.png)

**图 12.9**
删除记录也非常简单。

## 构建特工大师系统的设计

想到特工大师系统中的所有操作，可能会感到畏难。该程序具有大量功能。如果没有某种战略计划，直接开始编写此系统可能会让人不知所措。

### 创建状态图

复杂的编程问题有多种解决方法。针对这个特定问题，我决定专注于一系列模块中的数据流。图 12.10 展示了我的整体策略。

![](img/0491b556bd59d854a92ff3f00714cc3a_449_1.png)

**图 12.10**
dbMaster 系统的简单状态图。

图 12.10 中的插图有时被称为状态图。这种插图可以识别需要解决的特定问题，并指示可能能够解决这些问题的模块。

我开始此过程时，思考了数据管理系统应该能够做的一切。每个主要想法都被拆分为一个模块。模块通常代表一个单一的功能实体，与解决特定问题相关。PHP 程序通常（虽然不总是）支持每个 PHP 页面。

### 查询视图模块

显然，用户应该能够从数据库获取查询。这是系统最常见的任务之一。我决定查询视图模块应该能够查看发送给它的任何查询并显示相应的结果。

### 编辑表模块

数据系统中的另一项主要任务是数据定义，包括添加新记录、删除记录和更新信息。这种活动可能具有破坏性，因此应使用某种访问系统进行控制。所有数据定义都基于数据库的底层表结构，因此在每个表上允许三种主要的数据操作（编辑、删除和更新）非常重要。

编辑表模块提供了这些行为的界面。它显示表中的所有当前记录，并允许用户编辑或删除任何特定记录。它还有一个按钮，允许用户向此表添加新记录。重要的是要看到，编辑表实际上不会导致数据库中任何内容更改。相反，它作为通往多个其他编辑模块的网关。

### 编辑记录和更新记录模块

如果回顾状态图，您会看到编辑表模块通向另外三个模块。编辑记录模块显示一条记录并允许用户编辑记录中的数据。但是，直到用户提交更改后，数据库才会实际更新，因此编辑记录是一个两步过程。在用户在编辑记录模块中确定更改后，程序控制权会转移到更新记录模块，该模块实际处理请求并对数据库进行更改。

### 添加记录和处理添加模块

添加记录与编辑类似，因为它需要两个步骤。第一个模块（添加记录）生成一个表单，允许用户输入新记录的详细信息。一旦用户确定了记录数据，处理添加模块就会创建并实现将新记录合并到表中所需的 SQL。

### 删除记录模块

删除记录是一个简单的过程。不需要任何其他用户输入，因此只需要一个模块来处理删除请求。

## 设计系统

状态图非常有用，因为它可以让您查看整个过程的概览。然而，仍然需要更多规划，因为基本状态图留下了许多未解答的问题。例如：

- 编辑表模块是否需要为每个表重复？
- 如果是这样，我是否还需要所有其他编辑模块的副本？
- 我可以自动化此过程吗？
- 如果底层数据结构发生更改怎么办？
- 如果我想将类似结构应用到另一个数据库怎么办？
- 我如何允许将查询添加到系统中？

### 为什么要弄得这么复杂？

编写一个专门用于管理间谍数据库的系统很有诱惑力。这种系统的优势在于它将确切地知道如何处理与间谍系统相关的问题。例如，operationID 是代理表中的外键引用，因此应尽可能通过下拉列表进行选择。如果您构建一个特定模块来处理编辑代理表，就可以实现这一点。

但是，如果您有多个表，此过程会很快变得难以管理。本质上，您需要为每个表创建添加、更新和删除模块，这会真的累积起来。

更好的做法是拥有一个智能过程，可以为数据库中的任何表构建编辑屏幕。如果您的程序可以在需要时自动检测外键字段并生成相应的用户界面元素（HTML SELECT 子句），那就更好了。事实上，您可以构建一整套可与任何数据库一起使用的通用例程库。这正是我选择的方法。准备通用函数需要多花一点工作，但当您只需几分钟就能为新数据库创建系统时，这种努力就会得到回报。





## 构建函数库

虽然dbMaster系统是本书中最大的示例，但大部分出人意料地简单。系统的核心是一个名为dblib.php的文件。这个文件根本不打算在用户的浏览器中运行。相反，它包含一个函数库，用于简化任何数据库的编码。我尽可能将PHP代码存储在这个库中。系统中的所有其他PHP程序都使用库中的各种函数。这种方法有许多优点：

- 由于代码不需要重复，总代码大小更小。
- 如果我想改进一个模块，我只需在库中改进一次，而不是在多个地方。
- 修改代码库以使其与另一个数据库配合使用非常简单。
- 每个特定模块的详细信息都隐藏在单独的库中，因此我在编写每个PHP页面时可以专注于整体情况。
- 这些例程可以重复用于处理数据库中的任何表。
- 这些例程可以自动适应数据结构的变化。
- 我包含了基本操作所需的所有PHP页面。
- 这些函数可以轻松重用于更多特定于项目的PHP页面。
- 该库可以轻松重用于另一个项目。

图12.11显示了更详细的状态图。

![](img/0491b556bd59d854a92ff3f00714cc3a_452_0.png)

图12.11 状态图的详细视图。

当你开始查看实际代码时，你会发现大多数PHP程序都非常简单。它们通常只是为库函数收集数据，将程序控制权交给该函数，然后打印函数生成的任何输出。

## 编写非库代码

我在此描述本项目中除库以外的所有部分。库模块由其他PHP程序的需求驱动，因此先查看其他程序是合理的。

## 准备数据库

本段的数据库与第11章中使用的数据库几乎相同。我添加了一个表来存储查询。所有其他表与第11章中的相同。创建此新版本间谍数据库的SQL脚本可在CD上找到，名为buildSpy.sql。

注意，我从第11章稍微修改了数据库，因为新版本将几个查询作为数据的一部分！为了使程序相当安全，我不希望普通用户能够执行查询。我也不希望用户仅限于我在构建此系统时想到的少数几个查询。一种解决方案是在数据库中存储一组查询，并允许适当的用户（拥有特殊密码的用户）修改查询。我将我的新表称为storedQuery表。它可以在系统中像其他表一样操作，因此拥有密码访问权限的用户可以添加、编辑和删除查询。如果你没有管理员密码，则只能使用已经定义的查询。以下是用于构建storedQuery表的其他代码：

```
########################################
## build storedQuery table
########################################
DROP TABLE IF EXISTS storedQuery;
CREATE TABLE storedQuery (
    storedQueryID int(11) NOT NULL AUTO_INCREMENT,
    description varchar(30),
    text TEXT,
    PRIMARY KEY (storedQueryID)
);

INSERT INTO storedQuery VALUES (
    null,
    'agent info',
    'SELECT * FROM agent'
);
```

storedQuery表有三个字段。description字段保存每个查询的简短英文描述。text字段保存查询的实际SQL代码。请注意，text字段是特殊的TEXT数据类型。我这样做是因为查询有时比varchar字段的255字符最大值更长。

## 检查spyMaster.php程序

dbMaster.php程序是进入系统的入口。对系统的所有访问都来自此页面。它有两个主要部分。一部分处理普通用户的查询，另一部分允许授权用户进行更高级的访问。每个部分都封装了一个HTML表单，该表单将请求发送到特定的PHP程序。第一部分包含少量PHP代码，用于设置查询列表框。

![](img/0491b556bd59d854a92ff3f00714cc3a_454_0.png)

当你像我在这里这样将SQL语法存储在SQL数据库内部时，正确的SQL语法非常重要。特别要注意跟踪单引号和双引号。要包含某些查询所需的单引号，请在引号前加上反斜杠字符。例如，假设我想存储以下查询：

```
SELECT * FROM agent WHERE agent.name = 'Bond';
```

我实际上会存储以下文本：

```
SELECT * FROM agent WHERE agent.name = \'Bond\'
```

## 创建查询表单

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Spy Master Main Page</title>
<?php include "dbLib.php"; ?>
</head>
<body>
<h1>Spy Master</h1>
<form action = "viewQuery.php"
method = "post">
<fieldset>
<h2>View Data</h2>
<select name = "queryID" size = "10">
</php>
/*get queries from storedQuery table
$dbConn = connectToDb();
$Query = "SELECT * from storedQuery";
$result = mysql_query($Query, $dbConn);
while($row = mysql_fetch_assoc($result)){
$currentQuery = $row['storedQueryID'];
$theDescription = $row['description'];
print <<<HERE
<option value = "*$currentQuery">$theDescription</option>
HERE;
} // end while
?>
</select>
<button type = "submit">
execute request
</button>
</fieldset>
</form>
```

大部分代码是普通HTML。HTML代码建立了一个表单，当用户按下提交按钮时调用viewQuery.php。我添加了一些PHP代码，根据storedQuery表中的条目生成一个特殊的输入框。该表单构成了图12.1的顶部。

## 包含dbLib库

首先要注意的是include()语句。此命令允许你导入另一个文件。PHP读取该文件并将其解释为HTML。包含的文件可以包含HTML、层叠样式表（CSS）或PHP代码。间谍数据程序的大部分功能都存储在dbLib.php库程序中。

![](img/0491b556bd59d854a92ff3f00714cc3a_455_0.png)

我将include语句放在其自己的PHP段中，因此库文件被加载到HTML标题中。我这样做是为了能够将CSS文件包含在库中，而不必在每个单独的PHP程序中包含CSS。

系统中的所有其他PHP程序都以包含dbLib.php开始。完成此操作后，库中的每个函数都可以像局部定义的函数一样访问。这为编程系统提供了巨大的能力和灵活性。

**警告** 对于此示例程序，我将所有文件放在同一目录中，但在实际部署中，最好将库文件移出服务器路径。包含密码的PHP代码不应让坏人看到。只需更改include语句以反映库文件的本地路径。例如：include "/usr/aharris/libraries/dblib.php" 从名为libraries的目录中获取文件，该目录位于我正常的htdocs路径之外。

## 连接到间谍数据库

当我连接到间谍数据库时，dblib库的实用性立即显现出来。我不必担心自己正在连接到哪个数据库，而是简单地调用dblib()中的connectToDb()函数。在当前代码中，我不需要担心连接到数据库的细节。使用库，我可以编写一次连接代码，并根据需要重用该函数。

回顾上面显示的spyMaster.php代码。请注意，connectToSpy()函数返回一个我可以用于其他数据库活动的数据连接指针。

**技巧** 使用库连接到数据库还有另一个优势。如果你将此代码移植到另一个系统，很可能会有不同的方式来登录数据服务器。如果连接到服务器的代码是集中式的，那么当你想要更新代码时，只需在一个地方更改。这比在几十个程序中搜索mysql_connect()函数的每个引用要高效得多。此外，如果你想将本书中的基于MySQL的代码转换为SQLite或其他数据库系统，你只需更改connectToSpy()函数。这很酷，对吧？

## 检索查询

我决定将一系列预打包的查询编码到一个表中。（我将在viewQuery程序部分更详细地解释我的原因。）主表单必须显示查询描述列表，并让用户选择其中一个查询。我使用SQL SELECT语句从storedQuery表中提取所有内容。然后，我使用storedQuery中的description和text字段来构建一个多行列表框。每个项目显示查询的描述，并向下一个程序提供一个主键，以便程序可以在数据库中查找查询并执行它。

## 创建编辑表格表单

spyMaster程序的后半部分显示数据库中的所有表，并允许用户选择一个表以供以后编辑。系统中的大部分功能来自



浏览本节。令人惊讶的是，页面的这一特定部分根本没有 PHP 代码。HTML 表单将用户发送到 editTable.php 程序。

```
<form action = "editTable.php"
method = "post">
<fieldset>
<h2>Edit / Delete table data</h2>
<label>Password</label>
<input type = "password"
name = "pwd"
value = "absolute" />
<select name = "tableName"
size = "5">
<option value = "agent">agents</option>
<option value = "specialty">specialties</option>
<option value = "operation">operations</option>
<option value = "agent_specialty">agent_specialty</option>
<option value = "storedQuery">storedQuery</option>
</select>
<button type = "submit">
edit table
</button>
</fieldset>
</form>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_457_0.png)

为了方便调试，我预先将密码字段填充了相应的密码。在生产环境中，你当然应该让密码字段保持空白，这样用户就不能在没有密码的情况下进入系统。

## 构建 viewQuery.php 程序

当用户选择一个查询时，程序控制权将转移到 viewQuery.php 程序。这个程序本身出奇地只做了很少的事情：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>View Query</title>
<?php include "dbLib.php"; ?>
</head>
<body>
<h1>Query Results</h1>
<?php
$dbConn = connectToDb();
// get $queryID from previous form
$queryID = filter_input(INPUT_POST, "queryID");
$queryID = mysql_real_escape_string($queryID);
// use the queryID to get the requested query from the database
$sql = "SELECT * FROM storedQuery WHERE storedQuery.storedQueryID = $queryID";
$result = mysql_query($sql) or die(mysql_error());
$row = mysql_fetch_assoc($result);
$theQuery = $row["text"];
//print "Query: $theQuery";
print qToTable($theQuery);
print mainButton();
?>
</body>
</html>
```

一旦 viewQuery.php 连接到库，它就会使用库中的函数连接到数据库。然后它从前一个表单中提取 $queryID 值，并使用该值从数据库中获取实际查询（记住，查询只是存储在数据库中的文本）。然后将查询传递给 qToTable() 函数，该函数完成大部分实际工作。它接受传递给它的任何查询，并将该查询的结果作为 XHTML 输出返回。

## 为什么要将查询存储在数据库中？

你可能会问，我为什么选择将查询存储在数据库中。毕竟，我本可以让用户直接输入查询，或者提供一个允许用户搜索特定值的表单。这两种方法都有优势，但它们也带来一些风险。允许从 Web 表单直接访问您的数据非常危险。恶意用户可以引入特洛伊木马命令来窥探您的数据、更改数据，甚至从数据库中删除信息。

我有时会构建一个表单，其中包含创建 SQL 查询所需的足够信息，然后在客户端表单中构建该查询。（听起来像是一个不错的章末练习，对吧？）在这种情况下，我将查询存储在另一个表中。具有管理访问权限的人可以向数据库添加新查询，但普通用户不能。我预先将许多有用的查询加载到 storedQuery 数据库中，然后添加在需要时随时添加新查询的功能。缺点仍然存在（主要是普通用户无法构建自定义查询），但这比基于用户输入构建查询的系统要安全得多。

这种技术对于没有视图的旧版 MySQL 也很有用。无论查询变得多么复杂，我只需编写一次，然后将其存储在数据库中。查询成为数据的一部分。当然，如果你使用的是较新版本的 MySQL，你的查询可以包含视图和表，但它们仍然与数据一起存储。

str_replace() 函数是必要的，因为 SQL 查询包含单引号 (') 字符。当我将查询存储为 VARCHAR 实体时，查询中嵌入的单引号会引起问题。解决此问题的常规方法是使用反斜杠，它表示该标记不应立即解释，而应被视为数据的一部分。但问题是，当我尝试执行查询时，反斜杠仍然在字符串中。str_replace() 函数将所有 `'` 实例替换为简单的单引号 (')。请注意，qToTable() 函数实际上并不会向屏幕打印任何内容。它所做的只是构建一个复杂的 HTML 代码字符串。viewQuery.php 程序将代码打印到屏幕上。

![](img/0491b556bd59d854a92ff3f00714cc3a_460_0.png)

一般来说，库代码不应直接向屏幕打印任何内容。相反，它应该将值返回到调用它的程序。这允许数据有多种用途。例如，如果 qToTable() 函数直接向屏幕打印，你就无法使用它来生成文件。由于库代码返回一个值但并不对该值做任何实际处理，因此调用该函数的代码有自由以多种方式使用结果。

mainButton() 函数生成一个简单的 XHTML 表单，将用户引导回 spyMaster.php 页面。尽管这段代码相对简单，但它被频繁重复，因此将其存储在函数中比在系统的每个页面中复制粘贴更合理。

## 查看 editTable.php 程序

editTable.php 遵循一个熟悉的模式。它包含少量 PHP 代码，但大部分实际工作被交给了库函数。此模块的主要工作是检查管理密码。如果用户没有相应的密码，则禁止进一步访问系统。如果用户拥有正确的密码，则非常强大的 tToEdit() 函数提供对添加、编辑和删除函数的访问。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr"
xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Edit table</title>
<?php include("dbLib.php"); ?>
</head>

<body>
<h1>Edit Table</h1>

<?php

//check password
$pwd = filter_input(INPUT_POST, "pwd");
$tableName = filter_input(INPUT_POST, "tableName");

if ($pwd == $adminPassword){
    $dbConn = connectToDb();
}

//sanitize $tableName before using it in SQL
$tableName = mysql_real_escape_string($tableName);

print toEdit("*$tableName");
} else {
    print "<h2>You must have administrative access to proceed</h2>\n";
} // end if
print mainButton();

?>
```

$pwd 值来自 spyMaster.php 页面中的一个字段。$adminPassword 值存储在 dbLib.php 中。（默认管理密码是 absolute，但你可以通过编辑 dbLib.php 将其更改为任何你想要的密码。）请记住，由于 $tableName 将用于 SQL 查询，因此应使用 mysql_real_escape_string() 函数对其进行清理。

## 查看 editRecord.php 程序

editTable.php 程序创建一个复杂的表单，可用于编辑或删除记录，或向特定表添加新记录。

当用户选择编辑记录（通过按下记录行中的 Edit 按钮）时，将调用 editRecord.php 程序。该程序期望名为 $tableName、$keyName 和 $keyVal 的参数。这些由 toEdit() 自动提供的变量，帮助 editRecord 构建一个返回用户所选记录的查询。（你可以阅读 toEdit() 的描述以了解此工作原理的详细信息。）

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Edit Record</title>
<?php include "dbLib.php"; ?>
</head>
<body>
<h1>Edit Record</h1>
<?php

$dbConn = connectToDb();

// expects $tableName, $keyName, $keyVal
$tableName = filter_input(INPUT_POST, "tableName");
$keyName = filter_input(INPUT_POST, "KeyName");
$keyVal = filter_input(INPUT_POST, "keyVal");

$tableName = mysql_real_escape_string($tableName);
$keyName = mysql_real_escape_string($keyName);
$keyVal = mysql_real_escape_string($keyVal);

$query = "SELECT * FROM $tableName WHERE $keyName = $keyVal";

//print rToEdit($query);
print smartRToEdit($query);
print mainButton();

?>
</body>
</html>
```

editRecord.php 程序从前一个表单中检索值，并使用它们来构建查询。然后将此查询传递给 smartRToEdit() 库函数。该函数接受单记录查询，并返回允许用户适当更新记录的 HTML 代码。

## 查看 updateRecord.php 程序

smartRToEdit() 函数调用另一个名为 updateRecord.php 的 PHP 程序。该程序调用一个库函数，该函数实际将用户的更改提交到数据库。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```





```
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Update Record</title>
<?php include "dbLib.php"; ?>
</head>

<body>
<h2>Update Record</h2>
<?php
$dbConn = connectToDb();

$fieldNames = "";
$fieldValues = "";

foreach ($_REQUEST as $fieldName => $value){
if ($fieldName == "tableName"){
$theTable = $value;
} else {

$fieldName = mysql_real_escape_string($fieldName);
$value = mysql_real_escape_string($value);

$fields[] = $fieldName;
$values[] = $value;
} // end if
} // end foreach

print updateRec($theTable, $fields, $values);

print mainButton();
?>
</body>
</html>
```

如果将字段名和值作为数组发送，updateRec() 函数会更方便。因此，updateRecord.php 中的 PHP 代码将 $_REQUEST 数组转换为一个字段数组和一个值数组。这两个数组被传递给 updateRec() 函数进行处理。当然，任何来自表单且将用于 SQL 语句的变量都会通过 mysql_real_escape_string() 进行处理，以防止攻击。

## 查看 deleteRecord.php 程序

deleteRecord.php 程序的运作方式现在已经很熟悉了。它主要作为 dblib 库中某个函数的包装器。在这种情况下，程序只是从之前的表单中检索变量，对其进行清理，然后将这些值（当前表的名称、键字段的名称以及当前记录的键值）发送到 delRec() 函数。该函数删除记录，并返回关于操作成功或失败的消息。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Delete Record</title>
<?php include("dblib.php"); ?>
</head>
<body>
<h2>Delete Record</h2>
<?php
$dbConn = connectToDb();

//retrieve data
$tableName = filter_input(INPUT_POST, "tableName");
$keyName = filter_input(INPUT_POST, "keyName");
$keyVal = filter_input(INPUT_POST, "keyVal");

$tableName = mysql_real_escape_string($tableName);
$keyName = mysql_real_escape_string($keyName);
$keyVal = mysql_real_escape_string($keyVal);

print delRec($tableName, $keyName, $keyVal);
print mainButton();
?>
</body>
</html>
```

## 查看 addRecord.php 程序

添加记录虽然需要两个不同的步骤，但实际上与编辑记录非常相似。addRecord.php 程序调用 tOAdd() 函数，该函数构建一个表单，允许用户向当前选定的任何表中添加数据。不需要向该函数发送除表名以外的任何信息，因为 tOAdd() 会自动生成键值。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<?php include "dblib.php"; ?>
<title>Add a Record</title>
</head>
<body>
<h2>Add Record</h2>
<?php
$dbConn = connectToDb();
$tableName = filter_input(INPUT_POST, "tableName");
$tableName = mysql_real_escape_string($tableName);
print tOAdd($tableName);
print mainButton();
?>
</body>
</html>
```

## 查看 processAdd.php 程序

addRecord.php 程序调用的 tOAdd() 函数并不实际添加记录。相反，它在屏幕上放置一个 HTML 表单，允许用户输入新记录的数据。当用户提交此表单时，他会被传递到 processAdd.php 程序，该程序调用库代码中的 procAdd()。procAdd() 函数生成将新记录添加到表中所需的适当 SQL 代码。为此，procAdd() 需要知道字段名和值。名称和值以数组形式传递给函数，这与 updateRecord.php 中的情况相同。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<?php include "dbLib.php"; ?>
<title>Process Add</title>
</head>
<body>
<h2>Process Add</h2>
<?php
$dbConn = connectToDb();

$fieldNames = "--";
$fieldValues = "--";

foreach ($_REQUEST as $fieldName => $value){
if ($fieldName == "tableName"){
$theTable = $value;
} else {

$fieldName = mysql_real_escape_string($fieldName);
$value = mysql_real_escape_string($value);

$fields[] = $fieldName;
$values[] = $value;
} // end if
} // end foreach

print procAdd($theTable, $fields, $values);

print mainButton();
?>
</body>
</html>
```

## 创建 DBLIB 库模块

虽然本章中我描述了几个 PHP 程序，但其中大部分都很简单。dblib 库代码完成了大部分繁重的工作。拥有像 dblib 这样的库使数据编程变得相当容易，因为你不必了解所有 dblib 细节就能让它工作。你只需要对库中的函数、每个函数期望的输入以及它将产生的输出有基本的了解即可。

虽然这个库包含大量代码（实际上超过 500 行），但库代码中没有新概念。仔细查看这段代码很有价值，因为它可以让你很好地了解如何创建自己的库。你还会发现，了解库的最好方法莫过于深入其内部探究。

## 设置 CSS 样式

一些最简单的元素可能会产生深远的影响。这句格言的一个例子就是将 CSS 样式存储在库代码中。系统中的每个程序都使用库中指定的样式运行。这意味着你可以通过操作一个 CSS 文件（作为普通 HTML 包含在 PHP 文件中）来轻松更改整个系统的外观和感觉。

```
<link rel = "stylesheet"
type = "text/css"
href = "dblib.css" />
```

![](img/0491b556bd59d854a92ff3f00714cc3a_467_0.png)

当你包含一个文件时，它会被解释为 HTML，而不是 PHP。这意味着你可以在包含文件中放置任何 HTML 代码，它会自动插入到 `include` 函数出现的任何输出位置。我利用这一事实在库中包含了一个 CSS 块。如果你想在库文件中放置 PHP 代码，请在库文件中用 PHP 标签（`<?php?>`）包围你的 CSS。我没有在书中打印 CSS 代码，但如果你想了解我是如何实现视觉布局的，请务必查看光盘上的代码。

## 设置系统全局变量

库文件的另一个巨大优势是能够设置和使用在整个系统中都有意义的变量。由于系统中的每个 PHP 程序都包含该库，因此都可以访问库文件主部分中声明的任何变量。当然，你需要使用 `global` 关键字来从函数内部访问全局变量。

```
<?php
//variables
$userName = "root";
$dbPass = "xfdaio";
$serverName = "localhost";
$adminPassword = "absolute";
$dbName = "ph_6";
$dbConn = "";
$mainProgram = "spyMaster.php";
```

我在系统全局变量中存储了几个关键数据点。$userName、$dbPass 和 $serverName 变量用于设置数据连接。我这样做是因为我希望人们能够为自己的数据库重用我的库。他们肯定需要更改这些信息才能连接到自己的 MySQL 副本。让他们在变量中更改这些数据，比在实际程序代码中更改要安全得多。如果你正在编写可重用的代码，请考虑将代码适配者可能更改的任何内容移到变量中。

$adminPassword 变量保存用于在系统中编辑数据的密码。同样，我希望任何重用此库的人（包括我自己）都能更改此值，而无需在代码中翻找。

$mainProgram 变量保存系统“控制面板”程序的 URL。在间谍系统中，我希望在每个屏幕上都提供访问 spyMaster.php 的途径。mainButton() 函数将使用此信息在系统的每个屏幕上提供返回主页面的链接。

只要你的数据按照本章后面（在名为“优化你的数据”的部分中）发布的指南进行组织，你就可以通过仅更改这些变量来从 dbLib 程序构建一个全新的数据应用程序，使库指向你服务器上的数据。根本不需要编辑 PHP！

## 连接到数据库

connectToDb() 函数是间谍系统的基础。它使用系统级变量生成数据库连接。如果无法连接到数据库，它会打印一条错误消息。如果数据连接不成功，mysqli_error() 函数会打印一条 SQL 错误消息。这些信息对最终用户可能没有帮助，但在调试系统时可能会给你一些启示。

```
function connectToDb(){
//connects to the DB
```





```php
global $serverName, $userName, $dbPass, $dbName;
$dbConn = mysql_connect($serverName, $userName, $dbPass);
if (!$dbConn){
print "<h3>problem connecting to database...</h3>\n";
print "<h3>" . mysql_error() . "</h3>\n";
} // end if
// end connectToDb();

$select = mysql_select_db("$dbName");
if (!$select){
print "<h3>problem selecting database...</h3>\n";
print "<h3>" . mysql_error() . "</h3>\n";
} // end if
return $dbConn;
// end connectToDb
```

connectToDb() 函数返回一个数据库连接，该连接在系统生命周期内传递给数据库的众多查询中被随后使用。由于所有详细信息都在变量中，当您连接到新数据库时，根本不需要修改此程序；只需更改访问变量即可。

## 从查询中创建快速列表

我在 SpyMaster 库中创建了一些函数，但这些函数在项目的最终版本中未被使用。qToList() 函数是一个很好的示例。此程序接受任何 SQL 查询，并返回描述数据的简单格式化 HTML 片段。我在调试时发现这种格式很有用，因为没有复杂的格式妨碍。

```php
function qToList($query){
//given a query, makes a quick list of data
global $dbConn;
$output = "<p> \n";
$result = mysql_query($query, $dbConn);

while ($row = mysql_fetch_assoc($result)){
 foreach ($row as $col=>$val){
 $output .= "<b>$col:</b> $val<br />\n";
 } // end foreach
 $output .= "</p>\n" ;
} // end while
return $output;
} // end qToList
```

请注意，我不必担心在库中对数据进行清理。各种 PHP 程序会处理这件事。当变量传递给库时，我可以安全地假设它已经为 SQL 使用进行了清理。

## 从查询构建 HTML 表格

qToTable() 函数比 qToList() 功能更强大一些。它可以从任何有效的 SQL SELECT 语句构建 HTML 表格。代码使用 mysql_fetch_field() 函数从查询结果中确定字段名。它还会遍历结果的每一行，打印与记录对应的 HTML 行。

```php
function qToTable($query){
//given a query, automatically creates an HTML table output
global $dbConn;
$output = "";
$result = mysql_query($query, $dbConn);

//get column headers

//get field names
while ($field = mysql_fetch_field($result)){
$output .= "<th>$field->name</th>\n";
} // end while
$output .= "</tr>\n";

//get row data as an associative array
while ($row = mysql_fetch_assoc($result)){
$output .= "<tr>\n";
//look at each field
foreach ($row as $col=>$val){
$output .= "<td>$val</td>\n";
} // end foreach
$output .= "</tr>\n";
} // end while
$output .= "</table>\n";
return $output;
} // end qToTable
```

viewquery.php 程序调用 qToTable() 函数，但每当您希望将 SQL 查询格式化为 HTML 表格时（事实证明这相当常见），都可以使用它。

![](img/0491b556bd59d854a92ff3f00714cc3a_471_0.png)

如果您关注现代 Web 开发趋势，可能会注意到表格不再常用于布局（例如，我在本书中就避免了这种做法）。然而，表格并非邪恶。它们只是不打算用作通用页面布局工具。HTML 表格对于显示表格数据很有用，而 SQL 查询的结果几乎是最表格化的数据了。

## 为编辑 SQL 表构建 HTML 表格

如果用户具有适当的访问权限，她应该被允许添加、编辑或删除数据库中任何表的记录。虽然 qToTable() 适合查看任何 SQL 查询的结果，但它不提供这些功能。tToEdit() 函数基于 qToTable()，但有几个不同之处：

- tToEdit() 不接受查询，而是接受表名。您无法直接编辑连接查询（或视图），只能编辑表，因此这一限制是合理的。tToEdit() 创建一个返回指定表中所有记录的查询。
- 除了打印表格数据外，tToEdit() 还会向每条记录添加两个微型表单。
- 一个表单包含 editRecord.php 程序启动记录编辑过程所需的所有数据。
- 添加到每条记录的另一个表单会发送删除记录所需的所有数据，并调用 deleteRecord.php 程序。

HTML 表格底部还有一个表单，允许用户向此表添加记录。该表单包含 addRecord.php 程序所需的信息。tToEdit() 函数确实是 dbLib 工具包的核心，值得研究。

```php
function tToEdit($tableName){
//given a table name, generates HTML table including
//add, delete and edit buttons

$tableName = filter_input(INPUT_POST, "tableName");
$tableName = mysql_real_escape_string($tableName);

global $dbConn;
$output = "";
$Query = "SELECT * FROM $tableName";

$result = mysql_query($Query, $dbConn);

$output .= "<table border = '1'>\n";
//get column headings

//get field names
$output .= "<tr>\n";
while ($field = mysql_fetch_field($result)){
    $output .= " <th>$field->name</th>\n";
} // end while

//get name of index field (presuming it's first field)
$keyField = mysql_fetch_field($result, 0);
$keyName = $keyField->name;

//add empty columns for add, edit, and delete
$output .= "<th></th><th></th><th>\n";
$output .= "</tr>\n\n";

//get row data as an associative array
while ($row = mysql_fetch_assoc($result)){
    $output .= "<tr>\n";
    //look at each field
    foreach ($row as $col=>$val){
        $output .= " <td>$val</td>\n";
    } // end foreach

    //build little forms for add, delete and edit

    //delete = DELETE FROM <table> WHERE <key> = <keyval>
    $keyVal = $row["$keyName"];
    $output .= <<< HERE

<td>
<form action = "deleteRecord.php"
method = "post">
<fieldset class = "tiny">
<input type = "hidden"
       name = "tableName"
       value = "$tableName" />
<input type = "hidden"
       name = "keyName"
       value = "$keyName" />
<input type = "hidden"
       name = "keyVal"
       value = "$keyVal" />
<input type = "submit"
       value = "delete" />
</fieldset>
</form>
</td>
```

HERE;

//update: won't update yet, but set up edit form
$output .= <<< HERE
</td>
<form action = "editRecord.php"
     method = "post">
<fieldset class = "tiny">
<input type = "hidden"
       name = "tableName"
       value = "$tableName" />
<input type = "hidden"
       name = "keyName"
       value = "$keyName" />
<input type = "hidden"
       name = "keyVal"
       value = "$keyVal" />
<input type = "submit"
       value = "edit" />
</fieldset>
</form>
</td>
```

HERE;

$output .= "</tr>\n\n";
} // end while

//add = INSERT INTO <table> {values}
//set up insert form send table name
$keyVal = $row["$keyName"];
$output .= <<< HERE
<tr>
<td colspan = "6">
<form action = "addRecord.php"
method = "post">
<fieldset class = "tiny">
<input type = "hidden"
name = "tableName"
value = "$tableName" />
<button type = "submit">
add a record
</button>
</fieldset>
</form>
</td>
</tr>
</table>
```

HERE;

return $output;
} // end tToEdit
```

请仔细查看编辑和删除记录的表单。这些表单包含带有表名、键字段名和记录编号的隐藏字段。后续函数将使用这些信息来构建与特定表格行关联的记录特定的查询。您可能需要查看 tToEdit() 生成的 XHTML 源代码才能真正理解此函数。

此程序生成一个包含几十个小表单的页面。我用于管理大型表单的 CSS 在嵌入表格中的表单（这些表单大多如此）上看起来不太对劲，因此我向 fieldset 属性添加了一个 tiny 类。这使我能够为在表格内显示小表单设置新的 CSS 规则。另请注意，我使用了隐藏字段来传递数据，因为我发现在这一特定情况下，这比会话变量更方便。

## 创建用于编辑记录的通用表单

tToEdit() 创建的表格会调用名为 editRecord.php 的程序。该程序接受一条记录的查询。它根据该查询的结果打印出一个 HTML 表格。tToEdit() 的输出如图 12.12 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_475_0.png)

图 12.12 tToEdit() 函数易于编写，但非常危险。

tToEdit 函数生成一个非常简单的 HTML 表单。每个字段都有一个对应的文本框。这种方法的优点是它适用于任何表。然而，使用此表单风险相当大。

- 不应允许用户更改主键，因为这会编辑其他记录，可能会产生灾难性后果。
- operationID 字段是外键引用。此字段的唯一有效条目是与 operation 表中的记录对应的整数。用户无法知道特定整数与哪个操作相关。更糟的是，她可以在字段中输入任何数字（或任何文本）。结果将是不可预测的，但几乎肯定是不好的。





我在接下来的 smartRToEdit() 函数中修复这些缺陷，但首先要研究这个更简单的函数，因为 smartRToEdit() 是基于 rToEdit() 的。

```php
function rToEdit( $query){
    //given a one-record query, creates a form to edit that record
    //works on any table, but allows direct editing of keys
    //use smartRToEdit instead if you can

    global $dbConn;
    $output = "";
    $result = mysql_query($query, $dbConn);
    $row = mysql_fetch_assoc($result);

    //get table name from field object
    $fieldObj = mysql_fetch_field($result, 0);
    $tableName = $fieldObj->table;

    $output .= <<< HERE
<form action = "updateRecord.php"
    method = "post">

<fieldset>

    <input type = "hidden"
        name = "tableName"
        value = "$tableName" />

HERE;

    foreach ($row as $col=>$val){
    $output .= <<<HERE
    <label>$col</label>
    <input type = "text"
        name = "$col"
        value = "$val" />

HERE;
    } // end foreach
    $output .= <<< HERE
<button type = "submit">
update this record
</button>
</fieldset>
</form>
HERE;
return $output;
} // end rToEdit;
```

![](img/0491b556bd59d854a92ff3f00714cc3a_477_0.png)

如果普通的 rToEdit() 函数如此危险，你可能会好奇我为什么要包含它。答案很简单。rToEdit 可以用于数据库中绝对任何表。接下来更高级的 smartRToEdit() 更安全，但它依赖于对数据设计的一些假设。如果你需要构建自己的数据访问函数，可以以更简单的 rToEdit() 为基础，并根据你的数据设计实现自己的安全功能。

## 构建更智能的编辑表单

smartRToEdit() 函数在 rToEdit() 的基本设计基础上构建，但弥补了 rToEdit() 设计中的几个主要缺陷。请看更智能的代码：

```php
function smartRToEdit( $query){
    //given a one-record query, creates a form to edit that record
    //Doesn't let user edit first (primary key) field
    //generates dropdown list for foreign keys
    //MUCH safer than ordinary rToEdit function

    // --restrictions on table design--
    //foreign keys MUST be named tableID where 'table' is table name 
    // (because mySQL doesn't recognize foreign key indicators)
    // I also expect a 'name' field in any table used as a foreign key
    // (for same reason)

    global $dbConn;
    $output = "";
    $result = mysql_query($query, $dbConn);
    $row = mysql_fetch_assoc($result);

    //get table name from field object
    $fieldObj = mysql_fetch_field($result, 0);
    $tableName = $fieldObj->table;
    $output .= <<< HERE
<form action = "updateRecord.php"
method = "post">
<fieldset>
<input type = "hidden"
name = "tableName"
value = "$tableName" />
<dl>
HERE;

    $fieldNum = 0;
    foreach ($row as $col => $val){
    if ($fieldNum == 0){
    //It's primary key. don't make textbox,
    //but store value in hidden field instead
    //user shouldn't be able to edit primary keys
    $output .= <<< HERE
<dt>$col</dt>
<dd>$val
<input type = "hidden"
name = "$col"
value = "$val" /></dd>
HERE;
    } else if (preg_match("/(.*)ID$/", $col, $match)) {
    //it's a foreign key reference
    // get table name (match[1])
    //create a listbox based on table name and its name field
    $valList = fieldToList($match[1], $col, $fieldNum, "name");

    $output .= <<<HERE
<dt>$col</dt>
<dd>$valList</dd>
HERE;
    } else {
        $output .= <<<HERE
<dt>$col</dt>
<dd>
<input type = "text"
    name = "$col"
    value = "$val" /></dd>
HERE;
    } // end if
    $fieldNum++;
    } // end foreach
    $output .= <<< HERE
</dl>
<button type = "submit">
    update this record
</button>
</fieldset>
</form>

HERE;
return $output;
} // end smartRToEdit
```

使这个函数变得“智能”的，是它能够检查记录中的每个字段，并猜测该字段的类型。图 12.13 显示了 smartRToEdit() 程序的结果，以便你可以将其与图 12.12 中不那么聪明的函数进行比较。

## 确定字段类型

就此函数而言，记录中有三种字段类型需要以不同方式处理。

- 主键。如果一个字段是主键，其值需要传递给下一个程序，但用户不应能够编辑它。

![](img/0491b556bd59d854a92ff3f00714cc3a_480_0.png)

图 12.13 smartRToEdit 函数防止了许多可能的错误。

- 外键。如果一个字段是对另一张表的外键引用，用户只能间接编辑其值。最佳方法是提供一个下拉列表框，显示用户能够识别的值。这些值中的每一个都对应次要记录中的一个键。例如，在图 12.13 中，operationID 字段有一个列表框。operationID 字段是 agent 表中的一个外键引用。普通的 rToEdit() 函数允许用户在文本框中输入任何索引编号，而没有任何真正的指示说明哪些数据与该索引相关。此版本构建一个显示操作名称的下拉列表。与这些名称关联的键值存储在每个 option 的 value 属性中。（详情将在 fieldToList() 函数中介绍。）用户不需要知道任何关于外键引用或关系结构的知识——他只需从列表中选择一个操作即可。每次用户选择添加记录时，该列表都会动态生成，因此它始终反映机构中的所有操作。

- 既不是主键也不是次要键。在这种情况下，我打印一个简单的文本框，以便用户可以输入字段的值。在所有情况下，输出都将反映字段的当前值。

### 处理主键

主键值对程序来说比对用户更重要。我决定显示它，但绝不使其以任何方式可编辑。主键不应被编辑，而应仅通过添加或删除记录来更改。

我依赖一些约定来确定一个字段是否是主键。我假设记录中的第一个字段（字段编号 0）是主键。这是一个非常常见的约定，但并非通用。由于在此示例中我创建了数据设计，我可以确定每个表中的字段编号 0 都是主键。对于该字段，我只是在普通的 HTML 表格行中打印了字段名和值。我在一个隐藏字段中添加了键的值，以便下一个程序可以访问它。

你可以使用第 9 章中描述的 mysql_fetch_field() 函数来确定一个字段是否是主键。每个字段都有一个 "primary_key" 标识符，如果该字段是主键则为 1，否则为 0。我曾在所有数据库上使用此技术时遇到问题，因此我改用这里描述的技术。

### 识别外键

不幸的是，没有可靠的方法（至少在 MySQL 中）来确定一个字段是否是外键引用。我不得不依赖命名约定，以确保我的程序将字段识别为外键引用。我决定，数据库中所有外键字段都将带有外表的名称，后跟值 ID。例如，对 operation 表的外键引用在我的数据库中将始终称为 operationID。

遵循这个约定本身就是明智的，因为它使字段名易于记忆。在 smartRToEdit() 中，这变得至关重要，因为这是判断字段是否为外键引用的唯一方法。我使用了一个 else if 子句来检查任何不是主键（已在 if 子句中检查）的字段的名称。preg_match() 函数让我可以使用强大的正则表达式匹配来确定字段的名称。

我使用以下语句来确定一个字段是否是外键：

```php
} else if (preg_match("/(.*)ID$/", $col, $match)) {
```

它使用一个简单但强大的正则表达式：/(.*)ID$/。这个表达式查找任何以 ID 结尾的行。（回顾，$ 表示字符串的结尾。）".*" 表示任意数量的字符。.* 两边的括号告诉 PHP 将 ID 之前的所有字符存储在一个名为 $match 的特殊数组中。由于该表达式中只有一个要匹配的模式，ID 之前的所有字符都包含表名。因此，这个正则表达式获取字段名并确定它是否以 ID 结尾。如果是，字段名的开头部分（除 ID 之外的所有内容）将存储在 $match[1] 中。如果 $col 包含 operationID，此行返回 TRUE（因为 operationID 以 ID 结尾），表名（operation）将存储在 $match[1] 中。





## 构建外键列表框

如果某个字段是外键引用，则有必要构建一个包含用户可读的某种有意义值的列表框。由于我在几个地方都需要此功能（而 smartRToEdit() 已经相当复杂，因此我构建了一个名为 fieldToList() 的新函数。该函数（本章“从字段构建列表框”部分将详细说明）基于表名和字段名构建下拉式 HTML 列表。与其在这里担心 fieldToList() 函数的细节，不如我直接弄清楚它需要哪些参数，并打印该函数的结果。

## 处理常规字段

任何不是主键或外键的字段都由 else 子句处理，该子句会打印出 rToEdit() 样式的文本框供用户输入。此文本框处理所有允许普通用户输入的字段，但不会捕获某些错误（例如将字符串数据放入数值字段，或数据长度超过底层字段所接受的长度）。这些都是良好的代码改进方向。如果数据设计师没有按照我的约定命名外键引用，则这些字段仍可使用文本框进行编辑，但 rToEdit() 可能出现的错误值得关注。

> 这些特殊字段也是使用 filter_input 高级过滤技术的绝佳场所，这可以帮助您验证输入是否为有效的电子邮件地址、整数或其他格式。

## 提交记录更新

无论是 rToEdit() 还是 smartRToEdit() 的最终结果，都是一个包含表名和一堆字段名及值的 HTML 表单。updateRecord.php 获取这些值，在调用 updateRec() 函数之前将其转换为数组。与在 smartRToEdit() 或 rToEdit() 之后所体现的那种有些模糊的上下文中处理相比，将字段和值作为数组来处理要容易得多。

```php
function updateRec($tableName, $fields, $vals){
//expects name of a record, fields array values array
//updates database with new values

global $dbConn;

$output = "";
$keyName = $fields[0];
$keyVal = $vals[0];

$query = "";

$query .= "UPDATE $tableName SET \n";
for ($i = 1; $i < count($fields); $i++){
    $query .= $fields[$i];
    $query .= " = ";
    $query .= $vals[$i];
    $query .= ",\n";
} // end for loop

//remove last comma from output
$query = substr($query, 0, strlen($query) - 2);

$query .= "\nWHERE $keyName = '$keyVal'";

$result = mysql_query($query, $dbConn);
if ($result){
    $query = "SELECT * FROM $tableName WHERE $keyName = '$keyVal'";
    $output .= "<h1>update successful</h1>\n";
    $output .= "<h2>new value of record:</h2>";
    $output .= qToTable($query);
} else {
    $output .= "<h3>there was a problem...</h3><pre>$query</pre>\n";
} // end if
return $output;
} // end updateRec
```

updateRec() 的主要工作是根据传递给它的参数构建 SQL UPDATE 语句。它期望一个表名、一个包含字段名的数组，以及另一个包含字段值的数组。UPDATE 语句主要是一系列字段名和值，可以通过 for 循环遍历 $fields 和 $vals 数组轻松获得。

创建查询后，将其提交到数据库。更新的成功或失败会作为输出字符串的一部分返回给用户。

## 删除记录

与添加或更新相比，删除记录实际上非常简单。所需的只是表名、键字段名和键字段值。deleteRec() 函数接受这些参数，并使用它们来构建 SQL DELETE 语句。惯例一样，操作的成功或失败会作为输出字符串的一部分返回。

```php
function delRec ($table, $keyName, $keyVal){
//deletes $keyVal record from $table
global $dbConn;
$output = "";
$query = "DELETE from $table WHERE $keyName = '$keyVal'";
//print "query is $query<br>\n";
$result = mysql_query($query, $dbConn);
if ($result){
$output = "<h3>Record successfully deleted</h3>\n";
} else {
$output = "<h3>Error deleting record</h3>\n";
} //end if
return $output;
} // end delRec
```

## 添加记录

添加新记录与编辑记录非常相似。这是一个两步过程。第一个屏幕构建一个可用于添加记录的页面。我使用了 smartRToEdit() 函数中的技术，以确保主键和外键引用得到适当编辑。

```php
function tToAdd($tableName){
//given table name, generates HTML form to add an entry to the
//table. Works like smartRToEdit in recognizing foreign keys
global $dbConn;
$output = "";
//process a query just to get field names
$query = "SELECT * FROM $tableName";
$result = mysql_query($query, $dbConn) or die(mysql_error());
$output .= <<<HERE
<form action = "processAdd.php"
method = "post">
<fieldset>
<dl>
<dt>Field</dt>
<dd>Value</dd>
HERE;
$fieldNum = 0;
while ($theField = mysql_fetch_field($result)){
$fieldName = $theField->name;
if ($fieldNum == 0){
//it's the primary key field. It'll be autoNumber
$output .= <<<HERE
<dt>$fieldName</dt>
<dd>AUTONUMBER
<input type = "hidden"
name = "$fieldName"
value = "null">
</dd>
HERE;
} else if (preg_match("/(.* )ID$/", $fieldName, $match)) {
//it's a foreign key reference. Use fieldToList to get
//a select object for this field
$valList = fieldToList($match[1],$fieldName, 0, "name");
$output .= <<<HERE
<dt>$fieldName</dt>
<dd>$valList</dd>
HERE;
} else {
//it's an ordinary field. Print a text box
$output .= <<<HERE
<dt>$fieldName</dt>
<dd><input type = "text"
name = "$fieldName"
value = "">
</dd>
HERE;
  } // end if
  $fieldNum++;
} // end while
$output .= <<<HERE
</dl>

<input type = "hidden"
       name = "tableName"
       value = "$tableName">
<button type = "submit">
add record
</button>
</fieldset>
</form>
HERE;

return $output;
} // end tToAdd
```

该函数创建的 INSERT 语句将 NULL 用作主键值，因为系统中所有表都设置为 AUTO_INCREMENT。我使用了与 smartRToEdit() 中相同的正则表达式技巧来识别外键引用。如果存在外键引用，我使用 fieldToList() 构建了一个下拉列表，以显示该字段的所有可能值并发送适当的键。任何未被识别为主键或外键的字段都将有一个普通文本框。

## 处理添加的记录

tToAdd() 函数将其结果发送到 processAdd.php，后者会像 updateRecord.php 一样重新组织数据。字段名和值被转换为数组，并传递给 procAdd() 函数。

```php
function procAdd($tableName, $fields, $vals){
  //generates INSERT query, applies to database
  global $dbConn;

  $output = "";
  $query = "INSERT into $tableName VALUES (";

  foreach ($vals as $theValue){
      $query .= "'$theValue', ";
  } // end foreach

  //trim off trailing space and comma
  $query = substr($query, 0, strlen($query) - 2);

  $query .= ")";

  $output = "query is $query<br>\n";

  $result = mysql_query($query, $dbConn);
  if ($result){
      $output .= "<h3>Record added</h3>\n";
  } else {
      $output .= "<h3>There was an error</h3>\n";
  } // end if
  return $output;
} // end procAdd
```

procAdd() 的主要工作是使用 tToAdd() 的结果构建 SQL INSERT 语句。此插入操作被传递到数据库，用户会收到关于插入尝试结果的报告。

## 从字段构建列表框

smartRToEdit() 和 tToAdd() 都需要遵循特定模式的下拉式 HTML 列表。在这两种情况下，我都需要构建一个列表，允许用户根据记录中的其他字段选择键值。此列表应设置为可指示列表中的任何值为当前选定值。fieldToList() 函数接受四个参数，并使用它们来构建恰好这样的列表。

```php
function fieldToList($tableName, $keyName, $keyVal, $fieldName){
    //given table and field, generates an HTML select structure
    //named $keyName. values will be key field of table, but
    //text will come from the $fieldName value.
    //$keyVal indicates which element is currently selected

    global $dbConn;
    $output = "";
    $query = "SELECT $keyName, $fieldName FROM $tableName";
```



```php
$result = mysql_query($query, $dbConn);
$output .= "<select name = \"$keyName\">\n";
$recNum = 1;
while ($row = mysql_fetch_assoc($result)){
    $theIndex = $row["$keyName"];
    $theValue = $row["$fieldName"];
    $output .= <<<HERE
<option value = "$theIndex"
HERE;
// make it currently selected item
if ($theIndex == $keyVal){
    $output .= " selected = \"selected\"";
} // end if
// end if
$output .= ">$theValue</option>\n";
$recNum++;
} // end while
$output .= "</select>\n";
return $output;
} // end fieldToList
```

fieldToList() 函数首先生成一个查询，返回外键表中的所有记录。我根据此查询的结果构建一个 HTML SELECT 对象。在遍历所有记录时，我检查当前记录是否对应 $keyVal 参数。如果是，则在 HTML 中选中该元素。

## 创建将用户返回主页面的按钮

为了简化导航，我在每个 PHP 程序的末尾添加了一个按钮，用于将用户返回到程序的主页面。mainButton() 程序创建一个非常简单的表单，调用 $mainProgram 变量中指定的任何程序，该变量在库的顶部指明。

```php
function mainButton(){
// creates a button to return to the main program

global $mainProgram;

$output = <<< HERE
<form action = "$mainProgram"
method = "get"
<fieldset class = "tiny">
<button type = "submit">
return to main screen
</button>
</fieldset>
</form>
HERE;
return $output;
} // end mainButton
?>
```

## 进阶

本章的练习展示了完整的数据驱动型 Web 应用能够做什么。不过，这仅仅是个开始。我对 dbLib 工具的真正目标是将其作为您自己数据项目的起始平台。

## 优化您的数据

如果您可以从头开始构建数据设计，有几条准则需要牢记。如果您遵循这些准则，dbLib 将能够无需任何修改即可使用您的数据库：

- 将每个表的主键设为表名后跟 ID 值。如果您使用此约定，dbLib 将能够自动识别数据库中的所有主键和外键（即使 MySQL 本身并不总能做到这一点）。
- 将主键设为每个表的第一个字段。这本身就是一种常见约定，但当需要区分主键和外键时，这能让 dbLib 的工作变得轻松。
- 对所有主键使用自动编号。这并非绝对必要，但这是一种良好做法，因为它是保证键唯一性的简便方法。
- 对所有字段名使用 camelCase。这将帮助您的数据在区分大小写的环境中正常工作。
- 使用下划线字符在两个表名之间描述关联表（table1_table2）。这允许系统猜测多对多连接的查询（尽管我尚未实现此功能）。
- 指定所有主键和外键。尽管 dbLib 目前尚未使用此功能，但将这些值在数据中明确列出仍然很有用。
- 如果表用作外键引用，请确保它有一个名为 name 的字段。从外键创建下拉列表的机制会查找 name 字段作为向用户展示的信息（尽管您可以轻松更改此行为）。

## 重用 dbLib 模块

dbLib 模块的设计目标是足够灵活，可与任何数据库配合使用。将此代码重用于完全不同的目的其实非常简单。以下是步骤：

1. 构建您的数据库。如果可能，请根据本章前面“优化您的数据”部分构建数据库。如果数据库已根据不同方案创建，您可能需要稍作修改，以确保一切无缝协作。
2. 将所有 PHP 文件复制到新目录。拿走所有文件，将其放入服务器 htdocs 路径下的新目录中。
3. 将 spyMaster.php 重命名为更符合您应用程序的名称。给它一个反映数据库主要用途的名称。
4. 设置 dbLib.php 中的变量。dbLib.php 顶部列出的全局变量可能是您需要更改的唯一内容。使用这些变量指定数据库位置、数据库设置、管理密码等等。
5. 修改 dbLib.css 样式表。系统中的每个页面都使用同一个样式表，因此修改此样式表应该能轻松创建您自己的外观和感觉。
6. 自定义应用程序。基本功能应该运行正常，但您可能希望重新组织事物，以便让用户使用更轻松。例如，拥有一个自定义 addAgent 页面，其中包含添加专长的按钮，那将非常棒。这样，如果用户有一个具有新专长的代理，就可以即时创建该新专长。
7. 测试。事情总会出错。在发布应用程序之前，请务必仔细测试。
8. 备份您的数据。不要忘记定期备份数据。事情总会出错，您不希望丢失宝贵数据。

## 摘要

SpyMaster 系统的细节可能令人眼花缭乱，但总体效果是一种您可以轻松更新和修改的灵活设计。该系统可以接受对底层数据库的修改，并且可以用相对较小的努力适应完全不同的数据集。

虽然您在本章没有学习任何新的 PHP 语法，但您看到了一个关于编写可重用和灵活代码的示例。您学习了如何使用包含文件来简化复杂系统的编码，以及如何构建带有实用程序例程的库文件。您学习了如何编写可适应多个数据集的代码以及防止某些用户错误的代码。您学习了如何构建帮助关联关系型数据结构的程序。您在本章学到的内容构成了所有数据驱动型 Web 编程的基础，而这反过来又构成了电子商务和内容管理系统的支柱。

## 挑战

1. 添加一个模块，允许用户交互式查询数据库。首先创建一个页面，允许用户输入代理名称并根据该代理返回数据。请务必防范 SQL 注入！
2. 完成基本代理搜索后，添加复选框，允许显示某些代理方面（操作和技能）。
3. 构建允许搜索数据其他方面的程序，包括技能和操作。
4. 构建一个程序，列出每个代理的技能以及该代理的其他数据。请注意，为此您需要对数据库进行第二次查询。
5. 创建您自己的数据结构，并使用 dbMaster 允许访问数据。
6. 对您的新系统进行特定于您的数据的修改。

# 索引

### 符号

" (引号), 26
$myCounter 变量, 113
$place 数组, 120
$_REQUEST 数组, 160–163
$sizeType 变量, 49
$UserName 变量, 26
$verse 变量, 30
-> (箭头语法), 257
. (连接运算符), 178
; (分号), 27
= (等号), 25
== (等于) 运算符, 64–65
[] (方括号), 220
\n (换行) 字符, 185
{ } (花括号), 84

### A

verse( ) 函数中接受参数, 89–90
访问 XML 中的节点, 318–319
访问方法, 修改属性, 280
访问修饰符
    文件, 查看, 208–209
    "r", 212
Ace or Not 程序, 66–69
Ace 程序, 61–62
action 属性, 36–37
添加
    条件, 353–354, 413–414
    通用标记, 288–290
    标头, 288–290
    字母, 196–197
    类的方法, 276–280
    PHP
        向 HTML 页面添加命令, 11–12
        网页, 11
    记录, 339, 426–427, 463–466
    标记, 259–261
    文本, 259–261, 287
    文本框, 268–269
    WHERE 子句, 412–413
    单词, 189–195
添加记录模块, 429
addRecord.php 程序, 444
addWord( ) 函数, 189
临时列表, 构建, 263–264
冒险生成器程序, 327–330, 356–359, 370
年龄, 故障排除, 394–395
agent_speciality 表, 418–419
代理表, 创建, 401–403
Apache
    配置, 10
    安装, 4–5
API (应用程序编程接口)
    用于 XML 的简单 API (SAX), 314
    simpleXML, 314
应用程序编程接口。另见 API
应用程序



- 构建, 421
  - 主屏幕, 查看, 422-423
  - 非库代码, 编写, 432-446
  - 查询结果, 查看, 423
  - 记录
    - 添加, 426-427
    - 删除, 426-427
    - 编辑, 425
    - 更新, 425-426
  - 表格, 查看, 424-425

- 应用
  - 数组, 114-117, 121-125
  - 数据库, 334-335
  - 空数据集, 182
  - 多个值, 69-72
  - 数值变量, 31
  - 主键, 459-460
  - "r" 访问修饰符, 212
  - 正则表达式, 219-221
  - 常规字段, 461
  - 脚本中的变量, 23
  - while 循环, 110-113
  - XML, 312

- Aptana, 7
- array() 函数, 117, 158
- 数组, 101
  - $place, 120
  - $_REQUEST, 160-163
  - 应用, 114-117
  - 关联数组
    - 内置, 159-163
    - 创建, 155-159
    - foreach 循环, 159
    - 二维, 169-173
  - 属性, 157
  - 文件, 读取, 212
  - foreach 循环, 153-155
  - 表单
    - 在其中应用, 121-125
    - HTML, 124-125
    - 从中读取, 125-126
  - 生成, 116-117
  - 保留, 139
  - 列表, 从中创建, 290-292
  - 循环, 查看, 117
  - 多维数组, 163-169
  - 预加载, 117-118
  - 大小调整, 118
  - 字符串, 拆分为, 176-177
  - This Old Man 程序, 118-121
  - 二维, 从中格式化表格, 291-292
- 箭头语法 (->), 257
- ASCII 值, 179
- Ask A Question 表单, 34-38
- 赋值
  - 数值, 33
  - 向变量赋值, 25-26
- 关联数组
  - 内置, 159-163
  - 创建, 155-159
  - foreach 循环, 159
  - 二维, 169-173
- assoc.php 程序, 156
- asXML() 方法, 317
- 属性
  - action, 36-37
  - 数组, 157
  - XML, 313
- 倒序计数, 108-109
- badSpy 数据库, 392-393
- badWhile.php 程序, 112
- basicArray.php 程序, 114
- 基本数组, 114. 另请参阅 数组

- 生成, 116-117
- basicMultiArray 程序, 164
- Binary Dice 程序, 69-71
- 块, 300, 310-311
- 布尔函数, 77
- borderMaker.php 程序, 43-50
- 边框, CSS, 43-50
- break 语句, 75
- 暴力法, 186
- buildButton() 函数, 377-378
- 构建
  - 临时列表, 263-264
  - 应用程序, 421. 另请参阅 应用程序
  - 关联数组, 156-158
  - borderMaker.html 页面, 44-47
  - 类. SuperHTML 对象, 285-286
  - 构造函数, 278-279
  - DbLib 模块, 446-466
  - 定义列表, 291
  - 文档, 254-255
  - 下拉菜单, 269-271
  - 表单, 35-36, 176, 456-458
  - HTML 文件, 240-243
  - 函数库, 431
  - 列表框, 466-468
  - 列表, 263-264
  - 循环, 106
  - 主逻辑, 182-184
  - 主文件, 240
  - 表单对象, 294-295
  - 操作表, 409-411
  - 预格式化查询, 42-43
  - QuizMachine.php 控制页面, 227-234
  - 选择对象, 295-296
  - story.php 页面, 54-55
  - Story 程序 HTML 页面, 52-54
  - 表格, 数据规范化, 400-403
  - 二维关联数组, 172-173
  - viewQuery.php 程序, 436-439
  - 视图, 407-415
  - 网页, 256-257
  - 规范循环, 113-114
- buildTable() 方法, 266
- buildTop() 函数, 257
- 内置关联数组, 159-163
- 按钮
  - 创建, 467-468
  - 提交, 34

### c

- calcNumPetals 函数, 97-98
- cartoonifier.php 程序, 212
- 层叠样式表. 另请参阅 CSS
- 区分大小写, 312
- 字符
  - 换行符 (\n), 185
  - 范围, 220
  - 文本字段, 确定长度, 337
  - 转换, 179
  - 值, 起始, 193
- 复选框, 响应, 78-81
- 检查列表框, 386
- chorus() 函数, 88-89
- 类
  - Critter, 创建实例, 275
  - 文件, 重用, 280-282
  - 方法, 添加, 276-280
  - 父类, 从中继承, 282-284
  - 属性, 检索, 275-276
  - SimpleCritter, 定义, 274
  - SuperHTML 对象, 285-286
- 子句
  - else, 68-69
  - LIKE, 354
  - 多个 else if, 71-72
  - ORDER BY, 355-356
  - WHERE, 353
  - 添加, 412-413
  - 连接, 412
- 清除游戏, 186-187
- 关闭文件, 209-210
- CMSs (内容管理系统), 299-303
  - 现有, 301-303
  - SimpleCMS 系统, 303-311
  - XCMSs, 323-325
- 代码
  - Ace or Not 程序, 66-69
  - Ace 程序, 61-62
  - addRecord.php 程序, 444
  - Adventure Generator 程序, 327-330, 356-359, 370
  - assoc.php 程序, 156
  - badWhile.php 程序, 112
  - basicArray.php 程序, 114
  - basicMultiArray 程序, 164
  - Binary Dice 程序, 69-71
  - borderMaker.php 程序, 43-50
  - cartoonifier.php 程序, 212
  - countByFive.php 程序, 106-108
  - dbMaster 程序, 421-422
  - 调试, 162
  - deleteRecord.php 程序, 443-444
  - 显示错误, 16
  - editRecord.php 程序, 440-441
  - editTable.php 程序, 439-440
  - 封装, 查看, 87-88
  - Fancy Old Man 程序, 119-120
  - foreach.php 程序, 154-155
  - formReader.php 程序, 160
  - hiJacob.php 程序, 23-25
  - hiUser.php 程序, 37
  - HTML, 打印, 386
  - imageIndex.php 程序, 215-218
  - listSegments.php 程序, 379
  - loadSonnet.php 程序, 210
  - mailMerge.php 程序, 223
  - 主体
    - Petals 游戏, 94
    - Poker Dice 程序, 135-136
  - 主逻辑, 构建, 182-184
  - 非库代码, 编写, 432-446
  - Old Man 程序, 82-84
  - Param.php 程序, 85-87
  - Persistence 程序, 128
  - Petals Around the Rose 程序, 58-59, 93-99
  - Pigify 程序, 179
  - Pig Latin Translator 程序, 173-176
  - Poker Dice 程序, 102-103, 135-150
  - processAdd.php 程序, 444-446
  - Properties.php 程序, 258
  - QuizMachine.php 程序, 202-205, 226-251
  - 重复, 110-111
  - Roll Em 程序, 58-60
  - saveSonnet.php 程序, 205-207
  - showAdventure.php 程序, 379
  - showHero 程序, 363
  - showHeroTable.php 程序, 367
  - showSegment.php 程序, 371
  - simpleFor.php 程序, 103
  - spyMaster.php 程序, 433
  - Story 程序, 21-23, 50-55
  - 样式, 65
  - Switch Dice 程序, 72-75
  - 测试, 134
  - This Old Man 程序, 数组, 118-121
  - ThreePlusFive.php 程序, 31-32
  - Tip of the Day, 19-20
  - updateRecord.php 程序, 441-443
  - 变量, 生成, 376-377
  - 查看, 24, 305-306
  - viewQuery.php 程序, 436-439
  - Word Search 程序, 151-153, 179-200
  - XML, 查看, 317
  - XMLDemo 程序, 315
- 列, 限制, 352
- 合并表格, 411
- 命令, 214. 另请参阅 函数
  - DESCRIBE, 338-339
  - file(), 225-226
  - INSERT, 339-340
  - PHP, 添加, 11-12
  - phpInfo(), 13
  - SELECT, 340-341
  - SOURCE, 342-343
  - UNIX, 219
- 逗号分隔值 (CSV), 347
- 注释, SQL, 342
- 比较表单和结果, 75-78
- 比较运算符, 64-65
- 连接
  - 数据规范化, 407
  - 运算符, 178
- 条件
  - 添加, 353-354
  - 创建, 63-64
  - 连接查询, 添加, 413-414
  - 循环
    - 构建以继续, 113
    - 配置以结束, 105
    - 多个, 生成, 354-355
    - 负结果, 66
- 配置
  - action 属性, 36-37
  - agent 表, 401-403
  - Apache, 10
- 数组, 多维, 163-169
- Ask A Question 表单, 34-38
- 关联数组, 155-159
- 按钮, 467-468
- 条件, 63-64
- 结束循环, 105
- 构造函数, 286-288
- CSS 样式, 446
- 数据库, 333-336
- 数据规范化, 400-401
- 目录句柄, 218
- 文件句柄, 208
- 表单, 293
- 查询, 433-434
- 函数, 84, 90
- 实例, critter 类, 275
- 连接, 411-412
- 主逻辑, 238-239
- 多行字符串, 30-31
- 对象, 273-276
- PHP, 16
- 主键, 338
- 属性, setter, 279
- 查询, 365-366
- 响应页面, 181-182
- 安全, 9-10
- 超级表单, 267-269
- 表格, 333-334, 345-350
- 变量, 446-447
- 字符串, 25
- 确认添加, 427
- 连接
  - 数据库, 332, 361-366, 370-371, 436, 447
  - 另请参阅 数据库
  - 数据连接, 376-377
  - 服务器, MySQL, 344-345
- 构造函数
  - 构建, 278-279
  - 创建, 286-288
- 内容块, 查看, 310-311
- 内容管理系统. 另请参阅 CMSs
- 贡献内容, 300
- 转换数字, 406
- Cookie, 131, 134
- countByFive.php 程序, 106-108
- 计数器, 跟踪, 131
- 计数, 146-147
  - 倒序, 108-109
  - 使用表单字段, 127-129
  - 使用 for 循环, 103-105
  - 值, 145-146
- 创建新表部分, 345
- CREATE TABLE 语句, 338
- CREATE VIEW 语句, 408
- Critter 类实例, 275
- CSS (层叠样式表)
  - 边框, 43-50
  - 样式, 211, 446
  - 表格, 309
  - 查看, 307-309
- CSV (逗号分隔值), 347
- 花括号 {}, 84
- 自定义变量, 28-29

### d

- 数据库, 327. 另请参阅 MySQL
  - 应用, 334-335
  - badSpy, 392-393
  - 连接, 322, 361-366, 370-371, 436, 447
  - CREATE TABLE 语句, 338
  - 创建, 333-336
  - 环境, 6
  - 管理, 330-331
  - 修改, 386-389
  - phpMyAdmin, 343-344
  - 选择, 365
  - spy, 392
  - 表格. 另请参阅 表格
- 数据连接, 376-377
- 数据规范化
  - badSpy 数据库, 392-393
  - 连接, 407
  - 配置, 400-401
  - 设计, 395-400
  - 数据不一致问题, 393-394
  - 多对多关系, 415-420
  - spy 数据库, 392
  - SQL 函数, 403-407
  - 表格, 构建, 400-403
  - 视图, 构建, 407-415
- 数据类型, MySQL, 336
- DATEDIFF() 函数, 404-405
- 日期, 404. 另请参阅 数字
- dbLib 库, 434-435
- dbLib 模块
  - 构建, 446-466
  - 重用, 469
- dbMaster 程序, 421-422
- 调试, 162, 436
  - 代码, 162
- 小数点, 33
- 定义
  - 关系类型, 398-399
  - SimpleCritter 类, 274
- 定义列表, 构建, 291
- 删除记录模块, 429
- deleteRecord.php 程序, 443-444
- 删除记录, 426-427, 462-463
- 依赖项, 确保功能性, 398
- DESCRIBE 命令, 338-339
- 设计. 另请参阅 配置
  - CMSs, 304
  - 数据规范化, 395-400





- 数据结构，357-359
- SpyMaster 系统，428-430
- Story 程序，50-55
- 检测数组大小，118
- 开发环境，安装，5-7
- DevPHP，7
- 目录
  - 文件，215-222
  - 句柄，创建，218
- 显示错误，16
- 显示单个片段，371-374
- 距离
  - 查询，166-167
  - 存储，168
- 文档
  - 构建，254-255
  - XML。另请参阅 XML
- 驱动器系统，从中加载文件，210-212
- 下拉菜单，构建，269-271
- 删除表，342
- Drupal，302-303

### E
- 编辑
  - 游戏，202-203, 234-243
  - 记录，381-385, 425, 454-456
  - SQL 表，450-454
  - 表，346
- 编辑器，7
- 编辑记录模块，429
- editRecord.php 程序，440-441
- 编辑表模块，429
- editTable.php 程序，439-440
- 元素
  - CSS，308。另请参阅 CSS
  - 表单
    - 读取，43, 47-48
    - 选择，50
  - item，308
  - select，读取，48-49
  - XML，318。另请参阅 XML
- else 子句，68-69
- 嵌入 URL，40-42
- 空数据集，应用，182
- 封装，272
  - 代码，查看，87-88
  - 函数，81-84
- 结束 HTML，99
- 无限循环，111-113
- 文件末尾，检查，212
- 实体关系图，397, 416-417
- 环境
  - 数据库，6
  - 开发，安装，5-7
  - PHP，6
- 等号 (=)，25
- 等于 (==) 运算符，64-65
- 错误
  - 调试，162
  - 显示，16
  - 数据不一致问题，393-394
  - 分号，27
- 转义字符串，375
- evaluate() 函数，142-145
- Excel CSV 格式，347
- 执行 MySQL，331-332
- 现有 CMS，300-301
- 现有服务器，使用，4-5
- 存在，循环，113-114
- 导出表，346-350
- 表达式，应用正则，219-221
- 可扩展标记语言。另请参阅 XML
- 扩展，17-18
- 提取
  - 从 XML 文件中提取数据，316, 324-325
  - 从日期中提取年份和月份，406-407

### F
- Fancy Old Man 程序，119-120
- fclose() 函数，209
- fgets() 函数，212
- 字段
  - 表单
    - 计数，127-129
    - 隐藏，130
  - 列表框，从中构建，466-468
  - 列表，故障排除，394
  - 多字段查询，42
  - 名称，368-369
  - 对象属性，369
  - 正则，应用，461
  - 文本，确定长度，337
  - 类型，选择，458-459
  - VARCHAR，337
- file() 命令，225-226
- file() 函数，214
- 文件
  - 访问修饰符，查看，208-209
  - action 属性，36-37
  - 类，重用，280-282
  - 关闭，209-210
  - 目录，215-222
  - 末尾，检查，212
  - 文件系统，保存到，205-207
  - 句柄，创建，208
  - HTML，构建，240-243
  - httpd.conf，11
  - 导入，255
  - 列表，218-219, 228-229
  - 加载，210-212, 214, 225-226
  - main.xml，313
  - 主文件，构建，240
  - 修改，214-215
  - 打开，207-208, 246-247
  - 读取，212
  - 选择，219
  - 文本，格式化，222-226
  - 查看，11
  - 写入，209
  - XML，316, 324-325。另请参阅 XML
- 填充游戏，187-189
- filter_has_var() 函数，77, 123
- filter_input_array() 函数，125
- filter_input() 函数，38, 81
- 防火墙，10。另请参阅 安全
- firstPass() 函数，137-139
- 浮点值，60
- 流程控制，58-59
- fopen() 函数，207-208
- foreach 循环
  - 数组，153-155
  - 关联数组，159
  - XML，319
- foreach.php 程序，154-155
- 外键，460
- 列表框，461
- for 循环
  - 计数，103-105
  - 修改，106-109
- 格式化
  - 代理表，401-403
  - 数组
    - 关联，155-159
    - 多维，163-169
  - 按钮，467-468
  - 条件，63-64
  - 构造函数，286-288
  - 数据库，333-336
  - 目录句柄，218
  - Excel CSV 格式，347
  - 文件句柄，208
  - 表单，293, 433-434
  - 函数，84, 90
  - 实例，critter 类，275
  - 连接，411-412
  - 从数组生成列表，290-292
  - 对象，273-276
  - 预格式化查询，构建，42-43
  - 属性，设置器，279
  - 查询，365-366
  - 随机数，58-61
  - 超级表单，267-269
  - 表，264-267, 292-293, 333-334, 345-350
  - 从二维数组，291-292
  - 文本，222-226
- formReader.php 程序，160
- 表单
  - 数组
    - 在其中应用，121-125
    - HTML，124-125
    - 从中读取，125-126
  - 提问，34-38
  - 构建，176, 456-458
  - 数据
    - 与 URL 嵌入，40-42
    - 不发送，39
  - 元素
    - 读取，43, 47-48
    - 选择，50
  - 字段
    - 计数，127-129
    - 隐藏，130
    - 格式化，293
  - HTML，构建，35-36
  - 输入，响应，296
  - 对象，构建，294-295
  - 打印，237-238
  - 查询，创建，433-434
  - 记录，编辑，454-456
  - 结果
    - 比较，75-78
  - 查看，270-271
  - 超级，创建，267-269
- Fortran 语言，105
- fputs() 函数，209
- 帧，304
- FROM_DAYS() 函数，406
- 函数
  - addWord()，189
  - array()，117, 158
  - 布尔，77
  - buildBottom()，257
  - buildTop()，257
  - calcNumPetals，97-98
  - chorus()，88-89
  - 创建，84, 90
  - DATETIMEDIFF()，404-405
  - 封装，81-84
  - evaluate()，142-145
  - fclose()，209
  - fgets()，212
  - file()，214
  - filter_has_var()，77, 123
  - filter_input()，38, 81
  - filter_input_array()，125
  - firstPass()，137-139
  - fopen()，207-208
  - fputs()，209
  - FROM_DAYS()，406
  - htmlentities()，317
  - input_has_vars()，78
  - isset()，134
  - key()，155
  - 库，构建，431
  - mail()，226
  - mysql_connect()，363
  - mysql_fetch_field()，368
  - mysql_query()，365
  - mysqli_real_escape_string()，375
  - NOW()，404
  - openDir()，218
  - parseList()，185-186
  - preg_replace()，219
  - printDice()，96-97
  - printForm()，98-99, 123
  - printGreeting()，95-96
  - rand()，58
  - readDir()，218
  - readFile()，214
  - rtrim()，177
  - setType()，33
  - showDice()，97
  - showEdit()，231-233
  - showPeople()，123
  - showTest()，229-231
  - split()，176-177
  - SQL()，403-407
  - str_replace()，214
  - strstr()，178
  - strtoupper()，185
  - substr()，177-178
  - unset()，134
  - 值，参数和，84-90
  - verse()，89-90

### G
- 游戏。另请参阅 代码
  - 冒险生成器程序，327-330
  - 攀爬，186-187
  - 编辑，202-203, 234-243
  - 填充，187-189
  - 玫瑰周围的花瓣程序，58-59, 93-99
  - 播放，203-204, 244-247
  - 扑克骰子程序，135-150
  - 打印，197-199
  - 拼图板，创建，195-196
  - QuizMachine.php 程序，226-251
  - 测验机程序，202-205
  - 单词搜索程序，179-200
- 生成
  - 基本数组，116-117
  - 多个条件，354-355
  - 变量，386
  - 为代码，376-377
  - 通用标签，添加，288-290
  - get 方法，39-40
  - getter 方法，279-280
  - 全局注册，19
  - 组，单选按钮，49-50

### H
- 句柄
  - 目录，创建，218
  - 文件，创建，208
- 标头
  - 添加，288-290
  - 查看，306-307
- hello.html 网页，13
- 英雄数据库，连接，362-366
- 隐藏表单，130
- hiJacob.php 程序，23-25
- hiUser.php 程序，37
- htmlentities() 函数，317
- HTML（超文本标记语言）
  - 关联数组，169-170
  - 结束，99
  - 文件，构建，240-243
  - 表单
    - 数组，124-125
    - 构建，35-36
    - 多维数组，165-166
    - PHP 命令，添加，11-12
    - 打印，386
  - 开始，94
- SuperHTML 对象，254-272
- 表
  - 从查询构建，449-450
  - 编辑 SQL 表，450-454
  - 从中检索数据，366-378
- httpd.conf 文件，11
- HTTP（超文本传输协议），127
- 超文本传输协议。另请参阅 HTTP

### I
- if 语句，61-66
- imageIndex.php 程序，215-218
- 图像，打印，60-61
- 导入文件，255
- 数据不一致问题，393-394
- 索引，imageIndex.php 程序，215-218
- 继承，272
  - 从父类，282-284
- 初始化哨兵变量，104-105, 113
- 输入，21
  - 表单，响应，296
- input_has_vars() 函数，78
- INSERT 命令，339-340
- 安装
  - Apache，4-5
  - 开发环境，5-7
  - MySQL，331
  - PHP，4-5
  - XAMPP，7-8
- 实例
  - critter 类，275
  - SuperHTML 对象，256
- 整数，33
- 接口
  - 主屏幕，查看，422-423
  - simpleXML API，314
- 插值，字符串，26
- 隔离布局，300
- isset() 函数，134
- item 元素，308

### J
- 连接
  - 创建，411-412
  - 查询，添加条件，413-414
  - 表，411
  - 视图，存储，414-415
  - WHERE 子句，412

### K
- 保持持久数据，126-130
- keepIt 数组，139
- key() 函数，155
- 键
  - 外键，460
  - 列表框，461
  - 主键
    - 应用，459-460
    - 配置，338

### L
- 布局，隔离，300
- 确定文本字段长度，337
- 字母，添加，196-197
- 库
  - dbLib，434-435
  - DbLib 模块，构建，446-466
  - 函数，构建，431
  - 非库代码，编写，432-446
- LIKE 子句，354
- 限制
  - 列，352
  - 行，353
- 行，拆分，226
- linkDemo.html 页面，39





- 链接表，419-420
- 列表框
  - 构建，466-468
  - 检查，386
  - 外键，461
- 列表
  - 数组，从中创建，290-292
  - 构建，263-264
  - 定义，构建，291
  - 字段，故障排除，394
  - 文件，218-219, 228-229
  - 快速，创建，448-449
  - SuperHTML 对象，262-264
  - 查看，229-234
- listSegments.php 程序，379
- 加载
  - 文件，210-212, 214, 225-226
  - PHP 页面，24
- loadSonnet.php 程序，210
- 本地服务器，运行，11-19
- 逻辑，配置，238-239
- 日志，查看，204-205, 250-251
- 循环，101
  - for
    - 使用...计数，103-105
    - 修改，106-109
  - 数组，查看，117
  - 构建，106
  - 条件
    - 构建以继续，113
    - 配置以结束，105
  - 无限，111-113
  - 存在，113-114
  - foreach
    - 数组，153-155
    - 关联数组，159
    - XML，319
  - 选择，114
  - 行为良好的，构建，113-114
  - while，应用，110-113
- 歌词，编写，121

### M

- Maguma Open Studio，7
- mail() 函数，226
- mailMerge.php 程序，223
- 主体代码
  - 花瓣游戏，94
  - 扑克骰子程序，135-136
- 主逻辑
  - 构建，182-184
  - 配置，238-239
- 主屏幕，查看，422-423
- main.xml 文件，313
- 管理
  - CMS。另请参阅 CMS
  - 数据库，330-331
  - phpMyAdmin，343-344
  - 用户，300
- 变量作用域，90-93
- 多对多关系，400
- 数据规范化，415-420
- 多对一关系，399
- 主文件，构建，240
- 匹配部分匹配，354
- 数学
  - 数值变量，使用，31-32
  - 运算符，33-34
  - 测量，308
- 菜单
  - 下拉，构建，269-271
  - 查看，309-310
- XML（可扩展标记语言），314
- 方法。另请参阅 函数
  - asXML()，317
  - buildTable()，266
  - 类，添加，276–280
  - get，39–40
  - Getter，279–280
  - startTable()，266
- 模式，安全，19
- 修改
  - 数据库，386–389
  - 文件，214–215
  - for 循环，106–109
  - 属性，280, 286–287
  - 记录，378–381
  - 哨兵变量，105–106
  - 字符串值，173–179
  - 表，345–350
  - UPDATE 语句，356
- Moodle，301
- 移动表，346–350
- 多维数组，163–169
- 多行字符串，创建，30–31
- 多个条件，生成，354–355
- 多个 else if 子句，71–72
- 多字段查询，42
- 多个值，应用，69–72
- MySQL，327, 331。另请参阅 数据库
  - 连接，344–345
  - 数据类型，336
  - 执行，331–332
  - 安装，331
  - 查询，350–356
  - 字符串，337
- mysql_connect 函数，363
- MySQL 控制台，332
- mysql_fetch_field() 函数，368
- mysql_query() 函数，365
- mysql_real_escape_string() 函数，375

### N

- 名称
  - 字段，368–369
  - 服务器，364
  - 存储，167–168
  - 用户，364
  - 值，157
  - 变量，25
- 浏览 PHP，1–3
- 负结果，66
- 换行符 (\n) 字符，185
- 节点，访问 XML，318–319
- 非库代码，编写，432–446
- 规范化。另请参阅 数据规范化
- NOW() 函数，404
- 数字
  - 转换，406
  - 随机，创建，58–61
- 数值，赋值，33
- 数值变量，应用，31

### O

- 面向对象编程 (OOP)，253, 271–296
- 对象，253–254
  - 字段属性，369
  - 格式化，273–276
  - 表单，构建，294–295
  - 属性，275
  - SAX，317
  - 安全，278
  - select，构建，295–296
  - SuperHTML，254–272, 285–286
- 老人程序，82–84
- 一对一关系，399
- OOP (面向对象编程)，253, 271–296
- openDir() 函数，218
- 打开文件，207–208, 246–247
- 操作信息，故障排除，394
- 操作表，构建，409-411
- 运算符
  - 比较，64-65
  - 连接，178
  - 等于 (==)，64-65
  - 数学，33-34
- 优化数据，468-469
- ORDER BY 子句，355-356
- 输出
  - CSS，211
  - 存储，221-222

### P

- 参数
  - 在 user( ) 函数中接受，89-90
  - 和函数值，84-90
- Param.php 程序，85-87
- 父类，继承自，282-284
- parseList( ) 函数，185-186
- 解析器，XML，314-317
- 解析结果，369-370
- 部分匹配，354
- 密码，364
- 百分比，308
- 持久性程序，128
- 持久数据，保持，126-130
- 《个人计算机》杂志，58
- 围绕玫瑰的花瓣程序，58-59, 93-99
- PHP
  - 代码。另请参阅 代码
  - 命令，添加，11-12
  - 配置，16
  - 环境，6
  - 安装，4-5
  - 加载，24
  - 浏览，1-3
  - 网页，11
- phpInfo() 命令，13
- phpMyAdmin 数据库，343-344
- Pigify 程序，179
- 猪拉丁语翻译器程序，173-176
- 游玩
  - 游戏，203-204, 244-247
- 扑克骰子程序，136-137
- 扑克骰子程序，102-103, 135-150
- 多态性，272
- POST 机制，375
- 预格式化查询，构建，42-43
- preg_grep( ) 函数，219
- 预加载数组，117-118
- 主键
  - 应用，459-460
  - 创建，338
- printDic( ) 函数，96-97
- printForm( ) 函数，98-99, 123
- printGreeting( ) 函数，95-96
- 打印
  - 表单，237-238
  - 游戏，197-199
  - HTML，386
  - 图像，60-61
  - 反向，194-195
  - 变量值，26-28
- 添加处理模块，429
- processAdd.php 程序，444-446
- 处理添加的记录，465-466
- 编程。另请参阅 代码
  - A 或不 A 程序，66-69
  - A 程序，61-62
  - addRecord.php 程序，444
  - 冒险生成器程序，327-330, 356-359, 370
  - assoc.php 程序，156
  - badWhile.php 程序，112
  - basicArray.php 程序，114
  - basicMultiArray 程序，164
  - 二进制骰子程序，69-71
  - borderMaker.php 程序，43-50
  - cartoonifier.php 程序，212
  - countByFive.php 程序，106-108
  - dbMaster 程序，421-422
  - 调试，162
  - deleteRecord.php 程序，443-444
  - 显示错误，16
  - editRecord.php 程序，440-441
  - editTable.php 程序，439-440
  - 封装，81-84
  - 花哨老人程序，119-120
  - foreach.php 程序，154-155
  - formReader.php 程序，160
  - hiJacob.php 程序，23-25
  - hiUser.php 程序，37
  - imageIndex.php 程序，215-218
  - listSegments.php 程序，379
  - loadSonnet.php 程序，210
  - mailMerge.php 程序，223
  - 主体代码
    - 花瓣游戏，94
    - 扑克骰子程序，135-136
  - 主逻辑，构建，182-184
  - 老人程序，82-84
  - OOP (面向对象编程)，253
  - Param.php 程序，85-87
  - 持久性程序，128
  - 围绕玫瑰的花瓣程序，58-59, 93-99
  - Pigify 程序，179
  - 猪拉丁语翻译器程序，173-176
  - 扑克骰子程序，102-103, 135-150
  - processAdd.php 程序，444-466
  - Properties.php 程序，258
  - QuizMachine.php 程序，202-205, 226-251
  - Roll Em 程序，58-60
  - saveSonnet.php 程序，205-207
  - showAdventure.php 程序，379
  - showHero 程序，363
  - showHeroTable.php 程序，367
  - showSegment.php 程序，371
  - simpleFor.php 程序，103
  - spyMaster.php 程序，433
  - 故事程序，21-23, 50-55
  - 样式，65
  - 开关骰子程序，72-75
  - 测试，134
  - 这个老人程序，数组，118-121
  - ThreePlusFive.php 程序，31-32
  - 每日提示，19-20
  - updateRecord.php 程序，441-443
  - viewQuery.php 程序，436-439
  - Web 服务器，3-4
  - 单词搜索程序，151-153, 179-200
  - XMLDemo 程序，315
- 属性
  - 访问方法，修改，280
  - 类，检索，275-276
  - 字段对象，369
  - 修改，286-287
  - 对象，275
  - Setter，创建，279
  - 标题，258-259
  - 值，Getter 方法，279-280
- Properties.php 程序，258
- 协议，HTTP，127
- 查询
  - agent_specialty 表，418-419
  - 创建，365-366
  - 距离，166-167
  - 表单，创建，433-434
  - 连接，添加条件，413-414
  - 多字段，42
  - MySQL，350-356
  - mysql_query( ) 函数，365
  - 预格式化，构建，42-43
  - 快速列表，创建，448-449
  - 响应，171-172
  - SQL。另请参阅 SQL
  - 存储，438
  - 查看，423
  - 查看查询模块，429
  - 快速列表，创建，448-449
- QuizMachine.php 程序，202-205, 226-251
- 引号 ('), 26

### R

- "r" 访问修饰符，212
- 单选按钮组，读取，49-50
- rand 函数，58
- 随机数，创建，58-61
- 范围，字符，220
- readDir( ) 函数，218
- readFile( ) 函数，214
- 读取
  - 来自表单的数组，125-126
  - 文件，212
  - 表单元素，43, 47-48
  - 单选按钮组，49-50
  - select 元素，48-49
- 记录。另请参阅 数据库
  - 添加，339, 426-427, 463-465
  - 删除，426-427, 462-463
  - 编辑，381-385, 425
  - 表单，编辑，454-456
  - 处理，465-466
  - 选择，378-381
  - 更新，425-426, 461-462
  - 查看，378-381
- 冗余，消除，397-398
- 注册，全局变量，19
- 正则表达式，应用，219-221
- 常规字段，应用，461
- 关系
  - 实体关系图，397
  - 多对多，400, 415-420
  - 多对一，399
  - 一对一，399
  - 类型，398-399
- 重复代码，110-111
- 响应复选框，78-81
- 响应页面，配置，181-182
- 结果
  - 表单
    - 比较，75-78
    - 查看，270-271
  - 函数上的数学运算，执行，405
  - 负，66
  - 解析，369-370
  - 查询，查看，423
  - 排序，355-356
  - 查看，204-205
- 从 HTML 表中检索数据，366-378
- 返回值，chorus( ) 函数，88-89
- 重用
  - 类文件，280-282
  - dbLib 模块，469
- Roll Em 程序，58-60
- 行
  - 限制，353
  - 表，格式化，292-293
- rtrim( ) 函数，177
- 规则
  - 数据规范化，395
  - XML（可扩展标记语言），312-313





- 运行
  - 本地服务器，11-19
  - 使用 SOURCE 命令的脚本，342-343

## s
- 安全模式，19
- saveSonnet.php 程序，205-207
- 将文件保存到文件系统，205-207
- SAX (Simple API for XML)，314
- 标量值，226
- 作用域，管理变量，90-93
### 作用域演示
- 查看，91-93
### 脚本
- action 属性，36-37
- 数据，检索，37-38
- 使用 SOURCE 命令运行，342-343
- 表，编写，341-342
- 变量，应用，23
### 搜索
- 日期，404
- 字符串，178
- 子字符串，177-178
### 安全
- 配置，9-10
- 对象，278
- 段，查看，371-374
- SELECT 命令，340-341
- select 元素，读取，48-49
### 选择
- 数据库，365
- 字段类型，458-459
- 文件，219, 223-224
- 表单元素，50
- 循环，114
- 记录，378-381
- select 对象，构建，295-296
- SELECT 语句，351
- 分号 (;)，27
- 无表单发送数据，39
### 哨兵变量
- 初始化，104-105, 113
- 修改，105-106
- 将内容分隔为块，300
### 服务器
- 现有，使用，4-5
- 本地，运行，11-19
- MySQL，连接，344-345
- 名称，364
- 安全，10. 另见 安全
- 启动，8-9
- 测试，8
- Web，3-4, 6
### 会话
- Cookie，134
- 数据，应用，133-134
- 启动，133
- 变量
  - 存储数据，130-134
  - 跟踪，162
- Setter，创建属性，279
- setType() 函数，33
- showAdventure.php 程序，379
- showDie() 函数，97
- showEdit() 函数，231-233
- showHero 程序，363
- showHeroTable.php 程序，367
- showPeople() 函数，123
- showSegment.php 程序，371
- showTest() 函数，229-231
- Simple API for XML (SAX)，314
- SimpleCMS 系统，303-311
- SimpleCritter 类，定义，274
- simpleFor.php 程序，103
- simpleXML API，314
- 单个段，显示，371-374
- 调整数组大小，118
- 排序结果，355-356
- 源代码。另见 代码
- SOURCE 命令，342-343
- 专业表，417-418
- split() 函数，176-177
- 拆分行，226
- 间谍数据库，392
- spyMaster.php 程序，433
- SpyMaster 系统设计，428-430
- SQLite，363
### SQL (结构化查询语言)
- 注释，342
- 函数，403-407
- MySQL，331. 另见 MySQL
- 表，编辑，450-454
- 方括号 ([ ])，220
### 启动。另见 执行
- HTML，94
- Poker Dice 程序，136
- 服务器，8-9
- 会话，133
- 字符的值，193
- startTable() 方法，266
- 状态图，创建，428-429
### 语句
- break，75
- CREATE TABLE，338
- CREATE VIEW，408
- if，61-66
- SELECT，351
- UPDATE，356
### 存储
- 数据
  - 使用会话变量，130-134
  - 在文本框中，129
- 距离，168
- 连接，创建视图，414-415
- 名称，167-168
- 输出，221-222
- 查询，438
- Story 程序，21-23
- 设计，50-55
### 字符串
- 数组，拆分为，176-177
- 转义，375
- 插值，26
- 多行，创建，30-31
- MySQL，337
- 搜索，178
- 修剪，177
- 值，修改，173-179
- 变量，创建，25
- str_replace() 函数，214
- strstr() 函数，178
- strtoupper() 函数，185
### 结构化查询语言 (SQL)
- 330
- 样式。另见 格式化
- 代码，65
- CSS，211, 446
- 提交按钮，34
- substr() 函数，177-178
- 子字符串，搜索，177-178
### 超级表单
- 创建，267-269
- 超全局变量，163
### SuperHTML 对象
- 类，构建，285-286
- Switch Dice 程序，72-75
- switch 结构，74-75
- 系统范围变量，配置，446-447

## T
### 表
- agent，创建，401-403
- agent_specialty，418-419
- 合并，411
- CREATE TABLE 语句，338
- 创建，333-334
- CSS，309
- 数据规范化，构建，400-403
- DESCRIBE 命令，338-339
- 删除，342
- 编辑，346
- Edit Table 模块，429
- 导出，346-350
- 格式化，264-267, 292-293
### HTML
- 从查询构建，449-450
- 编辑 SQL 表，450-454
- 从中检索数据，366-378
- INSERT 命令，339-340
- 连接，411
- 链接，419-420
- 修改，345-350
- 操作，构建，409-411
- 脚本，编写，341-342
- 专业，417-418
- SQL，编辑，450-454
- 二维数组，从中格式化，291-292
- 查看，424-425
### 标记
- 添加，259-261, 288-290
- XML，313. 另见 XML
### 测试
- 编程，134
- 服务器，8
### 文本。另见 单词
- 添加，259-261, 287
- 字段，确定长度，337
- 格式化，222-226
- 查看，12-16
### 文本框
- 添加，268-269
- 数据，在其中存储，129
- This Old Man 程序，数组，118-121
- ThreePlusFive.php 程序，31-32
- Tip of the Day，创建，19-20
- 标题属性，258-259
### 工具
- Cookie，131
- 数据库。另见 数据库
### 跟踪。另见 Cookie
- 计数器，131
- 会话变量，162
- 转换字符，179
- 修剪字符串，177
### 故障排除
- 年龄，394-395
- 调试，162
- 显示错误，16
- 数据不一致问题，393-394
- 列出的字段，394
- 操作信息，394
- 分号，27
### 二维数组
- 关联，169-173
- 表，从中格式化，291-292
### 类型
- 数据，MySQL，336
- 字段，选择，458-459
- 循环，114
- 关系，398-399

## u
- UNIX 命令，219
- unset() 函数，134
- Update Record 模块，429
- updateRecord.php 程序，441-443
### UPDATE 语句
- 更新记录，425-426, 461-462

## V
### 值
- ASCII，179
- 字符，启动，193
- 计数，145-146
- CSV，347
- 浮点数，60
- 函数，参数和，84-90
- 多个，应用，69-72
- 名称，157
- 数值，赋值，33
- 属性，getter 方法，279-280
- 返回，chorus() 函数，88-89
- 标量，226
- 字符串，修改，173-179
### 变量
- 赋值，25-26
- 打印，26-28
- VARCHAR 字段，337
- 变量，21
- $myCounter，113
- $sizeType，49
- $userName，26
- $verse，30
- 代码，生成，376-377
- 配置，446-447
- 自定义，28-29
- 生成，386
- 命名，25
- 数值，应用，31
- 作用域，管理，90-93
- 脚本，应用，23
### 哨兵
- 初始化，113
- 修改，105-106
### 会话
- 存储数据，130-134
- 跟踪，162
- 字符串，创建，25
### 值
- 赋值，25-26
- 打印，26-28
- verse() 函数，89-90
### 查看
- addRecord.php 程序，444
- 数组，循环，117
- CMSs，300-301
- 代码，24, 305-306
- 封装，87-88
- XML，317
- 内容块，310-311
- CSS，307-309
- deleteRecord.php 程序，443-444
- editRecord.php 程序，440-441
- editTable.php 程序，439-440
- 文件，11, 208-209
- 表单结果，270-271
- 标头，306-307
- 列表，229-234
- 日志，250-251
- 主屏幕，422-423
- 菜单，309-310
- processAdd.php 程序，444-446
- 查询，423
- 记录，378-381
- 结果，204-205
- 作用域演示，91-93
- 段，371-374
- spyMaster.php 程序，433
- 表，424-425
- 文本，12-16
- updateRecord.php 程序，441-443
- View Query 模块，429
- viewQuery.php 程序，436-439
### 视图
- 构建，407-415
- 连接，存储，414-415

## W
### 网页
- 底部，构建，288
- 构建，256-257
- CMSs。另见 CMSs
- hello.html，13
- PHP，添加，11
- 顶部，构建，287-288
- XML。另见 XML
- Web 服务器，6
- 编程，3-4
- 行为良好的循环，构建，113-114
- WHERE 子句，353
- 添加，412-413
- 连接，412
- while 循环，应用，110-113
- while.php 程序，110-111
- Windows 扩展，17-18
- wordFind.html 页面，179
- WordPress，301-302
### 单词
- 添加，189-195
- CSS，211
- parseList() 函数，185-186
- 单词搜索程序，151-153, 179-200
### 编写
- buildButton() 函数，377-378
- 到文件，209
- 歌词，121
- 非库代码，432-446
- 脚本，构建表，341-342
- 测试，238

## X
- XAMPP，7-8, 332
- XCMSs (XML 内容管理系统)，323-325
- XML 内容管理系统。另见 XCMSs
- XMLDemo 程序，315
### XML (可扩展标记语言)
- 应用，312
- CMSs。另见 CMSs
- 代码，查看，317
- 复杂代码，操作，319-323
- foreach 循环，319
- main.xml 文件，313
- 菜单，314
- 节点，访问，318-319
- 概述，311-312
- 解析器，314-317
- 规则，312-313
- SAX，315-317. 另见 SAX
- XCMSs，323-325





## 许可协议/有限担保声明

打开本书中密封光盘容器即表示您同意以下条款和条件。如果在阅读以下许可协议和有限担保声明后，您不同意所载条款和条件，请将未使用的图书及未拆封的光盘退回购买地点以获取退款。

### 许可：

随附软件由软件光盘上标明的版权持有人版权所有。您获许可将软件复制到一台计算机上供单一用户使用，并复制到一张备份光盘。未经版权持有人书面许可，您不得复制、制作副本、分发副本，或整体或部分出租、出借该软件。您只能将随附光盘连同本许可一起转让，且前提是您销毁软件的所有其他副本，并且受让人同意本许可的条款。您不得对软件进行反编译、反汇编或逆向工程。

### 有限担保声明：

随附光盘由 Course Technology 担保，自最终用户购买图书/光盘组合之日起六十（60）天内，材料和工艺无物理缺陷。在有限担保的六十日期限内，Course Technology 在收到有缺陷的光盘后将提供替换光盘。

### 责任限制：

违反本有限担保的唯一补救措施完全包括更换有缺陷的光盘。在任何情况下，Course Technology 或作者均不承担任何其他损害赔偿责任，包括数据丢失或损坏、硬件或操作系统功能特性的变更、与其他软件的有害交互，或可能产生的任何其他特殊、偶然或后果性损害，即使 Course Technology 和/或作者此前已获悉此类损害的可能性。

### 担保免责声明：

Course Technology 和作者特此明确否认任何和所有其他担保，无论是明示还是默示，包括适销性担保、特定任务或目的适用性担保，或无错误担保。某些州不允许排除默示担保或限制偶然或后果性损害，因此这些限制可能不适用于您。

### 其他：

本协议受马萨诸塞州法律管辖，不考虑法律冲突原则。特此明确否认《联合国国际货物销售合同公约》。本协议构成您与 Course Technology 关于软件使用的完整协议。

## HP 6/M 编程

COURSE TECHNOLOGY
Course Learning
Professional • Reference

1-59863-798-3 Portion © 2006 Course Learning Course...

## 无需经验

## 学习 PHP 6 和 MySQL 编程

如果您是 PHP 6 和 MySQL 编程的新手，并正在寻找扎实的入门指南，那么这本书就是为您而写。由计算机科学教师开发，面向绝对初学者™系列图书通过简单的游戏创作来教授编程原理。您将获得更实际编程应用所需的技能，并学习如何将这些技能应用于现实场景。完成教程所需的一切都在随书光盘中——无需购买软件，您可以立即开始。读完本书后，您将能够将所学的基本原理应用到接下来要学习的下一种编程语言中。

![](img/0491b556bd59d854a92ff3f00714cc3a_515_0.png)

通过本书，您将学会：

- 使用条件和函数控制代码
- 使用 XML 和内容管理系统
- 使用 MySQL 创建数据库
- 在 PHP 中连接数据库
- 构建三层数据应用程序

![](img/0491b556bd59d854a92ff3f00714cc3a_515_1.png)

## CD 上有什么？

- XAMPP，一个包含以下内容的安装程序：
  - PHP
  - MySQL
  - Apache
  - phpMyAdmin
- 适用于 Windows 的 Emacs、dia 和 GIMP
- IrfanView
- 书中的源代码和项目
- 有用的在线链接

Andy Harris 开始其教学生涯时是一名高中特殊教育教师。在此期间，他自学了足够的计算机编程知识，以便教授自己的计算机科学课程。此后，他在 20 世纪 80 年代末期曾在大学层面兼职教授计算机科学、数据库管理和 Web 编程。自 1995 年起，他一直是

COURSE TECHNOLOGY CENGAGE Learning Professional • Technical • Reference courseptr.com 用户级别：初学者 类别：编程 US $34.99 / CAN $39.99

PHP 6/MySQL 绝对初学者编程（含光盘）978-1-59863-798-4 二手

