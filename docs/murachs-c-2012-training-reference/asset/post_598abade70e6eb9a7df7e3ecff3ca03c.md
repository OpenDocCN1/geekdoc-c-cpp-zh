
## A ToolStrip with the standard items

![](img/02fb839fef7d0d6dbcc9389ed7c298da_770_0.png)

## A ToolStrip with two custom buttons

![](img/02fb839fef7d0d6dbcc9389ed7c298da_770_1.png)

## The Items Collection Editor dialog box for a ToolStrip

![](img/02fb839fef7d0d6dbcc9389ed7c298da_770_2.png)

## Description

- To create a toolbar, add a ToolStrip control to a form. By default, the toolbar is docked at the top of the form below the menus and reaches across the width of the form.
- To insert the standard items shown above, select the Insert Standard Items command from the ToolStrip control's smart tag menu.
- To display the Items Collection Editor dialog box for a toolbar, select the Edit Items command from the smart tag menu for the ToolStrip control. You can use this dialog box to add buttons to the toolbar and to set the properties for those buttons.
- To include an image on a button, you can use the Image property for the button to display a dialog box that lets you specify an image file for the button. This dialog box works with most modern image file formats including gif, jpg, bmp, wmf, and png.
- To specify the text that's displayed when the user points to the button with the mouse (called a tool tip), you can enter the text in the Text property for the button. This automatically sets the ToolTipText property for the button.

## How to write code that works with toolbars

After you create the toolbars for a form, you need to add the code that makes them work. To do that, you can code event handlers like those in figure 24-9.

The first example handles the Click event of the Future Value button on the toolbar. This event handler uses the PerformClick method of the New Future Value menu item to execute that event handler. That way, you don’t have to duplicate the code that creates and displays the form.

The second example shows or hides a toolbar. In this case, a View menu has been added to the main menu, and this menu contains a single menu item named mnuToolbar. This item uses a check mark to indicate whether the toolbar is displayed. Each time you click on a menu item like this, a checked item should become unchecked and vice versa, and the toolbar, which is named tlbMain, should be hidden or displayed accordingly.

The code for the Click event of this menu item uses the Checked property of the menu item to determine if the toolbar is currently displayed. If it is, this method sets this property to false to remove the check mark, and it sets the Visible property of the toolbar to false so it’s hidden. Conversely, if the Checked property of the menu item is false, it’s set to true so a check mark is displayed, and the Visible property of the toolbar is set to true so the toolbar is displayed.

Another way to code this handler is like this:

```
mnuToolbar.Checked = !mnuToolbar.Checked;
tlbMain.Visible = !tlbMain.Visible;
```

Here, the Not operator (!) is used to reverse the values of the menu item’s Checked property and the toolbar’s Visible property. Although this code isn’t as easy to follow as the code in this figure, this type of code is commonly used.

## Code for the Click event of a button on a ToolStrip

```
private void btnFutureValue_Click(object sender, EventArgs e)
{
    mnuNewFutureValue.PerformClick();
}
```

## A View menu that shows or hides the toolbar

![](img/02fb839fef7d0d6dbcc9389ed7c298da_772_0.png)

## Code that shows or hides a toolbar depending on a menu selection

```
private void mnuToolbar_Click(object sender, System.EventArgs e)
{
    if (mnuToolbar.Checked == true)
    {
        mnuToolbar.Checked = false;
        tlbMain.Visible = false;
    }
    else if (mnuToolbar.Checked == false)
    {
        mnuToolbar.Checked = true;
        tlbMain.Visible = true;
    }
}
```

## Description

- You use the Click event of a button in a toolbar to respond to the user clicking on that button.
- You can use the Checked property of a menu item to work with the check mark that's displayed to the left of the item.
- You can use the Visible property of a control to show or hide the control.

## How to add help information

Because Windows Forms applications use the standard Windows interface, users who are already familiar with other Windows applications should quickly adapt to these applications. In addition, you should try to design and develop each application so it is as easy to use as is practical. Nevertheless, almost all applications can benefit from the addition of at least a minimum amount of help information.

One way to add help information to a form is to add a Help menu. Then, you can add items to that menu for various topics. When the user selects one of these items, you can display a dialog box with the appropriate information. You can also add help information to a form by using tool tips and context-sensitive help.

## How to add tool tips

Earlier in this chapter, you learned how to add tool tips to toolbar buttons. In addition, you can add tool tips to each control on a form and to the form itself. Figure 24-10 shows how.

To add tool tips, you add a ToolTip control to the form. Then, a ToolTip property becomes available for the form and each of its controls. This property is listed in the Properties window along with the other properties of the form or control. You can set this property to the text you want displayed when the user places the mouse pointer over the form or control. In this figure, for example, the tool tip for the Initial Cost text box on the Depreciation form describes the value that should be entered.

## How to add context-sensitive help

If you want to display help information that's more extensive than what you would normally display in a tool tip, you can use the HelpProvider control. This control lets you provide context-sensitive help for a form or control. Then, the user can display the help for the control that has the focus by pressing the F1 key. If help text isn't provided for that control, the help text for the form is displayed if it's provided.

To specify the help text for a form or control, you use the HelpString property that becomes available when you add a HelpProvider control to the form. In this figure, for example, the Depreciation form shows some context-sensitive help that describes the function of the form.

## A tool tip

![](img/02fb839fef7d0d6dbcc9389ed7c298da_774_0.png)

## Context-sensitive help

![](img/02fb839fef7d0d6dbcc9389ed7c298da_774_1.png)

## How to work with a tool tip

- A tool tip is a brief description of a control that’s displayed automatically when you place the mouse pointer over that control.
- To create tool tips for a form, add a ToolTip control to the form. A control named toolTip1 will appear in the Component Designer tray at the bottom of the window.
- The ToolTip control makes a property named “ToolTip on toolTip1” available for each control on the form and for the form itself. You can enter the text for the tool tip in this property.

## How to work with context-sensitive help

- To provide context-sensitive help for a form or control, add a HelpProvider control to the form. A control named helpProvider1 will appear in the Component Designer tray at the bottom of the window. This control makes several additional properties available for the form and each control it contains.
- To display a text string when the user presses the F1 key for the control that has the focus, enter the text for the “HelpString on helpProvider1” property of the control.
- You can also enter help text for the HelpString property of the form. Then, that text is displayed at the location of the mouse pointer if a help string isn’t specified for the control that has the focus.
- When you enter text for the “HelpString on helpProvider1” property, the “ShowHelp on helpProvider1” property automatically changes from false to true.

## Perspective

Now that you've completed this chapter, you have the basic skills for developing applications that use single-document or multiple-document interfaces. In addition, you learned how to add menus, toolbars, and help information to an application. With just those skills, you should be able to create applications with professional user interfaces. You should also be able to figure out how to add other enhancements to your interfaces.

## Terms

- single-document interface (SDI)
- startup form
- multiple-document interface (MDI)
- parent form
- child form
- tab
- page
- menu
- menu item
- toolbar
- tool tip
- context-sensitive help

## Exercise 24-1 Create the SDI application

In this exercise, you'll create the SDI version of the Financial Calculations application that's presented in this chapter.

## Open the project and adjust the startup form

- 1. Open the FinancialCalculations project in the C:\C# 2012\Chapter 24\FinancialCalculationsSDI folder. This project contains the beginning of a startup form named frmMain.
- 2. Open the Designer window for the startup form, select the PictureBox control, and note how the Image property in the Properties window is set. Then, delete this setting and note that the image in the PictureBox control is gone. To restore this image, select the Choose Image command from the PictureBox's smart tag menu to open the Select Resource dialog box. Then, find the file named Murach logo in the FinancialCalculationsSDI folder, and complete the dialog boxes.
- 3. Select the text box that contains “Financial Calculations” in a larger than normal font size. Then, click on the plus sign before the Font property in the Properties window, and change the font name to Times New Roman, change the font size to 15, and turn italics on.

## Add existing forms from other projects

- 4. Use the Add Existing Item dialog box to add the frmFutureValue.cs and Validator.cs files in the C:\C# 2012\Chapter 24\FutureValue\FutureValue folder to your project.
- 5. Use the Add Existing Item dialog box to add the frmDepreciation.cs file in the C:\C# 2012\Chapter 24\Depreciation\Depreciation folder to your project.
