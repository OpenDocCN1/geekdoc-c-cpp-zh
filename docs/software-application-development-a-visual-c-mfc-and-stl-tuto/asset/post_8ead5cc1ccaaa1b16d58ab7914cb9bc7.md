
![](img/6111abe16905abce988c6281cdf49178_962_0.png)

FIGURE 29.4. (a) An evolving editing and successive saving of system models that form a list of system models (0–3): system model zero is intentionally empty, denoting the start of the editing procedure. (b) Undoing two steps, making system model one in vogue: the other models remain in the list and are shown with a dashed outline. (c) Redoing one step, making system model two in vogue: the other models remain in the list and are shown with a dashed outline. (d) Undoing one step reverting to system model one, followed by adding another connection and block and saving the changes into the next available position in the list (system model two): the following models are erased from the list (struck out). (e) Undoing two steps, making the empty system model zero, in vogue: models one and two still remain in the list and are shown with dashed outlines.

backtrack to a previous model state (Figure 29.4b), and redoing an action would advance the user to the next saved state (Figure 29.4c): this is the case if no further editing and saving is performed, but rather simply undoing or redoing a previous action. However, if the user backtracks, or undoes successive actions to arrive at, e.g., system model one, and then makes a change to the diagram followed by a saving of the content (Figure 29.4d), then the remaining system models in the list are erased, and the newly saved diagram stored at the next available position in the list, i.e., system model one is edited and saved as the new system model two. Subsequent undoing would take the user back, e.g., to system model zero (Figure 29.4e). Then, the user would not be able to undo prior to system model zero, nor redo beyond system model two, as expected, since no models exist or are accessible beyond the bounds of the list.

To implement the Undo and Redo actions of the Edit menu, the following general steps are to be taken, where specific details are provided in the ensuing sections:

- 1. Add the Undo and Redo event-handler functions to the CDiagramEngDoc class.
- 2. Add functionality to save system models to a list to the CDiagramEngDoc class.
- 3. Add a copy constructor to the CSystemModel class.
- 4. Add an assignment operator to the CSystemModel class.
- 5. Add functionality to update the user interface to the CDiagramEngView class.
- 6. Testing the editing actions.

## 29.4.1 ADD THE UNDO AND REDO EVENT-HANDLER FUNCTIONS TO THE CDiagramEngDoc CLASS

Table 29.1 shows menu entry objects, IDs, captions, prompts, settings, and event-handler functions that are currently available in the DiagramEng application. The Edit/Undo entry should be accompanied by the associated Edit/Redo entry to redo the previously undone action. Hence, add the new Edit/Redo menu entry beneath the existing Edit/Undo menu entry with the properties and settings shown in Table 29.2.

Incidentally, to allow the key combination specified next to the Edit/Redo menu entry in Table 29.2, the Accelerator key settings need to be set as follows: (1) navigate to the Accelerator menu under the Diagram resources menu in the Resources pane, (2) double-click IDR_MAINFRAME, (3) right-click the ID title and select New Accelerator to generate the dialog window shown in Figure 29.5, and (4) enter ID_EDIT_REDO as the ID, "Y" as the key, "Ctrl" as the modifier, and VirtKey as the type.

Now the event-handler functions associated with the menu entry IDs need to be added to the project (using the ClassWizard), to perform the undoing and redoing editing actions. Both of

| Object | Property | Setting | Event-Handler Function |
|---|---|---|---|
| Edit/Undo | ID | ID_EDIT_UNDO | OnEditUndo() |
| | Caption | &UndoCtrl+Z | |
| | Prompts | Undo the last action\nUndo | |
| Edit/Redo | ID | ID_EDIT_REDO | OnEditRedo() |
| | Caption | &RedoCtrl+Y | |
| | Prompts | Redo the previously undone action\nRedo | |

![](img/6111abe16905abce988c6281cdf49178_963_0.png)

FIGURE 29.5 Accelerator key properties for the ID, ID_EDIT_REDO, corresponding to the Edit/Redo menu entry.

these functions are to be added to the CDiagramEngDoc class, since this class has as a member variable, a CSystemModel "m_SystemModel" object, and will also contain a list of pointers-to-CSystemModel, i.e. "list<CSystemModel*> m_listSystemModel", that will record the various saved changes to the evolving editing of a system model. Hence, add the OnEditUndo() event-handler function to the CDiagramEngDoc class for the ID_EDIT_UNDO object ID, and edit it as shown.

```
void CDiagramEngDoc::OnEditUndo()
{
    // TODO: Add your command handler code here
    // DiagramEng (start)
    int i;
    CSystemModel *pSystemModel = NULL;
    list<CSystemModel*>::iterator it_sm;
    // Check index denoting position in list
    if(m_iIndexSystemModel == 0)
    {
        m_iEditUndoFlag = 0; // menu disable flag set to disabled
        return;
    }
    else
    {
        m_iIndexSystemModel--; // decrement index to get previous item in list
        // Adjust undo flag
        if(m_iIndexSystemModel == 0)
        {
            m_iEditUndoFlag = 0; // menu disable flag set to disabled
        }
        else
        {
            m_iEditUndoFlag = 1; // menu disable flag set to enabled
        }
        // Adjust redo flag
        m_iEditRedoFlag = 1;
    }
    // GET A SAVED SYSTEM MODEL FROM THE LIST OF PTRS-TO-CSystemModel
    it_sm = m_listSystemModel.begin();
    for(i=0; i<m_iIndexSystemModels; i++)
    {
        if(i == m_iIndexSystemModel)
        {
            pSystemModel = *it_sm;
            break;
        }
        else
        {
            it_sm++;
        }
    }
    // ASSIGN SYSTEM MODEL IN LIST TO STANDALONE SYSTEM MODEL USING ASSIGNMENT OPERATOR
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
