# Note: Code Section

Recall that in Chapter x86.6 we discussed .data section where the program data is put. The program code is put into the .text section.

Idh WinDbg command lists various program sections and their information:

```
0:000> ldh MemoryPointers

File Type: EXECUTABLE IMAGE
FILE HEADER VALUES
  14C machine (i386)
    6 number of sections

496F2C7D time date stamp Thu Jan 15 12:30:53 2009

    0 file pointer to symbol table
    0 number of symbols
  E0 size of optional header
  103 characteristics
        Relocations stripped
        Executable
        32 bit word machine

OPTIONAL HEADER VALUES
  10B magic #
    9.0 linker version
  56400 size of code
 16200 size of initialized data
    0 size of uninitialized data
 2BB72 address of entry point
  1000 base of code
---- new ----
00400000 image base
  1000 section alignment
  200 file alignment
    3 subsystem (Windows CUI)
  5.00 operating system version
  0.00 image version
  5.00 subsystem version
 99000 size of image
```