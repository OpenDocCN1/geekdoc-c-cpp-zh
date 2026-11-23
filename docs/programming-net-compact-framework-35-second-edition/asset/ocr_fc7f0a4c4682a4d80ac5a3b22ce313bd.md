+   - You can bind to a ListBox or ComboBox control by setting its Data-Source, DisplayMember, and ValueMember properties.
+   - Unlike the desktop ComboBox control, the .NET Compact Framework version is read-only. That is, the user can select from the list of choices but cannot enter text into the ComboBox control.
+   - Single-item controls, such as the TextBox, Label, RadioButton, and CheckBox, can bind to a single data element of a data object.
+   - You can bind to a single-item control by adding entries to its DataBindings collection.
+   - The DataBindings collection specifies the column to be bound to but not the row. A “current” row of a DataTable/DataView is always used for binding.
+   - Data binding is a two-way street. Changes to data made in the control are automatically pushed back to the bound data table.

To lead into our upcoming discussion of data binding, we add the following information to our list.

+   - Every DataTable object has an associated DataView object that can be used for data binding. Additional views can be created for each table, but one view is always present once the table has been created.
+   - DataTable objects do not really have a “current” row. Instead, the DataTable’s CurrencyManager object, located within the form’s BindingContext property, must be used to position the DataTable to a row.

One side note before we begin writing our data binding code: In Chapter 7, we cover the subject of LINQ. Although not directly connected to the subject of data binding, LINQ does provide you with additional options for gathering, creating, filtering, and sorting the data you wish to display. For this reason, there will be considerable data-binding code in Chapter 7, and your ability to present data to the user will be extended beyond what is covered in this chapter by the information presented in the next chapter.

We begin by writing a very simple application to illustrate the benefits and issues of data binding. We use a very simple SQL Server CE database to populate the data set. The tables in the data set are the Categories and Products tables; the relationship between them has been defined within the data set by adding a DataRelation object named FKProdCat to the data