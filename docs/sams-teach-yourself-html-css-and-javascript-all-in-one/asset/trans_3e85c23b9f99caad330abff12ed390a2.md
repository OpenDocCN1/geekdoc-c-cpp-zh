

## 应对不诚实的浏览器

如果你尝试过清单21.1中的浏览器信息脚本，且使用的是某些版本的Internet Explorer，你可能会感到惊讶。图21.2展示了Internet Explorer 6.0如何显示该脚本。

这个显示有几个意想不到的地方。首先，navigator.language属性被列为undefined。这并不令人意外，因为Internet Explorer不支持该属性。

更重要的是，你会注意到“Mozilla”一词出现在代号和用户代理字段中。完整的用户代理字符串如下：

```
Mozilla/4.0 (compatible; MSIE 6.0; Windows 98)
```

图21.2 Internet Explorer 6显示浏览器信息脚本的方式。

![](img/dc3540d1870e97001a88e6a215b15714_450_0.png)

信不信由你，微软这样做是有充分理由的。在浏览器大战的高峰期，大约是Netscape 3.0和IE 3.0推出的时候，出现“仅限Netscape”页面的情况越来越常见。一些使用框架和JavaScript等功能的网站管理员，将他们的服务器设置为拒绝用户代理字符串中不包含Mozilla的浏览器。问题在于，这些功能中的大多数也受到Internet Explorer的支持。

微软在IE 4.0中解决了这个问题，使IE的用户代理读取Mozilla，并在括号中加入compatible一词。这允许IE用户查看那些页面，但仍然包含足够的细节来告诉Web服务器正在使用哪种浏览器。

你可能已经注意到Internet Explorer 6.0用户代理字符串的另一个问题：读取Mozilla/4.0的部分。IE不仅声称自己是Netscape，还伪装成4.0版本。为什么？

事实证明，这是微软在浏览器大战中保持领先的又一努力，尽管这个努力不太合理。因为编写不良的脚本专门检查Mozilla/4以用于动态HTML页面，微软担心其5.0版本将无法运行这些页面。因为现在更改只会造成更多混乱，这一传统延续到了IE 6.0。

虽然这些是浏览器大战史册中的两个有趣插曲，但这一切对你意味着什么？嗯，当你的脚本试图区分IE和Netscape以及不同版本时，你需要小心。你需要检查特定的组合，而不仅仅是检查navigator.appVersion值。幸运的是，有一种更好的方法来处理这个问题，你将在下一节中了解。

## 跨浏览器脚本

如果关于检测不同浏览器版本的所有细节似乎令人困惑，这里有个好消息——在大多数情况下，你可以编写跨浏览器脚本，而根本不需要引用navigator对象。这不仅更容易，而且更好，因为浏览器检测代码常常被新浏览器版本搞混，并且每次发布新浏览器时都需要更新。

## 特性检测

检查浏览器版本有时被称为浏览器检测。处理多个浏览器的更好方法称为特性检测。在特性检测中，你不是检查特定的浏览器，而是检查特定的功能。例如，假设你的脚本需要使用document.getElementById()函数。你可以用一个if语句开始脚本，该语句检查此函数的存在：

```
if (document.getElementById) {
    // do stuff
}
```

如果getElementById函数存在，括号之间的代码块将被执行。另一种常见的特性检测用法是在将使用某个功能的函数开头：

```
function changeText() {
  if (!document.getElementById) return;
  // the rest of the function executes if the feature is supported
}
```

你不需要在使用之前检查_每个_功能——例如，在大多数情况下，验证window对象是否存在没有多大意义。你还可以假设一个功能的存在意味着其他功能也受支持：如果getElementById()受支持，那么其余W3C DOM函数很可能也受支持。

**注意**
特性检测在使用第三方库时也很有用，如第22章所述。你可以检查库中对象或函数的存在，以验证库文件在脚本使用其功能之前已被加载。

**提示**
Peter-Paul Koch的QuirksMode，http://www.quirksmode.org，是你在查找特定浏览器错误信息时的一个良好起点。

特性检测是保持JavaScript不干扰的一种非常可靠的方法——如果浏览器支持该功能，它就能工作，如果浏览器不支持，你的脚本就会不干涉。它也比试图跟踪数百种不同的浏览器版本及其支持内容要容易得多。

## 应对浏览器怪癖

那么，如果特性检测比浏览器检测更好，为什么你还需要知道navigator对象呢？还有一种情况它很有用，尽管如果你运气好，你不会发现自己处于那种情况。

当你开发复杂脚本并在多个浏览器中测试时，你可能会遇到这样的情况：你完全标准的代码在一个浏览器中按预期工作，但在另一个浏览器中无法工作。假设你已经排除了脚本本身的问题，那么你很可能遇到了浏览器错误，或者至少是浏览器之间功能差异。以下是针对这种情况的一些提示：

- 仔细检查自己的代码中是否有错误。
- 在Web上搜索，看看是否有其他人遇到了同样的问题，你或许可以绕过这个错误。
- 如果问题是某个浏览器缺少某个功能，使用特性检测来检查该功能。
- 当其他方法都失败时，使用navigator对象来检测特定的浏览器，并替换一些在该浏览器中可用的代码。这应该是你的最后手段。

## 支持非JavaScript浏览器

你网站的一些访问者将使用根本不支持JavaScript的浏览器。这些不仅仅是少数使用古老浏览器的落后者——实际上，不支持JavaScript的浏览器比你想象的要多：

- 大多数现代浏览器，例如Internet Explorer、Firefox和Chrome，都包含关闭JavaScript的选项，一些用户确实会关闭。更常见的是，浏览器可能由其ISP或雇主设置为默认关闭JavaScript，通常是出于增加安全性的错误尝试。
- 有些公司防火墙和个人防病毒软件会阻止JavaScript。
- 有些广告拦截软件会错误地阻止脚本工作，即使它们与广告无关。
- 越来越多的手机现在配备了网页浏览器，而其中大多数支持很少或根本不支持JavaScript。
- 有些视力障碍用户使用特殊用途的浏览器或纯文本浏览器，这些浏览器可能不支持JavaScript。

由此可见，假设所有访问者都支持JavaScript是愚蠢的。以下部分将讨论两种你可以使用的技术，以确保这些用户仍然可以使用网站。

### 使用<noscript>标签

对非JavaScript浏览器友好的一种方法是使用<noscript>标签。大多数现代浏览器都支持该标签，它会向非JavaScript浏览器显示一条消息。支持JavaScript的浏览器会忽略<noscript>标签之间的文本，而其他浏览器则会显示它。以下是一个简单示例：

```html
<noscript>
This page requires JavaScript. You can either switch to a browser
that supports JavaScript, turn your browser's script support on,
or switch to the <a href="nojs.html">Non-JavaScript</a> version of
this page.
</noscript>
```

虽然这有效，但问题是<noscript>并非所有支持JavaScript的浏览器都一致支持。一种避免<noscript>的替代方法是将支持JavaScript的用户发送到另一个页面。这可以通过一条JavaScript语句来完成：

> **注意**
> 搜索引擎是另一种会频繁访问你网站的“浏览器”，它们通常不关注JavaScript。如果你希望搜索引擎完全索引你的网站，避免将JavaScript设置为浏览网站的必要条件至关重要。

