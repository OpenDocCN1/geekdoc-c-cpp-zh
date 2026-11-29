```
```asm
UPX1:0040889D        or      eax, eax
UPX1:0040889F        jz      short loc_4088A8
❶ UPX1:004088A1      mov     [ebx], eax        ; Save to import table
UPX1:004088A3      add     ebx, 4
UPX1:004088A6      jmp     short loc_408889
```
```

# Listing 21-1: Import table reconstruction in UPX

This example contains an outer loop responsible for calling LoadLibraryA^16 ❶ and an inner loop responsible for calling GetProcAddress ❷. Following each successful call to GetProcAddress, the newly retrieved function address is stored into the reconstructed import table ❸.

These loops are executed as the last portion of the UPX de-obfuscation stub, because each function takes string pointer parameters that point to either a library name or a function name, and the associated strings are held within the compressed data region to avoid detection by the strings utility. As a result, library loading in UPX cannot take place until the required strings have been decompressed.

Returning to the tElock example, a different problem presents itself. With only two imported functions, neither of which is LoadLibraryA or GetProcAddress, how can the tElock utility perform the function-resolution tasks that were performed by UPX? All Windows processes depend on *kernel32.dll*, which means that it is present in memory for all processes. If a program can locate *kernel32.dll*, a relatively straightforward process may be followed to locate any function within the DLL, including LoadLibraryA and GetProcAddress. As shown previously, with these two functions in hand, it is possible to load any additional libraries required by the process and locate all required functions within those libraries. In his paper “Understanding Windows Shellcode,”^17 Skape discusses techniques for doing exactly this. While tElock does not use the exact techniques detailed by Skape, there are many parallels, and the net effect is to obscure the details of the loading and linking process. Without carefully tracing the program’s instructions, it is extremely easy to overlook the loading of a library or the lookup of a function address. The following small code fragment illustrates the manner in which tElock attempts to locate the address of LoadLibraryA:

```
```asm
.shzink:0041D1EA        cmp     dword ptr [eax], 64616F4Ch
.shzink:0041D1EA        jnz     short loc_44D226
.shzink:0041D1EC        cmp     dword ptr [eax+4], 7262694Ch
.shzink:0041D1F3        jnz     short loc_44D226
.shzink:0041D1F5        cmp     dword ptr [eax+8], 41797261h
.shzink:0041D1FC        jnz     short loc_44D226
```
```

16. Many Windows functions that accept string arguments come in two versions: one that accepts ASCII strings and one that accepts Unicode strings. The ASCII versions of these functions carry an A suffix, while the Unicode versions carry a W suffix.

17. See http://www.hick.org/code/skape/papers/win32-shellcode.pdf, specifically Chapter 3, “Shellcode Basics,” and section 3.3, “Resolving Symbol Addresses.”