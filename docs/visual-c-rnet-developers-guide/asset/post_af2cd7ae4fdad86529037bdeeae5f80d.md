
this is just a theoretical advantage now. because the only place you'll find .NET is as part of Windows (and not even all versions of Windows support it).

The central part of CLR is MSCOREE.DLL. Every managed application contains a reference to this DLL. MSCOREE.DLL performs a lot of work on behalf of the application by managing memory and enabling the developer to discover every aspect of every type (not just those that are exported from objects, as in COM). CLR calls all component assemblies, and each assembly contains one or more types. COM uses a separate 128-bit key to identify each type. CLR uses a 128-bit key for the assembly, then refers to each type within the assembly using a strong name. The effect of both techniques is the same, just different. Every type has a unique identifier, but CLR uses a different method to provide this identifier.

The fact that Visual C++ and Visual Basic use different techniques to describe types under Visual Studio 6 is a well-known problem with consequences both subtle and obvious for the developer. The use of text (IDL) and binary (TLB) forms of identification for Visual Studio 6 forced developers to spend untold hours looking for odd interface problems. Here's an example of the arcane IDL method of describing an interface:

```
[
    object,
    uuid(3B6BA6ED-589E-4047-8BC8-C7F90140E37E),
    dual,
    nonextensible,
    helpstring("IDoMath Interface"),
    pointer_default(unique)
]

interface IDoMath : IDispatch{
    [id(1), helpstring("method DoAdd")]
    HRESULT DoAdd([in] SHORT Value1,
        [in] SHORT Value2,
        [out,retval] SHORT* Answer);
};
[
    uuid(412E29AB-F18A-4F1E-BF9D-DE8FCCE5F194),
    version(1.0),
    helpstring("SOAPAdd 1.0 Type Library")
]
library SOAPAddLib
{
    importlib("stdole32.tlb");
    importlib("stdole2.tlb");
    [
        uuid(05C05F0C-E746-4783-A5BC-BF8535444886),
        helpstring("DoMath Class")
    ]
    coclass DoMath
{
   [default] interface IDoMath;
};
};
```

CLR uses a single technique to describe types. The binary format enables all languages to gain access to type information. Here's the same interface described using managed Visual C++:

```
namespace SOAPAdd
{
   __interface IDoMath
   {
   short DoAdd(short Value1, short Value2);
   };
}
```

**Tip** Don't use the Add | Add Method or Add | Add Property interface context menu entries for a managed Visual C++ component. The IDE produces an invalid entry in the interface code. Hand code the entries using the example in this section.

Anyone who's worked with components in an unmanaged environment knows about IUnknown and the VARIANT type. The first is the root type for all objects, while the second is the root type for all values. Both of these root types are gone under .NET. CLR uses a single root type, System.Object, for all types. Checking against a system- or a user-defined type enables you to detect the type of an incoming value, which is more convenient and error proof than previous techniques.

Given the number of differences between CLR and unmanaged code, MSCORREE must provide some means for translating between the two environments. Every time an application passes a value beyond the MSCORREE boundary, MSCORREE must translate that value in some way. The method used for objects is to create a Runtime Callable Wrapper (RCW) or a COM Callable Wrapper (CCW), depending on the direction of data flow. An RCW acts as a proxy for unmanaged applications, while a CCW acts as a proxy for managed applications. Values are treated differently from objects. MSCORREE can marshal all of the values in the following list directly:

- Single
- Double
- SByte
- Byte
- Int16
- UInt16
- Int32
- UInt32
- Int64
- UInt64
- Single dimensional arrays containing any of the previous types.

MSCORREE can't marshal some values directly—it must translate them before use. In most cases, this means conversion to a Win32 compatible type. Table 12-2 shows the values that require translation and describes the common method for translating them.

| Value | Translation Method |
| :--- | :--- |
| Multi-Dimension Array | Marshals as a safearray, in most cases, or an interface in others. |
| Array of Complex Types | Marshals as an interface, in most cases, but can also use a safearray. |
| Boolean | Converted to a value of type VARIANT_BOOL or Win32 BOOL. The conversion depends on remote object requirements. |
| Char | Converted to CHAR for 8-bit values or WCHAR for multibyte values. |
| String | Converted to BSTR whenever possible. Converted to LPSTR for 8-bit values or LPWSTR for multibyte values if BSTR isn't possible. LPTSTR supported for platform invoke calls, but not for COM interoperation. Other conversions include ByValTStr and TBStr. |
| Object | Converted to a VARIANT for COM interoperation only. |

Sometimes the translation type for a value isn't clear at the outset. In this case, if you need a specific translation type, you can use the MarshalAs attribute to achieve a proper conversion. One of the most flexible types in this regard is the String. The following code shows how you can marshal strings as various types:

```
public static extern void MyFunction(
    [MarshalAs(UnmanagedType.LPStr)] String lpString,
    [MarshalAs(UnmanagedType.LPWStr)] String lpwString,
    [MarshalAs(UnmanagedType.LPTStr)] String lptString,
    [MarshalAs(UnmanagedType.BSTR)] String bstrString);
```

As you can see, CLR not only runs your managed applications, but also enables you to create a mixed environment with relative ease and data compatibility. CLR is the basis for running applications under the .NET Framework, and it therefore pays to know how to work with it. Make sure you read Chapters 13 and 14 to learn more about working with the managed environment and to see how attributes affect CLR operation.

## Converting Your Existing Code to .NET

Most developers will begin learning about .NET by tinkering with small projects. The high learning curve for this product means spending time with small projects in order to understand what .NET is all about. Sometime along the way, you'll want to become more involved with .NET. Many developers will begin by converting existing projects to use .NET. The problem is that .NET isn't the same as previous language updates—it uses an entirely different method for working with applications.

The first question is whether you want to convert your code at all. Even recompiling your code under Visual C++.NET seems risky if there's no overriding reason to do so. In many cases, you'll want to create managed wrappers for existing components. A managed wrapper contains all of the calls necessary to access the existing component. In this way, you perform the work of importing the component into the managed environment only one time. Every other time you need to access the component, you call upon the services of the managed component instead.

If you do decide to move an application or component completely over to .NET, it's important to realize that none of the old code will work. All that you can move is your business logic. This means that you need to rewrite every entry and every display routine and might even need to reformat the business logic to fit within the confines of .NET.

Sometimes you'll run into a problem where the .NET Framework doesn't provide an equivalent to a Windows API call. For example, you can't Call DirectX using the .NET Framework (at least not in the current version). In this case, you'll need to retain the current calls in your code. However, you'll need to reformat them as Platform Invocation (P/Invoke) calls. A P/Invoke call relies on the DllImport attribute to gain access to a Windows API or other external function call. Here's a simple example of a P/Invoke call at work:

```
#include "stdafx.h"

#using <mscorlib.dll>

#using <system.dll>

#include <tchar.h>

// Make sure you include the InteropServices namespace.
using namespace System;
using namespace System::Runtime::InteropServices;

// Import the MessageBeep function so we can use it.
[DllImport("User32", EntryPoint = "MessageBeep")]
bool MessageBeep(int uType);

// This is the entry point for this application
int _tmain(void)
{
    // Play the default beep.
    MessageBeep(-1);

    return 0;
}
```

If you compile and run this code, you'll hear the standard beep. However, the important consideration is that you now have access to the **MessageBeep()** API call found in User32. The same technique works well for other API calls as well.

Visual C++ users can salvage a few items from their old applications. For example, the Version and String resources work fine under the new version of Visual C++. You can also use icons, cursors, HTML, and bitmaps from older applications. Dialog layouts will import into Visual C++ .NET, but you can't use them within the managed environment (see Listing 12-1 for details on how .NET works with dialog boxes). Likewise, you'll need to create new menus and accelerators for your applications. None of these items import into a .NET application particularly well.
