

## 创建客户端

是时候创建 SOAP 客户端了。首先创建一个名为 SOAPTest 的基于对话框的 MFC 应用程序。向窗体添加一个 Test 推按钮和三个编辑控件（有关详细信息，请参阅源 CD 上的 IDD_SOAPTEST_DIALOG）。为 Test 推按钮创建事件处理程序。通过右键单击关联控件并从上下文菜单中选择“添加变量”，为每个编辑控件创建控件变量（m_Value1、m_Value2 和 m_Answer）。基本结构所需的就是这些。

由于这是一个 SOAP 应用程序，您需要向代码中添加 SOAP 和 XML 支持。SOAP 库依赖于 XML 库来进行解析和其他需求。[清单 11-6] 显示了您需要添加的代码。请注意，#import 语句必须出现在单行上，即使书中的 MSSOAP1.DLL 条目跨多行。否则，编译期间会出现多个错误。您还需要将 MSSOAP1.DLL 的位置更改为与您的设置相匹配。

```
Listing 11-6

// Add XML support to the application.
#import "msxml3.dll"
using namespace MSXML2;

// Add SOAP support to the application.
#import "D:\\Program Files\\Common Files\\MSSoap\\Binaries\\msoap1.dll"
exclude("IStream", "ISequentialStream", "_LARGE_INTEGER",
_ULARGE_INTEGER, "_tagSTATSTG", "_FILETIME")
using namespace MSSOAPLib;
```

现在是时候向 Test 推按钮添加一些代码了。[清单 11-7] 显示了我们在此示例中将使用的代码。

```
Listing 11-7

void CSOAPTestDlg::OnBnClickedTest()
{
    CString    Value1;    // Input value 1
    CString    Value2;    // Input value 2
    CString    Result;    // Answer
    VARIANTARG Values[2]; // Input parameters
    VARIANT    Answer;    // Output (return) value.
    HRESULT    hr;        // Result of operations
    ISOAPClientPtr MyClient; // Pointer to client interface.
    LPOLESTR   Function;  // Name of the method to retrieve.
    DISPID     dispid;    // Dispatch ID of DoAdd() method.
    DISPARAMS DispParm;  // Dispatch call parameter structure.
    EXCEPINFO*    Except;   // Exception information.
    UINT          PErr;     // Number of dispatch argument errors.

    // Initialize the COM environment.
    CoInitialize(NULL);

    //
    // Initialize the Value1 parameter.
    VariantInit(&Values[0]);
    Values[0].vt = VT_BSTR;
    m_Value1.GetWindowText(Value1);
    Values[0].bstrVal = Value1.AllocSysString();
    VariantChangeType(&Values[0], &Values[0], 0, VT_R8);

    //
    // Initialize the Value2 parameter.
    VariantInit(&Values[1]);
    Values[1].vt = VT_BSTR;
    m_Value2.GetWindowText(Value2);
    Values[1].bstrVal = Value2.AllocSysString();
    VariantChangeType(&Values[1], &Values[1], 0, VT_R8);

    //
    // Initialize the Answer (result).
    VariantInit(&Answer);

    //
    // Create the SOAP component.
    hr = MyClient.CreateInstance(__uuidof(SoapClient));
    if (FAILED(hr))
    {
        AfxMessageBox("Failed to create SOAP component.");
        CoUninitialize();
        return;
    }

    //
    // Initialize the connection.
    hr = MyClient->msoapinit(
        "http://winserver/soapexamples/SimpleSOAP/SOAPMath.WSDL",
        "SOAPMath",
        "DoMathSoapPort",
        ""
    );
    if (FAILED(hr))
    {
        AfxMessageBox("Failed to create SOAP connection.");
        MyClient->Release();
        CoUninitialize();
        return;
    }

    // Get the dispatch ID of the DoAdd() method.
    USES_CONVERSION;
    Function = OLESTR("DoAdd");
    hr = MyClient->GetIDsOfNames(IID_NULL,
    &Function,
    1,
    LOCALE_SYSTEM_DEFAULT,
    &dispid);

    if (FAILED(hr))
    {
        AfxMessageBox("Failed to obtain DoAdd dispatch ID.");
        MyClient->Release();
        CoUninitialize();
        return;
    }

    // Initialize Dispatch Parameters structure.
    Except = NULL;
    PErr = 0;
    DispParm.cArgs = 2;
    DispParm.cNamedArgs = 0;
    DispParm.rgdispidNamedArgs = NULL;
    DispParm.rgvarg = Values;

    // Perform the math.
    hr = MyClient->Invoke(dispid,
    IID_NULL,
    LOCALE_SYSTEM_DEFAULT,
    DISPATCH_METHOD,
    &DispParm,
    &Answer,
    Except,
    &PErr);

    if (FAILED(hr))
    {
        AfxMessageBox("Method call to DoAdd() Failed.");
    }
    else
    {
        // Convert the result and display it on screen.
        VariantChangeType(&Answer, &Answer, 0, VT_BSTR);
        Result = Answer.bstrVal;
        m_Answer.SetWindowText(Result);
    }

    // Clean up the variants.
    VariantClear(&Values[0]);
    VariantClear(&Values[1]);
    VariantClear(&Answer);

    // Uninitialize the COM environment.
    MyClient.Release();
    CoUninitialize();
}
```

示例代码首先初始化用于保存两个输入参数和单个输出参数的变体结构。初始化所有值（包括输出值）至关重要。请注意，示例不检查数字输入，因为编辑控件设置为仅接受数字输入。

下一步是创建 SOAP 客户端并对其进行初始化。初始化过程要求您创建与先前定义的 WSDL 文件的连接。您需要的第一个信息是 WSDL 文件的 URL。如果在本地测试组件而不是在双机设置上进行测试，请使用 localhost。第二个和第三个参数值来自 WSDL 文件，如下所示：

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_320_0.png)

请注意 WSDL 文件末尾出现的高亮值。您必须包含服务名称和端口名称，如插图所示。服务名称和端口名称提供对要访问的组件的绑定。此时，您可以访问 WSDL 文件为指定服务和端口包含的任何方法。这是一个重要的考虑因素，因为一些开发人员会陷入更新组件但不更新关联 WSDL 文件的陷阱。结果是您将看不到组件包含的任何新方法。

使用方法就像使用计算机上的任何其他组件一样。示例代码获取 **DoAdd()** 方法的调度 ID。接下来，它创建调度参数列表并调用 **DoAdd()** 方法。

成功调用后，代码将返回值转换为 BSTR。代码将此值放入 CString 中，并使用它将答案显示在屏幕上。

请注意调用后进行的所有清理工作。代码后未进行清理会导致内存泄漏。它还会对远程组件产生奇怪的影响。您会发现，在 IIS 决定释放组件之前，无法覆盖它。简而言之，即使在开发早期阶段，也需要执行清理操作。

## 第四部分：Visual C++ .NET 和 Microsoft.NET

### 目标

- 了解托管环境与以前版本的 Visual C++ 有何不同
- 了解 C++ 与 C# 之间的差异
- 了解如何将现有代码转换为 .NET
- 创建从托管环境调用 Win32 API 的应用程序
- 创建托管 SOAP 应用程序和托管组件
- 发现特性编程、内置和自定义特性以及反射
- 了解如何处理程序集元数据
- 创建从命令行获取信息的应用程序
- 使用委托并创建演示其用途的应用程序

### 章节列表

- 第 12 章：使用 .NET 架构
- 第 13 章：特性和 Visual C++ 编程
- 第 14 章：在托管代码环境中工作

## 第 12 章：使用 .NET 架构

.NET 架构是开发人员新 .NET 编程环境的核心部分。它包括 .NET Framework、编程语言以及 Visual Studio .NET 包的其他部分。此外，该架构还包括以公共语言运行时 (CLR)、全局程序集缓存 (GAC) 和其他功能形式的操作系统增强功能。未来的增强功能可能包括 .NET 服务器推出时的新操作系统支持，以及诸如 ODBC .NET 之类的附加组件（这些组件不会随 Visual Studio .NET 一起提供）。简而言之，.NET 架构代表了一种创建和使用应用程序的新方式。

本书中我们已经查看了几个托管代码示例。您应该知道，托管代码与非托管代码外观不同，并且在许多情况下可以节省编码时间。但是，我们直到这一点才真正讨论过差异，因此您可能不明白为什么 .NET 代表了编码某些类型应用程序的更好方式。本章将帮助您更好地了解 .NET 架构。我们将从 Visual C++ 开发人员的角度讨论 .NET，您将了解为什么在某些情况下 .NET 实际上是必需的。

### .NET 概述

Microsoft 的营销部门令人叹为观止——这正是 Microsoft 目前所处地位的原因。然而，许多开发人员有理由抱怨，正是这个营销团队制作了大量信息相互冲突的文档。.NET 不必成为谜团。对于大多数 Visual C++ 开发人员来说，.NET 是三个元素的组合：

- .NET Framework
- 特性编程
- 使用中间语言 (IL)

在本书中，您已经看到了其他 .NET（托管）应用程序示例，但让我们再看一个示例。清单 12-1 显示了使用托管 C++ 应用程序项目创建的典型 .NET 应用程序。您可以在源代码 CD 的 \Chapter 12\Simple 文件夹中找到此应用程序。

> **注意**
> CD 上的示例代码包含清单中没有的几个添加内容。例如，如果您希望在有人打开应用程序属性对话框时显示“版本”选项卡，则仍需要包含版本资源。同样，您需要定义程序集信息，以便有人使用反汇编器查看代码时可以找到所需的版权和联系信息。资源对于托管应用程序和非托管应用程序一样是必需的——向导不会自动添加它们。

### 清单 12-1

```
#include "stdafx.h"

// Import the required DLLs.
#using <mscorlib.dll>
#using <system.dll>
#using <System.Windows.Forms.DLL>
```

