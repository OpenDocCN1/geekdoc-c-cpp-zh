

- 5. 添加 CSystemModel::SignalPropagationDirect() 函数。
- 6. 添加 CSystemModel::DetermineNTimeSteps() 函数。
- 7. 添加 CSystemModel::ResetSignalData() 函数。
- 8. 添加 CSystemModel::SignalPropagationSystemOfEquations() 占位符函数。
- 9. 添加虚函数 CBlock::OperateOnData()。

## 19.7.1.1 向 CDiagramEngDoc::OnSimStart() 函数添加代码

CDiagramEngDoc::OnSimStart() 函数仅向用户显示一条消息。如下所示扩展该函数，以调用 ValidateModel() 来确定模型有效性，并检查返回的错误标志和反馈回路数量。因此，根据标志值，可以调用相应的信号传播方法：(1) SignalPropagationDirect() 或 (2) SignalPropagationSystemOfEquations()。目前，这两个调用均被注释掉，因为 SignalPropagationDirect() 使用了函数 OperateOnData()，该函数将稍后为每个派生的 CBlock 类添加。另一个信号传播函数 SignalPropagationSystemOfEquations() 是一个待编写的占位符函数。（在将函数添加到项目后，可以取消注释信号传播函数调用。）

```
void CDiagramEngDoc::OnSimStart()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int error_flag = 0; // flag indicating whether model is in error or
    // has feedback loops
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.

    // Display a msg. box
    //sMsg.Format("\n CDiagramEngDoc::OnSimStart() \n\n");
    //AfxMessageBox(sMsg, nType, nIDhelp);

    // Validate model
    error_flag = m_SystemModel.ValidateModel();

    // Propagate signals
    if ((error_flag == 0) && (m_SystemModel.GetNFeedbackLoops() == 0))
    {
        // m_SystemModel.SignalPropagationDirect();
    }
    else if ((error_flag == 0) && (m_SystemModel.GetNFeedbackLoops() > 0))
    {
        // m_SystemModel.SignalPropagationSystemOfEquations();
    }
    else
    {
        sMsgTemp.Format("\n CDiagramEngDoc::OnSimStart() \n\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format(" Model is in error and simulation cannot
        start. \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format(" Please resolve model errors, before rebuilding/
        restarting. \n");
    }

    sMsg += sMsgTemp;
}
AfxMessageBox(sMsg, nType, nIDHelp);
}
// DiagramEng (end)
}
```

## 19.7.1.2 修改 CSystemModel::ValidateModel() 函数

ValidateModel() 函数调用 ValidateModelBlocks()、ValidateModelBlockPorts()、ValidateModelConnections()，最后调用 DetermineModelFeedBackLoops()。但是，在此阶段，会显示诊断警告，并以红色闪烁错误，但不返回错误标志：

- 1. 将 "SystemModel.h" 头文件中的原型更改为 int CSystemModel::ValidateModel(void)。
- 2. 如下所示修改 CSystemModel::ValidateModel() 函数，以返回错误标志：

```
int CSystemModel::ValidateModel()
{
int i;
int error1 = 0; // error in model blocks: (0) no error, (1) error
int error2 = 0; // error in model ports: (0) no error, (1) error
int error3 = 0; // error in model connections: (0) no error, (1) error
int error_flag = 0; // error flag returned if there are any build errors
...
if((error1 == 1) || (error2 == 1) || (error3 == 1))
{
error_flag = 1;
...
}
...
return error_flag;
}
```

## 19.7.1.3 修改 CDiagramEngDoc::OnModelBuild() 函数

OnModelBuild() 函数当前调用 ValidateModel()。但是，由于 ValidateModel() 现在返回一个整数错误标志值，指示存在模型错误，请如下所示修改 OnModelBuild() 函数以接受此返回值。

```
void CDiagramEngDoc::OnModelBuild()
{
// TODO: Add your command handler code here
// DiagramEng (start)
int error_flag = 0; // error flag for model validation
CString sMsg; // string to be displayed
UINT nType = MB_OK; // style of msg. box
UINT nIDHelp = 0; // help context ID for the msg.
// Validate Model
error_flag = m_SystemModel.ValidateModel();

// Display a msg. box
//sMsg.Format("\n CDiagramEngDoc::OnModelBuild() \n error_flag =
%d \n\n", error_flag);
//AfxMessageBox(sMsg, nType, nIDHelp);
// DiagramEng (end)
}
```

## 19.7.1.4 添加 CSystemModel::GetNFeedbackLoops() 函数

CDiagramEngDoc::OnSimStart() 函数根据 if-else 语句的条件调用相应的信号传播函数：一个条件涉及 "error_flag" 值，另一个条件涉及模型中的反馈回路数量。因此，向 CSystemModel 类添加一个新的公共常量成员函数，原型为 int CSystemModel::GetNFeedbackLoops(void) const，并按所示进行编辑。

```
int CSystemModel::GetNFeedbackLoops() const
{
    // Return the number of source-to-loop tours in the model
    return m_INSourceLoopTours;
}
```

## 19.7.1.5 添加 CSystemModel::SignalPropagationDirect() 函数

如果没有错误或反馈回路，CDiagramEngDoc::OnSimStart() 函数会调用 CSystemModel::SignalPropagationDirect() 函数。这是一个以连接-信号为中心的函数，即连接所连接的块会调用其 OperateOnData() 函数（尚待添加），在存在输入信号时对输入信号数据进行操作，并生成要沿连接传递给下一个块的输出信号数据。在此阶段，Win32 控制台应用程序 ControlEng 中的 ComputeModelSignals() 占位符函数现已被 SignalPropagationDirect() 函数取代。因此，向 CSystemModel 类添加一个新的公共成员函数，原型为：void CSystemModel::SignalPropagationDirect(void)。按所示编辑代码，以遍历仿真的所有时间步和连接列表，并调用块的 OperateOnData() 函数。

```
void CSystemModel::SignalPropagationDirect()
{
    int nTimeSteps; // total no. of time steps for
    numerical integration
    int out_blk_state = 0; // flag denoting output-block
    operation state
    int std_blk_state = 0; // flag denoting standard-block
    operation state
    int t_cnt; // time counter
    clock_t tv1; // init time for execution time calc.
    clock_t tv2; // final time for execution time calc.
    double delta_t = m_dTimeStepSize; // time step size of system model
    simulation
    double t; // i-th time point t_i = t
    double t_execution; // execution time
    double t_init = m_dTimeStart; // time init of system model
    simulation
    CPort *ref_from_port = NULL; // output port from which connection
    emanates
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp msg.
    UINT nType = MB_OK; // style of msg_box
    UINT nIDhelp = 0; // help context ID for the msg.
    list<CBlock*>::iterator it_blk; // iterator for list
    of CBlock ptrs.
    list<CConnection*>::iterator it_con; // iterator for list of
    CConnection ptrs.
    // Get the actual connection list by reference
    list<CConnection*> &con_list = GetConnectionList();
    // get the connection list
    // Set REF-FROM-PORTS OF CONNECTIONS THAT EMANATE FROM BEND POINTS.
    // These ref-from-ports are then RESET to NULL at the end of the fn
    (since they don't actually emanate from a PORT).
    SetRefFromPortOfConnectionFromBendPoint();
    // Get a copy of the connection list
    list<CConnection*> con_list_copy = GetConnectionList();
    // get a copy of the connection list (NOT BY REFERENCE)
    // -- MAIN ITERATION TIME LOOP
    n_TimeSteps = DetermineNTimeSteps(); // no. of time steps
    // -- EXECUTION TIME START
    tv1 = clock();
    // -- Loop for n_TimeSteps + 1, from t_0 = 0, UP TO AND INCLUDING the
    last time point t_n
    for(t_cnt = 0; t_cnt <= n_TimeSteps; t_cnt++)
    {
    t = t_init + t_cnt*delta_t; // t cnt, i.e. i-th time point t_i,
    or simply t.
    sMsg.Format("");
    sMsgTemp.Format("\n SignalPropagationDirect(), t_cnt = %d, t = %f", t_cnt, t);
    sMsg += sMsgTemp;
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDhelp); // msg. box
    // -- ITERATE OVER CONNECTION LIST TO DETERMINE CONNECTION'S
    SIGNAL DATA
    while(con_list_copy.size() > 0)
    {
    for(it_con = con_list_copy.begin(); it_con != con_list_copy.end(); it_con++)
    {
    // Get port and then block
    ref_from_port = (*it_con)->GetRefFromPort();
    // output port of this connection
    CBlock &ref_to_block = ref_from_port->GetRefToBlock();
    // block of this (output) port
    // Perform block operation
    std_blk_state = ref_to_block.OperateOnData(t_cnt, t, delta_t); // Overriding fn in CBlock derived classes
    // -- CHECK OPERATION
    if(std_blk_state == -1) // OPERATIONAL ERROR: ABORT SIGNAL PROPAGATION
    {
    sMsg.Format("");
    }
    }
    }
    }
}
```

