

![](img/9fdff676649c44eb6299d9627f96c2c3_696_0.png)

## 图 23-7

COM 组件提供两个接口，以便你可以查看 QueryInterface 如何从 .NET 映射，并且仅提供三个简单方法，以便你可以查看交互是如何进行的。在类视图中，选择接口 IWelcome 并添加方法 Greeting（参见图 23-8），包含以下参数：

```
HRESULT Greeting(in BSTR name, [out, retval] BSTR* message);
```

![](img/9fdff676649c44eb6299d9627f96c2c3_696_1.png)

## 图 23-8

IDL 文件 COMServer.idl 定义了 COM 的接口。从文件 COMServer.idl 生成的向导代码应与以下代码类似。唯一标识符（uids）将有所不同。接口 IWelcome 定义了 Greeting 方法。关键字 interface 前的方括号为接口定义了一些属性。uuid 定义接口 ID，dual 标记接口类型（代码文件 COMServer/COMServer.idl）：

```
[
    object,
    uuid(A705C6E6-BF95-411F-B2FA-53D1911C5C5C),
    dual,
    nonextensible,
    pointer_default(unique)
]
interface IWelcome : IDispatch{
    [id(1)] HRESULT Greeting([in] BSTR name, [out,retval] BSTR* message);
};
```

IDL 文件还定义了类型库的内容，即实现接口 IWelcome 的 COM 对象（coclass）：

```
[
    uuid(BFCA0342-FAF3-4481-9D11-B3C613A7F5C6),
    version(1.0),
]
library COMServerLib
{
    importlib("stdole2.tlb");
    [
        uuid(9015EDE5-D106-4005-9998-D44849BEFA3D)
    ]
    coclass COMdemo
    {
        [default] interface IWelcome;
    };
};
```

> 注意 使用自定义属性，可以更改由 .NET 包装类生成的类和接口的名称。只需添加标识符为 0F21F359-ABB4-41E8-9A78-36D110EBED2F9 的 custom 属性，以及它在 .NET 中应显示的名称。

将具有相同标识符和名称 Wrox.ProCSharp.Interop.Server.IWelcome 的自定义属性添加到 IWelcome 接口的头部区域。为 coclass COMdemo 添加具有相应名称的相同属性：

```
[
    object,
    uuid(1E1E5898-4DAB-4184-92E2-B8DBF9341AFD),
    dual,
    nonextensible,
    pointer_default(unique),
    custom(0F21F359-ABB4-41E8-9A78-36D110EBED2F9,
    "Wrox.ProCSharp.Interop.Server.IWelcome")
]
interface IWelcome : IDispatch{
    [id(1)] HRESULT Greeting([in] BSTR name, [out,retval] BSTR* message);
};
```

```
[
    uuid(8C123EAB-F567-421F-ACBE-E11F89909160),
    version(1.0),
]
library COMServerLib
{
    importlib("stdole2.tlb");
    [
        uuid(ACB04E72-E0D8-4DA4-91D3-34A5D855D484),
        custom(021F359A-ABB4-41e8-9A78-36D110B5D2F9,
        "Wrox.ProCSharp.Interop.Server.COMDemo")
    ]
    coclass COMdemo
    {
        [default] interface IWelcome;
    };
};
```

现在向文件 COMServer.idl 添加第二个接口。可以将 IWelcome 接口的头部区域复制到新 IMath 接口的头部区域，但请务必更改由 uuid 关键字定义的唯一标识符。可以使用 guidgen 实用工具生成此类 ID。接口 IMath 提供方法 Add 和 Sub：

```
// IMath
[
    object,
    uuid(2158751B-896E-461D-9012-EF1680BE0628),
    dual,
    nonextensible,
    pointer_default(unique),
    custom(021F359A-ABB4-41e8-9A78-36D110B5D2F9,
    "Wrox.ProCSharp.Interop.Server.IMath")
]
interface IMath: IDispatch
{
    [id(1)] HRESULT Add([in] LONG val1, [in] LONG val2,
        [out, retval] LONG* result);
    [id(2)] HRESULT Sub([in] LONG val1, [in] LONG val2,
        [out, retval] LONG* result);
};
```

还必须更改 coclass COMdemo，使其同时实现接口 IWelcome 和 IMath。IWelcome 接口是默认接口：

```
importlib("stdole2.tlb");
[
    uuid(ACB04E72-E0D8-4DA4-91D3-34A5D855D484),
    helpstring("COM Demo Class"),
    custom(021F359A-ABB4-41e8-9A78-36D110B5D2F9,
    "Wrox.ProCSharp.Interop.Server.COMDemo")
]
coclass COMdemo
{
    [default] interface IWelcome;
    interface IMath;
};
```

现在，可以将注意力从 IDL 文件转向 C++ 代码。在文件 COMdemo.h 中是 COM 对象的类定义。类 CComDemo 使用多重继承从模板类 CComObjectRootEx、CComCoClass 和 IDispatchImpl 派生。CComObjectRootEx 类提供 IUnknown 接口功能的实现，例如 AddRef 和 Release 方法的实现。CComCoClass 类创建一个工厂，用于实例化模板参数的对象，这里即为 CComDemo。IDispatchImpl 类提供 IDispatch 接口方法的实现。

使用 BEGIN_COM_MAP 和 END_COM_MAP 宏包围的映射，可定义 COM 类实现的所有 COM 接口。此映射由 QueryInterface 方法的实现使用（代码文件 COMServer/COMDemo.cpp）：

```
class ATL_NO_VTABLE CComDemo:
public CComObjectRootEx<CComSingleThreadModel>,
public CComCoClass<CComDemo, &CLSID_CComDemo>,
public IDispatchImpl<IWelcome, &IID_IWelcome, &LIBID_COMServerLib,
/*wMajor =*/ 1, /*wMinor =*/ 0>
{
public:
CComDemo()
{
}
DECLARE_REGISTRY_RESOURCEID(IDR_COMDEMO)
BEGIN_COM_MAP(CComDemo)
COM_INTERFACE_ENTRY(IWelcome)
COM_INTERFACE_ENTRY2(IDispatch, IWelcome)
END_COM_MAP()
DECLARE_PROTECT_FINAL_CONSTRUCT()
HRESULT FinalConstruct()
{
return S_OK;
}
void FinalRelease()
{
}
public:
STDMETHOD(Greeting)(BSTR name, BSTR* message);
};
OBJECT_ENTRY_AUTO(__uuidof(CComDemo), CComDemo)
```

使用此类定义，还必须添加第二个接口 IMath，以及由 IMath 接口定义的方法：

```
class ATL_NO_VTABLE CComDemo:
public CComObjectRootEx<CComSingleThreadModel>,
public CComCoClass<CComDemo, &CLSID_CComDemo>,
public IDispatchImpl<IWelcome, &IID_IWelcome, &LIBID_COMServerLib,
/*wMajor =*/ 1, /*wMinor =*/ 0>
public IDispatchImpl<IMath, &IID_IMath, &LIBID_COMServerLib, 1, 0>
{
public:
CComDemo()
{
}
DECLARE_REGISTRY_RESOURCEID(IDR_COMDEMO)
BEGIN_COM_MAP(CComDemo)
    COM_INTERFACE_ENTRY(IWelcome)
    COM_INTERFACE_ENTRY(IDispatch)
    COM_INTERFACE_ENTRY2(IDispatch, IWelcome)
END_COM_MAP()

DECLARE_PROTECT_FINAL_CONSTRUCT()

HRESULT FinalConstruct()
{
    return S_OK;
}

void FinalRelease()
{
}

public:
    STDMETHOD(Greeting)(BSTR name, BSTR* message);
    STDMETHOD(Add)(long val1, long val2, long* result);
    STDMETHOD(Sub)(long val1, long val2, long* result);
};

OBJECT_ENTRY_AUTO(__uuidof(CComDemo), CComDemo)
```

现在可以使用以下代码在文件 COMDemo.cpp 中实现三个方法。CComBSTR 是一个 ATL 类，可简化 BSTR 的处理。在 Greeting 方法中，仅返回一条欢迎消息，该消息将第一个参数中传递的名称添加到返回的消息中。Add 方法仅对两个值执行简单的加法，Sub 方法执行减法并返回结果（代码文件 COMServer/COMDemo.cpp）：

```
STDMETHODIMP CComDemo::Greeting(BSTR name, BSTR* message)
{
    CComBSTR tmp(L"Welcome, ");
    tmp.Append(name);
    *message = tmp;
    return S_OK;
}

STDMETHODIMP CComDemo::Add(long val1, long val2, long* result)
{
    *result = val1 + val2;
    return S_OK;
}

STDMETHODIMP CComDemo::Sub(long val1, long val2, long* result)
{
    *result = val1 - val2;
    return S_OK;
}
```

现在可以生成该组件。生成过程还会在注册表中配置该组件。

## 创建运行时可调用包装器

若要在 .NET 中使用 COM 组件，必须创建运行时可调用包装器 (RCW)。使用 RCW 时，.NET 客户端看到的是 .NET 对象而非 COM 组件；无需处理 COM 特性，因为这是由包装器完成的。RCW 会隐藏 IUnknown 和 IDispatch 接口（参见图 23-9），并自行处理 COM 对象的引用计数。

![](img/9fdff676649c44eb6299d9627f96c2c3_701_0.png)

## 图 23-9

可以使用命令行实用工具 tlbimp 或使用 Visual Studio 创建 RCW。启动命令：

```
tlbimp COMServer.dll /out:Interop.COMServer.dll
```

这将创建文件 Interop.COMServer.dll，其中包含带有包装类的 .NET 程序集。在此生成的程序集中，可以找到带有类 CCWDemoClass 和接口 ICOMDemo、IMath、IWelcome 的命名空间 COMWrapper。命名空间的名称可以通过 tlbimp 实用工具的选项进行更改。选项 /namespace 允许指定不同的命名空间，而使用 /assemblyversion 可以定义程序集的版本号。

> 注意 此命令行实用工具的另一个重要选项是 /keyfile，用于为生成的程序集分配强名称。强名称在第 19 章“程序集”中讨论。

也可以使用 Visual Studio 创建 RCW。要创建简单示例应用程序，请创建 C# 控制台项目。在解决方案资源管理器中，通过在“添加引用”对话框中选择 COM 选项卡，向 COM 服务器添加引用，并向下滚动到条目 COMServerLib。此处列出了在注册表中配置的所有 COM 对象。从列表中选择 COM 组件会创建 RCW 类。使用 Visual Studio 2012 时，可以通过将属性 Embed Interop Types 设置为 true（默认值）在项目的主程序集中创建此包装类。将其设置为 false 会创建单独的 interop 程序集，该程序集需要随应用程序一起部署。

## 使用 RCW

创建包装类后，可以编写应用程序代码来实例化和访问该组件。由于 C++ 文件中的自定义属性，RCW 类生成的命名空间是 Wrox.ProCSharp.COMInterop.Server。将此命名空间以及命名空间 System.Runtime.InteropServices 添加到声明中。将使用来自命名空间 System.Runtime.InteropServices 的 Marshal 类来释放 COM 对象（代码文件 DotnetClient/Program.cs）：

```
using System;
using System.Runtime.InteropServices;
using Wrox.ProCSharp.Interop.Server;
```

