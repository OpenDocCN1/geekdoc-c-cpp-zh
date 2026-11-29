

// CDLLTestDlg dialog
class CDLLTestDlg : public CDialog
{
// Construction
public:
CDLLTestDlg(CWnd* pParent = NULL); // standard constructor
// Dialog Data
enum { IDD = IDD_DLLTEST_DIALOG };
protected:
virtual void DoDataExchange(CDataExchange* pDX); // DDX/DDV
support
// Implementation
protected:
HICON m_hIcon;
// Generated message map functions
virtual BOOL OnInitDialog();
afx_msg void OnPaint();
afx_msg HCURSOR OnQueryDragIcon();
DECLARE_MESSAGE_MAP()
public:
afx_msg void OnBnClickedAddThread();
CWinThread *pThread; // New thread pointer.
};

此时，主应用程序对话框已准备就绪。我们需要做的就是添加一些代码，使“添加线程”按钮可用。清单 3-9 显示了需要添加的代码。

### Listing 3-9

```
void CDLLTestDlg::OnBnClickedAddThread()
{
// Create a worker thread.
pThread = AfxBeginThread(DoDialog,
NULL,
THREAD_PRIORITY_NORMAL,
0,
0,
NULL );
}
```

可以看出，这段代码所做的就是使用导入的 **DoDialog()** 函数创建一个线程。总之，调用 DLL 版本的工作线程与在应用程序本身中使用工作线程并无太大区别。

> **注意**
> 在尝试运行应用程序之前，必须将 DLLThread.DLL 文件复制到 DLLTest 应用程序文件夹中。否则，Windows 会报错找不到 DLL 文件。

如果此时运行该应用程序，你将看到与前一个示例中许多相同的内容。每次单击“添加线程”按钮时，进程查看器都会显示一个新线程。使用 DLL 确实需要多占用一些内存——在使用进程查看器时你会看到这一点。使用 Spy++ 查看应用程序将显示主线程及其关联窗口，以及你创建的任何工作线程。但是，由于这次我们在工作线程中创建了一个消息框，因此你还会看到与每个工作线程关联的对话框。

## 第 4 章：使用图形

### 概述

Windows 是一个图形环境。因此，大多数 Windows 桌面应用程序都提供某种图形支持，这并不奇怪。在第 2 章的“使用资源”部分中，我们讨论了作为资源的图形。例如，大多数应用程序都带有一个图标，用于在资源管理器和“开始”菜单中标识它们。此外，处理数据的应用程序通常为其支持的每个文件扩展名提供一个或多个图标。在处理图标等某些类型的图形时，资源非常合适。

你会遇到需要支持其他类型的图形图像，或者需要支持的图像不是在设计时确定的情况。例如，如果要显示硬盘上的 PCX 图像，不太可能将其作为资源放入应用程序中。在这种情况下，你将在外部访问图形，这意味着从硬盘将其加载到内存中并在屏幕上显示。

**Visual C++** 在多个层面提供图形支持。例如，你可以从数据流（如 Internet 连接）加载图像，也可以从硬盘加载图像。**Visual C++ .NET** 还包含两种不同的图形处理方法：托管和非托管。非托管方法依赖于你过去一直使用的相同 Win32 调用。当你需要为不支持（或将不支持）.NET Framework 的平台创建本地可执行文件时，应该使用此方法。托管方法依赖于 .NET Framework 中的新类。你会发现这些类有很多优点，但也存在一些陷阱。我们将讨论使用这两种 C++ 技术的优缺点。

### Visual C++ 图形支持

Visual C++ 在图形支持方面提供了大量功能。事实上，考虑到 Microsoft 构建 Visual Studio .NET 的方式，Visual C++ 可能比你可以使用的任何其他语言都有更多可提供的内容。我们将在接下来的部分中讨论 Visual C++ 具体有什么可提供的。你将了解在 Visual C++ .NET 中可以找到的扩展图形支持。本节还会告诉你为了获得这些额外好处需要付出什么代价。理解使用任何编程语言的权衡非常重要。

第二部分讨论了 Image Editor 实用程序。你需要了解此实用程序，以便充分利用 Visual Studio。IDE 本身确实原生支持某些类型的资源，例如图标。但是，如果你正在阅读本书的这一部分，你需要的超出了 Visual Studio .NET IDE 所能提供的内容。Image Editor 是一个简单而有效的绘图工具。当然，如果你需要更强大的功能或想要创建动画，则需要第三方产品。我们将在本章的“使用 GIF 文件的动画技术”部分讨论一些产品。

接下来的三个部分将帮助我们了解 Visual C++ 开发人员的图形编程支持。在第三部分中，我们将为编写非托管应用程序的读者讨论 Windows API。本节不会讨论每个 API 调用的每个细微差别，但会提供良好的概述。第四部分和第五部分讨论了在 Visual Studio .NET 下进行托管编程需要知道的两个 .NET Framework 命名空间。同样，我们将从概述角度讨论这两个命名空间，而不是深入探讨每个细微差别。（你将在学习本章的代码示例时看到许多细节。）

### 扩展图形支持

Visual C++ 是一种低级语言。因此，有些人从未将 Visual C++ 视为最终用户图形编程的最佳选择，但他们确实认为它是许多类型图形处理的最佳选择。Visual C++ 提供了许多图形例程所需的低级位操作，并提供了必要的速度，以允许耗费处理器的图形例程在典型工作站上快速运行。一直以来的难点在于创建 Visual C++ 应用程序所需的代码量。某些语言，例如 Visual Basic（以及现在的 C#），提供了快速编写图形显示例程的方法。

Visual C++ .NET 在一定程度上改变了编程图景，并使使用图形变得容易得多。如果你的唯一目标是显示图形，并且可以面向支持 .NET Framework 的机器，则可以使用与其他人相同的技术来显示图形。代码相对简单，甚至调试也毫不费力。事实上，使用 .NET 使得处理某些类型的图形应用程序几乎变得微不足道。

Microsoft 在创建 .NET Framework 时仔细考虑了大多数开发人员的工作环境。.NET Framework 并不是 Windows API 的一对一替代品，尤其是在编写图形应用程序时。虽然 .NET Framework 确实使编写图形应用程序变得容易，但它也缺乏你在 Windows API 中会找到的支持深度。例如，.NET Framework 中的所有图形处理都是二维的。如果你需要三维支持，则需要使用 Windows API 调用并提供对 DirectX 的访问。简而言之，.NET Framework 的重点是可以依赖二维呈现的业务应用程序。

你会发现 Visual Studio .NET 对 Internet 的重视程度更高，甚至超过了 Visual Studio 6。这种重视的结果之一是支持更多的图形文件类型。最重要的两个新增功能是对联合摄影专家组（JPEG 或 JPG）和可移植网络图形（PNG）文件格式的支持。你还会发现对旧图形格式（如图形交换格式（GIF））的更好支持。当然，只有在使用 .NET Framework 时才能获得此支持。Windows API 仍然将你限制在过去的图形格式中，例如位图（BMP）、光标（CUR）和图标（ICO）。

> **注意**
> 在撰写本文时，Visual Studio .NET 对 GIF 和 JPG 等非本机图形格式的支持远非完美。IDE 将图像作为自定义资源加载，并拒绝将其显示为十六进制数据以外的任何内容。虽然此限制不会阻止你在应用程序中使用图像，但这意味着你无法在 IDE 中查看图像。如果你计划使用非本机类型，则必须使用第三方编辑器创建图像。

对所有 Visual Studio .NET 用户来说，更重要的功能之一是 IDE 中增强的绘图功能。图 4-1 显示了 Visual Studio .NET 的一个典型图标示例。请注意，此图标为 256 色。你也可以选择更高或更低的颜色深度（最高可达 32 位颜色）。Visual Studio .NET 支持 16x16、32x32 和新的 48x48 像素图标。你还可以创建通常的光标和位图。我们在第 2 章的“使用资源”部分中讨论了这些功能。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_106_0.png)

图 4-1：Visual Studio .NET IDE 提供了比以前版本更好的图形绘制功能。

位图一词在 Visual Studio .NET 中比该产品的早期版本更具通用性。现在你可以将 BMP、设备无关位图 (DIB)、GIF、JPG、JPEG 文件用作位图，这使得 Visual Studio .NET 更加灵活。位图支持的唯一问题是它仅支持单图像文件。你不能将动画 GIF 放入应用程序中。我们将在本章的“使用 GIF 文件的动画技术”部分讨论绕过动画图形问题的一种技术。

### 使用 Image Editor

考虑到 Visual Studio .NET 中具有的高级绘图功能，你可能会奇怪为什么有人需要外部编辑器。Image Editor 是一个方便的工具。它使你无需启动 Visual Studio .NET IDE 即可创建新图形。（两种产品之间的内存占用差异很大。）此外，你使用 Image Editor 创建的图形将适用于每个版本的 Visual Studio 和 Windows。你将

