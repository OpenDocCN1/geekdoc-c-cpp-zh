To save time and space, we can modify an existing Web Service project WebServiceSQLInsert we developed in Section 9.4 to make it our new Web Service project WebServiceSQLUpdateDelete.

# 9.5.1 Modify Existing Web Service Project

Open Windows Explorer and create a new folder Chapter 9 if you have not created it. Then browse to the folder DBProjects/Chapter 9 located at the accompanying ftp site (see Chapter 1), and select the Web Service project WebServiceSQLInsert. Copy this project and paste it into our new folder C:\Chapter 9 on our computer. Rename this project WebServiceSQLUpdateDelete.

Open Visual Studio.NET 2008 and our new Web Service project WebServiceSQLUpdateDelete. Perform the following modifications to this project:

+   1. Expand the App_Code folder from the Solution Explorer window. Find and rename our base class from SQLInsertBase.cs to SQLBase.cs by right-clicking on this class file and select the Rename item from the pop-up menu.
+   
+   2. In a similar way, rename our code-behind page from WebServiceSQLInsert.cs to WebServiceSQLUpdateDelete.cs.
+   
+   3. Rename our main Web Service page from WebServiceSQLInsert.asmx to WebServiceSQLUpdateDelete.asmx in a similar way.
+   
+   4. Double-click on our new Web main page WebServiceSQLUpdateDelete.asmx to open it, and make the following changes to the top coding line:
+      a. From: `CodeBehind="--/App_Code/WebServiceSQLInsert.cs"`
+      To: `CodeBehind="--/App_Code/WebServiceSQLUpdateDelete.cs"`
+      b. From: `Class="WebServiceSQLInsert"`
+      To: `Class="WebServiceSQLUpdateDelete"`
+   
+   5. Open Visual Studio.NET 2008 and our new Web Service project. Then double-click on our new base class file SQLBase and perform the following modifications to the class name and the first two member data:
+      a. Change the name of the class and the constructor from SQLInsertBase to SQLBase.
+      b. Change `public bool SQLInsertOK;` to `public bool SQL0K;`.
+      c. Change `public string SQLInsertError;` to `public string SQLError;`.
+   
+   6. Double-click on our new code-behind page WebServiceSQLUpdateDelete.cs from the Solution Explorer window to open it. Change the name of our Web class, which is located after the access mode public class, and the name of the constructor from WebServiceSQLInsert to WebServiceSQLUpdateDelete.

Go to the File|Save All menu item to save these modifications. Next let's concentrate on the modifications to the related Web methods.

# 9.5.2 Modify Related Web Methods

These modifications include:

+   1. Remove the Web method SQLInsertDataSet() from this project since we do not need this method to perform either data updating or deleting actions.