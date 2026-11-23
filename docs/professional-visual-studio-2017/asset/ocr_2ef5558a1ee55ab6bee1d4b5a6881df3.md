# FIGURE 14-22

+   The DataGrid option creates a DataGrid control, which has a column for each property of the object.

+   The List option creates a List control with a data template containing fields for each of the properties.

+   The Details option creates a Grid control with two columns: one for labels and one for fields. A row will be created for each property on the object, with a Label displaying the field name (with spaces intelligently inserted before capital letters) in the first column, and a field (whose type depends on the data type of the property) in the second column.

A resource is created in the Resources property of the window, which points to the ContactViewModel object that can then be used as the data context or items source of the controls binding to the object. This can be deleted at a later stage if you want to set the data source from the code-behind. The controls also have the required data binding expressions assigned. The type of controls created on the form to display the data depend on your selection on the ContactViewModel item.

The type of control created for each property has a default based upon the data type of the property, but like the ContactViewModel item, you can select the property to show a button that, when clicked, displays a drop-down menu allowing you to select a different control type (as shown in Figure 14-23). If the type of control isn't in the list (such as if you want to use a third-party control), you can use the Customize option to add it to the list for the corresponding data type. If you don't want a field created for that property, select None from the menu.