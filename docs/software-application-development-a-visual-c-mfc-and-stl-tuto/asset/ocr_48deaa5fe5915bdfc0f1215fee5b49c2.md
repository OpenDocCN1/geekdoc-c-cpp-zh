```
// m_SystemModel = *pSystemModel; is equivalent to, m_SystemModel.
operator=(*pSystemModel);
m_SystemModel.operator=(*pSystemModel);

// Snap connection end points
SnapConnectionEndPointsAfterInitialConstruction();

// Update All Views
UpdateAllViews(NULL);

} // DiagramEng (end)
}
```

The developer will notice that in the CDiagramEngDoc::OnEditUndo() function provided earlier, an integer index-like variable, "m_iIndexSystemModel", is used to denote the position in the list of system models, "m_lstSystemModel", of the model in vogue, which is then extracted from the list and assigned to the existent, "m_SystemModel" object that may be subsequently edited. The assignment is performed using an assignment operator (to be added later). The maximum number of items in the list is fixed and is denoted by "m_iNSysModels". In addition, the integer flag-like variables, "m_iEditUndoFlag" and "m_iEditRedoFlag", are used to enable or disable the Undo and Redo entries on the Edit menu, respectively. e.g., when the undoing action reaches beginning of the system model list, the Undo action will be disabled, or otherwise it is enabled; similarly, when the redoing action reaches the end of the system model list, the Redo action will be disabled, or otherwise it is enabled. The updating of the user interface is actually performed by the OnUpdateEditUndo() function to be added to CDiagramEngView class later.

In addition, the SnapConnectionEndPointsAfterInitialConstruction() function needs to be called, to set the "m_pRefFromPoint", "m_pRefFromPort", and "m_RefToPort" of the CConnection objects concerned, directly after the "m_SystemModel" object is assigned the member data of the model stored in the list.

Hence, the developer should add the following private member variables to the CDiagramEngDoc class: four integer variables, "m_iIndexSystemModel", "m_iNSysModels", "m_iEditRedoFlag", and "m_iEditUndoFlag", and one list of pointers-to-CSystemModel, "list<CSystemModel*> m_lstSystemModel" (initialization is performed in the constructor later).

Now, add the OnEditRedo() event-handler function to the CDiagramEngDoc class for the ID_EDIT_REDO object ID using the Class Wizard, and edit it as shown.

```
void CDiagramEngDoc::OnEditRedo()
{
    // TODO: Add your command handler code here
    // DiagramEng (start)
    int i;
    int size;
    CSystemModel *pSystemModel = NULL;
    list<CSystemModel*>::iterator it_sm;

    // Check index denoting position in list
    size = m_lstSystemModel.size();
    if((size == 0) || (m_iIndexSystemModel == (size - 1)))
    {
        m_iEditRedoFlag = 0;      // menu disable flag set to disabled
        return;
    }
    else
```