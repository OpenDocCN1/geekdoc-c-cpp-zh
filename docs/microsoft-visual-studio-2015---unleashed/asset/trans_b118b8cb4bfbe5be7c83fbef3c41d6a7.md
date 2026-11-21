

## Programming Model

WPF 类库包含大约 1,600 个公共类型和 3,500 多个类。因此，它的应用程序编程接口（API）表面积比 ASP.NET 或 Windows Forms 大得多。正如你从 .NET 类库中所期望的那样，所有这些类都可以追溯其祖先到 System.Object。此外，大多数 WPF 类都基于所谓的基元素：UIElement、FrameworkElement、ContentElement 和 FrameworkContentElement 类。这些类负责基本项目呈现和布局功能，并包含在 System.Windows 命名空间中。

除了这四个基元素类之外，还有几个其他重要的基类驱动了 WPF 中的大量功能：

- Visual—此类是 WPF 中的核心渲染单元；UIElement 继承自 Visual，更高级别的类（如 Button）也是如此。
- DispatcherObject—此类支持 WPF 线程模型。
- Control—这是 WPF 中控件的基类。
- Application—Application 类封装了所有 WPF 应用程序；它提供应用程序生存期服务，包括 Run（启动应用程序）和 Exit（退出应用程序）的基本概念。

正如你所期望的，WPF 类库提供了你通常在 Windows 应用程序中找到的所有主要控件，例如按钮、标签、列表框和文本框。

以下代码片段显示了正在实例化的 WPF Button 控件，并将文本 Push Me 分配给按钮。请注意，控件结构很熟悉，但实际对象模型略有不同；WPF 中的 Button 对象没有我们从 ASP.NET 或 WinForms 按钮中期望的 .Text 属性。相反，它公开了 .Content 属性：

单击此处查看代码图像

```
System.Windows.Controls.Button btn = new Button();
btn.Content = "Push Me";
```

除了像这里所示的过程代码之外，WPF 还使我们能够使用一种称为 XAML 的标记语法以声明方式创建和操作对象。

## Extensible Application Markup Language

XAML 是一种 XML 方言，可用于描述 WPF 应用程序表示层的结构（例如，控件实例化、外观和布局）。

XAML 是各种 WPF 工具以声明方式定义对象和设置属性的主要方式。因此，将 XAML 与 HTML 进行比较很诱人。它确实扮演着类似的角色，因为 XAML 和 HTML 都是描述对象的声明方式。但 XAML 实际上与 .NET Framework 紧密耦合。事实上，XAML 实际上是在描述要创建哪些 .NET 对象，以及设置它们的属性和附加事件处理程序。WPF 工具（例如 Visual Studio 中的 WPF Designer）碰巧利用了 XAML，但严格来说，XAML 不是 WPF 的一部分。例如，你可以仅使用你选择的托管代码语言来编写整个 XAML 应用程序。因为 XAML 作为一种编程模型，为场景带来了几个重要优势，因此 WPF 世界及其以外的所有 Microsoft 和非 Microsoft 工具都大量利用它。例如，Windows Workflow Foundation 使用它来描述工作流。它也是在 Windows 8/10（甚至 Windows Phone）中创建 Windows Store 应用程序的方式之一。

就像我们之前做的那样，让我们创建一个 `Button` 对象并将一些文本分配给按钮。但这次，让我们使用 XAML 来定义它。

```
`<Button Content="Push Me"/>`
```

或者，我们可以这样写代码：

```
`<Button>Push Me</Button>`
```

基本上，当你在 XAML 中定义元素时，WPF 引擎会为你创建给定类型（本示例中的 `Button`）的实例。当你为属性赋值时，它将被翻译为将此值设置为新创建对象中与属性同名的属性（此处为 `Content`）。

**注意**

XAML 功能是 .NET 代码中可能实现功能的子集。
或者，换句话说，你在 XAML 中可以定义的任何内容都可以在代码中实现，但代码中完成的所有内容都不能在 XAML 中定义。

在典型的 WPF 应用程序中，XAML 通过 ASP.NET 引入的相同部分类范式与托管代码共存。换句话说，我们可能有一个 `MainForm.xaml` 文件，其中包含窗口的外观和感觉，以及一个 `MainForm.xaml.vb`（或 `.cs`）文件，其中包含对窗体上用户输入做出反应的代码。我们将在本章稍后深入了解 WPF Designer 时看到更多这方面的内容。

如果创建 WPF 应用程序不需要 XAML，为什么还需要它？鉴于你可以在 XAML 或托管代码中完成创建 UI 对象所需的任务，为什么 XAML 还要出现？有几个领域，声明语法变得非常重要。

### Syntax Parsing Simplicity

与所有基于 XML 的语言一样，XAML 对应用程序来说相对容易解析和理解。几位开发人员利用这一点，交付了用于 WPF 开发的轻量级工具，例如 XAMLPad。这也使工具供应商（包括 Microsoft）能够快速将理解 XAML 的产品推向市场。例如，Adobe Illustrator 有一个 XAML 插件，可让你生成 XAML，当然 Microsoft 不止一个而是两个读取和写入 XAML 的设计工具：Expression Design 和 Expression Blend。
XAML 与代码之间的边界也证明是外观与行为之间很好的分界线。在此场景中，XAML 用于定义 UI 对象和应用程序的整体外观和感觉，而过程代码用于实现业务逻辑并响应用户输入。这直接引出了 XAML 的另一个重要优势：协作。

### Collaboration

如果我们分离外观和行为，我们还可以获得项目团队成员（特别是设计师和开发人员之间）协作改进带来的好处。在 WPF 之前，设计师会依赖使用绘图程序创建的“平面”位图，甚至会依赖 PowerPoint 等应用程序来模拟应用程序的用户体验。当该设计最终移交给开发人员实现时，存在固有的脱节：编程工具不理解 2D 位图或 PowerPoint 分镜图。它们理解代码和对象。在反向方向，我们也有同样的问题：为设计师制作的工具不理解托管代码。例如，开发人员无法在 Visual Basic 中实现表单，然后将其交还给设计师进行审查和调整。

因此，开发人员被迫尽力重新创建设计团队交付的愿景。这是一种明显低劣的设计和构建应用程序的方式。但有了 XAML，这种情况发生了巨大变化。因为设计师现在可以使用高度可视化的工具，这些工具在幕后生成 XAML 设计（例如 Microsoft Expression Blend），开发人员可以简单地在 Visual Studio 中打开该 XAML 文件，并提供在代码隐藏文件中实现所需功能所需的编码“胶水”。在此过程中，我们完全保留了设计师原始愿景的保真度，因为开发人员的工具在说同一种语言。我们在反向方向也有完全的协作：开发人员对设计师 XAML 所做的更改可以在设计师工具中立即审查和调整。这个简单概念——设计和开发角色及工具之间共享代码库和语言——证明了在应用程序中利用 XAML 是一个有力的论据。

现在我们已经介绍了 WPF 的基础知识，让我们看看如何开始使用 Visual Studio 编写 WPF 应用程序。

## Introducing the WPF Designer

我们在第 6 章“介绍编辑器和设计器”中介绍了 WPF Designer。让我们回顾一下基础知识，然后继续更深入地讨论 WPF Designer。

WPF Designer 是 Visual Studio 中用于构建 WPF 窗口的 WYSIWYG 设计界面的工具。在许多方面，它的行为就像我们用于 Web 窗体和 Windows 窗体的设计器一样。但它实际上是一个全新的工具，与其 IDE 同类相比有一些细微差别。要查看设计器的实际运行情况，让我们在 Visual Studio 中创建一个新项目。我们要选择的项目模板是 WPF Application，它位于新建项目对话框的 Windows 类别中（参见图 21.3）。

