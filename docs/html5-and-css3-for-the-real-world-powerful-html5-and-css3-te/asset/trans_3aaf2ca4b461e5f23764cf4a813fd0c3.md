

过渡状态，以及当颜色和变换返回到原始状态时再过渡两次。

## Animations

过渡会随时间对元素进行动画处理；然而，它们的功能是有限的。你可以定义起始状态和结束状态，但对任何中间状态都没有精细控制。**CSS 动画**与过渡不同，允许你通过关键帧控制动画的每一步。

如果你曾使用过 Flash，很可能对关键帧的概念非常熟悉；如果没有，也不用担心，这相当简单。**关键帧**是一个快照，用于定义任何平滑过渡的起点或终点。使用 CSS 过渡时，我们基本上只能定义第一个和最后一个关键帧。CSS 动画允许我们在中间添加任意数量的关键帧，以更复杂的方式引导动画。

所有现代浏览器都支持 CSS 动画，从 IE10 开始，不过在 iOS8、Android 4.4.3 和 BlackBerry 10 中我们仍然需要 `-webkit-` 前缀。IE10 不需要前缀。Firefox 16、Chrome 39 和 Opera 26 已不再需要 CSS 动画的前缀。

许多移动设备缺乏强大的处理器，这使得 CSS 动画成为笨重、耗 CPU 的 JavaScript 动画的绝佳替代方案。通常，在移动环境中，最好使用 CSS 处理简单的状态变化。但对于复杂的有状态 UI，使用 JavaScript 仍然更好，在这种情况下，你可能会想使用 JavaScript 动画库来帮助提升可管理性和性能。

我们在 *Herald* 中确实有一个微妙的动画，因此我们将使用 CSS 来制作动画。

## Keyframes

要在 CSS 中为元素制作动画，你首先需要创建一个命名的动画，然后将其附加到该元素的属性声明块中的元素上。动画本身不执行任何操作；要为元素制作动画，你需要将动画与该元素关联起来。

要创建动画，请对 IE10+ 和 FF16+ 使用 `@keyframes` 规则。对于所有 WebKit 实现，请包含 `@-webkit-keyframes`，后跟你选择的名称，该名称将作为动画的标识符。然后，你可以指定你的关键帧。

对于名为 myAnimation 的动画，@keyframes 规则如下所示：

```css
@-webkit-keyframes myAnimation {
/* put animation keyframes here */
}
@keyframes myAnimation {
/* put animation keyframes here */
}
```

不要给动画名称加引号。

每个关键帧看起来像是它自己的嵌套 CSS 声明块。不过，你不是使用传统的选择器，而是使用百分比值，或逗号分隔的百分比值列表。有两个关键字——from 和 to——分别计算为 0% 和 100%。这些值指定每个关键帧在动画中的位置。

在每个关键帧中，包含你想要动画化的属性，以及动画值。这些值将由浏览器的动画引擎在每个关键帧之间平滑插值。

关键帧可以按任何顺序指定；是百分比值而非声明的顺序决定了动画中关键帧的序列。

以下是几个简单的动画示例：

```css
@keyframes moveRight {
from {
transform: translateX(-50%);
}
to {
transform: translateX(50%);
}
}
@keyframes appearDisappear {
0%, 100% {
opacity: 0;
}
20%, 80% {
  opacity: 1;
}
}
@keyframes bgMove {
  100% {
    background-position: 120% 0;
  }
}
```

第二个动画值得额外注意：我们对 0% 和 100% 应用了相同的样式，对 20% 和 80% 也应用了相同的样式。在这种情况下，这意味着元素将开始时不可见（opacity: 0;），在持续时间的 20% 处淡入可见，保持可见直到 80%，然后淡出。

我们已经创建了三个动画，但文档中目前还没有任何内容会动画化。元素至少必须有一个动画名称才能有动画，并且还必须声明持续时间才能让动画可感知。一旦我们定义了关键帧动画，下一步就是使用各种动画属性将其应用到一个或多个元素上。

## Animation Properties

动画属性如下，请记住，由于 WebKit 浏览器仍然需要 -webkit- 前缀，因此每个属性都需要两个声明：

### animation-name

此属性用于将动画（之前使用 @keyframes 语法定义）附加到元素上：

```
animation-name: appearDisappear;
```

请注意，无论是在属性值还是 @keyframes 规则中，都不应给动画名称加引号，因为规范规定名称是标识符而非字符串，因此浏览器不支持带引号的动画名称。

### animation-duration

animation-duration 属性定义动画完成一次迭代（从头到尾，从 0% 到 100%）所需的时间长度（以秒或毫秒为单位）：

```
animation-duration: 300ms;
```

虽然 animation-name 是创建动画所需的唯一动画属性，但 animation-duration 应被视为为元素制作动画所必需的属性。如果不声明持续时间，它将默认为 0s，这不可感知，但仍会触发 animationstart 和 animationend 事件。其他动画属性虽然能让你更好地控制动画，但都是可选的。

### animation-timing-function

与 transition-timing-function 属性类似，animation-timing-function 决定动画在持续时间内如何进展。选项与 transition-timing-function 相同：ease、linear、ease-in、ease-out、ease-in-out、开发者定义的 cubic-bezier( ) 函数、step-start、step-end，或使用 steps(number, direction) 函数的开发者定义的步数：

```
animation-timing-function: linear;
```

右侧广告中的自行车在支持动画的浏览器中进行了动画处理。自行车是一张背景图片，虽然背景图片本身无法动画化，但 background-position 可以。我们创建了一个包含四张图片的精灵图，描绘了我们剪影男人踩踏的动作，如图 8.9 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_231_0.png)

图 8.9. 我们将用来创建动画的精灵图片

为了让他看起来像是在踩踏前行，我们依次显示精灵图中的不同图片。为此，我们使用 steps() 函数，在四次移动中将背景图片精灵通过大小固定的背景框移动。我们将背景图片向左移动，以便精灵图中的每张图片依次显示。

```css
.ad-ad3 :after {
    content: '';
    width: 90px;
    height: 92px;
    background-image: url(../images/bike_sprite.png);
    display: block;
    margin: auto;
}

@keyframes bike {
    0% {
        background-position: 0 0;
    }
    100% {
        background-position: -360px 0;
    }
}
```

我们的背景图片宽 360px，容器宽 90px。我们希望快速依次显示背景图片，background-position 分别为 0 0、-90px 0、-180px 0 和 -270px 0。使用 steps(4, direction)，如果 direction 是 start，我们将看到 25%、50%、75% 和 100% 关键帧。如果 direction 是 end，我们将看到 0%、25%、50% 和 75% 关键帧。在 100% 关键帧处，背景图片完全移到左侧——我们不想看到这一点。在 0% 关键帧处，背景图片位于 0 0，这是 background-position 的默认值，将显示精灵图中的第一张图片。这就是我们想要的：

```
animation-timing-function: steps(4, end);
```

### animation-iteration-count

animation-iteration-count 属性允许你定义动画播放的次数。值通常是整数，但也可以使用带小数点的数字（在这种情况下，动画将在一次迭代中途结束），或者使用 infinite 值来实现无限重复的动画。如果省略，它将默认为 1，在这种情况下，动画只会发生一次。以下是使用此属性的示例：

```
animation-iteration-count: infinite;
```

### animation-direction

当动画迭代时，它通常从 0% 关键帧到 100% 关键帧，在开始新迭代时跳回 0%（如果 animation-iteration-count 大于 1）。这是 animation-direction 的默认或 normal 值。你可以使用 animation-direction 属性来更改此行为。

reverse 值会导致动画从 100% 关键帧开始，每次迭代都向 0% 关键帧推进。使用 alternate 值时，初始迭代以及之后的奇数迭代将沿正常的 0% 到 100% 方向进行，但第二次迭代以及之后的每次偶数迭代将沿 100% 到 0% 的反向方向进行。同样，alternate-reverse animation-direction 值会导致动画在每次迭代时交替方向，但它以反向开始。

不过，下落雪花的动画始终是 normal，但你可以使用相同的“falling”动画并采用 alternate 来使其反转，使其在每次第二次播放时向上弹起。如果你要为两个在跷跷板上玩耍的孩子制作动画，一个孩子可以标记为 alternate，另一个标记为 alternate-reverse：

```
animation-direction: alternate;
```

当动画以反向播放时，计时函数也会反转；例如，ease-in 变为 ease-out。

### animation-delay

animation-delay 属性用于定义浏览器开始动画前需要等待多少毫秒或秒：

