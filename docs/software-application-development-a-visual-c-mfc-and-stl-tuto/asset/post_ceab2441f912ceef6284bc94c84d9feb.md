
int list_size = GetDocument()->GetSystemModel()->GetAnnotationList().size();
UINT nID = ID_FORMAT_SHOW_ANNOTATIONS; // menu entry ID
// Get the correct menu item
CMenu *pMenu = AfxGetApp()->GetMainWnd()->GetMenu(); // get the main wnd menu
// Check Annotation List Size
if(list_size == 0)
{
    pCmdUI->Enable(FALSE);
    pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
    return;
}
else if(list_size > 0)
{
    pCmdUI->Enable(TRUE);
}
// Check Display State
if(draw_an == 1)
{
    pMenu->CheckMenuItem(nID, MF_CHECKED | MF_BYCOMMAND);
}
else if(draw_an == 0)
{
    pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
}
// DiagramEng (end)
}

The CSystemModel "m_iDrawAnnotationFlag" variable is set in the CDiagramEngDoc::OnFormatShowAnnotations() method and is used to set or unset the check mark (CheckMenuItem()) of the format menu entry from within the CDiagramEngView::OnUpdateFormatShowAnnotations() function.

The enabling and disabling are done using the pointer-to-CCmdUI, "pCmdUI", and a call to Enable() with the appropriate Boolean argument; FALSE and TRUE imply disabling and enabling of the entry, respectively [2]. To place a check mark next to the menu item, first the address of the main menu, "pMenu", is retrieved via the pointer-to-CWinThread, "m_pMainWnd", obtained through GetMainWnd(), and then a call to CheckMenuItem() is made upon the menu pointer, where the first argument, "nID", is the ID of the Format menu entry, i.e., ID_FORMAT_SHOW_ANNOTATIONS, and the second argument is a combination of flags: MF_CHECKED or MF_UNCHECKED with MF_BYCOMMAND or MF_BYPOSITION [2].

## 30.9 EDIT MENU-BASED ACTIONS

Chapter 29 presented implementation details for the Cut, Copy, Paste, Undo, and Redo editing actions, which required the existence of a CClipboard object, "m_clipboard", and a list of system models, "list<CSystemModel*> m_lsSystemModel", in the CDiagramEngDoc class. In order to cut and copy diagram entities, copy constructors were required for the main classes, and to undo and redo actions, the system models were retrieved from and stored in the system model list through the use of a CSystemModel copy constructor and an assignment operator. Now that CAnnotation objects are stored in a list of annotations, "m_lstAnnotation", a copy constructor should be provided to allow the editing actions to work in a similar manner to those for the other diagram-entity classes.

## 30.9.1 CUT, COPY, AND PASTE ACTIONS INVOLVING ANNOTATIONS

The event-handler function CDiagramEngDoc::OnEditCut(), for the Cut entry of the Edit menu currently iterates through the list of blocks and connection objects and checks whether the relevant diagram entity lies within the rubber band selection region; if so, a copy constructor is called to copy the entity and place it into the corresponding CCClipboard-based list before deleting the entity from the list in the CSystemModel class, and if not, no action is taken. The OnEditCopy() method functions in a similar manner, with the exception of deleting the underlying CSystemModel-based diagram entity from the relevant list. The OnEditPaste() function simply merges the CCClipboard-based lists with the underlying CSystemModel-based lists. To extend the cut, copy, and paste functionality for CAnnotation instances, the following additions are required:

- 1. Add a copy constructor and relevant methods to the CAnnotation class.
- 2. Add CAnnotation specific variables and methods to the CClipboard class.
- 3. Augment the OnEditCut(), OnEditCopy(), and OnEditPaste() functions.

### 30.9.1.1 Add a Copy Constructor and Relevant Methods to the CAnnotation Class

A (public) copy constructor is to be added to the CAnnotation class with the prototype, CAnnotation::CAnnotation(const CAnnotation &an), and edited as shown. The CAnnotation class is not derived from a base class and hence does not need to call a base class constructor through member initialization.

```
CAnnotation::CAnnotation(const CAnnotation &an)
{
    // Copy incoming argument values to object under construction
    m_sOutputTextSize = an.GetOutputTextSize();
    an.CreateAnnotationFont(m_fAnnotationFont); // pass underlying member var by ref to create new font
    m_iSize = an.GetSize();
    m_ptPosition = an.GetPosition();
    m_strAnnotation = an.GetStringAnnotation();
    m_strColor = an.GetColor();
    m_strFont = an.GetStringFont();
    m_strStyle = an.GetStyle();
}
```

The developer will notice that CAnnotation::CreateAnnotationFont() is called upon the incoming reference-to-a-constant-CAnnotation object, "an", where the member variable, "m_fAnnotationFont", of the to-be-constructed object is passed as an argument by reference. This is acceptable since the CreateAnnotationFont() function is constant and hence does not alter the object upon which it is called: here, "an".

An alternative way to construct a copy of the font was attempted and involved declaring a LOGFONT structure "LogFont" and then performing the following calls.

```
an.GetAnnotationFontCopy().GetLogFont(&logFont);
m_fAnnotationFont.CreateFontIndirect(&logFont);
```

However, this does not work, since although the constant GetAnnotationFontCopy() function may be of the form shown, the GetLogFont() function is in fact nonconstant, and hence, the constant nature of the copy constructor would not be upheld.

```
const CFont &CAnnotation::GetAnnotationFontCopy() const
{
    return m_fAnnotationFont;
}
```

As a result of this dilemma, the constant CreateAnnotationFont() function must be called passing the member variable as an argument, by reference (tricky)!

### 30.9.1.2 Add CAnnotation Specific Variables and Methods to the CCClipboard Class

The OnEditCut() and OnEditCopy() methods both copy selected diagram entities to the appropriate lists of the CCClipboard class; the OnEditPaste() method then merges these lists with the corresponding lists in the CSystemModel class. Hence, add a private member variable, named "m_lstAnnotation", to the CCClipboard class, with the type, list<CAnnotation*>. Add a public accessor function with prototype, list<CAnnotation*>&GetAnnotationList(void), to retrieve the list by reference and edit it as shown. This will require including the "Annotation.h" header file at the top of the "Clipboard.cpp" source file.

```
list<CAnnotation*>& CCClipboard::GetAnnotationList()
{
    return m_lstAnnotation;
}
```

Now the CCClipboard class destructor should be augmented to delete the list of CAnnotation pointers, "m_lstAnnotation", as shown in bold in the following.

```
CCClipboard::~CCClipboard()
{
    // Delete annotation list
    DeleteAnnotationList();

    // Delete block list
    DeleteBlockList();

    // Delete connection list
    DeleteConnectionList();
}
```

Finally, add a public member function to the CCClipboard class with the prototype, void CCClipboard::DeleteAnnotationList(void), and edit it as shown to first delete (delete) the pointers-to-CAnnotation in the list and then clear (clear()) the list.

```
void CCClipboard::DeleteAnnotationList()
{
    list<CAnnotation*>::iterator it_an;

    // Delete annotation list
    for(it_an = m_lstAnnotation.begin(); it_an != m_lstAnnotation.end(); it_an++)
    {
        delete (*it_an); // delete what it_an is pointing to:
        // i.e. dereference the it_an ptr and delete the ptr-to-CAnnotation.
    }
    m_lstAnnotation.clear();
}
```

### 30.9.1.3 Augment the OnEditCut(), OnEditCopy(), and OnEditPaste() Functions

Now the cut, copy, and paste functions need to be augmented to iterate through the list of CAnnotation pointers, "m_lstAnnotation", and perform copy construction and merging operations. Edit the CDiagramEngDoc::OnEditCut() function as shown in bold in the following (the ellipsis ("...") denotes omitted and unchanged code for brevity).

```
void CDiagramEngDoc::OnEditCut()
{
    // TODO: Add your command handler code here
    // DiagramEng (start)
    int intersected = 0;
    int intersected_head = 0;
    int intersected_tail = 0;
    double blk_width = 0;
    double delta = 0.25*m_DeltaLength;
    CAnnotation *pAN = NULL;
    CBlock *pBlock = NULL;
    CConnection *pCon = NULL;
    CPoint an_posn;
    CPoint blk_posn;
    CPoint head_pt;
    CPoint tail_pt;
    CRectTracker temp_tracker;
    list<CAnnotation*> &an_list = m_SystemModel.GetAnnotationList();
    list<CAnnotation*>&an_list_cb = m_Clipboard.GetAnnotationList();
    list<CAnnotation*>::iterator it_an;
    list<CBlock*> &blk_list = m_SystemModel.GetBlockList();
    list<CBlock*> &blk_list_cb = m_Clipboard.GetBlockList();
    list<CBlock*>::iterator it_blk;
    list<CConnection*> &con_list = m_SystemModel.GetConnectionList();
    list<CConnection*>&con_list_cb = m_Clipboard.GetConnectionList();
    list<CConnection*>::iterator it_con;
    // -- IF A RUBBER BAND HAS BEEN CREATED
    if(m_iRubberBandCreated == 1)
    {
    ...
    // -- ITERATE THROUGH BLOCKS
    ...
    // -- ITERATE THROUGH ALL CONNECTIONS (of this model)
    ...
    // -- ITERATE THROUGH ANNOTATIONS
    it_an = an_list.begin();
    while(it_an != an_list.end())
```
