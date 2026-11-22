# Project Disassembled Code with Comments

Here is commented code disassembly of main and arithmetic functions from Debug version of FunctionParameters.exe done by uf WinDbg command with memory addresses and codes removed for visual clarity.

```
FunctionParameters!main:

mov qword ptr [rsp+10h],rdx ; saving main function parameters on stack
mov dword ptr [rsp+8],ecx ;
push rdi ; saving RDI that might be used outside
sub rsp,30h ; stack frame for variables and parameters
mov rdi,rsp ; the lowest address of stack frame
mov rcx,0Ch ; filling stack frame with 0xCC
mov eax,0CCCCCCCCh ;
rep stos dword ptr [rdi] ;
mov ecx,dword ptr [rsp+40h] ; redundant (not used)
mov edx,1 ; second parameter
mov ecx,1 ; first parameter
call FunctionParameters!ILT+5(?arithmeticY@@YAHZZ) (00000001`4000100a)
mov dword ptr [rsp+20h],eax ; save result to local variable
xor eax,eax ; return value (0)
add rsp,30h ; restoring previous stack frame
pop rdi ; restoring RDI register
ret ; return 0
```