

## 插入节点

SelectNodes() 返回一个 NodeList，即 XmlNodes 的集合。列表中仅包含与作为参数传递给 SelectNodes 的 XPath 语句匹配的节点。在此示例中，您只想查看标题节点。如果您调用了 SelectSingleNode，则会收到一个单个节点对象，该对象包含 XMLDocument 中与 XPath 条件匹配的第一个节点。

关于 SelectSingleNode() 方法的快速说明：这是 XmlDocument 类中的 XPath 实现。SelectSingleNode() 和 SelectNodes() 方法都定义在 XmlNode 中，XmlDocument 基于 XmlNode。SelectSingleNode() 返回一个 XmlNode，而 SelectNodes() 返回一个 XmlNodeList。但是，System.Xml.XPath 命名空间包含更丰富的 XPath 实现，您将在后面的部分中了解它。

此前，您查看了一个使用 XmlTextWriter 创建新文档的示例。其局限性在于它无法将节点插入到当前文档中。使用 XmlDocument 类，您可以做到这一点。将上一个示例中的 button4_Click() 事件处理程序更改为以下内容：

```
private void button4_Click(object sender, System.EventArgs e)
{
    //change path to match your structure
    doc.Load("books.xml");
    //create a new book element
    XmlElement newBook = doc.CreateElement("book");
    //set some attributes
    newBook.SetAttribute("genre", "mystery");
    newBook.SetAttribute("publicationdate", "2001");
    newBook.SetAttribute("ISBN", "123456789");
    //create a new title element
    XmlElement newTitle = doc.CreateElement("title");
    newTitle.InnerText = "Case of the Missing Cookie";
    newBook.AppendChild(newTitle);
    //create new author element
    XmlElement newAuthor = doc.CreateElement("author");
    newBook.AppendChild(newAuthor);
    //create new name element
    XmlElement newName = doc.CreateElement("name");
    newName.InnerText = "Cookie Monster";
    newAuthor.AppendChild(newName);
    //create new price element
    XmlElement newPrice = doc.CreateElement("price");
    newPrice.InnerText = "9.95";
    newBook.AppendChild(newPrice);
    //add to the current document
    doc.DocumentElement.AppendChild(newBook);
    //write out the doc to disk
    XmlTextWriter tr = new XmlTextWriter("booksEdit.xml", null);
    tr.Formatting = Formatting.Indented;
    doc.WriteContentTo(tr);
    tr.Close();
    //load listBox with all of the titles, including new one
    XmlNodeList nodeList = doc.GetElementsByTagName("title");
    textBox1.Text = "";
    foreach (XmlNode node in nodeList)
    {
        textBox1.Text += node.OuterXml + "\r\n";
    }
}
```

执行此代码后，您将获得与上一个示例相同的功能，但此文本框中多了一本书，即《丢失的饼干案例》（一本即将成为经典的书）。如果您仔细查看代码，可以看到这实际上是一个相当简单的过程。您要做的第一件事是创建一个新的 book 元素：

```
XmlElement newBook = doc.CreateElement("book");
```

CreateElement() 有三个重载，允许您指定以下内容：

- 元素名称
- 名称和命名空间 URI
- 前缀、本地名称和命名空间

一旦元素创建完成，您需要添加属性：

```
newBook.SetAttribute("genre", "Mystery");
newBook.SetAttribute("publicationdate", "2001");
newBook.SetAttribute("ISBN", "123456789");
```

现在您已创建属性，需要添加书的其他元素：

```
XmlElement newTitle = doc.CreateElement("title");
newTitle.InnerText = "The Case of the Missing Cookie";
newBook.AppendChild(newTitle);
```

再次，您创建一个新的基于 XmlElement 的对象（newTitle）。然后，您将 InnerText 属性设置为我们新经典作品的标题，并将元素作为子元素追加到 book 元素。您对 book 元素中的其余元素重复此操作。请注意，您将 name 元素作为子元素添加到 author 元素。这将为您提供正确的嵌套关系，与其他 book 元素一样。

最后，您将 newBook 元素追加到 doc.DocumentElement 节点。这与所有其他 book 元素处于同一级别。您现在已使用新元素更新了现有文档。

最后要做的是将新的 XML 文档写入磁盘。在此示例中，您创建一个新的 XmlTextWriter 并将其传递给 WriteContentTo() 方法。WriteContentTo() 和 WriteTo() 都将 XmlTextWriter 作为参数。WriteContentTo() 将当前节点及其所有子节点保存到 XmlTextWriter，而 WriteTo() 仅保存当前节点。因为 doc 是一个基于 XmlDocument 的对象，所以保存的就是它。您也可以使用 Save() 方法。它将始终保存整个文档。

![](img/70ec1e507fa16a933b9a183760a019c9_977_0.png)

图 33-1

Save() 有四个重载。您可以指定带有文件名和路径的字符串、基于流的对象、基于 TextWriter 的对象或基于 XmlWriter 的对象。

您还会在 XmlTextWriter 上调用 Close() 方法，以刷新内部缓冲区并关闭文件。

图 33-1 显示了运行此示例时的结果。请注意列表底部的新条目。

本章前面，您了解了如何使用 XmlTextWriter 类创建文档。您也可以使用 XmlDocument。为什么会优先使用其中一个而不是另一个？如果您想要流式传输到 XML 的数据已准备就绪并可写入，那么 XmlTextWriter 类是最佳选择。但是，如果您需要逐步构建 XML 文档，将节点插入到各个位置，那么使用 XmlDocument 创建文档可能是更好的选择。您可以通过更改以下行来实现这一点：

```
doc.Load("books.xml");
```

to this:

```
//create the declaration section
XmlDeclaration newDec = doc.CreateXmlDeclaration("1.0", null, null);
doc.AppendChild(newDec);
//create the new root element
XmlElement newRoot = doc.CreateElement("newBookstore");
doc.AppendChild(newRoot);
```

首先，您创建一个新的 XmlDocument。参数是版本（目前始终为 1.0）、编码和独立标志。如果未使用 null，则编码参数应设置为 System.Text.Encoding 类的一部分的字符串（null 默认为 UTF-8）。独立标志可以是 yes、no 或 null。如果它是 null，则该属性未使用且不会包含在文档中。

接下来创建的元素将是 DocumentElement。在此示例中，它被称为 newBookstore，以便您可以看到区别。其余代码与上一个示例相同，并且工作方式相同。这是 booksEdit.xml，由以下代码生成：

```
<?xml version="1.0"?>
<newBookstore>
 <book genre="Mystery" publicationdate="2001" ISBN="123456789">
  <title>The Case of the Missing Cookie</title>
  <author>
   <firstName>C. Monster</firstName>
   <lastName></lastName>
  </author>
  <price>9.95</price>
 </book>
</newBookstore>
```

当您希望对文档进行随机访问时，会希望使用 XmlDocument 类；或者，如果您希望使用流式模型，则会希望使用基于 XmlReader 的类。请记住，基于 XmlNode 的 XmlDocument 类的灵活性是有代价的——内存需求更高，读取文档的性能不如使用 XmlReader。遍历 XML 文档的另一种方法是 XPathNavigator。

## 使用 XPathNavigator

XPathNavigator 用于从 XML 文档中选择、迭代，有时还编辑数据。XPathNavigator 可以从 XmlDocument 创建以允许编辑功能，也可以从 XPathDocument 创建以供只读使用。因为 XPathDocument 是只读的，所以它性能非常好。与 XmlReader 不同，XPathNavigator 不是流式模型，因此可以重复使用同一文档，而无需重新读取和解析。

## System.Xml.XPath 命名空间

System.Xml.XPath 命名空间旨在提高速度。它提供对 XML 文档的只读视图，因此没有编辑功能。此命名空间中的类旨在以快速的方式对 XML 文档进行快速迭代和选择。

下表列出了 System.Xml.XPath 中的关键类，并简要说明了每个类的用途。

