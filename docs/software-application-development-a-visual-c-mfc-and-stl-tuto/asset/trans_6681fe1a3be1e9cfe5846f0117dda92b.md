

{
fout.open(strFilePath, ios::out); // open file in output mode
}
else if(btnSel == IDNO)
{
sMsg.Format("");
sMsg.Format("\n Aborting writing model data to file. \n");
nType = MB_OK | MB_ICONSTOP;
//AfxMessageBox(sMsg, nType, nIDhelp);
fout.close();
fout.clear();
return;
}
fout.close();

// CHECK IF FILE OPEN
if(!fout) // if(!false) then execute
{
sMsg.Format("");
sMsgTemp.Format("\n COutputBlockDialog::OnOutputBlkDlgBtnSaveData()\n");
sMsg += sMsgTemp;
sMsgTemp.Format("\n Unable to open file: %s\n", strFilePath);
sMsg += sMsgTemp;
sMsgTemp.Format("Aborting file I/O.\n");
sMsg += sMsgTemp;
nType = MB_OK | MB_ICONSTOP;
AfxMessageBox(sMsg, nType, nIDhelp);
// Close the outfile stream and clear fail flag
fout.close();
fout.clear(); // clears fail flag setting from previous file io.
return;
}

// CALL THE COutputBlock FN TO WRITE THE NUMERICAL DATA TO A FILE
m_pOutputBlk->WriteNumericalOutputDataToFile(fout);

// Close the outfile stream and clear fail flag
fout.close();
fout.clear(); // clears fail flag setting from previous file io.
// DiagramEng (end)
}

OnOutputBlkDlgBtnSaveData() 方法类似于 CDiagramEngDoc 类中 OnFileSaveAs() 和 WriteDiagramEngDataToFile() 方法的结合。开发者会注意到，会调用 WriteNumericalOutputDataToFile()，通过 COutputBlock 类的类似引用的指向 CBlock 的变量 "m_pOutputBlk"，将输出文件流对象 "fout" 作为参数传递，以将数值数据写入输出文件。

因此，向 COutputBlock 类添加一个公共成员函数，原型为 void COutputBlock::WriteNumericalOutputDataToFile(ofstream &fout)。按所示编辑该函数，以遍历数据矩阵 'm_dOutputMatrix' 并按列将数据打印到文件中。

```
void COutputBlock::WriteNumericalOutputDataToFile(ofstream &fout)
{
int j;
// column no.
int col;
// no. of data points per signal
int n_data_pts;
// no. of signals per row of
int n_signals_per_row;
// m_dOutputMatrix
int n_TimeSteps;
// no. of simulation time steps
int sig;
// signal no.
int t_cnt;
// time-based counter
double delta_t;
// time step size of simulation
double t;
// time
double t_init;
// initial simulation time
double t_final;
// final simulation time
double t_init;
// initial simulation time
CString sMsg;
// main msg string
CString sMsgTemp;
// temp msg string
UINT nType = MB_OK;
// style of msg. box
UINT nIDHelp = 0;
// help context ID for the msg.
//sMsg.Format( "\n COutputBlock::WriteNumericalOutputDataToFile()\n" );
//AfxMessageBox(sMsg, nType, nIDHelp);
// GET TIME DATA
GetParentSystemModel()->GetTimeParameters(t_init, t_final, delta_t);
// passing time parameters by reference
n_TimeSteps = GetParentSystemModel()->DetermineNTimeSteps();
n_data_pts = n_TimeSteps + 1;
// NUMBER OF INDEP CURVES PER ROW OF DATA
// e.g. F(t) = [ f1(t0), f2(t0) , [f1(t1), f2(t1)] , ... , [f1(tn),
f2(tn)] , n_signals_per_row = 2;
// f1(t0) and f2(t0)
n_signals_per_row = m_nIncols/n_data_pts;
// FOR EACH DATA/TIME POINT OF A SIGNAL
for(t_cnt=0; t_cnt<n_data_pts; t_cnt++)
{
t = t_init + t_cnt*delta_t; // time value is a multiple of
the time step size
fout << t << " *"; // first column of output is
time
// FOR EACH ROW OF m_dOutputMatrix EQUIVALENTLY EACH ROW OF THE
SUBMATRIX WITHIN m_dOutputMatrix
for(j=0; j<n_nRows; j++)
{
// FOR EACH SIGNAL ON A ROW
for(sig=0; sig<n_signals_per_row; sig++) // for one or more
signals per row
{
col = sig + t_cnt*n_signals_per_row; // column no. of
m_dOutputMatrix extracting correct signal's data
fout << m_dOutputMatrix[j][col] << "\t"; // all signals
printed out on one row for current time point
//sMsg.Format("\n\t cnt = %d, j = %d, sig = %d, col = %d, f = %d\n", t_cnt, j, sig, col, m_dOutputMatrix[j][col]);
//AfxMessageBox(sMsg, nType, nIDHelp);
}
}
fout << endl; // new line for each time point
}
```

考虑以下形式的数据矩阵 "m_dOutputMatrix"：

| M = | [ [f1(t_o) f2(t_o)] [f1(t_o) f2(t_o)] ... [f1(t_n) f2(t_n)] ] |
| --- | --- |
| | [ [f1(t_o) f2(t_o)] [f1(t_o) f2(t_o)] ... [f1(t_n) f2(t_n)] ] |

其中，f_s(t)，s ∈ {1, ..., 4}（此处为简化起见使用了四个信号），是每个时间点 t ∈ {t_o, t_1, ..., t_n} 上记录的各个信号，分别对应初始和最终仿真时间点 t_o 和 t_n。

WriteNumericalOutputDataToFile() 函数首先确定基于时间的数据 t_o、t_1、...、时间步长 δt；以及数据点的数量，即数据矩阵 M 中子矩阵的数量。

然后，对于每个时间点 t_i（由 "t_cnt" 表示），矩阵的行数（"m_nRows"）和每行信号数（"n_signals_per_row"）都会被遍历，并提取位于列 "col" 的特定信号值并写入文件。

这种嵌套迭代的效果是写入一个数据文件，其中输出文件的每一行数据都对应特定时间点 t_i 的所有信号输出，因此形式如下：

```
t_o, f_1(t_o), f_2(t_o), f_3(t_o), f_4(t_o)
t_1, f_1(t_1), f_2(t_1), f_3(t_1), f_4(t_1)
:
t_n, f_1(t_n), f_2(t_n), f_3(t_n), f_4(t_n)
```

如果输出矩阵 "m_dOutputMatrix" 中没有数据，则行数和列数 "m_nRows" 和 "m_nCols" 分别为零，并且只有与系统模型仿真参数对应的时间点会以默认名称 "output_data.txt" 写入输出文件。

## 25.8 总结

序列化过程涉及使用输出（ofstream）和输入（ifstream）文件流对象分别向文件写入和读取数据，由文件流头文件 "fstream.h" 支持。

最初，修订了 DiagramEng 项目的数据结构，以确定要写入和从文件读取的成员数据。

涉及的类包括 CSystemModel、CBlock、CBlockShape、CPort、CConnection 以及基于 CBlock 的派生类。

CSignal 成员数据未被序列化，因为它们是在仿真过程中动态确定的。

向 CDiagramEngApp 和 CDiagramEngDoc 类添加了用于主框架和子框架窗口的事件处理函数，以启动序列化过程。

添加到 CDiagramEngDoc 的函数包括 OnFileOpen()、OnFileSaveAs()、OnFileSave() 和 OnFileClose()。

添加到 CDiagramEngApp 的函数包括 OnFileOpen()、OnFileRecentFileOpen()、OnWndCloseAllDocs()、SaveAllDocuments() 和 OnAppExit()。

OnFileSave() 和 OnFileSaveAs() 函数调用 CDiagramEngDoc::WriteDiagramEngDataToFile() 方法，该方法又调用 CSystemModel::WriteSystemModelDataToFile() 方法，后者遍历块和连接列表，分别调用 WriteBlockDataToFile() 和 WriteConnectionDataToFile()。

CBlock::WriteBlockDataToFile() 函数调用 CBlockShape::WriteBlockShapeDataToFile() 和 CPort::WritePortDataToFile()：所有基于块的派生类在将自身数据写入文件之前都会先调用基类 CBlock 的数据写入方法。

为一个简单的一阶线性微分方程系统模型提供了示例数据文件。

从文件读取数据是写入文件的逆操作，由 OnFileOpen() 函数启动，该函数调用 CDiagramEngDoc::ReadDiagramEngDataFromFile()，随后调用 CSystemModel::ReadSystemModelDataFromFile()，其中条件语句会筛选输入文件以确定要构建的适当对象，并用文件数据对其进行初始化。

其他数据读取函数包括 CConnection::ReadConnectionDataFromFile()、CBlock::ReadBlockDataFromFile()、CBlockShape::ReadBlockShapeDataFromFile()、CPort::ReadPortDataFromFile() 以及基于 CBlock 的派生类的文件读取函数。

随后，通过向 CDivideBlock 类引入成员变量、修改类构造函数和析构函数、添加覆盖的 AssignBlockOutputSignal() 函数、更改 CDivideBlock 序列化函数以及修改 CSystemModel 类的 PreliminarySignalPropagation() 方法，对构成反馈回路中循环重复节点的 Divide 块的初始输出信号进行了序列化。

最后，通过向输出块对话框资源添加一个新的“保存数据”按钮——及其关联的按钮事件处理函数 OnOutputBlkDlgBtnSaveData()——以及 COutputBlock::WriteNumericalOutputDataToFile() 成员方法，将类似数值结果的数据写入功能扩展到了 COutputBlock 类，以便将数值数据写入用户指定的输出文件。

## 参考文献

- 1. Chapman, D. SAMS Teach Yourself Visual C++ 6 in 21 Days, Sams Publishing, Indianapolis, IN, 1998.
- 2. Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.
- 3. Microsoft Support, How to add command handlers for MRO menu items in MFC applications, Microsoft Corporation, 2009. http://support.microsoft.com/kb/243751
- 4. Kelley, A. and Pohl, I., A Book On C: Programming in C, 2nd edn., Benjamin Cummings, Redwood City, CA, 1990.
- 5. IEEE Standard for Floating-Point Arithmetic (IEEE 754-2008), IEEE, 2008.
- 6. Salas, S. L. and Hille, E., Calculus: One and Several Variables (Complex Variables, Differential Equations Supplement), 6th edn., John Wiley & Sons, New York, 1990.

