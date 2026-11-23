
这些属性既可用于检索对应的属性值，也可用于更改该值。请参考以下 HTML 元素：

```
<div id="myDiv" class="bd" title="Body text" lang="en" dir="ltr"></div>
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_369_0.png)

HTMLElementsExample01.htm

此元素指定的所有信息均可使用以下 JavaScript 代码检索：

```
var div = document.getElementById("myDiv");
alert(div.id); // "myDiv"
alert(div.className); // "bd"
alert(div.title); // "Body text"
alert(div.lang); // "en"
alert(div.dir); // "ltr"
```

也可以使用以下代码，通过为属性赋予新值来更改每个属性：

```
div.id = "someOtherId";
div.className = "ft";
div.title = "Some other text";
div.lang = "fr";
div.dir = "rtl";
```

HTMLElementsExample01.htm

并非所有属性在被覆盖时都会对页面产生影响。对 id 或 lang 的更改对用户不可见（假设没有基于这些值的 CSS 样式），而对 title 的更改在鼠标移至元素上方时会显现出来。对 dir 的更改会在属性被写入后立即导致页面上的文本左对齐或右对齐。如果 class 具有与之前不同的 CSS 样式信息，则对 className 的更改可能会立即显现。

如前所述，所有 HTML 元素均由 `HTML.Element` 的实例或更具体的子类型表示。下表列出了每个 HTML 元素及其关联类型（斜体元素表示已弃用）。请注意，这些类型可通过 JavaScript 在 Opera、Safari、Chrome 和 Firefox 中访问，但在 Internet Explorer 8 之前的版本中不可访问。

| 元素 | 类型 | 元素 | 类型 |
|---|---|---|---|
| A | HTMLAnchorElement | INPUT | HTMLInputElement |
| ABBR | HTMLElement | INS | HTMLModElement |
| ACRONYM | HTMLElement | ISINDEX | HTMLIsIndexElement |
| ADDRESS | HTMLElement | KBD | HTMLElement |
| APPLET | HTMLAppletElement | LABEL | HTMLLabelElement |
| AREA | HTMLAreaElement | LEGEND | HTMLLegendElement |
| B | HTMLElement | LI | HTMLLIElement |
| BASE | HTMLBaseElement | LINK | HTMLLinkElement |
| BASEFONT | HTMLBaseFontElement | MAP | HTMLMapElement |
| BDO | HTMLElement | MENU | HTMLMenuElement |
| BIG | HTMLElement | META | HTMLMetaElement |
| BLOCKQUOTE | HTMLQuoteElement | NOFRAMES | HTMLElement |
| BODY | HTMLBodyElement | NOSCRIPT | HTMLElement |
| BR | HTMLBRElement | OBJECT | HTMLObjectElement |
| BUTTON | HTMLButtonElement | OL | HTMLOListElement |
| CAPTION | HTMLTableCaptionElement | OPTGROUP | HTMLOptGroupElement |
| CENTER | HTMLElement | OPTION | HTMLOptionElement |
| CITE | HTMLElement | P | HTMLParagraphElement |
| CODE | HTMLElement | PARAM | HTMLParamElement |
| COL | HTMLTableColElement | PRE | HTMLPreElement |
| COLGROUP | HTMLTableColElement | Q | HTMLQuoteElement |
| DD | HTMLElement | S | HTMLElement |
| DEL | HTMLModElement | SAMP | HTMLElement |
| DFN | HTMLElement | SCRIPT | HTMLScriptElement |
| DIR | HTMLDirectoryElement | SELECT | HTMLSelectElement |
| DIV | HTMLDivElement | SMALL | HTMLElement |
| DL | HTMLDListElement | SPAN | HTMLElement |
| DT | HTMLElement | STRIKE | HTMLElement |
| EM | HTMLElement | STRONG | HTMLElement |
| FIELDSET | HTMLFieldSetElement | STYLE | HTMLStyleElement |
| FONT | HTMLFontElement | SUB | HTMLElement |
| FORM | HTMLFormElement | SUP | HTMLElement |
| FRAME | HTMLFrameElement | TABLE | HTMLTableElement |
| FRAMESET | HTMLFrameSetElement | TBODY | HTMLTableSectionElement |
| H1 | HTMLHeadingElement | TD | HTMLTableCellElement |
| H2 | HTMLHeadingElement | TEXTAREA | HTMLTextAreaElement |
| H3 | HTMLHeadingElement | TFOOT | HTMLTableSectionElement |
| H4 | HTMLHeadingElement | TH | HTMLTableCellElement |
| H5 | HTMLHeadingElement | THEAD | HTMLTableSectionElement |
| H6 | HTMLHeadingElement | TITLE | HTMLTitleElement |
| HEAD | HTMLHeadElement | TR | HTMLTableRowElement |
| HR | HTMLHRElement | TT | HTMLElement |
| HTML | HTMLHtmlElement | U | HTMLElement |
| I | HTMLElement | UL | HTMLUListElement |
| IFRAME | HTMLIFrameElement | VAR | HTMLElement |
| IMG | HTMLImageElement | | |

每种类型都有关联的属性和方法。本书中讨论了其中许多类型。

## 获取属性

每个元素可能拥有零个或多个属性，这些属性通常用于提供关于特定元素或其内容的额外信息。用于处理属性的三种主要 DOM 方法是 getAttribute()、setAttribute() 和 removeAttribute()。这些方法旨在适用于任何属性，包括在 HTMLElement 类型上定义为属性的属性。以下是示例：

```
var div = document.getElementById("mydiv");
alert(div.getAttribute("id")); //"mydiv"
alert(div.getAttribute("class")); //"bd"
alert(div.getAttribute("title")); //Body text
alert(div.getAttribute("lang")); //"en"
alert(div.getAttribute("dir")); //"ltr"
```

请注意，传入 getAttribute() 的属性名称与实际属性名称完全相同，因此你传入 "class" 以获取 class 属性的值（而不是 className，在将属性作为对象属性访问时需要 className）。如果给定名称的属性不存在，getAttribute() 始终返回 null。

getAttribute() 方法还可以检索不属于正式 HTML 语言一部分的自定义属性的值。请参考以下元素：

```html
<div id="myDiv" my_special_attribute="hello"></div>
```

在此元素中，名为 my_special_attribute 的自定义属性被定义为值 "hello!"。此值可以像任何其他属性一样使用 getAttribute() 检索，如下所示：

```javascript
var value = div.getAttribute("my_special_attribute");
```

请注意，属性名称不区分大小写，因此 "ID" 和 "id" 被视为相同的属性。还请注意，根据 HTML5，自定义属性应以 data- 作为前缀，以便通过验证。

元素上的所有属性也可作为 DOM 元素对象本身的属性访问。当然，HTMLElement 上定义的五个属性直接映射到相应的属性，但所有已识别（非自定义）属性都会作为属性添加到对象中。请参考以下元素：

```html
<div id="myDiv" align="left" my_special_attribute="hello"></div>
```

由于 id 和 align 是 HTML 中 <div> 元素的已识别属性，它们将由元素对象上的属性表示。my_special_attribute 属性是自定义属性，因此不会在 Safari、Opera、Chrome 或 Firefox 的元素上显示为属性。Internet Explorer 8 及之前版本也会为自定义属性创建属性，如本示例所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_372_0.png)

```javascript
alert(div.id);
alert(div.my_special_attribute); //"myDiv"
alert(div.align); //"undefined" (except in IE)
//"left"
```

ElementAttributes/example02.htm

有两种属性的属性名称不直接映射到 getAttribute() 返回的相同值。第一个属性是 style，用于使用 CSS 指定元素的样式信息。通过 getAttribute() 访问时，style 属性包含 CSS 文本；而通过返回对象的属性访问时，则不同。style 属性用于以编程方式访问元素的样式（第 12 章将讨论），因此不直接映射到 style 属性。

行为不同的第二类属性是事件处理程序属性，例如 onclick。在元素上使用时，onclick 属性包含 JavaScript 代码，使用 getAttribute() 时会返回该代码字符串。然而，访问 onclick 属性时，它会返回一个 JavaScript 函数（如果未指定该属性，则返回 null）。这是因为提供了 onclick 和其他事件处理属性，以便可以将函数分配给它们。
