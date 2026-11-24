```
internal System.Windows.Forms.Label lblProductName;
internal System.Windows.Forms.Label lblProductID;
internal System.Windows.Forms.TextBox textCategoryName;
internal System.Windows.Forms.TextBox textProductName;
internal System.Windows.Forms.TextBox textProductID;
internal System.Windows.Forms.ComboBox comboKeys;

public FormMain()
{
    //
    // Required for Windows Form Designer support
    //
    InitializeComponent();
}

/// <summary>
/// Clean up any resources being used.
/// </summary>
protected override void Dispose( bool disposing )
{
    if( disposing )
    base.Dispose( disposing );
}
#region Windows Form Designer generated code
```

```
/// <summary>
/// The main entry point for the application
/// </summary>
static void Main()
{
    Application.Run(new FormMain());
}
```

```
// File path and name
private string strfile = @"My Documents\ourProduceCo.sdf";

// Connection string
private string strConn = "Data Source = " +
    @"My Documents\ourProduceCo.sdf";

// Select product keys.
private string strGetProductIDs =
    " SELECT ProductID " +
    " FROM Products ";

// Select one product, joined with its category.
private string strGetOneProduct =
    " SELECT Products.ID, ProductName, CategoryName " +
    " FROM Products P " +
    " JOIN Categories C on C.CategoryID = P.CategoryID " +
```