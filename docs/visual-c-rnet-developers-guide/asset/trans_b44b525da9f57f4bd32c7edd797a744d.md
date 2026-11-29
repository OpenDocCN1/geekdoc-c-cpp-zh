

起到混淆而非帮助的作用。Message::Show() 是你作为开发者为面向对象编程所付出代价的一个例子——不再有全局函数。

## System.Drawing 命名空间快速概述

System.Drawing 命名空间包含用于在屏幕上显示任何类型图形信息的所有类。使用此命名空间的技术与你可能通过 Win32 学到的任何内容都完全不同。大部分情况下，这些类易于理解。最棒的是，你不再需要使用 DC 了。

我们将在后续章节中将此命名空间作为源代码的一部分进行讨论。该命名空间包含你所期望的一切。你会找到用于创建画笔和刷子、处理位图以及在屏幕上呈现图像的类。你会注意到的第一个重大变化是，该命名空间提供常见值的枚举，因此你在开发应用程序时不需要“记住”它们。例如，如果你想创建一个黑色刷子，你将指定 Color::Black 值，而不是 RGB 值。

绘图命令也比 Win32 API 中的命令更易于使用。所有绘图命令都始于定义用于绘制图像的画笔和带有边界坐标的矩形。在处理弧等原始图形时，你将使用角度（度）定义起始位置。终点定义为从起始点开始的角度测量值。

归根结底，System.Drawing 命名空间提供了 Win32 API 的大部分（但不是全部）功能，且不一致性很小。该命名空间提供的一个功能你在 Win32 API 中找不到（这将在本章的“使用 GIF 文件的动画技术”部分中讨论）。与 Win32 API 相比，System.Drawing 命名空间提供的 GDI+ 功能非常出色，但缺少的一项是对三维绘图的支持。缺乏三维绘图支持有几个可能的原因。首先，从事游戏编程的开发者短期内不太可能对托管代码感兴趣。其次，尽管科学界可以很好地利用三维绘图支持，但这些开发者中有许多依赖 UNIX 或 Linux。最后，Microsoft 的重点是面向业务用户——即可以使用二维图形且不太需要三维绘图所提供功能的开发者。

## 编写图形桌面应用程序

如前所述，在 Visual Studio .NET 语言设置中，Visual C++ 独具特色，因为它能同样轻松地处理托管代码和非托管代码。此外，你可以像生成依赖 .NET Framework 的应用程序一样轻松地生成本机 EXE 应用程序。

接下来的两个部分将介绍基本图形应用程序。非托管代码示例展示了如何执行加载位图、光标和图标等基本任务。我们还将讨论如何执行基本绘图任务，例如使用绘图原始图形。托管代码示例将同样展示如何使用 .NET Framework 加载位图、光标和图标。你还将从 .NET 角度了解绘图原始图形。通过比较这两个部分，你可以了解托管和非托管环境中 Windows 绘图的功能——至少在功能重叠的部分是如此。（请记住，你仍将使用非托管代码来访问 DirectX 等功能。）

## 使用非托管代码

如本简介所述，本示例向你展示如何加载和卸载基本图形以及使用绘图原始图形。非托管代码示例使用 MFC 应用程序项目。我将我的项目命名为 UnmanagedGraph，但任何名称都可以。你不希望使用基于对话框的应用程序类型（位于应用程序类型选项卡上）。在用户界面功能选项卡上，将对话框标题设置为 Unmanaged Graphic Example。做出这些更改后，单击“完成”以创建项目。

此时，你将看到空白对话框。向其中添加三个按钮。为第一个按钮指定 ID 为 IDC_ICONS，标题为 Icons。第二个按钮的 ID 为 IDC_GRAPHICS，标题为 Graphics。第三个按钮的 ID 为 IDC_DRAWING，标题为 Drawing。

### 使用图标

我们需要添加一个处理程序，将标准图标加载到显示区域。右键单击 IDC_ICONS，并从上下文菜单中选择“添加事件处理程序”。当你看到事件处理程序向导时，在“消息类型”字段中选择 BN_CLICKED，然后单击“添加”和“编辑”。你将看到 OnBnClickedIcons() 函数已添加到应用程序中。清单 4-1 显示了你要为此函数添加的代码。

### 清单 4-1

```
void CUnmanagedGraphDlg::OnBnClickedIcons()
{
    HICON hIcon; // An icon handle.
    CRect oRect; // Text display area.

    // Initialize oRect
    oRect.bottom = 36;
    oRect.top = 4;
    oRect.left = 40;
    oRect.right = 256;

    // Get the device context for the current window.
    pdc = this->GetDC();

    // Load and display the icons.
    hIcon = LoadIcon(NULL, IDI_APPLICATION);
    DrawIcon(pdc->m_hDC, 4, 4, hIcon);
    DrawText(pdc->m_hDC, "Application", 11, LPRECT(oRect),
    DT_VCENTER);

    // Release the device context.
    this->ReleaseDC(pdc);
}
```

清单 4-1 展示了使用标准 DC 策略处理图标的基本方法。事实上，这是开发者用于每个版本 Win32 API 的相同方法。CD-ROM 上的代码比清单中显示的代码稍长一些。你将在源代码中看到所有列出的图标。在屏幕上呈现图标或光标时，需要执行的步骤始终相同。

- 1. 为要使用的设备创建 DC。
- 2. 加载要显示的图标或光标。
- 3. 使用 DC 在屏幕上绘制图标。
- 4. 释放 DC。

本示例展示了如何使用标准 Windows 图标。你也可以将图标加载到项目中。如果你计划使用 BMP、ICO 或 CUR 文件以外的任何内容，则需要单击“导入”。Visual C++.NET 支持多种其他文件类型，但将它们列为自定义资源。要添加新图标，请在“资源视图”选项卡中的任意位置右键单击，并从上下文菜单中选择“添加 | 添加资源”。接下来你将看到“添加资源”对话框，其中可以从任何标准资源中进行选择。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_112_0.png)

请注意，清单 4-1 中的示例代码还包含 DrawText() 函数调用。此调用使你能够在每个屏幕上看到每个图标资源的名称。请注意，DrawText() 调用还包括 DC 的句柄、文本的边界矩形以及一个或多个确定 Windows 如何绘制文本的常数。在此示例中，我们使用 DT_VCENTER 将文本在屏幕上居中显示。当前产品实现中的一个错误阻止文本正确显示，但 Microsoft 可能会在你阅读本章时修复此问题。

如前所述，创建 DC 确实有替代方案。清单 4-2 展示了使用 CClientDC 类的效果。（注意，我已将此作为“图标 2”按钮添加到示例中，你可以在源代码 CD 上看到相关信息。）你会注意到，此代码比清单 4-1 中的代码更短。虽然基本技术相同，但 CClientDC 类会为你执行部分工作。此外，该类通过将必要的绘图命令作为类的一部分来减轻你的工作量。与其使用指针，不如在 CClientDC 类中将 DrawIcon() 或 DrawText() 作为方法调用。

### 清单 4-2

```
void CUnmanagedGraphDlg::OnBnClickedIcons2()
{
    HICON hIcon; // An icon handle.
    CRect oRect; // Text display area.

    // Initialize oRect
    oRect.bottom = 36;
    oRect.top = 4;
    oRect.left = 40;
    oRect.right = 256;

    // Create the client DC.
    CClientDC pdc(this);

    // Load and display the icons.
    hIcon = LoadIcon(NULL, IDI_APPLICATION);
    pdc.DrawIcon(4, 4, hIcon);
    pdc.DrawText("Application", 11, LPRECT(oRect), DT_VCENTER);
}
```

OnBnClickedIcons2() 还向你展示了如何在应用程序中使用自定义图标。（你将在源代码 CD 的第 04 章文件夹中找到 RedIcon.ICO 文件。）基本区别在于加载图标的方式。以下是你将在源代码 CD 文件中找到的新图标加载代码。

```
hIcon = LoadIcon(AfxGetInstanceHandle(),
MAKEINTRESOURCE(IDI_RED_ARROW));
```

完成的图标按钮会生成标准图标列表。你将在消息框中以及 Windows 中的其他用途中使用这些图标。以下是源代码 CD 上完整代码的输出。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_113_0.png)

## 使用位图

位图比你将要处理的其他类型的图形稍微棘手一些。它们需要特殊处理，因为你不是以与处理图形原始图形相同的方式在屏幕上绘制位图。此外，位图使用许多非标准文件格式。本节将

