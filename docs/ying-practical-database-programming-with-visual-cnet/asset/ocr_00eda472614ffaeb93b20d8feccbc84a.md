sary to update the primary key, or the faculty_id, in our Faculty table if we want to update any faculty information from the Faculty table in the database. Basically, it is much better to insert a new faculty record with a new faculty_id into the Faculty table than updating that record including the primary key faculty_id because the primary key or faculty_id is good for the lifetime of the database in actual applications. Therefore, based on the analysis above, we will perform the data updating for all columns in the Faculty table except the faculty_id in this section.

To delete records from related tables, we need to perform two steps: First, we need to delete records from the child tables, and then we can delete those records from the parent table. For example, if we want to delete a record from the Faculty table, first we need to delete those records that are related to the record to be deleted from the Faculty table from the LogIn and the Course tables (child tables), and then we can delete the record from the Faculty table (parent table).

We divide this discussion into three parts based on three types of databases we used in this book: using stored procedures to update and delete data in (1) Microsoft Access 2007 database, (2) SQL Server database, and (3) Oracle database.

To save time and space, we will not duplicate any project, and we want to modify some existing projects to create our desired projects.

# 7.8.1 Update and Delete Data in Access Database Using Stored Procedures

We want to modify the project SQLUpdateDeleteRTOObject to create our desired project AccessUpdateDeleteSP to discuss the data updating and deleting in the Faculty table using the stored procedures for the Microsoft Access database.

Perform the following tasks to finish this project.

+   1. Modify the existing project to access the Microsoft Access database.
+   2. Create stored procedures in the Microsoft Access database.
+   3. Call the stored procedure to update and delete the faculty information.
+   4. Confirm the updated and deleted faculty information.

Now let's start from the first part to modify the project.

# 7.8.1.1 Modify Existing Project

Open Windows Explorer and create a new folder such as Chapter 7 if you have not, and then browse to the folder DBProjects\Chapter 7 located at the accompanying ftp site (see Chapter 1). Copy the project SQLUpdateDeleteRTOObject to the new folder Chapter 7. Change the names of the solution and the project to AccessUpdateDeleteSP. Double-click on the AccessUpdateDeletePSproj to open this project.

On the opened project, perform the following modifications to get our desired project:

+   • Go to Projcetl AccessUpdateDeleteSP Properties menu item to open the project's property window. Change the Assembly name and the Default namespace from SQLUpdateDeleteRTOobject to AccessUpdateDeleteSP respectively.