# TABLE B.1: Windows API Objects and Object Support Functions (Continued)

| Object | Comment | Win32 Allocation Function | Win32 Cleanup Function | Cleanup Required? |
|---|---|---|---|---|
| Icon | Created from two bitmap masks, an AND mask and an XOR mask | CreateIcon<br>LoadIcon | DestroyIcon<br>DestroyIcon | Yes<br>Yes |
| Library | Also called dynamic link library (DLL). DLLs provide the foundation for both native and managed programming interfaces | LoadLibrary<br>LoadLibraryEx | FreeLibrary<br>FreeLibrary | Yes<br>Yes |
| Memory: component | Functions support allocations shared between COM/ActiveX components | CoTaskMemAlloc<br>CoTaskMemRealloc | CoTaskMemFree<br>CoTaskMemFree | Yes<br>Yes |
| Memory: heap | A Windows CE process can contain one or more heaps | LocalAlloc<br>malloc | LocalFree<br>free | Yes<br>Yes |