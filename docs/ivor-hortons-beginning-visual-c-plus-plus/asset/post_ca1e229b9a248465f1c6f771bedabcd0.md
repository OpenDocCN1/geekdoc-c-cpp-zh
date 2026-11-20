
```cpp
BOOL CScaleDialog::OnInitDialog()
{
    CDialog::OnInitDialog();

    CListBox* pListBox = static_cast<CListBox*>(GetDlgItem(IDC_SCALE_LIST));
    CString scaleStr;
    for(int i = 1 ; i < 8 ; ++i)
    {
        scaleStr.Format(_T("% Scale %d"), i);
        pListBox->AddString(scaleStr);
    }
    pListBox->SetCurSel(m_Scale);    // Set current scale

    return TRUE;    // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

The first line that you have added obtains a pointer to the list box control by calling the GetDlgItem() member of the dialog class. This is inherited from the MFC class, CWnd. It returns a pointer of type CWnd*, so you cast this to type CListBox*, which is a pointer to the MFC class defining a list box.

Using the pointer to the dialog's CListBox object, you then use the AddString() member repeatedly in the for loop to add the lines defining the list of scale factors. Each entry in the list box is formed by a call to the Format() member of the scaleStr object. The statement following the for loop sets the currently selected entry in the list box to correspond to the value of m_Scale. These entries appear in the list box in the order in which you enter them, so that the dialog is displayed as shown in Figure 18-15.

![](img/285328c3dc38864544b261ce1963585c_1136_0.png)

Each entry in the list is associated with a zero-based index value that is automatically stored in the m_Scale member of CScaleDialog through the DDX mechanism. Thus, if you select the third entry in the list, m_Scale is set to 2.

## Displaying the Dialog

The dialog is displayed by the OnViewScale() handler that you added to CSketcherView in the previous version of Sketcher. You need only to amend this function to deal with the new dialog, using a list box, the code for it is as follows:

```
void CSketcherView::OnViewScale()
{
    CScaleDialog dlg;
    dlg.m_Scale = m_Scale - 1;    // Create a dialog object
    if(dlg.DoModal() == IDOK)    // Pass the view scale to the dialog
    {
        m_Scale = 1 + dlg.m_Scale;    // Get the new scale
        ResetScrollSizes();    // Adjust scrolling to the new scale
        InvalidateRect(0);    // Invalidate the whole window
    }
}
```

Because the index value for the entry selected from the list is zero-based, you must decrement the current scale value by one when setting the value in the `CScaleDialog` object. You also need to add one to the value obtained from the dialog to get the actual scale value to be stored in the view. The code to display this value in the view's status bar is exactly as before. The rest of the code to handle scale factors is already complete and requires no changes. After you've added back the `#include` directive for `ScaleDialog.h`, you can build and execute this version of Sketcher to see the list box in action.

## USING AN EDIT BOX CONTROL

You could use an edit box control to add annotations to a sketch in Sketcher. You'll need a new element type, `CText`, that corresponds to a text string, and an extra menu item to set a `TEXT` mode for creating elements. Because a text element needs only one reference point, you can create it in the `OnLButtonDown()` handler in the view class. You'll also need a new item in the Element menu to set `TEXT` mode. You'll add this text capability to Sketcher in the following sequence:

- 1. Create a dialog resource and its associated class with an edit box control for input.
- 2. Add the new menu item.
- 3. Add the code to open the dialog for creating an element.
- 4. Add the support for a `CText` class.

## Creating an Edit Box Resource

Create a new dialog resource in Resource View by right-clicking the Dialog folder and selecting Insert Dialog from the pop-up. Change the ID for the new dialog to `IDD_TEXT_DLG`, and the caption text to `Enter Text`.

To add an edit box, select the edit control icon from the list of controls and then click the position in the dialog where you want to place it. You can adjust the size of the edit control by dragging its borders, and you can alter its position in the dialog by dragging the whole thing around. You can display the properties for the edit box by right-clicking and selecting Properties from the pop-up. You could first change its ID to `IDC_EDIT_TEXT`, as shown in Figure 18-16.

Some of the properties for this control are of interest at this point. First, select the `Multiline` property. Setting the value for this as `True` creates a multiline edit box in which the text you enter can span more than one line. This enables you to enter a long line of text that will still remain visible in its entirety in the edit box. The `Align text` property determines how the text is to be positioned in the multiline edit box. The value Left is fine here, but you also have the options for Center and Right.

![](img/285328c3dc38864544b261ce1963585c_1137_0.png)

FIGURE 18-16

If you were to change the value for the Want_Return property to True, pressing Enter on the keyboard while entering text in the control would insert a return character into the text string. This enables you to analyze the string if you want to break it into multiple lines for display. You don't want this effect, so leave the property value as False. In this state, pressing enter has the effect of selecting the default control (which is the OK button), so pressing enter closes the dialog.

If you set the value of the Auto_HScroll property to False, there is an automatic spill to the next line in the edit box when you reach the edge of the control while entering text. However, this is just for visibility in the edit box — it has no effect on the contents of the string. You could also change the value of the Auto_VScroll property to True to allow text to continue beyond the number of lines that are visible in the control. If you set the Vertical Scroll property to True, the edit control will be supplied with a scrollbar that will allow you to scroll the text.

When you've finished setting the properties for the edit box, close its Properties window. Make sure that the edit box is first in the tab order by selecting the Format > Tab Order menu item or by pressing Ctrl+D. You can then test the dialog by selecting the Test Dialog menu item or by pressing Ctrl+T. The dialog is shown in Figure 18-17.

![](img/285328c3dc38864544b261ce1963585c_1138_0.png)

FIGURE 18-17

You can even enter text into the dialog in test mode to see how it works. Clicking the OK or Cancel button closes the dialog.

## Creating the Dialog Class

After saving the dialog resource, you can create a suitable dialog class corresponding to the resource, which you could call CTextDialog. To do this, right-click the dialog in Resource View and select Add Class from the pop-up. The base class should be CDialog. Next you can add a control variable to the CTextDialog class by right-clicking the class name in Class View and selecting Add > Add Variable from the pop-up. Select IDC_EDIT_TEXT as the control ID and Value as the category. Call the new variable m_TextString and leave its type as CString — you'll take a look at this class after you've finished the dialog class. You can also specify a maximum length for it in the Max chars edit box, as shown in Figure 18-18.

![](img/285328c3dc38864544b261ce1963585c_1138_1.png)

FIGURE 18-18

A length of 100 is more than adequate for your needs. The variable that you have added here is automatically updated from the data entered into the control by the DDX mechanism. You can click Finish to create the variable in the CTextDialog class, and close the Add Member Variable wizard.

## The CString Class

You have already used CString objects a couple of times in Sketcher, but there's more to it than you have seen so far. The CString class provides a very convenient and easy-to-use mechanism for handling strings that you can use just about anywhere a string is required. To be more precise, you can use a CString object in place of strings of type const char*, which is the usual type for a character string in native C++, or of type LPCTSTR, which is a type that comes up frequently in Windows API functions.

The CString class provides several overloaded operators, as shown in the following table, that make it easy to process strings.

| OPERATOR | USAGE |
|---|---|
| = | Copies one string to another, as in:
str1 = str2;
str1 = _T("A normal string"); |
| + | Concatenates two or more strings, as in:
str1 = str2 + str3 + _T("more"); |
| += | Appends a string to an existing CString object, as in:
str1 += str2; |
| == | Compares two strings for equality, as in:
if (str1 == str2) // do something... |
| < | Tests if one string is less than another. |
| <= | Tests if one string is less than or equal to another. |
| > | Tests if one string is greater than another. |
| >= | Tests if one string is greater than or equal to another. |

The variables str1 and str2 in the preceding table are CString objects.

CString objects automatically grow as necessary, such as when you add an additional string to the end of an existing object. For example:

```
CString str = _T("A fool and his money ");
str += _T("are poor partners.");
```

The first statement declares and initializes the object str. The second statement appends an additional string to str, so the length of str automatically increases.
