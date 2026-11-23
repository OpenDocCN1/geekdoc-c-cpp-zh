
```
// or
intVar = drdrDataReader.Item["ProductID"];
```

Similarly, the call to retrieve the ProductName field would be one of the following lines of code:

```
strVar = drdrDataReader.GetString(1);
```

```
// or
```

```
strVar = drdrDataReader.GetValue(1);
```

```
// or
```

```
strVar = drdrDataReader.Item["ProductName"];
```

You cannot create a DataReader object directly; you must use the SqlCeCommand object's ExecuteReader method to create the DataReader object. When first created, the DataReader object is open but not yet positioned at a row. You have two ways to position it to a row.

The first is to use the DataReader object's Read method to move sequentially through the rows. The second is to use the DataReader object's Seek method to position to a specific row. The Seek method requires the following conditions:

- The underlying database table is indexed.
- Additional properties of the SqlCeCommand object are set before executing the ExecuteReader method.
- The index name and key value(s) are specified in the call to the Seek method.
- The call to the Seek method is followed by a call to the Read method.

The advantage of using the Seek method is performance. In fact, performance is the very reason why the .NET Compact Framework development team added the Seek method to the product beginning with Version 1.1. Using the Seek method is almost always faster than using the WHERE clause of a SELECT statement for locating specific rows. The disadvantage is that the Seek method provides access to only one table at a time, and knowledge of the index is required. The former means you cannot combine the Seek method with the joining of two or more tables; the latter goes against

![](img/2f1aa64dd495785f02701c4a6de4cd61_306_0.png)

## FIGURE 6.12: The DataReader Program

the very grain of relational database theory. Of course, many programmers have gone against the grain when it was the faster way to go.

To illustrate both the Read and Seek methods, the following sample application, shown in Figure 6.12 and located in the DataReader project on the Web site, loads a ComboBox control with product key values. When the user clicks on the ComboBox control, the fields of the selected product are displayed in the TextBox controls.

Listing 6.6 shows the code for this application.

## Listing 6.6: Source Code for the DataReader Program

```
using System;
using System.IO;
using System.Drawing;
using System.Collections;
using System.Windows.Forms;
using System.Data;
using System.Data.Common;
using System.Data.SqlServerCe;

namespace DataReader
{
    // <summary>
    // Summary description for FormMain
    // </summary>
    public class FormMain : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Label lblCategoryName;
        internal System.Windows.Forms.Label lblProductName;
        internal System.Windows.Forms.Label lblProductID;
        internal System.Windows.Forms.TextBox textCategoryName;
        internal System.Windows.Forms.TextBox textProductName;
        internal System.Windows.Forms.TextBox textProductID;
        internal System.Windows.Forms.ComboBox comboKeys;
```

```
public FormMain()
{
//
//
// Required for Windows Form Designer support
//
InitializeComponent();
}
// <summary>
// Clean up any resources being used.
// </summary>
protected override void Dispose( bool disposing )
{
base.Dispose( disposing );
}
#region Windows Form Designer generated code
```

```
// <summary>
// The main entry point for the application.
// </summary>
static void Main()
{
Application.Run(new FormMain());
}
```

```
// File path and name
private string strFile = @"My Documents\ourProduceCo.sdf";
// Connection string
private string strConn = "Data Source=" +
@"My Documents\ourProduceCo.sdf";
// Select product keys.
private string strGetProductIDs =
" SELECT ProductID " +
" FROM Products ";
// Select one product, joined with its category.
private string strGetOneProduct =
" SELECT ProductID, ProductName, CategoryName " +
" FROM Products P " +
" JOIN Categories C on C.CategoryID = P.CategoryID " +
" WHERE P.ProductID = "";

// Used to bypass the SelectIndexChanged event
// during the loading of the ComboBox
private bool boolLoading = true;

private void Form1_Load(object sender, EventArgs e)
{
    // Display a close box.
    this.MinimizeBox = false;

    // Let the form present itself.
    Application.DoEvents();

    // Ensure that the database exists.
    if (! File.Exists(strFile) )
    {
        MessageBox.Show(
            "Database not found. Run the CreateDatabase " +
            "program for this chapter first. Then run " +
            "this program.");
    }

    // Load product keys into the ComboBox
    // and select the first one.
    LoadProductIDs();
    comboKeys.SelectedIndex = 0;
}

private void comboKeys_SelectedIndexChanged(object sender,
    EventArgs e)
{
    // A product key has been selected; retrieve
    // and display the corresponding product.
    if ( !boolLoading )
    {
        LoadOneProduct((int)comboKeys.SelectedItem);
    }
}

private void textProductName_Validated(object sender,
    EventArgs e)
{
    // Update this product row in the database.
    UpdateSelectedRow(int.Parse(textProductID.Text),
        textProductName.Text);
}

private void LoadProductIDs()
{
    // Clear the ComboBox.
    comboKeys.Items.Clear();

    // A connection, a command, and a reader
    SqlCeConnection connDB =
        new SqlCeConnection(strConn);
    SqlCeCommand cmdDB =
        new SqlCeCommand(strGetProductIDs, connDB);
    SqlCeDataReader drdrDB;

    // Open the connection.
    connDB.Open();

    // Submit the SQL statement and receive
    // the SqlCeReader for the results set.
    drdrDB = cmdDB.ExecuteReader();

    // Read each row. Add the contents of its
    // only column as an entry in the ComboBox.
    // Close the reader when done.
    while ( drdrDB.Read() )
    {
        comboKeys.Items.Add(drdrDB["ProductID"]);
    }

    drdrDB.Close();

    // Close the connection.
    connDB.Close();

    // Start responding to ComboBox's
    // SelectedIndexChanged events.
    this.boolLoading = false;
}
```

```
private void LoadOneProduct( int intProductID)
{
    // A connection, a command, and a reader
    SqlCeConnection connDB = new SqlCeConnection(strConn);
    SqlCeCommand cmdDB = new SqlCeCommand(strSQL, connDB);
    SqlCeDataReader drdrDB;

    // Open the connection.
    connDB.Open();

    // Set the Command object to retrieve
    // rows from one table via one index.
    // Then retrieve the reader.
    cmdDB.CommandType = CommandType.TableDirect;
```

```
cmdDB.CommandText = "Products";
cmdDB.IndexName = "PKProducts";
drdrDB = cmdDB.ExecuteReader();

// Retrieve the first (only) row from the
// Products table that has the ProductID
// that was selected in the ComboBox.
// Load the fields into the form's controls.
// Close the reader.
drdrDB.Seek(DbSeekOptions.FirstEqual, intProductID);
if (drdrDB.Read())
{
    LoadControlsFromRow(drdrDB);
}

drdrDB.Close();

// Close the connection.
connDB.Close();
}
```

```
private void LoadControlsFromRow( SqlCeDataReader drdrDB)
{
    // Transfer the column titles and the field
    // contents of the current row from the
    // reader to the form's controls.
    lblProductID.Text = drdrDB.GetName(0);
    textProductID.Text = drdrDB.GetValue(0).ToString();
    lblProductName.Text = drdrDB.GetName(1);
    textProductName.Text = drdrDB.GetValue(1).ToString();
    lblCategoryName.Text = drdrDB.GetName(2);
    textCategoryName.Text = drdrDB.GetValue(2).ToString();
}
```

```
private void UpdateSelectedRow(int intProductID,
    string strProductName)
{
    // A connection and a command
    SqlCeConnection connDB = new SqlCeConnection(strConn);
    SqlCeCommand cmdDB = new SqlCeCommand();

    // Open the connection.
    connDB.Open();

    // Update the product name for the selected product.
    cmdDB.Connection = connDB;
    cmdDB.CommandText =
        "UPDATE Products = " +
        " SET ProductName = '" + strProductName + "'" +
        " WHERE ProductID = " + intProductID;
}
```
