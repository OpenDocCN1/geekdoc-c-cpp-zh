![](bbox=[0.335, 0.095, 0.645, 0.375])

FIGURE 4.12: Displaying Cell Information

We begin our application with some namespace declarations, followed by Designer-generated code, some of which we have removed for the sake of compactness in Listing 4.8.

# LISTING 4.8: The Start of the Hit Testing Program

```
using System;
using System.Drawing;
using System.Windows.Forms;
using System.Data;
using YaoDurant.Data;
using YaoDurant.GUI;

namespace DisplayBindingInfo
{
    public class FormMain : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Panel panelChoice;
        internal System.Windows.Forms.RadioButton optMouseOver;
        ..
        ..
        internal System.Windows.Forms.Label lblDatumEvent;
        private System.Windows.Forms.DataGrid dgridProjects;
        private System.Windows.Forms.MainMenu mainMenu1;

        public FormMain()
        {
            InitializeComponent();
        }
    }
```