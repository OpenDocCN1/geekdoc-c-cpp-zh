
- Click on the Assembly Information button to open the Assembly Information dialog box, change the Title and the Product to AccessUpdateDeleteSP. Click on OK to close this dialog box.
- Change the project namespace for all files from SQLUpdateDeleteRObject to AccessUpdateDeleteSP using the Find and Replace dialog box.

Go to the File|Save All to save those modifications. Now we are ready to modify our codes based on our new project AccessUpdateDeleteSP.

The code modifications include the following parts:

1. Add the OleDb Data Provider namespace and change the connection string in the LogIn Form.
2. Change the query strings for the LogIn button's Click method in the LogIn Form.
3. Change the query strings for the Select, Update, and Delete buttons' Click methods in the Faculty Form.
4. Change the prefixes of all data classes from Sql to OleDb and the prefixes of all data objects from sql to acc for the LogIn, Faculty, and Select Forms.
5. Other modifications.

Let's start from the first modification—modify the Imports commands

## 7.8.1.1.1 Modify Namespaces and Connection String

Open the code window of the Login Form class and add the OleDb Data Provider namespace to the namespace section of that form by entering the following statement:

```
using System.Data.OleDb;
```

Perform the same namespace addition to all other forms in this new project.

Open the constructor of the Login Form class and change the connection string to:

```
string accString = "Provider=Microsoft.ACE.OLEDB.12.0; " +
"Data Source=C:\\database\\Access\\CSSE_DEPT.accdb; ";
```

Also change the prefixes of all data classes from Sql to OleDb and the prefixes of all data objects from sql to acc in the constructor.

## 7.8.1.1.2 Modify the Query Strings in the LogIn Button Click Method

There are two query strings located at two different LogIn buttons' Click methods: the TabLogIn and the ReadLogIn. Open these two methods and modify these two query strings. This modification is very easy and the only change is to remove the @ symbol before each dynamic parameter in the WHERE clause and in the Add() method in the Parameters property of the Command class. An example of this modification is to change the dynamic parameters @name to name and @word to word, respectively, for the TabLogIn query string and the Add() method of the Parameters property. Another modification is to change the data type of the dynamic parameters in the Add() method of the Parameters property of the Command class from SqlDbType to OleDbType. Perform this modification to two query strings. Also change the prefixes of all data classes from Sql to OleDb and the prefixes of all data objects from sql to acc in these two methods.

## 7.8.1.1.3 Modify Query Strings in Select, Update, and Delete Buttons Click Methods

Open the Faculty Form window and these three buttons' Click methods one by one to modify each query string. For the Select button's Click method, replace the symbol LIKE @ with the equal symbol = in the WHERE clause for the query string. Remove the @ symbol before the dynamic parameter (@name) in the Add() method in the Parameters property of the Command class. Also change the data type of the dynamic parameters in the Add() method of the Parameters property of the Command class from SqlDbType to OleDbType.

For the Update button's Click method, replace the symbol LIKE @ with the equal symbol = in the WHERE clause for the query string. Also Remove the @ symbol before each updating dynamic parameter in the updating query string. Another modification is to change the data type of each dynamic parameter in the Add() method of the Parameters property of the Command class in the user-defined method UpdateParameters() from SqlDbType to OleDbType, and remove the @ symbol from each dynamic parameter in that method. Finally change the data type of the passed Command object from SqlCommand to OleDbCommand in the user-defined method UpdateParameters().

For the Delete button's Click method, replace the symbol LIKE @ with the equal symbol = in the WHERE clause for the query string. Remove the @ symbol before the dynamic parameter (@Param1) in the Add() method of the Parameters property of the Command class. Also change the data type of the dynamic parameters in the Add() method of the Parameters property of the Command class from SqlDbType to OleDbType.

Change the prefixes of all data classes from Sql to OleDb and the prefixes of all data objects from sql to acc for these three methods. Another modification to this form is to change the data type of the passed argument FacultyReader from the SqlDataReader to the OleDbDataReader in the user-defined method FillFacultyReader().

## 7.8.1.1.4 Other Modifications

Change the prefixes of all data classes from Sql to OleDb and the prefixes of all data object from sql to acc for the following methods:

- Cancel button Click method in the Login Form
- User-defined method UpdateFaculty() in the Faculty Form
- Exit button's Click method in the Selection Form

Because we will not use other forms in this project such as the Course, Student, Insert Faculty Form, and the SP Forms, we do not need to make modifications to these forms. One possible problem is that you may encounter some compiling errors when you build this project because of some unmodified codes in these forms. To solve this problem, just comment out those codes that have not been modified. Also comment out the following statement inside the constructors of the SP Form and the Student Form classes since we will not uses these two forms:

```
cmdSelect.Click(this.cmdSelect, null);
```

Now let's create our stored procedure in the Microsoft Access 2007 database.

## 7.8.1.2 Create Stored Procedures in Microsoft Access Database

As we mentioned at the beginning of this section, the data updating operation updates all columns of one existing faculty record except the faculty_id column since it is unnecessary to update a primary key from the Faculty table. A better way to update a faculty_id is to insert a new faculty record with a new faculty_id, which is a common way used in most real data-driven applications.

First, let's create the updating stored procedure to update one faculty record. Open our sample database CSE_DEPT.accdb, which can be found from the folder Database\ Access located at the accompanying ftp site (see Chapter 1). You had better copy that database and paste it in a folder in your root drive, such as C:\database.

On the opened database, select the Faculty table from the list and click on the Create tab from the menu tab, then click on the Query Design button to open the Query Builder dialog box. Then click on the Close button to close the Show Table dialog box.

Right-click on the top pane and select the item SQL View from the popup menu to open the SQL window, which is shown in Figure 7.20. Enter the Update statement that is shown below into this SQL View window as our stored procedure:

```
UPDATE Faculty SET faculty_name = [name], office = [@office],
phone = [@phone], college = [@college], title = [@title], email = [@email]
WHERE (faculty_name = [@FacultyName]);
```

Your finished statement of the updating stored procedure should match the one shown in Figure 7.20.

![](img/11be9e4dde15044cb2e8250d8afd8922_620_0.png)

Figure 7.20 Stored procedure in Microsoft Access database.

Click on the Save button to save this stored procedure as AccessUpdateSP. To confirm this stored procedure, we can run this query inside the Access 2007 environment. Right-click on the new created stored procedure AccessUpdateSP from the list and select the Open item from the pop-up menu to begin to run this query.

Enter Ying Bai into the @FacultyName input box to open this record from our Faculty table, and then update this faculty by entering the following values into the associated columns for this record:

- Peter Bai faculty_name column
- MTC-228 office column
- 750-378-1220 phone column
- University of Miami college column
- Associate Professor title column
- pbai@college.edu email column

After finish entering these updated values, double-click on the Faculty table from the left pane to open it to confirm our data updating. You can find that the old record for the faculty named Ying Bai has been replaced by our updated record, which is shown in Figure 7.21.
