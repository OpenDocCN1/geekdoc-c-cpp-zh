```
if(con_length < min_length)
{
    sMsgTemp.Format("\n CSystemModel::AddConnection() \n") ;
    sMsg += sMsgTemp;
    sMsgTemp.Format("Connection line from point (%d, %d) to point
    (%d, %d) \n", ptFrom.x, ptFrom.y, ptTo.x, ptTo.y);
    sMsg += sMsgTemp;
    sMsgTemp.Format("Connection length = %lf < %lf = min_length. \n",
    con_length, min_length);
    sMsg += sMsgTemp;
    sMsgTemp.Format("Add new connection >= min_length.\n") ;
    sMsg += sMsgTemp;
    //AfxMessageBox(sMsg, nType, nIDHelp);
    valid = 0; // connection not long enough
    return valid;
}
else
{
    valid = 1; // connection long enough
    // Create a new CConnection obj.
    CConnection *pCon = new CConnection(ptFrom, ptTo);
    // Add the new connection to the connection list
    m_listConnection.push_back(pCon);
    // Get a ptr. to the doc. to call the CDocument member fn.
    SetModifiedFlag(), and mark the doc. as modified (TRUE).
    GetDocumentGlobalFn()->SetModifiedFlag(TRUE);
}
return valid;
```

Third, add the SnapConnectionEndPointsAfterInitialConstruction() function to the CDiagramEngDoc class, with the prototype void CDiagramEngDoc::SnapConnectionEndPointsAfterInitialConstruction(void). Edit the function as shown to iterate over the list of connections and attempt a snap of the end points to ports and bend points.

```
void CDiagramEngDoc::SnapConnectionEndPointsAfterInitialConstruction()
{
    int modified = 0; // flag indicating whether drawing is
    CPoint head_pt; // connection head point
    CPoint tail_pt; // connection tail point
    CPoint *from_point = NULL; // connection from point
    CPoint *to_port = NULL; // connection from port
    CPort *to_port = NULL; // connection to port
    list<CConnection*>::iterator it;
    list<CConnection*> con_list = GetSystemModel()->GetConnectionList();
    // -- ITERATE THROUGH SYSTEM MODEL'S CONNECTION LIST
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // Get tail and head points of connection
        tail_pt = (*it_con)->GetConnectionPointTail();
        head_pt = (*it_con)->GetConnectionPointHead();
    }
```