```
DWORD ul_reason_for_call,
LPVOID lpReserved)
{
    return TRUE;
}
```

```
//
// ShowBooleanByVal - Display Boolean value passed by value.
//
```

```
extern "C" __declspec(dllexport)
void WINAPI ShowBooleanByVal(BYTE val)
{
    WCHAR wch[128];
    wsprintf(wch, L"BoolByVal = %d", val);
    MessageBox(NULL, wch, plibName, 0);
}
```

```
//
// ShowBooleanByRef - Display Boolean value passed by reference.
//
```

```
extern "C" __declspec(dllexport)
void WINAPI ShowBooleanByRef(BYTE * val)
{
    WCHAR wch[128];
    wsprintf(wch, L"BoolByRef = %d", *val);
    MessageBox(NULL, wch, plibName, 0);
}
```

```
//
// ShowByteByVal - Display Byte value passed by value.
//
```

```
extern "C" __declspec(dllexport)
void WINAPI ShowByteByVal(BYTE val)
{
    WCHAR wch[128];
    wsprintf(wch, L"ShowByteByVal = %d", val);
    MessageBox(NULL, wch, plibName, 0);
}
```

```
//
// ShowByteByRef - Display Byte value passed by reference.
//
```

```
extern "C" __declspec(dllexport)
void WINAPI ShowByteByRef(BYTE * val)
{
    WCHAR wch[128];
    wsprintf(wch, L"ShowByteByRef = %d", *val);
    MessageBox(NULL, wch, plibName, 0);
}
```