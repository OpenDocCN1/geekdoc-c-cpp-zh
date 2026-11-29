
## 4.6 LINQ to SQL

As we mentioned in the previous section, LINQ to SQL belongs to LINQ to ADO.NET, and it is a subcomponent of LINQ to ADO.NET. LINQ to SQL is absolutely implemented to the SQL Server database. Different databases need to use different LINQ models to perform the associated queries, such as LINQ to MySQL, LINQ to DB2, or LINQ to Oracle.

LINQ to SQL query is performed on classes that implement the IQueryable<T> interface. Since the IQueryable<T> interface is inherited from the IEnumerable<T> with additional components, therefore besides the SQO, the LINQ to SQL queries have additional query operators since it uses the IQueryable<T> interface.

LINQ to SQL is an application programming interface (API) that allows users to easily and conveniently access the SQL Server database from the SQO related to the LINQ. To use this API, you must first convert your data tables in the relational database that is built based on a relational logic model to the related entity classes that are built based on the objects model, and then set up a mapping relationship between your relational database and a group of objects that are instantiated from entity classes. The LINQ to SQL or the SQO will interface to these entity classes to perform the real database operations. In other words, each entity class can be mapped or is equivalent to a physical data table in the database, and each entity class's property can be mapped or is equivalent to a data column in that table. Only after this mapping relationship has been set up can one use the LINQ to SQL to access and manipulate data against the databases.

After entity classes are created and the mapping relationships between each physical table and each entity class has been built, the conversion for data operations between the entity class and the real data table is needed. The class DataContext will work in this role. Basically, the DataContext is a connection class used to establish a connection between your project and your database. In addition to this connection role, the DataContext also provides the conversion function to convert or interpret operations of the SQO for the entity classes to the SQL statements that can be run in real databases.

Two tools provided by LINQ to SQL are SQLMetal and the Object Relational Designer. With the help of these tools, users can easily build all required entity classes, set the mapping relationships between the relational database and the objects model used in LINQ to SQL, and create our DataContext object.

The difference between the SQLMetal and the Object Relational Designer is that the former is a console-based application but the latter is a window-based application. This means that the SQLMetal provides a DOS-like template, and the operations are performed by entering single commands into a black-white window. The Object Relational Designer provides a graphic user interface (GUI) and allows the user to drag-place tables represented by graphic icons into the GUI. Obviously, the second method or tool is more convenient and easier compared with the first one.

We will process this section in the following three parts:

- 1. LINQ to SQL entity classes and DataContext class
- 2. LINQ to SQL database operations
- 3. LINQ to SQL implementations

Let's start from the first part and provide an introduction to entity classes and DataContext object.

### 4.6.1 LINQ to SQL Entity Classes and DataContext Class

As we discussed in the last section, to use LINQ to SQL to perform data queries we must convert our relational database to the associated entity classes using either SQLMetal or Object Relational Designer tools. Also we need to set up a connection between our project and the database using the DataContext object. In this section, we show users how to create entity classes and add the DataContext object to connect to our sample database CSE_DEPT.mdf using a real project SQLSelectRTOObjectLINQ, which is a blank project with five form windows and is located in the folder DBProjects\Chapter 5 at the accompanying ftp site (see Chapter 1), and you can copy and paste it into your folder to use it:

The procedure to use LINQ to SQL to perform data actions against the SQL Server database can be described as a sequence:

- 1. Add the System.Data.Linq.dll assembly into the project that will use LINQ to SQL by adding the reference System.Data.Linq.
- 2. Create an entity class for each data table by using one of two popular tools: SQLMetal or Object Relational Designer.
- 3. Add a connection to the selected database using the DataContext class or the derived class from the DataContext class.
- 4. Use LINQ to SQL to access the database to perform the desired data actions.

Open the blank project SQLSelectRTOObjectLINQ and open the LogIn form window by clicking on it from the Solution Explorer window. We need to develop this form based on the steps listed above.

First, we need to add the System.Data.Linq.dll assembly into the project by adding the reference System.Data.Linq. We need to do this in two steps:

- 1. First, we need to add a reference to our project.
- 2. Second, we need to add a namespace to the code window of the related form.

Let's start from the first step. Right-click on our project SQLSelectRTOObjectLINQ from the Solution Explorer window, and select the Add Reference item from the pop-up menu to open the Add Reference dialog. Keep the default tab .NET selected and scroll down the list until you find the item System.Data.Linq. Select it by clicking on it and then click on the OK button to add this reference to our project.

Now open the code window of the LogIn form and add the namespace System.Data.Linq to the namespace declaration section in this code window.

Next we need to create entity classes to set up mapping relationships between each physical data table and the related entity class. We prefer to use the Object Relational Designer in this project since it provides a graphic user interface and is easy to use.

To open the Object Relational Designer, right-click on our project SQLSelectRTOObjectLINQ from the Solution Explorer window, and then select the item Add New Item from the pop-up menu to open the Add New Item dialog. On the opened dialog, select the item LINQ to SQL Classes by clicking on it, and enter CSE_DEPT.dbml into the Name box as the name for this intermediate DBML file, which is shown in Figure 4.40. Then click on the Add button to open this Object Relational Designer.

![](img/11be9e4dde15044cb2e8250d8afd8922_223_0.png)

Figure 4.40 Add New Item dialog.

The intermediate DBML file is an optional file when you create the entity classes, and this file allows you to control and modify the names of those created entity classes and properties; it gives you flexibility or controllability over the entity classes. You can use any meaningful name for this DBML file, but normally the name should be identical with the database's name. Therefore we used CSE_DEPT, which is our database's name as the name for this file. The opened Object Relational Designer is shown in Figure 4.41.

You can find that a CSE_DEPT.dbml folder has been added into our project in the Solution Explorer window, which is shown in Figure 4.41. Two related files, CSE_DEPT.dbml.layout and CSE_DEPT.designer.cs, are attached under that folder. The first file is basically the designer shown as a blank window in Figure 4.41, and the second file is autogenerated by the Object Relational Designer and it contains the codes to create a child class CSE_DEPTDataContext that is derived from the DataContext class. Four overloaded constructors of the child class CSE_DEPTDataContext are declared in this file.

Now we need to connect our sample SQL Server database CSE_DEPT to this project using the DataContext object. You can open our sample database file CSE_DEPT.mdf from the Server Explorer window if you connected this database to our project before. Otherwise you must add a new connection to our sample database. To do that, open the Server Explorer if it is not opened by going to View\Server Explorer menu item. Right-click on the Data Connections node and choose the Add Connection menu item to open the Add Connection dialog, which is shown in Figure 4.42.

Click on the Change button and select the Microsoft SQL Server Database File item from the Data source box, and click on the OK button to select this data source. Click on the Browse button to scan and find our sample database file CSE_DEPT.mdf on our computer, select this file, and click the Open button to add this database file into our connection object. You can test this connection by clicking on the Test Connection button and a successful connection message will be displayed if this connection is fine. One point to be noted is that you need to change the User Instance property to False if you reinstall
