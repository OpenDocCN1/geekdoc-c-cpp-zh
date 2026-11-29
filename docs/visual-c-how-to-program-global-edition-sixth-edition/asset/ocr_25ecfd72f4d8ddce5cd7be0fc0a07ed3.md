The event handlers for the four Buttons are located in lines 18–39. Lines 20, 26, 32 and 38 change the text of messageLabel to indicate which Button the user pressed.

# 14.7 CheckBoxes and RadioButtons

C# has two types of state buttons that can be in the on/off or true/false states—CheckBoxes and RadioButtons. Like class Button, classes CheckBox and RadioButton are derived from class ButtonBase.

# 14.7.1 CheckBoxes

A CheckBox is a small square that either is blank or contains a check mark. When the user clicks a CheckBox to select it, a check mark appears in the box. If the user clicks the CheckBox again to deselect it, the check mark is removed. You also can configure a CheckBox to toggle between three states (checked, unchecked and indeterminate) by setting its ThreeState property to true. Any number of CheckBoxes can be selected at a time. A list of common CheckBox properties and a common event appears in Fig. 14.25.

| CheckBox properties and an event | Description |
| :--- | :--- |
| **Common Properties** | |
| Appearance | By default, this property is set to Normal, and the CheckBox displays as a traditional check box. If it's set to Button, the CheckBox displays as a Button that looks pressed when the CheckBox is checked. |
| Checked | Indicates whether the CheckBox is checked (containing a check mark) or unchecked (blank). This property returns a bool value. The default is false (unchecked). |
| CheckState | Indicates whether the CheckBox is checked or unchecked with a value from the CheckState enumeration (Checked, Unchecked or Indeterminate). Indeterminate is used when it's unclear whether the state should be Checked or Unchecked. When CheckState is set to Indeterminate, the CheckBox is usually shaded. |
| Text | Specifies the text displayed to the right of the CheckBox. |
| ThreeState | When this property is true, the CheckBox has three states—checked, unchecked and indeterminate. By default, this property is false and the CheckBox has only two states—checked and unchecked. When true, Checked returns true for both the checked and indeterminate states. |
| **Common Event** | |
| CheckedChanged | Generated any time the Checked or CheckState property changes. This is a CheckBox's default event. When a user double clicks the CheckBox control in design view, an empty event handler for this event is generated. |

Fig. 14.25 | CheckBox properties and an event.