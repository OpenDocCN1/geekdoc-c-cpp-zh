can also search for DataGrid examples on GotDotNet (http://gotdotnet.com/) and The Code Project (http://thecodeproject.com/ or http://www.codeproject.com/).

# Creating the DataGrid

The example application uses a DataGrid control to display data from the same Access database we used in Chapter 8. (The example in that chapter presented a form view of the information.) Listing 9-1 shows the code you'll need to create and configure the DataGrid control for this example.

```
Listing 9-1
// Configure the data grid
dataGrid1->CaptionVisible = false;
dataGrid1->DataMember = "FoodOrders";
dataGrid1->DataSource = FoodDataSet;
dataGrid1->Dock = DockStyle::None;
dataGrid1->HeaderForeColor = SystemColors::ControlText;
dataGrid1->Name = "dataGrid1";
dataGrid1->Size = System::Drawing::Size(500, 361);
dataGrid1->Location = System::Drawing::Point(0, 40);
dataGrid1->TabIndex = 0;
dataGrid1->Select();
```

As you can see, we don't actually configure any part of the data presentation with this control. The DataGrid control acts as a data viewing mechanism for the most part. The DataSource property determines which data source the DataGrid control uses for display purposes. The example uses a dataset, but you can use other sources, such as a DataTable, DataView, or DataViewManager (among other data structures). You can even use a single dimensional array or a custom control as a source of data.

The other property that you must set to gain access to data is the DataMember property. A dataset can contain more than one table or view. The DataSource property selects every table the dataset has to offer. The DataMember property selects a particular table within the dataset for display purposes. Other input controls might not require the use of both the DataSource and DataMember properties, so you'll need to spend some time working with these properties if you're experiencing problems displaying data on screen.

Notice that the Location property setting places the DataGrid control below the top of the client area. Later in the example we'll add a ToolBar control that appears at the top of the client area. If you wanted to use the entire client area for the DataGrid control, you could use the Dock property to control its size and location.

# Adding a Main Menu to the Application

This example makes use of a menu to enable the user to perform basic commands. In most cases, a database application will require a menu to avoid cluttering the screen with an endless array of buttons. The menu consists of a main menu with File and Record entries