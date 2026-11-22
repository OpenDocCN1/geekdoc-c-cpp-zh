# Note: Code Section

Recall that in Chapter x64.6 we discussed .data section where program data is put. The program code is put into .text section.

ldh WinDbg command lists various program sections and their information:

```
0:000> ldh MemoryPointers

File Type: EXECUTABLE IMAGE
FILE HEADER VALUES
  8664 machine (X64)
  3 number of sections

4A6B1D5A time date stamp Sat Jul 25 15:57:30 2009

  0 file pointer to symbol table
  0 number of symbols
F0 size of optional header
23 characteristics
    Relocations stripped
    Executable
    App can handle >2gb addresses

OPTIONAL HEADER VALUES
  20B magic #
  8.00 linker version
1200 size of code
  600 size of initialized data
  0 size of uninitialized data
1005 address of entry point
1000 base of code
---- new ----

0000000140000000 image base
1000 section alignment
200 file alignment
  3 subsystem (Windows CUI)
4.00 operating system version
0.00 image version
5.02 subsystem version
5000 size of image
```