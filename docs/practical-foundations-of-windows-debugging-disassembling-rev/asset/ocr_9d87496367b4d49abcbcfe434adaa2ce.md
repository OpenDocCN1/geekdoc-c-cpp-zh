We can directly translate it to bare assembly code we used in the previous chapter and put corresponding pseudo-code in comments:

```
mov dword ptr [a], 1           ; [a] := 1
mov dword ptr [b], 1           ; [b] := 1
mov eax, dword ptr [a]         ; [b] := [b] + [a]
mov ecx, dword ptr [b]         ;
add ecx, eax                   ;
mov eax, ecx                   ;
mov dword ptr [b], eax         ;
mov eax, dword ptr [a]         ; [a] := [a] + 1
add eax, 1                     ;
mov dword ptr [a], eax         ;
mov eax, dword ptr [a]         ; [b] := [b] * [a]
imul eax, dword ptr [b]        ;
mov dword ptr [b], eax         ;
```