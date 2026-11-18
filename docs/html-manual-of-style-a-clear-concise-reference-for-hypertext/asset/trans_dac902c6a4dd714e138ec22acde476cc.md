

### 示例 2.20：提供表格对齐和间距（续）

```
<thead>
<tr>
<th/><th>lunch</th> <th>dinner</th>
</tr>
</thead>
<tr>
<th>kitchen</th> <td>23</td> <td>30</td>
</tr>
<tr>
<th>dining room</th> <td>31</td> <td>45</td>
</tr>
</table>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_92_0.png)

图 2.20：对齐和间距良好的表格

表格中的数值数据右对齐时看起来更好。这条 CSS 语句

```
thead th { text-align: right; }
```

为 thead 元素中的表格头单元格指定右对齐。紧随其后的语句为用作行标签的 th 元素指定左对齐。th 和 td 元素的 padding 属性被赋值为 3px 6px，这是一种简写方式，表示上下内边距为 3 像素，左右内边距为 6 像素。图 2.20 所示的表格在表格单元格中有额外的内边距，因为 width 属性为表格设置了可用空间 80% 的最小宽度，导致单元格水平拉伸。

要制作更花哨的表格，Web 开发者使用 rowspan 和 colspan 属性。示例 2.21 说明了这些技术。

### 示例 2.21：带有跨行和跨列的表格

```
<!DOCTYPE html>
<html>
<head>
<title>Example 2.21</title>
<style type="text/css">
body { padding: 36px; }
th, td { padding: 3px 6px; }
th { text-align: left; }
td { text-align: right; }
caption { font-style: italic; }
</style>
</head>
<body>
<table border="2">
<caption align="bottom">The Inner Planets</caption>
<tr>
<th rowspan="2"></th>
<th colspan="2">Distance from sun</th>
<th rowspan="2">Year<br>/Length</th>
<th rowspan="2">Day<br>/Length</th>
</tr>
<tr>
<th>Kilometers</th><th>AUs</th>
</tr>
<tr>
<th>Mercury</th>
<td>57,900,000</td><td>.38</td><td>88 days</td><td>59 days</td>
</tr>
<tr>
<th>Venus</th>
<td>108,200,000</td><td>.72</td><td>225 days</td><td>243 days</td>
</tr>
<tr>
<th>Earth</th>
<td>149,600,000</td><td>1.0</td><td>365 days</td><td>24 hrs</td>
</tr>
<tr>
<th>Mars</th>
<td>227,900,000</td><td>1.5</td><td>687 days</td><td>24.6 hrs</td>
</table>
</body>
</html>
```

图 2.21 显示了示例 2.21 中的代码在浏览器中的效果。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_94_0.png)

图 2.21：带有跨行和跨列的表格

不用说，Web 开发者在使用 rowspan 和 colspan 属性时必须小心，以免最终得到一个行或列中单元格数量错误的表格。这通常会产生不可预测的结果。表格曾是 Web 设计师的最佳助手，但最近因其复杂性导致机器人和编辑软件难以理解，已不再受青睐。当表格手动编码时，作者通常知道单元格中会填入什么样的内容。然而，当表格由从数据库提取内容的服务器端脚本生成时，给定行或单元格中会填入什么内容（如果有的话）就不那么确定了。因此，需要格外小心来处理空数据值和边界情况。

## 链接和锚点

链接是 Web 的命脉，而超文本是标记语言的名称。话虽如此，“link”是一个奇怪的词。它既是名词也是动词，且用法比较宽松。一个链接怎么可能是“超”的呢？HTML 中有两个元素，即锚元素和区域元素，当与 href（超文本引用）属性一起使用时，会创建超链接。第三个元素是 link 元素（<link/>），在使用某些属性时也可以创建超链接。它是文档头部元素，为 Web 作者提供将当前文档链接到 Web 上其他资源的方式。link 元素在第 5 章“页面头部信息”部分中进一步讨论。

在 HTML5 中，锚元素 <a></a> 允许包含任何其他内容和标记，包括嵌套的块级元素。但是，它不应包含任何响应鼠标单击或手指轻触的标记。在实践中，很少编写跨越多个块级元素（如段落和列表）的链接。这种结构对于搜索机器人来说，可能比将单独的段落和列表项分别链接到同一个 URL 更难以理解。如果链接跨越多个元素，也更难以保持链接样式的一致性。

自 1993 年第一款图形 Web 浏览器推出以来，浏览器的默认格式化行为是给锚元素的文本内容加下划线并将其设为蓝色（链接的图片会有蓝色边框）。最早的浏览器增强功能之一，就是赋予 Web 作者和浏览器用户更改链接样式和颜色的能力。链接的独特外观是网站设计师的重要品牌工具，而链接文本项的一致外观则是导航的重要辅助手段。

区域元素 <area/> 是一个无内容、自闭合元素，不影响网页的渲染。它用于指定图像的一个子区域超链接到 Web 资源。区域元素必须始终是 map 元素的子元素，而 map 元素可以由页面其他位置的图像元素引用。与锚元素类似，当区域元素与 href 属性一起使用且其值为有效 URL 时，它会变成超链接。

- 3. 实际上，任何 HTML 元素都可以创建超链接，只要该元素具有事件处理程序属性来检测适当的用户操作，并能执行指令将文档位置设置为新 URL。

与锚元素不同，浏览器不会指示图像中链接的子区域。map 和 area 元素在“内联图像”部分中解释。

## 统一资源定位符

URL 格式允许寻址 Internet 上的几乎任何资源，无论该资源是 Web 服务器上的 HTML 文件还是其他 Internet 资源（例如 FTP 服务器上的文件）。URL 有几个部分，并非所有部分都是 URL 有效所必需的。按出现顺序，它们分别指定以下内容：

- 1 用于访问资源的协议方法
- 2 如果资源需要身份验证，则为用户名
- 3 提供资源的服务器的主机名
- 4 服务器上使用的端口号
- 5 到资源的目录路径
- 6 资源的文件名
- 7 HTML 文档中元素的锚名称或 ID
- 8 要传递给资源的参数

各种分隔符分隔这些部分，如下所示：

```
protocol://username@hostname:port/path/filename#anchor?parameters
```

访问普通 Web 服务器上资源的方法是 http，即超文本传输协议的缩写。安全 Web 服务器使用 https 方法访问。其他协议方法访问 Web 以外的 Internet 服务。

file 协议方法用于访问本地计算机上的资源。在使用浏览器“文件”菜单中的“打开”命令时，这是隐含的协议。URL 中的用户名、主机名和端口部分不用于 file 协议。file 协议方法绝不应在远程 Web 服务器上的网页中使用。

mailto 协议方法指示浏览器在用户的电子邮件客户端中打开一条新消息。收件人的电子邮件地址紧跟在协议后面的冒号 (:) 之后。例如：

```
<a href="mailto:info@logocorp.com"
title="Request for information">Email Us</a>!
```

此外，还有一些特殊的浏览器协议方法。
将 http 或 https 替换为 view-source，会导致大多数浏览器显示 Web 资源的 HTML 源代码。javascript 协议后跟冒号后的有效 JavaScript 表达式，会导致浏览器执行该表达式。例如，在浏览器的位置窗口中键入以下内容并按 Enter：

```
javascript:document.write('<h1>Hello</h1>');
```

端口号是服务器版本的电话分机号。http 协议的默认端口是 80。大多数网站都可以通过该端口访问，因此很少需要输入。安全服务器使用不同的默认端口。

要链接到与当前文档位于同一目录中的另一个 HTML 文档，只需文件名。用户代理在将请求发送到 Web 服务器之前，会从当前文档的 URL 中填充缺失的信息。这称为相对 URL 寻址，也是在同一网站内的文档中编写超链接的首选方式。以下示例提供指向文件 spotdata.html 的链接：

```
Data has a cat named <a href="spotdata.html">Spot</a>.
```

相对寻址使网站具有可移植性。只要文件位于同一逻辑目录中，当集合移动到另一服务器或域时，就不需要更新任何相对链接。要链接到目标页面中的特定位置，请在文件名后跟随井号 (#) 和目标页面中对应该位置的 HTML 元素的 id：

```
<a href="spotdata.html#habits">Spots</a>
```

如果文件位于包含当前文件的目录的子目录中，则指向前一个文件的锚元素链接将这样写：

```
<a href="pets/spotdata.html">Spots</a>
```

双点 (../) 简写可用于编写指向当前文件父目录中资源的链接：

```
<a href="../officers/">List of Officers</a>
```

