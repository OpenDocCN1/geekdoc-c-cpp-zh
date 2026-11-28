

```
Download workingWithControllers/TopicTest.cs

[TestFixture]
public class TopicTest
{
    private Topic workTopic;

    [SetUp]
    public void Setup()
    {
        workTopic = new Topic { Id = 1,
            Color = Color.White, Name = "Work" };
    }

    [Test]
    public void Should_Be_Equal_By_Value()
    {
        var anotherWorkTopic = new Topic { Id = 1,
            Color = Color.White, Name = "Work" };
        Assert.AreEqual(workTopic, anotherWorkTopic);
    }

    [Test]
    public void Should_Not_Be_Equal_By_Value()
    {
        var personalTopic = new Topic { Id = 2,
            Color = Color.Red, Name = "Personal" };
        Assert.AreNotEqual(workTopic, personalTopic);
    }
}
```

TopicTest 包含两个独立的测试，一个是两个对象相同，另一个是两个对象不同。这里，我们在第 6 行使用了 [Setup] 特性。我们在每个 [Test] 之前运行 [Setup]；我们用它来重构测试以共享公共代码。在此例中，我们希望在两个测试之间共享主题 Work。这是将 DRY 原则应用于测试代码的一个好示例。第一个测试 Should_Be_Equal_By_Value() 比较两个值相同的对象。第二个测试 Should_Not_Be_Equal_By_Value() 断言两个值不同的 Topics 不相等。让我们使这些测试通过：

```
Download workingWithControllers/Topic.cs

public class Topic
{
    public static List<Topic> Topics = new List<Topic>
    {
        new Topic { Id = 1, Color = Color.Red, Name = "Work" },
        new Topic { Id = 2, Color = Color.Blue, Name = "Home" }
    };

    public int Id { get; set; }
    public Color Color { get; set; }
    public string Name { get; set; }

    public override bool Equals(object obj)
    {
        // reference equality check
        // if (ReferenceEquals(this, obj)) return true;
        // type equality check
        if (obj.GetType() != typeof(Topic)) return false;

        var other = obj as Topic;

        return other.Id == Id
            && other.Color.Equals(Color)
            && Equals(other.Name, Name);
    }

    public override int GetHashCode()
    {
        return Id; // required for assisting with collections
    }
}
```

在 Equals() 内部，我们在第 20 行将传入的对象强制转换为 Topic。我们这样做是为了能在第 22 行比较所有字段。这使得我们的两个测试都通过。我们没有测试 null 或引用检查，但实现已在注释中提供。我们还需要重写 GetHashCode() 以帮助支持集合，例如 `List<Topic>`。实现 Equals() 的另一种方法是使用 ReSharper 快捷方式（参见下一页的侧边栏）。让我们回到让控制器测试通过。

## 让 TopicController 通过

我们已经有了可用的 Equals()，因此可以回到实现控制器，通过让 TopicControllerTest 通过来实现。

![](img/320cd084e0bdaf97366e27906718bb67_63_0.png)

```
public class TopicController : Controller
{
    // GET: /Topic/

    public ActionResult Index()
    {
        ViewData.Model = Topic.Topics;
        return View();
    }
}
```

## ReSharper 提示：生成 Equals

ReSharper 可以以多种方式生成代码。在类文本编辑器内部使用快捷方式 [Alt+Ins] 会打开一个对话框，其中包含你想要生成的代码类型选项。ReSharper 最有用的生成器之一是相等性生成器。生成器对话框会询问你希望在 Equals() 和 GetHashCode() 方法中包含哪些字段。

因为 ReSharper 使用良好的算法，而且这不是你自己编写的代码，如果你使用此功能，可以跳过对 Equals() 的测试驱动。如果测试代码覆盖率是问题且你使用 NCover，*请在 Equals() 和 GetHashCode() 方法上应用 [IgnoreFromCoverage] 特性。

* http://nocover.sourceforge.net/

这段代码类似于第 3.2 节“我们的第一个测试”第 47 页中的 TodoController。我们将模型分配给 Topics 列表，然后呈现视图。

在为该操作生成视图之前，让我们回到我们的 Topic。目前我们使用 System.Color 来存储想要显示的确切颜色。HTML 使用十六进制值来呈现颜色，因此我们需要转换它。让我们编写一个测试来验证我们的模型是否能够做到这一点：

Download workingWithControllers/TopicTest.cs

```
[Test]
public void Should_Convert_Color_To_Hex_Value()
{
    var aShadeOfRedTopic =
        new Topic { Color = Color.FromArgb(0, 208, 0, 0)};
    Assert.AreEqual("#D00000",
        aShadeOfRedTopic.ColorInWebHex());
}
```

我们想要断言我们创建的红色阴影被转换为浏览器可以读取的等效红色。现在让我们使其通过：

Download workingWithControllers/Topic.cs

```
using System.Drawing;

// omit class definition

public string ColorInWebHex()
{
    return ColorTranslator.ToHtml(Color);
}
```

## ReSharper 提示：使用 using 语句

“魔法键” [Alt+Enter] 的另一个有用功能是能够为我们引入 using 语句。只需将光标放在导致错误的文本上，然后按 [Alt+Enter] 即可引入适当的 using 语句。

为了使此代码工作，我们将使用 ColorTranslator 类，它将颜色转换为浏览器可以使用的十六进制值。该类来自 .NET 标准库，可以通过包含 System.Drawing 来引用（参见当前页的侧边栏）。我们的测试现在已通过，我们已准备好视图。

在此例中，我们需要的不仅仅是默认生成的视图。由于我们正在处理 Color 属性，我们实际上可以显示颜色，而不仅仅是颜色的名称。默认视图模板不适用于非原始类型，例如 System.Color。这意味着你通常需要修改视图文件，以使其呈现模型中的所有信息。

生成视图时，请记住将其设为类型为 Topic 的强类型视图，并将 View Content 设置为 List。这将创建视图文件 Views/Topic/Index.aspx，我们将按如下方式修改它：

```
<td style="color: white;
background-color: <%= item.Color.InWebHex() %>">
<%= Html.Encode(item.Name) %>
</td>
```

在第 2 行，我们将主题 Name 的背景设置为与其 Color 匹配。

这就处理了显示 Topics 的问题，但现在我们需要能够创建它们。

### 4.2 使用 FormCollection 和 TempData 对象

到目前为止，我们一直依赖 MVC 的模型绑定来将诸如 todo 之类的复杂对象从视图转换回控制器。有时，如我们的 Topic 模型的情况，默认绑定对我们不起作用。这是因为 Topic 内部有一个 System.Color。这是一种非原始类型，不像 string 或 int 那样容易映射回去。

幸运的是，MVC 有一个名为 FormCollection 的类，可以帮助我们将 Topic 的颜色映射到新对象。我们还将第一次使用 TempData；它允许我们在会话中存储信息一个往返（参见下一页的 Joe Asks...）。

```
[Test]
public void Should_Create_Topic_And_Notify_The_User()
{
    var professionalDevelopment = new Topic { Id = 3,
        Color = ColorTranslator.FromHtml("#000000"),
        Name = "Professional Development" };

    var formValues = new FormCollection();
    formValues.Add("Id", professionalDevelopment.Id.ToString());
    formValues.Add("Name", professionalDevelopment.Name);
    formValues.Add("Color",
        professionalDevelopment.Color.InWebHex().Trim('#'));

    var controller = new TopicController();
    var result = (RedirectToRouteResult) controller.Create(formValues);
    Assert.Contains(professionalDevelopment, Topic.Topics);
    Assert.AreEqual("Index", result.RouteValues["action"]);
    Assert.AreEqual("Your topic has been added successfully.",
        controller.TempData["message"]);
}
```

FormCollection 类表示页面请求中传入的键值对集合。默认情况下，当我们生成控制器时，Create 和 Edit 操作方法使用这些而不是模型绑定（此绑定在第 10.2 节“使用模型绑定在请求中发送 XML”第 217 页中有更详细的讨论）。因为我们有一个非原始类型，例如 Color，它没有用于十六进制值（如 #FFFFFFF）的 setter，我们可以使用 FormCollection 来确保其被正确翻译。我们借助 System.Drawing 中的 ColorTranslator 来实现这一点。我们还需要 Trim() 掉 #，因为我们将在 Create 视图中使用的颜色选择器小部件不会将该字符添加到输出中。

- 这里我们确保 Topic 实际上已添加到模型的静态列表中。
- 控制器成功重定向到 Index() 操作。
- 这是我们第一次使用 TempData。它是一组对象，由一个称为 temp- 的唯一字符串访问和存储。

