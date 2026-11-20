# Clang Compiler and Vectorization

+   - Clang supports auto-vectorization
+   - Clang has two vectorizers:
+       1. loop vectorizer
+       2. superword-level parallelism (SLP) vectorizer
+   - loop vectorizer widens instructions in loops to operate on multiple consecutive iterations (i.e., performs loop vectorization)
+   - SLP vectorizer combines similar independent scalar instructions into vector instructions
+   - both loop and SLP vectorizers enabled by default for optimization level of at least 1 (where optimization level specified by -O option)
+   - Clang supports all non-offloading features of OpenMP 4.5 as of Clang 3.9