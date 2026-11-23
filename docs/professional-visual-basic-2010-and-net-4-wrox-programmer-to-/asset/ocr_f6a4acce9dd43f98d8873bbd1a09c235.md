![](bbox=[0.146, 0.083, 0.806, 0.477])

# FIGURE 28-7

The new combo box is called cmbCalculation. For this to work, you also need to disable the controls txtInput, btnAdd, btnCalculate, and btnReset until you know whether the selected calculation is valid. You'll need to access the properties of the new drop down and add two. Begin your application by importing the Reflection namespace, which you need for handling the application's late binding:

Imports System.Reflection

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

    mobjObject = "Mean"
    mCalcCalculator2.MeanCalc(")
    AddObject("StdDev", "StddevCalculator.StddevCalc")
    If (mobjObject > 0) Then
        cmbCalculation.SelectedIndex = 0
    End If
End Sub
```

Code snippet from Form1