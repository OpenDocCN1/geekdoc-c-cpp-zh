.NET assembly (DLL) that acts as a wrapper for the COM object. If you are doing this a lot, then it might be better to do the wrapping once and for all, and then let your application developers import the resulting .NET assembly instead. Let’s see how you might accomplish this task.

The process that creates the default interop assembly on behalf of Visual Studio is called `TlbImp.exe`. The name stands for _Type Library Import_, and that’s pretty much what the process does. It is included in the .NET Framework SDK, and you might find it convenient to extend the `PATH` environment variable on your machine to include the `\bin` directory of the .NET Framework SDK.

`TlbImp` takes a COM DLL as its input and generates a .NET assembly DLL as its output. By default, the .NET assembly has the same name as the type library, which will — in the case of VB6 components — always be the same as the COM DLL. This means you have to explicitly specify a different output file. You do this by using the `/out:` switch. If you want to see what’s going on at each step in the process, then you should also specify the `/verbose` flag:

```
tlbimp MyCalculator.dll /out:MyCalculatorNet2.dll
```

Having converted your COM DLLs into .NET assemblies, you can now reference them in an application as you would any other .NET DLL.

# Late Binding

You’ve seen that you can successfully do early binding on COM components within a .NET application, but what if you want to do late binding instead? Suppose you don’t have access to a type library at application development time. Can you still make use of the COM component? Does the .NET equivalent of late binding even exist?

The answer is yes, it does, but it is not as transparent as it is with VB6. Let’s take a look at what occurred in VB6. If you wanted to do early binding, you would do this:

```
Dim MyObj As MyObj
Set MyObj = New MyObj
MyObj.MyMethod (...)
```

For late binding, it would look like this instead:

```
Dim MyObj As Object
Set MyObj = CreateObject("MyLibrary.MyObject")
MyObj.MyMethod (...)
```

There is actually an enormous amount of activity going on under the hood here but most of that is beyond the concern of a .NET developer.

# An Example for Late Binding

For the sample being built in this chapter, let’s extend the calculator to a more generic framework that can feed inputs into a number of different calculation modules, rather than just the fixed one it currently implements. For this example, you’ll keep a table in memory of calculation ProgIDs and present the user with a combo box to select the correct one.

# The Sample COM Object

The first item to note with late binding is that you can only late bind to the default interface, which in this case is `MyCalculator2.MathCalc`. Fortunately, this component was developed as a standalone library, with no references to other interfaces.

# The Calculation Framework

For your generic calculation framework, you’ll create a new application in Visual Basic 2010 called CalcFrame. You will basically use the same dialog box as before, but with an extra combo box at the top of the form. This new layout is illustrated in Figure 28-7.