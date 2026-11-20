# Defining Macros

+   - can define macros using `#define` directive
+   - syntax:
+     `#define name value`
+   - `name` is name of macro and `value` is value of macro
+   - example:
+     `#define DEBUG_LEVEL 10`
+   - macros can also take arguments
+   - generally, macros should be avoided when possible (i.e., when other better mechanisms are available to achieve desired effect)
+   - for example, although macros can be used as way to accomplish inlining of functions, such usage should be avoided since language mechanism exists for specifying inline functions