# 10.3.1 QK Source Code Organization

Listing 10.1 shows the directories and files comprising the QK preemptive kernel in C. The structure of the C++ version is almost identical, except the implementation files have the .cpp extension. The general source code organization of all QP components is described in Section 8.1.3 in Chapter 8.

| Item | Description |
|---|---|
| `<qp>\qp\` | - QP/C root directory (`<qp>\qpcpp` for QP/C++) |
| `+--include\` | - QP platform-independent header files |
| `++qk.h` | - QK platform-independent interface |
| `++...` | |
| `+--qk\` | - QK preemptive kernel |
| `++source\` | - QK platform-independent source code (*.c_files) |
| `++qk_pkg.h` | - internal, interface for the QK implementation |
| `++qk.c` | - definition of QK_getVersion() and QK_active_start() |
| `++qk_sched.c` | - definition of QK_schedule_() |
| `++qk_mutex.c` | - definition of QK_mutexLock()/QK_mutexUnlock() |
| `++qk_ext.c` | - definition of QK_scheduleExt_() |
| `+--lint\` | - QK options for lint |
| `++opt_qk.lint` | - PC-lint options for linting QK |
| `+--ports\` | - Platform-specific QP ports |
| `++80x86\` | - Ports to the 80x86 processor |
| `++qk\` | - Ports to the QK preemptive kernel |
| `++tcp101\` | - Ports with the Turbo C++ 1.01 compiler |
| `++-1\` | - Ports using the Large memory model |
| `++dbg\` | - Debug build |
| `++qf.lib` | - QF library |
| `++qep.lib` | - QEP library |
| `++rel\` | - Release build |
| `++spy\` | - Spy build (with software instrumentation) |
| `++make.bat` | - batch script for building the QP libraries |
| `++qep_port.h` | - QEP platform-dependent include file |
| `++qf_port.h` | - QF platform-dependent include file |
| `++qk_port.h` | - QK platform-dependent include file |
| `++qs_port.h` | - QS platform-dependent include file |
| `++qp_port.h` | - QP platform-dependent include file |
| `++cortex-m3\` | - Ports to the Cortex-M3 processor |