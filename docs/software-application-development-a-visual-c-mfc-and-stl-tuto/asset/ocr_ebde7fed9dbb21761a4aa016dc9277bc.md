# B.2.2 Add a New CConnection Class

A new class, CConnection, is required in the project to manage the connection objects. Hence, add a new class to the project, select Generic Class for the class type and CConnection for the class name, and leave the “Base class(es)” box empty since the class is not derived from a base class:

+   1. Add two private CPoint member variables to the CConnection class with the names “m_ptFrom” and “m_ptTo”, representing the tail and head points of the connection, respectively.
+   2. Add a new public constructor to the CConnection class with the prototype, CConnection::CConnection(CPoint ptFrom, CPoint ptTo), and edit the function as shown in the following to initialize the member variables.

```
CConnection::CConnection(CPoint ptFrom, CPoint ptTo)
{
    // Init of member vars.
    m_ptFrom = ptFrom;
    m_ptTo = ptTo;
}
```

# B.2.3 Add a Function to Add the Connection to the List

The CConnection object should be added to a list of connection objects for convenient storage: a member variable and method are required. Hence, add a private member variable of type list<CConnection*> with name “m_lstConnection” to the CExpl10Doc class. The warning “Template declarations or definitions cannot be added” is presented. Hence, add a private integer “m_lstConnection” to the CExpl10Doc class and then change it manually to “list<CConnection*> m_lstConnection”, and make the changes to the function prototype in both the source, “Expl10Doc.cpp”, and header, “Expl10Doc.h”, files.

Add a public member function to the CExpl10Doc class to add the CConnection object to the list of connections, “m_lstConnection”, with the prototype, void CExpl10Doc::AddConnection(CPoint ptFrom, CPoint ptTo), and edit the function as follows.

```
void CExpl10Doc::AddConnection(CPoint ptFrom, CPoint ptTo)
{
    CString sMsg;         // main msg string
    UINT nType = MB_OK;   // style of msg. box
    UINT nIDHelp = 0;     // help context ID for the msg.
    // Print msg.
    sMsg.Format("\n CExpl10Doc::AddConnection(), from (%d,%d)
    to (%d,%d)\n", ptFrom.x, ptFrom.y, ptTo.x, ptTo.y);
    // AfxMessageBox(sMsg, nType, nIDHelp);
    // Create a new CConnection obj.
    CConnection *pCon = new CConnection(ptFrom, ptTo);
    // Add the new connection to the connection list
    m_lstConnection.push_back(pCon);
    // Mark the document as being modified
    SetModifiedFlag();
}
```