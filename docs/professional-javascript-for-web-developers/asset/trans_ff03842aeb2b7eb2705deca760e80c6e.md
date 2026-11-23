

- Node.TEXT_NODE (3)
- Node.CDATA_SECTION_NODE (4)
- Node.ENTITY_REFERENCE_NODE (5)
- Node.ENTITY_NODE (6)
- Node.PROCESSING_INSTRUCTION_NODE (7)
- Node.COMMENT_NODE (8)
- Node.DOCUMENT_NODE (9)
- Node.DOCUMENT_TYPE_NODE (10)
- Node.DOCUMENT_FRAGMENT_NODE (11)
- Node.NOTATION_NODE (12)

节点的类型可以通过与其中一个常量进行比较来轻松确定，如下所示：

```
if (someNode.nodeType == Node.ELEMENT_NODE) { //won't work in IE < 9
    alert("Node is an element.");
}
```

此示例将 someNode.nodeType 与 Node.ELEMENT_NODE 常量进行比较。如果两者相等，则表示 someNode 实际上是一个元素。不幸的是，由于 Internet Explorer 8 及更早版本未公开 Node 类型构造函数，此代码会导致错误。为了跨浏览器兼容性，最好将 nodeType 属性与数值进行比较，如下所示：

```
if (someNode.nodeType == 1) { //works in all browsers
    alert("Node is an element.");
}
```

并非所有节点类型都在 Web 浏览器中受支持。开发人员最常使用元素节点和文本节点。每种节点类型的支持级别和用法将在本章后面讨论。

## nodeName 和 nodeValue 属性

nodeName 和 nodeValue 两个属性可提供有关节点的特定信息。这些属性的值完全取决于节点类型。在使用这些值之前，最好始终先测试节点类型，如下面的代码所示：

```
if (someNode.nodeType == 1) {
    value = someNode.nodeName; //will be the element's tag name
}
```

在此示例中，会检查节点类型以查看节点是否为元素。如果是，则将 nodeName 值赋给一个变量。对于元素，nodeName 始终等于元素的标签名，而 nodeValue 始终为 null。

## 节点关系

文档中的所有节点都与其他节点存在关系。这些关系以传统的家庭关系来描述，仿佛文档树是一棵家谱树。在 HTML 中，<body> 元素被视为 <html> 元素的子节点；同样，<html> 元素被视为 <body> 元素的父节点。<head> 元素被视为 <body> 元素的兄弟节点，因为它们共享相同的直接父节点，即 <html> 元素。

每个节点都有一个包含 NodeList 的 childNodes 属性。NodeList 是一种类数组对象，用于存储可通过位置访问的有序节点列表。请记住，NodeList 不是 Array 的实例，尽管其值可以使用括号表示法访问，并且存在 length 属性。NodeList 对象的独特之处在于，它们实际上是针对 DOM 结构运行的查询，因此更改会自动反映在 NodeList 对象中。人们常说，NodeList 是一个活生生的对象，而不是首次访问时所捕获的快照。

以下示例展示了如何通过括号表示法或使用 item() 方法访问存储在 NodeList 中的节点：

```
var firstChild = someNode.childNodes[0];
var secondChild = someNode.childNodes.item(1);
var count = someNode.childNodes.length;
```

请注意，使用括号表示法和使用 item() 方法都是可接受的做法，尽管大多数开发人员使用括号表示法，因为它与数组相似。还请注意，length 属性表示 NodeList 当时的节点数量。可以使用 Array.prototype.slice() 将 NodeList 对象转换为数组，这与之前讨论的 arguments 对象一样。请考虑以下示例：

```
//won't work in IE8 and earlier
var arrayOfNodes = Array.prototype.slice.call(someNode.childNodes, 0);
```

这在所有浏览器中都有效，但 Internet Explorer 8 及更早版本除外，这些版本会抛出错误，因为 NodeList 是作为 COM 对象实现的，因此无法在需要 JScript 对象的地方使用。要在 Internet Explorer 中将 NodeList 转换为数组，必须手动遍历其成员。以下函数在所有浏览器中都有效：

```
function convertToArray(nodes) {
    var array = null;
    try {
        array = Array.prototype.slice.call(nodes, 0); //non-IE and IE9+
    } catch (ex) {
        array = new Array();
        for (var i = 0, len = nodes.length; i < len; i++) {
            array.push(nodes[i]);
        }
    }
    return array;
}
```

convertToArray() 函数首先尝试以最简单的方式创建数组。如果抛出错误（在 Internet Explorer 8 及更早版本中会发生这种情况），则错误会被 try-catch 块捕获，并手动创建数组。这是另一种怪癖检测形式。

每个节点都有一个指向文档树中其父节点的 parentNode 属性。childNodes 列表中包含的所有节点都有相同的父节点，因此它们的 parentNode 属性都指向同一个节点。此外，childNodes 列表中的每个节点都被视为同一列表中其他节点的兄弟节点。可以通过使用 previousSibling 和 nextSibling 属性在列表中的一个节点导航到另一个节点。列表中的第一个节点的 previousSibling 属性值为 null，列表中的最后一个节点的 nextSibling 属性值也为 null，如下面的示例所示：

```
if (someNode.nextSibling == null) {
    alert("Last node in the parent's childNodes list.");
} else if (someNode.previousSibling == null) {
    alert("First node in the parent's childNodes list.");
}
```

请注意，如果只有一个子节点，则 nextSibling 和 previousSibling 都将为 null。

父节点与其第一个和最后一个子节点之间还存在另一种关系。firstChild 和 lastChild 属性分别指向 childNodes 列表中的第一个节点和最后一个节点。someNode.firstChild 的值始终等于 someNode.childNodes[0]，而 someNode.lastChild 的值始终等于 someNode.childNodes[someNode.childNodes.length-1]。如果只有一个子节点，则 firstChild 和 lastChild 指向同一个节点；如果没有子节点，则 firstChild 和 lastChild 都为 null。所有这些关系都有助于在文档结构中轻松地在节点之间导航。图 10-2 说明了这些关系。

![](img/aa3758c8bb399783ef1ddf650540c2c3_354_0.png)

有了所有这些关系，childNodes 属性更多是一种便利而非必需，因为可以简单地使用关系指针到达文档树中的任何节点。另一个便利方法是 hasChildNodes()，如果节点有一个或多个子节点，则返回 true，并且比查询 childNodes 列表的长度更高效。

每个节点都共享最后一种关系。ownerDocument 属性是指向表示整个文档的文档节点的指针。节点被视为由其创建所在的文档拥有（通常也是它们所在的文档），因为节点不能同时存在于两个或多个文档中。此属性提供了一种快速访问文档节点的方法，而无需遍历节点层次结构回到顶部。

> 并非所有节点类型都可以有子节点，尽管所有节点类型都继承自 Node。节点类型之间的差异将在本章后面讨论。

## 操作节点

由于所有关系指针都是只读的，因此有多种方法可用于操作节点。最常用的方法是 appendChild()，它将一个节点添加到 childNodes 列表的末尾。这样做会更新新添加节点、父节点以及 childNodes 列表中之前的最后一个子节点的所有关系指针。完成后，appendChild() 返回新添加的节点。以下是一个示例：

```
var returnedNode = someNode.appendChild(newNode);
alert(returnedNode == newNode); //true
alert(someNode.lastChild == newNode); //true
```

如果传递给 appendChild() 的节点已经是文档的一部分，则它会从其先前位置移除并放置在新位置。尽管 DOM 树由一系列指针连接，但没有 DOM 节点可以在文档中存在于多个位置。因此，如果调用 appendChild() 并传入父节点的第一个子节点，如下面的示例所示，它最终将成为最后一个子节点：

```
//assume multiple children for someNode
var returnedNode = someNode.appendChild(someNode.firstChild);
alert(returnedNode == someNode.firstChild); //false
alert(returnedNode == someNode.lastChild); //true
```

当节点需要放置在 childNodes 列表中的特定位置，而不仅仅是末尾时，可以使用 insertBefore() 方法。insertBefore() 方法接受两个参数：要插入的节点和参考节点。要插入的节点将成为参考节点的前一个兄弟节点，并最终由该方法返回。如果参考节点为 null，则 insertBefore() 的行为与 appendChild() 相同，如本示例所示：

```
//insert as last child
var returnedNode = someNode.insertBefore(newNode, null);
alert(newNode == someNode.lastChild); //true
```

```
//insert as the new first child
var returnedNode = someNode.insertBefore(newNode, someNode.firstChild);
alert(returnedNode == newNode); //true
alert(newNode == someNode.firstChild); //true
```

```
//insert before last child
var returnedNode = someNode.insertBefore(newNode, someNode.lastChild);
alert(newNode == someNode.childNodes[someNode.childNodes.length-2]); //true
```

