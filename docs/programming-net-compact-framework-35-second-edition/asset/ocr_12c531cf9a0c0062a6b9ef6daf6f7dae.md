![](bbox=[0.335, 0.095, 0.645, 0.405])

for SQL Server. We introduced the DataReader application in Figure 6.12 and Listing 6.6 earlier in this chapter. For convenience, in Figure 6.15 we again show the main screen of the DataReader program.

As shown in Listing 6.11, we modified the original code to access SQL Server. We did so by changing the statement in which the connection string is defined, by changing SqlCe to Sql, and by setting a reference to the SQL Server client namespace rather than to the SQL Server CE client namespace. Because the Seek method is not supported by the SqlDataReader class, we use the version of the LoadOneProduct method that we showed earlier in Listing 6.7.

# LISTING 6.11: Using a DataReader Object with SQL Server

```
using System;
using System.Windows.Forms;
using System.Data;
using System.Data.SqlClient;

namespace DataReader
{
    /// <summary>
    /// Summary description for FormMain
    /// </summary>
    public class FormMain : System.Windows.Forms.Form
    {
    #Region Assorted Generated Code
```