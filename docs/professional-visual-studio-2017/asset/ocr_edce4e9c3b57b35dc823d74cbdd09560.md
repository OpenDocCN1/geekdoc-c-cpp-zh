order of every control on a form. If you select View . Tab Order from the menu, the TabIndex values display in the designer for each control, as shown in Figure 13-10. In this example the TabIndex values assigned to the controls are not in order, which would cause the focus to jump all over the form as the Tab key is pressed.

![](bbox=[0.33, 0.21, 0.66, 0.4])

# FIGURE 13-10

You can click each control to establish a new tab order. When you finish, press the Esc key to hide the tab order from the designer. If more than one control on a form has the same TabIndex, the z-order is used to determine which control is next in the tab order. The z-order is the layering of controls on a form along the form’s z-axis (depth) and is generally only relevant if controls must be layered on top of each other. The z-order of a control can be modified using the Bring to Front and Send to Back commands under the Format . Order menu.

# Locking Control Design

When you’re happy with your form design, you will want to start applying changes to the various controls and their properties. However, in the process of selecting controls on the form, you may inadvertently move a control from its desired position, particularly if you’re not using either of the snap layout methods or if you have many controls that are being aligned with each other. Fortunately, Visual Studio 2017 provides a solution in the form of the Lock Controls command, available in the Format menu. When controls are locked, you can select them to change their properties, but you cannot use the mouse to move or resize them, or the form itself.