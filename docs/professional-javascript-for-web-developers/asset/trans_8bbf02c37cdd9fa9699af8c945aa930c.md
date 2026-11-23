

如果没有可用的 XML 解析器，则该函数会直接抛出一个错误，指示无法继续。

此函数可用于解析任何 XML 字符串，并且应始终包装在 try-catch 语句中，以防发生解析错误。示例如下：

![](img/aa3758c8bb399783ef1ddf650540c2c3_691_0.png)

```
var xmldom = null;
try {
  xmldom = parseXml("<root><child/></root>");
  catch (ex) {
  alert(ex.message);
  }
}
//further processing
```

CrossBrowserXmlExample01.htm

对于 XML 序列化，可以遵循相同的过程来编写在四大主流浏览器中都能工作的函数。例如：

```
function serializeXml(xmldom) {
  if (typeof XMLSerializer != "undefined") {
    return (new XMLSerializer()).serializeToString(xmldom);
  } else if (typeof xmldom.xml != "undefined") {
    return xmldom.xml;
  } else {
    throw new Error("Could not serialize XML DOM.");
  }
}
```

CrossBrowserXmlExample02.htm

serializeXml() 函数接受一个参数，即要序列化的 XML DOM 文档。与 parseXml() 函数一样，第一步是检查最广泛可用的解决方案，即 XMLSerializer。如果该类型可用，则使用它来返回文档的 XML 字符串。由于 ActiveX 方法仅使用 xml 属性，因此函数会专门检查该属性。如果这三次尝试均失败，则该方法会抛出一个错误，指示无法进行序列化。通常，如果使用适合浏览器的 XML DOM 对象，序列化尝试不应失败，因此没有必要将 serializeXml() 的调用包装在 try-catch 中。相反，您可以直接使用以下代码：

```
var xml = serializeXml(xmldom);
```

请注意，由于序列化逻辑的差异，不同浏览器之间可能无法获得完全相同的序列化结果。

## 浏览器中的 XPath 支持

XPath 是为在 DOM 文档中定位特定节点而创建的一种方式，因此对 XML 处理至关重要。直到 DOM 第 3 级 引入了 DOM 第 3 级 XPath 建议，XPath 的 API 才成为规范的一部分。许多浏览器选择实现此规范，但 Internet Explorer 决定以自己的方式实现支持。

## DOM 第 3 级 XPath

DOM 第 3 级 XPath 规范定义了用于在 DOM 中评估 XPath 表达式的接口。要确定浏览器是否支持 DOM 第 3 级 XPath，请使用以下 JavaScript 代码：

```
var supportsXPath = document.implementation.hasFeature('XPath', '3.0');
```

虽然规范中定义了多种类型，但最重要的是 XPathEvaluator 和 XPathResult。XPathEvaluator 用于在特定上下文中评估 XPath 表达式。该类型具有以下三个方法：

- `createExpression(expression, nsresolver)` — 将 XPath 表达式及其伴随的命名空间信息计算为 XPathExpression（即查询的编译版本）。如果同一查询将多次运行，这非常有用。

- `createNSResolver(node)` — 基于 node 的命名空间信息创建一个新的 XPathNSResolver 对象。在针对使用命名空间的 XML 文档进行评估时，需要 XPathNSResolver 对象。

- `evaluate(expression, context, nsresolver, type, result)` — 在给定上下文和特定命名空间信息下评估 XPath 表达式。附加参数指示应如何返回结果。

在 Firefox、Safari、Chrome 和 Opera 中，Document 类型通常通过 XPathEvaluator 接口实现。因此，您可以创建 XPathEvaluator 的新实例，或使用 Document 实例上的方法（适用于 XHTML 和 HTML 文档）。

在三个方法中，evaluate() 使用最频繁。该方法接受五个参数：XPath 表达式、上下文节点、命名空间解析器、要返回的结果类型，以及用于填充结果的 XPathResult 对象（通常为 null，因为结果也作为函数值返回）。第三个参数（即命名空间解析器）仅在 XML 代码使用 XML 命名空间时才需要。如果未使用命名空间，则应将其设置为 null。第四个参数（即要返回的结果类型）是以下 10 个常量值之一：

- `XPathResult.ANY_TYPE` — 返回 XPath 表达式的数据类型。

- `XPathResult.NUMBER_TYPE` — 返回数字值。

- `XPathResult.STRING_TYPE` — 返回字符串值。

- `XPathResult.BOOLEAN_TYPE` — 返回布尔值。

- `XPathResult.UNORDERED_NODE_ITERATOR_TYPE` — 返回匹配节点的节点集，但顺序可能与文档中节点的顺序不一致。

- `XPathResult.ORDERED_NODE_ITERATOR_TYPE` — 按节点在文档中出现的顺序返回匹配节点的节点集。这是最常用的结果类型。

- `XPathResult.UNORDERED_NODE_SNAPSHOT_TYPE` — 返回节点集快照，捕获文档外部的节点，以便后续对文档的修改不会影响该节点集。节点集中的节点不一定与它们在文档中出现的顺序相同。

- `XPathResult.ORDERED_NODE_SNAPSHOT_TYPE` — 返回节点集快照，捕获文档外部的节点，以便后续对文档的修改不会影响结果集。结果集中的节点与它们在文档中出现的顺序相同。

- `XPathResult.ANY_UNORDERED_NODE_TYPE` — 返回匹配节点的节点集，但顺序可能与文档中节点的顺序不一致。

- `XPathResult.FIRST_ORDERED_NODE_TYPE` — 返回仅包含一个节点的节点集，即文档中的第一个匹配节点。

![](img/aa3758c8bb399783ef1ddf650540c2c3_693_0.png)

您指定的结果类型决定了如何检索结果值。典型示例如下：

```javascript
var result = xmldom.evaluate("employee/name", xmldom.documentElement, null,
    XPathResult.ORDERED_NODE_ITERATOR_TYPE, null);
if (result != null) {
    var element = result.iterateNext();
    while (element) {
        alert(element.tagName);
        node = result.iterateNext();
    }
}
```

此示例使用 XPathResult.ORDERED_NODE_ITERATOR_TYPE 结果类型，这是最常用的结果类型。如果没有节点匹配 XPath 表达式，evaluate() 返回 null；否则，它返回一个 XPathResult 对象。XPathResult 具有用于检索特定类型结果的属性和方法。如果结果是节点迭代器，无论是有序还是无序，都必须使用 iterateNext() 方法来检索结果中的每个匹配节点。当没有更多匹配节点时，iterateNext() 返回 null。

如果您指定快照结果类型（有序或无序），则必须使用 snapshotItem() 方法和 snapshotLength 属性，如以下示例所示：

```javascript
var result = xmldom.evaluate("employee/name", xmldom.documentElement, null,
    XPathResult.ORDERED_NODE_SNAPSHOT_TYPE,
    null);
if (result != null) {
    for (var i=0, len=result.snapshotLength; i < len; i++) {
        alert(result.snapshotItem(i).tagName);
    }
}
```

在此示例中，snapshotLength 返回快照中的节点数，snapshotItem() 返回快照中给定位置的节点（类似于 NodeList 中的 length 和 item()）。

### 单节点结果

XPathResult.FIRST_ORDERED_NODE_TYPE 结果返回第一个匹配节点，可通过结果的 singleNodeValue 属性访问。例如：

```javascript
var result = xmldom.evaluate("employee/name*", xmldom.documentElement, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null);
if (result != null) {
  alert(result.singleNodeValue.tagName);
}
```

与其他查询一样，当没有匹配节点时，evaluate() 返回 null。如果返回了节点，则使用 singleNodeValue 属性访问它。XPathResult.FIRST_ORDERED_NODE_TYPE 也是如此。

### 简单类型结果

同样可以使用 XPathResult 的 Boolean、number 和 string 类型从 XPath 中检索简单的非节点数据类型。这些结果类型分别使用 booleanValue、numberValue 和 stringValue 属性返回单个值。对于 Boolean 类型，如果至少有一个节点匹配 XPath 表达式，则评估通常返回 true，否则返回 false。请考虑以下示例：

```javascript
var result = xmldom.evaluate("employee/name*", xmldom.documentElement, null, XPathResult.BOOLEAN_TYPE, null);
alert(result.booleanValue);
```

在此示例中，如果有任何节点匹配 "*employee/name*"，则 booleanValue 属性等于 true。对于 number 类型，XPath 表达式必须使用返回数字的 XPath 函数，例如 count()。它计算匹配给定模式的所有节点。示例如下：

```javascript
var result = xmldom.evaluate("count(employee/name)", xmldom.documentElement, null, XPathResult.NUMBER_TYPE, null);
alert(result.numberValue);
```

