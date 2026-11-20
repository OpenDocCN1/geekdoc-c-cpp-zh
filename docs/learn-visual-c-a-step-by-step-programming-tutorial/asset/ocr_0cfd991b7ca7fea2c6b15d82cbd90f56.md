The DropDownStyle property has three different values. The values and their description are:

| Value | Description |
|---|---|
| DropDown | Text portion is editable; drop-down list portion. |
| DropDownList | Text portion is not editable; drop-down list portion. |
| Simple | The text portion is editable. The list portion is always visible. With this value, you'll want to resize the control to set the list box portion height. |

Typical use of ComboBox control:

+   > Set Name property, DropDownStyle property and populate Items object (usually in form Load method).
+   > Monitor SelectedIndexChanged event for individual selections.
+   > Read SelectedText property to identify choice.