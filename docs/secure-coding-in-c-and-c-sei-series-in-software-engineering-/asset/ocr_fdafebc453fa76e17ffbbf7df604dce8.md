```
01 bool UAdd(size_t a, size_t b, size_t *r) {
02   __asm {
03     mov eax, dword ptr [a]
04     add eax, dword ptr [b]
05     mov ecx, dword ptr [r]
06     mov dword ptr [ecx], eax
07     jc short j1
08     mov al, 1 // 1 is success
09     jmp short j2
10 j1:
11     xor al, al // 0 is failure
12 j2:
13   };
14 }
```