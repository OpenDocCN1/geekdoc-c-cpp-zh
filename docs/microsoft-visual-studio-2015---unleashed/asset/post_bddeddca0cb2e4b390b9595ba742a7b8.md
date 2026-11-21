
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1003_0.png)

FIGURE 20.8 Reacting to a form resize.

Every form object has a resize event that fires whenever the form boundary size changes (most commonly as the result of a user dragging the form's border to increase or decrease the size of the form). Because every control has positioning properties such as Top, Left, Height, and Width, you could implement a brute-force approach to achieving the form shown in Figure 20.8. By writing several lines of code for each control, you can manually move or redimension the controls in response to the form size and the position of the other controls. But this approach is tedious at best and results in brittle code that has to be touched every time the layout and placement of controls are tweaked.

Thankfully, the Visual Studio Windows Forms Designer, in conjunction with some standard control properties, enables you to take all the common resize optimizations into account during the layout of the form. By anchoring and docking your controls, you can dictate their position relative to one another and to their position within the borders of the form.

## Anchoring

Anchoring, as its name implies, is the concept of forcing a control's left, top, right, or bottom border to maintain a static, anchored position within the borders of the form. For instance, anchoring a label control to the top and left of a form (this is the default) causes the label to maintain its exact position regardless of how the form is resized. Each control's Anchor property can be set to any combination of Top, Left, Bottom, and Right. The control's property browser provides a convenient property editor widget, shown in Figure 20.9, which graphically indicates the sides of the control that are anchored.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1004_0.png)

FIGURE 20.9 Setting the Anchor property.

Anchoring opposite sides of a control has an interesting effect. Because each side must maintain its position relative to the sides of the form, the control itself stretches either vertically or horizontally depending on whether the Top and Bottom or Right and Left anchors have been set. In fact, this is the exact behavior you want with the text box: you want its width and height to adjust whenever the form is resized. By anchoring all sides of the control, you get the behavior shown with the TextBox control in Figure 20.8; the control has automatically adjusted its dimensions (by stretching both horizontally and vertically) with no code required from the developer.

> **Note**
> By default, controls are typically anchored on their top and left sides. You might be wondering what happens if no anchors are specified at all. In that case, the control maintains its exact position regardless of form resize actions. This is, in effect, the same behavior as top and left anchors would have because forms have their top-leftmost points as their “origin.”

Anchoring also solves the positioning problem with the OK and Cancel buttons. If you change their Anchor properties to Bottom, Right, they anchor themselves to the bottom right of the form, which is consistent with their recommended placement on a form. Because you aren’t anchoring opposing sides of the control, you aren’t forcing the buttons to resize; the buttons are merely repositioned to keep station with the right and bottom edge of the form. Contrast this with the anchoring performed for the text box: because you anchored all sides, you are not only keeping a uniform border between the edge of the text box and the form but also causing the text box to stretch itself in both dimensions.

## Docking

For the simple form in Figure 20.8, you can implement most of your layout logic using the Anchor property. But if you refer to the overall plan for the CSR screen (refer to Figure 20.1), you can see that you have some positioning needs that would be cumbersome to solve using anchors. For instance, the data entry region of the form should automatically expand vertically and horizontally to fill any space left between the list of requests, the status bar, and the command bar. This is where the concept of docking comes to the rescue. Docking is used either to stick a control to a neighboring control's edge or the form's edge or to force a control to fill all the available space not taken by other controls.

As with the Anchor property, the property browser provides a graphical tool to set a control's Dock property (shown in Figure 20.10).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1005_0.png)

## Control Auto Scaling

The Windows Forms engine supports the capability to dynamically adjust a control's dimensions to preserve its original design proportions. This capability is useful if the form or control is displayed at runtime on a system with different display characteristics (resolution, DPI, and so on) than the system the form or control was designed on.

A simple example of this occurs when an application that uses a reasonable 9-pt. font during design becomes almost unusable when displayed on a system whose default font size is larger. Because many UI elements auto-adjust based on the font of their displayed text (such as window title bars and menus), this can affect nearly every visual aspect of a form application.

Container controls (for example, those deriving from the ContainerControl class, including the Form class and UserControl among others) starting with .NET 2.0 support two properties that enable them to counter these issues automatically without a lot of developer intervention: AutoScale and AutoScaleDimensions. AutoScaleMode specifies an enumeration value indicating what the scaling process should use as its base reference (DPI or resolution). Table 20.2 shows the possible AutoScaleMode values.

| Value | Description |
|---|---|
| Dpi | Scale relative to the resolution (96 DPI, 120 DPI, and so on) |
| Font | Scale relative to the dimensions of the font being used |
| Inherit | Scale according to the base class AutoScaleMode value |
| None | No automatic scaling is performed |

TABLE 20.2 AutoScaleMode Enumeration Values

AutoScaleDimensions sets the dimensions (via a SizeF structure) that the control was originally designed to. This could refer to a font size or the DPI.

## Using Containers

Containers are .NET controls designed to hold other controls. You can use containers in conjunction with the Anchor and Dock control properties to create intricate design scenarios. Although there are various container controls, the ones most applicable to control layout are FlowLayoutPanel, TableLayoutPanel, and SplitContainer.

Both the TableLayoutPanel and the FlowLayoutPanel containers derive from the more generic Panel class. The Panel class provides high-level capabilities for grouping controls. This is beneficial from a placement perspective because you can aggregate a bunch of controls into one group by positioning them within a panel. This way, you can act on them as a group; for instance, disabling a panel control disables all its child controls. The TableLayoutPanel and FlowLayoutPanel build on that functionality by also providing the capability to dynamically affect the positioning of their child controls.

## The TableLayoutPanel

Consider a series of labels and text boxes for entering address information. They are typically arrayed in a column-and-row fashion. The TableLayoutPanel is ideal for implementing this behavior because it automatically forces the column and row assignment that you make for each of the controls. Figure 20.11 shows a series of Label and TextBox controls embedded within a TableLayoutPanel. Notice that resizing the form (and thus the panel, which is docked to fill the form interior) causes the panel’s controls to auto-adjust their alignment.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1007_0.png)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1007_1.png)

FIGURE 20.11 Using the TableLayoutPanel.

If an item within one of the cells extends beyond the cell's boundaries, it automatically overflows within the cell. This provides you with the same layout capabilities that HTML offers for web browser-based interfaces.

### Note

When a control is added to a TableLayoutPanel, it is decorated with five additional properties: Cell, Column, Row, ColumnSpan, and RowSpan. These properties can be used to change the control's row/column position within the layout panel at runtime. The ColumnSpan and RowSpan properties are used the same way as their namesakes in the HTML world. In .NET, controls that imbue other controls with additional properties are called extender providers.

## The FlowLayoutPanel

The FlowLayoutPanel has a simpler layout algorithm. Items are ordered either vertically or horizontally by wrapping control sets across rows or columns as needed. The two screens shown in Figure 20.12 illustrate the effect of resizing a flow layout panel containing a series of radio buttons.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1007_2.png)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1007_3.png)

FIGURE 20.12 The FlowLayoutPanel.
