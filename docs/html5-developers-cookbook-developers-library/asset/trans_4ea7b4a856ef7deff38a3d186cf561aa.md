
wiki/HTML5-Cross-browser-Polyfills。这个有用的列表由 Paul Irish 维护，他是 Modernizr 的首席开发人员，包含了各种回退方案，涵盖 canvas、video、geolocation、forms 等众多内容。

> 注意
> 提供各种 polyfill、shim 和库来支持一个或多个浏览器可能当前不支持的 HTML5 功能，是为用户在多个浏览器中提供统一体验的一种强大方式。但是，如果需要加载多个 polyfill，可能会对性能产生负面影响。在开发中，需要权衡负面加载时间与所获得的功能和支持。

## 有用的 HTML5 验证网站

我们已经了解了各种技术和脚本，以了解如何处理不同的浏览器行为，因此这里提供一个快速网站列表，这些网站会告诉你哪些浏览器支持哪些功能。随着浏览器更新，或者如果你不确定某个特定功能，可以尝试访问这些网站之一：

- http://findmebyIP.com：提供你在其中启动页面的浏览器的详细信息，涵盖 CSS3、HTML5、Forms 2.0、CSS3 选择器测试、脚本支持和 IP 详细信息。事实上，它使用 Modernizr 来提供大部分信息。
- http://caniuse.com：提供 HTML5、JS API 和 CSS3 与各种浏览器的兼容性表格，并可根据需要进行筛选。
- http://html5test.com：测试一组各种 HTML5 功能，并根据支持情况为你的浏览器打分。这可以将一个浏览器与其他浏览器进行比较。
- http://html5readiness.com：各种浏览器与 HTML5 功能关系状态的可视化。

## 摘要

在本章中，你了解了处理旧版本浏览器以及浏览器版本在 HTML5 方面不足的一些方法。HTML5 的情况是，构成 HTML5 的各种 CSS、HTML5 和 JavaScript 新增功能有广泛的支持，但它仍在成熟中。你还了解了 CSS 重置和模板，它们包含用于 Web 开发的现代、最新的工具、技巧和技术。

你了解了 Modernizr 的用法，它是一段用于特性检测的强大脚本，可让你为尚不支持某些新 HTML5 功能的浏览器提供回退方案。本书不会展示如何使用 Modernizr，因为你可能会在自己的网站中选择使用它，也可能不会，而且我们试图展示执行功能的基本方法。然而，我们推荐并完全期望，使用 Modernizr 或本章中提到的其他工具之一，将对你的 HTML5 编码有所裨益。

本页故意留空

## CSS3 中的新布局和样式技术

**CSS** 第 3 级（CSS3）是 CSS 规范的最新迭代。在之前的变体基础上，CSS3 带来了新功能，你可以在最新的浏览器中实现这些功能，以改善网页的外观、可用性、可访问性和性能。CSS *不是* HTML5，我们知道这一点，你也需要知道这一点，但我们包含了本章，因为两者常常相辅相成，我们只是向你展示 CSS3 中可用的一些可能性，以便你可以让新的 HTML5 网站看起来很棒。在本章中，你将了解使用媒体查询的响应式 Web 设计、自定义字体、渐变、过渡、变换，最后是动画。我们不会涵盖 CSS3 的所有新功能；我们只是触及了可用功能的表面。

### 中级配方：使用 CSS3 媒体查询创建响应式设计

移动端浏览量与日俱增，有些人预计它将在五年内取代桌面端浏览。CSS3 媒体查询让你能够针对特定的屏幕宽度、高度甚至方向，因此你可以使用 CSS 针对 iPhone 或 Android 手机等智能手机，以及 iPad 等新型平板设备。表 4.1 显示了支持 CSS3 媒体查询的各个浏览器的版本。

在过去，你可能使用过 JavaScript 来检测手机并提供单独的样式表，或将用户重定向到特定的移动网站。或者，你可能使用过 JavaScript 来检测浏览器何时被调整大小，然后更改一些样式以适应布局。我们一直拥有媒体查询的基础，因为我们一直可以针对屏幕或打印进行定位：

### 表 4.1 CSS3 媒体查询设备和浏览器支持

| Android | 2.3+ |
| :--- | :--- |
| Chrome | 13.0+ |
| Firefox | 4.0+ |
| Internet Explorer | 9.0+ |
| iOS Safari | 4.0+ |
| Opera | 11.0+ |
| Safari | 5.0+ |

```
<link rel="stylesheet" href="screen.css" media="screen" />
<link rel="stylesheet" href="print.css" media="print" />
```

但现在你可以使用 CSS3 媒体查询来实现更复杂的功能。清单 4.1 展示了一个快速示例。

### 清单 4.1 简单媒体查询示例

```
<link rel="stylesheet" media="screen and (max-device-width: 480px)" href="smartphone.css" />
<link rel="stylesheet" media="screen and (min-width: 480px)" href="screen.css" />
```

清单 4.1 会询问设备其水平分辨率是否为 480 像素或更小。如果是，那么这里你假设它是智能手机并加载 smartphone.css。然后你会询问分辨率是否至少为 480 像素宽；如果是，则可以使用不同的样式表。潜在地，当你尝试针对所有不同类型的设备、分辨率和屏幕方向时，可能会有多个不同的媒体查询。你可能会为智能手机、横向方向的智能手机、Android 屏幕尺寸、iPad、纵向方向的 iPad、分辨率小于 800 像素宽的浏览器，或宽屏分辨率的浏览器准备样式表。你可以做得非常精确，几乎没有限制。

因此，你需要一种好的方法来组织所有单独的查询。请记住，你已经拥有所有主样式表了。使用清单 4.1 中的方法意味着 head 标签中会有大量的 HTTP 请求。

或者，你可以像清单 4.2 所示，使用 @media 将媒体查询包含在 CSS 文件中。

### 清单 4.2 CSS 文件中的媒体查询

```
body {background: black; color: #fff; font: normal 62.5%/1.5 tahoma, verdana,
sans-serif;}
h1 {font-size: 2em;}
p {font-size: 1.4em;}

/* styles for smartphones and very small screen resolution */
@media only screen and (min-width: 320px) and (max-width: 400px)
{
body {background: blue;}
}

/* styles for screen resolutions bigger than smartphones but smaller or equal to
1024px */
@media only screen and (min-width: 401px) and (max-width: 1024px)
{
body {background: red;}
}

/* styles for screen resolutions for a very wide resolution */
@media only screen and (min-width: 2000px)
{
body {background: green;}
}
```

在清单 4.2 中，我们根据屏幕分辨率更改了背景颜色。所有媒体查询都是同一 CSS 文档的一部分，因此确保保持 CSS 文档的组织很重要；你可能会为默认设计编写数百行代码，然后为媒体查询编写额外的 CSS。取决于你的网站设置，在 CSS 文件中编辑媒体查询类型（例如将 min-width: 2000px 调整为 min-width: 2500px）可能比在所有页面的 HTML 中编辑更容易。

使用 and 语法，你可以组合不同的查询。你可以针对多个特性：width、height、device-width、device-height、orientation、aspect-ratio、device-aspect-ratio、color、color-index、monochrome、resolution、scan 和 grid。除了所有、braille、embossed、handheld、print、projection、screen 和 speech 等公认的媒体类型外，你可以组合这些来同时针对多种不同类型的设备和尺寸。值得注意的是，max-device-width 是设备的屏幕尺寸（如 iPhone），而 max-width 仅是视区的宽度（如浏览器窗口）；请参见以下代码中的差异：

```
/* devices smaller than 480px: mobiles, iPhone and normal screens */
@media handheld and (max-width: 480px), screen and (max-device-width: 480px),
screen and (max-width: 480px) {
```
