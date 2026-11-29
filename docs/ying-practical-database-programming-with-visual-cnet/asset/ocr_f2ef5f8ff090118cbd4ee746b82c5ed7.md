```
SqlParameter sqlParameter = new SqlParameter();
SqlParameter sqlParameter = new SqlParameter(ParamName, obValue);
SqlParameter sqlParameter = new SqlParameter(ParamName, sqlDbType);
SqlParameter sqlParameter = new SqlParameter(ParamName, sqlDbType, intSize);
```

Figure 3.5 Four constructors of the Parameter class.

# Table 3.4 Data Types and Associated Data Providers

| Data Type | Associated Data Provider |
|---|---|
| OdbcType | ODBC Data Provider |
| OleDbType | OLE DB Provider |
| SqlDbType | SQL Server Data Provider |
| OracleType | Oracle Data Provider |

Parameter object. Three popular properties of a Parameter object are:

+   - ParameterName
+   - Value
+   - DbType

The first property ParameterName contains the name of the selected parameter. The second property Value is the value of the selected parameter and it is an object. The third property DbType is used to define the data type of the selected parameter.

All parameters in the Parameter object must have a Db type, and you can indicate a data type for a selected parameter by specifying the DbType property. ADO.NET and ADO.NET Data Provider have different definitions for the data types they provided. DbType is the data type used by ADO.NET, but ADO.NET Data Provider has another four different popular data types and each one is associated with a Data Provider. Table 3.4 lists these data types as well as the associated Data Providers.

Even the data types provided by ADONET and ADO.NET Data Provider are different, but they have a direct connection between them. As a user, you can use any data type you like, and the other one will be automatically changed to the corresponding value if you set one of them. For example, if you will set the DbType property of an SqlParameter object to String, the SqlDbType parameter will be automatically set to Char. In this book, we always use the data types defined in the ADO.NET Data Provider since all parameters discussed in this section are related to different Data Providers. The default data type for the DbType property is String.

# 3.4.3.3 Parameter Mapping

When you add a Parameter object to the Parameters collection of a Command object by attaching Parameter object to the Parameters property of the Command class, the Command object needs to know the relationship between that added parameter and the parameters you used in your SQL query string such as a SELECT statement. In other words, the Command object needs to identify which parameter used in your SQL state-