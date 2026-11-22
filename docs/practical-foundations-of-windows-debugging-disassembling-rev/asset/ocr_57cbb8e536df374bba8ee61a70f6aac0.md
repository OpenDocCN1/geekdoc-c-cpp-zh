Next we put a breakpoint at our main C++ function as shown in Picture x86.2.5 to allow the program execution to stop at that point and give us a chance to inspect memory and registers. Symbolic names/function names like “main” can be used instead of memory locations of the code when symbol file is loaded into WinDbg. This is one useful aspect of a symbol file: we can refer to a function name instead of identifying where the function code resides in the memory. Since the ArithmeticProjectC executable module is not loaded yet, we specify the fully qualified name in module/function format (ArithmeticProjectC!main):

![](bbox=[0.11, 0.23, 0.89, 0.79])

Picture x86.2.5