
![](img/855329d412afe94041d9d66af91073f1_976_0.png)

FIGURE 28-2

## Referencing the Legacy COM Component from .NET

Before you dive into writing the code behind the buttons on the form, you first need to make your new application aware of the MeanCalculator2 component. Add a reference to the component via the Project Properties. From the References tab select the “Add...” button to open the Add Reference dialog box. This dialog contains five tabs: .NET, COM, Projects, Browse, and Recent. From the COM tab, select Interop.MeanCalculator2 (see Figure 28-3).

![](img/855329d412afe94041d9d66af91073f1_976_1.png)

FIGURE 28-3

Note that in the list of references shown in the References tab, you can now see the MeanCalculator component. This view is presented in Figure 28-4.

![](img/855329d412afe94041d9d66af91073f1_977_0.png)

FIGURE 28-4

## Inside the .NET Application

Now that you have successfully referenced the components in the .NET application, you can finish coding the application, using the functionality provided via the COM components. To start making use of the new capabilities provided by the COM component, add to the code a global variable (mobjMean) that will hold a reference to an instance of the mean calculation component, as shown here:

```
Public Class Form1

Dim mobjMean As MeanCalculator2.MeanCalc = New MeanCalculator2.MeanCalc()
```

Next, add the code behind the form's buttons. First, working with the Add button, add the following code that calls the COM component:

```
Private Sub btnAdd_Click(ByVal sender As System.Object, _
  ByVal e As System.EventArgs) _
  Handles btnAdd.Click

  mobjMean.AddInput(CInt(txtInput.Text))
  txtInput.Text = ""

End Sub
```

This adds whatever is in the input text box into the list of numbers for the calculation. Next, here's the code-behind for the Calculate button:

```
Private Sub btnCalculate_Click(ByVal sender As System.Object, _
  ByVal e As System.EventArgs) _
  Handles btnCalculate.Click

  mobjMean.DoCalculation()
  txtOutput.Text = CStr(mobjMean.GetOutput())
End Sub
```

This performs the calculation, retrieves the answer, and puts it into the output text box — all of this from the COM component. Finally, the code behind the Reset button simply resets the calculation:

```
Private Sub btnReset_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnReset.Click
    mobjMean.Reset()
    txtInput.Text = ""
    txtOutput.Text = ""
End Sub
```

## Trying It All Out

As noted at the start of this chapter you need to ensure that your application targets an x86 environment. To do this go to Build Menu and select Build Configuration. From the Configuration Manager dialog select the Active Solution Platform and select <New...> to open the New Project Platform dialog. Within this dialog change the setting for the value “New Platform” from Any CPU to x86 as shown in Figure 28-5.

![](img/855329d412afe94041d9d66af91073f1_978_0.png)

FIGURE 28-5

Compile and run the application and place a value in the first text box — for example, 2 — and click the Add button on the form. Next, enter another value — for example, 3 — and click the Add button again. When you click Calculate, you’ll get the mean of the two values (2.5 in this case), as shown in Figure 28-6.

![](img/855329d412afe94041d9d66af91073f1_978_1.png)

FIGURE 28-6

## Using TlbImp Directly

In the preceding example, there is actually quite a lot going on under the hood. Every time you import a COM DLL into Visual Studio, it creates a default interop assembly, which is basically a .NET assembly (DLL) that acts as a wrapper for the COM object. If you are doing this a lot, then it might be better to do the wrapping once and for all, and then let your application developers import the resulting .NET assembly instead. Let’s see how you might accomplish this task.

The process that creates the default interop assembly on behalf of Visual Studio is called `TlbImp.exe`. The name stands for _Type Library Import_, and that’s pretty much what the process does. It is included in the .NET Framework SDK, and you might find it convenient to extend the `PATH` environment variable on your machine to include the `\bin` directory of the .NET Framework SDK.

`TlbImp` takes a COM DLL as its input and generates a .NET assembly DLL as its output. By default, the .NET assembly has the same name as the type library, which will — in the case of VB6 components — always be the same as the COM DLL. This means you have to explicitly specify a different output file. You do this by using the `/out:` switch. If you want to see what’s going on at each step in the process, then you should also specify the `/verbose` flag:

```
tlbimp MyCalculator.dll /out:MyCalculatorNet2.dll
```

Having converted your COM DLLs into .NET assemblies, you can now reference them in an application as you would any other .NET DLL.

## Late Binding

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

## An Example for Late Binding

For the sample being built in this chapter, let’s extend the calculator to a more generic framework that can feed inputs into a number of different calculation modules, rather than just the fixed one it currently implements. For this example, you’ll keep a table in memory of calculation ProgIDs and present the user with a combo box to select the correct one.

## The Sample COM Object

The first item to note with late binding is that you can only late bind to the default interface, which in this case is `MyCalculator2.MathCalc`. Fortunately, this component was developed as a standalone library, with no references to other interfaces.

## The Calculation Framework

For your generic calculation framework, you’ll create a new application in Visual Basic 2010 called CalcFrame. You will basically use the same dialog box as before, but with an extra combo box at the top of the form. This new layout is illustrated in Figure 28-7.

![](img/855329d412afe94041d9d66af91073f1_980_0.png)

FIGURE 28-7

The new combo box is called cmbCalculation. For this to work, you also need to disable the controls txtInput, btnAdd, btnCalculate, and btnReset until you know whether the selected calculation is valid. You'll need to access the properties of the new drop down and add two. Begin your application by importing the Reflection namespace, which you need for handling the application's late binding:

```
Imports System.Reflection
```

Once the form is in place, add a few member variables to the code of your application:

```
Public Class Form1
    Inherits System.Windows.Forms.Form

    Private mstrObjects() As String
    Private mobjObject As Integer
    Private mtyCalc As Type
    Private mobjCalc As Object
```

Code snippet from Form1

From there, add a few new lines to Form1_Load:

```
Private Sub Form1_Load(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles MyBase.Load

    mobjObject = 0
    AddObject("Mean", "MeanCalculator2.MeanCalc")
    AddObject("StdDev", "StddevCalculator.StddevCalc")
    If (mobjObject > 0) Then
        cmbCalculation.SelectedIndex = 0
    End If
End Sub
```

Code snippet from Form1

What you are doing here is building a list of calculations. When you're finished, you select the first one in the list. Let's take a look at that subroutine AddObject:

```
Private Sub AddObject(ByVal strName As String, ByVal strObject As String)
    cmbCalculation.Items.Add(strName)
    mobjObject = mobjObject + 1
    ReDim Preserve mstrObjects(mobjObject)
    mstrObjects(mobjObject - 1) = strObject
End Sub
```

The preceding code segment adds the calculation name to the combo box, and its ProgID to an array of strings. Neither of these is sorted, so you get a one-to-one mapping between them. Check out what happens when you select a calculation via the combo box:

```
Private Sub cmbCalculation_SelectedIndexChanged(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) _
    Handles cmbCalculation.SelectedIndexChanged
    Dim intIndex As Integer
    Dim bEnabled As Boolean
    intIndex = cmbCalculation.SelectedIndex
    mtyCalc = Type.GetTypeFromProgID(mstrObjects(intIndex))
    If (mtyCalc Is Nothing) Then
        mobjCalc = Nothing
        bEnabled = False
    Else
        mobjCalc = Activator.CreateInstance(mtyCalc)
        bEnabled = True
    End If
    txtInput.Enabled = bEnabled
    btnAdd.Enabled = bEnabled
    btnCalculate.Enabled = bEnabled
    btnReset.Enabled = bEnabled
End Sub
```

There are two key calls in this example. The first is to Type.GetTypeFromProgID. This takes the incoming ProgID string and converts it to a Type object. This process either succeeds or fails; if it fails, then you disable all the controls and let the user try again. If it succeeds, however, then you create an instance of the object described by the type. You do this in the call to the static method Activator.CreateInstance().

For this example, assume that the user has selected a calculation that you can successfully instantiate. What next? The user enters a number and clicks the Add button on the form:

```
Private Sub btnAdd_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnAdd.Click
    Dim objArgs() As Object
    objArgs = New Object(0) {CInt(txtInput.Text)}
    mtyCalc.InvokeMember("AddInput", BindingFlags.InvokeMethod, _
        Nothing, mobjCalc, objArgs)
    txtInput.Text = ""
End Sub
```

- The first parameter is the name of the method that you want to call: AddInput in this case. Therefore, instead of going directly to the location of the routine in memory, you ask the .NET runtime to find it for you.
