

| 类名 | 描述 |
|---|---|
| XPathDocument | 提供整个 XML 文档的视图。只读。 |
| XPathNavigator | 提供对 XPathDocument 的导航功能。 |
| XPathNodeIterator | 提供对节点集的迭代功能。 |
| XPathExpression | 表示已编译的 XPath 表达式。由 SelectNodes、SelectSingleNode、Evaluate 和 Matches 使用。 |
| XPathException | XPath 异常类。 |

## XPathDocument

XPathDocument 不提供 XmlDocument 类的任何功能。其唯一目的是创建 XPathNavigator。事实上，这是 XPathDocument 类上可用的唯一方法（object 提供的方法除外）。

可以通过多种不同的方式创建 XPathDocument。您可以将 XmlReader、XML 文档的文件名或基于 Stream 的对象传递给构造函数。这提供了很大的灵活性。例如，您可以使用 XmlValidatingReader 验证 XML，然后使用同一个对象来创建 XPathDocument。

## XPathNavigator

XPathNavigator 包含您需要的所有用于移动和选择元素的方法。下表列出了此类中定义的一些“移动”方法。

| 方法名 | 描述 |
|---|---|
| MoveTo() | 将 XPathNavigator 作为参数。将当前位置移动到传递给 XPathNavigator 的相同位置。 |
| MoveToAttribute() | 移动到指定的属性。将属性名称和命名空间作为参数。 |
| MoveToFirstAttribute() | 移动到当前元素中的第一个属性。如果成功，则返回 true。 |
| MoveToNextAttribute() | 移动到当前元素中的下一个属性。如果成功，则返回 true。 |
| MoveToFirst() | 移动到当前节点中的第一个同级节点。如果成功，则返回 true。 |
| MoveToNext() | 移动到当前节点中的下一个同级节点。如果成功，则返回 true。 |
| MoveToLast() | 移动到当前节点中的最后一个同级节点。如果成功，则返回 true。 |
| MoveToNext() | 移动到当前节点中的下一个同级节点。如果成功，则返回 true。 |
| MoveToPrevious() | 移动到当前节点中的上一个同级节点。如果成功，则返回 true。 |
| MoveToFirstChild() | 移动到当前元素的第一个子节点。如果成功，则返回 true。 |
| MoveToFollowing() | 移动到参数中提供的 ID 的元素。文档需要架构，且元素的数据类型必须为 ID 类型。 |
| MoveToParent() | 移动到当前节点的父节点。如果成功，则返回 true。 |
| MoveToRoot() | 移动到文档的根节点。 |

要选择文档的子集，可以使用下表列出的 Select 方法之一。

| 方法名 | 描述 |
|---|---|
| Select() | 使用 XPath 表达式选择节点集。 |
| SelectAncestors() | 基于 XPath 表达式选择当前节点的所有祖先节点。 |
| SelectChildren() | 基于 XPath 表达式选择当前节点的所有子节点。 |
| SelectDescendants() | 基于 XPath 表达式选择当前节点的所有后代节点。 |
| SelectSingleNode() | 基于 XPath 表达式选择一个节点。 |

如果 XPathNavigator 是从 XPathDocument 创建的，则它是只读的。如果它是从 XmlDocument 创建的，则可以使用 XPathNavigator 来编辑文档。可以通过检查 CanEdit 属性来验证这一点。如果为 true，则可以使用 Insert 方法之一。InsertBefore 和 InsertAfter 会在当前节点之前或之后创建一个新节点。新节点的源可以来自 XmlReader 或字符串。可选地，可以返回并使用 XmlWriter 来写入新节点信息。

可以通过 ValueAs 属性从节点中读取强类型值。请注意，这与 XmlReader 不同，XmlReader 使用 ReadValue 方法。

## XPathNodeIterator

XPathNodeIterator 可以被视为 XPath 中 NodeList 或 NodeSet 的等效对象。此对象具有两个属性和三个方法：

- Clone() — 创建其自身的新副本
- Count — XPathNodeIterator 对象中的节点数
- Current — 返回指向当前节点的 XPathNavigator
- CurrentPosition() — 返回当前位置的整数
- MoveNext() — 移动到与创建 XPathNodeIterator 的 XPath 表达式匹配的下一个节点

XPathNodeIterator 由 XPathNavigator 的 Select 方法返回。您使用它来迭代 XPathNavigator 的 Select 方法返回的节点集。使用 XPathNodeIterator 的 MoveNext 方法不会更改创建它的 XPathNavigator 的位置。

## 使用 XPath 命名空间中的类

了解这些类用法的最佳方法是查看遍历 books.xml 文档的一些代码。这将使您了解导航的工作原理。要使用示例，您首先需要添加对 System.Xml.Xsl 和 System.Xml.XPath 命名空间的引用：

```
using System.Xml.XPath;
using System.Xml.Xsl;
```

对于此示例，您使用文件 booksxpath.xml。它与您一直在使用的 books.xml 文件类似，只是添加了几本额外的书籍。以下是窗体代码，属于 XmlSample 项目的一部分：

```
private void button1_Click(object sender, EventArgs e)
{
    //modify to match your path structure
    XPathDocument doc = new XPathDocument("books.xml");
    //create the XPath navigator
    XPathNavigator nav = ((IXPathNavigable)doc).CreateNavigator();
    //select all the nodes of book nodes
    // that have genre attribute value of novel
    XPathNodeIterator iter = nav.Select("/bookstore/book[@genre='novel']");
    TextBox.Text = "";
    while (iter.MoveNext())
    {
        XPathNodeIterator newiter =
        iter.Current.SelectDescendants(XPathNodeType.Element, false);
        while (newiter.MoveNext())
        {
            textBox1.Text += newiter.Current.Name + ": " +
            newiter.Current.Value + "\r\n";
        }
    }
}
```

在 button1_Click() 方法中，您首先要做的是创建 XPathDocument（名为 doc），传入要打开的文档的文件和路径字符串。下一行是创建 XPathNavigator 的位置：

```
XPathNavigator nav = doc.CreateNavigator();
```

在示例中，您可以看到使用 Select() 方法来检索一组节点，这些节点的 genre 属性值均为 novel。然后使用 MoveNext() 方法遍历图书列表中的所有小说。

要将数据加载到列表框中，请使用 XPathNodeIterator.Current 属性。这将基于 XPathNodeIterator 当前指向的节点创建一个新的 XPathNavigator 对象。在此示例中，您正在为文档中的一个图书节点创建 XPathNavigator。

下一个循环获取此 XPathNavigator，并通过发出另一种选择方法（即 SelectDescendants() 方法）来创建另一个 XPathNodeIterator。这将为您提供图书节点的所有子节点及其子节点的子节点的 XPathNodeIterator。

然后，对 XPathNodeIterator 执行另一个 MoveNext() 循环，并将元素名称和元素值加载到文本框中。

![](img/70ec1e507fa16a933b9a183760a019c9_981_0.png)

图 33-2 显示了运行代码后屏幕的外观。请注意，现在仅列出了小说。

如果您想计算这些书籍的总费用怎么办？XPathNavigator 包含 Evaluate() 方法，正好用于此目的。Evaluate() 有三个重载。第一个包含 XPath 函数调用的字符串。第二个使用 XPathExpression 对象作为参数，第三个使用 XPathExpression 和 XPathNodeIterator 作为参数。以下代码与前面的示例类似，只不过这次将遍历文档中的所有节点。末尾的 Evaluate 方法调用将计算所有图书的总费用：

```
private void button2_Click(object sender, EventArgs e)
{
    //modify to match your path structure
    XPathDocument doc = new XPathDocument("books.xml");
    //create the XPath navigator
    XPathNavigator nav = ((IXPathNavigable)doc).CreateNavigator();
    //create the XPathNodeIterator of book nodes
    XPathNodeIterator iter = nav.Select("/bookstore/book");
    textBox1.Text = "";
    while (iter.MoveNext())
    {
        XPathNodeIterator newIter =
            iter.Current.SelectDescendants(XPathNodeType.Element, false);
        while (newIter.MoveNext())
        {
            textBox1.Text += newIter.Current.Name + ": " + newIter.Current.Value +
                "\r\n";
        }
    }
    textBox1.Text += "==============================" + "\r\n";
    textBox1.Text += "Total Cost = " +
        nav.Evaluate("sum(/bookstore/book/price)");
}

