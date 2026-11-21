

你也可以通过键盘上的 F4 键，或者右键单击并单击“代码”选项来查看代码。

当你从主菜单栏中选择“视图”，然后选择“代码”时，IDE 将如图 10-21 所示。此代码（以及当前隐藏的更多内容）已为你自动生成。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_463_0.png)

图 10-21 C# 生成的示例代码

## 两真一假：使用 Visual Studio IDE 设计窗体

- 1. Visual Studio IDE 允许你使用可视化环境来设计窗体。
- 2. Visual C# 中的一些关键功能包括工具箱、窗体设计器和解决方案资源管理器。
- 3. 创建 Windows 窗体项目时，Visual C# 默认将项目命名为 MyFirstForm。

错误的陈述是 #3。创建 Windows 窗体项目时，Visual C# 会默认命名项目。

## 了解 IDE 创建的代码

使用 Visual Studio IDE，只需几次按键即可轻松创建复杂的窗体。但是，如果你不理解所创建窗体背后的代码，就不能说你真正掌握了 C# 语言，也无法轻松排查问题。到目前为止，你所学的一切都已为你理解视觉设计窗体背后的代码做好准备。生成的代码只是一组 C# 语句和方法调用，与你在本书中使用过的语句类似。当你使用 IDE 中的设计器设计窗体时，可以节省大量输入，从而减少你创建的错误。如图 10-21 所示，即使是创建一个只带一个按钮的简单窗体，也需要大量代码。请逐段检查代码。

> 由于 IDE 自动生成代码，因此使用 IDE 创建的程序通常比你手动编写的程序更难查找和更正错误。

图 10-21 中的代码包含以下 using 语句列表：

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
```

你在之前的程序中已经放置过许多类似的语句。这些语句只是列出程序将使用的类的命名空间。

图 10-21 中的下一段代码使用程序员启动此 C# Windows 项目时提供的名称创建一个命名空间：namespace WindowsFormsApplication1。自第 1 章以来，你一直在使用 System 命名空间。使用 IDE 时，C# 会为你创建一个命名空间。命名空间声明后跟一个左花括号，几条语句之后是匹配的右花括号。

在图 10-21 中，你可以看到 Form1 类的声明，如下所示：

```
public partial class Form1 : Form
{
    public Form1()
        InitializeComponent();
    }
}
```

Form1 名称由系统默认提供；如果需要，可以使用窗体的 Name 属性更改此名称。Form1 类标头显示该类继承自 Form 类。类标头后跟一个左花括号，几行之后是匹配的右花括号。

> 但是，本书中的许多示例都使用组件的原始名称，以便将更改降到最低，让你能够专注于当前主题。

Form1 类被声明为 partial 类。如你所料，partial 类只包含类的一部分；其余部分分布在多个文件中。（类的其余部分将在稍后讨论。）

> 在第 7 章中，你了解到 partial 是一个上下文关键字，类似于 get 和 set。

Form1 类包含一个方法——一个构造函数。它看起来与你创建的许多其他构造函数类似：它是 public 的，没有返回类型，并且与类同名。Form1() 构造函数没有参数，包含一条语句——对名为 InitializeComponent() 的方法的调用。

在图 10-21 中，请注意 Form1.cs 下方的 Form1.Designer.cs 节点。图 10-22 显示了在选择 Form1.Designer.cs 图标以揭示更多 partial Form1() 类内容后的 IDE。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_465_0.png)

图 10-22 在解决方案资源管理器中双击 Form1.Designer 节点后，IDE 中揭示的代码

你在图 10-22 中可以看到的自动生成代码的重要部分包括：

- 注释
- Dispose() 方法
- 对象声明

你可以揭示的代码的其他部分（你将在后续图中看到）包括：

- InitializeComponent() 方法
- 预处理器指令
- Main() 方法

以下各节将介绍生成代码的每个部分。同样，你可能需要向下滚动才能看到它。

## 注释

图 10-22 中的代码包含许多注释，例如：

```
/// <summary>
/// Clean up any resources being used.
/// </summary>
```

在其他 C# 程序中，你已经看到过许多以双斜杠开头的行注释。C# 使用三个斜杠 (///) 来开始 XML 注释。当 C# 在代码中插入 <summary> 和 </summary> 标签对时，它允许 Visual Studio 的 IntelliSense 功能显示标签之间包含的成员的其他信息。IntelliSense 功能会在 Visual Studio IDE 中为你自动完成语句。

> 请回顾，你最初是在学习第 1 章中的块注释和行注释时了解 XML 注释的。请回顾，XML 代表可扩展标记语言。要获取更多信息，请在 Visual Studio 帮助设施中搜索 XML；它将把你引导至几篇讨论 XML 的文章。

## Dispose() 方法

图 10-22 中由 C# 创建并在 IDE 中可见的代码包含一个名为 Dispose() 的方法，如下所示：

```
protected override void Dispose(bool disposing)
{
    if (disposing && (components != null))
    {
        components.Dispose();
    }
    base.Dispose(disposing);
}
```

到现在，你应该对方法中的大多数元素都很熟悉和自如：

- 此方法是 protected 的，意味着任何子类都可以访问它。
- 方法标头使用 override 术语，意味着它重写名为 IDisposable 的接口中同名的方法。该接口提供一种释放程序资源（例如一次只能由一个程序使用的文件）的机制。此方法包含在关闭窗体时所需的任何清理活动。当你编写会留下打开文件或其他未完成事务的应用程序时，可能需要向此方法添加语句。你不需要了解 Dispose() 方法的所有细节即可创建可用的程序。C# 已为你创建了该方法，目前，你可以让 C# 处理对你不可见的清理任务。
- 该方法的返回类型是 void，因此该方法不会向调用它的任何方法返回任何内容。
- 该方法接受一个 bool 参数。
- 该方法包含一个 if 语句和对其基类中另一个方法的调用。

## 对象声明

在图 10-22 的 Form1 类中，你可以看到两个对象声明：

```
private System.ComponentModel.IContainer components = null;
private System.Windows.Forms.Button button1;
```

第一条语句声明设计器使用的名为 components 的对象。第二条语句声明名为 button1 的对象。当程序员将按钮拖到窗体表面时，此对象声明被添加到代码中。如果需要，可以将按钮的访问权限从 private 更改为 public，但它被定义为 private，因为它仅在该类中使用。你还可以删除完全限定的 System.Windows.Forms.Button 类名并将其替换为 Button，因为文件顶部的 using 语句包含 System.Windows.Forms。你还可以将 button1 的名称更改为选择的任何其他合法标识符。但是，如果在声明中删除 button1 并将其替换为新名称，则必须确保更改程序中 button1 的每个实例。更安全且推荐的替代方案是在 IDE 中更改 button1 的 Name 属性。（你在 Name 属性的设置框中更改它，可以在设计器视图的属性窗口中找到该框。你可以在图 10-19 的右下角看到属性窗口。你将在本章稍后的“你来做”部分有机会执行类似步骤。）当你在属性窗口中更改控件的 Name 属性时，对控件的每个引用都将替换为其新标识符。

> 注意：如果在代码中更改 button1 的 Name 属性，请切换到设计器视图，然后双击按钮以切换回代码视图。你会发现 button1 的每个实例都已更改为你分配的新名称。

当你创建包含复选框、标签或更多按钮等其他对象的更复杂窗体时，代码中将声明更多对象。

## InitializeComponent() 方法

在图 10-22 中，button1 声明上方出现一个带有“Windows 窗体设计器生成的代码”标签的灰显矩形。其左侧是一个带有加号 (+) 的节点。如果双击该框，将显示其他代码，如图 10-23 所示。名为 InitializeComponent() 的方法占据了新显示代码的大部分。

InitializeComponent() 方法包含所有组件初始化任务。方法中的许多语句对你来说应该很熟悉。这些语句反映了为窗体选定的属性生成的代码。例如，button1.Text 和 Form this.Text 属性包含类似于你在不使用 Visual Studio 设计环境而“手动”创建 GUI 应用程序时会在代码中键入的值。同样，以下语句设置绘图大小：

```
this.button1.Size = new System.Drawing.Size(75, 23);
```

