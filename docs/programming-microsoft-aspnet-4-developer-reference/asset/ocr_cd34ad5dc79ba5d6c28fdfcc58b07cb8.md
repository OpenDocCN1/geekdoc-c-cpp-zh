Note View controls (for example, GridView and FormView) have a richer programming interface, and they extend the DataKeyField property to an array of strings and rename it to DataKeyNames. In this way, you can identify data items using multiple key values.

# # Data-Bound Controls

Data-bound controls are components whose whole interface is driven by one or more columns of data read from of a feasible data source. As you can see in Figure 10-1, there are quite a few types of data-bound controls. We can summarize that into three main categories: list controls, iterative controls and, the functionally richest of all, view controls.

# ## List Controls

List controls display (or at least store in memory) many items at the same time—specifically, the contents of the bound data source. Depending on its expected behavior, the control picks the needed items from memory and properly formats and displays them. List controls include DropDownList, CheckBoxList, RadioButtonList, ListBox, and BulletedList. All list controls inherit from the base ListControl class. Let’s find out some more details.

# ### The DropDownList Control

The DropDownList control enables users to select one item from a single-selection drop-down list. You can specify the size of the control by setting its height and width in pixels, but you can’t control the number of items displayed when the list drops down. Table 10-1 lists the most commonly used properties of the control.

| Property | Description |
| :--- | :--- |
| AppendDataBoundItems | Indicates whether statically defined items should be maintained or cleared when adding data-bound items |
| AutoPostBack | Indicates whether the control should automatically post back to the server when the user changes the selection |
| DataMember | The name of the table in the DataSource to bind |
| DataSource | The data source that populates the items of the list |
| DataSourceID | ID of the data source component to provide data |
| DataTextField | Name of the data source field to supply the text of list items |
| DataTextFormatString | Formatting string used to visually format list items to be displayed |
| DataValueField | Name of the data source field used to supply the value of a list item |