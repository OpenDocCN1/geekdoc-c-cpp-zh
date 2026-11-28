# # Algorithm Workbench

+   1. Look at the following SQL statement:
+   Select * From Students where Class = 'Beginners';
+   a. Which table is the query referring to? Would it retrieve all the rows from the table?
+   b. Which column(s) would the query retrieve data from?

For Questions 2-8, assume that a database has a table named Inventory, with the following columns:

| Column Name | Type |
| :--- | :--- |
| Item_Code | nchar(10) |
| Item_Name | nchar(25) |
| Stock_in_Store | int |
| Cost_of_Materials | money |
| Selling_Price | money |

+   2. Write a Select statement that returns all the columns from every row in the table.
+   3. Write a Select statement that returns only the Item_Name column from every row in the table.
+   4. Write a Select statement that returns the Item_Name, Item_Code, and the Stock_in_Store columns from every row in the table.
+   5. Write a Select statement that returns the Item_Name and the Item_Code columns only from the rows where Cost_of_Materials is greater than or equal to $450.00.
+   6. Write a Select statement that returns all the columns from the rows where Item_Name contains the phrase "Controller".
+   7. Write a Select statement that returns the Item_Name and Item_Code columns only from the rows where Selling_Price is Greater than or equal to $1000.00 and Stock_in_Store is less than 10.
+   8. Write a Select statement that returns the Item_Name, Item_Code, and the Stock_in_Store columns only from the rows where Selling_Price is greater than or equal to $1000.00 and Stock_in_Store is less than 10. The results should be sorted by the Stock_in_Store column in ascending order.

# ## Programming Problems

![](bbox=[0.155, 0.76, 0.22, 0.85])

1. Personnel Database
Use Visual Studio to create a database named Personnel.mdf. The database should have a table named Employee, with columns for employee ID, name, position, and hourly pay rate. The employee ID should be the primary key. Insert at least five sample rows of data into the Employee table. Create an application that displays the Employee table in a DataGridView control.

2. Multiform Personnel Database Application
Create an application that connects to the Personnel.mdf database that you created in Programming Problem 1. The application's main form should display the Employee table in a DataGridView control. The main form should also have a button that, when clicked, displays a second form. The second form should display the