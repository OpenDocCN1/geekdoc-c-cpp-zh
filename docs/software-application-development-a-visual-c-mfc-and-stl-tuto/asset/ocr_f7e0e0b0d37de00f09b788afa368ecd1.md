```
// Record which block to erase
delete_bp = 1;
it_er = it_pt;
break;
}
// end for it_pt
// Delete the item in the list
if(delete_bp == 1)
{
    bend_pts_list.erase(it_er); // delete element at offset
    it_er in list (that held the bend pt)
    count = (*it_con)->GetConnectionBendPointsList().size();
    //sMsg.Format("\nIn CDiagramEngDoc::DeleteConnectionBendPoint() ,
    size = $d\n", count);
    //AfxMessageBox(sMsg, nType, nIDHelp);
}
// end for it_con
// Set as modified and redraw the doc.
SetModifiedFlag(TRUE); // set the doc. as having been modified to
prompt user to save
UpdateAllViews(NULL); // indicate that sys. should redraw.
// Return a flag indicating whether an item was deleted
return delete_bp;
}
```

Note that “break” is required in the first distance-checking conditional (if) statement if the mouse cursor position was close enough to a bend point. This is so, since after the bend point is found, the for loop concerning bend points for the particular connection should be terminated. Note also that delete should not be called to delete the CPoint object, i.e., the statement, “delete (*it_pt)” is not required in the second conditional (if) statement in the DeleteConnectionBendPoint() function: “erase(it_er)” will suffice.

# 6.5.2 DELETION OF A CONNECTION

A connection consists of at least a tail point and a head point, and any bend points, if they have been inserted, using the Context menu, by the user. Deletion of a connection line should be achieved by right-clicking on the connection’s head point and choosing Delete Item from the Context menu. The CDiagramDoc::OnDeleteItem() function then calls, DeleteBlock(), DeleteConnectionBendPoint(), and DeleteConnection(), to determine the proximity of the point at which the Context menu was invoked, i.e., m_ptContextMenu(), to the item being examined for deletion, i.e., blocks, bend points, and whole connections, respectively.

The user can also right-click on approximately the midpoint of any of the line segments connected by the tail point, bend points, and the head point, and choose Delete Item, from the Context menu; depending on the proximity of the mouse cursor to the midpoint of the connection line segment, the connection will be deleted. The problem with the latter method is that the midpoint of a connection line segment is not clearly visible, but the head point marked clearly by an arrowhead allows a more accurate positioning of the mouse cursor to delete the connection. Hence, in the following code, the developer will notice that the midpoint-based bend point deletion method has been commented out, but the developer is free to choose the preferred method.