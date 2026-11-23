SqlCeCommandBuilder object builds the Insert, Update, and Delete command objects for you.

To illustrate this, we add a simple form to our project for updating category information, as shown in Figure 6.14.

![](bbox=[0.335, 0.205, 0.655, 0.425])

FIGURE 6.14: The Category Modification Form

Listing 6.9 shows the code for this form. Most of it is familiar, consisting of creating and loading the data set and binding to the controls. New concepts in the code are the creation of the SqlCeCommandBuilder object in the Load event handler and the update-specific code in the Closing event handler.

# LISTING 6.9: The Category Modification Form Class

```
using System;
using System.Data;
using System.Data.Common;
using System.Data.SqlServerCe;
using System.Drawing;
using System.Collections;
using System.ComponentModel;
using System.Windows.Forms;

namespace CreateDatabase
{
    /// <summary>
    /// Summary description for FormUpdate
    /// </summary>
    public class FormUpdate : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Panel panelCategory;
```