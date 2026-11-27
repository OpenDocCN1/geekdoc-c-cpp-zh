```
list<CBlock*>::iterator it_blk;
list<CCConnection*> &con_list = m_SystemModel.GetConnectionList();
//list<CCConnection*> &con_list_cb = m_Clipboard.GetConnectionList();
list<CCConnection*>::iterator it_con;

// -- IF A RUBBER BAND HAS BEEN CREATED
if (m_RubberBandCreated == 1)
{
// Create a temp tracker since m_RectTracker will have its coords
updated when the rubber band is moved.
temp_tracker = m_RectTracker;

// -- ITERATE THROUGH BLOCKS
for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
{
// Get block properties
blk_posn = (*it_blk) ->GetBlockPosition();
blk_width = (*it_blk) ->GetBlockShape().GetBlockWidth();
// Determine if item lies within rubber band
intersected = DetermineCurrentAndIntersectRects
(temp_tracker, blk_posn, (blk_width*0.5));
if(intersected)
{
//COPY BLOCK TO CLIPBOARD BLOCK LIST
//pBlock = (*it_blk)->CopyBlockData();
//blk_list_cb.push_back(pBlock);
}
}// end for it_blk

// -- ITERATE THROUGH ALL CONNECTIONS (of this model)
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
// -- CHECK HEAD OR TAIL POINT SELECTED (denoting connection
selection)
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
if (intersected_tail || intersected_head)
{
// COPY CONNECTION TO CLIPBOARD CONNECTION LIST
// pCon = new CConnection(**it_con);
// con_list_cb.push_back(pCon);
}
}// end for it_con
```