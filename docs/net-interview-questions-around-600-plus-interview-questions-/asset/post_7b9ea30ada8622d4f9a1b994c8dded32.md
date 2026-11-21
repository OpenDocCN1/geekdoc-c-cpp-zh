
the code below so that readers can follow what is exactly happening. When you click the button it generates the “MyCode.cs” and also compiles the “MyCode.exe” in the “bin” folder.

```
private CodeCompileUnit GenerateCode()
{
    // Definition of the Main method which will be entry point
    CodeEntryPointMethod objMainMethod = new CodeEntryPointMethod();
    objMainMethod.Name = "Main";

    // generate this expression: Console
    CodeTypeReferenceExpression consoleType = new
    CodeTypeReferenceExpression();
    consoleType.Type = new CodeTypeReference(typeof(Console));

    // Set up the argument list to pass to Console.WriteLine()
    CodeExpression[] writeLineArgs = new CodeExpression[1];
    CodePrimitiveExpression arg0 = new CodePrimitiveExpression("Hello
    from Interview Question series");
    writeLineArgs[0] = arg0;

    // generate this statement: Console.WriteLine(message)
    CodeMethodReferenceExpression writeLineRef = new
    CodeMethodReferenceExpression(consoleType, "WriteLine");
    CodeMethodInvokeExpression writeLine = new
    CodeMethodInvokeExpression(writeLineRef, writeLineArgs);

    // generate this statement: Console.ReadLine()
    CodeMethodReferenceExpression readLineRef = new
    CodeMethodReferenceExpression(consoleType, "ReadLine");
    CodeMethodInvokeExpression readLine = new
    CodeMethodInvokeExpression(readLineRef);

    // Add Main() method to a class
    CodeTypeDeclaration theClass = new CodeTypeDeclaration();
    theClass.Members.Add(objMainMethod);
    theClass.Name = "EntryPoint";

    // Add both the code of WriteLine and Readline
    objMainMethod.Statements.Add(writeLine);
    objMainMethod.Statements.Add(readLine);

    // Add namespace and add class
    CodeNamespace ns = new CodeNamespace("InterviewQuestions");
    ns.Imports.Add(new CodeNamespaceImport("System"));
    ns.Types.Add(theClass);

    // Generate the Compile Unit
CodeCompileUnit unit = new CodeCompileUnit();
unit.Namespaces.Add(ns);
}
```

Sample provided is very basic but in actual project using CodeDOM can be very complicated. Projects where you need auto code generation CodeDOM can be a right choice. Beware of high bulky architecture created due to CodeDOM.

## 2 .NET Interoperability

### (I) How can we use COM Components in .NET?

### Twist : What is RCW?

.NET components communicate with COM using RCW (Runtime Callable Wrapper). Following are the ways with which you can generate RCW :

- Adding reference in Visual Studio.NET. See figure below (Adding reference using VS.NET 2005). Wrapper class is generated and placed in the “BIN” directory.

![](img/2f7f6d57daf7bad0a388e880ce82d059_57_0.png)

Figure 2.1 Adding Reference using VS.NET 2005

Using Type library import tool. Tlbimp.exe yourname.dll.

Using System.Runtime.InteropServices namespace contains class TypeLib Converter which provides methods to convert COM classes and interface into assembly metadata.

Make your custom wrappers.cs. If your COM component does not have type library then the only way to communicate is writing custom wrappers. That means communicating directly with COM components.

### (I) Once I have developed the COM wrapper do I have to still register the COM in registry?

Yes.

### (A) How can we use .NET components in COM?

### Twist : What is CCW (COM callable wrapper)?

### Twist : How do we ensure that .NET components is compatible with COM?

.NET components can not be used in straight forward way with COM. You will need to create CCW in order that COM components communicate with .NET assemblies. Following are the different approaches to implement it :

- Explicitly declare interfaces.

```
Public Interface ICustomer
    Property CustomerName() As String
    Property CustomerCode() As String
    Sub AddCustomer()
End Interface
Public Class Customer
    Implements ICustomer
    Private PstrCustomerName As String
    Private PstrCustomerCode As String
    Public Sub AddCustomer() Implements ICustomer.AddCustomer
    Try
        ' addin of database code can go here
    Catch ex As Exception
        Throw ex
    End Try
End Sub
Public Property CustomerCode() As String Implements ICustomer.CustomerCode
    Get
        Return PstrCustomerCode
    End Get
    Set(ByVal value As String)
        PstrCustomerCode = value
    End Set
End Property
Public Property CustomerName() As String Implements
ICustomer.CustomerName
Get
Return PstrCustomerName
End Get
Set(ByVal value As String)
PstrCustomerName = value
End Set
End Property
Public Sub New()
End Sub
End Class
```

> Note : Source code of this is provided in CD in SOURCECODE folder in COMCallableWrapper

The above customer class is going to be used by COM components so all the properties and methods are declared in interface and implemented in the customer class. Customer Name, Customer Code and AddCustomer are first declared in ICustomer and then implemented in Customer Class. Also note that the class must have a default constructor.

> Note : All source code in this book is provided in VB.NET that does not mean that author of the book does not like C#. In fact the main programming language of author is C#. In order to keep things small I have only used one language. But the conversion is so seamless that it is of least matter.

The second way to create CCW is by using InteropServices attributes. Here interfaces are created automatically.

Following are different type of class attributes :

- **None**: No class interface is generated for the class. This is default setting when you do not specify anything.
- **AutoDispatch**: Interface that supports IDispatch is created for the class. However, no type information is produced.
- **AutoDual**: A dual interface is created for the class. Type information is produced and made available in the type library.

Below in the source code we have used the third attribute.

```
Imports System.Runtime.InteropServices
```

```
<ClassInterfaceAttribute(ClassInterfaceType.AutoDual)>
Public Class ClsCompliant
End Class
```

Other than class attributes defined up there are other attributes with which you can govern other part of assembly. Example "GuidAttribute" allows you to specify the GUID, "ComVisibleAttribute" can be used to hide .NET types from COM etc. All attributes are not in scope of the book as this is a interview questions book refer MSDN for more details.

- Once .NET assembly is created using either interface or using interopservices method we need to create a COM type library using Type library export tool.
  - Tlbexp (AssemblyName)
- The final thing is registering the CCW in registry using regasm tool.
  - regasm AssemblyName [Options]
- Finally refer the TLB in your COM IDE. Below is figure showing VB6 IDE referencing the DLL.

> Note : DLL and TLB should be in same directory where the application is executed.

![](img/2f7f6d57daf7bad0a388e880ce82d059_60_0.png)

Figure 2.2 VB6 IDE referencing the CCW

### (A) How can we make Windows API calls in .NET?

Windows API call are not COM based and they are invoked through Platform Invoke Services.

Declare StringConversionType: (Function | Sub) MethodName Lib "DllName" ([Args]) As Type

- StringConversionType is for what type of conversion should take place. Either we can specify Unicode to convert all strings to Unicode values, or Auto to convert strings according to the .NET runtime rules.
- MethodName is the name of the API to call.
- DllName is the name of the DLL.
- Args are any arguments to the API call.
- Type is the return type of the API call.

Below is a sample code for VB.NET which uses Sleep windows API for delaying.

```
Public Class Form1
    Declare Auto Sub Sleep Lib "kernel32.dll" (ByVal dwMilliseconds
    As Long)
    Private Sub Form1_Load(ByVal sender As System.Object, ByVal e As
    System.EventArgs) Handles MyBase.Load
        MessageBox.Show(" start sleeping for 5000 Milli seconds.....")
        Sleep(5000)
        MessageBox.Show(" end of sleeping.....")
    End Sub
End Class
```

> Note : Source code is provided in CD in “APICALL” folder

In VB.NET we use declare keyword but in C# it goes little bit different, we use DllImport here.

> Note : We have InteropServices in this and extern keyword.

```
#region Using directives
```

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Windows.Forms;
using System.Runtime.InteropServices;
#endregion
```

```
namespace CSharpCode
{
    partial class Form1 : Form
```
