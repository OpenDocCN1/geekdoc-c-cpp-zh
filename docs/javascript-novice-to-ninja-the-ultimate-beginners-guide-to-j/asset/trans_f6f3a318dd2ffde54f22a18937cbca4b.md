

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

