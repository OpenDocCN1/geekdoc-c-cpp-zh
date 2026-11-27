
## 31 Tools Menu

### 31.1 INTRODUCTION

At present, the user can perform basic modeling and simulation activities for time-based linear and nonlinear dynamical systems represented by differential equations that may be numerically integrated to yield generalized coordinates and their time derivatives for insightful time periods. However, it is important for the user to know more detail about the system and process memory usage, e.g., the working set size and pagefile usage.

### 31.2 TOOLS MENU IMPLEMENTATION: DIAGNOSTIC INFORMATION

The Diagnostic Info entry under the Tools menu will be used to display information about the state of physical and virtual memory and memory statistics for the current application process. A dialog window displaying this information will be created from within the existing event-handler function, named, CDiagramEngDoc::OnToolsDiagnosticInfo(). The two key structures used to obtain memory information are PROCESS_MEMORY_COUNTERS and MEMORYSTATUS: the former contains the memory statistics for a process and the latter contains information about the current state of both physical and virtual memory [1].

#### 31.2.1 PRESENTATION SPACE APPLICATION PROGRAMMING INTERFACE

To present memory statistics for a process, the PROCESS_MEMORY_COUNTERS structure, declared in the Presentation Space Application Programming Interface (PSAPI) header file, "psapi.h", is required and so too the "psapi.lib" library and "psapi.dll" dynamic-link library that defines the GetProcessMemoryInfo() function used to obtain information about memory usage of a particular process. However, for Visual C++ 6.0 [2], the "psapi.h", "psapi.lib", and "psapi.dll" files are not automatically available and need to be obtained and added to the project as follows:

- 1. Download the "psapi.h", "psapi.dll", and "psapi.lib" files from an appropriate website.
- 2. Add all three files to the DiagramEng directory containing all project files.
- 3. Include the "psapi.h" header file (#include "psapi.h") at the top of the "DiagramEngDoc.cpp" source file, in which the `CDiagramEngDoc::OnToolsDiagnosticInfo()` function is defined.
- 4. Add the "psapi.lib" module to the project by selecting Project then Settings, choose the Link tab, and in the "Object/library modules" Edit box, add "psapi.lib" to the end of the List of libraries, as shown in Figure 31.1. This must also be done for the Win32 Release configuration of the application.

In addition, the "windows.h" header file is required for various type and function definitions used for memory-information-based functions. Hence, include "windows.h" (#include <windows.h>) at the top of the "DiagramEngDoc.cpp" source file prior to the inclusion of the "psapi.h" header file.

![](img/6111abe16905abce988c6281cdf49178_1045_0.png)

FIGURE 31.1 Project Settings dialog window showing the inclusion of the (highlighted) "psapi.lib" module.

#### 31.2.2 STRUCTURES, FUNCTIONS, AND FIELDS REQUIRED FOR MEMORY-RELATED INFORMATION

The PROCESS_MEMORY_COUNTERS structure, used to obtain memory statistics for a process, that may be viewed via the Help index of the Visual Studio development environment [1] is shown in the following, where all members except "cb" and "PageFaultCount" represent sizes in bytes. All fields except "cb" will be used to display information to the user about memory statistics for an application process: "cb" simply holds the size of the actual structure in bytes.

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

The function GetCurrentProcess() will be used to get a pseudo handle to the current process, which is then passed to GetProcessMemoryInfo() to obtain information about memory usage of the specified process, which is recorded in the PROCESS_MEMORY_COUNTERS structure [1]. The idea for this work follows that presented in an article by Microsoft Corp. [3].

The MEMORYSTATUS structure, available from Ref. [1] shown in the following, is used to display information about the state of physical and virtual memory. The "dwLength" field will not be used on the dialog window as it is the size of the structure itself; the memory load, "dwMemoryLoad", is a percentage value, and the remaining values denote amounts in bytes.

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

The function GlobalMemoryStatus() obtains information about the computer system’s current usage of both physical and virtual memory and stores this information in the MEMORYSTATUS structure [1].

#### 31.2.3 ADD A DIALOG WINDOW TO DISPLAY DIAGNOSTIC MEMORY-RELATED INFORMATION

To add a dialog window to display diagnostic memory-related information to the user, six key steps used at various stages of the development need to be taken as follows:

- 1. Insert a new dialog window and add all necessary controls.
- 2. Attach a class to the dialog window.
- 3. Attach variables to the dialog window controls.
- 4. Add functionality to the dialog window buttons.
- 5. Add functionality to initialize variables.
- 6. Create the dialog window.

##### 31.2.3.1 Insert a New Dialog Window and Add All Necessary Controls

Insert a new dialog resource and set the ID of the dialog to IDD_DIAGNOSTIC_INFO_DLG and the caption to DiagnosticInformationDlg. Leave the OK and Cancel buttons on the dialog. Add controls as shown in Table 31.1 and place them on the dialog window as shown in Figure 31.2: the developer will notice that static text strings are right-justified, and borders have been placed around the empty strings to contain the memory-related information.

##### 31.2.3.2 Attach a Class to the Dialog Window

Select the IDD_DIAGNOSTIC_INFO_DLG resource from the ResourceView tab on the Workspace pane to show the corresponding dialog window in the editor area. Right-click on the dialog box to invoke the ClassWizard. The “Adding a Class” message box appears with the message: “IDD_DIAGNOSTIC_INFO_DLG is a new resource. Since it is a dialog resource you probably want to create a new class for it. You can also select an existing class.” Create a new class with the name, CDiagnosticInfoDlg derived from the base class CDialog.

##### 31.2.3.3 Attach Variables to the Dialog Window Controls

Open the ClassWizard, select the Member Variables tab, and select the class name to be CDiagnosticInfoDlg, since variables to be added relate to dialog window controls. Select the ID of the control to which a variable should be added, click Add Variable, and specify the details as shown in Table 31.2.

##### 31.2.3.4 Add Functionality to the Dialog Window Buttons

The two buttons for the IDD_DIAGNOSTIC_INFO_DLG dialog window are “OK” and “Cancel”. As no user input is to be processed by the dialog window, event-handler functions need not be added.

TABLE 31.1 DiagnosticInformationDialog Dialog Window Controls: Objects, Properties, and Settings

| Object | Property | Setting |
| :--- | :--- | :--- |
| Group Box | ID | ID_DIAGNOSTIC_INFO_DLG_GB_PROCMEM |
| Static Text | Caption | Process Memory Data (Kilobytes) |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PFC |
| Static Text | Caption | Page Fault Count: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PFC |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PWSS |
| Static Text | Caption | Peak Working Set Size: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PWSS |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_WSS |
| Static Text | Caption | Working Set Size: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_WSS |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QPPU |
| Static Text | Caption | Quota Peak Paged Pool Usage: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QPPU |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QPPU |
| Static Text | Caption | Quota Paged Pool Usage: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QPPU |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QPNPPU |
| Static Text | Caption | Quota Peak Non Paged Pool Usage: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QPNPPU |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_QNPPU |
| Static Text | Caption | Quota Non Paged Pool Usage: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_QNPPU |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PFU |
| Static Text | Caption | Pagefile Usage: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PFU |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PPFU |
| Static Text | Caption | Peak Pagefile Usage: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PPFU |
| Static Text | Caption | Empty string |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_PMUP |
| Static Text | Caption | Physical Memory Used by Process: |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_TXT_PMUP |
| Static Text | Caption | Empty string |
| Group Box | ID | ID_DIAGNOSTIC_INFO_DLG_GB_SYSMEM |
| Static Text | Caption | System Memory Data (Kilobytes) |
| Static Text | ID | ID_DIAGNOSTIC_INFO_DLG_STXT_ML |
| Static Text | Caption | Memory Load: |
