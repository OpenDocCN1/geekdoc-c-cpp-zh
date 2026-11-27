```
// Adjust index
lst_size = m_lstSystemModel.size();
m_iIndexSystemModel = lst_size - 1;
// Adjust Undo/Redo flags
if (m_iIndexSystemModel == 0) // if at the beginning of the list
{
    m_bEditUndoFlag = 0; // can't undo
}
else
{
    m_bEditUndoFlag = 1; // can undo
}
m_bEditRedoFlag = 0; // at the end of the list so can't redo
}
```

Initially ("m_IndexSystemModel == 0"), a blank system model (Figure 29.4a system model zero) is placed in the list of system models, "m_lstSystemModel", since this allows the user to undo editing actions until an empty palette occurs, implicitly signifying the start of the editing procedure. If this were not the case, the user could only revert back to the original, nonempty model, which would feel intuitive. The copy constructor is used to make a copy of the existing model, and then list deletion functions are called to empty the model.

Then, as explained using Figure 29.4, if a model is being saved (Figure 29.4d), all items in the list following that specified by the index, "m_iIndexSystemModel", are erased, where the address of the new model is to be placed at the new end of the list. The iterator "it_sm" is incremented to determine the starting position of the erase action, which is performed using the list function erase(). However, prior to erasing list members, delete() is called to invoke the destructor to delete the system model, the pointer to which is accessed by dereferencing the "it_sm" iterator.

The CSystemModel copy constructor is then used to make a copy of the current system model and saves its address, denoted by "pSystemModel", in the list of system models, "m_lstSystemModel". A check is then made to determine whether the list size is greater than the maximum allowed, "m_iNSysModels"; if so, then the element at the front of the list is deleted, using delete and then removed using pop_front(). If delete is not called to destroy the system model object, then a memory leak would occur. The interested reader may choose to experiment with this and run a debug-build configuration of the application using the debugger, and upon exiting the application, the leaks will be displayed in the Debug output window of the IDE.

Finally, the integer index, "m_iIndexSystemModel", is incremented and denotes the position of the last system model in the list, and the Edit/Undo and Edit/Redo flag-like variables are set.

# 29.4.3 Add a Copy Constructor to the CSystemModel Class

The developer will have noticed in the CDiagramEngDoc::SaveSystemModelToList() function provided earlier that a copy of the current system model, "m_SystemModel", is made and its address stored in "pSystemModel" prior to being placed in the list, "m_lstSystemModel". Hence, a copy constructor is required to be added to the CSystemModel class with the following prototype, CSystemModel::CSystemModel(const CSystemModel &sm), and edited as follows.

```
CSystemModel::CSystemModel(const CSystemModel &sm)
{
    int i = 0;
    int nocls = 0;
    int *tour_vec_copy = NULL;
    CBlock *pBlock = NULL;
    CConnection *pCon = NULL;
```