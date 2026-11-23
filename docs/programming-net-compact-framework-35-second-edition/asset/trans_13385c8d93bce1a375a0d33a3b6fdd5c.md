

永远无法工作。在我们的示例中，我们依赖程序主线程中的消息循环来实现这一点。你可以在生产代码中做同样的事情，也可以创建一个后台线程——前提是确保拥有回调函数的线程中存在消息队列并对该队列进行主动轮询。我们的连接检测回调对象是在程序主窗体的构造函数中通过以下代码创建的：

```
// Create detect connect object.
m_rapid = new RapitConnectDetect(this, this.m_deleConnect);
m_rapid.Init();
m_rapid.Enable(true);
```

我们的连接检测机制在用户界面线程上运行，这意味着我们可以免费获得与程序用户界面的同步。然而，我们使用线程安全的 Invoke 函数来过滤从回调到控件的所有调用。通过在两个类之间提供单一联系点，我们使代码更易于支持（并且，我们希望，也更易于复用！），并且如果有必要，也可以轻松地将回调放在后台线程上。这个示例表明，对 Invoke 函数的调用（控件间线程调用所必需的）是非常灵活的。Invoke 可用于在线程之间进行调用（如前所示）；当调用方和目标控件在同一线程上时，也可以使用它。初学者在 .NET 编程中常犯的错误是得出结论认为 Invoke 函数只能用于线程间调用，但事实并非如此。

与其他回调函数一样，我们首先需要一个委托变量的声明，例如：

```
private EventHandler m_deleConnect;
```

我们使用指向目标函数的指针来初始化此值：

```
m_deleConnect = new EventHandler(this.DetectCallback);
```

### 清单 9.13 DetectCallback 检测连接的启动和停止

```
/// <summary>
/// DetectCallback - Called to notify start and end of
/// ActiveSync connections
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
private void
DetectCallback(object sender, System.EventArgs e)
{
	INVOKE_CONNECT it = this.m_rapid.itReason;
	switch(it)
	{
	case INVOKE_CONNECT.START:
		this.cmdConnect.Click(this, new EventArgs());
		this.txtStartDir.Text = @"\\";
		this.chkSubs.Checked = true;
		this.cmdFind_Click(this, new EventArgs());
		break;
	case INVOKE_CONNECT.STOP:
		this.cmdDisconnect_Click(this, new EventArgs());
		break;
	}
}
```

检测到连接时，我们模拟用户执行手动连接的操作：单击“连接”按钮，填写搜索条件，然后单击“查找”按钮。收到断开连接事件时，我们再次模拟用户操作，即单击“断开连接”按钮。

## 9.4 加载程序和 DLL

本章大部分讨论都关于使用 RAPI 函数访问设备对象存储的各个部分。在本节中，我们将探讨启动正在运行的程序以及加载 DLL。你可以运行任何类型的程序，包括 Win32 程序和 .NET Compact Framework 程序。至于加载 DLL，你只能加载 Win32 DLL。原因是 RAPI 在导出函数处调用 DLL，而 .NET Compact Framework 库无法导出函数。

当然，你可以访问 Windows CE 文件系统中已存在的程序和 DLL。然而，真正有趣的场景涉及将程序或 DLL 下载到设备并启动它。要使 Win32 可执行文件正常工作，你必须知道目标系统上存在什么 CPU。我们将花一些时间探讨如何获取设备端信息，以便在下载程序之前知道存在什么 CPU。

运行 .NET Compact Framework 程序的要求不同。你不需要知道存在什么 CPU，因为 .NET Compact Framework 程序在不同 CPU 之间是可移植的。

然而，在下载并运行 .NET Compact Framework 程序之前，你需要确保系统上存在 .NET Compact Framework 本身。我们将展示一种实现方法。

### 9.4.1 运行设备端程序

你可以通过调用 CeCreateProcess 函数来启动程序。你可以使用两个 P/Invoke 包装器中的任意一个来调用此函数，如下所示：

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeCreateProcess (string lpApplicationName,
    string lpCommandLine, int Res1, int Res2, int Res3,
    int dwCreationFlags, int Res4, int Res5, int Res6,
    ref PROCESS_INFORMATION lpProcessInformation);
```

```
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeCreateProcess (string lpApplicationName, int Zero,
    int Res1, int Res2, int Res3, int dwCreationFlags, int Res4,
    int Res5, int Res6,
    ref PROCESS_INFORMATION lpProcessInformation);
```

我们定义了两个包装器，以便你可以选择是否为程序提供参数。两个包装器的第一个和最后一个参数是最重要的——其余参数可以设置为某种形式的零（0 或 string.Empty）。第一个参数是程序的完全限定路径。如果程序不在 \windows 目录中，你必须指定完整路径，因为 Windows CE 没有像桌面 Windows 那样的 PATH 环境变量。

最后一个参数是指向 PROCESS_INFORMATION 结构的指针，其 P/Invoke 定义如下：

```
[StructLayout(LayoutKind.Sequential, Pack=4)]
public struct PROCESS_INFORMATION
{
    public IntPtr hProcess;
    public IntPtr hThread;
    public int dwProcessId;
    public int dwThreadId;
};
```

以下是使用此数据结构和 CeCreateProcess 函数运行计算器程序 calc.exe 的方法：

```
string strProg = @"windows\calc.exe";
Rapi.PROCESS_INFORMATION pi = new Rapi.PROCESS_INFORMATION();
Rapi.CeCreateProcess(strProg, 0, 0, 0, 0, 0, 0, ref pi);
Rapi.CeCloseHandle(pi.hProcess);
Rapi.CeCloseHandle(pi.hThread);
```

请注意，我们在启动程序后关闭创建的进程和线程句柄。关闭句柄不会导致正在运行的程序终止，而只是释放我们与该程序的连接。这样做允许 Windows CE 在进程终止后正确清理。

### 9.4.2 加载设备端 DLL

从桌面程序调用 CeRapiInvoke 函数以加载设备端 DLL 并调用该 DLL 中的入口点。此函数的两个 P/Invoke 包装器如下所示：

```
// Block mode - Set ppIRAPIStream to zero.
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern int
CeRapiInvoke (string pDLLPath, string pFunctionName, int cbInput,
    IntPtr pInput, ref IntPtr pcbOutput, ref IntPtr ppOutput,
    int Res1, int dwReserved);
```

```
// Stream mode - Set ppIRAPIStream to valid IRAPIStream interface.
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern int
CeRapiInvoke (string pDLLPath, string pFunctionName, int cbInput,
    IntPtr pInput, int Res1, int Res2,
    ref IRAPIStream ppIRAPIStream, int dwReserved);
```

此函数有两个重载，因为它有两种模式：块模式和流模式。你可以通过查看倒数第二个参数（Res1）来判断选择了哪种模式：块模式为 0，流模式为有效的 COM 接口指针。第一个函数重载支持块模式，因为它允许你将此关键参数设置为 0。第二个函数重载用于流模式，此时 ppIRAPIStream 值必须是有效的 IRAPIStream 接口指针。

无论你选择哪种模式，当你调用 CeRapiInvoke 函数时，它会加载请求的 DLL 并调用你指定的函数。.NET Compact Framework 1.0 版不允许你创建导出 C 可调用函数的 DLL。因此，目标 DLL 不能是托管代码 DLL，而必须是非托管 DLL，并且你调用的函数必须是 C 或 C++ 函数。

无论你是否是经验丰富的 C/C++ 程序员，导出 DLL 函数的 Win32 声明都包含特定于 Windows 编程的元素。以下是如何为设备端 DLL 声明名为 InvokeFunction 的导出函数，以便该函数可以通过桌面端应用程序对 CeRapiInvoke 函数的调用来访问：

```
// Win32 declaration for device-side DLL function
extern "C" HRESULT __declspec(dllexport)
InvokeFunction(DWORD cbInput, BYTE *pInput,
DWORD *pcbOutput, BYTE **ppOutput,
IRAPIStream *pIRAPIStream)
```

即使是经验丰富的 C/C++ 程序员（尤其是初次接触 Win32 编程的人）也可能对这个函数声明感到困惑。以下是关于函数声明中各部分含义的详细说明。

### 保留参数

使用 P/Invoke 调用 Win32 库时，你有时会遇到需要向 Win32 函数传递 NULL 指针的情况，例如在调用 CeRapiInvoke 函数以请求块模式时。为了保持简单，我们重载了函数并将参数名设置为 Reserved（或者当有多个保留参数时，设置为 ResN，其中 N = 1, 2, 3 等）。将保留值设置为 0。

- extern "C": 保留 C 样式函数名。C++ 样式函数名会被“修饰”以支持函数重载；我们通过此声明禁用该功能。
- HRESULT: 这是函数返回值，一个 COM“结果代码”。.NET 处理此类值的方法是将其视为 32 位整数（C# int）。
- __declspec(dllexport): 此函数被导出，以便在 DLL 外部可见。这或模块定义（.def）文件 EXPORTS 部分中的可比条目是必需的，因为 DLL 函数在 Windows 中默认是私有的（因此是隐藏的）。

