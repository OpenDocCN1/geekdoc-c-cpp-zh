![](bbox=[0.102, 0.102, 0.322, 0.268])

| Type | Name | Text | TabIndex | DropDownStyle |
| :--- | :--- | :--- | :--- | :--- |
| Label | Label1 | Make Your Selection | 0 | |
| ComboBox | ComboSelection | Faculty Information | 1 | Simple |
| Button | cmdOK | OK | 2 | |
| Button | cmdExit | Exit | 3 | |
| Form | SelectionForm | CSE DEPT Selection | | |

![](bbox=[0.102, 0.478, 0.322, 0.658])

# 5.3.1.2 Selection Form

This form allows users to select the different Windows forms to connect to the different data tables and furthermore to browse data from the associated table. No data table is connected to this form.
To create this form, go to Project/Add Windows Form menu item to open the Add New Item window. Select the Windows Form from the Templates pane and enter Selection.cs into the Name textbox as the name for this new form window, and click on the Add button to add this new form into your project. Add the objects and controls shown in Table 5.4 into this form.
You should select the OK button, cmdOK, as the default button by choosing this button from the AcceptButton property of the form. Also you need to select the CenterScreen as the StartPosition property of the form.
The completed Selection form should match the one shown in Figure 5.20.