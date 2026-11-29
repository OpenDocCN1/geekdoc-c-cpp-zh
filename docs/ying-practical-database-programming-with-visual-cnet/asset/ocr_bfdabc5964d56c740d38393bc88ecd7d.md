+   - The Select button' Click method in the Course Form—change the joint query ON clause from "ON (Course.faculty_id LIKE Faculty.faculty_id) AND (Faculty.faculty_name LIKE @name)" to "ON (Course.faculty_id = Faculty.faculty_id) AND (Faculty.faculty_name = \"name\")".
+   - The Insert button's Click method in the Insert Faculty Form—change the VALUES clause from "VALUES (@faculty_id,@faculty_name,@office,@phone, @college,@title,@email)" to "VALUES (:faculty_id, :faculty_name, :office,:phone, :college,:title,:email)".

Open these methods and perform the modifications to the query strings.

The final modification is for the user-defined InsertParameters() method in the Insert Faculty Form. Change the data type of the inserting parameters from SqlDbType to OracleType for all seven inserted parameters. Also remove the @ symbol before each parameter in the Add() method.

At this point, we finished modifications to our new project OracleInsertRTOObject, and you can run the project to test the data insertion to the Oracle database. A completed project OracleInsertRTOObject can be found from the folder DBProjects\Chapter 6 located at the accompanying ftp site (see Chapter 1).

In the next section, we will discuss how to insert data using the LINQ query methods.

# 6.9 INSERT DATA INTO DATABASE USING LINQ QUERIES

As discussed in Chapter 4, Language-Integrated Query (LINQ) is a ground-breaking innovation in Visual Studio 2008 and the .NET Framework version 3.5 that bridges the gap between the world of objects and the world of data. In Visual Studio.NET you can write LINQ queries in C# with SQL Server databases, XML documents, ADO.NET DataSets, and any collection of objects that supports IEnumerble or the generic IEnumerable<T> interface.

LINQ can be considered as a pattern or model that is supported by a collection of so-called Standard Query Operator methods we discussed in Section 4.1, and all those Standard Query Operator methods are static methods defined in either IEnumerble or IQueryable classes in the namespace System.Linq. The data operated in LINQ query are object sequences with the data type of either IEnumerble<T> or IQueryable<T>, where T is the actual data type of the objects stored in the sequence.

LINQ is composed of three major components: LINQ to Objects, LINQ to ADO.NET, and LINQ to XML. Where LINQ to ADO.NET contains LINQ to DataSet, LINQ to SQL, and LINQ to Entities. Because there is no LINQ to the Oracle model available, we will concentrate our discussion on inserting data into the SQL Server database using the LINQ to SQL model.

Generally, the popular method to insert a new record into the database using the LINQ query follows the three steps listed below:

+   1. Create a new object that includes the column data to be submitted.
+   2. Add the new row object to the LINQ to SQL Table collection associated with the target table in the database.
+   3. Submit the change to the database.