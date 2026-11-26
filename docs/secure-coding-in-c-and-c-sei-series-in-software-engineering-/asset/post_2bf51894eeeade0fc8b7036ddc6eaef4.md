
The heap-based overflow exploit from Example 4.18 required that the overwritten address be executable. Although it is possible, it is often difficult to identify such an address. Another approach is to gain control by overwriting the address of an exception handler and subsequently triggering an exception.

Example 4.19 shows another program that is vulnerable to a heap-based overflow resulting from the strcpy() on line 8. This program is different from the vulnerable program shown in Example 4.18 in that there are no calls to HeapFree(). A heap is created on line 5, and a single chunk is allocated on line 7. At this time, the heap around h1 consists of a segment header, followed by the memory allocated for h1, followed by the segment trailer. When h1 is overwritten on line 8, the resulting overflow overwrites the segment trailer, including the LIST_ENTRY structure that points (forward and back) to the start of the free lists on FreeList[0]. In our previous exploit, we overwrote the pointers in the free list for chunks of a given length. In this case, these pointers would be referenced again only if a program requested another freed chunk of the same size. However, in this exploit, these pointers will likely be referenced in the next call to RtlHeap—triggering an exception.

## Example 4.19. Program Vulnerable to Heap-Based Overflow

Click here to view code image

```
01 int mem(char *buf) {
02   HLOCAL h1 = 0, h2 = 0;
03   HANDLE hp;
04
05   hp = HeapCreate(0, 0x1000, 0x10000);
06   if (!hp) return -1;
07   h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 260);
08   strcpy((char *)h1, buf);
09   h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 260);
10   puts("we never get here");
11   return 0;
12 }
13
14 int main(void) {
15   HMODULE l;
16   l = LoadLibrary("wmvcore.dll");
17   MakeMalArg();
18   mem(buf);
19   return 0;
20 }
```

Figure 4.20 shows the organization of the heap after the call to HeapAlloc() on line 7. The h1 variable points at 0x00ba0688, which is the start of user memory. In this example, the actual user space is filled with 0x61 to differentiate it from other memory. Because the allocation of 260 bytes is not a multiple of 8, an additional 4 bytes of memory are allocated by the memory manager. These bytes still have the value 0x00 in the figure. Following these bytes is the start of a large free chunk of 2,160 bytes (0x10e x 8). Following the 8-byte boundary tags are the forward pointer (flink) and backward pointer (blink) to FreeList[0] at 0x00ba0798 and 0x00ba079c. These pointers can be overwritten by the call to strcpy() on line 8 to transfer control to user-supplied shellcode.

Example 4.20 contains code that can be used to create a malicious argument for attacking the vulnerability in the mem() function. The calls to strcat() on lines 10 and 11 overwrite the forward and backward pointers in the trailing free block. The forward pointer is replaced by the address to which control will be transferred. The backward pointer is replaced by the address to be overwritten.

![](img/306ff08bf9633cc820247ee762b7c9da_133_0.png)

Figure 4.20. Organization of the heap after first HeapAlloc()

## Example 4.20. Preparation of Shellcode for Buffer Overflow

Click here to view code image

```
01 char buffer[1000] = "";
02 void buildMalArg() {
03 int addr = 0, i = 0;
04 unsigned int systemAddr = 0;
05 char tmp[8];
06 systemAddr = GetAddress("msvcrt.dll", "system");
07 for (i=0; i < 66; i++) strcat (buffer, "DDDD");
08 strcat (buffer, "\xeb\x14");
09 strcat (buffer, "\x44\x44\x44\x44\x44\x44\x44\x44");
10 strcat (buffer, "\x73\xf6\x86\x68\x08");
11 strcat (buffer, "\x4c\x04\x5d\x5d\x7c");
12 for (i = 0; i < 21; i++) strcat (buffer, "\x90");
13 strcat (buffer,
14 "\x33\xc0\x50\x68\x63\x61\x6c\x63\x68\x54\x55\x50\x50\x53\x8B\x9");
15 fixupaddresses (tmp, systemAddr);
16 strcat (buffer, tmp);
17 strcat (buffer,"\xff\xd1\x90\x90\x90");
18 return;
19 }
```

Instead of overwriting the return address on the stack, an attacker can overwrite the address of an exception handler. This almost guarantees that an exception will occur the next time the heap is accessed because the overflow is overwriting control structures in the heap.

It is possible for an attacker to overwrite function-level pointers to exception handlers that are placed in the stack frame for the function, as shown in Chapter 3. If no handler is specified, the exception is handled by the top-level exception handler of each thread and process. This exception handler can be replaced by an application using the SetUnhandledExceptionFilter() function. The following code shows the disassembly for this function:

```
1 [ SetUnhandledExceptionFilter(myTopLevelFilter); ]
2 mov ecx, dword ptr [esp+4]
3 mov eax, dword ptr ds:[7C5D044Ch]
4 mov dword ptr ds:[7C5D044Ch], ecx
5 ret 4
```

The function simply replaces the address of the existing unhandled exception filter with the address of a filter supplied by the user. It is readily apparent from examining the disassembly that the location of this filter is 0x7C5D044C.⁸ This value, \x4c\x04\x5d\x5d\x7c in little endian format, is appended to the malicious argument on line 13 in Example 4.20. This address overwrites the backward pointer in the trailing free chunk as a result of the buffer overflow. After the buffer overflow occurs and an exception is triggered, control is transferred to the user-supplied address and not to the unhandled exception filter.

8 The location of the unhandled exception filter varies among Windows releases. For Windows XP Service Pack 1, for example, the unhandled exception filter is stored at 0x77ed73d4. However, viewing the disassembly for the SetUnhandledExceptionFilter() function in the Visual C++ debugger is a simple and reliable method of determining the address of the unhandled exception filter.

Normally, the address used to overwrite the forward pointer is the address of the shellcode. Because RtlHeap subsequently overwrites the first 4 bytes of the shellcode, it may be easier for an attacker instead to indirectly transfer control to the shellcode using trampolines.

Trampolines allow an attacker to transfer control to shellcode when the absolute address of the shellcode is not known ahead of time. If a program register contains a value relative to the shellcode address, control can be transferred to the shellcode by first transferring control to a sequence of instructions that indirectly transfers control via the register. This sequence of instructions—a trampoline—at a well-known or predictable address provides a reliable mechanism for transferring control to the shellcode.

When called, the unhandled exception filter is passed a pointer to the EXCEPTION_POINTERS structure. Upon invocation, the esi register contains the address of this structure. At an offset of 76 (0x4c) bytes from the value of esi is an address that points back into the shellcode buffer, providing the trampoline. Executing the instruction call dword ptr[esi+0x4c] transfers control to the shellcode.

Trampolines can be located statically by examining the program image or dynamic-link library or dynamically by loading the library and searching through memory. Both approaches require an understanding of the portable executable (PE) file format.⁹

2 Microsoft introduced the PE file format as part of the original Win32 specifications. However, PE files are derived from the earlier common object file format (COFF) found on VAX/VMS. This makes sense because much of the original Windows NT team came from Digital Equipment Corporation.

## Writing to Freed Memory

Applications that use RtlHeap are also susceptible to vulnerabilities resulting from writing to memory that has already been freed. Example 4.21 shows a simple program that contains a write-to-freed-memory defect. In this example, a heap is created on line 10, and a 32-byte chunk, represented by h1, is allocated on line 11 and “mistakenly” freed on line 12. User-supplied data is then written into the already freed chunk on lines 13 and 14.

## Example 4.21. RtlHeap Write to Freed Memory

Click here to view code image

```
01 typedef struct _unalloc {
02   PVOID fp;
03   PVOID bp;
04 } unalloc, *Punalloc;
05
06 char shellcode[] = "\x90\x90\x90\x90\xb0\x06\x90\x90";
07 int main(int argc, char * argv[]) {
08   HLOCAL h1;
09   HLOCAL h2;
10   HANDLE hp;
11   hp = HeapCreate(0, 0x1000, 0x10000);
12   h1 = (Punalloc)HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
13   HeapFree(hp, 0, h1);
14   h1->fp = (PVOID) (0x042B17C - 4);
15   h1->bp = shellcode;
16   h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
17   HeapFree(hp, 0, h2);
18   return 0;
19 }
```

When h1 is freed, it is placed on the list of free 32-byte chunks. While on the free list, the chunk’s first doubleword of usable memory holds the forward pointer to the next chunk on the list, and the second doubleword holds the backward pointer. In this example, there is only one free chunk, so both the forward and backward pointers reference the head of the list. The forward pointer, in our example, is replaced by the address to overwrite minus 4 bytes. The backward pointer is overwritten with the address of the shellcode.

It is now possible to trick HeapAlloc() into writing the second doubleword to the address specified by the first doubleword by requesting a block of the same size as the manipulated chunk. The call to HeapAlloc() on line 15 causes the address of HeapFree() to be overwritten with the address of our shellcode so that when HeapFree() is invoked on line 16, control is transferred to the shellcode.

## Double-Free

Microsoft announced critical double-free vulnerabilities in Internet Explorer (MS04-025/VU#685364) and the Microsoft Windows ASN.1 library in Windows XP, Windows Server 2003, Windows NT 4.0, Windows 2000, and Windows 98, 98 SE, and ME (MS04-011/VU#255924).

Example 4.22 shows a program containing a double-free vulnerability and associated exploit for Windows 2000. Output calls are removed for readability.

The vulnerable program allocates five chunks of memory of various sizes on lines 7 through 16 and stores them in the variables h1, h2, h3, h4, and h5. The program then frees h2 on line 17 and h3 on line 18 before attempting to free h3 a second time on line 19.

## Example 4.22. RtlHeap Double-Free Vulnerability

Click here to view code image

```
01 char buffer[1000] = "";
02 int main(int argc, char * argv[]) {
03   HANDLE hp;
04   HLOCAL h1, h2, h3, h4, h5, h6, h7, h8, h9;
05

06   hp = HeapCreate(0, 0x1000, 0x10000);
07   h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
08   memset(h1, 'a', 16);
09   h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
10   memset(h2, 'b', 16);
11   h3 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
12   memset(h3, 'c', 32);
```
