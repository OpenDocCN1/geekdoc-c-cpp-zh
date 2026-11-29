
them into the LogInForm in this new project. Then replace the prefix acc, which precedes all Data Provider–dependent objects in the codes in this form, such as accConnection, accCommand, accDataReader, and accDataAdapter, with the prefix sql.

Note that when you copy the codes from the LogInForm in the AccessSelectRTOObject project and paste them into the same form in our current project SQLSelectRTOObject, you cannot copy and paste the whole body of the codes for each method that is created by the system. For example, the methods cmdTabLogIn_Click(), cmdReadLogIn_Click(), and cmdCancel_Click() are created by the Visual Studio as you double-click on the associated buttons from the design view of the LogIn form. To copy and paste the codes for these three methods, you need to perform the following operations:

- 1. Open the code window of the LogIn form from the AccessSelectRTOObject project and copy the codes inside the cmdTabLogIn_Click() method. This code does not include the header and the ender of this method, but only the content of this method.

- 2. Open the design view of the LogIn form (LogIn form window) from our current project SQLSelectRTOObject, double-click on the TabLogIn button to open this method, and then paste the codes we just copied into this method.

Perform the similar operations for the other two methods to finish this copy-and-paste operation.

One of the major differences between the LogInForm in this project and the same form in the project AccessSelectRTOObject is the connection string; therefore, as long as the connection string is modified and matched to the selected database or the data provider, most other codes can be used for this project without any modification.

## 5.19.2.1.1 Connect to Data Source with Runtime Objects

Since the connection job is the first thing we need to do before we can make any data query, we need to do the connection job in the constructor of this form object to allow the connection to be made first as the project runs. Open the Code window and find the constructor of this form. Enter the codes shown in Figure 5.107 into this part.

Let's see how this piece of code works.

- A. The namespace for the SQL Server Data Provider System.Data.SqlClient is added into this form to allow us to use all data components contained in that namespace.

- B. A global SQL Connection object SqlConnection is declared here. The accessing mode for this object is Public, which means that any object or method defined in this project can use this connection object to access the sample SQL Server database CSE_DEPT.

- C. An SqlConnection String is created here, and it is used to connect our project with the SQL Server database selected. Please note that this connection string is different from the one we created in the last project AccessSelectRTOObject. The Server parameter is assigned with a value localhost, which means that the SQL Server is installed in our local computer. The Data Source parameter is used to indicate the server name. In this case, since we install the server in our local computer, we can use the computer's name (YBA1) or the default wild name. \ followed by the server name (SQLEXPRESS) as the server name. To identify your computer's name, right-click on the My Computer icon on your computer screen, select and open the System Properties window by clicking on the View system information item from the System Tasks pane, then click on the Network Identification or Computer Name tab, and you can find your computer's full name. The Database we used for this project is an SQL sample database we developed in Chapter 2, CSE_DEPT.

```
using System.Data;
using System.Data.SqlClient;
using System.Data.Linq;
using System.Linq;
using System.Text;
using System.Windows.Forms;

namespace SQLSelectRTOObject
{
    public partial class LogInForm : Form
    {
        public SqlConnection sqlConnection;
        public LogInForm()
        {
            InitializeComponent();
            string sqlString = "Server=localhost;Data Source=.\\SQLEXPRESS;" +
            "Database=c:\\databases\\SQLSERVER\\CSE_DEPT.mdf;Integrated Security=SSPI";
            sqlConnection = new SqlConnection(sqlString);
            try
            {
                sqlConnection.Open();
            }
            catch (SqlException e)
            {
                MessageBox.Show("SQL Server Error.");
                MessageBox.Show("Error Code = " + e.ErrorCode);
                MessageBox.Show("Error Message = " + e.Message);
            }
            catch (InvalidOperationException e)
            {
                MessageBox.Show("Invalid message = " + e.Message);
            }
            if (sqlConnection.State != ConnectionState.Open)
            {
                MessageBox.Show("Database connection is Failed");
                Application.Exit();
            }
        }
    }
}
```

Figure 5.107 Coding for the database connection.

In this application, no usernames and passwords are utilized for our database. Instead, the standard Integrated Security is used here. You can add those two pieces of information if your database did utilize those two items.

- D. The new instance of the SqlConnection class is created and initialized with the connection string as the argument.

- E. A try ... catch block is utilized to try to catch any mistakes caused by opening this connection. The advantage of using this kind of strategy is to avoid unnecessary system debug processes and simplify this debug procedure. Both SqlException and InvalidOperationException are checked and caught.

- F. This step is used to confirm whether our database connection is successful. If not, an error message is displayed and the project is exited.

After a database connection is successfully made, we need to use this connection to access the SQL Server database to perform our data query job.

## 5.19.2.1.2 Coding Method 1: Using DataAdapter to Query Data

In this section, we show the readers how to create and use the runtime objects to query the data from the SQL Server database by using the DataAdapter method. Open the LogInForm window by clicking on the View Designer button, and then double-click on the TabLogIn button to open its Click method. Enter the codes shown in Figure 5.108 into this method.

Let's see how this piece of code works.

- A. The query string for the SQL Server database, which is different from the one we used in the Microsoft Access database, is declared first. This query string is identical to the one we used for the AccessSelectRTOObject project.

- B. All data components used in this method are declared and created here, which include the Command object sqlCommand, DataAdapter object sqlDataAdapter, DataTable object sqlDataTable, and the next form object selfForm.

- C. The command object is initialized with the Connection object, CommandType, and CommandText properties.

- D. Two dynamic parameters are replaced by the real parameters stored in two textboxes, txtUserName and txtPassWord, respectively. The parameter's name must be identical with the name of the dynamic parameter in the SQL statement string. The Values of two parameters should be equal to the contents of two associated textbox controls, which will be entered by the user as the project runs.

![](img/11be9e4dde15044cb2e8250d8afd8922_379_0.png)

Figure 5.108 Coding for the TabLogIn button Click method.

- E. The initialized Command object is then assigned to the SelectCommand property of the DataAdapter, and the Fill() method of the DataAdapter is executed to execute the Command to fill the LogIn table in the DataSet.

- F. If the Count property of the DataRow is greater than 0, which means that at least one row has been filled in the LogIn table, a successful message is displayed, and the next form window, SelectionForm, is displayed to allow users to continue to query the desired information. Then the LogInForm disappears from the screen by executing the Hide() method. You need to note that this MessageBox() is only used for the testing purpose, and it will be commented out when this project runs in the normal condition.

- G. If the Count property is 0, which means that no row has been filled in the LogIn table and this fill has failed, an error message is displayed.

- H. A cleaning job is performed to release all data components used in this method.

Now let's take a look at the codes for the second method.

## 5.19.2.1.3 Coding for Method 2: Using DataReader to Query Data

Open the LogIn form window by clicking on the View Designer button from the Solution Explorer window, and then double-click on the ReadLogIn button to open its Click method. Enter the codes shown in Figure 5.109 into this Click method.

Most codes in the top section are identical with those codes in the TabLogIn button's Click method with two exceptions. First, a DataReader object is created to replace the DataAdapter to perform the data query, and second the DataTable is removed from this method since we do not need it for our data query.

![](img/11be9e4dde15044cb2e8250d8afd8922_380_0.png)

Figure 5.109 Coding for the ReadLogIn button Click method.
