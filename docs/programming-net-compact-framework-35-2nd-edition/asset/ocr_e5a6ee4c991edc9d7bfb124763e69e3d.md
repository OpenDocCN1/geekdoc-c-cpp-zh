We begin our application code by declaring a variable that will hold a reference to the input TextBox control, as shown in Listing 4.16.

# LISTING 4.16: The Start of the Manual In-Place Editing Program

```
using System;
using System.Drawing;
using System.Collections;
using System.Windows.Forms;
using System.Data;
using YaoDurant.Data;
using YaoDurant.GUI;

namespace InPlaceEditManual
{
    public class FormMain : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Label Label1;
        internal System.Windows.Forms.Panel Panel1;
        internal System.Windows.Forms.Button cmdCancel;
        internal System.Windows.Forms.Button cmdUpdate;
        internal System.Windows.Forms.Button cmdEdit;
        private System.Windows.Forms.DataGrid dgrProjects;
        private System.Windows.Forms.MainMenu mainMenu1;

        public FormMain()
        {
            InitializeComponent();
        }

        protected override void Dispose( bool disposing )
        {
            base.Dispose( disposing );
        }
        #region Windows Form Designer generated code

        static void Main()
        {
            Application.Run(new FormMain());
        }

        // A TextBox control to be used for in-place editing
        private TextBox textEdit;
```

In the form's Load event, we bind the Projects DataTable to the DataGrid control and then apply the styling. Then we create our TextBox control and add it to the DataGrid's controls collection. We want the TextBox to be contained within the DataGrid, not the form, because we want to position the TextBox using DataGrid coordinates and we want to ensure that