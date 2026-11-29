
![](img/11be9e4dde15044cb2e8250d8afd8922_268_0.png)

in a manner more directly tied to the DataSet rather than having to deal with an XML Schema (XSD).

Therefore, the DataSet object is a very powerful component that can contain multiple data tables with all information related to those tables. By using this object, one can easily browse, access, and manipulate data stored in it. We will explore this component in more detail in the following sections when a real project is built.

When you build a data-driven project and set up a connection between your C# project and a database using the ADO.NET, the DataTables in the DataSet can be populated with data from your database by using data query methods or the Fill() method. From this point of view, you can consider the DataSet as a data source, and it contains all mapped data from the database you connected to your project.

Refer to Figure 5.6 for a global picture of the DataSet and other components in the Toolbox window to obtain more detailed ideas on this subject.

## 5.2.1.2 DataGridView

The next useful data component defined in the Toolbox window is the DataGridView. Like its name, you can consider the DataGridView as a view container, and it can be used to bind data from your database and display the data in a tabular or a grid format. You can use the DataGridView control to show read-only views of a small amount of data, or you can scale it to show editable views of very large sets of data. The DataGridView control provides many properties that enable you to customize the appearance of the view and properties that allow you to modify the column headers and the data displayed in the grid format. You can also easily customize the appearance of the DataGridView control by choosing among different properties. Many types of data stores can be used as a database, or the DataGridView control can operate with no data source bound to it.

- By default, a DataGridView control can have the following properties:
  - Automatically displays column headers and row headers that remain visible as users scroll the table vertically.
  - Has a row header that contains a selection indicator for the current row.
  - Has a selection rectangle in the first cell.
  - Has columns that can be automatically resized when the user double-clicks on the column dividers.
  - Automatically supports visual styles on Windows XP and the Windows Server 2003 family when the EnableVisualStyles method is called from the application's Main method.

Refer to Figure 5.6 to get a relationship between the DataGridView and other data components. A more detailed description on how to use the DataGridView control to bind and display data in Visual C# will be provided in Section 5.5.

## 5.2.1.3 BindingSource

The BindingSource component has two functionalities. First, it provides a layer of indirection when binding the controls on a form in the data source. This is accomplished by binding the BindingSource component to your data source, and then binding the controls on your form to the BindingSource component. All further interactions with the data, including navigating, sorting, filtering, and updating, are accomplished with calls to the BindingSource component. Second, the BindingSource component can act as a strongly typed data source. Adding a type to the BindingSource component with the Add method creates a list of that type.

Basically, the BindingSource control works as a bridge to connect the data bound controls on your Visual C# forms with your data source (DataSet). The BindingSource control can also be considered as a container object that holds all mapped data from the data source. As a data-driven project runs, the DataSet will be filled with data from the database by using a TableAdapter. Also the BindingSource will create a set of data that are mapped to those filled data in the DataSet. The BindingSource control can hold this set of mapped data and create a one-to-one connection between the DataSet and the BindingSource. This connection is very useful when you perform data binding between controls on the Visual C# form and data in the DataSet. Basically, you set up a connection between your controls on the Visual C# form and those mapped data in the BindingSource object. As your project runs and the data are needed to be reflected on the associated controls, a request to BindingSource is issued and the BindingSource control will control the data accessing to the data source (DataSet) and data updating in those controls. For instance, the DataGridView control will send a request to the BindingSource control when a column sorting action is performed, and the latter will communicate with the data source to complete this sorting.

When performing a data binding in Visual Studio, you need to bind the data referenced by the BindingSource control to the DataSource property of your controls on the forms.

## 5.2.1.4 BindingNavigator

The BindingNavigator control allows the user to scan and browse all records stored in the data source (DataSet) one by one in sequence. The BindingNavigator component provides a standard UI with buttons and arrows to enable users to navigate to the first and the previous records as well as the next and the last records in the data source. It also provides textbox controls to display how many records existed in the current data table and the current displayed record's index.

As shown in Figure 5.6, the BindingNavigator is also bound to the BindingSource component as other components are. When the user clicks on either the Previous or the Next button on the BindingNavigator UI, a request is sent to the BindingSource for the previous or the next record, and, in turn, this request is sent to the data source for picking up the desired data.

## 5.2.1.5 TableAdapter

From Figure 5.6, one can find that a TableAdapter is equivalent to an adapter, and it just works as a connection media between the database and DataSet and between the BindingSource and the DataSet. This means that the TableAdapter has double functionalities when it works as different roles for the different purposes. For example, as you develop your data-driven applications using the design tools, the data in the database will be populated to the mapped tables in the DataSet using the TableAdapter’s Fill() method. The TableAdapter also works as an adapter to coordinate the data operations between the BindingSource and the DataSet when the data-bound controls in Visual C# need to be filled or updated.

Prior to Visual Studio 2005, the Data Adapter was the only link between the DataSet and the database. If a change is needed to the data in the DataSet, you need to use a different Data Adapter for each table in the DataSet and have to call the Update method of each Data Adapter.

The TableAdapter was introduced in Visual Studio 2005 and you cannot find this component in the Toolbox window. The TableAdapter belongs to the designer-generated component that connects your DataSet objects with their underlying databases, and it will be created automatically when you add and configure new data sources via design tools such as the Data Source Configuration Wizard.

The TableAdapter is similar to the DataAdapter in that both components can handle the data operations between DataSet and the database, but the TableAdapter can contain multiple queries to support multiple tables from the database, allowing one TableAdapter to perform multiple queries to your DataSet. Another important difference between the TableAdapter and the Data Adapter is that each TableAdapter is a unique class that is automatically generated by Visual Studio to work with only the fields you have selected for a specific database object.

The TableAdapter class contains queries used to select data from your database. Also it contains different methods to allow users to fill the DataSet with some dynamic parameters in your project with data from the database. You can also use the TableAdapter to build different SQL statements such as Insert, Update, and Delete based on the different data operations. A more detailed exploration and implementation of TableAdapter with a real example will be provided in the following sections.

## 5.2.2 Data Design Wizards in Data Source Window

Starting with Visual Studio 2005, two new Integrated Development Environment (IDE) features, the Data Sources Window and the Data Source Configuration Wizard, are added to assist you in setting up data access by using the new classes, such as DataConnector and TableAdapter.

The Data Sources window is used to display the data sources or available databases in your project. You can use the Data Sources window to directly create a user interface (consisting of data-bound controls) by dragging items from the Data Sources window
