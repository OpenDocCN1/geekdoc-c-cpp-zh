
There are quite a few defaults for generating the type library. However, often it is advantageous to change some of the default .NET to COM mappings. This can be done with several attributes in the System.Runtime.InteropServices namespaces.

## COM Interop Attributes

Applying attributes from the namespace System.Runtime.InteropServices to classes, interfaces, or methods enables you to change the implementation of the CCW. The following table describes these attributes.

| ATTRIBUTE | DESCRIPTION |
| :--- | :--- |
| Guid | This attribute can be assigned to the assembly, interfaces, and classes. Using the Guid as an assembly attribute defines the type-library ID, applying it to interfaces defines the interface ID (IID), and setting the attribute to a class defines the class ID (CLSID). You can create the unique IDs that must be defined with this attribute with the utility guidgen. The CLSID and type-library IDs are changed automatically with every build. If you don't want that behavior, you can change it by using this attribute. The IID is changed only if the signature of the interface changes—for example, if a method is added or removed, or some parameters are changed. Because with COM the IID should change with every new version of this interface, this is a very good default behavior, and usually there's no need to apply the IID attribute when you want to change the behavior you want to apply a fixed IID for an interface when the .NET interface is an exact re-creation of an existing COM interface and the COM client already expects this identifier. |
| ProgId | This attribute can be applied to a class to specify what name should be used when the object is configured in the registry. |
| ComVisible | In the Assembly Information settings of the Project properties you can configure whether all the types of the assembly should be visible to COM. The default setting is false, which is a useful default that makes it necessary to explicitly mark the classes, interfaces, and delegates with the ComVisible attribute to create a COM representation. If the default setting is changed to make all types visible to COM, you can set the ComVisible attribute to false for the types for which a COM representation should not be created. |
| InterfaceType | This attribute, if set to a ComInterfaceType enumeration value, enables you to modify the default dual interface type that is created for .NET interfaces. ComInterfaceType has the values InterfaceIsDual, InterfaceIsDispatch, and InterfaceIsUnknown. To apply a custom interface type to a .NET interface, set the attribute like this: InterfaceType(ComInterfaceType.InterfaceIsUnknown). |
| ClassInterface | This attribute enables you to modify the default dispatch interface that is created for a class. ClassInterface accepts an argument of a ClassInterfaceType enumeration. The possible values are AutoDispatch, AutoDual, and None. In the previous example, the default is AutoDispatch because a dispatch interface is created. If the class should be accessible only by the defined interfaces, apply the attribute ClassInterface(ClassInterfaceType.None) to the class. |
| DispId | This attribute can be used with dual and dispatch interfaces to define the DispId of methods and properties. |
| In, Out | With COM the direction of parameter types can be specified. Use the attribute In if the parameter should be sent to the component. For returning a value from the parameter, specify Out. For using both directions, use both attributes In, Out. |
| Optional | Parameters of COM methods may be optional. You can mark optional parameters with the Optional attribute. |

Now you can change the C# code to specify a dual interface type for the IWelcome interface and a custom interface type for the IMath interface. With the class DotnetComponent, the attribute ClassInterface with the argument ClassInterfaceType.None specifies that no separate COM interface will be generated. The attributes ProgId and Guid specify a ProgID and a GUID, respectively (code file DotnetServer/DotnetServer.cs):

```
[InterfaceType(ComInterfaceType.InterfaceIsDual)]
[ComVisible(true)]
public interface IWelcome
{
    [DispId(60000)]
    string Greeting(string name);
}

[InterfaceType(ComInterfaceType.InterfaceIsUnknown)]
[ComVisible(true)]
public interface IMath
{
    int Add(int val1, int val2);
    int Sub(int val1, int val2);
}

[ClassInterface(ClassInterfaceType.None)]
[ProgId("Wrox.DotnetComponent")]
[Guid("{78393117-40D0-4876-8291-35988A84027C}")]
[ComVisible(true)]
public class DotnetComponent : IWelcome, IMath
{
    public DotnetComponent()
    {
    }
}
```

Rebuilding the class library and the type library changes the interface definition. You can verify this with OleView.exe. IWelcome is now a dual interface, IMath a custom interface that derives from IUnknown instead of IDispatch, and the coclass section no longer has a DotnetComponent interface.

## COM Registration

Before the .NET component can be used as a COM object, it is necessary to configure it in the registry. Also, if you don't want to copy the assembly into the same directory as the client application, it is necessary to install the assembly in the global assembly cache. The global assembly cache itself is discussed in Chapter 19.

To install the assembly in the global assembly cache, you must sign it with a strong name (using Visual Studio 2012, you can define a strong name in properties of the solution). Then you can register the assembly in the global assembly cache:

```
gacutil -i DotnetServer.dll
```

Now you can use the regasm utility to configure the component inside the registry. The option /tlb extracts the type library and configures the type library in the registry:

```
regasm DotnetServer.dll /tlb
```

The information for the .NET component that is written to the registry is as follows. The All COM configuration is in the hive HKEY_CLASSES_ROOT (HKCR). The key of the ProgID (in this example, it is Wrox.DotnetComponent) is written directly to this hive, along with the CLSID.

The key HKCR\CLSID\{CLSID}\InProcServer32 has the following entries:

- mscoree.dll — Represents the CCW. This is a real COM object that is responsible for hosting the .NET component. This COM object accesses the .NET component to offer COM behavior for the client. The file mscoree.dll is loaded and instantiated from the client via the normal COM instantiation mechanism.
- ThreadingModel=Both — This is an attribute of the mscoree.dll COM object. This component is programmed in a way that offers support both for STA and MTA.
- Assembly=DotnetServer, Version=1.0.0.0, Culture=neutral, PublicKeyToken=5cd576c394b49c41a — The value of the Assembly stores the assembly full name, including the version number and the public key token, so that the assembly can be uniquely identified. The assembly registered here will be loaded by mscoree.dll.
- Class=Wrox.ProCSharp.Interop.Server, DotnetComponent — The name of the class is also used by mscoree.dll. This is the class that will be instantiated.
- RuntimeVersion=v4.0.20826 — The registry entry RuntimeVersion specifies the version of the .NET runtime that will be used to host the .NET assembly.

In addition to the configurations shown here, all interfaces and the type library are configured with their identifiers, too.

> NOTE If the .NET component was developed with the platform target Any CPU (which is the Visual Studio 2012 default setting for libraries), it can be configured as a 32-bit or 64-bit COM component. Starting regedit from the VS2012 x86 Native Tools Command Prompt uses regedit from the directory \windows\Microsoft.NET\Framework\v2.0.50727. Starting regedit from the VS2012 x64 Native Tools Command Prompt (in case you have a 64-bit Windows) uses regasm from the directory \windows\Microsoft.NET\Framework64\v4.0.30319. Depending on which tool is used, the component is registered with either HKCR\WOW6432Node\CLSID or HKCR\CLSID.

## Creating a COM Client Application

Now it's time to create a COM client. Start by creating a simple C++ Win32 Console application project, and name it COMClient. You can leave the default options selected and click Finish in Project Wizard.

At the beginning of the file MComClient.cpp, add a preprocessor command to include the <iostream> header file and to import the type library that you created for the .NET component. The import statement creates a "smart pointer" class that makes it easier to deal with COM objects. During a build process, the import statement creates .tlb and .tli files that you can find in the debug directory of your project, which includes the smart pointer class. Then add using namespaces directives to open the namespaces std, which will be used to write output messages to the console, and the namespace DotnetServer that is created inside the smart pointer class (code file COMClient\COMClient.cpp):

```
// MComClient.cpp: Defines the entry point for the console application.
//

#include "stdafx.h"
#include <iostream>
#import "..\DotnetServer\bin\debug\DotnetServer.tlb" named_guids

using namespace std;
using namespace DotnetServer;
```
