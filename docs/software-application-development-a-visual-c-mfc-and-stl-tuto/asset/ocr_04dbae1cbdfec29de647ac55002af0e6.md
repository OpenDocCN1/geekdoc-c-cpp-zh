connection tail points attached to the bend points, then these need to be disconnected prior to deleting the *primary* connection.

Add a public member function to the CDiagramEngDoc class with prototype void CDiagramEngDoc::DisconnectTailPointsFromBendPoints(CConnection *con), and edit it as shown in the following. Notice that the incoming argument is of type pointer-to-CConnection: the result of dereferencing the "it_er" iterator, or equivalently, the "it_con" iterator (see the following DeleteConnection() function).

```
void CDiagramEngDoc::DisconnectTailPointsFromBendPoints(CConnection *con)
{
    list<CPoint>::iterator it_pt;
    list<CPoint> bend_pts_list = con->GetConnectionBendPointsList();
    for(it_pt = bend_pts_list.begin(); it_pt != bend_pts_list.end(); it_pt++)
    {
        // Unsnap any tail points connected to this bend point prior to
        // delete bend point
        DisconnectTailPointsFromBendPoint(&(*it_pt)); // pass address of
        // the bend_pt
    }
}
```

In the if statement concerning deletion of the connection from the connection list in the DeleteConnection() function below, make a call to the newly added function DisconnectTailPointsFromBendPoints() as shown in bold. Here the iterator "it_er" itself is dereferenced ("*it_er"), passing the pointer-to-CConnection object to the disconnecting function: this is the case since "it_er" was assigned "it_con" in the prior loop concerning the connection list, and dereferencing the "it_con" iterator yields the item stored in the connection list, i.e., the pointer-to-CConnection object.

```
int CDiagramEngDoc::DeleteConnection()
{
    ...
    // Delete the connection in the list
    if(delete_con == 1)
    {
        // Disconnect all tail points from all the bend points on this
        // connection.
        DisconnectTailPointsFromBendPoints(*it_er);
        delete *it_er; // delete actual connection pointed to by
        it_er
        con_list.erase(it_er); // delete element at offset it_er in list
        // (that held the connection)
        //count = m_SystemModel.GetBlockList().size();
        //sMsg.Format("\n CDiagramEngDoc::DeleteBlock(), size = %d\n",
        //count);
        //AfxMessageBox(sMsg, nType, nIDhelp);
    }
    ...
}
```

Now upon compiling and running the code, a *primary* connection object, with a bend point to which a tail point of a *secondary* connection is attached, may be deleted, disconnecting the tail point, as shown in Figure 8.5.