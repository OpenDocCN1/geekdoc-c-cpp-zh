![](bbox=[0.19, 0.1, 0.9, 0.36])

Figure 2.24 New table window.

find that a new database named CSE_DEPT is created, and it is located under the Database folder in the Object Explorer window.

Then you need to create data tables. For this sample database, you need to create five data tables: Login, Faculty, Course, Student, and StudentCourse. Expand the CSE_DEPT database folder by clicking on the plus symbol next to it. Right-click on the Tables folder and select the New Table item, a new table window is displayed, which is shown in Figure 2.24.

# 2.10.1 Create Login Table

A default data table named dbo.Table_1 is created as shown in Figure 2.24. Three columns are displayed in this new table: Column Name, Data Type, and Allow Nulls, which allow you to enter the name, the data type, and checkmark for each column. You can check the checkbox if you allow that column to be empty, otherwise do not check it if you want that column to contain a valid data. Generally for the column that has been selected to work as the primary key, you should not check the checkbox associated with that column.

The first table is Login table, which has four columns with the following column names: user_name, pass_word, faculty_id, and student_id. Enter those four names into the four Column Names columns. The data types for these four columns are all nvarchar(50), which means that this is a varied character type with a maximum letters of 50. Enter those data types into each Data Type column. The first column user_name is selected as the primary key, so leave the checkbox blank for that column and check the other three checkboxes.

To make the first column user_name as a primary key, click on the first row and then go to the Toolbar and select the primary key (displayed as a key) tool. In this way, a symbol of the primary key is displayed on the left of this row, which is shown in Figure 2.24.