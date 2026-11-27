
CIntegratorBlock::ResetBlockData(void)，并按以下所示对其进行编辑，以释放内存并重置成员变量。

```
void CIntegratorBlock::ResetBlockData(void)
{
    int i;

    // Reinitialize member vars
    m_nCallsPerTimeCnt = 0;    // no. of times the fn is called per t_cnt (time point)
    m_i_t_cnt_ref = 0;    // ref time cnt

    // MEMORY DELETE
    if (m_dMatrixOut != NULL)
    {
        for (i=0; i<m_nRowsOut; i++)
        {
            delete [] m_dMatrixOut[i];    // delete the row arrays
        }
        delete [] m_dMatrixOut;    // delete the array
        // (column vector) holding the row arrays
        m_dMatrixOut = NULL;
    }

    if (m_y_at_t_minus_h != NULL)
    {
        delete [] m_y_at_t_minus_h;    // delete member var array
        // f(t-h) holding all signal's f (t-h) values
        m_y_at_t_minus_h = NULL;
    }
    if (m_y_dot_at_t_minus_h != NULL)
    {
        delete [] m_y_dot_at_t_minus_h;    // delete member var array
        // f(t-2h) holding all signal's f (t-2h) values
        m_y_dot_at_t_minus_h = NULL;
    }
}
```

CIntegratorBlock::ResetBlockData() 函数可以以与 CDerivativeBlock 所示类似的方式，从 CIntegratorBlock::~CIntegratorBlock() 析构函数中调用，如下所示。此外，它还从前面所示的 CSystemModel 类的 ResetMemoryBasedBlockData() 中调用。

```
CIntegratorBlock::~CIntegratorBlock(void)
{
    // Delete the initial condition vector whose memory was allocated in
    // ConvertStringToDoubleVector()
    if (m_dICVector != NULL)
    {
        delete [] m_dICVector;
        m_dICVector = NULL;
    }

    // Reset block data
    ResetBlockData();    // reset: m_y_at_t_minus_h, m_y_dot_at_t_minus_h, m_dMatrixOut
}
```

![](img/6111abe16905abce988c6281cdf49178_616_0.png)

图 21.14 OutputBlock 对话框窗口，显示使用欧拉方法对 ẏ = f(t,y)、t ∈ T = [0, 2] s、y₀ = 0 和 h = 0.1 s 计算得到的数值状态值 y（参见表 21.1）。

### 21.7.6 运行实验

图 21.11 显示了一个涉及线性函数、积分器和输出块的简单模型。仿真的数值属性可以使用块对话框窗口进行设置：LinearFcnBlockDialog、IntegratorBlockDialog 和 NumericalSolverDialog，如下所示：ẏ = f(t,y)、t ∈ [0, 2]s、y₀ = 0 和 h = 0.1s。输出值在对话框窗口（图 21.14）中显示，并对应表 21.1 中提供的输出状态值。

## 21.8 除法块数据操作

除法块的 OperateOnData() 函数允许通过块对话框参数输入窗口指定的方式，使用逐元素或矩阵方式的乘法和除法运算对众多信号进行操作。连续的乘法或除法运算在连接到端口 pᵢ（i ∈ [1,P]）的输入信号上执行，其中 P 是端口总数，按从块顶部向下的顺序排列。图 21.15 显示了一个简单模型：两个 Constant 块连接到一个 Divide 块，然后连接到一个 Output 块；连接到上端口的 Constant 块的常量标量（c）、向量（c）或矩阵（C）值首先乘以单位，然后除以连接到下端口的 Constant 块的值（由乘法和除法符号指定）。

为了实现除法块的乘法和除法运算，需要向 CDivideBlock 类添加 OperateOnData() 函数和 DivideMultiplication() 函数，其中后者调用之前讨论的 MatrixMultiply() 函数。要添加到项目的一个新方法，名为 GaussJordanEliminationMultFullPivoting()，用于通过使用全主元的高斯-约旦消元法执行矩阵反演（除法运算），该方法可从 Press et al. [5] 中的 gaussj() 获得。以下步骤指示向项目添加必要功能的过程。

![](img/6111abe16905abce988c6281cdf49178_616_1.png)

图 21.15 两个 Constant 块连接到一个 Divide 块，该 Divide 块又连接到一个 Output 块；上 Constant 块关联的常量值除以下 Constant 块关联的常量值。

### 21.8.1 实现 OperateOnData() 函数

向 CDivideBlock 类添加一个公共虚拟成员函数，原型为：virtual int CDivideBlock::OperateOnData(int t_cnt, double t, double delta_t)。按所示编辑该函数，以调用 DivideMultiplyOperation() 函数，并在结果有效时将结果矩阵写入输出连接的 CSignal 数据成员。

```
int CDivideBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
    int i;
    int ncols; // no. of cols of temp matrix
    int nrows; // no. of rows of temp matrix
    int ncols_R; // no. of rows of Result
    int nrows_R; // no. of cols of Result
    int port_cnt = 1; // port counter
    int valid = 0; // (-1) operational error, (0) read/write error,
                   // (1) no error
    double **matrix_in = NULL; // input signal data
    double **Result = NULL; // result of operation
    double **temp_matrix = NULL; // temp matrix which is written to
                                 // output signal
    CString port_name; // port name for divide block: "**" or "//"
    list<CCConnection*>::iterator it_con; // iterator for list of
                                          // CCConnection ptrs.
    vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs.
    vector<CPort*> &vec_of_input_ports = GetVectorOfInputPorts();
    // Get connection list
    list<CCConnection*> &con_list = GetParentSystemModel()->GetConnectionList();
    // -- ITERATE OVER ALL PORTS AND CHECK INPUT SIGNAL DATA VALIDITY
    for(it_port = vec_of_input_ports.begin(); it_port != vec_of_input_ports.end(); it_port++)
    {
        for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
        {
            if((*it_con)->GetRefToPort() == *it_port) // if the input port of this connection is the current port
            {
                valid = (*it_con)->GetSignal()->GetSignalValidity();
                if(valid == 0)
                {
                    return valid;
                }
            } // end it_con
        } // end it_port
    }
    // -- INITIALIZE THE ORIGINAL TEMP MATRIX
    nrows = 1; // nrows of temp_matrix
    ncols = 1; // ncols of temp_matrix
    // MEMORY NEW
    temp_matrix = new double *[nrows]; // allocate an array of ptrs-to-double
    for(i=0; i<nrows; i++)
    {
        temp_matrix[i] = new double[ncols]; // allocate an array of doubles
    }

    temp_matrix[0][0] = 1.0;        // init 1x1 matrix to unity.

    // -- ITERATE OVER ALL PORTS AND PERFORM PAIRWISE OPERATIONS ON SIGNAL DATA
    for(it_port = vec_of_input_ports.begin(); it_port != vec_of_input_ports.end(); it_port++)
    {
        for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
        {
            if((*it_con)->GetRefToPort() == *it_port) // if the input port of this connection is the current port
            {
                // NOTE: *it_con IS PASSED INTO DivideMultiplyOperation()
                // AND IS USED TO OBTAIN matrix_in, I.E.,
                // matrix_in = (*it_con)->GetSignalData(&nrows, &ncols);

                // Get the port name, i.e. the sign of the port operation: "**" or "/".
                port_name = (*it_port)->GetPortName();

                Result = DivideMultiplyOperation(temp_matrix, nrows, ncols, *it_con, port_name, nrows_R, ncols_R, valid);

                // MEMORY DELETE
                if(temp_matrix != NULL)
                {
                    for(i=0; i<nrows; i++)
                    {
                        delete [] temp_matrix[i]; // delete the row arrays
                    }
                    delete [] temp_matrix; // delete the array (column vector) holding the row arrays
                }

                // ASSIGN RESULT TO TEMP_MATRIX (ASSIGNMENT OF A POINTER)
                temp_matrix = Result;

                // UPDATE nrows AND ncols USED IN DELETE OF temp_matrix WHICH IS ASSIGNED Result
                nrows = nrows_R;
                ncols = ncols_R;
            } // end if it_con

        } // end it_con

        if(valid != 1)
        {
            break; // Exit for it_port since DivideMultiplyOperation() is in error.
        }
        port_cnt++;
    } // end it_port

    // WRITE DATA TO OUTPUT SIGNAL (only if DivideMultiplyOperation() produces a valid result)
}
```
