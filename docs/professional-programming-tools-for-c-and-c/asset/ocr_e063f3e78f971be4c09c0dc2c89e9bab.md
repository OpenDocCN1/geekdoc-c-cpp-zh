# # Quick Command-Line Backtrace

If your program crashes when you're not using an IDE, you can run e.g. GDB on the command line, and deliberately try to crash it again.

```
gdb ./my_program
(gdb) run
Program received signal SIGSEGV, Segmentation fault.
function_that_crashed () at .\main.c:6
6 int value = *ptr; // should crash here.
(gdb) bt
#0 function_that_crashed () at .\main.c:6
#1 0x0000000000401589 in some_intermediate_function () at .\main.c:11
#2 0x00000000004015a2 in main () at .\main.c:15
(gdb) q
```

If your program takes command line arguments, put them after 'run' in the GDB terminal.

```
gdb) run first_arg second_arg
```

The backtrace printed by the bt command gives the path taken through the program, with function names, file names, and line numbers, that lead up to the crash. This is often all you need to find a fail point in the code.

+   - You can also print the source code near the crash with list.
+   - And print the values of any in-scope variable with p my_variable_name.
+   - Within GDB, type help for more commands.
+   - Outside of GDB type man gdb to access the manual.