

```
animation-delay: 50ms;
```

### animation-fill-mode

animation-fill-mode 属性定义了在第一个动画迭代开始之前和最后一个动画迭代结束之后会发生什么。默认情况下，动画在其迭代期间之外对属性值没有影响，但我们可以覆盖 animation-fill-mode: none 的默认行为。

可用值为 none、forwards、backwards 或 both。默认值为 none，在这种情况下，动画按预期进行和结束，在延迟过期之前不继承初始关键帧属性；当动画完成其最后一次迭代时，它将恢复到不再受任何关键帧属性值的影响。

我们可以使用 animation-fill-mode: backwards 让动画在应用于元素的那一刻起，在动画延迟期间一直停留并等待在第一个关键帧上，直到动画开始迭代。我们还可以使用 animation-fill-mode: forwards 让元素停留在最后一个关键帧上，最后一个关键帧的属性值将覆盖元素的原始属性值，而不会在最后一次动画迭代结束时恢复到原始值。我们还可以使用 animation-fill-mode: both 同时实现这两种效果。

举例来说，假设我们将四个绿色元素在一秒钟内从红色动画过渡到蓝色，为每个元素包含一秒钟的延迟，并为每个元素设置不同的 animation-fill-mode 属性值。animation-fill-mode 设置为 backwards 或 both 的元素，在动画附加到元素时会立即设置为红色。当 animation-delay 过期时，所有四个元素都将是红色，并在一秒钟内变为蓝色。当动画结束时，animation-fill-mode 设置为 forwards 和 both 的元素将保持蓝色，但未设置该属性，或设置为 none 或 backwards 的元素，会跳回绿色。

表 8.1. animation-fill-mode 生效示例

| 填充模式 | 页面加载 | 1s | 2s | 2s 后 |
|---|---|---|---|---|
| none | green | red | blue | green |
| backwards | red | red | blue | green |
| forwards | green | red | blue | blue |
| both | red | red | blue | blue |

设置为 forwards 时，动画在结束后继续应用最后一个关键帧的值。设置为 backwards 时，动画的初始关键帧会在动画样式应用到元素时立即应用。如你所料，both 值同时应用 backwards 和 forwards 效果：

```
animation-fill-mode: both;
```

### animation-play-state

animation-play-state 属性定义动画是运行中还是暂停。暂停的动画会静态地显示动画的当前状态。当暂停的动画恢复时，它将从当前位置重新开始。这提供了一种从 CSS 或 JavaScript 中控制 CSS 动画的简单方法。

### animation 简写属性

幸运的是，所有这些动画属性都有简写形式，尤其是我们仍在包含 -webkit- 前缀的情况下。animation 属性的值为长属性 animation-name、animation-duration、animation-timing-function、animation-delay、animation-iteration-count、animation-direction、animation-fill-mode 和 animation-play-state 的空格分隔值列表：

```
.verbose {
  animation-name: appearDisappear;
  animation-duration: 300ms;
  animation-timing-function: ease-in;
  animation-iteration-count: 1;
  animation-direction: alternate;
  animation-delay: 5s;
  animation-fill-mode: backwards;
  animation-play-state: running;
}
/* shorthand */
.concise {
animation: 300ms ease-in alternate 5s backwards appearDisappear;
}
```

请注意，在简写版本中，我们省略了 animation-iteration-count 和 animation-play-state，因为两者都设置为默认值。

> ### 命名需谨慎
>
> 使用简写属性时，要小心你的 animation-name。你应避免意外使用任何动画属性关键字，例如 forwards、running 或 alternate。特别是这三个关键字，已经导致许多开发人员花费数小时进行调试。如果你包含一个关键字，浏览器将假设任何长属性首次出现的有效值是该属性的值，而不是 animation-name 属性的值。

要在元素上声明多个动画，请为每个动画名称包含一个分组，每个简写分组之间用逗号分隔。例如：

```
.target {
animation:
animationOne 300ms ease-in backwards,
animationTwo 600ms ease-out 1s forwards;
}
```

对于我们的自行车，我们希望将其向右平移，同时对精灵图进行动画处理，使其看起来像是人在踩踏板，并使用 steps() 计时函数来更改背景图像：

```
@keyframes bike {
0% {
background-position: 0 0;
}
100% {
background-position: -360px 0;
}
}
@keyframes move {
    0% {
        transform: translateX(-100px);
    }
    100% {
        transform: translateX(100px);
    }
}
h1:after {
    content: '';
    width: 90px;
    height: 92px;
    background-image: url(../images/bike_sprite.png);
    display: block;
    margin: auto;
    animation:
        0.4s steps(4, end) infinite 50ms bike,
        8s linear infinite 50ms move;
    animation-play-state: paused;
}
h1:hover:after {
    animation-play-state: running;
}
```

我们创建了两个关键帧动画：一个使用动画精灵图来动画化自行车踏板，另一个使用转换函数将动画自行车移动到广告横幅上。

在默认状态下，我们已暂停动画。悬停时，animation-play-state 设置为 running，动画便生动起来。无需包含 animation-fill-mode 属性，因为我们的动画会无限次迭代，并且动画开始前有 50ms 的延迟，这样如果用户不小心将鼠标移过广告，动画就不会启动。

### 继续前进

借助转换、过渡和动画，我们的网站看起来更加生动。不过，请记住那句老话：能做并不代表应该做。在90年代末，Web上动画随处可见；我们许多人还记得闪烁的横幅和滚动的跑马灯，而动画GIF不如今天流行的那些有趣。在有意义的地方使用动画和过渡，以提升用户体验——在其他地方则跳过。

在CSS3中，我们还有几个课要学，才能让我们的网站看起来更像一份老式报纸。在下一章中，我们将学习排版以及如何包含用户计算机上未默认安装的花体字体。我们还将探讨如何在不使用脚本或额外HTML的情况下，将文本跨多列排列。

## 第 9 章

### 嵌入式字体和多列布局

我们为 _The HTML5 Herald_ 添加了大量装饰，但仍缺少一些关键组件来赋予其老式风格。要使其看起来像真正的报纸，文章文本应以窄列形式排列，我们应该使用一些合适的字体。

在本章中，我们将使用 `@font-face` 和 CSS3 多列来增强我们网站的外观和感觉。

### 使用 @font-face 的 Web 字体

自Web早期以来，设计师们一直梦想着创建具有精美排版的网站。但是，如我们大家所熟知的，浏览器仅限于渲染用户系统上已安装的字体来显示文本。从实际角度来看，这将大多数网站限制在少数几种字体：Arial、Verdana、Times、Georgia 以及其他一些字体。

多年来，Web开发人员为这个问题想出了许多巧妙的变通方法。我们为网站标题、徽标、按钮和导航元素创建了JPEG和PNG图片。当这些元素需要额外的状态或变体时，我们创建了更多图片。然后，我们将文本图片转换为图片精灵，以确保页面保持快速和响应。每当设计或文本发生变化时，所有这些图片都必须重新创建。从定义上讲，这是一个坏主意，但当涉及网站性能、可访问性、翻译和国际化时，它确实造成了问题。对于需要频繁更改（或根本不需要更改）的页面元素，并且为了最大限度地提高可访问性并尽量减少带宽使用，我们只能使用那些相同的少数几种字体。

为了填补这种排版空白，创建了一些字体嵌入脚本，例如基于Flash和JavaScript的sIFR1方法，以及基于canvas的Cufon2。虽然这些方法是一种有用的临时措施，允许我们包含自己的字体，但它们有严重的缺点。有时它们很难实现。它们要求启用JavaScript，并且在sIFR的情况下，还需要安装Flash插件。此外，它们显著减慢了页面的下载和渲染。

### @font-face 规则

幸运的是，现在有更好的方法了。@font-face 是一种用于嵌入字体的纯CSS解决方案——并且在每个现代浏览器中都受支持。

我们将在 The HTML5 Herald 网站上包含两种嵌入式字体：来自 The League of Moveable Type 的 League Gothic，3 以及来自 Reading Type 的 Ben Weiner 设计的 Acknowledgement Medium。4 这两种字体分别显示在图 9.1 和图 9.2 中。

1 http://en.wikipedia.org/wiki/Scalable_Inman_Flash_Replacement
2 http://cufon.shoqolate.com/generate/
3 http://www.theleagueofmoveabletype.com/
4 http://www.readingtype.org/

