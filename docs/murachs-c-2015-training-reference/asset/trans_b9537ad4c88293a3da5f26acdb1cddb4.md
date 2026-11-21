

## 读取 XML 文档的代码

图 22-9 显示了将 Products.xml 文件的内容加载到 Product 对象的 List<> 集合中的代码。第一条语句创建一个新的 List<> 集合来存储 Product 对象。第二条语句指定 Products.xml 文件的路径，该文件位于 C:\C# 2015\Files 目录中。接下来的三条语句创建一个 XmlReaderSettings 对象，并设置其 IgnoreWhitespace 和 IgnoreComments 属性，以便读取器忽略任何空白或注释节点。然后，此代码通过将指定的路径和设置传递给 XmlReader 类的静态 Create 方法来创建一个 XmlReader 对象。

创建 XmlReader 对象后，使用 ReadToDescendant 方法读取 XML 文件中在第一个 Product 元素之前出现的任何节点。如果该方法返回 true 值，则表示找到了 Product 元素。然后，一个 do-while 循环读取并处理文件中每个 Product 元素的数据。此循环首先使用索引器检索 Code 特性的值。之所以可行，是因为 do-while 循环始终从读取器位于 Product 元素开始标签的位置开始。

在检索并将 Code 特性存储到 Product 对象后，循环使用 ReadStartElement 方法前进到下一个节点，即 Description 元素的开始标签。虽然这里也可以使用 Read 方法，但 ReadStartElement 确保读取器位于 Product 元素上。

在读取器定位到 Description 元素后，接下来的两条语句使用 ReadElementContentAsString 和 ReadElementContentAsDecimal 方法检索 Description 和 Price 元素的内容。然后，最后一行将 Product 对象添加到 List<> 集合中。

请注意，ReadToNextSibling 方法被编码为 do-while 循环末尾的条件。结果，如果 XML 文档包含另一个 Product 元素，此方法将前进到下一个 Product 元素的开始标签并返回 true 值，以便循环重复。但是，如果 XML 文档不包含另一个 Product 元素，此方法将返回 false 值且循环不会重复。在这种情况下，将调用 Close 方法来关闭读取器。

如果 Products.xml 文件不包含预期的 XML 文档，则 Read 方法之一将抛出 XmlException 类型的异常。要捕获此类型的异常，可以编写 try-catch 语句，就像处理任何其他类型的异常一样。

## 使用 XML 文件的类

图 22-10 介绍了用于处理 XML 文件中数据的 ProductDB 类的代码。这展示了本章介绍的代码如何用于实现第 12 章中介绍的产品维护应用程序所使用的数据库类。如果您理解了该应用程序的早期版本，那么理解此类的工作原理应该不会有任何困难。

## 读取 XML 文档的代码

```csharp
// create the list
List<Product> products = new List<Product>();

// create the path variable
string path = @"C:\C# 2015\Files\Products.xml";

// create the XmlReaderSettings object
XmlReaderSettings settings = new XmlReaderSettings();
settings.IgnoreWhitespace = true;
settings.IgnoreComments = true;

// create the XmlReader object
XmlReader xmlIn = XmlReader.Create(path, settings);

// read past all nodes to the first Product node
if (xmlIn.ReadToDescendant("Product"))
{
    // create one Product object for each Product node
    do
    {
        Product product = new Product();
        product.Code = xmlIn["Code"];
        xmlIn.ReadStartElement("Product");
        product.Description =
        xmlIn.ReadElementContentAsString();
        product.Price =
        xmlIn.ReadElementContentAsDecimal();
        products.Add(product);
    }
    while(xmlIn.ReadToNextSibling("Product"));
}

// close the XmlReader object
xmlIn.Close();
```

### 描述

- 此示例将图 22-1 中的 XML 文档加载到 Product 对象的 List<> 集合中。
- 为了专注于用于读取 XML 文件的代码，此代码不包含任何异常处理。但是，通常会编写 try-catch 块来捕获和处理此代码可能抛出的任何异常。此外，通常还会包含 finally 块来释放此代码正在使用的资源。

## 使用 XML 文档的类

```csharp
using System;
using System.Xml;
using System.Collections.Generic;

namespace ProductMaintenance
{
    public class ProductDB
    {
        private const string path = @"C:\C# 2015\Files\Products.xml";

        public static List<Product> GetProducts()
        {
            // create the list
            List<Product> products = new List<Product>();

            // create the XmlReaderSettings object
            XmlReaderSettings settings = new XmlReaderSettings();
            settings.IgnoreWhitespace = true;
            settings.IgnoreComments = true;

            // create the XmlReader object
            XmlReader xmlIn = XmlReader.Create(path, settings);

            // read past all nodes to the first Product node
            if (xmlIn.ReadToDescendant("Product"))
            {
                // create one Product object for each Product node
                do
                {
                    Product product = new Product();
                    product.Code = xmlIn["Code"];
                    xmlIn.ReadStartElement("Product");
                    product.Description =
                        xmlIn.ReadElementContentAsString();
                    product.Price =
                        xmlIn.ReadElementContentAsDecimal();
                    products.Add(product);
                }
                while(xmlIn.ReadToNextSibling("Product"));
            }

            // close the XmlReader object
            xmlIn.Close();

            return products;
        }
    }
}
```

图 22-10 ProductDB 类的代码（第 1 部分，共 2 部分）

## 使用 XML 文档的类

```csharp
public static void SaveProducts(List<Product> products)
{
    // create the XmlWriterSettings object
    XmlWriterSettings settings = new XmlWriterSettings();
    settings.Indent = true;
    settings.IndentChars = ("    ");

    // create the XmlWriter object
    XmlWriter xmlOut = XmlWriter.Create(path, settings);

    // write the start of the document
    xmlOut.WriteStartDocument();
    xmlOut.WriteStartElement("Products");

    // write each Product object to the xml file
    foreach (Product product in products)
    {
        xmlOut.WriteStartElement("Product");
        xmlOut.WriteAttributeString("Code",
            product.Code);
        xmlOut.WriteElementString("Description",
            product.Description);
        xmlOut.WriteElementString("Price",
            Convert.ToString(product.Price));
        xmlOut.WriteEndElement();
    }

    // write the end tag for the root element
    xmlOut.WriteEndElement();

    // close the XmlWriter object
    xmlOut.Close();
}
}
}
```

## 透视

在本章中，您学习了使用 XmlReader 和 XmlWriter 类读取和写入 XML 文档的基础知识。掌握这些技能后，您应该能够将简单的 XML 文档纳入您的应用程序中。您还应该更好地理解第 4 节中介绍的数据库应用程序内部使用 XML 的方式。

但是，本章只是 XML 的入门，省略了一些重要功能。例如，您可以使用 XML 架构来定义 XML 文档的布局。然后，您可以使用 .NET 类来确保 XML 文档符合其架构。您还可以使用 DOM（即文档对象模型），将整个 XML 文档视为单个 XmlDocument 对象，其属性集合代表 XML 文档的节点。简而言之，在掌握 XML 之前，还有很多东西需要学习。

## 术语

- XML（可扩展标记语言）
- 标记
- XML 文档
- XML 声明
- 元素
- 开始标记
- 结束标记
- 内容
- 子元素
- 父元素
- 根元素
- 特性
- 空白
- 节点
- 当前节点

## 练习 22-1 使用 XML 文件

- 1. 打开 C:\C# 2015\Chapter 22\CustomerXML 目录中的项目。这是您为第 12 章练习开发的 CustomerMaintenance 应用程序，但它不保存或检索数据。
- 2. 使用 Visual Studio 打开存储在 C:\C# 2015\Files 目录中的 Customers.xml 文件。这应该会在 XML 编辑器中打开此文件，以便您可以查看此数据的结构。
- 3. 在 CustomerDB 类中，向 GetCustomers 和 SaveCustomers 方法添加代码，以便它们将 Customers.xml 文件中的数据读取到 Customer 对象的 List<> 中，并将 Customer 对象的 List<> 中的数据写入 XML 文件。
- 4. 通过添加和删除客户来测试应用程序。要验证数据是否已保存到磁盘，可以停止应用程序并再次运行它。或者，可以使用 Visual Studio 在 XML 编辑器中查看 XML 文件。

