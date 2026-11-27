```
// -- IF A RUBBER BAND HAS BEEN CREATED, AND LEFT-CLICK INSIDE
// ENCLOSING REGION, THEN POSSIBLY MOVE ITEMS.
// CSCrollView-related change: use the logical point "ptLogical"
// rather than the device point "point"
// else if ((m_RectTracker.HitTest(point) != CRectTracker::hitNothing)
&& (m_iRubberBandCreated == 1))
else if ((m_CRectTracker.HitTest(ptLogical)
!= CRectTracker::hitNothing) && (m_iRubberBandCreated == 1))
{
// Create a temp tracker since m_RectTracker will have its coords
// updated when the rubber band is moved.
temp_tracker = m_RectTracker;

// -- ITERATE THROUGH BLOCKS
for(it_blk = blk_list.begin(); it_blk != blk_list.end();
it_blk++)
{
...
// end for it_blk

// -- ITERATE THROUGH ALL CONNECTIONS (of this model)
for(it_con = con_list.begin(); it_con != con_list.end();
it_con++)
{
...
// end for it_con

// -- ITERATE THROUGH ANNOTATIONS
for(it_an = annotation_list.begin(); it_an != annotation_list.
end(); it_an++)
{
// ANNOTATION
an_posn = (*it_an)->GetPosition();

// Determine if item lies within rubber band
// intersected = DetermineCurrentAndIntersectRects
(temp_tracker, an_posn, delta);
if(intersected)
{
if(item_tracked == 0)
{
// Determine the tracker's change in position
// CSCrollView-related change: use the logical point
"ptLogical" rather than the device point "point"
// item_tracked = DetermineTrackerDeltaPosition
(pWnd, point, tracker_init, delta_posn);
item_tracked = DetermineTrackerDeltaPosition
(pWnd, ptLogical, tracker_init, delta_posn);
}

// Update annotation posn.
(*it_an)->SetPosition(an_posn + delta_posn);

// Set flags
SetModifiedFlag(TRUE); // set the doc. as having been
modified to prompt user to save
```