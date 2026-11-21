

## 如何使用 XmlReader 类

要读取 XML 文档，可以使用图 22-7 中总结的 XmlReader 类。与 XmlWriter 类一样，XmlReader 类是一个抽象类。因此，要从该类创建对象，必须使用类中可用的静态 Create 方法。这样做时，必须以字符串形式提供 XML 文件的路径。此外，还可以可选地提供一个 XmlReaderSettings 对象，该对象包含要为 XmlReader 对象设置的任何设置。

例如，通常希望设置 XmlReaderSettings 对象的 IgnoreWhitespace 属性，以指示如何处理空白字符。空白字符是指影响 XML 文档外观但不影响其含义的空格、制表符和回车字符。为了简化处理 XML 数据的任务，通常将 IgnoreWhitespace 属性设置为 true。这样，XmlReader 对象将自动跳过 XML 文档中的空白字符，而无需编写代码来处理它们。

同样，通常希望将 XmlReaderSettings 对象的 IgnoreComments 属性设置为 true。这样，XmlReader 对象将自动跳过 XML 文档中的任何注释，而无需编写代码来处理它们。

要从 XML 文档读取数据，可以使用 XmlReader 类的各种 Read 方法。该类将 XML 文档视为一系列节点，可以使用基本的 Read 方法从文件中读取下一个节点。由于节点概念对读取 XML 数据非常重要，下一张图将详细描述它们，并引导你逐个节点读取简单的 XML 文档。目前，你只需要知道 XML 文档中的每个标记都被视为单独的节点，每个元素的内容也被视为单独的节点。但是，属性不被视为节点。相反，属性被视为起始标记节点的一部分。

调用 Read 方法时，XmlReader 从 XML 文档中获取下一个节点，并将该节点设为当前节点。然后，可以使用 XmlReader 的 NodeType、Name 或 Value 属性来检索节点的类型、名称或值。如果读取超过文档中的最后一个节点，EOF 属性将设置为 true。因此，可以使用此属性来判断是否已到达文件末尾。

实际上，可以通过仅使用 Read 方法一次读取文档的一个节点，使用 NodeType 属性确定刚刚读取的是什么类型的节点，并根据节点类型采取相应操作，来处理整个 XML 文档。

不过，XmlReader 还有几种其他方法可以简化解析 XML 文档的任务。例如，可以使用 ReadToDescendant 和 ReadToNextSibling 方法读取到要处理的元素。此外，可以使用 ReadElementContentAsString 和 ReadElementContentAsDecimal 方法从包含内容的元素中读取内容。

ReadStartElement 方法首先确认当前节点是起始标记。如果是，该方法会检查起始标记的名称是否与作为参数提供的名称匹配。如果满足这两个条件，该方法将读取下一个节点。否则，将抛出 XmlException。

## XmlReader 类的常用成员

| 索引器 | 说明 |
|---|---|
| `[name]` | 获取指定属性的值。如果当前元素没有该属性，则返回空字符串。 |

| 属性 | 说明 |
|---|---|
| `NodeType` | 返回 XmlNodeType 枚举的成员，指示当前节点的类型。 |
| `Name` | 获取当前节点的名称（如果节点有名称）。 |
| `Value` | 获取当前节点的值（如果节点有值）。 |
| `EOF` | 如果读取器已到达文件末尾，则返回 true 值。 |

| 方法 | 说明 |
|---|---|
| `Create(path)` | 使用指定的路径或文件名创建 XmlReader 对象的静态方法。 |
| `Create(path, settings)` | 使用指定的路径或文件名和指定的 XmlReaderSettings 对象创建 XmlReader 对象的静态方法。 |
| `Read()` | 读取下一个节点。 |
| `ReadStartElement(name)` | 检查当前节点是否为带有指定名称的起始标记，然后前进到下一个节点。 |
| `ReadEndElement()` | 检查当前节点是否为结束标记，然后前进到下一个节点。 |
| `ReadToDescendant(name)` | 如果找到指定的子孙元素，则此方法前进到该元素并返回 true 值。否则，它前进到当前元素的结束标记并返回 false 值。 |
| `ReadToNextSibling(name)` | 如果找到指定的同级元素，则此方法前进到该元素并返回 true 值。否则，它前进到当前元素的结束标记并返回 false 值。 |
| `ReadElementContentAsString()` | 读取当前元素，将内容作为字符串返回，并移过元素的结束标记。 |
| `ReadElementContentAsDecimal()` | 读取当前元素，将内容作为十进制值返回，并移过元素的结束标记。 |
| `Close()` | 关闭 XmlReader 并释放任何资源。 |

## XmlReaderSettings 类的常用属性

| 属性 | 说明 |
|---|---|
| `IgnoreWhitespace` | 获取或设置一个布尔值，指示是否忽略空白字符。如果设置为 false，则空白字符被视为节点。 |
| `IgnoreComments` | 获取或设置一个布尔值，指示是否忽略注释。 |

### 说明

- 如果这些方法遇到意外情况（例如下一个元素与指定名称不匹配），则其中一些方法会抛出 XmlException。

ReadEndElement 方法类似，但它检查当前节点是结束标记而不是起始标记，并且不检查元素名称。如果当前节点是结束标记，ReadEndElement 方法将读取下一个节点。否则，它会抛出 XmlException。

ReadElementContentAsString 方法读取简单内容元素（具有内容但没有子元素的元素），并将其内容节点作为字符串返回。但是，如果元素包含子元素而不是简单内容，则会抛出 XmlException。读取元素后，读取器会移过结束元素标记，以便定位到读取下一个元素。

ReadElementContentAsDecimal 方法的工作方式类似。但是，此方法还将元素中存储的内容从字符串转换为十进制值并返回该值。如果此方法无法将内容转换为十进制值，则会抛出 XmlException。

要读取属性，可以使用 XmlReader 对象的索引器。为此，请将属性名称作为字符串参数编写在方括号内。当然，这只有在当前节点具有指定名称的属性时才有效。

## XmlReader 类如何读取节点

要正确使用 XmlReader 类，需要准确了解它如何读取节点。为帮助你做到这一点，图 22-8 展示了一个简单的 XML 文档，并列出了该文档中包含的所有节点。尽管此文档只包含一个带有两个子元素的 Product 元素，但共有 12 个节点。

通过研究此图，你可以看到 XmlReader 类的方法如何读取节点。第一个节点是 XML 声明标记。第二个节点是注释。第三个节点是 Products 元素的起始标记。依此类推。

请注意，当到达 Product 元素的起始标记时，Code 属性可通过索引器使用。还要注意，Description 和 Price 子元素各使用三个节点：一个用于起始标记，一个用于内容，一个用于结束标记。

## XML 文档

```
<?xml version="1.0" encoding="utf-8"?>
<!---Product data--->
<Products>
  <Product Code="CS15">
    <Description>Murach's C# 2015</Description>
    <Price>56.50</Price>
  </Product>
</Products>
```

## 此文档中的 XML 节点

| NodeType | Name | 其他属性 |
| :--- | :--- | :--- |
| XmlDeclaration | xml | |
| Comment | | Value = "Product data" |
| Element | Products | |
| Element | Product | ["Code"] = "CS15" |
| Element | Description | |
| Text | | Value = "Murach's C# 2015" |
| EndElement | Description | |
| Element | Price | |
| Text | | Value = "56.50" |
| EndElement | Price | |
| EndElement | Product | |
| EndElement | Products | |

### 说明

- XmlReader 类允许你一次一个节点地读取 XML 文档的内容。
- 对于 XML 声明和每个注释，XmlReader 类解析一个节点。
- 对于每个不带内容的元素（通常是父元素），XmlReader 类解析两个节点：一个用于起始标记的 Element 节点和一个用于结束标记的 EndElement 节点。
- 对于每个带内容的元素，XmlReader 类解析三个节点：一个用于元素起始标记的 Element 节点、一个用于元素文本值的 Text 节点和一个用于元素结束标记的 EndElement 节点。
- 如果元素包含属性，则在读取 Element 节点时，该属性可通过索引器使用。

## 注意

- 此示例假设 XmlReaderSettings 对象的 IgnoreWhitespace 属性已设置为 true，因此忽略空白字符。
- 上表中显示的 NodeType、Name、Value 和索引器值对应于 XmlReader 类的 NodeType、Name 和 Value 属性及其索引器。

