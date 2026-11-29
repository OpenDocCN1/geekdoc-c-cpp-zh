+   - LogIn Form.Designer.cs
+   - Selection.Designer.cs
+   - Faculty Form.Designer.cs
+   - Course Form.Designer.cs
+   - Insert Faculty Form.Designer.cs

Open the Project Main Entry file Program.cs and change the namespace from SQLInsertRTOObject to OracleInsertRTOObject. In this section, we will use the Insert Faculty Form as an example to illustrate how to insert a new faculty record into the Faculty table in the Oracle Database 10g Express Edition (XE).

Now let's modify the Connection strings used in this project to make them match the Oracle database queries.

# 6.8.3 Modify Database Connection String

The Database Connection string is used to connect to the desired database based on the correct syntax and format related to the associated database. To make this modification, first we need to open the constructor of the LogIn form since the Connection string is defined in there.

Open the constructor of the LogIn form and change the name and the content of the Connection string, which is shown in Figure 6.66.

Let's take a close look at these modifications to see how they work.

+   A. Add the OracleClient namespace located at the namespace System.Data into this code window since we need to use data components related to the Oracle Data Provider to perform the data insertion against the Oracle database later.
+   B. Change the field-level Connection object's type to OracleConnection and the object's name to oraConnection. The accessing mode for this object is Public since we need to use this Connection object in all of our forms later to perform the data insertions.
+   C. A Connection string has been modified based on the database connection requirement of Oracle and the procedure listed in Section 5.19.1. The Connection string indicates the detailed connection information, including the name of the data provider, the location and the name of the database, and username and password used to access the database. In this case, no username and password are utilized for our database, so those two items are missing from this connection string. You can add those two pieces of information if your database did utilize them. The data source is XE, which is the database alias for your application. The user ID is our sample database name, CSE_DEPT, and the password is the one you created when you download the Oracle Database 10g XE. Refer to Section 5.20.2 to get a detailed description of this connection string. An addition operator (+) can be used to concatenate multiple substrings to form a complete connection string for the Oracle database.
+   D. By using the keyword new, we create a new instance of the Connection class oraConnection with the Connection string we just built in step C.
+   E. A try...catch block is utilized here to try to catch any errors caused by opening a connection between our project and the Oracle database file, and furthermore connecting our project to the database we selected. The advantage of using this kind of strategy is to avoid unnecessary system debug processes and simplify this debug procedure.