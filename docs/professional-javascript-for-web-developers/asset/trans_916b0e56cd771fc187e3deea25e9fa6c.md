

E4X 还添加了一个名为 isXMLName() 的全局函数，它接受一个字符串，如果名称是元素或属性的有效本地名称，则返回 true。这为开发人员提供了便利，他们可能正在使用未知的字符串数据来构建 XML 数据结构。示例如下：

```
alert(isXMLName("color")); //true
alert(isXMLName("hello world")); //false
```

如果不确定用作本地名称的字符串的来源，最好先使用 isXMLName() 来确定该字符串是否有效或是否会导致错误。

对标准 ECMAScript 的最后一项更改是 typeof 运算符。当用于 XML 对象或 XMLList 对象时，typeof 返回字符串 "xml"。这与用于其他对象时不同，此时它返回 "object"，如下所示：

```
var xml = new XML();
var list = new XMLList();
var object = {};

alert(typeof xml); //"xml"
alert(typeof list); //"xml"
alert(typeof object); //"object"
```

在大多数情况下，没有必要区分 XML 和 XMLList 对象。由于这两种类型在 E4X 中都被视为原始类型，因此也无法使用 instanceof 运算符来做出此区分。

## 启用完整的 E4X

由于 E4X 与标准 JavaScript 在许多方面有所不同，Firefox 仅启用在 E4X 与其他代码混合时效果最好的部分。要完全启用 E4X，需要将 <script> 标签的 type 属性设置为 "text/javascript;e4x=1"，如示例所示：

```
<script type="text/javascript;e4x=1" src="e4x_file.js"></script>
```

打开此开关后，将启用完整的 E4X 支持，包括对 E4X 字面量中嵌入注释和 CDATA 部分的正确解析。在未启用完整 E4X 的情况下使用注释和/或 CDATA 部分会导致语法错误。

## 摘要

ECMAScript for XML (E4X) 是 ECMA-357 规范中定义的 ECMAScript 扩展。E4X 的目的是提供用于处理 XML 数据的语法，使其更像标准 ECMAScript。E4X 具有以下特点：

- 与 DOM 不同，只有一种类型用于表示 XML 中存在的所有不同节点类型。
- XML 对象封装了所有节点所需的数据和行为。要表示多个节点的集合，规范定义了 XMLList 对象。
- 其他两种类型 Namespace 和 QName 分别用于表示命名空间和限定名。

E4X 按以下方式更改标准 ECMAScript 语法，以便更轻松地查询 XML 结构：

- 使用两个点 (..) 表示应匹配所有后代，而使用 @ 字符表示应返回一个或多个属性。
- 星号字符 (*) 表示通配符，可以匹配给定类型的任何节点。
- 所有这些查询也可以通过一系列执行相同操作的方法来完成。

到 2011 年底，Firefox 是唯一支持 E4X 的浏览器。尽管其他浏览器厂商均未承诺实现 E4X，但它已通过 BEA Workshop for WebLogic 和 Yahoo! 的 YQL 在服务器端获得了一定的流行度。

## JSON

### 本章内容？

- 了解 JSON 语法
- JSON 解析
- JSON 序列化

曾几何时，XML 是在 Internet 上传输结构化数据的事实标准。第一代 Web 服务在很大程度上基于 XML，突出了其面向服务器到服务器通信的目标。然而，XML 并非没有批评者。有些人认为该语言过于冗长和多余。出现了几种解决方案来应对这些问题，但 Web 已经开始朝着新方向发展。

Douglas Crockford 于 2006 年首次将 JavaScript Object Notation (JSON) 规范化为 IETF RFC 4627，尽管它早在 2001 年就已被使用。JSON 是 JavaScript 的严格子集，利用 JavaScript 中的几种模式来表示结构化数据。Crockford 提出 JSON 作为在 JavaScript 中访问结构化数据的 XML 更好替代方案，因为它可以直接传递给 eval() 且不需要创建 DOM。

关于 JSON 最需要理解的是它是一种数据格式，而不是编程语言。JSON 不是 JavaScript 的一部分，尽管它们共享语法。JSON 也不仅由 JavaScript 使用，因为它是一种数据格式。许多编程语言中都有可用的解析器和序列化器。

### 语法

JSON 语法允许表示三种类型的值：

- 简单值 — 字符串、数字、布尔值和 null 都可以在 JSON 中使用与 JavaScript 相同的语法表示。特殊值 undefined 不受支持。
- 对象 — 第一个复杂数据类型，对象表示有序键值对。每个值可以是原始类型或复杂类型。
- 数组 — 第二个复杂数据类型，数组表示可通过数字索引访问的有序值列表。值可以是任何类型，包括简单值、对象甚至其他数组。

JSON 中没有变量、函数或对象实例。JSON 全是关于表示结构化数据，尽管它与 JavaScript 共享语法，但不应与 JavaScript 范式混淆。

### 简单值

在最简单的形式中，JSON 表示少量简单值。例如，以下是有效的 JSON：

```
5
```

这是表示数字 5 的 JSON。同样，以下也是表示字符串的有效 JSON：

```
"Hello world!"
```

JavaScript 字符串和 JSON 字符串之间的巨大区别在于，JSON 字符串必须使用双引号才能有效（单引号会导致语法错误）。

布尔值和 null 作为独立的 JSON 是有效的。然而，在实践中，JSON 最常用于表示更复杂的数据结构，其中简单值只是整体信息的一部分。

### 对象

对象使用对象字面量表示法的轻微修改来表示。JavaScript 中的对象字面量如下所示：

```
var person = {
    name: "Nicholas",
    age: 29
};
```

虽然这是开发人员创建对象字面量的标准方式，但 JSON 中使用的是带引号的属性格式。以下与前面的示例完全相同：

```
var object = {
    "name": "Nicholas",
    "age": 29
};
```

此对象的 JSON 表示形式如下：

```
{
	"name": "Nicholas",
	"age": 29
}
```

与 JavaScript 示例有几点不同。首先，没有变量声明（JSON 中不存在变量）。其次，没有尾随分号（不需要，因为这不是 JavaScript 语句）。再次强调，属性名称周围的引号是有效 JSON 所必需的。值可以是任何简单值或复杂值，允许您在对象中嵌入对象，例如：

```
{
	"name": "Nicholas",
	"age": 29,
	"school": {
		"name": "Merrimack College",
		"location": "North Andover, MA"
	}
}
```

此示例将学校信息嵌入顶级对象。尽管有两个名为“name”的属性，但它们位于两个不同的对象中，因此是允许的。您确实希望避免在同一对象中拥有两个同名属性。

与 JavaScript 不同，JSON 中的对象属性名称必须始终加双引号。手动编写 JSON 时缺少这些双引号或使用单引号是常见错误。

### 数组

JSON 中的第二种复杂类型是数组。数组在 JSON 中使用 JavaScript 的数组字面量表示法表示。例如，这是 JavaScript 中的数组：

```
var values = [25, "hi", true];
```

您可以使用类似的语法在 JSON 中表示同一个数组：

```
[25, "hi", true]
```

再次注意没有变量或分号。数组和对象可以一起用于表示更复杂的数据集合，例如：

```
{
	"title": "Professional JavaScript",
	"authors": [
		"Nicholas C. Zakas"
	],
	edition: 3,
	year: 2011
}
```

