
![](img/6111abe16905abce988c6281cdf49178_932_0.png)

FIGURE 29.1 Selecting the complete diagram automatically, as shown by the gray rectangle, by choosing Select All from the Edit menu.

Operations toolbar, the state of the select-all action (if active) needs to be reset. Hence, add the code shown in bold to the CDiagramEngDoc::OnInitTrackMultipleItems() function, to turn off the select-all state prior to performing any diagram entity movement subsequently done via CDiagramEngDoc::TrackItem().

```
void CDiagramEngDoc::OnInitTrackMultipleItems()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int key_flag = 1; // 0 => can't call TrackMultipleItems(),
    // => can call TrackMultipleItems.

    // Reset select-all action
    ResetSelectAll();

    // Set the m_iKeyFlagTrack member variable using SetKeyFlagTrack(1)
    SetKeyFlagTrack(key_flag);
    // DiagramEng (end)
}
```

Now if the user runs the application and chooses Select All from the Edit menu, the entire diagram is selected as shown in Figure 29.1. If the user performs a left-button-down event or selects the Track Multiple Items button, then the select-all state is deactivated.

## 29.3 CUT, COPY, AND PASTE

The cut, copy, and paste operations allow the user to edit a system model diagram through the use of a clipboard object that has a list of blocks and connections to store selected diagram entities. In order to copy blocks and connections, copy constructors and the related accessor methods need to be added to the project for the following classes (in alphabetical order): CBlock, CBlockShape, CConnection, and CPort, and all the derived CBlock-based classes. In addition, the CDiagramEngDoc-based event-handler functions, OnEditCut(), OnEditCopy(), and OnEditPaste(), need to be associated with their corresponding object IDs to perform editing operations. The general steps to add the edit-based functionality to the project are as listed, where specific details follow:

- 1. Add CDiagramEngDoc-based event-handler functions.
- 2. Add CClipboard class declaration and definition.
- 3. Add class copy constructors and related methods.

### 29.3.1 Add CDiagramEngDoc-Based Event-Handler Functions

The Cut, Copy, and Paste entries of the Edit menu currently do not have event-handler functions associated with their object IDs: Table 29.1 shows the corresponding object, properties, settings, and functions to be added for these actions. Hence, add the OnEditCut(), OnEditCopy(), and OnEditPaste() event-handler functions corresponding to the ID_EDIT_CUT, ID_EDIT_COPY, and ID_EDIT_PASTE object IDs, respectively, for the CDiagramEngDoc class using the Class Wizard, and edit these functions as shown. Their prototypes are as follows.

- 1. void CDiagramEngDoc::OnEditCut(void)
- 2. void CDiagramEngDoc::OnEditCopy(void)
- 3. void CDiagramEngDoc::OnEditPaste(void)

```
void CDiagramEngDoc::OnEditCut()
{
  // TODO: Add your command handler code here
  // DiagramEng (start)
  int intersected = 0;
  int intersected_head = 0;
  int intersected_tail = 0;
  double delta_width;
  double delta_height = 0.25*m_deltaLength;
  //CBlock *pBlock = NULL;
  //CConnection *pCon = NULL;
  CPoint head_pos;
  CPoint head_pt;
  CPoint tail_pt;
  CRectTracker temp_tracker;
  list<CBlock*>& blk_list = m_SystemModel.GetBlockList();
  //list<CBlock*>& blk_list_cb = m_Clipboard.GetBlockList();
  list<CBlock*>::iterator it_blk;
  list<CConnection*>& con_list = m_SystemModel.GetConnectionList();
  //list<CConnection*>& con_list_cb = m_Clipboard.GetConnectionList();
  list<CConnection*>::iterator it_con;
  // -- IF A RUBBER BAND HAS BEEN CREATED
  if(m_iRubberBandCreated == 1)
  {
    // Create a temp tracker since m_RectTracker will have its coords updated when the rubber band is moved.
    temp_tracker = m_RectTracker;
    // -- ITERATE THROUGH BLOCKS
    it_blk = blk_list.begin();
    while(it_blk != blk_list.end())
    {
      // Get block properties
      blk_posn = (*it_blk)->GetBlockPosition();
      blk_width = (*it_blk)->GetBlockShape().GetBlockWidth();

      // Determine if item lies within rubber band
      intersected = DetermineCurrentAndIntersectRects
          (temp_tracker, blk_posn, (blk_width*0.5));
      if(intersected)
      {
        // COPY BLOCK TO CLIPBOARD BLOCK LIST
        //pblock = (*it_blk)->CopyBlockData();
        //blk_list_cb.push_back(pBlock);

        // Delete Output Block View
        DeleteOutputBlockView(*it_blk);

        // Delete block
        delete *it_blk;    // delete block pointed to by it_blk
        it_blk = blk_list.erase(it_blk); // delete element at
            // offset it_blk in list (that held the block)
      }
      else // only increment the iterator if there were no
          intersection
      {
        it_blk++;
      }// end for it_blk
    }

    // -- ITERATE THROUGH ALL CONNECTIONS (of this model)
    it_con = con_list.begin();
    while(it_con != con_list.end())
    {
        // -- CHECK HEAD OR TAIL POINT SELECTED (denoting connection
        // selection)

        // -- Get Tail Point
        tail_pt = (*it_con)->GetConnectionPointTail();

        // Determine if item lies within rubber band
        intersected_tail = DetermineCurrentAndIntersectRects
            (temp_tracker, tail_pt, delta);

        // -- Get Head Point
        head_pt = (*it_con)->GetConnectionPointHead();

        // Determine if item lies within rubber band
        intersected_head = DetermineCurrentAndIntersectRects
            (temp_tracker, head_pt, delta);

        // -- Check if head or tail points circumscribed
        if(intersected_tail || intersected_head)
        {
            // COPY CONNECTION TO CLIPBOARD CONNECTION LIST
            //pcon = new CConnection(**it_con);
            //con_list_cb.push_back(pCon);

            // Disconnect all tail points from all the bend points on
            // this connection.
            DisconnectTailPointsFromBendPoints(*it_con);
            // Delete connection
            delete *it_con; // delete actual connection pointed to
                by it_con

            it_con = con_list.erase(it_con); // delete element at
                offset it_con in list (that held the connection)
        }
        else
        it_con++;
    }// end for it_con

    // Reset member vars.
    m_iRubberBandCreated = 0; // end the rubber band state
    SetKeyFlagTrack(0); // reset the key-based track flag since
        tracking aborted

    // Set flags
    SetModifiedFlag(TRUE); // set the doc. as having been modified
        to prompt user to save
    UpdateAllViews(NULL); // indicate that sys. should redraw.
  }// end if m_iRubberBandCreated

  // DiagramEng (end)
}
```

The CDiagramEngDoc::OnEditCut() method functions in a similar manner to the OnEditDeleteGroupedItems() function of the same class: the list of blocks and connections are iterated over, and if they lie within the tracking rectangle (DetermineCurrentAndIntersectRects()), they may be cut from the system model and copied to a to-be-added clipboard. The lines commented out (shown in bold) will be uncommented later once the clipboard and copy constructor functionality is added to the project.

The CopyBlockData() function is called on the pointer-to-CBlock, "pBlock", and based on the derived runtime type of the pointer, the correct CBlock-derived class version of this method will be called to initiate block copy construction (added later).

The connections are also copy-constructed by calling the CConnection copy constructor once the connection-based for loop. The connection-based iterator, "it_con", is dereferenced twice: once to gain access to the pointer-to-CConnection and then a second time to access the CConnection object which is then used in CConnection copy construction (added later).

```
void CDiagramEngDoc::OnEditCopy()
{
// TODO: Add your command handler code here
// DiagramEng (start)
int intersected = 0;
int intersected_head = 0;
int intersected_tail = 0;
double blk_width;
double delta = 0.25*m_dDeltaLength;
//CBlock *pBlock = NULL;
//CConnection *pCon = NULL;
CPoint blk_posn;
CPoint head_pt;
CPoint tail_pt;
CRectTracker temp_tracker;
list<CBlock*> &blk_list = m_SystemModel.GetBlockList();
// list<CBlock*> &blk_list_cb = m_Clipboard.GetBlockList();
```
