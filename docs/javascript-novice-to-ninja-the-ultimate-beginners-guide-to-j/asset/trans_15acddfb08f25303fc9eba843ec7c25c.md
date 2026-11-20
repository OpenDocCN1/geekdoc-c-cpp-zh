

<li class="hero">神奇女侠</li>

innerHTML属性也是可写的，可以用于在元素内部放置一段HTML。这会将字符串中包含的原始HTML替换掉节点的所有子节点。这省去了你创建新文本节点的麻烦，因为过程是自动完成并插入DOM的。它也比使用标准DOM方法快得多。例如，我们之前修改过的标题文本可以用一行代码更改：

```
h1.innerHTML = 'Suicide Squad';
```

innerHTML属性的威力在你想向文档中插入大量HTML时会更加明显。与其单独创建每个元素和文本节点，不如直接将原始HTML作为字符串输入。相关节点会自动添加到DOM树中。例如，我们可以更改<ul>元素中包含的所有内容：

```
heroes.innerHTML = '<li>Harley Quinn</li><li>Deadshot</li><li>Killer Croc</li><li>Enchantress</li><li>Captain Boomerang</li><li>Katana</li><li>Slipknot</li>';
```

这将移除<ul>元素的所有子元素，并用提供的HTML字符串替换它们，如下所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_264_0.png)

6-11. innerHTML属性

> ### 使用innerHTML插入的脚本不会运行
>
> 为防止通过`innerHTML`向页面添加恶意内容，`<script>`标签内的任何代码都不会执行。

# 实时集合

由`document.getElementsByClassName()`和`document.getElementsByTagName()`方法返回的节点列表是实时集合，会随页面变化自动更新。例如，如果添加了带有类`hero`的新元素，或移除了现有元素，节点列表会自动更新，无需再次调用该方法。因此，出于性能原因不鼓励使用它，但它很有用。

要查看示例，请再次重新加载页面以将DOM重置为原始状态。让我们看看`<ul>`元素中有多少个元素：

```
const heroes = document.getElementById( 'roster' );
```

```
const list = heroes.children;
list.length
<< 3
```

现在移除蝙蝠侠元素：

```
const batman = document.getElementById('bats');
<< undefined
heroes.removeChild(batman);
list.length;
<< 2
```

在集合中按索引引用元素时也需要小心，因为添加或移除标记时索引可能会改变。例如，wonderWoman元素最初可以通过以下代码访问：

```
heroes.children[2];
<< undefined
```

但现在它指向undefined，因为集合中索引2的位置没有内容；这是因为蝙蝠侠元素已从DOM中动态移除，这意味着节点列表中剩余元素的索引现在会发生变化。

# 更新CSS

每个元素节点都有一个style属性。它可以用于动态修改网页上任何元素的呈现方式。

要查看示例，请再次重新加载页面以重置DOM。我们可以使用以下代码为超人元素添加红色边框：

```
const heroes = document.getElementById('roster');
const superman = heroes.children[0];

superman.style.border = "red 2px solid";
<< "red 2px solid"
```

# 驼峰命名属性

任何由连字符分隔的CSS属性名都必须使用camelCase表示法编写，即删除连字符并将下一个字母大写，因为连字符不是属性名中的合法字符。

例如，CSS属性background-color变为backgroundColor。我们可以使用以下代码将超人背景颜色改为绿色：

```
superman.style.backgroundColor = 'blue';
<< "blue"
```

或者，我们在第5章中看到的括号表示法也可以使用，这意味着CSS属性可以作为字符串提供，不需要camelCase表示法：

```
superman.style['background color'] = 'blue';
<< "blue"
```

你可以在下方看到此更改。

# 正义联盟

- 超人
- 蝙蝠侠
- 神奇女侠

6-12. 更改样式

# 消失术

一个特别有用的CSS属性是`display`属性。它可以用于根据需要使页面上的元素消失和重新出现：

你可以使用以下代码隐藏超人元素：

```
superman.style.display = 'none';
<< "none"
```

你可以在下方看到效果。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_268_0.png)

6-13. 隐藏元素

可以通过将display属性改回block来使元素重新出现：

```
superman.style.display = 'block';
<< "block"
```

# 检查样式属性

style属性也可以用于查看元素上设置了哪些CSS样式，但不幸的是，它仅适用于内联样式和使用JavaScript设置的样式。这意味着它排除了外部样式表中的样式，而外部样式表是设置样式最常见的方式。

有一个名为getComputedStyle()的函数，可以检索作为参数传入的元素的所有样式信息。这是一个只读属性，因此仅用于查找元素样式的信息。

例如，如果你想获取应用于超人元素的所有样式，可以使用以下代码：

```
getComputedStyle(superman);
<< CSSStyleDeclaration {0: "alt", 1:
=> "animation-delay", 2: "animation-direction", 3:
"animation-duration", 4: "animation-fill-mode", 5:
"animation-iteration-count", 6: "animation-name", 7:
"animation-play-state", 8: "animation-timing-function", 9:
"background-attachment", ...}
```

如你所见，它返回一个对象（更具体地说，是一个CSSStyleDeclaration对象），其中包含应用于该元素的所有CSS样式的属性-值对列表。在此示例中，有超过200个，尽管CSSStyleDeclaration对象具有一些内置方法来帮助提取信息。例如，如果我想了解元素的color属性，可以在控制台中使用以下代码：

```
getComputedStyle(superman).getPropertyCSSValue('color').cssText
<< "rgb(0, 0, 0)"
```

这告诉我们文本颜色是rgb(0, 0, 0)，即黑色。

你可以在Mozilla开发者网络上阅读更多关于getComputedStyle()函数3和CSSStyleDeclaration 4对象的内容。

> ### 这在某些浏览器中会导致错误
>
> 某些浏览器（如Chrome）不允许访问CSSStyleDeclaration对象的方法，例如getPropertyCSSValue()，因此尝试使用它们会导致错误。

## 谨慎使用

虽然这样即时编辑元素样式可能看起来很有用，但更好的做法是动态更改元素的类，并将每个类的相关样式保存在单独的样式表中。

例如，如果你想在超人元素周围添加红色边框（出于某种原因突出显示它），可以使用我们之前看到的方法：

```
superman.style.border = 'red 2px solid';
```

更好的替代方案是添加一个名为highlighted的类：

```
superman.classList.add('highlighted');
```

然后在单独的样式表文件中添加以下CSS：

```
.highlighted{
border: red 2px solid;
}
```

如果后来决定更改高亮元素的外观，这样做会提供更多灵活性。只需在CSS层面进行更改，而无需在JavaScript代码中查找。然而，有时你可能无法访问样式表或其类，在这种情况下，你将不得不使用JavaScript动态更改CSS。

## Quiz Ninja项目

既然我们已经了解了文档对象模型，就可以开始添加一些动态标记来显示测验中的问题了。这意味着我们不再需要那么多警告对话框。

