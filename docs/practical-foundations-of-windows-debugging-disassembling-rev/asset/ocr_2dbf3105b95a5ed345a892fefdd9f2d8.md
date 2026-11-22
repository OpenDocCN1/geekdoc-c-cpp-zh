```
Command:
ModLoad: 00000000`77140000 00000000`772e9000   ntdll.dll
ModLoad: 00000000`76f20000 00000000`770f3000   C:\windows\system32\kernel32.dll
ModLoad: 00000000`fd040000 00000000`fd04c000   C:\windows\system32\KERNELBASE.dll
(22e0.2390): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found.  Defaulted to export symbols for ntdll.dll -
ntdll!LdrpDoDebuggerBreak+0x30:
000007fe`fd77ec70 cc              int     3
0:000> .symfix c:\syms
0:000> .reload
0:000> uf main
Reloading current modules
...
No *.pdb files found at C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\Visuali:
ntdll!LdrpDoDebuggerBreak+0x30:
*** WARNING: Unable to verify checksum for ArithmeticProjectC.exe
0:000> g
Breakpoint 0 hit
ArithmeticProjectC!main:
00000001`40001010 4889542410        mov     qword ptr [rsp+10h],rdx ss:00000000`0012fec8=00000000`40001010
00000001`40001015 4889542418        mov     qword ptr [rsp+18h],rdx
4 00000001`40001015 894c2408        mov     dword ptr [rsp+8],ecx
5 00000001`40001019 57              push    rdi
4 00000001`4000101a 4883ec20        sub     rsp,20h
5 00000001`4000101e 488b0500000000  mov     rax,qword ptr [ArithmeticProjectC!__imp_printf (00000001`40005020)]
7 00000001`40001025 488b0500000000  mov     rax,qword ptr [ArithmeticProjectC!__imp_printf (00000001`40005020)]
8 00000001`4000102c ff1500000000    call    qword ptr [ArithmeticProjectC!__imp_printf (00000001`40005000)]
9 00000001`40001032 8b05d0c08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
9 00000001`40001038 8b0d00000000    mov     ecx,dword ptr [ArithmeticProjectC!g (00000001`40008040)]
9 00000001`4000103e 8b05d0c08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
11 00000001`40001044 8b05dac08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
11 00000001`4000104a 8b0d00000000    mov     ecx,dword ptr [ArithmeticProjectC!g (00000001`40008040)]
11 00000001`40001050 8b05dac08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
13 00000001`40001053 0fb65c0c0800    movzx   edx,byte ptr [ArithmeticProjectC!g (00000001`400080c0)]
13 00000001`4000105a 0fb65c0c0800    movzx   edx,byte ptr [ArithmeticProjectC!g (00000001`400080c0)]
14 00000001`40001061 33db            xor     ebx,ebx
15 00000001`40001063 8b05dac08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
15 00000001`40001069 c3              ret
16 00000001`40001069 c3              ret
asm_no_code_byte
```