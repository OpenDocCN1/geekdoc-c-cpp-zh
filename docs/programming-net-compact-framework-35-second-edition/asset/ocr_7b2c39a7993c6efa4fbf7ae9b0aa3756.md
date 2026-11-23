![](bbox=[0.37, 0.085, 0.6, 0.31])

# FIGURE 8.26: The Main Form and Its Controls

We begin by opening the form in design mode and then adding a full-screen docked DataGrid control plus a two-entry menu to it, as shown in Figure 8.26.

Then we turn to the form’s code file. We’ll need to add the following: namespace declarations for synchronization, for our proxy classes, and for our typed data set; a routine to modify some customer rows; a routine to synchronize our changes with the server; and code to display the results of that synchronization.

We add the namespace declarations at the start of the code thusly:

```
using Microsoft.Synchronization.Data;
using SyncClnt.MSCustSync;
using SyncClnt.NorthwindDataSetTableAdapters;

namespace SyncClnt
{
    public partial class FormData : Form
}
```

In the form’s Load event we create a typed data set and a table adapter for later use, like so:

```
private void FormData_Load(object sender,
    EventArgs e)
{
    dsetNorthwind = new NorthwindDataSet();
    daptCust = new CustomersTableAdapter();
}
```

To modify some data at the device, modifications that will then need to be synchronized with the server, we iterate through the rows of the