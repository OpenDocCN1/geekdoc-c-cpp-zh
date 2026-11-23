

## 创建单元测试

以下示例测试一个非常简单的方法。类 DeepThought 包含 TheAnswerToTheUltimateQuestionOfLifeTheUniverseAndEverything 方法，该方法返回 42 作为结果。为了确保没有人将该方法更改为返回错误的结果（也许有人没有读过《银河系漫游指南》），创建了一个单元测试：

```
public class DeepThought
{
    public int TheAnswerToTheUltimateQuestionOfLifeTheUniverseAndEverything()
    {
        return 42;
    }
}
```

要创建单元测试，Visual C# 项目组中提供了单元测试项目模板。单元测试类使用 TestClass 特性标记，测试方法使用 TestMethod 特性标记。实现代码创建 DeepThought 的实例并调用要测试的方法 TheAnswerToTheUltimateQuestionOfLifeTheUniverseAndEverything。使用 Assert.AreEqual 将返回值与值 42 进行比较。如果 Assert.AreEqual 失败，则测试失败：

```
[TestClass]
public class TestProgram
{
    [TestMethod]
    public void TestTheAnswerToTheUltimateQuestionOfLifeTheUniverseAndEverything()
    {
        int expected = 42;
        DeepThought f1 = new DeepThought();
        int actual = f1.TheAnswerToTheUltimateQuestionOfLifeTheUniverseAndEverything();
        Assert.AreEqual(expected, actual);
    }
}
```

## 运行单元测试

使用测试资源管理器（通过 测试 ➤ 窗口 ➤ 测试资源管理器 打开），可以从解决方案运行测试（参见图 17-52）。

![](img/9fdff676649c44eb6299d9627f96c2c3_517_0.png)

图 17-52

图 17-53 显示了一个失败的测试，其中包含有关失败的所有详细信息。

![](img/9fdff676649c44eb6299d9627f96c2c3_518_0.png)

图 17-53

当然，这是一个非常简单的场景，因此测试通常不会那么简单。例如，方法可以抛出异常；它们可以有不同的路径来返回其他值；并且它们可以使用其他代码（例如，数据库访问代码或被调用的服务），这些代码不应与单元一起进行测试。现在，您将查看单元测试的更复杂场景。

以下类 `StringSample` 定义了一个带有字符串参数的构造函数，并包含方法 `GetStringDemo`，该方法根据 `first` 和 `second` 参数使用不同的路径，并返回由这些参数和类的字段成员生成的字符串：

```
public class StringSample
{
    public StringSample(string init)
    {
        if (init == null)
            throw new ArgumentNullException("init");
        this.init = init;
    }

    private string init;

    public string GetStringDemo(string first, string second)
    {
        if (first == null)
            throw new ArgumentNullException("first");
        if (string.IsNullOrEmpty(first))
            throw new ArgumentOutOfRangeException("empty string is not allowed", first);
        if (second == null)
            throw new ArgumentNullException("second");
        if (second.Length > first.Length)
            throw new ArgumentOutOfRangeException("second",
                "must be shorter than or equal to first");

        int startIndex = first.IndexOf(second);
        if (startIndex < 0)
        {
            return string.Format("{0} not found in {1}", second, first);
        }
        else if (startIndex < 5)
        {
            return string.Format("removed {0} from {1}: {2}", second, first,
                first.Remove(startIndex, second.Length));
        }
        else
            return init.ToUpperInvariant();
    }
}
```

单元测试应测试每个可能的执行路径，并检查异常，如下文所述。

## 预期异常

调用 StringSample 类的构造函数并使用 null 调用方法 GetStringDemo 时，预期会出现 ArgumentNullException。可以轻松使用测试代码完成此操作，如下示例所示，将 ExpectedException 特性应用于测试方法。这样，测试方法在出现异常时即可成功：

```
[TestMethod]
[ExpectedException(typeof(ArgumentNullException))]
public void TestStringSampleNull()
{
    StringSample sample = new StringSample(null);
}
```

GetStringDemo 方法抛出的异常可以以类似方式处理。

## 测试所有代码路径

要测试所有代码路径，可以创建多个测试，每个测试采用不同的路径。以下测试示例将字符串 a 和 b 传递给 GetStringDemo 方法。由于第二个字符串不包含在第一个字符串中，因此适用 if 语句的第一个路径。相应地检查结果：

```
[TestMethod]
public void GetStringDemoAB()
{
    string expected = "b not found in a";
    StringSample sample = new StringSample(String.Empty);
    string actual = sample.GetStringDemo("a", "b");
    Assert.AreEqual(expected, actual);
}
```

下一个测试方法验证 GetStringDemo 方法的另一条路径。在这里，第二个字符串在第一个字符串中找到，且索引小于 5；因此，结果为 if 语句的第二个代码块：

```
[TestMethod]
public void GetStringDemoABCD()
{
    string expected = "removed bc from abcd: ad";
    StringSample sample = new StringSample(String.Empty);
    string actual = sample.GetStringDemo("abcd", "bc");
    Assert.AreEqual(expected, actual);
}
```

所有代码路径都可以以类似方式进行测试。要查看单元测试覆盖了哪些代码以及哪些代码仍缺失，可以打开代码覆盖率结果窗口，如图 17-54 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_520_0.png)

图 17-54

## 外部依赖项

许多方法依赖于应用程序无法控制的某些功能，例如，调用 Web 服务或访问数据库。在某些测试运行期间，服务或数据库可能不可用，这会测试这些外部资源的可用性。或者更糟的是，数据库或服务可能会随时间返回不同的数据，很难将其与预期数据进行比较。这必须从单元测试中排除。

以下示例依赖于外部功能。方法 ChampionsByCountry 从 Web 服务器访问一个 XML 文件，该文件包含带有 Firstname、Lastname、Wins 和 Country 元素的 Formula-1 世界冠军列表。该列表按国家筛选，并使用 Wins 元素的值按数字顺序排序。返回的数据是一个包含转换后的 XML 代码的 XElement：

```
public XElement ChampionsByCountry(string country)
{
    XElement champions = XElement.Load(
        "http://www.cninnovation.com/downloads/Racers.xml");
    var q = from r in champions.Elements("Racer")
            where r.Element("Country").Value == country
            orderby int.Parse(r.Element("Wins").Value) descending
            select new XElement("Racer",
                new XAttribute("Firstname", r.Element("Firstname").Value + " ** "),
                new XElement("Lastname", r.Element("Lastname").Value),
                new XAttribute("Country", r.Element("Country").Value),
                new XAttribute("Wins", r.Element("Wins").Value));
    return new XElement("Racers", q.ToArray());
}
```

> 注意 有关 LINQ to XML 的更多信息，请阅读第 34 章“操作 XML”。

对此方法应执行单元测试。测试不应依赖于服务器上的数据源。服务器不可用是一个问题，但也可以预期服务器上的数据会随时间变化，以返回新的冠军和其他值。当前测试应确保按预期进行筛选，返回正确筛选的列表，并且顺序正确。

创建独立于数据源的单元测试的一种方法是，通过使用返回 XElement 的工厂来重构 ChampionsByCountry 方法的实现，以用可独立于数据源的内容替换 XElement.Load 方法。接口 IChampionsLoader 定义了一个带有 LoadChampions 方法的接口，可用于替换上述方法：

```
public interface IChampionsLoader
{
    XElement LoadChampions();
}
```

