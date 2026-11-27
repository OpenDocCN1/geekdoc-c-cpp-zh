CDiagramEngDoc::DeleteBlock() or CDiagramEngDoc::OnEditDeleteGrouped Items(). The pointer-to-CBlock is passed into the function and used to identify the correct block-related view to be deleted.

The call to GetFirstViewPosition() gets the first view in the list of views for the current document, i.e., for the instance of CDiagramEngDoc. GetNextView() is used to iterate through the list of views. The first conditional (if) statement checks to verify that the pointer-to-CView is not NULL and that it is a kind of COutputBlockView object. The second conditional (if) statement checks that the address of the block ("m_pOutputBIK") to which the view is associated is the same as that of the block, "ptr_blk", to be deleted, i.e., the correct Output block's view window will be destroyed. If so, the pointer-to-COutputBlock, "m_pOutputBIK", of the COutputBlockView class is set to NULL through a call to SetRefOutputBlock(NULL), preventing attempted access to nonexistent data, and the associated view window is destroyed using a call to DestroyWindow().

# 20.6.2 Modify CDiagramEngDoc::DeleteBlock()

Individual block deletion is performed by choosing Delete Item on the Context menu, whereupon OnDeleteItem() and then DeleteBlock() are sequentially called. Now, within the DeleteBlock() function, prior to block deletion, the DeleteOutputBlockView() function should be called to set its pointer-to-COutputBlock, "m_pOutputBIK", to NULL (as shown in the previous function) and close the view window. Hence, edit the function as shown in bold in the following.

```
int CDiagramEngDoc::DeleteBlock()
{
 int count = 0; // counter
 int delete_blk = 0; // blk deletion flag
 double dist; // Euclidean dist bw. block posn and point posn.
 double width; // block width
 CPoint blk_posn; // block posn.
 CPoint point; // local point var.
 CString sMsg; // main msg string
 UINT nType = MB_OK; // style of msg. box
 UINT nDHelp = 0; // help context ID for the msg.
 list<CBlock*>::iterator it_blk; // iterator
 list<CBlock*>::iterator it_er = NULL; // element to erase
 // Get the point at which the context menu was invoked
 point = m_ptContextMenu; // init a local copy.
 // Print msg.
 //sMsg.Format("\n CDiagramEngDoc::DeleteBlock(), point
 (x,y) = (%d,%d)\n ", point.x, point.y);
 //AfxMessageBox(sMsg, nType, nDHelp);
 // Get a copy of the blk_list in the system model
 list<CBlock*> &blk_list = GetSystemModel()->GetBlockList();
 // MUST BE A REFERENCE!
 // Iterate through the list to find which item to delete.
 for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
 {
 blk_posn = (*it_blk)->GetBlockPosition();
 width = (*it_blk)->GetBlockShape()->GetBlockWidth();
 dist = sqrt(pow((blk_posn.x - point.x),2) +
 pow((blk_posn.y - point.y),2));
 if(dist <= 0.5*width*0.5)
```