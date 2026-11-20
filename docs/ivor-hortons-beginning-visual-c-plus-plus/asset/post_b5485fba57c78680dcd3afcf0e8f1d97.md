
is a variable that is to be associated with a control in the dialog. Select IDC_SCALE as the ID from the Control ID drop-down list and Value from the Category list box. Enter the variable name as m_Scale. You'll be storing an integer scale value, so select int as the variable type. The Add Member Variable wizard displays edit boxes in which you can enter maximum and minimum values for the variable m_Scale. For our application, a minimum of 1 and a maximum of 8 would be good values. Note that this constraint applies only to the edit box; the spin control is independent of it.

![](img/285328c3dc38864544b261ce1963585c_1116_0.png)

## FIGURE 18-10

Figure 18-10 shows how the window for the Add Member Variable Wizard should look when you are done.

When you click the Finish button, the wizard takes care of entering the code necessary to support your new control variable.

You will also need to access the spin control in the dialog, and you can use the Add Member Variable Wizard to create that, too. Right-click CScaleDialog in Class View once again and click “Control variable” checkbox. Leave the Category selection as Control and select IDC_CSPIN_SCALE as the Control ID; this corresponds to the spin control. You can now enter the variable name m_Spin and add a suitable comment. When you click the Finish button, the new variable will be added to the CScaleDialog class.

The class definition you'll end up with after the wizard has added the new members is as follows:

```
class CScaleDialog : public CDialog
{
DECLARE_DYNAMIC(CScaleDialog)

public:
CScaleDialog(CWnd* pParent = NULL); // standard constructor
virtual ~CScaleDialog();

// Dialog Data
enum { IDD = IDD_SCALE_DLG };

protected:
virtual void DoDataExchange(CDataExchange* pDX); // DDX/DDV support

DECLARE_MESSAGE_MAP()
public:
// Stores the current drawing scale
int m_Scale;
// Spin control for view scale
CSpinButtonCtrl m_Spin;
};
```

The interesting bits of the class definition are bolded. The class is associated with the dialog resource through the enum statement, initializing IDD with the ID of the resource. It contains the variable m_Scale, which is specified as a public member of the class, so you can set and retrieve its value in a CScaleDialog object directly. There's also some special code in the implementation of the class to deal with the new m_Scale member. The m_Spin variable references the CSpinButtonCtrl object so you can call functions for the spin control.

## Dialog Data Exchange and Validation

A virtual function called DoDataExchange() has been included in the class by the Class Wizard. If you look in the ScaleDialog.cpp file, you'll find that the implementation looks like this:

```
void CScaleDialog::DoDataExchange(CDataExchange* pDX)
{
    CDialog::DoDataExchange(pDX);
    DDX_Text(pDX, IDC_SCALE, m_Scale);
    DDV_MinMaxInt(pDX, m_Scale, 1, 8);
    DDX_Control(pDX, IDC_SPINSCALE, m_Spin);
}
```

This function is called by the framework to carry out the exchange of data between variables in a dialog and the dialog's controls. This mechanism is called dialog data exchange, usually abbreviated to DDX. This is a powerful mechanism that can provide automatic transfer of information between a dialog and its controls in most circumstances, thus saving you the effort of programming to get the data yourself, as you did with the radio buttons in the pen width dialog.

In the scale dialog, DDX handles data transfers between the edit control and the variable m_Scale in the CScaleDialog class. The variable pDX, passed to the DoDataExchange() function, controls the direction in which data is transferred. After the base class DoDataExchange() function is called, the DDX_Text() function is called. The latter actually moves data between the variable m_Scale and the edit control.

The call to the DDV_MinMaxInt() function verifies that the value transferred is within the limits specified. This mechanism is called dialog data validation, or DDV. The DoDataExchange() function is called automatically before the dialog is displayed to pass the value stored in m_Scale to the edit control. When the dialog is closed with the OK button, it is automatically called again to pass the value in the control back to the variable m_Scale in the dialog object. All this is taken care of for you. You need only to ensure that the right value is stored in m_Scale before the dialog box is displayed, and arrange to collect the result when the value closes.

## Initializing the Dialog

You'll use the OnInitDialog() function to initialize the dialog, just as you did for the pen width dialog. This time you'll use it to set up the spin control. You'll initialize the m_Scale member a little later when you create the dialog in the handler for a Scale menu item, because it should be set to the value of the scale stored in the view. For now, add an override for the OnInitDialog() function to the CScaleDialog class, using the same mechanism you used for the previous dialog, and add code to initialize the spin control as follows:

```
BOOL CScaleDialog::OnInitDialog()
{
    CDialog::OnInitDialog();

    // If you have not checked the auto buddy option in
    // the spin control's properties, you can set the buddy control here

    // Set the spin control range
    m_Spin.SetRange(1, 8);

    return TRUE;  // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

There is only one line of code to add. This sets the upper and lower limits for the spin button by calling the SetRange() member of the spin control object. Although you have set the range limits for the edit control, this doesn't affect the spin control directly. If you don't limit the values in the spin control here, you allow the spin control to insert values outside the limits in the edit control, and there will be an error message from the edit control. You can demonstrate this by commenting out the statement that calls SetRange() here and trying out Sketcher without it.

If you want to set the buddy control using code, rather than by setting the value of Auto buddy in the spin button's properties to True, the CSpinButtonCtrl class has a function member to do this. You need to add the statement

```
m_Spin.SetBuddy(GetDlgItem(IDC_SCALE));
```

at the point indicated by the comments.

> > NOTE You can also access controls in a dialog programmatically. The function GetDlgItem() is inherited from CWnd via CDialog, and you can use it to retrieve the address of any control from the ID you pass as the argument. Thus, calling GetDlgItem() with IDC_SPIN_SCALE as the argument would return the address of the spin control. As you saw earlier, a control is just a specialized window, so the pointer returned is of type CWnd*; you therefore have to cast it to the type appropriate to the particular control, which would be CSpinButtonCtrl* in this case.

## Displaying the Spin Button

The dialog is to be displayed when the Scale menu option (or its associated toolbar button) is selected, so you need to add a COMMAND event handler to the CSketchView class corresponding to the ID_VIEW_SCALE message through the Properties window for the class. You can then add code as follows:

```
void CSketchView::OnViewScale()
{
    CScaleDialog adlg;        // Create a dialog object
    adlg.m_Scale = m_Scale;   // Pass the view scale to the dialog
    if(adlg.DoModal() == IDOK)
```

```
{
    m_Scale = adlg.m_Scale;    // Get the new scale
    InvalidateRect(0);         // Invalidate the whole window
}
```

You create the dialog as a modal dialog, just as you did the pen width dialog. Before the dialog box is displayed by the `DoModal()` function call, you store the scale value provided by the `m_Scale` member of `CSketchView` in the dialog member with the same name; this ensures that the control displays the current scale value when the dialog is displayed. If the dialog is closed with the OK button, you store the new scale from the `m_Scale` member of the dialog object in the view member with the same name. Because you have changed the view scale, you need to get the view redrawn with the new scale value applied. The call to `InvalidateRect()` does this. Don't forget to add an `#include` directive for `ScaleDialog.h` to `SketchView.cpp`.

Of course, you must not forget to add the `m_Scale` data member to the definition of `CSketchView`, so add the following line at the end of the other data members in the class definition:

```
int m_Scale;    // Current view scale
```

You should also modify the `CSketchView` constructor to initialize `m_Scale` to 1. This results in a view always starting out with a scale of one to one.

That's all you need to get the scale dialog and its spin control operational. You can build and run Sketcher to give it a trial spin before you add the code to use a view scale factor in the drawing process.

## USING THE SCALE FACTOR

Scaling with Windows usually involves using one of the scalable mapping modes, `MM_ISOTROPIC` or `MM_ANISOTROPIC`. By using one of these mapping modes you can get Windows to do most of the work. Unfortunately, it's not as simple as just changing the mapping mode, because neither is supported by `CScrollView`. If you can get around that, however, you're home and dry. You'll use `MM_ANISOTROPIC` for reasons that you'll see in a moment, so let's first understand what's involved in using this mapping mode.

### Scalable Mapping Modes

As I've said, there are two mapping modes that allow the mapping between logical coordinates and device coordinates to be altered, and these are the `MM_ISOTROPIC` and `MM_ANISOTROPIC` modes. The `MM_ISOTROPIC` mode has a property that forces the scaling factor for both the x- and y-axes to be the same, which has the advantage that your circles will always be circles. The disadvantage is that you can't map a document to fit into a rectangle of a different aspect ratio. The `MM_ANISOTROPIC` mode, on the other hand, permits scaling of each axis independently. Because it's the more flexible mode of the two, you'll use `MM_ANISOTROPIC` for scaling operations in Sketcher.
