# # How to add help information

Because Windows Forms applications use the standard Windows interface, users who are already familiar with other Windows applications should quickly adapt to these applications. In addition, you should try to design and develop each application so it is as easy to use as is practical. Nevertheless, almost all applications can benefit from the addition of at least a minimum amount of help information.

One way to add help information to a form is to add a Help menu. Then, you can add items to that menu for various topics. When the user selects one of these items, you can display a dialog box with the appropriate information. You can also add help information to a form by using tool tips and context-sensitive help.

# # How to add tool tips

Earlier in this chapter, you learned how to add tool tips to toolbar buttons. In addition, you can add tool tips to each control on a form and to the form itself. Figure 25-10 shows how.

To add tool tips, you add a ToolTip control to the form. Then, a ToolTip property becomes available for the form and each of its controls. This property is listed in the Properties window along with the other properties of the form or control. You can set this property to the text you want displayed when the user places the mouse pointer over the form or control. In this figure, for example, the tool tip for the Initial Cost text box on the Depreciation form describes the value that should be entered.

# # How to add context-sensitive help

If you want to display help information that's more extensive than what you would normally display in a tool tip, you can use the HelpProvider control. This control lets you provide *context-sensitive help* for a form or control. Then, the user can display the help for the control that has the focus by pressing the F1 key. If help text isn't provided for that control, the help text for the form is displayed if it's provided.

To specify the help text for a form or control, you use the HelpString property that becomes available when you add a HelpProvider control to the form. In this figure, for example, the Depreciation form shows some context-sensitive help that describes the function of the form.