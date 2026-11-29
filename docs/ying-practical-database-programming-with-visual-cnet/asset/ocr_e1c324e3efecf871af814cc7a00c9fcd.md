# ## 7.6 UPDATE AND DELETE DATA FOR SQL SERVER DATABASE USING RUNTIME OBJECTS

Now let's first develop the sample project SQLUpdateDeleteRTObject to update and delete data in the SQL Server database using the runtime objects method. Recall in Sections 5.19.2.3 to 5.19.2.7 in Chapter 5, we discussed how to select data for the Faculty, Course, and Student Form windows using the runtime objects method. For the Faculty Form, a regular runtime selecting query is performed, and for the Course Form, a runtime joined-table selecting query is developed. For the Student table, the stored procedures are used to perform the runtime data query.

Similarly in this part, we divide this discussion into two sections:

+   1. Update and delete data in the Faculty table from the Faculty Form window using the runtime objects method.
+   2. Update and delete data in the Faculty table from the Faculty Form using the runtime stored procedure method.

In order to avoid duplication of the coding, we will modify an existing project named SQLInsertRTObject developed in Chapter 6 to create our new project SQLUpdateDeleteRTObject used in this section.

Open Windows Explorer and create a new folder such as Chapter 7 if you have not, and then browse to the folder DBProjects(Chapter 6 located at the accompanying ftp site (See Chapter 1), and copy the project SQLInsertRTObject to the new folder C:\Chapter 7 we just created. Change the name of the project from SQLInsertRTObject to SQLUpdateDeleteRTObject. Double-click on the SQLUpdateDeleteRTObject.csproj to open this project.

On the opened project, perform the following modifications to get our desired project:

+   * Go to ProjectSQLUpdateDeleteRTObject Properties menu item to open the project's property window. Change the Assembly name and the Default namespace from SQLInsertRTObject to SQLUpdateDeleteRTObject, respectively.
+   * Click on the Assembly Information button to open the Assembly Information dialog box, and change the Title and the Product to SQLUpdateDeleteRTObject. Click on OK to close this dialog box.
+   * Change the project namespace for all project files from SQLInsertRTObject to SQLUpdateDeleteRTObject using the Find and Replace dialog box.

Go to the File|Save All to save those modifications. Now we are ready to develop our graphic user interfaces based on our new project SQLUpdateDeleteRTObject.

# ## 7.6.1 Update Data in Faculty Table for SQL Server Database

Let's first discuss updating data in the Faculty table for the SQL Server database. To update data in the Faculty data table, we do not need to add any new window forms, and we can use the Faculty Form window as the user interface. However, we need to perform the following four steps to modify this project: