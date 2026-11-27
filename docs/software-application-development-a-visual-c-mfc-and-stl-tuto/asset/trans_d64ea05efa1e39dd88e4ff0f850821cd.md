

此外，还会调用 ConvertDoubleMatrixToString() 全局函数，使用双精度矩阵来初始化 CString 成员变量 "m_strConstValue"。

- 3. 在 "DiagramEngDoc.h" 头文件的 "Global Functions" 部分添加一个全局函数原型，形式为 int ConvertDoubleMatrixToString(CString &str, double **matrix, int nrows, int ncols)。

- 4. 按所示编辑 "DiagramEngDoc.cpp" 源文件中的函数，将双精度矩阵数据转换为等效的字符串形式。

```
int ConvertDoubleMatrixToString(CString &str, double **matrix, int nrows, int ncols)
{
    int i;
    int j;
    CString strTemp;
    //AfxMessageBox("\n ConvertDoubleMatrixToString()\n", MB_OK, 0);
    // Convert double matrix to CString form
    // Init the incoming string
    str.Format("");
    // Matrix content
    for(i=0; i<nrows; i++)
    {
        for(j=0; j<ncols; j++)
        {
            strTemp.Format("%.10f", matrix[i][j]); // convert to 10 decimal places
            str += strTemp;
        }
        // NOTE: NO '\n' CHARACTER IS PERMITTED HERE, ONLY THE "," END OF
        // LINE, DEMARCATION.
        if (i < (nrows - 1))
        {
            strTemp.Format(",");
            str += strTemp;
        }
    }
    return 0;
}
```

## 25.5.6.2 CDerivativeBlock::ReadBlockDataFromFile()

CDerivativeBlock 的构建方式与 ReadSystemModelDataFromFile() 函数中的 CConstantBlock 类似，其数据通过 ReadBlockDataFromFile() 函数从文件中读取。

- 1. 向 CDerivativeBlock 类添加一个公有虚拟成员函数，原型如下：virtual void CDerivativeBlock::ReadBlockDataFromFile(ifstream &fin)。

- 2. 按所示编辑该函数，先调用基类 CBlock 的 ReadBlockDataFromFile() 函数，然后读入所有 CDerivativeBlock 数据成员。

```
void CDerivativeBlock::ReadBlockDataFromFile(ifstream &fin)
{
    //AfxMessageBox("\n CDerivativeBlock::ReadBlockDataFromFile()\n",
    MB_OK, 0);

    // Read CBlock member data from file
    CBlock::ReadBlockDataFromFile(fin);

    // Read CDerivativeBlock member data to file.
    fin >> m_iDerivativeMethod;
}
```

## 25.5.6.3 CDivideBlock::ReadBlockDataFromFile()

CDivideBlock 对象的构建及 ReadBlockDataFromFile() 的调用方式与前面的块类似。

- 1. 向 CDivideBlock 类添加一个公有虚拟成员函数，原型如下：virtual void CDivideBlock::ReadBlockDataFromFile(ifstream &fin)。

- 2. 按所示编辑该函数，调用 CBlock 类的文件读取函数，然后读入所有 CDivideBlock 数据成员。

```
void CDivideBlock::ReadBlockDataFromFile(ifstream &fin)
{
    //AfxMessageBox("\n CDivideBlock::ReadBlockDataFromFile()\n",
    MB_OK, 0);

    // Read CBlock member data from file
    CBlock::ReadBlockDataFromFile(fin);

    // Read CDivideBlock member data from file.
    fin >> m_iNDivideInputs;
    fin >> m_iNMultiplyInputs;
    fin >> m_iMultType;
}
```

开发者可以尝试设置超过两个默认输入端口，以测试 CBlock::ReadBlockDataFromFile() 函数是否确实会根据数据文件中指定的数量添加相应数量的端口。

## 25.5.6.4 CGainBlock::ReadBlockDataFromFile()

增益块的 ReadBlockDataFromFile() 结构与 CConstantBlock 类似，因为允许用户输入来设置增益常量 "m_strGainValue"，即 "m_dGainMatrix"。

- 1. 向 CGainBlock 类添加一个公有虚拟成员函数，原型如下：virtual void CGainBlock::ReadBlockDataFromFile(ifstream &fin)。

- 2. 按所示编辑该函数，删除因块构建而存在的任何内存，调用基类 ReadBlockDataFromFile() 函数，然后读入所有 CGainBlock 数据成员，最后使用双精度数据并调用 ConvertDoubleMatrixToString() 初始化 "m_strGainValue"。

```
void CGainBlock::ReadBlockDataFromFile(ifstream &fin)
{
   int i;
   int j;

   //AfxMessageBox("\n CGainBlock::ReadBlockDataFromFile()\n", MB_OK, 0);

   // MEMORY DELETE - delete data matrix whose memory was allocated in
   // CGainBlock::CGainBlock()
   if(m_dGainMatrix != NULL)
   {
      for(i=0; i<m_iNrows; i++)
      {
         delete [] m_dGainMatrix[i];
      }
      delete [] m_dGainMatrix;
   }

   // Reset member vars.
   m_dGainMatrix = NULL;
   m_iNrows = 0;
   m_iNcols = 0;

   // Read CBlock member data from file
   CBlock::ReadBlockDataFromFile(fin);

   // Read CGainBlock member data from file.
   fin >> m_iGainType;
   fin >> m_iNrows;
   fin >> m_iNcols;

   // MEMORY NEW - allocate memory to hold data being read in from a
   // file
   m_dGainMatrix = new double *[m_iNrows];
   for(i=0; i<m_iNrows; i++)
   {
      m_dGainMatrix[i] = new double[m_iNcols]; // allocate an array of
      // doubles, return & to matrix[i] }
   }

   // Read in the gain matrix
   for(i=0; i<m_iNrows; i++)
   {
      for(j=0; j<m_iNcols; j++)
      {
         fin >> m_dGainMatrix[i][j];
      }
   }

   // Assign the member string using the double data
   ConvertDoubleMatrixToString(m_strGainValue, m_dGainMatrix, m_iNrows,
   m_iNcols);
}
```

## 25.5.6.5 CIntegratorBlock::ReadBlockDataFromFile()

CIntegratorBlock 类要读取的数据包括初始条件向量的长度 "m_iLength" 以及双精度向量本身 "m_dICVector"。CIntegratorBlock 构造函数会将默认字符串转换为双精度向量，在此过程中为其分配内存。

因此，需要先释放内存，然后读入向量大小并分配新内存，方式与 Constant 和 Gain 块所需的类似。

- 1. 向 CIntegratorBlock 类添加一个公有虚拟成员函数，原型如下：virtual void CIntegratorBlock::ReadBlockDataFromFile (ifstream &fin)。

- 2. 按所示编辑该函数，删除任何现有内存，读入向量长度，分配新内存，读入向量值，最后使用双精度数据并调用 ConvertDoubleVectorToString() 初始化 "m_strICVector"。

```
void CIntegratorBlock::ReadBlockDataFromFile(ifstream &fin)
{
    int i;

    //AfxMessageBox("\n CIntegratorBlock::ReadBlockDataFromFile()\n",
    MB_OK, 0);

    // MEMORY DELETE
    if (m_dICVector != NULL)
    {
        delete [] m_dICVector;
    }

    // Reset member vars
    m_dICVector = NULL;
    m_iLength = 0;

    // Read CBlock member data from file
    CBlock::ReadBlockDataFromFile(fin);

    // Read CIntegratorBlock member data from file
    fin >> m_iLength;

    // MEMORY NEW
    m_dICVector = new double[m_iLength];

    // Read in the initial condition vector
    for(i=0; i<m_iLength; i++)
    {
        fin >> m_dICVector[i];
    }

    // Assign the member string using the double data
    ConvertDoubleVectorToString(m_strICVector, m_dICVector, m_iLength);
}
```

开发者会注意到对新函数 ConvertDoubleVectorToString() 的调用：其操作方式与前面介绍的矩阵转换函数类似。

- 3. 在 "DiagramEngDoc.h" 头文件的 "Global Functions" 部分添加一个全局函数原型，形式为 int ConvertDoubleVectorToString(CString &str, double *vec, int length)。

- 4. 按所示编辑 "DiagramEngDoc.cpp" 源文件中的函数，将双精度向量数据转换为等效的字符串形式。

```
int ConvertDoubleVectorToString(CString &str, double *vec, int length)
{
    int i;
    CString strTemp;
    //AfxMessageBox("\n ConvertDoubleVectorToString()\n", MB_OK, 0);
    // Convert double vector to CString form
    // Init the incoming string
    str.Format("");
    // Vector content
    for(i=0; i<length; i++)
    {
        strTemp.Format("%.10lf", vec[i]); // convert to 10 decimal places
        str += strTemp;
    }
    return 0;
}
```

## 25.5.6.6 CLinearFnBlock::ReadBlockDataFromFile()

CLinearFnBlock 仅将四个双精度类型变量写入文件并从文件中读取，如表 25.12 所示：没有向量或矩阵成员对象，且构造函数不会显式分配任何内存。

- 1. 向 CLinearFnBlock 类添加一个公有虚拟成员函数，原型为 virtual void CLinearFnBlock::ReadBlockDataFromFile(ifstream &fin)。

- 2. 按所示编辑该函数，调用基类 CBlock 的文件读取函数，然后读入其自身类的成员数据。

```
void CLinearFnBlock::ReadBlockDataFromFile(ifstream &fin)
{
    //AfxMessageBox("\n CLinearFnBlock::ReadBlockDataFromFile()\n", MB_OK, 0);
    // Read CBlock member data from file
    CBlock::ReadBlockDataFromFile(fin);
    // Read CLinearFnBlock member data from file.
    fin >> m_dDerivative;
    fin >> m_dTimeInit;
    fin >> m_dTimeFinal;
    fin >> m_dValueInit;
}
```

## 25.5.6.7 COutputBlock::ReadBlockDataFromFile()

COutputBlock 将两个整型变量写入文件并从文件中读取。构造函数将成员矩阵变量 "m_dOutputMatrix" 初始化为 NULL，但不分配任何内存。

- 1. 向 COutputBlock 类添加一个公有虚拟成员函数，原型为 virtual void COutputBlock::ReadBlockDataFromFile(ifstream &fin)。

- 2. 按所示编辑该函数，调用基类 CBlock 的 ReadBlockDataFromFile() 函数，然后读入 COutputBlock 类的整型数据。

