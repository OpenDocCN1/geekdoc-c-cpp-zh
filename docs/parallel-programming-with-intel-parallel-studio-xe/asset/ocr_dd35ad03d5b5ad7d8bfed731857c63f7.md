# Stage 1. An instrumented version of the application is built.

![](bbox=[0.45, 0.1, 0.7, 0.22])

![](bbox=[0.15, 0.25, 0.35, 0.32])

# Stage 2. The instrumented application is run. This step can be repeated with different test data, producing multiple .dyn files.

# Stage 3. An optimized version of the application is built.

![](bbox=[0.45, 0.34, 0.7, 0.45])

# FIGURE 2-5: The three stages of PGO

PGO improves application performance by:

+   - Reorganizing code layout
+   - Reducing instruction-cache problems
+   - Shrinking code size
+   - Reducing branch mispredictions

# Cilk Plus

Cilk Plus is an extension to C/C++ to support parallelism. Using just three new keywords, Cilk Plus is one of the easiest ways to add parallelism to a program. With Cilk Plus you express parallel intent, rather than parallel control.

Cilk Plus has the following key features:

+   - Keywords
+   - Reducers
+   - Array notations
+   - Elemental functions
+   - SIMD pragma