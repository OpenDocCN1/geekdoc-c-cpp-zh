+   1. Change the data type of the passed argument ErrSource from SQLInsertBase to SQLBase.
+   2. Change the first instruction from ErrSource.SQLInsertOk = false; to ErrSource.SQLOk = false;,
+   3. Change the second instruction from MessageBox.Show(ErrSource.SQLInsertError); to MessageBox.Show(ErrSource.SQLError);

Next let's develop a new Web method SQLDeleteSP to perform the data deleting action.

# 9.5.2.4 Add New Web Method SQLDeleteSP

As we discussed in Section 7.1.1, to delete a record from a relational database, one needs to follow the operation steps listed below:

+   1. Delete records that are related to the parent table using the foreign keys from child tables.
+   2. Delete records that are defined as primary keys from the parent table.

In other words, to delete one record from the parent table, all records that are related to that record as foreign keys and located at different child tables must be deleted first. In our case, in order to delete a record using the course_id as the primary key from the Course table (parent table), one must first delete those records using the course_id as a foreign key from the StudentCourse table (child table). Fortunately we have only one child table related to our parent table in our sample database. Refer to Section 2.5 and Figure 2.5 in Chapter 2 to get a clear relationship description among different data tables in our sample database.

From this discussion, it can be found that to delete a course record from our sample database two deleting queries need to be performed: The first query is used to delete the related records from the child table or StudentCourse table, and the second query is used to delete the target record from the parent table or Course table. Fortunately we have set a Cascaded mode for the Delete Rule when we built the relationship between our data tables in our sample database. Refer to Section 2.10.4.5 in Chapter 2 to get more detailed discussions about this issue. The Cascaded Delete mode means that if a record is deleted from the parent table, all related records in the child tables will also be deleted automatically by the database engine. To save time and space as well as the efficiency, we prefer to place this deleting query into a stored procedure named WebDeleteCourseSP(), that we will develop in the following section. A single input parameter course_id is passed into this stored procedure as the primary key. At this moment, we just assume that we have already developed that stored procedure and will use it in this Web method.

Open our Web Service project and our code-behind page WebServiceSQLUpdateDelete.cs. Create the Web method SQLDeleteSP(), which is shown in Figure 9.75. Let's take a closer look at this piece of code to see how it works.

+   A. The name of this Web method is SQLDeleteSP, and the returned data type is our modified base class SQLBase.
+   B. The content of the query string is equal to the name of the stored procedure we will develop soon. The point is that the name used in this query string must be identical with the name used in our store procedure later. Otherwise a running error may be encountered since the stored procedure is identified by its name as the project runs.