

```
// -- DRAW CONNECTIONS ----------------
list<CCConnection*>* con_list = GetConnectionList(); // local connection list
list<CCConnection*>* con_list_e = GetConnectionListError(); // local connection list in error (disconnected connections)

// Iterate through the connection list
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
    (*it_con)->DrawConnection(pDC);
}

// Prepare the device context for the disconnected connections.
ModelErrorPenColor(apen_color);
CPen lpen2(PS_SOLID, pen_width, pen_color);
pDC->SelectObject(lpen2);

// Iterate through the connection list in error (i.e. disconnected connections)
for(it_con = con_list_e.begin(); it_con != con_list_e.end(); it_con++)
{
    (*it_con)->DrawConnection(pDC);
}

// -- DRAW ANNOTATIONS ----------------
// Iterate through the annotation list
for(it_an = m_lstAnnotation.begin(); it_an != m_lstAnnotation.end(); it_an++)
{
    (*it_an)->DrawAnnotation(pDC);
}

// -- RESET THE PREV. PEN ----------------
pDC->SelectObject(poldPen);
}
```

The DrawAnnotation() function called earlier now needs to be added to the CAnnotation class to actually present each annotation in the list on the screen. Hence, add a public member function to the CAnnotation class with the prototype, void CAnnotation::DrawAnnotation(CDC *pDC), and edit the function as shown.

```
void CAnnotation::DrawAnnotation(CDC *pDC)
{
    // Select the new font
    CFont *pOldFont = pDC->SelectObject(&m_fAnnotationFont);

    // Set the color
    if(m_strColor == "Red")
    {
        pDC->SetTextColor(RGB(255, 0, 0));
    }
    else if(m_strColor == "Green")
    {
        pDC->SetTextColor(RGB(0, 255, 0));
    }
    else if(m_strColor == "Blue")
    {
        pDC->SetTextColor(RGB(0, 0, 255));
    }
    else
    {
        pDC->SetTextColor(RGB(0, 0, 0)); // m_strColor == "Black" or otherwise.
    }

    // Display the annotation in the current font
    pDC->TextOut(m_ptPosition.x, m_ptPosition.y, m_strAnnotation);

    // Record the size of the text
    m_sOutputTextSize = pDC->GetOutputTextExtent(m_strAnnotation);

    // Reset the old font
    pDC->SelectObject(pOldFont);
}
```

The new font, "m_fAnnotationFont", is used in the call to SelectObject() to select the object into the device context[2]. The annotation color is then set using the member variable, "m_strColor" and SetTextColor(). The annotation, "m_strAnnotation", is then displayed using TextOut() and positioned at the point, "m_ptPosition", on the screen. Then the size of the output text output is recorded in the CSize member variable, "m_sOutputTextSize" (to be used later). Finally, the old font, "pOldFont", is reselected into the device context. Now, when the user runs the application, the annotation details entered through the dialog window may be viewed on the screen, as shown in Figure 30.4.

The diagram represents the linear state equations used to model a second-order linear differential equation representing a mechanical mass–spring–damper system (Example 3-3, p. 73 of Ref. [3])

\( m\ddot{y}(t) + b\dot{y}(t) + ky(t) = u(t) \) (30.1)

where m, b, k, y(t), and u(t) are the mass, damping constant, spring constant, output mass displacement from the equilibrium position, and external force input to the system, respectively.

The state and output equations in linear form are

![](img/6111abe16905abce988c6281cdf49178_1001_0.png)

FIGURE 30.4 The state and output equations model diagram augmented with mathematical annotations.

\( y(t) = C(t)x(t) + D(t)u(t) \) (30.2b)

where x(t), u(t), and y(t) are the state, control, and output vectors, respectively. A(t), B(t), C(t), and D(t) are the state, control, input, and direct transmission matrices, respectively [3]

The user will have noticed the new CSize member variable, "m_sOutputTextSize", used in the DrawAnnotation() function given earlier. Hence, add this new private CSize member variable to the CAnnotation class. In addition, add a public constant accessor function to the CAnnotation class with prototype, CSize CAnnotation::GetOutputTextSize(void) const, and edit it as shown to return the member variable.

```
CSize CAnnotation::GetOutputTextSize() const
{
    return m_sOutputTextSize;
}
```

## 30.5 DELETING ANNOTATIONS

Now that annotations exist on the model diagram, the user should be able to delete them using the Context menu in a similar manner to the deletion of blocks, connections, connection-based bend points, and block-based ports. Hence, edit the CDiagramEngDoc::OnDeleteItem() function as shown in bold in the following to call the DeleteAnnotation() function.

```
void CDiagramEngDoc::OnDeleteItem()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int item_deleted = 0;

    // Delete a block
    item_deleted = DeleteBlock();
    if(item_deleted == 1)
    {
        return;
    }

    // Delete a block port
    item_deleted = DeletePort();
    if(item_deleted == 1)
    {
        return;
    }

    // Delete a connection bend point
    item_deleted = DeleteConnectionBendPoint();
    if(item_deleted == 1)
    {
        return;
    }

    // Delete a connection line
    item_deleted = DeleteConnection();
    if(item_deleted == 1)
    {
        return;
    }

    // Delete an annotation
    item_deleted = DeleteAnnotation();
    if(item_deleted == 1)
    {
        return;
    }
} // DiagramEng (end)
```

Now add the DeleteAnnotation() function to the CDiagramEngDoc class with the prototype, int CDiagramEngDoc::DeleteAnnotation(void), and edit the function as shown to iterate through the list of annotations, "m_lstAnnotation", and delete the appropriate proximal annotation.

```
int CDiagramEngDoc::DeleteAnnotation()
{
    int delete_an = 0; // annotation deletion flag
    double dist; // Euclidean dist bw. annotation posn and point posn.
    double length = 0.25*m_dDeltaLength; // reference length.
    CPoint an_posn; // annotation posn.
    CPoint point; // local point var.
    list<CAnnotation*>::iterator it_an; // iterator
    list<CAnnotation*>::iterator it_er = NULL; // element to erase

    // Get the point at which the context menu was invoked
    point = m_ptContextMenu; // init a local copy.

    // Get a copy of the annotation list in the system model
    list<CAnnotation*> annotation_list = GetSystemModel().
    GetAnnotationList(); // MUST BE A REFERENCE!

    // Iterate through the list to find which item to delete.
    for(it_an = annotation_list.begin(); it_an != annotation_list.end();
    it_an++)
    {
        an_posn = (*it_an)->GetPosition();

        dist = sqrt(pow((an_posn.x - point.x),2) + pow((an_posn.y - point.y),2));
        if(dist <= length)
        {
            // Record which annotation to erase
            delete_an = 1;
            it_er = it_an;
            break;
        }
    }

    // Delete the item in the list
    if(delete_an == 1)
    {
        // Delete annotation
        delete *it_er; // delete actual annotation pointed to by it_er
        annotation_list.erase(it_er); // delete element at offset it_er in list (that held the annotation)
    }

    // Set as modified and redraw the doc.
    SetModifiedFlag(TRUE); // set the doc. as having been modified to prompt user to save
    UpdateAllViews(NULL); // indicate that sys. should redraw.
}

// Return a flag indicating whether an item was deleted
return delete_an;
}
```

The DeleteAnnotation() function behaves in a similar manner to the DeleteBlock() function: the list of annotations is iterated over and if the position of the annotation is within a disk or radius "length" (as named in the code given earlier), then the iterator is recorded ("it_er = it_an") and used to delete the CAnnotation pointer in the underlying list, "m_lstAnnotation".

Now that an individual annotation may be deleted, a group of annotations needs to be deleted via selection of the Delete Grouped Items entry on the Context menu. Hence, edit the CDiagramEngDoc::OnEditDeleteGroupedItems() function as shown in bold in the following; the ellipsis, "...", denotes omitted but unchanged code.

```
void CDiagramEngDoc::OnEditDeleteGroupedItems()
{
// TODO: Add your command handler code here
int intersected = 0;
int intersected_head = 0;
int intersected_tail = 0;
double blk_width;
double delta = 0.25*m_DeltaLength;
CPoint an_pos;
CPoint bend_pt;
CPoint blk_posn;
CPoint head_pt;
CPoint tail_pt;
CRectTracker temp_tracker;
list<CAnnotation*> &annotation_list = GetSystemModel().
GetAnnotationList();
list<CAnnotation*>::iterator it_an;
list<CBlock*> &blk_list = GetSystemModel().GetBlockList();
list<CBlock*>::iterator it_blk;
list<CConnection*>::iterator it_con;
list<CConnection*> &con_list = GetSystemModel().GetConnectionList();
list<CPoint*>::iterator it_pt;
// -- IF A RUBBER BAND HAS BEEN CREATED
if (m_RubberBandCreated == 1)
{
// Create a temp tracker since m_RectTracker will have its coords
updated when the rubber band is moved.
temp_tracker = m_RectTracker;
// -- ITERATE THROUGH BLOCKS
...
// -- ITERATE THROUGH ALL CONNECTIONS (of this model)
...
// -- ITERATE THROUGH ANNOTATIONS
it_an = annotation_list.begin();
}
```

