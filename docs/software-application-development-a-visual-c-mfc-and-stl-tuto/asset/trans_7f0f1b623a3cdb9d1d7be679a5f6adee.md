

{
    delete_ports = 0;
}
// end while
}
// Simple msg.
sMsg.Format("\nC DivideBlock::ResetInputPorts(), vec_input_ports.size() = %d\n", vec_input_ports.size());
// AfxMessageBox(sMsg, nType, nIDHelp);
// Calculate the port position angles to locate the ports on the left side of the Divide block.
n_inputs = n_mult_ports + n_divide_ports;
CalculatePortPositionAngles(n_inputs);
// Set flags and redraw the doc
pDoc->SetModifiedFlag(TRUE); // set the doc. as having been modified to prompt user to save
pDoc->UpdateAllViews(NULL); // indicate that sys. should redraw.
}

在 ResetInputPorts() 函数的第一部分中，会检查是否有连接附加到现有端口；如果有，则保持连接；如果没有，则删除端口。此操作会导致块上要么没有端口，要么只有附加了连接的端口。此后，会进行计数以确定剩余乘法和除法端口的数量，分别为“cnt_mults”和“cnt_divides”。

接下来的两个部分分别涉及乘法和除法端口的添加或删除。如果当前乘法端口的数量“cnt_mults”少于用户输入的数量“m_nIMultiplyInputs”（或等价地，“n_mult_ports”），则构造 CPort 对象并将其添加到输入端口向量“vec_input_ports”中。但是，如果所需端口少于现有端口，则应断开附加到端口的连接对象，删除端口，并将计数“cnt_mults”递减，直到剩余正确数量的端口。

除法端口也采用类似的过程：如果所需数量大于现有数量，则添加更多端口；如果较少，则断开连接、删除端口，并将计数“cnt_divides”递减。

## 15.2.2 计算端口位置角度

在 ResetInputPorts() 函数的末尾，会调用 CalculatePortPositionAngles() 来自动计算用于定义端口位置（CalculatePortPosition()）的角度，这些端口以等距间距位于 Divide 块的左侧。

考虑图 15.12 所示的矩形 Divide 块，其中心处有一个局部 (x,y) 坐标系；宽度 w；高度 h；两个端口 p_i 和 p_{i+1}，它们与块的顶部和底部以及彼此之间保持等距间距 d = h/(n + 1)；端口 (p) 位置角度 θ = π - α，其中 α = tan⁻¹(2b/w)，且 b = h/2 - (i + 1)d 是端口的 y 分量，其中 i ∈ [0, n - 1] 适用于 n 个端口。

向 CDivideBlock 类添加一个公共成员函数，原型为 void CDivideBlock::CalculatePortPositionAngles(int n_inputs)，并按如下方式编辑该函数。

```
void CDivideBlock::CalculatePortPositionAngles(int n_inputs)
{
    int i = 0; // used to set the no. of distance increments (dist)
    from top of block
    double dist; // dist from the top of the block
```

![](img/6111abe16905abce988c6281cdf49178_391_0.png)

图 15.2 宽度为 w、高度为 h 的 Divide 块，显示两个端口 P1 和 P1,i，其中端口 P1 是使用端口位置角度 theta_i = -pi alpha 来定位的。

```
double b;    // dist from middle of block (local y=0) to port
             // (up is > 0, down is < 0)
double height;    // height of block
double pi = PI;   // pi rounded.
double alpha;     // angle in radians
double theta;     // angle in radians
double width;     // width of block
CString sMsg;     // string to be displayed
UINT nType = MB_OK;  // style of msg. box
UINT nIDhelp = 0;   // help context ID for the msg.
vector<CPort*> :: iterator it_port; // iterator for vector
             // of CPort ptrs.

// Init paras
height = GetBlockShape().GetBlockHeight();
width = GetBlockShape().GetBlockWidth();
dist = height/(n_inputs + 1);

// Simple msg.
// sMsg.Format("\n CDivideBlock::CalculatePortPositionAngles(),
// height = %lf, dist = %lf\n", height, width, dist);
// AfxMessageBox(sMsg, nType, nIDhelp);

// Get vec of input ports
vector<CPort*> &vec_input_ports = GetVectorOfInputPorts();
// vector of input ports

// Loop through the vector and set the port position angle
for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.end(); it_port++)
{
    b = height/2 - (i+1)*dist;  // b = top of block - a multiple of
                                // dist
    alpha = atan(2.0*b/width);  // tan(theta) = b/(w/2) = opp./adj.
    theta = pi - alpha;         // theta w.r.t. block coord. sys.
    theta = theta*180.0/pi;     // convert from radians into degrees
    (*it_port)->SetPortPositionAngle(theta); // set the port position angle
    (*it_port)->CalculatePortPosition(); // calculate port posn based on prev. angle.
    GetParentSystemModel()->UpdateConnectionPointHead(*it_port);
    // deref the iterator to get the ptr-to-CPort obj.
    i++; // incr the multiplier of the no. of dists
}
```

开发者会注意到，在 `CalculatePortPositionAngles()` 函数的 *for* 循环中，索引 *i* 用于乘以端口间距 *d*，以正确设置垂直位移 *b*，然后用 *b* 来确定 \(\alpha\)，进而确定端口 \(p_i\) 的端口位置角度 \(\theta\)。

## 15.2.3 重置输出端口

还应添加一个函数来重置输出端口属性，即位置角度、位置和端口箭头方向。目前没有机制更改输出端口的数量；每个块只有一个端口，因此输出端口向量的大小等于 1。此单个端口的端口位置角度应设置为 \(0^\circ\)（SetPortPositionAngle(0.0)），以便将其定位（CalculatePortPosition()）在块的右侧。此外，应在 ResetOutputPorts() 函数中放置一个消息框警告，以便在端口数量超过一时警告开发者。因此，向 CDivideBlock 类添加一个公共成员函数，原型为 `void CDivideBlock::ResetOutputPorts(void)`，并按如下方式编辑该函数。

```
void CDivideBlock::ResetOutputPorts()
{
    int size;
    CString sMsg;
    UINT nType = MB_OK;
    UINT nIDHelp = 0;
    vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs.
    // Get the system model
    CDiagramEngDoc *pDoc = GetDocumentGlobalFn(); // get a ptr to the doc.
    // Get vec of output ports
    vector<CPort*> *vec_output_ports = GetVectorOfOutputPorts();
    // vector of input ports
    size = vec_output_ports->size();
    // Msg. box
    //sMsg.Format("\n CDivideBlock::ResetOutputPorts() : size = %d\n", size);
    //AfxMessageBox(sMsg, nType, nIDHelp);
    // Check size not greater than one, since only one output port per block
    if (size > 1)
    {
        sMsg.Format("\n CDivideBlock::ResetOutputPorts() : WARNING!\n size = %d \n", size);
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
    // Reset angle, posn, and arrow direc of output port(s)
    for(it_port = vec_output_ports.begin(); it_port != vec_output_ports.end(); it_port++)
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

现在需要从 CDivideBlock::BlockDlgWndParameterInput() 函数内部调用 ResetInputPorts() 和 ResetOutputPorts() 方法：因此按如下所示以粗体形式修改后者。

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

