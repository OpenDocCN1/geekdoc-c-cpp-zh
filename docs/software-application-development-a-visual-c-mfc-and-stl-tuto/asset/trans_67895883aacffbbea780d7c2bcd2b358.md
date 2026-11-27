

## 9.4 摘要

放置在调色板上的块可以双击，以生成一个对话框窗口，允许用户输入基于块的参数。已添加名为 CDiagramEngView::OnButtonDlgClick() 的函数来处理双击左键事件，该函数调用 CDiagramEngDoc::DoubleLeftClickBlock() 方法，进而为单击的块调用 CBlock 派生的 BlockDlgWndParameterInput() 函数以接受块参数输入。要添加基于对话框窗口的功能，需要六个关键步骤：(1) 插入新对话框窗口并添加控件，(2) 将类附加到对话框窗口，(3) 将变量附加到对话框窗口控件，(4) 为对话框窗口按钮添加功能，(5) 为初始化变量添加功能，以及 (6) 将覆盖的 BlockDlgWndParameterInput() 函数添加到派生块类。

## 参考文献

- 1. Microsoft 开发者网络库 Visual Studio 6.0，Microsoft® Visual Studio™ 6.0 开发系统，Microsoft 公司，1998。
- 2. Simulink® 6，使用 Simulink，MATLAB® SIMULINK®，The MathWorks Inc.，Natick, MA，2007。
- 3. Ogata, K.，现代控制工程，第4版，Prentice Hall，Upper Saddle River, NJ，2002。
- 4. MATLAB®，The MathWorks Inc.，Natick, MA，2007。

## 10 字符串输入转双精度数据

### 10.1 简介

Constant、Gain、Integrator 和 Transfer Function 块均需要用户输入数值，分别用于常数（标量、向量或矩阵）、增益乘数（标量、向量或矩阵）、初始条件向量以及分子和分母系数向量。用户输入通过块对话框窗口提交，并由前一章中描述的类 `BlockDlgWndParameterInput()` 函数处理。目前，数值输入从对话框窗口读取为 CString 值，并存储在关联块类的 `CString` 数据成员中。例如，初始条件向量记录在 CIntegratorBlockDialog 和 CIntegratorBlock 类的 CString 变量 `"m_strICVector"` 中。此 CString 值现在需要转换为等效的数值（double）表示形式，并存储在块类中。

### 10.2 CString 输入字符串转双精度成员数据

用户可以通过基于块的对话框窗口输入数据来表示标量值、向量或矩阵，使用空格 (" ") 或逗号 (",") 表示值之间的分隔，并使用分号 (";") 表示行的结束。例如，行向量可以以下列任何形式输入：`[1.01 2.02 3.03]`、`[1, 2, 3]` 或 `"1 2 3"`，列向量如下：`[1; 2; 3]`。此外，矩阵可以以下列任何形式输入：`[1.0 2.0 3.0; 4.01 5.05 6.06; 7 8 9]`、`[1, 2, 3; 4, 5, 6; 7, 8, 9]` 或 `"1 2 3; 4 5 6; 7 8 9"`。此外，如果用户输入错误的输入，例如行数或列数不一致的矩阵 `[1 2 3; 4 5]`，则软件应检测并向用户报告问题以更正输入。最后，字符串前后非必要的非数字字符将自动从输入中剥离。这种方法允许用户通过对话框窗口输入数据时具有很大的自由度和灵活性，但确实需要软件具备额外功能来适应此输入。

使用名为 StringToDouble 的 Win32 控制台应用程序对 CString 字符串值转换为相应 double 值进行了初步实验：表示执行流程的函数调用树如表 10.1 所示。

起始 CString 在 `PrepareStringToDouble()` 中初始化，然后传递给 `ConvertStringToDouble()` 以将其从 CString 值转换为 double 值矩阵。此操作通过将 CString 转换为指向 char 的指针并剥离字符串中不需要的前导和尾随字符（`StripInputString()`）来执行。此后，(double) 数据维度，即行数 (`nrows`) 和列数 (`ncols`)，使用 `DetermineDataDimsByStrpbrk()` 或 `DetermineDataDimsByStrtok()` 来确定，它们分别主要使用 `strpbrk()` 和 `strtok()` 函数（参见表 10.2）。使用字符串矩阵来记录输入数据的行，其大小使用行数 (`nrows`) 和最大行（字符串）长度来设置。`atof()` ASCII 到浮点数函数用于将字符串值转换为 double 值，然后将其存储在 double 矩阵中，并由 `ConvertStringMatrixToDoubleMatrix()` 传回调用环境。

在当前的 DiagramEngine 项目中，需要类似的过程：用于记录用户输入的 CString 类成员变量需要转换为其相应的 double 值矩阵或向量。但是，由于转换后的矩阵在其内部

### 表 10.1 StringToDouble 应用程序的函数调用树，显示用于将 CString 转换为 double 值的函数

| 级别 0 | 级别 1 | 级别 2 | 级别 3 |
| :--- | :--- | :--- | :--- |
| main() | PrepareStringToDouble() | ConvertStringToDouble() | StripInputString() |
| | | | DetermineDataDimsByStrpbrk() |
| | | | DetermineDataDimsByStrtok() |
| | | | ConvertStringMatrixToDoubleMatrix() |

### 表 10.2 常用字符串处理/转换函数

| 字符串函数 | 描述 |
| :--- | :--- |
| double atof(const char *s) | ASCII 转浮点数转换：字符串 "s" 转换为 double 值 |
| char *strcpy(char *s1, const char *s2) | 将字符串 "s2" 复制到字符串 "s1" 中，包括 "\0" 终止符，前提是 "s1" 有足够空间 |
| size_t strlen(const char *s) | 返回字符串 "s" 的长度，不包括 "\0" 终止符 |
| char *strncpy(char *s1, const char *s2, size_t n) | 将 "s2" 的前 "n" 个字符复制到 "s1" 中。如果 strlen(s2) >= n，则不会在 "s1" 中写入 "\0" 终止符 |
| char *strpbrk(const char *s1, const char *s2) | 返回 "s1" 中与 "s2" 中的字符匹配的第一个字符的地址；否则，返回 NULL |
| char *strtok(char *s1, const char *s2) | 返回 "s1" 中由 "s2" 中的分隔符分隔的字符组或标记的地址。第一个分隔符被 NULL 字符覆盖。以 "s1" = NULL 进行的进一步调用返回下一个分隔的字符组或标记的地址 |

来源：Kelley, A. 和 Pohl, I，《C 语言程序设计》，第2版，Benjamin Cummings，Redwood City, CA，1990。

ConvertStringMatrixToDoubleMatrix() 函数，矩阵维度（特别是行数）在析构函数中用于内存释放目的。因此，需要向 CConstantBlock 和 CGainBlock 类添加新的整数成员变量，以保留其二维 double 数据类型的大小，如后续说明所示。CIntegratorBlock 和 CTransferFnBlock 类使用一维 double 向量，但仍需要添加整数成员变量，尽管内存管理相对容易一些。

后续代码摘录中使用了各种字符串处理函数，以将 CString 类型的字符串转换为 double 数据。为清晰起见，此处简要说明所使用的常用字符串处理函数；此内容紧密遵循 Kelley 和 Pohl [1] 的工作。

要向 DiagramEng 项目添加功能以允许转换 CString 输入为 double 成员数据，需要以下一般步骤：

- 1. 添加全局 ConvertStringToDouble() 函数。
- 2. 添加全局 StripInputString() 函数。
- 3. 添加全局 DetermineDataDimsByStrpbrk() 或 DetermineDataDimsByStrtok() 函数。
- 4. 添加全局 ConvertStringMatrixToDoubleMatrix() 函数。
- 5. 添加全局诊断打印函数。

### 10.2.1 添加全局 ConvertStringToDouble() 函数

向 "DiagramEngDoc.cpp" 源文件添加一个新的全局函数，原型如下：double **ConvertStringToDouble(CString string, int &nrows, int &ncols)。将声明放在 "DiagramEngDoc.h" 头文件的 "全局函数" 部分下（可以找到函数 GetDocumentGlobalFn() 的位置），如下所示。

```
// DiagramEngDoc.h : interface of the CDiagramEngDoc class
//
/////////////////////////////////////////////////////////////////////////////
#if !defined(AFX_DIAGRAMENGDOC_H__9DAB8C218_5A85_4AB4_B77B_A9F8FF828990__
#define AFX_DIAGRAMENGDOC_H__9DAB8C218_5A85_4AB4_B77B_A9F8FF828990__
#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000
--
// Global Functions
CDiagramEngDoc* GetDocumentGlobalFn(void);
double **ConvertStringToDouble(CString string, int &nrows, int &ncols);
char *StripInputString(char *input_str);
int DetermineDataDimsByStrpbrk(char *in_str, int &nrows, int &ncols,
int &max_row_length);
int DetermineDataDimsByStrtok(char *in_str, int &nrows, int &ncols,
int &max_row_length);
double **ConvertStringMatrixToDoubleMatrix(char **str_matrix, int nrows,
int ncols);
void PrintMatrix(double **M, int nrows, int ncols);
int PrintMatrix(int **M, int nrows, int ncols);
int PrintVector(double *v, int ncols);
int PrintVector(int *v, int ncols);
/////////////////////////////////////////////////////////////////////////////
//{{AFX_INSERT_LOCATION}}
// Microsoft Visual C++ will insert additional declarations immediately
// before the previous line.
#endif // !defined(AFX_DIAGRAMENGDOC_H__9DAB8C218_5A85_4AB4_B77B_A9F8FF828990__INCLUDED_)
```

按如下所示编辑 ConvertStringToDouble() 函数以执行之前描述的关键操作：此处调用的各种函数将在后续章节中介绍。

```
double **ConvertStringToDouble(CString string, int &nrows, int &ncols)
{
 int i; // row i
 int cnt = 0; // counter used
```

