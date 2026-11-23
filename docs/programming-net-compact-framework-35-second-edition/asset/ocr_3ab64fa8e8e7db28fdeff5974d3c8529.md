# Projects

| strident | strName | dateStart | dateEnd | ctTask |
|---|---|---|---|---|
| 1 | Build Ark | 3/2/2003 | 4/10/2003 | 5 |
| 17 | Load Supplies | 3/2/2003 | 4/10/2003 | 5 |
| 9 | Load Animals | 3/2/2003 | 4/10/2003 | 5 |

FIGURE 4.3: A DataTable Object That Contains Project Information

Figure 4.4 shows a ComboBox control displaying one column of information from a bound DataTable object of project data, while the TextBox controls display data elements of the currently selected project.

Controls that can display an entire table, or at least a column of that table, use a mechanism called complex data binding, which involves the control's DataSource property. Controls that can display only a single data element require simple data binding, which is done through the BindingsCollection property of the control. The terms are slightly confusing because, from a developer's point of view, complex binding is usually the easier of the two to program. All objects that inherit from the Control base class have a BindingsCollection property, but only objects that can display a list or a table, such as DataGrid or ComboBox controls, have a DataSource property.

![](bbox=[0.335, 0.575, 0.665, 0.86])

FIGURE 4.4: Different Controls Bound to the Same Data