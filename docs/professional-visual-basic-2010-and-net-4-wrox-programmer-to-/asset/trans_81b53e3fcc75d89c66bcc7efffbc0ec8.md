

但还需要安排加密这些设置，尽管此行为超出了你可以从 Visual Studio 中执行的范围。

## 其他项目属性选项卡

除了已详细检查的选项卡外，还有其他更具体的选项卡。在大多数情况下，这些选项卡仅用于不适用于所有项目的特定情况。

### 签名

此选项卡通常与部署配合使用。如果你有兴趣创建需要安装在客户端系统上的商业应用程序，则需要对应用程序进行签名。对应用程序进行签名有多种优势，包括能够通过 ClickOnce 部署发布它。因此，如果你想在内部部署应用程序，可以使用开发者密钥对应用程序进行签名。

### 我的扩展

My Extensions 选项卡使你能够创建并利用 Visual Basic `My` 命名空间的扩展。默认情况下，Visual Studio 2010 随附扩展，为关键 WPF 和 Web 应用程序提供 `My` 命名空间快捷方式。

### 安全

此选项卡使你能够定义应用程序的安全要求。你将需要这些内容作为 ClickOnce 发布过程的一部分，该过程将在第 34 章的部署部分中介绍。

### 发布

此选项卡用于配置和启动应用程序的发布。从该选项卡，你可以更新应用程序的已发布版本并确定发布位置。该选项卡也将在第 34 章中更详细地介绍。

### 代码分析

此选项卡仅适用于 Visual Studio 2010 Premium 或 Ultimate。该选项卡使开发者能够打开并配置静态代码分析设置。这些设置在编译后用于对代码执行自动检查。由于这些检查可能需要大量时间，尤其是对于大型项目，因此必须手动打开。

## 项目 ProVB_VS2010

创建新项目时，窗体设计器默认打开。如果已将其关闭，则可以在解决方案资源管理器中右键单击 `Form1.vb`，并从弹出菜单中选择“查看设计器”以轻松重新打开它。从此窗口，你还可以打开此窗体的代码视图。但是，图 1-13 显示了项目模板完成时你看到的默认视图。屏幕上是设计图面，你可以从工具箱拖动控件到其上以构建用户界面并更新与窗体关联的属性。

属性窗格（如图 1-14 更详细所示）默认位于 Visual Studio 窗口的右下角。与 IDE 中的许多其他窗口一样，如果关闭了它，可以通过“视图”菜单访问它。或者，可以使用 F4 键重新打开此窗口。属性窗格用于设置当前选定控件的属性，或整个窗体的属性。

![](img/855329d412afe94041d9d66af91073f1_72_0.png)

### 图 1-13

你放置在窗体上的每个控件都有自己独特的属性集。例如，在设计视图中，选择你的窗体。你将看到属性窗口调整以显示 Form1 的属性（请参阅图 1-14）。这是与你的窗体关联的属性列表。如果你想限制用户可以将窗体显示区域缩小到多小，则现在可以将其定义为属性。

对于你的示例，转到 Text 属性，并将 Form1 的默认值更改为 "Professional VB.NET"。接受属性更改后，新值将显示为窗体的标题。在本节后面，你将在代码中看到窗体属性。你将看到 .NET 属性定义在源文件中，与其他环境不同，在其他环境中，你通过用户界面编辑的属性隐藏在源代码或项目的专有部分中。

现在你已经查看了窗体的属性，可以通过在解决方案资源管理器中右键单击 Form1.vb 并选择代码视图，或者在设计视图中右键单击窗体并从弹出菜单中选择“查看代码”来打开与此文件关联的代码。

窗体的初始显示非常简单。Form1.vb 文件中没有代码。Visual Basic 2005 引入了一种称为分部类的功能。分部类在第 2 章中简要介绍，Visual Studio 利用它们来处理作为用户界面设计器一部分生成的代码。

![](img/855329d412afe94041d9d66af91073f1_72_1.png)

### 图 1-14

Visual Studio 将窗体的所有生成源代码放在文件 Form1_Designer.vb 中。由于名称中的“设计器”部分是 Visual Studio 识别的约定，因此在解决方案资源管理器中查看项目时，它默认会隐藏这些文件。如前所述，通过要求 Visual Studio“显示所有文件”，你可以找到这些生成的文件。如果打开“Designer.vb”文件，你会看到 Visual Studio 生成了大量自定义代码，并且这些代码已存在于你的项目中。

为此，请转到解决方案资源管理器窗口中的工具栏，然后选择“显示所有文件”按钮。这将更改项目显示，并在 .Form1.vb 文件旁边出现一个小加号。展开此条目将显示 Form1.Designer.vb 文件，你可以在 IDE 中打开它。对你创建的 ProVB_VS2010 项目的 Form1_Designer.vb 执行此操作，将生成类似于图 1-15 所示的窗口。

![](img/855329d412afe94041d9d66af91073f1_73_0.png)

### 图 1-15

请注意，此文件的内容是生成的。目前，请勿尝试进行任何更改。Visual Studio 在更改属性时会自动重新生成整个文件，因此你所做的任何更改都会丢失。以下行开始了文件 Form1_Designer.vb 中窗体的声明：

```
<Global.Microsoft.VisualBasic.CompilerServices.DesignerGenerated()> _
Partial Class Form1
Inherits System.Windows.Forms.Form
```

第一行是一个可以忽略的属性。接下来是实际声明名为 Form1 的新类的行。请注意，尽管 Visual Studio 使用命名约定来隐藏生成的 UI 类实现，但你的类名和其所在的文件并非紧密耦合。因此，除非你修改类声明中使用的名称，否则你的窗体将在代码中引用为 Form1。同样，你可以重命名包含该类的文件，而无需更改类的实际名称。

将窗体实现为类的一个强大结果是，你现在可以从另一个窗体派生一个窗体。这种技术称为可视继承，尽管实际继承的元素可能不会显示。

## 在代码中设置的窗体属性

如前所述，Visual Studio 在源代码中保存每个对象的自定义属性值。为此，它向窗体类添加了一个名为 `InitializeComponent` 的方法。顾名思义，此方法处理窗体中包含的组件的初始化。过程前的注释警告你，窗体设计器会修改过程中的代码，并且你不应直接修改此代码。此模块是 `Form1.Designer.vb` 源文件的一部分，Visual Studio 会在对 IDE 进行更改时更新此部分。

```
'NOTE: The following procedure is required by the Windows Form Designer
'It can be modified using the Windows Form Designer.
'Do not modify it using the code editor.
<System.Diagnostics.DebuggerStepThrough()> _
Private Sub InitializeComponent()
    Me.SuspendLayout()
    '
    'Form1
    '
    Me.AutoScaleDimensions = New System.Drawing.SizeF(6.0!, 16.0!)
    Me.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font
    Me.ClientSize = New System.Drawing.Size(328, 258)
    Me.Name = "Form1"
    Me.Text = "Professional VB.NET"
    Me.ResumeLayout(False)
End Sub
```

`InitializeComponent` 过程的七行代码为 `Form1` 类的属性赋值。窗体和控件的所有属性现在都直接在代码中设置。当你通过属性窗口更改窗体或控件的属性值时，会向 `InitializeComponent` 添加一条条目，将该值分配给属性。之前，在检查属性窗口时，你将窗体的 `Text` 属性设置为 Professional VB.NET，这导致自动添加了以下代码行：
`Me.Text = "Professional VB.NET"`

在 `InitializeComponent` 中设置的窗体类属性如表 1-5 所示。

| 属性 | 说明 |
|---|---|
| SuspendLayout | 指定窗体不应更新向用户显示的内容。调用它是为了在进行每次更改时，窗体不会似乎分段显示。 |
| AutoScaleDimensions | 初始化设计时用于布局窗体的字体大小。在运行时，实际呈现的字体与此属性进行比较，并相应地缩放窗体。 |
| AutoScaleMode | 指示窗体将使用根据运行时环境的显示特性自动缩放的字体。 |
| ClientSize | 设置可以放置控件的区域（客户区）。它是窗体大小减去标题栏和窗体边框的大小。 |
| Name | 此属性用于设置窗体的文本名称。 |
| ResumeLayout | 这告诉窗体应恢复其内容的正常布局和显示。 |

