```
else
{
    str_label.Format( " %5.3e", f );
}
pDC->SetTextColor( RGB( 0, 0, 255 ) );
pDC->TextOut( text_pt.x, text_pt.y, str_label );
}
text_pt.x = box_bottom_left.x - 0.95*border;
text_pt.y = box_bottom_left.y - 0.465*box_height;
str_label.Format( " f(t)" );
pDC->SetTextColor( RGB( 0, 0, 0 ) );
pDC->TextOut( text_pt.x, text_pt.y, str_label );
// Graph title
text_pt.x = box_bottom_left.x + 0.4*box_width;
text_pt.y = box_top_left.y - 0.5*border;
str_label.Format( " Plot of f(t) vs. t" );
pDC->TextOut( text_pt.x, text_pt.y, str_label );
// RESET THE PREV. PEN
pDC->SelectObject( pOldPen );
}
```

# 20.7.3 Amend COutputBlock::BlockDlgWndParameterInput()

Finally, when the user has both the diagram model and the output graph windows visible, and then decides to switch between the radio button options (by double-clicking on the Output block to invoke the Output block dialog window and selecting the appropriate radio button followed by clicking the OK button), the desired graph properties should switch accordingly and immediately. To implement this updating of the graph window, amend the COutputBlock::BlockDlgWndParameterInput() function, as shown in bold in the following, to call SetModifiedFlag() and UpdateAllViews() upon the pointer-to-CDiagramEngDoc.

```
void COutputBlock::BlockDlgWndParameterInput()
{
    CString sMsg;    // string to be displayed
    UINT nType = MB_OK;    // style of msg. box
    UINT nIDhelp = 0;    // help context ID for the msg.

    // Create a dialog object. of class COutputBlockDialog : public
    CDialog
    // COutputBlockDialog oDlg;
    COutputBlockDialog oDlg( this );

    // Set the dialog class vars using the block class vars
    oDlg.m_iNotation = m_iNotation;
    oDlg.m_iTimePtDisplay = m_iTimePtDisplay;

    // Return val of DoModal() fn of ancestor class CDialog is checked to
    // determine which btn was clicked.
    if ( oDlg.DoModal() == IDOK )
    {
    // Assign COutputBlockDialog variable values to COutputBlock
    // variable values.
    m_iNotation = oDlg.m_iNotation;
    m_iTimePtDisplay = oDlg.m_iTimePtDisplay;
}
```