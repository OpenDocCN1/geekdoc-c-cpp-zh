Because we understood the meaning and sequence of the events that we must handle, our code is as small and simple as we can make it. Not as small and simple as the previous application, but considering the issues related to automating the editing process, this code is quite reasonable. The complete automatic in-place editing application is presented in Listings 4.20 through 4.27.

We begin by declaring the necessary variables, as shown in Listing 4.20.

# LISTING 4.20: The Start of the Automatic In-Place Editing Program

```
using System;
using System.Drawing;
using System.Collections;
using System.Windows.Forms;
using System.Data;
using System.ComponentModel;
using YaoDurant.Data;
using YaoDurant.GUI;

namespace InPlaceEditAuto
{
    public class FormMain : System.Windows.Forms.Form
    {
        private System.Windows.Forms.Forms.MainMenu mainMenu;
        private System.Windows.Forms.ContextMenu cmenuEdit;
        private System.Windows.Forms.DataGrid grdProjects;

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
    }

    // A TextBox control to be used for in-place editing
    private TextBox textEdit;
```