![](bbox=[0.19, 0.1, 0.68, 0.34])

Figure 6.23 Testing status of the data validation with the faculty photo.

Insert Faculty Form window, check the Faculty Photo checkbox, and enter this path into the Photo Location textbox. Complete all other textboxes with the suitable new faculty information listed above, and then click on the Insert button to insert this new record into the database. Now click the Back button to close the Insert Faculty Form window. Select the new inserted faculty member, Ali Mhamed, from the ComboName box and click on the Select button from the Faculty Form window to validate this data insertion. Your running result should match the one shown in Figure 6.23.

Click on the Back and then the Exit buttons from the Faculty Form and the Selection Form windows to terminate the project. Our data insertion project is very successful! You can test to insert a new faculty record without the faculty photo if you like to do that. A MessageBox would be displayed to indicate that no faculty photo can be found for that situation.

A completed project, InsertWizard Project, is located at the folder DBProjects\Chapter 6 located at the accompanying ftp site (see Chapter 1). In the next section, we will discuss how to insert new data into the database using the SQL Server database.

# 6.3 INSERT DATA INTO SQL SERVER DATABASE USING SAMPLE PROJECT SQLINSERTWIZARD

In this section, we discuss how to insert data into the SQL Server database. Basically there is no significant difference between inserting data into the Microsoft Access or SQL Server databases. For both kinds of databases, one can use either method provided by the TableAdapter class we discussed in the last section, such as the TableAdapter.Insert() or the TableAdapter.Update(), to insert new records into the database. A small difference between these two databases is that you cannot call the stored procedures to insert new records into the Microsoft Access database by using the TableAdapter (you can do that using the runtime objects method by executing the ExecuteNonQuery() method); however, you can do that for the SQL Server database by using the TableAdapter. In this part, we first concentrate on data insertion using the two TableAdapter methods, and then we discuss how to insert data using the stored procedure method in the next part.