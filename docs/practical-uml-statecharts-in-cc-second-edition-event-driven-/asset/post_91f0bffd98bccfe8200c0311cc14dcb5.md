
The QP port you are using is determined by the directory branch in which the `qf_port.h` header file and the QF library file are located. Listing 8.1 in Section 8.1.3 shows some examples of such port directories. Typically you need to instruct the C/C++ compiler to include header files from the specific QP port directory and also from the platform-independent include directory `<qp>/qcp/include`. I strongly discourage hardcoding full pathnames of the include files in your source code. You should simply include the QP port header file (`#include "qf_port.h"`) without any path. Then you specify to the compiler to search the QP port directory for include files, typically through the `-I` option.

![](img/7492738fd56bd2632c3f3134e0cf0873_424_0.png)

Figure 8.1: Building a QP-based application.

### 8.1.2 Building QP Libraries

Figure 8.2 illustrates the steps required to build the QF library. The process of building other QP components, such as QEP or QK, is essentially identical.

The key point of the design is that all platform-independent QF source files include the same qf_port.h header file as the application source files (see Figure 8.2). At this point you can clearly see that the PAL plays the dual role of facilitating the porting of QP as well as using it in the applications.

![](img/7492738fd56bd2632c3f3134e0cf0873_425_0.png)

Figure 8.2: Building the QF library.

Figure 8.2 also shows that every QP component, such as QF, can contain a platform-specific source file (qf_port.c in this case). The platform-specific source file is optional and many ports don't require it.

### 8.1.3 Directories and Files

The PAL uses a consistent directory structure that allows you to find the QP port to a given CPU, operating system, and compiler quite easily. Listing 8.1 shows the platform-specific QP code organization.

### Listing 8.1 Platform-specific QP code organization

```
(1) qpc\ - QP/C root directory (qpcp\ for QP/C++)
(2) +--ports\ - Platform-specific QP ports
(3) | +--80x86\ - Ports to the 80x86 processor
(4) | +--dos\ - Ports to DOS with the "vanilla" cooperative kernel
(5) | +--tcp101\ - Ports with the Turbo C++ v.1.01 compiler
(6) | +--l\ - Ports using the large memory model
(7) | +--dbg\ - Debug build
(8) | +--qf.lib - QF library
(9) | +--qep.lib - QEP library
(10) | +--rel\ - Release build
(11) | +--spy\ - Spy build (with software instrumentation)
(12) | +--make.bat - batch script for building the QP libraries
    | +--qep_port.h - QEP platform-dependent include file
    | +--qf_port.h - QF platform-dependent include file
    | +--qs_port.h - QS platform-dependent include file
    +--qk\ - Ports to the QK preemptive kernel
    ...
    +--ucos2\ - Ports to the uC/OS-II RTOS
    +--tcp101\ - Ports with the Turbo C++ 1.01 compiler
    +--l\ - Ports using the large memory model
(13) | +--ucos2\86\ - Port uC/OS-II v2.86 object code and header files
    | +--src\ - Platform-specific source files
(14) | +--qf_port.c - QF port to uC/OS-II source file
    | +--...
    +--linux\ - Ports to the Linux operating system (POSIX)
    +--gnu\ - Ports to the GNU compiler
    | +--src\ - Port-specific source files
(15) | +--qf_port.c - QF port to Linux source file
    | +--...
    +--m3\ - Ports to the Cortex-M3 processor
    +--vanilla\ - Ports to the "vanilla" cooperative kernel
    +--iar\ - Ports with the IAR compiler
    | +--dbg\ - Debug build
    | +--rel\ - Release build
    | +--spy\ - Spy build (with software instrumentation)
    | +--make.bat - batch script for building QP libraries
    | +--qep_port.h - QEP platform-dependent include file
    | +--qf_port.h - QF platform-dependent include file
    | +--qs_port.h - QS platform-dependent include file
    | +--...
| | +--qk\ - Ports to the QK preemptive kernel
| | +--.iar\ - Ports with the IAR compiler
| | +--... - Ports to other CPUs

(16) +--examples\ - Platform-specific QP examples
| | +--80x86\ - Examples for the 80x86 processor
| | +--dos\ - Examples for DOS with the "vanilla" cooperative kernel
| | +--tcp101\ - Examples with the Turbo C++ v.1.01 compiler
| | +--l\ - Examples using the Large memory model

(17) +--dpb\ - DPB example
| | +--dpb\ - DPB example
| | +--dpb.exe - Debug build
| | +--rel\ - Release build
| | +--dpb.exe - Release executable
| | +--spy\ - Spy build (with software instrumentation)
| | +--dpb.exe - Spy executable
| | +--DPB_DBG.MJ - Turbo C++ project to build the Debug version
| | +--game\ - "Fly 'n' Shoot" game example

(18) +--cortex-m3\ - Examples for the Cortex-M3 processor
| | +--vanilla\ - Examples for the "vanilla" cooperative kernel
| | +--iar\ - Examples with the IAR compiler
| | +--dpb\ - DPB example
| | +--game\ - "Fly 'n' Shoot" game example
| | +--... - Other examples
| | +--... - Examples for other CPUs

(19) +--include\ - Platform independent QP header files
| | +--qep.h - QEP platform-independent interface
| | +--qf.h - QF platform-independent interface
| | +--qk.h - QK platform-independent interface
| | +--qs.h - QS platform-independent interface
| | +--... - Other platform-independent QP header files

(20) +--qep\ - QEP event processor
| | +--source\ - QEP platform-independent source code (*.C files)
| | +--... - ...

(21) +--qf\ - QF real-time framework
| | +--source\ - QF platform-independent source code (*.C files)
| | +--... - ...

(22) +--qk\ - QK preemptive kernel
| | +--source\ - QK platform-independent source code (*.C files)
| | +--... - ...

(23) +--qs\ - QS software tracing
| | +--source\ - QS platform-independent source code (*.C files)
| | +--... - ...
```

- (1) Every QP version such as QP/C and QP/C++ resides in the separate directory branch, called henceforth the QP Root Directory. The essential element of the design is that the QP Root Directory can be “plugged into” any branch of a hierarchical file system and you can move the QP Root Directory around, or even have multiple versions of the QP Root Directories. You can also freely choose the name of the QP Root Directory, although I recommend the directory names <qp>\qp\c\ for QP/C and <qp>\qp\cpp\ for QP/C++. The ability to relocate the QP Root Directory means that only relative paths should be used in the Makefiles, build scripts, workspaces, or project files.

- (2) The directory `ports\` contains platform-specific header files and libraries to be used by QP applications. This directory structure is the most complicated because of the large number of choices available, such as CPU architectures, compilers, operating systems, and compiler options. Each of those choices is represented as a separate level of nesting in a hierarchical directory tree, so each dimension in the multidimensional space of options can be extended independently from the others. In addition, the directory branch for each port is individually customizable, so each branch can represent only choices relevant for a given CPU, operating system, compiler, etc.

- (3) I’ve decided to put the CPU architecture as the first level of nesting within the `ports\` directory. Examples of CPU architectures are 80x86, Cortex-M3, ARM, AVR, MSP430, and M16C. Note that a separate directory is needed whenever the CPU architecture is significantly different. For example, even though the traditional ARM and the new ARM Cortex-M3 are related, the differences are significant enough to require a separate directory branch for ARM and Cortex-M3.

- (4) The second level of nesting under the CPU architecture is the operating system used. For example, in the 80x86 architecture, QP can operate under DOS (with the “vanilla” cooperative kernel), under the QK preemptive kernel, under the µC/OS-II RTOS, or under Linux (and perhaps other OSs such as Win32).

> **NOTE**
>
> The ordering of directory levels reflects the embedded focus in the QF design. In most standalone QF applications the CPU architecture is typically more important than the RTOS/OS. For general-purpose operating systems such as Linux, the reversed order (operating system at a higher level than the CPU architecture) would perhaps feel more natural.
