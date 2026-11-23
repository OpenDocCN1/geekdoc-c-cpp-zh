> If you try to dock multiple controls to the same edge, Windows Forms must decide how to break the tie. Precedence is given to controls in reverse z-order. That is, the control that is furthest back in the z-order will be the first control next to the edge. If you dock two controls to the same edge and want to switch them, then right-click the control you want docked first and select Send to Back.

If you want a gap between the edge of your form and the docked controls, set the DockPadding property of the parent control. You can set a different value for each of the four directions (Left, Right, Top, Bottom); and you can set all four properties to the same value using the All setting.

# Anchoring

Anchoring is similar to docking except that you can specifically define the distance that each edge of your control will maintain from the edges of a parent. To see it in action, add a button to the form in the docking example. The result should look like what is shown in Figure 14-9.

Dropping down the Anchor property of the button gives you the graphic shown in Figure 14-10.

The four rectangles surrounding the center box enable you to toggle the anchor settings of the control. Figure 14-10 shows the default anchor setting for Top, Left for all controls.

When the setting is on (dark gray), the edge of the control maintains its original distance from the edge of the parent as the parent is resized. If you set the anchor to two opposing edges (such as the left and right edges), the control stretches to accommodate this, as shown in Figure 14-11.

![](bbox=[0.09, 0.49, 0.31, 0.57])

![](bbox=[0.36, 0.49, 0.49, 0.57])

![](bbox=[0.54, 0.49, 0.88, 0.57])

One of the most common uses of anchoring is to set the Anchor property for buttons in the lower-right portion of a form. Setting the Anchor property of a button to Bottom, Right causes the button to maintain a constant distance from the bottom-right corner of the form.

You can also set the Anchor property in code. The most common scenario for this would be for a control created on-the-fly. To set the Anchor property in code, you must add the anchor styles for all the sides to which you need to anchor. For example, setting the Anchor property to Bottom, Left would require a line of code like this:

```
MyControl.Anchor = Type(AnchorStyles.Bottom + AnchorStyles.Right, AnchorStyles)
```

# Sizable Containers

Early versions of Windows Forms used the Splitter control to allow resizing of containers. This control is still available in Windows Forms 2.0 but it doesn’t appear by default in the Toolbox. In its place is a replacement control, SplitContainer, that provides the same functionality with less work on your part.

A single SplitContainer acts much like two panels with an appropriately inserted Splitter. You can think of it as a panel with two sections separated by a movable divider so that the relative sizes of the sections can be changed by a user.

To use a SplitContainer, simply drop it on a form, resize it, and position the draggable divider to the appropriate point. If you want the divider to be horizontal instead of vertical, you change the Orientation property. Then you can place controls in each subpanel in any way you like. It is common to insert a control such as a TreeView or ListBox, and then dock it to its respective subpanel. This enables users to resize such