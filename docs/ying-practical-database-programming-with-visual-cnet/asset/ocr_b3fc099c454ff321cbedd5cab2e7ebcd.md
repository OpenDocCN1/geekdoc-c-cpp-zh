SetSQLResult to SetOracleResult. Change the first member data from SQLInsertOK to OracleInsertOK.

+   D. Change the name of the method from SQLConn to OracleConn. Change the second member data from SQLInsertError to OracleInsertError.

+   E. Change the prefix from sql to ora for all data objects.

+   F. Modify the dynamic name for the input parameter by replacing the SQL assignment operator `LIKE` before the nominal name Name with the Oracle assignment operator `=`.

+   G. Modify the nominal name of the input parameter by removing the @ symbol before the nominal name Name. Also change the data type of this input parameter from SqlDbType.Text to OracleType.VarChar.

+   H. Since the next queries to use the different parameters, the Parameters collection must be cleaned up using the Clear() method to remove the previous parameter objects. This is very important. An Oracle database exception will be encountered if this cleaning job is not performed.

+   I. Modify the nominal names for all seven input parameters by removing the @ symbol before each nominal name. Also change the data type of the top five input parameters from SqlDbType.Text to OracleType.VarChar, and change the data type of the last two input parameters from SqlDbType.Int to OracleType.Int32.

+   J. Change the prefix from sql to ora for all following data objects. Also change the name of the returned instance from SetSQLResult to SetOracleResult. Change the second member data from SQLInsertError to OracleInsertError.

+   K. This is the same function we discussed in step H. However, this cleaning job is unnecessary in the SQL Server database operations.

+   L. Modify the dynamic name for the input parameter by replacing the SQL assignment operator `LIKE` before the nominal name FacultyID with the Oracle assignment operator `=`.

+   M. Modify the nominal name of the input parameter by removing the @ symbol before the nominal name FacultyID. Also change the data type of this input parameter from SqlDbType.Text to OracleType.VarChar.

+   N. Change the prefix from sql to ora for all data objects used in this method.

# ## 9.10.7 Modify Web Method GetSQLInsertCourse and Related Methods

The function of this method is to retrieve the detailed information for a selected course_id that works as an input parameter to this method. An Oracle package is executed to perform this data action and store the retrieved information to an instance that will be returned to the calling procedure.

The following three modifications must be performed for this Web method:

+   1. Modify the codes of this Web method.

+   2. Modify the related user-defined FillCourseDetail() method.

+   3. Modify the content of the query string and create a new Package that contains a stored procedure.