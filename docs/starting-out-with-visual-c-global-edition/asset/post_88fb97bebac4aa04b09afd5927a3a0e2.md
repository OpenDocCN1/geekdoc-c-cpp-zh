
- c. table adapter query
- d. structured data query

23. The ______ describes the contents of a dataset, and its name appears in the Solution Explorer ending with the .xsd file extension.

- a. schema definition file
- b. data markup file
- c. table description file
- d. DBMS protocol file

## True or False

- 1. When developing applications that work with an intensive amount of data, most developers prefer to use traditional files.
- 2. The DBMS works directly with the data and sends the results of operations back to the application.
- 3. The data that is stored in a database is organized into one or more tables.
- 4. Primary keys cannot have null values.
- 5. When you create a database table, the data types that you can choose from are C# data types.
- 6. Bit columns in a DataGridView control are bound to TextBox controls by default.
- 7. Numeric columns in a DataGridView control are bound to TextBox controls by default.
- 8. SQL table names and keywords are case sensitive.
- 9. SQL statements are free form.
- 10. In SQL, string literals are enclosed in double quotes.
- 11. String comparisons in SQL are case sensitive.

## Short Answer

- 1. In what situation do traditional files work well for storing data?
- 2. Briefly describe the layered nature of an application that works with a DBMS.
- 3. What is the data that is stored in a row of a table in a database divided into?
- 4. Are the data types used when creating a database table C# data types? If not, what kind of data types are they?
- 5. How do you create a primary key for a table with columns that could potentially contain the same values?
- 6. What type of columns in a database table must always contain a value?
- 7. Instead of working with the database directly, with what component does an application work?
- 8. What control can be used to display an entire database table in a scrollable grid on an application's form?
- 9. What is a Details view?
- 10. In SQL, what statement do you use to retrieve specific rows from a table in a database?
- 11. How do you sort the results of a Select query in descending order in SQL?

## Algorithm Workbench

- 1. Look at the following SQL statement:
- Select * From Students where Class = 'Beginners';
- a. Which table is the query referring to? Would it retrieve all the rows from the table?
- b. Which column(s) would the query retrieve data from?

For Questions 2-8, assume that a database has a table named Inventory, with the following columns:

| Column Name | Type |
| :--- | :--- |
| Item_Code | nchar(10) |
| Item_Name | nchar(25) |
| Stock_in_Store | int |
| Cost_of_Materials | money |
| Selling_Price | money |

- 2. Write a Select statement that returns all the columns from every row in the table.
- 3. Write a Select statement that returns only the Item_Name column from every row in the table.
- 4. Write a Select statement that returns the Item_Name, Item_Code, and the Stock_in_Store columns from every row in the table.
- 5. Write a Select statement that returns the Item_Name and the Item_Code columns only from the rows where Cost_of_Materials is greater than or equal to $450.00.
- 6. Write a Select statement that returns all the columns from the rows where Item_Name contains the phrase "Controller".
- 7. Write a Select statement that returns the Item_Name and Item_Code columns only from the rows where Selling_Price is Greater than or equal to $1000.00 and Stock_in_Store is less than 10.
- 8. Write a Select statement that returns the Item_Name, Item_Code, and the Stock_in_Store columns only from the rows where Selling_Price is greater than or equal to $1000.00 and Stock_in_Store is less than 10. The results should be sorted by the Stock_in_Store column in ascending order.

## Programming Problems

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_737_0.png)

### 1. Personnel Database
Use Visual Studio to create a database named Personnel.mdf. The database should have a table named Employee, with columns for employee ID, name, position, and hourly pay rate. The employee ID should be the primary key. Insert at least five sample rows of data into the Employee table. Create an application that displays the Employee table in a DataGridView control.

### 2. Multiform Personnel Database Application
Create an application that connects to the Personnel.mdf database that you created in Programming Problem 1. The application's main form should display the Employee table in a DataGridView control. The main form should also have a button that, when clicked, displays a second form. The second form should display the Employee table in a Details view. Make sure that when the second form is closed, the main form refills the dataset so the most current data is displayed.

### 3. Hourly Pay Sorter
Create an application that connects to the Personnel.mdf database that you created in Programming Problem 1. The application's form should display the Employee table in a DataGridView control. The form should also have the following controls:

- A button that, when clicked, sorts the data in ascending order by hourly pay rate.
- A button that, when clicked, sorts the data in descending order by hourly pay rate.

### 4. Employee Search
Create an application that connects to the Personnel.mdf database that you created in Programming Problem 1. The application's form should display the Employee table in a DataGridView control. The application should let the user specify a name in a text box and then search for that name in the Employee table. The application should display any rows that contain a full or partial match of the specified name.

### 5. Highest and Lowest Pay Rate
Create an application that connects to the Personnel.mdf database that you created in Programming Problem 1. The application's form should display the Employee table in a DataGridView control. The form should also have the following controls:

- A button that, when clicked, displays a message indicating the highest (maximum) pay rate in the table.
- A button that, when clicked, displays a message indicating the lowest (minimum) pay rate in the table.

### 6. Population Database
In the Chap11 folder of the Student Sample Programs, you will find a database file named PopulationDB.mdf. The database has a table named City. The City table has the following columns:

| Column Name | Data Type |
| --- | --- |
| City | nvarchar(50) Primary key |
| Population | float |

The City column stores the name of a city and the Population column stores the population of that city. The database has 20 rows already entered.

Create an application that connects to the PopulationDB.mdf database and allows the user to perform the following:

- Use data-bound controls to add new rows to the database, change existing rows, and delete rows.
- Sort the list of cities by population, in ascending order.
- Sort the list of cities by population, in descending order.
- Sort the list of cities by name.
- Get the total population of all of the cities.
- Get the average population of all of the cities.
- Get the highest population.
- Get the lowest population.

| Data Type | Description |
| :--- | :--- |
| bool | A variable to store the Boolean values `true` and `false`. |
| byte | An unsigned 8-bit integer to store values in the range of 0 through 255. |
| sbyte | A signed 8-bit integer to store values in the range of -128 through 127. |
| char | A 16-bit variable to hold a Unicode character. |
| decimal | A 128-bit variable to hold real numbers, rounded to 28 digits of precision, in the range of -7.9 x 10^28 to 7.9 x 10^28. |
| double | A 64-bit variable to hold real numbers, rounded to 15 digits of precision, in the range of ±5.0 x 10^-324 to ±1.7 x 10^308. |
| float | A 32-bit variable to hold real numbers rounded to 15 digits of precision, in the range of -3.4 x 10^38 to +3.4 x 10^38. |
| int | A signed 32-bit integer to store values in the range of -2,147,483,648 through 2,147,483,647. |
| uint | An unsigned 32-bit integer to store values in the range of 0 through 4,294,967,295. |
| long | A signed 64-bit integer to store values in the range of -9,223,372,036,854,775,808 through 9,223,372,036,854,775,807. |
| ulong | An unsigned 64-bit integer to store values in the range of 0 through 18,446,744,073,709,551,615. |
| short | A signed 16-bit integer to store values in the range of -32,768 through 32,767. |
| ushort | An unsigned 16-bit integer to store values in the range of 0 through 65,535. |
| string | A variable to hold strings. |
