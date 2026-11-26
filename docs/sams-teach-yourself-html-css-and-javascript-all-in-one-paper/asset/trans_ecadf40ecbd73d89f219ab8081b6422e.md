

一段长长的字母数字代码。此代码是 Windows Media Player 的全局 ID，这意味着你正在告诉 `<object>` 标签在页面上嵌入 Windows Media Player 以播放视频片段。你可以直接将此代码复制并粘贴到自己的网页中。

![](img/3870a92c21cd6c467f898ec70773caaf_189_0.png)

图 8.22 `<object>` 标签可让你在网页上嵌入视频片段，同时指定由哪个媒体播放器来播放它。

`<object>` 标签的 width 和 height 属性决定了嵌入式 Windows Media Player 窗口的大小。如果你省略这些属性，某些浏览器会自动调整嵌入式播放器的大小以适应内容，而其他浏览器则什么都不会显示。为保险起见，请将它们设置为适合正在播放的多媒体内容的大小。

`<object>` 标签内包含四个 `<param>` 标签，用于指定播放片段的其他详细信息。每个标签都有两个属性，name 和 value，用于将数据（value）与特定设置（name）关联。在此示例中，媒体片段的 URL 设置为 pond.wmv。第三个参数 uiMode 决定 Windows Media Player 提供哪些按钮和用户界面选项——full 表示启用所有用户界面功能，例如控制按钮和音量滑块。最后，autoStart 参数设置为 false，以便在浏览器中打开页面时视频片段不会自动开始播放。

注意

需要注意的是，Windows Media Player 是一款功能先进的媒体播放器，它会自动流式传输多媒体文件，这意味着它在仅加载前几秒内容后就开始播放。其理念是，在你观看或收听前面部分时，其余内容会在后台加载。结果是，观众在观看或收听你的多媒体片段时，无需等待漫长的下载时间。

type 参数可能是最棘手的。它标识正在显示的媒体类型，在此示例中为 Windows Media Video (WMV) 文件。该媒体类型必须指定为标准 Internet MIME 类型之一。

MIME 类型是用于在 Internet 上唯一标识不同类型媒体对象的标识符。MIME 代表多用途 Internet 邮件扩展（Multipurpose Internet Mail Extensions），这个名称源于 MIME 类型最初用于标识电子邮件附件的事实。这些 MIME 类型应用于 `<object>` 标签的 type 属性中，以标识 data 属性中引用的是哪种多媒体对象。

以下是你可能希望在网页中使用的几种常见音频和视频格式的 MIME 类型：

- WAV 音频—audio/x-wav
- AU 音频—audio/basic
- MP3 音频—audio/mpeg
- MIDI 音频—audio/midi
- WMA 音频—audio/x-ms-wma
- RealAudio—audio/x-pn-realaudio-plugin
- AVI—video/x-msvideo
- WMV—video/x-ms-wmv
- MPEG 视频—video/mpeg
- QuickTime—video/quicktime

### 清单 8.7 使用 `<object>` 标签直接嵌入 WMV 视频片段

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Fun in the Pond</title>
</head>
<body>
```

### 清单 8.7 续

```
<div style="float:left; padding:3px">
<object classid="CLSID:BF5FA25-94MA-11D1-8B53-00C04F79FAA6"
width="320" height="305">
<param name="type" value="video/x-ms-wmv" />
<param name="URL" value="pond.wmv" />
<param name="UiMode" value="Full" />
<param name="autoStart" value="false" />
<embed width="320" height="305" type="video/x-ms-wmv"
src="pond.wmv" controls="All" loop="false" autostart="false"
pluginspage="http://www.microsoft.com/windows/windowsmedia/" />
</object>
</div>
<p>Michael's backyard pond is not only a fun hobby but also
an ongoing home improvement project that is both creative and
relaxing.</p>
<p>He has numerous fish in the pond, all Koi from various places
as far as Japan, Israel, and Australia. Although they don't bark,
purr, or fetch anything other than food, these fish are his pets,
and good ones at that.</p>
</body>
</html>
```

你可能会注意到，有一些额外的代码没有出现在之前的 `<object>` 标签示例中。不幸的是，如前面所述，并非所有网络浏览器对 `<object>` 标签的支持都完全一致。出于这个原因，有必要在 `<object>` 标签内包含一个 `<embed />` 标签，以应对浏览器不一致的问题。这并非理想方案，但在浏览器厂商继续落后于主流标准的情况下，这是我们目前唯一能用的方法。如果你仔细留意，会发现 `<embed />` 标签包含与 `<object>` 标签完全相同的信息。

`<object>` 标签比这里揭示的要复杂一些。不过，你不需要知道如何使用 `<object>` 标签的更高级功能，就能播放多媒体内容。换句话说，你无需成为多媒体专家，就能在网页上分享一些多媒体片段。

## 使用多媒体的其他提示

在向网站添加视频、音频或动画之前，首先问问自己是否真的应该这样做。使用这些类型的多媒体时，请务必有充分的理由。毫无来由的声音和视频，就像毫无来由的图片一样，会削弱你的整体信息。另一方面，如果你的信息是“看看我制作的视频”或“收听我的音乐和

### 注意

由于 `<embed />` 标签在 XHTML 中不受支持，它将阻止你的页面通过验证。不幸的是，这个问题确实没有解决办法——我们只能等待浏览器完全支持独立的 `<object>` 标签，或转向 HTML5 中的 `<embed />` 元素。

### 注意

视频文件并非你可以使用 `<object>` 和 `<embed />` 标签在网站中包含的唯一媒体文件。添加任何多媒体文件都遵循相同的过程。要确定要使用的 classid 和 codecbase 属性的确切值，以及其他参数（在 `<param />` 标签中），请使用搜索引擎查找类似 `object embed mediatype` 的内容，其中 `mediatype` 是 Real Audio、QuickTime、Flash 或你想要的任何内容。

下载一些歌曲”，那么多媒体绝对必须在你的网站中发挥作用。

以下是一些需要牢记的其他提示：

- 不要在页面中包含多媒体并将其设置为页面加载时自动播放。始终为用户提供启动（和停止）声音或视频的选项。

- 尽可能让用户有多媒体播放器的选择。不要将自己限制为仅在一种操作系统上的一种播放器可播放的多媒体内容。

- 多媒体文件比典型的图形和文本文件更大，这意味着你需要在 Web 服务器上有存储空间来存放它们，并有足够的带宽配额来通过你的网站将它们传输给请求它们的任何人。

- 如果你的网站完全是音频或视频，且文本或图形很少，请理解，由于其系统或带宽的限制，你的部分受众可能无法看到或听到你想要呈现的内容。为这些用户提供获取信息的其他选项。

- 利用免费的在线视频托管服务，例如 YouTube (http://www.youtube.com/)。YouTube 不仅为你的视频片段提供存储空间，还会为你提供在自己的网页中嵌入视频所需的代码。例如，图 8.23 显示了世界上最可爱小狗的 YouTube 页面。如果你复制并粘贴图中显示的 Embed 区域的文本，你将得到以下内容：

```
<object width="425" height="344">
<param name="movie" value="http://www.youtube.com/v/PxiHd280po
&hl=en&fs=1&rel=0&border=1&color2=0xcccccc&feature=player_profilepage
&fs=1"/><param>
<param name="allowFullScreen" value="true"/><param>
<param name="allowScriptAccess" value="always"/><param>
<embed
src="http://www.youtube.com/v/PxiHd280po&rel=1&color1=0xb1b1b1
&color2=0xcfcfc&feature=player_profilepage&fs=1"
type="application/x-shockwave-flash" allowfullscreen="true"
allowScriptAccess="always" width="425" height="344"></embed>
</object>
```

然后你可以将代码插入到你的网页中。

