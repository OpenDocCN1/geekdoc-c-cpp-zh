+   * Emphasis on multicore programming (undergraduate):
+       * Chapter 1: Flynn's taxonomy, contemporary multicore machines, performance metrics. Sections 1.1–1.5.
+       * Chapter 2: Design, PCAM methodology, decomposition patterns, program structure patterns. Sections 2.1–2.5.
+       * Chapter 3: Threads, semaphores, monitors. Sections 3.1–3.10.
+       * Chapter 8: OpenMP basics, work-sharing constructs, correctness and performance issues. Sections 8.1–8.9 and 8.12.
+       * Chapter 6: CUDA programming model, memory hierarchy, GPU-specific optimizations. Sections 6.1–6.10.
+       * Chapter 10: Thrust basics. Sections 10.1–10.5

+   * Advanced multicore programming:
+       * Chapter 1: Flynn's taxonomy, contemporary multicore machines, performance metrics. Sections 1.1–1.5.
+       * Chapter 2: Design, PCAM methodology, decomposition patterns, program structure patterns. Sections 2.1–2.5.
+       * Chapter 3: Threads, semaphores, monitors, advanced thread management. Sections 3.1–3.13.
+       * Chapter 4: Parallel data structures, lock-based and lock-free design approaches. Sections 4.1–4.3.
+       * Chapter 5: MPI, point-to-point communications, collective operations, object/structure communications, debugging and profiling. Sections 5.1–5.12, 5.16–5.18, 5.21–5.22, and 5.25.
+       * Chapter 6: CUDA programming model, memory hierarchy, GPU-specific optimizations. Sections 6.1–6.15.
+       * Chapter 8: OpenMP basics, work-sharing constructs, correctness and performance issues. Sections 8.1–8.14.
+       * Chapter 11: Load balancing, “divisible load theory”-based partitioning. Sections 11.1–11.5.

Also, if FPGAs or other non-NVIDIA accelerators are targeted, Chapter 7 on OpenCL can replace Chapter 6 on CUDA.

# Software and hardware requirements

The book examples have been developed and tested on Ubuntu Linux. All the software used throughout the book is available in free or open source form. These include:

+   * GNU C/C++ Compiler Suite 9.x (for CUDA compatibility) and 10.x (for OpenMP 5.0 compatibility)
+   * OpenMP 4.x
+   * Nvidia's CUDA SDK 11.x (includes Thrust)
+   * Qt 5.x library