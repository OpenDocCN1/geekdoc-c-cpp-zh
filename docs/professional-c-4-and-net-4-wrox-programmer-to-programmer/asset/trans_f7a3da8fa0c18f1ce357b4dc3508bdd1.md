

事件的名称必须与源接口内的方法名称相同。否则，事件无法为 COM 客户端进行映射。

## 使用接收器对象创建客户端

构建并注册 .NET 程序集，并将其安装到全局程序集缓存后，即可使用事件源生成客户端应用程序。使用 Visual Basic 6.0 实现实现 IDispatch 接口的回调或接收器对象，只需添加 With Events 关键字，这与 Visual Basic 当前处理 .NET 事件的方式非常相似。使用 C++ 工作量更大，但此处 Active Template Library 可提供帮助。

打开在“创建 COM 客户端应用程序”部分中创建的 C++ 控制台应用程序，并将以下包含添加到文件 stdafx.h 中：

```
#include <atlbase.h>
extern CComModule _Module;
#include <atlicom.h>
```

文件 stdafx.cpp 需要包含 ATL 实现文件 atlimpl.cpp：

```
#include <atlimpl.cpp>
```

将新类 CEventHandler 添加到文件 COMClient.cpp 中。该类包含由组件调用的 IDispatch 接口的实现。IDispatch 接口的实现由基类 IDispEventImpl 完成。该类读取类型库，以匹配方法的调度 ID 和类方法的参数。类 IDispEventImpl 的模板参数需要接收器对象的 ID（此处使用 ID 4）、实现回调方法的类（CEventHandler）、回调接口的接口 ID（DIID__IMathEvents）、类型库的 ID（LIBID_DotnetComponent）以及类型库的版本号。您可以在由 #import 语句创建的文件 dotnetcomponent.tlb 中找到命名的 ID DIID__IMathEvents 和 LIBID_DotnetComponent。

由 BEGIN_SINK_MAP 和 END_SINK_MAP 包围的接收器映射定义了接收器对象实现的方法。SINK_ENTRY_EX 将方法 OnCalcCompleted 映射到调度 ID 46200。此调度 ID 是在 .NET 组件的 IMathEvents 接口的方法 CalculationCompleted 中定义的。

```
class CEventHandler: public IDispEventImpl<4, CEventHandler,
    &DIID__IMathEvents, &LIBID_DotnetComponent, 1, 0>
{
public:
    BEGIN_SINK_MAP(CEventHandler)
        SINK_ENTRY_EX(4, DIID__IMathEvents, 46200, OnCalcCompleted)
    END_SINK_MAP()
    HRESULT __stdcall OnCalcCompleted()
    {
        cout << "calculation completed" << endl;
        return S_OK;
    }
};
```

主方法现在需要更改，以通知组件事件接收器对象的存在，以便组件可以回调到接收器。这可以通过传递 IUnknown 接口指针，使用 CEventHandler 类的方法 DispEventAdvise() 来完成。方法 DispEventUnadvise() 会再次注销接收器对象。

```
int __tmain(int argc, _TCHAR* argv[])
{
    HRESULT hr;
    hr = CoInitialize(NULL);
    try
    {
        IWelcomePtr spWelcome;
        hr = spWelcome.CreateInstance(__uuidof(DotnetComponent));
        IUnknownPtr spUnknown = spWelcome;

        cout << spWelcome->Greeting("Bill") << endl;

        CEventHandler* eventHandler = new CEventHandler();
        hr = eventHandler->DispEventAdvise(spUnknown);

        IMathPtr spMath;
        spMath = spWelcome; // QueryInterface()
        long result = spMath->Add(4, 5);
        cout << "result: " << result << endl;

        eventHandler->DispEventUnadvise(spWelcome.GetInterfacePtr());
        delete eventHandler;
    }
    catch (_com_error e)
    {
        cout << e.ErrorMessage() << endl;
    }

    CoUninitialize();
    return 0;
}
```

## 平台调用

.NET Framework 中并非所有 Windows API 调用的功能都可用。这不仅适用于旧的 Windows API 调用，也适用于 Windows 7 或 Windows Server 2008 R2 中的非常新的功能。也许您编写过一些导出非托管方法的 DLL，并希望从 C# 使用它们。

> 您可以在附录 A“面向 Windows 7 和 Windows Server 2008 R2 的准则”中阅读有关 Windows 7 和 Windows Server 2008 R2 特定功能的信息。

若要重用不包含 COM 对象（仅导出函数）的非托管库，可以使用平台调用（p/invoke）。使用 p/invoke 时，CLR 会加载包含应调用函数的 DLL 并封送参数。

要使用非托管函数，首先必须找出函数的导出名称。可以使用带有 /exports 选项的 dumpbin 工具来完成此操作。

例如，命令

```
dumpbin /exports c:\windows\system32\kernel32.dll | more
```

列出 DLL kernel32.dll 中的所有导出函数。在示例中，您使用 CreateHardLink() Windows API 函数创建指向现有文件的硬链接。使用此 API 调用，只要文件名位于同一硬盘上，就可以有多个引用同一文件的文件名。.NET Framework 4 中不提供此 API 调用，因此必须使用平台调用。

要调用本机函数，必须定义具有相同参数数量的 C# 外部方法，并且非托管方法定义的参数类型必须与托管代码中的类型进行映射。

Windows API 调用 CreateHardLink() 在 C++ 中具有以下定义：

```
BOOL CreateHardLink(
LPCSTR lpFileName,
LPCSTR lpExistingFileName,
LPSECURITY_ATTRIBUTES lpSecurityAttributes);
```

现在，必须将此定义映射到 .NET 数据类型。非托管代码中的返回类型是 BOOL，它简单地映射到 bool 数据类型。LPCSTR 定义指向 const 字符串的长指针。Windows API 对数据类型使用匈牙利命名法。LP 是长指针，C 是 const，STR 是以 null 结尾的字符串。T 将类型标记为泛型类型，该类型将解析为 LPCSTR（ANSI 字符串）或 LPCWSTR（宽 Unicode 字符串，具体取决于编译器设置）。C 字符串映射到 .NET 类型 String。LPSECURITY_ATTRIBUTES 是指向 SECURITY_ATTRIBUTES 类型结构的长指针。由于可以向此参数传递 null，因此将此类型映射到 IntPtr 是可以的。此方法的 C# 声明必须使用 extern 修饰符，因为函数声明位于 C# 代码中。相反，外部方法的声明位于 DLL kernel32.dll 中，并通过特性 [DllImport] 引用。由于 .NET 声明 CreateHardLink() 的返回类型为 bool，而本机方法 CreateHardLink() 返回 BOOL，因此一些额外的说明很有用。由于 C++ 中存在不同的布尔数据类型（例如，本机 bool 和 Windows 定义的 BOOL，它们具有不同的值），特性 [MarshalAs] 指定 .NET 类型 bool 应该映射到什么本机类型。

```
[DllImport("kernel32.dll", SetLastError=true,
EntryPoint="CreateHardLink", CharSet=CharSet.Unicode)]
[return: MarshalAs(UnmanagedType.Bool)]
public static extern bool CreateHardLink(string newFileName,
string existingFileName,
IntPtr securityAttributes);
```

> 网站 http://www.pinvoke.net 和可从 http://www.codeplex.com 下载的工具 P/Invoke Interop Assistant 对从本机代码转换为托管代码非常有帮助。

可以使用特性 [DllImport] 指定的设置在下表中列出。

| DLLIMPORT 属性或字段 | 说明 |
| :--- | :--- |
| EntryPoint | 可以为函数的 C# 声明指定与非托管库中不同的名称。非托管库中方法的名称在字段 EntryPoint 中定义。 |
| CallingConvention | 取决于用于编译非托管函数的编译器或编译器设置，可以使用不同的调用约定。调用约定决定从托管代码调用参数时如何处理参数。可以通过设置枚举值来定义调用约定。Windows API 通常在 Windows 操作系统上使用 StdCall 调用约定，在 Windows CE 上使用 Cdecl 调用约定。将值设置为 CallingConvention.Winapi 适用于 Windows 和 Windows CE 环境中的 Windows API。 |
| CharSet | 字符串参数可以是 ANSI 或 Unicode。使用 CharSet 设置，可以定义字符串的处理方式。CharSet 枚举定义的可能值为 Ansi、Unicode 和 Auto。CharSet.Auto 在 Windows NT 平台上使用 Unicode，在基于 Windows 9x 的系统上使用 ANSI。 |
| SetLastError | 如果非托管函数使用 Windows API SetLastError 设置错误，则可以将 SetLastError 字段设置为 true。这样，之后即可通过调用 Marshal.GetLastWin32Error() 读取错误号。 |

为了使 CreateHardLink() 方法在 .NET 环境中更易于使用，应遵循以下准则：

- 创建名为 NativeMethods 的内部类，以封装平台调用方法调用。
- 创建一个公共类，以向 .NET 应用程序提供本机方法功能。
- 使用安全特性标记所需的安全性。

在示例代码中，类 FileUtility 中的公共方法 CreateHardLink() 是 .NET 应用程序可使用的方法。与本机 Windows API 方法 CreateHardLink() 相比，此方法的文件名参数顺序相反。第一个参数是现有文件的名称，第二个参数是新文件的名称。这与 Framework 中的其他类类似；例如，File.Copy()。由于用于传递新文件名安全特性的第三个参数在此实现中未使用，因此公共方法只有两个参数。返回类型也已更改。不是通过返回值 false 来返回错误，而是引发异常。在发生错误时，非托管方法 CreateHardLink() 使用非托管 API SetLastError() 设置错误号。要从 .NET 读取此值，[DllImport] 字段 SetLastError 设置为 true。在托管方法 CreateHardLink() 中，通过调用 Marshal.GetLastWin32Error() 读取错误号。要从该数字创建错误消息，将使用命名空间 System.ComponentModel 中的 Win32Exception 类。该类接受构造函数中的错误号，并返回本地化的错误消息。在发生错误时，将引发类型为 IOException 的异常，该异常具有类型为 Win32Exception 的内部异常。公共方法 CreateHardLink() 应用了 FileIOPermission 特性，以检查调用方是否具有所需权限。有关 .NET 安全性的更多信息，请参阅第 21 章“安全性。”

```
using System;
using System.ComponentModel;
using System.IO;
using System.Runtime.InteropServices;
using System.Security;
using System.Security.Permissions;
```

