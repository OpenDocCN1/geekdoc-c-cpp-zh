# Disassembly of Optimized Executable (Release Configuration)

If we load LocalVariables.exe from Release project folder we would see very simple code that just returns 0:

```
0:000> uf main
LocalVariables!main [c:\wdf\localvariables\localvariables.cpp @ 2]:
  2 00401000 xor     eax,eax
  13 00401002 ret
```

Where is all the code we have seen in Debug version? It was optimized away by Visual C++ compiler because the results of our calculation are never used. Variables a and b are local to main function, and their values are not accessible outside when we return from the function.