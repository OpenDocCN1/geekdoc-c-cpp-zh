```
01 _Bool add(int lhs, int rhs, int *sum) {
02   __asm {
03     mov eax, dword ptr [lhs]
04     add eax, dword ptr [rhs]
05     mov ecx, dword ptr [sum]
06     mov dword ptr [ecx], eax
07     jo short j1
08     mov al, 1 // 1 is success
09     jmp short j2
10   j1:
11     xor al, al // 0 is failure
12   j2:
13   };
14 }
```