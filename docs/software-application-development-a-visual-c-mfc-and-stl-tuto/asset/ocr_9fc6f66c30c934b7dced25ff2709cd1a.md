![](bbox=[0.18, 0.08, 0.82, 0.17])

FIGURE 12.2 Common Operations toolbar (second from the top) showing the block library button represented by a closed folder icon (second from the left).

# TABLE 12.2 Common Operations Toolbar Button Settings: Object, ID, Class, and the Corresponding Command Event-Handler Function

| Object (Toolbar Button) | ID | Class | COMMAND Event-Handler |
|---|---|---|---|
| Add Multiple Blocks | ID_EDIT_ADD_MULTI_BLOCKS | CDiagramEngDoc | OnEditAddMultipleBlocks() |

The developer will recall that the event-handler function to generate the Block Library Dialog window is CDiagramEngDoc::OnEditAddMultipleBlocks(). This function declares a CBlockLibDlg object, "oDlg", which allows the original check-box-based block-selection dialog window to be presented to the user as shown in Figure 12.3.

The OnEditAddMultipleBlocks() function is now modified, with the addition of an extra conditional statement "if(display_item == 2)", which declares a CTreeDialog object, "oDlg", which allows the Tree Dialog (IDD_TREE_DLG) added above, to display the Tree View control (IDC_TREE_DLG_TREE).

Hence, edit the OnEditAddMultipleBlocks() function with the code shown in bold in the following. To compile and run the code, the header file "TreeDialog.h" needs to be included at the top of the "DiagramEngDoc.cpp" file since a CTreeDialog object is being implicitly constructed.

![](bbox=[0.3, 0.6, 0.7, 0.9])

FIGURE 12.3 BlockLibraryDialog check-box-based dialog window allowing block selection.