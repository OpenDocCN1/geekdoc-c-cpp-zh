The class destructor, empty thus far in the project, should be amended as shown in bold in the following to delete any allocated memory that was used to hold the initial output signal, “m_dInitSignal”.

```
```cpp
CDivideBlock::~CDivideBlock(void)
{
    int i;

    // MEMORY DELETE
    // Delete the initial signal matrix whose memory was allocated in
    // AssignBlockOutputSignal()
    if(m_dInitSignal != NULL)
    {
        for(i=0; i<m_nRowsInitSignal; i++)
        {
            delete [ ] m_dInitSignal[i];
        }
        delete [ ] m_dInitSignal;
        m_dInitSignal = NULL;
    }
}
```
```

# 25.6.3 Add the Overriding AssignBlockOutputSignal() Function to the CDivideBlock Class

The original base CBlock class’ AssignBlockOutputSignal() method is designed to provide a general mechanism for all blocks to be able to assign an initial output signal value to their output connection object. Here the CDivideBlock class provides a specialization of this general function such that the Divide block’s initial output signal can be serialized.

+   1. Add a public virtual member function to the CDivideBlock class with the following prototype: virtual void CDivideBlock::AssignBlockOutputSignal(void).
+   2. Edit the function as shown to perform a similar general operation to the base class version, but to also add specific functionality to allow the CDivideBlock class to remember the initial output signal entered by the user through the dialog window.

```
```cpp
void CDivideBlock::AssignBlockOutputSignal()
{
    int i;

    int attached = 0;     // flag denoting the attachment of an output
                          // connection to a block output port
    int input = 0;        // input: (0) incomplete, (1) complete
    int valid;            // used to set signal validity
    CSignal *signal = NULL; // local ptr-to-signal
    CString sMsg;         // string msg. to be displayed
    CString sMsgTemp;     // temp string msg.
    UINT nType = MB_OK;   // style of msg. box
    UINT nDhelp = 0;      // help context ID for the msg.
    list<CCConnection*>::iterator it_con; // iterator for list of
                                          // connection ptrs.
    vector<CPort*>::iterator it_port;     // iterator for vector of CPort
                                          // ptrs.
    vector<CPort*> vector_of_output_ports = GetVectorOfOutputPorts();
    // vector of output ports
}
```
```