
## 对 Node 的更改

在 DOM Level 2 中，Node 类型演进为包含以下命名空间特定属性：

- localName — 不带命名空间前缀的节点名。
- namespaceURI — 节点的命名空间 URI，若未指定则为 null。
- prefix — 命名空间前缀，若未指定则为 null。

当节点使用命名空间前缀时，nodeName 等价于 prefix + ":" + localName。请参考以下示例：

```xml
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Example XHTML page</title>
</head>
<body>
<s:svg xmlns:s="http://www.w3.org/2000/svg" version="1.1"
viewBox="0 0 100 100" style="width:100%; height:100%">
<s:rect x="0" y="0" width="100" height="100" style="fill:red" />
</s:svg>
</body>
</html>
NamespaceExample.xml
```

对于 <html> 元素，localName 和 tagName 均为 "html"，namespaceURI 为 "http://www.w3.org/1999/xhtml"，prefix 为 null。对于 <s:svg> 元素，localName 为 "svg"，tagName 为 "s:svg"，namespaceURI 为 "http://www.w3.org/2000/svg"，prefix 为 "s"。

DOM Level 3 更进一步，引入了以下用于处理命名空间的方法：

- isDefaultNamespace(namespaceURI) — 当指定的 namespaceURI 是节点的默认命名空间时，返回 true。
- lookupNamespaceURI(prefix) — 返回给定前缀的命名空间 URI。
- lookupPrefix(namespaceURI) — 返回给定命名空间 URI 的前缀。

在前面的示例中，可以执行以下代码：

```javascript
alert(document.body.isDefaultNamespace("http://www.w3.org/1999/xhtml")); //true
//assume svg contains a reference to <s:svg>
alert(svg.lookupPrefix("http://www.w3.org/2000/svg")); //"s"
alert(svg.lookupNamespaceURI("s")); //"http://www.w3.org/2000/svg"
```

这些方法在你持有某个节点的引用，但不知道其与文档其余部分关系时，主要很有用。

## 对 Document 的更改

在 DOM Level 2 中，Document 类型变更为包含以下命名空间特定方法：

- createElementNS(namespaceURI, tagName) — 使用 namespaceURI 指示的命名空间，创建带有给定 tagName 的新元素。
- createAttributeNS(namespaceURI, attributeName) — 使用 namespaceURI 指示的命名空间，创建新的属性节点。
- getElementsByTagNameNS(namespaceURI, tagName) — 返回带有给定 tagName 且属于 namespaceURI 指示命名空间的元素 NodeList。

使用这些方法时，需传入要使用的命名空间 URI（而非命名空间前缀），如以下示例所示。

```javascript
// create a new SVG element
var svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
//create new attribute for a random namespace
var att = document.createAttributeNS("http://www.somewhere.com", "random");
//get all XHTML elements
var elems = document.getElementsByTagNameNS("http://www.w3.org/1999/xhtml", "*");
```

仅当给定文档中存在两个或更多命名空间时，才需要这些命名空间特定方法。

## 对 Element 的更改

DOM Level 2 Core 中对 Element 的更改大多与属性相关。引入了以下新方法：

- getAttributeNS(namespaceURI, localName) — 获取 namespaceURI 表示的命名空间中名为 localName 的属性。
- getAttributeNodeNS(namespaceURI, localName) — 获取 namespaceURI 表示的命名空间中名为 localName 的属性节点。
- getElementsByTagNameNS(namespaceURI, tagName) — 返回属于 namespaceURI 指示命名空间且带有给定 tagName 的后代元素 NodeList。
- hasAttributeNS(namespaceURI, localName) — 判断元素是否拥有 namespaceURI 表示的命名空间中名为 localName 的属性。注：DOM Level 2 Core 还添加了用于不带命名空间场景的 hasAttribute() 方法。
- removeAttributeNS(namespaceURI, localName) — 移除 namespaceURI 表示的命名空间中名为 localName 的属性。
- setAttributeNS(namespaceURI, qualifiedName, value) — 设置 namespaceURI 表示的命名空间中名为 qualifiedName 且值为 value 的属性。
- setAttributeNodeNS(attrNode) — 设置 namespaceURI 表示的命名空间中的属性节点。

这些方法的行为与其 DOM Level 1 对应方法相同，唯一的区别是第一个参数始终是命名空间 URI（setAttributeNS() 除外）。

## 对 NamedNodeMap 的更改

NamedNodeMap 类型也引入了以下用于处理命名空间的方法。由于属性由 NamedNodeMap 表示，这些方法大多适用于属性。

- getNamedItemNS(namespaceURI, localName) — 获取 namespaceURI 表示的命名空间中名为 localName 的项。
- removeNamedItemNS(namespaceURI, localName) — 移除 namespaceURI 表示的命名空间中名为 localName 的项。
- setNamedItemNS(node) — 添加 node，该节点应已应用命名空间信息。

这些方法很少使用，因为属性通常直接从元素访问。

## 其他更改

DOM Level 2 Core 对 DOM 的各个部分做了一些其他次要更改。这些更改与 XML 命名空间无关，更多是为了确保 API 的健壮性和完整性。

## 对 DocumentType 的更改

DocumentType 类型添加了三个新属性：publicId、systemId 和 internalSubset。publicId 和 systemId 属性表示 doctype 中易于获取但使用 DOM Level 1 无法访问的数据。请参考以下 HTML doctype：

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
```

在此 doctype 中，publicId 为 "-//W3C//DTD HTML 4.01//EN"，systemId 为 "http://www.w3.org/TR/html4/strict.dtd"。支持 DOM Level 2 的浏览器应能运行以下 JavaScript 代码：

```javascript
alert(document.doctype.publicId);
alert(document.doctype.systemId);
```

在网页中极少（如果有的话）需要访问此信息。

internalSubset 属性用于访问包含在 doctype 中的任何附加定义，如以下示例所示：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"
[<!ELEMENT name (#PCDATA)> ]>
```

对于此代码，document.doctype.internalSubset 返回 "<!ELEMENT name (#PCDATA)>"。内部子集在 HTML 中很少使用，在 XML 中稍微常见一些。

## 对 Document 的更改

Document 上唯一与命名空间无关的新方法是 importNode()。此方法的目的是从另一个文档获取节点并将其导入新文档，以便将其添加到文档结构中。请记住，每个节点都有一个 ownerDocument 属性，指示其所属文档。如果调用 appendChild() 等方法并传入具有不同 ownerDocument 的节点，将会发生错误。对来自不同文档的节点调用 importNode() 会返回由相应文档拥有的节点的新版本。

importNode() 方法类似于元素上的 cloneNode() 方法。它接受两个参数：要克隆的节点，以及一个布尔值，指示是否也应复制子节点。结果是适合在文档中使用的节点副本。示例如下：

```javascript
var newNode = document.importNode(oldNode, true); //import node and all children
document.body.appendChild(newNode);
```

此方法在 HTML 文档中不常用；它在 XML 文档中使用更频繁（第 18 章将进一步讨论）。

DOM Level 2 Views 添加了一个名为 defaultView 的属性，它是指向拥有给定文档的窗口（或框架）的指针。Views 规范未提供其他视图何时可用的详细信息，因此这是唯一添加的属性。defaultView 属性在所有浏览器中都受支持（Internet Explorer 8 及更早版本除外）。还有一个名为 parentWindow 的等效属性，它在 Internet Explorer 8 及更早版本以及 Opera 中受支持。因此，要确定文档的拥有窗口，可以使用以下代码：

```javascript
var parentWindow = document.defaultView || document.parentWindow;
```

除了此方法和属性之外，DOM Level 2 Core 中的 document.implementation 对象还有一些更改，形式为两个新方法：createDocumentType() 和 createDocument()。createDocumentType() 方法用于创建新的 DocumentType 节点，接受三个参数：doctype 的名称、publicId 和 systemId。例如，以下代码创建一个新的 HTML 4.01 Strict doctype：

```javascript
var doctype = document.implementation.createDocumentType("html",
"//W3C//DTD HTML 4.01//EN",
"http://www.w3.org/TR/html4/strict.dtd");
```
