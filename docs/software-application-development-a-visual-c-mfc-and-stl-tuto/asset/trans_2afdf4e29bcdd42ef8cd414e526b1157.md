

```
m_nColsInitSignal = 0;
// NOTE: m_strInitSignal is not set to empty, since its value is used to setup the new matrix m_dInitSignal
}
```

```
// GET OUTPUT SIGNAL
// Iterate over output ports
for(it_port = vector_of_output_ports.begin(); it_port != vector_of_output_ports.end(); it_port++)
{
    // Iterate over list of connections
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // If connection attached to output port: either directly or
        // INDIRECTLY through a bend point
        if((*it_con)->GetRefFromPort() == (*it_port))
        {
            // GET the ptr-to-CSignal OBJECT OF THE OUTPUT
            // CONNECTION.
            // NOTE: there could be more than one CConnection object
            // with its CSignal data connected
            // to the current block's output port. But here the first
            // CSignal object is retrieved,
            // since all CSignal data on CConnection objects
            // associated with the current output port
            // will have identical data. Below, an update of all
            // CConnection objects whose reference-from
            // port is the current output port will have their
            // CSignal data updated individually.
            signal = (*it_con)->GetSignal();
            break;
        }
    }
}
```

```
// Create a dlg obj. of class COutputSignalDialog : public CDialog
COutputSignalDialog odlg;
// Set the COutputSignalDialog var using the CDivideBlock var
odlg.m_strOutputSignal = m_strInitSignal;
// WHILE NOT CORRECT INPUT
while(input == 0)
{
    // DISPLAY DIALOG TO USER USING DoModal() FN
    // Return val of DoModal() fn of ancestor class CDialog is
    // checked to determine which btn was clicked.
    if(odlg.DoModal() == IDOK)
    {
        // Assign COutputSignalDialog variable values to CDivideBlock
        // variable values.
        m_strInitSignal = odlg.m_strOutputSignal;

        // Convert the input string into a double matrix and assign
        // it below.
        m_dInitSignal = ConvertStringToDouble(m_strInitSignal, m_nRowsInitSignal, m_nColsInitSignal);
        //PrintMatrix(matrix, nrows, ncols);
    }
    if(odlg.m_strOutputSignal == "") // Intentional setting of a NULL signal using an empty string
    {
        signal->ResetSignalData();
        m_nRowsInitSignal = 0;
        m_nColsInitSignal = 0;
        // m_dInitSignal will already be NULL as returned from ConvertStringToDouble() if string is empty.
        input = 1;
    }
    else if(m_dInitSignal == NULL) // Unintentional setting of a NULL signal and hence re-enter string
    {
        sMsgTemp.Format("\n WARNING!: Incorrect signal input. \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n Please enter consistent numerical data. \n");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDHelp);
        sMsg.Format(""); // reset the msg since within a while loop
        input = 0;
    }
    else // Non-NULL input
    {
        // UPDATE ALL CONNECTION OBJECTS WHOSE REFERENCE-FROM PORT IS THAT OF THE CURRENT BLOCK'S OUTPUT PORT
        valid = WriteDataToOutputSignal(m_dInitSignal, m_nRowsInitSignal, m_nColsInitSignal);
        // Matrix is non-NULL implying valid user input.
        input = 1;
    }
}// end if-else
// Set the doc as having been modified to prompt to save.
pDoc->SetModifiedFlag(TRUE);
}
else // IDCANCEL is the only other return value from DoModal().
{
    // Cancel signal data setting operation: no action to be
    // taken (at present).
    input = 1;
}
```

```
// -- RESET ALL REF-FROM-PORTS OF CONNECTIONS EMANATING FROM BEND PORTS BACK TO NULL
// Before AssignBlockOutputSignal() was called the ref-from-ports of connections emanating from bend points
// were NULL. Now they need to be reset to NULL, to leave the program state as it was previously.
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
    if((*it_con)->GetRefFromPoint() != NULL) // if connection attached to a BEND POINT
    {
        (*it_con)->SetRefFromPort(NULL); // set ref-from-port to NULL (since not attached to a block)
    }
}

// MEMORY DELETE
// m_dInitSignal is deleted upon entry into this fn and then in the CDivideBlock destructor.
```

CDivideBlock 和 CBlock 版本的 AssignBlockOutputSignal() 之间的差异此前已以粗体显示。主要特点是，CSignal 对象不用于检索或设置输出信号字符串，而是直接使用 CDivideBlock 成员变量 "m_strInitSignal"。此外，在进入函数时会执行 "m_dInitSignal" 的内存删除，然后从文件输入或通过对话框窗口获得的字符串 "m_strInitSignal" 将从字符串转换为双精度矩阵 "m_dInitSignal"。

## 25.6.4 修改 CDivideBlock 类序列化函数

WriteBlockDataToFile() 和 ReadBlockDataFromFile() 序列化函数需要修改，以分别将新的初始信号成员数据写入文件和从文件读取。如下所示以粗体增强 WriteBlockDataToFile() 函数，以将维度 "m_iNrowsInitSignal" 和 "m_iNcolsInitSignal" 以及数据矩阵 "m_dInitSignal" 写入文件。

```
void CDivideBlock::WriteBlockDataToFile(ofstream &fout)
{
    int i;
    int j;

    //AfxMessageBox("\n CDivideBlock::WriteBlockDataToFile()\n",
    //              MB_OK, 0);

    // Write CBlock member data to file
    CBlock::WriteBlockDataToFile(fout);

    // Write CDivideBlock member data to file.
    fout << m_iNDivideInputs << endl;
    fout << m_iMultiplyInputs << endl;
    fout << m_iMultType << endl;

    // Write CDivideBlock initial signal data to file (only numerical not
    // CString)
    fout << m_iNrowsInitSignal << endl;
    fout << m_iNcolsInitSignal << endl;
    for(i=0; i<m_iNrowsInitSignal; i++)
    {
        for(j=0; j<m_iNcolsInitSignal; j++)
        {
            fout << m_dInitSignal[i][j] << " ";
        }
        fout << endl;
    }
}
```

如下所示以粗体增强 ReadBlockDataFromFile() 函数，以读取数据矩阵的维度、分配新内存、读取数据，然后将双精度数据转换为字符串变量 "m_strInitSignal"，用于基于 COutputSignalDialog 的对话框窗口输入目的。

```
void CDivideBlock::ReadBlockDataFromFile(ifstream &fin)
{
    int i;
    int j;
    //AfxMessageBox("\n CDivideBlock::ReadBlockDataFromFile() \n",
    MB_OK, 0);
    // Read CBlock member data from file
    CBlock::ReadBlockDataFromFile(fin);
    // Read CDivideBlock member data to file.
    fin >> m_iNDivideInputs;
    fin >> m_iMultiplyInputs;
    fin >> m_iMultType;
    // Read CDivideBlock initial signal data from file (only numerical
    // not CString)
    fin >> m_iNrowsInitSignal;
    fin >> m_iNcolsInitSignal;
    // MEMORY NEW - Allocate memory to hold data being read in from a
    // file
    m_dInitSignal = new double *[m_iNrowsInitSignal];
    for(i=0; i<m_iNrowsInitSignal; i++)
    {
        m_dInitSignal[i] = new double[m_iNcolsInitSignal]; // allocate an array of doubles, return & to matrix[i]
    }
    // Read in the signal matrix
    for(i=0; i<m_iNrowsInitSignal; i++)
    {
        for(j=0; j<m_iNcolsInitSignal; j++)
            fin >> m_dInitSignal[i][j];
    }
    // Assign the member string using the double data
    ConvertDoubleMatrixToString(m_strInitSignal, m_dInitSignal, m_iNrowsInitSignal, m_iNcolsInitSignal);
}
```

## 25.6.5 修改 PreliminarySignalPropagation() 函数

PreliminarySignalPropagation() 函数目前检查 Divide 块是否为反馈循环中的循环重复节点，如果是，则提示用户通过 COutputSignalDialog 对话框窗口输入初始输出信号。现在 CDivideBlock 数据可以直接从文件读取，任何有效的初始信号数据都可以使用 CBlock 类的 WriteDataToOutputSignal() 直接写入输出连接的 CSignal 对象，而无需使用对话框窗口。需要向 CDivideBlock 类添加一个访问器方法，然后修改 PreliminarySignalPropagation() 函数。

- 1. 向 CDivideBlock 类添加一个公共成员函数，原型为 double **GetInitialSignalMatrix(int &nrows, int &ncols)**。
- 2. 如所示编辑函数，以分配初始信号矩阵 ("m_dInitSignal") 的维度并返回其基地址：

```
double ** CDivideBlock::GetInitialSignalMatrix(int &nrows, int &ncols)
{
    // Assign the member variables
    nrows = m_iNrowsInitSignal;
    ncols = m_iNcolsInitSignal;

    // Return the signal matrix, regardless of whether it is NULL or not.
    return m_dInitSignal;
}
```

现在需要按如下所示以粗体修改 PreliminarySignalPropagation() 函数：首先，检索 CDivideBlock 的 "m_dInitSignal" 矩阵及其维度，然后，使用 WriteDataToOutputSignal() 将此信号直接写入输出连接的 CSignal 成员。

```
int CSystemModel::PreliminarySignalPropagation()
{
    int i;
    int j;
    int ncols;    // ncols of matrix
    int nrows;    // nrows of matrix
    ...
    double **matrix = NULL;    // matrix returned from GetInitialSignalMatrix()
    ...
    // ITERATE THROUGH ALL SOURCE-TO-OUTPUT-BLOCK TOURS
    tour_type = 0;
    for(i=0; i<m_iNSourceOutputTours; i++)
    {
    ...
    // ITERATE THROUGH THE LIST A NUMBER OF TIMES = size - 1.
    for(j = 1; j < tour_blk.list.size(); j++)
    {
    ...
    if(!valid) // if there does not exist output signal data
    {
    if((*it_blk)->GetBlockName() == "sum-block") // skip sum blocks but transfer signals directly
    {
    ...
    else if((*it_blk)->GetBlockName() == "divide_block") // skip divide blocks since output signal data already provided by user
    {
    // CHECK IF THERE IS AN INITIAL SIGNAL AVAIL IN THE CDivideBlock CLASS AND WRITE IT DIRECTLY
```

