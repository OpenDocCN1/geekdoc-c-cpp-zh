+   - Invalid partial memory access
+   - Kernel resource leaks
+   - Memory leaks
+   - Uninitialized memory access
+   - Uninitialized partial memory access

Figures 2-12 and 2-13 show how the results are displayed.

![](bbox=[0.1, 0.28, 0.86, 0.6])

FIGURE 2-12: A threading error report in Inspector XE

Some errors that Inspector XE reports may be false positives — that is, they are not really errors but the tool thinks they are. Such errors can be added to a suppression file, and these errors are ignored in subsequent runs.

In addition to the GUI version of Inspector XE, a command-line version of Inspector is available, with the results displayed as text. You can also view the results generated from the command line in the graphical version of the tool.

> > You can read more about Inspector XE in Chapter 8, “Checking for Errors.”