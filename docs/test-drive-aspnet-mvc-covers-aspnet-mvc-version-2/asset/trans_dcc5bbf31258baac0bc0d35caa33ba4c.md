
NUnit可以作为ZIP文件或Microsoft Installer (MSI)文件下载。⁶ MSI将NUnit安装到全局程序集缓存(GAC)中，这样在Visual Studio中创建新的单元测试项目时，可以更轻松地引用它。但是，ZIP是推荐的下载方式，因为对于每个项目，你希望所有人都使用相同版本的NUnit。因此，在解决方案中创建一个Lib目录（Library的缩写）来存储nunit.framework.dll等重要库，并将其检入源代码管理(SCM)。

在本书中，我们将引用Lib文件夹作为存储解决方案使用的.dll库的方式。作为第二部分和第三部分中完整解决方案的一部分，你将能够看到Lib文件夹如何存储nunit.framework.dll等文件。解压缩后，你可以在GetOrganized-Final文件夹中找到最终解决方案。

NUnit 2.5有一些不错的新增功能。它包含PNUnit的副本，允许我们在远程计算机上运行测试。这将使我们能够将NUnit用作性能测试的一部分。（其作者网站⁷上有一个有趣的PNUnit同时在六台不同机器上运行的视频演示）

这就涵盖了概念。现在让我们通过一个简单的TDD示例来学习。

## 2.2 测试驱动“Hello World”

TDD是一种可以应用于复杂系统的简单实践。TDD从一个测试开始，该测试对功能代码应该做什么提出断言。编写良好的测试会让你问自己，我需要做什么才能让这个测试通过？概括来说，答案是创建满足测试条件的最简单实现——既不多也不少。让我们从一个示例开始，这样你就可以在实践中看到这一点。

NUnit测试位于测试夹具类中，框架允许你使用特性[TestFixture]将类标记为夹具。测试本身是一个返回类型为void的常规方法，但标记有[Test]特性。

6. 你可以从 http://nunit.org 获取最新副本。

7. http://www.codesoftware.com/opdownloads2/oppnunit.aspx.

我们首先要处理的代码是经典的“Hello World”示例，带有一个小变化。我们不是将信息输出到屏幕，而是让类的方法返回这些神奇的词语。我们将把这分解为几个步骤。

### 编写测试

首先，我们需要创建一个名为HelloWorld的Visual Studio类库项目。通常，我们会将测试和功能代码分开，但对于这个第一个示例，我们就把两者都放在同一个解决方案中。其次，我们将创建第一个单元测试夹具：

```csharp
Download Hello/WelcomeTest.cs
using NUnit.Framework;

[TestFixture]
public class WelcomerTest
{
}
```

在这里，我们创建了一个名为WelcomerTest.cs的新类文件，它引用nunit.framework.dll。然后我们将特性[TestFixture]添加到了类中。测试夹具包含许多测试，重要的是要注意，由于我们将测试类Welcomer，因此我们将文件命名为WelcomerTest.cs。现在我们需要添加第一个测试：

```csharp
Download Hello/WelcomeTest.cs
[TestFixture]
public class WelcomerTest
{
    [Test]
    public void Should_Say_Hello_World()
    {
        // your testing happens here
    }
}
```

在这里，我们将[Test]特性应用到测试方法上。通常，做法是让测试以"Should..."开头，因为这迫使我们思考我们正在测试的类的行为。在这个示例中，就是Welcomer Should Say Hello World。注意，我们如何通过用下划线分隔每个单词来打破.NET使用大写字母命名方法的惯例。我们这样做是为了让测试更易于阅读。

接下来，我们将添加一个测试条件：

```csharp
Download Hello/WelcomeTest.cs

using NUnit.Framework;

[TestFixture]
public class WelcomerTest
{
    [Test]
    public void Should_Say_Hello_World()
    {
        Assert.AreEqual("Hello World", Welcomer.SayHello());
    }
}
```

现在需要对断言进行一些处理。NUnit有多种不同类型的断言，我们将在本书中使用。在这种情况下，我们使用AreEqual()方法。左侧参数始终是我们期望的，而右侧是实际输出。或者，你可以使用较新的语法来编写断言，使用That()方法。相同的断言读作如下：

```csharp
Assert.That("Hello World", Is.EqualTo(new Welcomer().SayHello()))
```

这种较新的断言风格从左到右阅读可能更自然。请随意使用你最熟悉的风格；但是，在本书的其余部分，我们将使用较旧的Assert.AreEqual()风格，因为它更简洁。

无论我们如何编写断言，测试都无法编译。这是因为我们没有Welcomer类，也没有名为SayHello()的静态方法。我们的下一步是添加该代码：

```csharp
Download Hello/Welcomer.cs

public class Welcomer
{
    public static string SayHello()
    {
        return string.Empty;
    }
}
```

通过添加返回空字符串的方法，我们的代码现在可以编译了。代码可以编译后，我们就完成了循环的第一步——我们编写了第一个测试。现在我们想确保当我们执行测试时，它会失败，因为我们还没有编写使其通过的功能代码。

![](img/320cd084e0bdaf97366e27906718bb67_27_0.png)

图2.3：ReSharper单元测试运行器显示哪些测试失败了。在你的屏幕上，你会看到这个进度条变为红色。

### 观察测试失败

如果你使用的是Visual Studio 2008 Professional，那么使用插件来运行测试是你的最佳选择。我强烈推荐使用JetBrains的ReSharper。在第1.2节“插入ReSharper”（第23页）中，我们回顾了它的功能和主要优势。这个工具在许多方面帮助我们；它还拥有自己的NUnit测试运行器。如果你安装了ReSharper，你可以看到测试现在失败了（图2.3）。否则，你可以使用TestDriven.Net：一个免费插件，允许你运行和调试单元测试。⁸ 或者，nunit-gui.exe随NUnit一起打包，是运行测试的另一种可视化方式。如果你熟悉命令行，你也可以使用nunit-console.exe实用程序像这样运行测试：

```
C:\Program Files\NUnit 2.5.5\bin\net-2.0>
nunit-console "C:\Projects\HelloWorldTDD\HelloWorldTDD.csproj"
```

上一节假设你已在目录Projects\HelloWorldTDD中创建了HelloWorld解决方案。它还假设你已使用MSI安装了NUnit。命令行实用程序nunit-console.exe可以直接针对Visual Studio项目文件运行，在此例中为HelloWorldTDD.csproj。从命令行运行测试在构建和部署应用程序时也很有用。我们将在第12.2节“将单元测试添加到构建中”（第254页）讨论此问题。

如预期，测试失败，单元测试运行器显示测试正在失败。这完成了TDD循环的第二步。

8. http://www.testdriven.net/

![](img/320cd084e0bdaf97366e27906718bb67_28_0.png)

图2.4：成功消息表示所有测试都通过了。在彩色屏幕上，你会看到一个绿色条。

### 使测试通过

现在我们将切换到_功能代码_以使此测试通过：

```csharp
Download Hello/Welcomer.cs

public class Welcomer
{
    public static string SayHello()
    {
        return "Hello World";
    }
}
```

太好了，测试通过了（图2.4）！我们不得不将SayHello()返回的字符串更改为Hello World。我们现在可以重构代码，看看是否可以清理它或减少重复，但它目前看起来不错。现在我们可以重新开始整个循环，为下一个需求编写另一个测试。

TDD不仅仅是一种测试代码的方法。它是一种通过小步增量来驱动设计的方法。一些开发者说TDD代表“测试驱动设计”，因为先编写测试会强烈影响你的应用程序架构，使其更松耦合和模块化。这种设计方法产生更多灵活性和更易于理解的代码。

掌握TDD需要大量实践，在本书中你将获得大量实践。但是，如果你想了解更多关于TDD的内容，我强烈推荐Kent Beck的书_测试驱动开发：通过示例_ [Bec02]。虽然本书使用Java和Python来讲解示例，但这些原则适用于C#和ASP.NET MVC。
