Step 6: Now to display the object construction statements that were printed through the use of “cout” statements in the Console window of the ControlEng Win32 Console Application, AfxMessageBox() calls may be used as shown in the following code excerpt in the CSystemModel constructor.

```
// Message Box
CString sMsg; // main msg string
CString sMsgTemp; // temp msg string
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.
sMsgTemp.Format( "\n CSystemModel::CSystemModel( \n" );
sMsg += sMsgTemp;
AfxMessageBox( sMsg, nType, nIDhelp );
```

Alternatively, if a one-line statement is preferred, without the need to declare additional variables, then the following may be used instead: AfxMessageBox( "\n CSystemModel:: CSystemModel( )\n", MB_OK, 0).

Now when the code is built and run, a message box appears indicating that a CSystemModel object has been constructed, including all its contained member objects, i.e., a list of CBlock pointers and a list of CConnection pointers. CBlock contains a CBlockShape object and a vector of CPort pointers, and CConnection contains pointers to CPort and CSignal, as reflected by the class association diagram shown in Figure 3.1. Once the construction is shown to work as expected, the AfxMessageBox() calls may be commented out.

# 3.3 MODIFYING PROGRAM STRUCTURE FOR BLOCK CONSTRUCTION

The process of constructing a block and placing it into the block list involves four evolving stages: (1) preliminary changes to the existing code, (2) introduction of a new CBlock() constructor, (3) adding a constructed block to the block list, and (4) checking that all objects were constructed properly. The developer may need to be patient in implementing the changes required when working through these steps: some of the changes become redundant by the end of the process, e.g., when progressing from a CBlock() constructor that takes no arguments, to one that takes three arguments. The final code provided presents the end result, but the process of arriving at that result is still insightful and worth pursuing.

# 3.3.1 PRELIMINARY CHANGES

The preliminary changes that need to be made to the existing code involve (1) the CSystemModel class, (2) the block construction code, and (3) the CBlock class. The changes are at times somewhat laborious, but the end result is an easier-to-understand and easier-to-work-with structure.

# 3.3.1.1 Class CSystemModel

The first change to be made concerns the CSystemModel class. Comment out the block construction that already exists in the CSystemModel() constructor to leave only initialization of the following: “m_strModelName”, “_tstart”, and “_tstop” as shown in the following. This involves changing the character array, “model_name”, to the CString variable “m_strModelName”.

In addition, the GetName() member function should also be changed to a constant function with prototype, CString GetModelName(void) const, as shown in the following to return