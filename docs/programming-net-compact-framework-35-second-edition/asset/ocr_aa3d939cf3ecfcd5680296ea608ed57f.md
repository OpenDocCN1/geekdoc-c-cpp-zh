# TABLE 6.3: Classes for Accessing, Maintaining, and Displaying Data (Continued)

| Category | Class | Purpose and Comments |
|---|---|---|
| Data-binding support classes<sup>a</sup> | Multi-item controls: DataGrid, ListBox, ComboBox | To display one or all columns of a DataTable or DataView object (when data-bound). Cannot be updated |
| | Single-item controls: TextBox, Label, RadioButton, CheckBox, Button, etc. | To display one column of one row of a DataTable or DataView object (when data-bound). Automatically propagates data changes back to the bound DataTable. A CurrencyManager object (see below) manages record positioning and data updating |
| | DataBindings collection | To specify data binding between a DataTable or DataView object and the single-item control; is a property of a single-item control |
| | BindingContext | To contain a collection of CurrencyManager objects, is a property of form. Used by the form to manage all data binding of all contained controls. Created by the .NET runtime |
| | CurrencyManager | To manage the automatic updating of bound DataTable objects. Can be used to override the automatic updating of bound DataTable objects by canceling the update or forcing the immediate execution of the update. Contains a read-write indexer property that identifies the "current" row of the bound DataTable or DataView. Created by the .NET runtime. Can be obtained by calling the BindingContext(DataTable/DataSet) index property |

+   a. In the System.IO namespace.
+   b. In the System.Data.SqlServerCe namespace.
+   c. In the System.Data.SqlClient namespace.
+   d. In the System.Data namespace.
+   e. In the System.Windows.Forms namespace.