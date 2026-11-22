Debuggers help developers to solve such software issues in real time by following, examining, and modifying a program’s runtime execution. Intel Parallel Studio XE has a debugger dedicated to debugging the parallel features of your program. The debugger has two variants:

+   - Intel Parallel Debugger Extension (PDE) — A Windows plug-in to Visual Studio
+   - Intel Debugger (IDB) — A Linux Eclipse-based standalone debugger

> This chapter uses the term Intel Debugger (or simply debugger) to refer to both the Windows version and the Linux version. Where comments refer to a particular version, the chapter uses the terms PDE-Windows and IDB-Linux.

The debugger enables you to:

+   - Identify data races in Cilk, OpenMP, and native (WIN32 and POSIX) threaded programs.
+   - Investigate a program’s parallel behavior, by checking that the parallelized version runs the same way as the serial version.
+   - Filter out data race events that are of no interest.
+   - Detect events from a defined “focus” region.
+   - Serialize a threaded region to compare serial and parallel execution.
+   - Display OpenMP tasks, locks and barriers, call stack, and task hierarchy.
+   - Display Cilk Plus call stacks (PDE-Windows only).

In addition, the IDB-Linux version, which is a fully featured symbolic debugger, helps programmers to:

+   - Debug programs.
+   - Disassemble and examine machine code and examine machine register values.
+   - Debug programs with shared libraries.
+   - Debug multithreaded applications.

This chapter concentrates on the parallel debugging features that are common to both PDE-Windows and IDB-Linux.

> To use the Intel parallel debugging features, your code must be built with the Intel compiler.

# The Parallel Debugger Workflow

You can use the debugger in two ways:

+   - Curative — To fix errors and problems
+   - Preventative — To ensure a program runs as you expect