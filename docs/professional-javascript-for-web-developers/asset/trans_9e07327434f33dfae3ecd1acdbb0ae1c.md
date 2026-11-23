

![](img/aa3758c8bb399783ef1ddf650540c2c3_443_0.png)

### 图 12-1

页面上元素的偏移量可以通过获取 `offsetLeft` 和 `offsetTop` 属性，并将其与 `offsetParent` 的相同属性相加，然后沿层级向上继续，直到到达根元素来大致确定。示例如下：

![](img/aa3758c8bb399783ef1ddf650540c2c3_443_1.png)

```
function getElementLeft(element){
    var actualLeft = element.offsetLeft;
    var current = element.offsetParent;
    while (current !== null){
        actualLeft += current.offsetLeft;
        current = current.offsetParent;
    }
    return actualLeft;
}

function getElementTop(element){
    var actualTop = element.offsetTop;
    var current = element.offsetParent;
    while (current !== null){
        actualTop += current.offsetTop;
        current = current.offsetParent;
    }
    return actualTop;
}
```

这两个函数通过 offsetParent 属性在 DOM 层级中向上遍历，累加每一层的偏移属性。对于使用 CSS 布局的简单页面布局，这些函数非常准确。对于使用表格和 iframe 的页面布局，由于这些元素的实现方式不同，返回的值在跨浏览器方面准确性较低。通常，完全包含在 <div> 元素中的所有元素都以 <body> 作为其 offsetParent，因此 getElementLeft() 和 getElementTop() 将返回与 offsetLeft 和 offsetTop 相同的值。

> 所有偏移尺寸属性均为只读，并且在每次访问时都会计算。因此，应尽量避免多次调用这些属性中的任何一个；相反，应将所需值存储在局部变量中，以避免产生性能开销。

## 客户端尺寸

元素的客户端尺寸由元素内容及其填充所占用的空间组成。与客户端尺寸相关的属性只有两个：clientWidth 和 clientHeight。clientWidth 属性是内容区域宽度加上左侧和右侧填充的宽度。clientHeight 属性是内容区域高度加上顶部和底部填充的高度。图 12-2 说明了这些属性。

![](img/aa3758c8bb399783ef1ddf650540c2c3_444_0.png)

客户端尺寸实际上是元素内部的空间量，因此滚动条占用的空间不计入。这些属性最常见的用途是确定浏览器视口大小，如第 8 章中所述。这是通过使用 document.documentElement 或 document.body（Internet Explorer 6 及更早版本）的 clientWidth 和 clientHeight 来完成的，如以下示例所示：

```
function getViewport() {
    if (document.compatMode == "BackCompat") {
        return {
            width: document.body.clientWidth,
            height: document.body.clientHeight
        };
    } else {
        return {
            width: document.documentElement.clientWidth,
            height: document.documentElement.clientHeight
        };
    }
}
```

该函数通过检查 document.compatMode 属性来确定浏览器是否运行在怪异模式下。Internet Explorer 8+、Chrome、Safari、Opera 和 Firefox 大多数时间运行在标准模式下，因此它们也会继续执行 else 语句。该函数返回一个包含两个属性的对象：width 和 height。这些属性表示视口（<html> 或 <body> 元素）的尺寸。

> 与偏移尺寸一样，客户端尺寸也是只读的，并且在每次访问时都会计算。

## 滚动尺寸

最后一组尺寸是滚动尺寸，它提供有关内容正在滚动的元素的信息。某些元素，例如 <html> 元素，会自动滚动，无需任何额外代码，而其他元素可以通过使用 CSS overflow 属性来实现滚动。四个滚动尺寸属性如下：

- scrollHeight — 如果没有滚动条，内容的总高度。
- scrollLeft — 内容区域左侧隐藏的像素数。可以设置此属性以更改元素的滚动位置。
- scrollTop — 内容区域顶部隐藏的像素数。可以设置此属性以更改元素的滚动位置。
- scrollWidth — 如果没有滚动条，内容的总宽度。

### 图 12-3

scrollWidth 和 scrollHeight 属性对于确定给定元素中内容的实际尺寸非常有用。例如，<html> 元素被视为 Web 浏览器中滚动视口的元素（在 Internet Explorer 5.5 及更早版本中，<body> 元素是滚动的元素）。因此，带有垂直滚动条的整个页面的高度是 document.documentElement.scrollHeight。

在涉及不滚动的文档时，scrollWidth 和 scrollHeight 与 clientWidth 和 clientHeight 的关系并不明确。在 document.documentElement 上检查这些属性会导致跨浏览器结果不一致，如下所述：

- Firefox 保持属性相等，但大小与文档内容的实际大小相关，而不是视口的大小。
- Opera、Safari 3.1 及更高版本和 Chrome 保持属性不同，scrollWidth 和 scrollHeight 等于视口的大小，而 clientWidth 和 clientHeight 等于文档内容的大小。
- Internet Explorer（在标准模式下）保持属性不同，scrollWidth 和 scrollHeight 等于文档内容的大小，而 clientWidth 和 clientHeight 等于视口大小。

在尝试确定文档的总高度（包括基于视口的最小高度）时，必须取 scrollWidth/clientWidth 和 scrollHeight/clientHeight 的最大值，以保证跨浏览器的准确结果。示例如下：

```
var docHeight = Math.max(document.documentElement.scrollHeight,
document.documentElement.clientHeight);

var docWidth = Math.max(document.documentElement.scrollWidth,
document.documentElement.clientWidth);
```

请注意，对于在怪异模式下运行的 Internet Explorer，需要对 document.body 而不是 document.documentElement 使用相同的测量值。

scrollLeft 和 scrollTop 属性可用于确定元素的当前滚动设置或设置它们。当元素未滚动时，两个属性都等于 0。如果元素已垂直滚动，scrollTop 大于 0，表示元素顶部不可见的内容量。如果元素已水平滚动，scrollLeft 大于 0，表示左侧不可见的像素数。由于每个属性也可以设置，因此可以通过将 scrollLeft 和 scrollTop 都设置为 0 来重置元素的滚动位置。以下函数检查元素是否位于顶部，如果不是，则将其滚回顶部：

```
function scrollToTop(element) {
    if (element.scrollTop != 0) {
        element.scrollTop = 0;
    }
}
```

该函数同时使用 scrollTop 来获取值和设置值。

## 确定元素尺寸

Internet Explorer、Firefox 3+、Safari 4+、Opera 9.5+ 和 Chrome 在每个元素上都提供一个名为 getBoundingClientRect() 的方法，该方法返回一个矩形对象，该对象具有四个属性：left、top、right 和 bottom。这些属性给出了元素相对于视口在页面上的位置。浏览器实现略有不同。Internet Explorer 8 及更早版本认为文档的左上角位于 (2,2)，而其他实现（包括 Internet Explorer 9）则使用传统的 (0,0) 作为起始坐标。这需要对位于 (0,0) 的元素位置进行初始检查，在 Internet Explorer 8 及更早版本中将返回 (2,2)，在其他浏览器中将返回 (0,0)。示例如下：

![](img/aa3758c8bb399783ef1ddf650540c2c3_447_0.png)

```
function getBoundingClientRect(element) {
    if (typeof arguments.callee.offset != "number") {
        var scrollTop = document.documentElement.scrollTop;
        var scrollLeft = document.documentElement.scrollLeft;
        temp.style.cssText = "position:absolute;left:0;top:0;";
        document.body.appendChild(temp);
        arguments.callee.offset = -temp.getBoundingClientRect().top - scrollTop;
        document.body.removeChild(temp);
        temp = null;
    }

    var rect = element.getBoundingClientRect();
    var offset = arguments.callee.offset;

    return {
        left: rect.left + offset,
        right: rect.right + offset,
        top: rect.top + offset,
        bottom: rect.bottom + offset
    };
}
```

