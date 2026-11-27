

{
    delete [ ] m_dSignalMatrix[i];
}
delete [ ] m_dSignalMatrix;
}

// -- RESET VARS
m_iNrows = 0;
m_iNcols = 0;
m_iValidity = 0;
m_dSignalMatrix = NULL;

return;
}

### 19.7.1.8 添加 CSystemModel::SignalPropagationSystemOfEquations() 函数

另一个信号传播函数是 SignalPropagationSystemOfEquations()，用于计算带有反馈回路的模型。目前，此函数为空，将在项目后续阶段完善。向 CSystemModel 类添加一个公共成员函数，原型为 void CSystemModel::SignalPropagationSystemOfEquations(void)，并按如下进行编辑。

```
void CSystemModel::SignalPropagationSystemOfEquations()
{
    // Material to be added later.
}
```

### 19.7.1.9 添加虚拟 CBlock::OperateOnData() 函数

为了使 SignalPropagationDirect() 能够工作，OperateOnData() 函数必须能够在引用到的 CBlock（CBlock）对象上被调用。这要求 OperateOnData() 函数是基类 CBlock 的虚函数，并且所有派生的 CBlock 类（例如 CConstantBlock、CDerivativeBlock，一直到包括 CTransferFnBlock）都提供该函数各自的重写版本。然后，基于特定的派生运行时 CBlock 类型，将调用正确的派生块的 OperateOnData() 函数。

此机制的工作方式与 CBlock 类的虚函数 DrawBlock() 类似。CSystemModel::DrawSystemModel() 函数遍历块列表，如以下代码片段所示，并在指向 CBlock 的对象上调用 DrawBlock()，从而使正确派生块的图形在原始边界块形状（椭圆、矩形或三角形）内绘制。

```
void CSystemModel::DrawSystemModel(CDC *pDC)
{
    ...
    // Iterate through the list
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        (*it_blk)->DrawBlock(pDC); // DrawBlock() called on the ptr-to-CBlock
    }
    ...
}
```

因此，向 CBlock 类添加一个虚拟成员函数，原型为：virtual int CBlock::OperateOnData(int t_cnt, double t, double delta_t)。按如下所示编辑代码，其中使用消息框显示传递到函数的基于时间的参数，目前，“valid”被设置为“1”，表示操作成功。

```
int CBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
    // This fn has been made virtual and is to be overridden by all
    // derived CBlock classes.
    int valid = 1; // (-1) operational error, (0) read/write error, (1) no error
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.
    // Print msg.
    sMsgTemp.Format( "CBlock::OperateOnData() . \\n\\n" );
    sMsg += sMsgTemp;
    sMsgTemp.Format( "t_cnt = %d, t = %lf, delta_t = %lf .\\n", t_cnt, t,
    delta_t );
    sMsg += sMsgTemp;
    AfxMessageBox( sMsg, nType, nIDHelp );
    return valid;
}
```

## 19.8 传播简单直接信号

现在，调用适当信号传播函数的初始功能已引入项目，还需要几个额外函数来测试直接信号传播方法是否确实可行。这涉及添加至少一个源块和接收块的 OperateOnData() 函数，例如用于常量块和输出块，以及这些派生函数调用的用于对信号数据执行正确操作的其他方法。然后可以构建一个简单模型，仅包含一个直接连接到一个输出块的常量块，带有一个连接对象（无反馈回路），并将信号通过单个连接直接从常量块传播到输出块，如图 19.7 所示。

![](img/6111abe16905abce988c6281cdf49178_523_0.png)

图 19.7 用于测试直接信号传播的简单模型，显示常量块直接链接到输出块。

### 19.8.1 简单信号传播的实现

要执行简单信号传播，需执行以下步骤，具体详情将在后续章节中提供。

- 1. 添加 CConstantBlock::OperateOnData() 函数。
- 2. 添加 COutputBlock::OperateOnData() 函数。
- 3. 添加 CBlock::WriteDataToOutputSignal() 函数。
- 4. 添加 CBlock::ReadDataFromSingleInputSignal() 函数。
- 5. 添加用于获取和设置信号数据及有效性的访问器方法。

### 19.8.1.1 添加 CConstantBlock::OperateOnData() 函数

可以向模型添加一个源常量块，以生成一个常量值，该值将通过输出端口沿连接它到下一个块的连接进行传播。因此，向 CConstantBlock 类添加一个公共虚拟成员函数，原型为 virtual int CConstantBlock::OperateOnData(int t_cnt, double t, double delta_t)，并按如下所示进行编辑，以简单地将数据写入其输出信号。

```cpp
int CConstantBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
    int valid = 0; // (-1) operational error, (0) read/write error,
                   // (1) no error

    // WRITE DATA TO OUTPUT SIGNAL
    valid = WriteDataToOutputSignal(m_dConstMatrix, m_iNrows, m_iNcols);

    return valid;
}
```

在此，常量块的 OperateOnData() 函数调用 WriteDataToOutputSignal()，将存储在 "m_dConstMatrix" 中的常量数据写入 CConnection 对象的 CSignal 数据 "m_dSignalMatrix"，然后沿“连接”将其传递到下一个块：如果写入操作成功，则将 "valid" 设置为 "1"；否则，将其设置为 "0"。

### 19.8.1.2 添加 COutputBlock::OperateOnData() 函数

可以向模型添加一个接收输出块，以查看由其他块生成的输出，该输出作为沿连接到其输入端口的连接传递的输入信号被读取。向 COutputBlock 类添加一个公共虚拟成员函数，原型为 virtual int COutputBlock::OperateOnData(int t_cnt, double t, double delta_t)，并按如下所示编辑该函数，以从其输入信号读取数据。

```cpp
int COutputBlock::OperateOnData(int t_cnt, double t, double delta_t)
{
    int i;

    int j;

    int ncols;        // no. of cols of input signal

    int nrows;        // no. of rows of input signal

    int n_TimeSteps;  // total no. of time steps in simulation

    int valid = 0;    // (-1) operational error, (0) read/write error, (1) no error

    double **matrix_in = NULL; // input signal

    CString sMsg;     // string to be displayed

    CString sMsgTemp; // temp msg.

    UINT nType = MB_OK; // style of msg. box

    UINT nIDHelp = 0;   // help context ID for the msg.

    // Get the no. of time steps
    n_TimeSteps = GetParentSystemModel()->DetermineNTimeSteps();

    // -- GET INPUT SIGNAL DATA
    valid = ReadDataFromSingleInputSignal(matrix_in, &nrows, &ncols);
    if (valid == 0)
    {
        return valid;     // Exit function since input invalid
    }

    // -- MEMORY NEW/DELETE
    if (t_cnt == 0)
    {
        // Delete m_dOutputMatrix if it already exists, i.e. non-NULL
        if (m_dOutputMatrix != NULL)
        {
            for (i=0; i<m_iNrows; i++)
            {
                delete [] m_dOutputMatrix[i];
            }
            delete [] m_dOutputMatrix;
        }

        // Allocate memory
        m_iNrows = nrows;
        m_iNcols = (n_TimeSteps + 1)*ncols;     // determine total no.
            // of cols for data record (t_cnt starts from 0)
        m_dOutputMatrix = new double * [m_iNrows]; // allocate an array
            // of ptrs-to-double
        for (i=0; i<m_iNrows; i++)
        {
            m_dOutputMatrix[i] = new double[m_iNcols];
        }

        // Initialize matrix values to nullity.
        for (i=0; i<m_iNrows; i++)
        {
            for (j=0; j<m_iNcols; j++)
            {
                m_dOutputMatrix[i][j] = 0.0;
            }
        }

        // -- ADD MATRIX INPUT SIGNAL DATA TO DATA RECORD
        for (i=0; i<nrows; i++)
        {
            for (j=0; j<ncols; j++)
            {
                m_dOutputMatrix[i][j + t_cnt*ncols] = matrix_in[i][j];
                // offset cols by t_cnt multiples of ncols
            }
        }

        // -- PLOT/PRINT INPUT SIGNAL AS SIMULATION OUTPUT
        sMsgTemp.Format("\n COutputBlock::OperateOnData() \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n t_cnt = %d, t = %lf\n", t_cnt, t);
        // sMsgTemp.Format("\n t_cnt = %d, t = %10.5lf\n", t_cnt, t);
    }
}

