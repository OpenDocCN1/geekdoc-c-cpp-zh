# Replacing Annotations

Once you are satisfied with the results of the Suitability and Correctness Reports, the final step is to change the annotations in the source code to real parallel programming constructs. You can choose these from the family of parallel models that are supported by Parallel Composer, as discussed in Chapter 7, "Implementing Parallelism." The process is not automatic; you are responsible for making the changes by hand and fixing the potential correctness issues identified in the report.

> You can find more details about Advisor in Chapter 10, "Parallel Advisor-Driven Design."

# INTEL PARALLEL COMPOSER XE

Intel Parallel Composer XE contains the following:

+   - An optimizing C/C++ and Fortran compiler
+   - A collection of threading and optimization libraries
+     - Threading Building Blocks (TBB)
+     - Integrated Performance Primitives (IPP)
+     - Math Kernel Library (MKL)
+   - Debugging tools
+     - Parallel Debugger Extension (PDE) for Windows
+     - Intel Debugger (IDB) for Linux

# Intel C/C++ Optimizing Compiler

The C/C++ is a direct replacement for the Microsoft compiler and the GNU GCC compiler, and is used to create optimized code. Together, the compiler and libraries support Intel's family of parallel models, as mentioned in Chapter 1.

Table 2-2 lists some of the key features of the compiler (discussed in more detail in Chapter 4, "Producing Optimized Code," Chapter 5, "Writing Secure Code," and Chapter 7, "Implementing Parallelism").

| OPTIMIZATION | DESCRIPTION |
|---|---|
| Automatic optimization | Optimizes an application for speed or size. Use the /O1 option to optimize for size, /O2 to optimize for speed, and /O3 for a more aggressive speed optimization. |
| Interprocedural optimization (IPO) | Performs cross-file optimization (sometimes referred to as _global optimization_). |