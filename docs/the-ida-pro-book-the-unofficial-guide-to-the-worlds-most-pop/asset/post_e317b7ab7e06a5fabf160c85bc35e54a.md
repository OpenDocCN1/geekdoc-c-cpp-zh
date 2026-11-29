
such a program get anything useful accomplished? Here again the techniques are varied, but they essentially boil down to the fact that the program itself must load any additional libraries that it depends on, and once the libraries are loaded, the program must locate any required functions within those libraries. In most cases, these tasks are performed by the de-obfuscation stub prior to transferring control to the de-obfuscated program. The end goal is for the program's import table to have been properly initialized, just as if the process had been performed by the operating system's own loader.

For Windows binaries, a simple approach is to use the LoadLibrary function to load required libraries by name and then perform function address lookups within each library using the GetProcAddress function. In order to use these functions, a program must be either explicitly linked to them or have an alternate means of looking them up. The Names listing for the tElock example does not include either of these functions, while the Names listing for the UPX example shown here includes both.

| Address | Ordinal | Name | Library |
|---|---|---|---|
| 0040908C |  | LoadLibraryA | KERNEL32 |
| 00409090 |  | GetProcAddress | KERNEL32 |
| 00409094 |  | ExitProcess | KERNEL32 |
| 0040909C |  | RegCloseKey | ADVAPI32 |
| 004090A4 |  | atoi | CRTDL |
| 004090AC |  | ExitWindowsEx | USER32 |
| 004090B4 |  | InternetOpenA | WININET |
| 004090BC |  | recv | wsock32 |

The actual UPX code responsible for rebuilding the import table is shown in Listing 21-1.

```asm
UPX1:0040886C loc_40886C:                          ; CODE XREF: start+12E↓j
UPX1:0040886C    mov     eax, [edi]
UPX1:0040886E    or      eax, eax
UPX1:00408870    jz      short loc_4088AE
UPX1:00408872    mov     ebx, [edi+4]
UPX1:00408875    lea     eax, [eax+esi+8000h]
UPX1:0040887C    add     ebx, esi
UPX1:0040887E    push    eax
UPX1:0040887F    add     edi, 8
❶ UPX1:00408882    call    dword ptr [esi+808Ch] ; LoadLibraryA
UPX1:00408888    xchg    eax, ebp
UPX1:00408889 loc_408889:                          ; CODE XREF: start+146↓j
UPX1:00408889    mov     al, [edi]
UPX1:0040888B    inc     edi
UPX1:0040888C    or      al, al
UPX1:0040888E    jz      short loc_40886C
UPX1:00408890    mov     ecx, edi
UPX1:00408892    push    edi
UPX1:00408893    dec     eax
UPX1:00408894    repne scasb
UPX1:00408896    push    ebp
❷ UPX1:00408897    call    dword ptr [esi+8090h] ; GetProcAddress
UPX1:0040889D        or      eax, eax
UPX1:0040889F        jz      short loc_4088A8
❶ UPX1:004088A1      mov     [ebx], eax        ; Save to import table
UPX1:004088A3      add     ebx, 4
UPX1:004088A6      jmp     short loc_408889
```

## Listing 21-1: Import table reconstruction in UPX

This example contains an outer loop responsible for calling LoadLibraryA^16 ❶ and an inner loop responsible for calling GetProcAddress ❷. Following each successful call to GetProcAddress, the newly retrieved function address is stored into the reconstructed import table ❸.

These loops are executed as the last portion of the UPX de-obfuscation stub, because each function takes string pointer parameters that point to either a library name or a function name, and the associated strings are held within the compressed data region to avoid detection by the strings utility. As a result, library loading in UPX cannot take place until the required strings have been decompressed.

Returning to the tElock example, a different problem presents itself. With only two imported functions, neither of which is LoadLibraryA or GetProcAddress, how can the tElock utility perform the function-resolution tasks that were performed by UPX? All Windows processes depend on *kernel32.dll*, which means that it is present in memory for all processes. If a program can locate *kernel32.dll*, a relatively straightforward process may be followed to locate any function within the DLL, including LoadLibraryA and GetProcAddress. As shown previously, with these two functions in hand, it is possible to load any additional libraries required by the process and locate all required functions within those libraries. In his paper “Understanding Windows Shellcode,”^17 Skape discusses techniques for doing exactly this. While tElock does not use the exact techniques detailed by Skape, there are many parallels, and the net effect is to obscure the details of the loading and linking process. Without carefully tracing the program’s instructions, it is extremely easy to overlook the loading of a library or the lookup of a function address. The following small code fragment illustrates the manner in which tElock attempts to locate the address of LoadLibraryA:

```asm
.shzink:0041D1EA        cmp     dword ptr [eax], 64616F4Ch
.shzink:0041D1EA        jnz     short loc_44D226
.shzink:0041D1EC        cmp     dword ptr [eax+4], 7262694Ch
.shzink:0041D1F3        jnz     short loc_44D226
.shzink:0041D1F5        cmp     dword ptr [eax+8], 41797261h
.shzink:0041D1FC        jnz     short loc_44D226
```

- 16. Many Windows functions that accept string arguments come in two versions: one that accepts ASCII strings and one that accepts Unicode strings. The ASCII versions of these functions carry an A suffix, while the Unicode versions carry a W suffix.
- 17. See http://www.hick.org/code/skape/papers/win32-shellcode.pdf, specifically Chapter 3, “Shellcode Basics,” and section 3.3, “Resolving Symbol Addresses.”

It is immediately obvious that several comparisons are taking place in rapid succession. What may not be immediately clear is the purpose of these comparisons. Reformatting the operands used in each comparison sheds a little light on the code, as seen here:

```asm
.shrink:0041D1E4    cmp    dword ptr [eax], 'daoL'
.shrink:0041D1EA    jnz    short loc_44D226
.shrink:0041D1EC    cmp    dword ptr [eax+4], 'rbil'
.shrink:0041D1F3    jnz    short loc_44D226
.shrink:0041D1F5    cmp    dword ptr [eax+8], 'Ayra'
.shrink:0041D1FC    jnz    short loc_44D226
```

Each hexadecimal constant is actually a sequence of four ASCII characters, which taken in order (recall that the x86 is a little-endian processor and we need to read the characters in reverse order) spell LoadLibraryA. If the three comparisons succeed, then tElock has located the export table entry for LoadLibraryA, and in a few short operations, the address of this function will be obtained and available for use in loading additional libraries. An interesting characteristic of tElock's approach to function lookup is that it is somewhat resistant to strings analysis because the 4-byte constants embedded directly in the program's instructions do not look like more standard, null-terminated strings and thus do not get included in strings lists generated by IDA.

Manually reconstructing a program's import table through careful analysis of the program's code is made easier in the case of UPX and tElock because, ultimately, they both contain ASCII character data that we can use to determine exactly which libraries and which functions are being referenced. Skape's paper details a function-resolution process in which no strings at all appear within the code. The basic idea discussed in the paper is to precompute a unique hash^18 value for the name of each function that you need to resolve. To resolve each function, a search is conducted through a library's exported names table. Each name in the table is hashed, and the resulting hash is compared against the precomputed hash value for the desired function. If the hashes match, the desired function has been located, and you can easily find its address in the library's export address table. In order to statically analyze binaries obfuscated in this manner, you need to understand the hashing algorithm used for each function name and apply that algorithm to all of the names exported by the library that the program is searching. With a complete table of hashes in hand, you will be able to do a simple lookup of each hash that you encounter in the program to determine which function
