All you need to do now is initialize the Caption property to On, and code up a handler for the mouse Click event:

```
```vb
Private Sub AxMagicButton1_ClickEvent(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles AxMagicButton1.ClickEvent
    AxMagicButton1.CtlState = CType(1 - AxMagicButton1.CtlState, Short)
    If (AxMagicButton1.CtlState = 0) Then
        AxMagicButton1.Caption = "OFF"
    Else
        AxMagicButton1.Caption = "ON"
    End If
End Sub
Code snippet from Form1
```
```

Note something slightly peculiar happening here. In the course of importing the control into .NET, the variable State mutated into CtlState. This is because there is already a class in the AxHost namespace called State, which is used to encapsulate the persisted state of an ActiveX control.

# ## Trying It All Out, Again

When you run this application, note that the control is in the ON position, as shown in Figure 28-15. If you click the control, it changes to the OFF position, as shown in Figure 28-16.

![](bbox=[0.095, 0.435, 0.435, 0.615])

![](bbox=[0.445, 0.435, 0.785, 0.615])

# ## USING .NET COMPONENTS IN THE COM WORLD

So far, this chapter has established, through a couple of examples, that you can use your COM legacy components within any of your .NET-based applications. You do not have to throw everything out _quite_ yet. Now it’s time to consider the opposite question: Can you run .NET components in the COM world?

Why on earth would you want to run .NET components in the COM world? It is not immediately obvious, in fact, because migration to .NET would almost certainly be application-led in most cases, rather than component-led. However, it is possible (just) to imagine a situation in which a particularly large application remains not based on .NET, while component development moves over to .NET. Let’s assume that’s the case for the next section. The technology is quite cool, anyway.

# ## A .NET Component

Let’s take a look at the .NET component. Here, you will implement an exact copy of the functionality created earlier with the MegaCalculator and SteamCalculator components, except you will use Visual Basic 2010, rather than VB6.