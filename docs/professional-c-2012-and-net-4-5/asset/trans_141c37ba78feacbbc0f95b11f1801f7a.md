

namespace Wrox.ProCSharp.Interop.Client
{
    class Program
    {
        [STAThread]
        static void Main()
{
```

现在，COM 组件可以像 .NET 类一样使用。obj 是 COMDemo 类型的变量。COMDemo 是一个 .NET 接口，提供 IWelcome 和 IMath 接口的方法。但是，也可以转换为特定接口，例如 IWelcome。使用声明为 IWelcome 类型的变量，可以调用 Greeting 方法：

```
var obj = new COMDemo();
IWelcome welcome = obj;
Console.WriteLine(welcome.Greeting("Stephanie"));
```

> NOTE 虽然 COMDemo 是一个接口，但你可以实例化 COMDemo 类型的新对象。与普通接口不同，你可以对包装的 COM 接口执行此操作。

如果对象提供多个接口（如本例所示），可以声明另一个接口的变量，并通过使用转换运算符进行简单赋值，包装类会与 COM 对象执行 QueryInterface 以返回第二个接口指针。使用 IMath 变量，可以调用 IMath 接口的方法：

```
IMath math;
math = (IMath)welcome;
int x = math.Add(4, 5);
Console.WriteLine(x);
```

如果在垃圾回收器清理对象之前释放 COM 对象，静态方法 Marshal.ReleaseComObject() 会调用组件的 Release 方法，以便组件可以销毁自身并释放内存：

```
}
    Marshal.ReleaseComObject(math);
}
}
```

> NOTE 如前所述，当引用计数为 0 时，COM 对象会被释放。Marshal.ReleaseComObject 通过调用 Release 方法将引用计数减 1。因为 RCW 只调用一次 AddRef 来递增引用计数，所以无论你保留多少个对 RCW 的引用，单次调用 Marshal.ReleaseComObject 就足以释放该对象。

使用 Marshal.ReleaseComObject() 释放 COM 对象后，不得再使用任何引用该对象的变量。在示例中，COM 对象是通过变量 welcome 释放的。引用同一对象的变量 welcome 在释放对象后不能再使用。否则，你将获得 InvalidComObjectException 类型的异常。

> NOTE 在不再需要 COM 对象时释放它们至关重要。COM 对象使用本机内存堆，而 .NET 对象使用托管内存堆。垃圾回收器仅处理托管内存。

可以看出，使用运行时可调用包装器，COM 组件可以像 .NET 对象一样使用。

## 使用动态语言扩展使用 COM 服务器

自第 4 版起，C# 包含用于从 C# 使用动态语言的扩展。这也是使用提供 IDispatch 接口的 COM 服务器的一个优势。如前面“调度接口”部分所述，该接口在运行时通过 GetIDsOfNames 和 Invoke 方法解析。借助 dynamic 关键字和幕后使用的 COM 绑定器，可以在不创建 RCW 对象的情况下调用 COM 组件。

声明 dynamic 类型的变量并向其分配 COM 对象会使用 COM 绑定器，你可以按所示调用默认接口的方法。你可以通过使用 Type.GetTypeFromProgID 获取 Type 对象，并使用 Activator.CreateInstance 方法实例化 COM 对象，从而在不使用 RCW 的情况下创建 COM 对象的实例。使用 dynamic 关键字时无法获得 IntelliSense，但可以使用 COM 中非常常见的可选参数（代码文件 DynamicDotnetClient/Program.cs）：

```
using System;
namespace Wrox.ProCSharp.Interop
{
    class Program
    {
        static void Main()
        {
            Type t = Type.GetTypeFromProgID("COMServer.COMDemo");
            dynamic o = Activator.CreateInstance(t);
            Console.WriteLine(o.Greeting("Angela"));
        }
    }
}
```

> NOTE C# 的动态语言扩展在第 12 章中解释。

## 线程问题

如前面本章所述，COM 组件会根据其实现是否为线程安全，标记其应驻留的公寓（STA 或 MTA）。但是，线程必须加入一个公寓。线程应加入哪个公寓可以通过 [STAThread] 和 [MTAThread] 特性来定义，这些特性可以应用于应用程序的 Main 方法。特性 [STAThread] 表示线程加入 STA，而特性 [MTAThread] 表示线程加入 MTA。如果未应用任何特性，则默认加入 MTA。

还可以通过 Thread 类的 ApartmentState 属性以编程方式设置公寓状态。ApartmentState 属性允许你设置 ApartmentState 枚举的值。ApartmentState 的可能值为 STA 和 MTA（如果未设置，则为 Unknown）。请注意，线程的公寓状态只能设置一次。如果第二次设置，则第二次设置将被忽略。

> NOTE 如果线程选择的公寓与组件支持的公寓不同，会发生什么情况？COM 运行时会自动为 COM 组件创建正确的公寓，但在调用组件方法时跨越公寓边界会导致性能下降。

## 添加连接点

要了解如何在 .NET 应用程序中处理 COM 事件，必须扩展 COM 组件。首先，你需要在接口定义文件 COMDemo.idl 中添加另一个接口。接口 _ICompletedEvents 由客户端（即 .NET 应用程序）实现，并由组件调用。在本示例中，当计算就绪时，组件会调用 Completed 方法。此类接口也称为出站接口。出站接口必须是调度接口或自定义接口。所有客户端都支持调度接口。ID 为 0F21F359-A884-4E84-97A8-36D110E5D2D9 的自定义特性定义了在 RCW 中将创建的接口名称。出站接口还必须写入组件支持的接口中（在 coclass 部分内），并标记为源接口（代码文件 COMDemoServer/COMDemoServer.idl）：

```
library COMDemoServerLib
{
 importlib("stdole2.tlb");
 [
 uuid(5CF1029-0961-4FC5-8BB4-7559A3AB6F48),
 helpstring("_ICompletedEvents Interface"),
 custom(0F21F359-A884-4E84-97A8-36D110E5D2D9,
 "Wrox.ProCSharp.Interop.Server.COMCompletedEvents"),
 ]
 dispinterface _ICompletedEvents
 {
 properties:
 methods:
 [id(1)] void Completed(void);
 };
 [
 uuid(4D8D61F7-EB09-4D84-9193-34A5B85D5D84),
 helpstring("COMDemo Class"),
 custom(0F21F359-A884-4E84-97A8-36D110E5D2D9,
 "Wrox.ProCSharp.COMInterop.Server.COMDemo")
 ]
 coclass COMDemo
 {
 [default] interface IWelcome;
 interface IMath;
 [default, source] dispinterface _ICompletedEvents;
 };
}
```

你可以使用向导创建将事件触发回客户端的实现。打开类视图，选择类 COMDemo，打开上下文菜单，然后选择“添加 ➤ 添加连接点...”以启动实现连接点向导（参见图 23-10）。选择源接口 _ICompletedEvents 以通过连接点进行实现。

![](img/9fdff676649c44eb6299d9627f96c2c3_705_0.png)

**图 23-10**

向导创建代理类 CProxy_ICompletedEvents 以将事件触发到客户端，并更改了类 CComDemo。该类现在继承自 IConnectionPointContainerImpl 和代理类。接口 IConnectionPointContainer 已添加到接口映射中，并且连接点映射已添加到源接口 _ICompletedEvents（代码文件 COMServer/COMDemo.h）：

```
class ATL_NO_VTABLE CComDemo:
    public CComObjectRootEx<CComSingleThreadModel>,
    public CComCoClass<CCOMDemo, &CLSID_COMDemo>,
    public IDispatchImpl<IIComDemo, &IID_IIComDemo, &LIBID_COMServerLib,
                         /*wMajor =*/ 1, /*wMinor =*/ 0>,
    public IConnectionPointImpl<CComDemo, &IID_IIComDemo>,
    public IConnectionPointContainerImpl<CCOMDemo>,
    public CProxy_ICompletedEvents<CCOMDemo>
{
public:
    ...
BEGIN_COM_MAP(CCOMDemo)
    COM_INTERFACE_ENTRY(IIComDemo)
    COM_INTERFACE_ENTRY2(IDispatch, IIComDemo)
    COM_INTERFACE_ENTRY(IConnectionPointContainer)
END_COM_MAP()
//
public:
    ...
BEGIN_CONNECTION_POINT_MAP(CCOMDemo)
    CONNECTION_POINT_ENTRY(__uuidof(_ICompletedEvents))
END_CONNECTION_POINT_MAP()
});
```

最后，可以在文件 COMDemo.cpp 的 Add 和 Sub 方法中调用代理类的方法 Fire_Completed：

