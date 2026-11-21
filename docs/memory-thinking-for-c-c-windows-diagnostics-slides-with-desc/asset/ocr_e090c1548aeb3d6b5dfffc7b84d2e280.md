# std::function Lambda Parameters

```
int apply4(int arg, std::function<int(int)> f) {
    return f(arg);
}

void foo() {
    int b{0};
    apply4(100, [=](int x) -> int { return -x; });
}

mov    eax, [rip+0x1fe7], 0
lea    rax,[rip+0x1fe7]
mov    qword ptr [rip+0x1fe7], rax
mov    rcx,[rip+0x1fe7]
mov    rdx,[rip+0x1fe7]
mov    r8,[rip+0x1fe7]
mov    r9,[rip+0x1fe7]
mov    r10,[rip+0x1fe7]
mov    r11,[rip+0x1fe7]
mov    r12,[rip+0x1fe7]
mov    r13,[rip+0x1fe7]
mov    r14,[rip+0x1fe7]
mov    r15,[rip+0x1fe7]
mov    rdi,[rip+0x1fe7]
mov    rsi,[rip+0x1fe7]
mov    rbp,[rip+0x1fe7]
mov    rsp,[rip+0x1fe7]
mov    rbx,[rip+0x1fe7]
call    qword ptr [rip+0x1fe7]
mov    qword ptr [rip+0x1fe7], rax
add    rsp, 8
ret
call    apply4
```

To allow passing lambdas to capture context, we can use `std::function`.

The code example and the corresponding assembly language:

```
int apply4(int arg, std::function<int(int)> f)
{
    return f(arg);
}

void foo()
{
    int b{0};
    apply4(100, [=](int x) -> int { return -x; });
}
```