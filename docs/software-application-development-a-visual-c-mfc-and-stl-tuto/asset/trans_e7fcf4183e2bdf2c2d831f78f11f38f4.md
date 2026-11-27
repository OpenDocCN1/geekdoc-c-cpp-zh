

## 31 工具菜单

### 31.1 简介

目前，用户可以对由微分方程表示的基于时间的线性和非线性动态系统执行基本的建模和仿真活动，这些微分方程可以通过数值积分得出广义坐标及其时间导数，用于有洞察力的时间段。但是，用户了解系统和进程内存使用的更多细节非常重要，例如工作集大小和页面文件使用情况。

### 31.2 工具菜单实现：诊断信息

工具菜单下的“诊断信息”条目将用于显示当前应用程序进程的物理内存和虚拟内存状态以及内存统计信息。将从现有的事件处理函数 CDiagramEngDoc::OnToolsDiagnosticInfo() 内部创建一个显示此信息的对话框窗口。用于获取内存信息的两个关键结构是 PROCESS_MEMORY_COUNTERS 和 MEMORYSTATUS：前者包含进程的内存统计信息，后者包含当前物理内存和虚拟内存状态的信息 [1]。

#### 31.2.1 表示空间应用程序编程接口

要显示进程的内存统计信息，需要在表示空间应用程序编程接口（PSAPI）头文件 "psapi.h" 中声明的 PROCESS_MEMORY_COUNTERS 结构，还需要 "psapi.lib" 库和定义 GetProcessMemoryInfo() 函数的 "psapi.dll" 动态链接库，该函数用于获取特定进程的内存使用情况信息。但是，对于 Visual C++ 6.0 [2]，“psapi.h”、“psapi.lib"和 "psapi.dll" 文件并非自动可用，需要按以下方式获取并添加到项目中：

- 1. 从适当的网站下载 "psapi.h"、"psapi.dll" 和 "psapi.lib" 文件。
- 2. 将所有三个文件添加到包含所有项目文件的 DiagramEng 目录中。
- 3. 在源文件 "DiagramEngDoc.cpp" 的顶部包含 "psapi.h" 头文件（#include "psapi.h"），该源文件中定义了 `CDiagramEngDoc::OnToolsDiagnosticInfo()` 函数。
- 4. 通过选择“项目”然后“设置”，选择“链接”选项卡，在“对象/库模块”编辑框中，将 "psapi.lib" 添加到库列表的末尾，如图 31.1 所示。对于应用程序的 Win32 Release 配置也必须执行此操作。

此外，"windows.h" 头文件用于各种内存信息相关函数所需的类型和函数定义。因此，在 "DiagramEngDoc.cpp" 源文件顶部包含 "windows.h"（#include <windows.h>），位于 "psapi.h" 头文件包含之前。

![](img/6111abe16905abce988c6281cdf49178_1045_0.png)

图 31.1 项目设置对话框窗口，显示包含（高亮显示的）"psapi.lib" 模块。

#### 31.2.2 内存相关信息所需的结构、函数和字段

用于获取进程内存统计信息的 PROCESS_MEMORY_COUNTERS 结构（可通过 Visual Studio 开发环境的帮助索引查看 [1]）如下所示，其中除 "cb" 和 "PageFaultCount" 以外的所有成员都表示字节大小。除 "cb" 以外的所有字段都将用于向用户显示应用程序进程的内存统计信息："cb" 仅保存实际结构的字节大小。

```
typedef struct _PROCESS_MEMORY_COUNTERS {
    DWORD cb;
    DWORD PageFaultCount;
    DWORD PeakWorkingSetSize;
    DWORD WorkingSetSize;
    DWORD QuotaPeakPagedPoolUsage;
    DWORD QuotaPagedPoolUsage;
    DWORD QuotaPeakNonPagedPoolUsage;
    DWORD QuotaNonPagedPoolUsage;
    DWORD PagefileUsage;
    DWORD PeakPagefileUsage;
} PROCESS_MEMORY_COUNTERS;
```

将使用函数 GetCurrentProcess() 获取当前进程的伪句柄，然后将其传递给 GetProcessMemoryInfo() 以获取指定进程的内存使用情况信息，该信息记录在 PROCESS_MEMORY_COUNTERS 结构中 [1]。这项工作的思路来源于微软公司的一篇文章 [3]。

MEMORYSTATUS 结构（来自参考文献 [1]，如下所示）用于显示物理内存和虚拟内存状态的信息。"dwLength" 字段不会在对话框窗口中使用，因为它是结构本身的大小；内存负载 "dwMemoryLoad" 是百分比值，其余值表示字节数量。

```
typedef struct MEMORYSTATUS { // mst
    DWORD dwLength; // sizeof(MEMORYSTATUS)
    DWORD dwMemoryLoad; // percent of memory in use
    DWORD dwTotalPhys; // bytes of physical memory
    DWORD dwAvailPhys; // free physical memory bytes
    DWORD dwTotalPageFile; // bytes of paging file
    DWORD dwAvailPageFile; // free bytes of paging file
    DWORD dwTotalVirtual; // user bytes of address space
    DWORD dwAvailVirtual; // free user bytes
} MEMORYSTATUS, *LPMEMORYSTATUS;
```

函数 GlobalMemoryStatus() 获取计算机系统当前的物理内存和虚拟内存使用情况信息，并将此信息存储在 MEMORYSTATUS 结构中 [1]。

#### 31.2.3 添加显示诊断内存相关信息的对话框窗口

要向用户添加一个显示诊断内存相关信息的对话框窗口，需要在开发的各个阶段执行以下六个关键步骤：

- 1. 插入新对话框窗口并添加所有必要控件。
- 2. 将类附加到对话框窗口。
- 3. 将变量附加到对话框窗口控件。
- 4. 为对话框窗口按钮添加功能。
- 5. 添加功能以初始化变量。
- 6. 创建对话框窗口。

##### 31.2.3.1 插入新对话框窗口并添加所有必要控件

插入新对话框资源，并将对话框的 ID 设置为 IDD_DIAGNOSTIC_INFO_DLG，标题设置为 DiagnosticInformationDlg。保留对话框上的“确定”和“取消”按钮。按表 31.1 所示添加控件，并按图 31.2 所示将它们放置在对话框窗口上：开发人员会注意到静态文本字符串是右对齐的，并且在空字符串周围放置了边框以包含内存相关信息。

##### 31.2.3.2 将类附加到对话框窗口

在工作区窗格的“资源视图”选项卡中选择 IDD_DIAGNOSTIC_INFO_DLG 资源，以在编辑区域中显示相应的对话框窗口。右键单击对话框以调用类向导。“添加类”消息框将显示消息：“IDD_DIAGNOSTIC_INFO_DLG 是一个新资源。由于它是一个对话框资源，您可能希望为其创建一个新类。您也可以选择一个现有类。”创建一个新类，名为 CDiagnosticInfoDlg，派生自基类 CDialog。

##### 31.2.3.3 将变量附加到对话框窗口控件

打开类向导，选择“成员变量”选项卡，并选择类名为 CDiagnosticInfoDlg，因为要添加的变量与对话框窗口控件相关。选择应添加变量的控件的 ID，单击“添加变量”，并按表 31.2 所示指定详细信息。

##### 31.2.3.4 为对话框窗口按钮添加功能

IDD_DIAGNOSTIC_INFO_DLG 对话框窗口的两个按钮是“确定”和“取消”。由于对话框窗口不处理任何用户输入，因此无需添加事件处理程序函数。

表 31.1 DiagnosticInformationDialog 对话框窗口控件：对象、属性和设置

| 对象 | 属性 | 设置 |
| :--- | :--- | :--- |
| 组框 | ID | ID_DIAGNOSTIC_INFO_DLG_GB_PROCMEM |
| 静态文本 | 标题 | 进程内存数据（千字节） |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PFC |
| 静态文本 | 标题 | 页错误计数： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PFC |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PWSS |
| 静态文本 | 标题 | 峰值工作集大小： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PWSS |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_WSS |
| 静态文本 | 标题 | 工作集大小： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_WSS |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QPPU |
| 静态文本 | 标题 | 配额峰值分页池使用量： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QPPU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QPPU |
| 静态文本 | 标题 | 配额分页池使用量： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QPPU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QPNPPU |
| 静态文本 | 标题 | 配额峰值非分页池使用量： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QPNPPU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QNPPU |
| 静态文本 | 标题 | 配额非分页池使用量： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QNPPU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PFU |
| 静态文本 | 标题 | 页面文件使用量： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PFU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PPFU |
| 静态文本 | 标题 | 峰值页面文件使用量： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PPFU |
| 静态文本 | 标题 | 空字符串 |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PMUP |
| 静态文本 | 标题 | 进程使用的物理内存： |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PMUP |
| 静态文本 | 标题 | 空字符串 |
| 组框 | ID | ID_DIAGNOSTIC_INFO_DLG_GB_SYSMEM |
| 静态文本 | 标题 | 系统内存数据（千字节） |
| 静态文本 | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_ML |
| 静态文本 | 标题 | 内存负载： |

