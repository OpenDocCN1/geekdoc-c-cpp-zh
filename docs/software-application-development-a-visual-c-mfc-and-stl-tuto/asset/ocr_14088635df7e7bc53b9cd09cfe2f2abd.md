```
sMsg += sMsgTemp;
sMsgTemp.Format("\n Total no. of disconnected connections = %d.",
	n_discon);
sMsg += sMsgTemp;
AfxMessageBox(sMsg, nType, nIDhelp);
}
return error;
}
```

The developer will notice that a list of “connections in error”, i.e., “m_lstConnectionError”, is used: this is a list of pointers-to-CConnection and records those connections that are currently in a disconnected connection state. Hence, add a private member variable to the CSystemModel class to record the disconnected connections of type, “list<CCConnection*>” with name, “m_lstConnectionError”. Add a public accessor function to the CSystemModel class to get the connection list by reference, with the prototype: list<CCConnection*> &GetConnectionListError(void), and edit the function as shown in the following.

```
list<CCConnection*> &CSystemModel::GetConnectionListError()
{
// Return the connection list by reference
return m_lstConnectionError;
}
```

The developer will also note that this error-recording connection list is cleared by the call “m_lstConnectionError.clear()”, upon each entry to the function and also at the end of the model validating stage in the ValidateModel() function. This is necessary since, for each validation of the model, the list should only record disconnected connections. Note also that “delete *it_con” followed by “m_lstConnectionError.erase(it_con)” is not performed to clear the list since doing so would delete the actual connection objects of the system model. In addition, if clear() is not called at the end of the model validating stage, and if a previously disconnected connection were to be deleted from the model diagram by the user, then the “m_lstConnectionError” would hence a pointer to a Connection object that would no longer exist and the program would crash. Hence, the list, “m_lstConnectionError”, must be promptly cleared at the end of the model validating stage.

Now, the disconnected connections, i.e., the “connections in error” recorded in the list “m_lstConnectionError”, need to be drawn in red for easy identification by the user. Various changes need to be made to the program that affect existing functions and are introduced in the following sections.

# 18.3 CHANGES TO BE MADE TO DRAW IN THE CORRECT COLOR

The color that is used to draw connections was originally set in the particular drawing functions themselves, i.e., DrawConnection() and DrawArrowHead() using the familiar code shown in the following.

```
// Create the pen
CPen lpen(PS_SOLID, pen_width, pen_color);
// Select the pen as the drawing obj.
// The value returned by SelectObject() is a ptr to the obj. being
replaced, i.e. an old-pen-ptr.
CPen *pOldPen = pDC->SelectObject(&lpen);
```