![](bbox=[0.183, 0.073, 0.843, 0.415])

FIGURE 19-9 The predefined styles of the Login control.

The appearance of the control is fully customizable through templates and style settings. All user-interface text messages are also customizable through properties of the class.

# The Programming Interface of the Control

The control is modularized, and each constituent part can be individually customized. The parts include the Username and Password text boxes, the Submit button, the button to create a new user, the Remember Me check box, and instructions with guidance to the user.

If you don't like the standard user interface of the control, you can define your own template too:

```
<asp:login runat="server" id="MyLoginForm">
    <layouttemplate>
        ...
    </layouttemplate>
</asp:login>
```

Your template can include new elements, and you can recycle default components. To do the latter, you should use the same ID for the controls as in the default template. To simplify this operation, right-click on the control in the Visual Studio designer, choose Convert To Template, and switch to the Source view. The markup you see is the default template of the control expressed as ASP.NET code. Use it as a starting point for creating your own template.