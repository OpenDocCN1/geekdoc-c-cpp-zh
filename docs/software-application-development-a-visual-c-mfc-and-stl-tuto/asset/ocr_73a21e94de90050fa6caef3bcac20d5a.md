CDiagramEngDoc::FineMoveItem() function as shown in bold in the following to call the FineMoveAnnotation() function added later.

```
void CDiagramEngDoc::FineMoveItem(int key_flag)
{
    int item_moved = 0; // flag indicating entity movement

    // Check whether block was selected and moved
    // item_moved = FineMoveBlock(key_flag);
    if(item_moved)
    {
        return;
    }

    // Check whether connection bend point was selected and moved
    // item_moved = FineMoveConnectionBendPoint(key_flag);
    if(item_moved)
    {
        return;
    }

    // Check whether annotation was selected and moved
    item_moved = FineMoveAnnotation(key_flag);
    if(item_moved)
    {
        return;
    }

    // End fine movement action by switching m_iFineMoveFlag = 0
    if(item_moved == 0)
    {
        SetFineMoveFlag(item_moved);
    }
}
```

Add a public member function to the CDiagramEngDoc class with the following prototype, int CDiagramEngDoc::FineMoveAnnotation(int key_flag), and edit it as shown to process the initial and subsequent entries into the function and move the annotation according to the key pressed.

```
int CDiagramEngDoc::FineMoveAnnotation(int key_flag)
{
    int delta_x = 1; // incr. in x direc.
    int delta_y = 1; // incr. in y direc.
    int move_flag = 0; // flag indicating entity movement
    double dist; // Euclidean dist bw. annotation posn and point posn.
    double length = 0.25*m_DeltaLength; // reference length
    CPoint an_posn; // annotation posn.
    CPoint point; // local point var.
    list<CAnnotation*>::iterator it; // annotation iterator
    static CAnnotation *pAn = NULL; // ptr-to-annotation to hold
    // the chosen annotation's address.

    // Get the point at which the context menu was invoked
    point = m_ptContextMenu; // init a local copy.

    // -- IF THIS IS THE FIRST ENTRY INTO THIS FN THEN RECORD THE ADDRESS
    // OF THE SELECTED ANNOTATION
```