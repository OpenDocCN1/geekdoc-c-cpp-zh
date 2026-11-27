
### 表 31.1（续）DiagnosticInformationDialog 对话框窗口控件：对象、属性和设置

| 对象 | 属性 | 设置 |
|---|---|---|
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_ML |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_TPM |
| 静态文本 | 标题 | 总物理内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_TPM |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_APM |
| 静态文本 | 标题 | 可用物理内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_APM |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_TPFM |
| 静态文本 | 标题 | 总页文件内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_TPFM |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_APFM |
| 静态文本 | 标题 | 可用页文件内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_APFM |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_TVMU |
| 静态文本 | 标题 | 总虚拟内存 (用户)： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_TVMU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_AVMU |
| 静态文本 | 标题 | 可用虚拟内存 (用户)： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_AVMU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_TVM |
| 静态文本 | 标题 | 总虚拟内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_TVM |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_VMU |
| 静态文本 | 标题 | 已用虚拟内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_VMU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PMU |
| 静态文本 | 标题 | 已用物理内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PMU |
| 静态文本 | 标题 | 空字符串 |
| 按钮 | ID | IDOK |
| 按钮 | 默认按钮 | 未选中 |
| 按钮 | 标题 | &确定 |
| 按钮 | ID | IDCANCEL |
| 按钮 | 标题 | &取消 |

![](img/6111abe16905abce988c6281cdf49178_1049_0.png)

图 31.2 DiagnosticInformationDlg 对话框窗口显示了表 31.1 中指定的控件。

### 表 31.2 IDD_DIAGNOSTIC_INFO_DLG（对话框窗口资源）的对话框窗口控件、变量名、类别和类型

| 控件 | 变量名 | 类别 | 类型 |
|---|---|---|---|
| ID_DIAGNOSTIC_INFO_DLG_TXT_PFC | m_strPageFaultCount | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_PWSS | m_strPeakWorkingSetSize | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_WSS | m_strWorkingSetSize | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_QPPU | m_strQuotaPeakPagedPoolUsage | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_QPPU | m_strQuotaPagedPoolUsage | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_QNPPU | m_strQuotaPeakNonPagedPoolUsage | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_QNPPU | m_strQuotaNonPagedPoolUsage | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_PFU | m_strPagefileUsage | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_PPPU | m_strPeakPagefileUsage | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_PMUP | m_strPhysicalMemoryUsedProcess | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_ML | m_strMemoryLoad | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_TPM | m_strTotalPhysicalMemory | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_APM | m_strAvailPhysicalMemory | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_TPFPM | m_strTotalPageFileMemory | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_APFM | m_strAvailPageFileMemory | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_TVMU | m_strTotalVirtualMemoryUser | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_AVMU | m_strAvailVirtualMemoryUser | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_TVM | m_strTotalVirtualMemory | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_TVM | m_strTotalVirtualMemoryUsed | 值 | CString |
| ID_DIAGNOSTIC_INFO_DLG_TXT_PMU | m_strPhysicalMemoryUsed | 值 | CString |

变量的顺序与表 31.1 相同。

| 对象 | ID | 类 | COMMAND 事件处理程序 |
|---|---|---|---|
| 确定按钮 | IDOK (默认) | CDiagnosticInfoDialog | OnOK() |
| 取消按钮 | IDCANCEL (默认) | CDiagnosticInfoDialog | OnCancel() |

但是，如果开发者希望为潜在的未来使用添加函数，则可以如表 31.3 所示添加 OnOK() 和 OnCancel()，其中分别调用基类函数 CDialog::OnOK() 和 CDialog::OnCancel()。

### 31.2.3.5 向变量初始化添加功能

目前，与 DiagnosticInformationDialog 窗口资源关联的 CDiagnosticInfoDialog 类构造函数使用数据类型映射 (_T("") 将以下字符或字符串转换为其 Unicode 对应项 [1]。实际变量值的设置在 CDiagnosticEngDoc::OnToolsDiagnosticInfo() 函数中通过调用进程和内存相关函数：GetCurrentProcess()、GetProcessMemoryInfo() 和 GlobalMemoryStatus() 来执行。因此，目前 CDiagnosticInfoDialog 构造函数可以保持原样。

### 31.2.3.6 创建对话框窗口

最后，要显示 DiagnosticInformationDialog 对话框窗口，需要在 CDiagnosticEngDoc 类的 OnToolsDiagnosticInfo() 函数内构造 CDiagnosticInfoDialog 类的实例 "Dlg"。这将要求在 "DiagnosticEngDoc.cpp" 源文件顶部包含 "DiagnosticInfoDlg.h" 头文件。但是，在显示对话框窗口之前，会调用 GetCurrentProcess() 函数以获取当前进程的伪句柄，并将其连同 PROCESS_MEMORY_COUNTERS 结构体 "pmc" 的地址一起传递给 GetProcessMemoryInfo() 函数，以获取当前应用程序进程的内存统计信息。此后，会调用 GlobalMemoryStatus() 函数并传入 MEMORYSTATUS 结构体 "msMemStatus" 的地址，以获取系统的物理内存和虚拟内存详细信息。

```
void CDiagnosticEngDoc::OnToolsDiagnosticInfo()
{
    // TODO: Add your command handler code here

    // DiagnosticEng (start)
    int hik = 1024;    // no. of bytes in 1 kilobyte
    char strVar[50];   // string var used in sprintf() statements
    CString sMsg = ""; // msg string
    CString sMsgUsed = ""; // temp msg string
    DWORD physMemUsed; // physical memory used
    DWORD virtualMemUsed; // virtual memory used
    HANDLE hProcess;   // handle to the process
    PROCESS_MEMORY_COUNTERS pmc; // structure containing memory
    statistics for a process
    MEMORYSTATUS msMemStatus; // structure containing info about
    current state of physical and virtual memory

    // AfxMessageBox("\n CDiagnosticEngDoc::OnToolsDiagnosticInfo()\n",
    MB_OK, 0);

// Create a dlg obj. of class CDiagnosticInfoDialog :
public CDialog
CDiagnosticInfoDialog oDlg;

// GET PROCESS MEMORY INFO //////////////////////////////////
hProcess = GetCurrentProcess();

if (GetProcessMemoryInfo(hProcess, &pmc, sizeof(pmc)))
{
    // Page Fault Count
    sprintf(strVar, "%d", pmc.PageFaultCount);
    oDlg.m_strPageFaultCount = strVar;

    // Peak Working Set Size
    sprintf(strVar, "%d", pmc.PeakWorkingSetSize/hik);
    oDlg.m_strPeakWorkingSetSize = strVar;

    // Working Set Size
    sprintf(strVar, "%d", pmc.WorkingSetSize/hik);
    oDlg.m_strWorkingSetSize = strVar;

    // Quota Peak Paged Pool Usage
    sprintf(strVar, "%d", pmc.QuotaPeakPagedPoolUsage/hik);
    oDlg.m_strQuotaPeakPagedPoolUsage = strVar;

    // Quota Paged Pool Usage
    sprintf(strVar, "%d", pmc.QuotaPagedPoolUsage/hik);
    oDlg.m_strQuotaPagedPoolUsage = strVar;

    // Quota Peak Non Paged Pool Usage
    sprintf(strVar, "%d", pmc.QuotaPeakNonPagedPoolUsage/hik);
    oDlg.m_strQuotaPeakNonPagedPoolUsage = strVar;

    // Quota Non Paged Pool Usage
    sprintf(strVar, "%d", pmc.QuotaNonPagedPoolUsage/hik);
    oDlg.m_strQuotaNonPagedPoolUsage = strVar;

    // Pagefile Usage
    sprintf(strVar, "%d", pmc.PagefileUsage/hik);
    oDlg.m_strPagefileUsage = strVar;

    // Peak Pagefile Usage
    sprintf(strVar, "%d", pmc.PeakPagefileUsage/hik);
    oDlg.m_strPeakPagefileUsage = strVar;

    // Physical Memory Used by Process
    sprintf(strVar, "%d", pmc.WorkingSetSize/hik);
    oDlg.m_strPhysicalMemoryUsedProcess = strVar;
}
else
{
    sMsgTemp.Format( "\n CDiagnosticEngDoc::OnToolsDiagnosticInfo( \n" );
    sMsg += sMsgTemp;
    sMsgTemp.Format( "\n GetProcessMemoryInfo() failed: %d. \n",
    GetLastError() );
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, MB_OK, 0);
}

// MEMORY STATUS //////////////////////////////////////////
```
