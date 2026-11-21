# The Default.aspx.cs file

```
public partial class Default : System.Web.UI.Page
{
    protected void ObjectDataSource1_GetAffectedRows(object sender,
        ObjectDataSourceStatusEventArgs e)
    {
        e.AffectedRows = Convert.ToInt32(e.ReturnValue);
    }

    protected void GridView1_RowUpdated(object sender, GridViewUpdatedEventArgs e)
    {
        if (e.Exception != null) {
            lblError.Text = DatabaseErrorMessage(e.Exception);
            e.ExceptionHandled = true;
            e.KeepInEditMode = true;
        }
        else if (e.AffectedRows == 0)
            lblError.Text = ConcurrencyErrorMessage();
    }

    protected void GridView1_RowDeleted(object sender, GridViewDeletedEventArgs e)
    {
        if (e.Exception != null) {
            lblError.Text = DatabaseErrorMessage(e.Exception);
            e.ExceptionHandled = true;
        }
        else if (e.AffectedRows == 0)
            lblError.Text = ConcurrencyErrorMessage();
    }

    protected void DetailsView1_ItemInserted(object sender,
        DetailsViewInsertedEventArgs e)
    {
        if (e.Exception != null) {
            lblError.Text = DatabaseErrorMessage(e.Exception);
            e.ExceptionHandled = true;
        }
    }

    private string DatabaseErrorMessage(Exception ex)
    {
        string msg = $"<b>A database error has occurred:</b> {ex.Message}";
        if (ex.InnerException != null)
            msg += $"<br />Message: {ex.InnerException.Message}";
        return msg;
    }

    private string ConcurrencyErrorMessage() {
        return "Another user may have updated that category. Please try again";
    }
}
```

# The Category.cs file

```
public class Category
{
    public string CategoryID { get; set; }
    public string ShortName { get; set; }
    public string LongName { get; set; }
}
```