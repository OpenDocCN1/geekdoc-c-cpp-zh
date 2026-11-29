the project SQLInsertRTObject. Open Windows Explorer to create a new folder such as Chapter 6 if you have not done that, and then copy the project SQLInsertRTObject from the folder DBProjects(Chapter 6 located at the accompanying ftp site (see Chapter 1) to our new folder Chapter 6. Change the name of this project to OracleInsertRTObject, which includes the following files:

+   * OracleInsertRTObject.sln
+   * OracleInsertRTObject.csproj
+   * OracleInsertRTObject.exe
+   * OracleInsertRTObject.pdb
+   * OracleInsertRTObject.ghost.exe
+   * OracleInsertRTObject.xml

To rename the last four files, you need to use the Project Properties window. Open the Project Properties window, and then change the names for the Assembly name and the Default namespace to OracleInsertRTObject. Then click on the Assembly Information button to open the Assembly Information dialog box, and change the Title box and the Product to OracleInsertRTObject. Click on the OK button to close that dialog box.

Basically, we need to perform the following modifications:

+   1. Remove the Student and SP Forms—we do not need these two forms.
+   2. Modify the Selection Form—remove the Student and SP Form objects.
+   3. Add the Oracle reference and the Oracle namespace—all Oracle data components are defined there.
+   4. Modify the project namespace for the form windows—from SQLInsertRTObject to OracleInsertRTObject.
+   5. Modify the database Connection string—make it connect to the Oracle database.
+   6. Modify login username and password query strings—complete the login process.
+   7. Modify the Faculty table query string—select the correct faculty information.
+   8. Modify other forms—change the connection object and prefix of the data components.

To perform the first modification, open our new project OracleInsertRTObject and the Solution Explorer window. Right-click on the SP Forms.cs and the Student Forms.cs items, and click on the Delete item to remove these two forms. Modification item 2 is related to the Selection Form. Refer to Section 6.7.2 and Figure 6.60 to perform this modification. Modification items 5 and 6 are included in the LogIn Form window with the LogIn data table, and modification item 7 is performed in the Faculty Form with Faculty data table in the Oracle database. Let's do these modifications one by one starting from modification item 3.

# 6.8.1 Add Oracle Reference and Oracle Namespace

Unlike Microsoft Access and SQL Server databases, Visual Studio.NET does not set the Oracle namespace as a default data namespace for the database programming. Therefore we need to add this namespace as a reference to our new project before we can utilize