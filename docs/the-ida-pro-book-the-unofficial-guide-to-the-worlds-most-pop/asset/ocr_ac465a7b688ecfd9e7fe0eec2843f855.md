```
```
❶ UPX1:004088A1    mov    [ebx], eax        ; Save to import table
   UPX1:004088A3    add    ebx, 4
```
```

The instruction at address 004088A1h ❶ is responsible for storing function addresses into the import table as it is reconstructed. x86emu provides an automated facility for naming each import table entry provided that an instruction such as this can be identified. The emulator terms such an instruction an *import address save point*, and you may designate an address such as using the Emulate ▶ Windows ▶ Set Import Address Save Point menu option. This designation must be made before the instruction is emulated in order for this functionality to work. Following designation, each time the instruction is emulated, the emulator will perform a lookup to determine what function is referenced by the data being written and then name the address being written using the name of the imported function. In the UPX example, making no effort to clean up the import table would yield the (partial) import table shown here:

|  |  |
| --- | --- |
| UPX0:00406270 | dd 7C81CDDAh |
| UPX0:00406274 | dd 7C80C058h |
| UPX0:00406278 | dd 7C80DDF5h |
| UPX0:0040627C | dd 7C8098EBh |

However, the automated naming that is performed when an import address save point is designated yields the following automatically generated (partial) import table.

```
```
UPX0:00406270 ; void __stdcall ExitProcess(UINT uExitCode)
UPX0:00406270 ExitProcess    dd 7C81CDDAh        ; DATA XREF: j_ExitProcess↑r
UPX0:00406274 void __stdcall ExitThread(DWORD dwExitCode)
UPX0:00406274 ExitThread     dd 7C80C058h        ; DATA XREF: j_ExitThread↑r
UPX0:00406278 ; HANDLE __stdcall GetCurrentProcess()
UPX0:00406278 GetCurrentProcess dd 7C80DDF5h       ; DATA XREF: j_GetCurrentProcess↑r
UPX0:0040627C ; HANDLE __stdcall GetCurrentThread()
UPX0:0040627C GetCurrentThread dd 7C8098EBh       ; DATA XREF: j_GetCurrentThread↑r
```
```

With the import table reconstructed in this manner, IDA is able to properly annotate calls to library functions using parameter-type information extracted from its type libraries, and the overall quality of the disassembly is significantly enhanced.

# ## Additional x86emu Features

The emulator contains several additional features that you may find useful. The following list details some of these capabilities.

+   - **File ▶ Dump** This menu option allows the user to specify a range of database addresses to be dumped to a file. By default, the range extends from the current cursor location to the maximum virtual address present in the database.