# The Profile-Guided Optimization Steps

Carrying out PGO involves three steps, as shown in Figure 4-9.

![](bbox=[0.144, 0.182, 0.696, 0.447])

+   1. Compile your unoptimized code with PGO:
+       > Windows — icl /Qprof-gen prog.c
+       > Linux — icc -prof-gen prog.c

This instruments the code to collect profile information when run. This step automatically disables some optimizations if they are inadvertently left on.

+   2. Make multiple runs with different sets of typical data input; each run automatically produces a dynamic information (.dyn) file.

Each .dyn file is given a different name and resides by default in the release directory of the project.

The test data in the example runs must be representative of typical usage scenarios; otherwise, profile-guided feedback has the potential of harming the overall performance of the final executable. It is important that you directly remove unmerged files before the final build; otherwise, runs representing wrong data sets will be averaged and incorporated into the final feedback information used by the optimizations. For example, if you change your code during test runs, you need to remove any existing .dyn files before creating others with the new code.

+   3. Finally, switch on all your desired optimizations and do a feedback compile with PGO to produce a final PGO executable:
+       > Windows — icl /Qprof-use prog.c
+       > Linux — icc -prof-use prog.c

PGO uses the results of the test runs of the instrumented program to help apply the final optimizations when building the executable. For example, the compiler can decide whether a function is worth inlining by using the profile feedback information to establish how often the function is called.