

> 第 44 章“Windows Workflow Foundation 4”中介绍了动态活动和 Windows Workflow Foundation 4。

这里展示了一个简单示例，用于从文件动态加载 XAML 以创建对象树，并将对象树附加到容器元素（例如 StackPanel）。

```
FileStream stream = File.OpenRead("Demo1.xaml");
object tree = System.Windows.Markup.XamlReader.Load(stream);
container1.Children.Add(tree as UIElement);
```

## 摘要

在本章中，你已经了解了 XAML 的核心功能以及一些特定特性，例如依赖属性、附加属性和标记扩展。你已经了解了 XAML 的可扩展性，它是 WPF 和 WF 等其他技术的基础。在其他使用 XAML 的章节中，你可以看到这些 XAML 特性的许多不同用途。

你可以在本书的许多章节中阅读更多关于 XAML 的内容并看到 XAML 的实际应用。特别是，你应该阅读第 35 和 36 章以了解 WPF，第 37 章以了解 XPS，第 38 章以了解 Silverlight，以及第 44 章以了解 Windows Workflow Foundation。

下一章介绍 MEF（Managed Extensibility Framework，可扩展性框架）。

## 可扩展性框架

## 本章内容

- 可扩展性框架（Managed Extensibility Framework）的架构
- 契约
- 部件的导出和导入
- 托管应用程序使用的容器
- 用于查找部件的目录

加载项（或插件）允许你在稍后向应用程序添加功能。你可以创建一个托管应用程序，其功能会随时间不断增加——这些功能可能由你的开发团队编写，但不同供应商也可以通过创建加载项来扩展你的应用程序。

今天，许多不同的应用程序（例如 Internet Explorer 和 Visual Studio）都使用加载项。Internet Explorer 是一个托管应用程序，它提供了一个加载项框架，许多公司使用该框架在查看网页时提供扩展。Shockwave Flash 对象允许你查看带有 Flash 内容的网页。Google 工具栏提供了可以从 Internet Explorer 快速访问的特定 Google 功能。Visual Studio 也有一个加载项模型，允许你以不同级别的扩展来扩展 Visual Studio。

对于自定义应用程序，创建加载项模型以动态加载和使用程序集中的功能一直是可能的。但是，查找和使用加载项的所有问题都需要解决。可以使用可扩展性框架（Managed Extensibility Framework）自动完成此任务。

本章主要介绍的命名空间是 System.ComponentModel.Composition。

## MEF 架构

.NET 4 框架提供了两种用于编写动态加载加载项的灵活应用程序的技术。一种技术是可扩展性框架（MEF），本章将介绍这种技术。另一种自 .NET 3.5 起即可用的技术是可加载项框架（MAF），它在可下载的第 50 章“可加载项框架”中介绍。MAF 使用管道在加载项和宿主应用程序之间进行通信，这使得开发过程更加复杂，但也通过应用程序域甚至不同进程实现了加载项的隔离。就此而言，MEF 是这两种技术中更简单的一种。MAF 和 MEF 可以结合使用，以各自发挥优势（但也会增加一倍的工作量）。

MEF 由部件和容器构成，如图 28-1 所示。容器从目录中查找部件。目录在程序集或目录中查找部件。容器将导入连接到导出，从而使部件可供托管应用程序使用。

![](img/70ec1e507fa16a933b9a183760a019c9_809_0.png)

## 图 28-1

以下是部件加载的完整图景。部件在目录中被找到。目录使用导出来查找其部件。导出提供程序访问目录以提供来自目录的导出。多个导出提供程序可以链接在一起或用于自定义导出，例如，使用自定义导出提供程序仅允许特定用户或角色的部件。容器使用导出提供程序将导入连接到导出，并且它本身也是一个导出提供程序。

MEF 由三大类组成：用于托管的类、基元类和基于属性的机制类。托管类包括目录和容器。基元类可以用作基类，以扩展 MEF 架构并使用其他技术来连接导出和导入。当然，构成基于反射的属性机制实现的类（例如 Export 和 Import 特性）以及提供扩展方法的类（使使用基于属性的部件更加容易）也是 MEF 的一部分。

> MEF 的实现基于特性，这些特性标记应导出哪些部件，并将这些部件映射到导入。但是，该技术灵活，允许通过使用抽象基类 ComposablePart 和带有反射机制的扩展方法（来自类 ReflectionModelServices）来实现其他机制。此架构可以扩展，以便从 ComposablePart 派生类并提供其他扩展方法，以通过其他机制从加载项检索信息。

让我们从一个简单示例开始，以演示 MEF 架构。托管应用程序可以动态加载加载项。在 MEF 中，加载项被称为 *部件*。部件定义为 *导出*，并加载到 *导入* 部件的容器中。容器通过使用目录来查找部件。目录列出部件。

在此示例中，创建了一个简单的控制台应用程序作为宿主，用于托管来自库的计算器加载项。为了使宿主与计算器加载项独立，需要三个程序集。一个程序集 *SimpleContract* 包含加载项程序集和托管可执行文件共同使用的契约。加载项程序集 *SimpleCalculator* 实现契约程序集定义的契约。宿主使用契约程序集来调用加载项。

*SimpleContract* 程序集中的契约由两个接口定义：*ICalculator* 和 *IOperation*。*ICalculator* 接口定义了 *GetOperations()* 和 *Operate()* 方法。*GetOperations()* 方法返回加载项计算器支持的所有操作列表，而 *Operate()* 方法用于调用操作。此接口很灵活，因为计算器可以支持不同的操作。如果接口定义了 *Add()* 和 *Subtract()* 方法，而不是灵活的 *Operate()* 方法，则需要一个新版本的接口来支持 *Divide()* 和 *Multiply()* 方法。但是，使用本示例中定义的 *ICalculator* 接口，计算器可以提供任意数量的操作和任意数量的操作数。

```
using System.Collections.Generic;

namespace Wrox.ProCSharp.MEF
{
    public interface ICalculator
    {
        IList<IOperation> GetOperations();
        double Operate(IOperation operation, double[] operands);
    }
}
```

*ICalculator* 接口使用 *IOperation* 接口来返回操作列表并调用操作。*IOperation* 接口定义了只读属性 *Name* 和 *NumberOperands*。

```
namespace Wrox.ProCSharp.MEF
{
    public interface IOperation
    {
        string Name { get; }
        int NumberOperands { get; }
    }
}
```

*SimpleContract* 程序集不需要引用任何 MEF 程序集。它仅包含简单的 .NET 接口。

加载项程序集 *SimpleCalculator* 包含实现契约定义的接口的类。类 *Operation* 实现接口 *IOperation*。此类仅包含接口定义的两个属性。接口定义属性的 get 访问器；内部 set 访问器用于从程序集内部设置属性。

```
namespace Wrox.ProCSharp.MEF
{
    public class Operation : IOperation
    {
        public string Name { get; internal set; }
```

