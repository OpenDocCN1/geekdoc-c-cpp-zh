# ## 2.6.3 MENU ENTRY AND TOOLBAR BUTTON EVENT-HANDLING FUNCTIONS

The ID (ID_EDIT_ADD_MULTI_BLOCKS) of the Edit menu entry, Add Multiple Blocks, to show the block dialog window, and the same ID of the corresponding toolbar button, can be used to invoke the Block Library Dialog window (since at present the directory structure Tree View-based block listing has not yet been added to the project). Edit the `CDiagramEngDoc::OnEditAddMultipleBlocks()` function as shown in the following to create a `CBlockLibDlg` object, "dDlg": this will require the header file of the `CBlockLibDlg` class, i.e., "BlockLibDlg.h" to be included at the top of the "DiagramEngDoc.cpp" source file, i.e., `#include "BlockLibDlg.h"`.

```
void CDiagramEngDoc::OnEditAddMultipleBlocks()
{
// TODO: Add your command handler code here
// DiagramEng (start)
// Local var declaration
int display_item = 1; // used to display msg box or dlg wnd.
// Display a msg.
if(display_item == 0)
{
AfxMessageBox("\n CDiagramEngDoc::OnEditAddMultipleBlocks()\n",
MB_OK, 0);
}
else if(display_item == 1)
{
CBlockLibDlg dDlg; // create a dlg obj. of class CBlockLibDlg :
public CDialog
// Return val of DoModal() fn of ancestor class CDialog is
checked to determine which btn was clicked.
if(dDlg.DoModal() == IDOK)
{
//AfxMessageBox("\n CDiagramEngDoc::OnEditAddMultipleBlocks()\n",
MB_OK, 0);
}
}
// DiagramEng (end)
}
```

At present, the OnEditAddMultipleBlocks() function simply instantiates a CBlockLibDlg object, "dDlg" and uses the DoModal() function to display it to the user. The user can then select various fields of the dialog window and click the appropriate buttons to add blocks to the model.

# ## 2.6.4 ATTACH VARIABLES TO THE CONTROLS

The Block Library Dialog window has all objects in place, but variables now need to be associated with the check box controls as follows:

+   1. Open the ClassWizard and select the member variables tab.
+   2. Select the class name to be CBlockLibDlg, since variables to be added relate to the dialog window controls.
+   3. Select the ID of the control to which a variable should be added, click Add Variable, and specify the details as shown in Table 2.11: the category and type for all check box variables are value and Boolean, respectively.