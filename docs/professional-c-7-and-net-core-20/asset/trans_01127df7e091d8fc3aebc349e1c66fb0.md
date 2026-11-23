

包括新技术 Razor Pages 在内的模式在第 31 章“ASP.NET Core MVC”中介绍。第 32 章介绍 ASP.NET Core 的 REST 服务功能：Web API。

## 第四部分：应用

本节介绍如何使用 XAML 构建应用——包括通用 Windows 应用和 Xamarin。你将在第 33 章“Windows Apps”中了解 Windows 应用的基础，包括 XAML 的基础、XAML 语法、依赖属性和标记扩展，你可以通过这些内容创建自己的 XAML 语法。本章介绍不同类别的 Windows 控件以及使用 XAML 进行数据绑定的基础。

第 34 章“使用 XAML 应用的模式”重点介绍 MVVM（模型-视图-视图模型）模式。在这里，你将学习如何利用基于 XAML 的应用程序的数据绑定功能，这些功能允许在 Windows 应用、WPF 和 Xamarin 之间共享大量代码。你也可以为 iOS 和 Android 平台开发时共享大量代码。本书本身不介绍创建 WPF 应用程序——这项技术近年来改进不大，你应该考虑切换到通用 Windows 平台，如果你使用在第 34 章学到的知识，这会更容易实现。WPF 应用程序仍然需要维护。要深入了解 WPF，你应该阅读本书的前一版《Professional C# 6 and .NET Core 1.0》。

在第 35 章“样式设计 Windows 应用”中，你将了解如何为基于 XAML 的应用程序设置样式。第 36 章“高级 Windows 应用”深入介绍使用通用 Windows 平台创建 Windows 应用的高级功能。你将了解应用服务、墨迹书写、AutoSuggest 控件、高级编译绑定功能等内容。

第 37 章“Xamarin.Forms”将帮助你开始针对 Windows、Android 和 iPhone 的 Xamarin 开发，并揭示其背后的原理。你将了解 Xamarin.Android、Xamarin.iOS 与 Xamarin.Forms 之间的区别。你将看到 Xamarin.Forms 控件与 Windows 控件的不同之处，以便更快地从 Windows 开发转向 Xamarin。本章的一个较大示例使用了与第 34 章中 Windows 应用相同的 MVVM 库。

## 附加章节

五个附加章节可在 www.wrox.com 上下载。搜索本书的 ISBN（978-1-119-44927-0）以查找 PDF。

附加章节 1“组合”介绍了 Microsoft Composition，它允许在容器和部件之间创建独立性。在附加章节 2“XML 和 JSON”中，你将了解将对象序列化为 XML 和 JSON，以及读取和写入 XML 的不同技术。

附加章节 3 介绍了面向 Web 应用程序的发布/订阅技术，形式为使用 ASP.NET Core 技术 WebHooks 和 SignalR。附加章节 4 将让你全新了解使用 Bot Services 和 Azure 认知服务创建应用程序。

附加章节 5“更多 Windows 应用功能”介绍了一些与 Windows 应用相关的额外主题：使用相机、使用地理位置访问当前位置信息、使用 MapControl 以各种格式显示地图，以及多种传感器（例如提供光照信息和测量重力加速度的传感器）。

## 约定

为了帮助你充分利用本书内容并跟踪正在发生的事情，我在全书中使用了一些约定。

> **警告** 警告会将与周围文本直接相关的重要、不容遗忘的信息加粗显示。

> **注释** 注释表示与当前讨论相关的注释、提示、线索、技巧和/或旁注。

关于文本中的样式：

- 我们在介绍新术语和重要单词时会加以突出显示。
- 我们这样显示键盘按键：Ctrl+A。
- 我们在文本中这样显示文件名、URL 和代码：persistence.properties。

我们以两种不同的方式呈现代码：

大多数代码示例使用无高亮显示的等宽字体。

我们使用粗体来强调在当前上下文中特别重要的代码，或显示与先前代码片段的更改。

## 源代码

在学习本书中的示例时，你可以选择手动输入所有代码，也可以使用随书提供的源代码文件。本书中使用的所有源代码均可在 www.wrox.com 上下载。进入网站后，只需（通过使用搜索框或使用标题列表之一）找到本书的标题，然后在书籍详情页上单击“下载代码”链接，即可获取本书的所有源代码。

> **注释** 由于许多书籍的标题相似，按 ISBN 搜索可能是最简单的方法；本书的 ISBN 是 978-1-119-44927-0。

下载代码后，只需使用你喜欢的压缩工具将其解压缩即可。或者，你可以访问 Wrox 主要代码下载页面 http://www.wrox.com/dynamic/books/download.aspx，查看本书及所有其他 Wrox 图书提供的代码。

## GitHub

源代码也可在 GitHub 上获取，网址为 http://www.github.com/ProfessionalCSharp/ProfessionalCSharp7。使用 GitHub，你还可以使用 Web 浏览器打开每个源代码文件。使用该网站时，你可以下载一个 zip 文件中的完整源代码。你还可以将源代码克隆到系统上的本地目录。只需安装 Git 工具，你可以使用 Visual Studio 进行安装，或从 https://git-scm.com/downloads 下载适用于 Windows、Linux 和 Mac 的 Git 工具。要将源代码克隆到本地目录，请使用 git clone：

```
> git clone https://www.github.com/ProfessionalCSharp/ProfessionalCSharp7
```

使用此命令，完整的源代码将复制到子目录 ProfessionalCSharp7。从那里，你可以开始使用源文件。

随着 Visual Studio 更新的推出，以及 SignalR 等库的发布，源代码将在 GitHub 上更新。如果克隆后源代码发生更改，你可以在将当前目录更改为源代码目录后拉取最新更改：

```
> git pull
```

如果你对源代码进行了一些更改，git pull 可能会导致错误。如果发生这种情况，你可以暂存你的更改，然后再次拉取：

```
> git stash
```

```
> git pull
```

Git 命令的完整列表可在 http://git-scm.com/docs 上找到。

如果在源代码方面遇到问题，可以在存储库中报告问题。只需在浏览器中打开 https://github.com/ProfessionalCSharp/ProfessionalCSharp7，单击“问题”选项卡，然后单击“新建问题”按钮。这将打开一个编辑器，如图 1 所示。请尽可能详细地描述你的问题。

![](img/f39ef1cbdb002552be11a83e02969baf_67_0.png)

图 1

报告问题需要 GitHub 帐户。如果你有 GitHub 帐户，还可以将源代码存储库复刻到你的帐户。有关使用 GitHub 的更多信息，请查看 `https://guides.github.com/activities/hello-world`。

> **注意：** 无需加入 GitHub 即可在本地读取源代码和问题并克隆存储库。要在 GitHub 上发布问题和创建自己的存储库，你需要自己的 GitHub 帐户。

## 勘误

我们竭力确保文本或代码中没有错误。然而，没有人是完美的，错误确实会发生。如果你在我们的某本书中发现错误，例如拼写错误或有缺陷的代码片段，我们将不胜感激地接收你的反馈。通过提交勘误，你可能会让另一位读者免于数小时的沮丧，同时也能帮助提供更高质量的信息。

要查找本书的勘误页面，请访问 `http://www.wrox.com`，并使用搜索框或标题列表之一查找书名。然后，在书籍详情页上，单击“图书勘误”链接。在此页面上，你可以查看已提交并由 Wrox 编辑发布的本书的所有勘误。包含每本书勘误链接的完整图书列表也可在 `www.wrox.com/misc-pages/booklist.shtml` 上找到。

如果在“图书勘误”页面上未发现“你的”错误，请访问 `www.wrox.com/contact/techsupport.shtml` 并填写表格，将你发现的错误发送给我们。我们将检查信息，并在适当的情况下在本书的勘误页面上发布消息，并在本书后续版本中修复问题。

