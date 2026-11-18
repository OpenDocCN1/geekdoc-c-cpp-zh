

### 清单 7.3 YouTube 视频嵌入代码

```
<object width="480" height="385">
<param name="movie" value="http://www.youtube.com/v/VIDEO_ID"></param>
<param name="allowFullScreen" value="true"></param>
<param name="allowscriptaccess" value="always"></param>
<embed src="http://www.youtube.com/v/VIDEO_ID" type="application/x-shockwave-
flash" allowscriptaccess="always" allowfullscreen="true" width="480"
height="385"></embed>
</object>
</object>
```

将所有这些整合在一起，就得到了清单 7.4 中的代码，它可以通过原生视频元素或使用 Flash 回退方案，在所有当前主流浏览器中提供视频。

### 清单 7.4 包含回退方案的跨浏览器视频

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>7.4 Cross-Browser Video Including Fallback</title>
</head>
<body>
<video width="640" height="480" controls>
<!-- video for Safari and IE9. MP4 must be first for iPad -->
<source src="cablecar.mp4" type="video/mp4; codecs="avc1.42E01E, mp4a.40.2" />
<!-- video for Chrome, Firefox and Opera -->
<source src="cablecar.webm" type="video/webm" />
<source src="cablecar.ogv" type="video/ogg; codecs="theora, vorbis" />
<!-- fallback for older, less-capable browsers -->
<object width="480" height="385">
<param name="movie" value="http://www.youtube.com/v/ZR-H-FQ6Dmw"></param>
<param name="allowFullScreen" value="true"></param>
<param name="allowscriptaccess" value="always"></param>
<embed src="http://www.youtube.com/v/ZR-H-FQ6Dmw" type="application/x-
shockwave-flash" allowscriptaccess="always" allowfullscreen="true"
width="480" height="385"></embed>
</object>
</video>
</body>
</html>
```

你不必选择 YouTube 作为视频托管平台；你可以自己托管文件，并使用自己的 Flash 影片来播放视频。你可以自己制作一个，也可以使用互联网上众多可用的播放器之一，例如流行且可定制的 JW Player，如清单 7.5 所示。

### 清单 7.5 非 YouTube 回退视频

```
<video width="640" height="480" controls> <!-- video for Safari and IE9. MP4
-->must be first for iPad -->
<source src="video.mp4" type="video/mp4" />

<!-- video for Chrome, Firefox and Opera -->
<source src="video.webm" type="video/webm" />
<source src="video.ogv" type="video/ogg" />

<!-- JW Player fallback for older, less-capable browsers -->
<script type="text/javascript" src="swfobject.js"></script>
<div id="mediaplayer"></div>
<script type="text/javascript">
var so = new SWFObject('player.swf','player','480','270','9');
so.addParam('allowfullscreen','true');
so.addParam('allowscriptaccess','always');
so.addVariable('file','video.mp4');
so.write('mediaplayer');
</script>
</video>
```

> 提示
> 在 HTML5 视频开发中可能出现的一个问题是 MIME 类型问题。在为本书开发示例时，我们在将 .ogv 和 .webm 文件上传到 Web 服务器后，遇到了在 Firefox 中播放这些文件的问题。这些视频在本地机器上播放正常，放在 Web 服务器（Apache）上后，在 Opera 和 Chrome 中也运行正常；但是，.ogv 和 .webm 文件在 Firefox 中无法播放。这是因为 Firefox 需要知道服务器支持特定的 MIME 类型。并非所有服务器都支持这些新的视频类型，要支持它们，您必须根据服务器平台进行相应的配置更改，例如将以下行添加到 .htaccess 或 httpd.conf 文件中：
> AddType video/mp4 .mp4
> AddType video/ogg .ogv
> AddType video/webm .webm

现在，您已拥有面向所有主流浏览器和设备提供视频的完整代码，但还有几个新的可用属性。

## 新的视频属性

video 元素有几个新的可用属性。在之前的示例中，您使用了 width 和 height 属性，这些属性不是必需的，但我们建议设置这些值，因为这有助于加载时间。设置这些值会拉伸或歪曲您的视频，因为视频元素将视频放在框的中间，因此如果您将高度和宽度设置为 200 乘 1000，浏览器会相应地缩小视频并保持其比例。

### src 属性

本章开头的清单 7.1 展示了一个非常基本的 video 元素示例，其中包含一个 src 属性。但是，使用 src 意味着您只能使用一个视频文件，而且由于编解码器和浏览器的问题，这目前几乎没什么用。与其使用 src，不如考虑在 video 元素中选择 source 元素，如清单 7.4 所示，这样您就可以让视频在各浏览器中正常工作。

### poster 属性

poster 属性用于在视频下载或等待开始时，显示一张图片来代替视频。海报图片旨在让观众了解视频的样子或内容。图片可以是 .gif、.jpg 或 .png 文件（尽管透明 PNG 不会覆盖在视频上方）。如果没有海报，浏览器只会显示视频的第一帧，这可能适合您的需求。如果不合适，以下是设置海报图片的方法，图 7.1 展示了页面加载时的效果。

```
<video width="640" height="480" poster="poster.gif">
```

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_200_0.png)

图 7.1 Google Chrome 中显示的海报图片

值得关注的一个可能发展是，您是否应该为海报图片提供替代文本。目前尚无定论，但存在一些无障碍访问问题，因此 poster 属性未来可能会有所变化。

### preload 属性

如果页面上有相对较大的视频，或者您确信用户会想观看您嵌入的视频（例如 YouTube 页面），则可以让浏览器在页面加载时开始下载视频。preload 属性有三个可能的值：

- preload="auto"

auto，或者您只需写 preload，就会告诉浏览器在页面加载时下载视频。

- preload="none"

preload="none" 告诉浏览器不要下载视频。只有当用户开始播放视频时，它才会开始下载。不过，目前似乎只有 Firefox 4 支持此功能。

- preload="metadata"

metadata 属性检索有关视频的信息（元数据），包括视频时长、第一帧、视频尺寸和音轨列表。浏览器在用户开始播放之前不应下载视频本身。

### audio 属性（当前不受支持）

尽管浏览器目前不支持它，但 audio 属性的存在是为了让您可以控制视频的默认音量。目前，它只有一个指定的值：muted。使用时如下所示：

```
<video height="300" width="300" audio="muted">
...
</video>
```

其理念是，如果使用了此属性，则视频默认静音，用户需要自行调高音量。未来，您可能能够在那里放置其他值，例如 audio="2" 或 audio="low"，以控制默认音量。在后面的示例中，您将看到如何通过 JavaScript 更改音量。

### loop 属性

如果视频具有 loop 属性，则视频播放完毕后会循环回到开头并再次播放。它是一个布尔属性，因此要么开启，要么关闭。所有主流浏览器都支持此功能，但奇怪的是，当前的 Firefox 4 测试版除外。

### autoplay 属性

autoplay 是一个布尔属性，它会强制浏览器在页面加载时开始下载并播放视频。例如，YouTube 就是这样做的，视频广告通常会自动开始播放。关于视频自动播放存在无障碍访问和可用性问题，更不用说它有多么令人恼火了，但将其纳入规范的原因是，如果您确实需要，现在有一个标准的方法来实现。您无需诉诸各种 JavaScript 技巧来达到效果。请注意，已经有各种可供下载的浏览器扩展程序可以禁用自动播放。

> **注意**
> 在 iOS 中，autoplay 和 preload 属性已被故意禁用。这是因为对用户而言可能存在费用和加载速度问题。直到用户手动选择开始播放视频，才会下载任何数据。有一些技巧，嗯，是 hack，可以绕过此限制。但由于它们是非官方方法，不应使用，本书也不予介绍。

### controls 属性

controls 属性为您的视频添加了浏览器特定的默认控件，其中包括播放/暂停按钮、进度条、时长/已播放时间信息以及音量控件。

该属性是一个布尔属性，因此您要么包含该属性，要么不包含。以下是一个示例：

```
<video height="300" width="300" controls>
</video>
```

如果未包含，则会显示视频的第一帧或海报。用户将不得不右键单击视频并从选项列表中进行选择。因此，最好使用 controls 属性提供控件。如果您愿意，可以使用自定义控件，我们将在本章后面讨论这一点。图 7.2 显示了主要浏览器中的默认控件。

> **注意**
> 奇怪的是，在 Firefox 中，如果未启用 JavaScript，则控件不会显示。其他浏览器则正确地在无需 JavaScript 的情况下提供控件。

