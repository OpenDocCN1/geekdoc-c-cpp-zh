

```
new RotateTransform(90));
}
```

```
private void buttonFlip_Click
(object sender, RoutedEventArgs e)
{
    CachedBitmap cache =
    new
    CachedBitmap((BitmapSource)image1.Source,
    BitmapCreateOptions.None,
    BitmapCacheOption.OnLoad);
    ScaleTransform scale =
    new ScaleTransform(-1, -1,
    image1.Source.Width / 2,
    image1.Source.Height / 2);
    image1.Source =
    new TransformedBitmap(cache, scale);
}
```

```
#endregion
```

```
#region Implementation
```

```
private void SetPath()
{
    System.Windows.Forms.FolderBrowserDialog
dlg =
    new
    System.Windows.Forms.FolderBrowserDialog();
    dlg.ShowDialog();
    _path = dlg.SelectedPath;
    ResetList();
}
```

```
private void ResetList()
{
    if (IsValidPath(_path))
    {
        _imgList = new
        DirectoryImageList(_path);
    }
    this.DataContext = _imgList.Images;
}
```

```
private bool IsValidPath(string path)
{
    try
    {
        string folder =
        System.IO.Path.GetFullPath(path);
        return true;
    }
    catch
    {
        return false;
    }
}
```

```
#endregion
}
}
```

## 摘要

本章简要介绍了 Windows Presentation Foundation (WPF)。我们探讨了整体框架架构及其编程模型，包括使用声明性标记来设计和布局 WPF 客户端应用程序用户界面的新概念。你了解了如何使用 Visual Studio WPF Designer 快速构建引人注目的用户界面，使用的开发流程与构建 Windows Forms 甚至 ASP.NET 应用程序时所用的流程相同。

我们花了一些时间讨论控件布局的基础知识（WPF 的核心主题），并介绍了 WPF 享有的第一类数据绑定支持。

如前所述，试图学习 WPF 以及总体上基于 XAML 的开发的开发者会发现，这是一个既广泛又深入的主题。强烈建议你花一些时间使用 Microsoft Developer Network (MSDN) 资源（例如位于 www.msdn.microsoft.com/wpf 的 WPF 开发人员中心），然后重新阅读本章，以全面了解 WPF 开发所需的技能和知识。强烈建议你花一些时间使用设计工具；可以免费试用。有关更多信息，请参见 www.microsoft.com/expression。

## 第 22 章. 开发 Office 商业应用程序

**本章内容**
- Office 扩展功能概述
- 创建 Office 加载项
- 创建 Office 文档扩展
- 使用网页扩展 Office

Microsoft Office 是广为人知的、最畅销的信息工作者生产力应用程序套件。我们都熟悉 Microsoft Word、Microsoft Excel、Microsoft Outlook 和 Microsoft InfoPath 提供的文字处理、电子表格、电子邮件和表单功能。但这些应用程序的功能远不止于其标准功能。它们本身就是一个开发平台，一个可以扩展和自定义的平台，用于构建利用并基于每个应用程序提供的最佳功能的业务线应用程序。

例如，采购订单应用程序可以利用最终用户对 Microsoft Word 的熟悉程度，允许使用 Word 表单进行数据输入，并且可以根据采购订单历史记录使用 Excel 生成报表和图表。

在过去，扩展 Microsoft Office 应用程序的主要工具是 Visual Basic for Applications (VBA)。使用 VBA，开发人员甚至最终用户可以创建从简单宏到实现业务逻辑并访问数据库中存储数据的更复杂功能等广泛的解决方案。VBA 为访问 Microsoft Office 扩展套件中每个应用程序公开的对象模型提供了一个简单的“入口”：Project、Word、Outlook、InfoPath、PowerPoint、Publisher 等等。

但是，从 Visual Studio Tools for Office (VSTO) 的第一个版本开始，Microsoft 为开发人员提供了一种强大的方法，可以直接在 Visual Studio 中使用托管代码（Visual Basic 和 Visual C#）创建 Office 解决方案。

Visual Studio 2010 随第四代 VSTO 一起发布，它使你可以面向 Microsoft Office 2007 和 Microsoft Office 2010 应用程序。Visual Studio 2015 继续支持 Office 应用程序开发。“VSTO”现在简称为 Office Developer Tools for Visual Studio。使用 Visual Studio 进行 Office 开发的主题非常庞大，有整本书专门介绍它；在本章中，我们希望简单介绍 Office 开发涉及的概念，并展示如何使用 Visual Studio Office 项目类型快速创建利用 Word、Excel 和 Outlook 现有功能的强大应用程序。我们将介绍的主题包括：

- 创建自定义操作窗格
- 创建自定义任务窗格
- 自定义 Office 功能区

我们特意不尝试涵盖任何 Office 应用程序的对象自动化模型，除了理解上述概念所需的最低限度之外。为了更全面地了解 Office 作为开发平台，我们推荐 VSTO 团队博客 http://blogs.msdn.com/b/vsto/，当然还有涵盖 Office 开发的各个 MSDN 部分。让我们先快速浏览一下可用于自定义的各种 Office 功能。

### Office 扩展功能概述

由于每个 Office 应用程序都有独特且专业化的功能，因此你可以自定义 Office 应用程序的方式取决于该 Office 应用程序，这不足为奇。虽然它们都共享用户界面的通用常规布局，但每个应用程序都涉及一些复杂性，这些复杂性决定了 Visual Studio 中的不同功能。例如，Excel 和 Word 都将文件作为其核心工作对象，而 Outlook 处理电子邮件（可能存储在本地、服务器上或两者兼有）。我们可以将文档级扩展应用于 Excel 和 Word，但在 Outlook 中不可能。相反，Outlook 对象模型支持表单区域的概念，Excel 和 Word 中不存在此概念。

### Office 功能

表 22.1 提供了每个 Office 应用程序中可用于自定义或扩展的各种功能的矩阵。我们将在下一节讨论每个功能。

| 应用程序 | 功能 |
| :--- | :--- |
| Microsoft Excel | 操作窗格 任务窗格 数据缓存 功能区 |
| Microsoft InfoPath | 任务窗格 |
| Microsoft Outlook | 任务窗格 Outlook 表单区域 |
| Microsoft PowerPoint | 任务窗格 |
| Microsoft Word | 操作窗格 任务窗格 数据缓存 功能区 |

表 22.1 Microsoft Office 扩展点

其中一些功能是文档级功能，另一些是应用程序级功能。两者之间的详细差异主要在于范围。文档级自定义附加到特定文档并与之共存，无论是 Word .doc/.docx 文件还是 Excel 电子表格文件。相比之下，应用程序级功能的覆盖范围更广，并作为特定 Office 应用程序的加载项实现，方式与为 Visual Studio 本身创建和实现包的方式大致相同。（参见第 15 章，“扩展 IDE。”）

当我们概述 Office 项目类型时，我们将稍后介绍文档级和应用程序级解决方案的区别机制。首先，让我们来看看表 22.1 中提到的功能。理解这些功能是确定如何在解决方案中利用 Office 的关键。

### 任务窗格和操作窗格

Office 中的任务窗格用于公开与当前任务相关的命令和功能，同时不会干扰用户专注于当前加载的文档。有关 Microsoft Word 2013 用于合并窗体信件的任务窗格的屏幕截图，请参见图 22.1。此任务窗格可以引导用户完成一系列步骤，同时仍允许加载的信件文档可见。任务窗格存在于应用程序级别。相比之下，操作窗格是一种在文档级别实现的任务窗格。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1078_0.png)

图 22.1 Microsoft Word 2013 操作窗格。

### 数据缓存

数据缓存是指 Office 在文档中本地存储数据的功能。此缓存有时也称为数据岛。因为 Visual Studio 可以读取和写入数据缓存，所以它是存储 Office 加载项所需信息或为某些断开连接的场景中所需的数据库中驻留数据创建副本的有用工具。

