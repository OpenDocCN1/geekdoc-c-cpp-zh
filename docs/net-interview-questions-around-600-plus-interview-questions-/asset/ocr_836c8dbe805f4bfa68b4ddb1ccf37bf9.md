Finally loop through the reader and fill the list box. If old VB programmers are expecting the movenext command it's replaced by Read() which returns true if there is any data to be read. If the .Read() return's false that means that it's end of datareader and there is no more data to be read.

```
Do While objReader.Read()
lstData1.Items.Add(objReader.Item("FirstName"))
Loop
```

Do not forget to close the connection object.

> Note : In "LoadData" you will see that connectionstring is stored in Web.config file and is loaded using "AppSettings.Item("ConnectionString")". While running this sample live on your database do not forget to change this connectionstring accordingly to your machine name and SQL SERVER or else the source code will not run.

# (B) How do we use stored procedure in ADO.NET and how do we provide parameters to the stored procedures?

ADO.NET provides the SqlCommand object which provides the functionality of executing stored procedures.

> Note : Sample code is provided in folder "WindowsSql\ClientCommand". There are two stored procedures created in same database "Employees" which was created for the previous question.

```
CREATE PROCEDURE SelectByEmployee @FirstName nvarchar(200) AS
SELECT FirstName From Employees where FirstName like @FirstName + '%'
CREATE PROCEDURE SelectEmployee AS
SELECT FirstName From Employees
If txtEmployeeName.Text.Length = 0 Then
    objCommand = New SqlCommand("SelectEmployee")
Else
    objCommand = New SqlCommand("SelectByEmployee")
    objCommand.Parameters.Add("@FirstName",
    Data.SqlDbType.NVarChar, 200)
    objCommand.Parameters.Item("@FirstName").Value =
    txtEmployeeName.Text.Trim()
End If
```

In the above sample not much has been changed only that the SQL is .moved to the stored procedures. There are two stored procedures one is "SelectEmployee" which selects all the employees and the other is "SelectByEmployee" which returns employee name starting with a specific character. As you can see to provide parameters to the stored procedures we are using the parameter object of the command object. In such question interviewer expects two simple answers one is that we use command object to execute stored procedures and the parameter object to provide parameter to the stored