
Click the Add Handler button to add the command handler to the class. Another dialog will be displayed that gives you the opportunity to change the handler function name to `OnUpdateScale`, which is a little more concise than the default. You can then click OK to close the dialog, and OK again to close the MFC Class Wizard dialog.

All you need is to complete the definition for the handler that was added, so add the following code to the function in `SketcherView.cpp`:

```
void CSketcherView::OnUpdateScale(CCmdUI *pCmdUI)
{
    pCmdUI->Enable();
    CString scaleStr;
    CString strFormat(_T("% View Scale : %d"), m_Scale);
    pCmdUI->SetText(scaleStr);
}
```

The parameter is a pointer to a `CCmdUI` object that encapsulates the status bar pane as a command target. You create a `CString` object and call its `Format()` function to generate the text string to be displayed in the pane. The first argument to `Format()` is a format control string in which you can embed conversion specifiers for subsequent arguments. The format string with the embedded specifiers is the same as for the C function, `printf()`. Each of the subsequent arguments is converted according to the corresponding format specifier in the first argument, so there must be one format specifier in the format string for each argument after the first. Here the `%d` specifier converts the value of `m_Scale` to a decimal string, and this is incorporated into the format string. Other common specifiers you can use are `%f` for floating point values and `%s` for string values. Calling `SetText()` for the `CCmdUI` object sets the string you supply as the argument in the status bar pane. Calling `Enable()` for the `CCmdUI` object causes the pane text to be displayed normally because the `BOOL` parameter has a default value of `TRUE`. An explicit argument of `FALSE` would make the pane text grayed out.

That's all you need for the view status bar. If you build Sketcher again, you should have multiple, scrolled windows, each at different scales, with the scale displayed in the status bar in each view.

## THE CSTRING CLASS

You used a `CString` object in the previous section, and there's more to it than you have seen so far. The `CString` class provides a convenient and easy-to-use mechanism for handling strings that you can use just about anywhere a string is required. To be more precise, you can use a `CString` object in place of strings of type `const TCHAR*`, or of type `LPCTSTR`, which is a type that comes up in Windows API functions. If you are using the DDX mechanism for strings, then you must use `CString`, otherwise DDX won't work.

The `CString` class provides the overloaded operators shown in the following table.

| OPERATOR | USAGE |
| :--- | :--- |
| = | Copies one string to another, as in:<br>str1 = str2;<br>str1 = _T("A normal string"); |
| + | Concatenates two or more strings, as in:<br>str1 = str2 + str3 + _T(" more"); |
| += | Appends a string to an existing CString object, as in:<br>str1 += str2; |
| == | Compares two strings for equality, as in:<br>if(str1 == str2) /do something... |
| < | Tests if one string is less than another. |
| <= | Tests if one string is less than or equal to another. |
| > | Tests if one string is greater than another. |
| >= | Tests if one string is greater than or equal to another. |

The variables str1 and str2 in the preceding table are CString objects.

CString objects automatically grow as necessary, such as when you add an additional string to the end of an existing object. For example:

```
CString str (_T("A fool and your money"));
str += _T(" are soon partners.");
```

The first statement declares and initializes the object str. The second statement appends an additional string to str, so the length of str automatically increases.

## USING AN EDIT BOX CONTROL

An edit box control is for managing text entry to an application. You will use an edit box control to add annotations to a sketch in Sketcher. You'll need a new Sketcher element type, CText, that encapsulates a text string, and a menu item in the Element menu to set TEXT mode for creating elements. Because a text element needs only one reference point, you can create it in the OnLButtonDown() handler in the view class. You'll add this text capability to Sketcher in the following sequence:

- 1. Create a dialog resource and its associated class with an edit box control for input.
- 2. Add the new menu item.
- 3. Add the code to open the dialog for creating a CText element.
- 4. Add support for creating CText elements.

### Creating an Edit Box Resource

Create a new dialog resource in Resource View by right-clicking the Dialog folder and selecting Insert Dialog. Change the ID for the new dialog to `IDD_TEXT_DLG`, and the Caption property value for the dialog to Enter Text.

To add an edit box, select the Edit Control icon in the Toolbox pane and click the position in the dialog where you want to place it. You can adjust the size of the edit control by dragging its borders, and you can alter its position in the dialog by dragging the whole thing around. You can display the properties for the edit box by right-clicking and selecting Properties from the pop-up. You could first change its ID to `IDC_EDIT_TEXT`, as shown in Figure 16-13.

Some of the properties for this control are of interest at this point. First, select the `Multiline` property. Setting the value for this to `True` creates a multiline edit box in which the text you enter can span more than one line. This enables you to enter a long line of text that will still remain visible in its entirety in the edit box. The `Align text` property determines how the text is to be positioned in the multiline edit box. The value `Left` is fine here, but you also have the options for `Center` and `Right`.

If you were to change the value for the `Want return` property to `True`, pressing Enter on the keyboard while entering the text in the control would insert a return character into the text string. This enables you to analyze the string if you want to break this into multiple lines for display. You don’t want this effect, so leave the property value as `False`. In this state, pressing Enter has the effect of selecting the default control (which is the `OK` button), which closes the dialog.

![](img/a15a882028969bf2beb78a417e3d0eec_820_0.png)

FIGURE 16-13

If you set the value of the `Auto HScroll` property to `False`, there is an automatic spill to the next line in the edit box when you reach the edge of the control while entering text. However, this is just for visibility in the edit box — it has no effect on the contents of the string. You could also change the value of the `Auto VScroll` property to `True` to allow text to continue beyond the number of lines that are visible in the control. If you set the `Vertical Scroll` property to `True`, the edit control will be supplied with a scrollbar that will allow you to scroll the text.

When you've finished setting the properties for the edit box, close its Properties window. Make sure that the edit box is first in the tab order by selecting the Format ➤ Tab Order menu item or by pressing Ctrl+D. You can then test the dialog by selecting the Test Dialog menu item or by pressing Ctrl+T. The dialog is shown in Figure 16-14. You can even enter text into the dialog in test mode to see how it works. Clicking the OK or Cancel button closes the dialog.

![](img/a15a882028969bf2beb78a417e3d0eec_821_0.png)

### Creating the Dialog Class

After saving the dialog resource, you can create a suitable dialog class corresponding to the resource, which you could call CTextDialog. To do this, right-click the dialog in the Editor pane and select Add Class. The base class should be CDialogEx. Next you can add a control variable to the CTextDialog class by right-clicking the class name in Class View and selecting Add ➤ Add Variable. Select IDC_EDIT_TEXT as the control ID and Value as the category. Call the new variable m_TextString and leave its type as CString. You can also specify a maximum length for it in the Max chars edit box, as shown in Figure 16-15.

![](img/a15a882028969bf2beb78a417e3d0eec_821_1.png)
