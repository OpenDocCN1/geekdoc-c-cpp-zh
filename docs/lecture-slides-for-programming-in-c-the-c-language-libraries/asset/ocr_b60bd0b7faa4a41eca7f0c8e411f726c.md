use_after_scope.cpp

```
#include <iostream>
int main() {
    int* p;
    {int x = 0; p = &x;}
    std::cout << *p << '\n';
}
```

program output (truncated):

```
==================
==3367==ERROR: AddressSanitizer: stack-use-after-scope on address 0x7ffe1d6a6c40
    at pc 0x000000400b6b bp 0x7ffe1d6a6c10 sp 0x7ffe1d6a6c08
READ of size 4 at 0x7ffe1d6a6c40 thread T0
    #0 0x400b6a in main use_after_scope.cpp:5
    #1 0x7fea2e596fdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x400a58 (use_after_scope+0x400a58)
Address 0x7ffe1d6a6c40 is located in stack of thread T0 at offset 32 in frame
    #0 0x400b16 in main use_after_scope.cpp:2
  This frame has 1 object(s):
    [32, 36) 'x' <== Memory access at offset 32 is inside this variable
HINT: this may be a false positive if your program uses some custom stack unwind
  mechanism or swapcontext
  (longjmp and C++ exceptions *are* supported)
SUMMARY: AddressSanitizer: stack-use-after-scope use_after_scope.cpp:5 in main
Shadow bytes around the buggy address:
```