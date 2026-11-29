Each VAD entry in the tree contains data about the virtual allocation including:

+   - start address
+   - end address
+   - committed size (o if reserved)
+   - protection info (Read, Write, etc.), which is actually outside the scope of this book.

If you look at the parameters of VirtualAlloc on the Microsoft developer network at HTTP://TINYURL.COM/VirtualALLOC, you can see how some of its parameters are used to build the VAD.

```
LPVOID WINAPI VirtualAlloc(
    __in_opt  LPVOID lpAddress,
    __in      SIZE_T dwSize,
    __in      DWORD flAllocationType,
    __in      DWORD flProtect);
```

# Listing 7.1: VirtualAlloc function prototype.

VirtualAlloc (Listing 7.1) takes the following parameters:

+   - lpAddress – virtual address
+   - size of allocation
+   - flAllocationType includes values:
+     - MEM_COMMIT
+     - MEM_RESERVE
+   - flProtect includes values:
+     - PAGE_READWRITE
+     - PAGE_READ.