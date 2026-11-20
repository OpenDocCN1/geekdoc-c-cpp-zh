# Memory Leaks

memory_leak.cpp

```
#include <iostream>
#include <cstring>
int main() {
    char* p = new char[1024];
    std::strcpy(p, "Hello, World!\\n");
    std::cout << p;
}
```

program output (truncated):

```
Hello, World!
========================================================================
==3362==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 1024 byte(s) in 1 object(s) allocated from:
    #0 0x7f7413651170 in operator new[](unsigned long) .../.../.../src/libsanitizer/asan/asan_new_delete.cc:82
    #1 0x400b51 in main memory_leak.cpp:4
SUMMARY: AddressSanitizer: 1024 byte(s) leaked in 1 allocation(s).
```