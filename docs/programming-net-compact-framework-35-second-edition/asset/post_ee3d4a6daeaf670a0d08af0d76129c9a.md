

### TABLE 4.7: PMEs Specific to the DataGrid Control

| Properties | |
|---|---|
| ColumnHeadersVisible | RowHeadersVisible |
| CurrentCell | SelectionBackColor |
| CurrentRowIndex | SelectionForeColor |
| FirstVisibleColumn | TableStyles |
| GridLineColor | VisibleColumnCount |
| HeaderBackColor | VisibleRowCount |
| HeaderForeColor | |
| Methods | Events |
| GetCellBounds | CurrentCellChanged |
| HitTest | |
| UnSelect | |

## 4.4.1 Using Complex Data Binding with the DataGrid Control

As we've mentioned, the purpose of the DataGrid control is to display tabular data from a data object, and the easiest way to do it is to bind a data object containing the data to the DataGrid control. For instance, if our application displayed a DataGrid control named dgrdDisplay and also used our UtilData class to load a DataTable named dtabProjects, the following code would bind the DataTable to the DataGrid, resulting in the output shown earlier in Figure 4.6:

```
dgrdDisplay.DataSource = dtabProjects;
```

In this case, the data binding was very easy. We had to set only one property of the DataGrid control to achieve the binding and display the data. However, in the code just shown, we deferred all decisions about the appearance of that data to the DataGrid control. In a typical application this would not be the case; you might want to display column titles that were different from the column names of the underlying data object, or not display some of the columns, or alter the left-to-right sequence of the columns, or make some of the columns wider than others. So, with the DataGrid control, the binding was easy, but styling the display is going to require some additional code. It will not be the same code, or even the same technique, that will be used to format and parse the simple binding example we just presented.

## 4.4.2 Styling the Display of Data in a DataGrid Control

To control the display of data in a DataGrid, you control the transformation of that data from the data object into the DataGrid. That is, you map columns of the data object to DataGrid columns, specifying additional information about each mapping. Each column mapping is referred to as a DataGridColumnStyle and is itself an object. The complete set of DataGridColumnStyle objects used to map all columns of one data object to the DataGrid is a collection that is a property of a DataGridTableStyle object. A DataGridTableStyle object consists of some individual properties plus a collection of DataGridColumnStyle objects, which taken together define the appearance of one data object to the DataGrid control. Table 4.8 lists the binding-specific PMEs of the DataGridTableStyle object; Table 4.9 lists the DataGridColumnStyle PMEs. As you have found elsewhere in the .NET Compact Framework, both sets of PMEs are much shorter than their desktop .NET Framework counterparts. Here the lists consist solely of properties.

### TABLE 4.8: PMEs for the DataGridTableStyle Object

| PME | Definition |
|---|---|
| MappingName | The name of the data object |
| GridColumnStyles | The GridColumnStyles collection |

### TABLE 4.9: PMEs for the DataGridColumnStyle Object

| PME | Definition |
|---|---|
| MappingName | The data object column name |
| HeaderText | The text to be displayed in the DataGrid column header |
| NullText | The text to be displayed in DataGrid cells in lieu of nulls |
| Width | The width, in pixels, of the DataGrid column |

You may need to provide more than one DataGridTableStyle object for a single DataGrid, for you may be planning to bind first one data object to the DataGrid and then a different data object to the DataGrid later in the application. Perhaps you first display information about projects within the DataGrid and then, as a result of user input, display the selected project's required tasks in the grid. We do this in the next example, which displays project information as shown in Figure 4.7.

### FIGURE 4.7: A DataGrid Control with the Projects Table Bound to It

![](img/2f1aa64dd495785f02701c4a6de4cd61_176_0.png)

Figure 4.8 shows the same DataGrid now displaying the tasks required for that project.

### FIGURE 4.8: A DataGrid Control with the DataView of the Tasks Table Bound to It

![](img/2f1aa64dd495785f02701c4a6de4cd61_176_1.png)

You are not required to supply a new DataGridTableStyle object each time you change the binding from one data object to another. Instead, you can define the DataGridTableStyle object for each data object in advance and then add all the DataGridTableStyle objects to the DataGrid control's TableStyles collection at the start of the application. When the application assigns a new data object to the DataGrid control's DataSource property, the DataGridTableStyle object for the new data object is invoked. Thus, a DataGrid control has a TableStyles collection, and each TableStyle includes a GridColumnStyles collection.

DataTable objects have a large number of PMEs, most of which are related to the transfer of data between a DataTable and a database. Once again, because this chapter covers transferring data between a data object and a bound control, we will not cover those properties in this chapter, deferring them until Chapter 6. However, two DataTable properties are applicable to creating styles for data binding. The first is the TableName property, which is the property of the DataTable object that serves to identify it. Each instance of a DataTable object has its own name, which can be specified as the table is created, as the following code shows:

```
dtabProjects = new DataTable("Projects");
```

Within a DataTable object, the columns also have names. Both the table name and the column names are needed when styling the display of DataTable data in a DataGrid control. As Tables 4.8 and 4.9 showed, they are themselves properties of the DataGridTableStyle and DataGridColumnStyle objects. The TableName property of the data object becomes the MappingName property of the DataGridTableStyle object, and the column names become the MappingName properties of the DataGridColumnStyle objects.

This requirement that the data objects must have a TableName property for this display to be styled is one of the reasons why a DataTable rather than a List will be used for the remainder of this chapter. A List can be bound to the DataGrid, as we showed in earlier code, but it cannot be styled, because the List class does not have a TableName property.

## 4.4.3 Creating Table and Column Styles

Table styles and their associated column styles can be defined at either design time or runtime. It's a little easier to understand them if you build them at design time, but you give yourself more flexibility when you build them at runtime. For this reason, we'll build our first one at design time and then later write the code to create it at runtime.

First, let's look at our data object, decide how we want it to appear within the DataGrid, and then create the styles needed to achieve this appearance. We will use the Projects DataTable, whose display before styling appears in Figure 4.7, as our data object.

We decide that we do not want to display the identity column, duration completed, duration estimated, or comments. We want our DataGrid column sequence to be project name, start date, end date, and task count. For a preview of the end result, see Figure 4.13 later in this chapter.

To define our styles, we use Visual Studio .NET. We begin by selecting our DataGrid in the Designer window and then choosing the TableStyles collection in the Properties window, as shown in Figure 4.9.

This results in the display of the DataGridTableStyle collection dialog box. Within this dialog box we click on the Add button and are presented with the information shown in Figure 4.10.

We can name the DataGridTableStyle object anything we want; we name ours dgtsProjects. We must give the MappingName property the value of the DataTable object's TableName property, which is Projects. Then we click on the GridColumnStyles button to add a new column style.

### FIGURE 4.9: Choosing the TableStyles Collection

![](img/2f1aa64dd495785f02701c4a6de4cd61_178_0.png)

