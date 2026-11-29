
this namespace. Perform the following operations to add this Oracle client reference to our project:

- 1. Open the Solution Explorer window.
- 2. Right-click on our project OracleInsertRTObject and select the Add Reference item from the pop-up menu to open the Add Reference dialog box.
- 3. Browse down the list until you find the item System.Data.OracleClient, select it, and click on the OK button to add this reference into our project.

To confirm this addition, click on the Show All Files button from the Solution Explorer window, and then expand the Reference item, and you can find this reference we just added into the project.

Now let's open the code window of the Login form by clicking the View Code button from the Solution Explorer window. On the opened code window, move your cursor to the namespace area located at the top of this window and add one more Oracle namespace into this form:

```
using System.Data.OracleClient;
```

In this way, we finished adding the Oracle namespace in the LogIn Form window. Make the same additions to the following three forms:

- Faculty Form
- Course Form
- Insert Faculty Form

Now let's modify the project namespace for all form windows in this project.

## 6.8.2 Modify Project Namespaces

The modification we need to perform in this part is to change the project namespace for all following files:

- 1. Window Form Object files
- 2. Window Form Designer Object files
- 3. Project Main Entry file

Open the following Window Form object files, and change the namespace from SQLInsertRTObject to OracleInsertRTObject:

- LoginForm.cs
- Selection.cs
- Faculty Form.cs
- Course Form.cs
- Insert Faculty Form.cs

Open all Window Form Designer files related to Window Form Object files listed above, and change the namespace from SQLInsertRTObject to OracleInsertRTObject. These files contain:

- LogIn Form.Designer.cs
- Selection.Designer.cs
- Faculty Form.Designer.cs
- Course Form.Designer.cs
- Insert Faculty Form.Designer.cs

Open the Project Main Entry file Program.cs and change the namespace from SQLInsertRTOObject to OracleInsertRTOObject. In this section, we will use the Insert Faculty Form as an example to illustrate how to insert a new faculty record into the Faculty table in the Oracle Database 10g Express Edition (XE).

Now let's modify the Connection strings used in this project to make them match the Oracle database queries.

## 6.8.3 Modify Database Connection String

The Database Connection string is used to connect to the desired database based on the correct syntax and format related to the associated database. To make this modification, first we need to open the constructor of the LogIn form since the Connection string is defined in there.

Open the constructor of the LogIn form and change the name and the content of the Connection string, which is shown in Figure 6.66.

Let's take a close look at these modifications to see how they work.

- A. Add the OracleClient namespace located at the namespace System.Data into this code window since we need to use data components related to the Oracle Data Provider to perform the data insertion against the Oracle database later.
- B. Change the field-level Connection object's type to OracleConnection and the object's name to oraConnection. The accessing mode for this object is Public since we need to use this Connection object in all of our forms later to perform the data insertions.
- C. A Connection string has been modified based on the database connection requirement of Oracle and the procedure listed in Section 5.19.1. The Connection string indicates the detailed connection information, including the name of the data provider, the location and the name of the database, and username and password used to access the database. In this case, no username and password are utilized for our database, so those two items are missing from this connection string. You can add those two pieces of information if your database did utilize them. The data source is XE, which is the database alias for your application. The user ID is our sample database name, CSE_DEPT, and the password is the one you created when you download the Oracle Database 10g XE. Refer to Section 5.20.2 to get a detailed description of this connection string. An addition operator (+) can be used to concatenate multiple substrings to form a complete connection string for the Oracle database.
- D. By using the keyword new, we create a new instance of the Connection class oraConnection with the Connection string we just built in step C.
- E. A try...catch block is utilized here to try to catch any errors caused by opening a connection between our project and the Oracle database file, and furthermore connecting our project to the database we selected. The advantage of using this kind of strategy is to avoid unnecessary system debug processes and simplify this debug procedure.

```
using System.Data.OracleClient;
namespace OracleInsertRTOObject
{
    public partial class LogInForm : Form
    {
        public OracleConnection oraConnection;
        public LogInForm()
        {
            InitializeComponent();
            string oraString = "User ID = CSE_DEPT;" +
            "Password = rebak7";
            oraConnection = new OracleConnection(oraString);
            try
            {
                oraConnection.Open();
            }
            catch (OracleException e)
            {
                MessageBox.Show("Oracle Error");
                MessageBox.Show("Error Code = " + e.ErrorCode);
                MessageBox.Show("Error Message = " + e.Message);
            }
            catch (InvalidOperationException e)
            {
                MessageBox.Show("Invalid Connection Message = " + e.Message);
            }
            if (oraConnection.State != ConnectionState.Open)
            {
                MessageBox.Show("Database connection is Failed");
                Application.Exit();
            }
        }
    }
}
```

Figure 6.66 Modifications to the Connection string in the LogIn form.

- F. A sequence of OracleException error messages will be displayed if an error related to the Oracle connection has occurred.
- G. An InvalidOperationException Error message will also be displayed if an invalid operation error were encountered.
- H. This step is used to confirm that our database connection is successful. If not, an error message is displayed and the project is exited.

Go to File > Save All to save those modifications. Next let's continue to modify the login query strings in the LogIn form.

## 6.8.4 Modify LogIn Query Strings

In this application, two LogIn buttons are used for this form since two different login methods are utilized. To save time and space, we only modify one method: the TableAdapter method. Open the TabLogIn button's Click method by double-clicking on the TabLogIn button from the LogIn form window, and perform the modifications shown in Figure 6.67 for this method.

```
private void cmdTabLogin_Click(object sender, EventArgs e)
{
    string cmdString = "SELECT user_name, pass_word, faculty_id, student_id FROM LogIn ";
    cmdString += "WHERE (user_name = :name ) AND (pass_word = :word)";
    OracleDataAdapter LoginDataAdapter = new OracleDataAdapter();
    DataTable dataTable = new DataTable();
    OracleCommand oraCommand = new OracleCommand(cmdString);
    SelectionForm selfForm = new SelectionForm();
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add("@name", OracleType.VarChar).Value = txtUserName.Text;
    oraCommand.Parameters.Add("@word", OracleType.Char, 8).Value = txtPassWord.Text;
    LoginDataAdapter.SelectCommand = oraCommand;
    LoginDataAdapter.Fill(dataTable);
    if (oraDataTable.Rows.Count > 0)
    {
        //MessageBox.Show("Login is successful");
        selfForm.Show();
        this.Hide();
    }
    else
    {
        MessageBox.Show("No matched username/password found!");
        oraCommand.Dispose();
        LoginDataAdapter.Dispose();
    }
}
```

Figure 6.67 Modifications to the login query string in the LogIn form.

Let's take a look at these modifications to see how they work.

- A. Most parts of this query string work with the Oracle database, and the only modifications are the LIKE symbol used in the WHERE clause. Change these two LIKE symbols to the assignment operator (=) before two parameters name and word, respectively. This is the syntax used in the Oracle database.
- B. Starting from step B, change the prefix for all Oracle classes used in this method from Sql to Oracle. All modifications have been highlighted in bold.
- C. Starting from step C, change the prefix for all Oracle objects used in this method from sql to ora. All modifications have been highlighted in bold.
- D. Modify the first nominal argument @name and @word in the Add() method by removing the @ symbol before these two arguments since this is the query syntax of the Oracle database. Also change the nominal data type for these two arguments from SqlDbType to OracleType.

You can perform the similar modifications to the codes in the ReadLogIn and the Cancel button methods.

Now let's go to the Faculty Form to modify the Faculty table query string.

## 6.8.5 Modify Faculty Query String

First, make sure that the namespace System.Data.OracleClient, which contains all data components related to the Oracle database, has been added into the namespace
