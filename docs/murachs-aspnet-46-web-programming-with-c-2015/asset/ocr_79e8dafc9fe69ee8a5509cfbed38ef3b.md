# # How to create a data access class that provides for paging and sorting

Figure 17-18 shows the code for a data access class that's used by the object data source you saw in the last figure. This class includes three methods. GetProducts is a select method that returns the products for the requested page in the requested order. The method named LoadProductList, which isn't shown here, uses standard ADO.NET code to get all the products from the database and store them in the List<Product> object named productList that's declared at the class level. This method uses caching so the products only have to be retrieved from the database once. After that, they're retrieved from the cache. (Because the select method doesn't return a dataset, this can't be accomplished using the caching properties of the object data source.) Finally, the method named SelectCount returns a count of the products in the product list.

The body of the select method starts by calling the LoadProductList method. Then, it uses a switch statement to determine how the products should be sorted. To do that, the parameter that contains the sort expression, sort, is used as the switch expression. Then, the case labels implement the six possible sort orders: ascending and descending for each of the three sort columns.

Each case label uses LINQ extension methods to sort the products and return the products for the requested page. For example, if the user clicks the ID header in the GridView control when the web page is first displayed, the statement in the second case label is executed. This statement uses the OrderBy method to sort the products by the ProductID column. Then, it uses the Skip method to skip the number of items specified by the start parameter, and it uses the Take method to retrieve up to the number of products specified by the rows parameter. Finally, it uses the ToList method to convert the resulting IEnumerable object to a List<Product> object, and it returns the list to the object data source.

Note that the first time the select method is called, an empty string is passed to the sort parameter. Or, if you've added the code shown in the last figure that executes the initial sort, the string “Name” is passed. Either way, the statement in the default label is executed, which sorts the products by name in ascending order.

Now, take a look at the statements for the fourth and fifth case labels, which are executed when the user clicks the Category header in the GridView control. The first time this header is clicked, the statement in the fourth label sorts the products by category ID in ascending order, then by product name in ascending order. The second time it's clicked, the statement in the fifth label sorts the products by category ID in ascending order, then by product name in descending order.

Note that if the application didn’t provide for sorting, the switch statement wouldn’t be needed. Instead, you could provide for paging using a single statement like this that returns the rows for the requested page:

```
`return productList.Skip(start).Take(rows).ToList();`
```