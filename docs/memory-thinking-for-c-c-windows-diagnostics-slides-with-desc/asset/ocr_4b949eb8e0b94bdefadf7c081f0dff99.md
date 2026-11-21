# # Memory Store Instructions

+   - Opcode PTR [DST+Offset], SRC
+   - Opcode DST|SRC

# ## Examples:

```
mov qword ptr [rbp-20h], rcx ; 64-bit value at address RBP-0x20
    ; * RCX
mov byte ptr [9], 1        ; 8-bit value at address 9 + 1
push rsi                   ; RSP = RSP - 8
    ; value at address RSP = RSI
inc dword ptr [rcx]        ; 32-bit value at address RCX =
    ; 1 + 32-bit value at address RCX
```

Storing is similar to loading.