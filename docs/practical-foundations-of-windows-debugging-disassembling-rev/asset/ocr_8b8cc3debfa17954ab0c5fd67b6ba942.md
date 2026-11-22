# Stack Overflow

By default stack size is 1Mb (compiler dependent). This limit can be changed by linker /STACK option or done via Visual C++ project Linker \\ System options as shown in Picture x64.9.5.

![](bbox=[0.115, 0.185, 0.885, 0.575])

Picture x64.9.5

If a stack grows beyond the reserve limit, then stack overflow exception occurs (exception code C00000FD). This might be caused by an unlimited recursion or very deep recursion:

```
int func()
{
    func();
    return 0;
}
```