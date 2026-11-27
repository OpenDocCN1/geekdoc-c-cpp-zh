
The reason why the scaled diagram using the zooming functions is not serialized is that the View menu entries concern, primarily, viewing of a model and not the editing of its underlying data attributes.

## 28.9 SUMMARY

The implementation of a scroll view requires deriving the original CView-based CDiagramEngView class from CScrollView and changing CDiagramEngView- and CDiagramEngDoc-based functions; the CDiagramEngView::OnInitialUpdate() function, wherein a call to CScrollView::SetScrollSizes() is made, is used to set scrolling characteristics.

However, since scroll view is in place, a conversion is required to be made between device points and logical points DPtoLP() and vice versa, LPtoDP(), and the points are related as follows, (xp, yp) = (xv + Δx, yv + Δy), where the change in scroll position, (Δx, Δy), may be obtained using CScrollView::GetScrollPosition(). The functions that requires explicit point conversions are the CDiagramEngView-based methods, OnContextMenu(), OnLButtonDblClk(), OnLButtonDown(), OnLButtonUp(), and OnMouseMove(); and the CDiagramEngDoc-based methods, TrackBlock(), TrackConnection(), TrackConnectionBendPoint(), TrackConnectionEndPoint(), TrackMultipleItems(), and DetermineTrackerDeltaPosition(). As a result of the scroll view-based changes, the user could place blocks off the palette, and hence, a CSystemModel::NullifyNegativeCoordinates() function was introduced to reset negative coordinate values to zero.

The automatic fitting of the viewport scale to the physical window is performed using the CScrollView::SetScaleToFitSize() function, and a member variable, "m_iAutoFitFlag", was introduced to toggle between the original and the scaled views and set a check mark (CheckMenuItem()) next to the "Auto Fit Diagram" View menu entry.

Zooming in and out of a view displaying the model diagram was performed using the CDiagramEngView event-handler functions OnViewZoomIn() and OnViewZoomOut(), and the CSystemModel::ScaleSystemModel() function used to scale the underlying diagram entities' geometry, including that of blocks, connection head, tail, and bend points, and the CDiagramEngDoc member variable, "m_dDeltaLength".

Finally, to complete the View menu, a Reset Diagram entry and its OnViewResetDiagram() event-handler function were added to call the ResetDefaultGeometry() method of the CDiagramEngDoc class to allow the user to reset the default diagram geometry; this function is also called by the OnFileSave() and OnFileSaveAs() methods of the same class prior to serialization.

## REFERENCES

- 1. Microsoft Support, Logical and Physical Coordinate Relationship, http://support.microsoft.com/kb/74044, (accessed July 31, 2010).
- 2. Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.
- 3. Brinkster, Scroll Views, http://aclac.brinkster.net/MFC/ch10b.htm, (accessed July 31, 2010).
- 4. Prossie, J., Programming Windows 95 with MFC, Part VIII: Printing and print previewing, Microsoft Systems Journal, 11(4), 39–58, April, 1996.

## 29 Edit Menu

### 29.1 INTRODUCTION

The Edit menu currently has the entries, Undo, Cut, Copy, Paste, Delete Grouped Items, Select All, and Add Multiple Blocks, as shown in Table 29.1: functionality exists for Delete Grouped Items and Add Multiple Blocks, but is absent for the remaining items. Here, all event-handler functions and related class member methods will be added for the Edit menu to allow the user to easily and efficiently perform the most common editing actions typically available in Windows-based applications. The CDiagramEngDoc-based event-handler functions, OnEditUndo(), OnEditCut(), OnEditCopy(), and OnEditPaste(), listed in Table 29.1, are intended, but do not currently exist in the project, and OnEditSelectAll() exists but currently has no working functionality.

| Object | Property | Setting | Event-Handler Function |
| :--- | :--- | :--- | :--- |
| Edit/Undo | ID | ID_EDIT_UNDO | OnEditUndo() |
| | Caption | &Undo\nCtrl+Z | |
| | Prompts | Undo the last action\nUndo | |
| Edit/Cut | ID | ID_EDIT_CUT | OnEditCut() |
| | Caption | &Cut\nCtrl+X | |
| | Prompts | Cut the selection and put it on the Clipboard\nCut | |
| Edit/Copy | ID | ID_EDIT_COPY | OnEditCopy() |
| | Caption | &Copy\nCtrl+C | |
| | Prompts | Copy the selection and put it on the Clipboard\nCopy | |
| Edit/Paste | ID | ID_EDIT_PASTE | OnEditPaste() |
| | Caption | &Paste\nCtrl+V | |
| | Prompts | Insert Clipboard contents\nPaste | |
| Edit/Delete Grouped Items | ID | ID_EDIT_DELETE | OnEditDeleteDeleteGroupedItems() |
| | Caption | &Delete | |
| | Prompts | Delete the selection\nDelete | |
| Edit/Select All | ID | ID_EDIT_SELECTALL | OnEditSelectAll() |
| | Caption | Select &All | |
| | Prompts | Selection of all contents\nSelect All | |
| Edit/Add Multiple Blocks | ID | ID_EDIT_ADD_MULTI_BLOCKS | OnEditAddMultipleBlocks() |
| | Caption | Add &Multiple Blocks | |
| | Prompts | Add multiple blocks\nAdd Multiple Blocks | |

### 29.2 SELECTION OF ALL CONTENT

To perform an editing action, the CRectTracker object, "m_RectTracker", is to be used to first circumscribe the item, before subsequently invoking an event-handler function to change the data-structure state of the system model. Currently the user can click the Track Multiple Items button on the Common Operations toolbar and then use the cursor to draw a red dotted rectangle about the items to be acted upon. A similar action is to be taken to select all document-based content, where a tracking rectangle is automatically set up based on the extreme coordinate points of diagram entities on the palette, without the user needing to manually circumscribe items using the mouse. The changes to be made to the project to allow complete automatic selection of diagram items using a CRectTracker object are as listed where specific details follow:

- 1. Add a select-all-related member variable to the CDiagramEngDoc class.
- 2. Complete the CDiagramEngDoc::OnEditSelectAll() function.
- 3. Add a function to the CSystemModel class to get the diagram coordinate minima.
- 4. Add a resetting mechanism to cancel the select-all operation.

### 29.2.1 ADD A SELECT-ALL-RELATED MEMBER VARIABLE TO THE CDiagramEngDoc CLASS

The select-all state, to be denoted by an integer member variable, is to be activated upon entry in the CDiagramEngDoc::OnEditSelectAll() function and reset in either OnInitTrackMultipleItems() of the same class, or CDiagramEngView::OnLButtonDown(). Hence, add a private integer member variable to the CDiagramEngDoc class with the name, "m_iSelectAll". Initialize this variable to zero in the CDiagramEngDoc constructor function as shown in bold in the following.

```
CDiagramEngDoc::CDiagramEngDoc()
{
    // TODO: add one-time construction code here

    // DiagramEng (start)

    m_iKeyFlagTrack = 0;
    m_iFineMoveFlag = 0;
    m_iRubberBandCreated = 0;
    m_iSelectAll = 0;
    m_dDeltaLength = 50.0;
    m_strPath = "";
    // DiagramEng (end)
}
```

### 29.2.2 Complete the CDiagramEngDoc::OnEditSelectAll() Function

The purpose of the CDiagramEngDoc::OnEditSelectAll() function is to automatically set the CRectTracker object, "m_RectTracker", without the user needing to do so explicitly with the mouse. Hence, add the detail to the OnEditSelectAll() member function, as shown, to do the following: (1) get a pointer to the view, "pView", associated with the document, (2) use "pView" to create a device context, (3) cast the pointer-to-CView to a pointer-to-CScrollView to prepare the device context (OnPrepareDC()), (4) determine the diagram coordinate minima and extrema, (5) set up the CRectTracker object, "m_RectTracker", and (6) manually draw a rectangle circumscribing the selected content.

```
void CDiagramEngDoc::OnEditSelectAll()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int buffer = 20;        // 20 point buffer
    CPoint ptExtrema;       // extreme coordinates of diagram entities of system model
    CPoint ptMinima;        // minimum coordinates of diagram entities of system model

    // AfxMessageBox("...\n CDiagramEngDoc::OnEditSelectAll()\n", MB_OK, 0);

    // Get the position of the first view in the list of views for the
    // current doc.
    POSITION posn = GetFirstViewPosition();

    // Get a pointer to the view identified by posn.
    CView *pView = GetNextView(posn);        // CView is derived from CWnd, so pView can be used with the rect tracker
    // Create a device context using CView *pView where CView is derived from CWnd
    CDC dc(pView);

    // CScrollView-related impl.
    //((CScrollView*)pView)->OnPrepareDC(&dc); // prepare device context, casting pView to ptr-to-CScrollView

    // Determine Diagram Coordinate Minima and Extrema and creating a bounding box
    ptMinima = m_SystemModel.DetermineDiagramCoordinateMinima();
    // pseudo minima
    ptExtrema = m_SystemModel.DetermineDiagramCoordinateExtrema();
    // pseudo maxima

    ptMinima.x -= buffer;
    ptMinima.y -= buffer;
    ptExtrema.x += buffer;
    ptExtrema.y += buffer;

    // - IF A TRACKER NOT BEEN CREATED, THEN CREATE IT.
    if (m_iRubberBandCreated == 0)
    {
    // Set up the CRectTracker "m_RectTracker" object directly
    m_RectTracker.m_rect.SetRect(ptMinima, ptExtrema);

    // Manually create a dotted lined rectangle circumscribing all diagram entities
    CPen pen(PS_DOT, 1, RGB(50,50,50));        // create a pen: RGB(0,0,0) black
    CPen *pOldPen = dc.SelectObject(&pen);    // create a copy
    dc.SetROP2(R2_NOTXORPEN);        // make the rectangle transparent
    dc.Rectangle(m_RectTracker.m_rect.TopLeft().x, m_RectTracker.m_rect.TopLeft().y, m_RectTracker.m_rect.BottomRight().x, m_RectTracker.m_rect.BottomRight().y); // create the rectangle using the m_RectTracker object coords.
    dc.SelectObject(pOldPen);        // reset the old pen
```
