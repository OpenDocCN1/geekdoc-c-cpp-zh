
based on the student_id retrieved from the first stored procedure. Compile this package after it is created to confirm that it works.

- 5. Try to use the OleDb data provider to replace either the SQL Server or the Oracle data provider for the SQLSelectRTOObject or the OracleSelectRTOObject project to perform the similar data query jobs for the Faculty form.

- 6. Use LINQ to SQL to perform the data query to Student and StudentCourse tables for the Student form in SQLSelectRTOObject project. For your reference, a sample project can be found in the folder DBProjects/Chapter 5 located at the accompanying ftp site (see Chapter 1). In that project, the DataReader method is used to perform the data query for the Student form.

- 7. Develop the data query for the Student form to retrieve data from both Student and StudentCourse tables using Oracle Database 10g XE. Use LINQ to DataSet to perform this query. The desired way is to use an Oracle Package to build this query.

## Data Inserting with Visual C#.NET

We spent a lot of time discussing and explaining data query in the last chapter by using two different methods. In this chapter, we will concentrate on inserting data into the DataSet and the database. Inserting data into the DataSet, or inserting data into the data tables embedded in the DataSet, is totally different from inserting data into the database, or inserting data into the data tables in the database. The former only inserts data into the mapping of the data table in the DataSet, and this has nothing to do with the real data tables in the database. In other words, the data inserted into the mapped data tables in the DataSet are not inserted into the data tables in the real database. The latter inserts the data into the data tables in the real database.

As you know, ADO.NET provides a disconnected working mode for the database access applications. The so-called disconnected mode means that your data-driven applications will not always keep the connection with your database, and this connection may be disconnected after you set up your DataSet and load all data from the data tables in your database into those data table mappings in your DataSet. Most of the time you are just working on the data between your applications and your data table mappings in your DataSet. The main reason of using this mode is to reduce the overhead of a large number of connections to the database and improve the efficiency of data transferring and implementations between the users’ applications and the data sources.

The two parts in this chapter will show readers how to insert data into the database: inserting data into the database using the Visual Studio .NET design tools and wizards and inserting data to the database using the runtime objects method.

When finished this chapter, you will:

- Understand the working principle and structure of inserting data to the database using the Visual Studio.NET design tools and wizards.
- Understand the procedures of how to configure the TableAdapter object by using the TableAdapter Query Configuration Wizard and build the query to insert data into the database.
- Design and develop special procedures to validate data before and after data insertion.
- Understand the working principle and structure of inserting data to the database using the runtime objects method.
- Insert data into the DataSet using LINQ to DataSet and insert data into the database using LINQ to SQL queries.
- Design and build stored procedures to perform the data insertion.

To successfully complete this chapter, you need to understand topics such as fundamentals of databases, which were introduced in Chapter 2, ADO.NET, which was discussed in Chapter 3, and introduction to LINQ, which was presented in Chapter 4. Also a sample database CSE_DEPT that was developed in Chapter 2 will be used throughout this chapter.

In order to save time and avoid repetition, we will use a sample project named SampleWizards developed in the last chapter to demonstrate data insertion. Recall that some command buttons on the different form windows in that project have not been coded, such as Insert, Update, and Delete, and those buttons, or the event methods related to those buttons, will be developed and coded in this chapter. We only concentrate on the coding for the Insert button in this chapter.

### PART I DATA INSERTING WITH VISUAL STUDIO.NET DESIGN TOOLS AND WIZARDS

In this part, we discuss inserting data into the database using the Visual Studio.NET design tools and wizards. We develop two methods to perform this data insertion: First, we use the TableAdapter DBDirect method, TableAdapter.Insert(), to directly insert data into the database. Second, we show readers how to insert data into the database by first adding new records into the DataSet, and then updating new records from the DataSet to the database using the TableAdapter.Update() method. Both methods utilize the TableAdapter's direct and indirect methods to complete the data insertion. The database we use is the Microsoft Access 2007 database, CSE_DEPT.accdb, which was developed in Chapter 2 and is located in the folder Database\Access located at the accompanying site: http://ftp.wiley.com/public/sci_tech_med/practical_database. Of course, you can try to use any other databases such as Microsoft SQL Server 2005 or Oracle Database 10g XE. The only issue is that you need to select and connect to the correct database when you use the Data Source window to set up your data source for your Visual C#.NET data-driven applications.

### 6.1 INSERT NEW DATA INTO A DATABASE

Generally, there are many different ways to insert new data into the database in Visual C#.NET. Normally, however, three methods are widely utilized:

- 1. Use the TableAdapter's DBDirect methods, specifically the TableAdapter.Insert() method.
- 2. Use the TableAdapter's Update() method to insert new records that have already been added into the DataTable in the DataSet.
- 3. Use the Command object combined with the ExecuteNonQuery() method.

When using method 1, one can directly access the database and execute commands such as TableAdapter.Insert(), TableAdapter.Update(), and TableAdapter.Delete() to manipulate data in the database without requiring DataSet or DataTable objects to reconcile changes in order to send updates to a database. As we mentioned at the beginning of this chapter, inserting data into a table in the DataSet is different with inserting data into a table in the database. If you are using the DataSet to store data in your applications, you need to use the TableAdapter.Update() method since the Update() method can trigger and send all changes (updates, inserts, and deletes) to the database. A good habit is to use the TableAdapter.Insert() method when your application uses objects to store data (e.g., you are using textboxes to store your data) or when you want finer control over creating new records in the database.

In addition to inserting data into the database, method 2 can be used for other data operations such as updating and deleting data from the database. You can build associated command objects and assign them to the appropriate TableAdapter properties such as UpdateCommand and DeleteCommand. The point is that when these properties are executed, the data manipulations only occur in the data table in the DataSet, not in the database. In order to make these data modifications occur in the real database, the TableAdapter’s Update() method is needed to send these modifications to the database.

Actually, the terminal execution of inserting, updating, and deleting data of both methods 1 and 2 is performed by method 3. In other words, both methods 1 and 2 need method 3 to complete these data manipulations, which means that both methods need to execute the Command object; more precisely, the ExecuteNonQuery() method of the Command object finishes those data operations against the database.

Because methods 1 and 2 are relatively simple, in this part we will concentrate on inserting data into the database using the TableAdapter methods. First, we discuss how to insert new records directly into the database using the TableAdapter.Insert() method. Second, we show readers how to insert new records into the DataSet and then into a database using the TableAdapter.Update() method. Method 3 will be discussed in Part II since it contains more complicated coding related to the runtime objects method.

### 6.1.1 Insert New Records into a Database Using TableAdapter.Insert Method

When you use the TableAdapter DBDirect method to perform data manipulations to a database, the main query must provide enough information for the DBDirect methods to be created correctly. The so-called main query is the default or original query method such as Fill() and GetData() when you first open any TableAdapter by using the TableAdapter Configuration Wizard. Enough information means that the data table must contain completed definitions. For example, if a TableAdapter is configured to query data from a table that does not have a primary key column defined, it does not generate DBDirect methods. Table 6.1 lists three TableAdapter DBDirect methods.

It can be found from Table 6.1 that the TableAdapter.Update() method has two functionalities: One is to directly make all changes in the database based on the parameters contained in the Update() method, and another job is to update all changes made in the DataSet to the database based on the associated properties of the TableAdapter, such as the InsertCommand, UpdateCommand, and DeleteCommand.
