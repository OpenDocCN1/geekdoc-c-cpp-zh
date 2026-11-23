

## XNamespace

XNamespace 是一个表示 XML 命名空间的对象，可轻松应用于文档中的元素。例如，你可以沿用之前的示例，轻松地将命名空间应用到根元素：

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

代码下载 ConsoleApplication1.sln

在此示例中，通过为其赋值 http://www.lipperweb.com/ns/1/ 来创建 XNamespace 对象。随后，在实例化 XElement 对象时，它实际上被用于根元素 <Company>：

`XElement xe = new XElement(ns + "Company", // ...`

这将产生图 33-8 中所示的结果。

![](img/70ec1e507fa16a933b9a183760a019c9_1006_0.png)

图 33-8

除了仅处理根元素之外，你还可以将命名空间应用到所有元素，如下示例所示：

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
                    new XElement(ns2 + "Country", "USA"));
            Console.WriteLine(xe.ToString());
            Console.ReadLine();
        }
    }
}
```

这将产生图 33-9 中所示的结果。

![](img/70ec1e507fa16a933b9a183760a019c9_1007_0.png)

图 33-9

在此示例中，你可以看到，子命名空间已应用到你指定的所有内容，但 <Address>、<City>、<State> 和 <Country> 元素除外，因为它们从父元素 <CompanyAddress> 继承命名空间声明。

## XComment

XComment 对象可让你轻松地将 XML 注释添加到 XML 文档中。以下示例演示如何在文档顶部添加注释：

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
                new XElement("CompanyAddress",
                    new XComment("Here is another comment."),
                    new XElement("Address", "123 Main Street"),
                    new XElement("City", "St. Louis"),
                    new XElement("State", "MO"),
                    new XElement("Country", "USA")));
            xdoc.Add(xe);

            Console.WriteLine(xdoc.ToString());
            Console.ReadLine();
        }
    }
}
```

在此示例中，包含两个 XML 注释的 XDocument 对象被写入控制台，一个位于文档顶部，另一个位于 <CompanyAddress> 元素内部。输出结果如图 33-10 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1008_0.png)

图 33-10

## XAttribute

除了元素之外，XML 的另一个重要组成部分是属性。添加和处理属性是通过 XAttribute 对象完成的。以下示例演示如何向根 <Company> 节点添加属性：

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

在此示例中，值为 MyAttributeValue 的 MyAttribute 属性被添加到 XML 文档的根元素，产生如图 33-11 所示的结果。

![](img/70ec1e507fa16a933b9a183760a019c9_1009_0.png)

图 33-11

## 使用 LINQ 查询 XML 文档

现在你可以将 XML 文档加载到 XDocument 对象中并处理该文档的各个部分，此外还可以使用 LINQ to XML 查询 XML 文档并处理结果。

### 查询静态 XML 文档

你会发现，使用 LINQ to XML 查询静态 XML 文档几乎不需要任何工作。以下示例使用 hamlet.xml 文件并查询剧中出现的所有演员。这些演员在 XML 文档中均通过 <PERSON> 元素定义：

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
XDocument xdoc = XDocument.Load(@"C:\\hamlet.xml");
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

代码下载 ConsoleApplication1.sln

在此示例中，XDocument 对象加载一个物理 XML 文件 (hamlet.xml)，然后对文档内容执行 LINQ 查询：

```csharp
var query = from people in xdoc.Descendants("PERSONA")
 select people.Value;
```

people 对象是文档中找到的所有 <PERSON> 元素的表示形式。然后 select 语句获取这些元素的值。随后，使用 Console.WriteLine() 方法通过 query.Count() 输出找到的所有演员的计数。接下来，在 foreach 循环中将每个项目写入屏幕。你应看到的结果如下：

- 找到 26 名演员
- 克劳狄乌斯，丹麦国王。
- 哈姆莱特，已故国王之子，现任国王之侄。
- 波洛尼乌斯，宫廷大臣。
- 霍拉旭，哈姆莱特之友。
- 拉提斯，波洛尼乌斯之子。
- 露西安纳斯，国王之侄。
- 沃尔蒂曼德
- 科尼利厄斯
- 罗森克兰兹
- 吉尔登斯特恩
- 奥斯里克
- 一位绅士
- 一位牧师
- 马赛勒斯
- 巴纳多
- 弗朗西斯科，一名士兵。
- 雷纳尔多，波洛尼乌斯的仆人。
- 演员们
- 两个小丑，掘墓人。
- 福廷布拉斯，挪威王子。
- 一名上尉
- 英国大使们。
- 格特鲁德，丹麦王后，哈姆莱特之母。
- 奥菲莉亚，波洛尼乌斯之女。
- 勋爵、女士、军官、士兵、水手、信使及其他随从。
- 哈姆莱特父亲的鬼魂。

### 查询动态 XML 文档

当今互联网上有大量动态 XML 文档。你会发现博客馈送、播客馈送等，它们通过向特定 URL 端点发送请求来提供 XML 文档。这些馈送可以在浏览器中查看，也可以通过 RSS 聚合器查看，或者作为纯 XML 查看。本示例展示如何直接在代码中处理 RSS 馈送。

```csharp
using System;
using System.Linq;
using System.Xml.Linq;
namespace ConsoleApplication1
{
 class Class1
 {
```

