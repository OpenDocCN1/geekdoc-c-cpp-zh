

```csharp
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace WPFHello
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }
    }
}
```

除了大量将一些大多数 WPF 应用程序使用的命名空间引入作用域的 using 语句之外，该文件还包含名为 MainWindow 的类的定义，但除此之外别无他物。MainWindow 类中有一点称为构造函数的代码，它会调用名为 InitializeComponent 的方法，但仅此而已。（构造函数是与类同名的特殊方法。在创建类的实例时执行，可以包含用于初始化实例的代码。您将在第 7 章了解构造函数。）实际上，该应用程序包含大量代码，但其中大部分是根据窗体的 XAML 描述自动生成的，并且对您隐藏。这些隐藏代码执行诸如创建和显示窗体，以及在窗体上创建和定位各种控件等操作。

您可以在此类中看到的代码的目的是让您可以添加自己的方法来处理应用程序的逻辑，例如确定用户单击确定按钮时发生什么。

![](img/463ad6792591f4a313df4fe3bda5f9d3_53_0.png)

**提示** 您也可以通过在设计视图窗口中右键单击任意位置，然后单击“查看代码”来显示 WPF 窗体的 C# 代码文件。

此时，您可能想知道 Main 方法在哪里，以及应用程序运行时窗体如何显示；请记住，Main 定义程序的起始点。在解决方案资源管理器中，您应该注意到另一个名为 App.xaml 的源文件。如果双击此文件，将显示此项的 XAML 描述。XAML 代码中有一个名为 StartupUri 的属性，它引用 MainWindow.xaml 文件，如以下代码示例中加粗所示：

```
<Application x:Class="WPFHello.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="MainWindow.xaml">
<Application.Resources>
</Application.Resources>
</Application>
```

如果单击 XAML 窗格底部的“设计”选项卡，App.xaml 的设计视图窗口将出现并显示文本“故意留空。可视设计器不支持文档根元素”。之所以会发生这种情况，是因为您无法使用设计视图窗口修改 App.xaml 文件。单击 XAML 选项卡以返回到 XAML 窗格。

如果在解决方案资源管理器中展开 App.xaml 节点，您将看到还有一个 Application.xaml.cs 文件。如果双击此文件，您会发现它包含以下代码：

```
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Windows;

namespace WPFHello
{
    /// <summary>
    /// Interaction logic for App.xaml
    /// </summary>
    public partial class App : Application
    {
    }
}
```

再次，有许多 using 语句，但除此之外别无他物，甚至没有 Main 方法。实际上，Main 方法存在，但它也是隐藏的。Main 的代码是根据 App.xaml 文件中的设置生成的；特别是，Main 将创建并显示由 StartupUri 属性指定的窗体。如果要显示不同的窗体，请编辑 App.xaml 文件。

是时候为自己编写一些代码了！

## 为确定按钮编写代码

- 1. 单击代码和文本编辑器窗口上方的 MainWindow.xaml 选项卡，以在设计视图窗口中显示 MainWindow。

- 2. 双击窗体上的确定按钮。

MainWindow.xaml.cs 文件将在 **代码和文本编辑器** 窗口中出现，但已添加一个名为 `ok_Click` 的新方法。Visual Studio 会自动生成代码，以便在用户单击 **确定** 按钮时调用此方法。这是一个事件的示例。随着您阅读本书的进展，将了解事件工作原理的更多内容。

- 3. 将以下加粗显示的代码添加到 `ok_Click` 方法中：

```
void ok_Click(object sender, RoutedEventArgs e)
{
     MessageBox.Show("Hello " + userName.Text);
}
```

这是用户单击 **确定** 按钮时将运行的代码。暂时不必过分担心此代码的语法（只需确保完全按所示复制即可），因为您将在第 3 章了解有关方法的所有内容。有趣的是 `MessageBox.Show` 语句。该语句显示一条消息，其中包含文本“Hello”以及用户在追加窗体上的用户名文本框中键入的任何名称。

- 4. 单击代码和文本编辑器窗口上方的 `MainWindow.xaml` 选项卡，以再次在 **设计视图** 窗口中显示 `MainWindow`。

- 5. 在显示窗体 XAML 描述的下方窗格中，检查 **按钮** 元素，但要小心不要更改任何内容。请注意，它包含一个名为 **单击** 的元素，该元素引用 `ok_Click` 方法：
  `<Button Height="23" ... Click="ok_Click" />`

- 6. 在 **调试** 菜单上，单击 **启动不调试**。

- 7. 当窗体出现时，在文本框中键入您的姓名，然后单击 **确定**。将出现一条消息框，以您的姓名欢迎您：

![](img/463ad6792591f4a313df4fe3bda5f9d3_55_0.png)

- 8. 在消息框中单击 **确定**。

消息框将关闭。

- 9. 关闭窗体。

在本章中，您已了解如何使用 Visual Studio 2010 创建、生成和运行应用程序。您已创建一个在控制台窗口中显示其输出的控制台应用程序，并且已创建一个带有简单图形用户界面的 WPF 应用程序。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 2 章。
- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

## 第 1 快速参考

| 要 | 操作 |
| :--- | :--- |
| 使用 Visual Studio 2010 标准版或专业版创建新的控制台应用程序 | 在“文件”菜单上，指向“新建”，然后单击“项目”以打开“新建项目”对话框。在左窗格中，在“已安装的模板”下，单击 Visual C#。在中间窗格中，单击“控制台应用程序”。在“位置”框中为项目文件指定目录。键入项目名称。单击“确定”。 |
| 使用 Visual C# 2010 Express 创建新的控制台应用程序 | 在“文件”菜单上，单击“新建项目”以打开“新建项目”对话框。对于模板，选择“控制台应用程序”。为项目选择名称。单击“确定”。 |
| 使用 Visual Studio 2010 标准版或专业版创建新的图形应用程序 | 在“文件”菜单上，指向“新建”，然后单击“项目”以打开“新建项目”对话框。在左窗格中，在“已安装的模板”下，单击 Visual C#。在中间窗格中，单击“WPF 应用程序”。在“位置”框中为项目文件指定目录。键入项目名称。单击“确定”。 |
| 使用 Visual C# 2010 Express 创建新的图形应用程序 | 在“文件”菜单上，单击“新建项目”以打开“新建项目”对话框。对于模板，选择“WPF 应用程序”。为项目选择名称。单击“确定”。 |
| 生成应用程序 | 在“生成”菜单上，单击“生成解决方案”。 |
| 运行应用程序 | 在“调试”菜单上，单击“启动不调试”。 |

## 第 2 章 使用变量、运算符和表达式

完成本章后，您将能够：

- 了解语句、标识符和关键字。
- 使用变量存储信息。
- 使用原始数据类型。
- 使用算术运算符，例如加号 (+) 和减号 (-)。
- 递增和递减变量。

在第 1 章“欢迎使用 C#”中，您了解了如何使用 Microsoft Visual Studio 2010 编程环境生成和运行控制台程序和 Windows Presentation Foundation (WPF) 应用程序。本章将向您介绍 Microsoft Visual C# 语法和语义的元素，包括语句、关键字和标识符。您将学习内置于 C# 语言中的原始类型以及每种类型所持有的值的特征。您还将了解如何声明和使用局部变量（仅在方法或其他小代码段中存在的变量）、了解 C# 提供的算术运算符、了解如何使用运算符操作值，以及了解如何控制包含两个或多个运算符的表达式。

### 了解语句

语句是执行操作的命令。您将语句组合起来以创建方法。您将在第 3 章“编写方法和应用作用域”中了解更多有关方法的信息，但目前，请将方法视为命名的语句序列。在上一章中介绍的 Main 是一个方法的示例。C# 中的语句遵循一组定义良好的规则，用于描述其格式和构造。这些规则统称为语法：（相比之下，语句的功能规范统称为语义）。最简单且最重要的 C# 语法规则之一规定，必须用分号终止所有语句。例如，如果没有终止分号，以下语句将无法编译：

```
Console.WriteLine("Hello World");
```

