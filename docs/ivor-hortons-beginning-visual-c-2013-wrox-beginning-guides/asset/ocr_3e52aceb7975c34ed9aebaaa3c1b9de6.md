The implementations of the BN_CLICKED event handlers for all of these radio buttons are similar because each just sets the pen width in the dialog object. As an example, the handler for IDC_PENWIDTH0 is as follows:

```
void CPenDialog::OnPenwidth0()
{
    m_PenWidth = 0;
}
```

You need to add the code for all six handlers to the CPenDialog class implementation, setting m_PenWidth to 1 in OnPenwidth1(), to 2 in OnPenwidth2(), and so on.

# COMPLETING DIALOG OPERATIONS

You must now modify the OnPenwidth() handler in CSketchDoc to make the dialog effective. Add the following code to the function:

```
// Handler for the pen width menu item
void CSketchDoc::OnPenwidth()
{
    CPenDialog adlg;                    // Create a local dialog object

    // Set pen width in the dialog to that in the document
    adlg.m_PenWidth = m_PenWidth;

    if(adlg.DoModal() == IDOK)          // Display the dialog as modal
        m_PenWidth = adlg.m_PenWidth;   // When closed with OK, get the pen width
}
```

The m_PenWidth member of the adlg object is set to the pen width stored in the m_PenWidth member of the document; you still have to add this member to CSketchDoc. The DoModal() function call now occurs in the if statement condition, which is true if the DoModal() function returns IDOK. In this case you retrieve the pen width stored in the adlg object and store it in the m_PenWidth member of the document. If the dialog is closed by the Cancel button, the keyboard escape key, or the close icon, IDOK won't be returned by DoModal() and the value of m_PenWidth in the document object will not be changed.

Note that even though the dialog is closed when DoModal() returns a value, the adlg object still exists, so you can call its member functions. The adlg object is destroyed on return from OnPenwidth().

All that remains to do is support variable pen widths in your application is to update the affected classes: CSketchDoc, CElement, and the four element classes derived from CElement.

# Adding Pen Widths to the Document

You need to add the m_PenWidth member to the document class, and the GetPenWidth() function to allow external access to the value stored. You should add the following bolded statements to the CSketchDoc class definition: