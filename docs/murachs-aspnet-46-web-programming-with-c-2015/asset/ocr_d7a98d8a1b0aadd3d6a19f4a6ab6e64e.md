+   7. Save all your changes. Then, go back to the browser, do a refresh, and review the changes you've just made.

# Add thumbnail components for the products in the database

+   8. Display the aspx file for the Products page. Note that it has an empty Repeater control and a SqlDataSource control that selects Product information from the database. Also note that the value of the DataSourceID property of the Repeater control has been set to the value of the ID of this SqlDataSource control.

+   9. Add an ItemTemplate element to the Repeater control. Then, use figure 10-19 as a guide to create a thumbnail component for each product that's returned by the SqlDataSource. For simplicity, you can include just an h4 element that contains the product name in the caption. Be sure to use the Eval method to bind the ImageFile and name fields as shown in this figure, and center the name for each product.

+   10. When you're done, run the application and navigate to the Products page to see how it looks. Narrow the browser to see how the page adjusts at different widths.

+   11. When you're done, stop the application and then close the solution.