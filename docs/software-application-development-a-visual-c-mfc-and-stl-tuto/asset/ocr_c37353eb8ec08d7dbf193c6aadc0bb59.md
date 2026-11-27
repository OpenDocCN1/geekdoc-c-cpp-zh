# 18 Model Validation

# 18.1 INTRODUCTION

A diagram model is a pictorial representation of a system of equations used to model a real-world system. The blocks represent source–signal generators, mathematical operations, subsystems, and computed output and are connected by connections that propagate signals, i.e., data values, from one block to the next. Mathematical operation blocks operate on input signal values, which then result in the generation of an output signal to be conveyed along the output connection to another block. In order to execute a model drawn on the palette, it first must be validated: this involves checking the model and its connectivity to allow the propagating of signals along connections linking the model blocks together.

# 18.2 VALIDATING A MODEL

Model validation involves performing checks to ensure that the model is structured properly, where any problems are highlighted to the user prior to an attempt to execute the model. The following validation actions are required:

+   1. Validation of model blocks—determines whether essential blocks have been placed on the palette to allow for proper model computation
+   2. Validation of block ports—identifies any disconnected ports that should either have connections attached or be deleted
+   3. Validation of connectivity—determines whether connection objects are connected to input and output ports or to connection bend points

To add the model validation functionality, edit the existing CDiagramEngDoc::OnModelBuild() function to call ValidateModel() upon the CSytemModel object, “m_SystemModel”, as shown in the following:

```
```cpp
void CDiagramEngDoc::OnModelBuild()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    CString sMsg;        // string to be displayed
    UINT nType = MB_OK;  // style of msg. box
    UINT nIDHelp = 0;    // help context ID for the msg.

    // Display a msg. box
    sMsg.Format("\n CDiagramEngDoc::OnModelBuild()\n\n");
    //AfxMessageBox(sMsg, nType, nIDHelp);

    // -- MODEL VALIDATION
    m_SystemModel.ValidateModel();

    // DiagramEng (end)
}
```
```