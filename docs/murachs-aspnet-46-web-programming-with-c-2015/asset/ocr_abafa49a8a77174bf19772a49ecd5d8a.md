# The code-behind file

Figure 18-13 presents the code-behind file for the Product List application. It starts with two using directives. These directives let you work with the entity classes in the Models folder and the model binding attributes without using fully qualified names.

The first statement within the class for the page declares a variable that stores a new instance of the HalloweenEntities object context. This variable is declared at the class level so it can be used by the select methods for both the drop-down list and the GridView control.

The first select method is for the Category drop-down list. It selects all of the categories from the Halloween database and sorts them by long name. The return type of this method is IQueryable. Note that you could change the return type to IEnumerable since the drop-down list doesn’t use paging or sorting. In that case, though, you’d need to call the ToList method on the query to execute it so the query results were returned.

The second select method is for the Products GridView control. This method also has a return type of IQueryable to make it easy to provide for paging and sorting. This method accepts a string parameter that it gets from the drop-down list (ddlCategory). This method then checks the value of the parameter, and it assigns the ID of the first category in the Categories table to it if the parameter’s value is null. After that, this method selects all the products that match the category ID and orders them by name.

Notice in this method that if the value of the drop-down list is null, the categories are sorted by long name just like they are in the select method for the drop-down list. That way, you can be sure that the FirstOrDefault method retrieves the same category that’s displayed in the drop-down list when the page is first loaded.

Also notice that, because no category data is displayed in the GridView control, the query expression in this method doesn’t use an Include method to retrieve the related category. If the GridView control did display category data, though, you’d want to use the Include method so the category data was loaded at the same time as the product data. Otherwise, you’d need to use a separate query to load the category data for each product. This would result in multiple database calls and could result in negative performance.

The final method in the code-behind file is an event handler for the PreRender event of the GridView control. You’ve seen code like this in previous chapters. It causes ASP.NET to include thead and tbody elements in the table that’s rendered for the GridView control. That way, the Bootstrap table classes will produce the intended results.