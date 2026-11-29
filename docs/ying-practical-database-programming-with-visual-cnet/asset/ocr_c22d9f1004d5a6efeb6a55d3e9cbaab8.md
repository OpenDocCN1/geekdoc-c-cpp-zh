```
```csharp
using System.Data;
using System.Data.SqlClient;
using System.Data.OleDb;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;

namespace SQLSelectRTOject
{
    public partial class FacultyForm : Form
    {
        private Label[] FacultyLabel = new Label[7];
        private FacultyForm()
        {
            InitializeComponent();
            ComboName.Items.Add("Ying Bai");
            ComboName.Items.Add("Satch Biala");
            ComboName.Items.Add("Black Anderson");
            ComboName.Items.Add("Steve Johnson");
            ComboName.Items.Add("Jerney King");
            ComboName.Items.Add("Denny Kra");
            ComboName.Items.Add("Debby Angles");
            ComboName.Items.Add("Jeff Henry");
            ComboName.SelectedIndex = 0;

            //Binding the DataAdapter with Select null;
            ComboMethod.Items.Add("DataAdapter method");
            ComboMethod.Items.Add("DataReader Method");
            ComboMethod.SelectedIndex = 0;
        }
    }
}
```
```

Figure 5.113 Modified coding for the constructor of the Faculty.Form.

A. A new namespace System.Data.SqlClient, which contains the SQL Data Provider-dependent objects is added into this code window since we need to use those data components for this method.

B. Remove the instruction of calling the Select button's Click method since we do not need it in this project.

C. Because of the limitation on accessing the same SQL Server Express database simultaneously among multiple users, we will develop a separate project to discuss the LINQ to SQL method. Therefore we can remove this method from this constructor now.

Our next coding for the Select button Click coding method. When this button is clicked, the faculty name selected by the user from the ComboName box will be used as the query criterion to retrieve back all related information for that selected faculty in the five labels and display the matched faculty image in a PictureBox control PhotoBox. Most of codes in this method are identical with those in the same form we developed for AccessSelectRTOject. The main difference is the names of the Data Provider-dependent objects used in this method.

Open the FacultyForm window by clicking on the View Designer button from the Solution Explorer window, and then double-click on the Select button to open its Click method. Make the following modifications to the original codes and your finished coding should match that shown in Figure 5.114.