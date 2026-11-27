

![](img/6111abe16905abce988c6281cdf49178_398_0.png)

## 图 15.3 带有端口 $p$、位置角 $\theta = \pi/2 + i\delta$ 和弧间距 $\delta = \pi/(n - 1)$ 的求和块

求和块。考虑图 15.3，它显示了一个圆形求和块，块中心处有一个局部 $(x,y)$ 坐标系，有 $n$ 个端口 $p_i$，其中 $i \in \{0:n-1\}$（为简单起见，此处 $n = 4$），它们之间具有等距角弧间距 $\delta = \pi/(n - 1)$，以及端口 $(p)$ 位置角 $\theta = \pi/2 + i\delta$，该角度从正 x 轴开始沿逆时针方向正向测量。

现在向 CSumBlock 类添加一个公共成员函数，原型为 `void CSumBlock::CalculatePortPositionAngles(int n_inputs)`，并按如下方式编辑该函数。

```cpp
void CSumBlock::CalculatePortPositionAngles(int n_inputs)
{
    int i = 0; // used to set the no. of arc spacing increments
    double arc_spacing; // angular spacing bw. ports
    double es = 10.0; // angular epsilon
    double pi = PI; // pi rounded.
    double theta; // angle in radians
    CString sMsg; // string to be displayed
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.
    vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs.
    // Get vec of input ports
    vector<CPort*>& vec_input_ports = GetVectorOfInputPorts();
    // vector of input ports
    // -- CHECK THE NUMBER OF INPUT PORTS AND EITHER POSITION EXPLICITLY
    // OR AUTOMATICALLY
    // if no. of input ports <= 3, then place ports manually.
    if (n_inputs <= 3)
    {
        i = 1;
        for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.end(); it_port++)
        {
            if(i == 1)
            {
                (*it_port)->SetPortArrowDirection(e_right_arrow);
                // input ports point to the right
                (*it_port)->SetPortPositionAngle((i+1)*90);
            }
            else if(i == 2)
            {
                (*it_port)->SetPortArrowDirection(e_up_arrow);
                // input ports point to the right
                (*it_port)->SetPortPositionAngle((i+1)*90);
            }
            else if(i == 3)
            {
                (*it_port)->SetPortArrowDirection(e_down_arrow);
                // input ports point to the right
                (*it_port)->SetPortPositionAngle(90);
            }
            (*it_port)->CalculatePortPosition();
            GetParentSystemModel()->UpdateConnectionPointHead(*it_port);
            // deref the iterator to get the ptr-to-CPort obj.
            i++;
        } // end for
    } // end if
    // If no. of input ports > 3, then place ports automatically.
    if(n_inputs > 3)
    {
        i = 0;
        arc_spacing = 180.0/(n_inputs - 1); // angular arc spacing bw
        // ports within 180 semicircle.
        // Simple msg.
        sMsg.Format("\n CSumBlock::CalculatePortPositionAngles(), arc_spacing = %f\n", arc_spacing);
        AfxMessageBox(sMsg, nType, nIDHelp);
        for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.end(); it_port++)
        {
            // Get port position angle
            theta = 90.0 + i*arc_spacing;
            (*it_port)->SetPortPositionAngle(theta);
            (*it_port)->SetPortArrowDirection(e_right_arrow);
            // Manually set the arrow direction if close to the vertical
            if(fabs(theta - 90.0) < eps)
            {
                (*it_port)->SetPortArrowDirection(e_down_arrow);
            }
            if(fabs(theta - 270.0) < eps)
            {
                (*it_port)->SetPortArrowDirection(e_up_arrow);
            }
            // Calculate the new port position and snap any connections to port
            (*it_port)->CalculatePortPosition();
            GetParentSystemModel()->UpdateConnectionPointHead(*it_port);
            // deref the iterator to get the ptr-to-CPort obj.
            i++;
        } // end for
    } // end if
}
```

开发者会注意到在 CalculatePortPositionAngles() 函数中，当 n <= 3 时，端口被明确地放置在块的左侧、底部和顶部。然而，当 n > 3 时，索引 $i \in [0, n - 1]$ 乘以弧间距 $\delta$ 来确定端口位置角。$\theta_i = \pi/2 + i\delta$，即端口 $p_i$ 的位置角。

## 15.3.3 重置输出端口

与除法块一样，求和块也需要添加一个 ResetOutputPorts() 函数。因此，向 CSumBlock 类添加一个公共成员函数，原型为 `void CSumBlock::ResetOutputPorts()`，并按如下方式编辑它。

```cpp
void CSumBlock::ResetOutputPorts()
{
    int size;             // size of vec of output ports
    CString sMsg;         // main msg string
    UINT nType = MB_OK;   // style of msg. box
    UINT nIDHelp = 0;     // help context ID for the msg.
    vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs.
    // Get the system model
    CDiagramEngDoc *pDoc = GetDocumentGlobalFn(); // get a ptr to the doc.
    // Get vec of output ports
    vector<CPort*>& vec_output_ports = GetVectorOfOutputPorts();
    // vector of output ports
    size = vec_output_ports.size();
    // Msg. box
    //sMsg.Format("\n CSumBlock::ResetOutputPorts(): size = %d\n", size);
    //AfxMessageBox(sMsg, nType, nIDHelp);
    // Check size not greater than one, since only one output port per block
    if (size > 1)
    {
        sMsg.Format("\n CSumBlock::ResetOutputPorts(): WARNING!");
        sMsg = sMsg + "\n size = ";
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
    // Reset angle, posn, and arrow direc of output port(s)
    for(it_port = vec_output_ports.begin(); it_port != vec_output_ports.end(); it_port++)
    {
        (*it_port)->SetPortPositionAngle(0.0);
        (*it_port)->CalculatePortPosition();
        (*it_port)->SetPortArrowDirection(e_right_arrow);
        // Update any connection tail end point associated with the port.
        GetParentSystemModel()->UpdateConnectionPointHead(*it_port);
        // deref the iterator to get the ptr-to-CPort obj.
    }
    // Set flags and redraw the doc
    pDoc->SetModifiedFlag(TRUE); // set the doc. as having been modified to prompt user to save
    pDoc->UpdateAllViews(NULL); // indicate that sys. should redraw.
}
```

现在需要在 CSumBlock::BlockDlgWndParameterInput() 函数内调用 ResetInputPorts() 和 ResetOutputPorts() 方法；因此，按如下所示修改后者。

```cpp
void CSumBlock::BlockDlgWndParameterInput()
{
    int n_inputs = 0; // number of input ports
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.

    // Create a dialog object, of class CSumBlockDialog : public CDialog
    CSumBlockDialog oDlg;

    // Set the dialog class var using the block class var
    oDlg.m_nAddInputs = m_nAddInputs;
    oDlg.m_nInSubtractInputs = m_nInSubtractInputs;

    // While less than two input ports get user input
    while(n_inputs < 2)
    {
        // Return val of DoModal() fn of ancestor class CDialog is
        // checked to determine which btn was clicked.
        if(oDlg.DoModal() == IDOK)
        {
            // Assign CSumBlockDialog variable values to CSumBlock
            // variable values.
            m_nAddInputs = oDlg.m_nAddInputs;
            m_nInSubtractInputs = oDlg.m_nInSubtractInputs;

            // Print msg with variable value.
            sMsg.Format("\n CSumBlock::BlockDlgWndParameterInput(), m_nAddInputs = %d, m_nInSubtractInputs = %d\n",
                m_nAddInputs, m_nInSubtractInputs);
        } // AfxMessageBox(sMsg, nType, nIDHelp);
    }

    // Check input for correctness and warn user if appropr.
    n_inputs = m_nAddInputs + m_nInSubtractInputs;
    if(n_inputs < 2)
    {
        sMsgTemp.Format("\n CSumBlock::BlockDlgWndParameterInput()\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format(" No. of input ports = %d\n", n_inputs);
        sMsg += sMsgTemp;
        sMsgTemp.Format(" Two or more input ports are required\n");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDHelp);
        sMsg.Format(""); // reset the msg since within a while loop
    }
// Reset ports
ResetInputPorts(m_nAddInputs, m_nInSubtractInputs);
ResetOutputPorts();
}
```

![](img/6111abe16905abce988c6281cdf49178_402_0.png)

![](img/6111abe16905abce988c6281cdf49178_402_1.png)

![](img/6111abe16905abce988c6281cdf49178_402_2.png)

![](img/6111abe16905abce988c6281cdf49178_402_3.png)

## 图 15.4 Divide 和 Sum 块：(a) 附带连接的默认端口数量，(b) 保留连接的情况下增加端口数量，(c) 不保留连接顺序的情况下增加端口数量（Divide 块的零乘法端口和四个除法端口，以及 Sum 块的四个输入端口），以及 (d) 当完全从一种端口符号类型切换到另一种时，自动分离所有输入端口连接。

运行程序后，可以向 Divide 和 Sum 块添加用户定义数量的端口，并可将连接附加到其端口上，如图 15.4 所示。如果除了现有连接外还需要更多端口，则会添加它们；如果需要的端口更少，则会删除端口并自动分离连接。

当前输入乘法、除法、加法和减法端口方法中立即可见的问题是，用户不知道端口关联的符号，并且对端口位置的控制有限。此外，Divide 块左侧面或 Sum 块左半圆上的端口会自动重新排序，从上到下按顺序排列，乘法端口在除法端口之前（Divide 块），加法端口在减法端口之前（Sum 块）。这些问题将通过上下文菜单中的“设置属性”条目稍后得到解决，该条目将允许用户定义符号类型和端口位置角 \(\theta\)。

## 15.4 根据连接状态绘制端口

目前，无论连接是否附加，端口图标都表示块端口：此处添加的功能仅在连接对象未附加时绘制端口图标，但一旦建立连接，端口图标就会消失，表明连接端点（头部或尾部）已正确连接。稍后将添加一个端口符号图形，指示添加的是乘法“x”、除法“/”、加法“+”还是减法“-”输入端口。

应编辑 CBlock::DrawBlockPorts() 函数，添加一个调用以检查是否有连接对象附加到端口；如果是，则不应绘制端口。因此，编辑

