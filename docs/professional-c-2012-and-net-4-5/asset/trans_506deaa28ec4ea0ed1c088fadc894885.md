

PLAY
False

另一个需要注意的重要成员是 Save 方法，它与 Load 方法类似，允许你保存到物理磁盘位置，或保存到 TextWriter 或 XmlWriter 对象：

```csharp
XDocument xdoc = XDocument.Load(@"C:\Hamlet.xml");
xdoc.Save(@"C:\CopyOfHamlet.xml");
```

## XElement

你将频繁使用的一个对象是 XElement 对象。使用 XElement 对象，你可以轻松创建本身就是 XML 文档的单元素对象，以及 XML 片段。例如，下面是编写带有相应值的 XML 元素的示例：

```csharp
XElement xe = new XElement("Company", "Lipper");
Console.WriteLine(xe.ToString());
```

在创建 XElement 对象时，你可以定义元素的名称以及元素中使用的值。在这种情况下，元素的名称将是 <Company>，<Company> 元素的值将是 Lipper。在带有 System.Xml.Linq 引用的控制台应用程序中运行此代码将产生以下结果：

> <Company>Lipper</Company>

你可以使用多个 XElement 对象创建更完整的 XML 文档，如下示例所示：

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main()
        {
            XElement xe = new XElement("Company",
                new XElement("CompanyName", "Lipper"),
                new XElement("CompanyAddress",
                    new XElement("Address", "123 Main Street"),
                    new XElement("City", "St. Louis"),
                    new XElement("State", "MO"),
                    new XElement("Country", "USA")));
            Console.WriteLine(xe.ToString());
            Console.ReadLine();
        }
    }
}
```

运行此应用程序将产生图 34-7 所示的结果。

![](img/9fdff676649c44eb6299d9627f96c2c3_1097_0.png)

图 34-7

## XNamespace

XNamespace 是一个表示 XML 命名空间的对象，可以轻松地将其应用于文档中的元素。例如，你可以沿用前面的示例，轻松地将命名空间应用于根元素：

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main()
        {
            XNamespace ns = "http://www.lipperweb.com/ns/1";

            XElement xe = new XElement(ns + "Company",
                new XElement("CompanyName", "Lipper"),
                new XElement("CompanyAddress",
                    new XElement("Address", "123 Main Street"),
                    new XElement("City", "St. Louis"),
                    new XElement("State", "MO"),
                    new XElement("Country", "USA")));
            Console.WriteLine(xe.ToString());
            Console.ReadLine();
        }
    }
}
```

在这种情况下，通过为其赋值 http://www.lipperweb.com/ns/1 来创建 XNamespace 对象。随后，它在实例化 XElement 对象时实际用于根元素 <Company> 中：

```csharp
XElement xe = new XElement(ns + "Company", // .
```

这将产生图 34-8 所示的结果。

![](img/9fdff676649c44eb6299d9627f96c2c3_1098_0.png)

图 34-8

除了仅处理根元素之外，你还可以将命名空间应用于所有元素，如下示例所示：

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main()
        {
            XNamespace ns1 = "http://www.lipperweb.com/ns/root";
            XNamespace ns2 = "http://www.lipperweb.com/ns/sub";

            XElement xe = new XElement(ns1 + "Company",
                new XElement(ns2 + "CompanyName", "Lipper"),
                new XElement(ns2 + "CompanyAddress",
                    new XElement(ns2 + "Address", "123 Main Street"),
                    new XElement(ns2 + "City", "St. Louis"),
                    new XElement(ns2 + "State", "MO"),
                    new XElement(ns2 + "Country", "USA")));

            Console.WriteLine(xe.ToString());
            Console.ReadLine();
        }
    }
}
```

这将产生图 34-9 所示的结果。

![](img/9fdff676649c44eb6299d9627f96c2c3_1099_0.png)

在这种情况下，你可以看到子命名空间已应用于你指定的所有内容，但 `<Address>`、`<City>`、`<State>` 和 `<Country>` 元素除外，因为它们从其父元素 `<CompanyAddress>` 继承命名空间声明。

## XComment

XComment 对象使你能够轻松地将 XML 注释添加到 XML 文档中。下面的示例演示如何在文档顶部添加注释：

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main(string[] args)
        {
            XDocument xdoc = new XDocument();

            XComment xc = new XComment("Here is a comment.");
            xdoc.Add(xc);

            XElement xe = new XElement("Company",
                new XElement("CompanyName", "Lipper"),
                new XComment("Here is another comment."),
                new XElement("Address", "113 Main Street"),
                new XElement("City", "St. Louis"),
                new XElement("State", "MO"),
                new XElement("Country", "USA"));

            xdoc.Add(xe);

            Console.WriteLine(xdoc.ToString());
            Console.ReadLine();
        }
    }
}
```

这里，一个包含两个 XML 注释的 XDocument 对象被写入控制台，一个位于文档顶部，另一个位于 <CompanyAddress> 元素内。其输出如图 34-10 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1100_0.png)

图 34-10

### XAttribute

除了元素之外，XML 的另一个重要因素是属性。添加和处理属性是通过使用 XAttribute 对象来完成的。下面的示例演示如何将属性添加到根 <Company> 节点：

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main()
        {
            XElement xe = new XElement("Company",
                new XAttribute("MyAttribute", "MyAttributeValue"),
                new XElement("CompanyName", "Lipper"),
                new XElement("CompanyAddress", "113 Main Street"),
                new XElement("City", "St. Louis"),
                new XElement("State", "MO"),
                new XElement("Country", "USA"));

            Console.WriteLine(xe.ToString());
            Console.ReadLine();
        }
    }
}
```

这里，值为 MyAttributeValue 的 myAttribute 属性被添加到 XML 文档的根元素中，产生图 34-11 所示的结果。

![](img/9fdff676649c44eb6299d9627f96c2c3_1101_0.png)

图 34-11

## 使用 LINQ 查询 XML 文档

现在你可以将 XML 文档加载到 XDocument 对象中并处理该文档的各个部分，你还可以使用 LINQ to XML 查询 XML 文档并处理结果。

### 查询静态 XML 文档

你会发现，使用 LINQ to XML 查询静态 XML 文档几乎不需要任何工作。下面的示例使用 hamlet.xml 文件并查询剧中出现的所有演员（players）。这些演员中的每一个都在 XML 文档中使用 `<PERSONA>` 元素定义：

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main(string[] args)
        {
            XDocument xdoc = XDocument.Load(@"C:\hamlet.xml");
            var query = from people in xdoc.Descendants("PERSONA")
                        select people.Value;
            Console.WriteLine("{0} Players Found", query.Count());
            Console.WriteLine();
            foreach (var item in query)
            {
                Console.WriteLine(item);
            }
            Console.ReadLine();
        }
    }
}
```

在这种情况下，XDocument 对象加载一个物理 XML 文件 (hamlet.xml)，然后对文档内容执行 LINQ 查询：

