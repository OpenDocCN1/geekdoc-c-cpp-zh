> > Tip You can use the guide lines displayed by the Design View window to help align controls. (The guide lines are displayed after you drop the control on the form.)

6. In the XAML pane, change the Name property of the text box to firstName, as shown here in bold type:

<TextBox ... Name="firstName" .../>

7. Add a second Label control to the form. Place it to the right of the firstName text box. In the XAML pane, modify the Content property to change the text for the label to Last Name.

8. Add another TextBox control to the form, and position it to the right of the Last Name label. In the XAML pane, change the Name property of this text box to lastName.

9. Add a third Label control to the form, and place it directly under the First Name label. In the XAML pane, change the text for the label to Tower.

10. Add a ComboBox control to the form. Place it under the firstName text box and to the right of the Tower label. In the XAML pane, change the Name property of this combo box to towerNames.

11. Add a CheckBox control to the form. Place it under the lastName text box and to the right of the towerNames combo box. In the XAML pane, change the Name property of the check box isCaptain, and change the text displayed by this check box to Captain.

12. Add a fourth Label to the form, and place it under the Tower label. In the XAML pane, change the text for this label to Member Since.

13. In the Toolbox, expand the Controls section. Add a DatePicker control to the form, and place it under the towerNames combo box. Change the Name property of this control to memberSince.

14. Add a GroupBox control from the Controls section of the Toolbox to the form, and place it under the Member Since label. In the XAML pane, change the Name property of the group box to yearsExperience and change the Header property to Experience. The Header property changes the label that appears on the form for the group box. Set the Height property to 200.

15. Add a StackPanel control to the form. In the XAML pane, set the Margin property of this control to "0,0,0,0". Remove the values for all the other properties apart from the Name property. The code for the StackPanel control should look like this:

```
<StackPanel Margin="0,0,0,0" Name="stackPanel1" />
```