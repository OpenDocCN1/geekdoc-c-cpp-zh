
The Padding property is for the FlowLayoutPanel or other container control. When a control is embedded into a FlowLayoutPanel, the Padding.Left, Padding.Right, Padding.Top, and Padding.Bottom properties of the FlowLayoutPanel determine how far the control should be positioned from the inside edge of the container.

![](img/855329d412afe94041d9d66af91073f1_599_0.png)

You can see the Padding property in action by changing the Padding property for the FlowLayoutPanel in the previous example. If you set all Padding settings to 15 pixels, and reset the Margin property for the first button back to the default, then the form will look like what is shown in Figure 14-16 in the visual designer.

Notice that all the controls in the FlowLayoutPanel are now at least 15 pixels from the edges.

The Padding property is also applicable to other container controls if the contained controls have their Dock property set. If the settings for Padding are not zero, then a docked control will be offset from the edge of the container by the amount specified by the Padding property.

## TableLayoutPanel Control

Another control that uses dynamic layout of child controls is the TableLayoutPanel. This control consists of a table of rows and columns, resulting in a rectangular array of cells. You can place one control in each cell. However, that control can itself be a container, such as a Panel or FlowLayoutPanel.

You can control the dimensions of the columns and rows by setting some key properties. For columns, set the number of columns with the ColumnCount property, and then control each individual column with the ColumnStyles collection. When you click the button for the ColumnStyles collection, you get a designer window that enables you to set two key properties for each column: SizeType and Width.

SizeType can be set to one of the following enumerations:

- Absolute — Sets the column width to a fixed size in pixels
- AutoSize — Indicates that the size of the column should be managed by the TableLayoutPanel, which allocates width to the column depending on the widest control contained in the column
- Percent — Sets what percentage of the TableLayoutPanel to use for the width of the column

The Width property is only applicable if you do not choose a SizeType of AutoSize. It sets either the number of pixels for the width of the column (if the SizeType is Absolute) or the percentage width for the column (if the SizeType is Percent).

Similarly, for rows, there is a RowCount property to set the number of rows, and a RowStyles collection to manage the size of the rows. Each row in RowStyles has a SizeType, which works the same way as SizeType does for columns except that it manages the height of the row instead of the width of a column. The Height property is used for rows instead of a Width property, but it works in a corresponding way. Height is either the number of pixels (if SizeType is Absolute) or a percentage of the height of the TableLayoutPanel (if SizeType is Percent). If SizeType is AutoSize, then a row is sized to the height of the tallest control in the row.

An advanced UI layout technique is to first create a TableLayoutPanel, and then embed a FlowLayoutPanel in some of the cells of the TableLayoutPanel. This enables several controls to be contained in a cell and repositioned as the size of the cell changes.

A step-by-step example of using a TableLayoutPanel with an embedded FlowLayoutPanel is included in the next chapter in the section “Creating a Composite UserControl.”

## Panel and GroupBox Container Controls

Of course, not all applications need the dynamic layout of the containers just discussed. Windows Forms includes two controls that are static containers, in which the positions and layout of the contained controls are not adjusted at all.

These two containers, which have only minor differences, are the GroupBox control and the Panel control.

These two controls are similar in the following ways:

- They can serve as a container for other controls.
- If they are hidden or moved, then the action affects all the controls in the container.

The GroupBox control always has a border, and it can have a title, if needed. The border is always set the same way. Figure 14-17 shows a form with a GroupBox control containing three RadioButton controls.

The Panel control has three major differences from the GroupBox control:

- It has options for displaying its border in the BorderStyle property, with a default of no border.
- It has the capability to scroll if its AutoScroll property is set to True.
- It cannot set a title or caption.

Figure 14-18 shows a form containing a Panel control with its BorderStyle property set to FixedSingle, with scrolling turned on by setting AutoScroll to True, and with a CheckedListBox that is too big to display all at once (which forces the panel to show a scrollbar).

![](img/855329d412afe94041d9d66af91073f1_600_0.png)

![](img/855329d412afe94041d9d66af91073f1_600_1.png)

## Extender Providers

Windows Forms has a family of components that can only be used in association with visual controls. These components are known as *extender providers*. They work with the Visual Studio IDE to cause new properties to appear in the Properties window for controls on the form.

Extender providers have no visible manifestation except in conjunction with other controls, so they appear in the component tray. The three extender providers available with Windows Forms 2.0 are the HelpProvider, the ToolTip, and the ErrorProvider. All three work in basically the same way. Each extender provider implements the properties that are “attached” to other controls. The best way to see how this works is to go through an example, so let’s do that with a ToolTip component.

## ToolTip

The ToolTip is the simplest of the built-in extender providers. It adds just one property to each control: ToolTip on ToolTip1 (assuming the ToolTip control has the default name of ToolTip1). This property works in very much the same way the ToolTipText property works in VB6, and in fact replaces it.

To see this in action, create a Windows Forms application. On the blank Form1 that is created for the project, place a couple of buttons. Take a look at the Properties window for Button1. Notice that it does not have a ToolTip property of any kind.

Drag over the ToolTip control, which will be placed in the component tray. Go back to the Properties window for Button1. A property named ToolTip on ToolTip1 is now present. Set any string value you like for this property.

Run the project and hover the mouse pointer over Button1. You will see a ToolTip containing the string value you entered for the ToolTip on ToolTip1 property.

Other properties of the ToolTip component enable you to control other characteristics of the ToolTip, such as the initial delay before the ToolTip appears.

New in Windows Forms 2.0 is the capability to change the shape of ToolTips to a “balloon.” This is done by setting the IsBalloon property of the ToolTip component to True. Instead of a hovering rectangular ToolTip, the ToolTip has a rounded rectangular outline with a pointer to the control it is associated with, not unlike the dialog balloons in a comic strip. Figure 14-19 shows an example.

![](img/855329d412afe94041d9d66af91073f1_600_2.png)

## HelpProvider

The HelpProvider enables controls to have associated context-sensitive help available by pressing F1. When a HelpProvider is added to a form, all controls on the form get the new properties shown in Table 14-3, which show up in the controls’ Properties window.

### TABLE 14-3: Properties of the HelpProvider Component

| PROPERTY | USAGE |
| :--- | :--- |
| HelpString on HelpProvider1 | Provides a pop-up ToolTip for the control when F1 is pressed while the control has the focus. If the HelpKeyword and HelpNavigator properties (described later) are set to provide a valid reference to a help file, then the HelpString value is ignored in favor of the help file information. |
| HelpKeyword on HelpProvider1 | Provides a keyword or other index to use in a help file for context-sensitive help for this control. The HelpProvider1 control has a property that indicates which help file to use. This replaces the HelpContextID property in VB6. |
| HelpNavigator on HelpProvider1 | Contains an enumerated value that determines how the value in HelpKeyword is used to refer to the help file. There are several possible values for displaying elements such as a topic, an index, or a table of contents in the help file. |
| ShowHelp on HelpProvider1 | Determines whether the HelpProvider control is active for this control |

Filling in the HelpString property immediately causes the control to provide ToolTip help when F1 is pressed while the control has the focus. The HelpProvider control has a property to point to a help file (either an HTML help file or a Win32 help file), and the help topic in the HelpTopic property points to a topic in this file.

## ErrorProvider

The ErrorProvider component presents a simple, visual way to indicate to a user that a control on a form has an error associated with it. The added property for controls on the form when an ErrorProvider is used is called Error on ErrorProvider1 (assuming the ErrorProvider has the default name of ErrorProvider1). Setting this property to a string value causes the error icon to appear next to a control. In addition, the text appears in a ToolTip if the mouse hovers over the error icon.

Figure 14-20 shows a screen with several text boxes, one of which has an error icon next to it (with a ToolTip). The error icon and ToolTip are displayed and managed by an ErrorProvider.

![](img/855329d412afe94041d9d66af91073f1_601_0.png)

### FIGURE 14-20

The ErrorProvider component’s default icon is a red circle with an exclamation point. When the Error property for the text box is set, the icon blinks for a few moments, and hovering over the icon causes the ToolTip to appear. Writing your own code to set the Error property is explained in the section “Working with Extender Providers in Code.”

## Properties of Extender Providers

In addition to providing other controls with properties, extender providers also have properties of their own. For example, the ErrorProvider has a property named BlinkStyle. When it is set to NeverBlink, the blinking of the icon is stopped for all controls affected by the ErrorProvider.

Other properties of the ErrorProvider enable you to change things such as the icon used and where the icon appears in relation to the field containing the error. For instance, you might want the icon to appear on the left side of a field instead of the default right side. You can also have multiple error providers on your form. For example, you might wish to give users a warning, rather than an error. A second error provider with a yellow icon could be used for this feature.
