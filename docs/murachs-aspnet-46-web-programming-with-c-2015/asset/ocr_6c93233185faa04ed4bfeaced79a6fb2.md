# How to create a WHERE clause

If you click on the WHERE button shown in the first dialog box in figure 13-5, the Add WHERE Clause dialog box in figure 13-6 is displayed. It lets you create a WHERE clause and parameters for the SELECT statement.

A WHERE clause is made up of one or more conditions that limit the rows retrieved by the SELECT statement. To create these conditions, the Add WHERE Clause dialog box lets you compare the values in the columns of a database table with several different types of data, including a literal value, the value of another control on the page, the value of a query string passed via the page’s URL, or a cookie.

For example, the SELECT statement shown in figure 13-5 will use a WHERE clause that compares the CategoryID column in the Products table with the category selected from a drop-down list named ddlCategory. To create this WHERE clause, you select CategoryID in the Column drop-down list, the equals operator in the Operator drop-down list, and Control in the Source drop-down list. Next, you select ddlCategory in the Control ID drop-down list. When you do, the SelectedValue property of the control is automatically selected. Then, when you click on the Add button, this condition is shown in the WHERE clause section of the dialog box.

The Add WHERE Clause dialog box also lets you specify a default value for a parameter. This is useful if the source of the parameter doesn’t contain a value. You’ll learn more about the different sources for a parameter next.