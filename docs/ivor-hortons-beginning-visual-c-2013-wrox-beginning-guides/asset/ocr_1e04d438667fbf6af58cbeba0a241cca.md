```
void CPenDialog::OnOK()
{
    // Your code for data validation or other actions...
    CDialogEx::OnOK(); // Close the dialog
}
```

In a complicated dialog, you might want to verify that the options selected or the data that has been entered is valid. You could put code here to check the state of the dialog and fix up the data, or even to leave the dialog open if there are problems.

Calling the base class `OnOK()` function closes the dialog and causes `DoModal()` to return `IDOK`. Thus, you can use the value returned from `DoModal()` to detect when the dialog was closed via the OK button.

As I said, you can override the `OnCancel()` function in a similar way if you need to do extra cleanup operations before the dialog closes. Be sure to call the base class function at the end of your function implementation.

When you are using a modeless dialog you must implement the `OnOK()` and `OnCancel()` function overrides so that they call the inherited `DestroyWindow()` function to terminate the dialog. In this case you must not call the base class `OnOK()` or `OnCancel()` functions because they do not destroy the dialog window, but merely render it invisible.

# SUPPORTING THE DIALOG CONTROLS

For the pen dialog you'll store the selected pen width in a data member, m_PenWidth, of the CPenDialog class. You can either add the data member by right-clicking the CPenDialog class name and selecting from the context menu, or you can add it directly to the class definition as follows:

```
class CPenDialog : public CDialogEx
{
// Construction
public:
   CPenDialog(CWnd* pParent = NULL); // standard constructor
   virtual ~CPenDialog();

// Dialog Data
   enum { IDD = IDD_PENWIDTH_DLG };

int m_PenWidth; // Record the current pen width

// Plus the rest of the class definition....
};
```

> NOTE If you use the context menu for the class to add m_PenWidth, be sure to add a comment to the member variable definition. This is a good habit to get into, even when the member name looks self-explanatory.