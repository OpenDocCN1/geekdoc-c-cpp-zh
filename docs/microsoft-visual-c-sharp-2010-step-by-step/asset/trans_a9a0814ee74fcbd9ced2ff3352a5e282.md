

- 6. 在“生成”菜单上，单击“重新生成解决方案”。

解决方案生成失败，编译器在“错误列表”窗口中报告以下错误：

```
Cannot implicitly convert type 'ComplexNumbers.Complex' to 'int'. An explicit conversion exists (are you missing a cast?)
```

将 Complex 对象转换为 int 的运算符是显式转换运算符，因此必须指定强制转换。

- 7. 修改尝试将 Complex 值存储在 int 变量中的语句以使用强制转换，如下所示：

```
int tempInt = (int)temp;
```

- 8. 在“调试”菜单上，单击“启动但不调试”。验证解决方案现在已生成，并且最后四条语句的输出如下：

```
Current value of temp is (2 + 0i)
Comparison after conversion: temp == 2
Value after adding 2: temp = (4 + 0i)
Int value after conversion: tempInt = 4
```

- 9. 关闭应用程序，并返回到 Visual Studio 2010。

在本章中，你学习了如何重载运算符以及提供特定于类或结构的功能。你实现了一些常见的算术运算符，还创建了可用于比较类实例的运算符。最后，你学习了如何创建隐式和显式转换运算符。

- 如果要继续学习下一章

保持 Visual Studio 2010 运行，并转到第 22 章。

- 如果要立即退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 21 章快速参考

| 实现运算符 | 编写关键字 public 和 static，后跟返回类型，后跟运算符关键字，后跟正在声明的运算符符号，后跟括号内的相应参数。在方法体中实现运算符的逻辑。例如：<br>class Complex<br>{<br>...<br>public static bool operator ==(Complex lhs, Complex rhs)<br>{<br>... // 实现 == 运算符的逻辑<br>}<br>...<br>} |
|---|---|
| 定义转换运算符 | 编写关键字 public 和 static，后跟关键字 implicit 或 explicit，后跟运算符关键字，后跟正在转换为的类型，后跟作为单个参数的括号内的正在转换的类型。例如：<br>class Complex<br>{<br>...<br>public static implicit operator Complex(int from)<br>{<br>... // 将 int 转换的代码<br>}<br>...<br>} |

## 第四部分

## 生成 Windows Presentation Foundation 应用程序

- 在此部分中：
- Windows Presentation Foundation 简介 .................... 443
- 获取用户输入 ............................................ 477
- 执行验证 ........................................... 509

## 第 22 章 Windows Presentation Foundation 简介

完成本章后，你将能够：

- 创建 Microsoft Windows Presentation Foundation (WPF) 应用程序。
- 使用常见的 WPF 控件，例如标签、文本框和按钮。
- 为 WPF 控件定义样式。
- 在设计时和运行时通过代码更改 WPF 窗体和控件的属性。
- 处理 WPF 窗体和控件公开的事件。

既然你已完成本书前三部分中的练习并研究了示例，那么你应该已精通 C# 语言。你已学习如何使用 Microsoft C# 编写程序和创建组件，并且应该了解该语言的许多细微之处，例如扩展方法、lambda 表达式以及值类型和引用类型之间的区别。你现在已掌握基本语言技能，在第四部分中，你将在此基础上扩展它们，并使用 C# 利用作为 Microsoft .NET Framework 一部分提供的图形用户界面 (GUI) 库。特别是，你将了解如何使用 System.Windows 命名空间中的对象来创建 WPF 应用程序。

在本章中，你将学习如何使用大多数 GUI 应用程序都具有的常见组件来生成基本 WPF 应用程序。你将了解如何使用“设计视图”和“属性”窗口，以及使用可扩展应用程序标记语言（即 XAML）来设置 WPF 窗体和控件的属性。你还将学习如何使用 WPF 样式来构建可轻松调整以符合组织演示标准的用户界面。最后，你将学习如何拦截和处理 WPF 窗体和控件公开的一些事件。

### 创建 WPF 应用程序

例如，你将创建一个应用程序，用户可使用该应用程序输入和显示 Middleshire Bell Ringers Association（一群最优秀的钟声演奏者组成的受人尊敬的团体）成员的详细信息。最初，你将保持应用程序非常简单，专注于布局窗体并确保一切正常。在此过程中，你将了解 WPF 提供的一些用于构建高度适应性用户界面的功能。在后续章节中，你将提供菜单并学习如何实现验证，以确保输入的数据有意义。以下图形显示了完成应用程序后的外观。（你可以通过生成并运行文档文件夹中 Microsoft Press\Visual CSharp Step By Step\Chapter 22\BellRingers - Complete 文件夹内的 BellRingers 项目来查看已完成的版本。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_474_0.png)

### 生成 WPF 应用程序

在本练习中，你将通过创建新项目、布局窗体并向窗体添加控件，开始生成 Middleshire Bell Ringers Association 应用程序。你在之前的章节中已在 Microsoft Visual Studio 2010 中使用过现有的 WPF 应用程序，因此前几个练习的大部分内容对你来说将是复习。

- 创建 Middleshire Bell Ringers Association 项目

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 如果你使用的是 Visual Studio 2010 标准版或 Visual Studio 2010 专业版，请执行以下操作来创建新的 WPF 应用程序：

- 2.1. 在“文件”菜单上，指向“新建”，然后单击“项目”。

“新建项目”对话框打开。

- 2.2. 在左窗格中，展开“已安装的模板”（如果尚未展开），展开 Visual C#，然后单击“Windows”。

- 2.3. 在中间窗格中，单击“WPF 应用程序”图标。

- 2.4. 在“位置”字段中，在“文档”文件夹下键入 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 22。
- 2.5. 在“名称”字段中，键入 BellRingers。
- 2.6. 单击“确定”。

- 3. 如果你使用的是 Microsoft Visual C# 2010 Express，请执行以下任务来创建新的图形应用程序：
- 3.1. 在“文件”菜单上，单击“新建项目”。
- 3.2. 在“新建项目”对话框中，在左窗格的“已安装的模板”下，单击 Visual C#：
- 3.3. 在中间窗格中，单击“WPF 应用程序”；在“名称”字段中，键入 BellRingers；然后单击“确定”。
- 3.4. Visual Studio 创建项目后，在“文件”菜单上单击“全部保存”。
- 3.5. 在“保存项目”对话框中，在“位置”字段中指定“文档”文件夹下的位置 Microsoft Press\\Visual CSharp Step By Step\\Chapter 22，然后单击“保存”。

新项目已创建，包含一个名为 MainWindow 的空白窗体。

### 检查窗体和 Grid 布局

- 1. 在“设计视图”窗口下方的 XAML 窗格中检查窗体。请注意，窗体的 XAML 定义如下：

```
<Window x:Class="BellRingers.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <Grid>
    </Grid>
</Window>
```

Class 特性指定实现窗体的类的完全限定名称。在此示例中，该类名为 BellRingers 命名空间中的 MainWindow。WPF 应用程序模板使用应用程序的名称作为窗体的默认命名空间。xmlns 特性指定定义 WPF 使用的架构的 XML 命名空间；你可以纳入 WPF 应用程序的所有控件和其他项目的定义都位于这些命名空间中。（如果你不熟悉 XML 命名空间，可以暂时忽略这些 xmlns 特性。）Title 特性指定显示在窗体标题栏中的文本，Height 和 Width 特性指定窗体的默认高度和宽度。你可以通过在 XAML 窗格中更改这些值或使用“属性”窗口来修改这些值。你还可以

