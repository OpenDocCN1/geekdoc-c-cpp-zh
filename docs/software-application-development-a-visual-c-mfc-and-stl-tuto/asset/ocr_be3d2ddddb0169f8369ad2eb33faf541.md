```
{
    e_block_type = eConstBlock;
}
else if(item_text == "LinearPnBlock")
{
    e_block_type = eLinearPnBlock;
}
else if(item_text == "SignalGeneratorBlock")
{
    e_block_type = eSignalGenBlock;
}
// -- SUBSYSTEM BLOCKS
else if(item_text == "SubsystemBlock")
{
    e_block_type = eSubsysBlock;
}
else if(item_text == "SubsystemInBlock")
{
    e_block_type = eSubsysInBlock;
}
else if(item_text == "SubsystemOutBlock")
{
    e_block_type = eSubsysOutBlock;
}} // end if block type
// -- CONSTRUCT BLOCK based on the enumerated type value.
pDoc->ConstructBlock(e_block_type);
// Print the final concatenated msg. using a msg. box.
// AfxMessageBox(AfxGetApp()->m_pszProfileName, nType, nIDHelp);
// end if leaf node
// Diagram Eng (end)
*pResult = 0;
}
```

The OnDblclkTreeDlgTree() function makes use of the GetSelectedItem() function to retrieve the handle of the selected item at the point of the double-click event. This handle is used to obtain any child items it may have through the call to GetChildItem(). If there are child items, then the selected item is not a leaf, and if there are no child items, then the selected item is a leaf and further action should not be taken. To identify which item is selected, the function GetItemText() is called to get the text item that was using InsertItem() in the InitTreeControl() function. Then, based upon the CString, "item_text" value, the appropriate action may be taken, i.e., the enumerated (EBlockType) "e_block_type" is set, in preparation for the call to ConstructBlock(e_block_type) following the conditional section.

However, as ConstructBlock() is called on the pointer-to-CDiaigmEngDoc, "pDoc", and the EnumBlockType enumerated type is used, include the "DiaigmEngDoc.h" header file at the top of the "TreeDialog.cpp" source file.

# 12.3 DOCKING OF THE TREE DIALOG WINDOW AS A TREE DIALOG BAR

The docking of the Tree Dialog window (IDD_TREE_DLG) needs to be performed manually, since the CTreeDialog class originally inherited from the CDialog base class, rather than the CDialogBar class. The following instructions present the necessary changes to allow the Tree Dialog window (IDD_TREE_DLG) with the Tree View control (ID_TREE_DLG_TREE) to be docked to the left side of the Main frame window as a dialog bar.