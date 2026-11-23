
Begin by creating a Class Library project called MegaCalculator2. Here is the entire code of the interface for the Class Library:

```vb
Public Interface IMegaCalc
    Sub AddInput(ByVal InputValue As Double)
    Sub DoCalculation()
    Function GetResult() As Double
    Sub Reset()
End Interface
```

Now create another Class Library project called MeanCalculator3. This will contain a class called MeanCalc that is going to implement the interface IMegaCalc, as a mirror of the MeanCalc in your original VB6 MeanCalculator2 project. As before, you need to add a reference to MegaCalculator2 first, although, to make this easier, go to the File menu and choose to add an existing project to this solution and import the MegaCalculator2 project into the current solution. Now add a reference to this project that is part of the solution.

Once that reference exists you can add the following class definition for MeanCalc:

```vb
Public Class MeanCalc
    Implements MegaCalculator2.IMegaCalc
    Dim mintValue As Integer
    Dim mdblValues() As Double
    Dim mdblMean As Double
    Public Sub AddInput(ByVal InputValue As Double) _
        Implements MegaCalculator2.IMegaCalc.AddInput
        mintValue = mintValue + 1
        ReDim Preserve mdblValues(mintValue)
        mdblValues(mintValue - 1) = InputValue
    End Sub
    Public Sub DoCalculation() _
        Implements MegaCalculator2.IMegaCalc.DoCalculation
        Dim iValue As Integer
        mdblMean = 0
        If (mintValue = 0) Then Exit Sub
        For iValue = 0 To mintValue - 1 Step 1
            mdblMean = mdblMean + mdblValues(iValue)
        Next iValue
        mdblMean = mdblMean / iValue
    End Sub
    Public Function GetResult() As Double Implements _
        MegaCalculator2.IMegaCalc.GetResult
        GetResult = mdblMean
    End Function
    Public Sub Reset() Implements MegaCalculator2.IMegaCalc.Reset
        mintValue = 0
    End Sub
    Public Sub New()
    End Sub
End Class
```

Before compiling this application, make sure the component that you are building is COM-visible. To do this, right-click on the MeanCalculator3 solution within Visual Studio 2010 Solution Explorer and select Properties from the context menu. From the Properties window, select the Application tab, and then select the Assembly Information button to open the Assembly Information dialog. At the bottom of this dialog you will find a check box called Make assembly COM-Visible (see Figure 28-17). Make sure that this is checked and then compile the application.

This component is quite similar to the VB6 version, apart from the way in which Implements is used. After this is all in place, build the assembly. If you have security issues with this compilation, then you need to ensure that you are running Visual Studio as an administrator. Now we come to the interesting part: How do you register the resulting assembly so that a COM-enabled application can make use of it?

## RegAsm

The tool provided with the .NET Framework SDK to register assemblies for use by COM is called RegAsm. This tool is very simple to use. If all you are interested in is late binding, then you simply run it as presented in Figure 28-18. Make sure you’ve started the Command window as administrator.

![](img/855329d412afe94041d9d66af91073f1_989_0.png)

FIGURE 28-17

![](img/855329d412afe94041d9d66af91073f1_989_1.png)

FIGURE 28-18

The only challenge with RegAsm is finding the thing. It is usually found lurking in %SystemRoot%\Microsoft.NET\Framework<version> where version is the current .NET Framework version number. You might find it useful to add this to your path in the system environment. You can also use the Visual Studio command prompt (found in the Microsoft Visual Studio menu under Visual Studio Tools) to directly access this tool.

However, there is probably even less reason for late binding to an exported .NET component than there is for early binding, so we’ll move on to look at early binding. For this, you need a type library, so add another parameter, /tlb as shown in the following line and in Figure 28-19:

```
C:\Users\user name}\Documents\Visual Studio 2010\Projects\[Project Hierarchy]
\bin: regasm meancalculator3.dll /tlb:meancalculator3.tlb
```

![](img/855329d412afe94041d9d66af91073f1_990_0.png)

FIGURE 28-19

Now, when you look in the target directory, not only do you have the original MeanCalculator3.dll, you've also acquired a copy of the MegaCalculator2.dll and two type libraries: MeanCalculator3.tlb and MegaCalculator2.tlb. You may need both of these if you need to register your new libraries on a machine not running .NET (for example a machine with only VB6 installed), so it was good of RegAsm to provide them for you. You need the MegaCalculator2 type library for the same reason that .NET needed the MegaCalculator assembly: because it contains the definition of the MegaCalc interface that MeanCalculator is using. In this case in a format familiar to RegEdit. Of course without .NET you still can't run your components on that machine, but you could include them in place or build purposes.

At that point it is simply a matter of creating a reference to your components in VB6 and running your application. Appendix B talks about the Interop libraries which were provided by the Visual Basic team to simplify this process even further, and if you are working to incorporate .NET capabilities with an existing COM based application it is suggested you refer to that section.

## TlbExp

In fact, Microsoft provides you with not one, but two tools for registering .NET apps as COM objects. The other one is TlbExp, which, as its name suggests, is the counterpart of TlbImp. You can use TlbExp to achieve the same result as RegAsm in the previous section.

## P/INVOKE

While up until now we've focused on interfacing with COM, it bears noting that .NET can also interoperate below the COM layer with traditional C/C++ DLLs. Since even with Windows 7 the core interfaces for Windows are provided outside of .NET and often unrelated to COM, you may find yourself wanting to implement a call to get at some operating system level feature. The P/Invoke interface allows .NET developers to make calls to existing or custom methods implemented in a traditional language. However, it is, to say the least, difficult.

I worked on a P/Invoke project for which we manually created each of the necessary interface definitions in order to support calls to external methods. To say that this was a painful process I would prefer to never repeat is an understatement. However, it was an effective way to access capabilities not provided by .NET.

Fortunately, Jarod Parsons, who was working with the Visual Basic team, has helped simplify this process for us. As part of the Visual Basic Team blog on MSDN, Jarod posted an excellent entry that refers to a tool that he helped create which will automatically find and generate P/Invoke proxies for you. You can find his blog post at http://blogs.msdn.com/vbteam/archive/2008/03/14/making-pinvoke-easy.aspx.

In addition to the blog post, Jarod introduces a tool for generating the P/Invoke signatures. The P/Invoke Interop Assistant enables you to find existing P/Invoke interfaces and automatically generate the necessary Visual Basic code to call these interfaces from your .NET application. The P/Invoke Interop Assistant is available as a free download from MSDN at http://code.msdn.microsoft.com/WindowsAPICodePack.

## Windows API Code Pack

One more tool that is available to Visual Basic developers is the Windows API Code Pack for Microsoft .NET Framework. This is another free download from MSDN targeting operating system APIs, which aren't directly available from within the .NET Framework. In this case the authors have chosen to create a library which provides .NET classes to wrap the associated P/Invoke calls.

The code pack provides a C# library which you can reference from your Visual Basic project. You can then make calls to take advantage of things like the Windows 7 taskbar via this library. The library ships with several additional examples demonstrating how to use the various library classes to access different capabilities with the OS. You can download the files from MSDN at http://code.msdn.microsoft.com/WindowsAPICodePack

## SUMMARY

- You made a .NET application early bind to a COM component, using the import features available in Visual Basic.
- You looked at the underlying tool, TlbImp.
- You managed to make the application late bind as well, although it wasn't a pleasant experience.
- You incorporated an ActiveX control into a .NET user interface, again using the features of Visual Basic.
- You looked at using RegAsm and TlbExp to export type libraries from .NET assemblies in order to enable VB6 applications to use .NET assemblies as if they were COM components.
- Additional interop capabilities provided by P/Invoke were introduced along with two freely available tools which allow you to leverage these capabilities.
