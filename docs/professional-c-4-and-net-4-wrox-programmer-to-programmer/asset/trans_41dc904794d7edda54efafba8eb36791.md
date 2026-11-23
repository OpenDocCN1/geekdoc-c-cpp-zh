

## Events

.NET 提供了一种回调机制，使用 C# 关键字 event 和 delegate（参见第 8 章“Delegates, Lambdas, and Events”）。

图 26-6 显示了 COM 事件处理架构。在 COM 事件中，组件必须实现接口 IConnectionPointContainer 以及一个或多个实现接口 IConnectionPoint 的连接点对象（CPO）。组件还定义了一个出站接口——图 26-6 中的 ICompletedEvents——由 CPO 调用。客户端必须在接收器对象中实现此出站接口，该接收器对象本身也是一个 COM 对象。在运行时，客户端向服务器查询接口 IConnectionPointContainer。借助此接口，客户端使用方法 FindConnectionPoint() 请求一个 CPO，以获取返回的 IConnectionPoint 指针。客户端使用此接口指针调用 Advise() 方法，将指向接收器对象的指针传递给服务器。反过来，组件可以调用客户端接收器对象内部的方法。

![](img/70ec1e507fa16a933b9a183760a019c9_762_0.png)

本章后面将介绍如何将 .NET 事件和 COM 事件进行映射，以便 COM 事件可以由 .NET 客户端处理，反之亦然。

## Marshaling

从 .NET 传递到 COM 组件以及反之的数据必须转换为相应的表示形式。这种机制也称为封送处理。这里发生的情况取决于所传递数据的数据类型。您需要区分可直接封送（blittable）和不可直接封送（nonblittable）数据类型。

可直接封送的数据类型在 .NET 和 COM 中具有相同的表示形式，无需转换。诸如 byte、short、int、long 等简单数据类型，以及仅包含这些简单数据类型的类和数组都属于可直接封送的数据类型。数组必须是一维的才能是可直接封送的。

不可直接封送的数据类型需要转换。下表列出了一些不可直接封送的 COM 数据类型及其相关的 .NET 数据类型。由于需要转换，不可直接封送类型的开销更高。

| COM 数据类型 | .NET 数据类型 |
| :--- | :--- |
| SAFEARRAY | Array |
| VARIANT | Object |
| BSTR | String |
| IUnknown*, IDispatch* | Object |

## 从 .NET 客户端使用 COM 组件

要了解 .NET 应用程序如何使用 COM 组件，您首先需要创建一个 COM 组件。使用 C# 或 Visual Basic 2010 无法创建 COM 组件；您需要 Visual Basic 6.0 或 C++（或任何其他支持 COM 的语言）。本章将使用 Active Template Library (ATL) 和 Visual Studio 2010 中的 C++。

这里我们将开始创建一个简单的 COM 组件，并通过运行时可调用包装器（RCW）使用它。我们还将使用新的 C# 4 动态语言扩展来使用该组件。将讨论线程问题，最后将 COM 连接点映射到 .NET 事件。

> 关于使用 Visual Basic 9.0 和 C# 生成 COM 组件的简短说明：使用 Visual Basic 10.0 和 C# 可以通过使用作为真正 COM 组件的包装器来生成可用作 COM 对象的 .NET 组件。将一个从 COM 组件包装而来的 .NET 组件由 .NET 客户端通过 COM 互操作使用是没有意义的。由于这不是一本 COM 书籍，它不讨论代码的所有方面，而仅讨论构建示例所需的内容。

## 创建 COM 组件

若要使用 ATL 和 C++ 创建 COM 组件，请创建一个新的 ATL 项目。在选择“文件”>“新建项目”时，可以在 Visual C++ 项目组中找到 ATL 项目向导。将名称设置为 COMServer。在应用程序设置中，选择动态链接库，然后单击完成。

> 因为生成步骤会在注册表中注册 COM 组件，这需要管理员权限，因此应以提升模式启动 Visual Studio 以编写 ATL COM 对象。

ATL 项目向导仅创建服务器的基础。仍需要一个 COM 对象。在解决方案资源管理器中添加一个类，并选择 ATL 简单对象。在启动的对话框中，在短名称字段中输入 COMDemo。其他字段将自动填充，但将接口名称更改为 Welcome，将 ProgID 更改为 COMServer.COMDemo（参见图 26-7）。单击完成以创建类和接口的桩代码。

COM 组件提供两个接口，以便您可以看到如何从 .NET 映射 QueryInterface()，并且只有三个简单的方法，以便您可以查看交互是如何进行的。在类视图中，选择接口 Welcome 并添加方法 Greeting()（参见图 26-8），参数如下：

![](img/70ec1e507fa16a933b9a183760a019c9_763_0.png)

图 26-7

```
HRESULT Greeting([in] BSTR name, [out, retval] BSTR* message);
```

![](img/70ec1e507fa16a933b9a183760a019c9_764_0.png)

IDL 文件 COMServer.idl 定义了 COM 的接口。从文件 COMServer.idl 生成的向导代码应类似于以下代码。唯一标识符（UUID）将有所不同。接口 IWelcome 定义了 Greeting() 方法。关键字 interface 前的方括号为接口定义了一些属性。uuid 定义接口 ID，dual 标记接口类型：

```
[
    object,
    uuid(E1B5E998-4DAB-4184-92E2-BBD8F99341AFD),
    dual,
    nonextensible,
    pointer_default(unique)
]
interface IWelcome : IDispatch{
    [id(1)] HRESULT Greeting([in] BSTR name, [out,retval] BSTR* message);
};
```

代码片段 COMServer/COMServer.idl

IDL 文件还定义了类型库的内容，即实现接口 IWelcome 的 COM 对象（coclass）：

```
[
    uuid(8C123EAE-F567-421F-ACBE-E1F89909160),
    version(1.0),
]
library COMServerLib
{
    importlib("stdole2.tlb");
    [
        uuid(A3C04872-E80E-4DA4-91D3-34A5DB55D4B4)
    ]
    coclass COMDemo
    {
        [default] interface IWelcome;
    };
};
```

使用自定义属性，可以更改 .NET 包装器类生成的类和接口的名称。您只需添加带有标识符 0F21F359-AB84-41e8-9A78-36D110E6D2F9 的 custom 属性，以及它在 .NET 中应显示的名称。

将带有相同标识符和名称 Wrox.ProCSharp.Interop.Server.TWelcome 的 custom 属性添加到 IWelcome 接口的头部节。将带有相应名称的相同属性添加到 coclass COMDemo：

```
[
    object,
    uuid(E81B5998-4DAB-4184-9E2E-B8DBF9341AFD),
    dual,
    nonextensible,
    helpstring("IWelcome Interface"),
    pointer_default(unique),
    custom(0F21F359-AB84-41e8-9A78-36D110E6D2F9,
    "Wrox.ProCSharp.Interop.Server.TWelcome")
]
interface IWelcome : IDispatch
{
    [id(1)] HRESULT Greeting([in] BSTR name, [out,retval] BSTR* message);
};
```

```
[
    uuid(8C123EAE-F567-421F-ACBE-E1F89909160),
    version(1.0),
]
library COMServerLib
{
    importlib("stdole2.tlb");
    [
        uuid(AC004B72-E808-4D4A-91D3-34A5D855D484),
        helpstring("COMDemo Class"),
        custom(0F21F359-AB84-41e8-9A78-36D110E6D2F9,
        "Wrox.ProCSharp.Interop.Server.COMDemo")
    ]
    coclass COMDemo
    {
        [default] interface IWelcome;
    };
};
```

现在向文件 COMServer.idl 添加第二个接口。您可以将 IWelcome 接口的头部节复制到新 IMath 接口的头部节，但请务必更改用 uuid 关键字定义的唯一标识符。您可以使用 guidgen 实用工具生成此类 ID。接口 IMath 提供了 Add() 和 Sub() 方法：

```
// IMath
[
    object,
    uuid(2158751B-9E6E-461D-9012-EF1680BE0628),
    dual,
    nonextensible,
    helpstring("IMath Interface"),
    pointer_default(unique),
    custom(0F21F359-AB84-41e8-9A78-36D110E6D2F9,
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

coclass COMClassDemo 也必须更改，以便它同时实现接口 IWelcome 和 IMath。IWelcome 接口是默认接口：

```
importlib("stdole2.tlb");
[
uuid(AC0B4E72-E808-4DA4-91D3-34A5DB55D484),
helpstring("COMClass Class"),
version(1.0),
custom(0F21F359-AB84-41E4-89A8-736D110E6D2F9,
"Wrox.ProCSharp.Interop.Server.COMClassDemo")
]
coclass COMClassDemo
{
[default] interface IWelcome;
interface IMath;
};
```

现在，您可以将注意力从 IDL 文件转移到 C++ 代码。在文件 COMClassDemo.h 中，可以找到 COM 对象的类定义。类 COMClassDemo 使用多重继承从模板类 CComObjectRootEx、CComCoClass 和 IDispatchImpl 派生。CComObjectRootEx 类提供 IUnknown 接口功能的实现，例如 AddRef() 和 Release() 方法的实现。CComCoClass 类创建一个工厂，用于实例化模板参数（此处为 COMClassDemo）的对象。IDispatchImpl 提供 IDispatch 接口方法的实现。

使用由 BEGIN_COM_MAP 和 END_COM_MAP 包围的宏，将创建一个映射来定义 COM 类实现的所有 COM 接口。此映射由 QueryInterface 方法的实现使用。

```
class ATL_NO_VTABLE COMClassDemo:
public CComObjectRootEx<CComSingleThreadModel>,
public CComCoClass<COMClassDemo, &CLSID_COMClassDemo>,
public IDispatchImpl<IWelcome, &IID_IWelcome, &LIBID_COMServerLib,
/*wMajor = 1, wMinor = 0>,
{
public:
COMClassDemo()
{
}
DECLARE_REGISTRY_RESOURCEID(IDR_COMCLASSDEMO)
BEGIN_COM_MAP(COMClassDemo)
COM_INTERFACE_ENTRY(IWelcome)
COM_INTERFACE_ENTRY(IDispatch)
END_COM_MAP()
DECLARE_PROTECT_FINAL_CONSTRUCT()
HRESULT FinalConstruct()
{
return S_OK;
}
void FinalRelease()
{
```

