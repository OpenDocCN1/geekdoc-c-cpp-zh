

```html
<title>7.1 Basic Use of the Video Element</title>
</head>
<body>
<video src="myvideo.mp4"></video>
<!--
<video src="myvideo.mp4" />
-->
</body>
</html>
```

简单，不是吗？在最基本的层面上，这就是你在 HTML5 中让视频元素工作所需的一切。遗憾的是，现实情况并非如此简单。但既然我们已经引起了你的兴趣，在开始使用视频之前，你需要了解一些问题。

## 浏览器和设备支持

表 7.1 列出了视频元素的浏览器兼容性。它假设的是撰写时的浏览器最新版本以及之后的每个版本。

表 7.1 视频元素支持

| Android | 2.1+ |
|---|---|
| Chrome | 10.0+ |
| Firefox | 3.6+ |
| Internet Explorer | 9.0+ |
| iOS Safari | 3.2+ |
| Opera | 10.6+ |
| Safari | 4.0+ |

一方面，当前浏览器对视频元素的支持非常好；但另一方面，Internet Explorer 6、7 和 8 版本不原生支持视频元素，且它们合计占有巨大的市场份额。本章后面，我们将展示如何为尚不支持视频元素的浏览器和设备提供回退内容。但在此之前，你需要先了解不同的视频类型和编解码器。

### HTML5 与视频编解码器

HTML5 视频已取得巨大成功，尤其是 YouTube 和 Vimeo 等大型视频网站开始创建 HTML5 视频内容。然而，HTML5 视频面临一个亟待克服的重大挑战：编解码器问题。

如果你曾经将视频上传到 YouTube，可能并未留意上传的文件格式，因为 YouTube 几乎接受任何视频文件格式并会为你转换视频。但在 HTML5 中，目前你需要考虑三种主要的编解码器和视频格式（参见表 7.2）。

在 HTML5 规范的早期，原本打算让所有浏览器都支持 Ogg Theora 编解码器（Ogg Theora 是视频编解码器；Ogg Vorbis 是音频编解码器）。然而，Apple 和 Nokia 对此有所顾虑，因此这些编解码器从规范中被移除，再也没有回归，且没有其他编解码器建议取而代之。

目前，Chrome 和 Firefox 在浏览器中原生支持 Ogg Theora。Safari 目前仅原生支持 H.264 编解码器。H.264 编解码器也在 Chrome 以及 iPhone、iPad 和 Android（2.3）设备上得到支持。

2010 年 5 月，Google 宣布开发另一种多媒体格式，即 webM（又称 VP8）项目。这是一种开源编解码器，并迅速得到了 Chrome、Firefox 和 Opera 浏览器的支持。

Internet Explorer 9 原生支持 H.264 编解码器，但仅通过单独安装的编解码器才支持 webM，这并不理想。

### 你为什么要关心编解码器？

编解码器问题将在一段时间内持续存在。最大的问题是 H.264 编解码器。H.264（又称 MPEG-4）要求产品的供应商和用户（如果你在自己的网站上托管视频，那就是你）支付专利许可费。2010 年 8 月，曾宣布用户使用 H.264 视频无需付费，但这一说法受到质疑，可以公平地说，关于该编解码器的许可问题并不十分明确。

然而，Ogg 和 webM 都是免版税的开源编解码器，被视为“开放网络”的格式。在 2011 年 1 月之前，Chrome 确实支持 H.264，但 2011 年 1 月，Google 将视频之战推向了新高度，并

| 编解码器 | Android | Chrome | Firefox | Internet Explorer | iOS Safari | Opera | Safari |
|---|---|---|---|---|---|---|---|
| H.264 | 2.3 | 13+ | - | 9+ | 4+ | - | 5+ |
| Ogg Theora | - | 13+ | 5+ | - | - | 11+ | - |
| webM | - | 13+ | 5+ | * | - | 11+ | - |

* 通过插件：http://webmproject.org/ie/

宣布将放弃对 H.264 编解码器的支持，而改为支持 webM 视频编解码器。本书不会深入探讨此决定的所有细节，但关于 Google 作出此决定的原因有各种理论。值得注意的是，YouTube（由 Google 拥有）将继续将视频转换为 H.264 格式，但它可能会将所有视频转换为 webM，目前尚不清楚 Android（同样由 Google 拥有）设备在 H.264 格式方面将采取什么行动。移动视频市场庞大且只会越来越大，因此我们强烈建议关注此话题。

正如你所见，在有如此多浏览器和设备，并且涉及如此多政治博弈的情况下，编解码器是一大挑战。Google 决策的影响可能是深远的，但我们目前还不知道其影响范围有多大。我们也不知道 Internet Explorer 9 将如何处理这一切，因此你有很多需要思考和保持更新的内容。

不过，不要让这些编解码器问题劝退你，因为使用 HTML5 视频你仍然可以做很多事情。

> 好吧，你已经了解了不同的格式，但如何创建它们呢？嗯，目前流行的视频软件包不导出 Ogg 或 webM，但会导出 H.264 文件。iPhone 导出 .mov 文件，大多数数码相机会导出 .mov 或 .avi 文件。有各种软件可用于转换你的视频，包括 Firefogg（一种用于编码 Ogg 视频的 Firefox 扩展）或 Handbrake（用于编码 H.264 视频）。但我们建议使用 MiroVideoConverter (http://mirovideoconverter.com)，这是一款易于使用且免费的软件，可转换为多种不同的视频类型。

## 中级配方：为所有浏览器启用视频

如我们在本章第一个配方中提到的，视频元素最简单的用法是使用以下标记：

```html
<video src="myMovie.mp4"></video>
```

由于浏览器和编解码器问题，你需要在单个视频元素中提供不同格式的视频，这通过使用多个 source 元素来完成。

要让你的视频在主要浏览器的最新版本中正常工作，你需要指定一个 .mp4 格式的文件和一个 .webm 或 .ogv 格式的文件，这正是清单 7.2 中所做的。

### 清单 7.2. 使用 Source 元素显示不同视频格式

```html
<video width="640" height="480" controls>
<source src="video.mp4" type="video/mp4" />
<source src="video.webm" type="video/webm" />
<source src="video.ogv" type="video/ogg" />
</video>
```

> **注意**
> 
> 在理想世界中，浏览器和设备会直接选择第一个能播放的文件。虽然这在主要桌面和笔记本电脑浏览器上通常有效，但 iPad 浏览器存在一个 bug，会阻止浏览器加载除第一个 source 视频以外的任何内容。因此，.mp4 文件必须放在第一位，如清单 7.2 所示。

视频元素具有 height 和 width 值，不过你可以使用 CSS 来设置高度和宽度。该元素还有一个 controls 属性，用于显示默认视频控件。在清单 7.2 中，视频元素内部有三个 source 元素，每个 source 元素链接到一个单独的视频。每个 source 都有一个 type 属性，因为该属性告诉浏览器提供的是什么类型的文件。如果浏览器不识别该类型，则不会下载该文件，这一点很重要，因为它可以节省带宽，并加快页面加载速度。浏览器会选择第一个它能播放的文件。

清单 7.2 在 Chrome、Firefox、Internet Explorer 9 和 Safari 以及 iPad、iPhone 和最新的 Android（2.3）设备上提供视频，且无需第三方组件，这很棒。但是，对于当前不支持 video 标签的 Internet Explorer 6、7 和 8 用户，你能提供什么呢？

## 为旧版浏览器添加回退内容

在 source 元素之后，你可以放入内容，以便在用户的浏览器无法处理视频元素时提醒用户。你将该内容放在视频元素内部，并有多种选择来决定提供什么消息。你可以提供一些简单的消息，如下所示：

```html
<p>Sorry, your browser is really old. Please upgrade.</p>
```

或者你可以更有帮助地提供视频的直接下载：

```html
<a href="video.mp4">Download our movie in MP4 format.</a>
<a href="video.webm">Download our movie in WebM format.</a>
<a href="video.ogv">Download our movie in Ogg format.</a>
```

提供直接下载选项本身就是个好主意，而且你可能应该向所有用户提供，无论他们使用什么设备，因此我们将把该代码放入最终的代码解决方案中。

这类回退内容主要面向使用旧版 Internet Explorer 上网的用户。由于 Flash 占有巨大的市场份额，并且安装在非常高比例的机器上，你可以相对安全地将 Flash 内容作为回退方案。对此有几种可能的选择。你可以将视频上传到 YouTube，或者使用你自己的 Flash 播放器。选择 YouTube 选项可以让事情变得非常简单，同时解决托管问题。YouTube 还会为你提供将电影嵌入页面所需的 HTML 代码，如清单 7.3 所示。

