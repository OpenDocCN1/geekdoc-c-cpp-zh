

类 ChampionsLoader 实现了接口 IChampionsLoader，它通过使用 XElement.Load 方法来实现该接口：

```
public class ChampionsLoader : IChampionsLoader
{
    public XElement LoadChampions()
    {
        return XElement.Load("http://www.cninnovation.com/downloads/Racers.xml");
    }
}
```

现在可以通过使用接口来加载冠军，而不是直接使用 XElement.Load，从而更改 ChampionsByCountry 方法的实现（新方法命名为 ChampionsByCountry2，以便两个变体都可用于单元测试）。IChampionsLoader 通过 Formula1 类的构造函数传入，然后由 ChampionsByCountry2 使用此加载器：

```
public class Formula1
{
    private IChampionsLoader loader;
    public Formula1(IChampionsLoader loader)
    {
        this.loader = loader;
    }

    public XElement ChampionsByCountry2(string country)
    {
        var q = from r in loader.LoadChampions().Elements("Racer")
                where r.Element("Country").Value == country
                orderby int.Parse(r.Element("Wins").Value) descending
                select new XElement("Racer",
                    new XAttribute("Name", r.Element("FirstName").Value + " " +
                    r.Element("LastName").Value),
                    new XAttribute("Country", r.Element("Country").Value),
                    new XAttribute("Wins", r.Element("Wins").Value);
        return new XElement("Racers", q.ToArray());
    }
}
```

在典型实现中，将 ChampionsLoader 实例传递给 Formula1 构造函数，以从服务器检索赛车手。

创建单元测试时，可以实现一个示例方法来返回示例 Formula-1 冠军，如方法 Formula1SampleData 所示：

```
internal static string Formula1SampleData()
{
    return @"
<Racers>
<Racer>
<FirstName>Nelson</FirstName>
<LastName>Piquet</LastName>
<Country>Brazil</Country>
<Starts>23</Starts>
<Wins>3</Wins>
</Racer>
<Racer>
<FirstName>Ayrton</FirstName>
<LastName>Senna</LastName>
<Country>Brazil</Country>
<Starts>161</Starts>
<Wins>41</Wins>
</Racer>
<Racer>
<FirstName>Nigel</FirstName>
<LastName>Mansell</LastName>
<Country>England</Country>
<Starts>187</Starts>
<Wins>31</Wins>
</Racer>
// ... more sample data
</Racers>";
}
```

为了验证应返回的结果，创建了与示例数据匹配请求的验证数据，使用 Formula1VerificationData 方法：

```
internal static XElement Formula1VerificationData()
{
    return XElement.Parse(@"
<Racers>
<Racer Name="Mika Hakkinen" Country="Finland" Wins="20" />
<Racer Name="Kimi Raikkonen" Country="Finland" Wins="18" />
</Racers>");
}
```

测试数据的加载器实现了与 ChampionsLoader 类相同的接口——IChampionsLoader。此加载器仅使用示例数据；它不访问 Web 服务器：

```
public class F1TestLoader : IChampionsLoader
{
    public XElement LoadChampions()
    {
        return XElement.Parse(Formula1SampleData());
    }
}
```

现在可以轻松创建使用示例数据的单元测试：

```
[TestMethod]
public void TestChampionsByCountry2()
{
    Formula1 f1 = new Formula1(new F1TestLoader());
    XElement actual = f1.ChampionsByCountry2("Finland");
    Assert.AreEqual(Formula1VerificationData().ToString(),
        actual.ToString());
}
```

当然，真正的测试不仅应涵盖传入字符串 Finland 且使用测试数据返回两个冠军的情况。还应编写其他测试，以传入不匹配的字符串、返回超过两个冠军的情况，以及可能返回的数字排序顺序与字母数字排序顺序不同的情况。

## Fakes Framework

并非总是可以重构要测试的方法以使其独立于数据源。这时 Fakes Framework 就非常有用了。此框架是 Visual Studio Ultimate 版的一部分。

ChampionsByCountry 方法的测试与之前一样。该实现使用 XElement.Load，它直接访问 Web 服务器上的文件。Fakes Framework 使你可以仅为测试用例更改 ChampionsByCountry 方法的实现，即用其他内容替换 XElement.Load 方法：

```
public XElement ChampionsByCountry(string country)
{
    XElement champions = XElement.Load(
        "http://www.innovation.com/downloads/Racers.xml");
    var q = from r in champions.Elements("Racer")
            where (string)r.Element("Value") == country
            orderby int.Parse(r.Element("Wins").Value) descending
            select new XElement("Racer",
                new XAttribute("Name", r.Element("FirstName").Value + " " +
                    r.Element("LastName").Value),
                new XElement("Wins", r.Element("Country").Value),
                new XElement("Wins", r.Element("Wins").Value));
    return new XElement("Racers", q.ToArray());
}
```

要在单元测试项目的引用中使用 Fakes Framework，请选择包含 XElement 类的程序集。XElement 位于 System.Xml.Linq 程序集中。在选中 System.Xml.Linq 程序集时打开上下文菜单，将提供菜单选项“添加 Fakes 程序集”。选择此选项将创建 System.Xml.Linq.Fakes.4.0.0.0.Fakes 程序集，该程序集包含命名空间 System.Xml.Linq.Fakes 中的 Shim 类。你将找到 System.Xml.Linq 程序集的所有类型及其 Shim 版本，例如，用于 XAttribute 的 ShimXAttribute，以及用于 XDocument 的 ShimXDocument。例如，只需要 ShimXElement。ShimXElement 包含 XElement 类的每个公共重载成员的一个成员。XElement 的 Load 方法被重载以接收字符串、Stream、TextReader 和 XmlReader，并且存在带有第二个 LoadOptions 参数的重载。ShimXElement 定义名为 LoadString、LoadStream、LoadTextReader、LoadXmlReader 的成员，以及带有 LoadOptions 的其他成员，例如 LoadStringLoadOptions 和 LoadStreamLoadOptions。所有这些成员都是委托类型，允许指定一个自定义方法，该方法应在要测试的方法中替代方法调用被调用。单元测试方法 TestChampionsByCountry 使用带有一个字符串参数并返回 XElement 对象的 Lambda 表达式，将 XElement.Load 方法（带有一个参数）替换为 ShimXElement.LoadStringByCountry 方法中的实现。新实现。使用 Shim 时，有必要创建一个上下文，可以使用 ShimContext.Create 来完成。该上下文保持活动状态，直到 using 块结束时调用 Dispose 方法：

```
[TestMethod]
public void TestChampionsByCountry()
{
    using (ShimContext.Create())
    {
        ShimXElement.LoadString = s => XElement.Parse(FormulaSampleData());
        Formula f1 = new Formula();
        XElement actual = f1.ChampionsByCountry("Finland");
        Assert.AreEqual(FormulaVerificationData().ToString(),
            actual.ToString());
    }
}
```

虽然最好为要测试的代码提供灵活的实现，但 Fakes Framework 提供了一种有用的方法来更改实现，使其在测试目的下不依赖于外部资源。

## WINDOWS 8, WCF, WF, AND MORE

本章的最后一部分将探讨一些特定的应用程序类型。我们已经介绍了控制台和 WPF 应用程序；现在让我们深入了解 WCF、WF 和 Windows 8 应用程序。Windows 8 应用程序随 Visual Studio 2012 一起推出，但前提是你当然运行的是 Windows 8 系统。

## 使用 Visual Studio 2012 生成 WCF 应用程序

WCF 服务库是一个项目模板，用于创建可从客户端应用程序调用的服务，该服务使用的请求要么通过 HTTP、TCP 或其他网络协议使用 SOAP 协议，要么使用 REST 风格的通信形式。

WCF 服务应用程序的模板会自动创建服务协定、操作协定、数据协定和服务实现文件——你只需提供一个小型示例实现。

运行应用程序将同时启动服务器和客户端应用程序来测试服务。客户端应用程序的对话框如图 17-55 所示。如果主机服务器因某种原因无法启动，你可以从 Windows 通知区域接受此对话框以确定原因。如果不应启动主机，可以在项目属性中使用 WCF 选项将其禁用。

![](img/9fdff676649c44eb6299d9627f96c2c3_524_0.png)

图 17-55

WCF 测试客户端（参见图 17-56）因调试命令行参数设置 /client:"WcfTestClient.exe" 而启动。使用此对话框，你可以调用多种不同类型的服务调用（并非所有调用都受支持）。它可以轻松进行测试，并提供所发送的 SOAP 消息的相关信息。

![](img/9fdff676649c44eb6299d9627f96c2c3_524_1.png)

图 17-56

