

![](img/3870a92c21cd6c467f898ec70773caaf_316_0.png)

## 父级和子级

如你已所学，每个 JavaScript 对象都可以有一个父级——包含它的对象——也可以有子级——它包含的对象。DOM 使用相同的术语：

在图 15.4 中，document 对象是其余对象的父对象，且自身没有父对象。html 对象是 head 和 body 对象的父级，而 h1 和 p 对象是 body 对象的子级。

文本节点的工作方式略有不同。段落中的实际文本本身就是一个节点，并且是 p 对象的子级。同样，<h1> 标签内的文本是 h1 对象的子级。

## 同级

DOM 还用另一个术语来组织对象：同级。正如你所料，这指的是具有相同父级的对象——换句话说，DOM 对象树中处于同一层级的对象。

在图 15.4 中，h1 和 p 对象是同级，因为它们都是 body 对象的子级。同样，head 和 body 对象是在 html 对象下的同级。

## 使用 DOM 节点

如你所见，DOM 将网页中的对象组织成树状结构。这棵树中的每个节点（对象）都可以在 JavaScript 中访问。在接下来的章节中，你将学习如何使用节点的属性和方法来管理它们。

> 注意
> 以下章节仅描述节点最重要的属性和方法，以及当前浏览器支持的属性和方法。有关可用属性的完整列表，请参阅 W3C 的 DOM 规范：http://www.w3.org/TR/DOM-Level-2/。

### 基本节点属性

你已经使用过节点的 style 属性来更改其样式表值。每个节点还有一些基本属性，你可以检查或设置。这些属性包括：

- `nodeName` 是节点的名称（不是 ID）。对于基于 HTML 标签的节点，例如 `<p>` 或 `<body>`，名称是标签名：p 或 body。对于 document 节点，名称是一个特殊代码：#document。同样，文本节点的名称是 #text。
- `nodeType` 是描述节点类型的整数：1 表示普通 HTML 标签，3 表示文本节点，9 表示 document 节点。
- `nodeValue` 是文本节点中包含的实际文本。此属性对其他类型的节点无效。
- `innerHTML` 是任何节点的 HTML 内容。你可以向此属性分配包含 HTML 标签的值，并动态更改节点的 DOM 子对象。

> 注意
> innerHTML 属性不是 W3C DOM 规范的一部分。但是，主流浏览器都支持它，而且它通常是更改页面内容的最简单方法。你也可以通过删除和创建节点（如后文所述）以更标准的方式完成此操作。

### 节点关系属性

除了前面描述的基本属性之外，每个节点还有一些描述其与其他节点关系的属性。这些属性包括：

- `firstChild` 是节点的第一个子对象。对于包含文本的节点（例如 h1 或 p），包含实际文本的文本节点是第一个子级。
- `lastChild` 是节点的最后一个子对象。
- `childNodes` 是包含节点所有子节点的数组。你可以使用循环配合此数组来处理给定节点下的所有节点。
- `previousSibling` 是当前节点之前的同级（同一层级的节点）。
- `nextSibling` 是当前节点之后的同级。

> 注意
> 请记住，与所有 JavaScript 对象和属性一样，此处描述的节点属性和函数区分大小写。请务必按所示内容准确输入。

## Document 方法

document 节点本身有几个你可能会觉得有用的方法。你已经使用过其中一个方法 getElementById，通过 ID 属性引用 DOM 对象。document 节点的方法包括：

- getElementById(id) 返回带有指定 id 属性的元素。
- getElementsByTagName(tag) 返回带有指定标签名的所有元素的数组。你可以使用通配符 * 返回包含文档中所有节点的数组。
- createTextNode(text) 创建一个包含指定文本的新文本节点，然后你可以将其添加到文档中。
- createElement(tag) 为指定标签创建一个新 HTML 元素。与 createTextNode 类似，你需要在创建元素后将其添加到文档中。你可以通过更改其子对象或 innerHTML 属性来为元素分配内容。

## 节点方法

页面中的每个节点都有若干可用方法。哪些方法有效取决于节点在页面中的位置以及它是否有父级或子级节点。这些方法包括：

- appendChild(new) 在对象的所有现有节点之后追加指定的新节点。
- insertBefore(new, old) 在指定的旧子节点之前插入指定的新子节点，旧子节点必须已存在。
- replaceChild(new, old) 用新节点替换指定的旧子节点。
- removeChild(node) 从对象的子级集合中移除一个子节点。
- hasChildNodes() 如果对象有一个或多个子节点，则返回布尔值 true；如果没有子节点，则返回 false。
- cloneNode() 创建现有节点的副本。如果提供 true 参数，副本还将包含原始节点的任何子节点。

## 创建可定位元素（图层）

现在你对 DOM 的结构有了一定了解，应该能够开始思考如何控制网页中的任何元素，例如段落或图像。例如，你可以使用 DOM 更改元素的位置、可见性和其他属性。

在 W3C DOM 和 CSS2 标准出现之前，你只能重新定位图层，即使用专有标签定义的特殊元素组。虽然现在可以定位任何元素，但在许多情况下，将元素分组处理仍然很有用。

你可以使用 <div> 或 <span> 标签有效地创建图层，即一组可以作为一个整体控制的 HTML 对象，你在本书前面部分已经学习过这些标签。

要使用 <div> 创建图层，请将图层内容放在两个分区标签之间，并在 <div> 标签的 style 属性中指定图层属性。下面是一个简单示例：

```
<div id="layer1" style="position:absolute; left:100px; top:100px">
<p>This is the content of the layer.</p>
</div>
```

此代码定义了名为 layer1 的图层。这是一个可移动图层，位于浏览器窗口左上角向下 100 像素、向右 100 像素的位置。

你已经在本书第二部分和第三部分中学习过定位属性并见过它们的实际应用。这包括设置对象大小（例如 height 和 width）和位置（例如 absolute 或 relative）、对象可见性以及对象背景和边框。本章剩余的示例将使用与你在本书中已见过的 HTML 和 CSS 类似的内容，但将向你展示基于 JavaScript 的 DOM 交互实际效果。

> 注意
>
> 如前几章所学，你可以在 <style> 图层块、外部样式表、与 HTML 标签关联的 HTML style 属性中指定 CSS 属性（例如 position 属性和其他图层属性），或使用 JavaScript 控制这些属性。此处显示的代码片段使用 style 属性中的属性，而不是 <style> 块，因为它是示例的片段，而非完整代码清单。

## 使用 JavaScript 控制定位

使用上一节中的代码片段，你将看到如何使用 JavaScript 控制对象定位属性的示例。下面是我们的示例图层（一个 <div>）：

```
<div id="layer1" style="position:absolute; left:100px; top:100px">
<p>This is the content of the layer.</p>
</div>
```

要使用 JavaScript 在页面中上下移动此图层，可以更改其 style.top 属性。例如，以下语句将图层从其原始位置向下移动 100 像素：

```
var obj = document.getElementById("layer1");
obj.style.top += 200;
```

document.getElementById() 方法返回与图层的 <div> 标签对应的对象，第二条语句将对象的 top 定位属性设置为 200px；你也可以将这两条语句合并为一条：

```
document.getElementById("layer1").style.top = 200;
```

这只是为图层设置 style.top 属性，而不为图层对象分配变量。

注意 某些 CSS 属性（例如 text-indent 和 border-color）的名称中包含连字符。在 JavaScript 中使用这些属性时，你需要合并带连字符的部分并使用大写字母：textIndent 和 borderColor。

现在让我们创建一个定义图层的 HTML 文档，并将其与脚本结合，以便使用按钮移动、隐藏或显示图层。清单 15.4 显示了定义按钮和图层的 HTML 文档。脚本本身（position.js）将在清单 15.5 中介绍。

## 清单 15.4. 可移动图层示例的 HTML 文档

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Positioning Elements with JavaScript</title>
<script type="text/javascript" src="position.js"></script>
<style type="text/css">
#buttons {
text-align:center;
}
#square {
position:absolute;
top: 150px;
left: 100px;
width: 200px;
height: 200px;
border: 2px solid black;
padding: 10px;
background-color: #0e0e0e;
}
```

