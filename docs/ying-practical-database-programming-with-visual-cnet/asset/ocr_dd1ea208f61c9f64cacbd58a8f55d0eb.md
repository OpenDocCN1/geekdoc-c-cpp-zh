```
SqlParameter paramUserName = new SqlParameter();
SqlParameter paramPassWord = new SqlParameter();
paramUserName.ParameterName = "@Param1";
paramUserName.Value = txtUserName.Text;
paramPassWord.ParameterName = "@Param2";
paramPassWord.Value = txtPassWord.Text;
```

Figure 3.6 Example of initializing the property of a Parameter object.

tor is replaced by the keyword LIKE for two parameters. This change is required by the SQL Server Data Provider.

Then you need two Parameter objects associated with your Command object. An example of initializing these two Parameter objects is shown in Figure 3.6.

In this example, two ParameterName properties are assigned with two dynamic parameters, "@Param1" and "@Param2", respectively. Both Param1 and Param2 are nominal names of the dynamic parameters and an @ symbol is prefixed before each parameter since this is the requirement of the SQL Server database when a dynamic parameter is utilized in an SQL statement.

You can see from this piece of code, the name of each parameter you used for each Parameter object must be identical with the name you defined in your SQL statement. Since the SQL Server and Oracle Data Provider use Named Parameter Mapping, you do not need to worry about the order in which you added Parameter objects into the Parameters collection of the Command object.

To add Parameter objects into a Parameter collection of a Command object, you need to use some methods defined in the ParameterCollection class.

# 3.4.3.4 Methods of ParameterCollection Class

Each ParameterCollection class has more than 10 methods, but only two of them are most often utilized in the data-driven applications, which are Add() and AddWithValue() methods. Each Parameter object must be added into the Parameters collection of a Command object before you can execute that Command object to perform any data query or data action.

As we mentioned in the last section, you do not need to worry about the order in which you add the parameter into the Parameter object if you are using a Named Parameter Mapping Data Provider such as an SQL Server or an Oracle. But you must pay attention to the order in which you add the parameter into the Parameter object if you are using a Positional Parameter Mapping Data Providers such as an OLE DB or an ODBC.

To add Parameter objects to an Parameters collection of a Command object, two popular ways are generally adopted, Add() method and AddWithValue() method. The Add() method is an overloaded method, and it has five different protocols, but only two of them are widely used. The protocols of these two methods are shown below.

```
ParameterCollection.Add(SqlParameter value);
ParameterCollection.Add(string parameterName, Object Value);
```

The first method needs a Parameter object as the argument, and that Parameter object should have been created and initialized before you call this Add() method to add it into the collection if you want to use this method.