

## 致谢

Michael Thurston、Evan Burchard、Tim Wright、Siddharth Ram 和 Kim Wimpsett，感谢他们提供建议以及详细、深入的反馈，并发现我们永远不会注意到的问题。多亏了你们，我们才能看清森林而非树木，最终结果也因此变得更好。感谢你们投入的所有时间和精力。我们知道这并非毫无代价，这也带来了不小的挑战。

最后，我们要感谢整个 HTML5 社区分享知识，也感谢你，读者，在这样一个令人兴奋的时代中充当开拓者。我们希望你通过本书对这些技术的享受，能与我们创作本书时一样愉快。

## 关于作者

Chuck Hudson 自 20 世纪 90 年代起便从事 Web 和移动领域的开发。作为一名成功的企业家，他利用技术解决商业问题的热情，使他为多家公司提供 Web 技术咨询，并在会议上发表演讲。Hudson 始终是一名在训练中的极客，也是一名认证的 PHP 程序员、PayPal 开发者，以及在波士顿和亚特兰大地区教授 Web 编程、移动技术和创业的教师。2008 年，他凭借首个 iOS 移动 Web 和原生应用获得了 eBay 星级开发者奖。

Tom Leadbetter 是来自英国利物浦的 Web 设计师和开发者。自 2005 年以来，他一直为各种组织和客户从事 Web 行业工作，并自 2009 年初开始接触 HTML5。他在 HTML5Doctor.com 上撰写相关博客。

此页故意留空

## HTML5 中的新结构元素

**HTML5** 不仅仅是关于使用 JavaScript API 进行交互式巫术和视频酷炫效果。有 20 多个新元素可用于编写 Web 页面，通过添加语义来提供更具可访问性、可重用性的内容。在后续章节中，你将了解新的 HTML5 表单控件和多媒体元素。在本章中，你将了解新的结构元素 header、hgroup、nav、footer、article、section 和 aside，重点介绍如何、为何以及何时使用这些新元素，无论是单独使用还是组合使用。本质上，你将使用新元素构建一个基本的网站模板，如图 1.1 所示。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_31_0.png)

图 1.1 使用新 HTML5 元素的基本页面结构

## 初学者配方：构建 HTML5 入门文档

你即将进入 HTML5，所以让我们来到 HTML 文档的顶部。尽管本紧邻部分的内容不包含新元素，但编写它们有新的方式，因此在开始进入 body 之前最好先了解这一点。

### doctype

这看起来熟悉吗？

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

doctype 应该是 HTML 文档的第一行。称为文档类型定义（DTD），doctype 是 Web 标准的要求，它告诉浏览器如何处理文档，这就是为什么它必须是 HTML 文档中的第一件事。如果你没有使用 doctype，或者在 doctype 之前放置了任何其他代码，那么浏览器将进入怪异模式，你编写的代码在某些浏览器中可能无法正常工作。

你不太可能想要记住之前的 doctype。为什么要使用 doctype？它既糟糕又笨拙。在 HTML5 中，你现在有一个简洁、易于记忆的 doctype：

```
<!DOCTYPE html>
```

老实说，就这些。这就是你需要告诉浏览器你处于标准模式的全部内容。如果浏览器不实现 HTML5，页面仍然可以工作。如果你使用了 <!doctype html>，它也不会触发怪异模式。选择这个 doctype 是为了确保它始终可以在浏览器中工作，无论语言的最新版本是什么。

> 注意
> 如果你访问 http://infomesh.net/html/history/early/，可以看到最早的 HTML 文档，日期为 1990 年 11 月 13 日。标记非常简单，其简洁性让我们想起了 HTML5 doctype。事实上，如果你将新 doctype 添加到该页面，它也能通过验证！

### 字符编码

你在 head 内需要的第一行是字符集声明，它告诉浏览器如何解释文件；在这里，你希望发送一个 HTML 文档。

在 HTML 4 中，它是这样的：

```
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
```

但就像 doctype 一样，在 HTML5 中现在简单得多：

```
<meta charset="utf-8" />
```

很简单！记住，你的页面需要这个和 doctype。

### JavaScript 和 CSS 链接

我们也可以快速浏览这个小节。HTML5 帮助你减少页面上的大量标记，你可以简化对 JavaScript（和其他客户端脚本文件）和 CSS 的调用。在 HTML5 中，script 和 link 元素需要 type 属性，如下所示：

```
<script type="text/javascript" src="my-javascript-file.js"></script>
<link rel="stylesheet" type="text/css" href="my-css-file.css" />
```

但在 HTML5 中，这些行现在是这样的：

```
<script src="my-javascript-file.js"></script>
<link rel="stylesheet" href="my-css-file.css" />
```

你可能想知道为什么现在可以这样做。嗯，HTML5 的意图之一是在编码时使事情更合理。因此，如果你链接到一个脚本，浏览器会假设它是 JavaScript 文件，如果你使用 rel=stylesheet，那只能意味着你正在链接到 CSS 文件。别担心，不使用 type 属性在旧浏览器中也不会造成任何问题。

### 语法编写风格

在 HTML5 中，使用之前的代码示例，你可以以略有不同的方式编写页面。

你可以使用大写编写：

```
<SCRIPT SRC="MY-JAVASCRIPT-FILE"></SCRIPT>
```

你可以不使用引号编写：

```
<script src=my-javascript-file></script>
```

你可以省略闭合斜杠：

```
<link rel="stylesheet" type="text/css" href="my-css-file.css" >
```

或者你可以组合使用！

```
<link rel="stylesheet" type="text/css" href="my-css-file.css" />
```

这些都可以使用；但是，强烈建议你选择一种风格并坚持使用。这不仅对你自己有用，也对其他可能在某个时候需要使用你代码的开发者有用。语法风格将保持一致。我们来自 XHTML 背景，因此我们将关闭所有标签，使用小写，并在属性周围使用引号。

## 清单 1.1 一个简单的 HTML5 入门页面

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<title>page title</title>
<script src="my-javascript-file.js"></script>
<link rel="stylesheet" href="my-css-file.css" />
</head>
<body>
<!-- new HTML5 elements are going to go here : -->
</body>
```

就是这样！将页面保存为 .htm（或 .html）文件，现在你可以开始用精彩内容填充页面了。

> 提示
> 验证是检查事物可能出错原因的非常有用的工具，也是开发过程中一个很棒的步骤。但是，由于 HTML5 仍在发展中，没有官方验证服务。W3C 验证器 http://validator.w3.org/ 将检查 HTML5 符合性，但警告这是一个实验性功能。另一个可用于测试页面的验证器是 http://html5.validator.nu。在两个验证器中测试你的页面是值得的。

## 所有新元素来自何处？

新的结构元素旨在告诉浏览器页面具有什么结构，并为内容赋予语义含义，但它们的名称来自哪里？

2005 年，Google 分析了超过 10 亿个网页，以了解开发者和 Web 作者使用了哪些类名（http://code.google.com/webstats）。这使得主 HTML5 规范编辑 Ian Hickson（“Hixie”）开始思考这些新元素。尽管这是五年前的事，在互联网时间里算是相当久远，但它认识到网站上哪些内容很重要且被重复使用。

以下是当时使用最多的 20 个类名：

- footer menu Title
- Small Nav Content
- Header Nav Copyright
- Button Main Search
- Mono normal Date Smalltext
- Body style Top
- White link

