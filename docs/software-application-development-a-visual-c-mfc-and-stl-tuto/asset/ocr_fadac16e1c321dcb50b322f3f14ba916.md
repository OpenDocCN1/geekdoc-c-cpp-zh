# 30.9.2 UNDO AND REDO OF EDITING ACTIONS INVOLVING ANNOTATIONS

The Undo and Redo entries of the Edit menu allow the user to undo and redo system model based editing actions, and assign a system model stored in the system model list, "m_lstSystemModel", to the (in vogue) system model object, "m_SystemModel", through the use of the CSystemModel assignment operator, CSystemModel::operator=(). However, to initially place the system models into the list, the CDiagramEngDoc::SaveSystemModelToList() function is called, wherein the copy constructor, CSystemModel::CSystemModel(const CSystemModel &sm), is invoked to make a copy of the current system model before its address is added to the list. Now, given the introduction of a list of annotations, "m_lstAnnotation", to the CSystemModel class, changes need to be made to the following methods:

+   1. CDiagramEngDoc::SaveSystemModelToList()
+   2. CSystemModel::CSystemModel(const CSystemModel &sm)
+   3. CSystemModel::operator=(const CSystemModel &sm)

# 30.9.2.1 Augment the Model Saving Function

The purpose of the CSystemModel::SaveSystemModelToList() function is to initially save an empty system model in the list of system models, "m_lstSystemModel", and, thereafter, save the current (in vogue) system model, "m_SystemModel", to the list, through the use of the CSystemModel copy constructor. Hence, augment the SaveSystemModelToList() function as shown in bold in the following, to delete the list of annotation objects required for the generation of an initial empty model. Only one line of additional code is required; unchanged and omitted code is denoted by an ellipsis ("...").

```
void CDiagramEngDoc::SaveSystemModelToList()
{
    int i;
    int lst_size;
    list<CSystemModel*>::iterator it_sm;
    list<CSystemModel*>::iterator it_sm_erase_start;
    CSystemModel *pSystemModel = NULL;

    // Place an empty model in the list to begin with, representing an
    // empty palette
    if (m_lIndexSystemModel == 0)
    {
        // Copy constructor called to construct a copy of a system model
        pSystemModel = new CSystemModel(m_SystemModel);

        pSystemModel->DeleteBlockList();
        pSystemModel->DeleteConnectionList();
        pSystemModel->DeleteSourceOutputLoopLists();
        pSystemModel->DeleteAnnotationList();

        m_lstSystemModel.push_back(pSystemModel);
    }

    // Determine start point for erase
    ...

    // Delete unwanted elements and then erase the portion of the list
    ...
```