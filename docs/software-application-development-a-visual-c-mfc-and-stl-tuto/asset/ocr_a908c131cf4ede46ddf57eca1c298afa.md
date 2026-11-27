```
// Set the rect tracker's position
m_RectTracker.m_rect.SetRect (top_left.x, top_left.y,
bottom_right.x, bottom_right.y);

// Track the mouse's position till left mouse button up
tracker_flag = m_RectTracker.Track (pWnd, point, TRUE);
// 0 => item not tracked, 1 => item was tracked

// Get the new tracker position and update the new block
position with the tracker position
blk_posn = m_RectTracker.m_rect.CenterPoint ();
(*it_blk) ->SetBlockPosition (blk_posn);

// Set flags
SetModifiedFlag (TRUE); // set the doc. as having been
modified to prompt user to save
UpdateAllViews (NULL); // indicate that sys. should redraw.
break;
}

// Return flag indicating if an item was tracked: 0 => not tracked,
// 1 => tracked.
return tracker_flag;
}
```

The TrackBlock() function iterates through the list of blocks and determines whether a block is selected by the user through a left-button-down event. If the point at which the click occurred is sufficiently close to the block, then the CRectTracker object, "m_RectTracker" is set up, using SetRect() and then tracked using Track(), whereupon release of the left mouse button, the movement action is terminated and the block position updated using SetBlockPosition(). If the left-button-down event is not sufficiently close to a block, then the action is deemed to have taken place over white space on the palette and the drawing of a connection object intended.

# 6.2.4 SET BLOCK POSITION

The developer will have noticed in the TrackItem() function provided earlier, the call to SetBlockPosition() to update the block's position with the center point of the tracking rectangle. Hence, add a public member function to the CBlock class with the prototype, void CBlock::SetBlockPosition(CPoint blk_posn), and edit the function as follows:

```
void CBlock::SetBlockPosition(CPoint blk_posn)
{
vector<CPort*>::iterator it_port; // vector iterator.

// Set the member var. to the incoming value.
m_ptBlockPosition = blk_posn;

// Calculate the position of the ports associated with this block since
its position has moved by iterating through the vector of I/o ports.
// Iterate through vec of input ports
for (it_port = m_vecInputPorts.begin(); it_port != m_vecInputPorts.end();
it_port++)
{
(*it_port) ->CalculatePortPosition();
}
}
```