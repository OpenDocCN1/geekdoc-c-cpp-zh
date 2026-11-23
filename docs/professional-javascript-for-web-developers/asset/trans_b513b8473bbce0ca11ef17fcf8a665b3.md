

- 将这些职责混合在一起可能会导致难以调试的错误和维护问题。

随着 Web 应用程序中 JavaScript 代码量的增加，性能变得愈发重要。因此，你应该牢记以下几点：

- JavaScript 执行所需的时间直接影响网页的整体性能，因此其重要性不容忽视。

- 许多针对 C 类语言的性能建议也适用于 JavaScript，尤其是关于循环性能以及使用 switch 语句而非 if 语句。

- 需要牢记的另一件重要事项是，DOM 交互代价高昂，因此你应该限制 DOM 操作的数量。

- 部署是流程的最后一步。本章讨论了以下几个关键点：

- 为了辅助部署，你应该建立一个构建流程，将 JavaScript 文件合并为少量文件（理想情况下只有一个）。

- 拥有构建流程还能让你有机会在源代码上自动运行其他进程和过滤器。例如，你可以运行 JavaScript 验证器，以确保代码中没有语法错误或潜在问题。

- 部署前，还建议使用压缩器将文件尽可能缩小。

- 将其与 HTTP 压缩相结合，可确保 JavaScript 文件尽可能小，并对整体页面性能产生最小的影响。

## 25 新兴 API

### 本章内容

- 创建平滑动画
- 处理文件
- 使用 Web Workers 进行后台 JavaScript

HTML5 的引入也推动了面向 Web 应用未来的 JavaScript API 的巨大增长。这些 API 并非 HTML5 规范的一部分，而是存在于各自的规范中，这些规范通常被捆绑为“HTML5 相关 API”。本章中的所有 API 仍在进行大量工作，尚未完全稳定。

尽管如此，浏览器已经开始实现各种 API，Web 应用开发者也开始使用它们。你会注意到，许多 API 前面都带有浏览器特定的前缀，例如 Microsoft 的“ms”以及 Chrome 和 Safari 的“webkit”。这些前缀允许浏览器在 API 仍在开发期间尝试新 API，同时知道最终的非前缀版本将与其他浏览器保持一致。

### requestAnimationFrame()

长期以来，计时器和间隔一直是基于 JavaScript 的动画的最先进技术。虽然 CSS 过渡和动画使 Web 开发者能够轻松实现某些动画，但多年来，基于 JavaScript 的动画领域几乎没有变化。Firefox 4 是第一个包含用于 JavaScript 动画的新 API mozRequestAnimationFrame() 的浏览器。此方法向浏览器指示正在进行动画，以便浏览器反过来确定安排重绘的最佳方式。

### 早期动画循环

在 JavaScript 中创建动画的典型方法是使用 setInterval() 来管理所有动画。使用 setInterval() 的基本动画循环如下：

```
(function(){
    function updateAnimations() {
        doAnimation1();
        doAnimation2();
        //etc.
    }
    setInterval(updateAnimations, 100);
})();
```

要构建一个小型动画库，updateAnimations() 方法会遍历正在运行的动画，并对每个动画进行相应更改（例如，新闻滚动条和进度条同时运行）。如果没有动画需要更新，该方法可以不执行任何操作退出，甚至可以停止动画循环，直到更多动画准备好更新为止。

这个动画循环棘手的地方在于知道延迟应该是多少。间隔必须足够短，以平滑处理各种不同的动画类型，但又必须足够长，以便产生浏览器实际能够渲染的更改。大多数计算机显示器的刷新率为 60 Hz，基本上意味着每秒重绘 60 次。大多数浏览器会限制其重绘频率，使其不超过该频率，因为知道最终用户无法获得体验上的改进。

因此，最平滑动画的最佳间隔是 1000ms / 60，即大约 17ms。以这个速率，你会看到最平滑的动画，因为你更紧密地模仿了浏览器能够做的事情。使用 17ms 间隔的动画循环时，多个动画可能需要被限制，以免完成得太快。

尽管基于 setInterval() 的动画循环比拥有多个基于 setTimeout() 的循环更高效，但仍存在问题。setInterval() 和 setTimeout() 都不是为了精确而设计的。你指定的第二个参数延迟仅仅是指代码被添加到浏览器 UI 线程队列中以供可能执行的一个指示。如果队列中有其他任务排在它前面，那么该代码将等待执行。简而言之：毫秒延迟并不是指代码将何时执行，而是指任务将何时入队。如果 UI 线程繁忙，例如正在处理用户操作，那么该代码不会立即执行。

### 间隔的问题

了解下一帧何时绘制是平滑动画的关键，直到最近，还没有办法保证浏览器中下一帧何时绘制。随着 <canvas> 的普及和新的基于浏览器的游戏的出现，开发者对 setInterval() 和 setTimeout() 的不准确性越来越感到沮丧。使这些问题雪上加霜的是浏览器的计时器分辨率。计时器并不精确到毫秒。以下是一些常见的计时器分辨率：

- Internet Explorer 8 及更早版本的计时器分辨率为 15.625ms。
- Internet Explorer 9 及更高版本的计时器分辨率为 4ms。
- Firefox 和 Safari 的计时器分辨率为 ~10ms。
- Chrome 的计时器分辨率为 4ms。

Internet Explorer 9 之前的版本计时器分辨率为 15.625ms，因此 0 到 15 之间的任何值可能是 0 或 15，但不会是其他值。Internet Explorer 9 将计时器分辨率提高到 4ms，但在动画方面，这仍然不够具体。Chrome 的计时器分辨率为 4ms，而 Firefox 和 Safari 的为 10ms。更糟糕的是，浏览器已经开始对后台或非活动选项卡进行计时限制。因此，即使你将间隔设置为最佳显示，你也只能接近你想要的时间。

### mozRequestAnimationFrame

Mozilla 的 Robert O'Callahan 正在思考这个问题，并提出了一个独特的解决方案。他指出，CSS 过渡和动画受益于浏览器知道某些动画应该正在发生，因此找出了刷新 UI 的正确间隔。对于 JavaScript 动画，浏览器不知道正在进行动画。他的解决方案是创建一个名为 `mozRequestAnimationFrame()` 的新方法，用于向浏览器指示某些 JavaScript 代码正在执行动画。这使浏览器在运行一些代码后能够适当地优化。

`mozRequestAnimationFrame()` 方法接受一个参数，即在重绘屏幕之前要调用的函数。此函数是你对 DOM 样式进行相应更改的地方，这些更改将在下一次重绘时反映出来。为了创建动画循环，你可以像以前使用 `setTimeout()` 那样，将多个 `mozRequestAnimationFrame()` 调用链接在一起。例如：

```
function updateProgress() {
    var div = document.getElementById("status");
    div.style.width = (parseInt(div.style.width, 10) + 5) + "%";
    if (div.style.left != "100%") {
        mozRequestAnimationFrame(updateProgress);
    }
}
mozRequestAnimationFrame(updateProgress);
```

由于 `mozRequestAnimationFrame()` 只运行给定函数一次，因此当你下次想要为动画进行 UI 更改时，需要手动再次调用它。你还需要以同样的方式管理何时停止动画。结果是非常平滑的动画。

到目前为止，`mozRequestAnimationFrame()` 已经解决了浏览器不知道 JavaScript 动画何时发生以及不知道最佳间隔的问题，但是关于

