Step 9: The wizard now prompts you to Choose Methods to Generate. We are interested only in generating a method to fill the dataset with the results of our SQL statement. Make the following selections:

+   - Make sure Fill a DataTable is checked.
+   - Under Fill a DataTable, enter FillByPrice as the method name. This will be the name of the method that executes the SQL statement.
+   - Make sure Return a DataTable is not checked.

The window should now appear as shown in Figure 11-79. Click Next >.

# Figure 11-79 TableAdapter Query Configuration Wizard—Choose Methods to Generate

![](bbox=[0.242, 0.272, 0.812, 0.628])

Step 10: The wizard now shows you the results, as shown in Figure 11-80. Click the Finish button.

The schema definition file (ProductDataSet.xsd) should now appear as shown in Figure 11-81. Notice that the method FillByPrice() now appears in the area at the bottom of the diagram.

> NOTE: After you have created a table adapter query, you can edit it by right-clicking its entry in the dataset schema definition and then clicking Configure ... from the pop-up menu.

Step 11: Next you add the second query, which returns only the rows with units on hand greater than 100. Perform the following steps (most of these are the same as those you performed to add the previous query):

+   - In the schema definition, right-click the area that reads ProductTableAdapter.
+   - In the pop-up menu, select Add, and then click Query. . . (Or, if you see Add Query. . . then select that.)