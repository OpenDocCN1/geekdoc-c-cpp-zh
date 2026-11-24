![](bbox=[0.333, 0.06, 0.65, 0.36])

FIGURE 6.12: The DataReader Program

the very grain of relational database theory. Of course, many programmers have gone against the grain when it was the faster way to go.

To illustrate both the Read and Seek methods, the following sample application, shown in Figure 6.12 and located in the DataReader project on the Web site, loads a ComboBox control with product key values. When the user clicks on the ComboBox control, the fields of the selected product are displayed in the TextBox controls.

Listing 6.6 shows the code for this application.

```
LISTING 6.6: Source Code for the DataReader Program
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
```