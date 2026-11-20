# Gcov

+   - Gcov is code coverage analysis tool
+   - can obtain basic statistics on how many times each line of code executes
+   - can be used as guide for improving efficiency of code or to discover untested parts of programs
+   - GCov is part of GCC
+   - can be used in conjunction with compiler from GCC or Clang
+   - in order to generate data for GCov, program being run must be properly instrumented
+   - compiler instruments code to: count number of times each line of code executes and write this information to data files upon program termination
+   - when program run, coverage data files generated
+   - coverage data files can then be processed and displayed with Gcov
+   - web site: https://gcc.gnu.org/onlinedocs/gcc/Gcov.html