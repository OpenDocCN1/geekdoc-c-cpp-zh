# "Local Variables" Project

The project for this chapter can be downloaded from:

http://patterndiagnostics.com/Training/PFWDD/x64/Chapter10/LocalVariables.zip

The executable is located in LocalVariables\Debug subfolder. We load it into WinDbg and disassemble its main function.

First we load LocalVariables.exe using File\Open Executable... menu option in WinDbg and get the following output:

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 AMD64
Copyright (c) Microsoft Corporation. All rights reserved.

CommandLine: C:\PFWDDR\x64\Chapter10\LocalVariables\Debug\LocalVariables.exe
Symbol search path is: *** Invalid ***
**********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00000001`40000000 00000001`4008c000 LocalVariables.exe
ModLoad: 00000000`77140000 00000000`772e9000 ntdll.dll
ModLoad: 00000000`76f20000 00000000`7793f000 C:\windows\system32\kernel32.dll
ModLoad: 0000007f`fd040000 0000007f`fd0ac000 C:\windows\system32\KERNELBASE.dll
(204d.23bc): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
ntdll!CsrSetPriorityClass+0x40:
00000000`771ecb70 cc int 3
```

We notice that Symbol search path is invalid and correct this by specifying a location where to put the required symbol files from Microsoft internet symbol server and then reloading symbols::

```
0:000> .symfix c:\mss
0:000> .reload
Reloading current modules
...
```