
```
Else
    ErrorProvider1.SetError(UserNameTextBox, "")
    End If
End If
Private Sub PasswordTextBox_Validating(ByVal sender As Object, _
    ByVal e As System.ComponentModel.CancelEventArgs) _
    Handles PasswordTextBox.Validating
    If PasswordTextBox.Text = "" Then
        ErrorProvider1.SetError(PasswordTextBox, "Password cannot be blank")
    Else
        ErrorProvider1.SetError(PasswordTextBox, "")
    End If
End Sub
```

Code snippet from Data_Validation

Run the program and then tab between the controls without entering any text to get the error message.
You'll see an icon blink next to each of the 'TextBox' controls; and if you hover over an error icon, you'll
see the appropriate error message.

There is also a Validated event that fires after a control's Validating event. It can be used, for example,
to do a final check after other events have manipulated the contents of the control.

## The CausesValidation Property

The CausesValidation property determines whether the control will participate in the validation events on
the form. A control with a CausesValidation setting of True (it is True by default) has two effects:

- The control's Validating/Validated events fire when appropriate.
- The control triggers the Validating/Validated events for other controls.

It is important to understand that the validation events fire for a control not when the focus is lost but when
the focus shifts to a control that has a CausesValidation value of True.

To see this effect, set the CausesValidation property of the Password text box in your application to
False (be sure to leave it True for the User ID and OK button). When you run the program, tab off the
User ID text box and again to the OK button. Notice that it isn't until the focus reaches the OK button that
the validating event of the User ID text box fires. Also notice that the validation effect of the Password field
never fires.

Ultimately, if you determine that the control is not valid, you need to specify what happens. That may
include setting the focus to the control that needs attention (as well as indicating the error with an
ErrorProvider).

## Toolbars and the ToolStrip Control

Earlier versions of Windows Forms (prior to 2.0) had a control named Toolbar, but this has been
superseded by the ToolStrip control in Windows Forms 2.0. ToolStrip has many improvements. It
supports movement to sides of a form other than the place where it was laid out, and you have much more
flexibility in placing items on the toolbar. It also integrates better with the IDE to assist in creating toolbars
and manipulating the many settings available.

The ToolStrip does not sit alone on a form. When a ToolStrip is dragged onto a form, the container that
actually sits on the form is called a RaftingContainer. This container handles the positioning so that the
toolbar created by a ToolStrip can be dragged to other parts of the form.

The ToolStrip sits inside the RaftingContainer and is the container for toolbar elements. It handles the
sizing of the toolbar, movement of toolbar elements, and other general toolbar functions.

The items on the toolbar must be from a set of controls specially designed to serve as toolbar items. All
of these items inherit from the ToolStripItem base class. The controls available for toolbar items are
described in Table 14-5.

## TABLE 14-5: Controls Available for Inclusion in a ToolStrip Control

| CONTROL | DESCRIPTION |
| :--- | :--- |
| ToolStripButton | Replicates the functionality of a regular Button for a toolbar |
| ToolStripLabel | Replicates the functionality of a regular Label for a toolbar |
| ToolStripSeparator | A visual toolbar element that displays a vertical bar to separate other groups of elements (no user interaction). |
| ToolStripComboBox | Replicates the functionality of a regular ComboBox for a toolbar. This item must be contained within a ToolStripControlHost (see below). |
| ToolStripTextBox | Replicates the functionality of a regular TextBox for a toolbar. This item must be contained within a ToolStripControlHost (see below). |
| ToolStripControlHost | A hosting container for other controls that reside on a ToolStrip. It can host any of the following controls: ToolStripComboBox, ToolStripTextBox, other Windows Forms controls, or user controls. |
| ToolStripDropDownItem | A hosting container for toolbar elements that feature drop-down functionality. It can host a ToolStripMenuItem, a ToolStripControlHost, or a ToolStripDropDownButton. |
| ToolStripDropDownButton | A button that supplies drop-down functionality. Clicking the button shows a list of options from which the user can select the one desired. This item is used when the user needs to select from a group of options, none of which is used a large majority of the time. |
| ToolStripSplitButton | A combination of a regular button and a drop-down button. This item is often used when there is a frequently used option to click but you also need to offer users other options that are less frequently used. |
| ToolStripMenuItem | A selectable option displayed on a menu or context menu. This item is typically used with the menu controls that inherit from the ToolStrip, discussed later in this chapter in the section “Menus.” |

Note that almost any control can be hosted on a toolbar using the ToolStripControlHost. However, for buttons, text boxes, labels, and combo boxes, it is much easier to use the ToolStrip version instead of the standard version.

## Creating a ToolStrip and Adding Toolbar Elements

Try an example to see how to build a toolbar using the ToolStrip control. Create a new Windows application. Add a ToolStrip control to the blank Form1 that is included with the new project. Make the form about twice its default width so that you have plenty of room to see the ToolStrip as you work on it.

The ToolStrip is positioned at the top of the form by default. It does not contain any elements, although if you highlight the ToolStrip control in the component tray, a “menu designer” will appear in the ToolStrip.

The easiest way to add multiple elements to the ToolStrip is to use the Items Collection Editor for the ToolStrip. Highlight the ToolStrip in the component tray and click the button in the Properties window for the Items property. You’ll see the Items Collection Editor as a dialog, as shown in Figure 14-22.

![](img/855329d412afe94041d9d66af91073f1_606_0.png)

FIGURE 14-22

The drop-down in the upper-left corner contains the different types of items that can be placed on the toolbar. The names in the drop-down are the same as the names in the table of controls except that the “Tooltip” prefix is not present. Add one each of the following types, with the setting specified:

- Button — Set the Text property to Go. Set the DisplayStyle property to Text.
- ComboBox — Leave the Text property blank. Set DropDownStyle to DropDownList. Open the Items dialog and add the names of some colors.
- SplitButton — Set the Text property to Options. Set the DisplayStyle property to Text.
- TextBox — Leave the Text property blank.

Click OK. The ToolStrip on the design surface will look like the one shown in Figure 14-23.

You can now handle events on any of these toolbar elements the same way you would any other controls. You can double-click to get a Click event routine or access the event routines through the drop-downs in the Code Editor.

To make the ToolStrip more dynamic, it must be embedded in a ToolStripContainer. You can do that manually by dragging one over and putting the ToolStrip in it, but it’s easier to click the smart tag on the ToolStrip and then select Embed in ToolStripContainer. This causes a surface for the ToolStripContainer to appear on your form. Set the Dock property for the ToolStripContainer to Fill and it will provide a surface for the ToolStrip that includes all four edges of the form.

![](img/855329d412afe94041d9d66af91073f1_607_0.png)

Run your program. Using the mouse, grab the dotted handle on the far left edge of the toolbar. If you drag this to the right, then the toolbar will be repositioned. If you drag it to other positions on the form, then the entire toolbar will dock to different edges of the form.

## Allowing Users to Move Toolbar Elements

By default, the AllowItemReorder property of the ToolStrip is set to False. If you change that to True, then the elements on the toolbar can be moved around in relation to one another (reordered) at runtime.

Change the AllowItemReorder property to True for the ToolStrip and run your program again. Hold down the Alt key and drag elements on the toolbar around. They will assume new positions on the toolbar when you drop them.

## Creating a Standard Set of Toolbar Elements

If you need a toolbar that has the typical visual elements for cut, copy, paste, and so on, it is not necessary to create the elements. The designer will do it for you.

Create a new form in your project and drag a ToolStrip onto it. As before, it will be positioned at the top and will not contain any elements. With the ToolStrip highlighted in the component tray, click the Item property. Below the properties in the Properties window, a link named Insert Standard Items will appear. Click that link; elements will be inserted into the ToolStrip, making it look like the one shown in Figure 14-24.

![](img/855329d412afe94041d9d66af91073f1_607_1.png)

## Menus

Menus are added to a form in Windows Forms 2.0 by dragging controls called MenuStrip or ContextMenuStrip onto your form. MenuStrip implements a standard Windows-style menu at the top of the form. ContextMenuStrip enables a pop-up menu with a right mouse button click.
