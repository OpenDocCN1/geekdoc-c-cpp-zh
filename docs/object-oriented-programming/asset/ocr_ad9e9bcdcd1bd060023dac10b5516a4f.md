Figure 8 shows a label and text box in a frame window. Let's learn how to add a check box and radio button in the next section.

# Adding Check Box and Radio Button

A check box is a square-shaped box, which displays an option to a user. When the user selects the check box, a visual indication of some kind, such as a check mark, appears to specify that the check box is selected. If the check box is selected again, then the check box is cleared.

A radio button, on the other hand, is a round-shaped button, and only one radio button can be selected from the given group of radio buttons as compared to check boxes, which you can select more than one at a time. Radio buttons are created by adding check boxes to a check box group. The class used to create the radio buttons is known as the CheckboxGroup class, while the class used to create a check box is the Checkbox class. Table 12 lists the noteworthy constructors of the Checkbox class:

| Constructor | Description |
|---|---|
| Checkbox() | Constructs a check box without a label. |
| Checkbox(String str) | Constructs a check box with a specified label. |
| Checkbox(String str, boolean state) | Constructs a check box with a specified label and also sets its state, that is, if the state is set to true, then the check box is selected; otherwise, it is not selected. |

Table 13 lists the noteworthy methods of the Checkbox Class:

| Method | Description |
|---|---|
| boolean getState() | Returns true if a check box is in the selected state; otherwise, it returns false. |
| void setState(boolean state) | Sets the state of a check box as either true or false. |
| void addItemListener(ActionListener al) | Adds the specified item listener to a check box component to receive item events. |
| void removeItemListener(ActionListener el) | Removes an item listener from a check box component so that it no longer receives events. |
| String getLabel() | Returns the label of a check box. |
| Object[] getSelectedObjects() | Returns an array of length 1, which contains the check box label, if the check box is selected, or returns null if the check box is not selected. |

The CheckboxGroup class has only one constructor, the CheckboxGroup(), which takes no parameter. Table 14 lists the noteworthy methods of the CheckboxGroup class: