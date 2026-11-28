

public decimal PartsCharges
{
    get { return _partsCharges; }
    set { _partsCharges = value; }
}
// LaborCharges property
public decimal LaborCharges
{
    get { return _laborCharges; }
    set { _laborCharges = value; }
}
// TaxRate property
public decimal TaxRate
{
    get { return _taxRate; }
    set { _taxRate = value; }
}
// SalesTax property (read-only)
public decimal SalesTax
{
    get { return _partsCharges * _taxRate; }
}
// TotalCharges property (read-only)
public decimal TotalCharges
{
    get
    {
        return _partsCharges + _laborCharges +
               (_partsCharges * _taxRate);
    }
}

## 这仅仅是个开始

你应该将本节讨论的过程仅视为一个起点。重要的是要认识到，设计面向对象应用程序是一个迭代过程。你可能需要多次尝试才能识别出所需的所有类并确定它们的所有职责。随着设计过程的展开，你将对问题有更深入的理解，并因此看到改进设计的方法。

### 检查点

- 9.19 什么是问题域？
- 9.20 在设计面向对象应用程序时，谁应该编写问题域的描述？
- 9.21 如何在问题域描述中识别潜在的类？
- 9.22 类的职责是什么？
- 9.23 为了确定类的职责，你应该提出哪两个问题？
- 9.24 类的所有操作是否总会直接在问题域描述中提及？

## 9.6 在项目中创建多个窗体

概念：一个 Visual C# 项目可以包含多个窗体。每个窗体都有自己的类，可以实例化并在屏幕上显示。

到目前为止，你创建的应用程序只使用了一个名为 Form1 的窗体。当应用程序运行时，会显示 Form1 窗体，当 Form1 窗体关闭时，应用程序结束。但是，你在项目中并不局限于使用一个窗体。你可以在项目中创建多个窗体，用作对话框、显示错误消息等等。然后，你可以在需要时显示这些窗体。

Visual C# 项目中的每个窗体都有一个类。例如，如果项目中有一个名为 Form1 的窗体，那么项目中就有一个名为 Form1 的类，存储在名为 Form1.cs 的文件中。当你向项目添加更多窗体时，你会添加更多类，这些类存储在各自的文件中。当你为特定窗体的控件创建事件处理程序时，你将它们作为该窗体类中的方法来编写。

### 重命名 Form1 窗体

当你向 Visual C# 项目添加窗体时，它们会被赋予默认名称，例如 Form1、Form2 等等。如果项目中只有一个窗体，没有充分理由更改窗体名称。但是，当项目中有多个窗体时，你应该为每个窗体赋予一个描述其用途的有意义的名称。

在向项目添加新窗体之前，最好先更改 Form1 窗体的名称。在本书中，我们总是将 Form1 窗体的名称更改为 MainForm，因为它通常是应用程序中的主窗体。要更改窗体名称，请使用解决方案资源管理器将 Form1.cs 文件的名称更改为 MainForm.cs。执行此操作时，Visual Studio 会自动将 Form1 窗体的名称更改为 MainForm。请遵循以下步骤：

- 1. 右键单击解决方案资源管理器中出现的 Form1.cs 条目。应会出现图 9-18 所示的弹出菜单。

图 9-18 在解决方案资源管理器中右键单击窗体文件

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_604_0.png)

- 2. 从弹出菜单中选择“重命名”。

- 3. 在解决方案资源管理器中，窗体的文件名应会被高亮显示。键入新名称 MainForm.cs，然后按 [Enter] 键。（请务必键入 .cs 扩展名。）

- 4. 接下来将出现图 9-19 所示的对话框。单击“是”以重命名窗体。

图 9-19 单击“是”以重命名窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_605_0.png)

图 9-20 显示了将 Form1.cs 文件重命名为 MainForm.cs 后的解决方案资源管理器示例。

图 9-20 窗体文件已重命名为 MainForm.cs

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_605_1.png)

### 向项目添加新窗体

要向项目添加新窗体，请执行以下步骤：

- 1. 单击 Visual Studio 菜单栏上的“项目”，然后从“项目”菜单中选择“添加 Windows 窗体...”。应会出现图 9-21 所示的“添加新项”窗口。

- 2. 在“添加新项”窗口底部附近，会出现一个“名称”文本框，你可以在其中指定新窗体的文件名。最初，这里会显示一个默认名称。（请注意，在图 9-21 中，默认名称 Form1.cs 会出现。你屏幕上显示的实际名称可能不同。）将“名称”文本框中显示的默认名称更改为更具描述性的名称。例如，如果你想将新窗体命名为 ErrorForm，请在“名称”文本框中输入 ErrorForm.cs。（确保你在输入的文件名中指定 .cs 扩展名。）

- 3. 单击“添加”按钮。

完成这些步骤后，一个新的空白窗体将被添加到你的项目中。新窗体将在设计器中显示，新窗体的文件条目将出现在解决方案资源管理器中。图 9-22 显示了包含两个窗体文件（ErrorForm.cs 和 MainForm.cs）的解决方案资源管理器示例。一旦你将窗体添加到项目中，就可以在上面放置任何想要的控件，并为其编写必要的事件处理程序。

图 9-21 “添加新项”窗口

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_606_0.png)

图 9-22 显示两个窗体的解决方案资源管理器窗口

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_606_1.png)

### 在窗体和窗体代码之间切换

在 Visual Studio 中，你可以通过双击解决方案资源管理器窗口中窗体的条目，轻松地将视图切换到另一个窗体。然后，窗体将在设计器中显示。你还可以使用设计器顶部出现的选项卡来显示不同的窗体或其代码。例如，请看图 9-23。它显示了包含两个窗体（ErrorForm 和 MainForm）的项目中出现的选项卡。显示 [Design] 标识符的选项卡会导致窗体在设计窗口中显示。没有该标识符的选项卡会导致窗体的代码在代码编辑器中显示。

当你在代码编辑器中打开窗体时，你会看到多个 using 指令、一个命名空间声明以及窗体的类。图 9-24 显示了一个示例。图中的文件包含名为 ErrorForm 的窗体的代码。请注意，窗体的类名为 ErrorForm。

图 9-23 设计器选项卡

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_607_0.png)

图 9-24 包含窗体类的源代码文件

```
ErrorForm.cs [Design] x ErrorForm.cs ... MainForm.cs [Design] ... MainForm.cs
#region Example Project
#region Example Project ErrorForm
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Example_Project
{
    public partial class ErrorForm : Form
    {
        public ErrorForm()
        {
            InitializeComponent();
        }
    }
}
```

### 删除窗体

如果你希望从项目中删除窗体并从磁盘上删除其文件，请执行以下步骤。

- 1. 右键单击解决方案资源管理器窗口中窗体的条目。
- 2. 在弹出菜单上，单击“删除”。

如果你希望从项目中删除窗体但不想从磁盘上删除其文件，请执行以下步骤。

- 1. 右键单击解决方案资源管理器窗口中窗体的条目。
- 2. 在弹出菜单上单击“从项目中排除”。

### 显示窗体

在应用程序的代码中，显示窗体的第一步是创建窗体类的实例。例如，假设项目中有一个名为 ErrorForm 的窗体。以下语句创建 ErrorForm 类的实例：

```
ErrorForm myErrorForm = new ErrorForm();
```

此语句声明一个名为 myErrorForm 的引用变量。它还在内存中创建 ErrorForm 类的一个对象，并将对该对象的引用赋给 myErrorForm 变量。执行此语句后，你将能够使用 myErrorForm 变量对窗体执行操作。

创建窗体类的实例并不会在屏幕上显示窗体。下一步是调用窗体的 ShowDialog 方法。以下是一个示例：

```
myErrorForm.ShowDialog();
```

ShowDialog 方法在屏幕上显示窗体，并将焦点交给该窗体。这意味着应用程序的控制权转移到窗体。当用户关闭窗体时，应用程序的控制权返回到调用 ShowDialog 方法的位置，执行继续。

现在我们已经介绍了创建和显示窗体的基本概念，请按照教程 9-5 中的步骤操作。在教程中，你将创建一个包含两个窗体的简单应用程序。

### 教程 9-5：创建包含两个窗体的应用程序

- 步骤 1：启动 Visual Studio。创建一个名为 Multiform Practice 的新 Windows 窗体应用程序项目。

- 步骤 2：在解决方案资源管理器窗口中，将 Form1.cs 文件重命名为 MainForm.cs。（右键单击 Form1.cs，然后从弹出菜单中选择“重命名”。）将窗体的文件名更改为 MainForm.cs 会将窗体的名称更改为 MainForm。解决方案资源管理器窗口应如图 9-25 所示。

图 9-25 将 Form1.cs 更改为 MainForm.cs 后的解决方案资源管理器

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_608_0.png)

- 步骤 3：在设计器中，按图 9-26 所示设置 MainForm 窗体。

- 步骤 4：执行以下操作以在项目中创建另一个名为 MessageForm 的窗体：

  - 在菜单栏上单击“项目”，然后选择“添加 Windows 窗体...”。
  - “添加新项”窗口将出现。将名称输入为 MessageForm.cs。
  - 单击“添加”按钮。

