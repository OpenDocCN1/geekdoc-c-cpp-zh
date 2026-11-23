

```javascript
var link = document.getElementsByTagName("link")[0];
var sheet = getStyleSheet(link);
```
StyleSheetsExample2.htm

getStyleSheet() 返回的对象与 document.styleSheets 集合中存在的对象相同。

## CSS 规则

CSSRule 对象表示样式表中的每条规则。CSSRule 类型实际上是一个基类型，其他多种类型从中继承，但最常用的是 CSSStyleRule，它表示样式信息（其他规则包括 @import、@font-face、@page 和 @charset，尽管这些规则很少需要从脚本中访问）。CSSStyleRule 对象上可用的以下属性：

- cssText — 返回整条规则的文本。由于浏览器内部处理样式表的方式，此文本可能与样式表中的实际文本不同；Safari 始终将所有内容转换为小写。Internet Explorer 不支持此属性。
- parentRule — 如果此规则是导入的，则这是导入规则；否则，这是 null。Internet Explorer 不支持此属性。
- parentStyleSheet — 此规则所属的样式表。Internet Explorer 不支持此属性。
- selectorText — 返回规则的选择器文本。由于浏览器内部处理样式表的方式，此文本可能与样式表中的实际文本不同。此属性在 Firefox、Safari、Chrome 和 Internet Explorer 中为只读（在 Internet Explorer 中会抛出错误）。Opera 允许更改 selectorText。
- style — 一个 CSSStyleDeclaration 对象，允许为规则设置和获取特定的样式值。
- type — 一个指示规则类型的常量。对于样式规则，这始终是 1。Internet Explorer 不支持此属性。

最常用的三个属性是 cssText、selectorText 和 style。cssText 属性类似于 style.cssText 属性，但不完全相同。前者包括选择器文本和围绕样式信息的花括号；后者仅包含样式信息（类似于元素上的 style.cssText）。此外，cssText 是只读的，而 style.cssText 可以被覆盖。

大多数情况下，仅需 style 属性即可操作样式规则。此对象可用于读取或更改规则的样式信息，方式与每个元素上的对象相同。请考虑以下 CSS 规则：

```css
div.box {
    background-color: blue;
    width: 100px;
    height: 200px;
}
```

假设此规则位于页面上的第一个样式表中，并且是该样式表中唯一的样式，则可以使用以下代码检索其所有信息：

```javascript
var sheet = document.styleSheets[0];
var rules = sheet.cssRules || sheet.rules; //get rules list
var rule = rules[0]; //get first rule
alert(rule.selectorText); //div.box
alert(rule.style.cssText); //complete CSS code
alert(rule.style.backgroundColor); //"blue"
alert(rule.style.width); //"100px"
alert(rule.style.height); //"200px"
```

使用此技术，可以像确定元素的内联样式信息一样确定与规则相关的样式信息。与元素一样，也可以更改样式信息，如以下示例所示：

```javascript
var sheet = document.styleSheets[0];
var rules = sheet.cssRules || sheet.rules; //get rules list
var rule = rules[0]; //get first rule
rule.style.backgroundColor = "red"
```

请注意，以这种方式更改规则会影响页面上规则适用的所有元素。如果有两个带有 box 类的 <div> 元素，它们都将受到此更改的影响。

## 创建规则

DOM 指出，新规则使用 insertRule() 方法添加到现有样式表中。此方法需要两个参数：规则的文本和要插入规则的索引。以下是一个示例：

```javascript
sheet.insertRule("body { background-color: silver }", 0); //DOM method
```

此示例插入一条更改文档背景颜色的规则。该规则作为样式表中的第一条规则（位置 0）插入——规则的顺序对于确定规则如何级联到文档非常重要。insertRule() 方法在 Internet Explorer 9+ 以及 Firefox、Safari、Opera 和 Chrome 的所有现代版本中受支持。

Internet Explorer 8 及更早版本有一个名为 addRule() 的类似方法，需要两个参数：选择器文本和 CSS 样式信息。可选的第三个参数指示要插入规则的位置。前一个示例在 Internet Explorer 中的等效代码如下：

```javascript
sheet.addRule("body", "background-color: silver", 0); //IE only
```

此方法的文档指出，可以使用 addRule() 添加最多 4,095 条样式规则。任何其他调用都会导致错误。

要以跨浏览器的方式向样式表添加规则，可以使用以下方法。它接受四个参数：要添加到的样式表，后跟与 addRule() 相同的三个参数，如以下示例所示：

```javascript
function insertRule(sheet, selectorText, cssText, position) {
 if (sheet.insertRule){
 sheet.insertRule(selectorText + "{" + cssText + "}", position);
 } else if (sheet.addRule){
 sheet.addRule(selectorText, cssText, position);
 }
}
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_441_0.png)

CSSRulesExample2.htm

然后可以按以下方式调用此函数：

```javascript
insertRule(document.styleSheets[0], "body", "background-color: silver", 0);
```

虽然以这种方式添加规则是可能的，但当要添加的规则数量较大时，这很快就会变得繁琐。在这种情况下，最好使用第 10 章中讨论的动态样式加载技术。

## 删除规则

从样式表中删除规则的 DOM 方法是 deleteRule()，它接受一个参数：要删除的规则的索引。要删除样式表中的第一条规则，可以使用以下代码：

```javascript
sheet.deleteRule(0); //DOM method
```

Internet Explorer 8 及更早版本支持一个名为 removeRule() 的方法，用法相同，如下所示：

```javascript
sheet.removeRule(0); //IE only
```

以下函数以跨浏览器的方式处理删除规则。第一个参数是要操作的样式表，第二个参数是要删除的索引，如以下示例所示：

```javascript
function deleteRule(sheet, index) {
 if (sheet.deleteRule){
 sheet.deleteRule(index);
 } else if (sheet.removeRule){
 sheet.removeRule(index);
 }
}
```

此函数可按以下方式使用：

```javascript
deleteRule(document.styleSheets[0], 0);
```

与添加规则一样，删除规则在 Web 开发中并不常见，应谨慎使用，因为 CSS 的级联效应可能会受到影响。

## 元素尺寸

以下属性和方法不属于 DOM Level 2 Style 规范，但仍然与 HTML 元素上的样式相关。DOM 并未描述确定页面上元素实际尺寸的方法。Internet Explorer 首先引入了几个属性，将尺寸信息公开给开发人员。这些属性现在已被所有主要浏览器采用。

### 偏移尺寸

第一组属性涉及偏移尺寸，它包含元素在屏幕上占用的所有可视空间。元素在页面上的可视空间由其高度和宽度组成，包括所有内边距、滚动条和边框（但不包括外边距）。以下四个属性用于检索偏移尺寸：

- offsetHeight — 元素占用的垂直空间量（以像素为单位），包括其高度、水平滚动条的高度（如果可见）、顶部边框高度和底部边框高度。
- offsetLeft — 元素外部左边框与包含元素内部左边框之间的像素数。
- offsetTop — 元素外部顶部边框与包含元素内部顶部边框之间的像素数。
- offsetWidth — 元素占用的水平空间量，包括其宽度、垂直滚动条的宽度（如果可见）、左边框宽度和右边框宽度。

offsetLeft 和 offsetTop 属性与包含元素相关，该元素存储在 offsetParent 属性中。offsetParent 不一定与 parentNode 相同。例如，<td> 元素的 offsetParent 是其祖先 <table> 元素，因为 <table> 是层次结构中第一个提供尺寸的元素。图 12-1 说明了这些属性表示的各种尺寸。

