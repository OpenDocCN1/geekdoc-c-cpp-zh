![](bbox=[0.333, 0.096, 0.66, 0.376])

# FIGURE 4.2: Project Data Displayed in a DataGrid Control

controls. We cover the subject of moving data between the data objects and the underlying databases in later chapters. And because data binding is such an important part of that movement, we will revisit the subject of data binding in Chapter 6, ADO.NET Programming, when we cover binding controls to System.Data objects; and in Chapter 7, LINQ (Language Integrated Query), where we bind the output of LINQ queries to controls. Because of the capabilities of System.Data objects, we cover row position and hierarchical relationships in greater detail there than here. In many respects, this chapter could be called Data Binding, while Chapters 6 and 7 could be called Son of Data Binding, among other things.

# 4.1.1 Data-Bindable Controls

Controls differ in their data-binding capabilities and in the method used to do the data binding. Some controls can display more data than others, some accept user input while others are only for display, and some can take advantage of complex data binding while others require simple data binding.

Consider the System.Data.DataTable object, shown in Figure 4.3, which holds the project data mentioned earlier. A DataGrid control can display the entire table, while the ComboBox control can display only a single column from the table, and single-valued controls such as TextBox and Label controls can display only a single data element.