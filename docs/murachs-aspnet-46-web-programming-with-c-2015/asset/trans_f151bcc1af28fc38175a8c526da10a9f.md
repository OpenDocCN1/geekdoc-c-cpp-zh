

## 如何在响应式 Web 设计中使用 Bootstrap

随着手机和平板电脑越来越流行，确保您的 Web 应用程序在各种尺寸的设备上都显示良好非常重要。这称为响应式 Web 设计，使用响应式设计的 Web 应用程序称为移动友好。

使用响应式 Web 设计的应用程序不仅在手机和平板电脑上显示良好，而且更易于使用。这是因为您不必在小屏幕上滚动和调整大小。事实上，这一点非常重要，以至于 Google 最近更改了其搜索算法，使移动友好的应用程序在搜索结果中排名更靠前。

使 Web 应用程序响应式的一种方法是使用 CSS3 媒体查询。媒体查询允许您根据条件（例如屏幕宽度）调整页面的布局。但是，开发媒体查询可能很耗时，因此已开发出框架来自动化此过程。

框架包含常见情况的通用代码，并可以自定义以满足单个项目的需求。响应式 Web 设计的一个流行框架是 Bootstrap，最初由 Twitter 开发。Bootstrap 使用 CSS 和 JavaScript 使 Web 页面自动适应不同的屏幕尺寸。在以下主题中，您将学习如何将 Bootstrap 与 ASP.NET Web 应用程序一起使用。

## Future Value 应用程序的响应式用户界面

图 3-14 显示了使用 Bootstrap 使其响应式的 Future Value 应用程序的一个版本。这里，第一个屏幕对应于桌面浏览器的宽度。如您所见，页面有一个大横幅部分和一个边框，标签、控件和验证消息并排布置，就像非响应式版本的应用程序（如图 3-1 所示）一样。

第二个屏幕对应于平板电脑浏览器的宽度。在此屏幕中，页面仍然有一个大横幅和一个边框，但标签、控件和验证消息相互堆叠。这使页面变窄以匹配变窄的屏幕，并使您无需左右滚动即可查看整个页面。控件还跨越屏幕宽度，以便在触摸屏上更易于使用。

第三个屏幕对应于智能手机浏览器的宽度。在此屏幕中，边框消失，横幅及其内容已调整位置以适应更窄的屏幕。标签、控件和验证消息仍然堆叠，并且仍然跨越屏幕，因此在触摸屏上易于使用。但它们也已变窄以适应屏幕。

需要注意的是，当您缩小或放大浏览器窗口，或在手机、平板电脑或桌面上显示页面时，这些更改会自动发生。您所要做的就是将 Bootstrap 添加到您的应用程序中，然后使用它提供的类。

## 不同屏幕宽度下的响应式 Future Value 应用程序

![](img/5cb033197cf93d63092d2de16fc45438_126_0.png)

## 描述

- Web 应用程序应适应每种屏幕尺寸。这称为响应式 Web 设计。
- 您可以使用 Bootstrap 在 ASP.NET 中实现响应式 Web 设计。Bootstrap 使用 CSS 和 JavaScript 调整 Web 页面的布局。

## 注意

- 您在第 2 章中了解的 Web Forms 模板使用 Bootstrap，并且是示例代码的良好来源。您将在练习 3-3 中有机会审查此代码。

## 如何将 Bootstrap 添加到 Web 应用程序中

图 3-15 显示了如何使用 NuGet 包管理器将 Bootstrap 添加到您的应用程序中。当您将 Bootstrap 添加到应用程序时，解决方案资源管理器中会出现三个新文件夹。Content 文件夹包含 CSS 文件，Scripts 文件夹包含 JavaScript 文件（包括 Bootstrap 依赖的 jQuery 库），fonts 文件夹包含字体文件。为保持一致性，您还应将自己的 CSS 和 JavaScript 文件添加到 Content 和 Scripts 文件夹中。

将 Bootstrap 添加到应用程序后，您需要在要使用 Bootstrap 的任何页面的 head 元素中添加一些 HTML 标签。通常，这将是应用程序中的每个页面。

您需要添加的第一个标签是一个 meta 标签。meta 标签向浏览器提供有关 Web 应用程序的信息，但这些标签不会显示给用户。常见的 meta 标签包含关键字和描述、文档的作者或页面上次修改的日期。对于 Bootstrap，您需要添加一个 name 属性设置为“viewport”的 meta 标签。

视口是查看者可见的 Web 页面部分，其大小因设备而异。使用 Bootstrap 时，您应按图中所示设置视口 meta 标签。此 meta 标签确保页面宽度将与设备宽度对应。它还设置初始缩放因子，因此浏览器不会在较小设备上缩放页面。

接下来的两个标签是 link 标签，用于附加 Content 文件夹中的外部样式表。请注意，附加 Bootstrap 样式表的标签在附加用户样式表的标签之前编码。这样，用户样式表可以覆盖 Bootstrap 样式表中的样式，并可以添加新样式。

最后两个标签是 script 标签，用于附加 jQuery 库和 Bootstrap 的 JavaScript 文件。script 标签使用 src 属性指示 JavaScript 文件的源或位置。在此情况下，这两个文件都位于 Scripts 文件夹中。与 link 标签一样，script 标签必须按正确顺序编码。具体来说，jQuery 库的 script 标签必须在 Bootstrap 文件的 script 标签之前编码。这是因为 Bootstrap 依赖于 jQuery 库。

如果您查看 Content 和 Scripts 文件夹，您会发现它们包含比图中附加的更多文件。这是因为下载包含不同情况的文件。例如，CSS 和 JavaScript 文件都有压缩版和常规版。您可以通过它们的扩展名区分这些版本。在大多数情况下，您将使用图中所示的压缩文件。但是，如果您想检查或调试 Bootstrap 提供的代码，可以使用常规文件。

将这些标签添加到 Web 窗体后，Visual Studio 为 Bootstrap 使用的各种 CSS 类提供 IntelliSense 支持。您将在下一节中了解其中许多类。

## NuGet 包管理器页面

![](img/5cb033197cf93d63092d2de16fc45438_128_0.png)

## 如何将 Bootstrap NuGet 包添加到 Web 应用程序中

- 1. 在解决方案资源管理器中右键单击项目，然后选择“管理 NuGet 包”。
- 2. 在出现的页面上，单击“浏览”，并确保在包源下拉列表中选择了 nuget.org。
- 3. 从左窗格中出现的包中选择 Bootstrap。（如果看不到此包，请在搜索框中键入“Bootstrap”。）单击“安装”按钮以添加 Bootstrap 及其所需的 jQuery 文件。

## 如何将 Bootstrap 添加到 Web 窗体

```html
<head runat="server">
    <title>Chapter 3: Future Value with Bootstrap</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link href="Content/bootstrap.min.css" rel="stylesheet" />
    <link href="Content/site.css" rel="stylesheet" />
    <script src="Scripts/jquery-1.9.1.min.js"></script>
    <script src="Scripts/bootstrap.min.js"></script>
</head>
```

## 描述

- 您可以使用 NuGet 包管理器将 Bootstrap 添加到 Web 应用程序中。然后，通过将上述 link 和 script 标签添加到 head 元素，将 Bootstrap 添加到 Web 窗体中。
- Bootstrap CSS 文件的 link 标签应在您自己的 CSS 文件的 link 标签之前编码。这样，您的 CSS 文件可以覆盖 Bootstrap 样式。
- jQuery JavaScript 文件的 script 标签应在 Bootstrap JavaScript 文件的 script 标签之前，因为 Bootstrap 文件依赖于 jQuery 文件。
- 将这些标签添加到 Web 窗体后，Visual Studio 为 Bootstrap CSS 类提供 IntelliSense。
- 视口是查看者可见的页面部分。视口 meta 标签控制视口宽度和页面首次加载时的初始缩放。

图 3-15 如何将 Bootstrap 添加到 Web 应用程序中

