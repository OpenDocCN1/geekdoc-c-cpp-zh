![](bbox=[0.18, 0.09, 0.82, 0.32])

FIGURE 31.3 Process memory statistics and system physical and virtual memory details: memory is quoted in kilobytes.

The interested reader should consult an article titled "How to determine CPU and memory consumption from inside a process?" published on Stackoverflow [4] for details concerning process-based CPU and memory usage: some ideas presented here follow this work. Of note, are the following details: (1) the physical memory used by a process is in fact the "working set size" ("pmcWorkingSetSize"), (2) the total virtual memory is the total pagefile size ("msMemStatus.dwTotalPageFile"), (3) the virtual memory used is the difference between the total pagefile and available pagefile sizes ("virtualMemUsed = msMemStatus.dwTotalPageFile-msMemStatus.dwAvailPageFile"), and (4) the physical memory used is the difference between the total physical memory and the available physical memory ("physMemUsed = msMemStatus.dwTotalPhys - msMemStatus.dwAvailPhys") [4].

Finally, upon running the DiagramEng application and choosing Diagnostic Info under the Tools menu, the memory statistics for the current application process, and the system physical and virtual memory details, are displayed as shown in Figure 31.3. The interested developer may compare the memory statistics presented in the dialog window with those of Task Manager or an equivalent application that presents information about applications and processes and common performance measures.

The reader will notice that all memory-based values are presented in kilobytes (KB) for convenience: if a field has the value "0", this indicates that less than 1 KB is in use rather than 0 bytes in total. The page fault count is a DWORD value, which is a 32-bit unsigned integer or the address of a segment and its associated offset [1]; here, it can be considered to be an integer value. The memory load is a DWORD value that represents the percentage value of memory use.

Further to the earlier discussion, from Figure 31.3, the memory-conscious developer will notice that the "working set size" and the "physical memory used by the process" are the same value (they share the same variable, "pmcWorkingSetSize"). In addition, the "total virtual memory" is the same as the "total pagefile memory" ("msMemStatus.dwTotalPageFile"): both of these fields are displayed for clarity and convenience.

# 31.3 SUMMARY

The Diagnostic Information entry under the Tools menu invokes the CDiagramEngDoc::OnToolsDiagnosticInfo() method within which two structures are used to store memory usage information: (1) PROCESS_MEMORY_COUNTERS contains memory statistics for a process and (2) MEMORYSTATUS retains information about the current state of the system physical and