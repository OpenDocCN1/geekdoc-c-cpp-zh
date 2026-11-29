```
SqlParameter paramUserName = new SqlParameter();
SqlParameter paramPassWord = new SqlParameter();
paramUserName.ParameterName = "@Param1";
paramUserName.Value = txtUserName.Text;
paramPassWord.ParameterName = "@Param2";
paramPassWord.Value = txtPassWord.Text;
..................................................
sqlCommand.Parameters.Add(paramUserName);
sqlCommand.Parameters.Add(paramPassWord);
..................................................
sqlCommand.Parameters.AddWithValue("@Param1", txtUserName.Text);
sqlCommand.Parameters.AddWithValue("@Param2", txtPassWord.Text);
```

Figure 3.7 Two methods to add Parameter objects.

The second method contains two arguments. The first one is a String that contains the ParameterName and the second is an object that includes the value of that parameter.

The AddWithValue() method is similar to the second Add() method with the following protocol:

```
ParameterCollection.AddWithValue(string parameterName, Object Value);
```

An example of using these two methods to add Parameter objects into a Parameters collection is shown in Figure 3.7. The top section is used to create and initialize the Parameter objects, which we have discussed in previous sections.

First the Add() method is executed to add two Parameter objects, paramUserName and paramPassWord to the Parameters collection of the Command object sqlCommand. To use this method, two Parameter objects should have been initialized.

The Parameters property in the Command class is a collection of a set of Parameter objects. You need first to create and initialize a Parameter object, and then you can add that Parameter object to the Parameters collection. In this way, you can assign that Parameter object to a Command object.

The second way to do this job is to use the AddWithValue() method to add these two Parameter objects, which is similar to the second protocol of the Add() method.

# 3.4.3.5 Constructor of Command Class

The constructor of the Command class is an overloaded method and it has multiple protocols. Four popular protocols are listed in Figure 3.8 (an SQL Server Data Provider is used as an example).

The first constructor is a blank one without any argument. You have to create and assign each property to the associated property of the Command object separately if you want to use this constructor to represent a new Command object.