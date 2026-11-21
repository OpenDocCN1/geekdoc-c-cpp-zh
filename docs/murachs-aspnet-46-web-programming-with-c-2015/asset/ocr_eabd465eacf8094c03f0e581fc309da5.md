# The aspx file that provides for paging and sorting

Figure 17-17 presents the aspx code for the GridView control you saw in the previous figure, along with the ObjectDataSource control it’s bound to. Here, you can see that both the AllowPaging and AllowSorting properties of the GridView control are set to True.

This GridView control also includes a SortExpression property for its product ID, name, and category ID columns. Notice that the sort expression for the category ID column includes the names of two columns. That way, this application will work just like the Product List application of chapter 14.

For the ObjectDataSource control to provide for paging, its EnablePaging property is set to True. In addition, its StartRowIndexParameterName, MaximumRowsParameterName, and SelectCountMethod properties are set to appropriate values. To provide for sorting, its SortParameterName property is also set.

# The code-behind file that executes the initial sort

In many cases, the select method associated with an object data source will return the data in a sorted sequence. For example, the select method shown in figure 17-15 that retrieves the categories for the Category Maintenance application orders the categories by long name.

Unfortunately, the GridView control has no way of knowing that the data is already sorted. Because of that, the first time you click on a column header, it will assume that you want the column sorted in ascending order. If the data is already sorted by that column in that order, it will just sort it again. For instance, if the GridView control that displays products is already sorted by name in ascending order, the first time a user clicks on the Name column header, it will sort the products by name in ascending order again. Because of that, it will appear to the user as if nothing happened.

To fix this problem, you can remove the ORDER BY clause from the SELECT statement in the select method. Then, you can add code like that shown in figure 17-17 so the GridView control does the initial sort. Here, the Sort method of the GridView control is used to sort the products by the Name column in ascending order the first time the page is loaded. That way, the GridView control is aware of the initial sort order, and clicking on the Name header when the control is first displayed will sort the products by name in descending order.