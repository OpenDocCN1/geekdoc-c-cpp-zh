The debugger examines the value of RIP and the values on top of the stack and reconstructs this call stack:

```
func3
func2
func
```

The debugger gets address ranges corresponding to func, func2, and func3 from the so called symbol files, which have .PDB extension. This is why we previously used .symfix command to download necessary symbol files for our test programs. Downloaded projects also contain .PDB files corresponding to .EXE files to allow WinDbg debugger to understand the memory location of main function, for example.