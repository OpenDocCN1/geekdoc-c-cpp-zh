```
01 BOOL __cdecl EnableNX(void) {
02     HMODULE hK = GetModuleHandleW(L"KERNEL32.DLL");
03     BOOL (WINAPI *pfnSetDEP)(DWORD);
04
05     *(FARPROC *) &pfnSetDEP =
06         GetProcAddress(hK, "SetProcessDEPPolicy");
07     if (pfnSetDEP)
08         return (*pfnSetDEP)(PROCESS_DEP_ENABLE);
09     return(FALSE);
10 }
```