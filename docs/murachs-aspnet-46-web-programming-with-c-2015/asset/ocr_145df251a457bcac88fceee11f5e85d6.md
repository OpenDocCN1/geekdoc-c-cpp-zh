+   - The DataList control (or _data list_) displays a list of items from the data source that it’s bound to. To define the information that’s displayed in the list, you can create one or more _templates_ for the list. To format the data in the list, you can use the Properties window, the Properties dialog box, or Bootstrap classes.
+   - You can _bind_ a SQL data source to any list control like a drop-down list or list box. You can also bind a SQL data source to the controls that are within a template of a data control like a data list.
+   - The Configure Data Source wizard lets you automatically generate the INSERT, UPDATE, and DELETE statements for a SQL data source based on the SELECT statement for the data source, with or without optimistic concurrency.
+   - You can make a SQL data source more efficient by setting its properties so you use a data reader to retrieve data instead of retrieving the data into a dataset. If the data rarely changes, you can also improve performance by setting the properties of a data source so the retrieved data is stored in a _cache_.

# Exercise 13-1 Create a DataList application

In this exercise, you’ll create an application that lists line items by invoice. To do that, you’ll use two SqlDataSource controls and two bound controls. When you’re done, the application should look like this:

![](bbox=[0.202, 0.515, 0.782, 0.782])

# Create a drop-down list and the data source it’s bound to

+   1. Open the Ex13InvoiceLineItems application in the aspnet46_cs directory. This application contains the starting page and the database, image, and style sheet used by the page.
+   2. Add a drop-down list to the page within the div that follows the label in the first form group. Then, select the Choose Data Source command from the smart tag menu for the list, and then select New Data Source from the first drop-down list in the Data Source Configuration Wizard.