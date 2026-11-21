# # Lambdas as Return Values

```
```cpp
auto getFunc(int par) {
    return [par](int x) { return -x - par; };
}

void foo() {
    getFunc(200)();
}

mov     eax, DWORD PTR [rip+0x2e8b]
    test    eax, eax
    je      .LBB0_1
# BB#0:
    mov     eax, DWORD PTR [rip+0x2e86]
    call    *%rax
.LBB0_1:
    add     rsp, 8
    ret
getFunc(int):
    push    rax
    mov     DWORD PTR [rsp], edi
    mov     eax, DWORD PTR [rsp]
    mov     DWORD PTR [rsp+4], eax
    mov     DWORD PTR [rsp], 0
    jmp     .LBB1_1
.LBB1_2:
    add     DWORD PTR [rsp], 1
.LBB1_1:
    cmp     DWORD PTR [rsp], 199
    jle     .LBB1_2
    mov     eax, DWORD PTR [rsp]
    pop     rcx
    ret
```
```

It is possible to return lambdas and thus mimic the so-called currying feature of functional programming.

The code example and the corresponding assembly language:

```
```cpp
auto getFunc(int par)
{
    return [par](int x) { return -x - par; };
}

void foo()
{
    getFunc(200)(16);
}
```
```