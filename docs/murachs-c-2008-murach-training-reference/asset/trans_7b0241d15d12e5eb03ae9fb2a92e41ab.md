

## XmlReader 类的常用成员

| 索引器 | 说明 |
|---|---|
| [name] | 获取指定属性的值。如果当前元素没有该属性，则返回空字符串。 |

| 属性 | 说明 |
|---|---|
| NodeType | 返回 XmlNodeType 枚举的一个成员，指示当前节点的类型。 |
| Name | 获取当前节点的名称（如果节点有名称）。 |
| Value | 获取当前节点的值（如果节点有值）。 |
| EOF | 如果读取器已到达流的末尾，则返回 true 值。 |

| 方法 | 说明 |
|---|---|
| Create(path) | 使用指定的路径或文件名创建 XmlReader 对象的静态方法。 |
| Create(path, settings) | 使用指定的路径或文件名以及指定的 XmlReaderSettings 对象创建 XmlReader 对象的静态方法。 |
| Read() | 读取下一个节点。 |
| ReadStartElement(name) | 检查当前节点是否为带有指定名称的开始标记，然后移动到下一个节点。 |
| ReadEndElement() | 检查当前节点是否为结束标记，然后移动到下一个节点。 |
| ReadToDescendant(name) | 如果找到指定的子孙元素，则此方法移动到该元素并返回 true 值。否则，它移动到当前元素的结束标记并返回 false 值。 |
| ReadToNextSibling(name) | 如果找到指定的同级元素，则此方法移动到该元素并返回 true 值。否则，它移动到当前元素的结束标记并返回 false 值。 |
| ReadElementContentAsString() | 读取当前元素，将内容作为字符串返回，并移动到元素结束标记之后。 |
| ReadElementContentAsDouble() | 读取当前元素，将内容作为双精度浮点数返回，并移动到元素结束标记之后。 |
| Close() | 关闭 XmlReader 并释放任何资源。 |

## XmlReaderSettings 类的常用属性

| 属性 | 说明 |
|---|---|
| IgnoreWhitespace | 获取或设置一个布尔值，指示是否忽略空白。如果设置为 false，则空白被视为节点。 |
| IgnoreComments | 获取或设置一个布尔值，指示是否忽略注释。 |

### 说明

- 如果这些方法中的某些遇到意外情况（例如下一个元素与指定名称不匹配），则会引发 XmlException。

ReadStartElement 方法首先确认当前节点是开始标记。如果是，该方法会检查开始标记的名称是否与您作为参数提供的名称匹配。如果这两个条件都不满足，该方法会读取下一个元素。否则，会引发 XmlException。

ReadEndElement 方法类似，但它检查当前节点是结束标记而不是开始标记，并且不检查元素名称。如果当前节点是结束标记，ReadEndElement 方法会读取下一个节点。否则，它会引发 XmlException。

ReadElementContentAsString 方法读取简单内容元素（具有内容但没有子元素的元素），并将其内容节点作为字符串返回。但是，如果元素包含子元素而不是简单内容，则会引发 XmlException。读取元素后，读取器会移动到结束元素之后，以便定位到读取下一个元素。

ReadElementContentAsDouble 方法的工作方式类似。但是，此方法还将元素中存储的内容从字符串转换为双精度浮点数并返回该值。如果此方法无法将内容转换为双精度浮点数，则会引发 XmlException。

要读取属性，可以使用 XmlReader 对象的索引器。为此，请将属性名称作为字符串参数放在方括号内编写。当然，这只有在当前节点具有指定名称的属性时才有效。

## XmlReader 类如何读取节点

要正确使用 XmlReader 类，您需要确切了解它如何读取节点。为帮助您做到这一点，图 18-8 展示了一个简单的 XML 文档并列出了该文档中包含的所有节点。尽管此文档只包含一个带有两个子元素的 Product 元素，但共有 12 个节点。

通过研究此图，您可以看到 XmlReader 类的方法如何读取节点。第一个节点是 XML 声明标记。第二个节点是注释。第三个节点是 Products 元素的开始标记。以此类推。

请注意，当到达 Product 元素的开始标记时，Code 属性可通过索引器使用。还请注意，Description 和 Price 子元素各使用三个节点：一个用于开始标记，一个用于内容，一个用于结束标记。

## XML 文档

```
<?xml version="1.0" encoding="utf-8" ?>
<!-- Product data -->
<Products>
    <Product Code="CS08">
        <Description>Murach's C# 2008</Description>
        <Price>54.50</Price>
    </Product>
</Products>
```

## 此文档中的 XML 节点

| 节点类型 | 名称 | 其他属性 |
|---|---|---|
| XmlDeclaration | xml | |
| Comment | | Value = "Product data" |
| Element | Products | |
| Element | Product | ["Code"] = "CS08" |
| Element | Description | |
| Text | | Value = "Murach's C# 2008" |
| EndElement | Description | |
| Element | Price | |
| Text | | Value = "54.50" |
| EndElement | Price | |
| EndElement | Product | |
| EndElement | Products | |

### 说明

- XmlReader 类允许您一次一个节点地读取 XML 文档的内容。
- 对于 XML 声明和每个注释，XmlReader 类解析一个节点。
- 对于每个没有内容的元素（通常是父元素），XmlReader 类解析两个节点：一个用于开始标记的 Element 节点和一个用于结束标记的 EndElement 节点。
- 对于每个带有内容的元素，XmlReader 类解析三个节点：一个用于元素开始标记的 Element 节点、一个用于元素文本值的 Text 节点和一个用于元素结束标记的 EndElement 节点。
- 如果元素包含属性，则在读取 Element 节点时，该属性可通过索引器使用。

### 注意

- 此示例假设 XmlReaderSettings 对象的 IgnoreWhitespace 属性已设置为 true，因此会忽略空白。
- 上表中显示的 NodeType、Name、Value 和索引器值对应于 XmlReader 类的 NodeType、Name 和 Value 属性及其索引器。

## 读取 XML 文档的代码

图 18-9 显示了将 Products.xml 文件的内容加载到 Product 对象的 List<> 集合中的代码。第一条语句创建一个新的 List<> 集合来存储 Product 对象。第二条语句指定 Products.xml 文件的路径，该文件位于 C:\C++ 2008 Files 目录中。接下来的三条语句创建一个 XmlReaderSettings 对象并设置其 IgnoreWhitespace 和 IgnoreComments 属性，以便读取器忽略任何空白或注释节点。然后，此代码通过将指定的路径和设置传递给 XmlReader 类的静态 Create 方法来创建一个 XmlReader 对象。

创建 XmlReader 对象后，使用 ReadToDescendant 方法读取 XML 文件中出现在第一个 Product 元素之前的任何节点。如果此方法返回 true 值，则表示找到了 Product 元素。然后，一个 do-while 循环读取并处理文件中每个 Product 元素的数据。此循环首先使用索引器检索 Code 属性的值。之所以可行，是因为 do-while 循环始终从读取器定位到 Product 元素的开始标记处开始。

检索 Code 属性并将其存储在 Product 对象中后，循环使用 ReadStartElement 方法移动到下一个节点，即 Description 元素的开始标记。虽然此处也可以使用 Read 方法，但 ReadStartElement 可确保读取器位于 Product 元素上。

读取器定位到 Description 元素后，接下来的两条语句使用 ReadElementContentAsString 和 ReadElementContentAsDouble 方法检索 Description 和 Price 元素的内容。然后，最后一行将 Product 对象添加到 List<> 集合中。

请注意，ReadToNextSibling 方法被编码为 do-while 循环末尾的条件。因此，如果 XML 文档包含另一个 Product 元素，此方法会移动到下一个 Product 元素的开始标记并返回 true 值，以便循环重复。但是，如果 XML 文档不包含另一个 Product 元素，此方法将返回 false 值且循环不会重复。在这种情况下，会调用 Close 方法来关闭读取器。

如果 Products.xml 文件不包含预期的那种 XML 文档，则某个 Read 方法会引发 XmlException 类型的异常。要捕获此类异常，可以编写 try-catch 语句，就像处理任何其他类型的异常一样。

## 使用 XML 文件的类

图 18-10 展示了 ProductDB 类的代码，该类用于处理 XML 文件中的数据。这展示了本章介绍的代码如何用于实现第 12 章中介绍的产品维护应用程序所使用的数据库类。如果您理解了此应用程序的早期版本，那么理解如何

