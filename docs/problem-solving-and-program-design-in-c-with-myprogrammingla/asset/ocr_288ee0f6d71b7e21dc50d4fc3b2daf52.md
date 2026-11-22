> INTERPRETATION: Execution of a call to exit causes program termination from any point in a program. The return_value is used to indicate whether termination was brought on by some type of failure. A return_value of 0 means normal exit. In general, the use of exit(0); should be avoided in functions other than main since placing "normal" termination of a program in one of its function subprograms tends to diminish the readability of function main. The use of exit(1); should be reserved for terminating execution in cases where error recovery is not possible or not useful.

# EXERCISES FOR SECTION 12.5

# Self-Check

+   1. Why should you #include the header file of a library in the library's own implementation file?

# 12.6 Conditional Compilation

C's preprocessor recognizes commands that allow the user to select parts of a program to be compiled and parts to be omitted. This ability can be helpful in a variety of situations. For example, one can build in debugging print calls when writing a function and then include these statements in the compiled program only when they are needed. Inclusion of header files is another activity that may need to be done conditionally. For example, we might have two libraries, sp_one and sp_two, that both use a data type and operators of a third library, sp. The header files sp_one.h and sp_two.h would both have the directive #include "sp.h". However, if we wanted a program to use the facilities of both sp_one and sp_two, including both of their header files would lead to inclusion of sp.h twice, resulting in duplicate declarations of the data type defined in sp.h. Because C prohibits such duplicate declarations, we must be able to prevent this situation. A third case in which conditional compilation is very helpful is the design of a system for use on a variety of computers. Conditional compilation allows one to compile only the code appropriate for the current computer.

Figure 12.9 shows a recursive function containing printf calls to create a trace of its execution. Compilation of these statements depends on the value of the condition

```
defined (TRACE)
```