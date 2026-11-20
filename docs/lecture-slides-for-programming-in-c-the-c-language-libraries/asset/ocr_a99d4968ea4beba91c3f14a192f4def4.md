# double_free.cpp

```
1 int main() {
2   int* p = new int[16];
3   delete[] p;
4   delete[] p;
5 }
```

# program output (truncated):

```
=================================================================
==3358==ERROR: AddressSanitizer: attempting double-free on 0x606000000020 in
thread T0:
    #0 0x7fdc05ed8e70 in operator delete[](void*) .../.../.../src/libsanitizer/
asan/asan_new_delete.cc:128
    #1 0x4007b9 in main double_free.cpp:4
    #2 0x7fdc051befdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #3 0x4006e8 (double_free+0x4006e8)
0x606000000020 is located 0 bytes inside of 64-byte region [0x606000000020,0
x606000000060)
freed by thread T0 here:
    #0 0x7fdc05ed8e70 in operator delete[](void*) .../.../.../src/libsanitizer/
asan/asan_new_delete.cc:128
    #1 0x4007b1 in main double_free.cpp:3
previously allocated by thread T0 here:
    #0 0x7fdc05ed8170 in operator new[](unsigned long) .../.../.../src/
libsanitizer/asan/asan_new_delete.cc:82
    #1 0x4007a1 in main double_free.cpp:2
SUMMARY: AddressSanitizer: double-free .../.../.../src/libsanitizer/asan/
asan_new_delete.cc:128 in operator delete[](void*)
```