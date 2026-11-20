

## jQuery

jQuery 是一个流行的 JavaScript 框架，它使得使用 CSS 样式语法在页面上查找元素变得非常容易。它在后台尽可能使用 document.querySelectorAll()。例如，jQuery 代码 `$('#ul#roster').find('li#bats');` 基本上与我们之前的示例做的是同一件事：

```
const ul = document.querySelector('ul#roster');
ul.querySelector('li#bats')
```

## 在 DOM 树中导航

节点对象拥有许多用于在文档树中导航的属性和方法。一旦你获得了对某个元素的引用，就可以沿着文档树查找其他节点。让我们关注示例中文档树的特定部分。每个节点与 Batman 节点的关系如下所示。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_247_0.png)

6-5: 超级英雄 DOM 树

childNodes 属性是相关节点的所有子节点的列表。以下示例将返回 id 属性为 roster 的元素的所有子节点：

```
const heroes = document.getElementById('roster');
```

```
heroes.childNodes
<< NodeList [#text " "
, <li class="hero">, #text " "
, <li id="bats">, #text " "
, <li class="hero">, #text " "
, <li class="hero">, #text " "
```

请注意，childNodes 属性返回元素的*所有*子节点。这将包括任何文本节点，并且由于空格被视为文本节点，此集合中通常会有空文本节点。

children 属性仅返回该节点的*元素*子节点，因此会忽略任何文本节点。请注意，这仅从 Internet Explorer 9 版本开始支持。

```
heroes.children // this will only contain list items
<< HTMLCollection [ <li class="hero">, <li id="bats">, <li class="hero">, <li class="hero"> ] (4)
heroes.children.length
<< 3
```

firstChild 属性返回节点的第一个子节点：

```
heroes.firstChild
<< #text " "
```

而 lastChild 属性返回节点的最后一个子节点：

```
heroes.lastChild
<< #text " "
```

使用这些属性时要小心——第一个或最后一个子节点通常可能是文本节点，即使它只是由一些空格生成的空字符串（在上面的两个示例中都可以看到）。

例如，你可能期望 <ul> 元素的第一个子节点是 <li> 元素，最后一个子节点也是 <li> 元素，但实际上它们都是文本节点，由 <ul> 和 <li> 标签之间的空格字符生成：

parentNode 属性返回元素的父节点。以下代码返回 roster 节点，因为它是 wonderWoman 节点的父节点：

```
const wonderWoman = document.querySelector('ul#roster li:last-child');
wonderWoman.parentNode
<< <ul id="roster">...</ul>
```

nextSibling 属性返回同一父节点的下一个相邻节点。如果该节点是该父节点的最后一个子节点，则返回 null：

```
wonderWoman.nextSibling
<< #text " "
```

previousSibling 属性返回前一个相邻节点。如果该节点是该父节点的第一个子节点，则返回 null：

```
wonderWoman.previousSibling
<< #text " "
```

再次说明，这些方法查找的是下一个和前一个节点，而不是元素，因此它们通常会返回一个空白文本节点，如上面的示例所示。

使用这些属性可以让你在整个文档树中导航。

## 查找节点的值

查找元素中包含的文本实际上比听起来更棘手。例如，变量 wonderWoman 有一个包含以下 HTML 的 DOM 节点：

```
<li class="hero">Wonder Woman</li>
```

它显然包含文本 Wonder Woman，但这保存在一个文本节点中，该文本节点是 <li> 元素节点的第一个子节点：

```
const textNode = wonderWoman.firstChild;
<< "Wonder Woman"
```

现在我们有了对文本节点的引用，可以使用 nodeValue 方法查找其中包含的文本：

```
textNode.nodeValue;
<< "Wonder Woman"
```

我们也可以使用 textContent 属性查找此值。这将以字符串形式返回元素的文本内容：

```
wonderWoman.textContent
<< "Wonder Woman"
```

请注意，Internet Explorer 8 版本不支持 textContent 属性，但拥有 innerText 属性，其工作方式类似。

## 获取和设置属性

所有 HTML 元素都有许多可能的属性，例如 class、id、src 和 href。DOM 拥有众多 getter 和 setter 方法，可用于查看、添加、删除或修改这些属性的任何值。

### 获取元素的属性

getAttribute() 方法返回作为参数提供的属性的值：

```
wonderWoman.getAttribute('class');
<< "hero"
```

如果元素没有给定属性，则返回 null：

```
wonderWoman.getAttribute('src');
<< null
```

### 设置元素的属性

setAttribute 可以更改元素属性的值。它接受两个参数：你想要更改的属性，以及该属性的新值。

例如，如果我们想要将 wonderWoman 变量中元素的 class 更改为 villain，可以使用以下代码：

```
wonderWoman.setAttribute('class', 'villain');
<< undefined
```

```
wonderWoman.getAttribute('class');
<< "villain"
```

如果元素没有某个属性，可以使用 setAttribute 方法将其添加到元素中。例如，我们可以为 wonderWoman 元素添加一个 id 为 amazon：

```
wonderWoman.setAttribute('id', 'amazon');
wonderWoman.getAttribute('id');
<< 'amazon'
```

### 点表示法

旧版 DOM 允许使用点表示法访问属性，如下所示：

```
wonderWoman.id;
<< 'amazon'
```

现在如果我们查看 wonderWoman 变量，可以看到更改已生效，因为这是对元素的实时引用：

```
wonderWoman
<< <li class="villain" id="amazon">Wonder Woman</li>
```

此表示法仍然受支持，尽管某些属性名称（如 class 和 for）是 JavaScript 中的保留字，因此我们需要改用 className 和 htmlFor。

## 元素的类

### className 属性

正如我们所见，可以使用 setAttribute() 方法修改元素的类名。还有一个 className 属性，允许直接设置元素的类。此外，它还可用于查找 class 属性的值：

```
wonderWoman.className;
<< "villain"
```

我们可以使用以下代码将类改回 hero：

```
wonderWoman.className = 'hero'
<< "hero"
```

> ### 更新 className 时要小心
> 
> 通过赋值更改元素的 className 属性将覆盖元素上已设置的所有其他类。
> 
> 可以通过改用 classList 属性来避免此问题。

### classList 属性

classList 属性是元素拥有的所有类的列表。它拥有一些方法，使修改元素的类变得更加容易。它在所有现代浏览器以及 Internet Explorer 10 版本及以上中受支持。

add 方法可用于向元素添加类，而不会覆盖已存在的任何类。例如，我们可以为 wonderWoman 元素添加一个 warrior 类：

```
wonderWoman.classList.add('warrior');
```

现在我们可以检查它是否已添加：

```
wonderWoman.className;
<< 'hero warrior'
```

remove 方法将从元素中移除特定类。例如，我们可以使用以下代码移除 warrior 类：

```
wonderWoman.classList.remove('warrior');
```

toggle 是一个特别有用的方法，如果元素没有该类则会添加它，如果元素已有该类则会移除它。如果添加了类则返回 true，如果移除了类则返回 false。例如：

```
wonderWoman.classList.toggle('hero'); // will remove the
'hero' class
<< false

wonderWoman.classList.toggle('sport'); // will add the
'hero' class back
<< true
```

contains 方法将检查元素是否具有特定类：

```
wonderWoman.classList.contains('hero');
<< true
```

```
wonderWoman.classList.contains('villain');
<< false
```

