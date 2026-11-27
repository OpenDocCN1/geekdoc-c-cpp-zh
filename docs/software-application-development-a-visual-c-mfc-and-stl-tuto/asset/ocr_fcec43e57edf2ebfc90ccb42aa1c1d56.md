```
{
(*it_port) ->SetPortPositionAngle(0.0);
(*it_port) ->CalculatePortPosition();
(*it_port) ->SetPortArrowDirection(e_right_arrow);
// Update any connection tail end point associated with the port.
GetParentSystemModel() ->UpdateConnectionPointTail(*it_port);
// deref the iterator to get the ptr-to-CPort obj.
}
// Set flags and redraw the doc.
pDoc->SetModifiedFlag(TRUE); // set the doc. as having been modified
// to prompt user to save
pDoc->UpdateAllViews(NULL); // indicate that sys. should redraw.
}
```

Now the ResetInputPorts() and ResetOutputPorts() methods need to be called from within the CDivideBlock::BlockDlgWndParameterInput() function: hence amend the latter as shown in bold in the following.

```
void CDivideBlock::BlockDlgWndParameterInput()
{
int n_inputs = 0; // number of input ports
String sMsg; // string to be displayed
CString sMsgTemp; // temp string msg.
UINT nType = MB_OK; // style of msg. box
UINT nIDHelp = 0; // help context ID for the msg.
//
// Create a dialog object. of class CDivideBlockDialog : public
CDialog
CDivideBlockDialog odlg;
//
// Set the dialog class vars using the block class vars
odlg.m_iMultType = m_iMultType;
odlg.m_nInDivideInputs = m_nInDivideInputs;
odlg.m_iNMultiplyInputs = m_iNMultiplyInputs;
//
// While less than two input ports get user input
while(n_inputs < 2)
{
// Return val of DoModal() fn of ancestor class CDialog is
// checked to determine which btn was clicked.
if(odlg.DoModal() == IDOK)
{
// Assign CDivideBlockDialog variable values to CDivideBlock
// variable values.
m_iNDivideInputs = odlg.m_iNDivideInputs;
m_iNMultiplyInputs = odlg.m_iNMultiplyInputs;
m_iMultType = odlg.m_iMultType;
//
// Print msg with variable value.
//sMsg.Format("\n CDivideBlock::BlockDlgWndParameterInput(),
m_iMultType = %d\n, m_iMultType);
// /AfxMessageBox(sMsg, nType, nIDHelp);
}
// Check input for correctness and warn user if appropr.
n_inputs = m_iNDivideInputs + m_iNMultiplyInputs;
if(n_inputs < 2)
```