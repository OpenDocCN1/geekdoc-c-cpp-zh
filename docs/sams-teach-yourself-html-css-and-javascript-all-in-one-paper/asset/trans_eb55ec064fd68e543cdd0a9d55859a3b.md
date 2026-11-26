

**注意**
HTML 中始终使用正斜杠 (/) 来分隔目录。不要使用反斜杠 (\)（通常用于 Windows）来分隔目录。请记住，Web 上的一切都在向前发展，因此请使用正斜杠。

无论您如何在自己的 Web 服务器上组织文档，都可以使用相对地址，相对地址仅包含足够从一个页面查找到另一个页面的信息。

相对地址描述的是从一个网页到另一个网页的路径，而不是完整的（或绝对的）Internet 地址。

如果您还记得第 1 章，Web 服务器的文档根目录是指定为 Web 内容顶级目录的目录。在 Web 地址中，该文档根目录由正斜杠 (/) 表示。后续的所有目录级别都由相同类型的正斜杠分隔。例如：

```
/directory/subdirectory/subdirectory/
```

假设您正在文档根目录中创建一个名为 zoo.html 的页面，并希望在 elephants 子目录中包含指向名为 african.html 和 asian.html 的页面的链接。链接将如下所示：

```
<a href="elephants/african.html">Learn about African elephants.</a>
<a href="/elephants/asian.html">Learn about Asian elephants.</a>
```

这些特定地址实际上被称为相对根地址，因为它们是缺少完整域名的相对地址，但它们特别相对于由正斜杠指定的文档根目录。

使用常规相对地址，可以跳过初始正斜杠。这种地址允许链接相对于它们所在的目录——可能是文档根目录，也可能是文档根目录下一级或多级的另一个目录：

```
<a href="elephants/african.html">Learn about African elephants.</a>
<a href="elephants/asian.html">Learn about Asian elephants.</a>
```

您在 elephants 子目录中的 african.html 和 asian.html 文档可以通过以下任一方式链接回主 zoo.html 页面：

```
<a href="http://www.yourdomain.com/zoo.html">Return to the zoo.</a>
<a href="/zoo.html">Return to the zoo.</a>
<a href="../zoo.html">Return to the zoo.</a>
```

第一个链接是绝对链接。使用绝对链接，链接应该去往哪里绝对不会有疑问，因为提供了完整的 URL——包含域名。

第二个链接是相对根链接。它相对于您当前正在浏览的域，因此不需要协议类型（例如 http:// ）和域名（例如 www.yourdomain.com），但提供了初始正斜杠以显示地址从文档根目录开始。

在第三个链接中，双点 (..) 是一个特殊命令，指示包含当前文件夹的文件夹——换句话说，即父文件夹。每当您看到双点时，只需在目录结构中告诉自己“上升一级”。

如果您在整个 Web 页面中始终如一地使用相对寻址，则可以将页面移动到另一个文件夹、磁盘驱动器或 Web 服务器，而无需更改链接。

如果需要，相对地址可以跨越相当复杂的目录结构。第 27 章“组织和管理网站”提供了关于组织和链接大量网页的更详细建议。

**提示**

关于相对寻址（elephants/africa.html）与绝对寻址（http://www.take2thezoo.com/elephants/africa.html）的一般规则是：链接到存储在一起的文件（例如同一网站的所有文件）时应使用相对寻址。当链接到其他位置的文件（另一台计算机、另一个磁盘驱动器，或更常见的是 Internet 上的另一个网站）时，应使用绝对寻址。

希望到现在，您在学习章节的过程中已经创建了一两个自己的页面。按照以下步骤添加更多页面并将它们链接在一起：

- 1. 使用主页作为主入口和中心枢纽，所有其他页面都连接到它。如果您创建了关于自己或自己业务的页面，请使用该页面作为主页。您也可以现在为此目的创建一个新页面。
- 2. 在主页上，放置指向您创建的其他 HTML 文件（或您计划很快创建的 HTML 文件的占位符）的链接列表。确保每个链接中的文件名拼写（包括任何大写）完全正确。
- 3. 在除主页之外的每个页面上，在底部（或顶部）包含指向主页的链接。这样可以简单轻松地在网站上导航。
- 4. 您可能还希望在主页或单独的链接页面上包含指向相关或有趣网站的链接列表。人们通常会在自己的主页上包含朋友个人页面的列表。但是，企业应小心不要过快地将潜在客户引导到其他网站——无法保证他们会记住为您自己的页面之间的链接使用相对寻址，并为指向其他网站的链接使用绝对寻址。

## 亲自实践
### 创建简单的网站架构

## 使用锚点在页面内链接

<a> 标签——负责 Web 上超链接的标签——其名称源自单词“anchor”，意味着链接充当网页中某个位置的指示。在本书迄今所示的示例中，您已学习如何使用 <a> 标签链接到其他位置，但这仅是其用途的一半。让我们开始使用链接到同一页面内内容的锚点链接。

### 使用锚点标识页面中的位置

<a> 标签可用于将页面上的某个位置标记为锚点，从而使您能够创建指向该精确位置的链接。第 7.1 清单将在本章稍后部分介绍，演示了指向页面内锚点的链接。要了解此类链接的制作方法，让我们快速抢先看一下清单中的第一个 <a> 标签：

```
<a id="top"></a>
```

<a> 标签通常使用 href 属性来指定超链接目标。<a href> 是您单击的内容，<a id> 是您单击后所去的位置。在此示例中，<a> 标签仍在指定目标，但未创建实际链接。相反，<a> 标签为标签出现的页面上的特定点命名。必须包含 </a> 标签，并且必须为 id 属性分配唯一名称，但 <a> 和 </a> 之间不需要文本。

**注释**
与使用 id 不同，旧版 HTML 使用 name。较新版本的 HTML 和 XHTML 已废弃 name 属性，改用 id。

### 链接到锚点位置

第 7.1 清单显示了一个在单个页面中放置了各种锚点的站点。查看第 7.1 清单中的最后一个 <a> 标签以查看示例：

```
<a href="#top">Return to Index.</a>
```

# 符号表示单词 top 指的是当前文档中的命名锚点，而不是单独的页面。当用户单击 Return to Index 时，Web 浏览器将显示从 <a id="top"> 标签开始的页面部分。

### 清单 7.1 使用带有 id 属性的 <a> 标签设置锚点

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Alphabetical Shakespeare</title>
</head>
<body>
<h1><a id="top"></a>First Lines of Shakespearean Sonnets</h1>
<p>Don't you just hate when you go a-courting, and you're down
on one knee about to rattle off a totally romantic Shakespearean
sonnet, and zap! You space it. <em>Um... Well, it was, uh... I think it
started with a B... </em></p>
<p>Well, apparent thou no longer the dark. Simply refer to this page,
click on the first letter of the sonnet you want, and get an instant
reminder of the first line to get you started. <em>Beshrew that
heart that makes my heart to groan for!</em></p>
<h2 style="text-align:center">Alphabetical Index</h2>
<h3 style="text-align:center">
<a href="#A">A</a> <a href="#B">B</a> <a href="#C">C</a> <a href="#D">D</a> /
<a href="#E">E</a> <a href="#F">F</a> <a href="#G">G</a> <a href="#H">H</a> /
<a href="#I">I</a> <a href="#J">J</a> <a href="#K">K</a> <a href="#L">L</a> /
<a href="#M">M</a> <a href="#N">N</a> <a href="#O">O</a> <a href="#P">P</a> /
<a href="#Q">Q</a> <a href="#R">R</a> <a href="#S">S</a> <a href="#T">T</a> /
<a href="#U">U</a> <a href="#V">V</a> <a href="#W">W</a> <a href="#X">X</a> /
<a href="#Y">Y</a> <a href="#Z">Z</a>
</h3>
<hr />
<h3><a id="A"></a>A</h3>
<li>A woman's face with nature's own hand painted,</li>
<li>Accuse me thus, that I have scanted all, </li>
<li>Against my love shall be as I am now,</li>
<li>Against that time (if ever that time come)</li>
<li>Ah wherefore with infection should he live, </li>
<li>Alack what poverty my muse brings forth, </li>
<li>Alas 'tis true, I have gone here and there, </li>
<li>As a decrepit father takes delight, </li>
<li>As an unperfect actor on the stage, </li>
<li>As fast as thou shalt wane, so fast thou grow'st, </li>
</ul>
<p><a href="#top">Return to Index.</a></p>
</body>
</html>
```

> **注释**
> 在第 7.1 清单的末尾，您会看到一行写着：
> `<!-- continue with the alphabet -->`
> 此文本（HTML 注释）将出现在您的源代码中，但不会由浏览器显示。您可以在第 27 章中了解更多有关注释代码的信息。

> **注意**
> 在 <a> 标签中通过 id 属性指定的锚点名称必须以字母数字字符开头。因此，如果您只想为锚点编号 ID，请确保以文本（如 photo1、photo2 等）开头，而不是仅使用 1、2 等。纯数字锚点 ID 在浏览器中可用，但它们不符合有效 XHTML 代码。

