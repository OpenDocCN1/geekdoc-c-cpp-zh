

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1111_0.png)

图 23.6 XAML 项目的 WinRT 控件。

随着 Windows Store 设计范例的推出，Windows 8 带来了全新的编程模型和一组 API：Windows 运行时库（WinRT）。

## Windows 运行时库

WinRT 归根结底，是一个直接位于核心 Windows 8 服务之上的 Windows API。因此，它实际上是之前 Win32 API 的直接同级。Microsoft 出于几个不同的原因投资开发了一个新的运行时库。首先，从 .NET 角度来看，Win32 API 并不是最容易访问和开发的。.NET Framework 表面与 Win32 API/COM 表面之间的阻抗失配，有时会导致开发任务令人困惑，甚至无法完成。

图 23.7 展示了传统的“分层蛋糕”架构图，清晰地展示了 WinRT 与操作系统其他部分及开发平台的关系。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1112_0.png)

图 23.7 WinRT 架构。

借助 WinRT，Microsoft 不遗余力地将所有底层 Windows 行为和表面功能封装起来，其方式 a) 对 .NET 开发者来说易于理解，并且 b) 在许多情况下直接模仿或复制现有的 .NET Framework 对象。这意味着你的代码中不再需要 P/Invoke 或 COM 相关的特性。

以下是一个简单示例。下面这行 XAML 代码在针对 WinRT 和 .NET Framework 编译时执行相同的操作。

单击此处查看代码图像

```
<Button Click="Button_Click_1" Content="OK" />
```

相反，如果我们要在 WinRT 中编写一个 Hello, World! 应用程序，可能会想写这样的代码。

单击此处查看代码图像

```
MessageBox.Show("Hello, World!");
```

那行 C# 代码在标准 WPF 应用程序或 Windows Forms 应用程序中都能很好地工作。但是，如果你尝试使用 WinRT 实现此功能，你会很快发现 WinRT 没有 MessageBox 类。不过，它确实有 MessageDialog 类。

单击此处查看代码图像

```
MessageDialog dialog = new MessageDialog("Hello, World!");
dialog.ShowAsync();
```

因此，尽管方法和语法对 .NET Framework 开发者来说很熟悉，但 .NET Framework 类与 WinRT 类之间并非 100% 匹配。还要注意，WinRT XAML 堆栈已在不使用 .NET 的情况下重写，你可能会发现与第 21 章“构建 WPF 应用程序”中介绍的 WPF 版本 XAML 的高级功能存在一些差异。

WinRT 作为 Windows 运行时库的缩写，不应与 Windows RT 混淆。Windows RT 是 Microsoft 为专为在基于 ARM 的设备上运行（而非基于 Intel 或 AMD 的机器）而设计的 Windows 8 版本所使用的产品名称。除少数例外外，Windows RT 操作系统只能运行 Windows Store 应用程序。

## 语言选择

如前面的 WinRT 图表所示（参见图 23.7），引入 WinRT 的另一个好处是，你不再局限于常规的托管代码语言。因此，虽然你可以使用 C# 或 Visual Basic 开发应用程序，但所有 WinRT 对象也可供 JavaScript/HTML 和 C++ 代码使用。这大大扩大了适用范围。在这个公式中没有二等公民：WinRT 是一个平等机会的 API。作为开发者，你可以自由专注于你从技能和背景角度觉得最舒适的工具集。工具和 API 都会支持你。

借助 WinRT，你可以使用 DirectX、HTML/JavaScript/CSS、C#、Visual Basic 或 C++ 开发 Modern UI 应用程序。每种语言都会有一组通用项目类型和一组独特项目类型。

## HTML、JavaScript 和 CSS

对于来自 Web 业务的开发者来说，超文本标记语言（HTML）、JavaScript 和层叠样式表（CSS）是熟悉且功能强大的技术。使用这些语言构建 WinRT 应用程序会产生与网站/应用程序相似（如果不完全相同）的结构：

- CSS 用于呈现（即用户界面的布局和样式）。
- JavaScript 用于编码行为（应用程序处理交互、事件、业务规则等的方式）。
- HTML 用于 UI 内容的结构。

要创建 JavaScript 应用程序，请单击“文件” > “新建项目”，然后在左侧找到 JavaScript 语言选择（参见图 23.8）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1114_0.png)

图 23.8 创建 JavaScript 应用程序。

请注意，有五个可供选择的选项，如表 23.1 所述。

| 项目类型 | 说明 |
| :--- | :--- |
| 空白应用 | 这是预期的空项目。为你添加了一些默认文件，包括 `default.html` 文件和 `default.js` 文件。 |
| 网格应用 | 网格应用模板将创建一个包含三个独立页面的项目：一个基于网格的选择页面（包含项目组），然后是两个详细信息页面，用于显示在网格页面上选定项目的详细信息。 |
| 分割应用 | 分割应用模板创建包含两个页面的项目：一个组选择页面，用于显示分组项目列表，然后是一个详细信息页面，用于显示所选项目的详细信息以及其他项目列表。 |
| 固定布局应用 | 顾名思义，固定布局应用是指那些不会针对不同视图、屏幕尺寸或屏幕上的位置进行动态缩放的应用。通常不应创建此类应用，因为它们违反了 Modern UI 的基本原则之一，但在某些特殊情况下可能有必要。 |
| 导航应用 | 导航应用模板创建一个带有主页和基本前进/后退导航结构的项目。 |

表 23.1 JavaScript 项目选择

图 23.9 显示了 HTML/JavaScript 应用程序的默认项目结构。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1115_0.png)

图 23.9 HTML/JavaScript 应用程序的项目结构。

## C#/Visual Basic/XAML

更熟悉 WPF 或 Silverlight 的开发者将受益于使用带有 C# 或 Visual Basic 的 XAML 项目模板，具体选择如下：

- XAML 样式用于呈现。
- C# 或 Visual Basic 用于编码行为。
- XAML 用于 UI 内容的结构。

要创建 XAML 应用程序，请单击“文件” > “新建项目”，然后在左侧找到 C# 或 Visual Basic 语言选择（参见图 23.10）；然后选择 Windows，再选择 Windows 8。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1116_0.png)

图 23.10 创建 C# XAML 应用程序。

对于 C# XAML 项目，请注意有四个主要 UI 项目选择可供选择，如表 23.2 所述。

| 项目类型 | 说明 |
|---|---|
| 空白应用 | 一个基本为空的项目；代表开发的空白画布。为你添加了一些默认文件，包括 MainPage.xaml 文件。 |
| 网格应用 | 网格应用模板将创建一个包含三个独立页面的项目：一个基于网格的选择页面（包含项目组），然后是两个详细信息页面，用于显示在网格页面上选定项目的详细信息。 |
| 分割应用 | 分割应用模板创建包含两个页面的项目：一个组选择页面，用于显示分组项目列表，然后是一个详细信息页面，用于显示所选项目的详细信息以及其他项目列表。 |
| 中心应用 | 中心应用模板将生成 3 个不同的页面，以允许应用程序中有 3 级项目分组。中心页面代表顶级；每个中心将有多个部分可供显示。接着是一个部分页面，进而包含项目，然后是一个项目页面，用于显示所选项目的详细信息。 |

表 23.2 XAML 项目选择

