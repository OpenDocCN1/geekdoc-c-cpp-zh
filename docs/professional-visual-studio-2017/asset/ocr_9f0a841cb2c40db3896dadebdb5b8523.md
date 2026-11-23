Alternatively, when all controls are the same size, you can simply ensure they are still selected and resize the group at the same time with the mouse.

You can perform automatic alignment of multiple controls in the same way. First, select the item whose border should be used as a base, and then select all the other elements that should be aligned with it. Next, select Format . Align, and choose which alignment should be performed. In this example, the Label controls have all been positioned with their right edges aligned. This could have been done using the guidelines, but often it's easier to use this mass alignment option.

Two other handy functions are the horizontal and vertical spacing commands. These automatically adjust the spacing between a set of controls according to the particular option you have selected.

# Tab Order and Layering Controls

Many users find it faster to use the keyboard rather than the mouse when working with an application, particularly those that require a large amount of data entry. Therefore it is essential that the cursor moves from one field to the next in the expected manner when the user presses the Tab key.

By default, the tab order is the same as the order in which controls were added to the form. Beginning at zero, each control is given a value in the `TabIndex` property. The lower the `TabIndex`, the earlier the control is in the tab order.

NOTE
If you set the `TabStop` property to False, the control will be skipped over when the Tab key is pressed, and there will be no way for a user to set its focus without using the mouse. Some controls can never be given the focus, such as a Label. These controls still have a `TabIndex` property; however, they are skipped when the Tab key is pressed.

Visual Studio provides a handy feature to view and adjust the tab