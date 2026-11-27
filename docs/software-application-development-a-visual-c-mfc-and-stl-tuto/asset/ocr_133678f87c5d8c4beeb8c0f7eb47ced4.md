Now the aforementioned model status-related members need to be added to the CSystemModel class. Hence, add a private integer member variable, named "m_iModelStatusFlag", to the CSystemModel class to record the status of the model and initialize this variable to "0" in the CSystemModel constructor as shown in bold in the following.

```
CSystemModel::CSystemModel(void)
{
    // Init.
    m_strModelName = "system_model";
    // Time parameters
    m_dTimeStart = 0.0;
    m_dTimeStop = 1.0;
    m_dTimeStepSize = 0.1;
    m_strTimeStepType = "Fixed-step";
    // Integration parameters
    m_dATOL = 0.0001;
    m_dRTOL = 0.0001;
    m_strIntegrationMethod = "Runge-Kutta (4th Order)";
    m_strWarning = "OK";
    m_iModelStatusFlag = 0;
}
```

Now add two accessor methods to retrieve and set the value of the "m_iModelStatusFlag" member variable with the declarations and definitions shown:

+   1. int CSystemModel::GetModelStatusFlag(void) const
+   2. void CSystemModel::SetModelStatusFlag(int model_status)

```
int CSystemModel::GetModelStatusFlag() const
{
    return m_iModelStatusFlag;
}
void CSystemModel::SetModelStatusFlag(int model_status)
{
    m_iModelStatusFlag = model_status;
}
```

# 18.2.1 Validate Model Blocks

The first function called by ValidateModel() is ValidateModelBlocks() (shown in the following), which iterates through the block list to determine the number of source and sink blocks in the model; if there are none present, then a message is shown, and a Linear Function source block and Output sink block are added automatically (see Figure 18.1). The user may not want the Linear Function block but prefer a Constant or Signal Generator source block: the block provided is just an example of a source block that should be added by the user to generate a source signal.

```
int CSystemModel::ValidateModelBlocks()
{
    int error = 0;    // error in model
    int n_source = 0; // no. of model source blocks
    int n_output = 0; // no. of model output blocks
    CString blk_name; // blk name
    CString sMsg;     // string to be displayed
    CString sMsgTemp; // temp msg.
```