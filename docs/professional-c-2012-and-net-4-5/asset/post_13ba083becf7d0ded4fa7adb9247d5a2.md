
```
STDMETHODIMP COMDemo::Add(LONG val1, LONG val2, LONG* result)
{
    *result = val1 + val2;
    Fire_Completed();
    return S_OK;
}
```

```
STDMETHODIMP COMDemo::Sub(LONG val1, LONG val2, LONG* result)
{
    *result = val1 - val2;
    Fire_Completed();
    return S_OK;
}
```

After rebuilding the COM DLL, you can change the .NET client to use these COM events just like a normal .NET event (code file DotNetClient/Program.cs):

```
static void Main()
{
    var obj = new COMDemo();
    IWelcome welcome = obj;
    Console.WriteLine(welcome.Greeting("Stephanie"));
    obj.Completed += () => Console.WriteLine("Calculation completed.");
    IMath math = (IMath)welcome;
    int result = math.Add(3, 5);
    Console.WriteLine(result);
    Marshal.ReleaseComObject(math);
}
```

As you can see, the RCW offers automatic mapping from COM events to .NET events. COM events can be used similarly to .NET events in a .NET client.

## USING A .NET COMPONENT FROM A COM CLIENT

So far, you have seen how to access a COM component from a .NET client. Equally interesting is finding a solution for accessing .NET components on an old COM client that is using Visual Basic 6.0, or C++ with Microsoft Foundation Classes (MFC) or the Active Template Library (ATL).

In this section, a COM object is defined with .NET code that is used by a COM client with the help of a COM callable wrapper (CCW). By using the object from a COM client, you will see how to create a type library from the .NET assembly, use different .NET attributes to specify COM interop behaviors, and register the .NET assembly as a COM component. Then, a COM client with C++ is created to use the CCW. Finally, the .NET component is expanded to offer COM connection points.

## COM Callable Wrapper

If you want to access a COM component with a .NET client, you have to work with an RCW. To access a .NET component from a COM client application, you must use a CCW. Figure 23-11 shows the CCW that wraps a .NET class and offers COM interfaces that a COM client expects to use. The CCW offers interfaces such as IUnknown, IDispatch, and others. It also offers interfaces such as IConnectionPointContainer and IConnectionPoint for events. Of course, the CCW also provides the custom interfaces that are defined by the .NET class such as IWelcome and IMath. A COM client gets what it expects from a COM object — although a .NET component operates behind the scenes. The wrapper deals with methods such as AddRef, Release, and QueryInterface from the IUnknown interface, whereas in the .NET object you can count on the garbage collector without the need to deal with reference counts.

![](img/9fdff676649c44eb6299d9627f96c2c3_707_0.png)

## Creating a .NET Component

In the following example, you build the same functionality into a .NET class that you have previously built into a COM component. Start by creating a C# class library, and name it DotNetServer. Then add the interfaces IWelcome and IMath, and the class DotNetComponent that implements these interfaces. The attribute ComVisible(true) makes the class and interfaces available for COM (code file DotNetServer/DotNetServer.cs):

```
using System;
using System.Runtime.InteropServices;

namespace Wrox.ProCSharp.Interop.Server
{
    [ComVisible(true)]
    public interface IWelcome
    {
        string Greeting(string name);
    }

    [ComVisible(true)]
    public interface IMath
    {
        int Add(int val1, int val2);
        int Sub(int val1, int val2);
    }

    [ComVisible(true)]
    public class DotNetComponent: IWelcome, IMath
    {
        public DotNetComponent()
        {
        }

        public string Greeting(string name)
        {
            return "Hello " + name;
        }

        public int Add(int val1, int val2)
        {
            return val1 + val2;
        }

        public int Sub(int val1, int val2)
        {
            return val1 - val2;
        }
    }
}
```

After building the project, you can create a type library.

## Creating a Type Library

A type library can be created by using the command-line utility tlbexp. The command:

```
tlbexp DotnetServer.dll
```

creates the type library DotnetServer.tlb. You can view the type library with the utility OLE/COM Object Viewer, oleview.exe. This tool is part of the Microsoft SDK, and you can start it from the Visual Studio 2012 command prompt. Select File > View TypeLib to open the type library. Now you can see the interface definition, which is very similar to the interfaces created with the COM server earlier.

The name of the type library is created from the name of the assembly. The header of the type library also defines the full name of the assembly in a custom attribute, and all the interfaces are forward declared before they are defined:

```
// Generated .IDL file (by the OLE/COM Object Viewer)
//
// typelib filename: <could not determine filename>
[
  uuid(EEA10B0D-40E4-4B8F-B06E-6CCADFD21788),
  version(1.0),
  custom(90F8B05D-3228-11D2-81E7-00A0C9A6E18D, "DotnetServer, Version=1.0.0.0,
  Culture=neutral, PublicKeyToken=null")
]
library DotnetServer
{
    // TLib :     // TLib : mscorlib.dll :
    // [BD7D741A-9616-11D2-B708-00A0C9A6E18D]
    importlib("mscorlib.tlb");
    // TLib : OLE Automation : {00020430-0000-0000-C000-000000000046}
    importlib("stdole2.tlb");
    // Forward declare all types defined in this typelib
    interface IWelcome;
    interface IMath;
    interface IDotNetComponent;
```

In the following generated code, you can see that the interfaces IWelcome and IMath are defined as COM dual interfaces. All the methods that have been declared in the C# code are listed here in the type library definition. The parameters changed; the .NET types are mapped to COM types (for example, from the String class to the BSTR type), and the signature is changed, so that an HRESULT is returned. Because the interfaces are dual, dispatch IDs are also generated:

```
[
    odi,
    uuid(6AE7BC9C-7471-3B6A-9E13-51C2294266F0),
    version(1.0),
    dual,
    oleautomation,
    custom(0F21F359-AB84-41E8-9A78-36D110B5D2F9,
    "Wrox.ProCSharp.Interop.Server.IWelcome")
]
```

```
interface IWelcome : IDispatch {
    [id(0x60020000)]
    HRESULT Welcome(
        [in] BSTR name,
        [out, retval] BSTR* pRetVal);
};
[
    odl,
    uuid(AED00E6F-3A60-3E8B-8974-1556096350CB),
    version(1.0),
    dual,
    oleautomation,
    custom(0F21F359-AB84-41E8-9A78-36D10B662F9,
    "Wrox.ProCSharp.Interop.Server.IMath")
]
interface IMath : IDispatch {
    [id(0x60020000)]
    HRESULT Add(
        [in] long val1,
        [in] long val2,
        [out, retval] long* pRetVal);
    [id(0x60020001)]
    HRESULT Sub(
        [in] long val1,
        [in] long val2,
        [out, retval] long* pRetVal);
};
```

The coclass section marks the COM object itself. The uuid in the header is the CLSID used to instantiate the object. The class DotnetComponent supports the interfaces _DotnetComponent, _Object, IWelcome, and IMath. _Object is defined in the file mscorlib.tlb included in an earlier code section and offers the methods of the base class object. The default interface of the component is _DotnetComponent, which is defined after the coclass section. It is a dispatch interface. In the interface declaration, it is marked as dual, but because coclasses are included, it is a dispatch interface. With this interface, it is possible to access all methods of the component using late binding.

```
[
    uuid(27B7B844-1147-33AC-9233-C0F51121DAAA),
    version(1.0),
    custom(0F21F359-AB84-41E8-9A78-36D10B662F9,
    "Wrox.ProCSharp.Interop.Server.DotnetComponent")
]
coclass DotnetComponent {
    [default] interface _DotnetComponent;
    interface _Object;
    interface IWelcome;
    interface IMath;
};
[
    odl,
    uuid(2B361C8F-61F7-3E84-87B2-EA852144046D),
    hidden,
    dual,
    oleautomation,
    custom(0F21F359-AB84-41E8-9A78-36D10B662F9,
    "Wrox.ProCSharp.Interop.Server.DotnetComponent")
]
interface _DotnetComponent : IDispatch {
};
