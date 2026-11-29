The net result of the import table reconstruction process is usually a table of function addresses, none of which have much meaning in a static analysis context. If we take a memory snapshot of a process, the best we are likely to come up with is something like the following partial listing:

```
```
UPX1:0040A000 dword_40A000    dd 7C812F1Dh        ; DATA XREF: start+1↓o
UPX1:0040A004 dword_40A004    dd 7C91043Dh        ; DATA XREF: sub_403BF3+68↑r
UPX1:0040A004                                        ; sub_405F0B+2B4↑r ...
UPX1:0040A008                    dd 7C812ADEh
UPX1:0040A00C dword_40A00C    dd 7C910504h        ; DATA XREF: sub_40621F+5D↑r
UPX1:0040A00C                                        ; sub_4070E8+F↑r ...
UPX1:0040A010                    dd 7C80ABC1h
UPX1:0040A014 dword_40A014    dd 7C901005h        ; DATA XREF: sub_401564+34↑r
UPX1:0040A014                                        ; sub_4015A0+27↑r ...
```
```

This block of data depicts a number of 4-byte values, all in close proximity to one another and referenced from various locations within the program. The problem is that these values, such as 7C812F10h, represent addresses of library functions as they were mapped in the process we were debugging. Within the code section of the program itself, we would see function calls similar to the following:

```
```
UPX0:00403C5B               ❶call    ds:dword_40A004
UPX0:00403C61                test    eax, eax
UPX0:00403C63                jnz     short loc_403C7B
UPX0:00403C65               ❷call    sub_40203F
UPX0:00403C6A                mov     esi, eax
UPX0:00403C6C               ❸call    ds:dword_40A058
```
```

Note that two of the function calls, ❶ and ❷ refer to the contents of the reconstructed import table, while a third function call ❸ refers to a function whose body is present in the database. In an ideal world, each entry in the reconstructed import table would be named after the function whose address it contains.

This problem is best addressed before taking a memory snapshot of the de-obfuscated process. As shown in the next listing, if we view the same memory range from within the debugger, we get an entirely different picture. Since the debugger has access to the memory regions in which each referenced function lies, the debugger is able to display addresses (such as 7C812F1Dh) as their corresponding symbolic names (in this case kernel32_GetCommandLineA).

```
```
UPX1:0040A000 off_40A000 dd offset kernel32_GetCommandLineA ; DATA XREF: UPX0:loc_40128F↑r
UPX1:0040A000                                        ; start+1↓o
UPX1:0040A004 off_40A004 dd offset ntdll_RtlFreeHeap    ; DATA XREF: UPX0:004011E4↑r
UPX1:0040A004                                        ; UPX0:0040120A↑r ...
UPX1:0040A008 off_40A008 dd offset kernel32_GetVersionExA ; DATA XREF: UPX0:004012D4↑r
UPX1:0040A00C dd offset ntdll_RtlAllocateHeap          ; DATA XREF: UPX0:004011B3↑r
UPX1:0040A00C                                        ; sub_405E98+4D↑r ...
UPX1:0040A010 off_40A010 dd offset kernel32_GetProcessHeap ; DATA XREF: UPX0:004011AA↑r
```
```